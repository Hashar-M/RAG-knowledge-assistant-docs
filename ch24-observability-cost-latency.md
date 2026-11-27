# Chapter 24 — Observability, cost and latency

**Phase 4 — Security and operations · Estimated time: 6h (2 sessions) · Gaps: SD, COM**
**Prerequisites:** Ch 9–15 (pipeline stages and flags), Ch 10 (eval runner), Ch 20 (Redis), Ch 22 (`UserContext`), Ch 23 (outcomes: answered / refused / blocked).
**Builds on:** the pipeline classes that call rewrite, retrieve, rerank and generate; the Ch 10 evaluation runner.

**Versions assumed**

| Item | Assumed |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x (ships Micrometer 1.17) |
| Spring AI | 2.0.x (built-in observations for `ChatClient`, `ChatModel`, `EmbeddingModel`, `VectorStore`) |
| Observability starter | `spring-boot-starter-opentelemetry` (new in Boot 4) plus Actuator |
| Backend (local) | Grafana `otel-lgtm` single container (Grafana, Tempo, Loki, Mimir/Prometheus, OTel collector) |
| Base package | `com.example.rag` |

> Pin the `otel-lgtm` image to a tag you verified on Docker Hub. Do not use `latest`. Metric names below are what I expect after OTLP-to-Prometheus conversion; confirm them in Grafana's metrics browser.

---

## 1. Goal

After this chapter you can:

- See, for any single request, which stage was slow, which chunks were retrieved (ids and scores), how many tokens were used and what it cost.
- Export metrics and traces over **OpenTelemetry (OTLP)** and view them in Grafana.
- Enforce a **token budget** per request and per user per day.
- Produce a **latency and cost table across configurations** (vector-only, hybrid, rerank, rewrite, cache), which is strong portfolio evidence.

---

## 2. The simple idea

A restaurant kitchen with no tickets, no timers and no till. The food is slow, and nobody knows whether the grill, the fryer or the waiter is the cause, or what a dish costs.

Traces are the **ticket** that follows one order through every station. Metrics are the **wall timers and totals**. Logs are the **notes written on the ticket**.

---

## 3. Concepts, step by step

### 3.1 The three signals

| Signal | Answers | Example here |
|---|---|---|
| **Trace** | "Where did *this* request spend its time?" | Span per stage: rewrite, embed, retrieve, rerank, generate |
| **Metric** | "How is the system doing overall?" | p95 latency per stage, tokens per minute, refusal rate |
| **Log** | "What exactly happened in this request?" | One JSON line with chunk ids, scores, tokens, cost |

A **trace id** ties all three together: the same id appears in the span, in the log line, and as an exemplar-able link in Grafana.

### 3.2 Micrometer, Observation and OpenTelemetry

- **Micrometer** is Spring's instrumentation facade (counters, timers).
- A Micrometer **Observation** is one instrumented operation that produces *both* a timer metric and a trace span from a single piece of code. You write it once.
- **OpenTelemetry (OTel)** is the vendor-neutral standard; **OTLP** is its wire protocol. Boot 4's `spring-boot-starter-opentelemetry` wires Micrometer to OTLP exporters, so any OTLP backend works (Grafana, Jaeger, Datadog, cloud vendors).

### 3.3 What Spring AI gives you for free

Spring AI emits observations for `ChatClient` (including advisors), `ChatModel`, `EmbeddingModel` and `VectorStore`, with the metric `gen_ai.client.token.usage` (tagged by input/output/total token type) and operation timers named `gen_ai.client.operation`. Low-cardinality keys go on metrics and traces; high-cardinality keys go on traces only.

**Prompt and completion content is not logged by default, and you should keep it that way.** Spring AI has opt-in properties for logging prompts and completions (for example `spring.ai.chat.client.observations.log-prompt` and `spring.ai.chat.observations.log-prompt`; names vary by version, check the Observability page for 2.0). Your prompts contain **ACL-protected chunk text** (Ch 22) and your users' questions. Turn them on only in a throwaway local environment.

### 3.4 Cardinality: the mistake that kills metric backends

Every distinct tag value creates a new time series. **Never** put `userId`, question text, chunk id or request id in a metric tag. Allowed tags: `stage`, `outcome`, `config`, `model`. Per-request detail belongs in traces and logs, not metrics.

### 3.5 Cost model

`cost = input_tokens × input_price + output_tokens × output_price`, per model. Prices change, so they live in config that **you** fill in from your provider's pricing page. This chapter never hard-codes a price.

Costs to track: chat generation, query embedding, rewrite call (Ch 15), rerank call (Ch 14, if LLM-based), and at ingestion the embedding cost (you printed an estimate in Ch 8).

---

## 4. Diagrams

```mermaid
flowchart LR
  subgraph App["rag-assistant"]
    REQ["/ask"] --> RW["rewrite"] --> EM["embed"] --> RT["retrieve"] --> RR["rerank"] --> GN["generate"]
  end
  App -- "OTLP traces" --> COL["OTel collector<br/>(otel-lgtm)"]
  App -- "OTLP metrics" --> COL
  App -- "JSON logs (stdout)" --> LOG["Loki / kubectl logs"]
  COL --> TEMPO[("Tempo<br/>traces")]
  COL --> MIMIR[("Metrics store")]
  TEMPO --> GRAF["Grafana"]
  MIMIR --> GRAF
  LOG --> GRAF
```

```mermaid
gantt
  title One /ask request as a trace (illustrative, not measured)
  dateFormat X
  axisFormat %s
  section Spans
  rewrite   :0, 1
  embed     :1, 2
  retrieve  :2, 4
  rerank    :4, 6
  generate  :6, 14
```

---

## 5. Hands-on

### Session A — traces and metrics

#### Step 1 — Dependencies

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-opentelemetry</artifactId>
</dependency>
```

The OpenTelemetry starter bundles the OTel API, the Micrometer-to-OTel tracing bridge and OTLP exporters. Actuator stays for `/actuator/health` and `/actuator/metrics` (handy for debugging).

#### Step 2 — Local backend in Docker Compose

```yaml
  otel-lgtm:
    image: grafana/otel-lgtm:<tag-you-verified>
    ports:
      - "3000:3000"   # Grafana (default login admin/admin; change it)
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
```

#### Step 3 — Configuration

`application.yml`:

```yaml
spring:
  application:
    name: rag-assistant

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  tracing:
    sampling:
      probability: 1.0            # 100% in dev. Lower in production (see notes)
  otlp:
    metrics:
      export:
        url: http://localhost:4318/v1/metrics
        step: 10s
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://localhost:4318/v1/traces
  metrics:
    distribution:
      percentiles-histogram:
        rag.stage: true           # needed for p95 queries on our timer
```

`application-k8s.yml` (JSON logs, used in Ch 25; try it locally too):

```yaml
logging:
  structured:
    format:
      console: logstash
```

Start the stack and the app, call `/ask` a few times, open `http://localhost:3000`, go to **Explore**, choose the traces data source and search for service `rag-assistant`. You should already see HTTP spans plus Spring AI `gen_ai.client.operation` spans for the model calls. If nothing arrives, check that the OTLP URLs match the container ports and that sampling is not 0.

#### Step 4 — Our own stage spans

Spring AI instruments model calls, but not *your* pipeline stages (rewrite, rerank, ACL filter, guard). Add one tiny helper:

```java
package com.example.rag.obs;

import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import java.util.function.Supplier;
import org.springframework.stereotype.Component;

@Component
public class Stages {

    private final ObservationRegistry registry;

    public Stages(ObservationRegistry registry) {
        this.registry = registry;
    }

    /** Runs body as a timed, traced stage. Records the duration into the per-request trace too. */
    public <T> T time(RagTrace trace, String stage, Supplier<T> body) {
        long start = System.nanoTime();
        try {
            return Observation.createNotStarted("rag.stage", registry)
                .lowCardinalityKeyValue("stage", stage)      // rewrite|embed|retrieve|rerank|generate|guard
                .observe(body);
        } finally {
            trace.stageMs(stage, (System.nanoTime() - start) / 1_000_000);
        }
    }
}
```

Use it in the pipeline:

```java
String q2      = stages.time(trace, "rewrite",  () -> rewriter.rewrite(question));
float[] vec    = stages.time(trace, "embed",    () -> embeddings.embed(q2));
var hits       = stages.time(trace, "retrieve", () -> retriever.search(new RetrievalRequest(q2, product, 10, user)));
var reranked   = stages.time(trace, "rerank",   () -> reranker.rerank(q2, hits));
var generated  = stages.time(trace, "generate", () -> generator.generate(question, reranked));
```

One piece of code now produces a **timer metric** `rag.stage` (tag `stage`) and a **span**. In Prometheus-style backends the timer typically appears as `rag_stage_seconds_*`.

#### Step 5 — Business metrics (low cardinality only)

```java
@Component
public class RagMetrics {
    private final MeterRegistry reg;
    public RagMetrics(MeterRegistry reg) { this.reg = reg; }

    public void request(String outcome, String config) {
        reg.counter("rag.requests", "outcome", outcome, "config", config).increment();
    }
    public void topScore(double score) {
        DistributionSummary.builder("rag.retrieval.top_score").register(reg).record(score);
    }
    public void cost(String kind, String model, double usd) {
        reg.counter("rag.cost.usd", "kind", kind, "model", model).increment(usd);
    }
    public void cache(String cache, boolean hit) {
        reg.counter("rag.cache", "cache", cache, "result", hit ? "hit" : "miss").increment();
    }
}
```

`config` is a short fixed label such as `hybrid+rerank`; there are only a handful of values. The `top_score` distribution is a cheap early-warning signal: if it drops after a re-index, retrieval quality dropped.

### Session B — the request log, cost, budgets, and the table

#### Step 6 — The per-request trace record

```java
package com.example.rag.obs;

import java.util.*;

public final class RagTrace {
    private final Map<String, Long> stageMs = new LinkedHashMap<>();
    private final List<String> chunkIds = new ArrayList<>();
    private final List<Double> scores = new ArrayList<>();
    private String outcome = "answered";
    private long inputTokens, outputTokens;
    private double costUsd;
    private boolean answerCacheHit;

    public void stageMs(String stage, long ms) { stageMs.merge(stage, ms, Long::sum); }
    public void chunk(String id, double score) { chunkIds.add(id); scores.add(score); }
    public void tokens(long in, long out) { inputTokens += in; outputTokens += out; }
    public void addCost(double usd) { costUsd += usd; }
    public void outcome(String o) { outcome = o; }
    public void answerCacheHit(boolean h) { answerCacheHit = h; }

    public Map<String, Long> stageMs() { return stageMs; }
    public List<String> chunkIds() { return chunkIds; }
    public List<Double> scores() { return scores; }
    public String outcome() { return outcome; }
    public long inputTokens() { return inputTokens; }
    public long outputTokens() { return outputTokens; }
    public double costUsd() { return costUsd; }
    public boolean answerCacheHit() { return answerCacheHit; }
}
```

It is a plain object created per request and passed down the pipeline. Avoid `ThreadLocal`: it breaks when work hops threads.

#### Step 7 — Emit one structured log line per request

```java
private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger("rag.request");

void emit(RagTrace t, UserContext user, String question, String config, Optional<String> product) {
    log.atInfo()
       .addKeyValue("event", "rag.request")
       .addKeyValue("user", hash(user.userId()))              // never the raw id in shared logs
       .addKeyValue("queryHash", hash(question))
       .addKeyValue("queryLen", question.length())
       .addKeyValue("product", product.orElse("*"))
       .addKeyValue("config", config)
       .addKeyValue("chunkIds", t.chunkIds())
       .addKeyValue("scores", t.scores())
       .addKeyValue("stageMs", t.stageMs())
       .addKeyValue("tokensIn", t.inputTokens())
       .addKeyValue("tokensOut", t.outputTokens())
       .addKeyValue("costUsd", t.costUsd())
       .addKeyValue("answerCacheHit", t.answerCacheHit())
       .addKeyValue("outcome", t.outcome())
       .log("rag request completed");
}
```

With `logging.structured.format.console=logstash` (Spring Boot's built-in structured logging), key-values become JSON fields, and the tracing integration adds `traceId` and `spanId` automatically. In Grafana, a log line's `traceId` jumps to its trace.

**What we log and what we don't:** question *hash and length* by default; raw question only behind a debug flag; **never** chunk text or the answer. Chunk ids are enough to reproduce the retrieval.

#### Step 8 — Token usage and cost

Read usage from the model response. Method names on `Usage` have shifted between Spring AI 1.x and 2.x (`getPromptTokens` / `getCompletionTokens` vs input/output naming), and values can be null, so let the compiler guide you:

```java
ChatResponse resp = chatClient.prompt()/* ... as in Ch 23 ... */.call().chatResponse();
Usage u = resp.getMetadata().getUsage();
long in  = u.getPromptTokens()     == null ? 0 : u.getPromptTokens();
long out = u.getCompletionTokens() == null ? 0 : u.getCompletionTokens();
trace.tokens(in, out);
trace.addCost(cost.chat(model, in, out));
metrics.cost("chat", model, cost.chat(model, in, out));
```

```java
@ConfigurationProperties(prefix = "rag.pricing")
public record Pricing(Map<String, ModelPrice> models) {
    public record ModelPrice(double inputPerMillion, double outputPerMillion) {}
}

@Component
public class CostCalculator {
    private final Pricing pricing;
    public CostCalculator(Pricing pricing) { this.pricing = pricing; }

    public double chat(String model, long in, long out) {
        var p = pricing.models().get(model);
        if (p == null) return 0.0;                       // unknown model: don't guess
        return in * p.inputPerMillion() / 1_000_000.0 + out * p.outputPerMillion() / 1_000_000.0;
    }
}
```

```yaml
rag:
  pricing:
    models:
      your-chat-model:        # copy the exact model name from your config
        input-per-million: 0.0    # FILL IN from your provider's pricing page
        output-per-million: 0.0
```

An unknown model yields cost 0 and a log warning, so the dashboard shows an obviously empty cost instead of an invented one.

#### Step 9 — Token budgets

**Per request: cap the context.** Reuse the Ch 7 estimate (`chars / 4`):

```java
public static List<Hit> fitToBudget(List<Hit> ranked, int maxContextTokens) {
    List<Hit> kept = new ArrayList<>();
    int used = 0;
    for (Hit h : ranked) {                       // best first
        int est = h.text().length() / 4;
        if (used + est > maxContextTokens) break;
        kept.add(h);
        used += est;
    }
    return kept;
}
```

**Per user per day: Redis counter** (you built Redis plumbing in Ch 20):

```java
@Component
public class TokenBudget {
    private final StringRedisTemplate redis;
    private final long dailyLimit;

    public TokenBudget(StringRedisTemplate redis, @Value("${rag.budget.daily-tokens:200000}") long dailyLimit) {
        this.redis = redis;
        this.dailyLimit = dailyLimit;
    }

    private String key(String userId) { return "budget:" + LocalDate.now(ZoneOffset.UTC) + ":" + userId; }

    public boolean exceeded(String userId) {
        String v = redis.opsForValue().get(key(userId));
        return v != null && Long.parseLong(v) >= dailyLimit;
    }

    public void charge(String userId, long tokens) {
        Long total = redis.opsForValue().increment(key(userId), tokens);
        if (total != null && total == tokens) redis.expire(key(userId), Duration.ofHours(26));
    }
}
```

In the controller: `if (budget.exceeded(user.userId())) return 429`, and `budget.charge(...)` after the model call using actual tokens. The check-then-charge race lets a user slightly overshoot, which is fine for cost control (not for billing).

#### Step 10 — Latency and cost table across configurations

Extend the Ch 10 evaluation runner to run the golden set under each configuration and record **per-question latency and cost**:

```java
public record RagOptions(boolean hybrid, boolean rerank, boolean rewrite, boolean cache) {}

record Row(String config, double hitAt5, double mrr, long p50Ms, long p95Ms, double avgCostUsd) {}

static long percentile(List<Long> sorted, double p) {
    return sorted.get((int) Math.min(sorted.size() - 1, Math.ceil(p * sorted.size()) - 1));
}

List<Row> run(List<GoldenQuestion> qs, Map<String, RagOptions> configs, UserContext user) {
    List<Row> rows = new ArrayList<>();
    configs.forEach((name, opt) -> {
        List<Long> lat = new ArrayList<>();
        double cost = 0;
        for (GoldenQuestion q : qs) {
            long t0 = System.nanoTime();
            AnswerResult r = pipeline.ask(q.text(), opt, user);   // returns trace via r.trace()
            lat.add((System.nanoTime() - t0) / 1_000_000);
            cost += r.trace().costUsd();
        }
        Collections.sort(lat);
        var m = quality.score(qs, opt, user);                      // hit@5, MRR from Ch 10
        rows.add(new Row(name, m.hitAt5(), m.mrr(), percentile(lat, 0.50), percentile(lat, 0.95), cost / qs.size()));
    });
    return rows;
}
```

Write it as Markdown into `docs/latency-cost.md` and the README scoreboard. Fill in your own numbers:

| Configuration | Hit@5 | MRR | p50 ms | p95 ms | Avg cost / question |
|---|---|---|---|---|---|
| Vector only | | | | | |
| + Hybrid | | | | | |
| + Hybrid + filters | | | | | |
| + Rerank | | | | | |
| + Rewrite | | | | | |
| + Answer cache (warm) | | | | | |

Run each configuration on a **cold** and a **warm** cache separately, and discard the first few requests (JVM warm-up, connection pools). A table that mixes cold and warm numbers is misleading. Include the number of questions and the model name above the table.

#### Step 11 — A simple dashboard

In Grafana create four panels, then **Export → JSON** and commit it as `ops/grafana/rag-dashboard.json`:

1. **Requests per outcome** (answered / refused / blocked): rate of `rag_requests_total` by `outcome`.
2. **p95 latency per stage**: `histogram_quantile(0.95, sum by (le, stage) (rate(rag_stage_seconds_bucket[5m])))`
3. **Tokens per minute by type**: the `gen_ai_client_token_usage` metric split by token type.
4. **Estimated cost per hour**: `increase(rag_cost_usd_total[1h])`.

Metric names depend on the OTLP-to-Prometheus translation (units, `_total` suffixes). Use Explore's metric browser to confirm each name before you write the query.

---

## 6. Production notes

- **Sampling.** 100% tracing is fine locally. In production sample (for example 5–10%) to control cost. Head sampling in the app drops error traces too; keeping all errors needs tail sampling in an OTel collector.
- **Cardinality discipline.** Review every new tag for unbounded values. One `userId` tag can create more series than the backend can hold.
- **PII and secrets.** Questions can contain secrets pasted by users; chunks can be restricted. Hash identifiers, log lengths, never log chunk text or answers by default, set log retention, and restrict who can open Grafana (it sees everything the logs see).
- **Alerting.** Start with three: p95 end-to-end latency, error/blocked rate, and daily cost versus budget. Alert on symptoms (users are slow), not on every internal metric.
- **Cost of observability itself.** High-volume traces and logs are not free. Keep payloads small (ids, not text).
- **Provider timeouts and retries.** Record retries and timeouts as metrics; a silent retry doubles cost and latency.
- **Streaming.** If you stream answers, measure *time to first token* separately from total time. Users feel the first one.
- **Embedding cost at ingestion** belongs on the same dashboard: a full Ch 19 re-index is your biggest single bill.
- **Prices drift.** Keep prices in config with a "last verified" date in a comment.

---

## 7. Common mistakes

1. Putting `userId` or question text in metric tags.
2. Logging full prompts "just for debugging" and shipping restricted text to a log system.
3. One giant timer for the whole request, so you cannot see which stage is slow.
4. Averages instead of percentiles (p95 shows the pain; the mean hides it).
5. Comparing cold-cache numbers to warm-cache numbers.
6. Hard-coding model prices in code instead of config.
7. Forgetting `percentiles-histogram` so `histogram_quantile` has nothing to compute.
8. Treating a missing metric as "zero errors" when the exporter is simply down.

---

## 8. Checkpoint

1. What is the difference between a metric, a log and a trace? Which one answers "why was *this* request slow"?
2. Why is `userId` banned as a metric tag, and where does per-user detail go instead?
3. Why do we log chunk **ids** and not chunk **text**?
4. Why report p95 as well as p50?
5. Why can the per-user token budget overshoot slightly, and when would that be unacceptable?

**Exercise.** Using the request log and one trace, diagnose a slow request: find a request in Grafana with p95-level latency, name the slowest stage, and decide one concrete change (smaller `numCandidates`, rerank fewer chunks, cache, smaller context). Re-measure and add a before/after row to `docs/latency-cost.md`.

---

## 9. Interview / portfolio angle

**90-second story.** "I instrumented the pipeline with Micrometer observations so each stage is both a metric and a trace span, exported over OTLP to Grafana. Each request emits one structured log with chunk ids, scores, tokens and estimated cost, without chunk text, because chunks can be permission-restricted. I enforce a context budget per request and a daily token budget per user in Redis, and I published a latency and cost table across configurations, so I can say what hybrid, reranking and rewriting each cost in milliseconds and dollars as well as in hit-rate."

**README section: "Observability and cost".** Screenshot of the Grafana dashboard and one trace, the latency/cost table, the list of metrics, and a short "what we log and what we never log" box.

---

## 10. Summary

- Traces show where one request spent time; metrics show system health; logs show exact details. A trace id links them.
- Micrometer Observations give you a metric and a span from one code path; Spring AI already instruments model, embedding and vector-store calls.
- Keep metric tags low-cardinality; keep sensitive text out of logs.
- Cost is tokens times configured prices; enforce budgets per request and per user.
- The latency/cost table across configurations turns tuning into evidence.

**Next chapter (25):** we move everything (app, Elasticsearch, PostgreSQL, Redis, Kafka) onto Kubernetes running locally on kind.

---

## 11. Progress note (paste into curriculum.md section 9)

```markdown
### Ch 24 — Observability, cost and latency
- Done: spring-boot-starter-opentelemetry + Actuator exporting OTLP to a local otel-lgtm container; Stages helper (rag.stage timer + span per pipeline stage); RagMetrics (low-cardinality only); RagTrace and one structured JSON log per request; CostCalculator from config prices; per-request context budget and Redis daily token budget; Grafana dashboard JSON; latency/cost table across configurations.
- Decided: log chunk ids, question hash and length, never chunk text or answers; prices live in config and unknown models cost 0 with a warning; metrics never carry userId; cold and warm cache measured separately.
- Next / open: Ch 25 turns on JSON logs via the k8s profile and sets probes; confirm Prometheus metric names in Grafana; pin otel-lgtm tag; decide production sampling rate.
```
