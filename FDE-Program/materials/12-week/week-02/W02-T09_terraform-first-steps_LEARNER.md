# Terraform first steps
> Week 2 · Topic W02-T09 · Read before the Thursday 15:15 lab, and again after it · About 35 min to read

## What you will learn
- What infrastructure as code (IaC) is, why teams use it, and what Terraform does and does not do.
- The four commands in order (`init`, `plan`, `apply`, `destroy`) and exactly what each one touches.
- How to read a plan line by line, and why the "replace" symbol deserves a pause.
- What Terraform state is, where it lives, and why you never commit or edit it.
- What idempotence and drift mean, shown with a second `apply` and a manual change.
- How to tear a stack down safely and prove nothing is left running.

## Why this matters for a Forward Deployed Engineer
Imagine Kestrel Freight's operations manager asks, three months after you left, "can we run the same system for our second depot?" If you built it by clicking in the console, the honest answer is "I will try to remember what I clicked". If the stack is code, the answer is "copy the folder, change two values, run `plan`, read it, run `apply`". Customers also ask auditors-style questions: "who changed the firewall rule and when?" Code in git answers that with a commit. IaC does not make you faster on day one. It makes the second, third and tenth deployment boring, and boring is what a customer wants from infrastructure.

## Before you start
- You have created an S3 bucket and an IAM role by hand (W01-T06, W02-T05). You know what those objects are; here we only automate creating them.
- You can use a shell and git (W01-T02). You have an AWS CLI profile for the sandbox account.
- Terraform is installed. Run `terraform version` to check. The examples here ran on Terraform v1.14.4 (tested locally); newer versions behave the same for what we cover. A newer version number is not a problem.

## 1. What infrastructure as code is

Infrastructure means the things your software runs on: networks, servers, buckets, roles, load balancers. **Infrastructure as code** means you describe those things in text files, keep the files in git, and use a tool to make the real world match the files.

Compare two ways of getting a bucket:

| | Console (by hand) | Code |
|---|---|---|
| Repeatable | You repeat the clicks and hope | Run the same files again |
| Reviewable | A screenshot, maybe | A pull request with a diff |
| Reversible | You remember what you made | `destroy` removes what the code made |
| Documented | Rarely | The code is the documentation of what exists |
| Speed the first time | Faster | Slower |

Terraform is a tool from HashiCorp for IaC. It is **declarative**: you write *what should exist* ("a bucket named X with this tag"), not the steps. Terraform compares what you wrote with what it knows exists and works out the steps.

What Terraform is not: it is not a configuration manager for the inside of servers, and it does not watch your system continuously. It acts only when you run it.

**A note on Terraform and OpenTofu.** In August 2023 HashiCorp announced that future Terraform releases would move from the Mozilla Public License 2.0 to the Business Source License 1.1 (source: HashiCorp's announcement, linked under Further reading). In response a community group created **OpenTofu**, a fork now hosted under the Linux Foundation; its FAQ says it aims to stay open source and to be compatible with Terraform. For what you do in this program the commands and the file format are the same, and the skill transfers. We use Terraform. If a customer says "we use OpenTofu", you already know it. Check the licence terms yourself before recommending either to a customer; that is a legal question, not a technical one.

## 2. The building blocks

A Terraform project is a folder of `.tf` files written in a language called HCL (HashiCorp Configuration Language). Four words cover most of what you need today.

**Provider.** A plugin that knows how to talk to one API, such as AWS. You declare which providers you need, and Terraform downloads them.

**Resource.** One object Terraform creates and manages: one bucket, one role. Each has a *type* (`aws_s3_bucket`) and a *local name* you choose (`reports`). Together they form an address, `aws_s3_bucket.reports`.

**Data source.** A read-only lookup of something that already exists or can be computed. It never creates anything.

**Argument and attribute.** Arguments are the values you write inside a resource block (`bucket = "..."`). Attributes are the values Terraform learns afterwards (such as an ARN, the unique identifier of an AWS object).

Here is a complete small configuration. It describes a bucket for monthly invoices and a role that a Lambda function could use. The names are made up for this chapter and the config is **illustrative** in how you would use it, but the plan below was **tested locally** (Terraform v1.14.4, AWS provider 6.75.0) with fake credentials, so no real AWS call was made.

```hcl
terraform {
  required_version = ">= 1.5"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "invoices" {
  bucket = "harbor-invoices-example-123456789012"
  tags = {
    Project = "training"
  }
}

data "aws_iam_policy_document" "assume" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["lambda.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "invoice_reader" {
  name               = "harbor-invoice-reader"
  assume_role_policy = data.aws_iam_policy_document.assume.json
}
```

What to notice:

- The `terraform` block says which Terraform version and which provider versions this code expects. `~> 6.0` means "6.x, but not 7".
- The role refers to the data source with `data.aws_iam_policy_document.assume.json`. That reference is how Terraform learns the order of work: it must read the data source before it can create the role.
- The role has *no permissions* yet. A role with only a trust policy can be assumed but can do nothing. Giving it exactly the permissions it needs is a separate, deliberate step (least privilege).
- Bucket names are global across all AWS accounts, so a collision with someone else's name is possible. A suffix such as your account ID reduces that risk.
- The provider docs now mark several arguments written *inside* `aws_s3_bucket` (such as `acl`, `versioning` and `server_side_encryption_configuration`) as deprecated, replaced by separate resources such as `aws_s3_bucket_versioning`. Old blog posts still show the inline style. Prefer the current provider documentation over a blog post.

## 3. The loop: init, plan, apply, destroy

```text
   write .tf files
        |
        v
  terraform init      <- downloads providers, prepares the folder (touches no cloud objects)
        |
        v
  terraform plan      <- read-only: "what would change?"
        |
        v
  terraform apply     <- plans again, asks you to approve, then changes the real world
        |
        v
  terraform destroy   <- removes everything Terraform manages here
```

### 3.1 `terraform init`

`init` prepares a working directory. It finds the providers your configuration names, downloads them, and records the exact versions it chose in a **dependency lock file**, `.terraform.lock.hcl`. HashiCorp's docs tell you to commit that file so teammates and CI use the same provider versions. Re-running `init` is safe.

Output from the config above (tested locally, trimmed):

```text
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 6.0"...
- Installing hashicorp/aws v6.75.0...
- Installed hashicorp/aws v6.75.0 (signed by HashiCorp)
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
...
Terraform has been successfully initialized!
```

After `init` you will see a hidden `.terraform/` folder. That holds the downloaded plugins. Do not commit it. Commit `.terraform.lock.hcl`.

### 3.2 `terraform plan`

`plan` reads your files, reads the current state (section 5), may refresh from the real world, and prints what it *would* do. It changes nothing. A plan without `-out` is called speculative: Terraform warns that it cannot guarantee exactly the same actions if you apply later, because the world can change in between.

Tested output for the config above (trimmed; the IAM role section is shortened):

```text
Terraform will perform the following actions:

  # aws_iam_role.invoice_reader will be created
  + resource "aws_iam_role" "invoice_reader" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = { + Service = "lambda.amazonaws.com" }
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + name                  = "harbor-invoice-reader"
      + path                  = "/"
      ...
    }

  # aws_s3_bucket.invoices will be created
  + resource "aws_s3_bucket" "invoices" {
      + arn    = (known after apply)
      + bucket = "harbor-invoices-example-123456789012"
      + id     = (known after apply)
      + region = "us-east-1"
      + tags   = { + "Project" = "training" }
      ...
    }

Plan: 2 to add, 0 to change, 0 to destroy.
```

Two flags are worth knowing:

- `terraform plan -out=FILE` saves the plan so `apply` can run exactly that plan later. The docs say the file holds your full configuration and planned values, so treat it as potentially sensitive, and do not give it a `.tf` suffix.
- `terraform plan -detailed-exitcode` makes the exit code meaningful: 0 means no changes, 1 means error, 2 means changes present. CI uses this to detect drift. Tested locally: it returned 2 when a change was pending and 0 when none was.

### 3.3 `terraform apply`

`apply` without a saved plan makes a fresh plan, shows it, and asks you to approve before it changes anything. With a saved plan file it runs that plan and does not ask. The flag `-auto-approve` skips the question. The docs warn that it also applies destructive changes, so automation should review a plan first. A good habit for the lab: never use `-auto-approve` until you have read one plan in full.

Tested output of a first apply on a harmless local resource (see section 6 for why we use a local resource to demonstrate):

```text
local_file.note: Creating...
local_file.note: Creation complete after 0s [id=2ffa7f6c...]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

On AWS, the same pattern prints one `Creating...` and `Creation complete` pair per resource, with the time each took, and the same final summary line. Costs and quotas apply to anything real. Before you run `apply` against AWS, run `aws sts get-caller-identity` and read out the account ID. It takes five seconds and it has stopped many people from applying to the wrong account.

### 3.4 `terraform destroy`

`destroy` deprovisions every object Terraform manages in this configuration. The docs call it "just a convenience alias" for `terraform apply -destroy`, and they describe it as meant for temporary development infrastructure. To preview, run `terraform plan -destroy`.

Tested locally, `destroy` stops and asks:

```text
Plan: 0 to add, 0 to change, 1 to destroy.

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.
```

Typing anything other than `yes` cancels. Read the list above that prompt every time.

## 4. Reading a plan

A plan is something you *review*, like a code diff. Learn its symbols:

| Symbol | Meaning (from the Terraform docs) | What to think |
|---|---|---|
| `+` | create | New object. Check name, region, tags. |
| `-` | destroy | Will be deleted. What data lives in it? |
| `~` | update in place | Changed without recreating. Usually safe. |
| `-/+` | replace (destroy, then create) | Pause. Anything stored inside is gone. |

The last line, `Plan: X to add, Y to change, Z to destroy.`, is the summary. Read it first, then the details.

`(known after apply)` means the value is decided by AWS when the object is created (an ARN, an ID). It is not an error.

A replace usually appears when you change an argument that the cloud cannot change on a live object (for example a bucket name, or the name of a role). Terraform marks the cause with a comment like `# forces replacement`. An illustrative fragment:

```text
  # aws_s3_bucket.invoices must be replaced
-/+ resource "aws_s3_bucket" "invoices" {
      ~ bucket = "harbor-invoices-example-111111111111" -> "harbor-invoices-example-123456789012" # forces replacement
        ...
    }
Plan: 1 to add, 0 to change, 1 to destroy.
```

Read that as: "renaming the bucket means deleting the old one and making a new, empty one". If the old bucket held invoices, you just found a data-loss bug in review, which is what a plan is for.

**Exercise to build the habit:** before you read a plan in detail, predict the summary line from the diff of your code. If you were wrong, find out why.

## 5. State: Terraform's memory

Terraform writes `aws_s3_bucket.invoices` in your file, but AWS knows only about a bucket called `harbor-invoices-example-123456789012`. Something must connect the two. That something is **state**.

The Terraform docs describe the primary purpose of state as storing bindings between objects in a remote system and the resource instances in your configuration. It also keeps metadata and helps performance on large setups.

By default state is a local JSON file called `terraform.tfstate` in the working directory. We looked at a real one while preparing this chapter (tested locally). It starts like this:

```json
{
  "version": 4,
  "terraform_version": "1.14.4",
  "serial": 5,
  "lineage": "16385e21-...",
  "outputs": { ... },
  "resources": [ { "mode": "managed", "type": "...", "name": "...", "instances": [ ... ] } ]
}
```

Things to know:

1. **Without state Terraform cannot know what it owns.** If you delete the file, the next `plan` says "to add" for everything, because as far as Terraform knows nothing exists. Applying that against a real account would try to create duplicates or fail on name clashes. The real objects are not removed; they are simply orphaned.
2. **State can contain secrets.** Anything Terraform reads or writes about a resource may be in the file, including passwords the provider handles. The docs warn that storing state in version control can expose secrets. Put `terraform.tfstate*` and `.terraform/` in `.gitignore`.
3. **Never edit it by hand.** To look, use commands:

```text
terraform state list            # every address Terraform manages
terraform state show ADDRESS    # all attributes of one
```

Tested locally: `terraform state list` printed `local_file.note` while the resource existed and printed nothing after `destroy`.

4. **A file on your laptop does not work for a team.** If two people each have their own state file, each believes they own different things. The docs recommend a remote backend (or HCP Terraform) for team work. Week 3 covers a remote backend and locking (so two applies cannot run at once). For the lab today you need only be able to say *where your state is* and *why that location is not enough for a team*.

## 6. Idempotence

An operation is **idempotent** if doing it twice has the same effect as doing it once. A Terraform run is meant to behave this way: if the real world already matches your code, `apply` does nothing.

Here is the check, tested locally with the `hashicorp/local` provider (it manages a file on disk, so no cloud cost; the *behaviour* is the same one you will see on AWS):

```text
$ terraform apply -auto-approve      # first time
...
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

$ terraform apply -auto-approve      # second time, nothing changed
local_file.note: Refreshing state... [id=2ffa7f6c...]

No changes. Your infrastructure matches the configuration.

Terraform has compared your real infrastructure against your configuration
and found no differences, so no changes are needed.

Apply complete! Resources: 0 added, 0 changed, 0 destroyed.
```

What to notice: the second run first *refreshes* (reads the real object), compares, and finds nothing to do. Seeing `0 added, 0 changed, 0 destroyed` on a second run is your evidence that the configuration fully describes what exists. If a second `apply` keeps wanting to change something, one of two things is true: the config contains a value that changes every run, or something else keeps changing the object. Both are bugs to investigate before handing anything to a customer.

## 7. Drift

**Drift** is when the real world differs from what Terraform last recorded, because something changed outside Terraform: a person in the console, a script, another tool.

Terraform notices drift during the refresh step of the next `plan`. In the tested local run, we edited the managed file by hand and ran `plan`. The local provider treats a changed file as "the object no longer matches", so it planned to recreate it:

```text
local_file.note: Refreshing state... [id=2ffa7f6c...]
  # local_file.note will be created
  + resource "local_file" "note" { ... }
Plan: 1 to add, 0 to change, 0 to destroy.
```

On AWS, a manual change to a bucket tag typically shows up as an update in place (illustrative, not tested; the surrounding note wording varies by Terraform version [Unverified exact text]):

```text
  # aws_s3_bucket.invoices will be updated in-place
  ~ resource "aws_s3_bucket" "invoices" {
      ~ tags = {
          - "Owner" = "someone-in-the-console" -> null
            # (1 unchanged element hidden)
        }
    }
Plan: 0 to add, 1 to change, 0 to destroy.
```

You have two honest choices when you find drift:

1. The code is right: `apply` puts reality back. The manual change is lost.
2. The manual change was right: edit the code to match, then `plan` until it says "No changes".

Pick on purpose and write down why. "I will apply to be safe" can undo an emergency fix that someone made at 02:00 for a good reason. Ask first.

One more warning from the provider docs: for some arguments (versioning on the older inline style, for example) Terraform may not detect changes made outside it. A clean plan means "no differences *that Terraform can see*".

## 8. Destroy discipline

In the sandbox every resource you leave behind is money and clutter. Follow this routine at the end of every lab:

1. `terraform plan -destroy` and read the list. Is it what you expect?
2. `terraform destroy`, read the prompt, type `yes`.
3. `terraform state list` must print nothing.
4. Check outside Terraform: in the console or with a CLI listing command (for example, list buckets and look for yours). Anything that exists but is not in state is a stray. Tag everything you create (`Project = "training"`) so the sandbox's clean-up job can find strays.
5. Do not delete `terraform.tfstate` before destroying. That is the quickest way to orphan real objects.

What costs money in this program: NAT gateways, load balancers (tomorrow's ALB bills by the hour), databases, Fargate tasks and Kubernetes clusters. A bucket and an empty role are effectively free, but the habit is the same.

`terraform destroy -target=ADDRESS` can remove a single resource and its dependents, but treat targeting as a surgical tool for emergencies, not a routine.

## Common mistakes and how to avoid them
- **Committing state or `.terraform/`.** Add them to `.gitignore` on day one; commit `.terraform.lock.hcl`.
- **Reading the last line only.** Always scan for `-` and `-/+` before you type `yes`.
- **Applying to the wrong account.** `aws sts get-caller-identity` first, every time.
- **Fixing in the console "just this once".** It creates drift; your next apply may undo it.
- **Copying inline `aws_s3_bucket` arguments from an old tutorial.** Check the current provider docs.
- **Using `-auto-approve` as a habit.** It removes the only human check.
- **Forgetting teardown.** Make `destroy` the last item on your lab checklist, not an optional extra.
- **Assuming a bucket name is free.** Names are global; add a suffix.

## Try it yourself
1. **No-cloud loop.** In a temporary folder, write a config that uses the `hashicorp/local` provider to create one small text file with a `local_file` resource. Run `init`, `plan`, `apply`. A good answer: you can point at the `+` line in the plan and at the file on disk.
2. **Prove idempotence.** Run `apply` again. A good answer: "No changes", and `0 added, 0 changed, 0 destroyed`. Now change the `content` and run `plan` before `apply`: what symbol and which summary line do you predict, and were you right?
3. **Cause drift.** Edit the file by hand, then run `plan`. Explain in one sentence what Terraform believes happened and which of the two fixes (apply, or edit the code) you would choose and why.
4. **Read a state.** Run `terraform state list` and `terraform state show` on your resource. Write down which attribute you could not have known before `apply`.
5. **Destroy cleanly.** Run `terraform plan -destroy`, then `destroy`. A good answer: `state list` prints nothing and the file is gone.

## Self-check
1. What does `terraform init` change on disk, and which of the files it produces do you commit?
2. A plan ends with `Plan: 1 to add, 0 to change, 1 to destroy.` What is the most likely meaning, and what do you check before applying?
3. Why does Terraform need state?
4. Why must you not commit `terraform.tfstate`?
5. What does it mean when a second `apply` shows `0 added, 0 changed, 0 destroyed`?
6. A colleague edited a tag in the console. What does your next `plan` show and what are your two options?
7. How do you prove that a `destroy` left nothing running?
8. Name two reasons a team should not keep state only on one person's laptop.

<details>
<summary>Answers</summary>

1. It creates the hidden `.terraform/` folder (downloaded providers) and writes `.terraform.lock.hcl`. Commit the lock file; do not commit `.terraform/`.
2. One object is being replaced (destroy and create). Check the line marked `# forces replacement` and what data the old object holds.
3. It maps each resource in your code to a real object and holds metadata, so Terraform knows what it already owns.
4. It can contain secrets and it is the map of your infrastructure; in version control it can be read by anyone with repo access.
5. The code fully describes reality; applying twice does the same as applying once (idempotence).
6. A diff on that tag (usually an in-place update). Either apply to restore it, or change the code to match and re-plan until there are no changes.
7. `terraform state list` is empty, and a listing outside Terraform (console or CLI) shows no leftover resources with your tags.
8. Other people's applies would not see what you created (separate state), and a lost laptop loses the memory of what exists; there is also no locking against two simultaneous applies.
</details>

## Glossary
- **IaC (infrastructure as code):** infrastructure described in text files kept in version control.
- **Declarative:** you state the desired end result; the tool computes the steps.
- **Provider:** a plugin that talks to one platform's API.
- **Resource:** one managed object, addressed as `type.name`.
- **Data source:** a read-only lookup.
- **Plan:** a preview of what `apply` would do.
- **State:** Terraform's record mapping your code to real objects.
- **Lock file (`.terraform.lock.hcl`):** pins the provider versions chosen by `init`.
- **Idempotent:** doing it twice equals doing it once.
- **Drift:** the real world no longer matches what Terraform recorded or your code says.
- **ARN:** Amazon Resource Name, the unique identifier of an AWS object.
- **OpenTofu:** a community fork of Terraform under the Linux Foundation.

## Further reading
- https://developer.hashicorp.com/terraform/cli/commands/plan : plan symbols, `-out`, `-detailed-exitcode`, speculative plans.
- https://developer.hashicorp.com/terraform/cli/commands/apply : approval, saved plans, `-auto-approve` warning.
- https://developer.hashicorp.com/terraform/cli/commands/init : what init does, backend and provider installation.
- https://developer.hashicorp.com/terraform/cli/commands/destroy : destroy as an alias for `apply -destroy`.
- https://developer.hashicorp.com/terraform/language/state : the purpose of state, local file, remote recommendation, secrets warning.
- https://developer.hashicorp.com/terraform/language/files/dependency-lock : why `.terraform.lock.hcl` is committed.
- https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license : the August 2023 licence change.
- https://opentofu.org/faq/ : what OpenTofu is and how it relates to Terraform.
- https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/s3_bucket.html.markdown : the AWS provider's bucket documentation, including the deprecated arguments. The provider changes often; always check the current version.

## How this connects to your lab
In `W2-L10` (2 h) you will write Terraform for an S3 bucket and an IAM role of your own design and run the full loop. The lab checks three things: a second `apply` reports no changes; `destroy` leaves no resources; and you can explain where your state is stored. Use this chapter's habits: read every plan, confirm your account first, and finish with destroy and a check outside Terraform. The lab does not ask for remote state; that arrives in Week 3, where Terraform grows from one bucket to a whole stack.
