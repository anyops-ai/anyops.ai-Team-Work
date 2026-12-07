# IAM least privilege in practice

> Week 3 · Topic W03-T05 · Read before the Tuesday 16:45 lab (about 30 minutes of it is background) and again after · About 45 min to read

## What you will learn

- How to read an IAM policy statement (`Effect`, `Action`, `Resource`, `Condition`) and say, in one sentence, who can do what to which thing.
- How AWS decides "allow" or "deny": implicit deny, explicit deny, and why one `Deny` beats any number of `Allow` statements.
- What permissions boundaries and service control policies (SCPs) are, at concept level, and why they can only take permissions away.
- How to use the IAM policy simulator to test a policy before and after you change it, including a "must still work" list and a "must now fail" list.
- What IAM Access Analyzer does (external access findings, policy validation, policy generation, unused access), and which parts cost money.
- A repeatable method for shrinking an over-broad policy using evidence instead of guesses, and the over-broad patterns to look for first (`*` actions, `*` resources, `iam:PassRole`, `s3:*`).

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's first prototype ran for two weeks under a role someone created with `AdministratorAccess` "just to get unblocked". Nothing went wrong. Then a customer's security reviewer asked a simple question in a meeting: "If this container is compromised, what can the attacker do?" The honest answer was "everything in the account, including deleting the database backups". As the FDE you do not get to say "we will fix it later" when the customer's IT lead is in the room. You need to be able to open a policy, explain it in plain language, and shrink it safely without breaking the product on a Friday. Least privilege is also the habit that makes every other security conversation easier: if each workload can only touch its own bucket and queue, a leaked credential is a small incident instead of a large one.

## Before you start

You should already have:

- The IAM basics from Week 1: users, roles, policies, and why we use roles with short-lived credentials instead of long-lived keys (see `W01-T06_aws-core-model-and-first-steps_LEARNER.md`).
- Roles, instance profiles and STS from Week 2 (see `W02-T05_ec2-s3-and-iam-roles-sts_LEARNER.md`), and the OIDC role used by GitHub Actions (see `W02-T06_github-actions-and-oidc-to-aws_LEARNER.md`).
- The ECS task role idea from earlier today (see `W03-T04_ecs-fargate-behind-an-alb_LEARNER.md`): the task role is what your application code uses.

You do not need a real AWS account to read this chapter. Anything that needs an account is labelled. Snippets are marked `illustrative` (not run against AWS) or `tested locally` (run on a laptop).

## 1. Reading a policy: the four questions

An identity-based policy is a JSON document attached to a user, group or role. It contains a list of statements. Every statement answers four questions.

| Element | Question it answers | Example |
|---|---|---|
| `Effect` | Allow or Deny? | `"Allow"` |
| `Action` | Which API operations? | `"s3:GetObject"` |
| `Resource` | On which things (identified by ARN)? | `"arn:aws:s3:::kestrel-reports/*"` |
| `Condition` (optional) | Only when what is true? | `"StringEquals": {"aws:RequestedRegion": "us-east-1"}` |

An ARN (Amazon Resource Name) is the unique identifier of an AWS thing. S3 is the usual source of confusion because a bucket and the objects inside it have different ARNs:

```text
arn:aws:s3:::kestrel-reports        <- the bucket itself (needed for s3:ListBucket)
arn:aws:s3:::kestrel-reports/*      <- every object in the bucket (needed for s3:GetObject, s3:PutObject)
```

Here is a small policy. Read it before reading the explanation.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReports",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::kestrel-reports/exports/*"
    },
    {
      "Sid": "ListOnlyTheExportsFolder",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::kestrel-reports",
      "Condition": {
        "StringLike": { "s3:prefix": ["exports/*"] }
      }
    }
  ]
}
```

`illustrative`. In plain language: "This principal may read objects whose key starts with `exports/` in the bucket `kestrel-reports`, and may list only keys under `exports/`. It may do nothing else in S3, and nothing at all in any other service."

Notice three things:

1. `"Version": "2012-10-17"` is the policy language version. Always write it exactly like this. It is not a date you update.
2. The two statements need different `Resource` values, because listing acts on the bucket and reading acts on objects. A very common bug is giving `s3:GetObject` on the bucket ARN, which matches nothing.
3. The policy never says "deny". Everything not allowed is already denied. That is the next section.

### Action wildcards and what they hide

`Action` supports `*` as a wildcard: `s3:Get*` means every action starting with `Get` in S3, `s3:*` means every S3 action, and `*` alone means every action in every service. A wildcard is a bet that the service will never add a dangerous action with a matching name. Services do add actions over time, so `s3:*` today may include more power next year without anyone editing the policy.

### NotAction and NotResource (read with care)

`NotAction` means "every action except these". An `Allow` with `NotAction` is almost always far broader than the author intended. If you see `"Effect": "Allow", "NotAction": "iam:*"`, read it as "allow everything in AWS except IAM". Treat it as a red flag in review.

## 2. How AWS decides: implicit deny, explicit deny, allow

The official summary from the AWS documentation (policy evaluation logic) is three sentences:

- By default, all requests are implicitly denied (except for the account root user, which has full access).
- A request must be explicitly allowed by a policy to be allowed.
- An explicit deny overrides an explicit allow.

Define the words:

- **Implicit deny**: nothing in any policy mentioned the action, so the answer is no. This is the default state.
- **Explicit allow**: a statement with `Effect: Allow` matched the request.
- **Explicit deny**: a statement with `Effect: Deny` matched the request. Nothing can override this inside the same evaluation.

A simplified outline of the order AWS follows for a request inside one account (from the same documentation page):

```text
1. Is there any matching explicit Deny in any applicable policy
   (SCP, resource policy, identity policy, boundary, session policy)?   -> yes: DENY
2. Do organisation policies (SCPs) allow it?  (if the account is in an organisation)  -> no: DENY
3. Does a resource-based policy allow it (some cases allow outright)?
4. Does an identity-based policy allow it?                                -> no: DENY
5. Does the permissions boundary (if any) allow it?                       -> no: DENY
6. Does the session policy (if any) allow it?                             -> no: DENY
7. Otherwise: ALLOW
```

This is a teaching summary. The real flow has exceptions, for example resource-based policies in the same account can allow certain principals directly, and role trust policies and KMS key policies must explicitly allow access. When it matters, read the official flow charts (links at the end). The point for this chapter is the shape: **many gates, and a request must get through all of the applicable ones. A single explicit deny stops it.**

### A toy evaluator you can run

To make the rule concrete, here is a tiny evaluator written for teaching. It handles only `Effect`, `Action` and `Resource` with `*` wildcards. It ignores `Condition`, boundaries, SCPs, resource policies and every other real feature, so never use it to make a security decision. `tested locally` (Python 3.10, standard library only).

```python
from fnmatch import fnmatchcase

def as_list(x): return x if isinstance(x, list) else [x]

def matches(stmt, action, resource):
    a = any(fnmatchcase(action.lower(), p.lower()) for p in as_list(stmt["Action"]))
    r = any(fnmatchcase(resource, p) for p in as_list(stmt["Resource"]))
    return a and r

def decide(policies, action, resource):
    stmts = [s for p in policies for s in as_list(p["Statement"])]
    hits = [s for s in stmts if matches(s, action, resource)]
    if any(s["Effect"] == "Deny" for s in hits): return "explicitDeny"
    if any(s["Effect"] == "Allow" for s in hits): return "allowed"
    return "implicitDeny"
```

With one broad policy (`Allow s3:* on *`) and one guard policy (`Deny s3:DeleteObject on arn:aws:s3:::kestrel-audit-logs/*`), the output was:

```text
== broad only
  s3:GetObject       arn:aws:s3:::kestrel-reports/2026/a.csv         -> allowed
  s3:DeleteObject    arn:aws:s3:::kestrel-audit-logs/x.log           -> allowed
  sqs:SendMessage    arn:aws:sqs:us-east-1:123456789012:q            -> implicitDeny
== broad + deny guard
  s3:GetObject       arn:aws:s3:::kestrel-reports/2026/a.csv         -> allowed
  s3:DeleteObject    arn:aws:s3:::kestrel-audit-logs/x.log           -> explicitDeny
  sqs:SendMessage    arn:aws:sqs:us-east-1:123456789012:q            -> implicitDeny
```

What to notice:

- `sqs:SendMessage` is denied in both runs even though no policy says "deny SQS". That is the implicit deny.
- Adding the `Deny` flips exactly one row. A `Deny` is a precise scalpel, an `Allow` with `*` is a very wide net.
- The words `allowed`, `explicitDeny` and `implicitDeny` are the same three values the real policy simulator returns.

### Explicit deny is a guardrail, not a fix

You will see teams "fix" an over-broad `Allow` by adding `Deny` statements for the scary things. It works, but it is fragile: the deny list has to name every dangerous thing, forever. Prefer shrinking the `Allow` so that the dangerous things were never granted. Use explicit deny for guardrails you really want to be absolute, for example "nobody in this account may delete the audit log bucket", and use it in organisation-level controls (next section).

## 3. Boundaries and SCPs at concept level

Two more policy types limit what identity policies can grant. Neither one gives permissions by itself.

**Permissions boundary.** A managed policy you attach to a single user or role as a maximum. The AWS documentation says the entity "can perform only the actions that are allowed by both its identity-based policies and its permissions boundaries". Think of two overlapping circles: the effective permissions are the overlap.

```text
 Identity policy allows:   { s3:*, sqs:*, iam:CreateUser }
 Boundary allows:          { s3:*, cloudwatch:*, ec2:* }
 Effective permissions:    { s3:* }          <- intersection
```

The classic use is delegation: let a team lead create roles for their own workloads, but only if every role they create carries a standard boundary, so they cannot create a role more powerful than themselves. Boundaries apply to users and roles, not to groups.

**Service control policy (SCP).** A policy in AWS Organizations attached to an organisation root, an organisational unit (OU) or an account. It sets the maximum permissions for every principal in the affected accounts. The documentation says the effective permissions are the intersection of the identity policy, the SCP and any boundary: all must allow the action, and an explicit deny in any of them wins. Typical SCPs: "no one may leave the organisation", "only these Regions may be used", "nobody may disable CloudTrail".

Key points to remember:

- Both are **ceilings**. Neither grants access. If your role has no `s3:GetObject` in its identity policy, a boundary that allows `s3:*` will not add it.
- SCPs are commonly described as not restricting principals in the organisation's management account. [Unverified: I did not open the Organizations documentation page that states this; check it before relying on it in a design.]
- You will meet SCPs mostly as a surprise: "my policy allows it but I get AccessDenied". When the account is in an organisation, ask the platform team whether an SCP is denying the action. The AWS documentation notes you may need to contact your Organizations administrator to learn whether an SCP is denying a request.
- In this program's lab account you will probably not have SCPs to edit. Understand them so that you can read an error and ask the right question.

## 4. The IAM policy simulator

The simulator evaluates policies without calling the real service, so you can test safely. The AWS documentation describes two modes:

- **Principal mode**: choose an existing user, role or group and test the policies attached to it. You can also add extra policies or a boundary to the simulation without attaching them.
- **Custom mode**: paste in one or more policies you are drafting and test them on their own.

For each action and resource you ask about, the result is `allowed`, `explicitDeny` or `implicitDeny`, and when the decision came from a statement the simulator shows which one. In the console it lives on the IAM section of the AWS console; the page and its layout change from time to time, so search for "IAM policy simulator" in the docs rather than memorising a menu path.

### What the simulator does not do

Read the limits before you trust a green result. From the AWS documentation:

- It does not make a real service call. It tells you what authorization would say, not whether the bucket exists or the object is there.
- It does not know real-world context. If your policy uses a condition such as `aws:SourceIp` or `aws:MultiFactorAuthPresent`, **you** must supply a value for that key, otherwise the condition may not be satisfied and the action shows as denied. The simulator reports `MissingContextValues` to help.
- Results "can differ from your live AWS environment" for some advanced setups (VPC endpoint policies, role chaining, several resource policies on one resource). AWS recommends confirming against the live environment after simulating.
- It does not support resource control policies (RCPs).
- For SCPs it tells you allow or deny but does not show the matched SCP statement.

### Worked example 1: the CLI form with a condition

The simulator is also available through the CLI and API, which is useful when you want a repeatable test. The command for policies you hold as text is `aws iam simulate-custom-policy`. Its documented options include `--policy-input-list`, `--action-names` (no wildcards allowed), `--resource-arns` and `--context-entries`. This example is `illustrative` (it needs an AWS account and credentials to run), but its structure follows the documented synopsis.

Suppose the policy in `export-job-policy.json` is:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::kestrel-exports/daily/*",
      "Condition": {
        "StringEquals": { "aws:RequestedRegion": "us-east-1" }
      }
    }
  ]
}
```

Test one action that must work:

```bash
aws iam simulate-custom-policy \
  --policy-input-list file://export-job-policy.json \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::kestrel-exports/daily/2026-03-02.csv \
  --context-entries "ContextKeyName=aws:RequestedRegion,ContextKeyValues=us-east-1,ContextKeyType=string"
```

Expected shape of the result (`illustrative`):

```json
{
  "EvaluationResults": [
    {
      "EvalActionName": "s3:PutObject",
      "EvalDecision": "allowed",
      "MatchedStatements": [ { "SourcePolicyId": "PolicyInputList.1" } ],
      "MissingContextValues": []
    }
  ]
}
```

Now test one that must fail, and then the same allowed action with a missing context value:

```bash
# Must fail: wrong prefix
aws iam simulate-custom-policy --policy-input-list file://export-job-policy.json \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::kestrel-exports/private/payroll.csv \
  --context-entries "ContextKeyName=aws:RequestedRegion,ContextKeyValues=us-east-1,ContextKeyType=string"
# expected: "EvalDecision": "implicitDeny", "MatchedStatements": []

# Same allowed action but no region supplied
aws iam simulate-custom-policy --policy-input-list file://export-job-policy.json \
  --action-names s3:PutObject \
  --resource-arns arn:aws:s3:::kestrel-exports/daily/2026-03-02.csv
# expected: not allowed, with "aws:RequestedRegion" listed in MissingContextValues
```

What to notice: the third run is not a bug in the policy. The simulator simply was not told the Region. Always read `MissingContextValues`.

The official CLI reference shows one more detail worth knowing: when you test one action against several resources, the top-level result reports the most restrictive decision across all resources. If you need the answer per resource, read `ResourceSpecificResults`.

### Worked example 2: Principal mode for an existing role

For a role that already exists, use `aws iam simulate-principal-policy` and pass the role's ARN as `--policy-source-arn` (check the exact option names with `aws iam simulate-principal-policy help`). The idea is the same: a list of actions and resources, a decision per pair. `illustrative`, requires an account:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789012:role/kestrel-export-job \
  --action-names s3:GetObject s3:DeleteObject sqs:SendMessage \
  --resource-arns arn:aws:s3:::kestrel-exports/daily/2026-03-02.csv \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]' --output table
```

A common result table when the role is over-broad:

```text
--------------------------------
|   SimulatePrincipalPolicy    |
+------------------+-----------+
|  s3:GetObject    |  allowed  |
|  s3:DeleteObject |  allowed  |   <- should this job delete exports? probably not
|  sqs:SendMessage |  allowed  |   <- why does an export job send messages?
+------------------+-----------+
```

The table is a teaching mock-up, not captured output. The skill being taught is the review question in the comments: for each `allowed` that the job does not need, ask whether it should be removed.

### Build two lists before you change anything

Before editing a policy, write down:

1. **Must still work**: every action the workload really performs (for example `s3:PutObject` on `daily/*`).
2. **Must now fail**: things that should be impossible after the change (for example `s3:DeleteObject`, any other bucket, any IAM action).

Run both lists against the old policy (to see the baseline), then against the new policy. A change is good when the first list is all `allowed` and the second list is all denied.

## 5. IAM Access Analyzer

IAM Access Analyzer is a group of capabilities. The AWS documentation lists them; learn what each does and whether it costs money (pricing is from the AWS pricing page at the time of writing; amounts change, so check the page rather than relying on numbers here).

| Capability | What it does | Cost (per the pricing page) |
|---|---|---|
| **External access analyzer** | Finds resources shared with someone outside your "zone of trust" (your account or organisation): public S3 buckets, cross-account roles, shared snapshots and so on. Produces **findings**. | Described as provided at no additional charge |
| **Policy validation** | Checks a policy you write against policy grammar and AWS best practices; returns `ERROR`, `SECURITY_WARNING`, `WARNING` and `SUGGESTION` findings. | Described as provided at no additional charge |
| **Policy generation** | Reads your CloudTrail logs and generates a policy template from what an entity actually did over a period of up to 90 days. | Described as no additional charge; standard S3 request charges apply for reading CloudTrail logs in your bucket |
| **Unused access analyzer** | Finds unused roles, unused access keys and passwords, and unused services and actions for active roles. | Paid, per IAM role or user analysed per month |
| **Custom policy checks** | Checks whether a policy grants *new* access compared to a reference or allows actions you consider critical. | Paid, per check (API request) |
| **Internal access analyzer** | Shows which principals inside your organisation can reach selected critical resources. | Paid, per resource monitored per Region per month |

Cost habit: before enabling anything that is billed per role or per resource, ask whoever owns the budget. In this program, the free capabilities (external access, validation, generation) are the ones you will use. Treat "unused access" as a paid feature to discuss, not to switch on casually.

### External access findings

When you create an external access analyzer you choose a **zone of trust** (your account, or your whole organisation). The analyzer examines resource-based policies on supported resource types (S3 buckets, IAM roles, KMS keys, Lambda functions, SQS queues, Secrets Manager secrets, SNS topics, snapshots, ECR repositories, EFS, DynamoDB and others) and creates a finding when a policy grants access to a principal outside the zone of trust.

Important details from the documentation:

- It analyses resources in the **Region where the analyzer is enabled**. To cover all your Regions, create an analyzer in each Region you use.
- After you create or change a policy, the analyzer re-evaluates within about 30 minutes, and it also scans periodically. You can trigger a rescan from the finding page or the `StartResourceScan` API operation.
- A finding is not automatically a problem. You review each one: intended and safe (archive it with a note) or unintended (fix the policy, rescan, and confirm the finding resolves).

A finding looks conceptually like this (`illustrative`, simplified):

```text
Resource:   arn:aws:s3:::kestrel-exports
Type:       AWS::S3::Bucket
Finding:    Public access  (principal: *)
Action:     s3:GetObject
Status:     Active
```

The right response depends on facts only your team knows: is this bucket supposed to serve a public website? If not, the bucket policy needs fixing. If yes, archive the finding with a rule or a note so that the next real finding stands out.

### Policy validation

Validation is the cheap, fast check that you should run on every policy you write, in the console JSON editor or via the CLI. The CLI form is `aws accessanalyzer validate-policy` with `--policy-document` and `--policy-type` (`IDENTITY_POLICY`, `RESOURCE_POLICY`, `SERVICE_CONTROL_POLICY`, `RESOURCE_CONTROL_POLICY`). Findings have a type:

- `ERROR`: part of the policy will not work.
- `SECURITY_WARNING`: the policy allows access AWS considers overly permissive.
- `WARNING`: not a security issue, but not best practice.
- `SUGGESTION`: stylistic improvement.

For example, the AWS CLI reference shows a role trust policy that produced a `SUGGESTION` for an empty `Sid`, and an `ERROR` because `sts:AssumeRole` is the wrong action for a web-identity principal (the right one is `sts:AssumeRoleWithWebIdentity`). Validation catches this class of mistake before you wait for an `AccessDenied` in production.

### Policy generation from CloudTrail

Policy generation answers the question "what did this role actually use?". The documented process:

1. You choose a date range of up to 90 days and the CloudTrail trail that records the account's events. A trail must be enabled for the account; you also provide a service role that lets Access Analyzer read the trail's logs and last-accessed information.
2. Access Analyzer generates a policy template from the events.
3. You **review and customise** it: replace placeholder resource ARNs, add conditions, add actions for services where only service-level information was available.
4. You create a managed policy from it and attach it. After checking, you remove the over-broad policy.

Limits you must know (all from the documentation):

- **Data events are not covered.** It does not identify action-level activity for data events such as S3 object-level operations, so a generated policy for an S3-heavy job may be missing exactly the object permissions you need.
- **`iam:PassRole` is not tracked** by CloudTrail and so is not in generated policies. If the workload creates resources with roles, you must add `PassRole` by hand, narrowly.
- It reviews all CloudTrail events, **including denied ones**. Read the output rather than pasting it.
- The generated policy is available in the console for 7 days. You can have one at a time in the console.
- Do not use it for auditing; use CloudTrail for that.
- It treats activity in the chosen window as the truth. A once-a-quarter job will be missed if your window is a week. That is why generation is **evidence to start from, not a final answer**.

Other evidence sources worth knowing:

- **Last accessed information** (per service and per action for some services) in the IAM console shows when a role last used each service. A service not used for 90 days is a candidate for removal.
- **CloudTrail event history and trails**: search for `AccessDenied` errors after a change to see what you broke.
- **Reading the code**: grep for AWS SDK calls (`boto3.client(...)`, `.put_object(`). Evidence from code tells you what the application can call, evidence from CloudTrail tells you what it did call. You want both.

## 6. A method for shrinking an over-broad policy

Here is the method used in practice. Follow it every time; the steps keep a risky change boring.

1. **Inventory.** Which principal uses this policy (role, user, CI)? Which workload runs as that principal? What is it for? If nobody can say, find out before touching anything.
2. **Collect evidence.** Last-accessed data, a policy generated from CloudTrail, and a read of the code. Write the evidence next to each permission you keep: "used by `export.py` line 41".
3. **Draft the smaller policy.** Start from the evidence. Narrow each of `Action`, `Resource` and (where useful) `Condition`. Keep a short comment or `Sid` per statement explaining why it exists.
4. **Validate.** Run Access Analyzer policy validation. Fix errors and security warnings.
5. **Simulate.** Run the "must still work" and "must now fail" lists against old and new.
6. **Roll out safely.** Attach the new policy alongside the old one first, test the workload, then detach the old one. Keep the old policy document saved so you can restore it quickly.
7. **Watch.** After removal, watch for `AccessDenied` in CloudTrail and application logs for at least one full business cycle (including that monthly job nobody remembered). Add what is genuinely needed, with a reason.
8. **Record.** Write down what you removed and why, in the pull request or ticket.

### Worked example A: the `s3:*` export job

Starting policy attached to the role `kestrel-export-job`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:*", "Resource": "*" },
    { "Effect": "Allow", "Action": "sqs:*", "Resource": "*" }
  ]
}
```

`illustrative`. Step 1: the job reads rows from the database, writes a CSV to the bucket `kestrel-exports` under `daily/`, and posts one message to the queue `export-done`. Step 2: evidence. The code calls `put_object` once (grep shows the key prefix `daily/`) and `send_message` once. Last-accessed shows no other S3 or SQS use.

Step 3: draft.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WriteDailyExports",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::kestrel-exports/daily/*"
    },
    {
      "Sid": "AnnounceDone",
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-1:123456789012:export-done"
    }
  ]
}
```

What changed: `s3:*` on every bucket in the account became one action on one prefix. `sqs:*` (including `DeleteQueue` and `PurgeQueue`) became `SendMessage` on one queue. Step 5: the "must work" list has `s3:PutObject` on `daily/x.csv` and `sqs:SendMessage` on `export-done`. The "must fail" list has `s3:GetObject` on any key, `s3:PutObject` on another bucket, `sqs:PurgeQueue` and `iam:CreateUser`. Step 7: watch for `AccessDenied`. If the job later needs `s3:GetObject` to verify its own upload, you will find out the same day and add it with a reason.

Notice that this draft uses no `Condition`. Conditions are an extra layer, not a requirement for every statement. Add them when you have a real fact to enforce, such as a Region or a required tag.

### Worked example B: the support engineer who can "look at things"

Starting user policy attached to a group of support engineers:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "rds:*", "Resource": "*" },
    { "Effect": "Allow", "Action": "secretsmanager:*", "Resource": "*" }
  ]
}
```

`illustrative`. Why people write this: support needs to see whether the database is up and read one credential. What it actually allows: delete any database and its snapshots, read **every** secret in the account, and change any secret. Evidence-first rewrite: support only ever calls `describe` operations and reads one secret.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "SeeDatabaseStatus",
      "Effect": "Allow",
      "Action": ["rds:DescribeDBInstances", "rds:DescribeDBSnapshots", "rds:ListTagsForResource"],
      "Resource": "*"
    },
    {
      "Sid": "ReadOneSupportSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:kestrel/support-readonly-*"
    }
  ]
}
```

What to notice: some `Describe*` and `List*` actions do not support resource-level permissions, so `"Resource": "*"` is the correct, documented choice for them; this is not laziness. How do you know which actions support resource-level permissions? The Service Authorization Reference lists, per action, the resource types it supports (link below). The trailing `-*` in the secret ARN is there because Secrets Manager appends a random suffix to a secret's ARN. Also notice that the support engineer can read a secret value, which is sensitive: ask whether a human should have that at all, or whether a break-glass process with approval would be safer.

### Worked example C: `iam:PassRole` on `*`

`iam:PassRole` is a permission, not an API call. It controls whether a principal may hand a role to an AWS service (for example, give a role to a Lambda function when creating the function). The AWS documentation explains the risk directly: if a user is not allowed to use S3 but can pass a role that allows S3 to a service, the service can perform S3 actions on the user's behalf. So `PassRole` is a path to privilege escalation: a deploy role that may pass any role can attach `AdministratorAccess`-level roles to things it creates.

Starting policy on a CI deploy role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "lambda:*", "Resource": "*" },
    { "Effect": "Allow", "Action": "iam:PassRole", "Resource": "*" }
  ]
}
```

`illustrative`. Rewrite: allow the deploy role to update one function, and to pass only the one execution role that function uses, only to Lambda.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DeployOneFunction",
      "Effect": "Allow",
      "Action": ["lambda:UpdateFunctionCode", "lambda:UpdateFunctionConfiguration", "lambda:GetFunction"],
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:scan-events-handler"
    },
    {
      "Sid": "PassOnlyTheHandlerRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::123456789012:role/scan-events-handler-exec",
      "Condition": {
        "StringEquals": { "iam:PassedToService": "lambda.amazonaws.com" }
      }
    }
  ]
}
```

The `iam:PassedToService` condition key restricts which service the role can be handed to (documented in the PassRole page). Two documented warnings: `PassRole` only works within one account, and the AWS docs say not to control who can pass a role by tagging the role and using `ResourceTag`, because the results are not reliable. Also, because CloudTrail does not log `PassRole` itself, generated policies will miss it; to see which role was passed to a service, look at the log for the call that created or modified the receiving resource (for Lambda, `CreateFunction`).

## 7. Over-broad patterns: a review checklist

When you review a policy (yours or someone else's), scan for these in this order:

| Pattern | Why it hurts | What to ask |
|---|---|---|
| `"Action": "*"` or `"Resource": "*"` together | Same as administrator access | Is this the intended admin role? If not, stop here |
| `service:*` (for example `s3:*`, `ec2:*`) | Includes delete, policy-change and future actions | Which 2 to 5 actions are really called? |
| `"Resource": "*"` on actions that do support resource ARNs | Applies to every bucket, queue, key, secret | Which exact ARN or prefix? |
| `iam:PassRole` with `Resource: "*"` | Privilege escalation path | Which exact role, passed to which service? |
| `iam:*`, `iam:Create*`, `iam:Attach*`, `iam:Put*Policy` | Lets the principal grant itself more | Does a workload ever need to change IAM? Usually no |
| `sts:AssumeRole` on `*` | Can become any role whose trust allows it | Which roles may it assume? |
| `Allow` with `NotAction` | Almost always much broader than intended | Rewrite as an explicit list |
| `secretsmanager:GetSecretValue` on `*`, `kms:Decrypt` on `*` | Reads every secret or decrypts everything | Which secret, which key? |
| Long-lived access keys on a user used by software | Hard to rotate, easy to leak | Can this be a role with short-lived credentials? |
| A `Principal` of `"*"` in a resource policy without a `Condition` | Public access | Is this intentionally public? |

Wildcards inside an ARN are not always bad. `arn:aws:s3:::kestrel-exports/daily/*` is precise and good. The test is not "does it contain a star" but "does the star reach more than the job needs".

## Common mistakes and how to avoid them

- **Using `AdministratorAccess` to unblock yourself and forgetting it.** Keep a note in the pull request: "temporary, remove by date". Better, start narrow and add on `AccessDenied`.
- **Trusting the generated policy without reading it.** It can include denied calls, miss data events and `PassRole`, and uses placeholders. Review every line.
- **Giving `s3:GetObject` on the bucket ARN, or `s3:ListBucket` on the object ARN.** The bucket and object ARNs are different; match the action to the right one.
- **Fixing an over-broad `Allow` by piling on `Deny` statements.** Shrink the allow instead; keep `Deny` for absolute guardrails.
- **Simulating without context values and concluding the policy is broken.** Check `MissingContextValues`.
- **Treating a simulator `allowed` as proof it works in production.** It checks authorization only; the live environment (VPC endpoint policies, SCPs, resource policies) may still say no. Test the real workload in a safe environment.
- **Removing a permission and not watching long enough.** Some jobs run monthly. Check scheduled jobs before declaring victory.
- **Believing a boundary or SCP gives permission.** They only cap.
- **Archiving an Access Analyzer finding to make the dashboard green.** Archive only with a written reason.
- **Enabling a paid analyzer without asking.** Unused access analysis is billed per role or user.

## Try it yourself

These are practice exercises, not the graded lab. You can do the first three with no AWS account.

1. **Explain a policy in plain English.** Take the policy in Worked example C (second version). Write two sentences: what the deploy role may do, and what it may not do. *A good answer* names the function, the exact role it may pass, the Lambda-only restriction, and notes that it cannot create new functions or touch any other service.
2. **Evaluate by hand.** A role has two policies: `Allow s3:* on *` and `Deny s3:PutObject on arn:aws:s3:::kestrel-audit/*`. For each of these, write `allowed`, `explicitDeny` or `implicitDeny`: (a) `s3:GetObject` on `kestrel-audit/x`, (b) `s3:PutObject` on `kestrel-audit/x`, (c) `s3:PutObject` on `kestrel-exports/x`, (d) `ec2:RunInstances` on `*`. *A good answer*: (a) allowed, (b) explicitDeny, (c) allowed, (d) implicitDeny. Optionally check with the toy evaluator in section 2 (copy it into a file; use a virtual environment or just `python3`).
3. **Build the two lists.** For a job that reads one DynamoDB table (`bookings`) and writes logs to CloudWatch Logs, write a "must still work" list of 3 actions and a "must now fail" list of 4 actions. *A good answer* includes `dynamodb:GetItem` and `dynamodb:Query` on the table ARN, `logs:CreateLogStream` and `logs:PutLogEvents`, and fails such as `dynamodb:DeleteTable`, `dynamodb:Scan` on another table, `s3:GetObject`, `iam:PassRole`.
4. **Rewrite one over-broad statement.** Given `{"Effect":"Allow","Action":"ec2:*","Resource":"*"}` for a script that only starts and stops two named instances, rewrite it. *A good answer* lists `ec2:StartInstances` and `ec2:StopInstances` on the two instance ARNs plus `ec2:DescribeInstances` on `*` (describe actions do not take resource-level restrictions). Check the Service Authorization Reference for how each action scopes. If you have an account and approval, validate it with `aws accessanalyzer validate-policy`.
5. **Read a finding.** Imagine Access Analyzer reports that the role `partner-sync` can be assumed by account `999999999999`. List three questions you would ask before deciding whether to fix or archive it. *A good answer*: who owns that account, is there a contract or ticket for the integration, and does the trust policy require an external ID or other condition?

## Self-check

1. What is the difference between an implicit deny and an explicit deny?
2. A role has `Allow s3:*` on `*` and a separate policy with `Deny s3:DeleteBucket` on `*`. Can it delete a bucket?
3. Why does `s3:ListBucket` use a different `Resource` than `s3:GetObject`?
4. A permissions boundary allows `s3:*` and `ec2:*`. The role's identity policy allows `s3:*` and `dynamodb:*`. Which actions are effective?
5. Name two things a policy generated from CloudTrail will not capture for you.
6. Which Access Analyzer capabilities did the pricing page describe as paid?
7. Why is `iam:PassRole` on `Resource: "*"` dangerous?
8. You simulate an allowed-looking action and get a denial with a key in `MissingContextValues`. What is the most likely cause?

<details>
<summary>Answers</summary>

1. Implicit deny means no policy mentioned the action, so the default (no) applies. Explicit deny means a statement with `Effect: Deny` matched, and it overrides every allow.
2. No. An explicit deny overrides the allow.
3. Listing acts on the bucket (the bucket ARN), while reading acts on objects (the `/*` ARN).
4. Only `s3:*`, the intersection. `ec2:*` is not in the identity policy and `dynamodb:*` is not in the boundary.
5. Any two of: S3 data events (object-level actions), `iam:PassRole`, activity outside the date window (for example a quarterly job), resource ARNs (you replace placeholders yourself).
6. Unused access analysis (per role or user) and custom policy checks (per check); the internal access analyzer is also billed.
7. The principal can pass any role in the account to a service, so it can make that service act with more permissions than the principal has, which is privilege escalation.
8. The policy has a `Condition` on that key and you did not supply a value for it in the simulation.
</details>

## Glossary

- **ARN**: Amazon Resource Name, the unique identifier of an AWS resource.
- **Identity-based policy**: a policy attached to a user, group or role.
- **Resource-based policy**: a policy attached to a resource (for example a bucket policy) that names who may use it.
- **Implicit deny**: the default no when nothing allows a request.
- **Explicit deny**: a `Deny` statement that matches; it always wins.
- **Permissions boundary**: a managed policy on a user or role that sets the maximum permissions its identity policies can grant.
- **SCP (service control policy)**: an AWS Organizations policy that sets the maximum permissions for accounts in an OU or organisation.
- **Condition key**: a named fact about the request (Region, IP, tag, MFA) that a `Condition` can test.
- **Zone of trust**: the account or organisation that Access Analyzer treats as "inside".
- **Finding**: an Access Analyzer result about a resource, policy or role that you review.
- **Privilege escalation**: using a permission you have to obtain permissions you were not meant to have.
- **Least privilege**: granting only the permissions needed for the task, on only the resources needed.

## Further reading

All URLs below were opened while writing this chapter.

- Policy evaluation logic: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html . The official summary of default deny, explicit deny and how policy types combine.
- How the enforcement code decides: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html . The ordered evaluation steps, including the resource-policy exceptions.
- Permissions boundaries: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html . The delegation example and the intersection rule.
- Testing policies with the policy simulator: https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html . Modes, what the simulator does not do, condition keys.
- `aws iam simulate-custom-policy`: https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-custom-policy.html . Exact options and the shape of results.
- What is IAM Access Analyzer: https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html . The list of capabilities and supported resource types.
- Access Analyzer pricing: https://aws.amazon.com/iam/access-analyzer/pricing/ . Which features are free and which are billed. Check it again before enabling anything.
- Policy generation: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html . How generation works and its documented limits.
- `aws accessanalyzer validate-policy`: https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/validate-policy.html . Policy validation options and finding types.
- Passing roles to services: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html . Why `PassRole` is sensitive and how to scope it.

Not opened, but referenced above and worth bookmarking: the Service Authorization Reference (https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html) [Unverified: link taken from the policy generation page; page content not read].

## How this connects to your lab

In lab `W3-L5` you will tighten IAM policies for the stack, using the policy simulator and Access Analyzer, and you will reduce three over-broad policies with simulator evidence. You will not be handed the answers. You will be expected to apply the method in section 6: find out what each principal really does, build a "must still work" and a "must now fail" list, test before and after, and write down the evidence for what you kept. The pass criteria involve Access Analyzer showing no unintended external access and each reduction being backed by simulator evidence, so keep your simulator inputs and outputs (a short file in your repo is enough). Remember the cost and safety habits: use the free Access Analyzer features, do not enable paid analyzers without approval, and never test policy changes by pasting long-lived access keys anywhere.
