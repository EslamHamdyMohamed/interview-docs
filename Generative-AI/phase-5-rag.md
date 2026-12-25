# **Phase 5 — RAG (Retrieval-Augmented Generation)**



Phase 5

Senior Backend + GenAI



**Goal:** Understand how to build production AI applications that answer questions using private, company-specific, or frequently changing data.

RAG is one of the most important GenAI topics for backend engineers because it combines APIs, databases, embeddings, vector search, LLMs, caching, security, and distributed systems.

Examples:

- Customer support chatbot using company documentation.
- AI assistant that searches internal PDFs.
- E-commerce assistant that understands product catalogs.
- HR assistant that answers questions using company policies.
- AI assistant that searches technical documentation.

## **1. What is RAG?**

**Interview question:** What is Retrieval-Augmented Generation?

**Interview answer:**

RAG stands for Retrieval-Augmented Generation. It is an architecture that retrieves relevant information from an external knowledge source and provides that information to an LLM as context when generating an answer.

Instead of relying only on the model's pretrained knowledge, we retrieve relevant information from our own data.

The typical flow is:

**User question**

"What is our refund policy?"

**Embedding model**

Convert the question into a vector

**Retriever**

Search relevant documents

**LLM**

Question + retrieved context

**Generated answer**

Grounded in retrieved information

For example:

```plaintext
User:
"What is the refund policy?"

Retrieved document:
"Customers can request a refund within 14 days
if the product is eligible."

LLM:
"According to the refund policy, eligible products
can be refunded within 14 days."
```

**Senior follow-up: Why do we need RAG if LLMs already know a lot?**

Because pretrained model knowledge may be:

- Outdated.
- Missing private company information.
- Unaware of our latest database records.
- Unable to provide reliable references to our internal documents.

RAG allows us to retrieve relevant external information at inference time without retraining the model.

## **2. What problem does RAG solve?**

**Interview question:** What problems does RAG solve in production applications?

**Interview answer:**

RAG helps connect an LLM to external knowledge sources, especially data that is private, frequently updated, or domain-specific.

Consider an e-commerce company.

Its product catalog changes continuously:

```plaintext
Product A:
Price: $100
Stock: 20

Product B:
Price: $200
Stock: 5
```

The LLM does not automatically know these current values.

We can retrieve relevant product information from our system and pass it to the model.

RAG helps with:

1. Private knowledge access.
2. More up-to-date information.
3. Domain-specific question answering.
4. Source-grounded answers.
5. Reduced dependence on model pretraining knowledge.
6. Avoiding fine-tuning for every knowledge update.

**Important:** RAG does not eliminate hallucinations. The retriever may return irrelevant information, the model may misinterpret it, or the model may generate unsupported claims.

## **3. What is the difference between RAG and fine-tuning?**

**Interview question:** Why would you use RAG instead of fine-tuning an LLM?

**Interview answer:**

RAG and fine-tuning solve different problems.

RAG provides external information to the model at inference time. Fine-tuning modifies model behavior by training it further on a dataset.

| RAG                                       | Fine-tuning                                        |
| ----------------------------------------- | -------------------------------------------------- |
| Adds external knowledge at inference time | Adjusts learned model behavior                     |
| Easier to update knowledge                | Requires another training process for updates      |
| Can provide retrieved sources             | Does not inherently provide source citations       |
| Useful for private and changing data      | Useful for specialized behavior or output patterns |
| Requires retrieval infrastructure         | Requires training data and training infrastructure |

Example:

- If I want a chatbot to answer questions using our latest company policies, I would consider RAG.
- If I want a model to consistently follow a specialized output style or perform a specific task, fine-tuning may help.

**Senior follow-up: Can we use both?**

Yes. We can fine-tune a model for a particular behavior and use RAG to provide current or private information.

## **4. Explain the complete RAG architecture.**

**Interview question:** Walk me through the architecture of a RAG application.

**Interview answer:**

I divide RAG into two main pipelines:

1. Ingestion pipeline: prepares and indexes knowledge.
2. Retrieval and generation pipeline: answers user questions.

### **A. Ingestion pipeline**

This pipeline runs when documents are uploaded or updated.

**1**

**Document ingestion**

Upload PDFs, DOCX, HTML, database records, etc.

**2**

**Text extraction**

Extract readable content and metadata.

**3**

**Chunking**

Split documents into smaller pieces.

**4**

**Embedding generation**

Convert chunks into vectors.

**5**

**Vector storage**

Save vectors, text, metadata and document references.

### **B. Retrieval and generation pipeline**

This pipeline runs for every user question.

**1**

**Receive question**

Validate the request and identify the tenant/user.

**2**

**Generate query embedding**

Convert the question into a vector.

**3**

**Retrieve relevant chunks**

Search the vector index and apply filters.

**4**

**Build the prompt**

Combine instructions, question and retrieved context.

**5**

**Call the LLM**

Generate an answer using the supplied context.

**6**

**Validate and return**

Check output, citations and access rules.

**Senior follow-up: Why separate ingestion and retrieval?**

Because they have different responsibilities and workloads.

Ingestion is often asynchronous and CPU/API intensive. Retrieval is latency-sensitive and user-facing.

Separating them allows us to scale, monitor, retry and optimize each pipeline independently.

## **5. What is document chunking, and why do we need it?**

**Interview question:** Why do we split documents into chunks before generating embeddings?

**Interview answer:**

Chunking is the process of dividing large documents into smaller pieces before generating embeddings.

Embedding an entire large document as one vector creates several problems:

- It may exceed model input limits.
- It combines multiple unrelated topics.
- Retrieval becomes less precise.
- We may pass too much irrelevant context to the LLM.

Instead, we divide the document into smaller chunks.

Example:

```plaintext
Original document:

Company Employee Handbook
    |
    +-- Vacation Policy
    |
    +-- Sick Leave Policy
    |
    +-- Remote Work Policy
    |
    +-- Salary Policy
```

After chunking:

```plaintext
Chunk 1: Vacation policy
Chunk 2: Sick leave policy
Chunk 3: Remote work policy
Chunk 4: Salary policy
```

Each chunk gets its own embedding.

### **Example chunk representation**

```json
{
  "document_id": "doc-123",
  "chunk_id": "chunk-001",
  "content": "Employees receive 21 days of annual leave.",
  "metadata": {
    "department": "HR",
    "section": "Vacation Policy",
    "page": 12
  }
}
```

**Senior follow-up: What is the ideal chunk size?**

There is no universal ideal chunk size.

It depends on:

- Document structure.
- Type of content.
- Embedding model input limits.
- Query patterns.
- Retrieval precision.
- LLM context budget.

I would benchmark several chunk sizes using a representative evaluation dataset.

## **6. What is chunk overlap?**

**Interview question:** Why do we use overlapping chunks?

**Interview answer:**

Chunk overlap means repeating some content between consecutive chunks.

It helps preserve context when an important sentence or paragraph crosses a chunk boundary.

Example:

**Chunk 1**

Paragraph A

Paragraph B

Paragraph C

**Chunk 2**

Paragraph C

Paragraph D

Paragraph E

Paragraph C appears in both chunks, preserving some surrounding context.

Example:

```plaintext
Chunk size: 500 tokens
Overlap: 100 tokens
```

The next chunk starts 400 tokens after the previous chunk started.

**Tradeoff:**

- Too little overlap can break contextual relationships.
- Too much overlap creates duplicated content, increases storage, embedding costs and potentially duplicate retrieval results.

I would tune overlap based on evaluation rather than selecting an arbitrary percentage.

## **7. What is the difference between chunk size and context window?**

**Interview question:** Aren't chunk size and LLM context window the same thing?

**Interview answer:**

No.

Chunk size determines how much source content is placed into one retrievable unit.

Context window determines the maximum amount of input and output tokens the model can process in a request.

For example:

```plaintext
Document:
100,000 tokens

Chunk size:
500 tokens

Number of chunks:
Approximately 200

LLM context window:
32,000 tokens
```

The retriever may select 5 or 10 relevant chunks and provide them to the LLM.

The context window includes more than retrieved chunks:

- System instructions.
- User question.
- Conversation history.
- Retrieved context.
- Tool information.
- Generated response.

**Senior follow-up: Should we retrieve as many chunks as possible?**

No. More retrieved context is not always better.

Irrelevant or redundant context can reduce answer quality, increase latency and increase cost.

I would retrieve enough relevant chunks to answer the question within the context budget.

## **8. What is a retriever?**

**Interview question:** What is a retriever in RAG?

**Interview answer:**

A retriever is the component responsible for finding relevant information from a knowledge base based on a user query.

It typically:

1. Receives a query.
2. Converts it into an embedding when vector retrieval is used.
3. Searches the vector database.
4. Applies metadata and authorization filters.
5. Returns the most relevant chunks.

Example:

```plaintext
Question:
"What is our annual leave policy?"

Retriever results:

1. Vacation policy - 95% similarity
2. Employee handbook - 87% similarity
3. Sick leave policy - 65% similarity
```

These scores are illustrative, not calibrated probabilities of relevance.

**Senior follow-up: Is a retriever always a vector database?**

No.

Retrieval can use:

- Keyword search.
- Vector similarity search.
- SQL queries.
- Full-text search.
- Graph databases.
- External APIs.
- Hybrid retrieval combining multiple approaches.

The choice depends on the data and query.

## **9. What is Top-K retrieval?**

**Interview question:** What does Top-K mean in RAG?

**Interview answer:**

Top-K is the number of highest-ranked retrieval results returned for a query.

For example:

```plaintext
K = 5

The retriever returns the 5 highest-ranked chunks.
```

If K is too small, we may miss relevant information.

If K is too large, we may introduce irrelevant context and increase token usage.

I would tune K using retrieval evaluation and end-to-end answer quality.

**Senior follow-up: Is Top-K enough?**

Not necessarily.

We can combine Top-K retrieval with:

- Minimum relevance thresholds.
- Metadata filtering.
- Reranking.
- Deduplication.
- Context compression.

## **10. What is a similarity threshold?**

**Interview question:** Why do we need a similarity threshold?

**Interview answer:**

A similarity threshold is a configured cutoff used to reject retrieval results that are not sufficiently relevant.

For example:

```plaintext
Threshold = 0.75

Result A = 0.91 → accepted
Result B = 0.82 → accepted
Result C = 0.61 → rejected
```

This is only an illustrative example. A score of 0.75 does not have the same meaning across all models and similarity metrics.

A threshold helps prevent the system from providing unrelated documents to the LLM.

### **Senior follow-up: What happens if no relevant documents are found?**

I would design an explicit fallback:

```plaintext
No sufficiently relevant context
          |
          v
Do not fabricate an answer
          |
          v
Tell the user that the available knowledge
does not contain enough information
```

I would also measure how often this happens because a high no-result rate might indicate poor chunking, incomplete data, or an unsuitable retrieval strategy.

## **11. What is reranking?**

**Interview question:** What is reranking, and why do we need it?

**Interview answer:**

Reranking is a second-stage process that takes an initial set of retrieved candidates and reorders them based on their relevance to the query.

The initial retriever is optimized to find candidates efficiently. A reranker can then evaluate query-document relevance more deeply.

Example:

```plaintext
User question:
"How many days of annual leave do employees receive?"

Initial vector retrieval:

1. Sick leave policy
2. Vacation policy
3. Remote work policy
4. Employee handbook
5. Public holidays policy

          |
          v

Reranker

          |
          v

Final ranking:

1. Vacation policy
2. Employee handbook
3. Public holidays policy
4. Sick leave policy
5. Remote work policy
```

### **Why use reranking?**

- Improve relevance.
- Reduce irrelevant context.
- Improve answer quality.
- Better distinguish semantically similar documents.

### **Tradeoffs**

- Additional latency.
- Additional inference cost.
- More system complexity.

**Senior follow-up: Would you rerank every result?**

Not necessarily. I would retrieve a candidate set larger than the final result set, rerank those candidates, then pass only the best results to the LLM.

## **12. What is hybrid search?**

**Interview question:** What is hybrid search, and why is vector search alone sometimes insufficient?

**Interview answer:**

Hybrid search combines lexical or keyword search with semantic vector search.

Vector search is good at semantic relationships, but it may be weaker when a query depends on exact terms such as:

- Product IDs.
- Error codes.
- SKU numbers.
- Version numbers.
- Specific names.
- Exact technical identifiers.

Keyword search is often strong at exact matching, while vector search can retrieve semantically similar content.

Example:

```plaintext
Query:
"Error GO-5032 in payment service"

Keyword search:
Finds exact error code GO-5032.

Vector search:
Finds related payment failure documentation.

Hybrid search:
Combines both sets of candidates.
```

A common approach is to combine rankings using Reciprocal Rank Fusion (RRF).

$$
RRF(d)=\sum_{r\in R}\frac{1}{k+rank_r(d)}
$$

Where:

- $d$ is a document.
- $R$ is the set of retrieval rankings.
- $rank_r(d)$ is its position in a ranking.
- $k$ is a smoothing constant.

**Senior follow-up: Why use RRF instead of directly adding scores?**

Different retrieval systems may produce scores with different scales and meanings. RRF combines rankings rather than assuming their raw scores are directly comparable.

## **13. What is context compression?**

**Interview question:** How do you reduce the amount of retrieved context sent to an LLM?

**Interview answer:**

Context compression reduces redundant or irrelevant information before sending it to the LLM.

For example:

```plaintext
Retrieved context:
10 chunks × 1,000 tokens = 10,000 tokens

After filtering and compression:
4,000 tokens
```

Approaches include:

- Removing duplicate chunks.
- Removing irrelevant sentences.
- Selecting the most relevant passages.
- Extracting relevant sections.
- Using a reranker.
- Using query-focused compression.

The objective is not simply to reduce token count. We must preserve information needed to answer correctly.

## **14. How do you handle citations and source references in RAG?**

**Interview question:** How can an AI chatbot provide references for its answers?

**Interview answer:**

During ingestion, I store document metadata alongside each chunk.

For example:

```json
{
  "chunk_id": "chunk-001",
  "document_id": "policy-123",
  "content": "Eligible refunds can be requested within 14 days.",
  "metadata": {
    "document_name": "Refund Policy",
    "page": 4,
    "section": "Refund Eligibility"
  }
}
```

When retrieval returns this chunk, I include its source metadata in the prompt and preserve the source references in the application.

The generated answer can then reference the relevant document and page.

Important: I would not blindly trust citations generated by the LLM. The backend should map citations to the actual retrieved chunks and validate that every cited source exists and was available to the user.

**Senior follow-up: Can we guarantee that the citation supports the exact claim?**

Not merely by checking that the source was retrieved. Stronger validation requires checking whether the cited passage actually supports the associated claim, potentially with additional evaluation or a verification model.

## **15. How do you prevent RAG from leaking private data?**

**Interview question:** Suppose we have multiple companies using the same RAG application. How do you prevent one tenant from retrieving another tenant's documents?

**Interview answer:**

I treat retrieval authorization as a backend security responsibility, not an LLM responsibility.

For example:

```plaintext
Authenticated request
       |
       v
Resolve user and tenant
       |
       v
Authorize requested knowledge base
       |
       v
Generate query embedding
       |
       v
Retrieve using mandatory tenant filter
       |
       v
Validate document access
       |
       v
Send authorized context to LLM
```

I would implement:

1. Authentication before retrieval.
2. Tenant isolation in every retrieval query.
3. Document-level access control where needed.
4. Server-side enforcement of metadata filters.
5. Authorization checks before returning citations or documents.
6. Audit logs for sensitive retrieval operations.
7. Tests specifically designed to detect cross-tenant access.

I would also avoid including unauthorized documents in prompts, logs, caches or intermediate processing.

Critical security principle

**Never rely on a prompt such as "Only answer using this tenant's documents" as an authorization mechanism.** The backend must enforce access.

# **Phase 5 — Senior-level architecture questions**

These are the questions that distinguish someone who understands RAG concepts from someone who can build a production RAG system.

| Interview question                                          | What your answer should cover                                             |
| ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| How would you design a RAG system for 10 million documents? | Ingestion workers, batching, partitioning, indexes, queues, scaling       |
| How do you handle document updates?                         | Versioning, outbox, idempotency, re-indexing                              |
| How do you handle document deletion?                        | Tombstones, vector deletion, authorization and reconciliation             |
| How do you handle stale embeddings?                         | Content hashes, versioning, re-indexing and freshness                     |
| How do you improve poor retrieval quality?                  | Chunking, hybrid search, filters, reranking and evaluation                |
| How do you control RAG latency?                             | Caching, parallel retrieval, smaller candidate sets and model selection   |
| How do you control costs?                                   | Token budgets, batching, deduplication and caching                        |
| How do you handle no relevant results?                      | Thresholds, abstention and fallback                                       |
| How do you handle prompt injection in retrieved documents?  | Treat retrieved content as untrusted, restrict tools and validate actions |
| How do you monitor RAG quality?                             | Retrieval metrics, answer quality, latency, cost and user feedback        |

# **Phase 5 — Completion checklist**

**Your Phase 5 progress**

### **0/15**

Understand RAG and its purpose

RAG vs fine-tuning

Ingestion and retrieval pipelines

Document chunking

Chunk overlap

Chunk size vs context window

Retriever architecture

Top-K retrieval

Similarity thresholds and fallback

Reranking

Hybrid search and RRF

Context compression

Citations and source references

Multi-tenant security

Production architecture and tradeoffs

Reset checklist

## **What's next?**

**Phase 6 — AI Agents & Tool Calling**

We'll cover:

- What is an AI agent?
- Agent vs chatbot vs workflow.
- Function calling and tool execution.
- ReAct architecture.
- Planning and reasoning loops.
- Memory in agents.
- Multi-agent systems.
- MCP (Model Context Protocol).
- Building agents in Go.
- Agent security, reliability and production architecture.

Say **Next** when you're ready.`