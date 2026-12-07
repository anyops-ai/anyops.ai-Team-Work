# W03-T10 · Scanning Images and IaC in CI — TUTOR GUIDE

> Week 3 · Friday 09:00–10:00 · Duration: 1 h in total (the plan schedules this hour as a lab block, so any teaching is a 10-minute opener inside it) · Domain D3 (security) · Block code SEC
> Learner companion: W03-T10_scanning-images-and-iac-in-ci_LEARNER.md

## 1. Outcomes

By the end a learner can:

- Say what image, IaC and secret scanners find and what they cannot see.
- Run `trivy image` and `trivy config` with a severity filter and an exit code, and make a CI step fail on a threshold.
- Triage a report using fix availability, exploitation signals, reachability and blast radius, not severity alone.
- Write a suppression with a reason, an owner and an expiry, and distinguish a false positive from an accepted risk.
- Explain why a clean scan is a floor, and give three supply-chain habits (pin, trusted base, pin CI actions by SHA).

## 2. Place in the program

- **Prerequisites:** image scanning first appears in W01-T08 and W02-T04; CI gates and branch protection in W02-T07; the pipeline from W02-T06 and the Terraform from W03-T03/T06. Learners meet the Kubernetes manifests the previous afternoon (W03-T09), which `trivy config` can also read.
- **Later dependence:** security gates recur in every project (P1 onward) and in the Week 4 handover pack; the reflex "prove the gate fails" is reused in the later CI/CD and security weeks.
- **Time reality:** the plan gives `W3-L10` one hour in total (Fri 09:00–10:00), with the preceding day packed. The learner file is therefore pre-reading: point learners to it as reading in a slack block earlier in the week (never as evening homework: the 40-hour rule holds) or open with ten minutes and let the lab do the rest. Do not extend into the P1-M2 block at 10:00.
- **Customer link:** the carried Kestrel pipeline is what the lab scans. In customer conversations the scan report plus a short suppression list is the evidence a security reviewer asks for.

## 3. Teaching outline

### 3.1 What scanners can and cannot see (about 8 min if given as an opener)
- Overview: inventory-then-lookup for vulnerabilities; rules over files for IaC; patterns for secrets.
- Key points:
  - Only known (published) flaws in inventory-able software.
  - IaC scan reads source, not the cloud account: drift is out of scope.
  - Trivy needs to download its database and checks bundle at run time.
- Teaching cue: put one finding from each scanner type on the board and ask "what would this scanner miss in the same project?"
- Check: "Name two risks a green scan can coexist with."

### 3.2 Running Trivy: image and config (about 7 min, live)
- Overview: `trivy image <ref>`, `trivy config <dir>`, flags `--severity`, `--ignore-unfixed`, `--exit-code`, `--format`, `--output`, `--ignorefile`.
- Key points:
  - Image scan defaults to vulnerability and secret scanners; `config` does misconfigurations only.
  - The exit code is what makes CI fail; the CLI reference lists no default [Unverified]; show that a scan with findings can exit 0.
  - Use `trivy --help` for the version installed; flags move.
- Teaching cue: run both on the instructor's example repo; run again with `--exit-code 1` and show `echo $?`.
- Check: "Which flag turns a finding into a failed build?"

### 3.3 Reading and triaging a report (about 10 min)
- Overview: severity is a label, not risk. Ask in order: fix available? exploited or likely? reachable? blast radius?
- Key points:
  - `FIXED VERSION` blank means no fix yet; the response differs.
  - EPSS (probability of exploitation in 30 days) and CISA KEV (confirmed exploited) are inputs, not verdicts.
  - A base-image upgrade or slimmer image often removes dozens of findings at once.
- Teaching cue: give a 5-row fake report on a slide; learners triage in pairs in 3 minutes and compare. Include a "no fix, not reachable" row.
- Check: "A CRITICAL with no fix and not reachable: what are two legitimate responses?"

### 3.4 CI integration and thresholds (about 8 min)
- Overview: gate placement, threshold policy, scan the exact build, scheduled re-scan, least-privilege job.
- Key points:
  - Start with a threshold the team can meet (fixable CRITICAL), tighten later; a gate that blocks everything gets turned off.
  - Prove the gate fails with a seeded bad input and keep the failing run as evidence.
  - Scan jobs need read-only repo access and no cloud keys.
- Teaching cue: show the workflow skeleton from the learner file; point at where exit code and severity sit.
- Check: "Why re-scan an image that has not changed?"

### 3.5 Suppressions and false positives (about 8 min)
- Overview: a suppression is a recorded decision: what, why, who, when (expiry), compensating control.
- Key points:
  - `.trivyignore` supports comments and `exp:yyyy-mm-dd`; experimental YAML ignore file exists (`expired_at`, `statement`): mention, do not require.
  - False positives: backported vendor fixes, misidentified packages, test fixtures. "Not reachable" is accepted risk, not false positive.
  - Reviewers should reject reason-less or expiry-less suppressions.
- Teaching cue: show a good and a bad suppression side by side; ask learners to mark the missing parts of the bad one.
- Check: "Which part of a suppression makes the build fail again later?"

### 3.6 Floor, not ceiling; supply chain (about 7 min)
- Overview: what scanning leaves open; trusted bases, version pinning with automated updates, pin CI actions by commit SHA, the scanner as a dependency.
- Key points:
  - The Trivy project's March 2026 supply-chain advisory (CVE-2026-33634): malicious Trivy v0.69.4 binary and force-pushed `trivy-action` tags; guidance to rotate exposed secrets and pin by full SHA. Present it as a case study, calmly, without alarm, and point learners to the advisory for current safe versions.
  - Pinning without automation freezes you; pinning nothing exposes you.
- Teaching cue: ask "which secrets could a compromised scan job reach in our pipeline?" and let the cohort inspect their own workflow.
- Check: "Why does pinning an action by tag not protect against this attack?"

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W3-L10` Image and IaC scanning in CI | 1 | Trivy image + config scan wired into the pipeline | Pipeline fails on a seeded critical; findings triaged with written rationale for every suppression |

Evidence to ask for: a failing run link, the threshold and the reason for it written in the repo, and each suppression with reason, owner, expiry. It also supports the Week 2 exit item (seeded critical CVE fails the build) and the P1-M2 design (security notes). Instructor only: the seeded critical is placed by staff in the lab repo; do not reveal where.

## 5. Common misconceptions and stall points

- "Severity equals risk." Use the four questions.
- "Zero findings means secure." Walk the section 6 list in the learner file.
- "Exit code is automatic." It is not; learners see green builds with critical findings.
- "Suppress to get green." Insist on the five parts.
- "Pin by tag is pinning." Tags move.
- Likely stalls at this point in the week: Trivy download of its database is slow or blocked on shared networks (pre-stage the database or confirm network access); learners are tired after four days; scan time in the pipeline. These are outside the plan's Week 3 stall list, which does not cover scanning; log any cohort-wide stall per the plan's >40% rule.
- Report layouts and check IDs vary between Trivy releases (for example `DS002` versus `AVD-DS-0002`); tell learners to copy IDs from their own output.

## 6. Checks for understanding

1. *Why can a scanner miss a vulnerability that is in your image?* The flaw may be unpublished, or the software was not inventoried (for example a hand-copied binary).
2. *What does `--ignore-unfixed` change?* It hides findings that have no published fix, so the gate fails only on things you can act on.
3. *Name the four triage questions.* Fix available; exploited or likely (EPSS, KEV); reachable here; blast radius.
4. *A suppression has a reason and an owner but no expiry. What is wrong?* Nothing forces review; add `exp:` so the build fails again and a human decides.
5. *Why give the scan job no cloud credentials?* A compromised scanning tool then has nothing valuable to steal.
6. *Why is a pinned base-image digest not enough by itself?* It also stops security updates unless a bot or process bumps it.

## 7. Facilitation notes

- **Pairing:** learners work solo on their own pipeline but sit in pairs to review each other's suppressions (a five-minute swap at 09:45 works well and practises code review).
- **Ladder (0/10/25/40):** at 0 minutes read the failing step's log; at 10 ask your pair and post the question; at 25 ask the floating instructor with the log; at 40 instructor pairs and logs the stall. Because the block is one hour, tell learners that unfinished triage carries into Friday consolidation (15:45–16:45).
- **Pre-stage:** a lab repo with a seeded critical; Trivy installed from a version you have verified against the project's advisory (avoid v0.69.4 to v0.69.6 and check the advisory for the current safe list); a pinned-by-SHA action reference for learners to copy; network access to Trivy's database download; the Week 2 pipeline merged.
- **Hazards:** copying an action reference from a tutorial by tag; pasting a real token into a test fixture; suppressing the seeded critical instead of fixing it (the pass criterion is that the pipeline fails on it, so a suppression there is a fail unless the rationale is genuinely defensible).
- **Cost/safety:** no AWS resources are needed. The scan job should not receive cloud credentials.
- **Tone:** blameless language when a learner's image has dozens of findings; the report is the teacher.

## 8. Sources

URLs opened while preparing this material:

- https://trivy.dev/latest/docs/target/container_image/
- https://trivy.dev/latest/docs/configuration/filtering/
- https://trivy.dev/latest/docs/configuration/reporting/
- https://trivy.dev/latest/docs/scanner/vulnerability/
- https://trivy.dev/latest/docs/scanner/misconfiguration/
- https://trivy.dev/latest/docs/coverage/iac/
- https://trivy.dev/latest/docs/target/filesystem/
- https://trivy.dev/latest/docs/references/configuration/cli/trivy_config/
- https://trivy.dev/latest/docs/references/configuration/cli/trivy_image/
- https://github.com/aquasecurity/trivy-action and its README (raw)
- https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23
- https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know/
- https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
- https://docs.docker.com/build/building/best-practices/
- https://www.first.org/epss/
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog

[Unverified] items: the default value of `--exit-code` in the CLI (not stated on the pages read); exact check IDs in current Trivy releases (varied between pages); a Trivy install page (the URL tried returned 404, so install steps are deliberately not given). Trivy was not installed locally, so all commands and reports are `illustrative`.
