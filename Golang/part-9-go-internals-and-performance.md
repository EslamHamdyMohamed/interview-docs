# PART 9 — Go Internals & Performance
### Senior Golang Engineer Interview Preparation

At the senior level, interviewers expect you to understand what happens behind the Go code you write.

For example:
- Where does a variable get allocated: stack or heap?
- How does Go garbage collection work?
- How are slices implemented internally?
- How does escape analysis work?
- Why can interfaces sometimes cause allocations?
- How do you investigate high memory usage?

Let's cover these topics with practical examples.

---

## 1. What is the difference between Stack and Heap?

**Interviewer:** Explain stack vs heap memory in Go.

**Answer:**

Go uses two important memory allocation areas: stack and heap.

### Stack

The stack stores function call information and local variables whose lifetimes can be managed within the goroutine's stack.

Characteristics:
- Fast allocation and deallocation.
- Automatically managed.
- Each goroutine has its own stack.
- Goroutine stacks can grow and shrink.

Example:

```go
func calculate() int {
    x := 10
    y := 20

    return x + y
}
```

The compiler may keep `x` and `y` on the stack or optimize them away entirely.

### Heap

The heap stores objects whose lifetimes cannot safely be limited to a particular stack frame.

Characteristics:
- Shared across goroutines.
- Managed by the garbage collector.
- Allocation and collection can introduce overhead.

Example:

```go
type User struct {
    Name string
}

func createUser() *User {
    user := &User{
        Name: "Eslam",
    }

    return user
}
```

The `User` may escape to the heap because its pointer is returned.

### Comparison

| Feature | Stack | Heap |
|---|---|---|
| Ownership | Per goroutine | Shared memory |
| Allocation | Generally cheaper | Generally more expensive |
| Cleanup | Stack frame lifetime | Garbage collector |
| Growth | Grows dynamically | Managed by runtime |
| Typical usage | Local temporary data | Escaping objects |

**Senior-level follow-up: Is every pointer allocated on the heap?**

No.

Using a pointer does not automatically mean heap allocation.

The compiler uses escape analysis to determine whether an object can remain on the stack.

---

## 2. What is Escape Analysis?

**Interviewer:** Explain escape analysis in Go.

**Answer:**

Escape analysis is a compiler optimization that determines whether a variable can safely remain on the stack or must be allocated on the heap.

Example:

```go
func createUser() *User {
    user := User{
        Name: "Eslam",
    }

    return &user
}
```

The returned pointer outlives the function's stack frame, so the object generally escapes to the heap.

Another example:

```go
func calculate() int {
    value := 100
    return value
}
```

The variable can remain on the stack or be optimized into a register.

### How do you inspect escape analysis?

Use:

```bash
go build -gcflags="-m" .
```

For more detailed information:

```bash
go build -gcflags="-m=2" .
```

You may see output such as:

```text
moved to heap: user
```

### Why does escape analysis matter?

Heap allocations can increase:
- Garbage collection work.
- Memory consumption.
- Allocation latency.
- GC pressure.

**Senior-level follow-up: How do you reduce unnecessary allocations?**

- Avoid unnecessary object creation.
- Reuse buffers where appropriate.
- Avoid unnecessary conversions.
- Use efficient data structures.
- Preallocate slices when the expected size is known.
- Profile before optimizing.

Don't sacrifice readability based on assumptions about allocation behavior.

---

## 3. How does Garbage Collection work in Go?

**Interviewer:** Explain Go's garbage collector.

**Answer:**

Go uses an automatic garbage collector to reclaim heap memory that is no longer reachable by the application.

The garbage collector primarily uses a concurrent, non-generational, tri-color mark-and-sweep approach.

### How does it work?

There are three conceptual colors:

1. White: objects not yet identified as reachable.
2. Gray: objects identified as reachable but whose references haven't been fully scanned.
3. Black: reachable objects whose references have been scanned.

### GC phases

**1. Mark**

The GC identifies reachable objects starting from roots such as goroutine stacks and globals.

**2. Concurrent Mark**

The collector scans objects while the application continues running, using write barriers to preserve correctness.

**3. Mark Termination**

A brief stop-the-world phase completes marking work.

**4. Sweep**

Unreachable heap objects are made available for reuse.

### What is STW?

STW means Stop The World.

During certain GC phases, application goroutines are briefly paused.

Modern Go GC minimizes these pauses, but they aren't eliminated entirely.

### How do you control GC behavior?

The `GOGC` environment variable controls the target heap growth percentage that triggers a GC cycle.

Example:

```bash
GOGC=100
```

A value of 100 generally means the target heap size is approximately 100% larger than the live heap after the previous GC cycle, subject to the runtime's memory-limit and other controls.

You can also use `GOMEMLIMIT` to configure a soft memory limit.

**Senior-level follow-up: Should you disable GC for performance?**

Usually not.

Disabling GC can cause uncontrolled heap growth.

I would first investigate allocation rate, retained memory, object lifetimes, and GC metrics.

---

## 4. What is the difference between make and new?

**Interviewer:** Explain `make` vs `new`.

**Answer:**

Both allocate memory, but they serve different purposes.

### new()

Allocates zeroed memory and returns a pointer to the allocated value.

```go
user := new(User)
```

Equivalent conceptually to:

```go
user := &User{}
```

### make()

Initializes and returns a value of a slice, map, or channel.

```go
users := make([]User, 10)
```

```go
userMap := make(map[string]User)
```

```go
jobs := make(chan Job, 100)
```

### Comparison

| Feature | new | make |
|---|---|---|
| Returns | Pointer | Initialized value |
| Used with | Any type | Slice, map, channel |
| Purpose | Allocate zeroed memory | Initialize runtime-backed data structures |

**Senior-level follow-up: Can you use make with a struct?**

No.

`make` only works with slices, maps, and channels.

---

## 5. Explain how slices work internally.

**Interviewer:** What is a slice in Go?

**Answer:**

A slice is a descriptor that references an underlying array.

Conceptually, it contains three fields:

```go
type SliceHeader struct {
    Data unsafe.Pointer
    Len  int
    Cap  int
}
```

- Data: pointer to the underlying array.
- Len: number of accessible elements.
- Cap: capacity from the slice's starting position to the end of the underlying array.

Example:

```go
numbers := make([]int, 3, 5)
```

Conceptually:

```text
Underlying Array:
[0, 0, 0, _, _]

Slice:
Data -> Array
Len  = 3
Cap  = 5
```

### What happens when you append?

If capacity is sufficient, Go can reuse the existing underlying array.

```go
numbers := make([]int, 2, 5)

numbers = append(numbers, 10)
```

No new underlying array is required in this case.

If capacity is insufficient, Go allocates a new underlying array and copies existing elements.

```go
numbers := make([]int, 2, 2)

numbers = append(numbers, 10)
```

The underlying array must grow.

### Important interview question: Are slices passed by reference?

Not exactly.

Slices are passed by value, but the copied slice descriptor points to the same underlying array.

Example:

```go
func update(numbers []int) {
    numbers[0] = 100
}

func main() {
    numbers := []int{1, 2, 3}

    update(numbers)

    fmt.Println(numbers)
}
```

Output:

```text
[100 2 3]
```

The underlying array is shared.

However, if the function appends and triggers reallocation, the caller's slice descriptor doesn't automatically change.

**Senior-level follow-up: Why can append cause unexpected behavior?**

Because two slices can share the same underlying array.

Modifying one slice may affect another slice if their ranges overlap.

---

## 6. What is the difference between slice length and capacity?

**Interviewer:** Explain len and cap.

**Answer:**

Length is the number of elements currently accessible through the slice.

Capacity is the number of elements that can be accessed from the slice's starting position before requiring a new underlying array.

Example:

```go
numbers := make([]int, 3, 10)

fmt.Println(len(numbers)) // 3
fmt.Println(cap(numbers)) // 10
```

You can append up to seven additional elements before exceeding capacity.

**Senior-level follow-up: Why should we preallocate slices?**

If you know approximately how many elements you'll append, preallocation can reduce repeated allocations and copying.

```go
users := make([]User, 0, 1000)
```

This is particularly useful in data-processing and high-throughput applications.

---

## 7. How do maps work internally in Go?

**Interviewer:** Explain Go map internals.

**Answer:**

A map is a hash-based data structure that stores key-value pairs.

Conceptually, the map:

1. Calculates a hash from the key.
2. Uses the hash to determine where to search.
3. Checks candidate entries.
4. Retrieves or updates the associated value.

Modern Go implementations use a Swiss Table-inspired design, introduced in Go 1.24, with groups of slots and metadata to make lookups efficient.

### Example

```go
users := make(map[string]int)

users["eslam"] = 30
users["ahmed"] = 25

fmt.Println(users["eslam"])
```

### Important map properties

- Average lookup is approximately O(1).
- Map iteration order is unspecified.
- Maps are not safe for concurrent read/write access without synchronization.
- A missing key returns the zero value.

### What happens when a map grows?

The runtime may allocate additional storage and reorganize entries to maintain efficient access.

**Senior-level follow-up: Why can't you take the address of a map element?**

Because map storage can move or reorganize as the map grows.

A pointer to an element could become invalid.

If you need to modify a struct stored in a map, retrieve it, modify it, and assign it back.

```go
user := users["eslam"]
user.Age = 31
users["eslam"] = user
```

---

## 8. Are Go maps thread-safe?

**Interviewer:** Can multiple goroutines access a map?

**Answer:**

Concurrent reads are safe if there are no concurrent writes.

But concurrent reads and writes, or multiple concurrent writes, require synchronization.

Unsafe example:

```go
var users = make(map[string]int)

func updateUser() {
    users["eslam"] = 30
}
```

If multiple goroutines execute this concurrently, you can encounter a data race and potentially a runtime fatal error.

### Solution 1: Mutex

```go
type SafeMap struct {
    mu    sync.RWMutex
    users map[string]int
}

func (s *SafeMap) Set(key string, value int) {
    s.mu.Lock()
    defer s.mu.Unlock()

    s.users[key] = value
}

func (s *SafeMap) Get(key string) (int, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()

    value, ok := s.users[key]
    return value, ok
}
```

### Solution 2: sync.Map

```go
var users sync.Map

users.Store("eslam", 30)

value, ok := users.Load("eslam")
```

**Senior-level follow-up: When would you use sync.Map?**

It is useful for particular workloads, especially when entries are written once and read many times, or when goroutines access mostly disjoint key sets.

For ordinary maps with predictable access patterns, a regular map protected by a mutex is often simpler.

---

## 9. What are interfaces internally?

**Interviewer:** How are interfaces implemented in Go?

**Answer:**

An interface describes a set of methods.

A value satisfies an interface implicitly by implementing its required methods.

Example:

```go
type Animal interface {
    Speak() string
}

type Dog struct{}

func (Dog) Speak() string {
    return "Woof"
}
```

A `Dog` satisfies `Animal` without explicitly declaring that it implements the interface.

### Interface representation

Conceptually, a non-empty interface contains:

- A pointer to type/method metadata.
- A pointer to the underlying data.

An empty interface (`any`) uses a different internal representation.

### Important example

```go
var animal Animal

var dog *Dog

animal = dog

fmt.Println(animal == nil) // false
```

Why?

Because the interface contains:

```text
Dynamic Type: *Dog
Dynamic Value: nil
```

The interface itself is not nil.

### Correct nil check

If you need to detect a typed nil, you must inspect the dynamic value carefully. Often the best solution is to avoid returning typed nil pointers as interface values.

**Senior-level follow-up: What is the difference between an empty interface and a regular interface?**

An empty interface has no method requirements and can hold values of any type.

```go
var value any = 100
```

A regular interface defines behavior through methods.

---

## 10. What is type assertion and type switch?

**Interviewer:** How do you extract a concrete type from an interface?

**Answer:**

A type assertion checks whether an interface contains a specific concrete type.

Example:

```go
var value any = "hello"

text, ok := value.(string)

if ok {
    fmt.Println(text)
}
```

If you omit the second result and the assertion fails, the program panics.

### Type switch

Useful when handling multiple possible types.

```go
func printValue(value any) {
    switch v := value.(type) {
    case string:
        fmt.Println("String:", v)

    case int:
        fmt.Println("Integer:", v)

    case bool:
        fmt.Println("Boolean:", v)

    default:
        fmt.Println("Unknown type")
    }
}
```

**Senior-level follow-up: When should you avoid excessive type assertions?**

When they indicate that the design lacks a clear interface or domain abstraction.

Prefer explicit contracts and polymorphism when appropriate.

---

## 11. What is the difference between defer, panic, and recover?

**Interviewer:** Explain these three Go mechanisms.

**Answer:**

### defer

Schedules a function call to execute when the surrounding function returns.

```go
func readFile() {
    file, err := os.Open("data.txt")
    if err != nil {
        return
    }

    defer file.Close()

    // Process file.
}
```

### panic

Stops normal execution of the current goroutine and starts unwinding its call stack.

```go
func divide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }

    return a / b
}
```

### recover

Stops a panic from propagating further, but only when called directly from a deferred function in the same goroutine.

```go
func safeExecute() {
    defer func() {
        if r := recover(); r != nil {
            log.Println("Recovered:", r)
        }
    }()

    panic("unexpected error")
}
```

### Important behavior of defer

Deferred calls execute in last-in-first-out order.

```go
func main() {
    defer fmt.Println("First")
    defer fmt.Println("Second")
    defer fmt.Println("Third")
}
```

Output:

```text
Third
Second
First
```

**Senior-level follow-up: Should you use panic for normal error handling?**

No.

Use returned errors for expected failures.

Reserve panic for unrecoverable programmer errors or situations where normal execution cannot safely continue.

Also, recover only at appropriate boundaries, such as worker or request boundaries, and log sufficient diagnostic information.

---

## 12. What is reflection in Go?

**Interviewer:** What is reflection?

**Answer:**

Reflection allows a program to inspect and manipulate types and values at runtime.

Go provides the `reflect` package.

Example:

```go
func inspect(value any) {
    t := reflect.TypeOf(value)
    v := reflect.ValueOf(value)

    fmt.Println("Type:", t)
    fmt.Println("Value:", v)
}
```

Usage:

```go
inspect(100)
inspect("hello")
inspect(User{Name: "Eslam"})
```

### Common use cases

- Serialization libraries.
- Validation frameworks.
- Dependency injection frameworks.
- ORM libraries.
- Generic object inspection.

### Disadvantages

- Runtime overhead.
- More complex code.
- Possible runtime panics.
- Less compile-time safety.

**Senior-level follow-up: Should we use reflection everywhere to build flexible code?**

No.

Prefer normal interfaces and generics when they solve the problem.

Use reflection when runtime type inspection is genuinely necessary.

---

## 13. What are generics in Go?

**Interviewer:** Explain generics and why Go introduced them.

**Answer:**

Generics allow developers to write reusable functions and data structures that operate on multiple types while maintaining compile-time type safety.

Introduced in Go 1.18.

Before generics, we often used interfaces or duplicated code.

### Without generics

```go
func MaxInt(a, b int) int {
    if a > b {
        return a
    }
    return b
}

func MaxFloat(a, b float64) float64 {
    if a > b {
        return a
    }
    return b
}
```

### With generics

```go
type Number interface {
    ~int | ~int64 | ~float64
}

func Max[T Number](a, b T) T {
    if a > b {
        return a
    }

    return b
}
```

Usage:

```go
fmt.Println(Max(10, 20))
fmt.Println(Max(10.5, 20.5))
```

### What is a type constraint?

A type constraint defines which types are allowed as generic type arguments.

Example:

```go
type Number interface {
    ~int | ~int64 | ~float64
}
```

The `~` means the constraint also accepts types whose underlying type matches the specified type.

### Senior-level follow-up: Generics vs interfaces?

| Feature | Generics | Interfaces |
|---|---|---|
| Main purpose | Type-parameterized reusable code | Define behavior |
| Type safety | Compile-time | Runtime interface values |
| Polymorphism | Through type parameters | Through method sets |
| Typical use | Collections, algorithms | Service abstractions |

Generics don't replace interfaces.

For example, a repository abstraction is often better expressed through an interface.

---

## 14. What is struct memory alignment?

**Interviewer:** What is memory alignment in Go?

**Answer:**

Memory alignment means placing fields at memory addresses that satisfy the alignment requirements of their types.

Compilers may insert padding between struct fields to achieve proper alignment.

Example:

```go
type Example struct {
    A bool
    B int64
    C bool
}
```

Depending on the architecture and field layout, padding may be inserted.

A better arrangement can sometimes reduce memory consumption:

```go
type OptimizedExample struct {
    B int64
    A bool
    C bool
}
```

### Why does this matter?

If you create millions of struct instances, unnecessary padding can increase memory consumption.

### How do you inspect struct size?

```go
fmt.Println(
    unsafe.Sizeof(Example{}),
)
```

You can also inspect field alignment using:

```go
unsafe.Alignof(Example{})
```

**Senior-level follow-up: Should you always reorder struct fields to minimize memory?**

No.

Only do this when profiling identifies meaningful memory pressure.

Readability and maintainability remain important.

---

## 15. What is the difference between value receivers and pointer receivers?

**Interviewer:** Explain value and pointer receivers.

**Answer:**

A value receiver receives a copy of the struct.

A pointer receiver receives a pointer to the original struct.

### Value receiver

```go
type User struct {
    Name string
}

func (u User) SetName(name string) {
    u.Name = name
}
```

The original object isn't modified.

### Pointer receiver

```go
func (u *User) SetName(name string) {
    u.Name = name
}
```

Now the original object is modified.

### When should you use pointer receivers?

- When modifying the receiver.
- When copying the struct would be expensive.
- When maintaining consistency across the type's methods.
- When the type contains synchronization primitives that must not be copied.

**Senior-level follow-up: Can a value implement an interface that requires pointer-receiver methods?**

A pointer to the value can implement it, but the value itself generally cannot.

Example:

```go
type Speaker interface {
    Speak()
}

type Dog struct{}

func (d *Dog) Speak() {}

var d Dog

// var s Speaker = d  // Does not compile.
var s Speaker = &d    // Works.
```

---

## 16. What is the difference between bytes.Buffer and strings.Builder?

**Interviewer:** How do you build strings efficiently in Go?

**Answer:**

Both are useful for building data incrementally.

### strings.Builder

Designed specifically for efficient string construction.

```go
var builder strings.Builder

builder.WriteString("Hello")
builder.WriteString(" ")
builder.WriteString("World")

result := builder.String()
```

### bytes.Buffer

Provides a growable buffer for byte data and string data.

```go
var buffer bytes.Buffer

buffer.WriteString("Hello")
buffer.Write([]byte(" World"))

result := buffer.String()
```

### Comparison

| Feature | strings.Builder | bytes.Buffer |
|---|---|---|
| Primary purpose | String construction | Byte/string buffering |
| Write strings | Yes | Yes |
| Write bytes | Via Write | Yes |
| Read operations | Limited | Yes |
| Typical use | Building strings | General byte buffers |

**Senior-level follow-up: Why not concatenate strings repeatedly?**

Repeated concatenation can allocate and copy data many times.

For large or repeated string construction, a builder can reduce allocations.

---

## 17. What are Go benchmarks?

**Interviewer:** How do you measure whether your optimization improves performance?

**Answer:**

Go provides the built-in benchmarking framework in the `testing` package.

Example:

```go
func BenchmarkStringConcat(b *testing.B) {
    for i := 0; i < b.N; i++ {
        result := "hello" + " world"
        _ = result
    }
}
```

Run:

```bash
go test -bench=. -benchmem
```

Output includes:

- Operations per second.
- Time per operation.
- Bytes allocated per operation.
- Allocations per operation.

Example:

```text
BenchmarkExample-8
1000000
1200 ns/op
256 B/op
4 allocs/op
```

### What does benchmem show?

- `B/op`: bytes allocated per operation.
- `allocs/op`: allocations per operation.

**Senior-level follow-up: Why should benchmarks be realistic?**

Because synthetic benchmarks may not reflect production behavior.

You should consider:

- Realistic input sizes.
- Concurrency.
- CPU characteristics.
- Allocation patterns.
- I/O dependencies.
- Cache behavior.

---

## 18. How do you optimize a Go application with high memory usage?

**Interviewer:** Your production service uses 4 GB of RAM. What do you do?

**Answer:**

I wouldn't immediately assume there's a memory leak.

I'd investigate systematically.

### Step 1: Inspect memory metrics

Monitor:

- Heap allocation.
- Heap in-use memory.
- Heap objects.
- Total allocations.
- GC frequency.
- Goroutine count.

### Step 2: Capture heap profiles

Use:

```bash
go tool pprof http://localhost:6060/debug/pprof/heap
```

Then:

```text
top
```

This helps identify functions responsible for significant memory allocation or retention.

### Step 3: Investigate common causes

- Unbounded caches.
- Large maps.
- Goroutine leaks.
- Large buffers.
- Memory retained by slices.
- Excessive allocations.
- Long-lived references.

### Step 4: Optimize

- Add cache limits and eviction.
- Reuse buffers where justified.
- Reduce unnecessary allocations.
- Stream large files instead of loading everything into memory.
- Release references when no longer needed.

### Step 5: Measure again

Compare memory usage and application performance before and after optimization.

**Senior-level follow-up: What's the difference between allocated memory and live heap memory?**

Allocated memory measures memory allocated over time or currently allocated, depending on the metric.

Live heap memory represents memory that remains reachable and hasn't been reclaimed.

A high allocation rate doesn't necessarily mean a memory leak.

---

## 19. What is the difference between memory leak and goroutine leak?

**Interviewer:** Explain the difference.

**Answer:**

A memory leak occurs when memory that is no longer useful remains reachable and cannot be reclaimed.

A goroutine leak occurs when goroutines remain blocked or running even though they are no longer needed.

Example of a goroutine leak:

```go
func startWorker() {
    ch := make(chan int)

    go func() {
        <-ch
    }()
}
```

Nobody sends to the channel, so the goroutine remains blocked.

The goroutine itself consumes resources and can also retain references to other objects.

**Senior-level follow-up: Can a goroutine leak cause a memory leak?**

Yes.

A leaked goroutine may retain references to large objects, preventing garbage collection.

---

## 20. How do you investigate high CPU usage in Go?

**Interviewer:** Your Go application CPU reaches 100%. How do you investigate?

**Answer:**

I'd use CPU profiling.

### Step 1: Capture a CPU profile

```bash
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

### Step 2: Inspect hot functions

```text
top
```

### Step 3: Visualize the call graph

```text
web
```

### Step 4: Identify common causes

- Expensive loops.
- Excessive JSON serialization.
- Regular expressions.
- Cryptographic operations.
- Excessive garbage collection.
- Lock contention.
- Inefficient algorithms.

### Step 5: Optimize and benchmark

I'd optimize the most expensive operations and compare CPU consumption, latency, and throughput.

**Senior-level follow-up: What if CPU is low but API latency is high?**

Then the bottleneck may be waiting rather than computation.

I'd investigate:

- Database query latency.
- Network calls.
- Connection pool waits.
- Mutex contention.
- Channel blocking.
- External service latency.

---

# Practical Production Scenarios

## Scenario 1: Your application allocates millions of objects per second.

What would you investigate?

**Answer:**

I'd inspect allocation profiles, identify hot allocation paths, reduce unnecessary object creation, preallocate collections where appropriate, and benchmark changes.

## Scenario 2: Your cache consumes all available memory.

What would you do?

**Answer:**

I'd introduce bounded cache capacity, eviction policies, TTL, and memory monitoring.

I would also inspect whether cached objects retain unnecessary references.

## Scenario 3: Your Go application has frequent GC cycles.

What would you investigate?

**Answer:**

- Allocation rate.
- Heap growth.
- Object lifetime.
- Large temporary allocations.
- Memory retention.
- `GOGC` and `GOMEMLIMIT` configuration.

## Scenario 4: Your service has high latency despite low CPU.

What would you investigate?

**Answer:**

- Network latency.
- Database waits.
- Lock contention.
- Connection pool exhaustion.
- External API calls.
- Blocked goroutines.

## Scenario 5: You want to optimize a high-throughput JSON API.

What would you investigate?

**Answer:**

- JSON serialization costs.
- Payload size.
- Unnecessary fields.
- Allocation count.
- Buffer reuse.
- Response compression overhead.
- CPU profiling results.

---

# Quick Interview Assessment

Try answering these without looking back.

1. Stack vs heap?
2. What is escape analysis?
3. How does Go GC work?
4. What is STW?
5. GOGC vs GOMEMLIMIT?
6. make vs new?
7. How are slices implemented?
8. Why can append allocate a new array?
9. How do Go maps work internally?
10. Are Go maps thread-safe?
11. How are interfaces represented internally?
12. What is a typed nil?
13. Reflection vs generics?
14. What are defer, panic, and recover?
15. What is struct memory alignment?
16. Value receiver vs pointer receiver?
17. strings.Builder vs bytes.Buffer?
18. How do you benchmark Go code?
19. How do you investigate high memory usage?
20. How do you investigate high CPU usage?
