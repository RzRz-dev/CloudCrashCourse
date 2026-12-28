# Part I Design Review — Capstone Brief

**Part I · Integration exercise** · ~2 hours (plus thinking time)
[← Part I overview](README.md) · [M8](m08-architecture-economics-and-governance.md)

> **Core question:** Can you design and defend JobRunner before writing any cloud code — with explicit trade-offs, identities, failure behavior, SLOs, and costs?

This is the bridge between theory and practice. You will spend a couple of hours producing a concise **capstone brief** that becomes the blueprint for Part II (local labs) and Part III (four provider implementations). You are not expected to get every detail "right"; you are expected to make your assumptions visible and defend your choices.

Keep the brief in your notes or under `work/` in your own repo. Do not commit a completed solution to this course repository unless you want to share it.

---

## 1. The shared system: JobRunner

**What it does**

- A user submits a job with an optional file attachment through an HTTPS API and receives a job ID.
- Attachments, job metadata, and results are stored durably.
- A worker processes the job asynchronously and produces a deterministic result (for example, a checksum and metadata JSON). To simulate work and make retries observable, the processing step has a configurable delay (for example, 2 seconds baseline, up to 30 seconds in failure tests).
- Failed jobs retry with backoff. Jobs that cannot succeed go to a dead-letter path with a reason and can be replayed.
- Processing is **idempotent**: retries and duplicate deliveries must not create duplicate logical side effects.
- A status endpoint reports job state (`queued`, `processing`, `completed`, `failed/dead-lettered`) and result location.

**Baseline assumptions for design and costing**

| Dimension | Baseline assumption |
|---|---|
| Jobs | 100,000 jobs/month (~3,300/day; ~0.04 jobs/s average) |
| Burst | Up to 20 submissions/s for 5 minutes (6,000 jobs), a few times per month |
| Attachments | Average 2 MB, max 25 MB; stored in object storage |
| Results | Average 5 KB JSON, stored in object storage |
| Retention | Attachments and results kept 90 days in hot storage, then deleted (unless a legal hold exists) |
| API traffic | 1,000,000 requests/month (submissions + status polling) |
| Processing | Configurable delay; 2 s average baseline; p99 job duration ≤ 30 s |
| Database | Small relational metadata store (jobs, idempotency keys, attempts, outbox), starts around a few GB and grows slowly |
| Queue | ~110,000 messages/month including ~10% retries; at-least-once semantics |
| Network | ~10 GB/month internet egress; provider-service traffic should use private endpoints where practical |
| Logs/metrics | ~5 GB/month logs, 30-day retention; traces sampled; SLO dashboards and alerts |
| Region | One region for the first release; three AZs where the provider supports it |
| Availability goal | 99.9% API availability (rolling 30 days) |
| Latency goal | 99% of valid API requests complete in < 500 ms |
| Freshness goal | 99% of accepted jobs reach a terminal state within 5 minutes; 99.9% within 15 minutes |
| Data recovery | RPO ≤ 5 minutes; RTO ≤ 60 minutes for restore after data loss/corruption |
| Environment | Personal sandbox with budget alerts, MFA, no long-lived keys, teardown after sessions |

**Explicitly out of scope for the first release** (name them as non-goals, not as accidental omissions): multi-region active-active, a polished frontend, user-facing OIDC sign-up/login beyond a simple API authentication mechanism, billing, malware scanning of uploads, and compliance certification. Identity for workloads and least-privilege cloud access are **in scope** even though end-user account management is simple.

**Constraints that apply to every implementation**

- Infrastructure only through IaC (aside from a minimal bootstrap).
- No static cloud credentials in code, config, images, logs, or state; use workload identity and a secret manager.
- Database and worker are private; only the HTTPS ingress is public.
- Every deployment includes dashboards, alerts, a budget alarm, a measured restore drill, and clean teardown evidence.
- The same acceptance tests from the course plan must pass on all four providers.

---

## 2. Deliverables

Produce a **brief of roughly 3–6 pages** (diagrams and tables count) containing:

1. **Context, goals, non-goals, assumptions** — including anything you changed from the baseline and why.
2. **Architecture diagrams** — context, deployment topology, request path, and failure path. Label trust boundaries and failure domains.
3. **Requirements and acceptance criteria** — functional plus reliability, security, and cost requirements with measurable checks.
4. **Identity and authorization table** — every human and machine identity, its authentication method, permissions, resource scope, conditions, and credential lifetime.
5. **Data design** — entities, source of truth, store choices, consistency requirements, idempotency key and deduplication design, ordering, retention, deletion, backup/PITR, RPO/RTO, restore test plan.
6. **Network and exposure design** — CIDR plan, subnets by AZ, ingress path, egress paths, private endpoints, firewalls, TLS termination, DNS, and what is intentionally not exposed.
7. **Reliability design** — SLI/SLO table, error budget policy, failure matrix, timeouts/retries/backoff, queue ack/visibility/DLQ policy, degraded modes, capacity/burst plan, and a restore/failover runbook outline.
8. **Security threat model** — assets, trust boundaries, top 6–10 threats (use STRIDE), preventive and detective controls, residual risk, destructive/admin access controls.
9. **Delivery and operations design** — repo/state layout, environments, CI/CD and GitOps flow, artifact/provenance controls, observability and runbooks, budget guardrails, teardown routine.
10. **Cost model** — provider-neutral cost drivers, formulas, unit economics, break-even comparisons where relevant, top three cost risks, and guardrails.
11. **ADRs** — at least four decisions using the format from [M8](m08-architecture-economics-and-governance.md), including alternatives considered and reversal triggers. Suggested topics: queue vs database polling; container vs function for API/worker; single-region multi-AZ vs multi-region; idempotency/dedupe mechanism; managed vs self-managed database; IAM/identity approach.
12. **Open questions and Part III mapping** — capabilities (not product names yet) you will map to each provider, plus anything you need to verify in provider documentation before building.

---

## 3. Brief template

Copy and fill in. Delete prompts once answered; do not leave placeholders in the final version.

```markdown
# JobRunner Capstone Brief — [Your name / date]

## 1. Context, goals, non-goals, assumptions
- Problem and primary user:
- Goals (measurable):
- Non-goals:
- Assumptions / deltas from baseline:

## 2. Architecture
### Context diagram
### Deployment topology (region / AZ / subnets / trust boundaries)
### Happy-path request flow
### Failure-path flows (queue retry + DLQ, worker crash, DB restore)

## 3. Requirements and acceptance criteria
| ID | Requirement | Verification |
|---|---|---|

## 4. Identity and authorization
| Principal | Type | Authenticates via | Allowed actions | Resource scope | Conditions / lifetime | Credential storage |
|---|---|---|---|---|---|---|

## 5. Data design
| Data | Source of truth | Store | Consistency / freshness | Retention / deletion | Backup / restore |
|---|---|---|---|---|---|
- Idempotency key and dedupe flow:
- Outbox / event publication flow:
- RPO / RTO and restore test steps:

## 6. Network and exposure
- CIDR plan and subnets:
- Ingress path (DNS → edge → LB → app):
- Private provider access and egress:
- Firewall/segmentation rules:
- TLS termination and certificate ownership:

## 7. Reliability
| SLI | Definition (good / valid) | SLO | Window | Error budget | Alert |
|---|---|---|---|---|---|
- Error budget policy:
- Failure matrix:
| Failure | User impact | Detection | Mitigation | Prevention / design change |
|---|---|---|---|---|
- Timeout/retry/DLQ policy:
- Capacity and burst plan:
- Restore/failover runbook outline:

## 8. Security threat model
| Trust boundary | Threat (STRIDE) | Preventive control | Detective control | Residual risk |
|---|---|---|---|---|

## 9. Delivery and operations
- Repo and state layout:
- Environments and promotion:
- CI/CD, identity, artifact verification:
- Dashboards, alerts, runbooks:
- Budget guardrails and teardown:

## 10. Cost model
| Cost driver | Unit | Fixed/variable | Formula | Price source (to verify) |
|---|---|---|---|---|
- Baseline monthly estimate range:
- Unit cost: $ per 1,000 jobs (at baseline and 10× baseline):
- Top 3 cost risks and guardrails:

## 11. ADRs
- ADR-001 ...
- ADR-002 ...
- ADR-003 ...
- ADR-004 ...

## 12. Open questions and provider mapping
| Capability needed | AWS (later) | Azure (later) | GCP (later) | Huawei Cloud (later) | Open question |
|---|---|---|---|---|---|
```

---

## 4. Example of the quality bar

Weak statements are vague and unfalsifiable. Strong statements name the mechanism, the failure response, and how you will verify it.

| Weak | Strong |
|---|---|
| "Use a queue for reliability." | "The API writes the job row and an outbox event in one database transaction. A relay publishes to the queue at least once. The worker dedupes on `job_id` + attempt key, acks only after committing the result marker, and after 5 failures marks the job failed and routes it to the DLQ. A DLQ alert pages after 5 minutes; replay is an audited admin action." |
| "Use IAM roles for security." | "The API workload can insert/update only the `jobs` and `outbox` tables and put objects only under `incoming/`. The worker can read `incoming/`, write `results/`, update job status, consume from one queue, and decrypt only the application key via a grant restricted with encryption context. Neither can read secrets for the other or change IAM." |
| "We'll be highly available." | "API replicas span three AZs; the database uses multi-AZ failover; object storage is regional; the queue is redundant across AZs. SLO 99.9% of valid API requests succeed; alert when burn rate exceeds 14.4× over 1 hour confirmed over 5 minutes and when the monthly budget is 50% consumed." |
| "We'll back up the database." | "Automated backups + continuous log archive give RPO ≤ 5 minutes. Quarterly restore drill restores to a new instance, validates row counts/checksums for the last hour, and records restore time against RTO ≤ 60 minutes. Backups are in a separate account/region with retention and access separate from production." |
| "We'll monitor costs." | "All resources carry `app=jobrunner`, `env`, and `owner` tags; the budget alarm is set before deployment; our unit-cost target is $X per 1,000 jobs, tracked from provider cost exports. Object-storage access uses a private endpoint to avoid NAT data-processing and egress charges." |

Use this bar in the rubric below.

---

## 5. Rubric (self-review and peer review)

Score each criterion **0, 1, or 2**:

- **0 — Missing or generic:** hand-wavy, untestable, contradictions unaddressed.
- **1 — Adequate:** present and mostly reasonable, with some gaps or unverified claims.
- **2 — Strong:** specific, internally consistent, failure-aware, measurable, and honest about trade-offs and residual risk.

| # | Criterion | 2 means... |
|---|---|---|
| 1 | Problem, scope, assumptions | Clear goals, non-goals, baseline deltas, and constraints |
| 2 | Architecture coherence | Diagrams match the text; flows show data, trust boundaries, and failure domains |
| 3 | Data correctness | Source of truth, idempotency, outbox/queue flow, ordering, deletion, backup/PITR, and restore test are concrete |
| 4 | Failure behavior | Failure matrix covers dependency slowness, crash, duplicates, AZ loss, bad config; degraded modes are defined |
| 5 | Network and trust boundaries | CIDR/subnets/routes/ingress/egress/private access/TLS match the flows; no accidental public exposure |
| 6 | Identity and least privilege | Full identity inventory; scoped workloads; short-lived credentials; scoped CI; admin/break-glass controls; escalation paths considered |
| 7 | Reliability and operations | SLIs/SLOs are user-facing and measurable; burn-rate alerts; error budget policy; runbooks and restore drill |
| 8 | Delivery and supply chain | State layout, bootstrap, pipeline identities, artifact verification, promotion, migration/rollback are defined |
| 9 | Economics and sustainability | Cost drivers and formulas are explicit; unit cost, break-even, guardrails, and region/carbon trade-offs considered |
| 10 | Decisions and testability | ADRs include alternatives/consequences; acceptance criteria and open questions are verifiable |

**Total: 20.** Pass bar: **≥ 16**, with **no 0** in criteria 3, 5, 6, or 7. A "1" in those areas should come with a concrete open question and a plan to resolve it before deploying.

---

## 6. Design review questions (answer without notes)

1. Draw the happy path from browser to result. Where does authentication happen at each hop, and where does authorization happen?
2. What happens if the worker crashes after writing the result object but before marking the job complete? After acknowledging the message but before writing the result?
3. What happens if the API process dies after committing the job row but before publishing the message? Why is your design safe against that?
4. The database is restored to five minutes ago. What is the state of jobs that were accepted and processed in those five minutes? Is that acceptable given your RPO, and how are users affected?
5. Walk through a burst of 20 submissions/s for five minutes. What saturates first? How many workers do you need, and what happens to API latency?
6. Which failure domains does your design survive? What is the blast radius of an AZ failure, a bad deploy, and a compromised worker identity?
7. Which single credential compromise would be worst, and what stops it from becoming a full account takeover?
8. Why did you choose containers vs functions vs VMs for the API and worker? What would make you reverse that decision?
9. What is your cost per 1,000 jobs at baseline and at 10×? Which cost grows nonlinearly, and what would you re-architect first?
10. Where are your backups, encryption keys, and Terraform/OpenTofu state? Who can delete or decrypt them?
11. What is your rollback plan for an app change and for a schema migration? What can't be rolled back?
12. Which provider-specific capabilities do you expect to use, and which choices keep your data and core logic portable? What lock-in do you accept knowingly?

**Red flags:** "the cloud handles it", an identity table missing CI or break-glass, no DLQ replay path, retries without idempotency, SLOs expressed as CPU thresholds, an RTO with no measured restore, unexplained wildcards in permissions, a cost estimate with no units, "multi-region" with no data replication story, or diagrams that show a public database.

---

## 7. Sign-off and use in Parts II–III

Before moving on:

- [ ] I scored at least 16/20 and have no zero in criteria 3, 5, 6, or 7 (or I recorded an open question and a resolution date).
- [ ] Every diagram matches the tables and text.
- [ ] At least four ADRs exist, each with alternatives and reversal triggers.
- [ ] I have a concrete restore-drill plan and acceptance tests.
- [ ] I have a provider-neutral cost model with formulas and price-source placeholders.
- [ ] I know which decisions Part II labs will validate (local proofs) and which require Part III provider documentation.

As you build in Part II and Part III, keep the brief alive: when reality contradicts it, write a new or superseding ADR rather than silently diverging. The brief is not a prediction to obey; it is a thinking tool that makes surprises informative.

---

[← M8 — Architecture, Economics, and Governance](m08-architecture-economics-and-governance.md) · [Part I overview](README.md)
