# Chapter 19 — Spring Batch full re-indexing

**Phase 3 — Production ingestion · Estimated time: 6 hours (2 sessions) · Builds on: Chapters 5, 16, 17 (and 18 for `SourceReader`)**

- **Session A (about 3h):** Spring Batch from zero, index admin (create, settings, alias swap), batch config.
- **Session B (about 3h):** runner and CLI, validation gate, readiness guard, run it, kill it, restart it, roll it back, tests.

> **Assumed state.** No code from Ch 16–18 was attached, so I use the Chapter 17 contracts (`DocumentRegistry`, `PipelineProps`, `SourceDocument`, `Chunk`, `Embedder`) and the `SourceReader` port from Chapter 18 (an 8-line adapter over your Ch 6 loader; if you skipped Ch 18, add just that interface). Table and column names follow my Ch 17 guess; adjust to your real schema.

## Versions assumed

| Item | Version / note |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x |
| **Spring Batch** | **6.0.x** (Boot 4.1 manages it; 6.0.6 was released 2026-10-22). **Do not use 6.1 yet**: it is the Boot 4.2 line, and was still in milestones when I checked. |
| Batch starter | `spring-boot-starter-batch-jdbc` (persists job metadata in PostgreSQL). The plain `spring-boot-starter-batch` is **resourceless by default in Boot 4**: it stores nothing, so you lose restartability. |
| Elasticsearch | 9.x, Java API client |
| Embedding | Spring AI 2.0.x; the *new* model must differ from the current one for this chapter to be interesting (Ollama `nomic-embed-text`, 768 dims, from Ch 2 is free and ideal) |
| Tests | JUnit 5, Testcontainers Elasticsearch (from Ch 5) |

**Spring Batch 6 facts I verified and rely on** (they differ from older tutorials you will find, so watch for this):

- Infrastructure classes moved from `org.springframework.batch.*` to **`org.springframework.batch.infrastructure.*`** (for example `ItemWriter`, `ItemProcessor`, `Chunk`, `JdbcPagingItemReader`).
- `Job`, `JobExecution` moved to **`org.springframework.batch.core.job`**; `JobParameters` and its builder to **`...core.job.parameters`**; `Step`, `StepExecution`, `StepContribution` to **`...core.step`**.
- `JobLauncher` is deprecated; **`JobOperator` now extends it** and is what you start jobs with.
- Chunk steps are built with `new StepBuilder(name, jobRepository).<I,O>chunk(n).transactionManager(tm)` (the old `chunk(n, tm)` is deprecated).
- Tasklet steps still use `.tasklet(tasklet, transactionManager)`.
- The Batch 6 schema renamed one sequence (`BATCH_JOB_SEQ` → `BATCH_JOB_INSTANCE_SEQ`). A fresh install via the provided schema script is unaffected.

**What I could not fully verify**, so check the compile errors against your IDE's auto-import suggestions: the exact import path of `Tasklet`, `ChunkContext`, `RepeatStatus`, `JdbcPagingItemReaderBuilder` and `Order` in 6.0.6. Search by simple class name; the packages above tell you which neighborhood to look in.

---

## 1. Goal

After this chapter you can:

1. Explain Spring Batch from zero: job, step, chunk, job instance vs execution, restartability.
2. Rebuild the **entire** index into a new versioned index (`chunks_v2`) with a different embedding model or mapping, while the live system keeps serving from `chunks_v1`.
3. Validate the new index (counts and a golden-set quality gate) **before** it goes live.
4. Switch traffic with an **atomic alias swap** (zero downtime) and **roll back** in seconds.
5. Kill the job mid-run and **restart** it from where it stopped.
6. Make serving pods refuse traffic when their embedding model does not match the live index.

## 2. The simple idea

You are replacing every book's catalogue card because the library switched to a new classification system. You do not do it in the reading room while people borrow books. You build the **new card catalogue in a back room**, card by card, and write a progress sheet so a break does not restart you from card one. When the back-room catalogue is complete and spot-checked, you flip a sign on the door: "Catalogue is now in the back room's drawers". Readers never see a half-built catalogue. If the new one is bad, you flip the sign back.

## 3. Concepts, step by step

### 3.1 When do you need a full re-index?

| Change | Needs re-embedding? | Best tool |
|---|---|---|
| New embedding model, or a different `dims` | **Yes** (vectors from different models are not comparable) | **This chapter** |
| New chunking strategy | **Yes** (different chunks, different text to embed) | This chapter |
| New analyzer, new keyword fields, new HNSW settings | No | Elasticsearch **`_reindex` API** (copy documents server-side into the new mapping). Faster and cheaper. |
| Add a field to a strict mapping | No | `put mapping` (Ch 17) |

Be honest in interviews: Spring Batch is **not** the tool for "mapping-only" changes. You use it because embedding is the expensive, rate-limited, failure-prone step that Elasticsearch cannot do for you.

### 3.2 Spring Batch in five minutes

> **Spring Batch** is a framework for long-running, restartable, chunked jobs with built-in bookkeeping.

- **Job:** the whole task ("reindex everything").
- **Step:** one phase of a job. Our job has: prepare, reindex, validate, swap.
- **Chunk-oriented step:** read items one at a time, process each, collect `n` of them (the **chunk**), then **write** them all together inside one transaction. After each successful chunk, progress is committed.
- **ItemReader / ItemProcessor / ItemWriter:** the three roles. Returning `null` from a processor means "skip this item, filter it out".
- **JobParameters:** inputs of a run. **Identifying** parameters define the **JobInstance**: same job name + same identifying parameters = the same instance.
- **JobInstance vs JobExecution:** an instance is the logical run ("reindex into chunks_v2"). An **execution** is one attempt. If attempt 1 fails, you launch attempt 2 of the **same instance** and it **resumes** from the last committed chunk. A *completed* instance cannot be run again with the same parameters (a safety feature).
- **Job repository:** tables (`BATCH_JOB_INSTANCE`, `BATCH_JOB_EXECUTION`, `BATCH_STEP_EXECUTION`, ...) where all of this is stored. That is what makes restart possible.
- **ExecutionContext:** a small key/value store saved per step. The paging reader saves "last key read" there.
- **Skip policy:** which exceptions to tolerate (and how many) instead of failing the step.

### 3.3 Our job

```text
reindexJob(targetIndex, embeddingModel)
 1. prepareIndex   create chunks_v2 (idempotent), bulk-friendly settings
 2. reindexDocs    chunk step: read ACTIVE docs from the registry -> parse, chunk, embed -> bulk index into chunks_v2
 3. validate       counts match registry, golden-set hit-rate is not worse than your floor
 4. swapAlias      settings back to normal, atomic alias flip, registry fingerprints updated
```

Why **the registry is the reader** (not the file system): the registry from Ch 16 is the authoritative list of what *should* be in the index, with stable ordering and a place to track state. This is the payoff for building it.

### 3.4 Zero downtime, precisely

Search and `/ask` always use the **alias** `chunks`. An alias is a pointer to one or more indices. A single `_aliases` request containing `remove` and `add` actions is **atomic**: there is no instant at which the alias points at nothing or at both.

### 3.5 The hard part nobody mentions: the model must follow the index

Vectors are only meaningful against vectors from the **same model**. After the swap, the live index contains `nomic-embed-text` vectors, but your serving app embeds *questions* with `text-embedding-3-small`. If dimensions differ, Elasticsearch rejects the query (loud, good). If they happen to match, you get **silently garbage retrieval** (the worst failure in this whole project).

Our solution is **readiness-based coordination**:

1. Every index stores `embedding_model` and `embedding_dims` in its mapping `_meta` (you built that in Ch 5).
2. The serving app compares its configured model with the live alias's `_meta` and reports **not ready** (a health check) on mismatch.
3. Rollout order: build `chunks_v2` → deploy new-config pods (they stay **not ready**, because the alias still points at v1) → flip the alias → new pods become ready, old pods go not-ready. Traffic moves with no gap.

On a laptop this is "restart the app with the new config right after the flip". In Kubernetes (Ch 25) the readiness probe does the choreography for you.

### 3.6 The catch-up problem

While the job runs (maybe an hour), documents can change. If an incremental run writes to the alias (still v1) during that time, v2 will be missing those changes. Solutions, cheapest first:

1. **Pause ingestion** for the duration (we do this: the unique "one RUNNING run" index from Ch 17 means the reindex job takes the run slot, so no incremental run can start).
2. Dual-write to both indices during the rebuild.
3. A catch-up pass of "docs modified since the job started" before the swap.

Option 1 is simplest and right for a docs corpus. State this trade-off out loud.

## 4. Diagrams

### 4.1 Zero-downtime swap

```mermaid
flowchart LR
  subgraph Before
    A1["alias chunks"] --> V1a[("chunks_v1<br/>model A")]
  end
  subgraph Build["Back room, same time"]
    J["Batch job"] --> V2[("chunks_v2<br/>model B")]
  end
  subgraph After["After atomic swap"]
    A2["alias chunks"] --> V2b[("chunks_v2<br/>model B")]
    V1b[("chunks_v1<br/>kept for rollback")]
  end
  Before --> Build --> After
```

### 4.2 Job structure and restart

```mermaid
flowchart TD
  S["Start or restart"] --> P["Step 1: prepareIndex<br/>idempotent"]
  P --> R["Step 2: reindexDocs<br/>chunk=5 docs, commit per chunk"]
  R -->|"crash or failure"| F["Execution FAILED<br/>progress saved in job repository"]
  F -->|"restart same parameters"| R
  R --> V{"Step 3: validate<br/>counts and hit-rate floor"}
  V -->|"fail"| X["Job FAILED<br/>alias untouched"]
  V -->|"pass"| W["Step 4: swapAlias<br/>atomic flip, update registry"]
```

### 4.3 Rollout choreography

```mermaid
sequenceDiagram
  participant Job as Reindex job
  participant ES as Elasticsearch alias
  participant Old as Old pods (model A)
  participant New as New pods (model B)
  Job->>ES: build chunks_v2 (alias still on v1)
  New->>ES: readiness check: model B vs alias meta A
  Note over New: NOT READY (waiting)
  Job->>ES: atomic swap alias to v2
  Old->>ES: readiness check: model A vs alias meta B
  Note over Old: NOT READY
  New->>ES: readiness check: model B matches
  Note over New: READY, traffic moves
```

## 5. Hands-on

### 5.1 Dependencies and configuration

`pom.xml`:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-batch-jdbc</artifactId>
</dependency>
```

`application.yml`:

```yaml
spring:
  batch:
    job:
      enabled: false                 # never auto-run jobs at startup; our runner decides
    jdbc:
      initialize-schema: always      # dev only. For prod, copy the schema script into Flyway.

rag:
  reindex:
    chunk-size: 5                    # documents per transaction
    skip-limit: 20                   # poison documents tolerated before the step fails
    min-hit-rate: 0.0                # override on the CLI with --min-hit-rate=0.78
```

> **Production schema note.** `initialize-schema: always` is fine on a laptop. In real environments Flyway owns the schema: copy `org/springframework/batch/core/schema-postgresql.sql` from the `spring-batch-core` jar of **your exact version** into a Flyway migration, then set `initialize-schema: never`.

The reindex runs as a **separate profile and process** of the same application, with no web server and with the **new** embedding model configured. Create `application-reindex.yml`:

```yaml
spring:
  main:
    web-application-type: none
  ai:
    # point at the NEW model for this process (example: Ollama nomic-embed-text, 768 dims)
    ollama:
      embedding:
        options:
          model: nomic-embed-text
rag:
  index:
    verify-on-startup: false         # the Ch 5 startup check would reject the new model against v1 meta
  pipeline:
    embedding-model: nomic-embed-text
    embedding-dims: 768
  ingest:
    mode: direct
```

Adapt the `spring.ai.*` keys to whichever second provider you use. The important rules: this process embeds with the new model, and `rag.pipeline.*` describes it, so the pipeline **fingerprint** reflects reality. Make your Ch 5 `ChunkIndexInitializer` honor `rag.index.verify-on-startup` (a one-line `if`).

### 5.2 Progress table (Flyway)

The writer records every document it successfully indexed into the target index. That table gives us restart-safe progress, an audit trail, the validation numbers, and the exact list of documents whose fingerprint we may update at swap time.

`V19__reindex_progress.sql`

```sql
CREATE TABLE reindex_progress (
  target_index text        NOT NULL,
  doc_id       text        NOT NULL,
  version_id   bigint      NOT NULL,
  chunk_count  integer     NOT NULL,
  indexed_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (target_index, doc_id)
);
```

### 5.3 The target mapping

Copy your Ch 5 `chunks-mapping.json` to `chunks-mapping-v2.json` and change exactly these things:

1. `embedding.dims` → the new model's dimensions (768 for `nomic-embed-text`).
2. `_meta.embedding_model` and `_meta.embedding_dims` → the new model and dims.
3. Make sure `doc_version` (`long`) is present (Ch 17).
4. Keep `dynamic: strict` and every other field the same.

Make the file hold the full request body: `{ "settings": {...}, "mappings": {...} }`.

### 5.4 Index administration: create, tune, swap, roll back

```java
package dev.hashar.rag.reindex;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.indices.GetAliasResponse;
import co.elastic.clients.json.JsonData;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.io.ClassPathResource;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.io.InputStream;
import java.io.UncheckedIOException;
import java.util.Map;
import java.util.Set;

@Component
public class IndexAdmin {

    public static final String ALIAS = "chunks";
    private static final Logger log = LoggerFactory.getLogger(IndexAdmin.class);

    private final ElasticsearchClient es;

    public IndexAdmin(ElasticsearchClient es) { this.es = es; }

    /** Idempotent: a restart must not drop or recreate a half-built index. */
    public void createIfAbsent(String index, String mappingResource) {
        try {
            if (es.indices().exists(e -> e.index(index)).value()) {
                log.info("Index {} already exists, reusing it (restart case)", index);
                return;
            }
            try (InputStream in = new ClassPathResource(mappingResource).getInputStream()) {
                es.indices().create(c -> c.index(index).withJson(in));
            }
            log.info("Created index {}", index);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    /** Faster bulk loading: no refresh, no replicas while we build. Restored before the swap. */
    public void tuneForBulk(String index) {
        putSettings(index, "-1", "0");
    }

    public void restoreSettings(String index) {
        putSettings(index, "1s", "1");   // use 0 replicas if you run a single dev node
        try {
            es.indices().refresh(r -> r.index(index));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    private void putSettings(String index, String refreshInterval, String replicas) {
        try {
            es.indices().putSettings(s -> s.index(index).settings(st -> st
                .refreshInterval(t -> t.time(refreshInterval))
                .numberOfReplicas(replicas)));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public Set<String> indicesBehindAlias() {
        try {
            GetAliasResponse r = es.indices().getAlias(g -> g.name(ALIAS));
            return r.result().keySet();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    public long count(String indexOrAlias) {
        try {
            return es.count(c -> c.index(indexOrAlias)).count();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    /** ONE request, two actions: atomic. There is no moment with no index or two indices behind the alias. */
    public void swapAlias(String from, String to) {
        try {
            es.indices().updateAliases(u -> u
                .actions(a -> a.remove(r -> r.index(from).alias(ALIAS)))
                .actions(a -> a.add(ad -> ad.index(to).alias(ALIAS))));
            log.info("Alias {} moved {} -> {}", ALIAS, from, to);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    /** Embedding model and dims recorded in the index mapping _meta (Ch 5). */
    public Map<String, String> readMeta(String indexOrAlias) {
        try {
            var resp = es.indices().getMapping(g -> g.index(indexOrAlias));
            var mappings = resp.result().values().iterator().next().mappings();
            Map<String, JsonData> meta = mappings.meta();
            Map<String, String> out = new java.util.HashMap<>();
            meta.forEach((k, v) -> out.put(k, v.to(String.class)));
            return out;
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

> `_meta.embedding_dims` is stored as a number in your JSON; `JsonData.to(String.class)` converts it. If your Ch 5 code stored it as a string, nothing changes.

### 5.5 Batch domain types

```java
package dev.hashar.rag.reindex;

import dev.hashar.rag.ingest.Chunk;
import dev.hashar.rag.ingest.SourceDocument;
import java.util.List;

record DocRef(String docId, String product, String sourcePath, long versionId) {}

record DocChunks(DocRef ref, SourceDocument doc, List<Chunk> chunks, List<float[]> vectors) {}

/** Thrown for documents that can never succeed (unparseable, file missing). Skipped, not retried. */
class PoisonDocumentException extends RuntimeException {
    PoisonDocumentException(String msg, Throwable cause) { super(msg, cause); }
}
```

A tiny holder for the CLI parameters, which keeps us away from step-scoped bean syntax (this process is a one-shot CLI, so a singleton holder is safe):

```java
package dev.hashar.rag.reindex;

import org.springframework.stereotype.Component;

@Component
public class ReindexTarget {
    private volatile String index;
    private volatile double minHitRate;
    private volatile String previousIndex;

    public String index() { return index; }
    public double minHitRate() { return minHitRate; }
    public String previousIndex() { return previousIndex; }

    public void set(String index, double minHitRate, String previousIndex) {
        this.index = index; this.minHitRate = minHitRate; this.previousIndex = previousIndex;
    }
}
```

### 5.6 Reader, processor, writer

```java
package dev.hashar.rag.reindex;

import dev.hashar.rag.ingest.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.batch.infrastructure.item.ItemProcessor;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
class DocumentToChunksProcessor implements ItemProcessor<DocRef, DocChunks> {

    private static final Logger log = LoggerFactory.getLogger(DocumentToChunksProcessor.class);

    private final SourceReader reader;          // Ch 18 port over the Ch 6 loader
    private final HeadingAwareChunker chunker;  // Ch 7
    private final Embedder embedder;            // Ch 8 (batching + retries inside), configured for the NEW model

    DocumentToChunksProcessor(SourceReader reader, HeadingAwareChunker chunker, Embedder embedder) {
        this.reader = reader; this.chunker = chunker; this.embedder = embedder;
    }

    @Override
    public DocChunks process(DocRef ref) {
        SourceDocument doc = reader.read(ref.product(), ref.sourcePath())
            .orElseThrow(() -> new PoisonDocumentException("Source file missing: " + ref.sourcePath(), null));
        List<Chunk> chunks;
        try {
            chunks = chunker.chunk(doc);
        } catch (RuntimeException e) {
            log.error("Cannot chunk {}: {}", ref.docId(), e.toString());
            throw new PoisonDocumentException("Cannot chunk " + ref.docId(), e);
        }
        // Transient embedding errors are retried inside the embedder (Ch 8) and, if they persist,
        // fail the chunk, which fails the step: restart later. Only poison documents are skipped.
        List<float[]> vectors = embedder.embed(chunks.stream().map(Chunk::text).toList());
        return new DocChunks(ref, doc, chunks, vectors);
    }
}
```

The writer needs the target index name. Your Ch 17 `ChunkStore.upsert` always writes to the alias; add an overload to the `EsChunkStore` that takes the index name. The smallest change: give `EsChunkStore` a method `void upsertInto(String index, List<IndexedChunk> chunks)` and have `upsert(chunks)` call `upsertInto(ALIAS, chunks)`. (Expose it through a second interface, or make the batch writer depend on `EsChunkStore` directly.)

```java
package dev.hashar.rag.reindex;

import dev.hashar.rag.index.EsChunkStore;      // make this class public for this chapter
import dev.hashar.rag.ingest.IndexedChunk;
import org.springframework.batch.infrastructure.item.Chunk;
import org.springframework.batch.infrastructure.item.ItemWriter;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.ArrayList;
import java.util.List;
import java.util.stream.IntStream;

@Component
class BulkIndexWriter implements ItemWriter<DocChunks> {

    private final EsChunkStore store;
    private final ReindexTarget target;
    private final JdbcClient jdbc;

    BulkIndexWriter(EsChunkStore store, ReindexTarget target, JdbcClient jdbc) {
        this.store = store; this.target = target; this.jdbc = jdbc;
    }

    @Override
    @Transactional
    public void write(Chunk<? extends DocChunks> batch) {
        List<IndexedChunk> all = new ArrayList<>();
        for (DocChunks dc : batch.getItems()) {
            // docVersion = the registry version this index is built from (unchanged by a reindex)
            IntStream.range(0, dc.chunks().size()).forEach(i ->
                all.add(new IndexedChunk(dc.chunks().get(i), dc.doc(), dc.vectors().get(i), dc.ref().versionId())));
        }
        store.upsertInto(target.index(), all);     // deterministic ids: a retried chunk just overwrites

        for (DocChunks dc : batch.getItems()) {
            jdbc.sql("""
                INSERT INTO reindex_progress (target_index, doc_id, version_id, chunk_count)
                VALUES (:t, :d, :v, :c)
                ON CONFLICT (target_index, doc_id)
                DO UPDATE SET version_id = EXCLUDED.version_id, chunk_count = EXCLUDED.chunk_count, indexed_at = now()""")
                .param("t", target.index()).param("d", dc.ref().docId())
                .param("v", dc.ref().versionId()).param("c", dc.chunks().size()).update();
        }
    }
}
```

Two important properties:

- **Idempotent:** if the chunk transaction rolls back after Elasticsearch accepted the bulk request, the retry rewrites the same document IDs. Elasticsearch is not part of the DB transaction; idempotency is what makes that acceptable.
- **Progress after write:** a document is recorded in `reindex_progress` only after Elasticsearch confirmed its chunks.

> `Chunk` here is Spring Batch's `Chunk` (a batch of items), unrelated to your RAG `Chunk` record from Ch 7. In real code, import one and fully qualify the other, or rename your RAG record `TextChunk`. This clash bites everyone once.

### 5.7 The job configuration

```java
package dev.hashar.rag.reindex;

import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.builder.JobBuilder;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.batch.core.step.Step;
import org.springframework.batch.core.step.builder.StepBuilder;
import org.springframework.batch.core.step.skip.LimitCheckingExceptionHierarchySkipPolicy;
import org.springframework.batch.infrastructure.item.database.JdbcPagingItemReader;
import org.springframework.batch.infrastructure.item.database.Order;
import org.springframework.batch.infrastructure.item.database.builder.JdbcPagingItemReaderBuilder;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;
import org.springframework.transaction.PlatformTransactionManager;

import javax.sql.DataSource;
import java.util.Map;
import java.util.Set;

@Configuration
@Profile("reindex")
class ReindexJobConfig {

    @Bean
    JdbcPagingItemReader<DocRef> activeDocsReader(DataSource dataSource) {
        return new JdbcPagingItemReaderBuilder<DocRef>()
            .name("activeDocsReader")                       // key prefix for saved state: required for restart
            .dataSource(dataSource)
            .selectClause("SELECT doc_id, product, source_path, current_version_id")
            .fromClause("FROM documents")
            .whereClause("WHERE status = 'ACTIVE'")
            .sortKeys(Map.of("doc_id", Order.ASCENDING))    // unique + stable: the restart cursor
            .pageSize(50)
            .rowMapper((rs, i) -> new DocRef(rs.getString("doc_id"), rs.getString("product"),
                rs.getString("source_path"), rs.getLong("current_version_id")))
            .build();
    }

    @Bean
    Step reindexDocsStep(JobRepository jobRepository, PlatformTransactionManager tm,
                         JdbcPagingItemReader<DocRef> activeDocsReader,
                         DocumentToChunksProcessor processor, BulkIndexWriter writer,
                         @Value("${rag.reindex.chunk-size:5}") int chunkSize,
                         @Value("${rag.reindex.skip-limit:20}") int skipLimit) {
        return new StepBuilder("reindexDocs", jobRepository)
            .<DocRef, DocChunks>chunk(chunkSize)
            .transactionManager(tm)
            .reader(activeDocsReader)
            .processor(processor)
            .writer(writer)
            .faultTolerant()
            .skipPolicy(new LimitCheckingExceptionHierarchySkipPolicy(
                Set.of(PoisonDocumentException.class), skipLimit))
            .build();
    }

    @Bean
    Step prepareIndexStep(JobRepository jobRepository, PlatformTransactionManager tm, PrepareIndexTasklet t) {
        return new StepBuilder("prepareIndex", jobRepository).tasklet(t, tm).build();
    }

    @Bean
    Step validateStep(JobRepository jobRepository, PlatformTransactionManager tm, ValidateIndexTasklet t) {
        return new StepBuilder("validate", jobRepository).tasklet(t, tm).build();
    }

    @Bean
    Step swapAliasStep(JobRepository jobRepository, PlatformTransactionManager tm, SwapAliasTasklet t) {
        return new StepBuilder("swapAlias", jobRepository).tasklet(t, tm).build();
    }

    @Bean
    Job reindexJob(JobRepository jobRepository, Step prepareIndexStep, Step reindexDocsStep,
                   Step validateStep, Step swapAliasStep) {
        return new JobBuilder("reindexJob", jobRepository)
            .start(prepareIndexStep)
            .next(reindexDocsStep)
            .next(validateStep)
            .next(swapAliasStep)
            .build();
    }
}
```

Why these choices:

- **Chunk size 5 documents**, not 5 chunks. One "item" is a document that may hold 20 text chunks, so a batch commit covers about 100 text chunks per Elasticsearch bulk request. Tune by watching embedding-API latency.
- **Sort key `doc_id`:** the paging reader saves "last `doc_id` seen" in the execution context. It must be unique and ordered.
- **Skip policy** only for `PoisonDocumentException`. Any other exception (an Elasticsearch outage, an expired API key) **fails the step**, which is what you want: do not silently skip hundreds of documents because the embedding provider is down.

### 5.8 The three tasklets

```java
package dev.hashar.rag.reindex;

import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.StepContribution;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.infrastructure.repeat.RepeatStatus;
import org.springframework.stereotype.Component;

@Component
class PrepareIndexTasklet implements Tasklet {
    private final IndexAdmin admin;
    private final ReindexTarget target;

    PrepareIndexTasklet(IndexAdmin admin, ReindexTarget target) { this.admin = admin; this.target = target; }

    @Override
    public RepeatStatus execute(StepContribution c, ChunkContext ctx) {
        admin.createIfAbsent(target.index(), "chunks-mapping-v2.json");
        admin.tuneForBulk(target.index());
        return RepeatStatus.FINISHED;
    }
}
```

The validation gate. `QualityGate` is a one-method port you wire to the evaluation runner from Ch 10:

```java
package dev.hashar.rag.reindex;

public interface QualityGate {
    /** Run the golden set (Ch 10) against the given index and return hit-rate@5. Must embed queries with the NEW model. */
    double hitRateAt5(String index);
}
```

```java
package dev.hashar.rag.reindex;

import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.StepContribution;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.infrastructure.repeat.RepeatStatus;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;

@Component
class ValidateIndexTasklet implements Tasklet {

    private final IndexAdmin admin;
    private final ReindexTarget target;
    private final JdbcClient jdbc;
    private final QualityGate gate;

    ValidateIndexTasklet(IndexAdmin admin, ReindexTarget target, JdbcClient jdbc, QualityGate gate) {
        this.admin = admin; this.target = target; this.jdbc = jdbc; this.gate = gate;
    }

    @Override
    public RepeatStatus execute(StepContribution c, ChunkContext ctx) {
        admin.restoreSettings(target.index());            // refresh so counts and searches are exact

        long expected = jdbc.sql("SELECT COALESCE(SUM(chunk_count),0) FROM reindex_progress WHERE target_index=:t")
            .param("t", target.index()).query(Long.class).single();
        long actual = admin.count(target.index());
        if (expected != actual) {
            throw new IllegalStateException("Chunk count mismatch in %s: registry says %d, index has %d"
                .formatted(target.index(), expected, actual));
        }

        long activeDocs = jdbc.sql("SELECT count(*) FROM documents WHERE status='ACTIVE'").query(Long.class).single();
        long indexedDocs = jdbc.sql("SELECT count(*) FROM reindex_progress WHERE target_index=:t")
            .param("t", target.index()).query(Long.class).single();
        long missing = activeDocs - indexedDocs;
        // skipped poison docs are allowed up to the skip limit; the step already enforced that
        System.out.printf("Validation: %d chunks indexed, %d of %d active docs (missing %d)%n",
            actual, indexedDocs, activeDocs, missing);

        double hit = gate.hitRateAt5(target.index());
        if (hit < target.minHitRate()) {
            throw new IllegalStateException("Quality gate failed: hit-rate@5 %.3f < required %.3f"
                .formatted(hit, target.minHitRate()));
        }
        System.out.printf("Quality gate passed: hit-rate@5 = %.3f (floor %.3f)%n", hit, target.minHitRate());
        return RepeatStatus.FINISHED;
    }
}
```

The swap:

```java
package dev.hashar.rag.reindex;

import dev.hashar.rag.ingest.PipelineProps;
import org.springframework.batch.core.scope.context.ChunkContext;
import org.springframework.batch.core.step.StepContribution;
import org.springframework.batch.core.step.tasklet.Tasklet;
import org.springframework.batch.infrastructure.repeat.RepeatStatus;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;

import java.util.Set;

@Component
class SwapAliasTasklet implements Tasklet {

    private final IndexAdmin admin;
    private final ReindexTarget target;
    private final JdbcClient jdbc;
    private final PipelineProps props;

    SwapAliasTasklet(IndexAdmin admin, ReindexTarget target, JdbcClient jdbc, PipelineProps props) {
        this.admin = admin; this.target = target; this.jdbc = jdbc; this.props = props;
    }

    @Override
    public RepeatStatus execute(StepContribution c, ChunkContext ctx) {
        Set<String> current = admin.indicesBehindAlias();
        if (current.contains(target.index())) {
            return RepeatStatus.FINISHED;                    // restart after a completed swap: nothing to do
        }
        if (current.size() != 1) {
            throw new IllegalStateException("Expected exactly one index behind alias, found " + current);
        }
        String old = current.iterator().next();
        target.set(target.index(), target.minHitRate(), old);

        admin.swapAlias(old, target.index());                // THE moment of truth

        // Only now may the registry claim these versions were produced by the new pipeline.
        int updated = jdbc.sql("""
            UPDATE document_versions v SET pipeline_fingerprint = :fp
            FROM reindex_progress p
            WHERE p.target_index = :t AND v.id = p.version_id""")
            .param("fp", props.fingerprint()).param("t", target.index()).update();
        System.out.printf("Swapped alias %s: %s -> %s. Fingerprint updated for %d versions. Old index kept for rollback.%n",
            IndexAdmin.ALIAS, old, target.index(), updated);
        return RepeatStatus.FINISHED;
    }
}
```

Think about why the fingerprint update happens **after** the swap and only for documents in `reindex_progress`: a skipped poison document is *not* in the new index. It keeps its old fingerprint, so the next incremental run (Ch 17) sees `PIPELINE_CHANGED` for it, retries it, and surfaces the real error. The mechanism you built earlier fixes the loose end for free.

### 5.9 The runner (start or restart)

```java
package dev.hashar.rag.reindex;

import org.springframework.batch.core.BatchStatus;
import org.springframework.batch.core.job.Job;
import org.springframework.batch.core.job.JobExecution;
import org.springframework.batch.core.job.parameters.JobParameters;
import org.springframework.batch.core.job.parameters.JobParametersBuilder;
import org.springframework.batch.core.launch.JobOperator;
import org.springframework.batch.core.repository.JobRepository;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Profile;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;

@Component
@Profile("reindex")
class ReindexRunner implements ApplicationRunner {

    private final JobOperator jobOperator;
    private final JobRepository jobRepository;
    private final Job reindexJob;
    private final ReindexTarget target;
    private final JdbcClient jdbc;
    private final ApplicationContext ctx;

    ReindexRunner(JobOperator jobOperator, JobRepository jobRepository, Job reindexJob,
                  ReindexTarget target, JdbcClient jdbc, ApplicationContext ctx) {
        this.jobOperator = jobOperator; this.jobRepository = jobRepository; this.reindexJob = reindexJob;
        this.target = target; this.jdbc = jdbc; this.ctx = ctx;
    }

    @Override
    public void run(ApplicationArguments args) {
        String index = single(args, "target");                                  // --target=chunks_v2
        double minHit = args.containsOption("min-hit-rate")
            ? Double.parseDouble(single(args, "min-hit-rate")) : 0.0;
        target.set(index, minHit, null);

        // Take the global "one RUNNING run" slot (unique index from Ch 17) so no incremental run overlaps us.
        long runId = jdbc.sql("""
            INSERT INTO ingestion_runs (triggered_by, status, started_at)
            VALUES ('reindex', 'RUNNING', now()) RETURNING id""").query(Long.class).single();

        JobParameters params = new JobParametersBuilder()
            .addString("targetIndex", index)                                     // identifying: defines the JobInstance
            .toJobParameters();

        int exit = 1;
        try {
            JobExecution last = jobRepository.getLastJobExecution(reindexJob.getName(), params);
            JobExecution execution = (last != null && last.getStatus() == BatchStatus.FAILED)
                ? jobOperator.restart(last)                                      // resume the same instance
                : jobOperator.start(reindexJob, params);                         // a brand new instance
            System.out.println("Reindex finished with status " + execution.getStatus());
            exit = execution.getStatus() == BatchStatus.COMPLETED ? 0 : 1;
        } finally {
            jdbc.sql("UPDATE ingestion_runs SET status=:s, finished_at=now() WHERE id=:id")
                .param("s", exit == 0 ? "SUCCESS" : "FAILED").param("id", runId).update();
        }
        System.exit(SpringApplication.exit(ctx, () -> exit));                    // non-zero exit code for CI/Kubernetes Job
    }

    private static String single(ApplicationArguments a, String name) {
        var v = a.getOptionValues(name);
        if (v == null || v.size() != 1) throw new IllegalArgumentException("Missing --" + name + "=...");
        return v.get(0);
    }
}
```

Notes:

- If `getLastJobExecution` / `restart` / `start` signatures differ slightly in your 6.0.x patch, the IDE will tell you. The *ideas* are fixed: look for a `FAILED` execution of the same instance → restart it; otherwise start.
- The one-shot process exits with code 0/1, which is exactly what a Kubernetes `Job` (Ch 25) and Jenkins (Ch 26) need.
- If the process dies hard (`kill -9`), the `ingestion_runs` row stays `RUNNING`; use the stuck-run cleanup from Ch 17's production notes.

### 5.10 The readiness guard for serving pods

```java
package dev.hashar.rag.health;

import dev.hashar.rag.ingest.PipelineProps;
import dev.hashar.rag.reindex.IndexAdmin;
import org.springframework.boot.health.contributor.Health;
import org.springframework.boot.health.contributor.HealthIndicator;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component("embeddingIndexCompatibility")
@Profile("!reindex")
class EmbeddingIndexCompatibilityIndicator implements HealthIndicator {

    private final IndexAdmin admin;
    private final PipelineProps props;

    EmbeddingIndexCompatibilityIndicator(IndexAdmin admin, PipelineProps props) {
        this.admin = admin; this.props = props;
    }

    @Override
    public Health health() {
        Map<String, String> meta = admin.readMeta(IndexAdmin.ALIAS);
        String indexModel = meta.get("embedding_model");
        String indexDims = meta.get("embedding_dims");
        boolean ok = props.embeddingModel().equals(indexModel)
            && String.valueOf(props.embeddingDims()).equals(indexDims);
        return (ok ? Health.up() : Health.down())
            .withDetail("appModel", props.embeddingModel() + ":" + props.embeddingDims())
            .withDetail("indexModel", indexModel + ":" + indexDims)
            .build();
    }
}
```

Two things to verify for your patch: in **Boot 4** the health API moved to `org.springframework.boot.health.contributor` (I confirmed the module exists; check the exact package in your IDE), and you must add this indicator to the **readiness** group:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,embeddingIndexCompatibility
```

Now `GET /actuator/health/readiness` returns `DOWN` for any pod whose model disagrees with the live index. (The readiness endpoint reads the alias `_meta` on each probe; if you probe every second, cache the result for 30 seconds.)

### 5.11 Run it

Prerequisites: Elasticsearch, PostgreSQL up; registry filled by Ch 17's run (`SELECT count(*) FROM documents WHERE status='ACTIVE'` > 0); the serving app running on the **old** model.

```bash
# Terminal 1: serving app (old model). Readiness is UP.
./mvnw spring-boot:run
curl -s localhost:8080/actuator/health/readiness        # {"status":"UP"}

# Terminal 2: the reindex process (new model, no web server)
./mvnw spring-boot:run -Dspring-boot.run.profiles=reindex \
  -Dspring-boot.run.arguments="--target=chunks_v2 --min-hit-rate=0.50"
```

Expected output (abridged):

```text
Created index chunks_v2
... Step: [reindexDocs] executing
Validation: 311 chunks indexed, 42 of 42 active docs (missing 0)
Quality gate passed: hit-rate@5 = 0.714 (floor 0.500)
Alias chunks moved chunks_v1 -> chunks_v2
Swapped alias chunks: chunks_v1 -> chunks_v2. Fingerprint updated for 42 versions. Old index kept for rollback.
Reindex finished with status COMPLETED
```

Now the old serving app:

```bash
curl -s localhost:8080/actuator/health/readiness
# {"status":"DOWN", ... "appModel":"text-embedding-3-small:1536","indexModel":"nomic-embed-text:768"}
```

Restart the serving app with the new model configured. Readiness turns `UP`. Your `/ask` now retrieves from `chunks_v2`.

> **Dry run of the whole idea without paying:** run the job once targeting `chunks_v2` with the **same** model first. Dimensions match, so the swap is safe, and you rehearse every mechanism before touching the model.

### 5.12 Kill it and restart it

```bash
# Start the job again for a fresh target (a completed instance cannot be re-run)
./mvnw spring-boot:run -Dspring-boot.run.profiles=reindex -Dspring-boot.run.arguments="--target=chunks_v3"
# While it is in the reindexDocs step, press Ctrl+C or: kill -9 <pid>
```

Look at the state:

```bash
docker compose exec postgres psql -U postgres -d rag -c \
 "SELECT count(*) FROM reindex_progress WHERE target_index='chunks_v3';"
docker compose exec postgres psql -U postgres -d rag -c \
 "SELECT step_name, status, read_count, write_count, commit_count FROM batch_step_execution ORDER BY step_execution_id DESC LIMIT 3;"
```

Run the **same command again**. The log says the index already exists (reuse), and `reindexDocs` continues after the last committed `doc_id`. When it finishes, `reindex_progress` has one row per document, not duplicates.

If you hard-killed it and Spring Batch refuses to restart because it still believes the old execution is `STARTED`, Spring Batch 6 has a purpose-built `JobOperator.recover(...)` for abruptly-failed executions (previously this needed manual SQL). Read its Javadoc in your version; use it instead of editing batch tables by hand.

### 5.13 Roll back

```java
// IndexAdmin usage, from a small admin command or a jshell session
admin.swapAlias("chunks_v2", "chunks_v1");
```

Better, give yourself a one-liner: a `RollbackRunner` under profile `reindex-rollback` that reads `--to=chunks_v1` and calls `admin.swapAlias(current, to)`. After rollback, the serving pods' readiness flips again (the old-model pods become ready, the new-model pods not ready). **Roll the app config back with it.**

> **Honest limits of rollback.** Rollback is only clean if **no ingestion ran between the swap and the rollback**: any incremental change after the swap exists only in `chunks_v2` (and the registry), so v1 would be missing it. This is why you keep ingestion paused during a "bake" period (say one hour or one day) after a swap, and why you keep the old index for N days before deleting it. In a bigger system you dual-write during the bake.

### 5.14 Tests

An Elasticsearch Testcontainers test for the part that must be perfect, the alias swap:

```java
package dev.hashar.rag.reindex;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
// plus whatever @ServiceConnection / @Testcontainers setup your Ch 5 tests already use

import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest   // reuse the same Elasticsearch container setup as Ch 5
class IndexAdminAliasSwapTest {

    @Autowired IndexAdmin admin;
    @Autowired ElasticsearchClient es;

    @Test
    void aliasSwapIsAtomicAndRollbackWorks() throws Exception {
        String a = "swap_test_a", b = "swap_test_b";
        for (String idx : new String[]{a, b}) es.indices().create(c -> c.index(idx));
        es.indices().updateAliases(u -> u.actions(x -> x.add(ad -> ad.index(a).alias(IndexAdmin.ALIAS))));
        es.index(i -> i.index(a).id("1").document(Map.of("marker", "A")).refresh(co.elastic.clients.elasticsearch._types.Refresh.True));
        es.index(i -> i.index(b).id("1").document(Map.of("marker", "B")).refresh(co.elastic.clients.elasticsearch._types.Refresh.True));

        assertEquals(Set.of(a), admin.indicesBehindAlias());

        admin.swapAlias(a, b);
        assertEquals(Set.of(b), admin.indicesBehindAlias());
        var hit = es.get(g -> g.index(IndexAdmin.ALIAS).id("1"), Map.class);
        assertEquals("B", hit.source().get("marker"));

        admin.swapAlias(b, a);                     // rollback
        assertEquals(Set.of(a), admin.indicesBehindAlias());
    }
}
```

> This test uses the same alias name as production data. Run it against the **test** container only (Ch 5 setup), never against your dev cluster, or you will steal the real alias.

Plus a unit test for the poison rule: `DocumentToChunksProcessor.process` throws `PoisonDocumentException` when `SourceReader.read` returns `Optional.empty()` (3 lines with Mockito), and one more asserting that an `IllegalStateException` from the embedder is **not** wrapped as poison (it must fail the step).

## 6. Production notes

- **Cost first.** Before you run the job against a paid embedding API, compute `chunks × average tokens × price per token` with the cost printout from Ch 8. A full re-embed is a *budgeted* action.
- **Rate limits and throughput.** The writer is single-threaded by default, so the embedding API is called sequentially per document. If throughput matters, the next steps are a multi-threaded step (a `TaskExecutor`; the paging reader then needs `saveState=false` and loses restartability) or **partitioning by product** (one worker slice per product, each restartable). Name this in interviews as the scaling path; do not build it for 5,000 docs.
- **Disk.** During the rebuild you hold two full indices. Check free disk against the vector size: `chunks × dims × 4 bytes` plus HNSW graph overhead (often +30–60%).
- **Bulk settings.** `refresh_interval=-1` and `replicas=0` speed up loading; forgetting to restore them (the validate step does) leaves production with no replicas and no near-real-time search. Make a test or a post-swap health check for this.
- **Metadata tables grow.** Batch metadata rows pile up; purge old executions periodically.
- **Kafka (Ch 18) and the job.** Pause *discovery* and let consumer lag drain to zero **before** starting the job, otherwise queued events write to the alias (v1) mid-rebuild.
- **Idempotent everywhere.** Every step must be safe to run twice: `createIfAbsent`, deterministic IDs, upsert progress, "alias already points there" check in the swap.
- **Security.** Reindexing needs wider Elasticsearch privileges (create index, update aliases) than serving. In Ch 22/25, give the job its own credentials.

## 7. Common mistakes

1. **Using the old batch imports.** Tutorials show `org.springframework.batch.item.*` and `org.springframework.batch.core.Job`; in Batch 6 those are `...infrastructure.item.*` and `...core.job.Job`.
2. **Using `spring-boot-starter-batch` and expecting restartability.** In Boot 4 it is resourceless; use the `-jdbc` starter.
3. **No unique, stable sort key** on the paging reader, so a restart skips or repeats rows.
4. **Forgetting `.name(...)` on the reader.** Without it the saved-state keys collide and restart fails with an `IllegalArgumentException`.
5. **Skipping every exception.** An embedding outage then "succeeds" with half the documents. Skip only poison documents.
6. **Swapping the alias without validating.** An index with a truncated corpus goes live. Validate counts and quality first.
7. **Changing the embedding model in the serving app before the index.** Silent garbage retrieval or dimension errors. The readiness guard exists for this.
8. **Deleting the old index at swap time.** Then rollback is impossible. Keep it for days.
9. **Running the job while incremental ingestion runs.** The unique running-run slot (Ch 17) prevents it; do not bypass it.
10. **Confusing the two `Chunk` classes** (Spring Batch's batch of items vs your text chunk).

## 8. Checkpoint

**Questions**

1. Which kinds of change require re-embedding, and which can use the Elasticsearch `_reindex` API instead?
2. What defines a `JobInstance`, and what happens when you launch the same parameters after (a) a failed execution and (b) a completed one?
3. Why is the registry, not the file system, the job's reader?
4. After the alias swap, the old serving pods report `DOWN` on readiness. Why is this the *desired* behavior, and what failure does it prevent?
5. Rollback after two days is not clean. Why not, and what are two ways to make it safer?

**Exercise (about 1 hour).** Run the whole flow twice: (a) with the **same** model into `chunks_v2` to rehearse, then (b) with a different model into `chunks_v3`. For (b), deliberately set `--min-hit-rate` above what the new model achieves and show the job fails at `validate` with the alias untouched. Then record, in `docs/runbook-reindex.md`, the exact command sequence for "change the embedding model": pause discovery, drain, build, validate, deploy new pods (not ready), swap, verify, bake, delete old index.

## 9. Interview and portfolio angle

**How to say it (60 seconds):** "Changing the embedding model means rebuilding the whole index, because vectors from different models aren't comparable. I built that as a Spring Batch job: it reads active documents from the Postgres registry, re-chunks and re-embeds them, and bulk-indexes into a new versioned index while the live alias keeps serving the old one. Progress is committed per chunk so a crash restarts where it stopped. Before going live it validates chunk counts and runs my golden set as a quality gate, then flips the alias in one atomic request. The subtle part is that the serving app's query embeddings must match the index, so I made readiness depend on the model recorded in the index metadata: new pods wait, the alias flips, traffic moves with no gap. I also know when *not* to use Batch: mapping-only changes go through Elasticsearch's reindex API."

**README snippet**

```markdown
### Zero-downtime re-indexing (Spring Batch 6)
- Rebuilds `chunks_vN+1` from the document registry; restartable; poison docs skipped, outages fail loudly
- Quality gate (golden-set hit-rate) and count validation before an atomic alias swap
- Readiness probe compares app embedding model with the live index metadata
- Runbook: docs/runbook-reindex.md
```

## 10. Summary

- A full re-index is needed when vectors or chunks change; for mapping-only changes use the Elasticsearch `_reindex` API.
- Spring Batch gives chunked, restartable, observable processing: job, step, chunk, instance vs execution, saved reader state.
- Build `chunks_vN+1` in the background, validate (counts plus golden-set floor), then swap the alias atomically; keep the old index for rollback.
- The embedding model must follow the index: readiness checks make rollout order safe.
- Every step is idempotent; only poison documents are skipped, infrastructure failures fail the job.

**Next chapter (20):** Redis. We cut cost and protect the API with a query-embedding cache, an answer cache whose keys are invalidated by the index generation you just created, and a token-bucket rate limiter written as an atomic Lua script.

## 11. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 19 — Spring Batch full re-indexing
- Done: reindexJob on Spring Batch 6.0.x (prepareIndex, reindexDocs chunk step reading ACTIVE docs from the registry, validate with count check + golden-set floor, swapAlias atomic) ; IndexAdmin (create, bulk settings, atomic alias swap, meta read); reindex_progress table; restart tested; rollback documented; readiness guard comparing app embedding model with alias _meta; tag ch19.
- Decided: spring-boot-starter-batch-jdbc (Boot 4 default starter is resourceless); skip only PoisonDocumentException; ingestion paused during rebuild via the one-RUNNING-run index; fingerprints updated only for docs present in the new index; old index kept for rollback.
- Next / open: Ch 20 bumps a corpus-version counter after swap and after each ingestion run; wire QualityGate to the Ch 10 runner; verify Batch 6.0.x import paths and JobOperator restart API on your patch; partitioning by product is the scale-out path (not built).
```
