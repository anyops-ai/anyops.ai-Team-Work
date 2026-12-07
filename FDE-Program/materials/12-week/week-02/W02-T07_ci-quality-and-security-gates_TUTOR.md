# W02-T07 · CI quality and security gates — TUTOR GUIDE
> Week 2 · Thu 09:00–10:00 (instruction 1 h) then 10:00–12:30 (lab 2.5 h `W2-L8`) · DEV block · Domains D2, D3
> Learner companion: W02-T07_ci-quality-and-security-gates_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Describe the four links that make a gate effective (check runs, non-zero exit, red job, required check).
- Enforce a coverage floor and linting in CI and read the failure output.
- Run gitleaks and Trivy in a pipeline, triage a finding, and write a suppression with rationale, owner and expiry.
- Configure branch protection or a ruleset so checks are required, and name the traps that silently disable a gate.
- Prove a gate can fail, and spot `continue-on-error`, `|| true` and similar escape hatches in review.

## 2. Place in the program
- Builds on W02-T06 (the pipeline and its jobs), W02-T04 (image build and scanning basics), W01-T09 (secrets hygiene) and W01-T05 (lint and quality).
- Feeds W03-T10 (Trivy image and config scan in CI, triage, suppression with rationale), W03-T03 (plan in CI) and W03-T07 (deploy gates).
- Kestrel Freight: the late-penalty numbers drive real money; a decorative gate that "always passes" is the story to open with (a test job that has never failed because of `|| true`).

## 3. Teaching outline (about 60 min instruction)

### 3.1 What a gate is and "red first" (8 min)
Overview: a gate is a chain: runs, exits non-zero, job red, branch rule requires it. Break one link and it is advice. A gate never seen failing is unproven.
- Exit code 0 is the only success language CI understands.
- The red-first habit: introduce the problem on a throwaway branch, watch it fail, remove it.
Teaching cue: show a green pipeline with a hidden `|| true`; ask the room "is this safe?" before revealing it.
Check: Name the four links in order.

### 3.2 Tests, coverage floor, lint (12 min)
Overview: `pytest --cov=<pkg> --cov-fail-under=70` fails the run below the floor even when all tests pass. Coverage shows lines that ran, not whether assertions matter. Lint is a fast, separate job.
- Use the `Missing` column as a to-do list; do not game the number with empty tests; do not lower the threshold silently.
- Exclusions (`omit`) are suppressions.
Teaching cue: live demo on a 10-line module (see the tested example in the learner file: 38 % then 100 %, exit code 1); show `echo $?`.
Check: All tests passed and the run failed. How?

### 3.3 Secret scanning with gitleaks (12 min)
Overview: scan history, not just files; `gitleaks git` and `gitleaks dir` (the old `detect` is deprecated); redact output in CI; local pre-commit hook is convenience, CI check is the control.
- Response order: rotate first, find exposure window, remove from code, then consider history rewrite, allowlist only real false positives.
- `.gitleaksignore` fingerprints (experimental per README) and `.gitleaks.toml` allowlists; baselines are bulk suppressions.
- gitleaks-action needs a licence key for organization-owned repos.
Teaching cue: show a scan with `--redact` on a toy repo you control; point at where the report says the commit and file.
Check: Why is deleting the secret line in the next commit not a fix?

### 3.4 Image scanning with Trivy and triage (12 min)
Overview: scan the image you ship; `--severity`, `--ignore-unfixed`, exit code; triage by fixed version, usage, reachability, decision. Smaller images (multi-stage) shrink findings.
- `.trivyignore` with comments and `exp:` expiry; YAML form is experimental; VEX exists.
- The scanner is a dependency: March 2026 trivy-action tag hijack (GHSA-69fq-xp46-6x23); pin by SHA.
Teaching cue: scan a deliberately old base image in class; sort three findings into fix / accept-with-expiry / escalate.
Check: What three things must accompany every suppression?

### 3.5 Branch protection, required checks and the traps (10 min)
Overview: a red check that is not required is advice. Current labels: Require a pull request before merging; Require status checks to pass before merging; Require branches to be up to date before merging; Do not allow bypassing the above settings. Rulesets are the newer mechanism.
- Traps: a conditionally skipped job reports Success; a workflow skipped by path filter leaves checks Pending and blocks merge; skipped dependents of a failed job; admin bypass; direct pushes; a PR that edits the workflow defining the gate.
- Escape hatches: step and job `continue-on-error`, `|| true`, tool flags that set exit 0.
Teaching cue: open a protected repo's settings on screen; walk the required-check search; show a blocked merge button.
Check: A required workflow is path-filtered and a docs-only PR arrives. What does GitHub show?

### 3.6 Suppressions and the review habit (6 min)
Overview: every tool has an off-switch; reviewed, expiring, owner-named suppressions are legitimate, anything else is the gate dying slowly.
Teaching cue: show the suppression template (what, why, risk, owner, expiry, link) and ask learners to critique a bad one.
Check: Why is an expiry better than "revisit later"?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L8` CI quality and security gates | 2.5 | Coverage, secret-scan and image-scan gates in the pipeline; branch protection | Build fails on a seeded secret and on a seeded critical CVE; coverage gate >=70% enforced; main protected |

Instructor only: keep a pre-built seeded branch (one secret-like value, one image with a known critical CVE) so you can re-demonstrate failure when learners' own seeds do not trigger; but let learners work out for themselves what the scanners recognise (reading the scanner's rules is part of the lab). Verify before class that the Trivy database downloads from the lab network and that your chosen base image still has a critical finding on the day (findings change as databases update).

## 5. Common misconceptions and stall points
- "Coverage 70 % means 70 % correct." It means 70 % of lines ran.
- "We'll make it non-blocking for now" (`continue-on-error`): it never becomes blocking.
- "Our gitleaks run is green so there are no secrets." Was history scanned (fetch depth)? Was the seed recognised by a rule?
- "Allowlist the folder." Narrowest possible; written reason.
- Learners seed a secret that no rule matches, then declare the scanner broken: send them to the scanner's rule list and docs.
- Required check never appears in the picker: the workflow must have reported once; push a PR first.
- Branch protection options not available on a private repo under a Free plan: check the plan before class [Unverified for current plan limits].
- Relates to plan stall point 3 (image bloat and root users: "the scan report is the teacher").

## 6. Checks for understanding
1. Why can a run fail when all tests pass? *Coverage threshold.*
2. What is the first step on finding a leaked cloud key? *Rotate or revoke it.*
3. What does `exp:` do in `.trivyignore`? *Auto-expires a suppression so the finding fails again.*
4. A job skipped by `if:` shows what status? *Success.*
5. Name three escape hatches. *`continue-on-error`, `|| true`, exit-code 0 flags.*
6. Why pin actions by SHA? *Tags can be moved; trivy-action tags were hijacked in March 2026.*

## 7. Facilitation notes
- Pairing: pairs; the driver adds a gate, the navigator tries to defeat it (writes the violation); swap per gate.
- Escalation ladder: 0 min read the failing log line and the tool docs; 10 min ask your pair; 25 min post a good-issue message; 40 min instructor. Normalise "my gate is green and I do not trust it".
- Hazards: shallow checkout hides history; Trivy database download rate limits or network blocks; gitleaks-action licence for org repos; scanning the wrong image; admin bypass left on; pushing a real secret by accident (use clearly fake values and delete the branch).
- Cost and safety: scanners are free to run but use Actions minutes; use throwaway seeded branches and delete them; never seed a real credential. Reinforce "no long-lived keys" and least privilege.
- Pre-stage: seeded branch, a vulnerable base image reference, a short `.trivyignore` example, the branch-protection settings screenshots, and a repository where learners have admin rights.
- Tone: blameless; a failing gate is the system working.

## 8. Sources
Opened and read during preparation (December 2026):
- https://github.com/gitleaks/gitleaks
- https://github.com/gitleaks/gitleaks-action
- https://trivy.dev/latest/docs/configuration/filtering/
- https://github.com/aquasecurity/trivy-action
- https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule
- https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets
- https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
Tested locally: pytest 8.4 with pytest-cov and ruff in a Python 3.10 virtual environment (coverage fail-under exit code, `|| true` masking, ruff exit code).

[Unverified]: the CLI `--exit-code` flag for Trivy (confirmed only as the Action's `exit-code` input); that a required check's name equals the job name; current plan limits for branch protection on private repositories; the "aggregate job with `if: always()`" recommendation, taken from a search summary of the GitHub troubleshooting page.
