# Chapter 8 — Embedding and indexing

**Chapter:** 8 of 29 · **Phase:** 1 (Naive RAG end to end) · **Estimated time:** 5 hours (2 sessions)
- Session A (about 2 h): concepts, the Chapter 6 → 7 adapter, batching and retries
- Session B (about 3 h): bulk indexing, tests, the idempotency check, README snippet

**Prerequisites**
- Chapters 1–7 done. This chapter wires together what you already built:
  - Ch 5: the `chunks` alias, the strict mapping, `ChunkIndexInitializer`, `SearchProperties`
  - Ch 6: `ManifestReader`, `DocumentLoader`, `SourceDocument`
  - Ch 7: `HeadingAwareChunker`, `Section`, `Chunk`, `ChunkStats`
- Docker running, Elasticsearch up from your Chapter 4 compose file, and an OpenAI API key.

---

## 1. Goal

After this chapter you can:

- Turn a Chapter 6 `SourceDocument` into Chapter 7 chunks (the two chapters do not plug together directly; this chapter adds the missing adapter).
- Embed chunks in batches through Spring AI and check that the vectors match the index.
- Bulk-index chunks into the `chunks` alias with the deterministic IDs Chapter 7 already produces.
- Retry only what can succeed, and report what cannot.
- Re-run the whole command without creating duplicates, and see a cost estimate before spending anything.

---

## 2. The simple idea

Think of a mail room that prints a fingerprint for every letter and files it in a cabinet.

- **Embedding** is the fingerprint: the model reads a chunk and returns 1536 numbers that capture its meaning.
- **Batching** is loading the post van in groups instead of one letter per trip.
- **Bulk indexing** is delivering a whole group to the cabinet in one trip.
- **Deterministic IDs** are address labels. Filing the same letter under the same label twice replaces it; it never makes a second copy.

---

## 3. Concepts, step by step

### 3.1 The gap between Chapter 6 and Chapter 7

Chapter 6 produces a `SourceDocument` with **flat text** plus a **flat list of headings** (`level`, `title`). Chapter 7's chunker wants **sections**: for each heading, its heading path (outermost first) and the body text under it.

```text
SourceDocument                         Section list (what the chunker takes)
  text:     "Endpoints\n\nUse ...\n\n   →   [Actuator, Endpoints]          "Use ..."
             Details\n\nSee ..."            [Actuator, Endpoints, Details]  "See ..."
  headings: [(2,Endpoints),(3,Details)]
```

The adapter (`SectionSplitter`, Step 5) finds each heading title inside the text, in order, and cuts the text between them. It tracks a stack of levels to build the heading path, the same way the Chapter 7 demo does.

How well this works depends on what each Chapter 6 parser leaves in the text:

| Format | Heading in the text | Result |
|---|---|---|
| AsciiDoc | On its own line (the parser writes `title` plus a blank line) | Reliable |
| Markdown | On its own line (commonmark text renderer) | Reliable, but see the note below |
| HTML | Everything is one line (`Element.text()`) | Works through a fallback match. A title that also appears earlier as an ordinary word can match too early. Fix in the parser later |

The adapter counts headings it could not find (`unmatchedHeadings`) and the ingestion log prints the total. A sudden rise means a parser changed.

### 3.2 What an embedding costs

An embedding is a list of floats, **1536** per chunk for `text-embedding-3-small` (decided in Chapter 2, fixed in your mapping by Chapter 5).

| Cost | Source | Why it matters |
|---|---|---|
| Money | The provider charges per input token | Re-running the whole corpus is not free |
| Time | Every API call has network latency | One call per chunk is slow |
| Storage | 1536 floats × 4 bytes ≈ 6 KB per chunk before index overhead | 100,000 chunks ≈ 600 MB raw |

A **token** is the unit providers charge by. Chapter 7 sized chunks with `chars / 4`; it exposes this as `Chunk.approxTokens()`, and we reuse it for the pre-run estimate. After the run we report the provider's real token count from the response.

### 3.3 Batching

The `EmbeddingModel` interface accepts a list of texts per call and returns one vector per text, in order. We send 64 chunks per call and index each batch **right after** it is embedded. This keeps memory flat (we never hold the whole corpus of vectors) and means a crash loses at most one batch of work.

Spring AI also offers `embed(List<Document>, options, BatchingStrategy)`. We do our own batching because we want to see the batch boundaries, retry per batch, and log progress.

### 3.4 Retries: three layers, and why they multiply

A retry is a second attempt after a short wait. It only helps for transient failures.

| Error | Retry? |
|---|---|
| Network timeout, connection reset | Yes |
| HTTP 429 (rate limited) | Yes, with backoff |
| HTTP 5xx | Yes |
| HTTP 400 or a mapping rejection | **No**: it fails identically every time |
| HTTP 401/403 (bad key) | **No** |

**Exponential backoff with jitter** means waiting 0.5 s, then about 1 s, then about 2 s, each with a small random extra, so many clients do not retry at the same instant.

Important: **retries already exist below your code.** The Spring AI OpenAI documentation lists `spring.ai.retry.max-attempts` (default 10, initial interval 2 s, multiplier 5) and `spring.ai.openai.max-retries` (default 3). If you add your own retry on top without limiting those, one bad batch can mean 3 × (several) attempts and minutes of waiting. We therefore (a) cap the lower layers in configuration and (b) keep our own layer small (3 attempts) and selective.

### 3.5 Bulk indexing and the `_bulk` trap

Elasticsearch's `_bulk` endpoint takes many operations in one request, as newline-delimited JSON (NDJSON): an action line, then a document line, repeated.

The easy-to-miss fact: **a bulk request returns HTTP 200 even when some items failed.** Each item has its own status. We always read the item list.

We use the **`index` action**, not `create`. `index` replaces a document with the same `_id`, so re-runs are safe. `create` fails with a version conflict.

### 3.6 Idempotency and the IDs you already have

**Idempotent** means: running twice leaves the same final state as running once.

Chapter 7 already gives every chunk `chunkId = docId#ordinal`, and Chapter 6's `docId` is `product:page`, so IDs look like:

```text
spring-boot:actuator/endpoints.adoc#3
```

We use `chunk.chunkId()` as the Elasticsearch `_id`. Nothing in this chapter invents a new ID. A re-run overwrites finished chunks; an interrupted run is simply continued by running again.

**Known gap:** if a page shrinks from 10 chunks to 8, `#8` and `#9` stay in the index as stale chunks. Chapter 17 (change detection and deletes) fixes this. Chapter 8 does not.

### 3.7 Refresh

New documents become searchable after a **refresh** (about once per second by default). We force one refresh at the end of the run, not after every batch.

### 3.8 A licence rule that must live in code

Chapter 6 promised: *"Chapter 8 will refuse to index a local-only product into any index that is not local."* Elasticsearch docs are CC BY-NC-ND (Chapter 3). We add a guard that stops the run if any `localOnly` product is about to go to a non-local Elasticsearch host. Note that chunk text is also sent to a hosted embedding API. For personal learning that is your call to make; keep it in mind for anything public.

---

## 4. Diagrams

### 4.1 The ingestion pipeline (with the Chapter 6 → 7 adapter)

```mermaid
flowchart LR
    A["data/manifest.yaml<br/>data/starter-files.txt"] --> B["ManifestReader + DocumentLoader<br/>(Ch 6)"]
    B --> C["SourceDocument<br/>flat text + headings"]
    C --> D["SectionSplitter<br/>(this chapter)"]
    D --> E["List of Section<br/>headingPath + body"]
    E --> F["HeadingAwareChunker<br/>(Ch 7)"]
    F --> G["Chunk<br/>chunkId = docId#ordinal"]
    G --> H{"Dry run?"}
    H -- yes --> I["Print chunk stats<br/>and cost estimate"]
    H -- no --> J["Local-only guard"]
    J --> K["Batch of 64:<br/>embed via Spring AI"]
    K --> L["Check vector length<br/>and model name"]
    L --> M["POST /_bulk<br/>index into alias chunks"]
    M --> N{"Failed items?"}
    N -- "429 / 5xx" --> M
    N -- "400 etc." --> O["Report, exit non-zero"]
    N -- none --> P["Next batch, then<br/>one refresh at the end"]
```

### 4.2 One batch with retries

```mermaid
sequenceDiagram
    participant S as IngestionService
    participant E as EmbeddingModel (Spring AI)
    participant ES as Elasticsearch

    S->>E: embedForResponse(64 texts)
    alt transient error
        E-->>S: error
        Note over S: backoff + jitter, same batch again
        S->>E: embedForResponse(64 texts)
    end
    E-->>S: 64 vectors, model name, token usage
    Note over S: check length = 1536, model matches config
    S->>ES: POST /_bulk (64 index actions)
    ES-->>S: 200, items[]
    Note over S: item 17 is 429: resend only item 17<br/>item 40 is 400: report, never resend
    S->>ES: POST /_bulk (item 17 only)
    ES-->>S: 200, items[]
```

---

## 5. Versions assumed and the contract with your earlier chapters

| Component | Version | Notes |
|---|---|---|
| Java | 21 | Chapters 4–7 |
| Spring Boot | 4.1.0 | Chapter 4. Boot 4 uses Jackson 3, so JSON classes live in `tools.jackson.*` |
| Spring AI | 2.0.x | `EmbeddingModel` API checked against the 2.0.x Javadoc. Use the patch line in `docs/versions.md` |
| Starter | `spring-ai-starter-model-openai` | Name confirmed in the Spring AI OpenAI embeddings page |
| Elasticsearch | 9.x, as pinned in `.env` | We call it with Spring `RestClient`, as Chapter 5 does. No new Elasticsearch client dependency |
| Embedding model | `text-embedding-3-small`, 1536 dims | Chapters 2 and 5 |

**What I checked against your files** (this replaces the guesses in the first draft of this chapter):

| Item | Your actual code | What this chapter does |
|---|---|---|
| Source documents | No `StarterCorpus`. Ch 6 has `ManifestReader.read(Path)` and `DocumentLoader.loadAll(Path)`, in `com.example.rag.ingest` | A small `StarterCorpus` component is added here that only wraps those two |
| Chunker call | `HeadingAwareChunker(ChunkerSettings)` with `chunk(String docId, List<Section>)`. Not `chunk(SourceDocument)` | `SectionSplitter` converts `SourceDocument` to sections |
| Chunk ID | `Chunk.chunkId()` already is `docId#ordinal` | Used directly as the `_id` |
| Packages | `SourceDocument`, `Heading`, `ProductMeta` are in `com.example.rag.ingest`. Chunker classes are in `com.example.rag.chunking` | New classes go in `ingest`; imports match |
| Elasticsearch access | Spring `RestClient`, `SearchProperties(baseUrl, alias, mappingVersion, embeddingDims, embeddingModel)` in `com.example.rag.search` | `BulkIndexer` uses `RestClient`. Dimensions, model name and alias come from `SearchProperties`, not a second copy |
| Mapping fields | `doc_id, product, source_url, source_commit, license, title, heading_path, chunk_index, token_count, content, embedding`, with `dynamic: strict` | The document body sends exactly these fields |
| Config file | `application.yml` with `app.search.*` | Same file and prefix |
| Chunker bean | `HeadingAwareChunker` is a plain class, not a Spring bean | A small `@Configuration` creates it |
| Local-only rule | Ch 6 promised Ch 8 would enforce it | `LocalOnlyGuard` |

**What I ran and what I did not.** I extracted your Chapter 6 and 7 classes from your chapter files, compiled `SectionSplitter` against them, and ran it on fixtures (AsciiDoc through your real parser, flat HTML-style text, duplicate headings, a missing heading, no headings). The Spring-dependent classes (`BatchEmbedder`, `BulkIndexer`, the services) and the Testcontainers test were **not** compiled or run here. I also could not run the Markdown and HTML parsers (they need jsoup and commonmark). Treat first-run compile errors as normal and check the **VERIFY** notes.

---

## 6. Hands-on

Work in your Chapter 4 project on a new branch: `git checkout -b ch08-ingest`. All new classes below go in `com.example.rag.ingest` unless stated.

### Step 1 — Dependency

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-openai</artifactId>
</dependency>
```

Your Spring AI BOM import from Chapter 1 or 4 supplies the version. Check with:

```bash
./mvnw dependency:tree | grep -i "spring-ai"
```

jsoup, commonmark and SnakeYAML are already there from Chapter 6. Nothing else is added.

### Step 2 — Configuration

Add to `src/main/resources/application.yml` (keep your Chapter 5 `app.search` block as it is):

```yaml
spring:
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}              # never commit a key
      max-retries: 3                          # SDK-level retries (documented default is 3)
      embedding:
        model: ${app.search.embedding-model}  # one source of truth: the Chapter 5 setting
    retry:
      max-attempts: 3                         # Spring AI retry layer (documented default is 10)

rag:
  chunking:
    max-tokens: 500
    overlap-tokens: 50
  ingest:
    batch-size: 64
    max-attempts: 3
    initial-backoff: 500ms
    price-per-million-tokens: 0.02            # check the provider pricing page
    data-dir: data
```

Create `src/main/resources/application-ingest.yml`:

```yaml
spring:
  main:
    web-application-type: none
```

**VERIFY (property key):** the Spring AI 2.1 documentation lists `spring.ai.openai.embedding.model`. Some pages also mention `spring.ai.openai.embedding.options.model`. Check the page for your exact 2.0.x version. This matters: the documented default model is `text-embedding-ada-002`, which **also returns 1536 dimensions**, so a wrong key would silently embed with the wrong model. Step 8 checks the model name returned by the API for exactly this reason.

**Note:** with the starter on the classpath, any test that loads the full Spring context needs `OPENAI_API_KEY` set, or `spring.ai.model.embedding=none` in its test properties (documented switch).

### Step 3 — Typed configuration

```java
package com.example.rag.ingest;

import java.time.Duration;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

@ConfigurationProperties(prefix = "rag.ingest")
public record IngestProperties(
        @DefaultValue("64") int batchSize,
        @DefaultValue("3") int maxAttempts,
        @DefaultValue("500ms") Duration initialBackoff,
        @DefaultValue("0.02") double pricePerMillionTokens,
        @DefaultValue("data") String dataDir) {
}
```

Your main class already scans `SearchProperties` from Chapter 5. If you used `@EnableConfigurationProperties(SearchProperties.class)`, add `IngestProperties.class` to it, or switch to `@ConfigurationPropertiesScan`.

### Step 4 — Small utilities: exception, batching, retry

```java
package com.example.rag.ingest;

public class IngestException extends RuntimeException {
    public IngestException(String message) { super(message); }
    public IngestException(String message, Throwable cause) { super(message, cause); }
}
```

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

```java
package com.example.rag.ingest;

import java.time.Duration;
import java.util.concurrent.ThreadLocalRandom;
import java.util.function.Predicate;
import java.util.function.Supplier;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public final class Retry {

    private static final Logger log = LoggerFactory.getLogger(Retry.class);

    private Retry() {
    }

    /**
     * Runs the action. If it throws a RuntimeException that {@code retryable} accepts, waits
     * (exponential backoff plus jitter) and tries again, up to maxAttempts in total.
     * Exceptions that are not retryable are rethrown at once.
     */
    public static <T> T run(String label, int maxAttempts, Duration initialBackoff,
                            Predicate<RuntimeException> retryable, Supplier<T> action) {
        long backoffMs = initialBackoff.toMillis();
        for (int attempt = 1; ; attempt++) {
            try {
                return action.get();
            } catch (RuntimeException e) {
                if (!retryable.test(e)) {
                    throw e;
                }
                if (attempt >= maxAttempts) {
                    throw new IngestException(label + " failed after " + attempt + " attempts", e);
                }
                long sleepMs = backoffMs + ThreadLocalRandom.current().nextLong(backoffMs / 2 + 1);
                log.warn("{} attempt {} failed ({}); retrying in {} ms", label, attempt, e.getMessage(), sleepMs);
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

### Step 5 — The adapter: `SourceDocument` → sections

This is the piece that was missing between Chapters 6 and 7. It lives in `com.example.rag.ingest` and imports `Section` from your chunking package.

```java
package com.example.rag.ingest;

import com.example.rag.chunking.Section;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;

/**
 * Adapter between Chapter 6 and Chapter 7.
 * A SourceDocument holds flat text plus a flat list of headings (level + title).
 * The chunker wants sections: a heading path and the body text under it.
 * We find each heading inside the text, in order, and cut the text between them.
 */
public final class SectionSplitter {

    /** sections: ready for HeadingAwareChunker. unmatchedHeadings: headings we could not find in the text. */
    public record Result(List<Section> sections, int unmatchedHeadings) {
    }

    private record Hit(int level, String title, int start, int end) {
    }

    private SectionSplitter() {
    }

    public static Result split(SourceDocument doc) {
        String text = doc.text();

        List<Hit> hits = new ArrayList<>();
        int unmatched = 0;
        int cursor = 0;                       // headings appear in order, so never search backwards
        for (Heading h : doc.headings()) {
            int at = find(text, h.title(), cursor);
            if (at < 0) {
                unmatched++;
                continue;
            }
            int end = at + h.title().length();
            hits.add(new Hit(h.level(), h.title(), at, end));
            cursor = end;
        }

        List<Section> sections = new ArrayList<>();
        int firstStart = hits.isEmpty() ? text.length() : hits.get(0).start();
        addIfNotBlank(sections, preamblePath(doc), text.substring(0, firstStart));

        Deque<Hit> stack = new ArrayDeque<>();    // the current heading path, outermost at the bottom
        for (int i = 0; i < hits.size(); i++) {
            Hit h = hits.get(i);
            while (!stack.isEmpty() && stack.peek().level() >= h.level()) {
                stack.pop();
            }
            stack.push(h);

            int bodyEnd = (i + 1 < hits.size()) ? hits.get(i + 1).start() : text.length();
            List<String> path = new ArrayList<>();
            stack.descendingIterator().forEachRemaining(x -> path.add(x.title()));
            addIfNotBlank(sections, path, text.substring(h.end(), bodyEnd));
        }
        return new Result(sections, unmatched);
    }

    private static List<String> preamblePath(SourceDocument doc) {
        String t = doc.title();
        return (t == null || t.isBlank()) ? List.of() : List.of(t);
    }

    private static void addIfNotBlank(List<Section> out, List<String> path, String body) {
        if (!body.isBlank()) {
            out.add(new Section(path, body));
        }
    }

    /**
     * Finds a heading title at or after {@code from}.
     * Best match: the title alone on its own line (AsciiDoc and Markdown output).
     * Fallback: the first whitespace-bounded match (HTML text has no line breaks).
     */
    static int find(String text, String title, int from) {
        if (title == null || title.isBlank()) {
            return -1;
        }
        int fallback = -1;
        int idx = text.indexOf(title, from);
        while (idx >= 0) {
            int end = idx + title.length();
            boolean lineStart = idx == 0 || text.charAt(idx - 1) == '\n';
            boolean lineEnd = end == text.length() || text.charAt(end) == '\n';
            if (lineStart && lineEnd) {
                return idx;
            }
            boolean boundedBefore = idx == 0 || Character.isWhitespace(text.charAt(idx - 1));
            boolean boundedAfter = end == text.length() || Character.isWhitespace(text.charAt(end));
            if (fallback < 0 && boundedBefore && boundedAfter) {
                fallback = idx;
            }
            idx = text.indexOf(title, idx + 1);
        }
        return fallback;
    }
}
```

Behaviour you can rely on (all run against your real Chapter 6 and 7 classes):

- A heading with an empty body produces no section; its child section carries the full path (`Spring Boot Test Page > Endpoints > Details`).
- Two headings with the same title (two `== Endpoints`) are matched in order, so each keeps its own body.
- Text before the first heading becomes a section whose path is the document title.
- A document with no headings becomes one section titled with the document title.
- A heading that cannot be found is counted, and its text stays in the previous section.

Test it:

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;

import com.example.rag.chunking.Section;
import java.util.List;
import org.junit.jupiter.api.Test;

class SectionSplitterTest {

    private static SourceDocument doc(String title, String text, List<Heading> headings) {
        return new SourceDocument("p:page.adoc", "p", title, text, headings,
                "https://example.invalid", "Apache-2.0", "abc", "hash", List.of());
    }

    @Test
    void buildsHeadingPathsFromLevels() {
        String text = "Page\n\nEndpoints\n\nUse the actuator.\n\nDetails\n\nSee the example.\n\nSecurity\n\nLock it down.";
        var d = doc("Page", text, List.of(new Heading(1, "Page"), new Heading(2, "Endpoints"),
                new Heading(3, "Details"), new Heading(2, "Security")));

        var r = SectionSplitter.split(d);

        assertThat(r.unmatchedHeadings()).isZero();
        assertThat(r.sections()).extracting(Section::headingPath).containsExactly(
                List.of("Page", "Endpoints"),
                List.of("Page", "Endpoints", "Details"),
                List.of("Page", "Security"));
    }

    @Test
    void sameTitleTwiceKeepsEachBody() {
        String text = "Page\n\nOverview\n\nfirst body\n\nOverview\n\nsecond body";
        var d = doc("Page", text, List.of(new Heading(1, "Page"), new Heading(2, "Overview"), new Heading(2, "Overview")));

        var r = SectionSplitter.split(d);

        assertThat(r.sections()).hasSize(2);
        assertThat(r.sections().get(0).body()).contains("first body").doesNotContain("second");
        assertThat(r.sections().get(1).body()).contains("second body");
    }

    @Test
    void worksOnFlatHtmlStyleText() {
        String text = "Kafka stores records in partitions. Replication Each partition has replicas. Design notes Design is hard.";
        var d = doc("Kafka Design", text, List.of(new Heading(2, "Replication"), new Heading(2, "Design notes")));

        var r = SectionSplitter.split(d);

        assertThat(r.sections()).extracting(s -> s.headingPath().get(s.headingPath().size() - 1))
                .containsExactly("Kafka Design", "Replication", "Design notes");
    }

    @Test
    void countsHeadingsItCannotFindAndKeepsTheirText() {
        var d = doc("T", "T\n\nbody one\n\nOther\n\nbody two",
                List.of(new Heading(1, "T"), new Heading(2, "Gone"), new Heading(2, "Other")));

        var r = SectionSplitter.split(d);

        assertThat(r.unmatchedHeadings()).isEqualTo(1);
        assertThat(r.sections()).hasSize(2);
    }

    @Test
    void documentWithoutHeadingsBecomesOneSection() {
        var r = SectionSplitter.split(doc("Pods", "Just text here.", List.of()));

        assertThat(r.sections()).hasSize(1);
        assertThat(r.sections().get(0).headingPath()).containsExactly("Pods");
    }
}
```

### Step 6 — Wire Chapters 6 and 7 as Spring beans

Your Chapter 6 and 7 classes are plain Java. Two tiny components make them injectable.

```java
package com.example.rag.ingest;

import java.io.IOException;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import org.springframework.stereotype.Component;

/** Loads the starter corpus using the Chapter 6 classes. Lazy, so a web-only run never needs a pinned manifest. */
@Component
public class StarterCorpus {

    private final Path dataDir;
    private Map<String, ProductMeta> products;

    public StarterCorpus(IngestProperties props) {
        this.dataDir = Path.of(props.dataDir());
    }

    public synchronized Map<String, ProductMeta> products() throws IOException {
        if (products == null) {
            products = ManifestReader.read(dataDir.resolve("manifest.yaml"));   // throws if a product is not pinned
        }
        return products;
    }

    public List<SourceDocument> load() throws IOException {
        return new DocumentLoader(dataDir.resolve("starter"), products())
                .loadAll(dataDir.resolve("starter-files.txt"));
    }
}
```

Run the jar from the repository root, because `data/` is a relative path.

```java
package com.example.rag.ingest;

import com.example.rag.chunking.ChunkerSettings;
import com.example.rag.chunking.HeadingAwareChunker;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ChunkingConfig {

    @Bean
    HeadingAwareChunker headingAwareChunker(
            @Value("${rag.chunking.max-tokens:500}") int maxTokens,
            @Value("${rag.chunking.overlap-tokens:50}") int overlapTokens) {
        return new HeadingAwareChunker(new ChunkerSettings(maxTokens, overlapTokens));
    }
}
```

### Step 7 — Job, command and report types, and the index document

One public type per file (a Java rule). Four small files:

```java
package com.example.rag.ingest;

import com.example.rag.chunking.Chunk;

/** One chunk plus the document it came from. The chunk ID is the Elasticsearch _id. */
public record ChunkJob(SourceDocument doc, Chunk chunk) {
    public String id() { return chunk.chunkId(); }
    public String text() { return chunk.text(); }
}
```

```java
package com.example.rag.ingest;

import java.util.Map;

/** One bulk action: the target _id and the document body. */
public record IndexCommand(String id, Map<String, Object> source) {
}
```

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;

public final class IndexReport {
    public int indexed;
    public long promptTokens;
    public final List<String> failed = new ArrayList<>();
}
```

```java
package com.example.rag.ingest;

import java.nio.charset.StandardCharsets;

public final class ChunkIds {
    private static final int ES_MAX_ID_BYTES = 512;   // Elasticsearch limit for _id

    private ChunkIds() {
    }

    public static String requireValid(String id) {
        if (id.getBytes(StandardCharsets.UTF_8).length > ES_MAX_ID_BYTES) {
            throw new IllegalArgumentException("Chunk id longer than " + ES_MAX_ID_BYTES + " bytes: " + id);
        }
        return id;
    }
}
```

The document body must match your **strict** Chapter 5 mapping exactly: all of these fields exist there, and any other field would be rejected.

```java
package com.example.rag.ingest;

import com.example.rag.chunking.Chunk;
import java.util.LinkedHashMap;
import java.util.Map;

public final class IndexDocuments {

    private IndexDocuments() {
    }

    public static Map<String, Object> toSource(ChunkJob job, float[] vector) {
        SourceDocument d = job.doc();
        Chunk c = job.chunk();
        Map<String, Object> m = new LinkedHashMap<>();
        m.put("doc_id", d.docId());
        m.put("product", d.product());
        m.put("source_url", d.sourceUrl());
        m.put("source_commit", d.sourceCommit());
        m.put("license", d.license());
        m.put("title", d.title());
        m.put("heading_path", String.join(" > ", c.headingPath()));
        m.put("chunk_index", c.ordinal());
        m.put("token_count", c.approxTokens());
        m.put("content", c.text());          // includes the breadcrumb (Chapter 7)
        m.put("embedding", vector);
        return m;
    }
}
```

### Step 8 — The batch embedder

```java
package com.example.rag.ingest;

import com.example.rag.search.SearchProperties;
import java.util.List;
import org.springframework.ai.embedding.Embedding;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.embedding.EmbeddingResponse;
import org.springframework.stereotype.Component;

@Component
public class BatchEmbedder {

    public record Embedded(List<float[]> vectors, long promptTokens) {
    }

    private final EmbeddingModel model;
    private final SearchProperties search;
    private final IngestProperties props;

    public BatchEmbedder(EmbeddingModel model, SearchProperties search, IngestProperties props) {
        this.model = model;
        this.search = search;
        this.props = props;
    }

    /** Embeds one batch. Returns one vector per text, in the same order, after checking them against the index. */
    public Embedded embed(List<String> texts) {
        EmbeddingResponse response = Retry.run(
                "embed " + texts.size() + " texts",
                props.maxAttempts(), props.initialBackoff(),
                BatchEmbedder::isRetryable,
                () -> model.embedForResponse(texts));

        List<float[]> vectors = response.getResults().stream().map(Embedding::getOutput).toList();
        if (vectors.size() != texts.size()) {
            throw new IngestException("Provider returned " + vectors.size() + " vectors for " + texts.size() + " texts");
        }
        for (float[] v : vectors) {
            if (v.length != search.embeddingDims()) {
                throw new IngestException("Model returned " + v.length + " dimensions but the index expects "
                        + search.embeddingDims() + ". Nothing was indexed. See Chapter 19 for a new index version.");
            }
        }

        // Same dimensions is not the same model: ada-002 and 3-small both return 1536.
        String used = response.getMetadata() == null ? null : response.getMetadata().getModel();
        if (used != null && !used.isBlank() && !used.startsWith(search.embeddingModel())) {
            throw new IngestException("Embedding model used was '" + used + "' but the index was built for '"
                    + search.embeddingModel() + "'. Check spring.ai.openai.embedding.model.");
        }

        var usage = response.getMetadata() == null ? null : response.getMetadata().getUsage();
        Integer prompt = usage == null ? null : usage.getPromptTokens();
        return new Embedded(vectors, prompt == null ? 0 : prompt);
    }

    /** Conservative: retry unknown runtime failures, never our own validation errors. */
    private static boolean isRetryable(RuntimeException e) {
        return !(e instanceof IllegalArgumentException) && !(e instanceof IngestException);
    }
}
```

`SearchProperties` supplies the dimensions and model name, so there is still one place to change them (Chapter 5's `app.search`), and the startup check from Chapter 5 and this per-batch check use the same numbers.

### Step 9 — The bulk indexer (Spring `RestClient`, as in Chapter 5)

Boot 4 auto-configures a Jackson 3 `JsonMapper` (package `tools.jackson.databind.json`). Its exceptions are unchecked.

```java
package com.example.rag.ingest;

import com.example.rag.search.SearchProperties;
import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.Set;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.HttpServerErrorException;
import org.springframework.web.client.ResourceAccessException;
import org.springframework.web.client.RestClient;
import tools.jackson.databind.json.JsonMapper;

@Component
public class BulkIndexer {

    private static final MediaType NDJSON = MediaType.parseMediaType("application/x-ndjson");
    private static final ParameterizedTypeReference<Map<String, Object>> MAP_TYPE = new ParameterizedTypeReference<>() { };
    /** Item statuses that can succeed later. */
    private static final Set<Integer> RETRYABLE_ITEM = Set.of(429, 500, 502, 503, 504);

    private final RestClient es;
    private final SearchProperties search;
    private final IngestProperties props;
    private final JsonMapper json;

    public BulkIndexer(RestClient.Builder builder, SearchProperties search, IngestProperties props, JsonMapper json) {
        this.es = builder.baseUrl(search.baseUrl()).build();
        this.search = search;
        this.props = props;
        this.json = json;
    }

    /** Convenience for tests and small jobs: all batches, then one refresh. */
    public IndexReport index(List<IndexCommand> commands) {
        IndexReport report = new IndexReport();
        for (List<IndexCommand> slice : Batches.partition(commands, props.batchSize())) {
            indexBatch(slice, report);
        }
        refresh();
        return report;
    }

    /** Sends one batch. Retries only the items that can still succeed. */
    public void indexBatch(List<IndexCommand> batch, IndexReport report) {
        List<IndexCommand> pending = batch;
        for (int attempt = 1; !pending.isEmpty(); attempt++) {
            List<Map<String, Object>> items = sendWithRetry(pending);
            if (items.size() != pending.size()) {
                throw new IngestException("Bulk response had " + items.size() + " items for " + pending.size() + " actions");
            }

            List<IndexCommand> retry = new ArrayList<>();
            for (int i = 0; i < items.size(); i++) {
                // Each item looks like {"index": {"_id": "...", "status": 201, "error": {...}}}
                @SuppressWarnings("unchecked")
                Map<String, Object> result = (Map<String, Object>) items.get(i).values().iterator().next();
                IndexCommand command = pending.get(i);               // bulk responses keep request order
                Object error = result.get("error");
                int status = ((Number) result.get("status")).intValue();

                if (error == null) {
                    report.indexed++;
                } else if (RETRYABLE_ITEM.contains(status) && attempt < props.maxAttempts()) {
                    retry.add(command);
                } else {
                    report.failed.add(command.id() + ": " + error);
                }
            }
            if (!retry.isEmpty()) {
                Retry.pause(props.initialBackoff().multipliedBy(1L << (attempt - 1)));
            }
            pending = retry;
        }
    }

    public void refresh() {
        es.post().uri("/{alias}/_refresh", search.alias()).retrieve().toBodilessEntity();
    }

    private List<Map<String, Object>> sendWithRetry(List<IndexCommand> commands) {
        byte[] body = toNdjson(commands).getBytes(StandardCharsets.UTF_8);
        Map<String, Object> response = Retry.run(
                "bulk " + commands.size() + " docs",
                props.maxAttempts(), props.initialBackoff(),
                BulkIndexer::isRetryableRequest,
                () -> es.post().uri("/_bulk").contentType(NDJSON).body(body).retrieve().body(MAP_TYPE));
        @SuppressWarnings("unchecked")
        List<Map<String, Object>> items = (List<Map<String, Object>>) response.get("items");
        return items;
    }

    /** Whole-request failures: network problems, 5xx and 429 are worth another try. A 400 is not. */
    private static boolean isRetryableRequest(RuntimeException e) {
        return e instanceof ResourceAccessException
                || e instanceof HttpServerErrorException
                || e instanceof HttpClientErrorException.TooManyRequests;
    }

    private String toNdjson(List<IndexCommand> commands) {
        StringBuilder sb = new StringBuilder();
        for (IndexCommand c : commands) {
            // Writing to the alias keeps this code unchanged when Chapter 19 swaps the index behind it.
            sb.append(json.writeValueAsString(Map.of("index", Map.of("_index", search.alias(), "_id", c.id())))).append('\n');
            sb.append(json.writeValueAsString(c.source())).append('\n');
        }
        return sb.toString();
    }
}
```

Read `indexBatch` slowly. Each item ends in one of three states: indexed, retry later, or give up. A single bad document never makes the other 63 resend.

**VERIFY:** `RestClient.Builder` is injected the same way your Chapter 5 `ChunkIndexInitializer` does it. If the `JsonMapper` import does not resolve, check that `spring-boot-starter-jackson` (Boot 4) is on the classpath.

### Step 10 — Cost estimate and the local-only guard

```java
package com.example.rag.ingest;

import java.util.List;

public record CostEstimate(long chunks, long tokens, double usd) {

    /** Uses Chapter 7's token estimate (chars / 4). The real count is reported after the run. */
    public static CostEstimate of(List<ChunkJob> jobs, IngestProperties p) {
        long tokens = jobs.stream().mapToLong(j -> j.chunk().approxTokens()).sum();
        return new CostEstimate(jobs.size(), tokens, tokens / 1_000_000.0 * p.pricePerMillionTokens());
    }
}
```

```java
package com.example.rag.ingest;

import java.net.URI;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.stream.Collectors;
import org.springframework.stereotype.Component;

/** Enforces the Chapter 6 promise: a local-only product never goes into a non-local index. */
@Component
public class LocalOnlyGuard {

    private static final Set<String> LOCAL_HOSTS = Set.of("localhost", "127.0.0.1", "::1", "[::1]");

    public void check(List<SourceDocument> docs, Map<String, ProductMeta> products, String elasticsearchBaseUrl) {
        String host = URI.create(elasticsearchBaseUrl).getHost();
        if (host != null && LOCAL_HOSTS.contains(host)) {
            return;
        }
        Set<String> restricted = docs.stream()
                .map(SourceDocument::product)
                .filter(p -> products.get(p) != null && products.get(p).localOnly())
                .collect(Collectors.toCollection(java.util.TreeSet::new));
        if (!restricted.isEmpty()) {
            throw new IllegalStateException("Refusing to index local-only products " + restricted
                    + " into non-local Elasticsearch host '" + host + "'. See docs licence notes (Chapter 3).");
        }
    }
}
```

Chapter 25 (Kubernetes) will need a deliberate way to allow a non-local host for a private cluster. Do not weaken this guard until then.

### Step 11 — The orchestrator and the command

```java
package com.example.rag.ingest;

import com.example.rag.chunking.Chunk;
import com.example.rag.chunking.ChunkStats;
import com.example.rag.chunking.HeadingAwareChunker;
import com.example.rag.search.SearchProperties;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class IngestionService {

    private static final Logger log = LoggerFactory.getLogger(IngestionService.class);

    private final StarterCorpus corpus;
    private final HeadingAwareChunker chunker;
    private final BatchEmbedder embedder;
    private final BulkIndexer indexer;
    private final LocalOnlyGuard guard;
    private final SearchProperties search;
    private final IngestProperties props;

    public IngestionService(StarterCorpus corpus, HeadingAwareChunker chunker, BatchEmbedder embedder,
                            BulkIndexer indexer, LocalOnlyGuard guard, SearchProperties search, IngestProperties props) {
        this.corpus = corpus;
        this.chunker = chunker;
        this.embedder = embedder;
        this.indexer = indexer;
        this.guard = guard;
        this.search = search;
        this.props = props;
    }

    public IndexReport ingest(boolean dryRun) throws IOException {
        List<SourceDocument> docs = corpus.load();
        guard.check(docs, corpus.products(), search.baseUrl());      // also runs in a dry run

        List<ChunkJob> jobs = new ArrayList<>();
        List<Chunk> chunks = new ArrayList<>();
        int sections = 0;
        int unmatched = 0;
        for (SourceDocument doc : docs) {
            SectionSplitter.Result split = SectionSplitter.split(doc);
            sections += split.sections().size();
            unmatched += split.unmatchedHeadings();
            for (Chunk chunk : chunker.chunk(doc.docId(), split.sections())) {
                ChunkIds.requireValid(chunk.chunkId());
                jobs.add(new ChunkJob(doc, chunk));
                chunks.add(chunk);
            }
        }
        log.info("Documents: {}  Sections: {}  Chunks: {}  Unmatched headings: {}",
                docs.size(), sections, jobs.size(), unmatched);
        log.info("\n{}", ChunkStats.of(chunks).toMarkdown());

        CostEstimate estimate = CostEstimate.of(jobs, props);
        log.info("Estimated tokens: {}  Estimated embedding cost: ${}",
                estimate.tokens(), String.format("%.4f", estimate.usd()));

        IndexReport report = new IndexReport();
        if (dryRun) {
            log.info("Dry run: nothing embedded, nothing indexed.");
            return report;
        }

        int batchNo = 0;
        List<List<ChunkJob>> batches = Batches.partition(jobs, props.batchSize());
        for (List<ChunkJob> batch : batches) {
            BatchEmbedder.Embedded embedded = embedder.embed(batch.stream().map(ChunkJob::text).toList());
            report.promptTokens += embedded.promptTokens();

            List<IndexCommand> commands = new ArrayList<>(batch.size());
            for (int i = 0; i < batch.size(); i++) {
                ChunkJob job = batch.get(i);
                commands.add(new IndexCommand(job.id(), IndexDocuments.toSource(job, embedded.vectors().get(i))));
            }
            indexer.indexBatch(commands, report);
            log.info("Batch {}/{} done (indexed so far: {})", ++batchNo, batches.size(), report.indexed);
        }
        indexer.refresh();

        log.info("Indexed: {}  Failed: {}  Provider-reported prompt tokens: {} (estimate was {})",
                report.indexed, report.failed.size(), report.promptTokens, estimate.tokens());
        report.failed.forEach(f -> log.error("Rejected: {}", f));
        if (!report.failed.isEmpty()) {
            throw new IngestException(report.failed.size() + " chunks were rejected; see log");
        }
        return report;
    }
}
```

```java
package com.example.rag.ingest;

import com.example.rag.search.ChunkIndexInitializer;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

/** Runs only with --spring.profiles.active=ingest, then the application exits. */
@Component
@Profile("ingest")
public class IngestCommand implements ApplicationRunner {

    private final ChunkIndexInitializer initializer;
    private final IngestionService service;

    public IngestCommand(ChunkIndexInitializer initializer, IngestionService service) {
        this.initializer = initializer;
        this.service = service;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        initializer.ensureIndex();          // idempotent (Chapter 5); guarantees the alias exists before we write
        service.ingest(args.containsOption("dry-run"));
    }
}
```

We call `ensureIndex()` directly because two `ApplicationRunner` beans have no guaranteed order. If the runner throws, Spring Boot stops and the JVM exits non-zero, which is what a CI job needs.

### Step 12 — Tests

**Retry logic** (no network):

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.time.Duration;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.Test;

class RetryTest {

    @Test
    void retriesUntilSuccess() {
        AtomicInteger calls = new AtomicInteger();
        String result = Retry.run("flaky", 4, Duration.ofMillis(1), e -> true, () -> {
            if (calls.incrementAndGet() < 3) {
                throw new RuntimeException("transient");
            }
            return "ok";
        });
        assertThat(result).isEqualTo("ok");
        assertThat(calls.get()).isEqualTo(3);
    }

    @Test
    void doesNotRetryWhenNotRetryable() {
        AtomicInteger calls = new AtomicInteger();
        assertThatThrownBy(() -> Retry.run("bad", 4, Duration.ofMillis(1), e -> false, () -> {
            calls.incrementAndGet();
            throw new IllegalArgumentException("permanent");
        })).isInstanceOf(IllegalArgumentException.class);
        assertThat(calls.get()).isEqualTo(1);
    }
}
```

**Batch embedder** (mocked Spring AI; checks model-name and dimension guards):

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.anyList;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import com.example.rag.search.SearchProperties;
import java.time.Duration;
import java.util.List;
import org.junit.jupiter.api.Test;
import org.springframework.ai.embedding.Embedding;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.embedding.EmbeddingResponse;
import org.springframework.ai.embedding.EmbeddingResponseMetadata;

class BatchEmbedderTest {

    private final SearchProperties search = new SearchProperties("http://x", "chunks", 1, 3, "text-embedding-3-small");
    private final IngestProperties props = new IngestProperties(2, 2, Duration.ofMillis(1), 0.02, "data");

    private static EmbeddingResponse response(String model, float[]... vectors) {
        EmbeddingResponse r = mock(EmbeddingResponse.class);
        List<Embedding> results = java.util.Arrays.stream(vectors).map(v -> {
            Embedding e = mock(Embedding.class);
            when(e.getOutput()).thenReturn(v);
            return e;
        }).toList();
        when(r.getResults()).thenReturn(results);
        EmbeddingResponseMetadata meta = new EmbeddingResponseMetadata();
        meta.setModel(model);
        when(r.getMetadata()).thenReturn(meta);
        return r;
    }

    private BatchEmbedder embedderReturning(EmbeddingResponse r) {
        EmbeddingModel model = mock(EmbeddingModel.class);
        when(model.embedForResponse(anyList())).thenReturn(r);
        return new BatchEmbedder(model, search, props);
    }

    @Test
    void returnsVectorsInOrder() {
        var r = response("text-embedding-3-small", new float[]{1, 0, 0}, new float[]{0, 1, 0});

        var out = embedderReturning(r).embed(List.of("a", "b"));

        assertThat(out.vectors()).hasSize(2);
        assertThat(out.vectors().get(1)[1]).isEqualTo(1f);
    }

    @Test
    void rejectsWrongDimensions() {
        var r = response("text-embedding-3-small", new float[]{1, 0});

        assertThatThrownBy(() -> embedderReturning(r).embed(List.of("a")))
                .isInstanceOf(IngestException.class).hasMessageContaining("dimensions");
    }

    @Test
    void rejectsADifferentModelEvenWithSameDimensions() {
        var r = response("text-embedding-ada-002", new float[]{1, 0, 0});

        assertThatThrownBy(() -> embedderReturning(r).embed(List.of("a")))
                .isInstanceOf(IngestException.class).hasMessageContaining("ada-002");
    }
}
```

**Idempotency and strict mapping**, against a real Elasticsearch. This follows your Chapter 5 test style (no Spring context, a container, and your `ChunkIndexInitializer`):

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;

import com.example.rag.search.ChunkIndexInitializer;
import com.example.rag.search.SearchProperties;
import java.time.Duration;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;
import org.testcontainers.elasticsearch.ElasticsearchContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import tools.jackson.databind.json.JsonMapper;

@Testcontainers
class BulkIndexerIT {

    // Same pinned 9.x tag as docker-compose.yml. Security settings: see the note in your Chapter 5 test.
    @Container
    static ElasticsearchContainer es =
            new ElasticsearchContainer("docker.elastic.co/elasticsearch/elasticsearch:9.0.0")
                    .withEnv("xpack.security.enabled", "false");

    private static final ParameterizedTypeReference<Map<String, Object>> MAP = new ParameterizedTypeReference<>() { };

    private SearchProperties search() {
        return new SearchProperties("http://" + es.getHttpHostAddress(), "chunks", 1, 1536, "text-embedding-3-small");
    }

    private RestClient http() {
        return RestClient.builder().baseUrl("http://" + es.getHttpHostAddress()).build();
    }

    private BulkIndexer indexer() {
        IngestProperties props = new IngestProperties(64, 3, Duration.ofMillis(10), 0.02, "data");
        return new BulkIndexer(RestClient.builder(), search(), props, JsonMapper.builder().build());
    }

    @BeforeEach
    void freshIndex() throws Exception {
        try {
            http().delete().uri("/chunks_v1").retrieve().toBodilessEntity();
        } catch (HttpClientErrorException.NotFound ignored) {
            // nothing to delete
        }
        new ChunkIndexInitializer(RestClient.builder(), search()).ensureIndex();
    }

    private static IndexCommand command(String id, String content) {
        float[] v = new float[1536];
        v[0] = 1f;                                  // a zero vector is invalid for cosine similarity
        Map<String, Object> src = new LinkedHashMap<>();
        src.put("doc_id", "spring-boot:test.adoc");
        src.put("product", "spring-boot");
        src.put("source_url", "https://example.invalid/test");
        src.put("source_commit", "abc");
        src.put("license", "Apache-2.0");
        src.put("title", "Test");
        src.put("heading_path", "Test > Section");
        src.put("chunk_index", 0);
        src.put("token_count", 5);
        src.put("content", content);
        src.put("embedding", v);
        return new IndexCommand(id, src);
    }

    private long count() {
        Map<String, Object> r = http().get().uri("/chunks/_count").retrieve().body(MAP);
        return ((Number) r.get("count")).longValue();
    }

    @Test
    void rerunDoesNotDuplicate() {
        List<IndexCommand> cmds = List.of(command("spring-boot:test.adoc#0", "alpha"),
                command("spring-boot:test.adoc#1", "beta"));

        indexer().index(cmds);
        indexer().index(cmds);

        assertThat(count()).isEqualTo(2);
    }

    @Test
    void unknownFieldIsRejectedAndNotRetried() {
        IndexCommand bad = command("spring-boot:test.adoc#9", "gamma");
        bad.source().put("not_in_mapping", "x");        // strict mapping must reject this

        IndexReport report = indexer().index(List.of(bad));

        assertThat(report.indexed).isZero();
        assertThat(report.failed).hasSize(1);
    }
}
```

Run them:

```bash
./mvnw -q test -Dtest='SectionSplitterTest,RetryTest,BatchEmbedderTest'
./mvnw -q verify -Dit.test=BulkIndexerIT        # needs Docker
```

If the integration test is not picked up by `verify`, run it with `./mvnw test -Dtest=BulkIndexerIT`, as you did for Chapter 5.

### Step 13 — Dry run first

```bash
export OPENAI_API_KEY=sk-...                    # never in git
./mvnw -q -DskipTests package
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=ingest --dry-run
```

Run from the repository root. Expected output **shape** (numbers depend on your corpus; these are illustrative):

```text
Documents: 10  Sections: 187  Chunks: 312  Unmatched headings: 4

# Chunk statistics
- Chunks: 312
- Tokens (min / median / max): 7 / 118 / 498
| Tokens | Chunks |
| 0000-0099 | 140 |
| 0100-0199 |  96 |
...
Estimated tokens: 96410  Estimated embedding cost: $0.0019
Dry run: nothing embedded, nothing indexed.
```

Check three things before spending anything:

1. **Unmatched headings** is small. If it is large for one product, open one file and compare headings with the parsed text.
2. **The top size bucket.** Write down how many chunks fall in the `0400+` buckets; this closes the open item from Chapter 7.
3. **Many chunks in `0000-0099`** can mean the section split is producing fragments (for example, Kafka HTML).

### Step 14 — Real run and the idempotency proof

```bash
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar --spring.profiles.active=ingest
```

Expected (illustrative):

```text
Batch 1/5 done (indexed so far: 64)
...
Indexed: 312  Failed: 0  Provider-reported prompt tokens: 101230 (estimate was 96410)
```

Then:

```bash
curl -s localhost:9200/chunks/_count | jq .count        # 312
java -jar target/rag-assistant-0.0.1-SNAPSHOT.jar --spring.profiles.active=ingest
curl -s localhost:9200/chunks/_count | jq .count        # still 312
```

Interrupt a run with Ctrl-C after two batches, run it again to the end, and confirm the count is still the same. Then look at one chunk (use an ID from your own corpus; `/` becomes `%2F` and `#` becomes `%23` in the URL):

```bash
curl -s "localhost:9200/chunks/_doc/spring-boot:actuator%2Fendpoints.adoc%230" \
  | jq '._id, ._source.heading_path, ._source.chunk_index, (._source.embedding | length)'
```

The last value must be `1536`. If your chunk-level `embedding` is missing from `_source`, check your mapping's `_source` settings from Chapter 5.

### Step 15 — Commit

```bash
git status                       # no data/raw or data/starter files must appear
git add src/ pom.xml
git commit -m "ch08: section splitter, batch embedding, bulk indexing with deterministic IDs"
git tag ch08
```

---

## 7. Production notes

**Nested retries multiply.** Three layers can retry the same embedding call: the OpenAI SDK (`spring.ai.openai.max-retries`), Spring AI (`spring.ai.retry.*`), and ours. Worst-case attempts are the product. We capped the first two in `application.yml`. **VERIFY** in your logs that a forced failure (for example a wrong API key in a test) fails in seconds, not minutes. A 401 is not retried by the 4xx rule in Spring AI's defaults, but our layer cannot tell a 401 apart from other runtime errors; improving that is an exercise.

**Same dimensions does not mean the same model.** `text-embedding-ada-002` and `text-embedding-3-small` both return 1536 floats. A wrong property key would silently use ada-002 (documented as the default). The per-batch model-name check exists for this. Chapter 5's startup check compares configuration against the index, but nothing compared configuration against what Spring AI actually uses, until now.

**Code fences are lost before they reach the chunker.** While wiring the chapters I found a gap between Chapters 6 and 7. Chapter 7's `Blocks` keeps a code block whole only if it sees a fence (` ``` ` or `----`). Chapter 6's parsers drop those delimiters, so code arrives as plain lines, and a **blank line inside code** splits it into separate blocks. I confirmed this with your real classes. A two-line change to `AsciiDocParser` fixes it for AsciiDoc: write ` ```\n ` when a listing block opens and again when it closes (inside the `openDelimiter` branches). I tested that change: code with a blank line then stays in one chunk with its fences. It does not fix Markdown (the commonmark text renderer drops fences) or HTML (Kafka's `<pre>` blocks, already an open item from Chapter 6). Decide before Chapter 10 whether to patch these parsers; measure with the golden set.

**HTML text is a single line.** `Element.text()` removes every line break, so the Kafka pages reach the chunker as one long paragraph. The splitter still finds headings (the fallback match), but the chunker then sees one huge block and falls back to sentence splitting. Expect weaker chunks for Kafka until the parser keeps block structure. This is the most likely reason for a pile of tiny or oversized Kafka chunks in your statistics.

**Memory and progress.** We embed and index one batch at a time. A crash loses at most one batch, and the log shows progress. At 100× the data this still holds; what changes is time and rate limits.

**Rate limits and cost.** A 429 is normal. For long runs add pacing and watch the provider dashboard. Always run `--dry-run` first. Chapter 24 adds a hard budget. The estimate uses `chars / 4`; the final log line compares it with the provider's real prompt-token count, so you learn how wrong the estimate is for your corpus.

**Partial indexes are visible.** Ingestion is idempotent, not atomic; users may see old and new chunks mixed while a run is in progress. Chapter 19 (new index version plus alias swap) removes this window.

**Stale chunks remain.** If a page shrinks, its tail chunk IDs stay in the index (see 3.6). Chapter 17 deletes them.

**Local-only data and hosted APIs.** The guard stops Elasticsearch-docs text from going into a non-local index. It cannot stop you sending that text to a hosted embedding provider; that is a separate decision (Chapter 3's licence note). If you want a fully local path, an Ollama embedding model has a different dimension and needs its own index version.

**Mapping changes are migrations.** The model, dimensions or analyzers changing means a new index (Chapter 19), never an in-place write.

**Failure modes to rehearse**

| Failure | What happens | What to do |
|---|---|---|
| API key revoked mid-run | Every batch fails; our layer retries a few times | Fail fast on auth errors (exercise) |
| Strict mapping rejects a field | Item-level 400, not retried | Fix `IndexDocuments`; the run exits non-zero |
| Process killed | Some batches indexed | Re-run; same IDs overwrite |
| Chunker settings change | Ordinals shift; some IDs now hold different text; tail IDs orphaned | New index version (Ch 19) or delete stale IDs (Ch 17) |
| Wrong model configured | Same dimensions, wrong vectors | Model-name check stops the run |
| Manifest not pinned | `ManifestReader` throws | Run `scripts/fetch-docs.sh` (Ch 6) |

---

## 8. Common mistakes

1. **Calling `chunker.chunk(sourceDocument)`.** Your chunker takes `(docId, sections)`. Use `SectionSplitter`.
2. **Trusting HTTP 200 from `_bulk`.** Check every item.
3. **Retrying the whole batch for one failed item.** Retry only items with a retryable status.
4. **Retrying 400s.** A mapping rejection fails identically forever.
5. **Stacking retries without limiting the lower layers.** See the production note.
6. **Inventing new chunk IDs.** `chunk.chunkId()` already is `docId#ordinal`.
7. **Sending a field that is not in the strict mapping.** The whole item is rejected.
8. **Using the `create` action.** Re-runs then fail with conflicts. Use `index`.
9. **Refreshing after every batch.** Once at the end.
10. **Checking dimensions but not the model name.** Two different models can share 1536 dimensions.
11. **Putting two public records in one Java file.** One public type per file.
12. **Running the jar from another directory.** `data/` is relative to the repository root.
13. **Committing `data/raw`, `data/starter` or anything derived from Elasticsearch docs.** Check `git status` before every commit.

---

## 9. Checkpoint

### Questions

1. Why can't `HeadingAwareChunker` take a `SourceDocument` directly, and what does `SectionSplitter` do to bridge the gap? Name one situation where it can mis-match a heading.
2. Why is checking only the vector length not enough to protect the index? Which check catches the rest?
3. Why do re-runs not create duplicates here, and what is the one thing re-runs do *not* clean up?
4. Three retry layers can act on one embedding call. Which three, and what do you set to keep the total bounded?
5. Why do we embed and index batch by batch instead of embedding everything first?

### Exercise

**Fail fast on auth errors.** Make `BatchEmbedder.isRetryable` return `false` when the failure is an authentication error (401/403), without depending on one exception class from one provider. Hint: walk the exception's cause chain looking for an HTTP status, or for the provider exception types you see in your own logs when you run with a deliberately wrong key. Write a unit test that throws such an exception from a mocked `EmbeddingModel` and asserts the model was called exactly once.

**Stretch:** apply the two-line `AsciiDocParser` fence change from the production notes, add a test with a code block containing a blank line, and show it stays in one chunk.

**Answer hints:** (1) Flat text plus flat headings versus sections; a title that also appears earlier in flat HTML text. (2) The model name returned by the API; same dimensions, different model. (3) Same `_id` is overwritten; stale tail chunks remain until Chapter 17. (4) The OpenAI SDK, Spring AI retry, our own; set `spring.ai.openai.max-retries` and `spring.ai.retry.max-attempts`. (5) Memory stays flat, progress is visible, a crash loses at most one batch.

---

## 10. Interview and portfolio angle

**How to explain this chapter (about 60 seconds):**

> "Ingestion is idempotent. Each chunk has a deterministic ID made from the document ID and its position, so re-running overwrites instead of duplicating. I embed in batches and index each batch straight away. The bulk call can return 200 with failures inside, so I check every item and only retry the ones that can succeed. I validate every batch against the index: vector length and the model name the provider actually used, because two models can share the same dimensions. A guard stops licence-restricted content from going into a non-local index. I print the chunk statistics and a cost estimate in a dry run, and the final log compares my estimate with the provider's real token count."

**Follow-ups to prepare for**

- *"What if it crashes halfway?"* Re-run it. Same IDs overwrite finished chunks; the only cost is repeated embedding calls.
- *"Why your own batching instead of Spring AI's?"* I wanted visible batch boundaries, per-batch retry and progress logging. Spring AI's batching strategy is fine and I could switch.
- *"What would you change at 100× the data?"* Chunk-level change detection so unchanged chunks are never re-embedded, an index-version swap instead of in-place writes, and an event-driven pipeline with a dead-letter topic.
- *"What did you find when connecting the pieces?"* The parsers dropped code fences and flattened HTML, which weakens chunking. I measured it and decided what to fix. That is a good "I verify my assumptions" story.

**README snippet**

```markdown
### Ingestion

Pipeline: pinned docs → parse (AsciiDoc/Markdown/HTML) → split into sections → heading-aware chunks → batch embed → bulk index.

- Idempotent: chunk IDs are `docId#ordinal`; re-running overwrites rather than duplicates.
- Safe: every batch is checked against the index (vector length, embedding model name); bulk responses are checked item by item; only transient failures are retried.
- Licence-aware: local-only sources are never indexed into a non-local Elasticsearch.
- Observable: `--dry-run` prints chunk statistics and a cost estimate; the real run reports provider token usage.

Known limits: stale tail chunks are not deleted yet (planned in the incremental-update work); code fences and HTML line breaks are only partly preserved by the parsers.
```

---

## 11. Summary

- The Chapter 6 → 7 handoff needed an adapter: `SectionSplitter` turns flat text plus headings into the sections your chunker takes.
- Chunk IDs from Chapter 7 (`docId#ordinal`) are the Elasticsearch `_id`, so the ingestion command is idempotent. Stale tail chunks wait for Chapter 17.
- We embed and index one batch at a time, and check vector length and the returned model name before anything is written.
- `_bulk` returns 200 with item failures, so each item is checked; retries are limited to transient errors, with the lower retry layers capped.
- A dry run prints chunk statistics and a cost estimate; a guard keeps local-only sources out of non-local indexes.

**Next chapter (Chapter 9: Retrieval and the `/ask` API).** You embed a question with the same model name from `app.search`, run a kNN search against the `chunks` alias (including the query-time `num_candidates` setting from Chapter 5), give the top chunks to a Spring AI `ChatClient`, and return an answer with its sources. Tag `v0.1` and make the repo public.

---

## 12. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 8 — Embedding and indexing
- Done: SectionSplitter (SourceDocument → sections) bridges Ch 6 and Ch 7; StarterCorpus wraps ManifestReader/DocumentLoader; ingest profile command (--dry-run) embeds 64-chunk batches via Spring AI and bulk-indexes with RestClient using chunk.chunkId() as _id; per-batch checks for vector length and model name; per-item bulk retries; LocalOnlyGuard; cost estimate vs provider tokens; tests (splitter, retry, embedder, idempotent rerun, strict-mapping rejection); tag ch08.
- Decided: embed-then-index per batch (flat memory); RestClient not a typed ES client; model name comes from app.search via spring.ai.openai.embedding.model; lower retry layers capped at 3; stale tail chunks left to Ch 17.
- Next / open: verify spring.ai.openai.embedding.model key against the pinned 2.0.x page; Ch 6 parsers drop code fences (AsciiDoc two-line fix tested, Markdown/HTML not) and HTML text is one line; record chunks in the 0400+ buckets from the dry run; Ch 9 must embed queries with the same model name.
```
