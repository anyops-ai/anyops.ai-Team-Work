# HTTP clients and resilience: timeouts, retries, jitter and idempotency
> Week 2 · Topic W02-T01 · Read before Monday 09:30 (skim) and again after the lab · About 45 min to read

## What you will learn
- Why every outbound HTTP call needs an explicit timeout, and the difference between a connect timeout and a read timeout.
- Which failures are worth retrying (timeouts, 429, 502/503/504) and which are not (400, 401, 404), and why.
- How exponential backoff with full jitter works, and what a "thundering herd" is.
- How idempotency keys make it safe to retry a request that creates something (a charge, an order, a ticket).
- Why retries need a budget (maximum attempts, a deadline, a retry quota) so they do not make an outage worse.
- How to test retry code without waiting for real sleeps and without a real flaky server.

## Why this matters for a Forward Deployed Engineer
Imagine Kestrel Freight's exception tracker (the system you will build over Weeks 3-4) calls a carrier's tracking API every few minutes to find out whether a parcel was delivered. On a bad Monday the carrier starts answering "429 Too Many Requests" to everyone. A naive client that retries immediately, in a tight loop, from forty worker processes makes the carrier's problem worse, gets Kestrel's API key blocked, and leaves the Monday on-time KPI wrong again. A client that waits a random, growing amount of time between attempts, gives up after a bounded effort, and never double-books a shipment on retry degrades gracefully instead. As an FDE you sit between your customer's systems and third-party APIs you do not control, so you will be judged on how your code behaves when the other side is slow, rate-limited, or down. The same pattern comes back in Week 9, when the "API" is an LLM provider that rate-limits and sometimes fails.

## Before you start
- Python basics, `pip`, and a virtual environment (Week 1, W01-T04 `python-for-ops-types-pydantic-pytest`).
- Comfort reading HTTP status codes and headers with `curl -v` (Week 1, W01-T03 `linux-and-the-network-from-the-shell`).
- Calling an LLM or any API over HTTP as a contract (Week 1, W01-T07 `calling-an-llm-over-http-structured-outputs`).
- The snippets here use the third-party `requests` library. Install it in a virtual environment, never globally: `python3 -m venv .venv && .venv/bin/pip install requests pytest`.

Snippet labels: `tested locally` means the code was run on a laptop (Python 3.10, `requests` 2.34, `pytest` 8.x) and behaved as shown. `illustrative` means it was not run.

---

## 1. A request can fail in many places

An HTTP call is not one event. It is a chain, and each link can fail in a different way:

```text
 your code
    |  1. DNS lookup              -> fails: name does not resolve
    |  2. TCP connect (SYN)       -> fails: nothing answers, or connection refused
    |  3. TLS handshake (https)   -> fails: bad certificate, protocol mismatch
    |  4. send request            -> fails: connection reset
    |  5. WAIT for the response   -> fails: server is slow or stuck (read timeout)
    |  6. read status + body      -> fails: connection dropped half way
    v
 status code (200, 429, 503, ...) = the server DID answer. Now decide: success, retry, or give up.
```

Two ideas follow from this picture.

1. **Steps 1-6 can hang.** Without a timeout your program waits as long as the operating system allows, which can be minutes. One hung call in a loop of 500 items is a stuck job.
2. **A failure does not tell you whether the server acted.** If the connection dies at step 5 or 6, the server may have processed your request and the answer was lost on the way back. This is the root of the idempotency problem in section 5.

## 2. Timeouts: connect versus read

A **timeout** is a limit on how long you wait before giving up. Two of them matter most.

| Timeout | What it limits | Typical cause when it fires | Sensible size |
|---|---|---|---|
| **Connect timeout** | Time to establish the TCP connection (steps 2-3) | Host down, firewall silently dropping packets, wrong route | Short: a few seconds |
| **Read timeout** | Time to wait for the server to send data after the request is sent (step 5) | Server overloaded, slow query behind the API | Based on the API's real latency, often 5-30 s |

The `requests` documentation says: "By default, requests do not time out unless a timeout value is set explicitly. Without a timeout, your code may hang for minutes or more." A single number applies to both; a tuple sets them separately:

```python
# tested locally (requests 2.34)
import requests

requests.get("https://carrier.example/api/parcels/P1", timeout=5)          # 5 s connect AND 5 s read
requests.get("https://carrier.example/api/parcels/P1", timeout=(3.05, 10)) # connect 3.05 s, read 10 s
```

The docs suggest connect timeouts "slightly larger than a multiple of 3", the default TCP retransmission window; hence 3.05.

Two catches from the same page:
- The read timeout is the time **between bytes**, not the total time. A server that dribbles one byte every 9 seconds never trips a 10-second read timeout. If you need an upper bound on the whole operation, enforce your own **deadline** (section 6).
- If a hostname resolves to several addresses, the connect timeout applies to **each** address in turn, so an unresponsive host with IPv4 and IPv6 addresses can take about twice as long.

Python's exception classes mirror the two timeouts (output from a local run):

```text
ConnectTimeout -> ConnectionError -> Timeout -> RequestException -> OSError
ReadTimeout    -> Timeout         -> RequestException -> OSError
```

Notice that `ConnectTimeout` is also a `ConnectionError`, but `ReadTimeout` is not. If you write `except requests.ConnectionError` you will miss read timeouts. Catch `requests.Timeout` and `requests.ConnectionError` together, as the examples below do.

**How to choose values.** The AWS Builders' Library suggests deriving a timeout from the downstream service's latency percentile: if the 99.9th-percentile latency is 400 ms, a 1 s timeout gives roughly a 0.1% false-timeout rate. Too high wastes resources waiting; too low can trigger retry storms. When you do not know the latency, measure it first (`curl -w '%{time_total}\n' -o /dev/null -s URL` a few dozen times), then choose.

## 3. Which failures to retry

A retry is worth it only when a second attempt has a realistic chance of succeeding and is safe to repeat.

| Situation | Retry? | Why |
|---|---|---|
| Connect timeout, connection refused/reset | Yes | Transient network or restarting server |
| Read timeout | Yes, **if the request is idempotent** (section 5) | The server may or may not have acted |
| 429 Too Many Requests | Yes, after waiting | You are being rate-limited; honour `Retry-After` if present |
| 503 Service Unavailable | Yes | Overload or maintenance |
| 502 Bad Gateway, 504 Gateway Timeout | Yes | A proxy in front of the service could not get an answer |
| 500 Internal Server Error | Maybe | Often a bug, sometimes transient. Cap attempts low |
| 400, 401, 403, 404, 422 | **No** | The request is wrong or you are not allowed; repeating cannot fix it |
| 2xx | Done | |

The standards agree. RFC 6585 defines 429 as "the user has sent too many requests in a given amount of time" and says a `Retry-After` header may tell the client how long to wait. RFC 9110 defines `Retry-After` with two formats: a number of seconds (`120`) or an HTTP date (`Fri, 31 Dec 1999 23:59:59 GMT`). A robust client handles both; a simple one handles seconds and falls back to its own backoff otherwise.

Do not retry what cannot change. A 404 for a parcel that does not exist will still be a 404 on the fifth try, and you will have wasted four calls against someone's rate limit. The AWS SDK follows the same split: it classifies errors as transient, throttling, or non-retryable, and returns non-retryable ones (for example `AccessDeniedException`, `ValidationException`) immediately.

## 4. Backoff and jitter

### 4.1 Backoff
**Backoff** means waiting between attempts, and **exponential backoff** means the wait grows each time: 0.2 s, 0.4 s, 0.8 s, 1.6 s... The reasoning is that a server that is still failing after a short wait probably needs longer to recover, and waiting longer reduces the load you add. Put a **cap** on the wait (for example 10 s) so attempt 12 does not sleep for an hour, and a limit on the **number of attempts**, because capped backoff still hits the server at a steady rate forever.

### 4.2 The thundering herd
Suppose 100 workers all hit a rate limit at the same instant. With plain exponential backoff every worker sleeps exactly 0.2 s, then all 100 retry **at the same instant**, collide again, sleep exactly 0.4 s, and so on. The server sees spikes of 100 requests with silence in between. Backoff alone spreads attempts out over time for one client but keeps all clients synchronised with one another. That synchronised spike is the **thundering herd**.

**Jitter** is randomness added to the wait. It spreads the herd out. The AWS Architecture Blog post "Exponential Backoff And Jitter" (Marc Brooker) is the classic reference; its summary is that exponential backoff alone is not enough to prevent both wasted time and wasted effort, and that adding jitter cut the call count by more than half in its simulation with 100 contending clients.

### 4.3 Full jitter
The simplest and widely used variant is **full jitter**: pick the wait uniformly at random between zero and the capped exponential value.

```text
sleep = random_between(0, min(cap, base * 2 ** attempt))
```

This matches the formula in the AWS SDKs' documentation for their standard retry mode, which states `delay = random(0, 1) x min(20,000 ms, base_delay x 2^retry)`, with a base of 50 ms for transient errors and 1,000 ms for throttling errors. (That page notes that the behaviour it describes requires opting in with an environment variable until it becomes the default; read it before relying on specific numbers.)

```python
# tested locally
import random

def full_jitter(attempt, base=0.2, cap=10.0, rng=random.random):
    """Wait time in seconds before retry number `attempt` (0 for the first retry)."""
    return rng() * min(cap, base * 2 ** attempt)
```

Let us measure the herd instead of just believing it. This simulation gives 100 clients four retries each and counts how many retries land in the busiest 10 ms bucket:

```python
# tested locally: pure arithmetic, no network
import random
from collections import Counter
random.seed(3)
N, BASE, CAP = 100, 0.1, 5.0

def schedule(jitter, rounds=4):
    out = []
    for _ in range(N):
        t, ts = 0.0, []
        for a in range(rounds):
            d = min(CAP, BASE * 2 ** a)
            t += random.random() * d if jitter else d
            ts.append(t)
        out.append(ts)
    return out

for jitter in (False, True):
    c = Counter(round(t, 2) for ts in schedule(jitter) for t in ts)   # 10 ms buckets
    print("jitter" if jitter else "no jitter", "busiest 10ms bucket:", max(c.values()),
          "retries; buckets used:", len(c))
```

Output from a local run:

```text
no jitter busiest 10ms bucket: 100 retries; buckets used: 4
jitter busiest 10ms bucket: 20 retries; buckets used: 106
```

Notice that without jitter all 100 clients retry in the same instant, four times in total. With jitter the busiest 10 ms bucket holds 20 retries (the first retry of every client lands inside the same 0-100 ms window, so some bunching remains) and the load is spread over 106 buckets. Jitter does not remove load; it flattens the peaks, which is what a recovering server needs.

If you plot retry timestamps, no jitter looks like a comb of tall spikes and full jitter looks like a low, smeared cloud. That plot is the quickest way to convince a sceptical reviewer.

### 4.4 Other jitter variants, and what to trust
The same blog post compares other variants, such as "equal jitter" (keep half the exponential wait, randomise the other half, so sleeps never get very short) and "decorrelated jitter" (each wait is based on the previous wait). **[Unverified]** The blog's article body would not render in my fetch tool, so I could not copy their formulas or charts; I only confirmed the post's existence and summary from search-result excerpts and the Builders' Library article. For this program, full jitter is enough.

### 4.5 Server-directed waits
If a response carries `Retry-After: 30`, the server is telling you what it wants. Prefer it over your own computed backoff, but still cap it (a buggy or hostile server could say `86400`) and still stop after the maximum attempts. Some AWS services use an `x-amz-retry-after` header in milliseconds, which the SDK clamps to a window around its computed backoff.

## 5. Idempotency and idempotency keys

### 5.1 Idempotent operations
An operation is **idempotent** if doing it twice has the same effect as doing it once. Setting a field to `"delivered"` is idempotent. "Add 500 to the balance" is not. RFC 9110 classifies the HTTP methods: `GET`, `HEAD`, `OPTIONS`, `TRACE`, `PUT` and `DELETE` are idempotent by definition of the protocol; `POST` and `PATCH` are not guaranteed to be. The RFC says a client should not automatically retry a non-idempotent request unless it knows the request is actually idempotent or can confirm the original was never applied. (It also notes that real clients sometimes guess and retry POST anyway, which is exactly how double charges happen.)

Note that the protocol only says what a method **should** mean. A badly designed `GET /refund?id=7` that issues a refund is still dangerous to retry. Read the API's documentation.

### 5.2 The problem: lost responses
You send `POST /charges {"amount": 500}`. The server charges the card and writes the response, but the connection drops before you read it. You get a read timeout. Was the card charged? You cannot tell. Retrying risks a double charge; not retrying risks losing the order.

### 5.3 The solution: idempotency keys
The client generates a unique random **idempotency key** once per *logical operation* and sends it with the request (conventionally in an `Idempotency-Key` header). The server stores the first result under that key. A retry with the same key returns the stored result and does not repeat the work. Stripe's API documentation describes this: it saves the status code and body of the first request made with a key and returns the same response to retries, suggests V4 UUIDs as keys, and errors if a retry arrives with different parameters than the original.

A toy in-memory server shows the logic:

```python
# tested locally
import uuid, hashlib, json

class PaymentsAPI:
    """Toy server-side idempotency store (in memory)."""
    def __init__(self): self.store = {}; self.charges = 0
    def post_charge(self, key, body):
        fp = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
        if key in self.store:
            old_fp, resp = self.store[key]
            if old_fp != fp:
                return 422, {"error": "key reused with different payload"}
            return resp                      # replay the saved answer, do NOT charge again
        self.charges += 1
        resp = (201, {"charge_id": self.charges, "amount": body["amount"]})
        self.store[key] = (fp, resp)
        return resp

api = PaymentsAPI()
key = str(uuid.uuid4())                      # generated ONCE per logical operation
print(api.post_charge(key, {"amount": 500}))
print(api.post_charge(key, {"amount": 500}))  # the client's retry after a lost response
print(api.post_charge(key, {"amount": 900}))  # a bug: same key, other payload
print("charges made:", api.charges)
```

```text
(201, {'charge_id': 1, 'amount': 500})
(201, {'charge_id': 1, 'amount': 500})
(422, {'error': 'key reused with different payload'})
charges made: 1
```

What to notice:
- The key is created **before** the first attempt and **reused** by every retry of that operation. Creating a fresh key inside the retry loop defeats the whole mechanism.
- A new logical operation (a different parcel) gets a new key.
- The server compares a fingerprint of the payload, so a bug that reuses a key for different data is caught instead of silently returning the wrong answer.

The IETF has an Internet-Draft for a standard `Idempotency-Key` header (`draft-ietf-httpapi-idempotency-key-header`). It is a draft, not a finished RFC, when I read it. It suggests answering a retry that arrives while the original is still running with 409, and a key reused with a different payload with 422. Real APIs differ in details (how long keys are kept, which endpoints accept them), so always read the provider's documentation. Many third-party APIs do **not** support idempotency keys at all; then you must either avoid retrying non-idempotent calls, or first check state (for example `GET` the order by your own reference) before re-sending.

If you build an API yourself (you will, in Week 3), supporting an idempotency key on every `POST` that creates something is one of the cheapest ways to make your clients' lives better.

## 6. Retry budgets: bounding the damage

Retries are, in the Builders' Library's words, "selfish": they spend more of the server's capacity to improve your own chance of success. If every client does it during an overload, the extra load can keep the server down. So bound them.

1. **Maximum attempts.** Three to five attempts is typical. After that, raise a clear error and let the caller decide.
2. **A deadline.** A budget of attempts is not a budget of time. If the user is waiting, say "give up after 20 seconds in total" and stop even if attempts remain. Check `time.monotonic()` against a start time.
3. **Retry at one layer only.** Retries multiply across layers. The Builders' Library gives the example of three retries at each of five layers, which multiplies load on the bottom layer by 243. If your code retries and the SDK underneath also retries, you have two layers. Decide who owns retries.
4. **A retry quota (token bucket).** The client holds a bucket of retry "tokens". Each retry spends some; each success refills a little. When the bucket is empty the client stops retrying and fails fast. The AWS SDK's standard mode uses this: according to its documentation, a bucket of 500 tokens, a cost of 14 per transient-error retry and 5 per throttling retry, 1 token refilled for a first-try success. You do not need to copy those numbers; copy the idea. During a sustained outage the client stops adding load by itself.
5. **Circuit breakers** stop calling a dependency after an error threshold and probe occasionally. The Builders' Library cautions that they add modal behaviour that is hard to test and can lengthen recovery, and prefers local retry limits. Know the term; reach for retry budgets first.

### 6.1 A minimal retry loop
Putting sections 2-5 together for a read-only call (a `GET`, so safe to retry):

```python
# tested locally (with the scripted fake in section 7)
import random, time
import requests

RETRYABLE = {429, 502, 503, 504}

def full_jitter(attempt, base=0.2, cap=10.0, rng=random.random):
    return rng() * min(cap, base * 2 ** attempt)

def fetch_parcel_status(parcel_id, *, session, max_attempts=4,
                        timeout=(3.05, 10), sleep=time.sleep, rng=random.random):
    url = f"https://carrier.example/api/parcels/{parcel_id}"
    for attempt in range(max_attempts):
        try:
            resp = session.get(url, timeout=timeout)
        except (requests.ConnectTimeout, requests.ReadTimeout, requests.ConnectionError):
            resp = None                       # network-level failure: retryable for a GET
        if resp is not None and resp.status_code not in RETRYABLE:
            resp.raise_for_status()           # 404/400/401 -> raise now, never retry
            return resp.json()
        if attempt == max_attempts - 1:
            raise RuntimeError(f"carrier API still failing after {max_attempts} attempts")
        sleep(full_jitter(attempt, rng=rng))
```

Look at what is deliberately **injectable**: the HTTP `session`, the `sleep` function and the random number generator `rng`. That is what makes the loop testable. It is also deliberately incomplete: it ignores `Retry-After`, has no overall deadline, records no timing evidence and handles only `GET`. Closing those gaps is part of doing real work with it.

### 6.2 The library alternative
`requests` can retry through `urllib3`. Its own documentation shows mounting an `HTTPAdapter` with `Retry(total=3, backoff_factor=0.1, status_forcelist=[502, 503, 504], allowed_methods={'POST'})`. That is convenient, but check what it does before trusting it: whether it jitters, whether it honours `Retry-After`, which methods it retries by default, and that setting `allowed_methods={'POST'}` (as in that docs example) retries a non-idempotent method, which is only safe with idempotency keys. Writing the loop once by hand is the best way to understand what a library is doing for you.

## 7. Testing retry code

Retry code is notoriously under-tested because it is slow (real sleeps) and random (real failures). Three tricks fix both.

**Trick 1: scripted fakes.** Replace the HTTP session with an object that returns a prepared list of responses and exceptions, one per call. No network, deterministic.

**Trick 2: inject `sleep` and `rng`.** Pass `sleep=naps.append` and `rng=lambda: 1.0` so the test records the requested waits instead of sleeping, and `1.0` pins the jitter to the top of each window.

**Trick 3: assert on behaviour, not just the result.** How many calls were made? What waits were requested? Was a 404 sent exactly once?

```python
# tested locally (pytest 8.x)
class FakeResp:
    def __init__(self, status, body=None): self.status_code, self._b = status, body or {}
    def json(self): return self._b
    def raise_for_status(self):
        if self.status_code >= 400: raise requests.HTTPError(f"{self.status_code}")

class ScriptedSession:
    def __init__(self, *script): self.script, self.calls = list(script), 0
    def get(self, url, timeout):
        self.calls += 1
        item = self.script.pop(0)
        if isinstance(item, Exception): raise item
        return item

def test_recovers_after_429_and_timeout():
    s = ScriptedSession(FakeResp(429), requests.ReadTimeout(), FakeResp(200, {"status": "delivered"}))
    naps = []
    assert fetch_parcel_status("P1", session=s, sleep=naps.append, rng=lambda: 1.0) == {"status": "delivered"}
    assert s.calls == 3 and naps == [0.2, 0.4]          # rng=1.0 -> the upper bound of each window

def test_404_is_not_retried():
    s = ScriptedSession(FakeResp(404))
    try: fetch_parcel_status("nope", session=s, sleep=lambda d: None)
    except requests.HTTPError: pass
    assert s.calls == 1
```

Both tests passed in a local run in 0.05 s.

**Testing at a different level: a fake server.** Scripted fakes check your logic; they cannot check that the real library raises the exception class you expect on a real socket. For that, run a tiny local HTTP server (Python's `http.server` in a thread, bound to `127.0.0.1` and port `0` so the OS picks a free port) that returns 429 or sleeps longer than your read timeout. When I tried this locally, a server that accepted a connection and never answered made `requests.get(..., timeout=(1, 0.5))` raise `ReadTimeout` after 0.5 s, exactly as the docs promise. Use fake servers sparingly (they are slower and flakier than scripted fakes) and seed any randomness so a failure can be replayed.

**Testing the jitter itself.** A test with `rng=lambda: 1.0` checks the upper bound and cap; `rng=lambda: 0.0` checks the lower bound. To check *randomness* you can record real timestamps of requests arriving at a fake server and assert that the gaps between retries are not all equal. (Think about how many samples you would need before you would believe it.)

## 8. Where this returns

- **Week 2, bounded concurrency (W02-T08):** a pool of workers all retrying at once is exactly the herd, and retries inside a checkpointed batch must not duplicate work. Idempotency keys and checkpoints solve two halves of the same problem.
- **Week 3, API design (W03-T06):** you will design the server side, including idempotency keys and one consistent error model.
- **Week 9, LLM calls:** model providers rate-limit (429) and occasionally return server errors or time out on long generations. The same timeouts, full-jitter backoff, retry budget and "retry only what is safe" rules apply. A generation request is not obviously idempotent (it costs money and can return different text each time), so budgets matter more, not less. Read the provider's documentation for its specific error codes and rate-limit headers; do not guess.

## Common mistakes and how to avoid them
- **No timeout at all.** `requests` will wait indefinitely by default. Always pass `timeout=`.
- **One timeout number for everything.** A 60 s connect timeout is a very long wait for a host that is down. Use a tuple.
- **Retrying everything.** Retrying a 400 or 404 is pure waste; retrying a non-idempotent POST can duplicate real-world effects.
- **Sleeping a fixed time.** `time.sleep(1)` in a retry loop across many workers recreates the herd.
- **Generating the idempotency key inside the retry loop.** Each attempt looks like a new operation. Create it once, outside the loop.
- **Unbounded retries or no deadline.** A client that retries "until it works" turns a one-minute outage into an all-day one.
- **Retries at every layer.** Count the layers (your code, the SDK, the proxy). Retries multiply.
- **Tests that really sleep.** A test suite that waits tens of seconds gets skipped. Inject `sleep`.
- **Catching bare `Exception`.** You will swallow your own bugs. Catch the specific network exceptions.

## Try it yourself
1. **Timeout types.** In a Python shell, start a socket that accepts a connection but never replies (`socket.socket(); bind(("127.0.0.1", 0)); listen()`), and call `requests.get(url, timeout=(1, 0.5))`. Which exception do you get, and after how long? A good answer: `ReadTimeout` after about 0.5 s, because the TCP connect succeeded (the OS accepts into the listen queue) and only the wait for a reply failed.
2. **Classify.** For each, say retry or not, and why: (a) 503 with `Retry-After: 2` on a GET; (b) 422 on a POST; (c) read timeout on `POST /orders` with no idempotency key; (d) 429 with no `Retry-After`; (e) connection refused on a GET. A good answer: (a) yes, wait about 2 s (capped); (b) no, the payload is invalid; (c) not automatically, because the order may exist, so check state first or add a key; (d) yes with full jitter; (e) yes, a few times.
3. **Compute the window.** With `base=0.5`, `cap=8`, what is the maximum possible wait before retries 0, 1, 2, 3, 4, 5? A good answer: 0.5, 1, 2, 4, 8, 8 (retry 4 reaches the cap exactly, 0.5 x 16 = 8; retry 5 would be 0.5 x 32 = 16, which is capped to 8).
4. **Write one more test.** Using the `ScriptedSession` idea, write a test that a client given four consecutive 503s and `max_attempts=4` raises an error after exactly 3 requested sleeps. A good answer asserts `len(naps) == 3` (no sleep after the final failed attempt) and that `s.calls == 4`.
5. **Idempotency thought experiment.** A supervisor's tablet app retries "submit exception note" when the network drops. Describe what could go wrong without a key, and where the key should be created. A good answer: duplicate notes in the spreadsheet; create the key when the supervisor taps Submit, store it with the pending note, and reuse it for every resend.

## Self-check
1. Why does `requests.get(url)` without `timeout` risk hanging a batch job, and what two timeouts exist?
2. Name three response conditions you would retry and three you would not.
3. What is a thundering herd, and why does exponential backoff alone not prevent it?
4. Write the full-jitter formula and say what `cap` is for.
5. Why must the idempotency key be generated outside the retry loop?
6. What happens at the server if a client reuses a key with a different payload?
7. Give two ways to keep retries from making an outage worse.
8. How can you test that a 404 is not retried without a network or a real sleep?

<details>
<summary>Answers</summary>

1. By default `requests` waits indefinitely. The connect timeout limits establishing the connection; the read timeout limits the wait between bytes from the server (in practice, the time to first byte).
2. Retry: connect timeout, 429, 503 (also 502/504, read timeout for idempotent requests). Do not retry: 400, 401/403, 404, 422.
3. Many clients that fail together retry together. Plain exponential backoff gives every client the same wait, so they stay synchronised and hit the server in waves. Jitter randomises the waits to break the synchronisation.
4. `sleep = random_between(0, min(cap, base * 2 ** attempt))`. The cap stops waits growing without bound.
5. Because the key must identify the logical operation. A new key per attempt makes the server see each retry as a new operation, which defeats deduplication.
6. A well-built server detects the mismatch (for example by fingerprinting the payload) and rejects the request (the IETF draft suggests 422) instead of returning the old result.
7. Any two of: maximum attempts, an overall deadline, retrying at one layer only, a retry quota or token bucket, honouring `Retry-After`, circuit breaking.
8. Use a scripted fake session that returns a 404 once, inject a no-op `sleep`, and assert the fake was called exactly once.

</details>

## Glossary
- **Connect timeout**: maximum time to establish the TCP (and TLS) connection.
- **Read timeout**: maximum time to wait between bytes of the response, in practice for the first byte.
- **Backoff**: waiting between retry attempts; exponential backoff doubles the wait each time.
- **Cap**: the upper bound on a single wait.
- **Jitter**: randomness added to waits to desynchronise clients.
- **Full jitter**: wait chosen uniformly from 0 up to the capped exponential value.
- **Thundering herd**: many clients acting at the same moment and overloading a service.
- **Idempotent**: doing it twice has the same effect as doing it once.
- **Idempotency key**: a client-generated unique value that lets a server recognise and deduplicate retries.
- **Retry budget / quota**: a limit on total retry effort (attempts, time, or tokens).
- **Retry amplification**: retries at several layers multiplying load.
- **Circuit breaker**: stops calling a failing dependency for a while.
- **Deadline**: a total time limit across all attempts.

## Further reading
All opened while writing this chapter unless marked.
- Timeouts, retries, and backoff with jitter (AWS Builders' Library): https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter (the best single article on this topic: timeouts, retry amplification, token buckets, idempotency).
- Exponential Backoff And Jitter (AWS Architecture Blog): https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/ **[Unverified: the page loaded but the article body did not render in my tool, so this chapter relies on search-result excerpts for its summary]**. Read it for the charts.
- AWS SDKs and Tools, Retry behavior: https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html (a worked, precise production retry policy: error classes, full-jitter formula, token bucket numbers).
- Requests, Advanced usage (Timeouts, Automatic Retries): https://requests.readthedocs.io/en/latest/user/advanced/#timeouts (authoritative on connect versus read timeouts).
- RFC 9110, HTTP Semantics (section 9.2.2 Idempotent Methods, section 10.2.3 Retry-After): https://www.rfc-editor.org/rfc/rfc9110.html (the standard definitions).
- RFC 6585 (status 429): https://www.rfc-editor.org/rfc/rfc6585.html (short; defines Too Many Requests).
- Stripe, Idempotent requests: https://docs.stripe.com/api/idempotent_requests (a widely copied real-world idempotency key design).
- IETF Internet-Draft, The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/ (shows where standardisation stands; it is a draft).

## How this connects to your lab
In `W2-L1` (Resilient API client, 2 h) you build an HTTP client with timeouts, retries and mocks, and you test it against a flaky fake server. The measurable goals are that every request still succeeds when the server fails a share of the time, that your backoff has jitter you can show from timestamps, and that you have a real test suite. This chapter gave you the building blocks and the testing tricks; the lab asks you to assemble them into a client you would trust, decide what your client should and should not retry, and produce evidence rather than assertions. The snippets above are deliberately smaller than what the lab needs, so treat them as ideas to build on, not code to paste.
