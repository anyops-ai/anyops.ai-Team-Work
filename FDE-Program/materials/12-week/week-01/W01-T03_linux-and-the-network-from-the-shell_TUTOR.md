# W01-T03 · Linux and the network from the shell — TUTOR GUIDE
> Week 1 · Tue 15:45–17:45 · 0 h instruction slot / 2 h lab (run a 15–20 min briefing at the start, then the lab) · Domain D1 · Block SWF · Lab W1-L2 (fault: NET-PROXY, variant)
> Learner companion: W01-T03_linux-and-the-network-from-the-shell_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Apply observe, hypothesise, test, record, working up the layers (name, port, proxy, TLS, HTTP, permissions).
- Use `ss`, `curl -v`, `dig`, `openssl s_client`, `ls -l` and `id` to prove where a fault sits.
- Read curl's exit codes and `-v` prefixes, a dig answer and status, a TLS verify error, and a path's permissions.
- Write for each finding the command that proved it.

## 2. Place in the program
- **Prerequisites:** W01-T02 (shell habits, exit codes, pipes); W01-T01 (ladder, help-request habits).
- **Later topics depend on it:** Week 2 Linux operations (W02-T03), VPC reasoning (W02-T02), TLS concepts (W02-T10) and the troubleshooting method with Breakage 0 (W02-T12); Week 3's HTTP/TLS/DNS debugging drill (W03-T06). The `G0-LAYERED` baseline the day before is observed, not taught; do not reference it.
- **Kestrel link:** a nightly export for the Monday KPI fails and nobody has a runbook. The skill is cutting the problem down with evidence.

## 3. Teaching outline

### 3.1 The method and the layer model (about 15 min)
**Overview.** Observe, hypothesise, test, record. Test from the bottom of the stack: name, port, proxy, TLS, HTTP, application. Change one thing at a time; keep a notes file.
- A hypothesis must be disprovable; "the network is flaky" is not.
- The notes line: symptom, hypothesis, command, output, conclusion. The lab asks for "the command that proved it".
- **Cue:** draw the layer table; ask which tool answers which row.
- **Check:** "Why record a hypothesis that turned out wrong?"

### 3.2 Processes and ports (about 15 min)
**Overview.** Process and PID; listening versus connected; bind address (loopback versus all interfaces); `ss -tlnp` (Linux) or `lsof -nP -iTCP -sTCP:LISTEN` (macOS).
- Read the Local Address column; "listening" is not "reachable".
- "Address already in use" means another process owns the port.
- **Cue:** start a server bound to loopback, show it from the server and from a second machine; ask learners to predict the result.
- **Check:** "What does `127.0.0.1:8081` in `ss` mean to a remote client?"

### 3.3 `curl -v`, exit codes and timings (about 20 min)
**Overview.** curl walks the stack and shows where it stopped. Prefixes `*`, `>`, `<`; the status line; exit codes 6, 7, 28, 35, 56, 60 map to layers; `--write-out` timings are cumulative; `--resolve` isolates DNS; `-k` is a diagnostic only.
- Read the `Trying` line: which address, which port.
- **Cue:** run the same request against three targets (success, refused port, unresolvable name); students call the layer from the exit code alone.
- **Check:** "curl exits 6. What do you test next, and what do you skip?"

### 3.4 DNS with `dig` (about 15 min)
**Overview.** Record types A, CNAME, MX, TXT; `status` (NOERROR, NXDOMAIN, SERVFAIL); ANSWER section; TTL; `@server` to compare resolvers; `+short`, `+trace`; dig ignores `/etc/hosts`, programs often do not.
- "Works for me, not for you" is often two resolvers giving different answers.
- **Cue:** query the same name against two resolvers on the projector; point at SERVER and TTL.
- **Check:** "What is the difference between NXDOMAIN and NOERROR with an empty answer?"

### 3.5 Proxies (about 10 min)
**Overview.** Programs pick proxies from environment variables; curl rules: lowercase `http_proxy` only, `NO_PROXY` syntax, `-x` overrides, `--noproxy`. `curl -v` states "Uses proxy env variable"; the `Trying` address is then the proxy's.
- The environment that matters is the failing program's, not your shell's.
- **Cue:** set a wrong proxy variable, show the `-v` line, then bypass with `--noproxy`.
- **Check:** "The Trying line shows an address you do not recognise. What does that suggest?"
- **Instructor only:** the lab runs a NET-PROXY variant. Demonstrate the reading skill on a different host and symptom than the lab's, then step back.

### 3.6 TLS with `openssl s_client` (about 20 min)
**Overview.** Handshake in one paragraph; three checks (trusted chain, dates, name match against SAN); SNI. `s_client -connect -servername`, `-showcerts`, `-CAfile`, `-verify_return_error`; `x509 -noout -dates -ext subjectAltName`, `-checkend`.
- Exit 60 in curl covers untrusted chain and wrong name; the message lines differ.
- By default `s_client` reports verify errors but continues.
- **Cue:** serve a self-signed certificate locally; fail, then trust it, then visit it by the wrong name via `--resolve`.
- **Check:** "Which three things do you read in a certificate?"

### 3.7 Permissions (about 15 min)
**Overview.** Owner, group, others; `rwx` and octal; `x` on a directory is search; the process's user matters; `id`, `ps -o user`; `namei -l` (Linux) shows every path component.
- Never fix with `chmod 777`.
- **Cue:** strip `x` from a parent directory; the file is readable yet `cat` fails; find it with `namei -l` or `ls -ld`.
- **Check:** "What does a process need to read `/a/b/c.txt`?" (x on `/a` and `/a/b`, r on the file).

## 4. Labs and project work linked to this topic
| ID | Hours | Deliverable | Pass criteria (from the plan) | Flag |
|---|---|---|---|---|
| `W1-L2` Linux and the network from the shell | 2 | Diagnosis notes for 5 seeded symptoms (ports, DNS, proxy, TLS, permissions) | >=4/5 symptoms root-caused using `ss/curl -v/dig/openssl` within 90 min; each with the command that proved it | FAULT: NET-PROXY (variant) |

Plan instructor note: show one symptom live, then step back. Log `time_to_first_signal`, hints taken and stall point per symptom.

## 5. Common misconceptions and stall points
- "I can ping it, so the network is fine." Ping is a different protocol; test the real port.
- "Connection refused means the server is down." It means nothing accepted on that address and port; check the bind address.
- "Exit code 60 means the certificate is expired." It means verification failed; read the message.
- "`dig` shows what my program sees." Programs may use `/etc/hosts` and caches first.
- "The file is 644, so anyone can read it." Check every directory above it, and which user runs the process.
- "Use `-k` to make it work." Only to prove a diagnosis; never leave it in.
- Platform trap: `ss` and `namei` are Linux-only; learners on macOS need `lsof`. Confirm the lab host's OS. [Unverified: the plan does not state which OS the lab uses.]
- Stall behaviour: learners change several things at once. Ask: "which single command told you that?"

## 6. Checks for understanding
1. *Method?* Observe, hypothesise, test, record; one change at a time.
2. *`ss` shows `127.0.0.1:8081`; a remote curl gets refused. Why?* Bound to loopback only.
3. *curl exit 28?* Timeout: reach problem or hung server; compare `--connect-timeout`.
4. *dig status NXDOMAIN?* The name does not exist.
5. *Same exit code 60 for two TLS faults?* Untrusted chain or name mismatch; read the message or `s_client` verify code.
6. *Where might a permission denial hide when the file is world-readable?* A parent directory without `x`, or the process's user and groups.

## 7. Facilitation notes
- **Ladder:** the first question at 10 to 25 minutes is "what is your hypothesis, and which command would separate it from the others?" At 25 to 40, name the layer; at 40+, run the command together and ask them to read it.
- **Pairing:** driver/navigator swap every 20 to 30 minutes. Navigators keep the notes file in the template shape.
- **Pre-stage:** a Linux host (or container) per trio with `ss`, `curl`, `dig`, `openssl`, `namei` installed; confirm egress for `dig @resolver` if you want learners to compare resolvers; a self-signed certificate demo; a throwaway directory for the permission demo.
- **Hazards:** `chmod -R 777`, `curl -k` left in scripts, `kill -9` on the wrong PID. Remind learners that `sudo` is for diagnosis, not a fix.
- **Timing:** log each learner's `time_to_first_signal` and hints per symptom; the 90-minute criterion runs from lab start.
- **Cost and safety:** no AWS. Keep lab hosts isolated; do not point learners at real third-party hosts for fault injection.
- **No-leak:** the learner file deliberately uses different cases (bind address, resolver disagreement, SAN mismatch, parent-directory `x`). Do not hand out solved notes from the lab.

## 8. Sources
- ss: https://man7.org/linux/man-pages/man8/ss.8.html ; ps: https://man7.org/linux/man-pages/man1/ps.1.html (opened)
- curl: https://everything.curl.dev/usingcurl/verbose/ , https://everything.curl.dev/cmdline/exitcode.html , https://everything.curl.dev/usingcurl/proxies/env.html , https://curl.se/docs/manpage.html (opened)
- dig: https://linux.die.net/man/1/dig (opened)
- OpenSSL s_client: https://docs.openssl.org/master/man1/openssl-s_client/ (opened)
- chmod: https://man7.org/linux/man-pages/man1/chmod.1.html ; namei: https://man7.org/linux/man-pages/man1/namei.1.html (opened)
- Snippets labelled "tested locally" were run on macOS with curl 8.7.1, OpenSSL 3.6.1, dig 9.10.6 against local servers.
- [Unverified] `ss -p` privilege behaviour; dig `status` code meanings (not on the fetched page); `getent hosts` behaviour; Linux-host output for `ss` and `namei` (illustrative); lab OS.
