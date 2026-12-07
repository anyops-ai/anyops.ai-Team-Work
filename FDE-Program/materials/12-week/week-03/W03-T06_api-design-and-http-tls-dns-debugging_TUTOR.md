# W03-T06 · API design, and HTTP/TLS/DNS debugging — TUTOR GUIDE
> Week 3 · Wed 13:15–14:15 (instruction), Wed 14:15–16:15 (lab); Thu 12:00–12:30 (recap, instruction), Thu 13:15–13:45 (drill, lab) · 1.5 h instruction (1 h Wed + 0.5 h Thu) / 2.5 h lab (W3-L7 = 2 h + 0.5 h drill) · Domain D1 · Block SWF
> Learner companion: W03-T06_api-design-and-http-tls-dns-debugging_LEARNER.md

## 1. Outcomes (by the end a learner can…)

- Model a small domain as resources and URLs, and choose methods and status codes with reasons.
- Explain offset versus cursor pagination and demonstrate when offset drifts.
- Implement and test retry-safe `POST` with an idempotency key, and say clearly why this differs from `PUT` idempotency.
- Return every error in one documented shape (RFC 9457 problem details) and write it into an OpenAPI spec that lints clean.
- Diagnose a failing call layer by layer (DNS, TCP, TLS, HTTP) with `curl -v`, `openssl s_client` and `dig`.

## 2. Place in the program

- **Builds on:** W01-T03 (curl, dig, TLS handshake basics), W02-T01 (timeouts, retries, first idempotency keys), W02-T10 (DNS and TLS concepts), W03-T01 (constraints; the unique constraint is the safest idempotency tool), Week 1 pydantic/pytest habits.
- **Feeds:** W3-L8 and W3-L6 (the service being deployed), Week 4 integrations (reading other people's APIs), P1 prototype hardening, and every later incident where "is it DNS, network, TLS or the app?" is the first question.
- **Kestrel link:** Kestrel's exception tracker takes delivery-exception notes that supervisors currently retype. A tablet that retries a submission after a timeout must not create a second exception row. The lab domain is the exception tracker; the chapter and your demos use a room-booking domain so that learners must transfer, not copy.
- **Plan note:** stall point 4 says learners confuse `PUT` idempotency with idempotency keys. Put that distinction on the board early and return to it.

## 3. Teaching outline

### 3.1 Resources and URLs (about 8 min)
**Overview.** Nouns in URLs, methods as verbs, shallow nesting, opaque IDs, consistent names; non-CRUD actions as a sub-resource or status change.
**Key points**
- Plural collections, no verbs in paths, query parameters for filters and sorting.
- Cancel is a business event: `PATCH status` or `POST /bookings/{id}/cancellation`; pick one and document it.
- Responses are objects, not bare arrays (room to add fields later).
**Teaching cue.** Ask the class to model a gym class reservation system on the whiteboard in 3 minutes, then critique one table.
**Check.** "Why `POST /bookings` and not `POST /createBooking`?"

### 3.2 Methods and status codes (about 10 min)
**Overview.** Safe and idempotent properties from the HTTP semantics spec; the status code families; 4xx means change the request, 5xx means try again may work.
**Key points**
- `GET` safe and idempotent; `PUT` and `DELETE` idempotent; `POST` neither.
- `201` with `Location`; `204`; `400` versus `422` (choose one convention); `401` versus `403`; `409`; `429` with `Retry-After`.
- Idempotent means same server state, not same response.
**Teaching cue.** Show the `201` plus `Location` response from a live local server (the learner chapter has transcripts you can reproduce with any tiny HTTP server).
**Check.** "A second `DELETE` returns `404`. Is `DELETE` still idempotent?" (Yes, state is the same.)

### 3.3 Pagination (about 10 min)
**Overview.** Offset is simple but drifts and gets slow; cursor (keyset) is stable and scales but cannot jump to a page.
**Key points**
- Offset drift: new rows push old ones down, so page 2 repeats items. Use the 10-line demo from the chapter.
- Cursor: opaque token, stable total order (add the unique `id` as a tie-breaker), fetch `limit + 1`.
- Always cap `limit`; total counts are expensive.
**Teaching cue.** Run the drift demo live and ask learners to predict page 2 before the output appears.
**Check.** "Why is ordering only by `created_at` not enough for a cursor?"

### 3.4 Idempotency (about 15 min, the core of the hour)
**Overview.** Two distinct ideas: method idempotency (a property of `PUT`/`DELETE`) and the Idempotency-Key pattern (a protocol that makes a `POST` safe to retry).
**Key points**
- The key belongs to the user's intent, generated once, reused on every retry; a new key per attempt defeats it.
- Server flow: atomic insert on a unique `(caller, key)`; replay stored result; `409` if the first is in progress; `422` if the body differs (needs a stored fingerprint); `400` if a required key is missing.
- The header is an IETF draft (not an RFC when checked); Stripe's rules are one provider's implementation, including expiry after 24 hours for v1.
- A key handles retries; a business constraint (for example no overlapping bookings) handles business rules.
**Teaching cue.** Draw the decision tree (insert succeeded / unique violation then three branches). Show the five-request curl transcript from the chapter. Then ask: "What happens if two identical requests arrive at the same instant?"
**Check.** "Make `POST /bookings` idempotent by switching it to `PUT`: when does that work?" (Only if the client chooses the ID and the URL.)

### 3.5 One error model, versioning, and OpenAPI (about 12 min)
**Overview.** Problem details give every endpoint the same error shape; versioning is mostly additive evolution; the OpenAPI spec is the reviewable contract that a linter can check.
**Key points**
- RFC 9457 members: `type`, `title`, `status`, `detail`, `instance`; media type `application/problem+json`; extension members are allowed and clients must ignore unknown ones.
- Include framework errors; never leak internals; a request ID extension member helps support.
- Additive changes are safe; breaking changes need a version and a deprecation plan.
- In OpenAPI, one reusable `Problem` response, `Idempotency-Key` as a required header parameter, pagination parameters and a page schema with `next_cursor`.
- A linter (for example Spectral) catches errors such as using a 3.1 construct in a 3.0 document; clean lint is not proof the code matches the spec.
**Teaching cue.** Show the lint output from the chapter (one error, three warnings) and ask learners to explain the error before revealing it.
**Check.** "Why return `{"items": [...]}` and not a bare JSON array?"

### 3.6 Debugging drill, Thursday (recap 0.5 h, then drill 0.5 h inside the API lab fixtures)
**Overview.** A layer-by-layer routine: DNS, TCP, TLS, HTTP, application. Learners practise reading evidence, not guessing. Keep it generic; the Breakage 0 faults are separate (W02-T12).
**Key points**
- `curl` exit codes name the layer (6 resolve, 7 connect, 60 certificate, 28 timeout).
- `curl -v` reading order; `-w` timing line shows which stage is slow.
- `openssl s_client -connect host:port -servername name`: check names (SAN), dates, issuer and chain.
- `dig`: NOERROR with answers, NOERROR empty, NXDOMAIN, SERVFAIL; TTL explains stale answers; compare resolvers.
- `-k` is a diagnostic of last resort, never a fix.
**Teaching cue.** Run the three failing curl commands in a row (bad host, closed port, untrusted cert) and have learners name the layer each time before explaining.
**Check.** "What is the first command you run when a customer says the API is down, and what does its result rule out?"

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (copied from the plan) |
|---|---|---|---|
| `W3-L7` API design: resources, pagination, idempotency, errors | 2.5 (2 h Wed 14:15–16:15 plus 0.5 h debugging drill Thu 13:15–13:45) | OpenAPI spec and implementation for the exception tracker | Spec lints clean; POST is idempotent via key (replay gives 1 row); errors follow one model; pagination tested |

The plan's teaching note: "A replayed POST must produce one row." The learner chapter shows the pattern in a different domain and does not give the exception tracker's design. **Instructor only:** the drill uses the lab fixtures; keep fixes high-level and let learners find the layer themselves.

## 5. Common misconceptions and stall points

- **PUT versus idempotency key (plan stall point 4).** Say: "`PUT` is idempotent because the client names the resource. A key makes `POST` retry-safe because the server names the resource." Ask learners to say which one their design uses.
- **New key per retry.** Learners put key generation inside the retry loop. Say: one key per intent.
- **Check-then-insert race.** Two concurrent retries both pass a `SELECT`. Say: the unique constraint is the lock.
- **Replay returning a fresh response.** The replay must return the stored first outcome, not recompute it.
- **Error model drift.** The framework's default 404 or 422 body differs from the custom one. Ask: "What does a request to an unknown path return?"
- **`400` versus `422` debates.** Either is fine if documented and consistent.
- **Spec is lint-clean so it must be right.** Lint checks form; test real responses against the spec.
- **TLS "fix" with `-k`.** Redirect to reading names, dates and chain.

## 6. Checks for understanding

1. Which methods are idempotent per the HTTP specification? *Safe methods, `PUT`, `DELETE`; not `POST`.*
2. What must a server store to detect a key reused with a different body? *A fingerprint (hash) of the first body, with the key.*
3. First attempt with a key is still running; a second arrives. What status? *`409 Conflict` (per the IETF draft).*
4. Why can offset pagination repeat rows? *Inserts before the offset shift later rows down.*
5. Name the media type and three members of problem details. *`application/problem+json`; `type`, `title`, `status` (also `detail`, `instance`).*
6. `curl` exit code 60: which layer, and what do you check first? *TLS; certificate names, dates, issuer/chain via `openssl s_client`.*

## 7. Facilitation notes

- **Format.** Wednesday lab in pairs: one writes the OpenAPI, one the implementation, swap halfway; both run the replay test. Thursday drill: trios, one driver and two readers who name the layer.
- **Escalation ladder.** 0 min: re-read the failing output aloud and name the layer or status code. 10 min: ask a neighbour; write the expected status for the next request on paper. 25 min: floating instructor reviews the error shape or the key table. 40 min: instructor pairs with the learner and writes one failing test together, learner writes the next.
- **Pre-stage.** A scratch Node install for the linter (project-local, not global); `curl`, `dig` and OpenSSL versions checked on lab machines (macOS system `openssl` may be LibreSSL, output differs from OpenSSL 3); a tiny local HTTP server for demos; the lab fixtures for the Thursday drill.
- **Hazards.** Never commit a `-k` flag. Do not use real customer data in fixtures. The linter is installed in a scratch folder, not with `npm install -g`.
- **Cost.** None; the lab runs locally.
- **Tone.** The retry scenario is a network fact, not a user mistake; keep language blameless.

## 8. Sources

Opened while writing (URLs actually fetched):
- https://www.rfc-editor.org/rfc/rfc9457.html
- https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/ (draft 09 when read; not an RFC)
- https://docs.stripe.com/api/idempotent_requests
- https://www.rfc-editor.org/rfc/rfc9110.html (partial; section 9.2.2 statement read, rest of the 565k-character page not read)
- https://spec.openapis.org/oas/latest.html (top-level requirements; latest version shown as 3.2.x on the day read)
- https://github.com/stoplightio/spectral

[Unverified]: the `PATCH` idempotency statement (RFC 5789 not opened); `curl` exit codes 28 and 35 (not re-run); the Spectral `--fail-severity` option (the docs page opened gave only an outline); the RFC 6585 origin of `429` is stated from the fetch summary only.
`tested locally`: the booking-API harness transcripts (create, replay, key reuse, missing key, cursor paging), the offset-drift demo, Spectral 6.16.3 lint runs, `curl` timing and exit codes, `openssl s_client` and `dig` output.
