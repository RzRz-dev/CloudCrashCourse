# Part I — Theory: Provider-Independent Mental Models

**Time:** ~24 hours across 8 modules plus a 2-hour design review.
**Goal:** Understand *how cloud systems actually work* before learning any provider's product names. By the end you should be able to reason about isolation, state, networks, identity, failure, automation, and cost using mechanisms and trade-offs — not slogans.

This part is deliberately deeper than a typical "cloud fundamentals" overview. Each module covers the standard concepts, then goes into the non-obvious parts: where the abstractions leak, how systems fail, and which trade-offs you are really making.

---

## How to study each module

Use the same loop for every module:

1. **Predict (5 min).** Read the module's "Core question" and write a short answer *before* reading. Being wrong now makes the reading stick.
2. **Read and draw.** Read actively; for each major section, draw the mechanism yourself. One diagram per module is the minimum.
3. **Teach back without notes.** Explain the module's core question out loud in 3–5 minutes, or write a one-page explain-back. If you need notes, you are not done.
4. **Complete the checkpoint.** Do the paper exercises. Use the **Self-check** at the end to grade yourself honestly.
5. **Record gaps.** Add unresolved questions to your journal and revisit them before the next module.
6. **Keep provider names out of your explanations unless comparing design choices.** Product names are Part III. Mechanisms and trade-offs are forever.

There are no answer keys. The self-check lists what a strong answer includes; producing and defending it is the exercise.

> **Where to put your work:** keep your notes and checkpoint artifacts in your own notes file or a `work/` folder. This directory contains the course material, not model answers.

---

## Module map

| # | Module | Core question | Beyond the basics | Checkpoint artifact |
|---|---|---|---|---|
| [M1](m01-cloud-as-a-system.md) | The Cloud as a System | What is actually being rented, and where do control, trust, and failure boundaries sit? | Control vs data plane, failure-domain math, shared responsibility, lock-in | System map + availability calculations |
| [M2](m02-compute-isolation-and-scheduling.md) | Compute, Isolation, and Scheduling | Where do isolation boundaries end, and how do VMs, containers, and functions change the trade-offs? | Kernel sharing, cgroups, microVMs, cold starts, bin packing, interruption | Workload-fit matrix + termination trace |
| [M3](m03-data-state-and-consistency.md) | Data, State, and Consistency | What does your data guarantee under lag, partition, and failure — and what does it cost? | Quorums, isolation anomalies, replication lag, erasure coding, outbox/sagas, caches | Storage decision table + consistency diagnoses |
| [M4](m04-networking-in-the-cloud.md) | Networking in the Cloud | How does a packet move through cloud networks, and which controls and costs apply at each hop? | Stateful vs stateless filtering, L4/L7, anycast, private connectivity, egress economics | CIDR plan + packet walk + egress analysis |
| [M5](m05-identity-security-and-trust.md) | Identity, Security, and Trust | Who is allowed to do what, under which conditions, and what happens when a trust boundary breaks? | Policy evaluation, confused deputy, workload identity, envelope encryption, supply chain | Identity inventory + threat model |
| [M6](m06-reliability-and-operations.md) | Reliability, Distributed Systems, and Operations | What does "reliable" mean in user terms, and how do you design for failure instead of hoping? | SLOs and burn rates, idempotency, retries, consensus, DR strategies, postmortems | SLO spec + failure/DR analysis |
| [M7](m07-automation-iac-and-platform-engineering.md) | Automation, IaC, and Platform Engineering | How do you make infrastructure reproducible, reviewable, and safe to change? | State and drift, reconciliation, GitOps, supply chain, progressive delivery, golden paths | Delivery pipeline design + state layout |
| [M8](m08-architecture-economics-and-governance.md) | Architecture, Economics, and Governance | How do you choose between architectures that are all "correct", and who pays for the difference? | Cell-based design, Little's Law, unit economics, FinOps, migration, lock-in, sovereignty, sustainability | Cost model + ADRs + migration plan |
| [Review](design-review.md) | Part I Design Review | Can you defend the capstone design before writing any cloud code? | Integration of all eight modules | Capstone brief with diagrams, ADRs, SLO, and cost hypothesis |

---

## Progress tracker

- [ ] M1 — System map and availability calculations
- [ ] M2 — Workload-fit matrix and termination trace
- [ ] M3 — Storage decision table and consistency diagnoses
- [ ] M4 — CIDR plan, packet walk, and egress analysis
- [ ] M5 — Identity inventory and threat model
- [ ] M6 — SLO spec and failure/DR analysis
- [ ] M7 — Delivery pipeline design and state layout
- [ ] M8 — Cost model, ADRs, and migration plan
- [ ] Design review — complete capstone brief

## What "done" means for Part I

- You can explain each module's core question for 5 minutes **without notes**.
- Each checkpoint has a written artifact and a diagram — not just a copied definition.
- You can name at least two trade-offs and two failure modes for each major design choice.
- The capstone brief passes the rubric in [design-review.md](design-review.md): every major choice has an alternative considered, a failure story, and an owner/cost/security consequence.

Start with [M1 — The Cloud as a System](m01-cloud-as-a-system.md).
