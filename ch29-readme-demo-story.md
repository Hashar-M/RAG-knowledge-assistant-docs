# Chapter 29 — README, architecture diagram, demo and interview story

**Final chapter · Estimated time: 4 hours (Session A ≈ 2h: numbers, clean-clone test, README, diagrams; Session B ≈ 2h: demo recording, interview stories, release)**
**Prerequisites:** Chapters 1–28 done. At least the **evaluation scoreboard** from Ch 10–15 filled in with real numbers. If Phases 3–5 are only partly finished, read section 11 ("Shipping a partial project honestly").
**Builds on:** everything; mainly `docs/`, `eval/`, Ch 27–28 for the final demo.
**Gaps trained:** COM (communication), SD (system design)
**Tag at the end:** `v1.0`

---

## Versions assumed (verified while writing, 31 Oct 2026)

This chapter is mostly writing, not coding, so few versions matter. What it does rely on:

| Item | Assumed | Note |
|---|---|---|
| Spring AI | 2.0.2 (current stable) | Bumped from 2.0.0 in Ch 27. Record it in `docs/versions.md`. |
| Spring Boot / Java | 4.1.0 / 21 | From your earlier notes |
| Elasticsearch | the 9.x patch pinned in `.env` | Copy the exact patch into the README |
| GitHub features | Mermaid rendering in Markdown, GitHub Actions, Releases | All stable. GitHub renders ```` ```mermaid ```` blocks natively. |
| Optional tools | `gitleaks` (secret scanning), `@mermaid-js/mermaid-cli` (`mmdc`), OBS Studio or similar (screen recording), `asciinema` (terminal recording) | Install what you need. All free. |

> **A rule for this whole chapter: I do not know your numbers.** Every `X → Y` and `…` below is a placeholder for a value *you measured*. Never publish a number you did not produce. One invented number in a portfolio project, found in an interview, costs more than the project is worth.

---

## 1. Goal

After this chapter you have:

- A public GitHub repository that a stranger can **clone and run in about 15 minutes**.
- A README that sells the project in 30 seconds and survives a 10-minute skeptical read.
- A final architecture diagram and a results table backed by your evaluation runner.
- A 2–3 minute demo recording.
- A written **90-second** and **5-minute** interview story, plus rehearsed answers to the 14 questions that actually get asked.
- A `v1.0` release.

---

## 2. The simple idea

A project is like a restaurant: the kitchen can be excellent, but if the door is locked, the menu is unreadable and nobody tastes the food, nobody knows. This chapter is the door, the menu and the tasting. Reviewers decide in about 30 seconds whether to keep reading. You are designing those 30 seconds, then making sure the next 10 minutes hold up.

---

## 3. Concepts, step by step

### 3.1 Who reads your repo, and what they look for

| Reader | Time they give | What convinces them |
|---|---|---|
| Recruiter / screener | 20–30 s | Clear one-liner, a picture, a number, recent commits |
| Hiring manager | 3–5 min | Architecture diagram, results table, honest trade-offs |
| Interviewer (before the call) | 10 min | Code structure, tests, ADRs, "what did you decide and why" |
| Interviewer (in the call) | 45 min | Your ability to explain any box on the diagram |

Design for the first reader, survive the last.

### 3.2 What makes your project different from the 10,000 "chat with your PDF" repos

Be explicit about this, because most RAG demos only have a vector search and a prompt. Yours has things that show **engineering**, not just API calls:

| Signal | Where it lives |
|---|---|
| **Measured quality**: hit-rate and MRR before/after each change | Ch 10–15, `eval/`, results table |
| **Honest refusal**: says "I don't know" and is tested for it | Ch 13 |
| **Permission-aware retrieval**, tested for leakage | Ch 22 |
| **Prompt-injection tests** with a report of what each defense does not stop | Ch 23 |
| **Idempotent, incremental ingestion** with a registry | Ch 16–17 |
| **Operations**: tracing, cost per question, K8s, CI/CD with a quality gate | Ch 24–26 |
| **MCP server + budgeted agent** | Ch 27–28 |
| **Honest scale commentary** ("Kafka is overkill here; here is what I would do at 100×") | Ch 18–19 |

Your README should surface the top four in the first screen.

### 3.3 The anatomy of a README that works

Order matters. Put the proof first, the instructions second, the philosophy last.

1. **Title + one-liner + badges.** What it is, for whom, in one sentence.
2. **Demo** (GIF or link to the video) *above the fold*.
3. **Why this exists / what is different** (3–5 bullets).
4. **Results table** (your measured numbers).
5. **Architecture** (one diagram) and a 5-line walkthrough.
6. **Quick start** (≤ 6 commands).
7. **Using it**: REST, MCP, agent.
8. **Key decisions and trade-offs** (link to ADRs).
9. **Security and data licensing.**
10. **Limitations and roadmap** (honesty builds trust).
11. **License and attribution.**

### 3.4 The results table is your single best asset

Your Ch 10–15 scoreboard already has the shape. The final README table turns it into a story. Example **format** (all values are yours to fill):

| Configuration | Hit-rate@5 | MRR | Median latency | Cost / question |
|---|---|---|---|---|
| Vector only (baseline, Ch 10) | … | … | … | … |
| + Hybrid BM25/vector via RRF (Ch 11) | … | … | … | … |
| + Metadata filters (Ch 12) | … | … | … | … |
| + Reranking (Ch 14) | … | … | … | … |
| + Query rewriting (Ch 15) | … | … | … | … |

Rules:

1. **Same golden set** (`eval/golden-set.yaml`, same commit) for every row. Say how many questions.
2. **Say what got worse.** If reranking added 400 ms for +2 points, show it. Reviewers trust a table with a trade-off more than a table where everything improves.
3. **Link the raw evaluation reports** (Markdown files from the runner) so anyone can audit.
4. **Do not tune on the test set.** If you adjusted chunking *because* of golden-set failures, say so and, ideally, hold out 10–15 questions you never looked at.

### 3.5 Diagrams: how many, and what each one is for

Three diagrams is the right number:

1. **System architecture** (boxes and arrows, the one on the README).
2. **Request path** for `/ask` (sequence diagram: rewrite → retrieve → rerank → generate → cite).
3. **Ingestion path** (flow: fetch → detect change → parse → chunk → embed → index → registry).

Keep each under ~15 nodes. If you need more, you are drawing implementation, not architecture.

### 3.6 The licensing and attribution section (do not skip)

From `curriculum.md` section 3.2:

- Spring Boot, Spring AI, Kafka docs: **Apache 2.0**. Kubernetes docs: **CC BY 4.0**. Both fine with attribution.
- Elasticsearch docs: **CC BY-NC-ND 4.0**. **Never commit them or their chunks/embeddings.** No hosted public demo on that corpus. Screens and videos should not show long Elasticsearch passages.

A visible, accurate attribution section protects you and impresses reviewers who care about this kind of detail.

### 3.7 The interview story: structure, not memorisation

A good project story is **a decision log with evidence**. Use this skeleton for both versions:

1. **Problem and constraint** (what and why, one breath)
2. **What I built** (the shape, not every part)
3. **Two or three decisions** that had real alternatives, each with *why* and *evidence*
4. **A thing that went wrong** and what you changed (this is the part people remember)
5. **What I would do differently / at 100× scale**

Bring **one number** into the first 30 seconds. Numbers anchor trust.

---

## 4. Diagrams

### 4.1 The final system (use this on the README, trim to taste)

```mermaid
flowchart TB
  subgraph Clients
    U["curl / web client"]
    MC["MCP hosts<br/>Claude Code, Inspector"]
    AG["agent-demo<br/>(Ch 28)"]
  end

  subgraph App["rag-assistant (Spring Boot + Spring AI)"]
    API["REST /ask<br/>auth, rate limit"]
    MCPS["MCP server /mcp<br/>search_docs, ask_docs"]
    RW["Query rewriter"]
    RET["Hybrid retriever<br/>BM25 + vector, filters, ACL"]
    RR["Reranker"]
    GEN["Grounded answer<br/>citations, refusal"]
  end

  subgraph Ingest["Ingestion"]
    SRC["Official doc repos"]
    DET["Change detector"]
    KF[("Kafka<br/>+ dead-letter")]
    WRK["Parse, chunk, embed"]
    SBJ["Spring Batch<br/>full re-index"]
  end

  PG[("PostgreSQL<br/>registry, ACLs, history")]
  RD[("Redis<br/>caches, rate limit")]
  ES[("Elasticsearch<br/>chunks_vN + alias")]
  LLM[["LLM + embeddings<br/>via Spring AI"]]

  U --> API
  MC --> MCPS
  AG --> MCPS
  API --> RW --> RET --> RR --> GEN
  MCPS --> RET
  RET --> ES
  GEN --> LLM
  API --> RD
  API --> PG

  SRC --> DET --> KF --> WRK
  DET --> PG
  WRK --> LLM
  WRK --> ES
  SBJ --> ES
  SBJ --> LLM
```

### 4.2 Request path (for `docs/architecture.md`)

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant A as /ask
  participant R as Redis
  participant W as Rewriter
  participant S as Retriever
  participant E as Elasticsearch
  participant K as Reranker
  participant G as Generator

  C->>A: question (+ filters, conversationId)
  A->>R: rate limit + answer cache lookup
  R-->>A: miss
  A->>W: rewrite if vague (flag)
  W-->>A: standalone query
  A->>S: search(query, filters, user ACL)
  S->>E: BM25 + kNN, filters inside both queries
  E-->>S: candidates
  S-->>A: top N
  A->>K: rerank (flag)
  K-->>A: top k
  A->>G: grounded prompt with delimiters
  G-->>A: answer with citations, or refusal
  A-->>C: answer + sources + trace id
```

### 4.3 Release flow for this chapter

```mermaid
flowchart LR
  N["1. Collect real numbers"] --> CL["2. Clean-clone test"]
  CL --> RD["3. README + diagrams"]
  RD --> DM["4. Record demo"]
  DM --> ST["5. Write stories"]
  ST --> RL["6. Tag v1.0 + release"]
  CL -. "fails" .-> FIX["Fix docs/scripts, repeat"]
  FIX --> CL
```

---

## 5. Hands-on

### Step 1. Collect the real numbers (30 min)

1. Re-run the evaluation runner on the **current** `main` for every configuration in the table. Do not copy old numbers.
2. Save reports to `eval/reports/` (committed; they contain your questions and doc IDs, not Elasticsearch text).
3. Fill the scoreboard in `curriculum.md` section 10, then copy it into the README.
4. Measure **cost per question** and **median latency** from your Ch 24 metrics. If you never measured, run 20 questions and compute both. State the model names and prices **as of the date you measured**.
5. Add the agent comparison from Ch 28 (`docs/agent-results.md`).

### Step 2. The clean-clone test (the most valuable 45 minutes in this chapter)

Most portfolio repos fail here: it works on the author's laptop. Prove yours does not.

Create `scripts/clean-clone-check.sh`:

```bash
#!/usr/bin/env bash
# Simulates a stranger's first 15 minutes. Run on a different directory (ideally another machine / fresh user).
set -euo pipefail
WORK="$(mktemp -d)"
echo "Cloning into $WORK"
git clone "${REPO_URL:?set REPO_URL to your GitHub URL}" "$WORK/rag-assistant"
cd "$WORK/rag-assistant"

echo "--- 1. required files present?"
for f in README.md LICENSE .env.example docker-compose.yml docs/versions.md docs/attribution.md; do
  [ -f "$f" ] || { echo "MISSING: $f"; exit 1; }
done

echo "--- 2. no secrets or copied doc content committed?"
! git ls-files | grep -E '^(data/raw|data/starter)/' || { echo "doc content is tracked!"; exit 1; }
! git ls-files | grep -E '(^|/)\.env$' || { echo ".env is tracked!"; exit 1; }

echo "--- 3. build and unit tests (no external services)"
./mvnw -q -DskipITs verify

echo "--- 4. infrastructure starts"
cp .env.example .env
docker compose up -d
echo "Waiting for health..."
for i in $(seq 1 30); do
  ./scripts/smoke-test.sh && break || sleep 5
done

echo "OK: a stranger can build and start this. Now follow the README by hand, only the README."
```

Then do the **hand test**: close the repo folder, open only the README on GitHub, and follow it literally. Every place you hesitate is a README bug. Fix it, repeat until it works without you "just knowing" things. **Time it.** Your README claims "about 15 minutes", so make it true.

Common things this finds: a missing `.env.example` variable, an undocumented `docker compose` profile, a script that assumes your shell, a test that needs a real API key, Docker memory too small for Elasticsearch.

### Step 3. Repository hygiene (30 min)

1. **`LICENSE`**: choose one for *your code* (Apache-2.0 or MIT are both normal). The docs have their own licenses; this is about code only.
2. **`.gitignore`** must include at least:

   ```gitignore
   .env
   data/raw/
   data/starter/
   *.log
   target/
   .idea/
   ```
3. **Secret scan the whole history**, not just the last commit:

   ```bash
   gitleaks detect --source . --log-opts="--all"
   ```
   If it finds a real key, **rotate the key first**, then clean history (`git filter-repo`) or, simplest for a young repo, start a fresh history. Deleting the file in a later commit does not remove it from history.
4. **`.env.example`** with every variable, safe dummy values and a comment on where to get real ones.
5. **Remove dead code and TODOs** you would not defend in an interview.
6. **Check the data rule:** `git ls-files | grep -i elasticsearch` must show scripts and manifest only, never document text.
7. **`docs/attribution.md`**:

```markdown
# Data sources and licenses

This project indexes publicly available documentation. No documentation text is stored in this repository.
The fetch scripts download it from the official repositories at pinned commits (see `data/manifest.yaml`).

| Product | Source repository | License of the docs |
|---|---|---|
| Spring Boot | github.com/spring-projects/spring-boot | Apache License 2.0 |
| Spring AI | github.com/spring-projects/spring-ai | Apache License 2.0 |
| Apache Kafka | github.com/apache/kafka-site | Apache License 2.0 |
| Kubernetes | github.com/kubernetes/website | CC BY 4.0 (docs) |
| Elasticsearch | github.com/elastic/docs-content | CC BY-NC-ND 4.0, **local use only; never redistributed here** |

Answers shown in the UI include the source URL and license of each cited passage.
```

> Verify these licenses again when you publish (repos get reorganised). Update the table if anything changed.

### Step 4. Write the README (60–75 min)

Copy this skeleton into `README.md` and replace every `…` with your own content. Keep the section order.

````markdown
# RAG Knowledge Assistant

> Ask questions about Spring Boot, Spring AI, Kafka, Elasticsearch and Kubernetes docs and get
> **cited, permission-aware answers**, with every quality claim measured on a golden test set.

![build](https://github.com/<you>/<repo>/actions/workflows/ci.yml/badge.svg)
![java](https://img.shields.io/badge/Java-21-blue) ![license](https://img.shields.io/badge/license-Apache--2.0-green)

![demo](docs/img/demo.gif)  <!-- or: [Watch the 2-minute demo](link) -->

## Why this project is different

- **Measured, not guessed.** Hybrid search raised hit-rate@5 from **… to …** on a … question golden set.
- **Honest.** Refuses when evidence is weak (tested on … "should refuse" questions).
- **Secure by construction.** Permission filters are injected server-side; leakage and prompt-injection test suites included.
- **Production-shaped.** Incremental ingestion with a PostgreSQL registry, Redis caching, tracing and cost per question, Kubernetes deploy with a CI quality gate.
- **Agent-ready.** Also an MCP server, with a small budgeted agent that consumes it.

## Results

(table from section 3.4, with the date, model names, dataset size, and a link to `eval/reports/`)

**What got worse:** … (for example: reranking adds … ms for +… points.)

## Architecture

(diagram from 4.1)

1. **Ingestion**: official doc repos are fetched at pinned commits, change-detected, parsed, chunked, embedded and indexed with deterministic IDs, so re-runs are idempotent.
2. **Retrieval**: hybrid BM25 + vector with metadata and permission filters inside both queries, optional reranking.
3. **Answering**: grounded prompt with delimiters, numbered citations, refusal path.
4. **Interfaces**: REST `/ask`, MCP server (`search_docs`, `ask_docs`), and an example agent.
5. Details in [docs/architecture.md](docs/architecture.md) and the [decision records](docs/adr/).

## Quick start (about 15 minutes)

Requires: Java 21, Docker (≥ 6 GB RAM for Docker), an LLM/embedding API key.

```bash
git clone https://github.com/<you>/<repo>.git && cd <repo>
cp .env.example .env                      # add your API key
./scripts/fetch-docs.sh && ./scripts/select-starter.sh
docker compose up -d
./mvnw spring-boot:run -Dspring-boot.run.arguments=--ingest   # (your actual ingest command)
curl -s localhost:8080/ask -H 'Content-Type: application/json' \
  -d '{"question":"How do Kubernetes readiness probes work?","filters":{"product":"kubernetes"}}' | jq .
```

Expected: an answer with `[1]`-style citations and a `sources` array.

## Use it

- **REST**: `POST /ask` (filters: `product`, `version`, `doc_type`; `conversationId` for follow-ups).
- **MCP**: connect any MCP client to `http://localhost:8080/mcp` with an `X-API-Key` header. Tools: `search_docs`, `ask_docs`.
- **Agent**: `agent-demo` (port 8090), `POST /agent/ask`. Returns the answer and a full tool-call trace.

## Key decisions

| Decision | Why | Alternatives considered |
|---|---|---|
| Elasticsearch for retrieval | keyword + vector + filters in one query | pgvector, dedicated vector DB ([ADR-001](docs/adr/001-elasticsearch.md)) |
| … | … | … |
| Kafka for ingestion events | **Not needed at this data size.** Built to learn and to show the 100× design. | Direct calls ([ADR-0xx](docs/adr/)) |
| Agent only for multi-part questions | measured: slower and costlier on single-product questions | always-agent |

## Security

Permission filters are applied server-side from the authenticated identity, never from request parameters.
Retrieved text is treated as untrusted input; see the [attack test set and results](docs/prompt-injection.md)
for what the defenses stop and what they do not.

## Data and licensing

No documentation text is stored in this repository; scripts fetch from the official repositories.
Elasticsearch documentation is CC BY-NC-ND and used locally only. See [docs/attribution.md](docs/attribution.md).

## Limitations and roadmap

- Single-node infrastructure in the Kubernetes manifests (trade-offs in `docs/k8s.md`).
- English documentation only. Evaluation set is … questions written by me.
- Next: … (for example, per-user MCP clients, Elasticsearch-native retrievers if the license tier allows).

## License

Code: Apache-2.0 (see `LICENSE`). Documentation content belongs to its respective owners.
````

Notes on writing it:

- **Lead with the sentence a stranger would repeat.** "Cited, permission-aware answers, with measured quality" beats "A RAG system built with Spring AI".
- **Replace adjectives with numbers.** "Fast" → "median … ms".
- **Never claim "production-ready".** Say "production-shaped" and list limitations. Reviewers distrust the first, respect the second.
- **Every command must be copy-pasteable and verified in the clean-clone test.**

### Step 5. A minimal public CI badge (20 min, optional but visible)

Your real pipeline is Jenkins plus Argo CD (Ch 26), which nobody outside your network can see. A tiny GitHub Actions workflow gives a public green badge:

```yaml
# .github/workflows/ci.yml
name: ci
on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven
      - name: Build and test (Testcontainers needs Docker, available on the runner)
        run: ./mvnw -B verify
```

Pin action versions to what is current when you publish (check each action's releases page). In the README say "Jenkins + Argo CD for the full pipeline (see `docs/cicd.md`); GitHub Actions runs build and tests publicly."

### Step 6. Final diagrams (20 min)

1. Put the three Mermaid diagrams in `docs/architecture.md`. GitHub renders them.
2. Also export images for places that do not render Mermaid (LinkedIn, slides, the demo video):

   ```bash
   npx -p @mermaid-js/mermaid-cli mmdc -i docs/diagrams/system.mmd -o docs/img/system.svg
   ```
3. Check each diagram: can someone who has never seen the project explain it back in 30 seconds? If not, cut nodes.

### Step 7. Record the demo (60–75 min including retakes)

**Length:** 2–3 minutes. Longer videos do not get watched to the end.

**Storyboard** (timestamps are targets):

| Time | Show | Say (one sentence each) |
|---|---|---|
| 0:00–0:15 | README top | "This answers developer-docs questions with citations, and measures its own quality." |
| 0:15–0:45 | Terminal: `/ask` with a Kubernetes question | "Answer with numbered citations linking to the source." |
| 0:45–1:05 | A question the docs do not cover | "It refuses instead of guessing. That is tested." |
| 1:05–1:25 | Same question with `product` filter | "Filters apply inside the search, so no cross-product leakage." |
| 1:25–1:50 | `eval/reports` / results table | "Each improvement is measured on the same golden set: hit-rate … to …." |
| 1:50–2:25 | MCP host (Claude Code or Inspector) calling `search_docs`, then agent trace | "Also an MCP server. This agent searched two products on its own, within a step budget." |
| 2:25–2:45 | Architecture diagram | "Ingestion is incremental and idempotent; deployed on Kubernetes with a CI quality gate." |
| 2:45–3:00 | Repo URL | "Code, decisions and numbers are in the repo." |

**Rules for a clean recording:**

- **Do not show Elasticsearch documentation passages** (license). Use Spring, Kafka and Kubernetes questions. The same applies to screenshots in the README.
- Hide API keys: use a throwaway key, or blur the env panel. Rotate the key afterwards.
- Terminal font size ≥ 18, 1080p, a clean shell prompt, notifications off.
- **Pre-warm** everything: first request after startup is slow (cold caches). Rehearse twice.
- Script your narration in one document and read it. Do not improvise on camera.
- Export a short GIF (under ~10 MB) of the first 15–20 seconds for the README, and link the full video (YouTube unlisted or the GitHub release). Do not commit large videos to git.
- Terminal-only portions can be recorded with `asciinema` for a lightweight, copyable alternative.

### Step 8. Write the two interview stories (45 min)

Write them out **in full sentences**, then compress to bullet notes. Rehearse aloud with a timer.

**8.1 The 90-second version (template)**

> "I built a RAG assistant over developer docs, Spring Boot, Kafka, Kubernetes and a few others, using Spring AI and Elasticsearch. The goal was to learn production RAG by measuring everything. The first version was plain vector search; I built a golden test set of [N] questions before improving anything, and the baseline hit-rate was [X]. Adding hybrid BM25 plus vector search took it to [Y], and I kept the changes that moved the number and dropped the ones that did not, [for example: ___]. On the safety side, permission filters are applied server-side, with a leakage test suite, and retrieved text is treated as untrusted input with an injection test set. I also exposed it as an MCP server and built a small agent with a step budget, which only paid off for multi-part questions. The part I'm proudest of is [one thing]; the part I'd change is [one honest thing]."

**8.2 The 5-minute version (structure)**

| Minute | Content | Notes |
|---|---|---|
| 0:00–0:30 | Problem and constraints | Why docs, why measurable, why Elasticsearch |
| 0:30–1:30 | Architecture in two pipelines | Walk the diagram: ingestion vs query |
| 1:30–3:00 | **Three decisions** with evidence | See choices below |
| 3:00–4:00 | **One thing that went wrong** | Real, specific, what you changed |
| 4:00–4:45 | What I'd do at 100× | Kafka/Batch justification, sharding, ANN tuning, async embedding |
| 4:45–5:00 | What I learned / what's next | One sentence |

**Pick your three decisions from your real work.** Candidates, each with an evidence slot:

1. **Evaluate before optimising**: golden set came before hybrid search. Evidence: baseline → hybrid numbers.
2. **Chunking**: heading-aware, breadcrumb in the embedded text, code blocks kept whole. Evidence: a before/after on a failing question.
3. **Filters inside the query, not after**: avoids the "top-k then filter" problem that returns zero results. Evidence: the leakage/filter tests.
4. **Idempotent ingestion**: deterministic chunk IDs plus content hashes, so an unchanged run does zero embedding calls. Evidence: the test and the cost.
5. **Agent only where it pays**: measured agent vs pipeline. Evidence: `docs/agent-results.md`.

**The "went wrong" story.** Choose a *real* one. Good shape: *symptom → how you found it (evaluation, trace, test) → root cause → fix → how you prevented a repeat.* Examples of the kind of thing that really happens in this project (use yours, not these, unless they happened to you): wrong-neighbour embeddings on near-duplicate pages (Ch 2), a filter applied after kNN returning too few results, a re-index that doubled chunk counts before deterministic IDs, a heading parser that dropped code blocks, an MCP/agent loop that repeated the same query.

**The honest Kafka line** (practise saying it calmly):

> "At about [N] documents Kafka is not needed. A direct call would work. I built it deliberately to learn it, and I can explain what I'd use at 100× the volume: decoupling discovery from embedding, back-pressure, replay from a dead-letter topic. At this size I'd keep it simpler."

Interviewers *like* this. It shows judgement, not just tool collecting.

### Step 9. Rehearse the question bank (45 min, then repeat weekly)

Answer each in 30–60 seconds, aloud. Outline answers are below. **Replace the bracketed parts with your own evidence.**

| # | Question | What a strong answer includes |
|---|---|---|
| 1 | Why Elasticsearch, not pgvector or a vector DB? | Need keyword + vector + filters in one query; ADR-001; honest: pgvector is enough below a certain scale and if you already run Postgres |
| 2 | How do you know it works? | Golden set, hit-rate@k and MRR, the before/after table, and the limits (questions written by one person) |
| 3 | How did you choose chunk size and overlap? | Heading-aware sections, size budget, breadcrumb, tested on retrieval failures; what you tried and rejected |
| 4 | Why hybrid search? What does it fix? | Embeddings miss exact identifiers and config keys; BM25 catches them; RRF merges rankings without score calibration; the measured gain |
| 5 | How do you reduce hallucination? | Grounded prompt with delimiters, citations, relevance threshold + refusal, evaluation of "should refuse" questions; admit it reduces, not eliminates |
| 6 | How do permissions work? | Server-side ACL filter injected into both BM25 and kNN, never from client; leakage tests; same code for REST and MCP |
| 7 | What about prompt injection? | Retrieved text is untrusted; delimiters; output checks; attack test set; and what the defenses do **not** stop |
| 8 | Why Kafka / Spring Batch here? | Honest: not needed at this size; what each gives at scale; show the "100×" thinking |
| 9 | How do you re-index when the embedding model changes? | New versioned index, batch job with restart/skip/retry, alias swap, rollback path; model name and dims stored in index `_meta` |
| 10 | How do you control cost and latency? | Redis caches (embedding, answer), token budgets, small `topK`, measured cost per question, reranking trade-off |
| 11 | Why MCP? Why not just REST? | MCP is for AI callers that discover tools; keep REST for humans/clients; security: auth in front, identity from the connection |
| 12 | What are the risks of agents? | Loops, cost, injection through tool output, confused deputy; your code-enforced budget, allow-list, trace; measured benefit only on multi-part questions |
| 13 | What would you change at 100× scale? | Sharding and replicas, ANN parameter tuning, async/batched embedding, Kafka partitioning, caching strategy, per-tenant isolation, evaluation on a larger set |
| 14 | What was hardest / what failed? | Your real "went wrong" story, with the prevention you added |

**Questions to ask them back (shows seniority):** How do you evaluate retrieval quality today? Who owns the corpus and permissions? What is the cost ceiling per query?

### Step 10. Tag and publish the release (15 min)

1. Make sure `docs/versions.md` lists final versions.
2. Update the curriculum progress table (section 10) and notes (section 9).
3. Tag:

   ```bash
   git tag -a v1.0 -m "v1.0: measured hybrid RAG, permissions, ingestion pipeline, MCP server and agent"
   git push origin main --tags
   ```
4. Create a **GitHub Release** for `v1.0`: paste the results table, link the demo video, list known limitations.
5. Repo settings: add a short description (the one-liner), topics (`rag`, `spring-ai`, `elasticsearch`, `mcp`, `kafka`, `java`, `spring-boot`), and **pin the repo** on your profile.
6. Profile README / LinkedIn: one post with the demo clip, your top number, and one honest lesson. Draft:

   > I spent [N] weeks building a RAG assistant over developer docs: Spring AI, Elasticsearch, Kafka, Redis, Kubernetes. The most useful decision was building a test set *before* improving search: hybrid retrieval moved hit-rate@5 from [X] to [Y], reranking added [Z] ms for [W] points, and the agent only paid off on multi-part questions. Code, numbers and trade-offs (including where Kafka was overkill): [link]

7. **Resume bullets** (use only numbers you measured):
   - "Built a Spring AI and Elasticsearch RAG assistant with hybrid BM25/vector retrieval, improving hit-rate@5 from [X] to [Y] on a [N]-question evaluation set."
   - "Implemented server-side permission filtering, prompt-injection tests and an evaluation quality gate in CI (Jenkins, Argo CD) on Kubernetes."
   - "Exposed the system as an MCP server and built a step-budgeted agent with full tool-call tracing."

---

## 6. Production notes

1. **README rot is real.** Every command in the README should be run by CI or a script. The clean-clone script is your regression test for documentation. Re-run it before each tag.
2. **Secrets in git history never go away** unless history is rewritten. Scan before the first public push, and rotate any key that ever touched a commit.
3. **Do not host a public demo on the Elasticsearch corpus.** If you want a hosted demo, switch the corpus to permissively licensed products (a data change, thanks to the `product` metadata design) and put hard cost protection in front of it: per-IP rate limit (Ch 20), a daily spend cap on the LLM account, small `topK`, and kill-switch config. Unprotected public LLM endpoints get abused within days.
4. **Pin and date everything.** Model names, prices and versions change monthly. Put dates next to cost and latency numbers.
5. **Evaluation honesty.** A golden set written by one person after reading the docs is biased toward questions the system can answer. Say so. If you can, add 10–15 questions written by someone else, or collected from real forum questions.
6. **Reproducibility.** Pin doc commits in `data/manifest.yaml` and index settings in `docs/versions.md`. A result you cannot reproduce is an anecdote.
7. **Keep the repo alive.** A few commits after v1.0 (a fix, a doc improvement, an ADR) show it is maintained. Do not chase endless features.
8. **LLM availability.** Reviewers may not have your provider key. Support a documented swap (for example Ollama locally), and say which tests need a real key. Your Ch 2 note already mentions an Ollama fallback.

---

## 7. Common mistakes

1. **Burying the proof.** Results and demo at the bottom, installation steps at the top.
2. **Invented or stale numbers.** Worse than none.
3. **"Production-ready".** It is not; say what is missing.
4. **A demo that shows only the happy path.** Show a refusal and a trace.
5. **Committing documentation content** (especially Elasticsearch). Breaks the license assumptions.
6. **A README nobody has followed.** Run the clean-clone test.
7. **Listing every technology** as if collecting badges. Explain why each exists, and say honestly when it was for learning.
8. **Memorising a script.** Memorise the **decisions and evidence**, not the sentences.
9. **Over-claiming on the agent.** If it did not beat the pipeline on your measurements, say where it did and did not help.
10. **Never finishing.** A clean v1.0 now beats a perfect v1.0 never. Section 11 covers partial projects.

---

## 8. Checkpoint

**Questions**

1. What is the first thing a stranger sees in your README, and does it contain a number?
2. Which numbers in your results table got *worse* or more expensive, and why did you keep the change anyway?
3. Why must the clean-clone test run on a different machine or user?
4. Name three things that must never be committed to the repo, and one check that enforces each.
5. Give the 15-second answer to "why Kafka?", including the honest part.

**Exercise (≈ 60 min)**

Ask a friend or colleague (ideally a backend engineer who has not seen the project) to follow **only your README** on their machine while you stay silent and take notes. Every question they ask, every moment of confusion, is a fix. Make the fixes. Then record yourself giving the 90-second story and watch it back. Cut every sentence that does not contain a decision, a number or a lesson.

---

## 9. Interview / portfolio angle

This chapter *is* the angle. The one-paragraph summary to open any conversation about the project:

> "It's a documentation assistant where every quality claim is measured. I built the evaluation set first, so I can show hit-rate going from [X] to [Y] with hybrid search, what reranking cost, and where the agent helps and does not. It's permission-aware, injection-tested, deployed on Kubernetes with a quality gate in CI, and exposed over MCP. The repo has decision records for each trade-off, including where I over-built for learning."

**What to put on GitHub (checklist):** README with demo, results, architecture, quick start, decisions, security, licensing, limitations · `docs/architecture.md` with the 3 diagrams · `docs/adr/` · `docs/versions.md` · `docs/attribution.md` · `docs/agent-results.md` · `eval/` with golden set and reports · `LICENSE` · `.env.example` · scripts · CI workflow · `v1.0` release with demo link.

---

## 10. Summary

- Design for a 30-second skim and a 10-minute skeptical read. Put proof (demo, results table) before instructions.
- Your differentiator is measured quality plus honest engineering: refusal, permissions, injection tests, evaluation gate, and plain talk about where tools were overkill.
- A repo is only real if a stranger can clone and run it. Run the clean-clone test, scan history for secrets, and keep Elasticsearch docs out of git and out of public demos.
- Tell the story as decisions with evidence, plus one real failure. Bring one number into the first 30 seconds. Never publish a number you did not measure.
- Tag `v1.0`, publish a release, pin the repo, and keep it lightly maintained.

**What next?** The curriculum ends here. If you want to continue, in order of career payoff: (1) a larger, partly externally written evaluation set; (2) per-user MCP clients with OAuth 2; (3) a permissively licensed corpus for a safe public demo; (4) write one blog post on "what measuring my RAG taught me".

---

## 11. Shipping a partial project honestly

You started this curriculum with about 27 weeks of work. If you reach this chapter with Phases 3–4 unfinished, **still ship**:

1. Use the shorter path from `curriculum.md` (Chapters 1–15 plus this one is a strong portfolio piece).
2. In the README's **Limitations and roadmap**, list unfinished chapters as roadmap items with a one-line plan. Do not list them as features.
3. Remove claims, badges and diagram boxes for things that do not exist. Mark planned components as dashed in the diagram.
4. Tag `v0.2` (or whichever phase you completed) instead of `v1.0`. Honest versions beat inflated ones.

---

## 12. Progress note (paste into `curriculum.md` section 9)

```markdown
### Ch 29 — README, architecture diagram, demo and interview story
- Done: final README (results table with measured numbers, architecture diagram, quick start, decisions, security, licensing, limitations); docs/architecture.md with 3 Mermaid diagrams; clean-clone-check.sh passed; gitleaks history scan clean; demo recorded (no Elasticsearch passages shown); 90-second and 5-minute stories written; tag v1.0 and GitHub release.
- Decided: lead with measured numbers and a refusal/trace demo; say "production-shaped" and list limitations; keep Elasticsearch docs local-only and out of public media; admit Kafka was built for learning at this data size; public GitHub Actions badge alongside Jenkins and Argo CD.
- Next / open: add questions written by someone else to the golden set; consider a permissively licensed corpus for a hosted demo (with spend caps); write one blog post on what measuring RAG taught me; keep light maintenance commits after v1.0.
```
