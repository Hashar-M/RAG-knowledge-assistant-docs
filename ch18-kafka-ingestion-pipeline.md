# Chapter 18 — Kafka ingestion pipeline

**Phase 3 — Production ingestion · Estimated time: 6 hours (2 sessions) · Builds on: Chapters 16 and 17 (and Ch 6–8 for the loader, chunker, embedder)**

- **Session A (about 3h):** ADR first, then Kafka in Compose, topics, events, discovery publisher.
- **Session B (about 3h):** the two workers, retries and dead-letter topic, replay, tests, break-it exercises.

> **Assumed state.** You attached no code from Ch 16–17, so I rely on the contracts from Chapter 17 (`DocumentRegistry`, `ChunkStore`, `Embedder`, `ChangeDetector`, `PipelineProps`, `SourceDocument`, `Chunk`). Where this chapter needs two extra registry methods, I show them.

## Versions assumed

| Item | Version / note |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x (4.1.2 current at time of writing) |
| Spring for Apache Kafka | 4.1.x (GA with Boot 4.1; I verified it is the line integrated into Boot 4.1.0) |
| Boot starter | `spring-boot-starter-kafka`. **In Boot 4 you must add it explicitly**; the Spring Kafka release notes call this out. |
| Kafka broker | Apache Kafka 4.x in KRaft mode (no ZooKeeper), single node for dev. Pin the image tag in `.env`. |
| JSON | Jackson 3 (`tools.jackson.*`), the Boot 4 default. Annotations still live in `com.fasterxml.jackson.annotation`. |
| Tests | JUnit 5 + Mockito |

I deliberately use **String serializers and our own `JsonMapper`** instead of Spring Kafka's JSON serializer classes. They were reorganized around the Jackson 3 move, and I would rather you not depend on a class name I cannot verify for your exact patch. It also makes the wire format obvious.

---

## 1. Goal

After this chapter you can:

1. Split ingestion into **discovery → chunking → embedding/indexing** connected by Kafka topics.
2. Make every consumer **idempotent** and safe against duplicates, redelivery and out-of-order events.
3. Retry transient failures with backoff, and send poison messages to a **dead-letter topic (DLT)**.
4. Persist dead letters in PostgreSQL and **replay** them after you fix the cause.
5. Write a clear, honest answer to "why Kafka for 5,000 files?" (the ADR).

## 2. The simple idea

Today one person does everything at one desk: finds changed books, copies them, translates them, shelves them. Kafka turns that into an assembly line with trays between stations. Each station takes a slip from its in-tray, does one job, puts a new slip in the next tray. If a station is slow, slips wait in the tray. If a slip is cursed (cannot be processed), it goes to a "problem" tray for a human instead of blocking the line.

## 3. Concepts, step by step

### 3.1 Kafka words you need (defined once)

- **Topic:** a named, append-only log of messages. Like a tray.
- **Partition:** a topic is split into partitions. Order is guaranteed **only within one partition**.
- **Key:** messages with the same key always land in the same partition. We use `docId` as the key, so all events of one document stay in order.
- **Consumer group:** consumers sharing a `group.id` split the partitions between them. Each message goes to one consumer *in the group*. Different groups each get every message.
- **Offset:** a consumer's position in a partition. It is committed after processing so a restart resumes.
- **At-least-once delivery:** a message may be delivered **more than once** (crash after processing but before the offset commit). So consumers must tolerate duplicates. This is the single most important fact of this chapter.
- **Dead-letter topic (DLT):** where a message goes after all retries failed.
- **Backoff:** waiting longer between retries (1s, 2s, 4s…).

### 3.2 The pipeline

| Stage | Input | Output | Does |
|---|---|---|---|
| Discovery | files on disk | `rag.doc-changed.v1` events | Ch 17 change detection, registers a `PENDING` version per changed document, publishes one event each |
| Chunk worker | `doc-changed` | `rag.chunks-ready.v1` | loads the file, parses, chunks |
| Index worker | `chunks-ready` | Elasticsearch + registry | embeds, bulk-indexes, deletes stale chunks, activates the version |
| Deletes | `doc-changed` with type `DELETED` | Elasticsearch + registry | deletes chunks, tombstones row |

Topic names carry a `.v1` suffix so a future incompatible event format can run as `.v2` side by side.

### 3.3 The three guards that make consumers safe

Every consumer begins with the same check, using the registry from Ch 17:

1. **Already done?** If the event's `versionId` is `ACTIVE` or `SUPERSEDED`, skip. (Duplicate delivery.)
2. **Stale?** If a *newer* version of the same document exists (`latestVersionId(docId) > event.versionId`), skip. (Out-of-order or a slow retry of an old event.)
3. **Otherwise process.** `PENDING` and `FAILED` are both processable; `FAILED` must be, because that is how replay works.

On top of that, writes are idempotent by construction: chunk IDs are deterministic (Ch 7), so processing the same version twice overwrites the same documents.

### 3.4 Errors: retry or give up?

| Kind | Examples | Policy |
|---|---|---|
| **Transient** | embedding API 429/503, Elasticsearch timeout, network | retry with exponential backoff (1s → 30s, 4 retries) |
| **Permanent** | malformed JSON, unparseable document, `IllegalArgumentException` | **do not retry**, send straight to the DLT |

Retrying a permanent error just burns time and money and delays the messages behind it (a **poison pill** blocks its partition while it is being retried).

### 3.5 Honest limits of this design

- **Dual write.** Registering a `PENDING` version in PostgreSQL and publishing to Kafka are two separate systems with no shared transaction. If the app dies in between, you have a `PENDING` version with no event. Our fix is cheap: the next discovery run still sees the document as changed (its hash was never activated) and publishes again. The textbook fix is the **transactional outbox pattern** (write the event to a DB table in the same transaction, a relay publishes it). Mention it in interviews; do not build it for 5,000 files.
- **Message size.** Kafka's default maximum message is about 1 MB. We carry chunks inline, which is fine for docs pages but not for huge ones. At scale you use the **claim-check pattern** (store the payload elsewhere, send a reference). We raise the limit modestly and note the trade-off.

## 4. Diagrams

### 4.1 Flow

```mermaid
flowchart LR
  D["Discovery<br/>change detector"] -->|"DocumentChanged<br/>key = docId"| T1[("rag.doc-changed.v1")]
  T1 --> W1["Chunk worker<br/>group rag-chunker"]
  W1 -->|"ChunksReady<br/>key = docId"| T2[("rag.chunks-ready.v1")]
  T2 --> W2["Index worker<br/>group rag-indexer"]
  W2 --> ES[("Elasticsearch")]
  W1 --> PG[("PostgreSQL<br/>registry")]
  W2 --> PG
  D --> PG
  T1 -. "after retries" .-> DLT1[("doc-changed.v1.DLT")]
  T2 -. "after retries" .-> DLT2[("chunks-ready.v1.DLT")]
  DLT1 --> REC["DLT recorder"]
  DLT2 --> REC
  REC --> DL[("ingestion_dead_letters")]
  DL -->|"POST /admin/dead-letters/replay"| T1
  DL -->|"replay"| T2
```

### 4.2 One poisoned message

```mermaid
sequenceDiagram
  participant K as Kafka topic
  participant C as Consumer
  participant H as DefaultErrorHandler
  participant D as DLT
  participant R as Recorder
  K->>C: record (offset 7)
  C--xH: exception (transient)
  H->>C: retry after 1s, 2s, 4s, 8s
  C--xH: still failing
  H->>D: publish with error headers
  H->>K: commit offset 7, move on
  D->>R: consume dead letter
  R->>R: INSERT into ingestion_dead_letters, mark version FAILED
```

## 5. Hands-on

### 5.0 Write the ADR first (30 minutes)

This is the best interview material in the chapter, so do it **before** the code. Create `docs/adr/003-kafka-ingestion.md`:

```markdown
# ADR-003: Use Kafka for the ingestion pipeline

## Status
Accepted (learning-driven; see Honest assessment).

## Context
The corpus is about 40 to 5,000 documentation files. A single process with a thread pool
can fetch, chunk, embed and index that many files in minutes. Kafka is NOT required by the data volume.

## Decision
Split ingestion into stages connected by Kafka topics keyed by docId.

## Honest assessment
Not needed at this size. A for-loop plus the Ch 17 registry would work and is easier to run and debug.
I chose Kafka to (1) learn and demonstrate event-driven ingestion, and (2) show the design I would
use at roughly 100x scale.

## What Kafka buys at 100x
- Backpressure and buffering: embedding APIs are rate limited, topics absorb bursts.
- Independent scaling: more index workers without touching discovery.
- Isolation of failures: one poisoned document goes to a DLT instead of failing the whole run.
- Replay: reprocess a time window after a bug fix without re-running discovery.
- Fan-out: later consumers (audit, a second index, analytics) subscribe without changing producers.

## What it costs
- Another stateful system to run, monitor and secure.
- At-least-once delivery forces idempotent consumers everywhere.
- Dual write between PostgreSQL and Kafka (outbox pattern if it ever matters).
- Harder local debugging and tests.

## Revisit when
The corpus is small and stays small, and nobody else needs the events: delete the topics, keep the stages as methods.
```

### 5.1 Kafka in Docker Compose

Add to `docker-compose.yml` (KRaft, one node, the official `apache/kafka` image):

```yaml
  kafka:
    image: apache/kafka:${KAFKA_TAG}      # pin a 4.x tag in .env
    container_name: rag-kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --list"]
      interval: 10s
      timeout: 10s
      retries: 10
```

`.env`: `KAFKA_TAG=<the 4.x tag you chose>`. Then:

```bash
docker compose up -d kafka
docker compose ps        # kafka should become healthy
```

Replication factor 1 is a dev-only choice. Production uses 3 brokers, replication factor 3, `min.insync.replicas=2`.

### 5.2 Dependencies and configuration

`pom.xml`:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-kafka</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-kafka-test</artifactId>
  <scope>test</scope>
</dependency>
```

`application.yml`:

```yaml
rag:
  ingest:
    mode: kafka            # direct = Chapter 17 synchronous path, kafka = this chapter

spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      acks: all
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      properties:
        enable.idempotence: true
        max.request.size: 4194304
    consumer:
      group-id: rag
      auto-offset-reset: earliest
      enable-auto-commit: false
      max-poll-records: 5
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
    listener:
      ack-mode: record       # commit after each record is handled
      concurrency: 3         # matches the 3 partitions
```

Why these:

- `acks: all` + `enable.idempotence: true`: the producer does not lose or duplicate messages on its own retries (this covers the *producer*, not consumer duplicates).
- `enable-auto-commit: false` + `ack-mode: record`: the offset is committed only after your listener returns successfully.
- `max-poll-records: 5`: embedding calls are slow; do not pull 500 records and miss the poll deadline.

### 5.3 Topics and events

```java
package dev.hashar.rag.kafka;

public final class Topics {
    private Topics() {}
    public static final String DOC_CHANGED = "rag.doc-changed.v1";
    public static final String CHUNKS_READY = "rag.chunks-ready.v1";
    public static final String DOC_CHANGED_DLT = DOC_CHANGED + ".DLT";
    public static final String CHUNKS_READY_DLT = CHUNKS_READY + ".DLT";
}
```

```java
package dev.hashar.rag.kafka;

import org.apache.kafka.common.config.TopicConfig;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;
import org.apache.kafka.clients.admin.NewTopic;

@Configuration
class KafkaTopicsConfig {

    private static NewTopic topic(String name) {
        return TopicBuilder.name(name).partitions(3).replicas(1)
            .config(TopicConfig.MAX_MESSAGE_BYTES_CONFIG, "4194304")   // 4 MB, see "message size" above
            .build();
    }

    @Bean NewTopic docChanged()    { return topic(Topics.DOC_CHANGED); }
    @Bean NewTopic chunksReady()   { return topic(Topics.CHUNKS_READY); }
    @Bean NewTopic docChangedDlt() { return topic(Topics.DOC_CHANGED_DLT); }
    @Bean NewTopic chunksReadyDlt(){ return topic(Topics.CHUNKS_READY_DLT); }
}
```

Spring Boot's `KafkaAdmin` creates these on startup if missing.

Events are plain records:

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.Chunk;
import dev.hashar.rag.ingest.ChangeType;
import java.util.List;

public record DocumentChanged(String eventId, long runId, long versionId, String docId, String product,
                              String relativePath, String contentSha256, ChangeType changeType) {}

public record ChunksReady(String eventId, long runId, long versionId, String docId, String product,
                          String sourceUrl, String sourceCommit, String license, List<Chunk> chunks) {}
```

> If your Ch 7 `Chunk` is a plain record of strings and ints it serializes as-is. If it holds anything exotic (a reference to the parent document, `Path` objects), create a small `ChunkPayload(String chunkId, int ordinal, String text)` record instead and map to and from it.

A tiny JSON helper so the rest of the code does not care about Jackson details:

```java
package dev.hashar.rag.kafka;

import org.springframework.stereotype.Component;
import tools.jackson.databind.json.JsonMapper;

@Component
public class Json {
    private final JsonMapper mapper;
    public Json(JsonMapper mapper) { this.mapper = mapper; }   // Boot 4 auto-configures a Jackson 3 JsonMapper

    public String write(Object o) { return mapper.writeValueAsString(o); }
    public <T> T read(String s, Class<T> type) { return mapper.readValue(s, type); }
}
```

In Jackson 3 the exceptions are unchecked (`tools.jackson.core.JacksonException`), which keeps our listeners tidy.

### 5.4 Two small registry additions

Add to the `DocumentRegistry` interface from Ch 17 and implement in `JdbcDocumentRegistry`:

```java
enum VersionState { PENDING, ACTIVE, SUPERSEDED, FAILED, UNKNOWN }

VersionState versionState(long versionId);
long latestVersionId(String docId);
```

```java
@Override
public VersionState versionState(long versionId) {
    return jdbc.sql("SELECT status FROM document_versions WHERE id=:v").param("v", versionId)
        .query(String.class).optional().map(VersionState::valueOf).orElse(VersionState.UNKNOWN);
}

@Override
public long latestVersionId(String docId) {
    return jdbc.sql("SELECT COALESCE(MAX(id), 0) FROM document_versions WHERE doc_id=:d")
        .param("d", docId).query(Long.class).single();
}
```

Add a shared guard so both workers apply the same rule:

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.DocumentRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Component
class VersionGuard {
    private static final Logger log = LoggerFactory.getLogger(VersionGuard.class);
    private final DocumentRegistry registry;

    VersionGuard(DocumentRegistry registry) { this.registry = registry; }

    /** true = process, false = skip (duplicate or stale). */
    boolean shouldProcess(String docId, long versionId) {
        switch (registry.versionState(versionId)) {
            case ACTIVE, SUPERSEDED -> { log.info("Skip {} v{}: already done", docId, versionId); return false; }
            case UNKNOWN            -> { log.warn("Skip {} v{}: version unknown", docId, versionId); return false; }
            default -> { /* PENDING or FAILED: process */ }
        }
        if (registry.latestVersionId(docId) > versionId) {
            log.info("Skip {} v{}: a newer version exists", docId, versionId);
            return false;
        }
        return true;
    }
}
```

### 5.5 Discovery: publish instead of processing

Add a source reader port (the Ch 6 loader behind one method; reused in Ch 19):

```java
package dev.hashar.rag.ingest;

import java.util.Optional;

public interface SourceReader {
    /** Load and parse one document by manifest product and relative path, or empty if the file is gone. */
    Optional<SourceDocument> read(String product, String relativePath);
}
```

(Adapter: call your Ch 6 `DocumentLoader` for that path. About 8 lines.)

Now the discovery service. It reuses `ChangeDetector` from Ch 17 and returns as soon as events are acknowledged by the broker:

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

import java.util.*;
import java.util.concurrent.CompletableFuture;

@Service
public class DiscoveryPublisher {

    private static final Logger log = LoggerFactory.getLogger(DiscoveryPublisher.class);

    private final DocumentRegistry registry;
    private final ChangeDetector detector;
    private final PipelineProps props;
    private final KafkaTemplate<String, String> kafka;
    private final Json json;

    public DiscoveryPublisher(DocumentRegistry registry, ChangeDetector detector, PipelineProps props,
                              KafkaTemplate<String, String> kafka, Json json) {
        this.registry = registry; this.detector = detector; this.props = props; this.kafka = kafka; this.json = json;
    }

    public RunSummary discover(Collection<SourceDocument> discovered, Set<String> scannedProducts, boolean force) {
        String fp = props.fingerprint();
        long runId = registry.startRun("kafka-discovery");
        List<CompletableFuture<?>> sends = new ArrayList<>();
        long created = 0, modified = 0, pipeline = 0, unchanged = 0, deleted = 0;
        try {
            ChangeSet cs = detector.detect(discovered, scannedProducts, fp, force);

            for (Change c : cs.changes()) {
                SourceDocument d = c.doc();
                if (c.type() == ChangeType.UNCHANGED) { registry.touch(d.docId(), runId); unchanged++; continue; }
                long versionId = registry.registerVersion(d, fp, runId);       // PENDING
                var ev = new DocumentChanged(UUID.randomUUID().toString(), runId, versionId, d.docId(),
                    d.product(), d.relativePath(), d.contentSha256(), c.type());
                sends.add(kafka.send(Topics.DOC_CHANGED, d.docId(), json.write(ev)));
                switch (c.type()) { case NEW -> created++; case MODIFIED -> modified++; default -> pipeline++; }
            }
            for (String docId : cs.deletedDocIds()) {
                var ev = new DocumentChanged(UUID.randomUUID().toString(), runId, 0L, docId,
                    docId.substring(0, docId.indexOf(':')), null, null, null);   // changeType null = delete marker, see below
                sends.add(kafka.send(Topics.DOC_CHANGED, docId, json.write(ev)));
                deleted++;
            }
            CompletableFuture.allOf(sends.toArray(CompletableFuture[]::new)).join();   // wait for broker acks

            String summary = "published new=%d modified=%d pipeline=%d unchanged=%d deletes=%d"
                .formatted(created, modified, pipeline, unchanged, deleted);
            registry.finishRun(runId, "PUBLISHED", summary);
            log.info("Discovery run {}: {}", runId, summary);
            return new RunSummary(runId, created, modified, pipeline, unchanged, deleted, 0, 0);
        } catch (RuntimeException e) {
            registry.finishRun(runId, "FAILED", e.getMessage());
            throw e;
        }
    }
}
```

That `changeType == null` marker is ugly. Do it properly: add `DELETED` to the `ChangeType` enum from Ch 17 (`NEW, MODIFIED, PIPELINE_CHANGED, UNCHANGED, DELETED`; the detector never produces `DELETED` in its `changes` list, it only appears on events) and send `ChangeType.DELETED`. Replace the `null, null, null` line with `null, null, ChangeType.DELETED`.

The run status is now `PUBLISHED`, because processing is asynchronous. To see the outcome of a run, count its versions by status:

```java
@RestController
class RunStatusController {
    private final JdbcClient jdbc;
    RunStatusController(JdbcClient jdbc) { this.jdbc = jdbc; }

    @GetMapping("/admin/ingestion/runs/{id}")
    Map<String, Long> run(@PathVariable long id) {
        Map<String, Long> out = new TreeMap<>();
        jdbc.sql("SELECT status, count(*) FROM document_versions WHERE run_id=:r GROUP BY status")
            .param("r", id).query((rs, i) -> Map.entry(rs.getString(1), rs.getLong(2)))
            .list().forEach(e -> out.put(e.getKey(), e.getValue()));
        return out;
    }
}
```

> Admin endpoints are **unauthenticated** until Ch 22. Do not expose this app outside your machine yet.

Update Ch 17's `IngestCommand` to choose by `rag.ingest.mode` (inject `@Value("${rag.ingest.mode}") String mode` and call `DiscoveryPublisher.discover(...)` when it is `kafka`).

### 5.6 Stage 1: the chunk worker

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.UUID;
import java.util.concurrent.ExecutionException;

@Component
class ChunkWorker {

    private static final Logger log = LoggerFactory.getLogger(ChunkWorker.class);

    private final Json json;
    private final VersionGuard guard;
    private final DocumentRegistry registry;
    private final SourceReader reader;
    private final HeadingAwareChunker chunker;
    private final ChunkStore store;
    private final KafkaTemplate<String, String> kafka;

    ChunkWorker(Json json, VersionGuard guard, DocumentRegistry registry, SourceReader reader,
                HeadingAwareChunker chunker, ChunkStore store, KafkaTemplate<String, String> kafka) {
        this.json = json; this.guard = guard; this.registry = registry; this.reader = reader;
        this.chunker = chunker; this.store = store; this.kafka = kafka;
    }

    @KafkaListener(id = "rag-chunker", topics = Topics.DOC_CHANGED, groupId = "rag-chunker")
    void onDocumentChanged(String payload) throws ExecutionException, InterruptedException {
        DocumentChanged ev = json.read(payload, DocumentChanged.class);   // JacksonException => not retried

        if (ev.changeType() == ChangeType.DELETED) {
            store.deleteDocument(ev.docId());                // idempotent
            registry.markDeleted(ev.docId(), ev.runId());
            log.info("Deleted {}", ev.docId());
            return;
        }
        if (!guard.shouldProcess(ev.docId(), ev.versionId())) return;

        SourceDocument doc = reader.read(ev.product(), ev.relativePath())
            .orElseThrow(() -> new IllegalArgumentException("Source file is gone: " + ev.relativePath()));
        if (!doc.contentSha256().equals(ev.contentSha256())) {
            // The file changed after discovery. A newer discovery run will handle it.
            registry.markFailed(ev.versionId(), "source changed since discovery");
            log.warn("Source of {} changed since discovery, skipping v{}", ev.docId(), ev.versionId());
            return;
        }

        List<Chunk> chunks = chunker.chunk(doc);
        var out = new ChunksReady(UUID.randomUUID().toString(), ev.runId(), ev.versionId(), ev.docId(),
            doc.product(), doc.sourceUrl(), doc.sourceCommit(), doc.license(), chunks);

        // Wait for the broker ack BEFORE returning, so the offset is committed only after the next stage has the message.
        kafka.send(Topics.CHUNKS_READY, ev.docId(), json.write(out)).get();
    }
}
```

`IllegalArgumentException` is configured as **not retryable** below: a missing file will not reappear in 8 seconds.

### 5.7 Stage 2: the index worker

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.*;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.stream.IntStream;

@Component
class IndexWorker {

    private static final Logger log = LoggerFactory.getLogger(IndexWorker.class);

    private final Json json;
    private final VersionGuard guard;
    private final DocumentRegistry registry;
    private final Embedder embedder;
    private final ChunkStore store;

    IndexWorker(Json json, VersionGuard guard, DocumentRegistry registry, Embedder embedder, ChunkStore store) {
        this.json = json; this.guard = guard; this.registry = registry; this.embedder = embedder; this.store = store;
    }

    @KafkaListener(id = "rag-indexer", topics = Topics.CHUNKS_READY, groupId = "rag-indexer")
    void onChunksReady(String payload) {
        ChunksReady ev = json.read(payload, ChunksReady.class);
        if (!guard.shouldProcess(ev.docId(), ev.versionId())) return;

        List<Chunk> chunks = ev.chunks();
        List<float[]> vectors = embedder.embed(chunks.stream().map(Chunk::text).toList());
        if (vectors.size() != chunks.size()) {
            throw new IllegalStateException("Embedder returned %d vectors for %d chunks"
                .formatted(vectors.size(), chunks.size()));
        }

        // A light SourceDocument view for the metadata fields the ChunkStore writes (product, url, commit, license).
        SourceDocument meta = SourceDocuments.metadataOnly(ev.docId(), ev.product(), ev.sourceUrl(),
            ev.sourceCommit(), ev.license());

        List<IndexedChunk> indexed = IntStream.range(0, chunks.size())
            .mapToObj(i -> new IndexedChunk(chunks.get(i), meta, vectors.get(i), ev.versionId())).toList();

        store.upsert(indexed);
        store.deleteStale(ev.docId(), ev.versionId());
        registry.activate(ev.docId(), ev.versionId(), chunks.size());
        log.info("Indexed {} v{}: {} chunks", ev.docId(), ev.versionId(), chunks.size());
    }
}
```

`SourceDocuments.metadataOnly(...)` is a one-line factory in your code that builds a `SourceDocument` with empty text, because `EsChunkStore` only reads metadata fields. If that feels hacky (it is a little), the cleaner refactor is to make `IndexedChunk` carry a small `ChunkMeta` record instead of the whole document. Good refactor for a quiet evening.

Note the workers use **different `groupId`s**, so they are independent consumer groups on different topics. Scale a stage by running more instances of the app, up to the partition count.

### 5.8 Retries and the dead-letter topic

Spring Boot detects a `CommonErrorHandler` bean and applies it to its listener container factory.

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.DocumentParseException;   // your Ch 6 parser exception, or remove this line
import org.apache.kafka.common.TopicPartition;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.kafka.support.ExponentialBackOffWithMaxRetries;
import tools.jackson.core.JacksonException;

@Configuration
class KafkaErrorHandling {

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<String, String> template) {
        // Destination: <original topic>.DLT, partition -1 = let the producer pick by key
        var recoverer = new DeadLetterPublishingRecoverer(template,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", -1));

        var backoff = new ExponentialBackOffWithMaxRetries(4);   // 4 retries = 5 attempts total
        backoff.setInitialInterval(1_000);
        backoff.setMultiplier(2.0);
        backoff.setMaxInterval(30_000);

        var handler = new DefaultErrorHandler(recoverer, backoff);
        handler.addNotRetryableExceptions(
            IllegalArgumentException.class, JacksonException.class, DocumentParseException.class);
        return handler;
    }
}
```

Behavior to remember:

- A listener exception triggers retries **in place** (the consumer pauses on that record, retries, then gives up and publishes to the DLT). While it retries, that partition is blocked; with `key = docId` and 3 partitions, only a third of the documents wait.
- The recoverer copies the original record plus **headers** describing the failure (original topic, exception class and message) to the DLT.
- A not-retryable exception skips straight to the DLT.

### 5.9 Persist dead letters in PostgreSQL

Kafka tools can show a DLT, but humans debug in SQL. Migration:

`V18__dead_letters.sql`

```sql
CREATE TABLE ingestion_dead_letters (
  id             bigserial PRIMARY KEY,
  original_topic text        NOT NULL,
  record_key     text,
  payload        text        NOT NULL,
  error_class    text,
  error_message  text,
  status         text        NOT NULL DEFAULT 'NEW',   -- NEW, REPLAYED
  created_at     timestamptz NOT NULL DEFAULT now(),
  replayed_at    timestamptz
);
CREATE INDEX idx_dead_letters_status ON ingestion_dead_letters (status, id);
```

Recorder, listening to both DLTs:

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.DocumentRegistry;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.common.header.Header;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;

@Component
class DeadLetterRecorder {

    private static final Logger log = LoggerFactory.getLogger(DeadLetterRecorder.class);

    private final JdbcClient jdbc;
    private final DocumentRegistry registry;
    private final Json json;

    DeadLetterRecorder(JdbcClient jdbc, DocumentRegistry registry, Json json) {
        this.jdbc = jdbc; this.registry = registry; this.json = json;
    }

    @KafkaListener(id = "rag-dlt-recorder", groupId = "rag-dlt-recorder",
                   topics = {Topics.DOC_CHANGED_DLT, Topics.CHUNKS_READY_DLT})
    void record(ConsumerRecord<String, String> rec) {
        String originalTopic = header(rec, KafkaHeaders.DLT_ORIGINAL_TOPIC);
        String errClass = header(rec, KafkaHeaders.DLT_EXCEPTION_FQCN);
        String errMsg = header(rec, KafkaHeaders.DLT_EXCEPTION_MESSAGE);

        jdbc.sql("""
            INSERT INTO ingestion_dead_letters (original_topic, record_key, payload, error_class, error_message)
            VALUES (:t, :k, :p, :c, :m)""")
            .param("t", originalTopic).param("k", rec.key()).param("p", rec.value())
            .param("c", errClass).param("m", errMsg).update();

        // Best effort: mark the version FAILED so run status and the detector see it.
        try {
            long versionId = json.read(rec.value(), VersionRef.class).versionId();
            if (versionId > 0) registry.markFailed(versionId, errClass + ": " + errMsg);
        } catch (RuntimeException e) {
            log.warn("Could not extract versionId from dead letter: {}", e.toString());
        }
        log.error("DEAD LETTER from {}: {} {}", originalTopic, errClass, errMsg);
    }

    /** Both event types have a versionId field, so we can read just that. */
    record VersionRef(long versionId) {}

    private static String header(ConsumerRecord<?, ?> rec, String name) {
        Header h = rec.headers().lastHeader(name);
        return h == null ? null : new String(h.value(), StandardCharsets.UTF_8);
    }
}
```

The JSON mapper must ignore unknown fields for `VersionRef`. Jackson 3 **fails on unknown properties by default** for records read this way? In Jackson 3 the default `FAIL_ON_UNKNOWN_PROPERTIES` is **false** (a deliberate change from Jackson 2), and Boot's mapper follows that. If you see an "unrecognized field" error, add `@JsonIgnoreProperties(ignoreUnknown = true)` to `VersionRef`.

Replay endpoint:

```java
package dev.hashar.rag.kafka;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Map;
import java.util.concurrent.ExecutionException;

@RestController
class DeadLetterAdminController {

    private final JdbcClient jdbc;
    private final KafkaTemplate<String, String> kafka;

    DeadLetterAdminController(JdbcClient jdbc, KafkaTemplate<String, String> kafka) {
        this.jdbc = jdbc; this.kafka = kafka;
    }

    @GetMapping("/admin/dead-letters")
    List<Map<String, Object>> list() {
        return jdbc.sql("""
            SELECT id, original_topic, record_key, error_class, error_message, status, created_at
            FROM ingestion_dead_letters ORDER BY id DESC LIMIT 100""").query().listOfRows();
    }

    @PostMapping("/admin/dead-letters/replay")
    Map<String, Object> replay(@RequestParam(defaultValue = "50") int limit)
            throws ExecutionException, InterruptedException {
        var rows = jdbc.sql("""
            SELECT id, original_topic, record_key, payload FROM ingestion_dead_letters
            WHERE status='NEW' ORDER BY id LIMIT :n""").param("n", limit).query().listOfRows();
        for (var r : rows) {
            kafka.send((String) r.get("original_topic"), (String) r.get("record_key"), (String) r.get("payload")).get();
            jdbc.sql("UPDATE ingestion_dead_letters SET status='REPLAYED', replayed_at=now() WHERE id=:i")
                .param("i", r.get("id")).update();
        }
        return Map.of("replayed", rows.size());
    }
}
```

This works because the version guard treats `FAILED` as processable. Fix the cause **first** (restore the file, fix the parser, bump `parser-version`), then replay. Replaying before fixing just recreates the dead letter.

### 5.10 Run it and break it

```bash
docker compose up -d
./mvnw spring-boot:run                                              # serving app + workers (listeners start with the app)
./mvnw spring-boot:run -Dspring-boot.run.profiles=ingest            # in another terminal: discovery (mode: kafka)
```

Expected app log (abridged):

```text
Discovery run 3: published new=42 modified=0 pipeline=0 unchanged=0 deletes=0
Indexed spring-boot:data/nosql v101: 14 chunks
...
```

Check the outcome:

```bash
curl -s localhost:8080/admin/ingestion/runs/3
# {"ACTIVE":42}
```

Watch the consumer groups and lag:

```bash
docker compose exec kafka /opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 --describe --group rag-indexer
```

Expected: `LAG` is 0 once everything is processed.

**Break-it drills (do all four; this is where the learning is):**

1. **Duplicate delivery.** Stop the app with `kill -9` while it is mid-run, restart it. Some records are redelivered. Confirm the log shows `Skip ... already done` and `ACTIVE` counts stay correct, with no duplicate chunks in Elasticsearch (`GET chunks/_count` stays the same).
2. **Transient failure.** Temporarily point the embedder at a bad API key (or stop Elasticsearch for 20 seconds). Watch retries with growing delays, then recovery. No dead letter should appear if the dependency returns within the backoff window.
3. **Poison pill.** Publish a malformed message:
   ```bash
   echo 'not-json' | docker compose exec -T kafka /opt/kafka/bin/kafka-console-producer.sh \
     --bootstrap-server localhost:9092 --topic rag.doc-changed.v1
   ```
   It must go to the DLT **without retries**, and `GET /admin/dead-letters` shows it with `JacksonException`. Other documents keep flowing.
4. **Replay.** Make one document unparseable (rename its file), run discovery, see it dead-lettered. Restore the file, then `POST /admin/dead-letters/replay`. The document becomes `ACTIVE`.

### 5.11 Tests

The guard and the workers' "skip" decisions are the logic worth locking down, and they need no broker.

```java
package dev.hashar.rag.kafka;

import dev.hashar.rag.ingest.DocumentRegistry;
import dev.hashar.rag.ingest.DocumentRegistry.VersionState;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

class VersionGuardTest {

    DocumentRegistry registry = mock(DocumentRegistry.class);
    VersionGuard guard = new VersionGuard(registry);

    @Test void pendingAndLatestIsProcessed() {
        when(registry.versionState(5)).thenReturn(VersionState.PENDING);
        when(registry.latestVersionId("d")).thenReturn(5L);
        assertTrue(guard.shouldProcess("d", 5));
    }

    @Test void duplicateOfActiveVersionIsSkipped() {
        when(registry.versionState(5)).thenReturn(VersionState.ACTIVE);
        assertFalse(guard.shouldProcess("d", 5));
        verify(registry, never()).latestVersionId(anyString());
    }

    @Test void staleEventIsSkippedWhenNewerVersionExists() {
        when(registry.versionState(5)).thenReturn(VersionState.PENDING);
        when(registry.latestVersionId("d")).thenReturn(6L);
        assertFalse(guard.shouldProcess("d", 5));
    }

    @Test void failedVersionIsProcessableSoReplayWorks() {
        when(registry.versionState(5)).thenReturn(VersionState.FAILED);
        when(registry.latestVersionId("d")).thenReturn(5L);
        assertTrue(guard.shouldProcess("d", 5));
    }

    @Test void unknownVersionIsSkipped() {
        when(registry.versionState(9)).thenReturn(VersionState.UNKNOWN);
        assertFalse(guard.shouldProcess("d", 9));
    }
}
```

(`VersionGuard` is package-private in `dev.hashar.rag.kafka`, so the test lives in the same package.) For a full broker test later, use `@EmbeddedKafka` from `spring-kafka-test` or a Testcontainers Kafka container; check the container class name for your Testcontainers version, because the Kafka module was reorganized between major versions. The Compose-based drills above already give you end-to-end confidence for this chapter.

## 6. Production notes

- **Partition count is your parallelism ceiling.** 3 partitions means at most 3 active consumers per group. You cannot reduce partitions later and increasing them changes key-to-partition mapping (ordering of in-flight keys can break once).
- **Rebalances.** When a consumer joins or leaves, partitions move and in-flight records are redelivered. Our guard plus idempotent writes make that harmless. Keep `max.poll.interval.ms` above your worst-case record time, or the broker thinks you died and rebalances in the middle of the work.
- **Lag is the health metric.** Alert on consumer lag growth, not CPU. Spring Boot exposes the Kafka client metrics through Micrometer (wired in Ch 24).
- **Rate limits.** The embedding provider limits requests per minute. With 3 concurrent index workers you can exceed it; the retry backoff absorbs small overshoot. For a hard cap, lower `concurrency` or add a token-bucket in front of the embedder (the Redis limiter in Ch 20 is the same idea).
- **DLT hygiene.** A DLT nobody watches is a silent data-loss pipe. Alert on `status='NEW'` rows older than a day.
- **Schema evolution.** Add optional fields freely, never rename or retype. A breaking change means a new topic version (`.v2`) and a migration period. This is why the topics have `.v1`.
- **Security.** The dev broker is `PLAINTEXT` with no auth. In Kubernetes (Ch 25) you will enable TLS and SASL, or run with network policies.
- **Ordering across stages.** Because each stage re-keys by `docId`, per-document order holds end to end. Across documents there is no ordering, and nothing in our design needs one.

## 7. Common mistakes

1. **Assuming exactly-once.** Kafka gives at-least-once to consumers by default. If your handler is not idempotent, redelivery corrupts data.
2. **Committing the offset before the work is done** (auto-commit left on). A crash then loses messages silently.
3. **Retrying permanent errors.** A malformed message blocks its partition for the whole backoff, then fails anyway.
4. **Sending the next-stage message without waiting for the ack.** The offset is committed, the send fails, the document is lost between stages. Hence `.get()`.
5. **Replaying before fixing the cause.** You create the same dead letter again, and now it has a replay count.
6. **A DLT with fewer partitions than the source and a fixed partition number.** Publish fails. We pass partition `-1` for that reason.
7. **Big messages and the default 1 MB limit.** Both broker topic config and producer `max.request.size` must be raised, or use the claim-check pattern.
8. **Changing the key.** Keying by anything other than `docId` loses per-document ordering and reintroduces stale-write races.

## 8. Checkpoint

**Questions**

1. Why does a consumer have to tolerate duplicates even with `enable.idempotence=true` on the producer?
2. In `ChunkWorker`, why do we call `.get()` on the send before returning from the listener?
3. An event for version 5 of a document arrives after version 6 has already been activated. What happens, and which two ingredients make that safe?
4. Name one permanent and one transient failure in this pipeline, and what the error handler does with each.
5. The app crashes between `registry.registerVersion` and the Kafka send. What state is left, and how does the system recover without any manual step?

**Exercise (about 45 minutes).** Add a metric `rag.ingest.deadletters` (Micrometer counter, tag `topic`) incremented in `DeadLetterRecorder`, and a scheduled check that logs a WARN if any `ingestion_dead_letters` row has `status='NEW'` and is older than one hour. Then write the one-paragraph runbook "A document is stuck, what do I do?" in `docs/runbook-ingestion.md` (find the dead letter, read the error, fix the cause, replay, verify `ACTIVE`).

## 9. Interview and portfolio angle

**How to say it (60 seconds):** "I split ingestion into discovery, chunking and indexing connected by Kafka topics keyed by document ID, so per-document order is preserved. Delivery is at-least-once, so every consumer first checks the registry: skip if that version is already done or a newer one exists, otherwise process. Writes are idempotent through deterministic chunk IDs. Transient errors retry with exponential backoff; permanent ones go straight to a dead-letter topic, which I persist in PostgreSQL and can replay after fixing the cause. And I wrote an ADR saying Kafka is overkill at this corpus size: I chose it to learn and to show the design at 100× scale, and the ADR lists what it would buy me there: backpressure, independent scaling, failure isolation, replay."

**Why the ADR matters:** interviewers trust a candidate who can say "this was not necessary, here is what it costs and when it pays off".

**README snippet**

```markdown
### Event-driven ingestion (Kafka)
- Topics: `rag.doc-changed.v1`, `rag.chunks-ready.v1` (+ `.DLT`), keyed by docId
- Idempotent consumers (version guard), exponential backoff, dead-letter topic persisted to PostgreSQL with replay
- ADR-003 explains why this is deliberately more than the data volume needs
```

## 10. Summary

- Kafka splits ingestion into independently scalable stages; the key is `docId`, which preserves per-document order.
- Delivery is at-least-once, so correctness comes from idempotent consumers (version guard plus deterministic chunk IDs).
- Retry transient failures with backoff; send permanent failures straight to a DLT; persist and replay dead letters after fixing the cause.
- The PostgreSQL/Kafka dual write is tolerated here because discovery is re-runnable; the outbox pattern is the upgrade path.
- For 5,000 files this is more machinery than needed, and the ADR says so out loud.

**Next chapter (19):** your embedding model or index mapping will change one day. We build a **Spring Batch** job that re-embeds everything into a new index (`chunks_v2`), validates it, swaps the alias with zero downtime, and keeps a rollback path.

## 11. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 18 — Kafka ingestion pipeline
- Done: Kafka (KRaft) in Compose; topics rag.doc-changed.v1 and rag.chunks-ready.v1 keyed by docId; DiscoveryPublisher, ChunkWorker, IndexWorker with a shared VersionGuard; DefaultErrorHandler with exponential backoff + DLTs; dead letters persisted in PostgreSQL with a replay endpoint; ADR-003 "Kafka is overkill here"; tag ch18.
- Decided: String serializers + own JsonMapper (Jackson 3) instead of Spring Kafka JSON classes; FAILED versions are processable so replay works; dual write accepted (outbox noted as upgrade); 3 partitions, replication 1 in dev only.
- Next / open: Ch 19 Spring Batch full re-index (also uses SourceReader); admin endpoints unauthenticated until Ch 22; consumer-lag metrics in Ch 24; refactor IndexedChunk to carry ChunkMeta instead of a SourceDocument.
```
