# W03-T03 · Terraform: modules, state and the whole stack — TUTOR GUIDE
> Week 3 · Mon (D11) 16:15–17:45 instruction; Tue (D12) 09:00–12:30 lab W3-L3; Wed (D13) 09:00–12:30 lab W3-L6 · Duration: 1.5 h instruction / 7 h lab (3.5 + 3.5) · Domain D2 · Block DEV
> Learner companion: W03-T03_terraform-modules-state-and-the-whole-stack_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Read and write the Terraform language essentials: variables (with validation), locals, outputs, data sources, and `count` versus `for_each`.
- Split configuration into modules with documented inputs and outputs, and say when **not** to make a module.
- Configure remote state in S3 with locking, and state what the current Terraform docs say about DynamoDB versus `use_lockfile`.
- Name the state hazards (concurrent writes, corruption, secrets in state, drift) and use `import` once, deliberately.
- Run `terraform plan` in CI on pull requests, and destroy and re-create a stack from code only.

## 2. Place in the program
- Prerequisites: the shell and git/PR loop (W01-T02), GitHub Actions and OIDC to AWS (W02-T06), VPC concepts (W02-T02), Terraform first steps: init, plan, apply, destroy, state concept (W02-T09).
- Dependencies: the RDS and ECS topics (W03-T02, W03-T04) supply the by-hand build that this topic codifies; W03-T07 (CD to ECS) deploys into the stack built here; W3-L10 scans the IaC.
- Kestrel link: "the stack re-creates from code only" is the promise that makes handover credible. The customer's IT lead can rebuild it without us.
- Example used in teaching and in the learner reading is a **private S3 bucket module** (an example unrelated to ECS + ALB + RDS), so the lab's stack structure is not given away.

## 3. Teaching outline

### 3.1 Recap and the language essentials (25 min, Mon 16:15)
Overview: Fast pass from W02-T09 (providers, resources, plan/apply) into the five constructs learners need this week.
- Variables: types, defaults, `validation`, `sensitive`; set by `-var`, `*.tfvars`, `TF_VAR_*`.
- Locals: names for computed values; outputs: what a module or root exposes.
- Data sources: read existing things (do not manage them).
- `count` versus `for_each`: key by name, not by position.
Teaching cue: live-edit a small config; run plan. Show the tested `count` versus `for_each` demo: remove the first list item and watch `count` shift every index while `for_each` removes one key.
Check: "You have three buckets in a list and delete the first. What does `count` do? What does `for_each` do?"

### 3.2 Modules (25 min)
Overview: A module is a folder of Terraform with inputs (variables) and outputs. Callers pass inputs and read outputs; they do not reach inside.
- Root module versus child module; `module "x" { source = "./modules/x" }`.
- Composition: root wires module outputs into other modules' inputs.
- Document inputs and outputs (the W3-L3 pass criterion says so): `description`, `type`, sensible defaults, validations.
- When not to modularise: one use, no repeated shape, or a module that only passes every variable through. Prefer a flat config first; extract when a second use appears.
Teaching cue: show the `private_bucket` module and a root that calls it with `for_each`. Show the validation error text (tested).
Check: "Give one sign a module is premature."

### 3.3 State, remote state and locking (20 min)
Overview: State maps config to real resources. Local state breaks the moment two people or a CI job work together.
- Remote state in an S3 bucket: versioning on (docs "highly recommended"), `encrypt = true`, restricted access.
- Locking: current docs (Terraform 1.17.x page) mark `dynamodb_table` **deprecated** and say DynamoDB locking "will be removed in a future minor version"; the supported opt-in is `use_lockfile = true`, which writes a lock object next to the state (needs `s3:GetObject`, `PutObject`, `DeleteObject` on the lock file). Both can be set together while migrating. State this as "what the docs say today"; check the page again before the cohort.
- The bootstrap problem: the state bucket cannot be created by the configuration that uses it; create it once separately (by hand or a tiny bootstrap config) and record how.
**Instructor demo (plan W3.3): show state locking and a corrupted state once** so the lock is understood. Safe version: use the local backend and a slow `local-exec` apply, run a second `plan` and show "Error acquiring the state lock" (tested). For corruption, show a state file with a broken resource entry on a scratch copy (instructor only); never on a learner's real state.
Check: "Why must the state bucket have versioning?"

### 3.4 State hazards and import (10 min)
Overview: What goes wrong and what to do.
- Never edit state by hand; use `terraform state` subcommands, and take a copy first.
- Secrets in state: state can contain secret values in plain text even if marked `sensitive`; encrypt, restrict access, prefer values fetched at runtime.
- "Resource already exists" after a manual build: teach `import` once (an `import` block or the CLI), then insist on destroy and re-create for everything else (plan W3.7 stall point 1).
- Drift: someone changed a resource in the console; plan shows it.
Teaching cue: show an `import` block (illustrative) and the plan it produces.
Check: "A teammate clicks a security group rule in the console. How do you find out, and how do you fix it?"

### 3.5 Plan in CI on pull requests (10 min)
Overview: A reviewer should see the plan before approving the code. CI runs `fmt -check`, `validate`, `plan` on `pull_request`, with read-only credentials via OIDC; `apply` happens only from main (later topic W03-T07).
- No long-lived keys: the role assumed through OIDC (from W02-T06) needs read permissions for plan plus state access.
- Plan output visible in the PR (a comment or job summary).
Teaching cue: show the workflow skeleton from the reading; ask what permission the plan role needs and what it must not have.
Check: "Why is `apply` not run on pull requests?"

### 3.6 Lab W3-L3 (Tue) and W3-L6 (Wed): coaching points (not a talk)
Overview: Coach by questions. The Tue lab builds the VPC and ECS service skeleton as modules with remote state; the Wed lab codifies the stack and proves destroy and re-create from code.
- Tue: "What is the module's contract?" "What does a second plan say?" (the pass criterion is a clean second plan).
- Wed: "No console actions" means a failed re-create is fixed in code, then re-run. Discipline: destroy and re-create is the test, not a ceremony.
- Use the written steps from W3-L4 (the by-hand build) as the to-do list.
- Cost: the stack contains billable parts (ALB, NAT if present, RDS, Fargate); require `terraform destroy` at the end of each lab, then confirm in the console that nothing remains.
Check: "What does 'plan is clean on second run' prove?"

## 4. Labs and project work linked to this topic
- `W3-L3` Terraform modules and remote state · D2 · 3.5 h · Deliverable: VPC and ECS service skeleton as modules with remote state · Pass criteria: `terraform plan` is clean on second run; state in S3 with locking; module inputs/outputs documented.
- `W3-L6` Terraform the whole stack · D2 · 3.5 h · Deliverable: ECS + ALB + RDS defined in Terraform, replacing the manual build · Pass criteria: Destroy and re-create succeeds from code only; no console action; plan runs in CI on pull requests.
- Feeds `P1-M2` (Terraform skeleton plan) and W03-T07 (CD to ECS).

## 5. Common misconceptions and stall points
- "State is a cache I can delete." Deleting it makes Terraform forget what it manages; the next apply tries to create everything again.
- "`sensitive = true` keeps it out of state." It hides output only; values are still in state and plan files.
- "Modules are required." They are a tool; premature modules hide simple code.
- "`count` and `for_each` are interchangeable." Not when items are added or removed in the middle.
- "DynamoDB is required for locking." Docs now deprecate it in favour of `use_lockfile` (verify the page for the version in use).
- Plan stall point 1: "resource already exists" after the manual build: teach `import` once, otherwise destroy and re-create.
- Learners cannot create the state bucket because Terraform wants it to exist first: explain the bootstrap.
- A second `plan` that is not clean usually means a value computed at apply (timestamps, ordering, a changed default); read the diff, do not suppress it.

## 6. Checks for understanding
1. Q: What are two reasons state cannot stay local in a team? A: Concurrent writes without a lock; loss or divergence (no shared copy, no versioning).
2. Q: Which S3 backend argument enables native locking, and what permissions does it need? A: `use_lockfile = true`; `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on the lock file.
3. Q: Why prefer `for_each` over `count` for named things? A: Keys are stable; removing one item does not renumber the others.
4. Q: When do you `import`? A: Once, to adopt something that exists and must be managed; not as a way of life.
5. Q: Is a secret in a `sensitive` variable safe in state? A: No; it is stored in state and plan files, so encrypt and restrict state.
6. Q: What should the CI plan role be able to do? A: Read what it needs and the state; not create or delete resources.

## 7. Facilitation notes
- Pairs on W3-L3, individual-with-a-buddy on W3-L6; one driver, one navigator, swap every 45 minutes. Escalation ladder 0/10/25/40 minutes. Blameless language: a failed destroy is information.
- Pre-stage: a shared state bucket (versioned, encrypted, per-learner key prefix), the OIDC role for plan, `terraform` pinned to a version the lab image supports, a scratch directory for the corruption demo. Check `required_version` and provider versions before the week starts; the author tested with Terraform 1.14.4 and AWS provider 6.75.0 (plan only, no apply).
- Hazards: two learners sharing a state key; learners committing `.terraform/` or `*.tfstate`; secrets in `terraform.tfvars` committed by accident (a `.gitignore` is part of the lab).
- Cost: the full stack can be left running by mistake. Check at 17:00 each lab day with a quick console or CLI sweep; orphaned resources are the main cost risk this week (plan W3.7).
- Instructor note: the plan says state corruption is shown once; keep it contained, scripted and on scratch state.
- Do not hand over the lab module layout; coach toward it ("what would you want to change independently?").

## 8. Sources
- https://developer.hashicorp.com/terraform/language/backend/s3 (opened; v1.17.x page: `use_lockfile`, deprecated `dynamodb_table`, versioning recommendation, lock-file IAM permissions)
- https://developer.hashicorp.com/terraform/language/state/sensitive-data (opened)
- https://developer.hashicorp.com/terraform/language/import (opened; page does not state the version that introduced `import` blocks)
- https://developer.hashicorp.com/terraform/tutorials/automation/github-actions (opened; uses HCP Terraform workflows, not the plain-CLI pattern in the reading)
- Web search summary confirming native S3 locking arrived in Terraform 1.10 (experimental) and is described as generally available in 1.11 (search snippets and the 1.11 upgrade guide listing only; not read in full) [Unverified].
- Local tests: Terraform 1.14.4; `terraform_data` resources, module validation, `count` versus `for_each` plan output, local-backend lock error; AWS provider 6.75.0 offline `validate` and `plan` of the bucket module with fake credentials and skip flags.
