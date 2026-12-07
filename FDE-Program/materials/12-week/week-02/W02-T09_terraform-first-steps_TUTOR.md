# W02-T09 · Terraform first steps — TUTOR GUIDE
> Week 2 · Thu (D9) 15:15–17:15 · Duration: the plan schedules this slot as a 2 h LAB (no separate instruction row); plan a 25–30 min walkthrough at the start of the slot, then lab · Domain D2 (cloud and infrastructure) · Block DEV
> Learner companion: W02-T09_terraform-first-steps_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Explain in two sentences what infrastructure as code (IaC) buys over clicking in the console, and what Terraform's job is (and is not).
- Run `terraform init`, `plan`, `apply` and `destroy` in order and say what each one touches (files, provider plugins, real cloud, state).
- Read a plan: tell create, update in place and replace apart, and spot `(known after apply)` values.
- Explain state as Terraform's memory of the objects it manages, say where it lives by default, and why it must never be committed or hand-edited.
- Show idempotence (a second `apply` reports no changes), describe drift, and tear a stack down without leaving billable leftovers.

## 2. Place in the program
- Prerequisites: AWS core model and IAM (W01-T06), Wed's S3/IAM work (W02-T05), the "do it by hand first, then automate" rule (plan W2.3). Learners have by now built a VPC and a bucket by hand, so they know what Terraform will automate.
- Later topics: W03-T03 (modules, remote state and locking, the whole stack as code, plan in CI) builds directly on this. Week 3 will say "remember the state file from Thursday of Week 2".
- Kestrel link: Kestrel's exception tracker (Weeks 3–4) is rebuilt from code, not by clicking. A repeatable stack is what lets a handover pack say "a cold operator can deploy it".

## 3. Teaching outline

### 3.1 Why code, not clicks (about 5 min)
Overview: Console work is not repeatable, reviewable or reversible. IaC makes the *desired* infrastructure a text file in git.
- Review in a PR, repeat in another account, delete cleanly, and diff what changed.
- Terraform is declarative: you describe the end state; it works out the steps.
- Licence aside (one slide): Terraform moved from MPL 2.0 to the Business Source License in Aug 2023; OpenTofu is a community fork under the Linux Foundation. Commands and HCL are largely the same for what we do. The program uses Terraform; the skill transfers.
Teaching cue: ask "what did you click last Wednesday that you could not now reproduce exactly?"
Check: why is "I built it by hand and it works" weak evidence for a customer handover?

### 3.2 The four words and the three files (about 5 min)
Overview: provider (plugin that talks to an API), resource (one managed object), `data` (read only), variable/output (later).
- Layout: `main.tf`, `.terraform/` (plugins, do not commit), `.terraform.lock.hcl` (commit), `terraform.tfstate` (never commit).
- A provider is versioned; the lock file pins it.
Teaching cue: live-type a 10-line config with one resource; show the files appearing after each command.
Check: which of the three files do you commit, and which do you never commit?

### 3.3 The loop: init, plan, apply, destroy (about 8 min)
Overview: `init` prepares the directory, `plan` is a read-only preview, `apply` plans again and asks for approval, `destroy` is `apply -destroy`.
- `plan` makes no changes. `apply` without a saved plan re-plans, so the plan you read can differ slightly from what runs.
- `-auto-approve` removes the safety stop; fine in a lab you own, dangerous in a pipeline without a plan review.
Teaching cue: run it on a harmless local resource first (no cloud cost), then show the AWS version. Have the plan already read before typing `yes`.
Check: you changed nothing in the config; what does `plan` print?

### 3.4 Reading a plan (about 7 min)
Overview: symbols `+`, `-`, `~`, `-/+`; the last line counts add/change/destroy; `(known after apply)` means the cloud decides.
- `-/+` (replace) is the dangerous one: a bucket or database replaced is data gone. Look for `# forces replacement`.
- Plans are the unit of review. A teammate reviewing a PR reads the plan, not just the HCL.
Teaching cue: show a plan with one update-in-place and one replace; have pairs predict the summary line first.
Check: which symbol makes you stop and ask "what is stored in this?"

### 3.5 State: the memory (about 8 min)
Overview: State maps each resource block to a real object ID. Without it Terraform cannot know what it owns, so it would try to create everything again.
- Default is a local file `terraform.tfstate`. It can contain secrets, so it is treated as sensitive.
- Never hand-edit it; use `terraform state list` / `show` to look.
- Remote state and locking are Week 3. Today: be able to say where state is and why a team cannot share a laptop file.
Teaching cue: delete the state file in a throwaway directory and run `plan`; learners predict "1 to add", then see the orphaned real object issue (explain, do not leave real cloud objects behind).
Check: what happens if two people run `apply` from two laptops, each with its own state file?

### 3.6 Idempotence and drift (about 6 min)
Overview: Same config plus same real world gives "No changes". When the real world moves (someone edited in the console) the plan shows a diff: that is drift.
- A second `apply` showing no changes is the pass test in the lab.
- Fix drift by changing the config to match, or by applying to put reality back. Pick on purpose, record why.
Teaching cue: change a tag by hand in the console (sandbox) or edit a local file; run `plan` and read the difference.
Check: someone fixed a prod setting in the console at 02:00. What does the next `plan` show and what do you do?

### 3.7 Destroy discipline and cost (about 5 min)
Overview: `destroy` removes everything in state. In a shared sandbox it is how you stop paying.
- Run `terraform plan -destroy` first and read the list.
- After destroy, `terraform state list` is empty; verify in the console or CLI that nothing was left outside state.
- Tag everything so the nightly sandbox clean-up can find strays.
Teaching cue: remind them of the layered cost controls (plan foundation §9.2). Today's bucket and role are free; tomorrow's ALB is not.
Check: how do you prove "destroy left no resources"?

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L10` Terraform first steps (D2) | 2 | Terraform for an S3 bucket + role | Second `apply` reports no changes; `destroy` leaves no resources; state location explained |

Do not show the lab's exact configuration. The learner file uses a different bucket and a different role purpose.

## 5. Common misconceptions and stall points
- "`plan` changes things." It does not. Say it, then show an empty directory listing of the cloud.
- "State is a cache I can delete." Deleting it makes Terraform forget what it owns.
- "`apply` is idempotent, so it is safe to run anywhere." Only if the config is right and the plan is read.
- Provider auth: learners reuse their AWS profile from Week 1. No long-lived keys (OIDC arrives Wednesday in W02-T06 for CI). Credentials failing is the commonest stall; use the 0/10/25/40 ladder.
- S3 bucket names are global; collisions look like a Terraform bug. Suggest an account-ID or initials suffix.
- Provider docs now mark several inline `aws_s3_bucket` arguments (`acl`, `versioning`, `server_side_encryption_configuration`) as deprecated in favour of separate resources. Learners copying old blog posts will hit this. Point them to the provider docs.
- Plan stall list item 2 (week 2) is about OIDC; none for Terraform. Add "provider credentials" to the enumerated stall log.

## 6. Checks for understanding
1. *What does `terraform init` download and where does it put it?* Provider plugins (and modules) into `.terraform/`, and it writes `.terraform.lock.hcl`.
2. *A plan says `-/+`. What does that mean and why care?* Destroy then create (replace); data in the object is lost.
3. *Why is the state file sensitive?* It records attribute values that may include secrets, and it is the map to what exists.
4. *What proves idempotence?* A second `apply` with no config change reports "No changes" and 0 added/changed/destroyed.
5. *Give one cause of drift.* A manual console edit, another tool, or an automated process changing a resource.
6. *Terraform vs OpenTofu in one sentence?* Terraform is under HashiCorp's BSL; OpenTofu is a Linux Foundation fork; same ideas, separate registries and release lines.

## 7. Facilitation notes
- Pairing: keep Wednesday's trios; one types, one reads the plan aloud, one watches the clock. Rotate at `destroy`.
- Escalation ladder 0/10/25/40: 0 re-read the error and the plan; 10 ask the trio; 25 ask the floating instructor with the command and output pasted; 40 instructor sits with the trio.
- Pre-stage: Terraform installed and version printed in `make verify`; a working AWS profile for the sandbox; an agreed name suffix scheme; a harmless local-provider demo for the walkthrough so the first `apply` costs nothing.
- Hazards: `terraform destroy` against the wrong directory or profile; learners must run `aws sts get-caller-identity` before `apply` and say the account ID aloud. `-auto-approve` is banned until the learner has read one plan.
- Do not let anyone commit `terraform.tfstate` or `.terraform/`. Check `.gitignore` in the first five minutes (gitleaks from Week 1 will not catch a state file with no recognisable key pattern).
- Time: if the walkthrough overruns, cut 3.7 to a single slide and handle destroy as the lab's last step.

## 8. Sources
Opened and read for this topic:
- https://developer.hashicorp.com/terraform/cli/commands/plan
- https://developer.hashicorp.com/terraform/cli/commands/apply
- https://developer.hashicorp.com/terraform/cli/commands/init
- https://developer.hashicorp.com/terraform/cli/commands/destroy
- https://developer.hashicorp.com/terraform/language/state
- https://developer.hashicorp.com/terraform/language/files/dependency-lock
- https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license (Aug 10, 2023 licence change)
- https://opentofu.org/faq/ (fork, Linux Foundation; the FAQ page did not itself state OpenTofu's licence)
- https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/s3_bucket.html.markdown (deprecated inline arguments)
- Local test: Terraform v1.14.4 on macOS (hashicorp/aws 6.75.0 plan with fake credentials; hashicorp/local apply, no-change apply, destroy prompt).

Not confirmed from an official source [Unverified]: OpenTofu's MPL 2.0 licence and CNCF status (search snippets only); IBM's acquisition of HashiCorp (search snippets only). Keep the licence slide to the verified BSL fact plus "OpenTofu is a community fork".
