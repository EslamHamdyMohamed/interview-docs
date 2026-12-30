# PART 10 — Messaging Systems & Event-Driven Architecture
### Senior Backend Engineer Interview Preparation

Messaging systems are essential in modern backend architectures, especially microservices.

As a Go backend engineer, you should understand how to build reliable asynchronous communication using Kafka, RabbitMQ, and event-driven patterns.

We'll focus on practical production scenarios and Go examples.

---

## 1. What is a Message Broker, and why do we need one?

**Interviewer:** What is a message broker?

**Answer:**

A message broker is middleware that enables services to communicate by sending and receiving messages without requiring direct synchronous communication.

Instead of Service A calling Service B directly, Service A publishes a message to a broker, and Service B consumes it.

### Without a message broker

```text
Order Service
     |
     | HTTP Request
     v
Payment Service
     |
     | HTTP Request
     v
Notification Service
```

Problems:

- Services are tightly coupled.
- If Notification Service is unavailable, the request may fail.
- The Order Service must manage multiple synchronous calls.
- High traffic can overload downstream services.

### With a message broker

```text
             Message Broker
             /     |      \
            /      |       \
     Payment   Inventory  Notification
      Service    Service    Service
```

The Order Service publishes an event:

```json
{
  "event_id": "evt_123",
  "event_type": "OrderCreated",
  "order_id": "ord_123",
  "customer_id": "cus_123"
}
```

Other services consume the event independently.

### Benefits

1. Loose coupling.
2. Asynchronous processing.
3. Better traffic absorption.
4. Independent service scaling.
5. Retry mechanisms.
6. Improved fault isolation.

**Senior-level follow-up: Does using a message broker guarantee reliability?**

No.

You still need to handle:

- Message loss.
- Duplicate delivery.
- Consumer failures.
- Broker failures.
- Poison messages.
- Message ordering.
- Retry storms.

A broker is one part of a reliable messaging architecture, not a complete reliability solution.

---

## 2. What is the difference between Kafka and RabbitMQ?

**Interviewer:** When would you choose Kafka over RabbitMQ?

**Answer:**

Both are messaging technologies, but they have different architectural models and strengths.

### Kafka

Kafka is a distributed event streaming platform.

It stores events in an append-only log organized into topics and partitions.

Characteristics:

- High-throughput event streaming.
- Persistent event storage.
- Consumer groups.
- Partition-based ordering.
- Event replay.
- Independent consumers maintaining their own offsets.

Example:

```text
OrderCreated Topic
       |
  Partition 0
  Partition 1
  Partition 2
       |
  Consumer Group
```

### RabbitMQ

RabbitMQ is a traditional message broker.

It supports flexible routing through exchanges, queues, and bindings.

Characteristics:

- Flexible message routing.
- Work queues.
- Message acknowledgments.
- Dead-letter exchanges.
- Priority queues.
- Request/reply messaging patterns.

Example:

```text
Producer
   |
Exchange
   |
   +------ Queue A
   |
   +------ Queue B
```

### Comparison

| Feature | Kafka | RabbitMQ |
|---|---|---|
| Primary model | Distributed event log | Message broker |
| Storage | Retained event log | Queue-oriented |
| Message replay | Native through offsets and retention | Not the normal queue-consumption model |
| Ordering | Within a partition | Within a queue, subject to concurrency and requeue behavior |
| Routing | Topic and partition based | Flexible exchange routing |
| Consumer model | Consumer groups | Competing consumers |
| Typical use | Event streaming, analytics, event-driven systems | Task queues, routing, background jobs |

**When would I choose Kafka?**

- Event streaming.
- High-throughput event pipelines.
- Multiple independent consumers.
- Event replay.
- Analytics pipelines.
- Data integration.

**When would I choose RabbitMQ?**

- Background jobs.
- Task distribution.
- Flexible routing.
- Work queues.
- RPC-style messaging.

**Senior-level follow-up: Can Kafka replace RabbitMQ?**

Sometimes, but not always.

Kafka can distribute background work, but RabbitMQ provides routing and queue features that may be more suitable for certain task-processing workflows.

I choose based on workload, delivery requirements, routing needs, and operational complexity.

---

## 3. Explain Kafka architecture.

**Interviewer:** What are the main components of Kafka?

**Answer:**

Kafka consists of several important components.

### 1. Producer

Publishes messages to Kafka topics.

Example: Order Service publishes `OrderCreated`.

### 2. Topic

A logical category where events are stored.

Examples:

```text
orders
payments
notifications
inventory
```

### 3. Partition

A topic is divided into partitions.

Each partition is an ordered, append-only log.

Example:

```text
Topic: orders

Partition 0:
Offset 0 -> Order A
Offset 1 -> Order B

Partition 1:
Offset 0 -> Order C
Offset 1 -> Order D
```

### 4. Broker

A Kafka server that stores partitions and handles client requests.

A Kafka cluster contains multiple brokers.

### 5. Consumer

Reads messages from Kafka.

### 6. Consumer Group

A group of consumers that collaboratively process a topic.

Example:

```text
Topic: orders (3 partitions)

Consumer Group: order-workers

Consumer 1 -> Partition 0
Consumer 2 -> Partition 1
Consumer 3 -> Partition 2
```

Each partition is assigned to one consumer within a consumer group at a time.

### 7. Offset

The position of a message within a partition.

Consumers use offsets to track their progress.

**Senior-level follow-up: What happens if I have five consumers but only three partitions?**

Only three consumers can actively own partitions in that consumer group at that moment.

The remaining two consumers will be idle.

The maximum number of simultaneously active consumers in a consumer group is bounded by the number of partitions.

---

## 4. What is a Kafka partition, and why do we need it?

**Interviewer:** Why does Kafka divide topics into partitions?

**Answer:**

Partitions provide:

1. Parallelism.
2. Scalability.
3. Distributed storage.
4. Ordering within each partition.

Example:

A topic has four partitions distributed across three brokers.

```text
Broker 1: P0, P1
Broker 2: P2
Broker 3: P3
```

Different consumers can process different partitions concurrently.

### How does Kafka choose a partition?

Common approaches:

- Explicit partition selection.
- Key-based partitioning.
- Round-robin or sticky partitioning, depending on producer configuration and batching behavior.

For example:

```go
message := kafka.Message{
    Key:   []byte("order-123"),
    Value: []byte(`{"status":"created"}`),
}
```

Messages with the same key are normally routed to the same partition under a stable partitioning configuration.

This helps preserve ordering for that key.

**Senior-level follow-up: Can Kafka guarantee ordering across all partitions?**

No.

Kafka guarantees ordering within a partition, not across an entire topic with multiple partitions.

If strict ordering is required for a particular entity, use a stable key such as `order_id` to route its events to the same partition.

---

## 5. What is a Kafka consumer group?

**Interviewer:** Explain consumer groups.

**Answer:**

A consumer group allows multiple consumers to share the work of processing a topic.

Each consumer in a group receives one or more partitions.

Example:

```text
Topic: orders

P0  P1  P2  P3  P4  P5

Consumer Group A:
C1 -> P0, P1
C2 -> P2, P3
C3 -> P4, P5
```

Now suppose another service needs to process the same events independently.

It can create another consumer group:

```text
Consumer Group B:
C1 -> P0, P1, P2
C2 -> P3, P4, P5
```

Both groups can independently consume the same retained events.

### Important distinction

Consumers within the same group share processing.

Different groups consume independently.

**Senior-level follow-up: What happens when a consumer crashes?**

Kafka detects the lost consumer through its group membership and triggers a rebalance.

Its partitions are assigned to other consumers in the group.

The new consumer resumes from the group's committed offsets, subject to the configured offset-reset policy and available retained data.

---

## 6. What is consumer rebalancing?

**Interviewer:** What happens when consumers join or leave a Kafka consumer group?

**Answer:**

Rebalancing is the process of redistributing partitions among consumers in a consumer group.

It can happen when:

- A consumer joins.
- A consumer crashes.
- A consumer leaves.
- The topic's partition count changes.
- Group membership or assignment changes.

Example:

Initially:

```text
C1 -> P0, P1
C2 -> P2, P3
```

C3 joins:

```text
C1 -> P0
C2 -> P1
C3 -> P2, P3
```

The exact assignment depends on the partition assignor.

### What are the disadvantages?

During some rebalances, consumers temporarily stop processing partitions.

This can increase consumer lag.

### How do you reduce rebalance impact?

- Use an appropriate partition assignment strategy.
- Configure consumer heartbeats and session timeouts.
- Avoid long-running blocking operations in the polling loop.
- Use cooperative rebalancing where supported.
- Process records efficiently.
- Commit offsets safely.

**Senior-level follow-up: What is the difference between eager and cooperative rebalancing?**

Eager rebalancing generally revokes all existing assignments before assigning new ones.

Cooperative rebalancing allows partitions to be transferred incrementally, reducing unnecessary interruption.

---

## 7. What is the difference between Kafka offset and consumer offset?

**Interviewer:** Explain offsets.

**Answer:**

An offset is a sequential position assigned to a record within a Kafka partition.

Example:

```text
Partition 0:

Offset 0 -> Event A
Offset 1 -> Event B
Offset 2 -> Event C
Offset 3 -> Event D
```

A consumer uses offsets to track how far it has processed the partition.

Kafka stores committed consumer offsets in an internal topic called:

```text
__consumer_offsets
```

### Why do offsets matter?

They determine where a consumer resumes after restarting.

Example:

```text
Current committed offset: 100
```

If the consumer crashes and restarts, it resumes based on its committed position.

**Important distinction:**

The consumer's committed offset is not necessarily the same as the last record successfully processed.

This difference is critical for message delivery guarantees.

---

## 8. What is auto-commit vs manual offset commit?

**Interviewer:** How do you manage Kafka offsets?

**Answer:**

There are two common approaches.

### Auto-commit

Kafka automatically commits consumer offsets periodically.

Advantage:

- Simple implementation.

Disadvantage:

- The offset may be committed before business processing finishes.

This can cause message loss from the application's perspective.

### Manual commit

The application commits offsets after successful processing.

Example:

```text
1. Consume message.
2. Process business logic.
3. Successfully persist changes.
4. Commit offset.
```

This provides better control over processing guarantees.

### Go example

Conceptually, with a Kafka consumer:

```go
for {
    msg, err := reader.ReadMessage(ctx)
    if err != nil {
        return err
    }

    if err := processMessage(ctx, msg); err != nil {
        // Do not commit successful processing.
        continue
    }
}
```

Note: `ReadMessage` in `kafka-go` can automatically commit offsets when using a consumer group. For explicit control, use `FetchMessage` followed by `CommitMessages`.

Example:

```go
for {
    msg, err := reader.FetchMessage(ctx)
    if err != nil {
        return err
    }

    if err := processMessage(ctx, msg); err != nil {
        // Handle retry or failure.
        continue
    }

    if err := reader.CommitMessages(ctx, msg); err != nil {
        return err
    }
}
```

**Senior-level follow-up: What happens if the database transaction succeeds but offset commit fails?**

The message may be consumed again.

This is why consumers should be idempotent.

A common approach is to store processed event IDs in the same database transaction as the business update.

---

## 9. What are at-most-once, at-least-once, and exactly-once processing?

**Interviewer:** Explain Kafka delivery guarantees.

**Answer:**

### At-most-once

The consumer commits the offset before processing.

```text
Commit offset
     |
Process message
```

If processing fails, the message may not be processed again.

Result: possible message loss.

### At-least-once

The consumer processes the message and then commits the offset.

```text
Process message
     |
Commit offset
```

If processing succeeds but the commit fails, Kafka may deliver the message again.

Result: possible duplicate processing.

### Exactly-once

The goal is to ensure that each event's business effect is applied once.

Kafka supports transactional processing for specific Kafka-to-Kafka workflows.

For external databases, you generally need additional mechanisms.

Example:

```sql
BEGIN;

INSERT INTO processed_events(event_id)
VALUES ('evt_123')
ON CONFLICT DO NOTHING;

-- Apply business update only if insertion succeeded.

COMMIT;
```

**Senior-level follow-up: How would you achieve effectively-once processing with Kafka and PostgreSQL?**

I'd use:

1. A unique event ID.
2. A processed-events table with a unique constraint.
3. A database transaction containing both deduplication and business changes.
4. Offset commits after successful database commits.
5. Retry handling for transient failures.

This gives effectively-once business effects within the database, even when Kafka delivers a message multiple times.

---

## 10. What is consumer lag?

**Interviewer:** What is consumer lag, and why is it important?

**Answer:**

Consumer lag represents how far behind a consumer group is compared with the latest available messages in a partition.

A simplified calculation is:

```text
Consumer Lag =
Log End Offset - Consumer Committed Offset
```

Example:

```text
Latest offset: 10,000
Committed offset: 8,000

Lag = 2,000 messages
```

This means the consumer group has approximately 2,000 records of backlog, based on those offset positions.

### Why does consumer lag increase?

- Consumer processing is slow.
- Traffic increases.
- Too few consumers.
- Database bottlenecks.
- External API dependencies.
- Consumer crashes.
- Rebalancing.

### How do you reduce consumer lag?

1. Optimize message processing.
2. Increase consumer instances, within partition limits.
3. Increase partition count when appropriate.
4. Batch database operations.
5. Remove unnecessary synchronous dependencies.
6. Use separate consumer groups for independent workloads.

**Senior-level follow-up: Should you always increase the number of consumers?**

No.

If the topic has four partitions, adding ten consumers to the same group doesn't create ten-way partition parallelism.

Also, increasing consumers can overload the database or downstream services.

You must identify the actual bottleneck.

---

## 11. What is a Dead Letter Queue (DLQ)?

**Interviewer:** What happens when a consumer cannot process a message?

**Answer:**

A Dead Letter Queue stores messages that cannot be successfully processed after the configured failure-handling policy.

Example:

```text
Kafka Topic: orders
       |
       v
   Consumer
       |
       v
 Processing Failed
       |
       v
 Retry Mechanism
       |
       v
 Retry Limit Exceeded
       |
       v
 Dead Letter Topic
```

Example failure reasons:

- Invalid message format.
- Missing required fields.
- Unsupported event version.
- Business validation failure.
- Repeated downstream dependency failures.

### What should a DLQ message contain?

- Original message.
- Event ID.
- Original topic and partition.
- Original offset.
- Error reason.
- Failure timestamp.
- Retry count.

**Senior-level follow-up: Should every failed message go directly to the DLQ?**

No.

Different failures require different handling.

| Failure | Strategy |
|---|---|
| Temporary network issue | Retry |
| Database temporarily unavailable | Retry with backoff |
| Invalid JSON | DLQ |
| Unsupported schema | DLQ or quarantine |
| Business rule violation | Business-specific handling |
| Authentication failure | Alert and investigate |

A DLQ should also have monitoring and a controlled replay mechanism.

---

## 12. What are retry strategies in messaging systems?

**Interviewer:** How do you implement retries without causing problems?

**Answer:**

Retries help recover from temporary failures.

But unlimited immediate retries can overload a failing service.

A common strategy is exponential backoff.

```text
Retry 1 -> 1 second
Retry 2 -> 2 seconds
Retry 3 -> 4 seconds
Retry 4 -> 8 seconds
```

Add jitter to avoid synchronized retries.

For example:

```go
func retryDelay(attempt int) time.Duration {
    base := time.Second * time.Duration(1<<attempt)

    if base > 30*time.Second {
        base = 30 * time.Second
    }

    jitter := time.Duration(
        rand.Int63n(int64(base / 2)),
    )

    return base/2 + jitter
}
```

Production implementation should use a bounded attempt count, safe overflow handling, and an appropriately seeded random source.

### Kafka retry approaches

- Retry within the consumer, with careful consideration of partition blocking.
- Retry topics with scheduled delays.
- External retry scheduler.
- Dead Letter Topic after exhausting attempts.

**Important problem:**

If you retry a failed message by blocking the consumer, later messages in the same partition may be delayed.

For example:

```text
Offset 10 -> Failed
Offset 11 -> Waiting
Offset 12 -> Waiting
```

This is called head-of-line blocking.

**Senior-level follow-up: How do you preserve ordering while retrying?**

If strict ordering is required, you generally need to prevent later events for the same entity from being processed before the failed event.

Possible approaches include pausing the affected partition, retrying in place, or designing entity-specific sequencing.

If ordering is not essential, retry topics and independent processing may improve throughput.

---

## 13. What is backpressure?

**Interviewer:** What is backpressure in a messaging system?

**Answer:**

Backpressure is a mechanism that prevents producers from overwhelming consumers or downstream dependencies.

Imagine:

```text
Producer: 10,000 messages/sec
Consumer: 2,000 messages/sec
```

The consumer cannot process messages as quickly as they arrive.

The backlog grows.

### How do you handle it?

1. Increase consumer capacity.
2. Apply producer rate limiting.
3. Use bounded worker pools.
4. Batch operations.
5. Pause consumption when downstream systems are overloaded.
6. Monitor queue depth and consumer lag.

### Go example: bounded worker pool

```go
jobs := make(chan kafka.Message, 100)

for i := 0; i < 10; i++ {
    go func() {
        for msg := range jobs {
            if err := processMessage(ctx, msg); err != nil {
                log.Error("processing failed", "err", err)
            }
        }
    }()
}
```

The bounded channel limits the number of buffered messages.

When the channel fills, producers sending to it block.

In production, you also need graceful shutdown, error propagation, retry handling, and safe offset management.

**Senior-level follow-up: Why not create one goroutine per message?**

Because an unbounded number of goroutines can exhaust memory and overwhelm downstream systems.

A bounded worker pool provides controlled concurrency.

---

## 14. What is the Transactional Outbox Pattern?

**Interviewer:** How do you guarantee that a database update and event publication don't get out of sync?

**Answer:**

This is one of the most important patterns in event-driven microservices.

Imagine an Order Service needs to:

1. Save an order in PostgreSQL.
2. Publish `OrderCreated` to Kafka.

A dangerous implementation is:

```go
saveOrder()
publishEvent()
```

What happens if saving the order succeeds but Kafka publishing fails?

The order exists, but no event was published.

This creates inconsistency.

### Transactional Outbox solution

Store the business data and the event in the same database transaction.

```text
Order Service
      |
      v
 PostgreSQL
      |
      +------ orders
      |
      +------ outbox_events
```

Example schema:

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id UUID NOT NULL,
    event_type TEXT NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at TIMESTAMPTZ
);
```

Business transaction:

```sql
BEGIN;

INSERT INTO orders (
    id,
    customer_id,
    status
)
VALUES (
    'order-123',
    'customer-123',
    'created'
);

INSERT INTO outbox_events (
    id,
    aggregate_id,
    event_type,
    payload
)
VALUES (
    'event-123',
    'order-123',
    'OrderCreated',
    '{"order_id":"order-123"}'
);

COMMIT;
```

Now both records either commit or roll back together.

### How does the event reach Kafka?

A background publisher reads unpublished outbox records and publishes them.

```text
PostgreSQL Outbox
       |
       v
Outbox Publisher
       |
       v
     Kafka
       |
       v
   Consumers
```

### Important failure scenario

What happens if the publisher:

1. Publishes an event successfully.
2. Crashes before marking the outbox record as published.

After restarting, it may publish the same event again.

Therefore, the Outbox Pattern normally provides at-least-once publication.

Consumers must be idempotent.

**Senior-level follow-up: How do you scale an outbox publisher?**

Possible strategies:

- Batch fetching.
- Multiple workers.
- `FOR UPDATE SKIP LOCKED`.
- Partitioning outbox data.
- CDC using Debezium.
- Monitoring publication latency and backlog.

For multiple publishers, a common claiming query is:

```sql
SELECT *
FROM outbox_events
WHERE published_at IS NULL
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 100;
```

The publisher should claim and publish records using a carefully designed transaction and state-management strategy. Do not hold database locks open while making slow external Kafka calls.

---

## 15. What is Change Data Capture (CDC)?

**Interviewer:** What is CDC, and how does it relate to the Outbox Pattern?

**Answer:**

Change Data Capture is a technique for capturing changes made to a database and propagating them to other systems.

Instead of periodically querying tables, CDC can capture changes from the database transaction log.

For PostgreSQL, CDC tools commonly read the Write-Ahead Log (WAL).

Example architecture:

```text
PostgreSQL
    |
    | WAL
    v
 Debezium
    |
    v
  Kafka
    |
    +---- Search Index
    |
    +---- Analytics
    |
    +---- Other Services
```

### Why use CDC?

- Near-real-time data synchronization.
- Reduced polling.
- Integration between services.
- Search indexing.
- Analytics pipelines.

### Outbox + CDC

A popular architecture is:

1. Business transaction inserts an outbox event.
2. Debezium reads the database changes.
3. The event is published to Kafka.
4. Consumers process it.

### Polling vs CDC

| Feature | Polling | CDC |
|---|---|---|
| Implementation | Simpler | More complex |
| Database queries | Repeated polling | Reads transaction-log changes |
| Latency | Depends on polling interval | Near real time |
| Infrastructure | Publisher worker | CDC infrastructure |
| Operational complexity | Lower | Higher |

**Senior-level follow-up: Does CDC eliminate duplicate events?**

No.

CDC delivery and downstream processing still need to account for retries, restarts, and duplicate handling.

---

## 16. What is Event Sourcing?

**Interviewer:** Explain Event Sourcing.

**Answer:**

Event Sourcing is an architectural pattern where the application's source of truth is an append-only sequence of events rather than only the current state of an entity.

Instead of storing only:

```text
Account:
balance = 150
```

We store events:

```text
AccountCreated
MoneyDeposited(100)
MoneyDeposited(100)
MoneyWithdrawn(50)
```

The current balance is calculated by replaying the events:

```text
0 + 100 + 100 - 50 = 150
```

### Benefits

1. Complete history.
2. Auditability.
3. Ability to rebuild state.
4. Historical debugging.
5. Event-driven integration.

### Challenges

1. Event schema evolution.
2. Event storage growth.
3. Replay performance.
4. Eventual consistency.
5. More complex application design.

### What are snapshots?

A snapshot stores the calculated state at a particular event position.

Instead of replaying 1 million events, the application can:

1. Load the latest snapshot.
2. Replay only events after that snapshot.

### Senior-level follow-up: Is Event Sourcing the same as event-driven architecture?

No.

Event-driven architecture describes communication through events.

Event Sourcing describes how application state is stored.

You can build an event-driven system without using Event Sourcing.

---

## 17. What is CQRS?

**Interviewer:** Explain Command Query Responsibility Segregation.

**Answer:**

CQRS separates operations that change application state from operations that read application state.

### Commands

Commands change data.

Examples:

```text
CreateOrder
CancelOrder
UpdateProduct
```

### Queries

Queries retrieve data without changing state.

Examples:

```text
GetOrder
SearchProducts
GetCustomerOrders
```

A CQRS architecture can use different models for reading and writing.

```text
              Application
                  |
          +-------+-------+
          |               |
       Commands          Queries
          |               |
      Write Model      Read Model
          |               |
      PostgreSQL       OpenSearch
```

### Benefits

- Independent read/write optimization.
- Better support for complex read models.
- Independent scaling.
- Separation of responsibilities.

### Challenges

- Data synchronization.
- Eventual consistency.
- Increased complexity.
- More infrastructure.

**Senior-level follow-up: Do you always need separate databases for CQRS?**

No.

You can separate command and query responsibilities while using the same database.

Separate databases become useful when read and write workloads have different requirements.

---

## 18. How do you guarantee message ordering?

**Interviewer:** Your system receives multiple events for the same order. How do you ensure they are processed in the correct order?

**Answer:**

First, I identify the scope of ordering.

Do we need:

- Global ordering?
- Ordering per customer?
- Ordering per order?
- Ordering per partition?

Global ordering is expensive and limits parallelism.

Usually, ordering per business entity is sufficient.

For Kafka, use the entity ID as the message key.

```go
message := kafka.Message{
    Key:   []byte(orderID),
    Value: payload,
}
```

This routes events for the same key to the same partition under stable partitioning.

However, ordering can still be affected by:

- Multiple producers publishing concurrently.
- Retries.
- Asynchronous processing inside the consumer.
- Rebalancing.
- Application-level concurrency.

For strict per-order processing, I would also consider:

- Sequence numbers.
- Version validation.
- Idempotency.
- Serial processing per key.

**Senior-level follow-up: What if OrderUpdated arrives before OrderCreated?**

I'd use an event version or sequence number and validate the expected state.

If the event arrives out of order, the consumer can:

1. Retry or defer processing.
2. Store the event until the missing predecessor arrives.
3. Reconcile using the authoritative order state.

The right choice depends on the business requirements.

---

## 19. How do you design a reliable background job system?

**Interviewer:** You need to process 1 million background jobs. How would you design it?

**Answer:**

I'd separate job submission from job execution.

```text
API
 |
 v
Job Service
 |
 v
Message Broker
 |
 +------ Worker 1
 +------ Worker 2
 +------ Worker 3
 |
 v
Database / External Services
```

### Main components

**1. Job API**

Accepts jobs and returns a job ID.

**2. Message broker**

Stores and distributes jobs.

**3. Workers**

Execute jobs using a bounded worker pool.

**4. Job state store**

Tracks:

```text
PENDING
PROCESSING
COMPLETED
FAILED
```

**5. Retry mechanism**

Retries temporary failures.

**6. DLQ**

Stores jobs that exceed the retry policy.

### Important considerations

- Idempotent execution.
- Visibility timeout or acknowledgment strategy.
- Worker health.
- Concurrency limits.
- Backpressure.
- Job timeout.
- Retry scheduling.
- Monitoring.

### What if a worker crashes?

The system should make the job available for another worker according to the broker's acknowledgment and redelivery mechanism.

This is why job processing must be idempotent.

---

## 20. How do you monitor a messaging system in production?

**Interviewer:** What metrics would you monitor for Kafka or RabbitMQ?

**Answer:**

I would monitor four main areas.

### 1. Broker health

- Broker availability.
- CPU.
- Memory.
- Disk usage.
- Network throughput.
- Replication health.

### 2. Producer metrics

- Messages produced.
- Produce latency.
- Failed sends.
- Retry count.
- Request errors.

### 3. Consumer metrics

- Consumer lag.
- Processing latency.
- Message throughput.
- Consumer errors.
- Rebalance frequency.
- Offset commit failures.

### 4. Business metrics

- Orders processed.
- Payments failed.
- Jobs completed.
- Jobs stuck.
- DLQ size.
- Event publication latency.

**Senior-level follow-up: What is the most important metric?**

There isn't one universal metric.

For Kafka, consumer lag is particularly useful, but it should be combined with processing latency and throughput.

A consumer might have high lag because of a temporary traffic spike, or because it is permanently under-capacity.

You need context to distinguish these situations.

---

# Practical Production Scenarios

## Scenario 1: Your consumer processes a message but crashes before committing the offset.

**What happens?**

Kafka can deliver the message again.

**Solution:**

Use idempotent processing and commit the offset only after successful business processing.

---

## Scenario 2: Your consumer is slower than your producer.

**What happens?**

Consumer lag increases.

**Solution:**

Investigate processing bottlenecks, increase appropriate parallelism, optimize downstream operations, and apply backpressure.

---

## Scenario 3: Kafka is unavailable, but orders must still be created.

**What would you do?**

Use the Transactional Outbox Pattern.

The order and its event are saved in PostgreSQL in one transaction.

When Kafka becomes available, the publisher sends pending events.

---

## Scenario 4: One poison message blocks your consumer.

**What would you do?**

Use bounded retries, classify the failure, and route unrecoverable messages to a DLQ.

Preserve ordering when required by the business.

---

## Scenario 5: You have 10 consumers but only 4 Kafka partitions.

**What happens?**

Only four consumers can actively own partitions in that group.

The remaining six are idle.

To increase parallelism, you may need more partitions, but consider ordering, broker overhead, and downstream capacity.

---

# Quick Interview Assessment

Try answering these questions without looking back.

1. What is the main difference between Kafka and RabbitMQ?
2. What is a Kafka partition?
3. Can Kafka guarantee ordering across multiple partitions?
4. What happens when a consumer crashes?
5. What is consumer lag?
6. Why is manual offset management important?
7. How do you prevent duplicate processing?
8. What is a Dead Letter Queue?
9. What is backpressure?
10. How does the Transactional Outbox Pattern solve dual writes?
11. What is the difference between Outbox and CDC?
12. What is Event Sourcing?
13. What is CQRS?
14. How do you preserve ordering per business entity?
15. How would you design a reliable background job system?

---

**Next:** [Part 11 — API Design & Backend Communication](part-11-api-design-and-backend-communication.md)
