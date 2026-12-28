# M4 — Networking in the Cloud

**Part I · Theory** · ~3 hours
[← M3](m03-data-state-and-consistency.md) · [Part I overview](README.md) · [M5 →](m05-identity-security-and-trust.md)

> **Core question:** How does a packet move through cloud networks, which controls and costs apply at each hop, and what fails when one hop changes?

**You will learn to:**
- Explain how virtual networks, subnets, routes, gateways, and firewalls combine into a path.
- Distinguish stateful security groups from stateless network ACLs and diagnose common reachability failures.
- Choose between L4 and L7 load balancing, TLS termination modes, DNS failover, and anycast.
- Design private access to managed services and connect VPCs, on-premises networks, and regions without overlapping address space.
- Predict where network performance and cost come from, especially NAT, cross-zone, and egress traffic.

---

## 1. The minimum networking refresher

You do not need to be a network engineer, but you need the layers that cloud controls act on.

| Layer | What it does | Cloud controls that act here |
|---|---|---|
| L3 — IP | Best-effort packet delivery between IP addresses; CIDR defines address ranges | VPC/subnets, route tables, gateways, NAT, security groups, NACLs, peering, firewalls |
| L4 — TCP/UDP | TCP gives ordered, reliable byte streams with ports and connection state; UDP is connectionless | L4 load balancers, security groups, network policies, port rules |
| L7 — HTTP/TLS/etc. | Application semantics: methods, paths, headers, hostnames, certificates | L7 load balancers, API gateways, reverse proxies, CDNs, WAF, service mesh |

Useful facts:

- **CIDR:** `10.40.0.0/16` means the first 16 bits are fixed; `2^(32−16) = 65,536` addresses. `/24` = 256 addresses, `/22` = 1,024, `/20` = 4,096. Private ranges commonly used: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Ports and connections:** clients use ephemeral source ports; servers listen on well-known ports (443, 5432, 6379...). A stateful firewall must allow return traffic; a stateless one must be told to allow it explicitly.
- **NAT (Network Address Translation):** rewrites source addresses so many private clients can share a public address outbound. Inbound connections cannot normally be initiated through NAT.
- **DNS:** resolves names to IP addresses. Caching respects TTLs, but resolvers and clients may cache longer or reuse connections (more below).
- **TLS:** encrypts and authenticates the connection, usually on top of TCP (or over QUIC/UDP in TLS 1.3 deployments). It does **not** by itself decide whether the caller may perform an action — that is authorization (Module 5).

**Latency is cumulative:** DNS lookup (if uncached) + TCP handshake (1 RTT) + TLS handshake (1–2 RTT) + request/response RTT(s) + application time. Long-lived connections (keep-alive, connection pools) amortize setup. This is why "the network is slow" often means "we open a new TLS connection per request" or "the database is in another region".

---

## 2. Virtual networks: building an isolated L3 domain

A **virtual private cloud / virtual network** is a logically isolated L3 network that you address and route. Inside it:

- **Subnets** partition the CIDR and are usually tied to one availability zone. They are not inherently "public" or "private"; their behavior comes from **route tables** and gateways.
- **Route tables** map destination prefixes to next hops (local VPC, internet gateway, NAT gateway, peering, transit hub, VPN...). The most specific matching route wins. A missing or blackholed route is a silent reachability failure.
- **Internet gateway (IGW):** allows bidirectional internet routing for resources with public addresses and a route to the IGW. It does not by itself make a subnet safe or unsafe.
- **NAT gateway:** lets private-subnet resources initiate outbound internet connections without inbound reachability. It is stateful, usually HA within its AZ, billed per hour and per GB processed, and must sit in a public subnet with an Elastic IP-like address. If the AZ hosting it fails and you only have one, egress fails in other AZs too.
- **Egress-only gateway** (for IPv6): outbound-only internet access; IPv6 removes the scarcity need for NAT, though filtering still matters.
- **Security groups:** stateful, allow-only virtual firewalls attached to network interfaces (and therefore to instances/containers). Return traffic for an allowed initiated connection is automatically permitted. Default is deny inbound; egress defaults vary, so verify.
- **Network ACLs:** stateless, ordered allow/deny rules at the subnet boundary. Because they are stateless, you must allow both request traffic and return traffic (ephemeral ports) in the right directions.
- **VPC endpoints / PrivateLink-style services:** private connectivity to provider services or third-party services without routing through the internet or NAT.

### A packet walk

```text
Browser
  │ HTTPS (TCP 443)
  ▼
DNS (which IP?) ──► global edge / CDN / WAF (optional; anycast, TLS termination)
  │
  ▼
Public ingress subnet ──► L7 load balancer (public IP, certificate, health checks)
  │  private IP, HTTP/HTTPS
  ▼
Private app subnet ──► security group + NACL + route table ──► app instances/containers
  │  TCP 5432 to DB endpoint
  ▼
Private data subnet ──► database (no route to internet); SG allows only app security group
  │
  └─ outbound to provider API (e.g., object storage):
       private endpoint (preferred) OR NAT gateway + internet gateway
```

At every hop, ask:

1. **Is there a route** for the source and return path? (Route tables are often asymmetric by mistake.)
2. **Does the firewall allow both directions?** Security group stateful; NACL stateless.
3. **Is the destination reachable by address and port**, and does DNS resolve to the intended address (and family — IPv4 vs IPv6)?
4. **Is the target healthy** according to the load balancer health check?
5. **Is TLS valid** for the name being used, and is the client trusting the right CA chain?

### IP planning is architecture

Address space is a long-lived constraint; renumbering is painful.

- **Never overlap** with on-premises ranges you may later connect, with other VPCs you may peer, or with acquisitions/partners. Overlap blocks peering and private connectivity.
- Plan for **growth and AZ symmetry**: allocate a summarizable block per AZ, then subnets inside it.
- **IP consumption is more than VMs:** load balancers, NAT gateways, managed endpoints, and especially pods/containers that get an IP each all consume addresses. Serverless containers and managed services can hide this, but do not assume.
- Providers reserve several addresses per subnet (network, broadcast, gateway, DNS, future use). Usable addresses are fewer than the CIDR math suggests; verify the provider's exact reservation.
- Prefer IPv6/dual-stack where supported to avoid long-term address exhaustion, and apply the same firewall and logging discipline.

---

## 3. Load balancing, edge, and TLS

### L4 vs L7 load balancing

| Property | L4 (TCP/UDP) | L7 (HTTP/HTTPS, gRPC) |
|---|---|---|
| Routing decision based on | IP + port / connection tuple | Host, path, headers, method, cookies |
| TLS | Passthrough, or terminate at LB and forward TCP | Terminate/re-encrypt, SNI routing, HTTP-aware features |
| Features | High throughput, low overhead, preserves client IP with proxy protocol | Path/host routing, redirects, header rewriting, retries, sticky sessions, WAF integration |
| Client IP visibility | Often requires proxy protocol or preserves source | `X-Forwarded-For`-style headers (trust only from your LB) |
| Failure isolation | Cannot tell which backend has an app error | Health checks can be HTTP-aware; can retry idempotent requests |
| Best fit | Databases, arbitrary TCP/TLS, extreme throughput | Web APIs, HTTP microservices, canary routing |

Both spread traffic across healthy targets. Key behaviors to configure and understand:

- **Health checks:** shallow TCP checks can mark a broken app "healthy"; deep checks can mark healthy apps unhealthy under load or become expensive. Separate liveness from readiness.
- **Connection draining / deregistration delay:** during scale-in or deploy, the LB stops sending new requests but existing connections continue until the drain timeout. The target should fail readiness before shutdown, and the app should keep serving until connections finish.
- **Idle timeout and keep-alive:** a too-short LB idle timeout races the client/server keep-alive and produces sporadic 5xx/connection resets. Align timeouts across client, LB, and server.
- **Sticky sessions:** useful for legacy stateful apps, but they fight even load distribution and break on scale-in. Prefer externalized session state.
- **Cross-zone load balancing:** distributing across all healthy targets in all AZs improves balance and resilience but can add cross-AZ data charges. Verify the LB's behavior and cost model.
- **Timeouts and retries:** an L7 proxy may retry failed requests. Retrying non-idempotent POSTs duplicates effects; retries multiply load during overload ("retry storms"). Configure retry budgets and idempotency (Module 6).

**Reverse proxy vs load balancer vs API gateway vs service mesh vs ingress:** these overlap. A reverse proxy is an L7 forwarding component; a load balancer distributes connections/requests; an API gateway adds API management (auth, keys, quotas, transformations); an ingress controller programs L7 routing in Kubernetes; a service mesh provides service-to-service identity, routing, and telemetry via proxies or eBPF. Pick by required function and operational cost, not the label.

### TLS in the path

Common architectures:

```text
A) Terminate at edge/LB, then re-encrypt to app:
   Client ──TLS──► LB ──TLS──► App ──TLS──► DB
   LB sees plaintext; app gets a second cert to verify the LB.

B) Terminate at LB, plaintext inside private network:
   Client ──TLS──► LB ──HTTP──► App ──TLS──► DB
   Simpler, but any network position that can observe the link sees data.

C) Passthrough (L4):
   Client ──TLS──────────────────► App
   LB cannot route by path or inspect; app owns certificates and handshake.
```

Certificates authenticate the **server name** (SNI + certificate validity). For service-to-service authentication, **mTLS** has both sides present certificates, often short-lived and rotated by the platform. TLS is a channel security control; authorization still needs identity and policy.

### DNS and global traffic

- **DNS record types:** `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `MX`, `TXT` (verification, SPF), plus provider-specific alias/health-checked records.
- **Resolution path:** client → recursive resolver → root → TLD → authoritative nameserver. Resolvers cache answers for the TTL; negative answers can also be cached.
- **DNS failover is not instantaneous.** TTL caching, resolver behavior, and long-lived connections mean clients may keep using the old endpoint after a DNS change. Some clients ignore TTL; some HTTP libraries reuse pools.
- **Anycast** advertises the same IP prefix from many edge locations via BGP; the network routes each client to a nearby healthy site and can withdraw a failed site. It is the basis of CDN/edge and global load-balancer frontends. It is not a magic active-active database — it routes packets, not application state.
- **Private DNS** (split-horizon) resolves internal names to private IPs inside VPCs and different answers outside. Misconfigured private DNS is a classic reason a private endpoint "doesn't work" even though the route exists.

### CDNs and edge caching

A CDN caches responses at edge locations close to users. Benefits: lower latency, offloaded origin, resilience to traffic spikes and some attacks.

- **Cache key:** scheme + host + path + selected query params + `Vary` headers. Cookies and `Authorization` usually bypass or fragment cache; decide intentionally.
- **TTL and freshness:** `Cache-Control`, `ETag`, `stale-while-revalidate`. Long TTLs cut origin load but delay updates; versioned asset URLs give both long TTLs and instant updates.
- **Invalidation:** explicit purge is slow/limited/expensive and should be the exception. Design immutable, content-hashed assets.
- **Origin protection:** origin shield/request collapsing reduce stampedes; don't expose the origin publicly if the CDN is supposed to be the only ingress.
- **Personalized/authenticated content** must not be cached across users. This is an authorization failure, not just a caching bug.
- **WAF/DDoS** at the edge filters common attacks and absorbs volumetric traffic, but cannot fix application logic bugs.

---

## 4. Private connectivity and hybrid topology

| Mechanism | What it connects | Traffic path | Key trade-off |
|---|---|---|---|
| **Private endpoint / PrivateLink-style** | Your VPC to a specific provider/partner service | Private IP in your VPC → provider's service | Per-endpoint/per-GB cost; service-specific; avoids NAT and public exposure |
| **VPC peering** | Two VPCs | Direct route, non-transitive (A↔B, B↔C does not give A↔C) | Simple for a few VPCs; meshes become unmanageable; CIDR overlaps block it |
| **Transit hub / hub-and-spoke** | Many VPCs, on-prem, shared services | Hub routes/inspects/connects spokes | Central control and segmentation; hub is a critical dependency and data-transfer cost center |
| **Site-to-site VPN** | On-prem or another cloud to VPC | IPsec over the public internet | Cheap and quick; depends on internet paths; throughput/tunnel limits |
| **Dedicated private line** | On-prem to provider edge | Private physical circuit into provider network | Predictable latency/bandwidth; expensive, slow to provision |
| **Cloud interconnect between regions/providers** | VPCs across regions or providers | Provider backbone | Lower latency than internet; cross-region data charges; more moving parts |

**Hub-and-spoke with shared services** is a common landing-zone pattern: egress, DNS, logging, identity, and inspection live in shared VPCs; application VPCs connect through a transit hub. It centralizes control and costs, adds hops, and raises the question "who can route to whom?" — your segmentation policy must be expressed in routes and firewalls, not just drawn on a slide.

**Onion of trust boundaries:** public edge → ingress VPC → application VPC → data VPC → management/identity account. Every connection between them is a policy decision.

---

## 5. Network security and operations

**Design defaults:**

- No route from private data subnets to the internet. Egress through a controlled path (private endpoint, proxy, NAT with filtering).
- Ingress only through the LB/API gateway/CDN; no public IPs on app or database instances unless there is a specific, justified reason.
- Security groups reference other security groups (for example, "DB accepts 5432 only from the app security group"), not broad CIDRs like `0.0.0.0/0`.
- Administrative access through identity-aware proxies, bastion hosts, or VPN — not open SSH/RDP to the world. Prefer no SSH at all with managed runtimes.
- Separate subnets/security groups per tier and environment; default-deny network policies in container platforms.
- Restrict egress too: data exfiltration and supply-chain callbacks often need outbound access; allowlist destinations where practical.
- Log network flows, DNS queries, load-balancer access logs, and WAF events. Ship them centrally with retention and access controls.

**Troubleshooting ladder** (use these concepts with any provider's tools):

1. **Name resolution:** `dig`/`nslookup` — what IP/family does the client resolve? Private or public zone?
2. **Route:** does the client subnet's route table have a path to the destination prefix, and does the destination subnet have a return route?
3. **Firewall:** security group rule present on the target interface? NACL both directions including ephemeral ports? Egress allowed from source?
4. **Listener/process:** is the app bound to the right interface and port? Is the OS firewall allowing it?
5. **Health:** is the target registered and passing health checks? Is the LB listener forwarding to the right target group?
6. **TLS:** `openssl s_client` — correct cert chain, name, expiry, protocol version, client auth requirements?
7. **Path MTU / packet loss:** `ping`, `traceroute`/`mtr`, `tcpdump` — asymmetric routing, drops, fragmentation, MTU black holes (common with overlays/VPNs).
8. **Dependencies:** DNS latency, connection pool exhaustion, upstream timeouts.

This ladder is deliberately ordered from cheap and local to expensive and deep. Most "network outages" are DNS, a missing route, or an asymmetric security-group/NACL rule.

---

## 6. Performance and cost live here

Network cost is a first-class architecture input, not a billing detail:

- **Internet egress** (data leaving the provider toward users) is commonly charged per GB; ingress is often free. Serving large files directly from compute is usually more expensive than using object storage + CDN.
- **Cross-zone traffic** between AZs is often billed in one or both directions. Cross-zone load balancing and chatty synchronous replication across AZs can add up.
- **Cross-region traffic** costs more and adds latency; multi-region designs must account for replication bandwidth.
- **NAT gateways** charge hourly plus per GB processed. Sending object storage or provider-API traffic through NAT instead of a private endpoint is a classic avoidable cost and single point of failure.
- **Load balancers and private endpoints** have hourly and capacity/usage charges. Idle infrastructure still bills.
- **CDN** costs can be lower than origin egress but vary by region and commit; offloading cacheable traffic usually wins.
- **Latency:** distance + hops + queues; cross-AZ is low-latency but not free, cross-region adds WAN RTT, public internet adds variable RTT and packet loss. Connection pooling, keep-alive, HTTP/2 or HTTP/3, compression, and batching reduce setup and transfer overhead; they do not eliminate propagation delay.

**Architecture heuristics:**

- Keep chatty dependencies (app ↔ DB/cache) in the same region; use AZ redundancy for availability. Accept cross-AZ replication costs consciously.
- Use private endpoints for provider services to avoid NAT and internet hairpins.
- Put static/cacheable content at the edge; version URLs for immutable assets.
- Reduce data before moving it (compression, columnar formats, filtering near the data).
- Do not send traffic across regions "for resilience" unless you have a tested failover and a cost model.

---

## 7. Go deeper

### 7.1 BGP and anycast in one paragraph

Providers announce IP prefixes into the global routing system using **BGP**. Anycast announces the *same* prefix from multiple locations; the internet's routing chooses one exit based on BGP policy and topology. When a site fails, withdrawing its announcement shifts traffic elsewhere. This gives fast, network-layer failover and DDoS absorption, but routing is coarse and connection-stateful: existing TCP connections break if the path moves, and the application still needs statelessness or replicated state.

### 7.2 Overlay networks, service mesh, and eBPF

Container networks and service meshes build an **overlay** on top of the VPC network (for example, VXLAN or IP-in-IP), with each pod getting an IP and policies enforced by the overlay. Sidecar proxies add an extra hop and mTLS termination per call; eBPF-based data planes enforce policy in the kernel with lower overhead but different observability and debugging skills. Both add value for identity, routing, and telemetry; both add a failure domain. Start with native controls until the problem justifies the layer.

### 7.3 DNS failover vs load balancing vs anycast

- DNS can point to one healthy region, but TTLs and connection reuse make failover sluggish.
- Global anycast load balancers give faster network failover and can route by latency/geo/health, but still forward to regional endpoints; health-check design matters.
- Application-level routing with replicated state is the hardest part. "Active-active" is a data consistency problem (Module 3) more than a routing problem.

### 7.4 IPv6 and dual stack

IPv6 avoids address exhaustion and NAT; subnets are typically `/64`, and security groups/firewalls still apply. Dual-stack introduces two resolution/path families — "works over IPv4, fails over IPv6" is a common bug. Egress-only gateways serve the NAT role for outbound IPv6 without inbound reachability.

---

## 8. Common misconceptions

- **"A private subnet has no internet access by definition."** It depends on routes. A "private" subnet with a NAT route has outbound internet; a "public" subnet without a route to a gateway does not actually reach the internet.
- **"Security groups and network ACLs do the same thing."** Stateful/interface-level/allow-only vs stateless/subnet-level/ordered allow-deny; mixing them up causes both security holes and mysterious timeouts.
- **"The load balancer handles retries, so resilience is solved."** Blind L7 retries can duplicate non-idempotent actions and amplify overload.
- **"DNS failover is immediate."** TTLs, resolver caching, and connection reuse mean minutes or longer; design for it.
- **"Private connectivity is free."** Private endpoints, dedicated lines, and cross-zone/region traffic all cost money; only the internet egress line may disappear.
- **"Multi-AZ means I should keep each request inside one AZ."** Affinity reduces cross-AZ cost but can reduce availability if the whole tier is pinned; understand which calls are chatty and which need spreading.
- **"A public IP is required for a load balancer."** Many managed LBs are regional/global with provider-assigned public endpoints; what matters is the DNS/anycast front door, not a VM with an address.
- **"mTLS solves authorization."** It proves a workload identity; it does not grant or deny application actions.

---

## 9. Checkpoint

Save your answers as `M4` in your notes.

### Task A — CIDR and subnet plan

Plan a VPC `10.40.0.0/16` across three AZs. On-prem uses `10.0.0.0/16`. For each AZ allocate summaries that leave room for future expansion inside the AZ, and create three `/24` subnets per AZ: public ingress, private app, private data.

1. Write down each AZ's summary CIDR and the three `/24`s inside it. Keep at least one `/24` spare per AZ.
2. How many `/22` blocks does the `10.40.0.0/16` VPC contain, and how many remain after your three AZ summaries?
3. State why the on-prem range matters. What would you check before merging with another company?
4. The app tier autoscales up to 300 pods that each need an IP. Is one `/24` enough once provider-reserved addresses and pod IPs are counted? What would you change?
5. Give two reasons why "just use a huge flat subnet" is risky (think failure domains, blast radius, firewall rules, and route summaries).

### Task B — Packet walk and failure diagnosis

For a JobRunner `POST /jobs` request from browser to API, through the LB, to the app, to RDS, then enqueuing to a queue and writing to object storage:

1. Draw the path and mark at least six controls or hops where traffic could be blocked or inspected.
2. For each failure, name the **most likely layer** and **first check**:
   - Clients time out connecting to the LB public name; the LB says zero healthy targets. One app instance works when curled locally.
   - App reaches the DB from one AZ but not another after a change.
   - An app instance can reach a provider API via NAT but `GET` on a public object returns 403.
   - Requests intermittently reset after 60 seconds when an LLM-like dependency is slow.
   - A private endpoint works when called by IP, but its DNS name resolves to a public IP inside the VPC.

### Task C — L4, L7, and TLS

1. Choose L4 or L7 for (a) an HTTP API with path-based canary routing, (b) a PostgreSQL wire-protocol endpoint, (c) a public static site with CDN caching. State why.
2. Compare terminating TLS at the LB with re-encryption to the app vs keeping TLS end-to-end through an L7 proxy vs TCP passthrough. Who holds the certificate, who sees plaintext, and what happens to path routing?
3. The app logs the client IP from an `X-Forwarded-For` header. What is the security requirement on who can reach the app directly, and why?
4. Two services call each other. You enable mTLS. Does the caller now have permission to call any method? Explain.

### Task D — Egress and cost design

1. A worker in a private subnet downloads 2 TB/month of objects from provider object storage and uploads 1 TB/month of logs to it. Design an access path that avoids NAT gateways and public internet. What still costs money, and what disappears?
2. A service calls a managed database in another AZ for every request (5,000 requests/s). Name two design options and one trade-off for each.
3. Name three ways to cut internet egress cost for a media-heavy site, and one correctness or freshness cost of each.
4. Why can a CDN make an outage worse or expose private data if misconfigured? Give two examples.

### Self-check

A strong answer:

- Produces a non-overlapping, summarizable plan. Example: `10.40.0.0/22`, `10.40.4.0/22`, `10.40.8.0/22` for AZ A/B/C, each split into three `/24`s plus a spare `/24`. There are 64 `/22`s in a `/16`, so 61 remain. Notes on-prem and M&A overlap checks, reserves several addresses per subnet, and pods may exhaust a `/24` (use larger subnet/secondary pod CIDR or fewer IPs per pod).
- Marks routes, SG, NACL, LB health check, DNS/TLS, and target security; diagnoses each scenario with a concrete first test (target health/readiness, route table symmetry, object policy/IAM vs network, LB idle timeout vs app timeout, private DNS zone/endpoint config).
- Chooses L7 for path canary, L4 for arbitrary TCP/TLS passthrough, and edge/L7 + CDN for static sites. Explains certificate placement and plaintext visibility for each TLS mode, and states that `X-Forwarded-For` must only be trusted from the LB (app otherwise exposed or header spoofable).
- Recognizes mTLS as authentication, not authorization. For egress, uses a VPC endpoint/private link, removes NAT processing and internet egress charges but still pays endpoint and request/data charges; keeps AZ-aware design with deliberate cross-AZ cost trade-offs; uses CDN/compression/versioned assets with invalidation or origin-protection trade-offs.

---

## 10. Key terms

**CIDR** · **VPC / virtual network** · **subnet** · **route table** · **internet gateway** · **NAT gateway** · **egress-only gateway** · **security group** · **network ACL** · **VPC endpoint / PrivateLink** · **peering** · **transit hub** · **VPN** · **dedicated interconnect** · **L4 vs L7 load balancing** · **connection draining** · **TLS termination** · **mTLS** · **SNI** · **anycast** · **BGP** · **CDN cache key** · **TTL** · **split-horizon DNS** · **cross-AZ / cross-region / egress cost**

## 11. Going deeper (optional)

- *Computer Networking: A Top-Down Approach* (Kurose & Ross) — Chapters 1–4 and 6 for the fundamentals behind this module.
- Cloud provider VPC documentation on route tables, security groups, network ACLs, endpoints, and load balancer target health — use Part III to compare how each provider expresses the same concepts.
- Cloudflare's "How Anycast Works" style explainers and BGP operational writing for the global routing intuition.
- Kubernetes NetworkPolicy and service mesh documentation for network policy at L3/L4 and L7.

---

[← M3 — Data, State, and Consistency](m03-data-state-and-consistency.md) · [M5 — Identity, Security, and Trust →](m05-identity-security-and-trust.md)
