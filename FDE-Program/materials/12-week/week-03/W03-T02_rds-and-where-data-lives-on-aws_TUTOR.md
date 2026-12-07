# W03-T02 · RDS and where data lives on AWS — TUTOR GUIDE
> Week 3 · Mon (D11) 12:00–12:30 instruction (where data lives); 13:15–14:15 instruction (RDS); 14:15–16:15 lab · Duration: 1.5 h instruction / 2 h lab · Domain D2 · Block CLD
> Learner companion: W03-T02_rds-and-where-data-lives-on-aws_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Choose between relational (RDS), key-value (DynamoDB, concept level) and object storage (S3) for a given workload and say why.
- Explain precisely the difference between a Multi-AZ deployment (availability), a read replica (read scaling, asynchronous) and a backup (recovery).
- Explain automated backups with point-in-time restore versus manual snapshots, and that every restore creates a **new** instance.
- Describe how a database in private subnets is reached (SSM port forwarding through a managed instance) and how credentials stay in Secrets Manager.
- Treat the restore drill as a habit: "a backup you have not restored is a hope".

## 2. Place in the program
- Prerequisites: VPC, subnets and security groups (W02-T02), IAM roles and S3 basics (W02-T05), SQL and the schema the database will hold (W03-T01), secrets habits (W01-T09).
- Later topics that depend on it: W03-T03/W3-L6 (RDS goes into the Terraform stack), W03-T04 (ECS tasks reach the database through a security-group reference), W03-T05 (least-privilege for the task role), P1-M2 (design must "name data stored, auth approach, backup and cost cap").
- Kestrel link: the exception tracker's data is the customer's money evidence (late penalties). Losing it, or exposing it to the internet, is the failure to design against.

## 3. Teaching outline

### 3.1 Where data lives: three shapes (30 min, Mon 12:00 slot)
Overview: Match the storage to the access pattern. This is a framing talk, not a service tour.
- Relational (RDS Postgres): many related tables, constraints, ad-hoc queries, transactions.
- Key-value / document (DynamoDB, concept only): look up by key at huge scale; you model around the queries you know in advance; no joins.
- Object (S3): whole files (imports, exports, images, backups); key to bytes; no partial update, not a database.
- Rule of thumb for the cohort: default to Postgres until a specific access pattern or scale says otherwise.
Teaching cue: give four workloads on cards (nightly spreadsheet export, exception records with reports, session lookups by token, scanned proof-of-delivery photos). Groups place each on a shape and defend it.
Check: "Why is S3 a poor home for rows that are updated individually and queried by several fields?"

### 3.2 RDS: what you get and what you still own (10 min)
Overview: RDS is Postgres run by AWS (patching windows, backups, failover). You still own schema, queries, security groups, cost and restore proof.
- Shared responsibility applied to a database.
- Instance class, storage, engine version; the endpoint is a DNS name.
Teaching cue: console tour or screenshot of the creation settings; point at Public access, Backup retention, Multi-AZ, Deletion protection, Encryption.
Check: "Name two things AWS runs for you and two things it does not."

### 3.3 Multi-AZ, read replicas, backups: three different tools (20 min)
Overview: The most-confused slide of the week. Draw three diagrams.
- Multi-AZ DB instance deployment: one synchronous standby in another AZ; failover support; the standby does **not** serve reads. Multi-AZ DB cluster: two readable standbys (mention only).
- Read replica: asynchronous copy for reads or reporting; can lag; can be promoted.
- Backup: protects against bad data (a bad migration, an accidental delete). Multi-AZ replicates the damage instantly; only a backup can undo it.
Teaching cue: ask "someone runs DELETE with no WHERE. Which of the three saves you?" Answer: only the backup (PITR).
Check: "Which of these gives you high availability, which gives read scaling, which gives recovery?"

### 3.4 Backups and restore (15 min)
Overview: Automated backups (daily snapshot plus transaction logs, restore to any point in the retention window) versus manual snapshots (kept until you delete them).
- Restore always creates a new instance with a new endpoint; you do not restore "in place".
- Point-in-time restore picks a time inside the retention period; latest restorable time is typically a few minutes behind (logs are uploaded every five minutes per the docs).
- Deleting the instance deletes its automated backups unless you retain them; manual and final snapshots survive.
- Restored instance gets default parameter group and default security group unless you specify: a common "why can't I connect" cause.
Teaching cue: show `describe-db-instances` field `LatestRestorableTime` (illustrative) and the restore commands' shape.
Check: "You restored a snapshot and the app cannot connect. What three settings do you check first?"

### 3.5 Parameter groups, private subnets, SSM access, secrets (15 min)
Overview: Configuration, network position, how humans connect, how passwords are handled.
- Parameter group: engine settings container; default groups cannot be edited, create a custom one; static parameters need a reboot.
- Private by design: no public access, subnet group across AZs, database security group allows the application's security group (not a CIDR).
- Humans: SSM Session Manager port forwarding via a managed instance to the DB host, no inbound ports, no SSH keys. Note the cost and setup of the bastion instance.
- Secrets: RDS can manage the master password in Secrets Manager (default rotation every seven days); applications fetch the secret, never a literal password in config.
Teaching cue: draw the VPC: app subnet, DB subnet, bastion, SSM endpoints (or NAT). Trace the request path with a marker.
Check: "Why use a security group reference instead of the VPC CIDR as the source?"

### 3.6 The restore drill, and cost (10 min)
Overview: Habit formation and cost safety.
- A restore drill: restore to a new instance, check it contains what you expect, record the time taken, delete the drill instance.
- Costs while running: instance hours (and a second instance for Multi-AZ), storage, backup storage beyond the free allowance, bastion instance, NAT or interface endpoints.
- Every lab ends with teardown, including snapshots you no longer need.
Teaching cue: show the AWS Billing page or Cost Explorer filtered by RDS; set expectation that "stopped" is not "free" for all components.
Check: "What proves a backup works?"

## 4. Labs and project work linked to this topic
- `W3-L2` RDS Postgres: private, backed up, restorable · D2 · 2 h · Deliverable: RDS instance in private subnets reached via SSM; automated backups on · Pass criteria: Restore a snapshot to a new instance and verify row counts; no public endpoint; credentials from Secrets Manager.
- Feeds `P1-M2` (backup and cost cap named in the design) and the whole-stack Terraform lab `W3-L6`.

## 5. Common misconceptions and stall points
- "Multi-AZ is a backup." It is replication; a bad `DELETE` is replicated.
- "Multi-AZ gives me a read replica." The standby in a Multi-AZ instance deployment does not serve reads.
- "Restore overwrites my database." It creates a new instance with a new endpoint; the application must be pointed at it.
- "A restored database is configured like the original." Parameter group, security group and subnet group may fall back to defaults.
- Stall point (plan W3.7 #2): RDS reachability from ECS; security-group references versus CIDRs. Teach the chain: ALB SG, task SG, database SG, each allowing the previous one.
- SSM port forwarding fails for environment reasons (no agent, no route to SSM, missing instance profile, plugin not installed). Walk the checklist in the learner file.

## 6. Checks for understanding
1. Q: Name the three storage shapes and one fit for each. A: Relational (exceptions with reports), key-value (lookup by token at scale), object (files such as exports or photos).
2. Q: Standby versus read replica? A: Standby is synchronous, for failover only, not readable; replica is asynchronous, readable, may lag, can be promoted.
3. Q: Does point-in-time restore overwrite the instance? A: No; it creates a new DB instance.
4. Q: What deletes automated backups? A: Deleting the instance, unless you chose to retain them; manual snapshots are independent.
5. Q: How do you reach a private RDS from your laptop with no inbound ports? A: SSM Session Manager port forwarding to the DB host via an SSM-managed instance in the VPC.
6. Q: Where does the application's database password live? A: In Secrets Manager (fetched at runtime or injected by the platform), never in the repo or image.

## 7. Facilitation notes
- Pairs; one drives. Escalation ladder 0/10/25/40 minutes. Blameless language when a restore fails: a failed drill is the drill working.
- **Cost and safety**: RDS, the bastion instance, NAT gateway and any interface endpoints bill while they exist. Confirm budget alarms (W01-T06) before the lab. Require a teardown checklist at the end: drill instance, bastion, snapshots no longer needed, test secrets. Orphaned resources are this week's main cost risk (plan W3.7).
- Pre-stage: the VPC from W02-T02 (or the lab's), an SSM-capable instance profile, the Session Manager plugin on laptops, a table or two of fixture rows to count.
- Instructor-only risk: a restore from a snapshot of an instance with a managed master secret; check how the lab environment handles credentials on the restored instance and decide the line before the session [Unverified: the AWS page opened lists Secrets Manager integration on restore only for Oracle; Postgres behaviour not confirmed].
- Do not give a click-by-click runbook for the lab; coach with questions ("what does the pass criterion need to be true?").
- Wellbeing: 40-hour week; this lab involves waiting for RDS provisioning (minutes). Use the wait to read, not to rush.

## 8. Sources
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/parameter-groups-overview.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html (opened)
- https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.Settings.html (opened)
- https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html (opened)
- https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html (opened)
- https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html (opened)
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html (opened)
- No AWS account was used; no command in the learner file was run against AWS.
