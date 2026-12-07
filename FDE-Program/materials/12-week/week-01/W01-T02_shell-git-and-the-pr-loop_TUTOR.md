# W01-T02 · Shell, git and the PR loop — TUTOR GUIDE
> Week 1 · Mon 15:45–17:45 (part 1) and Tue 13:45–15:45 (part 2, review a partner's PR) · 0 h instruction slot / 4 h lab (the plan has no separate instruction row, so run a 15–20 min briefing at the start of each lab slot) · Domain D1 (software) · Block SWF · Lab W1-L1
> Learner companion: W01-T02_shell-git-and-the-pr-loop_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Explain commits, branches and `HEAD`, and read `git log --oneline --graph --all`.
- Choose between merge and rebase and state when rebase is safe.
- Open a small, reviewable PR with a useful description, and give and answer review comments kindly.
- Explain what a protected `main` does and why force-push to `main` is not allowed.
- Recover from common git mishaps using the panic card (reflog, abort, restore, revert).

## 2. Place in the program
- **Prerequisite:** W01-T01 (norms, ladder, template for help requests); Monday's toolchain lab (git, GitHub access, `make verify`).
- **Later topics depend on it:** every later PR (P1-M1 on Thursday is shipped through this loop); W01-T04 and W01-T05 (tests in the same PR as the change; failing test first); Week 2 branch protection and required checks in CI (W02-T07); Week 3 Terraform plan in CI on PRs.
- **Kestrel link:** the intake scripts live in a repo that non-engineers also touch; the loop is what stops a Friday "quick fix" from making the Monday KPI wrong. Use this as the opening story.

## 3. Teaching outline

### 3.1 Shell habits that prevent mistakes (about 10 min)
**Overview.** Not a shell course: six habits only. Quoting, exit codes, pipes and `pipefail`, look before you leap, small tools chained, `make verify`.
- Quote variables; an unexpected name in an error often means a quoting bug.
- Exit codes drive `if`, `&&` and `make`; pipelines hide earlier failures unless `pipefail` is on.
- **Cue:** live demo of `ls $f` versus `ls "$f"` with a file name containing a space.
- **Check:** "A script ends silently. What do you check first?" (the exit code).

### 3.2 The git model (about 20 min)
**Overview.** Commits as snapshots with parent pointers; a branch is a movable label; `HEAD` is where you are; working tree, index, repository.
- Draw the DAG on a whiteboard; add a branch; move it with a commit.
- Detached HEAD: what it is, how to fix with `git switch -c`.
- **Cue:** build the A-B-C-D-E graph live, run `git log --oneline --graph --all`, ask learners to predict the picture first.
- **Check:** "What is a branch, physically?" (a name pointing at a commit).

### 3.3 Merge versus rebase (about 20 min)
**Overview.** Same inputs, different history. Merge keeps the true shape and adds a merge commit; rebase replays commits and makes new IDs.
- The one rule: do not rebase commits others have based work on. `--force-with-lease` for your own PR branch; never force-push `main`.
- Conflicts: markers, which side is which, rerun checks, `--continue` or `--abort`.
- **Cue:** two terminals side by side, one merge, one rebase, from the same starting repo; show IDs changing and `ORIG_HEAD`/reflog finding the old commits.
- **Check:** "After a rebase, why do C and D have new IDs?" (parents changed).
- **Plan stall point 2:** rebase versus merge confusion. Hand out the one-page git panic card (learner file section 6) at this point.

### 3.4 The PR loop and protected main (about 15 min)
**Overview.** Branch, small change with tests, `make verify`, push, PR, checks, review, resolve, merge.
- What a protected branch enforces: required review, required status checks, conversation resolution, restricted force-push and deletion. UI labels change; check the current page.
- Why `make verify` runs locally first.
- **Cue:** walk through the repository's actual branch protection settings page.
- **Check:** "Which two settings together stop an unreviewed, unchecked change reaching `main`?"

### 3.5 Making a PR reviewable (about 15 min, Monday)
**Overview.** Small, single-purpose, tests included, description that says why, self-review, green before review.
- Google's guidance: one self-contained change; about 100 lines reasonable, about 1,000 too large; reviewer decides.
- **Cue:** show a bad PR (400 lines, title "fix stuff") and ask the room what they would need before they could review it.
- **Check:** "Name three things you do before requesting review."

### 3.6 Reviewing a partner's PR (about 20 min, Tuesday)
**Overview.** Review is taught: behaviour, tests, edge cases, risk, then style. Comment on the code, not the person; say why; mark optional points `Nit:`; note what is good.
- Google's standard: approve when the change definitely improves code health, even if not perfect.
- GitHub's three decisions: Comment, Approve, Request changes. The author answers every comment, then resolves.
- Norms from W01-T01: no feigned surprise, no well-actuallys, blameless.
- **Cue:** model one good and one bad comment on a projected diff; learners rewrite the bad one.
- **Check:** "Rewrite 'why would you do it like that?' as a useful review comment."

### 3.7 The git panic card (about 10 min)
**Overview.** Reflog (find lost commits), `rebase --abort` and `merge --abort`, `restore` (and its no-undo caveat), `revert` for pushed commits, safety branch before risky steps.
- Order of response: `git status`, read, then act.
- Secret pushed: stop, tell an instructor, rotate first (links to Thursday's secrets lesson).
- **Cue:** break the demo repo live with `reset --hard`, then recover with `reflog`.
- **Check:** "A commit is already merged to `main` and is wrong. Revert or reset? Why?"

## 4. Labs and project work linked to this topic
| ID | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L1` Shell, git and the PR loop | 4 (Mon 15:45–17:45 and Tue 13:45–15:45) | Repo with 3 PRs opened, reviewed by a trio partner, merged | All 3 PRs merged only after a review comment is resolved; no force-push to main; `make verify` green on a clean clone |

Week 1 exit checklist: "Every learner has merged >= 3 reviewed PRs and passes `make verify` on a clean clone". Track per learner, not per trio.

## 5. Common misconceptions and stall points
- "Rebase and merge give the same result." Same files, different history and IDs.
- "`git pull` is just download." It is fetch plus an integrate step; use `fetch` first and look.
- "Resolving the conversation means I fixed it." It means answered; the reviewer should be able to see why.
- "`reset --hard` is undoable." Commits yes (reflog), uncommitted edits no.
- "A conflict marker is the answer." It is a prompt; run the tests after resolving.
- **Plan stall point 2:** rebase versus merge confusion in the PR loop. Log as an enumerated stall value; hand out the panic card early.
- Review stalls: partners who approve without comment. Prompt: "What is the riskiest line, and how do you know it works?"

## 6. Checks for understanding
1. *What is a branch?* A name that points at a commit and moves as you commit.
2. *When is rebase safe?* On your own unshared commits; never on a branch others have built on; never on `main`.
3. *Safe force-push?* `git push --force-with-lease`, only for your own PR branch.
4. *What makes a PR reviewable?* Small, one purpose, tests included, a why, self-reviewed, checks green.
5. *Revert or reset for a merged bad commit?* Revert: adds an inverse commit and leaves shared history intact.
6. *You lost commits after a rebase.* `git reflog` (or `ORIG_HEAD`), then reset to the old ID; use a safety branch next time.

## 7. Facilitation notes
- **Mechanics:** trios (random on Monday). Driver/navigator swap every 20 to 30 minutes. Tuesday part 2: each learner reviews a partner's PR; rotate who reviews whom so nobody only reviews a friend.
- **Ladder:** apply 0/10/25/40. For git tangles, the first question you ask is "what does `git status` say?", then "show me `git log --oneline --graph --all`".
- **Pre-stage:** a throwaway repo for the demos; the one-page panic card printed; branch protection on the lab repo (required review, required status check, conversation resolution, no force-push to `main`); `make verify` passing on a clean clone in the starter repo; a deliberately conflict-prone file for the demo.
- **Hazards:** `git add .` committing secrets or `.env`; learners force-pushing `main` (protection should block it; if it does not, fix the settings before the lab). A merge-method setting (merge, squash, rebase) may be limited by repo settings; choose a convention and announce it. [Unverified: not checked against GitHub's merge-method docs.]
- **Cost and safety:** none. No AWS in this topic.
- **No-leak:** the lab says what a PR must achieve; do not hand out a list of "the three PRs". Learners choose small real changes in their repo.
- **Review quality:** read at least one review per learner; give feedback on the *comments* as a skill, using the Week 1 norms.

## 8. Sources
- Git docs: https://git-scm.com/docs/git-restore , https://git-scm.com/docs/git-reflog , https://git-scm.com/docs/git-rebase , https://git-scm.com/docs/git-revert , https://git-scm.com/docs/git-push (all opened)
- GitHub Docs: protected branches https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches ; PR reviews https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews ; rebase https://docs.github.com/en/get-started/using-git/about-git-rebase (all opened)
- Google Engineering Practices: https://google.github.io/eng-practices/review/reviewer/standard.html , https://google.github.io/eng-practices/review/developer/small-cls.html (opened)
- MIT Missing Semester 2026: https://missing.csail.mit.edu/ (opened)
- Commands in the learner file were run locally with git 2.50.1 in a temp directory.
- [Unverified] `git switch` first release version; GitHub merge-method and rulesets documentation; Bash `set -e` exceptions.
