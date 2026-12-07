# Continuous delivery to ECS: environments, approvals and rollback

> Week 3 · Topic W03-T07 · Read before Wednesday 16:15 and again after; revisit when you finish the Terraform stack (W3-L6) · About 50 min to read

## What you will learn

- What a continuous delivery (CD) pipeline for an ECS service actually does: build an image, push it with an immutable tag, register a new task definition revision, update the service, and wait.
- How GitHub Actions gets short-lived AWS credentials with OpenID Connect (OIDC), and how to scope the deploy role so a leaked workflow cannot reach production.
- How GitHub environments add approvals and keep production credentials away from untrusted jobs.
- How an ECS rolling update behaves, what the deployment circuit breaker detects (and does not), and what blue/green means at concept level.
- How to treat rollback as a procedure you rehearse, not a decision you improvise at 2 a.m.
- Why database migrations need their own plan (expand and contract), and what to watch after every deploy.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's exception tracker will be updated many times in the first weeks: a new field, a fix to the on-time KPI query, a change requested by the COO on a Friday afternoon. If each update is "SSH somewhere and run a script", every release carries the risk of a typo and nobody can say what is running. Worse, when a release misbehaves, the person on call has no practised way back. A customer trusts an FDE who can say "we ship small changes through a pipeline, a person approves the production step, and if something looks wrong we are back on the previous version in under ten minutes, and we have rehearsed that". This chapter gives you the pieces for that sentence, using the stack you built earlier this week: an ECS Fargate service behind an Application Load Balancer.

## Before you start

- GitHub Actions workflows and OIDC to AWS: `W02-T06_github-actions-and-oidc-to-aws_LEARNER.md`.
- Docker images, ECR and immutable tags: `W02-T04_docker-deeper-ecr-compose-and-scanning_LEARNER.md`.
- ECS task definitions, services, task roles and the ALB: `W03-T04_ecs-fargate-behind-an-alb_LEARNER.md`.
- IAM least privilege (read before scoping the deploy role): `W03-T05_iam-least-privilege-in-practice_LEARNER.md`.
- Terraform stack and plan in CI: `W03-T03_terraform-modules-state-and-the-whole-stack_LEARNER.md` (this topic ties into the Terraform pipeline).

Everything below that calls AWS needs a real AWS account; I could not run those parts, so they are marked `illustrative`. YAML syntax was parsed locally and the migration demo was run locally; those are marked `tested locally`.

## 1. The shape of a deploy to ECS

Think of two moving parts. The **task definition** is a versioned recipe (image, CPU, memory, environment, roles, log settings). Each time you change it you register a new numbered **revision** (`kestrel-api:41`, `kestrel-api:42`). The **service** is the long-running manager that keeps a desired number of tasks running from a task definition revision and (here) registers them with the ALB. A deploy is therefore:

```text
 git push / merge to main
        |
        v
 [1] run tests, scan            (CI)
 [2] build image, tag with the commit SHA, push to ECR
 [3] copy the current task definition, swap in the new image URI -> register revision N+1
 [4] update the service to revision N+1       (ECS starts a deployment)
 [5] wait until the service is stable (or fails)
 [6] smoke test + watch metrics
```

Steps 3 and 4 do not rebuild anything. ECS replaces running tasks with tasks from the new revision according to the service's deployment settings (section 5). Rollback is therefore also just "update the service to revision N" (section 7), provided revision N and its image still exist.

## 2. Credentials: OIDC, not stored keys

The workflow needs AWS permissions only while it runs. With OIDC, GitHub issues a signed token for each workflow run; AWS STS exchanges it for temporary credentials for an IAM role that **trusts GitHub's identity provider**. No access key is stored in GitHub. You met the mechanics in Week 2; here is what matters for deploys.

### Workflow permissions and the credentials step

From the GitHub documentation: set `id-token: write` so the job may request the token (this only allows requesting the token, it grants no repository write access), add `contents: read` if you use the checkout action, then use `aws-actions/configure-aws-credentials` with `role-to-assume` and `aws-region`.

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: aws-actions/configure-aws-credentials@v6        # illustrative
    with:
      role-to-assume: arn:aws:iam::123456789012:role/kestrel-gha-deploy-staging
      aws-region: us-east-1
```

At the time of writing, that action's README showed a pinned example of `v6.3.2` and a floating `v6` major tag. Action versions move; read the README of each action you use and decide whether to pin to a full version or commit SHA (pinning to a commit SHA is widely recommended for supply-chain safety [Unverified: I did not open GitHub's hardening guide]).

### The trust policy is the lock

The role's **trust policy** decides who may assume it. GitHub's documentation shows conditions on `aud` (should be `sts.amazonaws.com`) and `sub` (who is calling). The `sub` value looks like these:

```text
repo:ORG/REPO:ref:refs/heads/main             a job running on the main branch
repo:ORG/REPO:environment:production          a job that uses the "production" environment
repo:ORG/REPO:*                               anything in that repository (too broad for production)
```

`illustrative` trust policy for the **production** deploy role, allowing only jobs that run in the `production` environment:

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
          "token.actions.githubusercontent.com:sub": "repo:example-org/kestrel-api:environment:production"
        }
      }
    }
  ]
}
```

Why this matters: the environment named `production` can have required reviewers (section 4). Because the **role** only trusts jobs in that environment, a pull request, a feature branch or a different workflow cannot assume the production role even if someone edits the workflow file. The two protections reinforce each other. GitHub's documentation warns that you must define at least one condition so untrusted repositories cannot request tokens for your AWS resources, and it recommends narrow `sub` values and avoiding broad wildcards.

Two warnings from the documentation you should know about:

1. **The `sub` claim format can differ.** GitHub's AWS OIDC page says that for repositories created after July 15, 2026, or ones that opt in, the `sub` claim contains immutable owner and repository IDs, in a format like `repo:ORG@OWNER_ID/REPO@REPO_ID:ref:refs/heads/BRANCH`, and your trust policy must match the format your repository actually emits. The `configure-aws-credentials` README adds that a mismatch produces the error "Not authorized to perform sts:AssumeRoleWithWebIdentity". If your pipeline cannot assume the role and the policy looks right, check which `sub` format your repository emits (decode a token or read the action's debug output) before changing anything else.
2. **Do not use `ForAllValues` in an `Allow` condition for this** (README advice): it can grant access when a claim is missing or misspelled. Use `StringEquals` or `StringLike`.

### Scope the deploy role like any other role

A deploy role is a high-value target: it can change what runs in your account. Use the method from the IAM chapter. A deploy role for this pipeline needs, in outline:

- **ECR push:** `ecr:GetAuthorizationToken` (the `amazon-ecr-login` README documents this one with `Resource: "*"`), plus the layer-upload and image-push actions on the one repository ARN. The README notes commands like `docker push` need more than the token permission.
- **ECS deploy:** register a task definition revision, update the one service, and describe services (the deploy action's README lists `ecs:DescribeServices` among the permissions it uses). The exact action list and which of them accept resource-level restrictions: check the Service Authorization Reference and your own CloudTrail rather than copying a policy from a blog. [Unverified: I did not open the ECS section of the Service Authorization Reference.]
- **`iam:PassRole`** for the task execution role and the task role **only**, with the condition that they are passed to `ecs-tasks.amazonaws.com`. Registering a task definition that names a role is a `PassRole` event, so an unscoped `PassRole` here is a privilege escalation path (see the IAM chapter).

Start from the minimum, run the pipeline once, and add only what an `AccessDenied` in the logs proves you need.

## 3. Build, push and tag: the immutable-tag rule

Tag every image with something that never changes meaning, normally the Git commit SHA. Configure the ECR repository with tag immutability (from W02-T04) so a tag cannot be overwritten. The reasons:

- **Traceability.** "Production runs `kestrel-api:3f9c2ab`" is a fact you can look up in git.
- **Rollback safety.** If `latest` is mutable and the previous revision's tag is `latest`, then "rolling back" can pull the broken image again. With a SHA tag, revision 41 always means the same bytes.
- **Reviewability.** Each task definition revision records exactly which image it ran.

ECS also resolves image tags to digests by default when a deployment starts, so all tasks in the service run identical bytes (the ECS documentation calls this container image resolution and version consistency). That is a protection, but do not rely on it as a substitute for immutable tags.

Here is the whole workflow, with an approval step in front of production. `tested locally` for YAML syntax only (parsed with PyYAML, not run on GitHub); the action versions come from each action's README at the time of writing and should be re-checked.

```yaml
name: deploy
on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: false          # never cancel a deploy half-way

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: kestrel-api
  ECS_CLUSTER: kestrel
  CONTAINER_NAME: api

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      image: ${{ steps.meta.outputs.image }}
    steps:
      - uses: actions/checkout@v4
      # (tests and scans run here or in a separate required CI workflow)
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/kestrel-gha-build
          aws-region: ${{ env.AWS_REGION }}
      - id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
      - id: meta
        run: |
          IMAGE="${{ steps.login-ecr.outputs.registry }}/${{ env.ECR_REPOSITORY }}:${{ github.sha }}"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"
          echo "image=$IMAGE" >> "$GITHUB_OUTPUT"

  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/kestrel-gha-deploy-staging
          aws-region: ${{ env.AWS_REGION }}
      - id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: deploy/task-definition-staging.json
          container-name: ${{ env.CONTAINER_NAME }}
          image: ${{ needs.build.outputs.image }}
      - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          service: kestrel-api-staging
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true
          wait-for-minutes: 15

  deploy-production:
    needs: [build, deploy-staging]
    runs-on: ubuntu-latest
    environment: production            # required reviewers are configured on this environment
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::123456789012:role/kestrel-gha-deploy-production
          aws-region: ${{ env.AWS_REGION }}
      - id: render
        uses: aws-actions/amazon-ecs-render-task-definition@v1
        with:
          task-definition: deploy/task-definition-production.json
          container-name: ${{ env.CONTAINER_NAME }}
          image: ${{ needs.build.outputs.image }}
      - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
        with:
          task-definition: ${{ steps.render.outputs.task-definition }}
          service: kestrel-api-production
          cluster: ${{ env.ECS_CLUSTER }}
          wait-for-service-stability: true
          wait-for-minutes: 15
```

Points to notice:

1. **The same image URI flows through all stages.** Build once, deploy the identical artifact to staging and production. Do not rebuild for production.
2. **`render` then `deploy`.** The render action's README documents `task-definition` (a file path), `container-name` and `image` inputs and a `task-definition` output; the deploy action takes the rendered file and a `service` and `cluster`. The task definition file lives in the repository (or is generated by Terraform; see section 8 for how the two interact).
3. **Separate roles per environment.** The staging job can only assume the staging role, the production job only the production role, because each trust policy names a different environment in `sub`.
4. **`concurrency`** stops two deploys of the same ref from racing. `cancel-in-progress: false` avoids killing a deployment halfway. [Unverified: I did not open the GitHub concurrency documentation; the keys shown are standard workflow syntax, but confirm the semantics on the docs page.]
5. **Which account.** In a real engagement, staging and production live in separate AWS accounts. In this program you may have one account; keep the role and resource names distinct anyway.

### What the deploy action does and how it waits

From the deploy action's published `action.yml`:

| Input | Meaning |
|---|---|
| `task-definition` (required) | Path to the task definition file to register |
| `service` | Service to update; if omitted, the action only registers the task definition |
| `cluster` | Cluster name; defaults to `default` |
| `wait-for-service-stability` | Set to `true` to wait; default is **not** to wait |
| `wait-for-minutes` | Timeout for that wait; default 30, maximum 6 hours |
| `force-new-deployment` | Set to `true` to force a new deployment |
| `run-task` | Run a standalone task (before the service update if both are set) |

If you leave `wait-for-service-stability` off, the step succeeds as soon as ECS **accepts** the update. Your pipeline would say "green" while tasks are still failing to start. With it on, the step polls until the service is stable or the timeout passes.

What does "stable" mean? The AWS CLI documents the equivalent waiter `aws ecs wait services-stable`: it polls `describe-services` every 15 seconds and succeeds when each service has exactly one deployment and `runningCount` equals `desiredCount`; it exits with code 255 after 40 failed checks (about ten minutes). The GitHub action uses its own waiter with its own timeout (the README mentions a configurable maximum polling delay), so read its README for the behaviour you rely on.

Two cautions:

- **Stable does not mean correct.** A service can be stable while returning errors if the health check endpoint is too shallow. This is why you also smoke test and watch metrics (section 9).
- **Failure reporting with the circuit breaker.** If the circuit breaker rolls the service back automatically, how the action's step reports that (failed step versus green step) is something I could not confirm from documentation. [Unverified.] Test it in staging by deploying a deliberately broken image and see what your pipeline shows, so you are not surprised in production.

## 4. Environments and approvals

A **GitHub environment** is a named deployment target (for example `staging`, `production`) with its own protection rules and secrets. The GitHub documentation describes:

- **Required reviewers:** up to six people or teams; one approval is enough for the job to proceed.
- **Prevent self-review:** stops the person who triggered the run from approving it.
- **Wait timer:** delays the job by a number of minutes.
- **Deployment branches and tags:** limit which refs can deploy to the environment (for example, only `main`).
- **Environment secrets and variables:** available only to jobs that reference the environment, and only after its protection rules pass.

A job references an environment with `environment: production`. If the environment does not exist, running the workflow creates it **with no protection rules**, so create and protect the environment first, and note that only repository admins configure them. Also note a plan limitation from the same page: users on GitHub Free can configure environments only for public repositories; private repositories need a paid plan (Pro, or Team for organisations). Check your repository's plan before promising approvals to a customer.

Combine the layers:

| Layer | What it stops |
|---|---|
| Branch protection and required CI checks | Untested code reaching `main` |
| Environment required reviewers | A deploy to production without a human decision |
| Deployment branch rule on the environment | Deploying from a feature branch |
| OIDC trust policy with `environment:production` in `sub` | Any job outside that environment assuming the production role |
| Least-privilege deploy role | A compromised pipeline doing more than deploying one service |

No single layer is enough. Together they mean production needs: merged reviewed code, a passing pipeline, an approval, and a role that can only do deployment things.

## 5. Deployment strategies

### Rolling update (the ECS default for the `ECS` deployment controller)

In a rolling update, ECS replaces running tasks with tasks from the new revision gradually. The service's deployment configuration has two numbers (from the ECS documentation and the `update-service` reference):

- `minimumHealthyPercent`: the lower limit of running healthy tasks during a deployment, as a percentage of `desiredCount` (rounded up). Default 100 for a replica service.
- `maximumPercent`: the upper limit of running or pending tasks during a deployment (rounded down). Default 200 for a replica service.

Worked example with the defaults and `desiredCount = 2`:

```text
minimumHealthy = ceil(100% x 2) = 2 tasks must stay healthy
maximum        = floor(200% x 2) = 4 tasks may exist at once

Start:   [old][old]
Step 1:  [old][old][new][new]     <- ECS may start up to 2 extra tasks (4 total allowed)
Step 2:  new tasks pass ALB health checks -> ECS stops old tasks
End:     [new][new]
```

Notice that capacity never drops below 2 healthy tasks, at the cost of temporarily running double the tasks (more Fargate cost for those minutes). If you lower `minimumHealthyPercent` to 50, ECS may stop one old task first, saving capacity but reducing availability during the rollout. The ECS documentation also warns to make sure the scheduler can stop or start at least one task, otherwise the deployment can get stuck (for example `minimumHealthyPercent` 75 with `desiredCount` 2 means it cannot stop any task).

During the rollout **two versions run at the same time** and both receive traffic. This has a design consequence for databases and APIs (section 8).

Two settings that interact with your ALB (see W03-T04): the **health check grace period** (`healthCheckGracePeriodSeconds`; the `update-service` reference describes it as how long the scheduler ignores unhealthy ELB and container health checks after a task starts, default 0) and the ALB target group's own health check thresholds. If your app needs 40 seconds to warm up and the grace period is 0, ECS may kill healthy-but-slow-starting tasks and the deployment will fail for the wrong reason.

### The deployment circuit breaker

Without help, a rolling deployment with a broken image keeps trying to start tasks. The **deployment circuit breaker** (documented in the ECS developer guide) detects a stuck rollout and can automatically roll back to the last deployment in the `COMPLETED` state. Facts from the documentation:

- It applies **only to services that use the rolling update (`ECS`) deployment controller**.
- You enable it per service with `enable` and `rollback` flags in the deployment configuration. The documented CLI shape is `--deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true}"`. (In Terraform, the ECS service resource has an equivalent block; check the provider documentation.)
- It watches in **two stages**. Stage 1: do tasks reach the `RUNNING` state? Tasks that fail to do so increase a failure count. Stage 2, once at least one task is running: do the tasks pass their health checks (the documentation lists Elastic Load Balancing, AWS Cloud Map and container health checks)? Tasks replaced because of failed health checks also increase the count.
- When the failure count reaches the **threshold**, the deployment is marked `FAILED`, and with `rollback=true` ECS starts a new deployment back to the last `COMPLETED` one. The default threshold type is `BOUNDED_PERCENT` with value 50, applied to the desired count and clamped to at least 3 and at most 200. For a service with desired count 1 the threshold is 3; for 25 it is 13 (the documentation's own table). You can instead choose a fixed `COUNT`.
- By default only **consecutive** failures count (`resetOnHealthyTask` is true); set it to false to count all failures during the deployment.
- State is visible in `DescribeServices`: each deployment has a `rolloutState` (`IN_PROGRESS`, `COMPLETED`, `FAILED`) and a `rolloutStateReason`. ECS also emits a service deployment state change event to EventBridge, and AWS recommends a rule on `SERVICE_DEPLOYMENT_FAILED` so a human is notified.
- If there is no `COMPLETED` deployment to go back to (for example the very first deployment), the circuit breaker cannot roll back; the deployment stalls.

What it does **not** catch: the documentation describes checks on whether tasks start and pass health checks. A new version whose `/healthz` returns `200` but whose business endpoints return wrong data, or which doubles latency, will pass. For application-level signals, the same ECS documentation describes a second mechanism, **CloudWatch alarms** (use them "when you want to stop a deployment based on application metrics"), which can be used alongside the circuit breaker; if both are enabled, the deployment fails as soon as either fails. I did not open the alarms page itself, so read it before configuring. [Unverified details beyond that summary.]

### Blue/green at concept level

Blue/green runs the new version (green) beside the current one (blue), tests it, shifts traffic, and keeps blue around for a **bake time** so you can switch back quickly. The ECS documentation describes ECS-managed blue/green deployments with test traffic, production traffic shifting through load balancer listeners and target groups, lifecycle hooks (Lambda functions or pause points) at defined stages, and a bake time. Trade-offs: it temporarily can double resource use, and it is more to configure than a rolling update. Older setups use AWS CodeDeploy for the same idea; the deploy action's README has a separate set of inputs for that path. For the Kestrel exception tracker you will use rolling updates with the circuit breaker; know blue/green exists for services where you want to test with real traffic before cutting over.

## 6. Environments in practice: what differs between staging and production

Keep the **artifact** identical and vary only the configuration:

- Same image tag; different task definition file or Terraform variables (database endpoint, secret ARNs, desired count, log retention).
- Smaller `desiredCount` and cheaper settings in staging, with the same shape (ALB, RDS access, roles).
- Production secrets are not available to staging jobs (environment secrets, separate roles, separate Secrets Manager entries).
- Staging is where you deliberately break things: deploy a bad image to watch the circuit breaker, rehearse rollback, test migrations on a copy of realistic data.

If you manage the ECS service with Terraform (W03-T03), decide who owns what. A common rule: **Terraform owns the service, load balancer, roles and settings; the pipeline owns the image tag (task definition revision)**. If both try to own the task definition, each `terraform apply` may roll the service back to the image in the Terraform state, or each deploy may show up as drift in the plan. Many teams make the task definition image a variable and have the pipeline deploy new revisions, with the Terraform resource configured to ignore changes to the field the pipeline manages (the Terraform `lifecycle { ignore_changes = [...] }` mechanism). Whichever you choose, write it down in the repository README. [Unverified: this is a common practice, not something I verified against a single official source.]

## 7. Rollback as a rehearsed procedure

A rollback is a change to production under stress. Practise it when nothing is on fire.

### Three ways back

1. **Automatic:** the circuit breaker rolls back a failed rolling deployment (section 5). It only helps for failures it can see.
2. **Fast manual: point the service at the previous task definition revision.** One command, no rebuild:

```bash
# illustrative: needs an AWS account and the cluster/service to exist
aws ecs update-service \
  --cluster kestrel \
  --service kestrel-api-production \
  --task-definition kestrel-api:41          # the last known good revision
```

The `update-service` reference states that `--task-definition` takes `family:revision` and **triggers a new deployment**. So a manual rollback is a normal rolling deployment, subject to the same health checks, grace period and circuit breaker. It needs revision 41 to still be usable and its image to still exist in ECR (do not run an ECR lifecycle policy that deletes recent images; keep at least the last several). It also does not undo database changes.

3. **Revert and redeploy through the pipeline:** `git revert` the bad commit, merge, let the pipeline deploy. Slower, but it keeps git, the registry and production consistent and leaves an audit trail. Use it once the immediate fire is out, so that `main` matches what runs.

To find the previous revision quickly (`illustrative`):

```bash
aws ecs describe-services --cluster kestrel --services kestrel-api-production \
  --query 'services[0].deployments[].{state:rolloutState,td:taskDefinition,running:runningCount,desired:desiredCount}'
aws ecs list-task-definitions --family-prefix kestrel-api --sort DESC --max-items 5
```

### Roll back or roll forward?

Rolling back is right when the new version is broken in a way you do not understand yet, or when you have data that the old version can still read. Rolling forward (a quick fix) is right when the fix is tiny and obvious, or when a rollback is impossible because the database has already changed in an incompatible way (section 8). Decide by asking: "What is the fastest way to a state I trust?"

### A rollback runbook (copy and adapt)

Write this in the repository (for example `RUNBOOK.md`) and rehearse it in staging:

1. **Trigger.** Who may decide, and what evidence (error rate above X for Y minutes, health checks failing, customer-reported breakage)? Write the thresholds down in advance.
2. **Announce.** One message in the team channel: "Rolling back kestrel-api production from rev 42 to rev 41 because ...".
3. **Capture.** Note the current revision, the failing symptom and a few log lines before you change anything.
4. **Act.** Run the `update-service` command above (or the pipeline's rollback job if you have one).
5. **Wait.** Watch `rolloutState` reach `COMPLETED` and `runningCount` equal `desiredCount`.
6. **Verify.** Smoke test, ALB target health, 5xx rate back to normal, version endpoint returns the old SHA.
7. **Follow up.** Open a blameless review: what escaped staging, what detection would have caught it earlier, update tests or alarms.
8. **Clean up.** Revert on `main` so the repository matches production.

**Rehearse.** In staging: deploy a deliberately broken image (for example one that exits at startup) and watch the circuit breaker; deploy a version that passes health checks but returns wrong data and perform step 2 manually; time yourself. A rollback you have timed once is a very different tool from one you have only read about. Target time is a team decision; ten minutes is a reasonable first goal for a small service.

## 8. Database migrations versus deploys: expand and contract

Because a rolling update runs old and new code at the same time, and because a rollback puts old code back **against whatever schema exists now**, your database changes must be compatible with both the version before and the version after. The standard technique is **expand and contract** (also called parallel change). This is general engineering practice rather than an AWS feature [Unverified against a single official source].

Example: the booking table stores a room name in `room` and you want a `room_id` that references a rooms table.

```text
Release 1  EXPAND     add nullable column room_id.                       old code unaffected
Release 2  DUAL-WRITE new code writes both room and room_id; reads room. (rollback to release 1 is safe)
           BACKFILL   fill room_id for existing rows (separate job, in batches)
Release 3  SWITCH     new code reads room_id.                            (rollback to release 2 is safe)
Release 4  CONTRACT   stop writing room; later, drop column room.        (only when no running version needs it)
```

I ran the risky parts of this in SQLite to show why order matters (`tested locally`, Python standard library):

```text
# after EXPAND (ADD COLUMN room_id TEXT), the OLD code's INSERT (room only) still works
# after DUAL-WRITE + BACKFILL:
[(1, 'A1', 'A1'), (2, 'B2', 'B2'), (3, 'C3', 'C3')]
# premature CONTRACT (DROP COLUMN room) breaks the old code:
v1 after contract: OperationalError table bookings has no column named room
```

What to notice: dropping the old column is the only step that is not reversible by a rollback of the application. That is why it comes last and is a separate release, after you have waited long enough that you will not need the old version again.

Rules of thumb:

- **Every migration must work with the old code and the new code.** Adding a nullable column or a new table: safe. Renaming or dropping a column, changing a type, adding a `NOT NULL` without a default: not safe in one step.
- **Run migrations as their own step** before the new application version, not inside application startup. If four tasks all start and each tries to migrate, you invite races. The deploy action has a `run-task` input that runs a standalone ECS task (before the service update if both are set), which is one way to run a migration job. Alternatively use a dedicated pipeline job. [The `run-task` input is documented in the action's `action.yml`; I did not run it.]
- **Take a snapshot or confirm backups** before destructive changes (RDS backups from W03-T02), and know the restore time.
- **Keep migrations small, tested on a copy of realistic data, and reviewed.**
- **Separate "schema deploy" from "behaviour deploy"** so each can be rolled back independently.

## 9. What to watch after a deploy

A deploy is not finished when the step turns green. Plan a **bake period** (say 15 to 30 minutes for a small service) with these checks. Put the first four into an automated post-deploy smoke test.

| Signal | Where | What "bad" looks like |
|---|---|---|
| Deployment state | `describe-services` `rolloutState`, ECS events | `FAILED`, or stuck `IN_PROGRESS` |
| Task count and restarts | ECS service events, stopped task reasons | `runningCount` below `desiredCount`, tasks cycling |
| Target health | ALB target group in the console or metrics | Unhealthy targets, fewer healthy than desired |
| Error rate | ALB `HTTPCode_Target_5XX_Count` and your app logs | Spike versus the pre-deploy baseline [metric name from memory, check in CloudWatch] |
| Latency | ALB `TargetResponseTime` p95 | Clearly higher than before |
| Application logs | CloudWatch Logs for the task | New exceptions, repeated retries, migration errors |
| Business signal | A domain metric (for Kestrel, exceptions recorded per hour) | Drops to zero or jumps unexpectedly |
| Version | A `/version` endpoint returning the Git SHA | Not the SHA you expect |

A minimal smoke test step (`illustrative`):

```bash
curl -fsS --max-time 10 https://api.kestrel.example/healthz
curl -fsS --max-time 10 https://api.kestrel.example/version | grep -q "$GITHUB_SHA"
```

`curl -f` makes HTTP errors return a non-zero exit code so the step fails; `-sS` is quiet but still shows errors. See W03-T06 for reading failures by layer.

Write down, before you deploy, the number that would make you roll back. Deciding under pressure with no threshold leads to arguments.

## 10. Cost and cleanup

- The pipeline itself uses GitHub-hosted runner minutes (check your plan) and ECR storage for images.
- A running Fargate service and an ALB cost money every hour they exist, and a rolling update with `maximumPercent` 200 temporarily doubles tasks. Rehearse in staging and then scale staging to zero or destroy it with `terraform destroy` when you are done (a lab hygiene rule from this week).
- Delete test images and old task definition revisions you will not roll back to, but keep the last several. Never delete a revision you may need for rollback.

## Common mistakes and how to avoid them

- **`wait-for-service-stability` left off.** The pipeline goes green while ECS is still failing. Turn it on and set a sensible timeout.
- **Mutable tags (`latest`) in production.** Rollbacks become unreliable. Use SHA tags and immutable ECR tags.
- **A trust policy with `repo:ORG/REPO:*`.** Any workflow in the repository, including a pull request, can assume the role. Use `environment:production` or a branch ref.
- **Creating an environment implicitly.** Referencing a new environment name creates it with no protection. Create it first and add reviewers.
- **Rebuilding the image for each environment.** Build once and promote the same tag.
- **Treating the circuit breaker as full monitoring.** It sees tasks that will not start or fail health checks, not wrong answers.
- **Rolling back the app but not thinking about the database.** If a migration changed the schema incompatibly, a rollback may fail. Use expand and contract.
- **Migrating inside application startup with several tasks.** Run migrations once, separately.
- **Never rehearsing rollback.** Do it in staging with a stopwatch.
- **Terraform and the pipeline both owning the image tag.** Decide who owns it and document it.
- **`PassRole` on `*` for the deploy role.** Scope it to the two ECS roles and `ecs-tasks.amazonaws.com`.

## Try it yourself

No graded lab covers this topic, so these are for understanding. The AWS ones need an account and a sandbox cluster; the first three do not.

1. **Draw the pipeline.** On paper, draw build, staging deploy, approval and production deploy, and mark for each stage which IAM role it uses and which `sub` value that role trusts. *A good answer* shows three roles (build, staging, production), the production role trusting only `environment:production`, and the same image tag flowing through.
2. **Do the rolling arithmetic.** For `desiredCount` 4, `minimumHealthyPercent` 50, `maximumPercent` 150, state the minimum healthy tasks and maximum total tasks and describe one possible sequence. *A good answer*: minimum healthy 2, maximum 6; ECS may stop two old tasks and start up to four new ones as long as at least two stay healthy and no more than six exist.
3. **Write a rollback runbook for a service you know.** Use the eight steps in section 7 and fill in real numbers and names. *A good answer* includes explicit thresholds, the exact command with the previous revision found how, and a verification list.
4. **Plan an expand/contract.** You must change `exceptions.driver_name TEXT` into two columns `driver_first` and `driver_last`. List the releases. *A good answer* adds the new nullable columns first, dual writes, backfills in batches, switches reads, and only then stops writing and drops the old column in a later release.
5. **Break staging on purpose (account needed).** Deploy an image that exits immediately to a staging service with the circuit breaker enabled and `rollback=true`. Record how long until `FAILED`, what `rolloutStateReason` said, and what your pipeline step reported. *A good answer* notes the threshold (3 for a small service per the documentation's table), the time taken, and whether the pipeline step failed or passed. Tear down afterwards.

## Self-check

1. Why do we tag images with the commit SHA and make the ECR repository tag-immutable?
2. What does `wait-for-service-stability: true` change about the pipeline, and what is the default?
3. Why should the production role's trust policy include `environment:production` in `sub`?
4. With `desiredCount` 2 and the defaults, how many tasks can run at once during a rolling update, and why can capacity never fall below two healthy tasks?
5. What are the two stages the ECS circuit breaker evaluates, and what kind of failure will it miss?
6. Give two ways to roll back an ECS service and one thing a rollback does not undo.
7. What are the steps of expand and contract, and which one is not reversible by an application rollback?
8. Name four things you check after a deploy turns green.

<details>
<summary>Answers</summary>

1. A SHA tag identifies exactly one build, so revisions are traceable and a rollback means the same bytes as before. Immutable tags stop anyone overwriting a tag with a different image.
2. The deploy step waits until the service is stable (or times out) instead of finishing when ECS accepts the update. The default is not to wait.
3. Because only jobs running in that environment (which has required reviewers) can then assume the production role; a pull request or feature branch cannot, even if the workflow file is edited.
4. `maximumPercent` 200 allows up to 4 tasks; `minimumHealthyPercent` 100 requires 2 healthy tasks to remain, so ECS starts new tasks before stopping old ones.
5. Stage 1: tasks reaching `RUNNING`. Stage 2: tasks passing load balancer, Cloud Map and container health checks. It misses a version that starts and passes shallow health checks but behaves wrongly.
6. Update the service to the previous task definition revision; or revert the commit and redeploy (the circuit breaker is the automatic option). A rollback does not undo database changes.
7. Expand (add), dual-write and backfill, switch reads, contract (remove old). The contract step (dropping the old column) is not reversible by rolling back the app.
8. Any four of: deployment state, task count, target health, 5xx rate, latency, application logs, a business metric, the version endpoint.
</details>

## Glossary

- **CD (continuous delivery)**: automatically building, testing and deploying every change that passes, with a controlled step to production.
- **Task definition revision**: an immutable numbered version of an ECS task definition.
- **Rolling update**: replacing tasks gradually, bounded by minimum healthy and maximum percent.
- **Circuit breaker**: ECS feature that fails (and can roll back) a rolling deployment when tasks keep failing to start or pass health checks.
- **Blue/green**: running old (blue) and new (green) side by side and shifting traffic, with the old kept for a bake time.
- **Bake time**: the period after a traffic shift when both versions remain, to allow a quick switch back.
- **GitHub environment**: a named deployment target with protection rules and its own secrets.
- **OIDC**: OpenID Connect; here, the way a workflow proves its identity to AWS without stored keys.
- **`sub` claim**: the part of the OIDC token that identifies the repository, ref or environment.
- **Expand and contract**: a way to change a schema in compatible steps so old and new code both work.
- **Smoke test**: a few quick checks that the service is alive and is the expected version.

## Further reading

URLs below were opened while writing this chapter.

- GitHub, OIDC in AWS: https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws . Trust policy conditions, `sub` formats, and the immutable `sub` note.
- GitHub, managing environments: https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments . Required reviewers, deployment branches, plan limits.
- `aws-actions/configure-aws-credentials`: https://github.com/aws-actions/configure-aws-credentials . OIDC usage, versions and warnings.
- `aws-actions/amazon-ecs-deploy-task-definition`: https://github.com/aws-actions/amazon-ecs-deploy-task-definition (README) and https://raw.githubusercontent.com/aws-actions/amazon-ecs-deploy-task-definition/master/action.yml (inputs and defaults).
- `aws-actions/amazon-ecs-render-task-definition`: https://github.com/aws-actions/amazon-ecs-render-task-definition . Rendering the image into a task definition.
- `aws-actions/amazon-ecr-login`: https://github.com/aws-actions/amazon-ecr-login . Registry login and minimum permissions.
- ECS rolling update: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-ecs.html . `minimumHealthyPercent`, `maximumPercent`, image digest resolution.
- ECS deployment circuit breaker: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html . Stages, thresholds, rollback and events.
- ECS blue/green: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-blue-green.html . Terminology and trade-offs.
- `aws ecs update-service`: https://docs.aws.amazon.com/cli/latest/reference/ecs/update-service.html . Task definition, force new deployment and deployment configuration.
- `aws ecs wait services-stable`: https://docs.aws.amazon.com/cli/latest/reference/ecs/wait/services-stable.html . What "stable" means in the CLI waiter.

## How this connects to your lab

There is no separate graded lab for this topic. It ties into `W3-L6` (Terraform the whole stack), whose pass criteria include "Destroy and re-create succeeds from code only; no console action; plan runs in CI on pull requests". The plan's guidance for this topic is to tie it into the Terraform pipeline and to practise a rollback. In practice that means: when your stack is re-created from code, make sure the image tag and task definition revision have a clear owner (section 6), write the rollback runbook for your stack in the repository, and, if time allows and your account has a sandbox service, rehearse it once with a stopwatch. Keep the "no console action" rule in mind: a rollback performed by hand in the console is a console action, so script it. Whatever you create, remember to tear it down at the end of the lab.
