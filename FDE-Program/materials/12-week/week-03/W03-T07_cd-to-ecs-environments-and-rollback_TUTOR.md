# W03-T07 · CD to ECS, environments and rollback — TUTOR GUIDE
> Week 3 · Wed 16:15–17:45 · 1.5 h (1.5 h instruction / 0 h lab) · Domain D2 (Cloud and DevOps) · Block DEV
> Learner companion: W03-T07_cd-to-ecs-environments-and-rollback_LEARNER.md

## 1. Outcomes (by the end a learner can…)

- Describe the steps of a deploy to ECS (build, immutable tag, register task definition revision, update service, wait, verify) and map each to a pipeline stage.
- Explain how a workflow gets AWS access through OIDC and why the production role's trust policy should name the production environment.
- Explain what a GitHub environment adds (reviewers, branch rules, scoped secrets) and what it does not.
- Describe an ECS rolling update (minimum healthy and maximum percent), what the circuit breaker detects and what it cannot, and name blue/green.
- Write and rehearse a rollback runbook, and explain expand and contract for schema changes.

## 2. Place in the program

- **Builds on:** W02-T06 (Actions and OIDC to AWS), W02-T04 (ECR, immutable tags), W03-T03 (Terraform stack and plan in CI), W03-T04 (task definitions, services, ALB, health checks), W03-T05 (scope the deploy role).
- **Feeds:** W3-L6 consolidation on Friday (the stack needs a clear owner for the image tag), Week 4 prototype delivery, and every later "ship a change to the customer" moment.
- **Kestrel link:** the exception tracker will change often in the first weeks. The COO and IT lead care about two sentences: "a person approves what reaches production" and "we can go back in minutes".
- **No lab.** The plan lists no lab for this slot ("ties into W3-L6"). Treat it as a worked-example session with a stage rehearsal if the learners have a sandbox service. The plan's guidance: tie into the Terraform pipeline; practise a rollback.

## 3. Teaching outline

### 3.1 The shape of a deploy (about 10 min)
**Overview.** A deploy is "register a new task definition revision, then update the service to it". Images are built once and promoted.
**Key points**
- Task definition (versioned recipe) versus service (the manager that keeps tasks running).
- Pipeline stages: test, build and push with the commit SHA tag, render task definition, update service, wait, smoke test.
- Immutable tags make revisions traceable and rollbacks honest.
**Teaching cue.** Draw the six-step flow on the board; ask which step would change if the image tag were `latest`.
**Check.** "Why does `latest` make rollback unreliable?"

### 3.2 OIDC and the deploy role (about 15 min)
**Overview.** No stored keys. The trust policy is the lock; `sub` names who may assume the role. The deploy role is high-value and must be scoped.
**Key points**
- Workflow needs `id-token: write` (and `contents: read` for checkout); `role-to-assume` and `aws-region` on the credentials action.
- `sub` formats: branch ref, `environment:NAME`, wildcard (too broad). Separate roles per environment.
- Hazard: GitHub says repositories created after 15 July 2026 (or opted in) emit an immutable ID-based `sub`; a trust policy written for the name-based format fails with "Not authorized to perform sts:AssumeRoleWithWebIdentity". Check which format your cohort repositories emit before the session.
- Deploy role needs ECR push, ECS register/update/describe and a narrowly scoped `iam:PassRole` to `ecs-tasks.amazonaws.com`.
**Teaching cue.** Show the production trust policy; ask "what stops a pull request from assuming this?"
**Check.** "What does `repo:ORG/REPO:*` allow, and why is that wrong for production?"

### 3.3 Environments and approvals (about 10 min)
**Overview.** GitHub environments give required reviewers, deployment branch rules and scoped secrets; combined with OIDC they protect production in layers.
**Key points**
- Up to six reviewers; one approval suffices; prevent self-review; optional wait timer.
- Referencing an unknown environment creates it with no protection; create and protect it first.
- Plan limit: GitHub Free supports environments only for public repositories; private repositories need a paid plan.
- Layers: branch protection, environment reviewers, deployment branch rule, OIDC `sub`, least-privilege role.
**Teaching cue.** Walk the layer table; ask learners which layer stops each of three attack stories (bad PR, edited workflow, leaked token).
**Check.** "Is an environment reviewer rule enough to protect production by itself?" (No; the role trust must back it.)

### 3.4 Rolling update, circuit breaker, blue/green (about 25 min)
**Overview.** Rolling update replaces tasks within minimum healthy and maximum percent; the circuit breaker fails and can roll back a stuck rollout; blue/green is the concept of testing a parallel copy.
**Key points**
- Defaults for a replica service: min healthy 100, max 200. Worked example with desired count 2: capacity never below 2, up to 4 tasks (extra Fargate cost for minutes).
- Two versions run at once during a rollout; design for it.
- Health check grace period and ALB health checks can fail a slow-starting app for the wrong reason.
- Circuit breaker: only for the `ECS` rolling controller; stage 1 tasks reach RUNNING, stage 2 health checks; default threshold `BOUNDED_PERCENT` 50, min 3, max 200; `rolloutState` and the `SERVICE_DEPLOYMENT_FAILED` event; cannot roll back if no COMPLETED deployment exists.
- It does not see wrong behaviour behind a healthy endpoint; CloudWatch alarms are the metric-based option.
- Blue/green (ECS-managed): test traffic, bake time, lifecycle hooks, can double resources; concept only.
**Teaching cue.** Live or recorded demo if a sandbox exists: deploy an image that exits at startup with the breaker on; show `rolloutState` flipping to `FAILED`. Otherwise walk the documentation table of thresholds (desired count 1 gives 3).
**Check.** "A new version returns 200 on /healthz but wrong totals on /report. Will the breaker catch it?"

### 3.5 Rollback as a rehearsed procedure (about 15 min)
**Overview.** Rollback is a normal rolling deployment to the previous revision; it must be written, timed and rehearsed.
**Key points**
- Three ways: automatic (breaker), `update-service --task-definition family:N-1`, revert-and-redeploy through the pipeline.
- Needs the previous revision and image to still exist; do not delete them.
- Roll back versus roll forward; the database may block rollback.
- Runbook: trigger thresholds, announce, capture, act, wait, verify, review, clean up.
**Teaching cue.** Ask the cohort to write the trigger threshold for Kestrel's tracker in one minute; compare answers.
**Check.** "Name one thing a rollback of the service does not undo."

### 3.6 Migrations and what to watch (about 15 min)
**Overview.** Expand and contract keeps schema changes compatible with both versions; post-deploy signals tell you whether to roll back.
**Key points**
- Expand (nullable add), dual write and backfill, switch reads, contract last; drop is the irreversible step.
- Run migrations once, as a separate step (the deploy action has a `run-task` input), not inside every task's startup.
- Watch: rolloutState, running count, target health, 5xx and latency, logs, a business metric, version endpoint; write the rollback threshold beforehand.
**Teaching cue.** Run the three-line SQLite expand/contract demo from the chapter (old INSERT works after expand, fails after premature drop).
**Check.** "Why is the contract step a separate release?"

## 4. Labs and project work linked to this topic

No lab of its own (plan: "none (ties into W3-L6)"). Related pass criterion from `W3-L6`, copied from the plan: "Destroy and re-create succeeds from code only; no console action; plan runs in CI on pull requests". The plan also says to practise a rollback. Suggested optional exercise for learners who finish early: write the rollback runbook for their Terraform stack and, if a sandbox service exists, time one rehearsal. **Do not** grade it; it is not in the plan's pass criteria.

## 5. Common misconceptions and stall points

- **"Green pipeline means deployed and healthy."** Only if `wait-for-service-stability` is on, and even then "stable" means task counts, not correct behaviour.
- **"Environment approval protects the role."** Only if the trust policy names the environment.
- **"The circuit breaker is monitoring."** It sees start failures and health check failures only.
- **"Rollback is just git revert."** The fast path is the previous task definition revision; the revert follows for consistency.
- **Immutable tags confusion.** Learners think ECS digest resolution replaces the need for SHA tags. Say: it adds consistency within a deployment; it does not give traceability or safe rollback names.
- **Terraform and the pipeline fighting over the image.** Decide ownership; mention `ignore_changes` as a common approach (practice, not verified in an official source).
- **OIDC failures after repository creation date.** Check the `sub` format first (see 3.2).
- Plan stall point 1 (Terraform state errors, "resource already exists") recurs here when a manual deploy changed something: prefer destroy and re-create over ad hoc fixes.

## 6. Checks for understanding

1. What does the deploy step do if `wait-for-service-stability` is not set? *Finishes once ECS accepts the update; it does not wait for tasks.*
2. Desired count 2, defaults: max tasks and minimum healthy? *4 and 2.*
3. Which services can use the circuit breaker? *Services with the rolling update (`ECS`) deployment controller.*
4. Fast manual rollback command shape? *`aws ecs update-service --cluster C --service S --task-definition family:previous-revision`.*
5. Why dual-write before switching reads? *So rolling back to the previous app version stays safe.*
6. Which `sub` value belongs in the production trust policy? *The production environment form, `repo:ORG/REPO:environment:production`, in the format the repository actually emits.*

## 7. Facilitation notes

- **Format.** Mostly instructor-led with learner prediction questions; end with 10 minutes of pairs writing a rollback trigger and the first three runbook steps.
- **Escalation ladder (for the pair exercise).** 0 min: reread the runbook step list. 10 min: ask a neighbour what evidence would trigger a rollback. 25 min: floating instructor reviews the thresholds. 40 min: instructor and learner write the first three steps together.
- **Pre-stage.** A sandbox ECS service with the circuit breaker enabled (only if budget allows; Fargate and ALB cost money while running); two task definition revisions and two image tags in ECR; check the repository's `sub` claim format; confirm GitHub plan supports environments for the cohort's repositories (private repositories on a free plan cannot configure them); decide whether to demo with screenshots instead of a live run.
- **Hazards.** Never deploy to anything a customer uses during teaching. Tear down the sandbox service and ALB immediately after. No long-lived keys. Do not let learners paste real account IDs or role ARNs into shared screenshots.
- **Cost.** A rolling update temporarily doubles tasks; keep desired count at 1 or 2 in the sandbox and scale to zero afterwards.
- **Unconfirmed behaviour to test before class:** how the deploy action's step reports a circuit breaker rollback (failed or passed step). Run it in the sandbox so you can answer honestly.
- **Tone.** Blameless: rollbacks are a normal operation, not a failure.

## 8. Sources

Opened while writing (URLs actually fetched):
- https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws
- https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments
- https://github.com/aws-actions/configure-aws-credentials
- https://github.com/aws-actions/amazon-ecs-deploy-task-definition
- https://raw.githubusercontent.com/aws-actions/amazon-ecs-deploy-task-definition/master/action.yml
- https://github.com/aws-actions/amazon-ecs-render-task-definition
- https://github.com/aws-actions/amazon-ecr-login
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-blue-green.html
- https://docs.aws.amazon.com/cli/latest/reference/ecs/update-service.html (first 100,000 characters)
- https://docs.aws.amazon.com/cli/latest/reference/ecs/wait/services-stable.html

[Unverified]: action major versions as of today (README of the deploy action mixed old and new example versions; configure-aws-credentials showed v6, ecr-login v2, render v1, deploy v2); behaviour of the deploy action when the circuit breaker rolls back; ECS service authorization actions and which accept resource-level restrictions; GitHub concurrency semantics; pinning actions to commit SHAs; the CloudWatch alarm deployment-failure page was not opened; expand/contract and Terraform `ignore_changes` as common practice, not from a single official source; ALB metric names from memory.
`tested locally`: YAML syntax of the chapter's workflow (PyYAML) and the SQLite expand/contract demo.
