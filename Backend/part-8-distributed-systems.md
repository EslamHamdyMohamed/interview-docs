# PART 8 — Distributed Systems

Distributed systems are particularly important for senior Go engineers because microservices, Kafka, Redis, databases, and background workers all introduce distributed-systems problems.

---

## 1. What is a distributed system?

**Interviewer:** What is a distributed system, and what challenges does it introduce?

**Answer:**

A distributed system is a collection of independent computers or services that communicate over a network and work together as one logical system.

For example, an e-commerce platform might contain:

- User Service
- Product Service
- Order Service
- Payment Service
- Inventory Service
- Notification Service

Each service can run independently, but they cooperate to complete business operations.

**Main challenges:**

1. Network failures: services may become unreachable.
2. Partial failures: one service can fail while others continue.
3. Data consistency: different services may have different views of data.
4. Latency: network calls are slower and less predictable than local calls.
5. Concurrency: multiple services may update related data simultaneously.
6. Observability: debugging requires tracing requests across services.

**Senior-level follow-up: Why is a distributed system harder than a monolith?**

In a monolith, function calls usually happen within one process. In a distributed system, communication happens over a network.

A network call can:

- Time out.
- Fail after the remote service successfully processes the request.
- Return a response after the caller has already timed out.
- Be delivered more than once through retries.

Therefore, we must design for failures rather than assume every operation succeeds.

---

## 2. What is the CAP theorem?

**Interviewer:** Explain the CAP theorem.

**Answer:**

The CAP theorem states that when a network partition occurs, a distributed data system must choose between:

- **Consistency (C):** Every read receives the latest successful write, or an error.
- **Availability (A):** Every request to a non-failing node receives a response.
- **Partition Tolerance (P):** The system continues operating despite network communication failures between nodes.

The important point is that when a partition happens, you cannot guarantee both perfect consistency and availability.

**Example:**

Imagine a distributed database with two replicas:

- Node A is in Cairo.
- Node B is in Riyadh.
- Network communication between them is interrupted.

A user updates their wallet balance on Node A.

What happens when another user requests the balance from Node B?

**CP approach:**

Node B refuses or delays the request because it cannot guarantee that its data is up to date.

- Preserves consistency.
- Sacrifices availability during the partition.

**AP approach:**

Node B continues returning its local data.

- Preserves availability.
- May return stale data.
- Requires reconciliation later.

**Senior-level follow-up: Is CAP about choosing two out of three all the time?**

No. This is a common misunderstanding.

The trade-off becomes relevant when a network partition occurs. Without a partition, a system may provide both consistency and availability.

Also, real systems have different consistency guarantees and operational behaviors; they are not always simply CP or AP.

---

## 3. What is the PACELC theorem?

**Interviewer:** CAP doesn't explain every trade-off. What is PACELC?

**Answer:**

PACELC extends CAP by considering the trade-off even when there is no network partition.

It states:

- If there is a **Partition (P)**, choose between **Availability (A)** and **Consistency (C)**.
- Else (**E**), when the system is operating normally, choose between **Latency (L)** and **Consistency (C)**.

**Example:**

Suppose a database replicates data across three regions.

A write happens in Cairo.

To provide strong consistency, the database may need to wait for remote replicas to acknowledge the write.

This increases latency.

Alternatively, it can acknowledge the write immediately and replicate asynchronously.

This improves latency but allows temporarily stale reads.

**Interview takeaway:**

CAP describes the trade-off during network partitions.

PACELC describes the trade-off during partitions and normal operation.

---

## 4. Strong consistency vs eventual consistency

**Interviewer:** Explain the difference.

**Answer:**

**Strong consistency:**

After a successful write, every subsequent read observes that write, assuming the read is performed under the same consistency guarantee.

**Eventual consistency:**

Replicas may temporarily contain different values, but if no new updates occur and replication succeeds, they eventually converge.

**Example: E-commerce application**

When a customer pays for an order:

- Payment status should be strongly consistent within the payment system.
- Search index updates can be eventually consistent.
- Product recommendations can be eventually consistent.

| Scenario | Suitable consistency |
|--------|--------|
| Wallet balance | Strong |
| Payment status | Strong |
| Search indexing | Eventual |
| Product recommendations | Eventual |
| Analytics dashboard | Eventual |

**Senior-level follow-up: How do you handle eventual consistency in the UI?**

You can use:

1. Optimistic updates.
2. Polling for updated status.
3. WebSocket notifications.
4. Explicit pending states.
5. Retry and reconciliation mechanisms.

For example, after creating an order, the UI can display `PROCESSING` until the payment and inventory workflows complete.

---

## 5. ACID vs BASE

**Interviewer:** What is the difference between ACID and BASE?

**Answer:**

ACID describes traditional transactional database guarantees.

| Property | Meaning |
|--------|--------|
| Atomicity | All operations succeed or none do. |
| Consistency | Transactions preserve database constraints. |
| Isolation | Concurrent transactions behave according to the isolation level. |
| Durability | Committed data survives failures according to the database's durability guarantees. |

BASE describes a more availability-oriented approach commonly associated with distributed and eventually consistent systems.

| Property | Meaning |
|--------|--------|
| Basically Available | The system aims to remain available. |
| Soft State | State may change due to asynchronous propagation. |
| Eventual Consistency | Replicas converge eventually. |

**Example:**

For a wallet transaction, ACID is important because you cannot arbitrarily lose or duplicate money.

For an analytics pipeline, BASE-style behavior may be acceptable because data can arrive asynchronously.

**Senior-level follow-up: Are ACID and BASE mutually exclusive?**

No. A system can use ACID transactions within individual services and eventual consistency across services.

For example, an Order Service can use PostgreSQL transactions while coordinating with Payment and Inventory through asynchronous events.

---

## 6. What is a distributed transaction?

**Interviewer:** How do you handle a business transaction that involves multiple microservices?

**Answer:**

A distributed transaction is a business operation that requires coordinated changes across multiple independent services or databases.

**Example: Place an order**

1. Order Service creates an order.
2. Inventory Service reserves products.
3. Payment Service charges the customer.
4. Notification Service sends confirmation.

The challenge is that each service owns its own database.

A normal SQL transaction cannot atomically cover all these independent databases.

**Common approaches:**

- Two-Phase Commit (2PC).
- Saga Pattern.
- Outbox Pattern.
- Event-driven workflows with compensating actions.

For most independently deployed microservices, Saga is a practical approach.

---

## 7. What is Two-Phase Commit (2PC)?

**Interviewer:** Explain Two-Phase Commit.

**Answer:**

Two-Phase Commit is a distributed transaction protocol that coordinates multiple participants to commit or abort a transaction.

It has two phases.

**Phase 1 — Prepare**

1. Coordinator asks all participants to prepare.
2. Each participant checks whether it can commit.
3. Participants prepare their transaction and respond with YES or NO.

**Phase 2 — Commit or Abort**

- If all participants respond YES, the coordinator sends COMMIT.
- If any participant responds NO, the coordinator sends ABORT.

**Advantages:**

- Provides atomic commitment under its protocol assumptions.
- Prevents participants from independently deciding to commit or abort.

**Disadvantages:**

- Participants may hold locks while waiting.
- Coordinator failure can block participants.
- Network delays can reduce availability.
- Operational complexity increases.

**Senior-level follow-up: Would you use 2PC between microservices?**

Usually not as the default.

I would generally prefer Saga for workflows where services own independent databases and temporary intermediate states are acceptable.

2PC may make sense when strong atomic commitment is essential and the infrastructure supports the protocol.

---

## 8. What is a consensus algorithm?

**Interviewer:** What is consensus in distributed systems?

**Answer:**

Consensus is the process by which multiple distributed nodes agree on a value or sequence of operations, even when some nodes fail.

It is important for:

- Distributed databases.
- Leader election.
- Replicated logs.
- Cluster coordination.
- Configuration management.

Common consensus algorithms include:

- Raft.
- Paxos.

**Example:**

Imagine a cluster of five nodes.

Three nodes agree on a new log entry.

Once the required quorum is reached, the entry can be committed according to the algorithm's rules.

**Senior-level follow-up: What is quorum?**

A quorum is the minimum number of nodes required to reach an agreement.

For a cluster of five nodes:

$$
Quorum = \lfloor 5/2 \rfloor + 1 = 3
$$

A majority quorum allows the system to tolerate up to two unavailable nodes, assuming the remaining nodes can communicate and other protocol requirements are satisfied.

---

## 9. What is leader election?

**Interviewer:** Why do distributed systems need leader election?

**Answer:**

Leader election is the process of selecting one node to coordinate certain operations within a distributed cluster.

For example, a leader might:

- Accept writes.
- Coordinate replication.
- Manage cluster metadata.
- Assign background tasks.

**Example:**

A three-node cluster:

- Node A becomes leader.
- Node B becomes follower.
- Node C becomes follower.

If Node A fails, the remaining nodes run an election to select a new leader.

**How does Raft handle this?**

Raft uses:

- Leader.
- Follower.
- Candidate.

A follower becomes a candidate when its election timeout expires without receiving a valid heartbeat.

It requests votes from other nodes.

If it obtains a majority, it becomes the leader.

**Senior-level follow-up: What prevents two leaders from operating simultaneously?**

Raft uses terms and majority voting to prevent two leaders from being elected in the same term.

However, in practical distributed systems, stale leaders can still create problems if they continue performing external operations.

This is where fencing tokens become important.

---

## 10. What is the split-brain problem?

**Interviewer:** Explain split brain.

**Answer:**

Split brain occurs when different parts of a distributed cluster independently believe they are the authoritative leader.

**Example:**

A cluster has three nodes:

- Node A is the original leader.
- Network communication breaks.
- Node B and Node C elect a new leader.
- Node A continues operating because it doesn't know it has lost leadership.

Now two leaders may accept writes.

This can lead to conflicting data and inconsistent state.

**How do you prevent it?**

1. Majority quorum.
2. Proper leader election.
3. Fencing tokens.
4. Lease expiration with safe clock assumptions.
5. Rejecting writes from stale leaders.

**Important concept: Fencing tokens**

A fencing token is a monotonically increasing number assigned to each new ownership period.

For example:

- Leader A receives token 10.
- Leader B later receives token 11.
- The storage system rejects operations carrying token 10 after accepting token 11.

This protects against stale leaders continuing to perform writes.

---

## 11. What is a network partition?

**Interviewer:** What happens when nodes cannot communicate with each other?

**Answer:**

A network partition happens when a communication failure divides a distributed system into groups of nodes that cannot communicate reliably.

The nodes may still be running, but they cannot exchange messages.

**Example:**

A five-node database cluster becomes divided:

- Group A: 3 nodes.
- Group B: 2 nodes.

The majority group can potentially continue making progress.

The minority group cannot safely commit operations requiring a majority.

**Senior-level follow-up: Is a network partition the same as a node failure?**

No.

- Node failure: a node stops operating.
- Network partition: nodes may still be running but cannot communicate with one another.

This distinction matters because a node in a partition may incorrectly believe other nodes have failed.

---

## 12. At-most-once vs at-least-once vs exactly-once delivery

**Interviewer:** Explain message delivery guarantees.

**Answer:**

These guarantees describe how often a message may be delivered or processed.

| Guarantee | Behavior | Risk |
|--------|--------|--------|
| At-most-once | Zero or one delivery | Message loss |
| At-least-once | One or more deliveries | Duplicate processing |
| Exactly-once | One logical processing effect | Requires careful coordination |

**At-most-once**

A message is sent once without retries.

If the receiver fails, the message may be lost.

**At-least-once**

The sender retries until it receives acknowledgment.

The receiver may process the same message multiple times.

**Exactly-once**

The system aims to ensure a message's effect is applied once, even if delivery is repeated.

In practice, this generally requires deduplication, transactional coordination, or carefully defined processing guarantees.

**Senior-level follow-up: Does Kafka provide exactly-once delivery?**

Kafka supports exactly-once processing semantics in specific scenarios, particularly when consuming from Kafka, processing, and producing back to Kafka using transactions.

However, this does not automatically make external side effects exactly once.

For example, sending an email or charging an external payment provider still requires application-level idempotency and coordination.

---

## 13. What is idempotency in distributed systems?

**Interviewer:** Why is idempotency important?

**Answer:**

An operation is idempotent if executing it multiple times produces the same intended effect as executing it once.

For example:

```http
PUT /users/123
{
  "name": "Eslam"
}
```

Sending the same request repeatedly leaves the user's name as `Eslam`.

But consider:

```http
POST /payments
{
  "amount": 100
}
```

If the client times out and retries, the customer could be charged twice.

**Solution: Idempotency keys**

The client sends a unique key:

```http
POST /payments
Idempotency-Key: payment-abc-123
```

The backend stores the key with the operation result.

Simplified Go example:

```go
type PaymentRequest struct {
    IdempotencyKey string
    Amount         int64
}

func CreatePayment(
    ctx context.Context,
    req PaymentRequest,
) error {
    return db.Transaction(func(tx *gorm.DB) error {
        var existing Payment

        err := tx.Where(
            "idempotency_key = ?",
            req.IdempotencyKey,
        ).First(&existing).Error

        if err == nil {
            return nil
        }

        if !errors.Is(err, gorm.ErrRecordNotFound) {
            return err
        }

        return tx.Create(&Payment{
            IdempotencyKey: req.IdempotencyKey,
            Amount:         req.Amount,
        }).Error
    })
}
```

This is illustrative; production code must also handle concurrent requests safely.

**Important production requirements:**

1. Create a unique database constraint on the idempotency key.
2. Scope keys to the relevant customer or operation.
3. Store the original response or operation result.
4. Handle concurrent requests using the same key.
5. Define key expiration and retention policies.
6. Ensure external payment-provider calls also use appropriate idempotency mechanisms.

**Senior-level follow-up: Is checking Redis before inserting into PostgreSQL enough?**

No.

Two concurrent requests can both check Redis, find no key, and then both proceed.

The database must enforce uniqueness or another atomic coordination mechanism must protect the operation.

---

## 14. What are distributed clocks and clock skew?

**Interviewer:** Why can't we rely on timestamps to order distributed events?

**Answer:**

Distributed nodes have independent physical clocks.

These clocks may differ because of:

- Clock drift.
- Network synchronization delays.
- NTP adjustments.
- Different machine configurations.

This difference is called clock skew.

**Example:**

Node A generates an event at 10:00:05.

Node B generates another event at 10:00:03.

It does not necessarily mean Node B's event happened first. Its clock may simply be behind.

**How do we handle this?**

- Use UTC timestamps for storage and display.
- Synchronize clocks using NTP or similar mechanisms.
- Avoid assuming timestamps establish a reliable global ordering.
- Use sequence numbers or logical clocks when ordering matters.

**Logical clocks**

Lamport clocks provide a way to reason about causal ordering.

If event A causally happens before event B, the Lamport timestamp of A will be smaller than B.

However, the reverse is not necessarily true: a smaller Lamport timestamp does not prove that one event caused another.

**Senior-level follow-up: What is the difference between a logical clock and a physical clock?**

- Physical clock: estimates real-world time.
- Logical clock: tracks ordering and causality between events.

---

## 15. What are failure detection and fault tolerance?

**Interviewer:** How does a distributed system detect failures and recover?

**Answer:**

Failure detection attempts to determine whether a node or service is unavailable.

Fault tolerance is the ability of a system to continue operating despite failures.

**Common mechanisms:**

1. Heartbeats: nodes periodically send signals.
2. Timeouts: operations are stopped when they exceed a deadline.
3. Retries: temporary failures are retried.
4. Circuit breakers: stop sending requests to unhealthy services.
5. Replication: maintain multiple copies of data.
6. Failover: switch to another healthy node.
7. Health checks: expose readiness and liveness status.

**Example: Go service calling another service**

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    2*time.Second,
)
defer cancel()

req, err := http.NewRequestWithContext(
    ctx,
    http.MethodGet,
    "http://payment-service/payments/123",
    nil,
)
if err != nil {
    return err
}

resp, err := http.DefaultClient.Do(req)
if err != nil {
    return fmt.Errorf("payment service unavailable: %w", err)
}
defer resp.Body.Close()
```

This establishes a deadline for the HTTP request.

**Senior-level follow-up: Should we retry every failed request?**

No.

Retries can make an outage worse.

For example, if a service is already overloaded, thousands of clients retrying simultaneously can create a retry storm.

A better strategy includes:

- Exponential backoff.
- Random jitter.
- Maximum retry attempts.
- Retry only transient failures.
- Idempotency for operations with side effects.
- Circuit breakers.
- Overall request deadlines.

---

# Senior-level scenario questions

These are the questions that distinguish someone who understands definitions from someone who can design production systems.

## Scenario 1: Payment succeeds, but the Order Service times out

**Interviewer:** Your Payment Service successfully charges a customer, but the Order Service doesn't receive the response. What would you do?

**Strong answer:**

I wouldn't immediately charge the customer again.

I'd use:

1. An idempotency key for the payment request.
2. A persistent payment record.
3. A payment status such as `PENDING`, `SUCCEEDED`, or `FAILED`.
4. An asynchronous event to notify the Order Service.
5. Retry and reconciliation mechanisms.

This allows the system to recover without charging the customer twice.

## Scenario 2: Kafka delivers the same event twice

**Interviewer:** How do you prevent duplicate order processing?

**Strong answer:**

I'd use an event ID and maintain a processed-events table.

The event handling and business update should happen in the same database transaction.

Conceptually:

```sql
BEGIN;

INSERT INTO processed_events (event_id)
VALUES ('event-123')
ON CONFLICT DO NOTHING;

-- Only perform the business update
-- if this transaction inserted the event.

COMMIT;
```

The implementation must check whether the insert actually inserted a row before applying the business operation.

## Scenario 3: Redis becomes unavailable

**Interviewer:** Your application depends heavily on Redis. What happens when Redis goes down?

**Strong answer:**

It depends on Redis's role.

- Cache: fall back to the database, with load protection.
- Session store: use an alternative session strategy or fail safely.
- Distributed locks: avoid assuming ownership remains valid.
- Rate limiter: use a defined fallback policy.
- Queue: preserve durable work elsewhere if the queue is critical.

I would also monitor cache fallback rates, database load, Redis availability, and request latency.

## Scenario 4: Two services update the same business entity

**Interviewer:** How do you prevent conflicting updates?

**Strong answer:**

First, I'd establish which service owns the entity.

Then I'd consider:

- Single-writer ownership.
- Optimistic locking with a version column.
- Atomic database updates.
- Event-driven coordination.
- Saga if multiple services participate in a business workflow.

I would avoid allowing multiple services to directly modify the same database tables because that creates tight coupling and consistency problems.

---

**Next:** [Part 9 — Databases & Database Internals](part-9-database-internals.md)
