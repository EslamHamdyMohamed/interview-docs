# PART 14 — System Design & Architecture Interviews

**Target level:** Senior Backend Engineer / Staff-track preparation  
**Goal:** Learn how to design scalable, reliable backend systems and communicate your architectural decisions clearly during interviews.

This is one of the most important sections for senior backend roles.

At this level, interviewers aren't only checking whether you know Redis, Kafka, PostgreSQL, or Kubernetes. They want to understand:

- How you translate vague requirements into a design.
- How you identify bottlenecks.
- How you choose between different technologies.
- How you handle failures and concurrency.
- How you reason about consistency and scalability.
- How you explain trade-offs.

We'll use a repeatable framework and apply it to real systems.

---

# 1. How Do You Approach a System Design Interview?

### Interview Question
You are asked to design a system. How do you start?

### Answer

I follow a structured approach with eight steps.

```text
1. Requirements Gathering
          |
          v
2. Capacity Estimation
          |
          v
3. High-Level Architecture
          |
          v
4. API Design
          |
          v
5. Data Model & Database Design
          |
          v
6. Detailed Component Design
          |
          v
7. Scalability & Reliability
          |
          v
8. Bottlenecks & Trade-offs
```

Let's understand each step.

### Step 1: Gather Requirements

First, clarify what the system must do.

There are two categories.

**Functional requirements:**

What should the system do?

For a URL shortener:
- Users can submit long URLs.
- The system generates short URLs.
- Users can access the original URL using the short URL.
- Users can optionally customize the short URL.
- Users can view analytics.

**Non-functional requirements:**

How should the system behave?

- High availability.
- Low latency.
- Scalability.
- Durability.
- Security.
- Consistency.

Don't immediately start drawing architecture.

A common interview mistake is choosing Kafka, Redis, and Kubernetes before understanding the actual requirements.

### Step 2: Estimate Capacity

Understand the expected workload.

For example:

```text
Daily active users:       1 million
URL creations per day:    1 million
Redirects per day:        100 million
Average URL size:         500 bytes
```

Calculate:

**Write QPS:**

1,000,000 / 86,400 ≈ 11.6 writes/second.

**Read QPS:**

100,000,000 / 86,400 ≈ 1,157 reads/second.

The system is read-heavy.

This suggests that caching may be valuable.

Also consider peak traffic, not just average traffic.

If peak traffic is five times average traffic:

```text
Peak read QPS ≈ 5,785
```

### Step 3: High-Level Architecture

Start with the major components.

```text
              Clients
                 |
                 v
              CDN / LB
                 |
                 v
             API Gateway
                 |
          +------+------+
          |             |
          v             v
      URL Service    Analytics
          |
     +----+----+
     |         |
     v         v
 PostgreSQL   Redis
```

Don't introduce unnecessary components.

### Step 4: API Design

Define how clients interact with the system.

```http
POST /api/v1/urls
```

Request:

```json
{
  "long_url": "https://example.com/articles/system-design"
}
```

Response:

```json
{
  "short_url": "https://short.ly/abc123"
}
```

Redirect:

```http
GET /abc123
```

### Step 5: Database Design

Define the entities and relationships.

Example:

```sql
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(20) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Think about:
- Indexes.
- Constraints.
- Query patterns.
- Data growth.
- Partitioning if necessary.

### Step 6: Detailed Design

Explain important decisions.

For example:
- How do we generate unique short codes?
- What happens if two users generate the same code?
- How do we handle cache misses?
- How do we track analytics without slowing down redirects?

### Step 7: Scalability and Reliability

Discuss:
- Horizontal scaling.
- Caching.
- Replication.
- Load balancing.
- Queues.
- Retry mechanisms.
- Idempotency.
- Failure isolation.

### Step 8: Trade-offs

Every architectural decision has trade-offs.

Example:

| Decision | Benefit | Trade-off |
|---|---|---|
| Redis caching | Low read latency | Cache invalidation |
| PostgreSQL | Strong consistency | Write scaling may need additional design |
| Kafka analytics | Decouples redirect from analytics | Operational complexity and eventual consistency |
| Read replicas | More read capacity | Replication lag |

### Senior-Level Follow-up

**What if the interviewer changes the requirements halfway through?**

I would revisit the affected assumptions and explain which architectural components need to change.

For example, if the system suddenly needs global analytics with near-real-time reporting, I might introduce an event pipeline and a dedicated analytics storage system rather than forcing all analytics queries onto the transactional database.

---

# 2. How Do You Perform Capacity Estimation?

### Interview Question
Why is capacity estimation important?

### Answer

Capacity estimation helps us understand the expected resource requirements before selecting infrastructure.

Let's use a notification system.

Assume:

```text
Users:                  5 million
Notifications/user/day: 4
Average payload:        2 KB
```

### Step 1: Daily notifications

```text
5,000,000 × 4 = 20,000,000 notifications/day
```

### Step 2: Average throughput

```text
20,000,000 / 86,400
≈ 231 notifications/second
```

### Step 3: Peak throughput

Assume peak traffic is 10 times average:

```text
231 × 10 = 2,310 notifications/second
```

### Step 4: Daily storage

```text
20,000,000 × 2 KB
≈ 40 GB/day
```

This is raw payload volume before indexes, metadata, replication, and storage overhead.

### Step 5: Retention

For 30 days:

```text
40 GB × 30 = 1.2 TB
```

Now we have a rough storage estimate.

### What else should we estimate?

- Read/write ratio.
- Network bandwidth.
- Concurrent connections.
- Database connections.
- Cache size.
- Queue throughput.
- Retention period.
- Replication overhead.

### Senior-Level Follow-up

**What if you don't know the expected traffic?**

Ask clarifying questions and state assumptions explicitly.

You can design an initial architecture around reasonable estimates, then explain how it can evolve as traffic grows.

The goal isn't perfect prediction. It's making informed decisions.

---

# 3. How Do You Choose Between SQL and NoSQL?

### Interview Question
When would you choose PostgreSQL versus MongoDB or DynamoDB?

### Answer

The choice depends on data relationships, query patterns, consistency requirements, and operational constraints.

| Requirement | PostgreSQL | MongoDB | DynamoDB |
|---|---|---|---|
| Relational data | Excellent | Limited relational modeling | Limited relational modeling |
| Complex joins | Excellent | Limited | Not designed for joins |
| Transactions | Strong ACID | Multi-document transactions | Transactions supported |
| Flexible documents | JSONB available | Excellent | Document/key-value model |
| Managed horizontal scaling | Requires architecture choices | Supports sharding | Managed partitioned scaling |
| Fixed access patterns | Good | Good | Particularly important |

### Example: Real Estate CRM

You have:

```text
Organizations
Users
Companies
Contacts
Leads
Properties
Deals
```

These entities have relationships and transactional requirements.

PostgreSQL is a strong choice.

### Example: Product Catalog

Products may have different attributes:

```json
{
  "name": "Laptop",
  "attributes": {
    "ram": "16GB",
    "storage": "512GB",
    "screen_size": "15.6"
  }
}
```

PostgreSQL JSONB or MongoDB may work well, depending on the access patterns.

### Senior-Level Follow-up

**Can we use SQL and NoSQL together?**

Yes.

A common architecture uses PostgreSQL as the source of truth and a specialized database for a particular access pattern.

For example:

```text
PostgreSQL
    |
    v
Outbox / CDC
    |
    v
Indexing Worker
    |
    +----> OpenSearch
    |
    +----> Vector Database
```

The important thing is to define data ownership and synchronization behavior.

---

# 4. How Do You Design a URL Shortener?

### Interview Question
Design a URL-shortening service like Bitly.

### Functional Requirements

1. Create a short URL.
2. Redirect users to the original URL.
3. Support custom aliases.
4. Track URL analytics.
5. Support expiration.

### Architecture

```text
             Client
                |
                v
           Load Balancer
                |
                v
           URL Service
                |
          +-----+------+
          |            |
          v            v
       Redis       PostgreSQL
          |
          v
      URL Mapping

Redirect Analytics
       |
       v
      Kafka
       |
       v
 Analytics Workers
```

### How do we generate short codes?

One approach is Base62 encoding.

Base62 uses:

```text
0-9
a-z
A-Z
```

We generate a unique numeric ID and encode it.

Example:

```text
Database ID: 125000
       |
       v
   Base62
       |
       v
   short code
```

Another approach is generating random codes and enforcing uniqueness through a database constraint.

### How does redirection work?

```text
GET /abc123
     |
     v
Check Redis
     |
     +---- Cache Hit ----> Original URL
     |
     +---- Cache Miss
               |
               v
         PostgreSQL
               |
               v
          Update Redis
               |
               v
         Original URL
```

Return:

```http
HTTP/1.1 302 Found
Location: https://example.com/article
```

### Why use 302 instead of 301?

- `301`: Permanent redirect. Browsers and intermediaries may cache it.
- `302`: Temporary redirect. Generally gives us more control over subsequent redirects and analytics.

The choice depends on product requirements.

### Senior-Level Follow-up

**What happens if two requests generate the same short code?**

Use a unique database constraint.

If insertion fails due to a uniqueness conflict, generate another code and retry with a bounded retry policy.

Never rely only on checking whether a code exists before inserting. Two concurrent requests could both pass that check.

---

# 5. How Do You Design a Rate Limiter?

### Interview Question
Design a distributed rate limiter.

### Requirements

- Limit requests per user.
- Support multiple application instances.
- Low latency.
- Work across multiple servers.
- Return HTTP 429 when the limit is exceeded.

### Architecture

```text
           Client
              |
              v
         API Gateway
              |
              v
        Rate Limiter
              |
              v
            Redis
              |
         +----+----+
         |         |
         v         v
      Allowed   Rejected
         |         |
         v         v
      Backend   HTTP 429
```

### Algorithm: Token Bucket

Each user has a bucket containing tokens.

- Tokens are added at a configured rate.
- Each request consumes one token.
- If tokens are available, the request is allowed.
- Otherwise, the request is rejected.

Example:

```text
Capacity: 10 tokens
Refill:   2 tokens/second
```

A user can make 10 requests immediately, then receives 2 additional tokens per second.

### Why Redis?

If each application instance maintains its own rate-limit state, users can bypass the intended global limit by sending requests to different instances.

Redis provides shared state.

For correctness, token updates should be atomic, for example using a Lua script.

### Senior-Level Follow-up

**What happens if Redis becomes unavailable?**

It depends on the endpoint and security requirements.

Two strategies:

**Fail-open:**
- Allow requests.
- Preserve application availability.
- Risk uncontrolled traffic.

**Fail-closed:**
- Reject requests.
- Protect the service.
- Risk blocking legitimate users.

For login and sensitive endpoints, fail-closed or a carefully designed fallback may be appropriate. For less sensitive endpoints, fail-open may be acceptable.

The decision should be explicit.

---

# 6. How Do You Design a Notification Service?

### Interview Question
Design a notification system supporting email, SMS, and push notifications.

### Requirements

- Support multiple notification channels.
- Process notifications asynchronously.
- Retry temporary failures.
- Avoid duplicate notifications where possible.
- Track delivery status.

### Architecture

```text
       Order Service
             |
             v
       Notification API
             |
             v
           Kafka
             |
      +------+------+
      |      |      |
      v      v      v
    Email   SMS    Push
    Worker Worker Worker
      |      |      |
      v      v      v
   Provider Provider Provider
```

### Why asynchronous processing?

Imagine an order is successfully created.

Sending an email might take several seconds because the external provider is slow.

We shouldn't force the order request to wait for email delivery.

Instead:

1. Create the order.
2. Publish a notification event reliably.
3. Return the order response.
4. Process the notification asynchronously.

### How do we handle retries?

Use exponential backoff for transient failures.

Example:

```text
Attempt 1: Immediately
Attempt 2: 2 seconds
Attempt 3: 4 seconds
Attempt 4: 8 seconds
```

After the retry limit, move the event to a dead-letter queue for investigation or controlled reprocessing.

### How do we prevent duplicate notifications?

Use an idempotency key.

Example:

```text
notification:{event_id}:{channel}
```

Store processing state and ensure duplicate events don't trigger the same logical notification repeatedly.

However, there's an important limitation:

If the external provider accepts a notification but our worker crashes before recording success, a retry could send it again.

True exactly-once delivery to an external provider generally cannot be guaranteed unless the provider supports suitable idempotency semantics.

### Senior-Level Follow-up

**How do you ensure an order event isn't lost between PostgreSQL and Kafka?**

Use the transactional outbox pattern.

```text
Database Transaction
       |
       +---- Insert Order
       |
       +---- Insert Outbox Event
                    |
                    v
             Outbox Worker
                    |
                    v
                  Kafka
```

Both the order and outbox record are committed in the same database transaction.

---

# 7. How Do You Design a Chat Application?

### Interview Question
Design a real-time chat system similar to WhatsApp or a customer-support chat.

### Requirements

- Send and receive messages.
- Real-time communication.
- Message persistence.
- Online/offline status.
- Message history.
- Multiple concurrent connections.

### Architecture

```text
              Clients
                 |
                 v
            Load Balancer
                 |
                 v
          WebSocket Gateway
                 |
          +------+------+
          |             |
          v             v
      Chat Service   Redis
          |             |
          v             v
      PostgreSQL    Pub/Sub
```

### Why WebSockets?

HTTP normally follows a request-response model.

WebSockets establish a persistent, bidirectional connection.

This allows the server to send messages without waiting for the client to initiate another HTTP request.

### Why Redis Pub/Sub?

Imagine:

```text
User A ---> Gateway 1

User B ---> Gateway 2
```

User A sends a message, but User B is connected to another gateway.

Redis Pub/Sub can distribute the message between gateway instances.

### Is Redis Pub/Sub enough for message persistence?

No.

Redis Pub/Sub is not a durable message queue. A disconnected subscriber can miss messages.

Persist messages in PostgreSQL before considering them successfully stored.

A robust design could be:

```text
Client
  |
  v
Chat Service
  |
  v
PostgreSQL
  |
  v
Outbox / Event Stream
  |
  v
Message Distribution
  |
  v
WebSocket Gateway
```

### Senior-Level Follow-up

**How do you guarantee message ordering?**

Define the ordering requirement first.

For example, messages within one conversation may need ordering.

Possible approaches:
- Assign a monotonically increasing conversation sequence.
- Serialize message writes per conversation where necessary.
- Partition events by conversation ID in Kafka.
- Use server-generated timestamps or sequence numbers rather than trusting client clocks.

Global ordering across all conversations is usually unnecessary and expensive.

---

# 8. How Do You Design an E-commerce Search System?

### Interview Question
Design a search system for an e-commerce platform.

This is especially important for modern backend and AI engineering roles.

### Requirements

Users should be able to:

- Search products by keywords.
- Filter by category and price.
- Sort by price or relevance.
- Handle spelling mistakes.
- Search using natural language.
- Find semantically similar products.

### Architecture

```text
             Merchant
                |
                v
          Product API
                |
                v
           PostgreSQL
                |
             Outbox
                |
                v
          Indexing Worker
                |
          +-----+------+
          |            |
          v            v
      OpenSearch    Vector DB
          |            |
          +-----+------+
                |
                v
             Search API
                |
                v
          Hybrid Retrieval
                |
                v
             Ranking
                |
                v
            Products
```

### Why not query PostgreSQL directly?

PostgreSQL is excellent for transactional data.

However, advanced search features may require:
- Inverted indexes.
- Relevance scoring.
- Fuzzy matching.
- Faceted search.
- Vector similarity.

A specialized search engine can handle these workloads more effectively.

### What is hybrid search?

Hybrid search combines:

**Lexical search:**

Matches actual terms using techniques such as BM25.

**Semantic search:**

Uses embeddings to find conceptually similar content.

Example:

User searches:

```text
"comfortable shoes for running"
```

Semantic search may retrieve products described as:

```text
"lightweight athletic footwear"
```

Even though the exact words don't match.

### How do we combine the results?

One approach is Reciprocal Rank Fusion (RRF).

It combines ranked lists rather than requiring lexical and vector scores to have directly comparable scales.

A simplified formula:

$$
RRF(d) = \sum_{r \in R} \frac{1}{k + rank_r(d)}
$$

Where:
- `d` is a document.
- `R` is the set of ranked result lists.
- `rank_r(d)` is the document's position in a list.
- `k` is a constant.

### Senior-Level Follow-up

**What if lexical indexing succeeds but embedding generation fails?**

Track the indexing state separately.

For example:

```text
Product ID: 123

Lexical Status:  Indexed
Vector Status:   Failed
```

Retry embedding generation independently.

The product remains searchable through lexical retrieval while semantic indexing is temporarily unavailable.

This is an example of designing for partial failure rather than treating indexing as one indivisible operation.

---

# 9. How Do You Design a Distributed Cache?

### Interview Question
Design a distributed cache similar to Redis.

### Requirements

- GET and SET.
- TTL.
- Eviction.
- Low latency.
- High throughput.
- Horizontal scalability.

### Architecture

```text
            Clients
               |
               v
          Cache Gateway
               |
               v
        Consistent Hashing
               |
       +-------+-------+
       |       |       |
       v       v       v
     Node 1  Node 2  Node 3
       |       |       |
       v       v       v
     Memory  Memory  Memory
```

### Why consistent hashing?

When a new cache node joins, we want to minimize how many keys move between nodes.

Consistent hashing maps keys and nodes onto a logical ring.

### How do we handle node failure?

Possible approaches:

- Replicate data across nodes.
- Detect unhealthy nodes.
- Reassign ownership.
- Rebuild lost cache entries.
- Use a fallback source of truth.

### Senior-Level Follow-up

**Is a distributed cache always strongly consistent?**

No.

It depends on the design.

Some caches prioritize availability and performance, accepting temporary inconsistency.

For applications that require stronger guarantees, the system needs explicit coordination or a different data ownership strategy.

---

# 10. How Do You Design a File Storage Service?

### Interview Question
Design a service that allows users to upload, download, and share files.

### Requirements

- Upload files.
- Download files.
- Support large files.
- Manage permissions.
- Support expiration links.
- Store metadata.

### Architecture

```text
            Client
               |
               v
           File API
               |
        +------+------+
        |             |
        v             v
   PostgreSQL     Object Storage
   Metadata       File Content
```

### Why object storage?

Databases are generally not the ideal place to store large file contents.

Object storage is designed for scalable file storage.

Examples:
- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.

### How do you upload large files?

Use multipart uploads.

```text
File
 |
 +---- Part 1
 |
 +---- Part 2
 |
 +---- Part 3
 |
 v
Object Storage
```

This allows:
- Parallel upload.
- Retry of failed parts.
- Better handling of large files.

### How do you secure downloads?

Generate short-lived signed URLs after authorization.

The application checks the user's permission before issuing the URL.

The object storage service then handles the download.

### Senior-Level Follow-up

**What if the database metadata is created but the file upload fails?**

Use a lifecycle such as:

```text
PENDING
   |
   v
UPLOADING
   |
   +---- Failure ----> FAILED
   |
   v
AVAILABLE
```

Run cleanup jobs for abandoned uploads and incomplete multipart sessions.

Don't assume database and object storage operations form one atomic transaction.

---

# 11. How Do You Choose Between Synchronous and Asynchronous Communication?

### Interview Question
When should microservices communicate synchronously or asynchronously?

### Answer

There is no universal answer.

### Synchronous communication

Examples:
- HTTP.
- gRPC.

```text
Service A
   |
   | HTTP/gRPC
   v
Service B
   |
   v
Response
```

Use when:
- An immediate response is required.
- The caller needs the result to continue.
- The operation is relatively short.

Advantages:
- Simple request-response flow.
- Immediate feedback.

Disadvantages:
- Runtime coupling.
- Dependency latency.
- Cascading failures.

### Asynchronous communication

Examples:
- Kafka.
- RabbitMQ.

```text
Service A
   |
   v
Message Broker
   |
   v
Service B
```

Use when:
- Work can happen later.
- Processing takes a long time.
- You need buffering.
- You want to decouple services.

Advantages:
- Better failure isolation.
- Independent processing.
- Buffering during traffic spikes.

Disadvantages:
- Eventual consistency.
- More complicated debugging.
- Duplicate messages and retries.

### Senior-Level Follow-up

**Should every microservice use Kafka?**

No.

Introducing a broker creates operational and architectural complexity.

Use asynchronous messaging when the business workflow benefits from it, not simply because the architecture contains microservices.

---

# 12. How Do You Handle a Single Point of Failure?

### Interview Question
What is a Single Point of Failure (SPOF)?

### Answer

A SPOF is a component whose failure can make the entire system unavailable or prevent a critical operation.

Example:

```text
All Services
     |
     v
 Single Database
     |
     X
   Failure
```

If the database becomes unavailable, the entire application may stop working.

### How do you reduce SPOFs?

- Database replication.
- Multiple application instances.
- Load balancers.
- Multiple availability zones.
- Broker replication.
- Redundant network paths.
- Automated failover.
- Backups and recovery procedures.

### Important distinction

Replication improves availability, but it doesn't replace backups.

If a user accidentally deletes data, replication may copy that deletion to replicas.

You still need backups and tested recovery procedures.

---

# 13. How Do You Design for Idempotency?

### Interview Question
What is idempotency, and why is it important in distributed systems?

### Answer

An operation is idempotent if performing it multiple times produces the same intended result as performing it once.

Consider payment processing.

A client sends:

```http
POST /payments
Idempotency-Key: payment-123
```

The server processes the payment but the response gets lost.

The client retries.

Without idempotency, the customer could be charged twice.

### Solution

Store the idempotency key and its associated operation result.

Conceptually:

```text
Request
   |
   v
Check Idempotency Key
   |
   +---- Existing Completed Request
   |             |
   |             v
   |       Return Stored Result
   |
   +---- New Request
                 |
                 v
          Process Payment
                 |
                 v
          Store Result
```

Use a unique database constraint to prevent concurrent requests from processing the same key independently.

Also consider:
- Request payload consistency.
- In-progress requests.
- Key expiration.
- Atomic state transitions.
- Provider-side idempotency support.

### Senior-Level Follow-up

**Does HTTP POST always mean a non-idempotent operation?**

POST is not inherently idempotent according to HTTP semantics.

However, an application can implement idempotency for a POST endpoint using an idempotency key.

---

# 14. How Do You Decide When to Introduce Microservices?

### Interview Question
When should you split a monolith into microservices?

### Answer

Not every application needs microservices.

I usually start with a modular monolith when:

- The product is relatively new.
- The team is small.
- Domain boundaries are still evolving.
- Independent deployment isn't yet necessary.
- Operational simplicity is valuable.

A microservice architecture becomes more attractive when:

1. Different domains need independent scaling.
2. Teams need independent deployment.
3. Some modules have very different availability requirements.
4. Organizational boundaries align with business capabilities.
5. The operational cost is justified.

### Example

A CRM might start as:

```text
CRM Monolith
    |
    +---- Customer Module
    |
    +---- Property Module
    |
    +---- Sales Module
    |
    +---- Chat Module
```

Later, chat may need independent scaling and deployment.

We could extract it:

```text
CRM Core
   |
   +---- Customer
   +---- Property
   +---- Sales

Chat Service
```

### Senior-Level Follow-up

**What are the biggest challenges of microservices?**

- Distributed transactions.
- Network failures.
- Data consistency.
- Observability.
- Deployment complexity.
- Service discovery.
- Authentication and authorization across services.
- Operational overhead.

The architectural benefit must justify these costs.

---

# 15. How Do You Design a Database for High Traffic?

### Interview Question
Your PostgreSQL database is becoming a bottleneck. What would you do?

### Answer

I would investigate the actual bottleneck before changing the architecture.

### Step 1: Query optimization

- Use `EXPLAIN ANALYZE`.
- Identify slow queries.
- Add appropriate indexes.
- Avoid unnecessary data retrieval.
- Fix N+1 queries.

### Step 2: Connection management

- Use connection pooling.
- Tune maximum connections.
- Monitor connection wait time.
- Avoid holding transactions open unnecessarily.

### Step 3: Caching

Cache frequently accessed, relatively stable data.

### Step 4: Read replicas

Move suitable read-heavy workloads to replicas.

Remember that replication lag means replicas may return stale data.

### Step 5: Partitioning

Partition large tables when it improves maintenance and query performance.

### Step 6: Sharding

If one database instance cannot handle the workload even after optimization and vertical scaling, consider distributing data across multiple database instances.

Sharding introduces significant complexity.

### Senior-Level Follow-up

**Would you immediately introduce sharding?**

No.

I'd first establish that the bottleneck is genuinely database capacity and not inefficient queries, missing indexes, excessive connections, or application-level problems.

---

# 16. How Do You Design a System for High Availability?

### Interview Question
How would you design a backend service with 99.99% availability?

### Answer

99.99% availability allows approximately:

```text
52.56 minutes of downtime per year
```

The system needs multiple layers of resilience.

Example:

```text
                Clients
                   |
                   v
             Global Load Balancer
                   |
          +--------+--------+
          |                 |
          v                 v
       Region A          Region B
          |                 |
          v                 v
      App Cluster       App Cluster
          |                 |
          +--------+--------+
                   |
                   v
             Data Layer
```

Important considerations:

- Multiple application instances.
- Health checks.
- Automatic failover.
- Database replication.
- Backups.
- Graceful degradation.
- Timeouts.
- Circuit breakers.
- Capacity planning.
- Disaster recovery.

### Senior-Level Follow-up

**Does running multiple application instances guarantee high availability?**

No.

If all instances depend on one database, one network path, or one availability zone, that dependency can still become a single point of failure.

Availability must be considered across the entire request path.

---

# 17. What Are the Most Important Distributed System Trade-offs?

### Interview Question
What trade-offs do you consider when designing distributed systems?

### Answer

There are several important trade-offs.

| Trade-off | Option A | Option B |
|---|---|---|
| Consistency | Strong | Eventual |
| Communication | Synchronous | Asynchronous |
| Data | SQL | NoSQL |
| Availability | Fail-open | Fail-closed |
| Deployment | Monolith | Microservices |
| Caching | Read-through | Cache-aside |
| Scaling | Vertical | Horizontal |
| Processing | Immediate | Background |
| Storage | Centralized | Distributed |

The important part isn't memorizing which option is better.

You need to understand the business requirements and explain why you selected a particular approach.

### Example

For an e-commerce product search:

- Eventual consistency may be acceptable.
- Search indexing can happen asynchronously.
- Product availability may need a fresh check before checkout.

For payment processing:

- Stronger consistency and careful idempotency are important.
- We shouldn't treat an eventually consistent search index as the source of truth for payment decisions.

---

# 18. How Do You Present Your Design to the Interviewer?

### Interview Question
How do you communicate your architecture decisions?

### Answer

I would explain the design in this order:

1. Clarify requirements.
2. State assumptions.
3. Estimate workload.
4. Draw high-level architecture.
5. Define APIs.
6. Design data models.
7. Explain critical workflows.
8. Identify bottlenecks.
9. Discuss failure handling.
10. Explain trade-offs.

Avoid spending 30 minutes explaining database indexes before the interviewer understands your architecture.

A good system design interview is a technical discussion, not a presentation where you talk continuously.

Ask questions, explain decisions, and adapt to feedback.

---

# Full System Design Practice — URL Shortener

Let's bring the concepts together.

### Requirements

Design a service that:

- Generates short URLs.
- Redirects users.
- Supports 10 million registered users.
- Handles 100 million redirects per day.
- Provides basic analytics.
- Has high availability.

### Step 1: Estimate traffic

```text
Redirects/day: 100 million

Average QPS:
100M / 86,400
≈ 1,157 requests/second

Peak QPS (5x):
≈ 5,785 requests/second
```

### Step 2: Architecture

```text
                 Clients
                    |
                    v
                Load Balancer
                    |
                    v
                 URL API
                    |
             +------+------+
             |             |
             v             v
           Redis       PostgreSQL
             |
             v
         URL Mapping

Redirect Event
      |
      v
     Kafka
      |
      v
 Analytics Workers
      |
      v
 Analytics Storage
```

### Step 3: Data Model

```sql
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(20) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    user_id UUID,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ
);

CREATE INDEX idx_urls_expires_at
ON urls (expires_at);
```

### Step 4: Create URL workflow

```text
Client
  |
  v
POST /urls
  |
  v
Validate URL
  |
  v
Generate Short Code
  |
  v
Insert Into PostgreSQL
  |
  v
Return Short URL
```

### Step 5: Redirect workflow

```text
GET /abc123
     |
     v
Redis Lookup
     |
     +---- Hit ----> Return Redirect
     |
     +---- Miss
             |
             v
        PostgreSQL
             |
             v
         Redis SET
             |
             v
        Return Redirect
```

### Step 6: Analytics

Don't make the redirect request wait for analytics processing.

Publish an event asynchronously.

```json
{
  "event_type": "url_redirected",
  "short_code": "abc123",
  "timestamp": "2026-12-30T12:00:00Z"
}
```

### Step 7: Failure handling

| Failure | Strategy |
|---|---|
| Redis unavailable | Fall back to PostgreSQL with protection against overload |
| PostgreSQL unavailable | Return an appropriate service error; don't invent a mapping |
| Kafka unavailable | Use durable event buffering or an outbox strategy |
| Worker crashes | Retry processing |
| Duplicate analytics event | Deduplicate or use idempotent aggregation |
| Application instance crashes | Load balancer routes to healthy instances |

### Step 8: Bottlenecks

Potential bottlenecks:

- PostgreSQL read throughput.
- Redis memory.
- Hot URLs receiving huge traffic.
- Kafka consumer lag.
- Analytics storage.
- Network bandwidth.

Potential improvements:

- CDN or edge caching where appropriate.
- Read replicas.
- Cache replication.
- Partition analytics data.
- Horizontal worker scaling.

---

# Part 14 — Quick Assessment

Try answering these as if you're in a real senior backend interview.

1. What are the eight steps you follow in system design?
2. How do you estimate QPS and storage?
3. How do you choose between PostgreSQL and NoSQL?
4. How would you design a URL shortener?
5. How would you generate unique short codes?
6. How would you design a distributed rate limiter?
7. Why would you use Token Bucket instead of Fixed Window?
8. How would you design a notification service?
9. How would you prevent duplicate notifications?
10. How would you design a real-time chat application?
11. How would you guarantee message ordering?
12. What is hybrid search?
13. How would you handle partial indexing failures?
14. How do you identify a single point of failure?
15. When would you choose synchronous versus asynchronous communication?
16. How do you design an idempotent API?
17. When should you migrate from a monolith to microservices?
18. How do you scale PostgreSQL?
19. How would you design a highly available system?
20. Explain the trade-offs between consistency and availability.

---

**Next:** [Part 15 — Scalability, Reliability & High Availability](part-15-scalability-reliability-and-high-availability.md)
