# API design, and a short HTTP/TLS/DNS debugging drill

> Week 3 · Topic W03-T06 · Read before Wednesday 13:15, again before the Thursday 12:00 debugging recap · About 55 min to read

## What you will learn

- How to turn a business domain into resources, URLs and HTTP methods, and which status code to return when.
- Two pagination styles (offset and cursor), what each costs, and why offset pages can skip or repeat rows.
- What an idempotency key is, how a server replays an answer, and why this is **not** the same thing as a method being idempotent.
- How to give an API one consistent error model using the standard "problem details" format (RFC 9457).
- How to describe an API in OpenAPI, lint it, and treat the spec as a contract.
- A layer-by-layer method for debugging DNS, TCP, TLS and HTTP from the command line with `curl -v`, `openssl s_client` and `dig`.

## Why this matters for a Forward Deployed Engineer

Imagine a facilities company that lets staff book meeting rooms. A mobile app calls a booking service; on a flaky Wi-Fi connection the app sends "create booking" and never sees the reply, so it sends it again. Without care, two bookings exist and the second blocks someone else's meeting. The same story happens at Kestrel Freight when a supervisor's tablet retries a submission after a timeout. As an FDE you rarely get to redesign a customer's API, but you often build the API that their tools will call, and you read other people's APIs all day. If you know how pagination, retries and errors are supposed to behave, you can design the service so it forgives a flaky network, and you can diagnose the other 80 percent of "it does not work" tickets from a terminal in two minutes: is the name wrong, the port closed, the certificate untrusted, or the application unhappy?

## Before you start

- HTTP basics, `curl -v`, `dig` and the TLS handshake from `W01-T03_linux-and-the-network-from-the-shell_LEARNER.md`.
- Timeouts, retries with backoff and jitter, and the first appearance of idempotency keys from `W02-T01_http-clients-and-resilience_LEARNER.md`.
- SQL constraints from `W03-T01_sql-and-data-modelling_LEARNER.md` (a unique constraint is the safest tool for stopping duplicates).
- DNS and TLS concepts from `W02-T10_dns-route53-and-tls-concepts_LEARNER.md`.

This chapter uses a **room booking API** as its running example, deliberately not Kestrel's exception tracker, so that you apply the ideas in the lab rather than copy them. Snippets are marked `tested locally` (I ran them on a laptop while writing) or `illustrative` (not run). Nothing here needs an AWS account.

## 1. Model resources, not actions

REST (representational state transfer) is a style where you expose **resources** (nouns) at URLs and use the standard HTTP **methods** (verbs) on them. The URL names the thing; the method says what to do to it.

For the room booking domain, the nouns are rooms and bookings:

```text
/v1/rooms                       the collection of rooms
/v1/rooms/{room_id}             one room
/v1/bookings                    the collection of bookings
/v1/bookings/{booking_id}       one booking
/v1/rooms/{room_id}/bookings    bookings for one room (a filtered view)
```

Guidelines that stay stable:

1. **Plural nouns for collections**, identifiers in the path, no verbs in the path. Prefer `POST /v1/bookings` over `POST /v1/createBooking`.
2. **Do not nest deeper than two levels.** `/rooms/{id}/bookings/{id}` is fine, `/sites/{id}/floors/{id}/rooms/{id}/bookings/{id}` is a burden. Give every resource a globally unique ID so the short path works.
3. **IDs are opaque strings** to clients. Today it is `12`, tomorrow it may be a UUID; clients must not parse it.
4. **Use query parameters for filtering and sorting**: `GET /v1/bookings?room=A1&from=2026-03-02`.
5. **Model state changes that are not plain edits as their own resource or a sub-resource.** Cancelling a booking is more than a field edit (it frees the room, notifies people, may charge a fee). Two common designs: `PATCH /v1/bookings/{id}` with `{"status": "cancelled"}`, or `POST /v1/bookings/{id}/cancellation`. Pick one and document it. The second makes the business event explicit and gives you a place to attach a reason.
6. **Be consistent in names and shapes.** `starts_at` everywhere, never `start` in one place and `from_time` in another. Timestamps in ISO 8601 with a time zone (`2026-03-02T09:00:00Z`).

A worked example of mapping needs to resources. The requirement "staff see their own upcoming bookings, admins see all" is not a new URL: it is `GET /v1/bookings?mine=true` (authorisation decides what is visible) or the server infers it from the caller's token. Avoid `/v1/myBookings` and `/v1/adminBookings`, which duplicate the resource.

## 2. Methods and status codes

HTTP methods have formal properties. The HTTP semantics specification (RFC 9110, section 9.2) defines **safe** methods (they do not change server state, such as `GET`, `HEAD`, `OPTIONS`) and **idempotent** methods. In its words, `PUT`, `DELETE` and the safe methods are idempotent. `POST` is neither safe nor idempotent. (`PATCH` is defined in a separate RFC and is not guaranteed idempotent; whether a particular `PATCH` is repeatable depends on the patch you send. [Unverified: I did not open the PATCH RFC.])

| Method | Typical meaning | Safe | Idempotent (by the specification) |
|---|---|---|---|
| `GET` | Read a resource or collection | yes | yes |
| `POST` | Create a resource in a collection, or trigger an action | no | no |
| `PUT` | Replace the resource at a known URL (or create it there) | no | yes |
| `PATCH` | Partial update | no | not guaranteed |
| `DELETE` | Remove the resource | no | yes |

"Idempotent" here has a precise meaning: making the same request several times has the same effect on server state as making it once. A `DELETE /v1/bookings/12` sent twice leaves the world in the same state (booking 12 gone), even though the second reply may be `404` instead of `204`. The word is about **state**, not about the response matching.

### Status codes that cover most of an API

Return the most specific code that is true. Clients and proxies make decisions from the first digit.

| Situation | Code | Notes |
|---|---|---|
| Read succeeded | `200 OK` | Body is the resource |
| Created a resource | `201 Created` | Add a `Location` header with the new URL; body is the new resource |
| Success, nothing to return | `204 No Content` | Common for `DELETE` and for `PUT` that returns nothing |
| Malformed request (bad JSON, wrong type, missing field) | `400 Bad Request` | The client must change the request |
| Valid syntax, but violates a business rule | `422 Unprocessable Content` | Many teams use `400` for both; choose one convention and keep it |
| Not authenticated | `401 Unauthorized` | Misnamed: it means "who are you?" |
| Authenticated but not allowed | `403 Forbidden` | "I know who you are; no" |
| No such resource (or you may not know it exists) | `404 Not Found` | |
| Conflicts with current state (room already booked, edit race, a request with this key is still running) | `409 Conflict` | |
| Too many requests | `429 Too Many Requests` | Add `Retry-After`; the code is from RFC 6585, the header from RFC 9110 |
| Server bug or dependency failed | `500`, `502`, `503`, `504` | Clients usually retry `502`/`503`/`504`, rarely `500` |

The distinction clients rely on: **`4xx` means "you should change the request", `5xx` means "I failed, trying again might work"**. If your validation error returns `500`, every client will retry a request that can never succeed.

I confirmed in a local test server (see below) the exact bytes for a successful create (`201` with `Location`) and several errors.

## 3. Pagination

A collection can have millions of rows. Never return them all. Two common designs:

### Offset pagination

```text
GET /v1/bookings?limit=20&offset=40
```

The server runs roughly `ORDER BY ... LIMIT 20 OFFSET 40`. It is easy to implement and lets a client jump to "page 7". Costs:

- **Drift.** If rows are inserted or deleted while someone pages, later pages skip or repeat items.
- **Slowness on deep pages.** The database must walk and discard `offset` rows before returning anything.

Here is the drift made concrete. This is a `tested locally` Python run: a newest-first list of bookings `b10..b1`, a client reads page 1 (limit 3), then two new bookings arrive, then the client asks for page 2.

```text
page1: ['b10', 'b9', 'b8']
offset page2: ['b9', 'b8', 'b7']        <- b9 and b8 appear AGAIN
cursor page2: ['b7', 'b6', 'b5']        <- continues exactly after b8
```

What to notice: with offset, the new rows pushed old rows down, so the client sees `b9` and `b8` twice. In a billing or export job that is a duplicate payment.

### Cursor (keyset) pagination

```text
GET /v1/bookings?limit=20                      -> {"items":[...], "next_cursor":"Mg=="}
GET /v1/bookings?limit=20&cursor=Mg==          -> next page
```

The cursor encodes "where I stopped", usually the sort key of the last item. The server asks the database for rows **after** that key. In SQL, with a stable, unique ordering `(starts_at, id)`:

```sql
-- illustrative (PostgreSQL row-value comparison)
SELECT id, room, starts_at
FROM bookings
WHERE (starts_at, id) > ($1, $2)       -- values decoded from the cursor
ORDER BY starts_at, id
LIMIT 21;                                -- ask for limit + 1
```

Ask for `limit + 1` rows: if you get 21 back, there is a next page, return 20 and build `next_cursor` from the 20th; if you get 20 or fewer, `next_cursor` is `null`.

Rules that make cursors safe:

- The cursor is **opaque**: clients must not build or edit it. A base64 string is enough; it is not a secret, and you should still validate it, because clients can tamper with it.
- The order must be **total and stable**. Sorting only by `starts_at` is not enough when two rows share a timestamp; add the unique `id` as a tie-breaker.
- You cannot jump to page 7, and "total count" is expensive; offer it only if the business needs it.

Here is a `tested locally` transcript against a small Python server with five bookings (the server code is a throwaway teaching harness, not included):

```text
$ curl -s 'localhost:8765/v1/bookings?limit=2'
{"items": [{"id": 1, "room": "A1"}, {"id": 2, "room": "R2"}], "next_cursor": "Mg=="}
$ echo Mg== | base64 -d
2
$ curl -s 'localhost:8765/v1/bookings?limit=2&cursor=Mg=='
{"items": [{"id": 3, "room": "R3"}, {"id": 4, "room": "R4"}], "next_cursor": "NA=="}
```

Choosing between them: use **cursor** for large or fast-changing collections and for anything a machine will iterate over (exports, syncs). Use **offset** only for small, slow-changing lists where humans jump between pages and a little drift does not matter. Whatever you pick, always enforce a maximum `limit` (say 100) so a client cannot ask for a million rows in one request.

## 4. Idempotency: two different ideas

This is the most commonly confused topic of the week, so take it slowly.

**Idea 1: method idempotency (a property of the HTTP method).** `PUT` and `DELETE` are idempotent by definition. `PUT /v1/rooms/A1` with the same body twice leaves the same state as once, because `PUT` means "make the resource at this URL look like this". The client chooses the URL (the ID), so a repeat targets the same resource.

**Idea 2: the Idempotency-Key header (a protocol you add to `POST`).** `POST /v1/bookings` means "create a new booking under this collection; the server assigns the ID". Run it twice and you get two bookings. That is the correct meaning of `POST`; it is why `POST` is not idempotent. If you want a **retry-safe** `POST`, the client generates a unique key for the *intent* ("book room A1 at 9:00") and sends it in a header. The server uses it to recognise "this is the same attempt again".

```text
Idea 1:  PUT /v1/rooms/A1        repeat -> same state, because URL is fixed by the client
Idea 2:  POST /v1/bookings       repeat WITH the same Idempotency-Key -> server returns the first result
         POST /v1/bookings       repeat WITHOUT a key                  -> second booking
```

Do not mix these up in conversations or design reviews. "Make it idempotent by using PUT" is a valid design only if the client can choose the resource ID (for example `PUT /v1/bookings/{client-generated-uuid}`). That is another legitimate pattern, but it is a different one from the key header, and it changes your URL design.

### The Idempotency-Key header: current status

The header is described in an IETF Internet-Draft from the HTTP API working group (`draft-ietf-httpapi-idempotency-key-header`; it was draft version 09 when I looked and is **not yet an RFC**). Some well-known APIs (Stripe, for example) already use the header with their own rules. What the draft describes:

- The key is an opaque, client-generated string; a UUID is recommended. Clients should send a unique key per request that must happen once.
- If a request with a key is **new**, process it normally.
- If a request with a key **repeats after completion**, respond consistently with the completed action.
- If the original is **still in progress**, return `409 Conflict`.
- If the same key arrives with a **different payload**, the draft says `422`. This needs the server to store a fingerprint (hash) of the first payload. Without it the server cannot tell the difference.
- If a key is required but missing, return `400`.

Stripe's documentation, for comparison: for its API v1 it saves the status code and body of the first request made with a key (including `500` errors), returns the saved response for retries, compares incoming parameters and errors if they differ, and may remove keys after 24 hours. Idempotency keys are accepted on `POST`; `GET` and `DELETE` are idempotent by definition, so keys are not needed there. These are one provider's rules, not a standard; keep your own documented.

### Designing the server side

You need to store, per key: the key (scoped per caller), a hash of the request body, the response status and body once finished, and a timestamp. The essential rule is that the "have I seen this key" check and the business write must be **atomic**. Using a database unique constraint on `(caller_id, idempotency_key)` is the simplest safe tool.

```text
Request arrives with Idempotency-Key K
  |
  v
Try to INSERT (caller, K, body_hash, state='in_progress')   <- unique constraint
  |
  +-- insert succeeded -> do the work, store status+body, mark 'done', reply (first time)
  |
  +-- unique violation -> read the existing row
        |
        +-- body_hash differs         -> 422 (key reused for something else)
        +-- state = 'in_progress'     -> 409 (the first attempt is still running)
        +-- state = 'done'            -> replay the stored status + body (no new work)
```

Details to decide and document:

- **Scope of the key.** Per caller (customer, API token), not global, otherwise one customer's key could collide with another's.
- **What to store.** The status and body of the first outcome, so a replay is byte-for-byte the same decision. Whether you replay server errors is a design choice; Stripe v1 does.
- **Expiry.** Keys cannot live forever. Pick a window longer than any realistic client retry (hours to days) and write it in the docs.
- **What counts as "same".** If you fingerprint the body, define which fields matter (ignore whitespace, field order).
- **Business-level protection as well.** A key stops *retries* of one attempt. It does not stop a user from deliberately booking the same room twice. That needs a domain rule (for example a database exclusion or unique constraint on room plus time range). Keys handle network noise; constraints handle business rules.

### Replay behaviour, observed

This is a `tested locally` transcript from a small Python harness that implements the flow above (the harness is a teaching device, not shown in full). Note that `Idempotent-Replayed` is a header **I invented for the demo**; it is not a standard.

```text
$ curl -i -X POST localhost:8765/v1/bookings -H 'Content-Type: application/json' -d '{"room":"A1"}'
HTTP/1.0 400 Bad Request
Content-Type: application/problem+json
{"type": ".../problems/idempotency-key-missing", "title": "Idempotency-Key required", "status": 400, ...}

$ curl -i -X POST localhost:8765/v1/bookings -H 'Idempotency-Key: k-001' -H 'Content-Type: application/json' -d '{"room":"A1"}'
HTTP/1.0 201 Created
Location: /v1/bookings/1
{"id": 1, "room": "A1"}

$ curl -i -X POST ... -H 'Idempotency-Key: k-001' ... -d '{"room":"A1"}'     # exact replay
HTTP/1.0 201 Created
Idempotent-Replayed: true
{"id": 1, "room": "A1"}

$ curl -i -X POST ... -H 'Idempotency-Key: k-001' ... -d '{"room":"B2"}'     # same key, different body
HTTP/1.0 422 Unprocessable Entity
Content-Type: application/problem+json
{"type": ".../problems/idempotency-key-reused", "title": "Idempotency-Key reused", "status": 422, ...}

$ curl -s localhost:8765/v1/bookings
{"items": [{"id": 1, "room": "A1"}], "next_cursor": null}
```

What to notice: three `POST`s carried key `k-001`, but the list endpoint shows **one row**. The replay returned the same `id` (1), the reuse with a different body was refused, and a missing key was a client error. Also note the replay did not repeat the `Location` header in this harness; decide whether your replay should include the original headers (usually yes).

On the client side, generate the key **once per user intent** and reuse it for every retry of that intent. If you generate a fresh key inside the retry loop, you have defeated the mechanism (see the retry material in W02-T01).

## 5. One error model for the whole API

If every endpoint invents its own error JSON, every client needs special code. Pick one format and use it everywhere, including for framework-generated errors (404 for unknown paths, 405, 415, 500).

There is an IETF standard for this: **RFC 9457, "Problem Details for HTTP APIs"** (July 2023; it obsoletes RFC 7807). It defines a JSON object with the media type `application/problem+json`, with these members:

| Member | Meaning |
|---|---|
| `type` | A URI that identifies the **kind** of problem. Clients should use it as the primary identifier. If absent it is treated as `about:blank`, meaning "nothing beyond the HTTP status code". |
| `title` | Short human-readable summary of the *type*; should stay the same for every occurrence |
| `status` | The HTTP status code as a number (advisory; it must match the real response status) |
| `detail` | Human-readable explanation of **this** occurrence, to help the client fix it |
| `instance` | A URI that identifies this specific occurrence (for example a request ID URL) |

You may add **extension members** for machine-readable detail. Clients must ignore extension members they do not recognise, so adding them is safe. A validation error with a list of field problems:

```json
{
  "type": "https://api.rooms.example/problems/validation",
  "title": "Request validation failed",
  "status": 400,
  "detail": "Field 'room' (string) is required.",
  "instance": "/v1/bookings",
  "errors": [
    { "field": "room", "message": "required string" }
  ]
}
```

`tested locally` (this exact shape came from the harness with `curl`; `instance` was added for the teaching text). Rules for a consistent model:

1. **Same shape for every error, every endpoint.** Include framework errors; configure your web framework's default error handler.
2. **`type` is a stable, documented identifier**, not a sentence. Clients branch on `type`, humans read `title` and `detail`. The URL does not have to resolve, but it is kind to make it a documentation page.
3. **`status` equals the HTTP status.** Do not return `200` with an error body.
4. **Never put stack traces, SQL, internal hostnames or secrets in `detail`.** Log those on the server and put a `request_id` extension member in the response so support can find the log line.
5. **Keep a small catalogue of types** (validation, not found, conflict, idempotency-key-reused, rate-limited, internal). Document them in the OpenAPI spec.
6. **Be consistent about 400 versus 422** and say which in the guide.

A mapping table, using the booking API:

| Cause | Status | `type` (suffix) | Retry? |
|---|---|---|---|
| Body is not valid JSON | 400 | `invalid-json` | No, fix the request |
| `ends_at` is before `starts_at` | 422 | `invalid-time-range` | No |
| Room already booked at that time | 409 | `room-unavailable` | Not until state changes |
| Same key, different body | 422 | `idempotency-key-reused` | No |
| First attempt with this key still running | 409 | `request-in-progress` | Yes, after a short wait |
| Rate limited | 429 | `rate-limited` | Yes, after `Retry-After` |
| Database unavailable | 503 | `temporarily-unavailable` | Yes, with backoff |

## 6. Versioning at concept level

You will change your API after clients depend on it. The goal is to change without breaking them.

- **Additive changes are safe**: new optional request fields, new response fields, new endpoints, new `type` values for errors. Well-written clients ignore unknown response fields. (Say so in your docs, and in your own client code ignore unknown fields too.)
- **Breaking changes are not**: removing or renaming a field, changing a type, making an optional field required, changing the meaning of a status code or default, changing sort order.
- **Version when you must break.** Common places: the URL path (`/v1/...`, `/v2/...`), a request header, or a media type. A path prefix is the easiest to see, route, test and log; many teams choose it.
- **Deprecate with notice.** Announce, give a date, add a warning header or documentation, watch usage of the old version, then turn it off. Never silently.
- **Prefer evolving over versioning.** Every version you keep is a version you must test and secure. Most changes can be made additively.

For the exception tracker and for most internal APIs in this program, `/v1` in the path and a rule of "additive only" is enough.

## 7. OpenAPI: the contract

OpenAPI is a machine-readable description of an HTTP API (YAML or JSON): paths, methods, parameters, request and response schemas, and error responses. Why treat it as a contract:

- **One source of truth** that humans, test tools, mock servers, client generators and linters all read.
- **Review in pull requests**: a change to the API is a visible diff in the spec.
- **Automated checks**: lint the spec; validate real responses against it in tests.

When I checked the OpenAPI Initiative site, the latest published specification was version 3.2.x. Tools lag behind the newest version, so check what your linter and generators support. The example below uses `3.0.3`, which is widely supported. A top-level document needs `openapi`, `info` (with `title` and `version`), and at least one of `paths`, `components` or `webhooks`.

Here is the core of a spec for the booking API (trimmed; `tested locally` with Spectral 6.16.3 after the fixes shown below):

```yaml
openapi: 3.0.3
info:
  title: Room Booking API
  version: 1.0.0
  description: Example API used for teaching.
  contact: { name: API team, email: api@rooms.example }
servers:
  - url: https://api.rooms.example
paths:
  /v1/bookings:
    get:
      operationId: listBookings
      summary: List bookings (cursor pagination)
      description: Returns bookings in id order, one page at a time.
      parameters:
        - { name: limit,  in: query, schema: { type: integer, minimum: 1, maximum: 100, default: 20 } }
        - { name: cursor, in: query, schema: { type: string } }
      responses:
        "200":
          description: One page of bookings
          content:
            application/json:
              schema: { $ref: "#/components/schemas/BookingPage" }
        "400": { $ref: "#/components/responses/Problem" }
    post:
      operationId: createBooking
      summary: Create a booking (idempotent with Idempotency-Key)
      description: Creates one booking. Replaying the same key and body returns the first result.
      parameters:
        - name: Idempotency-Key
          in: header
          required: true
          schema: { type: string, maxLength: 255 }
      requestBody:
        required: true
        content:
          application/json:
            schema: { $ref: "#/components/schemas/NewBooking" }
      responses:
        "201":
          description: Created
          headers:
            Location: { schema: { type: string } }
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Booking" }
        "400": { $ref: "#/components/responses/Problem" }
        "409": { $ref: "#/components/responses/Problem" }
        "422": { $ref: "#/components/responses/Problem" }
components:
  responses:
    Problem:
      description: Error (RFC 9457 problem details)
      content:
        application/problem+json:
          schema: { $ref: "#/components/schemas/Problem" }
  schemas:
    NewBooking:
      type: object
      required: [room, starts_at, ends_at]
      properties:
        room: { type: string }
        starts_at: { type: string, format: date-time }
        ends_at: { type: string, format: date-time }
    # Booking, BookingPage (items + nullable next_cursor) and Problem omitted for space
```

Things to notice:

- The `Idempotency-Key` header is a **required parameter** of `POST`, so the contract itself documents it.
- Error responses all point to **one** `Problem` component, which enforces the single error model in the spec.
- Pagination is visible: `limit` with a maximum, `cursor`, and a `next_cursor` field in the page schema.
- The `200` response schema is `BookingPage`, not a bare array, so you can add fields (like `next_cursor`) later without a breaking change. Returning a bare array locks you in.

### Linting

A **linter** reads the spec and reports mistakes and style problems. Spectral is a common open-source choice. Its README documents the commands: install the CLI (`npm install -g @stoplight/spectral-cli`, or in a project folder without `-g`), create a ruleset file `.spectral.yaml` with `extends: ["spectral:oas"]`, then run `spectral lint <file>`. I ran it locally (in a throwaway folder, no global install) on the first draft of the spec and it reported this:

```text
 2:6   warning  info-contact           Info object must have "contact" object.
12:9   warning  operation-description  Operation "description" must be present and non-empty string.
31:10  warning  operation-description  Operation "description" must be present and non-empty string.
88:29  error    oas3-schema            "type" property must be equal to one of the allowed values: "array", "boolean", "integer", "number", "object", "string".
✖ 4 problems (1 error, 3 warnings, 0 infos, 0 hints)
exit=1
```

The error was real: I had written `type: [string, "null"]` (a way of saying "string or null" that belongs to OpenAPI 3.1 / JSON Schema), but the document declared `3.0.3`, where the same idea is written `type: string` plus `nullable: true`. After fixing that and adding the contact and descriptions, the second run printed `No results with a severity of 'error' found!` and exited with code `0`. Lessons:

1. Linting finds version mismatches that you would otherwise discover when a client generator crashes.
2. A linter has **severity levels**. Know which ones fail your build (errors by default; the CLI has an option to also fail on warnings; check `spectral lint --help`).
3. A clean lint means the spec is *well-formed and follows the ruleset*. It does not mean the implementation matches the spec. For that you test the real responses against the spec (contract testing).

## 8. HTTP, TLS and DNS debugging drill

This section is a compact method you will use in the Thursday recap and drill, and for the rest of your career. When "the API does not work", do not guess. Walk the layers in order and stop at the first one that fails.

```text
 1. DNS      does the name resolve to an address?            dig, curl exit code 6
 2. TCP      can we open a connection to that address:port?  curl exit code 7 or 28
 3. TLS      does the handshake finish and is the cert OK?   openssl s_client, curl exit code 60 or 35
 4. HTTP     what does the server say?                       curl -v, status line, headers, body
 5. App      is the answer right?                            logs, request IDs, problem+json
```

### 8.1 Start with `curl` and read the exit code

Useful flags (all documented in the curl manual; I used `-sS`, `-i`, `-v`, `-o`, `-w` locally):

- `-v` verbose: shows name resolution, the connection attempt, the TLS handshake and request/response headers.
- `-sS` silent but still show errors; `-i` include response headers; `-o /dev/null` discard the body.
- `--connect-timeout 5` and `-m 10` (`--max-time`) so a hang becomes an error.
- `-w` write-out a timing line, handy for "where does the time go".
- `--resolve host:port:address` pin a name to an address for one request, to test a server before DNS points at it. `illustrative`.
- `-k` (skip certificate checks) is a **diagnostic of last resort** to prove "the only problem is the certificate". It is never a fix and never belongs in code or scripts you commit.

The exit code tells you the failing layer. I observed these locally:

```text
$ curl -sS -m 5 https://nosuchhost.invalid/
curl: (6) Could not resolve host: nosuchhost.invalid        <- layer 1, DNS
$ curl -sS -m 3 http://127.0.0.1:9/
curl: (7) Failed to connect to 127.0.0.1 port 9 after 0 ms: Couldn't connect to server   <- layer 2, TCP
$ curl -sS https://localhost:8766/
curl: (60) SSL certificate problem: self signed certificate    <- layer 3, TLS trust
```

Other common ones (from the curl documentation, not re-run here): `28` operation timed out, `35` TLS handshake failure. [Unverified: exit-code list taken from memory of the curl manual; check `man curl`.]

A timing line shows which stage is slow. `tested locally` against a public site (numbers vary):

```text
$ curl -s -o /dev/null -m 10 -w 'code=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n' https://example.com/
code=200 dns=0.002669 connect=0.027038 tls=0.054945 ttfb=0.083407 total=0.083514
```

Read it as a cumulative clock in seconds: DNS finished at 2.7 ms, TCP connected at 27 ms, TLS done at 55 ms, first byte at 83 ms. A large jump between two numbers points at that stage. A slow `ttfb` with fast `tls` means the server is slow to compute, not the network.

### 8.2 Reading `curl -v`

The verbose output has a regular shape. Prefix `*` is curl's own commentary, `>` is what curl sent, `<` is what it received. A trimmed `tested locally` excerpt for a TLS connection to a local server:

```text
* Host localhost:8766 was resolved.
*   Trying 127.0.0.1:8766...
* Connected to localhost (127.0.0.1) port 8766
* ALPN: curl offers h2,http/1.1
* (304) (OUT), TLS handshake, Client hello (1):
* (304) (IN), TLS handshake, Server hello (2):
* (304) (IN), TLS handshake, Certificate (11):
* SSL certificate problem: self signed certificate
* Closing connection
```

Read it in order: name resolved, connection opened, the client offered protocols (ALPN), the handshake began, the server presented a certificate, and the client **refused it**, so no HTTP request was ever sent. If you only looked at the final one-line error you would still know the layer; `-v` tells you exactly where in the sequence it stopped. When the handshake succeeds you then see `> GET / HTTP/1.1` and `< HTTP/1.1 200 OK` lines, which is where the HTTP layer starts.

### 8.3 `openssl s_client`: look at the certificate yourself

`openssl s_client -connect host:port -servername name` performs a TLS handshake and prints what the server presented and whether verification passed. `-servername` sends SNI (server name indication), the name the client wants; many servers host several sites on one address and choose the certificate from this name, so omitting it can give a different certificate. Feed it empty input (`</dev/null`) so it exits.

`tested locally` (OpenSSL 3.6; on macOS the system `openssl` may be LibreSSL with slightly different output):

```text
$ openssl s_client -connect 127.0.0.1:8766 -servername localhost </dev/null 2>&1 | grep -E "verify|Verification"
verify error:num=18:self-signed certificate
verify return:1
verify return:1
Verification error: self-signed certificate
```

To inspect the certificate details, pipe the output to `openssl x509`:

```text
$ openssl s_client -connect 127.0.0.1:8766 -servername localhost </dev/null 2>/dev/null \
    | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
subject=CN=localhost
issuer=CN=localhost
notBefore=Dec  7 03:42:14 2026 GMT
notAfter=Dec  9 03:42:14 2026 GMT
X509v3 Subject Alternative Name:
    DNS:localhost
```

Fields to check on any failing TLS connection:

- **Names** (`subjectAltName`): does one of them match the host you typed? Clients check this list, not the old "CN" field.
- **Dates**: is today between `notBefore` and `notAfter`?
- **Issuer and chain**: who signed it, and does the server send the intermediate certificates? `-showcerts` prints the whole chain the server sent.
- **Protocol and cipher**: the summary lines show the negotiated TLS version.

A verification failure has several possible causes (name mismatch, expired certificate, a certificate signed by an authority your machine does not trust, an incomplete chain). The skill is to read which one it is **from the evidence above**, then fix the cause at its source, rather than switching verification off.

### 8.4 `dig`: DNS from first principles

`dig name` asks a resolver for a record. The default record type is `A` (name to IPv4 address). Other common types are `CNAME` (alias), `TXT`, `MX` and `NS`. Use `+short` for just the answer, `+noall +answer` for answer lines, `+comments` for the header, and `@server` to ask a specific resolver. `tested locally`:

```text
$ dig +noall +answer example.com A
example.com.    159    IN    A    172.66.147.243
example.com.    159    IN    A    104.20.23.154

$ dig +noall +comments nosuchhost.invalid | grep status
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 609
```

Read it:

- The number (159) is the **TTL** in seconds, how long a resolver may cache this answer. Right after you change a record, old answers can linger for up to their TTL.
- `status: NOERROR` with answers means the name exists; `NOERROR` with **no** answers means the name exists but has no record of that type; `NXDOMAIN` means the name does not exist; `SERVFAIL` means the resolver failed to get an answer (often a broken delegation or DNSSEC problem).
- Compare answers from your default resolver and a public one (`dig @8.8.8.8 name`) to tell "my resolver is wrong or stale" from "the record is wrong".
- `dig +trace name` walks from the root servers down and shows which server last gave an answer. Useful when a newly delegated zone does not resolve.

### 8.5 A worked diagnosis

Report: "The booking API times out from the office." A good sequence, with what each step would tell you:

1. `dig +short api.rooms.example` returns an address. DNS is fine (if it returned nothing, stop here: wrong or missing record).
2. `curl -sS --connect-timeout 5 https://api.rooms.example/healthz` hangs then prints `(28)`. The name resolves but the connection does not finish: a firewall, security group or route problem, or a server that is down. Layers 3 to 5 are untested.
3. `curl -w` timing from a cloud machine succeeds with `connect` of 30 ms. So the service is up; the office path is the problem. You have narrowed a vague report to "network path from the office" in three commands, and you can hand that fact to the customer's network team.

For an AWS-hosted service (ALB, security groups, DNS in Route 53) the same layer order tells you which console page to open next. The system-level view of how those pieces fit is in W02-T02 and W02-T10; here you are learning the client-side evidence.

## Common mistakes and how to avoid them

- **Verbs in URLs** (`/getBooking`, `/createBooking`). Use nouns and methods.
- **Returning `200` with `{"error": ...}`.** Clients, proxies and monitoring read the status code.
- **Using `500` for client mistakes.** Clients will retry requests that can never succeed.
- **Offset pagination on a busy collection.** Rows repeat or vanish between pages. Use cursors for anything iterated by machines.
- **Unstable sort in cursor pagination.** Always add a unique tie-breaker.
- **Conflating `PUT` idempotency with an idempotency key.** `PUT` is idempotent because the client names the resource. A key makes a `POST` retry-safe. Know which one you are using.
- **Generating a new idempotency key on every retry.** The key belongs to the intent, not the attempt.
- **Checking the key and writing the data in two separate steps.** Two concurrent retries both pass the check. Use a unique constraint or a transaction.
- **Different error shapes per endpoint.** One model, catalogued `type` values, framework errors included.
- **Leaking internals in `detail`.** Stack traces and SQL go in logs; give the client a request ID.
- **Using `-k` to "fix" TLS.** It hides the problem. Read the certificate and fix the cause.
- **Debugging the application when DNS is wrong.** Walk the layers in order.

## Try it yourself

None of these are the graded lab; they use the booking domain.

1. **Model it.** A gym wants members to reserve classes and join waiting lists. List the resources, the URLs, and the method plus status code for "reserve a class", "cancel a reservation" and "list my reservations". *A good answer* uses nouns (`/v1/classes`, `/v1/reservations`), `POST /v1/reservations` returning `201` with `Location`, cancellation as `DELETE` (`204`) or a sub-resource, and a filtered list `GET /v1/reservations?member=...` with a cursor.
2. **Spot the drift.** With the pagination python idea from section 3 (about ten lines, standard library), simulate a list that grows between page 1 and page 2 and show offset repeating rows while a keyset version does not. *A good answer* shows the same three output lines as in the chapter, and explains why the new rows shifted the offset.
3. **Write the key table.** On paper, write the database table you need for idempotency keys and the unique constraint. *A good answer* has columns for caller, key, request hash, state, status, body and created time, and a unique constraint on `(caller, key)`.
4. **Replay test plan.** List five test cases for a retry-safe `POST`. *A good answer* includes: first request creates one row; exact replay returns the same body and still one row; same key with different body gives `422`; two concurrent identical requests produce one row and one `409` or one waited replay; request without a key gives `400` (or whatever your design says).
5. **Lint a spec.** Install Spectral in a scratch folder (not globally), write a 20-line OpenAPI file for a `GET /v1/rooms` endpoint, and lint it. *A good answer* gets at least one warning (probably missing `contact` or `description`) and then fixes it to a clean exit. Keep the ruleset file in the folder.
6. **Layer drill.** Run `curl -v https://example.com/`, `dig +short example.com`, and the `openssl s_client` command from section 8.3 against `example.com:443` (this needs internet access). *A good answer* labels the lines that show DNS, TCP connect, TLS version, certificate names and dates, and the first HTTP status line.

## Self-check

1. Which HTTP methods are idempotent according to the HTTP semantics specification, and is `POST` among them?
2. What does it mean for an API to have a "cursor" and why must the sort order include a unique tie-breaker?
3. A client sends `POST /v1/bookings` twice with the same `Idempotency-Key` and the same body. What should the second response be, and how many rows should exist?
4. The same key arrives with a different body. What status does the IETF draft suggest, and what must the server have stored to detect it?
5. Name the five standard members of a problem-details object and the media type.
6. When should you introduce `/v2`?
7. `curl` prints `(6) Could not resolve host`. Which layer failed and which tool do you use next?
8. Why does `openssl s_client` need `-servername`?

<details>
<summary>Answers</summary>

1. `GET`/`HEAD`/`OPTIONS` (safe methods), `PUT` and `DELETE` are idempotent; `POST` is not.
2. A cursor encodes where the previous page ended so the next page starts after it. The order must be total and stable; ties on the sort column (for example two bookings with the same start time) would otherwise skip or repeat rows, so the unique `id` is added.
3. The stored result of the first request (the same status and body, for example `201` and the same booking `id`); one row.
4. `422`; a fingerprint (hash) of the first request body stored with the key.
5. `type`, `title`, `status`, `detail`, `instance`; `application/problem+json` (RFC 9457).
6. Only for a breaking change you cannot make additively; first try additive evolution and deprecation.
7. DNS (layer 1). Use `dig` (and compare resolvers) to see whether the name exists and what it returns.
8. To send SNI so a server hosting several names presents the certificate for the name you asked for.
</details>

## Glossary

- **Resource**: a thing the API exposes, identified by a URL.
- **Idempotent method**: a method where repeating the identical request has the same server-side effect as making it once.
- **Idempotency key**: a client-generated identifier for one intent, used by the server to recognise a retry of a non-idempotent request such as `POST`.
- **Fingerprint**: a hash of the request body stored with a key to detect reuse with different content.
- **Cursor (keyset) pagination**: paging by "after this sort key" instead of "skip N rows".
- **Problem details**: the RFC 9457 JSON error format, media type `application/problem+json`.
- **OpenAPI**: a machine-readable description format for HTTP APIs.
- **Linter**: a tool that checks a document (here an OpenAPI file) against rules.
- **SNI**: server name indication; the TLS extension in which the client says which host name it wants.
- **TTL**: time to live; how long a DNS answer may be cached.
- **NXDOMAIN**: the DNS response meaning "this name does not exist".

## Further reading

URLs below were opened while writing this chapter.

- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457.html . The standard error format; short and readable.
- IETF draft, The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/ . The proposed behaviour for replays, `409` and `422`; still a draft, so re-check its status.
- Stripe, Idempotent requests: https://docs.stripe.com/api/idempotent_requests . A real-world implementation of keys, with its own storage and expiry rules.
- RFC 9110, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110.html . The authority on methods, safe and idempotent definitions, and status codes (section 9.2 for methods; only the table of contents and part of section 9.2 were read through the fetch tool).
- OpenAPI Specification (latest): https://spec.openapis.org/oas/latest.html . The contract format; read the top-level object description.
- Spectral README: https://github.com/stoplightio/spectral . Install, ruleset and `spectral lint` usage.

## How this connects to your lab

In lab `W3-L7` you will write an OpenAPI spec and an implementation for the Kestrel exception tracker, with resources, pagination, idempotency keys and one error model, and then run the HTTP/TLS/DNS drill using the lab's fixtures. The lab asks you to show that the spec lints clean, that a replayed `POST` produces exactly one row, that errors follow a single model, and that pagination is tested. Use this chapter's reasoning (resources, cursor, key table, problem details, layer-by-layer debugging) but design the exception tracker's resources and error catalogue yourself; the booking examples here are not a template to rename. For the drill, write down in your own notes which layer each symptom belongs to before you reach for a fix, and never fix a TLS error with `-k`.
