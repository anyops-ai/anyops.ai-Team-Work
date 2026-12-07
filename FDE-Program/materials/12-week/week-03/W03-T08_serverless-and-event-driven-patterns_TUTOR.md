# W03-T08 · Serverless and event-driven patterns — TUTOR GUIDE
> Week 3 · Thu 09:00–10:30 (instruction), then lab 10:30–12:00 · 3 h total (1.5 h instruction / 1.5 h lab) · Domain D2 (Cloud and DevOps) · Block CLD
> Learner companion: W03-T08_serverless-and-event-driven-patterns_LEARNER.md

## 1. Outcomes (by the end a learner can…)

- Explain the Lambda execution model (Init, Invoke, reuse, statelessness), cold starts, concurrency, and how memory and timeout interact with cost and queue settings.
- Choose between a function URL and API Gateway for an HTTP entry point, and say what each gives up.
- Explain SQS standard versus FIFO, at-least-once delivery, visibility timeout, dead-letter queues and redrive.
- Write an idempotent queue handler that treats duplicates as success and reports poison messages as partial batch failures.
- Say when not to use serverless and outline the cost model without quoting stale prices.

## 2. Place in the program

- **Builds on:** W01-T06 (Lambda and function URLs first met), W02-T01 and W02-T08 (retries, idempotency, bounded concurrency), W02-T05 (roles), W03-T01 (unique constraints as the idempotency tool), W03-T05 (execution roles and `PassRole`), W03-T06 (idempotency keys, one error model).
- **Feeds:** `W3-L8` straight after the session, later integration work with webhooks and queues, and Week 4 prototype design where a queue may sit between a customer system and the service.
- **Kestrel link:** drivers and carriers produce bursty events (delivery exceptions, parcel scans). A queue in the middle absorbs bursts and lets the database drain at its own pace. The exception tracker itself stays on ECS (steady working-hours load); Lambda is for the spiky, event-shaped edges.
- **Different example from the lab.** The lab imports a 1,000-row spreadsheet. The chapter and your demos use parcel-scan events so that learners must transfer the pattern.

## 3. Teaching outline

### 3.1 Lambda execution model and cold starts (about 15 min)
**Overview.** Functions run in reusable sandboxes: Init, Invoke, freeze and thaw. Statelessness is a rule, not a preference. Cold starts are real but usually small and often irrelevant for queue work.
**Key points**
- Code outside the handler runs once per environment; client and connection reuse; `/tmp` persists in an environment but is not durable.
- One request per environment at a time; Lambda ends environments every few hours.
- Cold start composition and mitigations (smaller packages, lazy imports, provisioned concurrency which costs extra, SnapStart for some runtimes).
- Read the `REPORT` log line before optimising.
**Teaching cue.** Show the init versus handler skeleton; ask "where would you create the database connection and why is a global request cache dangerous?"
**Check.** "Two events arrive at once. How many execution environments run, and what does the second one pay?"

### 3.2 Concurrency, memory and timeouts (about 15 min)
**Overview.** Concurrency equals rate times duration. Reserved concurrency guarantees and caps; provisioned concurrency pre-warms and costs extra. Memory sets CPU. Timeouts across layers must be ordered.
**Key points**
- Do the table (100/s at 1 s, 5,000/s at 0.2 s); account default 1,000; 10 x concurrency requests-per-second rule; 1,000 new environments per 10 s per function.
- Reserved concurrency as a database protection and as an off-switch (zero).
- Memory 128 to 10,240 MB; 1,769 MB is about one vCPU; GB-seconds example where doubling memory halves duration at equal cost.
- Verify the timeout limit live on the quotas page: the page read for this guide said 1,800 s; many sources still say 900 s.
**Teaching cue.** Open the quotas page in class and read three limits aloud so learners practise checking instead of remembering.
**Check.** "Your function averages 400 ms at 750 requests per second. What concurrency?" (300.)

### 3.3 HTTP entry points (about 10 min)
**Overview.** Function URL (simple, public internet only, auth AWS_IAM or NONE, throttle via reserved concurrency) versus API Gateway (HTTP API cheap and minimal; REST API for keys, per-client throttling, validation, WAF, private endpoints).
**Key points**
- A public endpoint with auth `NONE` needs authentication in code (for example a signature check).
- Reply fast (accept, enqueue, `202`) so the caller's timeout stops being your problem.
**Teaching cue.** Three scenarios on the board (carrier webhook, partner API with per-partner limits, internal-only service); learners pick and justify.
**Check.** "Which of the three scenarios cannot use a function URL, and why?" (Internal-only: function URLs are public-internet only.)

### 3.4 SQS, delivery semantics and visibility timeout (about 20 min)
**Overview.** Queues decouple producer from consumer. Standard is at-least-once and best-effort ordered; FIFO orders within a group and costs throughput. Visibility timeout hides a received message until deleted or expired.
**Key points**
- Why duplicates happen: crash before delete, visibility timeout shorter than the work, producer double-send.
- Timeline diagram (receive, work, delete or expire, redeliver).
- Visibility timeout at least function timeout; the Lambda documentation recommends at least six times (plus batch window); Lambda does not re-check this when the function timeout is later raised.
- Retention default 4 days, max 14; message size 1 MiB.
- FIFO: message group ID, per-group order only; a DLQ on FIFO can break order.
**Teaching cue.** Draw the receive/crash/redeliver timeline and walk a message through it with a learner playing the queue.
**Check.** "Why can a correct consumer still see the same message twice?"

### 3.5 Lambda with SQS, DLQs, partial batches (about 15 min)
**Overview.** Event source mapping polls and invokes synchronously with batches. A thrown error fails the whole batch; partial batch responses fail only the listed IDs. DLQ with `maxReceiveCount` at least 5 for Lambda; DLQ retention longer than the source; alarm on the DLQ; redrive after fixing.
**Key points**
- Batch size and window; maximum concurrency on the mapping caps parallelism.
- `ReportBatchItemFailures` and the `batchItemFailures` shape; rules for empty, invalid and nonexistent identifiers; FIFO stop-at-first-failure.
- Poison message versus transient failure.
**Teaching cue.** Walk the 3-record batch (original, duplicate, malformed) through the handler on screen; ask what each record returns before running it.
**Check.** "What happens to the good messages if the handler throws on the bad one?"

### 3.6 Idempotent handlers (about 10 min)
**Overview.** Make the effect idempotent: natural keys and upserts, or a processed-ID table in the same transaction under a unique constraint. A recognised duplicate is success.
**Key points**
- Identify "same" by a business event ID, not the SQS message ID.
- Marker and effect in one transaction.
- Downstream side effects need their own idempotency key.
**Teaching cue.** Run the SQLite handler from the chapter live (it is a plain function); then ask what breaks if the marker insert and the real insert are in separate transactions.
**Check.** "Why is an `UPDATE ... SET n = n + 1` not safe per message?"

### 3.7 Fan-out, EventBridge, S3 notifications (about 10 min)
**Overview.** SNS topic to several SQS queues gives independent consumers with their own retries and DLQs. EventBridge routes by event content (bus), connects one source to one target (pipe), and schedules. S3 notifications are at-least-once, can be delayed, cannot target FIFO queues directly, and can loop.
**Key points**
- When to use SNS versus a plain queue versus EventBridge.
- S3 to SQS to Lambda for buffering and control; S3 to Lambda directly for simplicity.
- The trigger loop hazard.
**Teaching cue.** Sketch fan-out for the parcel-scan webhook (billing, analytics, alerts).
**Check.** "What can make an S3-triggered function run forever and cost money?" (Writing into the triggering bucket without a prefix filter.)

### 3.8 When not to use serverless, and cost in outline (about 10 min)
**Overview.** Serverless suits short, stateless, spiky, event-shaped work. It struggles with long jobs, steady high load, tight latency, heavy connection state, big dependencies and painful local debugging. Cost is requests plus GB-seconds plus extras; other services around it cost too.
**Key points**
- Break-even reasoning with symbols; do the arithmetic with current prices from the pricing page, never from memory.
- The hybrid answer: ECS main service plus a queue and function at the edge.
- Log volume and NAT gateway cost surprises.
**Teaching cue.** Table of six workloads; learners vote Lambda or container, then justify.
**Check.** "A report API serves 200 requests per second all day. What would you compute before choosing Lambda?"

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (copied from the plan) |
|---|---|---|---|
| `W3-L8` Event-driven mini-pipeline | 1.5 | S3 upload -> SQS -> Lambda -> database import of a spreadsheet export | Re-delivered message does not duplicate rows; poison message lands in a DLQ; end-to-end import of 1,000 rows |

Plan teaching note: "1,000-row spreadsheet import; a poison message must land in the DLQ". **Instructor only:** do not demonstrate the spreadsheet import; use parcel scans in demos. Keep fix hints at the level of "which mechanism gives you this property".

## 5. Common misconceptions and stall points

- **"Exactly once."** Standard queues are at least once and S3 notifications are at least once. FIFO deduplication covers duplicate sends in a window, not every re-processing path.
- **Duplicate treated as an error.** It loops to the DLQ. Say: recognised duplicate means success.
- **Throw to signal one bad record.** Whole batch retries. Use per-record catch and `batchItemFailures`.
- **Visibility timeout equal to or below function timeout.** Creates duplicates by configuration.
- **`maxReceiveCount` of 1.** Good messages go to the DLQ after one hiccup.
- **DLQ never checked.** Alarm and an owner.
- **Marker and write in separate transactions.** A crash between them loses or doubles work.
- **Remembered limits.** Timeout, batch and scaling figures change; open the docs.
- **"Serverless is always cheaper."** Steady load often favours containers.
- **S3 trigger loop** in the lab if the function writes to the same bucket. Stall point to watch in W3-L8.
- Cross-link to the plan's stall point 1 (Terraform "already exists" after manual build): if learners build queues by hand and then Terraform them, remind them to destroy and re-create.

## 6. Checks for understanding

1. Phases of the execution environment lifecycle? *Init, Invoke, Shutdown; code outside the handler runs in Init.*
2. Concurrency for 300 requests per second at 0.2 s? *60.*
3. Reserved versus provisioned concurrency? *Reserved: guarantee and cap, free. Provisioned: pre-warmed environments, extra cost.*
4. Recommended visibility timeout for a 30-second function with no batch window? *At least 180 seconds (six times).*
5. What does `maxReceiveCount` do? *Number of receives before SQS moves the message to the DLQ; at least 5 recommended for Lambda.*
6. Name two ways to make a queue handler idempotent. *Natural-key upsert; processed-ID table with unique constraint in the same transaction; conditional writes.*

## 7. Facilitation notes

- **Format.** Instruction mostly live demo with prediction questions; lab in pairs (one builds the infrastructure, one writes and tests the handler as a plain function, swap at 45 minutes).
- **Escalation ladder.** 0 min: read the CloudWatch log line for the function and the queue's message counts (messages visible, in flight). 10 min: ask a neighbour; check the visibility timeout against the function timeout. 25 min: floating instructor checks the event source mapping settings, execution role and redrive policy. 40 min: instructor works the failing component with the learner, then the learner repeats on the next.
- **Pre-stage.** Verify current quotas (timeout, concurrency) on the day; a low account concurrency on new accounts can throttle a 1,000-row import (the Lambda page notes new accounts have reduced quotas); confirm learners can create queues, DLQs, functions and event source mappings with their lab role; confirm the S3 prefix filter and a separate output location to avoid trigger loops.
- **Hazards.** S3 trigger loops; high log volume; `terraform destroy` leaving Lambda log groups behind; secrets in environment variables. Public function URLs with auth `NONE` must not be left running.
- **Cost.** Lambda, SQS and SNS are cheap when idle; the lab's risk is a loop. Set reserved concurrency low on experimental functions; confirm the billing alarm from Week 1; avoid putting functions in a VPC unless they must reach private resources (NAT gateways cost money every hour).
- **Tone.** Duplicates and DLQ messages are normal operations, not failures; keep blameless language.

## 8. Sources

Opened while writing (URLs actually fetched):
- https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html
- https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html
- https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html
- https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html
- https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html
- https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html
- https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html
- https://aws.amazon.com/lambda/pricing/

[Unverified]: API Gateway integration timeout (commonly 29 s, not on the page read); asynchronous Lambda retry behaviour; SNS filter policy details and queue access policy requirement (the SNS common-scenarios page returned only a title); FIFO deduplication interval length; the `start-message-move-task` CLI name and the DLQ alarm metric name; SQS queue attribute names in the CLI example; S3 key URL-encoding; Lambda pricing page did not state on-demand duration granularity or Init billing for on-demand functions; RDS Proxy mentioned only as an option to read about.
`tested locally`: the SQLite idempotent handler (Python 3.10) and its three-record run. Lambda, SQS, SNS and S3 examples are `illustrative` (no AWS account used).
