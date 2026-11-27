# Chapter 8 — Embedding and indexing

**Estimated time:** about 5 hours, split over two weeks
- Session A (about 2 h): concepts and the batching and retry code
- Session B (about 3 h): bulk indexing, tests, the idempotency check, README snippet

**Prerequisites:** Chapters 1–3 (concepts), Chapter 5 (the `chunks` alias and mapping), Chapter 6 (`SourceDocument`), Chapter 7 (`HeadingAwareChunker`).
**Attach if you want me to match your exact classes:** `ch05`, `ch06`, `ch07`. Their code is the base for everything below.

---

## 1. Goal

After this chapter you can:

- Turn every chunk from Chapter 7 into a vector (an embedding) by calling a hosted model through Spring AI, in batches.
- Send those chunks to Elasticsearch in bulk, with one stable ID per chunk.
- Retry only the parts that failed, and never retry the parts that can't succeed.
- Re-run the whole ingestion command without creating duplicates.
- Print a cost estimate before you spend any money.

---

## 2. The simple idea

Think of a mail room that prints a fingerprint for every letter and files it in a cabinet.

- **Embedding** is the fingerprint. The model reads a chunk and returns a list of numbers that capture its meaning.
- **Batching** is loading the post van in groups instead of one letter per trip.
- **Bulk indexing** is shipping a whole group to the cabinet in one delivery.
- **Deterministic IDs** are the address label. Writing the same letter to the same label twice replaces it. It never creates a second copy.

---

## 3. Concepts, step by step

### 3.1 What "embedding a chunk" really costs

Chapter 2 showed that an embedding is a list of floats. In this project each chunk becomes **1536 numbers** (the dimension of the `text-embedding-3-small` model we chose). Three costs follow from that:

| Cost | Where it comes from | Why it matters |
|---|---|---|
| Money | You pay the provider per token of input text | Re-running the whole corpus is not free |
| Time | Each API call has network latency | Sending one request per chunk is slow |
| Storage | 1536 floats × 4 bytes ≈ **6 KB per chunk** before index overhead | 1,000 chunks ≈ 6 MB of raw vectors; 100,000 chunks ≈ 600 MB |

**Token** is the unit providers charge by. A token is roughly four characters of English text. Chapter 7 used that same rule (`chars / 4`) to size chunks, so the cost estimate in this chapter uses it too. It is an estimate; Section 7 explains how to replace it with real numbers.

### 3.2 Batching

Calling the embedding API once per chunk wastes time on network round trips. Providers accept a **list** of texts per request, so we group chunks into batches.

Spring AI gives you this in `EmbeddingModel`:

```java
List<float[]> embed(List<String> texts)   // one call, many texts, results in the same order
```

Spring AI also offers `embed(List<Document>, options, BatchingStrategy)`, which splits by tokens automatically. We write our own small batcher instead, for two reasons:

1. We want to **retry each batch separately**, and we want to log which batch failed.
2. We want a **fixed, visible batch size** we can reason about when we estimate cost and provider limits.

Batch size is a trade-off. Bigger batches mean fewer round trips, but one bad batch wastes more work when it fails. Start with 64 and measure.

Two provider limits matter. Each input must fit the model's input limit (about 8k tokens for this model; our chunks are about 500, so there is a large margin). Each request also has a total token limit. Check both in your provider's docs before you raise the batch size.

### 3.3 Retries: which errors deserve another try

A retry is a second attempt at the same call after a short wait. Retrying is only useful when the next attempt could succeed.

| Error | Retry? | Reason |
|---|---|---|
| Network timeout, connection reset | Yes | Transient |
| HTTP 429 (rate limited) | Yes, slower | The provider asks us to slow down |
| HTTP 5xx (server error) | Yes | Usually transient |
| HTTP 400 (bad request), mapping rejection | **No** | The same input will fail again |
| HTTP 401/403 (bad API key) | **No** | Fail fast, fix the key |

**Exponential backoff with jitter** means waiting 0.5 s, then about 1 s, then about 2 s, with a random extra amount added to each wait. The jitter stops many clients from retrying at the same instant, which would make the overload worse.

### 3.4 Bulk indexing

Elasticsearch has a `_bulk` endpoint. It takes a sequence of operations (index, create, update, delete) and runs them in one HTTP request. A good bulk request is often sized somewhere around 5–15 MB; measure before you tune it.

The important, easy-to-miss fact is this: **a bulk request returns HTTP 200 even when some items failed.** You must check each item in the response. We do that in Section 6, Step 7.

We use the **`index` operation**, not `create`:

- `index` creates the document, or replaces it if the ID already exists. Re-running is safe.
- `create` fails with a version conflict if the ID already exists. That makes re-runs noisy.

### 3.5 Idempotency and deterministic IDs

**Idempotent** means: doing the same operation twice gives the same end state as doing it once.

We make ingestion idempotent with an ID that depends only on the content's identity, never on the run:

```
chunkId = docId + "#" + ordinal        e.g.  spring-boot:reference/actuator/endpoints#3
```

- `docId` comes from Chapter 6 (`product:page`).
- `ordinal` is the chunk's position inside the document, from Chapter 7.

Run the command twice and every chunk lands on the same ID. The second run overwrites the first with the same data. Kill the command halfway and run it again: the finished chunks are simply overwritten.

Random IDs (UUIDs) would break this. Every run would create a new copy of every chunk.

**The trap:** ordinal IDs can leave stale chunks behind. If a page shrinks from 10 chunks to 8, chunks `#8` and `#9` remain in the index. Chapter 8 does not delete them. Chapter 17 (change detection and deletes) fixes this.

### 3.6 Refresh: why search can't see new data yet

Elasticsearch writes new documents to an in-memory buffer first. A **refresh** makes them searchable, and by default it happens about every second. Forcing a refresh after every batch is slow. We refresh once, at the end of the run.

### 3.7 The cost estimate

Before we spend money, we print what the run will cost:

```
estimated cost = (estimated tokens / 1,000,000) × price per 1M tokens
```

The price lives in configuration, not in code, because prices change. The value below was the published price for `text-embedding-3-small` when this chapter was written. Check the current pricing page before you trust it.

---

## 4. Diagrams

### 4.1 The ingestion pipeline

```mermaid
flowchart LR
    A["Starter corpus<br/>(Ch 6: SourceDocument)"] --> B["HeadingAwareChunker<br/>(Ch 7)"]
    B --> C["ChunkJob list<br/>id = docId#ordinal"]
    C --> D{"Dry run?"}
    D -- yes --> E["Print counts<br/>and cost estimate"]
    D -- no --> F["Verify dimensions<br/>= 1536"]
    F --> G["Batch embed<br/>(64 texts per call)"]
    G --> H["Build index commands<br/>source map + vector"]
    H --> I["_bulk index<br/>into alias chunks"]
    I --> J{"Failed items?"}
    J -- "retryable" --> I
    J -- "permanent" --> K["Report failures<br/>exit non-zero"]
    J -- "none" --> L["Refresh alias<br/>print summary"]
```

### 4.2 One batch, with retries

```mermaid
sequenceDiagram
    participant S as IngestionService
    participant E as Embedding API (via Spring AI)
    participant ES as Elasticsearch (_bulk)

    S->>E: embed(batch of 64 texts)
    alt transient error (429 / timeout)
        E-->>S: error
        Note over S: wait with backoff + jitter, retry the same batch
        S->>E: embed(batch of 64 texts)
    end
    E-->>S: 64 vectors (same order)
    S->>ES: _bulk index 64 docs (deterministic IDs)
    ES-->>S: 200 OK, items[]
    Note over S: item 17 status 429 → retry only item 17<br/>item 40 status 400 → report, do not retry
    S->>ES: _bulk index item 17 only
    ES-->>S: 200 OK
```

---

## 5. Versions assumed

| Component | Version | Notes |
|---|---|---|
| Java | 21 | As pinned in Chapter 4 |
| Spring Boot | 4.1.0 | As recorded in Chapter 4 (`docs/versions.md`) |
| Spring AI | 2.0.x | I checked the 2.0.1 API docs for `EmbeddingModel`. Use the same patch line as `docs/versions.md` |
| Spring AI model starter | `spring-ai-starter-model-openai` | Verify the artifact name in the Spring AI 2.0 reference before you build |
| Elasticsearch server | 9.x | Exact patch in `docs/versions.md`, pinned in `.env` |
| Elasticsearch Java client | The version Spring Boot manages (9.x line, matching the server) | Do not pin it separately |
| Embedding model | `text-embedding-3-small`, 1536 dimensions | Dimension must match the `dense_vector` mapping from Chapter 5 |
| Testcontainers | As managed by the Boot BOM | Used for the Elasticsearch integration test |

**Assumptions about your earlier code.** I could not open your files, so I use the names from your progress notes. If yours differ, change only the lines marked `// adapt`.

| Earlier chapter | What I assume it provides |
|---|---|
| Ch 5 | Alias `chunks`, mapping fields `product`, `doc_id`, `source_url`, `source_commit`, `license`, `content`, and a vector field I call `embedding`. The mapping is `dynamic: strict`. `ChunkIndexInitializer` runs at startup |
| Ch 6 | `SourceDocument` with `docId()`, `product()`, `sourceUrl()`, `sourceCommit()`, `license()`. A `StarterCorpus` bean with `load()` returning `List<SourceDocument>` // adapt |
| Ch 7 | `HeadingAwareChunker.chunk(SourceDocument)` returning `List<Chunk>`, where `Chunk` has `ordinal()` and `text()`. `text()` includes the breadcrumb, as your Ch 7 notes say // adapt |

---

## 6. Hands-on

### Step 1 — Dependencies

Add the Spring AI OpenAI model starter. Everything else (Elasticsearch client, Testcontainers) should already be in your pom from Chapters 4–5.

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

Run `./mvnw dependency:tree | grep -i openai` and confirm one Spring AI OpenAI artifact appears, at the Spring AI 2.0.x version.

### Step 2 — Configuration

Add to `src/main/resources/application.yaml`:

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}          # never commit the key
      embedding:
        options:
          model: text-embedding-3-small

rag:
  ingest:
    batch-size: 64
    max-attempts: 4
    initial-backoff: 500ms
    expected-dimensions: 1536
    embedding-model-name: text-embedding-3-small
    price-per-million-tokens: 0.02        # verify on the provider pricing page
```

Create `src/main/resources/application-ingest.yaml`. This profile makes the ingestion command start without a web server. Chapter 9 adds the web server back for `/ask`.

```yaml
spring:
  main:
    web-application-type: none
```

### Step 3 — Typed configuration

```java
package com.example.rag.ingest;

import java.time.Duration;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

@ConfigurationProperties(prefix = "rag.ingest")
public record IngestProperties(
        @DefaultValue("64") int batchSize,
        @DefaultValue("4") int maxAttempts,
        @DefaultValue("500ms") Duration initialBackoff,
        @DefaultValue("1536") int expectedDimensions,
        @DefaultValue("text-embedding-3-small") String embeddingModelName,
        @DefaultValue("0.02") double pricePerMillionTokens) {
}
```

Register it on the main application class, or add `@ConfigurationPropertiesScan` to it.

### Step 4 — A small retry helper

We write this by hand so you can see every rule. Libraries such as Spring Retry or Resilience4j do the same job; Section 7 covers when to switch.

```java
package com.example.rag.ingest;

import java.time.Duration;
import java.util.concurrent.ThreadLocalRandom;
import java.util.function.Supplier;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public final class Retry {

    private static final Logger log = LoggerFactory.getLogger(Retry.class);

    private Retry() {
    }

    /**
     * Runs the action. If it throws a RuntimeException, waits (exponential backoff + jitter)
     * and tries again, up to maxAttempts total. Use only for calls that are safe to repeat.
     */
    public static <T> T run(String label, int maxAttempts, Duration initialBackoff, Supplier<T> action) {
        long backoffMs = initialBackoff.toMillis();
        for (int attempt = 1; ; attempt++) {
            try {
                return action.get();
            } catch (RuntimeException e) {
                if (attempt >= maxAttempts) {
                    throw new IngestException(label + " failed after " + attempt + " attempts", e);
                }
                long sleepMs = backoffMs + ThreadLocalRandom.current().nextLong(backoffMs / 2 + 1);
                log.warn("{} attempt {} failed ({}); retrying in {} ms",
                        label, attempt, e.getMessage(), sleepMs);
                pause(Duration.ofMillis(sleepMs));
                backoffMs *= 2;
            }
        }
    }

    public static void pause(Duration d) {
        try {
            Thread.sleep(d.toMillis());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IngestException("interrupted while waiting to retry", e);
        }
    }
}
```

```java
package com.example.rag.ingest;

public class IngestException extends RuntimeException {
    public IngestException(String message) { super(message); }
    public IngestException(String message, Throwable cause) { super(message, cause); }
}
```

Add a small utility for splitting lists:

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;

public final class Batches {
    private Batches() {
    }

    public static <T> List<List<T>> partition(List<T> items, int size) {
        List<List<T>> out = new ArrayList<>();
        for (int i = 0; i < items.size(); i += size) {
            out.add(items.subList(i, Math.min(i + size, items.size())));
        }
        return out;
    }
}
```

### Step 5 — The batch embedder

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Component;

@Component
public class BatchEmbedder {

    private final EmbeddingModel model;
    private final IngestProperties props;

    public BatchEmbedder(EmbeddingModel model, IngestProperties props) {
        this.model = model;
        this.props = props;
    }

    /** Fail fast if the model's output size does not match the index mapping (Chapter 5). */
    public void verifyDimensions() {
        int actual = model.dimensions();
        if (actual != props.expectedDimensions()) {
            throw new IllegalStateException("Embedding model returns " + actual
                    + " dimensions but the index expects " + props.expectedDimensions()
                    + ". Do not index. Create a new index version (Chapter 19).");
        }
    }

    /** Returns one vector per input text, in the same order. */
    public List<float[]> embedAll(List<String> texts) {
        List<float[]> out = new ArrayList<>(texts.size());
        int batchNo = 0;
        for (List<String> batch : Batches.partition(texts, props.batchSize())) {
            batchNo++;
            final int n = batchNo;
            List<float[]> vectors = Retry.run(
                    "embed batch " + n + " (" + batch.size() + " texts)",
                    props.maxAttempts(), props.initialBackoff(),
                    () -> model.embed(batch));
            if (vectors.size() != batch.size()) {
                throw new IngestException("Provider returned " + vectors.size()
                        + " vectors for " + batch.size() + " texts");
            }
            out.addAll(vectors);
        }
        return out;
    }
}
```

### Step 6 — Chunk IDs, the job record and the index document

```java
package com.example.rag.ingest;

import java.nio.charset.StandardCharsets;

public final class ChunkIds {
    private static final int ES_MAX_ID_BYTES = 512;

    private ChunkIds() {
    }

    public static String of(String docId, int ordinal) {
        String id = docId + "#" + ordinal;
        if (id.getBytes(StandardCharsets.UTF_8).length > ES_MAX_ID_BYTES) {
            throw new IllegalArgumentException("Chunk id longer than " + ES_MAX_ID_BYTES + " bytes: " + id);
        }
        return id;
    }
}
```

```java
package com.example.rag.ingest;

import java.util.Map;

/** One unit of ingestion work before embedding. */
public record ChunkJob(String id, String text, SourceDocument doc) {
}

/** One bulk operation: the target _id and the document body. */
public record IndexCommand(String id, Map<String, Object> source) {
}
```

Build the document body. Field names must match the Chapter 5 mapping exactly, because the mapping is strict:

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public final class IndexDocuments {

    /** Must match the vector field name in chunks-mapping.json (Chapter 5). // adapt */
    static final String VECTOR_FIELD = "embedding";

    private IndexDocuments() {
    }

    public static Map<String, Object> toSource(ChunkJob job, float[] vector) {
        SourceDocument d = job.doc();
        List<Float> vec = new ArrayList<>(vector.length);
        for (float f : vector) {
            vec.add(f);
        }
        Map<String, Object> m = new LinkedHashMap<>();
        m.put("product", d.product());
        m.put("doc_id", d.docId());
        m.put("source_url", d.sourceUrl());
        m.put("source_commit", d.sourceCommit());
        m.put("license", d.license());
        m.put("content", job.text());
        m.put(VECTOR_FIELD, vec);
        return m;
    }
}
```

Why `List<Float>` and not `float[]`? A plain list is serialized the same way by every JSON library and avoids any surprises in the client's mapper.

### Step 7 — The bulk indexer, with per-item retries

This is the most important class in the chapter. It treats a 200 response as "maybe fine" and checks every item.

```java
package com.example.rag.ingest;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.BulkRequest;
import co.elastic.clients.elasticsearch.core.BulkResponse;
import co.elastic.clients.elasticsearch.core.bulk.BulkResponseItem;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import org.springframework.stereotype.Component;

@Component
public class BulkIndexer {

    /** Write alias from Chapter 5. Writing to the alias means a future index swap needs no code change. */
    public static final String TARGET = "chunks";

    /** Item statuses that can succeed on a later attempt. */
    private static final Set<Integer> RETRYABLE = Set.of(429, 500, 502, 503, 504);

    private final ElasticsearchClient es;
    private final IngestProperties props;

    public BulkIndexer(ElasticsearchClient es, IngestProperties props) {
        this.es = es;
        this.props = props;
    }

    public IndexReport index(List<IndexCommand> commands) {
        IndexReport report = new IndexReport();
        for (List<IndexCommand> slice : Batches.partition(commands, props.batchSize())) {
            indexSlice(slice, report);
        }
        refresh();
        return report;
    }

    private void indexSlice(List<IndexCommand> slice, IndexReport report) {
        List<IndexCommand> pending = slice;
        for (int attempt = 1; !pending.isEmpty(); attempt++) {
            Map<String, IndexCommand> byId = new HashMap<>();
            for (IndexCommand c : pending) {
                byId.put(c.id(), c);
            }

            final List<IndexCommand> toSend = pending;
            BulkResponse response = Retry.run(
                    "bulk index " + toSend.size() + " docs",
                    props.maxAttempts(), props.initialBackoff(),
                    () -> sendBulk(toSend));

            List<IndexCommand> retry = new ArrayList<>();
            for (BulkResponseItem item : response.items()) {
                if (item.error() == null) {
                    report.indexed++;
                } else if (RETRYABLE.contains(item.status()) && attempt < props.maxAttempts()) {
                    retry.add(byId.get(item.id()));
                } else {
                    report.failed.add(item.id() + ": " + item.error().reason());
                }
            }
            if (!retry.isEmpty()) {
                Retry.pause(props.initialBackoff().multipliedBy(1L << (attempt - 1)));
            }
            pending = retry;
        }
    }

    private BulkResponse sendBulk(List<IndexCommand> commands) {
        BulkRequest.Builder br = new BulkRequest.Builder();
        for (IndexCommand c : commands) {
            br.operations(op -> op.index(idx -> idx
                    .index(TARGET)
                    .id(c.id())
                    .document(c.source())));
        }
        try {
            return es.bulk(br.build());
        } catch (IOException e) {
            throw new UncheckedIOException(e);   // lets Retry.run catch it
        }
    }

    private void refresh() {
        try {
            es.indices().refresh(r -> r.index(TARGET));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;

public final class IndexReport {
    public int indexed;
    public final List<String> failed = new ArrayList<>();
}
```

Read the loop in `indexSlice` slowly. Three outcomes per item: indexed, retry later, or give up. Only items with a retryable status go back in the queue, so a single bad document does not make the other 63 resend.

### Step 8 — The orchestrator and the cost estimate

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import com.example.rag.chunking.Chunk;                    // adapt: your Chapter 7 package
import com.example.rag.chunking.HeadingAwareChunker;      // adapt
import com.example.rag.source.SourceDocument;             // adapt: your Chapter 6 package
import com.example.rag.source.StarterCorpus;              // adapt

@Service
public class IngestionService {

    private static final Logger log = LoggerFactory.getLogger(IngestionService.class);

    private final StarterCorpus corpus;
    private final HeadingAwareChunker chunker;
    private final BatchEmbedder embedder;
    private final BulkIndexer indexer;
    private final IngestProperties props;

    public IngestionService(StarterCorpus corpus, HeadingAwareChunker chunker,
                            BatchEmbedder embedder, BulkIndexer indexer, IngestProperties props) {
        this.corpus = corpus;
        this.chunker = chunker;
        this.embedder = embedder;
        this.indexer = indexer;
        this.props = props;
    }

    public void ingest(boolean dryRun) {
        List<ChunkJob> jobs = new ArrayList<>();
        for (SourceDocument doc : corpus.load()) {
            for (Chunk chunk : chunker.chunk(doc)) {
                jobs.add(new ChunkJob(ChunkIds.of(doc.docId(), chunk.ordinal()), chunk.text(), doc));
            }
        }

        CostEstimate estimate = CostEstimate.of(jobs, props);
        log.info("Chunks: {}  Estimated tokens: {}  Estimated embedding cost: ${}",
                estimate.chunks(), estimate.tokens(), String.format("%.4f", estimate.usd()));

        if (dryRun) {
            log.info("Dry run: nothing embedded, nothing indexed.");
            return;
        }

        embedder.verifyDimensions();
        List<String> texts = jobs.stream().map(ChunkJob::text).toList();
        List<float[]> vectors = embedder.embedAll(texts);

        List<IndexCommand> commands = new ArrayList<>(jobs.size());
        for (int i = 0; i < jobs.size(); i++) {
            ChunkJob job = jobs.get(i);
            commands.add(new IndexCommand(job.id(), IndexDocuments.toSource(job, vectors.get(i))));
        }

        IndexReport report = indexer.index(commands);
        log.info("Indexed: {}  Failed: {}", report.indexed, report.failed.size());
        report.failed.forEach(f -> log.error("Rejected: {}", f));
        if (!report.failed.isEmpty()) {
            throw new IngestException(report.failed.size() + " chunks were rejected; see log");
        }
    }
}
```

```java
package com.example.rag.ingest;

import java.util.List;

public record CostEstimate(long chunks, long tokens, double usd) {

    /** Rough estimate: 1 token ≈ 4 characters (the same rule Chapter 7 used to size chunks). */
    public static CostEstimate of(List<ChunkJob> jobs, IngestProperties p) {
        long tokens = jobs.stream().mapToLong(j -> Math.max(1, j.text().length() / 4)).sum();
        return new CostEstimate(jobs.size(), tokens, tokens / 1_000_000.0 * p.pricePerMillionTokens());
    }
}
```

### Step 9 — The command entry point

```java
package com.example.rag.ingest;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

/** Runs only with --spring.profiles.active=ingest. Exits when done. */
@Component
@Profile("ingest")
public class IngestCommand implements ApplicationRunner {

    private final IngestionService service;

    public IngestCommand(IngestionService service) {
        this.service = service;
    }

    @Override
    public void run(ApplicationArguments args) {
        service.ingest(args.containsOption("dry-run"));
    }
}
```

If this runner throws, Spring Boot stops the application and the JVM exits with a non-zero code. That is what a CI job or a cron wrapper needs to see.

### Step 10 — Tests

**Test A: retry logic, with no network and no Elasticsearch.**

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import java.time.Duration;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.Test;

class RetryTest {

    @Test
    void retriesUntilSuccess() {
        AtomicInteger calls = new AtomicInteger();
        String result = Retry.run("flaky", 4, Duration.ofMillis(1), () -> {
            if (calls.incrementAndGet() < 3) {
                throw new RuntimeException("transient");
            }
            return "ok";
        });
        assertThat(result).isEqualTo("ok");
        assertThat(calls.get()).isEqualTo(3);
    }
}
```

**Test B: the embedder batches correctly and keeps order.** The fake model returns a vector whose first value is the text length, so we can check order.

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.Mockito.*;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.ai.embedding.EmbeddingModel;

class BatchEmbedderTest {

    @Test
    void embedsInBatchesAndKeepsOrder() {
        EmbeddingModel model = mock(EmbeddingModel.class);
        when(model.embed(anyList())).thenAnswer(inv -> {
            List<String> texts = inv.getArgument(0);
            return texts.stream().map(t -> new float[]{t.length()}).toList();
        });
        IngestProperties props = new IngestProperties(2, 3,
                java.time.Duration.ofMillis(1), 1536, "m", 0.02);

        List<float[]> out = new BatchEmbedder(model, props)
                .embedAll(List.of("a", "bb", "ccc", "dddd", "eeeee"));

        assertThat(out).hasSize(5);
        assertThat(out.get(4)[0]).isEqualTo(5f);   // last text kept its place
        verify(model, times(3)).embed(anyList());  // 2 + 2 + 1
    }
}
```

**Test C: idempotency and strict-mapping rejection, against a real Elasticsearch.** Reuse the Elasticsearch Testcontainers base class you wrote in Chapter 5. It starts the container and the app context, so `ChunkIndexInitializer` has already created the `chunks` alias.

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import co.elastic.clients.elasticsearch.ElasticsearchClient;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;

class BulkIndexerIT extends ElasticsearchIntegrationTestBase {   // adapt: Chapter 5 base class

    @Autowired BulkIndexer indexer;
    @Autowired ElasticsearchClient es;

    private static IndexCommand command(String id, String content) {
        Map<String, Object> src = new LinkedHashMap<>();
        src.put("product", "spring-boot");
        src.put("doc_id", "spring-boot:test");
        src.put("source_url", "https://example.invalid/test");
        src.put("source_commit", "test");
        src.put("license", "Apache-2.0");
        src.put("content", content);
        float[] v = new float[1536];
        v[0] = 1f;
        src.put(IndexDocuments.VECTOR_FIELD, toList(v));
        return new IndexCommand(id, src);
    }

    private static List<Float> toList(float[] v) {
        return java.util.stream.IntStream.range(0, v.length).mapToObj(i -> v[i]).toList();
    }

    @Test
    void rerunDoesNotDuplicate() throws Exception {
        List<IndexCommand> cmds = List.of(
                command("spring-boot:test#0", "alpha"),
                command("spring-boot:test#1", "beta"));

        indexer.index(cmds);
        indexer.index(cmds);

        assertThat(es.count(c -> c.index(BulkIndexer.TARGET)).count()).isEqualTo(2L);
    }

    @Test
    void unknownFieldIsRejectedNotRetried() {
        IndexCommand bad = command("spring-boot:test#9", "gamma");
        bad.source().put("not_in_mapping", "x");   // strict mapping must reject this

        IndexReport report = indexer.index(List.of(bad));

        assertThat(report.indexed).isZero();
        assertThat(report.failed).hasSize(1);
    }
}
```

Run the tests:

```bash
./mvnw -q test -Dtest='RetryTest,BatchEmbedderTest'
./mvnw -q verify -Dit.test=BulkIndexerIT     # needs Docker running
```

### Step 11 — Run it

Export your key, then run a dry run first. It makes no API calls and writes nothing.

```bash
export OPENAI_API_KEY=sk-...        # from your secrets manager, never in git
./mvnw -q -DskipTests package
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=ingest --dry-run
```

Expected output (illustrative; your numbers depend on your corpus and chunk settings):

```
Chunks: 1137  Estimated tokens: 412380  Estimated embedding cost: $0.0082
Dry run: nothing embedded, nothing indexed.
```

Check the arithmetic yourself: 412,380 / 1,000,000 × 0.02 ≈ 0.0082.

Now run it for real:

```bash
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar --spring.profiles.active=ingest
```

Expected output (illustrative):

```
Chunks: 1137  Estimated tokens: 412380  Estimated embedding cost: $0.0082
WARN  ... embed batch 9 (64 texts) attempt 1 failed (429 Too Many Requests); retrying in 512 ms
Indexed: 1137  Failed: 0
```

If you see `Indexed: ... Failed: 0` and the process exits with code 0, the run worked. Check with `echo $?`.

### Step 12 — Prove idempotency

Count the documents, run again, and count again:

```bash
curl -s localhost:9200/chunks/_count | jq .count       # e.g. 1137
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar --spring.profiles.active=ingest
curl -s localhost:9200/chunks/_count | jq .count       # still 1137
```

Then prove that an interrupted run is safe. Start the command, press Ctrl-C after a few batches, run it again to completion, and check the count is still 1137. Nothing duplicates, and nothing is left half-written under a different ID.

Last, look at one chunk to confirm the ID and fields:

```bash
curl -s "localhost:9200/chunks/_doc/spring-boot:reference%2Factuator%2Fendpoints%230" \
  | jq '._id, ._source.product, ._source.doc_id, (._source.embedding | length)'
```

Replace the ID with one from your corpus. The last value must be `1536`. The `%2F` and `%23` escapes encode `/` and `#` in the URL path.

---

## 7. Production notes

**Rate limits and quotas.** Providers limit requests per minute and tokens per minute. A 429 is normal. Our retry logic handles short bursts. For a long ingestion, you also need a pacing rule (for example, a maximum number of batches per minute) and a provider dashboard to watch usage. Add that when the corpus grows.

**Cost controls.** Always run `--dry-run` first. In Chapter 24 you will add a hard budget (`max-estimated-cost-usd`) that refuses to start if the estimate is too high. The estimate uses `chars / 4`, so it can be off by 10–20 %. Replace it with the provider's reported token usage from the embedding response metadata once you start tracking spend (Chapter 24).

**Embedding cache.** Re-embedding unchanged chunks is the most expensive mistake you can make. Chapter 8 re-embeds everything on every run. Chapter 16 stores a content hash for each document, and Chapter 17 skips unchanged chunks entirely. Do not add a cache in this chapter. It would need a mapping change, and Chapter 5's mapping is strict.

**Partial indexes are visible.** Ingestion is idempotent, but it is not atomic. While a run is in progress, users can see a mix of old and new chunks. That is acceptable for a learning project. Chapter 19 builds a new index version and swaps the alias in one step, which removes that window.

**Refresh during big loads.** For very large ingestions, teams often set the index `refresh_interval` to `-1` during the load and restore it afterwards. Measure before you do this. At our scale it is not needed.

**Bulk sizing.** Count and size both matter. A bulk request with 64 chunks of 1536 floats is roughly 1 MB of JSON, which is small. Watch the server's `http.max_content_length` (default 100 MB) if you raise the batch size a lot.

**Mapping and embedding model mismatch.** This is the most dangerous silent failure. If someone changes the embedding model, the new vectors live in a different space from the old ones, and search quality collapses without an error. The dimension check in `verifyDimensions()` catches some cases, but not a model that happens to return the same 1536 dimensions. Store the model name in the index `_meta` (Chapter 5) and check it at startup. Chapter 19 handles the full rebuild.

**Data handling.** Every chunk is sent to a third-party API. Check the provider's data-retention and training terms before you use it with anything sensitive (Chapter 1 noted this). Also remember Chapter 3: Elasticsearch documentation text, its chunks and its embeddings are never committed to the public repo.

**Failure modes to rehearse.**

| Failure | What happens | What to do |
|---|---|---|
| API key revoked mid-run | 401 on every batch; retries waste time | 401 is not retryable in a production version. Add that rule before Chapter 25 |
| Provider timeout | Retry with backoff | Set explicit client timeouts; default may be too long |
| Process killed | Some chunks indexed, some not | Re-run; deterministic IDs make it safe |
| Strict mapping rejects a field | Item-level 400 | Fix the document builder; the run exits non-zero |
| Chunker settings change | Ordinals shift; some IDs are overwritten with different text; tail chunks orphaned | Rebuild the index (Chapter 19) or delete stale IDs (Chapter 17) |

**Scale check.** At 1,137 chunks, one laptop finishes in a minute or two. At 100× (about 100,000 chunks), the run takes much longer, the raw vectors reach about 600 MB, and you start needing batched pacing, resumable runs and the Kafka and batch designs in Chapters 18–19. Say so in the interview: you built the simple version first and know where it breaks.

---

## 8. Common mistakes

1. **Trusting HTTP 200 from `_bulk`.** The request succeeded but items may have failed. Always loop over `items()`.
2. **Retrying the whole batch when one item failed.** Retry only the retryable items.
3. **Retrying 400 errors.** A mapping rejection will fail identically forever. Fail fast and report.
4. **Using random IDs.** Every run then duplicates the whole corpus.
5. **Using the `create` operation.** Re-runs fail with version conflicts. Use `index`.
6. **Refreshing after each batch.** It slows the load for no benefit. Refresh once at the end.
7. **Embedding queries with a different model than the index.** Vectors from different models are not comparable. Chapter 9 must use the same model name from config.
8. **Hard-coding the price.** Prices change. Keep it in configuration.
9. **Logging the API key or the full request body.** Logs leak secrets and make the output huge.
10. **Ignoring the dimension check.** A 768-dimension model against a 1536 index fails item by item, and the mistake looks like "random errors" unless you check first.
11. **Committing the Elasticsearch corpus or its vectors.** Chapter 3's license rule applies to embeddings too.

---

## 9. Checkpoint

### Questions

1. Why does a bulk response need item-by-item checking even when the HTTP status is 200?
2. Why do deterministic, ordinal-based IDs make re-runs safe? What can go wrong when a document gets shorter?
3. Which of these should be retried, and why: 429, 503, 400 mapping rejection, 401 bad key?
4. Why must query-time embeddings use the same model as ingestion? What symptom would you see if they did not?
5. What does a refresh do, and why do we call it once at the end instead of after every batch?

### Exercise

Add a budget guard. Add `rag.ingest.max-estimated-cost-usd` (default `0.50`). Before the embedding step, if `CostEstimate.usd()` exceeds it, throw an `IngestException` that says the estimate, the budget and the flag to raise the budget. Write a unit test with a corpus whose estimate is over budget, and assert that the embedder is never called (`verifyNoInteractions(model)`).

**Answer hints:** (1) Each item has its own status. (2) A shorter document leaves the tail ordinals in place. (3) 429 and 503 yes, 400 and 401 no. (4) Different models produce vectors in different spaces, so similarity scores become meaningless. (5) Refresh makes documents searchable; once is enough for a batch job.

---

## 10. Interview and portfolio angle

**How to explain this chapter in an interview (about 60 seconds):**

> "The ingestion job is idempotent. Each chunk gets a deterministic ID made from the document ID and its position. I send chunks to Elasticsearch in bulk, but I check every item in the response, because a bulk call can return 200 with failures inside. Only retryable items are resent, with exponential backoff and jitter. Bad documents are reported and the run exits non-zero. I also print a cost estimate before the run, and I have an integration test that runs the job twice and checks the count didn't change."

**Follow-up questions to prepare for:**

- *"What happens if the job crashes halfway?"* Re-run it. Deterministic IDs overwrite finished chunks. The only cost is repeated embedding calls.
- *"Why not use Spring AI's built-in batching?"* It is fine, and I may switch to it. I wrote my own to control retries per batch and to make the batch size visible for cost and limits.
- *"What would you change for 100× the data?"* Chunk-level change detection so unchanged chunks are never re-embedded, an index-version swap instead of in-place writes, and an event-driven pipeline with a dead-letter topic.

**What to put in the GitHub README (paste and adjust):**

```markdown
### Ingestion

`rag.ingest` runs the pipeline: load the starter corpus → chunk → batch-embed → bulk-index.

- Idempotent: chunk IDs are `docId#ordinal`; re-running overwrites rather than duplicates.
- Per-item failure handling: retryable statuses (429, 5xx) are retried with backoff and jitter; mapping rejections are reported and fail the run.
- Dry run: `--dry-run` prints chunk count, estimated tokens and estimated cost without calling any API.
- Tested: retry logic (unit), batch order (unit), idempotent rerun and strict-mapping rejection (Testcontainers).
```

---

## 11. Summary

- An embedding is a 1536-number fingerprint of a chunk. We create one per chunk through Spring AI, in batches of 64.
- Retries are for transient errors only (429, 5xx, timeouts). Permanent errors such as a mapping rejection are reported immediately.
- `_bulk` returns 200 even with item failures, so every item is checked, and only the retryable ones are resent.
- Chunk IDs are `docId#ordinal`, so the ingestion command is idempotent. The known gap is stale tail chunks, which Chapter 17 fixes.
- A dry run prints the cost estimate and dimension check before anything is spent.

**Next chapter (Chapter 9): Retrieval and the `/ask` API.** You will embed a question with the same model, run a kNN search against the `chunks` alias, pass the top chunks to a `ChatClient`, and return an answer together with its sources. That is the first working end-to-end RAG, and it is the release point for `v0.1`.

---

## 12. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 8 — Embedding and indexing
- Done: IngestionService CLI (profile ingest, --dry-run) embeds 64-text batches via Spring AI EmbeddingModel with per-batch retry and backoff; BulkIndexer sends _bulk index ops with deterministic IDs (docId#ordinal), retries only retryable items, refreshes once; cost estimate printed; tests: retry, batch order, idempotent rerun, strict-mapping rejection; tag ch08.
- Decided: index op (not create) for idempotent re-runs; own batcher over Spring AI BatchingStrategy for visible retries and cost; chars/4 token estimate kept for now; price in config; no embedding cache until Ch 16–17.
- Next / open: Ch 9 query path must embed with the same model name from config; verify OpenAI starter artifact and property keys against Spring AI 2.0 reference; replace chars/4 with a real tokenizer or provider usage in Ch 24; stale tail ordinals handled in Ch 17; record how many starter chunks fall in the top size bucket (open from Ch 7).
```
