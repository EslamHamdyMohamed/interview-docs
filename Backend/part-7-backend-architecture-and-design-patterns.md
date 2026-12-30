# PART 7 — Backend Architecture & Design Patterns

This section is particularly important for senior backend interviews.

At the senior level, interviewers don't just ask whether you know microservices or Clean Architecture. They want to know:

- Why did you choose this architecture?
- What problems does it solve?
- What are its disadvantages?
- When would you avoid it?
- How do you apply it in a real production system?
- How do you keep the code maintainable as the business grows?

We'll use Go examples and practical scenarios from systems such as e-commerce, payments, auctions, and order management.

## 1. What is the difference between a Monolithic Architecture and Microservices?

**Interviewer:** What is the difference between a monolith and microservices? When would you choose each?

**Answer:**

A monolithic architecture is an application where multiple business capabilities are deployed as one application.

For example:

```plaintext
              Monolithic Application
                       |
       +---------------+---------------+
       |               |               |
    Users           Orders          Payments
       |               |               |
       +---------------+---------------+
                       |
                   Database
```

All modules are typically deployed together.

Microservices architecture splits an application into independently deployable services.

```plaintext
                API Gateway
                     |
       +-------------+-------------+
       |             |             |
    User Service  Order Service  Payment Service
       |             |             |
    User DB        Order DB      Payment DB
```

Each service owns a specific business capability and ideally its own data.

### Advantages and disadvantages

| Monolith | Microservices |
|--------|--------|
| Simple deployment | Independent deployment |
| Easier local debugging | More complex debugging |
| Simple transactions | Distributed consistency challenges |
| Lower infrastructure cost | Higher infrastructure cost |
| Easier initial development | Independent team ownership |
| Can become tightly coupled | Network communication overhead |
| Scale the application | Scale services independently |

**Senior-level follow-up: When would you choose a monolith?**

I would start with a modular monolith when:

- The product is relatively new.
- The domain is still evolving.
- The development team is small.
- Independent deployment isn't necessary.
- The system doesn't have significant scaling bottlenecks.

I would consider microservices when business capabilities require independent scaling, deployment, ownership, or fault isolation.

**Important:** Microservices are not automatically better. They introduce distributed systems complexity, network failures, observability requirements, and data consistency challenges.

---

## 2. What is a Modular Monolith?

**Interviewer:** What is a modular monolith, and how is it different from a traditional monolith?

**Answer:**

A modular monolith is a single deployable application divided into well-defined business modules with explicit boundaries.

Example:

```plaintext
Application
    |
    +-- Users Module
    |
    +-- Orders Module
    |
    +-- Payments Module
    |
    +-- Inventory Module
```

Each module owns its business logic and exposes well-defined interfaces.

For example:

```plaintext
internal/
    users/
        handler/
        service/
        repository/
        model/

    orders/
        handler/
        service/
        repository/
        model/

    payments/
        handler/
        service/
        repository/
        model/
```

The key difference from an ordinary monolith is that modules should not freely access each other's internal implementation.

**How do modules communicate?**

Through explicit interfaces or application-level contracts.

For example, the order module may depend on a payment interface rather than directly importing the payment module's database repository.

**Senior-level follow-up: Why might a modular monolith be a good starting point?**

Because it provides:

1. Simpler deployment.
2. Easier local development.
3. Lower operational overhead.
4. Clear domain boundaries.
5. A possible migration path toward microservices.

However, extracting a module later is not automatic. We must identify its data ownership, communication contracts, and transaction boundaries.

---

## 3. What is Layered Architecture?

**Answer:**

Layered Architecture organizes application responsibilities into separate layers.

A common backend structure is:

```plaintext
Presentation Layer
        |
Business Logic Layer
        |
Data Access Layer
        |
Database
```

### Responsibilities

**Presentation Layer**

- HTTP handlers.
- Request validation.
- Response formatting.
- Authentication middleware.

**Business Logic Layer**

- Business rules.
- Application workflows.
- Domain operations.

**Data Access Layer**

- SQL queries.
- Database communication.
- Persistence logic.

Example in Go:

```go
// Handler
func (h *OrderHandler) Create(c *gin.Context) {
    var req CreateOrderRequest

    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(400, gin.H{"error": "invalid request"})
        return
    }

    order, err := h.orderService.Create(
        c.Request.Context(),
        req,
    )

    if err != nil {
        c.JSON(500, gin.H{"error": "internal error"})
        return
    }

    c.JSON(201, order)
}
```

Service:

```go
func (s *OrderService) Create(
    ctx context.Context,
    req CreateOrderRequest,
) (*Order, error) {

    // Business rules
    // Validate products
    // Calculate total
    // Create order

    return s.repo.Create(ctx, req)
}
```

Repository:

```go
func (r *OrderRepository) Create(
    ctx context.Context,
    req CreateOrderRequest,
) (*Order, error) {

    // Database operations

    return &Order{}, nil
}
```

**Senior-level follow-up: What is the disadvantage of traditional layered architecture?**

A common problem is that business logic becomes tightly coupled to infrastructure.

For example, the service layer might directly depend on PostgreSQL-specific implementations.

As the application grows, changing infrastructure becomes harder.

This is one reason we consider Dependency Inversion and Clean Architecture.

---

## 4. What is Clean Architecture?

**Interviewer:** Explain Clean Architecture and its dependency rule.

**Answer:**

Clean Architecture is an architectural approach that separates business rules from infrastructure and external frameworks.

The most important principle is:

**Dependencies should point inward toward the business/domain logic.**

Example:

Typical layers:

1. Entities / Domain: Core business rules.
2. Use Cases / Application: Application-specific workflows.
3. Interface Adapters: Controllers, presenters, repositories.
4. Frameworks and Drivers: Gin, PostgreSQL, Redis, Kafka.

Example:

```plaintext
internal/
    domain/
        order.go

    application/
        create_order.go

    ports/
        order_repository.go

    adapters/
        postgres/
            order_repository.go
        http/
            order_handler.go

    infrastructure/
        database/
        redis/
```

The application layer defines what it needs:

```go
type OrderRepository interface {
    Create(ctx context.Context, order *Order) error
    GetByID(ctx context.Context, id string) (*Order, error)
}
```

The PostgreSQL adapter implements that interface.

```go
type PostgresOrderRepository struct {
    db *sql.DB
}
```

The use case depends on the interface, not the concrete PostgreSQL repository.

**Senior-level follow-up: What is the main benefit?**

Business logic can be tested independently of the database, HTTP framework, and external providers.

It also makes infrastructure replacement easier.

**Follow-up: Does Clean Architecture mean we must create interfaces for everything?**

No.

I introduce interfaces at meaningful boundaries, especially where they provide dependency inversion, testability, or interchangeable implementations.

Creating unnecessary interfaces increases complexity without adding meaningful flexibility.

---

## 5. What is Hexagonal Architecture (Ports and Adapters)?

**Answer:**

Hexagonal Architecture separates the application core from external systems through ports and adapters.

The idea is that the business logic should not depend directly on how it communicates with external systems.

**Ports** define the interfaces through which the application communicates.

**Adapters** implement those interfaces.

Example:

A payment application needs to charge customers.

Port:

```go
type PaymentProvider interface {
    Charge(
        ctx context.Context,
        amount int64,
        currency string,
    ) (string, error)
}
```

Adapters:

```plaintext
PaymentProvider
      |
      +---- Stripe Adapter
      |
      +---- Paymob Adapter
      |
      +---- Mock Adapter
```

The application can use different providers without changing its core business logic.

**Senior-level follow-up: What is the difference between Clean and Hexagonal Architecture?**

They share similar goals:

- Separation of concerns.
- Dependency inversion.
- Independent business logic.
- Testability.

But they emphasize different architectural views.

- Clean Architecture focuses on concentric layers and dependency direction.
- Hexagonal Architecture focuses on ports and adapters around an application core.

They are complementary rather than mutually exclusive.

---

## 6. What is Domain-Driven Design (DDD)?

**Interviewer:** What is DDD, and why would you use it?

**Answer:**

Domain-Driven Design is an approach to software design that focuses on understanding and modeling the business domain.

The objective is to create software structures that represent real business concepts and rules.

Important DDD concepts include:

**1. Entity**

An object identified by its identity.

Example:

```go
type Order struct {
    ID     string
    Status OrderStatus
}
```

Two orders can have the same attributes but are still different entities because they have different identities.

**2. Value Object**

An immutable concept identified by its values rather than identity.

Example:

```go
type Money struct {
    Amount   int64
    Currency string
}
```

**3. Aggregate**

A group of related domain objects treated as one consistency boundary.

**4. Aggregate Root**

The entry point for modifying an aggregate.

**5. Repository**

An abstraction for retrieving and persisting domain aggregates.

**6. Domain Service**

Business logic that doesn't naturally belong to one entity or value object.

**7. Bounded Context**

A boundary within which a domain model has a specific meaning.

### Real-world example: Auction system

An auction might contain:

```plaintext
Auction Aggregate
    |
    +-- Auction ID
    +-- Current Bid
    +-- Highest Bidder
    +-- Status
    +-- End Time
```

A bid operation should enforce rules such as:

- Auction must be active.
- Bid must be higher than the current bid.
- Bidder must be eligible.
- Bid must satisfy minimum increment rules.

These rules belong in the domain/application boundary, not inside an HTTP handler.

**Senior-level follow-up: What is a Bounded Context?**

A bounded context defines where a particular domain model applies.

For example, `Customer` might mean different things in:

- Sales.
- Billing.
- Shipping.

Rather than forcing one shared model across every domain, each context can own its representation and communicate through explicit contracts.

**Follow-up: Is DDD the same as microservices?**

No.

DDD is a modeling and design approach. Bounded contexts can help identify service boundaries, but DDD does not require microservices.

---

# Design Principles & Patterns

## 7. What are the SOLID principles?

**Answer:**

SOLID is a collection of five software design principles that help build maintainable and extensible applications.

### S — Single Responsibility Principle (SRP)

A component should have one reason to change.

Bad example:

```go
type UserService struct {
    db *sql.DB
}

func (s *UserService) CreateUser() error {
    // Validate user
    // Insert into database
    // Send email
    // Generate PDF
    // Send notification
    return nil
}
```

This service has too many responsibilities.

Better:

```plaintext
UserService
    |
    +-- UserRepository
    +-- EmailService
    +-- NotificationService
```

### O — Open/Closed Principle (OCP)

Software entities should be open for extension but closed for modification.

Example:

```go
type PaymentProcessor interface {
    Pay(ctx context.Context, amount int64) error
}
```

We can add different payment providers without changing the business workflow.

### L — Liskov Substitution Principle (LSP)

An implementation should be usable wherever its abstraction is expected without breaking expected behavior.

For example, every implementation of `PaymentProcessor` must honor the payment contract and its documented error semantics.

### I — Interface Segregation Principle (ISP)

Clients shouldn't depend on methods they don't need.

Instead of:

```go
type Repository interface {
    Create()
    Update()
    Delete()
    Export()
    SendEmail()
    GenerateReport()
}
```

Prefer smaller interfaces:

```go
type OrderReader interface {
    GetByID(ctx context.Context, id string) (*Order, error)
}

type OrderWriter interface {
    Create(ctx context.Context, order *Order) error
}
```

### D — Dependency Inversion Principle (DIP)

High-level business logic shouldn't depend on low-level infrastructure implementations.

Both should depend on abstractions.

Example:

```plaintext
OrderService
     |
     v
OrderRepository (interface)
     ^
     |
PostgresRepository
```

**Senior-level follow-up: Which SOLID principle is most important in Go?**

I wouldn't rank one as universally most important. However, Dependency Inversion and Interface Segregation are particularly useful in Go because small interfaces make it easy to decouple business logic from implementations.

---

## 8. What is Dependency Injection (DI)?

**Answer:**

Dependency Injection is a technique where an object receives its dependencies from outside rather than creating them internally.

Without DI:

```go
type OrderService struct {
    repo *PostgresOrderRepository
}

func NewOrderService() *OrderService {
    db := ConnectDB()
    repo := NewPostgresOrderRepository(db)

    return &OrderService{repo: repo}
}
```

Problems:

- Tight coupling.
- Difficult unit testing.
- Harder to replace implementations.
- Hidden infrastructure dependencies.

With DI:

```go
type OrderRepository interface {
    Create(ctx context.Context, order *Order) error
}

type OrderService struct {
    repo OrderRepository
}

func NewOrderService(repo OrderRepository) *OrderService {
    return &OrderService{
        repo: repo,
    }
}
```

Composition happens at the application entry point:

```go
db := ConnectDB()

repo := NewPostgresOrderRepository(db)

service := NewOrderService(repo)

handler := NewOrderHandler(service)
```

**Senior-level follow-up: Does Go need a DI framework?**

Not necessarily.

Go supports simple constructor-based dependency injection naturally.

For many applications, manual dependency injection is clearer than introducing a DI framework.

---

## 9. What is the Repository Pattern?

**Answer:**

The Repository Pattern abstracts data persistence and provides an interface for accessing domain data.

Instead of allowing business logic to execute SQL directly, it interacts with a repository.

Example:

```go
type OrderRepository interface {
    Create(ctx context.Context, order *Order) error
    GetByID(ctx context.Context, id string) (*Order, error)
    Update(ctx context.Context, order *Order) error
}
```

PostgreSQL implementation:

```go
type PostgresOrderRepository struct {
    db *sql.DB
}

func (r *PostgresOrderRepository) GetByID(
    ctx context.Context,
    id string,
) (*Order, error) {
    var order Order

    err := r.db.QueryRowContext(
        ctx,
        `SELECT id, status FROM orders WHERE id = $1`,
        id,
    ).Scan(&order.ID, &order.Status)

    if err != nil {
        return nil, err
    }

    return &order, nil
}
```

**Benefits:**

- Separates persistence from business logic.
- Makes testing easier.
- Provides a clear abstraction.
- Allows alternative persistence implementations.

**Senior-level follow-up: Should every SQL query go through a repository?**

Not necessarily.

I avoid unnecessary abstraction.

For example, reporting queries involving complex joins and aggregations may be better handled by dedicated query services rather than forcing everything into an aggregate-oriented repository.

The objective is maintainability, not blindly applying patterns.

---

## 10. What is the Unit of Work Pattern?

**Answer:**

The Unit of Work Pattern coordinates multiple database operations as one logical transaction.

For example, creating an order might require:

1. Insert order.
2. Insert order items.
3. Decrease product inventory.
4. Insert payment record.

All these operations should succeed or fail together when they belong to the same database transaction.

Example:

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}

defer tx.Rollback()

_, err = tx.ExecContext(
    ctx,
    `INSERT INTO orders (id) VALUES ($1)`,
    orderID,
)
if err != nil {
    return err
}

_, err = tx.ExecContext(
    ctx,
    `UPDATE products SET stock = stock - 1
     WHERE id = $1 AND stock > 0`,
    productID,
)
if err != nil {
    return err
}

if err := tx.Commit(); err != nil {
    return err
}

return nil
```

**Senior-level follow-up: How does Unit of Work differ from Repository?**

- Repository abstracts access to persisted objects or data.
- Unit of Work coordinates changes and commits them as one transaction.

They can work together.

In Go, a transaction manager or transaction-aware repository interface can implement this approach.

---

## 11. What is CQRS?

**Answer:**

CQRS stands for Command Query Responsibility Segregation.

It separates operations that modify data from operations that read data.

- Commands change system state.
- Queries retrieve data without changing system state.

Example:

```plaintext
                 Application
                      |
             +--------+--------+
             |                 |
          Commands           Queries
             |                 |
         Write Model        Read Model
             |                 |
         PostgreSQL       Read Database
```

Example commands:

```plaintext
CreateOrder
CancelOrder
UpdateProduct
```

Example queries:

```plaintext
GetOrderDetails
GetProductCatalog
GetUserOrders
```

**Why use CQRS?**

1. Different read and write requirements.
2. Independent optimization.
3. Complex read models.
4. Different scaling requirements.
5. Better separation of business operations.

**Senior-level follow-up: Does CQRS require separate databases?**

No.

CQRS can be implemented using the same database with separate command and query responsibilities.

Separating databases is an additional architectural decision.

**Follow-up: What is the disadvantage?**

- More complexity.
- Data synchronization challenges.
- Eventual consistency when separate read models are updated asynchronously.
- More infrastructure and monitoring.

I wouldn't introduce CQRS unless the read/write requirements justify it.

---

## 12. What is Event-Driven Architecture (EDA)?

**Answer:**

Event-Driven Architecture is an architecture where components communicate through events representing things that have happened.

Example:

A customer places an order.

```plaintext
Order Service
     |
     v
OrderCreated Event
     |
     v
 Message Broker
     |
     +--------+----------+
     |        |          |
     v        v          v
 Inventory  Notification Analytics
 Service    Service     Service
```

The order service doesn't need to know how every consumer implements its responsibilities.

Example event:

```json
{
  "event_id": "evt_123",
  "event_type": "order.created",
  "order_id": "ord_123",
  "occurred_at": "2026-12-12T10:00:00Z"
}
```

**Benefits:**

- Loose coupling.
- Asynchronous processing.
- Independent consumers.
- Easier integration between business capabilities.

**Senior-level follow-up: What is the difference between an event and a command?**

- A command requests an action: `CreateOrder`.
- An event announces something that already happened: `OrderCreated`.

A command generally has one intended handler, whereas an event can have multiple subscribers.

**Follow-up: What is eventual consistency?**

It means different components may temporarily hold different views of the data, but they are expected to converge eventually.

For example, an order may be created immediately while the analytics service updates its reporting data a few seconds later.

---

## 13. What is the Saga Pattern?

**Answer:**

The Saga Pattern manages distributed business transactions across multiple services without relying on a single database transaction.

Suppose we have an e-commerce checkout:

1. Create order.
2. Reserve inventory.
3. Process payment.
4. Confirm order.

These operations may belong to different services and databases.

```plaintext
Order Created
     |
     v
Reserve Inventory
     |
     v
Process Payment
     |
     v
Confirm Order
```

What happens if payment fails after inventory reservation?

We need a compensating action:

```plaintext
Payment Failed
     |
     v
Release Inventory
     |
     v
Cancel Order
```

There are two main approaches.

**Choreography**

Each service reacts to events and publishes its own events.

Advantages:

- Less central orchestration.
- Services remain relatively independent.

Disadvantages:

- Workflow can become difficult to understand.
- Event dependencies become harder to manage.

**Orchestration**

A central orchestrator coordinates the workflow.

Advantages:

- Centralized workflow visibility.
- Easier to understand complex business processes.

Disadvantages:

- Orchestrator complexity.
- Additional coordination dependency.

**Senior-level follow-up: Are compensating transactions the same as database rollback?**

No.

A database rollback reverses uncommitted operations inside a transaction.

A Saga compensation is a new business operation that attempts to reverse the effects of a previously committed operation.

For example, refunding a completed payment is not the same as rolling back the original payment transaction.

---

## 14. What is an API Gateway?

**Answer:**

An API Gateway is an entry point that sits between clients and backend services.

```plaintext
            Web / Mobile
                 |
                 v
             API Gateway
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Users    Orders   Payments
      Service  Service  Service
```

Common responsibilities:

- Request routing.
- Authentication.
- Rate limiting.
- TLS termination.
- Request validation.
- Logging.
- API versioning.
- Request aggregation.

**Senior-level follow-up: Should business logic live in the API Gateway?**

Generally, no.

The gateway should handle cross-cutting concerns.

Business rules should remain in their owning services.

Putting too much business logic in the gateway creates tight coupling and makes it harder to evolve individual services.

---

## 15. What is Service Discovery?

**Answer:**

Service Discovery allows services to find the network locations of other services dynamically.

In a microservices environment, instances can be created, removed, or restarted.

Hardcoding their IP addresses is not reliable.

Two common approaches:

**Client-side discovery**

The client queries a service registry and selects an available instance.

**Server-side discovery**

A load balancer or proxy resolves the service name and routes traffic to available instances.

Examples of service discovery mechanisms:

- Kubernetes DNS.
- Consul.
- Eureka.

In Kubernetes, a service can communicate with another service using its DNS name:

```plaintext
http://payment-service:8080
```

**Senior-level follow-up: Is Kubernetes DNS enough for service discovery?**

For many Kubernetes deployments, yes.

However, service discovery and health management are separate concerns. You still need readiness probes, proper timeouts, retry policies, and monitoring.

---

# Advanced Architecture Questions

These are additional questions that frequently appear in senior interviews.

| # | Interview question | What you should understand |
|--------|--------|--------|
| 16 | What is the difference between orchestration and choreography? | Workflow coordination |
| 17 | What is the Strangler Fig Pattern? | Gradually replacing a legacy system |
| 18 | What is the Anti-Corruption Layer? | Protecting domain models from external systems |
| 19 | What is the Adapter Pattern? | Integrating different interfaces |
| 20 | What is the Strategy Pattern? | Interchangeable business algorithms |
| 21 | What is the Factory Pattern? | Object creation and encapsulation |
| 22 | What is the Decorator Pattern? | Adding behavior without modifying components |
| 23 | What is the Circuit Breaker Pattern? | Preventing cascading failures |
| 24 | What is the Bulkhead Pattern? | Isolating resource failures |
| 25 | What is the Outbox Pattern? | Reliable database-to-message publishing |

## 5 particularly important senior-level questions

### 16. What is the Strangler Fig Pattern?

It is a migration strategy used to gradually replace a legacy application.

Instead of rewriting the entire system at once:

1. Put a routing layer in front of the legacy application.
2. Implement a new capability in the new application.
3. Route the corresponding traffic to the new application.
4. Gradually migrate more capabilities.
5. Retire the legacy application when migration is complete.

Useful when migrating a large Java monolith to Go microservices without a risky big-bang rewrite.

### 17. What is the Anti-Corruption Layer?

It is a layer that translates an external system's model into your application's domain model.

Example:

Your application uses:

```go
type Payment struct {
    ID     string
    Amount int64
    Status PaymentStatus
}
```

But an external provider returns:

```json
{
  "transaction_reference": "TX123",
  "amount_in_cents": 5000,
  "payment_status": "SUCCESS"
}
```

The adapter translates the provider's response into your internal model.

This prevents external provider changes from spreading throughout your business logic.

### 18. What is the Circuit Breaker Pattern?

It prevents an application from repeatedly calling an unhealthy dependency.

Three states:

**Closed** (Normal)

Requests pass through normally.

---

**Open** (Fail fast)

Requests are rejected without calling the dependency.

---

**Half-Open** (Testing recovery)

A limited number of requests are allowed to check whether the dependency recovered.

This prevents cascading failures when a downstream service becomes unavailable.

### 19. What is the Bulkhead Pattern?

It isolates resources so that a failure in one component doesn't consume all resources available to the application.

Example:

```plaintext
Backend
   |
   +---- Payment Worker Pool (10)
   |
   +---- Report Worker Pool (5)
   |
   +---- Notification Worker Pool (20)
```

If report generation becomes slow, it shouldn't consume all workers and prevent payment processing.

### 20. What is the Outbox Pattern?

It solves the dual-write problem when updating a database and publishing an event.

Within one database transaction:

```plaintext
BEGIN
   |
   +-- Update Order
   |
   +-- Insert Outbox Event
   |
COMMIT
```

A background worker publishes the outbox event to Kafka or RabbitMQ.

This provides reliable event publication with at-least-once delivery, assuming the publisher retries and the outbox is retained until successfully processed.

---

# Architecture Decision Scenarios

These are questions where interviewers expect you to explain your reasoning.

| Interview question | Expected senior-level direction |
|--------|--------|
| Your monolith is becoming difficult to maintain. | Modularize before splitting services |
| Two services need the same data. | Define ownership and use contracts/events |
| Your microservices have circular dependencies. | Revisit bounded contexts and service boundaries |
| A service requires data from three other services. | Consider aggregation, CQRS, or a read model |
| A distributed workflow partially fails. | Saga and compensating operations |
| A legacy provider has inconsistent API responses. | Anti-Corruption Layer |
| One downstream service is slow. | Timeouts, circuit breakers, bulkheads |
| You need to migrate a large legacy application. | Strangler Fig |
| Database and Kafka updates become inconsistent. | Transactional Outbox |
| A single module requires independent scaling. | Evaluate service extraction |

---

**Next:** [Part 8 — Distributed Systems](part-8-distributed-systems.md)
