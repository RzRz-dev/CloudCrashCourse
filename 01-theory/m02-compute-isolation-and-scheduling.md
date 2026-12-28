# M2 — Compute, Isolation, and Scheduling

**Part I · Theory** · ~2.5–3 hours
[← M1](m01-cloud-as-a-system.md) · [Part I overview](README.md) · [M3 →](m03-data-state-and-consistency.md)

> **Core question:** Where do isolation boundaries end, and how do VMs, containers, microVMs, and functions change the trade-offs in startup, state, density, and operational responsibility?

**You will learn to:**
- Explain how virtual machines, containers, and sandboxes isolate (or fail to isolate) workloads.
- Compare execution models by isolation strength, startup, state, scaling unit, billing, and failure behavior.
- Reason about scheduling, resource requests/limits, bin packing, noisy neighbors, and autoscaling.
- Handle graceful termination and interruption instead of losing work.
- Choose an execution model from workload properties rather than fashion.

---

## 1. From a physical server to a workload

Everything starts with a physical machine: CPU cores, memory, local disks, network interfaces, and a boot process. Cloud compute rents some abstraction of that machine.

Three boundaries matter repeatedly:

1. **Isolation boundary** — what stops one workload from reading or disrupting another.
2. **Scheduling unit** — what the platform places on a host (a VM, a container/pod, a function invocation).
3. **Scaling and billing unit** — what you add, remove, and pay for.

A virtual machine gives you a whole guest operating system. A container packages an application and its user-space dependencies but shares the host kernel. A function is a piece of code invoked by events, with the platform hiding the server between invocations. These are not points on a simple "modernity" ladder; they are different bundles of guarantees and costs.

### Virtual machines

A **hypervisor** creates and runs virtual machines. Type 1 hypervisors run directly on hardware; Type 2 hypervisors run as an application on a host OS. Hardware virtualization extensions let the guest kernel run in a less-privileged mode while the hypervisor controls privileged operations and devices.

Key properties:

- **Strong isolation boundary:** each VM has its own guest kernel. A kernel bug inside a guest does not automatically compromise the host (though hypervisor and hardware bugs exist).
- **Full OS:** you control the kernel, packages, services, and boot process — and you own patching and hardening.
- **Boot overhead:** starting a VM usually takes seconds to minutes, depending on image, boot process, and provisioning.
- **Persistent by default:** local or attached volumes survive restarts (unless the instance is ephemeral or spot/preemptible).
- **Placement:** a VM instance is zonal in most clouds; availability requires multiple instances/zones or a managed feature.

**Cloud instance types** trade vCPU, memory, local storage, network bandwidth, and accelerators. Provider-specific families are labels for ratios and capabilities; the concepts to compare are CPU-to-memory ratio, burstable vs sustained performance, local vs network storage, and network limits.

### Containers

A container is not a lightweight VM. It is an ordinary process (or a small group of processes) on the host kernel with restricted views and resource controls, packaged as an **OCI image** (layers of filesystem content plus configuration).

Linux features doing the work:

- **Namespaces** limit what a process can *see*: PID, mount, network, IPC, UTS, user, cgroup, and others. For example, a PID namespace makes the container's main process appear as PID 1; a mount namespace gives it its own filesystem view; a network namespace gives it its own interfaces and ports.
- **cgroups** limit and account for what a process can *use*: CPU, memory, process count, block I/O. cgroups v2 unify these controllers.
- **Capabilities, seccomp, and LSMs** (SELinux/AppArmor-like) limit what a process can *do*: which privileged operations are allowed and which system calls are permitted.
- **Image layers** provide packaging and caching. A container's writable layer is usually ephemeral; durable data must go to a volume or managed storage.

**The consequence:** containers share the host kernel. A kernel vulnerability reachable from a container can escape to the host unless compensating controls (user namespaces, seccomp, LSMs, patched kernels, minimal capabilities, non-root, microVM isolation) reduce the risk. Containers also boot in milliseconds to seconds because there is no guest kernel to start — but "fast" still depends on image pulls, application startup, and initialization.

### MicroVMs and sandboxed runtimes

A **microVM** combines hardware virtualization (a real guest kernel) with a minimal virtual machine monitor and a tiny device model. The goal is VM-like isolation with container-like startup (often sub-second) and low per-instance memory overhead.

**User-space kernel sandboxes** (gVisor-style) intercept application system calls and implement them in a separate user-space layer, adding a boundary between the workload and host kernel without a full VM. **WASM sandboxes** run compiled bytecode with explicit host capabilities — fast startup, small footprint, but a completely different programming and runtime model from Linux containers.

None of these is universally "more secure". Each shifts the threat model and the compatibility/performance envelope. For high-risk multi-tenant code execution, layers are often combined.

### Serverless functions (FaaS)

A function execution model is event-driven: you supply code and configuration; the platform handles servers, scaling, and patching. Typical lifecycle:

```text
event arrives
   │
   ├─ no warm instance available → COLD START
   │      schedule → download/extract code → start runtime → run initializer
   │
   ▼
invoke handler (one event, or a small batch)
   │
   ├─ warm instance kept for later events → WARM INVOCATION (fast)
   └─ idle for a while → instance reclaimed → next event is cold again
```

Variations exist (one concurrent invocation per instance vs multiple events per instance, provisioned concurrency, snapshots), but the mental model is constant: **you control code, configuration, and limits; the platform controls placement, lifecycle, and capacity**.

Consequences:

- **Statelessness is enforced in practice.** Local disk and memory may persist across warm invocations but can disappear at any time. State belongs in external storage or is passed in the event.
- **Unbounded concurrency can be dangerous.** A sudden event spike can scale out faster than a downstream database can accept. Set concurrency limits, reserved concurrency, or queue-based buffering.
- **Cold starts affect tail latency.** Mitigations include smaller runtimes, fewer dependencies, lazy initialization, keeping instances warm, provisioned/minimum instances, or snapshots. Every mitigation has a cost or operational trade-off.
- **Billing usually tracks invocations × duration × allocated memory**, plus requests and data transfer. Idle time is usually free; steady, high-utilization workloads can be cheaper on provisioned compute.

---

## 2. Comparing execution models

| Property | VM | Container (orchestrated) | MicroVM | Function (FaaS) | Edge WASM |
|---|---|---|---|---|---|
| Isolation boundary | Hypervisor + guest kernel | Host kernel + namespaces/cgroups/LSM | Hypervisor + minimal VMM | Platform-managed sandbox | VM/process + runtime sandbox |
| Typical startup | Seconds–minutes | Milliseconds–seconds | Sub-second–seconds | Milliseconds (warm) to seconds+ (cold) | Milliseconds |
| State | Persistent OS/disk | Ephemeral filesystem; external state | Like VM/container | Ephemeral by design | Ephemeral, limited local state |
| Scaling unit | VM | Container/pod | MicroVM | Invocation/concurrency | Request/instance |
| Scaling speed | Slow | Medium | Medium–fast | Fast (subject to quotas) | Very fast |
| Ops you own | OS, runtime, app, patching | Image, runtime, app config, orchestration | Image/runtime, host abstraction | Code/config; less runtime control | Code + host API contract |
| Cost shape | Per time (+ commitments) | Per node/resource time | Per time/requests | Per request + duration + memory | Per request/compute |
| Strongest fit | Full control, stateful, specialized OS | Long-running services, portability | Untrusted multi-tenant code | Event-driven, spiky, glue | Latency-critical, simple edge logic |
| Main risk | Patching and capacity overhead | Kernel sharing, orchestration complexity | Less mature ecosystem | Cold starts, limits, lock-in | Runtime limits, fragmented tooling |

**No row says "always use containers".** A stateful database might stay on VMs or a managed database; a spiky webhook handler fits functions; a steady high-throughput API may be cheapest on right-sized containers or VMs; untrusted customer code needs strong sandboxing.

---

## 3. Orchestration, scheduling, and resources

Once you have many containers or VMs, a **scheduler** decides which host runs what. Orchestrators like Kubernetes add reconciliation loops: you declare desired state (for example, "3 replicas of this image"), and controllers continuously compare desired vs actual and act.

### Requests, limits, and bin packing

For each workload the scheduler needs to know how much CPU and memory it needs:

- A **request** is what the scheduler reserves on a node. It determines placement and guarantees.
- A **limit** is the ceiling the workload may consume. CPU above the limit is typically throttled; memory above the limit is typically terminated (OOM-killed).

Why this matters:

- **Under-requesting** lets too many pods land on one node; they compete for CPU and memory, causing noisy-neighbor latency and OOM kills.
- **Over-requesting** wastes capacity and money; the node looks busy to the scheduler while real utilization is low.
- **Setting no limits** lets one workload starve others; **setting unrealistic low limits** causes throttling and crashes. Monitor actual usage and tune.
- **Right-sizing is iterative:** start from measured usage (p95–p99, not average), add headroom, then adjust.

**Bin packing** is the scheduler's job of fitting workloads onto nodes. Fragmentation leaves nodes partially used and new pods pending because no single node has enough allocatable memory, even if total free memory is sufficient. Topology constraints (anti-affinity, zone spreading, local disks) further reduce packing efficiency.

### Control loops and autoscaling

Autoscaling is a control system, not a magic button. Every loop has:

1. **A signal** — CPU, memory, requests per second, queue depth, p95 latency, concurrency.
2. **A delay** — metric collection, evaluation window, stabilization window.
3. **An action** — change replica count (horizontal), size (vertical), or add nodes.
4. **A lag** — time for new instances to boot, initialize, and become ready.

Dangerous patterns:

- **Scaling on the wrong signal.** CPU may look idle while requests queue behind a lock or an external dependency. Queue depth or concurrency is often better for workers.
- **Thrashing.** Rapid scale-up/scale-down due to noisy metrics wastes money and destabilizes the system. Use stabilization windows and hysteresis.
- **Node/pod interplay.** Pod autoscaling creates pending pods; node autoscaling adds machines; both take time. If nodes cannot provision due to quota, pods stay pending.
- **Downstream collapse.** Autoscaling the API multiplies load on a database that cannot scale. Use load shedding, connection limits, and backpressure.
- **Stateful scaling.** Scaling stateless replicas is easy; scaling stateful partitions requires rebalancing and can create hotspots.

**Scale-up fast, scale-down carefully** is a common default: being briefly over-provisioned is cheaper than dropping requests, and new capacity takes time to become useful.

### Interruption and graceful termination

Any instance can disappear: deployments, node drains, autoscaling down, spot/preemptible reclamation, hardware failure, or eviction under memory pressure. A well-behaved service handles **termination** explicitly.

Typical orchestrated container termination:

```text
1. Termination requested (deploy, scale-in, drain, reclaim notice)
2. Instance marked "not ready"; load balancer stops routing new requests
3. Termination grace period starts (often 30s, configurable)
4. preStop hook runs (optional) → app receives SIGTERM
5. App stops accepting new work, finishes or checkpoints in-flight work, closes connections
6. Process exits
7. If still running after grace period → SIGKILL
```

Failure modes:

- Long-lived requests or batch jobs exceed the grace period and are killed mid-work.
- The load balancer keeps sending traffic slightly after termination starts (draining delay), so new requests hit a dying instance.
- The app ignores SIGTERM because it runs as PID 1 and has no handler, or handles it slowly.
- State is only in memory and disappears; checkpointing or durable queues are required.

**Spot/preemptible capacity** adds earlier warning and reclaims capacity at lower cost. Use it for interruptible, checkpointed, horizontally scaled work, diversify across instance types and zones, and keep a non-interruptible baseline for critical stateful components. Never assume a fixed warning time across providers or instance types.

---

## 4. Workload-driven selection

Use these questions in order:

1. **Does it need a custom OS, kernel module, specialized hardware, or persistent local state?** → VM or bare metal.
2. **Is it long-running with moderate-to-high sustained utilization, or does it need fine runtime/network control?** → containers/VMs; managed platform if it removes toil.
3. **Is it event-driven, spiky, short, and stateless?** → functions or queue-driven workers; check runtime limits and cold-start sensitivity.
4. **Is it untrusted code from multiple tenants?** → stronger sandbox (microVM or layered isolation), regardless of packaging convenience.
5. **Can the downstream systems absorb its scaling behavior?** If not, add a queue or concurrency limit before adding autoscaling.

**State is the deciding constraint more often than compute.** Stateless services scale horizontally and tolerate interruption; stateful services need replication, failover, backups, and careful capacity planning, whether they run on VMs, containers, or a managed service.

---

## 5. Go deeper

- **Why `latest` tags are not reproducible.** An image tag is a mutable pointer; a digest is immutable. Production deployment should reference a digest or an immutable version, and images should be rebuildable from source.
- **Kubernetes as a pattern, not just a product.** Its real contribution is the reconciliation loop: observe actual state, compare to desired state, act, repeat. Module 7 develops this idea for infrastructure and delivery.
- **Scaling efficiency is not linear.** Queueing theory says latency rises sharply as utilization approaches 100%. Adding replicas helps until a shared dependency (database, lock, third-party API) saturates. Keep headroom and isolate workloads with bulkheads.
- **Concurrency vs parallelism in FaaS.** Many platforms process one event per instance by default; others allow several concurrent events per instance. Concurrency per instance improves utilization and cold-start cost but reduces isolation between invocations and changes memory/CPU sizing.
- **Snapshot and restore startup tricks.** Some platforms snapshot initialized runtimes to cut cold starts. The trade-off is memory footprint, snapshot freshness, and initialization semantics (connections and background threads may not survive snapshots).

---

## 6. Common misconceptions

- **"Containers are tiny VMs."** They share the host kernel and differ in isolation, boot, persistence, and kernel control.
- **"Serverless means no servers."** It means you do not manage servers; limits, cold starts, quotas, and downstream capacity are still yours to handle.
- **"Autoscaling makes any service scalable."** It scales a tier; shared state, queues, and dependencies can remain bottlenecks.
- **"Requests and limits are just billing settings."** They determine placement, stability, and whether your workload is throttled or killed.
- **"Spot is only for hobby projects."** Spot is suitable for fault-tolerant workloads; the mistake is running non-interruptible singleton state on it without a plan.
- **"More replicas are always more reliable."** If replicas share a dependency or amplify retries, more replicas can increase failure probability.

---

## 7. Checkpoint

Save your answers as `M2` in your notes.

### Task A — Workload-fit matrix

Choose an execution model (VM, orchestrated container, microVM, or function) for each workload. Justify with isolation, state, startup, scaling behavior, and cost shape.

1. A PostgreSQL database for a payments system, managed or self-hosted.
2. A stateless public API with a predictable weekday peak and near-zero traffic at night.
3. A thumbnail generator that processes 0–5,000 images in bursts from an upload queue.
4. A 24/7 service running at 70% CPU continuously with strict kernel and networking requirements.
5. A webhook receiver for a third-party provider that sends unpredictable bursts and must respond within 2 seconds.
6. A service executing uploaded customer plugins with untrusted code.

### Task B — Request/limit and termination trace

A pod has `requests: cpu 250m, memory 256Mi` and `limits: cpu 500m, memory 512Mi`. The node has 2 vCPU and 4 GiB allocatable.

1. How many such pods can the scheduler place? What happens under load if average usage is 700m CPU?
2. Memory grows to 600Mi. What happens, and why is memory different from CPU here?
3. Draw the termination sequence for this pod during a rolling deployment. Mark three places where a request or a unit of work can be lost, and one fix for each.

### Task C — Autoscaling versus startup

An API needs **240 requests/s at peak**. One replica serves **12 requests/s** while meeting latency targets. Container startup takes **60 seconds**, and metrics need **30 seconds** of data before the autoscaler reacts. Traffic doubles from **120 to 240 requests/s in 20 seconds**.

1. What is the steady-state replica count at peak?
2. Why can reactive autoscaling alone not cover the 20-second ramp? Show the timing.
3. Propose two changes (one capacity change and one speed or demand-management change). State a cost or latency trade-off for each.

### Task D — Explain-back

In 150–250 words, explain why a team might run the same application as a container, as a function, and on a VM in different circumstances. Use isolation, state, startup, and scaling in your answer.

### Self-check

A strong answer:

- Chooses models by workload properties, not slogans: likely VM/managed DB for (1), containers for (2) and (4), functions or queue-driven containers for (3) and (5), stronger sandboxing (microVM/layers) for (6) — with defensible exceptions.
- Computes `floor(2 / 0.25) = 8` pods by CPU and `floor(4 GiB / 256 MiB) = 16` by memory, so CPU limits placement to 8 pods. At 700m each, CPU throttles at 500m; sustained CPU above request creates contention. Memory at 600Mi exceeds the limit and the container is OOM-killed because memory is not compressible like CPU.
- Gives a termination sequence with readiness removal, draining delay, SIGTERM handling, grace period, and SIGKILL; identifies concrete loss windows (load balancer draining, in-flight request, uncheckpointed work, ignored signal) and fixes (preStop/drain delay, graceful shutdown, checkpoint/ack after completion, explicit signal handler).
- Computes `240 / 12 = 20` replicas at peak (10 at the ramp start) and notes that detection (30s) + startup (60s) = 90s is far longer than the 20s ramp. Reactive scaling cannot save it; pre-warmed capacity/predictive scaling/reserved capacity or faster startup plus rate limiting/queueing are needed, each with a cost or latency trade-off.
- Explains that shared kernel and process model drive container trade-offs; functions add cold-start and state limits; VMs give full control at higher operational cost.

---

## 8. Key terms

**Hypervisor** · **guest kernel** · **namespace** · **cgroup** · **OCI image** · **microVM** · **WASM sandbox** · **cold start** · **warm invocation** · **request vs limit** · **bin packing** · **noisy neighbor** · **autoscaling lag** · **graceful termination** · **drain** · **spot/preemptible interruption** · **reconciliation loop**

## 9. Going deeper (optional)

- Linux man pages: `namespaces(7)`, `cgroups(7)`, `seccomp(2)` — primary sources for container mechanics.
- Kubernetes documentation: "Requests and Limits", "Pod Lifecycle", "Node-pressure Eviction", and "Horizontal Pod Autoscaling" — read after this module.
- Firecracker and gVisor design papers/documentation for isolation-vs-overhead trade-offs.
- Google SRE Book chapter on "Handling Overload" and "Addressing Cascading Failures" — complements the autoscaling discussion.

---

[← M1 — The Cloud as a System](m01-cloud-as-a-system.md) · [M3 — Data, State, and Consistency →](m03-data-state-and-consistency.md)
