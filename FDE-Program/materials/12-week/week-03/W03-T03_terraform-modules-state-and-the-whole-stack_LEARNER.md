# Terraform: modules, state and the whole stack
> Week 3 · Topic W03-T03 · Read before Monday 16:15, again before Tuesday's lab, and before Wednesday's lab · About 50 min to read

## What you will learn
- The Terraform language essentials you need this week: variables, locals, outputs, data sources, `count` and `for_each`.
- How to build a module with a clear contract (inputs and outputs), compose modules, and recognise when not to.
- What remote state is, how to keep it in S3, and what the current Terraform documentation says about locking: DynamoDB versus `use_lockfile`.
- The state hazards: concurrent writes, secrets in state, hand-edits, drift, and how to use `import` once.
- How to run `terraform plan` in CI on pull requests and why `apply` stays out of it.
- The destroy-and-re-create discipline that makes "the stack is code" a true statement.

## Why this matters for a Forward Deployed Engineer
Imagine you have built a working service for Kestrel Freight by clicking through the AWS console. It runs. Then the IT lead asks two questions: "Can you build the same thing in our test account?" and "What exactly did you create, in case we need to hand it to our own team?" If the honest answer is "I would have to remember my clicks", the work is not finished. Infrastructure as code turns a build into text that can be reviewed, versioned, replayed and destroyed. State is the part people get wrong, because it is the one piece that is not in git and holds the truth about what exists. This chapter teaches the language, the module idea and the state habits, using a deliberately different example (private storage buckets) from the stack you will build in the lab.

## Before you start
- Terraform first steps (W02-T09): `init`, `plan`, `apply`, `destroy`, providers, the idea of state and idempotence.
- Git and pull requests (W01-T02); GitHub Actions and OIDC to AWS (W02-T06).
- VPC and security group vocabulary (W02-T02) for the lab, not for this chapter's example.
- Snippet labels: `tested locally` means I ran it with Terraform 1.14.4 (and, where stated, AWS provider 6.75.0 in `validate` and `plan` mode only, using dummy credentials and the provider's skip flags, with no AWS account). `illustrative` means not run. Nothing here was applied to AWS. Provider and Terraform versions move quickly; check the docs for the versions you use.

## 1. The model in one page
Terraform is **declarative**: you describe the end state, and it works out the steps.

```text
  .tf files (desired)     state file (what Terraform believes exists)     real world (AWS)
        │                          │                                          │
        └──────────── terraform plan: compare desired vs state, refresh state from real world
                                   │
                         terraform apply: make real world match; update state
```

- **Provider**: a plugin that talks to an API (the `aws` provider).
- **Resource**: a thing Terraform manages (`aws_s3_bucket`).
- **State**: Terraform's record mapping each resource block to a real object's ID and attributes. Without it, Terraform cannot know that the bucket in your account is "the one from this block".
- **Plan**: a preview of the changes. A **clean plan** says "No changes" and proves config, state and reality agree.

The lab's pass criterion "plan is clean on second run" means: apply, then plan again immediately and see no changes. That proves apply is repeatable (idempotent).

## 2. Language essentials
### 2.1 Variables
A **variable** is an input to a configuration or module. Give each a `type`, a `description`, and, when there is a sensible one, a `default`. Add a `validation` block to reject nonsense early. This is from a small module I validated locally (`tested locally`):

```hcl
variable "name" {
  type        = string
  description = "Globally unique bucket name."
  validation {
    condition     = can(regex("^[a-z0-9][a-z0-9.-]{1,61}[a-z0-9]$", var.name))
    error_message = "Bucket name must be 3-63 chars: lowercase letters, digits, dots, hyphens."
  }
}
```

Passing a bad value fails at plan time, before anything is created (real output):

```text
Error: Invalid value for variable

  on main.tf line 38, in module "bucket":
  38:   name      = "${var.prefix}-${each.key}-123456789012"
    │ var.name is "Bad_Name-reports-123456789012"

Bucket name must be 3-63 chars: lowercase letters, digits, dots, hyphens.
```

Ways to set variables: `-var 'name=value'`, a `*.tfvars` file, or `TF_VAR_name` environment variables. Files with real secrets must never be committed.

`sensitive = true` on a variable hides its value in CLI output. It is **not** protection (section 6).

### 2.2 Locals and outputs
A **local** names a computed value so you do not repeat yourself; it is not an input.

```hcl
locals {
  buckets = toset(["reports", "exports"])
  tags    = { project = "clinic-demo", managed_by = "terraform" }
}
```

An **output** exposes a value: from a root module, to the person running Terraform (and to other configurations reading state); from a child module, to its caller.

```hcl
output "bucket_arns" {
  value = { for k, m in module.bucket : k => m.bucket_arn }
}
```

### 2.3 Data sources
A **data source** reads something that already exists and that this configuration does not manage, such as the current account ID or a VPC created by another team. It is read-only.

```hcl
# illustrative (needs real AWS credentials to run)
data "aws_caller_identity" "current" {}

locals {
  bucket_name = "clinic-reports-${data.aws_caller_identity.current.account_id}"
}
```

Use data sources for facts you look up; use resources for things you own. Mixing them up (managing something someone else owns) is how teams delete each other's infrastructure.

### 2.4 `count` and `for_each`
Both create several copies of a resource or module. They differ in how they identify each copy:
- `count` uses a **position**: `thing[0]`, `thing[1]`.
- `for_each` uses a **key**: `thing["reports"]`.

I applied three items with each and then removed the **first** one (`tested locally`, `terraform_data` resources, output trimmed):

```hcl
variable "names" { type = list(string) }

resource "terraform_data" "by_count" {
  count = length(var.names)
  input = var.names[count.index]
}

resource "terraform_data" "by_key" {
  for_each = toset(var.names)
  input    = each.value
}
```
```text
# names = ["reports","exports","archive"], then names = ["exports","archive"]
  # terraform_data.by_count[0] will be updated in-place
  # terraform_data.by_count[1] will be updated in-place
  # terraform_data.by_count[2] will be destroyed
  # terraform_data.by_key["reports"] will be destroyed
Plan: 0 to add, 2 to change, 2 to destroy.
```

**What to notice.** With `count`, removing the first item shifted every later item down, so two resources were modified and the last destroyed. With real resources, "modified" can mean "replaced": your data's home might vanish. With `for_each`, only the `reports` key is destroyed. Rule of thumb: use `for_each` over a set or map of **named** things; reserve `count` for "0 or 1" switches (`count = var.enabled ? 1 : 0`) and truly interchangeable copies.

Caveat: `for_each` keys must be known at plan time. If the keys depend on a resource not yet created, Terraform errors; restructure so keys come from variables or locals.

## 3. Modules
A **module** is a directory of Terraform files. The directory you run Terraform in is the **root module**. A **child module** is one the root calls:

```hcl
module "bucket" {
  for_each  = local.buckets
  source    = "./modules/private_bucket"
  name      = "${var.prefix}-${each.key}-123456789012"
  versioned = each.key == "reports"
  tags      = local.tags
}
```

### A module is a contract
Inputs (variables) and outputs are the whole interface. A caller does not reach into the module's resources. That lets you change the module's insides without breaking callers, as long as the contract holds.

Here is the whole child module I used (`tested locally`: `terraform validate` succeeded, and `terraform plan` showed the resources for both buckets; AWS provider 6.75.0, dummy credentials, no AWS account):

```hcl
# modules/private_bucket/main.tf  (variables name, versioned, tags as in section 2.1)
resource "aws_s3_bucket" "this" {
  bucket = var.name
  tags   = var.tags
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket                  = aws_s3_bucket.this.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration {
    status = var.versioned ? "Enabled" : "Suspended"
  }
}

output "bucket_name" {
  value       = aws_s3_bucket.this.bucket
  description = "Name of the bucket."
}

output "bucket_arn" {
  value       = aws_s3_bucket.this.arn
  description = "ARN, for use in IAM policies."
}
```

The plan for the root shows resource addresses that include the module path and the `for_each` key, for example `module.bucket["exports"].aws_s3_bucket.this` and `module.bucket["reports"].aws_s3_bucket_versioning.this`. That is how you read a plan: address first, then the action.

**Document the contract.** Every variable and output gets a `description`; every variable gets a `type`; defaults only where a default is genuinely right. A `README` table of inputs and outputs is useful, and one of this week's pass criteria asks for documented inputs and outputs.

### Composition
A root module wires outputs of one module into inputs of another. For example, if a second module created an IAM policy for read access, you would pass it `module.bucket["reports"].bucket_arn`. Terraform builds a dependency graph from these references and creates things in the right order. You rarely need `depends_on`; if you do, say why in a comment.

### When not to modularise
Modules cost something: another folder, an interface to maintain, and an extra layer between you and the plan. Do **not** extract one when:
- there is only one use and no second one planned;
- the module would merely pass every argument straight through to a single resource (a thin wrapper adds no value);
- you cannot name its purpose in one sentence ("a private bucket with versioning and public access blocked" passes; "common stuff" fails).

A useful order: write a flat configuration first, notice a repeated shape, then extract it. Good module boundaries follow things that change together and could be reused: a network, a service, a database. Bad boundaries follow file size.

**Avoid mega-modules** that take thirty variables and create twenty things; callers cannot understand them. Prefer a few small modules composed in the root.

## 4. Remote state, S3 and locking
### Why local state fails
By default the state is a local file `terraform.tfstate`. That breaks quickly:
- Two people (or a person and CI) each have a different file, so each thinks they own different realities.
- Two applies at once can corrupt state. Terraform prevents this with a **lock**, but only if the backend supports locking.
- A laptop dies; the state is gone; Terraform forgets what it manages.

### The S3 backend
A **backend** says where state is stored. The S3 backend keeps it as an object in a bucket. Illustrative skeleton (I confirmed with `terraform init -backend=false` and `terraform validate` that the arguments are accepted; I did not connect to a bucket):

```hcl
terraform {
  backend "s3" {
    bucket       = "kestrel-example-tfstate-123456789012"
    key          = "clinic-demo/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

From the current Terraform documentation for the S3 backend:
- **Bucket versioning** is "highly recommended ... to allow for state recovery". Turn it on. A corrupted or wrongly applied state can then be rolled back to an older object version.
- `encrypt` enables server-side encryption of the state and lock files; `kms_key_id` lets you choose a KMS key (Terraform then needs the KMS permissions listed on that page).
- Lock and state objects need IAM permissions. Grant the least that works, scoped to the one bucket and key prefix.

### Locking: DynamoDB versus `use_lockfile`
Two mechanisms exist, and this is a topic where older tutorials are out of date.
- **DynamoDB locking** (the older way): you create a DynamoDB table and set `dynamodb_table`. The current docs mark `dynamodb_table` as **Deprecated** and state: "DynamoDB-based locking is deprecated and will be removed in a future minor version."
- **S3 native locking**: set `use_lockfile = true`. Per the docs, it is opt-in and defaults to `false`; Terraform writes a lock file next to the state (for a state key `key`, a `key.tflock` object) and needs `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on that lock file. You can set both mechanisms together "to support migration from older versions". No extra table to create or pay for.

What the docs currently say (S3 backend page for the v1.17.x documentation set, which I read): `use_lockfile` is the supported path and DynamoDB is deprecated. The page I read does not state a minimum Terraform version for `use_lockfile`. My search results indicated native locking was introduced in Terraform 1.10 as experimental and described as generally available in 1.11 [Unverified: not read from the release notes]. Practical advice: pin the Terraform version your team uses, use `use_lockfile`, and re-read the backend page when you upgrade. Existing projects with `dynamodb_table` should migrate while the docs still allow both.

### What a lock looks like
A lock stops two operations from using the same state at once. I demonstrated with the **local** backend (the mechanism is the same idea; the S3 error text differs in its detail) by starting a slow `apply` and running `plan` in a second terminal (`tested locally`):

```text
Error: Error acquiring the state lock

Error message: resource temporarily unavailable
Lock Info:
  ID:        9a44a5a3-d41e-934e-b67b-d1dced378427
  Path:      terraform.tfstate
  Operation: OperationTypeApply
  Who:       someone@some-machine
  Version:   1.14.4
  Created:   2026-12-07 03:43:42.773053 +0000 UTC
```

Read the `Who` and `Operation` lines: they tell you whose run holds the lock. If the other run is truly dead (a crashed CI job), `terraform force-unlock <ID>` releases it, but only after you are sure nobody is applying. `-lock=false` exists and is almost always the wrong answer.

### The bootstrap problem
Terraform keeps state in a bucket, but something has to create that bucket first, and it cannot be the configuration that stores state in it. The usual answer: create the state bucket **once**, separately (a small bootstrap configuration with local state, or by hand), enable versioning and encryption, restrict access, and write down how and by whom. Everything else uses it. Do not try to be clever about managing the bucket with the same configuration on day one.

### Layout
One state per independently-changing unit (for example a network, and a service built on it), identified by different `key` values. A single giant state is slow and risky: everyone locks everything. Many tiny states make wiring painful. Start with one state for this week's stack, split when you have a reason.

## 5. State hazards
### Concurrent writes and corruption
Locking prevents simultaneous writes. Corruption (a truncated or hand-edited file, a failed write) is what versioning is for: restore the previous object version, then run `terraform plan` and read the result carefully. The instructor will demonstrate a damaged state on scratch data once so you recognise what it looks like.

Rules:
- **Never edit the state file by hand.** Use `terraform state list`, `show`, `mv`, `rm` for deliberate surgery, and copy the state first.
- Do not delete `.terraform/` thinking it is state (it holds downloaded providers and backend info; it is safe to delete and re-`init`). Do not delete `terraform.tfstate`.
- Add to `.gitignore`: `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars` that contain secrets, crash logs. Commit `.terraform.lock.hcl` (it pins provider versions).

### Secrets end up in state
Even `sensitive` values are stored in state. I applied a `terraform_data` resource whose input was a `sensitive` variable (`tested locally`):

```text
pw = <sensitive>            <- hidden in the CLI output
```
```sh
grep -n "not-a-real-password" terraform.tfstate
# 8:      "value": "not-a-real-password",   <- plain text in the state file
```

The Terraform documentation says the same: values from `sensitive` variables are stored in state and plan files, anyone who can read those can read the values, and you should store state remotely, encrypt it, and limit access (the S3 backend's `encrypt` option is the relevant setting). Practical habits:
- Treat the state bucket as sensitive: restrict who can read it, enable versioning and encryption, log access.
- Prefer designs where the secret never passes through Terraform: for example let RDS manage the master password in Secrets Manager (W03-T02), and have the application fetch it at runtime, rather than creating a password in Terraform and passing it in.
- For plan files (`-out`), remember they contain the same sensitive values; do not leave them as public CI artifacts.

### Drift
**Drift** is real infrastructure differing from state, usually because someone changed it in the console. `terraform plan` refreshes and shows the difference. Decide which is right: if the console change was a good idea, copy it into code; if not, apply to revert it. Either way, the code wins by next Friday.

### `import`: once, on purpose
When something exists but Terraform does not know about it (the classic: you built it by hand and now want code to manage it), you get "already exists" errors on apply. You can **import** it into state. Current Terraform supports an `import` block in configuration (the docs say you provide the resource ID and the address of the resource in state, plus a matching `resource` block, and can have Terraform draft configuration with `terraform plan -generate-config-out=<file>`). Illustrative shape:

```hcl
# illustrative; I did not run an import against a real resource
import {
  to = aws_s3_bucket.legacy
  id = "kestrel-legacy-bucket"
}

resource "aws_s3_bucket" "legacy" {
  bucket = "kestrel-legacy-bucket"
}
```

Then `terraform plan` shows it will import and whether the code matches reality; `apply` records it.

Use import **once** for something that must keep existing (a database holding real data, say). For everything else, especially the by-hand practice build this week, do **not** import dozens of pieces. Destroy the hand-built resources and re-create from code. Importing everything is slow, error-prone, and proves nothing about whether your code can build the stack from scratch, which is the actual goal.

## 6. Plan in CI on pull requests
The review habit: a reviewer approves code **and** sees what it will do. A CI job runs on every pull request, with credentials that can read but not change infrastructure, and shows the plan.

```text
pull_request ──► checkout ──► terraform fmt -check ──► init ──► validate ──► plan ──► show plan to reviewer
(no apply here)                                                      (read-only role via OIDC)
merge to main ──► separate, controlled apply job (W03-T07)
```

Illustrative workflow (not run; action names and versions need checking; the HashiCorp tutorial I opened uses HCP Terraform-specific actions instead of this plain-CLI pattern):

```yaml
name: terraform-plan
on:
  pull_request:
    paths: ["infra/**"]
permissions:
  id-token: write      # OIDC to AWS: no long-lived keys
  contents: read
  pull-requests: write # only if you post the plan as a comment
jobs:
  plan:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: infra } }
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3        # [Unverified: not opened]
        with: { terraform_version: "1.14.4" }
      - uses: aws-actions/configure-aws-credentials@v4   # [Unverified: not opened; see W02-T06]
        with:
          role-to-assume: arn:aws:iam::123456789012:role/terraform-plan-readonly
          aws-region: us-east-1
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate
      - run: terraform plan -input=false -lock-timeout=60s -no-color | tee plan.txt
```

Design points:
- **No long-lived keys.** The role is assumed through OIDC (from W02-T06). Its trust policy should be limited to this repository.
- **Least privilege.** The plan role needs read access to what Terraform refreshes and access to the state (read, and the lock-file permissions if you use `use_lockfile`, because a plan takes the lock). It must not be able to create or delete infrastructure. The apply role is a different, narrower-trust role used from a protected branch or environment.
- `-input=false` makes Terraform fail instead of waiting for a prompt that nobody will answer (a CI job that waits for a prompt hangs until it times out).
- `-lock-timeout` waits a while for a lock instead of failing at once.
- Plan files and logs can contain sensitive values; do not publish them.
- Forks: do not give pull requests from forks credentials.

## 7. Destroy and re-create: the discipline
"The stack is code" is only true if you can prove it. The proof is:
1. `terraform destroy` removes everything the configuration manages.
2. `terraform apply` builds it again from the same code, with **no console actions in between**.
3. A second `plan` says "No changes".

If step 2 fails ("already exists", an ordering problem, a missing dependency), that is the lesson: fix the **code**, not the console, then destroy and try again. Typical causes:
- A hidden manual dependency (a resource you created by hand that the code assumes exists).
- A missing explicit dependency, or a value that is only known after apply.
- Something that cannot be destroyed while it holds data (a non-empty S3 bucket, a database with deletion protection). Decide deliberately: set the safeguard in code and turn it off only in disposable environments.
- Resource names that must be unique globally or are reserved for a while after deletion.

**Cost and clean-up.** A real stack contains pieces that bill while they exist (for example a load balancer, a NAT gateway, a database, running containers). Each lab ends with `terraform destroy`, then a quick check in the console or CLI that nothing remains, and a look at billing the next day. Never walk away with a stack running because "Terraform will remember". The state bucket and its small objects stay; that is fine, but delete the lock object only through Terraform.

## Common mistakes and how to avoid them
- **`count` over a list of named things.** Removing an item renumbers the rest. Use `for_each`.
- **Believing `sensitive` protects state.** It does not. Encrypt, restrict, and avoid passing secrets through Terraform.
- **Editing state by hand or deleting it.** Use `terraform state` commands, keep versions.
- **Skipping the lock** (`-lock=false`). Wait or `force-unlock` only when sure.
- **Local state in a team.** Use a remote backend before the second person joins.
- **Committing `*.tfstate` or secrets in `*.tfvars`.** `.gitignore` first.
- **A module for everything.** Flat first; extract when repeated.
- **Mega-modules with dozens of inputs.** Compose small ones.
- **Importing the whole hand-built stack.** Import once for what must survive; destroy and re-create the rest.
- **Fixing a failed re-create in the console.** Fix the code.
- **CI plan role with admin rights.** Read-only for plan; separate apply role.
- **Copying a blog's `dynamodb_table` setup.** Check the current backend docs first.

## Try it yourself
1. **Variables with a rule.** Write a variable `environment` that only accepts `dev`, `test` or `prod`, with a clear error message. Verify it with a bad value using `terraform validate`/`plan` and the `terraform_data` resource (no cloud account needed). A good answer uses `contains([...], var.environment)` in `condition` and shows the error output.
2. **`count` versus `for_each`.** Reproduce the experiment in section 2.4 with `terraform_data` and your own names. Record the plan summary for removing the first and the last item in each case. A good answer notes that `count` only misbehaves when you remove from the middle or the front.
3. **Design a module contract.** On paper, define a module that creates a private bucket with an optional lifecycle rule for old objects: list the variables (name, type, default, validation) and outputs. Decide whether the lifecycle belongs in this module or a second one. A good answer keeps the module's purpose to one sentence and explains the choice.
4. **Lock demo.** In a scratch directory with only `terraform_data` and a `local-exec` provisioner running `sleep 12`, start `terraform apply` in one terminal and `terraform plan` in another. Read the `Lock Info`. A good answer identifies who holds the lock and what operation, and says what you would check before running `force-unlock`.
5. **State secret hunt.** In a scratch directory, apply a `terraform_data` resource whose input is a variable marked `sensitive`, then `grep` the state. Write down two mitigations. A good answer lists encrypted remote state with restricted access, and a design that keeps the secret out of Terraform.

## Self-check
1. Why does Terraform need state?
2. What does `for_each` give you that `count` does not?
3. What are the two ways to lock an S3 backend, and what do the current docs say about them?
4. Why must the state bucket exist before the configuration that stores state in it?
5. Does marking a variable `sensitive` keep it out of the state file?
6. When is `terraform import` appropriate?
7. What should the CI plan role be allowed to do, and what must it not do?
8. What are the three steps that prove a stack is reproducible from code?

<details>
<summary>Answers</summary>

1. It maps each resource block to the real object's ID and attributes, so Terraform knows what it manages and what to change.
2. Stable keys. Adding or removing one named item does not renumber or replace the others.
3. DynamoDB (`dynamodb_table`) and S3 native locking (`use_lockfile = true`). The docs mark `dynamodb_table` deprecated, saying DynamoDB-based locking will be removed in a future minor version; `use_lockfile` is opt-in and defaults to false.
4. The backend is read at `init`, before any resources are created. Create the bucket once beforehand (bootstrap).
5. No. It hides the value in CLI output only; state and plan files still contain it.
6. Once, to adopt an existing resource that must keep existing. Not as a way to avoid destroying and re-creating a practice build.
7. Read what Terraform refreshes and use the state (including lock-file permissions); it must not create, change or delete infrastructure.
8. `terraform destroy`; `terraform apply` from code only, with no console actions; a second `plan` showing no changes.
</details>

## Glossary
- **Backend**: where Terraform stores state (local file, S3, and others).
- **Child module / root module**: a called module / the directory you run Terraform from.
- **Clean plan**: a plan with no changes.
- **Data source**: a read-only lookup of an existing object.
- **Drift**: real infrastructure differing from state or code.
- **`for_each` / `count`**: ways to create multiple instances; keyed versus positional.
- **Import**: record an existing resource in state.
- **Lock**: mechanism preventing two operations from using the same state at once.
- **Module**: a directory of Terraform with inputs and outputs.
- **Provider**: plugin that talks to an API.
- **State**: Terraform's record of managed resources.
- **`use_lockfile`**: S3 backend option for native lock files.

## Further reading
- S3 backend: https://developer.hashicorp.com/terraform/language/backend/s3 (opened; the authoritative text on `use_lockfile`, the deprecation of `dynamodb_table`, versioning and IAM permissions).
- Sensitive data in state: https://developer.hashicorp.com/terraform/language/state/sensitive-data (opened; why `sensitive` is not enough and what to do).
- Import: https://developer.hashicorp.com/terraform/language/import (opened; the `import` block and generating configuration).
- Terraform with GitHub Actions: https://developer.hashicorp.com/terraform/tutorials/automation/github-actions (opened; the PR plan and merge apply pattern, shown with HCP Terraform).
- Terraform Associate review guide (syllabus checklist, no exam taken): https://developer.hashicorp.com/terraform/tutorials/certification-004/associate-review-004 (listed in the plan; not opened by the author [Unverified]).

## How this connects to your lab
W3-L3 asks for a VPC and ECS-service skeleton as modules with state in S3 and locking, a clean second plan, and documented inputs and outputs. W3-L6 asks you to define the full stack in Terraform in place of the by-hand build, prove destroy and re-create from code only with no console action, and run `plan` in CI on pull requests. This chapter gave you the tools: variables and outputs, module contracts, remote state with locking, `import` once, and the CI plan pattern. What the modules should be called, how the lab stack divides, and which settings it needs are yours to design from the steps you write down in the by-hand ECS lab. End each lab with `terraform destroy` and a check that nothing billable remains.
