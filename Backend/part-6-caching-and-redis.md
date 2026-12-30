# PART 6 — Caching & Redis

Caching is one of the most important backend topics because it directly affects application performance, scalability, database load, and system availability.

As a senior backend engineer, you should understand not only how to use Redis, but also how to design a caching strategy, handle failures, and maintain consistency between the cache and the database.

We'll use Redis and Go examples throughout this section.

## 1. What is caching, and why do we need it?

**Interviewer:** What is caching, and why would you introduce it into a backend application?

**Answer:**

Caching is a technique that stores frequently accessed data in a faster storage layer so that future requests can retrieve it without repeatedly accessing the original data source.

For example, suppose we have an API:

```http
GET /products/123
```

Without caching:

```plaintext
Client
  |
  v
Backend
  |
  v
PostgreSQL
  |
  v
Response
```

Every request queries PostgreSQL.

With caching:

```plaintext
Client
  |
  v
Backend
  |
  v
Redis
  |
  +---- Cache Hit ----> Return Data
  |
  +---- Cache Miss ---> PostgreSQL
                           |
                           v
                      Store in Redis
                           |
                           v
                       Return Data
```

**Why use caching?**

1. Reduce database load.
2. Reduce response latency.
3. Improve throughput.
4. Reduce infrastructure costs.
5. Handle high read traffic more efficiently.

**Senior-level follow-up: Should we cache everything?**

No.

I consider:

- Read frequency.
- Write frequency.
- Data size.
- Data freshness requirements.
- Cache hit ratio.
- Invalidation complexity.

For example, product categories are good candidates because they are frequently read and rarely modified.

Financial balances require much more careful handling because stale data can produce incorrect business decisions.

---

## 2. What is the difference between Cache-Aside, Write-Through, and Write-Behind?

**Answer:**

These are three common caching strategies.

### A. Cache-Aside (Lazy Loading)

The application manages cache reads and writes.

Flow:

1. Application checks Redis.
2. If data exists, return it.
3. If not, fetch from the database.
4. Store the result in Redis.
5. Return the result.

Example in Go:

```go
func GetProduct(ctx context.Context, id int64) (*Product, error) {
    key := fmt.Sprintf("product:%d", id)

    cached, err := redisClient.Get(ctx, key).Result()

    if err == nil {
        var product Product
        if err := json.Unmarshal([]byte(cached), &product); err != nil {
            return nil, err
        }
        return &product, nil
    }

    if err != redis.Nil {
        return nil, err
    }

    product, err := repository.GetProduct(ctx, id)
    if err != nil {
        return nil, err
    }

    data, err := json.Marshal(product)
    if err != nil {
        return nil, err
    }

    _ = redisClient.Set(ctx, key, data, 10*time.Minute).Err()

    return product, nil
}
```

In production, I'd also consider malformed cache entries, Redis timeouts, cache stampedes, and whether Redis failure should fall back to the database.

(Most common) Cache-aside is widely used in backend applications.

### B. Write-Through

The application writes to the cache and database as part of the same logical write operation.

```plaintext
Application
    |
    v
Cache Layer
    |
    +----> Redis
    |
    +----> Database
```

The goal is to keep cached data updated when writes occur.

However, Redis and PostgreSQL do not share a normal atomic transaction. A failure between the two writes can create inconsistency, so the implementation needs a recovery strategy.

### C. Write-Behind (Write-Back)

The application writes to the cache first, and the cache layer asynchronously persists changes to the database.

```plaintext
Application
    |
    v
Redis
    |
    v
Background Worker
    |
    v
PostgreSQL
```

Advantages:

- Very fast writes.
- Can batch database writes.

Disadvantages:

- More complicated recovery.
- Risk of losing unpersisted data.
- Eventual consistency.
- Requires durable queues or equivalent recovery mechanisms.

| Strategy | Read behavior | Write behavior |
|--------|--------|--------|
| Cache-Aside | Cache, then DB on miss | DB then invalidate/update cache |
| Write-Through | Cache | Update DB and cache |
| Write-Behind | Cache | Cache first, DB asynchronously |

**Senior-level follow-up: Which strategy would you choose?**

For a typical Go microservice, I would start with cache-aside because it is simple and provides good control.

For critical data, PostgreSQL remains the source of truth. I would avoid relying on Redis as the only durable record.

---

## 3. What is cache invalidation, and why is it difficult?

**Answer:**

Cache invalidation means removing or updating cached data when the underlying source of truth changes.

Example:

We cache a product:

```plaintext
product:123
price = 100
```

A user updates its price in PostgreSQL:

```plaintext
price = 150
```

But Redis still contains:

```plaintext
price = 100
```

Now the application returns stale data.

**Common approaches:**

1. TTL expiration.
2. Explicit cache deletion.
3. Updating the cache after a database write.
4. Event-driven invalidation.
5. Versioned cache keys.

Example:

```go
func UpdateProduct(ctx context.Context, product *Product) error {
    if err := repository.UpdateProduct(ctx, product); err != nil {
        return err
    }

    key := fmt.Sprintf("product:%d", product.ID)

    return redisClient.Del(ctx, key).Err()
}
```

**Important production issue:**

What happens if PostgreSQL updates successfully but Redis deletion fails?

The database contains the new value, but Redis still contains the old value.

Possible solutions:

- TTL as a maximum staleness bound.
- Retry invalidation.
- Transactional outbox to publish invalidation events.
- Versioned keys.
- Read critical data directly from the database.

**Senior-level follow-up: Why is cache invalidation harder in distributed systems?**

Because multiple application instances and services may access the same cached data.

Invalidation must be coordinated, and messages can be delayed, duplicated, or lost.

This is why I prefer explicit consistency requirements rather than assuming that every cache update is immediately visible everywhere.

---

## 4. What is a Cache Stampede?

**Answer:**

A cache stampede happens when a popular cache entry expires and many concurrent requests try to rebuild it simultaneously.

Example:

A product page receives 10,000 requests per second.

The cache entry expires.

All 10,000 requests miss Redis and query PostgreSQL.

This can overload the database.

**How do you prevent it?**

1. Distributed locking.
2. Request coalescing / singleflight.
3. TTL jitter.
4. Background refresh.
5. Stale-while-revalidate.

**Example using Go singleflight:**

```go
var group singleflight.Group

func GetProduct(ctx context.Context, id int64) (*Product, error) {
    key := fmt.Sprintf("product:%d", id)

    cached, err := redisClient.Get(ctx, key).Result()
    if err == nil {
        var product Product
        if err := json.Unmarshal([]byte(cached), &product); err != nil {
            return nil, err
        }
        return &product, nil
    }

    if err != redis.Nil {
        return nil, err
    }

    result, err, _ := group.Do(key, func() (any, error) {
        // Check Redis again because another goroutine
        // may already have populated it.

        cached, err := redisClient.Get(ctx, key).Result()
        if err == nil {
            var product Product
            if err := json.Unmarshal([]byte(cached), &product); err != nil {
                return nil, err
            }
            return &product, nil
        }

        if err != redis.Nil {
            return nil, err
        }

        product, err := repository.GetProduct(ctx, id)
        if err != nil {
            return nil, err
        }

        data, err := json.Marshal(product)
        if err != nil {
            return nil, err
        }

        _ = redisClient.Set(
            ctx, key, data, 10*time.Minute,
        ).Err()

        return product, nil
    })

    if err != nil {
        return nil, err
    }

    return result.(*Product), nil
}
```

`singleflight` prevents duplicate work inside one Go process.

If you have 10 backend instances, each instance can still execute one database query. For cross-instance coordination, consider a distributed lock or a background refresh strategy.

---

## 5. What is Cache Penetration?

**Answer:**

Cache penetration happens when requests repeatedly query data that doesn't exist in the database.

For example:

```http
GET /products/999999999
```

Suppose the product doesn't exist.

The flow becomes:

1. Application checks Redis.
2. Redis returns a cache miss.
3. Application queries PostgreSQL.
4. PostgreSQL returns not found.
5. Application doesn't cache the missing result.
6. Every subsequent request repeats the process.

An attacker could exploit this by sending many requests for nonexistent IDs.

**How do you prevent it?**

**Solution 1: Cache Null Values**

Cache the fact that a record doesn't exist.

```go
const NotFound = "__NOT_FOUND__"

err := redisClient.Set(
    ctx,
    "product:999999999",
    NotFound,
    2*time.Minute,
).Err()
```

The next request can return 404 without querying PostgreSQL.

Use a short TTL because the record might be created later.

**Solution 2: Bloom Filter**

A Bloom filter is a probabilistic data structure that tells us whether an element might exist in a set.

- If it says definitely not present, skip the database query.
- If it says possibly present, check Redis or the database.

It can produce false positives but not false negatives, assuming it is correctly maintained.

**Solution 3: Input Validation**

Validate identifiers and request parameters before querying the database.

**Senior-level follow-up: What's the difference between cache penetration and cache stampede?**

- Penetration: Requests repeatedly query nonexistent data.
- Stampede: Many requests simultaneously rebuild an expired cache entry.

---

## 6. What is Cache Avalanche?

**Answer:**

Cache avalanche happens when many cache entries expire around the same time, causing a sudden increase in database traffic.

Example:

Suppose we cache 100,000 products with exactly the same TTL:

```plaintext
product:1    TTL = 10 minutes
product:2    TTL = 10 minutes
product:3    TTL = 10 minutes
...
product:100000 TTL = 10 minutes
```

If they were populated around the same time, many entries could expire together.

The database suddenly receives a massive number of queries.

**How do you prevent it?**

1. TTL jitter.
2. Randomize expiration times.
3. Pre-warm important cache entries.
4. Use background refresh.
5. Rate-limit database fallback requests.
6. Use circuit breakers and backpressure.

Example:

```go
baseTTL := 10 * time.Minute

jitter := time.Duration(
    rand.Int63n(int64(2*time.Minute)),
)

ttl := baseTTL + jitter

err := redisClient.Set(ctx, key, value, ttl).Err()
```

Now entries expire at slightly different times.

**Important distinction:**

| Problem | Root cause | Solution |
|--------|--------|--------|
| Penetration | Nonexistent data | Negative caching, Bloom filter |
| Stampede | Many requests for one expired key | Singleflight, locking |
| Avalanche | Many keys expire together | TTL jitter, prewarming |

---

## 7. What happens when Redis runs out of memory?

**Answer:**

Redis has a configurable maximum memory limit.

When Redis reaches that limit, its behavior depends on the configured eviction policy.

Common eviction policies:

| Policy | Behavior |
|--------|--------|
| noeviction | Rejects writes that require additional memory |
| allkeys-lru | Evicts least recently used keys |
| volatile-lru | Evicts least recently used keys with TTL |
| allkeys-lfu | Evicts least frequently used keys |
| volatile-lfu | Evicts least frequently used keys with TTL |
| allkeys-random | Randomly evicts keys |
| volatile-random | Randomly evicts keys with TTL |
| volatile-ttl | Evicts keys with the shortest remaining TTL |

**What is the difference between LRU and LFU?**

- LRU: Least Recently Used. Evicts keys that haven't been accessed recently.
- LFU: Least Frequently Used. Evicts keys with the lowest access frequency.

**Example:**

Suppose we have:

```plaintext
product:1 → accessed 1000 times
product:2 → accessed 2 times
product:3 → accessed 10 times
```

LFU is more likely to preserve `product:1`.

LRU might evict a frequently accessed key if it hasn't been accessed recently.

**Senior-level follow-up: Which eviction policy would you choose?**

It depends on the access pattern.

- `allkeys-lru` is a reasonable starting point for general-purpose caching.
- `allkeys-lfu` can be useful when access frequency is more important.
- `noeviction` can be appropriate when Redis stores data that must not be silently evicted, provided write failures are handled.

I would monitor:

- Used memory.
- Evicted keys.
- Cache hit ratio.
- Memory fragmentation.
- Rejected writes.

One important point: If Redis stores both cache data and critical application state, eviction policies must be designed carefully. Ideally, separate workloads.

---

## 8. How does Redis persistence work?

**Answer:**

Redis primarily operates in memory, but it supports persistence mechanisms to recover data after a restart.

There are two main approaches.

### A. RDB (Redis Database Backup)

RDB creates point-in-time snapshots of the dataset.

For example:

```plaintext
Redis Memory
     |
     v
Snapshot Process
     |
     v
dump.rdb
```

Advantages:

- Compact backup files.
- Fast recovery in many cases.
- Suitable for periodic snapshots.

Disadvantages:

- Changes after the last snapshot can be lost.

### B. AOF (Append Only File)

AOF records write operations so Redis can reconstruct the dataset during recovery.

Example:

```plaintext
SET user:1 Eslam
INCR counter
DEL user:2
```

These operations are recorded in the AOF.

Advantages:

- Can provide better durability depending on fsync configuration.
- Can reduce data loss compared with periodic RDB snapshots.

Disadvantages:

- Larger storage requirements.
- More write overhead.
- Recovery may take longer.

**AOF fsync options:**

| Setting | Behavior |
|--------|--------|
| always | Fsync every write |
| everysec | Fsync approximately every second |
| no | Let the operating system decide |

**Senior-level follow-up: Which would you choose?**

For a disposable cache, persistence may not be necessary.

For Redis data that needs recovery, I would evaluate AOF, RDB, or both based on durability and recovery requirements.

But I would never assume Redis persistence replaces PostgreSQL as the source of truth for critical business records.

---

## 9. What is Redis Cluster, and how does it work?

**Answer:**

Redis Cluster is a distributed Redis deployment that partitions data across multiple Redis nodes.

It provides:

- Horizontal data partitioning.
- High availability.
- Automatic failover.
- Distribution of memory and workload.

Redis Cluster uses 16,384 hash slots.

Each key is assigned to a hash slot:

$$
slot = CRC16(key) \bmod 16384
$$

Each master node is responsible for a subset of these slots.

Example:

```plaintext
             Redis Cluster
                   |
       +-----------+-----------+
       |           |           |
    Master 1    Master 2    Master 3
       |           |           |
    Replica 1   Replica 2   Replica 3
```

If a master fails, one of its replicas can be promoted to master through the cluster failover process.

**What is a hash slot?**

A hash slot determines which Redis master owns a particular key.

**What is a hash tag?**

Hash tags allow related keys to be placed in the same hash slot.

Example:

```plaintext
{user:123}:profile
{user:123}:orders
{user:123}:settings
```

Redis hashes the content inside `{}`.

This is useful for multi-key operations that require keys to reside in the same slot.

**Senior-level follow-up: What are the limitations of Redis Cluster?**

1. Multi-key operations across different slots are restricted.
2. Cross-shard transactions are limited.
3. Resharding introduces operational complexity.
4. Replication is asynchronous, so acknowledged writes can potentially be lost during failover.
5. Clients must support cluster redirections such as MOVED and ASK.

---

## 10. How would you implement a distributed lock using Redis?

**Answer:**

A distributed lock allows multiple application instances to coordinate access to a shared resource.

Imagine we have five Go backend instances processing the same scheduled job.

We want only one instance to execute the job at a time.

We can use Redis.

**Acquire the lock:**

```redis
SET lock:report:123 unique-token NX PX 30000
```

Explanation:

- `SET`: Set a key.
- `NX`: Only if the key doesn't exist.
- `PX 30000`: Expire after 30 seconds.
- `unique-token`: Unique identifier for the lock owner.

If Redis returns `OK`, the lock was acquired.

If it returns nil, another process owns the lock.

**Release the lock:**

Never simply execute:

```redis
DEL lock:report:123
```

Why?

Because the original lock may have expired, and another process may have acquired it.

The original process could accidentally delete the new owner's lock.

Instead, use an atomic Lua script:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

This verifies ownership before deleting.

**Senior-level follow-up: What if the process takes longer than the lock TTL?**

The lock expires while the original process is still working.

Another instance can acquire the lock, resulting in two processes executing simultaneously.

Possible solutions:

1. Lock renewal (heartbeat).
2. Carefully designed lease duration.
3. Fencing tokens.
4. Idempotent job processing.

**What is a fencing token?**

A fencing token is a monotonically increasing number assigned to each lock acquisition.

For example:

```plaintext
Instance A → token 10
Instance B → token 11
```

Even if instance A continues working after its lock expires, the protected resource can reject operations with token 10 after accepting token 11.

This requires the resource being protected to enforce the token. A Redis lock alone cannot guarantee that an expired lock owner stops executing.

**Important senior-level point:**

For critical distributed coordination, I wouldn't automatically assume a basic Redis lock is sufficient. The locking guarantees, failover behavior, and protected resource must all be considered.

---

# Advanced Redis & Production Scenarios

These are the kinds of questions that reveal whether you have actually operated a caching system in production.

## Scenario 1: Redis suddenly becomes unavailable. What happens to your application?

**Expected answer:**

First, I distinguish between cache failure and application failure.

If Redis is only a cache, the application should ideally continue operating by falling back to PostgreSQL.

However, I wouldn't blindly send every request to the database.

My approach:

1. Apply Redis connection timeouts.
2. Use a circuit breaker to avoid repeatedly waiting on an unavailable Redis instance.
3. Fall back to PostgreSQL where safe.
4. Apply database-side concurrency limits.
5. Monitor the fallback traffic.
6. Recover Redis and gradually rebuild the cache.

**Important:** If Redis is used for distributed locks, sessions, rate limiting, or other critical coordination, the fallback behavior must be designed separately. Treating every Redis failure as a simple cache miss can be dangerous.

## Scenario 2: Your cache hit ratio drops from 95% to 20%. How do you investigate?

**Expected answer:**

I would investigate:

- Whether cache keys have changed.
- Whether TTLs are too short.
- Whether the workload has changed.
- Whether Redis is evicting keys.
- Whether the cache is being flushed.
- Whether application instances are generating inconsistent keys.
- Whether the cache is being populated successfully.

I would monitor:

```plaintext
cache_hits
cache_misses
cache_hit_ratio
cache_evictions
redis_memory_used
redis_command_latency
```

Cache hit ratio:

$$
HitRatio = \frac{Hits}{Hits + Misses} \times 100
$$

For example:

```plaintext
Hits   = 950,000
Misses = 50,000

Hit ratio = 95%
```

## Scenario 3: Your product price changes, but customers continue seeing the old price. How do you solve it?

**Expected answer:**

I would first establish the required consistency guarantee.

For a typical product catalog:

1. Update the price in PostgreSQL.
2. Invalidate the corresponding Redis key.
3. Publish an invalidation event through an outbox if multiple services consume the product data.
4. Retry failed invalidations.
5. Use a TTL as a fallback.

For checkout, I would never trust a cached product price as the final financial value.

I would validate the authoritative price from the database or another trusted pricing service during the purchase transaction.

## Scenario 4: How would you design a caching strategy for one million products?

**Expected answer:**

I wouldn't automatically load all one million products into Redis.

I would start with a cache-aside approach.

Example key structure:

```plaintext
product:{product_id}
category:{category_id}
product:list:{tenant_id}:{filter_hash}
```

Then:

1. Cache frequently accessed products.
2. Use TTL with jitter.
3. Invalidate updated products.
4. Use pagination for product lists.
5. Monitor hot keys.
6. Apply appropriate eviction policies.
7. Use Redis Cluster if the dataset and workload require horizontal distribution.

For a multi-tenant application, tenant identity must be included in keys where data is tenant-specific.

---

# Redis Interview Cheat Sheet

| Concept | What you must remember |
|--------|--------|
| Cache-Aside | Application checks cache, then database |
| Write-Through | Writes update cache and database |
| Write-Behind | Cache writes are persisted asynchronously |
| Cache Stampede | Many requests rebuild one expired key |
| Cache Penetration | Repeated queries for nonexistent data |
| Cache Avalanche | Many cache entries expire together |
| TTL | Time until cache expiration |
| LRU | Least Recently Used |
| LFU | Least Frequently Used |
| Bloom Filter | Probabilistic membership checking |
| Singleflight | Deduplicates concurrent work in one process |
| RDB | Snapshot persistence |
| AOF | Append-only persistence |
| Redis Cluster | Distributed Redis with hash slots |
| Distributed Lock | Coordinates access across instances |
| Fencing Token | Prevents stale lock owners from modifying protected resources |

---

**Next:** [Part 7 — Backend Architecture & Design Patterns](part-7-backend-architecture-and-design-patterns.md)
