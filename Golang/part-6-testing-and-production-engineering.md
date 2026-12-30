# PART 6 — Go Testing & Production Engineering

**Senior Golang Interview Preparation — 25 Questions & Answers**

For a senior backend engineer, testing isn't just about writing unit tests.

Interviewers want to know how you ensure that applications are reliable, performant, observable, and maintainable in production.

This part covers testing strategies, mocking, integration testing, benchmarking, profiling, and production troubleshooting.

# Section A — Go Testing Fundamentals

## 1. How does testing work in Go?

**Answer as a candidate:**

Go provides a built-in testing package called `testing`.

Test files must end with `_test.go`, and test functions start with `Test`.

Example:

```go
// calculator.go
func Add(a, b int) int {
    return a + b
}
```

Test:

```go
// calculator_test.go
func TestAdd(t *testing.T) {
    result := Add(2, 3)

    if result != 5 {
        t.Errorf("expected 5, got %d", result)
    }
}
```

Run tests:

```bash
go test ./...
```

The Go testing package supports:

- Unit tests.
- Benchmarks.
- Fuzz tests.
- Example tests.

**Senior follow-up: What's the difference between `t.Error()` and `t.Fatal()`?**

- `t.Error()` reports a failure but continues executing the test.
- `t.Fatal()` reports a failure and stops the current test function by calling `FailNow()`.

---

## 2. What are table-driven tests?

**Answer as a candidate:**

Table-driven testing is a common Go testing pattern where we define multiple test cases in a slice and execute them using a loop.

It reduces duplication and makes tests easier to maintain.

Example:

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {
            name:     "positive numbers",
            a:        2,
            b:        3,
            expected: 5,
        },
        {
            name:     "negative numbers",
            a:        -2,
            b:        -3,
            expected: -5,
        },
        {
            name:     "zero",
            a:        0,
            b:        5,
            expected: 5,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)

            if result != tt.expected {
                t.Errorf("expected %d, got %d",
                    tt.expected, result)
            }
        })
    }
}
```

**Senior follow-up: Why use `t.Run()`?**

It creates subtests with individual names, making it easier to identify failures and run specific test cases.

---

## 3. What is the difference between unit testing and integration testing?

**Answer as a candidate:**

Unit testing verifies a small, isolated piece of functionality, usually without relying on external systems.

Integration testing verifies that multiple components work together correctly.

Example:

| Unit Testing | Integration Testing |
|---|---|
| Tests business logic | Tests component interactions |
| Usually fast | Usually slower |
| External dependencies mocked or avoided | Real dependencies often used |
| Easy to isolate failures | Validates integration behavior |

For example, in a user service:

- Unit test: Verify email validation.
- Integration test: Verify user creation against PostgreSQL.

**Senior follow-up: Should we mock the database in every test?**

No.

Mocking is useful for isolating business logic, but it doesn't verify actual SQL queries, constraints, transactions, or database behavior.

I use both unit and integration tests.

---

## 4. What is the difference between mocks, stubs, and fakes?

**Answer as a candidate:**

They are different techniques for replacing dependencies during testing.

- **Stub:** Returns predefined responses.
- **Mock:** Verifies expected interactions and behavior.
- **Fake:** Provides a simplified working implementation.

Example:

Imagine a service depends on a user repository.

```go
type UserRepository interface {
    GetByID(ctx context.Context, id string) (*User, error)
}
```

A fake implementation:

```go
type FakeUserRepository struct {
    Users map[string]*User
}

func (r *FakeUserRepository) GetByID(
    ctx context.Context,
    id string,
) (*User, error) {
    return r.Users[id], nil
}
```

**Senior follow-up: Which approach do you prefer?**

I generally prefer simple fakes or stubs when testing business behavior.

I use interaction-based mocks when verifying specific interactions is important, such as ensuring a dependency is called with particular arguments.

---

## 5. How do you test an HTTP handler in Go?

**Answer as a candidate:**

Go provides `httptest` for testing HTTP handlers without starting a real HTTP server.

Example:

```go
func HelloHandler(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    _, _ = w.Write([]byte("Hello"))
}
```

Test:

```go
func TestHelloHandler(t *testing.T) {
    req := httptest.NewRequest(
        http.MethodGet,
        "/hello",
        nil,
    )

    rec := httptest.NewRecorder()

    HelloHandler(rec, req)

    if rec.Code != http.StatusOK {
        t.Fatalf(
            "expected status 200, got %d",
            rec.Code,
        )
    }

    if rec.Body.String() != "Hello" {
        t.Fatalf(
            "unexpected body: %s",
            rec.Body.String(),
        )
    }
}
```

**Senior follow-up: What's the difference between `httptest.NewRecorder()` and `httptest.NewServer()`?**

- `NewRecorder()` tests a handler directly without starting a server.
- `NewServer()` starts an actual HTTP test server, allowing testing through an HTTP client.

---

# Section B — Mocking & Integration Testing

## 6. How do you mock dependencies in Go?

**Answer as a candidate:**

Go's implicit interfaces make dependency mocking straightforward.

I define an interface around the dependency consumed by my business logic, then provide a mock implementation in tests.

Example:

```go
type PaymentRepository interface {
    Save(ctx context.Context, payment *Payment) error
}
```

Production implementation:

```go
type PostgresPaymentRepository struct {
    db *sql.DB
}
```

Test implementation:

```go
type MockPaymentRepository struct {
    SaveFunc func(
        ctx context.Context,
        payment *Payment,
    ) error
}

func (m *MockPaymentRepository) Save(
    ctx context.Context,
    payment *Payment,
) error {
    return m.SaveFunc(ctx, payment)
}
```

This allows me to simulate successful and failed database operations.

**Senior follow-up: Why define interfaces at the consumer side?**

Because the consumer knows which operations it actually needs.

This reduces coupling and avoids exposing unnecessary repository functionality.

---

## 7. What are Testify and GoMock?

**Answer as a candidate:**

They are popular Go testing libraries.

**Testify** provides:

- Assertions.
- Mocking.
- Test suites.

**GoMock** provides generated mock implementations from Go interfaces.

Example using Testify:

```go
require.NoError(t, err)
assert.Equal(t, expected, actual)
```

Example using GoMock:

```go
mockRepo.EXPECT().
    GetByID(gomock.Any(), "123").
    Return(user, nil)
```

**Senior follow-up: Would you always use mocking frameworks?**

No.

For simple interfaces, handwritten fakes can be easier to understand and maintain.

Mocking frameworks become useful when interfaces are large or interaction expectations are complex.

---

## 8. How do you test database operations?

**Answer as a candidate:**

I use integration tests against a real database instance, preferably PostgreSQL when that's the production database.

The tests should validate:

- SQL queries.
- Constraints.
- Transactions.
- Index-related behavior where relevant.
- Migrations.
- Error handling.
- Concurrent database access.

I can use Testcontainers to start a disposable PostgreSQL instance during tests.

Example:

```go
container, err := postgres.Run(
    ctx,
    "postgres:16",
)
if err != nil {
    t.Fatal(err)
}

t.Cleanup(func() {
    _ = container.Terminate(ctx)
})
```

The actual connection string and migration setup would be handled after starting the container.

**Senior follow-up: Why not use SQLite for all database tests?**

Because SQLite behaves differently from PostgreSQL in areas such as SQL syntax, data types, locking, transactions, and concurrency.

Testing against the actual production database engine gives stronger confidence.

---

## 9. What are Testcontainers?

**Answer as a candidate:**

Testcontainers is a testing library that allows us to start real dependencies inside containers during automated tests.

For example:

- PostgreSQL.
- Redis.
- Kafka.
- RabbitMQ.
- MongoDB.

This allows integration tests to use real infrastructure rather than mocks.

**Senior follow-up: What are the disadvantages?**

- Tests take longer.
- Docker or another supported container runtime is required.
- More resource consumption.
- Container startup and cleanup need to be managed.

I usually run focused unit tests frequently and integration tests in CI or dedicated test stages.

---

## 10. How do you test transactions and rollback behavior?

**Answer as a candidate:**

I use integration tests with a real database.

For example, if an operation inserts an order and order items inside a transaction, I test both success and failure scenarios.

Expected behavior:

```text
BEGIN TRANSACTION

Insert Order
Insert Order Items

If all operations succeed:
    COMMIT

If an operation fails:
    ROLLBACK
```

I verify that a failed transaction doesn't leave partially persisted data.

**Senior follow-up: Is calling `Rollback()` after a successful `Commit()` an error?**

Yes, it generally returns `sql.ErrTxDone`. A common pattern is to defer rollback immediately after beginning a transaction, then commit on success. The deferred rollback is harmless after a successful commit, provided its error is handled or intentionally ignored.

---

# Section C — Benchmarking & Fuzz Testing

## 11. What is benchmarking in Go?

**Answer as a candidate:**

Benchmarking measures the performance of code, typically execution time and allocations.

Go provides benchmarking through the `testing` package.

Example:

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(10, 20)
    }
}
```

Run:

```bash
go test -bench=. ./...
```

For allocation information:

```bash
go test -bench=. -benchmem ./...
```

Typical output includes:

```text
BenchmarkAdd-8    100000000    10 ns/op    0 B/op    0 allocs/op
```

**Senior follow-up: What does `b.N` represent?**

It's the number of iterations selected by the benchmarking framework to obtain a meaningful measurement.

---

## 12. How do you benchmark concurrent code?

**Answer as a candidate:**

Go provides `b.RunParallel()` for benchmarking concurrent operations.

Example:

```go
func BenchmarkConcurrentCounter(b *testing.B) {
    var counter atomic.Int64

    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            counter.Add(1)
        }
    })
}
```

Run:

```bash
go test -bench=. -benchmem
```

I also test with different CPU configurations:

```bash
go test -bench=. -cpu=1,2,4,8
```

This helps identify scaling behavior and contention.

**Senior follow-up: Does a concurrent benchmark always represent production behavior?**

No.

The benchmark must reflect realistic workloads, data sizes, contention, and concurrency patterns.

---

## 13. What is fuzz testing in Go?

**Answer as a candidate:**

Fuzz testing automatically generates inputs to discover unexpected behavior, crashes, and edge cases.

Go supports native fuzz testing starting with Go 1.18.

Example:

```go
func FuzzReverse(f *testing.F) {
    f.Add("hello")

    f.Fuzz(func(t *testing.T, input string) {
        if !utf8.ValidString(input) {
            t.Skip()
        }

        reversed := Reverse(input)

        reversedTwice := Reverse(reversed)

        if reversedTwice != input {
            t.Errorf("reverse twice failed")
        }
    })
}
```

The `utf8.ValidString` check matters because the fuzzer also generates invalid UTF-8. A `Reverse` that works on runes replaces invalid bytes with `U+FFFD`, so reversing twice would not return the original input.

Run:

```bash
go test -fuzz=FuzzReverse
```

**Senior follow-up: Where is fuzz testing useful?**

- Parsers.
- Input validation.
- Serialization.
- Complex string processing.
- Protocol implementations.
- Security-sensitive input handling.

---

## 14. What is code coverage?

**Answer as a candidate:**

Code coverage measures how much code is executed by tests.

Go provides built-in coverage tools.

```bash
go test -cover ./...
```

Generate a coverage profile:

```bash
go test -coverprofile=coverage.out ./...
```

View it:

```bash
go tool cover -html=coverage.out
```

**Senior follow-up: Does 100% code coverage mean the application is fully tested?**

No.

Coverage tells us which code was executed, not whether all expected behaviors were verified.

A test can execute a line without checking the correctness of its result.

I prioritize meaningful assertions, edge cases, and failure scenarios over chasing a coverage percentage.

---

# Section D — Profiling & Performance Investigation

## 15. What is pprof in Go?

**Answer as a candidate:**

pprof is Go's profiling infrastructure for analyzing application performance.

It helps identify CPU hotspots, memory allocations, blocking, mutex contention, and goroutine behavior.

Common profiles include:

| Profile | Purpose |
|---|---|
| CPU | Identify expensive CPU operations |
| Heap | Analyze allocated and retained memory |
| Allocations | Analyze cumulative allocations |
| Goroutine | Inspect goroutine stacks |
| Block | Identify blocking operations |
| Mutex | Identify lock contention |

For an HTTP service, we can expose profiling endpoints through `net/http/pprof`.

```go
import _ "net/http/pprof"
```

For production, I would expose these endpoints only through a secured, restricted management interface rather than publicly.

**Senior follow-up: What's the difference between heap and allocs profiles?**

- Heap focuses on memory currently allocated and retained.
- Allocs focuses on cumulative allocation activity.

They answer different performance questions.

---

## 16. How do you investigate high CPU usage?

**Answer as a candidate:**

I start by checking CPU utilization and identifying whether the problem is application CPU consumption or another system-level issue.

Then I collect a CPU profile.

```bash
go tool pprof http://localhost:6060/debug/pprof/profile
```

Inside pprof:

```text
top
```

To inspect the call graph:

```text
web
```

I look for:

- Expensive loops.
- JSON serialization.
- Regular expressions.
- Excessive allocations and GC work.
- Lock contention.
- Inefficient algorithms.
- Excessive logging.

After identifying the hotspot, I optimize and benchmark again.

**Senior follow-up: What is the difference between `flat` and `cum` in pprof?**

- `flat`: CPU time spent directly inside a function.
- `cum`: CPU time spent in that function and its descendants.

---

## 17. How do you investigate memory leaks?

_See also: [Part 2, Q14](part-2-memory-management-and-internals.md#14-how-would-you-investigate-high-memory-usage-in-a-go-application)_

**Answer as a candidate:**

I start by monitoring memory metrics over time.

Then I capture heap profiles and compare them to identify objects that are accumulating or remaining retained.

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
```

I investigate:

- Unbounded maps and caches.
- Goroutine leaks.
- Large retained slices.
- Unreleased resources.
- Unexpected object references.
- Excessive allocations.

I also compare heap profiles before and after GC when appropriate to distinguish allocation pressure from retained memory.

**Senior follow-up: What if heap usage is stable but RSS keeps increasing?**

I would investigate memory outside the currently allocated Go heap, runtime memory retention, fragmentation, stacks, cgo allocations, and other process-level memory consumers.

I would compare runtime metrics with operating-system metrics rather than assuming every RSS increase is a Go heap leak.

---

## 18. How do you investigate goroutine leaks?

_See also: [Part 2, Q9](part-2-memory-management-and-internals.md#9-what-is-the-difference-between-memory-leak-and-goroutine-leak), [Part 3, Q24](part-3-concurrency.md#24-how-do-you-avoid-goroutine-leaks)_

**Answer as a candidate:**

I monitor goroutine count over time and inspect goroutine profiles.

```bash
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

I look for goroutines repeatedly blocked at the same locations.

Common causes:

- Blocked channel sends.
- Blocked channel receives.
- Missing cancellation.
- Workers waiting forever.
- HTTP requests without appropriate timeouts.
- Incorrect shutdown logic.

I also use execution tracing when necessary.

**Senior follow-up: What is the difference between a goroutine profile and a CPU profile?**

A goroutine profile shows goroutine stacks and their states.

A CPU profile shows where CPU execution time is being spent.

---

## 19. What is the difference between CPU profiling and execution tracing?

**Answer as a candidate:**

CPU profiling identifies where an application spends CPU time.

Execution tracing provides a more detailed view of runtime behavior over time.

It can help investigate:

- Goroutine scheduling.
- Blocking operations.
- Network waits.
- Garbage collection.
- Processor utilization.
- Scheduling delays.

Example:

```bash
go test -trace=trace.out ./...
```

Then:

```bash
go tool trace trace.out
```

**Senior follow-up: When would you use execution tracing instead of CPU profiling?**

When the issue involves scheduling, blocking, latency, or concurrency behavior rather than simply expensive CPU functions.

---

# Section E — Production Engineering

## 20. How do you implement graceful shutdown in Go?

**Answer as a candidate:**

Graceful shutdown means stopping the application from accepting new work while allowing ongoing requests or operations to finish within a defined time.

I typically use:

- OS signal handling.
- `context.WithTimeout`.
- `http.Server.Shutdown`.
- Controlled background worker termination.
- Proper dependency cleanup.

Example:

```go
func main() {
    server := &http.Server{
        Addr:    ":8080",
        Handler: router,
    }

    go func() {
        if err := server.ListenAndServe(); err != nil &&
            !errors.Is(err, http.ErrServerClosed) {
            log.Fatal(err)
        }
    }()

    ctx, stop := signal.NotifyContext(
        context.Background(),
        os.Interrupt,
        syscall.SIGTERM,
    )
    defer stop()

    <-ctx.Done()

    shutdownCtx, cancel := context.WithTimeout(
        context.Background(),
        10*time.Second,
    )
    defer cancel()

    if err := server.Shutdown(shutdownCtx); err != nil {
        log.Printf("shutdown error: %v", err)
    }
}
```

In a production application, I would also coordinate background workers, stop accepting new jobs, drain existing work, and close database and broker connections after dependent components have stopped.

**Senior follow-up: What's the difference between `Shutdown()` and `Close()`?**

- `Shutdown()` gracefully shuts down the server, waiting for active connections to become idle until its context expires.
- `Close()` immediately closes active connections.

---

## 21. How do you implement structured logging in Go?

**Answer as a candidate:**

Structured logging stores log information as key-value pairs instead of unstructured text.

Go provides `log/slog` in its standard library.

Example:

```go
logger := slog.New(
    slog.NewJSONHandler(os.Stdout, nil),
)

logger.Info(
    "user created",
    "user_id", "123",
    "operation", "create_user",
)
```

Output:

```json
{
  "time": "2026-12-30T20:00:00Z",
  "level": "INFO",
  "msg": "user created",
  "user_id": "123",
  "operation": "create_user"
}
```

Structured logging makes logs easier to search, filter, and analyze.

**Senior follow-up: What information should you include in backend logs?**

Depending on the operation:

- Request ID.
- Trace ID.
- User or tenant identifier, where appropriate.
- Operation name.
- Error details.
- Duration.
- Relevant business identifiers.

I avoid logging passwords, tokens, secrets, and sensitive personal information.

---

## 22. How do you implement observability in a Go microservice?

**Answer as a candidate:**

I use three main observability pillars:

1. Metrics.
2. Logs.
3. Distributed traces.

### Metrics

Using Prometheus:

- Request count.
- Request duration.
- Error rate.
- CPU and memory.
- Database connection pool.
- Queue depth.
- Worker processing duration.

### Logs

Using structured logging with `slog`.

### Tracing

Using OpenTelemetry to trace requests across services.

Example:

```text
API Gateway
    |
    v
Auth Service
    |
    v
Order Service
    |
    v
Payment Service
    |
    v
PostgreSQL
```

A distributed trace helps identify which service or operation contributes most to the overall request latency.

**Senior follow-up: What's the difference between metrics and traces?**

Metrics provide aggregated numerical measurements over time.

Traces show the execution path of individual requests across services and operations.

---

## 23. How do you handle configuration and secrets in Go applications?

**Answer as a candidate:**

I separate application configuration from application code.

Configuration can come from:

- Environment variables.
- Configuration files.
- Configuration management systems.

Secrets should be managed separately using a secret manager or a secure deployment mechanism.

Examples include:

- Database credentials.
- API keys.
- JWT signing secrets.
- External service credentials.

I avoid committing secrets to Git repositories or embedding them in Docker images.

**Senior follow-up: Why are environment variables commonly used in containers?**

They provide a straightforward way to inject environment-specific configuration without rebuilding the application image.

However, environment variables aren't automatically a secure secret-management solution. Access controls and secret-management practices are still necessary.

---

## 24. How do you handle dependency failures in production?

**Answer as a candidate:**

I design services to handle transient and permanent failures differently.

Common techniques include:

1. Timeouts.
2. Bounded retries.
3. Exponential backoff.
4. Jitter.
5. Circuit breakers.
6. Bulkheads.
7. Fallbacks where appropriate.

For example, if a downstream service temporarily becomes unavailable, we can retry certain operations with exponential backoff.

However, retries must be carefully designed to avoid amplifying traffic during an outage.

I also consider idempotency when retrying operations that modify data.

**Senior follow-up: Why can retries make an outage worse?**

Because multiple clients may retry simultaneously, creating additional load on an already unhealthy dependency.

This is called a retry storm.

Using bounded retries, exponential backoff, jitter, and circuit breakers helps reduce this risk.

---

## 25. How do you ensure a Go application is production-ready?

**Answer as a candidate:**

I consider production readiness across several dimensions.

| Area | What I check |
|---|---|
| Code quality | Clean architecture, error handling, maintainability |
| Testing | Unit, integration, concurrency, regression |
| Performance | Benchmarks, profiling, resource usage |
| Reliability | Timeouts, retries, cancellation |
| Security | Authentication, authorization, secrets |
| Observability | Metrics, logs, tracing |
| Database | Connection pools, indexes, migrations |
| Concurrency | Race detection, bounded workers |
| Deployment | Docker, CI/CD, health checks |
| Operations | Graceful shutdown, alerting, recovery |

I also make sure the service has appropriate readiness and liveness probes, resource limits, and operational documentation.

Ultimately, production readiness means the service can be deployed, monitored, debugged, scaled, and recovered reliably.

---

# PART 6 — Quick Revision

| Topic | Important concept |
|---|---|
| Unit Testing | Test isolated behavior |
| Integration Testing | Test component interactions |
| Table-Driven Testing | Multiple cases using a common structure |
| Mocks | Verify interactions |
| Stubs | Predefined responses |
| Fakes | Simplified working implementations |
| Testify | Assertions and mocks |
| GoMock | Generated mocks |
| Testcontainers | Real dependencies in containers |
| Transactions | Commit and rollback |
| Benchmarking | Measure performance |
| `RunParallel` | Concurrent benchmarks |
| Fuzzing | Discover unexpected inputs |
| Coverage | Measure executed code |
| pprof | CPU and memory profiling |
| Execution Trace | Runtime scheduling analysis |
| Goroutine Profile | Investigate goroutine behavior |
| Graceful Shutdown | Stop accepting work and drain |
| slog | Structured logging |
| OpenTelemetry | Distributed tracing and telemetry |
| Prometheus | Metrics |
| Circuit Breaker | Prevent cascading failures |

---

# Practical Exercises

Implement these three exercises to connect the theory with real backend engineering.

### Exercise 1 — Test a Complete CRUD Service

Build a small Go service with:

- Gin HTTP handlers.
- PostgreSQL repository.
- Service layer.
- Repository interface.
- Unit tests using fakes.
- Integration tests using Testcontainers.
- Table-driven tests.

### Exercise 2 — Performance Investigation

Build an API that processes large JSON payloads.

Then:

1. Benchmark it.
2. Measure allocations.
3. Generate a CPU profile.
4. Generate a heap profile.
5. Identify bottlenecks.
6. Optimize the implementation.
7. Compare before and after.

### Exercise 3 — Production-Ready Worker Service

Build a background worker service with:

- Bounded worker pool.
- Graceful shutdown.
- Context cancellation.
- Retry with exponential backoff.
- Structured logging.
- Prometheus metrics.
- Integration tests.

---

**Next:** [Part 7 — Backend Architecture & Microservices](part-7-backend-architecture-and-microservices.md)
