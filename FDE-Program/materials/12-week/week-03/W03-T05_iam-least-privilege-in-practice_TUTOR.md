# W03-T05 · IAM least privilege in practice — TUTOR GUIDE
> Week 3 · Tue 16:45–17:45 · 1 h total (0 h separate instruction / 1 h lab; plan lists this slot as a single LAB block) · Domain D3 (Security) · Block SEC
> Learner companion: W03-T05_iam-least-privilege-in-practice_LEARNER.md

## 1. Outcomes (by the end a learner can…)

- Read a policy statement and explain in one plain sentence who can do what to which resource, and under what condition.
- State the evaluation rule (default implicit deny; an explicit deny beats any allow) and predict `allowed` / `explicitDeny` / `implicitDeny` for simple cases.
- Run the IAM policy simulator (console or CLI) with a "must still work" list and a "must now fail" list, supplying context keys when a `Condition` needs them.
- Use IAM Access Analyzer for external access findings and policy validation, and know what policy generation can and cannot see.
- Shrink an over-broad policy by evidence (last-accessed, CloudTrail or generated policy, code reading) and record why each permission stays.

## 2. Place in the program

- **Builds on:** Week 1 IAM basics (W01-T06) and secrets habits (W01-T09); Week 2 roles, instance profiles and STS (W02-T05) and OIDC federation (W02-T06); ECS task roles taught earlier the same day (W03-T04).
- **Feeds:** `W3-L6` (the whole stack in Terraform needs roles that are already narrow), W03-T07 (the OIDC deploy role is the highest-value role to scope), W03-T08 (Lambda execution roles and `iam:PassRole`), and later security work in the capstone phase.
- **Kestrel link:** the Kestrel exception tracker runs as an ECS task role and deploys through a CI role. Both must be explainable to the IT lead in two sentences. The "what can an attacker do if this container is compromised?" question is the customer-facing form of this topic.
- **Timing warning:** the plan gives this topic only one lab hour and no separate instruction block. Either assign the learner chapter as pre-reading (Tue morning, 30 min) or run a 15-minute mini-lecture at the start of the hour and cut the lab time accordingly. The plan's stall list item 3 says to give two worked simulator examples; the chapter contains them.

## 3. Teaching outline

### 3.1 Reading a policy (about 8 min)
**Overview.** Every statement has Effect, Action, Resource and optionally Condition. Learners must be able to translate JSON to a sentence before they touch a simulator.
**Key points**
- S3 bucket ARN vs object ARN (`bucket` vs `bucket/*`); list vs get.
- `Version` is a language version, always `2012-10-17`.
- Wildcards are bets on future actions; `Allow` + `NotAction` is a red flag.
**Teaching cue.** Put a 6-line policy on screen; ask a learner to say it aloud as one sentence. Use the policy in the chapter (reports bucket, `exports/*`).
**Check.** "Why would `s3:GetObject` on the bucket ARN give no access?"

### 3.2 Evaluation logic (about 10 min)
**Overview.** Default is implicit deny; an explicit deny overrides everything; policy types are gates that must all pass.
**Key points**
- Three words: implicit deny, explicit allow, explicit deny.
- Identity policy plus resource policy plus boundary plus SCP plus session policy: draw as stacked gates.
- Deny is a scalpel and a guardrail, not a substitute for shrinking an allow.
**Teaching cue.** Draw the gate diagram; then run the toy evaluator from the chapter (two policies, three requests). Say clearly the toy ignores conditions, boundaries and SCPs, so it is for intuition only.
**Check.** "Role has `Allow s3:*` on `*` and a `Deny s3:DeleteBucket`. Can it delete a bucket?" (No.)

### 3.3 Boundaries and SCPs at concept level (about 5 min)
**Overview.** Both are ceilings that cannot grant. Effective permissions are the intersection.
**Key points**
- Boundary applies to one user or role; SCP applies to accounts or OUs in an organisation.
- Practical effect for an FDE: an "AccessDenied despite an allow" may be an SCP; ask the platform owner.
- The lab account probably has no SCPs to edit; do not go further than concept.
**Teaching cue.** Two overlapping circles on the board with three actions in each.
**Check.** "Boundary allows `s3:*`; identity policy allows `dynamodb:*`. What is effective?" (Nothing.)

### 3.4 The policy simulator (about 12 min, includes the two worked examples)
**Overview.** Test before and after with two lists: must still work, must now fail. Supply context keys.
**Key points**
- Console modes: Principal and Custom. CLI: `simulate-custom-policy` and `simulate-principal-policy`.
- Read `EvalDecision`, matched statements and `MissingContextValues`.
- Limits: no real service call, context you must supply, differences from live behaviour, no RCP support.
**Teaching cue.** Live demo in the console if an account is available; otherwise walk through the chapter's CLI examples on screen. Show a "denied" result that is really a missing context value.
**Check.** "You get a denial and `aws:RequestedRegion` is listed as missing. What do you do?"

### 3.5 Access Analyzer (about 10 min)
**Overview.** Four capabilities matter here. Know which are free and which bill.
**Key points**
- External access analyzer: zone of trust, findings, per-Region, rescan; review each finding, archive only with a reason.
- Policy validation: ERROR / SECURITY_WARNING / WARNING / SUGGESTION.
- Policy generation: needs a CloudTrail trail and a service role; up to 90 days; does not see S3 data events; does not include `iam:PassRole`.
- Unused access analyzer, custom policy checks and internal access analyzer are billed; do not enable without budget approval.
**Teaching cue.** Show the pricing page and read the free and paid lines aloud; stress that prices change and learners must re-check.
**Check.** "Which Access Analyzer features should you not switch on in the lab account, and why?"

### 3.6 The shrink method and over-broad patterns (about 10 min)
**Overview.** Eight steps: inventory, evidence, draft, validate, simulate, roll out, watch, record. Then the pattern checklist.
**Key points**
- Evidence beats guessing: last-accessed, CloudTrail or generated policy, and reading the code.
- Attach new beside old, test, then detach old; keep the old document.
- Patterns: `*` actions, `*` resources, `service:*`, `iam:PassRole` on `*`, `iam:*`, `NotAction`, `GetSecretValue` on `*`.
- Not every star is bad: `bucket/daily/*` is good; `Describe*` actions legitimately need `Resource: "*"`.
**Teaching cue.** Walk through worked example A (`s3:*` export job) from the chapter on screen, then ask learners to propose the "must now fail" list for example C (PassRole) before showing it.
**Check.** "Why is `iam:PassRole` on `*` an escalation path?"

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (copied from the plan) |
|---|---|---|---|
| `W3-L5` IAM least privilege: policy simulator and Access Analyzer (FAULT: SEC-RBAC, seeded) | 1 | Tightened IAM policies for the stack | Access Analyzer shows no unintended external access; 3 over-broad policies reduced with simulator evidence |

Plan guidance: three over-broad policies are given; learners cut each with simulator evidence. The learner chapter deliberately uses different examples (export job, support user, Lambda deploy role). **Instructor only:** do not show the seeded policies before the lab; if a learner asks for the answer, point to the method steps and the two-list technique.

## 5. Common misconceptions and stall points

- **Simulator syntax (plan stall point 3).** Learners forget `--action-names` takes no wildcards, forget context entries, or paste a policy with the wrong JSON quoting. Say: use `file://` for the policy, test one action first, read `MissingContextValues`.
- **"Green in the simulator means it works."** It checks authorization only. Say: it can differ from live for VPC endpoint policies, SCPs and resource policies; test the real workload too.
- **"Generated policy is the answer."** It misses S3 data events and `PassRole`, includes denied calls, uses placeholders. Say: it is evidence to start from, you still review every line.
- **"Add a Deny to fix it."** Fragile. Say: shrink the allow; keep deny for absolute guardrails.
- **"A boundary gives permissions."** It only caps.
- **Bucket vs object ARN confusion.** Have the learner re-read the two ARNs and the two actions.
- **Removing permissions and walking away.** Some jobs are monthly. Ask: "what is your watch plan?"

## 6. Checks for understanding

1. Implicit vs explicit deny? *Implicit: nothing allowed it. Explicit: a Deny matched and wins over any allow.*
2. Identity policy allows `s3:*` and `dynamodb:*`; boundary allows `s3:*` and `ec2:*`. Effective? *Only `s3:*`.*
3. Name two blind spots of CloudTrail-based policy generation. *S3 data events, `iam:PassRole`, activity outside the window.*
4. Which Access Analyzer capabilities are billed? *Unused access, custom policy checks, internal access (per the pricing page; re-check).*
5. You must shrink `ec2:*` on `*` for a script that stops two instances. What do you write? *Start and Stop on the two instance ARNs, `DescribeInstances` on `*`.*
6. What belongs on the "must now fail" list for an export job that only writes to one prefix? *Get/Delete on S3, other buckets, IAM actions, queue purge.*

## 7. Facilitation notes

- **Format.** Pairs, one driver and one navigator; swap after the first policy. Learners record simulator inputs and outputs in a file in their repo for the pass evidence.
- **Escalation ladder.** 0 min: re-read the statement aloud as a sentence. 10 min: ask a neighbour, then test one action alone. 25 min: floating instructor checks JSON and context keys. 40 min: instructor works one policy with the learner using the two-list method, then the learner repeats on the next.
- **Pre-stage.** A CloudTrail trail must exist if you want policy generation to work; Access Analyzer external access analyzer created in the lab Region; the service role for generation created by an administrator (first-time setup needs it). Confirm the lab Region matches the analyzer Region (external access analysis covers only the Region where it is enabled).
- **Cost and safety.** External access analysis, validation and generation have no extra charge per the pricing page (S3 request charges apply to reading CloudTrail logs). Do not enable unused access or internal access analyzers. No long-lived keys; use the course SSO or role credentials.
- **Time pressure.** One hour is short. If more than 40% of the cohort stalls at the same step, log it as a curriculum defect per the plan and use Friday consolidation.
- **Tone.** Blameless: broad policies are normal at the start of a project; the skill is shrinking them safely.

## 8. Sources

Opened while writing (URLs actually fetched):
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html
- https://docs.aws.amazon.com/cli/latest/reference/iam/simulate-custom-policy.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html
- https://aws.amazon.com/iam/access-analyzer/pricing/
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html
- https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/validate-policy.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html

[Unverified]: the exact option names of `aws iam simulate-principal-policy` (only `simulate-custom-policy` was opened); that SCPs do not restrict the management account; the Service Authorization Reference page was not opened.
`tested locally`: the toy evaluator (Python 3.10, standard library).
