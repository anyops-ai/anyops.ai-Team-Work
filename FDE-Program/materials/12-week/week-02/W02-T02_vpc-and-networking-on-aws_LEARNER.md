# VPC and networking on AWS: subnets, routes, gateways, firewalls and proving reachability
> Week 2 · Topic W02-T02 · Read before Monday 13:15 (skim) and after the lab · About 55 min to read

## What you will learn
- Read and write CIDR blocks, split a VPC into subnets, and know which addresses AWS reserves.
- Explain what a route table does, how the most specific route wins, and why a subnet is "public" or "private" because of its routes and not its name.
- Compare an internet gateway with a NAT gateway, including what each costs while it exists.
- Compare security groups (stateful, allow-only, attached to network interfaces) with network ACLs (stateless, ordered allow and deny, attached to subnets).
- Describe VPC endpoints at concept level, and say when you would use a gateway endpoint instead of a NAT gateway.
- Use Reachability Analyzer to check an intended path, read its explanation, and state what it can and cannot prove.

## Why this matters for a Forward Deployed Engineer
A customer asks you to put their internal service on AWS "so only our staff and the load balancer can reach it, but it must still download updates". Two weeks later the service cannot reach the internet, or worse, the database can be reached from anywhere. Nearly every "it cannot connect" ticket and every "why is this exposed" security finding comes down to the same handful of objects: subnets, routes, gateways and firewall rules. Kestrel Freight's exception tracker (Weeks 3-4) will put a web tier, a database and a worker in a VPC, and the people who understand which packet can go where are the people who can safely ship it. This chapter teaches those objects with a different example (an imaginary online bookshop), so that on Monday afternoon you can apply the same reasoning to your own build.

## Before you start
- Ports, TCP versus UDP, `curl -v` and `dig` (Week 1, W01-T03 `linux-and-the-network-from-the-shell`).
- AWS accounts, regions and Availability Zones (AZs), IAM basics and billing alarms (Week 1, W01-T06 `aws-core-model-and-first-steps`).
- Read the AWS cost warnings in section 4 before you create anything. Some resources in this chapter bill by the hour from the moment they exist.

Snippet labels: `tested locally` means I ran it on a laptop (Python `ipaddress` module). `illustrative` means it was not run, and anything that needs an AWS account says so. AWS console labels and prices change often; the docs linked at the end are the source of truth.

---

## 1. IP addresses and CIDR blocks

An IPv4 address is 32 bits, written as four numbers: `10.20.10.57`. A **CIDR block** (Classless Inter-Domain Routing) describes a range of addresses as an address plus a **prefix length**: `10.20.0.0/16` means "the first 16 bits are fixed, the remaining 16 bits are free". Fixed bits are the network; free bits are the hosts.

```text
Prefix   Free bits   Addresses       Example
/16      16          65,536          10.20.0.0/16      10.20.0.0  - 10.20.255.255
/20      12           4,096          10.20.0.0/20      10.20.0.0  - 10.20.15.255
/24       8             256          10.20.10.0/24     10.20.10.0 - 10.20.10.255
/28       4              16          10.20.0.0/28
```

The arithmetic is `2 ** (32 - prefix)`. A longer prefix means a smaller block. You can check it with Python's standard library:

```python
# tested locally
import ipaddress as ip
v = ip.ip_network("10.20.0.0/16")
print(v.num_addresses)                              # 65536
print(len(list(v.subnets(new_prefix=24))))          # 256 possible /24 subnets inside the /16
print(ip.ip_address("10.20.10.57") in ip.ip_network("10.20.10.0/24"))   # True
print(ip.ip_network("10.20.0.0/16").overlaps(ip.ip_network("10.20.128.0/17")))  # True
print(ip.ip_network("10.20.0.0/20").netmask)        # 255.255.240.0
```

### 1.1 What AWS allows
- A VPC must have an IPv4 CIDR block between `/16` (65,536 addresses) and `/28` (16 addresses). A subnet can also be between `/28` and `/16`.
- AWS recommends private ranges from RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`. Some AWS services use `172.17.0.0/16`, so avoid that range.
- **The first four and the last address of every subnet are reserved.** In `10.0.0.0/24`: `.0` network address, `.1` VPC router, `.2` DNS, `.3` reserved for future use, `.255` broadcast (unused). So a `/24` gives 251 usable addresses, and a `/28` gives only 11.
- Subnet CIDR blocks inside one VPC cannot overlap.

### 1.2 Plan for the future
You cannot resize a CIDR block after creating it (you can add secondary blocks). Overlapping ranges are a problem later: two VPCs (or a VPC and a customer's office network) with overlapping CIDRs cannot be connected by peering or a VPN without painful workarounds. When a customer says "we may connect this to our data centre", ask for their address plan **first**. Picking `10.0.0.0/16` for everything because it is the example in every tutorial is a classic mistake.

## 2. Our example: the Pinecone Books topology

To keep the ideas concrete we will use an imaginary online bookshop, **Pinecone Books**, with an Application Load Balancer (ALB) in front of a web app, which talks to a Postgres database and downloads book metadata from the internet. (This is deliberately not the topology you will build in the lab.)

```text
VPC 10.20.0.0/16  (us-east-1)

            AZ us-east-1a                         AZ us-east-1b
   +-----------------------------+      +-----------------------------+
   | public-a   10.20.0.0/24     |      | public-b   10.20.1.0/24     |
   |   ALB node, NAT gateway     |      |   ALB node                  |
   +-----------------------------+      +-----------------------------+
   | app-a      10.20.10.0/24    |      | app-b      10.20.11.0/24    |
   |   web app instances         |      |   web app instances         |
   +-----------------------------+      +-----------------------------+
   | data-a     10.20.20.0/24    |      | data-b     10.20.21.0/24    |
   |   Postgres (primary)        |      |   Postgres (standby)        |
   +-----------------------------+      +-----------------------------+
          Internet Gateway (VPC-wide)  ---  attached to the VPC
```

Design choices to notice:
- Six subnets, two per tier, one per tier per AZ. **A subnet lives entirely in one AZ**, so spreading a tier over two subnets in two AZs is how you survive an AZ failure. (An ALB needs subnets in at least two AZs.)
- The numbering is a convention: `0.x` public, `10.x` app, `20.x` data. Room is left to add more subnets.
- Each `/24` has 251 usable addresses, which is plenty for this app. A tier that scales to hundreds of containers might need a `/22`.

## 3. Route tables: how a packet decides where to go

A **route table** is a list of rules, each "traffic to this destination CIDR goes to this target". Every subnet is associated with exactly one route table (the VPC's main route table if you do not choose another). The route table controls where traffic **leaving** the subnet can go.

Three facts explain nearly every routing puzzle:

1. **Every route table has a `local` route** for the VPC's own CIDR, created automatically. Any destination inside the VPC is delivered directly. That is why all subnets in a VPC can reach each other at the routing level by default (the firewalls decide whether they are allowed to).
2. **The most specific route wins** (longest prefix match). The AWS docs give the example that `10.10.2.15/32` has priority over `10.10.2.0/24`.
3. **No matching route means the packet is dropped.**

Here is Pinecone Books' routing, as three route tables:

```text
rt-public  (public-a, public-b)       rt-app  (app-a, app-b)            rt-data (data-a, data-b)
 10.20.0.0/16   local                  10.20.0.0/16   local               10.20.0.0/16   local
 0.0.0.0/0      igw-1                  0.0.0.0/0      nat-1
```

You can simulate the lookup in a few lines. The code below is a teaching model of longest-prefix matching, not AWS code:

```python
# tested locally
import ipaddress as ip

def lookup(table, dest):
    d = ip.ip_address(dest)
    hits = [(ip.ip_network(c), t) for c, t in table if d in ip.ip_network(c)]
    return max(hits, key=lambda h: h[0].prefixlen)[1] if hits else "NO ROUTE (dropped)"

public  = [("10.20.0.0/16", "local"), ("0.0.0.0/0", "igw-1")]
private = [("10.20.0.0/16", "local"), ("0.0.0.0/0", "nat-1")]
isolated= [("10.20.0.0/16", "local")]
for name, t in [("public", public), ("private", private), ("isolated", isolated)]:
    print(f"{name:9}", "10.20.20.5 ->", lookup(t, "10.20.20.5"), "| 93.184.216.34 ->", lookup(t, "93.184.216.34"))
```

```text
public    10.20.20.5 -> local | 93.184.216.34 -> igw-1
private   10.20.20.5 -> local | 93.184.216.34 -> nat-1
isolated  10.20.20.5 -> local | 93.184.216.34 -> NO ROUTE (dropped)
```

What to notice: `0.0.0.0/0` means "everything not matched by a more specific route", the **default route**. A packet for the database subnet always matches `10.20.0.0/16` (a /16 is more specific than /0), so internal traffic never goes via the NAT or internet gateway.

### 3.1 "Public" and "private" are defined by routes, not names
The AWS documentation is explicit: the subnet type is determined by how you configure routing. A **public subnet** has a route to an internet gateway. A **private subnet** has no direct route to an internet gateway (it may reach the internet through a NAT device). An **isolated subnet** has no routes to destinations outside the VPC.

So a subnet called `public-a` with a route table lacking `0.0.0.0/0 -> igw` is not public, and a subnet named `app-a` whose route table has `0.0.0.0/0 -> igw` **is** public. Names are labels for humans. When someone says "it's in the private subnet, so it's safe", ask: "which route table is it associated with, and what is in it?" The classic accident is creating a new subnet and forgetting to associate it with the right route table; it silently inherits the **main** route table.

### 3.2 Subnet routing is not the whole story
A route to an internet gateway is necessary, not sufficient. An IPv4 instance also needs a **public IPv4 address** (auto-assigned or an Elastic IP) for the internet gateway to translate its address. The AWS docs state that without a route to an IGW, instances in a private subnet cannot communicate with the internet "even if they have public IP addresses". And then the security groups and network ACLs must allow the traffic (section 5).

## 4. Internet gateway and NAT gateway

### 4.1 Internet gateway (IGW)
An **internet gateway** connects a VPC to the internet. It is horizontally scaled and highly available, you attach one to a VPC, and for IPv4 it performs one-to-one NAT between an instance's private address and its public address. According to the VPC documentation there is no charge for an internet gateway itself, but there are data transfer charges for traffic. It allows connections to be started in **both directions**: an instance in a public subnet with a public IP can be reached from the internet (if the firewalls allow).

### 4.2 NAT gateway
A **NAT gateway** (Network Address Translation) lets instances in a **private** subnet start connections to the internet (for patches, package downloads, third-party APIs) while preventing the internet from starting connections to them. A public NAT gateway:
- lives in a **public** subnet (a subnet whose route table sends `0.0.0.0/0` to the IGW),
- must be associated with an Elastic IP address,
- is used by adding `0.0.0.0/0 -> nat-...` to the **private** subnet's route table,
- translates the instance's private address to its own, and translates replies back; connections must be started from inside the VPC.

```text
 app-a instance 10.20.10.57
     |  dest 93.184.216.34 -> rt-app: 0.0.0.0/0 -> nat-1
     v
 NAT gateway in public-a  (rewrites source to its Elastic IP)
     |  rt-public: 0.0.0.0/0 -> igw-1
     v
 Internet Gateway  --->  the internet
 replies travel back the same way, translated back at each step
```

A **zonal** NAT gateway serves one AZ, so a design that must survive an AZ failure normally has one per AZ and routes each private subnet to the NAT in its own AZ. The AWS docs also describe **regional NAT gateways**, which expand across AZs automatically and do not need a public subnet. I only read the docs' description; check the current pricing and feature details before choosing one.

### 4.3 Cost warning: NAT gateways bill by the hour and by the gigabyte
**A NAT gateway costs money for every hour it exists, whether or not any traffic flows, plus a charge for every gigabyte processed.** The Amazon VPC pricing page example I read used US East (Ohio) rates of $0.045 per hour and $0.045 per GB processed. Rates vary by region and change over time; look at the pricing page rather than trusting this chapter. At that example rate one gateway left running costs roughly 0.045 x 730 h = about $33 per month for the hourly charge alone, and processing 100 GB adds 100 x 0.045 = $4.50. Two AZs means two gateways. Also, the pricing page lists $0.005 per hour for each in-use **public IPv4 address** (idle ones are charged at the same rate), and a public NAT gateway holds an Elastic IP.

Habits:
- Create the NAT gateway **last**, use it, and delete it the same session. (Your course sandbox may deny NAT gateways except in lab windows.)
- Set a billing alarm (Week 1) and tag everything you create so you can find it later.
- Reduce NAT traffic where you can: a **gateway endpoint** to S3 (section 6) keeps S3 traffic off the NAT.
- A forgotten NAT gateway is one of the most common surprise bills for newcomers.

### 4.4 Quick comparison

| | Internet gateway | NAT gateway |
|---|---|---|
| Direction | Both ways | Outbound-started only |
| Lives in | Attached to the VPC | A subnet (public subnet for a public NAT) |
| Used by | Public subnets (route `0.0.0.0/0 -> igw`) | Private subnets (route `0.0.0.0/0 -> nat`) |
| Instance needs public IP? | Yes (IPv4) | No |
| Cost | No hourly charge; data transfer applies | Hourly charge plus per-GB processing |

## 5. Security groups and network ACLs: two firewalls, different rules

Routes decide **where** a packet could go. Firewalls decide **whether** it is allowed. AWS gives you two.

### 5.1 Security groups (SG)
A **security group** is attached to a resource's **network interface** (an EC2 instance, a load balancer, a database). From the AWS documentation:
- Security groups are **stateful**: if you send a request from an instance, the response is allowed in regardless of the inbound rules, and responses to allowed inbound traffic may leave regardless of outbound rules.
- There are **allow rules only**. Traffic is permitted only if some rule allows it; nothing else is.
- A rule's source or destination can be an IP range **or another security group**. That is powerful: "allow port 5432 from members of `sg-app`" keeps working as instances come and go.
- You can attach several security groups to one resource, and the rules are combined (a union of allows).
- A VPC's default security group allows inbound traffic from other members of the same group and all outbound traffic. Create dedicated groups instead of using the default.
- There is no extra charge for security groups.

Pinecone Books' security groups, using group references instead of IP addresses:

```text
sg-alb :  inbound  TCP 443   from 0.0.0.0/0          (the one deliberately public rule)
          outbound TCP 8080  to   sg-app
sg-app :  inbound  TCP 8080  from sg-alb
          outbound TCP 5432  to   sg-db
          outbound TCP 443   to   0.0.0.0/0          (via NAT: metadata downloads)
sg-db  :  inbound  TCP 5432  from sg-app             (nothing else)
```

Notice that the database accepts connections **only** from the app tier, not from a CIDR block. Anyone who launches a new instance in the same subnet but a different group cannot connect. Restricting outbound rules is optional hardening (AWS creates groups with permissive outbound by default, **[Unverified for newly created non-default groups]**); the table above is the tight version. Remember that stateful means you do not need to add a rule for replies.

### 5.2 Network ACLs (NACL)
A **network ACL** is attached to a **subnet** and filters traffic entering and leaving it. From the documentation:
- NACLs are **stateless**: allowing a request in does not automatically allow the response out. You need rules for both directions.
- Rules are **numbered** (1 to 32766) and evaluated from the lowest number up; the first match is applied and evaluation stops. Rules can **allow or deny**.
- Every NACL ends with an unmodifiable rule `*` that denies anything not matched.
- The **default** NACL of a VPC allows all inbound and outbound traffic; a **custom** NACL you create starts by denying everything (until you add rules). Every subnet is associated with exactly one NACL.
- Rules apply when traffic **enters or leaves the subnet**, not for traffic between two instances inside the same subnet.
- No extra charge.

Statelessness is why **ephemeral ports** matter. When a client connects to port 443, the reply goes back to a high-numbered temporary port chosen by the client. The AWS docs list typical ranges: many Linux kernels use 32768-61000, Windows Server 2008 and later 49152-65535, requests through Elastic Load Balancing, NAT gateways and Lambda use 1024-65535. A NACL protecting a web subnet therefore needs an outbound rule allowing the ephemeral range back to clients, and an inbound rule for ephemeral ports to receive replies to connections the subnet started:

```text
Custom NACL on app-a (illustrative)
INBOUND                                              OUTBOUND
#    proto/port        source        action          #    proto/port        dest          action
100  TCP 8080          10.20.0.0/16  ALLOW           100  TCP 5432          10.20.20.0/22  ALLOW  (to data)
110  TCP 1024-65535    0.0.0.0/0     ALLOW (replies) 110  TCP 443           0.0.0.0/0     ALLOW
*    all               all           DENY            120  TCP 1024-65535    10.20.0.0/16  ALLOW (replies to ALB)
                                                     *    all               all           DENY
```

(The `10.20.20.0/22` covers `10.20.20.0` to `10.20.23.255`, which includes both data subnets.)

### 5.3 Which should you use?

| | Security group | Network ACL |
|---|---|---|
| Attached to | Network interface (instance, LB, DB) | Subnet |
| State | Stateful | Stateless |
| Rule types | Allow only | Allow and deny, numbered |
| Evaluation | All rules together | Lowest number first, stop at first match |
| Default (new, custom) | No inbound allowed | Denies all until rules added |
| Typical use | The main control, per tier | An extra layer; explicit denies; broad guardrails |

In most designs security groups carry the load and the NACL is left at its default or used for coarse blocks. The AWS docs say that "in most cases, security groups can meet your needs", and that NACLs add a layer. A rule of thumb for debugging: if a connection **works one way only** or only works for some clients, suspect a stateless NACL missing a return-path rule.

**Least privilege for rules.** Open the smallest port range to the smallest source. `0.0.0.0/0` on port 22 or 3389 lets the whole internet try to log in. A public load balancer legitimately needs `0.0.0.0/0` on 443; almost nothing else does. The AWS docs advise authorising only specific IP ranges for SSH and RDP.

## 6. VPC endpoints (concept level)

Your app in a private subnet needs to read an S3 bucket. Through the NAT gateway it works, but every byte pays the NAT per-GB charge and travels via the public internet path. A **VPC endpoint** gives private access to an AWS service from inside your VPC. Two families matter:

- **Gateway endpoints** support Amazon S3 and Amazon DynamoDB. You add one to a route table; AWS adds a route whose destination is the service's managed prefix list and whose target is the endpoint. They do not use AWS PrivateLink. According to the VPC pricing page there are no data processing or hourly charges for gateway endpoints.
- **Interface endpoints** (AWS PrivateLink) put a network interface with a private IP address in your subnet, and DNS directs the service name to it. They cover many more services. They have their own security groups and policies. **[Unverified]** I did not confirm interface endpoint prices; check the pricing page, because they are billed (I believe hourly plus data) unlike gateway endpoints.

An **endpoint policy** is an IAM resource policy on the endpoint; by default it allows all actions by all principals over the endpoint, so for sensitive data you restrict it.

Routing detail: because the endpoint's route is more specific than `0.0.0.0/0`, traffic to S3 goes to the endpoint, not the NAT. (In the sketch below the CIDR is a placeholder; real gateway endpoints use a prefix list.)

```text
rt-app with an S3 gateway endpoint (illustrative)
 10.20.0.0/16        local
 pl-xxxxxxxx (S3)    vpce-0123...      <- more specific than the default route for S3 addresses
 0.0.0.0/0           nat-1
```

## 7. Reachability Analyzer: proving what is allowed (and what it cannot prove)

**Reachability Analyzer** is a configuration analysis tool. You define a **path** (a source, a destination, a protocol and optionally a port), start an **analysis**, and it tells you whether the destination is reachable. If it is, it gives hop-by-hop details. If not, it names the blocking component, such as a security group, network ACL, route table or load balancer.

### 7.1 How it works, and what that means
The AWS documentation says Reachability Analyzer "analyzes the path between a source and destination by building a model of the network configuration" and "does not send packets or analyze the data plane". That one sentence defines its power and its limit:

**What it can establish** (given correct modelling): that your **configuration** permits or blocks a path, and exactly which component blocks it. It is repeatable and does not disturb running systems. A "not reachable" result with an explanation code is very informative.

**What it cannot establish:**
- That the application is actually **listening**, healthy and answering. It does not consider the health of registered load balancer targets. A path can be "reachable" while the service is crashed.
- DNS resolution, TLS certificates, host firewalls inside the operating system (iptables, Windows Firewall), or anything above the network configuration.
- IPv6: it supports only resources with an IPv4 address (if a resource has both, only IPv4 is analysed).
- Anything outside its supported resource types and regions; source and destination must be in the same Region and in the same VPC or VPCs connected by peering or a transit gateway.
- Real-world latency or packet loss. It is a static model, not a measurement.

In practice: use it to **prove intent** ("the app tier can reach the DB on 5432") and to **find the blocker** quickly. Use `curl`, `nc`, and logs to prove the running system actually answers.

### 7.2 Cost and housekeeping
The documentation says you are charged per analysis run between a source and destination. The VPC pricing page I read listed **$0.10 per analysis**. That is cheap but not free; running hundreds of analyses in a loop adds up, so do not automate it carelessly. Analyses are deleted automatically 120 days after creation; you can delete a path only after deleting its analyses.

### 7.3 Defining and reading a path
The console wizard and the CLI do the same thing. CLI shape from the docs (`illustrative`, needs an AWS account):

```text
aws ec2 create-network-insights-path --source <igw-or-eni-or-instance-id> --destination <instance-or-eni-id> \
    --protocol TCP --filter-at-source file://source-filter.json
   (source-filter.json contains  {"DestinationPortRange": {"FromPort": 443, "ToPort": 443}} )
aws ec2 start-network-insights-analysis --network-insights-path-id nip-0abc...
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids nia-0abc...
```

Sources and destinations can be, among others, EC2 instances, internet gateways, network interfaces, transit gateways, VPC endpoints and peering connections; IP addresses are allowed as destinations. Load balancers and NAT gateways appear as **intermediate components** (you can require or exclude them), not as endpoints.

In the result, look at these fields:

| Field | Meaning |
|---|---|
| `Status` | `running` or `succeeded` (the analysis finished; this is not the same as "reachable") |
| `NetworkPathFound` | `true` = reachable, `false` = blocked |
| `ForwardPathComponents` / `ReturnPathComponents` | The hops, in order, on the way there and back |
| `Explanations[].ExplanationCode` | When blocked, the reason (below) |

Some explanation codes you will meet (from the AWS explanation-code reference):

| Code | Plain meaning |
|---|---|
| `NO_ROUTE_TO_DESTINATION` | The route table has no applicable route to the destination |
| `ENI_SG_RULES_MISMATCH` | The security group has no rule that allows this traffic |
| `SUBNET_ACL_RESTRICTION` | The subnet's network ACL does not admit the traffic (inbound or outbound) |
| `MORE_SPECIFIC_ROUTE` | A route exists but a more specific route takes the traffic elsewhere |
| `IGW_PRIVATE_IP_ASSOCIATION_FOR_INGRESS` | The internet gateway rejects inbound traffic whose destination is not a public IP of an interface in the VPC |
| `ELBV2_LISTENER_PORT_RESTRICTION` | The load balancer listener does not accept that destination port |

A trimmed, **illustrative** result for a blocked path (structure based on the docs' example, values invented):

```json
{
  "NetworkPathFound": false,
  "ForwardPathComponents": [ {"SequenceNumber": 1, "Component": {"Id": "i-0aaa..."}} ],
  "Explanations": [
    { "Direction": "ingress",
      "ExplanationCode": "ENI_SG_RULES_MISMATCH",
      "PacketField": "destination-port", "Port": 5432, "Protocol": "tcp" }
  ]
}
```

How to read it: the packet got as far as the destination's network interface, then no security-group rule matched TCP 5432. The fix is a rule (and only that rule), then **re-analyse the same path** to confirm.

Give yourself a vocabulary: **route problem** (`NO_ROUTE...`, `MORE_SPECIFIC_ROUTE`), **firewall problem** (`..._SG_...`, `..._ACL_...`), **gateway problem** (`IGW_...`, `NGW_...`), **load-balancer problem** (`ELB...`). Sorting an explanation into one of those four buckets is half the diagnosis.

### 7.4 Testing both "allowed" and "denied"
A good set of checks tests that the things you meant to forbid are forbidden. For Pinecone Books:

| # | Source -> destination | Port | Expected | Why |
|---|---|---|---|---|
| P1 | Internet gateway -> ALB network interface | TCP 443 | Reachable | `sg-alb` allows 443 from anywhere; public subnet routes via IGW |
| P2 | Internet gateway -> app instance | TCP 8080 | Not reachable | App is in a private subnet with a private address; `sg-app` only allows `sg-alb` |
| P3 | App instance -> DB instance | TCP 5432 | Reachable | `local` route; `sg-db` allows `sg-app` |
| P4 | App instance -> DB instance | TCP 22 | Not reachable | No SG rule for 22 |
| P5 | DB instance -> internet-side IP | TCP 443 | Not reachable | `rt-data` has no default route |

Notice that the "denied" rows are as valuable as the "allowed" ones: they prove your isolation, which is what a security review will ask about.

## 8. Putting it together: tracing one request

A customer opens `https://shop.example.com`. Follow the packet and name every object that must say "yes":

1. DNS (Week 2, W02-T10; not covered here) returns the ALB's public IP addresses.
2. The internet gateway forwards the packet to the ALB's network interface in `public-a` (the subnet has a route `0.0.0.0/0 -> igw`; the ALB has a public address).
3. The NACL on `public-a` (default: allow all) admits it. `sg-alb` allows TCP 443 from `0.0.0.0/0`.
4. The ALB opens a **new** connection to an app instance on 8080. Local route delivers it. `sg-app` allows 8080 from `sg-alb`. (The ALB-to-app connection is a separate flow with its own source address.)
5. The app asks Postgres on 5432: local route again; `sg-db` allows `sg-app`.
6. The response retraces the path. Security groups are stateful, so no return rules are needed. A custom NACL would need ephemeral-port rules.
7. If the app downloads metadata from the internet, it uses `rt-app`'s default route to the NAT gateway in `public-a`, which uses the IGW. The database subnet cannot do this at all.

If any step fails, the question is always the same: **route, firewall, gateway, or something Reachability Analyzer cannot see (the application, DNS, host firewall)?**

## 9. Teardown and clean-up (every AWS exercise ends here)
For the Pinecone Books-style build, delete in this order, because AWS refuses to delete things that are still referenced (illustrative):
1. Instances, the load balancer and any databases (they hold network interfaces in the subnets).
2. NAT gateway, then **release its Elastic IP** (an unattached Elastic IP is still billed under the public IPv4 charge).
3. VPC endpoints.
4. Route table associations and custom route tables; custom NACLs (re-associate subnets to default first).
5. Security groups.
6. Subnets, then detach and delete the internet gateway.
7. The VPC.
8. Reachability Analyzer analyses and paths you created (optional; they expire after 120 days).
Afterwards check the Billing page and look for anything with a running meter, especially NAT gateways, load balancers, public IPv4 addresses and databases.

## Common mistakes and how to avoid them
- **Trusting a subnet's name.** Check the route table associated with it and whether it has a route to an IGW.
- **Forgetting the route table association.** A new subnet silently uses the main route table.
- **Putting the NAT gateway in a private subnet.** A public NAT gateway must sit in a public subnet.
- **Expecting a NAT gateway to allow inbound connections.** It only forwards connections started from inside.
- **Leaving a NAT gateway or Elastic IP running overnight.** Hourly charges accrue with zero traffic.
- **Opening `0.0.0.0/0` "just to test".** Temporary rules become permanent. Use your own IP or a security-group reference.
- **Using IP ranges where a security-group reference would do.** IPs change; group references do not.
- **Forgetting stateless return rules in NACLs.** Add the ephemeral port range for replies, in both directions where needed.
- **Over-trusting Reachability Analyzer.** "Reachable" means the configuration allows it, not that anything is listening.
- **Overlapping CIDR blocks** between VPCs or with the customer's network.

## Try it yourself
1. **CIDR math.** How many usable addresses does a `/26` subnet give in AWS, and what are its first and last reserved addresses if it is `10.30.4.64/26`? A good answer: 64 total minus 5 reserved is 59 usable. Reserved: `10.30.4.64` (network), `.65` (router), `.66` (DNS), `.67` (future), and `10.30.4.127` (the last address). Check with Python `ipaddress`.
2. **Split a /20.** Carve `10.40.0.0/20` into four equal subnets that do not overlap. A good answer: four `/22` blocks: `10.40.0.0/22`, `10.40.4.0/22`, `10.40.8.0/22`, `10.40.12.0/22`. Verify with `ip_network(...).subnets(new_prefix=22)`.
3. **Longest prefix.** A route table has `10.0.0.0/16 local`, `172.31.0.0/16 pcx-1` (a peering connection) and `0.0.0.0/0 igw`. Which target for packets to `10.0.4.4`, `172.31.9.20` and `8.8.8.8`? A good answer: `local`, `pcx-1`, `igw`. The second packet matches both the peering route and the default route, and the /16 is more specific than /0, so the peering route wins (the same pattern as the AWS route-priority page). Check your reasoning by adapting the `lookup` function from section 3.
4. **Public or private?** Subnet `app-c` has a route table with `10.20.0.0/16 local` and `0.0.0.0/0 igw-1`. Instances have only private addresses. Is the subnet public? Can the instances reach the internet? A good answer: it is a public subnet by definition (route to an IGW), but IPv4 instances without a public address cannot use the IGW, so they still cannot reach the internet; add a public address or move them behind a NAT.
5. **Design the rules.** Write the security-group rules for a three-tier app: public ALB on 443, app on 3000, Postgres on 5432. A good answer uses group references: ALB inbound 443 from `0.0.0.0/0`; app inbound 3000 from `sg-alb`; DB inbound 5432 from `sg-app`; no other inbound rules.
6. **Stateless trap.** A custom NACL on a subnet allows inbound TCP 443 and outbound TCP 443 only. Users report the site hangs. Why? A good answer: replies go out to the client's ephemeral port (e.g. 32768-65535), which the outbound rule does not allow, so the NACL (stateless) drops them. Add an outbound ephemeral-range rule.

## Self-check
1. What does `10.20.10.0/24` contain, and how many addresses can you use in AWS?
2. What makes a subnet public?
3. How does a NAT gateway differ from an internet gateway in who can start connections?
4. Why does a NAT gateway need a public subnet and an Elastic IP?
5. Name three differences between security groups and network ACLs.
6. Why does a gateway endpoint to S3 reduce cost compared with sending S3 traffic through a NAT gateway?
7. What does Reachability Analyzer analyse, and name two things it cannot tell you.
8. A path analysis returns `NO_ROUTE_TO_DESTINATION`. Which kind of fix do you look for?

<details>
<summary>Answers</summary>

1. 256 addresses, `10.20.10.0` to `10.20.10.255`. Five are reserved (first four and last), leaving 251.
2. A route in the subnet's route table to an internet gateway. Names do not matter.
3. An internet gateway allows connections started from either side (given a public address and open firewalls). A NAT gateway only forwards connections started from inside the VPC.
4. A public NAT gateway must reach the internet through the IGW, so it sits in a subnet whose route table points to the IGW, and the IGW needs a public address to translate to, which is the Elastic IP.
5. Any three of: attachment point (interface vs subnet); stateful vs stateless; allow-only vs allow and deny; all rules evaluated vs ordered first match; SGs can reference other SGs.
6. NAT gateways charge per GB processed (and per hour); a gateway endpoint has no hourly or data processing charge according to the VPC pricing page, and S3 traffic follows the endpoint route instead.
7. It models the configuration (routes, security groups, NACLs, gateways, load balancers) and does not send packets. It cannot tell you whether the application is listening or healthy, or about DNS, TLS, host firewalls, IPv6 or real latency.
8. A routing fix: add or correct a route (or the subnet's route table association) for the destination.

</details>

## Glossary
- **VPC**: a logically isolated virtual network in an AWS Region.
- **CIDR block**: an address range written as address/prefix, e.g. `10.20.0.0/16`.
- **Subnet**: a slice of the VPC's range, in exactly one AZ.
- **Route table**: rules mapping destination CIDRs to targets.
- **Local route**: the built-in route for the VPC's own CIDR.
- **Default route**: `0.0.0.0/0`, the catch-all.
- **Internet gateway (IGW)**: two-way connection between the VPC and the internet.
- **NAT gateway**: outbound-only address translation for private subnets.
- **Elastic IP**: a static public IPv4 address you allocate.
- **Security group**: stateful, allow-only firewall on a network interface.
- **Network ACL**: stateless, ordered allow/deny firewall on a subnet.
- **Ephemeral port**: a temporary high port a client uses for its side of a connection.
- **VPC endpoint**: private access from a VPC to an AWS service (gateway or interface type).
- **Reachability Analyzer**: a static configuration analyser for network paths.
- **Isolated subnet**: a subnet with no routes outside the VPC.

## Further reading
All opened while writing this chapter.
- Subnets for your VPC: https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html (subnet types defined by routing).
- Subnet CIDR blocks: https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html (the five reserved addresses).
- VPC CIDR blocks: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html (sizes and ranges to avoid).
- Route priority: https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html (longest prefix match, with examples).
- Internet gateways: https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html
- NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html and regional NAT gateways: https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
- Security groups: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html and default security groups: https://docs.aws.amazon.com/vpc/latest/userguide/default-security-group.html
- Network ACLs: https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html and custom NACLs with ephemeral ports: https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html
- AWS PrivateLink concepts (VPC endpoint types): https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html
- Reachability Analyzer overview: https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html ; how it works and its considerations: https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html ; CLI: https://docs.aws.amazon.com/vpc/latest/reachability/getting-started-cli.html ; explanation codes: https://docs.aws.amazon.com/vpc/latest/reachability/explanation-codes.html
- Amazon VPC pricing (always check current rates): https://aws.amazon.com/vpc/pricing/

## How this connects to your lab
In `W2-L2` (VPC by hand, 2.5 h) you build a VPC with public and private subnets, an internet gateway, a NAT gateway and security groups, then use Reachability Analyzer to confirm four given paths (two allowed, two denied). The lab also asks that a private instance reaches the internet only through the NAT gateway, and that no security group is open to `0.0.0.0/0` except port 443 on the ALB. This chapter gave you the vocabulary (route, firewall, gateway) and the reading skills; the lab asks you to build, to predict each path's result **before** you run the analysis, and to fix whatever blocks a path that should be open. Remember the cost habits: create the NAT gateway last, and tear everything down at the end of the session.
