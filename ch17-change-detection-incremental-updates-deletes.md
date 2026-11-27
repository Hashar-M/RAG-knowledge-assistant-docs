# Chapter 17 — Change detection, incremental updates and deletes

**Phase 3 — Production ingestion · Estimated time: 7 hours (2 sessions) · Builds on: Chapters 5, 6, 7, 8, 16**

- **Session A (about 3.5h):** concepts, migration, change detector, registry code.
- **Session B (about 3.5h):** ingestor, Elasticsearch deletes, tests, the "zero embedding calls" proof, production notes.

> **Read this first: state of the code I assumed.**
> `curriculum.md` shows Chapters 1–7 as done and Chapters 8–16 as not started, and you did not attach their code. So I wrote this chapter against the *deliverables the curriculum promises* for Ch 5–8 and Ch 16, and I list every contract I rely on in "Assumed contracts" below. If your real classes differ, only the thin adapter classes change; the design does not.

## Versions assumed

| Item | Version / note |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x (4.1.2 was released on 2026-10-23; keep the patch you pinned in `docs/versions.md`) |
| Spring AI | 2.0.x (the line that shipped with Boot 4.1; you pinned 2.0.0 in Ch 1) |
| Elasticsearch / client | 9.x (your Ch 4 pin) with the Java API client (`co.elastic.clients:elasticsearch-java`, brought in by `spring-boot-starter-elasticsearch`) |
| PostgreSQL | 16 or 17 (any recent version works) |
| Flyway | via `spring-boot-starter-flyway` (**in Boot 4 the bare `flyway-core` is no longer enough**, the starter is required) |
| JDBC access | Spring `JdbcClient` (Spring Framework 7) |
| Tests | JUnit 5, Mockito (from the Boot test starter), Testcontainers (from Ch 5) |

What I verified against current sources: the Boot 4.1 line, the Flyway starter requirement, and the Boot 4 Elasticsearch client setup. What I did **not** verify: the exact shape of *your* Ch 6–8 and Ch 16 classes (see below).

---

## 1. Goal

After this chapter you can:

1. Run ingestion on a schedule and have it **do nothing** when nothing changed (zero embedding calls, zero Elasticsearch writes).
2. Re-index **only** new and modified documents, and **remove** chunks of documents that disappeared.
3. Detect that your *pipeline* changed (chunk size, parser, embedding model) even when the documents did not.
4. Survive a crash in the middle of updating a document without ever leaving it with no chunks.
5. Explain why a mass-deletion guard exists, and prove with a test that an unchanged run makes **zero** embedding calls.

## 2. The simple idea

Think of a library with a card catalogue. When a new shipment of books arrives, you do not re-shelve the whole library. You check each book's edition number against the catalogue card. Same number: leave it alone. New number: put the new edition on the shelf **first**, then throw away the old one. Book not in the shipment any more: remove it, but only if the shipment looks complete. A half-empty delivery truck should not make you burn the library.

## 3. Concepts, step by step

### 3.1 The four outcomes for a document

Every discovered document falls into exactly one bucket:

| Outcome | Meaning | Action |
|---|---|---|
| `NEW` | not in the registry (or only as a failed/deleted record) | parse, chunk, embed, index |
| `MODIFIED` | content hash differs from the registry | same as new, then remove stale chunks |
| `PIPELINE_CHANGED` | content same, but the pipeline fingerprint differs | same as modified |
| `UNCHANGED` | content and fingerprint both match | only record "seen in this run" |

Plus one more set that is not in the discovered list: **deleted** documents. They are in the registry but not in what we found.

### 3.2 What counts as "changed"?

- **Content hash** (`contentSha256`, computed over raw bytes in Ch 6). This is the authority. If the bytes are identical, the content is identical.
- **Git commit SHA** is only a cheap *pre-filter*. If the whole repository is still at the same commit as last run, you can skip the run entirely. But a different commit does **not** mean a given file changed (a commit touching one file changes the repo SHA for all of them). So the per-file hash decides.
- **Pipeline fingerprint**: a readable string such as `parser=1;chunk=500/50;embed=text-embedding-3-small:1536`. If you change the chunk size, the old chunks are now "wrong" even though the documents did not change. The fingerprint is how the system notices.

> **Term: fingerprint.** A short description of *how* something was produced. Same input plus a different fingerprint means the output is stale.

### 3.3 Write the new, then retire the old

The dangerous way: delete the document's old chunks, then index the new ones. If the process crashes in between, the document **vanishes from search**.

The safe way, which we use:

1. Register a new *version* row in PostgreSQL with status `PENDING`.
2. Embed and bulk-index the new chunks. Chunk IDs are deterministic (`docId#ordinal`, from Ch 3 and Ch 7), so chunk 0 of the new version **overwrites** chunk 0 of the old one. Every chunk also stores a `doc_version` number.
3. Delete chunks of this document whose `doc_version` is **not** the new version. This removes leftovers, for example ordinals 12 and 13 when the new version only has 12 chunks.
4. Mark the version `ACTIVE` and the previous one `SUPERSEDED`.

A crash between any two steps is safe, because the registry still holds the *old* hash until step 4. The next run sees `MODIFIED` again and repeats the work, and repeating is harmless (idempotent) because the IDs are deterministic.

### 3.4 Deletes and tombstones

If a document is in the registry but not in the discovery result, we delete its chunks from Elasticsearch and mark the registry row `DELETED` (a **tombstone**: the row stays so you can audit and so that a re-appearing document is treated as `NEW`).

Two traps:

- **Scope.** If this run only fetched Spring Boot docs, do not delete Kafka docs just because they were not in the list. Deletion is only evaluated for the **products that were fully scanned** in this run.
- **Mass-delete guard.** If a `git clone` failed halfway or a path moved, discovery returns 3 files instead of 300, and a naive diff would delete 297 documents. We abort the run if deletions exceed a threshold (20% of known docs in scope, minimum 5) unless you pass `--force`.

### 3.5 One run, many documents, partial failure

One bad document must not fail the whole run. Each document is processed in its own try/catch. The run ends as `SUCCESS` (no failures) or `PARTIAL` (some failed; they stay un-activated and are retried next run).

Only **one run at a time** is allowed. We enforce it in the database with a unique partial index, which also protects us later in Ch 19 (a full re-index must not overlap with incremental runs).

## 4. Diagrams

### 4.1 Classification

```mermaid
flowchart TD
  A["Discover docs<br/>manifest plus loader"] --> B["Load registry state<br/>for scanned products only"]
  B --> C{"In registry as ACTIVE?"}
  C -- "no" --> N["NEW"]
  C -- "yes" --> D{"Content hash equal?"}
  D -- "no" --> M["MODIFIED"]
  D -- "yes" --> E{"Pipeline fingerprint equal?"}
  E -- "no" --> P["PIPELINE_CHANGED"]
  E -- "yes" --> U["UNCHANGED<br/>touch last_seen only"]
  B --> X["In registry but not discovered"]
  X --> G{"Deletions within guard limit?"}
  G -- "yes" --> DEL["Delete chunks and tombstone row"]
  G -- "no" --> AB["Abort run:<br/>suspicious deletion"]
```

### 4.2 Updating one document safely

```mermaid
sequenceDiagram
  participant I as Ingestor
  participant R as PostgreSQL registry
  participant E as Embedder
  participant S as Elasticsearch
  I->>R: registerVersion (PENDING, version 42)
  I->>E: embed chunks
  E-->>I: vectors
  I->>S: bulk upsert, ids docId#n, doc_version 42
  Note over S: crash here: old hash still in registry, next run retries safely
  I->>S: delete where doc_id = X and doc_version != 42
  Note over S: crash here: same, retry is idempotent
  I->>R: activate version 42, supersede old
```

## 5. Hands-on

### 5.0 Assumed contracts (adapt the names, keep the shape)

| From | What I rely on |
|---|---|
| Ch 5 | Alias `chunks` → `chunks_v1`. Strict mapping with `keyword` fields `product`, `doc_id`, `source_url`, `source_commit`, `license`; text field `content`; `dense_vector` field `embedding`. |
| Ch 6 | `SourceDocument` record with accessors `docId()`, `product()`, `relativePath()`, `sourceUrl()`, `license()`, `sourceCommit()`, `contentSha256()` (plus the text/sections the chunker needs). |
| Ch 7 | `HeadingAwareChunker.chunk(SourceDocument)` returns `List<Chunk>`; `Chunk` has `chunkId()` (`docId#ordinal`) and `text()` (the embedded text, breadcrumb included). |
| Ch 8 | Something that embeds in batches with retries and bulk-indexes. I wrap it behind two small ports below. |
| Ch 16 | Tables `documents`, `document_versions`, `ingestion_runs` managed by Flyway. Column names below are my guess; **adjust the SQL to your real columns.** |

My guess for the Ch 16 tables, so you can compare:

```text
documents(doc_id PK, product, source_url, status, current_version_id, created_at)
document_versions(id bigserial PK, doc_id, content_sha256, source_commit, status, created_at)
ingestion_runs(id bigserial PK, triggered_by, status, started_at, finished_at)
```

### 5.1 Flyway migration

Rename the file to your next free version number.

`src/main/resources/db/migration/V17__incremental_ingestion.sql`

```sql
ALTER TABLE documents
  ADD COLUMN IF NOT EXISTS source_path      text,
  ADD COLUMN IF NOT EXISTS deleted_at       timestamptz,
  ADD COLUMN IF NOT EXISTS last_seen_run_id bigint;

ALTER TABLE document_versions
  ADD COLUMN IF NOT EXISTS pipeline_fingerprint text NOT NULL DEFAULT 'legacy',
  ADD COLUMN IF NOT EXISTS chunk_count          integer,
  ADD COLUMN IF NOT EXISTS run_id               bigint,
  ADD COLUMN IF NOT EXISTS error                text;

ALTER TABLE ingestion_runs
  ADD COLUMN IF NOT EXISTS summary text;

CREATE INDEX IF NOT EXISTS idx_documents_status_product ON documents (status, product);
CREATE INDEX IF NOT EXISTS idx_versions_doc ON document_versions (doc_id, id DESC);

-- Only one RUNNING run at a time (the constant expression makes all RUNNING rows collide).
CREATE UNIQUE INDEX IF NOT EXISTS one_running_run
  ON ingestion_runs ((1)) WHERE status = 'RUNNING';
```

Start the app. Flyway applies it. Check:

```bash
docker compose exec postgres psql -U postgres -d rag -c "\d document_versions"
```

Expected: `pipeline_fingerprint`, `chunk_count`, `run_id` and `error` columns exist.

### 5.2 Add `doc_version` to the Elasticsearch mapping

Your Ch 5 mapping is `dynamic: strict`, so writing an unknown field **fails**. Adding a field to a strict mapping is allowed (it is a compatible change); changing an existing field is not.

1. In `chunks-mapping.json` add, under `properties`: `"doc_version": { "type": "long" }`. (New indices, such as `chunks_v2` in Ch 19, will have it from the start.)
2. For the already-existing `chunks_v1`, add a one-time idempotent upgrade:

```java
package dev.hashar.rag.index;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.io.UncheckedIOException;

@Component
@Order(100) // after ChunkIndexInitializer from Ch 5
class DocVersionMappingUpgrade implements ApplicationRunner {
    private static final Logger log = LoggerFactory.getLogger(DocVersionMappingUpgrade.class);
    private final ElasticsearchClient es;

    DocVersionMappingUpgrade(ElasticsearchClient es) { this.es = es; }

    @Override
    public void run(ApplicationArguments args) {
        try {
            es.indices().putMapping(p -> p
                .index("chunks")
                .properties("doc_version", prop -> prop.long_(l -> l)));
            log.info("doc_version mapping ensured on alias 'chunks'");
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

Putting the same field definition again is a no-op, so this is safe on every start.

### 5.3 The pipeline fingerprint

```java
package dev.hashar.rag.ingest;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties("rag.pipeline")
public record PipelineProps(String parserVersion, int chunkMaxTokens, int chunkOverlapTokens,
                            String embeddingModel, int embeddingDims) {

    public String fingerprint() {
        return "parser=%s;chunk=%d/%d;embed=%s:%d"
            .formatted(parserVersion, chunkMaxTokens, chunkOverlapTokens, embeddingModel, embeddingDims);
    }
}
```

`application.yml`:

```yaml
rag:
  pipeline:
    parser-version: "1"        # bump by hand when you change parser behaviour
    chunk-max-tokens: 500      # keep in sync with the chunker config from Ch 7
    chunk-overlap-tokens: 50
    embedding-model: text-embedding-3-small
    embedding-dims: 1536
```

Add `@ConfigurationPropertiesScan` to your application class (or `@EnableConfigurationProperties(PipelineProps.class)`).

> **Why `parser-version` is manual:** parser code changes are invisible to hashes. When you fix the HTML `<pre>` line-break bug noted in Ch 6/7, bump this number and the next run re-processes the affected docs.

### 5.4 Domain types and ports

```java
package dev.hashar.rag.ingest;

import java.util.List;

public enum ChangeType { NEW, MODIFIED, PIPELINE_CHANGED, UNCHANGED }

public record Change(SourceDocument doc, ChangeType type) {}

public record ChangeSet(List<Change> changes, List<String> deletedDocIds) {
    public long count(ChangeType t) { return changes.stream().filter(c -> c.type() == t).count(); }
}

public record IndexedState(String docId, String contentSha256, String fingerprint) {}

public record IndexedChunk(Chunk chunk, SourceDocument doc, float[] vector, long docVersion) {}

public record RunSummary(long runId, long created, long modified, long pipelineChanged,
                         long unchanged, long deleted, long failed, long embeddedChunks) {}

public class SuspiciousDeletionException extends RuntimeException {
    public SuspiciousDeletionException(String msg) { super(msg); }
}
```

```java
package dev.hashar.rag.ingest;

import java.util.List;
import java.util.Map;
import java.util.Set;

public interface DocumentRegistry {
    long startRun(String triggeredBy);                       // throws if another run is RUNNING
    void finishRun(long runId, String status, String summary);
    Map<String, IndexedState> activeStates(Set<String> products);
    long registerVersion(SourceDocument doc, String fingerprint, long runId);  // PENDING
    void activate(String docId, long versionId, int chunkCount);
    void markFailed(long versionId, String error);
    void markDeleted(String docId, long runId);
    void touch(String docId, long runId);
}
```

```java
package dev.hashar.rag.ingest;

import java.util.List;

/** Thin port over your Ch 8 bulk indexer and Elasticsearch deletes. */
public interface ChunkStore {
    void upsert(List<IndexedChunk> chunks);
    void deleteStale(String docId, long keepVersion);
    void deleteDocument(String docId);
}
```

```java
package dev.hashar.rag.ingest;

import java.util.List;

/** Thin port over Spring AI EmbeddingModel (batching and retries live behind it, from Ch 8). */
public interface Embedder {
    List<float[]> embed(List<String> texts);
}
```

If your Ch 8 class is called something else, write a 10-line adapter that implements these ports. The ingestor below only knows the ports.

### 5.5 The change detector

```java
package dev.hashar.rag.ingest;

import org.springframework.stereotype.Component;

import java.util.*;

@Component
public class ChangeDetector {

    private static final double MAX_DELETE_RATIO = 0.20;
    private static final int MIN_DELETE_LIMIT = 5;

    private final DocumentRegistry registry;

    public ChangeDetector(DocumentRegistry registry) { this.registry = registry; }

    public ChangeSet detect(Collection<SourceDocument> discovered, Set<String> scannedProducts,
                            String fingerprint, boolean force) {
        Map<String, IndexedState> known = registry.activeStates(scannedProducts);
        List<Change> changes = new ArrayList<>();
        Set<String> seen = new HashSet<>();

        for (SourceDocument d : discovered) {
            if (!scannedProducts.contains(d.product())) {
                throw new IllegalArgumentException("Doc " + d.docId() + " is outside scanned products");
            }
            if (!seen.add(d.docId())) {
                throw new IllegalStateException("Duplicate docId in discovery: " + d.docId());
            }
            IndexedState s = known.get(d.docId());
            ChangeType type =
                s == null                                        ? ChangeType.NEW
                : !s.contentSha256().equals(d.contentSha256())   ? ChangeType.MODIFIED
                : !s.fingerprint().equals(fingerprint)           ? ChangeType.PIPELINE_CHANGED
                :                                                  ChangeType.UNCHANGED;
            changes.add(new Change(d, type));
        }

        List<String> deleted = known.keySet().stream().filter(id -> !seen.contains(id)).sorted().toList();
        int limit = Math.max(MIN_DELETE_LIMIT, (int) Math.ceil(known.size() * MAX_DELETE_RATIO));
        if (!force && deleted.size() > limit) {
            throw new SuspiciousDeletionException(
                "Refusing to delete %d of %d known docs (limit %d). Check the fetch step, or run with --force."
                    .formatted(deleted.size(), known.size(), limit));
        }
        return new ChangeSet(changes, deleted);
    }
}
```

### 5.6 The PostgreSQL registry (JdbcClient)

```java
package dev.hashar.rag.ingest;

import org.springframework.dao.DuplicateKeyException;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Transactional;

import java.util.HashMap;
import java.util.Map;
import java.util.Set;

@Repository
public class JdbcDocumentRegistry implements DocumentRegistry {

    private final JdbcClient jdbc;

    public JdbcDocumentRegistry(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Override
    public long startRun(String triggeredBy) {
        try {
            return jdbc.sql("""
                INSERT INTO ingestion_runs (triggered_by, status, started_at)
                VALUES (:by, 'RUNNING', now()) RETURNING id""")
                .param("by", triggeredBy).query(Long.class).single();
        } catch (DuplicateKeyException e) {
            throw new IllegalStateException("Another ingestion run is already RUNNING", e);
        }
    }

    @Override
    public void finishRun(long runId, String status, String summary) {
        jdbc.sql("UPDATE ingestion_runs SET status=:s, summary=:m, finished_at=now() WHERE id=:id")
            .param("s", status).param("m", summary).param("id", runId).update();
    }

    @Override
    public Map<String, IndexedState> activeStates(Set<String> products) {
        if (products.isEmpty()) return Map.of();
        Map<String, IndexedState> out = new HashMap<>();
        jdbc.sql("""
            SELECT d.doc_id, v.content_sha256, v.pipeline_fingerprint
            FROM documents d JOIN document_versions v ON v.id = d.current_version_id
            WHERE d.status = 'ACTIVE' AND d.product IN (:products)""")
            .param("products", products)
            .query((rs, i) -> new IndexedState(rs.getString(1), rs.getString(2), rs.getString(3)))
            .list().forEach(s -> out.put(s.docId(), s));
        return out;
    }

    @Override
    @Transactional
    public long registerVersion(SourceDocument d, String fingerprint, long runId) {
        // A brand-new doc starts as PENDING; an existing doc keeps its status until activate().
        jdbc.sql("""
            INSERT INTO documents (doc_id, product, source_url, source_path, status, created_at)
            VALUES (:id, :product, :url, :path, 'PENDING', now())
            ON CONFLICT (doc_id) DO UPDATE
              SET source_url = EXCLUDED.source_url, source_path = EXCLUDED.source_path""")
            .param("id", d.docId()).param("product", d.product())
            .param("url", d.sourceUrl()).param("path", d.relativePath()).update();

        return jdbc.sql("""
            INSERT INTO document_versions
              (doc_id, content_sha256, source_commit, status, pipeline_fingerprint, run_id, created_at)
            VALUES (:id, :sha, :commit, 'PENDING', :fp, :run, now()) RETURNING id""")
            .param("id", d.docId()).param("sha", d.contentSha256()).param("commit", d.sourceCommit())
            .param("fp", fingerprint).param("run", runId).query(Long.class).single();
    }

    @Override
    @Transactional
    public void activate(String docId, long versionId, int chunkCount) {
        jdbc.sql("UPDATE document_versions SET status='SUPERSEDED' WHERE doc_id=:d AND status='ACTIVE' AND id<>:v")
            .param("d", docId).param("v", versionId).update();
        jdbc.sql("UPDATE document_versions SET status='ACTIVE', chunk_count=:c, error=NULL WHERE id=:v")
            .param("c", chunkCount).param("v", versionId).update();
        jdbc.sql("""
            UPDATE documents SET current_version_id=:v, status='ACTIVE', deleted_at=NULL WHERE doc_id=:d""")
            .param("v", versionId).param("d", docId).update();
    }

    @Override
    public void markFailed(long versionId, String error) {
        jdbc.sql("UPDATE document_versions SET status='FAILED', error=:e WHERE id=:v")
            .param("e", error.length() > 2000 ? error.substring(0, 2000) : error).param("v", versionId).update();
    }

    @Override
    public void markDeleted(String docId, long runId) {
        jdbc.sql("""
            UPDATE documents SET status='DELETED', deleted_at=now(), last_seen_run_id=:r WHERE doc_id=:d""")
            .param("r", runId).param("d", docId).update();
    }

    @Override
    public void touch(String docId, long runId) {
        jdbc.sql("UPDATE documents SET last_seen_run_id=:r WHERE doc_id=:d")
            .param("r", runId).param("d", docId).update();
    }
}
```

Notice what `activate` does **not** do for a failed attempt: `current_version_id` keeps pointing at the old version, so the old hash stays in the registry and the document is retried.

### 5.7 The Elasticsearch side

Deletes first (the interesting part), then a reference bulk indexer. **If your Ch 8 indexer already exists, keep it and just add `doc_version` to the document it writes.**

```java
package dev.hashar.rag.index;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.BulkRequest;
import co.elastic.clients.elasticsearch.core.BulkResponse;
import dev.hashar.rag.ingest.ChunkStore;
import dev.hashar.rag.ingest.IndexedChunk;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Component
class EsChunkStore implements ChunkStore {

    static final String ALIAS = "chunks";
    private final ElasticsearchClient es;

    EsChunkStore(ElasticsearchClient es) { this.es = es; }

    @Override
    public void upsert(List<IndexedChunk> chunks) {
        if (chunks.isEmpty()) return;
        BulkRequest.Builder br = new BulkRequest.Builder().index(ALIAS);
        for (IndexedChunk c : chunks) {
            br.operations(op -> op.index(i -> i.id(c.chunk().chunkId()).document(source(c))));
        }
        try {
            BulkResponse resp = es.bulk(br.build());
            if (resp.errors()) {
                String first = resp.items().stream().filter(it -> it.error() != null)
                    .map(it -> it.id() + ": " + it.error().reason()).findFirst().orElse("unknown");
                throw new IllegalStateException("Bulk indexing failed, first error: " + first);
            }
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    @Override
    public void deleteStale(String docId, long keepVersion) {
        try {
            es.deleteByQuery(d -> d.index(ALIAS).refresh(true).query(q -> q.bool(b -> b
                .filter(f -> f.term(t -> t.field("doc_id").value(docId)))
                .mustNot(m -> m.term(t -> t.field("doc_version").value(keepVersion))))));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    @Override
    public void deleteDocument(String docId) {
        try {
            es.deleteByQuery(d -> d.index(ALIAS).refresh(true)
                .query(q -> q.term(t -> t.field("doc_id").value(docId))));
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }

    // Strict mapping: write ONLY fields that exist in chunks-mapping.json.
    private static Map<String, Object> source(IndexedChunk c) {
        Map<String, Object> m = new HashMap<>();
        m.put("doc_id", c.doc().docId());
        m.put("product", c.doc().product());
        m.put("source_url", c.doc().sourceUrl());
        m.put("source_commit", c.doc().sourceCommit());
        m.put("license", c.doc().license());
        m.put("content", c.chunk().text());
        m.put("embedding", c.vector());
        m.put("doc_version", c.docVersion());
        return m;
    }
}
```

> **Why `refresh(true)` on the delete?** So a search right after the run cannot see stale chunks. For big deletes at scale you would drop it and accept up to a second of staleness.

### 5.8 The incremental ingestor

```java
package dev.hashar.rag.ingest;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

import java.util.Collection;
import java.util.List;
import java.util.Set;
import java.util.stream.IntStream;

@Service
public class IncrementalIngestor {

    private static final Logger log = LoggerFactory.getLogger(IncrementalIngestor.class);

    private final DocumentRegistry registry;
    private final ChangeDetector detector;
    private final HeadingAwareChunker chunker;   // Ch 7
    private final Embedder embedder;
    private final ChunkStore store;
    private final PipelineProps props;

    public IncrementalIngestor(DocumentRegistry registry, ChangeDetector detector, HeadingAwareChunker chunker,
                               Embedder embedder, ChunkStore store, PipelineProps props) {
        this.registry = registry; this.detector = detector; this.chunker = chunker;
        this.embedder = embedder; this.store = store; this.props = props;
    }

    /** Read-only: what WOULD happen. Use it for --dry-run. */
    public ChangeSet plan(Collection<SourceDocument> discovered, Set<String> scannedProducts, boolean force) {
        return detector.detect(discovered, scannedProducts, props.fingerprint(), force);
    }

    public RunSummary run(Collection<SourceDocument> discovered, Set<String> scannedProducts, boolean force) {
        String fp = props.fingerprint();
        long runId = registry.startRun("incremental");
        long created = 0, modified = 0, pipeline = 0, unchanged = 0, deleted = 0, failed = 0, embedded = 0;
        try {
            ChangeSet cs = detector.detect(discovered, scannedProducts, fp, force);

            for (Change c : cs.changes()) {
                SourceDocument doc = c.doc();
                if (c.type() == ChangeType.UNCHANGED) {
                    registry.touch(doc.docId(), runId);
                    unchanged++;
                    continue;
                }
                try {
                    embedded += processOne(doc, fp, runId);
                    switch (c.type()) {
                        case NEW -> created++;
                        case MODIFIED -> modified++;
                        default -> pipeline++;
                    }
                } catch (RuntimeException e) {
                    failed++;
                    log.error("Failed to ingest {}: {}", doc.docId(), e.toString());
                }
            }

            for (String docId : cs.deletedDocIds()) {
                store.deleteDocument(docId);          // chunks first ...
                registry.markDeleted(docId, runId);   // ... then the tombstone
                deleted++;
            }

            String summary = "new=%d modified=%d pipeline=%d unchanged=%d deleted=%d failed=%d embeddedChunks=%d"
                .formatted(created, modified, pipeline, unchanged, deleted, failed, embedded);
            registry.finishRun(runId, failed == 0 ? "SUCCESS" : "PARTIAL", summary);
            log.info("Ingestion run {} finished: {}", runId, summary);
            return new RunSummary(runId, created, modified, pipeline, unchanged, deleted, failed, embedded);
        } catch (RuntimeException e) {
            registry.finishRun(runId, "FAILED", e.getMessage());
            throw e;
        }
    }

    /** Returns the number of chunks embedded. */
    private int processOne(SourceDocument doc, String fp, long runId) {
        long versionId = registry.registerVersion(doc, fp, runId);
        try {
            List<Chunk> chunks = chunker.chunk(doc);
            List<float[]> vectors = embedder.embed(chunks.stream().map(Chunk::text).toList());
            if (vectors.size() != chunks.size()) {
                throw new IllegalStateException("Embedder returned %d vectors for %d chunks"
                    .formatted(vectors.size(), chunks.size()));
            }
            List<IndexedChunk> indexed = IntStream.range(0, chunks.size())
                .mapToObj(i -> new IndexedChunk(chunks.get(i), doc, vectors.get(i), versionId)).toList();

            store.upsert(indexed);                         // 1. write new (overwrites same ids)
            store.deleteStale(doc.docId(), versionId);     // 2. retire leftovers of older versions
            registry.activate(doc.docId(), versionId, chunks.size()); // 3. flip the registry
            return chunks.size();
        } catch (RuntimeException e) {
            registry.markFailed(versionId, e.toString());
            throw e;
        }
    }
}
```

Read the order in `processOne` three times. Moving `activate` before `upsert` would be a bug: the registry would claim the new hash is indexed while Elasticsearch still has the old chunks, and the document would never be re-processed.

### 5.9 A command to run it

This replaces the "ingestion command" from Ch 8. The `discover()` step must **only report a product as scanned if its folder really exists and is not empty**. That is what protects you from the "failed clone deletes everything" disaster.

```java
package dev.hashar.rag.ingest;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

import java.util.*;

@Component
@Profile("ingest")
class IngestCommand implements ApplicationRunner {

    private final StarterDiscovery discovery;   // 25-line class: wraps your Ch 6 ManifestReader + DocumentLoader
    private final IncrementalIngestor ingestor;

    IngestCommand(StarterDiscovery discovery, IncrementalIngestor ingestor) {
        this.discovery = discovery; this.ingestor = ingestor;
    }

    @Override
    public void run(ApplicationArguments args) {
        boolean force = args.containsOption("force");
        boolean dry = args.containsOption("dry-run");

        Discovery found = discovery.discover();   // record Discovery(List<SourceDocument> docs, Set<String> scannedProducts)
        System.out.println("Scanned products: " + found.scannedProducts() + ", docs: " + found.docs().size());

        if (dry) {
            ChangeSet plan = ingestor.plan(found.docs(), found.scannedProducts(), force);
            for (ChangeType t : ChangeType.values()) System.out.println(t + ": " + plan.count(t));
            System.out.println("DELETE: " + plan.deletedDocIds());
            return;
        }
        System.out.println(ingestor.run(found.docs(), found.scannedProducts(), force));
    }
}
```

`StarterDiscovery.discover()` pseudocode (adapt to your Ch 6 API):

```java
Set<String> scanned = new TreeSet<>();
List<SourceDocument> docs = new ArrayList<>();
for (ProductMeta p : manifest.products()) {
    List<SourceDocument> loaded = loader.load(p);          // your Ch 6 loader
    if (loaded.isEmpty()) { log.warn("Product {} yielded 0 docs, NOT marking it scanned", p.name()); continue; }
    scanned.add(p.name());
    docs.addAll(loaded);
}
return new Discovery(docs, scanned);
```

Run it:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=ingest -Dspring-boot.run.arguments="--dry-run"
./mvnw spring-boot:run -Dspring-boot.run.profiles=ingest
./mvnw spring-boot:run -Dspring-boot.run.profiles=ingest     # second time: the point of this chapter
```

Expected output of the **second** real run:

```text
Ingestion run 2 finished: new=0 modified=0 pipeline=0 unchanged=42 deleted=0 failed=0 embeddedChunks=0
```

### 5.10 Tests: the proof

Fast Mockito tests; no containers needed. Adjust `doc(...)` to your `SourceDocument` constructor.

```java
package dev.hashar.rag.ingest;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InOrder;

import java.util.List;
import java.util.Map;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.*;
import static org.mockito.Mockito.*;

class IncrementalIngestorTest {

    static final String FP = "parser=1;chunk=500/50;embed=m:1536";
    static final Set<String> PRODUCTS = Set.of("spring-boot");

    DocumentRegistry registry = mock(DocumentRegistry.class);
    Embedder embedder = mock(Embedder.class);
    ChunkStore store = mock(ChunkStore.class);
    HeadingAwareChunker chunker = mock(HeadingAwareChunker.class);
    IncrementalIngestor ingestor;

    @BeforeEach
    void setUp() {
        PipelineProps props = new PipelineProps("1", 500, 50, "m", 1536);
        assertEquals(FP, props.fingerprint());
        when(registry.startRun(anyString())).thenReturn(1L);
        ingestor = new IncrementalIngestor(registry, new ChangeDetector(registry), chunker, embedder, store, props);
    }

    @Test
    void unchangedRunMakesZeroEmbeddingCallsAndNoWrites() {
        SourceDocument d = TestDocs.doc("spring-boot:data/nosql", "abc");
        when(registry.activeStates(PRODUCTS))
            .thenReturn(Map.of(d.docId(), new IndexedState(d.docId(), "abc", FP)));

        RunSummary s = ingestor.run(List.of(d), PRODUCTS, false);

        assertEquals(1, s.unchanged());
        assertEquals(0, s.embeddedChunks());
        verifyNoInteractions(embedder, store, chunker);
        verify(registry).touch(d.docId(), 1L);
    }

    @Test
    void modifiedDocWritesNewThenDeletesStaleThenActivates() {
        SourceDocument d = TestDocs.doc("spring-boot:data/nosql", "NEW-HASH");
        when(registry.activeStates(PRODUCTS))
            .thenReturn(Map.of(d.docId(), new IndexedState(d.docId(), "old", FP)));
        when(registry.registerVersion(d, FP, 1L)).thenReturn(42L);
        List<Chunk> chunks = TestDocs.chunks(d, 2);
        when(chunker.chunk(d)).thenReturn(chunks);
        when(embedder.embed(anyList())).thenReturn(List.of(new float[]{1f}, new float[]{2f}));

        RunSummary s = ingestor.run(List.of(d), PRODUCTS, false);

        assertEquals(1, s.modified());
        InOrder order = inOrder(store, registry);
        order.verify(store).upsert(anyList());
        order.verify(store).deleteStale(d.docId(), 42L);
        order.verify(registry).activate(d.docId(), 42L, 2);
    }

    @Test
    void pipelineChangeReprocessesEvenWhenContentIsIdentical() {
        SourceDocument d = TestDocs.doc("spring-boot:data/nosql", "same");
        when(registry.activeStates(PRODUCTS))
            .thenReturn(Map.of(d.docId(), new IndexedState(d.docId(), "same", "parser=0;old")));
        when(registry.registerVersion(any(), anyString(), anyLong())).thenReturn(7L);
        when(chunker.chunk(d)).thenReturn(TestDocs.chunks(d, 1));
        when(embedder.embed(anyList())).thenReturn(List.of(new float[]{1f}));

        assertEquals(1, ingestor.run(List.of(d), PRODUCTS, false).pipelineChanged());
    }

    @Test
    void embeddingFailureMarksVersionFailedAndOtherDocsStillRun() {
        SourceDocument bad = TestDocs.doc("spring-boot:a", "h1");
        SourceDocument good = TestDocs.doc("spring-boot:b", "h2");
        when(registry.activeStates(PRODUCTS)).thenReturn(Map.of());
        when(registry.registerVersion(eq(bad), anyString(), anyLong())).thenReturn(10L);
        when(registry.registerVersion(eq(good), anyString(), anyLong())).thenReturn(11L);
        when(chunker.chunk(any())).thenAnswer(inv -> TestDocs.chunks(inv.getArgument(0), 1));
        when(embedder.embed(anyList()))
            .thenThrow(new IllegalStateException("429 from provider"))
            .thenReturn(List.of(new float[]{1f}));

        RunSummary s = ingestor.run(List.of(bad, good), PRODUCTS, false);

        assertEquals(1, s.failed());
        assertEquals(1, s.created());
        verify(registry).markFailed(eq(10L), contains("429"));
        verify(registry, never()).activate(eq(bad.docId()), anyLong(), anyInt());
        verify(registry).finishRun(eq(1L), eq("PARTIAL"), anyString());
    }

    @Test
    void missingDocIsDeletedButMassDeletionIsRefused() {
        // 10 known docs, none discovered: 10 > max(5, 2) so the guard trips
        Map<String, IndexedState> known = new java.util.HashMap<>();
        for (int i = 0; i < 10; i++) known.put("spring-boot:d" + i, new IndexedState("spring-boot:d" + i, "h", FP));
        when(registry.activeStates(PRODUCTS)).thenReturn(known);

        assertThrows(SuspiciousDeletionException.class, () -> ingestor.run(List.of(), PRODUCTS, false));
        verify(store, never()).deleteDocument(anyString());
        verify(registry).finishRun(eq(1L), eq("FAILED"), anyString());

        // with --force it proceeds
        reset(registry);
        when(registry.startRun(anyString())).thenReturn(2L);
        when(registry.activeStates(PRODUCTS)).thenReturn(known);
        assertEquals(10, ingestor.run(List.of(), PRODUCTS, true).deleted());
    }
}
```

`TestDocs` is a 15-line helper in `src/test` that builds a `SourceDocument` from `(docId, sha)` and N dummy `Chunk`s. Write it against your records.

Run:

```bash
./mvnw -q -Dtest=IncrementalIngestorTest test
```

Expected: 5 tests pass.

## 6. Production notes

- **Cheap pre-filter.** Store the repository commit SHA per product on each run. If it equals the last successful run, skip discovery for that product entirely. Still keep the per-file hash as the authority.
- **False changes.** If you ever normalize text before hashing (strip trailing spaces, CRLF), hash the *normalized* text, or every Windows checkout looks "modified".
- **Mixed version window.** Between `upsert` and `deleteStale`, a search may see chunks of both versions of one document for a second or two. For internal docs that is fine. If it is not, add a query-time filter on the current version per doc (needs a registry join or a `current` flag), at the cost of complexity.
- **Stuck runs.** A crash leaves a `RUNNING` row, and the unique index then blocks all future runs. Add a startup step that marks `RUNNING` rows older than N hours as `ABORTED`. Do not auto-clean at run start without checking the age, or you will race a live run.
- **Embedding cost control.** Doc-level hashing is the big saver. The next saver is chunk-level reuse (hash each chunk's text and reuse the stored vector when the hash exists). It matters when one paragraph edit shifts every ordinal in a long page. Skip it for now; mention it in interviews as the next optimization.
- **Deleted and restored.** A `DELETED` row is not in `activeStates`, so a re-appearing document is `NEW`, and `activate` clears `deleted_at`.
- **Tombstone retention.** Keep tombstones (they are tiny), but purge `SUPERSEDED` and `FAILED` versions older than 30 days with a scheduled job.
- **Secrets and logs.** Never log chunk text. Log `docId`, `versionId`, counts.

## 7. Common mistakes

1. **Activating before writing.** The registry then lies about what is indexed.
2. **Delete-then-insert.** A crash in the gap erases a document from search.
3. **Treating "not discovered" as "deleted" without scoping to scanned products** (or without a guard).
4. **Hashing parsed text with a nondeterministic field** (timestamps, absolute paths). The hash changes every run and you re-embed everything.
5. **Forgetting the pipeline fingerprint.** You change the chunk size, nothing re-indexes, and your evaluation numbers silently describe a mix of two configurations.
6. **Writing a new field to a strict mapping without adding it first.** Bulk indexing fails with `strict_dynamic_mapping_exception`.
7. **Mixing matchers and raw values in one Mockito call** (`verify(x).f(1L, anyString())` throws `InvalidUseOfMatchersException`; wrap every argument in a matcher such as `eq(1L)`).

## 8. Checkpoint

**Questions**

1. Why is the content hash the authority for change, and the git SHA only a pre-filter?
2. A run crashes after `store.upsert` but before `registry.activate`. What does the next run see, and why is repeating safe?
3. Your discovery returns 12 files instead of 300 because of a failed clone. What stops the deletions, and what is the risk of `--force`?
4. You change `chunk-max-tokens` from 500 to 400 and re-run. Which bucket do all documents fall into, and what would happen if you forgot the fingerprint?
5. Why does the "one running run" rule live in the database and not in a Java `synchronized` block?

**Exercise (about 45 minutes).** Write an integration check (script or test) that proves this sequence against your real stack:
(a) run twice and show `embeddedChunks=0` the second time;
(b) edit one `.adoc` in `data/starter`, run again, and show that exactly that document's chunks were replaced (query Elasticsearch for its `doc_version` values: only the new one exists);
(c) delete one file, run, and show its chunks are gone and its registry row is `DELETED`;
(d) make the embedder throw for one document and show that the run is `PARTIAL`, the old chunks are still searchable, and the next run fixes it.

## 9. Interview and portfolio angle

**How to say it (45 seconds):** "Ingestion is incremental. Every document has a content hash and every version records a pipeline fingerprint: parser version, chunk settings, embedding model. A run classifies documents as new, modified, pipeline-changed or unchanged. Unchanged ones cost nothing; I have a test that asserts zero embedding calls. Updates are write-new-then-retire-old with deterministic chunk IDs and a `doc_version` field, so a crash never leaves a document without chunks. Deletes are scoped to the products actually scanned and guarded by a mass-deletion threshold, because a failed fetch looks exactly like 'everything was deleted'."

**README snippet**

```markdown
### Incremental ingestion
- Content-hash + pipeline-fingerprint change detection (new / modified / pipeline-changed / unchanged)
- Crash-safe updates: write new chunks, delete stale ones by `doc_version`, then flip the registry
- Tombstoned deletes with a mass-deletion guard; one run at a time (DB-enforced)
- Proven by tests: an unchanged run makes 0 embedding calls
```

## 10. Summary

- Change detection is a three-level decision: content hash, pipeline fingerprint, then "not seen" for deletes.
- The registry only records "indexed" **after** Elasticsearch has the new chunks, so every failure is retryable.
- Deterministic chunk IDs plus `doc_version` make updates idempotent and let you remove leftovers precisely.
- Deletes are scoped by scanned product and guarded against mass deletion; a failed fetch must never look like a purge.
- The proof is a test, not a claim: unchanged run, zero embedding calls.

**Next chapter (18):** discovery and processing are still one loop in one process. We split them with Kafka: a "document changed" topic, a "chunks ready" topic, idempotent consumers, retries, and a dead-letter topic with replay. I will also write the honest ADR on why Kafka is overkill for 5,000 files and what it buys you at 100× scale.

## 11. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 17 — Change detection, incremental updates and deletes
- Done: ChangeDetector (NEW/MODIFIED/PIPELINE_CHANGED/UNCHANGED + scoped deletes with mass-delete guard), IncrementalIngestor (write new, delete stale by doc_version, then activate), JdbcDocumentRegistry, EsChunkStore, V17 migration, 5 Mockito tests incl. "unchanged run = 0 embedding calls"; tag ch17.
- Decided: content hash is authority, git SHA only a pre-filter; pipeline fingerprint stored per version; strict mapping extended with doc_version; one RUNNING run enforced by a unique partial index; Ch 8-16 contracts were assumed from curriculum.md (code not attached).
- Next / open: Ch 18 splits discovery/processing with Kafka; reconcile my assumed Ch 16 column names with the real schema; chunk-level vector reuse deferred; verify HeadingAwareChunker/SourceDocument accessor names compile.
```
