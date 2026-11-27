# Chapter 10: Golden Test Set and Hit-Rate Evaluation

**Estimated time:** 5 hours (split into two sessions: about 2 hours for the question set and metrics, about 3 hours for the runner, tests and baseline report)

**Prerequisites:**
- Chapter 7 (chunker) and Chapter 8 (chunks embedded and indexed into `chunks` alias, with `product` and `doc_id` fields)
- Chapter 9 (a working vector retrieval method; this chapter assumes it exists as a Java class, and Section 6 shows the one adapter you need)
- Chapter 6 (`docId` format `product:page` and the starter file list in `data/starter-files.txt`)
- Chapter 2 (cosine similarity, and your "wrong neighbour" examples)

**Versions assumed** (taken from your progress notes; re-check against `docs/versions.md`):
- Java 21
- Spring Boot 4.1.0
- Spring AI 2.0.0 (used only indirectly, through the Chapter 9 retriever)
- Elasticsearch 9.x (exact patch number recorded in `docs/versions.md`)
- SnakeYAML, JUnit 5: versions managed by the Spring Boot dependency BOM (bill of materials, the list of tested library versions Boot ships)

I did not re-check these versions while writing this chapter. The code below uses only stable Java and SnakeYAML APIs, so it should compile on any of these versions.

---

## 1. Goal

After this chapter you can:

1. Write a **golden test set**: a fixed list of questions, each with the document that should answer it.
2. Measure **hit-rate@k** (how often the right document appears in the top k results) and **MRR** (mean reciprocal rank, how high the right document ranks on average).
3. Run the measurement from the command line and save a Markdown report with the list of misses.
4. Record your **baseline number** for vector-only search, which Chapters 11 to 15 will try to beat.

---

## 2. The simple idea

Think of a **weighing scale**. You cannot say "I lost weight" by feeling thinner. You weigh yourself before, change your diet, and weigh yourself again. The golden set is your scale for search: a fixed set of questions with known answers that you run before and after every change.

Without it, "hybrid search is better" is a feeling. With it, "hit-rate@5 went from 0.62 to 0.81 on 52 questions" is a fact you can defend in an interview.

---

## 3. Concepts, step by step

### 3.1 What a golden set is

A **golden set** (also called a gold standard or evaluation set) is a list of pairs:

- a **question** a user might ask, and
- the **document or documents** that should answer it.

It is "golden" because you trust it as the reference answer. You write it by hand, and you do not change it to make the numbers look better.

Each entry in your set has these fields:

| Field | Meaning |
|---|---|
| `id` | Stable identifier, for example `kafka-003`. Never reuse an ID. |
| `question` | The text a user would type. |
| `product` | Which product the question is about (`spring-boot`, `kafka`, ...). Used later for filtered questions in Chapter 12. |
| `type` | Optional label such as `factual`, `how-to`, `messy`. Used later for subsets. |
| `expected_docs` | List of document IDs (`product:page`) that should answer the question. |
| `answerable` | `false` for questions the docs cannot answer. Ignored in Chapter 10, scored in Chapter 13. |

### 3.2 Why we match on document IDs, not chunk IDs

Chapter 7 gave each chunk an ID like `spring-boot:testing/testcontainers#3`. If you change the chunk size, that ID changes. Your golden set would break every time you tune the chunker.

A **document ID** (`spring-boot:testing/testcontainers`) stays the same unless the source file moves. So the golden set answers the question "did we find the right *page*?", which is the question a user cares about. Chunk-level accuracy is a later refinement.

### 3.3 Hit-rate@k

**Hit-rate@k** answers: for what fraction of questions does at least one expected document appear in the top k results?

Example with three questions and k = 2:

| Question | Expected | Top 2 documents | Hit? |
|---|---|---|---|
| Q1 | `kafka:design` | `kafka:design`, `kafka:ops` | yes |
| Q2 | `spring-boot:actuator/endpoints` | `kafka:quickstart`, `kubernetes:...` | no |
| Q3 | `kubernetes:...probes` | `kubernetes:...probes`, `spring-boot:...` | yes |

Hit-rate@2 = 2 / 3 = 0.667.

Analogy: you are a librarian. A patron asks a question, and you hand them the top five books from the shelf. Hit-rate@5 asks, "How often was the right book in the pile you handed over?"

### 3.4 MRR (mean reciprocal rank)

Hit-rate ignores *where* the right document appears. Being first and being fifth both count as a hit. **MRR** rewards higher ranks.

For one question, the **reciprocal rank** (RR) is `1 / position` of the first correct document, or 0 if none appears in the top k:

- correct document at position 1 → RR = 1.0
- at position 2 → RR = 0.5
- at position 3 → RR = 0.333
- not in top k → RR = 0

MRR is the average RR over all questions.

Worked example: three questions with RR values 1.0, 0.5 and 0. MRR = (1.0 + 0.5 + 0) / 3 = 0.5.

Why both metrics? Hit-rate tells you whether the answer is findable at all. MRR tells you whether the reranker in Chapter 14 has anything useful to reorder.

### 3.5 Documents, not chunks: the dedupe step

Chunk search returns chunks, not documents. A single long page can fill all five result slots with five chunks from the same page. If you count five chunks, you may see only one document, and the other four slots are wasted.

So the evaluator does this:

1. Ask the retriever for **20 chunks** (more than k, so there is room).
2. Walk the list in rank order and keep the **first occurrence** of each `docId`. The result is an ordered list of **distinct documents**.
3. Take the first k distinct documents for hit-rate@k and MRR.

This makes k mean "k distinct pages", which matches how the golden set is written.

### 3.6 How big does the set need to be? (noise)

Suppose hit-rate@5 is 0.80 on 50 questions. The standard error of a proportion is about `sqrt(p × (1 − p) / n)`:

`sqrt(0.80 × 0.20 / 50) ≈ 0.057`

A 95% confidence interval is roughly ±1.96 × 0.057 ≈ ±0.11. So with 50 questions, a difference of 5 to 8 points is probably noise. One question moves the score by 2 points.

Consequences:
- Do not celebrate a 3-point gain.
- 40 to 60 questions is enough to see real effects (10 points or more). Chapter 15 adds a "messy question" subset for finer checks.
- Report the number of questions next to every score.

### 3.7 Mean latency

Latency is the time for the retriever to return. You measure it in milliseconds per question and report the average. The first request is slow because of connection setup and JVM warm-up, so the runner in Section 6 ignores nothing and reports everything; run it twice and report the second run. Percentiles (p50, p95) are a good next step, but averages are enough for now.

---

## 4. Mermaid diagrams

### 4.1 The evaluation flow

```mermaid
sequenceDiagram
    autonumber
    participant CLI as EvalCommand (Spring Boot)
    participant Loader as GoldenSetLoader
    participant Retriever as ChunkRetriever (Ch 9)
    participant Metrics as RetrievalMetrics
    participant Report as EvalReportWriter

    CLI->>Loader: load eval/golden-set.yaml
    Loader-->>CLI: List of GoldenQuestion (validated)
    loop for each answerable question
        CLI->>Retriever: search(question, 20 chunks)
        Retriever-->>CLI: ranked chunk hits
        CLI->>Metrics: distinct docIds, hit@k, RR@k
        Metrics-->>CLI: per-question result
    end
    CLI->>Report: summary + misses
    Report-->>CLI: eval/reports/vector-only-k5.md
```

### 4.2 What "hit" and "reciprocal rank" mean

```mermaid
flowchart LR
    Q["Question"] --> R["Top 20 chunks<br/>(ranked)"]
    R --> D["Keep first chunk per docId<br/>(distinct documents, in order)"]
    D --> K{"Expected doc in<br/>first k documents?"}
    K -- yes --> H["hit = 1<br/>RR = 1 / position"]
    K -- no --> M["hit = 0<br/>RR = 0"]
```

---

## 5. Hands-on

### Step 1: Confirm the starter corpus is indexed

Run the Chapter 8 ingestion command and check that Elasticsearch has documents. Your exact command comes from Chapter 8; this is the shape:

```bash
docker compose up -d elasticsearch
curl -s "localhost:9200/chunks/_count?pretty"
```

Expected output (your count will differ):

```json
{
  "count" : 1234,
  "_shards" : { "total" : 1, "successful" : 1, "skipped" : 0, "failed" : 0 }
}
```

If the count is 0, fix Chapter 8 first. The golden set cannot measure an empty index.

### Step 2: List the real document IDs

Use the IDs your loader produced in Chapter 6, not guesses. Check the list of unique `doc_id` values in the index:

```bash
curl -s -H 'Content-Type: application/json' "localhost:9200/chunks/_search?size=0" -d '{
  "aggs": { "docs": { "terms": { "field": "doc_id", "size": 200 } } }
}' | python3 -m json.tool | grep '"key"'
```

Keep this output in a scratch file. You will copy IDs from it when you write the golden set.

### Step 3: Write the golden set

Create `eval/golden-set.yaml`. The example below has 10 entries. Your real file needs **40 to 60** entries, with about 8 to 10 per product (Spring Boot, Spring AI, Kafka, Elasticsearch, Kubernetes).

Rules for writing it:
- Write the questions the way a developer would type them. Do not copy sentences from the docs.
- Write each question **before** you run any search and before you look at results.
- Use the IDs from Step 2. Entries marked `# verify` are illustrative paths: check them against the index.

```yaml
# eval/golden-set.yaml
# Frozen after baseline (Ch 10). Changes after this point are versioned:
# bump `version` and note the reason in a comment.
version: 1
questions:
  - id: spring-boot-001
    question: "How do I run integration tests against a real database in a container?"
    product: spring-boot
    type: how-to
    expected_docs: ["spring-boot:testing/testcontainers"]

  - id: spring-boot-002
    question: "Which Actuator endpoints can I expose over HTTP?"
    product: spring-boot
    type: factual
    expected_docs: ["spring-boot:actuator/endpoints"]

  - id: spring-ai-001
    question: "How do I call a chat model from a Spring Boot service?"
    product: spring-ai
    type: how-to
    expected_docs: ["spring-ai:getting-started"]

  - id: kafka-001
    question: "What is a consumer group and why would I use one?"
    product: kafka
    type: factual
    expected_docs: ["kafka:introduction"]

  - id: kafka-002
    question: "How does Kafka keep message order inside a partition?"
    product: kafka
    type: factual
    expected_docs: ["kafka:design"]        # verify

  - id: kubernetes-001
    question: "What happens when a liveness probe fails?"
    product: kubernetes
    type: factual
    expected_docs: ["kubernetes:<verify in Ch 6 output>"]

  - id: kubernetes-002
    question: "How do I set CPU and memory limits for a container?"
    product: kubernetes
    type: how-to
    expected_docs: ["kubernetes:<verify in Ch 6 output>"]

  - id: elasticsearch-001
    question: "Which field type stores vectors for approximate nearest-neighbour search?"
    product: elasticsearch
    type: factual
    expected_docs: ["elasticsearch:<verify in Ch 6 output>"]

  - id: spring-boot-010
    question: "What is the recipe for sourdough bread?"
    product: none
    type: out-of-scope
    answerable: false                      # skipped in Ch 10, scored in Ch 13
    expected_docs: []
```

Notes on the example:
- `expected_docs` is a list, because some questions have more than one correct page. A question is a hit if **any** listed document appears in the top k.
- A cross-product question such as "How do I use Kafka with Spring Boot?" should list every page that really answers it. Write those lists carefully. They are what Chapter 12's filter tests rely on.
- Elasticsearch entries contain only your own question text and document IDs. That keeps them clear of the license issue in Chapter 3.2 of the curriculum (no Elasticsearch doc text in the repo).

### Step 4: Add the YAML parser

SnakeYAML is the YAML library Spring Boot already uses. Add it without a version if your BOM manages it:

```xml
<!-- pom.xml, inside <dependencies> -->
<dependency>
    <groupId>org.yaml</groupId>
    <artifactId>snakeyaml</artifactId>
</dependency>
```

Check that it resolves and see which version Boot chose:

```bash
./mvnw dependency:tree -Dincludes=org.yaml:snakeyaml
```

If Maven shows no version, add a `<version>` that matches your BOM and record it in `docs/versions.md`.

### Step 5: Create the domain types

Create the package `com.example.ragassistant.eval` (adjust the package name to your project).

```java
package com.example.ragassistant.eval;

import java.util.List;

/** One row of eval/golden-set.yaml. */
public record GoldenQuestion(
        String id,
        String question,
        String product,
        String type,
        List<String> expectedDocs,
        boolean answerable) {
}
```

```java
package com.example.ragassistant.eval;

import java.util.List;

/** The retrieval contract that the evaluator depends on. Chapter 9 provides the implementation. */
public interface ChunkRetriever {

    /** Returns chunk hits in rank order (best first). */
    List<Hit> search(String query, int maxChunks);

    /** One retrieved chunk. docId is "product:page", chunkId is "docId#ordinal". */
    record Hit(String docId, String chunkId, double score) {
    }
}
```

**Why an interface?** The evaluator should not depend on Spring AI or on Elasticsearch details. In Chapter 11 you can plug in hybrid retrieval without changing a line of evaluation code. This is the same idea as a seam in testing.

### Step 6: Load and validate the golden set

```java
package com.example.ragassistant.eval;

import org.yaml.snakeyaml.LoaderOptions;
import org.yaml.snakeyaml.Yaml;
import org.yaml.snakeyaml.constructor.SafeConstructor;

import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

public final class GoldenSetLoader {

    private GoldenSetLoader() {
    }

    @SuppressWarnings("unchecked")
    public static List<GoldenQuestion> load(Path path) throws IOException {
        try (InputStream in = Files.newInputStream(path)) {
            // SafeConstructor: only plain YAML types, no arbitrary class instantiation.
            Yaml yaml = new Yaml(new SafeConstructor(new LoaderOptions()));
            Map<String, Object> root = yaml.load(in);
            List<Map<String, Object>> raw = (List<Map<String, Object>>) root.get("questions");
            if (raw == null) {
                throw new IllegalArgumentException("golden set has no 'questions' list: " + path);
            }

            List<GoldenQuestion> questions = new ArrayList<>();
            for (Map<String, Object> m : raw) {
                questions.add(new GoldenQuestion(
                        required(m, "id"),
                        required(m, "question"),
                        required(m, "product"),
                        String.valueOf(m.getOrDefault("type", "factual")),
                        stringList(m.get("expected_docs")),
                        (Boolean) m.getOrDefault("answerable", Boolean.TRUE)));
            }
            validate(questions);
            return List.copyOf(questions);
        }
    }

    private static String required(Map<String, Object> m, String key) {
        Object v = m.get(key);
        if (v == null || v.toString().isBlank()) {
            throw new IllegalArgumentException("missing '" + key + "' in entry " + m);
        }
        return v.toString();
    }

    private static List<String> stringList(Object v) {
        if (v == null) {
            return List.of();
        }
        return ((List<?>) v).stream().map(Object::toString).toList();
    }

    private static void validate(List<GoldenQuestion> questions) {
        Set<String> ids = new HashSet<>();
        for (GoldenQuestion q : questions) {
            if (!ids.add(q.id())) {
                throw new IllegalArgumentException("duplicate id: " + q.id());
            }
            if (q.answerable() && q.expectedDocs().isEmpty()) {
                throw new IllegalArgumentException(q.id() + ": answerable but expected_docs is empty");
            }
            if (q.expectedDocs().stream().anyMatch(d -> d.contains("<verify"))) {
                throw new IllegalArgumentException(q.id() + ": placeholder still in expected_docs");
            }
        }
    }
}
```

The last check is deliberate. It stops you from running the baseline with an unfinished golden set. This kind of guard is cheap and saves you from a misleading number.

### Step 7: Compute the metrics

```java
package com.example.ragassistant.eval;

import java.util.LinkedHashSet;
import java.util.List;
import java.util.Set;

public final class RetrievalMetrics {

    private RetrievalMetrics() {
    }

    /** Collapse chunk hits (already in rank order) into distinct docIds, keeping first occurrence. */
    public static List<String> distinctDocIds(List<ChunkRetriever.Hit> hits) {
        LinkedHashSet<String> seen = new LinkedHashSet<>();
        for (ChunkRetriever.Hit hit : hits) {
            seen.add(hit.docId());
        }
        return List.copyOf(seen);
    }

    /** True if any expected document is in the first k ranked documents. */
    public static boolean hitAtK(List<String> rankedDocs, Set<String> expected, int k) {
        return rankedDocs.stream().limit(k).anyMatch(expected::contains);
    }

    /** 1 / position of the first expected document within the first k, otherwise 0. */
    public static double reciprocalRankAtK(List<String> rankedDocs, Set<String> expected, int k) {
        int limit = Math.min(k, rankedDocs.size());
        for (int i = 0; i < limit; i++) {
            if (expected.contains(rankedDocs.get(i))) {
                return 1.0 / (i + 1);
            }
        }
        return 0.0;
    }
}
```

### Step 8: Run the evaluation and build the report

```java
package com.example.ragassistant.eval;

import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public final class EvalRunner {

    /** Fetch more chunks than k, so that deduplication by document still leaves k documents. */
    static final int CHUNK_CANDIDATES = 20;

    public record QuestionResult(GoldenQuestion question, List<String> topDocs,
                                 boolean hit, double reciprocalRank, long latencyMs) {
    }

    public record EvalReport(int k, int skipped, List<QuestionResult> results) {

        public double hitRate() {
            if (results.isEmpty()) {
                return 0.0;
            }
            return results.stream().filter(QuestionResult::hit).count() / (double) results.size();
        }

        public double mrr() {
            return results.stream().mapToDouble(QuestionResult::reciprocalRank).average().orElse(0.0);
        }

        public double avgLatencyMs() {
            return results.stream().mapToLong(QuestionResult::latencyMs).average().orElse(0.0);
        }
    }

    private final ChunkRetriever retriever;

    public EvalRunner(ChunkRetriever retriever) {
        this.retriever = retriever;
    }

    public EvalReport run(List<GoldenQuestion> questions, int k) {
        List<QuestionResult> results = new ArrayList<>();
        int skipped = 0;

        for (GoldenQuestion q : questions) {
            if (!q.answerable()) {
                skipped++;
                continue;
            }
            long start = System.nanoTime();
            List<ChunkRetriever.Hit> hits = retriever.search(q.question(), CHUNK_CANDIDATES);
            long latencyMs = (System.nanoTime() - start) / 1_000_000;

            List<String> docs = RetrievalMetrics.distinctDocIds(hits);
            Set<String> expected = Set.copyOf(q.expectedDocs());

            results.add(new QuestionResult(
                    q,
                    docs.stream().limit(k).toList(),
                    RetrievalMetrics.hitAtK(docs, expected, k),
                    RetrievalMetrics.reciprocalRankAtK(docs, expected, k),
                    latencyMs));
        }
        return new EvalReport(k, skipped, results);
    }

    /** Markdown report: summary, then every miss so you can see why it failed. */
    public static String toMarkdown(String label, EvalReport r) {
        StringBuilder sb = new StringBuilder();
        sb.append("# Retrieval evaluation: ").append(label).append("\n\n");
        sb.append(String.format("- Answerable questions scored: %d (skipped as unanswerable: %d)%n",
                r.results().size(), r.skipped()));
        sb.append(String.format("- hit-rate@%d: %.3f%n", r.k(), r.hitRate()));
        sb.append(String.format("- MRR (cut at k=%d): %.3f%n", r.k(), r.mrr()));
        sb.append(String.format("- Average retrieval latency: %.0f ms%n%n", r.avgLatencyMs()));

        sb.append("## Misses\n\n");
        for (QuestionResult q : r.results()) {
            if (!q.hit()) {
                sb.append("- **").append(q.question().id()).append("**: ")
                  .append(q.question().question()).append('\n')
                  .append("  - expected: ").append(String.join(", ", q.question().expectedDocs())).append('\n')
                  .append("  - got: ").append(String.join(", ", q.topDocs())).append('\n');
            }
        }
        return sb.toString();
    }
}
```

Note on `String.format` with `%n`: `%n` gives the platform line separator, which is fine for a local report.

### Step 9: Trigger the run with a Spring Boot command runner

```java
package com.example.ragassistant.eval;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

/**
 * Runs only when started with --eval.enabled=true, so the normal app never runs evaluation.
 */
@Component
@ConditionalOnProperty(name = "eval.enabled", havingValue = "true")
public class EvalCommand implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(EvalCommand.class);

    private final ChunkRetriever retriever;
    private final String goldenSetPath;
    private final int k;
    private final String label;

    public EvalCommand(ChunkRetriever retriever,
                       @Value("${eval.golden-set:eval/golden-set.yaml}") String goldenSetPath,
                       @Value("${eval.k:5}") int k,
                       @Value("${eval.label:vector-only}") String label) {
        this.retriever = retriever;
        this.goldenSetPath = goldenSetPath;
        this.k = k;
        this.label = label;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        List<GoldenQuestion> questions = GoldenSetLoader.load(Path.of(goldenSetPath));
        EvalRunner.EvalReport report = new EvalRunner(retriever).run(questions, k);

        Path out = Path.of("eval", "reports", label + "-k" + k + ".md");
        Files.createDirectories(out.getParent());
        Files.writeString(out, EvalRunner.toMarkdown(label, report));

        log.info("hit-rate@{}={} MRR={} over {} questions; report: {}",
                k, String.format("%.3f", report.hitRate()),
                String.format("%.3f", report.mrr()),
                report.results().size(), out);
    }
}
```

Run it:

```bash
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--eval.enabled=true --eval.label=vector-only --eval.k=5"
```

Expected log line (your numbers will differ; the format is what to check):

```
INFO  EvalCommand : hit-rate@5=0.xyz MRR=0.xyz over 48 questions; report: eval/reports/vector-only-k5.md
```

Open `eval/reports/vector-only-k5.md`. The misses list is the most useful part. Read every miss and label its cause:

| Miss type | What it looks like | Where to fix it (later chapter) |
|---|---|---|
| Chunk did not contain the answer | Right doc in top 20 but not top 5 | Reranking (Ch 14) |
| Right doc not in top 20 at all | Vocabulary mismatch, for example "nearest-neighbour" vs "kNN" | Hybrid search (Ch 11) |
| Question is vague | "How do I start?" | Query rewriting (Ch 15) |
| Golden set is wrong | Expected doc is a weak choice | Fix the golden set and bump `version` |

Label each miss with one of these. This classification is more useful than the single number.

### Step 10: Unit-test the metrics with hand-computed values

Tests catch wrong math before it puts a wrong number in your README.

```java
package com.example.ragassistant.eval;

import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Set;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class RetrievalMetricsTest {

    @Test
    void reciprocalRankIsOneOverPositionOfFirstHit() {
        List<String> ranked = List.of("b", "c", "a", "d");
        assertEquals(1.0 / 3, RetrievalMetrics.reciprocalRankAtK(ranked, Set.of("a"), 5), 1e-9);
    }

    @Test
    void reciprocalRankIsZeroWhenHitIsBeyondK() {
        List<String> ranked = List.of("b", "c", "a", "d");
        assertEquals(0.0, RetrievalMetrics.reciprocalRankAtK(ranked, Set.of("a"), 2), 1e-9);
        assertFalse(RetrievalMetrics.hitAtK(ranked, Set.of("a"), 2));
    }

    @Test
    void hitAtKIsTrueWhenAnyExpectedDocIsWithinK() {
        List<String> ranked = List.of("x", "y", "z");
        assertTrue(RetrievalMetrics.hitAtK(ranked, Set.of("nope", "y"), 2));
    }

    @Test
    void distinctDocIdsKeepsFirstOccurrenceOrder() {
        List<ChunkRetriever.Hit> hits = List.of(
                new ChunkRetriever.Hit("spring-boot:a", "spring-boot:a#1", 0.9),
                new ChunkRetriever.Hit("spring-boot:a", "spring-boot:a#2", 0.8),
                new ChunkRetriever.Hit("kafka:b", "kafka:b#1", 0.7),
                new ChunkRetriever.Hit("spring-boot:a", "spring-boot:a#3", 0.6));
        assertEquals(List.of("spring-boot:a", "kafka:b"), RetrievalMetrics.distinctDocIds(hits));
    }

    @Test
    void meanOfReciprocalRanksMatchesWorkedExample() {
        // RR values from the chapter: 1.0, 0.5, 0.0 -> MRR 0.5
        double mrr = (1.0 + 0.5 + 0.0) / 3;
        assertEquals(0.5, mrr, 1e-9);
    }
}
```

The last test checks arithmetic only. It is a reminder to check your formulas against paper, not a test of the runner. A stronger test would stub `ChunkRetriever` with fixed hits and assert the full `EvalReport`. Add it if you have time:

```java
// Optional: stub retriever returning fixed hits, then assert hitRate() and mrr() on the report.
```

Run the tests:

```bash
./mvnw -Dtest=RetrievalMetricsTest test
```

### Step 11: Write the Ch 9 adapter

Once Chapter 9 gives you a retrieval method, write a small adapter. Only this class touches Chapter 9's code. Adjust the body to match your actual method names.

```java
package com.example.ragassistant.eval;

import org.springframework.stereotype.Component;

import java.util.List;

@Component
class Chapter9RetrieverAdapter implements ChunkRetriever {

    // Inject your Chapter 9 retrieval class here, for example VectorRetriever.

    @Override
    public List<Hit> search(String query, int maxChunks) {
        // Map your Chapter 9 result type to ChunkRetriever.Hit (docId, chunkId, score).
        // Do not change the evaluator; change this adapter.
        throw new UnsupportedOperationException("wire to Chapter 9 retriever");
    }
}
```

Replace the `throw` with a delegation to your Chapter 9 code. If you find that the `docId` is not available on the hit, go back to Chapter 8 and add `doc_id` to the returned fields. Without `docId`, you cannot evaluate.

### Step 12: Record the baseline

1. Run the evaluation twice and keep the second run (the first includes warm-up).
2. Copy the summary numbers into the scoreboard in `curriculum.md` section 10.
3. Commit `eval/golden-set.yaml`, `eval/reports/vector-only-k5.md` and the code. The report contains document IDs and your questions, not Elasticsearch text, so it is safe to commit.
4. Tag the commit `ch10`.

```bash
git add eval/ src/ pom.xml
git commit -m "Ch10: golden set, hit-rate@5 and MRR baseline (vector only)"
git tag ch10
```

---

## 6. Production notes

**Freeze the set, then version it.** The most common way evaluation lies is when people quietly edit the golden set until the score rises. Treat `golden-set.yaml` like a schema: bump `version` and record why whenever you change it. Compare results only within the same version.

**Keep a separate tuning set if you want to tune.** Chapter 15's query rewriter will tempt you to tune prompts against the same questions you report. In real teams, a small "dev" set is used for tuning and a held-out "test" set is used for the reported number. For this project, write 10 extra questions and keep them unseen until Chapter 15.

**Do not measure with the LLM in the loop yet.** This chapter measures retrieval only. Answer quality, which needs an LLM judge or human labels, is a separate problem. Mixing the two makes it impossible to tell which stage caused a change.

**Cost is small, but not zero.** Each run embeds 40 to 60 queries and calls the vector search. That is cheap in both cost and time. If you later add reranking (Ch 14) with a paid API, the same run costs more; record cost per question next to the score, as the scoreboard asks.

**Re-indexing changes chunk IDs, not doc IDs.** This is why the golden set uses documents. Chapter 19 rebuilds the index into `chunks_v2`. If your golden set used chunk IDs, every re-index would invalidate it.

**Beware of documents that share a topic.** "Kafka in Spring Boot" and "Kafka itself" will both match a question about Kafka. Your golden set has to decide which one is "correct". Be explicit in the `expected_docs` list, and say in the `type` or a comment when there are two valid answers.

**Corpus changes break the golden set.** If you update the starter files (Chapter 6) to a new tag, a page may move. Then `expected_docs` points at nothing and hit-rate silently drops. The `<verify>` guard catches placeholders, but not moved pages. Add a check that every expected doc ID exists in the index before the run starts.

**Watch the noise.** With 50 questions, do not trust differences under about 10 points (Section 3.6).

---

## 7. Common mistakes

1. **Writing questions after looking at search results.** Then the set measures your system's taste, not real questions. Write all questions first.
2. **Using the same wording as the docs.** Real users type "how to limit CPU", not "resource quota configuration for containers". Paraphrase on purpose, and include some messy questions.
3. **Matching chunk IDs.** Breaks at the first re-chunk.
4. **Counting chunks instead of documents for k.** One long page can fill all slots. Use distinct documents (Section 3.5).
5. **Dropping unanswerable questions silently.** The runner counts them as skipped and the report shows the number. Keep that visible.
6. **Reporting a score without the question count and k.** "hit-rate 0.8" means nothing. Write "hit-rate@5 = 0.80 on 48 questions".
7. **Believing a 3-point gain.** It is noise at this sample size.
8. **Running the first request only.** Warm-up makes the first latency number too high.
9. **Trusting the math without tests.** Use the unit tests in Step 10.
10. **Letting the golden set include text you copied from Elasticsearch docs.** Keep questions your own, and keep expected docs as IDs only.

---

## 8. Checkpoint

**Questions (answer in your own words):**

1. Why is the golden set matched on document IDs and not chunk IDs? Give one concrete scenario where chunk IDs would break your evaluation.
2. An expected document is ranked 3rd, and k = 5. What are its hit value and reciprocal rank? What if k = 2?
3. Why does the evaluator ask for 20 chunks when k = 5?
4. Hit-rate@5 is 0.70 on 40 questions. Roughly how wide is the 95% confidence range? Is a rise to 0.74 meaningful?
5. Why must you write the golden set before running any search?

**Small exercise:**

Write 5 new questions for Kafka or Kubernetes that you have *not* used before. Add them to a separate file `eval/tuning-set.yaml` (the tuning set from Section 6). Run the evaluator against that file with `--eval.golden-set=eval/tuning-set.yaml --eval.label=tuning`. For each miss, classify the cause using the table in Step 9. Write one sentence per miss on what you would change first.

**Answer key (check after you try):**

1. Re-chunking changes chunk IDs such as `#3` to `#4` or re-numbers them, so every expected value becomes stale.
2. Position 3 means RR = 1/3 ≈ 0.333 and hit = true for k = 5. For k = 2 it is a miss: RR = 0 and hit = false.
3. Chunks from the same document collapse during deduplication, so requesting only 5 could leave fewer than 5 distinct documents.
4. The standard error is about sqrt(0.7 × 0.3 / 40) ≈ 0.072, so the 95% range is about ±0.14. A rise to 0.74 is well within noise.
5. Otherwise you unconsciously write questions your system already answers well, and the score measures your bias.

---

## 9. Interview and portfolio angle

**How to explain it in an interview (about 60 seconds):**

"I built a golden set of about 50 questions, each mapped to the official documentation pages that should answer it. I wrote the questions before I looked at any search results, and I kept them frozen. Then I measured hit-rate at 5 and MRR for plain vector search as a baseline, which was X and Y. Every later change, such as hybrid search and reranking, has to beat that number on the same set. I also classified each miss, so I know which problem to fix next."

**Follow-up questions interviewers ask:**

- "How do you know your questions are representative?" Answer: I did not write them from the index; I wrote them the way a developer would ask. I also keep a separate tuning set so I do not overfit the one I report.
- "How big does a golden set need to be?" Answer: big enough to see the effect size you care about. With about 50 questions I can see roughly 10-point differences. For smaller effects, I would need more questions.
- "Why not use an LLM to grade answers?" Answer: this chapter measures retrieval, which has a clear right answer (the expected document). Answer grading comes later and needs its own labels.

**What to put in the GitHub README:**

```markdown
## Evaluation

A golden set of 52 questions (`eval/golden-set.yaml`) maps developer questions to the
official documentation pages that answer them. The evaluator reports hit-rate@5 and MRR.

| Configuration       | Questions | hit-rate@5 | MRR   | Avg latency |
|---------------------|-----------|------------|-------|-------------|
| Vector only (baseline) | 52     | 0.xx       | 0.xx  | xx ms       |

Run it with: `./mvnw spring-boot:run -Dspring-boot.run.arguments="--eval.enabled=true"`
```

Fill the placeholders with your real numbers. Do not publish a number you have not run.

---

## 10. Summary

- A **golden set** is a frozen list of questions, each mapped to the documents that should answer it. It is your scale for search quality.
- **Hit-rate@k** asks whether the right document is in the top k. **MRR** asks how high it ranks.
- Measure **documents, not chunks**, so that re-chunking and re-indexing do not break your evaluation.
- With about 50 questions, differences under roughly 10 points are noise. Report the question count and k with every number.
- Read every miss and classify its cause. That tells you which of Chapters 11 to 15 to build next.

**Next chapter (Chapter 11, Hybrid search):** You will add keyword (BM25) search next to vector search and combine the two with Reciprocal Rank Fusion. The question is simple: does the number on this chapter's scoreboard go up?

---

## 11. Progress note (paste into curriculum.md section 9)

```markdown
### Ch 10 — Golden test set and hit-rate evaluation
- Done: eval/golden-set.yaml (40-60 questions, frozen as version 1); GoldenSetLoader with validation; RetrievalMetrics (hit@k, RR@k over distinct docs) with unit tests; EvalCommand writes eval/reports/vector-only-k5.md; baseline recorded; tag ch10.
- Decided: match on docId (product:page), not chunkId; retrieve 20 chunks, dedupe to distinct docs, k in documents; ChunkRetriever interface isolates eval from Spring AI and Elasticsearch; separate tuning set kept unseen until Ch 15.
- Next / open: Ch 11 hybrid (RRF) must beat the baseline on the same golden set; confirm Elasticsearch licence tier for RRF before Ch 11; add a check that expected doc IDs exist in the index.
```
