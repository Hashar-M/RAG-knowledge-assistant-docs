# Chapter 6: Document Acquisition and Parsing

**Chapter:** 6 of 29 · **Phase:** 1 (Naive RAG end to end) · **Estimated time:** 4 hours (2 sessions)

**Prerequisites**
- Chapters 1–5 completed. You have the single-module Spring Boot project from Chapter 4 and the `chunks_v1` index mapping from Chapter 5.
- Java 21, Maven, Git 2.34 or newer, and `yq` v4 (a command-line YAML reader) installed.
- Basic comfort with the command line. You do not need any AI or Elasticsearch knowledge in this chapter. No LLM or embedding calls happen here.

---

## 1. Goal

After this chapter you can:

1. Download the official documentation for each product as a **pinned, shallow, sparse** copy, so every run gets the same bytes.
2. Read three different file formats (AsciiDoc, Markdown and HTML) and turn them into clean text plus a list of headings.
3. Produce one `SourceDocument` record per page, with the metadata fields that Chapter 5's index expects (`product`, `doc_id`, `source_url`, `source_commit`, `license`).
4. Explain why this project uses small dedicated parsers instead of a general extraction tool such as Apache Tika.

---

## 2. The simple idea

Think of a **parser** as a prep cook in a kitchen. Ingredients arrive in different packaging: some in cardboard, some in plastic, some in glass jars. The prep cook removes the packaging and hands over clean ingredients, with labels saying what each one is. Here, the packaging is markup (`==`, `{{< >}}`, `<nav>`), and the labels are headings and metadata.

---

## 3. Concepts, step by step

### 3.1 Why raw files are not enough

The documentation we want is stored as source files, not as clean text. Take this AsciiDoc line from Spring Boot:

```text
Use xref:actuator/index.adoc[the actuator] to see endpoints.
```

A human reads "Use the actuator to see endpoints." A search index that receives the raw line would store `xref:actuator/index.adoc`, which is noise. Multiply that by thousands of pages and the search results get worse.

So parsing does three jobs:

| Job | Why it matters later |
|---|---|
| **Remove markup** (macros, shortcodes, navigation, scripts) | Cleaner text means better embeddings and better keyword search. |
| **Keep the structure** (headings and their levels) | Chapter 7 splits documents at headings. Without structure, chunks cut across topics. |
| **Keep the metadata** (product, source URL, license, commit) | Chapter 13 shows citations with links. Chapter 12 filters by product. Licenses must travel with the text. |

### 3.2 The three formats in our bundle

| Format | Products that use it | What to watch for |
|---|---|---|
| **AsciiDoc** (`.adoc`) | Spring Boot, Spring AI | `include::` and `include-code::` macros pull in other files, `xref:` and `link:` macros, `[source,java]` attribute lines, `:attribute: value` lines, `----` code blocks. A code block can contain text that looks like a heading. |
| **Markdown** (`.md`) | Kubernetes (Hugo site), Elasticsearch (Elastic docs source) | Front matter (a YAML block between `---` lines at the top), Hugo shortcodes like `{{< note >}}` and `{{% /tab %}}`. Elastic's source may contain its own directives, which you will find during the hands-on. |
| **HTML** (`.html`) | Apache Kafka | Navigation bars, scripts, footers, and Apache server-side include comments such as `<!--#include virtual="..." -->`. The useful text sits inside a main content element. |

### 3.3 Pinning sources: branch, tag or commit SHA

A **branch** (like `main`) is a moving label. Tomorrow it may point to different content. A **tag** (like `v3.4.0`) is usually fixed, but tags can be moved. A **commit SHA** is a long hexadecimal ID (like `a1b2c3…`) that identifies one exact snapshot of a repository forever.

We store the commit SHA in `data/manifest.yaml`. If the SHA is the same, the documents are the same, so the index is reproducible. If you later want newer docs, you change the SHA on purpose, and the change is visible in Git history.

> **Analogy:** A branch is "the current menu on the restaurant website." A commit SHA is "a photo of the menu taken on 3 March." When you cite a source, you cite the photo.

### 3.4 Sparse and shallow clones

Some documentation repositories are large (Kubernetes website, for example). We do not need their full history or every file:

- **Shallow** (`--depth 1`): download only the latest commit, not the full history.
- **Sparse** (`sparse-checkout`): check out only the folder that holds the docs.
- **Partial** (`--filter=blob:none`): skip downloading file contents until needed.

Together these make the download small and quick. The script in section 5 uses all three.

### 3.5 Parser options: Apache Tika versus dedicated parsers

Apache Tika is a widely used Java library that detects many file types and extracts plain text from them. It is a good tool. We still decide against it for the main path in this project, for three reasons:

| Option | Good at | Weak at for this project |
|---|---|---|
| **Apache Tika** | Many formats (PDF, Office, images with OCR), one API | Returns mostly flat text. Heading structure in HTML and AsciiDoc is lost or mixed with navigation text. Output for HTML includes menus unless you clean it yourself. |
| **Dedicated parsers** (chosen here) | Keep headings, skip known noise, understand our three formats exactly | We write and test a parser per format. Adding a new format means adding a new parser. |

**Decision for v0.1:** dedicated parsers for `.adoc`, `.md` and `.html`. Tika stays in the plan for PDFs and Office files later, when such sources appear. The bundle has none, so we do not add the dependency now.

### 3.6 The `SourceDocument` contract

Every parser feeds one record type. It is the contract between Chapter 6 (this one) and Chapter 8 (indexing).

| Field | Example | Goes to index field (Chapter 5) |
|---|---|---|
| `docId` | `spring-boot:actuator/endpoints.adoc` | `doc_id` |
| `product` | `spring-boot` | `product` (keyword) |
| `title` | `Endpoints` | (used for display and for the chunk title in Chapter 7) |
| `text` | cleaned body text | `content` (in Chapter 8) |
| `headings` | list of level + title | used by the chunker in Chapter 7 |
| `sourceUrl` | `https://docs.spring.io/…/endpoints.html` | `source_url` |
| `license` | `Apache-2.0` | `license` |
| `sourceCommit` | the pinned SHA | `source_commit` |
| `contentSha256` | hash of the raw file bytes | used by change detection in Chapter 17 |
| `warnings` | `["skipped include::partial$intro.adoc[]"]` | ingestion report |

**Why `docId` is not a random UUID:** if you run ingestion twice on the same file, you want the same ID. Then Chapter 8 can overwrite instead of duplicating. Deterministic IDs make re-runs safe.

**Why the hash covers raw bytes:** the hash answers "did the source change?" If we hashed the parsed text, a change in the parser would look like a change in the source. Chapter 19 handles that case with a parser version field.

**Heading levels mean the same thing in every parser:** level 1 is a page title (`= Title` in AsciiDoc, `# Title` in Markdown, `<h1>` in HTML), level 2 is a section, and so on. Chapter 7 relies on this.

### 3.7 Licenses travel with the text

Each product has a license. The four public sources are Apache 2.0 or CC BY 4.0 (see the curriculum, section 3). Elasticsearch's docs are CC BY-NC-ND 4.0, which forbids derivatives such as chunks and embeddings in a public repository. We handle this in three ways:

1. Every document carries its `license` and `sourceCommit`, so attribution is always possible.
2. The manifest marks Elasticsearch as `local_only: true`. The fetch script prints a warning for it.
3. `data/raw/` and `data/starter/` are gitignored. The script refuses to run if the ignore rule is missing.

---

## 4. Diagrams

### 4.1 Pipeline from source to `SourceDocument`

```mermaid
flowchart LR
  A["Official git repos<br/>(pinned commit SHA)"] -->|"fetch-docs.sh<br/>sparse, shallow"| B["data/raw/product<br/>GITIGNORED"]
  B -->|"select-starter.sh<br/>reads starter-files.txt"| C["data/starter/product/page<br/>GITIGNORED"]
  C --> D{"DocumentLoader<br/>pick parser by extension"}
  D -->|".adoc"| E["AsciiDocParser"]
  D -->|".md"| F["MarkdownParser"]
  D -->|".html"| G["HtmlParser"]
  E --> H["ParsedDocument<br/>title, text, headings, warnings"]
  F --> H
  G --> H
  H --> I["SourceDocument<br/>Chapter 5 fields + license + commit + hash"]
  I -->|"Chapter 7"| J["Chunker"]
```

### 4.2 Sequence when the loader reads one page

```mermaid
sequenceDiagram
  participant L as DocumentLoader
  participant M as ProductMeta map
  participant P as Parser
  participant FS as data/starter

  L->>FS: read file for "product/page"
  L->>L: check resolved path stays inside base dir
  L->>M: look up license, commit, URL template
  L->>P: parse(raw text)
  P-->>L: ParsedDocument (title, text, headings, warnings)
  L->>L: sha256(raw bytes), build source_url
  L-->>L: SourceDocument
```

---

## 5. Hands-on

Work from the repository root. Create a branch first.

### Step 1: Prepare the tools and branch

```bash
git checkout -b ch06-ingest
git --version        # expect 2.34 or newer
yq --version         # expect "yq (https://github.com/mikefarah/yq) version v4.x"
java -version        # expect 21
```

If `yq` is missing, install it from its official release page or your package manager. Use **v4** (the Go version by mikefarah). The syntax in this chapter does not work with the older Python `yq`.

### Step 2: Create the manifest

Create `data/manifest.yaml`. The commit fields are empty on purpose. The fetch script fills them in on its first run, and the loader refuses to load a product with an empty commit.

```yaml
# data/manifest.yaml - COMMITTED. One entry per product.
products:
  - name: spring-boot
    repo: https://github.com/spring-projects/spring-boot.git
    ref: main                 # branch used for the first clone
    commit: ""                # pinned SHA, filled in on first run
    docs_root: documentation/spring-boot-docs/src/docs/antora/modules/reference/pages
    license: Apache-2.0
    source_url_template: "https://docs.spring.io/spring-boot/reference/{page}.html"   # VERIFY
    local_only: false

  - name: spring-ai
    repo: https://github.com/spring-projects/spring-ai.git
    ref: main
    commit: ""
    docs_root: spring-ai-docs/src/main/antora/modules/ROOT/pages
    license: Apache-2.0
    source_url_template: "https://docs.spring.io/spring-ai/reference/{page}.html"    # VERIFY
    local_only: false

  - name: kafka
    repo: https://github.com/apache/kafka-site.git
    ref: asf-site
    commit: ""
    docs_root: "40"           # newest numeric version folder on asf-site (check it)
    license: Apache-2.0
    source_url_template: "https://kafka.apache.org/40/{path}"
    local_only: false

  - name: kubernetes
    repo: https://github.com/kubernetes/website.git
    ref: main
    commit: ""
    docs_root: content/en/docs
    license: CC-BY-4.0        # docs; code samples are Apache-2.0
    source_url_template: "https://kubernetes.io/docs/{page}/"                         # VERIFY
    local_only: false

  - name: elasticsearch-reference
    repo: https://github.com/elastic/docs-content.git
    ref: main
    commit: ""
    docs_root: "REPLACE-IN-STEP-4"
    license: CC-BY-NC-ND-4.0
    source_url_template: "https://www.elastic.co/guide/en/elasticsearch/reference/current/{page}.html"  # VERIFY
    local_only: true          # NEVER commit text, chunks or embeddings from this product
```

Two things to notice. `{page}` in a URL template becomes the file path without its extension. `{path}` keeps the extension, which Kafka needs because its pages are `.html`.

### Step 3: Ignore raw and starter folders

Append to `.gitignore`:

```gitignore
data/raw/
data/starter/
```

### Step 4: Write and run the fetch script

Create `scripts/fetch-docs.sh`:

```bash
#!/usr/bin/env bash
# scripts/fetch-docs.sh
# Sparse, shallow, pinned clones of each product's docs into data/raw/<product>.
set -euo pipefail

ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
MANIFEST="$ROOT/data/manifest.yaml"
RAW="$ROOT/data/raw"

for tool in git yq; do
  command -v "$tool" >/dev/null || { echo "missing tool: $tool" >&2; exit 1; }
done

mkdir -p "$RAW"
# Safety net: raw checkouts must never be committed.
git -C "$ROOT" check-ignore -q data/raw/ || { echo "data/raw/ must be in .gitignore" >&2; exit 1; }

field() {   # usage: field <product> <yq-expression>
  yq -r ".products[] | select(.name == \"$1\") | $2" "$MANIFEST"
}

for product in $(yq -r '.products[].name' "$MANIFEST"); do
  repo=$(field "$product" '.repo')
  ref=$(field "$product" '.ref')
  commit=$(field "$product" '.commit')
  docs_root=$(field "$product" '.docs_root')
  local_only=$(field "$product" '.local_only')
  dest="$RAW/$product"
  target="${commit:-$ref}"

  if [ "$local_only" = "true" ]; then
    echo "[$product] LOCAL ONLY: never copy its text into committed files"
  fi

  [ -d "$dest/.git" ] || { git init -q "$dest"; git -C "$dest" remote add origin "$repo"; }
  git -C "$dest" sparse-checkout set "$docs_root"
  git -C "$dest" fetch --quiet --depth 1 --filter=blob:none origin "$target"
  git -C "$dest" checkout --quiet FETCH_HEAD

  actual=$(git -C "$dest" rev-parse HEAD)
  if [ -z "$commit" ]; then
    echo "[$product] first run: set commit: \"$actual\" in data/manifest.yaml"
  elif [ "$actual" != "$commit" ]; then
    echo "[$product] SHA MISMATCH manifest=$commit actual=$actual" >&2
    exit 1
  else
    echo "[$product] pinned OK at ${actual:0:12}"
  fi
done
```

Run it:

```bash
chmod +x scripts/fetch-docs.sh
./scripts/fetch-docs.sh
```

**Expected output on the first run** (SHAs will differ):

```text
[spring-boot] first run: set commit: "4c1e0f…" in data/manifest.yaml
[spring-ai] first run: set commit: "9b27d3…" in data/manifest.yaml
[kafka] first run: set commit: "e05a71…" in data/manifest.yaml
[kubernetes] first run: set commit: "f83c2a…" in data/manifest.yaml
[elasticsearch-reference] LOCAL ONLY: never copy its text into committed files
[elasticsearch-reference] first run: set commit: "7d90be…" in data/manifest.yaml
```

Copy each SHA into its `commit:` field, then run the script again:

```text
[spring-boot] pinned OK at 4c1e0f…
```

If the Kafka step fails with an error about a missing folder, your `docs_root: "40"` does not exist on `asf-site`. Open the repository on GitHub, pick the newest numeric folder, and update the manifest.

> **Note on fetching by SHA:** GitHub allows fetching a specific commit SHA with `--depth 1`. If a host refuses that, fetch the branch first, then check out the SHA. The script's `SHA MISMATCH` check protects you either way.

### Step 5: Find the Elasticsearch folder for Chapter 6

Elasticsearch is the only product with a local-only rule, so you choose its folder by hand.

```bash
cd data/raw/elasticsearch-reference
ls                       # list top-level folders
find . -maxdepth 3 -type d | grep -Ei "search|mapping|analy|vector|bulk|alias" | head -30
cd -
```

Pick one folder that covers search and mapping basics, then set `docs_root` to it in the manifest. Re-run `fetch-docs.sh`. Keep the pick small: one folder is enough for Chapter 6. If your folders are split across two places, add a second manifest entry with the same license and `local_only: true`. The loader does not care how many entries there are.

### Step 6: Inspect the raw files before parsing them

Look at three real files, one per format. You are looking for the traps described in section 3.2.

```bash
RAW=data/raw
grep -n "^include::\|^include-code::\|^\[source" "$RAW/spring-boot/documentation/spring-boot-docs/src/docs/antora/modules/reference/pages/actuator/endpoints.adoc" | head
head -20 "$RAW/kubernetes/content/en/docs/concepts/workloads/pods/_index.md" 2>/dev/null || find "$RAW/kubernetes" -name "*.md" | head -3
grep -o "<!--#include[^>]*-->" "$RAW/kafka/40/design.html" | head -3
```

Paths in Kubernetes and Kafka may differ slightly from what you find. Use `find` and adjust. Write down two observations per format in a scratch file. You will use them in the test fixtures.

### Step 7: Write the starter list and copy the files

Create `data/starter-files.txt`. Each line is `<product>/<path relative to the product's docs_root>`. Lines starting with `#` are comments.

```text
# data/starter-files.txt - Phase 1 starter subset (paths relative to docs_root)
spring-boot/data/nosql.adoc
spring-boot/actuator/endpoints.adoc
spring-boot/io/rest-client.adoc
spring-ai/getting-started.adoc
spring-ai/api/mcp/mcp-client-boot-starter-docs.adoc
kafka/introduction.html
kafka/design.html
kafka/ops.html
kubernetes/concepts/workloads/pods/_index.md     # VERIFY path with find
# Add Elasticsearch lines after Step 5, e.g.:
# elasticsearch-reference/<path under your chosen folder>.md
```

Create `scripts/select-starter.sh`:

```bash
#!/usr/bin/env bash
# scripts/select-starter.sh - copy the files listed in data/starter-files.txt
set -euo pipefail

ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
MANIFEST="$ROOT/data/manifest.yaml"
RAW="$ROOT/data/raw"
OUT="$ROOT/data/starter"
LIST="$ROOT/data/starter-files.txt"

rm -rf "$OUT"
while IFS= read -r line; do
  line="${line%%#*}"                      # drop trailing comments
  line="$(echo "$line" | xargs)"          # trim spaces
  [ -z "$line" ] && continue

  product="${line%%/*}"
  page="${line#*/}"
  docs_root=$(yq -r ".products[] | select(.name == \"$product\") | .docs_root" "$MANIFEST")
  src="$RAW/$product/$docs_root/$page"

  [ -f "$src" ] || { echo "not found: $src (fix the path or fetch first)" >&2; exit 1; }
  mkdir -p "$OUT/$product/$(dirname "$page")"
  cp "$src" "$OUT/$product/$page"
done < "$LIST"

echo "starter files copied: $(find "$OUT" -type f | wc -l)"
```

```bash
chmod +x scripts/select-starter.sh
./scripts/select-starter.sh
```

Expected: `starter files copied: 10` (or 11 with the Elasticsearch line). If a path is wrong, the script stops and names the file.

### Step 8: Add dependencies to `pom.xml`

Spring Boot already brings SnakeYAML (for reading YAML) and JUnit 5 with AssertJ (through `spring-boot-starter-test`). Add the two libraries Boot does not manage:

```xml
<properties>
  <!-- Look up the latest stable versions on Maven Central and record them in docs/versions.md -->
  <jsoup.version>REPLACE-WITH-LATEST-STABLE</jsoup.version>
  <commonmark.version>REPLACE-WITH-LATEST-STABLE</commonmark.version>
</properties>

<dependencies>
  <dependency>
    <groupId>org.jsoup</groupId>
    <artifactId>jsoup</artifactId>
    <version>${jsoup.version}</version>
  </dependency>
  <dependency>
    <groupId>org.commonmark</groupId>
    <artifactId>commonmark</artifactId>
    <version>${commonmark.version}</version>
  </dependency>
</dependencies>
```

- **jsoup** parses HTML and lets you select elements with CSS-like selectors.
- **commonmark-java** parses Markdown into a tree of nodes, which is much safer than regular expressions.

If `import org.yaml.snakeyaml.Yaml` fails to compile, add `org.yaml:snakeyaml` without a version. Spring Boot manages it.

### Step 9: Write the shared types

All classes below go in one package, `com.example.rag.ingest`. Change the package name to match your Chapter 4 project.

`Heading.java`:

```java
package com.example.rag.ingest;

/** One heading in a document. level 1 = page title, 2 = section, 3 = subsection... */
public record Heading(int level, String title) {}
```

`ParsedDocument.java`:

```java
package com.example.rag.ingest;

import java.util.List;

/** Output of any parser: clean text plus structure, before we add metadata. */
public record ParsedDocument(
        String title,
        String text,
        List<Heading> headings,
        List<String> warnings) {}
```

`DocumentParser.java`:

```java
package com.example.rag.ingest;

/** Turns the raw text of one file into a ParsedDocument. One implementation per format. */
public interface DocumentParser {
    boolean supports(String fileName);
    ParsedDocument parse(String rawText);
}
```

`SourceDocument.java`:

```java
package com.example.rag.ingest;

import java.util.List;

/** Everything the rest of the pipeline needs to know about one source page. */
public record SourceDocument(
        String docId,          // deterministic, e.g. "spring-boot:actuator/endpoints.adoc"
        String product,        // e.g. "spring-boot"
        String title,
        String text,
        List<Heading> headings,
        String sourceUrl,      // public URL for citations (Chapter 13)
        String license,        // e.g. "Apache-2.0"
        String sourceCommit,   // pinned SHA from the manifest
        String contentSha256,  // hash of the raw file bytes (Chapter 17)
        List<String> warnings) {}
```

`ProductMeta.java`:

```java
package com.example.rag.ingest;

/** Per-product settings read from data/manifest.yaml. */
public record ProductMeta(
        String product,
        String license,
        String urlTemplate,
        String commit,
        boolean localOnly) {}
```

`TextUtil.java`:

```java
package com.example.rag.ingest;

/** Shared clean-up applied to every parser's output. */
final class TextUtil {

    private TextUtil() {}

    static String normalize(String s) {
        return s.replace("\r", "")
                .replaceAll("(?<=\\S)[ \\t\\u00A0]{2,}", " ")  // collapse inner runs of spaces
                .replaceAll("[ \\t]+\\n", "\n")                // drop trailing spaces
                .replaceAll("\\n{3,}", "\n\n")                 // at most one blank line
                .strip();
    }
}
```

We collapse only *inside* a line, so the indentation of code blocks survives.

`ManifestReader.java`:

```java
package com.example.rag.ingest;

import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import org.yaml.snakeyaml.Yaml;

public final class ManifestReader {

    private ManifestReader() {}

    @SuppressWarnings("unchecked")
    public static Map<String, ProductMeta> read(Path manifest) throws IOException {
        try (InputStream in = Files.newInputStream(manifest)) {
            Map<String, Object> root = new Yaml().load(in);
            List<Map<String, Object>> products = (List<Map<String, Object>>) root.get("products");

            Map<String, ProductMeta> result = new LinkedHashMap<>();
            for (Map<String, Object> p : products) {
                String name = (String) p.get("name");
                String commit = (String) p.getOrDefault("commit", "");
                if (commit == null || commit.isBlank()) {
                    throw new IllegalStateException(name + " is not pinned: run scripts/fetch-docs.sh");
                }
                result.put(name, new ProductMeta(
                        name,
                        (String) p.get("license"),
                        (String) p.get("source_url_template"),
                        commit,
                        Boolean.TRUE.equals(p.get("local_only"))));
            }
            return result;
        }
    }
}
```

### Step 10: Write the three parsers

`AsciiDocParser.java`:

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

/**
 * Minimal AsciiDoc reader for Antora pages.
 * Keeps titles, headings and text. Drops macros we cannot resolve and records them as warnings.
 * It does NOT follow include:: (that would need the whole Antora module), so it never reads
 * other files. Safety first.
 */
public final class AsciiDocParser implements DocumentParser {

    private static final Pattern HEADING = Pattern.compile("^(={1,6})\\s+(.+?)\\s*$");
    private static final Pattern IMAGE = Pattern.compile("^image::.*$");
    private static final Pattern DOC_ATTRIBUTE = Pattern.compile("^:[\\w-]+:.*$");
    private static final Pattern BLOCK_ATTRIBUTE = Pattern.compile("^\\[[^\\]]*]\\s*$");
    private static final Pattern XREF = Pattern.compile("xref:[^\\[\\s]+\\[([^\\]]*)]");
    private static final Pattern LINK = Pattern.compile("(?:link:)?(https?://[^\\[\\s]+)\\[([^\\]]*)]");

    @Override
    public boolean supports(String fileName) {
        return fileName.endsWith(".adoc");
    }

    @Override
    public ParsedDocument parse(String raw) {
        List<Heading> headings = new ArrayList<>();
        List<String> warnings = new ArrayList<>();
        StringBuilder out = new StringBuilder();
        String openDelimiter = null;   // "----" or "...." while inside a listing block

        for (String line : raw.split("\\R", -1)) {
            if (openDelimiter != null) {
                if (line.equals(openDelimiter)) {
                    openDelimiter = null;
                } else {
                    out.append(line).append('\n');   // keep code text, never read it as a heading
                }
                continue;
            }
            if (line.equals("----") || line.equals("....")) {
                openDelimiter = line;
                continue;
            }
            if (line.startsWith("include::") || line.startsWith("include-code::")) {
                warnings.add("skipped " + line.strip());
                continue;
            }
            if (IMAGE.matcher(line).matches()
                    || DOC_ATTRIBUTE.matcher(line).matches()
                    || BLOCK_ATTRIBUTE.matcher(line).matches()) {
                continue;
            }
            Matcher h = HEADING.matcher(line);
            if (h.matches()) {
                String title = cleanInline(h.group(2));
                headings.add(new Heading(h.group(1).length(), title));   // "=" count = level
                out.append(title).append("\n\n");
                continue;
            }
            out.append(cleanInline(line)).append('\n');
        }

        String title = headings.stream()
                .filter(x -> x.level() == 1)
                .map(Heading::title)
                .findFirst()
                .orElse(null);
        return new ParsedDocument(title, TextUtil.normalize(out.toString()), headings, warnings);
    }

    static String cleanInline(String s) {
        String r = XREF.matcher(s).replaceAll("$1");   // xref:path[text] -> text
        return LINK.matcher(r).replaceAll("$2");       // https://url[text] -> text
    }
}
```

`MarkdownParser.java`:

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import org.commonmark.node.AbstractVisitor;
import org.commonmark.node.Node;
import org.commonmark.parser.Parser;
import org.commonmark.renderer.text.TextContentRenderer;

/** Markdown reader (commonmark-java). Strips Hugo front matter and shortcodes first. */
public final class MarkdownParser implements DocumentParser {

    private static final Pattern FRONT_MATTER = Pattern.compile("\\A---\\R(.*?)\\R---\\R", Pattern.DOTALL);
    private static final Pattern FM_TITLE = Pattern.compile("(?m)^title:\\s*\"?([^\"\\r\\n]+?)\"?\\s*$");
    private static final Pattern HUGO_SHORTCODE = Pattern.compile("\\{\\{[<%].*?[>%]\\}\\}");

    @Override
    public boolean supports(String fileName) {
        return fileName.endsWith(".md");
    }

    @Override
    public ParsedDocument parse(String raw) {
        String frontMatterTitle = null;
        String body = raw;

        Matcher fm = FRONT_MATTER.matcher(raw);
        if (fm.find()) {
            Matcher t = FM_TITLE.matcher(fm.group(1));
            if (t.find()) {
                frontMatterTitle = t.group(1).strip();
            }
            body = raw.substring(fm.end());
        }
        body = HUGO_SHORTCODE.matcher(body).replaceAll("");

        Node doc = Parser.builder().build().parse(body);
        TextContentRenderer renderer = TextContentRenderer.builder().build();

        List<Heading> headings = new ArrayList<>();
        doc.accept(new AbstractVisitor() {
            @Override
            public void visit(org.commonmark.node.Heading h) {
                headings.add(new Heading(h.getLevel(), renderer.render(h).strip()));
            }
        });

        String title = frontMatterTitle;
        if (title == null) {
            title = headings.stream()
                    .filter(h -> h.level() == 1)
                    .map(Heading::title)
                    .findFirst()
                    .orElse(null);
        }
        return new ParsedDocument(title, TextUtil.normalize(renderer.render(doc)), headings, List.of());
    }
}
```

`HtmlParser.java`:

```java
package com.example.rag.ingest;

import java.util.ArrayList;
import java.util.List;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import org.jsoup.Jsoup;
import org.jsoup.nodes.Document;
import org.jsoup.nodes.Element;

/** HTML reader (jsoup). Removes navigation and scripts, then reads the main content only. */
public final class HtmlParser implements DocumentParser {

    private static final Pattern SSI_INCLUDE = Pattern.compile("<!--#include[^>]*-->");
    private static final String NOISE = "script, style, noscript, nav, header, footer";

    @Override
    public boolean supports(String fileName) {
        return fileName.endsWith(".html");
    }

    @Override
    public ParsedDocument parse(String raw) {
        List<String> warnings = new ArrayList<>();
        Matcher ssi = SSI_INCLUDE.matcher(raw);
        while (ssi.find()) {
            warnings.add("skipped " + ssi.group());
        }
        String cleaned = SSI_INCLUDE.matcher(raw).replaceAll("");

        Document doc = Jsoup.parse(cleaned);
        doc.select(NOISE).remove();
        Element main = findMain(doc);

        List<Heading> headings = new ArrayList<>();
        for (Element h : main.select("h1, h2, h3, h4, h5, h6")) {
            headings.add(new Heading(h.tagName().charAt(1) - '0', h.text().strip()));
        }

        String title = doc.title().isBlank() ? null : doc.title().strip();
        return new ParsedDocument(title, TextUtil.normalize(main.text()), headings, warnings);
    }

    /** Pick the first main-content container that exists. Order matters: first match wins. */
    private static Element findMain(Document doc) {
        for (String selector : List.of("main", "article", "#content", "div.content")) {
            Element e = doc.selectFirst(selector);
            if (e != null) {
                return e;
            }
        }
        return doc.body();
    }
}
```

Note: `findMain` checks selectors one by one instead of one combined selector. A combined selector would return `body`, which comes first in document order.

### Step 11: Write the loader

`DocumentLoader.java`:

```java
package com.example.rag.ingest;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.ArrayList;
import java.util.HexFormat;
import java.util.List;
import java.util.Map;

/** Reads files from data/starter and produces SourceDocument records. */
public final class DocumentLoader {

    private final Path baseDir;                        // e.g. data/starter
    private final Map<String, ProductMeta> products;
    private final List<DocumentParser> parsers = List.of(
            new AsciiDocParser(), new MarkdownParser(), new HtmlParser());

    public DocumentLoader(Path baseDir, Map<String, ProductMeta> products) {
        this.baseDir = baseDir.toAbsolutePath().normalize();
        this.products = products;
    }

    /** starterPath looks like "spring-boot/actuator/endpoints.adoc". */
    public SourceDocument load(String starterPath) throws IOException {
        int slash = starterPath.indexOf('/');
        if (slash < 0) {
            throw new IllegalArgumentException("expected <product>/<page>: " + starterPath);
        }
        String product = starterPath.substring(0, slash);
        String page = starterPath.substring(slash + 1);

        ProductMeta meta = products.get(product);
        if (meta == null) {
            throw new IllegalArgumentException("unknown product: " + product);
        }

        Path file = baseDir.resolve(starterPath).normalize();
        if (!file.startsWith(baseDir)) {
            throw new IllegalArgumentException("path escapes base dir: " + starterPath);
        }

        String fileName = file.getFileName().toString();
        DocumentParser parser = parsers.stream()
                .filter(p -> p.supports(fileName))
                .findFirst()
                .orElseThrow(() -> new IllegalArgumentException("no parser for " + fileName));

        String raw = Files.readString(file, StandardCharsets.UTF_8);
        ParsedDocument parsed = parser.parse(raw);

        return new SourceDocument(
                product + ":" + page,
                product,
                parsed.title() != null ? parsed.title() : fileName,
                parsed.text(),
                parsed.headings(),
                buildUrl(meta.urlTemplate(), page),
                meta.license(),
                meta.commit(),
                sha256(raw),
                parsed.warnings());
    }

    public List<SourceDocument> loadAll(Path starterList) throws IOException {
        List<SourceDocument> docs = new ArrayList<>();
        for (String line : Files.readAllLines(starterList, StandardCharsets.UTF_8)) {
            String s = line.strip();
            if (s.isEmpty() || s.startsWith("#")) {
                continue;
            }
            docs.add(load(s));
        }
        return docs;
    }

    static String buildUrl(String template, String page) {
        String noExt = page.replaceFirst("\\.(adoc|md|html)$", "");
        return template.replace("{path}", page).replace("{page}", noExt);
    }

    static String sha256(String content) {
        try {
            byte[] digest = MessageDigest.getInstance("SHA-256")
                    .digest(content.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(digest);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException("SHA-256 not available", e);
        }
    }
}
```

Note the loader uses `Files.readString(file, UTF_8)` and never the platform default. A Windows machine would otherwise read files with a different encoding.

### Step 12: Write the tests

Tests use text blocks, so no fixture files need to be committed. Fixtures are our own invented text, not Elasticsearch content.

`AsciiDocParserTest.java`:

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;

class AsciiDocParserTest {

    private static final String FIXTURE = """
            = Spring Boot Test Page
            :page-section-summary-toc: 1

            include::partial$intro.adoc[]

            == Endpoints

            Use xref:actuator/index.adoc[the actuator] to see endpoints.

            [source,java]
            ----
            == not a heading inside code
            ----

            === Details
            See https://example.com/docs[the example] for more.
            """;

    @Test
    void extractsTitleHeadingsAndLevels() {
        ParsedDocument d = new AsciiDocParser().parse(FIXTURE);

        assertThat(d.title()).isEqualTo("Spring Boot Test Page");
        assertThat(d.headings()).containsExactly(
                new Heading(1, "Spring Boot Test Page"),
                new Heading(2, "Endpoints"),
                new Heading(3, "Details"));
    }

    @Test
    void keepsCodeTextButNeverTreatsItAsHeading() {
        ParsedDocument d = new AsciiDocParser().parse(FIXTURE);

        assertThat(d.text()).contains("== not a heading inside code");
        assertThat(d.headings()).noneMatch(h -> h.title().contains("inside code"));
    }

    @Test
    void replacesMacrosAndRecordsSkippedIncludes() {
        ParsedDocument d = new AsciiDocParser().parse(FIXTURE);

        assertThat(d.text()).contains("the actuator").doesNotContain("xref:");
        assertThat(d.text()).contains("the example").doesNotContain("https://example.com/docs[");
        assertThat(d.text()).doesNotContain("include::").doesNotContain("[source,java]");
        assertThat(d.warnings()).hasSize(1);
    }
}
```

`MarkdownParserTest.java`:

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;

class MarkdownParserTest {

    private static final String FIXTURE = """
            ---
            title: "Pods"
            weight: 20
            ---
            {{< feature-state state="stable" >}}

            # Pods

            A Pod is the smallest deployable unit.

            ## Lifecycle

            {{% note %}}
            Pods are not durable.
            {{% /note %}}
            """;

    @Test
    void usesFrontMatterTitleAndKeepsHeadingLevels() {
        ParsedDocument d = new MarkdownParser().parse(FIXTURE);

        assertThat(d.title()).isEqualTo("Pods");
        assertThat(d.headings()).containsExactly(
                new Heading(1, "Pods"),
                new Heading(2, "Lifecycle"));
    }

    @Test
    void stripsFrontMatterAndShortcodes() {
        ParsedDocument d = new MarkdownParser().parse(FIXTURE);

        assertThat(d.text()).doesNotContain("{{").doesNotContain("weight");
        assertThat(d.text()).contains("smallest deployable unit").contains("Pods are not durable");
    }
}
```

`HtmlParserTest.java`:

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;

import org.junit.jupiter.api.Test;

class HtmlParserTest {

    private static final String FIXTURE = """
            <!doctype html>
            <html><head><title>Kafka Design</title><script>var x = 1;</script></head>
            <body>
            <nav>Site menu Home Docs</nav>
            <!--#include virtual="/includes/header.html" -->
            <div class="content"><main>
            <h1>Design</h1>
            <p>Kafka stores records in <b>partitions</b>.</p>
            <h2>Replication</h2>
            <p>Each partition has replicas.</p>
            </main></div>
            <footer>Copyright notice</footer>
            </body></html>
            """;

    @Test
    void readsTitleHeadingsAndMainContentOnly() {
        ParsedDocument d = new HtmlParser().parse(FIXTURE);

        assertThat(d.title()).isEqualTo("Kafka Design");
        assertThat(d.headings()).containsExactly(new Heading(1, "Design"), new Heading(2, "Replication"));
        assertThat(d.text()).contains("partitions").contains("replicas");
    }

    @Test
    void removesNavigationScriptsFooterAndIncludeComments() {
        ParsedDocument d = new HtmlParser().parse(FIXTURE);

        assertThat(d.text()).doesNotContain("Site menu").doesNotContain("Copyright").doesNotContain("var x");
        assertThat(d.warnings()).hasSize(1);
    }
}
```

`DocumentLoaderTest.java`:

```java
package com.example.rag.ingest;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Map;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.io.TempDir;

class DocumentLoaderTest {

    @TempDir
    Path tmp;

    private static final ProductMeta SPRING = new ProductMeta(
            "spring-boot", "Apache-2.0",
            "https://docs.spring.io/spring-boot/reference/{page}.html",
            "abc123def456", false);

    @Test
    void buildsSourceDocumentWithMetadataAndUrl() throws Exception {
        Path page = tmp.resolve("spring-boot/actuator/endpoints.adoc");
        Files.createDirectories(page.getParent());
        Files.writeString(page, "= Endpoints Page\n\n== Health\n\nHealth information.\n");

        SourceDocument doc = new DocumentLoader(tmp, Map.of("spring-boot", SPRING))
                .load("spring-boot/actuator/endpoints.adoc");

        assertThat(doc.docId()).isEqualTo("spring-boot:actuator/endpoints.adoc");
        assertThat(doc.product()).isEqualTo("spring-boot");
        assertThat(doc.title()).isEqualTo("Endpoints Page");
        assertThat(doc.sourceUrl())
                .isEqualTo("https://docs.spring.io/spring-boot/reference/actuator/endpoints.html");
        assertThat(doc.license()).isEqualTo("Apache-2.0");
        assertThat(doc.sourceCommit()).isEqualTo("abc123def456");
        assertThat(doc.contentSha256()).hasSize(64);
    }

    @Test
    void sameInputGivesSameHash() throws Exception {
        Path page = tmp.resolve("spring-boot/a.adoc");
        Files.writeString(page, "= A\n");
        DocumentLoader loader = new DocumentLoader(tmp, Map.of("spring-boot", SPRING));

        assertThat(loader.load("spring-boot/a.adoc").contentSha256())
                .isEqualTo(loader.load("spring-boot/a.adoc").contentSha256());
    }

    @Test
    void rejectsPathsThatEscapeTheBaseDirectory() {
        DocumentLoader loader = new DocumentLoader(tmp, Map.of("spring-boot", SPRING));

        assertThatThrownBy(() -> loader.load("spring-boot/../../etc/passwd"))
                .isInstanceOf(IllegalArgumentException.class);
    }
}
```

### Step 13: Run the tests

```bash
./mvnw test
```

Expected: `Tests run: 8, Failures: 0, Errors: 0` (3 AsciiDoc + 2 Markdown + 2 HTML + 3 loader = 10, so expect **10** tests). If a count differs, check the test class list.

If the Markdown test fails on the title, check that `TextContentRenderer` renders headings without the `#` markers. If the HTML test fails on the title, print `doc.title()` and compare with the `<title>` tag.

### Step 14: Run the ingestion smoke demo

`IngestDemo.java` (in `src/main/java/com/example/rag/ingest/`):

```java
package com.example.rag.ingest;

import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

/** Prints a per-product summary of the starter subset. Run from the repository root. */
public final class IngestDemo {

    public static void main(String[] args) throws Exception {
        Path data = Path.of("data");
        Map<String, ProductMeta> products = ManifestReader.read(data.resolve("manifest.yaml"));
        DocumentLoader loader = new DocumentLoader(data.resolve("starter"), products);
        List<SourceDocument> docs = loader.loadAll(data.resolve("starter-files.txt"));

        System.out.printf("loaded %d documents%n", docs.size());
        docs.stream()
                .collect(Collectors.groupingBy(SourceDocument::product, TreeMap::new, Collectors.toList()))
                .forEach((product, list) -> System.out.printf(
                        "  %-14s docs=%d chars=%,d warnings=%d%n",
                        product,
                        list.size(),
                        list.stream().mapToInt(d -> d.text().length()).sum(),
                        list.stream().mapToInt(d -> d.warnings().size()).sum()));
    }
}
```

Run it:

```bash
./mvnw -q compile exec:java -Dexec.mainClass=com.example.rag.ingest.IngestDemo
```

Expected output (numbers will differ):

```text
loaded 10 documents
  kafka          docs=3 chars=41,200 warnings=0
  kubernetes     docs=1 chars=6,850 warnings=0
  spring-ai      docs=2 chars=18,430 warnings=0
  spring-boot    docs=3 chars=22,710 warnings=6
```

Check two things. First, every warning names a real construct you can point to in the raw file. Second, no product shows `chars=0`, which would mean the parser found no content.

### Step 15: Commit

```bash
git add scripts/ data/manifest.yaml data/starter-files.txt .gitignore pom.xml src/
git status          # confirm NO data/raw or data/starter files appear
git commit -m "ch06: fetch pinned docs, parse AsciiDoc/Markdown/HTML into SourceDocument"
git tag ch06
```

Run `git status` before the commit. If `data/raw` or `data/starter` appears, stop, fix `.gitignore`, and unstage with `git rm -r --cached data/raw data/starter`.

---

## 6. Production notes

**Upstream changes break parsers, quietly.** A Spring Boot maintainer renames a folder, or Kafka adds a new version directory. Pinning protects you from surprise, but when you re-pin, expect parser failures. Keep the procedure: bump the SHA, re-run `fetch-docs.sh`, re-run the loader, and diff the `SourceDocument` text before indexing (Chapter 8 makes this easy).

**Parser changes look like content changes.** If you fix a parser bug, the text changes but the source did not. That is why the content hash covers raw bytes, and why Chapter 19 will add a `parser_version` field. Without it, a re-index would silently skip documents whose source bytes are identical but whose extracted text is now different.

**Warnings are data, not noise.** Each skipped macro is a small loss of meaning. Count them per document and per product, and show the totals in the ingestion report. A sudden jump in warnings after a re-pin is an early signal of a format change.

**Generated content and huge tables.** Kafka's configuration reference is a large generated table. It is often low-value for question answering, but it can dominate your chunk count. Decide on a rule: exclude specific generated pages by path in `starter-files.txt`, rather than deleting table rows from the parser.

**Code blocks lose line breaks in HTML.** `Element.text()` collapses whitespace, so multi-line `<pre>` code in Kafka pages becomes one long line. The extra-practice exercise below fixes this. Chapter 7 chunking also depends on code keeping its line breaks.

**Security: docs are untrusted text.** Documentation is written by humans, and in later chapters a document could contain text that tries to instruct the model (Chapter 23). Two rules from this chapter already help. The AsciiDoc parser does not follow `include::`, so it never reads files outside the starter folder. The loader rejects any path that escapes its base directory.

**Licensing is enforced in code, not only in a README.** `local_only: true` is recorded in the manifest. Chapter 8 will refuse to index a local-only product into any index that is not local. Put the rule where it can fail.

**Encoding and line endings.** Always read with an explicit charset (UTF-8 here). The parsers split on `\R`, which matches Windows, Unix and old Mac line endings.

**Determinism is testable.** Parse the same file twice and compare outputs. Snapshot tests on a few real files catch accidental parser changes early.

---

## 7. Common mistakes

1. **Pinning by branch name.** Your index changes when someone pushes to `main`, and you cannot tell why retrieval got worse. Always pin a SHA.
2. **Committing `data/raw` or `data/starter`.** Especially Elasticsearch text. The license issue in section 3.7 is real. Keep the ignore rule and check `git status` before every commit.
3. **Parsing HTML or AsciiDoc with regular expressions alone.** Regex works for the small rules in this chapter, but it breaks on nested tags and multi-line blocks. Use a real parser (jsoup for HTML, commonmark for Markdown) wherever you can.
4. **Removing code blocks along with markup.** Code is often the most valuable content in technical docs. Keep the text inside blocks and drop only the delimiters.
5. **Treating a `== ...` line inside a code block as a heading.** It pollutes the heading tree and the chunker. Our test `keepsCodeTextButNeverTreatsItAsHeading` guards against it.
6. **Mixing heading level conventions.** If AsciiDoc level 1 means "section" in one parser and "title" in another, chunking in Chapter 7 splits in the wrong places. Keep one convention.
7. **Getting `source_url` wrong.** A wrong URL shows up in every citation. Check three generated URLs by hand against the live docs site before you trust the template. Hugo `_index.md` files usually need a rule that strips `_index` from the path.
8. **Silent empty output.** A parser that returns empty text for an unfamiliar layout looks like success. Check `chars` per product in the demo.
9. **Reading files with the platform default charset.** Use `StandardCharsets.UTF_8` explicitly.
10. **Using `Files.readAllLines` on a huge file without thinking.** Fine for documentation pages, dangerous for logs. Keep an eye on file size when you add sources.

---

## 8. Checkpoint

### Questions (answer in your own words)

1. Why is a commit SHA safer than a branch name for a documentation index? Give one concrete failure a branch name could cause.
2. Why does `contentSha256` hash the raw file bytes instead of the parsed text? What would break in Chapter 17 if we hashed the parsed text?
3. Why does `docId` use `product:page` instead of a random UUID? What goes wrong in Chapter 8 with random IDs when you run ingestion twice?
4. Why does our AsciiDoc parser record a warning and skip an `include::` line instead of following it? Name two risks that following it would create.
5. Name the one Elasticsearch-related rule that must hold even if you never publish the repository, and say where in this chapter it is enforced.

### Small exercise (about 90 minutes)

**Keep line breaks inside `<pre>` blocks in `HtmlParser`.**

1. Add a fixture to `HtmlParserTest` with a `<pre>` block containing three lines of code, for example:

   ```html
   <pre>line one
     indented line two
   line three</pre>
   ```

2. Write a failing test asserting that the text still contains `line one\n  indented line two\nline three`.
3. Fix the parser. Hint: before calling `main.text()`, replace each `pre` element's content with a text node that holds `wholeText()`, or read `pre.wholeText()` separately and merge it into the result. Pick one approach and explain why in the commit message.
4. Make sure all earlier tests still pass.

**Stretch:** make `AsciiDocParser` count `ifdef::` and `ifndef::` lines as a warning type of their own, and add a test.

---

## 9. Interview and portfolio angle

### How to explain this chapter in an interview (about 60 seconds)

> "I built ingestion for official documentation from five products in three formats. Every source is pinned to a commit SHA, so the index is reproducible. Each format has a small dedicated parser that keeps heading structure, because the chunker splits on headings. I deliberately chose dedicated parsers over a general extraction library for the main path, because general tools flatten structure, and I kept a licensing rule in code, not just in a README: one source is local-only, and the pipeline enforces that."

Follow-up questions you should be ready for:

- *"Why not Apache Tika?"* Tika is good for mixed, unknown formats such as PDFs. Our formats are known, and structure matters more than breadth here. We would add Tika for PDF or Office sources.
- *"How do you know the parsers are correct?"* Unit tests with fixtures for each format, a per-product summary that flags empty output, and warnings for everything skipped.
- *"What happens when the upstream docs change?"* The SHA stays fixed until we change it on purpose. Changing it is a reviewed commit, and the diff of parsed text shows the impact before re-indexing.

### What to put in the GitHub README (copy and adapt)

```markdown
## Document ingestion

Documentation is fetched from official repositories at pinned commit SHAs
(`data/manifest.yaml`), using sparse, shallow clones (`scripts/fetch-docs.sh`).
Three parsers (AsciiDoc, Markdown, HTML) produce a normalized `SourceDocument`
with heading structure, product, source URL, license and commit. Each document
carries its license for attribution. Local-only sources are never committed.

Known limits: the AsciiDoc parser does not resolve `include::` macros, and HTML
code blocks lose line breaks (tracked as a known issue).
```

---

## 10. Summary

- **Parsing** turns three markup formats into clean text plus heading structure and metadata; the structure is what makes good chunking possible in Chapter 7.
- **Pinned, sparse, shallow clones** make the source material reproducible and small. A commit SHA is a permanent snapshot, a branch is a moving label.
- **Dedicated parsers beat a general extractor** for this bundle because they keep headings and skip navigation. Tika stays in the plan for PDFs.
- **`SourceDocument` is the contract** between this chapter and the index: deterministic IDs, source URL, license, commit and a raw-bytes hash.
- **Licensing is enforced in the pipeline** (local-only flag, gitignored folders, a safety check in the fetch script), so the rule holds when you are not thinking about it.

---

## Next chapter: Chapter 7, Chunking

You now have clean `SourceDocument` records with headings. Chapter 7 splits each document into chunks of a sensible size, with overlap, and keeps each chunk's heading path, so that a retrieved chunk can say where it came from. You will also produce a chunk statistics report (count and token-size histogram). This is where the heading levels from this chapter pay off.

---

## Progress note (for curriculum.md section 9)

```markdown
### Ch 6 — Document acquisition and parsing
- Done: fetch-docs.sh (sparse, shallow, SHA-pinned) and select-starter.sh; manifest.yaml for 5 products; ProductMeta, ManifestReader, DocumentLoader, SourceDocument; AsciiDoc, Markdown and HTML parsers with tests (10 passing); tag ch06.
- Decided: dedicated parsers over Tika for v0.1 (keep heading structure for Ch 7); heading level = marker count in every parser; contentSha256 over raw bytes; docId = product:page; Elasticsearch local-only and never committed.
- Next / open: Ch 7 chunker uses headings; verify Spring Boot, Spring AI, Kubernetes and Elasticsearch URL templates against live pages; record jsoup and commonmark versions in docs/versions.md; fix HTML <pre> line breaks; choose the Elasticsearch docs_root.
```

---

## Versions assumed

| Component | Version | Notes |
|---|---|---|
| Java | 21 | Same as Chapters 4–5. |
| Spring Boot | 4.1.0 | From the Chapter 4 decision. Supplies JUnit 5, AssertJ (via `spring-boot-starter-test`) and SnakeYAML. |
| Spring AI | 2.0.0 | Not used in this chapter. Introduced in Chapter 8. |
| Elasticsearch | 9.x (pinned in `.env` from Chapter 4) | Not used in this chapter. The `chunks_v1` mapping from Chapter 5 defines the fields we target. |
| Git | 2.34 or newer | Needed for `sparse-checkout set` and partial clones. |
| yq | v4 (mikefarah) | Used by the shell scripts. The Python `yq` syntax differs. |
| jsoup | latest stable (not verified in this chapter) | Replace the placeholder and record the version in `docs/versions.md`. |
| commonmark-java | latest stable (not verified in this chapter) | Replace the placeholder and record the version in `docs/versions.md`. |

**Verification note:** I did not check the latest jsoup and commonmark-java releases, nor the current public URL patterns for the Spring, Kubernetes and Elasticsearch docs, while writing this chapter. Those items are marked **VERIFY** or **REPLACE** in the manifest and pom. Check them before you pin. Chapter 4's `docs/versions.md` is the right place to record the results.
