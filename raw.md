# **Phase 7 — Advanced AI Application Architecture**



Phase 7

Senior Backend + GenAI + FDE



**Goal:** Learn how to design complete, production-grade AI applications using your existing backend engineering skills: Go, microservices, distributed systems, databases, queues, caching, observability and API design.

So far, we have covered the building blocks:

- LLM APIs.
- Prompt engineering.
- Embeddings.
- Vector databases.
- RAG.
- AI agents.
- Tool calling.

Now we need to understand how these components fit into a real production architecture.

## **1. How would you integrate GenAI into an existing microservices architecture?**

**Interview question:** Suppose you have an existing e-commerce application built using Go microservices. How would you introduce GenAI?

**Interview answer:**

I would avoid putting AI logic directly into every business service.

Instead, I would introduce an AI application layer responsible for coordinating LLM interactions and integrating with existing domain services.

For example:

**Frontend**

Web / Mobile application

**API Gateway**

Authentication, authorization, rate limiting

**AI Application Service (Go)**

Prompt management, orchestration, RAG, tool calling, model routing

**LLM Provider**

Model inference

**Vector Database**

Knowledge retrieval

**Order Service**

**Product Service**

**PostgreSQL / Redis / Message Queue**

Persistence, caching and asynchronous jobs

### **Why introduce an AI application layer?**

It gives us:

- Separation of AI concerns from business logic.
- Centralized provider integration.
- Centralized prompt management.
- Reusable RAG and agent orchestration.
- Model selection and fallback.
- AI-specific monitoring.
- Independent scaling.

**Senior follow-up: Should AI be a separate microservice?**

Not necessarily.

I would start with a well-separated module inside an existing backend if the application is small.

I would extract it into a service when there are clear requirements for independent scaling, deployment, ownership, security boundaries or reuse across multiple applications.

Avoid microservices just for the sake of using microservices.

## **2. What is an LLM Gateway?**

**Interview question:** What is an LLM Gateway, and why would we need one?

**Interview answer:**

An LLM Gateway is an intermediary layer between applications and one or more LLM providers.

Instead of every application integrating directly with OpenAI, Anthropic or other providers, they communicate with a centralized gateway.

The gateway can provide:

- Provider abstraction.
- Model routing.
- Authentication and API key management.
- Rate limiting.
- Usage tracking.
- Cost tracking.
- Logging and observability.
- Retry policies.
- Provider fallback.
- Caching, where appropriate.

**Multiple applications**

Chatbot, support assistant, AI search

**LLM Gateway**

Routing, security, quotas, observability

**Provider A**

**Provider B**

**Self-hosted**

### **Senior follow-up: Is an LLM Gateway the same as an API Gateway?**

No.

| API Gateway                     | LLM Gateway                             |
| ------------------------------- | --------------------------------------- |
| Routes application API requests | Routes model inference requests         |
| User authentication             | Provider and model access management    |
| HTTP rate limiting              | Token and model-specific quotas         |
| API observability               | Token usage, model latency and AI costs |
| Routes backend services         | Routes LLM providers/models             |

They can be implemented in the same infrastructure, but their responsibilities are different.

## **3. How do you implement model routing?**

**Interview question:** Suppose we have multiple LLM models. How do you decide which model should handle each request?

**Interview answer:**

I would implement a model-routing strategy based on task complexity, required capabilities, latency, cost and quality.

For example:

| Task                  | Model selection strategy                 |
| --------------------- | ---------------------------------------- |
| Simple classification | Small, fast model                        |
| FAQ response          | Cost-efficient model                     |
| Complex reasoning     | More capable model                       |
| Embedding generation  | Dedicated embedding model                |
| Multimodal analysis   | Model supporting the required modalities |

Example:

```plaintext
Incoming request
      |
      v
Classify task and requirements
      |
      +------> Simple task
      |            |
      |            v
      |        Small model
      |
      +------> Complex task
      |            |
      |            v
      |        Advanced model
      |
      +------> Embedding task
                   |
                   v
              Embedding model
```

### **Senior follow-up: Would you let the LLM choose its own model?**

I wouldn't rely exclusively on the LLM for model selection.

I would have backend routing policies based on:

- Task type.
- Tenant configuration.
- Model capabilities.
- Cost limits.
- Latency requirements.
- Availability.
- Evaluation results.

The LLM may help classify ambiguous tasks, but final routing should remain subject to application policies.

## **4. What is model fallback?**

**Interview question:** What happens if your primary LLM provider becomes unavailable?

**Interview answer:**

I would implement a fallback strategy that allows the application to use another suitable provider or model when the primary provider fails.

Example:

```plaintext
Request
   |
   v
Primary model
   |
   +---- Success ---> Return result
   |
   +---- Failure
            |
            v
       Classify error
            |
            v
       Is fallback safe?
            |
            +---- Yes ---> Secondary model
            |
            +---- No ----> Return controlled error
```

However, not every error should trigger fallback.

| Error                     | Possible action                         |
| ------------------------- | --------------------------------------- |
| Provider unavailable      | Fallback                                |
| Temporary network failure | Bounded retry                           |
| Rate limit                | Backoff or another provider             |
| Invalid request           | Return error                            |
| Authentication failure    | Alert and investigate                   |
| Context too large         | Reduce context or select suitable model |

**Senior follow-up: What challenges arise when switching providers?**

Different providers may have different:

- Model capabilities.
- Tokenization.
- Context limits.
- Tool-calling formats.
- Structured output support.
- Safety behavior.
- Latency.
- Output quality.

Therefore, I would maintain provider adapters and run evaluation tests to ensure the fallback model is suitable.

A fallback model is not automatically equivalent to the primary model.

## **5. What is semantic caching?**

**Interview question:** What is semantic caching, and how is it different from traditional caching?

**Interview answer:**

Traditional caching usually relies on an exact cache key.

For example:

```plaintext
"How do I reset my password?"
```

Semantic caching attempts to identify different queries with similar meanings and reuse a previously generated response when it is safe to do so.

Example:

```plaintext
Query A:
"How can I reset my password?"

Query B:
"I forgot my password. How do I change it?"
```

The wording is different, but the intent is similar.

A semantic cache can:

1. Generate an embedding for the incoming query.
2. Search previously cached query embeddings.
3. Check whether a sufficiently similar cached query exists.
4. Validate that the cached result is still valid for the current context.
5. Return the cached answer or execute a new LLM request.

### **Traditional vs semantic caching**

| Traditional cache                | Semantic cache                          |
| -------------------------------- | --------------------------------------- |
| Exact key matching               | Similarity-based matching               |
| Predictable matching             | Approximate matching                    |
| Often Redis                      | Often Redis + vector index or vector DB |
| Easier invalidation              | More complex invalidation               |
| Good for deterministic responses | Useful for repeated semantic queries    |

### **Senior follow-up: What is the danger of semantic caching?**

Two queries can be semantically similar but require different answers.

For example:

```plaintext
"What is the refund policy for product A?"

"What is the refund policy for product B?"
```

A shared cached response could be incorrect if the products have different policies.

I would include tenant, user authorization scope, knowledge-base version, model version, prompt version and relevant business context in the cache design.

For dynamic data such as balances, prices, inventory and order statuses, I would generally prefer authoritative data retrieval over caching generated answers.

## **6. How would you implement AI caching?**

**Interview question:** What would you cache in an AI application?

**Interview answer:**

I would distinguish between several cacheable components.

| Data                | Cache strategy                                   |
| ------------------- | ------------------------------------------------ |
| Embeddings          | Content hash + embedding model version           |
| Retrieved documents | Query and authorization scope                    |
| LLM responses       | Prompt, model, context and relevant version keys |
| Conversation state  | Redis or durable database                        |
| Model metadata      | Local or distributed cache                       |

Example:

```plaintext
User question
      |
      v
Generate cache key
      |
      v
Check cache
      |
      +---- Hit ---> Return validated cached result
      |
      +---- Miss
               |
               v
          Execute RAG/LLM
               |
               v
          Store result
               |
               v
          Return answer
```

**Senior follow-up: How do you invalidate AI cache entries?**

I would use a combination of:

- TTL.
- Document versioning.
- Content hashes.
- Model versioning.
- Prompt versioning.
- Explicit invalidation on relevant data updates.
- Tenant-aware cache keys.

The cache key must represent the inputs that can materially change the answer.

## **7. How do you design conversational AI architecture?**

**Interview question:** How would you design a chatbot that maintains conversations across multiple sessions?

**Interview answer:**

I would separate conversation persistence from LLM inference.

The application owns conversation history and decides which messages should be included in each model request.

A possible schema:

### **conversations**

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    user_id BIGINT NOT NULL,
    title TEXT,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);
```

### **messages**

```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY,
    conversation_id UUID NOT NULL,
    role VARCHAR(30) NOT NULL,
    content TEXT,
    token_count INT,
    created_at TIMESTAMPTZ NOT NULL
);
```

### **Request lifecycle**

```plaintext
User message
     |
     v
Authenticate user
     |
     v
Validate conversation ownership
     |
     v
Load relevant history
     |
     v
Build model context
     |
     v
Call LLM
     |
     v
Persist assistant response
     |
     v
Return response
```

### **Senior follow-up: What happens when a conversation becomes very long?**

I would not send the entire conversation history on every request.

Instead:

- Keep recent messages.
- Summarize older conversations.
- Retrieve relevant historical messages when necessary.
- Enforce a token budget.
- Preserve important task state separately from chat history.

The summary should be treated as potentially lossy and should not replace authoritative business records.

## **8. How do you handle concurrent messages in the same conversation?**

**Interview question:** What happens if a user sends two messages at nearly the same time?

**Interview answer:**

Concurrent messages can create ordering and state consistency problems.

For example:

```plaintext
Message A: "Find my latest order"

Message B: "Cancel it"
```

If B is processed before A finishes, the second request may not have the correct context.

I would introduce conversation-level ordering or optimistic concurrency control.

Possible approaches:

1. Conversation sequence numbers.
2. Per-conversation queue.
3. Database locking where appropriate.
4. Version numbers.
5. Idempotency keys.
6. Explicit execution state.

Example schema extension:

```sql
ALTER TABLE conversations
ADD COLUMN version BIGINT NOT NULL DEFAULT 0;
```

A message update can use optimistic locking:

```sql
UPDATE conversations
SET version = version + 1
WHERE id = $1
  AND version = $2;
```

If no row is updated, the application knows that another operation changed the conversation state.

**Senior follow-up: Would you serialize every conversation?**

Not necessarily. I would serialize operations that depend on shared conversation state, but allow independent conversations to execute concurrently.

## **9. How do you implement streaming responses?**

**Interview question:** How would you stream LLM responses to a frontend?

**Interview answer:**

I would typically use Server-Sent Events (SSE) for one-way streaming from the backend to the frontend.

The flow:

```plaintext
Frontend
   |
   | HTTP request
   v
Go API
   |
   v
LLM provider streaming API
   |
   | Response chunks
   v
Go API
   |
   | SSE events
   v
Frontend renders progressively
```

Example with Gin:

```go
func StreamHandler(c *gin.Context) {
    ctx := c.Request.Context()

    c.Header("Content-Type", "text/event-stream")
    c.Header("Cache-Control", "no-cache")
    c.Header("Connection", "keep-alive")
    c.Header("X-Accel-Buffering", "no")

    stream, err := llm.Stream(ctx, request)
    if err != nil {
        return
    }
    defer stream.Close()

    for {
        chunk, err := stream.Recv()

        if errors.Is(err, io.EOF) {
            break
        }

        if err != nil {
            return
        }

        payload, err := json.Marshal(chunk)
        if err != nil {
            return
        }

        if _, err := fmt.Fprintf(
            c.Writer,
            "data: %s\n\n",
            payload,
        ); err != nil {
            return
        }

        c.Writer.Flush()
    }
}
```

This is simplified; production code should also handle cancellation, stream errors, heartbeat events, provider-specific completion events and client disconnects.

### **Senior follow-up: What problems can occur with streaming?**

- Client disconnects.
- Proxy buffering.
- Backpressure.
- Network interruptions.
- Partial output.
- Provider timeouts.
- Duplicate chunks during reconnect.
- Tool-call events mixed with text output.

I would monitor stream duration, time to first token, completion rate and disconnect rate.

## **10. What is Time to First Token (TTFT)?**

**Interview question:** What is TTFT, and why does it matter?

**Interview answer:**

Time to First Token measures the time between submitting a request and receiving the first generated token.

It is an important user-experience metric for streaming AI applications.

For example:

```plaintext
Request sent:       0 ms
First token:      800 ms
Generation done: 3500 ms
```

TTFT is 800 ms.

I would optimize TTFT by looking at:

- Network latency.
- Provider queue time.
- Model selection.
- Prompt size.
- Retrieval latency.
- Tool execution before generation.
- Provider infrastructure.

TTFT and total response latency are different metrics. A response can start quickly but still take a long time to finish.

## **11. What is a Human-in-the-Loop architecture?**

**Interview question:** What is Human-in-the-Loop in AI systems?

**Interview answer:**

Human-in-the-Loop (HITL) means involving a human in decisions or actions that require approval, review or judgment.

This is particularly important for high-impact or irreversible actions.

Examples:

- Processing a refund.
- Cancelling a large order.
- Sending an important customer communication.
- Approving a financial transaction.
- Modifying production data.

Example architecture:

```plaintext
Agent requests action
       |
       v
Backend validates action
       |
       v
Requires approval?
       |
       +---- No ---> Execute
       |
       +---- Yes
                |
                v
          Persist pending action
                |
                v
          Request human approval
                |
                v
          Verify approval
                |
                v
          Execute action
```

### **Senior follow-up: What must we persist?**

I would persist:

- Agent execution ID.
- Requested action.
- Validated parameters.
- Requesting user.
- Approval status.
- Approver identity.
- Approval timestamp.
- Expiration time.
- Idempotency key.
- Execution result.

I would also revalidate authorization and business conditions when the action is finally executed. Approval should not bypass current security rules.

## **12. What is an AI job queue?**

**Interview question:** How would you handle long-running AI tasks?

**Interview answer:**

I would use asynchronous processing when tasks take too long for a normal HTTP request or require retries and durable execution.

Examples:

- Processing thousands of documents.
- Generating large reports.
- Summarizing large collections.
- Indexing an entire product catalog.
- Running complex agent workflows.

A possible architecture:

**API Service**

Accepts request and creates job

**Job Queue**

Redis / Kafka / RabbitMQ

**AI Workers**

Process RAG, LLM and agent tasks

**Persistence**

Job status, output, errors and usage

### **Example job states**

```plaintext
PENDING
   |
   v
PROCESSING
   |
   +----> COMPLETED
   |
   +----> FAILED
   |
   +----> RETRYING
   |
   +----> CANCELLED
```

I would implement:

- Durable job records.
- Idempotent processing.
- Retry policies.
- Dead-letter handling.
- Worker concurrency limits.
- Provider rate limits.
- Cancellation where supported.
- Progress reporting.
- Usage and cost tracking.

**Senior follow-up: How do you prevent workers from overwhelming an LLM provider?**

I would use a combination of global and per-tenant concurrency limits, request/token rate limits, bounded queues, backpressure and retry with jitter.

## **13. How do you implement multi-tenancy in AI applications?**

**Interview question:** How would you build a multi-tenant AI SaaS application?

**Interview answer:**

I would make tenant identity part of the application security and data-isolation model.

Every operation should be scoped to the authenticated tenant.

For example:

```plaintext
Tenant A
  |
  +-- Conversations
  +-- Documents
  +-- Embeddings
  +-- Usage
  +-- API quotas
  +-- Prompts/configuration

Tenant B
  |
  +-- Conversations
  +-- Documents
  +-- Embeddings
  +-- Usage
  +-- API quotas
  +-- Prompts/configuration
```

I would enforce isolation across:

- PostgreSQL queries.
- Vector retrieval.
- Conversation history.
- Redis cache keys.
- Job queues.
- Object storage.
- Logs and audit records.
- Usage and billing.

### **Senior follow-up: How would you handle tenant-specific models?**

I would store tenant-level model policies and configurations.

For example:

```json
{
  "tenant_id": "tenant-123",
  "model_policy": {
    "provider": "provider-a",
    "model": "model-x",
    "max_tokens": 2000,
    "daily_budget": 50
  }
}
```

The backend should validate the policy against approved models and account-level limits rather than allowing arbitrary user-supplied provider configurations.

## **14. What is AI observability?**

**Interview question:** How do you monitor an AI-powered backend?

**Interview answer:**

Traditional backend observability is not enough because AI systems introduce additional sources of latency, cost and quality variation.

I would monitor four dimensions.

| Category    | Metrics                                                  |
| ----------- | -------------------------------------------------------- |
| Performance | Latency, TTFT, throughput, error rate                    |
| Cost        | Input tokens, output tokens, cost per request            |
| Quality     | Retrieval relevance, answer correctness, task completion |
| Reliability | Provider failures, tool failures, retries, timeouts      |

I would use distributed tracing to connect:

```plaintext
HTTP Request
    |
    +-- Authentication
    |
    +-- Embedding generation
    |
    +-- Vector retrieval
    |
    +-- Reranking
    |
    +-- LLM request
    |
    +-- Tool execution
    |
    +-- Final response
```

Each step should have timing and status information.

### **Senior follow-up: What should you avoid logging?**

I would avoid indiscriminately logging:

- API keys.
- Passwords.
- Authentication tokens.
- Sensitive personal data.
- Private documents.
- Full prompts containing confidential information.

I would use redaction, access controls, retention policies and carefully selected tracing attributes.

## **15. How do you design for graceful degradation?**

**Interview question:** What happens when the LLM provider is unavailable? Should the whole application become unavailable?

**Interview answer:**

No. I would design the AI capability so that its failure does not unnecessarily break core business operations.

For example:

```plaintext
E-commerce application
       |
       +---- Product service: available
       |
       +---- Order service: available
       |
       +---- Payment service: available
       |
       +---- AI assistant: unavailable
```

Possible fallback strategies:

- Return a controlled error.
- Use a secondary provider when appropriate.
- Fall back to conventional keyword search.
- Offer non-AI functionality.
- Queue eligible asynchronous work.
- Display cached information only if its freshness and authorization requirements are satisfied.

I would also use:

- Circuit breakers.
- Bounded retries.
- Timeouts.
- Bulkheads.
- Concurrency limits.
- Provider health monitoring.

The goal is to isolate AI failures from the rest of the system.

## **16. How do you handle AI versioning?**

**Interview question:** What should be versioned in a production AI application?

**Interview answer:**

I would version more than the model name.

A generated response can change because of several different components.

I would track:

| Component   | What to track                          |
| ----------- | -------------------------------------- |
| Model       | Provider and model identifier/version  |
| Prompt      | Prompt template version                |
| Embedding   | Model and configuration version        |
| RAG         | Chunking and retrieval configuration   |
| Index       | Index and knowledge-base version       |
| Tools       | Tool schema and implementation version |
| Application | Application release                    |
| Evaluation  | Dataset and evaluation version         |

This allows us to reproduce issues, compare experiments, investigate regressions and roll back changes.

For embedding migrations, I would maintain compatible indexes for each embedding version rather than mixing incompatible vector spaces.

# **Phase 7 — Architecture interview exercise**

Let's put these concepts together.

**Scenario:** You are building an AI assistant for a B2B marketplace connecting suppliers and supermarkets.

A supermarket owner asks:

> Find the cheapest available supplier for 100 boxes of bottled water, compare delivery estimates, and prepare an order.

Your architecture needs:

1. Natural-language understanding.
2. Product search.
3. Supplier retrieval.
4. Inventory validation.
5. Price comparison.
6. Delivery estimation.
7. Order preparation.
8. Human confirmation before submitting the order.

A reasonable architecture:

Invalid or unsupported diagram

```
flowchart TD
    A["Supermarket user"] --> B["Go API Gateway"]
    B --> C["AI Orchestrator"]
    C --> D["LLM"]
    C --> E["Product Search"]
    C --> F["Supplier Service"]
    C --> G["Inventory Service"]
    C --> H["Delivery Service"]
    C --> I["Pricing Service"]
    E --> J["Compare results"]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K["Prepare order"]
    K --> L["User confirmation"]
    L --> M["Order Service"]
```

### **What should be AI-driven?**

- Understand the user's natural-language request.
- Interpret ambiguous product descriptions.
- Decide which information needs to be retrieved.
- Explain supplier comparisons.
- Ask for missing information.

### **What should remain deterministic?**

- Product availability.
- Price calculations.
- Commission calculations.
- Supplier eligibility.
- Delivery estimates from authoritative services.
- Order creation.
- Payment and transaction handling.
- User and tenant authorization.

**Senior insight:** Use AI to make business systems easier to interact with, not to replace the systems that enforce business truth.

# **Phase 7 — Completion checklist**

**Phase 7 progress**

### **0/17**

GenAI integration into microservices

LLM Gateway

Model routing

Provider fallback

Semantic caching

AI caching and invalidation

Conversational architecture

Concurrent conversation handling

SSE streaming

Time to First Token

Human-in-the-Loop

AI job queues and workers

Multi-tenant AI SaaS

AI observability

Graceful degradation

AI versioning and reproducibility

End-to-end AI system design

## **Overall roadmap progress**

| Phase | Topic                          | Status    |
| ----- | ------------------------------ | --------- |
| 1     | GenAI fundamentals             | Covered   |
| 2     | LLM APIs & integration         | Covered   |
| 3     | Prompt engineering             | Covered   |
| 4     | Embeddings & vector databases  | Covered   |
| 5     | RAG                            | Covered   |
| 6     | AI agents & tool calling       | Covered   |
| 7     | Advanced AI architecture       | Covered   |
| 8     | AI security                    | Next      |
| 9     | AI evaluation & quality        | Remaining |
| 10    | Production, performance & cost | Remaining |

**Next: Phase 8 — AI Security.**

We'll cover prompt injection, indirect prompt injection, data leakage, insecure tool execution, RAG poisoning, tenant isolation, SSRF, excessive agency, output validation and OWASP LLM application security risks.

Say **Next** to continue.