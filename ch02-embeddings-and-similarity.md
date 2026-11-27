# Chapter 2: Embeddings and Similarity from Zero

**Estimated time:** 4 hours (Session A: about 2h concepts and toy math. Session B: about 2h hands-on with the real embedding API, tests, and notes)
**Prerequisites:** Chapter 1 (tokens, context window, and why an LLM needs pasted context). Java 21 and Maven or Gradle. An OpenAI API key, or a local Ollama install (see the fallback in Step 2). Expected cost of the hands-on: well under $0.01.

**Versions assumed:** Java 21. The Spring Boot and Spring AI versions must match Chapter 1. The Chapter 1 progress note records **Spring Boot 4.1.0 and Spring AI 2.0.0**, so use those values in `pom.xml` rather than the 3.5 / 1.0 values shown in the examples below, and check every class and method name against the Spring AI reference for that version before you rely on it. The OpenAI model is `text-embedding-3-small` (1536 dimensions). Chapter 4 pins exact versions in `docs/versions.md`.

---

## 1. Goal

After this chapter you can:

- Explain what an **embedding** is, in plain language, to a colleague who has never heard the word.
- Compute **cosine similarity** by hand for two small vectors, and in Java.
- Call Spring AI's `EmbeddingModel`, embed a list of sentences, and rank them against a query.
- Find a **"wrong neighbour"** result and explain why it happened. This is the skill that lets you debug retrieval later.

---

## 2. The simple idea

Think of a huge map where every sentence gets a pin. Sentences with similar meaning get pins close together, and unrelated sentences land far apart. An embedding is the pin's coordinates. The map has hundreds or thousands of dimensions instead of two, because meaning has many aspects at once (topic, tone, who is acting, and so on). Searching by meaning then becomes: turn the question into a pin, find the nearest pins.

---

## 3. Concepts, step by step

### 3.1 The problem: computers match characters, not meaning

Suppose a user asks: *"How do I restart a failing pod?"* A keyword search looks for the words "restart", "failing", and "pod". It will miss a sentence like *"Kubernetes recreates a container whose health check keeps failing."* That sentence has the right meaning and none of the same words.

We want a search that compares **meaning**. The problem is that a computer only handles numbers. So we need a way to turn text into numbers where **similar meaning produces similar numbers**. That is an embedding.

### 3.2 What an embedding is

An **embedding** is a list of numbers (a **vector**) that represents a piece of text. A neural network called an **embedding model** produces it. You send in text and get back something like this:

```
"Kubernetes restarts a pod when its liveness probe fails"
  →  [0.021, -0.013, 0.087, 0.004, ..., -0.052]   (1536 numbers)
```

Terms used here:

- **Vector**: an ordered list of numbers. Think of it as an arrow from the origin (zero point) to a point in space.
- **Dimension**: how many numbers are in the list. `text-embedding-3-small` produces 1536 dimensions. Each dimension is not labelled with a human meaning. The model learns them during training.
- **Embedding model**: a separate model from the chat model. It does not write text. It only maps text to a vector. Examples: OpenAI `text-embedding-3-small`, Ollama `nomic-embed-text`.

The numbers mean nothing one at a time. What matters is the **relationship between vectors**.

### 3.3 Similarity means "points in the same direction"

Two vectors are similar when they point in roughly the same direction. Picture two arrows from the origin. If they point nearly the same way, the sentences mean nearly the same thing.

The standard measure is **cosine similarity**. It returns the cosine of the angle between two vectors:

- **1.0**: same direction (very similar meaning)
- **0.0**: at right angles (unrelated)
- **-1.0**: opposite direction (rare in practice for text embeddings)

Why cosine and not distance? Cosine ignores vector **length**. A long sentence and a short sentence about the same topic can produce vectors of different lengths but the same direction. Cosine says they are similar. Plain distance would say they are far apart.

### 3.4 The formula, by hand

For vectors **a** and **b**:

```
cosine(a, b) = (a · b) / (|a| × |b|)
```

- **a · b** (dot product): multiply matching positions and add. `(a1×b1) + (a2×b2) + ...`
- **|a|** (length or norm): `sqrt(a1² + a2² + ...)`

Let's do it with 2D vectors so you can see every step. These numbers are made up for teaching:

```
cat = (0.9, 0.1)
dog = (0.8, 0.3)
car = (0.1, 0.9)
```

**cat vs dog**

- Dot product: `0.9×0.8 + 0.1×0.3 = 0.72 + 0.03 = 0.75`
- |cat| = `sqrt(0.81 + 0.01) = sqrt(0.82) ≈ 0.9055`
- |dog| = `sqrt(0.64 + 0.09) = sqrt(0.73) ≈ 0.8544`
- cosine = `0.75 / (0.9055 × 0.8544) = 0.75 / 0.7737 ≈ 0.969`

**cat vs car**

- Dot product: `0.9×0.1 + 0.1×0.9 = 0.09 + 0.09 = 0.18`
- |car| = `sqrt(0.01 + 0.81) = sqrt(0.82) ≈ 0.9055`
- cosine = `0.18 / (0.9055 × 0.9055) = 0.18 / 0.82 ≈ 0.220`

So cat is close to dog (0.97) and far from car (0.22). The same arithmetic works for 1536 dimensions. The computer just does more multiplications.

### 3.5 Normalization (a shortcut you will meet later)

If every vector is scaled to length 1 (a **unit vector**), then the cosine equals the plain dot product, which is faster. Many vector databases store normalized vectors for this reason. OpenAI's embedding vectors are reported to be normalized to length 1 (verify this if you rely on it). Your code should compute the full cosine anyway. That way you don't depend on an assumption you have not checked.

### 3.6 Ranking: the core retrieval loop

Retrieval in its simplest form is:

1. Embed every stored sentence once, and save the vectors.
2. When a query arrives, embed the query.
3. Compute cosine(query, each stored vector).
4. Sort by score, highest first, and keep the top *k* (for example *k* = 5).

Steps 1 and 2 are what you pay for. Step 3 is what you do on every search. Chapter 3 covers how real systems make step 4 fast when there are millions of vectors. For ten sentences, a loop is fine.

### 3.7 What embeddings capture, and what they do not

Embeddings capture **topic and meaning in context**. They are weaker at:

- **Exact identifiers.** `PT5M`, `v3.5.2`, and `ERR_4031` are hard to match by meaning. Keyword search is often better for these. This is why Chapter 11 adds BM25 (keyword scoring) and hybrid search.
- **Negation.** "The pod is healthy" and "The pod is not healthy" can sit close together.
- **Ambiguous words.** "bank" (money) and "bank" (river edge) get pulled toward whatever context surrounds them. A short sentence with an ambiguous word can land in the wrong neighbourhood.
- **Facts.** An embedding does not know that a sentence is true. It only knows what it looks like.

These weak spots produce the **wrong neighbour** results you will see in the hands-on.

### 3.8 Where Spring AI fits

Spring AI gives you an `EmbeddingModel` interface. Your code calls `embed(...)`. The implementation calls OpenAI, Ollama, or another provider. Swapping providers is a configuration change, not a rewrite. The relevant methods in the 1.x API are:

- `float[] embed(String text)`: one text → one vector.
- `List<float[]> embed(List<String> texts)`: many texts → many vectors, in one call. Use this in production code. It is cheaper and faster than looping.

Confirm these signatures against your Spring AI version before you rely on them.

---

## 4. Mermaid diagrams

### 4.1 From text to a ranked answer

```mermaid
flowchart LR
  Q["Query text<br/>'How do I restart a failing pod?'"] --> EM1["Embedding model"]
  S["10 stored sentences"] --> EM2["Embedding model<br/>(once, at ingest time)"]
  EM1 --> QV["Query vector<br/>1536 numbers"]
  EM2 --> SV["Sentence vectors<br/>10 × 1536 numbers"]
  QV --> COS["Cosine similarity<br/>for each sentence"]
  SV --> COS
  COS --> SORT["Sort by score,<br/>highest first"]
  SORT --> TOP["Top-k results"]
```

### 4.2 Sequence: what happens on one search

```mermaid
sequenceDiagram
  participant App as Your code
  participant EM as EmbeddingModel (Spring AI)
  participant API as Provider API (OpenAI)
  App->>EM: embed(List of 10 sentences)
  EM->>API: POST /embeddings (batch)
  API-->>EM: 10 vectors
  EM-->>App: List float[]
  Note over App: Store vectors (kept in memory in this chapter)
  App->>EM: embed(query)
  EM->>API: POST /embeddings
  API-->>EM: 1 vector
  EM-->>App: float[]
  App->>App: cosine(query, each) → sort → top-k
```

---

## 5. Hands-on

### Step 1: Create the project

Create a Spring Boot project with Java 21, using the Spring Boot version from Chapter 1. Use the Spring Initializr or your own `pom.xml`. The only dependency you need is the Spring AI OpenAI starter. Web is not needed, so the app runs and exits.

`pom.xml` (relevant parts, using the versions assumed in the header; replace them with your Chapter 1 versions):

```xml
<properties>
  <java.version>21</java.version>
  <spring-ai.version>2.0.0</spring-ai.version>
</properties>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.ai</groupId>
      <artifactId>spring-ai-bom</artifactId>
      <version>${spring-ai.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
  </dependency>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
  </dependency>
</dependencies>
```

Also set the parent `spring-boot-starter-parent` to the Spring Boot version from Chapter 1.

### Step 2: Configure the provider

Set your key in the environment, then configure `application.yml`:

```bash
export OPENAI_API_KEY=sk-...your-key...
```

`src/main/resources/application.yml`:

```yaml
spring:
  main:
    web-application-type: none
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}
      embedding:
        options:
          model: text-embedding-3-small
```

**Fallback without a paid key (local Ollama):** install Ollama, run `ollama pull nomic-embed-text`, add the `spring-ai-starter-model-ollama` dependency instead, and configure `spring.ai.ollama.embedding.options.model: nomic-embed-text`. The Java code in this chapter does not change. Vectors from `nomic-embed-text` have 768 dimensions, so the numbers you see will differ.

### Step 3: Write the similarity math (no Spring, pure Java)

Create `src/main/java/com/example/rag/ch02/Similarity.java`:

```java
package com.example.rag.ch02;

/**
 * Plain vector math. No framework, no API calls.
 * Each method is small on purpose so you can check it by hand.
 */
public final class Similarity {

    private Similarity() {}

    /** Dot product: multiply matching positions and add. */
    public static double dot(float[] a, float[] b) {
        requireSameLength(a, b);
        double sum = 0.0;
        for (int i = 0; i < a.length; i++) {
            sum += (double) a[i] * b[i];
        }
        return sum;
    }

    /** Length of a vector: sqrt(a1² + a2² + ...). */
    public static double norm(float[] v) {
        return Math.sqrt(dot(v, v));
    }

    /**
     * Cosine similarity: dot(a, b) / (|a| * |b|).
     * Ranges from -1 to 1 for real vectors. Returns 0 if either vector is all zeros.
     */
    public static double cosine(float[] a, float[] b) {
        double denominator = norm(a) * norm(b);
        if (denominator == 0.0) {
            return 0.0;
        }
        return dot(a, b) / denominator;
    }

    private static void requireSameLength(float[] a, float[] b) {
        if (a.length != b.length) {
            throw new IllegalArgumentException(
                "Vectors must have the same dimension: " + a.length + " vs " + b.length);
        }
    }
}
```

Now a unit test that checks your hand calculation. Create `src/test/java/com/example/rag/ch02/SimilarityTest.java`:

```java
package com.example.rag.ch02;

import org.junit.jupiter.api.Test;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.data.Offset.offset;

class SimilarityTest {

    private static final float[] CAT = {0.9f, 0.1f};
    private static final float[] DOG = {0.8f, 0.3f};
    private static final float[] CAR = {0.1f, 0.9f};

    @Test
    void catIsCloseToDog() {
        // Hand calculation in section 3.4 gives about 0.969
        assertThat(Similarity.cosine(CAT, DOG)).isCloseTo(0.969, offset(0.001));
    }

    @Test
    void catIsFarFromCar() {
        // Hand calculation gives about 0.220
        assertThat(Similarity.cosine(CAT, CAR)).isCloseTo(0.220, offset(0.001));
    }

    @Test
    void identicalVectorsScoreOne() {
        assertThat(Similarity.cosine(CAT, CAT)).isCloseTo(1.0, offset(1e-6));
    }

    @Test
    void lengthDoesNotChangeCosine() {
        // Same direction, twice as long: cosine must still be 1.0
        float[] doubled = {1.8f, 0.2f};
        assertThat(Similarity.cosine(CAT, doubled)).isCloseTo(1.0, offset(1e-6));
    }
}
```

Run `mvn test`. All four tests should pass. If the first two fail, recheck your arithmetic against section 3.4, not the code.

### Step 4: Embed sentences and rank them

Create `src/main/java/com/example/rag/ch02/EmbeddingDemo.java`. The sentences come from the developer docs domain. The last sentence, about the river bank, is there for the ambiguity test.

```java
package com.example.rag.ch02;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

import java.util.Comparator;
import java.util.List;
import java.util.Locale;
import java.util.stream.IntStream;

@Component
public class EmbeddingDemo implements CommandLineRunner {

    private static final List<String> SENTENCES = List.of(
        "Kafka consumers track their position with offsets.",                              // 0
        "A Kafka consumer group shares topic partitions among its members.",               // 1
        "Spring Boot auto-configures a DataSource from application properties.",            // 2
        "Kubernetes restarts a container when its liveness probe fails.",                  // 3
        "Liveness probes tell Kubernetes whether a container is still alive.",             // 4
        "Elasticsearch stores documents in indices that are split into shards.",            // 5
        "A dense_vector field holds embeddings for approximate nearest neighbour search.", // 6
        "Redis keeps its data in memory for very fast reads.",                             // 7
        "Spring AI lets you swap chat and embedding providers behind common interfaces.",  // 8
        "We had a picnic on the river bank and watched the ducks."                         // 9 (ambiguity test)
    );

    private static final String QUERY = "How do I restart a failing pod?";

    private final EmbeddingModel embeddingModel;

    public EmbeddingDemo(EmbeddingModel embeddingModel) {
        this.embeddingModel = embeddingModel;
    }

    @Override
    public void run(String... args) {
        // One batched call for all stored sentences (cheaper than one call per sentence).
        List<float[]> sentenceVectors = embeddingModel.embed(SENTENCES);
        // One call for the query.
        float[] queryVector = embeddingModel.embed(QUERY);

        System.out.printf("Model dimension: %d%n", queryVector.length);
        System.out.printf("First 5 numbers of query vector: %s%n%n", preview(queryVector));

        record Scored(int index, double score) {}

        List<Scored> ranked = IntStream.range(0, SENTENCES.size())
            .mapToObj(i -> new Scored(i, Similarity.cosine(queryVector, sentenceVectors.get(i))))
            .sorted(Comparator.comparingDouble(Scored::score).reversed())
            .toList();

        System.out.println("Query: " + QUERY);
        System.out.println("Rank  Score   Sentence");
        int rank = 1;
        for (Scored s : ranked) {
            System.out.printf(Locale.ROOT, "%4d  %.3f   %s%n", rank++, s.score(), SENTENCES.get(s.index()));
        }
    }

    private static String preview(float[] v) {
        StringBuilder sb = new StringBuilder("[");
        for (int i = 0; i < 5; i++) {
            if (i > 0) sb.append(", ");
            sb.append(String.format(Locale.ROOT, "%.4f", v[i]));
        }
        return sb.append(", ...]").toString();
    }
}
```

Run it:

```bash
mvn spring-boot:run
```

### Step 5: Read the output

Expected shape of the output (the exact scores vary by model and version, so your numbers will differ):

```
Model dimension: 1536
First 5 numbers of query vector: [0.0213, -0.0131, 0.0872, 0.0041, -0.0519, ...]

Query: How do I restart a failing pod?
Rank  Score   Sentence
   1  0.5xx   Kubernetes restarts a container when its liveness probe fails.
   2  0.4xx   Liveness probes tell Kubernetes whether a container is still alive.
   3  0.2xx   ...
   ...
  10  0.0xx   We had a picnic on the river bank and watched the ducks.
```

Check these things:

- The dimension is 1536 for `text-embedding-3-small`, or 768 for `nomic-embed-text`.
- The two Kubernetes sentences are at the top. That is the correct behaviour.
- The Kafka and Spring sentences sit in the middle.
- The picnic sentence sits at the bottom. Good.
- Scores come out much lower than 1.0 even for good matches. Do not expect 0.99 for a relevant result. What matters is the **order**. Text embeddings tend to produce scores in a narrow band, so a threshold chosen by eye is fragile. Chapter 13 handles this.

### Step 6: Find a wrong neighbour (the important exercise)

Change the query to a short ambiguous one, for example `"Where can I open a bank account?"`, and add one sentence to the list: `"The bank approved my mortgage application last week."`. Run again.

Then look at the ranking. Ask yourself:

1. Did the money sentence land above the river sentence? It probably did, because "account" and "mortgage" push the meaning toward finance. Try the query `"Where do ducks gather near water?"` and see how the picnic sentence moves up.
2. Find a query where a result ranks high but is **not** the answer you wanted. Write down the query, the wrong top result, and your explanation in one sentence. This is a wrong neighbour, and you will meet many more in Chapter 10.

Write your findings as a short comment block in the demo class. You will use them in the golden test set later.

---

## 6. Production notes

**1. Every vector comes from one specific model.** Vectors from different models are not comparable, even if they have the same number of dimensions. If you change the embedding model, you must re-embed **every** stored chunk. This is the most expensive mistake in RAG, and Chapter 19 (Spring Batch full re-indexing) exists because of it. In production, store the model name and version with every vector, so you can tell which ones are stale.

**2. Query and document must use the same model.** A common bug: documents are embedded with one model in the ingestion job, and the query path reads a different config. Always read the model name from one shared configuration property.

**3. Batch your calls.** Provider APIs have rate limits (requests per minute) and token limits (tokens per request). Use `embed(List<String>)`, send batches of a sensible size (often 100 to 2048 inputs depending on the provider), and add retries with exponential backoff. Chapter 8 covers this in full.

**4. Cost is per token, and it adds up on re-runs.** Embedding is cheaper than chat, but re-embedding 50,000 chunks every night is not free. Cache embeddings by content hash, so unchanged text is never sent twice. Chapter 17 uses this.

**5. Sending text to a provider is a data decision.** Your documents leave your network when you embed them with a hosted API. The developer docs in this project are public, so that is fine. Internal company documents need an approved provider, or a local model such as Ollama.

**6. Storage size.** One 1536-dimension float vector is 1536 × 4 bytes ≈ 6 KB before indexing overhead. A million chunks is about 6 GB of raw vectors. This matters when you choose a store in Chapter 3 and when you size Elasticsearch in Chapter 5.

**7. Do not compare scores across models or query types.** A cosine of 0.6 from one model is not the same as 0.6 from another. Thresholds must be measured per model. Chapter 13 shows how.

**8. Brute-force search does not scale.** Our loop computes every similarity. That is O(n) per query. For 10 sentences it takes microseconds. For 5 million chunks it is far too slow, which is why approximate nearest-neighbour indexes (HNSW) exist. Chapter 3 covers them.

---

## 7. Common mistakes

1. **Comparing vectors from two different models**, often after a config change nobody noticed. The results look plausible but are meaningless. Store the model name with each vector.
2. **Using dot product on unnormalized vectors** and getting ranking results that favour long chunks. Use cosine, or confirm that vectors are normalized before using dot product.
3. **Expecting high absolute scores.** Treating 0.45 as "bad" and 0.9 as "good" for every query. Scores are relative within a query and model. Measure before you set thresholds.
4. **Embedding one sentence per API call** in a loop. Slow and expensive. Batch.
5. **Forgetting that embeddings are not facts.** Assuming that the top-ranked sentence is correct because it is similar. Similar is not the same as true.
6. **Embedding raw text with markup.** AsciiDoc or HTML tags add noise to the vector. Clean the text first (Chapter 6).
7. **Mixing `float` and `double` carelessly.** Compute the dot product in `double` as shown, to avoid small rounding errors adding up over 1536 terms.
8. **Trusting one example.** You checked three queries and called the system good. Build the golden set (Chapter 10) before you trust any retrieval setting.

---

## 8. Checkpoint

**Questions (answer in your own words):**

1. In one sentence, what does an embedding model output, and what property must hold for search to work?
2. For the toy vectors `a = (3, 4)` and `b = (6, 8)`, what is the cosine similarity? Why does the answer not depend on the length of the vectors? Show your steps.
3. Why must the query and the stored documents be embedded with the **same** model? What happens if you change the model in production and do not re-embed?
4. Name two kinds of query where embeddings are weaker than keyword search, and give one example each.
5. Why does the ranking loop in Step 4 call `embed(List<String>)` once instead of calling `embed(String)` ten times?

**Exercise (about 60 minutes):**

Extend `EmbeddingDemo` so that it:

- Accepts the query from the command line (`args[0]`) instead of a constant.
- Prints the **top 3** results only.
- Prints a warning line if the top score is below 0.3 ("low confidence: no close match").
- Runs three queries in one execution: one about Kubernetes, one about Kafka, and one deliberately ambiguous query of your choice.

Then write three sentences in `docs/wrong-neighbours.md` describing one case where the top result was wrong and why you think the model chose it.

### Answer key

1. An embedding model outputs a fixed-length vector of numbers for each input text. For search to work, texts with similar meaning must produce vectors that point in similar directions (high cosine), and unrelated texts must point in different directions.
2. Dot product: `3×6 + 4×8 = 18 + 32 = 50`. Lengths: `|a| = sqrt(9 + 16) = 5`, `|b| = sqrt(36 + 64) = 10`. Cosine = `50 / (5 × 10) = 1.0`. The answer does not depend on length because `b` is exactly `2 × a`. Cosine divides out the lengths, so only the direction matters, and both vectors point the same way.
3. Vectors from different models live in different coordinate systems, so their similarity numbers are meaningless when compared. If you change the model without re-embedding every stored chunk, new query vectors are compared against old document vectors and the ranking becomes effectively random.
4. Exact identifiers such as `ERR_4031` or `PT5M` (keyword search matches them exactly, embeddings may not). Negation such as "pod is healthy" vs "pod is not healthy" (embeddings may score them as close). Other valid examples: rare product names, version numbers.
5. One batched call sends one HTTP request instead of ten, which saves network round trips, lowers latency, and reduces the risk of hitting per-request rate limits. The provider also bills per token, so batching does not raise the token cost, but it lowers request overhead.

---

## 9. Interview and portfolio angle

**How to explain this in an interview (about 60 seconds):**

"An embedding turns text into a vector so that similar meanings land close together. To find relevant documents, I embed the question with the same model, compare it to every stored vector with cosine similarity, and keep the top results. I measured it on a small set, and I saw where it fails: exact identifiers and ambiguous short phrases. That is why I plan to add keyword search and an evaluation set."

Interviewers often ask follow-up questions. Be ready for these: why cosine instead of Euclidean distance (length invariance), why you cannot mix models, and why embeddings do not guarantee correctness.

**For the GitHub README (add this section once the code exists):**

> **Embeddings and similarity (Chapter 2).** Hand-implemented cosine similarity with unit tests against hand-computed values. A small ranking demo using Spring AI `EmbeddingModel` over developer-docs sentences, including a documented wrong-neighbour case. Model and dimension are recorded in `docs/versions.md`.

**Portfolio evidence to keep:** the unit test file, the wrong-neighbour notes, and a screenshot of the ranked output. These show that you measured something instead of trusting a demo.

---

## 10. Summary

- An **embedding** is a vector of numbers that represents a text's meaning. Similar meaning means nearby vectors.
- **Cosine similarity** measures the angle between two vectors. It ignores length, and it is the standard measure for text search.
- You can compute it by hand: dot product divided by the product of the two lengths. The Java `Similarity` class does the same thing for 1536 dimensions.
- Retrieval is: embed once at ingest time, embed the query at search time, score everything, sort, keep the top *k*.
- Embeddings capture topic, not truth or exact identifiers. Wrong neighbours are normal, and you find them by testing, not by reading the code.

**Next chapter (Chapter 3: Vector search at scale and the two pipelines):** this chapter's loop compares the query against every vector. That works for 10 sentences but not for millions of chunks. Chapter 3 explains how approximate nearest-neighbour search (HNSW) trades a little accuracy for a lot of speed, why Elasticsearch is a reasonable store for this, and how the ingestion pipeline and the query pipeline fit together. It ends with your first architecture document and an ADR.

---

## 11. Progress note (paste into curriculum.md, section 9)

```
### Ch 2 — Embeddings and similarity from zero
- Done: Hand-computed cosine on toy vectors; Similarity.java with unit tests; EmbeddingDemo ranking 10 sentences via Spring AI EmbeddingModel; wrong-neighbour case documented.
- Decided: Versions must match Ch 1 (Spring Boot 4.1.0, Spring AI 2.0.0 per Ch 1 note); text-embedding-3-small (1536 dims) with Ollama nomic-embed-text (768) as fallback.
- Next / open: Verify EmbeddingModel method signatures and the OpenAI normalization claim against current Spring AI docs; carry wrong-neighbour examples into the Ch 10 golden set.
```
