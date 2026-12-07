# W01-T04 · Python for ops: types, pydantic, pytest — TUTOR GUIDE
> Week 1 · Wed 09:30–10:30 (1 h INS, worked example) then Wed 10:30–12:30 (2 h LAB) · 1 h instruction / 2 h lab · Domain D1 · Block SWF · Lab W1-L3
> Learner companion: W01-T04_python-for-ops-types-pydantic-pytest_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Add type hints and run a type checker; explain that hints are not enforced at run time.
- Model messy input with pydantic v2 (fields, constraints, validators) and read a `ValidationError`.
- Structure a small CLI as a pure function plus a thin `main()`.
- Write pytest tests using fixtures, `parametrize`, `pytest.raises`, `tmp_path` and `capsys`.
- Run `ruff`, a type checker and a coverage floor as one check.

## 2. Place in the program
- **Prerequisites:** W01-T02 (PR loop, `make verify`, tests in the same PR); W01-T01 (ladder).
- **Later topics depend on it:** W01-T05 (failing-test-first debugging uses pytest from this session); W01-T07 (schema-constrained LLM output is the same "validate at the edge" idea with pydantic); Week 2 CI gates (coverage threshold, W02-T07); Week 2 resilient HTTP clients and mocks (W02-T01).
- **Kestrel link:** drivers and supervisors produce messy data; the CLI is the first step toward replacing the retyped spreadsheet. The worked example uses a different table (vehicle inspections) so the lab's delivery-exception CSV is not pre-solved.

## 3. Teaching outline

### 3.1 Why validate at the edge (about 5 min)
**Overview.** Untrusted input becomes typed objects once, at the boundary; everything after trusts the types. Bad rows are reported with a line number, not crashes in the middle of a load.
- **Cue:** show an unvalidated loader failing on a row with a comma in a number.
- **Check:** "Where in the program should a bad date be noticed, and why there?"

### 3.2 Type hints and a type checker (about 10 min)
**Overview.** Hints are annotations, not enforcement; a checker (mypy shown; the starter's configured checker is what `make verify` runs) catches mismatches without running code.
- The hints you need: containers, `X | None`, `Literal`, `Path`, `-> None`.
- `mypy --strict` turns on a defined set of stricter checks (list may change between versions).
- **Cue:** a function returning `float | None` where `float` was promised; run the checker live.
- **Check:** "Does `def f(x: int)` stop `f("a")` at run time?" (no).

### 3.3 Pydantic v2 models (about 15 min)
**Overview.** `BaseModel`, `Field` constraints, `Literal`, `date`, lax coercion versus strict, `model_validate`, `model_dump`; `ConfigDict(extra="forbid", frozen=True)`; `ValidationError` collects all errors with `loc`, `msg`, `input`.
- Use v2 names; v1 names (`@validator`, `.dict()`, `parse_obj`) are deprecated. Learners find v1 answers online; make them check the version of any page.
- **Cue:** validate a dict with a string odometer and a bad date; read the error list aloud.
- **Check:** "What did coercion do to `'48210'`?" and "How do you find which field failed?" (`errors()[0]["loc"]`).

### 3.4 Validators (about 5 min)
**Overview.** `@field_validator` above `@classmethod`, `before` versus `after`, must return the value, raise `ValueError`; `@model_validator(mode="after")` for cross-field rules (errors from it have an empty `loc`).
- A blank CSV cell arrives as `""`; make "blank means missing" an explicit `before` validator.
- **Check:** "Why not use `assert` in a validator?" (skipped under `python -O`).

### 3.5 A CLI that is easy to test (about 5 min)
**Overview.** Pure `parse_rows`, thin `main(argv)` returning an exit code; errors to stderr; line numbers start at 2 after the header.
- **Cue:** show `main(["file.csv"])` called from a test with no subprocess.
- **Check:** "What does `main` return and who uses it?" (exit code; shell and CI).

### 3.6 pytest essentials (about 15 min, then the lab)
**Overview.** Plain asserts with rewritten failure output; fixtures by parameter name and `conftest.py`; `parametrize` for malformed cases; `pytest.raises(..., match=)`; `tmp_path`; `capsys`; coverage with `--cov-fail-under`.
- Test failure paths more than happy paths; one behaviour per test.
- Coverage shows what ran, not what was checked.
- **Cue:** parametrize six malformed rows, break the model, watch tests fail.
- **Check:** "A test has never failed. Is it proved?" (no; break the code once on purpose).

### 3.7 ruff, a type checker and `make verify` (about 5 min)
**Overview.** `ruff check`, `ruff check --fix`, `ruff format`; rules chosen in `pyproject.toml`; mutable-default trap (B006); one command runs everything in order.
- **Cue:** run ruff on a sample file with an unused import and a mutable default.
- **Check:** "Which findings does `--fix` repair, and which does it leave?"

## 4. Labs and project work linked to this topic
| ID | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L3` Typed Python CLI with pytest | 2 (Wed 10:30–12:30) | Small CLI that parses and validates delivery-exception CSV rows | >=8 pytest cases incl. 3 malformed-input cases; ruff + type-check clean; coverage >=80% |

Plan method: 10-minute worked example, then solo with pair review.

## 5. Common misconceptions and stall points
- "Type hints make Python statically typed." They do not run; a checker is separate.
- "Pydantic only checks types." It also coerces (lax) and applies constraints; strict mode turns coercion off.
- "Validation errors stop at the first problem." Pydantic collects all of them for one row.
- "100% coverage means done." It means lines ran.
- "`ValidationError` from a model validator names a field." It has an empty `loc`.
- Stall: environment problems (wrong Python, no virtual environment, packages installed globally). Confirm every learner can run `pytest` before the lab.
- Stall: copying the instructor's example fields. Remind learners their table is the delivery-exception CSV, with their own rules.
- Stall: importing the package in tests (`pythonpath`/layout). Show `pythonpath = ["src"]` or an editable install.
- Pydantic docs moved to https://pydantic.dev/docs/validation/latest/ ; older `docs.pydantic.dev` links redirect.

## 6. Checks for understanding
1. *Are hints enforced at run time?* No; a type checker reads code without running it.
2. *What is coercion?* Converting input to the declared type when sensible, for example `"123"` to `123`.
3. *Where do `before` and `after` validators run?* Before pydantic's parsing (raw input) versus after (typed value).
4. *How does a test check that bad input is rejected?* `with pytest.raises(ValidationError, match=...)` or inspect `excinfo.value.errors()`.
5. *Why `parametrize`?* One test function over many data rows without copying code.
6. *What does `--cov-fail-under=80` do?* Fails the run if total coverage is below 80%.

## 7. Facilitation notes
- **Mechanics:** 10-minute worked example (3.3 to 3.6 condensed), then solo coding with a pair review at the end of the lab. Floating instructor uses the 0/10/25/40 ladder; the usual first question is "what does the error say, and what does `loc` name?"
- **Pre-stage:** a working Python (3.10 or later) and a virtual environment per learner; `pydantic`, `pytest`, `pytest-cov`, `ruff` and the starter's type checker installed (confirm which one `make verify` runs; [Unverified] whether the starter uses mypy or another); a sample CSV with deliberately broken rows for the demo (different columns from the lab).
- **Hazards:** global `pip install`; copy-pasted pydantic v1 answers; learners spending the lab on perfect error messages instead of coverage of malformed cases.
- **Cost and safety:** none. No AWS and no LLM calls.
- **No-leak:** the learner file models vehicle inspections; do not publish a model for delivery-exception rows. If a learner asks, ask them to list what they would consider valid and invalid.
- **Review pairing:** pair reviews use W01-T02's etiquette; have reviewers run `make verify` on the partner's branch.

## 8. Sources
- Pydantic: https://pydantic.dev/docs/validation/latest/concepts/models/ , https://pydantic.dev/docs/validation/latest/concepts/validators/ (opened; the old docs.pydantic.dev URLs returned a 301 redirect to these)
- pytest: https://docs.pytest.org/en/stable/how-to/fixtures.html , .../parametrize.html , .../assert.html , .../tmp_path.html , .../usage.html (opened)
- pytest-cov: https://pytest-cov.readthedocs.io/en/latest/config.html (opened)
- ruff: https://docs.astral.sh/ruff/linter/ (opened); mypy: https://mypy.readthedocs.io/en/stable/command_line.html (opened)
- MIT Missing Semester 2026: https://missing.csail.mit.edu/ (opened)
- Example project run locally: Python 3.12, pydantic 2.14, pytest 9.2, pytest-cov 7.1, ruff 0.17, mypy (latest at test time) in a throwaway virtual environment.
- [Unverified] the `csv` module `newline=""` idiom page; `ruff format` options (the linter page does not cover them); which type checker the starter repo uses.
