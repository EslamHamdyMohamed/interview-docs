# PART 18 — Production Engineering & Troubleshooting
### Senior Go Backend Engineer Interview Preparation

This section focuses on a critical senior-engineer skill: **diagnosing production problems systematically, identifying root causes, and restoring system health without introducing additional failures.**

In interviews, knowing what a high CPU or memory problem means isn't enough. You need to explain:
1. How you detect the problem.
2. How you investigate it.
3. How you identify the root cause.
4. How you mitigate it.
5. How you prevent it from happening again.

---

# 1. High CPU Usage

### Q1. Your Go service suddenly starts consuming 95% CPU. How do you investigate?

**Answer:**

I follow a systematic approach.

**Step 1 — Confirm the problem**

Check:
- CPU usage at container and host levels.
- Request rate (RPS).
- API latency.
- Error rate.
- Number of goroutines.
- Recent deployments or configuration changes.

**Step 2 — Identify where CPU is being consumed**

For Go, I use CPU profiling with `pprof`.

Enable profiling:

```go
import (
    _ "net/http/pprof"
    "net/http"
)

func main() {
    go func() {
        http.ListenAndServe("localhost:6060", nil)
    }()

    // Start application
}
```

Collect a CPU profile:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/profile?seconds=30
```

Inside the pprof interactive terminal:

```bash
top
top20
list functionName
web
```

**Step 3 — Investigate expensive operations**

Common causes:

- Infinite loops.
- Excessive JSON serialization.
- Expensive regular expressions.
- Inefficient algorithms.
- Excessive garbage collection.
- CPU-intensive encryption.
- Too many concurrent requests.
- Busy waiting.

**Step 4 — Fix the root cause**

Examples:
- Replace inefficient algorithms.
- Cache expensive computations.
- Reduce unnecessary allocations.
- Optimize database query processing.
- Introduce appropriate concurrency limits.

### Senior-level follow-up

**Q: What if CPU usage is low, but your API is still slow?**

CPU isn't the only factor affecting latency.

The service might be waiting for:
- Database queries.
- Redis responses.
- External APIs.
- Network I/O.
- Locks.
- Available connections.

I'd inspect distributed traces, goroutine profiles, and dependency latency.

---

# 2. High Memory Usage

### Q2. Your Go application memory continuously increases. How do you investigate?

**Answer:**

First, I distinguish between:

- Heap memory.
- Stack memory.
- Runtime memory.
- Memory allocated outside the Go runtime.
- Container memory usage.

I use:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/heap
```

Inside pprof:

```bash
top
list functionName
web
```

I compare heap profiles over time.

For example:

```bash
curl -o heap1.prof \
  http://localhost:6060/debug/pprof/heap
```

Later:

```bash
curl -o heap2.prof \
  http://localhost:6060/debug/pprof/heap
```

Compare:

```bash
go tool pprof -diff_base=heap1.prof heap2.prof
```

This helps identify which allocations increased between the two snapshots.

### Common causes

1. Unbounded in-memory caches.
2. Large slices or maps.
3. Retained references preventing garbage collection.
4. Goroutines holding large objects.
5. Large request or response buffers.
6. Memory leaks in external libraries.
7. Excessive allocations.

### Senior-level follow-up

**Q: Does Go's garbage collector guarantee that memory usage continuously decreases?**

No.

The garbage collector reclaims unreachable objects, but the Go runtime doesn't necessarily return all reclaimed memory to the operating system immediately.

Therefore:

- Heap allocation and live heap are different.
- Heap memory and RSS are different.
- Container memory and Go heap memory are different.

I'd inspect both Go runtime metrics and container-level memory metrics.

---

# 3. Memory Leaks

### Q3. Does Go have memory leaks despite having garbage collection?

**Answer:**

Yes.

Garbage collection automatically reclaims unreachable objects, but it cannot reclaim objects that are still reachable.

For example:

```go
var cache = make(map[string][]byte)

func Store(key string, value []byte) {
    cache[key] = value
}
```

If we continuously add entries without removing old ones, memory grows indefinitely.

The objects remain reachable through the global map.

### Other common examples

- Unbounded caches.
- Goroutines retaining references.
- Channels that accumulate messages.
- Global maps.
- Long-lived references to large slices.

### How to prevent them?

- Set cache size limits.
- Implement TTL and eviction.
- Monitor heap growth.
- Review object ownership.
- Avoid unnecessary global state.
- Profile allocations.

**Important interview point:**

A memory leak in Go often means objects are still reachable but no longer useful.

---

# 4. Goroutine Leaks

### Q4. What is a goroutine leak? How do you detect it?

**Answer:**

A goroutine leak happens when a goroutine remains alive even though it can no longer make useful progress.

Example:

```go
func process() {
    ch := make(chan string)

    go func() {
        result := "completed"
        ch <- result
    }()
}
```

The channel is unbuffered, and nobody receives from it.

The goroutine blocks forever.

### Better implementation

```go
func process(ctx context.Context) error {
    ch := make(chan string, 1)

    go func() {
        ch <- "completed"
    }()

    select {
    case result := <-ch:
        fmt.Println(result)
        return nil

    case <-ctx.Done():
        return ctx.Err()
    }
}
```

### How do you detect goroutine leaks?

Check the goroutine count:

```go
runtime.NumGoroutine()
```

Or inspect the goroutine profile:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/goroutine
```

For detailed stack traces:

```bash
curl http://localhost:6060/debug/pprof/goroutine?debug=2
```

### Senior-level follow-up

**Q: How do you prevent goroutine leaks in production services?**

- Use context cancellation.
- Give blocking operations appropriate deadlines.
- Ensure channel senders have receivers or cancellation paths.
- Stop background workers during shutdown.
- Avoid spawning unlimited goroutines.
- Monitor goroutine counts.

---

# 5. High API Latency

### Q5. Your API latency increases from 100ms to 4 seconds. How do you investigate?

**Answer:**

I start with the RED metrics:

- Rate: requests per second.
- Errors: failed requests.
- Duration: request latency.

Then I inspect distributed traces to identify where the time is spent.

For example:

```text
HTTP Request: 4,000ms
    |
    |-- Authentication: 20ms
    |
    |-- PostgreSQL: 100ms
    |
    |-- Redis: 10ms
    |
    |-- Payment Service: 3,800ms
    |
    |-- Response: 70ms
```

Here, the payment service is the bottleneck.

### Investigation checklist

1. Check P50, P95, and P99 latency.
2. Check whether the issue affects all endpoints or specific endpoints.
3. Inspect distributed traces.
4. Check database query latency.
5. Check connection pool waiting time.
6. Check external service latency.
7. Check CPU and memory.
8. Check recent deployments.

### Possible solutions

- Add appropriate timeouts.
- Optimize slow queries.
- Introduce caching where appropriate.
- Use connection pooling.
- Apply circuit breakers.
- Introduce concurrency limits.
- Move non-critical operations to asynchronous processing.

### Senior-level follow-up

**Q: Why do you care about P99 instead of just average latency?**

Average latency can hide problems affecting a small percentage of users.

Example:

| Request | Latency |
|---|---:|
| 95 requests | 100ms |
| 5 requests | 5 seconds |

The average is approximately 345ms.

But 5% of requests take five seconds.

P95/P99 help expose tail latency and identify problems affecting users disproportionately.

---

# 6. Database Connection Exhaustion

### Q6. Your API starts returning database connection errors. What do you investigate?

**Answer:**

First, I check whether the application is exhausting the PostgreSQL connection pool or PostgreSQL itself is reaching its connection limit.

With Go's `database/sql`, I inspect:

```go
stats := db.Stats()

fmt.Println("Open:", stats.OpenConnections)
fmt.Println("In Use:", stats.InUse)
fmt.Println("Idle:", stats.Idle)
fmt.Println("Wait Count:", stats.WaitCount)
fmt.Println("Wait Duration:", stats.WaitDuration)
```

### Possible causes

1. Connection pool too small for workload.
2. Queries taking too long.
3. Connections not being released.
4. Long-running transactions.
5. Too many application replicas.
6. PostgreSQL `max_connections` reached.
7. Database overloaded.

### Example configuration

```go
db.SetMaxOpenConns(50)
db.SetMaxIdleConns(10)

db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)
```

These are example values, not universal recommendations.

### Important

You should calculate the total potential connections across all application instances.

For example:

```text
10 application instances
× 50 maximum connections
= 500 potential database connections
```

If PostgreSQL supports fewer connections, the architecture needs adjustment.

### Senior-level follow-up

**Q: Should you simply increase MaxOpenConns?**

Not necessarily.

More connections can increase database contention and make the problem worse.

I'd investigate:
- Query execution time.
- Connection utilization.
- Pool waiting time.
- PostgreSQL CPU and I/O.
- Long-running transactions.

The goal is to find the bottleneck, not simply increase the connection count.

---

# 7. Redis Bottlenecks

### Q7. Your application depends heavily on Redis, and Redis becomes slow. What do you do?

**Answer:**

I'd investigate:

- Redis CPU.
- Memory usage.
- Network latency.
- Slow commands.
- Evictions.
- Cache hit ratio.
- Client connection count.
- Large keys and expensive operations.

Useful commands:

```bash
redis-cli INFO
redis-cli SLOWLOG GET 10
redis-cli --latency
redis-cli INFO memory
redis-cli INFO clients
```

### Common problems

| Problem | Possible solution |
|---|---|
| Expensive commands | Optimize command usage |
| Large keys | Redesign data structures |
| Cache misses | Improve caching strategy |
| Memory exhaustion | Configure eviction and memory limits |
| Too many connections | Reuse connections |
| Redis network latency | Investigate network and deployment topology |
| Hot keys | Distribute workload or redesign access patterns |

### Senior-level follow-up

**Q: What happens if Redis becomes unavailable?**

It depends on Redis's responsibility.

If Redis is only a cache, the application may fall back to PostgreSQL, with appropriate protection against overwhelming the database.

If Redis stores critical coordination or session data, the failure strategy is different.

I'd also consider:
- Timeouts.
- Circuit breakers.
- Rate limiting.
- Graceful degradation.
- Recovery behavior.

---

# 8. Kafka Consumer Lag

### Q8. Kafka consumer lag continuously increases. What does that indicate?

**Answer:**

Consumer lag means consumers are not processing messages as quickly as producers are publishing them.

Conceptually:

```text
Consumer Lag = Latest Offset - Consumer Committed Offset
```

### Common causes

1. Producers publish faster than consumers process.
2. Slow database operations.
3. External API calls inside consumers.
4. Insufficient consumer parallelism.
5. Consumer failures and retries.
6. Rebalancing.
7. Processing one message at a time when parallel processing is appropriate.

### How do you investigate?

Check:

- Consumer lag per partition.
- Message processing duration.
- Consumer throughput.
- Error rate.
- Retry rate.
- Rebalance frequency.
- Database latency.

### Possible solutions

- Optimize message processing.
- Increase consumer instances.
- Increase partition count when appropriate.
- Batch database operations.
- Introduce controlled parallel processing.
- Move slow external operations to separate workflows.

**Important:** Within one consumer group, each partition is assigned to at most one consumer at a time. Adding consumers beyond the partition count won't increase partition-level parallelism.

### Senior-level follow-up

**Q: Should you process Kafka messages concurrently?**

Yes, when appropriate, but you must preserve the required ordering and offset-commit semantics.

For example, committing an offset past an earlier unfinished message can cause that message to be skipped after a crash.

A safe design needs to coordinate:
- Message processing.
- Partition ordering requirements.
- Offset commits.
- Retries.
- Idempotency.

---

# 9. Deadlocks

### Q9. What is a deadlock, and how do you investigate it in Go?

**Answer:**

A deadlock occurs when goroutines are waiting for each other indefinitely, preventing progress.

Example:

```go
func main() {
    ch := make(chan int)

    ch <- 10

    fmt.Println(<-ch)
}
```

This deadlocks because the unbuffered channel send blocks before execution reaches the receive.

### Mutex deadlock example

```go
var mu sync.Mutex

func main() {
    mu.Lock()
    mu.Lock()

    mu.Unlock()
}
```

The same goroutine attempts to acquire a mutex it already holds.

Go's `sync.Mutex` is not reentrant.

### How do you investigate?

- Inspect goroutine stack traces.
- Look for blocked channel operations.
- Look for mutex contention.
- Review lock acquisition order.
- Use block and mutex profiling.

Useful commands:

```bash
go test -blockprofile=block.out ./...
go tool pprof block.out
```

### Prevention

- Establish consistent lock ordering.
- Keep critical sections short.
- Avoid unnecessary nested locks.
- Use channels carefully.
- Use context cancellation for operations that can wait.

---

# 10. Race Conditions

### Q10. What is a race condition? How do you detect it in Go?

**Answer:**

A data race occurs when multiple goroutines access the same memory concurrently, at least one access is a write, and the accesses are not properly synchronized.

Example:

```go
var counter int

func main() {
    var wg sync.WaitGroup

    for i := 0; i < 100; i++ {
        wg.Add(1)

        go func() {
            defer wg.Done()
            counter++
        }()
    }

    wg.Wait()

    fmt.Println(counter)
}
```

The increment operation is not atomic.

### Fix using a mutex

```go
var (
    counter int
    mu      sync.Mutex
)

func increment() {
    mu.Lock()
    counter++
    mu.Unlock()
}
```

Or use `sync/atomic` for appropriate atomic operations.

### Detection

```bash
go test -race ./...
```

Or:

```bash
go run -race main.go
```

**Senior-level follow-up:**

Does passing the race detector guarantee your application is race-free?

No.

The race detector only identifies races exercised by the executed code paths. It is a powerful tool, but not a formal proof of correctness.

---

# 11. Disk I/O Bottlenecks

### Q11. Your service becomes slow because of disk I/O. How do you investigate?

**Answer:**

I'd inspect:

- Disk utilization.
- IOPS.
- Read/write throughput.
- I/O wait.
- Disk latency.
- Available disk space.
- Filesystem errors.

Linux tools:

```bash
iostat -xz 1
```

```bash
iotop
```

```bash
df -h
```

```bash
du -sh /var/log/*
```

### Common causes

- Excessive logging.
- Large file writes.
- Database disk contention.
- Slow storage volumes.
- Temporary files.
- Excessive synchronous writes.

### Possible solutions

- Reduce unnecessary logging.
- Use asynchronous processing where safe.
- Optimize database queries and indexes.
- Move large files to object storage.
- Improve storage capacity and performance.

---

# 12. Network Problems

### Q12. Your application cannot communicate reliably with another service. What do you investigate?

**Answer:**

I investigate the network path between the services.

Check:

1. DNS resolution.
2. TCP connectivity.
3. Connection establishment time.
4. TLS handshake.
5. Network latency.
6. Packet loss.
7. Firewall and security rules.
8. Connection exhaustion.

Useful commands:

```bash
nslookup service.example.com
```

```bash
curl -v https://service.example.com
```

```bash
ss -s
```

```bash
ss -tan
```

### Go-specific consideration

Always configure appropriate timeouts.

For example:

```go
client := &http.Client{
    Timeout: 5 * time.Second,
}
```

For request-specific deadlines, use contexts:

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()

req, err := http.NewRequestWithContext(
    ctx,
    http.MethodGet,
    "https://example.com",
    nil,
)
if err != nil {
    return err
}
```

A timeout prevents a request from waiting indefinitely, but it doesn't automatically guarantee that the remote operation stopped.

---

# 13. Kubernetes Production Failures

### Q13. A Kubernetes Pod keeps restarting. How do you investigate?

**Answer:**

First, inspect the Pod:

```bash
kubectl get pods
```

Then:

```bash
kubectl describe pod <pod-name>
```

Check logs:

```bash
kubectl logs <pod-name>
```

If the container restarted:

```bash
kubectl logs <pod-name> --previous
```

Check resource usage:

```bash
kubectl top pod <pod-name>
```

### Common reasons

| Reason | Explanation |
|---|---|
| OOMKilled | Container exceeded memory limit |
| CrashLoopBackOff | Application repeatedly crashes |
| Liveness failure | Kubernetes restarts unhealthy container |
| Configuration error | Invalid environment variables or configuration |
| Dependency failure | Application cannot initialize correctly |
| Startup failure | Application takes longer than configured startup allowance |

### Senior-level follow-up

**Q: What's the difference between readiness and liveness probes?**

**Readiness probe:**

Determines whether a Pod should receive traffic.

**Liveness probe:**

Determines whether a container should be restarted.

**Startup probe:**

Gives slow-starting applications time to initialize before liveness checks begin.

An important production consideration: don't make liveness fail simply because PostgreSQL or Redis is temporarily unavailable. Otherwise, a dependency outage can cause unnecessary application restarts.

---

# 14. Graceful Shutdown

### Q14. How do you implement graceful shutdown in a Go HTTP service?

**Answer:**

Graceful shutdown means stopping the application without abruptly interrupting active requests or background work.

Typical process:

1. Receive termination signal.
2. Stop accepting new requests.
3. Allow in-flight requests to finish.
4. Stop background workers.
5. Close dependencies.
6. Exit within the shutdown deadline.

Example:

```go
func main() {
    srv := &http.Server{
        Addr: ":8080",
        Handler: router,
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil &&
            !errors.Is(err, http.ErrServerClosed) {
            log.Fatal(err)
        }
    }()

    ctx, stop := signal.NotifyContext(
        context.Background(),
        syscall.SIGINT,
        syscall.SIGTERM,
    )
    defer stop()

    <-ctx.Done()

    shutdownCtx, cancel := context.WithTimeout(
        context.Background(),
        10*time.Second,
    )
    defer cancel()

    if err := srv.Shutdown(shutdownCtx); err != nil {
        log.Printf("shutdown error: %v", err)
    }
}
```

In a real application, I'd also coordinate worker shutdown and ensure dependencies aren't closed while workers are still using them.

### Senior-level follow-up

**Q: What happens if active requests don't finish before the shutdown timeout?**

`Shutdown` returns when the deadline expires. The application must then follow an explicit policy, potentially force-closing remaining connections using `Close()`.

The orchestration platform's termination grace period must also be long enough to support the application's shutdown process.

---

# 15. Load Testing & Capacity Planning

### Q15. How do you determine whether your backend can handle 10,000 concurrent users?

**Answer:**

First, I clarify what 10,000 concurrent users means.

It doesn't necessarily mean 10,000 requests per second.

I define:

- Concurrent users.
- Request rate.
- Request distribution.
- Payload sizes.
- Think time.
- Expected latency.
- Error-rate target.
- Test duration.

Then I perform:

1. Baseline testing.
2. Load testing.
3. Stress testing.
4. Spike testing.
5. Soak testing.

### Tools

- k6.
- JMeter.
- Locust.

### Example k6 test

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 100,
  duration: '2m',
};

export default function () {
  const res = http.get('http://localhost:8080/api/orders');

  check(res, {
    'status is 200': (r) => r.status === 200,
  });
}
```

### What do you monitor?

| Component | Metrics |
|---|---|
| API | RPS, P95, P99, error rate |
| Go | CPU, heap, goroutines, GC |
| PostgreSQL | Connections, query latency, locks |
| Redis | Memory, latency, hit ratio |
| Kafka | Throughput, consumer lag |
| Infrastructure | CPU, RAM, disk, network |

### Senior-level follow-up

**Q: How do you identify the actual system bottleneck?**

I correlate load-test results with infrastructure metrics and distributed traces.

For example:

```text
Requests increase
       |
       v
API latency increases
       |
       v
PostgreSQL connection pool saturated
       |
       v
Requests wait for DB connections
       |
       v
P99 latency increases
```

This points to database connection capacity or query processing as a bottleneck, rather than automatically assuming the Go application needs more CPU.

---

# 16. Profiling Go Applications with pprof

### Q16. What is pprof, and why is it important?

**Answer:**

`pprof` is a Go profiling tool used to understand application resource consumption and performance.

It helps identify:

- CPU-intensive functions.
- Memory allocation hotspots.
- Goroutine leaks.
- Blocking operations.
- Mutex contention.

### CPU profile

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/profile?seconds=30
```

### Heap profile

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/heap
```

### Goroutine profile

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/goroutine
```

### Mutex profile

First enable mutex profiling:

```go
runtime.SetMutexProfileFraction(1)
```

Then:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/mutex
```

### Block profile

Enable block profiling:

```go
runtime.SetBlockProfileRate(1)
```

Then:

```bash
go tool pprof \
  http://localhost:6060/debug/pprof/block
```

Note that profiling every blocking event can introduce overhead. Use suitable sampling rates in production.

### Execution trace

Go also provides execution tracing:

```bash
curl -o trace.out \
  http://localhost:6060/debug/pprof/trace?seconds=5
```

Then:

```bash
go tool trace trace.out
```

This provides information about:
- Goroutine scheduling.
- Blocking.
- Network activity.
- Garbage collection.
- Processor utilization.

**Important security consideration:** Don't expose pprof endpoints publicly without protection. They can reveal sensitive runtime information and consume resources.

---

# 17. Production Incident Investigation

### Q17. Your production API suddenly starts returning 500 errors. What do you do?

**Answer:**

I follow an incident-response process.

**Step 1 — Confirm the incident**

Check:
- Error rate.
- Request rate.
- Latency.
- Affected endpoints.
- Affected tenants.
- Recent deployments.

**Step 2 — Assess impact**

Determine:
- How many users are affected?
- Is the entire system unavailable?
- Are writes failing?
- Is data integrity at risk?

**Step 3 — Mitigate**

Possible actions:
- Roll back a faulty deployment.
- Disable a problematic feature.
- Route traffic away from unhealthy instances.
- Apply rate limiting.
- Enable a safe fallback.
- Scale a genuinely capacity-constrained component.

**Step 4 — Investigate root cause**

Use:
- Logs.
- Metrics.
- Distributed traces.
- Database metrics.
- Deployment history.

**Step 5 — Recover and verify**

Confirm:
- Error rates return to normal.
- Latency recovers.
- Data consistency is maintained.
- Queues and backlogs recover.

**Step 6 — Postmortem**

Document:
- What happened?
- Why did it happen?
- Why wasn't it detected earlier?
- What was the impact?
- What preventive actions are required?

### Senior-level follow-up

**Q: Would you restart the service immediately if it becomes unhealthy?**

Not automatically.

A restart may temporarily hide the symptom without fixing the root cause.

I'd first understand the failure and its impact. If restarting is the safest mitigation, I'd do it while preserving enough evidence to investigate afterward.

---

# 18. Performance Optimization

### Q18. How do you optimize a slow Go application?

**Answer:**

I follow this sequence:

1. Measure the performance problem.
2. Establish a baseline.
3. Profile CPU and memory.
4. Identify the bottleneck.
5. Optimize the expensive operation.
6. Benchmark again.
7. Validate correctness.
8. Test under realistic load.

### Common Go optimizations

**1. Reduce unnecessary allocations**

Reuse buffers where safe.

**2. Preallocate slices**

```go
items := make([]string, 0, 1000)
```

**3. Avoid excessive serialization**

Don't repeatedly marshal and unmarshal the same data unnecessarily.

**4. Optimize database queries**

Avoid N+1 queries and unnecessary data retrieval.

**5. Use appropriate concurrency**

Introduce bounded worker pools instead of unlimited goroutines.

**6. Cache expensive operations**

Use caching when the consistency and invalidation requirements allow it.

**7. Benchmark changes**

```bash
go test -bench=. -benchmem ./...
```

Compare:
- `ns/op`
- `B/op`
- `allocs/op`

### Senior-level follow-up

**Q: Would you always choose the most optimized implementation?**

No.

I prioritize measurable performance improvements while maintaining readability, correctness, and maintainability.

Premature optimization can introduce complexity without delivering meaningful benefits.

---

# 19. Real Production Scenarios

These are particularly important for senior backend interviews.

## Scenario A — Goroutines increase continuously

Your Go service starts with 100 goroutines. After several hours, it reaches 50,000.

**What would you investigate?**

Expected answer:

1. Check goroutine profile.
2. Identify blocked goroutines.
3. Inspect channel operations.
4. Inspect HTTP requests and database calls.
5. Check whether contexts are propagated.
6. Check background worker lifecycle.
7. Identify goroutines that aren't terminating.
8. Fix the leak and add monitoring.

Possible root cause:

A background goroutine is started for every request, but its channel receiver stops processing after a downstream service fails.

---

## Scenario B — API latency increases during peak traffic

Your API works perfectly with 100 requests per second but becomes very slow at 1,000 requests per second.

**What would you investigate?**

Expected answer:

- CPU saturation.
- Memory pressure.
- Database connection pool.
- Slow queries.
- Redis throughput.
- Goroutine count.
- Lock contention.
- Queue depth.
- External dependency latency.

Possible root cause:

The database connection pool is saturated, causing hundreds of requests to wait for connections.

Solution:

Optimize queries, configure pool limits based on database capacity, and apply backpressure.

---

## Scenario C — Kafka consumer cannot catch up

Your producer publishes 10,000 messages per minute, but consumers process only 5,000.

**What would you do?**

Expected answer:

1. Measure consumer processing duration.
2. Identify slow operations.
3. Inspect partition-level lag.
4. Check consumer errors and retries.
5. Optimize processing.
6. Increase parallelism if partitioning allows.
7. Batch operations where appropriate.
8. Monitor lag until it recovers.

---

## Scenario D — Auction processing becomes slow

Consider your auction platform:

- Five auctions are submitted concurrently.
- Each auction contains 2,000 assets.
- A single worker serializes processing.
- Each asset requires PDF rendering.

The queue starts growing.

**What would you investigate?**

1. Queue depth.
2. Queue waiting time.
3. Processing duration per asset.
4. Chrome headless CPU and memory.
5. PostgreSQL connections.
6. Disk usage.
7. Worker failures and retries.

A critical architectural issue:

If one job fails and the worker sleeps for 30 seconds before retrying, it blocks every other job behind it.

A better approach is to schedule retries separately, with delayed retry handling, instead of blocking the main worker loop.

This is an important distinction between **job retry strategy and worker availability**.

---

# 20. Quick Assessment

Try answering these as if you're in a senior backend interview.

| # | Interview question |
|---|---|
| 1 | Your Go service uses 100% CPU. How do you investigate? |
| 2 | What's the difference between heap memory and RSS? |
| 3 | Can Go applications have memory leaks? |
| 4 | How do you detect goroutine leaks? |
| 5 | Your API P99 latency increases. What do you investigate? |
| 6 | Why can increasing DB connections make performance worse? |
| 7 | What causes Kafka consumer lag? |
| 8 | How do you investigate mutex contention? |
| 9 | What is the difference between readiness and liveness? |
| 10 | How do you implement graceful shutdown? |
| 11 | What's the difference between load testing and stress testing? |
| 12 | How do you investigate a production incident? |
| 13 | How do you compare two Go heap profiles? |
| 14 | How do you prevent a retry from blocking a worker? |
| 15 | How do you identify the actual bottleneck in a distributed system? |
