# PART 12 — Software Engineering, Testing & Code Quality

**Target level:** Senior Backend Engineer (Go)  
**Goal:** Demonstrate that you can build maintainable, testable, reliable software—not just write code that works.

We'll cover 18 important interview topics, with practical Go examples and production scenarios.

---

# 1. What is the difference between Unit, Integration, and E2E Testing?

### Interview Question
What are the different types of software testing?

### Answer

They differ mainly in **scope and what they verify**.

| Type | What it tests | Dependencies | Example |
|---|---|---|---|
| Unit | Individual function or component | Usually mocked or isolated | Test pricing calculation |
| Integration | Interaction between components | Real or realistic dependencies | Test repository with PostgreSQL |
| E2E | Complete business workflow | Full application environment | Register → Login → Create Order → Pay |

### 1. Unit Testing

Tests a small piece of code independently.

Example:

```go
func CalculateTotal(price float64, quantity int) float64 {
    return price * float64(quantity)
}

func TestCalculateTotal(t *testing.T) {
    got := CalculateTotal(100, 3)

    if got != 300 {
        t.Fatalf("expected 300, got %v", got)
    }
}
```

The test doesn't need a database, Redis, or HTTP server.

### 2. Integration Testing

Tests whether different components work correctly together.

For example:

```text
Order Service
     |
     v
Order Repository
     |
     v
PostgreSQL
```

We want to verify:
- SQL queries execute correctly.
- Data is inserted correctly.
- Transactions behave correctly.
- Constraints are enforced.
- Repository methods return the expected results.

For Go, you can use:
- `testing`
- `testcontainers-go`
- PostgreSQL
- Redis
- Docker Compose

### 3. End-to-End Testing

Tests a complete business workflow from the user's perspective.

Example:

```text
Customer
   |
   v
Create Order API
   |
   v
Order Service
   |
   v
Payment Service
   |
   v
Database
   |
   v
Order Confirmed
```

An E2E test verifies that the entire workflow behaves correctly.

### Senior-Level Follow-up

**Question: Should we write more unit tests or integration tests?**

There isn't a universal ratio.

I prefer:
- Many focused unit tests for business logic.
- Integration tests for important infrastructure boundaries.
- A smaller number of E2E tests for critical business workflows.

E2E tests are generally slower and more expensive to maintain.

---

# 2. What is Test-Driven Development (TDD)?

### Interview Question
What is TDD, and how does it work?

### Answer

TDD is a development approach where we write tests before implementing the actual functionality.

It follows three steps:

```text
RED → GREEN → REFACTOR
```

### Step 1: RED

Write a test for functionality that doesn't exist yet.

```go
func TestIsValidEmail(t *testing.T) {
    got := IsValidEmail("test@example.com")

    if !got {
        t.Fatal("expected email to be valid")
    }
}
```

The test fails because `IsValidEmail` hasn't been implemented.

### Step 2: GREEN

Implement the minimum code needed to pass the test.

```go
func IsValidEmail(email string) bool {
    return strings.Contains(email, "@")
}
```

This is sufficient for the simple test, but not a complete email validator.

### Step 3: REFACTOR

Improve the implementation while keeping the tests passing.

For example:

```go
func IsValidEmail(email string) bool {
    _, err := mail.ParseAddress(email)
    return err == nil
}
```

### Why use TDD?

- Encourages testable design.
- Helps clarify requirements.
- Reduces regression risks.
- Provides fast feedback.
- Encourages smaller implementation steps.

### Senior-Level Follow-up

**Does TDD guarantee bug-free software?**

No.

Tests only verify the scenarios we have considered. Poor requirements or incomplete test cases can still produce bugs.

TDD improves feedback and design discipline, but it doesn't replace code reviews, integration tests, security testing, or production monitoring.

---

# 3. What is the difference between Mocking and Stubbing?

### Interview Question
What are mocks and stubs? When do you use them?

### Answer

Both are test doubles: objects used to replace real dependencies during testing.

However, their purposes differ.

**Stub:**
- Returns predefined data.
- Helps control the test environment.

**Mock:**
- Verifies how the system interacts with a dependency.
- Can verify whether a method was called and with which arguments.

### Example

Suppose we have an order service that depends on a payment gateway.

```go
type PaymentGateway interface {
    Charge(ctx context.Context, amount int64) error
}

type OrderService struct {
    payment PaymentGateway
}

func (s *OrderService) CreateOrder(
    ctx context.Context,
    amount int64,
) error {
    return s.payment.Charge(ctx, amount)
}
```

A stub can return a predefined result:

```go
type PaymentStub struct {
    Err error
}

func (p *PaymentStub) Charge(
    ctx context.Context,
    amount int64,
) error {
    return p.Err
}
```

Test:

```go
func TestCreateOrder(t *testing.T) {
    payment := &PaymentStub{}

    service := OrderService{
        payment: payment,
    }

    err := service.CreateOrder(context.Background(), 1000)

    if err != nil {
        t.Fatal(err)
    }
}
```

A mock would additionally verify that `Charge` was called with `1000`.

### Senior-Level Follow-up

**Should we mock everything?**

No.

Over-mocking creates tests that are tightly coupled to implementation details.

I prefer:
- Mock external services when necessary.
- Use real business logic in unit tests.
- Use real PostgreSQL in repository integration tests.
- Avoid mocking simple internal functions unnecessarily.

---

# 4. What are Table-Driven Tests in Go?

### Interview Question
Why are table-driven tests commonly used in Go?

### Answer

Table-driven testing allows us to test multiple scenarios using a single test function.

Instead of writing a separate test for every input, we define test cases in a slice.

Example:

```go
func Add(a, b int) int {
    return a + b
}

func TestAdd(t *testing.T) {
    tests := []struct {
        name string
        a    int
        b    int
        want int
    }{
        {
            name: "positive numbers",
            a:    2,
            b:    3,
            want: 5,
        },
        {
            name: "negative numbers",
            a:    -2,
            b:    -3,
            want: -5,
        },
        {
            name: "zero",
            a:    0,
            b:    5,
            want: 5,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)

            if got != tt.want {
                t.Errorf("got %d, want %d", got, tt.want)
            }
        })
    }
}
```

### Benefits

- Less duplicated code.
- Easy to add edge cases.
- Better readability.
- Each test case has a meaningful name.
- Works particularly well with Go's testing conventions.

**Senior tip:** Include boundary conditions and failure cases, not just happy paths.

---

# 5. What is Test Coverage? Does 100% Coverage Mean Good Quality?

### Interview Question
What does code coverage measure?

### Answer

Code coverage measures how much of the source code is executed during testing.

In Go:

```bash
go test ./...
```

To generate coverage:

```bash
go test ./... -cover
```

To generate a detailed coverage profile:

```bash
go test ./... -coverprofile=coverage.out

go tool cover -html=coverage.out
```

Example:

```text
myapp/internal/order     coverage: 85.0%
myapp/internal/payment   coverage: 92.0%
```

### Does 100% coverage guarantee quality?

No.

Consider:

```go
func Divide(a, b int) int {
    return a / b
}
```

A test might execute this function successfully with:

```go
Divide(10, 2)
```

But it doesn't test division by zero.

The function can have 100% statement coverage and still contain serious bugs.

### What should we focus on?

- Business-critical paths.
- Error handling.
- Boundary conditions.
- Security-sensitive logic.
- Concurrency behavior.
- Failure scenarios.

**Senior-level answer:**

I use coverage as a signal to identify untested code, not as the only measure of test quality.

---

# 6. What is Benchmark Testing in Go?

### Interview Question
How do you measure the performance of Go code?

### Answer

Go provides a built-in benchmarking framework through the `testing` package.

Example:

```go
func BenchmarkCalculateTotal(b *testing.B) {
    for i := 0; i < b.N; i++ {
        CalculateTotal(100, 10)
    }
}
```

Run:

```bash
go test -bench=. -benchmem ./...
```

Example output:

```text
BenchmarkCalculateTotal-8
100000000    10.5 ns/op    0 B/op    0 allocs/op
```

Meaning:

| Metric | Meaning |
|---|---|
| ns/op | Time per operation |
| B/op | Bytes allocated per operation |
| allocs/op | Allocations per operation |

### Why is this important?

In production systems, unnecessary allocations can increase:
- Memory consumption.
- Garbage collection frequency.
- CPU usage.
- Latency.

### Senior-Level Follow-up

**How do you compare two implementations?**

I would:

1. Benchmark both implementations.
2. Use representative workloads.
3. Run multiple samples.
4. Compare using `benchstat`.
5. Profile CPU and memory if necessary.
6. Verify that the optimization doesn't reduce correctness or maintainability.

---

# 7. What is Contract Testing?

### Interview Question
What is contract testing in microservices?

### Answer

Contract testing verifies that two services agree on how they communicate.

Consider:

```text
Order Service
      |
      | HTTP Request
      v
Payment Service
```

The Order Service expects the Payment Service to accept:

```json
{
  "order_id": "123",
  "amount": 100
}
```

But the Payment Service changes its API to:

```json
{
  "id": "123",
  "total": 100
}
```

The Order Service may break.

Contract testing helps detect this incompatibility before deployment.

### Types

**Consumer-driven contract testing**

The consumer defines what it expects from the provider.

**Provider contract testing**

The provider verifies that it satisfies those expectations.

### Common tools

- Pact
- OpenAPI validation tools
- Protobuf compatibility checks

### Senior-Level Follow-up

**How do you prevent breaking changes between microservices?**

- Use backward-compatible API changes.
- Avoid removing fields immediately.
- Introduce new fields as optional when appropriate.
- Validate contracts in CI/CD.
- Use API versioning when necessary.
- Ensure old and new service versions can coexist during deployment.

---

# 8. What is Dependency Injection?

### Interview Question
What is Dependency Injection, and why is it useful?

### Answer

Dependency Injection (DI) means providing an object with its dependencies from outside instead of creating them internally.

Without DI:

```go
type UserService struct{}

func NewUserService() *UserService {
    return &UserService{}
}
```

Imagine the service creates its own database connection internally. This makes it harder to test and replace the database implementation.

With DI:

```go
type UserRepository interface {
    GetByID(ctx context.Context, id string) (*User, error)
}

type UserService struct {
    repo UserRepository
}

func NewUserService(repo UserRepository) *UserService {
    return &UserService{
        repo: repo,
    }
}
```

Now we can inject:

- PostgreSQL repository.
- Mock repository.
- In-memory repository.

### Benefits

- Loose coupling.
- Better testability.
- Easier maintenance.
- Easier replacement of implementations.

### Senior-Level Follow-up

**Do you need a DI framework in Go?**

Not necessarily.

Go often uses constructor injection and explicit dependency wiring.

For example:

```go
func main() {
    db := connectDatabase()

    userRepo := repository.NewUserRepository(db)
    userService := service.NewUserService(userRepo)
    userHandler := handler.NewUserHandler(userService)

    _ = userHandler
}
```

This is simple, explicit, and easy to understand.

---

# 9. Explain SOLID Principles

### Interview Question
What are SOLID principles?

### Answer

SOLID is a collection of five object-oriented design principles that help build maintainable and flexible software.

### S — Single Responsibility Principle

A component should have one primary responsibility and one reason to change.

Bad:

```go
type UserService struct {
    // Creates users
    // Sends emails
    // Generates reports
    // Handles database migrations
}
```

Better:

```text
UserService
EmailService
ReportService
MigrationRunner
```

### O — Open/Closed Principle

Software components should be open for extension but closed for modification.

Example:

```go
type Discount interface {
    Calculate(amount float64) float64
}

type RegularDiscount struct{}

func (d RegularDiscount) Calculate(amount float64) float64 {
    return amount * 0.05
}

type PremiumDiscount struct{}

func (d PremiumDiscount) Calculate(amount float64) float64 {
    return amount * 0.15
}
```

We can add new discount implementations without modifying existing ones.

### L — Liskov Substitution Principle

A subtype or implementation should be usable wherever its abstraction is expected without breaking correctness.

For example, every implementation of a repository interface should respect its documented behavior and error semantics.

### I — Interface Segregation Principle

Prefer small, focused interfaces instead of large interfaces with unrelated methods.

Bad:

```go
type Repository interface {
    Create()
    Update()
    Delete()
    Export()
    GenerateReport()
    SendEmail()
}
```

Better:

```go
type UserReader interface {
    GetByID(ctx context.Context, id string) (*User, error)
}

type UserWriter interface {
    Create(ctx context.Context, user *User) error
}
```

### D — Dependency Inversion Principle

High-level business logic should depend on abstractions rather than concrete infrastructure implementations.

Example:

```text
UserService
    |
    v
UserRepository Interface
    |
    +---- PostgreSQL Repository
    |
    +---- In-memory Repository
```

### Senior-Level Follow-up

**Should we always apply SOLID?**

No.

These principles are guidelines, not rules that require creating interfaces and abstractions everywhere.

In Go, small interfaces should generally be defined where they are consumed. Avoid unnecessary abstraction.

---

# 10. What is Clean Code?

### Interview Question
What makes code clean and maintainable?

### Answer

Clean code is code that is easy to understand, test, modify, and maintain.

Important practices include:

1. Meaningful naming.
2. Small, focused functions.
3. Clear error handling.
4. Avoiding unnecessary complexity.
5. Avoiding duplicated logic.
6. Keeping responsibilities separate.
7. Following consistent formatting.
8. Writing tests for important behavior.

Example:

Bad:

```go
func Process(u *User) error {
    if u != nil {
        if u.Age > 18 {
            if u.Active {
                // process
            }
        }
    }

    return nil
}
```

Better:

```go
func ProcessUser(user *User) error {
    if user == nil {
        return errors.New("user is required")
    }

    if user.Age <= 18 {
        return errors.New("user must be older than 18")
    }

    if !user.Active {
        return errors.New("user is inactive")
    }

    return process(user)
}
```

The second implementation uses guard clauses to reduce nested conditions.

### Senior-Level Follow-up

**How do you balance clean code with performance?**

Start with readable code.

Measure performance using benchmarks and profiling.

Optimize actual bottlenecks rather than prematurely introducing complex implementations.

---

# 11. How Do You Conduct a Good Code Review?

### Interview Question
What do you look for during code reviews?

### Answer

A code review is not just about finding syntax errors. It helps maintain software quality and share knowledge across the team.

I usually review these areas:

| Area | What I check |
|---|---|
| Correctness | Does the code solve the requirement? |
| Design | Is the architecture appropriate? |
| Readability | Is it easy to understand? |
| Security | Are inputs validated and permissions enforced? |
| Performance | Are there unnecessary queries or allocations? |
| Concurrency | Are there race conditions or deadlocks? |
| Error handling | Are errors handled correctly? |
| Testing | Are important scenarios covered? |
| Maintainability | Will this be easy to change later? |

### Senior-Level Follow-up

**What if you disagree with another engineer during a review?**

I focus on technical reasoning rather than personal opinions.

I explain:
- The potential problem.
- Why it matters.
- An alternative solution.
- Any relevant trade-offs.

For significant architectural disagreements, we can discuss the options with the team and document the decision.

---

# 12. What are Good Error Handling Strategies in Go?

### Interview Question
How do you handle errors in Go applications?

### Answer

Go uses explicit error handling through returned `error` values.

Example:

```go
user, err := repo.GetByID(ctx, userID)
if err != nil {
    return fmt.Errorf("get user: %w", err)
}
```

### Important practices

**1. Wrap errors with context**

```go
return fmt.Errorf("create order: %w", err)
```

**2. Use sentinel errors when appropriate**

```go
var ErrUserNotFound = errors.New("user not found")
```

**3. Check errors using errors.Is**

```go
if errors.Is(err, ErrUserNotFound) {
    return nil
}
```

**4. Check error types using errors.As**

```go
var validationErr *ValidationError

if errors.As(err, &validationErr) {
    // Handle validation error
}
```

**5. Don't ignore errors**

Avoid:

```go
result, _ := calculate()
```

unless ignoring the error is intentional and safe.

### Senior-Level Follow-up

**Should every layer return the same error to the client?**

No.

We should distinguish internal errors from public API errors.

Example:

```text
Database error:
duplicate key value violates unique constraint
```

The client should receive a safe, meaningful response:

```json
{
  "code": "EMAIL_ALREADY_EXISTS",
  "message": "Email address already exists"
}
```

Don't expose internal database errors, stack traces, or sensitive implementation details.

---

# 13. How Do You Test Concurrent Go Applications?

### Interview Question
How do you test concurrency-related code in Go?

### Answer

Concurrency introduces challenges such as:
- Race conditions.
- Deadlocks.
- Goroutine leaks.
- Incorrect synchronization.
- Unexpected ordering.

Go provides a race detector:

```bash
go test -race ./...
```

Example:

```go
func TestConcurrentCounter(t *testing.T) {
    var counter int64

    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()
            atomic.AddInt64(&counter, 1)
        }()
    }

    wg.Wait()

    if counter != 100 {
        t.Fatalf("expected 100, got %d", counter)
    }
}
```

### What does the race detector do?

It detects unsynchronized concurrent memory accesses when those execution paths are exercised during testing.

Important: Passing `go test -race` does not prove that the application is free of all concurrency bugs.

### How do you test goroutine leaks?

You can:
- Use bounded test execution with contexts.
- Ensure goroutines have shutdown paths.
- Check that worker pools stop correctly.
- Use tools such as `go.uber.org/goleak`.

### Senior-Level Follow-up

**How do you test a worker pool?**

Test:
1. All submitted jobs are processed.
2. Worker count stays within the configured limit.
3. Errors are handled correctly.
4. Cancellation stops processing.
5. Shutdown waits for workers.
6. No goroutines remain unexpectedly.

---

# 14. How Do You Test Microservices?

### Interview Question
How do you approach testing a microservices architecture?

### Answer

I use multiple testing layers.

Consider:

```text
API Gateway
    |
    v
Order Service
    |
    +------> Payment Service
    |
    +------> Inventory Service
    |
    +------> PostgreSQL
```

My testing strategy:

**Unit tests**
- Test individual business rules.
- Test order validation.
- Test price calculation.

**Integration tests**
- Test PostgreSQL repositories.
- Test Redis integration.
- Test Kafka producers and consumers.

**Contract tests**
- Verify communication between Order and Payment services.
- Verify API compatibility.

**E2E tests**
- Test complete order creation and payment workflows.

**Failure scenario tests**
- Payment service unavailable.
- Kafka unavailable.
- Database connection lost.
- Duplicate event received.
- Timeout while calling another service.

### Senior-Level Follow-up

**How do you test a distributed transaction?**

I would test the Saga workflow and its failure paths.

Example:

```text
Create Order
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

If payment fails after inventory reservation, the test should verify that the compensation action releases the inventory reservation.

Also test duplicate events and retry behavior.

---

# 15. What are CI/CD Quality Gates?

### Interview Question
What quality checks should run before deploying an application?

### Answer

CI/CD quality gates prevent code that violates agreed quality standards from reaching production.

For a Go application, a pipeline could look like:

```text
Developer Push
      |
      v
Formatting
      |
      v
Static Analysis
      |
      v
Unit Tests
      |
      v
Race Detector
      |
      v
Integration Tests
      |
      v
Security Scanning
      |
      v
Build Docker Image
      |
      v
Deploy to Staging
      |
      v
E2E / Smoke Tests
      |
      v
Production Deployment
```

### Useful Go commands

Format:

```bash
gofmt -w .
```

Static analysis:

```bash
go vet ./...
```

Tests:

```bash
go test ./...
```

Race detector:

```bash
go test -race ./...
```

Build:

```bash
go build ./...
```

You can also use:
- golangci-lint
- govulncheck
- Container vulnerability scanners
- Dependency scanning
- Secret scanning

### Senior-Level Follow-up

**Should every pipeline run integration tests?**

For important services, yes, but the execution strategy depends on the cost and duration.

You can split tests into:
- Fast checks on every commit.
- Integration tests on pull requests.
- More expensive E2E and load tests before release or on scheduled runs.

---

# 16. How Do You Debug a Production Issue?

### Interview Question
A service suddenly starts returning HTTP 500 errors. How do you investigate?

### Answer

I follow a structured incident investigation process.

### Step 1: Understand the impact

Check:
- When did the issue start?
- Which endpoints are affected?
- Is it affecting all customers or specific tenants?
- What percentage of requests are failing?

### Step 2: Check observability

Look at:

| Signal | What to investigate |
|---|---|
| Logs | Error messages and stack context |
| Metrics | Error rate, latency, CPU, memory |
| Traces | Which dependency is slow or failing |
| Database | Slow queries, connection pool saturation |
| Redis | Latency, connection errors |
| Kafka | Consumer lag, processing failures |

### Step 3: Identify recent changes

Check:
- Recent deployments.
- Configuration changes.
- Database migrations.
- Infrastructure changes.
- Dependency updates.

### Step 4: Mitigate the issue

Depending on the cause:

- Roll back the deployment.
- Disable a problematic feature.
- Increase capacity if appropriate.
- Apply a temporary configuration change.
- Route traffic away from an unhealthy instance.

### Step 5: Find the root cause

Don't stop after the service becomes healthy.

Identify why the problem happened and why existing safeguards didn't prevent or detect it earlier.

### Step 6: Postmortem

Document:
- Timeline.
- Impact.
- Root cause.
- Resolution.
- Preventive actions.

### Senior-Level Follow-up

**What if you don't know the root cause yet?**

Prioritize restoring service and reducing customer impact.

You don't need a complete root-cause analysis before taking a safe mitigation action.

---

# 17. What is the difference between Functional and Non-Functional Testing?

### Interview Question
What is the difference between functional and non-functional testing?

### Answer

**Functional testing** verifies what the application does.

Examples:
- User can register.
- Customer can create an order.
- Payment is processed correctly.
- User cannot access another tenant's data.

**Non-functional testing** verifies how well the application performs.

Examples:

| Type | What it validates |
|---|---|
| Load testing | Behavior under expected load |
| Stress testing | Behavior beyond expected capacity |
| Spike testing | Behavior during sudden traffic increases |
| Soak testing | Stability over extended periods |
| Security testing | Resistance to security vulnerabilities |
| Reliability testing | Ability to continue operating correctly |

### Practical Example

Suppose our auction platform supports 2,000 assets per auction.

Functional testing verifies that an auction with 2,000 assets can be processed correctly.

Performance testing verifies:
- Processing duration.
- CPU and memory consumption.
- Queue latency.
- Database connections.
- Failure rate.
- System behavior with multiple concurrent submissions.

Both types are necessary.

---

# 18. What is the difference between a Regression Test and a Smoke Test?

### Interview Question
Explain regression testing and smoke testing.

### Answer

**Smoke testing** verifies that the main application functionality works after a new deployment.

Example:

```text
Application starts
     |
     v
Health endpoint works
     |
     v
Database connection works
     |
     v
Authentication works
     |
     v
Critical API works
```

It helps detect major deployment problems quickly.

**Regression testing** verifies that new changes haven't broken existing functionality.

Example:

We add a new discount feature to the order service.

Regression tests verify that:
- Existing order creation still works.
- Existing payment behavior still works.
- Existing pricing rules remain correct.
- Existing API contracts remain compatible.

### Senior-Level Follow-up

**Can smoke testing replace regression testing?**

No.

Smoke testing checks basic application health. Regression testing provides broader confidence that existing behavior remains correct.

---

# Real-World Senior Engineer Scenario

## Scenario: Your Order Service Has Started Failing After a New Deployment

You deployed a new version of your Go order service.

After deployment:
- 15% of requests return HTTP 500.
- Database CPU is normal.
- Redis is healthy.
- Logs show PostgreSQL timeout errors.
- The issue only happens under high traffic.

### Question 1: What would you investigate?

I would investigate:

1. Database connection pool configuration.
2. Connection acquisition latency.
3. Long-running transactions.
4. Query execution time.
5. Whether the new deployment increased query volume.
6. Whether a new query introduced an N+1 problem.
7. Whether connections are being held while waiting for external services.

### Question 2: How would you mitigate the issue?

Depending on the findings:

- Roll back if the deployment introduced the issue.
- Reduce traffic or concurrency if necessary.
- Fix inefficient queries.
- Adjust connection pool settings if the pool is undersized.
- Introduce backpressure to protect PostgreSQL.

Increasing `MaxOpenConns` blindly is dangerous because PostgreSQL has finite connection capacity.

### Question 3: How would you prevent this in the future?

- Add integration tests for repository behavior.
- Add load tests before deployment.
- Monitor connection pool utilization and wait time.
- Add query performance monitoring.
- Add deployment health checks.
- Introduce performance regression checks for critical paths.

---

# Part 12 — Quick Assessment

Try answering these without looking at the explanations.

1. What is the difference between unit and integration testing?
2. Explain RED, GREEN, and REFACTOR in TDD.
3. What is the difference between a mock and a stub?
4. Why is 100% test coverage not enough?
5. How do you benchmark Go code?
6. What problem does contract testing solve in microservices?
7. Explain Dependency Injection with a Go example.
8. What are the five SOLID principles?
9. How do you test concurrent Go code?
10. What does `go test -race` detect?
11. How do you test a Saga workflow?
12. What quality gates would you add to a Go CI/CD pipeline?
13. How do you investigate a production latency spike?
14. What is the difference between smoke and regression testing?

---

**Next:** [Part 13 — Application Security & Secure Backend Development](part-13-application-security.md)
