# Troubleshooting method and Breakage 0
> Week 2 · Topic W02-T12 · Read before Friday 13:15, and again when you write your postmortem · About 35 min to read

## What you will learn
- A repeatable troubleshooting loop: observe, hypothesise, predict, test.
- Why you change one thing at a time and keep an evidence trail.
- How to walk the layers in order (name, connection, certificate, HTTP, application) and which command answers each layer's question.
- How to run an investigation you may not finish, and why "I ruled these out" is a good result.
- How to write a five-line blameless postmortem.
- What a Breakage 0 session looks like, so you know what to do when the instructor drives.

## Why this matters for a Forward Deployed Engineer
At Kestrel Freight, a supervisor messages you: "the tracker is broken, I can't submit anything". You are alone, the COO is waiting, and there are fifteen things that could be wrong. A new engineer starts changing settings. An experienced one writes down the exact symptom, picks the lowest layer that could be at fault, and makes a prediction before typing a command. The customer cannot see your reasoning, but they can see whether you are calm, whether you narrow the problem quickly, and whether you tell them honestly what you know and do not know. This chapter teaches the habits behind that. On Friday afternoon you practise them with an instructor driving the keyboard, which is deliberately a low-pressure setting.

## Before you start
- W01-T03 (`curl -v`, `dig`, `openssl s_client`, `ss`) and `W1-L2` diagnosis notes. You do not need to remember every flag; this chapter lists the ones used.
- W02-T10: DNS and TLS vocabulary (read it first if you have not).
- W02-T11: ALB health checks (one source of "it was working a minute ago" problems).
- W02-T03: journald for reading application logs.
- Every command output in this chapter marked **tested locally** was produced on a laptop with Python 3 and curl. The address is replaced by `192.0.2.44` (a documentation address) for readability. Anything else is **illustrative**.

## 1. Troubleshooting is a series of failures

Google teaches its site reliability engineers a stance worth borrowing. In *Training Site Reliability Engineers* the authors write that during troubleshooting SREs should follow a scientific method: formulate hypotheses and rule some out, and that Google teaches that "troubleshooting is a series of failures, and it's OK to go through the process of not figuring out the problem, especially if it helps them rule things out". They also stress that on-call engineers are not alone: they may be the first responder, but a large group stands behind them.

Chapter 4 of the same book describes how Google runs its hands-on exercises: a purpose-built *Breakage Service*, students working in groups of three, and a "play to learn" attitude, because adult learners in business settings are already stressed about being new and passing a class. It uses a ladder from heavy to light help: in **Breakage 0** the instructor drives the entire time from start to finish (the book's table names the teaching style "Sage on the Stage"), in Breakage 1 the instructor coaches, in Breakage 2 acts as "Guide on the Side", and in Breakage 3 acts as a consultant while students work independently.

Our Friday afternoon is that first rung. Three consequences:

1. **It is fine not to solve it.** A trio that can say "we ruled out these three things, here is the evidence" has done the job. The exercise is graded on whether you followed the method and wrote things down, not on speed.
2. **Predicting is the skill.** The instructor will run the commands. Your job is to say, before each one, what you expect and why.
3. **Nobody is being tested on the clock.** Breakage 0 is a scaffold, not a gate.

## 2. The method: observe, hypothesise, predict, test

Troubleshooting, as the Google SRE book puts it, applies the hypothetico-deductive method: start from observations and what you know about the system, form hypotheses about causes, and test them. In practice, four moves:

**Observe.** Write the symptom precisely before touching anything.
- What exactly is wrong? Quote the error message, status code and time.
- What did you *expect*? A good problem report states expected behaviour, actual behaviour and how to reproduce it.
- What changed recently? Systems tend to keep behaving the same way until something changes.
- Who and what is affected? Everyone, one user, one network, one region?

**Hypothesise.** Propose one candidate cause that could explain *all* the observations. Prefer probable and simple causes over exotic ones ("when you hear hoofbeats, think of horses, not zebras", as the SRE book says).

**Predict.** Before you run a command, write down: "If my hypothesis is right, this command will show ____. If it is wrong it will show ____." This is the habit that turns a command into an experiment. It also makes a surprise visible: if the output contradicts your prediction you have learned something, even if the prediction was wrong.

**Test.** Run the smallest, safest command that can tell the two outcomes apart. Prefer read-only commands. Compare the result with your prediction. Then either narrow (hypothesis confirmed, go deeper) or discard (hypothesis ruled out, pick the next).

Two rules keep the loop honest:

- **One change at a time.** If you change three things and the problem goes away, you do not know which change fixed it, and the other two changes are unreviewed risk. If a change does not help, undo it before trying the next.
- **Keep an evidence trail.** For every step write the command, the output (or the key line), your conclusion, and the time. Your evidence trail is how a teammate picks up your investigation, how you write the postmortem afterwards, and how you avoid retesting the same thing twice.

The SRE book makes the point about failed experiments directly: negative results are valuable, because they settle questions and prevent repeated work, and should not be ignored or discounted.

## 3. Layered diagnosis

Network services fail in layers, and a failure at a lower layer hides everything above it. If the name does not resolve, nothing else can be tested. So test from the bottom, and stop at the first layer that fails.

```text
 5  application   the program itself answers correctly
 4  HTTP          a request gets a sensible status code and body
 3  certificate   the TLS handshake completes and the certificate verifies
 2  connection    a TCP connection can be opened to that address and port
 1  name          the hostname turns into an address
```

For each layer, a one-line question and a first tool:

| Layer | Question | First tools | A good result looks like |
|---|---|---|---|
| 1 Name | Does the hostname resolve, to what, according to whom? | `dig <name>`, `dig @<server> <name>` | An answer section with the address you expect |
| 2 Connection | Can I open a connection to that address and port? | `curl -v` (watch the "Trying…/Connected" lines), `nc -zv <host> <port>` | `Connected to ...` |
| 3 Certificate | Does the handshake finish and does the certificate verify for this name? | `curl -v https://...`, `openssl s_client -connect host:443 -servername host -verify_hostname host` | `Verify return code: 0 (ok)` and no hostname error |
| 4 HTTP | Does a request get the expected status? | `curl -i <url>` | A status line such as `HTTP/1.1 200 OK` |
| 5 Application | What does the program say? | the application log, `journalctl -u <service>`, the process list | A log line explaining the failure |

Notes on the table:

- You met these tools in W01-T03 and W02-T10. `curl` verifies hostnames by default; `openssl s_client` does not unless you give it `-verify_hostname`. If they disagree, say so in your evidence trail; the difference is information.
- The layers are the same whether the service is local, in a VPC, or behind an ALB. Add one question at the HTTP layer if a load balancer is involved: are the targets healthy? (W02-T11).
- If a layer passes, write down "layer N passed because ..." with the output, then move up. That sentence is a negative result worth keeping.

## 4. A worked incident (unrelated to Friday's exercise)

A small online bookshop has an internal admin page. A developer starts it on a test machine and says: "It works on the machine, but my colleague on the same network cannot open it." This is a **made-up** incident, but everything below was **tested locally**.

### 4.1 Observe

Symptom, written precisely:

```text
From the colleague's machine:
  curl http://192.0.2.44:8770/
  curl: (7) Failed to connect to 192.0.2.44 port 8770 after 1 ms: Couldn't connect to server
Expected: the page "Shop".
Works locally on the server itself.
Recent change: the service was started this morning with a one-line Python command.
```

### 4.2 Layer 1: name

The colleague typed an IP address, not a name, so there is nothing to resolve. **Layer 1 not applicable; the address is given.** (Write that down. Do not skip layers silently.)

### 4.3 Layer 2: connection

Hypothesis A: "A firewall is blocking port 8770 between the machines."
Prediction: "If this is a firewall, a connection from the *same machine* using its own network address will also fail or hang, and a connection to the loopback address will work."

Hypothesis B: "The service is listening only on the loopback address."
Prediction: "If B, the connection attempt to the machine's network address will be *refused* immediately (not time out), and a connection to the loopback address will work."

Note that the two hypotheses predict different things. A refused connection (the `after 1 ms` in the error, and "Connection refused") means something on that machine answered and said no, usually because nothing is listening on that address and port. A firewall that silently drops packets usually produces a *timeout*, not an instant refusal. [Behaviour varies by firewall; some firewalls reject. Treat it as evidence, not proof.]

Run from the server itself:

```text
$ curl -sv -m 3 http://192.0.2.44:8770/ 2>&1 | grep -E "Trying|refused|Failed"
*   Trying 192.0.2.44:8770...
* connect to 192.0.2.44 port 8770 from 192.0.2.44 port 57696 failed: Connection refused
* Failed to connect to 192.0.2.44 port 8770 after 1 ms: Couldn't connect to server

$ curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8770/
200
```

The loopback address works and the machine's own network address is refused, even from the machine itself. That matches prediction B and does not fit a network firewall between machines (the failure happens without any network in between).

### 4.4 Narrow with one more read-only command

Prediction: "If B is right, the listing of listening sockets will show the service bound to `127.0.0.1` and not to all addresses."

```text
$ lsof -nP -iTCP:8770 -sTCP:LISTEN | awk 'NR>1{print $1,$9,$10}'
Python 127.0.0.1:8770 (LISTEN)
```

Confirmed. (On Linux you would use `ss -ltnp` for the same question; the column to read is "Local Address:Port".) The root cause is that the service was started with a command that tells it to bind to the loopback address only:

```text
python3 -m http.server 8770 --bind 127.0.0.1
```

### 4.5 One change, then verify

Change only the bind address (all addresses on the machine). In a real shop you would also ask whether exposing an admin page on all interfaces is acceptable, and what authentication it has. Making a service reachable is a security decision, not just a fix.

```text
python3 -m http.server 8770 --bind 0.0.0.0
```

Re-check at the layer that failed, and then at the layers above it:

```text
$ lsof -nP -iTCP:8770 -sTCP:LISTEN | awk 'NR>1{print $1,$9,$10}'
Python *:8770 (LISTEN)

$ curl -s -w "\n%{http_code}\n" http://192.0.2.44:8770/
<h1>Shop</h1>

200
```

### 4.6 The evidence trail for this incident

A trail a teammate could pick up:

```text
10:02  Symptom: remote curl -> "Failed to connect ... Couldn't connect to server"; local works.
10:03  L1 name: n/a (IP given).
10:04  H-A firewall: predicted remote-style connect from same host also hangs. Observed: refused in 1 ms. Not supported.
10:05  H-B loopback-only bind: predicted refused on network address, OK on 127.0.0.1. Observed: yes.
10:06  lsof shows 127.0.0.1:8770 (LISTEN). H-B confirmed.
10:07  Change: restart with --bind 0.0.0.0 (single change).
10:08  lsof shows *:8770. Remote curl returns 200 with the page. Layers 2 and 4 verified.
```

What to notice: two hypotheses, each with a prediction that separates it from the other; one change; verification at the layer that failed. Nothing here needed cleverness. It needed discipline.

## 5. When you do not solve it

Sometimes the clock runs out or the trail goes cold. The professional move is to hand over cleanly:

```text
STATUS (unresolved)
Symptom: ...
Ruled out (with evidence): layer 1 (dig shows the expected address), layer 2 (connect succeeds)...
Not yet tested: layer 3 onward.
Current best hypothesis and why: ...
Next step I would take: ...
Needs from you: ...
```

This note is useful to the next person, to the customer ("here is what we know and do not know") and to you tomorrow. In a drill it is a full-credit result. Say it aloud once so it stops feeling like failure: "I did not find the cause. I can show you what I eliminated."

Some habits that help when stuck (no tricks, just discipline):

- Re-read the **exact error text** slowly. Many errors say which layer they come from.
- **Bisect**: if you cannot tell whether the problem is before or after some point in the path, test at the midpoint.
- Ask what **changed** in the last day (a deploy, a certificate renewal, a DNS edit, a scaling event).
- Compare with a **working** case: another host, another user, yesterday's behaviour.
- **Ask for help** using your trail. The 0/10/25/40-minute ladder from Week 1 applies: at 10 minutes tell your trio what you tried; at 25 minutes call the floating instructor with the trail; at 40 minutes expect someone to sit with you.

## 6. Breakage 0: how Friday afternoon works

**Format.** The instructor sits at the keyboard and the screen is shared. You work in your trio. There are several seeded network problems, one at a time. For each:

1. The instructor shows the symptom: what a user or monitor would report.
2. Your trio writes down a hypothesis and a prediction ("I expect this command to show...").
3. The instructor runs a command. You compare the output with your prediction.
4. Your trio updates its evidence trail.
5. Repeat until the cause is proved or time is called. Unsolved is allowed.

**What you hand in.** The plan asks for a diagnostic checklist completed with the instructor and a five-line blameless postmortem. The checks are: the checklist was followed in order; `time_to_first_signal` and your stall point were logged; and the postmortem names the root cause and the signal that proved it. You will be told exactly how the two logged items are measured at the start (they are not defined in the plan). Roughly: `time_to_first_signal` is how long from the symptom being shown to the first command output that narrowed the problem; the stall point is where your trio paused longest.

A checklist layout you can copy into your notes:

```text
Scenario:   __________   Start time: ____
Symptom (exact words): ____________________________________
Layer   Prediction (before)      Command run       Output (key line)     Result vs prediction
1 name
2 connection
3 certificate
4 http
5 application
First signal at: ____   Longest pause (stall) after step: ____
Root cause (if proved): ______   Signal that proved it: ______
Ruled out: ______
```

This chapter deliberately uses a different incident from the ones you will see. It teaches the method and the tools; it does not tell you what you will find on Friday.

## 7. Blameless postmortems

A **postmortem** is a written record of an incident: what happened, what the impact was, what caused it, and what will change. Google's SRE book describes postmortems as a learning opportunity, not a punishment. A **blameless** postmortem focuses on contributing causes without blaming individuals or teams, assuming everyone acted on the information they had. The book's reasoning: you cannot "fix" people, but you can fix systems and processes. Removing blame also lets people report problems early without fear.

Typical contents (the book mentions impact, root causes, triggers, action items; templates add a timeline): summary, impact, timeline, root cause, how it was detected, what to do next.

Your Friday postmortem is five lines. A structure that fits, with an example from the bookshop incident above:

```text
1 Impact:     The admin page was unreachable from other machines from 09:40 to 10:08 (28 minutes); no data was lost.
2 Timeline:   Service started 09:40; first report 10:02; cause found 10:06; fixed 10:07.
3 Root cause: The service was started bound to the loopback address only, so it accepted connections only from the same machine.
4 Signal:     lsof showed the listener at 127.0.0.1:8770; a connection to the machine's network address was refused in 1 ms while 127.0.0.1 returned 200.
5 Action:     Add a post-start check that connects from another host, and write the intended bind address in the service's runbook.
```

Why this is good:

- Line 1 gives impact in time and consequence, not in feelings.
- Line 3 describes a system property ("bound to loopback only"), not a person.
- Line 4 names **the signal that proved it**: this is the line most beginners omit, and the plan's pass criterion asks for it.
- Line 5 is one concrete prevention or detection action. A better future depends on what changes, not on who is sorry.

Blameless rewrites:

| Blaming | Blameless |
|---|---|
| "Dana forgot to open the port." | "The deploy checklist did not include a check from outside the host." |
| "The developer used the wrong flag." | "The start command's default bind address differed from the intended one and nothing verified it." |
| "Ops should have noticed." | "No alert covered reachability from another network." |

## Common mistakes and how to avoid them
- **Guessing instead of predicting.** Write the expected output first, every time.
- **Changing several things at once.** Revert, then change one thing.
- **Skipping layers.** The layer you skip is often where the fault is.
- **Trusting one tool.** `curl` and `openssl s_client` can differ; know why.
- **No evidence trail.** You cannot hand over, or write the postmortem, from memory.
- **Treating "unsolved" as failure.** A well-documented elimination is a result.
- **Blame in the postmortem.** Describe systems and signals, not people.
- **Naming a root cause with no proof.** If you cannot name the signal, say "probable cause".
- **Fixing the symptom only.** The postmortem's action line should change detection or prevention, not only the instance.

## Try it yourself
1. **Prediction drill.** On your own machine, start `python3 -m http.server 8770 --bind 127.0.0.1` in a folder with an `index.html`. Before each command, write what you expect, then run: a `curl` to `127.0.0.1`; a `curl` to your machine's network address; a socket listing for port 8770. A good answer records three predictions, three outputs and whether each matched.
2. **Make a negative result.** Pick a name you can query (for example `example.com`) and write a hypothesis ("the name resolves to an address") and the prediction for `dig`. Run it. Write one line saying what you now know and what you still do not.
3. **Layer map.** Take a service you used earlier this week (your Lambda URL, your ALB or a local container). For each of the five layers write the exact command you would run and one line describing a good result.
4. **Write an unsolved-status note** for an incident you did not solve in an earlier lab, using the section 5 template. A good answer lists what was ruled out *with evidence*, not just feelings.
5. **Blameless rewrite.** Rewrite these three sentences without naming a person and with a system or signal as the subject: "Priya deployed on a Friday." "The intern broke the database." "Nobody read the alert."

## Self-check
1. What are the four moves of the method?
2. Why do you write a prediction before running a command?
3. Why change only one thing at a time?
4. In what order do you test layers, and why?
5. A connection is refused instantly, versus a connection that hangs until it times out. What different causes does each suggest?
6. What is a negative result and why is it valuable?
7. What must the "root cause" line of a postmortem be accompanied by?
8. What does a Breakage 0 session ask of the learner, given that the instructor drives?

<details>
<summary>Answers</summary>

1. Observe, hypothesise, predict, test.
2. It turns the command into an experiment: a mismatch between prediction and output shows you learned something, and it stops you rationalising any output afterwards.
3. Otherwise you cannot tell which change had an effect, and unneeded changes become new risk.
4. Name, connection, certificate, HTTP, application, from the bottom up, because a failure at a lower layer hides everything above it.
5. Refused instantly usually means something answered and said no (nothing listening on that address and port, or an explicit reject). A hang until timeout often suggests packets being dropped (for example a filtering device) or an unreachable path. Behaviour varies, so treat it as evidence, not proof.
6. A test whose result rules a hypothesis out. It narrows the search and prevents repeating the test.
7. The signal (command output or metric) that proved it.
8. Predict before each command, compare with the output, keep the evidence trail, follow the layers in order, and write a five-line blameless postmortem. Not solving every scenario is acceptable.
</details>

## Glossary
- **Hypothesis:** a specific, testable proposed cause.
- **Prediction:** what you expect a command to show if the hypothesis is true.
- **Evidence trail:** your ordered record of commands, outputs and conclusions.
- **Layer:** a level of the stack (name, connection, certificate, HTTP, application).
- **Bisect:** test at the midpoint of a path to halve the search space.
- **Negative result:** a test outcome that rules something out.
- **Postmortem:** a written record of an incident and what will change.
- **Blameless:** focused on systems and processes, assuming people acted on what they knew.
- **Root cause:** the underlying condition that, if fixed, prevents recurrence.
- **Breakage 0:** the first, instructor-driven rung of a scaffolded incident exercise.
- **Loopback address:** the address (127.0.0.1) a machine uses to talk to itself.

## Further reading
- https://sre.google/static/pdf/TrainingSiteReliabilityEngineers.pdf : Chapter 1 for the "series of failures" stance; Chapter 4 for the Breakage Service, "play to learn" and the Breakage 0 to 3 ladder. Free PDF.
- https://sre.google/sre-book/effective-troubleshooting/ : the hypothetico-deductive method, triage, examine, diagnose, test and treat, and why negative results matter.
- https://sre.google/sre-book/postmortem-culture/ : blameless postmortems and what makes them work.

## How this connects to your lab
In `W2-L12` (2 h) your instructor drives network-fault investigations while you and your trio predict before each command and keep an evidence trail. The deliverable is a diagnostic checklist completed with the instructor and a five-line blameless postmortem. The plan's pass criteria are: the checklist is followed in order; `time_to_first_signal` and your stall point are logged; and the postmortem names the root cause and the signal that proved it. Bring the layer table, the prediction habit and the five-line structure. Do not bring a theory of what the faults will be; the point is to find out from evidence.
