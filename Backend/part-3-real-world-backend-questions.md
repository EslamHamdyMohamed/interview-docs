# PART 3 — Important Real-World Backend Questions

These questions are particularly important for senior backend interviews.

## 16. How do you handle a long-running API operation?

**Answer:**

I avoid keeping an HTTP request open for a long-running operation.

Instead, I use asynchronous processing.

For example, exporting 100,000 records:

1. Validate the request.
2. Create an export job.
3. Store its status in the database.
4. Publish a message to a queue.
5. Return HTTP 202 with the job ID.
6. A worker processes the export.
7. Update the job status.
8. Notify the client or let it poll for completion.

Example response:

```json
{
  "job_id": "job_123",
  "status": "pending"
}
```

**Important considerations:**

- Retry strategy.
- Job timeout.
- Duplicate job prevention.
- Worker crashes.
- Job status tracking.
- Dead-letter queues.
- Resource limits.
- Monitoring.

---

## 17. How do you prevent duplicate requests from creating duplicate records?

**Answer:**

I use multiple layers of protection depending on the business operation.

1. Idempotency keys at the API level.
2. Unique constraints at the database level.
3. Database transactions.
4. Atomic operations where necessary.
5. Deduplication in asynchronous consumers.

I don't rely only on application-level checks because concurrent requests can both pass the check before either inserts a record.

For example:

```sql
CREATE UNIQUE INDEX unique_payment_reference
ON payments(reference_id);
```

The database constraint provides the final protection against duplicate records.

---

## 18. How do you handle database failures during an API request?

**Answer:**

First, I classify the failure.

- Connection failure.
- Query timeout.
- Deadlock.
- Constraint violation.
- Database unavailable.
- Transaction failure.

Then:

1. Apply appropriate timeouts.
2. Use bounded retries only for transient failures.
3. Avoid retrying non-idempotent operations blindly.
4. Return an appropriate error to the client.
5. Log the error with a correlation ID.
6. Monitor database health.
7. Use circuit breakers where repeated failures could overload the system.

I also ensure that transactions are rolled back when an operation fails.

---

## 19. What is the difference between horizontal and vertical scaling?

**Answer:**

Vertical scaling means increasing the resources of an existing machine.

For example:

- More CPU.
- More RAM.
- Faster storage.

Horizontal scaling means adding more instances to distribute the workload.

For example:

```plaintext
          Load Balancer
           /    |    \
          /     |     \
       API-1  API-2  API-3
          \     |     /
            Database
```

Vertical scaling is simpler but has hardware and cost limitations.

Horizontal scaling offers greater flexibility, but introduces challenges:

- Shared state.
- Distributed caching.
- Load balancing.
- Data consistency.
- Distributed coordination.
- Instance failures.

For scalable backend services, I generally prefer horizontal scaling with stateless application instances.

---

## 20. How do you investigate a slow API in production?

**Answer:**

I follow a systematic debugging process instead of immediately optimizing the code.

**Step 1: Measure the problem**

Check:

- p50, p95, and p99 latency.
- Request rate.
- Error rate.
- CPU and memory.
- Database connection pool utilization.

**Step 2: Trace the request**

Use distributed tracing to identify where time is spent:

```plaintext
HTTP Request       1200ms
  Authentication     10ms
  Business Logic      20ms
  Redis                5ms
  PostgreSQL        1100ms
  Serialization       65ms
```

**Step 3: Investigate the bottleneck**

If PostgreSQL is slow:

- Check EXPLAIN ANALYZE.
- Check indexes.
- Check locks.
- Check query plans.
- Check connection pool saturation.

If application code is slow:

- Use CPU profiling.
- Use memory profiling.
- Check unnecessary allocations.
- Check blocking operations.

**Step 4: Fix and verify**

Run load tests and compare latency before and after the change.

**Senior-level point:** Don't optimize based on assumptions. Use metrics and profiling to identify the actual bottleneck.

---

**Next:** [Part 4 — Scenario-Based Questions](part-4-scenario-based-questions.md)
