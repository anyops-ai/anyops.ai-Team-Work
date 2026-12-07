# The shell, git and the pull-request loop

> Week 1 · Topic W01-T02 · Read before Monday 15:45 (sections 1 to 4) and before Tuesday 13:45 (sections 5 to 8) · About 60 min to read

## What you will learn

- A handful of shell habits that stop small mistakes: quoting, exit codes, pipes, and why `make verify` exists.
- A correct mental model of git: commits are snapshots, branches are movable labels, and `HEAD` is "where you are".
- The difference between merge and rebase, with pictures, and the one rule that keeps rebase safe.
- How a pull request (PR) works, what makes one easy to review, and how to review a partner's PR kindly and usefully.
- What branch protection on `main` does, and why force-pushing to `main` is not allowed.
- A one-page "git panic card" for the moments when something has gone wrong.

## Why this matters for a Forward Deployed Engineer

At Kestrel Freight the intake scripts that clean the delivery-exception spreadsheet live in a repository that two depot supervisors and an analyst also touch. One Friday an analyst "fixed" a script directly on `main`, a supervisor pulled it on Monday, and the Monday on-time KPI was wrong for a second week. Nobody was careless. There was simply no review step, and no automatic check that ran before the change landed. As an FDE you will be the person who sets up the loop that prevents that: a branch, a small change, a check that runs by itself, a second pair of eyes, and a record of why. You will also be the person who has to un-break things calmly when the loop was skipped, so you need to be fluent with git's recovery tools. This chapter covers both.

## Before you start

- You know basic git (clone, add, commit, push) and can use a terminal. If not, skim the MIT Missing Semester lectures "Course Overview + Introduction to the Shell" and "Version Control and Git" first (links at the end).
- You have done Monday's onboarding lab (see W01-T01), so git, GitHub access and the starter repository's `make verify` work on your laptop.
- Snippets labelled **tested locally** were run with git 2.50.1 and bash. Output in your terminal may differ slightly with other versions.

---

## 1. Shell habits that prevent mistakes

You do not need a long list of tricks. These six habits catch most errors.

### 1.1 Quote your variables and paths

The shell splits unquoted text on spaces. A file name with a space becomes two arguments.

```bash
f="my file.txt"; touch "$f"
ls $f        # wrong: ls sees two names, "my" and "file.txt"
ls "$f"      # right
```

Tested locally. Output of the first `ls`: `ls: file.txt: No such file or directory` and `ls: my: No such file or directory`. The second prints `my file.txt`.

**Notice:** the error mentions names you never typed. When an error names something unexpected, suspect quoting.

### 1.2 Every command returns an exit code

A command ends with a number. `0` means success; anything else means failure. The shell stores it in `$?`.

```bash
grep -q needle /dev/null; echo "exit: $?"          # 1  (no match)
echo hello | grep -q hello; echo "exit: $?"        # 0  (match)
```

Tested locally. `if`, `&&`, `||` and `make` all branch on this number. When a script "does nothing and says nothing", check the exit code.

### 1.3 Pipes pass text; `pipefail` passes failure

`a | b` sends the output of `a` into `b`. By default the exit code of the whole pipeline is only that of the *last* command, so a failure earlier is hidden.

```bash
false | true; echo $?        # 0 : the failure of `false` is lost
set -o pipefail
false | true; echo $?        # 1 : now the pipeline fails
```

Tested locally. In scripts, many people start with `set -euo pipefail` (exit on error, error on unset variable, fail pipelines). It helps, but read the Bash manual before relying on `-e`; it has surprising exceptions. [Unverified: this chapter did not fetch the Bash manual's exact list of `-e` exceptions.]

### 1.4 Look before you leap

- `pwd` shows where you are. `ls -la` shows hidden files and permissions.
- `git status` before every `git` command that changes something.
- Use `echo` or `--dry-run` first when a command deletes or moves many files: `echo rm *.log` shows what would be removed.
- Use `command --help` and `man command` before you search the web.

### 1.5 Small tools, chained

```bash
sort list.txt | uniq -c | sort -rn    # count duplicate lines, most frequent first
```

Tested locally with the lines `b a b`: output `2 b` then `1 a`. Learn `grep`, `sort`, `uniq`, `head`, `tail`, `wc`, `cut` and `find`; they pay off for the rest of your career.

### 1.6 One command to check everything: `make verify`

The starter repository has a `Makefile` target called `verify`. A **Makefile** is a file that names tasks (`verify`, `test`, `lint`) and the commands that run them. The point of `make verify` is that **one command, the same on every machine, answers "is my change ready?"**. In this program it runs the checks the PR must pass, and later weeks add more checks to CI (continuous integration, a server that runs the same checks on every PR). The habit to build: run `make verify` before you push, so the first time a check fails is on your laptop, not in front of your reviewer.

---

## 2. The git model in ten minutes

Git stores **snapshots**, not differences. Each **commit** is a full snapshot of your files, plus a message, an author, a time, and a pointer to its parent commit (or parents, if it is a merge). Commits form a chain, or more exactly a **directed acyclic graph** (DAG): arrows point from a commit to its parents, and there are no loops.

```text
A <- B <- C <- D
```

Here `D` is the newest commit; its parent is `C`.

### 2.1 Three places your files live

```text
 working tree           index (staging area)        repository
 (files on disk)  --->  (what the next commit   --->  (commits)
   git add               will contain)   git commit
```

- **Working tree:** the files you edit.
- **Index** (also called the staging area): the exact set of changes the next commit will contain.
- **Repository:** the saved commits.

`git status` shows differences between those three places. Real output (tested locally):

```text
On branch feature
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   f.txt

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	new.txt
```

**Notice:** git tells you the next command to run, including `git restore` to throw away a change. Read the hints; they save a web search.

### 2.2 Branches and HEAD

A **branch** is just a name that points at a commit. It moves forward when you commit on it. `HEAD` is the name for "where you are now": normally it points at a branch, which points at a commit.

```text
          main
            |
A <- B <- C
            |
          HEAD (via main)
```

Create and switch to a new branch, make a commit, and the new branch moves while `main` stays:

```bash
git switch -c feature      # create branch and move to it
# ... edit, then:
git add f.txt
git commit -m "Add the thing"
```

(`git switch` is the newer, clearer command for changing branches; `git checkout` also works but does several jobs. Both worked in git 2.50.1. The `git restore` page lists version 2.23.0 as its first release; `git switch` arrived in the same release, but that was not checked here. [Unverified])

A **detached HEAD** means `HEAD` points straight at a commit instead of a branch (for example after `git checkout HEAD~1`). Commits you make there belong to no branch and can be lost. Fix: `git switch -c rescue` to give the commit a name. Tested locally: `git status` then shows `HEAD detached at e8040a7`, and `git switch -c rescue` attaches a branch.

### 2.3 Good commits

- **One idea per commit.** "Add validation for blank notes" is good; "stuff" is not.
- **Imperative subject, 50 characters or fewer, as a habit:** "Add retry to upload", not "Added" or "Adding". Explain *why* in the body when it is not obvious.
- **Commit tests with the code they test.** Google's engineering practices put it this way: a change that adds or changes logic should include the tests for that behaviour.
- **Never commit secrets** (keys, tokens, passwords). Deleting them in a later commit does not remove them from history. Thursday's secrets lesson covers this.

---

## 3. Working with a remote

A **remote** is another copy of the repository, usually on GitHub, normally named `origin`.

| Command | What it does |
|---|---|
| `git clone URL` | Copies the repository and sets `origin` |
| `git fetch` | Downloads new commits from the remote; changes none of your branches |
| `git pull` | `fetch` followed by merging (or rebasing) the remote branch into yours |
| `git push -u origin feature` | Uploads your branch; `-u` remembers it as the upstream so later `git push` just works |
| `git branch -vv` | Shows each local branch and which remote branch it tracks |

**Fetch first, then look.** `git fetch` is always safe. Then `git log --oneline --graph --all` shows how your branch and `origin/main` relate before you decide to merge or rebase. This one habit prevents most "I pulled and everything changed" surprises.

---

## 4. Merge versus rebase

Both put two lines of work together. They differ in what the history looks like afterwards.

Start: you branched `feature` off `main` at commit B. Meanwhile, someone added commit E to `main`.

```text
A <- B <- E          main
      \
       C <- D        feature
```

(Real output of `git log --oneline --graph --all`, tested locally:)

```text
* b29b22a D: more feature
* d6fad31 C: feature work
| * d022f44 E: main moves on
|/  
* 0d82354 B: second
* 07a1e6c A: first
```

### 4.1 Merge

`git merge main` (while on `feature`) makes a new **merge commit** with two parents. Nothing existing is changed.

```text
A <- B <- E ---------+
      \               \
       C <- D <------- M     feature (M = merge commit)
```

Real output after the merge (tested locally):

```text
*   d646f9d Merge main into feature
|\  
| * d022f44 E: main moves on
* | b29b22a D: more feature
* | d6fad31 C: feature work
|/  
* 0d82354 B: second
* 07a1e6c A: first
```

**Pros:** history is exactly what happened; nothing is rewritten, so it is safe for shared branches. **Cons:** the history has many merge commits and parallel lines.

### 4.2 Rebase

`git rebase main` (while on `feature`) takes your commits C and D, and **replays them on top of E**, creating *new* commits (C' and D' with new IDs).

```text
A <- B <- E <- C' <- D'      feature
```

Real output after the rebase (tested locally; note the changed commit IDs):

```text
* a14ca36 D: more feature
* 7f1a778 C: feature work
* d022f44 E: main moves on
* 0d82354 B: second
* 07a1e6c A: first
```

**Pros:** straight-line history that is easy to read. **Cons:** it rewrites commits. The old C and D still exist for a while (see the reflog in the panic card) but your branch no longer points at them.

### 4.3 The one rule for rebase

> **Do not rebase commits that others have already based work on.**

The git documentation says the same: rebasing a branch that others have based work on forces them to fix their history by hand, and "the real fix... would be to avoid rebasing the upstream in the first place" (https://git-scm.com/docs/git-rebase). GitHub's docs likewise call it bad practice to rebase commits you have already pushed. In practice: rebase your own, unshared feature branch freely; never rebase `main`.

If you rebase a branch that you already pushed to your own PR and nobody else uses it, you will need to push again with a force. The safe form is `--force-with-lease`: it overwrites the remote branch **only if it is still what you expect**, otherwise it fails (https://git-scm.com/docs/git-push). Plain `--force` has no such check. Never force-push to `main`.

### 4.4 Which should you use?

There is no single right answer; teams choose a convention. A sensible default for this program:

- To **update your feature branch** with the latest `main` before opening or finishing a PR: rebase it (`git fetch`, then `git rebase origin/main`) if it is yours alone; merge if others share it.
- To **land** a PR: use the button the team's convention names (merge commit, squash, or rebase-and-merge). Which of these is available depends on repository settings. [Unverified: this chapter did not fetch GitHub's merge-method documentation; check the repository settings.]
- Whichever you choose, **be consistent** and do not mix styles in one PR.

### 4.5 Conflicts

A **conflict** happens when two changes touch the same lines and git cannot decide. Git stops and marks the file (tested locally):

```text
<<<<<<< HEAD
main-side
=======
topic
>>>>>>> topic
```

Between `<<<<<<<` and `=======` is "our" side (what `HEAD` has); between `=======` and `>>>>>>>` is "theirs". Steps:

1. `git status` shows "both modified" files. (`git diff --name-only --diff-filter=U` lists them.)
2. Edit each file to what the result *should* be; delete the three marker lines.
3. Run the tests (or `make verify`). A conflict resolved wrongly compiles fine and fails later.
4. `git add <file>`, then `git rebase --continue` (or, for a merge, `git commit`).

At any point you can stop and go back: `git rebase --abort` or `git merge --abort`. Both return you to where you were before you started (tested locally: after `--abort`, `git status` says "nothing to commit, working tree clean").

---

## 5. Pull requests and a reviewable change

A **pull request** (PR) is a proposal to merge one branch into another, with a place to discuss it and run automatic checks. On GitHub you open a PR from your pushed branch.

### 5.1 The loop

```text
 branch --> small change + tests --> make verify --> push --> open PR
    ^                                                          |
    |                       CI checks run, partner reviews  <--+
    +-- fix comments, push again <-- resolve each conversation
                                    |
                               approve --> merge to main
```

### 5.2 What makes a PR easy to review

Reviewers have little context and little time. You make their job easy, and they give better reviews in return.

- **Small and single-purpose.** Google's engineering practices say a good change is "one self-contained change" that addresses one thing, and that smaller changes get reviewed faster and more thoroughly and are simpler to roll back. They give about 100 lines as usually reasonable and about 1,000 as usually too large, with the reviewer deciding (https://google.github.io/eng-practices/review/developer/small-cls.html).
- **Tests included** with the logic they cover.
- **A title that says what changed** and a description that says **why**, what you tested, and anything the reviewer should look at first.
- **Self-review first.** Read your own diff in the PR view before asking anyone. You will catch debug prints and stray files.
- **Green checks before you request review.** Do not make the reviewer find what `make verify` would have told you.
- **No drive-by changes.** A rename in the middle of a bug fix hides the fix. Put it in its own PR.

**A PR description template** (illustrative):

```text
## What
Reject blank vehicle IDs when importing the inspection log.

## Why
Blank IDs were being stored and then dropped silently in the weekly report.

## How I tested
- Added tests: blank id, whitespace-only id, valid id.
- `make verify` passes locally.

## Look at first
`models.py` line 23: the validator. I chose to reject, not to default; happy to discuss.
```

### 5.3 Reviewing someone else's PR

Code review is a taught skill here; you will review a partner's PR in Tuesday's lab. Google's reviewer standard is a good compass: reviewers should approve a change once it "definitely improves the overall code health" of the system, even if it is not perfect (https://google.github.io/eng-practices/review/reviewer/standard.html). That is a high bar for the author and a kind bar for the reviewer.

**What to look at, in order:**

1. **Does it do what the description says?** Read the description, then the tests, then the code.
2. **Is it correct on edge cases?** Empty input, blank values, very large values, failure paths.
3. **Is it tested?** Would the tests fail if the code were wrong?
4. **Can I understand it?** If you cannot follow it, others will not.
5. **Is anything risky?** Secrets, deleted checks, widened permissions.
6. **Style last,** and only what the team's style tools do not already enforce.

**How to write comments:**

| Do | Avoid |
|---|---|
| Comment on the code, not the person: "This loop re-reads the file each time." | "You always do this." |
| Ask a question when unsure: "What happens if the row has no date?" | Assuming a bug and being wrong in public |
| Say why: "A mutable default is shared between calls, so tags will accumulate." | "Change this." |
| Mark optional points with `Nit:` so the author can skip them (Google's convention) | Blocking a merge over taste |
| Note what is good: "Nice test names." | Only listing problems |
| Suggest, then let the author decide on equally valid alternatives | Insisting on your preferred style |

**GitHub's review decisions** have three labels: **Comment** (feedback without a verdict), **Approve** (ready to merge) and **Request changes** (feedback the author should address before merging) (https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews).

**As the author receiving comments:** assume good faith; answer every comment (a fix, or a reason); push the fix; then mark the conversation resolved. A comment that you resolve without answering is a cheap way to lose trust.

**Norms that apply here** (from W01-T01): no feigned surprise ("you did not know about X?"), no well-actuallys, and blameless wording.

### 5.4 Protected `main`

A **protected branch** is a branch with rules that stop risky actions. GitHub's page "About protected branches" lists settings such as these (their exact wording is on that page; labels in the interface change over time, so check the current UI):

- **Require pull request reviews before merging** (a set number of approving reviews).
- **Require status checks before merging** (the automatic checks must pass).
- **Require conversation resolution before merging** (all review comments resolved).
- **Allow force pushes** (a setting under which you can limit force pushes to specific people or teams).
- **Allow deletions.**

(Source: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches. GitHub also offers "rulesets", a newer way to express similar rules. [Unverified: not fetched here.])

**Why protect `main`?** Because `main` is the branch that gets deployed. A rule that a human has to read the change, and a machine has to check it, is cheaper than recovering from a bad deploy. And "no force-push to `main`" matters because a force-push rewrites the shared history everyone else is standing on.

---

## 6. The git panic card

Keep this page open in a tab. Almost everything that feels like a disaster is recoverable if you stay calm and **do not run more commands at random**. First rule: **run `git status`, read it, and breathe.**

```text
SYMPTOM / WHAT I WANT                          DO THIS
---------------------------------------------  ------------------------------------------
"What state am I in?"                          git status ; git log --oneline --graph --all
I changed a file and want it back              git restore <file>
   (discards uncommitted edits, no undo!)
I ran git add on the wrong file                git restore --staged <file>
I want a file as it was 2 commits ago          git restore --source=HEAD~2 <file>
I committed to the wrong branch                git switch -c right-branch   (new name at this commit)
                                               then move the old branch back (ask for help)
My last commit message is wrong / I forgot     git commit --amend    (only if NOT yet pushed)
   a file
A rebase went wrong halfway                    git rebase --abort
A merge went wrong halfway                     git merge --abort
I resolved conflicts and want to carry on      git add <file> ; git rebase --continue
I reset/rebased and "lost" commits             git reflog ; then git reset --hard <good-id>
   (YOU did it locally)                        (the id looks like HEAD@{1} or abc1234)
I am in 'detached HEAD'                        git switch -c rescue
I need to undo a commit that is ALREADY        git revert <commit>     (adds an inverse commit;
   pushed / merged to main                                              history untouched)
Push rejected (non-fast-forward)               git fetch ; git rebase origin/<branch>
                                               (never force-push to main)
I must force-push my own PR branch             git push --force-with-lease origin <branch>
I pushed a SECRET                              STOP. Tell an instructor. Rotate the secret first;
                                               cleaning history comes second.
```

**What each tool does and its limits:**

- **`git reflog`** is a local diary of where `HEAD` and your branches have been. It is how you find a commit after a bad reset or rebase. Entries look like `HEAD@{1}`, "where HEAD was one move ago". By default git keeps reflog entries for 90 days if reachable and 30 days if unreachable (`gc.reflogExpire` and `gc.reflogExpireUnreachable`) (https://git-scm.com/docs/git-reflog). It is **local only**: it is not pushed, and a fresh clone has none.
- **`git restore`** copies files from the index or a commit into your working tree or index. `--staged` affects the index, `--worktree` the files, `--source` picks the commit (https://git-scm.com/docs/git-restore). **It overwrites uncommitted work with no undo.**
- **`git rebase --abort`** stops a rebase and puts the branch back as it was before it started (https://git-scm.com/docs/git-rebase). `--skip` drops the current conflicting commit; `--continue` goes on after you resolve.
- **`git revert`** records a **new commit** that reverses an earlier one; it never removes or rewrites existing commits, so it is safe on shared branches (https://git-scm.com/docs/git-revert). To revert a merge commit you must say which parent is the mainline: `git revert -m 1 <merge-commit>`.
- **`git reset --hard`** moves your branch to another commit and discards uncommitted changes. It is the command that creates most panics; know that the reflog can usually rescue the commits, but **not** uncommitted edits.

**A worked recovery (tested locally):**

```bash
git reset --hard HEAD~2          # oops: two commits "vanish"
git reflog
# 1de5ea5 HEAD@{0}: reset: moving to HEAD~2
# 16f430c HEAD@{1}: commit: add line 3
# 58d7e69 HEAD@{2}: commit: add line 2
git reset --hard 'HEAD@{1}'      # back to "add line 3"
```

After the second `reset`, `git log --oneline` showed all three commits again.

**Before you try anything risky:** make a safety branch. `git branch backup-before-rebase` costs nothing and gives the commits a name, so they cannot be lost.

---

## 7. A complete loop, worked end to end

Here is a loop on a made-up repository (illustrative: commands are real, output trimmed). The change is small: ignore blank lines when counting rows.

```bash
git switch main
git pull --ff-only                       # update main; fail rather than create a merge
git switch -c count-ignores-blank-lines  # branch named for the change

# 1. write a failing test first (see W01-T05), then the fix
$EDITOR tests/test_count.py src/count.py
make verify                              # run the same checks CI will run

git status                               # only the files I meant to change?
git add tests/test_count.py src/count.py
git commit -m "Ignore blank lines when counting rows"

git fetch
git rebase origin/main                   # my branch only: tidy history
make verify                              # again after the rebase!
git push -u origin count-ignores-blank-lines
# open the PR in the browser; write What / Why / How I tested
```

Then the review:

1. Your partner reads the description, the tests, the code, and leaves two comments: one question, one `Nit:`.
2. You reply to both. You push a fix for the question. You resolve both conversations.
3. The required checks are green, one approval exists, no conversations are open. The merge button is enabled. You merge.
4. Clean up: `git switch main && git pull --ff-only && git branch -d count-ignores-blank-lines`.

**Notice** the second `make verify` after the rebase. A rebase can change what your code does without a visible conflict, so rerun the checks.

---

## Common mistakes and how to avoid them

| Mistake | What happens | Instead |
|---|---|---|
| Committing straight to `main` | Skips review and checks | Always branch; protect `main` |
| Giant PRs ("it was all connected") | Slow, shallow review, hard to revert | One purpose per PR; split refactors out |
| `git add .` without looking | Commits stray files or secrets | `git status` first; add named files; `git add -p` for hunks |
| Rebasing a shared branch | Others must repair their history | Rebase only unshared branches |
| `git push --force` | Can overwrite a teammate's commits | `--force-with-lease`, and never on `main` |
| Resolving a conflict by "taking mine" without testing | Silent breakage | Run `make verify` after every resolution |
| Resolving a review conversation without a reply | Reviewer loses trust | Reply or fix, then resolve |
| Reviewing style first | Misses real bugs | Behaviour, tests, risk, then style |
| Panicking and running `reset --hard` again | Destroys uncommitted edits | `git status`, then `git reflog`, then ask |
| Forgetting to rerun checks after rebase | Broken `main` | `make verify` after rebase |

---

## Try it yourself

These are practice exercises on a throwaway repository. They are not the graded lab.

**1. Draw the graph.** In a new empty directory run `git init -b main`, make two commits on `main`, create `feature` with two commits, then go back to `main` and make one more. Run `git log --oneline --graph --all`. *A good answer:* you can draw it by hand before running the command, and the output matches your drawing.

**2. Merge, then undo, then rebase.** Copy the repository from exercise 1 (`cp -r`). In one copy `git merge main` into `feature`; in the other `git rebase main`. Compare `--graph` output. Then, in the rebased copy, use `git log --oneline -1 ORIG_HEAD` and `git reflog` to find where `feature` pointed before. *A good answer:* you can name the commit ID that `feature` had before the rebase and say why it still exists.

**3. Cause and resolve a conflict.** Edit the same line of one file on two branches, then merge. Read the markers, fix the file, finish the merge; then repeat with a rebase and compare the experience. Finally, start another conflicting merge and abandon it with `git merge --abort`. *A good answer:* you can explain which side `HEAD` is during a merge, and you can restore a clean tree with `--abort`.

**4. Recover from a reset.** Make three commits, run `git reset --hard HEAD~2`, then bring the commits back using only the reflog. *A good answer:* `git log --oneline` shows all three commits and you used `HEAD@{n}` or an ID, not a copy of the files.

**5. Review a PR description.** Rewrite this PR title and description so a reviewer could start without asking you a question: "fix stuff. changed some files. tests pass probably." *A good answer:* a one-line title naming the change, a "why", an actual list of tests, and a pointer to the riskiest line.

---

## Self-check

1. What is a commit, in git's model? What is a branch?
2. What are the working tree, the index and the repository?
3. After `git rebase main`, why do your commits have new IDs?
4. What is the one rule for when rebase is safe, and what is the safe way to force-push your own branch?
5. Name three things that make a PR easy to review.
6. What do GitHub's three review decisions mean?
7. What does `git revert` do differently from `git reset --hard`, and when do you choose revert?
8. A teammate says "I deleted my commits with a reset, they are gone". What do you ask them to run first?

<details>
<summary>Answers</summary>

1. A commit is a snapshot of the files with a message, author, time and pointer(s) to its parent(s). A branch is a movable name pointing at a commit.
2. The working tree is the files on disk, the index (staging area) is what the next commit will contain, and the repository is the saved commits.
3. Rebase replays each commit on a new base, which creates new commits with different parents, and the ID depends on the parent.
4. Only rebase commits nobody else has based work on. To force-push your own branch use `--force-with-lease`, which fails if the remote branch has moved from what you last saw.
5. Examples: small and single-purpose; tests included; a description of what and why; green checks before requesting review; self-review; no unrelated changes.
6. Comment: feedback without a verdict. Approve: ready to merge. Request changes: feedback the author should address before merging.
7. `revert` adds a new commit that reverses an earlier one and leaves history intact, so it is safe on shared branches such as `main`. `reset --hard` moves the branch and discards uncommitted changes. Use revert for pushed or merged commits.
8. `git reflog`, to find the commit ID or `HEAD@{n}` from before the reset, then `git reset --hard <that>` (after a safety branch if unsure).

</details>

---

## Glossary

- **Commit:** a snapshot with a message, author, time and parent pointer(s).
- **Branch:** a movable name pointing at a commit.
- **HEAD:** where you are now; usually a branch, sometimes a raw commit (detached).
- **Index / staging area:** the set of changes the next commit will contain.
- **Remote / origin:** another copy of the repository; `origin` is the usual name of the main one.
- **Fetch / pull:** download commits / download and integrate them.
- **Merge:** combine branches with a commit that has two parents.
- **Rebase:** replay commits on a new base, creating new commits.
- **Fast-forward:** moving a branch pointer forward when no merge commit is needed.
- **Conflict:** two changes to the same lines that git cannot reconcile.
- **Reflog:** a local log of where `HEAD` and branch tips have been.
- **Pull request (PR):** a proposal to merge a branch, with discussion and checks.
- **Protected branch:** a branch with rules (required review, required checks, no force-push).
- **CI (continuous integration):** a server that runs checks on every change.
- **Makefile / `make verify`:** a file naming tasks, and the one command that checks your change.
- **Nit:** a minor, optional review comment.

---

## Further reading

All opened while preparing this chapter.

- Git documentation, `git-restore`: https://git-scm.com/docs/git-restore. Precise meaning of `--source`, `--staged`, `--worktree`.
- Git documentation, `git-reflog`: https://git-scm.com/docs/git-reflog. How reflog entries are named and when they expire.
- Git documentation, `git-rebase`: https://git-scm.com/docs/git-rebase. `--abort`, `--continue`, `--skip`, and the warning about rewriting shared history.
- Git documentation, `git-revert`: https://git-scm.com/docs/git-revert. Reverting commits and merge commits safely.
- Git documentation, `git-push`: https://git-scm.com/docs/git-push. `--force-with-lease` versus `--force`.
- GitHub Docs, about protected branches: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches. The settings that protect `main`.
- GitHub Docs, about pull request reviews: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews. The three review decisions.
- GitHub Docs, about git rebase: https://docs.github.com/en/get-started/using-git/about-git-rebase. Interactive rebase commands (pick, reword, squash, fixup).
- Google Engineering Practices, the standard of code review: https://google.github.io/eng-practices/review/reviewer/standard.html. A clear philosophy for reviewing kindly and usefully.
- Google Engineering Practices, small changes: https://google.github.io/eng-practices/review/developer/small-cls.html. Why and how to keep changes small.
- MIT Missing Semester, 2026: https://missing.csail.mit.edu/. Lectures on the shell and on version control.

---

## How this connects to your lab

Lab `W1-L1` (4 hours across Monday afternoon and Tuesday afternoon) asks you to run the PR loop for real in a repository: open pull requests, have a trio partner review them, resolve the review comments, and merge, with `make verify` passing on a clean clone. You will also review a partner's PR on Tuesday. The graded pieces are how you work through the loop, not clever git tricks: small changes, checks before review, review comments answered, and no rewriting of shared history on `main`.

This chapter gives you the tools and the etiquette; it does not tell you what to put in your PRs. If you get stuck on a rebase or a merge, use the panic card first, then the escalation ladder from W01-T01. The floating instructor expects you to arrive with `git status` and `git log --oneline --graph --all` output.
