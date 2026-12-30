# PART 7 — Go Backend Architecture & Microservices

**Senior Golang Backend Engineer — 30 Interview Questions & Answers**

At the senior level, interviewers want to understand how you design backend applications, organize code, manage dependencies, handle distributed communication, and build reliable services.

The examples are based on real-world systems.

# Section A — Backend Architecture

## 1. What is Clean Architecture?

**Answer as a candidate:**

Clean Architecture is an architectural approach that separates business logic from infrastructure and external dependencies.

The main principle is the Dependency Rule: dependencies should point inward, toward the domain and application logic.

A typical structure looks like:

```text
internal/
├── domain/
│   ├── user.go
│   └── errors.go
│
├── application/
│   └── user_service.go
│
├── infrastructure/
│   ├── postgres/
│   │   └── user_repository.go
│   └── redis/
│
└── delivery/
    └── http/
        └── user_handler.go
```

### Responsibilities

- **Domain:** Business entities, rules, and domain behavior.
- **Application:** Use cases and business workflows.
- **Infrastructure:** Database, Redis, external APIs.
- **Delivery:** HTTP handlers, gRPC handlers, message consumers.

Example:

```go
type UserRepository interface {
    Create(ctx context.Context, user *User) error
}

type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{repo: repo}
}
```

The application service depends on an abstraction rather than PostgreSQL directly.

**Senior follow-up: Why is this architecture useful?**

It makes business logic independent of infrastructure, improves testability, and makes it easier to replace external implementations.

---

## 2. What is Hexagonal Architecture?

**Answer as a candidate:**

Hexagonal Architecture, also called Ports and Adapters, separates application logic from external systems using ports and adapters.

- Ports define the interfaces through which the application communicates.
- Adapters implement those interfaces for specific technologies.

Example:

```text
             HTTP Adapter
                  |
                  v
Postgres ---> Application <--- gRPC Adapter
                  ^
                  |
             Redis Adapter
```

For example, the application may define a `UserRepository` port, while PostgreSQL provides an adapter implementing it.

**Senior follow-up: What's the difference between Clean and Hexagonal Architecture?**

They share the same goal: separating business logic from infrastructure.

Hexagonal Architecture emphasizes ports and adapters, while Clean Architecture emphasizes dependency direction and separation into layers.

In practice, they can be combined.

---

## 3. What is Domain-Driven Design (DDD)?

**Answer as a candidate:**

DDD is an approach to software design that focuses on modeling the business domain and its rules.

Its goal is to make the software structure reflect the actual business concepts and processes.

Important concepts include:

- Entity.
- Value Object.
- Aggregate.
- Aggregate Root.
- Repository.
- Domain Service.
- Bounded Context.
- Ubiquitous Language.

For example, in an auction system:

```text
Auction Domain
├── Auction
├── Bid
├── Bidder
├── AuctionStatus
└── BidValidationRules
```

An auction might enforce rules such as:

- Only active auctions accept bids.
- A bid must exceed the current highest bid.
- A bidder cannot bid after the auction closes.

These rules belong to the domain model rather than being scattered across HTTP handlers.

**Senior follow-up: What is a Bounded Context?**

A Bounded Context defines a boundary within which a particular domain model and its terminology have a consistent meaning.

For example, `Customer` in a CRM context might represent a lead or contact, while `Customer` in a billing context represents an account responsible for payment.

---

## 4. What is the difference between a Modular Monolith and Microservices?

**Answer as a candidate:**

A modular monolith is a single deployable application divided into independent business modules.

Microservices split functionality into independently deployable services that communicate over network boundaries.

| Feature | Modular Monolith | Microservices |
|---|---|---|
| Deployment | Single application | Independent services |
| Communication | In-process | Network |
| Database | Can share one database with module boundaries | Often service-owned data |
| Complexity | Lower operational complexity | Higher operational complexity |
| Scaling | Usually application-level | Per service |
| Failure isolation | Limited process isolation | Better service isolation |

I generally prefer starting with a modular monolith when the business domain and scaling requirements don't justify microservices.

**Senior follow-up: When would you extract a module into a microservice?**

When there is a strong reason, such as:

- Independent scaling requirements.
- Independent deployment requirements.
- Different availability requirements.
- Clear domain boundaries.
- Independent ownership by teams.
- Different technology or resource requirements.

I wouldn't split services simply because a module has many files or packages.

---

## 5. What is Dependency Inversion Principle?

**Answer as a candidate:**

The Dependency Inversion Principle states:

1. High-level modules shouldn't depend directly on low-level modules.
2. Both should depend on abstractions.

For example, a payment service shouldn't directly depend on a particular payment provider SDK.

Instead:

```go
type PaymentGateway interface {
    Charge(ctx context.Context, amount int64) error
}

type PaymentService struct {
    gateway PaymentGateway
}
```

The concrete payment implementation is injected from outside.

**Senior follow-up: How does Go support dependency inversion?**

Through interfaces, composition, and constructor-based dependency injection.

Go's implicit interface implementation makes this relatively straightforward.

---

# Section B — REST APIs & gRPC

## 6. What are the principles of REST API design?

**Answer as a candidate:**

REST is an architectural style for designing networked applications around resources.

Important principles include:

- Resource-oriented URLs.
- Appropriate HTTP methods.
- Stateless communication.
- Consistent representations.
- Standard HTTP status codes.
- Cacheability where appropriate.

Example:

```http
GET    /users
GET    /users/{id}
POST   /users
PATCH  /users/{id}
DELETE /users/{id}
```

I also consider:

- Pagination.
- Filtering.
- Sorting.
- Validation.
- Consistent error responses.
- API versioning.
- Authentication and authorization.

**Senior follow-up: What's the difference between PUT and PATCH?**

PUT generally represents replacing a resource's state with the supplied representation.

PATCH applies partial modifications to a resource.

---

## 7. What is the difference between POST, PUT, and PATCH?

_See also: [Part 7, Q6](#6-what-are-the-principles-of-rest-api-design)_

**Answer as a candidate:**

| Method | Purpose | Idempotency |
|---|---|---|
| POST | Create a resource or execute an operation | Not inherently idempotent |
| PUT | Create or replace a resource at a known URI | Idempotent |
| PATCH | Partially modify a resource | Depends on the patch operation |

Idempotency means that repeating the same request has the same intended effect as performing it once.

For example, setting a user's name to `"Ahmed"` is naturally idempotent.

Incrementing an account balance is not naturally idempotent.

**Senior follow-up: Can POST be idempotent?**

Yes.

We can implement application-level idempotency using an idempotency key and persisted request/result information.

This is particularly useful for payment and order creation APIs.

---

## 8. What is the difference between REST and gRPC?

**Answer as a candidate:**

REST commonly uses HTTP with resource-oriented representations, frequently JSON.

gRPC is an RPC framework that commonly uses HTTP/2 and Protocol Buffers.

| Feature | REST | gRPC |
|---|---|---|
| Data format | Commonly JSON | Protocol Buffers |
| Transport | Commonly HTTP/1.1 or HTTP/2 | HTTP/2 |
| Contract | OpenAPI commonly used | Protobuf |
| Streaming | Possible | Built-in streaming models |
| Browser support | Broad | Often requires gRPC-Web or a gateway |
| Typical usage | Public APIs | Internal service communication |

I might use REST for public APIs and gRPC for internal service-to-service communication, depending on the requirements.

**Senior follow-up: Does gRPC always perform better than REST?**

No.

Performance depends on payload sizes, serialization, connection reuse, network behavior, workload, and implementation.

The choice should be based on requirements and measurements.

---

## 9. What are the different types of gRPC communication?

**Answer as a candidate:**

gRPC supports four communication patterns.

1. Unary RPC.
2. Server streaming.
3. Client streaming.
4. Bidirectional streaming.

Example:

```protobuf
service ChatService {
    rpc SendMessage(MessageRequest) returns (MessageResponse);

    rpc StreamMessages(ChatRequest)
        returns (stream MessageResponse);

    rpc UploadMessages(stream MessageRequest)
        returns (UploadResponse);

    rpc Chat(stream MessageRequest)
        returns (stream MessageResponse);
}
```

**Senior follow-up: When would you use bidirectional streaming?**

For applications where both client and server need to continuously exchange messages, such as real-time communication, collaborative applications, and certain event-driven workflows.

---

## 10. How do you handle API versioning?

**Answer as a candidate:**

API versioning allows us to evolve an API while maintaining compatibility with existing clients.

Common approaches include:

**URL versioning:**

```http
/api/v1/users
/api/v2/users
```

**Header versioning:**

```http
Accept: application/vnd.company.v2+json
```

I generally prefer URL versioning for public REST APIs because it's straightforward to understand and operate.

**Senior follow-up: When should you introduce a new API version?**

When making breaking changes that cannot be introduced compatibly.

For backward-compatible changes, such as adding an optional response field, a new version is often unnecessary.

---

# Section C — Database & Persistence

## 11. How does database connection pooling work in Go?

**Answer as a candidate:**

Database connection pooling maintains a reusable collection of database connections instead of creating a new connection for every request.

Go's `database/sql` provides built-in connection pooling.

Example:

```go
db, err := sql.Open("pgx", dsn)
if err != nil {
    return err
}

db.SetMaxOpenConns(100)
db.SetMaxIdleConns(20)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)
```

### Important configurations

- `MaxOpenConns`: Maximum open connections.
- `MaxIdleConns`: Maximum idle connections.
- `ConnMaxLifetime`: Maximum connection lifetime.
- `ConnMaxIdleTime`: Maximum idle duration.

**Senior follow-up: What happens when all connections are busy?**

New operations that need connections wait until one becomes available or their context expires.

**Senior follow-up: Should every microservice use 100 connections?**

No.

Connection limits should account for workload, database capacity, instance count, and other clients.

For example, 10 service replicas with 100 connections each could potentially create 1,000 connections.

---

## 12. What is the difference between `sql.DB`, `sql.Conn`, and `sql.Tx`?

**Answer as a candidate:**

- `sql.DB` represents a connection pool and is safe for concurrent use.
- `sql.Conn` represents a single dedicated database connection.
- `sql.Tx` represents a database transaction, which operates on a connection reserved for that transaction.

Example:

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}

defer tx.Rollback()

_, err = tx.ExecContext(ctx, query, args...)
if err != nil {
    return err
}

return tx.Commit()
```

**Senior follow-up: Why use transactions?**

Transactions allow multiple database operations to execute as one logical unit, preserving the required consistency guarantees.

---

## 13. What are ACID properties?

**Answer as a candidate:**

ACID describes four important database transaction properties.

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed or the transaction is rolled back |
| Consistency | Transactions preserve database constraints and invariants |
| Isolation | Concurrent transactions are isolated according to the isolation level |
| Durability | Committed changes survive failures according to the database's durability guarantees |

**Senior follow-up: What are common transaction isolation levels?**

- Read Uncommitted.
- Read Committed.
- Repeatable Read.
- Serializable.

The exact implementation and behavior depend on the database.

PostgreSQL, for example, implements Read Uncommitted with behavior equivalent to Read Committed.

---

## 14. What is the N+1 query problem?

**Answer as a candidate:**

The N+1 query problem occurs when an application executes one query to fetch a collection and then executes another query for every item in that collection.

Example:

```text
1 query: Fetch 100 users

100 queries: Fetch each user's orders
```

Total: 101 queries.

Possible solutions include:

- SQL JOINs.
- Batch queries.
- Eager loading.
- DataLoader-style batching.
- Query optimization.

Example:

```sql
SELECT
    users.id,
    users.name,
    orders.id AS order_id
FROM users
LEFT JOIN orders
    ON orders.user_id = users.id;
```

**Senior follow-up: Are JOINs always the solution?**

No.

A JOIN can create large result sets and duplicate parent data. Sometimes batch queries are more efficient.

I choose based on query plans, data volume, and the required response shape.

---

## 15. What is database indexing?

**Answer as a candidate:**

An index is a data structure that helps the database locate records without scanning the entire table.

PostgreSQL commonly uses B-tree indexes.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Without an appropriate index, a query may perform a sequential scan.

With a suitable index, PostgreSQL may use an index scan or another index-based strategy.

**Senior follow-up: What are the disadvantages of indexes?**

- Additional storage.
- Increased write overhead.
- More maintenance.
- Potentially slower inserts, updates, and deletes.

Indexes should be designed around actual query patterns.

---

# Section D — Distributed Systems & Event-Driven Architecture

## 16. What is Event-Driven Architecture?

**Answer as a candidate:**

Event-Driven Architecture is a design approach where components communicate through events representing something that happened in the system.

For example:

```text
Order Service
     |
     | OrderCreated
     v
Message Broker
     |
     +------> Notification Service
     |
     +------> Inventory Service
     |
     +------> Analytics Service
```

The producer doesn't need to know the internal implementation of every consumer.

Benefits include:

- Loose coupling.
- Asynchronous processing.
- Independent scaling.
- Easier integration between domains.

**Senior follow-up: What are the disadvantages?**

- Eventual consistency.
- Duplicate event delivery.
- More complex debugging.
- Message ordering challenges.
- Retry and failure handling.
- More complicated operational monitoring.

---

## 17. What is the difference between Kafka and RabbitMQ?

**Answer as a candidate:**

Kafka is primarily a distributed event streaming platform designed around durable, partitioned event logs.

RabbitMQ is a traditional message broker that provides queues, exchanges, routing, and flexible messaging patterns.

| Feature | Kafka | RabbitMQ |
|---|---|---|
| Main model | Distributed event log | Message broker |
| Ordering | Within a partition | Depends on queue and consumer behavior |
| Retention | Configurable event retention | Messages generally removed after acknowledgment |
| Replay | Supported through offsets | Not its primary model |
| Routing | Topics and partitions | Exchanges and bindings |
| Typical usage | Event streaming, analytics, event-driven systems | Task queues, routing, asynchronous jobs |

**Senior follow-up: Which would you choose for background job processing?**

RabbitMQ can be a good choice for traditional task queues.

Kafka can be appropriate when jobs are part of a durable event stream and replay, partitioning, and event retention are important.

The choice depends on delivery requirements, ordering, throughput, and operational constraints.

---

## 18. What is the Outbox Pattern?

**Answer as a candidate:**

The Outbox Pattern solves the dual-write problem when an application needs to update its database and publish an event.

Without an outbox, two operations can become inconsistent:

1. Database transaction succeeds.
2. Message publishing fails.

The database contains the change, but downstream services never receive the event.

With the Outbox Pattern:

```text
Database Transaction
       |
       +----> Update Business Data
       |
       +----> Insert Outbox Event
                  |
                COMMIT
                  |
                  v
             Outbox Worker
                  |
                  v
              Message Broker
```

Both business data and the outbox event are persisted in the same database transaction.

A background worker publishes pending events.

**Senior follow-up: Does the Outbox Pattern guarantee exactly-once delivery?**

No.

It provides reliable event publication when implemented correctly, but duplicate publication can still happen.

Consumers should be idempotent.

---

## 19. What is idempotency in distributed systems?

**Answer as a candidate:**

Idempotency means executing an operation multiple times produces the same intended effect as executing it once.

For example, a payment API may receive the same request multiple times because of client retries.

We can use an idempotency key:

```http
POST /payments
Idempotency-Key: abc-123
```

The server stores the key and the result associated with it.

If the same request is received again, the server returns the previous result instead of creating another payment.

**Senior follow-up: Where should the idempotency key be stored?**

In durable storage, typically a database or another suitable shared store.

For financial operations, I prefer database-backed idempotency with appropriate uniqueness constraints and transaction handling.

---

## 20. What is the Saga Pattern?

**Answer as a candidate:**

The Saga Pattern manages distributed business transactions across multiple services using a sequence of local transactions.

Each successful step may have a corresponding compensating action if a later step fails.

Example:

```text
Order Created
     |
     v
Payment Reserved
     |
     v
Inventory Reserved
     |
     v
Order Confirmed
```

If inventory reservation fails:

```text
Inventory Reservation Failed
          |
          v
Release Payment Reservation
          |
          v
Mark Order Failed
```

There are two common approaches:

- Choreography: Services react to events.
- Orchestration: A central coordinator manages the workflow.

**Senior follow-up: Does a Saga provide ACID transactions across services?**

No.

It provides a way to manage long-running distributed workflows through local transactions and compensating actions.

It generally relies on eventual consistency.

---

## 21. What is the difference between strong consistency and eventual consistency?

**Answer as a candidate:**

Strong consistency means that after a successful write, subsequent reads observe the updated value according to the system's consistency guarantees.

Eventual consistency means replicas or dependent components may temporarily contain different values, but they are expected to converge if no new updates occur.

Example:

In an e-commerce system:

- Order creation may require strong consistency for critical order state transitions.
- Search indexing may use eventual consistency because product updates can take some time to appear in search results.

**Senior follow-up: Is eventual consistency always acceptable?**

No.

It depends on business requirements.

Financial balances, inventory reservations, and authorization decisions may require stronger consistency guarantees.

---

# Section E — Backend Resilience & Scaling

## 22. What is a circuit breaker?

**Answer as a candidate:**

A circuit breaker prevents repeated requests to a failing downstream service.

It commonly has three states:

1. Closed: Requests are allowed.
2. Open: Requests are rejected or short-circuited.
3. Half-open: A limited number of test requests are allowed to determine whether the service has recovered.

```text
       Closed
          |
      Failures
          |
          v
        Open
          |
       Timeout
          |
          v
      Half-Open
       /     \
  Success   Failure
     |         |
     v         v
   Closed    Open
```

It helps prevent cascading failures and unnecessary load on unhealthy services.

**Senior follow-up: What's the difference between a circuit breaker and a retry?**

A retry attempts an operation again after a failure.

A circuit breaker prevents requests from being sent to a dependency that appears unhealthy.

They can be used together.

---

## 23. What is rate limiting?

**Answer as a candidate:**

Rate limiting controls how frequently a client can access an application or resource.

It's useful for:

- Preventing abuse.
- Protecting infrastructure.
- Controlling resource consumption.
- Enforcing API usage plans.

Common algorithms include:

- Fixed Window.
- Sliding Window.
- Token Bucket.
- Leaky Bucket.

For distributed systems, a Redis-backed implementation can coordinate limits across multiple application instances.

**Senior follow-up: Why isn't an in-memory rate limiter sufficient for multiple instances?**

Because each instance maintains independent state.

A client could send requests to different instances and exceed the intended global limit.

A shared store or another distributed coordination mechanism is needed for globally enforced limits.

---

## 24. What is caching, and what are common caching strategies?

**Answer as a candidate:**

Caching stores frequently accessed data in a faster storage layer to reduce latency and backend load.

Common strategies include:

**Cache-aside:**

1. Application checks cache.
2. If data exists, return it.
3. Otherwise, fetch from the database.
4. Store the result in cache.

**Write-through:**

Data is written to the cache and backing store as part of the write flow.

**Write-behind:**

Writes are initially accepted by the cache and propagated to the backing store asynchronously.

**Senior follow-up: What is cache invalidation?**

Cache invalidation is the process of removing or updating stale cached data when the underlying source changes.

It's one of the biggest challenges in caching because stale data can cause incorrect application behavior.

---

## 25. How do you design multi-tenancy in a Go SaaS application?

**Answer as a candidate:**

Multi-tenancy allows multiple organizations or customers to use the same application while keeping their data logically isolated.

Common approaches include:

1. Shared database and shared schema.
2. Shared database with separate schemas.
3. Separate database per tenant.

For many SaaS applications, shared database and shared schema can be a practical starting point.

Example:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    org_id UUID NOT NULL,
    name TEXT NOT NULL
);

CREATE INDEX idx_users_org_id
ON users(org_id);
```

Every tenant-owned query must enforce the tenant boundary:

```sql
SELECT *
FROM users
WHERE id = $1
AND org_id = $2;
```

I would also consider:

- Tenant-aware authorization.
- Database constraints.
- PostgreSQL Row-Level Security where appropriate.
- Tenant-aware caching.
- Background job isolation.
- Audit logging.
- Cross-tenant access testing.

**Senior follow-up: Is filtering by `org_id` in application code sufficient?**

It can work, but relying exclusively on developers remembering every filter introduces risk.

For sensitive multi-tenant systems, I would consider defense-in-depth mechanisms such as Row-Level Security, database constraints, and automated isolation tests.

---

# Section F — Advanced Architecture Questions

## 26. How do you handle distributed transactions?

**Answer as a candidate:**

Distributed transactions involve coordinating changes across multiple independent services or databases.

I generally avoid traditional distributed ACID transactions unless the requirements specifically justify their complexity.

Instead, I consider:

- Saga Pattern.
- Transactional Outbox.
- Idempotent consumers.
- Compensating transactions.
- Eventual consistency.

For example, an order workflow might reserve inventory, process payment, and confirm an order through separate local transactions.

If payment fails, the system compensates by releasing the inventory reservation.

**Senior follow-up: What happens if a compensation action also fails?**

Compensations must themselves be retryable and observable.

I would persist workflow state, retry transient failures, and route unrecoverable cases to manual intervention or a recovery process.

---

## 27. How do you design reliable message consumers?

**Answer as a candidate:**

I assume messages can be delivered more than once and design consumers to be idempotent.

My approach includes:

1. Validate incoming messages.
2. Check whether the event was already processed.
3. Execute the business operation.
4. Persist the processing result.
5. Acknowledge the message after successful processing.
6. Retry transient failures.
7. Route permanently failing messages to a dead-letter mechanism where supported.

I also consider message ordering, concurrency, and partitioning requirements.

**Senior follow-up: Why should acknowledgment happen after processing?**

If we acknowledge before completing the business operation and the consumer crashes, the message may be lost from the consumer's perspective.

Acknowledging after successful processing allows the broker to redeliver messages when failures occur, subject to its delivery guarantees.

---

## 28. How do you prevent cascading failures in microservices?

**Answer as a candidate:**

I use multiple resilience mechanisms:

- Timeouts.
- Bounded retries.
- Exponential backoff.
- Jitter.
- Circuit breakers.
- Bulkheads.
- Rate limiting.
- Load shedding.
- Bounded queues.

For example, if the payment service becomes unhealthy, I don't want requests to accumulate indefinitely in the order service.

I would limit concurrent requests and use deadlines so the system can fail fast when necessary.

**Senior follow-up: What is bulkheading?**

Bulkheading isolates resources so that failure or overload in one workload doesn't consume all resources needed by other workloads.

For example, separate worker pools for payment processing and notifications.

---

## 29. How do you handle backpressure?

**Answer as a candidate:**

Backpressure is a mechanism for preventing producers from overwhelming consumers.

For example, if a producer generates jobs faster than workers can process them, the queue may grow indefinitely.

Possible solutions include:

- Bounded channels.
- Bounded message queues.
- Admission control.
- Request rejection.
- Rate limiting.
- Increasing consumer capacity when resources permit.

In Go, a bounded channel provides a simple in-process backpressure mechanism:

```go
jobs := make(chan Job, 100)
```

When the buffer is full, sending blocks until capacity becomes available.

**Senior follow-up: Is blocking always the best backpressure strategy?**

No.

For an HTTP API, blocking indefinitely can exhaust request resources.

Depending on the workload, rejecting requests with `429` or `503`, applying a timeout, or using durable queue admission may be more appropriate.

---

## 30. How would you design a scalable Go backend service from scratch?

**Answer as a candidate:**

I would start by understanding the business requirements and expected workload before choosing technologies.

My design process would be:

### 1. Requirements

Identify:

- Functional requirements.
- Non-functional requirements.
- Expected traffic.
- Latency targets.
- Availability requirements.
- Data consistency requirements.

### 2. Architecture

I would initially consider a modular architecture with clear domain boundaries.

```text
Client
  |
  v
API Gateway
  |
  v
Go Backend
  |
  +------ Authentication
  |
  +------ Business Logic
  |
  +------ PostgreSQL
  |
  +------ Redis
  |
  +------ Message Broker
             |
             v
        Background Workers
```

### 3. Data layer

- PostgreSQL as the primary database.
- Appropriate indexes.
- Connection pooling.
- Transactions.
- Database migrations.

### 4. Performance

- Redis caching where justified.
- Bounded concurrency.
- Efficient database queries.
- Pagination.
- Asynchronous processing for appropriate workloads.

### 5. Reliability

- Timeouts.
- Retries.
- Idempotency.
- Circuit breakers.
- Graceful shutdown.

### 6. Observability

- Structured logging.
- Prometheus metrics.
- OpenTelemetry tracing.
- Centralized dashboards and alerts.

### 7. Deployment

- Docker.
- CI/CD.
- Kubernetes when justified.
- Health checks.
- Resource limits.
- Horizontal scaling.

**Senior follow-up: Would you immediately split the application into microservices?**

No.

I would begin with clear module boundaries and extract services when independent scaling, deployment, ownership, or failure isolation provides measurable benefits.

---

# PART 7 — Quick Revision

| Topic | Key concept |
|---|---|
| Clean Architecture | Dependency direction |
| Hexagonal Architecture | Ports and adapters |
| DDD | Business domain modeling |
| Modular Monolith | Independent modules, one deployment |
| Microservices | Independent deployable services |
| Dependency Inversion | Depend on abstractions |
| REST | Resource-oriented API |
| PUT vs PATCH | Replacement vs partial update |
| gRPC | RPC over HTTP/2 |
| API Versioning | Backward compatibility |
| Connection Pool | Reusable DB connections |
| ACID | Transaction properties |
| N+1 | Excessive database queries |
| Indexing | Faster data retrieval |
| Event-Driven | Event-based communication |
| Kafka | Distributed event streaming |
| RabbitMQ | Message broker |
| Outbox | Reliable database-to-broker publication |
| Idempotency | Safe repeated operations |
| Saga | Distributed workflow |
| Eventual Consistency | Delayed convergence |
| Circuit Breaker | Failure isolation |
| Rate Limiting | Request control |
| Caching | Faster data access |
| Multi-tenancy | Tenant isolation |
| Backpressure | Producer-consumer flow control |

---

# Practical Senior-Level Exercises

These three exercises combine several interview topics into realistic backend problems.

### Exercise 1 — Design an Order Management Service

Requirements:

- Create orders.
- Reserve inventory.
- Process payments.
- Track order status.
- Publish order events.
- Support idempotency.
- Handle failures.

Technologies:

- Go.
- PostgreSQL.
- Redis.
- RabbitMQ or Kafka.

Concepts:

- Clean Architecture.
- Transactions.
- Outbox Pattern.
- Saga.
- Idempotency.

### Exercise 2 — Design a Multi-Tenant SaaS Backend

Requirements:

- Organization registration.
- Tenant isolation.
- User management.
- RBAC.
- API keys.
- Audit logs.
- Tenant-aware caching.

Concepts:

- DDD.
- PostgreSQL.
- Row-Level Security.
- JWT.
- Redis.
- Middleware.

### Exercise 3 — Build a Distributed Rate Limiter

Requirements:

- Token Bucket.
- Sliding Window.
- Redis storage.
- HTTP middleware.
- gRPC interceptor.
- Concurrent-safe implementation.
- Prometheus metrics.

Concepts:

- Concurrency.
- Atomicity.
- Redis Lua scripts.
- Distributed coordination.
- Performance benchmarking.

---

# Coding Problems to Practice

Senior Go interviewers commonly use these problems to evaluate implementation skills. Solutions are not included yet.

1. Implement LRU Cache.
2. Implement a thread-safe cache.
3. Implement a worker pool.
4. Implement a rate limiter.
5. Implement a semaphore.
6. Implement a bounded queue.
7. Implement a retry mechanism.
8. Implement a circuit breaker.
9. Implement a singleflight mechanism.
10. Implement a concurrent-safe counter.
11. Implement a producer-consumer system.
12. Implement fan-in/fan-out.
13. Implement a pipeline.
14. Implement a TTL cache.
15. Implement a concurrent map.
16. Implement a task scheduler.
17. Implement a connection pool.
18. Implement a priority queue.
19. Implement a concurrent HTTP client.
20. Implement a graceful shutdown mechanism.

---

**Next:** [Part 8 — Go Concurrency Deep Dive](part-8-go-concurrency-deep-dive.md)
