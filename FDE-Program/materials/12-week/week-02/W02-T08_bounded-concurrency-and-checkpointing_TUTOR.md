# W02-T08 · Bounded concurrency and checkpointing — TUTOR GUIDE
> Week 2 · Thu 13:15–15:15 (lab slot, 2 h `W2-L9`; the plan schedules no separate instruction slot, see section 7) · SWF block · Domain D1
> Learner companion: W02-T08_bounded-concurrency-and-checkpointing_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Distinguish concurrency from parallelism and say which an I/O-bound batch job needs.
- Choose between asyncio and a thread pool for a given library, and cap calls in flight with a semaphore or bounded queue.
- Explain backpressure, and separate a concurrency limit from a rate limit.
- Put jittered retries inside a worker and record permanent failures without stopping the run.
- Build a checkpoint (SQLite or append-only log) so a run can resume, and explain why a stable item key is required.
- State what "zero duplicate calls" can and cannot mean after a hard crash, and measure throughput against a sequential baseline.

## 2. Place in the program
- Builds on W02-T01 (timeouts, backoff with jitter, idempotency keys, mocking a flaky server) and W01-T04 (Python, tests).
- Feeds W02-T11 (recovery and measurement mindset), Week 5 to 6 data and pipeline work, and Week 9 (LLM batch calls reuse bounded concurrency, retries and checkpointing against rate limits).
- Kestrel Freight: a backfill of historical delivery notes through a parsing service. The learner chapter uses delivery-note files as its example domain; the lab uses a different item set.

## 3. Teaching outline (about 15 min framing, then lab)

### 3.1 Why bounded and why resumable (3 min)
Overview: a job that calls an API per item is I/O-bound; overlap the waiting, but cap it; and make it restartable because it will be interrupted.
- Sequential: one item at a time, mostly idle. Unbounded: service overload and memory. Bounded: N in flight.
- Rule of thumb: ceiling is roughly calls in flight divided by time per call.
Teaching cue: draw two timelines, sequential versus 10 overlapping calls; mark the ceiling.
Check: With 80 ms calls and 16 in flight, what is the ceiling? (About 200 per second.)

### 3.2 asyncio, threads, semaphore (4 min)
Overview: an event loop switches tasks at `await`; threads let blocking libraries overlap; a semaphore is a permit counter capping what is inside a block.
- `async with sem:` is the documented preferred form; `asyncio.Semaphore` is not thread-safe.
- Blocking calls in a coroutine freeze everything; `asyncio.to_thread` is the escape.
- Python version matters: `TaskGroup` and `asyncio.timeout` need 3.11 or later; check the lab environment.
Teaching cue: live-code ten lines with a fake `sleep` service, print `max_in_flight`, then remove the semaphore and watch it jump.
Check: Why can 10,000 coroutines exist but only 10 call the service?

### 3.3 Queue, backpressure, rate limit (3 min)
Overview: worker pool plus bounded queue gives backpressure; a rate limit controls starts per second, a concurrency limit controls overlap; they are different.
Teaching cue: one slide: producer, bounded queue, workers; ask where the producer waits when the queue is full.
Check: A service allows 20 requests per second and 50 concurrent connections. Which tools enforce each?

### 3.4 Retries inside workers and the stable key (3 min)
Overview: retry transient errors with jittered exponential backoff; permanent errors become recorded failures; without a stable item key, resume cannot know what is done.
- Good keys: source ID, filename plus content hash. Bad: index, `uuid4`, timestamp.
- Checkpoint after success gives at-least-once; repeats are bounded by the worker count.
Teaching cue: ask learners to name a stable key for "a folder of PDFs that other people rename".
Check: Why does marking done before the call risk losing items?

### 3.5 What "zero duplicate calls" means (2 min)
Overview: between call and checkpoint there is always a window; a hard kill leaves up to N items in that window. A learner must decide and state how in-flight items are handled (idempotency key, started-record plus reconciliation, graceful shutdown for planned stops).
Teaching cue: do not give the answer; ask each pair to write a one-sentence definition of "duplicate" they will test against.
Check: If you kill the process exactly after a multiple of the batch size, why can a duplicate test pass for the wrong reason?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L9` Bounded concurrency and checkpointing | 2 | Script that processes 500 items with a semaphore, retries and checkpoints | Crash mid-run, resume with zero duplicate calls (from logs); throughput >=5x sequential |

Instructor only: the criterion "zero duplicate calls" is ambiguous for calls in flight at a hard crash. Decide before the lab how it will be checked: for example a crash that is injected at a controlled point, a defined treatment of in-flight items, or a tolerance, and tell learners the checking rule in the first 15 minutes. In a local test with 8 workers and a hard kill, 5 of 100 items were called twice; with a kill at an exact multiple of the batch size, zero were. Also pre-build the flaky fake service the lab uses and make sure its call log records every call.

## 5. Common misconceptions and stall points
- "More workers is always faster." Past the service's limit it gets slower (429s, timeouts); measure.
- "asyncio runs in parallel." One thread, cooperative switching; CPU-bound work does not speed up.
- "`time.sleep` in an async function is fine." It freezes the loop.
- "Resume means skipping items by index." Reordering breaks it; use a stable key.
- "A passing crash test proves it." One lucky kill point proves little; try several.
- Learners checkpoint in memory only; a crash erases it. Point them to SQLite or a flushed log.
- Retry loop without jitter shows as synchronised bursts (cross-link plan stall point 4: show the timestamp plot).
- Python 3.10 versus 3.11: `TaskGroup` unavailable on 3.10; use `gather` there.

## 6. Checks for understanding
1. Concurrency versus parallelism? *Overlapping waiting versus running simultaneously on multiple cores; an API batch needs concurrency.*
2. What does `Semaphore(10)` bound? *Coroutines inside the guarded block at once; not the per-second rate.*
3. What is backpressure? *A full bounded queue makes the producer wait.*
4. Name a stable and an unstable item key. *Content hash or source ID; uuid4, index, timestamp.*
5. Why can a hard crash cause repeated calls even with a checkpoint? *The window between call and checkpoint; at most N items.*
6. How do you show speed-up honestly? *Same input and service, a sequential baseline, repeated runs, setup stated.*

## 7. Facilitation notes
- Scheduling gap: the plan lists this block as a 2 h lab only. Take about 15 minutes at the start for the framing above (it is taken out of lab time), and tell learners the learner chapter should be read beforehand or during. Consider assigning the reading before Thursday.
- Pairing: pairs; one writes the worker code, one writes the crash-and-verify procedure (they own the log evidence). Swap at the 60-minute mark.
- Escalation ladder: 0 min print the in-flight counter and log the calls; 10 min ask your pair; 25 min post a good-issue message with the log excerpt; 40 min instructor. Praise "I can prove it from the log".
- Hazards: unbounded gather against the fake service; shared mutable state in threads; SQLite connection used from several threads (it is single-thread by default in Python's `sqlite3`); in-memory checkpoint; logs that are not flushed before a kill; machine sleep ruining timings.
- Cost and safety: no AWS and no real API calls; everything runs against the fake service locally. If an LLM or real API is used later, remind learners about rate limits and cost.
- Pre-stage: the fake flaky service, a call-log convention (append-only, one line per call start), a sequential baseline script, and the Python version check.
- Tone: blameless; a duplicate in the log is evidence, not failure.

## 8. Sources
Opened and read during preparation (December 2026):
- https://docs.python.org/3/library/asyncio-sync.html
- https://docs.python.org/3/library/asyncio-task.html
All code in the learner chapter was run locally on Python 3.10.0 (standard library only) against a fake service: bounded semaphore run (7.6x speedup on 200 items), thread pool run, queue backpressure run, minimum-interval rate limiter, SQLite checkpoint with a hard-kill experiment (105 calls for 100 items at kill point 43), torn-line log load.

[Unverified]: the statement that standard CPython threads do not run Python bytecode on several cores at once (not checked against a current doc; free-threaded builds exist); `concurrent.futures`, `sqlite3` and `hashlib` behaviours were relied on from experience and local testing, not from opened docs.
