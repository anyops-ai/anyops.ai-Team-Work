# Load balancing and auto scaling
> Week 2 · Topic W02-T11 · Read before Friday 09:00 (the session and the lab build on it) and again before you write up the lab · About 40 min to read

## What you will learn
- What a load balancer does, which AWS types exist, and why this week focuses on the Application Load Balancer (ALB).
- The parts of an ALB: listeners, rules, target groups, targets and health checks.
- What a good health endpoint returns, and the difference between liveness and readiness.
- How an Auto Scaling group (ASG) keeps instances running: launch template, min/desired/max, health check types, grace period, scaling policies.
- What happens, step by step, when an instance in one Availability Zone fails, and how to estimate recovery time from settings.
- How to measure recovery time with evidence, and how to tear everything down so the bill stops.

## Why this matters for a Forward Deployed Engineer
Suppose Kestrel Freight's exception tracker runs on one server. At 07:55 on a Monday, just before the on-time KPI is pulled, that server's disk fills and it stops answering. Supervisors cannot log exceptions, the KPI is wrong again, and the COO asks why a "cloud system" went down because of one machine. A customer rarely cares which AWS service you used. They care that a failure of one machine or one data-centre does not stop their Monday. Two copies in two Availability Zones behind a load balancer, with something that replaces a dead copy automatically, is the cheapest way to say "one failure will not take us down". And you must be able to prove it with a measured number, not a promise.

## Before you start
- W02-T02: VPC, subnets in different Availability Zones (AZs), security groups.
- W02-T05: launching an EC2 instance with an instance profile.
- W02-T10: names and certificates. In this program no domain is provisioned, so the lab ALB will not have a real HTTPS certificate; your lab brief says which listener to use.
- Terminal with `curl` and `python3` for the local examples. Every snippet labelled **tested locally** ran on a laptop with Python 3 and curl. AWS commands and console steps are **illustrative**: they need a real AWS account and were not run while writing this chapter. Console labels change often; trust the current AWS documentation over this text.

## 1. Why a load balancer, and which kind

A **load balancer** is a service that gives clients one address and spreads their requests over several copies of your application (called **targets**). It also **checks the health** of each target and stops sending requests to ones that fail. Without one, clients talk to one machine directly. When it dies, they get errors, and replacing it means changing whatever address they were using.

AWS **Elastic Load Balancing (ELB)** has four load balancer types, per the AWS documentation:

| Type | Works at | Typical use |
|---|---|---|
| **Application Load Balancer (ALB)** | HTTP/HTTPS (layer 7: it understands requests) | Web apps, APIs, routing by path or host name |
| **Network Load Balancer (NLB)** | TCP/UDP/TLS (layer 4) | Very high throughput, static IPs, non-HTTP protocols, TLS pass-through |
| **Gateway Load Balancer (GLB)** | Network packets | Putting security appliances in the path |
| **Classic Load Balancer (CLB)** | Both | The older generation; the docs recommend ALB benefits over it |

This week you use the ALB. Because it reads the HTTP request, it can send `/api/*` to one group of targets and `/` to another, route by the `Host` header, redirect, return a fixed response, and register Lambda functions as targets. If you needed raw TCP, or to keep encrypted traffic encrypted all the way to the targets, you would look at an NLB.

An ALB runs in at least two subnets, one per AZ. The docs describe the load balancer as the single point of contact for clients that distributes traffic across targets in multiple AZs, which increases availability. It scales itself as traffic changes.

## 2. The parts of an ALB

```text
 client
   |  HTTP(S) request to the ALB's DNS name
   v
+----------------------------- ALB (nodes in 2 AZs) ----------------------------+
|  listener  (protocol + port, e.g. HTTP:80)                                      |
|     |  rules, checked in priority order:  condition -> action                   |
|     |    e.g. path "/api/*" -> forward to target group B                        |
|     |    default rule        -> forward to target group A                       |
+-----|-------------------------------------------------------------------------+
      v
 target group A  (protocol, port, health check settings)
   +-- target: instance in AZ-a
   +-- target: instance in AZ-b
```

Definitions, from the AWS docs:

- **Listener:** a process that checks for connection requests using the protocol and port you set. A load balancer with no listener receives no traffic. Supported protocols: HTTP and HTTPS.
- **Rule:** has a priority, one or more conditions and one or more actions. Every listener has a **default rule** that cannot be deleted and runs last.
- **Target group:** routes requests to its registered targets using the protocol and port you specify, and holds the **health check** settings. You can register a target with more than one target group.
- **Target:** one destination: an EC2 instance, an IP address or a Lambda function.

Two details to carry into the lab:

1. **Security groups form the chain.** The ALB's security group allows clients in on the listener port. The targets' security group should allow traffic *from the ALB's security group* (not from the whole internet) on the application port. That is least privilege applied to the path.
2. **An HTTPS listener requires a certificate.** If the listener protocol is HTTPS you must deploy at least one server certificate on it. Without a domain you have no ACM public certificate (W02-T10), so expect HTTP in the lab. In a customer system you would use HTTPS and redirect HTTP to it.

Two ALB behaviours also matter for multi-AZ designs (from the target-group documentation):

- **Cross-zone load balancing** is always on for an ALB at the load balancer level, so each ALB node can send requests to targets in every enabled AZ.
- Avoid **empty subnets**: the docs warn that an enabled subnet with no targets can cause 503 errors for requests that enter that AZ.

## 3. Health checks

The ALB sends a request to each target at an interval and records pass or fail. Consecutive failures remove the target from rotation; consecutive passes put it back.

Settings (names from the AWS API) with documented defaults for instance and IP targets:

| Setting | Meaning | Default | Range |
|---|---|---|---|
| `HealthCheckProtocol` | HTTP or HTTPS (uses the GET method) | HTTP | |
| `HealthCheckPath` | URL path probed | `/` | |
| `HealthCheckPort` | Port probed | the port traffic is sent to | |
| `HealthCheckIntervalSeconds` | Time between checks of one target | 30 | 5–300 |
| `HealthCheckTimeoutSeconds` | No answer within this time = failed check | 5 | 2–120 |
| `HealthyThresholdCount` | Consecutive passes to become healthy | 5 | 2–10 |
| `UnhealthyThresholdCount` | Consecutive failures to become unhealthy | 2 | 2–10 |
| `Matcher` (console: "Success codes") | HTTP codes counted as success | 200 | 200–499 |

Target states you will see: `initial` (registering or first checks), `healthy`, `unhealthy` (with a reason such as `Target.ResponseCodeMismatch`, `Target.Timeout` or `Target.FailedHealthChecks`), `draining` (being deregistered), `unused` (not registered, or stopped/terminated) and `unavailable` (health checks disabled).

Two behaviours that surprise people:

- **Fail-open.** If *every* target in a target group is unhealthy, the ALB sends requests to all of them anyway, regardless of health. It prefers trying every target to serving nothing.
- **Deregistration delay.** When a target is removed, the ALB waits (300 seconds by default) so in-flight requests can finish. During that time the target shows `draining`.

### 3.1 What a good health endpoint returns

A health endpoint is a URL that answers one question quickly: *can this copy handle requests right now?* Guidelines:

1. **Return 200 only when it is true.** Anything else (503 is conventional) when it is not.
2. **Be cheap and fast.** It runs every few seconds on every target. Do not run a heavy query.
3. **Do not hide behind login.** The ALB sends a plain GET. If the endpoint returns 401 or a redirect, the check fails (unless you widen the success codes, which hides real failures).
4. **Keep the response small and boring.** The body is ignored; the status code matters.
5. **Do not log every probe**, or your logs fill with noise.

### 3.2 Liveness versus readiness

Two different questions:

- **Liveness:** is the process alive at all? If not, restart it.
- **Readiness:** is it ready to take requests now? It may be alive but still loading data, warming a cache, or waiting for a dependency.

Here is a small server with both endpoints (**tested locally**: Python 3 standard library only; the "ready" condition is a stand-in file):

```python
import http.server, os


class Handler(http.server.BaseHTTPRequestHandler):
    def _send(self, code, body):
        self.send_response(code)
        self.send_header("Content-Type", "text/plain")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        if self.path == "/livez":          # liveness: the process can answer at all
            self._send(200, b"alive\n")
        elif self.path == "/readyz":       # readiness: should I receive traffic now?
            ok = os.path.exists("ready.flag")   # stand-in for "warm-up finished"
            self._send(200 if ok else 503, b"ready\n" if ok else b"not ready\n")
        else:
            self._send(200, b"hello from the app\n")

    def log_message(self, *args):          # keep health probes out of the log
        pass


http.server.HTTPServer(("127.0.0.1", 8767), Handler).serve_forever()
```

Observed:

```text
/livez  -> 200
/readyz -> 503          (before warm-up)
/       -> 200
/readyz after touching ready.flag -> 200
```

Which one does an ALB health check use? It decides whether a target gets *traffic*, so it behaves like **readiness**. Point it at a readiness-style path.

### 3.3 The "deep check" trap

It is tempting to make `/readyz` query the database "to be sure". Think through what happens when the database restarts for 20 seconds:

1. Every instance's health check fails (each depends on the same database).
2. All targets become unhealthy. The ALB fails open and sends traffic to all anyway. Users see errors from the app, not clean failures.
3. If the ASG is set to act on *ELB* health (section 5), it terminates and replaces **every** instance. The database comes back after 20 seconds, but now you have no healthy copies and a rolling launch of new ones.

A shared dependency failing should not make the load balancer decide that all your servers are broken. A shallow readiness check (the process is up, it has finished starting) plus separate monitoring and alerting for the database is the usual choice. If you want a dependency check, keep it out of the path that triggers instance replacement, or make failure require several consecutive checks.

## 4. Auto Scaling groups

An **Auto Scaling group (ASG)** is a collection of EC2 instances treated as one unit for scaling and health. Per the AWS docs it starts by launching enough instances to meet its **desired capacity**, keeps that number by performing periodic health checks, and if an instance becomes unhealthy, terminates it and launches a replacement.

### 4.1 Launch template

A **launch template** says how to launch an instance: the Amazon Machine Image (AMI), instance type, key pair, security groups and other parameters (user data and an instance profile are also commonly set in a template; check the current launch template docs for the full list). Templates are **versioned**, so you can add a new AMI as version 2 and keep version 1. AWS recommends launch templates over the older launch configurations.

The practical point: every replacement instance must come up *by itself* working. Anything you installed by hand on one instance is lost when it is replaced. The AMI or user data must produce a working server unattended. This is why "I fixed it on the box" is a habit to unlearn.

### 4.2 Min, desired, max

Three numbers:

- **Minimum:** the group never goes below this.
- **Maximum:** the group never goes above this.
- **Desired:** how many it tries to run now.

```text
 min=2        desired=2        max=4
  |------------[==]-------------|
  scaling policies move "desired" within min and max, never outside
```

The docs give examples: if max is 3, current capacity is 2 and a policy says add 3, the group adds only 1. If min is 2, current is 3 and a policy removes 2, it removes only 1.

Even with min = desired = max = 2 there is value: the group still replaces a failed instance and keeps instances spread over AZs. It is "self-healing", not "scaling". For this week's lab, replacement and AZ spread are the point.

When you give the ASG several subnets (one per AZ), the docs say the desired capacity is distributed across those AZs and the group keeps them balanced.

### 4.3 Health checks in an ASG

All instances start `Healthy`. The ASG can learn they are unhealthy from several sources:

- **EC2 health checks** (always on): the instance is not running, or fails the built-in EC2 status checks.
- **Elastic Load Balancing health checks** (you turn them on): if any attached load balancer reports the instance unhealthy, the ASG replaces it. By default the ASG only acts on EC2 health.
- Others: VPC Lattice, Amazon EBS, and custom checks you define.

Compare what each catches:

| Failure | Caught by EC2 check? | Caught by ELB check? |
|---|---|---|
| Instance terminated or stopped | Yes | Yes (also seen as unused) |
| Application process crashed or hung, instance still running | **No** | Yes |
| Application returns 500 on the health path | No | Yes |

So with only EC2 checks, a crashed application on a running instance stays "healthy" forever from the ASG's point of view. With ELB checks on, it gets replaced. The price is the trap in section 3.3: a bad health path then becomes a replacement loop.

### 4.4 Health check grace period

A brand-new instance needs time to boot and start the app, and it will fail ELB checks until then. The **health check grace period** is the time the ASG waits after an instance enters service before it acts on health. The docs: in the console the default is **300 seconds**; created from the CLI or an SDK the default is **0**. They also say that during the grace period, if an instance is no longer in the EC2 running state it is marked unhealthy and replaced immediately, and that too long a value reduces the effectiveness of health checks.

If your app takes 90 seconds to start, a grace period of 0 will terminate it in a loop before it ever finishes booting. Set the grace period longer than your real start time, and no longer than needed.

### 4.5 Scaling policies (concept level)

Scaling policies change *desired* automatically. AWS documents these dynamic types:

- **Target tracking:** pick a metric and a target value (the docs compare it to a thermostat). AWS recommends it for most cases, using a metric that moves inversely to capacity, such as average CPU or requests per target.
- **Step scaling:** different size adjustments depending on how far a CloudWatch alarm is breached.
- **Simple scaling:** one adjustment, then a cooldown.
- **Scheduled** scaling (by time) is also available.

Policies always stay within min and max. This week's lab does not require you to configure scaling policies; know what they are for.

## 5. How the ALB and ASG work together

When you attach a **target group** to an ASG (you attach the target group, not the load balancer itself, for an ALB), instances the ASG launches are registered automatically, and instances it terminates are deregistered. Turning on the ELB health check type is a separate setting.

```text
 ASG (min 2, desired 2, max 4; subnets in AZ-a and AZ-b; launch template v1)
   |   registers / deregisters instances automatically
   v
 target group  <---- health checks from the ALB
   ^
   |  forward
 ALB listener
```

## 6. Multi-AZ recovery: what happens when one instance dies

Assume two instances, one per AZ, behind an ALB, with ELB health checks on in the ASG. At time 0 the instance in AZ-a is terminated.

A reasonable order of events (each step is real; exact timings vary):

1. **Detect.** The ALB's health checks start failing for that target, and the ASG learns from EC2 that the instance is no longer running. The docs list targets in a stopped or terminated state as `unused`.
2. **Stop sending traffic.** The ALB sends requests only to healthy targets. After the unhealthy threshold of consecutive failures, a hung target is out of rotation. With defaults that is up to **2 failures × 30 s = 60 s** for an instance that is up but broken; a terminated instance may be noticed faster [Unverified exact timing; measure it in the lab].
3. **Serve from the survivor.** The instance in AZ-b takes all traffic. From the user's point of view *service* has recovered once requests succeed again.
4. **Launch a replacement.** The ASG launches a new instance from the launch template. Launch and boot take on the order of tens of seconds to a couple of minutes (**illustrative**; depends on AMI and user data).
5. **Register and warm up.** The new instance is registered with the target group and starts in the `initial` state.
6. **Become healthy.** With defaults the target needs **5 consecutive passes at 30 s intervals**, which is about **150 s**.
7. **Take traffic.** Capacity is back to two.

An **illustrative estimate** using documented defaults (not measured; no AWS account was used to write this):

```text
service recovery  (users see 200s again):   from ~ a few seconds up to ~60 s
capacity recovery (2 healthy targets again): ~ launch+boot (say 60 s) + 150 s = ~3.5 min
```

Two lessons:

- **"Recovered" has at least two meanings.** Service recovery is when requests succeed; capacity recovery is when you are back to full redundancy. Say which one you measured. The lab's pass criterion says "traffic recovers <3 min", so write down your definition before you start.
- **Health check settings are your recovery time.** A healthy threshold of 5 with a 30 s interval alone costs 150 s. Lowering the interval and threshold (within the ranges above) shortens the second half, at the cost of reacting faster to short blips. Make the trade-off consciously. Do not just copy numbers.

## 7. Measuring recovery time

You cannot claim a recovery time without evidence. A measurement has a clear start, a clear end, and a record.

### 7.1 Define events

Write these down first:

- **T0**: the moment you terminate the instance (record the exact time in UTC).
- **T_first_fail**: the first failing probe after T0.
- **T_service**: the first successful probe after the last failure.
- **T_capacity**: when the healthy host count is back to its target.
- **Peak 5xx**: the maximum number of 5xx responses in a minute during the event.

### 7.2 A probe loop

Run this from your laptop in a second terminal, started *before* T0. It prints one line per second: the UTC time and the HTTP status (`000` means no connection). It is **tested locally** against a toy server that returns 503 for about seven seconds:

```bash
#!/usr/bin/env bash
# Print one line per second: UTC time, HTTP status (000 = no connection)
for i in $(seq 1 16); do
  code=$(curl -s -o /dev/null -m 2 -w '%{http_code}' http://127.0.0.1:8766/)
  echo "$(date -u +%H:%M:%S) $code"
  sleep 1
done
```

Observed output (trimmed; the toy server was down from the 4th to the 11th second):

```text
03:45:39 200
03:45:42 200
03:45:43 503
...
03:45:50 503
03:45:51 200
03:45:55 200
```

Compute the interval from the log:

```text
first failure: 03:45:43   first success after: 03:45:51   => about 8 s of errors
```

What to notice: the log is per-second evidence you produced yourself, so nobody can argue about when it started. Against a real ALB, replace the URL with the ALB DNS name, add `-w` fields if you want latency, and run it for longer than your expected recovery time (the pass criterion is under three minutes, so at least five).

### 7.3 Ask AWS what happened (illustrative; needs a real AWS account)

Cross-check your timeline with the services' own records:

```bash
# Target health and reason codes
aws elbv2 describe-target-health --target-group-arn <TARGET_GROUP_ARN>

# What the ASG did, with start and end times
aws autoscaling describe-scaling-activities --auto-scaling-group-name <ASG_NAME>
```

`describe-target-health` is the command named in the AWS docs for reading target status and reason codes (`Target.ResponseCodeMismatch` and so on).

### 7.4 Metrics, with their limits

The ALB publishes CloudWatch metrics in the `AWS/ApplicationELB` namespace. Useful ones, with the docs' definitions:

| Metric | What it counts |
|---|---|
| `HealthyHostCount` / `UnHealthyHostCount` | Targets considered healthy / unhealthy (per target group) |
| `HTTPCode_Target_5XX_Count` | 5xx responses **generated by your targets** |
| `HTTPCode_ELB_5XX_Count` | 5xx responses **generated by the load balancer** (such as 502, 503, 504), not including target responses |
| `RequestCount` | Requests where the node could choose a target |
| `TargetResponseTime` | Seconds from request leaving the ALB until the target starts answering |

Limits to remember: ELB reports metrics in **60-second intervals**, and only when requests are flowing; ALB metrics **exclude health-check requests**. So CloudWatch cannot show a four-second outage precisely; your probe loop can. Record the 5xx rate for the event by summing both 5xx metrics for the minute(s) around T0. Which of the two spikes tells you something: target 5xx means your app answered with errors; ELB 5xx (especially 502 or 503) usually means the ALB could not get a good answer from a target or had none to choose.

An example read command from the AWS docs pattern (**illustrative**; replace the dimension values with yours):

```bash
aws cloudwatch get-metric-statistics --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_ELB_5XX_Count --statistics Sum --period 60 \
  --dimensions Name=LoadBalancer,Value=app/<name>/<id> \
  --start-time <ISO8601> --end-time <ISO8601>
```

## 8. Cost and teardown

**An ALB bills for every hour it exists, plus a usage charge.** The AWS pricing page says you pay for each hour the load balancer runs (each partial hour is billed as a full hour) plus Load Balancer Capacity Units (LCUs) for usage. Look up current prices yourself; they change. The EC2 instances in your ASG also bill while running. A forgotten lab stack costs money every hour and it is *your* reputation, not the cloud's, that pays when a customer's bill arrives.

Teardown checklist (**illustrative** order; check the console as you go):

1. Set the ASG's desired and minimum to 0, or delete the ASG. Deleting the ASG terminates its instances.
2. Delete the ALB (this removes its listeners).
3. Delete the target group.
4. Delete the launch template if it is only for this lab.
5. Confirm in the console or CLI that no load balancers, target groups or instances remain with your tags.

Leave a note in your lab log of the time you deleted the ALB. If you used Terraform for any of it, `terraform destroy` followed by a check outside Terraform is the safe path (W02-T09).

## Common mistakes and how to avoid them
- **Health path that needs login or redirects.** The check fails and every target looks dead. Test the path with `curl -i` from inside the VPC first.
- **Health check that depends on the database.** One dependency blip empties the fleet (section 3.3).
- **Grace period shorter than start time.** Instances are terminated while still booting.
- **Only EC2 health checks.** A crashed app on a running instance is never replaced.
- **Security group too narrow or too wide.** Targets must accept the ALB's security group; do not open the app port to 0.0.0.0/0.
- **A subnet in an AZ with no targets.** The ALB may return 503 for requests entering that AZ.
- **Measuring recovery by feel.** Use a probe loop and write down your definition of "recovered".
- **Leaving the ALB running.** It bills every hour.
- **Treating the 3-minute target as a property of AWS.** It is a property of your settings. Show your arithmetic.

## Try it yourself
1. **Health arithmetic.** With interval 10 s, timeout 5 s, healthy threshold 2 and unhealthy threshold 2, how long until a new target takes traffic, and how long until a dead one leaves rotation? A good answer: about 20 s to join (2 × 10), up to about 20 s to leave, plus launch time for the replacement; and you name one downside of such aggressive settings (more sensitivity to short blips).
2. **Write the endpoint.** Run the health server from section 3.2 and show with `curl -i` that readiness is 503 until the flag exists. A good answer shows the three status codes in order.
3. **Probe a flaky thing.** Using the probe loop from section 7.2 against any local server you can stop and start, record first failure and first success and compute the gap. A good answer is a three-line log excerpt plus the computed number.
4. **Design the trade-off.** Your app takes 75 seconds to start and its database sometimes restarts for 30 seconds. Choose a grace period, a health path (liveness-like or database-checking) and whether to enable ELB health checks in the ASG. A good answer sets grace above 75 s, uses a shallow readiness path, enables ELB checks, and explains why.
5. **Teardown plan.** Write the teardown order for an ALB, an ASG and a target group, and one command or console check that proves nothing is left. A good answer deletes the ASG (instances) before or with the ALB and verifies by listing resources with your tag.

## Self-check
1. What are the four ELB types, and which one reads HTTP requests?
2. Name the parts between a client and an instance in an ALB setup.
3. What do min, desired and max mean?
4. What is the difference between the EC2 and ELB health check types in an ASG?
5. Why is a health check that queries the database risky?
6. What is the health check grace period and what are its console and CLI defaults?
7. With default health check settings, how long does a new target need to become healthy?
8. Why can your probe loop and CloudWatch disagree about how long an outage lasted?

<details>
<summary>Answers</summary>

1. Application, Network, Gateway and Classic. The ALB works on HTTP/HTTPS (layer 7).
2. Listener, rule(s), target group (holding the health check), target.
3. Min is the lower bound, max the upper bound, desired is how many instances the group is trying to run now; policies move desired inside the bounds.
4. EC2 checks replace instances that are not running or fail EC2 status checks; ELB checks (when turned on) also replace instances the load balancer reports unhealthy, such as a crashed or erroring app.
5. A shared dependency failing makes every target unhealthy at once; with ELB health checks acted on by the ASG, the whole fleet can be replaced, and the ALB fails open anyway.
6. The time the ASG waits after an instance enters service before it acts on health. Default 300 s in the console, 0 s from the CLI or SDK.
7. Five consecutive passes at a 30 s interval, about 150 s.
8. CloudWatch ALB metrics arrive in 60 s intervals, only when requests flow, and exclude health-check traffic; a per-second probe sees the outage directly.
</details>

## Glossary
- **Load balancer:** a service that spreads requests over healthy targets behind one address.
- **ALB:** Application Load Balancer, HTTP/HTTPS at layer 7.
- **Listener:** protocol and port the load balancer listens on.
- **Rule:** conditions and actions on a listener, checked by priority.
- **Target group:** a set of targets plus health check settings.
- **Target:** an instance, IP address or Lambda function receiving requests.
- **Health check:** a periodic probe deciding whether a target gets traffic.
- **Fail-open:** sending traffic to all targets when all are unhealthy.
- **ASG:** Auto Scaling group.
- **Launch template:** a versioned description of how to launch an instance.
- **Desired capacity:** how many instances the ASG tries to run now.
- **Grace period:** time after launch before health checks can trigger replacement.
- **Liveness / readiness:** "is the process alive?" / "should it receive traffic now?"
- **AZ:** Availability Zone.
- **LCU:** Load Balancer Capacity Unit, the usage-based billing unit of ELB.

## Further reading
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html : ALB components and the multi-AZ idea, from AWS.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html : listeners, protocols, HTTPS requirement.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html : every health check setting, default and reason code.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html : deregistration delay, cross-zone behaviour, empty-subnet warning.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-cloudwatch-metrics.html : the metrics named in this chapter.
- https://aws.amazon.com/elasticloadbalancing/pricing/ : how ELB is billed (check current prices here).
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html : what an ASG is and how it replaces instances.
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/launch-templates.html : launch templates and versions.
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-health-checks.html : health check sources.
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-check-grace-period.html : grace period defaults.
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html : dynamic scaling policy types.
- https://docs.aws.amazon.com/autoscaling/ec2/userguide/attach-load-balancer-asg.html : attaching a target group and turning on ELB health checks.

## How this connects to your lab
In `W2-L11` (2.5 h) you build a two-AZ ALB with an ASG behind it, terminate an instance and measure how long traffic takes to recover. The plan's pass criteria are: traffic recovers in under 3 minutes; health checks are correct; and the 5xx rate during the event is recorded. This chapter gives you the vocabulary, the arithmetic for estimating recovery from your own settings, and a measuring method. It does not tell you which settings to choose; that is your design decision, and you will need to explain it. Before you terminate anything, write down your definition of "recovered" and start your probe. Finish by deleting the ALB, ASG and target group, because the ALB bills every hour.
