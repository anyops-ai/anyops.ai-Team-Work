# ECS Fargate behind an ALB
> Week 3 · Topic W03-T04 · Read before Tuesday 13:15 and again before the lab · About 45 min to read

## What you will learn
- How to choose between ECS on Fargate, ECS on EC2, EKS and Lambda for a containerised service.
- The ECS vocabulary in the order it makes sense: cluster, task definition, task, service.
- The difference between the **task execution role** and the **task role**, and why mixing them up is the most common ECS permission bug.
- What `awsvpc` networking means, how logs reach CloudWatch, and how an Application Load Balancer finds your tasks.
- How to read health checks and security group chains, and how to diagnose the four common failures.
- The method "build by hand first, write the steps down, then codify", and why it beats writing Terraform for a system you have never touched.
- What bills while it runs, and how to tear everything down.

## Why this matters for a Forward Deployed Engineer
You have a working container image: the Kestrel exception tracker, or any service you have built. The customer wants a URL that supervisors can open, that keeps working when a container crashes, and that a new engineer can understand in a week. On AWS, the sensible small-team answer is a container service behind a load balancer. FDEs are often the first person to put a customer's workload on a platform they have never run. You are judged on three things: it works, you can explain how, and you can rebuild it. This chapter teaches the pieces, using a made-up **clinic booking API** (a small web service listening on port 8080 with a `/healthz` endpoint) as the example, so you can map the ideas onto your own service in the lab without a copyable answer.

## Before you start
- Containers and images (W01-T08), registries, ECR and immutable tags (W02-T04).
- VPC, public and private subnets, security groups (W02-T02); load balancers and health checks (W02-T11); IAM roles (W02-T05).
- RDS and the security group chain (W03-T02) helps for the last section.
- Snippets are `illustrative`: **nothing here was run against AWS**, and no AWS account is needed to read it. Console labels and screens change often; the ECS developer guide is the authority. Where I could not open the relevant AWS page I mark the claim `[Unverified]`. No prices are quoted: see the pricing pages.

## 1. Where do containers run on AWS? A decision guide
Four common choices. This is guidance and judgement, not law.

| Option | You manage | Billing shape | Choose it when |
|---|---|---|---|
| **ECS on Fargate** | The task definition and service; no servers | Per task CPU and memory while running | Default for a small team; no platform engineer; steady or spiky web services and jobs |
| **ECS on EC2** | The container instances (patching, scaling, capacity) plus the tasks | Per instance | You need specific instance types or GPUs, or have a mature cost-tuning need at scale |
| **EKS** (Kubernetes) | The Kubernetes objects; AWS runs the control plane; node choices are yours | A control-plane charge plus the nodes or Fargate usage | The customer already standardises on Kubernetes; you need its ecosystem or portability |
| **Lambda** | A function (code or a container image) | Per request and duration | Event-driven, short, bursty work (next week's topic W03-T08) |

How to choose in practice:
- Start from the customer, not the technology: who will run it after you leave? If the customer has no platform team, fewer moving parts wins.
- Ask about workload shape: always-on web service (ECS or EKS), queue consumer, scheduled job (Lambda or an ECS task), long-running batch.
- Ask about existing standards: a customer with a Kubernetes platform team may require EKS regardless of your preference.
- Ask about idle cost: a service that is used twice a day may belong on Lambda; a service that must answer in milliseconds all day belongs in a container.

This week's service is a small always-on API with a database: Fargate behind an ALB. W03-T09 teaches Kubernetes locally so you can read the equivalent concepts, but EKS is not built this week (it costs more and teams reserve it for scheduled windows).

## 2. ECS concepts, in teaching order
**Amazon ECS** (Elastic Container Service) is AWS's container orchestrator: it decides where containers run and keeps them running. Four nouns carry most of the meaning.

```text
CLUSTER  "clinic-cluster"           (a logical grouping; with Fargate it holds no servers you see)
  │
  └── SERVICE "clinic-api"          (keeps desired-count = 2 tasks running, attached to an ALB)
        ├── TASK  (running copy #1 of task definition clinic-api:7)
        └── TASK  (running copy #2 of task definition clinic-api:7)

TASK DEFINITION "clinic-api" revisions 1,2,...,7   (a versioned blueprint)
```

- **Cluster**: a named group in which services and tasks run. On Fargate there are no instances to look after; the cluster is mostly a boundary and a place to see things.
- **Task definition**: a blueprint, versioned as **revisions**. You do not edit revision 7; you register revision 8. It states: the container image(s), CPU and memory, ports, environment variables, secrets, the log configuration, the network mode, and the two IAM roles. The "family" is the name; revisions count up.
- **Task**: one running instantiation of a task definition (one or more containers started together). You can run a one-off task (a migration, a batch job) directly.
- **Service**: a long-running controller. You tell it "keep 2 copies of this task definition running". If a task dies, the service starts a replacement. It registers tasks with a load balancer, and it rolls out a new revision by starting new tasks and stopping old ones. [General knowledge of ECS; I did not open the service concept page.]

So: a task definition is the recipe, a task is a meal being cooked from it, and a service is the kitchen manager making sure two meals are always on the counter.

### Fargate specifics
From the ECS documentation for Fargate:
- Tasks on Fargate **always use the `awsvpc` network mode**: each task gets its own elastic network interface.
- You must set **CPU and memory at the task level** and they must be a valid combination. Some valid rows from the table:

| CPU (units) | vCPU | Memory options |
|---|---|---|
| 256 | 0.25 | 512 MiB, 1 GB, 2 GB |
| 512 | 0.5 | 1 GB, 2 GB, 3 GB, 4 GB |
| 1024 | 1 | 2 GB to 8 GB in 1 GB steps |
| 2048 | 2 | 4 GB to 16 GB in 1 GB steps |

(Larger sizes exist; check the page for the current table.) Start small, observe, and resize by registering a new revision.
- To mark a task definition for Fargate, set `requiresCompatibilities` to `FARGATE`.
- Fargate does not support every task-definition parameter (for example `privileged`, `links`, `placementConstraints` are not valid).
- Application logging options include the `awslogs`, `splunk` and `awsfirelens` log drivers. We use `awslogs`.

### What a task definition looks like
Illustrative (I did not run it against AWS; field names follow the ECS task-definition format shown in the AWS examples, and `secrets`/`valueFrom` follow my general knowledge of that format `[Unverified]`):

```json
{
  "family": "clinic-api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::123456789012:role/clinic-api-execution",
  "taskRoleArn": "arn:aws:iam::123456789012:role/clinic-api-task",
  "containerDefinitions": [
    {
      "name": "clinic-api",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/clinic-api:1.4.2",
      "essential": true,
      "portMappings": [{ "containerPort": 8080, "protocol": "tcp" }],
      "environment": [{ "name": "APP_ENV", "value": "demo" }],
      "secrets": [
        {
          "name": "DATABASE_PASSWORD",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:clinic-db-EXAMPLE"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/clinic-api",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

**What to notice**
- The image tag is a specific version (`1.4.2`), not `latest`: a revision should mean exactly one image (W02-T04).
- `essential: true` means that if this container stops, the whole task stops.
- The container port is **8080** because that is what the app listens on. Everything downstream (target group, security group) must agree with it.
- Two role ARNs appear. They are different roles for different jobs (next section).
- No password in the file. The `secrets` entry points at a Secrets Manager secret, and the platform injects it as an environment variable at start-up.

## 3. Two roles, two jobs
This is the idea that trips up almost everyone.

| | **Task execution role** | **Task role** |
|---|---|---|
| Who uses it | The ECS container agent and the Fargate agent, **on your behalf**, before and around your code runs | **Your application code** inside the container |
| Typical jobs | Pull the image from ECR; send logs to CloudWatch Logs; fetch secrets referenced in the task definition | Read an S3 object; send an SQS message; read a secret with the SDK |
| Appears in the task definition as | `executionRoleArn` | `taskRoleArn` |
| Containers can use it | **No** | Yes (credentials are delivered to the container) |

From the ECS documentation: the execution role's permissions "aren't directly accessible by the containers in the task", and the task role's permissions "are vended to containers running in the task". The execution role is needed, depending on your task, when it pulls from an ECR private repository, sends logs with the `awslogs` driver, or references Secrets Manager or Parameter Store values in the task definition. AWS provides a managed policy, `AmazonECSTaskExecutionRolePolicy`, covering the common cases. To inject a Secrets Manager secret, the execution role also needs `secretsmanager:GetSecretValue` on that secret (and `kms:Decrypt` if it uses a customer-managed key).

Both roles need a **trust policy** naming the service principal `ecs-tasks.amazonaws.com`; that is what lets ECS tasks assume them. For the task role, AWS recommends adding `aws:SourceAccount` or `aws:SourceArn` conditions to prevent the confused-deputy problem.

### Which role fixes which symptom?
| Symptom | Likely role | Why |
|---|---|---|
| Task never starts; "cannot pull image" | Execution role (or no network route to ECR) | The agent pulls the image |
| No logs appear in CloudWatch | Execution role (and log group name) | The agent ships the logs with `awslogs` |
| Task cannot start: "unable to retrieve secret" | Execution role | The agent fetches the secret value |
| App logs `AccessDenied` calling S3 or SQS | Task role | The application makes the call |

### Least privilege on the task role
Start with **no permissions** on the task role and add only what the app proves it needs, on specific resources: `s3:GetObject` on one bucket prefix beats `s3:*` on `*`. Create one task role per service, not one shared role for everything. W03-T05 gives you tools (policy simulator, Access Analyzer) to tighten it with evidence. Containers are not a security boundary; each Fargate task runs in its own isolation boundary, but a loose role is still a loose role.

## 4. Networking and logs
### awsvpc and the service's network configuration
In `awsvpc` mode each task has its own network interface, a private IP address in a subnet you choose, and **its own security groups**. When you create the service you pick:
- **subnets**: where task interfaces are placed. Use at least two subnets in two AZs, so losing a zone does not take the service down.
- **security groups**: the firewall for the task interface.
- **public IP**: on or off. For a service behind an ALB, tasks can sit in **private** subnets with no public IP; only the ALB is public.

### The route to ECR
A task must pull its image, so it needs a route to the registry. The ECS Fargate documentation says: a Fargate task in a **private subnet** needs a **NAT gateway** in the subnet's route to reach the internet, or, if the image is in Amazon ECR, you can configure ECR to use **interface VPC endpoints**, in which case the task's private IP is used for the pull. A task in a **public** subnet needs a public IP assigned to its network interface and a route to an internet gateway. Image layers may also need an S3 route when using endpoints `[Unverified: not on the page I read]`. Both NAT gateways and interface endpoints cost money while they exist.

If you see tasks stuck in a pending or repeatedly stopping state with an image-pull error, ask: does the task have a route to ECR, and may the execution role pull from this repository?

### Logs to CloudWatch with `awslogs`
The `awslogs` log driver sends the container's `STDOUT` and `STDERR` to CloudWatch Logs. The ECS docs say the logged information "depends mostly on your ENTRYPOINT command"; it is the output you would see running the container interactively. So **the app must log to stdout**, not to a file inside the container, or you will see nothing.

Settings in `logConfiguration.options` (shown in the AWS example): `awslogs-group` (the log group), `awslogs-region`, `awslogs-stream-prefix`. The AWS example also shows `awslogs-create-group: "true"`, which asks for the group to be created; otherwise the group must exist beforehand. Set a **retention** period on the log group (the docs point to `put-retention-policy`) or logs accumulate forever and keep costing. The execution role needs `logs:CreateLogStream` and `logs:PutLogEvents` (the managed execution policy covers common cases; with `awslogs-create-group` it also needs permission to create the group `[Unverified]`).

Log streams are named from the prefix, container name and task ID. When a container exits at start-up, its last words are in its log stream: **read the log before changing anything**.

## 5. The Application Load Balancer
An **Application Load Balancer (ALB)** accepts HTTP/HTTPS requests from clients and forwards each one to a healthy target.

```text
client ──► ALB listener :80 (or :443)
              │  rule: forward
              ▼
         TARGET GROUP (type: ip, port 8080, health check GET /healthz)
              │  targets are registered by ECS automatically
              ├──► task A  10.0.11.23:8080
              └──► task B  10.0.12.41:8080
```

- **Listener**: a port and protocol the ALB listens on, with rules for what to do (here: forward to a target group).
- **Target group**: the set of destinations plus the health check. The target type is fixed at creation and cannot be changed afterward. Target types are `instance`, `ip`, `lambda`. Because `awsvpc` tasks have their own IP addresses, the target group for a Fargate service uses type **`ip`** [Unverified from an ECS page: the ELB page I read lists the three types and says that IP-type targets are specified by IP address.]
- ECS associates the service with the target group by **container name and container port** in the service's load balancer configuration. If the name or port is wrong, no tasks register.
- ECS registers each task's IP when it starts and deregisters it when it stops. Deregistration includes a connection-draining period; the target group attribute `deregistration_delay.timeout_seconds` has a default of 300 seconds per the ELB docs, which is why rollouts can feel slow.

### Health checks
The ALB sends a request to every target on a schedule. A target that fails enough checks is taken out of service. Settings and defaults from the ELB documentation:

| Setting | Meaning | Default |
|---|---|---|
| Path (`HealthCheckPath`) | URL the ALB requests | `/` |
| Interval | Time between checks | 30 s (instance or ip targets) |
| Timeout | No response within this means failure | 5 s (instance or ip targets) |
| Healthy threshold | Consecutive successes to become healthy | 5 (range 2 to 10) |
| Unhealthy threshold | Consecutive failures to become unhealthy | 2 (range 2 to 10) |
| Success codes (`Matcher`) | HTTP codes that count as success | 200 (range 200 to 499) |

Worked arithmetic: with the defaults, a brand-new healthy target needs 5 successes at 30-second intervals, so about 2.5 minutes before it receives traffic, plus whatever time the container takes to start. Lower the interval or the healthy threshold for faster rollouts, within reason.

Design a real health check:
- Use a dedicated cheap path such as `/healthz` that returns 200 when the process is able to serve.
- Do not check `/` if it redirects (a 301 or 302 counts as failure unless you widen the matcher) or needs a login.
- Decide whether the health check should touch the database. If it does and the database blips, **every** task goes unhealthy at once. A common compromise: the health check confirms the process, a separate readiness view checks dependencies.
- Give slow-starting apps room: ECS services have a **health check grace period** during which failed ELB checks do not cause the task to be replaced `[Unverified: field name and range not confirmed from the ECS page I could open]`.

**Fail-open behaviour.** The ELB documentation says: if a target group contains only unhealthy registered targets, the load balancer routes requests to **all** of them regardless of health. So "traffic still flows" does not mean "healthy". Check the target group's **target health** (the console shows `healthy`, `unhealthy`, `initial`, `draining`, `unused` and a reason code such as `Target.ResponseCodeMismatch`, `Target.Timeout` or `Target.FailedHealthChecks`; reason codes are documented in the ELB health-check page).

### Security groups: reference, don't use CIDRs
Three groups, each allowing the previous one by **reference**:

```text
sg-alb : inbound 80 (and 443) from the internet           outbound: to sg-app on 8080
sg-app : inbound 8080 FROM sg-alb                          outbound: to sg-db on 5432, HTTPS out as needed
sg-db  : inbound 5432 FROM sg-app (and the bastion's group)
```

Why a reference beats a CIDR such as `10.0.0.0/16`:
- It admits only members of the named group, not everything in the range.
- Tasks come and go and change IPs; membership follows automatically.
- The rule explains itself ("the app tier may reach the database").

If the ALB shows healthy targets stuck `unhealthy` with `Target.Timeout`, the most common cause is that `sg-app` does not allow `sg-alb` on the container port (and the second most common is that the app listens on a different port from the target group).

## 6. Build by hand first, write the steps down, then codify
**The method:**
1. **Build once by hand in the console**, following the documentation, with a notes file open.
2. **Write the steps down as you go**: each resource, the setting you chose, the value, why, and what went wrong.
3. **Codify** from the notes (Terraform, W03-T03).
4. **Destroy the hand build and re-create from code only.** If the code cannot rebuild it, the notes or the code were incomplete.

Why not go straight to Terraform? Because you do not yet know what the pieces are. When Terraform fails with "InvalidParameterException", you cannot tell whether the code is wrong or your idea of the system is wrong. The console shows you the whole shape, with defaults you would not have known to ask about. Why not stop at the console? Because a hand-built system is a memory, not an artefact: it cannot be reviewed, repeated, handed over or destroyed safely.

### What a good steps log looks like (illustrative)
```text
# steps.md  (for the clinic-api example; do not copy values into your own lab)
1. Log group /ecs/clinic-api, retention 14 days.            (why: logs forever cost money)
2. Execution role clinic-api-execution = AmazonECSTaskExecutionRolePolicy
   + secretsmanager:GetSecretValue on the db secret.        (why: pull image, send logs, fetch secret)
3. Task role clinic-api-task, no policies yet.              (least privilege; add on AccessDenied)
4. Task definition clinic-api: Fargate, 0.25 vCPU / 512 MiB, port 8080, awslogs to /ecs/clinic-api.
5. Security groups: sg-alb, sg-app (8080 from sg-alb), sg-db (5432 from sg-app).
6. Target group: type ip, HTTP 8080, health check /healthz, success 200.
7. ALB in public subnets A,B; listener 80 -> target group.
8. Service: desired 2, subnets private A,B, sg-app, attach target group (container clinic-api, 8080).
   !! FAILED: targets unhealthy, Target.Timeout.  CAUSE: sg-app allowed 80 not 8080.  FIX: edit rule.
9. curl http://<alb-dns>/healthz -> 200.
Surprises/questions: ...
```

Keep the **failures** in the log: they are the most valuable lines. The list, with the failures, becomes the Terraform to-do: each numbered line is a resource or an argument.

## 7. Diagnosing the common failures
Work from the outside in, and read evidence before changing settings.

| Symptom | What to check first | Likely causes |
|---|---|---|
| Task stays pending or stops with a pull error | Stopped reason on the task in the console; execution role; route to ECR | No NAT or endpoints; execution role missing ECR permissions; wrong image name or tag |
| Task starts then exits repeatedly | CloudWatch log stream for the container | App crashed at start (missing environment variable, cannot reach database, wrong port); essential container exited |
| Target `unhealthy` | Target health reason code | Wrong port or path; `sg-app` does not allow `sg-alb`; app not listening on `0.0.0.0` (listens on localhost only); health check path returns 301/401/500 |
| ALB returns 503 | Are there any healthy targets? | No registered targets (service not attached, container name or port mismatch); all unhealthy |
| ALB returns 502 | Does the app close connections early or crash on the request? | App error; protocol mismatch |
| Timeout from your laptop to the ALB | ALB scheme and subnets; `sg-alb` inbound | Internal ALB; security group does not allow your source; subnets lack a route to an internet gateway |
| Logs empty | Log group name and region; stdout; execution role | App logs to a file; wrong group name |

A common application bug worth naming: **binding to 127.0.0.1**. A server started with `--host 127.0.0.1` listens only inside the container, so the load balancer cannot reach it. Use `0.0.0.0` in containers.

ECS also supports **ECS Exec** (an SSM-based shell into a running container) if you enable it and add the SSM messaging permissions to the **task role**; useful, but treat it as a break-glass tool and leave it off by default.

## 8. Cost and clean-up
Resources in this lab that bill while they exist (see each pricing page; no numbers here):
- **Fargate tasks**, for the CPU and memory they request while running.
- The **ALB**. The ELB docs say you pay for what you use; an idle ALB still exists and bills.
- **NAT gateway** or **interface VPC endpoints**, if you created them so private tasks can pull images.
- **CloudWatch Logs** storage and ingestion (set retention).
- **ECR** image storage.
- Any **RDS instance** you attached (W03-T02).

Scaling a service to zero stops the Fargate charge but **not** the ALB or NAT. The right end-of-lab action is to delete the ALB (and its target group, listener), the service, the cluster, NAT and endpoints you created for the lab, and log groups you do not need. If you built through Terraform, `terraform destroy`. Afterwards check the console list for stragglers and look at billing the next day.

## Common mistakes and how to avoid them
- **One role for everything.** Execution role for the platform, task role for your code, one task role per service.
- **`AdministratorAccess` on the task role "to make it work".** Start empty; add what the app proves it needs.
- **Container listens on 127.0.0.1.** Bind `0.0.0.0`.
- **Port mismatch** between app, task definition `containerPort`, target group and security group. Write the port once in your steps log and check all four.
- **Health check on `/` that redirects.** Use `/healthz`.
- **Security group rules with CIDRs for internal hops.** Use references.
- **`latest` image tag.** A revision should mean one exact image.
- **Reading the console, not the logs.** The container log usually states the cause.
- **Scaling to zero and walking away.** The ALB and NAT keep billing.
- **Keeping no notes.** The steps list is half the deliverable.
- **Putting secrets in `environment`.** Use `secrets` with Secrets Manager.

## Try it yourself
1. **Pick the platform.** A customer needs (a) a nightly CSV import taking 8 minutes, (b) a public API used all day, (c) an internal dashboard used by 10 people at month-end. Choose among Lambda, ECS on Fargate and ECS on EC2 for each, with one reason. A good answer picks differently for (a) and (b), says "depends on idle cost and duration" for (c), and names the customer's operating skills as a factor.
2. **Write the roles.** For the clinic API, list which role gets each need: pulls the image, writes logs, reads one S3 prefix with appointment exports, fetches the database secret at start. A good answer puts pull, logs, and secret injection on the execution role and the S3 read on the task role, scoped to a prefix.
3. **Draw and label.** Draw the three security groups and the flow client, ALB, task, database with ports. A good answer shows references (not CIDRs) and each port number once.
4. **Triage a log.** Given: target health shows `Target.Timeout` for both tasks, logs show "Listening on http://0.0.0.0:8080", task is `RUNNING`. List the first three things you check and in what order. A good answer checks the target group port, then `sg-app` inbound from `sg-alb` on 8080, then the health check path and timeout; it does not touch IAM.
5. **Start a steps log.** Write the first five lines of a steps log for your own service (without values you do not know yet), including one "unknown to resolve" line. A good answer states the why next to each step and keeps unknowns visible.

## Self-check
1. Which compute option would you default to for a small always-on API for a customer with no platform team, and why?
2. What is the difference between a task definition, a task and a service?
3. Which role pulls the image from ECR and which role calls S3 from the application?
4. What does `awsvpc` mean for security groups?
5. What target type does the ALB target group use for Fargate tasks?
6. What happens when every target in a target group is unhealthy?
7. Why should the task security group allow the ALB's security group rather than a CIDR?
8. Which resources keep billing after you scale the service to zero?

<details>
<summary>Answers</summary>

1. ECS on Fargate: no servers to patch or scale, fewer moving parts for a customer with no platform team. It costs per running task and gives less low-level control.
2. The task definition is the versioned blueprint, a task is one running instance of it, and a service keeps a desired number of tasks running, replaces failures, attaches them to a load balancer and rolls out new revisions.
3. The task execution role pulls the image (and ships logs, fetches injected secrets); the task role is used by the application code for S3 and similar.
4. Each task has its own network interface and its own security groups, so you control traffic to each task directly.
5. `ip`, because tasks have their own IP addresses.
6. The ALB fails open: it routes to all targets regardless of health, so traffic may still flow even though nothing is healthy.
7. A reference admits only the named group, follows task IP changes automatically, and documents intent; a CIDR admits every resource in the range.
8. The ALB, any NAT gateway or interface endpoints, log storage, ECR storage and any RDS instance; only the Fargate task charge stops.
</details>

## Glossary
- **ALB**: Application Load Balancer, HTTP/HTTPS load balancer.
- **awsvpc**: network mode where each task has its own network interface.
- **awslogs**: log driver that sends container output to CloudWatch Logs.
- **Cluster**: logical grouping for ECS services and tasks.
- **ECS**: Elastic Container Service.
- **Fargate**: serverless compute for containers; no instances to manage.
- **Health check**: periodic request used to decide if a target may receive traffic.
- **Listener**: port and protocol on a load balancer with rules.
- **Service (ECS)**: controller that keeps a desired number of tasks running.
- **Target group**: set of destinations for a load balancer plus health check settings.
- **Task**: one running instantiation of a task definition.
- **Task definition**: versioned blueprint for a task.
- **Task execution role**: role used by the ECS and Fargate agents to pull images, send logs and fetch secrets.
- **Task role**: role used by application code in the container.

## Further reading
- ECS task IAM role: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html (opened; what the task role is and the confused-deputy condition keys).
- ECS task execution role: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html (opened; common use cases and the managed policy).
- Fargate task definition differences: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html (opened; the valid CPU and memory combinations, awsvpc, image-pull networking).
- Send ECS logs to CloudWatch: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html (opened; stdout and stderr and the Fargate setup).
- Example task definition for log routing: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specify-log-config.html (opened; the `logConfiguration` block).
- Load balancing for ECS services: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html (opened; ALB, NLB and GWLB and why ALB is recommended).
- ALB target groups: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html (opened; target types and attributes such as deregistration delay).
- ALB health checks: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html (opened; settings, defaults, reason codes, fail-open).

## How this connects to your lab
W3-L4 asks you to run the Kestrel container on Fargate behind an ALB, built in the console first, with the service healthy behind the ALB, logs visible in CloudWatch, a least-privilege task role, and your steps written down as the Terraform to-do list. This chapter gives you the vocabulary, the two-role distinction, the health check and security group reasoning, the failure table and the steps-log habit. The values (sizes, names, ports, the exact permissions the task role needs) are yours to discover from the Kestrel service. At the end of the lab, delete the ALB, service, cluster, NAT or endpoints you created and any log groups you do not need, then check the console for stragglers.
