# PART 4 — Scenario-Based Questions

These are questions that distinguish a senior engineer from someone who only knows concepts.

| Scenario | What interviewer expects |
|--------|--------|
| Two users update the same record simultaneously | Optimistic/pessimistic locking |
| API receives duplicate payment requests | Idempotency |
| Redis becomes unavailable | Fallback and resilience strategy |
| Database becomes overloaded | Connection pooling, query optimization, backpressure |
| One service becomes unavailable | Timeouts, retries, circuit breakers |
| Queue contains millions of messages | Consumer scaling and backpressure |
| API has high p99 latency | Distributed tracing and profiling |
| A worker crashes during processing | At-least-once delivery and idempotent consumers |
| A deployment introduces a bug | Rollback and deployment strategy |
| Multiple services need consistent data | Saga, outbox, eventual consistency |

---

# How to prepare for senior backend interviews

Don't just memorize definitions. For every topic, prepare three levels of answers:

1. **Concept:** What is it and why do we need it?
2. **Implementation:** How would you implement it in a real backend using Go?
3. **Production:** What can go wrong, and how would you handle it at scale?

For example, when asked about Redis:

- Junior: What is Redis?
- Mid-level: How do you implement caching?
- Senior: How do you handle cache stampedes, stale data, Redis failures, distributed invalidation, and concurrent cache misses?

---

**Next:** [Part 5 — Database Engineering](part-5-database-engineering.md)
