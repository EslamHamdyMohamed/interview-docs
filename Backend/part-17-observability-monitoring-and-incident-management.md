# PART 17 — Observability, Monitoring & Incident Management

**Target level:** Senior Backend Engineer / SRE / Platform Engineer

**Goal:** Understand how to monitor production systems, identify problems, investigate distributed failures, and maintain service reliability.

This is particularly important for senior engineers because writing code is only part of the job. You must also understand how your application behaves after deployment.

We'll cover 20 interview topics with Go examples and production scenarios.

---

# 1. What Is the Difference Between Monitoring and Observability?

### Interview Question
What is monitoring, and what is observability?

### Answer

**Monitoring** tells us whether predefined conditions are healthy or unhealthy.

**Observability** helps us understand why a system behaves in a particular way by examining its outputs.

Example:

Your API suddenly becomes slow.

Monitoring tells you:

```text
API P95 Latency: 5 seconds
```

Observability helps investigate:

```text
API
 |
 v
Order Service
 |
 v
Payment Service
 |
 v
Database Query
 |
 v
Slow Query: 4.5 seconds
```

### Comparison

| Monitoring | Observability |
|---|---|
| Detects known problems | Helps investigate unknown problems |
| Uses predefined metrics and alerts | Uses logs, metrics, traces and context |
| Answers: Is something wrong? | Answers: Why is it wrong? |
| Usually dashboard and alert focused | Investigation and diagnosis focused |

### Senior-Level Follow-up

**Can we have monitoring without observability?**

Yes.

We might monitor CPU, memory, and HTTP error rates without having enough context to identify why a particular request is failing.

Good observability makes diagnosis much easier.

---

# 2. What Are the Three Pillars of Observability?

### Interview Question
Explain logs, metrics, and distributed traces.

### Answer

The three traditional pillars are:

1. Logs.
2. Metrics.
3. Traces.

They provide different perspectives on application behavior.

### 1. Logs

Logs record discrete events.

Example:

```json
{
  "level": "ERROR",
  "message": "failed to create order",
  "order_id": "ord-123",
  "trace_id": "abc123"
}
```

Useful for:
- Error investigation.
- Business events.
- Debugging.
- Security auditing.

### 2. Metrics

Metrics are numerical measurements collected over time.

Examples:

```text
http_requests_total = 150000
http_request_duration_seconds = 0.25
go_goroutines = 120
```

Useful for:
- Performance monitoring.
- Capacity planning.
- Alerting.
- Trend analysis.

### 3. Distributed Traces

Traces represent the journey of a request across multiple services.

Example:

```text
HTTP Request
     |
     v
API Gateway
     |
     v
Order Service
     |
     +----> PostgreSQL
     |
     +----> Payment Service
                  |
                  v
               Database
```

Each operation is represented by a span.

A trace contains related spans that help identify where latency or failures occur.

### Senior-Level Follow-up

**When would you use each one?**

- Metrics: Detect that something is wrong.
- Logs: Understand what happened.
- Traces: Understand where the problem occurred across services.

In practice, they work best together.

---

# 3. What Is Prometheus?

### Interview Question
What is Prometheus, and how does it collect metrics?

### Answer

Prometheus is an open-source monitoring and time-series database system.

It commonly uses a pull-based architecture.

```text
           Prometheus
                |
          HTTP Scrape
                |
        +-------+-------+
        |               |
        v               v
      Go API          Redis
    /metrics         Exporter
```

Prometheus periodically scrapes metrics from configured targets.

Example:

```text
GET /metrics
```

Response:

```text
http_requests_total{method="GET",status="200"} 1500

http_requests_total{method="POST",status="500"} 25
```

### Important Prometheus components

- Prometheus Server.
- Time-series database.
- PromQL.
- Exporters.
- Service discovery.
- Alertmanager integration.

### What is an Exporter?

An exporter exposes metrics from a system that doesn't natively expose Prometheus metrics.

Examples:

- `node_exporter`: Host metrics.
- `postgres_exporter`: PostgreSQL metrics.
- `redis_exporter`: Redis metrics.

### Senior-Level Follow-up

**Does Prometheus support push-based metrics?**

Its primary model is pull-based scraping.

The Pushgateway allows certain short-lived or batch jobs to expose metrics for later scraping, but it isn't intended as a general replacement for pull-based instrumentation.

---

# 4. What Is the Difference Between Counter, Gauge, Histogram, and Summary?

### Interview Question
Explain Prometheus metric types.

### Answer

These are the four commonly used Prometheus metric types.

| Type | Description | Example |
|---|---|---|
| Counter | Only increases, except reset on restart | Total HTTP requests |
| Gauge | Can increase or decrease | Current memory usage |
| Histogram | Observations grouped into buckets | Request duration |
| Summary | Calculates quantiles and count/sum in the client | Request duration |

### Counter

Example:

```text
http_requests_total = 1000
```

Useful for:
- Total requests.
- Total errors.
- Processed messages.

A counter is usually analyzed using `rate()` or `increase()`.

### Gauge

Example:

```text
active_connections = 25
```

Useful for:
- Active connections.
- Queue depth.
- Memory usage.
- Number of goroutines.

### Histogram

Example:

```text
http_request_duration_seconds_bucket
```

A histogram records observations in configurable buckets.

Useful for calculating latency distributions and server-side percentiles using PromQL.

### Summary

A summary can calculate quantiles in the application process.

However, quantiles from separate instances generally cannot be aggregated meaningfully into a fleet-wide percentile.

### Senior-Level Follow-up

**Why are histograms often preferred for service-wide latency percentiles?**

Because bucket counts can be aggregated across instances.

This allows Prometheus to calculate a fleet-wide approximate percentile using `histogram_quantile()`.

---

# 5. What Is PromQL?

### Interview Question
What is PromQL, and how do you use it?

### Answer

PromQL is Prometheus Query Language.

It allows us to query, aggregate, and analyze time-series metrics.

### Example 1: Total HTTP Requests

```promql
http_requests_total
```

### Example 2: Requests Per Second

```promql
rate(http_requests_total[5m])
```

This calculates the per-second average increase over the last five minutes.

### Example 3: HTTP Error Rate

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

### Example 4: P95 Latency

Assuming the histogram uses seconds:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

### Example 5: CPU Usage

```promql
rate(process_cpu_seconds_total[5m])
```

### Senior-Level Follow-up

**What's the difference between `rate()` and `increase()`?**

- `rate()`: Average per-second increase over a time window.
- `increase()`: Estimated total increase over a time window.

For request throughput, `rate()` is commonly useful.

---

# 6. What Is Grafana?

### Interview Question
What is Grafana, and how does it work with Prometheus?

### Answer

Grafana is used to visualize and explore metrics, logs, and traces from connected data sources.

Example:

```text
              Grafana
                 |
       +---------+---------+
       |         |         |
       v         v         v
  Prometheus    Loki      Jaeger
   Metrics      Logs      Traces
```

A backend dashboard might contain:

**Application metrics**
- Request rate.
- Error rate.
- P50/P95/P99 latency.
- Active connections.
- Goroutine count.

**Infrastructure metrics**
- CPU.
- Memory.
- Disk usage.
- Network traffic.

**Database metrics**
- Active connections.
- Query latency.
- Locks.
- Cache hit ratio.

### Senior-Level Follow-up

**What makes a good dashboard?**

A good dashboard should:
- Focus on important service indicators.
- Show trends over time.
- Make abnormal behavior obvious.
- Provide useful drill-down links.
- Avoid unnecessary panels.
- Include business-critical metrics where relevant.

---

# 7. What Are RED and USE Methodologies?

### Interview Question
Explain RED and USE monitoring methodologies.

### Answer

These are practical approaches to deciding what to monitor.

## RED Method

Mostly used for request-driven services.

RED stands for:

| Metric | Meaning |
|---|---|
| Rate | Requests per second |
| Errors | Failed requests |
| Duration | Request latency |

Example:

```text
Go API

Rate:     2,000 req/sec
Errors:   1.5%
Duration: P95 = 250ms
```

## USE Method

Commonly used for infrastructure resources.

USE stands for:

| Metric | Meaning |
|---|---|
| Utilization | How busy is the resource? |
| Saturation | How much work is waiting? |
| Errors | How many errors occur? |

Example:

```text
CPU:
Utilization: 85%
Saturation:  High run queue
Errors:      N/A

Disk:
Utilization: 70%
Saturation:  High I/O wait
Errors:      3 I/O errors
```

### Senior-Level Follow-up

**Which methodology should we use?**

Both.

RED helps monitor application behavior.

USE helps investigate infrastructure bottlenecks.

---

# 8. What Are the Four Golden Signals?

### Interview Question
What are Google's four golden signals?

### Answer

The four golden signals are:

1. Latency.
2. Traffic.
3. Errors.
4. Saturation.

### Latency

How long does a request take?

Monitor:
- P50.
- P95.
- P99.

### Traffic

How much demand is the system receiving?

Examples:
- HTTP requests per second.
- Messages consumed per second.
- Active WebSocket connections.

### Errors

How many requests fail?

Examples:
- HTTP 500.
- Timeout.
- Database failures.
- Failed message processing.

### Saturation

How close is the system to its capacity?

Examples:
- CPU.
- Memory.
- Database connection pool.
- Queue depth.
- Worker utilization.

### Senior-Level Follow-up

**Why isn't average latency enough?**

Because averages hide tail latency.

Example:

```text
Request latencies:

10ms
12ms
15ms
18ms
5,000ms
```

The average doesn't show how badly the slowest requests affect users.

P95 and P99 help reveal tail latency.

---

# 9. What Is OpenTelemetry?

### Interview Question
What is OpenTelemetry, and why do we use it?

### Answer

OpenTelemetry is an open-source observability framework for generating, collecting, and exporting telemetry data.

It supports:

- Traces.
- Metrics.
- Logs.

It provides vendor-neutral instrumentation APIs and SDKs.

### Architecture

```text
           Go Application
                 |
                 v
          OpenTelemetry SDK
                 |
                 v
       OpenTelemetry Collector
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Prometheus   Jaeger    Loki
    Metrics     Traces    Logs
```

### Why use the Collector?

It separates application instrumentation from telemetry backends.

The Collector can:
- Receive telemetry.
- Process telemetry.
- Filter data.
- Add attributes.
- Batch telemetry.
- Export to multiple backends.

### Senior-Level Follow-up

**Does OpenTelemetry replace Prometheus and Jaeger?**

No.

OpenTelemetry standardizes instrumentation and telemetry pipelines.

Prometheus, Jaeger, and other backends can still store, query, and visualize the data.

---

# 10. How Do You Implement Distributed Tracing?

### Interview Question
How does distributed tracing work across microservices?

### Answer

Distributed tracing tracks a request as it moves across services.

Each trace contains multiple spans.

Example:

```text
Trace ID: abc123

API Gateway       200ms
    |
    v
Order Service     150ms
    |
    +----> PostgreSQL     40ms
    |
    +----> Payment        90ms
                 |
                 v
             Payment DB  60ms
```

A span contains information such as:
- Operation name.
- Start and end time.
- Attributes.
- Status.
- Parent-child relationship.

### Context Propagation

When Service A calls Service B, trace context must be propagated.

OpenTelemetry commonly uses W3C Trace Context.

HTTP headers:

```http
traceparent: 00-<trace-id>-<span-id>-01
```

The receiving service extracts the context and creates a child span.

### Senior-Level Follow-up

**What happens if one service doesn't propagate trace context?**

The trace may become disconnected or incomplete.

You lose the ability to understand the full request journey.

Ensure instrumentation and propagation are configured consistently across services and messaging boundaries.

---

# 11. What Is Jaeger?

### Interview Question
What is Jaeger, and how does it help debug microservices?

### Answer

Jaeger is a distributed tracing platform used to collect, store, and visualize traces.

It helps identify:
- Slow services.
- Slow database queries.
- Dependency failures.
- Network latency.
- Bottlenecks across distributed requests.

### Example

Imagine an API request takes 5 seconds.

Jaeger shows:

```text
API Gateway          5000ms
    |
    v
Order Service         4900ms
    |
    +---- PostgreSQL     100ms
    |
    +---- Payment        4700ms
                |
                v
             External API
```

Now we know the Payment dependency is responsible for most of the latency.

Without distributed tracing, we might spend time investigating the wrong service.

### Senior-Level Follow-up

**Does Jaeger replace application logs?**

No.

Jaeger explains the request journey and timing.

Logs provide detailed events and error context.

You can correlate them using trace IDs.

---

# 12. How Do You Implement Structured Logging in Go?

### Interview Question
What is structured logging, and why is it better than plain-text logging?

### Answer

Structured logging stores log information as key-value fields instead of unstructured text.

Go provides the `log/slog` package.

### Plain-text logging

```go
log.Println("failed to create order")
```

### Structured logging

```go
logger.Error(
    "failed to create order",
    "order_id", orderID,
    "user_id", userID,
    "error", err,
)
```

Example JSON output:

```json
{
  "time": "2026-12-30T12:00:00Z",
  "level": "ERROR",
  "msg": "failed to create order",
  "order_id": "ord-123",
  "user_id": "user-456",
  "error": "database timeout"
}
```

### Configure JSON logging

```go
logger := slog.New(
    slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    }),
)

slog.SetDefault(logger)
```

### Add contextual fields

```go
logger := slog.With(
    "service", "order-service",
    "environment", "production",
)
```

### Benefits

- Easy searching.
- Better filtering.
- Machine-readable data.
- Easier aggregation.
- Consistent log fields.

### Senior-Level Follow-up

**Should we log every request and every database query?**

Not necessarily.

Excessive logging increases storage costs and can affect performance.

Use appropriate log levels and sampling where necessary.

Never log passwords, access tokens, or sensitive personal information.

---

# 13. What Is Log Correlation?

### Interview Question
How do you correlate logs across microservices?

### Answer

Log correlation connects log events belonging to the same request or operation.

The most important identifiers are:

- Trace ID.
- Span ID.
- Request ID.
- Correlation ID.

Example:

```text
Client Request
     |
     v
API Gateway
Trace ID: abc123
     |
     v
Order Service
Trace ID: abc123
     |
     v
Payment Service
Trace ID: abc123
```

All services should preserve the trace context.

### Go Example

You can retrieve the trace ID from an OpenTelemetry span:

```go
func LogRequest(ctx context.Context, logger *slog.Logger) {
    spanContext := trace.SpanContextFromContext(ctx)

    logger.InfoContext(
        ctx,
        "processing request",
        "trace_id", spanContext.TraceID().String(),
        "span_id", spanContext.SpanID().String(),
    )
}
```

Required import:

```go
"go.opentelemetry.io/otel/trace"
```

### Why is this useful?

Suppose a customer reports that an order failed.

If you have the trace ID, you can search logs across:
- API Gateway.
- Order Service.
- Payment Service.
- Notification Service.

You don't need to search using timestamps and guess which logs belong together.

### Senior-Level Follow-up

**Is a request ID the same as a trace ID?**

Not necessarily.

A request ID can identify one request at a particular service boundary.

A trace ID identifies the distributed operation across multiple services and spans.

You can use both, but they serve different purposes.

---

# 14. How Do You Design an Alerting Strategy?

### Interview Question
How do you decide when to trigger an alert?

### Answer

An alert should indicate a problem that requires investigation or action.

I distinguish between:

**Warning alerts**

Something is abnormal, but the service is still operating within acceptable limits.

**Critical alerts**

The service is unavailable, severely degraded, or approaching a critical failure condition.

### Example alerts

| Metric | Condition | Severity |
|---|---|---|
| HTTP error rate | Above 5% for 5 minutes | Critical |
| P95 latency | Above 1 second for 10 minutes | Warning |
| CPU utilization | Above 90% for 10 minutes | Warning |
| Disk usage | Above 95% | Critical |
| Kafka consumer lag | Increasing continuously | Warning |
| Database connections | Near maximum capacity | Critical |

These thresholds are illustrative. Real thresholds should be based on service behavior and SLOs.

### Prometheus Alert Example

```yaml
groups:
  - name: api-alerts
    rules:
      - alert: HighHTTPErrorRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[5m]))
            /
            sum(rate(http_requests_total[5m]))
          ) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High HTTP error rate"
          description: "More than 5% of requests are failing."
```

### Senior-Level Follow-up

**Should we alert on every high CPU event?**

No.

High CPU doesn't necessarily mean the service is unhealthy.

An alert should ideally indicate user impact, imminent capacity exhaustion, or a condition that requires action.

---

# 15. How Do You Implement SLI, SLO, and Error Budgets in Practice?

### Interview Question
How would you define an SLO for a Go API?

### Answer

Let's assume we operate an Order API.

We define two important SLIs.

### Availability SLI

```text
Successful valid requests
-------------------------
Total valid requests
```

### Latency SLI

Percentage of valid requests completed within 300 milliseconds.

For example:

```text
99% of valid requests should complete
within 300ms over a rolling 30-day window.
```

### Define the SLO

```text
Availability SLO: 99.9%
Latency SLO:      99% under 300ms
```

### Measure the error budget

For a 30-day period:

```text
Total minutes = 43,200

Availability target = 99.9%

Allowed downtime = 43.2 minutes
```

### Why is this useful?

It gives the team an objective way to evaluate reliability.

Instead of saying:

"Our API seems slow."

We can say:

"Our latency SLO is being violated, and our error budget is being consumed faster than expected."

### Senior-Level Follow-up

**Should every endpoint have the same SLO?**

Not necessarily.

A payment endpoint may require different reliability and latency objectives from an analytics export endpoint.

SLOs should reflect business criticality and user expectations.

---

# 16. How Do You Monitor PostgreSQL?

### Interview Question
What PostgreSQL metrics should you monitor in production?

### Answer

I would monitor several categories.

### 1. Connections

- Active connections.
- Idle connections.
- Maximum connections.
- Connection acquisition latency.

### 2. Query Performance

- Slow queries.
- Query execution time.
- Transactions per second.
- Rows scanned versus returned.
- Lock waits.

### 3. Database Health

- CPU.
- Memory.
- Disk usage.
- Disk I/O.
- Replication lag.
- Deadlocks.

### 4. Cache and Storage

- Buffer cache hit ratio.
- Table size.
- Index size.
- Table bloat.
- WAL generation.

### Useful PostgreSQL queries

Check active connections:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

Find long-running queries:

```sql
SELECT
    pid,
    now() - query_start AS duration,
    state,
    query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

Check database size:

```sql
SELECT pg_size_pretty(
    pg_database_size(current_database())
);
```

### Senior-Level Follow-up

**What if PostgreSQL has available connections but requests are still timing out?**

Investigate:
- Connection pool acquisition latency.
- Slow queries.
- Lock contention.
- Disk I/O.
- Network latency.
- Long-running transactions.
- Application-side timeouts.

Connection count alone doesn't tell us whether the database is healthy.

---

# 17. How Do You Monitor Redis?

### Interview Question
Which Redis metrics are important?

### Answer

I would monitor:

| Metric | Why |
|---|---|
| Memory usage | Detect memory pressure |
| Evicted keys | Detect eviction activity |
| Hit ratio | Evaluate cache effectiveness |
| Connected clients | Detect connection growth |
| Commands/sec | Measure workload |
| Command latency | Identify performance issues |
| CPU usage | Detect processing bottlenecks |
| Replication lag | Monitor replica freshness |
| Keyspace size | Understand data growth |

### Useful Redis commands

Memory:

```bash
redis-cli INFO memory
```

Statistics:

```bash
redis-cli INFO stats
```

Clients:

```bash
redis-cli INFO clients
```

Latency:

```bash
redis-cli LATENCY LATEST
```

### Cache Hit Ratio

A simplified calculation:

$$
HitRatio = \frac{Hits}{Hits + Misses}
$$

For example:

```text
Hits:   900,000
Misses: 100,000

Hit Ratio = 90%
```

### Senior-Level Follow-up

**Is a high cache hit ratio always good?**

No.

A high hit ratio doesn't guarantee low latency or correct behavior.

We also need to check:
- Stale data.
- Memory pressure.
- Evictions.
- Hot keys.
- Command latency.
- Whether the cache is helping important workloads.

---

# 18. How Do You Monitor Kafka?

### Interview Question
What Kafka metrics should you monitor?

### Answer

Kafka monitoring is important because a healthy broker doesn't necessarily mean consumers are processing messages successfully.

### Important metrics

| Metric | Meaning |
|---|---|
| Consumer lag | Difference between produced and consumed offsets |
| Messages/sec | Throughput |
| Produce latency | Producer performance |
| Fetch latency | Consumer performance |
| Under-replicated partitions | Replication health |
| Offline partitions | Partition availability |
| Request errors | Broker/client failures |
| Consumer rebalances | Consumer group instability |

### What is Consumer Lag?

Suppose:

```text
Latest offset: 10,000
Consumer offset: 8,000
```

Lag:

```text
10,000 - 8,000 = 2,000 messages
```

This means the consumer is 2,000 messages behind.

### Why might consumer lag increase?

- Consumer processing is slow.
- Consumer count is insufficient.
- External dependencies are slow.
- Messages are failing repeatedly.
- Consumer rebalancing occurs frequently.
- Traffic increases beyond processing capacity.

### Senior-Level Follow-up

**Should we always increase the number of consumers?**

No.

A consumer group can have at most one active consumer per partition at a time.

Adding more consumers than partitions won't increase parallelism for that topic.

Also, if PostgreSQL is the bottleneck, adding consumers could make the situation worse.

---

# 19. What Is Alert Fatigue?

### Interview Question
What is alert fatigue, and how do you prevent it?

### Answer

Alert fatigue happens when engineers receive too many alerts, especially alerts that aren't actionable.

Eventually, engineers may ignore alerts or respond slowly.

### Example

Imagine receiving:

```text
CPU > 70%: 100 alerts
Memory > 60%: 100 alerts
Request count increased: 100 alerts
```

But the service is healthy.

These alerts create noise.

### How to prevent alert fatigue

1. Alert on meaningful symptoms.
2. Use SLO-based alerting.
3. Group related alerts.
4. Deduplicate repeated notifications.
5. Use appropriate severity levels.
6. Configure alert inhibition.
7. Remove obsolete alerts.
8. Ensure every critical alert has an owner and response procedure.

### Senior-Level Follow-up

**Should we alert on CPU or on user-facing latency?**

Both can be useful, but user-facing symptoms should generally drive paging decisions.

CPU is often a diagnostic or capacity signal unless it indicates imminent resource exhaustion.

---

# 20. How Do You Handle Production Incidents?

### Interview Question
A production service becomes unavailable. How do you handle the incident?

### Answer

I follow a structured incident response process.

```text
Detection
   |
   v
Assessment
   |
   v
Mitigation
   |
   v
Investigation
   |
   v
Recovery
   |
   v
Postmortem
   |
   v
Preventive Actions
```

### Step 1: Detection

The issue is detected through:
- Alerts.
- Monitoring dashboards.
- Customer reports.
- Automated health checks.

### Step 2: Assessment

Understand:
- Impact.
- Affected services.
- Number of customers.
- Start time.
- Business-critical functionality affected.

### Step 3: Mitigation

Prioritize restoring service.

Possible actions:
- Roll back a deployment.
- Disable a problematic feature.
- Restart an unhealthy component when appropriate.
- Scale capacity.
- Route traffic away from an unhealthy instance.

### Step 4: Investigation

Use:
- Logs.
- Metrics.
- Distributed traces.
- Deployment history.
- Infrastructure events.

### Step 5: Recovery

Verify:
- Error rates return to normal.
- Latency is acceptable.
- Dependencies are healthy.
- Queues are draining.
- Business workflows succeed.

### Step 6: Postmortem

Document:
- Timeline.
- Impact.
- Root cause.
- Detection gaps.
- Resolution.
- Preventive actions.

### Senior-Level Follow-up

**Should we investigate the root cause before mitigating?**

Not necessarily.

Restoring service and reducing customer impact should usually be the priority.

We can investigate the root cause after the system is stable.

---

# 21. What Is a Blameless Postmortem?

### Interview Question
What is a blameless postmortem?

### Answer

A blameless postmortem is a structured review of an incident that focuses on understanding system weaknesses rather than blaming individuals.

Suppose an engineer deploys a change that causes an outage.

Instead of asking:

"Who made this mistake?"

We investigate:

- Why did the change pass testing?
- Why didn't staging detect the problem?
- Why did deployment continue?
- Why wasn't rollback automatic?
- Why did monitoring fail to detect it earlier?

### Postmortem Structure

```text
1. Incident Summary
2. Business Impact
3. Timeline
4. Root Cause
5. Contributing Factors
6. Detection and Response
7. What Went Well
8. What Went Wrong
9. Action Items
```

### Example action items

| Problem | Action |
|---|---|
| No database migration validation | Add migration checks to CI |
| Missing latency alert | Introduce SLO-based alert |
| Slow rollback | Automate deployment rollback |
| Missing dependency timeout | Configure bounded timeouts |

### Senior-Level Follow-up

**Why is blameless culture important?**

People are more likely to report mistakes and weaknesses honestly.

This helps organizations identify systemic problems and improve reliability.

---

# Real-World Senior Engineer Scenario

## Scenario: Your Go Microservices Suddenly Experience High Latency

Imagine your architecture:

```text
                  API Gateway
                       |
                       v
                  Order Service
                       |
              +--------+--------+
              |                 |
              v                 v
           PostgreSQL       Payment Service
              |                 |
              v                 v
           Redis             External API
```

You receive an alert:

```text
Order API P95 Latency: 4 seconds

Normal P95: 200ms
```

### Question 1: Where would you start?

First, check the Golden Signals:

| Signal | What to investigate |
|---|---|
| Latency | P50, P95, P99 |
| Traffic | Request rate |
| Errors | HTTP 5xx, timeouts |
| Saturation | CPU, memory, connections, queues |

### Question 2: How would you identify the slow dependency?

Open the distributed trace in Jaeger.

Suppose you discover:

```text
Order Service       4000ms
    |
    +---- PostgreSQL  100ms
    |
    +---- Redis        20ms
    |
    +---- Payment    3800ms
```

The Payment Service is responsible for most of the latency.

### Question 3: What would you investigate next?

Check Payment Service:

- Request rate.
- Error rate.
- P95/P99 latency.
- Goroutine count.
- CPU and memory.
- External API latency.
- Connection pool utilization.
- Recent deployments.

Check its logs using the trace ID.

### Question 4: What if the external payment provider is slow?

Possible mitigations:

1. Configure appropriate timeouts.
2. Apply a circuit breaker.
3. Limit concurrent requests using a bulkhead.
4. Avoid retrying every failed request immediately.
5. Return controlled errors where payment cannot be completed.

Never mark an order as paid just because the payment provider timed out. The payment outcome may be unknown and must be reconciled safely.

### Question 5: How would you prevent this in the future?

- Add dependency-level latency metrics.
- Introduce distributed tracing.
- Configure timeout budgets.
- Add circuit breakers where appropriate.
- Create alerts based on SLO violations.
- Test dependency failure scenarios.
- Monitor payment-provider health.

**Key lesson:** Monitoring tells you that the system is slow. Distributed tracing helps you identify where the time is being spent.

---

# Part 17 — Quick Assessment

Try answering these as if you're in a senior backend interview.

1. What's the difference between monitoring and observability?
2. Explain logs, metrics, and traces.
3. How does Prometheus collect metrics?
4. What's the difference between Counter, Gauge, Histogram, and Summary?
5. What is PromQL?
6. How do you calculate HTTP error rate?
7. How do you calculate P95 latency?
8. What's the difference between RED and USE?
9. Explain the four Golden Signals.
10. What is OpenTelemetry?
11. What's the responsibility of the OpenTelemetry Collector?
12. How does distributed tracing work?
13. What's the difference between Trace ID and Request ID?
14. How do you implement structured logging in Go?
15. What is Jaeger?
16. How would you design an alerting strategy?
17. What PostgreSQL metrics do you monitor?
18. How do you monitor Redis?
19. What is Kafka consumer lag?
20. What is alert fatigue?
21. How do you handle production incidents?
22. What is a blameless postmortem?

---

**Next:** [Part 18 — Production Engineering & Troubleshooting](part-18-production-engineering-and-troubleshooting.md)
