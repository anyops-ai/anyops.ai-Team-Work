# W03-T11 · Customer Craft 3: Scope Documents, PR/FAQ and Negotiation — TUTOR GUIDE

> Week 3 · Friday 10:00–12:00 (P1-M2 scope and design project block) and Friday 13:15–15:45 (Customer Lab 3) · Duration: about 0.5 h teaching inside the project block, then 2 h project time (P1-M2) and 2.5 h Customer Lab 3 (the plan's schedule shows 2.5 h; its lab table says 3 h; see section 4) · Domain D6 (customer skills) · Block codes PRJ, CUS
> Learner companion: W03-T11_customer-craft-3-scope-documents-pr-faq-and-negotiation_LEARNER.md

## 1. Outcomes

By the end a learner can:

- Open a document with the answer and the decision they need (Minto answer-first, SCQA opening) rather than the background.
- Write a one-page scope in PR/FAQ style that meets every R2 criterion, with a measurable metric, explicit constraints, an out-of-scope list, a riskiest assumption, and options with a recommendation.
- Tell a solution description from a scope, and repair one by asking "what would make this wrong?".
- Respond to a mid-session change request by naming the trade-off, offering a staged option and escalating, rather than silently absorbing it (R6).
- Keep the page under about two minutes of reading.

## 2. Place in the program

- **Prerequisites:** W01-T10 (discovery, stated versus real problem), W02-T13 (stakeholder map and one-page problem statement with no solution). The scope document is the next artifact in that chain: problem statement, then scope. Learners who scored low on R2 in Week 2 need their problem statement in front of them.
- **Later dependence:** the same format is reused for P2 to P4 scoping, and answer-first is the standard for every written update (R5) later. Week 4 starts with the Customer Lab 3 retry (Monday, per the plan) and then handover material.
- **Project link:** P1-M2 (Fri 10:00–12:00, 2 h) asks for an architecture one-pager, a Terraform skeleton plan and a scope agreed with out-of-scope and riskiest assumption, with acceptance "Customer-Lab rubric R2 >= 3 on every criterion; design names data stored, auth approach, backup and cost cap". Order of the day: the morning drafts the scope inputs and design; the afternoon lab is where the scope is written and scored. Make this explicit so learners reuse the morning's work.
- **Customer link:** Kestrel Freight's IT lead and COO personas (scripted by staff) are the audience. The teaching examples in the learner file use a different, fictional customer (a veterinary group) so the lab is not pre-solved.
- **Frameworks taught:** only Minto answer-first writing and the PR/FAQ template. Impact mapping and Wardley maps are **not** taught here (the plan notes the research found no evidence they are used in FDE training). If a learner asks, say they are out of scope for this program.

## 3. Teaching outline

### 3.1 Answer first: Minto and SCQA (about 10 min)
- Overview: the reader's order is decision order, not discovery order. Top-down pyramid; SCQA as the opening.
- Key points:
  - Lead with the recommendation and the ask; group three or four reasons; evidence below.
  - Hedging belongs in the assumption line, not in the recommendation.
  - Budget: about 400–450 words for a two-minute read [Unverified rule of thumb from 200–250 wpm].
- Teaching cue: show a buried-lede paragraph on a slide, ask "what is the decision?" and time how long learners take to find it; then show the rewritten version.
- Check: "Rewrite the first two lines of this message so the reader knows what to do."

### 3.2 PR/FAQ and "working backwards" (about 8 min)
- Overview: press release written as if shipped (under one page) plus the hard-questions FAQ; Amazon's own description. Then our adapted one-page layout.
- Key points:
  - Writing the "launch announcement" first exposes whether you understand the problem.
  - Length limits are a feature.
  - Critics: front-loads definition, can lock in an end-state, can over-simplify learning goals. Answer: riskiest assumption first, treat as living, include "what we do not yet know".
- Teaching cue: draw the one-page layout (answer, 3-sentence "press release", FAQ, next step).
- Check: "Name one criticism and the habit in our template that answers it."

### 3.3 The seven elements and the R2 rubric (about 15 min)
- Overview: walk the R2 criteria in order; each gets one sentence of definition and one counterexample.
- Key points:
  - Metric = what, baseline, target, how measured and over what time. No baseline? Say so and make measuring it the first step.
  - Constraints: data, security, systems, people; mark guesses as assumptions.
  - Out of scope: specific, tempting items with a revisit trigger.
  - Riskiest assumption: testable, cheap, early, with a fallback.
  - Options: two or three, include the customer's original ask, then recommend one.
  - Next step with owner and date.
- Teaching cue: put the R2 criteria on the wall and annotate the good example from the learner file criterion by criterion.
- Check: "Which of these is NOT a measurable success metric, and what is missing?"

### 3.4 Poor scope versus good scope (about 12 min)
- Overview: a solution description (technology list, "phase 1", "scalable and secure") beside a real scope for the same customer.
- Key points:
  - Test 1: "What would make this wrong?" (the plan's stall-point prompt).
  - Test 2: delete every technology name; see what is left.
  - A scope that asks for no decision gets none.
- Teaching cue: learners mark the poor scope against R2 in pairs (4 min), then compare with the table in the learner file.
- Check: "Give two edits that would turn the first paragraph of the poor scope into a scope."

### 3.5 Negotiating a mid-session change request (about 15 min)
- Overview: four steps (understand the need, name the trade-off in the customer's units, offer now/next/later, escalate and record) and the three wrong responses (absorb, refuse, over-explain). R6 criteria.
- Key points:
  - "Escalate" means bring the decision to its owner with options and a recommendation, in writing; it is not passing the buck.
  - Name the trade-off in numbers (weeks, cost, risk, what moves out), not in vague warnings.
  - Put the outcome in the scope page (change log or out-of-scope list).
  - Bad news uses the same skill; raise it early.
- Teaching cue: role-play a 90-second change request on the veterinary example with a volunteer as the customer; the cohort scores it against R6's four criteria.
- Check: "Why is 'sure, I'll look into it' wrong even when the change is small?"

## 4. Labs and project work linked to this topic

| ID | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `P1-M2` Scope and design the Kestrel exception tracker | 2 (Fri 10:00–12:00) | Architecture one-pager + Terraform skeleton plan; scope agreed with out-of-scope and riskiest assumption | Customer-Lab rubric R2 >= 3 on every criterion; design names data stored, auth approach, backup and cost cap |
| `W3-L11` Customer Lab 3: scope document / PR-FAQ and scope negotiation | Plan lab table: 3 h; plan schedule and §W3.5: Fri 13:15–15:45 = 2.5 h | One-page scope (PR/FAQ style) for the Kestrel exception tracker; negotiated with the IT lead | R2 >= 3 on every criterion incl. out-of-scope and riskiest assumption; answer-first; readable in 2 minutes |

**R2 criteria (copied from the plan):** user, decision and success metric named and measurable; constraints (data, security, systems, people) explicit; out-of-scope and riskiest assumption stated; answer-first and readable in 2 minutes; options with trade-offs and a recommendation.

**R6 criteria (from the program research notes, R4 §3.3; the plan only names R6):** raised early; options + recommendation; owned the issue without blame or overpromise; customer left with a concrete next step.

**Plan conflict to flag to the program owner:** the plan's schedule and §W3.5 give Customer Lab 3 as 2.5 h (13:15–15:45), but the lab table lists `W3-L11` at 3 h. This file follows the schedule for timing. The retry is Monday of Week 4 (plan §W3.5); the foundation's general rule is "one retry within 48 h" for Customer Lab simulations, and the delta between attempts is graded.

**Suggested run of show for 13:15–15:45 [Judgment: the plan specifies only the writing, the negotiation and the mid-session request; the split below is a suggestion modelled on the Week 1 Customer Lab layout]:**
- 13:15–13:30 brief and persona reminder (do not re-teach).
- 13:30–14:15 learners write the one-page scope (from their P1-M2 morning work and Week 2 problem statement).
- 14:15–15:00 negotiation sessions with the Kestrel IT lead persona (staff role-play, recorded). About midway through, the IT lead raises the change request: "can it also take WhatsApp messages directly?"
- 15:00–15:45 debrief with R2 and R6 scoring and the recorded evidence.

**Instructor only (change-request handling).** The target behaviour is: name the trade-off, offer a staged option, escalate (to the COO as the budget and priority owner), and record the decision in the scope page. Absorbing the request, flatly refusing it, or explaining the WhatsApp integration in technical detail are the three failures. The persona should push once if the learner offers only a refusal, and accept a well-framed staged option.

## 5. Common misconceptions and stall points

- **Scope written as a solution description** (plan stall point 5): re-read the Week 2 problem statement and ask "what would make this wrong?". Delete technology names to test.
- "Answer-first is rude or presumptuous." It is a courtesy to a busy reader; the SCQA opening supplies context in one or two lines.
- "A longer document looks more thorough." The plan and Amazon's own description cap length deliberately.
- "Out-of-scope is negative." It protects the customer and the learner; pair each item with a revisit trigger.
- "Riskiest assumption = biggest risk." It is the assumption that breaks the plan and is cheap to test early.
- "Escalating means I failed." It is the correct move when a change touches budget, date or customer staff time.
- "If I say yes now I can sort it out later." That is silent absorption; show the schedule maths.
- PR/FAQ critics: do not present Amazon's process as proven for every context; the evidence for the method is practitioner testimony, not controlled studies.

## 6. Checks for understanding

1. *What belongs in the first two lines?* The recommendation and the decision needed.
2. *What makes a metric measurable?* What is measured, a baseline, a target, and how/when it is measured.
3. *Why is "anything not above" a bad out-of-scope list?* It names nothing that someone could have wanted, so it protects nothing.
4. *Define riskiest assumption and give the habit that follows.* The belief that breaks the plan if false and is cheap to test; test it first and state the fallback.
5. *A stakeholder asks for a large addition. Give the four steps.* Understand need; name trade-off; staged now/next/later; escalate and record.
6. *What should you bring when you escalate?* The ask, the options, your recommendation, in writing.

## 7. Facilitation notes

- **Pairing:** trios for the writing phase (writer, reader-with-stopwatch, scorer), rotating; the negotiation itself is individual and recorded.
- **Escalation ladder (0/10/25/40):** at 0 minutes stuck on a blank page, write the three-line answer first; at 10, read it aloud to your trio; at 25, ask the floating instructor, who asks "what would make this wrong?" and does not write the document for them; at 40, instructor sits with the learner and logs the stall.
- **Pre-stage:** R2 and R6 rubric sheets; stopwatch for two-minute reads; the Kestrel IT lead and COO persona scripts and the scripted change request; a recorded example (calibrate scorers on recorded examples before the first cohort, as the foundation advises); the rubric conversion rule (Strong = 4–5, Demonstrated = 3, Partial = 2, Not evidenced = 1) is evidence for assessors and is never averaged into the craft score.
- **Hazards:** learners lifting the veterinary example wholesale (the content must come from their own Kestrel evidence); negotiation role-play turning into technical design; the persona being too easy or too hard; time pressure after a heavy week, so keep the tone blameless and remind learners it is formative and non-gating.
- **Cost/safety:** nothing is deployed in this topic. No cloud resources, so no teardown. Do not paste real customer data into scope drafts.
- **Calibration:** rubric validity is unproven in the public literature (foundation note); treat scores as feedback, not verdicts.
- **Wellbeing:** the retry is built in (Monday of Week 4); say so before the lab.

## 8. Sources

URLs opened while preparing this material:

- https://www.betterup.com/blog/minto-pyramid (Minto pyramid, answer-first, SCQA, MECE; creator and dates)
- https://www.aboutamazon.com/news/workplace/an-insider-look-at-amazons-culture-and-processes (working backwards, PR/FAQ structure and length, review process)
- Program documents: `FDE_12Week_Plan.md` §W3.4–W3.7 (R2 criteria, lab pass criteria), `research/04_fde_role_and_customer_skills.md` §3.3 (R2 and R6 criteria, Minto and PR/FAQ notes), `00_Design_Foundation.md` (rubric template, retry rule)

[Unverified] items: https://managementconsulted.com/pyramid-principle/ returned HTTP 403 and was not read; the criticisms of working backwards come from search-result summaries of practitioner commentary (modelthinkers, hackernoon and similar), not from pages opened in full; the "400–450 words per two-minute read" figure is a rule of thumb from typical reading speeds with no source opened. All examples in the learner file are fictional.
