# M7 — Automation, IaC, and Platform Engineering

**Part I · Theory** · ~3 hours
[← M6](m06-reliability-and-operations.md) · [Part I overview](README.md) · [M8 →](m08-architecture-economics-and-governance.md)

> **Core question:** How do you make infrastructure reproducible, reviewable, and safe to change at the speed of an API — without turning every engineer into a ticket queue for the platform team?

**You will learn to:**
- Distinguish provisioning, configuration management, orchestration, and delivery, and explain why each needs a desired-state loop.
- Design Infrastructure as Code layouts with safe state, modules, environments, and pipelines.
- Explain what GitOps actually changes versus CI/CD push pipelines, and how controllers reconcile drift.
- Build a software supply chain and progressive delivery flow that can be trusted and rolled back.
- Treat an internal developer platform as a product with golden paths and guardrails, not a gatekeeper.

---

## 1. From snowflakes to reproducible systems

An unmanaged cloud account accumulates **snowflakes**: resources clicked or scripted once, configured by hand, whose actual state is known only to the running system. Snowflakes cause:

- **Drift:** the real system slowly diverges from what anyone believes it is.
- **Unreproducible environments:** staging cannot be rebuilt; disaster recovery is guesswork.
- **Review gaps:** console changes leave no pull-request discussion, tests, or approval trail.
- **Knowledge silos:** "only Alice knows how the load balancer is wired."
- **Slow recovery and onboarding:** every environment is archaeology.

Automation converts infrastructure into **cattle, not pets**: resources are described in versioned files, identified by role, and replaced or rebuilt when unhealthy. That does not mean everything is disposable; stateful systems need careful lifecycle management (Module 3), but their configuration should still be reproducible.

Three related disciplines are often bundled under "automation":

| Discipline | What it manages | Example tools / patterns | Failure if missing |
|---|---|---|---|
| **Provisioning / IaC** | Lifecycle of infrastructure resources (networks, clusters, databases, IAM) | OpenTofu/Terraform, provider-native IaC, RFS | Inconsistent environments, slow rebuilds, unreviewed changes |
| **Configuration management** | State inside a machine/OS (packages, files, services) | image baking, Ansible/Chef/Puppet-style tools, startup config | Snowflake hosts, patching drift |
| **Orchestration / scheduling** | Where and how workloads run and heal | Kubernetes and similar orchestrators | Manual placement, slow scaling, no self-healing |
| **Delivery / CI/CD** | How code and config become deployed | pipelines, GitOps controllers, progressive delivery | Manual releases, unverified changes, hard rollbacks |

They share one idea: **declare the desired state, observe actual state, reconcile the difference**.

---

## 2. Desired state, idempotency, and reconciliation

An imperative script says *how*: "create a VM; if it exists, fail; attach disk; edit config." A declarative system says *what*: "there should be a VM of this type with this disk; there should be an ingress pointing at these replicas."

- **Idempotency:** applying the same desired state twice produces the same result and no unnecessary changes. A good automation run on an unchanged system reports "no changes".
- **Convergence / reconciliation:** the controller keeps comparing desired and actual state. If someone changes a resource by hand, the next loop moves actual back toward desired (or reports drift).
- **Plan / preview:** before applying, compute the diff. This is the review surface in IaC and the core of safe change.
- **Level-triggered, not edge-triggered:** controllers react to current state, not only to events, so a missed event is healed on the next loop.

Reconciliation is a control loop:

```text
desired state (Git / declarations)
        │
        ▼
   observe actual state ──► compare ──► act (create/update/delete) ──► observe again
        ▲                                                               │
        └───────────────────────────────────────────────────────────────┘
```

Kubernetes controllers use this pattern for pods, services, and custom resources. IaC tools use it at apply time and during drift detection. GitOps controllers run it continuously inside a cluster.

**Idempotency has limits.** Not every operation is safely repeatable: database migrations, sending email, rotating a secret, deleting stateful data. Those need explicit lifecycle handling, guards, or migration tooling, not just "apply again".

---

## 3. Infrastructure as Code in depth

A typical IaC workflow has three artifacts: **configuration** (what you wrote), **state** (the tool's record of which real resources correspond to your declarations), and **plan** (the proposed diff).

### State is production data

Terraform/OpenTofu-style tools keep a state file mapping logical addresses to real resource IDs and attributes. That makes state:

- **Critical:** deleting or corrupting it loses the link to real infrastructure. Rebuilding from code may create duplicates or fail because resources already exist. State locking prevents concurrent applies from stepping on each other.
- **Sensitive:** state often contains database passwords, connection strings, private keys, and certificate material even if those values are marked sensitive in output. Store it in an encrypted, versioned, access-controlled remote backend; never commit it.
- **A coordination point:** CI/CD must write state, so access to the backend is as sensitive as deploy permissions.

Good state design:

- **Split state by blast radius, lifecycle, and ownership.** A separate state for the network foundation, identity/bootstrap, data stores, and each application/environment prevents one bad plan from touching everything and reduces lock contention. Too many tiny states create dependency spaghetti; too few create a giant single point of failure.
- **Bootstrap separately.** The bucket/table or backend holding state, and the CI identity allowed to use it, often cannot be created by the same state that depends on them. Use a small, carefully protected bootstrap stack or provider-native setup.
- **Reference across states through explicit outputs**, not by importing another state's internals.
- **Use modules with versioned inputs/outputs** for repeatable patterns; pin provider and module versions and commit the dependency lock file.
- **Treat state changes like surgery.** Prefer `moved` blocks/import workflows and tested commands over hand-editing state. Always back up state before a state operation.
- **Change the code, not the console.** If an emergency change happens in the console, treat it as drift: decide whether to roll the code forward to match it or revert it deliberately.

### Plan carefully, apply deliberately

A plan is a preview, not a proof of safety. It can be incomplete for provider-side behavior, replacement-only changes, or values unknown until apply. Some changes force **replacement** (destroy and recreate), which for stateful resources can mean data loss. Review plans for destroy/replace on databases, volumes, and security resources.

A healthy pipeline:

```text
Pull request
  ├─ format + validate + lint
  ├─ unit/contract tests for modules and policies
  ├─ plan (read-only credentials, short-lived)
  ├─ policy checks on the plan (deny public buckets, missing tags, open admin ports...)
  ├─ cost diff (optional but useful)
  └─ human review for production / sensitive resources
Merge to main
  ├─ apply the reviewed change (short-lived, scoped credentials)
  ├─ post-apply smoke tests
  └─ record outputs/evidence; reconcile any drift
```

Credentials for plan and apply should be **separate roles** with only what each needs; apply roles should not be usable from arbitrary branches. [M5](m05-identity-security-and-trust.md) applies here: OIDC-federated CI identity, protected branches/environments, no long-lived cloud keys in CI variables.

### Declarative tools compared

- **OpenTofu/Terraform-style multi-provider IaC** gives broad coverage, a plan/diff workflow, a large module ecosystem, and provider independence. Costs: state management, provider coverage lags behind new features, and you must design module/state boundaries yourself.
- **Provider-native IaC** (for example, CloudFormation/CDK-style, Bicep/ARM-style, RFS) often has day-one service coverage and native integration with provider deployment engines. Costs: provider lock-in, different tooling per cloud, and preview/testing ergonomics vary.
- **Configuration-management tools** are better at OS-level convergence than full cloud lifecycle; many teams bake immutable images (golden images) and use configuration tools only where necessary.
- **GitOps controllers** continuously reconcile Kubernetes/application state from Git; they can also reconcile cloud resources via controllers/operators, but that adds new operators to operate.

There is no universal winner. Pick based on team skills, resource coverage, state/security requirements, and how much provider-specific functionality you need. Module 8 treats portability as an economic trade-off, not a religion.

### Drift

Drift happens when real infrastructure changes outside the IaC process: a console fix, another team's script, an automatic provider update, or a failed partial apply.

- **Detect:** scheduled read-only plans/refresh, configuration snapshots, or an audit log review.
- **Decide:** either the change was wrong (revert via apply) or the code is out of date (codify the change, review it, and apply).
- **Never blindly auto-apply a revert during an incident** if the manual change is keeping production alive. Freeze automation, stabilize, then reconcile intentionally.

---

## 4. GitOps and Kubernetes reconciliation

**GitOps** is a delivery operating model: Git is the single source of truth for desired state, and an agent in the runtime environment continuously pulls and reconciles that state.

```text
Developer ──PR──► Git (app manifests + environment overlays)
                      │
      CI validates/tests/builds image, updates image digest in Git
                      │
                      ▼
        GitOps agent in cluster (pull) ──► applies/reconciles desired state
                      │
                      ▼
             Kubernetes controllers ──► actual pods/services
```

Two flavors exist: a controller pulls manifests from Git (pull-based, agent has cluster credentials, Git does not need cluster admin); or CI pushes changes into the cluster (push-based). Pull-based GitOps avoids giving CI a long-lived cluster admin kubeconfig and gives continuous drift correction.

**Kubernetes specifics that matter:**

- **Controllers and custom resources** extend reconciliation to databases, certificates, ingress, and cloud resources via operators. Each operator is another controller with its own behavior and failure modes.
- **Packaging:** Helm templates manifests; Kustomize overlays environment-specific patches. Both are packaging, not a delivery model. GitOps is how the manifests reach the cluster; CI/CD is how they are tested and published.
- **Admission control / policy:** reject non-compliant resources at admission (root containers, missing resource limits, `:latest` tags, hostPath mounts). Policy-as-code can run in CI (fail earlier) and at admission (defense in depth).
- **Secrets:** never store plaintext secrets in Git. Use sealed/encrypted secrets, SOPS-style encryption, or an external secret operator that syncs from a secret manager via workload identity. Sealing moves trust to the key-holder and the GitOps controller; design that trust boundary explicitly.
- **Ordering and dependencies:** some resources need CRDs, operators, or namespaces first (sync waves/hooks). Circular dependencies and finalizers can wedge deletion; test upgrades and uninstalls.
- **RBAC and multi-tenancy:** namespaces, service accounts, resource quotas, network policies, and admission policies limit blast radius. A GitOps agent with cluster-admin rights can apply anything in its repo scope — protect repo write access accordingly.

**What GitOps does not solve:** application correctness, unsafe database migrations, secret management, or cloud infrastructure outside the cluster (unless you adopt cloud-resource controllers). "Revert the commit" also fails as a rollback if a database migration already ran or an external side effect occurred. Rollback safety must be designed per change.

---

## 5. CI/CD, supply chain, and progressive delivery

### Build once, promote the same artifact

The pipeline should produce an immutable artifact (container image by digest, binary by hash) once, verify it, and promote *that exact artifact* through environments. Rebuilding from a branch in production means the tested bits are not the shipped bits.

A mature flow:

```text
commit ─► test/lint ─► build artifact ─► scan (deps, image, secrets, IaC)
  ─► SBOM + sign + provenance ─► registry
  ─► deploy to dev/staging via GitOps/approved pipeline
  ─► automated verification + progressive rollout to prod
```

Controls that matter:

- **Least-privilege, short-lived pipeline identity** (OIDC federation) scoped per repository and environment; production deploys gated by protected environments/approvals.
- **Pinned dependencies and actions** by version/digest. A tag like `v3` or `latest` is mutable; a compromised action/dependency can run in your pipeline with your credentials. Watch dependency confusion (internal package names resolving to public registries) and typosquatting.
- **Generate an SBOM and record provenance** (what source, commit, builder, and dependencies produced the artifact) and sign/verify artifacts. SLSA-style levels are a maturity model for provenance, not a magic badge.
- **Verify at admission:** only signed images from your registry with allowed digests run.
- **Separate duties:** the application pipeline should not be able to alter organization guardrails, audit logging, or its own trust policy.

### Progressive delivery

Deploying is not the same as releasing.

- **Rolling update:** replace replicas gradually. Simple; mixed versions run briefly; rollback is another rolling update (slow, may not be fast enough).
- **Blue-green:** keep two environments, switch traffic at once. Instant switch/rollback, double capacity cost, database/schema compatibility required.
- **Canary:** send a small traffic slice to the new version, compare health/business metrics against baseline, then increase or abort automatically. Needs sufficient traffic and good metrics; can still poison a shared database.
- **Feature flags:** separate code deployment from feature exposure, enable per tenant/percentage, kill switch. Flags add state and testing combinations; remove stale flags.

**Database migrations must be backward compatible:** expand (add nullable column/table, dual-write or backfill) → migrate/read new → contract (remove old) after old code is gone. Otherwise rolling back the app breaks against the migrated schema.

**DORA-style outcome metrics** help judge the delivery system: deployment frequency, lead time for changes, change failure rate, and failed-deployment recovery time. They are system measures to improve flow and learning, not individual performance ratings, and can be gamed if treated as targets.

---

## 6. Platform engineering and golden paths

As cloud services and Kubernetes multiply, every product team reinventing networking, IAM, pipelines, observability, and secrets becomes the bottleneck. **Platform engineering** builds an internal developer platform (IDP): shared capabilities offered as self-service, with sensible defaults and guardrails, so product teams deliver safely without becoming infrastructure specialists.

Core ideas:

- **Platform as a product.** Developers are users. Talk to them, measure adoption and friction, provide documentation and support, and remove capabilities nobody uses. A platform team that only processes tickets is a gatekeeper, not a platform.
- **Golden path / paved road.** An opinionated, supported way to build and run a service: repository template, CI pipeline, IaC module, environment provisioning, logging/metrics/traces, secret handling, deployment, and SLO template. Teams can leave the path if needed, but the supported path should be the easiest.
- **Guardrails, not gates.** Preventive controls make the safe choice the default (org policies, scoped IAM, admission policies, pre-approved modules, budget tags). Detective controls find drift and violations (CSPM, config rules, policy reports). Corrective controls auto-remediate limited, well-understood issues. Gates (manual approvals) are reserved for high-risk, low-frequency changes.
- **Self-service with ownership.** A team requests a service/environment through a catalog or template and gets it automatically, with clear ownership, cost allocation, and support boundaries.
- **Reduce cognitive load.** Provide abstractions at the right level (a "service" with database and queue options) without hiding the underlying capabilities completely. Record architecture decisions and ownership in a service catalog/scorecards.
- **Team boundaries** (useful lens from Team Topologies): stream-aligned teams own products; a platform team provides internal products; enabling teams spread specialist skills; complicated-subsystem teams own components that need deep specialists. Conways' Law means organization design and architecture shape each other.

**Example golden path for JobRunner:** a service template that scaffolds the repo, wires OIDC CI and IaC modules, provisions dev/staging/prod via reviewed Git changes, ships standard dashboards/alerts tied to an SLO, injects secrets from the secret manager, and provides a one-command rollback/runbook. Security and cost checks happen automatically; engineers never copy long-lived credentials.

**Anti-patterns:** platform as a renamed ticket queue; mandatory framework with no opt-out; a "self-service" portal that still requires three manual approvals; building platform features nobody asked for; hiding cost and failure ownership from product teams; measuring platform success by number of tools rather than developer outcomes.

---

## 7. Deep dives

### 7.1 State failure scenarios

- **Lost state:** someone deletes the backend bucket/state file. The cloud resources still exist, but the tool wants to create duplicates. Recovery means importing resources into a reconstructed state (slow, error-prone) or restoring state from versioned backups. Enable versioning and backups on the backend.
- **Locked state:** an interrupted apply leaves a lock. Do not blindly force-unlock until you confirm no other apply is running; concurrent applies can corrupt both state and infrastructure.
- **Giant shared state:** one plan touches IAM, networks, databases, and every app. Use lifecycle/ownership splits and least-privilege apply roles per state.
- **Secrets in state:** anyone with read access to state may read database passwords/keys. Encrypt state, restrict backend access, and rotate credentials that were ever stored in plaintext.

### 7.2 Testing infrastructure code

At minimum: format/validate, plan on a test account, assert that a second plan has no changes (**idempotency test**), policy unit tests with positive and negative fixtures, and integration tests for critical modules in ephemeral environments. Destroy test environments reliably; cost guardrails are part of the test harness. Contract tests protect module outputs that other stacks consume.

### 7.3 The rollback illusion

A rollback is only as good as the state it restores:

- App rollback with a completed DB migration can break old code.
- Object storage versioning, queue messages already consumed, or externally sent emails cannot be "rolled back" by reverting a deployment.
- Blue-green switches traffic back, but shared state may already be mutated.
- Infrastructure rollback via `git revert` + apply may not resurrect deleted data (for example, a dropped database).

Design for **forward recovery** where rollback is unsafe: backward-compatible changes, feature flags, compensating actions, and tested restore procedures.

### 7.4 Pipeline compromise

If an attacker can merge to the production branch or change the pipeline definition, they can often deploy code with production privileges. Protections: branch protection with required reviews, CODEOWNERS for pipeline/security paths, short-lived OIDC credentials scoped to protected environments, no production secrets exposed to pull requests, pinning third-party actions by digest, artifact verification, and audit alerts on pipeline/trust-policy changes.

---

## 8. Common misconceptions

- **"We use IaC, so nothing can drift."** People still click in consoles. Drift detection and reconciliation are separate practices; GitOps is not immunity.
- **"GitOps means CI/CD is obsolete."** CI still builds/tests/creates artifacts and updates desired state; GitOps changes how the cluster receives it and adds continuous reconciliation.
- **"Helm is GitOps."** Helm renders templates. GitOps is the pull/reconciliation operating model.
- **"A clean plan means the change is safe."** Plans can miss semantic/provider-side effects and destructive replacement; reviews and tests still matter.
- **"One state file for everything is simplest."** It maximizes blast radius, lock contention, and access exposure.
- **"Rollback is just a redeploy of the previous version."** Not with schema changes, external side effects, or stateful data.
- **"Platform teams should approve every request."** Gatekeeping does not scale; golden paths with guardrails and self-service do.
- **"More environments always reduce risk."** Staging that differs from production can create false confidence; parity and ephemeral preview environments are often more valuable.
- **"Security scans make the supply chain secure."** Scanning is detection; provenance, signing, least-privilege CI, and admission verification change what can run.

---

## 9. Checkpoint

Save your answers as `M7` in your notes.

### Task A — Commit-to-production pipeline

Design the pipeline for JobRunner deployed across four providers and multiple environments. Requirements: IaC for all cloud resources; application code built once and promoted; no long-lived cloud keys; production requires approval; non-idempotent DB migrations are handled; canary or progressive rollout is possible; rollback is defined.

1. Draw the pipeline from pull request to production, naming at least 10 stages.
2. Mark all **trust boundaries** and where credentials are issued/used. Which identity runs plan vs apply vs app deployment? What can each do?
3. Add policy gates (at least four) and testing stages (module tests, policy unit tests, integration/idempotency, smoke tests).
4. Explain how an artifact is verified from build to production, and what stops a manually pushed unsigned image from running.
5. Define rollback for (a) app config change, (b) container image change, (c) schema migration. Which one cannot be a simple revert, and what is the forward plan?

### Task B — IaC state, module, and access layout

You have four providers (AWS, Azure, GCP, Huawei Cloud) and three environments (dev, staging, prod). Propose a repository and state layout.

1. Which states do you split out, and by what criteria (blast radius, lifecycle, ownership)? Show a directory tree.
2. Where does remote state live per provider, and what controls protect it (encryption, versioning, locking, access, backup)?
3. Which resources are created by a bootstrap step before the main IaC? Why can't they be in the same state?
4. How do dev pipelines get blocked from reading or writing prod state and prod credentials?
5. Name three values you must assume are present in state and how you protect/rotate them.

### Task C — Drift in the middle of an incident

At 02:00, an on-call engineer opens a production database security group to their home IP in the console so they can debug a primary failover. At 08:00, the scheduled IaC plan shows it will remove that rule. The incident is still open, and the engineer needs access for another hour.

1. What should the on-call engineer and platform owner do, in order?
2. Why would auto-applying the plan at 08:00 be dangerous? What could break?
3. How should the change eventually be recorded so future plans are clean — and what guardrail might have made the emergency change safer in the first place (for example, just-in-time access through an approved path with audit)?

### Task D — Guardrails as code

Write four policy rules for the JobRunner platform, each as a one-line intent plus enforcement type (preventive, detective, or corrective):

1. Object storage buckets used by JobRunner cannot be public.
2. Every billable resource must carry `app`, `env`, and `owner` tags.
3. Containers in the cluster cannot run as root or use the `:latest` tag.
4. Databases cannot be reachable from the internet; only the application security group can reach the database port.

For each rule, state one positive test, one negative test, and where the check runs (IaC plan, admission, continuous scan). Explain why a rule enforced only in a wiki page is not a control.

### Task E — Golden path and platform product

1. List five capabilities a JobRunner developer should get self-service from an internal platform (for example: service scaffolding, environments, pipeline, observability, secrets, cost dashboard).
2. For each, state what is hidden from the developer and what must remain visible/controllable (cost, SLOs, logs, data location).
3. Define two platform success metrics (adoption, lead time, onboarding time, change failure rate, toil reduction). Avoid vanity metrics like "number of clusters" or "tickets closed".
4. Describe one way the platform could become a gatekeeper and one design choice that prevents it.

### Self-check

A strong answer:

- Pipeline builds one immutable artifact, records digest/SBOM/provenance, signs it, and promotes the same digest; CI uses OIDC federation with separate plan (read-only) and apply roles scoped by provider/environment; production apply sits behind protected environment/approval; third-party actions/dependencies are pinned; admission verifies signatures/digests.
- State layout splits bootstrap/identity, network foundations, data, and app per environment/provider by blast radius/lifecycle. Remote state is encrypted, versioned, locked, backed up, and writable only by scoped apply identities. Names DB passwords/tokens/private keys as state secrets; backend access and rotation protect them. Modules are versioned and outputs are the only cross-state interface.
- Drift response: freeze auto-apply, confirm business need with incident commander, document a temporary exception, use an approved break-glass/JIT access path instead of personal IP if possible, reconcile deliberately (codify or close) after incident. Notes that a revert could also remove a necessary fix if the console change was more than the IP rule.
- Policy rules include intent, positive/negative tests, and enforcement location. Explains preventive vs detective vs corrective and why documentation alone is not enforcement. Tests include e.g. private bucket fixture passes, public ACL fixture fails in plan; untagged resource fails; root/latest pod rejected at admission; DB open to 0.0.0.0/0 fails.
- Platform answer emphasizes self-service, golden path with optional exit, clear ownership/cost/SLO visibility, adoption and flow metrics, and avoiding mandatory gatekeeping.

---

## 10. Key terms

**Desired state** · **idempotency** · **reconciliation loop** · **Infrastructure as Code** · **state file** · **remote backend / state locking** · **drift** · **plan / apply** · **module** · **bootstrap stack** · **GitOps** · **pull-based deployment** · **controller / operator** · **admission control** · **policy-as-code** · **CI/CD** · **artifact digest** · **SBOM** · **provenance / SLSA** · **progressive delivery** · **canary / blue-green / feature flag** · **expand–migrate–contract migration** · **DORA metrics** · **golden path** · **internal developer platform** · **guardrail vs gate**

## 11. Going deeper (optional)

- OpenTofu and Terraform documentation on state, backends, locking, modules, and plan/apply; read one provider's "production state layout" guidance.
- Kubernetes documentation on controllers, reconciliation, admission controllers, and custom resources; Argo CD/Flux documentation for GitOps sync, drift, and secrets handling.
- *Accelerate* (Forsgren, Humble, Kim) for DORA metrics and delivery performance research.
- *Team Topologies* (Skelton & Pais) for team interaction modes and cognitive load.
- SLSA specification, Sigstore/cosign, and OWASP software supply chain guidance for provenance and artifact signing.
- Google SRE Book chapters on release engineering and canarying.

---

[← M6 — Reliability, Distributed Systems, and Operations](m06-reliability-and-operations.md) · [M8 — Architecture, Economics, and Governance →](m08-architecture-economics-and-governance.md)
