# AWS core model and first steps

> Week 1 · Topic W01-T06 · Read before the Wednesday 13:15 session and again before the Thursday 11:00 Lambda lab · About 55 min to read

## What you will learn

- What an AWS account is, why it is the main security and billing boundary, and why the root user is kept in a drawer.
- How Regions and Availability Zones differ, and which questions decide where you put a workload.
- Who the IAM principals are (root, users, roles, federated identities) and why a role with temporary credentials is the default for people and for programs.
- How to read an IAM policy line by line, and the three rules that decide whether a request is allowed.
- What the shared responsibility model means in practice, with a concrete split for Lambda and for EC2.
- How billing alarms and budgets differ, what each can and cannot do, and what a Lambda function URL is, including why `AuthType: NONE` needs a second lock.

## Why this matters for a Forward Deployed Engineer

On day three of an engagement, a customer's IT lead gives you "an AWS login" so you can deploy a prototype. If it is the root user of a production account with a shared password, you have just been handed the keys to everything, and so has anyone who ever sees that password. A good FDE asks for a sandbox account, a role with a narrow policy, and a budget alert before touching anything, and says why in one sentence. At Kestrel Freight this might be the first thing the operations director asks: "If your demo gets hacked, what can the attacker reach, and what can it cost us?" The concepts in this chapter let you answer that question with facts instead of reassurance. They also let you read the customer's existing policies and spot the one line that grants far too much.

## Before you start

- You can use a terminal and read JSON (Week 1, topics W01-T02 and W01-T04 cover the shell and Python tooling).
- You do not need an AWS account to read this chapter. Every command that needs a real account is labelled. Never paste real keys into any document, chat or repository (see [W01-T09](W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md)).
- Related reading: [W01-T07](W01-T07_calling-an-llm-over-http-structured-outputs_LEARNER.md) explains why an endpoint that calls a paid LLM API must not be open to the world.

Snippet labels used below: `tested locally` means I ran it on a laptop with no AWS account (JSON parsing, plain Python). `illustrative` means it is an example of shape and syntax that I did not run against AWS. Console labels and screens change often; the AWS documentation linked at the end is the authority.

---

## 1. The account is the boundary

An **AWS account** is a container for resources and, just as important, a container for money and for blast radius. Everything you create (a function, a bucket, a database) belongs to exactly one account. Three things follow from that.

1. **Billing is per account.** Usage in an account turns into a bill for that account (or for a paying account that consolidates it).
2. **Permissions start at the account edge.** By default, an identity in account A cannot touch resources in account B. Crossing the edge needs an explicit grant on both sides.
3. **A mistake is contained by the account.** This is why teams use separate accounts for experiments, staging and production. A runaway script in a sandbox account cannot delete production data.

Every account has a 12-digit **account ID**. In this program we always write the fake one, `123456789012`. Your real ID is not a secret, but there is no reason to publish it.

```text
 AWS Organization (optional; used by companies with many accounts)
 ├── management account   (billing, org policies; keep almost empty)
 ├── sandbox account      (your learning space; budget alert; safe to break)
 ├── staging account
 └── production account   (few people, strong controls)
```

In this program you will work in a **sandbox account**: an account made for learning, with spending caps set by the organisers. The habits you build there (alerts first, narrow roles, no root) are the ones you carry to a customer.

**Notice:** the account, not the user, is the unit you reason about when you ask "what is the worst that can happen here?"

## 2. Regions and Availability Zones

A **Region** is a geographic area where AWS runs infrastructure, for example `us-east-1` (N. Virginia) or `eu-west-1` (Ireland). Each Region is separate from the others: you create a function in one Region and it does not exist in the next one. Prices, available services and some features differ by Region.

An **Availability Zone (AZ)** is one or more discrete data centres inside a Region, with independent power, networking and connectivity. AWS describes AZs in a Region as meaningfully distant from each other (up to about 100 km) so that one event does not take out two of them, but close enough for fast replication (single-digit millisecond latency). Source: the AWS fault isolation boundaries whitepaper, page "Availability Zones".

```text
 Region us-east-1
 ├── AZ  us-east-1a  ──┐
 ├── AZ  us-east-1b  ──┼── connected by fast, redundant networking
 └── AZ  us-east-1c  ──┘
 (other Regions are separate: eu-west-1, ap-south-1, ...)
```

How to choose a Region, in the order you should ask the questions:

| Question | Why it matters |
|---|---|
| Does the customer have a data-residency rule? | Some data must stay in a country or bloc. This overrides everything else. |
| Is the service you need available there? | Not every service or feature exists in every Region. Function URLs, for example, are documented as not supported in all Regions. |
| Where are your users? | Latency grows with distance. |
| What does it cost? | Prices vary by Region. Check the pricing page; do not guess. |
| Do you need more than one AZ? | A single AZ is a single point of failure for that part of the stack. Multi-AZ designs are covered in Week 2. |

Two traps beginners meet in week one:

- **"Where did my resource go?"** Most console pages show one Region at a time. If you create something in `us-east-1` and then look in `eu-west-1`, the list is empty. Always check the Region selector, and set a default Region in your CLI profile.
- **Some things are not Regional.** The billing metric used by CloudWatch billing alarms is stored in `us-east-1` and covers charges worldwide (documented on the CloudWatch billing alarm page). IAM users, roles and policies belong to the account, not to a Region [Unverified: I did not re-open the IAM page to confirm the wording this session].

**Teardown note:** Regions and AZs cost nothing by themselves. Resources you create inside them might.

## 3. Shared responsibility

AWS describes two halves of security. **Security of the cloud** is AWS's job: the facilities, hardware, networking and the software that runs the services. **Security in the cloud** is the customer's job, and what it covers depends on the services you choose. AWS gives two examples: with EC2 you manage the guest operating system and its firewall rules; with S3 or DynamoDB you manage your data, its encryption and who may access it (source: AWS Shared Responsibility Model page).

The useful way to remember it: **the more managed the service, the less you patch, and the more you still own identity, data and configuration.**

| Layer | EC2 (a virtual server) | Lambda (a function) |
|---|---|---|
| Physical data centre, hardware | AWS | AWS |
| Hypervisor, network fabric | AWS | AWS |
| Operating system patches | You | AWS (for the managed runtime) |
| Language runtime and libraries you package | You | You (your dependencies are yours) |
| Your code and its bugs | You | You |
| Who may invoke it, what it may access (IAM) | You | You |
| Secrets, data classification, encryption choices | You | You |
| The bill | You | You |

Notice the bottom half: no service takes those rows from you. An open function URL, an over-broad role or a leaked key is always the customer's side of the line. [Unverified: the exact split of "OS patches for the managed runtime" for Lambda comes from general AWS guidance, not from the single page I opened.]

Say it to a customer like this: "AWS keeps the building secure. We decide who gets a key and what is in the room."

## 4. IAM: who is asking, and what may they do

**IAM** (Identity and Access Management) answers two questions for every request to AWS: *who are you?* (authentication) and *are you allowed to do this to that?* (authorisation).

### 4.1 Principals

A **principal** is an identity that can make requests.

| Principal | What it is | Credentials | Use it for |
|---|---|---|---|
| Root user | The identity created with the account. Unlimited power. | Email + password + MFA | A small list of tasks that only root can do. Nothing else. |
| IAM user | A named identity inside the account. | Password and/or long-lived access keys | Avoid where you can. Long-lived keys are the main source of leaked credentials. |
| IAM role | An identity with permissions that anyone (or any service) allowed by its trust policy can *assume*. | None of its own. Assuming it returns temporary credentials. | People through single sign-on, and programs (Lambda, EC2, CI jobs). |
| Federated identity | A person from a corporate identity provider, mapped onto a role. | Short-lived session | Human access in companies (for example through IAM Identity Center). |

AWS's own best-practice page says to require human users to use federation with temporary credentials, and to require workloads to use IAM roles for temporary credentials. It also says that when you run on a compute service such as EC2 or Lambda, AWS delivers a role's temporary credentials to that compute resource, so you do not need to distribute long-lived keys to the workload (source: IAM security best practices).

That is the single most useful sentence in this chapter. **Programs on AWS use roles, not keys.** There is no access key in your Lambda function's code or environment variables; the SDK finds the role's temporary credentials by itself.

### 4.2 ARNs: the names of things

Policies refer to resources by **ARN** (Amazon Resource Name), a structured string:

```text
arn:aws:sqs:us-east-1:123456789012:kestrel-intake-queue
 │   │   │   │          │            └── resource name
 │   │   │   │          └── account ID
 │   │   │   └── Region (empty for global services)
 │   │   └── service
 │   └── partition (aws for the standard partition)
 └── always "arn"
```

Read ARNs left to right and you can tell who owns the thing and where it lives.

### 4.3 Two kinds of policy you meet first

- An **identity-based policy** is attached to a user or role: "this identity may do these things".
- A **resource-based policy** is attached to a resource: "these principals may do these things to me". Lambda functions, S3 buckets and SQS queues can have one. Function URLs use one (section 8).

A role also has a **trust policy**, which is a resource-based policy that says *who may assume the role*. A Lambda function's execution role trusts the Lambda service:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

(`tested locally`: parses as valid JSON with `jq empty`. The shape is the standard Lambda trust policy.)

Read it: "Allow the Lambda service to call `sts:AssumeRole`", which means Lambda may become this role when it runs your function. Without this, the role exists but nothing can use it.

## 5. Reading a policy, line by line

Most AWS confusion is policy confusion. Here is a worked example that is **not** from any lab. Kestrel's intake system puts driver notes on a queue (a simple message queue, SQS). We want a role that can put messages on that one queue, read and delete them, and can never destroy the queue.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WorkNotesQueue",
      "Effect": "Allow",
      "Action": [
        "sqs:SendMessage",
        "sqs:ReceiveMessage",
        "sqs:DeleteMessage",
        "sqs:GetQueueAttributes"
      ],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:kestrel-intake-queue"
    },
    {
      "Sid": "NeverDestroyTheQueue",
      "Effect": "Deny",
      "Action": [
        "sqs:DeleteQueue",
        "sqs:PurgeQueue"
      ],
      "Resource": "*"
    }
  ]
}
```

(`tested locally`: valid JSON, two statements. The action names are standard SQS API actions; the policy was not run against AWS.)

Line by line:

| Line | Meaning |
|---|---|
| `"Version": "2012-10-17"` | The version of the policy *language*, not the date you wrote the policy. Use this value. |
| `"Statement": [ ... ]` | A list of statements. Each is one permission rule. |
| `"Sid"` | A free-text label for humans. Optional. Helps you find the statement in a review. |
| `"Effect": "Allow"` | This statement grants. The other option is `Deny`. |
| `"Action": [...]` | The API operations covered, written `service:Operation`. Four SQS operations here. |
| `"Resource": "arn:...kestrel-intake-queue"` | The statement applies only to this one queue. |
| Second statement, `"Effect": "Deny"` | An explicit refusal for `DeleteQueue` and `PurgeQueue`. |
| `"Resource": "*"` | Any resource. In a Deny, this means "never, on any queue". |

AWS's policy element reference lists the elements: Version, Id, Statement, Sid, Effect, Principal, NotPrincipal, Action, NotAction, Resource, NotResource, Condition. Some are mutually exclusive: you cannot use both `Action` and `NotAction` in one statement, and the same for `Principal`/`NotPrincipal` and `Resource`/`NotResource`. An identity-based policy has no `Principal` (the principal is whoever the policy is attached to); a resource-based policy does.

### 5.1 The three evaluation rules

AWS decides every request with rules you can learn in a minute (source: IAM "Policy evaluation logic").

1. **Default deny.** If nothing allows the request, it is denied.
2. **An explicit Deny always wins.** If any applicable policy denies, the answer is no, even if another policy allows.
3. **Within one account, identity-based and resource-based policies add up.** If an identity-based policy, a resource-based policy, or both allow the action, it is allowed (unless something denies). Other layers, such as permissions boundaries and organisation policies, only *restrict*: they are an intersection, not an addition.

Apply the rules to the policy above. A role holding only this policy makes five requests:

| Request | Result | Why |
|---|---|---|
| `SendMessage` on `kestrel-intake-queue` | Allowed | Matches statement 1 (action and resource). |
| `SendMessage` on `kestrel-other-queue` | Denied | No statement allows it. Default deny. |
| `ReceiveMessage` on `kestrel-intake-queue` | Allowed | Listed in statement 1. |
| `PurgeQueue` on `kestrel-intake-queue` | Denied | Explicit Deny, which beats everything. |
| `ListQueues` | Denied | The action is not in any Allow. |

### 5.2 Spot the problem

Here is a different policy, as it often appears when someone is "just trying to get it working":

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "sqs:*", "Resource": "*" }
  ]
}
```

What changed: every SQS action (including delete and purge), on every queue in the account. If this role's credentials leak, the attacker can erase every queue. If a bug in your code does `PurgeQueue` on the wrong name, it works. The fix is the previous policy: list the actions the code needs, and the one resource it needs.

The habit has a name, **least privilege**: grant only the permissions required to perform the task, on the specific resources, under the specific conditions. AWS's advice is realistic about the process: you might start broad while you explore what a workload needs, then reduce as the use case matures, and IAM Access Analyzer can generate a fine-grained policy from the actions a role actually used. You will practise that in Week 3.

### 5.3 Conditions, briefly

A `Condition` block adds "only if". For example, AWS documents conditions such as requiring that requests use TLS, or restricting which service a call came through. A condition has an operator, a key and a value:

```json
"Condition": { "StringEquals": { "lambda:FunctionUrlAuthType": "NONE" } }
```

Read it: "this statement applies only when the function URL's auth type equals NONE". You will meet this exact condition in section 8.

## 6. Money: billing alarms and budgets

Cloud billing is pay-for-what-you-use. That is a feature, until a loop runs all weekend. Two AWS tools exist to warn you. They are not the same, and neither is a hard stop.

| | CloudWatch billing alarm | AWS Budgets |
|---|---|---|
| What it watches | The `EstimatedCharges` metric (total or per service) | Cost or usage against a budget you define (also forecasts, and RI/Savings Plans coverage) |
| How it notifies | An alarm state change, usually to an SNS topic (email) | Email and/or SNS, at thresholds you set (actual or forecasted) |
| Where it lives | The billing metric is stored in us-east-1; create the alarm in that Region | Billing and Cost Management console |
| Setup prerequisite | Billing alerts must be turned on for the account first | None beyond permission to billing |
| Freshness | Estimated charges are sent to CloudWatch several times daily | Updated up to three times a day, typically 8 to 12 hours apart |
| Looks ahead? | No: it triggers only when the *current* billing exceeds the threshold | Can alert on *forecasted* spend |
| Can it stop spend? | No, it only notifies | Notifies; with Budget actions it can apply an IAM policy or SCP after approval or automatically. Not an instant hard cap |

Sources: CloudWatch "Create a billing alarm to monitor your estimated AWS charges"; AWS Budgets "Managing your costs with AWS Budgets".

Two honest limits to keep in your head:

- **Both lag.** AWS's Budgets page states there can be a delay between incurring a charge and being notified, and that you might exceed your threshold before you hear about it. Alerts are smoke detectors, not circuit breakers.
- **The strongest control is not creating the expensive thing.** In this program, the resources that cost money while they run are things like NAT gateways, load balancers, databases and Fargate/EKS (Week 2 and 3). In week one, the main spend risks are an open endpoint that someone hammers, and an LLM API key that someone uses.

A practical rule: set an alert at a low number that would surprise you (not at the number that would hurt), send it to an address someone reads, and test that the email arrives.

## 7. Root user hygiene

The **root user** is the identity created when the account was opened. It cannot be restricted by IAM policies in the usual way and can do things no other identity can. AWS's guidance is blunt: do not use it unless a task requires root credentials. Specifically (source: IAM "Root user best practices"):

- Use a strong, unique password and **MFA** (multi-factor authentication). AWS now requires MFA for the root user of all account types; you register it within 14 days of the first sign-in attempt if it is not already enabled.
- **Do not create access keys for the root user.** There is almost never a reason.
- Create an administrative identity (or, better, use single sign-on roles) for everyday work.
- Use a group email address for the root user, not one person's inbox, and keep the account recovery paths (email, phone) controlled by different people.
- Monitor root sign-in and use, and alert on it.

**How would anyone know the root user was used?** AWS CloudTrail records account activity. Event history is enabled by default and gives you a searchable, immutable record of the past 90 days of management events, per Region, at no charge (source: CloudTrail "Working with CloudTrail event history"). Console sign-ins and management API calls made by the root user are management events, so they should show up there too [Unverified: I did not open the page that lists the exact fields CloudTrail records for root]. For longer retention you create a trail or event data store. You will use this property later in the week to *verify* hygiene rather than assume it.

The point for an FDE: the people who open a customer's account are often the same people who later hand you the password. Ask what the root credentials are protected with before you ask anything else.

## 8. Lambda and function URLs

### 8.1 What Lambda is

**AWS Lambda** runs your code in response to an event, without you managing servers. You supply a **function** (a handler in a supported language) and an **execution role**. AWS runs it when something invokes it and bills you for the time and memory used. You do not patch an operating system, but you do own the code and the permissions.

Three terms you will hear:

- **Handler:** the function Lambda calls with `(event, context)`.
- **Execution role:** the IAM role the function runs as. Its trust policy is the one in section 4.3; its permissions policy says what the function may call.
- **Cold start vs warm:** the first invocation after idle time must create an execution environment, which takes longer. Later invocations that reuse it are "warm". Measuring the difference is part of the Thursday lab.

### 8.2 Function URLs

A **function URL** is a dedicated HTTPS endpoint for a function. Lambda generates it, and it has the form:

```text
https://<url-id>.lambda-url.<region>.on.aws
```

Once created the URL never changes; if you delete it and make a new one, you get a different address. It is reachable over the public internet only (AWS documents that function URLs do not support PrivateLink) and is not available in every Region (source: Lambda "Creating and managing Lambda function URLs").

When called, Lambda turns the HTTP request into an event (payload format version 2.0, the same schema as API Gateway HTTP APIs) with fields such as `rawPath`, `headers`, `queryStringParameters`, `body` and `requestContext.http.method`. Your function returns either a dictionary with `statusCode`, `headers` and `body`, or any valid JSON, in which case Lambda assumes status 200 (source: "Invoking Lambda function URLs").

### 8.3 Why auth is the first design decision

When you create a function URL you must choose an **AuthType** (source: "Control access to Lambda function URLs"):

| AuthType | What Lambda does | Who can call |
|---|---|---|
| `AWS_IAM` | Requires the caller to sign the request with AWS Signature Version 4, and checks the caller's identity policy and the function's resource policy | Only IAM principals you allow |
| `NONE` | Performs no authentication | Anyone with the URL, if the function's resource-based policy grants public access |

The documentation is explicit: with `NONE` and a resource-based policy that grants public access, any unauthenticated user with your function URL can invoke your function. The policy that grants this looks like (shape from the AWS documentation, account ID is the fake one):

```json
{
  "Sid": "FunctionURLAllowPublicAccess",
  "Effect": "Allow",
  "Principal": "*",
  "Action": "lambda:InvokeFunctionUrl",
  "Resource": "arn:aws:lambda:us-east-2:123456789012:function:my-function",
  "Condition": {
    "StringEquals": { "lambda:FunctionUrlAuthType": "NONE" }
  }
}
```

Read it with section 5 in mind: `Principal: "*"` means everybody; the condition says it only applies when the URL's auth type is `NONE`. AWS documents a second statement for `lambda:InvokeFunction` with the condition `lambda:InvokedViaFunctionUrl: true`. A 2025 note on that page says new function URLs require both `lambda:InvokeFunctionUrl` and `lambda:InvokeFunction` permissions. When you create a `NONE` URL in the console or with SAM, Lambda creates the resource policy for you; with the CLI, CloudFormation or API you add it yourself. If a function lacks the permission, callers get 403 even with `NONE`.

**Why this matters for you.** A public URL is a public endpoint. Imagine a function that calls an LLM with your company's API key. Anyone who finds the URL can make it spend your money, send your prompts, and exhaust your quota, and nothing in AWS stops them. Common outcomes of an unauthenticated endpoint: abuse, cost, and data exposure. Your options, from simplest to most work:

| Option | How | Trade-off |
|---|---|---|
| `AWS_IAM` auth | Callers sign requests with SigV4 | Strong, but every caller needs AWS credentials and a signing client; awkward for browsers and third-party webhooks |
| `NONE` plus a secret you check in code | The function requires `Authorization: Bearer <token>` and returns 401 otherwise | Simple, works with plain `curl`; you own the check, the token rotation, and the logging |
| API Gateway in front | Authorisers, API keys, throttling | More moving parts and cost; the usual choice for real products |
| Reserved concurrency | Caps how many invocations can run, so a flood gets HTTP 429 | A brake, not authentication. Setting it to zero throttles every request (AWS documents this as an emergency off switch) |

The second option is a common pattern for a first deploy. A minimal handler is shown below. It is a different example from the lab (a stub with no business logic). The token is compared with a constant-time function so the comparison does not leak how many characters matched.

```python
# bearer.py  (tested locally: ran with sample events, see output below)
import hmac, json, os

def _reply(status, payload):
    return {"statusCode": status,
            "headers": {"content-type": "application/json"},
            "body": json.dumps(payload)}

def handler(event, context):
    expected = os.environ.get("EXPECTED_TOKEN", "")
    headers = {k.lower(): v for k, v in (event.get("headers") or {}).items()}
    supplied = headers.get("authorization", "")
    token = supplied[len("Bearer "):] if supplied.startswith("Bearer ") else ""
    if not expected or not hmac.compare_digest(token.encode(), expected.encode()):
        return _reply(401, {"error": "unauthorized"})
    return _reply(200, {"ok": True})
```

Tested locally with `EXPECTED_TOKEN=demo-token-not-real`, five sample events:

```text
correct token (capital-A header)   -> 200
no headers                         -> 401
wrong token                        -> 401
"Basic abc" scheme                 -> 401
headers is None                    -> 401
```

What to notice:

- The code **fails closed**: if `EXPECTED_TOKEN` is empty or missing, nobody gets in, instead of everybody.
- Header names are lower-cased before lookup. The AWS page shows the payload but does not state the casing rule, so the code does not depend on it.
- The token comes from the environment here only to keep the example small. In a real deployment it should come from a secrets store at runtime; see [W01-T09](W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md) for why, and what that changes.

`AWS_IAM` and a bearer token are not mutually exclusive in a design discussion: they answer "who can call", and you pick the one that fits the callers.

### 8.4 Cost and cleanup

- Lambda bills for invocations and run time; a small test costs very little but a loop does not. Check the current pricing page, not a blog.
- Delete function URLs and functions you do not need. AWS notes that deleting a `NONE` function URL does **not** delete the resource-based policy; delete that statement too.
- Deleting a function URL cannot be undone; a new one has a different address.

## 9. Putting it together: a two-minute review of a customer's setup

Use this checklist when a customer says "here is our AWS". It takes two minutes and shows the customer you are careful.

```text
1. Which account am I in? Is it a sandbox or production?
2. Is there a budget or billing alert, and who reads it?
3. Who has root, with what MFA, and has anyone created root access keys?
4. How do humans sign in (single sign-on role, or IAM users with keys)?
5. What role does the workload run as? Read its policy: any "*" action or resource?
6. Anything publicly reachable (function URLs, public buckets, open security groups)?
7. Where do secrets live? Any in code, env files or chat?
```

## Common mistakes and how to avoid them

| Mistake | What happens | Better |
|---|---|---|
| Working as root "just this once" | A mistyped command or a stolen session has unlimited power; CloudTrail shows it | Create a role you can assume; use root for the short list of root-only tasks |
| Creating access keys for convenience | Keys end up in repos, logs and chat | Use SSO roles for people, execution roles for programs |
| `"Action": "*"` and `"Resource": "*"` "temporarily" | It is never removed | Start from the action list the code uses; tighten with Access Analyzer later |
| Reading a Deny as optional | Explicit Deny beats Allow | Test with a request the Deny covers |
| Creating a billing alarm in the wrong Region | The billing metric is not there | Use us-east-1 and enable billing alerts first |
| Believing a budget stops the bill | It notifies, with a delay | Treat alerts as warnings and also limit what can run |
| Function URL with `NONE` and no application check | Anyone can invoke it | Choose `AWS_IAM`, or check a secret token, and cap concurrency |
| "It works in the console but not here" | Wrong Region selected | Check the Region selector and your CLI profile |

## Try it yourself

These are practice exercises; they are not the graded lab.

1. **Read a policy.** For the SQS policy in section 5, write the result (Allow or Deny, and the rule that decided it) for these four requests: `DeleteMessage` on `kestrel-intake-queue`; `SendMessage` on `kestrel-intake-queue-dev`; `PurgeQueue` on `kestrel-intake-queue-dev`; `GetQueueUrl` on `kestrel-intake-queue`.
   *A good answer:* Allow (statement 1); Deny (no match, default deny; note the name differs); Deny (explicit Deny, whatever else); Deny (action not listed, even though the queue is the right one).
2. **Tighten a policy.** A role needs to write log lines to one CloudWatch log group and nothing else. Draft the policy skeleton with a single Allow statement. Look up the action names in the CloudWatch Logs documentation rather than guessing.
   *A good answer:* one statement, specific actions (not `logs:*`), a Resource ARN for that log group, and a note of which parts you verified in the docs.
3. **Choose an AuthType.** For each caller, pick `AWS_IAM`, `NONE` plus a token, or API Gateway, and give one sentence of reasoning: (a) a Python job in the same AWS account; (b) a partner's webhook that can only send a static header; (c) a public marketing page's contact form.
   *A good answer:* (a) `AWS_IAM`, same-account role signs requests; (b) `NONE` plus a shared secret, with throttling; (c) API Gateway or a service built for public forms, with abuse limits, because a bare function URL has none.
4. **Region reasoning.** A customer in Germany says personal data must not leave the EU. Which question from section 2 comes first, and what do you check before you build?
   *A good answer:* residency overrides cost and latency; confirm which Regions are acceptable in writing, then confirm the services exist there.
5. **Shared responsibility.** List three things that are still yours when you run a Lambda function.
   *A good answer:* your code and dependencies; the function's IAM permissions and who may invoke it; secrets and data handling; and the bill.

## Self-check

1. What are the three IAM evaluation rules?
2. Why should a Lambda function not contain an access key?
3. What is the difference between a role's trust policy and its permissions policy?
4. Name two reasons a billing alarm might not fire when you expect it to.
5. What does `AuthType: NONE` on a function URL mean, and what makes it dangerous when the function calls a paid API?
6. Which statement wins when one policy allows an action and another denies it?
7. Give one reason to put a workload in two Availability Zones and one reason to choose a specific Region.
8. Why is "AWS patches the OS under Lambda" not the same as "AWS secures my function"?

<details>
<summary>Answers</summary>

1. Default deny; an explicit Deny always wins; within one account, identity-based and resource-based policies add up (other layers such as boundaries and organisation policies restrict).
2. Roles supply temporary credentials automatically. A key in code or environment is long-lived and tends to leak through repositories, logs and chat.
3. The trust policy says who may assume the role. The permissions policy says what the role may do once assumed.
4. Billing alerts were not enabled, or the alarm was created outside us-east-1; estimated charges update only several times a day; the alarm triggers on current charges, not forecast.
5. Lambda does no authentication, and if the resource policy grants public access anyone with the URL can invoke it. If the function calls a paid API with your key, they can spend your money and quota.
6. The Deny.
7. Two AZs keep running when one AZ fails (isolation). A Region might be chosen for data residency, service availability, latency or price.
8. Your code, its permissions, who may invoke it, secrets and the bill remain your responsibility on the customer side of the line.
</details>

## Glossary

- **Account:** the container for AWS resources, permissions and billing.
- **AZ (Availability Zone):** one or more data centres in a Region with independent power and networking.
- **ARN:** Amazon Resource Name, the structured identifier of a resource.
- **AuthType:** the function URL setting, `AWS_IAM` or `NONE`.
- **CloudTrail:** the service that records account activity (API calls and sign-ins).
- **Execution role:** the IAM role a Lambda function runs as.
- **IAM:** Identity and Access Management.
- **Least privilege:** granting only the access a task needs, on specific resources.
- **MFA:** multi-factor authentication.
- **Principal:** an identity that can make requests (root, user, role, federated identity).
- **Region:** a geographic area with separate AWS infrastructure.
- **Resource-based policy:** a policy attached to a resource that names who may use it.
- **Role:** an identity assumed temporarily, with no long-lived credentials of its own.
- **SigV4:** AWS Signature Version 4, the request-signing scheme.
- **Trust policy:** the policy on a role that says who may assume it.

## Further reading

All URLs below were opened while writing this chapter.

- https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html : the authoritative root-user checklist; short and worth reading in full.
- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html : IAM best practices, including federation, roles for workloads and least privilege.
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html : the evaluation rules, with diagrams.
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html : every policy element and which ones exclude each other.
- https://aws.amazon.com/compliance/shared-responsibility-model/ : AWS's own statement of the split.
- https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html : what an AZ is and why AZs are isolated.
- https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html : prerequisites and limits of billing alarms.
- https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html : what Budgets can track and how often it updates.
- https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html : the scope and limits of CloudTrail event history.
- https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html : function URL format, creation and throttling.
- https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html : AuthType, the resource policies, and condition keys.
- https://docs.aws.amazon.com/lambda/latest/dg/urls-invocation.html : the request and response payload formats.

## How this connects to your lab

- **W1-L4 (AWS first steps by hand, Wednesday 15:15 to 17:45)** asks you to configure a sandbox account with a billing alarm, a role limited to what it needs, and a private storage bucket, and to show that the account's root user was never used. Sections 4 to 7 give you the vocabulary: principal, policy, explicit deny, alert, and root hygiene. The lab asks you to prove each property with evidence (a policy test, an alarm state, a log search), not to say it is true.
- **W1-L6 (Serverless "hello" by hand, Thursday 11:00 to 12:30)** asks you to deploy a function with a function URL from the command line and to measure cold and warm latency. Section 8 explains what you are creating and why the URL needs a lock. Decide for yourself which lock you will use and be ready to say why.
- Nothing in this chapter is the lab answer; the examples here use a queue and a stub handler so that you still have to do the lab thinking yourself.
