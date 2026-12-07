# W02-T05 · EC2, S3 and IAM roles / STS — TUTOR GUIDE
> Week 2 · Wed 09:00–10:30 (instruction 1.5 h) then 10:30–12:30 (lab 2 h `W2-L5`) · CLD block · Domains D2, D3
> Learner companion: W02-T05_ec2-s3-and-iam-roles-sts_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Explain what an AMI, an instance type, EBS and instance store are, and say which survive a stop or a terminate.
- Describe S3 as a flat key space with prefixes, and choose a storage class and versioning setting with a reason.
- State precisely what "encrypted" means for an S3 bucket today, and verify it with a command instead of a console badge.
- Explain why an instance profile beats a static key, and read the credentials flow (IMDS, STS, temporary keys).
- Separate a role's **trust policy** (who may assume) from its **permission policy** (what the session may do), and use that to diagnose an `AccessDenied`.
- Say what a presigned URL grants, who it borrows authority from, and what caps its life.

## 2. Place in the program
- Builds on W01-T06 (IAM principals and policies, root hygiene) and W02-T02 (an instance sits in a subnet behind a security group).
- Feeds W02-T06 (the GitHub OIDC trust policy is the same trust-versus-permission idea with a different principal), W02-T09 (Terraform creates a bucket and role), W02-T11 (ASG instances need an instance profile) and W03-T05 (least-privilege in practice).
- Kestrel Freight: the exception tracker will store note files in S3 and run on compute that must never hold a long-lived key. Use the customer's IT-lead questions ("where does it run, is it encrypted, how does it get its AWS password?") as the framing.

## 3. Teaching outline (about 90 min instruction)

### 3.1 EC2 and the shape of "a server" (10 min)
Overview: an instance is a rented VM defined by AMI, type, and placement. Billing and lifecycle are the practical content.
- AMI = boot image, Region-specific; instance type name decodes as series, generation, options, size.
- Stop vs terminate; what keeps billing after you stop.
- Arm (`g`) types need Arm images.
Teaching cue: decode `m7g.large` and `r7gd.2xlarge` on the board; ask what breaks if the container image is x86-only.
Check: Which part of the name tells you the instance has local disks that vanish on stop?

### 3.2 Disks: EBS vs instance store (10 min)
Overview: durable network disk versus fast scratch space tied to the host.
- Table of persistence by event (reboot, stop, terminate).
- EBS and instance must share an AZ; orphaned volumes and snapshots cost money.
- Root volume delete-on-terminate default: ask learners to check, do not assert (learner file marks it [Unverified]).
Teaching cue: two-column whiteboard "what survives" with a learner calling out events.
Check: A cache directory on instance store holds the only copy of a day's results. What happens on stop?

### 3.3 S3: keys, prefixes, classes, versioning (15 min)
Overview: S3 is a flat key-to-object store; "folders" are prefixes; prefixes are what policies grant.
- Bucket vs object ARN shapes (`bucket` vs `bucket/prefix/*`); `s3:ListBucket` is a bucket-level action.
- Storage classes as a price/latency/minimum-duration trade; lifecycle rules do the moving.
- Versioning: delete markers, billed per version, cannot be turned fully off once enabled.
Teaching cue: open the console, upload `a/b/c.txt`, show there is no folder object semantics; list with prefix and delimiter.
Check: Why can't you "put a policy on a folder"? What do you put the policy on?

### 3.4 S3 security: Block Public Access and encryption (15 min)
Overview: BPA is the safety net; encryption has levels. This is where old blog posts are wrong.
- Four BPA settings by name; "off" re-exposes whatever was public.
- Since 5 Jan 2023 new uploads are automatically encrypted with SSE-S3; old objects are not rewritten; SSE-KMS/DSSE-KMS are the other defaults.
- Encryption in transit is a separate control (deny `aws:SecureTransport = false`).
- Habit: verify with `get-bucket-encryption` and `head-object`; write down which definition of "encrypted" a rule uses.
Teaching cue: run the two verification commands on a demo bucket; ask "what does this output prove, and what does it not?" Do not demonstrate the lab's seeded bucket.
Check: A scanner says "bucket not encrypted". Name three questions you ask before you reply.

### 3.5 Instance profiles and why not static keys (10 min)
Overview: a role gives temporary credentials; an instance profile passes one role to an instance.
- Static key failure modes: history, backups, AMIs, rotation, silent leak.
- IMDSv2 token dance (PUT then GET with header) and why (SSRF defence).
- Credential rotation is automatic; SDK finds credentials via the provider chain.
Teaching cue: live `curl` against IMDS on a demo instance (instructor machine), then run `aws sts get-caller-identity` with no keys configured.
Check: Where in a Python script using boto3 do you put the access key on EC2?

### 3.6 Trust policy vs permission policy (20 min) — the core
Overview: two documents on one role. Trust = who may wear the badge. Permission = what the badge opens. Most IAM confusion is mixing them up.
- Show a service-principal trust policy and a prefix-scoped permission policy side by side (learner section 5 uses a write-only example, different from the lab).
- Error-message table: `sts:AssumeRole` denied = trust side; `s3:*` denied after assuming = permission side.
- Same account vs cross account; trusting an account is not trusting "root only".
- Default deny, explicit deny wins.
Teaching cue: draw the two-checkpoint diagram (AssumeRole gate, then service gate). Give three messages on slides and have pairs call "trust" or "permission".
Check: Roles have no permissions by default. What does that mean for a brand-new role with a perfect trust policy?

### 3.7 STS, AssumeRole and presigned URLs (10 min)
Overview: STS issues `ASIA…` credentials with an expiry; presigned URLs are bearer tokens signed with someone's credentials.
- `DurationSeconds` 900 s up to the role maximum; default 3600; role chaining capped at 1 h; session policies only shrink access.
- Presigned URL: one operation, one key, signer's authority, dies when the signing credentials die; audit shows signer not user.
Teaching cue: run the offline presign snippet from the learner file (fake keys), point at `X-Amz-Expires`.
Check: You sign a 24 h URL from a 1 h role session. When does it stop working?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L5` EC2 + instance profile + S3 | 2 | EC2 instance reading one S3 prefix via an instance profile | No static keys on the instance; role can read only its prefix (denied elsewhere); presigned URL expires in 5 min; bucket encrypted. Flag: FAULT: SEC-UNENCRYPTED (seeded) |

Instructor only: the plan says the bucket is "seeded unencrypted". Current S3 applies SSE-S3 to every new upload by default and offers no way to opt out, so before Wednesday confirm exactly what condition your sandbox seeds (for example a missing KMS requirement, a policy gap, or old objects) and what your checker treats as "encrypted". Make sure the lab sheet states the definition so learners are not chasing a state that cannot exist. Keep the learner-facing hint at "verify, do not assume".

## 5. Common misconceptions and stall points
- "Default encryption means nothing to check." Say: it means check *which* kind and *which objects*, and prove it.
- "The trust policy lists what the role can do." Say: that is the other document.
- "`root` in a trust policy means only the root user." Say: it means the account; each principal still needs permission to assume.
- "A presigned URL is secret, so it is safe." Say: bearer token; short expiry and narrow signer.
- "`s3:ListBucket` on `bucket/*` should work." Say: bucket ARN, no `/*`.
- Stall: IAM changes seem to "not work" for a minute; propagation delay is real, wait and retest before editing.

## 6. Checks for understanding
1. Which storage loses data on stop, EBS or instance store? *Instance store.*
2. What is a prefix and why does it matter for IAM? *Leading key part; policies scope list and object actions by it.*
3. A new bucket is created today. Are new objects encrypted? With what? *Yes, SSE-S3 by default; old objects pre-date it and are not rewritten.*
4. `AccessDenied: not authorized to perform sts:AssumeRole`. Which policy? *Trust policy (or caller lacks the right to call it).*
5. What caps a presigned URL signed from an instance profile? *The role credentials' lifetime (about 6 h at most) or `ExpiresIn`, whichever is earlier.*
6. Why does a session policy never widen access? *Result is the intersection with the role's permissions.*

## 7. Facilitation notes
- Pairing: pairs of two; one drives, one reads the policy aloud; swap at the 45-minute mark of the lab.
- Escalation ladder: 0 min self-diagnose with the error table; 10 min ask your pair; 25 min post a good-issue message in the cohort channel; 40 min instructor drop-in. Praise "I know which stage failed."
- Hazards: instance profile propagation delay; learners pasting keys into a script "to test" (stop it, ask why); wide `s3:*` policies; forgetting to terminate instances; a versioned bucket that will not delete.
- Cost and safety: guardrails (SCP deny-list, tag-on-create) must be live; large instance types denied; remind of teardown order (terminate, volumes and snapshots, empty bucket including versions, role and profile). Enforce "no long-lived keys" and least privilege in review.
- Pre-stage: a demo bucket and a demo instance with a profile, IMDS command card, the AWS prefix-walkthrough URL, and the lab's definition of "encrypted".
- Tone: blameless; a wrong policy is information, not failure.

## 8. Sources
Opened and read during preparation (December 2026):
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/walkthrough1.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html
- https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-volumes.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html
- https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html
- https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html

[Unverified]: root-volume `DeleteOnTermination` default (page did not load content); whether removing a signer's permission immediately invalidates issued presigned URLs; current account-level IMDSv2 default; ASIA/AKIA key prefixes; current public IPv4 billing rule.
