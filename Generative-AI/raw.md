# **Phase 10 — Production, Performance & Cost**

This is the final phase of our GenAI interview roadmap.

At this stage, interviewers expect you to think beyond integrating an LLM API. They want to know how you would operate an AI application with real users, high traffic, unpredictable latency, expensive requests, failures, and strict reliability requirements.

Your Golang and microservices experience is especially relevant here.

## **1. How do you design a production-ready AI application?**

**Interview answer:**

I design the AI application as a set of independent components rather than coupling the entire business flow to an LLM provider.

A typical architecture:

**Frontend / Client**

**API Gateway**

Authentication · Rate limiting · Tenant context

**AI Application Service**

Orchestration · Prompt management · Context management

**LLM Gateway**

Routing · Fallback

**RAG Service**

Embeddings · Retrieval

PostgreSQL

Redis

Message Queue

Vector DB

**External LLM Providers**

OpenAI · Anthropic · Gemini · Self-hosted models

I focus on:

- Scalability.
- Reliability.
- Security.
- Cost management.
- Observability.
- Evaluation.
- Provider independence.

The LLM should be an external dependency, not the owner of business-critical state.

## **2. How do you scale an AI application?**

**Interview answer:**

I first identify which components are stateless and which maintain state.

Stateless API and orchestration instances can be horizontally scaled behind a load balancer.

However, AI applications have additional bottlenecks:

- Provider rate limits.
- Token-per-minute limits.
- Concurrent LLM requests.
- Embedding generation.
- Vector database throughput.
- Long-running agent workflows.
- Streaming connections.

My approach:

1. Horizontally scale stateless API instances.
2. Use Redis or a database for shared state.
3. Separate synchronous requests from asynchronous jobs.
4. Use worker pools for background processing.
5. Apply concurrency limits.
6. Monitor provider capacity.
7. Cache reusable results where safe.

**Senior-level point:** Scaling our Go API does not automatically increase the capacity of the LLM provider. The provider may become the bottleneck first.

## **3. How do you handle LLM rate limits?**

**Interview answer:**

LLM providers commonly enforce limits such as:

- Requests per minute (RPM).
- Tokens per minute (TPM).
- Requests per day.
- Concurrent requests.

For example, our application may receive 1,000 requests per minute while the provider only permits 100.

I implement a centralized rate-limiting strategy.

Possible layers:

| Layer               | Responsibility                  |
| ------------------- | ------------------------------- |
| API Gateway         | Protect application endpoints   |
| Tenant limiter      | Enforce customer quotas         |
| Model limiter       | Respect model RPM/TPM           |
| Concurrency limiter | Limit in-flight requests        |
| Queue               | Absorb temporary traffic spikes |

For distributed applications, Redis can coordinate limits across multiple Go instances.

I would also distinguish between user-facing limits and provider limits. A tenant may be within its quota while the provider is overloaded.

## **4. How do you implement concurrency control in Go?**

**Interview answer:**

I use bounded concurrency rather than allowing unlimited goroutines to call the LLM provider.

A simple worker semaphore:

```go
type LLMClient struct {
    semaphore chan struct{}
}

func NewLLMClient(maxConcurrent int) *LLMClient {
    return &LLMClient{
        semaphore: make(chan struct{}, maxConcurrent),
    }
}

func (c *LLMClient) Generate(
    ctx context.Context,
    prompt string,
) (string, error) {
    select {
    case c.semaphore <- struct{}{}:
        defer func() {
            <-c.semaphore
        }()
    case <-ctx.Done():
        return "", ctx.Err()
    }

    return callProvider(ctx, prompt)
}
```

This limits concurrent requests within one process.

For a distributed application, each instance having a local limit is not enough to enforce a global provider limit. I would use a distributed limiter or a centralized LLM gateway.

**Senior-level follow-up:** A semaphore limits concurrency, not requests per minute or token consumption. Those need separate controls.

## **5. How do you reduce LLM latency?**

**Interview answer:**

I break latency into individual stages.

```plaintext
Total latency =
    Authentication
  + Context retrieval
  + Embedding generation
  + Vector search
  + LLM processing
  + Tool execution
  + Response delivery
```

Then I optimize the actual bottleneck.

Techniques include:

- Use smaller models for simple tasks.
- Reduce unnecessary context.
- Optimize database queries.
- Cache embeddings and retrieval results.
- Parallelize independent operations.
- Stream responses.
- Avoid unnecessary agent iterations.
- Use faster providers or model variants where appropriate.

I measure:

- p50 latency.
- p95 latency.
- p99 latency.
- Time to first token (TTFT).
- Total generation time.

**Important distinction:** Streaming improves perceived latency, but it does not necessarily reduce the time required to generate the complete answer.

## **6. What is Time to First Token (TTFT)?**

**Interview answer:**

TTFT measures the time between sending an LLM request and receiving its first generated token.

For example:

- Request starts: 0 ms.
- First token arrives: 800 ms.
- Full response finishes: 4,000 ms.

TTFT is 800 ms.

This is particularly important for conversational applications because users see progress earlier.

I optimize TTFT through:

- Smaller models.
- Shorter prompts.
- Reduced retrieval overhead.
- Provider selection.
- Prompt caching when supported.
- Efficient streaming infrastructure.

## **7. How do you implement streaming in Go?**

**Interview answer:**

I typically use Server-Sent Events (SSE) for one-way streaming from the server to the client.

The architecture:

```plaintext
Frontend
   |
   | HTTP request
   v
Go API
   |
   | Streaming request
   v
LLM Provider
   |
   | Tokens / events
   v
Go API
   |
   | SSE events
   v
Frontend
```

A simplified Gin example:

```go
func StreamResponse(c *gin.Context) {
    ctx := c.Request.Context()

    stream, err := llm.GenerateStream(
        ctx,
        "Explain distributed caching",
    )
    if err != nil {
        c.JSON(500, gin.H{"error": "generation failed"})
        return
    }

    c.Header("Content-Type", "text/event-stream")
    c.Header("Cache-Control", "no-cache")
    c.Header("X-Accel-Buffering", "no")

    for {
        token, err := stream.Recv()

        if errors.Is(err, io.EOF) {
            return
        }

        if err != nil {
            return
        }

        if _, err := fmt.Fprintf(
            c.Writer,
            "data: %s\n\n",
            token,
        ); err != nil {
            return
        }

        c.Writer.Flush()
    }
}
```

Production considerations:

- Handle client disconnections.
- Propagate context cancellation.
- Handle provider stream errors.
- Prevent proxy buffering.
- Avoid unbounded buffering.
- Handle partial tool calls correctly.
- Define a terminal event for completion and errors.

Also, production SSE implementations should encode events safely rather than inserting arbitrary provider content into raw event framing.

## **8. How do you reduce LLM costs?**

**Interview answer:**

I approach cost optimization at multiple levels.

### **A. Model selection**

Use cheaper models for simple tasks and more capable models for complex tasks.

### **B. Token optimization**

Reduce unnecessary:

- Conversation history.
- System prompt size.
- Retrieved documents.
- Duplicate context.
- Output length.

### **C. Caching**

Cache reusable:

- Embeddings.
- Retrieval results.
- Stable responses.
- Repeated classification results.

### **D. Agent optimization**

- Limit tool calls.
- Set maximum iterations.
- Avoid unnecessary reasoning cycles.
- Use deterministic workflows when possible.

### **E. Usage controls**

- Per-tenant quotas.
- Monthly budgets.
- Token limits.
- Alerts for unusual consumption.

**Senior-level point:** The cheapest model is not always the cheapest solution. If it produces poor answers and requires multiple retries, its total cost can be higher.

## **9. How do you calculate LLM cost?**

**Interview answer:**

A basic cost calculation is:

\\[ Cost = (InputTokens \times InputRate) + (OutputTokens \times OutputRate) \\]

Assume a hypothetical provider price:

- Input: $2 per million tokens.
- Output: $8 per million tokens.

A request consumes:

- 10,000 input tokens.
- 2,000 output tokens.

Calculation:

\\[ InputCost = \frac{10,000}{1,000,000}\times 2 \\]

\\[ OutputCost = \frac{2,000}{1,000,000}\times 8 \\]

\\[ TotalCost = \\$0.036 \\]

For 100,000 requests:

\\[ 100,000 \times 0.036 = \\$3,600 \\]

Illustrative prices only. Actual provider prices, cached-token rates, batch pricing and model-specific billing vary.

In production, I track actual provider usage rather than estimating from character counts.

## **10. What is semantic caching?**

**Interview answer:**

Semantic caching stores previous responses and retrieves them when a new query is semantically similar to a previous query.

Traditional caching:

```plaintext
"How does Redis work?"
```

matches the same cache key.

Semantic caching may match:

```plaintext
"Explain Redis architecture"
```

and:

```plaintext
"How does Redis work?"
```

because their embeddings are similar.

Typical flow:

1. Receive a query.
2. Generate its embedding.
3. Search cached query embeddings.
4. Check similarity threshold.
5. Validate cache eligibility and scope.
6. Return cached response or call the LLM.
7. Store the new response if appropriate.

**Important risks:**

- Different users may have different permissions.
- Data may become outdated.
- Similar questions can have different meanings.
- Tenant-specific data must not leak.

Cache keys and cache eligibility must account for tenant, authorization context, model, prompt version, and relevant data versions.

## **11. How do you handle LLM provider failures?**

**Interview answer:**

I assume external LLM providers will experience:

- Timeouts.
- Rate limits.
- 5xx errors.
- Network failures.
- Temporary unavailability.
- Invalid responses.

I use:

1. Bounded retries.
2. Exponential backoff with jitter.
3. Timeouts.
4. Circuit breakers.
5. Provider fallback when appropriate.
6. Graceful degradation.

Example:

```plaintext
Request
   |
   v
Primary Provider
   |
   +---- Success ----> Response
   |
   +---- Failure
          |
          v
     Retry if transient
          |
          v
     Fallback Provider
          |
          +---- Success
          |
          +---- Failure
                 |
                 v
          Graceful error
```

However, I do not blindly retry every failure.

For example:

| Error            | Strategy                               |
| ---------------- | -------------------------------------- |
| 429              | Respect retry instructions and backoff |
| 500/503          | Bounded retry                          |
| Timeout          | Retry cautiously                       |
| Invalid API key  | Do not retry                           |
| Invalid request  | Do not retry                           |
| Context too long | Reduce context or reject               |

**Senior-level point:** Fallback models may behave differently or support different capabilities. The application must validate compatibility rather than assuming every provider is interchangeable.

## **12. What is a circuit breaker, and why use it?**

**Interview answer:**

A circuit breaker prevents repeated calls to a failing external dependency.

It has three main states:

Closed

Requests allowed

Open

Requests rejected

Half-open

Test requests

Closed → failures exceed threshold → Open → wait → Half-open → success returns to Closed; failure returns to Open.

Why use it?

Without a circuit breaker, our application may continue sending requests to a provider that is already unavailable, increasing latency and consuming resources.

In distributed AI applications, I would configure circuit breakers per provider/model or dependency rather than treating all LLM services as one failure domain.

## **13. How do you handle long-running AI tasks?**

**Interview answer:**

I avoid keeping HTTP requests open for expensive or long-running workflows.

Instead, I use asynchronous processing.

Example: A customer uploads 10,000 documents for indexing.

Architecture:

**Upload API**

**Validate and store documents**

**Create indexing job**

**Queue**

**Go Workers**

**Chunking → Embeddings → Vector DB**

**Update job status and notify client**

I persist job state so the workflow survives restarts.

A job could have:

```plaintext
id
tenant_id
status
attempts
created_at
started_at
completed_at
error
```

Possible states:

```plaintext
pending
processing
completed
failed
cancelled
```

Production considerations:

- Idempotent processing.
- Retry policy.
- Dead-letter queue.
- Worker concurrency.
- Backpressure.
- Progress tracking.
- Job timeout.
- Tenant-level quotas.

This is a familiar distributed-systems problem, but embedding and LLM calls add external rate limits and variable processing time.

## **14. How do you handle backpressure?**

**Interview answer:**

Backpressure prevents the system from accepting more work than it can process.

Suppose:

- Incoming rate: 500 jobs/second.
- Worker processing rate: 100 jobs/second.

The queue grows by approximately 400 jobs/second.

Without controls, this can exhaust memory, increase costs and create huge delays.

My solution:

- Bounded queues.
- Worker concurrency limits.
- Admission control.
- Per-tenant quotas.
- Load shedding.
- Queue-age monitoring.
- Retry with backoff.

I may reject new requests with a retryable response when capacity is exhausted rather than allowing the system to become unstable.

## **15. How do you design AI observability?**

**Interview answer:**

Traditional observability focuses on logs, metrics and traces.

AI observability needs an additional quality dimension.

I monitor four categories:

| Category    | Metrics                                 |
| ----------- | --------------------------------------- |
| Performance | Latency, TTFT, p95, p99                 |
| Reliability | Errors, timeouts, retries, availability |
| Cost        | Input/output tokens, cost per task      |
| Quality     | Correctness, groundedness, task success |

I also trace individual AI execution steps:

```plaintext
trace_id: abc123

request
 ├── authentication
 ├── conversation retrieval
 ├── embedding generation
 ├── vector search
 ├── prompt construction
 ├── LLM generation
 ├── tool execution
 └── response
```

I use OpenTelemetry for tracing and metrics, with dashboards and alerts.

One critical consideration: tracing should not expose secrets, full private prompts, or sensitive retrieved documents by default.

## **16. What is graceful degradation in AI applications?**

**Interview answer:**

Graceful degradation means preserving essential application functionality when AI services become unavailable.

For example, in an e-commerce application:

If the AI recommendation service fails, users should still be able to:

- Browse products.
- Search using traditional filters.
- View product details.
- Place orders.

The core business should not depend entirely on the LLM.

Possible fallbacks:

- Use keyword search instead of semantic search.
- Use a smaller model.
- Return cached results when still valid.
- Disable nonessential AI features.
- Ask users to retry later.

**Senior-level point:** AI should enhance the application, not become a single point of failure for the entire business.

## **17. How do you deploy AI applications safely?**

**Interview answer:**

I treat prompts, models, embeddings, retrieval configurations and application code as versioned production artifacts.

My deployment strategy:

1. Run automated unit and integration tests.
2. Run AI evaluation datasets.
3. Run security tests.
4. Deploy to staging.
5. Run load tests.
6. Deploy gradually using canary or traffic splitting.
7. Monitor quality, cost, latency and errors.
8. Roll back if thresholds are violated.

Important versioning dimensions:

```plaintext
application_version
model_version
prompt_version
embedding_model_version
chunking_version
retrieval_version
tool_schema_version
evaluation_dataset_version
```

Why?

Because a regression may come from a changed prompt, model, embedding model or retrieval strategy, even when the application code hasn't changed.

## **18. How do you design an AI system for one million users?**

**Interview answer:**

I start by clarifying traffic patterns and workload characteristics rather than designing from the user count alone.

Questions I ask:

- How many daily active users?
- How many concurrent users?
- What is the average requests-per-user rate?
- What percentage of requests use RAG?
- What percentage invoke tools?
- What are the latency requirements?
- What is the cost budget?
- Are requests synchronous or asynchronous?

Then I estimate traffic.

Suppose:

- 1,000,000 registered users.
- 100,000 daily active users.
- 10 AI requests per active user per day.

Total:

\\[ 100,000 \times 10 = 1,000,000 \\]

AI requests/day.

Average requests per second:

\\[ \frac{1,000,000}{86,400} \approx 11.57 \\]

But average traffic is not peak traffic. I would use traffic distribution and load tests to estimate peak capacity.

The architecture would include:

- Horizontally scaled Go APIs.
- Shared conversation storage.
- Redis for appropriate caching and distributed limits.
- Vector database with tenant-aware retrieval.
- LLM gateway.
- Queue and worker pools.
- Provider concurrency management.
- Observability and cost tracking.
- Graceful degradation.

**Senior-level point:** One million registered users does not automatically mean one million concurrent users. Capacity planning must use actual workload assumptions.

## **19. How would you optimize an AI agent that makes too many LLM calls?**

**Interview answer:**

First, I would trace the execution and understand why it makes unnecessary calls.

Then I would consider:

1. Replace deterministic decisions with ordinary code.
2. Combine independent retrieval operations.
3. Cache stable tool results.
4. Reduce redundant context.
5. Set maximum iterations.
6. Use a smaller model for simple steps.
7. Improve tool descriptions and schemas.
8. Introduce a deterministic workflow for predictable tasks.

For example, instead of asking an agent to calculate the total price of an order, the backend should perform the calculation.

The LLM can interpret the request, but deterministic operations should remain deterministic.

## **20. Final system design interview: Build a production AI SaaS platform**

**Question:**

Design a multi-tenant AI SaaS platform that supports:

- Conversations.
- RAG.
- AI agents.
- Tool calling.
- Multiple LLM providers.
- Streaming.
- Usage-based billing.
- Background processing.

**Suggested architecture:**

**Web / Mobile Clients**

**API Gateway**

Auth · Tenant · Quotas · Rate limits

**Conversation Service**

Messages · History

**AI Orchestrator**

Prompt · Agent loop

**RAG Service**

Ingestion · Retrieval

**Tool Service**

Authorization · Execution

**LLM Gateway**

Model routing · Retry · Fallback · Usage tracking

Provider A

Provider B

Self-hosted

**Infrastructure**

PostgreSQL

Redis

Vector DB

Message Queue

Cross-cutting: OpenTelemetry · Evaluation · Security · Billing · Audit

**My key architectural decisions:**

| Concern              | Decision                               |
| -------------------- | -------------------------------------- |
| Multi-tenancy        | Server-controlled tenant context       |
| Conversations        | PostgreSQL persistence                 |
| Cache                | Redis with tenant-aware keys           |
| RAG                  | Vector retrieval with ACL filters      |
| Agents               | Bounded execution loop                 |
| Tool security        | Backend authorization                  |
| Streaming            | SSE                                    |
| Long-running jobs    | Queue and workers                      |
| Provider abstraction | LLM gateway                            |
| Cost tracking        | Token usage and per-tenant billing     |
| Reliability          | Timeouts, retries and circuit breakers |
| Quality              | Offline and online evaluation          |
| Deployment           | Canary rollout and rollback            |

The most important design decision is to keep business logic independent of the LLM provider and enforce all critical rules in deterministic backend services.

## **Phase 10 — Completion checklist**

**Your Phase 10 progress**

# **0/19**

Production AI architecture

Horizontal scaling

LLM provider rate limits

Go concurrency control

Latency optimization

Time to First Token

Streaming with SSE

LLM cost calculation

Semantic caching

Provider fallback and retries

Circuit breakers

Async AI jobs and workers

Backpressure

AI observability

Graceful degradation

Safe AI deployment and versioning

Capacity planning for one million users

Agent cost and latency optimization

Design a production AI SaaS platform

## **What's next after the 10 phases?**

You've now covered the core AI engineering interview roadmap. But knowing the concepts is not the same as being able to build and demonstrate a production AI system.

For your FDE transition, I recommend turning the knowledge into a portfolio project that demonstrates the full lifecycle:

1. Understand a customer's business problem.
2. Build a working AI solution.
3. Integrate it with existing APIs and databases.
4. Deploy it.
5. Evaluate quality.
6. Monitor performance and cost.
7. Explain the tradeoffs to technical and nontechnical stakeholders.

A particularly strong project would be an AI assistant for a B2B marketplace, built using Go, Python, React, RAG, agents and real business workflows.

**The next major step should be a hands-on FDE project roadmap, followed by FDE-specific interview preparation and CV positioning.**