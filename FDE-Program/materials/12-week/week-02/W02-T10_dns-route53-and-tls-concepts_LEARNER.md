# DNS, Route 53 and TLS concepts
> Week 2 · Topic W02-T10 · Read before or after the Thursday 17:15 half-hour, and before Friday's ALB lab · About 40 min to read

## What you will learn
- How a name such as `www.example.com` becomes an IP address, step by step, and which step is cached.
- The common DNS record types and what each is for, with real `dig` output.
- What TTL means and why a DNS change is never quite instant.
- What Route 53 is: hosted zones, records, alias records and routing policies (concepts only).
- How TLS proves you reached the right server: certificate chain, SAN, expiry, SNI and the handshake in outline.
- What AWS Certificate Manager (ACM) does, and why this program does **not** build it.

**Read this first.** In this program, **Route 53 and ACM are discussed but not built. No domain name is provisioned for you.** That means the endpoints you create in labs have no friendly name and no real certificate. TLS will not "just work" on them. Where a lab endpoint uses plain HTTP, that is a limitation of the sandbox, not a recommendation. A real customer endpoint needs a domain, a DNS record and a certificate.

## Why this matters for a Forward Deployed Engineer
Kestrel Freight's supervisors open a link in the morning and see "Your connection is not private". Or the dashboard works on the office Wi-Fi and fails from a driver's phone. Or you moved a service to a new load balancer and half the users still reach the old one for an hour. Each of these is a DNS or certificate story, and none of them is visible in your application code. An FDE who can say "that is a stale cache, it will clear in 20 minutes" or "the certificate does not list that hostname" saves a customer an afternoon of guessing. You also need the vocabulary to talk to the customer's IT team, who own the domain and will not give you the console.

## Before you start
- W01-T03: you have used `curl -v`, `dig` and `openssl s_client` from the shell.
- W02-T02: you know what a VPC and a public subnet are.
- Commands here need only a terminal with `dig` and `openssl`. Every output labelled **tested locally** was produced on 7 December 2026 from a laptop (dig 9.10.6, OpenSSL 3.6.1). Your addresses, times and TTL numbers will differ.

## 1. Why names exist, and who answers

Computers reach each other by IP address (such as `192.0.2.44`, IPv4, or `2001:db8::1`, IPv6). People use names. The **Domain Name System (DNS)** is the worldwide, distributed directory that turns names into values, mostly addresses.

No single server holds all names. The directory is split into **zones**, each run by whoever owns that part of the name space. A lookup involves several roles:

| Role | Job |
|---|---|
| **Stub resolver** | The small client in your operating system or browser. It asks one configured server and does no hunting itself. |
| **Recursive resolver** | Does the hunting on your behalf and **caches** the results. Usually run by your ISP, company, or a public provider. |
| **Root name servers** | Know which servers handle each top-level domain (`.com`, `.org`). |
| **TLD name servers** | Know which servers are authoritative for each domain under the TLD. |
| **Authoritative name server** | Holds the real records for a zone and gives the final answer. |

The AWS Route 53 guide describes the same flow: your request goes to a resolver, which asks a root server, then a TLD server (for `.com`), which names the authoritative servers; the resolver then asks one of those, gets the IP, caches it and returns it to the browser.

```text
 browser --> stub --> recursive resolver --> root ".":  "ask .com servers"
                              |------------> .com TLD:  "ask these name servers for example.com"
                              |------------> authoritative: "example.com A = 104.20.23.154"
                              <-- answer is cached by the resolver for the TTL
```

You can watch this hierarchy with `dig +trace`. **Tested locally**, shortened to the interesting lines:

```text
$ dig +trace example.com A
.                 600     IN  NS   a.root-servers.net.        <- the root servers
...
com.              172800  IN  NS   a.gtld-servers.net.        <- .com servers (the TLD)
...
example.com.      172800  IN  NS   hera.ns.cloudflare.com.    <- delegated to these servers
...
```

What to notice: each level tells you only who to ask next. The owner of `example.com` chose its name servers (here Cloudflare's) by telling the registrar, and the registrar published that choice in the `.com` zone. This handing-over is called **delegation** and uses **NS records**.

To ask an authoritative server directly, send the query to it and switch recursion off. The flag `aa` in the reply means "authoritative answer". **Tested locally:**

```text
$ dig @hera.ns.cloudflare.com example.com A +norecurse
;; flags: qr aa; QUERY: 1, ANSWER: 2, ...
example.com.   300   IN   A   104.20.23.154
example.com.   300   IN   A   172.66.147.243
```

Compare with asking your normal resolver: the flags there show `rd ra` (recursion desired and available) and no `aa`, because it is relaying a cached answer.

## 2. Record types

A **record** (resource record) has a name, a type, a TTL and a value. Types you need now:

| Type | Meaning | Example value |
|---|---|---|
| **A** | Name to IPv4 address | `104.20.23.154` |
| **AAAA** | Name to IPv6 address | `2606:4700:10::6814:179a` |
| **CNAME** | "This name is an alias for that other name" | `www.iana.org.cdn.cloudflare.net.` |
| **MX** | Mail servers for the domain, with a preference number | `0 .` |
| **TXT** | Free text; used for domain verification and email policy (SPF, DKIM) | `"v=spf1 -all"` |
| **NS** | Name servers for the zone (delegation) | `hera.ns.cloudflare.com.` |
| **SOA** | Start of authority: zone admin data and timers | one per zone |

Real answers, **tested locally**:

```text
$ dig example.com A +noall +answer
example.com.   153   IN   A      104.20.23.154
example.com.   153   IN   A      172.66.147.243

$ dig example.com AAAA +short
2606:4700:10::6814:179a
2606:4700:10::ac42:93f3

$ dig www.iana.org CNAME +noall +answer
www.iana.org.   249   IN   CNAME   www.iana.org.cdn.cloudflare.net.

$ dig example.com MX +noall +answer
example.com.    300   IN   MX      0 .

$ dig example.com TXT +noall +answer
example.com.    300   IN   TXT     "v=spf1 -all"
example.com.    300   IN   TXT     "_k2n1y4vw3qtb4skdx9e7dxt97qrmmq9"
```

What to notice:

- A name can have several answers of the same type (two A records). Clients may use any of them.
- A CNAME says "ask again for that other name". The resolver follows the chain. A name that has a CNAME cannot have other record types at the same name, and a CNAME cannot sit at the **zone apex** (the bare domain `example.com`) because the apex must hold the NS and SOA records.
- `MX 0 .` is a deliberate way of saying "this domain accepts no mail". Not every odd-looking record is a bug.
- The two TXT records show how one name can carry several separate pieces of text: an email policy and a verification token for some service.
- The `153` in the first answer is the **remaining TTL** in the resolver's cache, not the zone's configured value. Section 3.

A name that does not exist gets a different answer. **Tested locally:**

```text
$ dig nosuchname.invalid A
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, ...
```

`NXDOMAIN` means "that name does not exist". Contrast it with `NOERROR` plus an empty answer, which means "the name exists but has no record of that type". Both can be cached.

## 3. TTL and caching

**TTL (time to live)** is a number of seconds. It tells every cache how long it may reuse an answer without asking again. The owner of the zone sets it on each record. Caches count it down.

**Tested locally:** asking the authoritative server gave a TTL of `300` (the configured value). Asking my usual resolver gave `153`, and one second later `287` after the cache had refreshed. Two reads of the "same" record, two different numbers, because the second number is *how long this cache may still keep it*.

Consequences you will feel:

1. **A change is not instant.** If you change an A record, every cache that already has the old value may keep serving it until its TTL runs out. Lower the TTL a day or more *before* a planned move (so caches expire quickly), make the change, then raise it again.
2. **Different users can see different answers** for a while. "It works for me" is often a cache.
3. **Negative answers are cached too.** RFC 2308 says a cached `NXDOMAIN` lives for the lesser of the zone's SOA record TTL and the SOA `MINIMUM` field, and it suggests resolvers cap this at between one and three hours. If you query a name before you create it, you may keep seeing "does not exist" after you create it.
4. **Browsers and operating systems cache as well.** Flushing the resolver cache on one laptop does not help another.

A tool to isolate cache problems: ask a different resolver, or ask the authoritative server directly (section 1). If the authoritative server gives the new value and your resolver gives the old one, you are waiting for a cache.

## 4. Route 53 at concept level (discussed, not built)

**Amazon Route 53** is AWS's DNS service. Three ideas:

**Hosted zone.** A container for the records of one domain, with the same name as the domain. Public hosted zones answer queries from the internet. Private hosted zones answer queries from inside one or more VPCs. When you register a domain through Route 53, it creates a public hosted zone for it automatically.

**Records.** Each has a name, a type and a value, as in section 2. The name of each record must end in the zone's name.

**Alias records.** A Route 53 extension. An alias record points a name at certain AWS resources (the docs list CloudFront distributions, S3 website buckets, Elastic Load Balancing load balancers and others) or at another record in the same zone. Compared with a CNAME, the docs say:

- you can create an alias at the zone apex, but you cannot create a CNAME there;
- Route 53 does not charge for alias queries to AWS resources, but does charge for CNAME queries;
- for an alias pointing at an AWS resource you cannot set the TTL; Route 53 uses the resource's default;
- in a `dig` answer an alias appears as a plain A or AAAA record; you only see that it is an alias in the console or API.

That last point matters for debugging: `dig` cannot tell you whether a record is an alias.

**Routing policies.** When you create a record you choose how Route 53 answers queries. The documented policies are: simple (one resource), failover (active and passive), geolocation (by user location), geoproximity (by resource location), latency (to the Region with the best latency), IP-based, multivalue answer (up to eight healthy records at random), weighted (in proportions you set) and AZ-affinity. Health checks let Route 53 stop returning an unhealthy answer.

A realistic picture for a customer:

```text
 users --> kestrel.example (A, alias) --> an Application Load Balancer --> targets
              ^
              record lives in a Route 53 public hosted zone
              whose NS records the registrar has delegated to
```

**Reminder.** You will not create any of this. No domain is provisioned in the program, so there is no hosted zone to create and nothing to point an alias at. Your ALB (tomorrow) gets an AWS-generated DNS name instead. Real engagements always involve the customer's own DNS owner; learn to write them a clear request: "please add this record, type, name, value, TTL, and tell me when it is done".

## 5. How TLS works

**TLS (Transport Layer Security)** is the protocol under HTTPS. It gives three things: the data is encrypted (confidentiality), nobody can change it in transit without detection (integrity), and you have evidence you are talking to the server you named (authentication). The last one rests on **certificates**.

### 5.1 What a certificate is

A certificate is a signed statement: "this public key belongs to these names, valid between these dates, vouched for by this issuer". A **certificate authority (CA)** is an organisation that signs certificates. Your operating system or browser ships with a **trust store**, a list of root CA certificates it trusts.

Key fields:

- **Subject / SAN (Subject Alternative Name):** the hostnames the certificate is valid for. Modern clients check the SAN list. A SAN can contain a wildcard such as `*.example.com`.
- **Issuer:** who signed it.
- **Validity (notBefore and notAfter):** the dates between which it is valid. Outside them, it is rejected. Lifetimes of publicly trusted certificates are being shortened across the industry, so automated renewal matters more each year.
- **Public key and signature algorithm.**

### 5.2 The chain

The server usually sends not just its own **leaf** certificate but also the **intermediate** certificates that link it to a **root** your client already trusts. The client checks each signature up the chain.

**Tested locally** (trimmed). `-servername` supplies the SNI name (section 5.3):

```text
$ openssl s_client -connect example.com:443 -servername example.com -showcerts
Certificate chain
 0 s:CN=example.com
   i:C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
   v:NotBefore: Nov 24 23:48:34 2026 GMT; NotAfter: Feb 22 23:53:08 2027 GMT
 1 s:C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
   i:C=US, O=SSL Corporation, CN=SSL.com TLS Transit ECC CA R2
 2 s:C=US, O=SSL Corporation, CN=SSL.com TLS Transit ECC CA R2
   i:C=US, O=SSL Corporation, CN=SSL.com TLS ECC Root CA 2022
 3 s:C=US, O=SSL Corporation, CN=SSL.com TLS ECC Root CA 2022
   i:C=GB, ... CN=AAA Certificate Services
...
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verification: OK
Verify return code: 0 (ok)
```

How to read it:

- `s:` is the subject, `i:` is the issuer. Each certificate's issuer is the next certificate's subject. That is the chain.
- Entry 0 is the leaf for `example.com`, valid for 90 days in this run.
- `Verify return code: 0 (ok)` says the chain verified to a trusted root and the dates were valid.
- `Protocol: TLSv1.3` is the version negotiated.

To print only the leaf's names and dates (**tested locally**):

```text
$ echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
    | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
subject=CN=example.com
issuer=C=US, O=SSL Corporation, CN=Cloudflare TLS Issuing ECC CA 3
notBefore=Nov 24 23:48:34 2026 GMT
notAfter=Feb 22 23:53:08 2027 GMT
X509v3 Subject Alternative Name:
    DNS:example.com, DNS:*.example.com
```

The SAN lists `example.com` and the wildcard `*.example.com`. That is the list a client compares your hostname against.

### 5.3 SNI

One IP address can host many HTTPS sites. At the start of the TLS handshake the server has not yet seen any HTTP, so it does not know which site you want. **Server Name Indication (SNI)**, defined in RFC 6066, solves this: the client puts the hostname into a `server_name` extension of its first message (the ClientHello) so the server can pick the right certificate. Tested locally: the same server, asked with a different SNI name, returned a different certificate (subject `CN=example.org`) than for `example.com`. If you test with `openssl s_client` and forget `-servername`, you may get a default certificate that does not match, and conclude, wrongly, that the site is broken.

### 5.4 The handshake in outline

TLS 1.3 (RFC 8446), simplified:

```text
 client                                          server
   | ClientHello (SNI, key share, algorithms)  -->  |
   | <-- ServerHello (its key share)                |
   | <-- (now encrypted) certificate chain,         |
   |      proof it owns the key, Finished           |
   | Finished  -->                                  |
   | <==== application data (HTTP) encrypted ====>  |
```

The two sides agree on keys using the key shares; the certificate then proves the server really holds the key for the name. You do not need the cryptography today. You need the order: *name resolved (DNS), TCP connected, TLS handshake, then HTTP*. A failure at one layer looks different from a failure at another, which is the heart of Friday's troubleshooting method (W02-T12).

### 5.5 What verification checks

A client checks at least: the chain leads to a trusted root; every certificate is within its dates; the leaf is valid for the hostname you asked for. These produce different, readable errors. **Tested locally**, using public test sites built for this purpose:

```text
$ openssl s_client -connect expired.badssl.com:443 -servername expired.badssl.com
verify error:num=10:certificate has expired
Verify return code: 10 (certificate has expired)

$ curl https://expired.badssl.com/
curl: (60) SSL certificate problem: certificate has expired

$ curl https://wrong.host.badssl.com/
curl: (60) SSL: no alternative certificate subject name matches target host name 'wrong.host.badssl.com'
```

Now a surprise that bites people. Running `openssl s_client` against `wrong.host.badssl.com` gave `Verify return code: 0 (ok)`, even though the name does not match. `s_client` verifies the chain but, by default, does **not** check the hostname. Asking it to check, **tested locally**:

```text
$ openssl s_client -connect example.com:443 -servername example.com -verify_hostname wrong.example.net
verify error:num=62:hostname mismatch
Verify return code: 62 (hostname mismatch)
```

Lesson: `curl` checks the hostname by default; `openssl s_client` does not unless you pass `-verify_hostname` (or `-verify_ip`). When the two tools disagree, that is itself a clue. Also, the error text is the evidence: write down the number and the words, not "TLS is broken".

## 6. ACM at concept level

**AWS Certificate Manager (ACM)** creates, stores and renews certificates for use with AWS services. Facts from the AWS docs:

- You can use ACM certificates with integrated services such as Elastic Load Balancing. When you create an HTTPS listener on an ALB you specify a certificate from ACM, and the load balancer uses it to terminate the connection and decrypt requests.
- Certificates are **regional**: a certificate for the same name in two Regions must be requested (and validated) in each. CloudFront is the exception to remember: its certificate must be in the US East (N. Virginia) Region.
- **DNS validation:** to prove you control a domain, ACM gives you a CNAME record to add to your DNS. ACM renews the certificate automatically as long as it is in use and that CNAME stays in place. Delete the CNAME and renewal stops. If you cannot edit the domain's DNS, email validation is the alternative.
- A pending request that is never validated times out (the docs state 72 hours).
- ACM does not charge extra for certificates managed with it for integrated services; you pay for the resources you run. ACM also has paid plans for organisation-wide management. Prices change; check the ACM pricing page.
- Imported certificates are not renewed automatically.

What this means for the program: validation needs a domain you control. **None is provisioned**, so ACM is not built. A public certificate cannot be issued for the AWS-generated DNS name of a load balancer, because you do not control that domain [Unverified in the pages opened; stated from general knowledge of how domain validation works. Check the ACM docs if a customer asks]. The practical effect: expect the ALB in your lab to listen on HTTP only (your lab brief confirms the exact listener). Treat that as sandbox scaffolding. In a real engagement the ALB would have an HTTPS listener, a certificate from ACM (or the customer's CA), a Route 53 or customer DNS alias record, and an HTTP-to-HTTPS redirect.

You may also meet **TLS termination** language: with an ALB, TLS ends at the load balancer; traffic from the ALB to your targets may be plain HTTP unless you configure HTTPS to the targets. A Network Load Balancer with a TCP listener on 443 passes encrypted traffic through untouched and your targets terminate TLS (the ALB docs describe this option). Know where TLS ends in any design you present, because that decides where the private key lives.

## Common mistakes and how to avoid them
- **Treating a green padlock as proof of trust.** It proves encryption and a matching name, nothing more.
- **Forgetting `-servername`** with `openssl s_client`, then reading the wrong certificate.
- **Believing `Verify return code: 0` covers the hostname.** It does not by default.
- **Changing a record and testing at once.** Wait out the TTL, or query the authoritative server.
- **Putting a CNAME at the apex.** Use an alias (Route 53) or A/AAAA records.
- **Deleting the ACM validation CNAME** "because it looks unused". Renewal depends on it.
- **Letting a certificate expire.** Put its `notAfter` date in monitoring, or use automated renewal.
- **Assuming a lab endpoint has TLS.** In this program it usually does not.

## Try it yourself
1. **Trace a name.** Run `dig +trace example.com A` (or another domain you are allowed to query). Write down the three levels of server it passes through. A good answer names the root, the TLD and the authoritative level, with one server from each.
2. **Watch a TTL.** Run `dig example.com A +noall +answer` twice, a few seconds apart. Explain why the TTL differs between runs and what it is counting.
3. **Authoritative vs cached.** Find a domain's name server with `dig NS`, then query it directly with `dig @<server> <name> A +norecurse`. A good answer points to the `aa` flag.
4. **Read a chain.** Run the `openssl s_client` command against a site of your choice with `-servername`. List subject and issuer for each certificate, and the `notAfter` of the leaf. Then run the `x509 -ext subjectAltName` pipeline and say which hostnames it covers.
5. **Hostname check.** Repeat step 4 adding `-verify_hostname` with a name that is not in the SAN. Quote the error number and message.

## Self-check
1. Name the five roles involved in a name lookup, in order.
2. What does the `aa` flag in a `dig` reply tell you?
3. You change an A record whose TTL is 3600 seconds. What is the longest a cache may keep serving the old value, and what could you have done earlier to shorten the wait?
4. Why can't you put a CNAME at the zone apex, and what does Route 53 offer instead?
5. What is the SAN field and why does it matter more than the subject?
6. What problem does SNI solve?
7. `openssl s_client` says `Verify return code: 0 (ok)` but a browser refuses the site. Give one possible reason.
8. Why is Route 53 not part of your labs, and what is the effect on TLS in the Friday ALB lab?

<details>
<summary>Answers</summary>

1. Stub resolver, recursive resolver, root server, TLD server, authoritative server.
2. The answer came from a server that is authoritative for that zone, not from a cache.
3. Up to 3600 seconds from when that cache last fetched it (so up to an hour). Lowering the TTL well before the change would have shortened the wait.
4. The apex must carry the zone's NS and SOA records, which a CNAME would conflict with. Route 53 alias records can be created at the apex.
5. It lists every hostname the certificate is valid for; clients compare the requested hostname with the SAN list.
6. One IP can serve many HTTPS sites; the client names the host it wants during the handshake so the server can choose the right certificate.
7. The hostname does not match the SAN (s_client does not check it by default), or the client trusts a different set of roots, or the client's clock is wrong.
8. No domain is provisioned, so there is no hosted zone and no way to validate an ACM certificate. The ALB lab therefore has to use an AWS-generated name, and you should expect plain HTTP rather than a real certificate; TLS does not "just work" there.
</details>

## Glossary
- **DNS:** the distributed directory mapping names to values.
- **Zone:** a part of the name space managed by one owner.
- **Resolver (recursive):** a server that looks names up for you and caches results.
- **Authoritative server:** holds the zone's real records.
- **Delegation / NS record:** pointing a zone at its name servers.
- **TTL:** how long a cache may reuse an answer.
- **NXDOMAIN:** "this name does not exist".
- **Zone apex:** the bare domain name (`example.com`).
- **Alias record:** Route 53 record type that points at AWS resources and works at the apex.
- **Hosted zone:** Route 53's container for a domain's records.
- **TLS:** protocol giving encryption, integrity and server authentication under HTTPS.
- **Certificate / CA:** a signed binding of names to a public key / the organisation that signs.
- **Trust store:** the list of root CAs a client trusts.
- **SAN:** the list of hostnames a certificate covers.
- **SNI:** the hostname the client sends so the server can pick a certificate.
- **ACM:** AWS Certificate Manager.

## Further reading
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-dns-service.html : AWS's step-by-step lookup and the parts of a record.
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html : alias vs CNAME in detail.
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html : every routing policy in one list.
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html : public vs private hosted zones.
- https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html : what ACM does, regions and pricing statement.
- https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html : how the validation CNAME works and why to keep it.
- https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html : which certificates renew automatically.
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html : HTTPS listeners and the certificate requirement.
- https://www.rfc-editor.org/rfc/rfc8446#section-2 : the TLS 1.3 handshake overview, from the specification.
- https://www.rfc-editor.org/rfc/rfc6066#section-3 : the SNI extension.
- https://www.rfc-editor.org/rfc/rfc2308 : how negative answers are cached.

## How this connects to your lab
There is no lab for this topic. You will use its vocabulary on Friday. In `W2-L11` you build an ALB and an auto-scaling group and should be able to say, without looking it up, where a name would resolve to, why the endpoint is likely HTTP-only, and where TLS would end in a real design. In `W2-L12` (Breakage 0) your instructor drives a diagnosis of network faults while you predict what each command will show; knowing the layers (name, connection, certificate, HTTP) and the tools for each is what lets you predict well. This chapter teaches the tools and the vocabulary only. It does not tell you what you will find.
