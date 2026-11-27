# Chapter 7 — Chunking

| | |
|---|---|
| **Chapter** | 7 of 29 (Phase 1: Naive RAG end to end) |
| **Estimated time** | 4 hours: Session A about 2h (concepts and chunker), Session B about 2h (tests, statistics report, checkpoint) |
| **Prerequisites** | Chapters 1–6 finished. You need the parsers and `SourceDocument` from Chapter 6, a Java 21 Maven project from Chapter 4, and the starter docs from Chapter 6. |
| **Builds on** | Ch 6 (`SourceDocument` headings and text), Ch 5 (index fields that will hold chunks), Ch 2 (what an embedding is) |

---

## 1. Goal

After this chapter you can:

- Explain why a whole document is too big and too blurry to search, and why we split it into **chunks**.
- Split a document into chunks by its **headings** first and by **size** second, without breaking code blocks.
- Use **overlap** so an answer that straddles a boundary is still findable.
- Give every chunk a **deterministic ID**, so running the job twice produces the same result.
- Produce a **chunk statistics report** (count, size histogram) and read it to tune the settings.

---

## 2. The simple idea

Think of a cookbook that you need to cut into recipe cards so each card can be filed separately.

- Cut along the **recipe boundaries**, never in the middle of a recipe.
- Write the **recipe title** at the top of every card, so the card still makes sense when it is alone.
- Copy the **last step** onto the start of the next card, in case a recipe spans two cards.
- Every card must **fit the same card box**. Some recipes are longer than one card, so cut those further.

That is chunking. The card box is the size limit, and the title on top is the breadcrumb that we will add to each chunk.

---

## 3. Concepts, step by step

### 3.1 Why we cannot embed a whole document

Recall from Chapter 2: an **embedding** is a list of numbers (a vector) that represents the meaning of a piece of text. Similar meanings give vectors that point in similar directions. Retrieval works by embedding the user's question and finding the stored vectors nearest to it.

Two problems appear when you embed a whole document:

1. **Size limit.** Every embedding model accepts a maximum input length. A full Spring Boot reference page can be far longer than that limit, so the model would cut off the end silently or reject the request.
2. **Blur.** One vector for a 30-page document is an average of 30 topics. A question about "how to set the Actuator health endpoint path" has to compete with the average of everything else in that document.

The fix is to split each document into smaller pieces, **chunks**, and embed each chunk separately. A chunk is one searchable unit: a few paragraphs about one idea.

### 3.2 What a chunk is, concretely

Each chunk carries:

| Field | Meaning | Example |
|---|---|---|
| `chunkId` | Stable unique ID | `spring-boot:actuator/endpoints#4` |
| `docId` | The source page it came from | `spring-boot:actuator/endpoints` |
| `ordinal` | Position inside the document (0, 1, 2…) | `4` |
| `headingPath` | The headings above this text, outermost first | `["Actuator", "Endpoints"]` |
| `text` | The text that will be embedded and shown as context | breadcrumb + body |
| `approxTokens` | Rough size, used for the budget and the report | `238` |

Chapter 8 will add the metadata from Chapter 6 (`product`, `source_url`, `license`) when it indexes the chunk. Chapter 7 keeps the chunker free of those details, so it is easy to test.

### 3.3 Size: characters, tokens and the estimate

Language models count text in **tokens**. A token is a piece of a word. Common English words are usually one token; long or unusual words, code, and non-English text often take more than one token per word.

Exact token counting needs the tokenizer of the specific model, which we will use in Chapter 8. For chunk sizing we only need a budget, so we use a rough rule:

> **Estimate: 1 token ≈ 4 characters of English text.**

This is the same rule of thumb many providers publish. It is wrong for code (code often has more tokens per character), so treat it as a budget, not a bill. The chunker works in **characters** internally, because character counts are exact. The token estimate is only used for the statistics report.

Our defaults:

| Setting | Value | Reason |
|---|---|---|
| `maxTokens` | 500 (about 2,000 characters) | Small enough to stay focused, large enough to hold a full explanation. |
| `overlapTokens` | 50 (about 200 characters) | About one short paragraph, carried into the next chunk. |

We will check these numbers against real questions in Chapter 10. For now they are a starting point, not a truth.

### 3.4 Why split by headings first

A heading (`## Endpoints`) tells you where one topic ends and another begins. The author already did the hard work of finding the topic boundaries. If we ignore headings and cut every 2,000 characters, we can glue the end of "Security" to the start of "Metrics" in one chunk. A question about metrics then retrieves a chunk that is half security, which makes the answer worse.

So the chunker works in two levels:

1. **Sections first.** Each section is the text under one heading, and a chunk never crosses a section boundary.
2. **Size second.** Inside a section, we pack paragraphs into chunks up to the size budget. We only cut inside a paragraph when a single paragraph is bigger than the budget.

Chapter 6 already gives us the heading level for every parser (a marker count), so each section has a clear `headingPath`.

### 3.5 Overlap: the repeated last paragraph

Picture a recipe whose step 6 says "bake for 20 minutes, then let it rest, as described in the sauce section." Now imagine the card boundary falls right after step 6. The reader of the second card does not know what "as described" refers to.

**Overlap** solves this. The last paragraph (or last few paragraphs, up to the overlap size) of one chunk is repeated at the start of the next chunk. Then a question about that boundary matches both chunks.

```text
Chunk 4: [P1][P2][P3][P4]
Chunk 5:          [P4][P5][P6][P7]     <- P4 repeated = overlap
```

Overlap costs storage and embedding calls, because the repeated text is embedded twice. Our default of 50 tokens is a small cost for the protection it gives. Overlap never crosses section boundaries, because a heading change means a topic change.

### 3.6 The breadcrumb: putting the heading into the text

Look at this chunk, shown without context:

> "Set `management.endpoints.web.base-path` to change where the endpoints live."

Which product is this? Which section? A reader of the search results knows; the embedding does not. So each chunk's `text` starts with its **breadcrumb**:

```text
Actuator > Endpoints

Set `management.endpoints.web.base-path` to change where the endpoints live.
```

The breadcrumb is part of the embedded text, so the vector includes the topic. It also helps the model that writes the answer in Chapter 9, because the context is self-explaining. The breadcrumb counts against the size budget, so the chunk never grows past `maxTokens`.

### 3.7 Code blocks: keep them whole

Documentation is full of code. A Java snippet cut in half is useless, and a YAML block cut in half can be misleading. So the chunker treats a fenced code block (```` ``` ```` in Markdown, `----` in AsciiDoc listings) as one unit:

- If it fits the budget, it stays whole.
- If it is bigger than the budget, we split it **between lines** and accept that the pieces lose their fence. This is a compromise, and Section 6 explains the better option for later.

We never strip the **indentation** of code. Python and YAML depend on it. That is why the code path uses `stripTrailing()` and the prose path uses `strip()`.

### 3.8 Deterministic IDs: the same input gives the same output

Chunk IDs look like `docId#ordinal`, for example `spring-boot:actuator/endpoints#4`.

Why not a random UUID? Because the ingestion job (Chapter 8) will run many times. If each run creates new random IDs, Elasticsearch ends up with duplicates. Deterministic IDs mean the second run **overwrites** the first run's chunks instead of adding new ones. This is what "idempotent" means: running twice gives the same final state as running once.

A limitation to know: if an author inserts a new paragraph near the top of a page, the ordinals after it shift, and their IDs change. Chapter 17 handles this with change detection and deletion of stale chunks. Chapter 7 only promises: same input, same IDs.

### 3.9 Failure modes of chunking

| Symptom | Cause | Fix |
|---|---|---|
| Answer is vague or mixes two topics | Chunks too big, or headings ignored | Split by headings; lower `maxTokens` |
| Answer is missing context ("it", "this option") | Chunks too small, or no breadcrumb | Keep breadcrumb; raise `maxTokens`; check overlap |
| Answer sits on a boundary and is never found | No overlap | Set `overlapTokens` above zero |
| Code example is broken in results | Code block split across chunks | Keep fenced blocks whole; check the parser |
| Same nav or footer text ranks high for everything | Boilerplate repeated in every chunk | Remove boilerplate in Chapter 6 parsers |
| Chunk text is much longer than the estimate | Code, tables or non-English text | Use the real tokenizer in Chapter 8 |
| Search results look fine, but the answer is wrong | The chunk is correct but a neighbour holds the real answer | Measure with the golden set (Chapter 10) |

---

## 4. Mermaid diagrams

### 4.1 The chunking algorithm

```mermaid
flowchart TD
  S["Section<br/>headingPath + body"] --> B["Split body into blocks<br/>prose paragraphs and fenced code"]
  B --> F{"Block bigger than budget?"}
  F -- "no" --> P["Add block to current chunk"]
  F -- "yes" --> SP["Split at sentences (prose)<br/>or lines (code)<br/>and hard-cut as last resort"]
  SP --> P
  P --> FITS{"Still fits in budget?"}
  FITS -- "yes" --> P2["Keep packing"]
  FITS -- "no" --> EMIT["Emit chunk"]
  EMIT --> OV["Carry last blocks, up to overlap size,<br/>into the next chunk"]
  OV --> P
  P2 --> END{"More blocks in section?"}
  END -- "yes" --> B2["Next block"] --> F
  END -- "no" --> LAST["Emit final chunk"]
  LAST --> BC["Prepend breadcrumb<br/>assign chunkId = docId#ordinal"]
```

### 4.2 How overlap looks across chunks

```mermaid
flowchart LR
  subgraph C4["Chunk 4 (section: Endpoints)"]
    P1["P1"] --> P2["P2"] --> P3["P3"] --> P4a["P4"]
  end
  subgraph C5["Chunk 5 (same section)"]
    P4b["P4 (overlap copy)"] --> P5["P5"] --> P6["P6"] --> P7["P7"]
  end
  P4a -. "same text, carried over" .-> P4b
```

---

## 5. Hands-on

Work in the project from Chapter 4. Replace `com.example.rag` with your own base package. The chunker uses **no third-party libraries**, so it adds nothing to `pom.xml`. The tests use JUnit 5, which `spring-boot-starter-test` from Chapter 4 already brings in.

### Step 1 — Create the package

```text
src/main/java/com/example/rag/chunking/
  TokenEstimator.java
  Section.java
  Chunk.java
  ChunkerSettings.java
  Blocks.java
  HeadingAwareChunker.java
  ChunkStats.java
  ChunkReport.java
src/test/java/com/example/rag/chunking/
  HeadingAwareChunkerTest.java
docs/
  sample-chunking.md
```

### Step 2 — The token estimate

`TokenEstimator.java`

```java
package com.example.rag.chunking;

/**
 * Rough token counter: about 4 characters per token for English prose.
 * Good enough for budgets and reports. Not good enough for billing.
 */
public final class TokenEstimator {

    private TokenEstimator() {
    }

    public static int estimate(String text) {
        if (text == null || text.isEmpty()) {
            return 0;
        }
        return (text.length() + 3) / 4; // round up
    }
}
```

### Step 3 — The data types

`Section.java` (input: one heading path plus its body text)

```java
package com.example.rag.chunking;

import java.util.List;

/** One section of a source page: the heading path (outermost first) and the text under it. */
public record Section(List<String> headingPath, String body) {

    public Section {
        headingPath = List.copyOf(headingPath);
        body = (body == null) ? "" : body;
    }
}
```

`Chunk.java` (output)

```java
package com.example.rag.chunking;

import java.util.List;

/** One searchable unit. The text starts with a breadcrumb of its headings. */
public record Chunk(
        String chunkId,
        String docId,
        int ordinal,
        List<String> headingPath,
        String text,
        int approxTokens) {
}
```

`ChunkerSettings.java`

```java
package com.example.rag.chunking;

/**
 * Chunk size settings, in tokens. The chunker works internally in characters
 * (1 token is treated as 4 characters), so these numbers are exact budgets.
 */
public record ChunkerSettings(int maxTokens, int overlapTokens) {

    public ChunkerSettings {
        if (maxTokens < 50) {
            throw new IllegalArgumentException("maxTokens must be at least 50, was " + maxTokens);
        }
        if (overlapTokens < 0 || overlapTokens > maxTokens / 2) {
            throw new IllegalArgumentException("overlapTokens must be between 0 and maxTokens/2");
        }
    }

    public static ChunkerSettings defaults() {
        return new ChunkerSettings(500, 50);
    }

    int maxChars() {
        return maxTokens * 4;
    }

    int overlapChars() {
        return overlapTokens * 4;
    }
}
```

### Step 4 — Split a section body into blocks

`Blocks.java` splits text into **prose paragraphs** and **fenced code blocks**. A code block is never split here; it is only split later if it is bigger than the budget.

```java
package com.example.rag.chunking;

import java.util.ArrayList;
import java.util.List;

/** Splits a section body into blocks: prose paragraphs and fenced code blocks. */
final class Blocks {

    record Block(boolean code, String text) {
    }

    private Blocks() {
    }

    static List<Block> split(String body) {
        List<Block> blocks = new ArrayList<>();
        StringBuilder buf = new StringBuilder();
        boolean inCode = false;
        String fence = null;

        for (String line : body.split("\n", -1)) {
            String trimmed = line.strip();
            if (inCode) {
                buf.append(line).append('\n');
                if (trimmed.equals(fence)) {
                    flush(blocks, buf, true);
                    inCode = false;
                }
            } else if (trimmed.startsWith("```") || trimmed.equals("----")) {
                flush(blocks, buf, false);
                fence = trimmed.startsWith("```") ? "```" : "----";
                inCode = true;
                buf.append(line).append('\n');
            } else if (trimmed.isEmpty()) {
                flush(blocks, buf, false);
            } else {
                buf.append(line).append('\n');
            }
        }
        flush(blocks, buf, inCode); // an unclosed fence is kept as code
        return blocks;
    }

    private static void flush(List<Block> blocks, StringBuilder buf, boolean code) {
        // Code keeps its leading indentation (Python and YAML depend on it).
        String text = code ? buf.toString().stripTrailing() : buf.toString().strip();
        if (!text.isEmpty()) {
            blocks.add(new Block(code, text));
        }
        buf.setLength(0);
    }
}
```

### Step 5 — The chunker

`HeadingAwareChunker.java`

```java
package com.example.rag.chunking;

import java.util.ArrayList;
import java.util.List;

/**
 * Heading-aware chunker.
 * - Chunks never cross section boundaries.
 * - Blocks are packed greedily up to the size budget.
 * - The last blocks of a chunk are repeated at the start of the next one (overlap).
 * - Each chunk text starts with a breadcrumb of its headings; the breadcrumb counts toward the budget.
 */
public final class HeadingAwareChunker {

    private static final String SEP = "\n\n";

    private final ChunkerSettings settings;

    public HeadingAwareChunker(ChunkerSettings settings) {
        this.settings = settings;
    }

    public List<Chunk> chunk(String docId, List<Section> sections) {
        List<Chunk> out = new ArrayList<>();
        int ordinal = 0;

        for (Section section : sections) {
            String crumb = String.join(" > ", section.headingPath());
            String prefix = crumb.isEmpty() ? "" : crumb + SEP;
            int budget = settings.maxChars() - prefix.length();
            if (budget <= 0) {
                throw new IllegalArgumentException("Heading path too long for chunk size: " + crumb);
            }

            for (String body : pack(Blocks.split(section.body()), budget)) {
                String text = prefix + body;
                out.add(new Chunk(
                        docId + "#" + ordinal,
                        docId,
                        ordinal,
                        section.headingPath(),
                        text,
                        TokenEstimator.estimate(text)));
                ordinal++;
            }
        }
        return out;
    }

    /** Packs pieces into bodies of at most {@code budget} characters, with overlap between them. */
    private List<String> pack(List<Blocks.Block> blocks, int budget) {
        List<String> pieces = new ArrayList<>();
        for (Blocks.Block block : blocks) {
            pieces.addAll(fit(block, budget));
        }

        List<String> out = new ArrayList<>();
        List<String> current = new ArrayList<>();
        for (String piece : pieces) {
            boolean wouldOverflow = !current.isEmpty()
                    && String.join(SEP, current).length() + SEP.length() + piece.length() > budget;
            if (wouldOverflow) {
                out.add(String.join(SEP, current));
                current = tail(current, budget - SEP.length() - piece.length());
            }
            current.add(piece);
        }
        if (!current.isEmpty()) {
            out.add(String.join(SEP, current));
        }
        return out;
    }

    /** The trailing pieces to repeat at the start of the next chunk (the overlap). */
    private List<String> tail(List<String> pieces, int limit) {
        int max = Math.min(limit, settings.overlapChars());
        List<String> tail = new ArrayList<>();
        int len = 0;
        for (int i = pieces.size() - 1; i >= 0; i--) {
            String p = pieces.get(i);
            int added = tail.isEmpty() ? p.length() : SEP.length() + p.length();
            if (len + added > max) {
                break;
            }
            tail.add(0, p);
            len += added;
        }
        return tail;
    }

    /** A block that fits stays whole. A bigger block is split at sentence or line boundaries. */
    private List<String> fit(Blocks.Block block, int budget) {
        if (block.text().length() <= budget) {
            return List.of(block.text());
        }

        String[] units = block.code()
                ? block.text().split("\n", -1)
                : block.text().split("(?<=[.!?])\\s+");
        String joiner = block.code() ? "\n" : " ";

        List<String> pieces = new ArrayList<>();
        StringBuilder cur = new StringBuilder();
        for (String unit : units) {
            for (String part : hardSplit(unit, budget)) {
                if (cur.length() > 0 && cur.length() + joiner.length() + part.length() > budget) {
                    pieces.add(cur.toString());
                    cur.setLength(0);
                }
                if (cur.length() > 0) {
                    cur.append(joiner);
                }
                cur.append(part);
            }
        }
        if (cur.length() > 0) {
            pieces.add(cur.toString());
        }
        return pieces;
    }

    /** Last resort for a single unit (one long sentence or line) that is still too big. */
    private static List<String> hardSplit(String unit, int budget) {
        List<String> parts = new ArrayList<>();
        for (int i = 0; i < unit.length(); i += budget) {
            parts.add(unit.substring(i, Math.min(unit.length(), i + budget)));
        }
        return parts;
    }
}
```

Why the budget subtracts the breadcrumb: the chunk text is `prefix + body`, and `prefix` is part of what gets embedded. Measuring only the body would let the final text grow past `maxTokens`.

### Step 6 — Statistics report

`ChunkStats.java`

```java
package com.example.rag.chunking;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;

/** Counts and a histogram of chunk sizes, in estimated tokens, bucketed by 100. */
public record ChunkStats(int count, int min, int median, int max, Map<String, Integer> histogram) {

    public static ChunkStats of(List<Chunk> chunks) {
        List<Integer> sizes = chunks.stream().map(Chunk::approxTokens).sorted().toList();
        Map<String, Integer> hist = new TreeMap<>();
        for (int s : sizes) {
            hist.merge(bucket(s), 1, Integer::sum);
        }
        if (sizes.isEmpty()) {
            return new ChunkStats(0, 0, 0, 0, hist);
        }
        return new ChunkStats(
                sizes.size(),
                sizes.get(0),
                sizes.get(sizes.size() / 2),
                sizes.get(sizes.size() - 1),
                hist);
    }

    private static String bucket(int tokens) {
        int lower = (tokens / 100) * 100;
        return String.format("%04d-%04d", lower, lower + 99);
    }

    public String toMarkdown() {
        StringBuilder sb = new StringBuilder("# Chunk statistics\n\n");
        sb.append("- Chunks: ").append(count).append('\n');
        sb.append("- Tokens (min / median / max): ")
                .append(min).append(" / ").append(median).append(" / ").append(max).append("\n\n");
        sb.append("| Tokens | Chunks |\n|---|---|\n");
        histogram.forEach((range, n) -> sb.append("| ").append(range).append(" | ").append(n).append(" |\n"));
        return sb.toString();
    }
}
```

`ChunkReport.java` is a small command-line demo. It reads one Markdown file, splits it by `#` headings, chunks it, and prints the report. In production the Chapter 6 loader does this job; the naive parser here ignores `#` lines inside code fences, which the real parsers handle.

```java
package com.example.rag.chunking;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * Demo command-line tool: chunks one Markdown file and prints a statistics report.
 * Usage: java -cp target/classes com.example.rag.chunking.ChunkReport docs/sample-chunking.md [docId]
 */
public final class ChunkReport {

    private static final Pattern HEADING = Pattern.compile("^(#{1,6})\\s+(.*)$");

    private ChunkReport() {
    }

    public static void main(String[] args) throws IOException {
        Path file = Path.of(args[0]);
        String docId = args.length > 1 ? args[1] : file.getFileName().toString();

        List<Section> sections = parseMarkdown(Files.readString(file));
        List<Chunk> chunks = new HeadingAwareChunker(ChunkerSettings.defaults()).chunk(docId, sections);

        System.out.println(ChunkStats.of(chunks).toMarkdown());
    }

    static List<Section> parseMarkdown(String markdown) {
        record Heading(int level, String title) {
        }

        List<Section> sections = new ArrayList<>();
        Deque<Heading> stack = new ArrayDeque<>();
        StringBuilder body = new StringBuilder();
        List<String> path = List.of();

        for (String line : markdown.split("\n", -1)) {
            Matcher m = HEADING.matcher(line);
            if (m.matches()) {
                addSection(sections, path, body);
                int level = m.group(1).length();
                while (!stack.isEmpty() && stack.peek().level() >= level) {
                    stack.pop();
                }
                stack.push(new Heading(level, m.group(2).strip()));
                List<String> newPath = new ArrayList<>();
                stack.descendingIterator().forEachRemaining(h -> newPath.add(h.title())); // outermost first
                path = newPath;
            } else {
                body.append(line).append('\n');
            }
        }
        addSection(sections, path, body);
        return sections;
    }

    private static void addSection(List<Section> sections, List<String> path, StringBuilder body) {
        if (!body.toString().isBlank()) {
            sections.add(new Section(path, body.toString()));
        }
        body.setLength(0);
    }
}
```

### Step 7 — Tests

`HeadingAwareChunkerTest.java`. These tests describe the rules. Read them as a specification.

```java
package com.example.rag.chunking;

import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;
import java.util.stream.IntStream;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;

class HeadingAwareChunkerTest {

    // 200 tokens = 800 characters per chunk, 40 tokens = 160 characters of overlap
    private final HeadingAwareChunker chunker = new HeadingAwareChunker(new ChunkerSettings(200, 40));

    @Test
    void shortSectionBecomesOneChunkWithBreadcrumb() {
        List<Chunk> chunks = chunker.chunk("spring-boot:actuator", List.of(
                new Section(List.of("Actuator", "Endpoints"), "Call /actuator/health to check status.")));

        assertEquals(1, chunks.size());
        assertTrue(chunks.get(0).text().startsWith("Actuator > Endpoints\n\n"));
        assertEquals("spring-boot:actuator#0", chunks.get(0).chunkId());
    }

    @Test
    void chunksNeverCrossSectionBoundaries() {
        List<Chunk> chunks = chunker.chunk("doc", List.of(
                new Section(List.of("A"), "alpha text here."),
                new Section(List.of("B"), "beta text here.")));

        assertEquals(2, chunks.size());
        assertFalse(chunks.get(0).text().contains("beta"));
        assertEquals(List.of("B"), chunks.get(1).headingPath());
    }

    @Test
    void everyChunkFitsTheTokenBudget() {
        // No sentence punctuation, so the chunker must hard-split a single very long sentence.
        String body = words(3000);

        List<Chunk> chunks = chunker.chunk("doc", List.of(new Section(List.of("Big"), body)));

        assertTrue(chunks.size() > 5);
        for (Chunk c : chunks) {
            assertTrue(c.approxTokens() <= 200, "chunk too big: " + c.approxTokens());
        }
    }

    @Test
    void consecutiveChunksInASectionShareOverlap() {
        HeadingAwareChunker withOverlap = new HeadingAwareChunker(new ChunkerSettings(200, 60));
        StringBuilder body = new StringBuilder();
        for (int i = 1; i <= 12; i++) {
            body.append(marker(i)).append(' ').append("x".repeat(180)).append("\n\n");
        }

        List<Chunk> chunks = withOverlap.chunk("doc", List.of(new Section(List.of("S"), body.toString())));

        assertTrue(chunks.size() >= 3);
        assertTrue(chunks.get(0).text().contains(marker(4)));
        assertTrue(chunks.get(1).text().contains(marker(4)), "overlap paragraph missing from next chunk");
        assertTrue(chunks.get(1).text().contains(marker(5)));
    }

    @Test
    void fencedCodeBlockStaysWholeWhenItFits() {
        String body = "Intro sentence.\n\n```java\nvar x = 1;\nvar y = 2;\n```\n\nOutro sentence.";

        List<Chunk> chunks = chunker.chunk("doc", List.of(new Section(List.of("Code"), body)));

        assertTrue(chunks.stream().anyMatch(c ->
                c.text().contains("```java\nvar x = 1;\nvar y = 2;\n```")));
    }

    @Test
    void chunkIdsAreDeterministic() {
        List<Section> sections = List.of(new Section(List.of("A"), words(400)));

        List<String> first = chunker.chunk("doc", sections).stream().map(Chunk::chunkId).toList();
        List<String> second = chunker.chunk("doc", sections).stream().map(Chunk::chunkId).toList();

        assertFalse(first.isEmpty());
        assertEquals(first, second);
    }

    @Test
    void emptySectionProducesNoChunks() {
        List<Chunk> chunks = chunker.chunk("doc", List.of(new Section(List.of("Empty"), "   \n\n  ")));

        assertTrue(chunks.isEmpty());
    }

    @Test
    void rejectsOverlapLargerThanHalfTheChunk() {
        assertThrows(IllegalArgumentException.class, () -> new ChunkerSettings(200, 150));
    }

    @Test
    void statsCountChunksAndBucketSizes() {
        List<Chunk> chunks = chunker.chunk("doc", List.of(new Section(List.of("A"), "short text.")));

        ChunkStats stats = ChunkStats.of(chunks);

        assertEquals(1, stats.count());
        assertEquals(Map.of("0000-0099", 1), stats.histogram());
    }

    private static String marker(int i) {
        return String.format("[[P%02d]]", i);
    }

    private static String words(int n) {
        return IntStream.range(0, n).mapToObj(i -> "word" + i).collect(Collectors.joining(" "));
    }
}
```

### Step 8 — Run the tests and the report

Run the tests:

```bash
./mvnw -q test -Dtest=HeadingAwareChunkerTest
```

Expected output: no failures. Maven prints nothing when `-q` is set and everything passes. Check `target/surefire-reports/` for the count. You should see **9 tests, 0 failures**.

Create a small sample file, `docs/sample-chunking.md`:

```markdown
# Actuator

Spring Boot Actuator exposes operational endpoints for your application.

## Endpoints

The health endpoint is available at /actuator/health by default.
Set management.endpoints.web.base-path to change where the endpoints live.

```yaml
management:
  endpoints:
    web:
      base-path: /ops
```

Only endpoints you expose over HTTP are reachable.

## Security

Protect actuator endpoints with Spring Security. Do not expose env or heapdump publicly.
```

Compile and run the report:

```bash
./mvnw -q compile
java -cp target/classes com.example.rag.chunking.ChunkReport docs/sample-chunking.md spring-boot:actuator
```

Expected output **shape** (your numbers will differ, because they depend on your file):

```text
# Chunk statistics

- Chunks: 2
- Tokens (min / median / max): 31 / 46 / 61

| Tokens | Chunks |
|---|---|
| 0000-0099 | 2 |
```

Check that each chunk's text begins with its breadcrumb (for example `Actuator > Endpoints`). If you add a debugging line that prints `chunk.text()`, you should see the YAML block intact inside one chunk.

### Step 9 — Run it on the real starter files (optional, recommended)

Pick three files from `data/starter/` (Chapter 6). Copy them to a temporary folder, run `ChunkReport` on each, and look at the histogram. Chunks that are all in the `0000-0099` bucket usually mean the parser is returning fragments. Chunks that all reach the `0400+` bucket mean your paragraphs are long, and the estimate is close to the limit.

---

## 6. Production notes

**Tune chunk size with evidence, not feelings.** The default of 500 tokens is a starting point. The right size depends on your questions and your embedding model. You will test 300, 500 and 800 against the golden set in Chapter 10. Keep the numbers in `docs/versions.md` or a settings file so the experiment can be repeated.

**The estimate is not the tokenizer.** Our 4-characters-per-token rule works for English prose. It under-counts code, JSON, stack traces and non-English text. Chapter 8 uses the real tokenizer or the embedding model's own limit, and the budget should be checked against that number. Also check the **maximum input length** of your embedding model: if your largest chunk is over it, the provider will reject the request or truncate silently.

**Store the chunker settings with the index.** Chunk size and overlap change the chunks, and the chunks change the vectors. If you re-chunk, you must re-embed. Record `chunkerVersion`, `maxTokens` and `overlapTokens` in the index `_meta` next to the embedding model name (Chapter 5 already stores the model there). Then a later reader can tell which rules built the index.

**Parsing comes before chunking, and bad parsing ruins chunking.** Two known issues from Chapter 6 affect this chapter directly:

- Kafka HTML `<pre>` blocks must keep their line breaks. If the parser flattens them, the chunker sees one long "prose" line and cannot find the code block. Fix this in the parser, not in the chunker.
- Boilerplate (navigation, "edit this page", version selectors) must be removed before chunking. Otherwise the same text appears in every chunk and ranks for every question.

**Oversized code blocks are a compromise.** The version here splits a huge code block by lines and loses the fence. A better approach, for later, is to keep code blocks whole up to a larger hard cap (for example 2× the budget) and count how many get that treatment in the statistics report. You can then decide if the cap is too low.

**Tables are a special case.** A Markdown or AsciiDoc table cut in the middle becomes meaningless rows. This chapter does not handle tables specially. Count how many tables get split in your report, and if the number is high, keep tables as blocks, the same way code blocks are kept.

**Chunking happens once per document per change, but it runs in ingestion, which can be re-run.** Chapter 17 (incremental updates) needs chunking to be fast and deterministic. Our chunker has no I/O and no randomness, so it is safe to run in tests and to re-run.

**Scale check.** Our starter corpus is about 40–50 files. Even with 5,000 files, chunking is CPU work that takes seconds on a laptop. The cost that matters is **embedding** each chunk, and that is Chapter 8. This is why chunking is the cheap part of the pipeline to iterate on.

---

## 7. Common mistakes

1. **Counting tokens as words.** "One word equals one token" underestimates real token counts. Use characters with the 4:1 rule, or the real tokenizer later.
2. **Forgetting the breadcrumb in the budget.** The chunk text is `prefix + body`. If you measure only the body, the final text can be longer than `maxTokens`. The `budget` line in `chunk()` exists for this reason.
3. **Overlap across sections.** Repeating text from "Security" at the start of "Metrics" creates a false match. Overlap is only inside one section.
4. **Random IDs.** `UUID.randomUUID()` makes every run create new chunks. Use `docId#ordinal`, so the same input gives the same IDs and re-runs overwrite.
5. **Stripping code indentation.** `strip()` on a YAML or Python block removes the leading spaces of the first line and can change meaning. Use `stripTrailing()` for code.
6. **Splitting on every period.** The sentence regex `(?<=[.!?])\s+` is a reasonable fallback, but it breaks on "e.g. " and version numbers like "4.1.0". It is only used for oversized blocks, so the damage is limited. Do not treat it as a real sentence splitter.
7. **Using the naive Markdown splitter in production.** `ChunkReport.parseMarkdown` treats every `#` line as a heading, including lines inside code fences such as `# comment` in a shell script. It is a demo. Production uses the Chapter 6 parsers.
8. **Chunking before cleaning.** Boilerplate and navigation text get embedded, and then they rank high for everything. Clean first.
9. **Choosing the settings once and never measuring.** Chunk size is a hypothesis. Test it in Chapter 10.

---

## 8. Checkpoint

### Questions (answer in your own words)

1. Why do we chunk documents instead of embedding each whole page? Name two reasons.
2. A chunk never crosses a section boundary. Why is that the right rule for documentation?
3. What does overlap protect against, and why does it cost storage?
4. Why does the chunk `text` start with a breadcrumb, and why does the budget subtract its length?
5. Why do we use `docId#ordinal` instead of random IDs, and what does this break or fix in Chapter 8?

### Small exercise

Add a test to `HeadingAwareChunkerTest` that proves an oversized code block is split **between lines**, and that every piece is within the budget.

Hint: build a code block with 300 lines such as `int v%d = %d;`, wrap it in fences, and assert that `chunks.stream().allMatch(c -> c.approxTokens() <= 200)` and that the chunk count is greater than 1.

Then run `ChunkReport` on three of your starter files and write down how many chunks fall in the top bucket (`0400-0499` or above). This number goes into your progress note.

### Answer hints (check yourself after trying)

1. Embedding models have an input limit, and one vector for a large page averages many topics, which makes retrieval blurry.
2. Headings mark topic changes. Mixing two topics in one chunk makes both weaker in search and in the final answer.
3. Overlap protects answers that span a boundary. The repeated text is embedded and stored twice.
4. The heading tells the embedding and the reader what the text is about. It counts toward the budget because it is part of the embedded text, so the final size must still respect `maxTokens`.
5. Deterministic IDs make re-runs idempotent, so Elasticsearch overwrites instead of duplicating. Random IDs would create duplicates on every run.

---

## 9. Interview and portfolio angle

**How to explain this chapter in an interview (about 60 seconds):**

> "Before embedding, I split each document into chunks. I split by headings first, so a chunk never mixes topics, then by size, with a token budget and a small overlap so answers on a boundary are still found. Each chunk carries its heading path as a breadcrumb in the embedded text. Code blocks stay whole. IDs are deterministic, so re-running ingestion overwrites instead of duplicating. I report the chunk size distribution for every run, because chunk size is a hypothesis I test with a golden set."

**Trade-offs to name:** bigger chunks give more context but blur the vector; smaller chunks are precise but lose context; overlap costs about the overlap ratio in extra embeddings and storage.

**What to put in the GitHub README:**

```markdown
### Chunking
- Heading-aware: chunks never cross section boundaries.
- Budget: 500 tokens per chunk (estimated as 4 characters per token), 50 tokens of overlap.
- Code blocks are kept whole when they fit.
- Each chunk text starts with its heading breadcrumb.
- Deterministic chunk IDs (`docId#ordinal`); re-runs are idempotent.
- Chunk size distribution is printed for every ingestion run.
```

---

## 10. Summary and next chapter

- **Chunks are cards, not pages.** We split each document into searchable units that are small enough for the embedding model and focused enough to match one idea.
- **Headings come first.** A chunk never crosses a section boundary, and the heading path is prepended as a breadcrumb.
- **Overlap protects boundaries.** The last paragraphs of one chunk are repeated at the start of the next, inside the same section.
- **Budgets are exact in characters.** The token estimate is a rule of thumb for budgets and reports, not for billing.
- **Deterministic IDs make re-runs safe.** `docId#ordinal` lets Chapter 8 overwrite instead of duplicate.

**Next chapter (Chapter 8: Embedding and indexing):** we take these chunks, send them to an embedding model through Spring AI in batches, bulk-index them into the `chunks` alias with the deterministic IDs, add retries, and print a cost estimate before we spend any money. Before Chapter 8, confirm the exact Spring AI and Elasticsearch versions you pinned in Chapter 4.

---

## 11. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 7 — Chunking
- Done: HeadingAwareChunker (character budgets, sections never merged, overlap inside a section, breadcrumb counted in budget, code blocks kept whole), Blocks, ChunkStats, ChunkReport demo CLI; 9 unit tests; tag ch07.
- Decided: maxTokens 500 and overlap 50 (estimate = chars/4); chunkId = docId#ordinal; breadcrumb is part of the embedded text; no third-party dependency in the chunker.
- Next / open: Ch 8 uses real tokenizer or model input limit and verifies Spring AI EmbeddingModel batch API and ES bulk API; confirm Ch 6 SourceDocument exposes sections (add adapter if it only has flat text); fix Kafka HTML <pre> line breaks so code fences survive; record how many starter chunks fall in the top size bucket.
```

---

## Assumptions and versions

| Item | Version or assumption |
|---|---|
| Java | 21 (from your Chapter 4 notes) |
| Spring Boot | 4.1.0 (from your Chapter 4 notes). Not used by the chunker; only the test starter. |
| JUnit | JUnit 5 via the Spring Boot dependency management |
| Spring AI | Not used in this chapter. First used in Chapter 8. |
| Elasticsearch | Not used in this chapter. Chapter 8 verifies the bulk API against your pinned version. |
| Third-party libraries | None in the chunker. |
| Web search | I did not run a live check for this chapter, because it calls no external APIs. The Spring AI and Elasticsearch specifics are deferred to Chapter 8, where they matter. |
| Chapter 6 contract | I assumed `Section(headingPath, body)` can be produced from your `SourceDocument`. I did not see your Chapter 6 classes, so the chapter does not wire them. If your `SourceDocument` only holds flat text with headings inline, use `ChunkReport.parseMarkdown` as a first step or write a short adapter. |
