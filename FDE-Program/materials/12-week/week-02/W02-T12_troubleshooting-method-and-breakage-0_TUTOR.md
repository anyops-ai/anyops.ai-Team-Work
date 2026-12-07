# W02-T12 · Troubleshooting method and Breakage 0 — TUTOR GUIDE
> Week 2 · Fri (D10) 13:15–15:15 · Duration: 0 h instruction (a short method pre-brief opens the slot) / 2 h lab · Domains D1, D2 · Block SWF
> Learner companion: W02-T12_troubleshooting-method-and-breakage-0_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- State the loop: observe, hypothesise, predict, test; one change at a time; keep an evidence trail.
- Walk the layers in order (name, connection, certificate, HTTP, application) and say which command answers each layer's question.
- Write a prediction before running a command, and compare it with what happened.
- Say "I did not solve it, here is what I ruled out" without embarrassment.
- Write a five-line blameless postmortem that names a root cause and the signal that proved it.

## 2. Place in the program
- Prerequisites: W01-T03 (`curl -v`, `dig`, `openssl` from the shell; `W1-L2` diagnosis notes), W02-T10 (DNS and TLS vocabulary, the session before), W02-T11 (ALB and health checks, this morning), W02-T03 (journald for the app layer).
- Later topics: W03-T06 (HTTP/TLS/DNS debugging drill); Breakage 1 (coach mode, `W4-L4`) in Week 4; Breakage 2 (guide on the side, `W5-L9`, `W5-L12`) in Week 5; Wheel of Misfortune in Week 6 (`W6-L10`). This slot is rung 0 of Google's Breakage 0–3 scaffold.
- Kestrel link: the first time Kestrel's supervisors say "the tracker is down", the FDE who runs a method calmly is worth more than the one who guesses fast.

## 3. Teaching outline
Suggested 120-minute shape (the plan fixes only the 2 h total): 15 min pre-brief and method, three instructor-driven scenarios of about 30 minutes each, 15 min postmortem writing. Adjust; protect the pre-brief and the postmortem.

### 3.1 Pre-brief: it is fine not to solve it (about 5 min)
Overview: Set the emotional frame before any command is run. Troubleshooting is a series of failures; ruling things out counts as progress.
- Google's SRE training book (Ch. 1) says SREs are taught that "troubleshooting is a series of failures" and that it is OK to go through not figuring out the problem, especially if it rules things out. Chapter 4 calls the approach "play to learn" and uses groups of three.
- This is a rung-0 exercise: the instructor drives, so nobody is being tested on speed.
- Say it twice in the room and once in writing on the board. State that Breakage 0 is not a gate and nobody is graded against the clock.
Teaching cue: read the Chapter 1 sentence aloud. Name a time you were stuck.
Check: what does a "negative result" give you?

### 3.2 The method: observe, hypothesise, predict, test (about 10 min)
Overview: A loop that stops guessing. Each pass narrows the search.
- Observe: exact symptom, exact error text, what changed recently, expected vs actual.
- Hypothesise: one cause, falsifiable. Predict: "if I am right, command X shows Y".
- Test with the smallest, read-only command first. One change at a time; undo it if it did not help.
- Evidence trail: command, output, conclusion, time, in a running log.
Teaching cue: use the unrelated worked incident in the learner file on the board (a service that works locally and refuses remote connections). Ask for predictions before each command.
Check: why predict before running the command?

### 3.3 Layered diagnosis (about 10 min)
Overview: Walk the stack from the bottom, because a failure at one layer hides everything above it.
- Order: name resolution, connection, certificate/TLS, HTTP, application.
- Each layer has a one-line question and a first tool (learner file has the table).
- Stop at the first layer that fails; do not skip to the app because the app is where you feel the pain.
Teaching cue: draw five stacked boxes; ask which tool answers each box.
Check: `curl` says it could not connect. Which layers have you not yet tested?

### 3.4 Breakage 0 format (the main block, about 90 min)
Overview: Instructor drives a screen the room can see; learners work in their trios and predict aloud before every command; the instructor runs it and compares.
- Per scenario: (1) read the symptom; (2) trios write a prediction and a hypothesis; (3) instructor runs the next command; (4) trios compare; (5) log the evidence; repeat until a root cause is proved or time is up.
- Log two things per scenario: `time_to_first_signal` (a proposal, see section 7: time from the symptom being shown to the first output that narrows the layer) and the stall point (where the trio paused longest; use the enumerated stall values).
- It is acceptable for a scenario to end unsolved; the postmortem then names what was ruled out.
Teaching cue: "What do you expect to see?" before every Enter. Rotate who types the prediction.
Check: after each scenario, ask "which layer was it in and which command proved it?"

**Instructor only. Scenario facilitation notes.** The plan names three seeded network faults: `NET-DNS`, `NET-CA`, `NET-IPV6`. The scenario designs themselves are not in the plan; take the exact symptom and reset steps from the instructor kit. High-level mapping from the IDs, to be confirmed against the kit:
- `NET-DNS`: a name-resolution layer problem. Start at layer 1.
- `NET-CA`: a certificate-trust problem. Reachable only after name and connection pass.
- `NET-IPV6`: an address-family path problem at the connection layer.
Do not hand out the fixes. When a trio proves the cause, ask them to state the signal that proved it, not just the change that fixed it. Keep fix details out of the room's slides until after the postmortems are written.

### 3.5 Blameless postmortem, five lines (about 15 min)
Overview: Every trio writes five lines, then a pair swap-reads.
- Lines: impact; timeline in one line; root cause; the signal that proved it; one prevention or detection action.
- Blameless wording: causes are things in systems and processes, not people. SRE book: "You can't 'fix' people, but you can fix systems and processes."
- A postmortem must name the root cause *and the signal that proved it*; the plan's pass criterion says this.
Teaching cue: show the five-line example from the learner file (unrelated incident). Rewrite one blaming sentence together.
Check: rewrite "Sam forgot to open the port" as a blameless line.

## 4. Labs and project work linked to this topic
| Lab | Hours | Deliverable | Pass criteria (from the plan) |
|---|---|---|---|
| `W2-L12` Breakage 0: network faults (instructor-driven) (D1, D2) | 2 | Diagnostic checklist completed with the instructor + 5-line blameless postmortem | Checklist followed in order; time_to_first_signal and stall point logged; postmortem names root cause and the signal that proved it |

Flag in the plan: FAULT: NET-DNS, NET-CA, NET-IPV6. Breakage 0 is a scaffold, not a gate; see the retry rule only for customer labs (not applicable here).

## 5. Common misconceptions and stall points
- "A good engineer fixes it fast." Say what an unsolved-but-narrowed result is worth.
- Freezing when an instructor drives (plan stall point 5). Invite predictions before each command; take a prediction from the quietest trio first.
- Changing three things at once because the first change "did nothing". Make a rule: revert before the next change.
- Jumping to the application logs on layer 5 when the connection layer has not been checked.
- Mixing tools: `curl` checks the hostname by default but `openssl s_client` does not (taught in W02-T10). Expect confusion.
- Writing the postmortem as a story of who did what. Redirect to systems and signals.
- Not writing down the evidence. The checklist is graded on order and the log.

## 6. Checks for understanding
1. *What are the four steps of the method?* Observe, hypothesise, predict, test.
2. *Why one change at a time?* Otherwise you cannot tell which change had the effect.
3. *Name the layer order.* Name, connection, certificate/TLS, HTTP, application.
4. *What does a good postmortem line "root cause" need beside it?* The signal (command output) that proved it.
5. *Why is "it is fine not to solve it" said before the exercise?* To lower the fear of failing, so learners explore and predict openly.
6. *Rewrite blamelessly: "The engineer deployed the wrong config".* "The deploy process allowed a config that did not match the target environment."

## 7. Facilitation notes
- Pairing: trios (the Google finding is that three works best; mix experience). One types the prediction, one reads output aloud, one writes the evidence log.
- Escalation ladder 0/10/25/40 still applies inside trios between instructor commands; during the drive the instructor is the 0-minute resource.
- Pre-stage: the three scenario environments reset and verified before 13:15; a shared screen; a checklist template (learner file section 6 has the layout); a stopwatch for `time_to_first_signal`; the enumerated stall values list; room for a phone-style "pager" prop is optional (Google hands out a pager; here a printed symptom card works).
- Define terms for the log before starting (they are not defined in the plan): `time_to_first_signal` = minutes from the symptom being shown to the first command output that narrows the problem to a layer; stall point = the last checklist step completed before the longest pause. [Judgment: proposal to keep records comparable across cohorts; confirm with the program lead.]
- No coaching hints are withheld unkindly, but record them with timestamps.
- Safety/cost: nothing here needs billable resources if the scenarios run on local or pre-built training hosts. Do not require real AWS credentials. Do not paste any customer data.
- Keep tone: nobody is racing. Do not reveal faults early by naming the commands you will run next.
- Hand-off: collect the five-line postmortems and checklists for the Friday retro (17:15) and for mentor 1:1s.

## 8. Sources
Opened and read:
- Google, *Training Site Reliability Engineers* (Petoff, van Winkel, Yoshioka), the PDF at https://sre.google/static/pdf/TrainingSiteReliabilityEngineers.pdf (served from static.googleusercontent.com). Text extracted locally. Chapter 1 contains the sentence on troubleshooting being a series of failures and "OK to go through the process of not figuring out the problem"; Chapter 4 (Instructional Design Principles) contains "The Breakage Service", "Play to learn", groups of three, and Table 4-1 (Breakage 0 "Sage on the Stage", Breakage 1 "Coach", Breakage 2 "Guide on the Side", Breakage 3 "Consultant").
- https://sre.google/sre-book/effective-troubleshooting/ (hypothetico-deductive method, triage, examine, diagnose, test and treat, negative results).
- https://sre.google/sre-book/postmortem-culture/ (blameless wording; what to include).

[Unverified] The scenario designs for `NET-DNS`, `NET-CA`, `NET-IPV6` (not in the plan). The layer mapping above is inferred from the IDs.
