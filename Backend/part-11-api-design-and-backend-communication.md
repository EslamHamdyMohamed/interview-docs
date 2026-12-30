# PART 11 — API Design & Backend Communication
### Senior Backend Engineer Interview Preparation

APIs are the contract between your backend and other systems.

As a senior backend engineer, you should know how to design APIs that are scalable, secure, maintainable, backward-compatible, and reliable.

We'll focus on REST, gRPC, GraphQL, authentication, authorization, and practical Go implementations.

---

## 1. What is REST, and what are its principles?

**Interviewer:** What is REST?

**Answer:**

REST (Representational State Transfer) is an architectural style for designing network-based applications.

REST APIs expose resources through URLs and use HTTP methods to operate on those resources.

Example:

```http
GET    /users
GET    /users/123
POST   /users
PUT    /users/123
PATCH  /users/123
DELETE /users/123
```

### Main REST principles

**1. Client-Server**

The client and server have separate responsibilities.

**2. Statelessness**

Every request should contain the information needed to process it.

The server shouldn't depend on session state stored in the previous request.

**3. Cacheability**

Responses should define whether they can be cached.

**4. Uniform Interface**

Resources should be accessed through consistent interfaces.

**5. Layered System**

Clients don't need to know whether they're communicating directly with the application or through proxies, gateways, or other intermediaries.

**6. Code on Demand (optional)**

The server can optionally send executable code to clients.

**Senior-level follow-up: Is every HTTP API a REST API?**

No.

An API can use HTTP and JSON without following REST principles.

For example, an API exposing only:

```http
POST /getUser
POST /createUser
POST /deleteUser
```

is HTTP-based, but it doesn't follow conventional resource-oriented REST design.

---

## 2. What is the difference between PUT and PATCH?

**Interviewer:** Explain PUT vs PATCH.

**Answer:**

Both methods update resources, but they have different semantics.

### PUT

PUT represents replacing the target resource's state with the supplied representation.

Example:

```http
PUT /users/123
Content-Type: application/json

{
  "name": "Eslam",
  "email": "eslam@example.com"
}
```

The request represents the intended complete state of the resource.

### PATCH

PATCH applies partial modifications to a resource.

Example:

```http
PATCH /users/123
Content-Type: application/json

{
  "name": "Eslam Mohamed"
}
```

Only the specified field is modified according to the patch format.

### Comparison

| Feature | PUT | PATCH |
|---|---|---|
| Purpose | Replace resource representation | Partially modify resource |
| Typical usage | Full update | Partial update |
| Idempotent | Yes, by HTTP semantics | Not necessarily |
| Missing fields | Usually treated as absent in replacement | Depends on patch format |

**Senior-level follow-up: Is PATCH always non-idempotent?**

No.

PATCH can be idempotent depending on its implementation.

For example, setting a user's name to `Eslam` repeatedly produces the same state.

But an operation such as incrementing a balance by 10 is not naturally idempotent.

---

## 3. Explain HTTP methods and their idempotency.

**Interviewer:** What does idempotency mean in HTTP?

**Answer:**

An HTTP method is idempotent if making the same request multiple times has the same intended effect on the server as making it once.

| Method | Safe | Idempotent |
|---|---|---|
| GET | Yes | Yes |
| HEAD | Yes | Yes |
| OPTIONS | Yes | Yes |
| PUT | No | Yes |
| DELETE | No | Yes |
| POST | No | Usually no |
| PATCH | No | Not necessarily |

### Example: DELETE

```http
DELETE /users/123
```

The first request deletes the user.

The second request may return `404 Not Found`.

Although the responses differ, the intended server state is the same: the user is deleted.

**Senior-level follow-up: Why is idempotency important?**

Because networks are unreliable.

A client may send a request, the server may process it successfully, and the response may be lost.

The client retries because it doesn't know what happened.

Idempotency prevents retries from accidentally producing duplicate business effects.

For operations such as payment creation, use an idempotency key.

---

## 4. Explain HTTP status codes.

**Interviewer:** What status codes should a senior backend engineer know?

**Answer:**

HTTP status codes are divided into five categories.

### 2xx — Success

| Code | Meaning | Example |
|---|---|---|
| 200 | OK | Successful GET |
| 201 | Created | User created |
| 202 | Accepted | Background job accepted |
| 204 | No Content | Successful DELETE |

### 3xx — Redirection

| Code | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 307 | Temporary Redirect |
| 308 | Permanent Redirect |

### 4xx — Client Errors

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized / Authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 410 | Gone |
| 412 | Precondition Failed |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |

### 5xx — Server Errors

| Code | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

### Important interview distinction: 401 vs 403

**401 Unauthorized**

The request lacks valid authentication credentials.

**403 Forbidden**

The client is authenticated, but doesn't have permission to perform the operation.

Example:

A user successfully logs in but attempts to access an admin-only endpoint.

Return `403 Forbidden`.

**Senior-level follow-up: When would you use 202 Accepted?**

When the server accepts a request for asynchronous processing but hasn't completed the operation yet.

Example:

```http
POST /exports
```

Response:

```http
HTTP/1.1 202 Accepted
```

```json
{
  "job_id": "job_123",
  "status": "pending"
}
```

The client can check:

```http
GET /exports/job_123
```

---

## 5. What is the difference between REST, RPC, and GraphQL?

**Interviewer:** Compare REST, RPC, and GraphQL.

**Answer:**

They are different approaches to designing API communication.

### REST

Resource-oriented communication.

```http
GET /users/123
```

The client requests a resource.

### RPC

Remote Procedure Call focuses on invoking operations.

```http
POST /users/123/activate
```

Or with gRPC:

```protobuf
rpc ActivateUser(ActivateUserRequest)
    returns (ActivateUserResponse);
```

### GraphQL

GraphQL allows clients to specify exactly which fields they need.

Example:

```graphql
query {
  user(id: "123") {
    name
    email
    orders {
      id
      totalAmount
    }
  }
}
```

### Comparison

| Feature | REST | RPC/gRPC | GraphQL |
|---|---|---|---|
| Main concept | Resources | Operations | Queries and mutations |
| Data format | Usually JSON | Protobuf commonly with gRPC | Usually JSON responses |
| Flexibility | Moderate | Operation-oriented | High |
| Streaming | Possible, depending on transport | Native gRPC streaming | Supported through subscriptions and transport integrations |
| Browser support | Excellent | gRPC-Web or gateways commonly needed | Excellent |
| Typical use | Public APIs | Internal service communication | Flexible client-facing APIs |

**Senior-level follow-up: When would you choose each?**

- REST: public APIs and standard CRUD operations.
- gRPC: internal service-to-service communication requiring strong contracts and efficient serialization.
- GraphQL: frontend applications requiring flexible data retrieval across multiple resources.

---

## 6. What is gRPC, and why do we use it?

**Interviewer:** Explain gRPC.

**Answer:**

gRPC is a high-performance RPC framework originally developed by Google.

It commonly uses:

- HTTP/2.
- Protocol Buffers.
- Strongly typed service contracts.
- Code generation.
- Streaming communication.

Instead of sending JSON over HTTP, gRPC commonly serializes data using Protocol Buffers.

### Example Protocol Buffer

```protobuf
syntax = "proto3";

package user;

service UserService {
  rpc GetUser(GetUserRequest)
      returns (GetUserResponse);
}

message GetUserRequest {
  string user_id = 1;
}

message GetUserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

Generate Go code using the Protocol Buffers compiler and Go plugins.

The generated client can call the service using a typed method:

```go
response, err := client.GetUser(
    ctx,
    &pb.GetUserRequest{
        UserId: "user_123",
    },
)
```

### Why use gRPC?

1. Efficient binary serialization.
2. HTTP/2 multiplexing.
3. Strongly typed contracts.
4. Code generation.
5. Streaming support.
6. Good integration with Go microservices.

**Senior-level follow-up: Does gRPC always perform better than REST?**

Not necessarily.

Performance depends on payload size, network conditions, implementation, connection reuse, and workload.

gRPC often provides advantages in internal service communication, but REST is simpler and more widely supported by browsers and third-party clients.

---

## 7. What are the four types of gRPC communication?

**Interviewer:** Explain gRPC streaming.

**Answer:**

gRPC supports four communication patterns.

### 1. Unary RPC

One request, one response.

```text
Client ---- Request ----> Server
Client <--- Response ---- Server
```

Example: GetUser.

### 2. Server Streaming

One request, multiple responses.

```text
Client ---- Request ----> Server

Client <--- Response 1 -- Server
Client <--- Response 2 -- Server
Client <--- Response 3 -- Server
```

Example: Stream notifications to a client.

### 3. Client Streaming

Multiple requests, one response.

```text
Client ---- Request 1 ---> Server
Client ---- Request 2 ---> Server
Client ---- Request 3 ---> Server

Client <--- Response ----- Server
```

Example: Upload a large dataset in chunks.

### 4. Bidirectional Streaming

Both client and server send multiple messages independently.

```text
Client <---- Messages ----> Server
```

Example: Real-time chat.

**Senior-level follow-up: When would you use server streaming instead of WebSockets?**

When communication fits gRPC's RPC and streaming model, especially between backend services.

For browser-based applications, WebSockets or SSE may be more practical depending on whether communication is bidirectional or one-way.

---

## 8. What is Protocol Buffers?

**Interviewer:** What are Protocol Buffers, and why are they used with gRPC?

**Answer:**

Protocol Buffers (Protobuf) is a language-neutral, platform-neutral serialization format developed by Google.

It allows us to define message structures using `.proto` files.

Example:

```protobuf
message User {
  int64 id = 1;
  string name = 2;
  string email = 3;
}
```

The number represents the field's unique tag.

Protobuf generates code for languages such as Go, Java, Python, and C++.

### Advantages

- Compact binary representation.
- Efficient serialization and deserialization.
- Strong typing.
- Code generation.
- Cross-language compatibility.

### Important schema evolution rules

1. Don't reuse deleted field numbers.
2. Reserve removed field numbers.
3. Avoid changing field types incompatibly.
4. Add new fields in a backward-compatible manner.
5. Understand how default values behave.

Example:

```protobuf
message User {
  int64 id = 1;
  string name = 2;

  reserved 3;
  reserved "old_email";

  string email = 4;
}
```

**Senior-level follow-up: Why shouldn't we reuse a deleted field number?**

Old serialized messages may still contain that field number.

Reusing it for a different meaning can cause incorrect interpretation of historical data.

---

## 9. What is API versioning?

**Interviewer:** How do you introduce breaking API changes?

**Answer:**

API versioning allows us to evolve an API without unexpectedly breaking existing clients.

Common strategies include:

### 1. URI versioning

```http
GET /api/v1/users
GET /api/v2/users
```

### 2. Header versioning

```http
GET /users
Accept: application/vnd.example.v2+json
```

### 3. Query parameter versioning

```http
GET /users?version=2
```

### Which approach do you prefer?

I generally prefer URI versioning for public REST APIs because it's explicit and easy to understand, monitor, and document.

### How do you handle backward compatibility?

- Add optional fields instead of removing existing ones.
- Avoid changing field meanings.
- Keep old versions available during migration.
- Communicate deprecation timelines.
- Monitor usage of old versions.
- Provide migration documentation.

**Senior-level follow-up: Do you need a new API version for every change?**

No.

Adding an optional response field is often backward-compatible.

Changing the meaning of an existing field or removing a field can be breaking and may require a new version.

---

## 10. How do you design pagination, filtering, and sorting?

**Interviewer:** How would you design a production-grade listing API?

**Answer:**

Consider a CRM endpoint that returns customers.

Example:

```http
GET /customers?status=active&limit=20&sort=created_at
```

### Pagination

For smaller datasets:

```http
GET /customers?page=2&limit=20
```

For large datasets, cursor-based pagination is often better:

```http
GET /customers?limit=20&cursor=eyJpZCI6...
```

### Filtering

```http
GET /customers?status=active&country=EG
```

### Sorting

```http
GET /customers?sort=created_at&order=desc
```

### Example response

```json
{
  "data": [
    {
      "id": "cus_123",
      "name": "Ahmed",
      "status": "active"
    }
  ],
  "pagination": {
    "next_cursor": "cursor_abc",
    "has_more": true
  }
}
```

### Important considerations

1. Validate allowed filters.
2. Whitelist sortable fields.
3. Set a maximum page size.
4. Use stable ordering.
5. Avoid SQL injection.
6. Add indexes for common filtering patterns.

**Senior-level follow-up: Why whitelist sorting fields?**

Because this is unsafe:

```go
query := "SELECT * FROM customers ORDER BY " + sortField
```

SQL parameters cannot safely parameterize identifiers such as column names.

Instead, map user-provided values to predefined columns.

```go
allowedSort := map[string]string{
    "created_at": "created_at",
    "name":       "name",
}

column, ok := allowedSort[sortField]
if !ok {
    return errors.New("invalid sort field")
}
```

---

## 11. What is the difference between authentication and authorization?

**Interviewer:** Explain authentication vs authorization.

**Answer:**

Authentication verifies who the user is.

Authorization determines what the authenticated user is allowed to do.

Example:

A user logs into a CRM application.

**Authentication:**

Verify the user's identity using credentials or an identity provider.

**Authorization:**

Determine whether that user can:

- View customers.
- Create leads.
- Delete properties.
- Manage organization users.

### Common authorization models

**RBAC — Role-Based Access Control**

Permissions are assigned to roles.

```text
Admin:
  users:create
  users:delete
  users:read

Agent:
  customers:read
  customers:update
```

**ABAC — Attribute-Based Access Control**

Permissions are based on attributes such as:

- User department.
- Resource owner.
- Organization.
- Location.
- Resource classification.

**Senior-level follow-up: Is RBAC enough for a multi-tenant SaaS application?**

Not always.

You must also enforce tenant isolation.

For example, an agent in Organization A must not access Organization B's customers even if both users have the same role.

Authorization should check both permission and resource ownership.

---

## 12. What is JWT, and how does it work?

**Interviewer:** Explain JSON Web Tokens.

**Answer:**

JWT is a compact token format used to represent claims between parties.

A JWT typically contains three parts:

```text
Header.Payload.Signature
```

Example:

```text
eyJhbGciOiJIUzI1NiJ9
.
eyJzdWIiOiIxMjMiLCJyb2xlIjoiYWRtaW4ifQ
.
signature
```

### 1. Header

Contains metadata such as the signing algorithm and token type.

### 2. Payload

Contains claims.

Example:

```json
{
  "sub": "user_123",
  "role": "admin",
  "exp": 1790000000
}
```

### 3. Signature

Verifies that the token has not been modified and was signed using the expected key.

### Authentication flow

```text
Client
  |
  | Login credentials
  v
Auth Service
  |
  | Verify credentials
  |
  | Generate JWT
  v
Client
  |
  | Authorization: Bearer <token>
  v
API Gateway / Backend
  |
  | Verify signature and claims
  v
Protected Resource
```

### Important JWT claims

| Claim | Meaning |
|---|---|
| sub | Subject |
| iss | Issuer |
| aud | Audience |
| exp | Expiration |
| iat | Issued at |
| nbf | Not before |
| jti | Token identifier |

**Senior-level follow-up: Is JWT encrypted?**

Not by default.

A signed JWT protects integrity, but its payload is generally readable by anyone who possesses the token.

Don't put passwords, secrets, or sensitive information inside a normal signed JWT.

---

## 13. What is the difference between access tokens and refresh tokens?

**Interviewer:** Why do we need refresh tokens?

**Answer:**

An access token is used to access protected resources.

A refresh token is used to obtain a new access token after the current one expires.

### Typical flow

```text
Login
  |
  v
Access Token + Refresh Token
  |
  v
Access Token expires
  |
  v
Client sends Refresh Token
  |
  v
Auth Service validates it
  |
  v
New Access Token
```

### Why use short-lived access tokens?

If an access token is stolen, its exposure window is limited.

### Why use refresh tokens?

Users don't need to authenticate again every time their access token expires.

### Security considerations

- Store refresh tokens securely.
- Rotate refresh tokens.
- Detect token reuse.
- Support revocation.
- Bind tokens to the appropriate client/session where appropriate.
- Avoid logging tokens.

For browser applications, refresh-token storage requires particular care. Secure, HttpOnly, SameSite cookies are commonly used, alongside appropriate CSRF protections.

**Senior-level follow-up: What happens if a refresh token is stolen?**

An attacker may obtain new access tokens.

I would implement refresh-token rotation and reuse detection, revoke the affected token family or session, and require reauthentication when necessary.

---

## 14. What is OAuth 2.0?

**Interviewer:** Explain OAuth 2.0.

**Answer:**

OAuth 2.0 is an authorization framework that allows applications to access protected resources on behalf of a user or themselves without sharing the user's password with the client application.

Example:

You want to allow a third-party application to access your Google Calendar.

Instead of giving the application your Google password, you authorize it through Google's authorization server.

### Main roles

1. Resource Owner: the user.
2. Client: the application requesting access.
3. Authorization Server: issues tokens.
4. Resource Server: hosts protected APIs.

### Common grant types

**Authorization Code with PKCE**

Recommended for many user-facing applications, including public clients such as SPAs and mobile apps.

**Client Credentials**

Used for machine-to-machine communication.

**Refresh Token**

Allows a client to obtain new access tokens when supported by the authorization server and applicable grant.

### Important distinction: OAuth2 vs OpenID Connect

OAuth 2.0 is primarily an authorization framework.

OpenID Connect (OIDC) adds an identity layer on top of OAuth 2.0.

OIDC provides standardized authentication information, including an ID token.

**Senior-level follow-up: Should we use Client Credentials for user login?**

No.

Client Credentials is intended for machine-to-machine access, not authenticating an end user.

---

## 15. What is API rate limiting?

**Interviewer:** Why do we need rate limiting?

**Answer:**

Rate limiting controls how many requests a client can make within a specified period.

It protects services from:

- Abuse.
- Brute-force attacks.
- Excessive traffic.
- Resource exhaustion.
- Unfair resource consumption.

### Common algorithms

**1. Fixed Window**

Allow a fixed number of requests within a time window.

Example:

```text
100 requests per minute
```

Problem: traffic can burst around window boundaries.

**2. Sliding Window Log**

Store request timestamps and count requests within the rolling window.

Accurate but potentially memory-intensive.

**3. Sliding Window Counter**

Approximates a rolling window using current and previous window counts.

**4. Token Bucket**

Tokens are added at a fixed rate.

Each request consumes a token.

**5. Leaky Bucket**

Requests are processed at a controlled rate, smoothing bursts.

### Where should rate limiting happen?

- CDN/WAF.
- API Gateway.
- Application middleware.
- Individual service.
- Background worker.

### How do you identify the client?

Possible identifiers:

- User ID.
- API key.
- Tenant ID.
- IP address.
- Endpoint-specific identity.

### Senior-level follow-up: How do you implement distributed rate limiting?

Use shared state, such as Redis, so multiple application instances enforce a common limit.

For atomic updates, use Redis Lua scripts or another suitable atomic operation.

---

## 16. What is the difference between WebSockets and Server-Sent Events (SSE)?

**Interviewer:** When would you use WebSockets instead of SSE?

**Answer:**

Both support real-time communication, but their communication models differ.

### WebSockets

WebSockets provide a persistent, bidirectional communication channel.

```text
Client <------> Server
```

Both sides can send messages.

Use cases:

- Chat applications.
- Multiplayer games.
- Collaborative editing.
- Real-time bidding.

### SSE

Server-Sent Events allow the server to continuously push events to the client over an HTTP connection.

```text
Client --------> Server
Client <-------- Server Events
```

Communication is primarily one-way, from server to client.

Use cases:

- Notifications.
- Live dashboards.
- Progress updates.
- Streaming status changes.

### Comparison

| Feature | WebSockets | SSE |
|---|---|---|
| Communication | Bidirectional | Server to client |
| Transport | WebSocket protocol | HTTP |
| Reconnection | Application-managed | Built-in browser reconnection |
| Browser support | Broad | Broad |
| Typical use | Chat | Notifications |

**Senior-level follow-up: Can SSE replace WebSockets?**

Not when the application requires full-duplex communication.

For a chat system, WebSockets are generally a better fit because both client and server need to send messages.

---

## 17. What is an API Gateway?

**Interviewer:** Why do microservices use an API Gateway?

**Answer:**

An API Gateway is an entry point that sits between clients and backend services.

Instead of clients calling every microservice directly, they communicate through the gateway.

```text
             Clients
                |
                v
           API Gateway
                |
      +---------+---------+
      |         |         |
     Auth     Orders    Products
    Service  Service    Service
```

### Responsibilities

1. Request routing.
2. Authentication.
3. Rate limiting.
4. TLS termination.
5. Request validation.
6. Logging and tracing.
7. Response aggregation in suitable designs.

### Benefits

- Centralized entry point.
- Reduced client complexity.
- Consistent security policies.
- Simplified routing.

### Challenges

- Potential bottleneck.
- Additional network hop.
- Single logical point of failure if not deployed redundantly.
- Increased operational complexity.

**Senior-level follow-up: Should the API Gateway contain business logic?**

Generally, no.

It should handle cross-cutting concerns and routing.

Business rules should remain within the services that own the relevant domain.

---

## 18. How do you design error handling in REST APIs?

**Interviewer:** How should an API return errors?

**Answer:**

I prefer a consistent error response structure.

Example:

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "The requested quantity is unavailable",
    "request_id": "req_123"
  }
}
```

### Why not return raw internal errors?

Because internal errors may expose:

- Database details.
- SQL statements.
- File paths.
- Stack traces.
- Internal infrastructure information.

### Recommended practices

1. Use meaningful HTTP status codes.
2. Use stable machine-readable error codes.
3. Provide safe messages.
4. Include a request or correlation ID.
5. Log detailed errors internally.
6. Don't expose secrets or stack traces.

### Go example

```go
type APIError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
}

type ErrorResponse struct {
    Error APIError `json:"error"`
}

func writeError(
    w http.ResponseWriter,
    status int,
    code string,
    message string,
) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)

    _ = json.NewEncoder(w).Encode(
        ErrorResponse{
            Error: APIError{
                Code:    code,
                Message: message,
            },
        },
    )
}
```

---

## 19. What are common API security vulnerabilities?

**Interviewer:** How do you secure a backend API?

**Answer:**

I consider security at multiple layers.

### 1. Broken Authentication

Weak authentication or incorrect token validation.

Solution:

- Secure password hashing.
- Strong authentication.
- Token expiration and revocation.
- MFA where appropriate.

### 2. Broken Object-Level Authorization (BOLA)

A user accesses another user's resource by changing an ID.

Example:

```http
GET /orders/order_123
```

The server must verify that the authenticated user can access that specific order.

### 3. SQL Injection

Unsafe SQL construction.

Bad:

```go
query := "SELECT * FROM users WHERE email = '" + email + "'"
```

Good:

```go
err := db.QueryRow(
    ctx,
    "SELECT id FROM users WHERE email = $1",
    email,
).Scan(&id)
```

### 4. Cross-Site Scripting (XSS)

Malicious scripts execute in another user's browser.

Use output encoding, safe rendering, and an appropriate Content Security Policy.

### 5. Cross-Site Request Forgery (CSRF)

An attacker tricks a browser into sending an authenticated request.

Use appropriate CSRF protection when relying on browser cookies.

### 6. Sensitive Data Exposure

Avoid returning unnecessary sensitive fields.

### 7. Excessive Resource Consumption

Use rate limits, request-size limits, pagination limits, and execution deadlines.

**Senior-level follow-up: What is the difference between authentication and object-level authorization?**

Authentication establishes the identity.

Object-level authorization verifies whether that identity can access a particular resource.

For multi-tenant applications, checking only the user's role is insufficient.

---

## 20. How do you design a production-grade API in Go?

**Interviewer:** How would you structure a Go REST API?

**Answer:**

I prefer a structure that separates transport, business logic, and data access.

Example:

```text
internal/
├── customer/
│   ├── domain/
│   │   ├── customer.go
│   │   └── repository.go
│   │
│   ├── service/
│   │   └── customer_service.go
│   │
│   ├── repository/
│   │   └── postgres.go
│   │
│   └── handler/
│       └── http_handler.go
│
├── platform/
│   ├── database/
│   ├── logger/
│   ├── middleware/
│   └── observability/
│
cmd/
└── api/
    └── main.go
```

### Request flow

```text
HTTP Request
     |
     v
Middleware
     |
     v
Handler
     |
     v
Service
     |
     v
Repository
     |
     v
PostgreSQL
```

### Responsibilities

**Handler**

- Parse request.
- Validate transport-level input.
- Call service.
- Map result to HTTP response.

**Service**

- Execute business rules.
- Coordinate domain operations.
- Manage transaction boundaries where appropriate.

**Repository**

- Handle persistence.
- Execute SQL queries.
- Map database records.

### Important production considerations

- Request validation.
- Authentication and authorization.
- Context propagation.
- Timeouts.
- Structured logging.
- Metrics and tracing.
- Graceful shutdown.
- Database connection pooling.
- Rate limiting.
- Consistent error handling.
- Integration and unit testing.

**Senior-level follow-up: Why should business logic not live in HTTP handlers?**

Because it couples business rules to the transport layer.

Separating them makes the logic easier to test, reuse, and expose through other transports such as gRPC or background workers.

---

# Practical API Design Scenario

## Design an API for a multi-tenant CRM.

**Interviewer:** Design APIs for organizations, customers, and leads.

**Answer:**

I'd start with resource-oriented endpoints.

### Organizations

```http
POST   /api/v1/organizations
GET    /api/v1/organizations/{id}
PATCH  /api/v1/organizations/{id}
```

### Customers

```http
POST   /api/v1/customers
GET    /api/v1/customers
GET    /api/v1/customers/{id}
PATCH  /api/v1/customers/{id}
DELETE /api/v1/customers/{id}
```

### Leads

```http
POST   /api/v1/leads
GET    /api/v1/leads
GET    /api/v1/leads/{id}
PATCH  /api/v1/leads/{id}
POST   /api/v1/leads/{id}/convert
```

### Example request

```http
POST /api/v1/customers
Authorization: Bearer <access_token>
Content-Type: application/json
```

```json
{
  "name": "Ahmed Mohamed",
  "email": "ahmed@example.com",
  "phone": "+201001234567"
}
```

### Example response

```http
HTTP/1.1 201 Created
```

```json
{
  "id": "cus_123",
  "name": "Ahmed Mohamed",
  "email": "ahmed@example.com",
  "created_at": "2026-12-30T20:00:00Z"
}
```

### Multi-tenancy considerations

The backend should:

1. Authenticate the user.
2. Resolve their organization membership.
3. Validate permissions.
4. Apply `org_id` filtering to database operations.
5. Enforce tenant isolation at the data-access layer.
6. Never trust a client-supplied `org_id` without authorization checks.

For example:

```sql
SELECT *
FROM customers
WHERE id = $1
AND org_id = $2;
```

The organization ID should come from trusted authenticated context, not blindly from request input.

---

# Quick Interview Assessment

Try answering these without looking back.

1. What are the six REST constraints?
2. What is the difference between PUT and PATCH?
3. Explain 401 vs 403.
4. What makes an HTTP method idempotent?
5. REST vs RPC vs GraphQL?
6. Why use gRPC internally?
7. What are the four gRPC communication types?
8. What is Protocol Buffers?
9. How do you handle breaking API changes?
10. JWT vs OAuth2 vs OpenID Connect?
11. Access token vs refresh token?
12. How does distributed rate limiting work?
13. WebSockets vs SSE?
14. What responsibilities belong in an API Gateway?
15. How do you prevent BOLA in a multi-tenant application?

---

**Next:** [Part 12 — Software Engineering, Testing & Code Quality](part-12-software-engineering-testing-and-code-quality.md)
