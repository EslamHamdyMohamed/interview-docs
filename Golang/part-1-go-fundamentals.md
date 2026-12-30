# Senior Golang Engineer — Interview Master Guide

Interview questions for Senior Golang Backend Engineer roles, with answers written the way a candidate would give them, code examples, and senior-level follow-ups. Don't just memorize the answers; understand the reasoning behind them.

## Roadmap

| Part | Topic | Questions |
|---|---|---|
| 1 | [Go Fundamentals](part-1-go-fundamentals.md) | 20 |
| 2 | [Memory Management & Internals](part-2-memory-management-and-internals.md) | 15 |
| 3 | [Concurrency](part-3-concurrency.md) | 25 |
| 4 | [Runtime & Advanced Internals](part-4-runtime-and-advanced-internals.md) | 25 |
| 5 | [Advanced Go Programming](part-5-advanced-go-programming.md) | 25 |
| 6 | [Testing & Production Engineering](part-6-testing-and-production-engineering.md) | 25 |
| 7 | [Backend Architecture & Microservices](part-7-backend-architecture-and-microservices.md) | 30 |
| 8 | [Go Concurrency Deep Dive](part-8-go-concurrency-deep-dive.md) | 20 |
| 9 | [Go Internals & Performance](part-9-go-internals-and-performance.md) | 20 |
| | **Total** | **205** |

---

# PART 1 — Go Fundamentals

## 1. What are the main features of Go?

**Interviewer:** Why would you choose Go over other programming languages?

**Answer as a candidate:**

Go is a statically typed, compiled programming language designed for simplicity, performance, and concurrency.

Its main features include:

1. Goroutines and channels for concurrency.
2. Garbage collection for automatic memory management.
3. Fast compilation.
4. Strong static typing.
5. Interfaces for abstraction and composition.
6. Built-in testing and benchmarking tools.
7. Excellent standard library, especially for networking and HTTP.
8. Cross-platform compilation.

I particularly prefer Go for backend systems and microservices because it provides a good balance between performance, simplicity, and operational efficiency.

**Senior follow-up: Why is Go suitable for microservices?**

Because it produces standalone binaries, has relatively low resource overhead, provides efficient concurrency, and has excellent support for HTTP, gRPC, and networking.

---

## 2. What is the difference between `var`, `:=`, and `const`?

**Answer:**

- `var` declares a variable, with or without an initial value.
- `:=` declares and initializes a variable using type inference. It can only be used inside functions.
- `const` declares a compile-time constant.

```go
var age int = 25

name := "Eslam"

const maxRetries = 3
```

**Follow-up: Can you declare a variable using `:=` outside a function?**

No. Short variable declarations are only allowed inside function bodies.

**Follow-up: Can a constant be a struct or slice?**

No. Go constants can only represent constant values such as booleans, strings, and numeric values.

---

## 3. What is the difference between an array and a slice?

**Answer:**

An array has a fixed length, and its length is part of its type.

A slice is a dynamically sized view over an underlying array.

```go
arr := [3]int{1, 2, 3}

slice := []int{1, 2, 3}
```

The important differences:

| Feature | Array | Slice |
|--------|--------|--------|
| Length | Fixed | Dynamic |
| Type | Includes length | Does not include length |
| Memory | Stores elements | References underlying array |
| Passing | Copies array value | Copies slice descriptor |
| Common usage | Fixed-size data | Collections |

**Senior follow-up: What does a slice contain internally?**

A slice is a descriptor containing three things:

1. Pointer to the underlying array.
2. Length.
3. Capacity.

Conceptually:

```go
type SliceHeader struct {
    Data uintptr
    Len  int
    Cap  int
}
```

This is a conceptual representation, not a type you should use to manipulate slices.

---

## 4. What is the difference between `len()` and `cap()`?

**Answer:**

- `len()` returns the number of elements currently in a slice.
- `cap()` returns the maximum number of elements the slice can contain before requiring a new underlying array.

```go
numbers := make([]int, 3, 5)

fmt.Println(len(numbers)) // 3
fmt.Println(cap(numbers)) // 5
```

**Follow-up: What happens when you append beyond capacity?**

Go allocates a new underlying array, copies the existing elements, and returns a new slice descriptor.

The previous slice still references its original underlying array.

Important: Go does not guarantee a fixed capacity growth factor.

---

## 5. What is the difference between `make()` and `new()`?

**Answer:**

Both allocate memory, but they have different purposes.

`new(T)` allocates zeroed memory for a value of type T and returns a pointer to it.

`make()` is specifically used to initialize slices, maps, and channels.

```go
// new
p := new(int)
fmt.Println(*p) // 0

// make
s := make([]int, 5)
m := make(map[string]int)
ch := make(chan int, 10)
```

**Senior follow-up: Why can't we use `new()` to create a usable map?**

You can allocate a map variable using `new`, but the resulting pointer points to a nil map. A nil map cannot accept writes.

```go
m := new(map[string]int)

// This panics:
// (*m)["age"] = 25

*m = make(map[string]int)
(*m)["age"] = 25
```

---

## 6. What is the difference between a nil slice and an empty slice?

**Answer:**

A nil slice has no underlying array and has a nil slice descriptor.

An empty slice has zero elements but may have an underlying array.

```go
var a []int

b := []int{}

fmt.Println(a == nil) // true
fmt.Println(b == nil) // false

fmt.Println(len(a)) // 0
fmt.Println(len(b)) // 0
```

Both can be appended to.

**Senior follow-up: Why does this matter in APIs?**

Because JSON serialization can produce different results.

```go
var a []int
b := []int{}

jsonA, _ := json.Marshal(a)
jsonB, _ := json.Marshal(b)

fmt.Println(string(jsonA)) // null
fmt.Println(string(jsonB)) // []
```

This difference can matter when designing API contracts.

---

## 7. What is the difference between a pointer and a value?

**Answer:**

A value variable stores its value directly.

A pointer stores the memory address of another value.

```go
x := 10

p := &x

*p = 20

fmt.Println(x) // 20
```

Pointers allow us to modify the original value without copying the entire object.

They are also useful when:

- Working with large structs.
- Representing optional values using nil.
- Sharing mutable state.
- Implementing methods that modify receivers.

**Senior follow-up: Does Go support pointer arithmetic?**

No. Go intentionally does not provide general pointer arithmetic because it can introduce memory safety issues.

---

## 8. What is the difference between a struct and a class?

**Answer:**

Go doesn't have traditional classes or class-based inheritance.

Instead, it uses structs to group data and methods to define behavior.

```go
type User struct {
    ID   int
    Name string
}

func (u *User) UpdateName(name string) {
    u.Name = name
}
```

Go favors composition over inheritance.

We can reuse behavior through struct embedding and interfaces rather than extending classes.

---

## 9. What is the difference between value receivers and pointer receivers?

**Answer:**

A value receiver operates on a copy of the receiver.

A pointer receiver operates on the original object through its pointer.

```go
type User struct {
    Name string
}

func (u User) ChangeName(name string) {
    u.Name = name
}

func (u *User) UpdateName(name string) {
    u.Name = name
}
```

Example:

```go
user := User{Name: "Ali"}

user.ChangeName("Ahmed")
fmt.Println(user.Name) // Ali

user.UpdateName("Ahmed")
fmt.Println(user.Name) // Ahmed
```

**When should you use pointer receivers?**

- When modifying the receiver.
- When copying the struct is expensive.
- When consistency across methods is important.
- When the struct contains synchronization primitives such as mutexes, which should not be copied after first use.

**Senior follow-up: Does using a pointer receiver always improve performance?**

No. It depends on the size of the object, allocation behavior, escape analysis, and actual workload. Benchmark when performance matters.

---

## 10. What are interfaces in Go?

**Answer:**

An interface defines a set of methods that a type must implement to satisfy that interface.

Go uses implicit interface implementation.

We don't need to explicitly declare that a struct implements an interface.

```go
type PaymentProcessor interface {
    Pay(amountCents int64) error
}

type Stripe struct{}

func (s Stripe) Pay(amountCents int64) error {
    return nil
}
```

`Stripe` automatically implements `PaymentProcessor`.

The amount is an integer number of cents because `float64` cannot represent most decimal amounts exactly.

**Why is this useful?**

It allows us to decouple business logic from concrete implementations.

For example:

```go
type PaymentService struct {
    processor PaymentProcessor
}
```

Now the service can work with Stripe, PayPal, or a mock implementation without changing its business logic.

**Senior follow-up: Why should interfaces generally be defined by the consumer?**

Because the consumer knows which behavior it needs.

This avoids large interfaces and reduces coupling between packages.

---

## 11. What is the difference between an interface and an empty interface?

**Answer:**

An interface with methods requires the implementing type to provide those methods.

An empty interface has no methods, so every Go type satisfies it.

```go
var value any

value = 10
value = "hello"
value = true
```

`any` is an alias for `interface{}`.

**Senior follow-up: What is the downside of using `any` everywhere?**

It removes compile-time guarantees and often requires runtime type assertions or reflection.

I prefer concrete types and small interfaces whenever possible.

---

## 12. What is a type assertion?

**Answer:**

A type assertion extracts the concrete value stored inside an interface.

```go
var value any = "hello"

str := value.(string)

fmt.Println(str)
```

However, if the assertion fails, the program panics.

A safer approach is:

```go
str, ok := value.(string)

if !ok {
    fmt.Println("not a string")
    return
}

fmt.Println(str)
```

**Follow-up: What is a type switch?**

A type switch checks multiple possible dynamic types.

```go
func PrintValue(v any) {
    switch value := v.(type) {
    case string:
        fmt.Println("String:", value)
    case int:
        fmt.Println("Integer:", value)
    case bool:
        fmt.Println("Boolean:", value)
    default:
        fmt.Println("Unknown type")
    }
}
```

---

## 13. What is the difference between `==` and `reflect.DeepEqual()`?

**Answer:**

`==` performs language-defined equality comparison.

`reflect.DeepEqual()` recursively compares values, including slices, maps, and structs.

```go
a := []int{1, 2, 3}
b := []int{1, 2, 3}

// a == b // Compilation error

fmt.Println(reflect.DeepEqual(a, b)) // true
```

**Senior follow-up: Can all Go values be compared using `==`?**

No.

Slices, maps, and functions cannot generally be compared using `==`, except against nil.

Structs and arrays are comparable only if all their fields or elements are comparable.

---

## 14. What is the difference between `defer`, `panic`, and `recover`?

**Answer:**

- `defer` schedules a function to execute when the surrounding function returns.
- `panic` stops normal execution and starts unwinding the current goroutine's stack.
- `recover` can intercept a panic in a deferred function.

Example:

```go
func Process() {
    defer fmt.Println("Cleanup")

    fmt.Println("Processing")
}
```

Output:

```plaintext
Processing
Cleanup
```

Recover example:

```go
func SafeProcess() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered:", r)
        }
    }()

    panic("something went wrong")
}
```

**Senior follow-up: Should we use panic for normal error handling?**

No.

In Go, errors should generally be returned explicitly.

Panic is appropriate for unrecoverable programmer errors or situations where normal execution cannot continue.

In HTTP servers, a recovery middleware can prevent one request's panic from crashing the entire server.

---

## 15. How does error handling work in Go?

**Answer:**

Go uses explicit error returns instead of exceptions as the primary error-handling mechanism.

```go
func GetUser(id int) (*User, error) {
    if id <= 0 {
        return nil, errors.New("invalid user ID")
    }

    return &User{ID: id}, nil
}
```

The caller checks the error:

```go
user, err := GetUser(10)

if err != nil {
    return err
}
```

For additional context, we can wrap errors:

```go
return fmt.Errorf("get user: %w", err)
```

We can inspect wrapped errors using:

```go
errors.Is(err, ErrNotFound)
errors.As(err, &customErr)
```

**Senior follow-up: Why is error wrapping important in microservices?**

Because it preserves the original error while adding context about the operation that failed.

This makes debugging easier across multiple layers without losing the original cause.

---

## 16. What is the difference between `errors.Is()` and `errors.As()`?

**Answer:**

`errors.Is()` checks whether an error matches a specific error value.

`errors.As()` checks whether an error chain contains a particular error type.

```go
if errors.Is(err, sql.ErrNoRows) {
    // Handle not found
}
```

For custom error types:

```go
var validationErr *ValidationError

if errors.As(err, &validationErr) {
    fmt.Println(validationErr.Field)
}
```

---

## 17. What is the difference between `append()` and `copy()`?

**Answer:**

`append()` adds elements to a slice and returns a new slice descriptor.

`copy()` copies elements from one slice into another existing slice.

```go
a := []int{1, 2, 3}

a = append(a, 4)
```

```go
src := []int{1, 2, 3}
dst := make([]int, len(src))

n := copy(dst, src)

fmt.Println(n)   // 3
fmt.Println(dst) // [1 2 3]
```

**Senior follow-up: Does append always allocate a new array?**

No. It reuses the underlying array if sufficient capacity exists. Otherwise, it allocates a new one.

---

## 18. How do maps work in Go?

**Answer:**

A map is a built-in hash-based data structure that stores key-value pairs.

```go
users := make(map[int]string)

users[1] = "Ali"
users[2] = "Ahmed"

name := users[1]
```

Map operations are generally expected to be O(1) on average.

**Senior follow-up: Is a Go map thread-safe?**

No. Concurrent reads and writes to a regular map without synchronization can cause data races and potentially a runtime fatal error.

We can protect it using:

- `sync.Mutex`
- `sync.RWMutex`
- `sync.Map` for suitable access patterns.

Example:

```go
type SafeMap struct {
    mu   sync.RWMutex
    data map[string]int
}

func (m *SafeMap) Get(key string) int {
    m.mu.RLock()
    defer m.mu.RUnlock()

    return m.data[key]
}

func (m *SafeMap) Set(key string, value int) {
    m.mu.Lock()
    defer m.mu.Unlock()

    m.data[key] = value
}
```

---

## 19. What is the difference between `string` and `[]byte`?

**Answer:**

A Go string is an immutable sequence of bytes.

A `[]byte` is a mutable slice of bytes.

```go
str := "hello"

bytes := []byte(str)

bytes[0] = 'H'

fmt.Println(string(bytes)) // Hello
fmt.Println(str)           // hello
```

**Senior follow-up: How does Go handle Unicode?**

Strings contain UTF-8 encoded bytes.

The built-in `len()` returns the number of bytes, not the number of Unicode characters.

```go
str := "مرحبا"

fmt.Println(len(str))          // Number of bytes
fmt.Println(utf8.RuneCountInString(str)) // Number of Unicode code points
```

We use `rune` when we need to process Unicode code points.

---

## 20. What is the difference between `byte` and `rune`?

**Answer:**

- `byte` is an alias for `uint8`.
- `rune` is an alias for `int32`.

A byte represents one byte of data.

A rune represents a Unicode code point.

```go
s := "Aم"

for i := 0; i < len(s); i++ {
    fmt.Println(s[i]) // Bytes
}

for _, r := range s {
    fmt.Println(r) // Unicode code points
}
```

This distinction is important when implementing text processing, search engines, validation, and internationalized applications.

---

# PART 1 — Senior-Level Practical Questions

These questions are especially important because they test whether you understand Go beyond its syntax.

| Question | What the interviewer evaluates | Where |
|--------|--------|--------|
| Why can appending to a slice cause unexpected behavior? | Shared underlying arrays | [Part 1, Q17](#17-what-is-the-difference-between-append-and-copy) (partly) |
| Why can a nil interface differ from an interface holding a nil pointer? | Interface internals | [Part 5, Q9](part-5-advanced-go-programming.md#9-how-are-interfaces-implemented-internally-in-go) |
| Why should we avoid copying a mutex? | Synchronization correctness | [Part 1, Q9](#9-what-is-the-difference-between-value-receivers-and-pointer-receivers) |
| What is escape analysis? | Memory allocation | [Part 2, Q2](part-2-memory-management-and-internals.md#2-what-is-escape-analysis-in-go) |
| How does Go handle method sets? | Interface satisfaction | [Part 5, Q10](part-5-advanced-go-programming.md#10-what-is-a-method-set-in-go) |
| What happens when you delete a map key? | Map behavior | Not covered yet |
| Why is map iteration order unpredictable? | Correctness assumptions | Not covered yet |
| What happens when you close a channel twice? | Runtime behavior | [Part 3, Q10](part-3-concurrency.md#10-what-happens-if-you-send-to-a-closed-channel) |
| Can you send to a nil channel? | Channel semantics | [Part 3, Q8](part-3-concurrency.md#8-what-happens-when-you-send-to-a-nil-channel) |
| What is the difference between `select` and `switch`? | Concurrency | [Part 3, Q15](part-3-concurrency.md#15-what-is-select-in-go) (`select` only) |

---

**Next:** [Part 2 — Memory Management & Internals](part-2-memory-management-and-internals.md)
