# M5 — Identity, Security, and Trust

**Part I · Theory** · ~3–3.5 hours
[← M4](m04-networking-in-the-cloud.md) · [Part I overview](README.md) · [M6 →](m06-reliability-and-operations.md)

> **Core question:** Who is allowed to do what, to which resource, under which conditions — and what happens when a trust boundary breaks?

**You will learn to:**
- Model security as trust boundaries, identities, capabilities, and risk rather than a checklist.
- Explain how modern authorization combines roles, attributes, resource policies, guardrails, and session context.
- Replace long-lived secrets with workload identities and short-lived credentials, and understand where that still goes wrong.
- Design envelope encryption and key management without confusing "encrypted" with "accessible only to the right people".
- Threat-model a system, recognize privilege-escalation paths, and reason about supply chain, multi-tenancy, audit, and compliance.

---

## 1. Security is a design property

Security protects assets against adversaries and accidents. The useful properties:

- **Confidentiality:** only authorized parties can read data.
- **Integrity:** data and code are not altered without detection.
- **Availability:** authorized users can access the system (Module 6).
- **Authenticity and accountability:** actions can be attributed to an identity, and evidence exists afterward.

Three habits matter more than any individual control:

1. **Assume breach.** Design so one compromised credential, container, or service does not grant the whole estate. Minimize blast radius and require re-verification at each boundary.
2. **Least privilege.** Every human, service, and pipeline gets only the permissions needed, for only as long as needed, on only the resources intended. This is an ongoing process, not a one-time JSON file.
3. **Defense in depth.** Identity, network, encryption, policy, monitoring, and process overlap. No single control is trusted to be perfect.

**Zero trust** (NIST SP 800-207) is the operating model behind these habits: do not grant implicit trust because a request comes from "inside the network"; verify identity and device/context per request; apply least privilege dynamically; assume compromise. Zero trust is not a product and does not mean "firewalls are obsolete"; it changes *what you trust and why*.

### Threat modeling

A lightweight, repeatable method:

1. **Draw the data-flow diagram:** external entities, processes, data stores, and the flows between them.
2. **Mark trust boundaries:** browser → edge, edge → app, app → database, app → queue, CI/CD → cloud control plane, your account → provider, tenant A → tenant B.
3. **Ask what can go wrong** at each flow using **STRIDE**:
   - **S**poofing — pretending to be another identity.
   - **T**ampering — changing data or code.
   - **R**epudiation — denying an action because logs/identities are weak.
   - **I**nformation disclosure — reading data or metadata without authorization.
   - **D**enial of service — making the system unavailable or too costly.
   - **E**levation of privilege — turning limited access into more access.
4. **Prioritize** by likelihood and impact; record mitigations and **residual risk**.
5. **Revisit** when the architecture, data, or trust relationships change.

A threat model that lives only in a document is theater. The useful output is a short list of concrete changes (narrow a permission, add a condition, validate an input, add a test) and what you consciously accept.

---

## 2. Identity: humans, workloads, and sessions

Every request is made by *some* identity, including requests made by automation. Most cloud incidents start with an identity that had too much access or lived too long.

### Human identities

- **Workforce identities** should be individual, centrally managed, federated to an enterprise directory where possible, and protected with phishing-resistant MFA (passkeys/FIDO2-style security keys; TOTP is weaker than phishing-resistant factors).
- **Root/owner accounts** are break-glass identities: locked away, MFA-protected, never used for daily work, alerted on use, and with recovery codes stored offline.
- **Joiner–mover–leaver** lifecycle: provisioning, role changes, and timely deprovisioning. Orphaned accounts and stale API keys are common initial-access vectors.
- **Privileged access** should be just-in-time, scoped, logged, and reviewed. Standing production admin rights for everyone is a design smell.
- **No shared accounts.** They destroy accountability and make revocation guesswork.

### Machine identities

Workloads need credentials to call cloud APIs and each other. Options, in increasing preference:

1. **Long-lived static keys** embedded in config, images, or CI variables. Easy and dangerous: they leak via Git, logs, build artifacts, snapshots, and laptops, and remain valid until manually revoked.
2. **Secrets stored centrally** (vault/secret manager) with rotation. Better than embedding, but the workload still needs a credential to fetch the secret — the "secret zero" problem.
3. **Platform-issued workload identity with short-lived credentials.** The platform attests the workload (VM instance, Kubernetes ServiceAccount, function, OIDC-federated CI job, process) and issues a token or temporary credentials scoped to a role. Examples of the pattern: instance metadata roles, managed identities, Kubernetes-to-cloud identity bindings, OIDC federation from CI, mTLS identities.

The last option reduces standing risk, but has its own failure modes: overly broad role permissions, every pod on a node inheriting the node's role, a metadata endpoint reachable by server-side request forgery (SSRF), or a CI trust policy that accepts the wrong repository or branch. Identity issuance must be scoped and validated just like any other control.

### Federation, SSO, and tokens

- **SAML** and **OIDC** are the common federation protocols for single sign-on. OIDC sits on top of OAuth 2.0 and returns an **ID token** (signed assertions about the user, for the client) while OAuth 2.0 issues **access tokens** (authorization to call an API). They are not interchangeable: do not send an ID token as an API bearer token.
- OAuth 2.0 **scopes** are coarse API capabilities (for example, `jobs:write`), not a full application authorization model. Validate tokens server-side: signature, issuer, audience, expiry, and relevant claims. Never trust a token just because it is a JWT.
- **Short expiry and refresh** limit stolen-token utility. **Audience** restriction prevents a token for service A from being replayed to service B. **Sender-constrained tokens** (mTLS-bound or DPoP-style) reduce replay risk.
- **Service-to-service** authentication can use mTLS with short-lived certificates, signed workload tokens, or OIDC/OAuth client credentials. Whichever you choose, the receiving service must still authorize the caller for the specific action.

---

## 3. Authorization: how a decision is made

Authorization answers: *may principal P perform action A on resource R in context C?*

Think of every authorization system as evaluating **principal + action + resource + context**:

```text
principal  ──►  is it who it claims to be?
action     ──►  read, write, delete, invoke, assume role, decrypt...
resource   ──►  which bucket/key/table/row/tenant/queue?
context    ──►  MFA present? network? time? tenant? encryption? session tags?
```

### The policy evaluation mindset

Cloud authorization usually combines several policy sources:

- **Identity-based policies** attached to a user, group, or role.
- **Resource-based policies** attached to a resource (bucket, queue, key, function) that may grant access to external principals.
- **Boundaries and organizational guardrails** that cap the maximum permissions any identity in an account/folder/project can have.
- **Session policies/tags and conditions** attached at the moment of role assumption or request.
- **Trust policies** that decide *who may assume a role or impersonate an identity*.

The exact algebra differs by provider, but the mental model is stable:

- Most systems are **default deny**.
- An **explicit deny** usually overrides any allow.
- Effective permission requires passing **every applicable layer** (identity policy AND boundary/guardrail, plus resource policy or same-account trust where required).
- Conditions narrow *when* a permission applies: MFA present, resource tag matches, caller belongs to tenant, request uses TLS, source network is expected.

Do not memorize one provider's policy language yet. Learn to ask: *which policy types apply here, which one denies, and what is the maximum effective permission?*

### Authorization models

| Model | Decision basis | Strength | Weakness | Example |
|---|---|---|---|---|
| **ACL** | Explicit per-resource list | Simple, precise | Does not scale with users/resources | A file shared with one user |
| **RBAC** | Role assigned to identity; role bundles permissions | Understandable, auditable | Role explosion; coarse for fine-grained data | "Support agent", "Billing admin" |
| **ABAC** | Attributes of principal, resource, action, context | Scales with tags; contextual | Needs reliable attributes/tag governance | "Team = resource.team and env = prod read-only" |
| **ReBAC** | Relationships between identities and resources | Natural for sharing hierarchies | More complex to implement and audit | "Owner, editor, viewer of folder/project" |

Real systems combine them: RBAC for job functions, ABAC conditions for environment/tenant/classification, resource policies for cross-account sharing, and relationship checks for collaboration features.

### Least privilege in practice

1. Start from **capabilities**, not existing policies: "the worker must read one queue, write one object prefix, update one table".
2. Grant the narrowest actions and resources; avoid wildcards (`*`, `service:*`) in production.
3. Add **conditions** where available (resource tags, VPC endpoint, MFA, tenant, encryption context).
4. **Separate duties:** the pipeline that deploys code should not also be able to grant arbitrary permissions or read all secrets.
5. **Right-size continuously:** remove unused permissions, review role trust, rotate credentials, and alert on sensitive actions.
6. **Treat data-plane and control-plane permissions separately:** reading objects from a bucket is not the same as changing its policy; reading a secret is not the same as rotating it.

### Privilege-escalation paths

Limited permissions can chain into full compromise. Examples of generic escalation patterns:

- **Assume/pass a more privileged role to a compute service** you can control, then run code as that role.
- **Create credentials for another identity** or reset its password/token.
- **Modify a role's trust relationship** so a principal you control can assume it.
- **Read a secret used by a more privileged workload**, or read environment variables/snapshots containing credentials.
- **Edit a policy or restore an older policy version** that had broader permissions.
- **Write code or configuration consumed by a privileged system**, including container images, pipeline definitions, or scheduled functions.
- **Escalate through a confused deputy:** trick a trusted service into using its permissions on your behalf.

This is why least privilege analysis is graph analysis, not a line-by-line policy review. A harmless-looking permission can complete an escalation chain only when combined with another.

---

## 4. Workload identity and secrets in depth

### The secret-zero problem and federation

A workload that can read all secrets still needs one initial credential. Modern platforms avoid static root credentials by **federating trust**:

```text
CI job (OIDC token from identity provider) ──► cloud STS/policy check ──► short-lived role credentials
Kubernetes ServiceAccount token ──► platform identity bridge ──► short-lived cloud credentials
VM instance ──► platform-attested metadata identity ──► short-lived credentials
```

Critical details:

- **Trust conditions are the security boundary.** For CI, accepting "any OIDC token from this provider" is effectively passwordless open access. The role trust must constrain issuer, audience, **subject** (specific repository and branch/environment), and usually require protected environments/approval for production.
- **Fork and pull-request pipelines are attacker-controlled.** Do not expose production credentials to workflows triggered by untrusted pull requests. Use separate read-only paths and explicit approvals.
- **Scope to the workload, not the node or namespace.** If every pod shares the node's cloud role, one compromised pod owns every permission that role has.
- **Metadata endpoints are an SSRF target.** Require session tokens for metadata access where supported, block pod access to metadata from untrusted workloads, and never let user-supplied URLs hit it.
- **Short-lived credentials are not harmless.** A leaked token works until expiry; keep lifetimes short, scope narrow, detect anomalies, and revoke sessions when needed.

### Secrets management

Secrets include passwords, API tokens, private keys, connection strings, and encryption keys. Rules:

- **Never in Git** (including history, notebooks, tests, infra state, and CI logs). Secret scanning is a backstop, not the control.
- Inject at runtime from a secret manager or workload identity; prefer dynamic, short-lived database credentials where available.
- Rotate regularly and immediately on suspected exposure. Rotation must be **tested**; an untested rotation is an outage waiting to happen.
- Encrypt secrets at rest and in transit, restrict who can read them, and log access. A secret-read permission is highly privileged.
- Prefer avoiding secrets: workload identity, signed tokens, and mTLS remove many stored credentials entirely.

### Tokens and certificates comparison

| Credential | Lifetime | Best use | Main risk |
|---|---|---|---|
| Static API key | Until rotated/revoked | Legacy integration only | Leaks persist indefinitely; hard to scope/attribute |
| Cloud temporary credentials | Minutes–hours | Workloads calling cloud APIs | Broad role, SSRF against metadata, leaked logs |
| OIDC ID/access token | Minutes | Federated SSO and API calls | Wrong audience, unvalidated claims, token replay |
| mTLS certificate | Short, auto-rotated | Service-to-service identity, zero-trust links | Poor rotation/key custody; revocation complexity |
| OAuth client secret | Until rotated | Legacy service-to-service | Static secret; prefer workload federation |
| SSH key/password | Until rotated | Break-glass/legacy admin | No central revocation/audit; avoid standing access |

---

## 5. Encryption and key management

Encryption turns readable data into ciphertext; it does not decide who may ask the system to decrypt it. **Access to keys is equivalent to access to the data.**

### Three states

- **At rest:** disks, object storage, databases, backups, snapshots, logs, queues. Provider-managed encryption by default is table stakes; regulated or multi-tenant workloads may need customer-managed keys for control over rotation, revocation, and separation.
- **In transit:** TLS between clients and edges, between services, and to databases/message brokers; mTLS inside the application network. Encrypting only at the edge leaves internal links readable.
- **In use:** data is normally plaintext in memory during processing. **Confidential computing** (hardware trusted execution environments) can isolate code/data from the host hypervisor and operator, with **remote attestation** proving which code is running. It shrinks the trusted computing base but does not fix application bugs, weak authorization, or side-channel attacks, and adds operational complexity and performance trade-offs.

### Envelope encryption and KMS/HSM

```text
Data ──encrypted by──► Data Encryption Key (DEK) ──stored alongside ciphertext
                              │
                              │ DEK is wrapped (encrypted) by
                              ▼
                    Key Encryption Key (KEK) held in KMS/HSM
                              │
                              └─ KMS never exports root key material; grants Decrypt only to authorized roles
```

Why envelope encryption: it limits how much data a single key handles, keeps bulk encryption fast, makes per-tenant/per-object keys practical, and lets you rotate a KEK without re-encrypting all data. KMS/HSM access policies, logging, and key rotation are critical controls.

Other essentials:

- **Do not confuse "encrypted" with "confidential from the provider".** With provider-managed or customer-managed cloud KMS keys, the provider's control plane may still be part of the trust boundary; HSM, hold-your-own-key, and client-side encryption shift it.
- **Lose the key, lose the data.** Backups, disaster recovery, and key deletion/rotation must be planned together. Set key deletion to a safe waiting period and require explicit approval.
- **Crypto-shredding:** deleting per-tenant keys makes all ciphertext encrypted under them unrecoverable, which is useful for tenant deletion — provided no plaintext copies, backups without the key relationship, or caches remain.
- **Key rotation** limits reuse and enables recovery from compromise, but rotation alone does not revoke a stolen plaintext copy. Revocation + re-encryption may be needed.
- **Separate key administrators from data users:** a KMS administrator who can change key policies can often grant themselves decrypt access. Use dual control and least privilege for key policies.

### Data classification and lifecycle

Classify data (public, internal, confidential, restricted) and map each class to storage, encryption, access, retention, backup, masking/tokenization, and deletion requirements. Data you never collected and logs that never contained secrets are the cheapest data to protect. Apply the same care to **derived copies**: caches, search indexes, analytics extracts, backups, snapshots, and test data.

---

## 6. Network and tenant isolation

Encryption and IAM do not replace segmentation. Module 4's controls implement parts of the security model:

- **Deny-by-default network paths** between tiers and tenants; allow only required flows, including egress.
- **Private access** to managed services (private endpoints) and management interfaces (identity-aware proxy/bastion), not public admin ports.
- **Default-deny east-west policies** in container platforms, with explicit service-to-service rules.
- **WAF/DDoS** reduce commodity attacks; they do not substitute for secure code, rate limits, and safe defaults.
- **Log and monitor** control-plane audit events, data-plane access, flow logs, DNS logs, and WAF events. An attacker with valid credentials is invisible to network controls alone.

### Multi-tenant isolation models

If you build a SaaS, you isolate tenants from each other. Three broad patterns:

| Model | Isolation | Cost/density | Typical risk | Fit |
|---|---|---|---|---|
| **Silo** — dedicated resources per tenant | Strongest; separate accounts/stacks/databases/keys | Highest per-tenant cost and operational overhead | Operator error in provisioning; more things to patch | Regulated, large, or high-risk tenants |
| **Pool** — shared resources, tenant-aware data | Weakest physical separation; relies on authorization and data partitioning | Most efficient, scales to many small tenants | One missing tenant filter leaks everything; noisy neighbor | Many small tenants, strong app-level controls |
| **Bridge** — shared platform with some dedicated components (for example, dedicated DB or key) | Tunable | Balanced | Complexity of two models; inconsistent controls | Mixed tiers (free vs enterprise) |

In a pool model, every data access path must enforce tenant identity: database policies/row-level security, object key prefixes plus authorization, cache keys, queue message tenant IDs, background jobs, analytics, logs, and **admin/support tools**. Add explicit negative tests ("tenant A cannot read tenant B") to CI. Per-tenant keys can add cryptographic isolation even in shared storage. No isolation model survives a privileged administrator with unrestricted access; administrative access needs its own controls and audit.

---

## 7. Supply chain, audit, and compliance

### Build and deploy is a trust boundary

The pipeline can deploy code and access cloud roles, so it is as sensitive as production. Controls that matter:

- **Least-privilege CI identities** federated via OIDC, scoped per repository/environment, with production deployments gated by protected environments and approval.
- **Pinned dependencies and images** (versions and digests), lockfiles verified in CI, private registries where appropriate. Protect against typosquatting and dependency confusion.
- **Artifact integrity:** generate an **SBOM** (software bill of materials), sign images/artifacts, verify signatures at admission, and record provenance (where/how it was built). SLSA-style provenance levels are a roadmap, not a badge to chase.
- **Build once, promote the same artifact** through environments; do not rebuild production from a branch after staging passed.
- **Scan** code, dependencies, containers, IaC, and secrets, but don't treat scanning as sufficient. Enforce, triage, and patch.
- **Separate duties:** a compromised application repo should not be able to silently change production IAM guardrails.

### Audit, detection, and response

- **Audit logs** answer "who did what, when, from where, to which resource, and did it succeed." Enable control-plane audit logging everywhere, centralize it in a separate protected account/project, restrict write access, and alert on sensitive changes (policy edits, root use, key deletion, audit-log tampering).
- **Data-plane and application logs** complement audit logs; correlate by request/trace ID. Avoid logging secrets or personal data.
- **Preventive vs detective controls:** policies and guardrails prevent some actions; alerts, anomaly detection, and log review catch what gets through. Use both.
- **Incident response phases:** prepare (runbooks, contacts, access paths that still work during an outage) → detect/analyze → contain (revoke credentials/sessions, isolate workload, block network) → eradicate root cause → recover (from known-good state) → post-incident review. Preserve evidence before cleanup when feasible.
- Tabletop exercises and credential-compromise runbooks are part of security architecture.

### Compliance and legal context

Frameworks and attestations (SOC 2, ISO 27001, PCI DSS, HIPAA, GDPR, etc.) describe controls or obligations; they are **not proof that your system is secure**. In cloud:

- The **shared responsibility model** applies to compliance too. You inherit provider certifications for infrastructure, but you own how you configure and use the services.
- **Data residency/sovereignty** concerns where data is stored and processed; sovereignty also touches who can legally access it and which jurisdiction governs. Data location is necessary but not sufficient.
- Keep an inventory of **subprocessors**, data flows, retention, and cross-border transfers.
- Evidence should be produced by automation (IaC, logs, policy checks), not assembled manually once a year.

---

## 8. Go deeper: common failure patterns

### The confused deputy

A privileged service acts on behalf of a caller. If it does not carefully verify *which caller* and *which resource* the request is for, an attacker can use the service's permissions for their own benefit.

Generic example: your CI role trusts a third-party deployment service's account so it can deploy on your behalf. The trust policy allows `AssumeRole` from that account without an external ID or conditions. Another customer of the same service tricks it into assuming your role. Fixes: unique **external IDs** or tightly scoped subject conditions, exact role/resource targeting, audience restrictions, least-privilege role, and audit alerts on role assumption.

### CI trust policy is authorization code

An OIDC trust policy like "any workflow in org X may assume this production role" lets a compromised or malicious workflow deploy anything. Write conditions as code: repository, branch/ref, environment, workflow identity, audience, and protected environment approvals. Test that pull-request tokens are denied.

### Encryption without access design

Encrypting a bucket with a customer-managed key while 40 principals can decrypt still exposes data. Key policies and IAM are part of the encryption design. Similarly, an encrypted backup whose key is deleted is permanently lost data, and a database encrypted at rest is still readable to anyone with a valid application login.

### The observability and admin back doors

Support/admin tools that can impersonate tenants or query production data are high-value targets. Require strong authentication, just-in-time elevation, scoped queries, redaction, approval for sensitive actions, and tamper-evident audit logs. The same applies to "temporary" debug endpoints and public dashboards.

---

## 9. Common misconceptions

- **"It's in a private network, so it's trusted."** Network location is not identity. Internal workloads and compromised credentials can move laterally; zero trust verifies each request and limits east-west access.
- **"We have MFA, so account takeover is prevented."** MFA helps, but session-token theft, OAuth consent phishing, CI trust misconfiguration, and overbroad roles bypass it. Protect sessions and trust policies too.
- **"Encryption solves access control."** Keys and IAM decide who can decrypt. Encryption protects against certain exposures, not against authorized-but-malicious access.
- **"We use roles, so we have no static keys."** A role with `*` permissions or a role any repo can assume is not least privilege. The trust policy and permissions are the security boundary.
- **"Compliance certification means we're secure."** It means controls were assessed at a point in time; implementation drift and logic flaws remain your problem.
- **"Audit logs are immutable by default."** Administrators with write access can often tamper unless logs are shipped to a separate, append-only/protected destination and alerted on.
- **"Rotation is optional if the key is encrypted."** Encrypted secrets can still leak through logs, memory, CI variables, and snapshots. Rotation and revocation are recovery mechanisms, not luxuries.
- **"Deleting the resource deletes the data."** Backups, snapshots, replicas, caches, logs, search indexes, and analytics copies disagree. Data deletion is a lifecycle problem.

---

## 10. Checkpoint

Save your answers as `M5` in your notes.

### Task A — Identity inventory and authorization table

For JobRunner (API, worker, queue, database, object storage, CI/CD, human operator, end user), build a table with columns:

`Principal | Type (human/workload) | Authenticates via | Actions allowed | Resources | Conditions/expiry | Where credential lives`

Include at least: platform admin/break-glass, CI/CD deployer, API runtime, worker runtime, database, and an external user/client. Then list three permissions you deliberately **withheld** from each runtime identity and why.

### Task B — STRIDE threat model

Using your JobRunner data-flow diagram from earlier, pick three trust boundaries (for example: client → API, API/worker → cloud services, CI/CD → cloud control plane, tenant → tenant). For each boundary, identify at least two credible threats across the STRIDE categories, one preventive control, one detective control, and the residual risk.

At least one threat must involve a **valid but compromised identity**, not an anonymous attacker.

### Task C — Least-privilege policy reduction

A worker identity is initially given this illustrative policy on all resources (capability names are generic, not real provider syntax):

```json
{
  "Effect": "Allow",
  "Action": [
    "storage:*",
    "database:*",
    "queue:*",
    "secrets:Read",
    "keys:Decrypt",
    "logs:Write",
    "identity:PassRole",
    "identity:CreateAccessKey"
  ],
  "Resource": "*"
}
```

The worker actually needs to: consume messages from one queue; read/write objects under one prefix in one bucket; update job rows in one database table; read one application secret; write logs. It must not administer IAM, rotate keys, or delete buckets.

Rewrite the policy in capability terms with resources and conditions. Identify at least three escalation paths the original policy enables (for example, combined with another permission or a compromised workload).

### Task D — Trust policies and confused deputies

1. A third-party cost-reporting service needs read-only billing access to your account. Its onboarding guide says "create a role that trusts our account ID". Explain the confused-deputy risk and list four controls that reduce it.
2. Your CI/CD workflow authenticates to the cloud using OIDC federation. The trust policy currently accepts `repo:your-org/*` and any branch. Describe how an attacker could exploit this via a pull request, and write the conditions you would require for a production deploy role.

### Task E — Encryption and key access

1. Draw the envelope-encryption flow for JobRunner attachments. Who can decrypt: the API, the worker, a human admin, the key administrator? What additional control stops a key administrator from reading all objects?
2. The team rotates a customer-managed key monthly. Does that protect against a stolen plaintext object? Does it protect against a leaked old key? Explain.
3. A tenant asks for deletion under a data-protection policy. List all places JobRunner data may still exist after deleting the primary database row and object, and how per-tenant keys or lifecycle policies help.

### Task F — Multi-tenant isolation decision

A B2B SaaS stores health records for 200 enterprise tenants: 10 large hospitals and 190 small clinics. Choose silo, pool, or bridge. Describe three layers of tenant enforcement, one negative test you would automate, and one noisy-neighbor or cost trade-off.

### Self-check

A strong answer:

- Builds a complete inventory where every runtime uses a scoped, short-lived identity, no shared human admin account exists, break-glass is offline/locked and alerted, and CI/CD is separate from runtime with no ability to read production data or modify guardrails.
- Produces threats that are specific and actionable (for example, stolen CI token used to assume prod role; worker SSRF reading metadata credentials; tenant ID omitted in a background job; poisoned image tag), with preventive and detective controls and honest residual risk.
- Removes wildcards and resource `*`; scopes the secret and decrypt permission to the worker's specific secret/key; removes `identity:PassRole`, `identity:CreateAccessKey`, and storage/database administration; adds conditions (bucket prefix, table, queue, encryption context, role session). Names escalation paths from pass-role + compute, credential creation, secret access, and wildcard storage/DB.
- Explains the confused deputy using a unique external ID/subject constraint, least-privilege role, exact resource targeting, session duration limits, and audit alerting; writes OIDC conditions on repository + protected branch/environment + audience, blocking forks and arbitrary branches.
- Separates key administration from key use (dual control, restricted key policies, grants scoped with encryption context), notes that rotation limits future exposure but not already-stolen plaintext/ciphertext with a live key, and lists backups, snapshots, replicas, caches, logs, search/analytics copies, and object versions for deletion.
- Chooses a defensible tenancy model (often bridge or silo for hospitals, pool for small clinics), names enforcement at identity + data + key/network layers, and includes automated negative tests and admin-path controls.

---

## 11. Key terms

**CIA triad** · **least privilege** · **defense in depth** · **zero trust** · **threat model / STRIDE** · **trust boundary** · **identity vs role vs policy** · **RBAC / ABAC / ReBAC** · **explicit deny** · **permission boundary / guardrail** · **trust policy** · **confused deputy** · **privilege escalation** · **federation (SAML/OIDC)** · **access token vs ID token** · **workload identity** · **secret zero** · **OIDC federation** · **envelope encryption** · **KMS / HSM** · **customer-managed key** · **crypto-shredding** · **confidential computing / TEE** · **SBOM** · **provenance / signing** · **audit log** · **multi-tenant silo/pool/bridge** · **shared responsibility (compliance)**

## 12. Going deeper (optional)

- NIST SP 800-207, *Zero Trust Architecture*; NIST SP 800-63 (digital identity) for authentication concepts.
- NIST SP 800-57 for key management and NIST SP 800-190 for container security.
- *Threat Modeling: Designing for Security* by Adam Shostack; OWASP Threat Dragon / STRIDE resources for lightweight practice.
- *Google BeyondCorp* papers and the SLSA framework (supply-chain levels) for zero-trust and provenance mental models.
- Your provider's IAM policy simulator/evaluator documentation — use it in Part III to verify these concepts against real policy engines.

---

[← M4 — Networking in the Cloud](m04-networking-in-the-cloud.md) · [M6 — Reliability, Distributed Systems, and Operations →](m06-reliability-and-operations.md)
