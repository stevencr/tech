---
title: "The Lock Expired. The Old Owner Is Still Writing."
slug: "the-lock-expired-the-old-owner-is-still-writing"
subtitle: "A lease can expire without stopping the process that once held it. Fencing tokens turn temporary ownership into an enforceable ordering rule at the resource boundary."
category: "Distributed Systems"
description: "A senior-level deep dive into distributed leases, stale lock holders, fencing tokens, monotonic epochs, atomic resource-side validation, idempotency, and the limits of Redis-style locks—with database examples and failure-injection experiments."
date: "2026-12-30"
readingTime: 22
tags: [distributed-systems, concurrency, leases, fencing-tokens, consistency, databases, reliability]
---

A worker acquires a distributed lock. It starts updating a shared resource. Then the process is paused: perhaps the VM is suspended, the runtime performs a long garbage collection, the host is starved of CPU, or the network disappears.

The lock service cannot hear from the worker. Its lease expires. Another worker acquires the lock and starts doing the same job.

Then the first worker wakes up.

It still has its thread stack, local variables, open sockets and a perfectly plausible belief that it owns the lock. It may not even know that the lease expired. Unless the protected resource can reject its late operation, both workers can write.

This is the uncomfortable gap in many distributed-lock designs:

> A lock service can revoke ownership in its own state. It cannot reach into a paused process and revoke instructions that process will execute later.

The solution is not a more aggressive heartbeat or a shorter timeout. The resource being protected must participate in the protocol. One practical mechanism is a **fencing token**: a monotonically increasing ownership epoch attached to every operation, which the resource checks atomically before accepting the effect.

## 1. A distributed lock is not a remote mutex

A mutex works because threads share a machine-level synchronisation environment. The runtime and operating system coordinate access to a memory location. A thread blocked on a mutex does not independently continue executing the critical section.

A distributed lock is a protocol between independent processes communicating over a network. A lock service records ownership and answers requests, but it cannot synchronously suspend an owner when it changes that record.

A lease-based API usually works like this:

1. Client A asks for a lock.
2. The service grants it for a bounded interval.
3. A periodically renews the lease.
4. If renewals stop, the service eventually allows another client to acquire it.

This provides liveness: a dead client does not hold a lock forever. But expiry is a statement about the lock service's authority state, not proof that the old process has stopped.

Consider the timeline:

~~~text
time   lock service       worker A             worker B       storage
----   ------------       --------             --------       -------
t0     grant token 41 --> owns lease
t1                        begins work
t2                        process pauses
t3     lease 41 expires
t4     grant token 42 -----------------------> owns lease
t5                                            write(token 42) -> accept
t6                        resumes
t7                        write(token 41) --------------------> ?
~~~

If storage accepts the final write merely because worker A once acquired the lock, the lock has not protected the resource. The old request may have been delayed in a network queue, held by a proxy, or not even sent until the process resumed.

The same failure appears in leader election. A node may be elected leader, become isolated, lose leadership, and later continue emitting commands. It is not enough for the election service to know that a newer leader exists. The downstream system must reject commands from an obsolete leader.

### Failure is not only a crash

The dangerous cases are those in which execution continues after the authority assumption has become false:

- Stop-the-world garbage collection or runtime suspension.
- VM pause, live migration or host hibernation.
- CPU starvation or scheduler delays.
- A network partition in one direction.
- A long debugger pause.
- A request accepted by an intermediary and delivered much later.
- A retry loop that outlives the lease that authorised the original attempt.

A timeout detects a lack of timely communication. It does not prove why communication stopped.

## 2. Why checking the lease before every write is insufficient

A tempting repair is to ask the lock service whether the lease is still valid immediately before writing. That narrows the race window, but does not close it:

1. A asks the lock service, which confirms lease 41 is valid.
2. A is paused.
3. Lease 41 expires.
4. B receives lease 42 and writes.
5. A resumes and sends the write it had already authorised locally.

The check and the side effect occur in different systems. There is no atomic transaction spanning the lock service's answer and the storage mutation.

This is a time-of-check-to-time-of-use problem (TOCTOU). A successful check establishes a fact at one instant; it does not make that fact remain true until a later operation.

A local expiry timer has the same limitation. It can help a well-behaved client stop work promptly, but it is not an authority the resource can trust. Clock skew, clock adjustments, runtime pauses and message delay all complicate the claim.

**The protected resource must validate authority as part of accepting the operation.**

## 3. Fencing tokens turn ownership into an ordered epoch

A fencing token is an identifier issued with each successful lock acquisition. It must increase monotonically: every new ownership generation receives a value greater than all earlier generations.

For example:

- Worker A receives token 41.
- A pauses and its lease expires.
- Worker B receives token 42.
- Storage accepts B's write and records that token 42 has been observed.
- A resumes and submits token 41.
- Storage rejects it because 41 is older than 42.

The token does not stop A from running. It makes A's stale effects rejectable.

The resource maintains a high-water mark:

~~~text
highest_token_seen = 41

receive write(token = 42):
    if token < highest_token_seen:
        reject
    else:
        apply write
        highest_token_seen = 42

receive write(token = 41):
    reject
~~~

No synchronised wall clocks are needed to compare 41 and 42. The resource does not need to know when A's lease expired. It only needs to know that it has already accepted a newer ownership epoch.

### A random lock value is not a fencing token

Many lock recipes generate a random value when acquiring a Redis key. That value is useful for conditional release: a client can delete the key only if the value still matches its own acquisition value. This prevents an old owner from deleting a newer owner's lock after its TTL expires.

It does not order writes. Random identifiers have no natural before/after relationship.

There are two distinct concerns:

- **Ownership identity:** is this client releasing or renewing the exact lock instance it acquired?
- **Fencing order:** is this operation from an older ownership generation than one already accepted by the resource?

An opaque random value can solve the first problem. A monotonically increasing epoch solves the second. A robust protocol may need both.

## 4. The token issuer must preserve ordering across failures

The important property is not that the token is an integer. It is that allocation has a single, durable ordering across all successful acquisitions.

A process-local counter is not enough. If the lock service restarts and resets its counter to zero, a stale client with token 900 could appear newer than a fresh owner with token 1. A random UUID is unique with overwhelming probability, but it is not monotonic.

Possible sources include:

- A consensus-backed sequence or revision from a coordination service.
- A transactionally incremented database row, if every acquisition is serialised through it.
- A sequential ephemeral-node number from a coordination system.
- A durable generation counter owned by the lock authority.

The Chubby lock service paper describes sequencers: opaque values containing lock identity, mode and generation information. The client passes the sequencer to the server whose operation is protected; that server checks it rather than trusting the client's assertion. This is the same architectural principle as fencing: move validation to the boundary where the protected effect occurs.

A token need not be consecutive. Gaps are harmless. It must be ordered and never reused in a way that makes an old owner appear current.

### Do not assume every version number is a fence

Raft terms, log indices, transaction IDs, node versions and sequential node numbers are sometimes suggested as epochs. Do not select one by name alone. Ask:

- Does it advance for every acquisition of this protected resource?
- Can two independent lock paths issue values from separate counters?
- Can snapshot restore or disaster recovery roll the counter backwards?
- Does the resource compare tokens in the same scope in which they were allocated?
- Can a token be reused after deletion and recreation of the lock key?

A globally increasing value is convenient, but a per-resource increasing value is often sufficient. What matters is that every competing owner for the same resource participates in one ordered sequence.

## 5. The check must be atomic with the effect

Fencing is incomplete if the application reads the high-water mark, checks it in application code, and then writes separately. That reintroduces TOCTOU:

~~~text
A: read highest_token = 40
B: read highest_token = 40
B: write with token 42; set highest = 42
A: write with token 41; set highest = 41   <-- stale overwrite
~~~

The comparison, state mutation and high-water update must be one atomic operation from the resource's perspective.

### PostgreSQL: conditional update as the serialization point

Keep the highest accepted epoch beside the protected state:

~~~sql
CREATE TABLE protected_resource (
    resource_id   text PRIMARY KEY,
    highest_fence bigint NOT NULL DEFAULT 0,
    payload       jsonb NOT NULL,
    updated_at    timestamptz NOT NULL DEFAULT now()
);
~~~

A conditional update compares the token and mutates the row atomically:

~~~sql
UPDATE protected_resource
SET payload = $3,
    highest_fence = $2,
    updated_at = now()
WHERE resource_id = $1
  AND highest_fence <= $2
RETURNING resource_id;
~~~

The row-level update is the serialization point. If it returns no row, the caller must distinguish a missing resource from a stale token (or perform a diagnostic read after the failed mutation).

Keep the comparison and mutation in one statement or transaction. Never read the high-water mark, return to application code, and issue an unconditional update later.

The less-than-or-equal comparison permits repeated operations with the same token. That may be correct when one lease holder performs multiple writes. It does not provide exactly-once execution: retries with the same token may still apply the same command twice.

If the resource needs idempotent replay, include an operation ID and persist its result in the same transaction.

### The activation gap

Here is a subtle limitation. A has token 41 and its lease expires. B acquires token 42, but B has not yet contacted storage. A's delayed write with token 41 arrives first.

Storage has only seen 41, so it may accept it. Later B's token 42 supersedes it.

Fencing guarantees that once the resource has observed a newer epoch, older epochs cannot subsequently overwrite it. It does not magically inform every resource of a newly granted lease before the new owner performs its first operation.

If the requirement is stronger—no old owner may write after the lock service grants a new owner—then the new epoch must be installed at the resource before the new owner is allowed to proceed:

1. Acquire new ownership and receive token 42.
2. Register or activate token 42 at the protected resource.
3. Only after activation succeeds, perform protected operations.
4. Resource rejects all tokens below 42.

The activation step must itself be ordered and durable. If the resource cannot be reached, the new owner must not assume it is safe to proceed.

This distinction is critical when translating the simple fencing-token diagram into a real system.

## 6. Fencing does not replace idempotency

Fencing orders ownership generations. It does not deduplicate retries within one generation.

Imagine worker B owns token 42 and sends a payment instruction. The payment service processes it, but the response is lost. B retries with token 42. Both requests have a valid fence. The payment could happen twice.

Use an idempotency key for the business operation, and persist the key and outcome atomically with the side effect wherever possible:

~~~sql
CREATE TABLE operation_result (
    operation_id text PRIMARY KEY,
    resource_id  text NOT NULL,
    fence_token  bigint NOT NULL,
    result       jsonb NOT NULL
);
~~~

A transaction can check whether the operation ID already has a committed result. If so, return that result. Otherwise validate the fence, apply the effect and record the operation ID.

| Mechanism | Question it answers |
|---|---|
| Lease | How long does the coordinator consider this owner current? |
| Ownership token | Which acquisition instance is this client referring to? |
| Fencing epoch | Is this operation older than an ownership generation already accepted by the resource? |
| Idempotency key | Has this logical operation already been applied? |
| Optimistic version | Is the resource still at the version this update was based on? |

Many systems need more than one. A lock is not a universal substitute for concurrency control.

## 7. The database is often already the better lock service

Before introducing Redis, ZooKeeper, etcd or a custom lock service, ask whether the protected resource can arbitrate the work itself.

If the work is a database mutation, a transaction, unique constraint, row-level lock, compare-and-swap update or optimistic concurrency version may be enough.

A job claim can be expressed as one atomic update:

~~~sql
UPDATE jobs
SET status = 'running',
    claimed_by = $2,
    claim_version = claim_version + 1,
    claimed_at = now()
WHERE id = $1
  AND status = 'pending'
RETURNING claim_version;
~~~

Only one competing worker can change the row from pending to running. The returned version can act as a fencing epoch for later updates to that job, provided every subsequent mutation checks it.

A common architecture is:

- Use a lease to allocate work and recover from dead workers.
- Use a monotonically increasing claim version as the fence.
- Require every write to the job record to include that version.
- Use idempotency keys for external effects.
- Make the database the final authority for state transitions.

This is simpler to reason about than trying to make a separate lock service and a database behave as one atomic system.

## 8. Redis locks: what they solve and what they do not

A common single-instance Redis lock acquisition is conceptually:

~~~text
SET lock:report:daily random-owner-value NX PX 30000
~~~

NX means set only if the key does not exist; PX gives it a TTL in milliseconds. Release must compare the stored owner value and delete only if it matches. A blind delete can delete a lock acquired by another client after the first lease expired.

This is an important ownership-safety detail, but it does not make a random owner value a fencing token. If a client pauses beyond the TTL, wakes up and sends a stale write to an external system, Redis cannot stop that write.

Redis's distributed-lock documentation discusses safety and availability assumptions for lock acquisition across instances. The application still has to protect the actual resource. A successful lock acquisition is not proof that an external storage service will reject every stale operation.

For correctness-sensitive writes, ask:

- Does the lock service issue an ordered token for each acquisition?
- Can the protected resource validate it?
- Is validation atomic with the write?
- Is the token counter durable across failover and restore?
- What happens if a new lease is granted but its owner cannot activate the epoch at the resource?

If the resource cannot validate the token, the lock may still be useful as a best-effort efficiency mechanism—avoiding duplicate expensive work—but it is not a complete mutual-exclusion guarantee for external side effects.

## 9. Clocks, leases and the pause budget

Leases still need time. The lock service must decide when a grant expires, and the client needs to stop initiating work when it can no longer safely rely on the grant.

A machine's wall clock can jump because of time synchronisation or manual adjustment. A monotonic clock is designed for measuring elapsed time within one machine, but its readings are not generally comparable across hosts. A lease protocol must state its clock and delay assumptions rather than quietly assuming all clocks agree.

A conservative client may stop work before nominal expiry, leaving a safety margin for clock-rate uncertainty, scheduling delay and network round trips. This improves cooperative behaviour. It does not replace fencing, because a process can be paused after its final local check and before the effect reaches the resource.

A useful engineering rule:

**Treat lease expiry as a reason for the client to stop. Treat fencing as the resource's defence when the client fails to stop.**

These are complementary controls.

## 10. Fencing beyond database rows

### Object storage

If an object store supports conditional writes based on an ETag or generation number, use that version precondition to prevent lost updates. A fence can be included in object metadata or the object key, but metadata alone does not reject a stale overwrite.

One approach is to write immutable generation-specific objects, then atomically update a small manifest or pointer using a conditional version match. The manifest becomes the serialization point. Consumers read only the generation it references.

### Message brokers

A consumer group or partition assignment can move to a new consumer while an old consumer is still running. An epoch is useful only if the broker or downstream sink checks it. Kafka's producer epochs and transactional producer identity illustrate how a broker can reject stale producer instances for operations within its own protocol.

But broker-side producer fencing does not automatically fence a separate database or HTTP API called by the consumer. The downstream resource needs its own protection or the side effect must be coordinated through a transactional pattern.

### External services you do not control

If a third-party API has no conditional-write mechanism, no idempotency key, and no way to carry an epoch that it validates, you cannot impose true fencing from the client side alone.

You can reduce risk with a serialising proxy, durable command queues, idempotency records and reconciliation. But be precise about the guarantee. A proxy that forwards a request and then loses its own lease can still have an in-flight request arrive late at the third party.

Sometimes the honest answer is that the external API does not expose enough primitives to guarantee strict exclusion.

## 11. Failure-injection experiment

The stale-owner bug is easy to reproduce in a small local program. Give A token 1. Pause A after it acquires the lease. Let the lease expire, grant B token 2, and let B write. Then resume A.

Run the experiment twice:

1. Storage accepts any write. A's late write overwrites B.
2. Storage atomically rejects a token lower than the highest token it has accepted. A's late write is rejected.

A simplified in-memory model:

~~~ts
type Lease = { owner: string; token: number; expiresAt: number };

class LockAuthority {
  private nextToken = 0;
  private lease: Lease | undefined;

  acquire(owner: string, now: number, ttl: number): Lease | undefined {
    if (this.lease && this.lease.expiresAt > now) return undefined;

    this.lease = {
      owner,
      token: ++this.nextToken,
      expiresAt: now + ttl,
    };

    return this.lease;
  }
}

class FencedResource {
  private highestToken = 0;
  value = '';

  write(token: number, value: string): boolean {
    if (token < this.highestToken) return false;

    this.value = value;
    this.highestToken = token;
    return true;
  }
}
~~~

This is deliberately a model, not a production lock implementation. The authority's counter is in memory, the clock is injected, and there is no concurrent execution. A real service needs durable ordered allocation, atomic resource-side validation and a defined recovery protocol.

Try changing the sequence so A's write arrives before B's first write. Observe that the fence cannot reject token 1 until the resource has learned about token 2. Then add an explicit activation step for token 2 before B is allowed to do useful work.

That experiment exposes the difference between rejecting an old epoch after observing a new one and synchronously revoking every old operation at the instant a lease changes hands.

## 12. A production review checklist

**Authority**
- Who issues tokens, and what guarantees their monotonicity?
- Can failover, restore, deletion or key recreation reset the sequence?
- Is the token scoped to the resource being protected?
- Does the lock service stop granting work when it cannot establish authoritative state?

**Resource enforcement**
- Does every relevant mutation carry the token?
- Is token validation atomic with the mutation?
- Is a newer epoch activated before the new owner starts, if that stronger guarantee is required?
- Can another code path bypass the check?

**Retries and effects**
- Are operation IDs used to make retries idempotent?
- Are external side effects reversible, reconcilable or deduplicated?
- Can an old request remain queued in a proxy after the client loses its lease?
- Are partial success and lost responses handled explicitly?

**Lifecycle and observability**
- Does a client stop initiating work when renewal fails?
- Can a paused process resume with stale local state?
- Does shutdown drain or account for in-flight requests?
- Are lock release and renewal conditional on the exact ownership instance?
- Are owner identity, token, resource ID and operation ID recorded in structured logs?
- Are stale-token rejections, renewal latency and acquisition churn measured?

A stale-token rejection is not necessarily an application bug. It may be the safety mechanism doing exactly what it was designed to do. It should be observable, investigated and handled as a normal concurrency outcome.

## 13. The deeper connection: authority must travel with the effect

Fencing tokens are one instance of a wider systems principle: **the component that commits an effect must be able to validate the authority for that effect.**

A control plane may elect a leader, assign a partition or grant a lease. Those decisions are not sufficient if stale commands can still reach the data plane.

The same separation appears elsewhere:

- Optimistic concurrency uses a version precondition at the write boundary.
- Database serialisation validates conflicts at commit.
- Kafka producer epochs fence stale producer instances at the broker.
- Generation numbers prevent old controllers from overwriting newer desired state.
- Idempotency keys let a resource recognise a repeated logical operation.
- Compare-and-swap makes the check and state transition one indivisible operation.

In each case, a claim made earlier by a client is not trusted blindly. The receiver validates a version, epoch or identity when it applies the effect.

Draw the path from the component that grants authority to the component that changes durable state. If the authority check and state change are separated by an unreliable network or a pauseable process, identify the race explicitly.

## Takeaways

- A lease expiring does not stop the process that once held it.
- Checking a lock before writing leaves a time-of-check-to-time-of-use race.
- A fencing token is a monotonically increasing ownership epoch, not merely a random lock value.
- The protected resource must compare the token and apply the mutation atomically.
- The new epoch may need to be activated at the resource before the new owner starts, depending on the required guarantee.
- Fencing orders ownership generations; idempotency keys deduplicate retries within a generation.
- If the resource cannot validate the token, a distributed lock cannot by itself guarantee that stale external effects are rejected.
- Prefer enforcing concurrency at the resource that owns the durable state whenever possible.

The most important question is not "does the worker hold the lock?" It is: **when this write reaches the system that commits it, what proves that the writer is still allowed to change the state?**

## Primary references

- [The Chubby lock service for loosely-coupled distributed systems (OSDI 2006)](https://static.googleusercontent.com/media/research.google.com/zh-CN//archive/chubby-osdi06.pdf) — sequencers, lock generations and validation by the protected server.
- [Martin Kleppmann: Designing Data-Intensive Applications](https://dataintensive.net/) — the stale lock-holder problem and fencing-token model.
- [Redis: Distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) — lock acquisition, expiry, ownership values and safety assumptions.
- [etcd: Concurrency API](https://etcd.io/docs/v3.5/dev-guide/api_concurrency_reference_v3/) — leases, locks and ownership keys.
- [ZooKeeper Programmer's Guide](https://zookeeper.apache.org/doc/current/zookeeperProgrammers.html) — sessions, ephemeral nodes, sequential nodes and versioned updates.
- [Kafka design documentation: producer semantics](https://kafka.apache.org/documentation/#semantics) — producer IDs, epochs and broker-side fencing.
- [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html) — row-level locking and transaction coordination.
