# Customer Craft 3: Scope Documents, PR/FAQ and Negotiating a Change

> Week 3 · Topic W03-T11 · Read before Friday 10:00 (project block P1-M2) and again before the 13:15 Customer Lab · About 45 min to read

## What you will learn

- How to write answer-first, using the Minto pyramid and the SCQA opening, so a busy reader gets your recommendation in the first two lines.
- What a PR/FAQ is, how the "working backwards" idea works, and where its critics say it falls short.
- What a one-page scope document must contain, and how each element maps to the R2 rubric you will be graded on.
- What a scope written as a *solution description* looks like, side by side with a good one, so you can recognise the difference in your own draft.
- How to handle a change request in the middle of a session: name the trade-off, offer a staged option, and escalate instead of silently absorbing it (the R6 rubric).

## Why this matters for a Forward Deployed Engineer

Picture an FDE who has just finished a good discovery call with a small veterinary group. The owner asked for "a mobile app". The FDE understood the real problem (empty appointment slots) and spent the weekend building a thoughtful design. On Monday the FDE sent a four-page document that begins with the architecture. The owner read the first paragraph, saw "microservices", and forwarded it to a nephew who "does computers". Two weeks later the project was either cancelled or had grown to include everything the nephew suggested. Nothing in the engineering was wrong. The *writing* failed: no decision was requested, no limit was set, and nobody could say what "done" meant. In the field, the one-page scope is the most reusable thing you produce, because it is the document you point to when someone says "I thought it would also...". This chapter teaches you to write one and to defend it politely.

## Before you start

- You have done a discovery interview and know the difference between a customer's stated ask and the problem behind it ([W01-T10](W01-T10_customer-craft-1-what-an-fde-is-and-the-mom-test_LEARNER.md)).
- You have written a one-page problem statement that names a user, a decision and a current workaround, with no solution in it ([W02-T13](../week-02/W02-T13_customer-craft-2-stakeholder-maps-and-problem-statements_LEARNER.md)). The scope document in this chapter *builds on* that statement. If yours was weak, re-read it first.
- You have seen what is cheap and what is expensive to build on AWS this week, so you can say honestly what a design costs (see [W03-T03](W03-T03_terraform-modules-state-and-the-whole-stack_LEARNER.md) and [W03-T04](W03-T04_ecs-fargate-behind-an-alb_LEARNER.md)).

This chapter has no AWS commands, so there is nothing to tear down. Every example is fictional, including the veterinary group (Orchard Lane Veterinary Group), its people, and every number. The worked scope document below is for a *different* customer from the one you will write for in the lab, on purpose: you should borrow the method, not the content.

## 1. Answer first: the Minto pyramid and SCQA

### The problem with "chronological" writing

Most new writers write in the order they thought: here is the background, here is what I found, here is what I tried, and, at the end, here is what I recommend. That is the order of *discovery*. A reader with two minutes wants the order of *decision*: what do you want me to decide, why, and what happens next.

Barbara Minto, a consultant at McKinsey & Company, developed a method in the 1970s to teach new consultants this habit, and published it as *The Pyramid Principle* in 1985 (as summarised in the BetterUp article listed under Further reading). The core idea is called **answer first** (also known as BLUF, "bottom line up front"): lead with your conclusion.

### The pyramid

```text
                    +--------------------------+
                    |   THE ANSWER (one line)  |   <- governing thought: what you recommend
                    +------------+-------------+
          +-----------------+----+------------+-----------------+
          | Reason 1        | Reason 2        | Reason 3        |   <- 3 or 4 key points,
          | (why / how)     | (why / how)     | (why / how)     |      each answering the
          +--------+--------+--------+--------+--------+--------+      reader's "why?"
                   |                 |                 |
              evidence          evidence          evidence       <- numbers, quotes, facts
```

Three rules:

1. **Top-down.** The answer sits at the top. Everything below supports it.
2. **Group like with like.** The reasons under any point should be of one kind (three reasons, three risks, three steps), and ideally not overlap while together covering the ground (the "MECE" idea in the Minto literature: mutually exclusive, collectively exhaustive).
3. **Each level answers the question the level above raises.** If your answer is "start with a text-message reminder", the reader asks "why that?", so the reasons below must answer exactly that.

### SCQA: the opening that earns the answer

**SCQA** stands for Situation, Complication, Question, Answer. It is a short story shape for the first lines of a document:

| Part | Job | Example (fictional) |
|---|---|---|
| **S**ituation | State what the reader already agrees is true | "Front-desk staff at Eastgate clinic phone owners the day before each appointment." |
| **C**omplication | The change or problem that makes the situation unstable | "Even so, about one in eight appointments is missed, and each missed slot is lost revenue." |
| **Q**uestion | The question the reader now has | "Can we reduce missed appointments without adding front-desk work?" |
| **A**nswer | Your recommendation | "Yes: send an automatic text reminder 24 hours before each visit; pilot it at one clinic for four weeks." |

For a short document you can compress S, C and Q into one or two sentences and put the A straight after. For a reader who already knows the situation (an IT lead living with the problem), skip S, and open with C and A.

### Worked rewrite

A buried-lede message (fictional, typical of a new FDE):

> Hi Dr. Okafor, following our call and my review of the appointment export, I looked into several approaches including email, SMS and voice, and also thought about the practice management system's capabilities. There seem to be some limitations in the export format which could affect timing. After comparing options, I think the best approach might be SMS, but we would need to check consent. Let me know your thoughts.

Problems: the recommendation is in the last third and hedged ("might"); no decision is requested; nothing measurable; no deadline.

The same content, answer first:

> **Recommendation: pilot an automatic text-message reminder at Eastgate for four weeks, starting Monday 12 January. I need one decision from you by Friday: may we check how many owner records have text consent?**
> Why: (1) it targets your actual loss, missed appointments (about 12% last quarter); (2) it works with the nightly export you already have, no system change; (3) it is cheap to try and easy to stop. Email and a voice assistant were considered; both are slower to test (details below).
> Risk: if fewer than 60% of owners have consented to texts, the plan changes. We check that first.

Notice what changed: the first line is the answer plus the ask; three reasons are grouped; the biggest risk is stated; and every sentence is something the reader can act on.

### Practical writing rules that serve a two-minute read

- One idea per paragraph, and the first sentence of each paragraph is its point.
- Use headings that are statements, not labels ("Pilot at one clinic" rather than "Scope").
- Numbers beat adjectives: "about 90 minutes a day" beats "a lot of time".
- Put detail below the line: an appendix is fine, as long as the page works without it.
- Reading speed: people read non-technical prose at roughly 200 to 250 words per minute [Unverified rule of thumb; no source was opened for this chapter]. So a document meant to be read in two minutes should be about 400 to 450 words, including headings. That is the budget for the one-pager in this chapter; count your words.

## 2. The PR/FAQ format and "working backwards"

### What it is

**PR/FAQ** is a document format Amazon uses to propose a product or initiative. Amazon's own description says teams use a process called **working backwards**: it "starts by defining the customer experience, then works backward until the team knows what to build." The main tool is the PR/FAQ, a written narrative with two parts:

1. **The press release (PR):** a short, customer-facing announcement written *as if the product already launched*. It states who the customer is, what problem they had, and what is now better, in plain language. In Amazon's description it is a few paragraphs, "always under one page."
2. **The FAQ:** the hard questions, from customers and from internal stakeholders (how much will it cost, how hard is it to build, what could go wrong, why not alternatives). In Amazon's description the FAQ is "five pages or less." It "covers the key details and assesses how costly and difficult the product will be to build."

Amazon's page also says length limits are deliberate: "length limits force clearer thinking, and ... extra length earns no credit". The document is reviewed in a meeting by stakeholders, goes through many drafts, and stays a "living document" even after approval.

### Why it helps a scope document

If you cannot write one honest sentence about what is better for the customer, you probably do not understand the problem yet. Writing the "launch announcement" first exposes that. Writing the FAQ forces you to face the awkward questions (cost, risk, limits) before the customer does. This pairs naturally with Minto: the press-release paragraph *is* an answer-first opening.

### A mini PR/FAQ for a scope

You are not writing a full Amazon-style PR/FAQ in this program. You write a **one-page scope in PR/FAQ style**. A workable layout:

```text
Title (the outcome, in the customer's words)
1. The answer (2-3 lines): what we will do, for whom, by when; and the one decision we need
2. The "press release" in 3 sentences: written as if it worked
      who had what problem -> what is now different -> the number that moved
3. The FAQ (the hard questions, short answers)
      - Who is the user and what decision do they make?
      - How will we know it worked? (metric, baseline, target, how measured)
      - What are the constraints? (data, security, systems, people, money)
      - What is NOT included?
      - What is the riskiest assumption and how do we test it first?
      - What are the options and which do we recommend?
4. Next step with an owner and a date
```

### The criticisms, so you hold the tool honestly

Writers who work with the method report some limits. These come from practitioner commentary and secondary summaries rather than independent studies [secondary sources; treated as signals, not proof]:

- **It front-loads definition.** It can over-define the product before you have tested the assumptions. The usual remedy is to name your **riskiest assumption** and test it first (that is why it is a required element of the scope document).
- **It can lock in a fixed end-state.** Treat the document as living; revisit it when you learn something, and say so in the document.
- **It is slow if over-used.** For a small engagement, one page is the cap. Do not write ten drafts.
- **It over-simplifies learning goals** (the note in the plan's resources). A press release says "customers are delighted", yet the real question is often "what do we need to learn?". Your FAQ should therefore contain an explicit "what we do not yet know" line.

The program teaches this one template, plus answer-first writing, and does not teach other planning frameworks. Practise one tool until it is automatic.

## 3. What a one-page scope must contain

The R2 rubric ("scope document / PR-FAQ") is your checklist. The plan states its criteria this way:

- **user, decision and success metric named and measurable**
- **constraints (data, security, systems, people) explicit**
- **out-of-scope and riskiest assumption stated**
- **answer-first and readable in 2 minutes**
- **options with trade-offs and a recommendation**

The lab requires level 3 ("Demonstrated") or better on *every* criterion. Here is each element and how to write it.

### 3.1 User, decision, and a measurable success metric

- **User**: a role, with a name if possible ("Eastgate front-desk staff and the clinic manager"). Not "the business".
- **Decision**: what the user decides or does differently with the output. A tool without a decision is a report nobody needs. Example: "the clinic manager decides each Friday whether to roll out to more clinics."
- **Success metric**: a number that can be wrong. A complete metric has four parts: *what* is measured, a **baseline** (today), a **target**, and *how and when* it will be measured. "Improve efficiency" fails; "no-show rate from about 12% to 8% or lower over four weeks, measured from the appointment system's status field against the previous four weeks" passes.
- If you do not have a baseline, say so: "baseline not yet measured; the first deliverable is to measure it." That is honest and testable.

### 3.2 Constraints: data, security, systems, people

Write one line for each of the four categories, even if the line is "none known; to be confirmed with X".

| Category | Questions to ask | Example line |
|---|---|---|
| **Data** | What data is used? Where does it live? Who owns it? Is it personal? | "Only first name, phone number and appointment time leave the practice system." |
| **Security / compliance** | Consent? Retention? Who may access? Regional rules? | "Owners must have given text consent; opt-out honoured at once." |
| **Systems** | What can we connect to? API, export, nothing? | "Nightly CSV export only, no API." |
| **People and money** | Who can help, how much time? Budget cap? | "Clinic manager 2 hours a week; no IT staff; $300 a month cap." |

A constraint you discover *after* design is a surprise; the table is a prompt to discover them early. Where you are guessing, mark "assumption" so the reader can correct you.

### 3.3 Out of scope: the line that protects everyone

An **out-of-scope list** states what you will *not* do, and (better) when it might be revisited. It does three jobs: it stops quiet growth, it surfaces mismatched expectations early ("I assumed it included payments"), and it gives you something to point to calmly later. Write it as a list of specific, tempting things, each with a reason or a revisit trigger:

- "Free-text or chat replies: revisit after the pilot."
- "Other clinics: the roll-out decision follows the pilot."

A list that says "anything not described above" is not a list. Aim for four to six items that someone could actually have wanted.

### 3.4 The riskiest assumption

Every plan rests on things you believe but have not shown. The **riskiest assumption** is the one that, if false, makes the plan fail, and which you can cheaply test early. Choose by asking: "If this turned out to be wrong, what would we regret building?" Then state: the assumption, how you will test it, by when, and what you will do if it fails.

Good: "Most Eastgate owners have given text consent and have a mobile number. Test: count them in week one. If under 60% [example threshold], we switch to option B."
Bad: "The customer will be happy." (Not testable.)

This is also your best defence against the "front-loading" critique in section 2: you plan to *learn* first.

### 3.5 Options with trade-offs, and a recommendation

Give two or three options, each with a one-line trade-off on the dimensions the reader cares about (time, cost, risk, fit with the metric), then **recommend one and say why**. Include the customer's original ask as one option if it differs from what you recommend, and be fair to it. A table works well:

| Option | What | Cost / time | Fit to metric | Main risk |
|---|---|---|---|---|
| A | ... | ... | ... | ... |

Customers rarely object to being given a recommendation; they object to being handed a menu with no opinion.

### 3.6 Answer-first and the two-minute read

Everything above must fit into roughly one page: about 400 to 450 words. The tools for that: tight sentences, a table in place of paragraphs, numbers in place of adjectives, details moved to an appendix. Read it aloud; if it takes more than two minutes, cut.

### 3.7 The next step

End with one concrete next step, an owner and a date. A document with no next step is a report. (This also appears in the R6 rubric as "customer left with a concrete next step".)

## 4. A poor scope and a good scope, side by side

The following is fictional. Customer: **Orchard Lane Veterinary Group**, six clinics. The owner asked for "an app". The real problem, found in discovery: missed appointments ("no-shows") cost revenue, and front-desk staff spend about 90 minutes a day phoning owners the day before.

### 4.1 A poor scope (a solution description)

> **Project: Orchard Lane Smart Engagement Platform**
> We will build a cloud-based, AI-powered appointment platform using a microservices architecture on AWS. The platform will include a React web dashboard, an SMS gateway integration, a PostgreSQL database and a machine-learning model that predicts no-shows. It will send reminders automatically and provide rich analytics. Phase 1 will deliver core functionality and further phases will add additional features as needed. Timeline: about four weeks. The system will be scalable, secure and user-friendly.

Why this fails the R2 criteria:

| R2 criterion | What happened |
|---|---|
| User, decision, measurable success metric | No user named; no decision; "rich analytics" and "user-friendly" cannot be wrong |
| Constraints explicit | "secure" is a hope, not a constraint; no data, consent, systems or people stated |
| Out-of-scope and riskiest assumption | "Further phases will add features as needed" is the opposite of a limit; no assumption stated |
| Answer-first, two-minute read | The first line is a project name; the "answer" is a technology list; no decision is asked of the reader |
| Options with trade-offs and a recommendation | One solution, no alternatives, no cost |

A useful test to apply to any draft: **"what would make this wrong?"** If a plan cannot be shown wrong, because it names no number, no assumption and no limit, it is a description of enthusiasm, not a scope. The poor scope above could not be wrong after four weeks: whatever got built, it would still be "phase 1".

A second test: **delete every technology name**. If nothing meaningful remains, the document was a solution description. (The good scope below keeps almost all its content.)

### 4.2 A good scope (about 390 words, counted with `wc -w`)

> **Cut missed appointments at Eastgate: text each owner a reminder 24 hours before the visit**
>
> **Answer.** We recommend an automatic text-message reminder with a one-tap confirm or cancel reply, sent from the nightly appointment export, piloted at the Eastgate clinic for four weeks from Monday 12 January. Decision needed from the clinic manager by Friday: may we check how many owner records have text consent?
>
> **Why now.** Front-desk staff phone owners the day before each visit, about 90 minutes a day, and about 12% of appointments are still missed (clinic manager's figure from last quarter's calendar; not yet independently checked). Can we cut missed appointments without adding front-desk work?
>
> **User and decision.** Front-desk staff see who has confirmed. The clinic manager decides each Friday whether to extend to the other five clinics.
>
> **Success metric.** Missed-appointment rate at Eastgate falls from about 12% to 8% or lower over the four-week pilot, measured from the practice system's appointment status against the previous four weeks. Confirmation phone calls fall by at least half (staff tally).
>
> **Constraints.** *Data:* only first name, phone number and appointment time leave the practice system; no clinical notes. *Security:* owners must have consented to texts; opt-out is honoured on the next message. *Systems:* the practice system offers a nightly CSV export and no API, so appointments booked less than 24 hours ahead get no reminder. *People and money:* clinic manager 2 hours a week; no IT staff; messaging and hosting capped at $300 a month.
>
> **Out of scope** (revisit after the pilot): free-text or chat replies; rescheduling by text; payments; languages other than English; other clinics; any change to the practice system.
>
> **Riskiest assumption.** Most owners have a mobile number and consent on file. We test this in week one; if under 60%, we switch to option B.
>
> **Options.** *A (recommended):* text reminder with confirm or cancel. Cheapest fast test of the metric; limited by the nightly export. *B:* email reminder only. Lowest cost; the clinic says owners rarely read email in time (assumption). *C:* full AI receptionist (voice and chat), the original ask. Needs a practice-system API that does not exist; three months or more; cannot be measured in four weeks. We recommend A because it tests the riskiest assumption soonest and is easy to stop.
>
> **Next step.** Clinic manager approves the consent check by Friday; pilot starts Monday 12 January.

(The text above is about 390 words, counted with `wc -w` on the plain text. Count your own draft the same way.)

Annotated against R2:

- **User, decision, metric:** named; metric has baseline, target and method.
- **Constraints:** four categories each present, with the consequence of the systems constraint stated.
- **Out of scope and riskiest assumption:** both present and testable; the out-of-scope list holds things someone could actually want.
- **Answer-first, two minutes:** the first paragraph is the recommendation and the ask; about 390 words.
- **Options with trade-offs and a recommendation:** three options, including the customer's original ask treated fairly, with a reasoned recommendation.

Things to notice that go beyond the checklist:

- Every number carries its source or is flagged ("not yet independently checked").
- The constraint on the export has a *consequence* the customer needs to know (late bookings get no reminder). Surfacing a limit in the plan is better than letting the customer discover it in week two.
- The document asks for one decision. A scope that asks for nothing gets nothing.
- "Option C" exists because the customer asked for it. Ignoring the original ask feels dismissive; comparing it fairly earns trust.

### 4.3 A checklist for your own draft

1. Could someone who has not met us act on it after reading only the first three lines?
2. Is there a number I could be proven wrong on?
3. Is there a sentence beginning "We will not..."?
4. Can I point to the paragraph that names the assumption most likely to be false?
5. Is there at least one option I am recommending *against*, treated fairly?
6. Did I delete technology names without losing the meaning?
7. Under 450 words, read aloud in two minutes?

## 5. Negotiating a change request in the middle of a session

Scope documents survive first contact with a customer for about a day. Then someone says, "Great, and can it also...?" Your reaction in that moment is what the R6 rubric ("expectation management / bad news") measures. Its criteria, per the program's research notes, are:

- **raised early**
- **options and a recommendation**
- **owned the issue without blame or overpromise**
- **customer left with a concrete next step**

[These R6 criteria are taken from the program's customer-skills research notes; the plan itself only names R6.]

### The three wrong responses

| Response | Sounds like | Why it hurts |
|---|---|---|
| **Silently absorb it** ("sure, no problem") | "Yes, we can add that." | The schedule and cost did not move, but the work did. You will miss the date, and the customer will not know why. You also taught them that asks are free |
| **Flat refusal** | "That's out of scope." | Correct and unhelpful. The need behind the ask is still real; you ended the conversation |
| **Defensive over-explaining** | "Well, the system was designed so that..." | Turns a business conversation into a technical lecture and sounds like blame |

### The four-step response

1. **Understand the need underneath.** Ask one question: "What would that let your team do that they cannot do now?" The change request is usually a solution to a problem you have not heard. Sometimes the need is already met by the plan; sometimes there is a much smaller way.
2. **Name the trade-off, in the customer's units.** Time, money, risk, and what moves out of the plan. "Adding two-way rescheduling means connecting to the practice system, which has no API, so it is six or more weeks and puts the pilot's four-week measurement at risk. Or we keep the date and leave it out." Be specific; vague warnings get ignored.
3. **Offer a staged option: now, next, later.** Rarely is the answer "yes" or "no". Show a way to get part of the value sooner or later:
   - *Now (inside the current scope):* the cheapest approximation that needs no new work.
   - *Next (after the first milestone):* the change as a small, defined follow-on.
   - *Later (needs something we do not have):* what would have to be true first.
4. **Escalate rather than silently absorb.** Changes to budget, date, or what the customer's own people must do are not yours to approve alone. Say who decides, and bring them a written, one-paragraph decision: the ask, the options, your recommendation. In a real engagement that is the sponsor or budget owner on the customer side and your own lead on yours. Then **record the outcome**: add it to the scope page's change log or its out-of-scope list so the decision is visible.

> **Escalate** means "take this decision to the person who owns it, with options and a recommendation". It is not "pass the problem upward" and not "I'm not allowed". Done well it makes you look more senior.

### Worked example (fictional)

Setting: day two of the Orchard Lane pilot kickoff. The clinic manager, Dr. Okafor, has just read the scope and says: "This is great. Can owners also reschedule by text? And let's launch all six clinics by the end of the month."

**What a weak response looks like:**

> "Sure, I'll look into it." *(silent absorb; two commitments made, neither examined)*

**A strong response** (one speaker's lines; the structure matters more than the exact words):

> **Need first.** "Let me check I understand: the goal is fewer empty slots, and an owner who cannot make it should be able to move the visit without phoning. Is that right?"
>
> **Trade-off.** "Two different asks, so two answers. Rescheduling by text means our reminder system has to change appointments in your practice system. That system only gives us a nightly file, no way to write back, so true rescheduling is a six-week-plus project and it would put our four-week measurement at risk. Launching all six clinics by month end means five clinics start without a consent check, and if consent is low our message goes to few owners."
>
> **Staged option.** "Here is a way to get most of the value sooner. *Now:* the reminder carries a line, 'Reply C and we will call you to reschedule', which goes to the front desk as a list each morning. No new system. *Next:* once the pilot shows the number, we plan a two-clinic extension. *Later:* automatic rescheduling, once the practice-system vendor can give us an API. I would recommend that order."
>
> **Escalation.** "The six-clinic date changes the budget and which staff are involved, and that is a decision for you and Ms. Reyes as the budget owner. I will send you a one-paragraph summary of these options today, so you can take it to her. Can we agree to decide on Thursday?"
>
> **Next step.** "Meanwhile I'll update the scope page so 'rescheduling by text' and 'other clinics' show as 'decision pending, Thursday'."

Mapped to R6:

| R6 criterion | Where it appears |
|---|---|
| Raised early | The conflict with the measurement window is named immediately, not at week three |
| Options and a recommendation | Now / next / later, with a stated preference |
| Owned without blame or overpromise | "Our system would have to change"; no blaming the vendor or the customer; no promise of a date for rescheduling |
| Concrete next step | Summary email today, decision on Thursday, scope page updated |

### The follow-up message (put it in writing the same day)

> **Subject: Two changes you asked for: options and a decision for Thursday**
> Dr. Okafor, thank you for the quick read. Summary of the two requests.
> **Recommendation:** keep the four-week Eastgate pilot as scoped; add a "reply C to be called" line now; extend to two more clinics after the pilot; revisit automatic rescheduling when we have an API.
> **Why:** rescheduling needs write access we do not have (six-plus weeks, puts the pilot's measurement at risk); six clinics by month end skips the consent check that our riskiest assumption depends on.
> **If you prefer six clinics sooner:** possible, at higher cost (about two additional weeks of setup) and with the consent risk unmeasured. That would need Ms. Reyes' approval of the budget cap.
> **Next step:** please confirm which option on Thursday. I will update the scope page with whichever is chosen.

[The cost of two additional weeks is an invented illustration.]

Notice: it starts with the recommendation, it states the consequence of the alternative honestly, and it asks for one decision.

### Bad news is the same skill

The same four elements apply when *you* bring bad news (a date will slip, a dependency failed). Raise it as soon as you know. Bring options and a recommendation. Own it without blame ("we underestimated the export format") and without overpromising ("we now expect Friday, and I will tell you by Wednesday if that changes"). Leave the customer with a concrete next step. Silence while you try to fix it alone is the common failure.

### In the lab

Mid-session, a stakeholder will raise a change request. You do not need to improvise a new technique. Run the four steps, say the trade-off in numbers, offer *now / next / later*, say who must decide, and write the outcome into your scope page's out-of-scope list or change log.

## Common mistakes and how to avoid them

| Mistake | What it looks like | Fix |
|---|---|---|
| Solution description | Opens with architecture and technology | Start from the user, the decision and the number; delete technology names to test |
| Buried lede | Recommendation in the last paragraph | Move the answer into the first two lines; add the ask |
| Unmeasurable success | "Improved efficiency", "better experience" | Baseline, target, how measured, by when |
| Hedging | "I think it might possibly..." | State your recommendation; put the uncertainty in the *assumption* line |
| Empty out-of-scope list | "Anything not above" | Four to six specific, tempting things, each with a revisit trigger |
| Vague riskiest assumption | "The customer will adopt it" | A testable claim with a test, a date and a fallback |
| One option only | No comparison | Two or three options, including the customer's original ask, and a recommendation |
| Over-long | Three pages, appendix in the body | 400 to 450 words; details below the line |
| Silent absorption of a change | "Sure!" | Trade-off, staged option, escalate, record |
| Blaming | "The vendor's system is limited" | Describe the constraint neutrally and own the plan |
| No next step | The document just ends | Owner and date |
| Hiding bad news | Waiting for a fix | Raise early with options |

## Try it yourself

These are practice exercises, not the graded lab. Use Orchard Lane or invent another small customer.

1. **Rewrite a buried lede.** Take this: "After reviewing the logs and the architecture and talking to the team, and considering the cost of the options, I have concluded that we should probably move the nightly job to run at 2 a.m. instead of midnight because of a conflict with the backup." Rewrite it in two lines: answer first, with the ask. *A good answer* starts with "Recommendation: move the nightly job to 2 a.m." and gives the reason (backup conflict) and what you need (approval by a date).
2. **Test a metric.** For each, say what is missing, then fix it: (a) "Make onboarding faster." (b) "Reduce errors." *A good answer* adds a baseline, a target, a measurement method and a time window, for example "median time from signup to first completed task from 3 days to 1 day, measured from the event log over 30 days".
3. **Write the out-of-scope list.** For Orchard Lane's pilot, list five things the owner might reasonably assume are included. *A good answer* lists specific features (rescheduling, payments, other languages, other clinics, a staff dashboard) and gives each a revisit trigger.
4. **Find the riskiest assumption.** For the good scope in section 4.2, imagine one of its assumptions fails. Which would hurt most, and what is the cheapest test? *A good answer* picks consent and mobile numbers (or confirm-rate), and proposes a one-week count before building anything.
5. **Run the four steps.** A stakeholder says "can you add a customer-facing dashboard to the pilot?" Write the four-step response in under 200 words: need, trade-off, now/next/later, escalate. *A good answer* asks what decision the dashboard would support, names a cost in weeks, offers a weekly summary email as the *now* option, and names who decides.
6. **Time yourself.** Take a one-page document you wrote this month (your Week 2 problem statement is fine) and read it aloud with a stopwatch. *A good answer*: you know your reading time and your word count, and you cut at least one paragraph.

## Self-check

1. In the Minto pyramid, what sits at the top, and what must each level below do?
2. What do the letters in SCQA stand for, and which part is your recommendation?
3. What are the two parts of a PR/FAQ, and what is a criticism of the method?
4. Name the five R2 criteria.
5. What four parts make a success metric "measurable"?
6. What is the purpose of an out-of-scope list, and why is "anything not mentioned" a bad one?
7. What makes an assumption the *riskiest* one?
8. A stakeholder asks for a big addition mid-session. Give the four steps, and say why "yes, sure" is wrong.
9. What does *escalate* mean in this context, and what should you bring?

<details>
<summary>Answers</summary>

1. The answer (governing thought) sits at the top. Each level answers the "why / how?" that the level above raises; groups at one level should be of one kind and cover the ground without overlapping.
2. Situation, Complication, Question, Answer. The Answer is your recommendation.
3. A press release (short, customer-facing, written as if launched) and an FAQ (the hard questions about cost, difficulty, risk). A criticism: it front-loads definition and can lock a team into a fixed end-state or over-simplify what must be learned; mitigate by naming the riskiest assumption and treating the document as living.
4. User, decision and success metric named and measurable; constraints (data, security, systems, people) explicit; out-of-scope and riskiest assumption stated; answer-first and readable in 2 minutes; options with trade-offs and a recommendation.
5. What is measured; a baseline; a target; how and over what period it is measured.
6. It prevents silent growth, surfaces mismatched expectations early, and gives you a calm reference point. "Anything not mentioned" names nothing that a person could have wanted.
7. If false, it breaks the plan, and it can be tested cheaply and early.
8. Understand the need; name the trade-off in time, money and risk; offer a staged now/next/later option; escalate to the person who owns the decision with a written recommendation, then record the outcome. "Yes, sure" absorbs unexamined work: the date and cost do not move but the work does.
9. Take the decision to whoever owns the budget, date or the customer's staff time, with the ask, the options and your recommendation, in writing. It is not passing the problem on.

</details>

## Glossary

- **Answer first / BLUF**: put the conclusion or recommendation at the start of a document.
- **Minto pyramid**: a structure with the answer on top, supported by grouped reasons and then evidence.
- **Governing thought**: the single main point at the top of the pyramid.
- **MECE**: mutually exclusive, collectively exhaustive; groups that do not overlap and together cover the topic.
- **SCQA**: Situation, Complication, Question, Answer; an opening shape for a document.
- **PR/FAQ**: a press release plus FAQ written before building; part of the "working backwards" approach.
- **Working backwards**: starting from the customer experience and working back to what to build.
- **Scope**: what is included in a piece of work, and by implication what is not.
- **Out of scope**: things explicitly not being done (now).
- **Riskiest assumption**: the belief that, if false, would break the plan.
- **Success metric**: a number with a baseline, target and method that shows the work succeeded.
- **Change request**: a request to alter the agreed scope.
- **Staged option**: delivering a change in steps (now, next, later).
- **Escalate**: take a decision to its owner with options and a recommendation.
- **Trade-off**: what you give up (time, money, risk, other scope) to get something else.

## Further reading

All URLs below were opened while writing this chapter, except where noted. The criticisms of PR/FAQ in section 2 come from search-result summaries of practitioner commentary, not from a page opened in full [Unverified].

- https://www.betterup.com/blog/minto-pyramid — a summary of the Minto pyramid, answer-first, MECE and SCQA; the source for the history cited above.
- https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes — Amazon's own description of working backwards and the PR/FAQ, including the length limits and the review process.
- https://managementconsulted.com/pyramid-principle/ — the pyramid / SCQA article named in the program's resources. The page returned an access error when opened for this chapter, so its content was not used; it is listed because the plan names it.
- https://modelthinkers.com/mental-model/amazons-working-backwards — a practitioner summary that includes critical views of the method. It appeared in search results and was NOT opened in full for this chapter [Unverified; secondary; read as opinion].

## How this connects to your lab

In Customer Lab 3 (`W3-L11`, Friday afternoon) you write a one-page scope for the Kestrel exception tracker, in PR/FAQ style, and negotiate it with the Kestrel IT lead and the COO. The plan's pass criterion is **R2 of at least 3 on every criterion, including out-of-scope and riskiest assumption; answer-first; readable in 2 minutes**. Mid-session the IT lead raises a change request; the rubric R6 describes what a good response looks like (raised early, options with a recommendation, owned without blame or overpromise, a concrete next step). Your inputs are your own notes: the discovery call, the stakeholder map and the problem statement you wrote earlier. This chapter gave you the method and a worked example for a different customer; the content of Kestrel's scope, and what you recommend, must come from your own evidence. The project milestone `P1-M2` that morning asks you to draft the architecture one-pager that names data stored, auth approach, backup and cost cap; the scope you write in the afternoon should be consistent with it. If your draft opens with architecture, re-read your Week 2 problem statement and ask yourself: "what would make this wrong?" The lab retry is on Monday of Week 4.
