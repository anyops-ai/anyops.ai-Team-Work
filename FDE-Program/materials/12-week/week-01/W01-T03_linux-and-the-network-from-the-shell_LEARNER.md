# Linux and the network from the shell: diagnosing with evidence

> Week 1 · Topic W01-T03 · Read before Tuesday 15:45 (sections 1 to 6), and again after the lab (sections 7 to 8) · About 60 min to read

## What you will learn

- A repeatable method for network and Linux faults: **observe, hypothesise, test, record**, and move one layer at a time.
- How to see which processes are listening on which ports (`ss`), and what the local address column is telling you.
- How to read a request from the inside with `curl -v`, including curl's exit codes and `--write-out` timings.
- How to ask DNS a precise question with `dig`, and how to read its answer and status.
- How to inspect a TLS handshake and a certificate with `openssl s_client`, and how to read a verify error.
- How file and directory permissions decide whether a program can read something, and how to prove it with `ls -l` and `id`.

## Why this matters for a Forward Deployed Engineer

At Kestrel Freight a supervisor says: "The export that fills the Monday KPI sheet stopped working on Thursday". The person who built the export has left, there is no dashboard, and the supervisor cannot tell you anything except "it used to work". As an FDE you will not have a runbook for most of what breaks. What you will have is a shell on the server, and a method. If you can say, within ten minutes, "the name resolves, the port answers, the certificate is valid, the process can read its input file, and the request returns HTTP 500, so the fault is in the application, not the network", you have cut the problem to a fifth of its size and you have evidence to hand to the next person. If you guess and change things, you can make it worse and you cannot explain what you did. This chapter is the evidence-first habit.

## Before you start

- You are comfortable in a terminal and have read the shell habits in W01-T02 (quoting, exit codes, pipes).
- You know what a URL, a port and an IP address are, at a basic level. We define each below anyway.
- **Platform note.** `ss` and `namei` are Linux tools. On macOS use `lsof -nP -iTCP -sTCP:LISTEN` for listening ports. Snippets labelled **tested locally** were run on macOS (curl 8.7.1, OpenSSL 3.6.1, dig 9.10.6); Linux-only commands are labelled **illustrative** because no Linux host was available when this was written. The curl output text also varies with the curl build (macOS curl uses a different TLS library than most Linux builds), so expect similar but not identical lines.

---

## 1. The method: observe, hypothesise, test, record

Most debugging time is lost not by missing a clever trick but by changing things without knowing what each change proved. The method below is slow for ten seconds and fast for the rest of the day.

1. **Observe.** Write down the exact symptom, with the exact error text. "It doesn't connect" is not an observation; `curl: (7) Failed to connect to 10.0.3.14 port 8080` is. Note what *works* too: "it works from the server itself".
2. **Hypothesise.** Make a guess that can be proved wrong. "The service is not listening on 8080" is a hypothesis. "The network is flaky" is not, because nothing could disprove it.
3. **Test.** Choose the *cheapest command that would separate your hypothesis from the others*. Run it. Read the whole output.
4. **Record.** Write one line: *symptom, hypothesis, command, what the output showed, conclusion*. The command that proved it is the evidence.
5. **Repeat or fix.** If the hypothesis is rejected, you have still learned something. When you do fix, change **one thing**, then re-run the original symptom test.

### Work up the stack

A web request passes through layers. A fault in a lower layer hides everything above it, so test from the bottom.

```text
  layer              question                          tool
  -----------------  --------------------------------  -----------------------------
  name               does the name become an address?  dig, getent hosts
  route / reach      can I get packets there at all?   ping (may be blocked), curl -v
  port (TCP)         is anything accepting on the port? ss (server side), curl -v
  proxy              is my traffic going where I think? env | grep -i proxy, curl -v
  TLS                does the handshake and cert pass?  openssl s_client, curl -v
  HTTP               does the app answer correctly?     curl -v, curl -i
  application        is it right inside?                logs, the app's own tools
  OS (cross-cutting) can the process read/write/exec?   ls -l, id, namei -l
```

Each tool below answers one row. `curl -v` appears in several rows because it walks the whole stack and tells you where it stopped.

### A notes template

Keep a text file open. Use this shape (illustrative):

```text
S1  symptom:    export job fails: "Connection refused" to 10.0.3.14:8080
    hypothesis: nothing is listening on 8080 on that host
    command:    ss -tlnp | grep 8080          (on the host)
    output:     LISTEN 0 4096 127.0.0.1:8080 ... users:(("python3",pid=2231,fd=3))
    conclusion: it IS listening, but only on 127.0.0.1 (loopback). Hypothesis rejected;
                new hypothesis: bind address is the problem.
```

Notice that the rejected hypothesis is recorded and led to a better one. That is normal.

---

## 2. Processes and ports: what is running and listening

### 2.1 Definitions

- A **process** is a running program. Each has a **PID** (process ID) and an owner (a user).
- A **port** is a number from 0 to 65535 that lets one machine run many network services. A **socket** is one end of a network connection; a **listening socket** waits for incoming connections on a port.
- A program **binds** to an address and port. The address says *which network interface(s)* it accepts connections on:
  - `127.0.0.1` (loopback): only from the same machine.
  - `0.0.0.0` (all IPv4 interfaces): from anywhere that can route to the machine.
  - A specific interface address: only that one.

### 2.2 `ps`: find a process

```bash
ps -ef | grep '[p]ython'      # standard syntax: -e all processes, -f full format
ps aux | grep '[p]ython'      # BSD syntax: a, x, u; widely used
```

The `[p]ython` trick stops `grep` from matching itself. The `ps` manual warns against mixing the two syntaxes as in `ps -aux`, calling it "a confusion of two different standards" (https://man7.org/linux/man-pages/man1/ps.1.html).

### 2.3 `ss`: which sockets are open

`ss` ("socket statistics") is the modern Linux tool for this; it replaces the older `netstat`. These are the options you need (from the man page, https://man7.org/linux/man-pages/man8/ss.8.html):

| Flag | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | listening sockets only (omitted by default) |
| `-n` | do not resolve names (show numbers) |
| `-p` | show the process using each socket |
| `-a` | both listening and non-listening |
| `-H` | no header line |
| `-4` / `-6` | IPv4 only / IPv6 only |

Combine them: `ss -tlnp` means TCP, listening, numeric, with processes. (`-p` may show nothing for other users' processes unless you run it with sudo. [Unverified: general behaviour, not stated on the man page.])

**Illustrative output on a Linux host** (a small web service started with `python3 -m http.server 8081 --bind 127.0.0.1`):

```text
$ ss -tlnp
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port  Process
LISTEN  0       5            127.0.0.1:8081        0.0.0.0:*     users:(("python3",pid=2231,fd=3))
LISTEN  0       128            0.0.0.0:22          0.0.0.0:*     users:(("sshd",pid=701,fd=3))
```

How to read the local address column:

| Local Address | Meaning |
|---|---|
| `127.0.0.1:8081` | Reachable only from this machine. A remote client will get "connection refused". |
| `0.0.0.0:22` | Listening on every IPv4 address; remote clients can connect (if no firewall blocks them). |
| `*:8081` | Typically "any address"; check the family with `-4` / `-6`. |

You can also filter with a state or port expression, for example `ss -o state established '( dport = :ssh or sport = :ssh )'` appears in the man page as showing all established ssh connections. The `sport` and `dport` filters take operators (`<`, `<=`, `=`, `!=`, `>=`, `>`), and `and`, `or`, `not` and parentheses combine them.

**The same check on macOS (tested locally):**

```text
$ lsof -nP -iTCP:8081 -sTCP:LISTEN
COMMAND   PID  USER   FD  TYPE  DEVICE  SIZE/OFF NODE NAME
Python  83183  you     3u IPv4  0x...    0t0     TCP 127.0.0.1:8081 (LISTEN)
```

The `NAME` column ends in `127.0.0.1:8081 (LISTEN)`, which is the loopback-only case.

### 2.4 Worked example: "connection refused" from the laptop, fine on the server

**Observe.** From a supervisor's laptop:

```text
$ curl -sv --connect-timeout 3 http://10.0.3.14:8081/
*   Trying 10.0.3.14:8081...
* connect to 10.0.3.14 port 8081 failed: Connection refused
curl: (7) Failed to connect to 10.0.3.14 port 8081 after 0 ms: Couldn't connect to server
```

(This failure line was reproduced locally against a closed port; the host address is invented.) On the server itself, `curl http://127.0.0.1:8081/` works.

**Hypotheses** that fit "refused": (a) nothing listens on the port, (b) it listens only on loopback, (c) a firewall actively rejects. Note that a firewall that silently drops packets usually gives a timeout instead of an instant refusal, so an instant refusal points more to (a) or (b) than to (c). [Unverified: general networking behaviour; firewalls can also be set to reject.] Curl's exit code 7 means "failed to connect" and code 28 means a timeout (section 3.1).

**Test.** On the server: `ss -tlnp | grep 8081`. If the line shows `127.0.0.1:8081`, hypothesis (b) wins: the program is up but bound to the wrong address. If there is no line, (a). If the line shows `0.0.0.0:8081`, look at (c).

**Record and fix.** The fix for (b) is in the *program's configuration* (its bind address), not in the network. Change it, restart, re-run the laptop `curl`.

**What to notice:** the evidence came from the server side (`ss`) and the client side (`curl -v`); you needed both.

### 2.5 Also useful

- `ps`, `top` and `kill PID` (polite stop, `SIGTERM`); `kill -9 PID` only as a last resort because the process cannot clean up.
- `lsof -i :PORT` (any platform with `lsof`) shows who holds a port.
- "Address already in use" when starting a service means another process owns the port; find it with `ss -tlnp | grep PORT` (Linux) or `lsof -nP -i :PORT`.

---

## 3. HTTP from the inside with `curl -v`

`curl` makes a request; `-v` (verbose) shows how it went. The prefixes (from the curl book, https://everything.curl.dev/usingcurl/verbose/) are:

| Prefix | Meaning |
|---|---|
| `*` | information from curl itself (resolving, connecting, TLS details) |
| `>` | headers curl sends |
| `<` | headers curl receives |
| `{` | body data summary |

**Real output (tested locally, a local Python test server):**

```text
$ curl -sv http://127.0.0.1:8081/ -o /dev/null
*   Trying 127.0.0.1:8081...
* Connected to 127.0.0.1 (127.0.0.1) port 8081
> GET / HTTP/1.1
> Host: 127.0.0.1:8081
> User-Agent: curl/8.7.1
> Accept: */*
>
* Request completely sent off
< HTTP/1.0 200 OK
< Server: SimpleHTTP/0.6 Python/3.10.0
< Content-type: text/html; charset=utf-8
< Content-Length: 297
<
{ [297 bytes data]
* Closing connection
```

**How to read it, line by line:**

1. `Trying ...` / `Connected` is the TCP connection. If you never see `Connected`, the fault is at name, route or port.
2. `> GET /` and `> Host:` is **your request**. Check that it is what you intended: the right path, the right `Host` header.
3. `< HTTP/1.0 200 OK` is the **status line**: the first number tells you where the fault is. 2xx success; 3xx redirect (look at `Location`); 4xx the request was wrong (401/403 auth, 404 path); 5xx the server failed.
4. If you see `Connected` and `>` but never a `<`, the server accepted the connection and then said nothing: a hung or crashed handler.

The flags `-s` (silent: no progress meter) and `-S` (show errors even when silent) are used with `-v` in scripts; `-o /dev/null` throws the body away so the verbose lines stay readable. `-I` (`--head`) sends a HEAD request, asking for headers only (https://curl.se/docs/manpage.html).

### 3.1 curl's exit codes tell you the layer

| Exit code | Meaning (from https://everything.curl.dev/cmdline/exitcode.html) | Layer |
|---|---|---|
| 6 | Could not resolve host | name |
| 7 | Failed to connect to host (wrong port or name, or something blocking) | port / route |
| 28 | Operation timeout | reach or a hung server |
| 35 | TLS/SSL connect error (handshake failed) | TLS |
| 56 | Failure in receiving network data | connection dropped |
| 60 | Peer certificate cannot be authenticated | TLS trust |

Read the exit code with `echo $?` straight after the command. Tested locally: a refused port gave 7; an unresolvable `.invalid` host gave 6; an unroutable address with `--connect-timeout 2` gave 28; a self-signed certificate gave 60.

Use `--connect-timeout SECONDS` so a bad address fails fast: it limits the connection phase (DNS, TCP and TLS handshakes), and `--max-time` limits the whole transfer.

### 3.2 Timing breakdown with `--write-out`

`-w` prints information after the transfer. The variable names `response_code`, `time_namelookup`, `time_connect`, `time_appconnect`, `time_starttransfer`, `time_total` and `remote_ip` are all listed in the curl manual (`http_code` is the older name for `response_code`) (https://curl.se/docs/manpage.html).

```bash
curl -s -o /dev/null -w 'code=%{response_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} first_byte=%{time_starttransfer} total=%{time_total} ip=%{remote_ip}\n' http://127.0.0.1:8081/
```

Tested locally output: `code=200 dns=0.000088 connect=0.000422 total=0.001031 ip=127.0.0.1` (with `tls` and `first_byte` added when you ask for them; for plain HTTP the TLS time is 0).

These times are **cumulative from the start**. So `connect - dns` is the TCP handshake time, and `starttransfer - connect` (for plain HTTP) is how long the server took to begin answering. A big `dns` number means slow name lookup; a big gap between `connect` and `starttransfer` means a slow server, not a slow network.

### 3.3 Two curl tricks for isolating layers

- `--resolve HOST:PORT:ADDR` forces a name to an address for one request, bypassing DNS. The manual calls it "a sort of /etc/hosts alternative". Example: `curl --resolve intake.kestrel.example:443:10.0.3.14 https://intake.kestrel.example/`. If this works while the normal request fails, the fault is in **DNS**, not the server.
- `-k` (`--insecure`) skips certificate verification. Use it **only to prove a diagnosis** ("with `-k` it works, so the fault is trust, not the server"), and never leave it in a script; the manual warns it makes the transfer insecure.

---

## 4. DNS with `dig`

**DNS** (Domain Name System) turns names into data, most often an IP address. A **resolver** is the server your machine asks; it asks other servers if it does not already know. A **record** has a name, a type and a value. The types you need first: `A` (name to IPv4 address), `CNAME` (this name is an alias for another name), `MX` (mail), `TXT` (free text).

`dig` asks a precise question and prints the raw answer. From the man page (https://linux.die.net/man/1/dig):

- `dig example.com` asks for an `A` record (the default type).
- `@server` picks which resolver to ask; without it dig uses the servers in `/etc/resolv.conf`.
- `+short` prints only the answer values.
- `+noall +answer` prints only the answer section.
- `+trace` follows referrals from the root servers downwards.
- `+tcp` uses TCP instead of UDP.
- `-x ADDRESS` does a reverse lookup.
- dig exits 0 even on NXDOMAIN; an exit status of 9 means no reply at all.

### 4.1 Reading a dig answer

**Illustrative output** (a made-up zone; the numbers are examples):

```text
$ dig intake.kestrel.example A

;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 41872
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;intake.kestrel.example.        IN      A

;; ANSWER SECTION:
intake.kestrel.example. 300     IN      CNAME   edge.kestrel.example.
edge.kestrel.example.   60      IN      A       203.0.113.20

;; Query time: 22 msec
;; SERVER: 10.0.0.2#53(10.0.0.2)
```

(`203.0.113.0/24` is an address block reserved for documentation, so it is safe to use in examples.)

Where to look:

- **`status:`** in the header (the fetched man page does not detail these values; they are standard DNS response codes [Unverified against an official page]). `NOERROR` means the server answered the question; `NXDOMAIN` means the name does not exist; `SERVFAIL` means the server could not get an answer. A `NOERROR` with `ANSWER: 0` means the name exists but has no record of that type.
- **The ANSWER SECTION.** A `CNAME` is followed by the address of the target. The number after the name (`300`, `60`) is the **TTL** (time to live, in seconds): how long a resolver may cache the answer.
- **`SERVER:`** which resolver actually answered. This is often the whole story in "works for me, not for you" problems: two machines use two different resolvers with different views.

### 4.2 Compare resolvers

```bash
dig +short intake.kestrel.example            # what MY resolver says
dig +short intake.kestrel.example @1.1.1.1   # what a public resolver says
```

If the two disagree, either a cache is stale (compare TTLs), or the name exists only on an internal resolver (a common arrangement called *split-horizon DNS*), or someone changed the record recently. The command that proves which is the one that shows the two answers side by side.

### 4.3 What happens before DNS is even asked

Your operating system may answer a name without dig's resolver: from the `hosts` file (`/etc/hosts`), or from a local cache. `dig` queries DNS directly and ignores the hosts file, whereas most programs consult it first. So if `dig` and your program disagree, check `getent hosts NAME` on Linux (the command the system's own lookup logic uses) and `cat /etc/hosts`. [Unverified: `getent` was not fetched or run here.]

**Testing note.** This chapter did not run `dig` against names under a documentation domain because they do not exist. The dig output above is illustrative.

---

## 5. Proxies: is my traffic going where I think?

A **proxy** is a middle machine that makes the request on your behalf. Many company networks require one. Programs choose a proxy from **environment variables**, which are named values inherited from the shell. For curl (https://everything.curl.dev/usingcurl/proxies/env.html):

- It reads `[scheme]_proxy`, such as `http_proxy` and `https_proxy`. Except for `http_proxy`, the names may also be uppercase.
- `http_proxy` is accepted only in lowercase, because an uppercase `HTTP_PROXY` can be set by CGI from a client's `Proxy:` header, which would let an attacker choose the proxy.
- `ALL_PROXY` is a fallback for all protocols; a protocol-specific variable wins.
- `NO_PROXY` is a comma-separated list of hosts that bypass the proxy; `*` matches all; a leading dot (`.example.com`) matches a whole domain; since curl 7.86.0 CIDR ranges are allowed. The `--noproxy` option does the same job.
- `-x` / `--proxy` sets a proxy for one command and overrides the environment variables (https://curl.se/docs/manpage.html).

Other programs may differ (some read uppercase names, some ignore `NO_PROXY` patterns that curl accepts). Check the tool's own documentation. [Unverified for tools other than curl.]

### 5.1 Make curl tell you

`curl -v` says plainly when it is using a proxy. **Tested locally** with a deliberately wrong proxy:

```text
$ http_proxy=http://127.0.0.1:3999 curl -sv --connect-timeout 2 http://kestrel.example/ -o /dev/null
* Uses proxy env variable http_proxy == 'http://127.0.0.1:3999'
*   Trying 127.0.0.1:3999...
* connect to 127.0.0.1 port 3999 from 127.0.0.1 port 57467 failed: Connection refused
```

**Notice:** the `Trying` address is the **proxy's**, not the destination's. A symptom like "it fails to connect to a destination I know is fine" is explained when the `Trying` line shows a different address. Then compare with `--noproxy '*'`: tested locally, it skipped the proxy and instead failed at name resolution (`Could not resolve host`), which is a *different* failure and therefore evidence that the proxy was in the path.

Look at the environment: `env | grep -i proxy`. Remember that a variable can be set in your shell, in a service's environment file, or in a container image, and these can differ. The command that matters is the one run **in the same environment as the failing program**.

---

## 6. TLS with `openssl s_client` and `curl -v`

**TLS** (Transport Layer Security) is what makes `https` private. In a handshake the server presents a **certificate** that says "this public key belongs to this name", signed by a **certificate authority** (CA). The client checks: (1) the signature chain leads to a CA the client trusts; (2) the certificate has not expired and is not yet-to-start; (3) the name being visited matches a name in the certificate. Any one failing gives an error.

One more term: **SNI** (Server Name Indication). A single IP address may host many names; the client says in its first message which name it wants, and the server chooses the matching certificate. Connecting by raw IP address with no name can therefore return a different certificate from the one you expect.

### 6.1 `openssl s_client`

From the OpenSSL manual (https://docs.openssl.org/master/man1/openssl-s_client/):

| Option | Meaning |
|---|---|
| `-connect host:port` | where to connect |
| `-servername name` | the SNI name sent in the handshake (defaults from `-connect` if that is a DNS name) |
| `-showcerts` | print the certificates the server sent, in order (not a verified chain) |
| `-CAfile file` | CA certificates to trust |
| `-verify_return_error` | fail the handshake on a verification error instead of continuing |
| `-brief` | short summary of the connection |

By default `s_client` shows verification errors but **continues anyway**, which is useful for diagnosis (you can still see the certificate) but means a connection that "works" may not have verified. Use `-verify_return_error` when you want it to stop.

Piping `echo |` into the command closes the connection immediately instead of waiting for input.

**Tested locally.** I created a self-signed certificate for `intake.kestrel.example` and served it with `openssl s_server`. First, with no trusted CA:

```text
$ echo | openssl s_client -connect 127.0.0.1:8443 -servername intake.kestrel.example 2>&1 | grep -E "Verify return code|verify error|subject=|issuer="
verify error:num=18:self-signed certificate
subject=CN=intake.kestrel.example
issuer=CN=intake.kestrel.example
Verify return code: 18 (self-signed certificate)
```

When `subject` and `issuer` are the same, the certificate signed itself, so no CA vouches for it. Now trusting that certificate explicitly:

```text
$ echo | openssl s_client -connect 127.0.0.1:8443 -servername intake.kestrel.example \
      -CAfile c.pem -verify_return_error -brief
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Peer certificate: CN=intake.kestrel.example
Verification: OK
```

### 6.2 Read the certificate itself

```bash
echo | openssl s_client -connect HOST:443 -servername HOST 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

Tested locally output (for the self-signed test certificate):

```text
subject=CN=intake.kestrel.example
issuer=CN=intake.kestrel.example
notBefore=Dec  7 03:43:48 2026 GMT
notAfter=Dec  9 03:43:48 2026 GMT
X509v3 Subject Alternative Name:
    DNS:intake.kestrel.example
```

Check three things: **`notAfter`** (expiry), **the names in `Subject Alternative Name`** (browsers and curl match the visited name against these), and **the issuer** (who vouches). To test expiry in a script: `openssl x509 -noout -checkend SECONDS` exits 0 if the certificate will still be valid that many seconds from now, and 1 if not. Tested locally: `-checkend 0` printed "Certificate will not expire" (exit 0) and `-checkend 864000` (ten days) printed "Certificate will expire" (exit 1) for the two-day test certificate. [Unverified against the OpenSSL x509 manual page; verified by running.]

### 6.3 A name mismatch, seen through curl

Use `--resolve` to point a *different name* at the same server, with the test certificate trusted. **Tested locally:**

```text
$ curl -sv --resolve other.example:8443:127.0.0.1 --cacert c.pem https://other.example:8443/ -o /dev/null
*  subject: CN=intake.kestrel.example
*  subjectAltName does not match host name other.example
* SSL: no alternative certificate subject name matches target host name 'other.example'
$ echo $?
60
```

The chain was trusted (`--cacert`), the connection worked, but the name visited is not in the certificate, and exit code 60 appears. This is exactly what to look for: **the same exit code (60) covers an untrusted chain and a wrong name; the message line tells them apart**. Read the `*` lines.

### 6.4 What else can go wrong with TLS

You can reason about these from the three checks above, without a lab to tell you which:

- **Expired certificate:** `notAfter` is in the past.
- **Chain incomplete:** the server sends its own certificate but not the intermediate one that links to a trusted CA. `-showcerts` shows what was sent.
- **The client's trust store is old or missing a CA:** common on minimal containers.
- **Wrong SNI:** you hit an address by IP, or a proxy, and got a default certificate for a different name.
- **Clock wrong:** a machine whose clock is far off sees valid certificates as expired or not yet valid.

The tool for each is the same: look at what was actually presented (`s_client`), compare it with what you expected (names, dates, issuer), and say which check failed.

---

## 7. Permissions: can this process read it?

Every file has an **owner**, a **group** and **mode bits**. `ls -l` shows them:

```text
-rw-r----- 1 deploy kestrel 3 Dec  7 09:15 note.txt
drwxr-x--- 3 deploy kestrel 96 Dec  7 09:15 spool
```

(Illustrative; the user and group are invented.) The first character is the type (`-` file, `d` directory). The next nine are three triplets: **owner, group, others**, each `rwx` for read, write, execute.

| Octal digit | Bits | Meaning |
|---|---|---|
| 7 | `rwx` | read, write, execute |
| 6 | `rw-` | read, write |
| 5 | `r-x` | read, execute |
| 4 | `r--` | read only |
| 0 | `---` | nothing |

`chmod 640 file` sets owner `rw-`, group `r--`, others `---`. The octal form is one to four digits, 4 for read, 2 for write, 1 for execute; symbolic forms like `chmod u+x file` add or remove bits (https://man7.org/linux/man-pages/man1/chmod.1.html).

### 7.1 Directories are different

For a **directory**, `x` means **search**: permission to *reach things inside it by name*. (The chmod manual describes `x` as "execute (or search for directories)".) Without `x` on a directory, you cannot open a file inside, even if the file itself is world-readable. `r` on a directory lets you list the names.

**To read `/srv/kestrel/spool/inbox/note.txt`, a process needs `x` on every directory in the path, and `r` on the file.** This is the most common reason that "the file is readable but the program cannot read it".

**Tested locally (macOS, same semantics):** with the directory `spool` stripped of `x`:

```text
$ cat spool/inbox/note.txt
cat: spool/inbox/note.txt: Permission denied
```

even though `note.txt` itself was readable by me. Restoring `x` on `spool` fixed it.

### 7.2 Who am I, really?

Permissions apply to the **user the process runs as**, which may not be you.

```bash
id                          # uid, gid, and groups of the current user
id deploy                   # the same for another user
ps -o user,pid,cmd -p PID   # which user is this running process?
```

A service run by systemd, in a container, or by a cron job often runs as a different user with a different set of groups. So the test is not "can *I* read it?" but "can *that user* read it?" You can try it as that user: `sudo -u deploy cat /path/file` (needs sudo rights). [Illustrative.]

### 7.3 Find the blocking directory: `namei -l`

On Linux, `namei -l PATH` prints the mode, owner and group of **every component of a path**. The manual says `-l` is the same as `-m -o -v`, i.e. mode, owners, vertical list (https://man7.org/linux/man-pages/man1/namei.1.html). (Not available on macOS; `ls -ld` each directory instead.)

**Illustrative output:**

```text
$ namei -l /srv/kestrel/spool/inbox/note.txt
f: /srv/kestrel/spool/inbox/note.txt
dr-xr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x deploy  kestrel kestrel
drwxr-x--- deploy  kestrel spool
drwxr-xr-x deploy  kestrel inbox
-rw-r----- deploy  kestrel note.txt
```

Read down the list as the process would. If the service runs as `www-data`, then at `spool` (`rwxr-x---`, others have nothing), `www-data` is neither owner nor in group `kestrel`, so it fails, at **that** line, not at the file. This is why this tool beats staring at the file's own permissions.

### 7.4 Other places permission errors come from

- **Write errors:** missing `w` on the file, or missing `w` on the *directory* when creating or deleting a file in it.
- **Execute errors:** a script without `x` ("Permission denied" when run directly), or a filesystem mounted without execution.
- **Read-only filesystem:** a different message (`Read-only file system`), not a mode problem.
- **SELinux or AppArmor** (extra mandatory-access layers on some distributions) can deny access even when the mode bits allow it. Learn to suspect them only after the mode and ownership checks pass.

A final rule of thumb for fixes: grant the **least** access that works (a group, not `chmod 777`). `777` hides the symptom and creates a security problem.

---

## 8. Putting it together: a worked investigation

A different case from what you will meet in the lab, to show the method. The Kestrel nightly export script, `export_kpi.py`, fails at 02:00 with "SSL: no alternative certificate subject name matches". You have a shell on the batch server. Illustrative session, with the reasoning:

```text
S1 symptom: curl exit 60, "no alternative certificate subject name matches target host name 'kpi.kestrel.example'"
```

*Reading it:* the name was resolved and a connection was made (otherwise exit 6 or 7). The fault is in TLS, the *name* check, not the chain. So skip DNS and port checks for now.

```bash
echo | openssl s_client -connect kpi.kestrel.example:443 -servername kpi.kestrel.example 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

*Hypothesis:* the certificate served does not list `kpi.kestrel.example`. *Output (illustrative):* SAN lists `DNS:reports.kestrel.example` only. *Conclusion:* hypothesis confirmed; the certificate is for a different name.

*New question:* why is that certificate served? Either the server is configured wrongly, or we reached a different server than intended. Check where the name goes:

```bash
dig +short kpi.kestrel.example          # -> 203.0.113.20
dig +short reports.kestrel.example      # -> 203.0.113.20   (same address!)
```

*Reading it:* both names point to the same address, so the server must choose a certificate by SNI. We sent SNI (`-servername`), so the server is choosing the `reports` certificate for `kpi`: a **server configuration** gap, not our script. *Record:* "the server at 203.0.113.20 has no certificate for kpi; evidence: SAN above; fix belongs to the server's owner."

What this session produced: a precise handover ("here is the command and its output"), no guesses, and no change to a machine that was not ours. Every step was one command, chosen to separate two explanations.

---

## Common mistakes and how to avoid them

| Mistake | Why it hurts | Instead |
|---|---|---|
| Changing three things at once | You cannot tell which one helped | One change, then re-test the original symptom |
| Testing from the wrong place | A pass on the server tells you nothing about a laptop | Test from where the failure occurs, and from where it works |
| Trusting "I can ping it" | Ping uses a different protocol; many networks block it | Test the actual protocol and port with `curl -v` |
| Ignoring the exit code | It names the layer | `echo $?` straight after the command |
| Using `-k` and forgetting it | Verification silently off, forever | Use `-k` only to prove a diagnosis, then remove it |
| Forgetting loopback vs all addresses | "Listening" is not "reachable" | Read the Local Address column in `ss` |
| Checking only the file's permissions | The directory above may block | `namei -l`, or `ls -ld` each directory |
| Testing as yourself instead of as the service user | Different user, different groups | `id`, `ps -o user`, `sudo -u` |
| Not recording commands | Cannot hand over; cannot show proof | Notes template: symptom, hypothesis, command, output, conclusion |
| Assuming `dig` and the program use the same lookup | `dig` ignores `/etc/hosts` and local caches | Compare with `getent hosts` and the hosts file |

---

## Try it yourself

These use your own laptop and local test servers; they are not the graded lab.

**1. Loopback versus all addresses.** Start a server twice: `python3 -m http.server 8081 --bind 127.0.0.1`, then (after stopping it) `python3 -m http.server 8081 --bind 0.0.0.0`. Each time find the listener (`ss -tlnp` on Linux, `lsof -nP -iTCP:8081 -sTCP:LISTEN` on macOS) and note the local address. *A good answer:* you can state which address shows `127.0.0.1` and which shows `*` or `0.0.0.0`, and explain which one a different machine could reach.

**2. Read the layers in curl.** Run `curl -sv http://127.0.0.1:8081/ -o /dev/null` against your server, then against a port with no server (`:8099`). Write down the exit code each time. *A good answer:* exit 0 with a status line for the first; exit 7 and a `Connection refused` line for the second, and a sentence on which layer each result rules out.

**3. Timing breakdown.** Run the `--write-out` command from section 3.2 against `http://127.0.0.1:8081/` and against a public HTTPS site of your choice (add `https`). Compare `dns`, `connect`, `tls` and `total`. *A good answer:* `tls` is zero for plain HTTP and non-zero for HTTPS, and `connect` is much smaller for localhost than for a remote host.

**4. Make a certificate fail on purpose.** Create a self-signed certificate with `openssl req -x509 -newkey rsa:2048 -nodes -keyout k.pem -out c.pem -days 2 -subj "/CN=demo.example" -addext "subjectAltName=DNS:demo.example"`, serve it with `openssl s_server -accept 8443 -cert c.pem -key k.pem -www`, and connect with `curl https://localhost:8443/`, then with `--cacert c.pem --resolve demo.example:8443:127.0.0.1 https://demo.example:8443/`. *A good answer:* the first fails with exit 60 (self-signed); the second succeeds; you can say what changed (trust and a matching name).

**5. A permission puzzle.** Make `a/b/c.txt` with mode 644 for the file, and strip `x` from directory `a` (`chmod a-x a`). Try `cat a/b/c.txt`. Restore `x` and try again. *A good answer:* it fails with "Permission denied" while the file mode is fine; you can say why (search permission on `a`) and which command would have found the blocking directory (`namei -l` on Linux, `ls -ld a a/b` anywhere).

---

## Self-check

1. State the four steps of the method. Why record a rejected hypothesis?
2. What does a Local Address of `127.0.0.1:8081` in `ss` output mean for a client on another machine?
3. Your `curl` exits with 6, and another one with 7. What does each tell you about the layer of the fault?
4. In `curl -v` output, what do the prefixes `*`, `>` and `<` mean?
5. In a `dig` answer, what do `status: NXDOMAIN` and `status: NOERROR` with `ANSWER: 0` each mean? What is the TTL?
6. Why does `curl -v` showing `Uses proxy env variable` change your diagnosis of "cannot connect"?
7. A TLS failure gives curl exit code 60. Name two different causes, and say how you tell them apart.
8. A file is mode 644 but a service user gets "Permission denied". Name two places to look.

<details>
<summary>Answers</summary>

1. Observe, hypothesise, test, record. A rejected hypothesis is evidence: it removes a possibility and often leads straight to the next one, and it stops you (or a colleague) testing it twice.
2. The service accepts connections only from the same machine (loopback). A remote client gets "connection refused" even though the service is running.
3. 6: the name could not be resolved (name layer, DNS or configuration). 7: the name resolved but the TCP connection could not be made (wrong port, nothing listening, something blocking).
4. `*` curl's own information; `>` headers sent to the server; `<` headers received from the server.
5. NXDOMAIN: the name does not exist. NOERROR with zero answers: the name exists but has no record of the type asked. TTL: how many seconds a resolver may cache the answer.
6. The `Trying` address is the proxy's, so the failure may be the path to the proxy or the proxy's behaviour, not the destination. You then compare with `--noproxy` and check the environment variables.
7. Untrusted chain (for example self-signed or unknown CA) versus a name mismatch (visited name not in the certificate's SAN). The message lines (`self signed certificate` versus `subjectAltName does not match host name`) and `openssl s_client` verify output tell them apart.
8. Search (`x`) permission on a directory in the path; the user's actual identity and groups (`id`); also possibly a mandatory-access layer such as SELinux after mode and ownership pass.

</details>

---

## Glossary

- **Process / PID:** a running program and its numeric ID.
- **Port:** a number identifying a service on a machine (0 to 65535).
- **Socket / listening socket:** one end of a connection; a socket waiting for incoming connections.
- **Bind address:** which interface(s) a program accepts connections on (`127.0.0.1` loopback only; `0.0.0.0` all IPv4).
- **Loopback:** the machine talking to itself, at `127.0.0.1`.
- **Exit code:** the number a command returns; 0 means success.
- **DNS / resolver / record / TTL:** the system turning names into data; the server you ask; one entry (A, CNAME, MX, TXT); how long an answer may be cached.
- **NXDOMAIN / NOERROR / SERVFAIL:** DNS statuses: no such name; answered; the server failed to get an answer.
- **Proxy:** a middle machine that makes requests for you; chosen via environment variables such as `https_proxy`.
- **TLS / certificate / CA:** the protocol behind https; a signed statement binding a key to names; a trusted signer.
- **SNI:** the name the client sends so the server can choose a certificate.
- **SAN (Subject Alternative Name):** the list of names a certificate is valid for.
- **Mode bits:** `rwx` for owner, group and others; `x` on a directory means search.
- **Hypothesis:** a guess that a test could prove wrong.

---

## Further reading

All opened while preparing this chapter.

- `ss` manual: https://man7.org/linux/man-pages/man8/ss.8.html. Options and the state and port filters.
- `ps` manual: https://man7.org/linux/man-pages/man1/ps.1.html. The two option syntaxes and the warning about mixing them.
- Everything curl, verbose output: https://everything.curl.dev/usingcurl/verbose/. What each prefix in `curl -v` means.
- Everything curl, exit codes: https://everything.curl.dev/cmdline/exitcode.html. Which code means which layer.
- Everything curl, proxy environment variables: https://everything.curl.dev/usingcurl/proxies/env.html. Names, case rules and `NO_PROXY`.
- curl manual: https://curl.se/docs/manpage.html. `--write-out`, `--resolve`, `--noproxy`, `-x`, `-k`.
- `dig` manual: https://linux.die.net/man/1/dig. Query options and output controls.
- OpenSSL `s_client`: https://docs.openssl.org/master/man1/openssl-s_client/. Options for connecting, SNI and verification.
- `chmod` manual: https://man7.org/linux/man-pages/man1/chmod.1.html. Octal and symbolic modes; `x` as search on directories.
- `namei` manual: https://man7.org/linux/man-pages/man1/namei.1.html. Listing the permissions of every path component.
- MIT Missing Semester, 2026: https://missing.csail.mit.edu/. The shell, command-line environment, and debugging lectures.

---

## How this connects to your lab

Lab `W1-L2` (2 hours, Tuesday 15:45 to 17:45) gives you five symptoms in a prepared environment. They cover ports, DNS, a proxy, TLS and permissions, which are the five areas this chapter teaches the tools for. For each symptom you must find the root cause using `ss`, `curl -v`, `dig` and `openssl`, and write down **the command that proved it**. The target is to root-cause at least four of the five within 90 minutes.

The cases in the lab are not the cases in this chapter, so do not look for an exact match. What carries over is the method and the reading skills: which layer does the exit code point to, what does the `Trying` line say, what do the certificate's names and dates say, which user is the process, which directory blocks it. An instructor will show one symptom live and then step back. If you stall, use the ladder from W01-T01; the first question you will be asked is "what is your hypothesis, and which command would separate it from the others?" Bring your notes.
