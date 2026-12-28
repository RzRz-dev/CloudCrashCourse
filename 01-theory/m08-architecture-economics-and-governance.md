# M8 — Architecture, Economics, and Governance

**Part I · Theory** · ~3 hours
[← M7](m07-automation-iac-and-platform-engineering.md) · [Part I overview](README.md) · [Design review →](design-review.md)

> **Core question:** How do you choose between architectures that are all technically "correct", and who pays for the difference in money, risk, and operational load?

**You will learn to:**
- Make architecture decisions explicit with quality attributes, trade-offs, and ADRs.
- Recognize reusable architecture patterns, their failure modes, and their capacity math.
- Plan a migration by component and wave instead of "lift everything and hope".
- Build a cost model in unit economics, not just a monthly bill, and use FinOps levers without harming reliability.
- Design governance as landing zones and guardrails, and reason honestly about lock-in, multi-cloud, sovereignty, and sustainability.

---

## 1. Architecture is the art of choosing what to be bad at

Every architecture optimizes for some qualities at the expense of others. Common quality attributes:

- **Availability and resilience** — tolerating failure without user-visible loss.
- **Performance** — latency (p50/p95/p99), throughput, freshness.
- **Consistency and correctness** — what guarantees data operations have.
- **Security and privacy** — identity, isolation, encryption, audit, compliance.
- **Cost** — unit economics and total cost of ownership, not just the bill.
- **Operability** — deployability, observability, recoverability, cognitive load.
- **Time to market** — how quickly the team can change the system safely.
- **Portability and exit cost** — how hard it is to move data/workloads.
- **Sustainability** — energy, carbon, and resource efficiency.

These conflict. Strong consistency raises write latency; multi-region lowers RTO but adds cost and consistency complexity; serverless cuts operations but can raise per-unit cost at high sustained utilization and constrain runtime; a rich managed service speeds delivery but increases lock-in.

**Good architecture is not "using the trending pattern".** It is a set of decisions that fit the constraints (team size, skills, budget, risk tolerance, timeline, regulatory context), documented so future changes can be reasoned about.

### ADRs: making decisions reviewable

An **Architecture Decision Record** captures one significant decision:

```text
# ADR-003: Use a managed queue between API and worker

Status: Accepted (2026-01-15)            Supersedes: none

Context
- Job bursts are 10× baseline; the API must return within 2 seconds.
- The team has no appetite to operate a broker; workers are stateless.

Options considered
A. Worker polls the database job table.
B. Managed queue + idempotent worker.    ← chosen
C. Synchronous processing inside the API.

Decision
Use a managed queue; API writes job+outbox in one DB transaction; worker is idempotent.

Consequences
+ Bursts are buffered; API latency decoupled from processing.
+ Managed broker removes operational toil.
− At-least-once delivery requires idempotency in the worker.
− Queue lag becomes a user-facing metric and needs DLQ/runbook.
Reversal triggers
- Sustained >100k jobs/min or cost > X may justify a streaming platform.
```

Write ADRs for decisions that are **hard to reverse**, affect multiple teams, or involve real trade-offs. Supersede rather than rewrite old ADRs. Link them from the design review.

**Architecture diagrams** should show context, containers/services, data flows, trust boundaries, and deployment topology separately (C4-style levels). A single box diagram hides the thing that matters: what talks to what, across which boundary, and what fails together.

**Boring is a feature.** Established, well-understood technology with known operational behavior lowers risk and staffing cost. Novelty should pay for itself in a quality you need, not in résumé value.

---

## 2. Reference patterns and their failure modes

| Pattern | What it solves | New costs / failure modes |
|---|---|---|
| **Three-tier** (presentation → app → database) | Simple, familiar; good starting shape | App and DB become bottlenecks; shared database couples teams; tier-level scaling only |
| **Asynchronous job processing** (API → queue → workers) | Decouples latency, absorbs bursts, retries work | At-least-once delivery and idempotency; queue lag and DLQ operations; eventual results |
| **Event-driven** (events published as facts; consumers react) | Loose coupling, multiple consumers, real-time reactions | Eventual consistency; schema evolution and contracts; debugging across flows; duplicate/out-of-order events; choreography can become hard to see without an orchestrator |
| **Cache-aside / static-first / CDN** | Lower latency, cost, origin load | Staleness/invalidation, cold-start stampedes, cross-user cache leaks, origin exposure |
| **Strangler fig migration** | Incrementally replace a legacy system behind a façade | Dual-running cost, data synchronization, façade that never gets removed, coexistence bugs |
| **Cell-based architecture** | Blast-radius containment, horizontal scale | Routing and tenant placement complexity, rebalancing, duplicate shared services |
| **Batch vs stream** | Batch: efficient for bounded historical data. Stream: low latency on continuous events | Batch latency; stream complexity (event time, late data, state stores, exactly-once effects) |

Patterns combine. JobRunner is essentially: three-tier API, asynchronous workers, event-driven notification, CDN for static assets, cache-aside for hot reads, and later a cell-based rollout when multi-tenant blast radius matters.

**Event-driven choreography vs orchestration:** in choreography, each service reacts to events and emits more; decoupled but the end-to-end flow is implicit. In orchestration, a workflow/state machine explicitly calls steps; visible and easier to reason about, but the orchestrator becomes a central dependency and contains workflow logic. Start with orchestration for complex multi-step business processes; use choreography for genuinely independent reactions.

---

## 3. Designing for failure and blast radius

Module 6 covered failure mechanics; architecture decides **where failure stops**.

- **Single AZ:** cheapest, simplest; an AZ failure takes the workload down. Acceptable for dev, batch recomputation, and some internal tools.
- **Multi-AZ (single region):** standard for production availability. Requires every tier and dependency to be zone-redundant, no cross-AZ single point of failure, sufficient capacity in the surviving zones, and tested failover (managed services hide some of this, not all).
- **Multi-region active/passive (warm standby / pilot light):** protects against region-level failure; data replication sets RPO; failover automation and static stability set RTO; standbys cost money even when idle.
- **Multi-region active/active:** both regions serve; hardest because writes across regions need conflict handling or per-key home regions; failover must handle in-flight writes, DNS/global routing, and sessions. High cost and complexity. Worth it only when the business requires very low RTO/RPO and can fund the engineering.

**Cells and shuffle sharding.** Partition tenants into independent cells, each sized below the point where one failure takes down everyone. A routing layer maps tenant → cell. A bad deploy can be rolled out cell-by-cell (canary at cell granularity). Shuffle sharding assigns each tenant to a random subset of cells, so two unlucky/bad tenants are unlikely to share the same cell. The price: a routing layer that must be more reliable than the cells, tenant migration between cells, and aggregated metrics/cost across cells.

**Architecture should define degraded modes** in priority order: what must never fail (accepting payments, preserving data), what can be delayed (reports, notifications), and what can be dropped (recommendations, thumbnails). Then map dependencies to those priorities. Without priorities, every dependency becomes "critical".

**Quotas are architectural limits.** Provider quotas (vCPU, IPs, load balancers, database connections, log ingestion) are per region/account and can block scaling or failover. Multi-region designs must pre-request capacity in the DR region and test that quotas exist there.

---

## 4. Capacity and queueing intuition

Two simple models catch many design errors.

### Little's Law

```text
L = λ × W
average number of items in the system = arrival rate × average time in system
```

Example: workers process 50 jobs/s on average and each job takes 2 s → average concurrency `50 × 2 = 100` jobs. With 20% headroom for bursts and retries, plan ~120 worker slots. If p99 job duration is 10 s, the same arrival rate during a burst can require far more concurrency; size for the latency/queue target, not the mean alone.

### Utilization and wait time

As utilization approaches 100%, queueing delay grows nonlinearly (the M/M/1-style curve `wait ∝ ρ / (1 − ρ)`). At 50% utilization wait is modest; at 90% it is ~9× the service-time factor; at 95% ~19×; at 99% ~99×. Real systems differ, but the shape is universal: **a system with 10% headroom has very little resilience to bursts, retries, or a slow dependency.** Plan target utilization around 60–70% for latency-sensitive tiers, and make overload behavior explicit (queue, degrade, shed).

Load tests must include realistic traffic mix, ramp/spike/soak phases, and assertions on p99 latency and error rate, while watching downstream databases and third-party APIs. A load test that only hits the API with cached reads proves little.

### Static stability (again, as architecture)

Failover should not require creating new infrastructure in the failing region. Capacity, identities, routes, DNS records, keys, and runbooks should already exist. This is why pilot-light and warm-standby architectures exist: they pre-build the path.

---

## 5. Migration: 6 Rs and waves

Cloud migration is a portfolio problem, not a single decision.

| Strategy (6 Rs) | What it means | Good when | Main risk |
|---|---|---|---|
| **Rehost** | Lift and shift with minimal changes | Urgent data-center exit, unclear dependencies, stabilizing first | Carries old inefficiencies into a more expensive environment; no cloud-native benefit |
| **Replatform** | Move to a managed equivalent with small changes | Managed DB/containers remove toil without rewrites | Hidden incompatibilities; new operational model needs skills |
| **Repurchase** | Replace with a SaaS product | Commodity capability where SaaS is mature | Integration, data portability, vendor terms |
| **Refactor / re-architect** | Redesign for cloud-native properties | Strategic differentiator; clear scale/cost/agility benefit | Slow, expensive, risky; do not refactor everything |
| **Retain** | Keep on-prem/private for now | Regulatory, latency, recent investment, no business case | Integration and dual operating models persist |
| **Retire** | Decommission | Unused or duplicate systems | Benefit only realized after actual decommissioning |

Some frameworks add **Relocate** (move hypervisor-level workloads to a provider-managed VMware-like environment with minimal changes).

**Phases:**

1. **Assess:** inventory applications and dependencies (network flows, identities, data flows, batch jobs), classify by 6 Rs, estimate TCO and business case, identify landing-zone and skills gaps.
2. **Mobilize:** build the landing zone (identity, network, logging, security, cost allocation, IaC, CI/CD), operating model and migration factory, pick a pilot wave, agree on success metrics and rollback criteria.
3. **Migrate and modernize in waves:** small low-risk first, then increasingly critical; migrate data with validation and replication where needed; cut over with a rehearsed plan; run in parallel; decommission the old system to realize savings.
4. **Optimize:** right-size, adopt managed/serverless where warranted, clean up, and iterate on FinOps.

**Pitfalls:** treating "migration complete" as cutover (savings arrive only at decommission), ignoring egress/dual-running costs during transition, discovering dependencies in production cutover, skipping the landing zone, letting 30% savings become an unvalidated mandate, and lifting every inefficient VM so the bill rises.

**Worked sketch:** an on-prem three-tier app (VMs, Oracle DB, NFS files, nightly tape backup, single data center) could be: web/app **replatform** to containers; Oracle **replatform** to a managed PostgreSQL-compatible engine only after compatibility testing (or rehost first, replatform later); files to object storage (replatform); backups to object storage with cross-region copies (replatform); DR from tape to warm standby (refactor); an unused reporting clone **retire**. Wave 1: non-prod and files; Wave 2: pilot production app; Wave 3: critical database with replication and rehearsal. If the driver is a data-center exit, rehost first and optimize later may be right; if the driver is agility, targeted replatform/refactor is needed. The decision depends on constraints.

---

## 6. Cloud economics and FinOps

Cloud cost is an engineering output. **FinOps** is the operating discipline that brings finance, engineering, and product together to maximize business value: **Inform → Optimize → Operate**, continuously.

### What makes up a cloud bill

- **Compute:** instance time (often per second/minute with minimums), serverless duration × memory × requests, managed node/cluster fees, provisioned throughput.
- **Storage:** GB-months by tier, requests/operations, IOPS/throughput provisioning, snapshots and backups, retrieval from archive tiers.
- **Network:** internet egress, cross-AZ and cross-region transfer, NAT gateway hourly + per-GB processing, load balancers, private endpoints, dedicated circuits, CDN.
- **Managed services:** database instances/storage/backups, queues, observability ingestion and retention, security tooling, support plans.
- **Idle and orphaned resources:** unattached volumes, old snapshots, idle load balancers, unused public IPs, non-production environments running 24/7, clusters with minimum node counts.

Cloud costs are mostly **variable and granular**; small design choices repeated at scale dominate. That is why allocation and unit economics matter more than negotiating one invoice.

### Allocation and unit economics

- **Tag/account/project strategy:** cost allocation depends on consistent metadata. Use accounts/projects/enterprise projects for hard boundaries and enforced tags for app/env/owner/tenant. Untagged spend is unowned spend.
- **Showback vs chargeback:** showback reports costs to teams; chargeback bills internal budgets. Both require trust in the allocation.
- **Shared costs** (support, shared network, observability, platform teams) need an explicit allocation rule; don't leave them invisible.
- **Unit economics:** `cost per job`, `per order`, `per active tenant`, `per 1,000 requests`, `per GB processed`. Total spend can rise while unit cost falls (good growth) or rise faster than usage (bad). Track cost per unit alongside reliability and usage.

**Break-even example (abstract prices):**

| Model | Fixed monthly | Variable per job |
|---|---:|---:|
| A — serverless / pay-per-use | $0 | $0.004 |
| B — provisioned baseline | $600 | $0.0015 |

Break-even = `600 / (0.004 − 0.0015) = 240,000 jobs/month`. Below that, A is cheaper; above it, B is cheaper. At 100k jobs/month: A=$400, B=$750. At 1M: A=$4,000, B=$2,100. But cost is not the only factor: B must be able to absorb bursts, needs capacity planning, and may serve latency better; A may be idle-free for spiky workloads. Model the cost curve *and* the operational fit.

### Optimization levers

1. **See and allocate:** accurate tagging, cost dashboards, anomalies, forecast vs actual, unit cost by service/team.
2. **Rightsize:** use p95/p99 utilization and performance data; eliminate overprovisioning; match instance families to workload; avoid paying for capacity you reserve but never use.
3. **Elasticity:** autoscaling, scale-to-zero where cold start is acceptable, turn off non-prod outside working hours, TTL on preview environments.
4. **Commit after optimizing:** reserved/committed plans and savings programs for stable baselines can cut prices substantially, but only after rightsizing and only for capacity you are confident you'll use. Long commitments reduce flexibility.
5. **Spot for interruptible work:** batch, CI runners, rendering, data processing; pair with checkpointing and diversification. Do not put singleton stateful services on spot without failover.
6. **Storage and data lifecycle:** tiering (hot → cool → archive), versioning/retention limits, deduplication, snapshot expiry, compression, columnar formats; delete unnecessary data (also a security win).
7. **Network and data movement:** private endpoints instead of NAT for provider traffic, CDN for egress-heavy content, same-region/AZ-aware placement for chatty services, avoid cross-region replication of data that doesn't need it, compression, batching, caching.
8. **Architecture:** serverless for spiky/occasional, containers/VMs for steady high utilization; caching; queue-based load leveling; eliminate chatty microservices; managed services vs staff cost.
9. **Eliminate orphans and idle resources** continuously, not once a year.

**Cost anti-patterns:** committing before rightsizing; celebrating a percentage savings off an inflated baseline; cutting reliability headroom or observability to hit a number; running non-prod 24/7; leaving multi-region DR at full production scale when warm standby would meet RTO; ignoring egress/NAT/observability costs; unallocated shared costs; treating FinOps as only finance's job; optimizing total spend when the business needs unit cost and growth capacity.

**Guardrails:** budgets and forecast alerts, anomaly detection, quotas, tag policies, mandatory cost tags in IaC, TTL on ephemeral environments, and a teardown checklist. Budget alerts are detection, not a hard cap (unless the provider offers budget actions and you configure them).

---

## 7. Governance and operating model

**Governance is not a committee approving tickets.** It is the system of boundaries, defaults, and accountabilities that lets teams move fast safely.

**Landing zone:** the pre-built foundation for workloads in a provider:

- Identity and access: federated workforce identity, break-glass procedures, root/owner account locked, baseline roles.
- Organization/account/project structure: separated security/logging, shared services, prod/non-prod, sandbox, workload accounts.
- Network topology: IP allocation plan, hub/shared services, DNS, egress, private connectivity, segmentation.
- Logging, detection, and security baseline: centralized audit logs, guardrails, baseline policies, alerting.
- Cost management: billing export, tags, budgets, account/project allocation.
- IaC and golden paths: account vending, baseline policies as code, templates for new workloads.
- Operating model: ownership, on-call, incident process, change management, exception handling.

**Account/project strategy** is a trade-off: more accounts give stronger isolation, blast-radius limits, quota boundaries, and cost attribution, but overhead and cross-account networking/IAM multiply. Group by environment and risk domain first; split further when scale or regulation demands it, not by every team on day one.

**Guardrails** are preventive (SCPs/org policies, IAM boundaries, admission policies), detective (config rules, audit logs, CSPM, cost anomalies), or corrective (automated remediation of safe, well-understood drift). A policy that exists only in a wiki is not a guardrail. Keep an exception path with owners and expiry so teams aren't forced to bypass the system.

---

## 8. Lock-in, multi-cloud, sovereignty, and sustainability

### Lock-in assessment

Score each dimension per workload and decide whether to mitigate or accept:

| Dimension | High lock-in looks like | Mitigation | Cost of mitigation |
|---|---|---|---|
| **Data** | Terabytes in a proprietary warehouse/format; egress expensive/slow | Open formats (Parquet/Iceberg-style), regular exports, exit runbook | Loss of some managed optimizations, dual pipelines |
| **APIs / services** | Workload depends on proprietary serverless/ML/database semantics | Isolate behind ports/adapters; containerize; use open standards | Lost convenience; abstraction maintenance; lowest-common-denominator risk |
| **Identity / policy** | Deep coupling to one provider's IAM/policy model | Federated identity (OIDC/SAML), external IdP, IaC modules per provider | Operational complexity; policy translation errors |
| **Skills / operations** | Team only knows one console/toolchain | Portable runtime skills (Kubernetes, PostgreSQL, OpenTelemetry), docs | Training time, dual tooling |
| **Commercial** | Large committed spend, negotiated discounts | Shorter terms, keep alternatives benchmarked | Higher unit prices |

**Portability does not mean zero switching cost.** Kubernetes, containers, OpenTelemetry, OIDC, and OpenTofu reduce some dimensions but not data gravity, managed-service behavior, or egress. Running on the lowest common denominator can make you worse on every cloud. Accept lock-in where the value is high and exit risk is low; mitigate where data or business continuity demands it; write and test an exit plan for critical systems.

### Multi-cloud and hybrid

Deliberate reasons for multiple providers: regulatory/sovereignty requirements, geographic footprint or latency, M&A, best-of-breed services (for example, a specific analytics or AI platform), customer contractual requirements, or avoiding over-dependence on one vendor.

Common costs and traps:

- Duplicate identity, networking, security monitoring, logging, cost tooling, and skill sets.
- Data transfer and consistency between providers; egress costs and latency.
- Inconsistent guardrails; one provider becomes the "shadow IT" estate.
- **Multi-cloud is not automatic resilience.** Cross-provider active-active requires replicated data with conflict handling, independent control planes, global routing, and rehearsed failover; identity/DNS dependencies cross both. A second provider's region doesn't help if your IdP or data pipeline is down.
- "Avoiding lock-in" by using two providers can increase operational dependence and complexity more than it reduces risk.

**Default recommendation:** pick one primary provider per workload, use provider-native services where they create real value, keep exit plans for critical data, and use multi-region within the primary provider for availability. Add multi-cloud only for a named requirement you can test.

### Sovereignty, residency, and legal risk

- **Residency:** where data is stored and processed (region/AZ choices, backups, logs, support access).
- **Sovereignty:** which laws and authorities can compel access, plus local control requirements. It may require local providers, customer-managed keys, confidential computing, or on-premises components.
- **Subprocessors and data flows:** know every third-party service in the path (observability, AI APIs, support tools), their locations and retention.
- **Regulation** varies by sector and country; get legal review for real products. Architecture supplies the controls and evidence.

### Sustainability

Cloud sustainability is a **measurement and trade-off problem**, not a badge.

- Emissions are categorized (GHG Protocol): **Scope 1** (direct), **Scope 2** (purchased energy), **Scope 3** (supply chain, including embodied carbon in hardware). Providers report different levels of detail; estimates carry uncertainty.
- **PUE** (power usage effectiveness) measures facility overhead; it does not tell you the carbon intensity of electricity. A low PUE region on a dirty grid can be worse than a higher-PUE region on clean power.
- **Market-based vs location-based accounting:** renewable energy certificates/matchings differ from hourly physical grid intensity. Carbon-aware scheduling uses forecasts of grid intensity, shifting flexible batch work in time or region (with latency/data-residency constraints).
- **Levers:** rightsize and consolidate (less idle hardware), scale to zero, choose regions/providers with cleaner energy and disclosed data, extend hardware life via efficiency, reduce unnecessary data storage/transfer, shift deferrable workloads, and design for lower energy per request. Efficiency can be offset by growth ("rebound effect"), so measure absolute and unit emissions.
- **Trade-offs:** a cleaner region may be farther away (higher latency, different residency law) or lack services. Decide which constraint is binding. Offsets are a last resort, not a substitute for reducing emissions.

---

## 9. Deep dives

### 9.1 Blast-radius math for cells

Suppose 12 cells each serve 1/12 of tenants. One cell failure affects ~8% of tenants instead of 100%; you can also deploy to one cell, observe, and proceed. Shuffle sharding gives each tenant a random subset of, say, 2 of 12 cells, so a bad tenant interaction affects only a small number of other tenants; the trade-off is routing complexity and rebalancing during cell loss. Cells do not remove the need for multi-AZ inside each cell, a reliable routing layer, and cross-cell observability.

### 9.2 Migration business case

Compare **total cost of ownership** over 3–5 years: current on-prem/hardware + staff + facilities + licenses + DR + refresh cycle vs cloud bill + migration cost + training + dual-running + exit/compliance cost. A migration can be justified by agility, resilience, or data-center exit even if the raw bill is not lower. "Migrate and save 30%" is a hypothesis to test, not a plan. Savings are not real until the old system is decommissioned.

### 9.3 Architecture review questions

- What are the top three user journeys and their SLOs? What breaks them?
- Which dependencies are synchronous? What happens when each is slow, down, or returns wrong data?
- What is the data source of truth, consistency requirement, RPO/RTO, and tested restore path?
- What is the blast radius of a bad deploy, a compromised identity, an AZ failure, a region failure, a noisy tenant?
- What is the cost per unit, fixed vs variable, and top three cost risks? What are the guardrails?
- What are the quotas, capacity headroom, and scaling failure modes?
- What is the exit plan for data and workloads? Which lock-ins are accepted?
- Which decisions are documented as ADRs, and what would cause us to revisit them?

### 9.4 Quotas and service limits

Every provider has per-account/region quotas on compute, IPs, network throughput, databases, log ingestion, and API rates. They are invisible until scale or failover hits them. Maintain a quota inventory for critical resources and pre-request headroom in DR regions. Quotas also serve as safety guardrails; do not raise them without intent.

---

## 10. Common misconceptions

- **"Multi-cloud gives us resilience and avoids lock-in for free."** It adds two of everything (identity, network, security, observability, skills) and cross-provider failover is a hard data problem. It is justified by specific requirements, not slogans.
- **"Reserved/committed discounts always save money."** Only if you would have used the capacity anyway. Committing before rightsizing locks in waste.
- **"Serverless is always cheaper."** At low/spiky usage often yes; at sustained high utilization, provisioned capacity can be cheaper. Model the break-even.
- **"Cost optimization means cutting the bill."** It means maximizing value per dollar while meeting reliability, security, and product goals. Cutting headroom can cost far more than it saves.
- **"FinOps is a finance task."** Engineering decisions create most costs; finance/product set priorities and allocation.
- **"Migration is done at cutover."** It is done when the old system is decommissioned and unit costs/operations are stable.
- **"Pick a region only for latency."** Also data residency, service availability, quota capacity, price, DR options, and carbon intensity.
- **"Buying carbon offsets makes the workload green."** Offsets do not replace reducing energy use and emissions; accounting method matters.
- **"Cells/active-active are always better."** They reduce blast radius at the cost of routing, consistency, and duplication. Choose based on RTO/RPO and risk.

---

## 11. Checkpoint

Save your answers as `M8` in your notes, then use them in the [design review](design-review.md).

### Task A — Cost model and break-even

JobRunner baseline assumptions for the first provider build:

- 100,000 jobs/month; average input attachment 2 MB; average result 5 KB.
- Attachments/results kept 90 days in hot storage, then deleted.
- 1,000,000 API requests/month; ~110,000 queue messages/month (includes ~10% retries).
- 5 GB/month of logs kept 30 days; ~10 GB/month internet egress.
- One small relational database; one region.

1. Turn these assumptions into a **provider-neutral cost model**: list each cost driver, its unit (GB-month, GB egress, requests, instance-hours, log GB), fixed vs variable behavior, and a rough formula. Mark which unit prices you must look up later in Part III.
2. Compute the approximate steady-state stored volume after 90 days of retention (show your assumptions and whether 90 days is treated as three 30-day months).
3. Compare Option A (pay-per-use: $0.004/job variable, $0 fixed) with Option B ($600/month fixed + $0.0015/job variable). Find the break-even volume; calculate monthly cost at 50k, 240k, and 1M jobs. State two non-cost factors that could justify the more expensive option at a given volume.
4. Define guardrails for the sandbox: three budget alerts/thresholds, required tags, one TTL/teardown rule, and one architectural rule to avoid an avoidable egress/NAT cost.

### Task B — Three ADRs for JobRunner

Write ADRs using the template in Section 1 for:

1. **Queue vs database polling** for delivering jobs to workers.
2. **Managed containers vs functions** for the API and the worker (you may split the decision: API vs worker).
3. **Single-region multi-AZ vs active-active multi-region** for the first release; include the condition that would trigger revisiting.

Each ADR needs context, at least two considered options, decision, consequences (positive/negative), and reversal triggers. Keep each to ~250–400 words.

### Task C — Migration plan

A company has an on-prem three-tier application: load balancer, 4 app VMs, an Oracle database on a 2-node cluster, 2 TB of shared NFS files, nightly tape backups, a reporting read replica used by analysts, and a second unused copy of the app kept "just in case". The data center lease ends in 14 months; leadership asks for "lift and shift with 30% savings".

1. Classify each component with a 6 Rs strategy and justify briefly. Which component likely needs a first "rehost, then replatform" step, and why?
2. List the landing-zone prerequisites before the first production wave.
3. Propose three migration waves with entry/exit criteria, data validation, cutover, and rollback approach.
4. Give three arguments why the 30% savings claim must be validated, including transition-period costs and what must happen for savings to be realized.
5. What non-cost outcomes might justify the migration even if the bill is flat?

### Task D — Lock-in and multi-cloud decision

For JobRunner:

1. Score lock-in from 1 (low) to 5 (high) across data, APIs, identity, skills/operations, and commercial terms. Justify each score in one line.
2. Propose two mitigations worth their cost and two lock-ins you deliberately accept. What is your exit plan for the primary database and object storage?
3. The CTO asks for active-active deployment across two providers to "remove outage risk". Write a 10-line technical recommendation covering data consistency, identity/DNS dependencies, cost, operational load, and what you would do instead to meet 99.95% availability. Be direct.

### Task E — Region and sustainability choice

1. Name five factors besides price that influence region selection, and give one example of a conflict between two of them.
2. A nightly analytics batch has a 3-hour flexible window. Describe how carbon-aware scheduling could reduce emissions and what data you would need. What constraints could prevent shifting it?
3. Why might a provider's "100% renewable" claim not mean your workload causes zero emissions? Name the accounting/measurement issues.

### Self-check

A strong answer:

- Builds a cost formula with drivers, units, fixed/variable distinction, and explicit lookup placeholders instead of invented prices. Storage math: steady 100k jobs/month × (2 MB + 5 KB) ≈ 200.5 GB added per month; with 90-day retention, steady state is ≈ 600 GB stored (about three months of accumulation; state the timing assumption). Break-even 240k/month; A costs $200 / $960 / $4,000 and B costs $675 / $960 / $2,100 at 50k / 240k / 1M. Names non-cost factors (burst behavior, latency, ops burden, cold starts, control).
- ADRs include real options and consequences, not just the chosen answer: e.g., DB polling simpler but couples load and has no built-in visibility/DLQ; managed containers vs functions trade cold starts/concurrency limits against ops and cost; single-region multi-AZ is the defensible first release for 99.9% with a trigger (multi-region requirement, regulatory, RTO/RPO, user distribution) for revisiting active-active.
- Migration plan uses rehost/replatform/refactor/retire appropriately, includes landing zone, waves, data validation, rehearsal, rollback, dual-running, decommission, and challenges the 30% savings claim on TCO grounds. Recognizes rehosting Oracle to cloud may be a stopgap before replatforming.
- Lock-in recommendation is candid: multi-provider active-active is not an outage cure; instead multi-AZ + tested warm standby/multi-region within one provider, exit plan and data portability, while accepting some managed-service lock-in. Notes IdP/DNS/shared dependencies and data conflict cost.
- Region answer weighs latency, residency/sovereignty, service availability, DR, quotas, carbon, and cost; carbon-aware scheduling uses grid intensity forecasts and flexible deadlines, notes market-based vs location-based accounting, embodied/Scope 3, and rebound effects.

---

## 12. Key terms

**Quality attribute / trade-off** · **ADR** · **blast radius** · **cell-based architecture / shuffle sharding** · **strangler fig** · **choreography vs orchestration** · **Little's Law** · **utilization and queueing delay** · **6 Rs / waves** · **FinOps (Inform–Optimize–Operate)** · **unit economics** · **showback / chargeback** · **rightsizing** · **commitment / reserved / spot** · **landing zone** · **guardrail vs gate** · **lock-in dimensions** · **data gravity** · **exit plan** · **multi-cloud vs hybrid** · **data residency / sovereignty** · **Scope 1/2/3** · **PUE** · **carbon-aware scheduling** · **market-based vs location-based accounting** · **rebound effect**

## 13. Going deeper (optional)

- *Fundamentals of Software Architecture* (Richards & Ford) for quality attributes, trade-off analysis, and architecture styles; *Software Architecture: The Hard Parts* for distributed-data trade-offs.
- FinOps Foundation, *FinOps Framework* and "FinOps for Kubernetes"/unit-economics guidance.
- AWS/Azure/Google/Huawei Well-Architected or architecture-framework cost and sustainability pillars — read them as checklists *after* this module, comparing how each frames the same concerns.
- Google Cloud "Carbon Footprint", cloud region carbon data, and the GHG Protocol guidance on Scope 2/3; provider sustainability reports for measurement caveats.
- *Accelerate* and Team Topologies for how architecture and organization interact (also referenced in M7).
- "StranglerFigApplication" (Martin Fowler) and "Cells" / shuffle-sharding writing from AWS and other engineering blogs.

---

[← M7 — Automation, IaC, and Platform Engineering](m07-automation-iac-and-platform-engineering.md) · [Part I Design Review →](design-review.md)
