# W02-T06 · GitHub Actions and OIDC to AWS — TUTOR GUIDE
> Week 2 · Wed 13:15–14:15 (instruction 1 h) then 14:15–16:15 (lab 2 h `W2-L6`) · DEV block · Domains D2, D3
> Learner companion: W02-T06_github-actions-and-oidc-to-aws_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Name the parts of a workflow (event, job, step, action, runner) and read a workflow file top to bottom.
- Choose between secrets, variables and environments for a given value.
- Explain why a long-lived cloud key in CI is a liability and what OIDC changes.
- Walk through the OIDC exchange between GitHub and AWS STS, and say what `aud` and `sub` do in the role's trust policy.
- Judge a trust policy for being too broad, and shape a least-privilege role for pushing to ECR.

## 2. Place in the program
- Builds on W01-T02 (PR loop), W02-T04 (image build and ECR, immutable tags) and W02-T05 (trust policy versus permission policy, the same idea with a federated principal).
- Feeds W02-T07 (gates in the same pipeline, branch protection), W03-T03 (plan in CI) and W03-T07 (deploy from Actions by OIDC, environments, rollback).
- Kestrel Freight: the exception tracker built in Weeks 3 to 4 will reuse this pipeline. Frame it as "the customer's security team will ask where the AWS keys are stored; the answer is nowhere."

## 3. Teaching outline (about 60 min instruction)

### 3.1 Workflow anatomy (12 min)
Overview: a workflow is YAML in `.github/workflows/`; events trigger it; jobs run in parallel on fresh runners unless `needs` orders them; steps run shell or actions; a non-zero exit fails the step, job and run.
- Terms exactly as GitHub defines them; fresh runner each job.
- `needs`, `timeout-minutes`, `permissions` for `GITHUB_TOKEN` (unspecified permissions become `none`).
Teaching cue: put a three-job workflow on screen (lint and test in parallel, build after both); predict the run graph before pressing run.
Check: Which two jobs start at the same moment, and what makes the third wait?

### 3.2 Secrets, variables, environments (8 min)
Overview: three storage places with different risk. Secrets are redacted best effort, not passed to forks, and readable by anyone who can change workflows. Variables are plain configuration. Environments add protection rules and scoped secrets.
- Role ARN, region and repo name belong in variables.
- Environment protection: required reviewers, wait timer, deployment branch rules. Plan availability for private repos on Free is limited (check before the lab).
Check: Where does the role ARN go, and why not in a secret?

### 3.3 Why long-lived keys in CI are a liability (7 min)
Overview: permanent credential in a third-party system, wide readership, imperfect redaction, rotation friction, weak attribution, supply-chain blast radius.
Teaching cue: ask the room to list "how could this key leak?" and write the answers; connect to the secrets-leak theme from W01-T09.
Check: Name two ways a repository secret can reach someone who should not have it.

### 3.4 OIDC step by step (13 min) — the core
Overview: GitHub is the identity provider, AWS the relying party, the job the identity. Per run: job requests a JWT (needs `id-token: write`), presents it to STS with a role ARN, STS validates signature, issuer, `aud`, `sub` against the trust policy, and returns short-lived credentials.
- `aws-actions/configure-aws-credentials` performs the exchange.
- `id-token: write` grants only the right to request the token.
- Explain `aud = sts.amazonaws.com` and `sub` shapes: branch, environment, pull request, and the immutable form with IDs.
Teaching cue: draw the sequence diagram (job, GitHub issuer, STS); have learners narrate it back with the page hidden. Then show an illustrative trust policy with placeholders and annotate each line.
Check: If the token is stolen from a job log after the run, what limits the damage?

### 3.5 The `sub` condition and over-broad trust (10 min)
Overview: the condition is the whole boundary. Walk the table from exact branch to org wildcard.
- IAM requires a `sub` condition and refuses a bare wildcard, but `repo:ORG/*` passes that check and is still dangerous.
- A role trusted for any ref lets any branch (including one an attacker with write access creates) assume it.
- Split roles by purpose: read-only (wider trust), push (main only), deploy (environment with reviewers).
Teaching cue: three trust policies on slides; learners vote "accept for a push role?" with reasons.
Check: Which `sub` would you give a role that deploys to production, and what else protects it?

### 3.6 Least-privilege push role and pipeline speed (10 min)
Overview: ECR push needs a short list of repository-scoped actions plus `ecr:GetAuthorizationToken` on `*`. Immutable tags make re-runs of the same commit fail on push. Speed: parallel jobs, `setup-python` cache, layer order, cancel-superseded concurrency, timeouts.
- Pin third-party actions to SHAs (March 2026 trivy-action tag hijack, GHSA-69fq-xp46-6x23).
- Path-filtered workflows must not be required checks (they stay Pending).
Teaching cue: show a run timeline; ask where the first minute to cut is.
Check: Why does re-running a green workflow fail on an immutable tag, and what are two designs around it?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L6` GitHub Actions pipeline with OIDC | 2 | Workflow: lint -> test -> build -> push to ECR using OIDC (no long-lived AWS keys) | Pipeline <8 min; a failing test blocks the merge; no AWS access key stored in GitHub secrets |

Sequencing note: "a failing test blocks the merge" needs a required status check, but branch protection is taught Thursday (W02-T07, `W2-L8`). Either pre-create the minimal required-check rule for learners' repositories or walk them through the single setting during this lab.

## 5. Common misconceptions and stall points
- Plan stall point 2: OIDC trust-policy syntax. Hand out a working trust-policy skeleton; the learning is why no static keys. **Instructor only:** GitHub now issues the immutable `sub` (with owner and repository IDs) for repositories created after 15 July 2026. Test your skeleton against a repository created this week, not an old one, and tell learners how to find the real `sub`.
- "`id-token: write` lets the workflow write to my repo." It does not.
- "Wildcard `sub` is fine because the repo is private." The org wildcard covers every repo.
- "The trust policy says what the role can do." Back to W02-T05: that is the permission policy.
- Learners stuck at the credentials step: ask "which identity do you have right now?" and have them add `aws sts get-caller-identity` after the step.
- Stored role ARN in a secret: harmless but unnecessary; use a variable.

## 6. Checks for understanding
1. Why is a static key in repository secrets a liability? *Never expires, readable by workflow writers, imperfect redaction, hard to rotate, poor attribution.*
2. What does `id-token: write` allow? *Requesting the OIDC token; nothing else.*
3. What do `aud` and `sub` constrain? *Intended audience (STS) and which repo/branch/environment ran.*
4. What is wrong with `repo:kestrel-example/*`? *Any repository in the org can assume the role.*
5. Why `Resource: "*"` on `ecr:GetAuthorizationToken` only? *Registry-level action; the rest are scoped to the repository.*
6. Name two pipeline-speed levers. *Parallel jobs, dependency cache, layer order, cancel superseded runs.*

## 7. Facilitation notes
- Pairing: trios for the lab; one writes YAML, one owns the AWS console/IAM, one reads docs and keeps the "which identity?" log; rotate at the 60-minute mark.
- Escalation ladder: 0 min re-read the error and compare real `sub` to the trust policy; 10 min ask the trio; 25 min post a good-issue message; 40 min instructor. Applaud a clear question.
- Hazards: Actions minutes quota and plan limits on environments; account-level OIDC provider already existing (I believe IAM allows one provider per URL per account, so a second create attempt fails; [Unverified], check before the lab and decide whether to share one provider); learners disabling a failing step instead of fixing; PR from a fork (no secrets, no OIDC).
- Cost and safety: pushing images costs little, but remind learners ECR storage persists; clean-up is deleting images and the repository. Enforce no long-lived keys in review, and refuse any `AKIA…` in secrets.
- Pre-stage: working trust-policy skeleton, a workflow template with TODOs for the learner's steps, IAM OIDC provider created in the sandbox account if the lab allows one shared provider, and the minimal required-check setting.
- Tone: blameless; trust-policy mismatches are normal first-time failures.

## 8. Sources
Opened and read during preparation (December 2026):
- https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- https://docs.github.com/en/actions/concepts/security/openid-connect
- https://docs.github.com/en/actions/reference/security/oidc
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-idp_oidc.html
- https://github.com/aws-actions/configure-aws-credentials
- https://docs.github.com/en/actions/get-started/understand-github-actions
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets
- https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables
- https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- https://docs.github.com/en/actions/reference/security/secure-use
- https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html
- https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-tag-mutability.html
- https://github.com/aws-actions/amazon-ecr-login
- https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23

[Unverified]: exact current thumbprint requirement for the IAM OIDC provider; exact wording of the STS refusal message; whether `vars` values are masked in logs; the concurrency YAML was taken from a search summary rather than the page itself.
