# Debugging with evidence, and code quality tools

> Week 1 · Topic W01-T05 · Read before Thursday 09:00 (sections 1 to 5) and after the lab (sections 6 to 8) · About 60 min to read

## What you will learn

- How to treat a bug as a question to answer with evidence, not as a mood to be fixed by changing things.
- How to read a Python traceback from the bottom up, including chained exceptions.
- How to use the debugger (`pdb`, and the same ideas in an IDE) to stop a program and look at its real state.
- How to add structured logging so that a production failure can be diagnosed without being there.
- The failing-test-first method: reproduce, write a test that fails for the right reason, fix, watch it pass, keep it as a regression test.
- How to write a root-cause statement in three sentences or fewer that points to evidence.
- How `ruff`, a type checker and `git bisect` find bugs before or after they are made.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's weekly KPI script has been "mostly right" for months. One Monday the late-delivery count is 41 and the supervisors insist it should be 37. You are the engineer in the room. A developer who guesses will try three changes, one of them will make the numbers look right, and nobody will know why. Next month the number drifts again. A developer who debugs with evidence will reproduce the 41, find the four rows that were counted twice, show the line that counted them, and add a test that fails on the old code and passes on the new. The customer gets a correct number and a reason to trust it. This chapter is the second developer's method. It matters even more once an AI system is in the loop, because you will often be debugging output that is *plausible but wrong*, where only evidence tells you which part is at fault.

## Before you start

- You can write and run Python and pytest tests (W01-T04), and you use the PR loop (W01-T02).
- You know the observe, hypothesise, test, record method from W01-T03; this chapter applies it to code.
- Snippets labelled **tested locally** ran on Python 3.12 with pytest 9.2 on macOS. The bugs used in the examples are small invented ones, deliberately unrelated to your lab.

---

## 1. Debugging is a method

When code misbehaves there are two bad reactions: staring at it until the answer appears, and changing things until the symptom disappears. Both skip the step that matters, which is **finding out what is actually happening**.

The method:

1. **Reproduce.** Find the smallest input and the exact steps that make the bug appear every time. If you cannot reproduce it, you cannot know that you fixed it.
2. **Observe.** Look at what the program does, with the debugger or logs. Compare with what you expected.
3. **Hypothesise.** State what you think is wrong, in a form that can be disproved: "`start` is computed from the page number without subtracting one".
4. **Test the hypothesis** with one observation: print the value, step to that line, run one input.
5. **Fix the cause, not the symptom.** Then rerun the original reproduction.
6. **Lock it in** with a test that would have caught it.

The rule that makes the whole method work: **never fix a bug you cannot explain.** If a change "makes it work" but you do not know why, you have probably hidden it. Ask what evidence would confirm your explanation.

### Useful habits

- **Change one thing at a time.** Two changes at once tell you nothing about either.
- **Question your assumptions.** "It can't be that function, it is tested" is exactly where bugs hide. Check.
- **Shrink the problem.** Remove half the input or half the code; does the bug survive? Repeat.
- **Explain it to a rubber duck.** Describing the problem line by line aloud often reveals the gap.
- **Take a short break** when you have been stuck for a long time; and use the ladder from W01-T01 (ask a question at 10 to 25 minutes) rather than silently losing an hour.
- **Keep a log of what you tried.** It prevents repeating yourself and is the raw material for a good help request.

---

## 2. Reading a traceback

A **traceback** (or stack trace) is Python's record of how the program got to the error. It lists the **call stack**, the chain of function calls active at the moment of failure.

### 2.1 Read from the bottom

The last line says **what** went wrong. The line above it says **where**. The lines above that say **how we got there**, oldest call first.

**Tested locally.** This script (`tb.py`) loads a limit from JSON config:

```python
import json


class ConfigError(Exception):
    pass


def load_limit(text: str) -> int:
    try:
        data = json.loads(text)
        return int(data["limit"])
    except KeyError as exc:
        raise ConfigError("config has no 'limit'") from exc


def main() -> None:
    print(load_limit('{"max": 5}'))


main()
```

Its output:

```text
Traceback (most recent call last):
  File "tb.py", line 11, in load_limit
    return int(data["limit"])
               ~~~~^^^^^^^^^
KeyError: 'limit'

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "tb.py", line 20, in <module>
    main()
  File "tb.py", line 17, in main
    print(load_limit('{"max": 5}'))
          ^^^^^^^^^^^^^^^^^^^^^^^^
  File "tb.py", line 13, in load_limit
    raise ConfigError("config has no 'limit'") from exc
ConfigError: config has no 'limit'
```

(Paths shortened.) How to read it:

1. **The last line**: `ConfigError: config has no 'limit'`. That is the exception your caller sees.
2. **"The above exception was the direct cause of..."** This is a **chained exception**. The first traceback is the *original* error (`KeyError: 'limit'`); the code deliberately re-raised a clearer one with `raise ... from exc`. If you only read the bottom you will miss the root: the real cause is the missing key, and line 11 is where it was noticed.
3. **The frames** read top to bottom as `<module>` calls `main`, which calls `load_limit`. The innermost frame (the last "File" line before the error) is where it failed.
4. **The `^^^` and `~~~` markers** (shown in recent Python versions) underline the part of the line that failed. In this case the indexing `data["limit"]`.
5. **A traceback shows where the error was raised, not necessarily where the mistake is.** The mistake here is in the *input* (`{"max": 5}` has no `limit`), not in line 11.

There is another variant of chaining: "During handling of the above exception, another exception occurred". That means a new error happened *inside* an `except` block, which usually points to a bug in your error handling. Read the first one first.

### 2.2 Common error types and what they usually mean

| Exception | Usually means |
|---|---|
| `KeyError: 'x'` | A dictionary lacks key `'x'`. Check the data, or use `.get`. |
| `IndexError` | List index beyond the end (often an off-by-one). |
| `TypeError: ... 'NoneType' ...` | Something returned `None` that you used as a value. Find who returned `None`. |
| `AttributeError: 'X' object has no attribute 'y'` | Wrong type, or a typo; print `type(obj)`. |
| `ValueError` | Right type, unacceptable value. |
| `FileNotFoundError` / `PermissionError` | Path wrong / not allowed (see W01-T03 for permissions). |
| `ModuleNotFoundError` | Wrong environment, or package not installed in *this* virtual environment. |
| `AssertionError` | An `assert` failed; pytest shows both sides of a comparison. |

### 2.3 pytest failure output

pytest rewrites assertions to show both values. **Tested locally**, on a function with an off-by-one:

```text
>       assert paginate(ITEMS, page=1, size=3) == ["row1", "row2", "row3"]
E       AssertionError: assert ['row4', 'row5', 'row6'] == ['row1', 'row2', 'row3']
E         At index 0 diff: 'row4' != 'row1'
```

The `>` marks the failing line; `E` lines say why. Here the answer is shifted: the first page returned the *second* page's rows. That is already a strong clue (a shift by one page, so look at how the start index is computed).

---

## 3. The debugger

A **debugger** lets you stop a running program at a chosen line and look at the real values of variables, then step forward one line at a time. It replaces "add a print, run, read, delete the print" with one interactive session.

### 3.1 When to use what

| Tool | Best for |
|---|---|
| Reading the traceback | First, always |
| `print` / logging | Quick checks; things that happen on a server you cannot attach to |
| Debugger | "What are the values at this exact moment?"; surprising control flow |
| A test | Keeping what you found |

### 3.2 Starting `pdb`

Python's built-in debugger is `pdb`. From the documentation (https://docs.python.org/3/library/pdb.html):

- **`breakpoint()`** (built in since Python 3.7) stops the program at that line and opens `pdb`.
- **`python -m pdb script.py`** runs a whole script under the debugger; if the program ends with an unhandled exception, `pdb` enters **post-mortem** debugging (you can inspect the state where it died).
- `pdb.post_mortem()` and `pdb.pm()` debug a traceback after the fact.
- The environment variable **`PYTHONBREAKPOINT`** controls what `breakpoint()` does: `0` makes it a no-op, unset or empty calls `pdb.set_trace()`, and a dotted name calls that function instead (https://docs.python.org/3/library/sys.html, `sys.breakpointhook`). Use `PYTHONBREAKPOINT=0` to disable stray breakpoints in CI.

### 3.3 The commands you need

| Command | What it does |
|---|---|
| `n` (next) | Run to the next line in this function, not entering called functions |
| `s` (step) | Run the current line; stop inside any function it calls |
| `c` (continue) | Run until the next breakpoint or the end |
| `r` (return) | Run until the current function returns |
| `l` / `ll` | List source around the current line / the whole function |
| `p expr` / `pp expr` | Print / pretty-print any expression |
| `w` (where) | Show the call stack; `>` marks the current frame |
| `u` / `d` | Move up / down one frame in the stack |
| `b file:line` or `b func` | Set a breakpoint; add `, condition` for a conditional one |
| `commands N` ... `end` | Attach commands that run when breakpoint N is hit |
| `q` (quit) | Quit, aborting the program |

Notes from the manual: a blank line repeats the last command, `r` means *return* not "run", and any input that is not a command is run as Python (prefix it with `!` to force that).

### 3.4 A worked session

**Tested locally.** A function should return page `page` (1-based) of a list, `size` items per page:

```python
# pager.py
def paginate(items: list[str], page: int, size: int) -> list[str]:
    """Return page `page` (1-based) of `items`."""
    start = page * size
    end = start + size
    return items[start:end]
```

The test failed (section 2.3). Hypothesis from the traceback: `start` is wrong. Test it with the debugger, by setting a breakpoint on the `return` line (5) and running a script that calls the function with `page=1, size=3`:

```text
$ python -m pdb run.py
(Pdb) b pager.py:5
Breakpoint 1 at pager.py:5
(Pdb) c
> pager.py(5)paginate()
-> return items[start:end]
(Pdb) p page, size
(1, 3)
(Pdb) p start, end
(3, 6)
(Pdb) l
  3         start = page * size
  4         end = start + size
  5 B->    return items[start:end]
```

(The `B` marks a breakpoint, `->` the current line.) **What the evidence says:** with `page=1` and `size=3`, the code computed `start=3`. For page 1 it should be `0`. The slice starts at the second page. The expected formula is `(page - 1) * size`.

Notice what happened: we did not guess. We **named a hypothesis, stopped at the right line, and looked at the numbers**. The observation `(3, 6)` is the evidence for the root-cause statement.

Use `w` to see how you got there; `u` moves to the caller's frame so you can `p` the caller's variables:

```text
(Pdb) w
  run.py(2)<module>()
-> print(paginate([...], page=1, size=3))
> pager.py(5)paginate()
-> return items[start:end]
(Pdb) u
> run.py(2)<module>()
```

### 3.5 Debugging a failing test

`pytest --pdb` drops into the debugger **when a test fails**, in post-mortem mode. Tested locally: with `pytest -x --pdb`, it printed `entering PDB`, and the prompt was in the frame of the **test function**, where the `assert` ran, not inside `paginate` (which had already returned). So `p start` gave `NameError: name 'start' is not defined`. This is an important point about post-mortem debugging: you see the state at the moment of the exception *in the frame that raised it*. To see inside `paginate`, put a `breakpoint()` in it (or set a breakpoint and run the single test: `pytest tests/test_x.py::test_name -s`; `-s` stops pytest from capturing the debugger's input and output).

### 3.6 IDE debuggers

Editors such as VS Code and PyCharm provide a graphical debugger with the same ideas: **breakpoints** (click the margin), **step over** (like `n`), **step into** (like `s`), **step out** (like `r`), a **call stack** panel (like `w`), a **variables** panel (like `p`), **watch expressions**, and **conditional breakpoints** (stop only when `page == 3`). The menu names and shortcuts differ between editors and versions, so check your editor's documentation. [Unverified: editor-specific labels were not looked up.] Use whichever you will actually use; the skill is the same.

### 3.7 Print debugging is fine, if done properly

A `print` is a real tool. Make it count: print the **value and its type** (`print(f"{start=} {end=}")` is a handy f-string form), print *before and after* a suspect line, and **remove or convert** the print afterwards. Prefer `logging` if the line should stay.

---

## 4. Structured logging

A **log** is a record of what the program did, written as it ran. On a server you cannot attach a debugger; logs are the evidence you have.

### 4.1 Levels

Python's `logging` module has levels, each with a number (https://docs.python.org/3/library/logging.html):

| Level | Value | Use |
|---|---|---|
| `DEBUG` | 10 | Detailed information for developers |
| `INFO` | 20 | Confirmation that things are working as expected |
| `WARNING` | 30 | Something unexpected happened or may happen soon |
| `ERROR` | 40 | A function could not be performed |
| `CRITICAL` | 50 | The program may be unable to continue |

The root logger starts at `WARNING`, so `INFO` and `DEBUG` messages are dropped until you lower the level (for example `logging.basicConfig(level=logging.INFO)`). Each module should create `logger = logging.getLogger(__name__)`; configure handlers once, at the top of the application.

### 4.2 From plain text to structured

A plain-text log line: `row rejected, line 3, vehicle_id`. To find "all rejected rows for request r-17" you must write a regular expression and hope the wording never changes.

A **structured log** writes each event as data, usually one **JSON** object per line, with named fields:

```json
{"ts": "2026-12-07T09:14:40", "level": "INFO", "logger": "intake", "msg": "row rejected", "line": 3, "field": "vehicle_id", "request_id": "r-17"}
```

Now a tool can filter on `request_id == "r-17"` exactly. The Python cookbook describes the idea, serialising each event as JSON so it can be parsed without complex regular expressions (https://docs.python.org/3/howto/logging-cookbook.html, "Implementing structured logging").

### 4.3 A minimal JSON formatter with the standard library

**Tested locally:**

```python
import json
import logging
import sys

STD = set(logging.LogRecord("", 0, "", 0, "", (), None).__dict__) | {"message", "asctime"}


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S"),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
        }
        # any fields passed with extra={...} become top-level keys
        payload.update({k: v for k, v in record.__dict__.items() if k not in STD})
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload, default=str)


handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("intake")
log.addHandler(handler)
log.setLevel(logging.INFO)

log.info("row rejected", extra={"line": 3, "field": "vehicle_id", "request_id": "r-17"})
try:
    1 / 0
except ZeroDivisionError:
    log.exception("summary failed", extra={"request_id": "r-17"})
```

Output:

```text
{"ts": "2026-12-07T09:14:40", "level": "INFO", "logger": "intake", "msg": "row rejected", "line": 3, "field": "vehicle_id", "request_id": "r-17"}
{"ts": "2026-12-07T09:14:40", "level": "ERROR", "logger": "intake", "msg": "summary failed", "request_id": "r-17", "exc": "Traceback (most recent call last):\n  ...\nZeroDivisionError: division by zero"}
```

Things to notice:

- **`extra={...}`** adds fields to the log record. The documentation warns that the keys in `extra` must not clash with the logging system's own record attributes (such as `name`, `msg`, `levelname`) (https://docs.python.org/3/library/logging.html). Use specific names.
- **`log.exception(...)`** logs at `ERROR` and includes the traceback; call it only inside an `except` block.
- **`default=str`** in `json.dumps` stops it failing on objects like dates.
- Third-party libraries (for example `structlog`) offer richer structured logging; this chapter uses only the standard library. [Unverified: `structlog` not fetched.]

### 4.4 What to log, and what never to

**Log:**

- Events at **boundaries**: a request arrived, a file was read, a call to another system returned (with its status and duration).
- **Decisions**: "row rejected: field vehicle_id", "retrying, attempt 2".
- A **correlation ID** (for example `request_id`) on every line, so one request's story can be pulled out of many.
- **Counts** at the end of a batch: "212 read, 3 rejected".

**Never log:**

- **Secrets**: API keys, tokens, passwords, anything in an `Authorization` header.
- **Personal data** you do not need (names, addresses, phone numbers of drivers or customers).
- Whole payloads "just in case". They leak data and bury the useful lines.

If a secret ends up in a log, treat it as leaked: tell someone and rotate it (see Thursday's secrets lesson).

### 4.5 Levels in practice

- `DEBUG`: the detail you want when investigating; off by default in production.
- `INFO`: normal milestones; a quiet system should still give a sentence a day.
- `WARNING`: odd but handled (a retry succeeded).
- `ERROR`: the operation failed; someone may need to look.
- Do not log an exception and then re-raise it at every layer: you will get the same traceback five times. Log it once, where you handle it.

### 4.6 Logs as evidence

When you hand a bug to someone, send: the **request ID**, the **time range**, the **log lines**, and what you expected. That is the logging version of a good help request (W01-T01). In your root-cause statement (section 5.1) a log line is as good as a debugger value.

---

## 5. Failing-test-first bug fixing

The most reliable way to fix a bug is to **write the test that exposes it before you touch the code**. The steps:

1. **Reproduce** the bug by hand, from the report.
2. **Write a test** that encodes the *correct* behaviour for that case and run it. **It must fail**, and fail for the reason you expect (the same wrong value you saw by hand). This is the "red" step.
3. **Find the cause** (debugger, logs). Form the root-cause statement.
4. **Fix** the code with the smallest change that addresses the cause.
5. **Run the test again.** It must now pass (the "green" step). Run the whole suite.
6. **Keep the test.** It is now a **regression test**: it will catch this bug if it ever returns.

Why the order matters:

- A test that you wrote *after* the fix has never been seen to fail. It might not test the bug at all.
- Seeing it fail for the right reason proves the test can detect the bug.
- It forces you to say exactly what "correct" means.

### 5.1 Worked example 1: off by one

**Tested locally.** Two tests were written first against the buggy `pager.py` (the `paginate` from section 3.4 and a `last_page` function that returned `total // size`):

```python
from pager import last_page, paginate

ITEMS = [f"row{i}" for i in range(1, 8)]  # row1..row7


def test_first_page_has_first_rows():
    assert paginate(ITEMS, page=1, size=3) == ["row1", "row2", "row3"]


def test_last_page_count_rounds_up():
    assert last_page(total=7, size=3) == 3
```

Run before the fix:

```text
FAILED test_pager.py::test_first_page_has_first_rows - AssertionError: assert ['row4', 'row5', 'row6'] == ...
FAILED test_pager.py::test_last_page_count_rounds_up - assert 2 == 3
2 failed
```

Two different bugs, two tests, each failing for a clear reason. The fixes:

```python
import math

def paginate(items, page, size):
    start = (page - 1) * size          # was: page * size
    end = start + size
    return items[start:end]

def last_page(total, size):
    return math.ceil(total / size)     # was: total // size  (rounds down)
```

After the fix, `pytest -q` printed `2 passed`.

**Root-cause statements** (three sentences or fewer, each pointing to evidence):

> `paginate` computed `start = page * size`, so page 1 started at index 3. Evidence: in `pdb`, `p start, end` at line 5 showed `(3, 6)` for `page=1, size=3`. Fixed by using `(page - 1) * size`; regression test `test_first_page_has_first_rows`.

> `last_page` used floor division, so 7 items at 3 per page gave 2 pages and dropped the last partial page. Evidence: the test returned 2 where 3 was expected. Fixed with `math.ceil`; regression test `test_last_page_count_rounds_up`.

What makes these good: they name the line and the cause, they cite what was *observed*, and they say what test now guards it. A bad statement: "Pagination was wrong, fixed it."

### 5.2 Worked example 2: shared state

A subtle class of bug: the function behaves correctly the first time and wrongly the second. **Tested locally:**

```python
# tags.py
def add_tag(tag, tags=[]):
    tags.append(tag)
    return tags
```

```python
# test_tags.py
from tags import add_tag

def test_calls_do_not_share_state():
    assert add_tag("late") == ["late"]
    assert add_tag("damaged") == ["damaged"]
```

The failing output:

```text
E       AssertionError: assert ['late', 'damaged'] == ['damaged']
E         Left contains one more item: 'damaged'
```

**Root cause:** the default list `tags=[]` is created **once**, when the function is defined, and every call that omits `tags` shares it. The fix: `def add_tag(tag, tags=None):` then `if tags is None: tags = []`. `ruff` finds this one before any test does (rule `B006`, "Do not use mutable data structures for argument defaults"). **Notice** that the test needs *two calls*: the bug only appears on the second. A test with one call would pass on the buggy code. Think about what *sequence* shows the bug.

### 5.3 Worked example 3: a flaky symptom, made deterministic

Sometimes a bug appears "only sometimes". The cause is usually a hidden input: the time, a random number, ordering of a dictionary or a set, network timing, another test's leftovers. The move is to **make the hidden input visible and fixed**: pass the time in as a parameter instead of calling `datetime.now()` inside the function, seed or inject the random source, sort before comparing, or use a fresh temporary directory (`tmp_path`). Once the hidden input is fixed, the failure appears every time, and you are back in the normal method.

---

## 6. Finding which change broke it: `git bisect`

If the bug used to be absent, the cause is a particular commit. `git bisect` finds it by binary search: you name a known-bad and a known-good commit; git checks out the middle one and you say whether it is good or bad; repeat. For *n* commits it takes about log2(n) steps.

From the documentation (https://git-scm.com/docs/git-bisect): `git bisect start HEAD <good-commit> --` starts it; `git bisect good` or `bad` marks the current commit; `git bisect run <command>` automates it; `git bisect reset` ends the session. For `run`, an exit code of 0 means good, 125 means "skip, cannot be tested", and 1 to 127 (except 125) means bad; anything higher aborts the bisect.

**Tested locally**, with a toy repository of six commits in which commit 4 introduced a bad line:

```text
$ git bisect start HEAD HEAD~5 --
$ git bisect run sh -c '! grep -q BAD state.txt'
...
    commit 4
bisect found first bad commit
$ git bisect reset
```

The command given to `run` must exit 0 on a good commit, so a **failing test** is a perfect bisect script: `git bisect run pytest -q tests/test_x.py::test_name`. [Untested with pytest here; the principle follows the documented exit-code rules.] This is another reason small commits and a test per bug pay off.

---

## 7. Code quality tools as early bug-finders

You met `ruff` and a type checker in W01-T04. In debugging terms they are *cheap hypothesis generators*: they find whole categories of bugs without running anything.

| Tool | Finds (examples) |
|---|---|
| `ruff check` | unused imports (`F401`), mutable default arguments (`B006`), unsorted imports (`I001`), and other rules you select (I ran only those three; other rule codes such as unused variables and undefined names exist, check the rules page of your ruff version) |
| `ruff format` | nothing about bugs, but removes noise in diffs so reviewers can see the real change |
| `mypy --strict` | a function that returns `float | None` where `float` is promised; calls with the wrong argument type; missing annotations |
| tests | behaviour you decided matters |
| review | what the tools cannot see: wrong idea, missing case |

Ruff's commands: `ruff check`, `ruff check --fix` (safe fixes), `ruff format` (https://docs.astral.sh/ruff/linter/). Rule sets and defaults change between ruff versions; set `select` explicitly in `pyproject.toml`. `[*]` next to a finding in ruff's output means it can be fixed automatically.

### 7.1 Code habits that prevent bugs

- **Small functions** with one job are easier to test and to debug.
- **Names that say what a thing is**: `start_index`, not `s`.
- **Fail early and loudly** on bad input (see pydantic in W01-T04), rather than carrying a bad value deep into the program.
- **Avoid hidden inputs** (global state, the current time) inside logic; pass them in.
- **Make the wrong thing hard to write**: types, `Literal`, immutable models.
- **Comments say why**, not what; the code says what.

---

## 8. Putting the whole flow together

A bug report arrives: "The late-delivery count for depot north is 41 and should be 37." The method, as a sequence (illustrative; commands trimmed):

```text
1 Reproduce      python count_late.py data/depot-north-2026-03-16.csv   -> 41
2 Shrink         head -n 30 the file -> still too high; bisect the rows -> 4 rows counted twice
3 Observe        log/pdb: the same delivery_id appears on two lines (a re-sent note)
4 Hypothesise    "the counter does not de-duplicate delivery_id"
5 Failing test   def test_duplicate_delivery_id_counts_once(): ...   -> FAILS (counts 2)
6 Root cause     Evidence: pdb `p seen` is empty at the loop end; `seen` was never filled.
7 Fix            add the delivery_id to `seen` inside the loop
8 Verify         new test passes; whole suite passes; original command now prints 37
9 Record         PR description: the root cause in <= 3 sentences, test name, evidence
```

Look at what the PR now contains: a test that fails on the old code, a fix of a few lines, and a short root-cause statement that a reviewer can check. That is a PR that is easy to say yes to (see W01-T02).

---

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Instead |
|---|---|---|
| Changing code before reproducing | You cannot know you fixed it | Reproduce with the smallest case first |
| Fixing the symptom ("add a try/except") | The cause remains | Explain the cause with evidence, then fix |
| Reading only the last line of a traceback | Misses chained exceptions | Read the whole chain; the first traceback is often the root |
| Writing the test after the fix | It may never have failed | Make it fail first, for the right reason |
| A test that cannot fail | No protection | Break the code on purpose once; see red |
| Several changes at once | Cannot tell which helped | One change, re-run |
| Leaving `breakpoint()` in committed code | Hangs CI and production | `ruff` or review catches it; `PYTHONBREAKPOINT=0` in CI |
| Logging secrets or personal data | A leak | Redact; log IDs, not content |
| Unstructured log messages | Cannot filter or count | Fields via `extra`, JSON lines, a correlation ID |
| Logging and re-raising at every layer | Same traceback many times | Log once, where handled |
| Treating "works on my machine" as an answer | The difference is the bug | Compare versions, config, data, user |
| Fixing a bug with no regression test | It returns | Keep the failing-then-passing test |

---

## Try it yourself

Use a throwaway folder and virtual environment. These are not the graded lab (your lab has its own seeded bugs).

**1. Read a chain.** Save `tb.py` from section 2.1 and run it. Answer in writing: which exception is the root cause, which line noticed it, and what is wrong with the input? *A good answer:* root cause `KeyError: 'limit'` noticed at line 11; the config text lacks a `limit` key.

**2. Drive `pdb`.** Save `pager.py` and a small `run.py` that calls `paginate([...7 items...], page=1, size=3)`. Run `python -m pdb run.py`, set a breakpoint, print the variables, list the code, and show the call stack. *A good answer:* you can show the value `start=3` and say why it is wrong, without editing the file.

**3. Red, green, regression.** Write the two tests from section 5.1 first, watch both fail, then fix and watch both pass. Then change `ceil` back to `//` on purpose and confirm the test goes red again. *A good answer:* you saw red before the fix, green after, and red again when you reintroduced the bug.

**4. Write a root-cause statement.** For the mutable-default bug in section 5.2, write a root-cause statement in three sentences or fewer, naming the evidence. *A good answer:* it says the default list is created once and shared, quotes the failing assertion or a `pdb` print of `tags`, and names the fix and the test.

**5. Add structured logs.** Add the JSON formatter from section 4.3 to a small script that processes a list of rows, logging each rejection with `line` and `field` and a final count. Redact one field you decide is personal. *A good answer:* each log line parses as JSON (check with `json.loads` on every line, or with `jq` if you have it), has a request ID, and contains no secret or personal data.

---

## Self-check

1. In a traceback with "The above exception was the direct cause of the following exception", which traceback shows the original error?
2. Why must a new test fail before you fix the bug?
3. What do `n`, `s`, `c`, `p`, `w` and `u` do in `pdb`?
4. `pytest --pdb` puts you at a prompt after a failing `assert`, but a variable inside the function under test is undefined. Why?
5. What makes a log "structured"? Give two benefits.
6. Name three things you should never write to a log.
7. Write a root-cause statement (three sentences or fewer) for a bug where a loop skipped the last row.
8. How would you use `git bisect` to find the commit that broke a test?

<details>
<summary>Answers</summary>

1. The first one (above the sentence): it is the original exception. The second traceback is the one raised afterwards (here deliberately, with `raise ... from exc`).
2. A test written after the fix has never been seen to fail, so it may not detect the bug. Seeing it fail for the expected reason proves it can, and it makes you define "correct" first.
3. `n` runs the next line without entering calls; `s` steps into a call; `c` continues to the next breakpoint; `p` prints an expression; `w` shows the call stack; `u` moves up one frame to the caller.
4. Post-mortem mode stops in the frame where the exception was raised, which is the test function (where `assert` ran). The function under test had already returned, so its local variables are gone. Put a `breakpoint()` inside it, or run the single test with `-s`.
5. Each event is written as data, typically one JSON object per line with named fields. Benefits: precise filtering (for example by `request_id`) without regular expressions, and easy counting and aggregation.
6. Any three of: secrets (keys, tokens, passwords), authorization headers, personal data, whole request payloads.
7. For example: "The loop used `range(len(rows) - 1)`, so the last row was never processed. Evidence: `p i` stopped at 210 for 212 rows in `pdb`, and the failing test expected 212 results and got 211. Fixed by `range(len(rows))`; regression test `test_last_row_is_processed`."
8. `git bisect start HEAD <known-good-commit> --`, then `git bisect run <command>` where the command runs the failing test and exits 0 on good and non-zero (1 to 127, not 125) on bad; finish with `git bisect reset`.

</details>

---

## Glossary

- **Reproduce:** make a bug appear on demand, with the smallest input.
- **Traceback / stack trace:** the record of the call chain at the moment of an error.
- **Chained exception:** an exception raised while handling, or because of, another; shown with "direct cause" or "during handling".
- **Debugger / `pdb`:** a tool that pauses a running program so you can inspect and step it.
- **Breakpoint:** a place where the debugger pauses.
- **Post-mortem debugging:** inspecting the state after an exception.
- **Log / log level:** a record of events; the severity label (DEBUG, INFO, WARNING, ERROR, CRITICAL).
- **Structured log:** a log whose events are data with named fields (often JSON per line).
- **Correlation ID:** an identifier carried on every log line of one request.
- **Failing test first:** writing the test that exposes a bug, and watching it fail, before the fix.
- **Regression test:** a test that keeps a fixed bug from returning.
- **Root cause:** the underlying reason for a bug, not the visible symptom.
- **Bisect:** binary search over commits to find the one that introduced a bug.
- **Linter:** a tool that finds likely bugs and style problems without running the code.

---

## Further reading

All opened while preparing this chapter.

- Python `pdb` documentation: https://docs.python.org/3/library/pdb.html. Entry points, commands and post-mortem debugging.
- Python `sys` documentation (`breakpointhook`): https://docs.python.org/3/library/sys.html. What `PYTHONBREAKPOINT` does.
- Python `logging` documentation: https://docs.python.org/3/library/logging.html. Levels, `extra`, `logger.exception`, `getLogger(__name__)`.
- Python logging cookbook: https://docs.python.org/3/howto/logging-cookbook.html. The "Implementing structured logging" section.
- `git bisect`: https://git-scm.com/docs/git-bisect. Commands and exit-code conventions for `run`.
- pytest usage: https://docs.pytest.org/en/stable/how-to/usage.html. Running single tests and selecting by keyword.
- Ruff linter: https://docs.astral.sh/ruff/linter/. Commands and rule selection.
- mypy command line: https://mypy.readthedocs.io/en/stable/command_line.html. What strict mode checks.
- MIT Missing Semester, 2026, "Debugging and Profiling" and "Code Quality": https://missing.csail.mit.edu/. Complementary lectures with other tools.

---

## How this connects to your lab

Lab `W1-L5` (2 hours, Thursday 09:00 to 11:00) gives you a small program with three bugs that someone has seeded. Your job is to fix each one using **debugger or log evidence**, and to write, for each, a regression test that **fails first and then passes**. For each bug you also explain the root cause in three sentences or fewer. The criteria are the method, not speed: no fix without a failing-then-passing test, and every explanation cites what you observed.

The examples in this chapter are different bugs on purpose, so use the *method* and not the fixes. A good start for each bug: reproduce it, write the failing test, then use `pdb` or a few log lines to confirm your explanation before you change anything. If you stall, the ladder applies: the floating instructor's question at 10 to 25 minutes is usually "what did you observe, and what did you expect?"
