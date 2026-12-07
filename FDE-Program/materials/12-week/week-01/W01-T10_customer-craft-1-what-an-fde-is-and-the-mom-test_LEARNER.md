# Customer craft 1: what an FDE is, and the Mom Test

> Week 1 · Topic W01-T10 · Read before the Friday 13:15 Customer Lab and again before your debrief · About 60 min to read

## What you will learn

- What a Forward Deployed Engineer (FDE) is and is not, why the title is contested, and the failure modes that make the job go wrong.
- Why customers' first requests (the "stated ask") are often not their real problem, and why asking them what they want rarely helps.
- The three rules of the Mom Test: talk about their life, ask about specific past events, talk less.
- How to rewrite leading and hypothetical questions into questions about things that actually happened, with many worked examples.
- How a 15-minute discovery call is structured, what to do when the customer is vague, flattering or full of feature ideas, and how to confirm understanding back.
- How the R1 (discovery interview) rubric will be used to give you feedback.

## Why this matters for a Forward Deployed Engineer

A customer's executive says: "We want an AI tool for our customers." You can nod and start building, or you can ask what happened last week that made them think of it. The second path is slower for ten minutes and faster for the next ten weeks. Many failed engagements are not technical failures: the team built the thing that was asked for, carefully, and it did not solve the problem. An FDE is the person who is close enough to the customer, and technical enough, to find the real problem before the build begins, and to say what the build will and will not do. In this program, your first real practice is a recorded call on Friday afternoon with a scripted-vague client, the COO of the fictional Kestrel Freight. This chapter prepares you for it.

## Before you start

- No technical prerequisites. Bring a notebook.
- It helps to have read [W01-T01](W01-T01_program-contract-norms-and-asking-for-help_LEARNER.md) on how to ask for help; discovery is the same skill pointed at a customer.
- Related: [W01-T07](W01-T07_calling-an-llm-over-http-structured-outputs_LEARNER.md) shows the kind of thing you will later build; here we practise *deciding what is worth building*.

Sources and honesty: the FDE role material comes from the program's research notes and from pages I opened (a16z, Latent Space, The Pragmatic Engineer). The Mom Test material comes from a secondary summary (Michael Lynch's book report) and the book's official site; **the program's research did not read the book itself**, and neither did I, so treat the three rules as the summary's wording of the book's ideas. There is no independent evidence in the public literature that these methods improve FDE outcomes; they are widely used practitioner craft.

---

## 1. What is a Forward Deployed Engineer?

### 1.1 A contested title

The title "forward deployed engineer" was popularised by Palantir. a16z's article says Palantir gave the title in 2011 to its solutions and integration engineers (the people who were then among the lower-status roles), called them "Deltas", and describes this as *title arbitrage*: creating a new role name to signal new importance. Palantir "owns" the term in the sense that it is the default comparison. Today hundreds of companies hire FDEs.

The word has since been stretched. The Latent Space essay says people use the same two words to describe jobs that have almost nothing in common, and that the term has been co-opted to mean something close to "a person who does something that vaguely involves a customer". So when someone says "I want an FDE", ask which job they mean. In this program, the job is defined for you.

### 1.2 The core the sources agree on

The research behind this program found one description that the good sources share: an FDE is **an engineer who writes production code, is embedded in or near the customer, owns an outcome, and feeds what is learned back into a reusable product or platform.** Our working definition is slightly longer:

> A software engineer embedded with (or deployed to) a specific customer, who diagnoses the real problem behind the stated one, builds and ships a working production solution inside the customer's constraints (data, security, systems, people), owns the outcome through adoption and handover, and turns what was learned into reusable product or patterns.

Palantir's own framing, quoted by The Pragmatic Engineer: a developer is "one capability, many customers"; a Delta is "one customer, many capabilities".

### 1.3 Three flavours you will see

The Pragmatic Engineer's article proposes three archetypes, which is a useful map when you read job posts:

| Flavour | Example setting | What the work looks like |
|---|---|---|
| Embedded in traditional enterprises | Palantir-style work at large or government customers | Fill skills gaps, build on the customer's data and systems |
| "Agent engineer" at an AI vendor | Companies selling AI models or agents | Integrate AI products into customers' workflows; heavy LLM and AI engineering |
| FDE at a B2B scale-up | Fintech-style platform companies | Integrate the vendor's platform into big customers, and improve the platform |

For people early in their careers: the research notes that Palantir has hired new graduates into the role, while several AI companies' postings ask for years of experience; the Pragmatic Engineer article says Ramp pairs junior FDEs with experienced leads. The honest reading is that a junior FDE mostly executes well under guidance while learning to see the customer's real problem. Do not over-read this: public evidence on junior entry is mixed.

### 1.4 What an FDE is *not*

Boundaries blur, and employers sometimes relabel other jobs. Here are contrasts the research found useful:

| Role | Difference from an FDE |
|---|---|
| Software engineer on a product team | Builds from a roadmap for many customers; an FDE is attached to one customer's outcome |
| Solutions architect / sales engineer | Designs and demonstrates, often before the sale; typically does not own production delivery |
| Consultant | Often advises and moves on; an FDE writes and runs code, and the learning must compound into a product |
| Support or customer success | Keeps customers happy with what exists; an FDE builds what does not exist yet |
| Implementation engineer | Configures a product; an FDE also builds beyond the product's edge when needed |

The sources add a caution: employers relabel solutions-architect jobs as FDE jobs, and The Pragmatic Engineer's later material reportedly notes that most FDEs do not contribute back to the platform, so the role can drift into a kind of AI-flavoured solutions architect. (I could not verify the date of that later update.)

### 1.5 How the job goes wrong

The research collected these failure modes. Learn their names; you will use them in reviews.

| Failure mode | What it looks like | What to do |
|---|---|---|
| **Consulting drift** | You solve the customer's problem well and nothing compounds; the product is no better | Write a short note each project: what generalises, what to throw away |
| **Octopus codebase** | Customer-specific "tentacles" accumulate on a shared platform (a phrase from Ramp's FDE lead, via The Pragmatic Engineer) | Build reusable abstractions; keep customer logic at the edge |
| **Orphaned hacks** | A quick script becomes years of maintenance (Latent Space) | Name an owner and an end date for every hack |
| **Local win, no upstream signal** | A happy customer, no learning reaches the product | Report to product, not only to the account |
| **Silent wrong encodings** | The schema shows what is stored, not what is meant | Ask people what a field means; use real data |
| **Scope creep and labour-heavy solutions** | Every request is accepted | Learn to say "not in this scope, here is what it would cost" |
| **Description does not match reality** | The customer describes their system; the data says otherwise | Work against real data; watch people work |
| **Two jobs in one; cannot say no** | You become the customer's general helper | Own an outcome; write down what is out of scope |
| **Overstating capability** | A demo hides the limits | Say what it cannot do first (see W01-T07) |

The skills that counter most of these start with one thing: finding out what is actually going on. That is the rest of this chapter.

## 2. The stated ask is not the problem

A customer rarely says "my supervisors lose forty minutes a day retyping data". They say "we want a dashboard" or "we need a chatbot". That sentence is the **stated ask**: a solution the customer has imagined, usually shaped by what they have recently seen or been sold. Behind it is a **real problem**: a situation, in someone's day, with a cost.

Why not just ask what they want? Because:

- **People are bad at predicting their own future behaviour.** "Would you use an app that…?" gets polite yes answers.
- **People want to be kind.** The Mom Test is named for the idea that even your mom will say your idea is good if you ask the wrong way.
- **People describe solutions, not problems.** "We need a chatbot" skips the question of what is going wrong.
- **People forget the details that matter.** What they describe in the abstract is smoother than what happened.

An illustration that is not from any Kestrel call (made up for teaching): a bakery owner says "we need a mobile app for orders". Compare two conversations about it.

**Conversation A, asking for opinions:**

```text
FDE:    Would a mobile ordering app help your bakery?
Owner:  Yes, definitely.
FDE:    What features would you want?
Owner:  Maybe loyalty points, and delivery tracking, and, I don't know, something nice.
```

You now have a feature list and no evidence about anything.

**Conversation B, asking about a specific past event:**

```text
FDE:    Tell me about the last time a customer pre-ordered something.
Owner:  Last Friday a café owner phoned at 6pm for forty rolls for Saturday.
        I wrote it on the whiteboard, but Saturday morning the board got wiped.
        We only had twenty rolls ready. I drove the rest over at nine.
FDE:    What happened next?
Owner:  She asked me to email orders in future. I only check email at night.
FDE:    How often does something like that happen?
Owner:  Three times I remember this month. One wedding order was lost; we refunded 200 euros.
```

You now know: a concrete event, a cost, a current workaround (a whiteboard), a pattern (three times), and the problem may not need an app at all (it may need a place to record orders that does not get wiped). **The stated ask was "an app". The real problem was "orders get lost between the phone and the oven."** The solution space changed.

(I wrote slightly longer versions of these two conversations as transcripts and ran them through a small word-count script, `tested locally`: in the pitch-style version the interviewer spoke 89% of the words; in the past-event version, 26%.)

## 3. The Mom Test: three rules

Rob Fitzpatrick's book *The Mom Test* is a short guide to learning from customer conversations. According to the secondary summary I used, its three rules are:

1. **Talk about their life instead of your idea.** Once you pitch, they stop talking about their problems.
2. **Ask about specifics in the past instead of generics or opinions about the future.**
3. **Talk less and listen more.**

(Source for this wording: Michael Lynch's book report, https://mtlynch.io/book-reports/the-mom-test/. The book itself was not read.)

Let us take each in turn.

### 3.1 Rule 1: talk about their life, not your idea

Your idea (or the solution the customer proposed) is the least interesting thing in the room. Their *life* is what you need: their day, their tools, their workarounds, the people they depend on, what annoys them, what it costs when it goes wrong.

| Instead of | Ask |
|---|---|
| "Do you think an AI assistant would help your team?" | "Walk me through how your team handled the last customer complaint." |
| "We're building a reporting tool; what do you think?" | "How do you get the numbers for your Monday meeting today?" |
| "Would you like automated alerts?" | "What was the last problem you found out about too late?" |

A useful test: could the customer answer the question without knowing what you sell? If yes, it is probably about their life.

### 3.2 Rule 2: ask about specific events in the past

Generic and hypothetical questions get fluff. The summary describes three forms of fluff:

- **Generics:** "I usually", "we always" (what people think they do).
- **Future promises:** "I would", "we will" (what people hope they will do).
- **Hypothetical maybes:** "I might", "it could" (nothing).

When you hear fluff, **anchor it to a specific time**: "When was the last time that happened?" "Tell me about that." "What did you do next?" The past event has details, constraints and costs; the hypothetical does not.

The same source says: do not ask what they would pay; ask what the problem currently costs them. Do not ask whether they would use your product; ask how they handle the problem now and what alternatives they have tried. If they have never looked for a solution, they are unlikely to value yours. (This is the summary's advice, not independent evidence.)

### 3.3 Rule 3: talk less, listen more

Your talk share is a measurable. In this program, a good call has you speaking about **40% or less** of the words. Techniques:

- **Silence is a tool.** After an answer, count to three before the next question. People fill the gap with the interesting part.
- **Short questions.** "Then what happened?" "Why?" "How did that go?"
- **One question at a time.** Stacked questions let the customer pick the easy one.
- **Do not finish their sentences.** And do not rescue them from vagueness with your own words.
- **Hold the pitch.** The urge to solve is strong in engineers. Write the idea in your notes and keep asking.
- **Take notes of exact words**, including numbers, names of tools, and verbs ("retype", "chase", "forward").

You can measure talk share on your own transcript (`tested locally`: a 15-line script that counts words per speaker from lines like `FDE: ...` and `Client: ...`; I used it on bakery transcripts in the style of the examples above):

```python
import re

def talk_share(transcript: str, me: str = "FDE") -> dict:
    counts: dict[str, int] = {}
    for line in transcript.splitlines():
        m = re.match(r"^(\w+):\s*(.*)$", line.strip())
        if m:
            who, text = m.groups()
            counts[who] = counts.get(who, 0) + len(text.split())
    total = sum(counts.values())
    return {"words": counts, "my_share": round(counts.get(me, 0) / total, 2) if total else None}
```

Output on those two longer transcripts (pitch-style first, past-event style second):

```text
{'words': {'FDE': 64, 'Client': 8}, 'my_share': 0.89}
{'words': {'FDE': 32, 'Client': 92}, 'my_share': 0.26}
```

Word count is a crude proxy (a customer can ramble about nothing), but it catches the most common failure: the interviewer filling the air.

## 4. Spotting bad questions

A bad question usually falls into one of these categories. Learn to hear them in your own mouth.

| Bad question type | Example | Why it fails |
|---|---|---|
| **Leading** | "Don't you think handwritten forms waste time?" | It contains the answer you want |
| **Hypothetical future** | "Would you use a tool that…?" | People predict kindly and wrongly |
| **Opinion about your idea** | "What do you think of this mock-up?" | Compliments are cheap and carry no information |
| **Generic** | "How do you usually handle returns?" | You get the ideal process, not what happened |
| **Price fishing** | "How much would you pay for this?" | A guess, anchored on nothing |
| **Feature menu** | "Which of these features do you want?" | They pick from your list; none may matter |
| **Compound** | "How do you track stock, and who checks it, and is it accurate?" | They answer the easiest part |
| **Pitch in disguise** | "We've built X; do you have that problem?" | They say yes to be polite |

And the **compliment trap**: "Great idea!" tells you nothing. The summary calls compliments the "fool's gold of customer learning". When you get one, thank them and ask the next past-event question.

## 5. Rewriting questions: worked examples

This is the core drill. For each bad question: say what is wrong, then write a question about a specific past event or current behaviour. The domains here are deliberately different from the Friday client.

| # | Bad question | What is wrong | Better question |
|---|---|---|---|
| 1 | "Would you use an app to book appointments online?" | Hypothetical future | "Tell me about the last time someone booked an appointment with you. How did they do it?" |
| 2 | "Don't you find the scheduling spreadsheet frustrating?" | Leading | "When did you last have to change the schedule? What did you do, step by step?" |
| 3 | "Do you think a dashboard would help you?" | Solution first, opinion | "How did you find out your numbers for last month? What did you open first?" |
| 4 | "How much would you pay for software that tracks stock?" | Price fishing | "What did the last stock-out cost you? What did you do about it?" |
| 5 | "How do you usually handle customer complaints?" | Generic | "Walk me through the last complaint you handled, from the moment you heard about it." |
| 6 | "We want to build an AI that answers patient questions. Is that useful?" | Pitch in disguise | "What kinds of questions did your front desk get yesterday? Which took the most time?" |
| 7 | "Would your team adopt a new system?" | Hypothetical, vague | "Tell me about the last tool your team started using. How did that go? Who pushed for it?" |
| 8 | "Is data quality a problem for you?" | Leading, abstract | "Can you show me the last time a number was wrong? How did you notice?" |
| 9 | "What features should it have?" | Feature menu | "What do you do today when you need that information? What's annoying about it?" |
| 10 | "Would an automated email save you time?" | Hypothetical, leading | "Last time you had to send a customer an update, how long did it take and what did you write?" |
| 11 | "Do you care about security?" | Everyone says yes | "When did you last review who has access to your systems? What triggered it?" |
| 12 | "Do you think your drivers would like the new app?" | Asks for a guess about others | "When was the last time you introduced a change for your drivers? What happened in the first week?" |
| 13 | "How big is this problem?" | Abstract and compound | "How many times did it happen last month? Do you have a list or a message thread I could see?" |
| 14 | "Great, so you'd be happy with a chatbot?" | Leading; checks the pitch | "When a customer last asked you that question, how did they ask? What did you reply?" |
| 15 | "Would 20% faster reports matter?" | Hypothetical, invented number | "Last time a report was late, who was waiting and what did it hold up?" |
| 16 | "So the main problem is training, right?" | Leading summary | "From what you described, what do you think went wrong? What else was going on that day?" |
| 17 | "What's your biggest challenge?" | Generic, forces a ranking | "What was the most annoying thing that happened at work this week?" |
| 18 | "Would you pre-order this?" | Hypothetical commitment | "Is there something you've paid for or built a workaround for to solve this already?" |

Notice what the better questions share:

- They start with "tell me about the last time", "walk me through", "when did you last", "show me".
- They ask for *behaviour and evidence*, not opinions.
- They are short. They ask one thing.
- They invite a story, and stories contain the facts: who, what, when, with which tool, what it cost.

Questions 16 and 14 are worth a second look: sometimes the problem is that **you are summarising too early**. Summarise only to *confirm* ("So the order was on the whiteboard and it got wiped, is that right?"), and leave room for them to correct you.

### 5.1 A ladder of follow-up probes

Once you have a past event, dig down. These short probes work in almost any domain:

```text
Walk me through it.             -> the steps
What happened next?             -> the sequence
Who else was involved?          -> the people
What tool did you use?          -> the systems and workarounds
How long did that take?         -> the time cost
What did it cost you?           -> the money or reputation cost
What did you do about it?       -> what they already tried
Why did you do it that way?     -> the constraint behind the workaround
Is that typical, or unusual?    -> the frequency
Can you show me?                -> the evidence
Who else should I talk to?      -> the stakeholders
Is there anything I should have asked?  -> what you did not know to ask
```

The last two are the closing questions from the summary: "Who else should I talk to?" and "Is there anything else I should have asked?" Use both at the end of every call.

## 6. Anatomy of a 15-minute discovery call

You will have 15 minutes on Friday. Plan the shape, not a script.

| Minutes | Phase | What you do |
|---|---|---|
| 0–2 | **Open** | Thank them. Say what the call is for ("I want to understand how things work today. I am not here to sell anything."). Ask permission to record. State the time. |
| 2–5 | **Context** | Who they are, what their role is, what their team does. Easy, factual. |
| 5–11 | **A specific recent event** | "Tell me about the last time…" about the topic they raised. Follow up with the probe ladder. Collect numbers, names, tools. |
| 11–13 | **Confirm back** | Summarise what you heard in a few sentences in their words. Ask "Is that right? What did I get wrong?" |
| 13–15 | **Close** | "Who else should I talk to?" "Is there anything I should have asked?" Agree a next step (an observation, a document, a second call). Thank them. |

A few behaviours that separate a good call from an average one:

- **You do not pitch a solution.** If they ask "can you do that?", say "I do not want to promise something before I understand it. Can you tell me more about…?".
- **You ask about the underlying problem behind the first request.** Customers state a solution first. A good follow-up to "we want X" is "what happened recently that made you think of X?"
- **You ask for evidence, not adjectives.** "Terrible" and "a mess" are signals to ask for an example.
- **You get a next step.** The Mom Test summary describes a meeting's goal as getting a *commitment* that moves things forward: time (another meeting, a trial), reputation (an introduction to a decision-maker), or money. Vague "keep in touch" is a failure.
- **You write down the facts afterwards** while you remember them, separating facts (what happened, numbers) from opinions and from your ideas.

### 6.1 When the customer is vague, flattering or full of ideas

Some clients, in the real world and in the Friday exercise, handle weak questions badly on purpose. Your options:

| Customer behaviour | What it means | What to do |
|---|---|---|
| "Great question!" followed by something general | You asked a leading or generic question; the praise is a deflection | Do not celebrate. Anchor to a past event: "When was the last time that happened?" |
| "We always do X" | A generic claim | "Tell me about the last time you did X. What was different?" |
| "We would definitely use that" | A future promise | "Is there something you do today that is a bit like that?" |
| A long list of feature ideas | Solutions, not problems | Pick one: "What happened that made you want that?" |
| A hostile or rushed answer | They are busy or sceptical | Shorten the question; ask for one example; offer to come back |
| Silence | They are thinking | Wait. Count to five. |
| They ask you for the solution | They want an expert | "I would like to understand your day first, so what I suggest is right for you." |

### 6.2 Mistakes that experienced people still make

- Starting with a 3-minute explanation of who you are and what you build (Rule 1 and Rule 3, broken together).
- Asking five questions at once.
- Treating enthusiasm as evidence.
- Writing down the ideas you had rather than what they said.
- Ending with "so, would you like us to build this?" instead of a specific next step.

## 7. The R1 rubric: how your call is assessed

The program uses a formative rubric called **R1: discovery interview**. It is *non-gating*: it gives you feedback, it is not a pass/fail on the program. The levels are:

- **1 Not evidenced**
- **2 Partial**
- **3 Demonstrated**
- **4 Strong** (senior-like)

Each rating is tied to a quote or an artifact from your recording, and the rubric asks the assessor to score observable behaviour rather than polish. The R1 criteria in the research notes and the plan are:

1. Asked about **specific past events** rather than hypotheticals.
2. **Surfaced or probed the underlying problem** (the stated ask versus the real problem).
3. **Talk share**: the learner speaks about 40% or less of the time.
4. **Captured facts, commitments and next steps; confirmed understanding back.**
5. **Did not pitch a solution** prematurely.

For Week 1's Customer Lab (W1-L9) the plan sets the pass bar as: R1 at least 3 on *past events not hypotheticals*, *underlying problem surfaced or probed*, and *learner talk share at most 40%*. The retry is the following Monday.

To make the levels concrete, here is a **study aid** for self-assessment. It is my paraphrase, not the published rubric. The published rubric and your assessor's notes govern:

| Criterion | 1 Not evidenced | 2 Partial | 3 Demonstrated | 4 Strong |
|---|---|---|---|---|
| Past events | Almost all questions hypothetical or opinion | A few past-event questions, mostly generic | Most questions anchored to specific events; vague answers get re-anchored | Builds a clear timeline of one or two events with numbers and people |
| Underlying problem | Accepts the stated ask as the problem | Asks "why" once; stops at the first answer | Probes behind the stated ask and states a hypothesis of the real problem | Surfaces a problem the customer had not named, with evidence |
| Talk share | Over 60% | 41–60% | 40% or less | About 25–35% with purposeful silence |
| Facts, confirm back | No summary | Summary that adds the learner's ideas | Accurate summary in the customer's words, invites correction | Summary plus clear next step agreed |
| No premature pitch | Pitches repeatedly | Pitches once | Declines to pitch; says what they need to learn first | Redirects a request for a solution into a better question |

(The percentage bands in the talk-share row are my illustration of the plan's "40% or less" threshold; only the 40% figure comes from the plan.)

The foundation document notes that rubric validity is unproven in the public literature and will be calibrated on recorded examples. In practice: treat R1 as a mirror, not a verdict.

## 8. Preparing for Friday

You will do three things on Friday afternoon: a short lesson on these rules, a question-rewrite drill, and a recorded call with a role-played client, followed by a debrief. Your deliverables are a recorded 15-minute call and five rewritten questions.

How the client is set up (the plan's description): the Kestrel Freight COO is a *scripted-vague* persona. They will open with a request framed as a product ("We want an AI chatbot for our customers"), they will flatter weak questions ("Great question!") and then answer them vaguely, and they will give detail when you ask good questions about specific past events. You will not be told the whole story; you have to ask for it. That is deliberate: it is a safe place to find out that leading questions do not work.

Preparation checklist:

```text
[ ] Write 8 to 10 opening and follow-up questions, all past-event or "walk me through" style.
[ ] For each, cross out any that could be answered "yes" or "no" or "it depends".
[ ] Write your opening sentence: purpose, no pitch, ask to record.
[ ] Plan your closing: "Who else should I talk to?", "Anything I should have asked?", a next step.
[ ] Decide how you will keep time (15 minutes goes fast).
[ ] Note your habits: do you stack questions? fill silence? finish sentences?
```

A few comfort notes. The first recorded call is awkward for almost everyone; it is a baseline, not a judgment. A retry is built into the schedule. Silence feels longer to you than to them. You may pause the call to think ("let me check my notes for a second"). If you freeze, a good fallback question is: "Tell me about the last time that happened."

Ethics: record only with consent. Do not promise features. Keep the customer's information confidential. In a real engagement you would also ask about data rules before building anything.

## Common mistakes and how to avoid them

| Mistake | Why it happens | Better |
|---|---|---|
| Opening with your product or idea | You want to be useful quickly | Open with their world |
| Asking "would you" | It feels polite | Ask "when did you last" |
| Stacking questions | Nervousness | One question, then silence |
| Summarising too early, with your own words | Eagerness | Summarise only to confirm, in their words |
| Taking compliments as signal | They feel good | Thank, then ask for a past event |
| Not noticing the stated ask is a solution | It sounds like a requirement | Ask what happened that made them think of it |
| Forgetting a next step | The call ran out of time | Plan the last two minutes |
| Pitching because you know the answer | You are an engineer | Write the idea in your notes; keep asking |
| Treating the rubric as a score to hit | Pressure | Treat it as feedback on observable behaviour |

## Try it yourself

These are practice exercises, not the graded lab. Do them with a partner; one plays a mildly vague client.

1. **Rewrite five.** Rewrite these into past-event questions: (a) "Would your gym members use a booking app?" (b) "Don't you think your invoicing is too slow?" (c) "How much would you pay to fix scheduling?" (d) "Do you have problems with no-shows?" (e) "Would an AI assistant help your front desk?"
   *A good answer:* each rewrite is short, asks for a specific recent event or evidence, and could not be answered yes/no. For example (a) "Tell me about the last time a member booked a class; how did they do it?"
2. **Find the fluff.** Mark the generic, future and hypothetical phrases in: "We usually reconcile on Fridays. We'd love something automatic, and we might switch if it were cheap." Then write the follow-up for each.
   *A good answer:* generic = "usually"; future = "we'd love"; hypothetical = "might". Follow-ups anchor to the last reconciliation ("Tell me about last Friday's reconciliation").
3. **Measure yourself.** Role-play five minutes with a partner and write out the transcript (or have an AI note-taker transcribe it, with consent). Compute your talk share by hand or with the script.
   *A good answer:* a number, the three moments you spoke longest, and one change for next time.
4. **Stated ask versus problem.** For each stated ask, write three "what happened that made you think of that?" follow-ups: (a) "We need a mobile app." (b) "We want everything on one dashboard." (c) "We should use AI for scheduling."
   *A good answer:* follow-ups that ask for a recent event, not for the customer to justify the idea.
5. **Practise the close.** Write the last 90 seconds of a call: the confirm-back summary, two closing questions, and a specific next step.
   *A good answer:* a three-sentence summary in the customer's words, "who else" and "anything I should have asked", and a concrete next step with a day.

## Self-check

1. Why is "we want a chatbot" called the stated ask?
2. What are the three Mom Test rules (in the summary's wording)?
3. What makes a question "about their life"?
4. Name the three kinds of fluff and one way to deal with each.
5. Why is a compliment not evidence?
6. What is the talk-share threshold used in this program?
7. What does "confirm understanding back" mean, and why not add your ideas to it?
8. Name two FDE failure modes and a counter for each.

<details>
<summary>Answers</summary>

1. It is the solution the customer has imagined, not necessarily the underlying problem.
2. Talk about their life instead of your idea; ask about specifics in the past instead of generics or opinions about the future; talk less and listen more.
3. It can be answered without knowing what you sell, and it concerns what happens in their day, tools and workarounds.
4. Generics ("we usually"), future promises ("we would"), hypothetical maybes ("we might"). Anchor each to a specific past event.
5. It costs the customer nothing and carries no information about behaviour or cost.
6. About 40% or less of the words.
7. Summarising what you heard, in their words, and inviting correction. Adding your ideas turns it into a pitch and hides what they actually said.
8. For example: consulting drift (write a pattern-versus-bespoke note); octopus codebase (reusable abstractions, customer logic at the edge); orphaned hacks (an owner and end date); overstating capability (say what it cannot do first).
</details>

## Glossary

- **Commitment (in the Mom Test summary):** the customer gives up something of value: time, reputation or money.
- **Consulting drift:** solving a customer's problem so that nothing compounds into a reusable product.
- **Discovery call:** a conversation to learn how things work today, not to sell.
- **FDE:** Forward Deployed Engineer.
- **Fluff:** generics, future promises and hypothetical maybes.
- **Octopus codebase:** a platform with customer-specific tentacles.
- **R1:** the program's discovery-interview rubric.
- **Stated ask:** what the customer says they want, often a solution.
- **Talk share:** the percentage of the words you speak.
- **Title arbitrage:** coining a new role name to signal new importance (a16z's phrase).

## Further reading

All URLs below were opened while writing this chapter (2026-12-07), except where marked.

- https://mtlynch.io/book-reports/the-mom-test/ : a clear summary of the three rules, fluff, compliments and commitment. A secondary source; the book itself was not read.
- https://www.momtestbook.com/ : the book's official site; confirms the author, Rob Fitzpatrick, and the core idea.
- https://a16z.com/forward-deployed-job-titles/ : the origin of the FDE title at Palantir and the "title arbitrage" argument.
- https://latent.space/p/forward-deployed-engineer-best-practices : practical advice from an experienced practitioner's essay: collect nouns and verbs, watch people work, avoid consulting drift.
- https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers : interviews and the three archetypes; the "octopus" failure mode.

## How this connects to your lab

**W1-L9 (Customer Lab 1, Friday 13:15 to 16:15)** has four parts: a 30-minute micro-lesson on the three rules, a 45-minute question-rewrite drill, a 60-minute recorded call with the scripted-vague Kestrel Freight COO, and a 45-minute debrief. Your deliverable is the recorded 15-minute call plus five of your own rewritten questions, assessed on R1. The plan's pass bar is R1 of at least 3 on past events, the underlying problem surfaced or probed, and talk share of at most 40%; the retry is on Monday. The client will state a request as a product idea and will not tell you the rest unless you ask well. Everything you need to ask well is in sections 3 to 6.
