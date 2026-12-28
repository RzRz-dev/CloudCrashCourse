# Cloud Crash Course: From First Principles to Real Clouds

> **Main goal:** Build a durable, provider-independent mental model of cloud computing, then prove it by designing, building, securing, observing, breaking, restoring, and costing one realistic system — first with local open-source primitives and then on AWS, Microsoft Azure, Google Cloud, and Huawei Cloud — so that you can learn any cloud provider quickly and make deliberate trade-offs instead of memorizing service names.

This is a **compact but deep** course: 8 theory modules, 6 hands-on labs, and a single capstone implemented on four providers. It is designed to be finished, not to cover every service in existence.

## Start here

- **[Part I — Theory: Provider-Independent Mental Models](01-theory/README.md)** — available now: 8 modules plus the capstone design review.
- **Part II — Provider-Independent Labs** and **Part III — Provider Tracks** are not yet published in this repository. The plan below defines what they will contain.

---

## 1. What "done" looks like

By the end of the course, you should be able to:

1. **Explain** cloud architecture from first principles: control planes vs data planes, isolation, distributed state, consistency, networking, identity, reliability, and economics.
2. **Design** a non-trivial system on paper with explicit choices, rejected alternatives, failure modes, SLOs, and cost drivers.
3. **Build** the system locally using provider-independent open-source tools and Infrastructure as Code.
4. **Deploy** the same system on AWS, Azure, Google Cloud, and Huawei Cloud using each provider's native identity, networking, compute, storage, messaging, and observability services.
5. **Operate** it: instrument it, define an SLO, inject a failure, restore data, handle a bad message, and write a short postmortem.
6. **Govern** it: use short-lived identities, keep secrets out of code, set budget guardrails, estimate cost, destroy cleanly, and verify nothing was left behind.
7. **Transfer** the knowledge: open an unfamiliar provider's documentation and map its services onto your mental model within hours.

**Final proof of completion:** a portfolio repo, four working provider implementations passing the same acceptance tests, a cross-provider comparison write-up, and a 30-minute walkthrough of the system and its trade-offs without notes.

**Not the goal:** certification cramming, memorizing every cloud service, becoming an expert in one vendor's exam guide, or building a production-grade application. The capstone app stays intentionally small; the cloud architecture around it is the point.

---

## 2. Assumptions and course shape

- **Time:** roughly 90–100 focused hours. Suggested pace: **13 weeks at 7–8 hours/week**; an 8–9 week sprint at ~11–12 hours/week also works. Stretch Part III if you are new to Linux, Git, or Infrastructure as Code.
- **Prerequisites:** comfort with a terminal, Git, and one programming language; basic familiarity with HTTP, DNS, databases, and Linux is helpful. A short refresher is enough if any gap exists.
- **Budget:** local labs are free; the cloud portion uses small sandbox workloads with strict guardrails. Free tiers are not assumed — assume a small real bill and control it.
- **Core providers:** AWS, Microsoft Azure, Google Cloud, and Huawei Cloud. The first three are the broadest US-origin hyperscalers; Huawei Cloud is a major global hyperscaler with a strong presence in Asia-Pacific and growing regions in Latin America and Europe. Including it tests whether your mental model transfers beyond familiar Western providers. An optional fifth-provider challenge goes even further.
- **Core learning loop:** **Predict → Diagram → Build → Break → Explain → Record.** Every module and lab ends with a short note, diagram, or recorded explanation in your own words.

| Part | Focus | Format | Approx. time | Output |
|---|---|---|---|---|
| **I. Theory** | Provider-independent concepts, taken beyond the basics | 8 modules + design review | ~24 h | Explain-back notes, diagrams, capstone paper design |
| **II. Neutral practice** | Concepts made concrete with local/open-source tools | Setup + 6 labs | ~28 h | 6 reproducible labs, each with a failure exercise |
| **III. Real providers** | Same workload, four implementations | 4 provider tracks + comparison | ~38–42 h | AWS, Azure, GCP, and Huawei Cloud implementations + comparison |

---

## 3. Part I — Theory: provider-independent mental models

Each module should take about 2–3 hours: study the ideas, draw the system, answer the checkpoint, and record what still feels unclear. Do not learn product names yet.

### M1. The cloud as a system

- **Core:** Cloud as an API-driven pool of shared resources; IaaS/PaaS/SaaS and public/private/hybrid; **control plane vs data plane**; multi-tenancy and isolation; elasticity vs scalability; regions, zones, and failure domains; shared responsibility model; CapEx → OpEx and unit economics.
- **Go deeper:** Account/project/tenant hierarchy and landing zones as guardrails; SLAs vs SLOs and why you must still design for failure; lock-in as a spectrum (data, skills, APIs, operations); lift-and-shift vs cloud-native; why "someone else's computer" misses the distributed-system and business-model parts.
- **Checkpoint:** Draw the request path and control/data planes for one managed service. Name three failure domains and three cost drivers.

### M2. Compute, isolation, and scheduling

- **Core:** Hypervisors and VMs; containers via namespaces/cgroups; microVMs; serverless/FaaS and scale-to-zero; orchestration and scheduling; autoscaling (horizontal/vertical, metric choice, cold starts); stateless vs stateful workloads; immutable infrastructure; instance lifecycle.
- **Go deeper:** Isolation strength vs startup time vs density; gVisor/Firecracker-style sandboxes; WASM and edge runtimes; bin-packing and noisy neighbors; spot/preemptible capacity and interruption handling; FaaS concurrency and cold-start behavior; Kubernetes as a **reconciliation pattern**, not just a product.
- **Checkpoint:** Choose VM, container, or function for three workloads and defend the choice on isolation, startup, state, cost, and operational burden.

### M3. Data, state, and consistency

- **Core:** Block vs file vs object storage; durability vs availability vs backup; replication vs erasure coding; caching and invalidation; consistency spectrum (strong, eventual, read-your-writes, monotonic reads); ACID and isolation levels; sharding/partitioning; distributed transactions; logs and event streams.
- **Go deeper:** Quorums (R + W > N); CAP and PACELC as trade-off heuristics rather than laws; replication lag anomalies; 2PC vs sagas vs transactional outbox; schema evolution; retention, versioning, lifecycle, and tiering; OLTP vs OLAP vs lakehouse; data gravity; CRDTs as an optional excursion.
- **Checkpoint:** Pick storage and consistency for a payments ledger, a social feed, and image uploads. Explain what breaks under partition, latency, and node loss.

### M4. Networking in the cloud

- **Core:** CIDR, subnets, routes, NAT; virtual networks/SDN; stateful security groups vs stateless ACLs; L4 vs L7 load balancing; DNS and TTL; TLS termination and mTLS; reverse proxies/API gateways; private endpoints, VPNs, and dedicated links; CDN and edge caching.
- **Go deeper:** Anycast and global load balancing; overlay networks and service mesh; egress and cross-zone traffic economics; connection draining and retry storms at the proxy; DNS failover; BGP peering (conceptual); eBPF/Cilium as an optional look at modern datapath tooling.
- **Checkpoint:** Trace a packet from browser to private database. Mark TLS termination, identity boundaries, failure points, and where traffic costs money. Explain three ways to expose an application publicly and privately.

### M5. Identity, security, and trust

- **Core:** Authentication vs authorization vs auditing; policy evaluation and deny precedence; RBAC vs ABAC; federation with SAML/OIDC; workload identity and short-lived credentials; least privilege; encryption in transit, at rest, and in use; KMS/HSM and envelope encryption; secrets management; zero trust.
- **Go deeper:** Confused deputy and privilege-escalation paths; policy-as-code; multi-tenant isolation boundaries; supply-chain security (SBOM, signing, provenance); threat modeling; key rotation and revocation; compliance, data residency, and sovereignty; confidential computing.
- **Checkpoint:** Threat-model the capstone. List every human and machine identity, replace standing credentials with short-lived identities, and write an authorization table.

### M6. Reliability, distributed systems, and operations

- **Core:** SLI/SLO/error budgets; observability signals (metrics, logs, traces, events) and their cost/cardinality; timeouts, retries with backoff and jitter, idempotency; circuit breakers, bulkheads, load shedding, backpressure; queues, visibility/lease timeouts, and dead-letter queues; backup vs replication; RTO/RPO; incident response.
- **Go deeper:** Why "exactly-once delivery" is mostly an application-level outcome; quorum, leader election, and split brain (conceptual); graceful degradation; multi-AZ vs multi-region patterns; chaos engineering and game days; blameless postmortems; telemetry sampling and pipelines.
- **Checkpoint:** Write an SLO, an alert, and a runbook for the capstone. Explain how a duplicate message, a slow dependency, and a lost database primary each affect users.

### M7. Automation, IaC, and platform engineering

- **Core:** Declarative desired state; idempotency; plan/apply; state and drift; Terraform/OpenTofu vs provider-native IaC; GitOps reconciliation; CI/CD; blue-green and canary releases; policy-as-code; platform engineering as a product with golden paths.
- **Go deeper:** Controllers and reconciliation loops; immutable artifacts and environment promotion; secrets in pipelines; module design and IaC testing; drift detection; artifact signing and provenance; separating platform concerns from application concerns.
- **Checkpoint:** Draw the commit-to-production flow with tests, policy checks, approval, deployment, and rollback. Explain what your system does when someone changes a resource by hand.

### M8. Architecture, economics, and governance

- **Core:** Architecture as trade-offs; patterns such as three-tier, asynchronous job processing, event-driven, cache-aside, static-first, cell-based, and strangler; correlated failure and availability math; multi-region active/passive vs active/active; migration strategies (the 6 Rs); FinOps allocation, showback/chargeback, unit cost, commitments, spot, idle and egress waste.
- **Go deeper:** Lock-in vs portability and data gravity; quotas as both safety and blast-radius controls; organization guardrails; sovereignty and sustainability/carbon-aware design; Architecture Decision Records (ADRs); when the "boring" choice is correct.
- **Checkpoint:** Produce a one-page ADR set, failure matrix, and cost hypothesis for the capstone. Defend two places where you deliberately chose the simpler option.

### Part I synthesis — paper design review (~2 h)

Before touching a cloud account, write a 2–3 page **capstone brief**: context diagram, request and failure flows, identity table, threat model, SLO, data/consistency choices, deployment topology, cost hypothesis, and 3–5 ADRs. This document becomes the blueprint for Parts II and III.

---

## 4. Part II — Provider-independent labs

**Rule:** Every lab runs locally with open-source tools, is reproducible from a clean checkout, includes at least one deliberate failure, and records evidence (diagram, commands, observations, and a short "what surprised me" note).

Suggested lab stack: Linux/WSL2, Podman or Docker, QEMU (optional), `kind` or k3s, OpenTofu, Kubernetes/Helm, Argo CD or Flux, PostgreSQL, MinIO, Redis, NATS JetStream, Caddy or HAProxy, OpenTelemetry, Prometheus, Grafana, Tempo/Jaeger, Loki, k6, Toxiproxy, Trivy, Conftest/OPA.

### Lab 0. Setup, repo, and guardrails (~1 h)

- Create one portfolio repo with folders for theory, labs, providers, capstone, and comparison.
- Install the toolchain; verify versions in a `README`.
- Create sandbox accounts/subscriptions/projects per provider later, but write the guardrail checklist now: dedicated sandbox identity, MFA, root locked, budget alerts, single region, no long-lived keys, teardown habit.
- **Deliverable:** reproducible setup notes and a guardrail checklist.

### Lab 1. A tiny cloud: compute and isolation (~2.5 h)

- Containerize one small app; inspect namespaces/cgroups; enforce CPU and memory limits; observe a noisy neighbor or resource starvation.
- Compare container vs VM (QEMU locally or a small VM) on isolation, startup, image size, and density.
- Rebuild the image immutably; run two replicas.
- **Deliverable:** comparison table and a control-plane/data-plane diagram.

### Lab 2. Private network and public edge (~3 h)

- Build an isolated network (Linux network namespaces + bridge + nftables, or container networks) with an app, a database, and a reverse proxy.
- Terminate TLS at Caddy/HAProxy; add DNS names and host/path routing; block application egress except what is required.
- Probe reachability from outside and between segments; test behavior when the proxy dies.
- **Deliverable:** topology diagram, packet walk, and reachability test results before/after controls.

### Lab 3. Data, durability, and consistency (~3 h)

- Run PostgreSQL, MinIO, and Redis. Enable object versioning and lifecycle rules; take a database backup and configure point-in-time recovery if feasible.
- Restore from backup after deleting data; measure actual restore time and data loss against a declared RTO/RPO.
- Demonstrate a cache invalidation bug and a replica-lag read anomaly; fix or document the mitigation.
- **Deliverable:** measured RTO/RPO, durability/consistency cheat sheet, and failure notes.

### Lab 4. Kubernetes, IaC, and GitOps (~4 h)

- Create a local cluster with `kind` or k3s. Deploy the app with Deployments/StatefulSets, Services, Ingress, probes, resource requests/limits, RBAC, and NetworkPolicies.
- Use OpenTofu for supporting infrastructure and Argo CD/Flux for app delivery. Make a Git commit the only path to change the desired state.
- Add an admission/policy check (for example, reject `:latest` tags, root containers, or missing limits with Conftest/OPA).
- Change a resource manually, observe drift, then reconcile it from Git.
- **Deliverable:** GitOps repo, drift demonstration, and rollback evidence.

### Lab 5. Observability, SLOs, and failure injection (~3 h)

- Instrument the app with OpenTelemetry; collect metrics, logs, and traces in Prometheus/Grafana and Tempo or Jaeger/Loki.
- Define one SLI/SLO with an error budget; build a dashboard and two alerts (symptom-based, not every CPU spike).
- Run a k6 load test, inject latency or kill a dependency/worker, watch the error budget burn, and write a one-page postmortem.
- **Deliverable:** SLO document, dashboard export, alert definitions, and postmortem.

### Lab 6. Events, asynchronous reliability, and a security incident (~3.5 h)

- Add a NATS JetStream queue and a worker for the app. Implement idempotency keys, retries with backoff, a dead-letter path, and replay.
- Force duplicate and out-of-order delivery; verify there is exactly one **logical** side effect. Record what happens when the worker crashes mid-job.
- Run a mini security incident: scan images with Trivy, remove an over-privileged container or secret, rotate the secret, and confirm recovery. Optionally try Knative/OpenFaaS for scale-to-zero serverless semantics.
- **Deliverable:** event-flow diagram, failure matrix, remediation log, and incident note.

---

## 5. Part III — Real providers: one system, four implementations

### 5.1 Why these providers

**AWS, Microsoft Azure, Google Cloud, and Huawei Cloud** are the core because comparing them exposes genuinely different design philosophies and operating models:

- **AWS (useful caricature):** granular primitives, account-centric isolation, policy-heavy identity and networking.
- **Azure (useful caricature):** enterprise identity and management hierarchy first, with a deeply integrated Microsoft stack.
- **Google Cloud (useful caricature):** resource hierarchy with strong project/global-network abstractions, data/Kubernetes heritage, and opinionated managed platforms.
- **Huawei Cloud (useful caricature):** enterprise/project-centric organization, delegated service access through IAM agencies, and resource/cost grouping through Enterprise Projects; a strong Asia-Pacific footprint with expanding regions in Latin America and Europe.

Treat these as starting hypotheses to test, not absolute truths.

**Optional fifth provider (transfer challenge, ~6–8 h):** pick one of Alibaba Cloud (major especially in China and Asia), Oracle Cloud Infrastructure (enterprise/cost alternative), Cloudflare (edge/developer platform), DigitalOcean (simplicity/SMB), or IBM Cloud. Deploy a simplified version without a guided tutorial and write a one-page onboarding guide mapping its services to your mental model.

### 5.2 The shared capstone: "JobRunner"

Build the **same small asynchronous job-processing system** on each provider. Reuse the same application code from Part II; only packaging and cloud wiring should change.

**Functional requirements**

- Submit a job with optional file attachment through an HTTPS endpoint; receive a job ID.
- Store attachments/results in object storage and job metadata in a managed relational database.
- Publish a message to a queue; a worker processes it asynchronously, writes a deterministic result (for example, a checksum/metadata JSON), and marks the job complete.
- Support retries with backoff and a dead-letter queue; a processed job must not create duplicate logical side effects.
- A job in the dead-letter queue carries a reason and can be replayed.

**Cloud requirements**

- Private database and worker; only the ingress endpoint is public. Restrict egress where practical.
- No static credentials in code, config, images, or state. Use workload/managed identities and a secret manager for any application secrets.
- Everything reproducible with Infrastructure as Code (OpenTofu/Terraform or native IaC); remote state stored securely and never committed.
- Dashboards and alerts for error rate, p95 latency, queue depth/age, and DLQ count; a budget alarm in place before deploying.
- One measured restore/recovery drill, a cost estimate vs actual, and a clean teardown with an orphan-resource audit.

**Same acceptance tests for every provider**

1. From an empty sandbox, the IaC workflow creates the system; a smoke test submits a job and gets a result.
2. Attachments and results land in object storage; metadata lands in the database.
3. Killing the worker mid-job produces no duplicate logical result.
4. A permanently failing job retries, lands in the DLQ with a reason, and can be replayed.
5. No long-lived credentials exist in the workload path.
6. Dashboard and alerts show real traffic/errors/latency/queue signals; the budget alarm is configured.
7. The restore drill meets the RTO/RPO you declared, with evidence.
8. Destroy removes all billable resources; an orphan audit and final spend check are recorded.

### 5.3 Provider tracks

Each track takes roughly 7–9 hours: a short **passport** exercise, the guided **JobRunner build**, one **failure drill**, and **teardown + write-up**. Keep only one provider's resources alive at a time.

| Track | Passport and IaC | Build anchors | Go-deeper focus | Failure drill and evidence |
|---|---|---|---|---|
| **AWS** | Sandbox account, MFA/root lock, IAM identity and least privilege, region/AZ model, AWS Budgets, CLI, OpenTofu or CloudFormation/CDK | VPC with private subnets and endpoints; Lambda + API Gateway or ECS Fargate + ALB; SQS; RDS for PostgreSQL; S3; Secrets Manager; KMS; CloudWatch + X-Ray; CloudTrail | IAM policy evaluation (explicit deny, boundaries, resource policies) and STS roles; VPC endpoints vs NAT; SQS visibility timeout/DLQ/redrive; concurrency/cold starts or task roles; RDS PITR; S3 versioning/lifecycle | Break permissions or restore RDS to a point in time; redrive a DLQ; explain every billable line; destroy and audit orphans |
| **Azure** | Sandbox tenant/subscription/resource group, Microsoft Entra ID basics, Azure RBAC, Azure Policy overview, Cost Management budgets, `az` CLI, Bicep or Terraform | VNet + NSG + private endpoints; Container Apps or Functions (or AKS); Azure Service Bus; Azure Database for PostgreSQL or Azure SQL; Blob Storage; Key Vault; Azure Monitor/Application Insights | Entra managed identities vs service principals with secrets; RBAC scope inheritance and control-plane vs data-plane roles; Service Bus peek-lock, retries, DLQ; Blob redundancy/versioning/immutability; scaling rules and concurrency; PITR | Replace a secret-based identity with a managed identity and prove least privilege; force Service Bus dead-lettering and replay; restore the database; teardown audit |
| **Google Cloud** | Sandbox project (add folder/org if available), Cloud IAM, service accounts, budgets, `gcloud` CLI, Terraform | Global VPC with subnets, firewall rules, and Cloud NAT; Cloud Run or Cloud Functions (or GKE); Pub/Sub; Cloud SQL for PostgreSQL; Cloud Storage; Secret Manager; Cloud KMS; Cloud Monitoring/Logging | IAM allow policies and service-account impersonation/short-lived credentials; org policies and hierarchical firewalls; Pub/Sub ack deadlines, retry policy, and DLQ; Cloud Run concurrency and min/max instances; global VPC design; Cloud SQL PITR | Induce duplicate Pub/Sub delivery and prove idempotency; restore Cloud SQL; least-privilege service account check; teardown audit |
| **Huawei Cloud** | Sandbox account + MFA; IAM users/groups/custom policies; IAM Identity Center + Organizations if using multiple accounts; Enterprise Project Management (EPS) for resource grouping and cost allocation; Cost Center budgets and alerts; console/CLI; Terraform (`huaweicloud` provider) or Resource Formation Service (RFS) | VPC + subnets + security groups + NAT Gateway + VPC Endpoint; CCE for API and worker behind ELB (or a CCI/FunctionGraph variant); DMS for RabbitMQ; RDS for PostgreSQL; OBS; Data Encryption Workshop (DEW: KMS + CSMS); Cloud Eye (CES), LTS, APM, AOM, CTS | IAM policy and agency delegation; CCE Pod Identity (binding an IAM agency to a Kubernetes ServiceAccount) instead of permanent AK/SK; EPS, Organizations, and IAM Identity Center boundaries/chargeback; DMS for RabbitMQ ack/requeue, TTL, and dead-letter exchange; RDS backup/PITR and high availability; OBS versioning/lifecycle; FunctionGraph + RabbitMQ trigger as a serverless alternative | Force RabbitMQ dead-lettering and replay; restore RDS; verify Pod Identity/agency least privilege and no permanent AK/SK in the workload path; check Cost Center allocation; teardown audit |

> **Provider note:** Use one small region near you, choose scale-to-zero/serverless options when possible, and avoid idle managed clusters, load balancers, NAT gateways, and cross-region traffic unless the lab requires them. Verify current quotas and prices in official docs; do not rely on free tiers.

### 5.4 Concept-to-service map

Use this as a translation sheet, not as a substitute for the deep-dive bullets above.

| Concept | AWS | Microsoft Azure | Google Cloud | Huawei Cloud |
|---|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines / VM Scale Sets | Compute Engine | Elastic Cloud Server (ECS) |
| Managed containers | ECS/Fargate, EKS | Container Apps, AKS | Cloud Run, GKE | Cloud Container Engine (CCE), Cloud Container Instance (CCI) |
| Functions | Lambda | Azure Functions | Cloud Functions | FunctionGraph |
| Object storage | S3 | Blob Storage | Cloud Storage | Object Storage Service (OBS) |
| Block storage | EBS | Managed Disks | Persistent Disk | Elastic Volume Service (EVS) |
| Managed relational DB | RDS, Aurora | Azure SQL, Azure Database for PostgreSQL | Cloud SQL, AlloyDB, Spanner | RDS for PostgreSQL/MySQL, GaussDB, TaurusDB |
| NoSQL | DynamoDB | Cosmos DB | Firestore, Bigtable | GeminiDB, Document Database Service (DDS) |
| Queue / events | SQS, SNS, EventBridge | Service Bus, Event Grid, Event Hubs | Pub/Sub, Eventarc | DMS (RabbitMQ, Kafka, RocketMQ), Simple Message Notification (SMN) |
| Workflow | Step Functions | Logic Apps, Durable Functions | Workflows | FunctionGraph orchestration |
| Identity and policy | IAM, Organizations/SCPs, IAM Identity Center | Entra ID, Azure RBAC, Azure Policy | Cloud IAM, Resource Manager, Org Policies | IAM, Organizations, IAM Identity Center, Enterprise Project Management (EPS) |
| Workload identity | IAM roles + STS | Managed identities | Service accounts + impersonation / workload identity federation | IAM agencies + CCE Pod Identity / temporary service credentials |
| Secrets and keys | Secrets Manager, KMS | Key Vault, Managed HSM | Secret Manager, Cloud KMS | Data Encryption Workshop (DEW: KMS, CSMS) |
| Virtual network | VPC | Virtual Network (VNet) | VPC (global) | Virtual Private Cloud (VPC) |
| Private connectivity | VPC endpoints / PrivateLink | Private Link / private endpoints | Private Service Connect | VPC Endpoint, Direct Connect, Cloud Connect |
| Ingress and load balancing | ALB/NLB, API Gateway | Application Gateway, Load Balancer, API Management | Cloud Load Balancing, API Gateway | Elastic Load Balance (ELB), API Gateway (APIG) |
| CDN / edge | CloudFront, Route 53, Global Accelerator | Front Door, Azure DNS | Cloud CDN, Cloud DNS, Cloud Armor | CDN, DNS, Anti-DDoS |
| Observability and audit | CloudWatch, X-Ray, CloudTrail | Azure Monitor, Application Insights, Activity Log | Cloud Monitoring, Cloud Logging, Cloud Trace, Audit Logs | Cloud Eye (CES), LTS, APM, AOM, Cloud Trace Service (CTS) |
| Cost management | Budgets, Cost Explorer, Cost and Usage Report | Cost Management, budgets | Cloud Billing budgets, billing export to BigQuery | Cost Center budgets/reports, cost tags, EPS cost allocation |
| Primary IaC | CloudFormation/CDK, Terraform/OpenTofu | Bicep/ARM, Terraform/OpenTofu | Terraform/OpenTofu, Config Controller | Terraform (`huaweicloud` provider), Resource Formation Service (RFS) |

---

## 6. Suggested 13-week schedule

| Week | Focus | Deliverable |
|---|---|---|
| 1 | M1 + M2 | Explain-back notes and diagrams |
| 2 | M3 + M4 | Storage choice worksheet and packet walk |
| 3 | M5 + M6 | Threat model, identity table, SLO draft |
| 4 | M7 + M8 + Part I design review | Capstone brief, ADRs, failure matrix, cost hypothesis |
| 5 | Lab 0 + Lab 1 + Lab 2 | Setup, isolation comparison, network lab evidence |
| 6 | Lab 3 + start Lab 4 | Restore drill evidence, Kubernetes basics |
| 7 | Finish Lab 4 + Lab 5 | GitOps/drift demo, SLO dashboard, postmortem |
| 8 | Lab 6 + Part II retrospective | Event failure matrix, incident note, frozen app artifact |
| 9 | AWS track | AWS implementation passing acceptance tests; teardown evidence |
| 10 | Azure track | Azure implementation passing acceptance tests; teardown evidence |
| 11 | Google Cloud track | GCP implementation passing acceptance tests; teardown evidence |
| 12 | Huawei Cloud track | Huawei Cloud implementation passing acceptance tests; teardown evidence |
| 13 | Cross-provider comparison, final walkthrough, cleanup | Comparison write-up, cost table, 30-minute defense, clean accounts |

Weeks 9–12 are intentionally heavier. If a provider track spills over, extend the course by a week rather than skipping restore drills, the DLQ exercise, or teardown.

---

## 7. Completion standard and portfolio

A module or lab counts as done only when you can **explain it without notes** and the artifact is committed. The course is complete when:

- **Theory:** all 8 explain-back notes exist, plus a reviewed capstone brief with ADRs, threat model, SLO, and failure matrix.
- **Labs:** all 6 labs are reproducible, each contains a deliberate failure and a short postmortem/notes, and no secrets are committed.
- **Providers:** all four tracks pass the shared acceptance tests, have IaC from an empty sandbox, include a measured restore drill, a cost note, and an orphan-audit teardown.
- **Comparison:** a 1–2 page write-up answers: What was genuinely different? What was only vocabulary? Where did identity or networking surprise you? How did Huawei Cloud's agency/EPS model change your design? Which provider would you choose for this workload and why? What would change at 100× scale?
- **Final defense:** a 30-minute walkthrough with no notes covering architecture, trade-offs, failure behavior, security, cost, and what you would do differently.

**Suggested repo layout**

```text
cloud-crash-course/
  00-journal/            # weekly notes, surprises, open questions
  01-theory/             # explain-backs, diagrams, design review, ADRs
  02-labs/               # labs 0-6, each with README and evidence
  03-providers/
    aws/
    azure/
    gcp/
    huawei-cloud/
  04-capstone/           # shared app and capstone specification
  05-comparison/         # cross-provider write-up and cost table
```

---

## 8. Rules that keep the learning honest

1. **No console-built long-lived infrastructure.** Bootstrap identity/budget pieces may be manual; everything else goes through IaC.
2. **No standing cloud credentials.** No keys in Git, images, configs, or Terraform state. Prefer short-lived/workload identities.
3. **Every cloud deploy ends with teardown and an orphan audit.** Keep only one provider active at a time.
4. **Every lab breaks something on purpose.** A build that was never tested under failure is unfinished.
5. **The capstone acceptance tests are identical across providers.** This keeps the comparison fair and exposes real differences.
6. **Budget alarms are not hard spending caps.** Set them early, check billing often, use provider budget actions where available, and never leave sandbox resources running unattended.
7. **One small region, smallest viable SKUs, scale-to-zero when possible.** Watch for idle NAT gateways, load balancers, managed Kubernetes control planes, public IPs, and cross-region egress.
8. **Verify current provider behavior in official documentation.** Service names, limits, and prices change; your mental model should outlive those changes.

---

## 9. Reference shelf

- NIST SP 800-145 (cloud definition) and NIST SP 800-207 (zero trust)
- Google SRE Book (free online) for SLOs, error budgets, and postmortems
- AWS Well-Architected Framework, Azure Well-Architected Framework, Google Cloud Architecture Framework, and Huawei Cloud Cloud Adoption Framework / architecture guidance
- FinOps Foundation Framework
- Official documentation for Kubernetes, OpenTofu/Terraform, OpenTelemetry, and your local lab tools
- Official provider documentation and architecture centers, including [Huawei Cloud International (Español)](https://www.huaweicloud.com/intl/es-us/)

---

*The goal is not to finish with four checklists of product names. It is to finish with a transferable model of how cloud systems work — and evidence that you can apply it on real infrastructure.*
