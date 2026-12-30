# PART 15 — Scalability, Reliability & High Availability

**Target level:** Senior Backend Engineer / Platform Engineer / FDE

**Goal:** Understand how to build backend systems that handle increasing traffic, survive failures, and maintain acceptable performance under production workloads.

Part 14 focused on designing systems. In this part, we'll go deeper into three important qualities:

- **Scalability:** Can the system handle more workload?
- **Reliability:** Does the system behave correctly and consistently?
- **Availability:** Is the system accessible when users need it?

These concepts are related, but they aren't interchangeable.

---

# 1. What Is Scalability?

### Interview Question
What does scalability mean?

### Answer

Scalability is the ability of a system to handle increasing workload by adding resources while maintaining acceptable performance.

For example, imagine an API currently handles:

```text
1 application instance
1,000 requests/second
```

Traffic increases to:

```text
10,000 requests/second
```

We need to increase the system's capacity.

There are two main scaling approaches.

### 1. Vertical Scaling (Scale Up)

Increase the resources of an existing machine.

```text
Before:

4 CPU
8 GB RAM

       |
       v

After:

16 CPU
64 GB RAM
```

Advantages:
- Simple.
- No major architectural changes.
- Can improve performance quickly.

Disadvantages:
- Hardware limits.
- Can become expensive.
- Doesn't inherently eliminate single points of failure.

### 2. Horizontal Scaling (Scale Out)

Add more machines or instances.

```text
             Load Balancer
                   |
        +----------+----------+
        |          |          |
        v          v          v
      App 1      App 2      App 3
```

Advantages:
- More capacity.
- Better fault isolation.
- Supports distributed workloads.

Disadvantages:
- Requires coordination.
- Shared state becomes a challenge.
- More operational complexity.

### Senior-Level Follow-up

**Which approach is better?**

Neither is universally better.

I usually start with vertical scaling and optimization when appropriate, then introduce horizontal scaling when workload, availability, or capacity requirements justify it.

Stateless application services are particularly easy to scale horizontally.

---

# 2. What Is a Stateless Application?

### Interview Question
Why should backend services be stateless?

### Answer

A stateless application doesn't rely on local instance memory to maintain essential user session state between requests.

Consider:

```text
Request 1 → App 1
Request 2 → App 2
Request 3 → App 3
```

Any healthy instance should be able to process the next request.

If session state exists only in App 1's memory, App 2 may not know anything about that session.

### Better Architecture

```text
             Load Balancer
                   |
          +--------+--------+
          |        |        |
          v        v        v
        App 1    App 2    App 3
          |        |        |
          +--------+--------+
                   |
                   v
             Shared Storage
                 Redis
```

Shared state can live in:
- Redis.
- PostgreSQL.
- A dedicated session store.
- Signed tokens, depending on the use case.

### Go Example

Avoid storing essential user-specific state in package-level variables:

```go
var sessions = map[string]*Session{}
```

This creates problems:
- State is local to one instance.
- Concurrent access needs synchronization.
- Restarting the instance loses state.
- Horizontal scaling becomes difficult.

Instead, use a shared session repository.

### Senior-Level Follow-up

**Does stateless mean the application has no state at all?**

No.

The application can still process stateful business entities such as orders and payments.

It means the individual application instance doesn't own essential session state that must survive requests or be shared across instances.

---

# 3. What Is Load Balancing?

### Interview Question
What is a load balancer, and why do we need it?

### Answer

A load balancer distributes incoming traffic across multiple backend instances.

```text
             Clients
                |
                v
          Load Balancer
                |
        +-------+-------+
        |       |       |
        v       v       v
      App 1   App 2   App 3
```

Benefits:

- Distributes workload.
- Improves availability.
- Enables horizontal scaling.
- Supports health-based routing.

### Common Load Balancing Algorithms

| Algorithm | Description |
|---|---|
| Round Robin | Distributes requests sequentially |
| Weighted Round Robin | Gives more traffic to higher-weight servers |
| Least Connections | Selects the server with fewer active connections |
| IP Hash | Uses client IP to select a server |
| Random | Selects a server randomly |
| Consistent Hashing | Maps keys to servers with limited redistribution |

### L4 vs L7 Load Balancing

**Layer 4: Transport Layer**

Works primarily with TCP/UDP connection information.

**Layer 7: Application Layer**

Understands application protocols such as HTTP.

It can route based on:
- Hostname.
- URL path.
- HTTP headers.
- Cookies.

Example:

```text
api.example.com/users  → User Service

api.example.com/orders → Order Service

api.example.com/chat   → Chat Service
```

### Senior-Level Follow-up

**Why do we need health checks?**

A load balancer shouldn't route requests to an unhealthy instance.

Common health checks:

- Liveness: Is the process alive?
- Readiness: Can it accept traffic?

These are different checks and should have different meanings.

---

# 4. What Is Database Replication?

### Interview Question
Explain database replication and its benefits.

### Answer

Replication means maintaining copies of data across multiple database instances.

A common architecture:

```text
              Application
                   |
                   v
              Primary DB
                   |
             Replication
                   |
          +--------+--------+
          |                 |
          v                 v
       Replica 1         Replica 2
```

The primary handles writes, while replicas can serve suitable read workloads.

### Benefits

- Improved read scalability.
- High availability.
- Failover capability.
- Geographic distribution.

### Synchronous vs Asynchronous Replication

**Synchronous replication:**

The primary waits for confirmation from required replicas before acknowledging a transaction.

Advantages:
- Stronger durability guarantees under the configured failure model.

Disadvantages:
- Higher write latency.
- Availability can be affected if required replicas are unavailable.

**Asynchronous replication:**

The primary acknowledges a transaction without waiting for replicas to confirm receipt.

Advantages:
- Lower write latency.
- Less coupling between primary and replicas.

Disadvantages:
- Replication lag.
- Recent writes might not yet be visible on replicas.

### Senior-Level Follow-up

**What happens if a user writes data and immediately reads from a replica?**

The replica might not have received the latest change.

Possible solutions:

1. Read from the primary after writes.
2. Use session-level read-after-write consistency.
3. Wait until the replica reaches a required replication position.
4. Route consistency-sensitive reads to the primary.

---

# 5. What Is Database Partitioning?

### Interview Question
What is partitioning, and why do we use it?

### Answer

Partitioning divides a large logical table into smaller physical pieces while keeping it accessible as one logical table.

Example:

Imagine an events table containing billions of rows.

Instead of keeping everything in one physical table, partition by month.

```text
events
  |
  +---- events_2026_01
  |
  +---- events_2026_02
  |
  +---- events_2026_03
  |
  +---- events_2026_04
```

### Common partitioning strategies

**Range partitioning**

Based on ranges of values.

Example: Dates or numeric IDs.

**List partitioning**

Based on predefined values.

Example: Region or country.

**Hash partitioning**

Based on a hash of a column.

Example: `customer_id`.

### PostgreSQL Example

```sql
CREATE TABLE events (
    id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    payload JSONB
) PARTITION BY RANGE (created_at);
```

Create a monthly partition:

```sql
CREATE TABLE events_2026_12
PARTITION OF events
FOR VALUES FROM ('2026-12-01')
TO ('2027-01-01');
```

### Benefits

- Partition pruning.
- Easier retention management.
- Smaller indexes per partition.
- Easier archival or deletion of old data.

### Senior-Level Follow-up

**Does partitioning automatically make every query faster?**

No.

Queries benefit when the database can eliminate irrelevant partitions or when partitioning improves maintenance and data access patterns.

Poor partitioning can introduce additional complexity without meaningful performance gains.

---

# 6. What Is Database Sharding?

### Interview Question
What's the difference between partitioning and sharding?

### Answer

Partitioning divides a table or dataset into smaller parts.

Sharding distributes data across multiple database instances or nodes.

Example:

```text
              Application
                   |
                   v
             Shard Router
                   |
        +----------+----------+
        |          |          |
        v          v          v
      Shard 1    Shard 2    Shard 3
      Users      Users      Users
      1-1000     1001-2000  2001-3000
```

### Sharding strategies

**Range-based sharding**

```text
User IDs 1–1000       → Shard 1
User IDs 1001–2000    → Shard 2
```

**Hash-based sharding**

```text
shard = hash(user_id) % number_of_shards
```

**Directory-based sharding**

A lookup service maintains the mapping between keys and shards.

### Challenges

- Cross-shard queries.
- Cross-shard transactions.
- Rebalancing.
- Hot shards.
- Operational complexity.
- Global uniqueness.

### Senior-Level Follow-up

**What happens when you add another shard using modulo hashing?**

Many keys may move because the modulo result changes.

Consistent hashing or a shard-directory approach can reduce or manage redistribution.

---

# 7. What Is Caching at Scale?

### Interview Question
How does caching improve scalability?

### Answer

Caching stores frequently accessed data closer to the application to reduce expensive database operations.

Example:

```text
             Client
                |
                v
             Backend
                |
                v
              Redis
                |
         +------+------+
         |             |
       Cache Hit    Cache Miss
         |             |
         v             v
       Return       PostgreSQL
                       |
                       v
                  Update Cache
```

### Common caching strategies

| Strategy | Description |
|---|---|
| Cache-aside | Application manages cache lookup and population |
| Read-through | Cache loads missing data through a configured loader |
| Write-through | Writes update cache and backing store together through the strategy |
| Write-behind | Writes are buffered in cache and persisted asynchronously |

### Important cache problems

**Cache stampede**

Many requests attempt to load the same missing or expired key simultaneously.

Solutions:
- Singleflight.
- Request coalescing.
- TTL jitter.
- Background refresh.

**Cache penetration**

Requests repeatedly query nonexistent keys.

Solutions:
- Negative caching.
- Input validation.
- Bloom filters in suitable workloads.

**Cache avalanche**

Many keys expire around the same time.

Solutions:
- Randomized TTL.
- Staggered expiration.
- Controlled refresh.

### Senior-Level Follow-up

**Should every database query be cached?**

No.

Cache data when the performance benefit justifies the complexity.

Consider:
- Read frequency.
- Update frequency.
- Staleness tolerance.
- Data size.
- Cache invalidation cost.

---

# 8. What Is Backpressure?

### Interview Question
What is backpressure, and why is it important?

### Answer

Backpressure is a mechanism that prevents a system from accepting more work than it can process safely.

Imagine:

```text
Incoming requests: 10,000/sec

Processing capacity: 2,000/sec
```

The remaining work accumulates somewhere.

If we don't control it, the system can experience:

- Queue growth.
- Memory exhaustion.
- Increased latency.
- Timeouts.
- Cascading failures.

### Example: Worker Pool

```text
            Incoming Jobs
                 |
                 v
             Job Queue
                 |
          +------+------+ 
          |      |      |
          v      v      v
        Worker Worker Worker
```

Set a bounded queue size.

If the queue is full, the producer must:
- Wait.
- Reject work.
- Retry later.
- Apply load shedding.

### Go Example

```go
jobs := make(chan Job, 100)

select {
case jobs <- job:
    // Accepted
default:
    // Queue is full.
    return errors.New("service overloaded")
}
```

### Senior-Level Follow-up

**Why not use an unlimited queue?**

An unlimited queue can turn overload into delayed failure.

Memory and latency keep increasing until the system becomes unstable.

Bounded queues force overload to become visible and manageable.

---

# 9. What Is a Circuit Breaker?

### Interview Question
Explain the Circuit Breaker pattern.

### Answer

A circuit breaker prevents repeated calls to a dependency that is currently failing.

It has three main states.

```text
       CLOSED
          |
    Failure threshold
          |
          v
        OPEN
          |
    Wait duration
          |
          v
       HALF-OPEN
          |
      Test request
       /       \
   Success    Failure
      |          |
      v          v
    CLOSED      OPEN
```

### States

**Closed**
- Requests pass normally.
- Failures are monitored.

**Open**
- Calls are rejected immediately.
- The failing dependency is protected.

**Half-open**
- A limited number of test requests are allowed.
- Success closes the circuit.
- Failure opens it again.

### Example

Your Order Service calls Payment Service.

Payment Service becomes unhealthy.

Without a circuit breaker:

```text
Order Service
     |
     v
Payment Service
     |
     v
Timeout
```

Every request waits for a timeout.

With a circuit breaker, calls can fail fast while the dependency recovers.

### Senior-Level Follow-up

**Does a circuit breaker replace retries?**

No.

They solve different problems.

- Retry: Attempts an operation again.
- Circuit breaker: Stops calls when failure rates indicate a dependency is unhealthy.

Retries should be bounded and use backoff with jitter.

Be careful not to retry non-idempotent operations blindly.

---

# 10. What Is the Bulkhead Pattern?

### Interview Question
Explain the Bulkhead pattern.

### Answer

The Bulkhead pattern isolates resources so that failure in one component doesn't consume all resources and affect the entire system.

The name comes from compartments in ships.

Example:

```text
                API
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Payment  Email    Search
      Pool     Pool     Pool
```

If the email provider becomes slow, its worker pool should not consume all resources needed by payment processing.

### Implementation approaches

- Separate worker pools.
- Separate connection pools.
- Per-dependency concurrency limits.
- Resource quotas.
- Dedicated queues.

### Go Example

Use a semaphore to limit concurrent requests to a dependency:

```go
type Limiter struct {
    sem chan struct{}
}

func NewLimiter(limit int) *Limiter {
    return &Limiter{
        sem: make(chan struct{}, limit),
    }
}

func (l *Limiter) Acquire(ctx context.Context) error {
    select {
    case l.sem <- struct{}{}:
        return nil
    case <-ctx.Done():
        return ctx.Err()
    }
}

func (l *Limiter) Release() {
    <-l.sem
}
```

Usage:

```go
if err := limiter.Acquire(ctx); err != nil {
    return err
}
defer limiter.Release()

return paymentClient.Charge(ctx, request)
```

### Senior-Level Follow-up

**What's the difference between a bulkhead and a circuit breaker?**

| Bulkhead | Circuit Breaker |
|---|---|
| Isolates resources | Stops calls to unhealthy dependencies |
| Limits resource consumption | Limits repeated failure exposure |
| Protects other workloads | Gives failing dependencies time to recover |

They complement each other.

---

# 11. What Is Graceful Degradation?

### Interview Question
What is graceful degradation?

### Answer

Graceful degradation means the system continues providing its most important functionality when some components become unavailable.

Example:

An e-commerce platform has:

```text
Core Features:
- Browse products
- Checkout
- Payment

Secondary Features:
- Recommendations
- Personalized banners
- Recently viewed products
```

If the recommendation service fails, checkout shouldn't necessarily fail.

We can disable recommendations temporarily while preserving core business functionality.

```text
Recommendation Service Down
          |
          v
Return Popular Products
          |
          v
Checkout Continues
```

### Senior-Level Follow-up

**How do you decide what to degrade?**

Prioritize features based on business criticality.

A useful classification:

- Critical: Must remain operational.
- Important: Can operate with reduced functionality.
- Optional: Can be disabled temporarily.

This should be agreed with product and business stakeholders before an incident.

---

# 12. What Is High Availability?

### Interview Question
What does high availability mean?

### Answer

High availability means designing systems to minimize downtime and keep services accessible.

Availability is often expressed as a percentage.

| Availability | Approximate Downtime/Year |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.95% | 4.38 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |

### How do we improve availability?

- Multiple application instances.
- Multiple availability zones.
- Redundant network paths.
- Database replication.
- Automated failover.
- Health checks.
- Load balancing.
- Graceful degradation.
- Tested disaster recovery.

### Important distinction

Availability doesn't necessarily mean correctness.

A service can respond to every request but return incorrect data.

Reliability includes more than uptime.

---

# 13. What Is Reliability Engineering?

### Interview Question
What is reliability, and how do you measure it?

### Answer

Reliability is the ability of a system to perform its intended function correctly over time, including under expected failure conditions.

We evaluate:

- Failure frequency.
- Recovery time.
- Error rates.
- Latency.
- Data loss.
- Dependency health.
- Operational incidents.

### MTBF

Mean Time Between Failures.

Average operating time between failures.

### MTTR

Mean Time To Repair or Recover.

Average time required to restore service after a failure.

Example:

```text
MTBF = 1,000 hours
MTTR = 1 hour
```

A simplified availability estimate:

$$
Availability = \frac{MTBF}{MTBF + MTTR}
$$

For the example:

$$
\frac{1000}{1001} \approx 99.90\%
$$

This formula is a simplified model and assumes the definitions and operating conditions are appropriate.

### Senior-Level Follow-up

**Should we only try to reduce MTTR?**

No.

We should also reduce failure frequency, improve detection, prevent repeat incidents, and reduce the impact of failures.

---

# 14. What Are SLI, SLO, and SLA?

### Interview Question
Explain the difference between SLI, SLO, and SLA.

### Answer

These are foundational concepts in Site Reliability Engineering.

### SLI — Service Level Indicator

A measurement of service behavior.

Examples:
- Availability.
- Request latency.
- Error rate.
- Successful request ratio.

### SLO — Service Level Objective

A target for an SLI.

Example:

```text
99.9% of valid API requests should succeed
over a rolling 30-day period.
```

### SLA — Service Level Agreement

An agreement with customers that defines service expectations and potentially consequences if they aren't met.

Example:

```text
99.9% monthly availability.

If availability falls below the agreed target,
customers may qualify for service credits.
```

### Comparison

| Concept | Meaning |
|---|---|
| SLI | What we measure |
| SLO | What we aim to achieve |
| SLA | What we promise contractually |

### Senior-Level Follow-up

**Why shouldn't we aim for 100% availability?**

Achieving absolute availability is generally impractical and extremely expensive.

Instead, we choose realistic targets based on business requirements, customer expectations, and operational cost.

---

# 15. What Is an Error Budget?

### Interview Question
What is an error budget?

### Answer

An error budget is the amount of unreliability permitted by an SLO.

For example:

```text
SLO = 99.9% availability
```

The allowed failure percentage is:

```text
100% - 99.9% = 0.1%
```

For a 30-day month:

```text
30 × 24 × 60 = 43,200 minutes
```

Error budget:

```text
43,200 × 0.001 = 43.2 minutes
```

So the system has approximately 43.2 minutes of downtime within the measurement window.

### Why is it useful?

It helps balance:
- Feature development.
- Reliability improvements.
- Release velocity.
- Operational risk.

If the error budget is being consumed too quickly, the team may prioritize reliability work over risky feature releases.

### Senior-Level Follow-up

**Does an exhausted error budget mean we stop all deployments?**

Not necessarily as a universal rule.

Teams establish release policies based on risk and business requirements.

For example, they may restrict high-risk feature releases while allowing critical security fixes and reliability improvements.

---

# 16. What Is Disaster Recovery?

### Interview Question
How do you recover from a major infrastructure failure?

### Answer

Disaster recovery is the process of restoring services and data after a major disruption.

Examples:
- Entire region becomes unavailable.
- Database is corrupted.
- Data center fails.
- Critical data is accidentally deleted.

Two important concepts:

### RTO — Recovery Time Objective

How long can the service remain unavailable?

Example:

```text
RTO = 30 minutes
```

We aim to restore the service within 30 minutes.

### RPO — Recovery Point Objective

How much data loss is acceptable, measured in time.

Example:

```text
RPO = 5 minutes
```

We aim to recover with no more than approximately five minutes of lost data.

### Disaster Recovery Strategies

| Strategy | Description |
|---|---|
| Backup and Restore | Restore from backups |
| Pilot Light | Keep critical infrastructure minimally running |
| Warm Standby | Maintain a reduced-capacity environment |
| Hot Standby | Maintain an environment ready for rapid failover |

### Senior-Level Follow-up

**Are backups enough?**

No.

We need to:
- Test restoration.
- Verify backup integrity.
- Protect backups from accidental deletion.
- Keep backups isolated where appropriate.
- Document recovery procedures.
- Test disaster recovery regularly.

A backup that cannot be restored is not a reliable recovery strategy.

---

# 17. What Is a Retry Strategy?

### Interview Question
How should retries work in distributed systems?

### Answer

Retries help recover from temporary failures.

However, uncontrolled retries can amplify an outage.

Consider:

```text
Service A
   |
   v
Service B
   |
   v
Temporary Failure
```

Service A retries the request.

### Common retry strategies

**Fixed delay**

```text
Retry after 2 seconds.
```

**Exponential backoff**

```text
Attempt 1: 1 second
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
```

**Exponential backoff with jitter**

Add randomness to retry delays.

This prevents many clients from retrying simultaneously.

### Important rules

- Set a maximum retry count.
- Set an overall deadline.
- Retry only appropriate failures.
- Ensure operations are idempotent.
- Respect `Retry-After` where applicable.
- Avoid retrying at every layer independently.

### Senior-Level Follow-up

**What is a retry storm?**

A retry storm happens when many clients repeatedly retry failed requests, increasing load on an already unhealthy service.

Backoff, jitter, bounded retries, and circuit breakers help prevent it.

---

# 18. What Is Load Shedding?

### Interview Question
What is load shedding?

### Answer

Load shedding deliberately rejects or drops lower-priority work when the system approaches capacity.

Example:

```text
Incoming Traffic
       |
       v
 Capacity Check
       |
   +---+---+
   |       |
 Healthy  Overloaded
   |       |
   v       v
 Process  Reject / Defer
```

Possible techniques:

- Reject excess requests with HTTP 429 or 503.
- Prioritize critical requests.
- Reduce optional background work.
- Limit concurrent operations.
- Apply admission control.

### Senior-Level Follow-up

**Is load shedding bad for user experience?**

It can be, but controlled rejection is often better than allowing the entire system to collapse.

A predictable rejection is usually better than extremely long latency followed by a timeout.

---

# 19. What Is a Queue and How Does It Help Scalability?

### Interview Question
How can message queues improve system scalability?

### Answer

A message queue decouples producers from consumers and buffers work when incoming traffic exceeds processing capacity.

Example:

```text
       API Service
            |
            v
        Message Queue
            |
      +-----+-----+
      |     |     |
      v     v     v
   Worker Worker Worker
```

Imagine an auction system receives five concurrent submissions, each requiring thousands of PDF renders.

Processing everything inside the HTTP request would be expensive.

Instead:

1. Accept the submission.
2. Persist a job.
3. Return a job ID.
4. Process it asynchronously.
5. Update job status.
6. Notify the client when processing finishes.

### How does this improve scalability?

We can scale API instances and workers independently.

```text
API instances:  5
Workers:        10
Queue:          Kafka / RabbitMQ / Redis
```

### Important considerations

- Queue durability.
- Message ordering.
- Consumer concurrency.
- Retry strategy.
- Dead-letter queues.
- Idempotency.
- Consumer lag.
- Backpressure.

### Senior-Level Follow-up

**What if producers are faster than consumers?**

The queue grows.

We should:
- Monitor queue depth and age.
- Scale consumers if possible.
- Apply admission control.
- Reduce unnecessary work.
- Prioritize critical jobs.
- Reject or defer submissions when capacity is exhausted.

Adding more workers isn't always the answer if the database or another dependency is already saturated.

---

# 20. How Do You Design a System That Survives Dependency Failures?

### Interview Question
Your backend depends on PostgreSQL, Redis, Kafka, and an external payment provider. What happens if one dependency fails?

### Answer

I would avoid treating every dependency failure the same way.

First, classify dependencies based on business criticality.

| Dependency | Failure impact | Possible strategy |
|---|---|---|
| PostgreSQL | Core operations may fail | Stop affected operations, recover database |
| Redis | Performance degradation | Controlled database fallback |
| Kafka | Events may be delayed | Durable outbox or buffering |
| Payment provider | Payments unavailable | Fail safely, don't confirm payment |
| Recommendation service | Optional features unavailable | Graceful degradation |

### Example

Suppose Redis becomes unavailable.

A naive implementation sends every request directly to PostgreSQL.

This could overwhelm the database.

A better strategy:

1. Detect Redis failure.
2. Apply a concurrency limit to database fallback.
3. Protect PostgreSQL.
4. Return controlled errors if capacity is exhausted.
5. Recover Redis.
6. Gradually restore normal traffic.

### Senior-Level Follow-up

**How do you avoid cascading failures?**

Use several complementary patterns:

- Timeouts.
- Circuit breakers.
- Bulkheads.
- Bounded queues.
- Rate limiting.
- Load shedding.
- Graceful degradation.

These patterns protect the system from allowing one unhealthy dependency to consume all available resources.

---

# Real-World Production Scenario

## Scenario: Your Auction System Is Overloaded

Consider this workload:

```text
5 concurrent auction submissions

Each submission:
2,000 assets

Total:
10,000 assets
```

Each asset requires processing and PDF rendering.

Your architecture:

```text
             Client
                |
                v
            API Service
                |
                v
             Redis Queue
                |
                v
          Single Worker
                |
        +-------+-------+
        |               |
        v               v
    PostgreSQL      Chrome/PDF
```

The system processes jobs sequentially using one worker.

### Question 1: What are the scalability limitations?

- One worker limits processing throughput.
- Jobs accumulate in the queue.
- Long jobs increase waiting time.
- PDF rendering consumes CPU and memory.
- Database operations may become a bottleneck.
- A failed job can delay subsequent jobs.

### Question 2: Should we immediately increase the worker count?

Not necessarily.

First, determine whether jobs can safely run concurrently.

Check:
- Database capacity.
- CPU and memory.
- Chrome process consumption.
- Disk capacity.
- Shared file access.
- Cross-auction data isolation.
- External service limits.

Increasing concurrency without measuring resource consumption can make the system less reliable.

### Question 3: What if a failed job blocks the entire worker?

Avoid blocking the single worker during long retry backoffs.

Instead:

1. Record the failed job.
2. Schedule its next retry.
3. Release the worker.
4. Allow other eligible jobs to run.
5. Reprocess the failed job when its retry time arrives.

### Question 4: What metrics should you monitor?

| Metric | Why it matters |
|---|---|
| Queue depth | Shows accumulated work |
| Queue wait time | Measures processing delay |
| Job duration | Measures processing performance |
| Retry count | Reveals instability |
| CPU | Identifies compute bottlenecks |
| RAM | Detects memory pressure |
| Chrome RSS | Measures rendering memory |
| PostgreSQL connections | Detects DB saturation |
| Disk usage | Prevents storage exhaustion |
| Failure rate | Measures reliability |

### Question 5: How would you improve the architecture?

Potential improvements:

- Bounded worker pools.
- Separate rendering workers.
- Job-level timeouts.
- Retry scheduling.
- Backpressure.
- Per-auction concurrency limits.
- Better resource isolation.
- Horizontal worker scaling after capacity testing.

The important point: **scaling isn't simply adding more instances. It's identifying the bottleneck and increasing capacity without creating another bottleneck.**

---

# Part 15 — Quick Assessment

Try answering these as if you're in a senior backend interview.

1. What's the difference between vertical and horizontal scaling?
2. Why should application instances be stateless?
3. Explain L4 vs L7 load balancing.
4. What's the difference between synchronous and asynchronous replication?
5. What's the difference between partitioning and sharding?
6. Why do we use consistent hashing?
7. What is cache stampede?
8. Explain backpressure with a Go example.
9. Explain Circuit Breaker states.
10. What's the difference between Bulkhead and Circuit Breaker?
11. What is graceful degradation?
12. Explain MTBF and MTTR.
13. What's the difference between SLI, SLO, and SLA?
14. What is an error budget?
15. Explain RTO and RPO.
16. Why do we use exponential backoff with jitter?
17. What is load shedding?
18. How do queues improve scalability?
19. How do you prevent cascading failures?
20. How would you investigate an overloaded worker system?

---

**Next:** [Part 16 — DevOps, Cloud, Docker & Kubernetes](part-16-devops-cloud-docker-and-kubernetes.md)
