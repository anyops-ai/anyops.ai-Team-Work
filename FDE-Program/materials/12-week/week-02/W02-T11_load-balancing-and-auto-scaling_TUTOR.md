# W02-T11 · Load balancing and auto scaling — TUTOR GUIDE
> Week 2 · Fri (D10) 09:00–10:00 instruction, 10:00–12:30 lab · Duration: 1 h instruction / 2.5 h lab · Domain D2 (cloud and infrastructure) · Block CLD
> Learner companion: W02-T11_load-balancing-and-auto-scaling_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Say what an Application Load Balancer (ALB) does and name its parts: listener, rule, target group, target, health check.
- Design a health endpoint that returns the right thing, and explain readiness versus liveness.
- Explain min, desired and max in an Auto Scaling group (ASG), the two health-check types, and what a launch template holds.
- Describe what happens, in order, when an instance in one Availability Zone (AZ) dies, and predict a recovery time from settings.
- Measure recovery time with a probe loop and the 5xx count, and tear the stack down so the ALB stops billing.

## 2. Place in the program
- Prerequisites: W02-T02 (VPC, subnets in two AZs, security groups), W02-T05 (EC2, instance profiles), W02-T10 (names and certificates, earlier this week), W02-T09 (Terraform, the day before).
- Later topics: W03-T04 (ECS Fargate behind an ALB) reuses listener, target group and health check; W03-T03 (the whole stack as code); W03-T07 (rollback relies on health checks).
- Kestrel link: the exception tracker will run at least two copies in two AZs, so a restart or an AZ problem during the supervisors' morning peak does not stop the Monday KPI refresh.

## 3. Teaching outline

### 3.1 Why a load balancer, and which kind (about 8 min)
Overview: One entry point spreads requests over healthy copies and hides failed ones. ELB has four types; this week is the ALB (HTTP/HTTPS, layer 7).
- ALB reads the HTTP request, so it can route by path or host header. NLB works at TCP/TLS level; GLB is for appliances; CLB is legacy.
- The ALB spans at least two subnets in different AZs.
Teaching cue: draw client, ALB (one node per AZ), two targets. Ask learners what a user sees if the only server dies.
Check: why would you pick an ALB over passing traffic straight to one instance's public IP?

### 3.2 Listeners, rules, target groups (about 8 min)
Overview: A listener waits on a protocol and port; rules (priority, conditions, actions) decide which target group gets the request; a target group holds the targets and the health check.
- Every listener has a default rule.
- Health checks are defined per target group, not per ALB.
- Lab note (instructor only): without a domain there is no ACM certificate, so the lab ALB will use an HTTP listener. See section 7.
Teaching cue: show the console's listener rules view or the AWS docs diagram; trace one request.
Check: where is the health check configured?

### 3.3 Health checks and what a good endpoint returns (about 12 min)
Overview: The ALB probes each target on an interval; consecutive failures take it out of rotation, consecutive successes bring it back.
- Defaults (instance targets): interval 30 s, timeout 5 s, healthy threshold 5, unhealthy threshold 2, success code 200, path `/`.
- A health endpoint should be cheap, fast, return 200 only when the instance can serve requests, and not call slow dependencies on every probe.
- Liveness ("is the process alive?") versus readiness ("should I receive traffic now?"). The ALB check is readiness-flavoured; if the ASG also acts on ELB health, a deep check can cause replacement storms.
- Fail-open: if all targets are unhealthy, the ALB sends traffic to all of them anyway.
Teaching cue: do the arithmetic on the board: 5 successes x 30 s = 150 s before a new target takes traffic with defaults. Ask learners to tune it for the 3-minute lab target.
Check: your health endpoint queries the database. The database restarts for 20 seconds. What happens to a fleet of ten instances that the ASG replaces on ELB health failure?

### 3.4 Auto Scaling groups (about 15 min)
Overview: An ASG keeps a desired number of instances running from a launch template across the AZs you choose, replaces unhealthy ones, and can change the desired count by policy within min and max.
- Launch template: AMI, instance type, security groups, instance profile, user data; versioned.
- Health check types: EC2 (default; replaces dead instances) and ELB (also replaces instances the load balancer calls unhealthy; must be turned on).
- Health check grace period: 300 s by default in the console, 0 s from CLI or SDK.
- Scaling policies at concept level: target tracking (recommended by AWS), step, simple, scheduled. They only move desired inside min and max.
- Attaching a target group registers and deregisters instances automatically.
Teaching cue: show min=1, desired=2, max=4 as three numbers on a slider, and ask what each policy can and cannot do.
Check: min 2, desired 2, max 2. Is that auto scaling? What does it still give you?

### 3.5 Multi-AZ recovery and how to measure it (about 12 min)
Overview: Recovery has stages: detect, remove from rotation, launch replacement, boot, pass health checks, take traffic. Service recovery (users get 200s again) comes sooner than capacity recovery (back to two healthy targets).
- Define "recovered" before you start: first 200 after the last failure, or error rate below a threshold.
- A probe loop gives per-second evidence; CloudWatch ALB metrics are per minute and only reported while requests flow, and health check requests are excluded from them.
- Record: time of termination, first failing probe, first success, healthy count back to 2, peak 5xx.
Teaching cue: run the probe script from the learner file against a toy server that returns 503 for a few seconds; show the first-failure / first-success calculation.
Check: why can service recovery take under 30 s while capacity recovery takes 3 minutes?

### 3.6 Cost and teardown (about 5 min)
Overview: An ALB bills for each hour it exists plus a usage charge; a partial hour counts as a full hour. EC2 instances in the ASG bill while running.
- Teardown order: set the ASG to 0 or delete it (terminates instances), delete the ALB and listener, delete the target group.
- Leave nothing behind overnight; the sandbox runs a clean-up, but do not rely on it.
Teaching cue: show the ALB pricing page headline only; no numbers from memory.
Check: you finish at 12:25 and delete at 12:40. What is the billing unit that matters?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L11` ALB + auto-scaling group (D2) | 2.5 | Two-AZ ALB with an ASG behind it | Terminate an instance and traffic recovers <3 min; health checks correct; 5xx rate recorded during the event |

## 5. Common misconceptions and stall points
- "Min, desired and max are the same thing." Explain with the slider.
- "A healthy target means the app works." The probe only checks the path you configured.
- "The ASG notices instantly." It depends on the health check type and the grace period; EC2 checks catch a terminated instance fast, but a hung app is invisible without the ELB check.
- "The ALB is free because it is small." It bills hourly.
- Security group stall: instances must allow traffic from the ALB's security group on the app port; the ALB must allow the client on its listener port. Cross-reference W2-L2 vocabulary.
- Empty subnet in an enabled AZ: the ALB documentation says an AZ with no healthy targets or an empty subnet can produce 503 responses. Check subnets and targets per AZ.
- Using the plan's stall list: item 1 (route tables) can reappear as "targets unhealthy because the subnet cannot reach the app or package repo". Log it as the same enumerated value.
- A deep health check that checks the database causes replacement storms (section 3.3).

## 6. Checks for understanding
1. *Name the parts between a client and an instance.* Listener, rule, target group, target (health checks belong to the target group).
2. *What does desired capacity mean?* The number of instances the group tries to run now; policies move it between min and max.
3. *EC2 vs ELB health check in an ASG?* EC2 replaces instances that are not running or fail EC2 status checks; ELB also replaces instances the load balancer reports unhealthy, but you must turn it on.
4. *With defaults, how long until a new target can take traffic once it is registered and healthy?* Five consecutive passes at 30 s intervals: about 150 s.
5. *Give two readings you record to measure recovery.* Time of first failing request and first later success; peak 5xx count; healthy host count over time.
6. *What stops ALB charges?* Deleting the load balancer.

## 7. Facilitation notes
- Pairing: keep Wednesday's trios. Roles: driver, observer who runs the probe loop, scribe who logs timestamps. The observer starts the probe before the instance is terminated.
- Escalation ladder 0/10/25/40: 0 re-read target health reason code; 10 trio; 25 floating instructor with the reason code pasted; 40 instructor pairs.
- Pre-stage: sandbox guardrails permit ALB and the instance type for the lab window (plan W2.7 note: NAT and large instances are denied by default and enabled only in lab windows; confirm the same for ALB creation); AMI or user-data that serves `/` and a health path; a two-AZ VPC from `W2-L2`, or a prepared one.
- **Conflict to resolve before Friday (instructor only).** `W2-L2` requires that no security group is open to 0.0.0.0/0 except 443 on the ALB, but no domain exists, so an HTTPS listener has no certificate. Decide and announce: either the lab ALB uses an HTTP listener on 80 (temporary exception, recorded) or an instructor-provided certificate is imported. Say which, and why, aloud.
- Instructor only (Breakage 0 preview): none. Keep Friday morning free of the afternoon scenarios.
- Hazards: terminating the wrong instance (use the ASG's instance ID list; confirm tags); leaving the ALB running; ASG replacing instances endlessly because of a failing health path. Teach `describe-target-health` reason codes first.
- Cost: ALB hourly charge plus instances. Remind learners to delete before lunch if the lab finishes early.
- Measurement integrity: ask each trio to write the definition of "recovered" before they terminate anything. The pass criterion is under 3 minutes, so a vague definition invites argument.

## 8. Sources
Opened and read:
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html (deregistration delay, cross-zone, empty-subnet 503)
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html
- https://aws.amazon.com/elasticloadbalancing/pricing/
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html

[Unverified] Console labels for the Create ALB and Create ASG wizards change often; check on the day. Free Tier coverage of ALB hours is not asserted here. Real recovery times were not measured (no AWS account used); the timeline in the learner file is arithmetic from documented defaults.
