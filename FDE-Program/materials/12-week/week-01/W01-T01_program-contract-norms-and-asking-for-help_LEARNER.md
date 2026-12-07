# How the program works, how we treat each other, and how to ask for help

> Week 1 · Topic W01-T01 · Read before Monday 09:00 (skim) and again after Day 2 (carefully) · About 45 min to read

## What you will learn

- What the program promises you and what it asks of you: a 40-hour week, a hard stop at 17:45, and no required work at weekends.
- How the six gates work (G0 to G5), why G0 cannot be failed, and what happens if a later gate goes badly (the retake policy, with its exact numbers).
- Why the rubrics are published, and how to read one so you can aim at it.
- The social norms of the cohort (no feigned surprise, no "well-actuallys", no back-seat driving, no subtle -isms) and what blameless language sounds like.
- How the floating instructor decides when to help (the 0/10/25/40-minute ladder), and how you can use that ladder well.
- How to write a help request or issue that gets you a useful answer on the first reply.

## Why this matters for a Forward Deployed Engineer

A Forward Deployed Engineer (FDE) is an engineer who works inside a customer's problem: you build and run the solution, and you talk to the people who use it. Picture Kestrel Freight, a fictional freight company. Drivers send delivery-exception notes by WhatsApp and email, supervisors retype them into a shared spreadsheet, and the Monday on-time KPI is wrong. Suppose it is Thursday and a supervisor messages you: "the sheet is broken again". You will have about thirty seconds of her patience. If you reply "what do you mean?", she has to start over. If you reply with the file name, the cell, what you expected, what you see, and one thing you already tried, she can answer in one line.

The same skill works in the other direction. When you are the one who is stuck on a customer site, with nobody senior in the room, you will have to decide when to keep digging and when to escalate. Escalating too late is how small problems become incidents; escalating at the first flicker of confusion wastes the people who could help you. This program teaches that judgment in a safe place, with a published ladder, so that by Week 12 it is a habit and not a worry.

Finally, the habits in this chapter are not "soft" extras. The program's rubrics score communication and judgment ("escalates appropriately") on the same scale as technical work.

## Before you start

- Nothing technical. You do not need to have read any other chapter.
- Do the pre-work you were sent (toolchain installs and light reading only). You will check your toolchain on Monday morning in the onboarding lab; see "How this connects to your lab" at the end.
- Have a notebook or a text file open. Several sections below ask you to write short things down. You will use them in the first week.

---

## 1. The program promise and the 40-hour rule

**What is scheduled.** Each day runs from 09:00 to 17:45 with a 45-minute lunch that is not counted. That is **8.0 net hours a day, 5 days a week, 40 hours a week**. Every one of those hours is on the timetable, including the 15-minute written reflection at the end of the day and the Friday retro.

**What is not required.** There is **no required work after 17:45 and none at weekends**. This is written into the cohort contract (clause 7). It is not a "please try to". If a lab does not finish by the end of the day, that is information about the lab or about the pace, and the right response is to tell us (see section 8), not to work through the evening.

Why do we say this so firmly? Three reasons, and you should know them so the rule does not feel arbitrary:

1. The program's design treats wellbeing as a design constraint, not a nicety. The supporting evidence (a study of bootcamp burnout, and older data on hours and output) is observational and an imperfect analogue, so we state the rule as a commitment and do not claim it is proven.
2. You will be asked to hold a lot of new material in Weeks 1 to 4. Sleep consolidates memory; you will be better on Monday if you rested on Sunday.
3. FDEs get called at awkward moments, and the sustainable ones learn early to protect their edges. This is practice for that.

**What the rule does not mean.** It does not mean you must stop learning at 17:45. Optional reading is yours to take or leave. It means the *program* will never make an evening or a weekend a requirement, never mark you down for not doing one, and never schedule a retake there.

**Lighter weeks.** The foundation commits to at least one consolidation week in about every six, with 12 or more of that week's hours set aside as slack for catch-up. These hours are budgeted inside the 40, so the week is still 40 hours.

**Written reflection.** Every day ends with a 15-minute reflection: what you shipped, what you got stuck on, what you learned, and the plan for tomorrow. Instructors read these in Week 1 in particular, because Week 1 is the week where an unrealistic pace is most likely. If you are behind, write "behind". Nothing bad happens; someone will follow up.

### What a day looks like

```text
09:00  stand-up and a warm-up question (from earlier material, no notes)
       instruction (short), then a worked example
       pair or trio lab
12:30  lunch (not counted)
13:15  project or carried-system block
       review block (code review or incident drill, alternating)
       lab continuation, office hours, catch-up
17:30  written reflection (15 min)
17:45  stop
```

Treat this as the shape, not the exact clock: Week 1's timetable has its own exact slots (for example, Monday has onboarding and a baseline). Foundation §5.1 gives the template; the Week 1 plan gives the real times.

---

## 2. The shape of the twelve weeks

The 12 weeks are 60 teaching days in five phases. Each phase ends at a gate.

| Phase | Weeks | What it is about | Gate at the end |
|---|---|---|---|
| A Foundations | 1 to 4 | Toolkit, AWS, containers, infrastructure as code, first pipeline | G1 (Day 20) |
| B Secure + AI on-ramp | 5 to 6 | Securing the pipeline; first contact with LLMs | G2 (Day 30) |
| C AI build | 7 to 9 | Building AI systems with evaluation | G3 (Day 45) |
| D Operate + enterprise | 10 to 11 | Running systems under failure; enterprise constraints | G4 (Day 55) |
| E Capstone | 12 | One end-to-end engagement | G5 (Day 60) |

Week 1 is called "Ship in week one". By Friday you will have used the shell, git and a review loop, typed some Python, debugged with evidence, touched AWS by hand, run a container, kept a secret out of a repository, shipped a small service, and run a first customer discovery call. It is a lot. It is also designed so that no single piece goes deep: everything you meet on Day 1 comes back later with more depth.

Two customers run through the program. **Kestrel Freight** (commercial, cost-sensitive) is the example in Weeks 1 to 4. **Linden Claims Services** (a regulated insurer) is the setting for the AI work. Both are fictional and synthetic.

---

## 3. The six gates

A **gate** is a work-sample assessment: you do a realistic task, in front of assessors, and a published rubric scores it. There are six: G0 and five assessed gates, G1 to G5.

| Gate | When | What it is called | What it checks, in one line |
|---|---|---|---|
| G0 | Day 1 to Day 2 (recorded as Day 2) | Baseline | Where you are starting; nothing else |
| G1 | Day 20 | Platform: rebuild from scratch | A fresh AWS sandbox to an observable, containerised service via infrastructure as code and CI |
| G2 | Day 30 | Secure delivery review | A mock enterprise security review; also the midpoint readiness question |
| G3 | Day 45 | AI build | An AI system delivered against a business metric, with evaluations in CI |
| G4 | Day 55 | Operate under failure | A production simulation with injected failures |
| G5 | Day 60 | Capstone defence and readiness panel | A flagship engagement, its handover and a defence |

### G0 cannot be failed

Read this twice. **G0 is diagnostic only. There is no pass mark and no fail.** It exists for two purposes: to place you in a lane (A, B or C), so that your trio and your extra material fit where you actually are, and to start your Individual Learning Plan (ILP), which is issued by Day 3. It is also the baseline from which we measure how much you improve by the end, which tells the program whether it works.

So the right way to approach G0 is: do not prepare, do not cram, do not hide what you do not know. A baseline that is too flattering makes your plan worse. If you find yourself stuck, that is a useful data point, not a mark against you. The written part is explicitly provisional, and the observed practical overrides it. This chapter deliberately does not describe what G0 contains; part of its value is that nobody has rehearsed it.

### Why later gates use a fresh environment

G1 to G5 use **novel environments**. The environment is new and a fault or variant is randomised, so memorising last week's lab does not help. What helps is method: observe, form a hypothesis, test it, record what you find. That is what the gates mean when they say "L3" (see the next section): solving a new problem in an unfamiliar place from judgment and memory.

### Pass criteria are specific and numeric where possible

Every gate has measurable criteria that are published ahead of time. For example, G1's criteria include a time limit and a test-coverage threshold. You will get the exact list in the week before each gate. Look for them; ask if you cannot find them.

---

## 4. Rubrics: reading them so you can aim at them

A **rubric** is a table that says what each score means. The program publishes its rubrics in advance because the point is to learn the skill, not to guess what the assessor likes.

### The competency scale: L0 to L4

Your starting level and your progress are expressed on one scale, anchored on behaviour, not on feelings.

| Level | Label | The anchor (what you can do) |
|---|---|---|
| L0 | Unaware | "No idea where to start" |
| L1 | Aware | Can do it with help; follows a runbook; defines terms |
| L2 | Practitioner | Can do a known task unaided from docs in a known environment |
| L3 | Independent | Solves a novel problem in an unfamiliar environment from memory and judgment |
| L4 | Authority | Could teach it; sets patterns; has authored a reusable asset others use |

You will rate yourself on this scale on Tuesday. Use the behaviours, not the words: ask "could I do this without help, from the docs, in an environment I know?" If yes, that is L2.

### The technical work-sample rubric

Technical tasks are marked with four levels per criterion: 1 Not evidenced, 2 Partial, 3 Demonstrated, 4 Strong. An example row, from the foundation's template:

| Criterion | 1 Not evidenced | 2 Partial | 3 Demonstrated | 4 Strong |
|---|---|---|---|---|
| Method | Random changes | Some systematic steps | Systematic isolation to root cause | Fixes the class of problem, not the instance |

The rule for a module gate: **"Meets" (3) is required in every core criterion, and no criterion may be at 1.** Notice what that rewards. A brilliant answer in four criteria cannot make up for a 1 in the fifth. Being steady everywhere beats being excellent in one place.

### The craft rubric and the customer rubrics

Customer-facing skill is scored too. The nine dimensions of the craft rubric are Discovery, Scoping, Architecture, Execution, Troubleshooting, Security posture, Communication, Judgment and Handover, scored 1 to 5 at G2, G4 and G5. Weekly customer labs use lighter four-level rubrics (R1 to R9; Week 1's lab uses R1, the discovery interview). Example anchors from the craft rubric: under Judgment, "escalates too late or never" is a 1, "escalates appropriately" is a 3.

Take that last example seriously. Asking for help at the right time is **part of the grade for Judgment**, which is why this chapter spends a section on it.

### How to use a rubric

1. Read the 3 column first. That is the target.
2. Read the 2 column. That is the most common failure; avoid it on purpose.
3. Before you hand in or demo, score yourself on each criterion with a piece of evidence ("3, because the test shows the failing case").
4. If a criterion has no evidence to point to, you do not yet have a 3 there.

---

## 5. Retakes and what happens when a gate goes badly

You will not be thrown out for a bad day. The retake policy is tiered, and it is written to be supportive, not punitive. Here it is with its exact numbers.

1. **First miss on a gate.** One week of targeted remediation, inside scheduled slack hours, with a plan owned by a mentor and anchored to the rubric. Then you are re-assessed on a **parallel task**: the same rubric, a different environment or fault variant, so that memory does not carry you.
2. **Second miss on any gate.** A formal growth plan, with a senior tutor pairing with you. You get options, not an automatic exit: (a) continue with a documented conditional outcome, (b) defer to the next cohort at the same gate without penalty, or (c) transfer to the other program length if a seat exists.
3. **Third miss, or sustained non-engagement.** A fit conversation with a documented exit path, with role alternatives where your employer sponsors you.
4. Concerns about soft skills follow the same path, with **written behavioural feedback within 48 hours**.
5. Total cohort time for a completer is capped at **1.25 times the program length**, which for this 12-week program is 15 weeks.
6. For Customer Labs (the simulated client sessions) there is **one retry, within two working days of feedback**, and the difference between your two attempts is what gets graded. A retry is 0.5 hours.

**Retakes are never unpaid evening or weekend work.** They happen in scheduled slack hours.

### Where the retake windows fall in this schedule

The timetable has limited slack, so retake windows are fixed in advance:

| Gate | Retake window | Hours |
|---|---|---|
| G1 (Day 20) | Week 5 Friday | 1.0 |
| G2 (Day 30) | Week 8 Friday | 1.0 (a 45-minute panel) |
| G3 (Day 45) | Week 10 Thursday | 1.0 |
| G4 (Day 55) | None inside the 12 weeks | n/a |
| G5 (Day 60) | None inside the 12 weeks | n/a |

For G4, a gap is carried forward as a documented condition into the capstone. For G5, the outcome is "Conditional": 4 to 6 weeks of targeted remediation and then a re-defence. Those two rows are the thinnest part of the schedule. If you want to know more, ask your mentor once the weekly 30-minute 1:1s start in Week 2 (mentors do not mark their own mentees' gates).

**What to take from this.** The first miss costs a week and a parallel task. It is not a verdict. Start the conversation with your mentor early; that is the behaviour the rubric rewards.

---

## 6. The cohort contract

On Monday you sign the cohort contract (for employer-sponsored learners, your manager signs too). It is short. These are its clauses in plain words:

| # | Clause |
|---|---|
| 1 | You are not available for customer or operational work for the full program. |
| 2 | Absence beyond three cumulative days moves you to the next cohort, with a documented exception path for illness or caregiving. |
| 3 | You sit every gate. There is no partial-credential path. |
| 4 | Gate failures follow the published retake policy (section 5). |
| 5 | The readiness outcome decides assignment eligibility; a manager cannot override it. |
| 6 | You contribute at least one reusable asset (a fault scenario, a runbook, a pattern) by the final gate. |
| 7 | Scheduled hours are about 40 per week. No required work after 17:45 or at weekends. |
| 8 | The program publishes cohort outcomes with full denominators. |

Read clause 2 and the exception wording with care. If you are ill or have caring duties, tell your mentor straight away; the exception path exists so that you do not have to choose between your health and your place.

Clause 5 matters to you as well as to the program. It means the readiness outcome means something: a manager cannot talk a not-ready person into a customer site, and nobody can talk you out of one you have earned.

---

## 7. Norms: how we treat each other

The program adopts four social rules from the Recurse Center (RC), a self-directed programming community, plus a code of conduct. RC describes them in its user manual. In RC's words:

- **No feigned surprise.** You should not act surprised when people say they do not know something. This applies to technical and non-technical gaps.
- **No well-actuallys.** A well-actually happens when someone says something that is almost, but not entirely, correct. It is disruptive when the correction does not matter to the main point.
- **No back-seat driving.** You should not give advice unless you are actively participating in the conversation.
- **No subtle -isms.** Subtle -isms are small things that make others feel unwelcome.

(Quoted or paraphrased from https://recurse.com/manual, which we opened for this chapter. The program adapts these rules; RC's text is the original.)

### What these look like in a lab

| Situation | Not this | This |
|---|---|---|
| Your partner says they have never used a debugger | "Wait, really? Everyone uses one." | "Nice, there is a good one built into Python. Want to drive and I'll point?" |
| A partner says "TCP uses port 80" when they mean HTTP | "Well, actually, TCP has no ports of that kind..." (when it does not matter for the problem) | Let it pass if the answer is unaffected; if it will bite, say "quick check on one word: HTTP is on 80, TCP is the transport". |
| Two others are working through a bug; you overhear | Call out "you forgot the semicolon" from across the room | Wait until you are invited in, or ask "Can I offer a thought?" |
| A navigator in pair work | Grabs the keyboard when the driver is slow | Says what to try; lets the driver type |

### Driver and navigator

In pair and trio labs, one person types (the driver) and the others think aloud and guide (the navigators). You swap every 20 to 30 minutes. The "no back-seat driving" rule is not a ban on helping: it says that if you are in the pair, you are participating and so you can give advice. The skill is in how.

### Blameless language

A postmortem or a retro is **blameless** when it looks for contributing causes without blaming a person or team for bad behaviour. It assumes everyone acted in good faith with the information they had, and so it looks at the system: the missing check, the unclear doc, the confusing default. This is how Google's SRE book defines it (https://sre.google/sre-book/postmortem-culture/).

| Blaming | Blameless |
|---|---|
| "Sam pushed the wrong config." | "The config was pushed to the wrong environment. Nothing in the tool showed which environment was active." |
| "Nobody read the runbook." | "The runbook was hard to find during the incident. We should link it from the alert." |
| "I broke the build." | "My change broke the build. The pre-push check did not run the test that caught it; I will add it to `make verify`." |

Notice the last row: blameless does not mean you cannot say "my change". Owning your part plainly is welcome. What it avoids is explaining a failure by someone's character.

Every Friday ends with a blameless retro and an anonymous pulse survey. Use the retro to name one thing to change, not to count mistakes.

### "It is fine not to solve it"

Some exercises in the program (including baselines and fault-finding drills) are deliberately hard. The pre-brief before them says: troubleshooting is a series of failures, and it is fine not to solve it. What we are looking for is the method. A clear "here is what I tried, here is what I ruled out, here is where I would look next" scores well.

---

## 8. Asking for help well

There are two things to learn here: when to ask, and how.

### When: the 0/10/25/40-minute ladder

The floating instructor circulates among the trios and works by a fixed ladder, based on how long you have been stuck on the same thing:

| Minutes stuck | What the floating instructor does |
|---|---|
| 0 to 10 | Nothing. You have time to try. |
| 10 to 25 | Asks a question, to help you see the problem differently. |
| 25 to 40 | Gives a hint. |
| 40 and more | Gives direct help. |

Two things are logged each time: how many hints were used, and where learners stalled. The program uses the stall log to find labs that are badly designed. If more than 40% of a cohort stalls at the same point in the same lab, that counts as a defect in the lab, with an owner and a fix date. So stalling on a hard step is useful data for the program and is not a personal failing.

The ladder describes what the instructor does. Your job is to **spend your first ten minutes well**, and not to wait out the clock in silence. Here is a good ten minutes (this is advice, not a rule):

1. **Minute 0 to 2.** Read the error message from top to bottom. Say aloud what it says in your own words.
2. **Minute 2 to 5.** State what you expected and what you saw. If you cannot say what you expected, you do not yet have a bug, you have a question about the system.
3. **Minute 5 to 8.** Shrink the problem: remove half the moving parts. Does the smaller version fail?
4. **Minute 8 to 10.** Write the help request (below) even if you do not post it. Half the time, writing it solves it.

If the instructor arrives at minute 12 and asks "what have you ruled out?", that is the ladder working, and you will have an answer ready.

Your trio partners are not subject to the ladder: talking to them early is normal and encouraged in pair work. If you are unsure whether to ask a partner, ask. [Judgment: this is guidance consistent with the pairing model, not a quoted policy.]

### How: write a good help request or issue

A good help request lets a stranger answer without asking you anything first. The Hugging Face course has a whole chapter on this (https://huggingface.co/learn/llm-course/chapter8/5); its main points are to build a minimal reproducible example, include environment details, paste the full error text, and explain the expected behaviour. The XY-problem page (https://xyproblem.info/) adds one more: say the goal you are really trying to reach, not just the step you are stuck on.

**The template**

```text
Title:      <one line: what is failing, where>

Goal:       What I am really trying to do (the X, not just the Y).
Expected:   What I thought would happen.
Actual:     What happened. Paste the FULL error text in a code block.

Steps:      The smallest set of steps that shows it (commands, in order).
Tried:      What I have already tried, and what that told me.
Environment: OS, tool versions, which repo and branch/commit.
Time stuck: e.g. 15 minutes.
What I need: A hint? A pointer to docs? A second pair of eyes?
```

**A worked example**

Here is a bad request about the Kestrel spreadsheet import script:

> hey the import script is broken, can someone help? it just doesn't work

And a good one for the same problem:

```text
Title: import_exceptions.py fails on row 14 of the depot-north sheet export

Goal:     Load the Monday export into the staging table so the KPI sheet can read it.
Expected: 212 rows loaded (the export has 212 data rows).
Actual:   Stops after 13 rows:

    Traceback (most recent call last):
      File "import_exceptions.py", line 41, in load_row
        delivered_at = datetime.strptime(row["delivered_at"], "%Y-%m-%d %H:%M")
    ValueError: time data '14/03/2026 09:30' does not match format '%Y-%m-%d %H:%M'

Steps:
    python import_exceptions.py data/depot-north-2026-03-16.csv

Tried:    Opened row 14: the date uses day/month/year, unlike rows 1-13 (ISO).
          Confirmed with `head -n 16 data/...csv | tail -n 3`.
          I do not know whether other rows use this format too.
Environment: macOS, Python 3.12, repo kestrel-intake @ branch fix-import (commit 4be7a1c).
Time stuck: 15 minutes.
Need:     Advice on whether to normalise dates at import or reject non-ISO rows.
```

(Illustrative; the names are invented.)

What makes the second one answerable:

- The title names the file and the place.
- The error text is complete and in a code block, so it can be searched and copied.
- "Expected" is checkable (212 rows).
- "Tried" shows work and a first finding, so the helper does not repeat it.
- The last line asks a real question, which a helper can answer in one reply.

### Minimal reproducible example

A **minimal reproducible example (MRE)** is the smallest piece of code or the shortest sequence of commands that makes the problem happen, on its own, on someone else's machine. To make one, copy your failing case somewhere new and remove things, one at a time, until removing anything else makes the problem disappear. What remains is the bug, and often the process of removing things shows you the cause.

Why it matters: a helper who can run your failure in 20 seconds will help in 5 minutes; one who has to reconstruct your whole system will not.

### Etiquette

- **Say thanks, and close the loop.** When you find the cause, add one line: "Fixed: the date format. Normalising at import." The next learner who searches finds the answer.
- **Do not tag more than a couple of people.** If you need to mention someone, choose the one most likely to know. (The Hugging Face chapter's rule of thumb is at most three.)
- **Do not post secrets.** Paste logs with keys, tokens and customer data removed or replaced with placeholders. If you pasted one by mistake, say so straight away. That is not a disciplinary matter; the correct response is to rotate the key (Thursday's secrets lesson covers how).
- **Public by default for technical questions, private for personal ones.** Technical answers help the next person. Wellbeing and personal matters go to a mentor or to the wellbeing lead. [Judgment: this is advice for good habits; check the cohort's own channel norms on Monday.]
- **Follow up.** If you have had no answer after a reasonable time, simplify the example and say what changed. Do not just add "bump".

---

## 9. Wellbeing: what exists and how to use it

You do not need to be unwell to use any of this.

- **Anonymous pulse survey every Friday** (stress, load, belonging). Staff review it within 48 hours.
- **A named wellbeing lead** and an external counselling or employee-assistance referral list. The program does not have its own clinicians, so the list is how you reach one. [The names and the list are issued by the program; they are not reproduced here.]
- **A 30-minute 1:1 with your mentor every week** (the weekly slots start in Week 2; in Week 1 you meet your mentor for the ILP walkthrough on Wednesday). Mentors help you plan; they do not mark your gates.
- **Early-warning outreach.** If you miss check-ins, your retrieval-quiz scores fall or your stall time rises, a staff member will contact you with a supportive script. It is explicitly **not** a penalty.
- **The hard stop.** 17:45. If someone, including you, is working late to "catch up", that is a signal to talk to your mentor, not a virtue.

A practical habit: when you write your end-of-day reflection, include one word for how you feel (for example "fine", "stretched", "tired"). It takes two seconds and makes the early-warning signal much better.

---

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Instead |
|---|---|---|
| Treating G0 as a test to pass | You will mask gaps and get a worse plan | Show what you do and do not know; it cannot be failed |
| Staying silent for an hour so as not to "bother" anyone | You lose the hour, and the stall data lies | Spend ten good minutes, write the request, flag at the ladder |
| Posting "it doesn't work" | Nobody can help without asking questions | Use the template: goal, expected, actual, tried |
| Pasting a screenshot of an error | Cannot be searched or copied; often cropped | Paste the text in a code block |
| Posting a secret | It must be rotated | Redact first; if you slip, say so and rotate |
| Working in the evening to be "ahead" | Breaks the 40-hour design; hides a pacing problem | Stop at 17:45 and say if the pace is off |
| Feigning surprise, or a well-actually | Others stop sharing what they do not know | See section 7 |
| Explaining a failure by a person | Blocks learning, hides the real cause | Describe the system and the change that would prevent it |
| Waiting to see whether a gate "turns out all right" | The policy helps most when you start early | Talk to your mentor as soon as you see a gap |

---

## Try it yourself

These are short practice exercises, not graded.

**1. Rewrite a bad help request.**
Here is a message: "git is broken, my push got rejected, help". Rewrite it with the template in section 8. Invent plausible details (a branch name, the real rejection text such as `! [rejected] ... (non-fast-forward)`). *A good answer* has a goal, an exact error in a code block, the command you ran, what you tried, your git version, and a specific question. If you cannot invent the exact error text, that is the lesson: you would need to go and copy it.

**2. Make a blameless version.**
Take this sentence from an imaginary retro: "Dana forgot to run the tests before merging, so the build broke for everyone." Rewrite it as two or three blameless sentences: what happened, what in the system allowed it, and one change. *A good answer* names no person for the cause, mentions a missing guard (for example a required status check on the protected branch), and ends with an action item.

**3. Plan your ten minutes.**
Next time you hit an error (any error, in any tool), set a ten-minute timer and follow the four steps in section 8 on paper. At the end, write whether you solved it, and which step helped. *A good answer* is honest: "writing the expected result showed I was running the wrong file" counts.

**4. Read a rubric and score yourself.**
Take the Method row of the technical rubric in section 4. Think of the last bug you fixed. Which column fits, and what is your evidence? *A good answer* gives a column number and one concrete piece of evidence (a log line, a test, a command).

**5. Do the arithmetic.**
Work out your week: 8.0 net hours a day for 5 days. If you work until 19:00 on Tuesday "to catch up", how many hours is that over the scheduled day, and what would you tell your mentor? *A good answer* is 1 hour 15 minutes (17:45 to 19:00), and a sentence naming which lab ran over and why, not an apology.

---

## Self-check

1. How many scheduled hours are there in a week, and what is the rule about 17:45 and weekends?
2. What does it mean that G0 "cannot be failed", and what two things is it used for?
3. State the first-miss part of the retake policy. What is a "parallel task"?
4. Name the four social rules. Give one example of a well-actually.
5. What does the floating instructor do at 0 to 10, 10 to 25, 25 to 40 and 40-plus minutes?
6. What are the parts of a good help request? Which part is easiest to forget?
7. Rewrite "the deploy failed because Sam skipped the checklist" in blameless language.
8. Under the technical rubric rule for module gates, which score is required in every core criterion, and which score is never allowed?

<details>
<summary>Answers</summary>

1. 40 hours a week: 8.0 net hours a day, 09:00 to 17:45 with a 45-minute lunch. No required work after 17:45 and none at weekends.
2. G0 is diagnostic only: no pass mark, no fail. It routes you to a lane (A, B or C) and starts your Individual Learning Plan, and it is the baseline for measuring improvement.
3. First miss: one week of targeted remediation inside scheduled slack with a mentor-owned plan, then re-assessment on a parallel task. A parallel task has the same rubric but a different environment or fault variant, so memory does not help.
4. No feigned surprise, no well-actuallys, no back-seat driving, no subtle -isms. A well-actually is an almost-correct remark that does not matter to the point of the conversation, for example correcting someone's loose use of a word when their answer is unaffected.
5. Nothing; asks a question; gives a hint; gives direct help.
6. Goal (the real one), expected result, actual result with full error text, minimal steps to reproduce, what you tried, environment, time stuck, and what you need. "Expected" and "tried" are the ones most often missing.
7. For example: "The deploy used an outdated checklist step, and nothing in the pipeline checked for it. We will turn that step into an automated check."
8. A 3 ("Demonstrated") is required in every core criterion; no criterion may be at 1.

</details>

---

## Glossary

- **FDE (Forward Deployed Engineer):** an engineer embedded with a customer, who builds, runs and explains a solution in the customer's context.
- **Gate:** a rubric-scored work-sample assessment. There are six, G0 to G5.
- **G0:** the baseline gate. Diagnostic only; cannot be failed.
- **Lane (A, B, C):** a placement from G0 so trios and extra material fit your starting point.
- **ILP (Individual Learning Plan):** your personal plan, issued by Day 3, based on G0.
- **Rubric:** a table that says what each score means for each criterion.
- **L0 to L4:** the competency scale (Unaware, Aware, Practitioner, Independent, Authority).
- **Parallel task:** a retake with the same rubric but a different environment or fault variant.
- **Slack:** scheduled hours kept free for catch-up and retakes.
- **Floating instructor:** an instructor who circulates among trios and follows the 0/10/25/40-minute ladder.
- **Stall point:** where a learner got stuck; logged to improve labs.
- **Blameless:** looking for contributing causes in systems and process, not in individuals' character.
- **MRE (minimal reproducible example):** the smallest case that shows a problem on someone else's machine.
- **XY problem:** asking about your attempted solution (Y) instead of your real goal (X).
- **Pulse survey:** a short anonymous weekly questionnaire about stress, load and belonging.

---

## Further reading

All of these were opened while preparing this chapter.

- Recurse Center user manual, social rules: https://recurse.com/manual. The original wording of the four rules the cohort adapts.
- Google SRE book, "Postmortem Culture: Learning from Failure": https://sre.google/sre-book/postmortem-culture/. What blameless means and a blaming-versus-blameless example.
- Hugging Face LLM course, "How to ask for help" (chapter 8, writing a good issue): https://huggingface.co/learn/llm-course/chapter8/5. A practical checklist for issues and forum questions.
- The XY Problem: https://xyproblem.info/. A short explanation of why you should state your real goal.
- MIT Missing Semester, 2026 edition: https://missing.csail.mit.edu/. The course the Week 1 toolkit lessons draw from.

---

## How this connects to your lab

Monday's onboarding lab (about two hours, in temporary trios) is where you set up the accounts and tools you will use all program: single sign-on (SSO) to the AWS sandbox, GitHub, your key for the program's LLM gateway, and the starter repository's `make verify` command, which checks the toolchain and your AWS profile. The goal is that `make verify` passes on your own laptop.

Expect to hit at least one snag. The program budgets about 20 minutes of floating-instructor time on Day 1 for exactly the sign-in and profile problems, so a snag is normal. Use it as practice: spend your first ten minutes well, then write a request with the template, including the full output of `make verify`. A clear request on Day 1 makes every later day cheaper.

This is also where you meet your first trio. The trios on Day 1 are random and are rebalanced by lane on Wednesday. Be a good navigator: no back-seat driving, no feigned surprise.
