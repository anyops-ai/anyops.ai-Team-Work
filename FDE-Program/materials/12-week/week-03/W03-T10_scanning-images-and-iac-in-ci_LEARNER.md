# Scanning Images and Infrastructure as Code in CI

> Week 3 · Topic W03-T10 · Read before Friday 09:00 if you have a slack moment earlier in the week, otherwise read after the lab (the lab hour has no separate lecture) · About 40 min to read

## What you will learn

- What image scanners and infrastructure-as-code (IaC) scanners actually look for, and what they cannot see.
- How to run Trivy against an image (`trivy image`) and against IaC files (`trivy config`), including severity filters and exit codes.
- How to read a report and triage it: severity versus exploitability versus reachability, "fix available" or not, and when a base-image upgrade fixes thirty findings at once.
- How to wire a scan into CI so the build fails on a threshold, and why a gate that is too strict gets switched off.
- How to suppress a finding responsibly: written rationale, an owner, an expiry date; and how to recognise a false positive.
- Why a clean scan is a floor and not a ceiling, and the supply-chain basics that scanning cannot give you (pinned versions, trusted base images, a scanner that is itself a dependency).

## Why this matters for a Forward Deployed Engineer

You are in the second week of a deployment for a customer. Their security reviewer opens your pipeline and asks two questions: "How do you know this image has no known critical vulnerabilities?" and "What happens when a new one is published next month?" An FDE who answers "we ran a scan once" loses the review. An FDE who shows a pipeline that fails on critical findings with a fix available, a short list of suppressions each with a reason and an expiry date, and a scheduled re-scan, wins it. This chapter is that second answer. The skill is not running a tool. The skill is deciding what to do with the output, and writing that decision down so someone else can audit it.

## Before you start

- You can build and run an image, and you know why base images and layers matter ([W01-T08](W01-T08_containers-and-docker-basics_LEARNER.md), [W02-T04](../week-02/W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md)). Image scanning was introduced there; this chapter goes deeper on triage and suppression.
- You have seen a GitHub Actions workflow and why it should avoid long-lived keys ([W02-T06](../week-02/W02-T06_github-actions-and-oidc-to-aws_LEARNER.md)), and the idea of CI gates ([W02-T07](../week-02/W02-T07_ci-quality-and-security-gates_LEARNER.md)).
- You have written or read some Terraform ([W03-T03](W03-T03_terraform-modules-state-and-the-whole-stack_LEARNER.md)) and Kubernetes YAML ([W03-T09](W03-T09_kubernetes-intro-on-kind_LEARNER.md)); those are the files `trivy config` reads.

Labels used below: snippets are `illustrative` (not run) unless marked `tested locally`. Trivy was not installed on the machine used to write this chapter, so every Trivy command and every report in it is `illustrative`; the commands and flags were checked against the official Trivy documentation (URLs at the end), and report layouts are simplified. All CVE identifiers in sample reports are fake (they use the year 2099) so that none can be mistaken for a real advisory. Trivy changes often; check `trivy --help` and the docs for your installed version.

## 1. What scanners find, and what they do not

There are four common kinds of automated scan. Trivy can do all of them, but each answers a different question.

| Scan | Question it answers | Input | Output |
|---|---|---|---|
| **Vulnerability** (SCA: software composition analysis) | Do the packages inside this artifact have publicly known vulnerabilities? | An image, a filesystem, a repo | List of CVEs per package, with installed and fixed versions |
| **Misconfiguration** (IaC scan) | Is this Terraform/Kubernetes/Dockerfile written in a risky way? | Config files | List of rule failures with file and line |
| **Secret** | Is there a credential in this file or layer? | Files, image layers | Matches for key patterns |
| **License** | Are there licences that conflict with our use? | Package metadata | List of licences (off by default in Trivy) |

### How a vulnerability scan works

A scanner does **inventory then lookup**. It lists what is installed (operating-system packages from `apk`, `dpkg` or `rpm`, and language packages from files such as `requirements.txt`, `package-lock.json` or `go.sum`), then looks each name and version up in a vulnerability database. Trivy's docs say it "finds software components in a scan target and checks them against vulnerability advisories", pulling advisories from operating-system vendors (Debian, Ubuntu, Red Hat, Alpine) and ecosystem databases (such as the GitHub Advisory Database).

So a vulnerability scan can only tell you about:

- software it can *inventory* (an unpackaged binary you copied in by hand is invisible), and
- flaws that someone has *published* (zero-days are by definition not in the database).

### How an IaC scan works

A misconfiguration scan reads files and applies **rules** ("checks"). It does not talk to your cloud. Trivy detects the file type itself, so one directory can mix Terraform, Kubernetes YAML and Dockerfiles. Per the Trivy docs it supports Dockerfile/Containerfile, Kubernetes manifests, Terraform (`*.tf`, plans), CloudFormation, Azure ARM templates and Helm charts. Typical findings: a storage bucket without encryption or with a public ACL, a security group open to `0.0.0.0/0`, a container running as root, an unpinned base image.

### What a scanner cannot tell you

- Whether your business logic is correct, or your authentication design is sound.
- Whether a vulnerable function is actually *called* by your code (reachability).
- Whether the running cloud account matches the code (drift).
- Anything about a dependency that is malicious but not yet reported.
- Whether the scanner itself, or the CI action that runs it, can be trusted (section 8).

A clean report means "no *known* issue in what the tool could *see*." It is the start of a security review, not the end.

## 2. Running Trivy locally

Trivy is an open-source scanner from Aqua Security. Install it from its official documentation; in March 2026 some Trivy releases and its GitHub Action were compromised, so use the project's current guidance on safe versions and verify what you download (section 8). Once installed:

### Scan an image (`illustrative`)

```bash
trivy image my-registry.example.com/ledgerlite:1.0
```

The docs describe `trivy image [YOUR_IMAGE_NAME]` as the basic form. For an image, the default scanners are vulnerabilities and secrets (the CLI reference lists `vuln` and `secret` as defaults); misconfiguration and licence scanning are opt-in with `--scanners`.

The flags you will use most:

| Flag | Meaning |
|---|---|
| `--severity HIGH,CRITICAL` (short `-s`) | Show only these severities. Allowed: `UNKNOWN`, `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`. Default: all five |
| `--ignore-unfixed` | Show only vulnerabilities for which a fix exists (hides unpatched ones) |
| `--exit-code N` | Exit with code N if any issue is found. The CLI reference describes this flag but lists no default; in practice the default is 0, meaning a scan that finds problems still "passes" unless you set this [Unverified: default not stated on the pages read] |
| `--format table\|json\|sarif\|...` (short `-f`) | Output format. Default `table`; others include `json`, `sarif`, `template`, `cyclonedx`, `spdx`, `github` |
| `--output FILE` (short `-o`) | Write the report to a file |
| `--scanners vuln,misconfig,secret,license` | Choose what to detect |
| `--ignorefile FILE` | Path to the ignore file; default `.trivyignore` |

**Important:** Trivy needs to download its vulnerability database (and the misconfiguration checks bundle) from the internet when it runs, unless you pre-fetch it. In an air-gapped environment that must be planned for; the Trivy docs have a separate section on advanced network scenarios.

### Scan IaC files (`illustrative`)

```bash
trivy config ./infrastructure
```

`trivy config [flags] DIR` scans config files for misconfigurations. The same engine is also available through `trivy fs --scanners misconfig <dir>` and as `--scanners misconfig` on `trivy image` and `trivy repo`, but the `config` command only does misconfiguration (no vulnerability or secret scanning).

### A worked example: a small image

Imagine a fictional service, `ledgerlite`, a small Python API for a bookkeeping app. Its Dockerfile:

```dockerfile
FROM python:3.9
COPY . /app
RUN pip install -r /app/requirements.txt
CMD ["python", "/app/main.py"]
```

A first scan (`illustrative`; layout simplified, IDs fake):

```text
ledgerlite:1.0 (debian 11.9)
============================
Total: 143 (UNKNOWN: 0, LOW: 88, MEDIUM: 38, HIGH: 14, CRITICAL: 3)

+-----------+---------------+----------+-------------------+---------------+--------------------------------+
|  LIBRARY  | VULNERABILITY | SEVERITY | INSTALLED VERSION | FIXED VERSION |             TITLE              |
+-----------+---------------+----------+-------------------+---------------+--------------------------------+
| libfoo1   | CVE-2099-0001 | CRITICAL | 1.2.3-1           | 1.2.3-1+deb1  | libfoo: heap overflow in ...   |
| libbar2   | CVE-2099-0002 | CRITICAL | 4.5-2             |               | libbar: auth bypass in ...     |
| ...                                                                                                         |

Python (python-pkg)
===================
Total: 4 (HIGH: 2, CRITICAL: 1, MEDIUM: 1)
| requests-ish | CVE-2099-0003 | CRITICAL | 2.19.0 | 2.31.0 | requests-ish: credential leak ... |
```

Things to notice:

- 143 findings look overwhelming, but the table is **grouped by target** (OS packages, then each language ecosystem). Read the summary line first.
- The `FIXED VERSION` column is the most actionable one. An empty cell means no fix has been published yet. That changes what you can do.
- Most findings come from the **base image** (`python:3.9` is a full Debian image with many packages the app never uses and a language version that is old). Fixing the base fixes many rows at once (section 4).

## 3. Reading a report: severity is not risk

The `SEVERITY` column is a label of how bad the flaw could be in the worst case. It is not how likely you are to be hurt. Trivy picks the severity from the data source it trusts most (usually the distribution vendor), falls back to CVSS (the Common Vulnerability Scoring System score), and uses `UNKNOWN` if nothing is available.

To decide what to do, ask four questions in order.

1. **Is a fix available?** The `FIXED VERSION` column answers this. If yes, the work is "upgrade". If no, the work is "mitigate, replace, or accept with an expiry."
2. **Is it exploitable in practice?** Two public signals help, and both are inputs, not verdicts:
   - **EPSS** (Exploit Prediction Scoring System) is a daily-updated model estimating the probability, 0 to 1, that a CVE will be exploited in the wild in the next 30 days. It measures likelihood of attack, not technical severity.
   - **KEV** (CISA's Known Exploited Vulnerabilities catalog) lists flaws with confirmed exploitation in the wild. CISA advises using it "as an input to their vulnerability management prioritization framework."
   A critical flaw that is in KEV jumps the queue. A "high" with a very low EPSS can wait for the normal upgrade cycle.
3. **Is it reachable in *our* deployment?** A flaw in a library function your code never calls, or in a command-line tool that exists in the image but is never run, is lower risk. A flaw in the HTTP parser of a service exposed to the internet is higher risk. Reachability is a human judgment today: write the reasoning down.
4. **What is the blast radius?** An internet-facing service holding customer data has a bigger blast radius than an internal batch job with no credentials.

### A triage table you can reuse

| Finding | Fix? | Exploited / likely? | Reachable? | Decision |
|---|---|---|---|---|
| `libfoo1` CRITICAL, in a package used by our TLS stack | yes (patched release) | in KEV | yes | **Fix now:** rebuild on the patched base |
| `libbar2` CRITICAL, no fix | no | not in KEV | library is installed but our process never loads it | **Accept with expiry**, or switch to a smaller base that does not contain it |
| `requests-ish` CRITICAL | yes (`2.31.0`) | credential leak when a redirect crosses hosts | we follow redirects to third parties | **Fix now:** bump the dependency |
| 60 LOW findings in OS tools | mixed | no | no | **Batch:** fixed by moving to a newer slim base |

### Beware two traps

- **Scoring theatre.** Chasing the count to zero by suppressing instead of fixing produces a green pipeline and no safety.
- **Alert fatigue.** If the first scan has 143 findings and the gate blocks all of them, the team switches the gate off. Start with a threshold you can actually meet, then tighten it.

## 4. The cheapest fix: the base image

Look at where the 143 findings came from. The `python:3.9` image is a full Debian image. Three moves usually cut the list drastically, and none requires touching the application:

1. **Update the base**: move to a currently supported version of the language and OS. Old language versions stop receiving fixes.
2. **Use a slimmer base** (a `-slim` variant, a distroless image, or Alpine). Fewer packages means fewer rows. Alpine uses musl instead of glibc, which can break some wheels and native extensions, so test the move rather than assuming it works.
3. **Use a multi-stage build** so compilers and build tools never reach the final image. Docker's best-practice guide says separating stages means "the resulting output only contains the files that are needed to run the application."

Then re-scan: the *same* tool, the *same* severity filter. The finding count is your evidence.

```dockerfile
# illustrative: same app, newer slim base, non-root user
FROM python:3.12-slim
RUN useradd --create-home appuser
WORKDIR /app
COPY --chown=appuser:appuser . /app
RUN pip install --no-cache-dir -r requirements.txt
USER appuser
CMD ["python", "main.py"]
```

A word on **version pinning in the Dockerfile**. A `FROM python:3.12-slim` tag moves over time (good: you pick up OS fixes when you rebuild; bad: builds are not reproducible). Pinning to a digest fixes the image forever. Docker's guide states the trade-off in one sentence: "you're opting out of automated security fixes, which is likely something you want to get". Its suggested mitigation is an automated update bot (such as Dependabot with the `docker` ecosystem) that opens pull requests to bump the pinned digest. Pinning without automation is how you end up with a two-year-old base image that nobody dares touch.

## 5. IaC scanning and reading its output

Consider a fictional Terraform snippet for a bucket and a security group.

`illustrative`:

```hcl
resource "aws_s3_bucket" "reports" {
  bucket = "ledgerlite-reports-example"
}

resource "aws_s3_bucket_acl" "reports" {
  bucket = aws_s3_bucket.reports.id
  acl    = "public-read"
}

resource "aws_security_group" "db" {
  name = "ledgerlite-db"
  ingress {
    from_port   = 5432
    to_port     = 5432
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

`trivy config .` reports each failing rule against a file and line (`illustrative`, simplified):

```text
main.tf (terraform)
===================
Tests: 14 (SUCCESSES: 11, FAILURES: 3)
Failures: 3 (LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 1)

CRITICAL: Security group rule allows ingress from public internet.
  Rule ID: AVD-AWS-xxxx   (see the linked AVD page for the rule)
  main.tf:17  cidr_blocks = ["0.0.0.0/0"]

HIGH: S3 bucket has a public ACL.
  main.tf:8   acl = "public-read"
...
```

How to read it:

- The header gives the file type in parentheses and a tests summary: how many rules ran, how many passed.
- Each finding has a severity, a plain-language title, a **rule ID** and a link to a documentation page for that rule. Real check IDs follow patterns like `AVD-DS-0002` (Dockerfile: the last `USER` is root) or older style `DS002`, `KSV012` (Kubernetes: `runAsNonRoot` not set). Copy IDs from *your* report rather than from memory, because IDs and names change between releases.
- Because the scan reads source files, the fix is in source: close the CIDR, remove the ACL, add encryption. Then re-run.

### What IaC scanners miss

- They check *rules*, not *intent*. A bucket that is public on purpose (a static website) will fail a "no public bucket" rule. Decide, then suppress with a reason (section 7).
- Values computed at apply time or in modules you did not pass may be unresolved. Scanning a Terraform *plan* file (supported by Trivy) catches more than scanning raw `.tf`, at the cost of needing a plan.
- The live cloud account may differ from the code. Detecting that is a different tool (drift detection, cloud posture tools, AWS Config).

## 6. Putting scans into CI and failing the build

The point of CI is that nobody has to remember. A good gate has three properties: it is **fast** (a few minutes at most), **deterministic enough to trust**, and **has a defined threshold** that the team agreed to.

### The threshold decision

| Policy | Effect | Typical use |
|---|---|---|
| Fail on any CRITICAL | Strict; may fail on things nobody can fix yet | Day-one baseline for new services |
| Fail on CRITICAL **with a fix available** (`--ignore-unfixed`) | Fails only on things you can act on today | A sensible default |
| Fail on HIGH and CRITICAL | Stricter; more noise | Mature services with clean baselines |
| Report only (exit code 0) | Visibility, no enforcement | The first week on a legacy service, to learn the baseline |

Whatever you choose, **write it down** in the repo (a short `SECURITY.md` or a comment above the step). A threshold nobody can explain is a threshold nobody defends.

### Workflow sketch

`illustrative`. The structure follows the `aquasecurity/trivy-action` README (inputs `image-ref`, `severity`, `exit-code`, `ignore-unfixed`, `scan-type: config`), but note the pinning rule in the comments, because pinning is the lesson of section 8.

```yaml
name: scan
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read            # least privilege for the job token

jobs:
  scan:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@<full-commit-SHA>      # pin every action to a full commit SHA

      - name: Build image
        run: docker build -t ledgerlite:${{ github.sha }} .

      - name: Scan image (fail on fixable CRITICAL)
        uses: aquasecurity/trivy-action@<full-commit-SHA>   # SHA of a version you have reviewed
        with:
          image-ref: ledgerlite:${{ github.sha }}
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: '1'

      - name: Scan IaC (fail on HIGH and CRITICAL)
        uses: aquasecurity/trivy-action@<full-commit-SHA>
        with:
          scan-type: config
          scan-ref: infrastructure/
          severity: HIGH,CRITICAL
          exit-code: '1'
```

Notes:

- A non-zero exit code is what makes the step (and the job) fail. A pull request check that fails blocks the merge if branch protection requires it ([W02-T07](../week-02/W02-T07_ci-quality-and-security-gates_LEARNER.md)).
- `<full-commit-SHA>` is a placeholder for the 40-character commit hash of an action version that you have reviewed. Fill it in yourself.
- Scan the image you just built (by its commit-SHA tag), not `latest` from a registry: you want to scan what you are about to ship.
- Split the **report** from the **gate** if you want visibility without noise: one step prints the full table with exit code 0 (everyone can read it), a second step enforces the narrow threshold.
- To get a machine-readable report for a security dashboard, use `--format sarif` or `json` and `--output`. The Trivy action's README shows uploading SARIF to GitHub's Security tab, which needs the `security-events: write` permission; grant that permission only to the job that uploads.
- **Scan on a schedule as well as on change.** Your image does not change on Tuesday, but a new CVE for its packages may be published on Tuesday. A weekly scheduled run that re-scans the deployed image is how you hear about it.

### How do you prove the gate works?

A gate you have never seen fail is a gate you do not know works. The standard method: introduce a known-bad input on a branch (an old dependency, a deliberately open security group), watch the pipeline fail with a readable message, then remove it. Keep the failing run's link as evidence. That is why the lab evidence includes a *failing* run.

## 7. Suppressions: how to say "not now" honestly

Sometimes you cannot fix a finding today. The options are: upgrade, replace the component, mitigate (for example network controls) or **suppress**. A suppression is a statement: "we have seen this, we decided not to block on it, here is why, and we will look again on this date." Without the reason and the date it is just hiding.

### The `.trivyignore` file

Per the Trivy docs, `.trivyignore` is a plain text file listing finding IDs one per line, with `#` for comments. It works for vulnerability IDs (CVEs), misconfiguration IDs (like `AVD-DS-0002`) and secret rule IDs, and an expiry can be added with `exp:yyyy-mm-dd` after the ID. Trivy loads `.trivyignore` from the working directory by default; `--ignorefile` points it elsewhere.

`illustrative` (IDs are fake; the syntax follows the docs):

```text
# CVE-2099-0002  libbar2: auth bypass, no upstream fix published
# Owner: platform team (alex)         Reviewed: 2026-12-07
# Reason: the service never loads libbar2 (confirmed with `ldd` on the entrypoint and
#         by removing the package in a test build); not reachable from any network input.
# Action: switch to a base image without libbar2 or upgrade when fixed.
CVE-2099-0002 exp:2027-01-31
```

The docs also describe an experimental YAML form, `.trivyignore.yaml`, loaded with `--ignorefile ./.trivyignore.yaml`, where each entry has an `id` and optional `paths`, `purls`, `expired_at` and a `statement` field for the reason. Because that format is marked experimental in the docs, check it again before relying on it. The comment-block style above works in the plain format and does not depend on it.

### A suppression record has five parts

1. **What**: the exact ID (and, if relevant, the package or file).
2. **Why**: the evidence that it is a false positive, not reachable, or not exploitable, in one or two sentences a reviewer can check.
3. **Who**: an owner who will revisit it.
4. **When**: an expiry date, on which the suppression stops working and the build fails again so a human must decide again. `exp:` does this automatically.
5. **Compensating control** (if any): what else reduces the risk meanwhile.

Reject (in review) any suppression that has no reason, no owner or no expiry. A reviewer who allows "ignore all" or a long unexplained list is signing the risk.

### False positives

A false positive is a finding that does not apply. Causes you will see:

- **Backported fixes.** Operating-system vendors often patch an old version without changing its version number to match upstream's. A scanner that compares only upstream version numbers can report a flaw that the vendor has already fixed. Trivy's docs describe this and say its default `precise` detection mode (vendor advisories first) reduces such false positives, while a `comprehensive` mode considers upstream advisories too and adds noise.
- **Wrong package identification.** A vendored copy of a library inside another package may not be recognised.
- **Not reachable.** The flaw is real, but the vulnerable code path is not used. That is a *risk* decision, not strictly a false positive; label it honestly as "accepted: not reachable".
- **Test fixtures.** A secret scan flags a fake key in a test file. Prefer fixing the fixture (clearly fake placeholder) or scoping the suppression to that path, not disabling the rule.

Prove a false positive: show the vendor's advisory or changelog, or demonstrate that the code path is absent. If you cannot prove it, treat it as real.

## 8. Scanning is a floor, not a ceiling; supply-chain basics

### Why a clean scan is not enough

Imagine a pipeline that goes green. It still could not detect: an undisclosed vulnerability, a logic flaw that lets one customer read another's data, an over-permissive IAM role (see [W03-T05](W03-T05_iam-least-privilege-in-practice_LEARNER.md)), a prompt-injection path in an AI feature, or a leaked secret in a system the scanner never saw. Scanning removes the cheap, known risks so humans can spend their attention on the others. Say that to customers.

### Supply-chain basics (concept level)

Your software is mostly other people's software. Four habits apply directly to this chapter:

1. **Use trusted base images.** Docker's guide says to choose images "built from a trusted source" and to keep them small; Docker Official Images and Verified Publisher images are two curated categories. An anonymous image from a personal account is code you are running as root-equivalent inside your cluster.
2. **Pin versions, and automate updates.** Pin dependency versions (lock files) and base images (tags or digests) so builds are reproducible; use an update bot so pinning does not freeze you in time.
3. **Pin CI actions by full commit SHA.** GitHub's own hardening guidance says a tag "can be moved or deleted if a bad actor gains access to the repository storing the action", and recommends pinning to a commit SHA, noting lockfile-based approaches where available.
4. **Treat the scanner as part of the supply chain.** This is not hypothetical. According to the Trivy project's security advisory (CVE-2026-33634), in March 2026 attackers using stolen credentials published a malicious Trivy binary release (v0.69.4) and force-pushed existing version tags of the `trivy-action` GitHub Action to malicious commits, which stole secrets from CI runners. The advisory's guidance included: treat secrets reachable by affected pipelines as exposed and rotate them, and pin actions to full immutable commit SHAs rather than mutable tags. The lesson is not "do not use Trivy". It is that **any tool you run in CI with access to secrets is a dependency you must pin and review**, and that a CI job should have the minimum secrets and permissions it needs (no cloud keys in a scan job; OIDC with narrow roles where cloud access is needed). Consult the advisory for the current list of safe versions rather than relying on this summary.

Relevant habit for the scan job above: it needs **read access to the repo and nothing else**. No AWS credentials, no deployment secrets. If a scan job is compromised, there is then nothing valuable for it to steal.

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Better habit |
|---|---|---|
| Running a scan once and calling it done | New CVEs appear after your build | Scheduled re-scan of what is deployed |
| `exit-code` left at the default | The step "passes" with critical findings | Set the exit code and prove the gate fails |
| Gate on everything from day one | Team disables the gate | Start at a threshold you can meet; tighten over time |
| Suppression with no reason or no expiry | Hidden risk accumulates | `.trivyignore` entries with owner, reason, `exp:` |
| Fixing 30 findings one by one | Wasted time | Upgrade or slim the base image first, then re-scan |
| Treating severity as risk | Wrong priorities | Add fix status, exploitation signals, reachability |
| Pinning a CI action by a version tag | Tags can move | Pin by full commit SHA; update deliberately |
| Giving the scan job cloud credentials | A compromised tool steals them | Least privilege: scan jobs need none |
| Scanning `latest` from a registry | You scan something other than what you ship | Scan the exact build you will push |
| Believing a clean scan means secure | False confidence | Say what it does not cover |

## Try it yourself

These use the fictional `ledgerlite` example, not your lab artifacts.

1. **Triage on paper.** Given the table in section 3 plus a new row, "`libbaz` HIGH, fix available, not in KEV, only used by a build tool that is present in the image but never run at runtime", write the decision and one sentence of reasoning. *A good answer:* a decision (fix with the next base-image update, or remove the build tool via a multi-stage build) and a reason that mentions reachability and that the multi-stage build removes the package altogether.
2. **Write a suppression.** Write a `.trivyignore` entry for a made-up finding `CVE-2099-0100` that is not reachable because the vulnerable feature is disabled by configuration. *A good answer:* has an owner, a one-or-two-sentence reason that someone can check, the compensating control (the config setting, with where it is enforced), and an `exp:` date a few months away.
3. **Design the gate.** A customer's legacy service has 20 critical findings, 14 of them with no fix available. Write the threshold you would set today, the one you would set in 90 days, and how you would explain both to the security reviewer. *A good answer:* fail on fixable critical now with a plan to review the unfixable ones weekly, tighten to HIGH later; says the reason in plain language.
4. **Spot the false positive.** An OS package shows a CVE, but the distribution's changelog says it was fixed in the packaged version (the version number did not change upstream). What do you do, and what evidence do you attach? *A good answer:* attach the vendor advisory or changelog entry, suppress with that as the reason, and set an expiry.
5. **Audit a workflow.** Read the section 6 workflow and list three things you would change if the scan job had access to cloud credentials. *A good answer:* remove them (scan jobs need none), or scope to a short-lived OIDC role with read-only permissions; pin all actions by SHA; give the job the minimum `permissions`.

## Self-check

1. What does a vulnerability scanner do in two steps, and what are two things it cannot find?
2. What is the difference between `trivy image` and `trivy config` in what they read?
3. Name the flags that (a) show only some severities, (b) hide unfixed vulnerabilities, (c) make the step fail.
4. A CRITICAL finding has no fixed version. Give two legitimate responses.
5. What do EPSS and KEV each tell you, and why neither alone is a verdict?
6. What five parts should a suppression record contain?
7. Why does pinning a base image to a digest need an automated update process?
8. Why should a CI scan job have no cloud credentials, and how does the March 2026 Trivy incident illustrate it?

<details>
<summary>Answers</summary>

1. It inventories the installed packages, then looks each up in a vulnerability database. It cannot find unpublished (zero-day) flaws or software it cannot inventory (and it says nothing about logic flaws, reachability or drift).
2. `trivy image` reads the packages in a container image (vulnerabilities and secrets by default). `trivy config` reads IaC and config files (Terraform, Kubernetes, Dockerfile and others) for misconfigurations.
3. (a) `--severity`; (b) `--ignore-unfixed`; (c) `--exit-code 1`.
4. Replace or remove the package (slimmer base, multi-stage build), or mitigate and suppress with a written reason, owner and expiry; or switch to a different component.
5. EPSS estimates the probability of exploitation in the next 30 days; KEV lists vulnerabilities confirmed exploited in the wild. Both are inputs to prioritisation; you also need fix availability, reachability and blast radius.
6. What (ID), why (evidence), who (owner), when (expiry), and any compensating control.
7. A pinned digest never changes, so you stop receiving base-image security fixes unless something updates the pin; a bot that opens pull requests keeps it current.
8. If the scan job is compromised, it should have nothing valuable to steal. In the incident, malicious tool versions harvested secrets from CI runners, so any secret reachable by that job was treated as exposed.

</details>

## Glossary

- **CVE**: Common Vulnerabilities and Exposures; an identifier like `CVE-YYYY-NNNN` for a publicly known flaw.
- **CVSS**: Common Vulnerability Scoring System; a 0 to 10 severity score.
- **EPSS**: Exploit Prediction Scoring System; probability of exploitation in the next 30 days.
- **KEV**: CISA's Known Exploited Vulnerabilities catalog.
- **SCA**: software composition analysis; finding known flaws in third-party packages.
- **IaC**: infrastructure as code; Terraform, CloudFormation, Kubernetes YAML and similar.
- **Misconfiguration**: a risky setting in a config file, found by rule.
- **False positive**: a reported finding that does not actually apply.
- **Suppression / ignore**: a recorded decision not to block on a finding.
- **Backport**: a vendor fix applied to an older version without changing its upstream version number.
- **Reachability**: whether vulnerable code can actually be executed in your deployment.
- **SBOM**: software bill of materials; the inventory list of components in an artifact.
- **Digest**: a content hash that identifies an exact image; unlike a tag, it does not move.
- **Gate**: a pipeline step that fails the build on a condition.
- **SARIF**: a standard JSON format for static-analysis results.

## Further reading

All URLs below were opened while writing this chapter.

- https://trivy.dev/latest/docs/target/container_image/ — `trivy image` usage and what it detects.
- https://trivy.dev/latest/docs/configuration/filtering/ — `--severity`, `--ignore-unfixed`, `.trivyignore`, `exp:` expiry, the experimental YAML ignore file.
- https://trivy.dev/latest/docs/scanner/vulnerability/ — how Trivy matches packages to advisories, how severity is chosen, backport false positives.
- https://trivy.dev/latest/docs/scanner/misconfiguration/ — `trivy config`, supported IaC types, how to read a misconfiguration report.
- https://trivy.dev/latest/docs/references/configuration/cli/trivy_image/ and https://trivy.dev/latest/docs/references/configuration/cli/trivy_config/ — flag reference, default scanners.
- https://github.com/aquasecurity/trivy-action — CI usage, inputs, SARIF upload.
- https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23 — the March 2026 supply-chain advisory; read it for current safe versions and the pinning guidance.
- https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions — why to pin actions to a commit SHA.
- https://docs.docker.com/build/building/best-practices/ — pinning, trusted base images, multi-stage builds, non-root.
- https://www.first.org/epss/ — what EPSS is.
- https://www.cisa.gov/known-exploited-vulnerabilities-catalog — the KEV catalog.

## How this connects to your lab

In `W3-L10` (1 hour, Friday morning) you add a Trivy image scan and a Trivy config scan to the pipeline you have been building, and the plan's pass criteria are: **the pipeline fails on a seeded critical**, and **findings are triaged with written rationale for every suppression**. You will not find a recipe here for that pipeline. What this chapter gives you is the vocabulary and the decision method: what threshold to defend, how to tell a fixable finding from an unfixable one, and what a defensible suppression looks like. Bring the habit of proving your gate fails, and write each rationale as if the customer's reviewer will read it. There is no cloud resource to tear down in this lab; the scan job itself needs no cloud credentials.
