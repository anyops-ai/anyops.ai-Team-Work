# EC2, S3 and IAM roles: compute, storage and temporary credentials

> Week 2 · Topic W02-T05 · Read before/after: read the "Identity" sections before Wednesday 09:00, re-read the whole chapter before the lab · About 55 min to read

## What you will learn

- What an EC2 instance, an instance type and an AMI are, and what you pay for while they exist.
- The difference between EBS and instance store, and which one survives a stop or terminate.
- How S3 really stores data (a flat key space, not folders), what storage classes and versioning are for, and what "encrypted" means for an S3 bucket today.
- Why a program on EC2 should use an instance profile and short-lived credentials, never a static access key.
- The single most confusing IAM idea, **trust policy versus permission policy**, explained with a worked example and a table of error messages.
- How STS and `AssumeRole` hand out temporary credentials, and what a presigned URL actually grants.

## Why this matters for a Forward Deployed Engineer

Kestrel Freight's supervisors retype driver exception notes into a shared spreadsheet. Suppose your first deliverable is a small service that collects the notes as files and stores them for analysis. The customer's IT lead asks three questions in the first meeting: "Where does it run?", "Where is the data and is it encrypted?" and "How does the service get its AWS password?" If your answer to the third question is "I pasted an access key into a config file", the meeting is over. An FDE is trusted with a customer's cloud account only if they can answer all three calmly and show evidence: an instance with a role, a bucket with a clear configuration, and a policy that grants exactly what the service needs.

## Before you start

- Week 1 AWS core model (W01-T06): accounts, regions, the idea of an IAM principal and a policy. See `../week-01/W01-T06_aws-core-model-and-first-steps_LEARNER.md`.
- Week 2 VPC chapter (W02-T02): an instance lives in a subnet and is protected by a security group. See `W02-T02_vpc-and-networking-on-aws_LEARNER.md`.
- You can read JSON and run commands in a shell.

All AWS commands in this chapter need a real AWS account and are labelled `illustrative` unless stated. The one snippet that is `tested locally` only signs a URL offline with fake keys; it never calls AWS.

---

## 1. EC2 in one page

**EC2 (Elastic Compute Cloud)** rents you a virtual machine, called an **instance**. You choose three things at launch: an AMI (what software), an instance type (how big), and where it lives (Region, subnet, security group).

**AMI (Amazon Machine Image).** The AWS docs define it as "an image that provides the software that is required to set up and boot an Amazon EC2 instance". It also carries a block device mapping that says which disks to attach. An AMI is specific to a Region, operating system, processor architecture, root volume type and virtualization type. You can copy an AMI to another Region. When someone says "launch Amazon Linux", they mean "launch an instance from an AMI that contains Amazon Linux".

**Instance type.** The name encodes what you get. From the AWS naming page: the first position is the *series* (for example `c`), the second is the *generation* (for example `7`), the third is *options* (for example `g` for AWS Graviton processors, `d` for instance store volumes), and after the dot comes the *size* (for example `large`).

```text
 m 7 g . large
 | | |   |
 | | |   +-- size
 | | +------ option: g = AWS Graviton (Arm) processor
 | +-------- generation
 +---------- series: m = general purpose   (t = burstable performance, c = compute optimized)
```

Two practical consequences. First, an Arm (`g`) instance needs an Arm AMI and an Arm-built container image; an x86 image will not run. Second, sizes change price, so launching a bigger type "just in case" is a cost decision. The sandbox in this program restricts large types; if a launch is denied, that is a guardrail, not a bug.

**Instance states and money.** Per the AWS docs, "as soon as the state of an instance changes to `shutting-down` or `terminated`, you stop incurring charges for that instance". Termination is permanent and "all data stored on instance store volumes is permanently lost". A *stopped* instance stops the instance charge, but disks that still exist (EBS volumes) keep costing money. We cover why in the next section.

**User data and metadata.** You can pass a startup script (user data) at launch. Once running, the instance can ask a link-local address, `169.254.169.254`, about itself (its ID, its AMI, and, as you will see, its role credentials). That address is the **Instance Metadata Service (IMDS)**.

---

## 2. Disks: EBS versus instance store

| Property | EBS volume | Instance store |
|---|---|---|
| What it is | Network-attached block storage, "durable, block-level storage device that you can attach to your instances" | Disks "physically attached to the host computer" |
| Survives instance stop? | Yes. "EBS volumes persist independently from the running life of an EC2 instance." | No. Data is lost on stop, hibernate or terminate |
| Survives reboot? | Yes | Yes |
| Survives terminate? | Only if the volume is set to be kept (see below) | No |
| Extra price | Charged per provisioned volume while it exists | "No additional charge"; included in the instance price |
| Typical use | Operating system disk, databases | Cache, scratch space, buffers |
| Attach later? | Yes, same Availability Zone | No. Only at launch |

Sources for the table: the EBS volumes and instance store pages listed under Further reading.

Two facts worth memorising:

1. An EBS volume and its instance must be in the **same Availability Zone**.
2. Instance store data is "cryptographically erased" when the instance stops, hibernates or terminates, so never keep the only copy of anything there. If you must keep it, "manually copy that data to more persistent storage, such as an Amazon EBS volume, an Amazon S3 bucket".

**What happens to the root disk on terminate?** The usual default is that the root EBS volume is deleted with the instance, while extra volumes you attach are kept. [Unverified: the page I opened for this setting returned only a title; I am relying on general knowledge, so check `DeleteOnTermination` in the EC2 docs and in your own launch.] The reliable habit is to look at it, not assume:

```bash
# illustrative: needs a real account
aws ec2 describe-instances --instance-ids i-0123456789abcdef0 \
  --query "Reservations[].Instances[].BlockDeviceMappings[].{Device:DeviceName,DeleteOnTermination:Ebs.DeleteOnTermination}"
```

**Snapshots** are point-in-time backups of an EBS volume. Orphaned volumes and old snapshots are a classic source of surprise bills. At the end of a session, list your volumes and delete the ones you do not need.

---

## 3. S3: buckets, keys and "folders" that are not folders

**S3 (Simple Storage Service)** stores **objects** (bytes plus metadata) in **buckets**. A bucket name is globally unique across all AWS accounts, and the bucket lives in one Region. Each object is identified by its **key**, a string.

The AWS walkthrough says it plainly: "The Amazon S3 data model is a flat structure: You create a bucket, and the bucket stores objects. There is no hierarchy of subbuckets or subfolders, but you can emulate a folder hierarchy."

So the key `exports/nightly/2026-12-01.csv` is one string. The part up to a delimiter (usually `/`) is called a **prefix**:

```text
bucket:  kestrel-demo-notes            (illustrative name)
keys:    inbox/2026-12-01/note-0001.txt
         inbox/2026-12-01/note-0002.txt
         exports/nightly/2026-12-01.csv
         README.txt
prefixes at the top level: "inbox/", "exports/"
```

Why you care: **prefixes are what you grant access on**. The console shows "folders" because it asks S3 to list with `prefix` and `delimiter=/`. Your IAM policy can use that same prefix to say "this role may touch only `exports/nightly/`".

### 3.1 Two ARN shapes you must keep apart

An ARN (Amazon Resource Name) identifies a resource in a policy. S3 has two shapes, and mixing them up is the most common S3 policy bug:

| You are controlling... | Resource ARN looks like | Example actions |
|---|---|---|
| The **bucket** itself (listing, location) | `arn:aws:s3:::kestrel-demo-notes` | `s3:ListBucket` |
| **Objects** inside it | `arn:aws:s3:::kestrel-demo-notes/exports/nightly/*` | `s3:GetObject`, `s3:PutObject` |

Listing is a bucket-level action, so to restrict *which prefix may be listed* you attach a condition on `s3:prefix` to the bucket ARN statement. AWS's own walkthrough does exactly this with `"Condition": {"StringLike": {"s3:prefix": ["Development/*"]}}` on the bucket ARN, and puts `s3:GetObject`/`s3:PutObject` on `.../Development/*`. Read that walkthrough before the lab; it is the best short explanation of prefix-scoped access.

### 3.2 Storage classes

Every object has a storage class. The default is S3 Standard. You pick other classes to trade price, retrieval fees and speed. Names below are from the AWS storage class comparison table.

| Class (API name) | Designed for | Minimum storage duration | Notes |
|---|---|---|---|
| S3 Standard (`STANDARD`) | Frequently accessed data | None | Default |
| S3 Intelligent-Tiering (`INTELLIGENT_TIERING`) | Unknown or changing access patterns | None | Per-object monitoring fee; no retrieval fees |
| S3 Standard-IA (`STANDARD_IA`) | Infrequent access, still millisecond reads | 30 days | Retrieval fee per GB; 128 KB minimum billable size |
| S3 One Zone-IA (`ONEZONE_IA`) | Re-creatable, infrequent data | 30 days | One Availability Zone only, so not resilient to losing that zone |
| S3 Glacier Instant Retrieval (`GLACIER_IR`) | Archive read about once a quarter | 90 days | Millisecond access |
| S3 Glacier Flexible Retrieval (`GLACIER`) | Archive; minutes-to-hours retrieval | 90 days | Must restore first |
| S3 Glacier Deep Archive (`DEEP_ARCHIVE`) | Rarely read archive | 180 days | Must restore first |

Prices change; look them up on the S3 pricing page instead of memorising numbers. The rule of thumb is enough: **cheaper storage means more expensive or slower reads, plus minimum durations**. Deleting a Standard-IA object after 5 days still bills you for 30.

You move objects between classes with **lifecycle rules** (for example "transition to Standard-IA after 30 days, expire after 365"). That is a configuration on the bucket, not code in your service.

### 3.3 Versioning

By default a bucket is *unversioned*: overwrite an object and the old bytes are gone. With **versioning** enabled, S3 keeps every version. Deleting inserts a **delete marker** instead of removing the data, and you can restore a previous version. Costs: each version is the whole object, "if you have three versions of an object stored, you are charged for three objects". Once enabled, versioning "can never return to an unversioned state", only be *suspended*. Pair versioning with a lifecycle rule that expires old versions, or storage grows forever.

### 3.4 Block Public Access

**S3 Block Public Access (BPA)** is a set of four on/off settings that override any policy or ACL that would make data public. The four names, exactly as AWS writes them:

- `BlockPublicAcls`
- `IgnorePublicAcls`
- `BlockPublicPolicy`
- `RestrictPublicBuckets`

They can be set per bucket, per account, or (via AWS Organizations) per organization. AWS recommends turning on all four for your account. "By default, new buckets, access points, and objects don't allow public access", but a careless bucket policy could change that; BPA is the safety net that stops it. BPA does not change existing policies, so turning it off again re-exposes anything that was public.

### 3.5 Encryption: what "encrypted" means today

This is the section where old tutorials mislead you, so read it slowly.

**At rest (server-side).** AWS now states: "Amazon S3 now applies server-side encryption with Amazon S3 managed keys (SSE-S3) as the base level of encryption for every bucket in Amazon S3. Starting January 5, 2023, all new object uploads to Amazon S3 are automatically encrypted at no additional cost and with no impact on performance."

Read the details carefully:

- It applies to **new object uploads** after the date. Of enabling default encryption, AWS says "Objects uploaded before default encryption was enabled will not be encrypted" (existing objects are not rewritten).
- Your options for the bucket default are **SSE-S3** (S3 managed keys), **SSE-KMS** (keys in AWS Key Management Service, which you can control and audit), and **DSSE-KMS** (dual-layer). SSE-C (customer-provided keys) is not supported as a *default*.
- With SSE-KMS you get key policies, key rotation control and a KMS audit trail, but you pay KMS request charges and you are subject to KMS request-per-second quotas.
- If a PUT request carries its own encryption headers, those win over the bucket default.

**In transit.** Encryption at rest says nothing about the wire. To require HTTPS you add a bucket-policy deny on requests where `aws:SecureTransport` is false. This pattern is widely used; confirm the exact syntax in the S3 documentation before you rely on it.

```json
{
  "Sid": "DenyInsecureTransport",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::kestrel-demo-notes", "arn:aws:s3:::kestrel-demo-notes/*"],
  "Condition": {"Bool": {"aws:SecureTransport": "false"}}
}
```

*(illustrative; not run)*

**How to check instead of assuming.** Do not trust a console badge or your memory. Ask the bucket and the object:

```bash
# illustrative: needs a real account
aws s3api get-bucket-encryption --bucket kestrel-demo-notes
aws s3api head-object --bucket kestrel-demo-notes --key exports/nightly/2026-12-01.csv
# the head-object response includes a ServerSideEncryption field when the object is encrypted
```

When a security finding says a bucket is "not encrypted", ask three questions: Which definition of encrypted does the rule use (any server-side encryption, or KMS with a customer-managed key)? Is the finding about the bucket's configuration, or about specific old objects? What does the evidence say right now? A good engineer writes down the rule being applied and the command output that proves the state. That is also how you answer a customer auditor.

To set the default explicitly, the documented CLI shape for SSE-S3 is:

```bash
# illustrative: needs a real account (shape copied from the AWS docs example)
aws s3api put-bucket-encryption --bucket kestrel-demo-notes --server-side-encryption-configuration '{
  "Rules": [ { "ApplyServerSideEncryptionByDefault": { "SSEAlgorithm": "AES256" } } ]
}'
```

For SSE-KMS the algorithm string is `aws:kms` together with a `KMSMasterKeyID`; S3 does not validate the key ID you give it in `PutBucketEncryption`, so double-check it.

---

## 4. Why not a static access key on the instance?

A static key (an IAM user's access key ID plus secret) never expires on its own. Put it on an instance and the following become your problem:

- It ends up in shell history, backups, AMIs you create from the instance, and screenshots.
- Anyone who can read the instance's disk gets the permanent key.
- Rotation means touching every machine.
- When it leaks you find out from the bill.

A **role** solves this by handing out **temporary credentials** that expire and are refreshed automatically. For EC2 the mechanism is the **instance profile**.

**Instance profile.** A container that passes one IAM role to an instance. The AWS docs: "An instance profile can contain only one IAM role." If you create the role in the console, "the console automatically creates an instance profile and gives it the same name as the role"; with the CLI you create both separately. In the EC2 launch screen, the dropdown is actually a list of instance profile names.

```text
  you attach            EC2 fetches temporary keys                your code
  instance profile  ->  from the role on the instance's behalf -> boto3 / aws cli find them
  (one role inside)     (rotated before they expire)             automatically, no key in code
```

**How your code gets the credentials.** AWS SDKs and the CLI look through a *credential provider chain*; on EC2 they end up asking IMDS. You never write a key. You can see it work by hand using IMDSv2, which uses a session token:

```bash
# illustrative: run on an EC2 instance (commands copied from the AWS docs pattern)
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" \
        -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -H "X-aws-ec2-metadata-token: $TOKEN" \
     http://169.254.169.254/latest/meta-data/iam/security-credentials/
# prints the role name; appending it to that path returns temporary keys and an expiry time
```

Why the two-step token? IMDSv2 requires a `PUT` first and then a header on `GET`. AWS explains this defends against open firewalls, reverse proxies and SSRF (server-side request forgery) bugs: a web app tricked into fetching a URL usually cannot make the `PUT` with custom headers. By default an instance accepts v1 or v2; you can configure an instance to require v2 only. Whether your launch default already enforces that depends on the AMI and account settings, so check it rather than assume. [Unverified: current account-wide default.]

**Changing a role later.** AWS notes "To update permissions for an instance, replace its instance profile. We do not recommend removing a role from an instance profile, because there is a delay of up to one hour before this change takes effect." Expect IAM changes to take a short while to propagate.

---

## 5. Trust policy versus permission policy

Every IAM role has **two different kinds of policy**. The AWS AssumeRole reference says it in one sentence: "a role trust policy that specifies *who* can assume the role, and a permissions policy that specifies *what* can be done with the role."

Think of a staff badge:

- The **trust policy** is the list of people the security desk will hand this badge to. It answers "who may put the badge on?"
- The **permission policy** is what the badge opens once someone is wearing it. It answers "what can the wearer do?"

You need both. A long permission list with the wrong trust policy means nobody can wear the badge. A perfect trust policy with an empty permission policy means they can wear it and open nothing (roles have no permissions by default).

```text
             TRUST POLICY                               PERMISSION POLICY
       (attached to the role as its                (attached to the role as an
        "assume role policy document")              identity policy)
   "Who is allowed to call sts:AssumeRole?"     "What may the session do?"
              |                                              |
 caller --> [ sts:AssumeRole ] --allowed?--> temporary credentials --> [ s3:PutObject ... ] --allowed?--> S3
              ^ checked here                                              ^ checked here
```

### 5.1 Worked example

Kestrel's nightly report builder runs on EC2 and must **write** CSV files to one place in a bucket. Names are placeholders.

**Trust policy** on role `report-writer` (illustrative): "the EC2 service may hand this role to an instance".

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

- `Principal` says *who*. Here it is a **service principal**, EC2.
- `Action` is `sts:AssumeRole`: the right to ask STS for this role's credentials.
- There is no `Resource` field, because the resource is the role itself.

**Permission policy** on the same role (illustrative): "write objects under `exports/nightly/` and nothing else".

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WriteNightlyExportsOnly",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::kestrel-demo-notes/exports/nightly/*"
    }
  ]
}
```

- `Action` says *what*. `Resource` says *on which objects*. No `Principal` field: the principal is whoever wears the role.

What this role can do: put objects whose key starts with `exports/nightly/`. What it cannot do: read anything, list anything, delete anything, or write under `inbox/`. IAM is **deny by default**: if no statement allows an action, it is denied. An explicit `Deny` anywhere beats every `Allow`.

### 5.2 Which side is broken? Read the error

| What you see | Which policy is the problem | What to check |
|---|---|---|
| `AccessDenied` ... `not authorized to perform: sts:AssumeRole` | **Trust policy** (or the caller lacks permission to call `AssumeRole`) | Is the caller's principal listed in the trust policy? Is any condition (for example MFA, external ID) unmet? |
| Instance starts but the SDK finds no credentials | Instance profile not attached, or not yet propagated | `aws ec2 describe-iam-instance-profile-associations`; wait a minute; check IMDS |
| `AccessDenied` ... `not authorized to perform: s3:GetObject` (or `PutObject`) after you assumed the role fine | **Permission policy** | Action name? Resource ARN shape (bucket vs `/*`)? A prefix condition? An explicit deny, or a bucket policy deny? |
| `ExpiredToken` | Session ended | Refresh credentials; long-running code must use the SDK's refresh, not a copied key |

A fast way to know which stage you are at: `aws sts get-caller-identity` shows who you currently are. If it prints `...:assumed-role/report-writer/...`, assumption worked and any remaining `AccessDenied` is about permissions.

### 5.3 Same account versus cross account

- **Cross-account:** both sides must say yes. The role's trust policy must trust the other account, and the caller's own account must grant the caller permission to call `AssumeRole` on that role ARN.
- **Same account:** the AWS docs give two options: attach a policy to the caller allowing `sts:AssumeRole` (as long as the trust policy trusts the account), or "add the user as a principal directly in the role's trust policy". The reason, in AWS's words: the trust policy "acts as an IAM resource-based policy", and a resource-based policy that names a same-account principal needs no additional identity-based policy.

Trusting `"AWS": "arn:aws:iam::123456789012:root"` does **not** mean "only the root user". It means "this account", and then each principal in the account still needs permission to assume the role (unless it is named directly).

### 5.4 Other trust relationships you will meet

The same trust-policy idea appears elsewhere with a different `Principal`:

| Who wears the role | `Principal` in trust policy | Chapter |
|---|---|---|
| An EC2 instance | `{"Service": "ec2.amazonaws.com"}` | this one |
| A Lambda function | `{"Service": "lambda.amazonaws.com"}` | W01-T06 |
| A person or tool in another account | `{"AWS": "arn:aws:iam::<account>:role/..."}` | below |
| A GitHub Actions workflow | `{"Federated": "arn:aws:iam::<account>:oidc-provider/token.actions.githubusercontent.com"}` with action `sts:AssumeRoleWithWebIdentity` | `W02-T06_github-actions-and-oidc-to-aws_LEARNER.md` |

When you reach the GitHub OIDC chapter, remember: that trust policy is still only "who may wear the badge"; the ECR or S3 permissions are a separate document.

---

## 6. STS and AssumeRole

**STS (Security Token Service)** is the AWS service that issues temporary credentials. `AssumeRole` is the call "who I am, plus a role ARN, gives me credentials as that role".

Response elements, per the AWS API reference: `Credentials` (an access key ID, a secret access key and a session token), and `AssumedRoleUser` (an ARN and ID that include the session name you chose).

```bash
# illustrative: needs a real account and permission to assume this role
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/report-writer \
  --role-session-name yash-debugging-2026-12-09 \
  --duration-seconds 900
```

Realistic shape of the output (values are fake):

```json
{
  "Credentials": {
    "AccessKeyId": "ASIAEXAMPLEEXAMPLE00",
    "SecretAccessKey": "<secret, shown once>",
    "SessionToken": "<long token>",
    "Expiration": "2026-12-09T10:15:00+00:00"
  },
  "AssumedRoleUser": {
    "AssumedRoleId": "AROAEXAMPLE:yash-debugging-2026-12-09",
    "Arn": "arn:aws:sts::123456789012:assumed-role/report-writer/yash-debugging-2026-12-09"
  }
}
```

Things to notice:

- Temporary access key IDs start with `ASIA`; long-lived user keys start with `AKIA`. A quick visual check when reading a leaked-key report. [Unverified: I did not open the IAM identifiers page that documents these prefixes, so confirm there.]
- There is a **session token** as well; all three values are needed together.
- `Expiration` is a hard stop.
- The `Arn` uses `assumed-role/<role-name>/<session-name>`, which is what appears in CloudTrail. The session name is a label **you** choose; make it identify the person or job. It must be 2 to 64 characters from a limited set (letters, digits and `_+=,.@-`).

**Duration.** `DurationSeconds` ranges from 900 (15 minutes) up to the role's maximum session duration (1 to 12 hours; the default if you do not specify is 3600). If you assume a role *from another assumed role* (role chaining), "role chaining limits your AWS CLI or AWS API role session to a maximum of one hour".

**Session policies.** You can pass an extra policy when assuming. The session's permissions are the **intersection** of the role's permissions and the session policy, so a session policy can only shrink access, never grow it. This is how a service can hand a customer-specific, narrower session without creating more roles.

**Using it from code.** In Python you rarely call `assume_role` by hand. You configure a profile (`role_arn` plus `source_profile`) or rely on the instance profile, and boto3 refreshes credentials for you. Calling `assume_role` yourself is appropriate when you need a narrow session for a single task, for example signing one presigned URL, as shown next.

---

## 7. Presigned URLs: what they actually grant

Sometimes someone without AWS credentials (a driver's phone, a customer's browser) must download or upload one object. A **presigned URL** is a URL that carries a signature and an expiry, so S3 accepts the request without a login.

What it is, per the AWS docs: you provide credentials plus a bucket, an object key, an HTTP method (`GET`, `PUT`, `HEAD`...) and an expiry. "The credentials used by the presigned URL are those of the AWS Identity and Access Management (IAM) principal who generated the URL." And: "presigned URLs are bearer tokens that grant access to those who possess them."

So three things follow:

1. **It grants one operation on one key, borrowed from the signer.** Anyone holding the URL can do exactly that operation until it expires. The URL cannot do more than the signer was allowed to do.
2. **It is only as safe as the place you paste it.** If it lands in a chat, a log line or a browser history, whoever sees it has the access. Short expiry is the main control.
3. **The signer's credentials limit the lifetime.** "If you created a presigned URL using a temporary credential, the URL expires when the credential expires." That includes an instance profile (typically about 6 hours) and an `AssumeRole` session (default 1 hour). A long `ExpiresIn` on a short session is silently cut short. A user's long-lived key can sign for up to 7 days with SigV4, which is why long-lived keys are doubly dangerous.

Other facts from the docs: with the CLI or SDKs the expiry can be as high as 7 days; the console allows 1 minute to 12 hours. S3 checks the expiry "at the time of the HTTP request", so a download that started before the deadline continues after it. The URL can be used multiple times until it expires. Uploading with a presigned `PUT` replaces an existing object with the same key.

### 7.1 Generate and inspect one (tested locally)

This snippet needs `pip install boto3` and uses **fake keys**. Signing is a local computation, so no AWS call happens and nothing is validated. It `tested locally` with Python 3.10 and boto3 in a virtual environment.

```python
import boto3
from botocore.config import Config
from urllib.parse import urlparse, parse_qs

s3 = boto3.client(
    "s3", region_name="us-east-1",
    aws_access_key_id="AKIAEXAMPLEEXAMPLE00",
    aws_secret_access_key="exampleexampleexampleexampleexample0000",
    config=Config(signature_version="s3v4"),
)
url = s3.generate_presigned_url(
    "get_object",
    Params={"Bucket": "kestrel-demo-notes", "Key": "reports/2026-12-01.pdf"},
    ExpiresIn=300,                      # 5 minutes
)
u, q = urlparse(url), parse_qs(urlparse(url).query)
print(u.scheme + "://" + u.netloc + u.path)
for k in ["X-Amz-Algorithm", "X-Amz-Credential", "X-Amz-Date", "X-Amz-Expires", "X-Amz-SignedHeaders"]:
    print(k, "=", q[k][0])
```

Output when run:

```text
https://kestrel-demo-notes.s3.amazonaws.com/reports/2026-12-01.pdf
X-Amz-Algorithm = AWS4-HMAC-SHA256
X-Amz-Credential = AKIAEXAMPLEEXAMPLE00/20261207/us-east-1/s3/aws4_request
X-Amz-Date = 20261207T034444Z
X-Amz-Expires = 300
X-Amz-SignedHeaders = host
```

Notice what the URL contains: the **access key ID** of the signer (in `X-Amz-Credential`), the **expiry in seconds** (`X-Amz-Expires = 300`), and a signature (not printed here). With temporary credentials it would also contain a security token. It does **not** contain the secret key.

### 7.2 Control and audit

- You can add a bucket policy that denies requests whose signature is too old, using the `s3:signatureAge` condition key (value in milliseconds; AWS's example denies signatures older than 600000 ms, ten minutes).
- CloudTrail S3 **data events** and S3 server access logs record requests made with a presigned URL. They identify the *signer*, not who used the URL. Data events are not enabled by default and cost extra.
- AWS's guidance to tie a URL to an application user: sign with a unique STS role session per issuance and record the issuance yourself.
- You cannot revoke a single URL. You make it useless by letting it expire or by removing or disabling the signing credential. [Unverified: whether removing the signer's *permission* (rather than the credential) immediately blocks already-issued URLs; test it in the sandbox before telling a customer.]

---

## 8. Cost and clean-up for this chapter

What costs money while it exists:

| Resource | Why it bills | Clean-up |
|---|---|---|
| Running EC2 instance | Per second or hour while running (instance type dependent) | Terminate it (stop is not enough if you want the disk gone) |
| EBS volume and snapshots | Per provisioned GB until deleted, even if the instance is stopped | Delete orphaned volumes and old snapshots |
| S3 objects | Per GB-month, plus request and transfer fees; every version is billed | Empty the bucket (including old versions) before deleting it |
| SSE-KMS | KMS key monthly fee and per-request charges | Schedule key deletion only after you are sure nothing needs the data |
| Elastic IP not attached | Public IPv4 addresses are billed [Unverified current rule; check pricing page] | Release unused addresses |
| NAT gateway (from the VPC chapter) | Hourly plus data processed | Delete after labs |

Teardown order that avoids stuck deletes: terminate instances, delete volumes and snapshots you created, empty and delete buckets (including all object versions and delete markers), detach and delete the instance profile and role, then check the billing dashboard the next morning.

---

## Common mistakes and how to avoid them

1. **Putting an access key on the instance "just for now".** It becomes permanent. Use an instance profile from the first launch.
2. **Granting `s3:*` on `*` because the first `AccessDenied` was annoying.** Read the error, find the action and ARN, and add exactly that.
3. **Mixing bucket and object ARNs.** `s3:ListBucket` needs `arn:aws:s3:::bucket`; `s3:GetObject` needs `arn:aws:s3:::bucket/prefix/*`.
4. **Confusing "who can assume" with "what it can do".** Fix an `AssumeRole` error in the trust policy; fix an S3 `AccessDenied` in the permission policy.
5. **Believing a presigned URL is "private because nobody knows it".** It is a bearer token. Short expiry, narrow signer, and never log it.
6. **Assuming "encrypted" has one meaning.** Say which mechanism (SSE-S3 or SSE-KMS), for which objects, with what evidence.
7. **Trusting the console "folder" view.** Folders are a display trick over key prefixes. A key like `inbox//x` or a key with a trailing slash is just another string.
8. **Forgetting versions at teardown.** A versioned bucket is not empty until every version and delete marker is gone.

---

## Try it yourself

These are practice items, not the graded lab. Answers describe what good looks like.

1. **Decode an instance type.** Explain `r7gd.2xlarge` and say whether it can run an x86-only container image. *Good answer:* memory-optimised series, 7th generation, Graviton (Arm) processor, local instance store disks; size 2xlarge; it cannot run an x86-only image, and its local disks vanish on stop.
2. **Sort the failures.** Match each message to the policy to fix: (a) `not authorized to perform: sts:AssumeRole on resource: arn:aws:iam::123456789012:role/nightly`; (b) `not authorized to perform: s3:PutObject on resource: arn:aws:s3:::demo/archive/x.csv` from a session that already shows `assumed-role/nightly/...` in `get-caller-identity`. *Good answer:* (a) trust policy (or the caller's own right to call AssumeRole); (b) permission policy, probably the `Resource` prefix or a missing action.
3. **Read a bucket ARN statement.** A teammate wrote `"Action": "s3:ListBucket", "Resource": "arn:aws:s3:::demo/*"`. Why will listing fail? *Good answer:* `ListBucket` is checked against the bucket ARN with no `/*`; the statement as written never matches.
4. **Presigned URL expiry puzzle.** A script on EC2 assumes a role with the default session length and signs a URL with `ExpiresIn=86400` (24 hours). After about an hour the URL stops working. Why? *Good answer:* the URL's life is capped by the signing session's credentials (default one hour for `AssumeRole`), so the longer `ExpiresIn` is ignored in effect.
5. **Run the offline presign snippet** from section 7.1 with `ExpiresIn=60`, and find the number 60 in the output. Then change the key name and observe the path change. *Good answer:* `X-Amz-Expires = 60`; only the path differs.

---

## Self-check

1. What is the difference between an AMI and an instance type?
2. Which of EBS and instance store loses data when an instance is stopped, and why?
3. S3 has no real folders. What is a prefix, and why does it matter for IAM?
4. What does S3 do by default today about server-side encryption for new uploads, and what does it *not* do for old objects?
5. State in one sentence each: what the trust policy of a role controls, and what the permission policy controls.
6. A presigned URL was created from an EC2 instance profile. What caps its lifetime?
7. Name two reasons an instance profile is safer than an access key file on disk.
8. In `aws sts get-caller-identity`, what ARN shape tells you that role assumption succeeded?

<details>
<summary>Answers</summary>

1. The AMI is the software image (OS and block device mapping) the instance boots from; the instance type is the hardware size and family. The AMI must be compatible with the type (for example Arm versus x86).
2. Instance store. It is on disks physically attached to the host, and its data does not persist through stop, hibernate or terminate. EBS is network storage that persists independently of the instance.
3. A prefix is the leading part of a key up to a delimiter such as `/`. IAM policies can scope `s3:ListBucket` with an `s3:prefix` condition and object actions with a `prefix/*` resource, so a role can be limited to one "folder".
4. New uploads are automatically encrypted with SSE-S3 (since 5 January 2023) at no extra cost. Objects uploaded before default encryption was enabled are not re-encrypted. You can choose SSE-KMS or DSSE-KMS as the bucket default instead.
5. Trust policy: who may assume the role. Permission policy: what the role's session may do.
6. The role credentials the instance profile provides, which last for roughly 6 hours at most, or the configured expiry, whichever is earlier.
7. Credentials are temporary and rotate automatically, so there is nothing permanent to leak into a repo, an AMI or a backup; and nothing to rotate by hand across machines. Also, it ties access to a role that can be audited and narrowed.
8. `arn:aws:sts::<account>:assumed-role/<role-name>/<session-name>`.

</details>

---

## Glossary

- **AMI**: image used to boot an instance; Region-specific.
- **ARN**: Amazon Resource Name, the unique identifier of an AWS resource.
- **Assume role**: ask STS for temporary credentials for a role.
- **Block Public Access (BPA)**: four settings that override policies/ACLs that would expose S3 data publicly.
- **EBS**: Elastic Block Store, durable network disks for EC2.
- **IMDS**: Instance Metadata Service at `169.254.169.254`; IMDSv2 requires a session token.
- **Instance profile**: wrapper that passes one IAM role to an EC2 instance.
- **Instance store**: temporary disks on the host; lost when the instance stops or terminates.
- **KMS**: AWS Key Management Service; holds keys for SSE-KMS.
- **Permission policy**: what a role's session may do.
- **Prefix**: leading part of an S3 key up to a delimiter.
- **Presigned URL**: URL carrying a signature and expiry that grants one operation using the signer's access.
- **SSE-S3 / SSE-KMS**: server-side encryption with S3-managed keys or KMS keys.
- **STS**: Security Token Service, issuer of temporary credentials.
- **Trust policy**: who may assume a role.

---

## Further reading

All opened while writing this chapter (December 2026). AWS console labels and defaults change; the docs win over this text.

- Default encryption: https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html . The source for the 5 January 2023 change and the SSE options.
- Presigned URLs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html . Who can sign, expiry rules, `s3:signatureAge`, auditing.
- Block Public Access: https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html . The four settings by name.
- Storage classes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html . Comparison table with minimum durations.
- Versioning: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html . Delete markers and the three bucket states.
- Prefix-scoped access walkthrough: https://docs.aws.amazon.com/AmazonS3/latest/userguide/walkthrough1.html . The clearest worked example of bucket versus object ARNs and `s3:prefix` conditions.
- Instance profiles: https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html . One role per profile; propagation delay.
- AssumeRole API: https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html . Trust versus permission policy sentence, duration, session policies.
- Instance metadata service: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html . IMDSv2 token flow.
- Instance store lifetime: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html . Table of which events lose data.
- EBS volumes: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html . Persistence and same-AZ rule.
- AMIs: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html . What an AMI is specific to.
- Instance type names: https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html . How to decode `c7gn.xlarge`.
- Terminating instances: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html . Billing stops at shutting-down; instance store data is lost.

---

## How this connects to your lab

Lab `W2-L5` (2 h) asks you to run an EC2 instance that reads one S3 prefix through an instance profile, with no static keys, a presigned URL that expires in 5 minutes, and an encrypted bucket. The bucket has a seeded fault (`SEC-UNENCRYPTED`) that you must find yourself. This chapter gives you the vocabulary and the checking habits: separate the trust policy from the permission policy, test denial as well as access, and prove the state of the bucket with a command rather than a belief. It deliberately does not give you the policies, the commands in order, or the fault's answer. When something is denied, say out loud which stage failed (assume, then permission) before you change anything. Clean up the instance, volumes and bucket when you finish, and tag what you create so the sandbox guardrails can see it.
