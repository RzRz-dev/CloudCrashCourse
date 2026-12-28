# M1 — The Cloud as a System

**Part I · Theory** · ~2.5–3 hours
[← Part I overview](README.md) · [M2 →](m02-compute-isolation-and-scheduling.md)

> **Core question:** What is actually being rented when you "use the cloud", and where do control, trust, and failure boundaries sit?

**You will learn to:**
- Separate the control plane from the data plane and predict what breaks when each fails.
- Place regions, zones, accounts, and resource hierarchies on a system diagram as failure and trust boundaries.
- Do availability math and explain why redundancy is not the same as independence.
- Describe the shared responsibility model without treating it as a slogan.
- Reason about elasticity, unit economics, managed services, and lock-in as design trade-offs.

---

## 1. What "the cloud" is

The most useful formal definition is still NIST SP 800-145. It describes cloud computing through five essential characteristics:

1. **On-demand self-service** — provision capabilities through an interface without human interaction with the provider.
2. **Broad network access** — capabilities are reachable over the network through standard mechanisms.
3. **Resource pooling** — provider resources are pooled to serve multiple consumers (multi-tenancy).
4. **Rapid elasticity** — capabilities can be expanded and released quickly, often appearing unlimited to the consumer.
5. **Measured service** — usage is metered and reported, enabling pay-per-use.

The definition is not trivia. Each characteristic has an architectural consequence:

| Characteristic | Consequence you must design for |
|---|---|
| Self-service API | Infrastructure is programmable and disposable; mistakes can also be made at API speed. |
| Network access | The network *is* the attack surface and the performance boundary. |
| Resource pooling | Isolation is a property of the provider's implementation, not a physical wall. |
| Rapid elasticity | Capacity is a variable you control; demand matching becomes an engineering problem. |
| Measured service | Every architecture decision has a variable cost and should be modeled in unit economics. |

**Service models** describe how much of the stack the provider operates:

- **IaaS:** raw compute, storage, and network (virtual machines, virtual disks, virtual networks).
- **PaaS:** a managed runtime or platform (managed databases, container platforms, application runtimes).
- **SaaS:** a complete application consumed through an interface.

Real services sit on a continuum. A managed Kubernetes service, a function runtime, and a managed relational database are all "managed services", but they hide very different amounts of the stack. Container-as-a-Service and Function-as-a-Service are useful industry labels, not additional NIST service models.

**Deployment models** describe who shares the infrastructure: public, private, hybrid, and community clouds. *Multi-cloud* is a strategy of using more than one provider, not a deployment model in the original definition. Hybrid means integrating some combination of on-premises/private and public environments; multi-cloud means multiple providers. They are not synonyms, and neither is automatically good.

> **Working definition for this course:** the cloud is an **API-driven, multi-tenant, metered platform** in which you rent *capabilities* and accept explicit or implicit operational dependencies in exchange for elasticity and reduced capital ownership.

"Someone else's computer" is incomplete. The interesting part is not that the computer is remote — it is that the computer is part of a shared, automated, distributed system with failure domains, trust boundaries, and a business model.

---

## 2. Control plane vs data plane

This is the most important systems distinction in cloud architecture.

- The **data plane** carries the actual workload traffic: web requests, database reads, disk I/O, packet forwarding, queue messages.
- The **control plane** makes decisions about the data plane and manages resources: creating a virtual machine, changing a route table, issuing credentials, resizing a database, updating a policy, scheduling a container.

**Example 1 — object storage**

```text
Create a bucket / change a bucket policy      Upload and download objects
              │                                         │
              ▼                                         ▼
      Management API  ──►  control plane        Object endpoint  ──►  data plane
      (authN/authZ,       (metadata, policy,   (auth check, object   (store/retrieve
       placement,          placement,          metadata lookup,     bytes, replicate)
       provisioning)       provisioning)       read/write)
```

Both paths involve authorization and metadata. The separation is about **which path serves workload traffic** versus **which path changes how the system is configured and managed**.

**Example 2 — virtual machine**

```text
Control plane:  create/delete VM, attach disk, change security rules, issue role credentials
Data plane:     CPU executes code, packets flow through virtual network, disk reads/writes
```

**Why this matters**

- **A control-plane outage is not automatically a data-plane outage.** Existing workloads may keep serving traffic while the API that creates new resources or changes scaling policy is unavailable.
- **Recovery and scaling often need the control plane.** If you cannot create new instances or update routes during an incident, your failover plan may fail even though healthy instances are still serving.
- **Data planes can also depend on control-plane services.** A data-plane request may need policy lookup, metadata service, or key management. The boundary is a design property, not a guarantee.
- **Blast radius differs.** One bad policy or automation bug in the control plane can affect every resource it manages; a data-plane bug may affect only the traffic hitting that path.

**Static stability** is the discipline of making sure the data plane can keep working — and even fail over — without needing the control plane to make new decisions during the incident. Examples: pre-provisioned standby capacity, pre-created failover routes, credentials already available, and runbooks that do not begin with "log in and create a new cluster".

**Question to ask of every managed service:** *If its control plane is down for an hour, what can my workload still do, and what can't it do?*

---

## 3. Resource hierarchy, tenancy, and trust boundaries

Cloud providers expose a hierarchy that serves three purposes at once: **billing**, **access control**, and **failure/isolation boundaries**.

A generic shape:

```text
Provider organization / tenant
├── Security, logging, and shared-services account/project
├── Environment A (prod)
│   ├── Region 1
│   │   ├── Zone A ── resources
│   │   ├── Zone B ── resources
│   │   └── Zone C ── resources
│   └── Region 2
└── Environment B (non-prod)
```

Names differ by provider (accounts, subscriptions, projects, folders, resource groups, enterprise projects), and the hierarchy depth differs. Do not memorize names yet; ask these structural questions:

- **What is the top-level security and billing boundary?** Usually an account/subscription/project-like container with its own identity, quotas, and billing.
- **Where are policies attached?** Policies usually inherit down a hierarchy, and a higher-level guardrail should not be bypassable by a lower-level admin.
- **What can be shared across boundaries?** Networks, identity directories, container registries, logs, and databases may be shareable, but sharing creates a trust relationship and a blast-radius link.
- **What is the failure scope of each container?** Billing boundaries are not failure domains. Two accounts in the same zone still fail together.

### Regions and zones

- A **region** is a geographic area containing multiple isolated **availability zones** (AZs). It is also a data-residency, latency, pricing, and service-availability boundary.
- An **availability zone** is a failure domain: typically one or more data centers with independent power, cooling, and network, connected to other AZs in the region by low-latency links.
- **Global** services and features (identity directories, DNS, edge networks, some routing layers) sit outside a single region and have their own failure modes.
- **Not every service is multi-AZ by default.** A zonal resource runs in one AZ. A regional managed service may replicate across AZs automatically, optionally, or not at all — you must verify.

Three rules follow:

1. **Put independent replicas in different AZs** when the service allows it.
2. **Do not assume a managed service hides AZ placement**; read its resilience model.
3. **AZs are not magic independence.** Correlated failures happen: bad configuration pushed globally, shared identity dependencies, dependent services, DNS, quotas, or a networking change.

---

## 4. Failure domains and availability math

Availability is usually stated as a percentage over a period. For a 30-day month (43,200 minutes):

| Availability | Allowed downtime per 30 days | Approx. |
|---|---:|---:|
| 99% | 432 min | 7.2 h |
| 99.9% ("three nines") | 43.2 min | 43 min |
| 99.95% | 21.6 min | 22 min |
| 99.99% ("four nines") | 4.32 min | 4 min 19 s |
| 99.999% ("five nines") | 0.432 min | 25.9 s |

**Serial dependencies multiply.** If a request must pass through three components, each 99.9% available and all required, and failures are independent:

```text
A = 0.999 × 0.999 × 0.999 ≈ 0.997 → 99.7% ≈ 2 h 10 min downtime/month
```

Adding dependencies makes availability worse unless you add redundancy or graceful degradation.

**Redundancy helps only when failures are independent.** With two parallel replicas, each with unavailability `u = 0.001`, the system is unavailable only if both fail:

```text
unavailability = u × u = 0.000001 → availability = 99.9999%
```

That result assumes **independence**: different failure domains, no shared single point of failure, correct failover, and no common software bug or bad config. Real systems violate these assumptions all the time. A bad deploy to both replicas is a correlated failure; so is a shared database, DNS zone, identity provider, or certificate authority.

**Practical conclusions**

- A 99.9% per-component SLO does not give you a 99.9% end-to-end service if components are in series.
- Redundancy without diversity (same AZ, same config, same dependency) can produce correlated failure.
- More replicas also add coordination cost and complexity. "More nines" must be justified by user impact and budget.
- Define availability in **user terms** (successful requests, not "server process is running"). Module 6 turns this into SLOs.

---

## 5. Elasticity, scalability, and the economic model

**Scalability** is the ability of a system to handle growth (in load, data, tenants, or geography). **Elasticity** is the ability to acquire and release capacity to match demand. You can be scalable without being elastic (a database that grows by buying bigger hardware) and elastic without being scalable in architecture (adding identical servers until a shared database becomes the bottleneck).

**Scaling dimensions**

- **Vertical (scale up):** bigger machine. Simple, but has a ceiling, a larger failure unit, and often a restart.
- **Horizontal (scale out):** more replicas. Requires statelessness or partitioning, load balancing, and coordination.
- **Functional decomposition:** split different responsibilities so they scale independently. Adds network hops and operational surface.

**Elasticity changes the cost shape, not the cost itself.** With fixed capacity you pay for peaks even when idle. With elastic capacity you pay for what you use, but:

- Demand can grow faster than your ability to react (boot time, cold start, provisioning quotas).
- Idle minimums (databases, NAT gateways, load balancers, clusters) remain.
- Variable cost can exceed the cost of owned capacity at sustained high utilization.
- The bill becomes an engineering feedback loop that someone must own.

**A purchasing spectrum** (provider-neutral names):

| Option | You commit to | Price | Interruption risk | Best fit |
|---|---|---|---|---|
| On-demand / pay-as-you-go | Nothing | Highest unit price | Low (provider capacity permitting) | Spiky, short-lived, uncertain workloads |
| Reserved / committed | Usage or spend for a term | Lower | Low | Predictable baseline |
| Spot / preemptible | Willingness to be interrupted | Lowest | Can be reclaimed | Batch, fault-tolerant, checkpointed work |

Committing before you have measured and right-sized a workload locks in the wrong shape. Module 8 covers optimization; here, remember that **price is a design parameter**, not an afterthought.

### Total cost is more than the invoice

Compare a self-managed database on a VM with a managed database:

- The managed service's sticker price is higher.
- The self-managed option also needs backups, patching, failover configuration, monitoring, incident time, security work, and staff skills.
- The managed service adds constraints: supported versions, limited OS access, specific backup semantics, and provider-specific APIs.

The right comparison is **total cost of ownership and risk**, not instance price. The same reasoning applies to containers vs VMs, serverless vs provisioned capacity, and single-cloud vs multi-cloud. The cheapest unit price can be the most expensive system.

---

## 6. Shared responsibility and trust

"Security of the cloud" vs "security in the cloud" is a useful starting point, but the split moves with the service model.

| Layer | IaaS (e.g., raw VM) | Managed platform / DB | SaaS |
|---|---|---|---|
| Physical facilities, hardware, hypervisor | Provider | Provider | Provider |
| Managed service control plane and patching | Customer (guest OS and up) | Provider | Provider |
| Network configuration, identity, policies | Customer | Customer | Shared / customer configuration |
| Application and data | Customer | Customer | Customer (usage, data, access) |
| Compliance evidence | Provider covers infrastructure controls | Provider covers more | Mostly provider; customer still owns use |

**The customer always retains:** which identities exist, what they can access, how data is classified and protected, configuration choices, and how the workload is used.

Two further points people miss:

1. **Availability is shared too.** The provider offers an SLA for the service; *you* still design retries, multi-AZ placement, backups, and failover. A financial credit does not restore users.
2. **Trust boundaries are architectural.** Every API call crosses a boundary: user → edge, edge → app, app → managed database, workload → metadata service, your account → provider control plane. "Inside the VPC" is not a trust level by itself.

---

## 7. Go deeper

### 7.1 What a control-plane outage really does

Imagine a regional API outage while a VM-based service is still running:

- Existing VMs and load balancers keep serving traffic (data plane OK).
- Autoscaling cannot launch new instances; the autoscaler API calls fail.
- New deployments, instance replacement, and security-group changes are blocked.
- The status pages and dashboards you depend on may also be degraded.

A resilient design anticipates this: enough headroom, pre-provisioned standby capacity, pre-created IAM roles, and failover paths that do not depend on creating new infrastructure at the moment of failure. This is the difference between **high availability on paper** and **recoverable in practice**.

### 7.2 The "as-a-service" continuum

Every move up the managed-service stack trades **control** for **operational leverage**. Keeping a database on VMs gives you extensions, kernel tuning, and custom replication — and makes you responsible for backups, failover, patching, and 3 a.m. incident response. A managed database removes most of that toil but narrows your options and makes migration harder.

Ask three questions before using a managed service:

1. Which failure modes does it own, and which do I still own?
2. Which constraints or limits could block me later (extensions, versions, ports, quotas)?
3. What is my exit path if price, features, or requirements change?

### 7.3 Lock-in is a spectrum

Lock-in is not binary. Its dimensions include:

- **Data:** volume, gravity, format, egress cost and time.
- **APIs and features:** proprietary interfaces, semantics, and managed-service behavior.
- **Identity and policy:** directory structures, roles, policy language, federation paths.
- **Operations and skills:** runbooks, monitoring, IaC modules, team knowledge.
- **Commercial:** committed spend, negotiated discounts, support contracts.

Portability layers (containers, Kubernetes, OpenTofu/Terraform, open standards) reduce some dimensions and not others: they rarely remove data gravity or differences in managed-service semantics. The goal is not zero lock-in; it is **knowing which lock-in you accept and why**.

### 7.4 Multi-tenancy inside and outside your workload

The provider is multi-tenant, and if you build SaaS you are too. Isolation choices (dedicated resources per tenant vs shared resources with tenant-aware data) affect cost, density, blast radius, compliance, and noisy-neighbor risk. A single missing tenant filter can turn a pool model into a data breach; a dedicated stack per tenant can become unaffordable to operate. Module 5 revisits this as a security design problem.

---

## 8. Common misconceptions

- **"Cloud is cheaper."** It changes cost structure. It can be cheaper at the right utilization and architecture, and more expensive when idle resources, egress, overprovisioning, or operational waste are unmanaged.
- **"Multi-cloud means no lock-in."** It can reduce single-vendor risk while adding duplicated identity, networking, tooling, skills, and data-transfer cost. It is a deliberate trade-off, not a default.
- **"Multi-AZ is automatic."** Only if the service and your configuration actually place replicas and dependencies across AZs.
- **"The SLA is my availability."** The SLA is a provider commitment with credits; your users experience your architecture.
- **"PaaS means no operations."** It moves operations up the stack: configuration, quotas, identity, cost, integration, and capacity still need owners.
- **"Elastic means infinite."** Quotas, boot times, dependencies, and data gravity bound real elasticity.

---

## 9. Checkpoint

Save your answers as `M1` in your notes. Draw at least one diagram.

### Task A — Control/data plane map

Pick **two** services (for example: object storage and a managed relational database, or virtual machines and a serverless function). For each, draw:

1. The request path for creating/changing the resource (control plane).
2. The request path for using it (data plane).
3. Where authentication/authorization happens on each path.
4. What still works and what stops during a one-hour control-plane outage.

### Task B — Failure domains and availability

1. A request traverses four components in series, each 99.95% available. Assuming independence, what is the monthly availability and downtime budget? Is the result good enough for a checkout flow?
2. You add a parallel redundant copy of one component. Under what three conditions does that actually improve availability?
3. Name three correlated failures that can take down two replicas in different AZs.

### Task C — Shared responsibility and trust

For a managed database service, list four responsibilities that stay with you even though the provider operates the database. Then explain why "the workload is in a private subnet" is not by itself a trust argument.

### Task D — Explain-back

In 150–250 words, explain the cloud to a software developer who says: *"It's just servers in someone else's building."* Use at least four ideas from this module and no product names.

### Self-check

A strong answer:

- Correctly separates which path serves workload traffic from which path changes configuration, and acknowledges that data planes can depend on control-plane services.
- Computes `0.9995⁴ ≈ 99.80%` and `~86 minutes/month` for Task B.1, and notes that series dependencies need redundancy or degradation, not just per-component SLOs.
- States that parallel redundancy helps only with independent failures, real failover, no shared critical dependency, and tested behavior — otherwise correlated failure remains.
- Names concrete correlated failures (bad global config/deploy, shared identity/DNS, shared database, regional dependency, quota exhaustion, common software defect).
- Keeps customer ownership of identity, data, configuration, and usage even with managed services, and connects trust boundaries to specific API calls.
- Explains elasticity as demand matching, distinguishes it from scalability, and discusses cost structure/TCO rather than claiming cloud is cheaper or dearer in general.

If your answer missed more than one element in any row, revisit that section before moving on.

---

## 10. Key terms

**Control plane** · **data plane** · **multi-tenancy** · **region** · **availability zone** · **failure domain** · **correlated failure** · **static stability** · **elasticity** · **scalability** · **shared responsibility model** · **SLA vs SLO** · **lock-in** · **unit economics** · **total cost of ownership**

## 11. Going deeper (optional)

- NIST SP 800-145, *The NIST Definition of Cloud Computing* — the five characteristics and service/deployment models.
- Google SRE Book, chapters on reliability and service level objectives — reliability as a user-facing property.
- Provider "Well-Architected" and architecture-framework documents (read them later, after Part I, as structured checklists rather than starting points).
- AWS's "static stability" writing and public postmortems from major providers — useful case studies in control-plane vs data-plane failures.

---

[← Part I overview](README.md) · [M2 — Compute, Isolation, and Scheduling →](m02-compute-isolation-and-scheduling.md)
