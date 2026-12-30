# PART 3 — Go Concurrency

**25 Senior Golang Interview Questions & Answers**

This is one of the highest-value topics for senior Go backend interviews.

Concurrency is one of Go's biggest strengths. For a senior interview, knowing how to launch goroutines is not enough. You must understand coordination, synchronization, cancellation, memory safety, deadlocks, and performance tradeoffs.

## 1. What is the difference between concurrency and parallelism?

**Answer as a candidate:**

Concurrency is the ability to structure a program so that multiple tasks can progress independently and overlap in execution.

Parallelism is when multiple tasks are actually executing simultaneously on different CPU cores.

Concurrency is about managing multiple tasks. Parallelism is about executing tasks at the same time.

Go supports concurrency using goroutines, channels, synchronization primitives, and the runtime scheduler. Those goroutines can execute in parallel when the runtime and available CPU resources permit.

**Senior follow-up: Can a program be concurrent but not parallel?**

Yes. For example, multiple goroutines can be scheduled on a single execution thread, taking turns progressing. The program is concurrent, but not necessarily executing multiple goroutines simultaneously.

---

## 2. What is a goroutine?

**Answer as a candidate:**

A goroutine is a lightweight execution unit managed by the Go runtime.

Unlike traditional OS threads, goroutines have relatively small initial stacks that can grow as needed, and the Go runtime schedules goroutines onto OS threads.

We can start a goroutine using the `go` keyword.

```go
func main() {
    go doWork()

    time.Sleep(time.Second)
}

func doWork() {
    fmt.Println("Working")
}
```

Goroutines are cheaper than creating one OS thread per task in many workloads, which allows Go applications to handle large numbers of concurrent tasks.

**Senior follow-up: Does creating a goroutine guarantee it will execute?**

No. The goroutine is scheduled by the runtime, and its execution depends on the program's lifecycle and scheduling.

If `main` returns, the process exits, even if other goroutines are still running.

---

## 3. How does the Go scheduler work?

**Answer as a candidate:**

Go uses a runtime scheduler to manage goroutines and execute them on OS threads.

Its scheduler is commonly described using the GMP model:

- **G — Goroutine:** The execution unit.
- **M — Machine:** An OS thread.
- **P — Processor:** A runtime resource required for an M to execute Go code.

The P maintains scheduling resources, including a local runnable goroutine queue. The runtime also has global scheduling mechanisms.

The scheduler distributes runnable goroutines across available Ms, which execute Go code while holding a P.

### What is the role of each?

| Component | Role |
|--------|--------|
| G | Goroutine |
| M | OS thread |
| P | Scheduling resources needed to execute Go code |

**Senior follow-up: What happens when an M blocks in certain system calls?**

The runtime can detach the P from the blocked M and allow another M to continue executing goroutines using that P.

The runtime manages this transition so that other runnable goroutines can continue progressing.

The exact runtime behavior depends on the blocking operation.

---

## 4. What is `GOMAXPROCS`?

**Answer as a candidate:**

`GOMAXPROCS` controls the maximum number of CPUs that can execute Go code simultaneously.

It effectively determines how many Ps are available to execute Go code in parallel.

```go
runtime.GOMAXPROCS(4)
```

Or through the environment:

```bash
GOMAXPROCS=4
```

It doesn't limit the total number of goroutines. We can have thousands of goroutines with a much smaller number of Ps.

**Senior follow-up: Is `GOMAXPROCS` the same as the number of goroutines?**

No. `GOMAXPROCS` controls parallel execution capacity, not the number of goroutines.

Modern Go versions can account for CPU availability and container CPU limits when determining the default value. The precise behavior depends on the Go version and runtime configuration.

---

## 5. What is the difference between a goroutine and an OS thread?

**Answer as a candidate:**

A goroutine is managed by the Go runtime, while an OS thread is managed by the operating system.

| Goroutine | OS Thread |
|--------|--------|
| Managed by Go runtime | Managed by OS |
| Relatively small initial stack | OS-managed stack |
| Can be multiplexed onto OS threads | OS scheduling entity |
| Many goroutines can share fewer threads | Thread creation has greater overhead in many cases |

Go multiplexes goroutines onto OS threads to reduce the cost of managing concurrent workloads.

**Senior follow-up: Can one goroutine block an entire Go program?**

Not necessarily. If one goroutine blocks, the runtime can often schedule other goroutines.

However, if the application has deadlocked or all useful work is blocked, the program may stop progressing. Certain blocking situations can also affect runtime resources and throughput.

---

## 6. What are channels in Go?

**Answer as a candidate:**

Channels are typed communication mechanisms that allow goroutines to exchange values and synchronize execution.

```go
ch := make(chan int)

go func() {
    ch <- 10
}()

value := <-ch

fmt.Println(value)
```

Channels are useful for:

- Communication between goroutines.
- Synchronizing tasks.
- Transferring ownership of data.
- Coordinating pipelines.

Go's concurrency philosophy often encourages communication through channels instead of sharing mutable state directly, though mutexes are also appropriate in many situations.

---

## 7. What is the difference between buffered and unbuffered channels?

**Answer as a candidate:**

An unbuffered channel requires sender and receiver synchronization. A send generally blocks until a receiver is ready to receive, and a receive blocks until a sender is ready to send.

A buffered channel allows a sender to place values into the channel buffer without a receiver immediately receiving them, until the buffer is full.

### Unbuffered

```go
ch := make(chan int)

go func() {
    ch <- 10
}()

value := <-ch
```

### Buffered

```go
ch := make(chan int, 2)

ch <- 10
ch <- 20

fmt.Println(<-ch)
fmt.Println(<-ch)
```

### Comparison

|  | Unbuffered | Buffered |
|--------|--------|--------|
| Capacity | 0 | Specified capacity |
| Send behavior | Synchronizes with receiver | Blocks when buffer is full |
| Receive behavior | Synchronizes with sender | Blocks when buffer is empty |
| Synchronization | Direct handoff | Buffer-dependent |

**Senior follow-up: Does a buffered channel eliminate synchronization?**

No. It still synchronizes sender and receiver operations according to the Go memory model. It simply allows some sends and receives to proceed without waiting for an immediate counterpart.

---

## 8. What happens when you send to a nil channel?

**Answer as a candidate:**

A send or receive operation on a nil channel blocks forever.

```go
var ch chan int

ch <- 10 // Blocks forever
```

Similarly:

```go
var ch chan int

value := <-ch // Blocks forever
```

This is useful to understand because nil channels can be used intentionally in `select` statements to disable a case, but accidental nil channels can cause deadlocks.

**Senior follow-up: What happens if you close a nil channel?**

It panics.

---

## 9. What happens when you close a channel?

**Answer as a candidate:**

Closing a channel indicates that no more values will be sent through it.

```go
ch := make(chan int, 2)

ch <- 1
ch <- 2

close(ch)

fmt.Println(<-ch) // 1
fmt.Println(<-ch) // 2
fmt.Println(<-ch) // 0
```

Receiving from a closed channel returns buffered values first, then the zero value for the channel's element type.

The comma-ok form allows us to distinguish a closed channel from a received zero value.

```go
value, ok := <-ch

if !ok {
    fmt.Println("Channel closed")
}
```

**Senior follow-up: Who should close a channel?**

Generally, the goroutine responsible for sending values and knowing that no more values will be sent should close the channel.

Receivers usually shouldn't close channels.

---

## 10. What happens if you send to a closed channel?

**Answer as a candidate:**

Sending to a closed channel causes a panic.

```go
ch := make(chan int)

close(ch)

ch <- 10 // Panic
```

Receiving from a closed channel is allowed.

Closing an already closed channel also causes a panic.

**Senior follow-up: How do you avoid closing a channel twice?**

Design the channel ownership and lifecycle clearly. Avoid having multiple independent goroutines responsible for closing the same channel.

When necessary, use synchronization or `sync.Once`, but `sync.Once` alone doesn't solve all channel lifecycle coordination problems.

---

## 11. What is a deadlock?

**Answer as a candidate:**

A deadlock occurs when goroutines are unable to make progress because they are waiting on resources or conditions that can never be satisfied.

### Example

```go
func main() {
    ch := make(chan int)

    ch <- 10

    fmt.Println("Done")
}
```

This deadlocks because the unbuffered channel has no receiver.

### Another example

```go
func main() {
    var mu sync.Mutex

    mu.Lock()
    mu.Lock()
}
```

The second lock attempt blocks because the same goroutine already holds the mutex.

Go mutexes are not reentrant.

### How do you prevent deadlocks?

- Establish consistent lock ordering.
- Avoid holding locks unnecessarily.
- Avoid waiting on channels while holding unrelated locks.
- Ensure blocked operations have a way to complete.
- Use timeouts and cancellation where appropriate.
- Analyze resource dependencies.

**Senior follow-up: Does Go detect every deadlock?**

No.

The runtime detects some situations where the entire program is deadlocked, but it cannot detect every logical deadlock, particularly when other goroutines remain active or the deadlock involves external resources.

---

## 12. What is a race condition?

**Answer as a candidate:**

A race condition occurs when the behavior of a program depends on the timing or interleaving of concurrent operations.

A data race is a specific kind of race condition in which concurrent accesses to the same memory location occur without appropriate synchronization, and at least one access is a write.

### Example

```go
var counter int

func increment() {
    counter++
}
```

If multiple goroutines execute `increment()` concurrently, they can race.

The operation `counter++` is not atomic. It involves reading, modifying, and writing.

### How do you fix it?

Using a mutex:

```go
var (
    counter int
    mu      sync.Mutex
)

func increment() {
    mu.Lock()
    defer mu.Unlock()

    counter++
}
```

Or using an atomic operation where appropriate.

**Senior follow-up: Is every race condition a data race?**

No. A race condition can occur without a data race. For example, a concurrent algorithm may use correctly synchronized operations but still produce an incorrect result due to timing-dependent logic.

---

## 13. What is the difference between `Mutex` and `RWMutex`?

**Answer as a candidate:**

`sync.Mutex` allows only one goroutine at a time to hold the lock.

`sync.RWMutex` supports multiple concurrent readers or one writer at a time.

### Mutex

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Get() int {
    c.mu.Lock()
    defer c.mu.Unlock()

    return c.value
}
```

### RWMutex

```go
type Counter struct {
    mu    sync.RWMutex
    value int
}

func (c *Counter) Get() int {
    c.mu.RLock()
    defer c.mu.RUnlock()

    return c.value
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()

    c.value++
}
```

|  | Mutex | RWMutex |
|--------|--------|--------|
| Concurrent readers | No | Yes |
| Concurrent writers | No | No |
| Reader locking | `Lock` | `RLock` |
| Writer locking | `Lock` | `Lock` |
| Complexity | Simpler | More complex |

**Senior follow-up: Is RWMutex always faster?**

No.

RWMutex may help when there is substantial concurrent read activity and writes are relatively infrequent, but its overhead can outweigh its benefits in some workloads.

I would benchmark before choosing it.

---

## 14. What is `sync.WaitGroup`?

**Answer as a candidate:**

`sync.WaitGroup` allows us to wait until a group of goroutines completes.

```go
func main() {
    var wg sync.WaitGroup

    for i := 0; i < 3; i++ {
        wg.Add(1)

        go func(i int) {
            defer wg.Done()

            fmt.Println(i)
        }(i)
    }

    wg.Wait()
}
```

- `Add()` increments the counter.
- `Done()` decrements the counter.
- `Wait()` blocks until the counter reaches zero.

**Senior follow-up: What are common WaitGroup mistakes?**

- Calling `Add()` after `Wait()` has begun when the counter is zero and the lifecycle is not correctly coordinated.
- Forgetting `Done()`.
- Calling `Done()` more times than expected.
- Copying a WaitGroup after use.
- Using a WaitGroup when error propagation or cancellation is also required.

In modern Go versions, `WaitGroup.Go` is available in Go 1.25, which can simplify starting tracked goroutines. Its function must not panic.

---

## 15. What is `select` in Go?

**Answer as a candidate:**

`select` allows a goroutine to wait on multiple channel operations.

```go
select {
case value := <-ch1:
    fmt.Println(value)

case value := <-ch2:
    fmt.Println(value)

default:
    fmt.Println("No channel operation ready")
}
```

It is useful for:

- Handling multiple channels.
- Timeouts.
- Cancellation.
- Coordinating concurrent tasks.
- Non-blocking channel operations.

**Senior follow-up: If multiple select cases are ready, which one executes?**

The runtime chooses one of the ready cases using pseudo-random selection, rather than guaranteeing a particular priority.

---

## 16. How do you implement a timeout using `select`?

**Answer as a candidate:**

I can use a timeout channel with `time.After`.

```go
select {
case result := <-resultCh:
    fmt.Println(result)

case <-time.After(2 * time.Second):
    fmt.Println("Timeout")
}
```

However, for request-scoped operations, I usually prefer using a context with a deadline or timeout when the operation supports context cancellation.

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    2*time.Second,
)
defer cancel()
```

This allows the timeout to propagate to downstream operations.

**Senior follow-up: Does a timeout guarantee that the underlying operation stops?**

No.

The operation must support cancellation and cooperate with the context. Otherwise, it may continue running after the caller times out.

---

## 17. What is `context.Context`, and why is it important?

**Answer as a candidate:**

`context.Context` is used to propagate cancellation signals, deadlines, timeouts, and request-scoped values across API boundaries and goroutines.

It's particularly important in backend systems because requests often involve multiple downstream services, database queries, and asynchronous operations.

```go
func FetchUser(ctx context.Context, id int) (*User, error) {
    // Perform operation with ctx
    return nil, nil
}
```

### Context supports:

- Cancellation.
- Deadlines.
- Timeouts.
- Request-scoped values.

### Example

```go
ctx, cancel := context.WithTimeout(
    context.Background(),
    3*time.Second,
)
defer cancel()

var user User
err := db.QueryRowContext(ctx, query, id).Scan(&user.ID, &user.Name)
```

**Senior follow-up: Why shouldn't you pass context as a struct field?**

Context is generally intended to be passed explicitly to the operations that need it, usually as the first argument.

Storing it in a struct can obscure lifecycle and cancellation behavior.

**Senior follow-up: Should context be used to pass all application data?**

No.

Context values should be reserved for request-scoped data that crosses API boundaries, such as trace identifiers or certain authentication-related metadata. They should not replace normal function parameters.

---

## 18. What is the difference between `context.Background()` and `context.TODO()`?

**Answer as a candidate:**

Both return empty contexts that have no deadline, cancellation, or values.

- `context.Background()` is generally used as the root context for application initialization or main execution.
- `context.TODO()` is a placeholder when the appropriate context hasn't yet been determined or wired in.

Neither should generally be used as a substitute for the incoming request context in request-scoped work.

---

## 19. What are atomic operations in Go?

**Answer as a candidate:**

Atomic operations allow us to perform specific operations on shared variables without using a mutex, in a way that prevents the operation from being interrupted by conflicting concurrent accesses to that variable.

Go provides atomic operations through the `sync/atomic` package.

```go
var counter atomic.Int64

func increment() {
    counter.Add(1)
}

func get() int64 {
    return counter.Load()
}
```

Atomic operations are useful for:

- Counters.
- Flags.
- Simple shared state.
- Certain lock-free algorithms.

**Senior follow-up: Are atomics always better than mutexes?**

No.

Atomics are useful for simple operations, but mutexes can be easier to reason about when managing multiple related values or more complex state transitions.

Atomics do not automatically make an entire multi-variable operation safe.

---

## 20. What is a worker pool?

**Answer as a candidate:**

A worker pool is a concurrency pattern where we create a fixed number of workers that process tasks from a shared queue, usually a channel.

It allows us to control concurrency and avoid creating an unlimited number of goroutines.

### Example

```go
package main

import (
    "fmt"
    "sync"
)

func worker(id int, jobs <-chan int, wg *sync.WaitGroup) {
    defer wg.Done()

    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
    }
}

func main() {
    jobs := make(chan int, 10)

    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)
        go worker(i, jobs, &wg)
    }

    for i := 1; i <= 10; i++ {
        jobs <- i
    }

    close(jobs)
    wg.Wait()
}
```

### Why use a worker pool?

- Limit concurrency.
- Control resource consumption.
- Apply backpressure.
- Reuse workers.
- Avoid uncontrolled goroutine creation.

**Senior follow-up: What happens if the job queue is full?**

The producer blocks until capacity becomes available, unless we use a different admission strategy. This naturally provides backpressure.

In production, I might use bounded queues, cancellation, timeouts, rejection policies, or separate pools for different workloads.

---

## 21. What is the fan-out/fan-in pattern?

**Answer as a candidate:**

Fan-out means distributing work across multiple goroutines.

Fan-in means collecting results from multiple goroutines into a single channel or consumer.

### Example

```go
package main

import (
    "sync"
)

func worker(input <-chan int, output chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()

    for value := range input {
        output <- value * 2
    }
}

func main() {
    input := make(chan int)
    output := make(chan int)

    var wg sync.WaitGroup

    for i := 0; i < 3; i++ {
        wg.Add(1)
        go worker(input, output, &wg)
    }

    go func() {
        for i := 1; i <= 10; i++ {
            input <- i
        }

        close(input)
    }()

    go func() {
        wg.Wait()
        close(output)
    }()

    for value := range output {
        println(value)
    }
}
```

**Senior follow-up: What can go wrong in this design?**

- Unbounded or poorly controlled concurrency.
- Blocked senders or receivers.
- Missing channel closure.
- Goroutine leaks.
- Lack of cancellation.
- Lack of error propagation.
- Excessive resource usage.

A production implementation would typically incorporate context cancellation and a clear error-handling strategy.

---

## 22. What is the difference between concurrency-safe and thread-safe?

**Answer as a candidate:**

In Go, concurrency-safe generally means that an object or operation can be accessed concurrently by multiple goroutines without causing incorrect behavior under its documented usage.

Thread-safe is a broader term traditionally used for safe concurrent access across threads.

Go's goroutines execute on OS threads, so the concepts overlap significantly.

A concurrent-safe implementation may use:

- Mutexes.
- RWMutexes.
- Atomics.
- Channels.
- Immutable data.
- Carefully designed ownership.

**Senior follow-up: Is a function thread-safe just because it doesn't use global variables?**

Not necessarily.

It may access shared state through its arguments, closures, external resources, or dependencies.

Concurrency safety depends on all relevant state and interactions.

---

## 23. How do you detect race conditions in Go?

**Answer as a candidate:**

Go provides the race detector.

I can run:

```bash
go test -race ./...
```

Or:

```bash
go run -race main.go
```

The race detector identifies data races that occur during the execution of the instrumented program.

It's especially useful for:

- Tests.
- Concurrent data structures.
- Background workers.
- Shared caches.
- Request handlers.

**Senior follow-up: Does the race detector prove that my program is race-free?**

No.

It detects races that occur during the execution paths exercised by the instrumented program. It doesn't guarantee that untested paths are race-free.

---

## 24. How do you avoid goroutine leaks?

**Answer as a candidate:**

I design every goroutine with a clear lifecycle and termination condition.

For example, using context cancellation:

```go
func worker(ctx context.Context, jobs <-chan int) {
    for {
        select {
        case <-ctx.Done():
            return

        case job, ok := <-jobs:
            if !ok {
                return
            }

            process(job)
        }
    }
}
```

### My approach

- Every goroutine should have a defined owner.
- Every goroutine should have an exit condition.
- Use context cancellation.
- Avoid indefinitely blocking sends or receives.
- Use bounded concurrency.
- Avoid spawning goroutines without lifecycle management.
- Monitor goroutine count and stack profiles.

**Senior follow-up: Is context cancellation sufficient to prevent leaks?**

No.

The goroutine must actually observe and respond to cancellation. If it's stuck in an operation that doesn't support cancellation, the context alone cannot stop it.

---

## 25. How would you design a concurrent HTTP request processor in Go?

**Answer as a candidate:**

I would start by defining the workload, its resource constraints, and its failure behavior.

For example, if an API receives a batch of 1,000 requests that must be processed concurrently, I wouldn't necessarily launch 1,000 goroutines without limits.

I'd use a bounded concurrency model.

```text
              HTTP Request
            (batch of tasks)
                   |
                   v
           Bounded Job Queue
  (controls admission and backpressure)
                   |
     +---------+---+-----+---------+
     |         |         |         |
     v         v         v         v
 Worker 1  Worker 2  Worker 3 ... Worker N
     |         |         |         |
     +---------+---+-----+---------+
                   |
                   v
           Result Collection
   (errors, results and completion)
```

### My design considerations

1. **Bounded concurrency:** Avoid overwhelming databases and downstream services.

2. **Context cancellation:** Allow processing to stop when the request is canceled or a deadline expires.

3. **Backpressure:** Define what happens when the queue is full.

4. **Error handling:** Decide whether errors stop the entire batch or only individual tasks.

5. **Timeouts:** Define timeouts for downstream requests.

6. **Observability:** Measure throughput, queue depth, task duration, failures, and concurrency.

7. **Resource management:** Avoid uncontrolled memory, CPU, database connection, and downstream consumption.

8. **Reliability:** If the work must survive process restarts, I would consider a durable job queue instead of an in-memory channel.

**Senior follow-up: Would you use goroutines or a message broker?**

It depends on the workload.

- Goroutines and channels are appropriate for in-process concurrent work where the lifecycle is tied to the process.
- A message broker or durable queue is more appropriate when jobs need persistence, retry policies, distribution across instances, independent consumers, or recovery after process failures.

---

# Concurrency Quick Revision Sheet

| Topic | Key thing to remember |
|--------|--------|
| Concurrency | Managing multiple tasks |
| Parallelism | Simultaneous execution |
| Goroutine | Lightweight runtime-managed execution unit |
| GMP | G, M, P scheduler model |
| GOMAXPROCS | Maximum CPUs executing Go code simultaneously |
| Channel | Communication and synchronization |
| Buffered channel | Allows queued sends up to capacity |
| Unbuffered channel | Sender and receiver synchronize |
| Nil channel | Send/receive block forever |
| Closed channel | No more sends; receivers can drain |
| Deadlock | Tasks cannot make progress |
| Data race | Unsynchronized conflicting accesses |
| Mutex | Exclusive access |
| RWMutex | Concurrent readers or exclusive writer |
| WaitGroup | Wait for goroutines to finish |
| Select | Wait on multiple channel operations |
| Context | Cancellation, deadlines, values |
| Atomic | Synchronization for specific atomic operations |
| Worker pool | Bounded concurrency |
| Fan-out/Fan-in | Distribute work and aggregate results |
| Race detector | `go test -race` |
| Goroutine leak | Goroutines that fail to terminate |

---

**Next:** [Part 4 — Runtime & Advanced Internals](part-4-runtime-and-advanced-internals.md)
