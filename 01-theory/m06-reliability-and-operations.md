# M6 — Reliability, Distributed Systems, and Operations

**Part I · Theory** · ~3–3.5 hours
[← M5](m05-identity-security-and-trust.md) · [Part I overview](README.md) · [M7 →](m07-automation-iac-and-platform-engineering.md)

> **Core question:** What does "reliable" mean in user terms, and how do you design, observe, and operate a system that fails gracefully instead of hoping it won't?

**You will learn to:**
- Define reliability from the user's perspective and manage it with SLIs, SLOs, and error budgets.
- Instrument systems so failures are diagnosable, not just visible as red CPU graphs.
- Design timeouts, retries, idempotency, backpressure, queues, and degradation so partial failures stay partial.
- Explain consensus and quorum behavior well enough to avoid inventing broken coordination.
- Plan backups and disaster recovery that you have actually restored, and run incidents and postmortems that improve the system.

---

## 1. Reliability vocabulary

- **Reliability:** the probability a system performs its required function correctly over a period.
- **Availability:** the fraction of time (or requests) the service is usable. It is one aspect of reliability; a service can be "up" and returning wrong answers.
- **Durability:** data survives over time (Module 3).
- **Resilience:** the ability to absorb change and failure and recover. A resilient system may degrade functionality but preserves what matters most.

A **fault** is a defect or event (disk dies, dependency slows, config typo). An **error** is an incorrect internal state caused by a fault. A **failure** is when the system stops meeting its contract to the user. Good design prevents faults from becoming user-visible failures.

Failure types:

- **Crash / fail-stop:** component stops and (usually) tells you. Easy to detect, easy to mask with replicas.
- **Omission:** messages or responses are lost.
- **Timing / performance:** responses are late or clocks/ordering are wrong. Often the hardest to detect and most likely to cascade.
- **Gray failure:** a component is partially degraded, still "healthy" according to shallow checks, and selectively slow for some requests or tenants.
- **Byzantine:** a component behaves arbitrarily or maliciously. Most infrastructure assumes crash/omission faults, not Byzantine ones; blockchain/BFT systems pay a large cost for that stronger assumption.

**Correlated failure** defeats redundancy. Replicas in different zones still share software bugs, configuration deployments, IAM, DNS, certificates, quotas, and upstream dependencies. Resilient design asks not just "how many replicas?" but "what do these replicas share and what would take them all down together?"

**Redundancy can reduce reliability** when it adds complexity, inconsistent configuration, retry amplification, or more dependencies. Every extra moving part must justify its risk.

---

## 2. SLIs, SLOs, and error budgets

Reliability work starts by defining "good" in user terms.

- **SLI (service level indicator):** a measured ratio of good outcomes to valid events.
  - Request availability: `successful requests / valid requests` (define success: status code? within latency budget? correct data?).
  - Latency: `requests faster than 500 ms / valid requests` (a ratio; avoids misleading averages).
  - Freshness: `jobs completed within 2 minutes / jobs completed`.
  - Correctness: `balance reads matching ledger / sampled reads`.
- **SLO (service level objective):** the target for an SLI over a window, for example: "99.9% of valid API requests succeed over a rolling 30 days".
- **SLA (service level agreement):** a contractual commitment, often with financial credits. It is not your internal reliability target.
- **Error budget:** `1 − SLO` of failure allowed in the window. For 99.9% over 30 days: 0.1% × 30 days ≈ **43.2 minutes** of full unavailability, or 0.1% of requests — for example, **1,000 failed requests per million** (the two expressions are equivalent only if traffic is uniform; in practice track request ratios and time).

**SLIs should measure a user journey at the edge where possible.** Server CPU, pod restarts, and queue depth are diagnostic signals, not SLIs. Exclude events outside the service's control only with care (for example, client 4xx errors); "valid events" must not let you game the metric by excluding whatever is failing.

### Choosing targets and using budgets

- Targets reflect user expectations and what the product can afford. 100% is the wrong target: it eliminates feature velocity and still fails. A 99.99% target on an internal tool may waste money; 99.9% on a payment path may be too low.
- SLO windows can be rolling (smooth, immediate feedback) or calendar (easier reporting). Pick one and state it.
- **Error budget policy** turns the budget into a decision rule. For example: when 50% of the monthly budget is consumed unexpectedly, reliability work takes priority over new features; when a burn-rate alert fires, on-call investigates; freezing releases is reserved for severe budget exhaustion. The policy must be agreed *before* the incident.

### Alerting on burn rate

A single "error rate > 1%" alert is either noisy or misses slow burns. **Burn rate** expresses how fast the budget is being consumed relative to sustainable use:

```text
burn rate = observed error rate / allowed error rate = error_rate / (1 − SLO)
```

For a 99.9% SLO (allowed error rate 0.1%):

- At 2% errors, burn rate = 20×. The 30-day budget would be exhausted in 30/20 = **1.5 days**.
- At 100% errors, burn rate = 1,000×. The budget would be gone in ~43 minutes.
- At 0.1% errors, burn rate = 1×. The budget lasts exactly 30 days.

A multi-window alert (short window confirms the symptom, long window proves budget significance) catches both fast outages and slow burns:

```text
Page when:  (error rate > 14.4 × allowed over 1 hour) AND (same over 5 minutes)
Ticket when: (error rate > 1 × allowed over 3 days) with a shorter confirming window
```

Alert on **symptoms users feel** (availability, latency, freshness, correctness), not on every cause (CPU, memory, restarts). Cause-based alerts are for diagnosis or for conditions that reliably precede failure (disk full in 4 hours, certificate expiring, queue age growing past recovery ability).

---

## 3. Observability

You need to answer new questions about a system without shipping new code. Three complementary signals plus events:

| Signal | Answers | Costs / pitfalls |
|---|---|---|
| **Metrics** | "Is it broken? How much? Since when?" Counters, gauges, histograms sampled over time | Cheap per point, but label/cardinality explosion; aggregates hide per-user/per-tenant detail; averaging percentiles across instances is mathematically wrong |
| **Logs** | "What happened in this specific request/instance?" Structured, timestamped events | Volume and cost; sensitive data/PII; unstructured logs are hard to query and correlate |
| **Traces** | "Where did this request spend time across services?" Spans linked by trace/context IDs | Sampling and instrumentation effort; partial traces if context is not propagated |
| **Events / audit** | "Who changed what, and what deployments or configuration changes happened?" | Must be correlated with signals; missing during outages if stored poorly |

Design principles:

- **Instrument at boundaries:** incoming requests, outgoing dependencies, queue produce/consume, database calls, retries, timeouts, circuit-breaker transitions. Propagate trace/request context across every hop and into async message headers.
- **Structured logs with request/trace IDs** and consistent fields; never log secrets or full personal data. Control log levels and sampling; logs are not a free dumping ground.
- **Histograms and percentiles, not averages.** Tail latency (p95/p99) drives user experience; a 50 ms average can hide a 5-second p99. Do not average precomputed percentiles across instances — aggregate bucket counts/sketches or query a histogram.
- **Beware cardinality:** user IDs, request IDs, raw URLs, and unbounded exception messages as metric labels can blow up storage and cost. Use traces/logs for high-cardinality detail.
- **Dashboards follow questions:** RED for request-driven services (Rate, Errors, Duration); USE for resources (Utilization, Saturation, Errors); queue dashboards show depth, age, consumer rate, retries, DLQ count. Put a summary of SLO health at the top.
- **Telemetry is a dependency with a budget.** Sampling (head/tail), retention tiers, and filtering matter; if observability costs more than the service, redesign.

**OpenTelemetry-style instrumentation** is a useful concept regardless of tool: decouple instrumentation from the backend using a vendor-neutral API/SDK/collector pipeline, and export metrics, logs, and traces consistently.

---

## 4. Designing for partial failure

Distributed systems fail partially and slowly. A dependency that times out after 30 seconds consumes a worker/thread for 30 seconds; enough hung calls exhaust the pool and the whole service fails. The patterns below work together.

### Timeouts and deadline propagation

Every network call needs a timeout, shorter than the caller's remaining budget. If the user's request has 2 seconds, a dependency call and retries cannot add up to 10 seconds. Propagate the **deadline** so downstream services stop work whose caller has already given up. Distinguish connect timeout (should I try?) from request timeout (is it still worth waiting?). A retry after the deadline has expired is wasted work.

### Retries, backoff, and jitter

Retries handle transient failures; naive retries cause outages.

- Retry only **idempotent** operations or operations protected by an idempotency key (Module 3). Retrying a payment charge or job completion without one can duplicate effects.
- **Exponential backoff** spaces retries: 100 ms, 200 ms, 400 ms, ... capped. Add **jitter** (randomized delay, for example full jitter: `random(0, min(cap, base × 2^attempt))`) so clients don't retry in synchronized waves.
- Limit attempts, total time, and retry proportion (a **retry budget**: retries ≤ 10–20% of total requests). Once the budget is exhausted, fail fast rather than amplify load.
- Retry at **one** layer. If the client, gateway, load balancer, service, and SDK each retry three times, a request can turn into `3^5 = 243` attempts — a retry storm and metastable failure that continues after the trigger is gone.
- Don't retry clearly non-transient errors (validation 4xx, auth failures after refresh, not-found). Fix the cause.

### Circuit breakers, bulkheads, load shedding, backpressure

- **Circuit breaker:** after repeated failures to a dependency, stop calling it for a cooldown (open), then allow limited probes (half-open) and close when healthy. This fails fast and gives the dependency room to recover. Distinguish per-dependency and per-tenant breakers.
- **Bulkhead:** isolate resource pools by dependency or tenant (separate thread pools/connection pools/queue partitions) so one slow dependency cannot consume all capacity. Also isolates noisy tenants.
- **Load shedding / admission control:** when overloaded, reject excess requests quickly with a clear error (429/503 + Retry-After) and prioritize critical traffic (for example, checkout over recommendations). Serving fewer users successfully beats failing everyone slowly.
- **Backpressure:** bounded queues; when full, slow producers or reject work instead of growing memory until crash. Autoscaling consumers on queue age/depth is a feedback loop; unbounded queues hide overload until latency is terrible.
- **Graceful degradation:** define reduced-function modes (serve cached catalog, disable recommendations, queue write for later, read-only mode) with explicit product decisions. Degradation should be tested, not improvised.

### Tail latency and hedged requests

At scale, a small slow fraction dominates p99. Causes include queueing behind a slow request on the same worker, garbage collection, cold caches, and network variance. Mitigations: reduce head-of-line blocking, isolate pools, keep headroom, and (for safe idempotent reads) send a duplicate request to another replica after p95 latency and take the first response (**hedged request**), with a limit on extra load.

---

## 5. Messaging and asynchronous reliability

Queues and logs decouple producers from consumers, absorb bursts, and turn failures into delayed work rather than failed requests.

- **Queue (work distribution):** each message is processed by one consumer; competing consumers share the backlog.
- **Pub/sub (fan-out/events):** each subscriber gets its own copy; subscribers can be independent, so one slow consumer does not steal messages from another.
- **Log/stream (ordered partitions):** append-only, retention, replay from offsets; ordering is usually per partition, not global. Consumers track offsets, so replay and lag are first-class.

**Delivery and acknowledgment mechanics:**

- **Ack after success.** If the consumer crashes before acking, the message is redelivered (**at-least-once**). If it acks before processing, a crash loses it (**at-most-once**). Default to at-least-once + idempotent consumer.
- **Visibility timeout / lease / ack deadline:** the message becomes visible again if not acknowledged in time. If it is shorter than processing time, a slow job gets delivered twice while still running. Either extend the lease/heartbeat for long jobs (with fencing) or set it longer than the p99 processing time; design for duplicates regardless.
- **Dead-letter queue (DLQ):** after N attempts or an expiry, move poison messages aside. Store failure reason, attempt count, and original payload metadata; alert on DLQ growth; provide an audited replay path. A DLQ that no one watches is just a graveyard.
- **Poison messages:** malformed or permanently failing inputs. Validate early, classify retryable vs terminal failures, and send terminal failures to the DLQ promptly instead of burning retries.
- **Ordering:** don't rely on global order unless the system guarantees it. If order matters, use a partition/shard key (for example, `job_id`) so related messages stay in order; consumers must still handle out-of-order/idempotency across other boundaries.
- **Backlog:** consumer lag (oldest message age, depth) is an operational SLI. A growing backlog can be healthy during a burst or a failure if it never drains; tie it to a freshness SLO.
- **Outbox and sagas** (Module 3) connect database transactions to messaging without dual-write anomalies.

**Worker pool sizing intuition:** if jobs arrive at rate λ and each takes W seconds, average concurrency is λ × W (Little's Law, Module 8). For bursts, queue and add consumers, but check that downstream databases/APIs can absorb the increased concurrency.

---

## 6. Consensus and coordination (what you need to know)

Some decisions must be made once for the whole cluster: who is leader, what the current configuration is, who owns a lease. Consensus protocols (Raft, Paxos-family) implement a **replicated log** where a majority quorum agrees on the order of entries.

- In a cluster of `N` voters, progress requires a majority `floor(N/2) + 1`; thus `N = 3` tolerates 1 failure and `N = 5` tolerates 2. Even-sized clusters do not add failure tolerance and usually add latency.
- A leader isolated from the majority cannot safely commit decisions. It may continue briefly under a lease, but once the lease expires it must stop; **fencing tokens** ensure stale leaders cannot overwrite newer state.
- Majority quorums crossing regions pay WAN round-trip latency. That is why coordination systems are used for small, critical metadata — configuration, membership, locks/leases, leader election — not high-volume application data.
- **Distributed locks are treacherous.** A lock that expires while a paused holder is still working allows two holders. Use fencing tokens or design for idempotency. Prefer systems that already implement consensus correctly over building a lock from caches or databases.
- Consensus gives **safety** (no two conflicting decisions) and **liveness when a majority is connected**. During a minority partition, a CP system may reject writes or reads; that is the CAP trade-off in practice.

For application architects, the main takeaways are: use managed coordination for leader election only when needed, avoid splitting state across two systems that both think they own it, and make every operation idempotent so an old leader's delayed action cannot corrupt state.

---

## 7. Backup, disaster recovery, and continuity

**RPO (Recovery Point Objective):** how much data you can afford to lose, measured in time. **RTO (Recovery Time Objective):** how long you can afford to be unavailable. Both are business decisions; architecture follows.

- **Backups** are independent copies for recovery from deletion, corruption, ransomware, and failed migrations. **Replication** is for availability and failover; it propagates bad changes. Use both.
- **Snapshots** may be crash-consistent; ensure application consistency via quiescing or logs. **PITR** uses base backup + continuous log archive (Module 3).
- **3-2-1-style discipline:** at least three copies, on two media/platforms, with at least one offsite/off-account and ideally immutable/air-gapped for ransomware. Encrypt backups and protect the keys separately; test that a restore works without production access.
- **Restore, don't just back up.** A backup is unproven until a restore drill measures how long it takes and whether application consistency holds. Automate restores periodically and audit them.

### Disaster recovery strategies

Illustrative ranges only; real numbers depend on architecture and automation.

| Strategy | How it works | Typical RTO | Typical RPO | Relative cost / complexity |
|---|---|---|---|---|
| **Backup & restore** | Restore backups into a new environment | Hours–days | Hours | Lowest |
| **Pilot light** | Minimal core (data replication, network, IAM, IaC) running in DR; scale up on disaster | Tens of minutes–hours | Minutes | Low–medium |
| **Warm standby** | Scaled-down but functional copy of the full stack running in DR; scale up and shift traffic | Minutes | Seconds–minutes | Medium–high |
| **Active-active (multi-region)** | Both regions serve traffic; data replicated with conflict handling | Near zero (seconds) | Near zero (depends on replication) | Highest; hardest data consistency |

Notes:

- **Backup & restore** is not a DR strategy for tight RTOs: provisioning accounts, quotas, keys, and data takes time. Test it anyway; it is your last line of defense.
- **Pilot light** requires that IaC, identities, network routes, DNS, secrets, and dependent services already exist in DR. Otherwise it becomes "backup & restore with optimism".
- **Warm standby** doubles fixed costs (scaled down) and needs replication monitoring. Decide whether the standby can actually handle peak traffic after scale-up or must be sized for it.
- **Active-active** is a data problem first. If writes happen in both regions, you need conflict resolution or a single-writer-per-key/region scheme, plus idempotent client retries. DNS/global routing is the easy part.
- **Static stability** applies to DR: failover should not require the control plane in the failing region. Pre-provision identities, routes, certificates, and keys; use runbooks tested by game days.
- Include non-obvious dependencies: **DNS TTLs and resolver caches, certificates, encryption keys, quotas/limits, IP ranges, third-party APIs, observability, on-call access, and communication channels**. Failback can be harder than failover; plan it.

---

## 8. Incident management and learning

- **Severity levels** reflect user impact and scope; they determine who is paged, how often stakeholders hear updates, and whether a formal postmortem is required.
- **Roles:** an incident commander (coordinates, doesn't debug), operations responders, a communications lead (updates users/stakeholders), and a scribe for the timeline. In small teams, one person may hold multiple roles, but name them.
- **During an incident:** mitigate first (roll back, disable a feature, shed load, fail over, increase timeout), then diagnose. Keep a timestamped log of actions. Communicate on a cadence even when there is nothing new. Preserve evidence before destructive cleanup.
- **Blameless postmortems** focus on systems and conditions, not individuals. Include impact (with SLI/error budget numbers), timeline, detection, contributing factors, what went well, and action items with owners, due dates, and priority. "Human error" is not a root cause; ask which guardrails made the mistake easy and undetected.
- **Error budget policy** should trigger concrete responses; otherwise budgets are just dashboards.
- **Toil and capacity:** repetitive manual operations consume reliability. Automate runbooks, keep headroom for failover and recovery, and check capacity before scaling events. Progressive delivery (canaries, feature flags) limits blast radius from changes.
- **Game days:** deliberately inject a failure (kill a worker, break a dependency, restore a backup, fail over DNS) in a controlled way and measure detection and response. Never inject chaos in production without explicit safety controls, blast-radius limits, and an abort plan.

---

## 9. Go deeper

### 9.1 Retry amplification arithmetic

If three independent layers each retry three times on failure, one user action can generate `3 × 3 × 3 = 27` backend attempts. Under overload, each failed attempt makes the next round more likely to fail — a positive feedback loop. Mitigate with deadlines, backoff + jitter, retry budgets, and retrying at the outermost layer that understands idempotency. A circuit breaker at the caller stops a dependency from being hammered; load shedding at the dependency protects itself.

### 9.2 Graceful degradation design

List user journeys and decide, for each dependency failure, what still works: read-only catalog, cached prices with a freshness warning, accepting orders into a queue, disabling recommendations, or rejecting low-priority traffic. Define **how the user is told** about reduced service. Untested degradation modes are usually broken; test them in game days.

### 9.3 Cell-based architecture (preview of Module 8)

To contain blast radius, partition the service into independent **cells** (by tenant, region, or shard), each with its own capacity and dependencies, behind a thin routing layer. A failure or bad deploy in one cell affects only its tenants. The cost is routing complexity and rebalancing tenants ("shuffle sharding" reduces the chance that two bad tenants share a cell).

### 9.4 Operational readiness review

Before launch, ask: What are the SLOs and alerts? Who is on call? What are the dashboards and runbooks? How do we roll back? What are the dependencies and their limits? How do we restore data? What is the DR plan and when was it last tested? What are the quotas and headroom? How do we rotate credentials? What are the known failure modes and degraded modes? This is part of architecture, not paperwork after it.

---

## 10. Common misconceptions

- **"High availability means no downtime."** It means fewer and shorter user-visible failures within a budget. Every system can fail; the question is blast radius and recovery.
- **"The broker gives exactly-once, so we're safe."** End-to-end effects still require idempotency, especially with external side effects and multiple systems.
- **"Retries improve reliability."** Only with idempotency, backoff/jitter, deadlines, and limits; otherwise they amplify failures and overload.
- **"Our replicas are our DR plan."** Replicas share config/data mistakes and may be in the same region. Backups and tested restores are still required.
- **"Average latency is fine."** Tail latency shapes user experience and timeouts; p95/p99 and error budgets matter more.
- **"More nines are always better."** Reliability has a cost and a user-perceived ceiling; beyond it, money is better spent elsewhere.
- **"Multi-region fixes disaster recovery."** Without data consistency, traffic management, static stability, and drills, it just distributes the outage (and the bill).
- **"Postmortem means finding who broke it."** It means finding what made the failure possible, hard to detect, and slow to mitigate.

---

## 11. Checkpoint

Save your answers as `M6` in your notes.

### Task A — SLO specification

For JobRunner, define at least three SLIs/SLOs over a 30-day rolling window:

1. API availability (define "valid request" and "good").
2. API latency (as a ratio, not an average).
3. Async job freshness/completion (from accepted submission to terminal result).
4. Optional: correctness (duplicate logical side effects).

For each: SLI formula, SLO target, why the target is appropriate for users, the error budget in minutes or failed events, and one multi-window burn-rate alert (short + long window). Then write a 3-line **error budget policy** describing what happens at 50% and 100% budget consumption.

### Task B — Failure analysis matrix

For each scenario, state user impact, detection signal, immediate mitigation, and a design change that prevents or limits it.

1. The database primary fails; automated failover takes 90 seconds; async replicas were 10 seconds behind.
2. The queue visibility/ack deadline is 30 seconds, but 1% of jobs take 90 seconds.
3. A third-party API's p99 latency rises from 100 ms to 8 seconds; the API service calls it synchronously with no timeout; worker threads are a fixed pool.
4. Client, load balancer, and service SDK each retry 3 times; the downstream database is already saturated.
5. A bad config change makes an idempotency check return "not processed" for every duplicate. What could users see, and what would you check?

### Task C — Retry budgets, backoff, and deadlines

A request handler has a 1.5-second budget. It calls Service A (p99 200 ms) and Service B (p99 300 ms) sequentially. Service B starts failing with 2% transient 503s.

1. If the handler retries B up to three additional times (four attempts total) with no backoff, what is the worst-case B time and total handler time? Can it exceed the user's deadline once tail latency or client overhead is included? What deadline should each call receive?
2. Write retry pseudocode using exponential backoff with full jitter, a 2-attempt retry cap, and a deadline check before each attempt. Only idempotent reads are retried.
3. Explain why retrying the same call at the gateway layer and the SDK layer is dangerous, using the `3^3` arithmetic for three layers that each retry three times.

### Task D — Disaster recovery design

JobRunner has a 1 TB primary database, 2 TB of object storage, a queue, and infrastructure defined in IaC. The business asks for **RTO ≤ 30 minutes and RPO ≤ 5 minutes** for a regional outage.

1. Choose a DR strategy (backup & restore, pilot light, warm standby, active-active). Justify the choice and estimate the relative cost versus single-region multi-AZ.
2. List what must already exist in the DR region for the RTO to hold (at least seven items across data, identity, network, routing, keys, IaC, and operations).
3. Write a test plan for a restore/failover game day, including success criteria, blast-radius controls, and how you measure actual RTO/RPO. Include how you fail back.
4. Why is "we have cross-region async replication" not a complete RPO answer? What could raise actual data loss beyond the replication lag?

### Task E — Blameless postmortem

At 10:00 a deploy shortened the queue visibility timeout from 180 s to 10 s while a new image-processing step made jobs take about 30 s. Duplicate deliveries began at 10:05. The only alert was "worker CPU > 90%". On-call scaled workers from 10 to 40 at 10:20, saturating the database; API errors reached 8% for 15 minutes. The change was rolled back at 10:40, and duplicates stopped at 10:45.

Write a short postmortem: impact (in user terms), detection, timeline, contributing factors (at least 4, not "human error"), what went well, what didn't, and 5 action items with owner roles and priority. Include one action that improves detection and one that prevents recurrence structurally.

### Self-check

A strong answer:

- Defines SLIs as ratios of good/valid events, measures user outcomes, computes 99.9% error budget as ~43.2 min of full outage or 0.1% of events (1,000 failures per million), and writes burn-rate alerts using both short and long windows. Error budget policy is concrete and pre-agreed.
- Diagnoses each scenario: (1) impact within 90 s + up to 10 s data loss on failover; mitigate read-only/retry/failover; improve with sync/quorum for critical writes or lower measured RPO, tested failover; (2) duplicate processing because lease expires before completion → idempotent worker + longer/extended visibility timeout; (3) slow dependency exhausts threads → timeout, circuit breaker, bulkhead, mock/fail-open degradation; (4) retry storm → single-layer retries, jittered backoff, retry budgets, load shedding; (5) duplicate effects or missing idempotency records → check dedupe store, invariant/unique constraints, DLQ, restore.
- Computes sequential worst case: four B attempts × 300 ms = 1.2 s, plus A's 200 ms = 1.4 s, leaving only 0.1 s of the 1.5 s budget for overhead and tail latency; sets per-call timeouts from the remaining deadline, writes correct full-jitter backoff `sleep = random(0, min(cap, base * 2^attempt))`, and notes retries happen only when time remains and the operation is idempotent.
- For Task D, chooses warm standby (or a strongly justified pilot light with automation) for 30 min/5 min, lists DR network/subnets, IAM/break-glass, DNS/global routing, key/secret replicas, pre-created DB/compute capacity or IaC that works without the failed region's control plane, replicated data/object copies, quotas, tested runbook/on-call. Notes async replication lag, queue/outbox data not yet in DB, unreplicated object writes, failed backup logs, and DNS/cache behavior can exceed RPO. Tests measure timestamped write loss and time to restore service; includes failback.
- Postmortem is blameless and systemic: identifies unsafe default/config validation gap, missing contract test on queue timeout, alerting on causes not symptoms, autoscaling that ignored downstream capacity, manual emergency response needing guardrails; action items are specific with owners and priorities.

---

## 12. Key terms

**SLI / SLO / SLA** · **error budget** · **burn rate** · **observability** · **metric / log / trace** · **cardinality** · **tail latency** · **timeout / deadline propagation** · **idempotency** · **exponential backoff with jitter** · **retry budget / retry storm** · **circuit breaker** · **bulkhead** · **load shedding** · **backpressure** · **graceful degradation** · **ack / visibility timeout** · **dead-letter queue** · **consumer lag** · **quorum** · **fencing token** · **RPO / RTO** · **pilot light / warm standby / active-active** · **static stability** · **blameless postmortem** · **game day**

## 13. Going deeper (optional)

- *Site Reliability Engineering* (Google SRE Book): SLOs, error budgets, alerting on SLOs, postmortem culture, handling overload, cascading failures. Free online.
- *The Site Reliability Workbook*: practical SLO worksheets, canarying, postmortem examples, and error-budget policies.
- Marc Brooker's writing on timeouts, retries, backoff, and jitter; AWS Architecture Blog posts on exponential backoff and jitter, and timeouts/retries/backoff.
- Kleppmann, *Designing Data-Intensive Applications*: replication lag, consensus, and distributed system trouble.
- "Exponential Backoff and Jitter" (AWS Architecture Blog) and Google's SRE Workbook chapters on "Postmortem Culture" and "Managing Incidents".

---

[← M5 — Identity, Security, and Trust](m05-identity-security-and-trust.md) · [M7 — Automation, IaC, and Platform Engineering →](m07-automation-iac-and-platform-engineering.md)
