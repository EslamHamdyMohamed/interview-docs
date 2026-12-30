# PART 8 — Go Concurrency Deep Dive
### Senior Golang Engineer Interview Preparation

Concurrency is one of the most important topics in senior Go interviews.

You should understand not only how to use goroutines and channels, but also how Go schedules goroutines, manages memory, prevents race conditions, and handles concurrent workloads in production.

---

## 1. What is the difference between concurrency and parallelism?

**Interviewer:** Explain concurrency vs parallelism.

**Answer:**

**Concurrency** means multiple tasks can make progress during overlapping periods.

**Parallelism** means multiple tasks are executing simultaneously.

Example:

Imagine two tasks:

- Task A: Download a file.
- Task B: Process an image.

With concurrency, the application can switch between these tasks.

With parallelism, both tasks can execute at the same time on different CPU cores.

Go supports both through goroutines and its runtime scheduler.

```go
go downloadFile()
go processImage()
```

**Senior-level follow-up: Does creating two goroutines guarantee parallel execution?**

No.

Goroutines are concurrent, but whether they execute in parallel depends on available CPU resources and the Go scheduler.

---

## 2. What is a goroutine?

**Interviewer:** What is a goroutine, and how is it different from an OS thread?

**Answer:**

A goroutine is a lightweight unit of execution managed by the Go runtime.

Unlike operating-system threads, goroutines are much cheaper to create and manage.

### Goroutine vs OS Thread

| Feature | Goroutine | OS Thread |
|---|---|---|
| Managed by | Go runtime | Operating system |
| Memory overhead | Small initial stack | Generally larger |
| Scheduling | Go scheduler | OS scheduler |
| Creation cost | Relatively low | Higher |
| Stack | Dynamically grows and shrinks | Typically larger fixed/reserved stack |

Example:

```go
func main() {
    go func() {
        fmt.Println("Hello from goroutine")
    }()

    time.Sleep(time.Second)
}
```

**Important:** `time.Sleep` is used here only to keep the example alive. In production, use proper synchronization such as a `WaitGroup` or channel.

**Senior-level follow-up: Can we create one million goroutines?**

Technically, Go can handle very large numbers of goroutines, but that doesn't mean it's a good design.

Too many goroutines can cause:

- High memory consumption.
- Scheduler overhead.
- Excessive concurrent database requests.
- Downstream service overload.
- Resource exhaustion.

Use bounded concurrency when processing large workloads.

---

## 3. How does the Go scheduler work? Explain the GMP model.

**Interviewer:** Explain how Go schedules goroutines.

**Answer:**

Go uses an M:N scheduler.

It multiplexes many goroutines onto a smaller or comparable number of operating-system threads.

The scheduler is commonly described using the GMP model.

### G — Goroutine

Represents a goroutine.

Contains information such as:

- Stack.
- Instruction pointer.
- Scheduling state.

### M — Machine

Represents an operating-system thread.

It executes goroutines.

### P — Processor

Represents the resources required by an M to execute Go code.

A P maintains scheduling resources, including a local run queue.

### How does it work?

Suppose:

```text
G1, G2, G3, G4
```

The scheduler distributes these goroutines across available Ps and Ms.

```text
P1 -> M1 -> G1, G2
P2 -> M2 -> G3, G4
```

This is a simplified illustration.

### What is GOMAXPROCS?

`GOMAXPROCS` controls the maximum number of operating-system threads that can simultaneously execute Go code.

Example:

```go
runtime.GOMAXPROCS(4)
```

This allows up to four Ps to execute Go code simultaneously.

**Senior-level follow-up: What happens when a goroutine performs blocking I/O?**

The goroutine may be parked while waiting.

The runtime can schedule another goroutine instead of leaving the processor idle.

For network I/O, Go commonly integrates with the runtime network poller.

Blocking system calls can require the runtime to use another thread so other goroutines continue executing.

---

## 4. What is the difference between buffered and unbuffered channels?

**Interviewer:** Explain Go channels.

**Answer:**

Channels provide a communication mechanism between goroutines.

They allow goroutines to send and receive values safely.

### Unbuffered channel

```go
ch := make(chan int)
```

A send blocks until another goroutine receives the value.

```go
ch <- 10
```

An unbuffered channel provides synchronization between sender and receiver.

### Buffered channel

```go
ch := make(chan int, 3)
```

The channel can hold three values without requiring an immediate receiver.

```go
ch <- 10
ch <- 20
ch <- 30
```

The fourth send blocks until space becomes available.

### Comparison

| Feature | Unbuffered | Buffered |
|---|---|---|
| Capacity | 0 | Specified capacity |
| Send blocks | Until receiver is ready | When buffer is full |
| Receive blocks | Until sender is ready | When buffer is empty |
| Synchronization | Direct handoff | Decoupled within capacity |

**Senior-level follow-up: When would you use a buffered channel?**

For example, to create a bounded work queue.

```go
jobs := make(chan Job, 100)
```

This allows up to 100 queued jobs before producers block.

---

## 5. What happens when you send to or receive from a closed channel?

**Interviewer:** Explain channel closing behavior.

**Answer:**

Go channels have specific behavior when closed.

| Operation | Behavior |
|---|---|
| Receive from open channel with data | Returns value |
| Receive from closed channel with buffered data | Returns remaining values |
| Receive from closed and empty channel | Returns zero value immediately |
| Send to closed channel | Panics |
| Close an already closed channel | Panics |

Example:

```go
ch := make(chan int, 2)

ch <- 10
ch <- 20

close(ch)

for value := range ch {
    fmt.Println(value)
}
```

Output:

```text
10
20
```

**Important rule:**

The sender should generally be responsible for closing a channel.

A receiver should not close a channel it doesn't own because other senders may still be using it.

**Senior-level follow-up: Do you always need to close channels?**

No.

Closing is useful when you need to signal that no more values will be sent.

It isn't necessary for every channel, particularly when channel lifetime is managed through context cancellation or other synchronization.

---

## 6. What is sync.Mutex vs sync.RWMutex?

**Interviewer:** Explain the difference.

**Answer:**

Both protect shared data from concurrent access.

### sync.Mutex

A mutex allows only one goroutine to hold the lock at a time.

```go
var mu sync.Mutex
var counter int

func increment() {
    mu.Lock()
    defer mu.Unlock()

    counter++
}
```

### sync.RWMutex

An RWMutex supports:

- Multiple concurrent readers.
- One exclusive writer.

```go
var mu sync.RWMutex
var counter int

func read() int {
    mu.RLock()
    defer mu.RUnlock()

    return counter
}

func increment() {
    mu.Lock()
    defer mu.Unlock()

    counter++
}
```

### Comparison

| Feature | Mutex | RWMutex |
|---|---|---|
| Readers | Exclusive | Multiple concurrent readers |
| Writers | Exclusive | Exclusive |
| Complexity | Simpler | More complex |
| Best for | General shared state | Read-heavy workloads |

**Senior-level follow-up: Is RWMutex always faster?**

No.

RWMutex introduces additional coordination overhead.

If critical sections are short or writes are frequent, a regular Mutex may perform better.

Always benchmark the actual workload.

---

## 7. What is sync.WaitGroup?

**Interviewer:** How do you wait for multiple goroutines to finish?

**Answer:**

A WaitGroup allows one goroutine to wait until a collection of goroutines completes.

Example:

```go
var wg sync.WaitGroup

for i := 0; i < 5; i++ {
    wg.Add(1)

    go func(id int) {
        defer wg.Done()

        fmt.Println("Worker:", id)
    }(i)
}

wg.Wait()
```

### Important methods

- `Add(n)`: increments the counter.
- `Done()`: decrements the counter.
- `Wait()`: blocks until the counter reaches zero.

**Senior-level follow-up: Why should Add be called before starting the goroutine?**

To ensure the WaitGroup counter is incremented before the goroutine can finish and call Done.

Otherwise, the counter could reach zero before the expected work is registered.

Also, don't copy a WaitGroup after first use.

---

## 8. What is context.Context, and why is it important?

**Interviewer:** Explain context in Go.

**Answer:**

`context.Context` carries request-scoped information across API boundaries and supports cancellation and deadlines.

It's especially important in distributed backend applications.

Example:

```go
func fetchUser(ctx context.Context, id string) error {
    req, err := http.NewRequestWithContext(
        ctx,
        http.MethodGet,
        "https://example.com/users/"+id,
        nil,
    )
    if err != nil {
        return err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    return nil
}
```

If the context is cancelled, the HTTP request can be cancelled as well.

### Context operations

**1. WithCancel**

```go
ctx, cancel := context.WithCancel(
    context.Background(),
)
defer cancel()
```

**2. WithTimeout**

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()
```

**3. WithDeadline**

```go
deadline := time.Now().Add(5 * time.Second)

ctx, cancel := context.WithDeadline(
    context.Background(),
    deadline,
)
defer cancel()
```

**Senior-level follow-up: Why shouldn't we store context inside a struct?**

Context is intended to be passed explicitly to functions that need it.

Storing it in long-lived structs can make request lifetimes unclear and accidentally retain request-scoped data.

Prefer:

```go
func (s *Service) GetUser(
    ctx context.Context,
    id string,
) error
```

Also, don't use context values as a general-purpose optional parameter mechanism.

---

## 9. What is the select statement?

**Interviewer:** How does select work with channels?

**Answer:**

The `select` statement allows a goroutine to wait on multiple channel operations.

Example:

```go
select {
case msg := <-messages:
    fmt.Println("Message:", msg)

case err := <-errors:
    fmt.Println("Error:", err)

case <-ctx.Done():
    return ctx.Err()
}
```

The first ready communication case is selected.

If multiple cases are ready, Go selects one pseudo-randomly.

### Default case

A `default` case executes immediately if no communication case is ready.

```go
select {
case msg := <-messages:
    fmt.Println(msg)

default:
    fmt.Println("No message available")
}
```

**Senior-level follow-up: What happens if there is no default and no channel is ready?**

The goroutine blocks until one of the channel operations can proceed.

---

## 10. What is a worker pool?

**Interviewer:** How would you process 100,000 jobs without creating 100,000 goroutines?

**Answer:**

I'd implement a worker pool.

A worker pool creates a fixed number of goroutines that consume jobs from a shared channel.

Example:

```go
type Job struct {
    ID int
}

func worker(
    id int,
    jobs <-chan Job,
    wg *sync.WaitGroup,
) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf(
            "Worker %d processing job %d\n",
            id,
            job.ID,
        )
    }
}

func main() {
    const workers = 5
    const totalJobs = 100

    jobs := make(chan Job)

    var wg sync.WaitGroup

    for i := 0; i < workers; i++ {
        wg.Add(1)
        go worker(i, jobs, &wg)
    }

    for i := 0; i < totalJobs; i++ {
        jobs <- Job{ID: i}
    }

    close(jobs)
    wg.Wait()
}
```

### Benefits

- Bounded concurrency.
- Controlled resource consumption.
- Reusable goroutines.
- Predictable workload processing.

**Senior-level follow-up: How do you determine the worker count?**

It depends on the workload.

For CPU-bound tasks, start around the available CPU parallelism.

For I/O-bound tasks, more workers may be useful, but downstream capacity and resource limits must determine the actual number.

---

## 11. What is a semaphore?

**Interviewer:** How do you limit concurrent access to a resource?

**Answer:**

A semaphore limits how many goroutines can access a resource simultaneously.

For example, suppose your application can safely handle only 10 concurrent requests to an external API.

You can use a buffered channel as a semaphore.

```go
semaphore := make(chan struct{}, 10)

func callAPI(ctx context.Context) error {
    select {
    case semaphore <- struct{}{}:
        defer func() {
            <-semaphore
        }()

    case <-ctx.Done():
        return ctx.Err()
    }

    return performRequest(ctx)
}
```

Only ten goroutines can acquire the semaphore simultaneously.

**Senior-level follow-up: What's the difference between a worker pool and a semaphore?**

A worker pool controls the number of workers processing queued jobs.

A semaphore limits concurrent access to a resource.

A worker pool often uses a queue, while a semaphore doesn't necessarily require one.

---

## 12. What is a race condition?

**Interviewer:** Explain race conditions.

**Answer:**

A race condition happens when multiple goroutines access shared state concurrently and the result depends on their execution order.

Example:

```go
var counter int

func increment() {
    counter++
}
```

If multiple goroutines call `increment()` simultaneously, updates may be lost.

Why?

Because:

```go
counter++
```

is a read-modify-write operation, not one atomic operation.

### Solution 1: Mutex

```go
var (
    mu      sync.Mutex
    counter int
)

func increment() {
    mu.Lock()
    counter++
    mu.Unlock()
}
```

### Solution 2: Atomic

```go
var counter atomic.Int64

func increment() {
    counter.Add(1)
}
```

### How do you detect race conditions?

Use Go's race detector:

```bash
go test -race ./...
```

Or:

```bash
go run -race main.go
```

**Senior-level follow-up: Is every race condition a data race?**

No.

A data race is specifically unsynchronized concurrent access to the same memory location, with at least one write.

A logical race condition can occur even when there are no data races.

For example, two goroutines might independently check that an inventory item is available and then both attempt to reserve it using separate operations.

The individual memory accesses might be synchronized, but the overall business operation is still incorrect.

---

## 13. What is the Go memory model?

**Interviewer:** Explain the Go memory model.

**Answer:**

The Go memory model defines the conditions under which one goroutine's memory writes are guaranteed to be visible to another goroutine.

A central concept is **happens-before**.

If event A happens-before event B, then A's effects are guaranteed to be visible to B.

### Example: Channel synchronization

```go
var message string

done := make(chan struct{})

go func() {
    message = "hello"
    close(done)
}()

<-done

fmt.Println(message)
```

The write to `message` happens before the receiving goroutine observes the closed channel.

Therefore, the read is properly synchronized.

### Other synchronization mechanisms

The Go memory model defines synchronization relationships involving:

- Mutexes.
- Channels.
- WaitGroups.
- Atomic operations.

**Senior-level follow-up: Does starting a goroutine guarantee visibility of all future writes?**

No.

Goroutine creation establishes a happens-before relationship for operations performed before the goroutine starts.

It doesn't automatically synchronize later writes.

Use appropriate synchronization mechanisms.

---

## 14. What are atomic operations?

**Interviewer:** When would you use sync/atomic instead of Mutex?

**Answer:**

Atomic operations perform specific operations on shared variables without requiring a traditional mutex.

Example:

```go
var counter atomic.Int64

func increment() {
    counter.Add(1)
}

func get() int64 {
    return counter.Load()
}
```

Useful for:

- Counters.
- Flags.
- Simple shared numeric state.
- Lock-free coordination primitives.

### Mutex vs Atomic

| Feature | Mutex | Atomic |
|---|---|---|
| Protect multiple fields | Yes | Not directly |
| Complex critical sections | Yes | No |
| Simple counters | Yes | Yes |
| Ease of reasoning | Usually easier | Can be harder |
| Locking | Explicit lock | Atomic operations |

**Senior-level follow-up: Should you always use atomic because it's faster?**

No.

Atomic code can be harder to understand and maintain.

Use it when the operation is simple and benchmarking or design requirements justify it.

---

## 15. What is a goroutine leak?

**Interviewer:** What is a goroutine leak, and how do you prevent it?

**Answer:**

A goroutine leak occurs when a goroutine remains alive even though it is no longer useful.

Example:

```go
func process() {
    ch := make(chan int)

    go func() {
        value := <-ch
        fmt.Println(value)
    }()
}
```

If nobody sends to `ch`, the goroutine blocks forever.

### Common causes

1. Sending to a channel without a receiver.
2. Receiving from a channel without a sender.
3. Missing context cancellation.
4. Blocking network requests without deadlines.
5. Incorrect shutdown handling.

### Solution: Context cancellation

```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            return

        case <-time.After(time.Second):
            fmt.Println("working")
        }
    }
}
```

A more efficient periodic worker would use `time.NewTicker` and stop it on exit rather than repeatedly creating timers.

**Senior-level follow-up: How do you investigate goroutine leaks in production?**

I'd use:

- `runtime.NumGoroutine()`.
- Goroutine profiles.
- `net/http/pprof`.
- Tracing.
- Metrics for active workers.

Goroutine profiles help identify where goroutines are blocked.

---

## 16. How do you implement graceful shutdown in Go?

**Interviewer:** What happens when Kubernetes terminates your Go application?

**Answer:**

Kubernetes sends a termination signal, usually SIGTERM, to the container's main process.

The application should stop accepting new requests and allow ongoing requests to finish within a configured grace period.

Example:

```go
func main() {
    srv := &http.Server{
        Addr: ":8080",
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil &&
            !errors.Is(err, http.ErrServerClosed) {
            log.Fatal(err)
        }
    }()

    stop := make(chan os.Signal, 1)

    signal.Notify(
        stop,
        syscall.SIGTERM,
        syscall.SIGINT,
    )

    <-stop

    ctx, cancel := context.WithTimeout(
        context.Background(),
        10*time.Second,
    )
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Printf("shutdown error: %v", err)
    }
}
```

### What should graceful shutdown do?

1. Stop accepting new requests.
2. Allow active HTTP requests to finish.
3. Stop consuming new messages.
4. Finish or safely release in-flight jobs.
5. Close database connections.
6. Flush logs and telemetry.
7. Exit before the termination grace period expires.

**Senior-level follow-up: What if the shutdown timeout expires?**

The application should forcefully close remaining resources and exit.

You must also ensure the Kubernetes termination grace period is longer than the application's intended shutdown duration.

---

## 17. What is the difference between sync.Once and sync.OnceValue?

**Interviewer:** How do you guarantee initialization happens only once?

**Answer:**

`sync.Once` ensures a function executes only once, even if multiple goroutines call it concurrently.

Example:

```go
var once sync.Once
var instance *Service

func getService() *Service {
    once.Do(func() {
        instance = &Service{}
    })

    return instance
}
```

Newer Go versions also provide `sync.OnceValue`, which is useful when you want to initialize and return a value.

```go
var getConfig = sync.OnceValue(func() *Config {
    return loadConfig()
})
```

**Senior-level follow-up: What if the initialization function fails?**

With `sync.Once`, the function still counts as executed if it returns after an error; it won't automatically retry.

If initialization must be retried, you need a different synchronization strategy.

---

## 18. What is the difference between a buffered channel and a semaphore?

**Interviewer:** Both use buffered channels. Are they the same?

**Answer:**

No.

A buffered channel is a communication mechanism that stores values up to its capacity.

A semaphore is a concurrency-control mechanism.

A channel can implement a semaphore, but the concepts are different.

Example:

```go
sem := make(chan struct{}, 5)
```

The channel capacity limits how many goroutines can acquire access simultaneously.

```go
sem <- struct{}{}
defer func() {
    <-sem
}()
```

The semaphore doesn't necessarily carry business data. It controls access to a limited resource.

---

## 19. How do you avoid deadlocks in Go?

**Interviewer:** What causes deadlocks in Go?

**Answer:**

A deadlock happens when goroutines wait indefinitely for conditions that can never be satisfied.

### Common causes

**1. Sending without a receiver**

```go
ch := make(chan int)
ch <- 10
```

The current goroutine blocks forever.

**2. Receiving without a sender**

```go
ch := make(chan int)
<-ch
```

**3. Incorrect mutex locking**

```go
mu.Lock()
mu.Lock()
```

A standard Mutex is not reentrant, so the second lock blocks.

**4. Circular lock dependencies**

Goroutine A waits for lock B while holding lock A.

Goroutine B waits for lock A while holding lock B.

### Prevention

- Establish consistent lock ordering.
- Keep critical sections short.
- Avoid unnecessary blocking operations.
- Use context cancellation.
- Understand channel ownership.
- Avoid holding locks during network calls.

---

## 20. How do you profile and optimize Go applications?

**Interviewer:** Your Go service has high CPU and memory usage. How do you investigate?

**Answer:**

I'd use Go's profiling tools.

### 1. CPU profiling

Find where CPU time is being spent.

```bash
go test -cpuprofile=cpu.out ./...
```

View:

```bash
go tool pprof cpu.out
```

### 2. Memory profiling

Identify allocations and memory retention.

```bash
go test -memprofile=mem.out ./...
```

View:

```bash
go tool pprof mem.out
```

### 3. Goroutine profiling

Investigate blocked or leaked goroutines.

### 4. Block profiling

Identify time spent waiting on synchronization primitives.

### 5. Mutex profiling

Identify lock contention.

### 6. Execution tracing

Use the Go execution tracer to understand scheduling, blocking, and runtime behavior.

### Production endpoint

The `net/http/pprof` package provides profiling endpoints.

It should be protected and not exposed publicly without appropriate controls.

**Senior-level follow-up: What is the difference between CPU profiling and memory profiling?**

- CPU profiling identifies where CPU time is spent.
- Memory profiling identifies allocation behavior and memory usage.

They answer different performance questions.

---

# Practical Production Scenarios

## Scenario 1: Your API receives 10,000 concurrent requests.

How do you protect the database?

**Answer:**

I'd use:

- Bounded worker pools where asynchronous processing is appropriate.
- Database connection pooling.
- Request timeouts.
- Rate limiting.
- Backpressure.
- Query optimization.

I wouldn't create unlimited database operations just because Go supports many goroutines.

## Scenario 2: Your application memory keeps increasing.

What do you investigate?

**Answer:**

- Goroutine leaks.
- Unbounded channels.
- Large retained slices and maps.
- Memory allocation frequency.
- Cache growth.
- References preventing garbage collection.
- Heap profiles.

## Scenario 3: One worker crashes while processing a job.

How do you handle it?

**Answer:**

- Recover from panics at an appropriate worker boundary when the process is expected to continue.
- Log the stack trace.
- Mark or release the job appropriately.
- Retry based on policy.
- Ensure idempotent processing.
- Monitor worker health.

I wouldn't blindly recover from every panic because some panics indicate corrupted application invariants that should terminate the process.

## Scenario 4: Your goroutines are blocked.

How do you investigate?

**Answer:**

I'd capture goroutine profiles and look for:

- Channel send/receive blocking.
- Mutex contention.
- Network I/O.
- Database connection waits.
- Deadlocks.

Then I'd identify the resource causing the blockage and fix the underlying bottleneck.

## Scenario 5: Your worker pool is processing jobs too slowly.

How do you improve throughput?

**Answer:**

First, determine whether the workload is CPU-bound or I/O-bound.

Then consider:

- Increasing worker count.
- Batching operations.
- Optimizing database queries.
- Reducing external API latency.
- Increasing queue capacity if appropriate.
- Improving downstream service capacity.

I'd measure throughput and latency before and after each change.

---

# Quick Interview Assessment

Try answering these questions without looking back.

1. Concurrency vs parallelism?
2. What is a goroutine?
3. Explain the GMP model.
4. What does GOMAXPROCS control?
5. Buffered vs unbuffered channels?
6. What happens when you send to a closed channel?
7. Mutex vs RWMutex?
8. WaitGroup vs Mutex?
9. Why do we need context?
10. How does select work?
11. How do you implement a worker pool?
12. What is a semaphore?
13. What is a data race?
14. Explain happens-before.
15. Atomic vs Mutex?
16. What causes goroutine leaks?
17. How do you implement graceful shutdown?
18. How does sync.Once work?
19. What causes deadlocks?
20. How do you profile a Go application?

---

**Next:** [Part 9 — Go Internals & Performance](part-9-go-internals-and-performance.md)
