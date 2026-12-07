# W03-T04 · ECS Fargate behind an ALB — TUTOR GUIDE
> Week 3 · Tue (D12) 13:15–14:45 instruction; 14:45–16:45 lab W3-L4 · Duration: 1.5 h instruction / 2 h lab · Domain D2 · Block CLD
> Learner companion: W03-T04_ecs-fargate-behind-an-alb_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Choose among ECS on Fargate, ECS on EC2, EKS and Lambda for a containerised service, using a short decision guide.
- Explain cluster, task definition, task, service, task execution role versus task role, awsvpc networking and the CloudWatch log driver.
- Wire an Application Load Balancer to a Fargate service: target type `ip`, health checks, and security group references rather than CIDRs.
- Diagnose the four common failures: task will not start, task starts and exits, target unhealthy, ALB returns an error.
- Apply "build by hand first, write the steps down, then codify" and produce a list that becomes the Terraform to-do.

## 2. Place in the program
- Prerequisites: containers and images (W01-T08, W02-T04 ECR and tags), VPC, subnets and security groups (W02-T02), ALB, target groups and health checks (W02-T11), IAM roles (W02-T05), RDS access from W03-T02 (security group chain).
- Dependencies: the written steps feed W3-L3/W3-L6 (Terraform), W03-T05 (tighten the task role), W03-T07 (CD to ECS and rollback), W03-T09 (the same container on Kubernetes for comparison).
- Kestrel link: the exception tracker runs as exactly this service shape (ECS service + ALB + RDS). The learner reading uses a **different** service (a clinic booking API) so lab specifics are not given away.

## 3. Teaching outline

### 3.1 Where do containers run on AWS? A short decision guide (15 min)
Overview: Four options; the answer is usually Fargate for a small team.
- ECS on Fargate: no servers to manage; you pay per task CPU/memory while it runs; good default.
- ECS on EC2: you manage instances; worth it for specialised hardware or cost tuning at scale.
- EKS: Kubernetes as a managed control plane; worth it when the customer already uses Kubernetes or needs its ecosystem; more to learn and more cost (W03-T09 is local-only).
- Lambda: functions, event-driven, short runs (W03-T08); containers are possible but the model is different.
- Frame as [Judgment], not fact: criteria are team skill, workload shape, customer standards, cost at idle.
Teaching cue: a four-row table on the board; give two scenarios and let the cohort vote with reasons.
Check: "Which option would you pick for a small always-on API for a customer with no platform team, and what would change your mind?"

### 3.2 ECS vocabulary in the right order (25 min)
Overview: Cluster, task definition, task, service. Build the mental picture before the console.
- Cluster: a logical grouping; with Fargate it holds no servers.
- Task definition: a versioned blueprint (image, CPU/memory, ports, environment, secrets, logging, roles). Task definitions are revisions; you register a new revision to change anything.
- Task: one running instantiation of a task definition (a one-off job is a task).
- Service: keeps N copies running, replaces failed ones, registers them with a load balancer, and rolls out new revisions.
- Fargate task size: CPU and memory are set at task level and must be a valid combination.
Teaching cue: draw cluster, service, three tasks; point at the revision number. Ask "what does the service do when a task crashes?"
Check: "What is the difference between a task and a service?"

### 3.3 Two roles, two jobs (15 min)
Overview: The most common IAM confusion in ECS.
- **Task execution role**: used by the ECS agent / Fargate to pull the image from ECR, write logs to CloudWatch, and fetch secrets referenced in the task definition. Managed policy exists (`AmazonECSTaskExecutionRolePolicy`).
- **Task role**: used by your application code to call AWS APIs (S3, SQS, Secrets Manager). Least privilege lives here.
- Containers are not a security boundary; each Fargate task has its own isolation boundary, but permissions must still be minimal.
Teaching cue: two columns on the board; ask where "app cannot read the S3 object" and "task cannot pull the image" each belongs.
Check: "The image pull fails with an authorisation error. Which role do you inspect?"

### 3.4 Networking and logs (15 min)
Overview: awsvpc gives each task its own network interface, private IP and security group.
- Subnets and security groups are chosen on the service; public IP only if needed.
- Image pull from a private subnet needs a route: NAT gateway or ECR interface endpoints (NAT and endpoints cost money).
- `awslogs` driver sends stdout/stderr to a CloudWatch log group; the group and stream prefix are set in the task definition; container must log to stdout.
Teaching cue: trace one packet: client to ALB to task IP; and one log line: container stdout to CloudWatch.
Check: "Where must the application write its logs for the `awslogs` driver to capture them?"

### 3.5 ALB integration (20 min)
Overview: ALB listener to target group to tasks.
- Target type `ip` (tasks have their own IPs); the service registers and deregisters tasks automatically.
- Health check: path, interval, thresholds, matcher (defaults: path `/`, interval 30 s, timeout 5 s, healthy 5, unhealthy 2, success 200; set a real `/healthz`). If all targets are unhealthy the ALB fails open and sends traffic anyway (documented).
- Security groups: ALB SG allows the internet on 80/443; task SG allows the container port **from the ALB SG**; database SG allows the DB port from the task SG.
- Health check grace period on the service for slow starters.
Teaching cue: draw the three-box SG chain; ask the room to write the three rules.
Check: "Why must the task's security group allow the ALB's security group, not 0.0.0.0/0?"

### 3.6 "Build by hand first, then write it down, then codify" (15 min)
Overview: The method for the lab and for every FDE engagement. Do it in the console once, with a notes file open; each decision, click, name and surprise becomes a line; that list is the Terraform to-do.
- Why by hand first: you learn what the pieces are and where errors appear; Terraform on an unknown system is guessing.
- What to record: resource, setting and value, why, what failed and how fixed.
- Then codify (W03-T03), destroy the hand build, and re-create from code only.
Teaching cue: show a three-line sample of the steps log from the reading.
Check: "Why is the steps list more valuable than the running service?"

### 3.7 Cost and clean-up (5 min)
Overview: Fargate tasks and the ALB bill while they exist; so do NAT gateways and interface endpoints.
- Stop means delete here: scale the service to zero is not enough for the ALB; delete the ALB.
- End-of-lab teardown checklist.
Teaching cue: show the console list of resources the lab creates; tick them off at the end.
Check: "Name three things from this lab that still bill if you only scale the service to zero."

## 4. Labs and project work linked to this topic
- `W3-L4` ECS Fargate service behind an ALB (by hand) · D2 · 2 h · Deliverable: Kestrel container running on Fargate behind an ALB, built in the console first · Pass criteria: Service healthy behind ALB; logs in CloudWatch; task role is least-privilege; steps written down as the Terraform to-do list.
- Feeds `W3-L6` (Terraform the whole stack), `W3-L5` (IAM tightening), and `P1-M2` (architecture one-pager).

## 5. Common misconceptions and stall points
- "One role is enough." Execution role and task role are different principals with different jobs.
- "The task is running, so the ALB works." The target group health decides; check target health reasons.
- "Health check on `/` will do." If `/` redirects or needs auth it fails; use a cheap dedicated path.
- "Allow the VPC CIDR to the database." Use security group references (plan stall point 2).
- "Stopping the service stops the bill." The ALB, NAT and endpoints keep billing.
- Typical failures to coach: stuck PENDING / cannot pull image (no route to ECR, wrong execution role); task exits (essential container crashed: read CloudWatch logs); unhealthy target (wrong port, path, or SG); 502/503 from ALB (no healthy targets or app closes connection).
- Learners skip the notes; the lab's "steps written down" criterion fails. Check at the 1-hour mark.

## 6. Checks for understanding
1. Q: Task execution role versus task role? A: Execution role: ECS/Fargate agent pulls image, writes logs, fetches secrets for the task definition. Task role: your code's AWS permissions.
2. Q: Which target type does an awsvpc task need? A: `ip`.
3. Q: What happens if every target is unhealthy? A: The ALB fails open and routes to all targets (documented), so do not read "traffic flows" as "healthy".
4. Q: What does a service do that a task does not? A: Keeps the desired count running, replaces failures, registers with the load balancer, performs rollouts.
5. Q: Why Fargate over EC2 for a small team? A: No instances to patch or scale; trade-off is per-task cost and less control.
6. Q: Name two resources that bill while idle in this lab. A: The ALB and any NAT gateway or interface endpoints (and tasks that are running).

## 7. Facilitation notes
- Pairs; one drives, the other keeps the steps file (this role is the point). Escalation ladder 0/10/25/40 minutes. Blameless language for failed deployments.
- Pre-stage: an ECR image of the Kestrel container with a health endpoint; the VPC and private subnets from W02-T02/W03-T02; execution role (or permission to create it); CloudWatch log group naming convention; budget alarms.
- **Cost warning**: Fargate tasks and the ALB bill while running; NAT gateways and interface endpoints too. Leave 15 minutes at the end for teardown and verify with a console sweep. Orphaned resources are the main cost risk this week (plan W3.7).
- Least privilege habit: start the task role with nothing, add only what the app proves it needs (W03-T05 tightens further).
- Hazards: pasting account IDs or secrets into the steps file in a shared repo; using `latest` tags (W02-T04 immutable tags); opening the task SG to the world "to test".
- Instructor-only: if a learner's task is unhealthy, ask what the health check requests and what the container returns before touching settings.
- Wellbeing: stuck is normal here; use the ladder at 10 minutes.

## 8. Sources
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html (opened)
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html (opened)
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-tasks-services.html (opened: Fargate task definition differences, task size table, networking, logging)
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html (opened)
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specify-log-config.html (opened)
- https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html (opened)
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-target-groups.html (opened)
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html (opened)
- Attempted but returned no usable page body: ECS `alb-health-check.html`, `fargate-task-defs.html`, `service-definition-parameters.html`. Statements about `healthCheckGracePeriodSeconds` values and ECS service field names are therefore [Unverified]; the exact claim "awsvpc tasks need target type `ip`" is [Unverified from an ECS page] although the ELB page confirms the `ip` type exists.
- Cluster, task, service definitions and the decision guide are standard concepts and judgement [Unverified against a single page / Judgment].
- No AWS account was used; no command in the learner file was run.
