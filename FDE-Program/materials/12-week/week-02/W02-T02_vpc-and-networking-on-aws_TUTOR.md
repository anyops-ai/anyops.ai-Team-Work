# W02-T02 · VPC and networking on AWS — TUTOR GUIDE
> Week 2 · Mon (D6) 13:15–15:15 instruction, 15:15–17:45 lab · 2 h instruction / 2.5 h lab · Domain D2 (CLD block) · Lab W2-L2
> Learner companion: W02-T02_vpc-and-networking-on-aws_LEARNER.md

## 1. Outcomes
By the end a learner can:
- Split a CIDR block into subnets and state the five reserved addresses per subnet.
- Say whether a subnet is public or private by reading its route table, not its name.
- Explain internet gateway versus NAT gateway, including the cost of leaving a NAT gateway running.
- Explain security groups (stateful, allow-only) versus network ACLs (stateless, ordered allow/deny).
- Use Reachability Analyzer to predict, run and read a path check, and state what it cannot prove.

## 2. Place in the program
- Prerequisites: W01-T03 (ports, TCP, `curl`, `dig`), W01-T06 (accounts, regions/AZs, IAM, billing alarms).
- Later dependencies: W02-T05 (EC2 in a subnet), W02-T11 (ALB across two AZs), W02-T12 (Breakage 0 network faults: the vocabulary route/firewall/gateway is reused), W03-T02 (RDS in private subnets), W03-T04 (Fargate behind an ALB), W03-T03 (the VPC as Terraform).
- Kestrel Freight: the exception tracker will have a public ALB, a private app tier and a private database. Teach with the Pinecone Books bookshop topology in the learner file, not with the lab's topology.

## 3. Teaching outline

### 3.1 CIDR and subnets (about 20 min)
Overview: a CIDR block is an address range; prefix length sets its size (`2**(32-prefix)`). A VPC takes a /16 to /28; subnets live in exactly one AZ and lose five addresses each.
- Key points: reserved `.0` `.1` `.2` `.3` and last address; subnets must not overlap; ask for the customer's address plan before choosing a range; avoid the ranges AWS services use (172.17.0.0/16).
- Cue: do the arithmetic on the board for `10.20.0.0/16` into `/24`s, then confirm with Python `ipaddress`.
- Check: "How many usable addresses in a /28 subnet?" (11)

### 3.2 Route tables and longest prefix match (about 25 min)
Overview: a route table maps destinations to targets; `local` covers the VPC; the most specific route wins; no match means drop. Subnet association (main route table by default) decides which table applies.
- Key points: `0.0.0.0/0` is the default route; a new subnet silently uses the main route table; routes control where traffic leaving a subnet can go.
- Cue: show the three route tables of the example (public, app, data) and run the `lookup` simulation. Give Reachability Analyzer's vocabulary early (plan stall point 1): route / firewall / gateway / load balancer.
- Check: "Which target does a packet to 10.20.20.5 use from a subnet whose table has `0.0.0.0/0 -> igw`?" (local)

### 3.3 Public versus private is a routing fact (about 10 min)
Overview: AWS defines subnet types by routing: public (route to an IGW), private (no direct IGW route; may use NAT), isolated (no outside routes). Names mean nothing.
- Key points: a route to an IGW is necessary but not sufficient (IPv4 needs a public address, plus firewalls).
- Cue: show a subnet named "private" whose table has an IGW route. Ask the room to decide, then check the table.
- Check: "Instance has only a private IP in a subnet routed to an IGW. Internet access?" (No)

### 3.4 Internet gateway versus NAT gateway, and cost (about 20 min)
Overview: IGW is two-way and free to own; a public NAT gateway sits in a public subnet with an Elastic IP and lets private subnets start outbound connections only.
- Key points: NAT bills hourly plus per GB; the VPC pricing page example used US East (Ohio) $0.045/h and $0.045/GB (rates vary by region; check the page); public IPv4 addresses bill $0.005/h; one NAT per AZ for resilience; regional NAT gateways exist (read-only mention); sandbox may deny NAT outside lab windows (plan instructor note: verify guardrails before Monday).
- Cue: back-of-envelope on the board: 0.045 x 730 is about $33 a month per gateway. Say "create it last, delete it first".
- Check: "Why can't the internet start a connection to an instance behind a NAT gateway?"

### 3.5 Security groups versus network ACLs (about 25 min)
Overview: SG is stateful, allow-only, on the interface, and can reference other SGs. NACL is stateless, ordered, allow and deny, on the subnet, and needs return (ephemeral port) rules.
- Key points: SG referencing instead of IP ranges; least privilege (only the public ALB's 443 may be open to `0.0.0.0/0`); default NACL allows all, custom denies all; NACL rules apply at the subnet boundary, not inside it.
- Cue: draw a request and its reply crossing an SG and a NACL; mark where the reply needs a rule. Ask "which of the two do you reach for first?"
- Check: "A site works for some clients and hangs for others behind a custom NACL. What do you suspect?" (missing ephemeral-port return range)

### 3.6 VPC endpoints at concept level (about 10 min)
Overview: gateway endpoints (S3, DynamoDB) add a route and have no hourly or data charge per the pricing page; interface endpoints (PrivateLink) put an interface in your subnet. Concept only; not built in the lab.
- Key points: more specific route beats the NAT default; endpoint policies; interface endpoint pricing not verified, so tell learners to check.
- Cue: add the S3 endpoint route to the example `rt-app` and ask which route wins for S3 traffic.
- Check: "Name a cost reason to add an S3 gateway endpoint."

### 3.7 Reachability Analyzer: what it proves and what it does not (about 20 min)
Overview: a static model of configuration; it does not send packets. Defines a path (source, destination, protocol, port), returns `NetworkPathFound`, hop details and explanation codes.
- Key points: priced per analysis ($0.10 on the VPC pricing page; verify current); does not check app health, DNS, TLS, host firewalls, target health; supports IPv4 resources only; analyses are deleted after 120 days; "denied" checks are as important as "allowed" ones; predict before you run.
- Cue: show a trimmed blocked-path result and have learners classify the code as route, firewall or gateway. Use the P1-P5 table in the learner file as the demo (a different topology from the lab).
- Check: "The analysis says reachable but curl times out. Give two possible reasons."

### 3.8 Live build and walk-through (about 10 min, interleaved)
The plan has the instructor build a VPC live once. Build only the Pinecone-style skeleton or a minimal public+private pair; do not build the lab's four paths. Narrate each object with the question "which of route, firewall, gateway is this?".

## 4. Labs and project work linked to this topic
- `W2-L2` VPC by hand · D2 · 2.5 h · Deliverable: VPC with public/private subnets, IGW/NAT, security groups.
- Pass criteria (from the plan): Reachability Analyzer confirms 4 given paths (2 allowed, 2 denied); private instance reaches the internet only via NAT; no SG open to 0.0.0.0/0 except 443 on the ALB.

## 5. Common misconceptions and stall points
- "private subnet" because of the name (plan stall point 1: a subnet that is "public" in name only). Fix: open the route table first.
- NAT gateway placed in a private subnet; expects inbound through NAT.
- Forgetting the route table association, so the subnet inherits the main table.
- Believing "reachable" means "working". It means configuration permits it.
- Expecting an SG to deny; SGs only allow. Denies need a NACL.
- Leaving NAT gateways and Elastic IPs running after the lab (cost). Check teardown before learners leave.
- Instructor-only: the lab's four paths are given to learners; do not hand out answers in advance, and do not reuse the learner file's P1-P5 table as the lab paths.

## 6. Checks for understanding
1. Q: Usable addresses in a /24 subnet in AWS? A: 251 (256 minus five reserved).
2. Q: What makes a subnet public? A: A route to an internet gateway in its route table.
3. Q: SG versus NACL in one sentence each. A: SG: stateful allow-only firewall on the interface. NACL: stateless ordered allow/deny firewall on the subnet.
4. Q: Why a NAT gateway needs a public subnet. A: It must reach the IGW, and the IGW needs it to have a public (Elastic) IP.
5. Q: Name two limits of Reachability Analyzer. A: Does not send packets or check app health; IPv4 only; no DNS/TLS/host firewall.
6. Q: Which resource bills while idle? A: NAT gateway (hourly), Elastic IP/public IPv4, ALB.

## 7. Facilitation notes
- Pairing: pairs; one drives the console, one predicts the Reachability result before each run and writes it down.
- Escalation ladder: 0 min re-read the route table and the explanation code; 10 min ask your pair; 25 min floating instructor with a written question ("I expected X from route table Y, I saw code Z"); 40 min instructor pairs with you.
- Pre-stage: sandbox account with SCP guardrails live before Monday (NAT gateways and large instance types denied by default and enabled in lab windows); tags on create; a billing alarm; the pricing page open in a tab for the cost slide.
- Hazards: NAT gateways and public IPv4 addresses bill by the hour; teardown order matters (instances, then NAT and release Elastic IP, endpoints, route tables, security groups, subnets, IGW, VPC). Console labels change; point to the docs.
- Reachability Analyzer takes a few minutes per analysis and costs per run; tell learners not to loop it.
- Everything in the learner file is theory; no AWS commands in it were run. Do not present them as verified.

## 8. Sources
Opened and read:
- https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html
- https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html
- https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html
- https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html and .../nat-gateways-regional.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html and .../default-security-group.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html and .../custom-network-acl.html
- https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html
- https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html, .../how-reachability-analyzer-works.html, .../getting-started-cli.html, .../explanation-codes.html
- https://aws.amazon.com/vpc/pricing/ (NAT gateway example rates, $0.10 per Reachability Analyzer analysis, public IPv4 $0.005/h, gateway endpoint no charge)
- [Unverified] interface endpoint pricing; default outbound rules of newly created non-default security groups; page https://docs.aws.amazon.com/vpc/latest/userguide/gateway-endpoints.html loaded without content, so gateway-endpoint routing detail comes from the PrivateLink concepts page and general knowledge.
