# W02-T10 · DNS, Route 53 and TLS concepts — TUTOR GUIDE
> Week 2 · Thu (D9) 17:15–17:45 · Duration: 0.5 h instruction / 0 h lab · Domain D2 (cloud and infrastructure) · Block CLD
> Learner companion: W02-T10_dns-route53-and-tls-concepts_LEARNER.md

## 1. Outcomes (by the end a learner can…)
- Trace a name lookup from the stub resolver to the authoritative server, and say which step caches and for how long (TTL).
- Name the common record types (A, AAAA, CNAME, MX, TXT, plus NS and SOA) and say what each is for.
- Describe what a Route 53 hosted zone is, what alias records add over CNAME, and name two routing policies.
- Explain in plain words what a TLS certificate proves (chain, SAN, expiry, SNI) and read an `openssl s_client` chain.
- State clearly that ACM and Route 53 are discussed, not built, in this program, so TLS does not "just work" on their lab endpoints.

## 2. Place in the program
- Prerequisites: W01-T03 (curl -v, dig, the TLS handshake from the shell), W02-T02 (VPC), the Thursday Terraform slot just before this one.
- Later topics: W02-T11 (tomorrow's ALB: HTTPS listeners need a certificate), W02-T12 (Breakage 0 is network-fault diagnosis; this half hour is its vocabulary), W03-T06 (HTTP/TLS/DNS debugging drill), W03-T04 (ECS behind an ALB).
- Kestrel link: a customer's public endpoint will have a name and a certificate. When "the site is down" arrives, half of the causes are a record or a certificate, and an FDE has to recognise which.

## 3. Teaching outline
This is a 30-minute concept slot with no lab. Keep it a talk with three live commands. The learner file carries the detail.

### 3.1 Why names exist and who answers (about 8 min)
Overview: DNS is a distributed, cached directory that maps names to values. A lookup passes stub resolver, recursive resolver, root, TLD, authoritative server.
- Authoritative servers hold the truth for a zone; resolvers cache answers.
- NS records delegate; the registrar tells the parent zone which name servers to use.
Teaching cue: draw the five boxes; run `dig example.com A` and then `dig +trace example.com A`. Point at the TTL column and the `aa` flag when querying an authoritative server directly.
Check: which machine in the picture is the only one that can say "I am the source of truth"?

### 3.2 Record types and TTL (about 7 min)
Overview: A/AAAA give addresses, CNAME says "same as that other name", MX points mail, TXT holds text (verification, SPF), NS and SOA describe the zone.
- A CNAME cannot sit at the zone apex; Route 53 alias records can.
- TTL is how long a cache may reuse an answer. Low TTL before a change; caches may still hold old answers until it runs out.
- Negative answers (NXDOMAIN) are cached too.
Teaching cue: show `dig example.com MX` and `TXT`; run the same query twice and watch the TTL count down.
Check: you changed an A record at 10:00 and the TTL was 3600; when is the last cache guaranteed to have updated?

### 3.3 Route 53 at concept level (about 4 min)
Overview: Route 53 is AWS's DNS service. A hosted zone is a container of records for a domain; public zones answer the internet, private zones answer inside a VPC.
- Alias records point to AWS resources (ALB, CloudFront) and can sit at the apex.
- Routing policies (simple, weighted, latency, failover, geolocation and others) decide which answer a query gets. Health checks feed failover.
- Say it plainly: **Route 53 is discussed, not built, in this program. No domain is provisioned.**
Teaching cue: show the doc page for routing policies; do not open the console.
Check: what does an alias record let you do that a CNAME does not?

### 3.4 How TLS works (about 8 min)
Overview: TLS gives an encrypted channel and proof you reached the right server. The proof is a certificate chain that ends at a root your machine already trusts.
- Leaf certificate names (SAN) and validity dates; intermediates link the leaf to a root.
- SNI: the client says which hostname it wants so one IP can serve many certificates.
- Handshake in outline: ClientHello (with SNI), ServerHello, certificate and key exchange, Finished, then application data.
- Verification checks chain, dates and hostname. `openssl s_client` does not check the hostname unless asked.
Teaching cue: run `openssl s_client -connect example.com:443 -servername example.com`, circle the chain list and `Verify return code`. Contrast with `curl -v` on a name that the cert does not cover.
Check: a certificate is valid, unexpired and signed by a trusted CA, but the browser refuses it. Name one reason that is not about trust or dates.

### 3.5 ACM at concept level and the "not built" statement (about 3 min)
Overview: AWS Certificate Manager issues and renews certificates for AWS services such as ALB and CloudFront. DNS validation proves domain control with a CNAME record.
- Needs a domain you control; the program provisions none.
- Therefore the Friday ALB lab runs without a public certificate. Say why, and say that a production endpoint would not.
Teaching cue: one slide, "what you would do with a domain", then close the laptop.
Check: why can the Friday ALB lab not simply be given an HTTPS listener?

## 4. Labs and project work linked to this topic
No lab (plan row: Thu 17:15–17:45 CLD INS, "concepts; ACM discussed, not built"). The vocabulary is used in `W2-L11` (Friday) and `W2-L12` Breakage 0 (Friday afternoon, instructor-driven).

## 5. Common misconceptions and stall points
- "HTTPS means the site is safe." It means the channel is encrypted and the name matched; it says nothing about whether the site is honest.
- "DNS changes are instant." TTL and negative caching delay them.
- "CNAME and alias are the same." Alias is Route 53 specific and works at the apex.
- "`openssl s_client` printing `Verify return code: 0` means the name is right." Hostname checking must be requested (`-verify_hostname`); `curl` checks it by default.
- "ACM certificates can be copied to any region." They are regional; CloudFront needs its certificate in us-east-1.
- Learners may assume the program will give them a domain. Repeat the sentence in 3.3 and 3.5.
- Instructor only: this vocabulary is what Breakage 0 will use. Do not preview the Breakage 0 faults here or in the learner file; teach the tools, not the answers.

## 6. Checks for understanding
1. *Which server's answer has the `aa` flag?* An authoritative server for that zone.
2. *Why does a lookup sometimes return an old IP?* A cache (resolver or client) is still within the record's TTL.
3. *What is the SAN field for?* It lists every hostname the certificate is valid for.
4. *What does SNI solve?* It lets the client name the host it wants so the server can pick the right certificate when many share an IP.
5. *Why can't Friday's ALB have a normal HTTPS listener in this program?* A public ACM certificate needs a domain you control to validate; none is provisioned.
6. *Where must a CloudFront certificate live?* In ACM in the us-east-1 Region.

## 7. Facilitation notes
- Escalation ladder 0/10/25/40 applies, but this slot has no lab so questions are quick; park deep ones for Friday.
- Pre-stage: `dig` and `openssl` available on every machine (they were used in W01-T03). Test the three demo commands from the room network before the slot; corporate resolvers differ.
- Demo hosts: `example.com` is safe. If you show a failing certificate, use a public test site such as `expired.badssl.com` and say it is a deliberate test page. Do not use any hostname you may reuse in Breakage 0.
- Do not paste real customer domains into slides. Use `example.com` and `kestrel.example`.
- Cost/safety: nothing is created in AWS in this slot.
- Time check: if 3.1 runs long, skip `+trace` and show only the TTL countdown.

## 8. Sources
Opened and read:
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-dns-service.html
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html
- https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zones-working-with.html
- https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html
- https://docs.aws.amazon.com/acm/latest/userguide/dns-validation.html
- https://docs.aws.amazon.com/acm/latest/userguide/managed-renewal.html
- https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html
- https://www.rfc-editor.org/rfc/rfc8446#section-2 and https://www.rfc-editor.org/rfc/rfc6066#section-3 (TLS 1.3 handshake outline; SNI)
- https://www.rfc-editor.org/rfc/rfc2308 (negative caching)
- Local runs of `dig` 9.10.6 and `openssl` 3.6.1 against `example.com` and the public test hosts `expired.badssl.com`, `wrong.host.badssl.com`.

[Unverified] ACM certificate validity period and current plan pricing (the pages opened did not state them). Browsers and CAs are shortening publicly trusted certificate lifetimes; do not quote a number in class.
