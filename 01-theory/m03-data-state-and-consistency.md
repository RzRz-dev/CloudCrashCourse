# M3 — Data, State, and Consistency

**Part I · Theory** · ~3 hours
[← M2](m02-compute-isolation-and-scheduling.md) · [Part I overview](README.md) · [M4 →](m04-networking-in-the-cloud.md)

> **Core question:** What does your data actually guarantee under lag, partitions, and failures — and what does each guarantee cost in latency, availability, and complexity?

**You will learn to:**
- Distinguish durability, availability, backup, and consistency, and stop using them interchangeably.
- Choose between block, file, object, relational, key-value, cache, queue, and analytical stores from access and consistency needs.
- Reason about replication lag, quorums, erasure coding, isolation anomalies, and distributed writes.
- Recognize when a cache, ledger, queue, or event flow will silently violate correctness.
- Explain what "exactly-once" means and design for idempotent effects.

---

## 1. Four words that are not synonyms

| Property | Question it answers | Counterexample that breaks the confusion |
|---|---|---|
| **Durability** | Will the data still exist and be intact later? | A replicated volume survives disk failure but not `DROP TABLE` replicated everywhere. |
| **Availability** | Can I read/write the data now? | A strongly consistent system can refuse writes during a partition to avoid divergence. |
| **Backup / recoverability** | Can I restore a correct earlier state after logical or human damage? | Replicas copy the bad migration in milliseconds; a backup from yesterday does not. |
| **Consistency** | What values can a reader observe after writes? | An available async replica may show an old value for seconds. |

**Redundancy is not backup.** Replication protects against hardware failure by copying data; it also copies mistakes, malicious deletes, and corruption faster. **Snapshots are not automatically backups** either: a snapshot in the same account can be deleted with the account, may be crash-consistent rather than application-consistent, and is only useful if you have tested a restore.

Three design questions:

1. **What is the source of truth?** Name exactly one authoritative store per fact. Caches, search indexes, materialized views, and replicas are derived copies.
2. **What can be lost or stale, and for how long?** Use RPO (maximum acceptable data loss) and RTO (maximum acceptable time to recover), defined in Module 6.
3. **What is the failure story?** Node loss, zone loss, region loss, accidental delete, bad schema migration, credential leak. If your answer to all of them is "replicas", you have not thought about backup.

### Point-in-time recovery (PITR)

Databases achieve PITR with a **base backup + a continuous log archive** (write-ahead log or binary log). Restore = restore the base backup, then replay the log to a chosen timestamp just before the damage. The archive interval bounds RPO (for example, a 5-minute log archive interval means up to ~5 minutes of loss in the worst case). Restores are done into a *new* instance and verified before cutover; practice the runbook before you need it.

---

## 2. Storage abstractions

| Abstraction | Interface / unit | Typical strengths | Watch out for |
|---|---|---|---|
| **Block** | Raw volume attached to compute; you put a filesystem on it | Random I/O, low latency, databases, boot disks, snapshots | Tied to a zone/instance; resizing and resizing filesystems; snapshots are crash-consistent; sharing one volume across writers usually requires a cluster filesystem |
| **File** | Shared directory over NFS/SMB-like protocols | Lift-and-shift shared files, home dirs, CMS | Latency and throughput depend on network; lock semantics vary; not ideal for heavy random I/O at scale |
| **Object** | HTTP API; immutable whole objects in buckets with keys and metadata | Effectively unbounded, cheap at scale, static assets, media, backups, logs, data lakes | Not a filesystem; replacing an object rewrites it; list/overwrite visibility and consistency depend on the service; request and retrieval costs; no general POSIX semantics |
| **Managed relational** | Tables, SQL, transactions, constraints | Joins, multi-row transactions, constraints, mature tooling | Vertical and shard limits; connection limits; failover and lag behavior varies |
| **Key-value / document / wide-column** | Key or document/row API | High scale, flexible models, partitioned access | Limited transactions/joins; consistency and hot-key behavior depend heavily on the system |
| **Cache** | In-memory get/set, TTL | Microsecond–low-millisecond reads, offload databases | Not durable source of truth; eviction and invalidation; cold-start stampedes |
| **Queue / log** | Messages or append-only partitions | Decoupling, buffering, retries, event replay | Delivery is usually at-least-once; ordering is per partition; retention and DLQ behavior must be designed |

**Object storage is not a mounted disk.** Even when a gateway exposes it as files, operations remain whole-object replacements or ranged reads. Concurrent writers to the same key usually mean last-writer-wins with lost updates. Use versioning/conditional writes and unique keys, not locking assumptions from filesystems.

---

## 3. Replication, quorums, and erasure coding

Replication keeps extra copies. The key choices:

- **Synchronous:** the write is acknowledged after one or more replicas confirm. Lower RPO, higher latency, and availability depends on how many acknowledgements are required.
- **Asynchronous:** the write is acknowledged before replicas catch up. Lower latency and higher availability during replica loss, but lag creates stale reads and data-loss risk on failover (RPO > 0).
- **Single-leader:** one replica accepts writes and orders them; followers apply the log. Simple, but the leader is a write bottleneck and failover takes time.
- **Multi-leader / leaderless:** multiple replicas accept writes; conflicts need resolution (last-writer-wins, version vectors, CRDTs, application merging). Last-writer-wins silently discards concurrent updates.

### Quorums

In a leaderless system with `N` replicas, `W` write acknowledgements required, and `R` replicas read per read:

```text
If R + W > N, every read quorum overlaps every write quorum in at least one replica.
```

Examples with `N = 5`:

| W | R | R + W > N? | Consequence |
|---:|---:|---|---|
| 2 | 2 | No (4 ≤ 5) | Fast, but a read can miss the latest write; stale reads possible |
| 3 | 3 | Yes (6 > 5) | Waits for a majority on each side; tolerates 2 unavailable replicas; highest latency of the three |
| 1 | 5 | Yes (6 > 5) | Writes very available, reads require all replicas; any unavailable replica blocks reads |

Nuances: overlap only guarantees the latest value is *present* among the read replicas — the system must detect which version is newest (versions, read repair, conflict resolution). Sloppy quorums and hinted handoff can break the simple overlap argument. Quorum latency is roughly the **slowest replica in the quorum**, so cross-region quorums pay WAN latency.

### Erasure coding

Instead of copying the whole object three times, split it into `k` data shards and `m` parity shards. Any `k` of the `k + m` shards reconstruct the object.

| Scheme | Storage overhead | Shard losses tolerated | Notes |
|---|---:|---:|---|
| 3× replication | 3.0× | 2 of 3 copies | Simple, fast rebuild from one intact copy, higher storage cost |
| Erasure coding `6 + 3` | (6+3)/6 = 1.5× | 3 shards | Half the storage of 3× replication in this example; rebuild needs network/CPU and is slower; poor fit for tiny random writes |

Erasure coding is common in object storage and large data systems. Trade-offs: **storage savings vs rebuild cost, write amplification, latency, and small-object inefficiency**. Durability claims are design targets with assumptions (independent failures, maintenance windows), not warranties against operator error.

---

## 4. Consistency is a spectrum

"Consistent" means different things depending on who is asking:

- **Linearizable / strong:** every operation appears to take effect atomically at a single point and respects real-time order. Once a write completes, every later read sees it.
- **Sequential:** operations appear in some total order consistent with each client's program order, but not necessarily real time.
- **Causal:** operations that are causally related (a reply after a comment) are seen in that order; concurrent operations can differ across replicas.
- **Read-your-writes:** a client sees its own completed writes. Other clients may be behind.
- **Monotonic reads:** once a client sees a value, later reads do not go backward to an older value.
- **Eventual:** if updates stop, replicas eventually converge. Gives no bound unless the system states one.

Many real systems are **tunable per operation**: a profile read can be eventually consistent; a password change or balance read must be read-your-writes or strong.

### CAP and PACELC without the folklore

- **CAP:** during a network partition, a distributed system must choose between remaining **available** for writes/reads on both sides and maintaining **consistency** (linearizability) across them. Partitions happen, so "pick two of three" is misleading; the real choice is what to do *when* a partition occurs.
- **PACELC:** if **P**artition, choose **A** or **C**; **E**lse (normal operation), choose **L**atency or **C**onsistency. Even without partitions, synchronous replication and coordination cost latency.

Systems make this trade-off *per operation and per data item*, not once for the whole product. A "CP system" may still serve stale reads in a degraded mode; an "AP system" may offer strong consistency for specific keys.

### Replication lag in practice

With an asynchronous follower, common anomalies are:

1. **Read-after-write violation:** you update your bio on the leader, refresh, and the read hits a lagging follower showing the old bio.
2. **Non-monotonic read:** refresh 1 hits an up-to-date replica, refresh 2 hits an older replica; content goes backward.
3. **Causal violation:** a reply appears before the comment it answers.

Mitigations: route reads that require freshness to the leader; pin a user session to a replica; use read-your-writes tokens (write returns a log position the replica must reach); read from a quorum; use synchronous replication for critical writes. Each adds latency, load on the leader, or reduced availability.

---

## 5. Transactions and isolation

**ACID** describes transaction guarantees inside a database:

- **Atomicity:** all changes commit or none do.
- **Consistency:** application-defined invariants and constraints hold after commit. (This is not CAP's "C"!)
- **Isolation:** concurrent transactions do not see each other's uncommitted or partially applied state in ways the isolation level forbids.
- **Durability:** a committed transaction survives the promised failures.

### Isolation levels and anomalies

Exact behavior depends on the engine (MVCC, locks, snapshot isolation), but the conceptual levels are:

| Level | Prevents | Still possible |
|---|---|---|
| Read Uncommitted | Nothing (rarely offered honestly) | Dirty reads |
| Read Committed | Dirty reads | Non-repeatable reads, phantoms |
| Repeatable Read | Non-repeatable reads (rows stable within a transaction); phantom behavior varies | Phantoms in some engines; write skew under snapshot-based implementations |
| Snapshot Isolation | Readers see a consistent snapshot; no dirty/non-repeatable reads | **Write skew** and some lost-update patterns unless the engine adds checks |
| Serializable | All anomalies incompatible with some serial order | Lower concurrency, more aborts/retries |

Two anomalies worth remembering:

- **Lost update:** two transactions read `balance = 100`, each adds 10 and writes 110; one update disappears. Fix with an atomic increment, row lock (`SELECT ... FOR UPDATE`), or optimistic concurrency (version check).
- **Write skew:** two doctors are on call; the rule is at least one. Each transaction sees two doctors on call, removes itself, and both commit. Under snapshot isolation each read a valid snapshot, but together they violate the invariant. Fix with serializable isolation (SSI), explicit conflict locking, or a constraint the database enforces.

Under snapshot isolation, a **write-write conflict** on the same row aborts one transaction, but disjoint writes that violate a cross-row invariant (write skew) can both commit. Serializable isolation is the strong guarantee; it may abort more transactions, so applications need retry logic.

---

## 6. Distributed writes: outbox, sagas, and "exactly-once"

### The dual-write problem

Updating a database and publishing to a queue are two separate systems. If the database commit succeeds and the publish fails (or vice versa), state diverges. Retrying the whole operation can duplicate the effect; doing neither loses the event. There is no atomic transaction across an arbitrary database and message broker without extra machinery.

**Transactional outbox:**

```text
One local DB transaction:
  INSERT/UPDATE business row (e.g., job = pending)
  INSERT outbox row (event payload, job_id, created_at)
COMMIT  ← state and intent to publish become durable together

Separate relay/publisher:
  reads unsent outbox rows, publishes to queue, marks sent
  (at-least-once: publishing may repeat if the relay crashes before marking)
```

Consumers must therefore be **idempotent**. An **inbox/dedupe table** records processed message IDs or idempotency keys in the same transaction as the business effect, so a redelivery becomes a no-op.

**Sagas** handle long-running processes across services: a sequence of local transactions, each with a compensating action for rollback (refund, cancel reservation). They are eventually consistent, intermediate states are visible, and compensations can themselves fail — so sagas need idempotent steps, monitoring, and manual recovery paths. They are not "distributed ACID".

**Two-phase commit (2PC)** gives atomic commit across resource managers but blocks under coordinator failure, holds locks, and scales poorly across WAN or heterogeneous services. It is a valid tool in some tightly coupled systems, not a default for microservices.

### Delivery semantics

- **At-most-once:** send and forget; messages can be lost.
- **At-least-once:** retry until acknowledged; duplicates are possible.
- **Exactly-once delivery:** mostly a marketing simplification; even brokers that offer "exactly-once" semantics limit the scope (for example, within a Kafka transaction) and cannot atomically control your external side effects (email, payment, object write).

**Design for idempotent effects** instead: assign an idempotency key per logical operation; record key + result atomically with the side effect when possible; reject or return the stored result on duplicates. Make downstream APIs idempotent (deterministic resource keys, conditional creates) where possible.

---

## 7. Partitioning, caches, and analytical data

### Sharding and partitioning

Split a dataset across nodes so it can grow beyond one machine.

- **Hash partitioning** spreads load evenly but loses efficient range scans; range queries fan out.
- **Range partitioning** supports scans and ordering but risks hotspots (for example, a monotonically increasing timestamp key where all new writes hit the last partition).
- **Secondary indexes** may require scatter-gather across partitions; query patterns must drive the key, not the other way around.
- **Rebalancing** moves data, consumes network/IO, and temporarily increases failure risk. Plan key cardinality and hotspots in advance.
- **Consistent hashing** reduces data movement when nodes join/leave compared with naive `hash % N`, but still has hot-key and operational limits.

### Caching

Cache-aside flow: read cache → miss → read source of truth → populate cache with TTL → return. Caching buys latency and reduces source load, and costs correctness and invalidation complexity.

- **Invalidation** is the hard part. Write-through or explicit invalidation reduces staleness; TTL bounds it rather than eliminating it. Versioned cache keys make updates atomic (write new key, update pointer).
- **Stampede / thundering herd:** many keys expire together or a hot key is evicted, and requests hit the database at once. Mitigate with request coalescing/single-flight, per-key locks, TTL jitter, or refresh-ahead.
- **Cache is not the source of truth.** Losing a cache should degrade latency, not lose data. Never store the only copy of an accepted write in a cache unless it is designed as a durable system of record.

### OLTP vs OLAP

- **OLTP (transactional):** row-oriented, normalized, many small reads/writes, point lookups, strong per-row transactions.
- **OLAP (analytical):** columnar scans, aggregations over large history, batch loads, fewer updates.
- Running large analytics on your OLTP primary steals I/O and locks. Move data to a warehouse/lakehouse with batch or streaming pipelines.
- **Stream processing** distinguishes **event time** (when it happened) from **processing time** (when it arrives). Late events require watermarks or allowed lateness; windowing and ordering are design choices.

---

## 8. Consensus and coordination (conceptual)

Some facts need agreement across a cluster even during failures: who is the leader, what the current configuration is, who holds a lock/lease. Consensus protocols (Raft, Paxos) maintain a **replicated log** where a majority quorum (`floor(N/2) + 1`) agrees on each entry in order.

- With 3 voters, one can fail; with 5, two can fail. Even numbers add no failure tolerance and usually add latency.
- If a leader is partitioned from the majority, it must stop making authoritative decisions. Some systems add **leases/fencing tokens** so an old leader's delayed writes are rejected.
- Consensus is coordination, not a high-throughput data store: quorum round-trips across regions add latency. Use it for small critical metadata and leadership (service discovery, configuration, distributed locks/leases), not as a general-purpose database.
- Clocks are not perfectly reliable across machines; do not build correctness on "the timestamp says so" unless the system explicitly provides bounded-clock guarantees.

For most application developers, the practical rule is: **prefer a system that already implements coordination correctly** over inventing lock protocols with Redis or databases.

---

## 9. Common misconceptions

- **"Replication is backup."** No: it propagates deletes, corruption, and bad migrations. Backups need independence, retention, immutability, and tested restore.
- **"Eventual consistency means data loss."** It means convergence without a time bound unless specified; loss depends on replication acknowledgment/write concerns.
- **"Strong consistency is always better."** It costs latency and availability. The right level is per operation.
- **"ACID means no concurrency bugs."** ACID depends on using the right isolation level and correct transactions; write skew and lost updates happen under weaker levels or bad code.
- **"NoSQL is automatically faster and cheaper."** You trade query flexibility and transactions for a particular access pattern. Bad keys cause hotspots just as bad schemas and missing indexes hurt relational databases.
- **"11 nines durability means I don't need backup."** Durability claims generally cover independent infrastructure failures, not operator error, account compromise, or region-wide events.
- **"Exactly-once is a broker setting."** End-to-end exactly-once effects require idempotency and transactional design in the consumer.

---

## 10. Checkpoint

Save your answers as `M3` in your notes.

### Task A — Storage and consistency decisions

For each dataset, name the primary store abstraction, the consistency/freshness need, a backup/retention policy, and one concrete failure story.

1. Payments ledger: balance and double-entry rows.
2. User profile: name and avatar URL; read on every page load.
3. Uploaded images and generated thumbnails.
4. Login sessions and rate-limit counters.
5. Product analytics click events used for weekly dashboards.
6. JobRunner metadata: job status, idempotency keys, and queue events.

### Task B — Quorum and erasure-coding math

1. With `N = 5`, compare `(W=2, R=2)`, `(W=3, R=3)`, and `(W=5, R=1)`. For each: does `R + W > N` hold, how many unavailable replicas can writes tolerate, and what is the latency intuition?
2. An object store uses erasure coding `10 + 4` instead of 3× replication. What is the storage overhead? How many shard losses can it tolerate? Name two costs that do not appear in the overhead ratio.

### Task C — Diagnose and fix

Identify the anomaly or guarantee violation, then propose a concrete fix and its cost.

1. Two support agents load the same ticket (version 7), each changes the owner and saves the whole row. The second save wins.
2. Two doctors are on call; the rule is at least one. Each opens their own session, sees two doctors on call, removes themselves, and both commit.
3. A user updates their display name, refreshes immediately, and a read replica shows the old name for three seconds.
4. An order service commits an order row, then calls the queue and the call times out. The client retries the whole request; a second order and a second message appear.

### Task D — The JobRunner write path

A job submission must: store metadata in a relational database, publish a message to a queue, and return a job ID.

1. Explain why "insert row, then publish" and "publish, then insert row" both have a failure window. Name the anomaly each creates.
2. Design a transactional-outbox flow that makes the database state and publishing intent atomic. Where can duplicates still occur, and how does the worker make processing idempotent?
3. The worker writes a result object to object storage and updates the job row to `completed`. Describe a crash-and-retry sequence that could double-write or leave inconsistent state, and how you would make the result write idempotent.

### Self-check

A strong answer:

- Picks a primary store per dataset and names the source of truth: relational/ledger DB for (1) and (6), relational or document store plus cache for (2), object storage for (3), cache with TTL or a specialized low-latency store for ephemeral sessions/rate limits, append-only log + analytical store for (5). Explains durability/backup independently of availability.
- Computes quorum results correctly: `(2,2)` has no guaranteed overlap; `(3,3)` has overlap, tolerance of 2 unavailable replicas, and majority latency; `(5,1)` writes need all replicas (low write availability) and reads are cheap. For `10 + 4`: overhead `14/10 = 1.4×`, tolerates 4 shard losses, with rebuild I/O/CPU and lower small-write efficiency as hidden costs.
- Diagnoses (C1) lost update → optimistic version check or row lock/atomic update; (C2) write skew under snapshot isolation → serializable isolation/SSI, explicit lock, or constraint; (C3) read-after-write violation → route to leader, read-your-writes token, or stronger replication; (C4) dual-write/retry duplication → idempotency key + outbox/inbox.
- Designs the outbox correctly: business row + outbox row commit in one local transaction; relay publishes at-least-once; worker dedupes message IDs in an inbox/dedupe table or idempotency key with the side effect; deterministic object keys and overwrite/conditional create make retries safe; "completed" is written only after the result is durable.
- Explains failures from first principles, not by naming products.

---

## 11. Key terms

**Durability** · **availability** · **RPO/RTO** · **snapshot** · **point-in-time recovery (PITR)** · **block/file/object storage** · **synchronous vs asynchronous replication** · **quorum (R + W > N)** · **erasure coding** · **linearizability/eventual consistency** · **CAP/PACELC** · **read-your-writes** · **ACID** · **snapshot isolation** · **write skew** · **lost update** · **outbox** · **saga** · **idempotency key** · **at-least-once** · **hot partition** · **cache stampede**

## 12. Going deeper (optional)

- Kleppmann, *Designing Data-Intensive Applications* — chapters on replication, partitioning, transactions, distributed systems trouble, and consistency/consensus.
- Jepsen analyses — real-world case studies of consistency claims under partitions; read the methodology, not just the verdicts.
- PostgreSQL documentation on transaction isolation and write-ahead logging; any managed database's backup/PITR documentation (later, in Part III).
- The original "Sagas" paper (Garcia-Molina & Salem) and microservices.io's outbox/saga pattern descriptions.

---

[← M2 — Compute, Isolation, and Scheduling](m02-compute-isolation-and-scheduling.md) · [M4 — Networking in the Cloud →](m04-networking-in-the-cloud.md)
