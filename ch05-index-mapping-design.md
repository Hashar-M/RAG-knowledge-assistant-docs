# Chapter 5: Index Mapping Design

**Chapter number:** 5 of 29 (Phase 1: Naive RAG)
**Estimated time:** 4 hours, split into two sessions
- **Session A (about 2 hours):** concepts, then create the index from app startup code
- **Session B (about 2 hours):** tests, failure drills, production notes, checkpoint

**Prerequisites:**
- Chapters 1 to 4 done, and the repo is at tag `ch04`
- Elasticsearch running through your Chapter 4 `docker-compose.yml`, reachable at `http://localhost:9200`
- Docker running (for the Testcontainers tests)

**Versions assumed:**
- Java 21
- Spring Boot 4.1.0 (Spring Framework 7, so `RestClient` is available)
- Elasticsearch 9.x. Use the exact patch number recorded in `docs/versions.md`.
- Embedding model `text-embedding-3-small`, which produces **1536** dimensions (decided in Chapter 2)

> **Verify before you commit:** The mapping parameter names and the Spring/Testcontainers calls below are my best current knowledge. I did not re-check them against live docs for this write-up. Before you rely on them, check the Elasticsearch `dense_vector` and `mapping` pages for your patch version, and check the Testcontainers Elasticsearch README for its current security defaults. Section 6, Step 8 lists what to check.

---

## 2. Goal

After this chapter you can:
- Explain what a mapping is and why it is a schema contract for search
- Choose between `text` and `keyword` for any field, and say why
- Define a `dense_vector` field for embeddings with the right dimensions and similarity
- Create a **versioned index behind an alias** from application startup code, safely even when several instances start at once
- Detect a mismatch between your config and the index before it corrupts results
- Say which mapping changes are safe in place and which need a new index

---

## 3. The simple idea

Think of a mapping as a **form with labelled boxes**, filled in before anyone starts writing:
- The `product` box accepts one exact label, such as `Spring Boot`, and is never split into words.
- The `content` box is read and sliced into words so the search engine can find them.
- The `embedding` box accepts exactly 1536 numbers, no more and no fewer.

The **alias** is a sticky label on the filing cabinet. The app always asks for the cabinet called `chunks`. When you need a new cabinet (`chunks_v2`), you move the label, and the app never changes.

---

## 4. Concepts, step by step

### 4.1 Index, document, field, mapping

Elasticsearch stores **documents** (JSON objects) inside an **index** (a named collection, roughly like a table). Each key in the JSON is a **field**. The **mapping** is the schema: it says what type each field is and how it is searched.

Without a mapping, Elasticsearch guesses types from the first document it sees. That guess is the first trap, covered in 4.5.

### 4.2 Analysis: how text becomes searchable

When you store `"content": "Spring Boot auto-configuration"` in a `text` field, Elasticsearch runs an **analyzer**. It splits the text into tokens, lowercases them, and can stem them (so "running" becomes "run"). The result goes into an **inverted index**: a lookup table from each word to the documents that contain it.

Analogy: the index at the back of a book. You look up "auto-configuration" and get page numbers. That lookup is what powers BM25 keyword search (Chapter 11).

### 4.3 `keyword`: exact values

A `keyword` field stores the whole value as one token, with no splitting and no lowercasing. Use it for IDs, filters and labels:

- `product: "Spring Boot"` is one value. A filter `product = "Spring Boot"` matches it exactly.
- If `product` were a `text` field, "Spring Boot" would become two tokens, `spring` and `boot`. An exact filter would fail or match the wrong things.

Rule of thumb: **if you filter or sort on it, make it `keyword`. If you search inside it for words, make it `text`.** Some fields need both, which is what multi-fields are for (4.4).

### 4.4 Multi-fields: one value, two ways to search

One source field can be indexed two ways. Our `content` field is analyzed with `english`, which stems words, so "configuring" and "configuration" match. That helps prose. But stemming can damage code identifiers, so we add a second view, `content.standard`, that keeps tokens closer to the original text. Chapter 11 decides which one BM25 should use, using the golden set.

### 4.5 Dynamic mapping, the silent trap

If a field is not in the mapping, Elasticsearch adds it automatically (`dynamic: true`). Two problems follow:

1. **Typos become permanent fields.** A document with `"sourceUrl"` instead of `"source_url"` silently creates a second field. Your filters then find nothing.
2. **Vectors become plain numbers.** A JSON array of 1536 floats with no mapping is stored as a numeric array, not as a `dense_vector`. You get no vector search at all, and no error.

We set `"dynamic": "strict"`, so unknown fields are **rejected** at index time. A typo fails loudly on your laptop instead of quietly in production.

### 4.6 `dense_vector`: the embedding field

An embedding (Chapter 2) is a list of floats, for example 1536 of them. A `dense_vector` field stores it and builds an **HNSW graph** on it (Chapter 3) so nearest-neighbour search is fast.

The key settings:

| Setting | Meaning | Our value | Can change later? |
|---|---|---|---|
| `dims` | Exact length of every vector | 1536 | **No**. Needs a new index. |
| `similarity` | How closeness is measured | `cosine` | **No** |
| `index` | Build the HNSW graph (needed for kNN) | `true` | **No** |
| `index_options.m` | Graph connections per node (more = better recall, more memory) | 16 | **No** |
| `index_options.ef_construction` | Build-time search width (more = better graph, slower indexing) | 100 | **No** |

About the query-time setting `num_candidates`, which was an open item from Chapter 3: it is a **query** parameter, set in the kNN search in Chapter 9. It is not a mapping setting.

Why `cosine`? It compares direction, not length, which suits text embeddings. Some providers return normalized vectors, where `dot_product` gives the same ranking more cheaply. Cosine is the safe default until you measure otherwise.

Note: newer Elasticsearch versions may default `dense_vector` indexes to a quantized HNSW type. Because we set `index_options` explicitly, our choice is fixed in the mapping. Check the default for your patch version, since it affects memory use (section 7).

### 4.7 Aliases and versioned indexes

The app never talks to `chunks_v1` directly. It talks to the alias `chunks`, which points at `chunks_v1` today. When the embedding model or mapping changes (Chapter 19), you:

1. Build `chunks_v2` in the background
2. Switch the alias in one atomic request
3. Keep `chunks_v1` for rollback

Zero downtime, and the app code does not change. The alias name must **not** equal any index name, or the alias step fails.

### 4.8 What mapping changes are safe?

| Change | In place? | How |
|---|---|---|
| Add a new field (for example `version`, `doc_type` in Ch 12) | Yes | `PUT /chunks/_mapping` |
| Change the type of an existing field | No | New index + reindex |
| Change the analyzer of an existing text field | No | New index + reindex |
| Change `dims` or `similarity` | No | New index + reindex |
| Change `number_of_shards` | No | New index + reindex |
| Turn `dynamic` strict on or off | Yes | `PUT /chunks/_mapping` |

Rule: **adding is cheap, changing is a migration.** Design the mapping as if you will not get to change it.

---

## 5. Mermaid diagrams

### 5.1 Startup flow: create the index once, safely

```mermaid
sequenceDiagram
  participant App as Assistant (startup)
  participant ES as Elasticsearch

  App->>ES: HEAD /_alias/chunks
  alt alias exists
    ES-->>App: 200
    App->>ES: GET /chunks/_mapping
    App->>App: compare dims and model with config
  else alias missing
    ES-->>App: 404
    App->>ES: PUT /chunks_v1 (mapping)
    Note over App,ES: 400 resource_already_exists means another pod won the race, which is fine
    App->>ES: POST /_aliases (add chunks to chunks_v1)
  end
```

### 5.2 One chunk, four different index structures

```mermaid
flowchart LR
  D["One chunk document"] --> C["content (english analyzer)"]
  D --> CS["content.standard (standard analyzer)"]
  D --> P["product, doc_id, source_url (keyword)"]
  D --> E["embedding (dense_vector)"]
  C --> INV["Inverted index<br/>word lookup for BM25"]
  CS --> INV2["Inverted index<br/>closer to original tokens"]
  P --> EXACT["Exact-value lookup<br/>for filters"]
  E --> HNSW["HNSW graph<br/>for vector kNN"]
```

---

## 6. Hands-on

### Step 1: Check the environment

```bash
docker compose ps
curl -s http://localhost:9200 | head -n 5
```

Expected: the Elasticsearch container is `running` (healthy), and the response contains `"version"` with your pinned 9.x number. Chapter 4 turned security off for development only. If your cluster requires credentials, use the Chapter 4 setup, not new settings.

### Step 2: Add the configuration

`src/main/resources/application.yml`:

```yaml
app:
  search:
    base-url: http://localhost:9200
    alias: chunks
    mapping-version: 1
    embedding-dims: 1536
    embedding-model: text-embedding-3-small
```

### Step 3: Write the mapping as a resource file

`src/main/resources/es/chunks-mapping.json`

The `__DIMS__`, `__MODEL__` and `__MAPPING_VERSION__` placeholders are replaced at startup, so the config stays the single source of truth.

```json
{
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0
  },
  "mappings": {
    "dynamic": "strict",
    "_meta": {
      "mapping_version": __MAPPING_VERSION__,
      "embedding_model": "__MODEL__",
      "embedding_dims": __DIMS__
    },
    "properties": {
      "doc_id":        { "type": "keyword" },
      "product":       { "type": "keyword" },
      "source_url":    { "type": "keyword" },
      "source_commit": { "type": "keyword" },
      "license":       { "type": "keyword" },
      "title":         { "type": "text", "analyzer": "english" },
      "heading_path":  { "type": "text", "analyzer": "english" },
      "chunk_index":   { "type": "integer" },
      "token_count":   { "type": "integer" },
      "content": {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "standard": { "type": "text", "analyzer": "standard" }
        }
      },
      "embedding": {
        "type": "dense_vector",
        "dims": __DIMS__,
        "index": true,
        "similarity": "cosine",
        "index_options": { "type": "hnsw", "m": 16, "ef_construction": 100 }
      }
    }
  }
}
```

Notes on the choices:
- `number_of_replicas: 0` is right for one local node. A replica on a single node leaves the cluster **yellow**, which is normal and harmless here. Chapter 25 covers replicas in Kubernetes.
- `_meta` stores the model and dimensions **inside** the index, so the index describes itself. Chapter 3's decision was to store the model name and dimensions with the index.
- `embedding` has no `source` exclusion yet. Storage trade-offs are in section 7.

### Step 4: Typed configuration

`src/main/java/com/example/rag/search/SearchProperties.java`

Replace `com.example.rag` with your own package name.

```java
package com.example.rag.search;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.search")
public record SearchProperties(
        String baseUrl,
        String alias,
        int mappingVersion,
        int embeddingDims,
        String embeddingModel) {
}
```

Enable it on your main class with `@ConfigurationPropertiesScan`, or with `@EnableConfigurationProperties(SearchProperties.class)`.

### Step 5: The index initializer

`src/main/java/com/example/rag/search/ChunkIndexInitializer.java`

```java
package com.example.rag.search;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Map;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.core.io.ClassPathResource;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;

@Component
public class ChunkIndexInitializer implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(ChunkIndexInitializer.class);
    private static final ParameterizedTypeReference<Map<String, Object>> MAP_TYPE =
            new ParameterizedTypeReference<>() {};

    private final RestClient es;
    private final SearchProperties props;

    public ChunkIndexInitializer(RestClient.Builder builder, SearchProperties props) {
        this.es = builder.baseUrl(props.baseUrl()).build();
        this.props = props;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        ensureIndex();
    }

    /** Idempotent: safe to call on every startup, from any number of instances. */
    public void ensureIndex() throws IOException {
        if (aliasExists()) {
            verifyMapping();
            log.info("Alias {} exists; mapping matches config ({} dims, {})",
                    props.alias(), props.embeddingDims(), props.embeddingModel());
            return;
        }
        String indexName = indexName();
        createIndexIfMissing(indexName);
        addAlias(indexName);
        log.info("Alias {} now points to {}", props.alias(), indexName);
    }

    String indexName() {
        return props.alias() + "_v" + props.mappingVersion();
    }

    private boolean aliasExists() {
        try {
            es.head().uri("/_alias/{name}", props.alias()).retrieve().toBodilessEntity();
            return true;
        } catch (HttpClientErrorException.NotFound e) {
            return false;
        }
    }

    private void createIndexIfMissing(String indexName) throws IOException {
        String body = loadMapping();
        try {
            es.put()
              .uri("/{index}", indexName)
              .contentType(MediaType.APPLICATION_JSON)
              .body(body)
              .retrieve()
              .toBodilessEntity();
            log.info("Created index {}", indexName);
        } catch (HttpClientErrorException.BadRequest e) {
            // Another instance created it first. That is fine.
            if (e.getResponseBodyAsString().contains("resource_already_exists_exception")) {
                log.info("Index {} already exists (created by another instance)", indexName);
            } else {
                throw e;
            }
        }
    }

    private void addAlias(String indexName) {
        // One request, one atomic action. Chapter 19 uses remove + add the same way.
        String body = """
                {"actions":[{"add":{"index":"%s","alias":"%s"}}]}
                """.formatted(indexName, props.alias());
        es.post()
          .uri("/_aliases")
          .contentType(MediaType.APPLICATION_JSON)
          .body(body)
          .retrieve()
          .toBodilessEntity();
    }

    @SuppressWarnings("unchecked")
    private void verifyMapping() {
        Map<String, Object> response = es.get()
                .uri("/{alias}/_mapping", props.alias())
                .retrieve()
                .body(MAP_TYPE);

        for (Object indexBody : response.values()) {
            Map<String, Object> mappings =
                    (Map<String, Object>) ((Map<String, Object>) indexBody).get("mappings");
            Map<String, Object> meta = (Map<String, Object>) mappings.get("_meta");

            int actualDims = ((Number) meta.get("embedding_dims")).intValue();
            String actualModel = (String) meta.get("embedding_model");

            if (actualDims != props.embeddingDims() || !props.embeddingModel().equals(actualModel)) {
                throw new IllegalStateException(
                        "Index behind alias '" + props.alias() + "' was built for model "
                        + actualModel + " with " + actualDims + " dims, but config says "
                        + props.embeddingModel() + " with " + props.embeddingDims() + " dims. "
                        + "Create a new index version and re-index (see Chapter 19).");
            }
        }
    }

    private String loadMapping() throws IOException {
        String template = new ClassPathResource("es/chunks-mapping.json")
                .getContentAsString(StandardCharsets.UTF_8);
        return template
                .replace("__DIMS__", String.valueOf(props.embeddingDims()))
                .replace("__MODEL__", props.embeddingModel())
                .replace("__MAPPING_VERSION__", String.valueOf(props.mappingVersion()));
    }
}
```

Why these choices:
- **`HEAD /_alias/chunks` for the check.** Elasticsearch answers 200 or 404 with no body, so we only need the status code.
- **The "already exists" case is handled, not ignored.** Two pods can start at the same moment. The loser gets a 400 with `resource_already_exists_exception`, and we treat that as success. Any other 400 is a real error and is rethrown.
- **The mapping check fails fast.** If the config changes and the index does not, the app refuses to start, rather than returning wrong results.
- **`RestClient` instead of a typed Elasticsearch client.** The JSON you see is exactly what Elasticsearch receives, which makes the mapping easy to review and debug. The typed Java client is a valid alternative.

### Step 6: Run it and check the result

```bash
./mvnw spring-boot:run
```

Expected log lines on the first start:

```
INFO  ChunkIndexInitializer : Created index chunks_v1
INFO  ChunkIndexInitializer : Alias chunks now points to chunks_v1
```

Expected on the second start (no restart of Elasticsearch needed):

```
INFO  ChunkIndexInitializer : Alias chunks exists; mapping matches config (1536 dims, text-embedding-3-small)
```

Now confirm with curl (output trimmed):

```bash
curl -s "localhost:9200/_alias/chunks?pretty"
```
```json
{ "chunks_v1" : { "aliases" : { "chunks" : { } } } }
```

```bash
curl -s "localhost:9200/chunks/_mapping?pretty" | head -n 20
```

You should see `"dynamic" : "strict"`, your `_meta` block, and `"embedding"` with `"type" : "dense_vector"`.

Prove that strict mapping rejects typos:

```bash
curl -s -X POST "localhost:9200/chunks/_doc" \
  -H 'Content-Type: application/json' \
  -d '{"doc_id":"d1","sourceUrl":"https://example.com"}'
```

Expected: an error response mentioning `strict_dynamic_mapping_exception`, and no document stored. Without `strict`, this would have quietly created a second field.

### Step 7: Break it on purpose (failure drill)

1. Stop the app. In `application.yml`, change `embedding-dims` to `768`.
2. Start the app again.
3. Expected: startup fails with the message from `verifyMapping()`, saying the index was built for 1536 dims and the config says 768.
4. Put `1536` back and restart. It starts cleanly.

This drill is the point of the startup check. Without it, you would find the problem later as an error in the middle of ingestion, or worse, as silent wrong results.

### Step 8: Tests with Testcontainers

`src/test/java/com/example/rag/search/ChunkIndexInitializerTest.java`

```java
package com.example.rag.search;

import static java.util.stream.Collectors.joining;
import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatExceptionOfType;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.util.Map;
import java.util.stream.IntStream;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.core.ParameterizedTypeReference;
import org.springframework.http.MediaType;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClient;
import org.testcontainers.elasticsearch.ElasticsearchContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

@Testcontainers
class ChunkIndexInitializerTest {

    // Use the same pinned 9.x tag as docker-compose.yml (see docs/versions.md).
    // Testcontainers changed its security defaults across versions. If the container
    // expects HTTPS or a password, check the module README for the current setting to
    // disable security for tests. Do not copy an old snippet blindly.
    @Container
    static ElasticsearchContainer es =
            new ElasticsearchContainer("docker.elastic.co/elasticsearch/elasticsearch:9.0.0")
                    .withEnv("xpack.security.enabled", "false");

    private static final ParameterizedTypeReference<Map<String, Object>> MAP =
            new ParameterizedTypeReference<>() {};

    private SearchProperties props(int dims) {
        return new SearchProperties("http://" + es.getHttpHostAddress(),
                "chunks", 1, dims, "text-embedding-3-small");
    }

    private RestClient http() {
        return RestClient.builder().baseUrl("http://" + es.getHttpHostAddress()).build();
    }

    @BeforeEach
    void resetIndex() {
        try {
            http().delete().uri("/chunks_v1").retrieve().toBodilessEntity();
        } catch (HttpClientErrorException.NotFound ignored) {
            // Nothing to delete. Deleting the index also removes the alias.
        }
    }

    @Test
    void createsVersionedIndexBehindAlias() throws Exception {
        new ChunkIndexInitializer(RestClient.builder(), props(1536)).ensureIndex();

        Map<String, Object> aliases = http().get().uri("/_alias/chunks")
                .retrieve().body(MAP);
        assertThat(aliases).containsKey("chunks_v1");
    }

    @Test
    void secondRunIsNoOp() throws Exception {
        ChunkIndexInitializer init = new ChunkIndexInitializer(RestClient.builder(), props(1536));
        init.ensureIndex();
        init.ensureIndex(); // must not throw

        Map<String, Object> aliases = http().get().uri("/_alias/chunks")
                .retrieve().body(MAP);
        assertThat(aliases).hasSize(1);
    }

    @Test
    void failsFastWhenDimsDoNotMatchExistingIndex() throws Exception {
        new ChunkIndexInitializer(RestClient.builder(), props(1536)).ensureIndex();

        assertThatThrownBy(() ->
                new ChunkIndexInitializer(RestClient.builder(), props(768)).ensureIndex())
                .isInstanceOf(IllegalStateException.class)
                .hasMessageContaining("1536 dims");
    }

    @Test
    void keywordFieldMatchesExactProductName() throws Exception {
        new ChunkIndexInitializer(RestClient.builder(), props(1536)).ensureIndex();

        index("{\"doc_id\":\"d1\",\"product\":\"Spring Boot\",\"content\":\"hello\","
                + "\"embedding\":" + vector(1536) + "}");

        String query = "{\"query\":{\"term\":{\"product\":\"Spring Boot\"}}}";
        Map<String, Object> resp = http().post().uri("/chunks/_search")
                .contentType(MediaType.APPLICATION_JSON).body(query)
                .retrieve().body(MAP);

        @SuppressWarnings("unchecked")
        Map<String, Object> total = (Map<String, Object>)
                ((Map<String, Object>) resp.get("hits")).get("total");
        assertThat(total.get("value")).isEqualTo(1);
    }

    @Test
    void rejectsWrongVectorLength() throws Exception {
        new ChunkIndexInitializer(RestClient.builder(), props(1536)).ensureIndex();

        assertThatExceptionOfType(HttpClientErrorException.BadRequest.class).isThrownBy(() ->
                index("{\"doc_id\":\"d2\",\"product\":\"Kafka\",\"content\":\"x\","
                        + "\"embedding\":" + vector(768) + "}"));
    }

    private void index(String json) {
        http().post().uri("/chunks/_doc?refresh=true")
              .contentType(MediaType.APPLICATION_JSON).body(json)
              .retrieve().toBodilessEntity();
    }

    /** A non-zero vector of the given length. Zero vectors are rejected by cosine similarity. */
    private static String vector(int dims) {
        return IntStream.range(0, dims)
                .mapToObj(i -> i == 0 ? "1.0" : "0.0")
                .collect(joining(",", "[", "]"));
    }
}
```

Run the tests:

```bash
./mvnw test -Dtest=ChunkIndexInitializerTest
```

Expected: 5 tests, all passing. If `keywordFieldMatchesExactProductName` fails with 0 hits, check that `?refresh=true` is in the index call. Without refresh, a new document may not be searchable yet.

---

## 7. Production notes

**Mapping changes are migrations.** Adding a field is a one-line `PUT _mapping`. Changing a field's type, analyzer, `dims`, or `similarity` means building a new index and re-indexing everything. Chapter 19 turns this into a Spring Batch job. Design the mapping as if you will not change it.

**A new embedding model is a new index.** Vectors from different models live in different spaces. Even if dimensions match by accident, similarity scores become meaningless. That is why `_meta` stores the model name and `verifyMapping()` checks it, not just the dimensions.

**Memory is the cost of vectors.** Rough arithmetic for our 1536-dimension vectors with 4-byte floats:
- One vector: 1536 × 4 bytes ≈ 6 KB
- 50,000 chunks: about 300 MB of raw vectors, before HNSW graph overhead
- Our corpus is 40 to 5,000 files, so this is comfortable locally. At scale, options include quantized HNSW in `index_options` (check the current type names in the docs first) or excluding `embedding` from `_source` to save storage, at the cost of not being able to return or re-embed from stored vectors.

**Shards: keep it boring.** One primary shard is right for this size. Many small shards slow search. Shard count is fixed per index, so it is another reason to plan for a new index version.

**Single-node clusters show yellow.** Replicas cannot be placed on the same node, so health is yellow. That is expected in development. Do not chase it.

**Strict mapping is a contract with your ingestion code.** When Chapter 6 adds fields like `heading_path`, the ingestion code must match the mapping exactly, or indexing fails. That is the point: failures appear at the door, not inside the search results.

**Security is off here on purpose.** The mapping work does not depend on it, but Chapter 22 (per-user permissions) and Chapter 25 (Kubernetes) must turn it on. Do not copy this dev setup into a deployed environment.

---

## 8. Common mistakes

1. **Letting dynamic mapping decide.** Vectors end up as plain number arrays, and typos create silent new fields. Set `dynamic: strict` and map everything you use.
2. **Filtering on a `text` field.** `product` as `text` splits "Spring Boot" into two tokens, so an exact filter matches nothing. Use `keyword` for IDs, filters and labels.
3. **Querying the physical index name** (`chunks_v1`) from application code. Always query the alias, or the Chapter 19 swap breaks the app.
4. **Changing the embedding model without changing the index.** Results look plausible and are quietly wrong. The startup check exists to catch this.
5. **Using stemming on everything.** The `english` analyzer can turn code identifiers into fragments. Keep a `standard` view of content for exact tokens (section 4.4).
6. **Ignoring the race at startup.** Two pods starting together can both try to create the index. Handle the "already exists" response as success.
7. **Treating `dims` as a tuning knob.** It is fixed by the embedding model. Pick the model first (Chapter 2), then set the number.

---

## 9. Checkpoint

**Questions (answer in your own words):**
1. Why must `product` be a `keyword` field and not `text`? Give a concrete example of what would go wrong.
2. What does the alias `chunks` buy you that querying `chunks_v1` directly does not?
3. What happens in the app if you change `embedding-dims` in config but not in the index? Where is this caught, and why is that the right place?
4. Name two mapping changes that can be done in place and two that need a new index. Explain the rule that separates them.
5. Why does `dynamic: strict` matter more for a RAG system than for a typical CRUD app?

**Exercise:**
Add two new keyword fields, `version` and `doc_type`, which Chapter 12 needs, **without** re-creating the index.
1. Add them to `chunks-mapping.json`.
2. Write the `PUT /chunks/_mapping` request you would use against the running index. Show the curl command.
3. Then try to change `content` from `english` to `standard` using the same method. Record the error Elasticsearch returns.
4. Write one paragraph explaining why step 3 fails and what you would do instead (hint: Chapter 19).

**Done when:** the 5 tests pass, the failure drill in Step 7 behaves as described, and your answers to the exercise are written in `docs/index-design.md`.

---

## 10. Interview and portfolio angle

**How to explain it in an interview (about 60 seconds):**
"Elasticsearch does not guess types for a search index. I defined a mapping up front: keywords for filters, analyzed text for BM25 search, and a fixed-size `dense_vector` for embeddings. Strict mapping rejects unknown fields. The app queries an alias, and the index name carries a version. The embedding model and dimensions are stored in the index, and startup refuses to run if config and index disagree. A change to the schema means building a new index version and switching the alias, so there is no downtime."

**Question you might get: "Why not put the vectors in PostgreSQL with pgvector?"**
Chapter 3's ADR covers the full comparison. The short answer: we need vectors, keyword search and filters combined in one query, and Elasticsearch is built for that. Name the trade-off honestly: one more system to run, and its licence tiers matter for some features (Chapter 11).

**Question you might get: "How do you change the embedding model in production?"**
Build `chunks_v2` with the new mapping in the background, re-index, check the golden set (Chapter 10), then move the alias in one atomic request. Keep `chunks_v1` for rollback until you are confident.

**README snippet (paste into the README under "Design"):**

> **Index design.** Documents are stored in a versioned Elasticsearch index (`chunks_v1`) behind an alias (`chunks`). The mapping is strict and explicit: `keyword` fields for filters (`product`, `doc_id`, `source_url`), `text` fields with analyzers for BM25 keyword search, and a 1536-dimension `dense_vector` with cosine similarity and HNSW indexing for semantic search. The index records its embedding model and dimensions in `_meta`, and the application refuses to start if they do not match its configuration. Schema changes that touch types or analyzers are handled by building a new index version and switching the alias.

---

## 11. Summary and next chapter

- A **mapping** is the schema contract for search: it decides how each field is stored and searched, and it is set before data arrives.
- Use **`keyword`** for exact values (filters, IDs) and **`text`** for words you search inside. Multi-fields give one value two views.
- `dense_vector` stores embeddings with a fixed **dims**, a **similarity**, and HNSW settings. Dims and similarity cannot change in place.
- **Strict dynamic mapping** and a **startup check** turn silent schema drift into loud, early failures.
- The **alias** plus **versioned index** lets you migrate without downtime, which Chapter 19 builds on.

**Next chapter (Chapter 6, Document acquisition and parsing):** You will write `fetch-docs.sh` and `manifest.yaml` to download the starter docs at pinned commits, then build a loader that turns raw AsciiDoc, Markdown and HTML into a clean `SourceDocument` with `product`, `source_url`, `source_commit` and `license` attached. The `SourceDocument` must match the mapping you built today.

---

## 12. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 5 — Index mapping design
- Done: strict chunks-mapping.json (keyword product/doc_id/source_url/source_commit/license, english content with content.standard multi-field, dense_vector 1536 cosine HNSW m16/ef100); ChunkIndexInitializer creates chunks_v1 behind alias "chunks" idempotently, verifies _meta dims and model at startup; 5 Testcontainers tests; tag ch05.
- Decided: dynamic strict; product as keyword (text breaks exact filters); index stores embedding model and dims in _meta; 1 shard, 0 replicas for dev; num_candidates is a query-time setting (Ch 9), not mapping.
- Next / open: Ch 6 acquisition and SourceDocument must match this mapping; verify dense_vector index_options and quantization defaults against ES 9.x patch docs before Ch 8; ES licence tier for RRF still open before Ch 11.
```
