# curriculum.md — RAG Knowledge Assistant (Learning + Build Journey)

> **Source of truth** for chapter order and scope. Every chapter is generated in a fresh chat, using the Project instructions and this file.
> Owner: Hashar · Last updated: 2026-10-22 · Stack: Java, Spring Boot, Spring AI, Elasticsearch, PostgreSQL, Kafka, Redis, Spring Batch, Docker Compose → Kubernetes

---

## 1. How to use this file

1. Open a **fresh chat per chapter**. Say: *"Write Chapter N."* Attach only the earlier chapters it directly builds on (see "Builds on" hints in the chapter tables).
2. Finish the chapter's **checkpoint** and **commit the code** with the suggested tag.
3. Paste the chapter's 3-line **progress note** under the chapter in section 9 (or in the Notes column).
4. Update the **Progress table** (section 10).

**Rhythm for under 5 hours/week:** one chapter = one or two weekly sessions. Session A (about 2h): read concepts and run the hands-on. Session B (about 2–3h): production notes, checkpoint exercise, README snippet. A chapter listed as 4h fits one week; a 6–7h chapter is split across two weeks.

**Skill-gap legend**

| Tag | Gap |
|---|---|
| **SAI** | Spring AI |
| **RED** | Redis |
| **SB** | Spring Batch |
| **AG** | Agentic tooling (MCP, agents) |
| **SD** | System design |
| **COM** | Communication (writing, diagrams, interview storytelling) |

**Versions:** I do not pin versions in this file because Spring AI, Spring Boot and Elasticsearch move fast. Chapter 4 verifies and pins the exact versions (Java, Spring Boot, Spring AI, Elasticsearch, client library) and records them in `docs/versions.md`. Every later chapter states which versions it assumed.

---

## 2. Honest planning notes (decisions I would challenge)

- **Total effort is about 133 hours, roughly 27 weeks at 5h/week.** That is a long project for a portfolio piece. Do not wait until the end to go public.
- **Publish early.** Make the repo public at **v0.1 after Chapter 9 (about 35 hours, roughly 7 weeks)**, with a README. Then improve in the open. A public, working naive RAG beats a private perfect one.
- **One change from your brief: I moved the golden test set before hybrid search.** Your brief lists it after citations and "I don't know". But hybrid search, filters and reranking are all claims like "this is better". Without a measurement you cannot prove it, and "I improved hit-rate from 0.62 to 0.81" is the best interview sentence this project can give you. So Chapter 10 builds the evaluation harness, and Chapters 11–15 each report a before/after number.
- **Spring AI vs hand-rolled retrieval.** Spring AI is great for the model layer (chat, embeddings, advisors, memory, MCP). For retrieval, hybrid search with filters and RRF needs Elasticsearch features the generic `VectorStore` abstraction may not expose fully. Chapter 9 uses Spring AI's abstractions first, then Chapter 11 decides honestly whether to keep them or drop to the Elasticsearch Java client for retrieval. Either outcome is a fine interview story.
- **Elasticsearch docs are not freely redistributable** (see section 3). This affects what you can put in a public repo. Plan for it from day one.
- **Kafka and Spring Batch are in the plan because you want to learn them, not because the data volume needs them.** About 40–5,000 doc files do not require Kafka. Chapters 18–19 should say so out loud and frame the design as "what I would do at 100× scale". That is a stronger interview answer than pretending it is needed.
- **Agentic Phase 5 is short on purpose.** Two chapters give you a working MCP server plus a small agent, which is the portfolio signal for your "AI tooling builder" goal. Go deeper later if it pays off.

---

## 3. Document acquisition

All sources below were checked while writing this file. Re-check the license and path when you clone, because repositories get reorganized.

### 3.1 Official sources and licenses

| Product | Official source | Format | Path to the docs | License (what I verified) |
|---|---|---|---|---|
| **Spring Boot** | `github.com/spring-projects/spring-boot` | AsciiDoc (Antora) | Current main: `documentation/spring-boot-docs/src/docs/antora/modules/reference/pages` ✔. Older 3.x branches use `spring-boot-project/spring-boot-docs/src/docs/antora/...` (Boot 3.3+ uses Antora). | Apache License 2.0 (source file headers). |
| **Spring AI** | `github.com/spring-projects/spring-ai` | AsciiDoc (Antora) | `spring-ai-docs/src/main/antora/modules/ROOT/pages` ✔ | Apache License 2.0 (confirm the repo `LICENSE` when cloning). |
| **Apache Kafka** | `github.com/apache/kafka-site`, branch `asf-site` (the published docs, in version folders such as `40/`). The `docs/` folder in `github.com/apache/kafka` is the source, but its README says it must be previewed with kafka-site. | HTML (with Apache SSI `<!--#include -->` comments) | `<version-folder>/` for example `introduction.html`, `design.html`, `ops.html`, `security.html`, `quickstart.html` ✔ | Apache License 2.0 (Apache Software Foundation project). |
| **Elasticsearch** | `github.com/elastic/docs-content` (the current Markdown docs source for elastic.co/docs) | Markdown | Explore in Chapter 6 (for example the search, manage-data and reference areas). | **CC BY-NC-ND 4.0** ✔ (stated in the repo README). See the warning below. |
| **Kubernetes** | `github.com/kubernetes/website` | Markdown (Hugo) | `content/en/docs/` | **CC BY 4.0** for docs (the site footer says "Documentation Distributed under CC BY 4.0"); code samples are Apache 2.0. |

✔ = path or license confirmed from current repository/site material while preparing this file.

### 3.2 License warning about Elasticsearch docs (read this)

`elastic/docs-content` is **Attribution-NonCommercial-NoDerivs**. That has two consequences:

1. **NoDerivatives:** chunked text, embeddings and index dumps are arguably "adapted material". I am not a lawyer, and this is a gray area, but the safe approach is: **never commit Elasticsearch doc text, chunks or embeddings to your public GitHub repo.**
2. **NonCommercial:** fine for personal learning; do not build a hosted public demo on it.

**What to do:**
- Commit only the *downloader script* and the manifest (repo URL, commit SHA, path list), never the content.
- Keep `data/raw/elasticsearch/` in `.gitignore`.
- Keep Elasticsearch as a product in the corpus for your local work and demos you record privately.
- For anything public (screenshots, demo video), prefer questions answered from Spring Boot, Spring AI, Kafka and Kubernetes content, and show Elasticsearch answers only as short attributed excerpts, or skip them.
- If you want a fully public hosted demo later, swap in another permissively licensed product (verify its license first). The `product` metadata design makes this a data change, not a code change.

The Apache 2.0 and CC BY 4.0 sources can be redistributed with attribution. Store `source_url`, `license` and `source_commit` as metadata on every document, and show attribution in the answer UI and README.

### 3.3 Folder structure

```
rag-assistant/
├── data/
│   ├── manifest.yaml            # COMMITTED: product, repo URL, tag/commit SHA, license, path filter
│   ├── starter-files.txt        # COMMITTED: ~40-50 relative paths for Phase 1 (paths only)
│   ├── raw/                     # GITIGNORED: full sparse checkouts
│   │   ├── spring-boot/<tag>/
│   │   ├── spring-ai/<tag>/
│   │   ├── kafka/<version>/
│   │   ├── elasticsearch/<commit>/
│   │   └── kubernetes/<commit>/
│   └── starter/                 # GITIGNORED (Elasticsearch part must never be committed)
│       └── <product>/<file>
├── scripts/
│   ├── fetch-docs.sh            # sparse clone per product, pinned
│   └── select-starter.sh        # copies files listed in starter-files.txt into data/starter
├── eval/
│   └── golden-set.yaml          # COMMITTED (Chapter 10): your own questions
└── ...
```

### 3.4 Fast setup (target: under 30 minutes)

Use a **sparse, shallow clone** so you only download the docs folder, not whole repositories.

```bash
mkdir -p data/raw && cd data/raw

# Spring AI (docs path verified)
git clone --depth 1 --filter=blob:none --sparse https://github.com/spring-projects/spring-ai.git spring-ai
git -C spring-ai sparse-checkout set spring-ai-docs/src/main/antora/modules/ROOT/pages

# Spring Boot (current main layout; for a 3.x tag use the spring-boot-project/... path instead)
git clone --depth 1 --filter=blob:none --sparse https://github.com/spring-projects/spring-boot.git spring-boot
git -C spring-boot sparse-checkout set documentation/spring-boot-docs/src/docs/antora/modules/reference/pages

# Kubernetes
git clone --depth 1 --filter=blob:none --sparse https://github.com/kubernetes/website.git kubernetes
git -C kubernetes sparse-checkout set content/en/docs

# Kafka (published docs; check which numeric folder is newest with `ls`)
git clone --depth 1 --branch asf-site --filter=blob:none --sparse https://github.com/apache/kafka-site.git kafka
git -C kafka sparse-checkout set 40    # replace 40 with the newest version folder you see

# Elasticsearch (LOCAL ONLY, never commit; see 3.2)
git clone --depth 1 --filter=blob:none --sparse https://github.com/elastic/docs-content.git elasticsearch
# then choose folders in Chapter 6 with: git -C elasticsearch sparse-checkout set <folder> ...
```

Record the commit SHA of each clone (`git -C <dir> rev-parse HEAD`) in `data/manifest.yaml`. Chapter 6 turns this into a repeatable `fetch-docs.sh`.

**Known parsing traps (taught in Chapter 6):** Spring Boot and Spring AI pages use Antora/AsciiDoc macros such as `include-code::`, `javadoc:` and `xref:`. Kafka pages are HTML with Apache SSI include comments and large generated config tables. Kubernetes pages use Hugo shortcodes and front matter.

### 3.5 Starter subset for Phase 1 (about 42 files)

Goal: small enough to index in minutes and cheap to embed, but with **deliberate overlap between products** so your product filter, hybrid search and golden set have something to prove (for example, "Kafka in Spring Boot" vs "Kafka itself", and "Elasticsearch vector store in Spring AI" vs "Elasticsearch").

Legend: ✔ path seen in current repository material; ~ expected topic, confirm the exact path with `find` in Chapter 6.

| Product | Files (target count) | Picks |
|---|---|---|
| **Spring Boot** (8) | `data/nosql.adoc` ✔ (covers Redis and Elasticsearch connections), `actuator/endpoints.adoc` ✔, `io/rest-client.adoc` ✔, `testing/testcontainers.adoc` ✔, `testing/test-modules.adoc` ✔, `packaging/container-images/dockerfiles.adoc` ✔ | plus ~: externalized configuration, profiles (2 more) |
| **Spring AI** (8) | `getting-started.adoc` ✔, `api/mcp/mcp-client-boot-starter-docs.adoc` ✔, `api/mcp/mcp-stateless-server-boot-starter-docs.adoc` ✔, `api/vectordbs/redis.adoc` ✔ | plus ~: chat client API, embeddings, RAG, advisors, vector store (Elasticsearch page), chat memory (pick 4) |
| **Kafka** (8) | `introduction.html` ✔, `quickstart.html` ✔, `design.html` ✔, `implementation.html` ✔, `ops.html` ✔, `security.html` ✔, `connect.html` ✔, `uses.html` ✔ | all from the newest version folder |
| **Elasticsearch** (8, local only) | ~ dense vector field type, kNN search, hybrid search / retrievers, text analysis basics, mapping basics, bulk API, index aliases, query DSL match | confirm paths in Chapter 6 |
| **Kubernetes** (10) | ~ Pods, Deployments, Services, ConfigMaps, Secrets, probes (liveness/readiness), Ingress, StatefulSets, resource requests/limits, namespaces | under `content/en/docs/concepts` and `content/en/docs/tasks` |

Commit **only** `starter-files.txt` (paths) and the fetch scripts. The first 25–30 files are enough to start Chapter 7; add the rest before Chapter 10 so the golden set has depth.

---

## 4. Roadmap

```mermaid
flowchart LR
  P0["Phase 0<br/>RAG fundamentals<br/>Ch 1-3"] --> P1["Phase 1<br/>Naive RAG<br/>Ch 4-9"]
  P1 --> P2["Phase 2<br/>Quality<br/>Ch 10-15"]
  P2 --> P3["Phase 3<br/>Production ingestion<br/>Ch 16-21"]
  P3 --> P4["Phase 4<br/>Security and operations<br/>Ch 22-26"]
  P4 --> P5["Phase 5<br/>Agentic<br/>Ch 27-28"]
  P5 --> F["Final<br/>README, demo, story<br/>Ch 29"]

  P1 -. "tag v0.1: go public" .-> M1(["v0.1 naive RAG"])
  P2 -. "tag v0.2" .-> M2(["v0.2 measured quality"])
  P3 -. "tag v0.3" .-> M3(["v0.3 production ingestion"])
  P4 -. "tag v0.4" .-> M4(["v0.4 secure and deployed"])
  P5 -. "tag v1.0" .-> M5(["v1.0 agent-ready"])
```

---

## 5. Chapter plan

**Hours** are the estimate for the whole chapter. "(2 sessions)" means split across two weeks. No single session exceeds 5 hours.

### Phase 0 — RAG fundamentals (10h, about 2 weeks)

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 1 | What RAG is and why it exists | Explain LLMs, hallucination, context window, tokens and RAG in plain language. | A runnable Spring Boot hello-app using Spring AI `ChatClient`, showing the same question answered **without** and **with** pasted context; a one-page glossary in `docs/glossary.md`. | 3 | SAI |
| 2 | Embeddings and similarity from zero | Understand embeddings and similarity well enough to debug retrieval by hand. | A small program using Spring AI `EmbeddingModel` that embeds about 10 sentences, ranks them by cosine similarity with hand-written math, and shows a "wrong neighbour" case. | 4 | SAI |
| 3 | Vector search at scale and the two pipelines | Know how kNN/ANN (HNSW) works, why Elasticsearch fits, and the ingestion vs query pipelines. | `docs/architecture-v0.md`: first Mermaid diagram, an ADR (decision record) comparing Elasticsearch to pgvector and a dedicated vector DB, plus a list of failure modes per pipeline. | 3 | SD, COM |

### Phase 1 — Naive RAG end to end (25h, about 5 weeks) → tag `v0.1`

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 4 | Project skeleton, Docker Compose and Elasticsearch | Stand up the repo, pinned versions and a local Elasticsearch the app can reach. | Multi-module (or single-module) Spring Boot project, `docker-compose.yml` with Elasticsearch (and Kibana optional), health check, `docs/versions.md`, a decision on Boot 3.5 vs 4.x. | 3 | SD |
| 5 | Index mapping design | Design an index that supports vectors, BM25, filters and future re-indexing. | Versioned index (for example `chunks_v1`) with an alias, `dense_vector` plus text plus `keyword` fields (`product`, `doc_id`, `source_url`), created by app startup code and tested. | 4 | SD |
| 6 | Document acquisition and parsing | Turn raw AsciiDoc, Markdown and HTML into clean text with metadata. | `fetch-docs.sh`, `manifest.yaml`, and a loader that yields a normalized `SourceDocument` (text, title, headings, `product`, `source_url`, `license`) for the starter subset; parser tests per format (Tika vs dedicated parsers decided here). | 4 | — |
| 7 | Chunking | Split documents into chunks that retrieve well and fit the model. | A heading-aware chunker with size and overlap settings, unit tests, and a chunk statistics report (count, token-size histogram). | 4 | — |
| 8 | Embedding and indexing | Embed chunks and bulk-index them safely, cheaply and repeatably. | Ingestion command that embeds in batches, bulk-indexes into Elasticsearch with deterministic chunk IDs (idempotent re-runs), retries and a cost estimate printout. | 5 | SAI, SD |
| 9 | Retrieval and the `/ask` API | Answer a question end to end with sources. | `POST /ask` returns an answer plus the source chunks, built with Spring AI `ChatClient` and vector retrieval; README v0.1; tag `v0.1` and **make the repo public**. | 5 | SAI |

### Phase 2 — Quality (27h, about 5–6 weeks) → tag `v0.2`

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 10 | Golden test set and hit-rate evaluation | Measure retrieval quality so every later change is proven, not guessed. | `eval/golden-set.yaml` (40–60 questions with expected source docs), an evaluation runner (hit-rate@k, MRR) producing a Markdown report, and the **baseline number** for naive vector search. | 5 | SD, COM |
| 11 | Hybrid search (BM25 plus vector) | Combine keyword and semantic search and prove the gain. | Hybrid retrieval via RRF, with a clear note on the Elasticsearch **license tier** needed and a fallback (client-side RRF in Java); before/after evaluation report. | 5 | SD |
| 12 | Metadata filters | Restrict search by `product`, `version` and `doc_type` correctly. | `version` and `doc_type` added to ingestion; `/ask` accepts filters applied *inside* the kNN and BM25 queries; tests showing no cross-product leakage; golden set extended with filtered questions. | 4 | SD |
| 13 | Grounded answers, citations and "I don't know" | Make the assistant cite sources and refuse when evidence is weak. | Prompt plus structured response with numbered citations linking to `source_url`; a relevance threshold and refusal path; evaluation of "should refuse" questions. | 4 | SAI, COM |
| 14 | Reranking | Improve ordering of the top results with a second, more precise step. | Rerank stage (provider-hosted reranker or LLM-based fallback, chosen and justified), on/off flag, latency and cost measurement, evaluation report. | 5 | SD |
| 15 | Query rewriting | Handle vague or conversational questions by rewriting them before search. | Rewriter step (clarify, expand, optional multi-query) behind a flag, with a measured effect on the golden set (including a "messy question" subset). | 4 | SAI |

### Phase 3 — Production ingestion (32h, about 6–7 weeks) → tag `v0.3`

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 16 | Document registry in PostgreSQL | Track every source document and its state in a real database. | Flyway-managed tables (`documents`, `document_versions`, `ingestion_runs`), repository layer, and ingestion that records status and content hash per document. | 4 | SD |
| 17 | Change detection, incremental updates and deletes | Re-index only what changed and remove what disappeared. *(Builds on 16.)* | Hash/commit-based change detection; incremental upsert of changed docs; deletion of stale chunks; tests proving an unchanged run does zero embedding calls. | 7 (2 sessions) | SD |
| 18 | Kafka ingestion pipeline | Decouple discovery from processing with events, retries and a dead-letter topic. *(Builds on 16–17.)* | Topics for "document changed" and "chunks ready", idempotent consumers, a dead-letter topic with replay, and an honest write-up of when Kafka is overkill. | 6 (2 sessions) | SD |
| 19 | Spring Batch full re-indexing | Rebuild the whole index safely when the embedding model or mapping changes. | A Spring Batch job (reader, processor, writer, restart, skip/retry) building `chunks_v2` and swapping the alias with zero downtime; rollback path documented. | 6 (2 sessions) | SB, SD |
| 20 | Redis caching and rate limiting | Cut cost and protect the API. | Redis query-embedding cache and answer cache with a TTL strategy, token-bucket rate limiting per user, hit-rate metrics, and tests for cache invalidation after re-index. | 5 | RED, SD |
| 21 | Chat history and follow-up questions | Support multi-turn conversations without breaking retrieval. | Conversation memory (Redis for the hot window, PostgreSQL for history), follow-up question condensing, and a `conversationId` on `/ask`. | 4 | RED, SAI |

### Phase 4 — Security and operations (26h, about 5 weeks) → tag `v0.4`

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 22 | Per-user permission filters | Ensure users only retrieve what they are allowed to see. | Simulated users and groups, ACL fields on chunks, permission filter injected server-side into every query (never from the client), and a leakage test suite using product-based "permission demos". | 5 | SD |
| 23 | Prompt-injection defense | Treat retrieved text as untrusted input. | An attack test set (malicious text planted in a doc), prompt structure and delimiters, input and output checks, and a report of what each defense does and does not stop. | 4 | SAI, SD |
| 24 | Observability, cost and latency | See exactly what was retrieved, what was sent to the model, and what it cost. | Structured logs and traces per request (query, filters, chunk IDs, scores, tokens, latency per stage), Micrometer metrics, a simple dashboard, token budgets, and a latency/cost table across configurations. | 6 (2 sessions) | SD, COM |
| 25 | Kubernetes deployment | Run the whole system on Kubernetes locally. | Manifests (or Helm/Kustomize) for the app, config and secrets, probes, resource limits, and Elasticsearch/PostgreSQL/Redis/Kafka deployed (single-node, with the trade-offs documented), on kind or minikube. | 6 (2 sessions) | SD |
| 26 | CI/CD with Jenkins and Argo CD | Automate build, test, evaluate and deploy. | Jenkins pipeline (build, unit tests, Testcontainers integration tests, **golden-set quality gate**, image push), and Argo CD GitOps deployment to the cluster. | 5 | SD |

### Phase 5 — Agentic (9h, about 2 weeks) → tag `v1.0`

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 27 | Expose the assistant as an MCP server | Let any MCP-capable client use your knowledge base as a tool. | A Spring AI MCP server exposing `search_docs` and `ask_docs` tools (with filters and permission context), tested from an MCP client. | 4 | AG, SAI |
| 28 | A simple agent that uses the tool | Build a small agent loop that decides when to search. | An agent (Spring AI MCP client plus tool calling) that answers a multi-step question by calling your MCP tools, with step limits, tool-call logging and basic guardrails. | 5 | AG, SAI |

### Final (4h)

| # | Title | Goal (one line) | Key deliverable (what works at the end) | Hours | Gaps |
|---|---|---|---|---|---|
| 29 | README, architecture diagram, demo and interview story | Turn the project into proof of work. | Final README (problem, architecture, results table of evaluation numbers, run instructions, trade-offs), polished diagrams, 2–3 minute demo recording, and a written 90-second plus 5-minute interview story. | 4 | COM, SD |

**Total: about 133 hours.**

**Shorter path if time runs out:** Chapters 1–15 plus 29 (about 66 hours) already give a strong portfolio piece: measured hybrid RAG with citations and refusal. Phases 3–5 add depth in the order that most helps your goals: 16–17 and 22 (registry, incremental updates, permissions), then 27–28 (MCP and agent), then the rest.

---

## 6. Final architecture

```mermaid
flowchart TB
  subgraph Clients
    U["Web / curl client"]
    MC["MCP clients<br/>agents, desktop assistants"]
  end

  subgraph App["Assistant service - Spring Boot + Spring AI"]
    API["/ask API<br/>auth, rate limit"]
    MCPS["MCP server<br/>search_docs, ask_docs"]
    RW["Query rewriter"]
    RET["Retriever<br/>hybrid BM25 + vector<br/>filters + permissions"]
    RR["Reranker"]
    GEN["Prompt builder<br/>guardrails, citations,<br/>I don't know"]
  end

  subgraph Ingest["Ingestion"]
    SRC["Doc sources<br/>official git repos"]
    DET["Fetcher and<br/>change detector"]
    KF[("Kafka topics<br/>+ dead-letter")]
    WRK["Ingest workers<br/>parse, chunk, embed"]
    SBJ["Spring Batch<br/>full re-index job"]
  end

  PG[("PostgreSQL<br/>document registry,<br/>ACLs, chat history")]
  RD[("Redis<br/>caches, rate limits,<br/>session memory")]
  ES[("Elasticsearch<br/>chunks_vN + alias")]
  LLM[["LLM + embedding APIs<br/>via Spring AI"]]
  OBS["Metrics, traces, logs<br/>Micrometer / OpenTelemetry"]
  K8S["Kubernetes + Jenkins + Argo CD"]

  U --> API
  MC --> MCPS
  MCPS --> RET
  API --> RW --> RET --> RR --> GEN
  GEN --> LLM
  RW --> LLM
  RET --> ES
  RET --> PG
  API --> RD
  API --> PG

  SRC --> DET --> KF --> WRK
  DET --> PG
  WRK --> LLM
  WRK --> ES
  WRK --> PG
  SBJ --> ES
  SBJ --> PG
  SBJ --> LLM

  App --> OBS
  Ingest --> OBS
  K8S -. deploys .-> App
  K8S -. deploys .-> Ingest
```

---

## 7. Milestones and what to show publicly

| Tag | After chapter | What you can claim |
|---|---|---|
| `v0.1` | 9 | "Working RAG over official developer docs with Spring AI and Elasticsearch." Go public here. |
| `v0.2` | 15 | "Hybrid search, filters, citations, refusal, reranking, measured with a golden set (hit-rate X → Y)." |
| `v0.3` | 21 | "Incremental ingestion with a PostgreSQL registry, Kafka pipeline, Spring Batch re-index, Redis caching." |
| `v0.4` | 26 | "Permission-aware, injection-tested, observable, deployed with CI/CD and an evaluation quality gate." |
| `v1.0` | 29 | "Exposed as an MCP server and used by an agent." Final README and demo. |

---

## 8. Chapter template reminder (applies to every chapter)

Title, number, time, prerequisites → Goal → Simple idea (analogy) → Concepts → Mermaid → Hands-on → Production notes → Common mistakes → Checkpoint → Interview/portfolio angle → Summary + next teaser → 3-line progress note. One Markdown file per chapter. Versions assumed are always stated.

---

## 9. Progress notes (paste each chapter's 3-line note here)

```markdown
### Ch 1 — What RAG is and why it exists
- Done: ch01-hello-rag lab runs (closed-book vs open-book vs "not in context") on Spring Boot 4.1.0 + Spring AI 2.0.0; docs/glossary.md written; tag ch01.
- Decided: model name and provider live in config only; grounding prompt uses <context> delimiters and an exact refusal sentence (formalised in Ch 13).
- Next / open: Ch 2 embeddings; Ch 4 must confirm Boot 4.x vs 3.5 and pin versions in docs/versions.md; check LLM provider data-retention terms.

### Ch 2 — Embeddings and similarity from zero
- Done: Hand-computed cosine on toy vectors; Similarity.java with unit tests; EmbeddingDemo ranking 10 sentences via Spring AI EmbeddingModel; wrong-neighbour case documented.
- Decided: Versions must match Ch 1 (Spring Boot 4.1.0, Spring AI 2.0.0 per Ch 1 note); text-embedding-3-small (1536 dims) with Ollama nomic-embed-text (768) as fallback.
- Next / open: Verify EmbeddingModel method signatures and the OpenAI normalization claim against current Spring AI docs; carry wrong-neighbour examples into the Ch 10 golden set.

### Ch 3 — Vector search at scale and the two pipelines
- Done: BruteForceKnn.java baseline (exact search timings at 10k/50k docs, dim 384); docs/architecture-v0.md with two-pipeline diagram, ADR-001 (Elasticsearch over pgvector and dedicated vector DB), 6+ failure modes per pipeline; tag ch03.
- Decided: Elasticsearch for v0.1 because keyword, vector and filters must combine in one query; embedding model name and dimensions stored with the index; deterministic chunk IDs.
- Next / open: Ch 4 confirms Boot 4.1.0 and pins Elasticsearch version in docs/versions.md; verify HNSW setting names (m, ef_construction, num_candidates) and the Elasticsearch licence tier for RRF before Ch 5 and Ch 11.

### Ch 4 — Project skeleton, Docker Compose and Elasticsearch
- Done: rag-assistant single-module project on Spring Boot 4.1.0 (Java 21); docker-compose with ES 9.x pinned via .env, health check and es-data volume; ElasticsearchStartupCheck logs cluster status; scripts/smoke-test.sh and docs/versions.md; tag ch04.
- Decided: single Maven module for v0.1; ES security off in dev only (returns Ch 22/25); Boot 4.1 over 3.5 (recorded in versions.md). Exact ES patch number to be recorded in versions.md.
- Next / open: Ch 5 index mapping (chunks_v1 + alias); verify exact ES 9.x patch and Spring Boot starter names against current docs before Ch 8; check ES licence tier for RRF before Ch 11.

### Ch 5 — Index mapping design
- Done: strict chunks-mapping.json (keyword product/doc_id/source_url/source_commit/license, english content with content.standard multi-field, dense_vector 1536 cosine HNSW m16/ef100); ChunkIndexInitializer creates chunks_v1 behind alias "chunks" idempotently, verifies _meta dims and model at startup; 5 Testcontainers tests; tag ch05.
- Decided: dynamic strict; product as keyword (text breaks exact filters); index stores embedding model and dims in _meta; 1 shard, 0 replicas for dev; num_candidates is a query-time setting (Ch 9), not mapping.
- Next / open: Ch 6 acquisition and SourceDocument must match this mapping; verify dense_vector index_options and quantization defaults against ES 9.x patch docs before Ch 8; ES licence tier for RRF still open before Ch 11.

### Ch 6 — Document acquisition and parsing
- Done: fetch-docs.sh (sparse, shallow, SHA-pinned) and select-starter.sh; manifest.yaml for 5 products; ProductMeta, ManifestReader, DocumentLoader, SourceDocument; AsciiDoc, Markdown and HTML parsers with tests (10 passing); tag ch06.
- Decided: dedicated parsers over Tika for v0.1 (keep heading structure for Ch 7); heading level = marker count in every parser; contentSha256 over raw bytes; docId = product:page; Elasticsearch local-only and never committed.
- Next / open: Ch 7 chunker uses headings; verify Spring Boot, Spring AI, Kubernetes and Elasticsearch URL templates against live pages; record jsoup and commonmark versions in docs/versions.md; fix HTML <pre> line breaks; choose the Elasticsearch docs_root.

### Ch 7 — Chunking
- Done: HeadingAwareChunker (character budgets, sections never merged, overlap inside a section, breadcrumb counted in budget, code blocks kept whole), Blocks, ChunkStats, ChunkReport demo CLI; 9 unit tests; tag ch07.
- Decided: maxTokens 500 and overlap 50 (estimate = chars/4); chunkId = docId#ordinal; breadcrumb is part of the embedded text; no third-party dependency in the chunker.
- Next / open: Ch 8 uses real tokenizer or model input limit and verifies Spring AI EmbeddingModel batch API and ES bulk API; confirm Ch 6 SourceDocument exposes sections (add adapter if it only has flat text); fix Kafka HTML <pre> line breaks so code fences survive; record how many starter chunks fall in the top size bucket.


```

---

## 10. Progress

Status key: ⬜ not started · 🟡 in progress · ✅ done · ⏸ parked

| # | Phase | Chapter | Hours (est.) | Status | Started | Finished | Hours (actual) | Repo tag / commit | Notes |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | What RAG is and why it exists | 3 | ✅ |✅ |✅| | | |
| 2 | 0 | Embeddings and similarity from zero | 4 | ✅ |✅|✅| | | |
| 3 | 0 | Vector search at scale and the two pipelines | 3 | ✅ | ✅|✅ | | | |
| 4 | 1 | Project skeleton, Docker Compose and Elasticsearch | 3 | ✅ |✅|✅| | | |
| 5 | 1 | Index mapping design | 4 | ✅ |✅|✅|| | |
| 6 | 1 | Document acquisition and parsing | 4 | ✅ |✅|✅| | | |
| 7 | 1 | Chunking | 4 | ✅ |✅|✅| | | |
| 8 | 1 | Embedding and indexing | 5 | ⬜ | | | | | |
| 9 | 1 | Retrieval and the `/ask` API (**tag v0.1, go public**) | 5 | ⬜ | | | | | |
| 10 | 2 | Golden test set and hit-rate evaluation | 5 | ⬜ | | | | | |
| 11 | 2 | Hybrid search (BM25 plus vector) | 5 | ⬜ | | | | | |
| 12 | 2 | Metadata filters | 4 | ⬜ | | | | | |
| 13 | 2 | Grounded answers, citations and "I don't know" | 4 | ⬜ | | | | | |
| 14 | 2 | Reranking | 5 | ⬜ | | | | | |
| 15 | 2 | Query rewriting (**tag v0.2**) | 4 | ⬜ | | | | | |
| 16 | 3 | Document registry in PostgreSQL | 4 | ⬜ | | | | | |
| 17 | 3 | Change detection, incremental updates and deletes | 7 | ⬜ | | | | | |
| 18 | 3 | Kafka ingestion pipeline | 6 | ⬜ | | | | | |
| 19 | 3 | Spring Batch full re-indexing | 6 | ⬜ | | | | | |
| 20 | 3 | Redis caching and rate limiting | 5 | ⬜ | | | | | |
| 21 | 3 | Chat history and follow-up questions (**tag v0.3**) | 4 | ⬜ | | | | | |
| 22 | 4 | Per-user permission filters | 5 | ⬜ | | | | | |
| 23 | 4 | Prompt-injection defense | 4 | ⬜ | | | | | |
| 24 | 4 | Observability, cost and latency | 6 | ⬜ | | | | | |
| 25 | 4 | Kubernetes deployment | 6 | ⬜ | | | | | |
| 26 | 4 | CI/CD with Jenkins and Argo CD (**tag v0.4**) | 5 | ⬜ | | | | | |
| 27 | 5 | Expose the assistant as an MCP server | 4 | ⬜ | | | | | |
| 28 | 5 | A simple agent that uses the tool (**tag v1.0**) | 5 | ⬜ | | | | | |
| 29 | Final | README, architecture diagram, demo and interview story | 4 | ⬜ | | | | | |
| | | **Total** | **133** | | | | | | |

**Evaluation scoreboard** (fill in as you go; this is your interview evidence)

| After chapter | Configuration | Hit-rate@5 | MRR | Avg latency | Avg cost per question |
|---|---|---|---|---|---|
| 10 | Vector only (baseline) | | | | |
| 11 | + Hybrid (RRF) | | | | |
| 12 | + Filters | | | | |
| 14 | + Reranking | | | | |
| 15 | + Query rewriting | | | | |
