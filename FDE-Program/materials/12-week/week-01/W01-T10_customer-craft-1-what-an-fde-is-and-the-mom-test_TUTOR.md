# W01-T10 · Customer craft 1: what an FDE is, and the Mom Test — TUTOR GUIDE
> Week 1 · Fri 13:15–16:15 (Customer Lab 1, 3 h: 30-min micro-lesson, 45-min rewrite drill, 60-min recorded calls, 45-min debrief); retry Mon 09:00–09:30 of Week 2 (W02-T13) · 3 h (lab-format, instruction-heavy first 30 min) · Domain D6 Customer Craft · Block CUS
> Learner companion: W01-T10_customer-craft-1-what-an-fde-is-and-the-mom-test_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Give a one-minute, honest account of what an FDE is and is not, and name at least two failure modes (for example consulting drift, octopus codebase).
- State the three Mom Test rules and apply them to their own questions.
- Rewrite leading, hypothetical and generic questions into questions about specific past events.
- Run a 15-minute discovery call with a vague client: probe behind the stated ask, keep their own talk share at or below about 40%, confirm understanding back, agree a next step, and not pitch.
- Read their own R1 feedback as evidence about observable behaviour.

## 2. Place in the program
- **Prerequisites:** W01-T01 (norms, how to ask for help), and for context the whole first week (the learner has just shipped the exception-note service in W01-T07 and will soon meet the customer whose business it serves).
- **Later topics:** Week 2 W02-T13 (stakeholder maps, one-page problem statements; Monday retry of this call, R1 and R2), Week 3 W03-T11 (scope documents, PR/FAQ, negotiation; R2 and R6), and the recurring Customer Lab on odd weeks. G0 also includes a mock discovery call (Tue 13:15–13:45) scored on the same R1 shape; do not discuss the G0 call content here.
- **Kestrel Freight:** the Friday client is the Kestrel COO, a synthetic scripted-vague persona. The week-1 ship is deliberately the first slice of what the COO really needs, so learners see the call and the build connect when the hidden problem comes out in debrief or later.
- **Research note:** customer skill is a practice skill: weekly reps, recorded feedback, retries, escalating realism. There is almost no public, validated curriculum for FDE customer skills; this thread is assembled from adjacent disciplines and its efficacy is untested. Say so if learners ask.

## 3. Teaching outline

### 3.1 Micro-lesson, part 1: what an FDE is and is not (8 min)
Overview: the title is contested (a16z calls the original move "title arbitrage"; Latent Space says it now covers anything vaguely customer-facing). The program's definition: an engineer who ships production code embedded with a customer, owns the outcome, and feeds learning back into a reusable product.
- Three flavours (embedded enterprise, AI-vendor agent engineer, B2B scale-up) and the "one customer, many capabilities" framing.
- Failure modes: consulting drift, octopus codebase, orphaned hacks, local win with no upstream signal, scope creep, overstating capability.
- Teaching cue: ask "who has seen a job post that says FDE? what did it actually describe?" Then place two on the contrasts table (SE, solutions architect, consultant, support).
- Check: what is the difference between an FDE and a consultant?

### 3.2 Micro-lesson, part 2: the three rules (22 min)
Overview: talk about their life, ask about specific past events, talk less. Stated ask versus real problem. Fluff (generics, future promises, hypothetical maybes) and compliments.
- Demonstrate both bakery-style conversations (pitch vs past event) live, with a learner as the "owner" playing it straight. Show the talk-share word count.
- Probe ladder ("walk me through it", "what happened next", "what did it cost", "can you show me", "who else", "anything I should have asked").
- Call shape: open, context, specific event, confirm back, close with a next step.
- Caveat to state out loud: the program's research used secondary summaries of the book (Michael Lynch's report, the official site); the book itself was not read.
- Teaching cue: do one live rewrite of a bad question together, then ask learners to rewrite the next one silently.
- Check: what kind of question can the customer answer without knowing what you sell?

### 3.3 Question-rewrite drill (45 min)
Overview: pairs rewrite a stack of bad questions into past-event questions; swap and critique; then each learner writes their five graded rewrites for the deliverable.
- Use a bank of 15–20 bad questions across non-Kestrel domains (the learner file has 18 worked examples; do not reuse them verbatim for the graded five).
- Rules of the drill: one question, short, answerable only with a story or evidence.
- Teaching cue: collect weak rewrites on the board ("would you…" snuck back in; compound questions; leading summaries). Praise specific improvements.
- Check: read your rewrite aloud; could the customer answer yes or no?

### 3.4 Recorded discovery calls (60 min)
Overview: each learner has a 15-minute recorded call with the scripted-vague Kestrel COO (a trained role-player). With four calls per hour per role-player, run parallel rooms for a larger cohort [Judgment on staffing]. Recorded with consent; the recording is the assessment artifact.
- The learners prepare 8–10 past-event questions and an opening and closing.
- Role-player guidance: see section 4A (instructor only).
- The facilitator keeps time, and logs the three R1 measures from the recording afterwards (talk share is computable from the transcript).
- Teaching cue: stay out of the room; no coaching during the call. Note one strong moment and one miss per learner for the debrief.
- Check (afterwards): what was the first question that produced a specific story?

### 3.5 Debrief (45 min)
Overview: each learner watches or reads a short clip from their own call and names one thing they would change. Then the group sees one anonymised strong clip and one common miss. R1 levels are explained; ratings are given with a quote from the recording.
- Reveal order matters: ask learners what they think the COO's real problem is *before* confirming (instructor only, section 4A). Many will not have found it; that is expected.
- Explain the Monday retry (0.5 h, counted in Week 2) and that R1 is formative and non-gating.
- Teaching cue: show talk-share numbers next to behaviours (silence, stacking, summarising too early).
- Check: what would you ask in the first two minutes next time?

## 4. Labs and project work linked to this topic

| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W1-L9` Customer Lab 1: what an FDE is; the Mom Test; first discovery call (D6) | 3.5 (3 h Friday + 0.5 h Monday retry, counted in Week 2) | Recorded 15-min discovery call with the scripted-vague Kestrel COO + 5 rewritten questions | R1 >=3 on: past events not hypotheticals; underlying problem surfaced or probed; learner talk share <=40%. Flag: CUSTOMER (R1) |

R1 (plan §W1.5; research 04 §3.3): asked about specific past events; surfaced or probed the underlying problem; learner talk share <= ~40%; confirmed understanding back; did not pitch a solution. Scale: 1 Not evidenced, 2 Partial, 3 Demonstrated, 4 Strong, each tied to a quote or artifact. The foundation's conversion rule treats Strong as 4–5, Demonstrated as 3, Partial as 2, Not evidenced as 1, used as evidence and never averaged straight into the craft score. Rubric validity is unproven; calibrate on recorded examples.

Note on hours: the plan schedules Customer Lab 1 as 3 h on Friday and lists W1-L9 at 3.5 h because the retry (0.5 h) is counted in Week 2. Keep both numbers straight in announcements.

### 4A. Instructor only: the persona
Do not share this section or its contents with learners before the debrief.

| | |
|---|---|
| Stated ask | "We want an AI chatbot for our customers." |
| Hidden real problem (revealed only to good questions) | Drivers send delivery-exception notes by WhatsApp and email; supervisors retype them into a shared spreadsheet; the on-time KPI the COO sees every Monday is wrong; late penalties cost real money |
| Flatters bad questions | "Great question!" then a vague answer to any leading or hypothetical question |
| Rewards good questions [Judgment: elaboration, not in the plan] | Gives a specific recent event (a Monday meeting where the KPI looked wrong, a late penalty, a supervisor's afternoon spent retyping) when asked "tell me about the last time" |

Role-player mechanics [Judgment, not from the plan]: answer the first leading or hypothetical question with praise and a general statement; answer a past-event question with a concrete, bounded detail, then wait; reveal the next layer only when asked about a specific event or number; never volunteer the solution; if the learner pitches, show polite interest and say nothing new. Avoid making the persona hostile; the exercise is about question quality. Keep each reveal short enough that the learner must keep asking.

Link to the ship: the exception-note service built in W01-T07 is the first slice of what this client needs. Do not say so until the debrief; then connect them ("what did your service take as input?").

## 5. Common misconceptions and stall points
- "Good rapport equals good discovery." Rapport helps; evidence is what you leave with.
- "Asking about the customer's problem means asking 'what is your problem?'" Too abstract; ask for the last time it happened.
- "I should show I understand by proposing solutions." Hold the pitch; confirm back instead.
- "Silence is awkward, so I fill it." Practise counting to three.
- "A hypothetical is fine if it's polite." It gets a polite yes.
- Learners who are too shy: lower the stakes by pairing them in the drill; remind them that the first call is a baseline and the retry is scheduled.
- Learners who dominate: show their talk-share number; coach short questions and one at a time.
- Do not confuse this with G0: the mock discovery call at G0 (Tue) is a diagnostic; this lab is taught and scored formatively. Learners may mention it; do not discuss its content.
- Wellbeing: recorded calls are stressful; acknowledge it. Blameless language in the debrief. 40-hour week applies; no prep required after 17:45.

## 6. Checks for understanding
1. What are the three rules? *Talk about their life, ask about specific past events, talk less.*
2. Why not ask "would you use it?" *It is a hypothetical; people predict kindly and wrongly.*
3. Rewrite "Don't you think reports are slow?" *"Tell me about the last time a report was late. Who was waiting?"*
4. What does a stated ask look like? *A solution the customer has imagined ("we want an X").*
5. What is the talk-share threshold? *About 40% or less.*
6. Name two closing questions. *"Who else should I talk to?" and "Is there anything I should have asked?"*

## 7. Facilitation notes
- **Format:** mixed full-room and pairs. Trios from Wednesday remain for drill pairs; rotate partners for the critique round.
- **Ladder:** the 0/10/25/40 ladder applies to the drill (stuck on a rewrite) but not to the calls: no coaching during a call.
- **Recording:** obtain consent; store recordings in the program's agreed location; tell learners who can see them. Learners can ask for a recording to be deleted per program policy [confirm policy with program owner].
- **Logistics:** a quiet room per role-player, a timer visible to the learner, a transcript tool (check privacy settings) or manual word counts from the recording, a printed R1 sheet and the probe ladder.
- **Staffing risk:** role-players must stay consistently vague. Brief them on section 4A; do a five-minute dry run.
- **Pre-stage:** the bad-question bank (not the learner file's list); five sample "good" and "weak" clips from an earlier session if available; rubric sheet with the study-aid language clearly marked as a study aid.
- **Do not leak:** do not reveal the hidden problem in the micro-lesson or the drill. In the drill, use non-Kestrel domains.
- **Scoring:** log R1 per criterion with a quote; compute talk share from the transcript; stall points as enumerated values.

## 8. Sources
Opened 2026-12-07:
- https://mtlynch.io/book-reports/the-mom-test/ (secondary summary; the three rules, fluff, compliments, commitment)
- https://www.momtestbook.com/ (author and core idea; does not list the rules)
- https://a16z.com/forward-deployed-job-titles/
- https://latent.space/p/forward-deployed-engineer-best-practices
- https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers
- Program documents: FDE_12Week_Plan.md lines 189–327 (Week 1, persona and R1), 00_Design_Foundation.md (R1–R9 conversion rule, escalation ladder), research/04_fde_role_and_customer_skills.md (role definition, failure modes, R1 criteria).
- Not opened by me, carried from the research notes: the claims about Palantir and AI-lab hiring levels, and a 2026 Pragmatic Engineer update on platform contribution [Unverified date and content].
- The learner file's word-count script was run locally on sample transcripts.
