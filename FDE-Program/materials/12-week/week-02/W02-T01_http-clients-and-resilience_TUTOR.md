# W02-T01 · HTTP clients and resilience — TUTOR GUIDE
> Week 2 · Mon (D6) 09:30–10:30 instruction, 10:30–12:30 lab · 1 h instruction / 2 h lab · Domain D1 (SWF block) · Lab W2-L1
> Learner companion: W02-T01_http-clients-and-resilience_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Set explicit connect and read timeouts on every outbound call and explain the difference.
- Decide which failures to retry (timeouts, 429, 502/503/504) and which not (400, 401, 404, 422), and say why.
- Implement exponential backoff with full jitter and explain the thundering herd with evidence from timestamps.
- Explain idempotency keys and when a retry of a POST is safe.
- Test retry code deterministically (scripted fakes, injected `sleep` and random source).

## 2. Place in the program
- Prerequisites: W01-T04 (Python, pytest fixtures), W01-T03 (HTTP and `curl -v`), W01-T07 (an LLM call is an HTTP contract).
- Later dependencies: W02-T08 (bounded concurrency and checkpointing reuses retries and needs idempotent work), W03-T06 (API design: idempotency keys, one error model), Week 9 (the same timeouts/backoff/budget pattern for LLM calls; say this out loud at the end).
- Kestrel Freight: the exception tracker will call carrier tracking APIs and later an LLM. A client that melts down on 429 breaks the Monday KPI again. Use a carrier "parcel status" API as the worked example (not the lab's fake server).

## 3. Teaching outline

### 3.1 Why calls fail, and why "it might have worked" is the hard part (about 10 min)
Overview: a request is a chain (DNS, connect, TLS, send, wait, read). Every link can hang or fail. A lost response does not tell you whether the server acted.
- Key points: no timeout means waiting minutes; failure is ambiguous (server may have acted); status codes mean the server did answer.
- Cue: draw the six-step chain on the board; ask "at which step is it unsafe to resend a payment?".
- Check: "A read timeout fires on a POST. What do you know, and what do you not know?"

### 3.2 Timeouts: connect versus read (about 10 min)
Overview: `requests` has no default timeout. Connect timeout limits connection setup; read timeout limits the wait between bytes. Tuple form sets both. Pick values from measured latency, not guesses.
- Key points: `timeout=(3.05, 10)`; read timeout is not a wall-clock total, so add your own deadline; `ConnectTimeout` is a `ConnectionError`, `ReadTimeout` is not.
- Cue: live demo: a socket that accepts but never replies produces `ReadTimeout`; point at the exception hierarchy.
- Check: "Why might a 10 s read timeout still let a call run for minutes?"

### 3.3 Which errors to retry (about 10 min)
Overview: retry only if a second attempt can succeed and is safe. Transient (timeouts, 502/503/504) and throttling (429) yes; caller errors (4xx) no.
- Key points: honour `Retry-After` (seconds or HTTP date) but cap it; 500 is a judgement call; retrying a 404 wastes someone's rate limit.
- Cue: give a table with blank "retry?" cells and let learners fill it in pairs, then reveal.
- Check: "Is 422 retryable? Is 503?"

### 3.4 Backoff, jitter and the thundering herd (about 15 min)
Overview: exponential backoff spreads one client's attempts over time but keeps many clients synchronised. Full jitter (`random(0, min(cap, base*2**n))`) desynchronises them.
- Key points: cap and max attempts; jitter flattens peaks rather than removing load; the AWS Architecture Blog "Exponential Backoff And Jitter" is the reference (its body did not render for the author, so verify the formulas on screen before quoting variants); the AWS SDK docs state the full-jitter formula.
- Cue: run the 100-client simulation from the learner chapter (no jitter: 100 retries in one 10 ms bucket; jitter: busiest bucket 20 in the author's run) and plot timestamps. This is the plan's stall point 4: show the herd plot before the lab.
- Check: "If all 100 clients use the same fixed 2 s delay, what does the server see?"

### 3.5 Idempotency and idempotency keys (about 10 min)
Overview: idempotent means twice equals once. GET/PUT/DELETE are idempotent by protocol; POST is not. A key generated once per logical operation lets the server replay the first result.
- Key points: create the key outside the retry loop; a payload mismatch should be rejected (IETF draft suggests 422); many third-party APIs have no keys, so check state first or do not retry.
- Cue: walk through the toy server (charge 500, retry, replay, mismatch); ask where the supervisor's tablet app should create the key.
- Check: "Why is a new key per attempt worse than no key?"

### 3.6 Retry budgets and amplification (about 5 min)
Overview: retries are selfish; bound them with max attempts, a deadline, one retry layer, and optionally a token-bucket quota.
- Key points: 3 retries across 5 layers can multiply load 243x (Builders' Library); circuit breakers exist but add modal behaviour.
- Cue: ask who retries in their current stack (client, SDK, proxy).
- Check: "Name two ways to stop retries making an outage worse."

### 3.7 Testing without waiting (worked example, about 15 min)
Overview: inject the session, `sleep` and `rng`; script the responses; assert call counts and requested waits.
- Key points: `rng=lambda: 1.0` pins the upper bound; fake servers test real exceptions but are slower; seed randomness.
- Cue: live-code the two tests from the learner file. Do not live-code the lab's full flaky-server harness.
- Check: "What would you assert to prove a 404 is never retried?"

### 3.8 Forward look (about 2 min)
One slide: the same pattern returns in Week 9 for LLM calls (429, timeouts, cost of repeated generations), and in W02-T08 for concurrency.

## 4. Labs and project work linked to this topic
- `W2-L1` Resilient API client · D1 · 2 h · Deliverable: HTTP client with timeouts, retries and mocks, tested against a flaky fake server.
- Pass criteria (from the plan): With a fake server returning 30% 429/timeouts all 100 requests succeed; backoff has jitter (verified from timestamps); >=10 tests.

## 5. Common misconceptions and stall points
- "A timeout of 30 means 30 seconds in total." It is per phase; add a deadline.
- "Backoff is enough." Show the herd; jitter is the point.
- "Retry everything, it is harmless." 4xx will not improve; non-idempotent POSTs can duplicate.
- Jitter bug: `random.random() * delay` applied to a delay that already includes a fixed minimum, or a fresh key per attempt (plan stall point 4: no jitter in W2-L1; prediction question "what will the timestamps look like?" helps).
- Learners who catch bare `Exception` hide their own bugs. Insist on specific exceptions.
- Tests that sleep for real: show `sleep=naps.append`.

## 6. Checks for understanding
1. Q: Two timeouts in `requests`? A: Connect (establishing the connection) and read (wait for response data); pass a tuple.
2. Q: Three retryable and three non-retryable conditions? A: Retryable: connect timeout, 429, 503. Not: 400, 401, 404.
3. Q: Full-jitter formula? A: `random_between(0, min(cap, base * 2**attempt))`.
4. Q: Why can a retried POST double-charge? A: A lost response hides whether the server acted; without a key the retry is a new operation.
5. Q: Where is the idempotency key created? A: Once per logical operation, before the first attempt, reused by retries.
6. Q: How do you test backoff without waiting? A: Inject `sleep` and `rng`; assert requested waits.

## 7. Facilitation notes
- Pairing: pairs for the lab; one writes the client, the other writes tests first, swap at the 60-minute mark.
- Escalation ladder: 0 min try alone and read the learner chapter; 10 min ask your pair; 25 min ask the floating instructor with a written question (what I expected, what I saw, what I tried); 40 min instructor pairs with you. Blameless language throughout.
- Pre-stage: Python 3.10+ and a venv with `requests` and `pytest` on every machine; check `pip` works before 09:30. The learner chapter's snippets were tested on Python 3.10 with `requests` 2.34 and `pytest` 8.x; `pytest` 9.2.0 crashed with an internal error in the author's environment, so if you see `INTERNALERROR ... _str_cache` pin `pytest<9`.
- Hazards: a fake server on a fixed port collides between pairs; tell learners to bind port 0. Do not point retry loops at real third-party sites.
- Cost and safety: no AWS used. Never paste real API keys into examples.
- Monday context: 09:00–09:30 is the Customer Lab 1 retry (W01-T10 / W1-L9), so start on time at 09:30.

## 8. Sources
Opened and read:
- https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter
- https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html
- https://requests.readthedocs.io/en/latest/user/advanced/ (Timeouts, Automatic Retries)
- https://www.rfc-editor.org/rfc/rfc9110.html (sections 9.2.2, 10.2.3; partial read)
- https://www.rfc-editor.org/rfc/rfc6585.html
- https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- https://docs.stripe.com/api/idempotent_requests
- https://www.brooker.co.za/blog/2015/03/21/backoff.html (related post only)
- [Unverified] https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/ — page opened but body not rendered; summary comes from search-result excerpts only.
