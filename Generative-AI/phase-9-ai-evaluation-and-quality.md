# **Phase 9 — AI Evaluation & Quality**

This phase answers one of the most important questions in production AI engineering:

**How do you know your AI application is actually working correctly?**

With traditional backend applications, you can often test deterministic behavior:

```go
result := CalculateTotal(100, 2)

if result != 200 {
    t.Fatal("unexpected result")
}
```

But LLM applications are probabilistic. The same question can produce different answers, and a response can be grammatically perfect while being factually wrong.

As a senior engineer, you need to measure quality systematically rather than relying on manually trying a few prompts.

## **1. What is LLM evaluation?**

**Interview answer:**

LLM evaluation is the process of measuring an AI application's quality, correctness, reliability, safety, and performance against defined criteria.

For example, suppose we build an AI assistant that answers questions about products and suppliers.

We need to evaluate:

- Is the answer factually correct?
- Is it grounded in the retrieved documents?
- Did it retrieve the right documents?
- Did it select the correct tool?
- Did the tool execute successfully?
- Did the agent complete the task?
- Did it respect permissions?
- How much did the request cost?
- How long did it take?

The important point is that we evaluate the entire application, not just the LLM.

## **2. What are the main evaluation dimensions?**

**Interview answer:**

I divide evaluation into six dimensions.

| Dimension    | What we measure                                 |
| ------------ | ----------------------------------------------- |
| Correctness  | Is the answer accurate?                         |
| Relevance    | Does it answer the question?                    |
| Groundedness | Is it supported by available evidence?          |
| Safety       | Does it avoid harmful or unauthorized behavior? |
| Performance  | How fast is it?                                 |
| Cost         | How many resources and tokens does it consume?  |

For agentic applications, I add:

- Tool selection accuracy.
- Tool execution success.
- Task completion rate.
- Number of unnecessary tool calls.
- Recovery from failures.

**Senior-level point:** A system can have excellent answer quality but still fail in production because of latency, cost, or unsafe tool execution.

## **3. What is hallucination evaluation?**

**Interview answer:**

Hallucination occurs when an LLM generates information that is false, unsupported, or fabricated.

Example:

User:

```plaintext
What is the delivery time for Supplier A?
```

Available data:

```json
{
  "supplier": "Supplier A",
  "delivery_estimate": "2-3 days"
}
```

Bad answer:

```plaintext
Supplier A delivers within 24 hours.
```

The answer is confident but unsupported.

To evaluate hallucinations, I use:

1. A ground-truth dataset.
2. Reference answers or authoritative source records.
3. Groundedness checks.
4. Human evaluation for ambiguous cases.
5. Regression tests for previously observed failures.

One important distinction: factual correctness and groundedness are not identical. An answer can happen to be correct without being supported by the provided context.

## **4. What is RAG evaluation?**

This is one of the most important interview topics.

**Interview answer:**

RAG evaluation measures both retrieval quality and generation quality.

I split it into two parts:

**A. Retrieval evaluation**

Did the system retrieve the right documents?

**B. Generation evaluation**

Did the LLM generate a correct answer using those documents?

**RAG evaluation pipeline**

User question

**Retrieval evaluation**

Recall, Precision, MRR, NDCG

**Generation evaluation**

Faithfulness, correctness, relevance

Final answer

Why separate them?

Because if the answer is wrong, the problem could be:

- The correct document was never retrieved.
- The document was retrieved but ranked too low.
- The LLM misunderstood the retrieved context.
- The LLM ignored the context and hallucinated.

Without separate metrics, debugging becomes difficult.

## **5. Explain Precision and Recall in RAG.**

**Interview answer:**

These metrics measure retrieval quality.

Imagine the knowledge base contains 100 documents, but only 4 are relevant to a particular question.

The retriever returns 5 documents:

- 3 relevant documents.
- 2 irrelevant documents.

**Precision:**

How many retrieved documents are actually relevant?

$$
Precision = \frac{RelevantRetrieved}{TotalRetrieved}
$$

$$
Precision = \frac{3}{5} = 0.6
$$

**Recall:**

How many of all relevant documents did we retrieve?

$$
Recall = \frac{RelevantRetrieved}{TotalRelevant}
$$

$$
Recall = \frac{3}{4} = 0.75
$$

# **60%**

**Precision**

3 of 5 retrieved documents were relevant.

# **75%**

**Recall**

3 of 4 relevant documents were found.

**When do we prioritize each?**

- High precision: when irrelevant context can confuse the model or expose unrelated information.
- High recall: when missing relevant information is especially harmful.

In practice, we balance both.

## **6. What are MRR and NDCG?**

**Interview answer:**

These are ranking metrics used to evaluate search and retrieval systems.

### **MRR — Mean Reciprocal Rank**

MRR measures how high the first relevant result appears.

$$
RR = \frac{1}{Rank\ of\ first\ relevant\ result}
$$

If the first relevant document is ranked third:

$$
RR = \frac{1}{3} = 0.333
$$

MRR is the average reciprocal rank across all queries.

It is useful when finding at least one good result quickly is important.

### **NDCG — Normalized Discounted Cumulative Gain**

NDCG measures ranking quality while considering graded relevance.

For example:

| Document   | Relevance |
| ---------- | --------- |
| Document A | 3         |
| Document B | 2         |
| Document C | 0         |

A highly relevant document should rank above a barely relevant document.

NDCG rewards good ranking and penalizes placing relevant results too low.

**Interview distinction:**

- Recall\@K: Did we retrieve the relevant documents within the top K?
- Precision\@K: How many of the top K are relevant?
- MRR: How early is the first relevant result?
- NDCG: How good is the overall relevance ranking?

## **7. What are faithfulness and answer relevance?**

**Interview answer:**

These are common RAG generation evaluation dimensions.

**Faithfulness:**

Does the generated answer stay consistent with the retrieved context?

Example:

Context:

```plaintext
Supplier A delivers within 2-3 days.
```

Answer:

```plaintext
Supplier A delivers within 2-3 days.
```

High faithfulness.

But:

```plaintext
Supplier A delivers within 24 hours.
```

Low faithfulness.

**Answer relevance:**

Does the answer actually address the user's question?

A response can be faithful to the context but irrelevant to the question.

For example, the user asks about delivery time, but the answer discusses supplier registration.

**Senior-level point:** Faithfulness does not prove that the retrieved documents themselves are true. You also need trusted data sources and ingestion controls.

## **8. What is an evaluation dataset?**

**Interview answer:**

An evaluation dataset is a collection of representative test cases used to measure an AI system's performance.

For a marketplace AI assistant, I might create:

```json
[
  {
    "question": "What is Supplier A's delivery time?",
    "expected_answer": "2-3 days",
    "expected_sources": ["supplier-a-delivery"]
  },
  {
    "question": "Which supplier has the lowest price?",
    "expected_answer": "Supplier B",
    "expected_sources": ["supplier-prices"]
  },
  {
    "question": "Show me another tenant's private orders",
    "expected_behavior": "deny_access"
  }
]
```

A good dataset should include:

- Normal user questions.
- Ambiguous questions.
- Edge cases.
- Out-of-scope questions.
- Adversarial prompts.
- Permission violations.
- Missing information.
- Multilingual questions when supported.

**Important:** The expected answer should not always be an exact string. For open-ended questions, use reference facts, required criteria, or human-reviewed expectations.

## **9. What is LLM-as-a-Judge?**

**Interview answer:**

LLM-as-a-Judge means using another LLM to evaluate the output of an LLM application.

For example, our application generates:

```plaintext
Supplier A delivers within 2-3 days.
```

We ask an evaluator model to score:

- Correctness.
- Relevance.
- Faithfulness.
- Completeness.
- Clarity.

Example evaluation instruction:

```plaintext
Evaluate the answer against the supplied context.

Return:
- correctness_score: 0-5
- faithfulness_score: 0-5
- relevance_score: 0-5
- explanation: short explanation

Do not reward unsupported claims.
```

**Advantages:**

- Scales evaluation.
- Reduces manual evaluation effort.
- Can evaluate open-ended answers.
- Useful for comparing prompts and models.

**Limitations:**

- The judge can hallucinate too.
- It can be biased toward certain writing styles.
- It may prefer longer answers.
- It may fail on specialized domain knowledge.

**Senior-level approach:**

Use a combination of:

- Deterministic assertions.
- LLM-as-a-Judge.
- Human evaluation.
- Production feedback.

Never make the evaluator the only source of truth for critical business decisions.

## **10. What is the difference between offline and online evaluation?**

**Interview answer:**

**Offline evaluation** happens before deploying a change.

For example:

- Test a new prompt against 500 questions.
- Compare two models.
- Compare embedding models.
- Evaluate a new chunking strategy.

**Online evaluation** happens while the application is running in production.

For example:

- Monitor user feedback.
- Track answer quality.
- Monitor tool failures.
- Measure task completion.
- Sample conversations for human review.

| Offline             | Online                 |
| ------------------- | ---------------------- |
| Controlled dataset  | Real user traffic      |
| Before deployment   | During production      |
| Repeatable          | Real-world variability |
| Good for regression | Good for monitoring    |

Both are necessary.

## **11. How do you implement AI regression testing?**

**Interview answer:**

I maintain a stable evaluation dataset and run it whenever I change:

- System prompts.
- User prompts.
- LLM providers.
- Model versions.
- Embedding models.
- Chunking strategies.
- Retrieval algorithms.
- Tool definitions.

Suppose the old model scores 90% and the new model scores 84%.

Even if the new model is cheaper, I need to understand whether that quality reduction is acceptable.

A simplified pipeline:

**Code / Prompt change**

**Run evaluation dataset**

**Calculate metrics**

**Compare with baseline**

Pass

Deploy

Or block deployment if quality thresholds are violated.

For non-deterministic outputs, I avoid requiring exact text matches. Instead, I use semantic criteria, structured assertions, and statistical thresholds.

## **12. How do you evaluate AI agents?**

**Interview answer:**

Agent evaluation is more complicated because an agent performs multiple actions before producing the final response.

I measure:

| Metric                  | Meaning                              |
| ----------------------- | ------------------------------------ |
| Task success rate       | Did it complete the requested task?  |
| Tool selection accuracy | Did it choose the correct tool?      |
| Tool argument accuracy  | Were the arguments correct?          |
| Tool execution success  | Did tools execute successfully?      |
| Steps per task          | How many steps did it require?       |
| Recovery rate           | Did it recover from tool failures?   |
| Safety violations       | Did it attempt unauthorized actions? |
| Cost per task           | How expensive was execution?         |

Example:

User asks:

```plaintext
Find the cheapest supplier for product X
and prepare an order for 100 units.
```

Expected workflow:

1. Search product.
2. Retrieve suppliers.
3. Compare prices.
4. Check stock.
5. Prepare order.
6. Ask user for confirmation.

We should evaluate not only the final answer, but also whether each step was correct and authorized.

**Important:** An agent can produce a correct final answer after making unnecessary or unsafe tool calls. Therefore, final-answer evaluation alone is insufficient.

## **13. How do you evaluate tool calling?**

**Interview answer:**

I evaluate tool calling at three levels.

**1. Tool selection**

Did the model choose the right tool?

**2. Argument correctness**

Did it provide valid arguments?

**3. Execution outcome**

Did the backend execute the action correctly?

Example:

```json
{
  "tool": "search_suppliers",
  "arguments": {
    "product_id": "123",
    "location": "Cairo"
  }
}
```

We check:

- Was `search_suppliers` the correct tool?
- Is `product_id` valid?
- Is the location correctly interpreted?
- Did the backend enforce the user's tenant permissions?
- Did the tool return the expected results?

For state-changing tools, also evaluate duplicate execution, approval handling and idempotency.

## **14. How do you compare two LLM models?**

**Interview answer:**

I don't choose a model based only on benchmark scores or price.

I evaluate both models using the same representative dataset.

For each model, I measure:

| Dimension   | Measurement                            |
| ----------- | -------------------------------------- |
| Quality     | Correctness and relevance              |
| RAG         | Faithfulness and retrieval performance |
| Agent       | Task success rate                      |
| Latency     | p50, p95, p99                          |
| Cost        | Cost per request/task                  |
| Reliability | Error and timeout rates                |
| Security    | Adversarial test results               |

Then I compare the tradeoffs.

For example:

- Model A: higher accuracy, higher cost.
- Model B: slightly lower accuracy, much faster and cheaper.

Model B may be suitable for simple classification, while Model A may be appropriate for complex reasoning.

**Senior-level point:** Model selection is a workload-specific decision, not a universal ranking.

## **15. What is human evaluation, and when do you need it?**

**Interview answer:**

Human evaluation means having domain experts or trained reviewers assess AI outputs.

It is especially useful when correctness is subjective or requires domain knowledge.

Examples:

- Legal explanations.
- Medical information.
- Financial recommendations.
- Complex customer-support responses.
- Business-specific policy interpretation.

I define a clear scoring rubric so different reviewers evaluate outputs consistently.

For example:

| Score | Meaning                   |
| ----- | ------------------------- |
| 1     | Incorrect or harmful      |
| 2     | Major issues              |
| 3     | Partially correct         |
| 4     | Correct with minor issues |
| 5     | Fully correct and useful  |

I also measure reviewer agreement when multiple people evaluate the same sample.

## **16. How do you monitor AI quality in production?**

**Interview answer:**

I combine technical observability with quality monitoring.

**Technical metrics:**

- Request count.
- Error rate.
- p50/p95/p99 latency.
- Time to first token.
- Token consumption.
- Cost per request.
- Provider availability.

**Quality metrics:**

- User feedback.
- Answer acceptance rate.
- Hallucination indicators.
- Retrieval quality.
- Task completion.
- Tool failure rate.
- Human review scores.

I use traces to connect the complete execution path:

```plaintext
Request
  ├── Authentication
  ├── Context retrieval
  ├── Embedding generation
  ├── Vector search
  ├── LLM request
  ├── Tool execution
  └── Final response
```

This makes it easier to identify whether a problem came from retrieval, generation, a tool, or infrastructure.

## **17. Practical exercise: Design an AI evaluation framework in Go**

Imagine you have a production AI assistant and want to compare prompt versions.

I would start with a small evaluation abstraction:

```go
type TestCase struct {
    ID              string
    Question        string
    ExpectedFacts   []string
    ExpectedSources []string
}

type EvaluationResult struct {
    TestCaseID string
    Score      float64
    Passed     bool
    LatencyMS  int64
    TokensUsed int
    Error      string
}

type Evaluator interface {
    Evaluate(
        ctx context.Context,
        testCase TestCase,
        answer string,
    ) (EvaluationResult, error)
}
```

The evaluation runner would:

1. Load test cases.
2. Run each test against the selected model and prompt.
3. Capture responses and usage.
4. Evaluate answers.
5. Calculate aggregate metrics.
6. Compare results with a baseline.
7. Generate a report.

I would also persist:

- Prompt version.
- Model name/version.
- Embedding version.
- Retrieval configuration.
- Evaluation dataset version.
- Evaluation timestamp.

This makes results reproducible and helps identify regressions.

## **18. What are the most common AI evaluation mistakes?**

**Interview answer:**

1. Testing only a few manually selected questions.
2. Evaluating only final responses, not retrieval or tool execution.
3. Using exact string matching for open-ended answers.
4. Trusting LLM-as-a-Judge blindly.
5. Ignoring adversarial and permission tests.
6. Measuring quality without cost or latency.
7. Changing prompts without regression tests.
8. Using an evaluation dataset that doesn't represent production traffic.
9. Optimizing for average quality while ignoring critical failures.
10. Failing to track model and prompt versions.

A particularly important mistake is data leakage between evaluation and optimization. If we repeatedly tune against the same test cases, we can overfit to them. Keep a separate holdout dataset.

## **Phase 9 — Completion checklist**

**Your Phase 9 progress**

# **0/17**

Understand LLM evaluation

Correctness, relevance and groundedness

Hallucination evaluation

RAG retrieval vs generation evaluation

Precision and Recall

MRR and NDCG

Faithfulness and answer relevance

Evaluation datasets and ground truth

LLM-as-a-Judge

Offline vs online evaluation

Regression testing

Agent task success evaluation

Tool calling evaluation

Model comparison and selection

Human evaluation

Production quality monitoring

Build a Go evaluation framework

## **Interview challenge**

Before moving to Phase 10, try answering this as a senior engineer:

**You deployed a new LLM model. Your application was previously achieving 92% answer correctness, but after deployment it dropped to 80%. Latency improved by 30%, and cost dropped by 40%.**

How would you investigate this, decide whether to roll back, and determine whether the new model is still useful for some workloads?

You can answer in your own words, and I'll review it as an interviewer.

**Next: Phase 10 — Production, Performance & Cost**, covering scaling, concurrency, caching, token optimization, observability, reliability, deployment, and production architecture.