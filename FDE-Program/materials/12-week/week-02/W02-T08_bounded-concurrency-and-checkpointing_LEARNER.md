# Bounded concurrency and checkpointing: batch jobs that go fast and survive a crash

> Week 2 · Topic W02-T08 · Read before/after: read sections 1 to 4 before Thursday 13:15, the rest before or during the lab · About 60 min to read

## What you will learn

- The difference between concurrency and parallelism, and which one an I/O-heavy batch job needs.
- When to choose `asyncio` and when to choose threads, at the level a new engineer needs.
- How a semaphore or a bounded queue caps the number of calls in flight, and why unbounded concurrency is dangerous.
- How backpressure, rate limits and retries with jitter fit together inside a worker.
- How checkpointing and resume work (SQLite or an append-only log), and why "zero duplicate calls" depends on a stable item key and on a clear definition of what happens to in-flight work at a crash.
- How to measure throughput honestly.

## Why this matters for a Forward Deployed Engineer

Imagine Kestrel Freight's depots have scanned six months of paper delivery notes, and someone must run 40,000 PDF files through a parsing service before the finance analyst's quarterly review. Run one file at a time at 300 ms each and the job takes more than three hours. Fire all 40,000 at once and the parsing service rate-limits you, your laptop runs out of connections, and the failure halfway leaves you not knowing what was processed. In the real world this decides whether a customer calls the job "done by lunch" or "we are not sure what happened". FDEs write these scripts all the time: backfills, migrations, bulk API calls. The patterns here (bounded workers, retries, a checkpoint you can trust) turn a risky one-off into something you can interrupt, resume and explain.

## Before you start

- HTTP resilience: timeouts, retries with backoff and jitter, idempotency keys (W02-T01). See `W02-T01_http-clients-and-resilience_LEARNER.md`. This chapter reuses those ideas inside workers.
- Python functions, `async`/`await` basics, and `sqlite3` from the standard library (Week 1, `../week-01/W01-T04_python-for-ops-types-pydantic-pytest_LEARNER.md`).
- Comfort reading short Python snippets.

Every Python snippet in this chapter is `tested locally` on Python 3.10.0 with only the standard library, against a **fake** service (a function that sleeps and sometimes fails). Nothing here needs AWS or the network. Timings are from one laptop run and will differ on your machine; trust the shape, not the digits.

---

## 1. Concurrency, parallelism and what your job is waiting for

Two words people mix up:

- **Concurrency** is *dealing with* many things at once: starting task B while task A is waiting. One cook can run three pots by switching between them.
- **Parallelism** is *doing* many things at the same instant: three cooks, three stoves. It needs multiple CPU cores (or machines).

First ask what your job spends its time doing.

| The job is mostly... | Called | Wins from | Example |
|---|---|---|---|
| Waiting on a network call, a disk, a database | **I/O-bound** | Concurrency (overlap the waiting) | Calling a parsing API for each file |
| Computing (crunching numbers, image processing) | **CPU-bound** | Parallelism (more cores, e.g. processes) | Resizing 40,000 images locally |

A batch job that calls an API is almost always I/O-bound: 99 % of each item's time is spent waiting for the response. If each call takes 300 ms, a single worker spends almost all of that doing nothing. Start 10 calls and wait for them together, and you can finish roughly 10 times as many in the same time, as long as the service can take it. That is the whole idea.

**A rule for the rest of the chapter:** the speed-up for I/O-bound work is roughly *calls in flight divided by time per call*. With 10 in flight and 50 ms per call, the ceiling is about 200 calls per second. (This is a simple form of a queueing rule often called Little's Law; I state it as a rule of thumb, not a proof.) Retries, rate limits and slow responses push the real number below the ceiling.

---

## 2. asyncio versus threads

Both overlap waiting. They differ in how.

**Threads.** The operating system runs several threads; when one blocks on I/O another proceeds. You can use ordinary blocking libraries (`requests`, `boto3`). Cost: each thread uses memory, and code touching shared data needs locks. In the standard CPython build, threads do not run Python code on multiple cores at once, which is why threads help I/O-bound work but not CPU-bound work. [Unverified: I did not open the Python documentation page on this; check the current status of free-threaded builds before making hard claims.]

**asyncio.** A single thread runs an **event loop**. Your functions are `async def`; whenever one hits `await` on something that waits (a sleep, a network read), the loop switches to another ready task. It is cooperative: a task that never awaits (a long CPU loop, a blocking `time.sleep`) freezes everything. You need libraries written for it (`aiohttp`, `httpx`'s async client), or you push blocking calls into threads (see 2.2).

| | Threads | asyncio |
|---|---|---|
| Works with blocking libraries | Yes | Only via `asyncio.to_thread` or async libraries |
| Memory per unit of concurrency | Higher (a thread each) | Low (a task each) |
| Thousands of simultaneous waits | Gets heavy | Comfortable |
| Shared-state bugs | Possible; use locks | Fewer, because switches happen only at `await`; but still possible across awaits |
| Mental model | "many workers" | "one worker juggling" |

Rule of thumb for this program: use **asyncio** for new code that calls HTTP APIs; use **a thread pool** when the library you must use is blocking (the AWS SDK for Python, for instance) and the concurrency is modest (tens). Use **processes** for CPU-bound work.

### 2.1 asyncio vocabulary you need

- A **coroutine** is the result of calling an `async def` function. It does not run until awaited or scheduled.
- A **task** wraps a coroutine and schedules it on the event loop (`asyncio.create_task`).
- `await x` pauses *this* coroutine until `x` finishes, letting others run.
- `asyncio.gather(*aws, return_exceptions=False)` runs awaitables concurrently and returns results in order. From the docs: by default the first exception propagates to the awaiter and the other awaitables are **not** cancelled; with `return_exceptions=True` exceptions are returned in the results list.
- `asyncio.TaskGroup` (added in Python 3.11) is a structured alternative: "If a task fails, the remaining tasks are cancelled, and the failures are raised together as an `ExceptionGroup`." I used `gather` below because my tests ran on Python 3.10; the ideas carry over.
- `asyncio.timeout(delay)` (3.11 and later) cancels a block that runs too long.
- The docs warn that "the event loop keeps only weak references to tasks", so keep a reference to any task you create and do not await, or use a `TaskGroup`.

### 2.2 Blocking code inside asyncio

`asyncio.to_thread(func, *args)` (3.9 and later) "runs a blocking function in a separate thread so it doesn't block the event loop" and is intended mainly for I/O-bound functions:

```python
result = await asyncio.to_thread(blocking_io, path)
```

*(illustrative; shape from the Python docs)*. Combine it with a semaphore to cap how many threads run at once.

---

## 3. A fake service to practise on

Real APIs are slow, rate-limited and flaky; practise on a fake that behaves the same way and counts every call. This is `tested locally`.

```python
# fake_service.py
import asyncio, random

class Transient(Exception):
    """A retryable failure (think HTTP 429 / 503 / timeout)."""

class FakeParser:
    def __init__(self, latency=0.05, fail_rate=0.2, seed=1):
        self.latency, self.fail_rate = latency, fail_rate
        self.rng = random.Random(seed)
        self.calls = []                    # every attempt, in order
        self.in_flight = 0
        self.max_in_flight = 0

    async def parse(self, note_id: str) -> dict:
        self.in_flight += 1
        self.max_in_flight = max(self.max_in_flight, self.in_flight)
        try:
            await asyncio.sleep(self.latency)       # "network time"
            self.calls.append(note_id)
            if self.rng.random() < self.fail_rate:
                raise Transient(f"429 for {note_id}")
            return {"note_id": note_id, "late_minutes": len(note_id) % 7}
        finally:
            self.in_flight -= 1
```

Our domain: **delivery-note files** such as `note-0001.pdf`. `parse` stands in for "send the file to a parsing service, get structured fields back". Each call takes 50 ms and 20 % of calls fail transiently.

`max_in_flight` is the instrument that proves concurrency is bounded: if the cap is 10, this number must never exceed 10.

---

## 4. Bounded concurrency with a semaphore

### 4.1 Why bounded

Starting every task at once (`gather` over 40,000 coroutines) is **unbounded concurrency**. Problems: the service rate-limits or falls over; you exhaust sockets or file descriptors; memory grows; and when something fails you have 40,000 half-finished things. A **bounded** design allows at most *N* calls in flight at a time and queues the rest.

### 4.2 The semaphore

A **semaphore** is a counter of permits. From the Python docs: it "manages an internal counter which is decremented by each `acquire()` call and incremented by each `release()` call. The counter can never go below zero; when `acquire()` finds that it is zero, it blocks, waiting until some task calls `release()`." The docs call `async with sem:` "the preferred way to use a Semaphore". `BoundedSemaphore` additionally raises `ValueError` if you release more times than you acquired, which catches bugs. Note also: "asyncio primitives are not thread-safe", so do not share an `asyncio.Semaphore` across threads.

```python
sem = asyncio.Semaphore(10)

async def one(key):
    async with sem:            # at most 10 coroutines are inside this block
        return await service.parse(key)

results = await asyncio.gather(*(one(k) for k in keys), return_exceptions=True)
```

All 10,000 coroutines exist, but only 10 are inside the `async with` at any moment; the rest wait their turn. Cheap to wait, because a waiting coroutine uses little memory. For truly huge lists (millions) you would not even create all the coroutines at once; use the queue pattern in section 6.

### 4.3 Measure it (tested locally)

```text
# 200 items, limit=10, 20% transient failures retried (retry code is in section 7)
sequential ~19/s  bounded(10) ~146/s  speedup ~7.6x
max in flight: 10 | total attempts: 247 | done: 200
```

What to read in this output:

- **Sequential** processed about 19 items per second (one at a time, 50 ms each, so the ceiling is 20).
- **Bounded to 10** reached about 146 per second, about 7.6 times faster. The ceiling would be about 200 per second; the gap is the retries and scheduling overhead.
- **`max in flight: 10`** proves the cap held.
- **247 attempts for 200 items**: 47 extra calls were retries of failed ones (a **retry amplification** of about 1.2x). If you are rate-limited by the provider, retries cost you budget, not only time.

### 4.4 The same idea with threads (tested locally)

For a blocking library, a thread pool is the standard bounded design: `max_workers` is the bound.

```python
from concurrent.futures import ThreadPoolExecutor
import time

def blocking_call(k):
    time.sleep(0.05)          # stands in for requests.post(...) or an AWS SDK call
    return k

with ThreadPoolExecutor(max_workers=10) as pool:
    out = list(pool.map(blocking_call, [f"n{i}" for i in range(100)]))
# measured: 100 calls in about 0.6 s; sequential would be about 5 s
```

Threads share memory, so any shared counter or list that several workers update needs a lock or a thread-safe structure.

---

## 5. How many at once? Rate limits versus concurrency limits

Two different limits, often confused:

| Limit | Controls | Tool |
|---|---|---|
| **Concurrency limit** | How many calls are *in flight at the same time* | Semaphore, worker count |
| **Rate limit** | How many calls are *started per second* | A limiter that spaces call starts |

A service might say "at most 20 requests per second" (a rate) or "at most 5 concurrent connections" (a concurrency). Many APIs signal overload with HTTP 429 (Too Many Requests), sometimes with a `Retry-After` header; honour it when present.

Choosing the starting bound: begin low (5 to 10), watch `max in flight`, error rate and latency, and raise it only while errors stay low and throughput keeps rising. At some point more concurrency stops helping (the service is the bottleneck) and starts hurting (429s, timeouts). The right number is measured, not guessed.

### 5.1 A minimal rate limiter (tested locally)

This spaces call starts at least `1/per_second` apart. It is a simple minimum-interval limiter, not a full token bucket (it allows no bursts).

```python
import asyncio, time

class RateLimiter:
    def __init__(self, per_second):
        self.interval, self.next, self.lock = 1 / per_second, 0.0, asyncio.Lock()
    async def wait(self):
        async with self.lock:
            now = time.monotonic()
            delay = max(0.0, self.next - now)
            self.next = max(now, self.next) + self.interval
        if delay:
            await asyncio.sleep(delay)

# usage inside a worker:  await limiter.wait();  await service.call(...)
# measured: with per_second=20, 21 calls were spread over 1.00 s
```

Use a semaphore *and* a rate limiter together when the provider has both limits.

---

## 6. Queues, worker pools and backpressure

For big or endless inputs, use **a fixed number of workers pulling from a bounded queue**. A **worker pool** has *N* long-lived workers; a **bounded queue** has a maximum size. When the queue is full, the producer blocks until a worker takes something. That blocking is **backpressure**: the slow stage pushes back on the fast one instead of the system buffering unlimited work in memory.

```text
 producer ---> [ queue, max 5 ] ---> worker 1 --\
 (lists files)   full? producer      worker 2 ---+--> results / checkpoint
                 waits here          worker 3 --/
```

Tested locally (4 workers, queue limit 5, 40 items):

```python
import asyncio

WORKERS = 4

async def producer(q, n):
    for i in range(n):
        await q.put(f"n{i}")              # blocks when the queue is full  <- backpressure
    for _ in range(WORKERS):
        await q.put(None)                 # one stop signal per worker

async def worker(q, done):
    while (item := await q.get()) is not None:
        await asyncio.sleep(0.02)         # the real call goes here
        done.append(item)

async def main():
    q, done = asyncio.Queue(maxsize=5), []
    await asyncio.gather(producer(q, 40), *(worker(q, done) for _ in range(WORKERS)))
    return len(done)
# measured: all 40 items done; the queue never held more than 5
```

Notice the stop signal (`None`, sometimes called a *sentinel*) per worker. Forgetting it leaves workers waiting forever and the program hangs.

When to prefer queue-and-workers over semaphore-plus-gather: very large inputs (you never hold all items in memory), pipelines with several stages (download, parse, upload), and when you want long-lived worker state such as one HTTP session each. For a few thousand items, semaphore-plus-gather is simpler and fine.

---

## 7. Retries inside workers

Transient failures (timeouts, 429, 503) should be retried; permanent ones (400, a corrupt file) should not. Chapter W02-T01 covers the details; here is how it fits a worker.

```python
import asyncio, random
from fake_service import Transient

async def with_retries(fn, *args, attempts=5, base=0.02, cap=0.5):
    for n in range(attempts):
        try:
            return await fn(*args)
        except Transient:
            if n == attempts - 1:
                raise                                 # give up: let the caller record a failure
            await asyncio.sleep(random.uniform(0, min(cap, base * 2 ** n)))   # exponential backoff, full jitter
```

*(tested locally)*. The sleep is a random value between 0 and an exponentially growing ceiling ("full jitter"). Jitter matters in concurrent code: without it, 10 workers that all failed together retry at the same instant, fail together again, and hammer the service in synchronised waves (a thundering herd).

Design questions you must answer on purpose:

1. **Does the retry happen while holding the semaphore?** In section 4.3's run it did: the worker keeps its permit while it backs off. That naturally slows you down when the service is struggling (good backpressure) but wastes a permit during the sleep. The alternative is to release the permit during the backoff, which uses capacity better but can let concurrency pile up against a struggling service. Pick deliberately and note the choice.
2. **How many attempts, and which errors?** Retry only transient classes. Cap the attempts. After the last attempt, record the item as **failed** (with the reason) and continue; one bad file should not kill a 40,000-item run.
3. **Is the call safe to repeat?** A retry sends the same request again. If the first attempt actually succeeded but the response was lost, you may have done the work twice. That is the subject of section 10.
4. **Timeouts.** Every call needs a timeout (W02-T01), or a hung connection occupies a permit forever.

---

## 8. Checkpointing: remember what is done

A long job will be interrupted: laptop sleep, a deploy, an out-of-memory kill, a bug at item 31,877. A **checkpoint** is durable, on-disk memory of which items are finished, so the next run can skip them. This is **resume**.

Requirements:

- It survives a crash (so it lives on disk, not in a Python variable).
- It is written **after** an item succeeds (so "done" means done).
- Reading it back tells you the set of finished item keys.
- Writing the same key twice is harmless (idempotent bookkeeping).

### 8.1 Option A: SQLite (tested locally)

SQLite is in Python's standard library, is crash-safe for committed transactions, and a primary key gives you uniqueness for free.

```python
import sqlite3, json

class Checkpoint:
    def __init__(self, path):
        self.db = sqlite3.connect(path)
        self.db.execute("""CREATE TABLE IF NOT EXISTS done (
            item_key TEXT PRIMARY KEY, result TEXT NOT NULL)""")
        self.db.commit()

    def done_keys(self) -> set:
        return {r[0] for r in self.db.execute("SELECT item_key FROM done")}

    def mark_done(self, key, result):
        # INSERT OR IGNORE: recording the same key twice is harmless
        self.db.execute("INSERT OR IGNORE INTO done VALUES (?, ?)", (key, json.dumps(result)))
        self.db.commit()
```

Using it:

```python
ck = Checkpoint("run.sqlite")
todo = [k for k in all_keys if k not in ck.done_keys()]      # resume = skip finished
async def one(key):
    async with sem:
        result = await with_retries(service.parse, key)
    ck.mark_done(key, result)                                # checkpoint AFTER success
```

Note: `mark_done` here is a blocking call on the event loop; for a fast local SQLite write that is acceptable, but for slower storage push it through `asyncio.to_thread`. Also note that `done_keys()` is called once; do not call it for every item.

You should record **failed** items too (a second table, or a `status` column) so the end-of-run report says "9,990 done, 10 failed, here is why".

### 8.2 Option B: append-only log (tested locally)

An **append-only log** is a file where you only ever add lines at the end, one record per line (JSON Lines). It is simple and easy to inspect with `grep` and `wc -l`.

```python
import json

def load_done(path):
    keys = set()
    for line in open(path):
        try:
            keys.add(json.loads(line)["key"])
        except json.JSONDecodeError:
            pass          # a crash mid-write can leave a torn final line: ignore it
    return keys

# writing: open(path, "a") then f.write(json.dumps({"key": key}) + "\n"); f.flush()
```

Tested: a file with two complete lines and a third cut off at `{"key": "c` loaded as `['a', 'b']`. Tolerate a damaged last line, and write a newline before appending after a crash so the next record does not glue onto the torn one. For stronger durability you can also `os.fsync` the file, at a speed cost.

SQLite or a log? SQLite gives uniqueness and queries; the log gives a human-readable audit trail of what happened and when. Many jobs keep both: the database as the source of truth for "what is done", and a call log as evidence for "what did we actually call".

### 8.3 What to checkpoint, and when

| Choice | Effect |
|---|---|
| Mark done **after** the work succeeds | A crash between work and mark means the item is redone on resume (at-least-once) |
| Mark done **before** the work | A crash after marking means the item is *skipped* and lost (at-most-once). Usually worse |
| Mark done in the **same transaction** as the result is stored | Best case when the result goes into the same database |

---

## 9. Idempotency and the stable item key

An operation is **idempotent** if doing it twice has the same effect as doing it once. Setting a field to 5 is idempotent; "add 5" is not. Resume logic is only safe if either the work is idempotent or you track exactly what was done. Both rely on one thing: a **stable item key**.

A **stable item key** is an identifier for an item that is the same on every run. The checkpoint asks "have I seen this key?"; if the key changes between runs, the answer is always "no" and everything is redone.

What makes a good key:

| Key | Stable? | Why |
|---|---|---|
| File name plus content hash, e.g. `note-0001.pdf:ba7816bf8f01` | Yes | Same file gives same key; a changed file gives a new key on purpose |
| The source system's record ID | Yes | Assigned once by the owner |
| Position in a list (`i`) | No | Insert or reorder items and every index shifts |
| `uuid4()` generated at read time | No | Different on every run |
| Timestamp of when you processed it | No | Different on every run |
| Absolute path with a username in it | Fragile | Differs across machines |

Tested locally:

```python
import hashlib, uuid

def stable_key(file_name: str, content: bytes) -> str:
    return f"{file_name}:{hashlib.sha256(content).hexdigest()[:12]}"

stable_key("note-1.pdf", b"abc")    # 'note-1.pdf:ba7816bf8f01'  -> same both times
uuid.uuid4().hex[:12]               # '2a6321d434e9' then '3d17a7dfb209' -> different each time
```

Design questions: if two files have identical content but different names, are they the same item? If the same file name arrives with new content, is it a new item? Decide using the business meaning, and write it down.

**The same key goes to the remote service.** If the service supports an **idempotency key** (W02-T01), send your stable key in that header. Then even if you repeat a call after a crash, the service can recognise it as the same request and not do the work twice.

---

## 10. "Zero duplicate calls": what is actually achievable

Here is an experiment (tested locally): process 100 items with 8 workers, record every call to an append-only call log, and kill the process with a hard exit (like `kill -9`, no cleanup) after the 43rd item was checkpointed. Then run it again and count calls per key.

Result: 105 calls in total for 100 distinct items. **Five items were called twice**: the items that were in flight, already called but not yet checkpointed, when the process died. The rest were each called exactly once. (Had I killed after the 40th item, a perfect multiple of the batch size, I would have seen zero repeated calls by luck. That is how a test can pass for the wrong reason.)

Why: between "call the service" and "write the checkpoint" there is always a window. A crash inside that window leaves the item done on the remote side but not recorded locally. With a cap of *N* workers, **at most *N* items can be in that window**. So with checkpoint-after-success, the guarantee is **at-least-once**, with the number of repeats bounded by the concurrency limit.

Your options, honestly stated:

| Approach | Guarantee | Cost |
|---|---|---|
| Checkpoint after success; accept bounded repeats | At-least-once; up to *N* repeated calls after a hard crash | Cheapest. Fine if repeats are harmless |
| Same, plus send the stable key as an idempotency key | Service deduplicates; effectively once for the service | Needs service support |
| Write a "started" record before each call; on resume, treat started-but-not-done as **unknown** and reconcile (ask the service, or skip and report) | No blind repeat calls, but some items need a human or a lookup | More code and a reconciliation step |
| Checkpoint before the call | At-most-once; items can be lost | Rarely what you want |

The honest vocabulary is **exactly-once-ish**: with a stable key, a durable checkpoint, and either an idempotent downstream or a reconciliation step, you get effectively-once results. Plain "exactly once" across a crash is not something a script can promise on its own.

**When you are given a requirement such as "resume with zero duplicate calls", ask what it means for the items in flight at the moment of the crash**, and say which of the rows above you chose and why. Write the definition down; it is part of the design.

Graceful shutdown is cheaper than a hard crash: on `SIGINT` or `SIGTERM`, stop taking new items, let in-flight items finish and checkpoint, then exit. This shrinks the window to zero for planned stops, though not for `kill -9` or power loss.

---

## 11. Measuring throughput

You cannot claim "faster" without numbers. Measure:

| Metric | How | What it tells you |
|---|---|---|
| **Throughput** | items finished / elapsed seconds (use `time.perf_counter()`) | The headline number |
| **Speedup** | concurrent throughput / sequential throughput on the **same** inputs and service | Whether concurrency paid off |
| **Max in flight** | counter incremented on entry, decremented on exit, max recorded | Proves the bound held |
| **Attempts per item** | total calls / items | Retry amplification |
| **Error rate and failures** | counts by class | Whether you are overloading the service |
| **Latency percentiles (p50, p95)** | time per call | Whether the tail is slow |

Measure the sequential baseline properly: a small sample (say 40 items) is enough, run in the same way. Compare like with like (same service, same latency, same data). Run more than once; one run is an anecdote. Report the setup next to the number ("10 workers, 50 ms fake latency, 20 % transient failures, 200 items: 146 items/s, 7.6x").

When throughput stops rising as you add workers, you have found the real limit: the service, the network, or your own CPU. Stop there.

---

## 12. Putting it together: the skeleton

All the parts, in the shape a batch script usually takes. `tested locally` as one program (200 items, in-memory checkpoint for the demo; use a file path to survive a crash).

```python
import asyncio, random, time
from fake_service import FakeParser
# Checkpoint and with_retries are exactly as defined in sections 7 and 8.1

async def run(items, service, ckpt, limit=10):
    sem = asyncio.Semaphore(limit)
    todo = [i for i in items if i not in ckpt.done_keys()]        # resume
    async def one(key):
        async with sem:                                           # bounded concurrency
            result = await with_retries(service.parse, key)       # retries inside the worker
        ckpt.mark_done(key, result)                               # checkpoint after success
    results = await asyncio.gather(*(one(k) for k in todo), return_exceptions=True)
    return todo, results
```

What is missing on purpose, and is yours to design for real work: per-item **failure recording** (look at `results` for exceptions and store them), **timeouts** on each call, **graceful shutdown**, **progress logging**, and a **final report** (done, failed, skipped, throughput). Those are the difference between a demo and a tool you would hand to a customer.

---

## Common mistakes and how to avoid them

1. **`gather` over everything with no bound.** Add a semaphore or use a bounded queue.
2. **Blocking calls inside `async def`.** `time.sleep` or `requests.get` inside a coroutine freezes the loop. Use `await asyncio.sleep`, an async client, or `asyncio.to_thread`.
3. **Retrying without jitter.** Synchronised retry waves. Use jittered exponential backoff.
4. **Retrying permanent errors.** A 400 will fail forever; do not retry it.
5. **Unstable keys** (`uuid4`, timestamps, list index). Resume redoes everything or skips the wrong things.
6. **Marking done before doing.** A crash loses items silently.
7. **A queue with no sentinels.** Workers wait forever and the program hangs.
8. **Testing crash recovery with a lucky number.** Kill at an arbitrary moment, several times, and count calls from a log rather than trusting a single run.
9. **Believing a speed-up from one run.** Repeat, and compare against a sequential baseline on the same input.
10. **Losing task exceptions.** `gather(..., return_exceptions=True)` returns them; you must look.

---

## Try it yourself

These are practice items; they are not the graded lab. The lab uses different data and its own requirements.

1. **Predict the ceiling.** A call takes 80 ms. You allow 16 in flight. What is the theoretical maximum throughput, and what two things will keep you below it? *Good answer:* about 200 per second (16 / 0.08); retries and scheduling/service limits (and rate limits) keep it lower.
2. **Break the bound.** Using the fake service from section 3, process 100 items with `gather` and no semaphore, then with `Semaphore(5)`. Compare `max_in_flight`. *Good answer:* about 100 without the semaphore, never more than 5 with it.
3. **Key audit.** For each candidate key, say whether it is stable and why: the line number in `files.txt`; `sha256(file contents)`; the file's last-modified time; `depot-12/2026-12-01/note-7.pdf`. *Good answer:* line number is not stable (reorder); content hash is stable and reflects changes; modified time changes on copy/touch; the relative path is stable if files are not renamed.
4. **Torn-line test.** Write three JSON lines to a file, truncate the last line halfway, and load with the `load_done` function from section 8.2. *Good answer:* two keys load; no exception.
5. **Design the in-flight rule.** In two sentences, write your own definition of "duplicate call" for a job that may be killed at any moment, and name one way to reduce it. *Good answer:* "A duplicate is a second call for a key whose first call may have reached the service; with N workers up to N may repeat after a hard kill. Reduce with an idempotency key, or a started-record plus reconciliation, or graceful shutdown for planned stops."

---

## Self-check

1. What is the difference between concurrency and parallelism, and which one does an API-calling batch job need?
2. Why does an I/O-bound job speed up with 10 workers but a CPU-bound one (in one process) often does not?
3. What does a semaphore with value 10 guarantee, and what does it not guarantee?
4. What is backpressure, and how does a bounded queue create it?
5. Why should retries include jitter when many workers retry together?
6. Why is "mark done after the work" safer than "mark done before", and what does it cost?
7. Why is `uuid4()` a bad item key for checkpointing?
8. After a hard crash with 8 workers, what is the maximum number of items that might be called twice, and why?

<details>
<summary>Answers</summary>

1. Concurrency is overlapping work in time (switching while waiting); parallelism is literally running at the same instant on multiple cores. An API-calling job is I/O-bound and needs concurrency.
2. The I/O job spends most time waiting, so waiting calls overlap. A CPU-bound job is limited by compute; threads or tasks in one process do not add CPU capacity (in standard CPython), so you need multiple processes or machines.
3. At most 10 coroutines (or threads, for a threading semaphore) inside the guarded block at once. It does not limit the call rate per second, does not order work, and an `asyncio.Semaphore` is not thread-safe.
4. Backpressure is a slow stage forcing a fast stage to slow down. A bounded queue blocks `put` when full, so the producer waits for workers instead of buffering unlimited items.
5. Without jitter, workers that failed together retry together and fail together again, producing waves of load. Jitter spreads retries.
6. Marking after success means a crash only causes a repeat (at-least-once), not a loss. The cost is a bounded number of repeated calls after a crash.
7. It changes every run, so the checkpoint never recognises an item as done and resume redoes everything.
8. Up to 8: the items in flight (called, not yet checkpointed) when the process died.

</details>

---

## Glossary

- **Backpressure**: slowing a producer because the consumer or queue is full.
- **Bounded queue**: a queue with a maximum size; `put` blocks when full.
- **Checkpoint**: durable record of completed work, used to resume.
- **Concurrency**: managing multiple tasks by overlapping their waiting.
- **Coroutine / task**: an `async def` call / its scheduled wrapper on the event loop.
- **Event loop**: the scheduler that switches between tasks at `await`.
- **Idempotent**: safe to repeat; the effect of two runs equals one.
- **In flight**: started but not yet finished.
- **Jitter**: randomness added to retry delays.
- **Parallelism**: simultaneous execution on multiple cores or machines.
- **Rate limit**: a cap on calls started per unit time.
- **Semaphore**: a counter of permits that limits how many may proceed at once.
- **Sentinel**: a special value that tells a worker to stop.
- **Stable item key**: an identifier that is identical across runs for the same item.
- **Worker pool**: a fixed set of workers taking jobs from a queue.

---

## Further reading

Opened while writing this chapter (December 2026).

- Python docs, asyncio synchronization primitives: https://docs.python.org/3/library/asyncio-sync.html . Semaphore and BoundedSemaphore definitions, `async with`, the not-thread-safe note.
- Python docs, coroutines and tasks: https://docs.python.org/3/library/asyncio-task.html . `gather`, `TaskGroup`, `timeout`, `to_thread` and the task-reference warning.
- Resilient HTTP clients in this program: `W02-T01_http-clients-and-resilience_LEARNER.md` . Backoff, jitter, idempotency keys.

Python's `concurrent.futures`, `sqlite3` and `hashlib` standard-library docs are also worth skimming; I did not open them for this chapter, so check them before relying on details beyond what is shown here.

---

## How this connects to your lab

Lab `W2-L9` (2 h) asks for a script that processes 500 items with a semaphore, retries and checkpoints. The pass criteria are: crash mid-run, then resume with zero duplicate calls (from logs), and throughput at least 5x sequential. This chapter gives you the parts and the vocabulary; it deliberately does not give you the lab's script or its data. Two things to settle before you write code: what stable key your items have, and what "zero duplicate calls" means for items that were in flight when the crash happened (section 10). Bring your definition to the instructor early. Plan how you will prove the result from logs rather than from memory, and remember to compare throughput against a sequential run on the same input.
