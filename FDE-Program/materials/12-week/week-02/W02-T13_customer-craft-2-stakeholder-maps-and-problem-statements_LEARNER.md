# Customer craft 2: stakeholder maps and problem statements
> Week 2 · Topic W02-T13 · Read before Monday's retry (section 6 and 7), before Wednesday's Customer Lab 2 (sections 1 to 5), and again before Friday's retry · About 40 min to read

## What you will learn
- How to draw a stakeholder map with four roles: decider, affected, blocker and influencer.
- Why watching work reveals things that asking about work does not, and how to take useful observation notes.
- How to write a one-page problem statement: user, decision, current workaround and cost, with no solution in it.
- What rubrics R1 and R2 measure, and how to score your own work before anyone else does.
- How the retry rule works (one retry within two working days; the change between attempts is what is graded) and how to prepare a retry that shows a real change.

## Why this matters for a Forward Deployed Engineer
In Week 1 you held a discovery call with a customer who asked for one thing and needed another. This week you meet two more people in the same company, and the job changes: you are no longer finding out what one person wants, you are finding out how a piece of work actually flows between several people, and who must say yes before anything changes. Engineers who skip this step build the right thing for the wrong person: a tool the supervisor loves and the finance team will not fund, or a fix the decider approved that the people doing the work route around. A good problem statement is the cheapest insurance an FDE has. It is one page, it says whose problem it is, and nobody can mistake it for a proposal. If the customer says "yes, that is exactly the problem", you have earned the right to talk about solutions. If they do not, you have saved weeks.

## Before you start
- W01-T10 and your Week 1 discovery call (`W1-L9`): the three Mom Test rules (talk about the customer's life, ask about specific past events, talk less) and rubric R1. You will use them again here.
- Have your R1 feedback from Week 1 open. It is the raw material for Monday's retry.
- No tools needed beyond a notebook and a document editor. All examples below are **made up** (a fictional bakery) and illustrate the method. The numbers in them are invented to show arithmetic, not data about any real business.

## 1. Two jobs this week

Customer Lab 2 asks you to produce two artefacts after a role-played observation:

1. A **stakeholder map**: who decides, who is affected, who can block, who influences.
2. A **one-page problem statement**: the user, the decision they make, what they do today, and what that costs, with no solution.

Underneath both is a skill: **finding out what really happens**. That is why the lab begins with an *observation* and not only a conversation.

## 2. Stakeholder maps

A **stakeholder** is anyone who has an interest in your work or whose cooperation you need to finish it. The Nielsen Norman Group's stakeholder-analysis guidance describes mapping stakeholders by how much *power* they have, how much *interest* they have and their *attitude*, and stresses that a map is not a one-time activity: power and interest change, so you revisit it.

This program uses four roles, which are easy to use in a first conversation:

| Role | Question it answers | Typical sign you have found one |
|---|---|---|
| **Decider** | Who can say yes or no to a change, or controls the money? | "I'd need to run it past ..." / "I sign this off" |
| **Affected** | Who does the work, or lives with the result, every day? | They describe the daily steps in detail |
| **Blocker** | Who can stop it, even without being the decider? | "That would never get through compliance / IT / the contract" |
| **Influencer** | Whose opinion shapes the decider's? | "Rosa always asks her brother first" |

Two rules of thumb:

- **One person can hold several roles**, and a role can have several people. A small business owner may be decider, user and blocker at once. In a large company the person who feels the pain is often not the person who pays.
- **Roles are about the decision, not seniority.** A junior person who controls access to a system can be a blocker. An outsider with the owner's ear can be an influencer.

(These four names are this program's labels. The published guides you will read use power and interest; the two ideas overlap, since deciders and blockers tend to have high power, and affected people tend to have high interest.)

### 2.1 A worked example (made up)

**Tidewater Bakery** is a fictional wholesale bakery. It supplies bread to about a dozen cafes. During a short visit you learn:

- The owner, **Rosa**, decides how much dough to mix for the next morning and pays for any new tool.
- The head baker, **Imran**, collects the cafes' orders and does the baking.
- A delivery driver, **Tomas**, hands over bread and sometimes receives extra orders at the door.
- The cafes' purchasing manager, **Hannah**, must approve any change to how her cafes place orders.
- Rosa's brother-in-law **Ben**, who runs a restaurant, has strong opinions about software and Rosa usually asks him.

```text
                       DECIDER
                  Rosa (owner)
                 decides dough batch;
                 pays for any change
                     /       \
          AFFECTED /           \ INFLUENCER
 Imran (head baker)             Ben (restaurant owner;
 Tomas (delivery driver)         Rosa asks his opinion)
 the cafes' customers
                     \
                      \ BLOCKER
                  Hannah (cafes' purchasing manager;
                  must approve any change in how cafes order)
```

How to read it: a change that suits Imran and Rosa still stalls if Hannah refuses to alter her ordering process. You would not have found Hannah by interviewing only the baker. You find her by asking, near the end of every conversation: **"Who else would need to agree to this?"** and **"Who would be unhappy if this changed?"**

A table version, which is what you usually write:

| Name / role | Map role | What they care about | Evidence (quote or observation) | What I still need to learn |
|---|---|---|---|---|
| Rosa, owner | Decider | Not running out; not binning bread | "I decide at three o'clock." | How she decides the cushion |
| Imran, head baker | Affected | Accurate numbers early | Retyped the tally twice while I watched | Who else sends him orders |
| Tomas, driver | Affected | Fewer surprises at the door | "Cafes give me extra orders on the spot." | Does he tell Imran? |
| Hannah, purchasing manager | Blocker | Her cafes' ordering routine | Imran: "Hannah won't change how they text." | Does she have a contract? |
| Ben, restaurateur | Influencer | Looks good, cheap | Rosa: "Ben says ..." | How much weight he has |

Notice the last column. A map with **no unknowns** usually means you have not looked hard enough. List what you still need to learn and use it to plan your next questions.

### 2.2 Questions that find stakeholders

- "Walk me through the last time this happened. Who else was involved?"
- "Who gets the result of this, and what do they do with it?"
- "If we changed this, who would have to agree? Who would notice first?"
- "Has anyone tried to change this before? What happened?"
- "Who do you ask when you are unsure?"

All of them ask about the **past or about real people**, not about opinions in general, which keeps you inside the Mom Test rules.

## 3. Observing work versus asking about work

People are generally good at telling you how work is *supposed* to go and poor at remembering what they actually do. Part of the reason is that habits become invisible. A task done a hundred times is not worth mentioning.

The Nielsen Norman Group describes **contextual inquiry**, developed by Hugh Beyer and Karen Holtzblatt, as an ethnographic field study in which a researcher observes and interviews a small group of users in their normal environment while they do their work. Its premise, in the article's words, is that "users can easily talk about what they are doing and why when they are doing it". It rests on four principles:

- **Context:** watch the work where it happens.
- **Partnership:** you and the user share the conversation; you are learning, they are the expert.
- **Interpretation:** build a shared understanding, and check it with them.
- **Focus:** know what you are trying to learn, so you know what to watch.

The method works like a master and apprentice: you watch, and you stop to ask about anything you do not understand. It is best for complex work and expert users, and it has risks: people can slip back into interview mode, you can bring your own bias, and people may change what they do when watched.

### 3.1 What each approach gives you

| | Asking (interview) | Watching (observation) |
|---|---|---|
| Strength | Reasons, history, feelings, rare events | What actually happens, order of steps, tools used, workarounds |
| Weakness | Memory is selective; people describe the ideal | You see only what happens while you are there |
| Good question | "Tell me about the last time ..." | "What are you doing now? What is that for?" |
| Typical surprise | A cost or a person you did not know about | A step the person never mentioned |

Use both. Ask about a specific past event first. Then watch the next one if you can. Where they differ, you have found something worth writing down.

### 3.2 A short example (made up)

Interview, Imran: *"Orders come in by text. I put them on the whiteboard."*

Observation, a half hour later, from your notes:

```text
14:12  Imran reads a text from cafe A on his phone; writes "A: 20 sour" on whiteboard.
14:15  Phone buzzes: voicemail. Listens. Pauses. Writes "B: 12 rye (call back? maybe 18)".
14:19  Opens a paper pad by the till; reads a note in Tomas's handwriting; adds "+6 baguette, cafe C".
14:26  Counts whiteboard totals with a calculator; crosses out and rewrites three numbers.
14:45  Photographs the whiteboard and sends the photo to Rosa.
```

What the observation adds: "by text" was one of at least four channels (text, voicemail, paper pad, driver's notes). The whiteboard is the system of record. There is a daily deadline (the photo at 14:45). A number was uncertain ("maybe 18") and was passed on anyway. None of these appeared in the interview answer, and each is a candidate for a cost.

### 3.3 Writing good observation notes

- **Timestamp** each line. It shows the sequence and the delays.
- **Nouns and verbs.** What objects move (texts, notes, photos, totals)? Who touches them? How many hand-offs?
- **Quote exactly**, in quotation marks, when someone says something important.
- **Keep interpretation separate** from observation. Put "I think" items on their own lines, and check them with the person ("Did I get that right?"). That check is the interpretation principle in action.
- **Mark uncertainty.** "Maybe 18" is a fact about uncertainty; do not tidy it away.
- **Do not fix anything while watching.** You are there to learn, and a suggestion halfway through changes what you see.

## 4. Asking well in the interview (a reminder)

The three Mom Test rules from Week 1 apply to every conversation in the lab:

1. Talk about the customer's life, not your idea.
2. Ask about specific past events, not hypotheticals ("Would you ever ...?").
3. Talk less. Your talk share should stay at or below about 40%.

Weak and strong versions, for the bakery:

| Weak (hypothetical or leading) | Stronger (specific, past, open) |
|---|---|
| "Would an online ordering page help you?" | "Tell me about the last time an order arrived after you had started mixing." |
| "Do you waste a lot of bread?" | "What did you do with the unsold bread on Tuesday?" |
| "Wouldn't it be better if the cafes sent orders in one place?" | "Show me where the orders came from yesterday." |

**Confirm understanding back** near the end: "So the numbers on the whiteboard come from four places, and Rosa decides by three o'clock. Did I miss anything?" It is both a rubric item and the best error check you have.

## 5. The problem statement

A **problem statement** is a short written description of a problem, written so that the person who has it would recognise it, and so that a stranger could read it in two minutes and know what is wrong. It is *not* a solution, a feature list or a project plan. Intercom's guidance on problem statements makes the same point: describe the customer's need, the motivation, and the pain of the status quo, not your idea of the fix.

Structure used in this program:

1. **User.** Who has the problem? A role and a name or description, not "stakeholders".
2. **Decision they make.** What do they have to decide, and when? The decision is what makes the problem matter. Information problems only count if someone makes a worse decision because of them.
3. **Current workaround.** What do they do today to get by? Include tools, steps and hand-offs you observed.
4. **Cost of the problem.** What does it cost: time, money, errors, risk, stress? Give numbers where you can, with their source. Mark any estimate as an estimate.
5. **Evidence.** What you saw and heard, with a quote or two. Without evidence a problem statement is an opinion.
6. **What is not known.** One or two open questions. This keeps you honest and sets up the next conversation.

**No solution.** Do not name a tool, a feature, an app, a model or any technology that would solve it. The words "dashboard", "app", "AI", "automate" and "chatbot" are warnings: each already contains an answer.

### 5.1 A worked example (made up)

*Weak:* "Tidewater Bakery needs an online order form so cafes can place orders directly."

Why it is weak: it names a solution (an online form) that nobody has shown to be right; it does not say whose problem it is or what it costs; it cannot be wrong, so it cannot be tested. It also skips Hannah, the blocker.

*Stronger:*

```text
PROBLEM STATEMENT: Tidewater Bakery, daily dough decision
Prepared by: <you>   Date: <date>   Basis: one observed afternoon + three short conversations (made-up example)

User:      Imran Reyes (head baker) collects the orders; Rosa Delgado (owner) decides.
Decision:  By 15:00 each day, how many loaves of each type to mix for tomorrow morning.
Today:     Imran collects cafe orders from four places (text, voicemail, a paper pad
           filled in by the driver, and orders given at the door), writes totals on a
           whiteboard, recounts by calculator, and photographs the board at about
           14:45. Rosa adds a cushion of "about ten percent" by feel.
Cost:      On the three days we checked (invented figures), the bakery binned 31, 24
           and 40 loaves, and turned away two late orders (estimate: each lost order
           is worth about 12 loaves). At about $1.10 ingredient and labour cost per
           loaf (invented), the binned bread alone is roughly $105 over three days.
           Time: Imran spends about 40 minutes a day collecting and recounting
           (observed 14:12 to 14:45 this afternoon).
Evidence:  "The whiteboard is the real system." (Imran). "I never know if B means
           twelve or eighteen." (Rosa).
Not known: Whether late orders ever arrive after 15:00 and what happens to them;
           whether Hannah's cafes could change how they send orders.
```

Check it against the list: user (named roles), decision (what and by when), workaround (four channels, whiteboard, recount, photo, cushion), cost (loaves, dollars, minutes, with figures marked invented), evidence (two quotes), unknowns (two), and **no solution**. A reader can disagree with any line, which is the point: it is testable.

Do the arithmetic where you quote a figure. (31 + 24 + 40) loaves × $1.10 = 95 × 1.10 = $104.50, written as "roughly $105". Showing sums lets the customer correct your assumptions.

### 5.2 A checklist before you hand in

- Could the user read it and say "yes, that is my problem"?
- Is there a decision, with a time or frequency?
- Is the current workaround described as *steps and tools*, not as "manual process"?
- Does every number have a source or a label (observed, told, estimate)?
- Does it avoid every solution word (app, tool, dashboard, AI, automate)?
- Is it one page and readable in about two minutes?
- Does the stakeholder map name at least one blocker or say why you could not find one?

## 6. The rubrics: R1 and R2

You are scored on a four-level scale, each rating tied to something you said or wrote:

| Level | Name |
|---|---|
| 1 | Not evidenced |
| 2 | Partial |
| 3 | Demonstrated |
| 4 | Strong (senior-like) |

These rubrics are **formative**: they exist to give you feedback, not to decide gates. The program's pass line for these labs is 3 ("Demonstrated").

**R1: discovery interview** (the program plan's wording): asked about specific past events; surfaced or probed the underlying problem; learner talk share <= ~40%; confirmed understanding back; did not pitch a solution.

**R2: scope document / PR-FAQ** (the research note the plan draws on lists these criteria): user, decision, and success metric named and measurable; constraints (data, security, systems, people) explicit; out-of-scope and riskiest assumption stated; answer-first, readable in 2 minutes; options with trade-offs, recommendation.

R2 was written for scope documents, which you write in Week 3. For this week's problem statement, the plan's pass test is simpler: the statement **names user, decision and current workaround**, and **no solution is proposed**. The R2 items "answer-first" and "readable in two minutes" and "decision and metric named" apply now; "options with trade-offs, recommendation" does not (that is Week 3). If you are unsure, ask the instructor which items are marked.

### 6.1 Self-scoring example for R1 (made up)

Suppose your recording of the interview shows these facts:

```text
- 6 of 9 questions were about a specific past event ("last Tuesday", "yesterday").
- 3 were hypothetical ("would you like...").
- You said "so the real issue is the whiteboard" and the person agreed (probe).
- Talk share measured from the recording: 52%.
- You summarised back at the end.
- You mentioned a "simple app" once, near the end.
```

A fair self-score: specific past events, 3 (most were past, three were not); underlying problem probed, 3; talk share, 2 (above the ceiling of about 40%); confirmed back, 3; solution pitch, 2 (one mention). Overall, some criteria are below 3, so the plan's line "R1 >= 3" is not yet met. What would you change in a retry? Replace the three hypotheticals with past-event versions, cut your talk time, and never name a solution.

Scoring yourself first trains you to hear your own interview the way the assessor will.

## 7. The retry rule

Every graded Customer Lab allows **one retry within two working days of feedback**. The **delta** (the improvement between attempt one and attempt two) is what is graded. Retries are short (30 minutes) and are scheduled for you:

- **Monday 09:00 to 09:30:** re-run the Week 1 discovery call with the feedback applied.
- **Friday 15:15 to 15:45:** revise the problem statement after written feedback on Wednesday's version.

How to prepare so the delta is visible:

1. Read the feedback and pick **two or three points** you will change. Do not try to fix everything.
2. Write them down *before* the retry in this form:

```text
Feedback point:      "Three hypothetical questions" / "Statement names a tool"
What I will change:  Replace each with "tell me about the last time ..."
How you will see it: Count of past-event questions: from 6/9 to at least 8/9
```

3. After the retry, check each line honestly: **kept, partly kept, or missed**, with evidence (a timestamp, a quote or a changed sentence).
4. Do not resubmit the same text with cosmetic edits. A rewrite of one sentence that removes a solution word is a real change. Re-ordering paragraphs usually is not.

A retry is a normal part of the program, not a penalty. Using it well is what the grade rewards.

## Common mistakes and how to avoid them
- **Writing a project brief instead of a problem statement.** If it has a deliverable, a scope or a technology, it is not one.
- **Hiding a solution in the wording.** Words like "needs a dashboard", "should be automated" and "needs a chatbot" give the answer away. Rewrite as the need.
- **Treating the map as an org chart.** Roles follow the decision.
- **Stopping at the first stakeholder.** Ask "who else would have to agree?"
- **Skipping the unknowns.** Say what you do not yet know.
- **Quoting a cost with no source.** Label it observed, told or estimate, and show the arithmetic.
- **Trusting the interview over what you saw.** Where they differ, trust and record the observation, then ask about it.
- **Talking too much.** The recording will show your share.
- **Retrying without a change plan.** Write the two or three changes first.
- **Using real customer or personal details.** Everything in this program is synthetic; keep it that way.

## Try it yourself
1. **Map a made-up business.** Choose a small business you know as a customer (a market stall, a gym, a school office). Write a five-row stakeholder table with one person for each of the four roles plus one unknown. A good answer has evidence next to each name and lists what you still need to learn.
2. **Notes from a real five minutes.** Watch a colleague or family member do a routine task for five minutes (making coffee, filing a form, packing a bag). Write timestamped notes in nouns and verbs. A good answer includes at least one step they did not mention when you asked them first, and keeps interpretation on separate lines.
3. **Strip the solution.** Rewrite these as problem statements with no solution: "The clinic needs an online booking app." "Our warehouse needs a barcode scanner system." A good answer names a user, a decision, a workaround and a cost for each, and uses no tool word.
4. **Score and plan a retry.** Pick your own Week 1 call notes or a practice interview. Score it against the R1 line, then write a three-line change plan in the section 7 format. A good answer's third column is measurable (a count, a percentage, a quote).
5. **Do the arithmetic.** A shop throws away 14 pastries a day, each costing $0.70. How much is that in a 26-day month, and what do you need to know before calling that a cost of the problem? A good answer computes 14 × 0.70 × 26 = $254.80 and then asks whether 14 is typical, what the pastries cost to make and what would otherwise have been sold.

## Self-check
1. Name the four stakeholder roles and give a question that finds each.
2. Why can the same person be several roles?
3. What can observation show that an interview may miss?
4. What are the parts of the problem statement used in this program?
5. Name two words in a draft that suggest it contains a solution.
6. What are the criteria of R1 as written in the plan?
7. What is the retry rule, and what is actually graded on the retry?
8. Why should you write down your intended changes before a retry?

<details>
<summary>Answers</summary>

1. Decider (who can say yes, or controls the money?), affected (who does the work or lives with the result?), blocker (who could stop it, who would be unhappy?), influencer (whose opinion does the decider seek?).
2. Roles describe a person's relationship to the decision. In a small organisation one person can decide, do the work and block a change.
3. The real order of steps, tools used, workarounds and hand-offs that people no longer notice or mention.
4. User, decision they make, current workaround, cost of the problem; plus evidence and what is not yet known. No solution.
5. Any of: app, tool, dashboard, automate, AI, chatbot, platform, system (when it names the answer).
6. Asked about specific past events; surfaced or probed the underlying problem; learner talk share <= ~40%; confirmed understanding back; did not pitch a solution.
7. One retry within two working days of feedback. The change (delta) between the attempts is graded.
8. It makes the change visible and checkable, and stops you from making only cosmetic edits.
</details>

## Glossary
- **Stakeholder:** anyone with an interest in the work or whose cooperation you need.
- **Decider:** the person who can say yes or no, or controls the money.
- **Affected (user):** the person who does the work or lives with the result.
- **Blocker:** a person or group who can stop a change.
- **Influencer:** someone whose opinion shapes the decider.
- **Contextual inquiry:** observing and interviewing people in their normal work setting.
- **Workaround:** what people do today to get the work done despite the problem.
- **Problem statement:** a short, solution-free description of whose problem it is, the decision, the workaround and the cost.
- **Delta:** the improvement between attempt one and attempt two.
- **R1 / R2:** the program's discovery-interview and scope-document rubrics.
- **Formative:** feedback for learning, not a pass or fail decision.

## Further reading
- https://www.nngroup.com/articles/contextual-inquiry/ : the four principles of contextual inquiry, and where the method is strong or weak.
- https://www.nngroup.com/articles/stakeholder-analysis/ : a clear, practical stakeholder-mapping method (power, interest, attitude) and why to revisit the map.
- https://www.intercom.com/blog/how-to-write-problem-statements : why a problem statement describes the need and pain, not the solution, with a worked contrast.

## How this connects to your lab
In `W2-L7` (Wednesday, 1.5 h, plus a 0.5 h retry on Friday) you play the discovery lead for a customer. You will watch a role-played observation of the warehouse supervisor, speak with a second persona, and then produce a stakeholder map and a one-page problem statement. The plan's pass criteria are: R1 >= 3; the problem statement names the user, the decision and the current workaround; and no solution is proposed. On Monday you also retry your Week 1 call, graded on the delta. Use the structure from this chapter, but build everything from what *you* see and hear in the lab, not from the bakery. This chapter does not tell you what the customer's problem is, and no example here is the answer to the lab.
