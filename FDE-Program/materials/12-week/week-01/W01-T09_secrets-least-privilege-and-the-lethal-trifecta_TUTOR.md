# W01-T09 · Secrets, least privilege and the lethal trifecta — TUTOR GUIDE
> Week 1 · Thu 17:15–17:45 (instruction 0.5 h incl. a 10-min trifecta seed), Fri 12:00–12:30 (lab part 1, 0.5 h) and Fri 16:15–17:15 (lab part 2, 1 h; W1-L8) · 0.5 h instruction / 1.5 h lab · Domain D3 Secure Delivery & Compliance (touches D2) · Block SEC
> Learner companion: W01-T09_secrets-least-privilege-and-the-lethal-trifecta_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- List the common routes by which secrets leak and recognise them in a real repository, image or log.
- Explain how a pre-commit scanner works, why it can be bypassed, and why CI must repeat the scan.
- State the order of operations when a key leaks: rotate first, then assess, tell, clean up, fix the cause.
- Choose between Secrets Manager and Parameter Store at concept level, and read a secret at run time through a role.
- Write or review an IAM policy that grants one action on one secret.
- Name the three legs of the lethal trifecta and say which leg a given system lacks.

## 2. Place in the program
- **Prerequisites:** W01-T02 (git, hooks), W01-T06 (roles, policies, explicit deny), W01-T07 (an LLM key in the environment; the P1-M1 endpoint), W01-T08 (secrets baked into images).
- **Later topics:** Week 2 W02-T06/T07 (OIDC to AWS with no long-lived keys, secret scan as a CI gate), Week 3 W03-T05 (least privilege in practice), the AI block (prompt injection, tools, MCP, agent least privilege; the trifecta is revisited and audited). Principle P15: security is a thread, not a lecture. This is the first appearance of AI security in the program.
- **Kestrel Freight:** the week-1 ship holds an LLM key and reads text from outside the company. Use it as the running example for both the secrets audit and the trifecta audit.
- **Timing is tight:** the instruction slot is 30 minutes at the end of a long day. Cap the trifecta at about 10 minutes. Do not teach prompt-injection defences; plant the idea and the question.

## 3. Teaching outline (30 min instruction)

### 3.1 How secrets leak (6 min)
Overview: eight routes: commits, history and forks, logs, images, environment dumps, chat/tickets/screenshots, CI output, shell history. Almost always an honest mistake.
- A secret cannot be un-leaked; it can only be made useless.
- Teaching cue: show a toy repo history (fake key `KEYEXAMPLE-0000`) where the key is removed in the next commit; run `git log -p` and let learners find it. Show `docker history` on an image with `ENV` set (callback to W01-T08).
- Check: why is "I deleted it in the next commit" not a fix?

### 3.2 Pre-commit scanning with gitleaks (6 min)
Overview: a scanner matches patterns and entropy; a hook blocks the commit; false positives and negatives exist; `SKIP=gitleaks` bypasses, so CI must repeat the scan. Push protection on GitHub is a complement.
- `.pre-commit-config.yaml` with the gitleaks repo and hook id; `pre-commit install`; exit code 1 on findings.
- README status: feature complete, security patches only, author moving to a successor; the concepts carry over.
- Teaching cue: live demo: try to commit a planted fake key and watch it fail (needs `pre-commit` and gitleaks installed locally; pre-stage). Then show the same finding from `gitleaks git` on history.
- Check: what stops a determined or tired person from skipping the hook?

### 3.3 When a key leaks: rotate first (4 min)
Overview: revoke or rotate at the provider before anything else. History rewriting is hygiene, not protection (GitHub's docs warn of recontamination and forks). Blameless language.
- The seven-step list in the learner chapter: rotate, redeploy, assess (provider logs, CloudTrail for AWS keys), tell, clean, fix the cause, write it down.
- Teaching cue: ask a learner to say the "I have rotated the key..." sentence aloud.
- Check: what is step 1?

### 3.4 Secrets Manager vs Parameter Store; scoped roles (4 min)
Overview: credentials go to Secrets Manager (rotation, purpose-built); plain configuration goes to Parameter Store (`SecureString` exists; AWS recommends Secrets Manager for credentials). Programs read at run time through their role; the role may read one secret.
- Policy shape: `GetSecretValue` on one secret ARN (six-`?` wildcard for the random suffix); `kms:Decrypt` only if a customer managed key is used.
- Best secret is no secret: a role instead of an access key.
- Teaching cue: show the one-statement policy next to `secretsmanager:*` on `*` and ask which one you would put on a customer.
- Check: why not `name-*`?

### 3.5 The lethal trifecta seed (10 min)
Overview: Simon Willison's term (16 June 2025): private data + untrusted content + external communication in one agent. Break any one leg. Filters are not enough (his "95% is a failing grade" point).
- Three questions to ask of any LLM system.
- Map it to the Kestrel ship: untrusted content yes (notes), private data and external communication limited. Then add a "helpful" extension (look up the database and email the customer) and watch all three legs appear.
- Instructor note: do not oversell. The point is a design habit, not a solved problem; later weeks do audits and labs.
- Teaching cue: three-column board; learners place an "email triage assistant" and a "web page summariser" on it.
- Check: if you must keep all three capabilities, what can you gate?

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L8` Secrets and least privilege (D3) | 1.5 (Fri 12:00–12:30 and 16:15–17:15) | Pre-commit secret scan + secret moved to Secrets Manager/SSM + scoped role | gitleaks blocks a planted key; app reads the secret at runtime; IAM policy simulator proves the role can read only that secret. Flag: FAULT SEC-SECRETS (seeded). |

Instructor only: the SEC-SECRETS fault details are in the assessment pack, not in these materials. Use the ladder; do not hint beyond it.
Also relevant to P1-M1 acceptance: "zero secrets in repo (gitleaks clean)" applies to Thursday's ship.

## 5. Common misconceptions and stall points
- "Private repo, so it's safe." Say: repos get shared, forked and leaked; the secret outlives the repo.
- "Removing the line fixes it." History, clones, forks. Rotate.
- "My .gitignore covers it." Only if the file is ignored before the first commit and nobody pastes it elsewhere.
- "The hook is enforcement." It can be skipped; CI is the control.
- "Parameter Store and Secrets Manager are the same." Overlapping; different design intent (rotation, cost model).
- "A prompt saying 'never reveal secrets' is a control." No; keep the secret out of reach.
- "The trifecta is about big agents." It applies to any LLM with data, untrusted input and an outbound channel.
- Plan stall point 3 (key limits or quota) can interact with leak handling: if a trio hits quota, check they did not paste a shared key into a file to work around it.

## 6. Checks for understanding
1. Why is a deleted-in-next-commit secret still exposed? *History, clones and forks keep it.*
2. First step after a leak? *Rotate or revoke at the provider.*
3. Why add a CI scan if you have a hook? *Hooks can be skipped; CI cannot be skipped by one person.*
4. Secrets Manager or Parameter Store for an API key? *Secrets Manager (AWS's documented recommendation); `SecureString` is a lower-cost compromise with trade-offs.*
5. Name the three legs. *Private data, untrusted content, external communication.*
6. Break one leg for an email assistant. *Human approves sends; restrict senders; remove send; scope data.*

## 7. Facilitation notes
- **Pairing:** lab in pairs or trios; driver/navigator swap every 20–30 minutes. Part 1 on Friday midday is short (30 min): aim for the scanner working; part 2 in the afternoon does the secret store and policy test.
- **Ladder:** 0–10 min stuck, you do nothing; 10–25 ask a question; 25–40 hint; 40+ direct help. Log hints and the stall point.
- **Hazards:** a real key appearing on a projector or in chat: stop, rotate on the spot, treat it as a teachable moment, blameless. Use fake keys in all demos (`KEYEXAMPLE-...`).
- **Cost and safety:** Secrets Manager is billed per secret per month and per call, so ask learners to delete lab secrets at the end (deletion has a recovery window; check the console for the default [Unverified]). Sandbox accounts only; no long-lived keys.
- **Pre-stage:** `pre-commit` and gitleaks installed (or the Docker hook id); a throwaway repo with a planted fake key; a prepared one-slide trifecta board; the policy simulator reachable from learners' SSO role.
- **Tone:** blameless. Mistakes with secrets are normal; hiding them is the failure.
- **Hours:** the plan puts SEC at 2 h this week: 0.5 h instruction, 1.5 h lab. Keep to it.

## 8. Sources
Opened 2026-12-07:
- https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/
- https://github.com/gitleaks/gitleaks (README also fetched raw to confirm the pre-commit steps)
- https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
- https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection
- https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html, .../auth-and-access_iam-policies.html, .../retrieving-secrets_lambda.html
- https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- https://docs.docker.com/build/building/secrets/
- [Unverified] `gitleaks git --staged` / `--pre-commit` flags were not confirmed in the README and are not taught. [Unverified] The default Secrets Manager deletion recovery window. [Unverified] The exact output format of a gitleaks finding (the learner chapter flags its sample as illustrative). Gitleaks and pre-commit were not installed on the authoring machine, so nothing in the scanning flow was run.
