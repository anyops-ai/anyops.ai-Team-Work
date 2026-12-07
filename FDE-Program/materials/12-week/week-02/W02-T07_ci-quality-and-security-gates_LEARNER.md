# CI quality and security gates: checks that can actually fail

> Week 2 · Topic W02-T07 · Read before/after: read sections 1 to 3 before Thursday 09:00, the rest before the lab · About 55 min to read

## What you will learn

- What a gate is, how an exit code turns into a blocked merge, and why a gate that cannot fail is worse than none.
- How to enforce tests, a coverage floor and linting in CI, with realistic output.
- How secret scanning with gitleaks works, and what to do (in the right order) when it finds something.
- How image scanning with Trivy works, how to triage a finding, and how to suppress one honestly.
- How branch protection and required status checks make the gates binding, using the current GitHub setting names, and the traps that silently disable them.
- How to prove a gate works by making it fail on purpose, and how to spot `continue-on-error` and similar escape hatches.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's late-penalty numbers feed money decisions, so a silent regression in a parsing function is expensive. Imagine the pipeline has a "test" job that is green on every pull request. Months later someone discovers that the job ran `pytest || true` and has never failed in its life. The customer's finance team lost trust not because a bug happened but because the safety net was painted on. As an FDE you set up the controls the customer will lean on after you leave; you must be able to show that each control has been seen to fail and that nobody can merge around it.

## Before you start

- The pipeline basics and OIDC from `W02-T06_github-actions-and-oidc-to-aws_LEARNER.md` (jobs, steps, `needs`, `permissions`).
- Tests with pytest and linting with ruff from Week 1 (`../week-01/W01-T04_python-for-ops-types-pydantic-pytest_LEARNER.md`, `../week-01/W01-T05_debugging-and-code-quality_LEARNER.md`).
- Containers and scanning basics from `W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md`.
- Secrets hygiene from `../week-01/W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md`.

Snippets are marked `tested locally` (I ran them in a Python 3.10 virtual environment with pytest, pytest-cov and ruff) or `illustrative` (gitleaks, Trivy and GitHub settings were not run here).

---

## 1. What a gate is

A **gate** is an automated check whose failure stops a change from moving forward. It has four parts, and all four must work:

```text
  check runs  ->  exit code non-zero  ->  job turns red  ->  branch protection requires that job  ->  merge button disabled
     (1)               (2)                    (3)                         (4)
```

1. **The check runs** on every change (not only on some branches or paths).
2. **A problem produces a non-zero exit code.** CI treats exit code 0 as success and anything else as failure. This is the only language the pipeline speaks.
3. **The job turns red.** A failed step fails its job (unless something overrides it, section 8).
4. **The platform enforces it.** A red check that is not *required* is advice. Branch protection or a ruleset makes it binding.

Break any link and the gate is decorative. The rest of this chapter walks the chain from the check to the merge button, then shows how to prove each link.

**Principle: red first.** A check you have never seen fail has not been proven to work. When you add a gate, you deliberately introduce the problem it should catch, watch the pipeline go red, then remove the problem. Teams that skip this step ship gates that pass forever.

---

## 2. Tests and a coverage threshold

**Coverage** measures which lines of your code ran during the tests. A **coverage threshold** fails the run if the percentage is below a floor. With pytest-cov the flag is `--cov-fail-under`.

### 2.1 Worked example (tested locally)

A tiny module and one test:

```python
# pkg/notes.py
def late_minutes(promised: int, actual: int) -> int:
    return max(0, actual - promised)

def penalty(minutes_late: int, rate_per_hour: float) -> float:
    if minutes_late <= 0:
        return 0.0
    if minutes_late > 24 * 60:
        raise ValueError("over a day late: escalate to a human")
    return round(minutes_late / 60 * rate_per_hour, 2)
```

```python
# tests/test_notes.py  (only one function is tested)
from pkg.notes import late_minutes
def test_late():
    assert late_minutes(10, 25) == 15
```

Run with a 70 % floor:

```bash
python -m pytest -q --cov=pkg --cov-report=term-missing --cov-fail-under=70
```

Output when run:

```text
.
ERROR: Coverage failure: total of 38 is less than fail-under=70
...
Name              Stmts   Miss  Cover   Missing
-----------------------------------------------
pkg/__init__.py       0      0   100%
pkg/notes.py          8      5    38%   5-9
-----------------------------------------------
TOTAL                 8      5    38%
FAIL Required test coverage of 70% not reached. Total coverage: 37.50%
1 passed in 0.02s
```

Notice three things. The test **passed** (`1 passed`) yet the run **failed**: the gate is about how much is tested, not only whether tests pass. The `Missing` column says lines 5 to 9 never ran, which is where `penalty` lives. And the process exit code is non-zero (I checked: `1`).

Now add tests for `penalty` (a normal case, a zero case, and the "too late" error) and run the same command:

```text
Name              Stmts   Miss  Cover
-------------------------------------
pkg/__init__.py       0      0   100%
pkg/notes.py          8      0   100%
-------------------------------------
TOTAL                 8      0   100%
Required test coverage of 70% reached. Total coverage: 100.00%
3 passed in 0.02s
```

The gate is green because the code is exercised, which is a good outcome; but see 2.2.

### 2.2 What coverage does and does not tell you

- It tells you which lines **ran**. It does not tell you whether the **assertions** checked anything useful. A test that calls a function and asserts nothing earns coverage and proves nothing.
- A floor (70 % in this program's lab) is a **minimum bar**, not a goal. Chasing 100 % tends to produce weak tests that satisfy the number. Use the `Missing` column as a to-do list: untested branches in money-handling code first.
- Branch coverage (`--cov-branch` in pytest-cov) counts both sides of each `if`; consider it for logic-heavy code.
- Do not "fix" a failing gate by lowering the threshold in the same pull request that dropped the coverage, unless a reviewer agrees why. Make threshold changes visible and deliberate.
- Do not exclude files from coverage to reach the number. Exclusions (`omit` settings) are suppressions; they need a written rationale (section 7).

### 2.3 Linting

A **linter** flags likely bugs and style problems without running the code. `ruff check .` exits non-zero when it finds problems. Tested locally on a file containing `import os,sys` with nothing using them:

```text
I001 [*] Import block is un-sorted or un-formatted
F401 [*] `os` imported but unused
F401 [*] `sys` imported but unused
Found 3 errors.
```

and the exit code was `1`. In CI, run lint as its own job so a style slip fails fast (about a minute) before the slower tests run.

### 2.4 The CI job (illustrative)

```yaml
test:
  runs-on: ubuntu-latest
  timeout-minutes: 10
  steps:
    - uses: actions/checkout@v6
    - uses: actions/setup-python@v6
      with:
        python-version: "3.12"
        cache: pip
    - run: pip install -r requirements-dev.txt
    - run: python -m pytest -q --cov=app --cov-report=term-missing --cov-fail-under=70
```

There is no `|| true`, no `continue-on-error`, and no `if: always()` on a step that decides pass or fail. Section 8 explains why those matter.

---

## 3. Secret scanning with gitleaks

**gitleaks** scans files and git history for patterns that look like secrets (API keys, tokens, private keys). It is a gate because a secret committed to a repository is effectively published: git keeps history, forks copy it, and automated scrapers find leaked cloud keys quickly.

### 3.1 Running it

Commands below follow the gitleaks README (illustrative; not run here):

```bash
# scan the git history of the current repo
gitleaks git -v

# scan a directory or file (no git history)
gitleaks dir -v path/to/dir

# useful flags
gitleaks git --redact --report-path gitleaks-report.json
```

- `--redact` hides the secret value in logs and standard output. Use it in CI; build logs are widely readable.
- `--report-path` writes a report file you can upload as an artifact.
- Exit code: the README lists 0 for no leaks and 1 for leaks or errors; `--exit-code` changes the code returned when leaks are found (default 1). Leave it at the default for a gate.
- The older `detect` command was "deprecated in v8.19.0 and is hidden from help", so tutorials that say `gitleaks detect` are out of date; use `git` or `dir`.

**Git history matters.** A scan of only the latest files misses a secret that was committed and then deleted in the next commit; it still lives in history. In CI the default checkout is shallow, so the gitleaks Action example checks out with `fetch-depth: 0` (full history):

```yaml
name: gitleaks
on:
  pull_request:
  push:
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v3     # pin a full commit SHA in real use
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GITLEAKS_LICENSE: ${{ secrets.GITLEAKS_LICENSE }}
```

*(illustrative; shape from the gitleaks-action README)*. Licensing note from that README: scanning repositories **owned by an organization** requires a licence key (a free key is available); personal-account repositories do not. If that is a blocker, running the gitleaks command-line tool directly in a step is an alternative; check its install instructions.

Shift left too: a **pre-commit hook** runs gitleaks on your machine before the commit exists. The README shows a `.pre-commit-config.yaml` pointing at the gitleaks repository with hook `id: gitleaks`, and `pre-commit install` to activate it. It can be skipped with `SKIP=gitleaks git commit`, which is why the CI gate must still exist: **the local hook is a convenience, the CI check is the control**.

### 3.2 When it finds something: the right order

1. **Treat the secret as burned.** Rotate or revoke the credential *first*. Rewriting git history does not un-leak a secret that has already been pushed or cloned.
2. **Find the exposure window.** When was it pushed, where (branches, forks, logs, packages)? For cloud keys, check the provider's access logs for use.
3. **Remove it from the code** and load it from the environment or a secrets manager (W01-T09).
4. **Only then consider cleaning history**, if policy requires it, with the team's agreement.
5. **Add the allow-rule only if the finding is a false positive**, with a written reason (section 7).

### 3.3 False positives and baselines

- `.gitleaksignore` at the repository root lists the **fingerprint** of an accepted finding. The README gives the format as `commit:file:rule-id:line` and marks the feature experimental.
- A `.gitleaks.toml` can define allowlists with `paths`, `regexes`, `commits` or `stopwords`, per rule or globally.
- A **baseline** (`--baseline-path`) tells gitleaks to report only *new* findings, which helps when adopting the tool on an old repository with known history. A baseline is a suppression of every old finding at once; record who accepted that and why.

The mistake to avoid: adding a broad path allowlist (for example, an entire `tests/` folder) to make the build green. A real secret pasted into a test file would then be invisible. Allow the narrowest thing that is genuinely not a secret.

---

## 4. Image scanning with Trivy

**Trivy** scans for known vulnerabilities (**CVEs**, entries in a public database of known flaws), misconfigurations and secrets. For a container image it lists vulnerable packages in the base image and your dependencies.

### 4.1 Running it

Illustrative command (not run here):

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed myapp:ci-abc123
```

- `--severity` filters by level. The Trivy filtering page shows `trivy image --severity HIGH,CRITICAL ruby:2.4.0`.
- `--ignore-unfixed` skips vulnerabilities that have no fix yet. The docs call it shorthand for ignoring the statuses `affected`, `will_not_fix`, `fix_deferred` and `end_of_life`.
- To make findings fail the process, Trivy uses an exit-code setting; the Trivy GitHub Action exposes it as `exit-code: '1'`. [Unverified: I confirmed the `exit-code` input in the Action README, but the filtering page I opened did not cover the CLI `--exit-code` flag; check `trivy image --help`.]

In a workflow, the Action's README gives this shape (illustrative):

```yaml
- name: Scan image
  uses: aquasecurity/trivy-action@v0.36.0     # pin a full commit SHA in real use
  with:
    image-ref: 'docker.io/my-organization/my-app:${{ github.sha }}'
    format: 'table'
    exit-code: '1'
    ignore-unfixed: true
    severity: 'CRITICAL,HIGH'
```

Scan **the image you will ship**. Build the image, scan that exact image (by the tag you built, preferably the digest), then push it. If you scan one build and push another, the scan proves nothing about what customers run.

### 4.2 Triage: what to do with a finding

For each CVE the scanner reports, work through the same questions and write down the answer:

| Question | Why |
|---|---|
| Is a fixed version available? | If yes, upgrade the base image or dependency; the finding disappears. |
| Which package, and is it used? | A vulnerable library installed but never loaded is lower risk than one on the request path. |
| What does the severity mean here? | A critical in a build tool not shipped in the final stage may be irrelevant; a multi-stage build (W02-T04) removes most of these. |
| Can it be reached? | Needs a network path or input the attacker controls? |
| What is the decision? | Fix, accept with expiry and owner, or escalate. |

The best fix is usually to **make the image smaller**: a slim base, multi-stage builds, no compilers or package managers in the runtime layer. Less software means fewer findings.

### 4.3 Suppressing a finding responsibly

Trivy reads an ignore file. From the filtering documentation:

```text
# .trivyignore
# Accepted: library only used in an offline admin script, not in the service.
# Owner: platform team. Ticket: KF-231. Revisit when base image updates.
CVE-2019-14697 exp:2027-03-01
```

- One finding ID per line; `#` starts a comment.
- `exp:YYYY-MM-DD` gives the suppression an **expiry**. After that date the finding fails the build again, so nothing is accepted forever by accident. (The docs' own example is `CVE-2019-14697 exp:2023-01-01`.)
- A YAML form, `.trivyignore.yaml`, is documented as experimental, must be passed with `--ignorefile`, and has a `statement` field for the reason (the docs note it is "not used for filtering", it is for humans), plus `expired_at`, `paths` and `purls`.
- Trivy also supports **VEX** (Vulnerability Exploitability Exchange) documents, a standard way to state "this vulnerability is not exploitable in this product", for vulnerabilities only.

The rule for this program: **no suppression without a written rationale, an owner and an expiry**, reviewed in a pull request like code. An ignore file with bare CVE IDs and no comments is the same as turning the gate off, slowly.

### 4.4 The scanner is also a dependency

In March 2026 the `aquasecurity/trivy-action` version tags were hijacked and a credential-stealing payload was served to pipelines that referenced those tags. The GitHub advisory GHSA-69fq-xp46-6x23 describes 76 of 77 tags affected, and recommends rotating any secrets reachable from affected pipelines and pinning GitHub Actions "to full commit SHAs instead of mutable version tags". Lessons for gates: security tools run with your pipeline's privileges; pin them by SHA; and keep the pipeline's own credentials short-lived and narrow (OIDC from the last chapter) so a compromised step has little to steal.

---

## 5. Branch protection and required checks

A green or red check only matters if the platform refuses to merge on red. In GitHub there are two mechanisms: classic **branch protection rules**, and the newer **rulesets**. GitHub's own page on protected branches notes that only one branch protection rule applies at a time (overlapping rules can be hard to predict) and recommends rulesets as an alternative.

### 5.1 Setting names to look for (branch protection rule)

Labels as written on the GitHub documentation page:

- **Require a pull request before merging** (changes go through a PR). With it, **Require approvals** and a "Required number of approvals before merging" dropdown.
- **Require status checks to pass before merging**, with a search field where you pick the checks to require. Optional: **Require branches to be up to date before merging**, which makes the PR run against the latest protected-branch code.
- **Do not allow bypassing the above settings** (apply the protections without exceptions).
- Under "Rules applied to everyone including administrators" you will find the force-push options.

In rulesets, the rule headings include **Require a pull request before merging**, **Require status checks to pass** (the heading on the page is longer; look in the UI), **Block force pushes**, and **Restrict deletions**. Rulesets also let you define who may bypass. Console labels change; if a label here does not match your screen, trust the screen and the docs.

### 5.2 How a check becomes "required"

You pick it from the search field. Practical rules (and one guess flagged):

- You require the **check name** GitHub shows on a pull request, which comes from the job. Give jobs stable, unique names (`lint`, `test`, `gitleaks`, `image-scan`). [Unverified: that the required name is exactly the job's `name`; confirm on a real pull request.]
- A required check must have been reported at least once before it appears in the list; push a PR with the workflow first.
- If a check and a commit status share a name, GitHub's page says both must pass.

### 5.3 Traps that silently disable the gate

From GitHub's "troubleshooting required status checks" page:

| Situation | What happens |
|---|---|
| A **job** is skipped by an `if:` condition | It reports "Success". A required job that is skipped counts as passing. |
| A **workflow** is skipped by path filtering, branch filtering or a commit message | Its checks stay "Pending" and block merging. GitHub's advice: "Avoid requiring workflows that can be skipped." |
| A job that depends (`needs`) on a failed job | The dependent job is skipped, which may not block merging; use a final aggregate job with `if: always()` that you require (my reading of the search summary of that page; verify in the docs). |

Other holes to close deliberately:

- **Administrators and bypass lists.** If admins can bypass, an "emergency" merge skips every gate. Decide who may bypass and make the use visible. The setting **Do not allow bypassing the above settings** exists for this.
- **Pushes straight to `main`.** Without protection the gates run after the damage. Require pull requests.
- **Gates only on `pull_request`.** If a gate runs only for PRs from branches in the same repository and not for the merge result, check that it also runs on `push` to `main` or in a merge queue (merge queues need the `merge_group` event).
- **Stale approvals and unreviewed workflow changes.** A pull request can edit the workflow file that defines the gate. Protect `.github/workflows/` with code owners or rulesets so a gate cannot be quietly weakened.

---

## 6. Proving a gate can fail

Because a gate you have never seen fail may be fake, build the proof into your process:

1. **Write the gate.**
2. **Open a throwaway branch** that deliberately violates it: lower the coverage below the floor (delete a test), add something the secret scanner should recognise, depend on an image with a known critical finding.
3. **Open a pull request and watch it.** Expected: the specific job is red, the others as appropriate, and the **Merge** button is disabled with a message naming the required check.
4. **Record evidence**: a link to the red run and a screenshot of the blocked merge.
5. **Remove the violation** and watch it go green.
6. **Keep the proof repeatable.** Leave a note (in the repo README or a pull-request description) saying how to repeat step 2 so the next engineer can re-prove the gate after changing the pipeline.

Two cautions. Never seed a **real** secret; use a throwaway value and make sure you understand how your scanner decides something looks like a secret (this is part of the lab: choosing a seed the scanner recognises takes a little reading of its rules). And do the experiment on a branch you will delete, never on `main`.

---

## 7. Suppressions need written rationale

Every mechanism above has an off-switch: coverage `omit`, gitleaks allowlist and ignore files, Trivy ignore files, `# noqa` comments for the linter. They are legitimate; unreviewed suppressions are how gates die. Use this template in a comment next to each suppression:

```text
What:    CVE-XXXX-YYYY in package foo 1.2.3 (image app:ci)
Why:     only used in the offline report generator, not loaded by the service
Risk:    low; no network input reaches it
Owner:   @alice  (platform)
Expires: 2027-03-01 (then fails again)
Link:    ticket KF-231
```

Review rules: a suppression change is a code change and needs a reviewer; expiry dates beat "revisit later"; count suppressions and report the number at each retro.

---

## 8. Escape hatches: do not trust `continue-on-error`

Several GitHub Actions features can turn a red step into a green job. Know them so you can spot them in review.

| Feature | What the GitHub docs say it does | Why it can hide a failure |
|---|---|---|
| Step `continue-on-error: true` | "Prevents a job from failing when a step fails. Set to `true` to allow a job to pass when this step fails." | The scanner step fails and the job is still green. |
| Job `continue-on-error: true` | "Prevents a workflow run from failing when a job fails. Set to `true` to allow a workflow run to pass when this job fails." | The whole job can be red while the run is green. |
| `\|\| true` or `; exit 0` in a script | Shell-level: the command's failure is discarded | I confirmed locally: the same failing pytest command returned exit code `0` once `\|\| true` was appended. |
| Tool flags that set the exit code to 0 | For example an `exit-code: '0'` input | The tool reports problems but never fails. |
| `if: always()` / `if: failure()` on the gate step | Changes when the step runs, not what it returns | Usually harmless, but check the step still fails the job |
| Severity filters that are too narrow | e.g. scanning `CRITICAL` only | Some findings never reach the gate; fine if deliberate, not if accidental |

How to review: search the workflow files for `continue-on-error`, `|| true`, `exit-code: '0'` and `if: always()`; each hit needs a comment explaining why it is acceptable (for example "non-blocking nightly report, not a required check"). `continue-on-error` is fine for experimental or informational jobs; it is wrong for any job you name in branch protection.

---

## Common mistakes and how to avoid them

1. **Adding a gate and never seeing it fail.** Do the red-first proof and keep the evidence.
2. **`|| true` "to keep the build green while we fix it".** The build is now always green. Use a time-boxed, expiring suppression instead.
3. **Chasing a coverage number with empty tests.** Read the `Missing` lines and test behaviour with assertions.
4. **Fixing a leaked secret by deleting the line.** Rotate it first; history and clones still hold it.
5. **Scanning a different image from the one you ship.** Scan the built artifact by tag or digest, then push that.
6. **Required workflow skipped by path filter.** The check stays Pending and blocks everyone; or a skipped job is counted as success. Require stable, unconditional jobs.
7. **Allowlisting a whole folder or a whole CVE class.** Keep suppressions narrow, with owner and expiry.
8. **Leaving admin bypass on by default.** Decide deliberately who can bypass and how it is recorded.
9. **Referencing the scanner Action by a mutable tag.** Pin a full SHA.

---

## Try it yourself

1. **Make a coverage gate fail on purpose.** In a small throwaway Python project, write two functions and one test. Run `python -m pytest --cov=<pkg> --cov-fail-under=70`, observe the exit code with `echo $?`, then add tests until it passes. *Good answer:* a failure message naming the percentage, exit code non-zero, `Missing` lines identify untested code, green after tests.
2. **Spot the hatch.** In this snippet, which lines make the gate unreliable and why? `- run: trivy image --severity CRITICAL myapp || true` and `- uses: gitleaks/gitleaks-action@v3` with `continue-on-error: true`. *Good answer:* `|| true` throws away the scanner's exit code; `continue-on-error: true` lets the job pass when the step fails; both mean the gate can never block.
3. **Write a suppression.** You decide to accept a finding for a library used only by an offline script. Write the `.trivyignore` entry with a comment (what, why, owner, ticket) and an expiry. *Good answer:* a `#` comment block plus `CVE-... exp:YYYY-MM-DD`; expiry within a few months.
4. **Predict the merge button.** A required check `integration` runs only when files under `src/` change (path filter). A PR edits only `README.md`. What does GitHub show, and what is your fix? *Good answer:* the check stays Pending (workflow skipped by path filter) and blocks the merge; do not require path-filtered workflows, or make the required job run unconditionally and skip steps inside it.
5. **Order the response.** A scan flags what looks like an access key in a commit from three weeks ago. Put these in order: rewrite history, rotate the key, check access logs, remove it from code, add an allow-rule if false positive. *Good answer:* rotate; check logs for the exposure window; remove from code (use env or secrets manager); consider history rewrite; allowlist only if it was a false positive and with a rationale.

---

## Self-check

1. What four links make a gate effective?
2. Why can a test run fail even though every test passed?
3. Why must gitleaks scan history and not only the working tree?
4. What is the first action when a real secret is found in a commit?
5. What does `exp:` do in a `.trivyignore` entry, and why is it valuable?
6. A job skipped by an `if:` condition reports what status, and why is that a risk for required checks?
7. Name three ways a failing step can still produce a green pipeline.
8. Why must the scanner Action be pinned by SHA?

<details>
<summary>Answers</summary>

1. The check runs on every change; failure yields a non-zero exit code; the job turns red; branch protection or a ruleset requires that check.
2. A coverage threshold (`--cov-fail-under`) fails the run when coverage is below the floor, regardless of test results.
3. A secret deleted in a later commit is still in history, cloned repositories and forks; scanning only current files misses it.
4. Rotate or revoke the credential. Cleaning code or history does not make it safe again.
5. It sets an expiry date for the suppression; after that date the finding fails the build again, so accepted risk cannot live forever by accident.
6. "Success". A required job skipped by a condition counts as passing, so the gate can be silently bypassed.
7. `continue-on-error`, `|| true` (or `exit 0`), a tool flag that sets exit code 0, too-narrow severity filters, scanning the wrong artifact, a non-required check.
8. Tags can be moved; in March 2026 trivy-action tags were hijacked to deliver an infostealer. A full commit SHA cannot be silently changed.

</details>

---

## Glossary

- **Branch protection rule**: a repository setting that restricts how a branch can change (PRs, required checks, force pushes).
- **CVE**: an identifier for a publicly known vulnerability.
- **Coverage**: percentage of code lines (or branches) executed during tests.
- **Exit code**: the number a process returns; 0 means success.
- **Gate**: an automated check that blocks progress on failure.
- **Linter**: a tool that flags likely bugs and style problems statically.
- **Required status check**: a check that must pass before merging.
- **Ruleset**: GitHub's newer, layered way to define branch and tag rules.
- **Suppression**: an explicit instruction to ignore a finding; needs a rationale.
- **VEX**: a statement of whether a vulnerability is exploitable in a product.

---

## Further reading

Opened while writing this chapter (December 2026); tool flags and UI labels change, so the docs win over this text.

- gitleaks README: https://github.com/gitleaks/gitleaks . Commands, redaction, baselines, ignore file, allowlists, pre-commit.
- gitleaks-action README: https://github.com/gitleaks/gitleaks-action . Workflow shape and the organization licence note.
- Trivy filtering: https://trivy.dev/latest/docs/configuration/filtering/ . Severity, unfixed filter, ignore files, expiry, VEX.
- trivy-action README: https://github.com/aquasecurity/trivy-action . Workflow shape and `exit-code` input.
- Trivy advisory GHSA-69fq-xp46-6x23: https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23 . What happened to the tags and what to do.
- Managing a branch protection rule: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule . Current setting labels.
- Available rules for rulesets: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets . Ruleset rule headings.
- Troubleshooting required status checks: https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks . Skipped jobs, pending checks.
- Workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax . `continue-on-error` semantics.

---

## How this connects to your lab

Lab `W2-L8` (2.5 h) asks you to add coverage, secret-scan and image-scan gates to your pipeline and to protect `main`. The pass criteria are that the build fails on a seeded secret and on a seeded critical CVE, that a coverage gate of at least 70 % is enforced, and that `main` is protected. Everything here is the vocabulary for that: prove each gate fails, remove the escape hatches, and make the checks required. The chapter does not tell you which seed to use, how to make your scanners recognise it, or the exact order of steps; reading the scanners' docs for that is part of the exercise. When you finish, you should be able to show a red run for each gate, a disabled merge button, and a short note explaining how to repeat the proof.
