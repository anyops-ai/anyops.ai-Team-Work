# W01-T06 · AWS core model and first steps — TUTOR GUIDE
> Week 1 · Wed 13:15–15:15 (instruction 2 h), Wed 15:15–17:45 (lab 2.5 h, W1-L4), Thu 11:00–12:30 (lab 1.5 h, W1-L6) · 2 h instruction / 4 h lab · Domains D2 Cloud & Platform, D3 Secure Delivery (IAM) · Block CLD
> Learner companion: W01-T06_aws-core-model-and-first-steps_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Explain account, Region and Availability Zone in one sentence each, and say why the account is the blast-radius boundary.
- Name the IAM principals and say why roles with temporary credentials replace long-lived keys for people and programs.
- Read a short IAM policy JSON line by line and predict allow/deny using the three evaluation rules.
- Describe the shared responsibility split for a managed service and name what stays with the customer.
- Say what a billing alarm and a budget each do, and what neither can do.
- Explain what a Lambda function URL is and why `AuthType: NONE` needs a second control.

## 2. Place in the program
- **Prerequisites:** W01-T01 (norms, ask-for-help ladder), Monday's account set-up (SSO to the sandbox, working CLI profile), W01-T02 shell habits.
- **Later topics that depend on this:** W01-T07 (the P1-M1 endpoint is deployed on AWS and calls a paid LLM API), W01-T09 (scoped roles, secrets), Week 2 (VPC, EC2/S3 and assume-role, GitHub OIDC to AWS), Week 3 (least privilege in practice, Terraform "by hand first, then as code").
- **Kestrel Freight:** the customer's first question about any prototype is "what can an attacker reach and what can it cost?". This topic gives the learner the vocabulary to answer. The week-1 ship is hosted on AWS, so the account, role and public-URL decisions here are real decisions for P1-M1.
- **Order of work:** manual first, automation later (plan §W1.3, the "by hand" bootcamp order). Do not show Terraform this week.

## 3. Teaching outline

### 3.1 The account is the boundary (10 min)
Overview: an account holds resources, permissions and the bill. Separate accounts contain mistakes. Learners work in a sandbox account built for breaking things.
- Account ID (use the fake `123456789012`), organisations in one sentence, sandbox vs production.
- Defaults stop at the account edge; crossing it needs grants on both sides.
- Teaching cue: draw the account as a box with the bill and the permissions inside it. Ask "what is the worst thing that can happen inside this box?".
- Check: why do companies keep experiments out of the production account?

### 3.2 Regions and Availability Zones (10 min)
Overview: Regions are separate geographies; AZs are isolated data-centre groups inside a Region. Choosing a Region starts with residency, then service availability, latency, price.
- Resources are Regional: "where did my function go?" is a Region-selector problem.
- The billing metric lives in us-east-1 (needed for the billing alarm).
- Do not teach multi-AZ design yet (Week 2).
- Teaching cue: show the console Region selector, switch Region, watch the function list go empty.
- Check: name two reasons to pick a specific Region.

### 3.3 Shared responsibility (10 min)
Overview: AWS secures the cloud; the customer secures what they put in it. The more managed the service, the less patching but the same identity/data/configuration duties.
- Compare EC2 and Lambda row by row (OS patching moves, IAM and secrets do not).
- Teaching cue: the two-column table from the learner chapter, filled in live with learner suggestions.
- Check: give three things still yours when you run a Lambda function.

### 3.4 IAM principals: roles, not keys (20 min)
Overview: root, IAM user, role, federated identity. Roles hand out temporary credentials; programs on AWS get a role's credentials from the platform.
- Why long-lived keys are the main leak source (links forward to W01-T09).
- Trust policy (who may assume) vs permissions policy (what it may do).
- ARN anatomy: read left to right.
- Teaching cue: demonstrate `aws sts get-caller-identity` from the learner's SSO profile (needs a real sandbox account) and read the ARN aloud.
- Check: where do a Lambda function's credentials come from?

### 3.5 Reading a policy line by line (25 min)
Overview: the core skill. Walk a short JSON policy (the queue example in the learner file, or a fresh one) line by line, then apply default deny, explicit deny wins, union within one account.
- Version is the language version, not a date.
- Allow vs Deny; Action list; Resource ARN; `"*"`.
- Show an over-broad version (`sqs:*` on `*`) and ask what changes.
- Teaching cue: "predict before reveal": give five requests; learners hold up Allow/Deny cards before you answer. Finish with one Condition example.
- Check: a role has an Allow on `s3:GetObject` for a bucket and a Deny on the same action for one prefix. What happens to that prefix?

### 3.6 Billing alarms and budgets (10 min)
Overview: both warn, neither stops spend. The alarm uses the estimated-charges metric in us-east-1 and needs billing alerts enabled. Budgets update up to three times a day and can forecast.
- Alerts lag; "alert low, send to a mailbox someone reads, test it".
- Where cost surprises hide (open endpoints, LLM keys, NAT gateways, load balancers later).
- Teaching cue: show the CloudWatch alarm page and the Budgets page side by side; ask which one can look ahead.
- Check: name two reasons an alarm might not fire.

### 3.7 Root hygiene and CloudTrail (10 min)
Overview: do not use root except for root-only tasks; MFA; no root access keys; group email; monitoring. CloudTrail event history keeps 90 days of management events per Region and is how you verify hygiene.
- Teaching cue: open CloudTrail event history in the sandbox and show a sign-in event; ask "how would we know if root had been used?".
- Check: why is "we never use root" a claim and "CloudTrail shows no root activity" evidence?

### 3.8 Console walk-through before the lab (15 min)
Overview: a guided tour of the places learners will use in W1-L4: IAM roles and policy editor, billing and budgets, CloudWatch alarms, S3 bucket permissions page. Console labels change often; tell learners to trust the docs over screenshots.
- Do not perform the lab steps; show where things are.

### 3.9 Open questions and the customer-review checklist (10 min, within the 2 h)
Open Q&A, one "what would you check first at a customer?" round using the two-minute review checklist in the learner chapter.

### 3.10 Lambda and function URLs (10 min, start of Thursday 11:00 lab)
Overview: a function is code plus an execution role; a function URL is a public HTTPS endpoint. `AuthType` is `AWS_IAM` or `NONE`; with `NONE` anyone with the URL can call it if the resource policy grants public access.
- Options for a lock: SigV4, a bearer token checked in code (fail closed), API Gateway, reserved concurrency as a brake.
- Plan instructor note: the starter template requires a bearer token from Secrets Manager. Tell learners why: it is the first least-privilege decision they make for a customer.
- Teaching cue: ask "this function calls a paid LLM API with our key; what can a stranger do with the URL?".
- Check: what does a 403 on a `NONE` function URL usually point to? (A missing resource-policy permission.)

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L4` AWS first steps by hand (D2, D3) | 2.5 | Sandbox account configured by hand: billing alarm, scoped role, private S3 bucket | Billing alarm active; role denied outside its bucket (policy simulator screenshot); bucket private; root user never used (CloudTrail check). Flag: FAULT SEC-ROOT (seeded). |
| `W1-L6` Serverless 'hello' by hand (D2) | 1.5 | Lambda function with a function URL deployed from the CLI | Public URL returns 200; logs visible in CloudWatch; cold vs warm latency recorded; deployed from CLI in <20 min |

Instructor only: the SEC-ROOT fault details are in the assessment pack, not in these materials. Do not give hints beyond the 0/10/25/40 ladder.

## 5. Common misconceptions and stall points
- "Budget = spending cap." Say: it notifies, with delay. Ask what they would still need to prevent.
- "The Deny is just documentation." Run the five-request exercise again.
- "Root is the admin I should use." Say: use it for a short list of root-only tasks; the day-to-day identity is a role.
- "My function URL is secret because the address is long." Say: obscurity is not authentication; URLs end up in logs, history and chat.
- "Everything is global." Show the Region selector and the empty list.
- **Plan stall point 1:** SSO and AWS CLI profile set-up. Pre-stage a profile check; budget 20 minutes of floating-instructor time on Day 1. Do not spend lesson time on it on Wednesday.
- The plan says the function URL is "public by default". The AWS docs say you must choose an `AuthType`; the URL is public only if you pick `NONE` and the resource policy grants public access. Teach the documented behaviour and flag the wording to the program owner.

## 6. Checks for understanding
1. What are the three evaluation rules? *Default deny; explicit Deny wins; same-account identity and resource policies add up.*
2. Why does a Lambda function not need an access key? *The platform gives it the execution role's temporary credentials.*
3. Trust policy vs permissions policy? *Who may assume the role vs what it may do.*
4. Two limits of a billing alarm? *Needs billing alerts and us-east-1; lags; triggers on current, not forecast, charges; does not stop spend.*
5. Why is `NONE` dangerous on an LLM-calling function? *Anyone can spend your key's money and quota.*
6. What is Regional and what is not? *Most resources are Regional; the billing metric is in us-east-1; IAM objects belong to the account [Unverified wording].*

## 7. Facilitation notes
- **Format:** 2 h instruction on Wednesday afternoon with frequent "predict before reveal" prompts; learners are in their final trios from Wednesday morning.
- **Ladder:** 0–10 min stuck, instructor does nothing; 10–25 asks a question; 25–40 gives a hint; 40+ direct help. Log hints and the stall point. Do not start the ladder clock on the SSO profile issue; fix it first.
- **Cost and safety:** sandbox accounts only; no real keys on screen; fake account `123456789012` in slides. Remind learners that nothing in W1-L4 or W1-L6 needs long-lived keys. Delete the function and URL at the end of the lab (a `NONE` URL's resource policy is not deleted with it).
- **Pre-stage:** working SSO profile per learner; billing alerts preference enabled by the organisers if the sandbox needs it (check the sandbox owner); a screenshot-free handout of the two-minute review checklist.
- **Tone:** blameless. "Everyone opens an over-broad policy once."
- **Day-3 pace:** the plan flags week 1 as the highest-risk week; check end-of-day reflections.

## 8. Sources
Opened while preparing (all fetched 2026-12-07):
- https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html (index page only)
- https://aws.amazon.com/compliance/shared-responsibility-model/
- https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html
- https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html
- https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html
- https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html
- https://docs.aws.amazon.com/lambda/latest/dg/urls-configuration.html, urls-auth.html, urls-invocation.html
- [Unverified] that IAM objects are account-wide rather than Regional (general knowledge; page not opened). [Unverified] the exact Lambda-vs-EC2 patching split beyond the Shared Responsibility page's EC2/S3 examples.
