# W02-T03 · Linux operations: systemd, permissions, logs — TUTOR GUIDE
> Week 2 · Tue (D7) 09:00–10:00 instruction, 10:00–12:00 lab · 1 h instruction / 2 h lab · Domain D1 (SWF block) · Lab W2-L3
> Learner companion: W02-T03_linux-operations-systemd-permissions-logs_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Read process state and exit status, and explain SIGTERM versus SIGKILL (including exit status 137).
- Work out why a given user cannot read or write a path, using a repeatable method.
- Read and write a systemd service unit with `ExecStart`, `Restart=`, `User=` and basic hardening.
- Query the journal by unit, time, priority, text and field.
- Explain how log rotation works for the journal and for plain-file logs.

## 2. Place in the program
- Prerequisites: W01-T03 (processes, ports, first permissions), W01-T02 (shell habits), W01-T05 (structured logging and reading errors).
- Later dependencies: W02-T05 (EC2 instances you will SSH into and run services on), W02-T04 (non-root users in container images), W02-T12 (Breakage 0 uses the same read-the-evidence habit), W03-T04 (ECS task logs).
- Kestrel Freight: a depot server with an undocumented scan-upload script is a realistic FDE call-out; "is it running, as whom, what does the log say, why did it not restart" is the whole job.
- Important: macOS has no systemd or journalctl. Confirm every learner has a Linux environment (VM, cloud instance, WSL2) for the lab before 10:00.

## 3. Teaching outline

### 3.1 Processes and states (about 8 min)
Overview: a process has a PID, a PPID, an identity and an exit status. `ps` STAT codes show R, S, D, T, Z.
- Key points: S is normal for an idle service; D means stuck in I/O; Z means the parent has not reaped it; non-zero exit means failure.
- Cue: `ps -o pid,ppid,stat,user,etime,comm` on a running service; stop one with SIGSTOP and watch STAT change.
- Check: "What does Z mean and why can't you kill it?"

### 3.2 Signals: SIGTERM versus SIGKILL (about 10 min)
Overview: SIGTERM asks (catchable), SIGKILL insists (not catchable). A clean service handles SIGTERM. Exit status after SIGKILL is 128+9 = 137.
- Key points: SIGKILL skips cleanup; systemd stops with SIGTERM then SIGKILL after the stop timeout; a kill -9 counts as a failure for `Restart=on-failure`.
- Cue: run the learner chapter's `svc.py` twice (TERM, then KILL) side by side and compare output and `$?`. This sets up the plan's "kill -9 the service and watch it restart" demo.
- Check: "Why does `kill -9` leave half-written files behind?"

### 3.3 Users, groups and permissions (about 15 min)
Overview: every access is the process's identity versus the file's owner, group and mode. Directories need `x` to be traversed. Service accounts should be unprivileged.
- Key points: only one class (owner, group or others) applies; walk every directory in the path (`namei -l` on Linux); `chmod 777` is never the answer; setgid and sticky bits exist; umask shapes new files.
- Cue: build a path with one directory missing `x`; let learners predict `cat` before running it; then show `namei -l`.
- Check: "File mode 644, owned by root. A service running as `feed` appends to it. Outcome and least-bad fix?"
- Keep examples unrelated to the lab's seeded faults. Teach the method, not the answers.

### 3.4 The permission-debugging method (about 7 min)
Overview: seven steps: exact error and path; who the process really is; every path component; file mode against identity; test as that user (`sudo -u`); smallest change; re-test and restart.
- Key points: "No such file" differs from "Permission denied"; sandbox options and read-only mounts can deny even when modes are right.
- Cue: write the steps on the board and refer back to them during the lab.
- Check: "Modes and owners all look right but writes fail under a unit. What do you check next?"

### 3.5 systemd unit anatomy (about 12 min)
Overview: a unit file describes a service. `[Unit]` (ordering, dependencies), `[Service]` (`Type`, `User`, `ExecStart`, `Restart`, `EnvironmentFile`), `[Install]` (`WantedBy`).
- Key points: `Restart` defaults to `no`; `on-failure` also restarts on signal death; `RestartSec` default 100 ms; `After=` is ordering only; edit then `daemon-reload`; `systemd-analyze verify` lints a unit; status codes 200/203/217/226/238 identify which start stage failed.
- Cue: live-write a unit for a toy script on a Linux VM; start it; `kill -9` the main PID; show the PID change in `status`.
- Check: "What does `After=network-online.target` NOT do?" (create a dependency)

### 3.6 Hardening options (about 5 min)
Overview: a few lines sandbox a service: non-root `User=`, `NoNewPrivileges`, `ProtectSystem=strict` with `ReadWritePaths=`/`StateDirectory=`, `ProtectHome`, `PrivateTmp`.
- Key points: hardening creates new "denied" cases; `systemd-analyze security` scores exposure (0.0 to 10.0, higher is weaker) but only reflects systemd's protections.
- Cue: show the same unit with and without `ProtectSystem=strict` writing to `/var/lib/...`.
- Check: "What does `ProtectSystem=strict` leave writable?" (only API filesystems, plus what you allow-list)

### 3.7 journald and `journalctl` (about 10 min)
Overview: structured journal with fields; queries by unit (`-u`), time (`--since/--until`), priority (`-p`), text (`-g`), field (`FIELD=VALUE`), format (`-o`).
- Key points: log a request ID so one failing request can be isolated; journald rate limits noisy services (10,000 per 30 s default per service); persistence and size limits live in `journald.conf`.
- Cue: have learners run three queries against a service that logs a request ID and one error; ask which query isolates the error fastest.
- Check: "Which flags select unit, time range, priority?"

### 3.8 Log rotation (about 3 min)
Overview: journald rotates its own files; plain-file logs need logrotate (cron or timer). Open file handles are the design issue: reopen via a signal, or `copytruncate` with a small loss window.
- Cue: show the learner file's logrotate stanza and ask what `delaycompress` and `copytruncate` protect against.
- Check: "What does `copytruncate` trade away?"

## 4. Labs and project work linked to this topic
- `W2-L3` Linux ops: services, permissions, logs · D1 · 2 h · Deliverable: Service run under systemd with restart policy and rotated logs.
- Pass criteria (from the plan): Unit restarts after `kill -9` within 10 s; 3 seeded permission faults fixed; journald query isolates the failing request.
- Plan teaching note: "Fix three seeded permission faults on a service; `kill -9` the service and watch it restart."

## 5. Common misconceptions and stall points
- "Permission denied means the file's mode is wrong." Often it is a parent directory, the service's real identity, or a sandbox option.
- `chmod 777` as a first move. Use the method; require learners to state which identity needs which access.
- Forgetting `daemon-reload`, or editing the wrong copy (check `systemctl cat`).
- Assuming the service restarts because "systemd is supervising": the default `Restart=no` means it does not.
- Crash loop trips the start limit (`systemctl reset-failed`); the built-in limit values were not verified, so look at the host's configuration.
- macOS learners without a Linux box; resolve before the lab.
- Instructor only: do not reveal the three seeded faults early; let the method find them. Keep fix hints high-level ("check identity, path, mode") until the 25-minute rung.

## 6. Checks for understanding
1. Q: Exit status after `kill -9`? A: 137 (128 + 9).
2. Q: Why handle SIGTERM? A: To finish work, flush and close cleanly; SIGKILL cannot be caught.
3. Q: A directory lacks `x` for the service user. Effect? A: Nothing beneath it can be reached, whatever the file modes.
4. Q: Default `Restart=` and a sensible production value? A: `no`; `on-failure`.
5. Q: Query for errors from one unit in the last ten minutes? A: `journalctl -u <unit> -p err --since=-10min`.
6. Q: How do you find one failing request among thousands? A: A request ID in each log line, then `-g` or a field filter.

## 7. Facilitation notes
- Pairing: pairs, one at the keyboard; the other reads the method steps aloud and asks "what do you expect to see?" before each command.
- Escalation ladder: 0 min re-read the error and run `systemctl status` plus `journalctl -u`; 10 min ask your pair; 25 min floating instructor with a written question (command, output, expectation); 40 min instructor drives (blameless; it is fine not to solve it).
- Pre-stage: a Linux VM or cloud instance per pair with a service account and the lab service; confirm `sudo`, `namei`, `journalctl`, `logrotate` exist. All systemd, journald and logrotate material in the learner file is illustrative: I had no systemd host, so test your unit on your image before teaching.
- Hazards: restart loops can fill the journal; running `chmod -R` as root on the wrong path; killing PID 1 or the wrong PID. Never `kill -9` something you did not start.
- Cost and safety: if using EC2 for the lab, stop or terminate it afterwards; no long-lived keys on instances.

## 8. Sources
Opened and read:
- https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html, .../systemd.exec.html, .../systemd.unit.html, .../systemd.kill.html, .../journalctl.html, .../journald.conf.html, .../systemd-analyze.html
- https://man7.org/linux/man-pages/man7/signal.7.html, .../man1/ps.1.html, .../man1/chmod.1.html, .../man1/namei.1.html, .../man8/logrotate.8.html
- Tested locally (macOS, Python 3.10): signal handling, exit status 137, `ps` states, permission errors, umask.
- [Unverified] systemd built-in start-limit defaults; `UMask=` description; `logrotate -d`; `systemctl kill -s HUP`; `--since=-10min` time syntax on a real host; behaviour on an actual systemd host (not run).
