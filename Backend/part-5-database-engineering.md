# PART 5 — Database Engineering

This is one of the most important sections for backend engineers. Interviewers expect you to understand not only SQL queries, but also how databases work internally, how to optimize them, and how to handle concurrent transactions in production.

We'll use PostgreSQL for practical examples, but most concepts apply to MySQL as well.

## 1. What is an index, and how does it work internally?

**Interviewer:** What is a database index? Why do we need it?

**Answer:**

An index is a data structure that helps the database find records without scanning the entire table.

Without an index, the database might perform a sequential scan.

For example:

```sql
SELECT *
FROM users
WHERE email = 'eslam@example.com';
```

If we have 10 million users, the database might need to inspect many rows to find the matching email.

We can create an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Now PostgreSQL can use the index to locate matching records more efficiently.

**How does it work internally?**

PostgreSQL commonly uses a B-Tree index by default.

A B-Tree is a balanced tree structure where:

- Internal nodes contain search keys and references to child pages.
- Leaf pages contain indexed keys and references to table rows.
- The tree remains balanced as entries are inserted and deleted.

Searching a B-Tree takes approximately:

$$
O(\log n)
$$

Compared with a full table scan:

$$
O(n)
$$

**Senior-level follow-up: Does creating an index always improve performance?**

No.

Indexes introduce costs:

1. Additional disk storage.
2. Slower INSERT operations.
3. Slower UPDATE operations when indexed columns change.
4. Slower DELETE operations due to index maintenance.
5. More maintenance overhead.

I create indexes based on actual query patterns, not on every column.

---

## 2. What are the different types of database indexes?

**Answer:**

PostgreSQL supports several index types.

| Index | Use case |
|--------|--------|
| B-Tree | Equality, range queries, sorting |
| Hash | Equality comparisons |
| GIN | JSONB, arrays, full-text search |
| GiST | Geometric and specialized search |
| BRIN | Large tables with naturally correlated data |

**Example: B-Tree**

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at);
```

Useful for:

```sql
SELECT *
FROM orders
WHERE created_at >= NOW() - INTERVAL '7 days';
```

**Example: GIN**

```sql
CREATE INDEX idx_products_attributes
ON products USING GIN(attributes);
```

Useful for querying JSONB documents:

```sql
SELECT *
FROM products
WHERE attributes @> '{"color": "red"}';
```

**Example: Composite Index**

```sql
CREATE INDEX idx_orders_user_status
ON orders(user_id, status);
```

Useful for:

```sql
SELECT *
FROM orders
WHERE user_id = 10
AND status = 'completed';
```

**Senior-level follow-up: What is the leftmost prefix rule?**

For a composite B-Tree index:

```sql
CREATE INDEX idx_orders_user_status_date
ON orders(user_id, status, created_at);
```

The index is particularly useful for queries filtering by:

- `user_id`
- `user_id, status`
- `user_id, status, created_at`

A query filtering only by `status` generally cannot efficiently use the leading portion of this index.

PostgreSQL may still use skip scan in some circumstances, but you shouldn't assume that it will.

---

## 3. What is the difference between clustered and non-clustered indexes?

**Answer:**

A clustered index determines or closely corresponds to the physical organization of table data around an index key.

A non-clustered index is a separate structure containing indexed values and references to table rows.

The implementation differs between database engines.

**In MySQL (InnoDB):**

- The primary key is the clustered index.
- Secondary indexes store primary-key values as row references.

**In PostgreSQL:**

- A regular B-Tree index is separate from the heap table.
- The `CLUSTER` command can physically reorder the table according to an index.
- This ordering is not automatically maintained as rows change.

Example:

```sql
CLUSTER users USING idx_users_created_at;
```

**Senior-level follow-up: Why does this matter?**

In InnoDB, secondary index lookups may require another lookup through the primary key.

In PostgreSQL, an index scan may require heap access to retrieve columns not available in the index.

This is why covering indexes and index-only scans can improve performance.

---

## 4. What is a composite index, and when should you use it?

**Answer:**

A composite index contains multiple columns.

Example:

```sql
CREATE INDEX idx_orders_user_status
ON orders(user_id, status);
```

Consider:

```sql
SELECT *
FROM orders
WHERE user_id = 100
AND status = 'completed';
```

The composite index can efficiently support this query.

But column order matters.

Consider these queries:

```sql
-- Query A
WHERE user_id = 100;

-- Query B
WHERE user_id = 100
AND status = 'completed';

-- Query C
WHERE status = 'completed';
```

The index is naturally suited to A and B, but generally not C.

**How do you choose the column order?**

I consider:

1. Common query patterns.
2. Equality conditions.
3. Range conditions.
4. Sorting requirements.
5. Column selectivity and data distribution.

A common design is equality columns first, followed by range columns, but the actual workload and query plan should determine the final design.

---

## 5. What is a covering index?

**Answer:**

A covering index contains all the columns required by a query.

This allows the database to potentially retrieve the result directly from the index without accessing the table's heap.

Example:

```sql
CREATE INDEX idx_orders_user
ON orders(user_id)
INCLUDE (status, total_amount);
```

Query:

```sql
SELECT user_id, status, total_amount
FROM orders
WHERE user_id = 100;
```

PostgreSQL may use an index-only scan.

**Why is this useful?**

It reduces heap access and can improve query performance.

However, PostgreSQL may still need heap visibility checks depending on its visibility map.

**Senior-level point:** Don't include every column in an index. Large covering indexes increase storage and write overhead.

---

## 6. What is the difference between WHERE and HAVING?

**Answer:**

Both filter data, but they operate at different stages of query processing.

- `WHERE` filters rows before aggregation.
- `HAVING` filters groups after aggregation.

Example:

```sql
SELECT user_id, COUNT(*) AS total_orders
FROM orders
WHERE status = 'completed'
GROUP BY user_id
HAVING COUNT(*) > 5;
```

Here:

1. WHERE selects completed orders.
2. GROUP BY groups them by user.
3. COUNT calculates each user's orders.
4. HAVING filters users with more than five completed orders.

---

## 7. What is a database transaction? Explain ACID.

**Answer:**

A transaction is a logical unit of work that executes one or more database operations.

A transaction should satisfy ACID properties.

### Atomicity

Either all operations succeed or none of them are committed.

---

### Consistency

Transactions preserve database constraints and defined invariants.

---

### Isolation

Concurrent transactions behave according to the selected isolation level.

---

### Durability

Committed changes survive failures according to the database's durability guarantees.

**Real-world example: Bank transfer**

Suppose we transfer $100 from account A to account B.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If the second update fails, the first update must also be rolled back.

Otherwise, the money disappears.

**Senior-level follow-up: Is ACID enough to prevent every concurrency problem?**

No. The isolation level matters.

We need to understand transaction isolation and concurrency control.

---

## 8. Explain database isolation levels.

**Answer:**

Isolation levels define how concurrent transactions interact and what data they can observe.

There are four commonly discussed SQL isolation levels.

| Isolation level | Dirty reads | Non-repeatable reads | Phantom reads |
|--------|--------|--------|--------|
| Read Uncommitted | Possible in standard SQL | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible in standard SQL |
| Serializable | Prevented | Prevented | Prevented |

Let's understand the problems.

**Dirty Read**

Transaction A reads uncommitted data written by transaction B.

If B rolls back, A has read data that never became committed.

**Non-repeatable Read**

Transaction A reads the same row twice, but transaction B updates and commits it between those reads.

A sees different values.

**Phantom Read**

Transaction A executes a query returning several rows.

Transaction B inserts a row matching the same condition and commits.

When A repeats its query, it sees an additional row.

**Important PostgreSQL detail:**

PostgreSQL treats Read Uncommitted as Read Committed.

Its Repeatable Read implementation also prevents phantom reads using snapshot isolation, although serialization anomalies can still occur.

Serializable provides stronger guarantees and can abort transactions that need to be retried.

---

## 9. What is MVCC?

**Answer:**

MVCC stands for Multi-Version Concurrency Control.

It is a database concurrency-control technique that allows multiple transactions to access different versions of the same data.

PostgreSQL uses MVCC.

Instead of immediately overwriting a row, PostgreSQL creates a new row version when an update occurs.

For example:

Transaction A reads:

```plaintext
Account balance = 100
```

Transaction B updates:

```plaintext
Account balance = 200
```

Transaction A can continue seeing the version appropriate to its transaction snapshot, while newer transactions can see the updated version.

**Benefits:**

1. Readers generally don't block writers.
2. Writers generally don't block readers.
3. Consistent snapshots.
4. Better concurrency for many workloads.

**Senior-level follow-up: What is VACUUM?**

Because PostgreSQL retains old row versions, it needs to reclaim space occupied by obsolete tuples.

VACUUM cleans up dead tuples when they are no longer needed by active transactions.

Autovacuum automates this process.

If vacuuming falls behind, you may experience:

- Table and index bloat.
- Increased storage usage.
- Slower queries.
- Transaction ID wraparound risks if freezing is neglected.

---

## 10. What is a database deadlock?

**Answer:**

A deadlock occurs when two or more transactions wait indefinitely for resources held by each other.

Example:

**Deadlock scenario**

**Transaction A**

(Holds row 1)

(Waits for row 2)

**Transaction B**

(Holds row 2)

(Waits for row 1)

Neither transaction can proceed.

Example:

Transaction A:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 10 WHERE id = 1;
UPDATE accounts SET balance = balance + 10 WHERE id = 2;
```

Transaction B:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 20 WHERE id = 2;
UPDATE accounts SET balance = balance + 20 WHERE id = 1;
```

If both transactions lock their first row before requesting the second, a deadlock can occur.

**How do you prevent deadlocks?**

1. Acquire locks in a consistent order.
2. Keep transactions short.
3. Avoid unnecessary locks.
4. Avoid network calls inside transactions.
5. Implement retries for deadlock errors.
6. Monitor deadlock metrics.

PostgreSQL detects deadlocks and aborts one of the transactions.

---

## 11. What is the difference between optimistic and pessimistic locking?

**Answer:**

Both approaches control concurrent updates.

**Pessimistic locking**

Assumes conflicts may happen and locks records before modifying them.

Example:

```sql
BEGIN;

SELECT *
FROM accounts
WHERE id = 1
FOR UPDATE;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

Other transactions trying to acquire conflicting row locks must wait.

**Optimistic locking**

Assumes conflicts are relatively uncommon.

It uses a version column to detect concurrent modifications.

Example:

```sql
UPDATE products
SET price = 200,
    version = version + 1
WHERE id = 10
AND version = 5;
```

If zero rows are updated, another transaction may have modified the record.

The application can reload the record and retry or return a conflict.

| Pessimistic | Optimistic |
|--------|--------|
| Locks before update | Checks version during update |
| Conflicting transactions wait | Conflicting transactions detect failure |
| Good for high-contention operations | Good for low-contention operations |
| Can increase lock contention | Can require retries |

**Senior-level follow-up: Which would you use for an auction bidding system?**

For a highly contested auction, I would consider an atomic conditional update or row-level locking inside a short transaction.

For example:

```sql
UPDATE auctions
SET current_bid = $1,
    highest_bidder_id = $2
WHERE id = $3
AND current_bid < $1
AND status = 'active';
```

I would check the affected row count and ensure the bid rules are enforced transactionally.

For more complicated bid validation, I would lock the auction row using `SELECT FOR UPDATE`.

---

## 12. What is database replication?

**Answer:**

Replication means maintaining copies of database data on multiple database instances.

It is commonly used for:

- High availability.
- Disaster recovery.
- Read scaling.

**Primary-replica architecture:**

The primary handles writes and replicates changes to replicas.

Replicas can serve read queries.

**Two main approaches:**

1. Synchronous replication: The primary waits for configured replica acknowledgment before confirming commit.
2. Asynchronous replication: The primary commits without waiting for replicas to confirm receipt.

**Advantages of synchronous replication:**

- Stronger durability guarantees depending on configuration.
- Reduced risk of losing acknowledged transactions in a failover.

**Advantages of asynchronous replication:**

- Lower write latency.
- Less dependence on replica availability.

**Senior-level follow-up: What is replication lag?**

Replication lag is the delay between a change being committed on the primary and becoming visible on a replica.

This can cause stale reads.

For example:

1. User creates an order.
2. Backend writes to primary.
3. Backend immediately reads from a replica.
4. The replica hasn't received the update yet.
5. User doesn't see the order.

Solutions include:

- Reading critical data from the primary.
- Read-after-write routing.
- Waiting for replica replay to reach a required LSN.
- Designing the UI to tolerate eventual consistency.

---

## 13. What is database partitioning?

**Answer:**

Partitioning divides a large logical table into smaller physical partitions.

The application can still query the table as one logical table.

Example: An orders table containing hundreds of millions of records.

Instead of keeping all records in one physical table, we partition by creation date.

PostgreSQL example:

```sql
CREATE TABLE orders (
    id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL,
    total_amount NUMERIC(12,2)
) PARTITION BY RANGE (created_at);
```

Create monthly partitions:

```sql
CREATE TABLE orders_2026_12
PARTITION OF orders
FOR VALUES FROM ('2026-12-01')
TO ('2027-01-01');
```

**Types of partitioning:**

| Type | Description |
|--------|--------|
| Range | Based on value ranges |
| List | Based on specific values |
| Hash | Based on a hash function |

**Benefits:**

- Partition pruning.
- Easier data retention.
- Smaller indexes per partition.
- More manageable large tables.

**Senior-level follow-up: Is partitioning always faster?**

No.

It introduces complexity and can hurt performance if partitioning doesn't match query patterns.

I would first optimize indexes and queries, then consider partitioning when data volume and workload justify it.

---

## 14. What is database sharding, and how is it different from partitioning?

**Answer:**

Both divide data, but their scope differs.

**Partitioning:**

Splits a logical table into smaller partitions, usually managed by the same database system.

**Sharding:**

Distributes data across multiple independent database instances or nodes.

Example:

```plaintext
             Application
                  |
          Shard Router
           /    |    \
          /     |     \
      Shard 1 Shard 2 Shard 3
      Users    Users    Users
      1-1000   1001-2000 2001-3000
```

**Common sharding strategies:**

- Range-based sharding.
- Hash-based sharding.
- Geographic sharding.
- Directory-based sharding.

**Challenges:**

1. Cross-shard queries.
2. Distributed transactions.
3. Rebalancing.
4. Hotspots.
5. Global uniqueness.
6. Operational complexity.

**Senior-level follow-up: When would you introduce sharding?**

Only when a single database can no longer meet the required workload through query optimization, indexing, vertical scaling, partitioning, and read replicas.

Sharding is a significant architectural decision, not a default optimization.

---

## 15. How do you investigate and optimize a slow SQL query?

**Answer:**

I follow a structured process.

**Step 1: Identify the slow query**

Use PostgreSQL's `pg_stat_statements` to identify expensive queries.

**Step 2: Inspect the execution plan**

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 100
AND status = 'completed';
```

**Step 3: Understand the execution plan**

Important things I inspect:

- Sequential Scan.
- Index Scan.
- Index Only Scan.
- Nested Loop.
- Hash Join.
- Merge Join.
- Sort.
- Actual versus estimated row counts.
- Execution time and buffer usage.

**Step 4: Optimize**

Possible improvements:

1. Add appropriate indexes.
2. Avoid unnecessary SELECT columns.
3. Rewrite inefficient joins.
4. Avoid N+1 queries.
5. Improve filtering conditions.
6. Update database statistics.
7. Use pagination.
8. Review connection pool configuration.

**Step 5: Verify**

Run the query again and compare execution plans, latency, and resource consumption.

**Senior-level follow-up: What is the N+1 query problem?**

Suppose we retrieve 100 orders.

First query:

```sql
SELECT * FROM orders LIMIT 100;
```

Then we execute another query for every order:

```sql
SELECT * FROM users WHERE id = $1;
```

This results in 101 database queries.

Instead, we can use a JOIN:

```sql
SELECT o.*, u.name
FROM orders o
JOIN users u ON u.id = o.user_id
LIMIT 100;
```

Or fetch users using a batch query with `WHERE id IN (...)`.

---

# Advanced Database Questions

These are additional topics you should know for senior-level interviews.

| # | Question | Important concepts |
|--------|--------|--------|
| 16 | What is connection pooling? | Max connections, idle connections, pool exhaustion |
| 17 | What is a database lock? | Row locks, table locks, advisory locks |
| 18 | What is the difference between DELETE, TRUNCATE, and DROP? | Data removal, transactional behavior, schema |
| 19 | What is normalization? | 1NF, 2NF, 3NF, data redundancy |
| 20 | What is denormalization? | Read performance, redundancy, consistency |
| 21 | What is a foreign key? | Referential integrity, cascading |
| 22 | What is a database constraint? | UNIQUE, CHECK, NOT NULL, PRIMARY KEY |
| 23 | What is a materialized view? | Precomputed query results, refresh |
| 24 | What is database WAL? | Write-ahead logging, recovery, replication |
| 25 | What is the difference between SQL and NoSQL? | Relational vs non-relational data models |

---

# Practical Senior Backend Scenarios

These are particularly important because they test whether you can apply database concepts in production.

## Scenario 1: Two users buy the last available product simultaneously. How do you prevent overselling?

**Expected answer:**

I would use an atomic conditional update.

```sql
UPDATE products
SET stock = stock - 1
WHERE id = $1
AND stock > 0;
```

Then check the affected rows.

- One affected row: purchase can proceed.
- Zero affected rows: insufficient stock.

I would execute this as part of a transaction with the order creation.

This is safer than:

1. Read stock.
2. Check stock in Go.
3. Decrement stock.

Because two requests could read the same available stock before either updates it.

## Scenario 2: Your database has 10,000 connections and is becoming overloaded. What would you do?

**Expected answer:**

First, I would investigate why so many connections exist.

Then:

1. Introduce or tune connection pooling.
2. Set maximum open and idle connections.
3. Set connection lifetime and idle time.
4. Investigate slow queries.
5. Reduce unnecessary concurrent database operations.
6. Apply backpressure.
7. Consider read replicas if read workload is the bottleneck.

I would avoid simply increasing the database's maximum connection count because every connection consumes resources.

## Scenario 3: Your application updates PostgreSQL successfully but fails to publish a Kafka event. How do you solve this?

**Expected answer:**

I would use the Transactional Outbox Pattern.

Instead of writing to the database and publishing directly to Kafka as two independent operations:

1. Start a database transaction.
2. Update the business entity.
3. Insert an event into an outbox table.
4. Commit both operations together.
5. A background publisher reads pending outbox events.
6. It publishes them to Kafka.
7. It marks events as published.

This prevents the database update from succeeding while the event is silently lost.

The publisher and consumer must handle duplicate delivery, because publishing and marking an event cannot generally be made atomic across PostgreSQL and Kafka without additional coordination.

---

**Next:** [Part 6 — Caching & Redis](part-6-caching-and-redis.md)
