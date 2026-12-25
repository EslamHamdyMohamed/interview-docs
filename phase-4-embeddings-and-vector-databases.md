# **Phase 4 — Embeddings & Vector Databases**

**Goal: Understand how AI applications retrieve semantically relevant information, and how to design that retrieval infrastructure as a senior backend engineer.**

This phase is fundamental for RAG, AI-powered search, chatbots over documents, recommendation systems, and AI assistants.

## **1. What is an embedding?**

**Interview question:** What is an embedding, and why do we use it in GenAI applications?

Interview answer:

An embedding is a numerical representation of data, such as text, that maps it into a vector in a high-dimensional space.

The embedding model converts text into a vector of floating-point numbers. Text with similar semantic meaning can often have vectors that are close to each other in that space.

This enables us to search for information based on meaning rather than only matching exact words.

For example:

| Text                                 | Meaning                         |
| ------------------------------------ | ------------------------------- |
| How can I reset my password?         | User wants to reset credentials |
| I forgot my login password           | Similar intent                  |
| How do I change my account password? | Similar intent                  |
| What is the capital of France?       | Unrelated intent                |

A traditional keyword search may struggle if the words differ, while embedding-based search may retrieve the first three as semantically related.

Conceptual vector space

[On-Device RAG for App Developers: Embeddings, Vector Search, and Beyond | by Sasha Denisov | Google Developer Experts | Feb, 2026 | Medium](https://images.openai.com/static-rsc-4/mW9dXugbvpMDC7e0t30n9a670Lz7xo-43bnJd-exp45zJ4sz7yDXRfGXPPO4gfLM69votUUw0YetbknEqnuASeWgspXsHVIUcKd0LL8WiJWfjkTJI4nVR78bGBOaf53Zk_ZyY9qaaUTbWj4WePk2Qj57ZHtWS5seSwfBj-6fOVQ?purpose=inline)

[The Importance of Embedding Models in Generative AI Flows | by Devendra Patel | Jan, 2026 | Medium](https://images.openai.com/static-rsc-4/gKx_obB6nu6XsRcxQtHWL6nMUhYY5VQcIk7eGZFM00iJQSvvtwLy6B05cq9se2wNjXdhA3k1RKnPOyUso9hHidotauScH0rz2spY5rfxZsdMjipAP0zVm-rsMxmPdnyL0UZ4l88CQQtfRgZ69vg6MiREgse8KwaU8aEtn-mJbHA?purpose=inline)

[What Are Vector Embeddings? | Endee Blog](https://images.openai.com/static-rsc-4/h9JZREwhP3X-9eMnF_r7Z6SMcRxlObYNuREEA10nTea556BNQx28zKn-BsdqQuHMtcFTlgQBPxJo1bV9Sh4Yw7Is-RDZv8PuVdMZnB8gnIHtUCpykswtPdZqvA1koA9aItR4wPPDom9jcx562XKpzOOuVgi2qMSrbMJwBrjpvtM?purpose=inline)

7

Illustration: embeddings can position semantically related text near one another in a vector space. This is a simplified visualization of a high-dimensional representation.

### **What does an embedding look like?**

A simplified example:

```plaintext
"I love Golang"

Embedding:
[0.12, -0.45, 0.88, 0.21, -0.09, ...]
```

The real vector may contain hundreds or thousands of dimensions, depending on the model.

We don't interpret each number individually. The useful property is how the vectors behave in relation to other vectors.

## **2. How does an embedding model generate embeddings?**

**Interview question:** How is text converted into an embedding?

Interview answer:

An embedding model processes text through a neural network and produces a vector representation.

At a high level:

```mermaid
flowchart TD
    A["Input text"] --> B["Tokenization"]
    B --> C["Embedding model"]
    C --> D["Numerical vector"]
    D --> E["Store or compare"]
```

For example:

```plaintext
Input:
"Go is a programming language"
          |
          v
Embedding model
          |
          v
[0.18, 0.42, -0.31, 0.77, ...]
```

The model has learned patterns from training data that help it produce representations useful for certain relationships and tasks.

Important: An embedding is not a perfect representation of meaning. Its behavior depends on the model, training, input, and task. Semantic similarity alone does not guarantee factual correctness.

## **3. What is the dimensionality of an embedding?**

**Interview question:** What does embedding dimension mean?

Interview answer:

The dimension is the number of numerical values in the embedding vector.

For example:

- 384 dimensions → 384 numbers.
- 768 dimensions → 768 numbers.
- 1536 dimensions → 1536 numbers.

A higher-dimensional embedding does not automatically mean better retrieval quality.

The dimensionality affects:

- Storage: more dimensions require more storage.
- Memory: vector indexes may consume more RAM.
- Performance: similarity computations can be more expensive.
- Quality: quality depends on the model, task, training, and evaluation, not just vector size.

### **Storage calculation**

Suppose we have:

- 1,000,000 documents.
- 1,536 dimensions.
- 4 bytes per float32 value.

$$
1{,}000{,}000\times1{,}536\times4
$$

# **6.144 GB**

Raw vector data only, excluding index overhead, metadata, IDs, database storage, replication and other costs.

This is why vector dimensions and index design matter in production.

## **4. Why should we use the same embedding model for documents and queries?**

**Interview question:** Why must we use the same embedding model to generate document embeddings and query embeddings?

Interview answer:

We generally need to use the same embedding model and compatible embedding configuration for both documents and queries because the vectors need to belong to the same compatible representation space.

For example, during indexing:

```plaintext
Document:
"Redis is an in-memory database"

          |
          v

Embedding Model A

          |
          v

Document Vector
```

During searching:

```plaintext
Query:
"What is Redis?"

          |
          v

Embedding Model A

          |
          v

Query Vector
```

We then compare the query vector with the document vectors.

If we switch to a different embedding model, even if the dimensions are identical, the representations may not be compatible.

Correct architecture

Embedding Model A

Document embeddings

Indexed and stored

Query embeddings

Generated at search time

### **Senior follow-up: What if we want to upgrade the embedding model?**

I would not blindly replace the embedding model and start generating new vectors against an existing index.

I would:

1. Introduce a new embedding model version.
2. Create a new vector index or collection.
3. Re-embed existing documents.
4. Rebuild the index.
5. Evaluate retrieval quality against a benchmark.
6. Switch traffic after validation.
7. Keep rollback capability until the migration is stable.

Changing embedding models is usually a data migration, not just changing an API configuration.

## **5. What is vector similarity?**

**Interview question:** How do we determine whether two embeddings are similar?

Interview answer:

We use mathematical metrics to compare vectors. Common metrics include:

- Cosine similarity.
- Dot product.
- Euclidean distance.

These metrics help rank candidate vectors according to their similarity or distance from a query vector.

### **A. Cosine similarity**

Cosine similarity measures the angle between two vectors.

$$
\text{cosine similarity}=\frac{A\cdot B}{\|A\|\|B\|}
$$

[X](https://images.openai.com/static-rsc-4/LRZROMolyR79Om5txHScfM0djJuSeI0HZ1lRRE5pVOrK-NoZroyQZNs6YAfUVMERCR7spklOqtqcxeHbvlY6SlhF9V13y9OQhGgvnUL61NBd_2GbY00gR9d7v7bvx8N56I-C2kUOIz71_Tl8J4ohF4roxbitW0Qss00lDLuaDHI?purpose=inline)

[SOTA SKU Image Classification for Product Matching | How we outperformed the Fashion CLIP model | Width.ai](https://images.openai.com/static-rsc-4/xgo-U2YzsR_CL1p8I1oOLs5t_cp1lQDuvOOXi8VIRL0TTTzPTUYnbKeDMn3AT8quP0q3ywhf8998-VtGT26BwH1pQ81-10rwi74WV9BaavUsmtv1sEg4KKl7fIBqv-NoA9dt_1QYMnROlooYN5yTOT8jpJHNKPNd3D2ac4hqm1I?purpose=inline)

[Cosine similarity for Embedding Vectors | by Nishant Shekhar | Medium](https://images.openai.com/static-rsc-4/eeAsipx_PLWJYG-v2af9v3gvGus_Al1oQ8IMitI_Kfq-BfBcxOx-LC-eBdqlJTxwxA6M8nYr9t1-sfs4Ilx9PejYTk68_E4u_T562FndXDbN23DdzosfdTa1HoLx5zcGYuzpHJ_d2PGb-dMBEuDhU5JTFmRqY7yvGGyuFqfpM4Y?purpose=inline)

6

For normalized vectors, cosine similarity ranges from -1 to 1.

| Value | Interpretation      |
| ----- | ------------------- |
| 1     | Same direction      |
| 0     | Orthogonal vectors  |
| -1    | Opposite directions |

These interpretations are geometric; the actual semantic meaning of a score depends on the embedding model and data.

### **B. Dot product**

$$
A\cdot B=\sum_{i=1}^{n}A_iB_i
$$

Dot product is commonly used for vector ranking.

If the vectors are normalized to unit length, dot product is equivalent to cosine similarity.

### **C. Euclidean distance**

$$
d(A,B)=\sqrt{\sum_{i=1}^{n}(A_i-B_i)^2}
$$

Euclidean distance measures the straight-line distance between vectors.

Lower distance means closer vectors, whereas higher similarity scores generally mean more similar vectors.

### **Senior follow-up: Which metric would you choose?**

I would not choose a metric solely based on preference.

I would follow the embedding model's recommended similarity metric and the vector database's implementation, then evaluate the retrieval quality.

If the model produces normalized embeddings, cosine similarity and dot product can provide equivalent rankings. If vectors are not normalized, dot product can be affected by magnitude.

## **6. What is a vector database?**

**Interview question:** What is a vector database, and why do we need it?

Interview answer:

A vector database is a database designed to store, index and retrieve vectors efficiently, typically supporting similarity search and often combining it with metadata filtering.

Unlike traditional databases that primarily retrieve data using exact values, indexes or structured conditions, vector databases support searches based on vector similarity.

They typically provide:

- Vector storage.
- Similarity search.
- Approximate nearest-neighbor search.
- Metadata filtering.
- Indexing.
- CRUD operations.
- Persistence.
- Sometimes hybrid search.
- Integration with other data sources.

### **Traditional database vs vector database**

| Traditional database | Vector database                                     |
| -------------------- | --------------------------------------------------- |
| Exact lookup         | Similarity lookup                                   |
| SQL conditions       | Vector similarity                                   |
| B-tree indexes       | Vector indexes such as HNSW or IVF                  |
| Relational data      | Vectors and metadata, sometimes relational data too |
| Structured filtering | Similarity search + filters                         |

Important: A vector database is not necessarily a completely different database product. PostgreSQL with pgvector, for example, can support vector retrieval alongside relational data.

## **7. What is the difference between a vector database and an embedding model?**

**Interview question:** Are embedding models and vector databases the same thing?

Interview answer:

No.

An embedding model transforms data into vectors, while a vector database stores and searches those vectors.

## **Embedding Model**

Converts text into vectors

## **Vector Database**

Stores, indexes and retrieves vectors

Example:

```plaintext
"Best laptop for programming"
        |
        v
Embedding API
        |
        v
[0.11, 0.32, -0.71, ...]
        |
        v
Vector Database
        |
        v
Retrieve similar products
```

### **Common technologies**

Embedding models

- OpenAI embedding models
- Sentence Transformers
- Cohere embedding models
- Other embedding providers

Vector storage

- pgvector
- Qdrant
- Milvus
- Weaviate
- Pinecone
- Elasticsearch

## **8. What is ANN (Approximate Nearest Neighbor)?**

**Interview question:** What is approximate nearest-neighbor search, and why do we need it?

Interview answer:

Nearest-neighbor search finds vectors that are closest to a query vector according to a similarity metric.

Exact nearest-neighbor search compares the query vector against all candidate vectors, which can become expensive when the dataset grows.

Approximate nearest-neighbor (ANN) algorithms use indexes and search strategies to find highly relevant candidates without necessarily examining every vector.

## **Exact search**

Compare against every vector

Potentially expensive as the dataset grows

## **ANN search**

Use an index to search candidates efficiently

Usually trades some recall for performance

### **Exact vs approximate**

|             | Exact search                                          | ANN                                  |
| ----------- | ----------------------------------------------------- | ------------------------------------ |
| Accuracy    | Exact ranking under the metric, for the candidate set | May miss some true nearest neighbors |
| Performance | Can become expensive                                  | Usually faster at scale              |
| Index       | May not need a vector index                           | Uses a specialized index             |
| Tradeoff    | Compute                                               | Recall vs speed/resource usage       |

### **Senior follow-up: What is recall in ANN?**

Recall measures how many of the true nearest neighbors are retrieved by the approximate search.

For example, suppose the exact search returns 10 nearest neighbors and ANN returns 8 of those 10.

$$
Recall@10=\frac{8}{10}=80\%
$$

In production, I would benchmark ANN recall against exact search on representative queries, while measuring latency, memory, throughput and the impact of filters.

## **9. What is HNSW?**

**Interview question:** How does HNSW work?

Interview answer:

HNSW stands for Hierarchical Navigable Small World.

It is a graph-based approximate nearest-neighbor algorithm that organizes vectors into layers of graphs.

The higher layers contain fewer nodes and help navigate larger distances. Lower layers contain more nodes and provide more detailed exploration.

The search starts at a higher layer, navigates toward a promising region, then moves down toward the bottom layer to refine the search.

[How does HNSW work? :: Luke Salamone's Blog](https://images.openai.com/static-rsc-4/ibJ_fECbljsbzmqKIqevBkigRY86IFcRGGeVZ38NzXZkD827ZoZS_PFiyuEPEjjEiIDYklgJ3AyfXtiL1IqTaVG-KHhkW4dORWbuCdhUkgptDBbScqlr5ny5XRTJO6lSUSSlkYJ74koWL85-pQTTZe981drn7L6AqPN7lMUDosA?purpose=inline)

[ANN Search Explained | Cloud | Zilliz Cloud Developer Hub](https://images.openai.com/static-rsc-4/r-b6eh1Pea3Vu27trZ8GHN5rEHNGiUf25s29GzMU8p4iBM5z2xwZAaRFbJ3E8PJWPUQLOHHmcypDZ9vyqAd_htjKbTJgYD7wLEZIhoI86okO2ilqZ3A1vQ0ldEGF2H5zc4CpnYPpVdciZWCs-hgVwOm1ytq4RKmsht9okyKUH54?purpose=inline)

[How hnsw algorithms boost search performance](https://images.openai.com/static-rsc-4/7s2WY29yai9UKJ0i2UOo24mMspCxtxytJfDG8yOaSZNrVBn4oTaV1S_QKhUZ2hbW8MKPyKSqP1waNvKz-j2vXH7ON_2l6BLcCRpOTW5V8G89opPgp7-6ouUmmSJPMmab9s7oraQt07U_O3hu24v349EhldYZMG2ImB3AIRvos4g?purpose=inline)

8

### **Why is HNSW popular?**

- High search performance.
- Good retrieval quality in many workloads.
- Flexible search quality tuning.
- Commonly supported by vector databases.

### **HNSW tradeoffs**

| Advantage                     | Tradeoff                                                       |
| ----------------------------- | -------------------------------------------------------------- |
| Fast retrieval                | Memory overhead                                                |
| High recall in many workloads | Index building can be expensive                                |
| Flexible search tuning        | Tuning complexity                                              |
| Good for many online searches | Updates and deletions may introduce operational considerations |

### **Senior follow-up: What HNSW parameters do you know?**

Common parameters include:

| Parameter         | Purpose                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `M`               | Controls graph connectivity, affecting index size, memory and search quality                     |
| `ef_construction` | Controls candidate exploration during index construction, affecting build cost and index quality |
| `ef_search`       | Controls candidate exploration during search, affecting recall and latency                       |

Exact behavior, supported parameters and implementation details depend on the database and its HNSW implementation.

## **10. What is IVF?**

**Interview question:** How does IVF work in vector search?

Interview answer:

IVF stands for Inverted File Index.

It partitions vectors into clusters using a clustering technique, commonly k-means during index construction.

During search, the query vector is assigned or compared against cluster centroids, and the algorithm searches selected clusters rather than the entire dataset.

[IVF Index: Clustering-Based Vector Search & Partitioning - Interactive | Michael Brenndoerfer | Michael Brenndoerfer](https://images.openai.com/static-rsc-4/9qRuFpmfqVuqWLzPBL49n8ns2oK1pb0QkswY5urM7HzqtSYUlV2nn_I35GIfnhweX5hH0LPghUniaVHAO_JJDk6A3bYknk1CzIQwOsMy7jh6x51Q-E_tK3CLp1-W_Ump4o2IdDYu4e_vFFV6KH3iQEciJMYRPfkkxKqUJmJrKEg?purpose=inline)

[Speed up PostgreSQL® pgvector queries with indexes](https://images.openai.com/static-rsc-4/ETkU6SPgm_xM37BQYbZ04CM8H_MaNBeCRqjkEmQaYJ_6DPACi5Ej7CjJ8u8lTFMsVB0Tdes4IHSewxMAMw5B08Wf-o9kghTscDxzwR97XrPk-Uem92U58MheI9__p56SvhHUzae-0zZ_NjLla_hxmvIXN_psH2NXX-LLF02NqwE?purpose=inline)

[Retrieval Augmented Generation (RAG) 08: Advanced Indexing Methods for Vector Search | by Yashwanth S | Medium](https://images.openai.com/static-rsc-4/kGNWv56ZhhmdpUpdoXfXU8bpleVB9jwYJ3IxSTBXeqeb8eB7Jz25I0Yes6c77kH4cMfDuPqBUAOA7g6wSeaC9ucEWZN3H78VjJDha6yZ3FDVWcbAFAtlJhQKTZ5MG3ZSO24fn7b6mMw_ICCQO3SkfuG137VhbmmEXNEzBeLuwTQ?purpose=inline)

8

### **Simplified process**

```mermaid
flowchart TD
    A["Millions of vectors"] --> B["Build clusters"]
    B --> C["Cluster 1"]
    B --> D["Cluster 2"]
    B --> E["Cluster 3"]
    F["Query vector"] --> G["Find relevant clusters"]
    G --> H["Search selected clusters"]
    H --> I["Return nearest candidates"]
```

### **IVF vs HNSW**

|                            | IVF                              | HNSW                          |
| -------------------------- | -------------------------------- | ----------------------------- |
| Structure                  | Clusters/partitions              | Graph                         |
| Search                     | Search selected clusters         | Navigate graph                |
| Tuning                     | Number of clusters, probes       | M, ef_search, ef_construction |
| Tradeoffs                  | Search coverage vs speed         | Recall, latency and memory    |
| Operational considerations | Clustering and index maintenance | Graph maintenance and memory  |

### **Senior follow-up: Which would you choose?**

I would first understand the dataset size, latency target, memory constraints, update frequency, filter patterns, and quality requirements.

I would benchmark the candidate indexes against realistic workloads instead of choosing based only on popularity.

## **11. How would you store embeddings in PostgreSQL using pgvector?**

**Interview question:** Can we store vectors in PostgreSQL instead of using a dedicated vector database?

Interview answer:

Yes. PostgreSQL with the pgvector extension supports vector storage and similarity search.

This is useful when an application already uses PostgreSQL and wants to avoid introducing an additional infrastructure component.

For example, we can store:

- Product information.
- Document information.
- Embeddings.
- Tenant information.
- Metadata.
- Relationships with existing application entities.

### **Example schema**

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE product_embeddings (
    id BIGSERIAL PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    content TEXT NOT NULL,
    embedding VECTOR(1536)
);
```

The dimension shown is an example; it must match the selected embedding model and configuration.

### **Insert a vector**

```sql
INSERT INTO product_embeddings (
    tenant_id,
    product_id,
    content,
    embedding
)
VALUES (
    10,
    200,
    'Nike running shoes',
    '[0.12, 0.23, 0.45, ...]'
);
```

### **Similarity search**

Using cosine distance:

```sql
SELECT
    product_id,
    content,
    embedding <=> '[0.12, 0.23, 0.44, ...]'::vector
        AS distance
FROM product_embeddings
WHERE tenant_id = 10
ORDER BY distance ASC
LIMIT 10;
```

The `<=>` operator in pgvector calculates cosine distance. Smaller distances indicate closer vectors under this metric.

### **Create a vector index**

Example using HNSW and cosine distance:

```sql
CREATE INDEX product_embeddings_hnsw_idx
ON product_embeddings
USING hnsw (embedding vector_cosine_ops);
```

### **Why might I choose pgvector?**

- I already have PostgreSQL.
- I want relational data and vectors together.
- I want transactional integration with application data.
- My current workload fits PostgreSQL's performance and operational characteristics.
- I want to minimize infrastructure complexity.

### **When might I choose a dedicated vector database?**

- My workload requires specialized vector-search capabilities.
- I need scale or throughput beyond my current PostgreSQL design.
- I need specific indexing or filtering capabilities.
- My operational and performance benchmarks show a dedicated system is better.
- My architecture benefits from independently scaling vector retrieval.

Senior answer: I wouldn't introduce a dedicated vector database by default. I'd start with pgvector if it meets the workload and migrate when measurable requirements justify it.

## **12. How do we use metadata filtering in vector search?**

**Interview question:** Can we filter vectors by business fields such as tenant, category or price?

Interview answer:

Yes. Most vector retrieval systems support metadata filtering, allowing us to combine similarity search with structured conditions.

For example, in an e-commerce application, the user may search:

> Find comfortable running shoes under $100.

The application might apply:

- Semantic similarity to "comfortable running shoes".
- Category filter = shoes.
- Price less than 100.
- Tenant ID.
- Availability = in stock.

Conceptually:

```sql
SELECT
    product_id,
    content
FROM product_embeddings
WHERE tenant_id = 10
  AND category_id = 5
  AND price < 100
  AND in_stock = TRUE
ORDER BY embedding <=> $1
LIMIT 10;
```

### **Why is filtering important?**

Without filtering, the system could retrieve semantically relevant but invalid products.

For example:

```plaintext
Query:
"Running shoes under $100"
```

Potential results:

| Product            | Semantic relevance | Business filter     |
| ------------------ | ------------------ | ------------------- |
| Running shoes $80  | High               | Valid               |
| Running shoes $150 | High               | Invalid             |
| Running socks $20  | Medium             | Invalid category    |
| Hiking shoes $90   | Medium             | Depends on category |

Semantic relevance is only one component of a search system.

### **Senior follow-up: How would you handle multi-tenancy?**

I would enforce tenant isolation at the retrieval layer and through the application's authorization design.

- Include tenant identifiers in the index or metadata.
- Ensure tenant filters are always applied.
- Avoid relying on the model to enforce access restrictions.
- Validate tenant ownership in backend code.
- Consider separate collections or indexes where justified by isolation, scale or operational requirements.
- Test cross-tenant access explicitly.

Tenant isolation is a security boundary, not an optional search filter.

## **13. How do we update and delete embeddings?**

**Interview question:** What happens when a document or product changes? How do we update its embedding?

Interview answer:

When the source data changes, the embedding may become outdated. We need an indexing pipeline that keeps embeddings synchronized with the source data.

For example:

```mermaid
flowchart TD
    A["Product updated"] --> B["Detect change"]
    B --> C["Generate new embedding"]
    C --> D["Update vector record"]
    D --> E["Search uses updated vector"]
```

### **Possible architecture**

1. Product updated in PostgreSQL.
2. Publish an event through an outbox or another reliable mechanism.
3. Worker receives the event.
4. Worker loads the latest product data.
5. Worker generates an embedding.
6. Worker updates the vector record.
7. Worker marks the indexing operation as completed.

### **Why not generate embeddings inside the product update request?**

Generating embeddings synchronously in the main request could introduce:

- Higher request latency.
- Provider dependency.
- Failures during product updates.
- Rate limiting.
- Increased cost.
- Reduced throughput.

For many workloads, I would use asynchronous indexing.

### **What about deleted products?**

When a product is deleted, we must remove its vector or mark it unavailable so it cannot appear in search results.

The system should also account for:

- Failed deletion events.
- Retries.
- Duplicate events.
- Event ordering.
- Reconciliation.
- Stale vectors.
- Idempotency.

Senior follow-up: I'd design the indexing process to be eventually consistent, with retries and reconciliation. Search must still enforce current product visibility and authorization so stale vectors cannot expose inaccessible records.

## **14. How do we reduce embedding generation costs?**

**Interview question:** How would you optimize the cost of generating embeddings?

Interview answer:

I would optimize the indexing pipeline before scaling the embedding service.

Strategies include:

- Batch requests where supported.
- Generate embeddings only for changed content.
- Avoid duplicate embedding generation.
- Cache embeddings for identical inputs when appropriate.
- Use smaller or cheaper models if evaluation shows acceptable quality.
- Track token usage.
- Avoid unnecessary text in the embedding input.
- Process asynchronously.
- Implement retry policies and rate limiting.
- Monitor throughput and cost per indexed item.

### **Example**

Suppose an e-commerce catalog contains one million products.

If we re-embed every product whenever a single product changes, this is inefficient.

Instead:

```plaintext
Product 1 updated
       |
       v
Generate embedding for Product 1 only
       |
       v
Update Product 1 vector
```

### **Senior follow-up: How do you prevent duplicate work?**

I might use:

- A content hash.
- Product ID + embedding model version.
- Idempotent indexing operations.
- A durable job queue.
- Unique constraints.
- Job deduplication.

For example, an embedding cache key could conceptually be:

```plaintext
hash(
    model_version +
    normalized_content +
    embedding_configuration
)
```

The key should include all configuration that materially affects the resulting embedding.

## **15. How do you evaluate embedding search quality?**

**Interview question:** How do you know whether your embedding search is actually good?

Interview answer:

I wouldn't evaluate embedding quality based only on whether vectors appear close together.

I would create a representative dataset of real search queries and their expected relevant documents, then measure retrieval quality.

For example:

| Query                               | Expected relevant documents |
| ----------------------------------- | --------------------------- |
| Best laptop for backend development | Laptop A, B, C              |
| Shoes for running                   | Product X, Y                |
| How to reset my password            | Article 1, Article 3        |

Then I would evaluate metrics such as:

| Metric       | Purpose                                                            |
| ------------ | ------------------------------------------------------------------ |
| Recall\@K    | How many relevant items are retrieved within the top K?            |
| Precision\@K | How many retrieved items are relevant within the top K?            |
| MRR          | How high is the first relevant result?                             |
| NDCG\@K      | How well are ranked results ordered, considering graded relevance? |
| Latency      | How long does retrieval take?                                      |
| Throughput   | How many queries can the system process?                           |

### **Example: Recall\@5**

Suppose a query has 4 relevant documents.

Our search retrieves 3 of them within the top 5 results.

$$
Recall@5=\frac{3}{4}=75\%
$$

### **Example: Precision\@5**

Suppose 3 of the 5 retrieved results are relevant.

$$
Precision@5=\frac{3}{5}=60\%
$$

I would evaluate both relevance and system performance. A fast search engine that retrieves irrelevant results is not useful, and a highly accurate search engine with unacceptable latency may also fail the product requirements.

# **Phase 4 — Interview revision**

# **Embeddings & Vector Databases**

15 interview topics covered

- What is an embedding?
- How embedding models generate representations
- Embedding dimensions
- Model compatibility and migration
- Cosine similarity, dot product and Euclidean distance
- Vector databases
- Embedding model vs vector database
- ANN and recall
- HNSW
- IVF
- pgvector
- Metadata filtering and multi-tenancy
- Updating and deleting embeddings
- Embedding cost optimization
- Search quality evaluation

## **What you should be able to answer without memorizing**

1. Why do we use embeddings instead of keyword search alone?
2. What happens when a query is converted into a vector?
3. Why does embedding dimension affect storage?
4. Why should query and document embeddings use compatible models?
5. What is cosine similarity?
6. What is the difference between similarity and distance?
7. Why do we need ANN?
8. How does HNSW work conceptually?
9. What is IVF?
10. Why would you choose pgvector over a dedicated vector database?
11. How would you design vector search for a multi-tenant application?
12. How would you synchronize embeddings with changing product data?
13. How would you evaluate retrieval quality?
14. How would you optimize embedding costs?

Phase 4 is covered. The next phase is Phase 5 — RAG (Retrieval-Augmented Generation), where we combine these concepts to build AI applications that answer questions using our own data.

When you're ready, say **Next**.