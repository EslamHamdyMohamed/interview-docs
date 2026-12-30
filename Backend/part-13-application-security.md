# PART 13 — Application Security & Secure Backend Development

**Target level:** Senior Backend Engineer (Go)  
**Goal:** Understand how to design, implement, and operate secure backend systems, especially APIs and microservices.

Security is not just about authentication. A secure backend must protect data, enforce permissions, validate inputs, manage secrets, and handle failures safely.

We'll cover 20 important interview topics.

---

# 1. What is the OWASP Top 10?

### Interview Question
What is OWASP, and why is it important?

### Answer

OWASP is an organization that provides resources and guidance for improving application security.

The OWASP Top 10 highlights major categories of web application security risks.

The 2025 edition includes:

| # | Risk | Explanation |
|---|---|---|
| 1 | Broken Access Control | Users access resources they shouldn't |
| 2 | Security Misconfiguration | Insecure application or infrastructure settings |
| 3 | Software Supply Chain Failures | Vulnerable or compromised dependencies and build processes |
| 4 | Cryptographic Failures | Sensitive data isn't properly protected |
| 5 | Injection | Untrusted input changes the meaning of a command or query |
| 6 | Insecure Design | Security weaknesses exist in the design |
| 7 | Authentication Failures | Authentication mechanisms are weak or incorrectly implemented |
| 8 | Software or Data Integrity Failures | Software or data cannot be trusted |
| 9 | Security Logging and Alerting Failures | Security events aren't adequately detected |
| 10 | Mishandling of Exceptional Conditions | Errors and exceptional states create security weaknesses |

### Senior-Level Follow-up

**Is OWASP Top 10 a complete security checklist?**

No.

It's an awareness document, not a complete security standard.

We should also consider:
- Threat modeling.
- Secure coding practices.
- Dependency scanning.
- Penetration testing.
- Infrastructure security.
- Security monitoring.

---

# 2. What is the difference between Authentication and Authorization?

### Interview Question
Explain authentication and authorization.

### Answer

**Authentication (AuthN)** answers:

> Who are you?

**Authorization (AuthZ)** answers:

> What are you allowed to do?

Example:

A user logs into a real-estate CRM.

```text
Login
  |
  v
Authentication
  |
  v
Identity Verified
  |
  v
Authorization
  |
  v
Check Permissions
  |
  v
Access Granted / Denied
```

Authentication verifies the user's identity.

Authorization checks whether that identity can perform an operation on a resource.

### Example

```go
func UpdateProperty(
    ctx context.Context,
    userID string,
    propertyID string,
) error {
    // Verify the user has permission
    // to update this property.

    return nil
}
```

The important point is that a logged-in user isn't automatically allowed to update every property.

### Senior-Level Follow-up

**Where should authorization happen?**

At the backend, close to the resource and business operation.

Frontend permission checks are useful for user experience, but they cannot be trusted as a security boundary.

---

# 3. What is Broken Access Control?

### Interview Question
What is Broken Access Control?

### Answer

It happens when an application doesn't properly enforce authorization rules.

Consider this endpoint:

```http
GET /api/orders/1001
```

User A owns order `1001`.

User B changes the ID:

```http
GET /api/orders/1002
```

If the application returns User A's order without checking ownership or permission, we have an authorization vulnerability.

This is commonly called **IDOR (Insecure Direct Object Reference)**.

### Bad implementation

```go
func GetOrder(c *gin.Context) {
    orderID := c.Param("id")

    order, err := repo.GetByID(c.Request.Context(), orderID)
    if err != nil {
        c.JSON(500, gin.H{"error": "internal error"})
        return
    }

    c.JSON(200, order)
}
```

The code retrieves the order but doesn't check whether the current user can access it.

### Better implementation

```go
func GetOrder(c *gin.Context) {
    userID := c.GetString("user_id")
    orderID := c.Param("id")

    order, err := repo.GetByIDAndUserID(
        c.Request.Context(),
        orderID,
        userID,
    )
    if err != nil {
        c.JSON(404, gin.H{"error": "order not found"})
        return
    }

    c.JSON(200, order)
}
```

The repository query can enforce ownership:

```sql
SELECT *
FROM orders
WHERE id = $1
  AND user_id = $2;
```

### Senior-Level Follow-up

**Should we return 403 or 404?**

- `403 Forbidden`: The resource exists, but the user isn't allowed to access it.
- `404 Not Found`: The resource doesn't exist, or the application intentionally hides its existence.

The choice depends on the API's security and information-disclosure policy.

---

# 4. What is SQL Injection?

### Interview Question
Explain SQL injection and how to prevent it.

### Answer

SQL injection occurs when untrusted input is incorporated into SQL statements in a way that changes the intended query.

### Vulnerable implementation

```go
query := fmt.Sprintf(
    "SELECT * FROM users WHERE email = '%s'",
    email,
)

rows, err := db.QueryContext(ctx, query)
```

An attacker could provide specially crafted input that changes the SQL statement.

### Secure implementation

Use parameterized queries:

```go
query := `
    SELECT id, email
    FROM users
    WHERE email = $1
`

row := db.QueryRowContext(ctx, query, email)
```

PostgreSQL receives the SQL statement and the parameter separately.

### How to prevent SQL injection?

1. Use parameterized queries.
2. Avoid building SQL through string concatenation.
3. Validate input.
4. Use least-privilege database accounts.
5. Avoid exposing detailed database errors.
6. Review dynamic query construction carefully.

### Senior-Level Follow-up

**Can we parameterize SQL column names?**

Generally, SQL parameters represent values, not identifiers such as table or column names.

For dynamic sorting, use an allowlist:

```go
allowedColumns := map[string]bool{
    "created_at": true,
    "price":      true,
    "name":       true,
}

if !allowedColumns[sortBy] {
    return errors.New("invalid sort field")
}
```

Then safely construct the query using the validated identifier.

---

# 5. What are XSS and CSRF?

### Interview Question
Explain Cross-Site Scripting and Cross-Site Request Forgery.

### Answer

## XSS — Cross-Site Scripting

XSS occurs when an attacker injects malicious scripts into content that is executed in another user's browser.

Example:

An application displays user-generated comments without proper output encoding.

An attacker submits HTML containing a malicious script.

### Prevention

- Context-aware output encoding.
- Safe templating.
- Avoid unsafe HTML rendering.
- Content Security Policy (CSP).
- Sanitize HTML when rich HTML is intentionally supported.

For Go, `html/template` automatically performs contextual escaping when used correctly.

## CSRF — Cross-Site Request Forgery

CSRF occurs when a browser is tricked into sending an authenticated request to a website without the user's intention.

For example:

A user is logged into a banking application. Another website attempts to make the user's browser submit an unauthorized transfer request.

### Prevention

- CSRF tokens.
- `SameSite` cookie settings.
- Validate `Origin` or `Referer` where appropriate.
- Avoid state-changing GET requests.

### Important distinction

CSRF is particularly relevant when authentication credentials are automatically attached by the browser, such as cookies.

A bearer token manually added to an Authorization header is generally less exposed to classic CSRF, although XSS can still steal or misuse credentials.

---

# 6. What is SSRF?

### Interview Question
What is Server-Side Request Forgery?

### Answer

SSRF occurs when an attacker tricks the backend into making requests to unintended destinations.

Example:

Your application allows users to submit an image URL:

```json
{
  "image_url": "https://example.com/image.png"
}
```

Your backend downloads the image.

An attacker submits a URL pointing to an internal service instead.

```text
User
 |
 v
Backend
 |
 v
Internal Service
```

The backend may unintentionally access:

- Internal APIs.
- Cloud metadata endpoints.
- Private network services.
- Administrative interfaces.

### Prevention

1. Prefer allowlisting trusted domains.
2. Restrict access to private, loopback, and link-local IP ranges.
3. Validate DNS resolution.
4. Revalidate destinations after redirects.
5. Disable redirects when unnecessary.
6. Apply outbound network restrictions.
7. Set request timeouts and response-size limits.

### Senior-Level Follow-up

**Why isn't validating the URL hostname enough?**

Because DNS resolution can change between validation and connection, and redirects can lead to another destination.

This is one reason SSRF protection should be implemented at both application and network levels.

---

# 7. How Should Passwords Be Stored?

### Interview Question
Should passwords be encrypted or hashed?

### Answer

Passwords should be stored using a dedicated password-hashing algorithm, not reversible encryption.

A password hash is one-way.

When a user logs in:

```text
User Password
      |
      v
Password Hashing Algorithm
      |
      v
Compare With Stored Hash
      |
      v
Authenticated / Rejected
```

Recommended algorithms include:

- Argon2id.
- bcrypt.
- scrypt.

Argon2id is a strong general-purpose choice.

### Go example

Using `golang.org/x/crypto/argon2`:

```go
func HashPassword(password string) ([]byte, []byte) {
    salt := make([]byte, 16)

    if _, err := rand.Read(salt); err != nil {
        panic(err)
    }

    hash := argon2.IDKey(
        []byte(password),
        salt,
        3,
        64*1024,
        4,
        32,
    )

    return hash, salt
}
```

For production, don't persist the hash and salt as unrelated raw fields without a format. Store a versioned password-hash representation containing the algorithm parameters and salt, so parameters can be upgraded later.

Also, use parameters benchmarked for your deployment environment.

### Senior-Level Follow-up

**Why do we need a salt?**

A salt is a unique random value added to each password before hashing.

It helps prevent:
- Identical passwords producing identical stored hashes.
- Effective use of precomputed rainbow tables.
- Efficient reuse of cracking work across users.

A salt doesn't need to be secret.

---

# 8. What is JWT?

### Interview Question
Explain JSON Web Tokens and how they work.

### Answer

JWT is a compact token format commonly used to represent claims between systems.

A JWT has three parts:

```text
Header.Payload.Signature
```

Example:

```text
eyJhbGciOiJIUzI1NiJ9
.
eyJzdWIiOiIxMjMiLCJleHAiOjE3MDAwMDAwMDB9
.
signature
```

### Header

Contains metadata such as the signing algorithm.

### Payload

Contains claims such as:

```json
{
  "sub": "user-123",
  "role": "admin",
  "exp": 1893456000
}
```

### Signature

Used to verify that the token hasn't been modified and was signed by a trusted party.

### Important

A signed JWT is not necessarily encrypted.

Its payload is usually readable by anyone who possesses the token.

Don't put passwords, secrets, or sensitive personal data in ordinary signed JWT payloads.

### JWT authentication flow

```text
Client
  |
  | Login credentials
  v
Auth Service
  |
  | Verify credentials
  v
Generate Access Token
  |
  v
Client stores token
  |
  | Authorization: Bearer <token>
  v
Backend verifies token
  |
  v
Access granted
```

### Senior-Level Follow-up

**What claims should we validate?**

At minimum, as applicable:

- Signature.
- Expiration (`exp`).
- Issuer (`iss`).
- Audience (`aud`).
- Not-before (`nbf`).
- Subject (`sub`).

Also explicitly allow only expected signing algorithms.

---

# 9. What is the difference between Access Tokens and Refresh Tokens?

### Interview Question
Why do we use refresh tokens?

### Answer

An access token is used to access protected resources.

A refresh token is used to obtain a new access token after the previous one expires.

| Access Token | Refresh Token |
|---|---|
| Short lifetime | Longer lifetime |
| Sent to APIs | Sent to the authentication server |
| Grants resource access | Obtains new access tokens |
| Usually stateless validation | Often tracked server-side |

Example:

```text
Login
  |
  v
Access Token (15 minutes)
Refresh Token (7 days)
  |
  v
Access Token Expires
  |
  v
Send Refresh Token
  |
  v
Validate Refresh Token
  |
  v
Issue New Access Token
```

### Security best practices

- Use short-lived access tokens.
- Rotate refresh tokens.
- Detect refresh-token reuse.
- Revoke compromised sessions.
- Store refresh tokens securely.
- Use TLS.
- Apply appropriate cookie settings when using cookies.

### Senior-Level Follow-up

**How do you revoke a JWT?**

A self-contained JWT remains valid until its expiration unless the system adds revocation mechanisms.

Possible approaches:

1. Short-lived access tokens.
2. Token denylist.
3. Token version or session version stored server-side.
4. Revoke refresh tokens and associated sessions.
5. Use opaque tokens with server-side introspection.

Each approach has trade-offs involving state, latency, and operational complexity.

---

# 10. Explain OAuth 2.0 and OpenID Connect

### Interview Question
What is the difference between OAuth 2.0 and OIDC?

### Answer

**OAuth 2.0** is an authorization framework.

It allows an application to obtain limited access to resources on behalf of a user or another client.

**OpenID Connect (OIDC)** is an identity layer built on top of OAuth 2.0.

It provides standardized authentication and identity information.

Example:

You use Google to sign in to an application.

```text
Your Application
      |
      v
Google Authorization Server
      |
      v
User Authentication
      |
      v
ID Token + Access Token
      |
      v
Your Application
```

- ID Token: Contains identity claims.
- Access Token: Used to access protected resources.

### Important OAuth 2.0 flows

| Flow | Typical use |
|---|---|
| Authorization Code + PKCE | Web and mobile user authentication |
| Client Credentials | Service-to-service authorization |
| Device Authorization | Devices with limited input capabilities |

Avoid the deprecated implicit and resource-owner-password flows.

### Senior-Level Follow-up

**When would you use Client Credentials?**

For machine-to-machine communication where a service needs to access another service without acting on behalf of an individual user.

---

# 11. What is RBAC?

### Interview Question
Explain Role-Based Access Control.

### Answer

RBAC grants permissions based on roles.

Example:

```text
User
 |
 v
Role
 |
 v
Permissions
```

A real-estate CRM might have:

| Role | Permissions |
|---|---|
| Admin | Manage organization and users |
| Manager | Manage teams and deals |
| Agent | Manage assigned leads |
| Viewer | Read permitted resources |

A possible database model:

```text
users
roles
permissions
user_roles
role_permissions
```

### Example

```go
type Permission string

const (
    PermissionReadLead   Permission = "lead:read"
    PermissionUpdateLead Permission = "lead:update"
    PermissionDeleteLead Permission = "lead:delete"
)
```

Authorization:

```go
func HasPermission(
    userPermissions map[Permission]bool,
    required Permission,
) bool {
    return userPermissions[required]
}
```

### Senior-Level Follow-up

**Is RBAC sufficient for every application?**

Not always.

Sometimes we need additional rules based on:

- Resource ownership.
- Organization.
- Team membership.
- Resource status.
- User attributes.

This leads to ABAC (Attribute-Based Access Control) or policy-based authorization.

For example, an agent may update only leads assigned to their team, even if they have general lead-update permission.

---

# 12. How Do You Secure Multi-Tenant Applications?

### Interview Question
How do you prevent one tenant from accessing another tenant's data?

### Answer

This is especially important in SaaS applications.

Imagine a CRM serving multiple organizations:

```text
Organization A
   |
   +-- Users
   +-- Leads
   +-- Deals

Organization B
   |
   +-- Users
   +-- Leads
   +-- Deals
```

Every tenant-owned resource should be scoped to the correct organization.

### Example

Bad query:

```sql
SELECT *
FROM leads
WHERE id = $1;
```

Better query:

```sql
SELECT *
FROM leads
WHERE id = $1
  AND org_id = $2;
```

The `org_id` must come from trusted, authenticated context—not blindly from a client-supplied request parameter.

### Additional protection

1. Enforce tenant scope in repositories.
2. Use authorization checks.
3. Consider PostgreSQL Row-Level Security.
4. Include tenant IDs in relevant unique constraints.
5. Ensure background workers preserve tenant context.
6. Test cross-tenant access explicitly.
7. Avoid cache-key collisions across tenants.

Example Redis key:

```text
org:{org_id}:lead:{lead_id}
```

### Senior-Level Follow-up

**What if a developer forgets the `org_id` condition in a query?**

Database Row-Level Security can provide defense in depth.

Example:

```sql
ALTER TABLE leads ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy
ON leads
USING (
    org_id = current_setting('app.current_org_id')::text
);
```

In production, you must ensure the tenant context is set safely for every transaction and cannot be manipulated by untrusted callers. Connection pooling and transaction-scoped settings need careful handling.

---

# 13. What is Rate Limiting, and Why Is It a Security Mechanism?

### Interview Question
How does rate limiting protect backend services?

### Answer

Rate limiting restricts how many requests a client can make within a defined period.

It protects against:

- Brute-force attacks.
- Credential stuffing.
- API abuse.
- Excessive resource consumption.
- Certain denial-of-service patterns.

Common algorithms:

1. Fixed Window.
2. Sliding Window.
3. Token Bucket.
4. Leaky Bucket.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Rate Limiter
  |
  +---- Allowed ----> Backend
  |
  +---- Rejected ---> HTTP 429
```

### Example HTTP response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

### Where should rate limiting happen?

Potential layers include:

- CDN/WAF.
- API Gateway.
- Application service.
- Authentication endpoints.
- Expensive background-job submission endpoints.

### Senior-Level Follow-up

**How do you rate-limit a distributed application?**

Use a shared coordination mechanism, such as Redis, when a global limit must apply across multiple instances.

The algorithm and Redis operation should be designed to avoid race conditions.

Also consider different limits per:
- IP address.
- User ID.
- API key.
- Organization.
- Endpoint.

---

# 14. What is the difference between Encryption and Hashing?

### Interview Question
Explain encryption, hashing, and encoding.

### Answer

These concepts are different.

| Concept | Reversible? | Purpose |
|---|---|---|
| Encryption | Yes, with the key | Protect confidentiality |
| Hashing | No practical reversal | Integrity, password verification |
| Encoding | Yes, without a secret key | Represent data in another format |

Examples:

**Encryption:**
- AES-GCM.
- ChaCha20-Poly1305.

**Hashing:**
- SHA-256.
- SHA-3.
- Argon2id for password hashing.

**Encoding:**
- Base64.
- URL encoding.

### Senior-Level Follow-up

**Should we use SHA-256 to store passwords?**

No.

SHA-256 is designed to be fast, which makes brute-force attacks much easier.

Use a dedicated password-hashing algorithm such as Argon2id, bcrypt, or scrypt.

---

# 15. How Do You Manage Secrets in Production?

### Interview Question
Where should we store database passwords, API keys, and JWT signing keys?

### Answer

Secrets should not be hardcoded or committed to Git.

Bad:

```go
const DBPassword = "my-secret-password"
```

Better approaches include:

- HashiCorp Vault.
- AWS Secrets Manager.
- Google Secret Manager.
- Azure Key Vault.
- Kubernetes Secrets with appropriate encryption and access controls.

### Good practices

1. Centralize secret management.
2. Restrict access using least privilege.
3. Rotate secrets periodically and after compromise.
4. Avoid logging secrets.
5. Audit secret access.
6. Use separate secrets per environment.
7. Secure secret delivery to workloads.

### Senior-Level Follow-up

**Are Kubernetes Secrets encrypted automatically?**

Kubernetes Secrets are base64-encoded, not inherently encrypted at rest by virtue of that encoding.

Configure encryption at rest, restrict RBAC permissions, and consider an external secrets manager.

---

# 16. What is TLS, and Why Is It Important?

### Interview Question
How does HTTPS protect communication?

### Answer

TLS provides:

1. Confidentiality.
2. Integrity.
3. Server authentication.

It protects data exchanged between clients and servers against eavesdropping and tampering.

Example:

```text
Client
  |
  | TLS Handshake
  v
Server Certificate Validation
  |
  v
Secure Session Established
  |
  v
Encrypted HTTP Communication
```

### Senior-Level Follow-up

**What is Mutual TLS (mTLS)?**

In normal TLS, the client verifies the server's certificate.

With mTLS, both parties authenticate using certificates.

It is commonly used in service-to-service communication.

---

# 17. What is CORS?

### Interview Question
Explain Cross-Origin Resource Sharing.

### Answer

CORS is a browser security mechanism that controls whether a web page from one origin can access resources from another origin.

Example:

```text
Frontend: https://app.example.com
Backend:  https://api.example.com
```

The backend can explicitly allow the frontend origin.

Example Go/Gin configuration:

```go
router.Use(cors.New(cors.Config{
    AllowOrigins: []string{
        "https://app.example.com",
    },
    AllowMethods: []string{
        "GET",
        "POST",
        "PUT",
        "PATCH",
        "DELETE",
    },
    AllowHeaders: []string{
        "Authorization",
        "Content-Type",
    },
}))
```

### Senior-Level Follow-up

**Is CORS an authentication or authorization mechanism?**

No.

CORS is enforced by browsers and controls cross-origin access to responses. It does not prevent direct HTTP requests from scripts, command-line tools, or other servers.

The backend must still enforce authentication and authorization.

---

# 18. What is Input Validation?

### Interview Question
Why is input validation important?

### Answer

Input validation ensures that incoming data conforms to the expected format and business rules.

For example, when creating a product:

```json
{
  "name": "Laptop",
  "price": 1200,
  "quantity": 10
}
```

We should validate:

- Name isn't empty.
- Price is positive.
- Quantity isn't negative.
- Input sizes are reasonable.
- Enum values are valid.
- User has permission to create the product.

Go example:

```go
type CreateProductRequest struct {
    Name     string `json:"name"`
    Price    int64  `json:"price"`
    Quantity int    `json:"quantity"`
}

func ValidateProduct(req CreateProductRequest) error {
    if strings.TrimSpace(req.Name) == "" {
        return errors.New("name is required")
    }

    if req.Price <= 0 {
        return errors.New("price must be positive")
    }

    if req.Quantity < 0 {
        return errors.New("quantity cannot be negative")
    }

    return nil
}
```

### Senior-Level Follow-up

**Is input validation enough to prevent SQL injection?**

No.

Validation helps enforce expected input, but parameterized queries are the primary SQL injection defense.

Validation and secure query construction solve different problems.

---

# 19. What is the Principle of Least Privilege?

### Interview Question
Explain the principle of least privilege.

### Answer

Every user, service, or component should have only the permissions necessary to perform its responsibilities.

Example:

```text
Order Service
    |
    +---- Can read products
    |
    +---- Can create orders
    |
    +---- Cannot modify user roles
    |
    +---- Cannot access unrelated customer data
```

In practice:

- Database users should have limited permissions.
- Services should use separate credentials.
- Kubernetes workloads should have minimal RBAC permissions.
- Developers shouldn't automatically have production access.
- API keys should be scoped to required operations.

### Senior-Level Follow-up

**Why shouldn't every microservice use the same database credentials?**

Because a compromise of one service could expose the permissions of every service.

Separate identities and credentials reduce the blast radius.

---

# 20. How Do You Perform Threat Modeling?

### Interview Question
What is threat modeling, and how do you apply it?

### Answer

Threat modeling is a structured process for identifying potential security threats before or during system design.

One common approach is STRIDE:

| Category | Meaning | Example |
|---|---|---|
| S | Spoofing | Attacker impersonates a user |
| T | Tampering | Attacker modifies an order |
| R | Repudiation | User denies performing an action |
| I | Information Disclosure | Customer data is exposed |
| D | Denial of Service | API becomes unavailable |
| E | Elevation of Privilege | User gains admin permissions |

### Example: Real Estate CRM

Consider:

```text
Frontend
   |
   v
API Gateway
   |
   v
CRM Backend
   |
   +---- PostgreSQL
   |
   +---- Redis
   |
   +---- Object Storage
```

Potential threats:

| Component | Threat | Mitigation |
|---|---|---|
| API Gateway | Brute-force login | Rate limiting |
| CRM Backend | Broken access control | Authorization checks |
| PostgreSQL | SQL injection | Parameterized queries |
| Redis | Cross-tenant cache leakage | Tenant-scoped keys |
| Object Storage | Unauthorized file access | Signed URLs and authorization |
| Authentication | Token theft | Short-lived tokens and secure storage |

### Senior-Level Follow-up

**When should threat modeling happen?**

Ideally during system design, before implementation.

It should also be revisited when:
- New features are introduced.
- Trust boundaries change.
- New integrations are added.
- The system's architecture changes.
- Security incidents reveal new risks.

---

# Real-World Senior Engineer Scenario

## Scenario: Your Multi-Tenant CRM Has a Data Leakage Vulnerability

A customer reports that they can access a lead belonging to another organization by changing the lead ID in the URL.

Example:

```http
GET /api/leads/lead-123
Authorization: Bearer <token>
```

The lead belongs to Organization A, but the user belongs to Organization B.

### Question 1: What vulnerability is this?

This is Broken Access Control, specifically an IDOR-style vulnerability.

### Question 2: How would you fix it?

First, ensure the authenticated user's organization is obtained from trusted authentication context.

Then scope the database query:

```sql
SELECT *
FROM leads
WHERE id = $1
  AND org_id = $2;
```

Also verify resource-level permissions.

### Question 3: Is this enough?

Not necessarily.

I would investigate all other resource access paths:

- Update lead.
- Delete lead.
- Export leads.
- Search leads.
- Background jobs.
- WebSocket subscriptions.
- Cached lead data.
- File attachments.

A security fix must cover every path, not just the endpoint that exposed the issue.

### Question 4: How would you prevent recurrence?

1. Add cross-tenant integration tests.
2. Introduce centralized tenant-scoping patterns.
3. Consider PostgreSQL RLS.
4. Audit all resource access endpoints.
5. Add security regression tests to CI.
6. Monitor suspicious cross-tenant access attempts.

---

# Part 13 — Quick Assessment

Try answering these questions as if you're in a senior backend interview.

1. What is the OWASP Top 10?
2. What's the difference between authentication and authorization?
3. Explain IDOR with a real example.
4. How do you prevent SQL injection in Go?
5. What's the difference between XSS and CSRF?
6. Explain SSRF and how to mitigate it.
7. Why should passwords use Argon2id instead of SHA-256?
8. Explain JWT structure and validation.
9. What's the difference between access and refresh tokens?
10. What's the difference between OAuth 2.0 and OIDC?
11. Explain RBAC vs ABAC.
12. How do you enforce tenant isolation in PostgreSQL?
13. How does distributed rate limiting work?
14. What's the difference between encryption, hashing, and encoding?
15. How do you manage secrets in Kubernetes?
16. What is mTLS?
17. Is CORS a security boundary?
18. How do you perform threat modeling?

---

**Next:** [Part 14 — System Design & Architecture Interviews](part-14-system-design-and-architecture-interviews.md)
