# Python for ops: type hints, pydantic validation and pytest

> Week 1 · Topic W01-T04 · Read before Wednesday 09:30 (sections 1 to 4) and during the lab (sections 5 to 8) · About 65 min to read

## What you will learn

- Why a small program that reads messy input should check that input at its edge, and how type hints and a type checker help.
- How to write a pydantic v2 model: fields, constraints, coercion, validators, and how to read a `ValidationError`.
- How to structure a small command-line tool (a CLI) so that the logic is easy to test.
- How to write pytest tests: plain assertions, fixtures, `parametrize`, `pytest.raises`, `tmp_path`, `capsys`.
- How to run `ruff` (lint and format), a type checker (`mypy`), and a coverage threshold, and how those checks fit into one command.
- A repeatable pattern for testing malformed input.

## Why this matters for a Forward Deployed Engineer

Every Kestrel Freight system we touch starts with data that people typed: a supervisor's spreadsheet, a driver's WhatsApp message, a CSV exported by a tool nobody owns any more. It has blank cells, dates written three ways, a vehicle ID with a lowercase letter. A script that "just works on last week's file" will break on this week's, usually at 02:00, and usually in the middle of the data, so half the rows are loaded and half are not. The FDE habit is to decide, once and at the edge, what a valid row looks like, reject or report everything else with a clear message, and pin that behaviour with tests. Then the next person (often you, in six months) can change the code and know within seconds whether they broke it.

This chapter uses one worked example: a CLI that checks a **vehicle inspection log** (vehicle ID, odometer, date, result, notes). It is deliberately a different table from the one in your Wednesday lab, so you can learn the pattern without being handed the lab. Every code block labelled **tested locally** was run with Python 3.12, pydantic 2.14, pytest 9.2, pytest-cov 7.1, ruff 0.17 and mypy (see the scratch results below); versions move, so check the docs if something differs.

## Before you start

- You can write Python functions, classes and loops, and you have used `pip` or `uv` to install a package.
- You know basic git and the PR loop (W01-T02); tests belong in the same PR as the code they test.
- You have a virtual environment you can install into. Never install packages globally. For example: `uv venv && source .venv/bin/activate && uv pip install pydantic pytest pytest-cov ruff mypy` (this is the pattern used when writing this chapter).

---

## 1. Why validate at the edge

A **boundary** is where data enters your program: a file, a request, a message. Inside the boundary you want to work with data you can trust. Outside it, data is hostile in the boring sense: it is wrong in ways you did not predict.

Compare two ways to read a CSV row:

```python
# illustrative: no validation
def load(row):
    return {"odometer": int(row["odometer_km"]), "date": row["inspected_on"]}
```

If `odometer_km` is `"48,210"` this raises `ValueError` with no row number, far from the cause. If the date is `"02/03/2026"`, the code keeps it as a string and a report three functions later sorts the dates wrongly, silently.

The pattern in this chapter is:

```text
 raw input (strings)  -->  parse + validate (once, at the edge)  -->  typed objects  -->  logic
        |                          |
        |                          +--> bad row: collect a clear message with the line number
        +--> never trusted
```

Everything after the edge works with `Inspection` objects whose fields have known types and ranges.

---

## 2. Type hints

A **type hint** is an annotation that says what type a name should have:

```python
def km_to_miles(km: float) -> float:
    return km * 0.621371

names: list[str] = ["KF-102", "KF-103"]
maybe_notes: str | None = None      # str or None (Python 3.10 and later)
```

**Python does not enforce hints when the program runs.** They are for people and tools. `km_to_miles("12")` still fails only when the multiplication runs. A **type checker** reads your code without running it and reports mismatches.

### 2.1 The hints you will use most

| Hint | Meaning |
|---|---|
| `int`, `float`, `str`, `bool`, `bytes` | the basic types |
| `list[str]`, `dict[str, int]`, `tuple[int, str]`, `set[str]` | containers and their contents |
| `str \| None` | optional value (older code writes `Optional[str]`) |
| `Literal["pass", "fail"]` | exactly one of these values |
| `Iterable[T]`, `Iterator[T]` | something you can loop over; a stream of values (import from `collections.abc`) |
| `Path` | a file path (from `pathlib`) |
| `-> None` | the function returns nothing |

### 2.2 What a type checker catches

Take this file `demo.py` (tested locally):

```python
def average(values: list[int]) -> float:
    return sum(values) / len(values) if values else None


def parse(x):
    return int(x)
```

Run `mypy --strict demo.py`:

```text
demo.py:11: error: Incompatible return value type (got "float | None", expected "float")  [return-value]
demo.py:14: error: Function is missing a type annotation  [no-untyped-def]
Found 2 errors in 1 file (checked 1 source file)
```

(The line numbers are from the longer test file; yours will differ.) Two real bugs found without running anything: the function promised a `float` and can return `None` for an empty list, and a function has no hints at all.

`--strict` turns on a defined set of stricter checks (for example `--disallow-untyped-defs`, which reports any function without annotations, and `--warn-return-any`); the list may change between versions (https://mypy.readthedocs.io/en/stable/command_line.html). In a project you set it once in `pyproject.toml`:

```toml
[tool.mypy]
strict = true
plugins = ["pydantic.mypy"]
```

(Tested locally. The `pydantic.mypy` plugin teaches mypy about pydantic models. Other checkers exist, such as pyright; use the one your project's `make verify` runs.)

**What to notice:** the checker is useful *because* the hints say what you meant. Hints on function signatures give the most value for the least typing.

---

## 3. Pydantic v2: parse and validate

**Pydantic** is a library that turns untrusted input into typed objects, using your type hints as the schema. This chapter is about **version 2**; the examples below use v2 names, and older v1 names such as `@validator` and `.dict()` are deprecated (I ran `.dict()` and got `PydanticDeprecatedSince20: The dict method is deprecated; use model_dump instead`). When you search online, check the page's version.

### 3.1 A first model

```python
from datetime import date
from typing import Literal

from pydantic import BaseModel, ConfigDict, Field


class Inspection(BaseModel):
    """One row of a vehicle inspection log."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    vehicle_id: str = Field(pattern=r"^[A-Z]{2}-\d{3}$")
    odometer_km: int = Field(ge=0)
    inspected_on: date
    result: Literal["pass", "fail", "advisory"]
    notes: str | None = None
```

What each part does:

- **`BaseModel`**: the class you inherit from. The class attributes with annotations are the fields.
- **`Field(pattern=..., ge=0)`**: constraints. `pattern` is a regular expression the string must match; `ge=0` means "greater than or equal to 0".
- **`Literal[...]`**: only these exact values are valid.
- **`date`**: pydantic parses ISO-format date strings (`"2026-03-02"`) into `datetime.date`.
- **`notes: str | None = None`**: optional; absent means `None`.
- **`ConfigDict(extra="forbid", frozen=True)`**: `extra="forbid"` rejects columns you did not expect (the default is to ignore them), and `frozen=True` makes instances immutable, so assignment raises an error (https://pydantic.dev/docs/validation/latest/concepts/models/). Note that a frozen model's *nested mutable values* (like a dict inside it) can still change.

### 3.2 Validating a dictionary

```python
item = Inspection.model_validate({
    "vehicle_id": "KF-102",
    "odometer_km": "48210",          # a string, as read from a CSV
    "inspected_on": "2026-03-02",
    "result": "pass",
})
print(item)
# Inspection(vehicle_id='KF-102', odometer_km=48210, inspected_on=datetime.date(2026, 3, 2), result='pass', notes=None)
```

Tested locally. **Notice** that `"48210"` became the integer `48210` and the string date became a `date`. That conversion is called **coercion**. By default pydantic is **lax**: it accepts things that can be sensibly converted (a numeric string for an `int`). In **strict mode** it does not convert. Tested locally:

```python
class A(BaseModel):
    n: int

class S(BaseModel):
    model_config = ConfigDict(strict=True)
    n: int

A(n="12")      # n=12   (lax: converted)
A(n=3.5)       # error type: int_from_float (a float with a fractional part is rejected)
S(n="12")      # error type: int_type  (strict: a string is not an int)
```

For CSV input, lax mode is what you want, because everything arrives as text. For data you create in code, strict mode catches accidental type confusion. You choose per model.

The methods you need, by name (v2): `Model.model_validate(dict)` to validate a dictionary, `Model.model_validate_json(text)` to validate JSON text, `instance.model_dump()` for a dictionary, `instance.model_dump_json()` for JSON text (https://pydantic.dev/docs/validation/latest/concepts/models/).

### 3.3 Reading a `ValidationError`

When validation fails, pydantic raises `pydantic.ValidationError`, and it collects **all** the errors, not just the first. Tested locally:

```python
from pydantic import ValidationError

try:
    Inspection.model_validate({
        "vehicle_id": "kf-1", "odometer_km": "x",
        "inspected_on": "2026-13-40", "result": "maybe",
    })
except ValidationError as e:
    print(e)
```

Output (trimmed to the first lines of each):

```text
4 validation errors for Inspection
vehicle_id
  String should match pattern '^[A-Z]{2}-\d{3}$' [type=string_pattern_mismatch, input_value='kf-1', input_type=str]
odometer_km
  Input should be a valid integer, unable to parse string as an integer [type=int_parsing, input_value='x', input_type=str]
inspected_on
  Input should be a valid date or datetime, month value is outside expected range of 1-12 [type=date_from_datetime_parsing, ...]
result
  Input should be 'pass', 'fail' or 'advisory' [type=literal_error, input_value='maybe', input_type=str]
```

The structured form is `e.errors()`, a list of dictionaries. One entry (tested locally):

```python
{'type': 'string_pattern_mismatch',
 'loc': ('vehicle_id',),
 'msg': "String should match pattern '^[A-Z]{2}-\\d{3}$'",
 'input': 'kf-1',
 'ctx': {'pattern': '^[A-Z]{2}-\\d{3}$'},
 'url': 'https://errors.pydantic.dev/2.14/v/string_pattern_mismatch'}
```

The documentation shows the `loc` key (a tuple naming the failing field); the other keys above are what version 2.14 returned when run (the models page does not document them all, so treat the exact set as version-dependent).

**What to notice:** `loc` tells you *which field*; `msg` says *why*; `input` shows what was received. That is enough for a clear message such as `line 3: vehicle_id: String should match pattern ...`.

### 3.4 Validators for your own rules

When a rule cannot be a simple constraint, write a validator. The rules from the pydantic documentation (https://pydantic.dev/docs/validation/latest/concepts/validators/):

- Stack `@field_validator("field")` **above** `@classmethod`, with the `def` underneath both.
- `mode="after"` (the default) runs after pydantic's own parsing, receiving the typed value; `mode="before"` receives the raw input.
- The validator **must return** the value.
- Raise `ValueError` (the recommended choice) to signal a problem. `assert` also works, but is skipped when Python runs with `-O`, so do not use it for validation.
- `@model_validator(mode="after")` is an instance method that sees the whole object and returns `self`; use it for rules that involve more than one field.

```python
from pydantic import field_validator, model_validator
from typing_extensions import Self


class Inspection(BaseModel):
    ...  # fields as above

    @field_validator("notes", mode="before")
    @classmethod
    def blank_notes_become_none(cls, value: object) -> object:
        if isinstance(value, str) and not value.strip():
            return None
        return value

    @model_validator(mode="after")
    def fail_needs_notes(self) -> Self:
        if self.result == "fail" and not self.notes:
            raise ValueError("a failed inspection must have notes")
        return self
```

Tested locally. The first turns a blank cell (`""` or spaces) into `None`; the CSV reader gives `""` for empty cells, which is a very common source of surprises. The second is a business rule across two fields: a failure must have a note. An error from the model validator has an *empty* `loc` (`()`), because it belongs to the whole row, not one field. My first draft of a test assumed otherwise and failed. That failure is a good example of why the test runs.

### 3.5 Design choices to make on purpose

| Question | Choice here | Why |
|---|---|---|
| Unknown extra columns? | `extra="forbid"` | A renamed or misspelled column should be loud, not silently ignored |
| Coerce `"123"` to `123`? | lax (default) | CSV gives text |
| Blank means missing? | `before` validator to `None` | Make it explicit, once |
| Mutate after parsing? | `frozen=True` | Parsed data is a fact; changes should be new objects |
| Reject or fix bad rows? | Reject and report | Silent fixes hide upstream problems; decide with the customer |

---

## 4. A small CLI that is easy to test

A **CLI** is a command-line program. The most important design decision is the **separation of logic from I/O**:

- A **pure function** takes data in and gives data out (`parse_rows`). Easy to test.
- A **thin `main()`** handles files, printing and exit codes. Test it lightly.

```python
from __future__ import annotations

import argparse
import csv
import sys
from collections.abc import Iterable, Iterator
from pathlib import Path

from pydantic import ValidationError

from fleetlog.models import Inspection


def parse_rows(
    rows: Iterable[dict[str, str]],
) -> Iterator[tuple[int, Inspection | str]]:
    """Yield (line_number, Inspection) or (line_number, error message)."""
    for line_no, row in enumerate(rows, start=2):  # line 1 is the header
        try:
            yield line_no, Inspection.model_validate(row)
        except ValidationError as exc:
            first = exc.errors()[0]
            where = ".".join(str(p) for p in first["loc"]) or "row"
            yield line_no, f"{where}: {first['msg']}"


def main(argv: list[str] | None = None) -> int:
    parser = argparse.ArgumentParser(description="Validate an inspection log CSV.")
    parser.add_argument("path", type=Path)
    args = parser.parse_args(argv)

    bad = 0
    with args.path.open(newline="", encoding="utf-8") as handle:
        for line_no, outcome in parse_rows(csv.DictReader(handle)):
            if isinstance(outcome, str):
                bad += 1
                print(f"line {line_no}: {outcome}", file=sys.stderr)
    print(f"{bad} invalid row(s)")
    return 1 if bad else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

(Tested locally: ruff and `mypy --strict` clean; behaviour shown below.)

Points to notice:

1. **`main(argv)` takes the argument list as a parameter**, defaulting to `None` (which means "use `sys.argv`"). That lets a test call `main(["file.csv"])` without a subprocess.
2. **`main` returns an exit code**, and `SystemExit` turns it into the process exit status. `0` is success; non-zero is failure. Scripts and CI branch on this, as you saw in W01-T02.
3. **Errors go to standard error** (`file=sys.stderr`), summary to standard output, so a pipeline can separate them.
4. **Line numbers**: row 1 is the header, so data starts at line 2. A report that says "line 3" lets a supervisor open the file and look.
5. `newline=""` and `encoding="utf-8"` are what the `csv` module expects when opening a file (https://docs.python.org/3/library/csv.html). [Unverified: that page was not fetched for this chapter; this is the standard idiom.]

Running it on a small file (tested locally):

```text
$ python -m fleetlog.cli sample.csv
line 3: vehicle_id: String should match pattern '^[A-Z]{2}-\d{3}$'
1 invalid row(s)
$ echo $?
1
```

---

## 5. pytest: tests that pin behaviour

**pytest** is the standard Python test runner. A test is a function named `test_*` in a file named `test_*.py`. It uses plain `assert`; pytest rewrites assertions so that a failure shows the values.

```python
def test_first_page_has_first_rows():
    assert paginate(ITEMS, page=1, size=3) == ["row1", "row2", "row3"]
```

A failing assertion shows (tested locally, with an unrelated example):

```text
>       assert paginate(ITEMS, page=1, size=3) == ["row1", "row2", "row3"]
E       AssertionError: assert ['row4', 'row5', 'row6'] == ['row1', 'row2', 'row3']
E         At index 0 diff: 'row4' != 'row1'
```

### 5.1 Running tests

| Command | Meaning |
|---|---|
| `pytest` | run everything it discovers |
| `pytest -q` | quieter output |
| `pytest -x` | stop at the first failure |
| `pytest -k "last_page"` | run tests whose names/keywords match |
| `pytest tests/test_x.py::test_name` | run one test by node ID |
| `pytest --lf` | re-run only the tests that failed last time |
| `pytest --pdb` | drop into the debugger on failure (see W01-T05) |

`-k` and node IDs are documented at https://docs.pytest.org/en/stable/how-to/usage.html. `-x`, `--lf` and `--pdb` I ran locally; the usage page did not describe them.

### 5.2 Fixtures: shared setup

A **fixture** is a function that provides something a test needs. Decorate it with `@pytest.fixture`; a test asks for it **by naming it as a parameter**. Put shared fixtures in `conftest.py`; pytest makes them available to all tests in that directory and below, with no import (https://docs.pytest.org/en/stable/how-to/fixtures.html).

```python
# tests/conftest.py
from pathlib import Path
import pytest


@pytest.fixture
def good_row() -> dict[str, str]:
    return {
        "vehicle_id": "KF-102",
        "odometer_km": "48210",
        "inspected_on": "2026-03-02",
        "result": "pass",
        "notes": "",
    }


@pytest.fixture
def csv_file(tmp_path: Path) -> Path:
    path = tmp_path / "log.csv"
    path.write_text(
        "vehicle_id,odometer_km,inspected_on,result,notes\n"
        "KF-102,48210,2026-03-02,pass,\n"
        "KF-7,12,2026-03-02,pass,\n"
        "KF-103,100,2026-03-03,fail,\n",
        encoding="utf-8",
    )
    return path
```

Facts about fixtures:

- The default **scope** is one test (`scope="function"`): the fixture runs fresh for each test, so tests cannot affect each other. Wider scopes (`"module"`, `"session"`) exist for expensive setup.
- `yield` instead of `return` lets you run **teardown** after the test (code after the `yield`).
- **`tmp_path`** is a built-in fixture giving each test its own temporary directory as a `pathlib.Path` (https://docs.pytest.org/en/stable/how-to/tmp_path.html). Use it, not fixed file names, so tests do not leave files behind.

### 5.3 `parametrize`: one test, many cases

When tests differ only by their data, use `@pytest.mark.parametrize`. The first argument is the parameter names (a comma-separated string, or a tuple of names); the second is a list of value tuples. The test runs once per tuple (https://docs.pytest.org/en/stable/how-to/parametrize.html).

```python
import pytest
from pydantic import ValidationError
from fleetlog.models import Inspection


@pytest.mark.parametrize(
    ("field", "value"),
    [
        ("vehicle_id", "kf-102"),      # lowercase
        ("vehicle_id", "KF-7"),        # too short
        ("odometer_km", "-5"),         # negative
        ("odometer_km", "lots"),       # not a number
        ("inspected_on", "02/03/2026"),  # not ISO
        ("result", "maybe"),           # not an allowed value
    ],
)
def test_bad_field_is_rejected(good_row, field, value):
    good_row[field] = value
    with pytest.raises(ValidationError) as excinfo:
        Inspection.model_validate(good_row)
    assert excinfo.value.errors()[0]["loc"] == (field,)
```

Tested locally: six separate test cases from one function; the output lists each. Two things to notice:

- Each row is one **malformed input**. Adding a new case costs one line.
- The `good_row` fixture is a *fresh* dictionary every time, so changing it in one test does not leak to the next.

### 5.4 Testing that something fails: `pytest.raises`

`with pytest.raises(SomeError):` passes if the block raises that exception and fails if it does not. Use `match=` to check the message with a regular expression (`re.search`), or `as excinfo` to inspect `excinfo.value`, `excinfo.type` and `excinfo.traceback` (https://docs.pytest.org/en/stable/how-to/assert.html). `pytest.raises` also accepts subclasses of the expected type; to demand the exact type, assert `excinfo.type is X`.

```python
def test_fail_requires_notes(good_row):
    good_row["result"] = "fail"
    with pytest.raises(ValidationError, match="must have notes"):
        Inspection.model_validate(good_row)
```

### 5.5 Testing the CLI: `capsys`

`capsys` is a built-in fixture that captures what the code prints:

```python
def test_main_reports_bad_rows(csv_file, capsys):
    code = main([str(csv_file)])
    captured = capsys.readouterr()
    assert code == 1
    assert "line 3: vehicle_id" in captured.err
    assert "line 4: row: Value error, a failed inspection must have notes" in captured.err
    assert captured.out.strip() == "2 invalid row(s)"
```

Tested locally. Notice that the test asserts three things: the exit code, the error text on the right stream, and the summary.

### 5.6 What makes a good test

- **One behaviour per test**, named for it: `test_fail_requires_notes`, not `test_model_2`.
- **Arrange, act, assert**: set up, do the thing, check the result.
- **Test failure paths as much as the happy path.** The failure paths are where the bugs are.
- **Deterministic**: no network, no clock, no random numbers unless you control them.
- A test that has never failed is not yet proved to work. Break the code on purpose once and watch the test go red.

### 5.7 Coverage

**Coverage** measures which lines of your code ran during tests. `pytest-cov` adds it to pytest:

```bash
pytest --cov=fleetlog --cov-report=term-missing --cov-fail-under=80
```

`--cov=PKG` says what to measure, `--cov-report=term-missing` prints the line numbers that were never run, and `--cov-fail-under=80` makes the run **fail** if total coverage is below 80% (https://pytest-cov.readthedocs.io/en/latest/config.html). Tested locally:

```text
Name                       Stmts   Miss  Cover
----------------------------------------------
src/fleetlog/__init__.py       0      0   100%
src/fleetlog/cli.py           30      1    97%
src/fleetlog/models.py        23      1    96%
----------------------------------------------
TOTAL                         53      2    96%
Required test coverage of 80% reached. Total coverage: 96.23%
```

**A warning about coverage:** it tells you what was *run*, not what was *checked*. A test with no assertions gives 100% coverage and no protection. Use the threshold as a floor, and use `term-missing` to find the lines you forgot, especially error branches.

---

## 6. ruff and a type checker: one command to check style and types

**Ruff** is a fast linter (finds likely bugs and style problems) and formatter. Commands from the documentation (https://docs.astral.sh/ruff/linter/):

- `ruff check` lints files; `ruff check --fix` also applies fixes that are safe.
- `ruff check --select F401` enforces only a given rule; `--extend-select B` adds rules.
- `ruff format` formats code (`ruff format --check` tells you if files would change). The linter page does not cover `ruff format`; I ran it locally.
- Rules are chosen in `pyproject.toml`, for example:

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]
```

(`E`/`F` are pycodestyle and Pyflakes basics, `I` is import sorting, `B` is the bugbear set, `UP` suggests modern syntax. Rule sets and defaults change between versions; read the rules page of your installed version.)

**What ruff caught in a sample file (tested locally):**

```text
demo.py:1:1: I001 [*] Import block is un-sorted or un-formatted
demo.py:1:8: F401 [*] `os` imported but unused
demo.py:2:8: F401 [*] `json` imported but unused
demo.py:5:41: B006 Do not use mutable data structures for argument defaults
```

The last one is a classic Python trap:

```python
def add_tag(tag: str, tags: list[str] = []) -> list[str]:
    tags.append(tag)
    return tags
```

The default list is created once and shared by every call, so tags pile up across calls. Use `None` and create the list inside. `[*]` marks findings that `--fix` can repair automatically (the two unused imports and the sort order here); the mutable default is not auto-fixed.

### 6.1 One command

Put the checks behind a single command so nobody has to remember the list. In the starter repository that command is `make verify`. A hypothetical version of the relevant lines (illustrative; the starter's actual contents may differ):

```make
verify:
	ruff check .
	ruff format --check .
	mypy src tests
	pytest -q --cov=fleetlog --cov-fail-under=80
```

`make` stops at the first command that returns non-zero, so the first failing check is the last thing you see. Run it before every push.

---

## 7. A project layout that works

```text
fleetlog/
  pyproject.toml
  src/fleetlog/
    __init__.py
    models.py
    cli.py
  tests/
    conftest.py
    test_models.py
    test_cli.py
```

The `pyproject.toml` that ran this chapter's example (tested locally):

```toml
[project]
name = "fleetlog"
version = "0.1.0"
requires-python = ">=3.10"
dependencies = ["pydantic>=2"]

[tool.pytest.ini_options]
pythonpath = ["src"]
testpaths = ["tests"]

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP"]

[tool.mypy]
strict = true
plugins = ["pydantic.mypy"]
```

`pythonpath = ["src"]` lets pytest import `fleetlog` from the `src` folder without installing the package. Installing the project in your environment in editable mode is the other common way. The source layout (code under `src/`) keeps tests from importing the wrong copy of your code by accident.

---

## 8. The pattern, in six steps

1. **Write down what a valid row looks like**, in words, with the customer if you can. Include what to do about blanks and extras.
2. **Model it** with pydantic fields and constraints; add validators only for what constraints cannot say.
3. **List malformed inputs** (the awkward cases: blank, wrong case, wrong format, negative, extra column, missing column, wrong type).
4. **Test each malformed input** with `parametrize`; check which field the error names.
5. **Keep logic pure; keep I/O thin.** Test the pure part heavily and `main()` lightly.
6. **Run the checks**: ruff, mypy, pytest with a coverage floor, in one command.

---

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Instead |
|---|---|---|
| Using pydantic v1 names (`@validator`, `.dict()`, `parse_obj`) | Deprecated in v2; breaks on v3 | `@field_validator`, `model_dump`, `model_validate` |
| Forgetting `@classmethod` under `@field_validator` | The validator is not set up correctly | Stack `@field_validator` above `@classmethod` |
| Not returning the value from a validator | The field becomes `None` | Always return the (possibly changed) value |
| Using `assert` for validation | Skipped when Python runs with `-O` | Raise `ValueError` |
| Leaving `extra` at the default | Typos in column names are silently ignored | `extra="forbid"` for strict inputs |
| Treating blank CSV cells as valid text | `""` slips through | A `before` validator to `None`, or a `min_length` |
| Testing only the happy path | The failure paths are untested | `parametrize` over malformed inputs |
| Tests that share mutable state | One test breaks another | Fresh fixtures per test; `tmp_path` |
| Chasing 100% coverage with assertion-free tests | False confidence | Assert behaviour; use coverage to find gaps |
| Hard-coding file paths in tests | Fails on other machines | `tmp_path` |
| Installing into the global Python | Version clashes | A virtual environment per project |
| Mutable default arguments | Shared state between calls | `None` default, create inside |

---

## Try it yourself

Use a fresh virtual environment and a throwaway project. Not the graded lab.

**1. Model a different table.** Design a pydantic model for one row of a *maintenance ticket* CSV: `ticket_id` (like `T-0042`), `opened_on` (a date), `priority` (one of `low`, `normal`, `urgent`), `estimate_hours` (a number from 0.5 to 40). Try five good rows and five bad ones. *A good answer:* each bad row raises `ValidationError` with the right `loc`, and `e.errors()` gives you the message to print.

**2. Add a cross-field rule.** Add a rule: `urgent` tickets must have an estimate of 8 hours or less. Use a `model_validator(mode="after")`. *A good answer:* the error appears with an empty `loc`, and you can say why.

**3. Parametrize.** Write one `parametrize` test with at least six malformed rows. *A good answer:* each case is one line, and the test checks which field failed.

**4. Break a test on purpose.** Remove one constraint from your model (for example `ge=0`). Run the tests. Does something fail? *A good answer:* yes. If nothing fails, you have found a missing test; add it.

**5. Run the whole chain.** Install `ruff`, `mypy`, `pytest` and `pytest-cov`. Run `ruff check .`, `ruff format --check .`, `mypy --strict src tests` and `pytest --cov=<yourpkg> --cov-fail-under=80`. Fix what they say. *A good answer:* all four exit 0, and you can explain one finding each tool made.

---

## Self-check

1. Does Python enforce type hints when a program runs? What does a type checker do instead?
2. What is "coercion" in pydantic's default mode? Give an example. How does strict mode differ?
3. What is the order of decorators for a pydantic v2 field validator? What must a validator return, and what should it raise?
4. When would you use `mode="before"` and when `mode="after"`?
5. What do the `loc`, `msg` and `input` entries of a validation error tell you?
6. Why design `main(argv=None)` and a separate pure function?
7. What does `@pytest.mark.parametrize` save you, and what does `tmp_path` give you?
8. A test suite shows 100% coverage. Does that prove the code works? Why or why not?

<details>
<summary>Answers</summary>

1. No. Hints are not enforced at run time. A type checker reads the code without running it and reports mismatches, such as a function returning `float | None` where `float` was promised.
2. Coercion is converting input to the field's type when it can be done sensibly, for example `"48210"` becoming `48210` for an `int` field. Strict mode does not convert: a string for an `int` field is an error.
3. `@field_validator("name")` above `@classmethod`, then the `def`. It must return the value, and should raise `ValueError` (not rely on `assert`).
4. `before` receives raw input, so use it to clean or normalise it before pydantic's own parsing (for example blank string to `None`). `after` receives the typed, parsed value, so use it for rules about the value.
5. `loc` is the path of the failing field, `msg` is the reason, `input` is what was received.
6. So tests can call `main([...])` without a subprocess and the logic can be tested without files or printing.
7. `parametrize` runs one test function over many data rows without copying the test; `tmp_path` gives each test its own temporary directory as a `Path`.
8. No. Coverage measures which lines ran, not whether anything was checked. Tests without assertions give coverage and no protection.

</details>

---

## Glossary

- **Boundary:** where outside data enters your program.
- **Type hint / annotation:** a declaration of a name's expected type, not enforced at run time.
- **Type checker (mypy, pyright):** a tool that checks hints without running the code.
- **Pydantic:** a library that validates and converts input using type hints.
- **Coercion / lax mode:** converting input to the declared type when sensible; the default.
- **Strict mode:** pydantic mode that does not convert between types.
- **Validator:** a function that checks or changes a field or a whole model.
- **ValidationError:** the exception pydantic raises, carrying all errors.
- **CLI:** a command-line program.
- **Pure function:** a function whose output depends only on its inputs and which has no side effects.
- **Fixture:** a pytest function that provides setup a test needs.
- **Parametrize:** running one test with many sets of arguments.
- **Coverage:** the share of code lines executed by tests.
- **Linter / formatter:** a tool that finds likely problems / rewrites code to a standard layout (ruff does both).
- **Virtual environment:** an isolated set of installed packages for one project.

---

## Further reading

All opened while preparing this chapter.

- Pydantic: models: https://pydantic.dev/docs/validation/latest/concepts/models/. `model_validate`, `model_dump`, `ConfigDict`.
- Pydantic: validators: https://pydantic.dev/docs/validation/latest/concepts/validators/. Field and model validators, modes, and `ValueError` versus `AssertionError`.
- pytest: fixtures: https://docs.pytest.org/en/stable/how-to/fixtures.html. Scopes, `yield` teardown, `conftest.py`.
- pytest: parametrize: https://docs.pytest.org/en/stable/how-to/parametrize.html. Syntax and marks on single cases.
- pytest: assertions and `pytest.raises`: https://docs.pytest.org/en/stable/how-to/assert.html. `match=` and `excinfo`.
- pytest: `tmp_path`: https://docs.pytest.org/en/stable/how-to/tmp_path.html. Temporary directories per test.
- pytest: usage: https://docs.pytest.org/en/stable/how-to/usage.html. `-k` and node-ID selection.
- pytest-cov configuration: https://pytest-cov.readthedocs.io/en/latest/config.html. `--cov`, `--cov-report`, `--cov-fail-under`.
- Ruff linter: https://docs.astral.sh/ruff/linter/. `ruff check`, `--fix`, and rule selection.
- mypy command line: https://mypy.readthedocs.io/en/stable/command_line.html. What `--strict` turns on.
- MIT Missing Semester, 2026, "Code Quality" and "Packaging and Shipping Code": https://missing.csail.mit.edu/. Context for tooling and layout.

---

## How this connects to your lab

Lab `W1-L3` (2 hours, Wednesday 10:30 to 12:30) asks you to build a small typed Python CLI that parses and validates delivery-exception CSV rows, with pytest tests. You will be judged on whether the tests cover malformed input (at least three malformed-input cases are required), whether `ruff` and the type checker are clean, and whether coverage reaches the threshold in the lab's pass criteria.

This chapter taught the pattern on a different table so that you can apply it without being given the answer: decide what a valid row is, model it, list the ways it can be wrong, test each, keep logic pure, and run the checks together. Decide your own columns and rules from the lab's description; do not copy the model above. The instructor does a ten-minute worked example first, and you then work solo with a pair review. If you get stuck, the first question will be "what does the error say and which field does `loc` name?"
