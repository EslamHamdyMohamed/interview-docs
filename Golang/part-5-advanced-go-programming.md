# PART 5 — Advanced Go Programming

**Senior Golang Interview Preparation — 25 Questions & Answers**

This section focuses on advanced language features, code organization, design patterns, and compiler behavior.

These topics are important when interviewing for Senior Backend Engineer positions because they demonstrate your ability to design maintainable, reusable, and efficient Go applications.

# Section A — Generics

## 1. What are Generics in Go?

**Answer as a candidate:**

Generics allow us to write reusable functions, structs, and data structures that work with multiple types while maintaining compile-time type safety.

Generics were introduced in Go 1.18.

Before generics, we often relied on interfaces, `any`, or duplicated implementations.

Example without generics:

```go
func SumInts(values []int) int {
    var total int

    for _, v := range values {
        total += v
    }

    return total
}
```

With generics:

```go
func Sum[T int | int64 | float64](values []T) T {
    var total T

    for _, v := range values {
        total += v
    }

    return total
}
```

Usage:

```go
fmt.Println(Sum([]int{1, 2, 3}))
fmt.Println(Sum([]float64{1.5, 2.5}))
```

**Senior follow-up: Why use generics instead of `any`?**

Generics preserve type information at compile time, reduce runtime type assertions, and allow reusable implementations without sacrificing type safety.

---

## 2. What is a type constraint?

**Answer as a candidate:**

A type constraint defines which types are allowed as type arguments for a generic function or type.

Example:

```go
type Number interface {
    int | int64 | float64
}

func Add[T Number](a, b T) T {
    return a + b
}
```

Here, `Number` restricts the generic type parameter to the specified types.

Constraints can also specify methods.

```go
type Stringer interface {
    String() string
}

func Print[T Stringer](value T) {
    fmt.Println(value.String())
}
```

**Senior follow-up: What is a type set?**

A type set is the set of types permitted by an interface constraint.

For example:

```go
interface {
    ~int | ~int64
}
```

This allows types whose underlying types are `int` or `int64`.

---

## 3. What is the difference between `T` and `~T` in generics?

**Answer as a candidate:**

`T` specifies an exact type term, while `~T` specifies all types whose underlying type is T.

Example:

```go
type UserID int

type ExactInt interface {
    int
}

type AnyInt interface {
    ~int
}
```

`UserID` satisfies `AnyInt` but not `ExactInt`.

Example:

```go
func PrintID[T ~int](id T) {
    fmt.Println(id)
}

func main() {
    var id UserID = 100

    PrintID(id)
}
```

**Senior follow-up: When is `~` useful?**

It's useful when designing generic functions that should accept custom types based on an underlying primitive type.

---

## 4. What is the difference between `any` and `comparable`?

**Answer as a candidate:**

`any` is an alias for `interface{}` and accepts values of any type.

`comparable` is a predeclared constraint that allows types supporting `==` and `!=`.

Example:

```go
func Contains[T comparable](items []T, target T) bool {
    for _, item := range items {
        if item == target {
            return true
        }
    }

    return false
}
```

This function works with integers, strings, and comparable structs.

It doesn't work with slices, maps, or functions because those types aren't generally comparable.

**Senior follow-up: Can an interface value be compared safely?**

Interface values can be compared, but if their dynamic concrete values are not comparable, the comparison panics.

---

## 5. Can you use generics with structs and methods?

**Answer as a candidate:**

Yes.

We can define generic structs and attach methods to them.

```go
type Repository[T any] struct {
    data []T
}

func (r *Repository[T]) Add(value T) {
    r.data = append(r.data, value)
}

func (r *Repository[T]) GetAll() []T {
    return r.data
}
```

Usage:

```go
users := Repository[string]{}

users.Add("Ali")
users.Add("Ahmed")

fmt.Println(users.GetAll())
```

**Senior follow-up: Can a method declare its own additional type parameters?**

Yes, since Go 1.27, for methods on concrete types:

```go
func (r *Repository[T]) MapTo[R any](fn func(T) R) []R {
    result := make([]R, 0, len(r.data))

    for _, v := range r.data {
        result = append(result, fn(v))
    }

    return result
}
```

There are two limits:

- Interface methods still cannot declare type parameters.
- A generic method cannot be used to satisfy an interface method.

Before Go 1.27, methods could only use the type parameters of their receiver, so the usual workaround was a package-level generic function.

---

## 6. When would you use generics in a backend application?

**Answer as a candidate:**

I would use generics when implementing reusable components that operate on different data types while maintaining type safety.

Examples include:

- Generic collections.
- Data structures.
- Pagination helpers.
- Utility functions.
- Some repository abstractions.
- Reusable transformation functions.

However, I wouldn't introduce generics everywhere.

For example, in a business-specific user service, using a concrete `User` type is usually clearer than creating unnecessary generic abstractions.

**Senior follow-up: Would you build a generic repository for every entity?**

Not necessarily.

A generic repository can reduce duplicated CRUD code, but business entities often have different query requirements and behaviors.

I prefer abstractions that solve actual duplication without hiding domain-specific operations.

---

# Section B — Reflection and Interfaces

## 7. What is Reflection in Go?

**Answer as a candidate:**

Reflection allows a program to inspect and manipulate types and values at runtime.

Go provides reflection through the `reflect` package.

Example:

```go
func PrintType(value any) {
    t := reflect.TypeOf(value)
    v := reflect.ValueOf(value)

    fmt.Println("Type:", t)
    fmt.Println("Value:", v)
}
```

Usage:

```go
PrintType(100)
PrintType("hello")
```

Reflection is useful when building:

- Serialization libraries.
- ORM frameworks.
- Dependency injection frameworks.
- Validation libraries.
- Generic object inspection tools.

**Senior follow-up: What are the disadvantages of reflection?**

- Runtime overhead.
- Less compile-time type safety.
- More complex code.
- Potential runtime panics.
- Harder debugging and maintenance.

I prefer normal Go types and interfaces unless runtime type inspection is genuinely required.

---

## 8. What is the difference between `reflect.TypeOf()` and `reflect.ValueOf()`?

**Answer as a candidate:**

`reflect.TypeOf()` returns the dynamic type of a value.

`reflect.ValueOf()` returns a reflection value that allows us to inspect or manipulate the underlying value, subject to reflection rules.

Example:

```go
user := User{Name: "Ali"}

t := reflect.TypeOf(user)
v := reflect.ValueOf(user)

fmt.Println(t.Name())
fmt.Println(v.Field(0))
```

**Senior follow-up: Why can't we modify every value using reflection?**

A reflection value must be addressable and settable.

For example, `reflect.ValueOf(user)` generally produces a non-settable value because it contains a copy.

We can use a pointer:

```go
user := User{Name: "Ali"}

v := reflect.ValueOf(&user).Elem()

v.FieldByName("Name").SetString("Ahmed")
```

The field must also be exported and settable.

---

## 9. How are interfaces implemented internally in Go?

**Answer as a candidate:**

Conceptually, a non-empty interface value contains two important pieces of information:

1. Information about the concrete type and its implementation.
2. A reference to the concrete value.

The runtime uses internal structures commonly referred to as `iface` for non-empty interfaces and `eface` for empty interfaces.

An empty interface conceptually stores:

- Dynamic type information.
- A reference to the dynamic value.

A non-empty interface also needs information about the interface's method implementation.

Example:

```go
type Speaker interface {
    Speak()
}

type Person struct{}

func (Person) Speak() {}

var s Speaker = Person{}
```

The interface value holds the concrete `Person` value and information allowing the runtime to dispatch its `Speak()` method.

**Senior follow-up: What is the typed nil interface problem?**

Consider:

```go
type MyError struct{}

func (e *MyError) Error() string {
    return "error"
}

func GetError() error {
    var err *MyError

    return err
}
```

The returned error is not nil.

Why?

Because the interface contains:

- Dynamic type: `*MyError`.
- Dynamic value: nil.

An interface is nil only when both its dynamic type and dynamic value are nil.

This is a common source of bugs in Go applications.

---

## 10. What is a method set in Go?

**Answer as a candidate:**

A method set determines which methods belong to a type and therefore which interfaces that type implements.

For a type `T`:

- Its method set includes methods declared with receiver `T`.
- Its method set does not include methods declared with receiver `*T`.

For `*T`:

- Its method set includes methods with receiver `T`.
- Its method set also includes methods with receiver `*T`.

Example:

```go
type User struct{}

func (u User) GetName() string {
    return "Ali"
}

func (u *User) UpdateName() {}
```

`User` implements interfaces requiring `GetName()`.

`*User` implements interfaces requiring both methods.

**Senior follow-up: Why can we call a pointer receiver method on a value?**

Because when the value is addressable, Go can automatically take its address for a method call.

For example:

```go
user := User{}

user.UpdateName()
```

This convenience does not change the formal method set rules used for interface implementation.

---

## 11. What is embedding in Go?

**Answer as a candidate:**

Embedding allows us to include a type inside another struct without explicitly naming a field.

It promotes the embedded type's methods and fields, subject to selector and visibility rules.

Example:

```go
type Logger struct{}

func (Logger) Log(message string) {
    fmt.Println(message)
}

type Service struct {
    Logger
}
```

Usage:

```go
service := Service{}

service.Log("Processing request")
```

The `Service` type can access the promoted `Log()` method.

**Senior follow-up: Is embedding inheritance?**

No.

Embedding is a composition mechanism.

It promotes selectors, but it doesn't establish traditional class inheritance or virtual method overriding.

---

# Section C — Go Design Patterns

## 12. What is the Functional Options Pattern?

**Answer as a candidate:**

Functional options allow us to configure structs or services using functions instead of creating constructors with many parameters.

This is useful when a component has several optional configurations.

Example:

```go
type Server struct {
    host    string
    port    int
    timeout time.Duration
}

type Option func(*Server)

func WithHost(host string) Option {
    return func(s *Server) {
        s.host = host
    }
}

func WithPort(port int) Option {
    return func(s *Server) {
        s.port = port
    }
}

func NewServer(opts ...Option) *Server {
    server := &Server{
        host:    "localhost",
        port:    8080,
        timeout: time.Second * 10,
    }

    for _, opt := range opts {
        opt(server)
    }

    return server
}
```

Usage:

```go
server := NewServer(
    WithHost("0.0.0.0"),
    WithPort(9090),
)
```

**Senior follow-up: What are the advantages?**

- Optional configuration.
- Default values.
- Extensibility.
- Readable constructors.
- Avoids constructors with many parameters.

**When would you avoid it?**

When a simple constructor with two or three required parameters is sufficient.

---

## 13. What is Dependency Injection in Go?

**Answer as a candidate:**

Dependency Injection is a design technique where an object receives its dependencies from outside rather than creating them internally.

It reduces coupling and improves testability.

Example:

```go
type UserRepository interface {
    GetUser(id int) (*User, error)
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

We can inject a real repository in production or a mock implementation during testing.

**Senior follow-up: Does Go require a dependency injection framework?**

No.

Go generally favors explicit dependency injection through constructors and interfaces.

Frameworks can be useful for large applications, but manual dependency injection is often simpler.

---

## 14. What is the Repository Pattern?

**Answer as a candidate:**

The Repository Pattern abstracts data access behind an interface, allowing business logic to depend on an abstraction rather than a specific database implementation.

Example:

```go
type UserRepository interface {
    Create(ctx context.Context, user *User) error
    GetByID(ctx context.Context, id string) (*User, error)
}
```

Implementation:

```go
type PostgresUserRepository struct {
    db *sql.DB
}

func (r *PostgresUserRepository) GetByID(
    ctx context.Context,
    id string,
) (*User, error) {
    // Database implementation
    return nil, nil
}
```

The service depends on the interface:

```go
type UserService struct {
    repo UserRepository
}
```

**Senior follow-up: Is a repository always necessary?**

No.

For simple applications, it may introduce unnecessary abstraction.

I use it when it provides meaningful separation between business logic and persistence concerns.

---

## 15. What is the difference between Factory and Builder patterns?

**Answer as a candidate:**

A Factory encapsulates object creation and decides which concrete implementation to return.

A Builder constructs complex objects step by step.

### Factory example

```go
func NewPaymentProcessor(
    provider string,
) (PaymentProcessor, error) {
    switch provider {
    case "stripe":
        return &StripeProcessor{}, nil
    case "paypal":
        return &PayPalProcessor{}, nil
    default:
        return nil, errors.New("unsupported provider")
    }
}
```

### Builder example

A builder can configure a complex HTTP client:

```go
client := NewHTTPClient().
    WithTimeout(5 * time.Second).
    WithRetries(3).
    Build()
```

**Senior follow-up: Does Go encourage using these patterns everywhere?**

No.

Go favors simple constructors and explicit composition. Design patterns should solve real problems rather than introduce unnecessary complexity.

---

## 16. What is the Adapter Pattern?

**Answer as a candidate:**

The Adapter Pattern allows incompatible interfaces to work together by translating one interface into another.

Example:

Imagine our business logic expects:

```go
type PaymentGateway interface {
    Charge(amount int64) error
}
```

But an external SDK provides:

```go
type StripeSDK struct{}

func (s *StripeSDK) CreatePayment(amount int64) error {
    return nil
}
```

We can create an adapter:

```go
type StripeAdapter struct {
    sdk *StripeSDK
}

func (a *StripeAdapter) Charge(amount int64) error {
    return a.sdk.CreatePayment(amount)
}
```

This allows our application to depend on its own interface rather than the external SDK.

**Senior follow-up: Where is this useful in microservices?**

When integrating third-party services, payment gateways, external APIs, or legacy systems.

---

## 17. What is the Strategy Pattern?

**Answer as a candidate:**

The Strategy Pattern allows us to define multiple interchangeable implementations of an algorithm behind a common interface.

Example:

```go
type RateLimitStrategy interface {
    Allow(key string) bool
}

type FixedWindow struct{}

func (f *FixedWindow) Allow(key string) bool {
    return true
}

type SlidingWindow struct{}

func (s *SlidingWindow) Allow(key string) bool {
    return true
}
```

We can inject the selected strategy into a rate limiter.

```go
type RateLimiter struct {
    strategy RateLimitStrategy
}
```

**Senior follow-up: Where would you use this in a real backend application?**

Examples:

- Rate-limiting algorithms.
- Payment providers.
- Authentication methods.
- Notification providers.
- Pricing calculations.

---

# Section D — Go Language Internals

## 18. What is `init()` in Go?

**Answer as a candidate:**

`init()` is a special function automatically executed during package initialization.

It runs before the package's `main()` function.

A package can contain multiple `init()` functions.

Example:

```go
func init() {
    fmt.Println("Package initialized")
}
```

Initialization order generally follows:

1. Imported packages are initialized first.
2. Package-level variables are initialized.
3. Package `init()` functions execute.
4. The `main()` function executes for the main package.

**Senior follow-up: Can you call `init()` manually?**

No. It is automatically invoked by the runtime as part of package initialization.

**Senior follow-up: Should you use init() for database connections?**

Usually not.

I prefer explicit initialization because it makes dependencies, errors, and application startup behavior easier to control and test.

---

## 19. What are closures in Go?

**Answer as a candidate:**

A closure is a function that captures variables from its surrounding lexical scope.

Example:

```go
func counter() func() int {
    value := 0

    return func() int {
        value++
        return value
    }
}
```

Usage:

```go
c := counter()

fmt.Println(c()) // 1
fmt.Println(c()) // 2
fmt.Println(c()) // 3
```

The returned function retains access to `value` after the outer function returns.

**Senior follow-up: Can closures cause concurrency problems?**

Yes.

If multiple goroutines access and modify captured variables without synchronization, they can introduce data races.

Example:

```go
counter := 0

increment := func() {
    counter++
}
```

Calling `increment()` concurrently requires synchronization.

---

## 20. How does `defer` work internally?

**Answer as a candidate:**

`defer` schedules a function call to execute when the surrounding function returns.

Deferred functions execute in Last In, First Out (LIFO) order.

Example:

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

### Important behavior

Arguments to a deferred function are evaluated when the defer statement executes.

```go
func main() {
    x := 10

    defer fmt.Println(x)

    x = 20
}
```

Output:

```text
10
```

**Senior follow-up: Can deferred functions modify a named return value?**

Yes.

```go
func calculate() (result int) {
    defer func() {
        result++
    }()

    return 10
}
```

The returned result is `11`.

**Senior follow-up: Is defer expensive?**

Modern Go compilers optimize many defer operations. However, in extremely hot code paths, allocation and performance behavior should be measured rather than assumed.

---

## 21. What is a Go build tag?

**Answer as a candidate:**

Build tags are conditions used to control which source files are included during compilation.

They are useful when supporting different operating systems, architectures, or build configurations.

Example:

```go
//go:build linux

package main

func platformName() string {
    return "Linux"
}
```

Another file:

```go
//go:build windows

package main

func platformName() string {
    return "Windows"
}
```

Build command:

```bash
go build .
```

The compiler selects the appropriate file based on the build environment.

**Senior follow-up: Can build tags be used for development and production implementations?**

Yes.

For example, you can provide different implementations for testing, development, and production using custom build constraints.

---

## 22. What is the difference between `go mod tidy` and `go mod vendor`?

**Answer as a candidate:**

`go mod tidy` adds missing module requirements and removes unnecessary ones from `go.mod` and `go.sum`.

`go mod vendor` creates or updates a `vendor` directory containing copies of dependencies needed to build packages in the main module.

| Command | Purpose |
|---|---|
| `go mod init` | Initialize a module |
| `go mod tidy` | Clean up module dependencies |
| `go mod download` | Download dependencies |
| `go mod vendor` | Copy dependencies into vendor |
| `go mod verify` | Verify downloaded module content |
| `go get` | Add, update, or remove module dependencies |

**Senior follow-up: When would you use vendoring?**

When a project requires dependencies to be available locally for reproducible or restricted build environments.

---

## 23. What is cgo?

**Answer as a candidate:**

cgo allows Go programs to call C code and interact with C libraries.

It's useful when integrating existing C libraries or accessing functionality that isn't directly available through Go.

Example:

```go
package main

/*
#include <stdio.h>

void hello() {
    printf("Hello from C\n");
}
*/
import "C"

func main() {
    C.hello()
}
```

**Senior follow-up: What are the disadvantages of cgo?**

- Additional build complexity.
- C compiler dependency.
- Cross-compilation complexity.
- Runtime overhead when crossing the Go/C boundary.
- More complicated memory ownership and lifetime rules.

I avoid cgo unless there's a clear requirement.

---

## 24. What is `unsafe.Pointer`?

**Answer as a candidate:**

`unsafe.Pointer` is a special pointer type provided by Go's `unsafe` package.

It allows certain pointer conversions that aren't permitted through normal Go typing.

Example:

```go
var value int64 = 100

ptr := unsafe.Pointer(&value)

fmt.Println(*(*int64)(ptr))
```

It can be useful for low-level programming and interoperability.

However, it bypasses some of Go's safety guarantees.

**Senior follow-up: Can you convert any pointer into an arbitrary type using unsafe?**

The compiler may permit certain conversions, but that doesn't mean the operation is valid.

You must follow the documented `unsafe.Pointer` conversion rules and respect alignment, object lifetime, and garbage collector requirements.

---

## 25. What are the most important Go compiler optimizations?

**Answer as a candidate:**

The Go compiler performs several optimizations to improve execution performance.

Important examples include:

1. **Inlining:** Replacing certain function calls with the function body.
2. **Escape analysis:** Determining whether values can remain on the stack.
3. **Dead code elimination:** Removing code that cannot affect program behavior.
4. **Bounds-check elimination:** Removing redundant slice and array bounds checks when safety can be proven.
5. **Constant propagation:** Replacing expressions with known constant values.
6. **Devirtualization:** Replacing certain indirect interface method calls with direct calls when the concrete type can be determined.

**Senior follow-up: How do you inspect compiler optimizations?**

```bash
go build -gcflags="-m=2" .
```

For assembly:

```bash
go build -gcflags="-S" .
```

For benchmarking:

```bash
go test -bench=. -benchmem ./...
```

These tools help understand compiler behavior and measure performance.

---

# PART 5 — Quick Revision

| Topic | Key concept |
|---|---|
| Generics | Reusable type-safe code |
| Type Constraints | Restrict generic types |
| `~` | Underlying type matching |
| `comparable` | Equality operations |
| Reflection | Runtime type inspection |
| `reflect.TypeOf` | Type information |
| `reflect.ValueOf` | Value inspection/manipulation |
| Interface Internals | Dynamic type and value |
| Typed Nil | Interface with nil concrete pointer |
| Method Sets | Interface implementation rules |
| Embedding | Composition and promoted selectors |
| Functional Options | Flexible configuration |
| Dependency Injection | Explicit dependency management |
| Repository | Persistence abstraction |
| Factory | Object creation |
| Strategy | Interchangeable algorithms |
| Adapter | Interface compatibility |
| `init()` | Package initialization |
| Closures | Capturing surrounding variables |
| `defer` | Deferred execution |
| Build Tags | Conditional compilation |
| Go Modules | Dependency management |
| cgo | C interoperability |
| unsafe | Low-level operations |
| Compiler Optimizations | Inlining, escape analysis, etc. |

---

**Next:** [Part 6 — Testing & Production Engineering](part-6-testing-and-production-engineering.md)
