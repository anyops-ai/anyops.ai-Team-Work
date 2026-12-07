# Serverless and event-driven patterns

> Week 3 · Topic W03-T08 · Read before Thursday 09:00 and again before the event-driven lab (10:30) · About 60 min to read

## What you will learn

- How AWS Lambda runs your code: the execution environment, cold starts, concurrency, memory, timeouts and the limits that shape designs.
- How to expose a function over HTTP (API Gateway versus a function URL) and what each costs you in features and control.
- How Amazon SQS queues work: standard versus FIFO, at-least-once delivery, visibility timeout, dead-letter queues (DLQs) and redrive.
- Why every message handler must be idempotent, and a pattern for doing it safely.
- How SNS fan-out, EventBridge and S3 event notifications fit together, at concept level.
- When serverless is the wrong choice, and how to think about its cost model in outline.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's carriers send a "parcel scanned" webhook every time a package changes hands, thousands per hour on Mondays and almost none on Sunday night. The first design was a small web app that wrote each webhook straight into the database. During a carrier outage-recovery burst the database fell behind, the web app timed out, the carrier retried everything, and the same scan was recorded three times. An FDE who knows event-driven patterns reaches for a queue in the middle: accept the webhook quickly, put it on a queue, let a worker process it at a speed the database can take, retry failures, and park the messages that cannot be processed so a human can look at them. They also know the cost of the idea: queues deliver messages at least once, so duplicates are normal, and a worker that is not idempotent will double-count. Knowing the pattern, and when a simple always-on service would have been the better answer, is the difference between a design that survives Monday and one that wakes you on Sunday.

## Before you start

- Lambda and function URLs from Week 1: `W01-T06_aws-core-model-and-first-steps_LEARNER.md`.
- Idempotency keys and retries: `W02-T01_http-clients-and-resilience_LEARNER.md` and `W02-T08_bounded-concurrency-and-checkpointing_LEARNER.md`.
- IAM roles and least privilege: `W02-T05_ec2-s3-and-iam-roles-sts_LEARNER.md` and `W03-T05_iam-least-privilege-in-practice_LEARNER.md` (a Lambda has an **execution role**; scope it).
- SQL constraints: `W03-T01_sql-and-data-modelling_LEARNER.md` (a unique constraint is how you make a database write idempotent).
- Retry and API behaviour: `W03-T06_api-design-and-http-tls-dns-debugging_LEARNER.md`.

The example domain in this chapter is **parcel scan events** from carriers, deliberately different from the spreadsheet import you build in the lab. Anything that needs a real AWS account is `illustrative`; Python logic I ran on a laptop is `tested locally`. Limits are quoted from the AWS documentation pages I opened on the day of writing; AWS changes limits, so re-check the linked pages before you depend on a number.

## 1. The Lambda execution model

A **Lambda function** is code plus configuration (runtime, memory, timeout, execution role). You do not run servers; Lambda runs your code **in response to an event** and bills you for the time it runs.

Vocabulary:

- **Event**: a JSON document that describes what happened (an HTTP request, a batch of queue messages, an S3 notification).
- **Handler**: the function Lambda calls with the event (and a context object). In Python: `def handler(event, context):`.
- **Execution environment**: an isolated sandbox (a small virtual machine-like environment) that Lambda creates to run your code. It has the memory you configured, a `/tmp` scratch directory, and your code loaded.

### The lifecycle

The AWS documentation describes three phases for an execution environment:

```text
 Init      start the runtime, load your code, run code OUTSIDE the handler (imports, clients)   once per environment
 Invoke    call the handler with an event, limited by the function timeout                       once per event
 Shutdown  Lambda ends the environment                                                           eventually
```

After an invocation Lambda **freezes** the environment and keeps it for a while. If another event arrives, Lambda **thaws and reuses** it. Consequences, quoted from the documentation in substance:

- Objects declared outside the handler stay initialised, so you can create a database connection or an SDK client once and reuse it.
- `/tmp` keeps its content between invocations in the same environment (512 MB to 10,240 MB, configurable), so it works as a small cache.
- Lambda terminates environments every few hours for maintenance, so never assume an environment lives forever.
- An environment handles **one request at a time**. Two simultaneous events need two environments.

So code that keeps state in a global variable "works" until it runs in a second environment or a fresh one, and then behaves differently. **Treat functions as stateless: anything that must survive goes to a database, S3 or a queue.**

```python
# illustrative skeleton: what runs where
import json, os
import boto3                                  # Init: runs once per environment

s3 = boto3.client("s3")                       # Init: created once, reused on warm invocations
TABLE = os.environ["TABLE_NAME"]              # config from environment variables, not hard-coded

def handler(event, context):                  # Invoke: runs for every event
    body = json.loads(event["body"])
    # do the work; do NOT keep per-request data in globals
    return {"statusCode": 202, "body": json.dumps({"accepted": True})}
```

Keep the handler thin: parse the event, call a plain function that does the real work, return. That plain function can be unit-tested on your laptop with no AWS involved, which is how you avoid the main pain of serverless development (section 11).

### How a function is invoked

There are three families of invocation; know which one your trigger uses, because retry behaviour differs.

| Style | Who calls | Who waits | Examples |
|---|---|---|---|
| Synchronous | The caller (API Gateway, function URL, SDK) | The caller waits for the result | HTTP request, `Invoke` with a response |
| Asynchronous | Lambda queues the event internally | Nobody waits | S3 notifications to Lambda, SNS to Lambda |
| Event source mapping | Lambda **polls** a source and invokes your function | Lambda | SQS, Kinesis, DynamoDB streams |

For SQS, the documentation states that Lambda polls the queue and invokes your function **synchronously** with a batch of messages, then deletes the messages if the function succeeds. That is why SQS retry behaviour is controlled by the queue's settings (section 5), not by Lambda's asynchronous retry rules. [Unverified: asynchronous invocation retry counts and Lambda's own failure destinations were not opened; read the Lambda asynchronous invocation page before relying on them.]

## 2. Cold starts

A **cold start** happens when Lambda has no ready environment and must create one: download the code, start the environment, run your Init code, then run the handler. The documentation says cold starts typically occur in under 1 percent of invocations, take from under 100 ms to over 1 second, and are more common in development and test functions because they are invoked less often. You are charged for this init time, and it adds to latency.

What affects it: package size and dependencies, how much work your Init code does (importing big libraries, creating many clients, loading models), and runtime choice. Ways to reduce it, with trade-offs:

- Import only what you need; keep the deployment package small; lazy-load rarely used libraries inside the code path that needs them.
- **Provisioned concurrency**: pre-initialises a number of environments so invocations meet a warm one. It is described as the recommended way to get predictable start times, and it **costs extra** (you pay for the configured concurrency while it is enabled).
- **SnapStart**: caches a snapshot of an initialised environment for faster start; the page I read describes it for Java runtimes and says it cannot be used together with provisioned concurrency on the same version. Check which runtimes are supported today.

Practical advice: **measure before optimising.** Look at the `REPORT` line in the function's CloudWatch Logs; it prints `Duration`, `Billed Duration`, `Memory Size`, `Max Memory Used` and, for cold starts, `Init Duration`. If most of your traffic is background queue processing, a 300 ms cold start is irrelevant. If it is a user clicking a button, it matters.

## 3. Concurrency

**Concurrency** is the number of requests being handled at the same moment. The documentation gives the formula:

```text
Concurrency = (average requests per second) x (average request duration in seconds)
```

Worked examples (arithmetic from the documentation's style):

| Requests/s | Average duration | Concurrency |
|---|---|---|
| 100 | 1 s | 100 |
| 100 | 0.5 s | 50 |
| 200 | 0.25 s | 50 |
| 5,000 | 0.2 s | 1,000 |

Why you care:

1. **Account limit.** By default an account has a total concurrency limit of **1,000** concurrent executions per Region, shared by all functions, and you can request an increase. New accounts can start with lower values that AWS raises with usage.
2. **Requests-per-second limit.** The documentation says the request rate limit is 10 times the concurrency limit, so a very fast function (say 20 ms) can hit the requests-per-second cap before the concurrency cap.
3. **Scaling rate.** For each function, Lambda can add 1,000 execution environments every 10 seconds. A sudden spike larger than that is throttled while Lambda catches up.
4. **Throttling.** When the limit is reached, further invocations are throttled; for HTTP callers that appears as `429`.

Two controls:

- **Reserved concurrency** for a function is both a guarantee and a cap: no other function can use that slice, and the function cannot exceed it. It costs nothing. A cap is a feature: it protects a downstream database from being flooded by a burst of parallel invocations. Setting it to zero effectively disables the function, which is a handy emergency off-switch.
- **Provisioned concurrency**: pre-warmed environments; costs extra (section 2).

### Concurrency protects (or crushes) the database

A scenario: your function opens a database connection when it initialises. A burst makes Lambda run 800 environments at once, so you open 800 connections, and a small database that allows 100 connections falls over. Solutions include capping concurrency (reserved concurrency, or the maximum concurrency setting on an SQS event source mapping), reusing connections across invocations by creating them in Init code, and putting a connection pooler in front (for RDS, the RDS Proxy service exists for this; read its docs before choosing it). The queue in the middle helps because it lets you choose how fast the consumers drain it.

## 4. Timeouts, memory and sizing

Settings you choose per function (limits from the Lambda quotas page I opened):

- **Memory**: 128 MB to 10,240 MB in 1 MB steps. **CPU is allocated in proportion to memory**; at 1,769 MB a function has the equivalent of one vCPU. So giving a CPU-bound function more memory often makes it faster.
- **Timeout**: the page I opened lists a maximum of **1,800 seconds (30 minutes)** per invocation. Older documentation and many tutorials say 900 seconds (15 minutes). Treat any remembered limit with suspicion and read the current quotas page. Whatever the maximum, you should set the timeout to just above what your function normally needs, so a hung call fails quickly.
- **Payload**: 6 MB request and response for synchronous invocation; 1 MB for asynchronous invocation. Large data goes through S3, with the event carrying only a reference.
- **`/tmp` storage**: 512 MB to 10,240 MB.
- **Deployment package**: 50 MB zipped when uploaded directly, 250 MB unzipped including layers, or a container image up to 10 GB.
- **Environment variables**: 4 KB in total, so do not store large config or secrets there (use Secrets Manager or Parameter Store; see W01-T09).

Memory and cost: you pay for duration multiplied by the memory you configure, expressed in GB-seconds. Worked example (units only, no prices): a function at 512 MB running for 200 ms uses `0.5 GB x 0.2 s = 0.1 GB-s`. If doubling memory to 1,024 MB halves the duration to 100 ms, the GB-seconds are the same (`1.0 x 0.1 = 0.1`) but the user waits half as long. So test two or three memory sizes; the cheapest setting is often not the smallest.

**Timeouts across layers must be ordered.** The timeout of each layer must be longer than the layer it waits on, and queue settings must fit the function:

```text
HTTP caller timeout  >  API/gateway timeout  >  function timeout  >  downstream call timeouts
SQS visibility timeout  >=  function timeout   (the documentation recommends at least 6x, section 5)
```

If a function's timeout is longer than the queue's visibility timeout, the message becomes visible again while the first invocation is still working, and a second copy starts: a duplicate caused purely by configuration.

## 5. Exposing a function over HTTP

Two ways to give a function an HTTP endpoint.

**Function URL.** A dedicated HTTPS endpoint (`https://<url-id>.lambda-url.<region>.on.aws`) attached to a function (or an alias). The documentation says: auth type is `AWS_IAM` (callers must sign requests with AWS credentials) or `NONE` (anyone on the internet can call it); access control uses resource-based policies; CORS can be configured; you can throttle by setting reserved concurrency (the maximum request rate is 10 times the reserved concurrency; above it clients get `429`); and it is reachable **only over the public internet** (function URLs do not support AWS PrivateLink). Setting reserved concurrency to zero deactivates it. It is simple and free to add.

**Amazon API Gateway.** A managed API front door with two products. Per the AWS comparison page:

| Need | HTTP API | REST API |
|---|---|---|
| Lowest price, minimal features | yes | |
| API keys, per-client throttling and usage plans | no | yes |
| Request validation | no | yes |
| AWS WAF integration | no | yes |
| Private endpoints | no | yes |
| JWT authorizers, Lambda authorizers, IAM auth | yes | yes |
| Caching, canary releases | no | yes |

The page says to choose REST APIs when you need features such as API keys, per-client throttling, request validation, WAF integration or private endpoints, and HTTP APIs when you do not need them. API Gateway has an account-level throttle (the quotas page opened lists 10,000 requests per second per Region by default, adjustable) and an integration timeout [Unverified: the commonly cited 29-second integration timeout was not confirmed on the pages I opened; check the quotas page].

Choosing between them:

- A **webhook receiver or an internal tool** with a shared-secret signature check in the function: a function URL is enough, if you accept a public endpoint and do your own authentication in code.
- A **public API with consumers, keys and throttling per customer, a custom domain, a WAF**: API Gateway.
- A **private service** reachable only inside your VPC: neither is a good fit for a function URL; consider API Gateway private endpoints or an ALB in front of ECS instead.

Whichever you choose, return quickly. A webhook endpoint that accepts the message, puts it on a queue and replies `202` in 50 ms is far more robust than one that does all the work before replying, because the carrier's timeout is no longer your problem.

## 6. Queues with SQS

**Amazon SQS (Simple Queue Service)** is a managed message queue. Producers send messages, consumers receive and process them, then delete them. It decouples the two: the producer does not wait, and the consumer works at its own speed.

### Standard versus FIFO

| | Standard queue | FIFO queue |
|---|---|---|
| Delivery | **At least once** (a message may be delivered more than once) | Designed for **exactly-once processing**, with deduplication |
| Ordering | Best effort (may arrive out of order) | Strict order **within a message group** |
| Throughput | Very high, nearly unlimited API calls per second | Limited per partition (300 transactions per second per API action, or 3,000 messages per second with batching, without high-throughput mode); high-throughput mode allows more |
| Extra concepts | none | `MessageGroupId` (required), `MessageDeduplicationId`, a deduplication interval (commonly stated as 5 minutes) [Unverified: the figure is from memory; the FIFO page I opened mentions the interval but not its length] |

From the SQS documentation: standard queues ensure at-least-once delivery, but because of the distributed architecture more than one copy may be delivered, and messages may occasionally arrive out of order. For FIFO queues, messages with the same group ID are processed in strict sequence and, while one is in flight, later messages of that group are not delivered until it is deleted or its visibility timeout expires. **FIFO preserves order only within a group;** different groups proceed in parallel. For strict global order use one group (and accept one-at-a-time throughput).

Also useful: the default message retention is 4 days (minimum 60 seconds, maximum 14 days), the maximum message size is 1 MiB (1,048,576 bytes), and a batch of up to 10 messages per send or receive request.

**Choose standard unless you need ordering.** FIFO's ordering has costs: lower throughput, a stuck message blocks its group, and a DLQ on a FIFO queue can break the exact order (the SQS documentation says not to use a DLQ with a FIFO queue if you do not want to break order). You still need idempotent handlers either way: FIFO deduplication covers duplicate *sends* within its window, not every cause of re-processing.

### At-least-once delivery means duplicates happen

Why duplicates occur even with perfect code: a consumer receives a message, finishes the work, and crashes (or times out, or loses the network) before it deletes the message. SQS cannot know the work was done, so after the visibility timeout the message appears again and a consumer processes it a second time. Likewise, a producer that did not hear an acknowledgement may send twice.

### Visibility timeout

When a consumer receives a message, it stays in the queue but becomes **invisible** to other consumers for the **visibility timeout** (default 30 seconds, maximum 12 hours). If the consumer deletes the message in time, it is gone. If not, the message becomes visible again and is delivered again. A consumer can extend the timeout for one message with `ChangeMessageVisibility`, within an overall 12-hour limit counted from first receipt.

```text
t=0     consumer A receives message M          M invisible for 30 s
t=12    A finishes work, DELETES M              done, exactly one processing
        --- or ---
t=12    A crashes
t=30    visibility timeout expires              M visible again
t=31    consumer B receives M                   second attempt (a retry, or a duplicate if A had finished the work)
```

### Dead-letter queues and redrive

A **dead-letter queue (DLQ)** is an ordinary queue that you designate to receive messages that fail repeatedly. You set a **redrive policy** on the source queue with `maxReceiveCount`: the number of times a consumer may receive a message before SQS moves it to the DLQ. Facts from the documentation:

- The DLQ must be in the same account and Region as the source queue, and you create it first.
- For standard queues, a message's expiry is based on its **original enqueue time**, and that does not reset when it moves to the DLQ. So set the DLQ's retention period **longer** than the source queue's, or messages may expire before anyone looks.
- For Lambda consumers, AWS recommends setting `maxReceiveCount` on the source queue to **at least 5**, giving Lambda a few chances to retry before sending the message to the DLQ.
- **DLQ redrive** is the feature for moving messages from the DLQ back to the source queue (or another queue) once you have fixed the bug. [The CLI name for starting a move task, `start-message-move-task`, is from memory: [Unverified]; the console offers the same feature.]
- Create a CloudWatch alarm so someone is told when messages arrive in a DLQ; a DLQ nobody watches is a silent data loss. [The metric to alarm on, for example `ApproximateNumberOfMessagesVisible`, is from memory: [Unverified]; the SQS docs have a page on DLQ alarms.]

A **poison message** is one that can never succeed (malformed JSON, a reference to something that does not exist). Without a DLQ it would be retried until it expires, wasting capacity and blocking nothing else, but never getting resolved. With a DLQ it lands in a place where a human can read it, fix the cause, and redrive or discard it.

```text
 producer --> [ source queue ] --(Lambda polls, batch)--> function
                    |                                         |
                    | received 5 times (maxReceiveCount)      | success -> messages deleted
                    v                                         | error   -> messages reappear after visibility timeout
              [ dead-letter queue ] --> alarm --> human --> fix --> redrive
```

## 7. Lambda consuming SQS

You connect a queue to a function with an **event source mapping**. Lambda polls the queue and invokes your function with a batch. Details from the Lambda documentation:

- Each event contains a **batch** of messages. The default batch size is 10 messages for the event; for a standard queue the maximum is 10,000 (a batch size above 10 requires a batch window of at least 1 second); for FIFO it is 10 (or more with provisioned mode).
- The **batch window** (0 to 300 seconds) lets Lambda wait to collect more messages before invoking.
- If your function succeeds, Lambda deletes the whole batch. If it **throws an error, the whole batch** goes back to the queue after the visibility timeout (including messages that were processed). So you need to design for partial failure.
- **Set the queue's visibility timeout to at least six times the function timeout** (plus the batch window if you use one), says the documentation, to leave room for retries when the function is throttled. The function's timeout must be less than or equal to the queue's visibility timeout; Lambda checks this when you create or update the mapping, but **does not check it when you later change the function timeout**.
- **Scaling:** Lambda starts with 5 concurrent invocations for a standard queue and adds up to 300 more per minute up to 1,250 (figures as published on the page I read; check it). You can set **maximum concurrency** on the mapping to cap parallelism, which protects the database.
- If you set reserved concurrency on the function, the documentation suggests a minimum of 5 to reduce throttling errors.
- The execution role needs permission to read the queue; the AWS managed policy `AWSLambdaSQSQueueExecutionRole` covers the SQS permissions, plus `kms:Decrypt` if the queue is encrypted with a customer key.

### Partial batch responses

To avoid retrying good messages because one was bad, turn on `ReportBatchItemFailures` on the mapping and return the IDs of the failures. The response is:

```json
{ "batchItemFailures": [ { "itemIdentifier": "id2" }, { "itemIdentifier": "id4" } ] }
```

Messages not listed are treated as successes and deleted. Important rules from the documentation: if your function **throws** or times out, the whole batch is a failure (so catch exceptions per record); returning an empty list means complete success; an invalid response, or an `itemIdentifier` that is empty or does not exist, counts as complete failure; when you return `batchItemFailures` Lambda does not apply its backoff, whereas it still does for exceptions and timeouts; and for FIFO queues you should stop at the first failure and return that message and all the remaining ones, to preserve order.

CLI shapes (`illustrative`, need an account):

```bash
# turn on partial batch responses on an existing mapping (documented command)
aws lambda update-event-source-mapping --uuid <mapping-uuid> --function-response-types "ReportBatchItemFailures"

# create the redrive policy attribute when creating the source queue (attribute values are strings)
aws sqs create-queue --queue-name scans --attributes file://scans-attrs.json
# scans-attrs.json:
# { "VisibilityTimeout": "180",
#   "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:us-east-1:123456789012:scans-dlq\",\"maxReceiveCount\":\"5\"}" }
```

A visibility timeout of 180 s here follows the "at least six times" rule for a 30-second function timeout. The queue attribute names `VisibilityTimeout` and `RedrivePolicy` and the CLI syntax are from the SQS API as I remember it [Unverified: not opened].

## 8. Idempotent handlers

Idempotent here means: processing the same message twice has the same effect as processing it once. Lambda's SQS documentation says it directly: event source mappings process each event **at least once**, and duplicates can occur, so you should make your function code idempotent. The reasons are the ones above: crash after work and before delete, visibility timeout shorter than work, the producer sending twice, and redrive from a DLQ re-delivering messages that might partly have been processed.

Strategies, from best to least safe:

1. **Make the write naturally idempotent.** An upsert keyed by a business key (`INSERT ... ON CONFLICT DO NOTHING` in PostgreSQL), or "set status to DELIVERED" rather than "increment delivered count".
2. **Record processed event IDs** in the same transaction as the effect, using a unique constraint. If the insert of the ID fails because it exists, you already did this; skip.
3. **Conditional writes** at the destination (for example a DynamoDB condition expression); same idea with different tooling.
4. **Idempotency keys on downstream calls** (payment, email service) when the effect leaves your database.

What identifies "the same message"? Not the SQS `messageId` (a redelivery keeps it, but a producer that sends twice creates two different ones). Use an identifier from the **business event**: a carrier's `event_id`, a hash of stable fields, or a key the producer assigns.

A `tested locally` example (Python 3.10, standard library, SQLite standing in for the database). The handler processes a batch of SQS records, ignores duplicates, and reports a poison message as a partial batch failure:

```python
import json, sqlite3

db = sqlite3.connect(":memory:")          # stands in for a real database
db.execute("CREATE TABLE processed (event_id TEXT PRIMARY KEY)")
db.execute("CREATE TABLE scans (event_id TEXT, parcel TEXT, status TEXT)")

def apply_scan(body):
    ev = json.loads(body)                 # raises ValueError on a poison message
    with db:                              # one transaction: marker + effect together
        try:
            db.execute("INSERT INTO processed VALUES (?)", (ev["event_id"],))
        except sqlite3.IntegrityError:
            return "duplicate-ignored"    # already done: success, do nothing
        db.execute("INSERT INTO scans VALUES (?,?,?)", (ev["event_id"], ev["parcel"], ev["status"]))
    return "applied"

def handler(event, context=None):
    failures = []
    for rec in event["Records"]:
        try:
            print(rec["messageId"], apply_scan(rec["body"]))
        except Exception as e:
            print(rec["messageId"], "FAILED", type(e).__name__)
            failures.append({"itemIdentifier": rec["messageId"]})
    return {"batchItemFailures": failures}
```

Run with a batch of three records, where `m2` is a redelivered copy of `m1` and `m3` is not valid JSON, the output was:

```text
m1 applied
m2 duplicate-ignored
m3 FAILED JSONDecodeError
{'batchItemFailures': [{'itemIdentifier': 'm3'}]}
rows: 1
```

What to notice:

- The marker row and the real write share one transaction, so a crash between them cannot leave "marked done but not done".
- The duplicate is treated as **success** (so it is deleted), not as an error, otherwise it would loop until the DLQ.
- Only the poison message is reported as failed, so the good messages are not retried. After `maxReceiveCount` failed receives it would land in the DLQ.
- The handler is a plain function; you can test it without AWS.

Handling **permanent versus transient** failures: a malformed message will never succeed (retries are wasted but harmless, and the DLQ catches it). A database that is briefly down is transient: letting the message come back is exactly right. Log enough (message ID, event ID, error type) to tell them apart in the DLQ, but never log secrets or full personal data.

Your lab will ask for the same *properties* (a re-delivered message must not duplicate rows, a poison message must reach a DLQ) in a different pipeline, so make sure you can explain *why* each mechanism is there, not just copy it.

## 9. Fan-out and routing: SNS, EventBridge and S3 notifications

### SNS fan-out

**Amazon SNS (Simple Notification Service)** is publish/subscribe: a producer publishes to a **topic**, and SNS pushes a copy to every **subscriber** (SQS queues, Lambda functions, HTTPS endpoints, email and others). The classic pattern is **SNS topic to several SQS queues**: each consumer gets its own queue (so its own retries, speed and DLQ) and a slow consumer cannot hold up the others. The SNS-to-SQS page I opened shows that a queue subscribed to a topic receives the published message wrapped in a JSON document with fields like `Type`, `MessageId`, `TopicArn`, `Message` and `Timestamp`, so consumers must unwrap `Message` (unless raw message delivery is enabled [Unverified]). The queue needs an access policy that lets the topic send to it [Unverified: standard requirement, the SNS page I opened did not show it]. Subscription filter policies let a subscriber receive only matching messages [Unverified: the SNS page I opened returned no detail; read the SNS filter policy docs].

```text
                        +--> [ billing queue ]   --> billing worker   (own DLQ)
 carrier webhook --> SNS topic --+--> [ analytics queue ] --> analytics worker (own DLQ)
                        +--> [ alerts queue ]    --> alerting worker  (own DLQ)
```

Use SNS when **one event must reach several independent consumers**. Use a plain queue when **one consumer pool does the work**.

### EventBridge at concept level

**Amazon EventBridge** is a serverless event router. From its documentation: **event buses** receive events and deliver them to zero or more targets according to rules (many sources to many targets, with optional transformation); **Pipes** are point-to-point integrations from one source to one target with filtering and enrichment; **Scheduler** runs one-time or recurring (cron and rate) invocations. AWS services also publish their own events (for example "an ECS deployment failed", the event the circuit breaker emits in W03-T07), and you can write rules that react to them. Compared with SNS: EventBridge is richer for routing on event content from many producers (including AWS and third-party SaaS), SNS is simpler for broadcasting. The documentation says that for new applications you should start with its newer Custom Event Bus, and that the classic bus remains available; for this program, just know the roles: bus (route), pipe (connect two things), scheduler (run on a clock).

### S3 event notifications

S3 can publish an event when something happens in a bucket (an object was created or removed, and many other events) to **SNS, SQS, Lambda or EventBridge**. Points that matter for design, from the S3 documentation:

- Notifications are **designed to be delivered at least once**, typically in seconds but sometimes a minute or longer. So your consumer sees duplicates and delays: idempotency again.
- FIFO SQS queues are **not supported** as a direct destination; use EventBridge if you need one.
- **Loop hazard:** if the function triggered by a bucket writes back into the same bucket, it can trigger itself. Use two buckets, or restrict the trigger to an incoming prefix.
- Choose **S3 to SQS to Lambda** rather than **S3 to Lambda** directly when you want buffering, controlled concurrency, retries with a DLQ and the option to pause consumption. Direct S3 to Lambda is simpler (it uses asynchronous invocation [Unverified: from memory]), but gives you less control.
- Object keys in the event are URL-encoded (spaces appear as `+`) [Unverified: from memory, not on the page I opened]; decode before using the key.
- The destination needs a resource policy letting S3 send to it (for SQS, a queue policy). Console wizards add this for you; Terraform needs it written explicitly. [Unverified detail.]

## 10. When not to use serverless

Serverless trades control for convenience. It is the wrong tool in several common situations.

| Situation | Why it hurts | What to consider instead |
|---|---|---|
| Work longer than the function limit, or that must hold state in memory | Lambda is designed for short-lived, stateless tasks; the page I opened says invocations are limited to 30 minutes (check) | ECS/Fargate task or service, AWS Batch, Step Functions to coordinate short steps |
| **Steady, high, predictable load** | You pay per request and per GB-second; an always-busy function can cost more than a small container that is always on | An ECS service (you already built one), possibly with auto scaling |
| **Tight, consistent latency** | Cold starts add tens of milliseconds to seconds; provisioned concurrency fixes it but costs money and reduces the "pay only when used" benefit | ECS service behind an ALB, or Lambda with provisioned concurrency if the economics work |
| **Heavy connection state** (many database connections, long-lived websockets) | Many short-lived environments open many connections | Connection pooler, or a long-running service |
| **Large dependencies or models** | Package size limits and slow cold starts | Container image Lambda (10 GB limit) or ECS |
| **Local development and debugging pain** | You cannot easily run the whole cloud on a laptop; event shapes, permissions and timeouts differ from tests | Keep the logic in plain, testable functions; use a long-running service when iteration speed matters more |
| **Many tightly-coupled steps** | A web of functions, queues and topics is hard to reason about and to debug | One service until it hurts; split later |
| Strict portability needs | Triggers, permissions and event formats are AWS-specific | Containers behind standard HTTP |

For Kestrel Freight's exception tracker (an ECS service plus ALB plus RDS with token auth, per the plan), Lambda is not the obvious replacement: the load is steady during working hours and the service already exists. Lambda earns its place for **spiky, event-shaped, short, stateless** jobs: processing an uploaded file, handling webhooks, scheduled clean-ups, fan-out reactions. A realistic FDE answer is often hybrid: the main service on ECS, with a small queue and function for the import or notification side.

## 11. Cost model in outline

Pricing changes often, so this section gives the **shape**, not numbers; read the pricing pages for current figures.

From the Lambda pricing page, you pay for:

- **Requests**: each invocation counts as a request (for asynchronous events, large payloads count as extra requests).
- **Duration**: billed according to the memory you configure (GB-seconds). Pricing tiers apply to aggregate monthly usage.
- **Ephemeral storage** above the included 512 MB.
- **Provisioned concurrency**: for the concurrency you configure while it is enabled, plus normal request and duration charges.
- A **free tier** exists. The page I opened states "one million requests and 400,000 GB-seconds per month", and says it does not apply to functions with provisioned concurrency enabled.

Around the function you also pay for the other services: API Gateway requests, SQS requests, SNS and EventBridge events, CloudWatch Logs ingestion and storage (verbose logging is a classic surprise), data transfer, and NAT gateways if the function sits in a VPC and needs the internet (a NAT gateway costs money every hour; avoid putting functions in a VPC unless they need private resources). [Unverified: the list of other services' billing dimensions was not opened page by page; check each pricing page.]

A way to reason, using symbols instead of prices:

```text
monthly Lambda cost  ~=  (requests x price_per_request)  +  (requests x avg_seconds x memory_GB x price_per_GB_second)
monthly container cost ~=  (tasks x price_per_task_hour x 730 hours)
```

For low or spiky traffic the first expression stays small (and the free tier may cover it). For steady high traffic the Lambda total grows linearly with requests while the container cost stays flat, so there is a break-even volume. Work it out with real numbers from the pricing pages before recommending either to a customer. Do not forget the people cost: the cheaper design that nobody can debug is not cheaper.

## 12. Safety and cleanup

- A Lambda function, an SQS queue and a DLQ cost almost nothing when idle, but test pipelines can generate a lot of invocations and log volume if a loop exists (such as the S3 trigger loop). Set reserved concurrency low on experimental functions, and set a billing alarm (Week 1).
- Give every function its own **execution role** with only the permissions it needs (queue read, one table or bucket prefix, log writing). If a deploy role passes it, scope `iam:PassRole` to that one role and Lambda (see the IAM chapter).
- Delete test queues, DLQs, functions, log groups and buckets afterwards. In Terraform, `terraform destroy` removes the stack (CloudWatch log groups created by Lambda outside Terraform may remain; delete them).
- Never put secrets in environment variables in plaintext in code or in a repository; read them from Secrets Manager or Parameter Store.

## Common mistakes and how to avoid them

- **Assuming a message is delivered once.** Standard queues are at least once; design handlers to be idempotent.
- **Visibility timeout shorter than the function timeout.** Messages reappear while still being processed. Use at least six times the function timeout, per the documentation.
- **Throwing an exception for one bad record in a batch.** The whole batch retries. Catch per record and return `batchItemFailures`.
- **Treating a duplicate as an error.** It loops until the DLQ. A recognised duplicate is a success.
- **No DLQ, or a DLQ with shorter retention than the source queue.** Messages vanish unseen.
- **Nobody watches the DLQ.** Alarm on it.
- **`maxReceiveCount` of 1.** One transient hiccup sends a good message to the DLQ. Use at least 5 with Lambda.
- **Unbounded concurrency into a small database.** Cap with reserved concurrency or maximum concurrency on the mapping.
- **Keeping state in globals** between invocations.
- **Writing to the same bucket that triggers the function.** An infinite loop and a bill.
- **A public function URL with auth `NONE` and no authentication in code.** Anyone can call it.
- **Using Lambda for everything.** Steady load, long jobs and latency-critical paths often fit containers better.
- **Remembering limits instead of reading them.** The timeout and other limits change; check the quotas page.

## Try it yourself

None of these is the graded lab, and all use the parcel-scan domain. The first four need no AWS account.

1. **Compute concurrency.** A function averages 400 ms. At peak it receives 750 requests per second. What concurrency does it need, and is the default account limit of 1,000 enough? *A good answer*: `750 x 0.4 = 300`; yes, but check it also against the 10 x concurrency requests-per-second rule (10,000 per second at the default, so 750 is fine).
2. **Set the timeouts.** A function has a 20-second timeout and a batch window of 10 seconds. What visibility timeout do you set, using the documentation's rule? *A good answer*: `6 x 20 + 10 = 130` seconds as a minimum; round up (for example 150 or 180) and say why.
3. **Make a write idempotent.** The statement `UPDATE parcels SET scan_count = scan_count + 1 WHERE id = ?` is run per scan message. Redesign it so duplicates do not double-count. *A good answer*: insert the scan with its `event_id` under a unique constraint and derive the count (or increment only if the insert succeeded), inside one transaction.
4. **Run the handler.** Copy the handler from section 8 into a file, add a test batch with two identical messages and one malformed one, and run it with `python3`. *A good answer* shows one `applied`, one `duplicate-ignored`, one `FAILED`, and a `batchItemFailures` list containing only the malformed message.
5. **Choose the front door.** For each, pick function URL, API Gateway (HTTP or REST) or something else, and say why: (a) a carrier webhook receiver with a shared secret; (b) a public partner API with per-partner rate limits; (c) a service reachable only inside the VPC. *A good answer*: (a) function URL with authentication in code, or HTTP API; (b) REST API (API keys and usage plans); (c) not a function URL; an internal ALB or private API.
6. **Decide serverless or not.** A nightly job takes 50 minutes and holds 2 GB of data in memory. A webhook endpoint gets 5 requests a minute. A report API serves 200 requests per second all day. Which of these suit Lambda? *A good answer*: the webhook suits it; the nightly job exceeds the limits or at least strains them (check the current timeout) and fits an ECS task or batch job better; the report API's steady load probably favours a container, but compute both costs.

## Self-check

1. What are the three phases of a Lambda execution environment's lifecycle, and which code runs in the first one?
2. State the concurrency formula and compute it for 300 requests per second at 0.2 seconds each.
3. What is the difference between reserved and provisioned concurrency, and which one costs extra?
4. Why can a standard SQS queue deliver a message twice even if your code is correct?
5. What does the visibility timeout do, and how should it relate to a Lambda function's timeout?
6. What does a dead-letter queue need before you configure it, and why should its retention be longer than the source queue's?
7. What does `ReportBatchItemFailures` change about error handling, and what happens if your function throws instead?
8. Give three situations where serverless is a poor fit.

<details>
<summary>Answers</summary>

1. Init, Invoke, Shutdown. Code outside the handler (imports, client creation) runs in Init.
2. Concurrency equals average requests per second times average duration in seconds; `300 x 0.2 = 60`.
3. Reserved concurrency guarantees and caps a function's concurrency and is free; provisioned concurrency pre-initialises environments to avoid cold starts and costs extra.
4. Because the consumer can finish the work and fail before deleting the message (or time out), so after the visibility timeout the message reappears; producers may also send twice. Delivery is at least once.
5. It hides a received message from other consumers for a period; if not deleted in time it reappears. It must be at least the function timeout, and the Lambda documentation recommends at least six times the function timeout (plus the batch window).
6. The DLQ queue must exist first (same account and Region). For standard queues expiry counts from the original enqueue time, so a short DLQ retention can delete messages before anyone looks.
7. Only the listed messages are retried and the rest are deleted; if the function throws or times out, the whole batch is treated as failed and retried.
8. Any three of: work longer than the limit, steady high load, tight latency, connection-heavy workloads, big dependencies, painful local debugging, strict portability.
</details>

## Glossary

- **Lambda function**: your code plus configuration, run by AWS in response to events.
- **Execution environment**: the isolated sandbox that runs your function; reused across invocations.
- **Cold start**: the extra time to create and initialise a new environment.
- **Concurrency**: the number of requests being handled at the same time.
- **Reserved concurrency**: a guaranteed and capped share of account concurrency for one function.
- **Provisioned concurrency**: pre-initialised environments, billed extra.
- **Event source mapping**: the Lambda component that polls a source such as SQS and invokes your function.
- **Visibility timeout**: how long a received SQS message is hidden from other consumers.
- **Dead-letter queue (DLQ)**: a queue for messages that failed too many times.
- **Redrive**: moving messages from a DLQ back to a source queue.
- **Poison message**: a message that can never be processed successfully.
- **At-least-once delivery**: guarantee that a message arrives one or more times, so duplicates are possible.
- **Idempotent handler**: one for which processing a message twice has the same effect as once.
- **Fan-out**: delivering one event to several independent consumers.
- **Function URL**: a dedicated HTTPS endpoint for a Lambda function.

## Further reading

URLs below were opened while writing this chapter.

- Lambda quotas: https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html . The authoritative limits table; check timeout, memory and payload here.
- Execution environment lifecycle and cold starts: https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html . Init, Invoke, Shutdown and what is reused.
- Concurrency: https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html . The formula, reserved versus provisioned, scaling rate, requests-per-second rule.
- Lambda with SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html . Polling, batching and the at-least-once warning.
- Creating the SQS event source mapping: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html . Visibility timeout rule, batch size and window, `maxReceiveCount` recommendation.
- Error handling for SQS: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html . Partial batch responses in detail.
- SQS visibility timeout: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html . Defaults, extending, the 12-hour limit.
- SQS dead-letter queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html . Redrive policy, retention behaviour.
- SQS standard queues: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html . At-least-once and ordering.
- SQS FIFO delivery logic: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues-understanding-logic.html . Message groups and ordering.
- SQS message quotas: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html . Retention, size, throughput.
- SNS fan-out to SQS: https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html . How queue subscribers receive notifications.
- EventBridge overview: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html . Buses, pipes and scheduler.
- S3 event notifications: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html . Delivery guarantees, destinations, loop warning.
- Lambda function URLs: https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html . Auth types, throttling, public-internet-only.
- API Gateway, HTTP versus REST APIs: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html . Feature comparison.
- API Gateway quotas: https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html . Account throttle default.
- Lambda pricing: https://aws.amazon.com/lambda/pricing/ . Billing dimensions and free tier; check current prices there.

## How this connects to your lab

In lab `W3-L8` you will build an event-driven mini-pipeline: a spreadsheet export uploaded to S3 triggers a path through SQS to a Lambda function that imports the rows into a database. The lab expects three properties to hold: a re-delivered message does not duplicate rows, a poison message lands in a dead-letter queue, and the import of 1,000 rows works end to end. This chapter explained why each property needs a mechanism (idempotent writes, `maxReceiveCount` with a DLQ, queue and function settings that fit together) using a different domain. You still have to design the lab's own identifiers, queue settings, permissions and tests, and to prove the properties yourself. Keep the safety habits from section 12: a narrow execution role, a low concurrency cap while experimenting, no S3 trigger loop, and teardown at the end.
