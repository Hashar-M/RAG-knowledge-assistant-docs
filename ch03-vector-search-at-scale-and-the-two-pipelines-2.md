# Chapter 3: Vector Search at Scale and the Two Pipelines

**Chapter number:** 3 of 29 (Phase 0: RAG fundamentals)
**Estimated time:** 3 hours (one weekly session of about 2h reading and experimenting, plus about 1h on the architecture doc)
**Prerequisites:** Chapters 1 and 2 (you know what a chat call, an embedding, and cosine similarity are). Java 11 or newer installed (the hands-on runs as a single source file). No Elasticsearch needed yet; that starts in Chapter 4.
**Versions assumed:** The hands-on code is plain Java SE, so it does not depend on Spring. The Spring Boot 4.1.0 and Spring AI 2.0.0 versions from your Chapter 1 note are unchanged. Elasticsearch is discussed as "8.x or 9.x"; the exact version is pinned in Chapter 4, and any mapping or query names shown here are previews to be verified in Chapter 5.

---

## 1. Goal

After this chapter you can:

1. Explain, with a diagram and in plain words, why searching millions of vectors needs an approximate method, and what you trade away to get speed.
2. Describe how HNSW (the index type most vector search engines use) finds neighbours.
3. Explain why Elasticsearch is a reasonable home for RAG retrieval, and when pgvector or a dedicated vector database would be the better choice.
4. Draw the two RAG pipelines (ingestion and query), name where each one can fail, and say which failures are silent.
5. Write an Architecture Decision Record (ADR) that compares three options and records a decision.

---

## 2. The simple idea

Imagine a library with a million books, and you want the five books most similar in topic to the one in your hand. You could walk every shelf and compare each book (exact, but slow). Or you could use a librarian's trick: group books by topic, and walk only to the few sections most likely to hold your matches (fast, but you might miss a book that was shelved in the wrong place).

Vector search is that trade-off. **Exact search** checks every vector. **Approximate search** checks a small, well-chosen fraction and accepts a tiny chance of missing a true match. RAG systems live or die by how well they manage that trade.

---

## 3. Concepts, step by step

### 3.1 Recap: what we are searching

From Chapter 2, each piece of text becomes a list of numbers (an embedding), for example 384 or 1536 numbers. Two texts about the same idea get vectors that point in similar directions. Cosine similarity measures that angle. A higher score means more similar.

A **query** is also turned into a vector with the same embedding model. Retrieval means: find the stored vectors nearest to the query vector.

Keep one rule in mind for the rest of the course: **the model that embeds the documents and the model that embeds the query must be the same model, with the same settings.** Mixing them is a silent bug (see 3.5).

### 3.2 The cost of exact search

Exact search is called **brute force** or **flat search**. For each query it computes one similarity score per stored vector, then keeps the top k.

- Work per query is roughly `number_of_vectors × dimensions`.
- With 10,000 vectors of 384 dimensions, that is about 3.8 million multiply-adds per query. Fast on a laptop.
- With 50 million chunks of 1536 dimensions, that is about 77 billion multiply-adds per query. Too slow for a user waiting for an answer.

Brute force is also **perfectly accurate**. That makes it useful as a ground truth: later, in Chapter 10, you will compare approximate results against exact results to measure how much accuracy you lost.

### 3.3 Approximate nearest neighbour (ANN) and HNSW

**ANN** means "approximate nearest neighbour." The index is built ahead of time, and queries visit only part of it.

The most common ANN structure today is **HNSW** (Hierarchical Navigable Small World). The name is long; the idea is a subway map.

- **Bottom layer:** every vector is a station, and each station is linked to a few nearby stations.
- **Upper layers:** fewer stations, with longer "express" links between them. Each vector appears in the upper layers with decreasing probability, like a few stations on an express line.
- **Search:** start at a random entry station on the top layer. Hop along express links toward the query until no neighbour is closer. Drop down one layer and repeat. At the bottom layer, examine a small candidate list and return the best k.

The big idea: you never look at most vectors, you only walk toward the query.

```mermaid
flowchart TB
  subgraph Top["Layer 2: few stations, long jumps"]
    T1((A)) --- T2((B))
  end
  subgraph Mid["Layer 1: more stations"]
    M1((A)) --- M2((C)) --- M3((B)) --- M4((D))
  end
  subgraph Bottom["Layer 0: every vector, short links"]
    B1((A)) --- B2((E)) --- B3((C)) --- B4((F)) --- B5((D)) --- B6((G)) --- B7((B))
  end
  Q["Query vector"] -. "enter at A, hop toward query" .-> T1
  T2 -- "drop down" --> M1
  M4 -- "drop down" --> B1
  B6 -- "best k candidates" --> R["Top-k results"]
```

### 3.4 The knobs that control the trade-off

HNSW has settings you will meet in Chapter 5 and tune in Chapter 10. Here they are in plain language. The names below are the common HNSW names; the exact names an engine uses are verified in Chapter 5.

| Setting (name varies by engine) | What it controls | Effect of increasing it |
|---|---|---|
| `M` (links per station) | Connections per vector in the graph | Better recall, more memory, slower index build |
| `ef_construction` | How carefully the graph is built | Better graph quality, slower indexing |
| `num_candidates` (query time, Elasticsearch name) | How many candidates the search explores | Better recall, higher latency |
| `k` | How many results you return | More results, slightly more work |

**Recall** is the key measure: of the true top-k exact results, what fraction did the approximate search return? A recall of 0.95 means you missed about 5% of true neighbours. For RAG this is often acceptable, because the answer usually comes from several chunks, and the golden set in Chapter 10 will tell you whether it is acceptable for your data.

### 3.5 Why the two pipelines matter

A RAG system has two separate flows that share one index:

1. **Ingestion pipeline (offline, write path):** discover documents, parse, chunk, embed, store. Runs when documents change.
2. **Query pipeline (online, read path):** take a user question, embed it, search, build a prompt, call the LLM, return an answer with sources. Runs on every request.

They have different goals. Ingestion cares about correctness, cost and repeatability. Query cares about latency and answer quality. Most beginners only think about the query path, and most real bugs come from the ingestion path.

The two pipelines are linked by one contract: **the same embedding model, the same dimensions, the same similarity metric.** If ingestion used one model and the query used another, the search still returns results. They are just meaningless, and nothing throws an error. This is the most dangerous kind of failure because it looks like "the AI is bad."

```mermaid
flowchart LR
  subgraph Ingest["INGESTION (write path, offline)"]
    S["Source docs<br/>git repos"] --> D["Detect changes"]
    D --> P["Parse to text<br/>+ metadata"]
    P --> C["Chunk"]
    C --> E1["Embed chunks<br/>model M, dims N"]
    E1 --> I["Bulk index<br/>deterministic IDs"]
  end
  I --> IDX[("Vector + text index")]
  subgraph Query["QUERY (read path, online)"]
    Q["User question"] --> E2["Embed question<br/>SAME model M"]
    E2 --> R["Hybrid search<br/>+ filters"]
    R --> PR["Build prompt<br/>with chunks"]
    PR --> L["LLM answer<br/>+ sources"]
  end
  IDX --> R
```

---

## 4. Choosing where the vectors live

This is the core design decision for this chapter. Three realistic options:

| Option | Strengths | Weaknesses |
|---|---|---|
| **Elasticsearch** (ANN via `dense_vector` + HNSW, BM25 text search, filters in one engine) | One engine for keyword search, vector search and filters; you already know Elasticsearch-style operations; hybrid search (Chapter 11) fits naturally; mature ops tooling | Heavier to run than Postgres; some features (for example RRF-based hybrid ranking) depend on the license tier, to be verified in Chapter 11; more memory use for vectors |
| **PostgreSQL + pgvector** | You already run PostgreSQL and Flyway; very simple operations; transactions with your document registry (Chapter 16) are easy; good enough for small corpora | Text search is weaker than Elasticsearch's BM25 and analyzers; filtering with approximate indexes can return fewer results than requested, so you must check the behaviour of your version; scaling and tuning HNSW requires more manual work |
| **Dedicated vector database** (for example Qdrant, Weaviate, Pinecone, Milvus) | Built only for vectors; strong filtered-search features in many products; often simple to start | Another system to deploy, secure, back up and monitor; keyword search is usually weaker or missing; you may need a second engine for BM25, which means two systems to keep in sync |

**Neutral reading:** all three can work for this project. The deciding factor is that this project needs keyword search (BM25) plus vector search plus filters in one query. That combination is exactly what Elasticsearch is built for, and it is the reason the curriculum uses it.

---

## 5. Hands-on

### Step 1: Feel the cost of exact search

Create a folder `ch03-vector-scale` and a file `BruteForceKnn.java`. Java can run a single source file directly with `java File.java` (Java 11 or newer).

```java
import java.util.Arrays;
import java.util.Random;

/**
 * Exact (brute-force) nearest-neighbour search.
 * Every query is compared with every stored vector.
 * Run with: java BruteForceKnn.java
 */
public class BruteForceKnn {

    static final int DIMS = 384;      // typical small embedding size
    static final int DOCS = 10_000;   // number of stored chunk vectors
    static final int QUERIES = 100;   // number of questions to simulate
    static final int K = 5;           // results per query

    public static void main(String[] args) {
        Random rnd = new Random(42);  // fixed seed = repeatable run
        float[][] docs = randomVectors(DOCS, rnd);
        float[][] queries = randomVectors(QUERIES, rnd);

        // Normalise to length 1 so a dot product equals cosine similarity.
        for (float[] v : docs) normalize(v);
        for (float[] v : queries) normalize(v);

        // Warm-up so the JVM compiles the hot loop before we time it.
        for (float[] q : queries) topK(q, docs, K);

        long start = System.nanoTime();
        long checksum = 0;            // prevents the JVM from skipping the work
        for (float[] q : queries) {
            checksum += topK(q, docs, K)[0];
        }
        long ms = (System.nanoTime() - start) / 1_000_000;

        System.out.printf(
            "Exact search: %d queries over %d docs (dim %d): %d ms total, %.2f ms per query (checksum %d)%n",
            QUERIES, DOCS, DIMS, ms, (double) ms / QUERIES, checksum);
    }

    static float[][] randomVectors(int n, Random rnd) {
        float[][] out = new float[n][DIMS];
        for (int i = 0; i < n; i++)
            for (int d = 0; d < DIMS; d++)
                out[i][d] = (float) rnd.nextGaussian();
        return out;
    }

    static void normalize(float[] v) {
        double sum = 0;
        for (float x : v) sum += x * x;
        float norm = (float) Math.sqrt(sum);
        for (int d = 0; d < v.length; d++) v[d] /= norm;
    }

    /** Scores every document, then returns the indexes of the K best. */
    static int[] topK(float[] query, float[][] docs, int k) {
        float[] scores = new float[docs.length];
        for (int i = 0; i < docs.length; i++) {
            float dot = 0;
            for (int d = 0; d < DIMS; d++) dot += query[d] * docs[i][d];
            scores[i] = dot;
        }
        Integer[] order = new Integer[docs.length];
        for (int i = 0; i < order.length; i++) order[i] = i;
        Arrays.sort(order, (a, b) -> Float.compare(scores[b], scores[a]));
        int[] top = new int[k];
        for (int i = 0; i < k; i++) top[i] = order[i];
        return top;
    }
}
```

**Run it:**

```bash
java BruteForceKnn.java
```

**Expected output (your numbers will differ, the pattern should not):**

```
Exact search: 100 queries over 10000 docs (dim 384): 350 ms total, 3.50 ms per query (checksum ...)
```

**What to observe:**

1. Change `DOCS` to `100_000` and run again. Time should grow roughly 10 times. This linear growth is the whole reason ANN exists.
2. Change `DIMS` to `1536` (same as `text-embedding-3-small` from Chapter 2) and run again. Time grows again, roughly with dimensions.
3. The `Integer[]` sort is wasteful on purpose. A real engine uses a bounded heap. Do not optimise it here; the point is to see linear cost.

Write the three timings in your notes. You will reuse them in the ADR.

### Step 2: Write down a recall example by hand

Pick three toy 2-dimensional vectors (you can make them up) and find the true top-1 by hand. Then imagine a graph index that skipped one vector. Write one sentence explaining how that would change the answer. This habit (making the failure concrete) is what the checkpoint asks for.

### Step 3: Create `docs/architecture-v0.md`

In your project (or this chapter's folder for now), create `docs/architecture-v0.md` with the following sections. Keep the file under about 150 lines. Its job is to be the first design record you can show in an interview.

```markdown
# Architecture v0 - Developer Docs Assistant

Status: draft (Chapter 3)
Scope: naive RAG v0.1. Permissions, Kafka, Redis, and Spring Batch come in later chapters.

## 1. Problem
Answer questions about official developer docs (Spring Boot, Spring AI, Kafka,
Elasticsearch, Kubernetes) with citations to the source page.

## 2. Two pipelines
(paste the flowchart from section 3.5 of this chapter, and describe each stage in one line)

## 3. Contracts shared by both pipelines
- Embedding model: <name, decided in Ch 2 notes>, dimensions N
- Similarity: cosine (vectors normalised before indexing)
- Chunk ID: deterministic (doc_id + chunk ordinal + content hash), so re-runs are idempotent
- Metadata on every chunk: product, doc_id, source_url, license, source_commit

## 4. Decision record: where vectors live (ADR-001)
Context: we need keyword search, vector search and filters in one query.
Options: Elasticsearch, PostgreSQL + pgvector, dedicated vector DB.
Decision: Elasticsearch for v0.1.
Consequences: one more service to run (Ch 4 handles this with Docker Compose); hybrid and
  licence-tier questions to be verified in Ch 11; revisit if the corpus stays tiny and
  keyword search is not needed.
Rejected: pgvector (weaker keyword search and filtered ANN behaviour to verify; would
  make hybrid search harder later). Dedicated vector DB (second engine needed for BM25).

## 5. Failure modes
### Ingestion
| Failure | Symptom | Detection | Mitigation |
|---|---|---|---|
| (fill in: parse error, embedding timeout, rate limit, bulk rejection, model change without re-index, duplicate chunks on re-run, cost spike) | | | |

### Query
| Failure | Symptom | Detection | Mitigation |
|---|---|---|---|
| (fill in: empty results, wrong or missing filter, low recall, slow query, LLM timeout, index not refreshed yet, model mismatch) | | | |

## 6. Open questions
- Elasticsearch licence tier for the features we need (Ch 11)
- Elasticsearch docs are CC BY-NC-ND: indexed text stays local, never committed (curriculum section 3.2)
```

Fill in the two failure tables with at least 6 ingestion failures and 6 query failures, using the list in section 6 below as a starting point.

---

## 6. Production notes: what breaks, and how to handle it

### Ingestion pipeline: failure modes

| Failure | What happens | How you notice | Handling |
|---|---|---|---|
| **Parse failure** on one file | One page is missing from the index | Ingestion log shows an error for one `doc_id` | Record the failure per document, continue with the others, and surface a count at the end of the run |
| **Embedding API timeout or rate limit (HTTP 429)** mid-batch | Half the chunks of a document are embedded, half are not | Count of chunks in the index differs from the count of chunks produced | Retry with exponential backoff; write chunks in batches; make the whole document all-or-nothing |
| **Bulk index rejection** (Elasticsearch refuses writes when a node is busy) | Some chunks silently not written if you ignore the response | The bulk response has per-item errors | Always read the per-item result of a bulk call; retry only failed items |
| **Model changed without re-indexing** | Queries return plausible but wrong results | Golden set (Chapter 10) drops; no error | Store the model name and dimensions in the index metadata; refuse to run queries when they differ |
| **Re-running ingestion creates duplicates** | Same text appears twice, and answers cite it twice | Duplicate results in search | Deterministic chunk IDs (`doc_id` + ordinal + hash) so a re-run overwrites instead of appending |
| **Cost surprise** | A large re-embed costs far more than expected | Bill at month end | Estimate tokens before running (Chapter 8 adds a printout); skip unchanged documents (Chapter 17) |
| **Old chunks survive a document deletion** | Answers cite pages that no longer exist | A user reports a broken link | Track `doc_id` per chunk and delete by query (Chapter 17) |

### Query pipeline: failure modes

| Failure | What happens | How you notice | Handling |
|---|---|---|---|
| **Empty results** | No context, the LLM hallucinates | Answers with no citations | Relevance threshold and refusal (Chapter 13) |
| **Low recall from ANN** | Correct chunk exists but is not returned | Golden set hit-rate drops | Increase `num_candidates`; compare with exact search on a sample |
| **Filter mismatch** | `product:"kafka"` filter returns nothing because the stored value is `"Kafka"` | Zero results only when a filter is set | Normalise filter values at ingestion; enum allowed values |
| **Index not yet refreshed** | A document you just indexed is not found for a few seconds | Confusing behaviour in tests | Use an explicit refresh in tests; accept near-real-time in production |
| **Latency spike** | Some queries take seconds | p95 latency metrics (Chapter 24) | Cap candidates, cache query embeddings (Chapter 20), keep index in memory |
| **Prompt too large** | LLM error or truncated answer | LLM error responses | Limit number of chunks and total tokens before calling the model |
| **Embedding of the query fails** | No search at all | Error on `/ask` | Fail fast with a clear message; never silently search with a zero vector |

### Scale notes

Ask yourself what changes at 40 documents, 5,000 documents, and 500,000 chunks. At this project's real size (roughly 40 to 5,000 doc files), brute force is still fast enough and HNSW is a nice-to-have. The reason to learn HNSW now is so that the design in your head already has the right shape when the corpus grows. The curriculum deliberately says that Kafka and Spring Batch are "what I would do at 100× scale," and the same honesty applies here.

---

## 7. Common mistakes

1. **Believing approximate search is "broken" when results differ from exact search.** Some difference is the design. Measure it, do not guess it.
2. **Using a different embedding model for queries.** Symptoms look like "the AI is bad." Always store the model name with the index.
3. **Forgetting to normalise vectors when your metric expects it.** If the metric is cosine or dot product and vectors are not unit length, scores are not comparable.
4. **Assuming a vector database is always the right choice.** For a corpus this size, a relational database or a search engine you already run may be enough.
5. **Counting only the query path.** Ingestion bugs create the wrong data, and no query-side fix can repair wrong data.
6. **Using random chunk IDs.** Every re-run then creates new copies of the same chunks.
7. **Not writing the decision down.** An ADR costs 20 minutes and saves hours of "why did we do this?" later.

---

## 8. Checkpoint

### Questions (answer in your own words, in writing)

1. Why does brute-force search get slower in a straight line as the number of vectors grows? Use the numbers from your benchmark.
2. Explain HNSW to a colleague using the subway analogy, without using the word "graph."
3. What is recall, and why is "missing one true neighbour" sometimes acceptable in RAG?
4. Name two failures in the ingestion pipeline that do not raise an exception, and explain why they are more dangerous than a crash.
5. Give one situation where pgvector would be the better choice than Elasticsearch for this project, and one where it would be the worse choice.

### Exercise (about 45 minutes)

Complete `docs/architecture-v0.md` with:

- The two-pipeline diagram and one line per stage.
- ADR-001 with context, decision, consequences and two rejected options.
- At least 6 ingestion failures and 6 query failures, each with symptom, detection and mitigation.

Then run the benchmark once more with `DOCS = 50_000`, and add the three timings (10k, 50k, 100k if you dare) as a small table at the bottom of the document under "Measured baseline (exact search, this machine)." Put your machine's CPU model and Java version next to it, because timings mean nothing without them.

Commit with the tag `ch03` (for example `git commit -m "Ch3: architecture v0, ADR-001, exact-search baseline"`).

---

## 9. Interview and portfolio angle

**How to explain this chapter in an interview (about 60 seconds):**

> "RAG has two pipelines that share one index. The ingestion side parses, chunks and embeds documents, and it has to be idempotent and cost-aware. The query side embeds the question with the same model, runs a search that combines keywords, vectors and filters, then builds a grounded prompt. Vector search uses an approximate index like HNSW, which trades a small amount of recall for a large speed gain. I chose Elasticsearch because the project needs keyword search, vector search and filters in one place. I wrote an ADR that compares it with pgvector and a dedicated vector database, and I listed the failure modes for each pipeline."

**What to put in the GitHub README:**

- A short "Architecture" section with the two-pipeline diagram.
- A link to `docs/architecture-v0.md` and its ADR list.
- The measured exact-search baseline, with the hardware and Java version beside it.

Interviewers often ask "why not just use a vector database?" Your ADR answers that question with reasons, not opinions, which is the signal you want to send.

---

## 10. Summary

- Exact vector search is accurate but its cost grows linearly with the number of vectors; you measured that yourself.
- HNSW is an approximate index that walks a layered graph toward the query. It trades a little recall for a lot of speed, and you control the trade-off with settings you will tune later.
- RAG has two pipelines (ingestion and query) joined by one contract: the same embedding model and metric on both sides.
- Elasticsearch fits this project because keyword search, vector search and filters live together; pgvector and dedicated vector databases are sound alternatives with different trade-offs.
- Ingestion failures are often silent (partial writes, model mismatch, duplicates), so design detection before you write code.

**Next chapter (Chapter 4):** Project skeleton, Docker Compose and Elasticsearch. You will create the repository, pin your versions in `docs/versions.md`, confirm Spring Boot 4.1.0 (chosen in Chapter 1), and start a local Elasticsearch that your app can reach with a health check.

---

## 11. Progress note (paste into curriculum.md)

```markdown
### Ch 3 — Vector search at scale and the two pipelines
- Done: BruteForceKnn.java baseline (exact search timings at 10k/50k docs, dim 384); docs/architecture-v0.md with two-pipeline diagram, ADR-001 (Elasticsearch over pgvector and dedicated vector DB), 6+ failure modes per pipeline; tag ch03.
- Decided: Elasticsearch for v0.1 because keyword, vector and filters must combine in one query; embedding model name and dimensions stored with the index; deterministic chunk IDs.
- Next / open: Ch 4 confirms Boot 4.1.0 and pins Elasticsearch version in docs/versions.md; verify HNSW setting names (m, ef_construction, num_candidates) and the Elasticsearch licence tier for RRF before Ch 5 and Ch 11.
```
