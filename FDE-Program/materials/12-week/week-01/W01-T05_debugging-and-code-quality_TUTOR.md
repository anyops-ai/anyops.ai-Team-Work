# W01-T05 · Debugging and code quality — TUTOR GUIDE
> Week 1 · Thu 09:00–11:00 · 0 h instruction slot / 2 h lab (run a 20 min briefing and live demo at the start, then the lab) · Domain D1 · Block SWF · Lab W1-L5
> Learner companion: W01-T05_debugging-and-code-quality_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Reproduce a bug, form a testable hypothesis, and confirm it with debugger or log evidence before changing code.
- Read a traceback from the bottom up, including chained exceptions.
- Use `pdb` (or an IDE debugger) to stop, inspect, step and view the call stack.
- Add structured (JSON) logging with fields and a correlation ID, and say what never to log.
- Fix a bug failing-test-first, keep the regression test, and state the root cause in three sentences or fewer.

## 2. Place in the program
- **Prerequisites:** W01-T04 (pytest, ruff, type checker); W01-T03 (observe, hypothesise, test, record); W01-T02 (small PRs with tests).
- **Later topics depend on it:** Week 2 troubleshooting method and Breakage 0 (W02-T12); CI gates (W02-T07); evals and regression tests for LLM work (Weeks 5 to 9, where outputs are plausible but wrong); game days and incident debriefs (Weeks 10 to 11).
- **Kestrel link:** the Monday KPI number is "mostly right". A developer who debugs with evidence shows which rows were double-counted and leaves a test behind. Use this as the opening story.

## 3. Teaching outline

### 3.1 Debugging is a method (about 10 min)
**Overview.** Reproduce, observe, hypothesise, test the hypothesis, fix the cause, lock it in with a test. Rule: never fix a bug you cannot explain.
- One change at a time; shrink the problem; rubber duck; keep a log of what you tried.
- **Cue:** show a "fix" by random edits that makes the symptom vanish; ask whether anyone believes it is fixed.
- **Check:** "A change made the bug disappear but you cannot say why. Is it fixed?" (no).

### 3.2 Reading a traceback (about 15 min)
**Overview.** Bottom line says what; the line above says where; frames read oldest to newest. Chained exceptions: "direct cause" means the first traceback holds the original error.
- A traceback shows where it was raised, not necessarily where the mistake is. Common exception types and what they usually mean.
- pytest output: `>` marks the failing line, `E` lines say why.
- **Cue:** project a chained traceback; learners underline the root cause. (The learner file has a tested example.)
- **Check:** "Which traceback in a chain shows the original error?" (the first).

### 3.3 The debugger (about 25 min, live demo)
**Overview.** `breakpoint()`, `python -m pdb`, post-mortem; the commands `n s c r l ll p pp w u d b q`. IDE debuggers expose the same ideas under different labels.
- Drive a session live on a function with an off-by-one: break, print, list, show the stack, move up a frame.
- `pytest --pdb` stops in the frame where the exception was raised (often the test), not inside the function under test. `PYTHONBREAKPOINT=0` disables stray breakpoints.
- **Cue:** talk through every command you type, naming the hypothesis first. Then hand the keyboard to a learner for a second function.
- **Check:** "What is the difference between `n` and `s`?" (next does not enter calls; step does).

### 3.4 Structured logging (about 20 min)
**Overview.** Levels and their numeric order; the root logger defaults to WARNING; `getLogger(__name__)`; one JSON object per line with named fields; `extra=` (keys must not clash with record attributes); `logger.exception` only inside `except`; a correlation ID.
- What to log (boundaries, decisions, counts) and what never to log (secrets, personal data, whole payloads).
- Log once where handled; do not log-and-reraise at every layer.
- **Cue:** show the same event as a plain line and as JSON, then filter the JSON by `request_id`.
- **Check:** "Name three things never to log."

### 3.5 Failing-test-first bug fixing (about 25 min)
**Overview.** Reproduce by hand; write the test for correct behaviour; watch it fail for the expected reason; find the cause; make the smallest fix; see green; keep the regression test.
- Why red first: a test written after the fix may never have been able to fail.
- Root-cause statement: three sentences or fewer; name the line and cause; cite observed evidence; name the test.
- Shared-state bugs need a test with two calls. Flaky symptoms: find the hidden input (time, randomness, ordering) and fix it.
- **Cue:** do one bug end to end on the projector; write the root-cause statement together; show a bad one ("pagination was wrong, fixed it") and improve it.
- **Check:** "Write a root-cause statement for a loop that skipped the last row."

### 3.6 Code quality tools and `git bisect` (about 10 min)
**Overview.** `ruff` and a type checker as cheap hypothesis generators (unused names, mutable defaults, `float | None` where `float` is promised). `git bisect` finds the commit that introduced a bug by binary search; `bisect run` uses exit codes (0 good, 125 skip, 1 to 127 other bad).
- **Cue:** run ruff on a file with a mutable default; show that it points to the cause before any test runs.
- **Check:** "What exit code tells `bisect run` to skip a commit?" (125).

## 4. Labs and project work linked to this topic
| ID | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L5` Debugging and code quality | 2 (Thu 09:00–11:00) | 3 seeded bugs fixed, each with a regression test | Each root cause explained in <=3 sentences using debugger/log evidence; no fix without a failing-then-passing test |

Plan method: three seeded bugs; the failing test comes first. Log stall points per bug.

## 5. Common misconceptions and stall points
- "I fixed it because the symptom went away." Require the explanation and the evidence.
- "The last line of the traceback is the whole story." Read the chain.
- "A test I wrote after the fix is a regression test." It never failed; ask them to revert the fix and show red.
- "`print` is not real debugging." It is; make it targeted and remove it.
- "`pytest --pdb` lets me inspect the function under test." It stops in the frame that raised.
- "More logging is better." Secrets and personal data; noise buries signal.
- Stall: learners jump to editing the code. Ladder question at 10 to 25 minutes: "What did you observe, and what did you expect?"
- Stall: learners cannot reproduce the bug. Ask for the smallest input.
- Stall: a learner's fix changes behaviour for other tests. Run the whole suite after the fix.

## 6. Checks for understanding
1. *What are the steps of the method?* Reproduce, observe, hypothesise, test the hypothesis, fix the cause, lock it in with a test.
2. *Why red first?* To prove the test can detect the bug and to define correct behaviour.
3. *`s` versus `n`?* Step into a call versus run the line without entering.
4. *What makes a log structured?* Events as data with named fields, usually JSON per line; allows exact filtering.
5. *Where is the original error in a chained traceback?* In the first traceback (above "direct cause").
6. *Give a root-cause statement for an off-by-one.* Names the line and cause, quotes the observed value, names the fix and test.

## 7. Facilitation notes
- **Ladder:** 0 to 10 minutes watch; 10 to 25 ask "what did you observe?"; 25 to 40 hint at the line or the frame to inspect; 40+ drive the debugger with them. Log hint counts per bug.
- **Pairing:** driver/navigator swap every 20 to 30 minutes; the navigator keeps the root-cause statement in their own words.
- **Pre-stage:** the seeded-bug repo (not shown to learners beforehand); Python with `pdb` and pytest working; an IDE debugger optional (check the editor labels in the room); `PYTHONBREAKPOINT` unset; a demo repo with unrelated bugs (the learner file's `pager.py`, `tags.py` and `tb.py` are safe to reuse as they are not the lab's bugs).
- **Hazards:** a committed `breakpoint()`; logs containing secrets (check any logging the lab adds); learners editing tests to make them pass.
- **Cost and safety:** none. No AWS.
- **No-leak:** do not share or hint the seeded bugs in the briefing. Review each fix for "failing before, passing after" by asking the learner to reverse the fix and show red.
- **Assessment mindset:** the criterion is the method. A correct fix without a failing-then-passing test does not meet the plan's pass criteria.

## 8. Sources
- pdb: https://docs.python.org/3/library/pdb.html ; sys.breakpointhook: https://docs.python.org/3/library/sys.html (opened)
- logging: https://docs.python.org/3/library/logging.html ; cookbook: https://docs.python.org/3/howto/logging-cookbook.html (opened)
- git bisect: https://git-scm.com/docs/git-bisect (opened)
- pytest usage: https://docs.pytest.org/en/stable/how-to/usage.html ; ruff: https://docs.astral.sh/ruff/linter/ ; mypy: https://mypy.readthedocs.io/en/stable/command_line.html (opened)
- MIT Missing Semester 2026 (Debugging and Profiling; Code Quality): https://missing.csail.mit.edu/ (opened)
- Snippets in the learner file were run locally on Python 3.12, pytest 9.2, git 2.50.1.
- [Unverified] IDE debugger labels (editor-specific); `structlog`; `git bisect run` with pytest (untested); ruff rule codes other than F401, B006 and I001.
