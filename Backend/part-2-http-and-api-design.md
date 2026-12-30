# PART 2 — HTTP & API Design

## 9. What are HTTP methods, and when should you use them?

**Answer:**

HTTP methods describe the intended operation on a resource.

| Method | Purpose | Idempotent? |
|--------|--------|--------|
| GET | Retrieve resource | Yes |
| POST | Create/process resource | Not necessarily |
| PUT | Replace resource | Yes |
| PATCH | Partially update resource | Not necessarily |
| DELETE | Delete resource | Yes |
| HEAD | Retrieve headers only | Yes |
| OPTIONS | Discover communication options | Yes |

**Follow-up: What does idempotency mean?**

An operation is idempotent if executing it multiple times has the same intended effect on the resource as executing it once.

For example:

```http
DELETE /users/123
```

Deleting the same user multiple times should leave the user deleted.

However, the HTTP response codes might differ between requests.

**Important:** Idempotency is about the resulting state, not necessarily identical responses.

---

## 10. What is the difference between PUT and PATCH?

**Answer:**

PUT generally replaces the entire resource representation.

PATCH modifies specific fields.

Example:

Existing user:

```json
{
  "name": "Eslam",
  "email": "eslam@example.com",
  "age": 28
}
```

PUT:

```http
PUT /users/1
```

```json
{
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "age": 30
}
```

PATCH:

```http
PATCH /users/1
```

```json
{
  "name": "Ahmed"
}
```

PUT replaces the resource representation, whereas PATCH updates selected fields according to the patch format and application semantics.

---

## 11. Explain the most important HTTP status codes.

**Answer:**

HTTP status codes are divided into five categories.

| Range | Meaning |
|--------|--------|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Important codes:

| Code | Meaning |
|--------|--------|
| 200 | OK |
| 201 | Created |
| 202 | Accepted for processing |
| 204 | No Content |
| 301 | Permanent Redirect |
| 302 | Temporary Redirect |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized / Authentication required |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

**Follow-up: What is the difference between 401 and 403?**

- 401: The request lacks valid authentication credentials.
- 403: The server understands the request but refuses to authorize it.

Example:

A user without a valid JWT receives 401.

An authenticated user trying to access an admin-only resource receives 403.

---

## 12. What is REST, and what are its principles?

**Answer:**

REST (Representational State Transfer) is an architectural style for designing network-based applications.

Its main constraints are:

1. Client-server architecture.
2. Stateless communication.
3. Cacheability.
4. Uniform interface.
5. Layered system.
6. Code on demand (optional).

Example:

```http
GET    /users
GET    /users/123
POST   /users
PUT    /users/123
PATCH  /users/123
DELETE /users/123
```

**Follow-up: What does stateless mean?**

Each request must contain the information necessary for the server to process it.

The server shouldn't depend on remembering client session state from a previous request.

For example, a JWT can carry the authentication claims needed to authenticate each request.

Note that stateless APIs can still use databases, caches, and other shared infrastructure.

---

## 13. What is pagination, and what are its types?

**Answer:**

Pagination divides a large dataset into smaller chunks to reduce response size and database load.

There are two common approaches.

**Offset-based pagination:**

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 100;
```

Advantages:

- Simple implementation.
- Easy to navigate to a specific page.

Disadvantages:

- Large offsets can become expensive.
- Concurrent inserts/deletes can cause inconsistent results.

**Cursor-based pagination:**

```sql
SELECT *
FROM products
WHERE id > 100
ORDER BY id
LIMIT 20;
```

Advantages:

- More efficient for large datasets with suitable indexes.
- Better suited to continuously changing datasets.

Disadvantages:

- More complicated implementation.
- Random page access is difficult.

**Senior-level follow-up: Which would you choose for millions of records?**

I would generally choose cursor-based pagination, using a stable, indexed ordering key.

For example, if ordering by creation time:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The compound cursor prevents ambiguity when multiple records have the same timestamp.

---

## 14. What is API versioning, and why is it important?

**Answer:**

API versioning allows an API to evolve without breaking existing clients.

Common approaches:

**URL versioning:**

```http
/api/v1/users
/api/v2/users
```

**Header versioning:**

```http
Accept: application/vnd.company.v2+json
```

**Query parameter versioning:**

```http
/api/users?version=2
```

I generally prefer URL versioning because it is explicit, simple to debug, and easy to document.

**Follow-up: When should you create a new API version?**

When introducing breaking changes, such as:

- Removing fields.
- Changing field types.
- Changing endpoint behavior.
- Changing required request parameters.
- Changing response structure incompatibly.

Adding optional response fields is usually backward-compatible, assuming clients tolerate unknown fields.

---

## 15. What is idempotency in API design, and how would you implement it?

**Answer:**

Idempotency ensures that retrying the same logical request doesn't produce duplicate side effects.

It is particularly important for:

- Payments.
- Order creation.
- Wallet transactions.
- Booking systems.
- Auction bidding.

Example:

A client submits a payment request, but the response times out.

The client doesn't know whether the payment succeeded, so it retries.

Without idempotency, the user could be charged twice.

**Implementation:**

1. Client sends an idempotency key.

```http
POST /payments
Idempotency-Key: abc-123
```

2. Backend checks whether the key already exists.
3. If it exists, return the previously stored result.
4. Otherwise, process the operation.
5. Store the key, request fingerprint, and result atomically with the business operation.

Example database table:

```sql
CREATE TABLE idempotency_keys (
    key VARCHAR(255) PRIMARY KEY,
    request_hash VARCHAR(255) NOT NULL,
    response JSONB,
    status VARCHAR(30),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Senior-level consideration:**

The idempotency record and business operation must be coordinated transactionally. Concurrent requests with the same key must not both execute the business operation.

Also, if the same key is reused with a different request payload, the backend should reject it.

---

**Next:** [Part 3 — Real-World Backend Questions](part-3-real-world-backend-questions.md)
