# RDS and where data lives on AWS
> Week 3 · Topic W03-T02 · Read before Monday 12:00 and again before the RDS lab · About 45 min to read

## What you will learn
- How to choose between relational, key-value and object storage, and why Postgres is the sensible default.
- What Amazon RDS runs for you, and what you still own.
- The precise difference between Multi-AZ, a read replica and a backup, three things people constantly confuse.
- How automated backups, point-in-time restore and manual snapshots work, and why every restore makes a **new** database.
- How a database in private subnets is reached with Session Manager port forwarding, and how the password stays in Secrets Manager.
- Why a restore drill is a habit, and what to watch on the bill.

## Why this matters for a Forward Deployed Engineer
Kestrel Freight's late penalties cost real money, and the evidence for a disputed penalty is the delivery-exception record: who reported what, when. Imagine the tracker has been live for two months and a supervisor's bulk clean-up script deletes the wrong rows on a Thursday afternoon. The customer asks one question: "Can we get Tuesday's data back?" If you built the database with automated backups and have restored one before, you answer in minutes and with confidence. If the database was reachable from the internet, or the only copy sat on an instance nobody had ever restored, you have a much worse afternoon. An FDE is the person on the customer's side who is asked these questions. This chapter gives you the vocabulary and the habits to have the answer ready before anyone asks.

## Before you start
- A relational schema and constraints (W03-T01). RDS will hold that schema.
- VPC, subnets, route tables and security groups (W02-T02): you need to know what a private subnet is and what a security group does.
- IAM roles and the idea of "no long-lived keys" (W01-T06, W02-T05).
- Snippets here are `illustrative` unless marked otherwise. **Nothing in this chapter was run against a real AWS account.** Console labels and defaults change; the AWS documentation linked at the end is the authority. Prices change, so none are quoted; look at the pricing pages.

## 1. Where data lives: three shapes
Almost every storage service falls into one of three shapes. Pick the shape by how the data is accessed, not by what sounds modern.

| Shape | AWS service (concept level) | You ask by | Fits | Does not fit |
|---|---|---|---|---|
| Relational | Amazon RDS (Postgres), also Aurora | SQL: joins, filters, aggregates | Business records with relationships and rules; ad-hoc reports; transactions | Huge single-key throughput; files |
| Key-value / document | Amazon DynamoDB | A key (and optionally a sort key) | Lookups by a known key at very large scale; known access patterns | Ad-hoc reporting; many-to-many joins |
| Object | Amazon S3 | A bucket plus a key, get or put whole objects | Files: spreadsheet exports, images, backups, logs, static assets | Updating one field of a record; querying by several fields |

**Relational (RDS).** The schema, constraints and joins from W03-T01 live here. You can answer questions you did not plan for, because SQL lets you combine tables however you like. Cost of that flexibility: one primary instance does the work, so you scale it up or add replicas for reads.

**Key-value (DynamoDB).** The AWS developer guide describes DynamoDB as tables of **items** made of **attributes**, each item identified by a primary key. The key is either a **partition key** alone or a **partition key plus sort key**. Apart from the key, a table is schemaless: items in the same table can have different attributes. DynamoDB uses the partition key's value in an internal hash function to decide where the item is stored, so lookups by key are fast and predictable. The price is that you design the table around the queries you will ask. Secondary indexes give alternate keys; there are no general joins. It is a superb fit for "get the session for this token" and a poor fit for "show me weekly no-show rates by clinician". We will not build with DynamoDB this week.

**Object (S3).** S3 stores **objects** (a file plus metadata) in **buckets**; each object has a **key** that is unique within the bucket. S3 gives strong read-after-write consistency for puts and deletes of objects. Updates to a single key are atomic, but there are no atomic updates across keys, and S3 does not do object locking for concurrent writers: the later write wins. S3 is perfect for the nightly spreadsheet export or the scanned proof-of-delivery photo. It is not a database: you cannot query "all exceptions with status X" without reading objects or adding another system.

### Worked example: placing four workloads
| Workload | Shape | Reason |
|---|---|---|
| Exception records with status, driver, customer, weekly KPI reports | Relational | Related entities, rules, ad-hoc reporting |
| Look up a login session by a random token, millions per day | Key-value | One key, huge volume, no joins |
| Scanned proof-of-delivery photos | Object | Whole files; the database stores only the object key |
| A nightly CSV export for finance | Object | A file for people and other systems |

A very common real design is a mix: the database holds rows and the S3 object key of each photo, never the photo bytes.

**Default for this program:** use Postgres until a specific access pattern or scale says otherwise. Teams that start with a key-value store for relational data usually end up reimplementing joins in application code.

## 2. What RDS is, and what you still own
**Amazon RDS** (Relational Database Service) runs standard database engines (Postgres here) on instances AWS manages. AWS handles the operating system, engine installation, automated backup scheduling and replacement of failed hardware in a Multi-AZ setup. You still own:
- The schema, queries and indexes (W03-T01).
- Network exposure: security groups and whether the database is public.
- Credentials: who holds the password and how it rotates.
- Cost: instance size, storage, standby, backups, replicas.
- Proof that backups restore.

This is the shared-responsibility model you met in W01-T06, applied to a database.

When you create an instance you choose, among many other settings (names from the RDS settings reference): engine and version, DB instance class (the size), allocated storage, a DB subnet group, a VPC security group, **Public access** (yes or no), **Backup retention period**, **Multi-AZ deployment**, **Encryption**, **Deletion protection**, a DB parameter group, and credential management. The instance exposes an **endpoint**, a DNS name your application connects to, like `clinic-db.abc123xyz.us-east-1.rds.amazonaws.com` (placeholder).

Illustrative creation command (CLI option names are from the RDS settings reference; values are placeholders):

```sh
aws rds create-db-instance \
  --db-instance-identifier clinic-db \
  --engine postgres \
  --db-instance-class db.EXAMPLE.size \
  --allocated-storage 20 \
  --master-username clinic_admin \
  --manage-master-user-password \
  --db-subnet-group-name clinic-private-subnets \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible \
  --backup-retention-period 7 \
  --storage-encrypted \
  --deletion-protection
```

What to notice:
- `--manage-master-user-password` asks RDS to generate and hold the master password in Secrets Manager (section 7). No password appears in the command, shell history or repo.
- `--no-publicly-accessible` plus private subnets keeps the database off the internet (section 6).
- `--backup-retention-period 7` turns on automated backups for seven days. The RDS settings page advises setting it to 1 or greater for any nontrivial instance. (A value of 0 is generally understood to disable automated backups, and the documented maximum is commonly 35 days; neither number appears on the pages I opened [Unverified].)
- The command costs money as long as the instance exists (section 10).

## 3. Multi-AZ, read replicas and backups: three different tools
An **Availability Zone (AZ)** is one or more data centres in a region, isolated from other AZs. Three features use more than one machine, and they solve three different problems.

```text
MULTI-AZ (availability)                 READ REPLICA (read scaling)            BACKUP (recovery)
 AZ-a              AZ-b                  AZ-a               AZ-b               automated + snapshots
 [primary] --sync--> [standby]           [primary] --async--> [replica]        stored by RDS (in S3,
   |                  (not readable)       |                    (read only)       managed for you)
 clients write/read                       clients write        clients read
 failover swaps roles                     replica can lag      point-in-time restore
```

### Multi-AZ: for availability
The RDS documentation distinguishes two deployment types:
- **Multi-AZ DB instance deployment**: one primary and **one standby** in a different AZ. Replication to the standby is **synchronous**, and the standby "provides failover support, but doesn't serve read traffic". If the primary or its AZ fails, RDS fails over to the standby. The documentation also warns that you can see higher write and commit latency than Single-AZ, because of synchronous replication.
- **Multi-AZ DB cluster deployment**: a writer plus **two readable standbys**. This one can serve read traffic. We will not use it this week; just know the name, because the word "Multi-AZ" alone is ambiguous.

For the common instance deployment, remember this sentence from the docs: the high availability option "isn't a scaling solution for read-only scenarios". The standby is insurance for your uptime; it is not extra capacity.

### Read replica: for read scaling
A **read replica** is a read-only copy of a DB instance. RDS uses the engine's built-in replication, and updates are copied **asynchronously**, which means the replica can be behind the primary (lag). Use cases from the docs: scale read-heavy workloads, serve reads while the source is unavailable (possibly stale), run business reporting away from production, and disaster recovery (a replica can be promoted to a standalone instance). Read replicas are billed as standard DB instances. RDS does not autoscale replicas; you create and delete them yourself. You can have a read replica **and** a Multi-AZ standby on the same primary.

One practical interaction from the RDS password documentation: you cannot create a read replica when the source manages its master credentials with Secrets Manager (for most engines). If you plan replicas, check this limit before choosing credential management.

### Backup: for recovery
Neither Multi-AZ nor a replica protects you from a **logical** mistake. If a script deletes the wrong rows, the synchronous standby deletes them a moment later, and the replica follows. Only a backup lets you go back in time.

> Test question for the whole room: someone runs `DELETE FROM exception;` with no `WHERE`. Which of the three saves you? Only the backup, through point-in-time restore.

| Need | Tool |
|---|---|
| Survive an instance or AZ failure | Multi-AZ |
| Serve more reads or isolate reporting | Read replica |
| Undo a bad change or a deleted database | Backup (point-in-time restore or snapshot) |

All three are separate decisions, and each costs something. For a small tracker, a single instance with good backups and a rehearsed restore is a defensible start. Multi-AZ is a business decision about how much downtime the customer will accept, and it costs more because there is a second instance [Unverified: pricing page not opened]. Say it out loud in the design and let the customer choose.

## 4. Backups, snapshots and point-in-time restore
RDS has two kinds of backup.

**Automated backups.** During the backup window you configure, RDS creates a storage volume snapshot of the whole DB instance and keeps it for the **retention period**. In addition, RDS uploads transaction logs to S3 every five minutes. Together these let you restore to **any point in time** within the retention period. The latest restorable time is reported in the `LatestRestorableTime` field of `describe-db-instances` and is typically a few minutes behind now. Automated backups happen only while the instance is `available`.

**Manual snapshots.** A snapshot you create yourself. It stays until you delete it, independent of the instance. The docs say you can have up to 100 manual snapshots per Region. Take one before a risky migration. Illustrative:

```sh
aws rds create-db-snapshot \
  --db-instance-identifier clinic-db \
  --db-snapshot-identifier clinic-db-before-migration-004   # [Unverified: command not opened in the docs I read]
```

**What happens to backups when you delete the instance.** If you choose to retain automated backups on deletion, they are kept for the full retention period. If you do not, **all automated backups are deleted with the instance**. Final snapshots and manual snapshots are independent of automated backups and survive. That is why a "delete the database" mistake with no snapshot is unrecoverable, and why **Deletion protection** (which blocks deletion until you turn it off) is worth enabling.

**Cost.** Backup storage in a Region is the sum of automated backups and manual snapshots. RDS provides a free amount of backup storage equal to 100 percent of your total provisioned database storage in the Region; beyond that you pay. Old manual snapshots left lying around are a slow leak: put an owner and a date on them (tags help).

### Restores always create a new instance
This is the single most important restore fact:
- "You can't restore from a DB snapshot to an existing DB instance; you create a new DB instance when you restore the snapshot."
- Point-in-time restore likewise creates a new DB instance "without modifying the source DB instance".

So a restore gives you a **new endpoint**. Your application keeps pointing at the old (damaged) database until you change its configuration. In an incident the real steps are: restore to a new instance, check it, then either repoint the application or copy back only the rows you need.

Illustrative commands (shapes from the AWS docs; placeholder names):

```sh
# restore a manual snapshot to a new instance
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier clinic-db-restore-test \
  --db-snapshot-identifier clinic-db-before-migration-004 \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --no-publicly-accessible

# restore to a point in time (UTC) from the automated backups
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier clinic-db \
  --target-db-instance-identifier clinic-db-pitr-test \
  --restore-time 2026-03-02T09:45:00.000Z
```

**What does not come back automatically.** The docs say a restored instance is associated with the **default** parameter group (and option group) unless you specify others, and with the default VPC, DB subnet group and VPC security group unless you choose different ones. The CLI lets you pass them (`--vpc-security-group-ids` is documented for snapshot restores). Whether a given flag such as public accessibility carries over from the source or resets is something to verify rather than assume: always set it explicitly, then confirm with `describe-db-instances`. This is the most common cause of "I restored it and the app cannot connect" (wrong security group or subnet group) and of the opposite and worse mistake, "I restored it and it is reachable from the internet".

**Performance after restore.** The docs describe restored volumes loading data from S3 in the background ("lazy loading" for snapshot restores). The instance is usable as soon as it is `available`, but the first reads of data not yet loaded can be slow. The docs suggest full-table scans to warm important tables. Remember this when you time a restore: "available" is not "fast".

**Storage size.** You cannot reduce allocated storage when restoring; increases must be at least 10 percent.

## 5. Parameter groups
A **DB parameter group** is a container of engine configuration values that apply to every DB instance associated with it. Rules from the RDS documentation:
- If you create an instance without choosing one, it uses a **default** parameter group, with engine and RDS defaults.
- You **cannot modify** the settings of a default parameter group. Create a new (custom) group, change parameters in it, then modify your instance to use it.
- Parameters are **static** or **dynamic**. A dynamic change takes effect immediately; a static change takes effect after you **manually reboot**. The console shows `pending-reboot` when an instance has not picked up the latest changes, and this does **not** reboot automatically in the next maintenance window.
- A custom group applies to all instances using it, so changing it affects them all.
- AWS advises trying parameter changes on a test instance first, because wrong settings can degrade performance or stability.

Worked consequence: you change a static setting in a custom parameter group on Monday. The console shows `pending-reboot`. On Thursday the application behaves as if nothing changed, because nobody rebooted. The fix is a planned reboot (with Multi-AZ, a reboot can fail over; either way, expect a brief interruption).

When you restore, **re-attach your custom parameter group**. The docs recommend retaining the parameter group for any snapshots you create so you can restore with the right one.

## 6. Private by design: subnets, security groups and Session Manager
### The network position
Two settings keep a database private:
1. **Public access = No.** Per the RDS settings reference, "No" makes the instance accessible only from inside the VPC. For public access to work at all, the instance must also be in a public subnet; so private subnets plus "No" is a belt-and-braces setup.
2. A **DB subnet group** listing private subnets (AWS documentation requires subnets in at least two AZs for a subnet group [Unverified: not on the pages opened]).

Then control **who** can connect with security groups. A **security group** is a stateful firewall attached to a network interface. A rule can name a CIDR (an IP range) or **another security group** as its source. Prefer the security group reference:

```text
internet --> ALB (sg-alb: allows 443 from the internet)
              |
              v
          ECS task (sg-app: allows 8080 from sg-alb)
              |
              v
          RDS (sg-db: allows 5432 from sg-app)     <-- the database allows the app's SG, not 10.0.0.0/16
```

Why a security group reference beats a CIDR:
- A CIDR such as the whole VPC range lets **every** resource in the VPC reach the database, including a compromised one.
- Tasks come and go and change IPs; the reference follows membership, not addresses.
- The rule documents intent: "the app tier may talk to the database".

### How a human reaches the database: Session Manager port forwarding
You, from your laptop, need to run `psql` against a database with no public address and no inbound firewall hole. **AWS Systems Manager Session Manager** can forward a local port, over an outbound HTTPS connection from a managed instance, to a host and port inside the VPC.

From the Session Manager documentation, the current approach for a database host is the `AWS-StartPortForwardingSessionToRemoteHost` document. Illustrative command (shape copied from the AWS docs; the host is the RDS endpoint):

```sh
aws ssm start-session \
    --target i-0123456789abcdef0 \
    --document-name AWS-StartPortForwardingSessionToRemoteHost \
    --parameters '{"host":["clinic-db.abc123xyz.us-east-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

In another terminal: `psql -h localhost -p 15432 -U clinic_admin -d postgres` (illustrative), with the password fetched from Secrets Manager (section 7).

Requirements documented by AWS:
- `--target` is an **EC2 instance managed by Systems Manager** (the "bastion" or jump host). It sits in the VPC and can reach the database. It needs SSM Agent **version 3.1.1374.0 or later** for remote-host forwarding; "the remote host isn't required to be managed by Systems Manager" (the database is not).
- You need the **Session Manager plugin** installed locally for the AWS CLI.
- The instance needs an instance profile that allows Systems Manager (IAM role, no keys).
- The instance must reach the Systems Manager endpoints. AWS documents two ways: allow outbound HTTPS (443) to `ssm`, `ssmmessages` and `ec2messages` regional endpoints (for example via a NAT gateway), or create **VPC interface endpoints** for them (`com.amazonaws.region.ssm`, `...ssmmessages`, and `...ec2messages`), whose security group must allow inbound 443 from the instance.
- The bastion's security group must be allowed by the database's security group on 5432 (a reference, as above).
- AWS notes that logging is not available for Session Manager sessions that use port forwarding.
- Session Manager can also forward to a task via ECS Exec; that is another route, with its own setup.

What to notice: nothing listens on the internet. Access is authorised by IAM (who may start a session) rather than by an open port and a shared key. The bastion is a small instance that costs money while running and should be stopped or deleted after the work (section 10).

**If the forward does not work, check in this order:** (1) is the instance listed as managed in Session Manager; (2) does it have the instance profile; (3) can it reach the SSM endpoints (NAT or endpoints); (4) is the plugin installed locally; (5) does the DB security group allow the bastion's group on 5432; (6) is the host/port in your command right.

## 7. Credentials in Secrets Manager
Never put a database password in code, in an environment file in git, or in an image. **AWS Secrets Manager** stores secrets encrypted and controls access with IAM.

RDS has a built-in integration: tell RDS to manage the master user password (`--manage-master-user-password` in the CLI, **Manage master credentials in AWS Secrets Manager** in the console). Then, per the RDS documentation:
- RDS **generates** the password and stores it in a secret.
- RDS **rotates** the secret every seven days by default (you can change the schedule). When it rotates, a new version of the secret is created and the database's password is changed to match, so applications that fetch the secret at connection time keep working "without requiring application changes".
- The secret is encrypted with a KMS key (the Secrets Manager default key or your own).
- Deleting the DB instance deletes the secret and its metadata too.
- Secrets Manager incurs charges for the secret (see its pricing page).
- You find the secret's ARN in `MasterUserSecret.SecretArn` in `describe-db-instances` output, and read it with `aws secretsmanager get-secret-value --secret-id <arn>`.

**Rotation means applications must fetch, not copy.** If your app reads the password once at build time, rotation will break it. Fetch at start-up (or per connection, with caching and retry on authentication failure). ECS can inject a Secrets Manager value into a container as a secret at task start; that is covered in W03-T04.

**Use the master user only to set up.** A better pattern: connect once as the master user, create an application role with only the privileges the app needs (insert/select/update on its tables), and give the application that role's credentials. This is least privilege applied inside the database.

Illustrative sketch of retrieving the password for a human session without printing it into history:

```sh
SECRET_ARN="arn:aws:secretsmanager:us-east-1:123456789012:secret:rds!db-EXAMPLE"
export PGPASSWORD="$(aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" \
                     --query SecretString --output text | python3 -c 'import sys,json;print(json.load(sys.stdin)["password"])')"
psql -h localhost -p 15432 -U clinic_admin -d postgres
unset PGPASSWORD
```
(The JSON key names in a managed secret should be checked against the secret you actually see; the AWS pages I opened do not list the fields [Unverified].)

## 8. The restore drill: "a backup you have not restored is a hope"
Backups fail in boring ways: a retention period of 0, a snapshot in the wrong Region, an encryption key nobody can use, a restored instance that comes up in the wrong subnet, a team that has never done it and loses an hour finding out how. The only proof a backup works is a restore.

A **restore drill** is a small, scheduled rehearsal:
1. Decide the question you are answering: "Can we recover to the state at time T within N minutes?"
2. Restore to a **new** instance (never over the original; you cannot anyway).
3. Set the network, parameter group and public-access settings explicitly.
4. Connect through your normal private path.
5. **Verify the content**, not just that the instance is `available`. What would convince you? Think about it before you start: a count that matches, the newest row you expect, the constraints still present, the application able to read it.
6. Record the elapsed time and anything that surprised you. That number is your real recovery time.
7. **Delete the drill instance** (and any snapshot you only made for the drill), and note it as done.

Keep the written steps in the repository's runbook. The lab asks you to prove a restore works; the method above is the shape of that proof, and you will decide what "verified" means for the exception data.

## 9. Putting it together: a minimal private RDS design
```text
VPC
 ├─ private subnet A (AZ-a) ┐
 ├─ private subnet B (AZ-b) ┘── DB subnet group ── RDS Postgres (public access: No)
 │                                  ▲ sg-db allows 5432 from sg-app and sg-bastion only
 ├─ private subnet (app) ── ECS tasks (sg-app)
 └─ private subnet (ops) ── SSM-managed bastion (sg-bastion), reaches SSM via NAT or VPC endpoints
Secrets Manager: RDS-managed master secret (rotates every 7 days by default)
Backups: automated, retention set; manual snapshot before risky changes; restore drill logged
```

A one-paragraph design note for P1-M2 might read: "Data stored: exception records (PII: driver names). Database: RDS Postgres, private subnets, no public endpoint. Backups: automated, retention N days, one restore drill before go-live. Credentials: RDS-managed secret in Secrets Manager; app uses a limited role. Cost cap: instance and storage monthly estimate, plus bastion stopped when idle." Fill in the numbers from the pricing pages and the customer's tolerance, not from this chapter.

## 10. Cost and clean-up
These bill while they exist (see each service's pricing page; none are quoted here):
- **RDS instance hours** and storage. A stopped RDS instance does not behave like a deleted one: check the docs for current stop behaviour [Unverified: stop/start rules not opened].
- A **second instance** if you enable Multi-AZ; a **replica** if you create one (read replicas are billed as standard instances per the docs).
- **Backup storage** beyond the free allowance (100 percent of provisioned storage per Region).
- The **bastion EC2 instance**.
- **NAT gateway** or **interface VPC endpoints** used so the bastion can reach Systems Manager.
- **Secrets Manager** secrets.

**Teardown note (every RDS exercise):** delete drill and test instances; delete the bastion; remove interface endpoints or NAT you created only for this; delete manual snapshots you no longer need (they are not deleted with the instance); delete test secrets. If deletion protection is on, turn it off deliberately first. Check Cost Explorer next day for stragglers. Use the budget alarms you set in Week 1 as the safety net, not the plan.

## Common mistakes and how to avoid them
- **Treating Multi-AZ as a backup.** It replicates mistakes. Use backups for recovery.
- **Expecting the Multi-AZ standby to serve reads.** In the instance deployment it does not; use a read replica or a Multi-AZ DB cluster.
- **Never restoring.** Schedule a drill and write down the time.
- **Assuming a restore is in place.** It creates a new instance and endpoint.
- **Forgetting settings after restore.** Re-attach parameter group, security group and subnet group; set public access explicitly.
- **Opening port 5432 to a CIDR (or the world) "just for now".** Use a security-group reference and Session Manager.
- **Putting the master password in an app config.** Fetch from Secrets Manager; use an app role.
- **Changing a static parameter and waiting.** It needs a reboot.
- **Leaving drill resources running.** Teardown checklist, every time.
- **Choosing DynamoDB for relational data** because it sounds scalable.

## Try it yourself
1. **Place the workload.** For each of: (a) per-driver daily summary reports, (b) storing 4 MB PDF delivery notes, (c) fetching a user's preferences by user id at 20,000 requests per second, say which storage shape and why. A good answer: relational, object (with an object key stored in the database if indexing is needed), key-value; each with one sentence naming the access pattern.
2. **Draw the three diagrams.** On paper, draw Multi-AZ, read replica and backup for one primary, labelling sync or async, readable or not, and which one saves you from a bad `DELETE`. A good answer matches the diagram in section 3 and ends with "backup".
3. **Write the security groups.** Write the three inbound rules (ALB, app, DB) from section 6 as a table with the source column filled by security-group names, not CIDRs. A good answer has no `0.0.0.0/0` except on the ALB's HTTPS rule.
4. **Draft a drill plan.** Write the seven drill steps for a database with 100,000 exception rows, including three different things you would check in step 5 and the elapsed-time record. A good answer has checks that could actually fail (counts, newest timestamp, a constraint, an application read), and a delete step.
5. **Read a cost line.** Open the RDS pricing page and list, without numbers, the five line items that would appear on a month-old bill for a single-AZ instance with a bastion and a NAT gateway. A good answer names instance hours, storage, backup storage above the allowance, bastion hours, NAT or endpoint charges.

## Self-check
1. Which three storage shapes does this chapter name, and what question picks between them?
2. Does a Multi-AZ DB instance deployment let you read from the standby?
3. Replication to a read replica is synchronous or asynchronous, and what does that imply?
4. Someone deletes rows by mistake. Which feature recovers them?
5. Does point-in-time restore overwrite the original instance?
6. When the instance is deleted, which backups disappear and which survive?
7. Why is a security group reference better than a CIDR for the database rule?
8. After changing a static parameter, what must you do, and what do you see until then?

<details>
<summary>Answers</summary>

1. Relational, key-value, object. The access pattern: how you ask for the data (SQL queries across tables, lookup by key, or whole-file get/put).
2. No. The standby in a Multi-AZ DB instance deployment provides failover support only. A Multi-AZ DB cluster has readable standbys.
3. Asynchronous; the replica can lag behind, so reads can be stale.
4. A backup: point-in-time restore (to a new instance) or a snapshot. Multi-AZ and replicas copy the deletion.
5. No. It creates a new DB instance and endpoint, leaving the source unmodified.
6. Automated backups are deleted with the instance unless you chose to retain them. Manual snapshots and the final snapshot survive.
7. A reference authorises only members of the named group, follows changes in IPs, and documents intent; a CIDR admits everything in the range.
8. Reboot the instance manually; the console shows the parameter group status as `pending-reboot` and it does not reboot itself in the maintenance window.
</details>

## Glossary
- **RDS**: Relational Database Service; managed database engines on AWS.
- **Availability Zone (AZ)**: an isolated location within a region.
- **Multi-AZ DB instance deployment**: a primary with one synchronous, non-readable standby.
- **Multi-AZ DB cluster**: a writer with two readable standbys.
- **Read replica**: a read-only, asynchronously updated copy.
- **Automated backup**: daily snapshot plus transaction logs, restorable to a point in time within retention.
- **Snapshot**: a stored backup of the whole instance; manual ones persist until deleted.
- **Point-in-time restore (PITR)**: creating a new instance as of a chosen time.
- **Parameter group**: a container of engine settings.
- **DB subnet group**: the set of subnets an instance may be placed in.
- **Session Manager**: a Systems Manager feature for shells and port forwarding with IAM-based access.
- **Bastion / jump host**: an instance used as a stepping stone into a private network.
- **Secrets Manager**: a service that stores and rotates secrets.
- **Rotation**: replacing a secret on a schedule.

## Further reading
- Multi-AZ overview: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html (opened; the instance versus cluster distinction in two paragraphs).
- Multi-AZ DB instance deployments: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html (opened; "not a scaling solution for read-only scenarios").
- Read replicas: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html (opened; use cases and the asynchronous warning).
- Backups: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html (opened; retention, deletion behaviour, free allowance).
- Point-in-time restore: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html (opened; every restore is a new instance).
- Restore from a snapshot: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html (opened; parameter, security group and lazy-loading notes).
- Parameter groups: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/parameter-groups-overview.html (opened; static versus dynamic).
- RDS and Secrets Manager: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-secrets-manager.html (opened; managed password, rotation, limits).
- RDS create settings: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CreateDBInstance.Settings.html (opened; every setting and CLI option in one table).
- Session Manager port forwarding: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html (opened; the remote-host command).
- Systems Manager VPC endpoints: https://docs.aws.amazon.com/systems-manager/latest/userguide/setup-create-vpc.html (opened; the endpoints a private instance needs).
- DynamoDB core components: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html (opened; partition and sort keys).
- What is Amazon S3: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html (opened; buckets, keys and consistency).

## How this connects to your lab
W3-L2 asks you to stand up RDS Postgres in private subnets, reach it through Session Manager, keep automated backups on, take credentials from Secrets Manager, and **prove** a restore: restoring a snapshot to a new instance and verifying that the data matches. The chapter gives you the concepts (private position, security-group references, port forwarding requirements, restore always makes a new instance, what to re-specify, what counts as verification). The sequence of steps and the choice of exact settings are for you to work out. Tear down everything you create, including the drill instance, the bastion and any snapshot you no longer need, before you finish.
