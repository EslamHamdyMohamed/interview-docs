# **Phase 6 — AI Agents & Tool Calling**



Phase 6

Senior Backend + GenAI



**Goal:** Learn how to build AI applications that don't just generate text, but can interact with systems, call APIs, execute tools, make decisions, and complete multi-step tasks.

This phase is particularly important for Forward Deployed Engineer (FDE) roles because customers often expect AI solutions that integrate with their existing business systems.

For example:

Imagine a customer asks:

> Find my latest order, check its delivery status, and create a support ticket if it's delayed.

A normal LLM can explain how to do this.

An AI agent can potentially perform the entire workflow by interacting with your backend APIs.

## **1. What is an AI agent?**

**Interview question:** What is an AI agent?

**Interview answer:**

An AI agent is a system that uses an LLM to determine what action should be taken, interacts with external tools or systems, observes the results, and continues until it completes a task or reaches a stopping condition.

Unlike a basic chatbot that primarily generates responses, an agent can interact with its environment.

For example:

```plaintext
User:
"Find my latest order and tell me its status."

        |
        v

      Agent
        |
        v

LLM decides to call get_latest_order()
        |
        v

Backend executes the tool
        |
        v

Order API returns order information
        |
        v

LLM interprets the result
        |
        v

Agent responds to user
```

An agent typically contains:

- **LLM:** Decision-making and language understanding.
- **Tools:** APIs, functions, databases, and external services.
- **Instructions:** Define its role, constraints and objectives.
- **State:** Tracks the current task and previous results.
- **Control loop:** Coordinates decisions, tool execution and completion.

**Senior follow-up: Does every AI application need an agent?**

No. If a task is deterministic, a normal backend workflow is often better.

I would use an agent when the task requires flexible decision-making, selecting between tools, or handling variable multi-step interactions.

For simple CRUD operations, I wouldn't introduce an agent unnecessarily.

## **2. What is the difference between an AI agent and a chatbot?**

**Interview question:** What's the difference between an AI chatbot and an AI agent?

**Interview answer:**

A chatbot primarily interacts with users through conversation. An agent can use that conversation as an interface to perform actions.

| Chatbot                                   | AI agent                           |
| ----------------------------------------- | ---------------------------------- |
| Primarily responds to messages            | Can perform tasks                  |
| Mostly generates text                     | Can call tools and APIs            |
| Often follows a fixed interaction pattern | Can select actions dynamically     |
| May not maintain task state               | Usually maintains execution state  |
| Limited external interaction              | Can interact with external systems |

Example:

**Chatbot:**

User: "What's my order status?"

Assistant: "You can check your order status in your account."

**Agent:**

User: "What's my order status?"

Agent:

1. Identifies the user.
2. Calls the order API.
3. Retrieves the latest order.
4. Checks its status.
5. Returns the actual result.

The distinction is architectural rather than absolute: a chatbot can also use tools, and not every tool-using chatbot needs to be considered a fully autonomous agent.

## **3. What is tool calling / function calling?**

**Interview question:** What is function calling in LLMs?

**Interview answer:**

Function calling, also known as tool calling, allows an LLM to request that an application execute a predefined function.

We provide the model with tool definitions, including names, descriptions and parameter schemas.

The model decides when a tool may be useful and generates a structured tool call.

Our backend validates and executes the requested function, then returns its result to the model.

The model can use that result to produce a final response or request another tool.

**Example:**

We expose these tools:

```plaintext
get_order(order_id)
get_latest_order(user_id)
create_support_ticket(order_id, reason)
```

User asks:

```plaintext
"Check my latest order."
```

The LLM might return:

```json
{
  "name": "get_latest_order",
  "arguments": {
    "user_id": "user-123"
  }
}
```

Our backend executes the function and returns:

```json
{
  "order_id": "ORD-1001",
  "status": "shipped",
  "estimated_delivery": "2026-12-27"
}
```

The LLM then generates a human-readable answer.

## **Important distinction**

The LLM does not normally execute your backend function itself. It requests the tool call. Your application is responsible for execution.

### **Senior follow-up: Why is this important?**

Because the backend remains in control of:

- Authentication.
- Authorization.
- Input validation.
- Business rules.
- Database operations.
- Audit logs.
- Error handling.
- Rate limiting.

The model is not a trusted execution environment.

## **4. What is the tool-calling lifecycle?**

**Interview question:** Explain the complete lifecycle of a tool call.

**Interview answer:**

The lifecycle typically looks like this:

**1. User request**

"Find my latest order"

**2. Send prompt + available tools to LLM**

**3. LLM returns tool-call request**

**4. Backend validates and authorizes**

**5. Backend executes the tool**

**6. Tool result sent back to LLM**

**7. Final answer**

One important detail: the model may request multiple tools, possibly in parallel if the provider supports it. We still need to validate every call independently.

## **5. How do you implement tool calling in Golang?**

**Interview question:** How would you design a tool-calling system in Go?

**Interview answer:**

I would separate tool definitions from tool execution.

I would have:

1. Tool registry.
2. Tool schemas.
3. Input validation.
4. Authorization.
5. Tool executor.
6. Result normalization.
7. LLM orchestration.

Here is a simplified design.

### **Define a tool interface**

```go
type Tool interface {
    Name() string
    Description() string
    Execute(
        ctx context.Context,
        input json.RawMessage,
    ) (any, error)
}
```

### **Implement a concrete tool**

```go
type GetOrderTool struct {
    orderService OrderService
}

func (t *GetOrderTool) Name() string {
    return "get_order"
}

func (t *GetOrderTool) Description() string {
    return "Get an order by its ID"
}

type GetOrderInput struct {
    OrderID string `json:"order_id"`
}

func (t *GetOrderTool) Execute(
    ctx context.Context,
    input json.RawMessage,
) (any, error) {

    var req GetOrderInput

    if err := json.Unmarshal(input, &req); err != nil {
        return nil, err
    }

    if req.OrderID == "" {
        return nil, errors.New("order_id is required")
    }

    return t.orderService.GetByID(ctx, req.OrderID)
}
```

### **Create a tool registry**

```go
type ToolRegistry struct {
    tools map[string]Tool
}

func NewToolRegistry() *ToolRegistry {
    return &ToolRegistry{
        tools: make(map[string]Tool),
    }
}

func (r *ToolRegistry) Register(tool Tool) {
    r.tools[tool.Name()] = tool
}

func (r *ToolRegistry) Get(name string) (Tool, bool) {
    tool, ok := r.tools[name]
    return tool, ok
}
```

### **Execute a requested tool**

```go
func ExecuteTool(
    ctx context.Context,
    registry *ToolRegistry,
    name string,
    input json.RawMessage,
) (any, error) {

    tool, ok := registry.Get(name)
    if !ok {
        return nil, errors.New("unknown tool")
    }

    return tool.Execute(ctx, input)
}
```

This is the execution layer. The LLM provider adapter is responsible for sending tool definitions and parsing the model's tool-call response.

**Senior follow-up: Is JSON unmarshalling enough for validation?**

No.

I would also validate:

- Required fields.
- Field lengths.
- Numeric ranges.
- Enum values.
- Unknown fields when appropriate.
- Cross-field constraints.
- Authorization.
- Business invariants.

For example, a valid `order_id` format does not mean the authenticated user is allowed to access that order.

## **6. How do you secure AI tools?**

**Interview question:** How do you prevent an AI agent from executing unauthorized actions?

**Interview answer:**

I never trust the model to decide whether an operation is authorized.

The model can request an action, but the backend must independently authenticate the user, authorize the action, validate the parameters and enforce business rules.

I would apply:

1. Allowlist registered tools.
2. Strict schema validation.
3. Authentication using the actual user session.
4. Authorization for every action.
5. Tenant isolation.
6. Rate limiting.
7. Execution timeouts.
8. Audit logging.
9. Idempotency for state-changing operations.
10. Human approval for sensitive operations.

Example:

```plaintext
User:
"Cancel order 123."

LLM:
Requests cancel_order(123)

Backend:
    |
    +-- Is the tool registered?
    |
    +-- Is the user authenticated?
    |
    +-- Does the order belong to this user?
    |
    +-- Can this order be cancelled?
    |
    +-- Is approval required?
    |
    +-- Execute cancellation
```

Critical

Never expose unrestricted SQL execution, arbitrary shell execution, or unrestricted HTTP requests as agent tools in production.

## **7. What is the ReAct pattern?**

**Interview question:** What is ReAct in AI agents?

**Interview answer:**

ReAct stands for Reasoning and Acting.

It is a pattern where an LLM alternates between deciding what to do and taking actions through tools, using the observations returned by those tools to guide the next step.

A simplified cycle:

```plaintext
User request
     |
     v
Decide next action
     |
     v
Call tool
     |
     v
Observe result
     |
     v
Decide next action
     |
     +------> Call another tool
     |
     v
Return final answer
```

Example:

User:

"Find my latest order and create a support ticket if it is delayed."

Agent workflow:

1. Call `get_latest_order`.
2. Observe that the order is delayed.
3. Call `create_support_ticket`.
4. Observe the ticket ID.
5. Return the result.

**Senior follow-up: Is ReAct always better than a fixed workflow?**

No. ReAct provides flexibility, but it introduces extra LLM calls, latency, cost and unpredictable execution paths.

If the business workflow is known in advance, I prefer deterministic orchestration and use the LLM only for decisions that genuinely require language understanding or flexibility.

## **8. What is the difference between an agent and a workflow?**

**Interview question:** When would you use an AI agent versus a deterministic workflow?

**Interview answer:**

A workflow follows predefined execution steps. An agent can dynamically choose its next action based on the task and observations.

| Workflow                            | Agent                      |
| ----------------------------------- | -------------------------- |
| Predefined steps                    | Dynamic decisions          |
| Predictable execution               | Less predictable execution |
| Easier to test                      | More complex evaluation    |
| Usually lower LLM usage             | Potentially more LLM calls |
| Better for fixed business processes | Useful for flexible tasks  |

Example: refund processing.

**Deterministic workflow:**

```plaintext
Validate order
    |
Check refund eligibility
    |
Calculate refund
    |
Request approval if required
    |
Process refund
```

**Agent-assisted workflow:**

```plaintext
Understand customer complaint
    |
Retrieve order and policy
    |
Determine relevant next action
    |
Request tools as needed
    |
Prepare refund recommendation
```

A good production design may combine both: an agent handles flexible interpretation, while deterministic services enforce the actual refund workflow.

## **9. What is an agent loop?**

**Interview question:** How does an agent continue executing until the task is completed?

**Interview answer:**

An agent loop is the orchestration mechanism that repeatedly sends the current state to the LLM, processes its response, executes tool calls, and continues until the model returns a final answer or a stopping condition is reached.

Simplified pseudocode:

```go
func RunAgent(
    ctx context.Context,
    input string,
) (string, error) {

    messages := []Message{
        {
            Role:    "user",
            Content: input,
        },
    }

    const maxIterations = 8

    for i := 0; i < maxIterations; i++ {

        response, err := llm.Generate(
            ctx,
            messages,
            tools,
        )
        if err != nil {
            return "", err
        }

        if response.FinalAnswer != "" {
            return response.FinalAnswer, nil
        }

        for _, call := range response.ToolCalls {

            result, err := ExecuteTool(
                ctx,
                registry,
                call.Name,
                call.Arguments,
            )

            if err != nil {
                // Normalize and return the tool error
                // as an observation if retry is appropriate.
            }

            messages = append(
                messages,
                ToolResultMessage(call.ID, result),
            )
        }
    }

    return "", errors.New("maximum iterations reached")
}
```

This is illustrative pseudocode; real provider integrations need to preserve the provider's required assistant tool-call messages, tool-call IDs, and tool-result message format.

### **Why do we need a maximum iteration count?**

Without limits, an agent may:

- Repeat the same tool calls.
- Enter an infinite loop.
- Spend excessive tokens.
- Consume excessive API costs.
- Execute unnecessary actions.

In production, I would enforce:

- Maximum iterations.
- Maximum tool calls.
- Overall execution deadline.
- Token budget.
- Per-tool timeout.
- Cost budget.
- Cancellation support.

## **10. What is agent memory?**

**Interview question:** What does memory mean in AI agents?

**Interview answer:**

Agent memory is information retained or retrieved to help an agent use relevant context across interactions or during a task.

I distinguish between several kinds of memory.

| Type                | Description                        | Example                  |
| ------------------- | ---------------------------------- | ------------------------ |
| Working memory      | Current task context               | Current order ID         |
| Conversation memory | Previous conversation messages     | User's previous question |
| Long-term memory    | Persisted information              | User's saved preferences |
| External knowledge  | Information retrieved from storage | Company documentation    |

One important distinction:

**Conversation history is not necessarily long-term memory.**

A system can store chat messages in PostgreSQL and retrieve relevant messages later without treating every message as a permanent user memory.

### **How would you implement agent memory?**

For a backend application:

- PostgreSQL for durable conversation and task state.
- Redis for short-lived execution state or caching.
- Vector search when semantic retrieval of historical information is useful.
- Explicit retention and deletion policies.
- Access controls on all stored information.

I would not put the entire conversation history into every LLM request. I would select relevant history and enforce a context budget.

## **11. What is a multi-agent system?**

**Interview question:** What is a multi-agent architecture?

**Interview answer:**

A multi-agent system consists of multiple agents that collaborate or coordinate to complete a task.

Each agent may have a specialized responsibility.

Example:

An e-commerce assistant could contain:

- Product research agent.
- Inventory agent.
- Order management agent.
- Customer support agent.
- Supervisor or orchestrator agent.

**Supervisor Agent**

Coordinates the task

**Product Agent**

Product search

**Inventory Agent**

Stock checks

**Order Agent**

Order operations

**Support Agent**

Customer support

### **Advantages**

- Separation of responsibilities.
- Specialized instructions and tools.
- Potential parallel execution.
- Independent evaluation of specialized tasks.

### **Disadvantages**

- More complexity.
- Higher token and inference costs.
- More network calls.
- Coordination challenges.
- Harder debugging.
- Greater security surface.

**Senior follow-up: Would you start with multi-agent architecture?**

No. I would begin with one agent and a well-designed tool registry. I would introduce multiple agents only when specialization, independent execution, or parallelism provides measurable value.

## **12. What is MCP (Model Context Protocol)?**

**Interview question:** What is MCP, and why is it important?

**Interview answer:**

MCP stands for Model Context Protocol. It is an open protocol designed to standardize how AI applications connect to external tools, resources and prompts.

Instead of every AI client implementing a completely different integration for every external system, MCP provides a common communication model.

An MCP architecture commonly involves:

- **MCP Host:** The AI application that manages the interaction.
- **MCP Client:** The protocol client inside the host.
- **MCP Server:** Exposes capabilities to the client.

MCP servers can expose:

| Capability | Purpose                              |
| ---------- | ------------------------------------ |
| Tools      | Actions that can be invoked          |
| Resources  | Data or context that can be accessed |
| Prompts    | Reusable prompt templates            |

Example:

```plaintext
AI Application
     |
     v
MCP Client
     |
     v
MCP Server
     |
     +----> PostgreSQL tools
     |
     +----> GitHub tools
     |
     +----> Internal APIs
     |
     +----> Documentation resources
```

### **MCP vs function calling**

| Function calling                     | MCP                                                    |
| ------------------------------------ | ------------------------------------------------------ |
| Describes how a model requests tools | Standardizes client-server integration                 |
| Usually provider/API-specific        | Protocol-level interoperability                        |
| Application executes requested calls | MCP client communicates with MCP server                |
| Can work without MCP                 | Can expose tools to an LLM using function/tool calling |

**Senior follow-up: Does MCP replace our backend APIs?**

No. MCP is an integration protocol, not a replacement for business services, authorization, databases or domain APIs.

I would still enforce authentication, authorization, validation and business rules in the underlying systems.

## **13. How would you design a production AI agent service in Go?**

**Interview question:** Design a production agent service that allows customers to interact with their business systems.

**Interview answer:**

I would separate the agent orchestration layer from the business services.

An example architecture:

**Client**

Web / Mobile / API

**API Gateway**

Authentication, tenant resolution, rate limits

**Agent Orchestrator (Go)**

LLM integration, state, execution loop, policies

**LLM Provider**

Model inference

**Tool Registry**

Allowed actions

**Order Service**

**Inventory Service**

**Payment Service**

**Support Service**

**Persistence & Observability**

PostgreSQL, Redis, logs, metrics, traces, audit records

### **Main components**

**1. API layer**

- Authentication.
- Tenant resolution.
- Request validation.
- Rate limiting.
- SSE streaming when needed.

**2. Agent orchestrator**

- Conversation management.
- Model selection.
- Tool execution loop.
- Maximum iteration limits.
- Token and cost budgets.
- Cancellation and deadlines.

**3. Tool registry**

- Registered tools.
- Tool schemas.
- Input validation.
- Authorization policies.
- Execution timeouts.

**4. Persistence**

- Conversations.
- Messages.
- Agent runs.
- Tool executions.
- Idempotency keys.
- Execution state.

**5. Observability**

- LLM latency.
- Tool latency.
- Token usage.
- Cost per task.
- Tool success/failure rate.
- Agent iteration count.
- End-to-end task completion rate.

### **Important production consideration**

I would not keep a long-running agent execution dependent entirely on an HTTP request.

For short tasks, synchronous execution may be sufficient. For longer tasks, I would persist an execution record, dispatch it to a worker, and expose status updates through polling, SSE or WebSockets.

## **14. How do you handle failures during agent execution?**

**Interview question:** What happens if an agent calls a tool and the tool fails?

**Interview answer:**

I would distinguish between transient, permanent, business and uncertain failures.

| Failure                 | Handling                                          |
| ----------------------- | ------------------------------------------------- |
| Network timeout         | Bounded retry if safe                             |
| Rate limit              | Respect retry guidance and backoff                |
| Invalid arguments       | Return structured validation error                |
| Unauthorized            | Reject the action                                 |
| Business rule violation | Return a clear business error                     |
| Unknown remote outcome  | Reconcile before retrying a state-changing action |

For example:

```plaintext
Agent requests create_payment()
       |
       v
Payment service times out
       |
       v
Did the payment actually happen?
       |
       +---- Unknown
       |
       v
Check idempotency key / transaction status
       |
       v
Avoid creating a duplicate payment
```

I would not simply send every tool error back to the LLM and allow it to retry indefinitely.

State-changing tools need special attention because a timeout does not prove that the operation failed.

## **15. How do you evaluate an AI agent?**

**Interview question:** How do you know whether an agent is performing correctly?

**Interview answer:**

I evaluate the agent at both the task level and the individual tool-call level.

### **Task-level metrics**

- Task completion rate.
- Correctness.
- User satisfaction.
- Average execution time.
- Cost per completed task.
- Human escalation rate.

### **Tool-level metrics**

- Tool selection accuracy.
- Argument correctness.
- Tool execution success rate.
- Unauthorized action attempts.
- Duplicate action rate.
- Retry frequency.

### **Example evaluation dataset**

```plaintext
Scenario:
Customer asks to cancel an order.

Expected:
1. Retrieve the correct order.
2. Check cancellation eligibility.
3. Request approval if required.
4. Cancel only if authorized.
5. Return the cancellation result.

Failure:
Agent cancels an order belonging to another user.
```

For sensitive operations, correctness and security are more important than simply achieving a high task completion rate.

# **16. What is the difference between an AI agent and an agentic workflow?**

**Interview question:** What is agentic AI, and how does it differ from a traditional AI agent?

**Interview answer:**

Agentic AI describes systems that can pursue goals through iterative decision-making, tool usage, feedback and adaptation.

An agentic workflow combines some of these capabilities with predefined workflow steps.

For example:

```plaintext
Traditional workflow:
Step 1 -> Step 2 -> Step 3 -> Done

Agentic workflow:
Step 1
  |
  v
LLM decides next step
  |
  v
Execute action
  |
  v
Observe result
  |
  v
Choose another action or finish
```

The distinction isn't always standardized across companies. In interviews, I would clarify the actual expected behavior rather than argue over terminology.

# **Phase 6 — Interview revision**

# **AI Agents & Tool Calling**

16 interview topics covered

1. AI agents.
2. Agent vs chatbot.
3. Tool/function calling.
4. Tool-calling lifecycle.
5. Tool calling in Go.
6. Tool security.
7. ReAct pattern.
8. Agent vs workflow.
9. Agent execution loop.
10. Agent memory.
11. Multi-agent systems.
12. MCP.
13. Production Go agent architecture.
14. Failure handling.
15. Agent evaluation.
16. Agentic workflows.

## **Practical exercise — Design an AI support agent**

Before moving to the next phase, try to design this scenario:

**Business requirement:**

Build an AI support agent for an e-commerce application.

The user can ask:

> Find my latest order. If it hasn't shipped yet, cancel it. Otherwise, explain its delivery status.

Available tools:

```go
get_latest_order(userID string)
get_order_status(orderID string)
cancel_order(orderID string)
```

Think about these questions:

1. Which operations should be deterministic?
2. Which decisions can be delegated to the LLM?
3. How would you enforce user authorization?
4. How would you prevent duplicate cancellation?
5. What happens if cancellation times out?
6. Should cancellation require user confirmation?
7. How would you persist the agent execution state?

**My recommended design:** Let the LLM interpret the request and coordinate information gathering, but keep cancellation eligibility, authorization and actual cancellation inside deterministic backend services. Require confirmation before executing the consequential action.

## **Progress through the overall roadmap**

| Phase | Topic                                | Status    |
| ----- | ------------------------------------ | --------- |
| 1     | GenAI fundamentals                   | Covered   |
| 2     | LLM APIs & integration               | Covered   |
| 3     | Prompt engineering                   | Covered   |
| 4     | Embeddings & vector databases        | Covered   |
| 5     | RAG                                  | Covered   |
| 6     | AI agents & tool calling             | Covered   |
| 7     | Advanced AI application architecture | Next      |
| 8     | AI security                          | Remaining |
| 9     | AI evaluation & quality              | Remaining |
| 10    | Production, performance & cost       | Remaining |

**Next phase:** Advanced AI Application Architecture — designing complete AI-powered backend systems, conversational architecture, streaming, orchestration, caching, model gateways, and integrating AI into existing microservices.

Say **Next** to continue.