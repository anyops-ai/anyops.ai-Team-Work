# GitHub Actions and OIDC to AWS: a pipeline with no long-lived keys

> Week 2 · Topic W02-T06 · Read before/after: skim sections 1 and 2 before Wednesday 13:15, read the OIDC sections (4 to 6) before the lab · About 55 min to read

## What you will learn

- The parts of a GitHub Actions workflow (event, job, step, action, runner) and how they fit together.
- The difference between secrets, variables and environments, and what each is safe for.
- Why a long-lived cloud key stored in CI is a liability, and what replaces it.
- How OpenID Connect (OIDC) federation lets a workflow get short-lived AWS credentials, step by step.
- How to read and write a role trust policy for GitHub: the `aud` and `sub` conditions, and the risk of a `sub` that is too broad.
- How to give a pipeline a least-privilege role, and how to keep the pipeline fast.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's finance analyst wants the nightly late-penalty report to be correct every Monday, which means your code must be tested and shipped the same way every time. A pipeline gives the customer that guarantee. It also becomes one of the most powerful identities in their cloud: a workflow that can push images or change infrastructure. Customers' security teams ask the same first question about every pipeline: "Where are the AWS keys stored?" The right answer is "nowhere. The workflow proves who it is to AWS for a few minutes at a time." Being able to explain that, and show the trust policy that enforces it, is a trust-building moment in week one of an engagement.

## Before you start

- Git and pull requests (W01-T02). See `../week-01/W01-T02_shell-git-and-the-pr-loop_LEARNER.md`.
- Roles, trust policy and permission policy (W02-T05, section 5). Read it first; this chapter reuses the idea. See `W02-T05_ec2-s3-and-iam-roles-sts_LEARNER.md`.
- Containers and ECR basics (W02-T04). See `W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md`.
- Gates (coverage, secret and image scans, branch protection) come in the next chapter: `W02-T07_ci-quality-and-security-gates_LEARNER.md`.

You need a GitHub repository and, for the AWS parts, a real AWS account. Snippets are `illustrative` (not run) unless marked otherwise. YAML and JSON in this chapter were syntax-checked locally but never executed against GitHub or AWS.

---

## 1. Anatomy of a workflow

GitHub Actions is GitHub's built-in automation. The official overview defines the terms; learn them exactly, because every error message uses them.

| Term | Meaning (from the GitHub docs) |
|---|---|
| **Workflow** | A configurable automated process that runs one or more jobs, defined in a YAML file. |
| **Event** | A specific activity in a repository, such as opening a pull request, that triggers a workflow run. |
| **Job** | A set of steps that executes on the same runner. Because steps share the runner, they can pass data to each other. |
| **Step** | A single task inside a job: either a shell script you write or an action. |
| **Action** | A reusable packaged step, so you do not repeat yourself. |
| **Runner** | A server that runs a job. Each runner handles one job at a time. |

Workflow files live in `.github/workflows/` in the repository. **GitHub-hosted runners** are fresh virtual machines (Ubuntu, Windows, macOS) provisioned for each job; **self-hosted runners** are machines you operate. Fresh means nothing carries over between jobs unless you save it as an artifact or cache.

By default jobs run **in parallel**. To run one after another you add `needs:`.

### 1.1 A first workflow (illustrative)

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read            # least privilege for GITHUB_TOKEN

jobs:
  lint:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements-dev.txt
      - run: ruff check .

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
      - run: python -m pytest -q

  build:
    needs: [lint, test]       # runs only when both succeed
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: echo "build the thing here"
```

What to notice:

- `on:` lists events. Here, any pull request, and pushes to `main`.
- `lint` and `test` run **at the same time** on separate machines. `build` waits for both because of `needs`.
- A step fails when its command exits non-zero. A failed step fails its job; a failed job fails the workflow run. This exit-code chain is what makes CI a gate (next chapter).
- `timeout-minutes` stops a hung job. The GitHub docs say the default is 360 minutes, so without it a stuck job can burn six hours.
- Action version tags (`@v6`) are illustrative; section 9 explains why real pipelines pin a full commit SHA.

### 1.2 The built-in token and `permissions`

Every run gets a `GITHUB_TOKEN`, an automatic credential for the GitHub API. Its permissions are controlled by the `permissions:` key at workflow or job level. Two rules from the GitHub docs:

- "If you specify the access for any of these permissions, all of those that are not specified are set to `none`."
- `permissions: {}` disables them all; `read-all` and `write-all` are shorthands.

Set the default to the minimum and raise it per job. The same key controls the OIDC permission you will meet in section 6.

---

## 2. Secrets, variables and environments

**Secrets** hold sensitive values. They can be defined at repository, environment and organization levels. A workflow reads them with `${{ secrets.NAME }}`. GitHub redacts secret values from logs, but the docs are blunt: "this isn't foolproof". If your code prints a secret in a transformed form (for example base64), redaction can miss it. Also: secrets "aren't passed to workflows triggered from forked repositories, except `GITHUB_TOKEN`", and they are not passed automatically to reusable workflows.

**Variables** (configuration variables) hold non-sensitive configuration: a region name, an image repository name. They are read with `${{ vars.NAME }}` and exist at organization, repository and environment levels. Treat them as plain text. [Unverified: the pages I opened did not state whether variables are masked in logs; assume they are not.]

| Put it in... | When |
|---|---|
| `vars` | Region, repo name, account ID, role ARN. Not secret, but you want one place to change it |
| `secrets` | API tokens, passwords, anything harmful if read |
| Neither: do not store at all | Cloud access keys. Use OIDC (below) |

**Environments** are named deployment targets, such as `staging` and `production`. A job that references one (`environment: production`) must pass the environment's **protection rules** before it runs or can read that environment's secrets. Rules documented by GitHub: required reviewers (up to six people or teams, only one needs to approve), a wait timer, and restricting which branches or tags can deploy. Environment secrets and variables are visible only to jobs that use the environment. On GitHub Free, environments can be configured only for public repositories; private repositories need a paid plan.

Environments matter for OIDC because the token can carry the environment name in its `sub` claim, so AWS can say "only the `production` environment may assume this role", and GitHub can then require a human approval before that environment runs.

---

## 3. Why long-lived cloud keys in CI are a liability

Suppose someone stores `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as repository secrets. The pipeline works. Here is what you have created:

1. **A permanent credential in a third-party system.** It does not expire. If it is ever exposed, it works until someone notices and rotates it.
2. **Wide readership.** GitHub's secure-use guide warns: "Anyone with write access can read all repository secrets." Anyone who can push a workflow change on a branch the secret is available to can write a step that sends it elsewhere.
3. **Imperfect log protection.** Redaction is best effort.
4. **Rotation friction.** Rotating means updating the secret in every repository and environment. In practice it is not done.
5. **Weak attribution.** CloudTrail shows the IAM user, not which repository, branch or workflow run used the key.
6. **Supply-chain blast radius.** A compromised third-party action runs inside your job and can read anything the job can read. Section 9 and the next chapter cover a real incident of this kind.

GitHub's best-practice list says it directly: use OpenID Connect instead of long-lived cloud credentials where possible. In this program the rule is firmer: **no AWS access key may be stored in GitHub secrets.**

---

## 4. How OIDC federation works, step by step

**OIDC (OpenID Connect)** is a standard way for one system (the identity provider) to vouch for an identity to another (the relying party) using a signed token. A **JWT (JSON Web Token)** is that token: a signed bundle of claims such as "issuer", "subject" and "audience".

Here the roles are: GitHub is the identity provider, AWS is the relying party, and the workflow job is the identity being vouched for. GitHub's docs describe four stages (paraphrased):

1. **Set up trust.** An admin configures a trust relationship in the cloud provider that allows specific GitHub workflows to get access to a defined cloud role.
2. **Token per job.** Each time a job runs, GitHub's OIDC provider automatically creates a JWT with claims that identify the workflow.
3. **Present the token.** A step or action in the job requests the token from GitHub and presents it to the cloud provider.
4. **Validate and issue access.** The cloud provider checks the token's claims against the trust conditions. If they match, it returns a short-lived cloud access token, valid only for the job's duration.

In AWS terms:

```text
 (one-time setup in your AWS account)
   IAM OIDC identity provider  =  "I trust tokens issued by https://token.actions.githubusercontent.com"
   IAM role + trust policy     =  "...and only if the claims say: audience sts.amazonaws.com, subject = this repo/branch"

 (every run)
   GitHub job                       GitHub OIDC issuer               AWS STS
       |  1. request ID token (needs id-token: write)  |                |
       |---------------------------------------------->|                |
       |  2. signed JWT: iss, aud, sub, repository, ref ...             |
       |<----------------------------------------------|                |
       |  3. AssumeRoleWithWebIdentity(role ARN, JWT) ------------------>|
       |        STS checks: signature, issuer, aud, sub vs trust policy  |
       |  4. temporary credentials (access key, secret, session token)   |
       |<---------------------------------------------------------------|
       |  5. job calls ECR / S3 / ... with the temporary credentials     |
       |  6. credentials expire; nothing was stored anywhere             |
```

The action `aws-actions/configure-aws-credentials` performs steps 1 to 4 for you and exports the temporary credentials as environment variables for later steps.

**Claims in the token** (from the GitHub reference): standard ones `iss`, `aud`, `sub`; timing ones `exp`, `iat`, `nbf`, `jti`; and GitHub-specific ones including `repository`, `repository_owner`, `ref`, `environment`, `actor`, `event_name`, `job_workflow_ref`, `run_id`, `workflow`. AWS cannot match on arbitrary custom claims ("custom OIDC claims are not supported in AWS", per the GitHub guide), so in practice you rely on `aud` and `sub`.

- `iss` (issuer) is `https://token.actions.githubusercontent.com`.
- `aud` (audience) is who the token is meant for. By default GitHub sets it to the URL of the repository owner, but the AWS action requests `sts.amazonaws.com`.
- `sub` (subject) is the string you match in the trust policy. It encodes *what ran*.

---

## 5. The AWS side: provider, role and trust policy

You do this once per account (the provider) and once per purpose (the role).

### 5.1 The identity provider

In IAM, add an **OpenID Connect provider** with provider URL `https://token.actions.githubusercontent.com` and audience `sts.amazonaws.com`. Both values are from the GitHub documentation. (Older tutorials discuss certificate thumbprints. The GitHub page I opened does not mention them; follow the current AWS "create OIDC provider" page for what the console asks. [Unverified: current thumbprint requirement.])

### 5.2 The role's trust policy

This is an **illustrative** trust policy with placeholders. The shape follows the AWS IAM documentation's GitHub example.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:kestrel-example/notes-archiver:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

Read it line by line, as in W02-T05's "who may wear the badge":

| Element | Meaning |
|---|---|
| `Principal.Federated` | The IAM OIDC provider from 5.1. This says "callers vouched for by GitHub's issuer". The account ID `123456789012` is a placeholder; yours is in the ARN of your provider. |
| `Action: sts:AssumeRoleWithWebIdentity` | The STS call used when you present a web identity token (not plain `AssumeRole`). |
| `...:aud = sts.amazonaws.com` | The token must have been minted for AWS STS. Prevents a token minted for another service from being accepted. |
| `...:sub = repo:kestrel-example/notes-archiver:ref:refs/heads/main` | Only a job that ran in repository `kestrel-example/notes-archiver` on the `main` branch. Everything else, including other branches, other repositories and pull requests, is refused. |
| `StringEquals` | Exact match. Use it whenever you can. |

The AWS IAM guide adds a safety net: when GitHub's provider is the principal, IAM checks that the `sub` condition key is present and that its value is "not solely a wildcard character". If it is missing, creating or updating the trust policy fails.

### 5.3 What `sub` looks like

The `sub` value depends on how the job was triggered. Formats documented by GitHub:

| Trigger or context | Example `sub` |
|---|---|
| Job on a branch | `repo:ORG/REPO:ref:refs/heads/BRANCH` |
| Job that uses an environment | `repo:ORG/REPO:environment:ENVIRONMENT` |
| Job from a pull request event | `repo:ORG/REPO:pull_request` |
| Newer immutable form (IDs included) | `repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/BRANCH` |

**Important, current change.** GitHub's reference says repositories created after **15 July 2026** use the immutable format (with numeric owner and repository IDs). Older repositories keep the old format unless the organization or repository opts in, and renames and transfers after that date also move a repository to the immutable format. The AWS action's README warns that "a trust policy that matches only the legacy name-only form will fail against those repositories". So: **check the actual `sub` your repository produces before you write the condition**. A copied snippet from a 2024 blog post may simply not match a repository you created last week. The immutable form is also safer, because a deleted-and-recreated repository with the same name gets different IDs and cannot inherit trust.

### 5.4 Narrow versus broad `sub`: the real risk

The condition is the whole security boundary. Compare:

| `sub` condition | Who can assume the role | Verdict |
|---|---|---|
| `StringEquals ... repo:kestrel-example/notes-archiver:ref:refs/heads/main` | Only runs from `main` of that one repo | Good for a deploy or push role |
| `StringEquals ... repo:kestrel-example/notes-archiver:environment:production` | Only jobs that use the `production` environment, which can require approval | Good; add environment protection rules |
| `StringLike ... repo:kestrel-example/notes-archiver:*` | Any branch, any pull request, any environment in that repo | Acceptable only for a read-only role |
| `StringLike ... repo:kestrel-example/*` | Any repository in the organization, including ones created by someone else next week | Too broad |
| `StringLike ... *`, or no `sub` condition | Anyone on GitHub with a workflow | Not allowed; IAM may refuse it, but never rely on that |

AWS's guide: "If you do not limit the condition key `...:sub` to a specific organization or repository, then GitHub Actions from organizations or repositories outside of your control are able to assume roles associated with the GitHub IAM IdP in your AWS account." That is the sentence to remember. The pull-request event row is the subtle one: a role trusted for `repo:ORG/REPO:*` can be assumed by a job running on **any branch**, including a branch an attacker with write access creates only to run a malicious workflow. If the role can push images or change infrastructure, the branch protection on `main` does nothing to protect the role. Match the `sub` to the strictest thing the role's power justifies.

Other cautions from the AWS action's README: always include a condition (without one "any GitHub user or repository could potentially assume the role"), and avoid `ForAllValues:` in `Allow` statements, because those operators can return true when a claim is absent or misspelled.

**A pattern that scales.** Use more than one role per repository:

| Role | Trust (`sub`) | Permissions |
|---|---|---|
| `notes-ci-readonly` | Any ref in the repo (`StringLike ...repo:ORG/REPO:*`) | Read-only: describe, list, pull |
| `notes-ci-push` | `...:ref:refs/heads/main` only | Push to one ECR repository |
| `notes-deploy-production` | `...:environment:production` | Deploy actions, behind required reviewers |

---

## 6. The workflow side

Two things are required in the workflow, per the GitHub docs: the `id-token: write` permission, and a step that exchanges the token.

```yaml
permissions:
  id-token: write      # allows the job to request the OIDC JWT (does NOT grant write to your repo)
  contents: read       # needed by actions/checkout

jobs:
  publish-report:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      - name: Configure AWS credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v6   # pin a full commit SHA in real use
        with:
          role-to-assume: arn:aws:iam::123456789012:role/notes-ci-push
          aws-region: us-east-1
          role-session-name: gha-${{ github.run_id }}

      - name: Who am I?
        run: aws sts get-caller-identity
```

*(illustrative; the action tag in the AWS README at the time of writing was `v6`/`v6.3.2`)*

Notes:

- GitHub says `id-token: write` "only allows the workflow to request (fetch) and use (set) an OIDC token". It grants no write access to anything else, which is why it is safe to set.
- If you define `permissions:` at all, anything you do not list becomes `none`, so keep `contents: read` for checkout.
- `role-to-assume` is the role ARN. Store it in a repository **variable** (`${{ vars.AWS_ROLE_ARN }}`), not a secret: an ARN is not sensitive, and it makes the YAML reusable.
- `role-session-name` defaults to `GitHubActions`; the action's README suggests using `${{ github.run_id }}` to trace audit logs, which is what the example does.
- `audience` is an input for non-default partitions such as the China regions; leave it alone in standard partitions.
- The step that proves it works is `aws sts get-caller-identity`. A successful run prints `...:assumed-role/notes-ci-push/gha-<run id>`. Keep this step in early drafts; it turns "something failed" into "which identity did we get".

**Where the trust boundary is.** `id-token: write` is requested per job. If you grant it only to the job that needs AWS and keep the test job at `contents: read`, a compromised test dependency cannot mint an AWS token. This is one more reason to split a pipeline into several jobs.

---

## 7. Least-privilege permissions for a pipeline role

Trust says who. The role's **permission policy** says what. For a pipeline that pushes container images to Amazon ECR, AWS documents the minimal set. The policy below is the shape from the AWS ECR push-permissions page (placeholders only; repository name is yours).

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:CompleteLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:InitiateLayerUpload",
        "ecr:BatchCheckLayerAvailability",
        "ecr:PutImage",
        "ecr:BatchGetImage"
      ],
      "Resource": "arn:aws:ecr:us-east-1:123456789012:repository/notes-archiver"
    },
    {
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    }
  ]
}
```

*(illustrative; copied in shape from AWS documentation, not run)*

What to notice:

- Layer-upload actions are limited to **one repository ARN**. If the pipeline is compromised, it can write only to that repository, not to every repository in the account.
- `ecr:GetAuthorizationToken` uses `Resource: "*"`; the AWS docs and the `amazon-ecr-login` action README both describe this as account-level (a token for the registry). Everything else is repository-scoped.
- There is no `ecr:DeleteRepository`, no `iam:*`, no `s3:*`. A push role should not be able to change infrastructure.
- A **read-only** role for pull-request builds (for example, to pull a base image from your own registry) needs fewer actions and can be trusted more widely, per the table in 5.4.

The login step is done by `aws-actions/amazon-ecr-login`. Its README says the minimum IAM permission for ECR Private is `ecr:GetAuthorizationToken` on all resources, and it exposes the registry address as `steps.<id>.outputs.registry`.

**Immutable tags and re-runs.** ECR can reject overwriting a tag: with tag immutability on, "the `ImageTagAlreadyExistsException` error is returned if you push an image with a tag that is already in the repository". That is exactly what you want for traceability (the tag `abc123` always means the same image), with one pipeline consequence: **re-running a successful workflow on the same commit tries to push the same tag again and fails.** Plan for it: either tag with something unique per run, or have the job check whether the tag exists and skip the push when it does. Current ECR also offers an immutable mode with exclusion filters (for example to keep a `latest` tag mutable); check the ECR docs before you use it, since the repository setting names have changed over time.

---

## 8. Pipeline speed

The plan's target is a pipeline under 8 minutes. Slow pipelines get bypassed, so speed is a safety property. Levers, in the order to try them:

1. **Run independent jobs in parallel.** Lint and tests do not depend on each other. Only the build needs both (`needs`).
2. **Cache dependencies.** For Python the simple option is `setup-python` with `cache: pip` (the GitHub caching page says the `setup-*` actions "create and restore dependency caches for you"). Caches are evicted after 7 days without access, and each repository has a default 10 GB limit.
3. **Order Docker layers well.** Copy dependency files and install before copying source, so the layer cache survives most commits (see W02-T04).
4. **Cancel superseded runs.** A new push to the same pull request should cancel the older run:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.run_id }}
  cancel-in-progress: true
```

   *(illustrative; the pattern is from GitHub's concurrency guidance as returned by search, I did not open the page directly)*. `github.head_ref` exists only on pull request events, hence the fallback to `github.run_id`. Do **not** cancel in-progress deploy runs on `main` casually; half-finished deploys are worse than waiting.
5. **Set `timeout-minutes`** on every job so a hang fails fast.
6. **Measure before you optimise.** The run summary shows time per step. Fix the slowest step first.

Beware of one shortcut: using path filters (`paths:`) to skip a workflow for docs-only changes. If that workflow is a **required status check**, GitHub documents that a workflow skipped by path or branch filtering leaves its checks "Pending" and blocks merging. We return to this in the next chapter.

---

## 9. Supply-chain and injection hygiene (short version)

Your pipeline runs other people's code (actions) and handles untrusted input (pull request titles). GitHub's secure-use guide gives rules worth adopting from day one:

- **Pin third-party actions to a full-length commit SHA.** A tag can be moved or deleted; a SHA cannot. In March 2026 the `aquasecurity/trivy-action` tags were hijacked (76 of 77 tags, per the GitHub advisory GHSA-69fq-xp46-6x23) and used to steal credentials from pipelines that referenced tags. The advisory's recommendation: "pin GitHub Actions to full commit SHAs instead of mutable version tags". Dependabot or Renovate can update SHAs for you. A comment such as `# v6.3.2` beside the SHA keeps it readable.
- **Least-privilege `GITHUB_TOKEN`** (section 1.2).
- **Do not interpolate untrusted values into `run:` scripts.** `run: echo "${{ github.event.pull_request.title }}"` pastes attacker-controlled text into a shell script. Put the value in an `env:` variable and use `"$TITLE"` instead.
- **Be careful with `pull_request_target`.** It runs with the base repository's privileges and may have access to secrets; checking out untrusted pull request code there can hand control of your repository to an attacker. Avoid it unless you understand it.

None of this makes OIDC less useful. OIDC removes the stored key; these rules limit what a hijacked job can do with the short-lived one.

---

## 10. Debugging OIDC failures

When the credentials step fails, you are usually seeing an STS refusal. The method:

1. **Is the permission set?** The job needs `id-token: write`. Without it, "the OIDC JWT ID token cannot be requested" (GitHub docs). The failure is on the GitHub side, before AWS is contacted.
2. **Which `sub` did this run actually have?** Different triggers produce different values (section 5.3). Compare the real value, character by character, with your trust policy. Case, slashes, `ref:refs/heads/` versus `environment:` and the immutable-ID form are the usual culprits. CloudTrail records the `AssumeRoleWithWebIdentity` event in your account; look at the request and error there.
3. **Is `aud` right?** The default for the AWS action is `sts.amazonaws.com`; the trust policy condition must match.
4. **Does the provider exist, with the right URL?** `https://token.actions.githubusercontent.com`, no trailing slash.
5. **Does the role ARN in the workflow match the role that has this trust policy?** Typos in account ID or role name are common.
6. **If assume works but the next step is denied:** that is the permission policy, not the trust policy (W02-T05 section 5.2).

Typical refusal text mentions "Not authorized to perform sts:AssumeRoleWithWebIdentity" [Unverified exact wording]. Treat the wording as a hint that the trust policy's conditions did not match the token, not that your credentials are wrong; there are no credentials yet.

---

## Common mistakes and how to avoid them

1. **Storing an AWS key "temporarily" in secrets.** It stays. Use OIDC from the start.
2. **Copying a trust policy with `repo:ORG/*`.** One new repository in the org inherits the role. Match one repository, one branch or one environment.
3. **Writing the legacy `sub` for a new repository.** Check the real `sub`; repositories created after 15 July 2026 use IDs.
4. **Granting `id-token: write` workflow-wide.** Grant it only to the job that needs AWS.
5. **Giving the pipeline role broad permissions "to get it working".** Start with ECR push on one repository; add only what an error message proves is needed.
6. **Putting the role ARN in a secret.** It is not secret; use a variable.
7. **Forgetting that a green re-run can fail on an immutable tag.** Plan tags per run or check for existence.
8. **Using tags for third-party actions.** Pin SHAs.
9. **Requiring a path-filtered workflow as a check.** It can block merges with a pending check forever.

---

## Try it yourself

1. **Draw the six steps.** On paper, draw the OIDC exchange (section 4) without looking, labelling who sends which token. *Good answer:* job requests a JWT from GitHub, receives it, presents it to STS with the role ARN, STS validates `iss`/`aud`/`sub` against the trust policy, and returns temporary credentials that expire.
2. **Judge four trust conditions.** For each `sub` below, say who can assume the role and whether you would accept it for a role that can push images: (a) `repo:kestrel-example/notes-archiver:ref:refs/heads/main`; (b) `repo:kestrel-example/notes-archiver:*`; (c) `repo:kestrel-example/*`; (d) `repo:kestrel-example/notes-archiver:pull_request`. *Good answer:* (a) yes, one branch; (b) no for push, maybe for read-only, because any branch can assume it; (c) no, every repository in the org; (d) no for push, because any pull request run can assume it.
3. **Fix the injection.** Rewrite `- run: echo "Title: ${{ github.event.pull_request.title }}"` so the title cannot run commands. *Good answer:* set `env: TITLE: ${{ github.event.pull_request.title }}` on the step and use `echo "Title: $TITLE"`.
4. **Design the roles.** A repository needs to run tests (reads nothing in AWS), push an image to ECR on `main`, and deploy to production after approval. How many roles, and what is each trust condition? *Good answer:* none for tests (no AWS), one push role trusted for `main`, one deploy role trusted for the `production` environment with required reviewers.
5. **Speed review.** A pipeline takes 14 minutes: lint (1 min), tests (4), build (6), push (3), all in one job. List two changes that could bring it under 8. *Good answer:* split lint and test into parallel jobs; cache dependencies; improve Docker layer ordering; cancel superseded runs. Measure first.

---

## Self-check

1. What are the four stages of the OIDC flow between a workflow and a cloud provider?
2. What does `permissions: id-token: write` grant, and what does it not?
3. What are `aud` and `sub`, and which one carries the repository and branch?
4. Why is `repo:ORG/*` as a `sub` condition dangerous?
5. Why can an ECR push role use `Resource: "*"` for one action only?
6. A job failed with an AWS refusal before any AWS call succeeded. Is the problem the role's trust policy or its permission policy? How do you tell?
7. Why does a workflow re-run fail on an immutable ECR tag, and how can you design around it?
8. Give two reasons to pin actions to full commit SHAs.

<details>
<summary>Answers</summary>

1. Admin sets up trust in the cloud provider; each job gets a JWT from GitHub with claims identifying the workflow; the job presents the token to the cloud provider; the provider validates the claims against the trust conditions and returns short-lived credentials for the job.
2. It allows the job to request and use an OIDC token. It grants no write access to repository contents or any other resource.
3. `aud` is the intended audience (for AWS, `sts.amazonaws.com`); `sub` is the subject, which encodes repository plus branch, environment or event. `sub` carries the repository and branch.
4. Any repository in the organization, including future ones, and any branch or workflow inside them, could assume the role.
5. `ecr:GetAuthorizationToken` is registry-level, so AWS documents it with `Resource: "*"`; the layer-upload and `PutImage` actions can and should be scoped to a repository ARN.
6. The trust policy. If you cannot get credentials, `AssumeRoleWithWebIdentity` was refused; permission policies are only consulted after a session exists. Check `sub`, `aud`, provider, and role ARN.
7. A second push of the same tag is rejected with `ImageTagAlreadyExistsException`. Use a unique tag per run, or check whether the tag exists and skip the push.
8. Tags can be moved or deleted, so a hijacked tag silently runs attacker code in your job (as in the March 2026 Trivy action incident); a SHA is fixed. It also makes builds reproducible and reviewable.

</details>

---

## Glossary

- **Action**: a reusable step you reference with `uses:`.
- **`aud` (audience)**: the claim saying who the token is for.
- **Environment (GitHub)**: a named deployment target with optional protection rules.
- **Federation**: trusting an external identity provider to vouch for identities.
- **`GITHUB_TOKEN`**: automatic per-run credential for the GitHub API, controlled by `permissions`.
- **JWT**: JSON Web Token, a signed set of claims.
- **OIDC**: OpenID Connect, a standard for identity tokens.
- **Runner**: the machine that executes one job.
- **`sub` (subject)**: the claim identifying what ran; the main trust-policy condition.
- **Trust policy**: who may assume a role.
- **Workflow**: a YAML-defined automated process.

---

## Further reading

Opened while writing this chapter (December 2026); GitHub and AWS docs change, so they win over this text.

- GitHub, OIDC in AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws . Required permissions, provider URL and audience, example trust policy.
- GitHub, OIDC concepts: https://docs.github.com/en/actions/concepts/security/openid-connect . The four-stage flow.
- GitHub, OIDC reference: https://docs.github.com/en/actions/reference/security/oidc . Claims list, `sub` formats, immutable ID format, customising the subject.
- AWS, create a role for OIDC federation: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html . The GitHub section with branch, repository and organization examples and the sub-condition rule.
- aws-actions/configure-aws-credentials: https://github.com/aws-actions/configure-aws-credentials . Inputs, session name advice, trust-policy security recommendations.
- GitHub, understanding GitHub Actions: https://docs.github.com/en/actions/get-started/understand-github-actions . Core terms.
- GitHub, using secrets: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets . Levels, redaction limits, forks.
- GitHub, using variables: https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables . `vars` context and levels.
- GitHub, managing environments: https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments . Protection rules and plan availability.
- GitHub, secure use reference: https://docs.github.com/en/actions/reference/security/secure-use . SHA pinning, injection, `pull_request_target`, least privilege.
- GitHub, workflow syntax: https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax . `permissions`, `timeout-minutes`, `needs`.
- GitHub, dependency caching: https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching . Cache key behaviour and eviction.
- AWS, ECR push permissions: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html . The least-privilege action list.
- AWS, ECR tag immutability: https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html . Behaviour and exclusion filters.
- aws-actions/amazon-ecr-login: https://github.com/aws-actions/amazon-ecr-login . Required permission and `registry` output.
- Aqua Trivy advisory GHSA-69fq-xp46-6x23: https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23 . A real tag-hijack incident and the pin-to-SHA recommendation.

---

## How this connects to your lab

Lab `W2-L6` (2 h) asks for a workflow that runs lint, test, build and push to ECR, authenticated to AWS with OIDC. It must finish in under 8 minutes, a failing test must block the merge, and no AWS access key may be stored in GitHub secrets. The instructor will hand you a trust-policy skeleton: the learning goal is the reasoning (why no static key, why a narrow `sub`, why separate trust from permissions), not typing JSON. This chapter does not give you the workflow, the exact policy, or the order of steps. Two hints about method: put `aws sts get-caller-identity` in early, so you know which identity the job has; and check the real `sub` for your repository before you edit the trust policy. For "a failing test blocks the merge" you will need the branch protection ideas from the next chapter, W02-T07; ask your tutor how to enable the minimum version today.
