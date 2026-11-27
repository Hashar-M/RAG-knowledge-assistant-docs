# Chapter 3: Vector Search at Scale and the Two Pipelines

| | |
|---|---|
| **Chapter** | 3 of 29 (Phase 0: RAG fundamentals) |
| **Estimated time** | 3 hours (Session A about 1.5h: vector search and architecture. Session B about 1.5h: write the diagrams, ADR and failure-mode list) |
| **Prerequisites** | Chapters 1 and 2: RAG, embeddings, vectors and cosine similarity. No running Elasticsearch cluster is needed. |
| **Skill-gap tags** | SD (system design), COM (communication) |
| **Versions assumed** | Architecture only; no product version is pinned here. Chapter 4 chooses and records the Java, Spring Boot, Spring AI and Elasticsearch versions in `docs/versions.md`. |

---

## 1. Goal

After this chapter you can:

1. Explain why comparing a query vector to every stored vector stops scaling, and how approximate nearest-neighbour (ANN) search makes the work manageable.
2. Describe HNSW (Hierarchical Navigable Small World) as a graph-based search index, and explain its speed/recall/memory trade-offs without claiming that approximate search is exact.
3. Draw and explain the **ingestion pipeline** and **query pipeline**, including where embeddings, Elasticsearch and the language model are used.
4. Make and defend a provisional vector-store decision for this project by comparing Elasticsearch, PostgreSQL with pgvector, and a dedicated vector database.
5. Name the likely failure modes in each pipeline and a practical way to detect or recover from them.

**Deliverable:** `docs/architecture-v0.md` with the first Mermaid diagrams, a short ADR comparing vector-store options, and failure modes for both pipelines. This is a design checkpoint, not production code. Chapter 4 will test the assumptions when the actual stack is selected.

---

## 2. The simple idea

Chapter 2 ranked ten sentences by calculating the similarity between the query vector and every stored vector. That is **exact brute-force search**. It is easy to understand and gives the exact nearest neighbours, but the work grows with both the number of vectors and their dimensions.

For a small collection, scanning everything is often the best choice: it is simple, predictable and fast enough. For millions of vectors, repeatedly comparing the query with every vector can use too much CPU and time. An **approximate nearest-neighbour** index spends extra work while data is being indexed so that a later query can visit a small, promising part of the collection instead of scanning all of it.

Our project needs more than a fast vector lookup. It needs two connected workflows:

- **Ingestion pipeline:** acquire and normalize source documents, split them into chunks, embed those chunks and index them.
- **Query pipeline:** accept a question, embed it, retrieve relevant chunks, and give selected evidence to the language model to produce an answer.

Keeping these pipelines separate makes the system easier to reason about. A document can be re-indexed without a user asking a question, and a query can be served without reparsing every source document.

---

## 3. Concepts, step by step

### 3.1 Exact kNN and why it gets expensive

**k-nearest neighbours (kNN)** means finding the `k` stored vectors most similar to a query vector. With an exact scan, the search system computes a distance or similarity for every vector and returns the best `k`.

If there are `N` vectors and each has `D` dimensions, the comparison work is roughly proportional to `N × D`. At `N = 10,000` and `D = 1,536`, that is about 15 million dimension-level comparisons for one query. At `N = 10,000,000`, it is about 15 billion. The exact cost depends on hardware, implementation, caching, filters and concurrency, but the growth explains why a full scan becomes expensive.

Vector storage also adds up. A 1,536-dimensional vector stored as 32-bit floats takes:

```
1,536 dimensions × 4 bytes = 6,144 bytes (about 6 KiB) per vector
```

So one million such vectors need about **6.1 GB for raw vector values alone**. This excludes text, metadata, document IDs, index structures, replicas, operating-system overhead and temporary indexing memory. Ten million vectors need about 61 GB for raw values alone.

These are planning estimates, not a cluster-sizing recipe. Actual mappings and storage formats can use different representations. Measure a representative index before choosing hardware.

### 3.2 ANN: trade a little certainty for speed

An **approximate nearest-neighbour (ANN)** search aims to find vectors that are very close to the exact top results, without necessarily examining every vector. ANN returns an approximation: it can miss a true neighbour or return a slightly less similar one.

This makes ANN a product trade-off, not a magic optimization:

| Search approach | Strength | Cost or risk |
|---|---|---|
| Exact scan | Exact ranking for the searched set; simple baseline | Work grows with all vectors searched |
| ANN index | Can avoid examining most vectors; useful at large scale | Approximate results; index consumes resources and tuning affects recall and latency |

Use exact search as a baseline when the data set is small enough. As the corpus grows, compare ANN against that baseline on representative questions. Chapter 10 adds a golden set and retrieval metrics so later tuning is measured rather than guessed.

Two useful terms:

- **Recall@k:** of the exact top `k` results, what fraction did ANN also return in its top `k`?
- **Latency:** how long a search takes, often reported at percentiles such as p50 and p95. Averages can hide slow requests.

Raising recall often requires more search work. The right setting depends on the corpus, filters, hardware, concurrency and acceptable response time. Do not select it from a single attractive demo query.

### 3.3 HNSW in plain language

**HNSW** stands for **Hierarchical Navigable Small World**. It is a graph-based ANN method. Each vector becomes a node connected to selected nearby nodes. The graph has layers: higher layers are sparse and help the search move quickly across the space; lower layers are denser and help refine the result near the query.

At query time, the algorithm starts at an entry point, follows graph edges toward vectors that look closer to the query, descends through layers, and explores a bounded set of candidates. It does not need to compare the query with every vector.

An analogy: to find a street in an unfamiliar city, start with a highway map, choose the right region, then use smaller roads. A brute-force search is like checking every street in every city.

Important consequences:

- **Search gets faster by avoiding work**, but an unvisited node might have been a better match. Results are therefore approximate.
- **The graph takes memory** beyond the raw vector values. More connections can improve navigation but increase index size and build work.
- **Indexing takes work too.** Building and updating a graph costs CPU and memory; bulk ingestion should be sized and monitored.
- **Parameters are not interchangeable across products.** Names, defaults and supported controls differ. Elasticsearch exposes search and indexing controls for its vector search implementation; verify exact behavior against the version selected in Chapter 4.

Some HNSW implementations expose parameters such as the number of graph connections and the amount of candidate exploration during indexing or search. A larger search candidate budget can improve recall while increasing query latency. Treat those values as measured tuning knobs, not universal constants.

### 3.4 Shards, filters and top-k

At larger corpus sizes, a search engine may split an index into **shards**. A query can be sent to multiple shards, each returns local candidates, and the coordinating layer merges results into a final ranking. Shards allow work and storage to be distributed, but too many shards add coordination overhead and consume resources. A replica can add capacity and resilience, but also uses storage and memory.

Metadata filters matter. A query may need to retrieve only documents for a particular product or version. If the system finds globally similar vectors and filters them afterward, relevant in-scope documents may be crowded out by out-of-scope candidates. Where supported, apply filters as part of the vector search so the search operates over the eligible set. Confirm the behavior for the chosen Elasticsearch version and query form; filter behavior and performance are implementation-specific.

The number of candidates gathered per shard and the final `k` are related but distinct concerns. If too few candidates are considered, a globally good result can be missed during merging. More candidates can improve the result but cost more work. Later, use the golden set to evaluate retrieval quality with the same filters your application will actually use.

### 3.5 What "at scale" means for this project

The first corpus is only about 40–50 source files and will produce a modest number of chunks. That is not a reason to build a distributed architecture on day one. It is a useful starting point for a design that can be measured as the corpus grows.

The more useful scale questions are:

- How many **chunks** will exist after chunking, not just how many source files?
- What are the vector dimension and embedding model? A model change may change dimensions and require a new index.
- How many documents change per day, and how quickly must updates appear in search?
- What are the expected query rate, concurrency and latency target?
- How many replicas, environments and retained index versions must be stored?
- What recall is acceptable for the target use cases, and how will it be measured?

For our learning project, start with one local Elasticsearch node and a small corpus. Keep chunk metadata and index versioning in mind, but defer cluster sizing and tuning until measurements justify them.

### 3.6 The ingestion pipeline

The ingestion pipeline is a **write path**. It prepares knowledge so the query path can search it later:

1. **Acquire:** fetch or read a source document from the selected corpus.
2. **Normalize:** parse its format into clean text and metadata such as title, product, source URL and license.
3. **Chunk:** divide the text into bounded passages, preferably preserving useful heading context.
4. **Embed:** call the embedding model for each chunk, ideally in batches.
5. **Index:** store chunk text, metadata and vector in Elasticsearch.
6. **Report:** record success or failure so that a partial run is visible and can be retried.

For the first version, this can be a command run by a developer. It does not need Kafka, PostgreSQL or Spring Batch. Those arrive later in the curriculum to teach production patterns, not because the starter corpus requires them.

### 3.7 The query pipeline

The query pipeline is a **read path**. It retrieves evidence and generates a response:

1. **Accept:** validate the question and any allowed filters.
2. **Embed:** convert the question into a vector using the same embedding model and vector dimensions as ingestion.
3. **Retrieve:** search the indexed chunks, applying relevant filters and selecting the top candidates.
4. **Prepare evidence:** optionally rerank or trim candidates, then assemble the passages and source metadata for the prompt.
5. **Generate:** call the chat model with the question and retrieved evidence.
6. **Return:** provide the answer and source references; later chapters add citations and an explicit "I don't know" path.

The query path has a user-facing latency budget. Embedding, retrieval, any reranking, and generation all contribute. A fast vector search does not guarantee a fast answer if the model call dominates latency.

### 3.8 The embedding model is a contract between the pipelines

Ingestion and query must use compatible embeddings. In practice, the model, dimensions and any relevant preprocessing must match. If ingestion used one embedding model and query uses an incompatible one, the vectors may not be meaningfully comparable even if their arrays happen to have the same length.

Treat an embedding-model change as a data/index migration:

1. Record the model and dimensions in configuration and index metadata.
2. Create a new versioned index rather than silently mixing incompatible vectors.
3. Re-embed the corpus.
4. Validate retrieval against the evaluation set.
5. Switch the read alias only after the new index is ready, with a rollback path.

Chapter 19 later builds the safe full-reindex workflow. For now, note this constraint in the architecture.

### 3.9 Why Elasticsearch is the provisional choice

The project corpus includes Elasticsearch documentation as well as Spring, Kafka and Kubernetes documentation. Elasticsearch is a plausible fit because this project will need vector retrieval and will soon compare it with keyword search, filters and hybrid retrieval. It also gives us one search system to operate and learn.

This is a **provisional decision**, not a claim that Elasticsearch is always the best vector database. Chapter 11 will check the required feature set and license tier for hybrid search. Chapter 4 will verify the exact deployment and client support before code is built.

---

## 4. Architecture diagrams

### 4.1 The two pipelines

```mermaid
flowchart LR
  subgraph ING["Ingestion pipeline — prepare searchable knowledge"]
    SRC["Documentation sources"] --> ACQ["Acquire"]
    ACQ --> PARSE["Parse and normalize<br/>text + metadata"]
    PARSE --> CHUNK["Split into chunks"]
    CHUNK --> EMBED["Embedding model"]
    EMBED --> INDEX["Elasticsearch index<br/>text + metadata + vector"]
    INDEX --> STATUS["Run status and errors"]
  end

  subgraph QUERY["Query pipeline — find evidence and answer"]
    USER["User question + filters"] --> API["Spring Boot API"]
    API --> QEMBED["Embedding model"]
    QEMBED --> SEARCH["Elasticsearch<br/>filtered vector search"]
    INDEX -. "indexed chunks" .-> SEARCH
    SEARCH --> CONTEXT["Top chunks + source metadata"]
    CONTEXT --> CHAT["Chat model"]
    API --> CHAT
    CHAT --> RESPONSE["Answer + sources"]
  end
```

The diagram shows logical responsibilities, not a promise that every component runs as a separate service. In the first implementation, the Spring Boot app can initiate embedding and index operations while Elasticsearch and model providers are external dependencies.

### 4.2 Ingestion sequence

```mermaid
sequenceDiagram
  participant Run as Ingestion command
  participant Src as Documentation source
  participant Parse as Parser and chunker
  participant Embed as Embedding model
  participant ES as Elasticsearch
  Run->>Src: Read selected documents
  Src-->>Run: Document content and source information
  Run->>Parse: Normalize and split into chunks
  Parse-->>Run: Chunks with metadata
  Run->>Embed: Embed a batch of chunks
  Embed-->>Run: One vector per chunk
  Run->>ES: Bulk index text, metadata and vectors
  ES-->>Run: Per-item indexing results
  Run->>Run: Report counts and failures
```

### 4.3 Query sequence

```mermaid
sequenceDiagram
  participant User
  participant API as Spring Boot API
  participant Embed as Embedding model
  participant ES as Elasticsearch
  participant LLM as Chat model
  User->>API: Question and permitted filters
  API->>Embed: Embed question
  Embed-->>API: Query vector
  API->>ES: Filtered vector search, top candidates
  ES-->>API: Ranked chunks and metadata
  API->>LLM: Question plus selected evidence
  LLM-->>API: Draft answer
  API-->>User: Answer and source references
```

---

## 5. Hands-on: create `docs/architecture-v0.md`

This is a writing and diagramming exercise. Do not install Elasticsearch or write application code yet; Chapter 4 will turn the chosen architecture into a running project.

### Step 1: Create the folder

From the project root:

```bash
mkdir -p docs
```

Create `docs/architecture-v0.md`. Use the following outline as a starting point. Replace the bracketed prompts with your own short explanations.

```markdown
# RAG Knowledge Assistant — Architecture v0

## Scope and assumptions

- Corpus: selected Spring Boot, Spring AI, Kafka, Elasticsearch and Kubernetes docs.
- First corpus size: about 40–50 source files; actual chunk count is not known yet.
- First deployment: local application and a single-node Elasticsearch for learning.
- Embeddings: one configured model used by both ingestion and query.
- [Add what this version explicitly does not cover.]

## Ingestion pipeline

[Paste and adapt the ingestion portion of the Mermaid diagram from Chapter 3.]

1. Acquire and normalize source documents with metadata.
2. Split documents into chunks.
3. Embed chunks in batches.
4. Bulk-index chunks, metadata and vectors.
5. Report item-level failures; retry safely.

## Query pipeline

[Paste and adapt the query portion of the Mermaid diagram from Chapter 3.]

1. Validate question and allowed filters.
2. Embed the question with the ingestion-compatible model.
3. Retrieve filtered candidates from Elasticsearch.
4. Build evidence for the chat model.
5. Return an answer with source references.

## Decision record: vector search store

### Context

[State what this project needs now and what it expects to learn later.]

### Options considered

| Option | Advantages for this project | Costs and risks |
|---|---|---|
| Elasticsearch | [Fill in] | [Fill in] |
| PostgreSQL + pgvector | [Fill in] | [Fill in] |
| Dedicated vector database | [Fill in] | [Fill in] |

### Decision

**Provisional choice: Elasticsearch.**

[Explain why this is a reasonable fit for this corpus and learning plan.
Name at least one reason this decision might change.]

### Consequences and revisit triggers

- [Record the operational cost or trade-off accepted.]
- [Record the feature/license assumption to verify in Chapter 11.]
- Revisit if [a measurable requirement or constraint changes].

## Failure modes and responses

| Pipeline | Failure mode | Detection or response |
|---|---|---|
| Ingestion | [Fill in at least four rows] | |
| Query | [Fill in at least four rows] | |

## Open questions for Chapter 4

- Verify the chosen Elasticsearch version, vector mapping and client support.
- [Add questions that need a running stack or measured result.]
```

### Step 2: Complete the ADR comparison

Use this guidance to make the comparison specific to this project:

| Option | Advantages to consider | Costs and risks to consider |
|---|---|---|
| **Elasticsearch** | Vector search plus established text search and metadata filtering; relevant because the curriculum plans hybrid search; one search engine to learn for this corpus. | More operational surface than an embedded library; memory and index sizing; deployment and feature availability may depend on version or license tier. |
| **PostgreSQL + pgvector** | Familiar relational storage; can keep document registry and application data close to vectors; supports vector similarity search. | Vector index and query behavior must meet retrieval and filtering needs; combining keyword and vector ranking may take extra design; a relational database is not automatically operationally simpler at every scale. |
| **Dedicated vector database** | Purpose-built vector workflows and potentially managed operations; may offer useful vector-specific scaling controls. | Adds another system and integration; feature, filter, hybrid-search and backup behavior must be verified; cost and vendor dependence may not be justified for a small learning corpus. |

Do not write "X scales infinitely" or "Y is always faster." Performance depends on configuration, data, query mix and hardware. A good ADR records why an option fits the current constraints, what evidence is missing, and what observation would make you revisit it.

The recommended provisional choice is Elasticsearch because it lines up with this project's corpus and later hybrid-search learning goals. That is a curriculum decision, not a benchmark result. If you have an existing PostgreSQL environment or a different operational constraint, record that evidence and explain a different decision.

### Step 3: Draw both flows

Copy the Mermaid diagrams from section 4 into the architecture document and simplify or label them as you see fit. The diagrams should make these boundaries clear:

- Source parsing, chunking and embedding happen before a user query.
- Ingestion and query share the embedding-model contract and Elasticsearch index.
- The chat model generates an answer after retrieval; it is not the vector database.
- Source metadata travels with chunks so a later answer can point back to documents.

### Step 4: Write failure modes for both pipelines

Write at least four distinct failure modes per pipeline. Avoid generic entries like "something goes wrong." State the visible symptom and an appropriate detection or recovery.

Examples to choose from and expand:

| Pipeline | Failure mode | Detection or response |
|---|---|---|
| Ingestion | Embedding provider times out halfway through a batch. | Record failed items; retry with bounded backoff; make indexing idempotent so retries do not duplicate chunks. |
| Ingestion | A chunk is indexed with missing or malformed metadata. | Validate required fields before indexing; report rejected items and test the normalized document contract. |
| Ingestion | The process stops after some bulk items fail. | Inspect per-item bulk results; do not report the whole run as successful just because the HTTP request completed. |
| Ingestion | New embedding dimensions do not match the existing index mapping. | Fail visibly before indexing; create a new versioned index and re-embed instead of mixing vectors. |
| Query | The embedding service is unavailable or rate-limits requests. | Return an explicit service error; apply a bounded timeout and retry policy rather than silently searching with a missing vector. |
| Query | ANN misses a relevant chunk or filters leave too few candidates. | Measure recall on representative filtered questions; inspect retrieved chunks and tune candidate/search settings based on the evaluation set. |
| Query | Retrieval returns no useful evidence. | Do not imply that the LLM has verified facts; later add a relevance threshold and a clear refusal path (Chapter 13). |
| Query | The chat model times out after successful retrieval. | Apply a bounded timeout; log retrieval separately so the failure can be distinguished from search failure. |

Your response column should describe what the first version can actually do. Mark features that are planned for later rather than implying they already exist.

### Step 5: Review the document

Before calling the deliverable complete, check:

- Both diagrams are valid Mermaid and distinguish ingestion from query.
- The ADR compares all three options and states a decision plus a revisit trigger.
- Failure modes cover both pipelines and include visible detection or response.
- Assumptions are labelled as assumptions, not measured performance claims.
- Open questions for Chapter 4 are concrete and testable.

---

## 6. Production notes

- **ANN is not a quality guarantee.** Tune against an evaluation set that resembles real queries and filters. Measure both retrieval quality and latency.
- **The embedding model is part of the index contract.** Store model identity and dimensions with the index/run metadata. Plan re-embedding when the model changes.
- **Chunk count drives vector count.** A small document collection can expand substantially after chunking and overlap. Measure chunk counts and token sizes before estimating storage.
- **Ingestion should be repeatable.** Stable chunk IDs and per-item results help safely retry interrupted or partially failed runs. Chapter 8 implements this.
- **Keep the first design boring.** The initial corpus does not justify Kafka, a distributed cluster or an elaborate orchestration layer. Learn those technologies in the chapters that explicitly introduce them.
- **Separate retrieval from generation in telemetry.** If an answer is poor, you need to know whether the wrong evidence was retrieved or the model used good evidence badly.
- **Do not hard-code an assumption about paid features.** Verify the chosen Elasticsearch version and license tier for the hybrid-search functionality in Chapter 11 before promising it.

---

## 7. Common mistakes

1. **Calling ANN exact search.** ANN aims for close neighbours efficiently; measure what it misses.
2. **Assuming vector count equals document count.** A single source document usually becomes many chunk vectors.
3. **Counting only vector bytes.** Text, metadata, graph structures, replicas and temporary indexing resources also consume storage or memory.
4. **Using different embedding models on the two paths.** The query vector must be compatible with indexed vectors.
5. **Treating filters as an afterthought.** Product, version and permission filters can change which results are eligible; design and evaluate filtered retrieval.
6. **Letting the model call hide retrieval failures.** Log and inspect retrieved chunk IDs, scores and sources separately from the generated answer.
7. **Choosing a database by an unverified performance claim.** State current requirements and revisit the choice with measured evidence.
8. **Building the future architecture before the first index exists.** A single-node local setup is sufficient for the next chapters.

---

## 8. Checkpoint

You are ready for Chapter 4 when `docs/architecture-v0.md`:

- explains the approximate-search trade-off in your own words;
- contains ingestion and query diagrams with the embedding-model and Elasticsearch boundaries;
- compares Elasticsearch, PostgreSQL + pgvector and a dedicated vector database;
- records a provisional decision and at least one revisit trigger;
- lists at least four meaningful failure modes for each pipeline with detection or response;
- identifies the assumptions Chapter 4 must verify.

### Answer key: a defensible short explanation

> A brute-force vector scan compares a query with every stored vector, so its work grows with the corpus. HNSW builds a navigable graph that lets ANN search examine a promising subset instead, trading some exactness and extra index memory/build work for lower query work. This project provisionally uses Elasticsearch because it matches the planned corpus and later hybrid-search learning goals, not because it has been benchmarked as universally superior. Ingestion prepares and indexes chunks; the query pipeline embeds a question, retrieves eligible chunks and sends evidence to the chat model.

---

## 9. Interview and portfolio angle

A concise design explanation:

> "I separated RAG into a write path and a read path. Ingestion normalizes documents, chunks and embeds them, then indexes the text, metadata and vectors. At query time I embed the question, retrieve filtered candidates and give selected evidence to the language model. For a small corpus exact vector comparison is a useful baseline; at larger scale an ANN index such as HNSW reduces search work by exploring a graph, trading some recall and extra index resources for speed. I chose Elasticsearch provisionally because this project also needs text search and plans to evaluate hybrid retrieval. I will validate the decision and tune retrieval on a golden set rather than claim a benchmark I have not run."

This is a stronger portfolio statement than "I used a vector database" because it explains the data flow, trade-off, decision criteria and how you will validate the system.

---

## 10. Summary

- Exact kNN compares the query against every vector; it is straightforward but scales with the full search set.
- ANN methods such as HNSW use an index to search a promising subset, trading exactness and additional index resources for speed.
- Scale depends on chunks, dimensions, filters, query rate, latency goals, replicas and operational constraints—not just document count.
- Ingestion prepares and indexes evidence; the query pipeline retrieves that evidence and asks the language model to answer.
- The same compatible embedding model must be used across both pipelines.
- Elasticsearch is the provisional choice for this project; validate feature, version and license assumptions later.

---

## 11. Progress note (paste into `curriculum.md`, section 9)

### Ch 3 — Vector search at scale and the two pipelines

- **Built:** `docs/architecture-v0.md` with ingestion/query diagrams, a vector-store ADR and failure modes.
- **Learned:** [one sentence about exact vs approximate search or the pipeline boundary].
- **Next:** Chapter 4 — choose and pin versions, then stand up the local Elasticsearch-backed project.
