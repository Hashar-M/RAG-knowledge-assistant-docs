# Chapter 1: What RAG Is and Why It Exists

| | |
|---|---|
| **Chapter** | 1 of 29 (Phase 0: RAG fundamentals) |
| **Estimated time** | 3 hours (Session A about 1.5h: concepts and run the app. Session B about 1.5h: glossary, exercise, README) |
| **Prerequisites** | Java 17+ (this chapter uses 21), Maven, an API key for a hosted LLM provider (the code uses OpenAI through Spring AI; any provider works, see Production notes). Nothing about AI is assumed. |
| **Skill-gap tags** | SAI (Spring AI) |
| **Versions assumed** | Java 21, Spring Boot 4.1.0, Spring AI 2.0.0 (GA, June 2026; use the latest 2.0.x patch if one exists). Chapter 4 verifies and pins everything for the real project and records it in `docs/versions.md`. |

> **Version note (read once).** Spring AI 2.x is built for Spring Boot 4.x, and the Spring AI docs say that if your project is still on Boot 3.x you should stay on Spring AI 1.x. If Chapter 4 makes you choose Boot 3.5, this chapter's code still works with Spring AI 1.1.x with two changes: the BOM version, and the property `spring.ai.openai.chat.model` becomes `spring.ai.openai.chat.options.model`. I will flag any other difference when it matters.

---

## 1. Goal

After this chapter you can:

1. Explain in plain language what an LLM is, what a token and a context window are, and why LLMs hallucinate.
2. Explain what RAG is, why it exists, and why it beats the two obvious alternatives (fine-tuning and "paste everything into the prompt").
3. Run a small Spring Boot + Spring AI app that asks the **same question** three ways (no context, with context, with context that lacks the answer) and shows how behaviour changes, including token usage and latency.
4. Describe, at a high level, the two pipelines of this project (ingestion and query) that you will build in Chapters 4 to 9.
5. Hand in a one-page `docs/glossary.md` for the project.

You will **not** build search in this chapter. Retrieval is faked by hand-pasting context. That is deliberate: you should feel the problem before you build the solution.

---

## 2. The simple idea

Think of an **exam**. A closed-book exam tests what the student memorised, and when they do not know, a confident student still writes something plausible. An **open-book exam** lets the student look things up first, then answer from the page in front of them.

An LLM by itself is the closed-book student. **RAG (Retrieval-Augmented Generation)** turns it into the open-book student: first find the right pages, then answer from those pages, and say which pages you used.

---

## 3. Concepts, step by step

### 3.1 What is an LLM?

A **Large Language Model (LLM)** is a program trained on huge amounts of text to do one thing: given some text, predict what text should come next. Chat assistants are this prediction ability wrapped in a conversation format.

Two phases matter:

- **Training:** done once by the model provider, very expensive. The model absorbs patterns and facts from its training text. This stops at a date called the **knowledge cutoff**.
- **Inference:** every time you call the API. The model's knowledge is frozen. It does not learn from your calls.

Analogy for a backend engineer: training is like building and publishing a read-only jar. Inference is calling it. You cannot patch the jar by calling it.

### 3.2 Tokens

The model does not read characters or words. It reads **tokens**: chunks of text, often a short word or part of a word. As a rough rule for English, **1 token is about 4 characters**, so 1,000 tokens is roughly 750 words. Code, other languages and unusual strings use more tokens per character. The only exact count comes from the provider, which returns it in the API response (you will print it in the hands-on).

Why you care: **tokens are the unit of cost, speed and limits.** You pay per token (input and output are priced separately, output usually higher), latency grows with output length, and limits (next section) are counted in tokens.

### 3.3 Prompt, system message, user message

What you send to the model is the **prompt**: a list of messages with roles.

| Role | Purpose | Example |
|---|---|---|
| **System** | Standing instructions: behaviour, tone, rules | "Answer only from the provided context." |
| **User** | The actual question or task | "How long do we keep failed events?" |
| **Assistant** | The model's earlier replies (used in multi-turn chats, Chapter 21) | |

The system message is where you will later put your grounding rules, citation format and refusal behaviour (Chapter 13).

### 3.4 The context window

The **context window** is the maximum number of tokens the model can handle in **one call**: your prompt (system + user + any pasted documents + chat history) **plus** the answer it writes. Think of it as the model's desk: only what is on the desk can be used. Nothing else exists for it.

Sizes vary by model, from tens of thousands of tokens to over a million. Check your provider's current numbers, they change often. Bigger windows help, but they do not remove the problems below.

```mermaid
flowchart LR
  subgraph W["Context window = everything the model can see in one call"]
    S["System message<br/>rules"]
    H["Chat history<br/>(later chapters)"]
    D["Documents / retrieved context"]
    Q["User question"]
    A["Space reserved for the answer"]
  end
  K["Training knowledge<br/>frozen at cutoff, not visible,<br/>only a fuzzy memory"] -.-> W
```

### 3.5 Hallucination

A **hallucination** is a fluent, confident answer that is wrong or invented. It is not a bug that will be patched away. It follows from how the model works: it generates the *most plausible* continuation, and a plausible-sounding answer exists even when the model has no real knowledge.

Hallucinations are most likely when:

- the answer lives in **private or recent** data (your company runbook, last month's release notes);
- the question is **very specific** (an exact number, a config name, a version);
- the model is **not told it may say "I don't know"**.

For an internal-knowledge assistant, a confident wrong answer is worse than no answer. This whole project is built around reducing that risk.

### 3.6 Three ways to give a model knowledge

| Approach | What it is | Good at | Bad at |
|---|---|---|---|
| **Fine-tuning** | Further train the model on your documents | Teaching style, format, narrow behaviour | Reliably *storing facts*; updating when docs change (retrain!); citing sources; per-user permissions (the knowledge is baked in for everyone) |
| **Paste everything into the prompt** ("long context") | Put all documents in every call | Tiny corpora, one-off analysis | **Cost** (you pay for every token on every question), **latency**, hard window limits, answer quality dropping as the haystack grows, no per-user filtering |
| **RAG** | Search first, send only the few relevant passages | Large and changing corpora, citations, permissions, cost control | Needs a good search system, which is most of the engineering (and most of this curriculum) |

Rough sizing for *our* corpus: the docs of five products are thousands of pages, easily millions of tokens. You cannot paste that per question, and you would not want to pay for it if you could.

### 3.7 What RAG is

**RAG = Retrieval + Augmentation + Generation.**

1. **Retrieval:** given the user's question, find the few most relevant pieces of your documents (called **chunks**, Chapter 7).
2. **Augmentation:** put those chunks into the prompt, next to the question, with instructions like "answer only from this context."
3. **Generation:** the LLM writes the answer from what is on its desk.

The model's job shrinks from "remember the world" to "read these few paragraphs and answer". Reading is something LLMs are good at. Remembering exactly is where they fail.

What RAG gives you: fresher answers (re-index a changed doc, no retraining), **citations** (you know which chunk was used), **permission control** (filter before the model sees anything), and **auditability** (log what was retrieved).

What RAG does *not* give you for free: correctness. If retrieval finds the wrong chunks, the model confidently answers from the wrong chunks. **Most RAG failures are retrieval failures**, which is why Phase 2 measures retrieval before improving it.

### 3.8 The two pipelines (preview)

A RAG system is really two systems that meet in the search index. You will build both.

```mermaid
flowchart TB
  subgraph ING["Ingestion pipeline (offline, runs when docs change)"]
    D1["Source docs"] --> P1["Parse"] --> C1["Chunk"] --> E1["Embed"] --> I1[("Elasticsearch index")]
  end
  subgraph QRY["Query pipeline (online, runs per question)"]
    Q1["User question"] --> R1["Retrieve top chunks"] --> B1["Build prompt<br/>question + chunks + rules"] --> L1["LLM"] --> A1["Answer + citations"]
  end
  I1 --> R1
```

"Embed" means turning text into numbers so that search can find *similar meaning*, not just matching words. That is Chapter 2. For now, treat retrieval as a black box that returns relevant paragraphs.

### 3.9 Spring AI in five minutes

**Spring AI** is Spring's framework for talking to AI models, in the same spirit as Spring Data for databases: one portable API, provider-specific modules behind it.

| Piece | What it is | Backend analogy |
|---|---|---|
| **Starter** (`spring-ai-starter-model-openai`) | Dependency that auto-configures a model client from properties | Any Spring Boot starter |
| **`ChatModel`** | Low-level interface: send a `Prompt`, get a `ChatResponse` | `JdbcTemplate`-level |
| **`ChatClient`** | Fluent, higher-level API: `prompt().system(..).user(..).call().content()` | `RestClient` / `WebClient` |
| **`ChatClient.Builder`** | Auto-configured bean you inject, then call `build()` | `RestClient.Builder` |
| **Advisors** (Chapter 9) | Interceptors around a call (add retrieved context, memory, logging) | Servlet filters / AOP |

Portability: your code depends on `ChatClient`, not on OpenAI. To change provider you swap the starter and the properties. That is the "providers can be swapped" requirement of this project, and it is why model names live in configuration, never in Java code.

---

## 4. Hands-on

You will build `labs/ch01-hello-rag`, a throwaway lab (Chapter 4 creates the real project skeleton). It asks one question three ways.

**The scenario.** To keep this honest, the "documents" are a short **fictional** runbook for an invented "Orbit Payments Platform". No LLM can know it, so any correct answer must come from the context you provide.

### Step 1: Create the repo folders

```bash
mkdir -p rag-assistant/docs rag-assistant/labs/ch01-hello-rag/src/main/java/dev/hashar/ragassistant/ch01
mkdir -p rag-assistant/labs/ch01-hello-rag/src/main/resources
cd rag-assistant && git init
```

(Change the package name to your own if you like.)

### Step 2: `labs/ch01-hello-rag/pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.1.0</version>
    <relativePath/>
  </parent>

  <groupId>dev.hashar</groupId>
  <artifactId>ch01-hello-rag</artifactId>
  <version>0.0.1-SNAPSHOT</version>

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
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-maven-plugin</artifactId>
      </plugin>
    </plugins>
  </build>
</project>
```

### Step 3: `src/main/resources/application.yml`

```yaml
spring:
  main:
    web-application-type: none        # this lab is a command-line program, no web server
  ai:
    openai:
      api-key: ${OPENAI_API_KEY}       # never hard-code keys
      chat:
        model: ${LLM_MODEL:gpt-4o-mini}  # model name lives in config, not code. Use any current low-cost chat model.
```

Notes:

- `spring.ai.openai.base-url` also exists. Many providers expose an OpenAI-compatible API, so changing `base-url` and `api-key` is often enough to switch. Check the provider's docs for the exact URL format.
- Model names are retired regularly. If the default fails with "model not found", pick a current model from your provider's list and set `LLM_MODEL`.

### Step 4: The "documents": `src/main/resources/acme-runbook.md`

```markdown
# Orbit Payments Platform: Operations Runbook (fictional, for learning)

## Deployments
Production deploys happen Tuesday and Thursday, 10:00-16:00 UTC. No deploys on
Friday. Every deploy needs one approving review from the owning team.

## On-call
The payments on-call rotation changes every Monday at 09:00 UTC. The primary
on-call carries the pager; the secondary is the escalation point after 15 minutes.

## Dead-letter handling
Failed payment events are written to the topic `payments.events.dlq`.
Messages in `payments.events.dlq` are kept for 14 days and then deleted.
To replay messages, open a ticket labelled `DLQ-REPLAY`. A replay must be
approved by the on-call payments lead. Replays are executed with the internal
tool `orbit-replayctl`, in batches of at most 500 messages.

## Rollbacks
A rollback is allowed without approval if error rate exceeds 2% for 5 minutes.
```

### Step 5: The program

`src/main/java/dev/hashar/ragassistant/ch01/HelloRagApplication.java`

```java
package dev.hashar.ragassistant.ch01;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class HelloRagApplication {
    public static void main(String[] args) {
        SpringApplication.run(HelloRagApplication.class, args);
    }
}
```

`src/main/java/dev/hashar/ragassistant/ch01/HelloRagRunner.java`

```java
package dev.hashar.ragassistant.ch01;

import java.io.IOException;
import java.nio.charset.StandardCharsets;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.model.ChatResponse;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Component;

@Component
class HelloRagRunner implements ApplicationRunner {

    private static final String ANSWERABLE_QUESTION =
            "How long are failed payment events kept in the dead-letter topic, "
          + "and who has to approve a replay?";

    private static final String UNANSWERABLE_QUESTION =
            "What is the retention period of the refunds topic?";

    private static final String PLAIN_SYSTEM = "You are a helpful assistant.";

    // The "augmentation" rules. Chapter 13 turns this into a proper grounded prompt.
    private static final String GROUNDED_SYSTEM = """
            You answer questions using ONLY the text between <context> tags.
            If the context does not contain the answer, reply exactly:
            "I don't know based on the provided documents."
            Do not use outside knowledge.
            """;

    private final ChatClient chat;
    private final String runbook;

    HelloRagRunner(ChatClient.Builder builder,
                   @Value("classpath:acme-runbook.md") Resource runbookFile) throws IOException {
        this.chat = builder.build();
        this.runbook = runbookFile.getContentAsString(StandardCharsets.UTF_8);
    }

    @Override
    public void run(ApplicationArguments args) {
        section("1. NO CONTEXT (closed-book)");
        ask(PLAIN_SYSTEM, ANSWERABLE_QUESTION);

        section("2. WITH PASTED CONTEXT (open-book)");
        ask(GROUNDED_SYSTEM, withContext(ANSWERABLE_QUESTION));

        section("3. CONTEXT DOES NOT CONTAIN THE ANSWER");
        ask(GROUNDED_SYSTEM, withContext(UNANSWERABLE_QUESTION));

        section("4. HOW BIG IS THE CONTEXT?");
        System.out.printf("Runbook: %d characters, roughly %d tokens (chars / 4 rule of thumb).%n",
                runbook.length(), runbook.length() / 4);
        System.out.println("Compare with the real 'usage' numbers printed above.");
    }

    private String withContext(String question) {
        return """
                <context>
                %s
                </context>

                Question: %s
                """.formatted(runbook, question);
    }

    private void ask(String system, String user) {
        long start = System.nanoTime();
        ChatResponse response = chat.prompt()
                .system(system)
                .user(user)
                .call()
                .chatResponse();
        long ms = (System.nanoTime() - start) / 1_000_000;

        System.out.println(response.getResult().getOutput().getText());
        System.out.println("[latency=" + ms + " ms, usage=" + response.getMetadata().getUsage() + "]");
    }

    private static void section(String title) {
        System.out.println("\n=== " + title + " ===");
    }
}
```

Why these pieces:

- `ChatClient.Builder` is auto-configured by the starter. We call `build()` to get a `ChatClient`.
- `.call().chatResponse()` returns the full `ChatResponse` (text plus metadata such as token usage). `.call().content()` would return only the text.
- The `<context>` tags are a **delimiter**: they tell the model where trusted instructions end and untrusted document text begins. They are a first, weak defence. Chapter 23 explains why they are not enough.
- If `getText()` or `getUsage()` does not compile against your pinned version, check the Javadoc of `AssistantMessage` and `Usage` for that version. These APIs have been stable but Spring AI 2.x is young.

### Step 6: Run it

```bash
export OPENAI_API_KEY=sk-...your-key...
cd labs/ch01-hello-rag
mvn spring-boot:run
```

### Step 7: Expected output (yours will differ in wording and numbers)

```text
=== 1. NO CONTEXT (closed-book) ===
I don't have access to specific information about your organization's dead-letter
topic retention or approval process. Typically, dead-letter topics keep messages
for 7 days and replays are approved by a team lead or SRE...
[latency=1900 ms, usage=...promptTokens=31...completionTokens=60...]

=== 2. WITH PASTED CONTEXT (open-book) ===
Failed payment events are kept for 14 days in `payments.events.dlq`, and a replay
must be approved by the on-call payments lead.
[latency=1100 ms, usage=...promptTokens=260...completionTokens=30...]

=== 3. CONTEXT DOES NOT CONTAIN THE ANSWER ===
I don't know based on the provided documents.
[latency=800 ms, usage=...promptTokens=250...completionTokens=10...]
```

What to notice (write these in your notes, they are the lesson):

1. **Run 1:** depending on the model, you get either an honest "I don't know" with generic guesses ("typically 7 days") or a confident invented answer. Re-run it three times: the wording changes, sometimes the claim changes. LLM output is not deterministic.
2. **Run 2:** correct, specific, and traceable to the text. Same model, same question. Only the *context* changed.
3. **Run 3:** the model refuses instead of inventing. That refusal rule is the seed of Chapter 13.
4. **Tokens:** run 2 sends about 8x more input tokens than run 1 for a 5-paragraph document. Now imagine 5,000 pages. That is why RAG sends only the *relevant chunks*, not everything.

### Step 8: Prove you understand by breaking it

Do these two quick experiments (10 minutes) and record what happens:

- Remove the "ONLY" and the refusal sentence from `GROUNDED_SYSTEM`, then re-run experiment 3. Does the model now answer from outside knowledge?
- Change `14 days` in the runbook to `30 days` and re-run experiment 2. Notice: the model followed *your document*, not what it "knows". Updating knowledge = updating text. No retraining.

### Step 9: Write `docs/glossary.md` (the chapter deliverable)

Copy this, then edit it into your own words. A glossary in your own words is worth ten copied ones. You will extend it every chapter.

```markdown
# Glossary

| Term | Plain-language meaning |
|---|---|
| **LLM** | A model trained on lots of text to predict the next text. Chat assistants are built on it. |
| **Training / inference** | Training builds the model (done by the provider, once). Inference is each API call. Knowledge is frozen at inference. |
| **Knowledge cutoff** | The date after which the model's training data stops. |
| **Token** | The unit of text the model reads and writes (about 4 English characters). Cost, speed and limits are measured in tokens. |
| **Prompt** | Everything sent to the model in one call: system message, user message, history, pasted context. |
| **System / user message** | System = standing rules. User = the question. |
| **Context window** | Max tokens (prompt + answer) the model can handle in one call. |
| **Hallucination** | A fluent, confident answer that is wrong or invented. |
| **Grounding** | Forcing answers to come from supplied evidence instead of the model's memory. |
| **Fine-tuning** | Further training a model on your data. Good for style and behaviour, poor for storing changing facts. |
| **RAG** | Retrieval-Augmented Generation: retrieve relevant text, add it to the prompt, then generate. |
| **Retrieval** | Finding the most relevant pieces of your documents for a question. |
| **Chunk** | A small piece of a document (a few paragraphs) that is indexed and retrieved as a unit. (Chapter 7) |
| **Embedding** | A list of numbers representing the meaning of a text, so similar meanings are close together. (Chapter 2) |
| **Vector search / kNN** | Finding the stored embeddings closest to the question's embedding. (Chapters 2-3) |
| **BM25** | Classic keyword relevance scoring (what Elasticsearch has always done). (Chapter 11) |
| **Citation** | A pointer from an answer back to the source chunk it used. (Chapter 13) |
| **ChatModel / ChatClient** | Spring AI's low-level and fluent APIs for calling a chat model. |
| **Advisor** | A Spring AI interceptor around a model call (adds context, memory, logging). (Chapter 9) |
| **Prompt injection** | Malicious text in a document or question that tries to override your instructions. (Chapter 23) |
| **Golden set** | A fixed list of questions with known correct sources, used to measure quality. (Chapter 10) |
```

### Step 10: Commit

```bash
cd ../..    # back to repo root
printf "target/\n*.log\n.env\n" > .gitignore
git add . && git commit -m "ch01: hello-rag lab and glossary" && git tag ch01
```

Do not commit your API key. Because `application.yml` reads `${OPENAI_API_KEY}` from the environment, it never touches the repo.

---

## 5. Production notes

These are the things that bite when a lab like this becomes a service.

1. **Cost scales with tokens, per question, forever.** Cost per request is roughly (input tokens x input price) + (output tokens x output price). RAG keeps input small and predictable. Stuffing documents makes cost grow with corpus size. You will measure cost per question in Chapters 10 and 24.
2. **Latency is mostly the model.** One call can take seconds, and long answers take longer. Production needs timeouts, streaming for chat UIs, and a plan for the provider being slow or down. Retries and rate limiting arrive in Chapters 8 and 20.
3. **Non-determinism.** The same prompt can give different answers. You cannot unit-test an LLM answer with `assertEquals`. That is why Chapter 10 builds a *measured* evaluation harness, and why unit tests in this project assert on *retrieval* (deterministic) more than on generated prose.
4. **Data leaves your building.** With a hosted API, every prompt (including pasted document text) goes to a third party. For real internal data you need to check the provider's data-retention and training terms, consider private deployments or regional endpoints, and never log full prompts containing sensitive data without a policy. This project uses public docs, so the risk is low, but design as if it were not.
5. **Prompts are code.** The system prompt changes behaviour as much as Java does. Keep prompts in versioned resources, review changes, and re-run the evaluation after editing them.
6. **Models get retired.** Provider model names are deprecated on a schedule. Config-driven model names (as in `application.yml`) turn this into a deploy-time change, not a code change.
7. **Bigger context windows are not a cure.** Long inputs cost more, are slower, and models can miss details buried in the middle of very long prompts. Retrieval that selects the right 5 chunks usually beats stuffing 500.
8. **Hallucination is reduced, not eliminated.** Even with context, a model can ignore it, merge two chunks wrongly, or answer beyond the evidence. Defences stack: good retrieval, strict prompt, citations, a refusal threshold, evaluation. Each gets its own chapter.
9. **The model trusts what you give it.** If a retrieved document is wrong, outdated or malicious, the answer inherits that. Treat retrieved text as untrusted input (Chapter 23) and track document freshness (Chapters 16 and 17).

---

## 6. Common mistakes

- **"RAG means the model learns my documents."** It does not. Nothing is trained. The text is simply handed over in each call.
- **Believing the first good demo.** One correct answer proves nothing. Quality is a hit-rate over many questions (Chapter 10).
- **Putting the API key in `application.yml` or Git.** Use environment variables or a secrets manager.
- **Hard-coding the model name or provider in Java.** Keep it in config so providers stay swappable.
- **Treating the context window as free storage.** Everything in it is billed and slows the call.
- **No "you may say I don't know" instruction.** Without an explicit way out, the model fills the gap with a guess.
- **Skipping the closed-book run.** If you never see the failure, you will not be able to justify the architecture in an interview.
- **Mixing up Spring AI versions in tutorials.** Many blog posts target 1.0 or 1.1 and use property names or modules that changed in 2.x (for example, the Azure OpenAI module was removed and folded into the OpenAI module). Always check the docs for *your* version.

---

## 7. Checkpoint

**Questions** (answer in 2 to 3 sentences each, no peeking):

1. What is the difference between training and inference, and why can an LLM not "learn" from your API calls?
2. Why is a hallucination a natural behaviour of an LLM rather than a rare bug?
3. Give two reasons "paste all the documents into the prompt" does not work for this project, even if the context window were huge.
4. Name the three steps in RAG and say which one is most often the real cause of a bad answer.
5. In the hands-on, what changed between run 1 and run 2, and what stayed the same? What does that tell you about where knowledge should live?

**Exercise** (about 20 minutes): extend the lab with a **fourth experiment** that tests conflicting context.

1. Add a second section to `acme-runbook.md`, "Dead-letter handling (old policy, superseded)", saying messages are kept for **7 days**, and keep the 14-day line in the current section.
2. Ask the same dead-letter question with the grounded prompt. Which number does the model pick? Is it consistent over three runs?
3. Write three sentences in `docs/notes-ch01.md`: what happened, why it matters for a real document set with old and new versions, and which later chapter's feature (hint: versions and change detection) addresses it.

**Answer hints:** (1) training is offline and frozen, inference only reads. (2) it generates plausible text, with no built-in check against truth. (3) cost and latency per question grow with the corpus, plus quality drop and no per-user filtering. (4) retrieve, augment, generate; retrieval. (5) the context changed, the model did not, so knowledge belongs in updatable data, not in model weights.

---

## 8. Interview and portfolio angle

**How to say it in an interview (30 seconds):**

> "LLMs only know what they were trained on, and they hallucinate when asked about private or recent data. I built a RAG assistant: the system retrieves the most relevant passages from an indexed document set and gives only those to the model with strict instructions to answer from them and to say 'I don't know' otherwise. That keeps cost per question flat as the corpus grows, lets me update knowledge by re-indexing instead of retraining, and gives me citations and a place to enforce permissions. The first thing I did was reproduce the failure: same model, same question, with and without context."

**Likely follow-ups and one-line answers:**

- *Why not fine-tune?* Fine-tuning teaches behaviour, not reliable facts. It is slow to update, cannot cite, and bakes knowledge in for every user.
- *Why not a huge context window?* Cost and latency grow with every question, quality can drop on long inputs, and you cannot filter by user permission.
- *What is the hardest part of RAG?* Retrieval quality and measuring it, not the LLM call.

**What to put in the GitHub README now** (a short "Why this project" section, expanded in Chapter 9):

```markdown
## Why RAG?
LLMs hallucinate on private or recent data. This project answers questions about
developer documentation (Spring Boot, Spring AI, Kafka, Elasticsearch, Kubernetes)
by retrieving relevant passages first and generating answers only from them, with
citations. `labs/ch01-hello-rag` shows the core idea: the same question answered
without context, with context, and with context that lacks the answer.
```

---

## 9. Summary

- An LLM predicts plausible text from frozen training knowledge. It does not know your private or recent data, and it hallucinates when asked.
- Tokens are the unit of cost, speed and the **context window**, the one-call limit on everything the model can see.
- Fine-tuning and prompt-stuffing both fail for large, changing, permissioned document sets. **RAG** retrieves the relevant chunks first, adds them to the prompt, then generates a grounded answer.
- RAG = two pipelines: **ingestion** (parse, chunk, embed, index) and **query** (retrieve, build prompt, generate). Most failures are retrieval failures.
- Spring AI gives a portable `ChatClient` over any provider. Your hello-app shows the closed-book vs open-book difference and the refusal behaviour you will formalise later.

**Next chapter teaser: Chapter 2, Embeddings and similarity from zero.** Retrieval was hand-waved here. Next you will turn sentences into vectors with Spring AI's `EmbeddingModel`, rank them with cosine similarity written by hand, and deliberately find a case where the "nearest" sentence is the wrong one. That failure is what makes hybrid search (Chapter 11) necessary.

---

## 10. Progress note (paste into curriculum.md, section 9)

```markdown
### Ch 1 — What RAG is and why it exists
- Done: ch01-hello-rag lab runs (closed-book vs open-book vs "not in context") on Spring Boot 4.1.0 + Spring AI 2.0.0; docs/glossary.md written; tag ch01.
- Decided: model name and provider live in config only; grounding prompt uses <context> delimiters and an exact refusal sentence (formalised in Ch 13).
- Next / open: Ch 2 embeddings; Ch 4 must confirm Boot 4.x vs 3.5 and pin versions in docs/versions.md; check LLM provider data-retention terms.
```
