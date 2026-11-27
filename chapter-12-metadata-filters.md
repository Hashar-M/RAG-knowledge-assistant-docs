# Chapter 12 — Metadata Filters

**Phase 2 — Quality · Chapter 12 of 29 · Estimated time: 4 hours (Session A about 2h, Session B about 2h) · Gaps: SD**

**Prerequisites:** Chapters 5 (index mapping), 6 (parsing, `manifest.yaml`), 7 (chunking), 8 (embedding and indexing), 9 (`/ask`), 10 (golden set and evaluation runner), 11 (hybrid search).

---

## 0. Versions and assumptions (read first)

| Item | Assumed | Source / how to confirm |
|---|---|---|
| Java | 21 | Ch 4 `docs/versions.md` |
| Spring Boot | 4.1.0 | Ch 1 and Ch 4 notes in `curriculum.md` |
| Spring AI | 2.0.0 (the 2.0.x javadoc is current; the filter API below is the same across 2.0.x) | Ch 1 note; I confirmed `SearchRequest.Builder.filterExpression(...)` exists in the 2.0.x javadoc |
| Elasticsearch | 9.x, exact patch pinned in your `.env` | Ch 4 `docs/versions.md` |
| Elasticsearch Java client | same major as the server (9.x) | `pom.xml` |
| Testcontainers | whatever Ch 5 used | reuse your Ch 5 test base class |

**What I confirmed against current Elasticsearch docs while writing this chapter:**

- The top-level `knn` search option accepts a `filter`. It is a **pre-filter**: it is applied *during* the approximate kNN search so that `k` matching documents come back, instead of being applied afterwards.
- `bool.filter` clauses do not contribute to the BM25 score.
- Retrievers (`standard`, `knn`, `rrf`) all accept a `filter`. The `rrf` retriever also accepts a top-level `filter` that applies to all its child retrievers. I use the per-child form below because it is explicit and also works if you use the client-side fusion fallback from Ch 11.
- Filters from index **aliases** are applied as kNN pre-filters too (useful to know for Ch 22).
- RRF retriever weights only exist since Elasticsearch 9.2. This chapter does not use weights.

**Licence tier:** pre-filtered kNN and `bool.filter` are core search features. Whether the `rrf` retriever needs a paid or trial licence was settled in Ch 11, and I am not re-verifying it here. The integration tests below skip the RRF test automatically if your cluster answers HTTP 403 for RRF.

**Honest assumption about your code:** `curriculum.md` has progress notes up to Ch 7, and you attached no Ch 8–11 files. I wrote this chapter against the *curriculum's specification* for Ch 8–11: an idempotent ingestion command, a `/ask` endpoint with Spring AI `ChatClient`, a golden-set evaluation runner, and hybrid retrieval. Where your class names differ, each patch below says **Adapt:** and tells you what to change. The new classes are self-contained, so they compile whatever your Ch 8–11 internals look like. If you want an exact fit, attach your Ch 9 and Ch 11 chapter files next time.

**Why the JSON-building code uses `jakarta.json` and not Jackson:** Spring Boot 4 moved to Jackson 3 (new `tools.jackson` packages), while the Elasticsearch Java client brings its own JSON layer. To avoid a version clash, the query builder uses Jakarta JSON-P (`jakarta.json.Json`), which the Elasticsearch Java client already depends on. If your IDE does not find `jakarta.json`, add `jakarta.json:jakarta.json-api` and `org.eclipse.parsson:parsson` to your `pom.xml`.

**Compile check:** I could not compile this code in this session. The Elasticsearch Java client is the part most likely to need a tiny signature fix. Step 11 of the hands-on is "compile and run the tests", so you find out in minutes.

---

## 1. Goal

After this chapter you can:

1. Explain what metadata filtering is and why **pre-filtering** inside kNN is different from **post-filtering** results.
2. Add `version` and `doc_type` to every chunk, derived from `manifest.yaml`, with a safe additive mapping change and a backfill.
3. Let `/ask` accept `filters` (`product`, `version`, `docType`) that are applied inside **both** the vector leg and the BM25 leg of hybrid search.
4. Reject bad filter values with a clear `400` instead of silently returning nothing, and list valid values at `GET /facets`.
5. Prove with tests that there is **no cross-product leakage**.
6. Extend the golden set with filtered questions and report an honest before/after number.

---

## 2. The simple idea

A library has 200,000 books. Every book has labels on its spine: *subject*, *edition*, *kind* (textbook, manual, novel).

Without filters, the librarian runs to the shelf that "feels closest" and grabs 10 books. If you wanted only Kafka manuals and the closest 10 are Spring Boot books, you leave with nothing.

With filters, you say "only the Kafka manuals, edition 4.0" first. The librarian searches only that shelf and still hands you 10 books.

---

## 3. Concepts, step by step

### 3.1 Metadata

**Metadata** is data *about* a chunk, not the chunk text itself: which product it came from, which version of the docs, what kind of page it is. You already store `product`, `doc_id`, `source_url`, `source_commit` and `license` (Ch 5). This chapter adds `version` and `doc_type`.

### 3.2 Field design: why `keyword`, and why strings

Elasticsearch has two main string field types. A `text` field is cut into words and lower-cased so BM25 can match "probes" to "probe". A `keyword` field is stored as one exact value. For filtering you want exact values, so `product`, `version` and `doc_type` are all `keyword` (you already decided this for `product` in Ch 5).

| Field | Example values | Where the value comes from |
|---|---|---|
| `product` | `kafka`, `kubernetes`, `spring-boot` | manifest key |
| `version` | `4.0`, `2.0`, `v1.34` | manifest `version` (a **string**) |
| `doc_type` | `tutorial`, `how-to`, `concept`, `reference`, `unclassified` | manifest path rules (a **closed vocabulary**) |

Two rules that prevent real bugs:

- **Versions are strings, never numbers.** `"10.0"` sorts before `"9.0"` as text, and `4.10` is not `4.1` as a number. You only ever test versions for *equality* here.
- **Closed vocabularies.** `doc_type` has exactly five allowed values (a Java enum). A free-text field would soon contain `howto`, `how-to` and `How To`, and each would be a different filter value.

### 3.3 Where the values come from: deterministic rules, not an LLM

You could ask an LLM "what kind of page is this?". Do not, in this chapter. A wrong guess fails silently (the chunk is never returned when someone filters), and you cannot re-run it identically. Instead, `manifest.yaml` holds ordered **glob rules** per product (first match wins). Anything that matches no rule becomes `unclassified`, and an ingestion report counts them so gaps are visible.

### 3.4 Pre-filter vs post-filter

- **Post-filter:** run kNN over everything, take the top 10, then throw away chunks that do not match. If the top 10 were all from another product, you keep **zero**. This is called *result starvation*.
- **Pre-filter:** tell the vector index "only consider chunks matching this filter" *while* searching. You get `k` matching results as long as `k` matching chunks exist.

```mermaid
flowchart LR
  subgraph Post["Post-filter (wrong)"]
    A1["kNN over ALL chunks<br/>take top 10"] --> A2["drop non-Kafka<br/>in Java"] --> A3["0 to 2 results left"]
  end
  subgraph Pre["Pre-filter (right)"]
    B1["kNN restricted to<br/>product = kafka"] --> B2["top 10 Kafka chunks"]
  end
```

### 3.5 Filter semantics

For `/ask` filters:

- **Within one field: OR.** `product: [kafka, spring-boot]` means Kafka *or* Spring Boot.
- **Across fields: AND.** `product: [kafka]` and `docType: [how-to]` means Kafka *and* how-to.
- **Missing or empty field: no restriction.**

In Elasticsearch terms each field becomes one `terms` clause, and the clauses sit in a filter list. A **filter context** does not affect scoring, so it cannot disturb your BM25 or RRF ranking, and Elasticsearch can cache it.

### 3.6 The classic hybrid bug: filter only one leg

Hybrid search has two legs: the BM25 leg and the vector leg. RRF (reciprocal rank fusion, from Ch 11) merges their ranked lists. If you filter only one leg, the **other leg brings in chunks from other products**, and RRF happily merges them into your result. So **the same filter must be sent to both legs.** We build the filter once and attach it to each leg, and a test proves it.

### 3.7 Two kinds of filters: relevance vs security

The filters in this chapter are chosen by the *caller* to narrow results. They are a **relevance** feature. If a malicious caller removes them, nothing bad happens, they just get broader results.

**Permission** filters (Ch 22) must be added by the *server* from the authenticated user, never from the request body. The code below already has a separate `serverClauses` parameter (empty for now) so Ch 22 plugs in without redesign. Never mix the two ideas.

### 3.8 Facets and validation

A **facet** is "the list of values a field has, with counts" (for example, `kafka: 31 chunks`). We read facets from Elasticsearch with a `terms` aggregation. They give you two things for free: `GET /facets` for a UI or for curl, and an **allow-list** to validate requests. A typo like `kafak` returns `400` with the valid values, instead of an empty answer that looks like "the docs do not cover this".

### 3.9 The honest way to measure a filter

If the *user* tells the system "this question is about Kubernetes", the system is given part of the answer. That is called an **oracle filter**. A hit-rate gain from it measures that the filter *mechanism* works, not that the system understood the question. So in your report:

1. Re-run all **unfiltered** questions and check the numbers did not drop versus Ch 11 (a regression check).
2. For **filtered** questions, report hit-rate with the filter *off* and *on*.
3. Say "oracle filter" in the report. (Guessing the product from the question is a possible later experiment with Ch 15 query rewriting, with a fallback to no filter.)

### 3.10 Data lineage for the new fields

```mermaid
flowchart LR
  MF["manifest.yaml<br/>version + doc_type_rules"] --> CL["DocTypeClassifier"]
  CL --> SD["SourceDocument<br/>version, docType"]
  SD --> CH["Chunks inherit<br/>version, doc_type"]
  CH --> ES[("Elasticsearch<br/>keyword fields")]
  ES --> FA["FacetService<br/>terms aggregation"]
  FA --> VA["FilterValidator<br/>allow-list"]
  VA --> API["POST /ask"]
  FA --> FE["GET /facets"]
```

### 3.11 The request flow

```mermaid
sequenceDiagram
  participant C as Client
  participant A as /ask
  participant V as FilterValidator
  participant E as EmbeddingModel
  participant S as Elasticsearch
  participant L as ChatClient (LLM)
  C->>A: question + filters
  A->>V: validate against facets
  V-->>A: ok or 400
  A->>E: embed question
  E-->>A: query vector
  A->>S: RRF search, same filter in BM25 leg AND kNN leg
  S-->>A: top chunks (all match filter)
  alt no chunks
    A-->>C: "no matching documents", no LLM call
  else chunks found
    A->>L: prompt with chunks
    L-->>A: answer
    A-->>C: answer + sources + appliedFilters
  end
```

---

## 4. Hands-on

Work on a branch: `git switch -c ch12-metadata-filters`. Replace `com.example.rag` with your base package everywhere.

### Session A (about 2 hours): put `version` and `doc_type` into the index

**Step 1 — Save a baseline.** Run your Ch 11 evaluation and keep the report, because Step 12 compares against it.

```bash
mkdir -p eval/reports
# run your Ch 10/11 evaluation command, then copy its Markdown output:
cp <your-latest-report>.md eval/reports/ch11-baseline.md
```

**Step 2 — Extend `data/manifest.yaml`.** Add a `version` and ordered `doc_type_rules` per product. Key names are illustrative: **Adapt** them to the structure Ch 6 gave you. Paths are relative to each product's docs root.

```yaml
products:
  kafka:
    version: "4.0"                       # the folder you cloned in Ch 6 (for example 40)
    doc_type_rules:
      - { glob: "quickstart.html",                              type: tutorial }
      - { glob: "{ops,security,connect}.html",                  type: how-to }
      - { glob: "{introduction,design,implementation,uses}.html", type: concept }
  spring-ai:
    version: "2.0"
    doc_type_rules:
      - { glob: "getting-started.adoc", type: tutorial }
      - { glob: "api/**",               type: reference }
  spring-boot:
    version: "4.1"
    doc_type_rules:
      - { glob: "actuator/**",   type: reference }
      - { glob: "data/**",       type: reference }
      - { glob: "io/**",         type: reference }
      - { glob: "testing/**",    type: how-to }
      - { glob: "packaging/**",  type: how-to }
  kubernetes:
    version: "v1.34"                     # use the release your clone is based on
    doc_type_rules:
      - { glob: "concepts/**",  type: concept }
      - { glob: "tasks/**",     type: how-to }
      - { glob: "tutorials/**", type: tutorial }
  elasticsearch:                         # local only, never committed (see section 3.2 of curriculum.md)
    version: "9.x"
    doc_type_rules:
      - { glob: "**/*.md", type: reference }   # refine once you chose your folders in Ch 6
```

Use real values: for the Spring Boot and Spring AI versions, use what your `versions.md` and clone tags say, not my examples. Everything stored must be **lowercase** (the code below also lowercases on the way in).

**Step 3 — The `DocType` enum and the classifier.**

`src/main/java/com/example/rag/ingest/DocType.java`

```java
package com.example.rag.ingest;

import java.util.Arrays;

/** Closed vocabulary for the doc_type field. Stored lowercase. */
public enum DocType {
    TUTORIAL("tutorial"),
    HOW_TO("how-to"),
    CONCEPT("concept"),
    REFERENCE("reference"),
    UNCLASSIFIED("unclassified");

    private final String value;

    DocType(String value) {
        this.value = value;
    }

    public String value() {
        return value;
    }

    public static DocType fromValue(String v) {
        for (DocType t : values()) {
            if (t.value.equals(v)) {
                return t;
            }
        }
        throw new IllegalArgumentException("Unknown doc_type '" + v
                + "' in manifest. Allowed: " + Arrays.stream(values()).map(DocType::value).toList());
    }
}
```

`src/main/java/com/example/rag/ingest/DocTypeClassifier.java`

```java
package com.example.rag.ingest;

import java.nio.file.FileSystems;
import java.nio.file.Path;
import java.nio.file.PathMatcher;
import java.util.List;

/** First matching glob rule wins. No match means UNCLASSIFIED (counted in the ingest report). */
public final class DocTypeClassifier {

    /** One manifest rule: a glob and the type name. */
    public record RuleSpec(String glob, String type) {}

    private record Rule(PathMatcher matcher, DocType type) {}

    private final List<Rule> rules;

    public DocTypeClassifier(List<RuleSpec> specs) {
        this.rules = specs.stream()
                .map(s -> new Rule(
                        FileSystems.getDefault().getPathMatcher("glob:" + s.glob()),
                        DocType.fromValue(s.type())))
                .toList();
    }

    /** @param relativePath path relative to the product's docs root, for example "ops.html" */
    public DocType classify(String relativePath) {
        Path p = Path.of(relativePath);
        for (Rule r : rules) {
            if (r.matcher().matches(p)) {
                return r.type();
            }
        }
        return DocType.UNCLASSIFIED;
    }
}
```

`src/test/java/com/example/rag/ingest/DocTypeClassifierTest.java`

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.util.List;
import org.junit.jupiter.api.Test;

class DocTypeClassifierTest {

    private final DocTypeClassifier classifier = new DocTypeClassifier(List.of(
            new DocTypeClassifier.RuleSpec("quickstart.html", "tutorial"),
            new DocTypeClassifier.RuleSpec("{ops,security}.html", "how-to"),
            new DocTypeClassifier.RuleSpec("tasks/**", "how-to")));

    @Test
    void exactNameMatches() {
        assertThat(classifier.classify("quickstart.html")).isEqualTo(DocType.TUTORIAL);
    }

    @Test
    void braceAlternativesMatch() {
        assertThat(classifier.classify("security.html")).isEqualTo(DocType.HOW_TO);
    }

    @Test
    void doubleStarCrossesDirectories() {
        assertThat(classifier.classify("tasks/configure-pod-container/probes.md")).isEqualTo(DocType.HOW_TO);
    }

    @Test
    void noRuleMeansUnclassified() {
        assertThat(classifier.classify("design.html")).isEqualTo(DocType.UNCLASSIFIED);
    }

    @Test
    void unknownTypeInManifestFailsFast() {
        assertThatThrownBy(() -> new DocTypeClassifier(List.of(new DocTypeClassifier.RuleSpec("*.md", "howto"))))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("Allowed");
    }
}
```

**Step 4 — Carry the fields through Ch 6 and Ch 7 types.** These are small patches to *your* classes.

- **`ProductMeta` (Ch 6):** add `String version` and `List<DocTypeClassifier.RuleSpec> docTypeRules`. Lowercase the product key and the version when the manifest is read (`value.toLowerCase(Locale.ROOT)`).
- **`SourceDocument` (Ch 6):** add two components, `String version` and `String docType`.
- **`DocumentLoader` (Ch 6):** classify while loading. Roughly:

```java
// inside the loop that creates SourceDocument for each file
DocTypeClassifier classifier = classifierFor(product);          // built once per product from product.docTypeRules()
String relativePath = docsRoot.relativize(file).toString();
String docType = classifier.classify(relativePath).value();
// ... pass product.version() and docType into the SourceDocument constructor
```

- **Chunker (Ch 7):** chunks already carry `product`, `docId`, `sourceUrl`, and so on. Make them carry `version` and `docType` the same way (copy from the document).
- **Ingest report:** print `unclassified: N of M documents` and list the unclassified paths. Add a unit or integration assertion that the starter set has **0** unclassified documents.

> **Adapt:** if your `SourceDocument` is a record, adding components forces you to fix every constructor call (the compiler will list them). That is good: it is the compiler checking you did not forget a place.

**Step 5 — Mapping: add the two fields.**

1. Fresh indexes: add these to `chunks-mapping.json` under `properties` (next to `product`):

```json
"version":  { "type": "keyword" },
"doc_type": { "type": "keyword" }
```

2. The existing `chunks_v1` index uses `dynamic: strict`, so unknown fields would be **rejected**. Adding a new field to an existing index is an **additive mapping change** and is allowed without reindexing. Create `FilterFieldsMigration` and call `ensure()` at the end of your Ch 5 initializer's startup method (it is idempotent):

```java
package com.example.rag.search;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import java.io.IOException;
import java.io.UncheckedIOException;
import org.springframework.stereotype.Component;

/** Adds version and doc_type to an existing chunks index. Safe to run on every startup. */
@Component
public class FilterFieldsMigration {

    private static final String ALIAS = "chunks";
    private final ElasticsearchClient client;

    public FilterFieldsMigration(ElasticsearchClient client) {
        this.client = client;
    }

    public void ensure() {
        try {
            client.indices().putMapping(p -> p.index(ALIAS)
                    .properties("version", pr -> pr.keyword(k -> k))
                    .properties("doc_type", pr -> pr.keyword(k -> k)));
        } catch (IOException e) {
            throw new UncheckedIOException("Could not add filter fields to mapping", e);
        }
    }
}
```

Rule of thumb: **adding** a field is cheap. **Changing** a field's type, or the embedding dimensions, needs a new index (`chunks_v2`) and an alias swap. That is exactly what Ch 19 builds.

> **Adapt:** your Ch 5 test that checks the mapping fields should now expect `version` and `doc_type`. Update it.

**Step 6 — Write the two fields at ingestion, then backfill.**

In the code that builds each Elasticsearch document (Ch 8), add two lines next to `product`:

```java
.add("version", chunk.version())
.add("doc_type", chunk.docType())
```

(Use whatever builder or map your Ch 8 code uses. The field names are `version` and `doc_type`, snake case, exactly as in the mapping.)

**Backfill the existing chunks.** You have two options:

- **Option 1 (recommended for the starter set): re-run ingestion.** Ch 8 uses deterministic chunk IDs, so the run overwrites the old chunks. It re-embeds everything, which for about 40–50 files costs a very small amount (read the cost estimate your Ch 8 command prints). Simple and it also tests that your idempotency works.
- **Option 2 (what you would do at scale): update in place, no re-embedding.** For example, set `version` for one product:

```bash
curl -s -X POST "localhost:9200/chunks/_update_by_query?conflicts=proceed&refresh=true" \
  -H 'Content-Type: application/json' -d '{
  "query":  { "term": { "product": "kafka" } },
  "script": { "lang": "painless",
              "source": "ctx._source.version = params.v",
              "params": { "v": "4.0" } }
}'
```

`doc_type` depends on the file path, so it needs one call per `doc_id` (or just re-ingest). Treat Option 2 as a technique to know for an interview, not something you must run today.

**Check coverage:** no chunk may lack the new fields. This count must be `0`:

```bash
curl -s "localhost:9200/chunks/_count" -H 'Content-Type: application/json' -d '{
  "query": { "bool": { "must_not": [ { "exists": { "field": "version" } } ] } }
}'
# expected: {"count":0,...}   repeat with "doc_type"
```

**Look at your facets with a plain aggregation** (the `/facets` endpoint comes in Session B):

```bash
curl -s "localhost:9200/chunks/_search" -H 'Content-Type: application/json' -d '{
  "size": 0,
  "aggs": {
    "product":  { "terms": { "field": "product",  "size": 50 } },
    "version":  { "terms": { "field": "version",  "size": 50 } },
    "doc_type": { "terms": { "field": "doc_type", "size": 50 } }
  }
}' | jq '.aggregations | map_values([.buckets[] | {(.key): .doc_count}] | add)'
```

Expected shape (your numbers will differ):

```json
{ "product":  { "kubernetes": 412, "spring-ai": 187, "kafka": 140, "spring-boot": 96, "elasticsearch": 88 },
  "version":  { "v1.34": 412, "2.0": 187, "4.0": 140, "4.1": 96, "9.x": 88 },
  "doc_type": { "concept": 330, "how-to": 250, "reference": 280, "tutorial": 63 } }
```

If you see `unclassified`, fix a glob rule. Commit: `git commit -am "ch12: version and doc_type metadata"`.

### Session B (2–3 hours): filter inside the queries, expose it, prove it

**Step 7 — `SearchFilter` and the query builder (pure code, no Elasticsearch needed).**

`src/main/java/com/example/rag/search/SearchFilter.java`

```java
package com.example.rag.search;

import java.util.List;
import java.util.Locale;
import java.util.Objects;

/**
 * Caller-chosen filters (relevance, NOT security; see Ch 22 for permissions).
 * OR inside one field, AND across fields. Empty list means "no restriction".
 */
public record SearchFilter(List<String> product, List<String> version, List<String> docType) {

    public SearchFilter {
        product = clean(product);
        version = clean(version);
        docType = clean(docType);
    }

    public static SearchFilter none() {
        return new SearchFilter(null, null, null);
    }

    public boolean isEmpty() {
        return product.isEmpty() && version.isEmpty() && docType.isEmpty();
    }

    /** Trim, lowercase (all stored values are lowercase), drop blanks and duplicates. */
    private static List<String> clean(List<String> in) {
        if (in == null) {
            return List.of();
        }
        return in.stream()
                .filter(Objects::nonNull)
                .map(s -> s.strip().toLowerCase(Locale.ROOT))
                .filter(s -> !s.isEmpty())
                .distinct()
                .sorted()
                .toList();
    }
}
```

`src/main/java/com/example/rag/search/ChunkQueryBuilder.java`

```java
package com.example.rag.search;

import jakarta.json.Json;
import jakarta.json.JsonArray;
import jakarta.json.JsonArrayBuilder;
import jakarta.json.JsonObject;
import jakarta.json.JsonObjectBuilder;
import jakarta.json.JsonValue;
import java.util.List;

/**
 * Builds Elasticsearch search bodies (as JSON strings) for the chunks index.
 * The SAME filter array is attached to every leg: that is what prevents cross-product leakage.
 */
public final class ChunkQueryBuilder {

    public static final String VECTOR_FIELD = "embedding";
    public static final String TEXT_FIELD = "content";

    private ChunkQueryBuilder() {}

    /**
     * @param userFilter    caller-chosen filters (relevance)
     * @param serverClauses mandatory clauses added by the server (permissions in Ch 22). Empty for now.
     */
    public static JsonArray filterClauses(SearchFilter userFilter, List<JsonObject> serverClauses) {
        JsonArrayBuilder clauses = Json.createArrayBuilder();
        addTerms(clauses, "product", userFilter.product());
        addTerms(clauses, "version", userFilter.version());
        addTerms(clauses, "doc_type", userFilter.docType());
        for (JsonObject c : serverClauses) {
            clauses.add(c);
        }
        return clauses.build();
    }

    private static void addTerms(JsonArrayBuilder clauses, String field, List<String> values) {
        if (values.isEmpty()) {
            return;
        }
        JsonArrayBuilder vs = Json.createArrayBuilder();
        for (String v : values) {
            vs.add(v);
        }
        clauses.add(Json.createObjectBuilder()
                .add("terms", Json.createObjectBuilder().add(field, vs)));
    }

    /** Vector-only search. Filter is a kNN pre-filter. */
    public static String knn(float[] queryVector, int k, int numCandidates, JsonArray filter) {
        return Json.createObjectBuilder()
                .add("knn", knnSection(queryVector, k, numCandidates, filter))
                .add("size", k)
                .add("_source", source())
                .build()
                .toString();
    }

    /** BM25-only search. The filter sits in bool.filter, so it does not change scores. */
    public static String bm25(String question, int k, JsonArray filter) {
        return Json.createObjectBuilder()
                .add("query", boolQuery(question, filter))
                .add("size", k)
                .add("_source", source())
                .build()
                .toString();
    }

    /** Hybrid search with the rrf retriever. The filter is attached to BOTH child retrievers. */
    public static String rrf(String question, float[] queryVector, int k, int numCandidates,
                             int rankWindowSize, JsonArray filter) {
        JsonObjectBuilder standard = Json.createObjectBuilder()
                .add("query", Json.createObjectBuilder()
                        .add("match", Json.createObjectBuilder().add(TEXT_FIELD, question)));
        if (!filter.isEmpty()) {
            standard.add("filter", filter);
        }
        JsonArray retrievers = Json.createArrayBuilder()
                .add(Json.createObjectBuilder().add("standard", standard))
                .add(Json.createObjectBuilder().add("knn", knnSection(queryVector, k, numCandidates, filter)))
                .build();
        return Json.createObjectBuilder()
                .add("retriever", Json.createObjectBuilder()
                        .add("rrf", Json.createObjectBuilder()
                                .add("retrievers", retrievers)
                                .add("rank_window_size", rankWindowSize)))
                .add("size", k)
                .add("_source", source())
                .build()
                .toString();
    }

    private static JsonObject knnSection(float[] qv, int k, int numCandidates, JsonArray filter) {
        if (numCandidates < k) {
            throw new IllegalArgumentException("num_candidates must be >= k");
        }
        JsonArrayBuilder vector = Json.createArrayBuilder();
        for (float f : qv) {
            vector.add((double) f);
        }
        JsonObjectBuilder knn = Json.createObjectBuilder()
                .add("field", VECTOR_FIELD)
                .add("query_vector", vector)
                .add("k", k)
                .add("num_candidates", numCandidates);
        if (!filter.isEmpty()) {
            knn.add("filter", filter);
        }
        return knn.build();
    }

    private static JsonObject boolQuery(String question, JsonArray filter) {
        JsonObjectBuilder bool = Json.createObjectBuilder()
                .add("must", Json.createArrayBuilder()
                        .add(Json.createObjectBuilder()
                                .add("match", Json.createObjectBuilder().add(TEXT_FIELD, question))));
        if (!filter.isEmpty()) {
            bool.add("filter", filter);
        }
        return Json.createObjectBuilder().add("bool", bool).build();
    }

    /** Never ship 1536 floats per hit back to the app. */
    private static JsonValue source() {
        return Json.createObjectBuilder()
                .add("excludes", Json.createArrayBuilder().add(VECTOR_FIELD))
                .build();
    }
}
```

> **Adapt:** the BM25 leg here is a plain `match` on `content`. If your Ch 11 BM25 leg is a `multi_match` (title boost, the `content.standard` sub-field, and so on), copy *its* query into both `bm25(...)` and the `standard` retriever above. Do not change anything about the filter part.

> **Why `terms` and not a text query string?** `terms` on a `keyword` field is an exact match on a value that goes into the JSON as a **string value**. Client text is never spliced into a query-language string, so a caller cannot smuggle in query syntax (`OR *`, field names, wildcards). Keep it that way.

`src/test/java/com/example/rag/search/ChunkQueryBuilderTest.java`

```java
package com.example.rag.search;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import jakarta.json.Json;
import jakarta.json.JsonArray;
import jakarta.json.JsonObject;
import java.io.StringReader;
import java.util.List;
import org.junit.jupiter.api.Test;

class ChunkQueryBuilderTest {

    private static final float[] VEC = {0.1f, 0.2f, 0.3f};

    private static JsonObject parse(String json) {
        return Json.createReader(new StringReader(json)).readObject();
    }

    private static JsonArray clauses(SearchFilter f) {
        return ChunkQueryBuilder.filterClauses(f, List.of());
    }

    @Test
    void emptyFilterProducesNoClauses() {
        assertThat(clauses(SearchFilter.none())).isEmpty();
    }

    @Test
    void oneTermsClausePerNonEmptyField() {
        var f = new SearchFilter(List.of("Kafka", " kafka "), List.of("4.0"), null);
        JsonArray c = clauses(f);
        assertThat(c).hasSize(2);
        assertThat(c.getJsonObject(0).getJsonObject("terms").getJsonArray("product").getString(0)).isEqualTo("kafka");
        assertThat(c.getJsonObject(0).getJsonObject("terms").getJsonArray("product")).hasSize(1); // deduplicated
        assertThat(c.getJsonObject(1).getJsonObject("terms").containsKey("version")).isTrue();
    }

    @Test
    void serverClausesAreAppendedAfterUserClauses() {
        JsonObject acl = Json.createObjectBuilder()
                .add("terms", Json.createObjectBuilder().add("acl_groups", Json.createArrayBuilder().add("staff")))
                .build();
        JsonArray c = ChunkQueryBuilder.filterClauses(new SearchFilter(List.of("kafka"), null, null), List.of(acl));
        assertThat(c).hasSize(2);
        assertThat(c.getJsonObject(1).getJsonObject("terms").containsKey("acl_groups")).isTrue();
    }

    @Test
    void knnFilterIsInsideTheKnnSectionNotAPostFilter() {
        var body = parse(ChunkQueryBuilder.knn(VEC, 5, 20, clauses(new SearchFilter(List.of("kafka"), null, null))));
        assertThat(body.getJsonObject("knn").containsKey("filter")).isTrue();
        assertThat(body.containsKey("post_filter")).isFalse();
    }

    @Test
    void knnWithoutFilterHasNoFilterKey() {
        var body = parse(ChunkQueryBuilder.knn(VEC, 5, 20, clauses(SearchFilter.none())));
        assertThat(body.getJsonObject("knn").containsKey("filter")).isFalse();
    }

    @Test
    void bm25FilterIsInBoolFilter() {
        var body = parse(ChunkQueryBuilder.bm25("probes", 5, clauses(new SearchFilter(List.of("kafka"), null, null))));
        assertThat(body.getJsonObject("query").getJsonObject("bool").containsKey("filter")).isTrue();
    }

    @Test
    void rrfAttachesTheFilterToBothLegs() {
        var f = new SearchFilter(List.of("kafka"), null, null);
        var body = parse(ChunkQueryBuilder.rrf("probes", VEC, 5, 20, 50, clauses(f)));
        JsonArray legs = body.getJsonObject("retriever").getJsonObject("rrf").getJsonArray("retrievers");
        assertThat(legs.getJsonObject(0).getJsonObject("standard").containsKey("filter")).isTrue();
        assertThat(legs.getJsonObject(1).getJsonObject("knn").containsKey("filter")).isTrue();
    }

    @Test
    void numCandidatesBelowKIsRejected() {
        assertThatThrownBy(() -> ChunkQueryBuilder.knn(VEC, 10, 5, clauses(SearchFilter.none())))
                .isInstanceOf(IllegalArgumentException.class);
    }

    @Test
    void quotesInValuesAreEscapedByTheJsonLibrary() {
        var f = new SearchFilter(List.of("kafka\" OR 1=1"), null, null);
        String json = ChunkQueryBuilder.knn(VEC, 5, 20, clauses(f));
        // still valid JSON, and the value is a single string
        assertThat(parse(json).getJsonObject("knn").getJsonArray("filter")
                .getJsonObject(0).getJsonObject("terms").getJsonArray("product")).hasSize(1);
    }
}
```

Run: `./mvnw -q -Dtest=ChunkQueryBuilderTest,DocTypeClassifierTest test`. Expected: all green, no Docker needed.

**Step 8 — The searcher (embeds, builds the body, runs it).**

`src/main/java/com/example/rag/search/ChunkHit.java`

```java
package com.example.rag.search;

import jakarta.json.JsonObject;

public record ChunkHit(String chunkId, double score, String docId, String product,
                       String version, String docType, String sourceUrl, String content) {

    public static ChunkHit from(String id, Double score, JsonObject src) {
        return new ChunkHit(
                id,
                score == null ? 0.0 : score,
                src.getString("doc_id", null),
                src.getString("product", null),
                src.getString("version", null),
                src.getString("doc_type", null),
                src.getString("source_url", null),
                src.getString("content", null));
    }
}
```

> **Adapt:** Ch 9 already has a hit/source type. If you prefer, keep yours and add `version` and `docType`. The only requirement is that the filter checker in Step 12 can read `product`, `version` and `docType` from a hit.

`src/main/java/com/example/rag/search/SearchMode.java`

```java
package com.example.rag.search;

public enum SearchMode { VECTOR, BM25, HYBRID }
```

`src/main/java/com/example/rag/search/ChunkSearcher.java`

```java
package com.example.rag.search;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import co.elastic.clients.json.JsonData;
import jakarta.json.JsonArray;
import java.io.IOException;
import java.io.StringReader;
import java.io.UncheckedIOException;
import java.util.List;
import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Component;

@Component
public class ChunkSearcher {

    private static final String ALIAS = "chunks";
    private static final int NUM_CANDIDATES_FACTOR = 10;   // num_candidates = k * 10, query-time setting
    private static final int RANK_WINDOW_SIZE = 50;

    private final ElasticsearchClient client;
    private final EmbeddingModel embeddingModel;

    public ChunkSearcher(ElasticsearchClient client, EmbeddingModel embeddingModel) {
        this.client = client;
        this.embeddingModel = embeddingModel;
    }

    public List<ChunkHit> search(String question, SearchFilter filter, int k, SearchMode mode) {
        // Step 7 seam: serverClauses stays empty until Ch 22 adds permission clauses.
        JsonArray clauses = ChunkQueryBuilder.filterClauses(filter, List.of());
        int numCandidates = Math.max(k * NUM_CANDIDATES_FACTOR, k);

        String body = switch (mode) {
            case BM25 -> ChunkQueryBuilder.bm25(question, k, clauses);
            case VECTOR -> ChunkQueryBuilder.knn(embeddingModel.embed(question), k, numCandidates, clauses);
            case HYBRID -> ChunkQueryBuilder.rrf(question, embeddingModel.embed(question), k,
                    numCandidates, RANK_WINDOW_SIZE, clauses);
        };

        try {
            SearchResponse<JsonData> response = client.search(
                    s -> s.index(ALIAS).withJson(new StringReader(body)), JsonData.class);
            return response.hits().hits().stream()
                    .map(h -> ChunkHit.from(h.id(), h.score(), h.source().toJson().asJsonObject()))
                    .toList();
        } catch (IOException e) {
            throw new UncheckedIOException("Search failed", e);
        }
    }
}
```

> **Adapt:** if your Ch 11 decided to keep Spring AI's `VectorStore` for retrieval, read the "If you kept the Spring AI `VectorStore`" box at the end of this step. If Ch 11 used client-side RRF (the fallback), keep your fusion code but feed it two results from `bm25(...)` and `knn(...)` called with the **same** `clauses` array.

> **Verify when you compile:** `EmbeddingModel.embed(String)` returning `float[]` (your Ch 2 note says to confirm it for 2.0.x), and `withJson` on the search request builder.

**Step 9 — Facets, validation, and the 400.**

`src/main/java/com/example/rag/api/Facets.java`

```java
package com.example.rag.api;

import java.util.Map;

/** Value to chunk-count maps, one per filterable field. */
public record Facets(Map<String, Long> product, Map<String, Long> version, Map<String, Long> docType) {}
```

`src/main/java/com/example/rag/api/FacetService.java`

```java
package com.example.rag.api;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import java.io.IOException;
import java.io.UncheckedIOException;
import java.time.Duration;
import java.time.Instant;
import java.util.LinkedHashMap;
import java.util.Map;
import org.springframework.stereotype.Service;

/** Reads the values that really exist in the index. Cached for a minute. */
@Service
public class FacetService {

    private static final String ALIAS = "chunks";
    private static final Duration TTL = Duration.ofSeconds(60);

    private record Snapshot(Facets facets, Instant loadedAt) {}

    private final ElasticsearchClient client;
    private volatile Snapshot snapshot;

    public FacetService(ElasticsearchClient client) {
        this.client = client;
    }

    public Facets current() {
        Snapshot s = snapshot;
        if (s == null || s.loadedAt().plus(TTL).isBefore(Instant.now())) {
            s = new Snapshot(load(), Instant.now());
            snapshot = s;
        }
        return s.facets();
    }

    private Facets load() {
        try {
            SearchResponse<Void> r = client.search(s -> s.index(ALIAS).size(0)
                    .aggregations("product", a -> a.terms(t -> t.field("product").size(50)))
                    .aggregations("version", a -> a.terms(t -> t.field("version").size(50)))
                    .aggregations("doc_type", a -> a.terms(t -> t.field("doc_type").size(50))), Void.class);
            return new Facets(buckets(r, "product"), buckets(r, "version"), buckets(r, "doc_type"));
        } catch (IOException e) {
            throw new UncheckedIOException("Could not load facets", e);
        }
    }

    private static Map<String, Long> buckets(SearchResponse<Void> r, String name) {
        Map<String, Long> out = new LinkedHashMap<>();
        r.aggregations().get(name).sterms().buckets().array()
                .forEach(b -> out.put(b.key().stringValue(), b.docCount()));
        return out;
    }
}
```

`src/main/java/com/example/rag/api/InvalidFilterException.java`

```java
package com.example.rag.api;

public class InvalidFilterException extends RuntimeException {
    public InvalidFilterException(String message) {
        super(message);
    }
}
```

`src/main/java/com/example/rag/api/FilterValidator.java`

```java
package com.example.rag.api;

import com.example.rag.search.SearchFilter;
import java.util.List;
import java.util.Set;
import java.util.TreeSet;
import org.springframework.stereotype.Component;

@Component
public class FilterValidator {

    static final int MAX_VALUES_PER_FIELD = 10;

    private final FacetService facets;

    public FilterValidator(FacetService facets) {
        this.facets = facets;
    }

    public void validate(SearchFilter f) {
        if (f.isEmpty()) {
            return;
        }
        Facets known = facets.current();
        check("product", f.product(), known.product().keySet());
        check("version", f.version(), known.version().keySet());
        check("docType", f.docType(), known.docType().keySet());
    }

    private static void check(String field, List<String> requested, Set<String> valid) {
        if (requested.size() > MAX_VALUES_PER_FIELD) {
            throw new InvalidFilterException(field + ": at most " + MAX_VALUES_PER_FIELD + " values allowed");
        }
        for (String v : requested) {
            if (!valid.contains(v)) {
                throw new InvalidFilterException(
                        "Unknown " + field + " '" + v + "'. Valid values: " + new TreeSet<>(valid));
            }
        }
    }
}
```

`src/test/java/com/example/rag/api/FilterValidatorTest.java`

```java
package com.example.rag.api;

import static org.assertj.core.api.Assertions.assertThatCode;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

import com.example.rag.search.SearchFilter;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;

class FilterValidatorTest {

    private final FacetService facets = mock(FacetService.class);
    private final FilterValidator validator = new FilterValidator(facets);

    FilterValidatorTest() {
        when(facets.current()).thenReturn(new Facets(
                Map.of("kafka", 10L, "kubernetes", 20L),
                Map.of("4.0", 10L, "v1.34", 20L),
                Map.of("how-to", 5L, "concept", 25L)));
    }

    @Test
    void knownValuesPass() {
        assertThatCode(() -> validator.validate(
                new SearchFilter(List.of("kafka"), List.of("4.0"), List.of("how-to")))).doesNotThrowAnyException();
    }

    @Test
    void typoGivesAHelpfulMessage() {
        assertThatThrownBy(() -> validator.validate(new SearchFilter(List.of("kafak"), null, null)))
                .isInstanceOf(InvalidFilterException.class)
                .hasMessageContaining("kafak")
                .hasMessageContaining("kafka");
    }

    @Test
    void emptyFilterNeverCallsElasticsearch() {
        validator.validate(SearchFilter.none());
        org.mockito.Mockito.verifyNoInteractions(facets);
    }
}
```

> Mocking a concrete class works with Mockito's default inline mock maker in Boot 4. If your setup complains, make `FacetService` implement a small `FacetSource` interface and mock that.

**Step 10 — The API.** Add `filters` to the request, echo them in the response, and short-circuit when nothing matches.

`src/main/java/com/example/rag/api/AskRequest.java`

```java
package com.example.rag.api;

import com.example.rag.search.SearchFilter;

public record AskRequest(String question, SearchFilter filters) {
    public AskRequest {
        if (question == null || question.isBlank()) {
            throw new IllegalArgumentException("question must not be blank");
        }
        filters = filters == null ? SearchFilter.none() : filters;
    }
}
```

`AskResponse` (from Ch 9): add one component, `SearchFilter appliedFilters`, so the caller (and your logs) can see exactly what was applied. Add a factory for the empty case:

```java
public static AskResponse noMatch(SearchFilter applied) {
    return new AskResponse(
            "No documents match the selected filters. Try removing a filter.",
            List.of(), applied);
}
```

`AskService` (the Ch 9 class). The change is small: validate, pass the filter through, return early when nothing matches. `answerGenerator` stands for your **unchanged** Ch 9 `ChatClient` code.

```java
public AskResponse ask(AskRequest req) {
    validator.validate(req.filters());                                   // 400 on unknown values
    List<ChunkHit> hits = searcher.search(req.question(), req.filters(), TOP_K, SearchMode.HYBRID);
    log.info("ask filters={} hits={}", req.filters(), hits.size());     // do not log the question text
    if (hits.isEmpty()) {
        return AskResponse.noMatch(req.filters());                       // no LLM call: saves money, avoids invention
    }
    String answer = answerGenerator.generate(req.question(), hits);      // your Ch 9 code, unchanged
    return new AskResponse(answer, toSources(hits), req.filters());
}
```

Controller:

```java
@RestController
public class AskController {

    private final AskService askService;
    private final FacetService facets;

    public AskController(AskService askService, FacetService facets) {
        this.askService = askService;
        this.facets = facets;
    }

    @PostMapping("/ask")
    public AskResponse ask(@RequestBody AskRequest request) {
        return askService.ask(request);
    }

    @GetMapping("/facets")
    public Facets facets() {
        return facets.current();
    }

    @ExceptionHandler(InvalidFilterException.class)
    ProblemDetail invalidFilter(InvalidFilterException ex) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
    }
}
```

Unit test for the "no hits, no LLM call" rule:

```java
@Test
void noHitsMeansNoLlmCall() {
    when(searcher.search(any(), any(), anyInt(), any())).thenReturn(List.of());
    AskResponse r = askService.ask(new AskRequest("anything", new SearchFilter(List.of("kafka"), null, null)));
    assertThat(r.sources()).isEmpty();
    verifyNoInteractions(answerGenerator);
}
```

Try it:

```bash
curl -s localhost:8080/facets | jq

curl -s localhost:8080/ask -H 'Content-Type: application/json' -d '{
  "question": "How do I configure liveness and readiness probes?",
  "filters": { "product": ["kubernetes"] }
}' | jq '.appliedFilters, [.sources[].docId]'
# expected: every docId starts with "kubernetes:"

curl -s localhost:8080/ask -H 'Content-Type: application/json' -d '{
  "question": "anything", "filters": { "product": ["kafak"] }
}' | jq
# expected: HTTP 400, detail: Unknown product 'kafak'. Valid values: [elasticsearch, kafka, kubernetes, spring-ai, spring-boot]
```

> **If you kept the Spring AI `VectorStore` (Ch 11 decision).** Spring AI has a portable filter type: `Filter.Expression`, built with `FilterExpressionBuilder` (or written as text), and passed with `SearchRequest.builder().filterExpression(...)`. I confirmed these in the 2.0.x javadoc. You could convert `SearchFilter` like this (verify method names against the 2.0.x javadoc):
>
> ```java
> static Filter.Expression toSpringAi(SearchFilter f) {
>     var b = new FilterExpressionBuilder();
>     List<FilterExpressionBuilder.Op> ops = new ArrayList<>();
>     if (!f.product().isEmpty())  ops.add(b.in("product",  f.product().toArray()));
>     if (!f.version().isEmpty())  ops.add(b.in("version",  f.version().toArray()));
>     if (!f.docType().isEmpty())  ops.add(b.in("doc_type", f.docType().toArray()));
>     return ops.stream().reduce(b::and).map(FilterExpressionBuilder.Op::build).orElse(null);
> }
> ```
>
> **Two warnings.** (1) As far as I know, Spring AI's Elasticsearch store keeps metadata inside a `metadata` object with its own document layout, which does not match the top-level `product` field you designed in Ch 5. Check the Spring AI Elasticsearch vector-store page before relying on it. (2) A generic `VectorStore` has no concept of two legs, so hybrid search with the filter on both legs needs the Elasticsearch client, which is why this chapter builds its own query. Either choice is a good interview story. Write down yours in the ADR (Step 13).

**Step 11 — Integration tests: prove no leakage and no starvation.** These use **synthetic** chunks with made-up vectors, so no LLM calls and no copyrighted text. Reuse your Ch 5 Testcontainers base class: the test only needs a `client` (an `ElasticsearchClient`) and an index reachable as alias `chunks` created from your real `chunks-mapping.json`, which now includes `version` and `doc_type`.

The vectors are built so that the query "looks like Spring Boot": all 40 Spring Boot chunks are close to it, and Kafka and Kubernetes chunks are farther away. This is the adversarial setup for post-filtering.

```java
package com.example.rag.search;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assumptions.assumeTrue;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch._types.ElasticsearchException;
import co.elastic.clients.elasticsearch._types.Refresh;
import co.elastic.clients.elasticsearch.core.SearchResponse;
import co.elastic.clients.elasticsearch.core.bulk.BulkOperation;
import co.elastic.clients.json.JsonData;
import jakarta.json.Json;
import jakarta.json.JsonArrayBuilder;
import jakarta.json.JsonObject;
import java.io.IOException;
import java.io.StringReader;
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.function.Function;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

// Extend / use your Ch 5 Testcontainers support so that `client` points at a fresh cluster
// with the real chunks mapping applied behind the alias "chunks".
class FilteredSearchIT /* extends YourCh5ElasticsearchTestBase */ {

    static final int DIMS = 1536;           // must equal dims in chunks-mapping.json
    static final List<String> PRODUCTS = List.of("spring-boot", "kafka", "kubernetes");

    ElasticsearchClient client;             // provided by your base class

    @BeforeEach
    void seed() throws IOException {
        List<BulkOperation> ops = new ArrayList<>();
        for (String product : PRODUCTS) {
            for (int i = 0; i < 40; i++) {
                JsonObject doc = Json.createObjectBuilder()
                        .add("content", "readiness probe guide for " + product + " number " + i)
                        .add("embedding", toJson(vector(product, i)))
                        .add("product", product)
                        .add("doc_id", product + ":page" + i)
                        .add("source_url", "https://example.org/" + product + "/" + i)
                        .add("source_commit", "test")
                        .add("license", "Apache-2.0")
                        .add("version", versionOf(product))
                        .add("doc_type", i % 2 == 0 ? "concept" : "how-to")
                        .build();
                String id = product + ":page" + i + "#0";
                ops.add(BulkOperation.of(b -> b.index(ix -> ix.index("chunks").id(id)
                        .document(JsonData.fromJson(doc.toString())))));
            }
        }
        var bulk = client.bulk(b -> b.operations(ops).refresh(Refresh.True));
        assertThat(bulk.errors()).as("bulk errors (a strict mapping rejects unknown fields)").isFalse();
    }

    // ---- the two tests that matter most ---------------------------------------------------

    @Test
    void postFilteringStarvesResultsButPreFilteringDoesNot() throws IOException {
        float[] q = axis(0);   // "looks like Spring Boot"

        // WRONG way: take the top 10 from everything, then drop non-Kafka in Java
        var top10 = run(ChunkQueryBuilder.knn(q, 10, 10, clauses(SearchFilter.none())));
        long surviving = top10.stream().filter(h -> "kafka".equals(h.getString("product"))).count();
        assertThat(surviving).as("post-filter keeps almost nothing").isZero();

        // RIGHT way: filter inside kNN
        var filtered = run(ChunkQueryBuilder.knn(q, 10, 10, clauses(only("kafka"))));
        assertThat(filtered).hasSize(10);
        assertThat(filtered).allSatisfy(h -> assertThat(h.getString("product")).isEqualTo("kafka"));
    }

    @Test
    void noLeakageForAnyProductInAnyLeg() throws IOException {
        for (String product : PRODUCTS) {
            var clauses = clauses(only(product));
            for (float[] q : List.of(axis(0), axis(1), axis(2))) {
                assertAllMatch(product, run(ChunkQueryBuilder.knn(q, 10, 50, clauses)));
            }
            assertAllMatch(product, run(ChunkQueryBuilder.bm25("readiness probe", 10, clauses)));
        }
    }

    @Test
    void hybridRrfAlsoHasNoLeakageWhenTheLicenseAllowsIt() throws IOException {
        var clauses = clauses(only("kafka"));
        String body = ChunkQueryBuilder.rrf("readiness probe", axis(0), 10, 50, 50, clauses);
        try {
            assertAllMatch("kafka", run(body));
        } catch (ElasticsearchException e) {
            assumeTrue(e.status() != 403, "RRF needs a license tier this test cluster does not have");
            throw e;
        }
    }

    // ---- combinations and metadata hygiene ------------------------------------------------

    @Test
    void fieldsCombineWithAndAcrossFieldsAndOrWithinAField() throws IOException {
        var f = new SearchFilter(List.of("kafka"), List.of("4.0"), List.of("how-to"));
        var hits = run(ChunkQueryBuilder.knn(axis(1), 30, 60, clauses(f)));
        assertThat(hits).hasSize(20);   // 40 kafka chunks, half are how-to
        assertThat(hits).allSatisfy(h -> {
            assertThat(h.getString("product")).isEqualTo("kafka");
            assertThat(h.getString("version")).isEqualTo("4.0");
            assertThat(h.getString("doc_type")).isEqualTo("how-to");
        });

        var two = new SearchFilter(List.of("kafka", "spring-boot"), null, null);
        var products = run(ChunkQueryBuilder.knn(axis(1), 80, 100, clauses(two))).stream()
                .map(h -> h.getString("product")).distinct().toList();
        assertThat(products).containsExactlyInAnyOrder("kafka", "spring-boot");
    }

    @Test
    void everyChunkHasFilterFields() throws IOException {
        assertThat(countMissing("version")).isZero();
        assertThat(countMissing("doc_type")).isZero();
    }

    // ---- helpers --------------------------------------------------------------------------

    private long countMissing(String field) throws IOException {
        return client.count(c -> c.index("chunks")
                .query(q -> q.bool(b -> b.mustNot(m -> m.exists(e -> e.field(field)))))).count();
    }

    private static void assertAllMatch(String product, List<JsonObject> hits) {
        assertThat(hits).isNotEmpty();
        assertThat(hits).allSatisfy(h -> assertThat(h.getString("product")).isEqualTo(product));
    }

    private List<JsonObject> run(String body) throws IOException {
        SearchResponse<JsonData> r = client.search(s -> s.index("chunks").withJson(new StringReader(body)), JsonData.class);
        return r.hits().hits().stream().map(h -> h.source().toJson().asJsonObject()).toList();
    }

    private static jakarta.json.JsonArray clauses(SearchFilter f) {
        return ChunkQueryBuilder.filterClauses(f, List.of());
    }

    private static SearchFilter only(String product) {
        return new SearchFilter(List.of(product), null, null);
    }

    private static String versionOf(String product) {
        return switch (product) {
            case "kafka" -> "4.0";
            case "kubernetes" -> "v1.34";
            default -> "4.1";
        };
    }

    /** Unit vector along one axis. */
    private static float[] axis(int i) {
        float[] v = new float[DIMS];
        v[i] = 1f;
        return v;
    }

    /** Cluster centre per product, plus small deterministic noise, normalised. */
    private static float[] vector(String product, int i) {
        float[] c = switch (product) {
            case "spring-boot" -> axis(0);                        // closest to the query axis(0)
            case "kafka" -> mix(0.6f, 0, 0.8f, 1);                // similarity to axis(0) about 0.6
            default -> mix(0.5f, 0, 0.87f, 2);                    // similarity to axis(0) about 0.5
        };
        Random rnd = new Random(product.hashCode() * 31L + i);
        float[] v = new float[DIMS];
        double norm = 0;
        for (int d = 0; d < DIMS; d++) {
            v[d] = c[d] + (float) (rnd.nextGaussian() * 0.005);
            norm += v[d] * v[d];
        }
        float inv = (float) (1.0 / Math.sqrt(norm));
        for (int d = 0; d < DIMS; d++) {
            v[d] *= inv;
        }
        return v;
    }

    private static float[] mix(float a, int ia, float b, int ib) {
        float[] v = new float[DIMS];
        v[ia] = a;
        v[ib] = b;
        return v;
    }

    private static JsonArrayBuilder toJson(float[] v) {
        JsonArrayBuilder arr = Json.createArrayBuilder();
        for (float f : v) {
            arr.add((double) f);
        }
        return arr;
    }
}
```

Run: `./mvnw -q -Dtest=FilteredSearchIT test` (Docker must be running). Expected: all green. If you see `1 skipped` it is the RRF test on a cluster without that licence, which is fine. If you want it to run, start the test container the same way you did in Ch 11 for RRF.

> **Make the starvation test a story, not just a test:** temporarily change `knn(q, 10, 10, clauses(only("kafka")))` to use `clauses(SearchFilter.none())` and watch the test fail with zero Kafka hits. Seeing it fail is worth ten paragraphs of explanation.

**Step 12 — Extend the golden set and the evaluation.**

*12a. Extend `eval/golden-set.yaml`* with an optional `filters` block per question (your Ch 10 loader must accept it, with `null` meaning no filter). Write **your own** questions, at least 12 filtered ones. The most valuable kind is the **overlap pair**: the same words, a different filter, a different right answer. Examples (the `docId` format and paths must match **your** Ch 6 convention; confirm with a quick `grep` or `find`, and fix the paths if they differ):

```yaml
# --- Chapter 12: filtered questions --------------------------------------------------
- id: f-001
  question: "How do I configure liveness and readiness probes?"
  filters: { product: [kubernetes] }
  expected_docs: ["kubernetes:tasks/configure-pod-container/configure-liveness-readiness-startup-probes"]
  tags: [filtered, overlap-pair]

- id: f-002
  question: "How do I configure liveness and readiness probes?"
  filters: { product: [spring-boot] }
  expected_docs: ["spring-boot:actuator/endpoints"]      # confirm the probes section lives in this page
  tags: [filtered, overlap-pair]

- id: f-003
  question: "How do I use Redis as a vector store?"
  filters: { product: [spring-ai] }
  expected_docs: ["spring-ai:api/vectordbs/redis"]
  tags: [filtered, overlap-pair]

- id: f-004
  question: "How do I connect to Redis?"
  filters: { product: [spring-boot] }
  expected_docs: ["spring-boot:data/nosql"]
  tags: [filtered, overlap-pair]

- id: f-005
  question: "How do I get started?"
  filters: { product: [spring-ai], docType: [tutorial] }
  expected_docs: ["spring-ai:getting-started"]
  tags: [filtered, doc-type]

- id: f-006
  question: "<a question whose answer is in a Kafka operations page>"
  filters: { product: [kafka], docType: [how-to] }
  expected_docs: ["kafka:ops"]
  tags: [filtered, doc-type]
```

Cover these categories (aim for 12–16 in total): overlap pairs (6 or more entries, so 3 or more pairs), `docType` filters (3), product + docType + version combinations (3), and **valid-but-empty** combinations (2). For the last kind, look at `/facets` and pick a combination of valid values that has no chunk (for example a product with no `tutorial` page in your starter set). Expected result: `expected_docs: []` and zero hits. Note that an *invalid* value would be caught earlier with a `400`.

Questions about the Elasticsearch product stay local, as `curriculum.md` section 3.2 says: do not publish them or the doc text.

*12b. Patch the evaluation runner (Ch 10).*

First, a tiny checker that is used by both the evaluation and the tests. It is the **leakage oracle**: it recomputes the rules in plain Java and does not trust Elasticsearch.

```java
package com.example.rag.search;

import java.util.List;

public final class FilterConformance {

    private FilterConformance() {}

    /** Hits that break the filter. Must always be empty. */
    public static List<ChunkHit> violations(SearchFilter f, List<ChunkHit> hits) {
        return hits.stream()
                .filter(h -> !ok(f.product(), h.product())
                        || !ok(f.version(), h.version())
                        || !ok(f.docType(), h.docType()))
                .toList();
    }

    private static boolean ok(List<String> allowed, String actual) {
        return allowed.isEmpty() || allowed.contains(actual);
    }
}
```

Then, in the runner (**Adapt** the names to your Ch 10 code): the question record gets `SearchFilter filters` (default `none()` when the YAML block is absent), and filtered questions are run twice.

```java
for (GoldenQuestion q : questions) {
    SearchFilter filter = q.filters();                       // never null; none() if absent
    for (SearchMode mode : List.of(SearchMode.VECTOR, SearchMode.HYBRID)) {

        // 1) filter OFF: the control group (all questions, so unfiltered numbers must match Ch 11)
        var off = searcher.search(q.question(), SearchFilter.none(), K, mode);
        record(q, mode, "filter-off", off);

        // 2) filter ON: only for questions that have a filter
        if (!filter.isEmpty()) {
            var on = searcher.search(q.question(), filter, K, mode);
            var broken = FilterConformance.violations(filter, on);
            if (!broken.isEmpty()) {
                throw new IllegalStateException("Filter leakage on " + q.id() + ": " + broken);   // hard fail
            }
            record(q, mode, "filter-on", on);
        }
    }
}
```

Report sections to add (hit-rate@5, MRR, average latency; **fill the numbers from your own run, do not copy numbers from anywhere**):

```markdown
## Chapter 12 report

| Subset | Questions | Mode | Filter | Hit-rate@5 | MRR | Avg latency |
|---|---|---|---|---|---|---|
| unfiltered (regression check vs Ch 11) | N |  HYBRID | off |  |  |  |
| filtered questions | M | HYBRID | off |  |  |  |
| filtered questions | M | HYBRID | on (oracle filter) |  |  |  |
| filtered questions | M | VECTOR | off |  |  |  |
| filtered questions | M | VECTOR | on (oracle filter) |  |  |  |

Leakage violations: 0 (hard fail otherwise)
Note: filters are supplied by the caller (oracle filter). The gain measures the filter mechanism, not question understanding.
```

Two rules for reading the result: if the **unfiltered** row is worse than your Ch 11 baseline, you changed something you should not have (a stray field, a changed query). If the filtered "on" row is **not** better than "off", look at the overlap pairs first: either the expected docs are wrong or the metadata is wrong, and the `/facets` output usually shows which.

*12c. Fill in the scoreboard* row "12 + Filters" in `curriculum.md` section 10 using the filtered-questions HYBRID row (and say "oracle filter, filtered subset" in your notes).

**Step 13 — ADR, README snippet, commit, tag.**

Write `docs/adr/NNN-metadata-filtering.md` (use the next number in your sequence), about 15 lines:

```markdown
# ADR NNN: Metadata filtering is applied inside the queries

Status: accepted
Decision: filters (product, version, doc_type) are applied as kNN pre-filters and bool.filter clauses
          in BOTH legs of hybrid search; never as post-filters.
Why: post-filtering starves results (test: postFilteringStarvesResultsButPreFilteringDoesNot).
Fields: keyword, lowercase, closed vocabulary for doc_type, version is a string compared by equality.
Values come from manifest.yaml rules, not from an LLM.
Validation: allow-list from index facets; unknown values return 400.
Trade-offs: caller-chosen filters are relevance only; permissions are server-side (Ch 22).
Rejected: Spring AI Filter.Expression via VectorStore (layout mismatch, no two-leg hybrid)  [edit to your real choice].
```

Commit and tag:

```bash
git add -A && git commit -m "ch12: metadata filters in kNN and BM25 legs, facets, validation, filtered golden set"
git tag ch12
```

---

## 5. Production notes

1. **Missing metadata is a silent failure.** A chunk without `version` is never returned when someone filters by version, and nobody gets an error. That is why you have the coverage count (`must_not exists`), the `unclassified` report, and `everyChunkHasFilterFields`. Run the coverage check at the end of every ingestion run (Ch 17 and Ch 19 will reuse it).
2. **Case and spelling drift.** `keyword` is case-sensitive. Normalising to lowercase at *both* ends (ingestion and `SearchFilter`) plus allow-list validation removes a whole class of "why is it empty?" bugs.
3. **Filter both legs, always.** One leg filtered means leakage through the other (section 3.6). If you add a third leg later (for example a reranker candidate set or a "recent docs" leg), attach the same `clauses` array there too. The tests above are your safety net.
4. **Selectivity and speed.** A filter that matches a tiny share of chunks changes how hard the vector index has to work. Elasticsearch applies the filter during the kNN search so you still get `k` matching results, but latency can differ a lot between a broad and a very narrow filter. I have not measured this for your data, so measure it: Ch 24 puts per-stage latency into a table, and a filtered vs unfiltered comparison is a good row.
5. **`k` and `num_candidates` are query-time knobs.** The chapter uses `num_candidates = k × 10`. If narrow filters hurt recall in your golden set, raise it before changing anything else.
6. **Do not send vectors back.** `_source.excludes: [embedding]` is in every body. At 1536 floats per hit, returning vectors wastes bandwidth and memory.
7. **Version duplication.** Today each product has one version, so there are no near-duplicate chunks. The day you index two Kafka versions, an unfiltered question will return the same paragraph twice (once per version). Decide a **default-version policy** before that day (for example "if no `version` filter is given, restrict to the latest version of each product"). The exercise below makes you feel this.
8. **Caches must include the filter.** In Ch 20 you will cache answers. The cache key must contain the normalised filter, or a Kafka-only answer can be served to an unfiltered question. `SearchFilter` already normalises (sorted, deduplicated, lowercase), so it is safe to use in a key.
9. **Relevance filters are not security.** A caller who sends no `filters` just gets broader results. Anything that must *never* be seen goes through server-side clauses in Ch 22. Note for later: Elasticsearch alias filters are applied as kNN pre-filters, a possible coarse safety net per tenant, but they are not a per-user permission system.
10. **Observability.** Log the applied filter and the hit count per request (not the question text). A rising share of "0 hits" for one filter value is a data problem (missing or wrong metadata), not a model problem.
11. **Mapping changes: additive is cheap, anything else is a new index.** Adding `version` and `doc_type` was a one-call change. Changing a field's type or the embedding model is a `chunks_v2` plus alias swap (Ch 19).
12. **Do not auto-detect filters with an LLM yet.** A wrong guess ("this is about Kafka") removes the right answer from the candidate set and looks like missing documentation. If you try it in Ch 15, make "no filter" the fallback and measure it separately from the oracle filter.

---

## 6. Common mistakes

1. **Post-filtering in Java** (`hits.stream().filter(...)`). It works in a demo and returns almost nothing in production. Test it once, as above.
2. **Filtering only one leg of hybrid search.** The most common hybrid-search leak.
3. **Using a `text` field for a filter.** Analysis splits `spring-boot` into tokens, and an exact match then behaves unpredictably. Filter fields are `keyword`.
4. **Treating versions as numbers or doing range queries on version strings.** `"10.0" < "9.0"` as text. Use equality only, or add a separate numeric field later if you truly need ranges.
5. **A free-text `doc_type`.** `howto`, `how-to` and `How-To` become three values. Use the enum.
6. **Building the filter by string concatenation** (`"product:" + userInput`). Use `terms` with values, never client text inside a query-language string.
7. **Validating against a hard-coded list.** It silently rots when you add a product. Validate against facets.
8. **Letting an empty filter result call the LLM.** With zero chunks the model may invent an answer. Return a clear "no match" instead (Ch 13 formalises refusal).
9. **Changing the unfiltered path by accident** (new `must` clause, new `_source` rules). The unfiltered regression row in the report exists to catch this.
10. **Reporting an oracle-filter gain as "the system is smarter".** Say what it measures.

---

## 7. Checkpoint

**Questions** (answer in 2–3 sentences each, in your own words):

1. Why does post-filtering return fewer than `k` results even when enough matching chunks exist? Use the Kafka and Spring Boot example.
2. In hybrid search with RRF, what exactly leaks if you put the filter only on the BM25 leg, and which test in this chapter would catch it?
3. Why is `version` a `keyword` string, and what goes wrong with `4.10` vs `4.1` as numbers?
4. Why are user-supplied `filters` a relevance feature but not a security feature? Where will the security filter come from in Ch 22, and how does `ChunkQueryBuilder` already leave room for it?
5. Your golden-set report shows hit-rate rising from X to Y for filtered questions. What must you say next to that number to be honest, and what other row must you check?

**Exercise (about 30–40 minutes): feel version duplication.**

1. Add a second Kafka docs version to `manifest.yaml` and `fetch-docs.sh` (for example the previous numeric folder in `kafka-site`), ingest it, and give it its own `version` value.
2. Ask the same Kafka question three times: no `version` filter, `version: [4.0]`, and `version: [<older>]`. Count how many of the top 5 chunks are near-duplicates across versions in the unfiltered case.
3. Write five lines in your ADR: what the default version policy should be, and how `/facets` and `/ask` should behave (for example: a `latest` flag in the manifest, or "if none given, restrict to the newest version per product").

---

## 8. Interview and portfolio angle

**90-second story.** "My RAG assistant covers five products, and some topics overlap, like probes in both Kubernetes and Spring Boot. I added metadata filters on product, version and doc type. The important decision was *where* to filter. Filtering after the vector search starves results, because the top ten can all be from the wrong product. So I use Elasticsearch's kNN pre-filter and `bool.filter` on BM25, and I attach the same filter to both legs of the hybrid search, because filtering only one leg lets the other leg leak other products. I proved it with an integration test that builds an adversarial dataset where the query is closest to the wrong product. I validate filter values against facets read from the index, so a typo is a 400 and not a silent empty answer. I measured it on a golden set of overlap pairs, and I report it as an oracle filter, because the caller supplies the product."

**Likely follow-up questions, and the short answer:**

- *"Why not let the LLM pick the filter?"* A wrong guess is a silent recall loss. I would add it later with a no-filter fallback and measure it separately.
- *"Is this access control?"* No. These are caller-chosen relevance filters. Permissions are added server-side from the authenticated user (my Ch 22).
- *"What if two versions of a doc exist?"* Default-version policy, decided in an ADR, plus the version filter.
- *"How would this change at 100× scale?"* Same query shape. I would watch filter selectivity and latency, raise `num_candidates` if narrow filters hurt recall, and backfill metadata with update-by-query instead of re-embedding.

**README additions** (copy and adjust):

```markdown
### Filtering

`POST /ask` accepts optional filters. OR inside a field, AND across fields.

    curl -s localhost:8080/ask -H 'Content-Type: application/json' -d '{
      "question": "How do I configure liveness and readiness probes?",
      "filters": { "product": ["kubernetes"], "docType": ["how-to"] }
    }'

`GET /facets` lists the valid values with chunk counts. Unknown values return `400`.

Filters are applied *inside* the kNN search (pre-filter) and inside the BM25 query, on both legs of hybrid search.
Why: post-filtering returns too few results. See `docs/adr/NNN-metadata-filtering.md` and the test
`FilteredSearchIT.postFilteringStarvesResultsButPreFilteringDoesNot`.

Evaluation: see `eval/reports/ch12.md` (oracle filter, filtered subset).
```

**Public-repo reminder:** the synthetic test data is yours and safe to commit. Never commit Elasticsearch documentation text, chunks or embeddings, and keep your Elasticsearch golden questions out of anything public (`curriculum.md` section 3.2).

---

## 9. Summary

- Filters narrow search by metadata (`product`, `version`, `doc_type`), stored as lowercase `keyword` fields filled from `manifest.yaml` rules, never from an LLM.
- **Pre-filter** (inside kNN and `bool.filter`) returns `k` matching results; **post-filter** starves results. A test proves the difference.
- In hybrid search, the same filter goes on **both** legs, or the unfiltered leg leaks other products.
- Facets from the index power `GET /facets` and an allow-list that turns typos into clear `400` errors; empty results skip the LLM call.
- Measure honestly: unfiltered regression row, filtered on/off rows, "oracle filter" wording, and zero tolerance for leakage.

**Next chapter (13): Grounded answers, citations and "I don't know".** You will make the assistant cite numbered sources that link to `source_url`, and refuse when the evidence is weak. Filters make this more interesting: a narrow filter can leave only weak chunks, and RRF scores are not directly comparable to cosine scores, so the refusal threshold needs care.

---

## 10. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 12 — Metadata filters
- Done: version and doc_type added via manifest rules (DocTypeClassifier, closed enum) and an additive mapping update; SearchFilter + ChunkQueryBuilder apply the same filter in kNN pre-filter and BM25 (and both RRF legs); /facets, FilterValidator (400 on unknown values), no-hit short-circuit before the LLM; FilteredSearchIT proves no leakage and no starvation; golden set extended with filtered overlap pairs; tag ch12.
- Decided: keyword lowercase fields, version compared as a string by equality; values from deterministic manifest rules, not an LLM; user filters are relevance only, permissions stay server-side (serverClauses seam for Ch 22); retrieval query built with Elasticsearch JSON (jakarta.json) [edit if you kept the Spring AI VectorStore].
- Next / open: Ch 13 citations and refusal (RRF score vs refusal threshold with narrow filters); default-version policy before a second version is indexed; include the filter in the Ch 20 cache key; confirm Elasticsearch RRF licence behaviour in your test cluster if the RRF test was skipped.
```
