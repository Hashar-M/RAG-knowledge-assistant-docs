# Chapter 16 — Document Registry in PostgreSQL

| | |
|---|---|
| **Chapter** | 16 of 29 · Phase 3 (Production ingestion) |
| **Estimated time** | 4 hours (Session A about 2h: concepts, Compose, migration. Session B about 2h: Java, wiring, tests, checkpoint) |
| **Prerequisites** | Ch 4 (Docker Compose, `.env` pinning), Ch 6 (`SourceDocument`, `contentSha256`, `docId = product:page`), Ch 8 (embed and bulk-index ingestion). Ch 10–15 are **not** required. |
| **Skill-gap tags** | SD (system design) |
| **Repo tag** | `ch16` (the `v0.3` tag comes after Ch 21) |

---

## Versions and assumptions (read first)

| Item | Assumed | Note |
|---|---|---|
| Java | 21 | Same as Ch 4. |
| Spring Boot | **4.1.0** | From your Ch 1–4 notes. Spring Framework 7 is managed by Boot. |
| Spring AI | 2.0.0 | **Not touched** in this chapter. |
| Flyway | **12.4.0** (managed by Boot 4.1.0) | Newer Flyway majors exist, but I verified that Boot manages 12.4.0. Do not override it unless you need a newer feature. |
| Flyway starter | `spring-boot-starter-flyway` **plus** `org.flywaydb:flyway-database-postgresql` | In Boot 4 Flyway moved to its own starter. The PostgreSQL support is a separate Flyway module, so without it you get an "Unsupported Database" style error. |
| PostgreSQL | **17** (`postgres:17`) | Pinned in `.env`. 18 also works, but see the volume note in step 1. |
| JDBC driver | pgjdbc (managed by Boot) | No version in your `pom.xml`. |
| Testcontainers | 2.x (managed by Boot) | PostgreSQL module is `org.testcontainers:testcontainers-postgresql`, class `org.testcontainers.postgresql.PostgreSQLContainer`. **Verify the package on your classpath** (see Common mistakes). |
| Elasticsearch | 9.x from Ch 4 | Not changed. |

**What I could not see.** You did not attach the Ch 6 or Ch 8 code, so I assume:

- `SourceDocument` exposes `docId()`, `product()`, `title()`, `sourceUrl()`, `license()`, `sourceCommit()` and `contentSha256()`. If your names differ, change **one private method** (`identityOf`) in step 6.
- Ch 8 has a method that embeds and bulk-indexes **one** document and returns how many chunks it wrote. I wrap it in a tiny interface (`DocumentIndexer`). Your Ch 8 service can implement it with a few lines.
- Ch 8 **throws** if the Elasticsearch bulk response contains item errors (a bulk call can return HTTP 200 and still fail some items). If it does not, fix that first, because this chapter marks a document `INDEXED` only when the indexer returns normally.
- The base package is `com.example.rag`. Rename to yours.

---

## 1. Goal

After this chapter you can:

- Explain why a RAG system needs a **system of record** for ingestion, separate from the search index.
- Design and migrate (with Flyway) three tables: `documents`, `document_versions`, `ingestion_runs`.
- Record, for every source document: its identity, its content hash, its source commit, its state (`INDEXING`, `INDEXED`, `FAILED`), the run that touched it, and the error if it failed.
- Handle the **dual-write problem** (PostgreSQL and Elasticsearch cannot share one transaction) with an "intent log" state machine, and find documents stuck after a crash.
- Test all of it against a real PostgreSQL with Testcontainers.

You will **not** skip unchanged documents yet. That is Chapter 17. This chapter only records what happens, so Chapter 17 has something reliable to decide from.

---

## 2. The simple idea

Elasticsearch is the **shelves** of a library: great for finding a book fast. It is a poor **card catalogue**: it cannot cheaply tell you which books you accepted last Tuesday, which delivery failed, or which edition is current.

The registry is the catalogue and the delivery ledger. Shelves can be rebuilt from the catalogue and the original sources. The catalogue is the thing you actually protect.

---

## 3. Concepts, step by step

### 3.1 Why not just ask Elasticsearch?

You could add a `registry` index to Elasticsearch. For about 42 files, a JSON file would even do. So be honest about why PostgreSQL earns its place:

| Need (Ch 17–21) | Why PostgreSQL fits |
|---|---|
| "Which documents changed since last run?" | A join and a unique constraint, not a scroll over an index. |
| Several workers (Kafka consumers, Ch 18) updating state safely | Row locks, `ON CONFLICT`, transactions. |
| Restartable full re-index (Spring Batch, Ch 19) | Spring Batch keeps its job metadata in a relational database anyway. Having PostgreSQL already running is the cheap path. |
| Ops questions ("show failures by product") | Plain SQL, with `CHECK` constraints that make bad states impossible. |
| Schema that evolves safely | Flyway. |

**The trade-off:** one more moving part to run and back up. For a v0.1 toy this would be overkill, which is why it sits in Phase 3, not Phase 1. State that out loud in interviews.

**Key mental model:** the Elasticsearch index is **derived data** (you can rebuild it from sources). The registry is **pipeline truth** (what happened, when, with which input). Back up PostgreSQL. You do not need to back up Elasticsearch to survive a disaster, you need to be able to re-run ingestion.

### 3.2 Three concepts: document, version, run

| Concept | Meaning | Analogy |
|---|---|---|
| **Document** | A stable identity: `kafka:design`, `spring-boot:data/nosql`. Survives edits. | A book title. |
| **Document version** | One specific content state of a document, identified by its **SHA-256 content hash** (Ch 6). | One edition of that book. |
| **Ingestion run** | One execution of the pipeline, with counters and an outcome. | One delivery truck trip. |

Relationships:

- A document has many versions. At most one is **current** (`documents.current_version_id` points to the latest version that finished `INDEXED`).
- A version is unique per `(document_id, content_sha256)`: the same bytes never create a second version row.
- A run touches many versions (`document_versions.last_run_id`).

**Design decision: natural key plus surrogate key.** `doc_id` (`product:page`, from Ch 6) is the natural key and is `UNIQUE`. A `BIGINT` identity `id` is the surrogate key used by foreign keys. Reason: foreign keys on a short number are cheaper and stable, while `doc_id` is what humans and Elasticsearch use. Caveat: if upstream renames a page, you see "old doc deleted, new doc added", not a rename. Ch 17 deals with that.

### 3.3 The state machine

A version is always in exactly one state:

| State | Meaning | Who sets it |
|---|---|---|
| `PENDING` | Discovered but nobody started work. **Reserved for Ch 18** (Kafka: event published, not yet consumed). Not produced in this chapter. | Ch 18 |
| `INDEXING` | A worker has started: parse, chunk, embed, bulk-index in progress. | `beginDocument` |
| `INDEXED` | Elasticsearch confirmed every chunk. | `markIndexed` |
| `FAILED` | Something threw. `error_message` has the reason. | `markFailed` |

States are stored as `TEXT` with a `CHECK` constraint, **not** a PostgreSQL `ENUM` type. Reason: adding a value to a `CHECK` list is a one-line migration, while altering a native enum has more sharp edges, and the app code stays portable.

### 3.4 The dual-write problem and the "intent log"

You must change two systems: PostgreSQL (the registry) and Elasticsearch (the chunks). There is **no transaction that spans both**. Whatever order you pick, a crash can land between the two writes.

The standard answer is an **intent log**: write the *intent* first, do the risky work, then write the *result*.

1. `INDEXING` is committed **before** any expensive or risky work.
2. Work happens (embedding API, Elasticsearch bulk).
3. `INDEXED` (or `FAILED`) is committed **after**.

| Crash point | What the registry says | What Elasticsearch has | Recovery |
|---|---|---|---|
| Before step 1 | nothing | nothing | Re-run. |
| During step 2 | `INDEXING` | maybe some chunks | Find stuck `INDEXING`, re-run. |
| After bulk succeeded, before step 3 | `INDEXING` | all chunks | Same recovery. |
| After step 3 | `INDEXED` | all chunks | Nothing to do. |

Every row of that table recovers the same way, because **chunk IDs are deterministic** (`docId#ordinal`, Ch 7/8): re-running overwrites, it never duplicates. That is why the idempotency you built in Ch 8 matters here. The registry does not make ingestion safe by itself, it makes the unsafe windows **visible**.

### 3.5 Transactions: short, never around the network

A database transaction holds a pooled connection (HikariCP default pool is 10). An embedding call can take seconds and a bulk call longer. If one transaction wrapped the whole ingestion, 10 slow documents could exhaust your pool.

Rule used in this chapter: **each registry method is its own short transaction**, and the slow work happens **between** them.

### 3.6 Data access choice: `JdbcClient`

You know JPA and MyBatis. For this registry I use Spring's `JdbcClient` (the fluent JDBC API in Spring Framework 6.1+, so it is available in Boot 4). Reasons:

- The core operations are **SQL-shaped**: `INSERT ... ON CONFLICT DO UPDATE ... RETURNING`, `SELECT ... FOR UPDATE`, atomic counters. JPA's entity lifecycle fights these.
- There are 3 small tables, no object graphs to map.
- You will see exactly which SQL runs, which helps in interviews.

JPA or MyBatis would also work. If you prefer one, keep the SQL idea and swap the repository class.

### 3.7 What a content hash can and cannot tell you

`contentSha256` (Ch 6) is a hash of the **raw file bytes**. "Same hash" means "the source file did not change". It does **not** mean "the index is up to date", because you can change your parser, chunker, or embedding model and the file bytes stay identical. Keep that in mind: Chapter 17 must decide how to treat this, and Chapter 19 handles the model-change case. The registry records enough (`last_run_id`, which points to the run and its embedding model) to start reasoning about it.

### 3.8 Flyway rules (quick, you know Flyway)

- Migrations are `V<number>__<description>.sql` under `src/main/resources/db/migration`.
- Once applied (and certainly once committed), **never edit** a migration. Flyway stores a checksum and refuses to start if it changed. Fix forward with `V2`.
- PostgreSQL runs DDL inside transactions, so a failed migration rolls back cleanly (unlike MySQL).

---

## 4. Diagrams

### 4.1 Data model

```mermaid
erDiagram
    DOCUMENTS ||--o{ DOCUMENT_VERSIONS : "has versions"
    DOCUMENTS |o--o| DOCUMENT_VERSIONS : "current_version_id"
    INGESTION_RUNS ||--o{ DOCUMENT_VERSIONS : "last_run_id"

    DOCUMENTS {
        bigint id PK
        text doc_id UK
        text product
        text title
        text source_url
        text license
        text status
        bigint current_version_id FK
        timestamptz last_seen_at
    }
    DOCUMENT_VERSIONS {
        bigint id PK
        bigint document_id FK
        text content_sha256
        text source_commit
        text status
        int chunk_count
        text error_message
        bigint last_run_id FK
    }
    INGESTION_RUNS {
        bigint id PK
        text status
        text trigger_source
        text embedding_model
        int embedding_dims
        int docs_seen
        int docs_indexed
        int docs_failed
    }
```

### 4.2 Version state machine

```mermaid
stateDiagram-v2
    [*] --> PENDING: discovered (Ch 18)
    [*] --> INDEXING: beginDocument (this chapter)
    PENDING --> INDEXING: worker picks it up
    INDEXING --> INDEXED: markIndexed
    INDEXING --> FAILED: markFailed
    FAILED --> INDEXING: next run retries
    INDEXED --> INDEXING: re-index (same hash today, skipped in Ch 17)
```

### 4.3 One document through the pipeline (intent log)

```mermaid
sequenceDiagram
    participant R as TrackedIngestion
    participant PG as PostgreSQL registry
    participant E as Embedding API
    participant ES as Elasticsearch

    R->>PG: startRun
    loop each document
        R->>PG: beginDocument (commit INDEXING)
        R->>E: embed chunks
        R->>ES: bulk index (deterministic IDs)
        alt all items ok
            R->>PG: markIndexed (INDEXED, current version)
        else any error
            R->>PG: markFailed (FAILED, message)
        end
    end
    R->>PG: finishRun (SUCCEEDED, PARTIAL or FAILED)
```

---

## 5. Hands-on

Work in your `rag-assistant` project. Create a branch `ch16-registry`.

### Step 1 — Add PostgreSQL to Docker Compose

Add to `.env` (dev-only values, and `.env` must stay gitignored as in Ch 4):

```properties
POSTGRES_VERSION=17
POSTGRES_DB=rag
POSTGRES_USER=rag
POSTGRES_PASSWORD=rag_dev_only
```

Add this service to `docker-compose.yml` next to Elasticsearch:

```yaml
  postgres:
    image: postgres:${POSTGRES_VERSION}
    container_name: rag-postgres
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - pg-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
```

And add `pg-data:` under the top-level `volumes:` (beside `es-data:`).

> **If you choose PostgreSQL 18:** the official image changed its data directory layout. Check the image's README and mount the volume at `/var/lib/postgresql` instead. With 17 the mount above is correct.

Start it:

```bash
docker compose up -d postgres
docker compose ps
```

Expected: `rag-postgres` with status `healthy` after a few seconds.

### Step 2 — Dependencies

Add to `pom.xml` (no versions, Boot manages them):

```xml
<!-- Registry: JDBC + Flyway + PostgreSQL -->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>
<dependency>
  <groupId>org.flywaydb</groupId>
  <artifactId>flyway-database-postgresql</artifactId>
  <scope>runtime</scope>
</dependency>
<dependency>
  <groupId>org.postgresql</groupId>
  <artifactId>postgresql</artifactId>
  <scope>runtime</scope>
</dependency>

<!-- Tests: real PostgreSQL -->
<dependency>
  <groupId>org.testcontainers</groupId>
  <artifactId>testcontainers-junit-jupiter</artifactId>
  <scope>test</scope>
</dependency>
<dependency>
  <groupId>org.testcontainers</groupId>
  <artifactId>testcontainers-postgresql</artifactId>
  <scope>test</scope>
</dependency>
```

(You should already have `spring-boot-starter-test` and Testcontainers for Elasticsearch from Ch 5. Keep them.)

### Step 3 — Configuration

`src/main/resources/application.yml` (merge with what you have):

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/${POSTGRES_DB:rag}
    username: ${POSTGRES_USER:rag}
    password: ${POSTGRES_PASSWORD:rag_dev_only}
  flyway:
    enabled: true          # runs db/migration at startup (fine for dev, see Production notes)

rag:
  embedding:
    model: text-embedding-3-small   # reuse the property Ch 5/8 already read, if you have one
    dims: 1536
```

### Step 4 — The migration

`src/main/resources/db/migration/V1__document_registry.sql`:

```sql
-- One execution of the ingestion pipeline.
CREATE TABLE ingestion_runs (
    id               BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status           TEXT        NOT NULL DEFAULT 'RUNNING'
                     CHECK (status IN ('RUNNING', 'SUCCEEDED', 'PARTIAL', 'FAILED')),
    trigger_source   TEXT        NOT NULL,              -- 'cli', 'scheduler', later 'kafka'
    embedding_model  TEXT        NOT NULL,
    embedding_dims   INTEGER     NOT NULL CHECK (embedding_dims > 0),
    started_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    finished_at      TIMESTAMPTZ,
    docs_seen        INTEGER     NOT NULL DEFAULT 0,
    docs_new_version INTEGER     NOT NULL DEFAULT 0,    -- content hash never seen before
    docs_same_hash   INTEGER     NOT NULL DEFAULT 0,    -- hash already known (Ch 17 will skip these)
    docs_indexed     INTEGER     NOT NULL DEFAULT 0,
    docs_failed      INTEGER     NOT NULL DEFAULT 0
);

-- Stable identity of a source document.
CREATE TABLE documents (
    id                 BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    doc_id             TEXT        NOT NULL UNIQUE,     -- natural key: product:page (Ch 6)
    product            TEXT        NOT NULL,
    title              TEXT        NOT NULL,
    source_url         TEXT        NOT NULL,
    license            TEXT        NOT NULL,
    status             TEXT        NOT NULL DEFAULT 'ACTIVE'
                       CHECK (status IN ('ACTIVE', 'DELETED')),   -- DELETED is used from Ch 17
    current_version_id BIGINT,                          -- FK added below (circular reference)
    first_seen_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_seen_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at         TIMESTAMPTZ,
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- One content state of a document, identified by its hash.
CREATE TABLE document_versions (
    id             BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    document_id    BIGINT      NOT NULL REFERENCES documents (id) ON DELETE CASCADE,
    content_sha256 TEXT        NOT NULL CHECK (content_sha256 ~ '^[0-9a-f]{64}$'),
    source_commit  TEXT,
    status         TEXT        NOT NULL DEFAULT 'PENDING'
                   CHECK (status IN ('PENDING', 'INDEXING', 'INDEXED', 'FAILED')),
    chunk_count    INTEGER     CHECK (chunk_count >= 0),
    last_run_id    BIGINT      REFERENCES ingestion_runs (id),
    error_message  TEXT,
    created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    indexed_at     TIMESTAMPTZ,
    CONSTRAINT uq_version_per_hash UNIQUE (document_id, content_sha256)
);

ALTER TABLE documents
    ADD CONSTRAINT fk_documents_current_version
    FOREIGN KEY (current_version_id) REFERENCES document_versions (id);

CREATE INDEX idx_documents_product      ON documents (product);
CREATE INDEX idx_versions_last_run      ON document_versions (last_run_id);
-- Partial index: only the rows operators care about (stuck or failed work).
CREATE INDEX idx_versions_attention     ON document_versions (status, updated_at)
    WHERE status IN ('INDEXING', 'FAILED');
```

Design notes on this file:

- I deliberately **did not** add `embedding_model` or `index_name` to `document_versions`. The run row already records the model, and you do not need per-version index names until Chapter 19. Adding them then is a nice, small real-world `V-next` migration. Do not build columns "just in case".
- Timestamps are `TIMESTAMPTZ`, always. Never `TIMESTAMP` without time zone.
- The registry stores **metadata only** (identifiers, title, URL, hash), never document text. That also keeps the Elasticsearch-docs licence rule from Chapter 3 intact.

### Step 5 — Registry code

Package `com.example.rag.registry`.

`DocumentIdentity.java`

```java
package com.example.rag.registry;

/** What the registry needs to know about a source document. Built from SourceDocument in one place. */
public record DocumentIdentity(
        String docId,
        String product,
        String title,
        String sourceUrl,
        String license,
        String sourceCommit,
        String contentSha256) {
}
```

`RegisteredVersion.java`

```java
package com.example.rag.registry;

/**
 * Result of registering a document at the start of processing.
 *
 * @param newVersion     true if this content hash had never been seen for this document
 * @param alreadyIndexed true if this exact hash was already INDEXED before this call
 *                       (Chapter 17 will use this to skip work; today we only log it)
 */
public record RegisteredVersion(long documentId, long versionId, boolean newVersion, boolean alreadyIndexed) {
}
```

`StuckVersion.java`

```java
package com.example.rag.registry;

import java.time.OffsetDateTime;

public record StuckVersion(String docId, long versionId, String contentSha256, OffsetDateTime since) {
}
```

`DocumentRegistry.java`

```java
package com.example.rag.registry;

import java.time.Duration;
import java.util.List;
import java.util.Optional;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

/**
 * The document registry: every method is its own SHORT transaction.
 * Never call the embedding API or Elasticsearch inside one of these transactions.
 */
@Service
public class DocumentRegistry {

    private static final int MAX_ERROR_CHARS = 2_000;

    private final JdbcClient jdbc;
    private final TransactionTemplate tx;

    public DocumentRegistry(JdbcClient jdbc, PlatformTransactionManager transactionManager) {
        this.jdbc = jdbc;
        this.tx = new TransactionTemplate(transactionManager);
    }

    // ---------------------------------------------------------------- runs

    public long startRun(String triggerSource, String embeddingModel, int embeddingDims) {
        return jdbc.sql("""
                INSERT INTO ingestion_runs (trigger_source, embedding_model, embedding_dims)
                VALUES (:trigger, :model, :dims)
                RETURNING id
                """)
                .param("trigger", triggerSource)
                .param("model", embeddingModel)
                .param("dims", embeddingDims)
                .query(Long.class)
                .single();
    }

    /** Computes the final status from the counters. Safe to call twice (second call is a no-op). */
    public void finishRun(long runId) {
        jdbc.sql("""
                UPDATE ingestion_runs
                   SET finished_at = now(),
                       status = CASE
                                  WHEN docs_failed = 0  THEN 'SUCCEEDED'
                                  WHEN docs_indexed = 0 THEN 'FAILED'
                                  ELSE 'PARTIAL'
                                END
                 WHERE id = :id AND status = 'RUNNING'
                """)
                .param("id", runId)
                .update();
    }

    // ----------------------------------------------------------- documents

    /**
     * Registers the document and its content version, and moves the version to INDEXING.
     * Commit this BEFORE doing any slow work: it is the "intent" record.
     */
    public RegisteredVersion beginDocument(long runId, DocumentIdentity d) {
        return tx.execute(status -> {
            long documentId = upsertDocument(d);

            Optional<Long> inserted = jdbc.sql("""
                    INSERT INTO document_versions (document_id, content_sha256, source_commit, status, last_run_id)
                    VALUES (:doc, :sha, :commit, 'INDEXING', :run)
                    ON CONFLICT (document_id, content_sha256) DO NOTHING
                    RETURNING id
                    """)
                    .param("doc", documentId)
                    .param("sha", d.contentSha256())
                    .param("commit", d.sourceCommit())
                    .param("run", runId)
                    .query(Long.class)
                    .optional();

            RegisteredVersion result;
            if (inserted.isPresent()) {
                result = new RegisteredVersion(documentId, inserted.get(), true, false);
            } else {
                // Row exists: lock it, remember how it looked, then move it back to INDEXING.
                VersionRow existing = jdbc.sql("""
                        SELECT id, status FROM document_versions
                         WHERE document_id = :doc AND content_sha256 = :sha
                           FOR UPDATE
                        """)
                        .param("doc", documentId)
                        .param("sha", d.contentSha256())
                        .query((rs, i) -> new VersionRow(rs.getLong("id"), rs.getString("status")))
                        .single();

                jdbc.sql("""
                        UPDATE document_versions
                           SET status = 'INDEXING', error_message = NULL,
                               source_commit = :commit, last_run_id = :run, updated_at = now()
                         WHERE id = :id
                        """)
                        .param("commit", d.sourceCommit())
                        .param("run", runId)
                        .param("id", existing.id())
                        .update();

                result = new RegisteredVersion(documentId, existing.id(), false, "INDEXED".equals(existing.status()));
            }

            jdbc.sql("""
                    UPDATE ingestion_runs
                       SET docs_seen        = docs_seen + 1,
                           docs_new_version = docs_new_version + :newVersion,
                           docs_same_hash   = docs_same_hash + :sameHash
                     WHERE id = :run
                    """)
                    .param("newVersion", result.newVersion() ? 1 : 0)
                    .param("sameHash", result.newVersion() ? 0 : 1)
                    .param("run", runId)
                    .update();

            return result;
        });
    }

    /** Elasticsearch confirmed every chunk: mark INDEXED and make this the document's current version. */
    public void markIndexed(long versionId, int chunkCount) {
        tx.executeWithoutResult(status -> {
            Touched touched = jdbc.sql("""
                    UPDATE document_versions
                       SET status = 'INDEXED', chunk_count = :chunks, error_message = NULL,
                           indexed_at = now(), updated_at = now()
                     WHERE id = :id
                    RETURNING document_id, last_run_id
                    """)
                    .param("chunks", chunkCount)
                    .param("id", versionId)
                    .query((rs, i) -> new Touched(rs.getLong("document_id"), rs.getLong("last_run_id")))
                    .single();

            jdbc.sql("UPDATE documents SET current_version_id = :v, updated_at = now() WHERE id = :d")
                    .param("v", versionId)
                    .param("d", touched.documentId())
                    .update();

            jdbc.sql("UPDATE ingestion_runs SET docs_indexed = docs_indexed + 1 WHERE id = :run")
                    .param("run", touched.runId())
                    .update();
        });
    }

    /** Records the failure. The document's current_version_id is NOT changed. */
    public void markFailed(long versionId, Throwable error) {
        String message = truncate(error.getClass().getSimpleName() + ": " + error.getMessage());
        tx.executeWithoutResult(status -> {
            Touched touched = jdbc.sql("""
                    UPDATE document_versions
                       SET status = 'FAILED', error_message = :msg, updated_at = now()
                     WHERE id = :id
                    RETURNING document_id, last_run_id
                    """)
                    .param("msg", message)
                    .param("id", versionId)
                    .query((rs, i) -> new Touched(rs.getLong("document_id"), rs.getLong("last_run_id")))
                    .single();

            jdbc.sql("UPDATE ingestion_runs SET docs_failed = docs_failed + 1 WHERE id = :run")
                    .param("run", touched.runId())
                    .update();
        });
    }

    // ---------------------------------------------------------- operations

    /** Versions that have been INDEXING for longer than the given time: probably a crashed worker. */
    public List<StuckVersion> findStuckIndexing(Duration olderThan) {
        return jdbc.sql("""
                SELECT d.doc_id, v.id, v.content_sha256, v.updated_at
                  FROM document_versions v
                  JOIN documents d ON d.id = v.document_id
                 WHERE v.status = 'INDEXING'
                   AND v.updated_at < now() - make_interval(secs => :secs)
                 ORDER BY v.updated_at
                """)
                .param("secs", olderThan.toSeconds())
                .query((rs, i) -> new StuckVersion(
                        rs.getString("doc_id"),
                        rs.getLong("id"),
                        rs.getString("content_sha256"),
                        rs.getObject("updated_at", java.time.OffsetDateTime.class)))
                .list();
    }

    // ------------------------------------------------------------- private

    private long upsertDocument(DocumentIdentity d) {
        return jdbc.sql("""
                INSERT INTO documents (doc_id, product, title, source_url, license)
                VALUES (:docId, :product, :title, :url, :license)
                ON CONFLICT (doc_id) DO UPDATE
                   SET product = EXCLUDED.product,
                       title = EXCLUDED.title,
                       source_url = EXCLUDED.source_url,
                       license = EXCLUDED.license,
                       status = 'ACTIVE',
                       deleted_at = NULL,
                       last_seen_at = now(),
                       updated_at = now()
                RETURNING id
                """)
                .param("docId", d.docId())
                .param("product", d.product())
                .param("title", d.title())
                .param("url", d.sourceUrl())
                .param("license", d.license())
                .query(Long.class)
                .single();
    }

    private static String truncate(String s) {
        return s.length() <= MAX_ERROR_CHARS ? s : s.substring(0, MAX_ERROR_CHARS);
    }

    private record VersionRow(long id, String status) {
    }

    private record Touched(long documentId, long runId) {
    }
}
```

Why the SQL looks like this (the parts worth understanding):

- **`ON CONFLICT ... DO NOTHING RETURNING id`** returns a row only if the insert happened. Empty result means "this hash already exists", with no race window between a check and an insert.
- **`FOR UPDATE`** locks the existing version row until the transaction ends, so two workers cannot both flip it at once (matters in Ch 18).
- **`now()`** is the **database** clock. All timestamps come from one clock, so there is no app-server clock skew when you compare `updated_at` values.
- I pass no `Instant` parameters. pgjdbc does not accept `java.time.Instant` as a bind parameter directly. Use `now()` in SQL, or `OffsetDateTime` if you must send a time from Java.

### Step 6 — Wire it into ingestion (adapt to Ch 8)

`DocumentIndexer.java` is the seam to your Ch 8 code:

```java
package com.example.rag.registry;

/** Ch 8's "embed and bulk-index ONE document" step. Must throw if anything failed (including bulk item errors). */
public interface DocumentIndexer {
    /** @return number of chunks written */
    int indexDocument(SourceDocument document);
}
```

> Import `SourceDocument` from your Ch 6 package. Make your Ch 8 ingestion service `implements DocumentIndexer` (extract a method with this shape if it currently processes a whole list at once).

`TrackedIngestion.java`:

```java
package com.example.rag.registry;

import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class TrackedIngestion {

    private static final Logger log = LoggerFactory.getLogger(TrackedIngestion.class);
    /** Stop the run if the embedding API or Elasticsearch is clearly down, instead of failing 5000 documents slowly. */
    private static final int MAX_CONSECUTIVE_FAILURES = 5;

    public record Summary(long runId, int seen, int indexed, int failed, boolean aborted) {
    }

    private final DocumentRegistry registry;
    private final DocumentIndexer indexer;
    private final String embeddingModel;
    private final int embeddingDims;

    public TrackedIngestion(DocumentRegistry registry,
                            DocumentIndexer indexer,
                            @Value("${rag.embedding.model}") String embeddingModel,
                            @Value("${rag.embedding.dims}") int embeddingDims) {
        this.registry = registry;
        this.indexer = indexer;
        this.embeddingModel = embeddingModel;
        this.embeddingDims = embeddingDims;
    }

    public Summary run(List<SourceDocument> documents, String triggerSource) {
        long runId = registry.startRun(triggerSource, embeddingModel, embeddingDims);
        int seen = 0, indexed = 0, failed = 0, consecutiveFailures = 0;
        boolean aborted = false;

        try {
            for (SourceDocument doc : documents) {
                seen++;
                RegisteredVersion version = registry.beginDocument(runId, identityOf(doc));   // commit INDEXING
                if (version.alreadyIndexed()) {
                    log.info("Hash already indexed for {} (Chapter 17 will skip this)", doc.docId());
                }

                int chunks;
                try {
                    chunks = indexer.indexDocument(doc);            // slow work, NO db transaction open
                } catch (Exception e) {
                    registry.markFailed(version.versionId(), e);
                    failed++;
                    consecutiveFailures++;
                    log.warn("Failed to index {}: {}", doc.docId(), e.toString());
                    if (consecutiveFailures >= MAX_CONSECUTIVE_FAILURES) {
                        aborted = true;
                        log.error("Aborting run {} after {} consecutive failures", runId, consecutiveFailures);
                        break;
                    }
                    continue;
                }

                registry.markIndexed(version.versionId(), chunks);   // commit INDEXED
                indexed++;
                consecutiveFailures = 0;
            }
        } finally {
            registry.finishRun(runId);
        }
        return new Summary(runId, seen, indexed, failed, aborted);
    }

    /** The ONLY place that knows SourceDocument's accessor names. Adapt here if yours differ. */
    private static DocumentIdentity identityOf(SourceDocument d) {
        return new DocumentIdentity(
                d.docId(), d.product(), d.title(), d.sourceUrl(),
                d.license(), d.sourceCommit(), d.contentSha256());
    }
}
```

Then change your Ch 8 ingestion command so it calls `trackedIngestion.run(documents, "cli")` instead of looping itself, and print the `Summary`. Note that `markIndexed` is deliberately **outside** the `try` that catches indexing errors: if the database itself fails there, you want that error to surface, not be mislabeled as an indexing failure.

### Step 7 — Tests with a real PostgreSQL

These tests use plain JUnit plus Testcontainers and **no Spring context**. That keeps them fast and avoids starting Elasticsearch (your Ch 5 startup initializer would otherwise run). `TransactionTemplate` works without proxies, which is why the registry uses it instead of `@Transactional`.

`src/test/java/com/example/rag/registry/DocumentRegistryTest.java`:

```java
package com.example.rag.registry;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.time.Duration;

import org.flywaydb.core.Flyway;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.jdbc.datasource.DataSourceTransactionManager;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.postgresql.PostgreSQLContainer;

@Testcontainers
class DocumentRegistryTest {

    @Container
    @SuppressWarnings("rawtypes") // harmless if your Testcontainers version is not generic
    static final PostgreSQLContainer POSTGRES = new PostgreSQLContainer("postgres:17");

    static JdbcClient jdbc;
    static DocumentRegistry registry;

    static final String SHA_A = "a".repeat(64);
    static final String SHA_B = "b".repeat(64);

    @BeforeAll
    static void migrateAndWire() {
        var ds = new DriverManagerDataSource(
                POSTGRES.getJdbcUrl(), POSTGRES.getUsername(), POSTGRES.getPassword());
        Flyway.configure().dataSource(ds).load().migrate();        // runs V1 for real
        jdbc = JdbcClient.create(ds);
        registry = new DocumentRegistry(jdbc, new DataSourceTransactionManager(ds));
    }

    @BeforeEach
    void clean() {
        jdbc.sql("TRUNCATE document_versions, documents, ingestion_runs RESTART IDENTITY CASCADE").update();
    }

    private static DocumentIdentity doc(String docId, String sha) {
        return new DocumentIdentity(docId, "kafka", "Design",
                "https://kafka.apache.org/documentation/#design", "Apache-2.0", "abc123", sha);
    }

    private static String versionStatus(long versionId) {
        return jdbc.sql("SELECT status FROM document_versions WHERE id = :id")
                .param("id", versionId).query(String.class).single();
    }

    private static Long currentVersion(long documentId) {
        return jdbc.sql("SELECT current_version_id FROM documents WHERE id = :id")
                .param("id", documentId).query(Long.class).single();
    }

    @Test
    void newDocumentStartsInIndexingStateAndIsNotCurrentYet() {
        long run = registry.startRun("test", "text-embedding-3-small", 1536);

        RegisteredVersion v = registry.beginDocument(run, doc("kafka:design", SHA_A));

        assertThat(v.newVersion()).isTrue();
        assertThat(v.alreadyIndexed()).isFalse();
        assertThat(versionStatus(v.versionId())).isEqualTo("INDEXING");
        assertThat(currentVersion(v.documentId())).isNull();
    }

    @Test
    void markIndexedSetsChunkCountAndCurrentVersion() {
        long run = registry.startRun("test", "text-embedding-3-small", 1536);
        RegisteredVersion v = registry.beginDocument(run, doc("kafka:design", SHA_A));

        registry.markIndexed(v.versionId(), 12);

        assertThat(versionStatus(v.versionId())).isEqualTo("INDEXED");
        assertThat(currentVersion(v.documentId())).isEqualTo(v.versionId());
        assertThat(jdbc.sql("SELECT chunk_count FROM document_versions WHERE id = :id")
                .param("id", v.versionId()).query(Integer.class).single()).isEqualTo(12);
    }

    @Test
    void sameHashReusesTheVersionRowAndReportsAlreadyIndexed() {
        long run1 = registry.startRun("test", "m", 1536);
        RegisteredVersion first = registry.beginDocument(run1, doc("kafka:design", SHA_A));
        registry.markIndexed(first.versionId(), 5);

        long run2 = registry.startRun("test", "m", 1536);
        RegisteredVersion second = registry.beginDocument(run2, doc("kafka:design", SHA_A));

        assertThat(second.versionId()).isEqualTo(first.versionId());
        assertThat(second.newVersion()).isFalse();
        assertThat(second.alreadyIndexed()).isTrue();
        assertThat(jdbc.sql("SELECT count(*) FROM document_versions").query(Long.class).single()).isEqualTo(1L);
    }

    @Test
    void failedNewVersionDoesNotReplaceTheCurrentGoodVersion() {
        long run1 = registry.startRun("test", "m", 1536);
        RegisteredVersion good = registry.beginDocument(run1, doc("kafka:design", SHA_A));
        registry.markIndexed(good.versionId(), 5);

        long run2 = registry.startRun("test", "m", 1536);
        RegisteredVersion changed = registry.beginDocument(run2, doc("kafka:design", SHA_B));
        registry.markFailed(changed.versionId(), new IllegalStateException("embedding API timeout"));

        assertThat(changed.newVersion()).isTrue();
        assertThat(versionStatus(changed.versionId())).isEqualTo("FAILED");
        assertThat(currentVersion(good.documentId())).isEqualTo(good.versionId());
        assertThat(jdbc.sql("SELECT error_message FROM document_versions WHERE id = :id")
                .param("id", changed.versionId()).query(String.class).single())
                .contains("IllegalStateException").contains("embedding API timeout");
    }

    @Test
    void runIsPartialWhenSomeDocumentsFailAndCountersMatch() {
        long run = registry.startRun("test", "m", 1536);
        RegisteredVersion ok = registry.beginDocument(run, doc("kafka:design", SHA_A));
        registry.markIndexed(ok.versionId(), 3);
        RegisteredVersion bad = registry.beginDocument(run, doc("kafka:ops", SHA_B));
        registry.markFailed(bad.versionId(), new RuntimeException("boom"));

        registry.finishRun(run);

        var row = jdbc.sql("SELECT status, docs_seen, docs_new_version, docs_indexed, docs_failed "
                        + "FROM ingestion_runs WHERE id = :id")
                .param("id", run)
                .query((rs, i) -> new int[]{rs.getInt("docs_seen"), rs.getInt("docs_new_version"),
                        rs.getInt("docs_indexed"), rs.getInt("docs_failed")})
                .single();
        String status = jdbc.sql("SELECT status FROM ingestion_runs WHERE id = :id")
                .param("id", run).query(String.class).single();

        assertThat(status).isEqualTo("PARTIAL");
        assertThat(row).containsExactly(2, 2, 1, 1);
    }

    @Test
    void staleIndexingVersionsAreFound() {
        long run = registry.startRun("test", "m", 1536);
        RegisteredVersion v = registry.beginDocument(run, doc("kafka:design", SHA_A));
        jdbc.sql("UPDATE document_versions SET updated_at = now() - interval '2 hours' WHERE id = :id")
                .param("id", v.versionId()).update();

        assertThat(registry.findStuckIndexing(Duration.ofHours(1)))
                .extracting(StuckVersion::docId).containsExactly("kafka:design");
        assertThat(registry.findStuckIndexing(Duration.ofHours(3))).isEmpty();
    }

    @Test
    void databaseRejectsAnUnknownStatus() {
        assertThatThrownBy(() -> jdbc.sql("""
                INSERT INTO ingestion_runs (status, trigger_source, embedding_model, embedding_dims)
                VALUES ('BOGUS', 't', 'm', 1)
                """).update())
                .isInstanceOf(DataIntegrityViolationException.class);
    }
}
```

Run:

```bash
./mvnw -q test -Dtest=DocumentRegistryTest
```

Expected: **7 tests, 0 failures** (first run is slower because Docker pulls `postgres:17`).

### Step 8 — Run it for real and look at the data

Start the app (or your Ch 8 ingestion command) with Elasticsearch and PostgreSQL up, ingest the starter files, then open `psql`:

```bash
docker compose exec postgres psql -U rag -d rag
```

```sql
\dt
-- documents, document_versions, flyway_schema_history, ingestion_runs

-- 1. What did the last runs do?
SELECT id, status, trigger_source, docs_seen, docs_new_version, docs_same_hash,
       docs_indexed, docs_failed, finished_at - started_at AS duration
  FROM ingestion_runs ORDER BY id DESC LIMIT 5;

-- 2. Health by product
SELECT d.product, v.status, count(*) AS docs, sum(v.chunk_count) AS chunks
  FROM documents d JOIN document_versions v ON v.id = d.current_version_id
 GROUP BY d.product, v.status ORDER BY d.product;

-- 3. Failures with the reason
SELECT d.doc_id, v.error_message, v.updated_at
  FROM document_versions v JOIN documents d ON d.id = v.document_id
 WHERE v.status = 'FAILED' ORDER BY v.updated_at DESC;

-- 4. Possibly crashed work
SELECT d.doc_id, v.updated_at
  FROM document_versions v JOIN documents d ON d.id = v.document_id
 WHERE v.status = 'INDEXING' AND v.updated_at < now() - interval '15 minutes';
```

Illustrative output for query 1 after a first full run (your numbers will differ):

```
 id | status    | trigger_source | docs_seen | docs_new_version | docs_same_hash | docs_indexed | docs_failed | duration
----+-----------+----------------+-----------+------------------+----------------+--------------+-------------+-----------
  1 | SUCCEEDED | cli            |        42 |               42 |              0 |           42 |           0 | 00:01:48
```

Now run ingestion **a second time without changing anything**. Expected: a new run row with `docs_new_version = 0` and `docs_same_hash = 42`, and **all 42 documents still get re-embedded** (you pay the cost again). That is the wasted money Chapter 17 removes, and you now have the number to prove it.

Commit and tag:

```bash
git add -A && git commit -m "Ch16: PostgreSQL document registry with Flyway, intent-log ingestion tracking" && git tag ch16
```

---

## 6. Production notes

1. **Dual write is a window, not a bug to eliminate.** You cannot make PostgreSQL and Elasticsearch atomic. You make the window safe (deterministic chunk IDs), visible (`INDEXING` rows plus `findStuckIndexing`), and repairable (re-run). Add an alert: "any version `INDEXING` for more than N minutes".
2. **Never mark `INDEXED` on a partial bulk.** Elasticsearch `_bulk` returns HTTP 200 even if some items failed. The `errors` flag in the response must make your indexer throw. Otherwise the registry lies, and Chapter 17 will then trust the lie and never retry.
3. **A `FAILED` current version means "uncertain", not "empty".** In this chapter, re-indexing a same-hash document sets it `INDEXING` then possibly `FAILED`, while `current_version_id` still points at it. Elasticsearch may hold old or half-rewritten chunks. Chapter 17 skips same-hash documents, which removes most of this case. For changed content, `current_version_id` stays on the last good version, but the *old chunks and new chunks may both exist* in Elasticsearch for a moment. Chapter 17 deletes stale chunks.
4. **Hot counters.** The run row is updated on every document (`docs_seen + 1`). With one sequential worker that is free. With 20 parallel Kafka consumers (Ch 18) it becomes a single contended row. The fix then is to derive counters with a `GROUP BY` at `finishRun`, or batch them. Know this limitation so you can say it.
5. **Hash is not the whole truth.** Same file bytes with a new chunker, parser, or embedding model still needs re-indexing. Record the pipeline setting in the run (we store the embedding model), and in Ch 17 decide whether to add a `pipeline_version`. Ch 19 handles model changes with a full rebuild.
6. **Flyway in production.** Running migrations at app startup is fine for one instance. With several replicas Flyway takes a lock so only one migrates, but a bad migration then blocks every pod from starting. In Ch 25 (Kubernetes), run migrations as a separate Job or init step. Write migrations as backward-compatible ("expand, then contract") so the old app version still works while the new schema rolls out.
7. **Retention.** `ingestion_runs` and old `document_versions` grow forever. Decide a policy early (for example keep the last N versions per document, runs for 90 days). A scheduled `DELETE` is enough at this scale.
8. **Backups.** PostgreSQL holds the only non-rebuildable pipeline history. Use `pg_dump` (or managed backups later). Elasticsearch you can rebuild from sources plus the registry's pinned commits.
9. **Secrets.** `rag_dev_only` is for local Compose only. In Kubernetes (Ch 25) the password comes from a Secret. Never commit `.env`.
10. **Circuit breaker.** `MAX_CONSECUTIVE_FAILURES` exists so a dead embedding API fails fast. Without it you would burn time (and, with some providers, retries cost money) marking thousands of documents `FAILED` one by one.
11. **Licence hygiene.** The registry stores titles, URLs and hashes, not Elasticsearch doc text, so it does not break the Chapter 3 rule. It still lives only in your local database volume, not in Git.

---

## 7. Common mistakes

- **Editing `V1__...sql` after it ran.** Flyway fails with a checksum mismatch. In local dev you can `docker compose down -v` (destroys data) to start clean. Anywhere shared, add `V2__...sql`. Do not reach for `flyway repair` as a reflex.
- **Missing `flyway-database-postgresql`.** Boot 4's `spring-boot-starter-flyway` alone is not enough for PostgreSQL. Add the runtime dependency.
- **Wrapping the whole ingestion in one `@Transactional`.** It holds a connection through slow API calls and rolls back registry records of *successes* when one document fails. The intent log only works with short, separate commits.
- **Marking `INDEXED` before checking the bulk response.** See Production note 2.
- **Passing `Instant` to pgjdbc.** Use `now()` in SQL, or `OffsetDateTime`.
- **Using PostgreSQL `ENUM` types** for status columns, then needing a migration dance for every new state. `TEXT` plus `CHECK` is easier here.
- **Storing document text in the registry.** It is a catalogue, not a copy of the library.
- **Old Testcontainers imports.** Testcontainers 2.x moved `PostgreSQLContainer` to `org.testcontainers.postgresql` (artifact `testcontainers-postgresql`). If your IDE only offers `org.testcontainers.containers.PostgreSQLContainer`, your dependency set is the older 1.x style: fix the artifact, do not fight the import.
- **Your Ch 5 `@SpringBootTest` classes now fail** with a datasource error because a `DataSource` is configured and no database is available. Either give those tests a PostgreSQL service connection too, or exclude the datasource and Flyway auto-configuration in those tests.
- **Mixing `id` and `doc_id`.** Foreign keys use the `BIGINT id`. Humans, logs and Elasticsearch use `doc_id`. Do not join on `doc_id` across tables.

---

## 8. Checkpoint

**Questions**

1. Elasticsearch already stores `doc_id`, `source_commit` and chunk metadata. Give two reasons the registry still belongs in PostgreSQL, and one honest reason it might be overkill.
2. Walk through a crash that happens *after* Elasticsearch accepted all chunks but *before* `markIndexed`. What does the registry show, what does Elasticsearch hold, and why is a plain re-run safe?
3. Why does the registry use several short transactions instead of one transaction per run?
4. A document's content hash is unchanged, but you upgraded the chunker. Does "same hash" mean "nothing to do"? What would you add in Chapter 17 to handle it?
5. In `failedNewVersionDoesNotReplaceTheCurrentGoodVersion`, why is it important that `current_version_id` stays on the old version?

**Exercise (about 30 minutes): simulate a crash and recover**

1. In a scratch copy of `DocumentIndexer` (or with a temporary `Thread.sleep(30_000)` before `markIndexed`), start an ingestion run.
2. While it sleeps, `kill -9` the Java process.
3. In `psql`, run query 4 from step 8 (with a short interval such as `1 minute`). Confirm the document is `INDEXING` and the run is still `RUNNING`.
4. Re-run ingestion normally. Confirm the version becomes `INDEXED`, there is a **new** run row, and Elasticsearch has no duplicate chunks (count documents by `doc_id` before and after).
5. Bonus: notice the first run is `RUNNING` forever. Write a small query (and think about where to run it) that closes runs with `status = 'RUNNING'` and no activity for an hour. You will need this in Chapter 24 (observability).

---

## 9. Interview and portfolio angle

**How to explain it (about 60 seconds):**

> "Elasticsearch is my search index, but it's derived data. I added a PostgreSQL registry as the system of record for ingestion: documents, content-hash versions and runs, managed with Flyway. Because I can't have a transaction across Postgres and Elasticsearch, I used an intent-log state machine: commit `INDEXING` first, do the embedding and bulk indexing, then commit `INDEXED` or `FAILED`. Deterministic chunk IDs make re-runs idempotent, so a crash just leaves a visible stuck row that I can find with one query and re-run. A failed update never replaces the last good version. It also gave me hard numbers: re-running an unchanged corpus re-embeds everything, which is what my next change fixes."

**Follow-ups you should be ready for:** "Why not the outbox pattern?" (Good answer: the outbox solves publishing events atomically with a DB write; here there is no event consumer yet. In Chapter 18 with Kafka, an outbox or idempotent consumers become relevant.) "Why `JdbcClient` and not JPA?" (SQL-shaped operations: upsert, `RETURNING`, row locks.) "Is Postgres overkill for 42 files?" (Yes for the data size; it earns its place from change detection, parallel workers and Spring Batch restartability.)

**README (add a section "Ingestion registry"):**

- The ER diagram from section 4.1 and the state diagram from 4.2.
- One paragraph on the intent-log approach and what happens on a crash.
- The four operational SQL queries from step 8 under "Operating the pipeline".
- A line in "Run locally": `docker compose up -d postgres elasticsearch` (Flyway migrates on app start).
- Do **not** publish any Elasticsearch doc text, chunks or embeddings. Registry screenshots are fine if they show only metadata, and prefer Spring Boot, Kafka or Kubernetes document names in public screenshots.

---

## 10. Summary

- The registry is the **system of record** for ingestion (what was processed, from which commit, with which hash, and what happened); Elasticsearch is derived and rebuildable.
- Three tables: **documents** (identity), **document_versions** (one row per content hash, with a state), **ingestion_runs** (counters and outcome), created by a Flyway `V1` migration with `CHECK` constraints.
- PostgreSQL and Elasticsearch cannot share a transaction, so use an **intent log** (`INDEXING` before, `INDEXED` or `FAILED` after) plus deterministic chunk IDs, so every crash window is visible and safely re-runnable.
- Keep transactions **short** and never open one around embedding or Elasticsearch calls; a failed new version must never replace the last good one.
- This chapter only **records**. The second run still re-embeds everything, and that measurable waste is the motivation for Chapter 17.

**Next chapter (17) — Change detection, incremental updates and deletes:** use the content hash and `alreadyIndexed` to skip unchanged documents (and prove an unchanged run makes **zero embedding calls**), detect documents that disappeared with `last_seen_at`, delete stale chunks from Elasticsearch, and decide what to do about "same bytes, new pipeline". This is a 7-hour chapter, split over two weeks.

---

## 11. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 16 — Document registry in PostgreSQL
- Done: postgres:17 in Compose (healthcheck, pg-data volume, values in .env); Flyway V1 with documents, document_versions, ingestion_runs (TEXT + CHECK statuses, unique per (document_id, content_sha256), partial index on INDEXING/FAILED); DocumentRegistry on JdbcClient (short transactions, intent-log INDEXING -> INDEXED/FAILED, findStuckIndexing); TrackedIngestion wired to the Ch 8 indexer with a consecutive-failure abort; 7 Testcontainers tests; tag ch16.
- Decided: Spring Boot 4.1.0 with spring-boot-starter-flyway plus flyway-database-postgresql (Flyway 12.4.0 managed by Boot); JdbcClient instead of JPA; registry stores metadata only (no doc text); no per-version embedding_model or index_name until Ch 19; PENDING reserved for Ch 18; run counters are plain increments (revisit under parallel consumers).
- Next / open: Ch 17 uses alreadyIndexed to skip unchanged docs, last_seen_at for deletes, and must decide how to handle same-hash but new chunker/model (pipeline_version?); confirm Ch 8 indexer throws on _bulk item errors; verify the Testcontainers 2.x PostgreSQLContainer package on my classpath; fix Ch 5 @SpringBootTest classes that now need a DataSource.
```

Update the Progress table (section 10): Chapter 16 to ✅ with tag `ch16` once your tests pass.
