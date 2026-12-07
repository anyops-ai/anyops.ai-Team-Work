# Linux operations: processes, permissions, systemd and logs
> Week 2 · Topic W02-T03 · Read before Tuesday 09:00 (skim) and after the lab · About 50 min to read

## What you will learn
- Describe what a process is, read its state in `ps`, and explain what an exit status of 137 means.
- Choose between SIGTERM and SIGKILL, and write a program that shuts down cleanly on SIGTERM.
- Read `ls -l`, change permissions with `chmod` and `chown`, and explain why a directory needs the execute bit.
- Work out why a service running as a specific user gets "Permission denied", using a repeatable method.
- Read and write a systemd service unit: `ExecStart`, `Restart=`, `User=`, environment files and basic hardening options.
- Query logs with `journalctl` (by unit, time, priority, text and fields) and explain how log rotation works.

## Why this matters for a Forward Deployed Engineer
Many customers do not run everything in containers or on managed platforms. A Kestrel Freight depot server might run a small script that pushes delivery scans every few minutes, started by someone years ago and never documented. One Monday it stops: the on-time KPI is wrong again and no one knows why. The fix often takes five minutes once you can answer four questions: Is the process running? Which user is it running as? What does the log say? Why did it not restart? Those are exactly the skills of this chapter. Even when you later deploy containers on AWS, the same ideas (users, file permissions, signals, logs) apply inside every container and on every EC2 instance.

## Before you start
- Shell basics, `ls`, `cat`, `grep`, pipes (Week 1, W01-T02 `shell-git-and-the-pr-loop`).
- Ports, processes and `ps`/`curl` from the shell, and a first look at permissions (Week 1, W01-T03 `linux-and-the-network-from-the-shell`).
- A Linux machine to practise on (a virtual machine, a cloud instance, or WSL2 on Windows). **macOS does not have systemd or `journalctl`**; the macOS equivalent is `launchd`, which this chapter does not cover. Everything about processes, signals and permissions works on macOS with small differences; the systemd and journald sections need Linux.

Snippet labels: `tested locally` means I ran it in a macOS shell (zsh/bash, Python 3.10); Linux output may differ slightly and I say so. `illustrative` means not run (all systemd, journald and logrotate material, because my test machine had no systemd).

---

## 1. Processes

A **process** is a running program: code, memory, open files, and an identity (which user it runs as). Every process has a **process ID (PID)** and a **parent process ID (PPID)**. The first process on a Linux system (PID 1) starts everything else; on most modern distributions PID 1 is **systemd**, which is why systemd can supervise services.

```bash
ps -o pid,ppid,stat,user,etime,comm -p 1234     # one process, chosen columns
ps aux                                          # all processes (BSD style)
pgrep -af pinecone                              # find processes by name, show full command
```

### 1.1 Process states
`ps` shows a state code in the `STAT` column. From the `ps` manual page:

| Code | Meaning |
|---|---|
| `R` | Running or runnable (on the run queue) |
| `S` | Interruptible sleep: waiting for an event (the normal state of an idle service) |
| `D` | Uninterruptible sleep, usually waiting for disk or network I/O; cannot be killed until the I/O returns |
| `T` | Stopped by a job-control signal (Ctrl+Z, or SIGSTOP) |
| `Z` | Zombie: finished, but its parent has not yet collected its exit status |

Extra letters can follow (`<` high priority, `N` low priority, `s` session leader, `l` multi-threaded, `+` foreground). A local run on macOS showed a sleeping process as `SN`, and after sending SIGSTOP:

```text
# tested locally (macOS; Linux output similar)
  PID STAT COMM
83265 SN   sleep
  PID STAT COMM
83265 TN   sleep
```

What to notice: the first letter is the state (`S` then `T`); `N` was an extra flag. Many `D` processes at once usually means a storage or network filesystem problem. A few `Z` processes mean a parent is not reaping its children; killing a zombie does nothing, you must fix or restart the parent.

### 1.2 Exit status
When a process ends it returns a number to its parent: **0 means success; non-zero means failure**. If a signal killed it, shells report `128 + signal number`. Check the last command's status with `$?`:

```bash
# tested locally
(sleep 0.1; exit 3) & wait $!; echo "exit code $?"      # exit code 3
```

systemd records the exit status too, which is why it can decide to restart a service only when it failed (section 4).

## 2. Signals: asking, then insisting

A **signal** is a small message the kernel delivers to a process. Programs can **catch** most signals and decide what to do. Two signals matter most when stopping a service.

| Signal | Number (Linux x86/ARM) | Meaning | Can the program catch it? |
|---|---|---|---|
| `SIGINT` | 2 | Interrupt (Ctrl+C) | Yes |
| `SIGTERM` | 15 | "Please terminate" (the polite default of `kill`) | Yes |
| `SIGKILL` | 9 | "Die now" | **No**: "cannot be caught, blocked, or ignored" |
| `SIGHUP` | 1 | Terminal closed; many daemons reuse it for "reload config" | Yes |
| `SIGSTOP` | 19 on Linux | Pause the process | No |

(Numbers are from the Linux `signal(7)` manual page for x86/ARM; some signals have different numbers on other architectures, so prefer names.)

- **SIGTERM** gives the program a chance to finish the current job, flush buffers, close connections, remove temporary files and exit with status 0.
- **SIGKILL** is delivered by the kernel; the program never sees it. Nothing is cleaned up. Half-written files and open transactions are left as they are.

```bash
kill 1234          # sends SIGTERM (15)
kill -TERM 1234    # same, explicit
kill -9 1234       # sends SIGKILL; last resort
```

### 2.1 Worked example: handling SIGTERM
```python
# tested locally (Python 3.10, macOS)
import signal, sys, time, threading
stop = threading.Event()

def on_term(signum, frame):
    print(f"received signal {signum}, finishing current job then exiting", flush=True)
    stop.set()

signal.signal(signal.SIGTERM, on_term)
signal.signal(signal.SIGINT, on_term)

print("service started", flush=True)
while not stop.is_set():
    time.sleep(0.2)          # pretend to do work
print("clean shutdown", flush=True)
sys.exit(0)
```

Run it in the background and send each signal in turn:

```text
# tested locally
kill -TERM $PID  ->  output:  service started
                              received signal 15, finishing current job then exiting
                              clean shutdown                 (exit status 0)
kill -9    $PID  ->  output:  service started               (nothing else; exit status 137)
```

What to notice: with SIGTERM the program ran its own shutdown code; with SIGKILL it vanished mid-sentence, and the shell reported **137 = 128 + 9**.

### 2.2 How systemd stops and restarts
systemd's default stop sequence follows the same pattern. According to its manual, `KillSignal=` defaults to SIGTERM; after `TimeoutStopSec=` expires, leftover processes get `SIGKILL` (when `SendSIGKILL=yes`, the default). By default `KillMode=control-group` kills every process in the service's control group, not just the main one.

A process killed by SIGKILL from outside (an out-of-memory killer, an admin, a test) counts as a **failure**, so `Restart=on-failure` will start it again (section 4). This is the standard way to check your restart policy: `sudo kill -9 <MainPID>` and watch the service come back.

## 3. Users, groups and file permissions

### 3.1 Who a process is
Every process runs as a **user** (a numeric user ID, UID) and carries **group** memberships (group IDs, GIDs). Files record an owner and a group. When a process touches a file, the kernel compares the process's identity with the file's owner, group and permission bits. There is no other question: *the service's identity versus the file's mode*.

```bash
id                    # who am I: uid=1000(ana) gid=1000(ana) groups=1000(ana),27(sudo)
id feed               # who is the service account?
ps -o user,pid,comm -C python3
```

A good practice is a dedicated, unprivileged **service account** for each service, with no login shell and no home directory use (for example `feed`, shell `/usr/sbin/nologin`). Running services as `root` means any bug or compromise gets full control of the machine.

### 3.2 Reading `ls -l`
```text
-rw-r-----  1 feed  ops   2210 Dec  7 09:13 settings.ini
drwxr-x---  2 feed  ops   4096 Dec  7 09:13 spool
lrwxrwxrwx  1 root  root    11 Oct 29  2025 current -> releases/v7
|\_/\_/\_/    |     |
| |  |  |    |     +-- owning group
| |  |  |    +-------- owning user
| |  |  +------------- permissions for everyone else (others)
| |  +---------------- permissions for the group
| +------------------- permissions for the owner (user)
+--------------------- file type: - file, d directory, l symlink
```

Each class gets three bits: `r` (read, value 4), `w` (write, value 2), `x` (execute, value 1). Add them for an octal digit. The `chmod` manual describes the octal form: each digit is a sum of 4, 2 and 1, for owner, group and others in that order.

| Octal | Symbolic | Typical use |
|---|---|---|
| `600` | `rw-------` | Private file (keys, tokens) |
| `640` | `rw-r-----` | Config the owner edits and a group reads |
| `644` | `rw-r--r--` | Public readable file |
| `755` | `rwxr-xr-x` | Program or directory everyone can use |
| `700` | `rwx------` | Private directory |

Only one class applies: the kernel checks owner first; if you are not the owner it checks group; otherwise others. A file with mode `070` is *not* readable by its owner even though the group can read it (the owner class matches first and says no). This is a classic surprise.

### 3.3 Directories are different
For directories the bits mean: `r` list names, `w` create/delete/rename entries, and `x` is "execute (or search)": **the right to pass through the directory to reach something inside it**. To open `/srv/feed/spool/jobs.db` a process needs `x` on `/`, `/srv`, `/srv/feed` and `spool` (and then `r`/`w` on the file). One directory in the chain without `x` for that user blocks everything below it, even if the file itself is world-readable.

```bash
# tested locally (macOS)
mkdir d; chmod 600 d          # a directory with no x bit for anyone
ls d                          # ls: fts_read: Permission denied
touch d/x                     # touch: d/x: Permission denied
chmod 755 d                   # restore
echo hi > secret.txt; chmod 000 secret.txt; cat secret.txt   # cat: secret.txt: Permission denied
```

A useful Linux tool: `namei -l /srv/feed/spool/jobs.db` lists the owner, group and mode of **every component** of a path (`-l` is the long form of `-m -o -v` in its manual page), so a missing `x` on one directory is visible at a glance. (`namei` is part of util-linux; it is not installed by default on macOS.)

### 3.4 Changing permissions and ownership
```bash
chmod 640 settings.ini          # numeric
chmod g+r,o-rwx settings.ini    # symbolic: add group read, remove all for others
chmod -R u+rwX,g+rX,o-rwx data  # X = execute only on directories (and already-executable files)
sudo chown feed:ops settings.ini   # owner:group (changing owner needs root)
sudo chgrp ops spool
```

**umask** is a mask removing bits from the default mode of newly created files. With the common `022`, new files are created as `644` and new directories as `755`. A local check of a more private mask:

```bash
# tested locally
umask                                  # 022
(umask 077; touch private.txt; ls -l private.txt)   # -rw-------   (600)
```

A service started from systemd does not inherit your shell's umask; set it in the unit with `UMask=` if the service creates files others must read. (`UMask=` is a real systemd directive; I did not re-read its description for this chapter, so check `systemd.exec(5)`.)

### 3.5 Special bits you should recognise
From the `chmod` manual: the first octal digit selects special attributes: `4` setuid, `2` setgid, `1` the **sticky** bit.
- **setgid on a directory** (`chmod 2775 shared`) makes new files inside inherit the directory's group, which is how teams share a directory. (illustrative; I could not run it in my sandbox.)
- **sticky on a directory** (`/tmp` has it) means only a file's owner (or the directory owner) can delete or rename it, even though everyone can write in the directory.
- **setuid on a program** runs it as the program's owner. It is powerful and risky; do not add it casually.

### 3.6 A repeatable method for "Permission denied"
1. **Read the exact error and the exact path.** "No such file or directory" and "Permission denied" are different problems.
2. **Find out who the process really is.** `ps -o user,group,pid,cmd -p <pid>`, or the unit's `User=` and `Group=`. Not who you are in your shell.
3. **Check every component of the path:** `namei -l /full/path`. Look for a directory missing `x`.
4. **Check the file's mode and owner** against that identity: owner, group or others?
5. **Test as that user:** `sudo -u feed test -r /path/to/file && echo readable` or `sudo -u feed cat /path`. The result is the ground truth.
6. **Change the smallest thing:** prefer fixing ownership/group over `chmod 777`. Never use `777` to "make it work"; it makes the file writable by everyone.
7. **Re-test as the same user, then restart the service** and watch the log.

Beyond mode bits, a denial can come from other layers (for example systemd sandboxing options in section 4.3, mandatory access control like SELinux or AppArmor, or a read-only mount). If every mode bit is right and it still fails, suspect one of those. (Also: file ACLs, set with `setfacl`, can grant extra permissions that `ls -l` does not show; a `+` at the end of the mode string signals one.)

## 4. systemd: running a service properly

**systemd** is the init system and service manager on most Linux distributions. It starts services at boot, restarts them on failure, collects their logs, and gives one consistent command (`systemctl`) to control them. A **unit file** describes a service. System units written by administrators live in `/etc/systemd/system`; units shipped by packages live in `/usr/lib/systemd/system`, and files earlier in the search path override later ones.

### 4.1 Anatomy of a service unit
An example for a small Python service called `pinecone-feed` that pulls book metadata (all of this is `illustrative`):

```ini
# /etc/systemd/system/pinecone-feed.service
[Unit]
Description=Pinecone Books metadata feed
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
User=feed
Group=feed
WorkingDirectory=/opt/pinecone-feed
EnvironmentFile=/etc/pinecone-feed/feed.env
ExecStart=/opt/pinecone-feed/.venv/bin/python /opt/pinecone-feed/feed.py
Restart=on-failure
RestartSec=2

# hardening (section 4.3)
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
StateDirectory=pinecone-feed
LogsDirectory=pinecone-feed

[Install]
WantedBy=multi-user.target
```

Directive by directive (from the `systemd.service`, `systemd.exec` and `systemd.unit` manual pages):

**[Unit]**
- `Description=`: human text in `systemctl status`.
- `After=` / `Wants=`: `After=` only sets **ordering**; it does not create a dependency. `Wants=` is a weak dependency (the unit starts even if the other fails); `Requires=` is stronger. The manual notes that requirement dependencies do not control order, so you often need both.

**[Service]**
- `Type=`: how systemd decides startup is finished. `simple` (default when only `ExecStart=` is set) treats the unit as started right after the fork; `exec` waits until the program has actually been executed, so a missing binary is reported as a start failure (the manual recommends `exec` for long-running services); `oneshot` runs a command to completion (scripts, migrations).
- `User=`, `Group=`: the identity the service runs as. The default for system services is `root`.
- `WorkingDirectory=`: current directory of the process; a missing directory makes start fail (unless prefixed with `-`).
- `EnvironmentFile=`: reads `NAME=value` lines from a file (absolute path). A leading `-` makes the file optional; without it a missing or unreadable file stops the service from starting. Values here override `Environment=`. The manual warns that environment variables are not suitable for secrets and recommends credential mechanisms such as `LoadCredential=`.
- `ExecStart=`: the command, with an absolute path to the executable. One command only (except `Type=oneshot`).
- `Restart=`: default is `no`. `on-failure` restarts on a non-zero exit, termination by a signal, or a timeout (recommended for long-running services); `always` restarts regardless, but a service stopped with `systemctl stop` is not restarted.
- `RestartSec=`: wait before restarting; the default is 100 ms.

**[Install]**
- `WantedBy=multi-user.target`: used only by `systemctl enable`, which creates a symlink so the unit starts when that target is reached (normal multi-user boot).

### 4.2 Everyday commands
```bash
sudo systemctl daemon-reload              # re-read unit files after you edit them (always!)
sudo systemctl start pinecone-feed
sudo systemctl enable --now pinecone-feed # start now and at every boot
systemctl status pinecone-feed            # state, main PID, last log lines
sudo systemctl restart pinecone-feed
sudo systemctl stop pinecone-feed
systemctl cat pinecone-feed               # show the unit as systemd sees it
systemd-analyze verify /etc/systemd/system/pinecone-feed.service   # lint a unit file
```

`systemd-analyze verify` loads unit files and reports unknown directives, missing dependencies, and commands in `ExecStart=` that are missing or not executable (from its manual). Run it before you start the service.

An **illustrative** `status` for a healthy service, then after `sudo kill -9 <MainPID>` (what you expect to see with `Restart=on-failure`):

```text
● pinecone-feed.service - Pinecone Books metadata feed
     Loaded: loaded (/etc/systemd/system/pinecone-feed.service; enabled)
     Active: active (running) since Mon 2026-12-07 09:14:02 UTC; 3s ago     <- note the fresh start time
   Main PID: 4217 (python)                                                   <- a NEW PID
```

What to notice: the **PID changes** and the "since" time is recent. That is your proof that systemd restarted it. Also look at the journal for the line recording that the main process was killed by SIGKILL.

### 4.3 Why `kill -9` makes systemd restart the service, and when it will not
`Restart=on-failure` restarts when the process exits non-zero, is killed by a signal, or times out. `Restart=no` (the default) never restarts. If you restart it too often, systemd's **start rate limiting** (`StartLimitIntervalSec=` and `StartLimitBurst=`) refuses further starts; the manual says the limit applies to all starts, and setting the interval to 0 disables it. The built-in values come from the manager configuration, and I did not confirm them, so look at your distribution's `systemd-system.conf`. If a crash loop trips the limit, `systemctl status` says so and `systemctl reset-failed <unit>` clears it after you fix the cause.

### 4.4 Hardening options
systemd can sandbox a service with a few lines. Each below is documented in `systemd.exec(5)`.

| Option | Effect |
|---|---|
| `User=` / `Group=` (non-root) | Least privilege: the biggest single improvement |
| `NoNewPrivileges=true` | The service and its children cannot gain privileges through `execve()`, for example via setuid binaries |
| `ProtectSystem=strict` | The whole filesystem hierarchy is read-only except `/dev`, `/proc`, `/sys`. (`true` makes `/usr` and the boot directories read-only; `full` adds `/etc`.) |
| `ReadWritePaths=` | Paths that stay writable under `ProtectSystem=strict` |
| `ProtectHome=true` | `/home`, `/root`, `/run/user` become inaccessible and empty (`read-only` and `tmpfs` are other values) |
| `PrivateTmp=true` | The service gets its own `/tmp` and `/var/tmp`, cleaned when it stops |
| `StateDirectory=name` | systemd creates `/var/lib/name`, owned by `User=`/`Group=`, and exposes it as `$STATE_DIRECTORY`; not removed on stop |
| `LogsDirectory=name` | Same idea under `/var/log/name` |
| `DynamicUser=yes` | A temporary user is allocated at start; implies a strict, sandboxed setup, including `ProtectSystem=strict` and `ProtectHome=read-only` |
| `CapabilityBoundingSet=` | Limits Linux capabilities (fine-grained root powers) the service can have |

Sandbox options create their own "Permission denied" cases: with `ProtectSystem=strict` a service that tries to write to `/var/lib/app` (without `StateDirectory=` or `ReadWritePaths=`) gets "Read-only file system" or "Permission denied", even though the file's mode bits and owner are correct. When mode bits look right and writes still fail, read the unit's sandbox options next.

`systemd-analyze security pinecone-feed` scores a unit's sandboxing from 0.0 to 10.0 (higher is weaker), but the manual cautions that the score only reflects protections systemd applies, not hardening in your own code.

### 4.5 Start failures and their exit codes
When a unit fails before your program even runs, `systemctl status` shows `status=NNN/NAME`. The `systemd.exec` manual documents a few of these:

| Status | Name | Meaning (from the manual) |
|---|---|---|
| 200 | CHDIR | Could not change to the `WorkingDirectory=` |
| 203 | EXEC | `execve()` failed, usually because the executable is missing or not accessible |
| 217 | USER | Could not determine or change user credentials (see `User=`) |
| 226 | NAMESPACE | Setting up mount/IPC/UTS namespacing failed (see `ReadOnlyPaths=`, `ProtectHostname=` ...) |
| 238 | STATE_DIRECTORY | Setting up the state directory failed (see `StateDirectory=`) |

These codes come from systemd itself, not from your program. They tell you which *stage of starting the service* failed. Look the number up before you start guessing.

## 5. Logs with journald and `journalctl`

systemd's **journald** collects what services print to standard output and standard error, plus syslog messages and kernel messages, into a **structured binary journal**. Each entry has fields (`_SYSTEMD_UNIT`, `_PID`, `PRIORITY`, `MESSAGE`, timestamps ...), so you can query by field instead of grepping blindly. (These options come from the `journalctl` manual; examples are `illustrative`.)

```bash
journalctl -u pinecone-feed                     # one unit (-u / --unit); add -u again for more units
journalctl -u pinecone-feed -n 50 --no-pager    # last 50 lines, no pager (-n / --lines)
journalctl -u pinecone-feed -f                  # follow, like tail -f
journalctl -u pinecone-feed --since "2026-12-07 09:00" --until "09:30"
journalctl -u pinecone-feed --since yesterday
journalctl -u pinecone-feed -p err              # priority err and worse (emerg..err); -p warning..err ranges work
journalctl -u pinecone-feed -g "timeout"        # grep with a PCRE pattern (-g); lowercase pattern = case-insensitive
journalctl -b                                   # this boot only; -b -1 is the previous boot
journalctl -u pinecone-feed -r                  # newest first
journalctl -u pinecone-feed -o json-pretty -n 1 # show all fields of the latest entry
journalctl _PID=4217                            # match any field: FIELD=VALUE
journalctl -u pinecone-feed -o cat              # message text only
```

Matching rules from the manual: matches on the same field are OR-ed, matches on different fields are AND-ed, and a standalone `+` gives a logical OR between groups.

### 5.1 Isolating one failing request
Imagine ten requests per second, one fails, and you need that one. Make it findable **at the source**: have the program log a **request ID** in every line it writes for that request (for example `req=7f3a status=502`). Then:

```bash
journalctl -u pinecone-feed --since=-10min -g "req=7f3a" -o short-iso
journalctl -u pinecone-feed -p err --since=-10min     # or start from the errors
```

If the program logs JSON (one object per line, a habit from Week 1's structured logging), you can pipe `journalctl -o cat` through `jq` to filter on a field. Without a correlation ID the job is much harder, which is a good argument for adding one early.

### 5.2 Persistence and size limits
By default journald stores logs on disk under `/var/log/journal` (the manual gives `persistent` as the default for `Storage=`; `auto` means persistent only if `/var/log/journal` exists, and a distribution or image may configure it differently, so on a given machine check whether logs survive a reboot). The `journald.conf` manual documents limits: `SystemMaxUse=` caps disk use (default 10% of the filesystem, capped at 4G), `SystemMaxFileSize=` caps individual files, and `MaxRetentionSec=` deletes old entries (default 0 = disabled). journald rotates and removes its own files; you can also run `journalctl --vacuum-size=500M` or `--vacuum-time=2weeks`, and check `journalctl --disk-usage`.

journald also **rate limits** noisy services: by default 10,000 messages per 30 seconds per service, and it logs how many were dropped. A service that floods the log can hide the line you need.

## 6. Log rotation

A log that grows forever fills the disk. **Rotation** renames the current log to an archive (`app.log` becomes `app.log.1`), starts a fresh one, compresses old ones, and deletes the oldest after a retention count.

- **Logs in the journal** are rotated by journald itself (section 5.2). Nothing else to configure for typical use.
- **Logs in plain files** (many applications write `/var/log/app/app.log`) are rotated by **logrotate**. Its manual says it is normally run as a daily cron job, or by `logrotate.timer` under systemd, and it will not rotate a log more than once a day unless the criterion is size-based or you force it.

An **illustrative** logrotate stanza, using only directives from the logrotate manual:

```text
/var/log/pinecone-feed/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 feed feed
    postrotate
        systemctl kill -s HUP pinecone-feed.service || true
    endscript
}
```

What each line does: rotate daily and keep 14 archives; gzip old logs, but wait one cycle (`delaycompress`) so a program still writing to the just-rotated file is not hurt; do not complain if the log is missing (`missingok`) or rotate an empty one (`notifempty`); create the new file with given mode and owner (`create`); run a script after rotation to tell the program to reopen its log file.

The key design question is **what happens to the program's open file handle**. After a rename, the program keeps writing to the old (renamed) file unless it reopens its log. Two approaches:
- Tell it to reopen (a signal such as SIGHUP in `postrotate`; `systemctl kill -s HUP` is one way, which I did not verify here: use whatever reload mechanism your program supports).
- `copytruncate`: copy the file and truncate the original in place, so the program needs no cooperation. The logrotate manual warns that there is "a small window" in which log data may be lost, and that `create` has no effect with it.

Alternatively, avoid the problem: run the service so it writes to stdout/stderr and let journald own storage and rotation.

To test a logrotate config without changing anything, logrotate has a debug mode (`logrotate -d /etc/logrotate.d/pinecone-feed`) that shows what it would do; **[Unverified]** I did not open the manual section for `-d`, so confirm with `man logrotate`.

## 7. Putting it together: a debugging flow for "the service died"

```text
1. Is it running?            systemctl status <unit>            (Active line, Main PID, exit status codes)
2. What did it say?          journalctl -u <unit> -n 100 --no-pager      (add -p err to narrow)
3. Did it fail to start?     look for status=2xx/NAME (section 4.5) and fix that stage
4. Which user, which files?  systemctl cat <unit>; id <user>; namei -l <path>; sudo -u <user> test -r/-w <path>
5. Did a sandbox option block it?   ProtectSystem, ProtectHome, PrivateTmp, ReadWritePaths in the unit
6. Change one thing, systemctl daemon-reload, restart, re-check.
7. Prove the restart policy: kill -9 the main PID and watch the PID change.
```

Always change one thing at a time and note what you expected before each command. That discipline is the difference between debugging and guessing.

## Common mistakes and how to avoid them
- **Running services as root.** Use a dedicated user with `User=`.
- **`chmod 777` to make an error go away.** It hides the cause and opens the file to everyone. Work out which identity needs which access.
- **Forgetting the `x` bit on directories**, or only checking the last component of a path. Use `namei -l`.
- **Editing a unit and forgetting `systemctl daemon-reload`.** systemd keeps using the old copy.
- **`Restart=` left at the default.** The default is `no`: a crash means the service stays down.
- **Using `kill -9` first.** It skips cleanup. Try SIGTERM, wait, then SIGKILL.
- **A program that ignores SIGTERM.** systemd then waits for the stop timeout and sends SIGKILL anyway. Handle SIGTERM and exit.
- **Secrets in `Environment=` or in the unit file.** The manual advises against environment variables for secrets. Use restricted files (mode `600`, owned by the service user), or a credentials mechanism.
- **Logs only in plain files with no rotation.** The disk fills. Rotate, or log to stdout and let journald handle it.
- **No request or correlation ID in log lines.** You cannot find one failing request among thousands.

## Try it yourself
1. **Signals (works on macOS or Linux).** Save the `svc.py` example, run it in the background, then send `kill -TERM`. Run it again and send `kill -9`. Compare the output and the exit codes (`wait $PID; echo $?`). A good answer: SIGTERM prints the shutdown messages and exits 0; SIGKILL prints nothing and the status is 137.
2. **Permission puzzle.** Create a directory `a/b` and a file `a/b/f`, then `chmod 600 a` (remove the `x` bit). Can you `cat a/b/f`? Why or why not? Restore with `chmod 755 a`. A good answer: you cannot, because you need `x` on `a` to traverse it; the file's own mode is irrelevant.
3. **Octal conversion.** What is `rwxr-x---` in octal, and what mode would let the owner read/write, the group read, and others nothing? A good answer: `750`, and `640`.
4. **Write a unit (Linux).** Write, on paper or on a Linux VM, a unit for any program that: runs as a dedicated user, restarts after crashes with a 2-second pause, reads its settings from an environment file, and cannot write anywhere on the disk except its own state directory. A good answer uses `User=`, `Restart=on-failure`, `RestartSec=2`, `EnvironmentFile=`, `ProtectSystem=strict` and `StateDirectory=`.
5. **Journal queries (Linux).** Without running anything, write the `journalctl` command that shows errors from the unit `pinecone-feed` since the start of today, newest first. A good answer: `journalctl -u pinecone-feed -p err --since today -r`. (`--since today` is documented; add an exact time with the form `"2026-12-07 09:00:00"` if you need 09:00 rather than midnight.)

## Self-check
1. What does `STAT` `Z` mean, and why does `kill -9` not remove it?
2. Which signal can a program not catch, and what is the shell exit status when it dies from it?
3. Why is SIGTERM preferred over SIGKILL?
4. A file is mode `644`, owned by `root`. A service running as `feed` tries to append to it. What happens, and what is the least-bad fix?
5. Why can you fail to open a world-readable file?
6. What does `Restart=on-failure` do, and what is the default `Restart=` value?
7. Which `journalctl` options select a unit, a time range, and a priority?
8. What does `copytruncate` trade away?

<details>
<summary>Answers</summary>

1. Zombie: the process has finished but its parent has not collected its exit status. It is already dead, so there is nothing to kill; fix or restart the parent.
2. SIGKILL (and SIGSTOP). The shell reports 137 (128 + 9).
3. SIGTERM lets the program flush, close and clean up; SIGKILL does not.
4. It gets "Permission denied": it is not the owner (root) and `others` have only read. Fix by changing the owner or group (for example `chown root:feed` and mode `664`), or give the service its own writable file or directory (for example a state directory). Not `777`.
5. A directory somewhere in the path lacks the execute (search) bit for your user.
6. It restarts the service when the process exits non-zero, is killed by a signal or times out. The default is `no`.
7. `-u` (unit), `--since` / `--until` (time range), `-p` (priority).
8. A small window in which log lines can be lost, and `create` is ignored (per the logrotate manual).

</details>

## Glossary
- **Process / PID / PPID**: a running program, its ID and its parent's ID.
- **Signal**: a small message the kernel delivers to a process (SIGTERM, SIGKILL, SIGHUP).
- **Exit status**: number returned when a process ends; 0 is success.
- **Zombie**: finished process whose parent has not collected its status.
- **UID / GID**: numeric user and group identities.
- **Mode / octal permission**: read(4), write(2), execute(1) for owner, group and others.
- **umask**: bits removed from the mode of newly created files.
- **setgid / sticky bit**: special directory attributes (inherit group; restrict deletion).
- **systemd**: the Linux init and service manager.
- **Unit file**: a text file describing a service (or timer, socket, target).
- **journald / journalctl**: systemd's structured log collector and its query tool.
- **logrotate**: a tool that rotates, compresses and prunes plain-file logs.
- **Sandboxing options**: unit settings such as `ProtectSystem=` that restrict what a service can touch.

## Further reading
All opened while writing this chapter.
- systemd.service: https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html (`Type=`, `Restart=`, `ExecStart=` precisely).
- systemd.exec: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html (users, sandboxing options, `EnvironmentFile=`, exit codes 200-243).
- systemd.unit: https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html (dependencies, ordering, load paths, `[Install]`).
- systemd.kill: https://www.freedesktop.org/software/systemd/man/latest/systemd.kill.html (how stopping works: `KillMode=`, `KillSignal=`, `SendSIGKILL=`).
- journalctl: https://www.freedesktop.org/software/systemd/man/latest/journalctl.html and journald.conf: https://www.freedesktop.org/software/systemd/man/latest/journald.conf.html (queries and storage limits).
- systemd-analyze: https://www.freedesktop.org/software/systemd/man/latest/systemd-analyze.html (`verify` and `security`).
- signal(7): https://man7.org/linux/man-pages/man7/signal.7.html ; ps(1) process state codes: https://man7.org/linux/man-pages/man1/ps.1.html ; chmod(1): https://man7.org/linux/man-pages/man1/chmod.1.html ; namei(1): https://man7.org/linux/man-pages/man1/namei.1.html ; logrotate(8): https://man7.org/linux/man-pages/man8/logrotate.8.html

## How this connects to your lab
In `W2-L3` (Linux ops: services, permissions, logs, 2 h) you run a service under systemd with a restart policy and rotated logs. The measurable goals are that the unit restarts after `kill -9` within 10 seconds, that permission faults on the service are found and fixed, and that a journald query isolates the failing request. This chapter gave you the method (identity versus file mode; read the status and the log before changing anything) and the vocabulary; the lab gives you a real broken service to work on. You will need a Linux machine for the systemd parts, so check before the session that you have one. Predict what each command will print before you run it.
