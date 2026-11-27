# Chapter 11 — Hybrid Search (BM25 plus Vector)

**Phase 2 — Quality · Chapter 11 of 29 · Estimated time: 5 hours (two sessions)**
**Prerequisites:** Ch 5 (index mapping `chunks_v1` behind alias `chunks`), Ch 8 (chunks indexed with embeddings), Ch 9 (`/ask` with vector retrieval), Ch 10 (golden set and baseline hit-rate for vector-only search).

> **Assumptions box (read first).** You did not attach Chapters 8–10, and `curriculum.md` records progress notes only up to Chapter 7. I treat Chapters 8–10 as done exactly as the curriculum describes them. The code below is written against these assumptions about *your* project. If any is wrong, change the small adapter, not the idea.
>
> | Assumption | Where it matters |
> |---|---|
> | Root package is `com.example.rag` (replace with yours). | All new classes live in `com.example.rag.retrieval`. |
> | Index alias is `chunks`; fields are `content` (english analyzer, with multi-field `content.standard`), `embedding` (`dense_vector`, cosine), and keyword fields `product`, `doc_id`, `source_url`. Document `_id` is the deterministic chunk ID (`docId#ordinal`). | `ChunkSearcher` |
> | An `ElasticsearchClient` bean exists (Spring Boot's Elasticsearch starter auto-configures it). | `ChunkSearcher` |
> | A Spring AI `EmbeddingModel` bean exists, and `float[] embed(String)` is available on it (you verified signatures in Ch 2). | `QueryEmbedder` |
> | Ch 9's `/ask` calls some vector retrieval class. I call it `VectorRetriever`; you will replace it by the interface in this chapter. | Step 6 |
> | Ch 10 gave you a golden set with expected **document IDs** per question and a runner that computes hit-rate@k and MRR. | Step 8 |
>
> Also: please tick Chapters 8–10 in the progress table (section 10 of `curriculum.md`) and paste their notes, so later chapters start from the true state.

---

## Versions assumed

| Item | Assumed | Note |
|---|---|---|
| Java | 21 | From Ch 4. Uses virtual threads. |
| Spring Boot | 4.1.0 | From your Ch 1 and Ch 4 notes. |
| Spring AI | 2.0.0 | From your Ch 1 note. A 2.0.x patch is current at the time of writing; bump it in `docs/versions.md` if you want, nothing in this chapter depends on it. We only use `EmbeddingModel` here. |
| Elasticsearch | 9.x, patch as pinned in your `docs/versions.md` | Needed: `retriever` API with `rrf` (9.0+). Optional: per-retriever `weight` (documented as generally available since 9.2). |
| Elasticsearch Java client | Managed by the Spring Boot BOM (`co.elastic.clients:elasticsearch-java`, 9.x) | Boot 4 builds the `ElasticsearchClient` on the new `Rest5Client` transport. |

**What I checked against current documentation:** the `rrf` retriever parameters (`rank_constant` default 60, `rank_window_size`, `weight`), the license gating of RRF, Spring Boot 4's auto-configuration of `ElasticsearchClient`, and Spring AI's Elasticsearch vector store behaviour. **What you must verify yourself:** that the Java client builder calls below compile with your exact client version (they are plain `SearchRequest.Builder` calls, stable across 8.x and 9.x as far as I know, but I cannot compile here), and the exact Elasticsearch patch you run.

---

## 1. Goal

After this chapter you can:

1. Explain in plain words why vector search alone misses exact terms (config keys, error codes, class names) and why keyword search alone misses paraphrases.
2. Explain **BM25** and **Reciprocal Rank Fusion (RRF)** and compute an RRF score by hand.
3. Run hybrid retrieval two ways: **client-side RRF in Java** (works on the free Basic license) and the **server-side `rrf` retriever** (needs a paid tier or a 30-day trial), behind a configuration flag, with automatic fallback.
4. Produce a **before/after evaluation report** (vector-only vs BM25-only vs hybrid) and put a real number on the scoreboard.
5. Defend, in an interview, the decision to leave Spring AI's `VectorStore` for the retrieval step.

---

## 2. The simple idea

Two librarians help you find a book. One has memorised what every book is *about* (she understands "how do I make my service talk to a message broker" even if no book uses those words). The other has an exact index of every *word* in every book (he finds `spring.kafka.bootstrap-servers` instantly, but not your paraphrase). You ask both, and each hands you a ranked list. You do not compare their private scores, because they use different scales. You just reward books that appear high on **both** lists. That is hybrid search with rank fusion.

---

## 3. Concepts, step by step

### 3.1 Why vector search alone is not enough

An embedding turns a chunk into a list of numbers that capture its *meaning*. Nearby vectors mean similar meaning. That is great for paraphrases, and weak for **rare exact tokens**:

- `spring.kafka.bootstrap-servers`, `max.poll.interval.ms`, `ImagePullBackOff`, `KnnVectorQueryBuilder`
- Version-like or code-like strings that an embedding model has barely seen.
- Questions where the user pastes an error message.

For such queries the embedding of the question can land near generic "Kafka configuration" chunks, while the one chunk that *literally contains the property* sits further away. Developer documentation is full of these identifiers, which is exactly why this corpus is a good test for hybrid search.

### 3.2 BM25 from zero (the keyword leg)

**BM25** is the default scoring function Elasticsearch uses for text fields. Think of it as a smarter word-count:

1. **Term frequency:** a chunk that mentions `bootstrap` three times scores higher than one that mentions it once, but with **diminishing returns** (the tenth mention adds little).
2. **Inverse document frequency (IDF):** a rare word (`bootstrap-servers`) is worth far more than a common word (`configure`). Rare words do the discriminating work.
3. **Length normalisation:** a match in a short chunk counts more than the same match buried in a very long chunk.

Before scoring, text goes through an **analyzer** (tokenise, lowercase, remove stop words, stem). Your Ch 5 mapping gave `content` the `english` analyzer (stems `servers` → `server`, drops `the`). For code-like tokens, stemming can hurt, so Ch 5 also created the multi-field `content.standard`. We query **both** and let BM25 combine them (`most_fields`): the stemmed field helps prose questions, the standard field protects identifiers.

BM25 scores are **unbounded** (a score of 3.2 or 41.7 are both possible). Remember that for the next section.

### 3.3 Hybrid search = two ranked lists

```
question ──► BM25 leg    ──► list 1: [chunk ids ranked by keyword score]
         └─► Vector leg  ──► list 2: [chunk ids ranked by cosine similarity]
                                   │
                              fusion step ──► one final ranked list
```

The only real question is: **how do you fuse two lists?**

### 3.4 Why not just add the scores?

Because the scales do not match. In Elasticsearch, a `knn` score for a cosine-similarity field lies in a small fixed range (about 0 to 1), while a BM25 score can be 20 or 40. If you add them, BM25 silently dominates and your "hybrid" is keyword search with a vector garnish. You can normalise (min-max) and weight, but then you must tune weights and your results shift whenever the score distribution shifts (new documents change IDF).

> **Trap:** if you put `query` (BM25) and `knn` in the **same** search request, Elasticsearch **adds** their scores. That is a legitimate hybrid, but it is *not* RRF and it has exactly the scale problem above. We deliberately avoid it.

### 3.5 Reciprocal Rank Fusion (RRF)

RRF ignores scores completely and uses only **ranks** (1st, 2nd, 3rd…). Each list gives each chunk a small reward that shrinks with rank:

```
RRF_score(chunk) = Σ over lists   weight / (rank_constant + rank_in_that_list)
```

(sum only over lists where the chunk appears; `rank_constant` defaults to **60** in Elasticsearch; rank starts at 1; `weight` is 1.0 unless you set it.)

**Worked example** with `rank_constant = 60`:

| Chunk | Rank in BM25 | Rank in vector | Calculation | RRF score |
|---|---|---|---|---|
| A | 1 | 5 | 1/61 + 1/65 | **0.03178** |
| B | 8 | 1 | 1/68 + 1/61 | **0.03110** |
| C | 2 | not in list | 1/62 | 0.01613 |
| D | not in list | 3 | 1/63 | 0.01587 |

Final order: **A, B, C, D**. Chunk A wins although it is only 5th by vector, because it is 1st by BM25. Chunks that both legs like beat chunks only one leg likes. That is the whole trick.

**What `rank_constant` does:** a *small* constant makes the top ranks dominate (rank 1 is worth much more than rank 3). A *large* constant flattens the curve so that agreement across lists matters more than position. 60 is a sane default from the original paper and Elasticsearch's default. **Do not tune it yet**: see the honest note in section 7.

**Strengths:** no score normalisation, no weights to tune, robust, cheap. **Weakness:** it throws away score *magnitude*. If the vector leg says "this chunk is a near-perfect match (0.98)" and the next is "meh (0.51)", RRF treats rank 1 and rank 2 almost the same. That matters in Chapter 13 (refusal thresholds), see Production notes.

### 3.6 The three size knobs (they are easy to confuse)

| Knob | Meaning | Where |
|---|---|---|
| `topK` | How many chunks we finally give to the LLM (for example 5). | Our config |
| `rank_window_size` (we call it `window`) | How many results **each leg** contributes to fusion (for example 50). Must be ≥ `topK`. | Fusion input |
| `num_candidates` | How many vectors the HNSW search examines per shard before picking the best `k`. Higher = better recall, slower. Must be ≥ `k`. | kNN leg only |

Rule of thumb for this project: `topK = 5`, `window = 50`, `k = window`, `num_candidates = 100`. A wider window gives fusion more material to work with (a chunk at BM25 rank 30 and vector rank 12 can still surface), at a small cost.

> Documentation detail worth knowing: older docs said `rank_window_size` defaults to `size`, newer docs say it defaults to 10. **Always set it explicitly.**

### 3.7 Where does fusion happen? The license question

Elasticsearch can fuse on the server with the **`rrf` retriever**. This is **version and license-tier dependent**:

- On the free **Basic** license, a search that uses the `rrf` retriever fails with HTTP 403 and a message like `current license is non-compliant for [Reciprocal Rank Fusion (RRF)]`.
- RRF is a **paid-tier** feature on self-managed Elasticsearch. The sources I found do not agree on whether the line is drawn at Platinum or Enterprise for each version (older material says Platinum, recent material says Enterprise), so **do not trust any blog, including this chapter**: check the Elastic subscriptions page for your version, or simply run the 10-second probe in Step 0.
- A self-managed cluster can start a **30-day trial** that unlocks all features, then falls back to Basic.
- The `linear` retriever (weighted sum of scores) is gated as well, according to the sources I found.

**Our decision (and the fallback you asked for):**

| Path | Fusion happens | License needed | Role in this project |
|---|---|---|---|
| **A. Client-side RRF** (`HYBRID_CLIENT`) | In your Java code. Two separate searches, ~25 lines of fusion. | **Basic (free)** | **Default.** Works for every reader of your public repo. |
| **B. Server-side `rrf` retriever** (`HYBRID_SERVER`) | In Elasticsearch, one request. | Paid tier or active trial | Optional flag. Used to prove parity and measure latency. Falls back to A on a 403. |

Path A is not a hack. It is the same formula, and it gives you something Path B hides: you see both lists, so you can log them, evaluate each leg, and debug. At 100× scale you would measure whether one round trip beats two.

### 3.8 Decision: keep Spring AI's `VectorStore` for retrieval, or drop to the Elasticsearch client?

Chapter 9 started with Spring AI's abstraction, and the curriculum promised an honest decision here. **Decision: drop to the Elasticsearch Java client for retrieval. Keep Spring AI for `EmbeddingModel` and `ChatClient`.**

Reasons:

1. `VectorStore.similaritySearch(SearchRequest)` takes query text, `topK`, a similarity threshold and a metadata filter expression. There is **no lexical leg and no fusion** in that contract. Hybrid is not expressible through it.
2. Spring AI's Elasticsearch store converts portable filters to a query-string over fields like `metadata.author`, and expects its own document layout. Your Ch 5 mapping is deliberately different (strict mapping, top-level keyword fields, `content.standard`). Fighting that layout costs more than writing 100 lines of client code.
3. In Chapters 12 (filters inside both legs), 22 (server-side permission filters) and 24 (per-leg observability) you need precise control of the query. Owning it now pays off three times.
4. The cost: you lose a bit of "portability across vector databases". That portability was never real for hybrid search, since each engine fuses differently.

The Spring AI `VectorStore` stays a perfectly good answer for a simpler project, and "I used it first, then replaced it where the abstraction ran out" is a good interview sentence.

---

## 4. Diagrams

### 4.1 Hybrid retrieval flow (default path, client-side RRF)

```mermaid
flowchart LR
  Q["Question"] --> EMB["QueryEmbedder<br/>Spring AI EmbeddingModel"]
  Q --> BM["BM25 leg<br/>multi_match on content<br/>and content.standard"]
  EMB --> KNN["Vector leg<br/>kNN on embedding"]
  BM --> L1["List 1<br/>top window by keyword"]
  KNN --> L2["List 2<br/>top window by meaning"]
  L1 --> F["RrfFusion<br/>sum of 1 / rank_constant + rank"]
  L2 --> F
  F --> TOP["Top K chunks<br/>to prompt builder"]
  ES[("Elasticsearch<br/>alias chunks")] --- BM
  ES --- KNN
```

### 4.2 Sequence with graceful degradation

```mermaid
sequenceDiagram
  participant API as /ask
  participant H as HybridRetriever
  participant ES as Elasticsearch
  participant E as Embedding API
  API->>H: retrieve(question, topK)
  par keyword leg
    H->>ES: BM25 search size=window
    ES-->>H: ranked list 1
  and semantic leg
    H->>E: embed(question)
    E-->>H: vector or error
    H->>ES: kNN search k=window
    ES-->>H: ranked list 2
  end
  Note over H: If the semantic leg failed, log a warning and fuse with an empty list 2 (BM25 order)
  H->>H: RrfFusion.fuse(list1, list2)
  H-->>API: topK chunks
```

### 4.3 Which path runs

```mermaid
flowchart TD
  S["rag.retrieval.mode"] --> V{"mode?"}
  V -->|VECTOR| A1["kNN only (Ch 9 behaviour)"]
  V -->|BM25| A2["BM25 only (diagnostic)"]
  V -->|HYBRID_CLIENT| A3["Two searches + Java RRF"]
  V -->|HYBRID_SERVER| B1["One search with rrf retriever"]
  B1 -->|HTTP 403 license| A3
  B1 -->|ok| OUT["Result"]
  A1 --> OUT
  A2 --> OUT
  A3 --> OUT
```

---

## 5. Hands-on

Work in your single Maven module. New code goes in `src/main/java/com/example/rag/retrieval/`.

### Step 0 — Check your license (10 seconds, do this first)

```bash
# What license does my local cluster have?
curl -s localhost:9200/_license | head -c 400

# Probe RRF without needing any vectors: two plain keyword retrievers fused by rrf
curl -s -X POST "localhost:9200/chunks/_search" -H 'Content-Type: application/json' -d '{
  "retriever": { "rrf": { "retrievers": [
    { "standard": { "query": { "match": { "content": "kafka" } } } },
    { "standard": { "query": { "match": { "content": "topic" } } } }
  ] } },
  "size": 1,
  "_source": false
}'
```

**Expected output on the default Basic license:** the first command shows `"type" : "basic"`. The second returns HTTP 403 with `security_exception` and `current license is non-compliant for [Reciprocal Rank Fusion (RRF)]`. That is fine: it just means Path A is your default. (Security is off in dev, so no credentials are needed; this returns to the table in Ch 22/25.)

**Optional: start a 30-day trial to try Path B.**

```bash
curl -s -X POST "localhost:9200/_license/start_trial?acknowledge=true"
```

Expect `"trial_was_started": true`. After 30 days the cluster reverts to Basic and Path B stops working, which is exactly why our code falls back automatically. (For a brand-new cluster you can instead set `xpack.license.self_generated.type=trial` in the Elasticsearch container environment; for an existing `es-data` volume use the API call above.) Use the trial for *learning and measuring only*. Your README must say that the default path needs no paid license.

### Step 1 — Dependencies and configuration

You should already have the Elasticsearch starter and Spring AI's embedding starter from earlier chapters. Nothing new is required. Add configuration:

`src/main/resources/application.yml`
```yaml
rag:
  retrieval:
    mode: HYBRID_CLIENT      # VECTOR | BM25 | HYBRID_CLIENT | HYBRID_SERVER
    top-k: 5
    rank-window-size: 50
    rank-constant: 60
    num-candidates: 100
    index: chunks            # the alias from Ch 5
```

### Step 2 — Domain types

`RetrievalMode.java`
```java
package com.example.rag.retrieval;

public enum RetrievalMode { VECTOR, BM25, HYBRID_CLIENT, HYBRID_SERVER }
```

`RetrievedChunk.java`
```java
package com.example.rag.retrieval;

/**
 * One retrieved chunk.
 * score       = the score that produced this ranking (BM25 score, ES kNN score, or fused RRF score).
 * vectorScore = the Elasticsearch kNN score if this chunk came from the vector leg, else null.
 *               Chapter 13 needs it: an RRF score is rank-based and cannot say "how relevant".
 */
public record RetrievedChunk(
        String chunkId,
        String docId,
        String product,
        String sourceUrl,
        String content,
        double score,
        Double vectorScore) {

    public RetrievedChunk withScores(double newScore, Double newVectorScore) {
        return new RetrievedChunk(chunkId, docId, product, sourceUrl, content, newScore, newVectorScore);
    }
}
```

`ChunkRetriever.java`
```java
package com.example.rag.retrieval;

import java.util.List;

public interface ChunkRetriever {
    List<RetrievedChunk> retrieve(String question, int topK);
}
```

`QueryEmbedder.java` (a tiny seam, so Chapter 20 can wrap it with a Redis cache and tests can stub it)
```java
package com.example.rag.retrieval;

@FunctionalInterface
public interface QueryEmbedder {
    float[] embed(String text);
}
```

### Step 3 — The fusion algorithm (pure Java, no Elasticsearch)

Keeping fusion free of I/O makes it trivially testable.

`RrfFusion.java`
```java
package com.example.rag.retrieval;

import java.util.*;

public final class RrfFusion {

    private RrfFusion() {}

    /** Equal weights. */
    public static List<RetrievedChunk> fuse(List<List<RetrievedChunk>> rankedLists, int rankConstant, int topK) {
        double[] weights = new double[rankedLists.size()];
        Arrays.fill(weights, 1.0);
        return fuse(rankedLists, weights, rankConstant, topK);
    }

    /**
     * Reciprocal Rank Fusion.
     * score(chunk) = sum over lists of weight / (rankConstant + rank), rank starting at 1.
     * Ties are broken by chunkId so results are deterministic (matters for tests and for evaluation).
     */
    public static List<RetrievedChunk> fuse(
            List<List<RetrievedChunk>> rankedLists, double[] weights, int rankConstant, int topK) {

        if (weights.length != rankedLists.size()) {
            throw new IllegalArgumentException("one weight per list required");
        }
        if (rankConstant < 1) {
            throw new IllegalArgumentException("rankConstant must be >= 1");
        }

        Map<String, Double> scores = new HashMap<>();
        Map<String, RetrievedChunk> firstSeen = new HashMap<>();
        Map<String, Double> vectorScores = new HashMap<>();

        for (int l = 0; l < rankedLists.size(); l++) {
            List<RetrievedChunk> list = rankedLists.get(l);
            for (int i = 0; i < list.size(); i++) {
                RetrievedChunk c = list.get(i);
                int rank = i + 1;
                scores.merge(c.chunkId(), weights[l] / (rankConstant + rank), Double::sum);
                firstSeen.putIfAbsent(c.chunkId(), c);
                if (c.vectorScore() != null) {
                    vectorScores.putIfAbsent(c.chunkId(), c.vectorScore());
                }
            }
        }

        return scores.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed()
                        .thenComparing(Map.Entry.comparingByKey()))
                .limit(topK)
                .map(e -> firstSeen.get(e.getKey())
                        .withScores(e.getValue(), vectorScores.get(e.getKey())))
                .toList();
    }
}
```

`RrfFusionTest.java` (JUnit 5 + AssertJ, both already in `spring-boot-starter-test`)
```java
package com.example.rag.retrieval;

import org.junit.jupiter.api.Test;

import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

class RrfFusionTest {

    private static RetrievedChunk chunk(String id) {
        return new RetrievedChunk(id, "doc-" + id, "kafka", "https://example.org/" + id, "text " + id, 0.0, null);
    }

    private static RetrievedChunk vecChunk(String id, double vectorScore) {
        return new RetrievedChunk(id, "doc-" + id, "kafka", "https://example.org/" + id, "text " + id, vectorScore, vectorScore);
    }

    private static List<RetrievedChunk> list(String... ids) {
        return java.util.Arrays.stream(ids).map(RrfFusionTest::chunk).toList();
    }

    @Test
    void chunksInBothListsBeatChunksInOne() {
        // bm25: A B C   vector: D A E   (k = 60)
        // A = 1/61 + 1/62, D = 1/61, B = 1/62, C = E = 1/63 (tie broken by id)
        var fused = RrfFusion.fuse(List.of(list("A", "B", "C"), list("D", "A", "E")), 60, 10);
        assertThat(fused).extracting(RetrievedChunk::chunkId).containsExactly("A", "D", "B", "C", "E");
        assertThat(fused.get(0).score()).isCloseTo(1.0 / 61 + 1.0 / 62, org.assertj.core.data.Offset.offset(1e-12));
    }

    @Test
    void truncatesToTopK() {
        var fused = RrfFusion.fuse(List.of(list("A", "B", "C"), list("D", "A", "E")), 60, 2);
        assertThat(fused).extracting(RetrievedChunk::chunkId).containsExactly("A", "D");
    }

    @Test
    void weightsChangeTheWinner() {
        var lists = List.of(list("A", "B"), list("C"));
        // equal weights: A and C both 1/61 -> tie -> "A" first by id
        assertThat(RrfFusion.fuse(lists, 60, 1).get(0).chunkId()).isEqualTo("A");
        // vector list twice as important -> C wins
        assertThat(RrfFusion.fuse(lists, new double[]{1.0, 2.0}, 60, 1).get(0).chunkId()).isEqualTo("C");
    }

    @Test
    void emptyLegKeepsTheOtherLegsOrder() {
        // This is our graceful-degradation case (embedding API down).
        var fused = RrfFusion.fuse(List.of(list("A", "B", "C"), List.of()), 60, 10);
        assertThat(fused).extracting(RetrievedChunk::chunkId).containsExactly("A", "B", "C");
    }

    @Test
    void fusedChunkKeepsTheVectorScoreFromTheVectorLeg() {
        var fused = RrfFusion.fuse(List.of(list("A"), List.of(vecChunk("A", 0.91))), 60, 1);
        assertThat(fused.get(0).vectorScore()).isEqualTo(0.91);
    }
}
```

Run it:
```bash
./mvnw test -Dtest=RrfFusionTest
```
**Expected:** `Tests run: 5, Failures: 0, Errors: 0`.

### Step 4 — The two search legs (and the optional server-side RRF)

`ChunkSearcher.java`
```java
package com.example.rag.retrieval;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch._types.query_dsl.TextQueryType;
import co.elastic.clients.elasticsearch.core.SearchRequest;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import co.elastic.clients.elasticsearch.core.search.Hit;

import java.io.IOException;
import java.io.StringReader;
import java.io.UncheckedIOException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

/** Runs one search against Elasticsearch and maps hits to RetrievedChunk. No fusion logic here. */
public class ChunkSearcher {

    private final ElasticsearchClient es;
    private final String index;
    private final int numCandidates;

    public ChunkSearcher(ElasticsearchClient es, String index, int numCandidates) {
        this.es = es;
        this.index = index;
        this.numCandidates = numCandidates;
    }

    /** Vector leg: approximate kNN on the embedding field. */
    public List<RetrievedChunk> vector(float[] queryVector, int size) {
        List<Float> qv = toList(queryVector);
        SearchRequest request = new SearchRequest.Builder()
                .index(index)
                .size(size)
                .knn(kb -> kb.field("embedding")
                        .queryVector(qv)
                        .k(size)
                        .numCandidates(Math.max(numCandidates, size)))
                .source(s -> s.filter(f -> f.excludes("embedding")))   // never ship 1536 floats per hit
                .build();
        return map(execute(request), true);
    }

    /** Keyword leg: BM25 over the stemmed field and the standard-analyzer field. */
    public List<RetrievedChunk> bm25(String question, int size) {
        SearchRequest request = new SearchRequest.Builder()
                .index(index)
                .size(size)
                .query(q -> q.multiMatch(m -> m
                        .query(question)
                        .fields("content", "content.standard")
                        .type(TextQueryType.MostFields)))
                .source(s -> s.filter(f -> f.excludes("embedding")))
                .build();
        return map(execute(request), false);
    }

    /**
     * Server-side RRF (Path B). Needs a paid license or an active trial; otherwise Elasticsearch
     * answers HTTP 403 and the Java client throws ElasticsearchException with status() == 403.
     * We send raw JSON so the request mirrors the official documentation exactly.
     */
    public List<RetrievedChunk> hybridServerRrf(
            String question, float[] queryVector, int size, int window, int rankConstant) {

        String json = """
                {
                  "retriever": {
                    "rrf": {
                      "retrievers": [
                        { "standard": { "query": { "multi_match": {
                            "query": %s,
                            "fields": ["content", "content.standard"],
                            "type": "most_fields" } } } },
                        { "knn": { "field": "embedding", "query_vector": %s,
                                   "k": %d, "num_candidates": %d } }
                      ],
                      "rank_window_size": %d,
                      "rank_constant": %d
                    }
                  },
                  "size": %d,
                  "_source": { "excludes": ["embedding"] }
                }
                """.formatted(
                quote(question), vectorJson(queryVector),
                window, Math.max(numCandidates, window),
                window, rankConstant, size);

        SearchRequest request = new SearchRequest.Builder()
                .index(index)
                .withJson(new StringReader(json))
                .build();
        return map(execute(request), false);
    }

    // ---------- helpers ----------

    @SuppressWarnings("rawtypes")
    private SearchResponse<Map> execute(SearchRequest request) {
        try {
            return es.search(request, Map.class);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    @SuppressWarnings({"rawtypes", "unchecked"})
    private List<RetrievedChunk> map(SearchResponse<Map> response, boolean fromVectorLeg) {
        List<RetrievedChunk> out = new ArrayList<>();
        for (Hit<Map> hit : response.hits().hits()) {
            Map<String, Object> src = (Map<String, Object>) hit.source();
            double score = hit.score() == null ? 0.0 : hit.score();
            out.add(new RetrievedChunk(
                    hit.id(),
                    str(src, "doc_id"),
                    str(src, "product"),
                    str(src, "source_url"),
                    str(src, "content"),
                    score,
                    fromVectorLeg ? score : null));
        }
        return out;
    }

    private static String str(Map<String, Object> src, String key) {
        Object v = src == null ? null : src.get(key);
        return v == null ? null : v.toString();
    }

    private static List<Float> toList(float[] v) {
        List<Float> l = new ArrayList<>(v.length);
        for (float f : v) l.add(f);
        return l;
    }

    private static String vectorJson(float[] v) {
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < v.length; i++) {
            if (i > 0) sb.append(',');
            sb.append(v[i]);
        }
        return sb.append(']').toString();
    }

    /** Minimal JSON string escaping for the user's question. */
    static String quote(String s) {
        StringBuilder sb = new StringBuilder("\"");
        for (char c : s.toCharArray()) {
            switch (c) {
                case '"' -> sb.append("\\\"");
                case '\\' -> sb.append("\\\\");
                case '\n' -> sb.append("\\n");
                case '\r' -> sb.append("\\r");
                case '\t' -> sb.append("\\t");
                default -> {
                    if (c < 0x20) sb.append(String.format("\\u%04x", (int) c));
                    else sb.append(c);
                }
            }
        }
        return sb.append('"').toString();
    }
}
```

Three details to notice:

1. `excludes("embedding")` keeps the 1536-float vector out of every response. At 50 hits per leg that is roughly 300 KB of useless JSON per request otherwise.
2. The vector leg stores the Elasticsearch kNN score in `vectorScore`. We keep it for Chapter 13.
3. We send both `content` and `content.standard` to BM25. If your Ch 5 field names differ, change them here and only here.

### Step 5 — The orchestrator, configuration properties and wiring

`RetrievalProperties.java`
```java
package com.example.rag.retrieval;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

@ConfigurationProperties(prefix = "rag.retrieval")
public record RetrievalProperties(
        @DefaultValue("HYBRID_CLIENT") RetrievalMode mode,
        @DefaultValue("5") int topK,
        @DefaultValue("50") int rankWindowSize,
        @DefaultValue("60") int rankConstant,
        @DefaultValue("100") int numCandidates,
        @DefaultValue("chunks") String index) {}
```

`RetrievalConfig.java`
```java
package com.example.rag.retrieval;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
@EnableConfigurationProperties(RetrievalProperties.class)
public class RetrievalConfig {

    @Bean
    ChunkSearcher chunkSearcher(ElasticsearchClient es, RetrievalProperties props) {
        return new ChunkSearcher(es, props.index(), props.numCandidates());
    }

    @Bean
    QueryEmbedder queryEmbedder(EmbeddingModel embeddingModel) {
        return text -> embeddingModel.embed(text);   // float[] embed(String)
    }
}
```

`HybridRetriever.java`
```java
package com.example.rag.retrieval;

import co.elastic.clients.elasticsearch._types.ElasticsearchException;
import jakarta.annotation.PreDestroy;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

@Service
public class HybridRetriever implements ChunkRetriever {

    private static final Logger log = LoggerFactory.getLogger(HybridRetriever.class);

    private final ChunkSearcher searcher;
    private final QueryEmbedder embedder;
    private final RetrievalProperties props;
    private final ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor();

    public HybridRetriever(ChunkSearcher searcher, QueryEmbedder embedder, RetrievalProperties props) {
        this.searcher = searcher;
        this.embedder = embedder;
        this.props = props;
    }

    @Override
    public List<RetrievedChunk> retrieve(String question, int topK) {
        return retrieve(question, topK, props.mode());
    }

    /** The explicit-mode overload is what the evaluation harness calls. */
    public List<RetrievedChunk> retrieve(String question, int topK, RetrievalMode mode) {
        return switch (mode) {
            case VECTOR -> searcher.vector(embedder.embed(question), topK);
            case BM25 -> searcher.bm25(question, topK);
            case HYBRID_CLIENT -> hybridClient(question, topK);
            case HYBRID_SERVER -> hybridServer(question, topK);
        };
    }

    private List<RetrievedChunk> hybridClient(String question, int topK) {
        int window = Math.max(props.rankWindowSize(), topK);

        // Both legs run at the same time: latency is max(leg), not sum(leg).
        CompletableFuture<List<RetrievedChunk>> lexical =
                CompletableFuture.supplyAsync(() -> searcher.bm25(question, window), pool);

        CompletableFuture<List<RetrievedChunk>> semantic =
                CompletableFuture.supplyAsync(() -> searcher.vector(embedder.embed(question), window), pool)
                        .exceptionally(ex -> {
                            // Graceful degradation: embedding API or kNN failed -> keyword results still help.
                            log.warn("Vector leg failed, falling back to BM25 only: {}", ex.toString());
                            return List.of();
                        });

        List<RetrievedChunk> lex = lexical.join();      // if BM25 itself fails, we fail: nothing to serve
        List<RetrievedChunk> sem = semantic.join();

        if (log.isDebugEnabled()) {
            long overlap = lex.stream().map(RetrievedChunk::chunkId)
                    .filter(id -> sem.stream().anyMatch(c -> c.chunkId().equals(id))).count();
            log.debug("hybrid legs: bm25={} vector={} overlap={}", lex.size(), sem.size(), overlap);
        }
        return RrfFusion.fuse(List.of(lex, sem), props.rankConstant(), topK);
    }

    private List<RetrievedChunk> hybridServer(String question, int topK) {
        int window = Math.max(props.rankWindowSize(), topK);
        try {
            return searcher.hybridServerRrf(question, embedder.embed(question), topK, window, props.rankConstant());
        } catch (ElasticsearchException e) {
            if (e.status() == 403) {
                log.warn("Server-side RRF not licensed on this cluster (HTTP 403). Falling back to client-side RRF.");
                return hybridClient(question, topK);
            }
            throw e;
        }
    }

    @PreDestroy
    void shutdown() {
        pool.close();
    }
}
```

Notes: `CompletionException` wraps failures from `join()`; for a learning project that is fine. In Chapter 24 you will map it to proper error responses. A fused chunk's `score` is an RRF score, `vectorScore` is the kNN score when the vector leg returned the chunk.

### Step 6 — Wire it into `/ask`

In Ch 9, `AskService` called your vector retrieval class directly. Change it to depend on the interface:

```java
// before (Ch 9)
// private final VectorRetriever retriever;
// after (Ch 11)
private final ChunkRetriever retriever;

// ...
List<RetrievedChunk> chunks = retriever.retrieve(question, retrievalProps.topK());
// pass chunk.content() into the <context> block and chunk.sourceUrl() into the response sources
```

Keep Ch 9's `VectorRetriever` only if you want it as a reference; the `VECTOR` mode now reproduces its behaviour, and the golden-set number must come out the same as your Ch 10 baseline (a useful sanity check, see Step 8).

Smoke test:
```bash
./mvnw spring-boot:run &
curl -s -X POST localhost:8080/ask -H 'Content-Type: application/json' \
  -d '{"question":"What does spring.kafka.bootstrap-servers configure?"}' | jq '.sources[].sourceUrl'
```
Turn on debug logging for the new package to see the legs:
```yaml
logging.level.com.example.rag.retrieval: DEBUG
```
**Expected log line:** `hybrid legs: bm25=50 vector=50 overlap=11` (your overlap will differ). If overlap is always near 0, one leg is junk, see Production notes.

### Step 7 — An integration test that proves the point deterministically

This test does not need an embedding API. It uses a tiny 3-dimension index with hand-made vectors so that the keyword leg and the vector leg *disagree on purpose*.

Reuse the Testcontainers setup you wrote in Ch 5 (anything that gives you an `ElasticsearchClient` pointing at a throwaway container). The class name below is a placeholder for that helper.

`ChunkSearcherIT.java`
```java
package com.example.rag.retrieval;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

import java.io.StringReader;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class ChunkSearcherIT /* extends YourCh5ElasticsearchTestBase */ {

    static ElasticsearchClient client;   // obtain from your Ch 5 test helper
    static ChunkSearcher searcher;

    private static final String INDEX = "t_hybrid";

    @BeforeAll
    static void setUp() throws Exception {
        // client = ...  (from your Ch 5 Testcontainers base class)
        client.indices().create(c -> c.index(INDEX).withJson(new StringReader("""
                { "mappings": { "properties": {
                    "content": { "type": "text", "analyzer": "english",
                                 "fields": { "standard": { "type": "text", "analyzer": "standard" } } },
                    "product": { "type": "keyword" },
                    "doc_id": { "type": "keyword" },
                    "source_url": { "type": "keyword" },
                    "embedding": { "type": "dense_vector", "dims": 3, "index": true, "similarity": "cosine" }
                } } }
                """)));

        // A: has the exact property name, but its vector points "away" from the query.
        index("A", "Set spring.kafka.bootstrap-servers to the broker list.", new float[]{0f, 1f, 0f});
        // B: paraphrase about brokers, vector points almost exactly at the query, no exact token.
        index("B", "Configure the broker address for your Kafka client.", new float[]{0.9f, 0.1f, 0f});
        // C: unrelated.
        index("C", "Pods are the smallest deployable units in Kubernetes.", new float[]{-1f, 0f, 0f});
        client.indices().refresh(r -> r.index(INDEX));

        searcher = new ChunkSearcher(client, INDEX, 100);
    }

    private static void index(String id, String content, float[] vec) throws Exception {
        List<Float> v = List.of(vec[0], vec[1], vec[2]);
        client.index(i -> i.index(INDEX).id(id).document(Map.of(
                "content", content, "product", "kafka", "doc_id", "doc-" + id,
                "source_url", "https://example.org/" + id, "embedding", v)));
    }

    @Test
    void keywordLegFindsWhatTheVectorLegMisses_andFusionKeepsBoth() {
        float[] queryVector = {1f, 0f, 0f};

        var vectorTop1 = searcher.vector(queryVector, 1);
        var bm25 = searcher.bm25("What does spring.kafka.bootstrap-servers do?", 3);

        assertThat(vectorTop1).extracting(RetrievedChunk::chunkId).containsExactly("B"); // meaning wins
        assertThat(bm25).extracting(RetrievedChunk::chunkId).first().isEqualTo("A");     // exact token wins

        var fused = RrfFusion.fuse(List.of(bm25, searcher.vector(queryVector, 3)), 60, 2);
        assertThat(fused).extracting(RetrievedChunk::chunkId).containsExactlyInAnyOrder("A", "B");
    }
}
```

Run:
```bash
./mvnw test -Dtest=ChunkSearcherIT
```
**Expected:** 1 test, passing. If it fails because `A` is not first in BM25, print the `_analyze` output for your `content` field: this is the same debugging skill you will use on real documents.

*Optional parity test (needs a trial license in the container):* start the test container with `xpack.license.self_generated.type=trial`, run `searcher.hybridServerRrf(...)` and assert that the order equals `RrfFusion.fuse(...)` for the same legs. Do not make it part of your default build, because it breaks for anyone on Basic.

### Step 8 — Measure: vector vs BM25 vs hybrid

This is the point of the chapter. If your Ch 10 runner already computes hit-rate@k and MRR, **loop over modes there** and use *its* definitions for the official numbers. The class below exists so this chapter is self-contained; it uses chunk-rank for MRR, which may differ slightly from your Ch 10 definition.

First, make sure your golden set can tell *keyword-style* questions from *conceptual* ones. Add a `type` field if Ch 10 did not (values: `keyword` = contains an exact identifier, property, error or class name; `conceptual` = paraphrase / how-to). **If you have fewer than 12 keyword-style questions, write more now** (the starter subset has plenty: `spring.kafka.*`, `max.poll.interval.ms`, `ImagePullBackOff`, `@KafkaListener`, `readinessProbe`, `dense_vector`). A golden set with no keyword questions cannot show the benefit of BM25, and that would be a flaw in the test, not in the technique.

`ModeComparison.java`
```java
package com.example.rag.retrieval;

import java.util.*;
import java.util.stream.Collectors;

public final class ModeComparison {

    public record GoldenCase(String id, String question, Set<String> expectedDocIds, String type) {}

    private record Result(RetrievalMode mode, String type, boolean hit, double reciprocalRank, double ms) {}

    public static String run(List<GoldenCase> cases, HybridRetriever retriever,
                             List<RetrievalMode> modes, int k) {

        // Warm-up so the first timed query does not pay for connection setup and JIT.
        cases.stream().limit(3).forEach(c -> modes.forEach(m -> retriever.retrieve(c.question(), k, m)));

        List<Result> results = new ArrayList<>();
        for (RetrievalMode mode : modes) {
            for (GoldenCase c : cases) {
                long t0 = System.nanoTime();
                List<RetrievedChunk> top = retriever.retrieve(c.question(), k, mode);
                double ms = (System.nanoTime() - t0) / 1_000_000.0;
                int rank = firstRank(top, c.expectedDocIds());
                results.add(new Result(mode, c.type(), rank > 0, rank > 0 ? 1.0 / rank : 0.0, ms));
            }
        }

        StringBuilder md = new StringBuilder();
        md.append("| Mode | Question type | N | Hits | Hit-rate@").append(k).append(" | MRR | Avg ms |\n");
        md.append("|---|---|---|---|---|---|---|\n");
        for (RetrievalMode mode : modes) {
            List<Result> forMode = results.stream().filter(r -> r.mode() == mode).toList();
            row(md, mode, "ALL", forMode);
            Map<String, List<Result>> byType = forMode.stream()
                    .collect(Collectors.groupingBy(Result::type, TreeMap::new, Collectors.toList()));
            byType.forEach((type, rs) -> row(md, mode, type, rs));
        }
        return md.toString();
    }

    private static void row(StringBuilder md, RetrievalMode mode, String type, List<Result> rs) {
        long hits = rs.stream().filter(Result::hit).count();
        double mrr = rs.stream().mapToDouble(Result::reciprocalRank).average().orElse(0);
        double ms = rs.stream().mapToDouble(Result::ms).average().orElse(0);
        md.append(String.format(Locale.ROOT, "| %s | %s | %d | %d | %.2f | %.3f | %.0f |%n",
                mode, type, rs.size(), hits, rs.isEmpty() ? 0 : (double) hits / rs.size(), mrr, ms));
    }

    /** 1-based rank of the first retrieved chunk whose document is expected; 0 if none. */
    private static int firstRank(List<RetrievedChunk> top, Set<String> expectedDocIds) {
        for (int i = 0; i < top.size(); i++) {
            if (expectedDocIds.contains(top.get(i).docId())) return i + 1;
        }
        return 0;
    }
}
```

`ModeComparisonRunner.java` (runs only when you ask for it)
```java
package com.example.rag.retrieval;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

import java.nio.file.Files;
import java.nio.file.Path;
import java.time.LocalDate;
import java.util.List;
import java.util.function.Supplier;

@Component
@ConditionalOnProperty("rag.eval.modes")
class ModeComparisonRunner implements ApplicationRunner {

    private final HybridRetriever retriever;
    private final Supplier<List<ModeComparison.GoldenCase>> golden;   // adapt: map your Ch 10 loader here

    ModeComparisonRunner(HybridRetriever retriever, Supplier<List<ModeComparison.GoldenCase>> golden) {
        this.retriever = retriever;
        this.golden = golden;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        String table = ModeComparison.run(golden.get(), retriever,
                List.of(RetrievalMode.VECTOR, RetrievalMode.BM25, RetrievalMode.HYBRID_CLIENT), 5);
        Path out = Path.of("eval/reports/ch11-hybrid-" + LocalDate.now() + ".md");
        Files.createDirectories(out.getParent());
        Files.writeString(out, "# Chapter 11 — retrieval mode comparison\n\n" + table);
        System.out.println(table);
    }
}
```
You need one `Supplier<List<GoldenCase>>` bean that converts your Ch 10 golden-set objects into `GoldenCase`. That is a five-line adapter; it is the only place that knows your YAML shape.

Run it:
```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--rag.eval.modes=true"
```

**Expected output shape** (the numbers below are placeholders, *not* results; yours will differ):

```
| Mode          | Question type | N  | Hits | Hit-rate@5 | MRR   | Avg ms |
|---------------|---------------|----|------|------------|-------|--------|
| VECTOR        | ALL           | 52 | ..   | 0.xx       | 0.xxx | ..     |
| VECTOR        | conceptual    | .. | ..   | ..         | ..    | ..     |
| VECTOR        | keyword       | .. | ..   | ..         | ..    | ..     |
| BM25          | ALL           | ...
| HYBRID_CLIENT | ALL           | ...
```

**Sanity checks before you believe any number:**

1. The `VECTOR / ALL` row must match your Ch 10 baseline. If it does not, you changed something besides the retrieval mode (different `topK`, re-ingested corpus, different embedding model). Fix that first.
2. Keep the corpus fixed. Do not re-ingest between the baseline and this run. Note the `source_commit` values in your report.
3. What you *expect* to see (and what would be a surprise worth investigating): BM25 beats VECTOR on `keyword` questions and loses on `conceptual` ones; hybrid is at least as good as the better leg on most question types, and clearly better on overall MRR. If hybrid is **worse** than the best single leg on `ALL`, look at the questions it loses (Common mistakes #4).

Copy the table into the **Evaluation scoreboard** in `curriculum.md` (row "After chapter 11: + Hybrid (RRF)").

### Step 9 — Optional: compare with server-side RRF (needs trial license)

Run Step 0's trial command, then add `HYBRID_SERVER` to the mode list in `ModeComparisonRunner` and rerun. What you should learn:

- **Parity:** hit-rate should be (almost) the same as `HYBRID_CLIENT`. Small differences come from tie-breaking and from how each side truncates its candidate lists. Large differences mean a bug in one of the two.
- **Latency:** one request instead of two. At your corpus size the difference is probably noise next to the embedding API call. Write that down; it is an honest, interesting finding.
- **Fallback:** let the trial expire (or run against a Basic cluster) and confirm the log line `Server-side RRF not licensed ... Falling back to client-side RRF.` and that `/ask` still answers.

### Step 10 — Commit and tag

```bash
git add src eval docs
git commit -m "ch11: hybrid retrieval (BM25 + vector) with client-side RRF, mode flag, evaluation comparison"
git tag ch11
```

Update `docs/versions.md` with the Elasticsearch patch and Java client version you actually ran.

---

## 6. Production notes

**Failure modes and how we handle them**

| What breaks | Symptom | Handling |
|---|---|---|
| Embedding API down or slow | Vector leg errors or times out | `exceptionally` returns an empty list: users still get BM25 results, and you get a warning log. Add a timeout on the embedding call in Ch 24 (`orTimeout`). Count degradations as a metric. |
| Elasticsearch down | Both legs fail | Fail fast with a clear error (nothing to degrade to). |
| License expires (trial) | `HYBRID_SERVER` returns 403 | Automatic fallback to client-side RRF, with a warning. Alert on the warning in a real system. |
| One leg returns junk | Overlap between lists near zero for most queries | Log overlap per query (done at DEBUG). Evaluate each leg alone (`VECTOR`, `BM25` modes): the mode comparison is also your leg-health check. |
| Long natural-language questions | BM25 leg matches on filler words ("how", "do", "use") | Stop-word removal in the `english` analyzer helps; real fixes come from query rewriting (Ch 15) and, if needed, `minimum_should_match`. Do not tune this before you have a measurement showing it hurts. |
| Same document fills the top 5 | Five neighbouring chunks of one page | Not fusion's job. Reranking (Ch 14) and optional per-document diversification address it. |

**Things to keep in mind for later chapters**

- **Ch 12 (filters):** both legs must apply the *same* filter, inside the query (`bool.filter` for BM25, `knn.filter` for the vector leg). Filtering **after** fusion silently returns fewer than `topK` results and can leak candidates. The `ChunkSearcher` methods are the single place to add a `Query filter` parameter. With the server-side `rrf` retriever, a top-level `filter` is propagated to its sub-retrievers.
- **Ch 13 ("I don't know"):** an RRF score is **rank-based**: its maximum with two lists and `rank_constant = 60` is about 0.033, and it is nearly the same for a great answer and a terrible one. **Never threshold on the fused `score`.** That is why `RetrievedChunk` carries `vectorScore`; a chunk that only the BM25 leg returned has `vectorScore == null`, so decide in Ch 13 how to treat that (for example, fetch its vector score, or require agreement).
- **Ch 20 (Redis):** `QueryEmbedder` is the seam for the query-embedding cache. Hybrid search embeds once per question; a cache keyed by normalised question text plus model name saves real money in evaluation runs, which repeat the same 50 questions.
- **Ch 24 (observability):** log, per request, the two leg latencies, list sizes, overlap and fused top-K IDs. The structure already exists in `hybridClient`.

**Cost and latency.** Hybrid adds one cheap BM25 search per question and no extra embedding calls. The two legs run in parallel, so the extra latency is roughly zero at this scale. At 100× scale you would measure p95 for each leg, decide whether the server-side single round trip is worth a paid tier, and consider caching. Say that out loud in interviews.

**Determinism.** Ties are broken by `chunkId`, so evaluation is reproducible. Without it, two chunks with equal fused scores could swap places between runs, and your before/after numbers would wobble for no reason.

**Honest note on tuning.** Do **not** tune `rank_constant`, window size or weights yet. With a golden set of 40–60 questions, **one question is worth about 2 percentage points of hit-rate**. A change from 0.78 to 0.80 is one question and is noise. Report counts ("41/52 → 46/52") next to rates, and only tune after Ch 12 and Ch 13 have grown the set. If you tune on the golden set and report the same set, you are measuring memorisation. Keep a small hold-out slice (for example 10 questions you never tune on) for the final README number.

**License, public repo, and the Elasticsearch docs.** Everything in this chapter's code is yours and can be committed. The evaluation report contains only question IDs, document IDs and metrics, which is fine. Do **not** paste chunk text from Elasticsearch documentation into reports, README examples or test fixtures (Chapter 3.2 of the curriculum: that corpus is CC BY-NC-ND and local-only). The integration test above uses invented sentences for exactly this reason.

---

## 7. Common mistakes

1. **Adding raw scores.** BM25 and cosine scores live on different scales. Use ranks (RRF) or normalise, never raw addition.
2. **Believing a single request with `query` plus `knn` is RRF.** It sums scores. It is a valid hybrid but a different algorithm, with the scale problem from section 3.4.
3. **Assuming `rrf` works on the free license.** It returns 403 on Basic. Probe first (Step 0), and keep Path A as the default.
4. **Comparing runs that differ in more than one thing.** Same corpus commit, same `topK`, same embedding model, same golden set. If hybrid "loses", first check that `VECTOR / ALL` still equals the Ch 10 baseline.
5. **Window smaller than `topK`, or `k` larger than `rank_window_size`.** Results get silently truncated. We set `window = max(rankWindowSize, topK)` and `k = window`.
6. **Fetching the `embedding` field back.** Exclude it from `_source` in every search.
7. **Skipping `content.standard`.** Stemming mangles identifiers; keep a standard-analyzer field for exact-ish matching of code-like tokens.
8. **Judging hybrid on a golden set with no keyword questions.** Then BM25 has nothing to win, and you will wrongly conclude hybrid adds nothing.
9. **Reading the fused score as confidence.** It is not. See Ch 13 note.
10. **Embedding the same 50 questions three times** (once per mode). Cache query embeddings in the evaluation run, or the bill grows with every experiment.

---

## 8. Checkpoint

**Questions**

1. Why can't you simply add a BM25 score and a cosine-similarity score? What does RRF use instead?
2. Compute the RRF score (`rank_constant = 60`) of a chunk that is rank 3 in the BM25 list and rank 10 in the vector list. Then say what changes for a chunk that is only in the vector list at rank 1.
3. A teammate puts `query` and `knn` in one Elasticsearch request and says "that's RRF". What is wrong with that statement?
4. Your cluster returns HTTP 403 for the `rrf` retriever. What are two ways forward, and which one does this project use by default and why?
5. Why must the Chapter 13 refusal threshold *not* use the fused RRF score?

**Exercise (about 60–75 minutes)**

1. Make sure the golden set has at least 12 `keyword` and at least 12 `conceptual` questions.
2. Run the mode comparison. Paste the table into `eval/reports/` and the scoreboard.
3. Find **three questions where hybrid is worse than the best single leg**, or if there are none, three where hybrid rescued a question both legs ranked poorly. For each, write two lines: what the legs returned and why fusion behaved that way.
4. Change `rank-constant` from 60 to 20 and rerun **once**. Report the counts and write one sentence on whether the difference is larger than the noise (remember: one question ≈ 2 points). Revert to 60.

*Reference answers:* (2) 1/63 + 1/70 = 0.01587 + 0.01429 = **0.03016**; a vector-only rank-1 chunk gets 1/61 = 0.01639, about half. (3) Top-level `query` + `knn` **adds** the two scores; that is score-based hybrid, with the scale-mismatch problem, not rank-based fusion. (4) Start a trial (temporary) or fuse in your own code (free, permanent); the project defaults to client-side RRF because every reader of the public repo can run it. (5) It is rank-based and nearly constant between good and bad matches, so it carries almost no information about how relevant the best chunk really is.

---

## 9. Interview and portfolio angle

**The 90-second story**

> "My vector-only RAG baseline missed questions that contained exact identifiers, things like config properties or error names, because embeddings capture meaning, not exact tokens. I added a BM25 leg and fused the two ranked lists with Reciprocal Rank Fusion. Elasticsearch has a server-side RRF retriever, but it's a paid-tier feature, so I implemented the fusion in about 25 lines of Java and kept the server-side version behind a flag with automatic fallback on a license error. Because I'd built a golden test set first, I could measure it: hit-rate went from X to Y overall, and from X2 to Y2 on keyword-style questions, with the cost being one extra BM25 query run in parallel. I also decided to drop Spring AI's VectorStore for retrieval because its contract has no lexical leg, and kept Spring AI for embeddings and chat."

**Questions you should now be able to answer**

- "Why RRF and not a weighted score sum?" (scale mismatch, no tuning, robust; downside: ignores score magnitude.)
- "How would you know hybrid is actually better?" (golden set, per-type breakdown, counts not just rates, hold-out slice.)
- "What would you change at 100× scale?" (measure per-leg p95, consider server-side RRF if licensed, cache query embeddings, shard-level `num_candidates`, maybe learned sparse retrieval.)
- "What happens when the embedding API is down?" (degrades to BM25 with a warning; show the `emptyLegKeepsTheOtherLegsOrder` test.)

**What to put in the GitHub README (section "Retrieval")**

```markdown
### Retrieval: hybrid search (BM25 + vectors)

Questions about developer docs mix natural language ("how do I connect to a broker?")
and exact identifiers (`spring.kafka.bootstrap-servers`). Vector search handles the first,
BM25 handles the second, so each question runs both and the two ranked lists are merged
with Reciprocal Rank Fusion (RRF).

- Default path: RRF in Java, works on the free Elasticsearch license.
- Optional: set `rag.retrieval.mode=HYBRID_SERVER` to use Elasticsearch's `rrf` retriever
  (requires a paid license or trial; falls back automatically on HTTP 403).
- Measured on my golden set (N questions, corpus commits in `data/manifest.yaml`):

| Mode | Hit-rate@5 | MRR | Avg latency |
|---|---|---|---|
| Vector only | X | X | X ms |
| BM25 only | X | X | X ms |
| Hybrid (RRF) | X | X | X ms |

Reproduce: `./mvnw spring-boot:run -Dspring-boot.run.arguments="--rag.eval.modes=true"`
```

(Fill in the real numbers; leave out the Elasticsearch documentation text itself, as in Ch 3.2.)

---

## 10. Summary

- **Vector search finds meaning, BM25 finds exact words.** Developer docs need both, because they mix prose and identifiers.
- **RRF fuses ranks, not scores:** `Σ weight / (rank_constant + rank)`, default `rank_constant = 60`. Chunks that both legs like float to the top, and no score normalisation is needed.
- **The server-side `rrf` retriever is license-gated.** Check with a 10-second probe; our default is client-side RRF (free), with the server-side version behind a flag and an automatic fallback.
- **We left Spring AI's `VectorStore` for retrieval** (no lexical leg, different document layout) and kept it for embeddings and chat; the code owns the query, which Chapters 12, 22 and 24 need.
- **Measure before and after**, report counts next to rates, keep corpus and `topK` fixed, and do not tune on a 50-question set yet. Never use the fused score as a relevance confidence.

**Next chapter (12): Metadata filters.** You will add `version` and `doc_type` to ingestion and make `/ask` accept filters that are applied *inside* both the BM25 query and the kNN query (not after fusion), prove with tests that there is no cross-product leakage, and extend the golden set with filtered questions. The `ChunkSearcher` you wrote today is where the filter goes.

---

## 11. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 11 — Hybrid search (BM25 plus vector)
- Done: ChunkSearcher (BM25 multi_match on content + content.standard, kNN leg, optional server-side rrf via raw JSON), RrfFusion with weights and deterministic tie-break (5 unit tests), HybridRetriever with modes VECTOR/BM25/HYBRID_CLIENT/HYBRID_SERVER, parallel legs and graceful degradation; keyword-vs-vector integration test; ModeComparison report; tag ch11. Result: hit-rate@5 <X/N> → <Y/N>, MRR <a> → <b> (vector-only vs hybrid).
- Decided: client-side RRF is the default because server-side rrf needs a paid tier or 30-day trial (probe returned <200|403> on my cluster); server-side kept behind rag.retrieval.mode with 403 fallback; dropped Spring AI VectorStore for retrieval, kept it for EmbeddingModel/ChatClient; rank_constant 60, window 50 left untuned until the golden set grows; RetrievedChunk carries vectorScore because the fused RRF score cannot drive Ch 13 refusal.
- Next / open: Ch 12 adds filters inside both legs (ChunkSearcher is the seam); add 10+ keyword-style golden questions if missing and keep a hold-out slice; record exact ES patch and Java client version in docs/versions.md; Ch 20 wraps QueryEmbedder with a Redis cache.
```
