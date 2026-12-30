# PART 9 — Databases & Database Internals
### Senior Backend Engineer Interview Preparation

For a senior backend engineer, knowing SQL is not enough. You should understand how databases execute queries, manage concurrent transactions, store data, and handle high workloads.

We'll focus on **PostgreSQL**, with practical examples relevant to Go backend development.

---

## 1. What is an index, and why do we need it?

**Interviewer:** What is a database index?

**Answer:**

An index is a data structure that helps the database find rows without scanning the entire table.

Imagine we have a table containing 10 million users.

```sql
SELECT *
FROM users
WHERE email = 'eslam@example.com';
```

Without an index, PostgreSQL might perform a sequential scan, checking rows until it finds the matching email.

With an index, it can locate the matching row much faster.

Create an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

**How does it work?**

PostgreSQL commonly uses B-tree indexes.

Instead of checking every row, the database navigates through a balanced tree to find the relevant index entry.

**Advantages:**

- Faster reads.
- Faster filtering.
- Faster joins in suitable queries.
- Can help with sorting and range queries.

**Disadvantages:**

- Requires additional storage.
- Slows down INSERT, UPDATE, and DELETE operations because indexes must be maintained.
- Requires maintenance and can contribute to database overhead.

**Senior-level follow-up: Should we index every column?**

No.

Indexes improve reads but introduce write and storage costs.

I would create indexes based on actual query patterns and validate their usefulness using `EXPLAIN ANALYZE`.

---

## 2. What is the difference between B-tree and Hash indexes?

**Interviewer:** Explain the difference.

**Answer:**

Both are index data structures, but they support different access patterns.

### B-tree index

B-tree is the default and most commonly used PostgreSQL index type.

It supports:

- Equality: `=`
- Range: `>`, `<`, `BETWEEN`
- Sorting: `ORDER BY`
- Prefix-like range searches where the operator class and collation permit them.

Example:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at);
```

Useful for:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-01-01'
ORDER BY created_at;
```

### Hash index

Hash indexes are designed for equality comparisons.

```sql
CREATE INDEX idx_users_email_hash
ON users USING HASH(email);
```

Useful for:

```sql
SELECT *
FROM users
WHERE email = 'eslam@example.com';
```

### Comparison

| Feature | B-tree | Hash |
|---|---|---|
| Equality | Yes | Yes |
| Range queries | Yes | No |
| Sorting | Yes | No |
| General-purpose | Yes | No |
| PostgreSQL default | Yes | No |

**Senior-level answer:**

I generally start with B-tree because it supports more query patterns. I would consider Hash only when workload measurements demonstrate a benefit for equality-heavy queries.

---

## 3. What is a composite index?

**Interviewer:** What happens when we index multiple columns?

**Answer:**

A composite index is an index built using multiple columns.

Example:

```sql
CREATE INDEX idx_orders_org_status
ON orders(org_id, status);
```

It can help queries such as:

```sql
SELECT *
FROM orders
WHERE org_id = 'org_123'
AND status = 'completed';
```

However, column order matters.

### Leftmost prefix principle

For a B-tree index on:

```sql
(org_id, status, created_at)
```

The index is particularly useful for queries filtering by:

- `org_id`
- `org_id, status`
- `org_id, status, created_at`

It may also be useful for queries involving `org_id` and `created_at`, depending on the query and PostgreSQL's index capabilities, but it cannot generally use the later columns as efficiently without constraints on the leading columns.

**Example:**

```sql
SELECT *
FROM orders
WHERE org_id = 'org_123';
```

Can benefit from the index.

But:

```sql
SELECT *
FROM orders
WHERE status = 'completed';
```

Cannot generally use the index as efficiently because `org_id` is the leading column.

**Senior-level follow-up: How do you decide column order?**

I consider:

1. Query patterns.
2. Equality and range conditions.
3. Selectivity.
4. Sorting requirements.
5. Whether the index can serve multiple queries.

A common strategy is to put equality conditions before range conditions, but the actual query workload should determine the final design.

---

## 4. What is a covering index?

**Interviewer:** How can we avoid reading the actual table rows?

**Answer:**

A covering index contains all the columns required by a particular query.

For example:

```sql
CREATE INDEX idx_orders_org_status
ON orders(org_id, status)
INCLUDE (total_amount, created_at);
```

Query:

```sql
SELECT total_amount, created_at
FROM orders
WHERE org_id = 'org_123'
AND status = 'completed';
```

PostgreSQL may execute this query using an index-only scan.

This can reduce access to the table itself.

However, an index-only scan still depends on PostgreSQL's visibility map. If the visibility information is insufficient, PostgreSQL may need to visit the heap to verify row visibility.

**Senior-level takeaway:**

Covering indexes can improve read performance, but adding too many included columns increases index size and write overhead.

---

## 5. What is a partial index?

**Interviewer:** Can we index only some rows?

**Answer:**

Yes. A partial index indexes only rows matching a condition.

Example:

Imagine an orders table where most orders are completed, but we frequently query pending orders.

Instead of indexing every order:

```sql
CREATE INDEX idx_orders_pending
ON orders(created_at)
WHERE status = 'pending';
```

Query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at;
```

The index is smaller because it contains only pending orders.

**Real-world use cases:**

- Active users.
- Pending orders.
- Unprocessed jobs.
- Non-deleted records.
- Unexpired sessions.

**Senior-level follow-up:**

The query predicate must be compatible with the partial-index predicate for PostgreSQL to use it.

---

## 6. What is EXPLAIN ANALYZE?

**Interviewer:** How do you investigate a slow SQL query?

**Answer:**

I use `EXPLAIN ANALYZE` to understand how PostgreSQL executes a query and compare estimated costs with actual execution behavior.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE org_id = 'org_123';
```

It provides information such as:

- Execution plan.
- Scan types.
- Estimated rows.
- Actual rows.
- Execution time.
- Number of loops.
- Join strategies.

### Common scan types

**Sequential Scan**

PostgreSQL scans the table.

```text
Seq Scan on orders
```

This isn't necessarily bad. For small tables or queries returning many rows, sequential scanning may be cheaper than using an index.

**Index Scan**

PostgreSQL uses an index to find matching rows and accesses the table for their data.

**Index Only Scan**

PostgreSQL can satisfy the query using index data, subject to visibility-map checks.

**Bitmap Index Scan / Bitmap Heap Scan**

PostgreSQL identifies matching row locations through an index, builds a bitmap, then accesses the corresponding heap pages efficiently.

### What do I investigate?

Suppose I find:

```text
Seq Scan on orders
(actual time=0.1..1500.0 rows=500000)
```

I'd investigate:

1. Does the query return too many rows?
2. Is an appropriate index missing?
3. Is the index selective enough?
4. Are table statistics outdated?
5. Is the query filtering or joining inefficiently?
6. Is the database performing expensive disk reads?

**Important:** `EXPLAIN ANALYZE` actually executes the query. Be careful when using it with statements that modify data.

---

## 7. What is database normalization?

**Interviewer:** Explain database normalization.

**Answer:**

Normalization is the process of organizing relational data to reduce duplication and prevent data anomalies.

Consider:

```text
orders
--------------------------------
id
customer_name
customer_email
product_name
product_price
```

If a customer creates 100 orders, their name and email are repeated 100 times.

Instead, we separate entities.

```text
customers
---------
id
name
email

orders
------
id
customer_id
total_amount

products
--------
id
name
price

order_items
-----------
id
order_id
product_id
quantity
unit_price
```

### Main normal forms

**1NF — First Normal Form**

- Columns contain atomic values.
- No repeating groups.

**2NF — Second Normal Form**

- Must satisfy 1NF.
- Non-key attributes depend on the entire candidate key, not only part of a composite key.

**3NF — Third Normal Form**

- Must satisfy 2NF.
- Non-key attributes should not depend transitively on candidate keys.

**Senior-level follow-up: Is normalization always better?**

Not necessarily.

Normalization reduces duplication and improves data integrity, but queries may require more joins.

For read-heavy systems, denormalization can improve performance.

For example, an order item should store the product price at purchase time:

```text
order_items.unit_price
```

Even if the product price changes later, historical order information must remain correct.

---

## 8. What is database denormalization?

**Interviewer:** When would you denormalize a database?

**Answer:**

Denormalization intentionally introduces duplicated or precomputed data to improve read performance or simplify queries.

Example:

Instead of calculating the total order count for every customer request:

```sql
SELECT customer_id, COUNT(*)
FROM orders
GROUP BY customer_id;
```

We could maintain:

```text
customers
---------
id
name
orders_count
```

Now the application can retrieve the count directly.

**Advantages:**

- Faster reads.
- Fewer joins.
- Less repeated computation.

**Disadvantages:**

- Duplicate data.
- More complex writes.
- Potential consistency issues.
- Need for synchronization or reconciliation.

**Senior-level answer:**

I would denormalize based on measured performance problems, not as a default database design decision.

---

## 9. What are database transaction isolation levels?

**Interviewer:** Explain transaction isolation levels.

**Answer:**

Isolation levels control how concurrent transactions interact and what changes one transaction can observe from another.

The SQL standard defines four commonly discussed levels.

| Isolation Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible in standard SQL |
| Serializable | Prevented | Prevented | Prevented |

Let's understand the problems.

### Dirty Read

Transaction A reads uncommitted data written by Transaction B.

If B rolls back, A has read data that never actually committed.

### Non-repeatable Read

Transaction A reads the same row twice.

Another transaction updates and commits that row between the reads.

The second read returns a different value.

### Phantom Read

Transaction A executes:

```sql
SELECT *
FROM orders
WHERE total_amount > 1000;
```

Another transaction inserts a qualifying order and commits.

When A repeats the query, it may see an additional row.

### PostgreSQL behavior

PostgreSQL uses MVCC and implements:

- Read Uncommitted as Read Committed.
- Read Committed.
- Repeatable Read.
- Serializable.

An important distinction: PostgreSQL's Repeatable Read uses snapshot isolation and prevents phantom reads in the usual SQL-standard sense, but it can still allow serialization anomalies such as write skew.

Serializable provides stronger guarantees by detecting transactions that cannot be safely serialized and aborting some of them.

**Senior-level follow-up: Which isolation level do you usually use?**

Read Committed is PostgreSQL's default and is sufficient for many applications.

I choose stronger isolation when business correctness requires it, while accounting for additional contention and transaction retries.

---

## 10. What is MVCC?

**Interviewer:** Explain Multi-Version Concurrency Control.

**Answer:**

MVCC stands for Multi-Version Concurrency Control.

It allows multiple transactions to access data concurrently without requiring readers and writers to block each other in many common situations.

Instead of overwriting a row immediately, PostgreSQL maintains multiple row versions.

**Example:**

Initial balance:

```text
account_id = 1
balance = 100
```

Transaction A updates it:

```sql
UPDATE accounts
SET balance = 200
WHERE account_id = 1;
```

Conceptually, PostgreSQL creates a new row version.

Another transaction using an earlier snapshot may still see the previous version.

The database determines which version is visible based on transaction visibility rules.

### Advantages

- Readers generally don't block writers.
- Writers generally don't block ordinary readers.
- Better concurrency.

### Disadvantages

- Old row versions consume storage.
- Dead tuples require cleanup.
- Long-running transactions can prevent cleanup of versions they might still need.

**What is VACUUM?**

VACUUM is PostgreSQL's mechanism for reclaiming space occupied by dead tuples so that the space can be reused and maintaining visibility information.

PostgreSQL's autovacuum performs routine maintenance automatically.

**Senior-level follow-up: What happens if autovacuum cannot keep up?**

You may experience:

- Table and index bloat.
- Increased storage usage.
- Poorer query performance.
- Transaction ID wraparound risks if freezing falls behind.

I'd investigate dead tuples, autovacuum activity, long-running transactions, and table-level maintenance settings.

---

## 11. What is a database deadlock?

**Interviewer:** Explain deadlocks and how you prevent them.

**Answer:**

A deadlock occurs when two or more transactions wait indefinitely for resources held by one another.

Example:

**Transaction A:**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;
```

**Transaction B:**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 50
WHERE id = 2;

UPDATE accounts
SET balance = balance + 50
WHERE id = 1;
```

Possible sequence:

1. A locks account 1.
2. B locks account 2.
3. A waits for account 2.
4. B waits for account 1.

Neither can proceed.

PostgreSQL detects the deadlock and aborts one transaction.

### How do you prevent deadlocks?

1. Always acquire locks in a consistent order.
2. Keep transactions short.
3. Avoid unnecessary locks.
4. Avoid external API calls inside transactions.
5. Handle deadlock errors with safe retries.

**Go example:**

```go
func Transfer(
    ctx context.Context,
    tx pgx.Tx,
    fromID, toID int64,
    amount int64,
) error {
    ids := []int64{fromID, toID}
    sort.Slice(ids, func(i, j int) bool {
        return ids[i] < ids[j]
    })

    for _, id := range ids {
        _, err := tx.Exec(
            ctx,
            `SELECT id FROM accounts
             WHERE id = $1 FOR UPDATE`,
            id,
        )
        if err != nil {
            return err
        }
    }

    // Perform the transfer after acquiring locks.
    return nil
}
```

This illustrates consistent lock ordering. In real code, use an appropriate query such as `SELECT ... FOR UPDATE` and scan the results correctly; the example focuses on the locking strategy.

---

## 12. What is optimistic vs pessimistic locking?

**Interviewer:** How do you prevent concurrent updates from overwriting each other?

**Answer:**

There are two common approaches.

### Pessimistic locking

Lock the record before modifying it.

```sql
BEGIN;

SELECT *
FROM products
WHERE id = 10
FOR UPDATE;

UPDATE products
SET stock = stock - 1
WHERE id = 10;

COMMIT;
```

Other transactions trying to lock the same row must wait.

Useful when conflicts are frequent or operations require coordinated access.

### Optimistic locking

Assume conflicts are uncommon.

Add a version column:

```text
products
--------
id
stock
version
```

Update only if the version hasn't changed:

```sql
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 10
AND version = 5;
```

If zero rows are affected, another transaction changed the record.

The application can retry or return a conflict.

### Comparison

| Feature | Optimistic | Pessimistic |
|---|---|---|
| Locking | No explicit row lock during initial read | Locks rows |
| Conflicts | Detected during update | Other transactions wait |
| Best for | Low contention | High contention |
| Risk | Retries | Lock waits and deadlocks |

**Real-world example:**

For product inventory, I might use atomic updates or row-level locking depending on the business rules and contention profile.

---

## 13. What is connection pooling?

**Interviewer:** Why do we need database connection pooling?

**Answer:**

Creating a database connection is expensive.

A connection pool maintains reusable connections so the application doesn't need to establish a new connection for every request.

In Go, PostgreSQL applications commonly use `pgxpool`.

Example:

```go
config, err := pgxpool.ParseConfig(databaseURL)
if err != nil {
    return err
}

config.MaxConns = 30
config.MinConns = 5
config.MaxConnLifetime = time.Hour
config.MaxConnIdleTime = 15 * time.Minute

pool, err := pgxpool.NewWithConfig(
    context.Background(),
    config,
)
if err != nil {
    return err
}

defer pool.Close()
```

### Important pool settings

- `MaxConns`: maximum connections.
- `MinConns`: minimum connections maintained.
- `MaxConnLifetime`: maximum connection lifetime.
- `MaxConnIdleTime`: maximum idle time.

### What happens when the pool is exhausted?

New requests wait for a connection.

This can cause:

- Increased request latency.
- Request timeouts.
- Application throughput degradation.

### Senior-level follow-up: How do you choose MaxConns?

I consider:

1. PostgreSQL `max_connections`.
2. Number of application instances.
3. Other services sharing the database.
4. Average query duration.
5. Database CPU and memory.
6. Connection utilization and wait time.

For example:

If you have 10 application instances and each allows 50 connections:

```text
10 × 50 = 500 possible connections
```

You must ensure that this fits the database's connection budget.

For high connection counts, PgBouncer can help manage connections using connection pooling.

---

## 14. What is database replication?

**Interviewer:** Explain database replication.

**Answer:**

Replication means maintaining copies of database data on multiple database servers.

In PostgreSQL, a common architecture is primary-replica replication.

### Primary

- Handles writes.
- Generates and streams WAL records.

### Replica

- Receives and replays WAL records.
- Can serve read-only queries.
- Can potentially become the primary during failover.

### Synchronous replication

The primary waits for acknowledgment from configured standby servers before confirming a commit, depending on the synchronous commit configuration.

This improves durability guarantees but can increase write latency and reduce availability if required standbys are unavailable.

### Asynchronous replication

The primary commits without waiting for the replica to acknowledge the write.

This improves write performance but introduces replication lag and potential data loss during certain failover scenarios.

**Senior-level follow-up: Can we send all reads to replicas?**

No.

Consider this scenario:

1. User updates their profile.
2. Primary commits successfully.
3. User immediately requests their profile.
4. Replica hasn't received the update yet.

The user may see stale data.

This is called read-after-write inconsistency.

Solutions include:

- Read from the primary after writes.
- Session-based consistency routing.
- Waiting for a replication position to be replayed.
- Using replicas only for workloads that tolerate stale reads.

---

## 15. What is database sharding?

**Interviewer:** What is sharding, and why do we need it?

**Answer:**

Sharding is the process of horizontally partitioning data across multiple independent database instances.

Instead of storing all data on one database server, we distribute it.

Example:

A multi-tenant SaaS CRM has millions of customers.

We can shard by `org_id`.

```text
Shard 1:
Organizations A - F

Shard 2:
Organizations G - M

Shard 3:
Organizations N - Z
```

Each shard stores only a portion of the total data.

### Sharding strategies

**Range-based sharding**

```text
org_id 1 - 1000   → Shard 1
org_id 1001 - 2000 → Shard 2
```

**Hash-based sharding**

```go
shardID := hash(orgID) % numberOfShards
```

**Directory-based sharding**

Maintain a lookup table that maps each tenant to a shard.

### Challenges

1. Cross-shard queries.
2. Cross-shard transactions.
3. Rebalancing.
4. Hotspots.
5. Operational complexity.
6. Unique ID generation.

**Senior-level follow-up: When should you introduce sharding?**

Not simply because the application is growing.

I'd first investigate:

- Query optimization.
- Indexes.
- Connection pooling.
- Read replicas.
- Table partitioning.
- Hardware and database capacity.

Sharding should be introduced when a single database can no longer meet the workload requirements economically or operationally.

---

## 16. What is table partitioning?

**Interviewer:** Is partitioning the same as sharding?

**Answer:**

No.

Partitioning divides a table into smaller logical pieces, generally managed within the same database system.

Sharding distributes data across separate database instances.

PostgreSQL supports several partitioning strategies.

### Range partitioning

Example: partition orders by month.

```sql
CREATE TABLE orders (
    id BIGINT,
    created_at TIMESTAMP NOT NULL,
    total_amount NUMERIC
) PARTITION BY RANGE (created_at);
```

Create monthly partitions:

```sql
CREATE TABLE orders_2026_01
PARTITION OF orders
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');

CREATE TABLE orders_2026_02
PARTITION OF orders
FOR VALUES FROM ('2026-02-01')
TO ('2026-03-01');
```

### List partitioning

Useful when partitioning by a known category.

### Hash partitioning

Distributes rows based on a hash of the partition key.

### Benefits

- Partition pruning.
- Easier management of large datasets.
- Faster deletion or archival of old data.
- Potentially improved query performance.

**Senior-level follow-up: Does partitioning automatically make queries faster?**

No.

The query must benefit from partition pruning or other partition-specific advantages.

Poor partition-key selection can make performance worse or create operational complexity.

---

## 17. What is the N+1 query problem?

**Interviewer:** What is the N+1 problem, and how do you solve it?

**Answer:**

The N+1 problem happens when an application executes one query to fetch a collection and then executes another query for each item.

Example:

```go
orders, _ := getOrders(ctx)

for _, order := range orders {
    order.Customer, _ = getCustomer(ctx, order.CustomerID)
}
```

If there are 100 orders:

```text
1 query to fetch orders
100 queries to fetch customers

Total = 101 queries
```

This increases database round trips and latency.

### Solution 1: JOIN

```sql
SELECT
    o.id,
    o.total_amount,
    c.name
FROM orders o
JOIN customers c
    ON c.id = o.customer_id;
```

### Solution 2: Batch loading

Fetch all required customer IDs in one query:

```sql
SELECT *
FROM customers
WHERE id = ANY($1);
```

Then map customers to orders in memory.

**Senior-level follow-up: Is JOIN always better?**

No.

JOINs are generally useful, but very large joins can produce expensive execution plans or duplicate data in the result.

The best approach depends on query complexity, data volume, and application requirements.

---

## 18. What is a database connection bottleneck?

**Interviewer:** Your Go application receives 5,000 concurrent requests, but PostgreSQL has only 100 available connections. What happens?

**Answer:**

The connection pool limits the number of simultaneous database connections.

Requests that need a connection wait until one becomes available.

If the database is already saturated, simply increasing the pool size may make things worse.

I would investigate:

1. Pool utilization.
2. Connection acquisition wait time.
3. Query execution duration.
4. Long-running transactions.
5. Lock contention.
6. Database CPU and I/O.
7. Number of active versus idle connections.

**Potential solutions:**

- Optimize slow queries.
- Reduce transaction duration.
- Add appropriate indexes.
- Introduce caching.
- Use read replicas for suitable read workloads.
- Configure PgBouncer where appropriate.
- Apply backpressure at the application level.

**Important senior-level concept:**

More connections do not necessarily mean more throughput.

A database has finite CPU, memory, and I/O resources.

---

## 19. How do you optimize a slow database query?

**Interviewer:** An API endpoint takes three seconds because of a slow SQL query. How do you investigate?

**Answer:**

I follow a systematic process.

### Step 1: Identify the slow query

Use:

- Application tracing.
- PostgreSQL `pg_stat_statements`.
- Database monitoring.
- Slow-query logs.

### Step 2: Inspect the execution plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE org_id = 'org_123'
AND status = 'pending';
```

### Step 3: Check indexes

Is there an index suitable for the filtering and sorting conditions?

```sql
CREATE INDEX idx_orders_org_status
ON orders(org_id, status);
```

### Step 4: Check query structure

Look for:

- N+1 queries.
- Unnecessary joins.
- `SELECT *` when only a few columns are required.
- Expensive aggregations.
- Unnecessary sorting.
- Large OFFSET pagination.

### Step 5: Check database resources

- CPU.
- Memory.
- Disk I/O.
- Locks.
- Connection pool.
- Replication lag.

### Step 6: Measure again

Compare execution time, buffer reads, and application-level latency.

**Senior-level answer:**

I don't add an index blindly.

I first understand the query plan, identify the bottleneck, apply a targeted optimization, and measure the result.

---

## 20. OFFSET vs Cursor-based pagination

**Interviewer:** What is the difference?

**Answer:**

Both approaches retrieve data in smaller chunks.

### OFFSET pagination

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20 OFFSET 10000;
```

The database may need to process and discard many preceding rows.

As the offset increases, performance can degrade.

It can also produce inconsistent pages when rows are inserted or deleted between requests.

### Cursor-based pagination

Instead of skipping rows, use the last returned record as the starting point for the next page.

```sql
SELECT *
FROM orders
WHERE created_at < $1
ORDER BY created_at DESC
LIMIT 20;
```

For reliable ordering, use a unique tie-breaker:

```sql
SELECT *
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

This assumes `created_at` and `id` are non-null and the ordering matches the cursor comparison.

### Comparison

| Feature | OFFSET | Cursor |
|---|---|---|
| Simple implementation | Yes | More complex |
| Jump to page | Yes | Usually no |
| Large datasets | Can be expensive | Generally efficient |
| Concurrent inserts | Can shift pages | More stable |
| Best use | Small datasets/admin pages | Large production feeds |

**My approach:**

For CRM activities, orders, and large datasets, I'd generally prefer cursor-based pagination.

---

# Senior-level database scenarios

These are especially important because interviewers often move from theory to production problems.

### Scenario 1: Your database CPU reaches 100%

What would you investigate?

**Answer:**

- Identify expensive queries through `pg_stat_statements`.
- Check execution plans.
- Look for missing or inefficient indexes.
- Check sequential scans and expensive joins.
- Investigate excessive concurrent queries.
- Check whether application traffic suddenly increased.

I would optimize the underlying bottleneck rather than immediately increase database resources.

### Scenario 2: Your database storage keeps increasing

What could cause it?

**Answer:**

- Table growth.
- Index growth.
- Dead tuples and bloat.
- Large WAL files.
- Retained replication slots.
- Long-running transactions.
- Unnecessary historical data.

I'd inspect table sizes, index sizes, WAL retention, replication slots, and vacuum activity.

### Scenario 3: Two customers purchase the last available product

How do you prevent overselling?

**Answer:**

Use an atomic conditional update.

```sql
UPDATE products
SET stock = stock - 1
WHERE id = $1
AND stock > 0
RETURNING stock;
```

If no row is returned, the product is unavailable.

The condition and decrement happen atomically, preventing two transactions from both successfully consuming the same final unit.

### Scenario 4: Your database has 1,000 connections

What do you do?

**Answer:**

I'd investigate whether the connections are active, idle, or waiting.

Then I'd review:

- Application pool configuration.
- Number of service instances.
- Long-running transactions.
- Connection leaks.
- Query latency.
- PgBouncer configuration.

I'd avoid increasing `max_connections` without understanding the resource impact.

---

# Quick knowledge checklist

After this section, you should be comfortable explaining:

| Topic | Expected level |
|---|---|
| Indexes | Understand B-tree, Hash, composite, partial, covering |
| Query optimization | Understand EXPLAIN ANALYZE |
| Normalization | Understand 1NF, 2NF, 3NF |
| Transactions | Understand isolation levels |
| MVCC | Understand row versions and VACUUM |
| Deadlocks | Understand detection and prevention |
| Locking | Optimistic vs pessimistic |
| Connection pooling | Understand pgxpool and PgBouncer |
| Replication | Understand sync vs async |
| Sharding | Understand strategies and trade-offs |
| Partitioning | Understand range, list, hash |
| N+1 | Know how to identify and solve it |
| Pagination | OFFSET vs cursor |

---

**Next:** [Part 10 — Messaging Systems & Event-Driven Architecture](part-10-messaging-and-event-driven-architecture.md)
