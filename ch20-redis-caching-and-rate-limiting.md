# Chapter 20 — Redis caching and rate limiting

**Phase 3 — Production ingestion · Estimated time: 5 hours (1 to 2 sessions) · Builds on: Chapters 8, 9–15 (the `/ask` pipeline), 17 and 19 (corpus changes)**

- **Session A (about 2.5h):** Redis basics, Compose, query-embedding cache, corpus version, answer cache.
- **Session B (about 2.5h):** rate limiter in Lua, interceptor, metrics, failure policy, tests.

> **Assumed state.** No Ch 9–15 code was attached. I assume an `AskService` with one method that takes a request and returns a response, and that the response knows whether it is a refusal ("I don't know", Ch 13). I show the three tiny records I rely on. Your real types differ; only the decorator signatures change.

## Versions assumed

| Item | Version / note |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x (Boot 4.1 also auto-configures a default Redis listener container; we do not use it here) |
| Redis client | Spring Data Redis with **Lettuce** (the default). Starter: `spring-boot-starter-data-redis` |
| Redis server | Redis 7.x or newer (or any API-compatible server). Pin the tag in `.env`. |
| Lua | Redis's embedded Lua (scripts run atomically) |
| Metrics | Micrometer (Boot 4.1 ships Micrometer 1.17) |
| Tests | JUnit 5, Testcontainers `GenericContainer` with a Redis image |

I confirmed the Boot 4.1 / Micrometer line. I did **not** pin a Redis patch version; use whatever current tag you choose and record it in `docs/versions.md`.

---

## 1. Goal

After this chapter you can:

1. Run Redis locally and explain what it is good at (and what it is not).
2. Cache **query embeddings** so the same question never pays for an embedding call twice.
3. Cache **answers** with a key that includes everything that can change the answer, and **invalidate by versioning the key**, not by deleting keys.
4. Protect the paid LLM API with a **token-bucket rate limiter** written as an atomic Redis Lua script.
5. Decide, consciously, what happens when Redis is down (it must not take `/ask` down).
6. Measure cache hit-rate with Micrometer.

## 2. The simple idea

Redis is a whiteboard next to the librarian's desk. Questions asked often get their answers written on the whiteboard so the librarian does not walk to the shelves each time. But if a book is replaced, the whiteboard would lie. Instead of erasing individual lines, you write a **edition number** at the top of every note. Replace any book and you bump the edition number, so every old note instantly becomes unreadable. The same whiteboard also holds a **ticket dispenser** per visitor: a few tickets, refilled slowly, so one visitor cannot drain the budget.

## 3. Concepts, step by step

### 3.1 What Redis is

> **Redis** is an in-memory key-value store. Data lives in RAM, so reads and writes take well under a millisecond. Each key can hold a string, hash, list, set, sorted set, and more. Keys can have a **TTL** (time to live): after that time Redis deletes them.

You already know the building blocks from Postgres and Elasticsearch; the new part is the *trade-off*: Redis is fast and ephemeral. Treat it as a **cache and coordination store**, not as the source of truth. Anything you cannot afford to lose belongs in PostgreSQL (Ch 21 follows this rule for chat history).

### 3.2 Two caches with very different safety

| Cache | Key depends on | Risk if wrong | Safe? |
|---|---|---|---|
| **Query embedding** | embedding model + exact query text | none: same input, same model, same vector | Very safe. Key includes model and dims so a model change cannot return a stale vector. |
| **Answer** | question, filters, **which documents exist**, **who is asking**, prompt/pipeline config | stale or **leaked** answers | Needs care. |

Never cache **chunk** embeddings during ingestion in Redis: they are used once, and the registry (Ch 17) already prevents re-embedding.

### 3.3 Cache keys are the whole game

A wrong cache key is a bug that looks like intermittent correct behavior. For the answer cache, everything that can alter the answer must be in the key:

```text
rag:ans:{corpusVersion}:{pipelineHash}:{filtersHash}:{scopeHash}:{sha256(normalizedQuestion)}
```

- **corpusVersion:** a counter in Redis that you increment whenever the indexed content changes (ingestion run with changes, alias swap, document delete).
- **pipelineHash:** hash of every setting that changes answers: model names, hybrid/rerank/rewrite flags, prompt version, thresholds. Change a flag and old answers must not be served.
- **filtersHash:** the `product` / `version` / `doc_type` filters, sorted, so `{a,b}` equals `{b,a}`.
- **scopeHash:** the caller's permission scope. Today everyone sees everything, so it is the constant `public`. **In Ch 22 this becomes the hash of the user's groups.** Forgetting it is how an answer built from a document Alice may read gets served to Bob. Put the slot in the key now.
- **question hash:** trimmed, whitespace-collapsed text. We deliberately do not lowercase: "Kafka" and "kafka" can legitimately embed differently, and case matters in code identifiers.

### 3.4 Invalidation by versioned keys

The classic joke: there are two hard things in computer science, cache invalidation and naming things. Here is the trick that avoids the first:

- Keep one key `rag:corpus:version` (an integer).
- Every answer key *contains* its value.
- When content changes, `INCR rag:corpus:version`.
- Old keys are never looked up again. They are not deleted; they simply expire by TTL.

No `SCAN`, no bulk `DEL`, no race between "delete old" and "write new". Cost: stale entries linger in RAM until their TTL. That is why answer TTLs are short (1 hour).

### 3.5 Cache stampede

A popular key expires; 200 requests miss at the same instant; 200 LLM calls fire for the same question. **Single-flight** means: the first request computes, the others wait for its result. We implement it per JVM with a map of futures (cheap, covers most of the benefit). A cross-instance version needs a Redis lock (`SET key value NX PX`); mention it, do not build it.

### 3.6 Rate limiting: the token bucket

> **Token bucket:** a bucket holds up to `capacity` tokens. Each request takes one. Tokens refill at a steady rate. Empty bucket means "429 Too Many Requests, retry in N seconds". It allows short bursts but caps the long-run rate.

For 10 requests per minute with bursts up to 10: `capacity = 10`, refill `10/60` tokens per second.

**Why a Lua script?** The logic is read-modify-write: read tokens and timestamp, compute refill, subtract, write back. Doing that from Java as separate commands lets two app instances interleave and both think they took the last token. Redis runs a Lua script **atomically** (no other command interleaves), so the whole decision is one indivisible step. It also uses Redis's own clock (`TIME`), so app servers with different clocks cannot disagree.

### 3.7 What if Redis is down?

Decide in advance, per feature:

| Feature | Redis down → | Why |
|---|---|---|
| Embedding cache | **fail open** (treat as miss, call the model) | correctness is unaffected; only cost goes up |
| Answer cache | **fail open** | same |
| Rate limiter | **fail open** with a loud log and a metric | availability beats strictness for an internal tool; the alternative (fail closed) turns a cache outage into a full outage |

Both choices are defensible. For a *public* paid endpoint you might fail closed or fall back to a local in-memory limiter. Say which you picked and why. Also set **short Redis timeouts** (200 ms), otherwise "fail open" still hangs `/ask` for the default 60 seconds.

## 4. Diagrams

### 4.1 The `/ask` path with Redis

```mermaid
flowchart TD
  R["POST /ask"] --> RL{"Rate limiter<br/>Lua token bucket"}
  RL -- "no tokens" --> E429["429 + Retry-After"]
  RL -- "ok" --> AC{"Answer cache hit?<br/>key includes corpus version"}
  AC -- "hit" --> OUT["Return cached answer"]
  AC -- "miss" --> SF["Single-flight per key"]
  SF --> EC{"Embedding cache hit?"}
  EC -- "miss" --> EM["Embedding API"]
  EC -- "hit" --> RET["Retrieve, rerank, generate"]
  EM --> RET
  RET --> ST["Store answer with TTL"]
  ST --> OUT
```

### 4.2 Invalidation by version

```mermaid
sequenceDiagram
  participant C as Client
  participant A as /ask
  participant R as Redis
  participant I as Ingestion or alias swap
  C->>A: question
  A->>R: GET corpus:version (7)
  A->>R: GET ans:7:...:hash
  R-->>A: miss
  A->>A: run pipeline
  A->>R: SET ans:7:...:hash EX 3600
  I->>R: INCR corpus:version (now 8)
  C->>A: same question
  A->>R: GET corpus:version (8)
  A->>R: GET ans:8:...:hash
  R-->>A: miss (old key ans:7 is never read again)
```

## 5. Hands-on

### 5.0 Records I rely on (adapt)

```java
package dev.hashar.rag.api;

import java.util.List;
import java.util.Map;

public record AskRequest(String question, Map<String, List<String>> filters) {}
public record Source(String chunkId, String docId, String title, String sourceUrl) {}
public record AskResponse(String answer, List<Source> sources, boolean refused) {}

public interface AskService {
    AskResponse ask(AskRequest request);
}
```

Your real `AskService` from Ch 9–15 is the **delegate**. Everything below wraps it with decorators, so the pipeline code does not change.

### 5.1 Redis in Docker Compose

```yaml
  redis:
    image: redis:${REDIS_TAG}               # pin in .env, e.g. a current 7.x or 8.x tag
    container_name: rag-redis
    command: ["redis-server", "--maxmemory", "256mb", "--maxmemory-policy", "volatile-lru"]
    ports:
      - "6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
```

`volatile-lru` matters. When memory is full, Redis evicts **only keys that have a TTL**, least recently used first. The default (`noeviction`) makes writes fail; `allkeys-lru` would silently evict rate-limit buckets and (Ch 21) conversation windows. Rule for this project: **every key we write has a TTL.**

```bash
docker compose up -d redis
docker compose exec redis redis-cli ping      # PONG
```

Ten-minute tour with `redis-cli` (do it, it removes the mystery):

```bash
docker compose exec redis redis-cli
> SET greeting hello EX 30
> GET greeting
> TTL greeting
> INCR counter
> HSET bucket tokens 5 ts 1000
> HGETALL bucket
> KEYS *            # fine on a laptop; NEVER on a big production Redis (blocks the server). Use SCAN.
```

### 5.2 Dependency and configuration

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 200ms            # command timeout: a slow Redis must not stall /ask
      connect-timeout: 200ms

rag:
  cache:
    embedding-ttl: 7d
    answer-ttl: 1h
    refusal-ttl: 10m
  ratelimit:
    capacity: 10                # burst
    refill-per-second: 0.1667   # about 10 requests per minute sustained
  ask:
    prompt-version: "v1"        # bump when you change the prompt or thresholds; part of the answer key
```

### 5.3 A small Redis helper that never throws

All cache code needs the same "fail open" behavior, so write it once.

```java
package dev.hashar.rag.cache;

import io.micrometer.core.instrument.MeterRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.dao.DataAccessException;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.util.Optional;

@Component
public class SafeRedis {

    private static final Logger log = LoggerFactory.getLogger(SafeRedis.class);

    private final StringRedisTemplate redis;
    private final MeterRegistry meters;

    public SafeRedis(StringRedisTemplate redis, MeterRegistry meters) {
        this.redis = redis; this.meters = meters;
    }

    public StringRedisTemplate raw() { return redis; }

    public Optional<String> get(String key, String cacheName) {
        try {
            String v = redis.opsForValue().get(key);
            count(cacheName, v == null ? "miss" : "hit");
            return Optional.ofNullable(v);
        } catch (DataAccessException e) {
            failure(cacheName, e);
            return Optional.empty();
        }
    }

    public void set(String key, String value, Duration ttl, String cacheName) {
        try {
            redis.opsForValue().set(key, value, ttl);       // always with a TTL
        } catch (DataAccessException e) {
            failure(cacheName, e);
        }
    }

    private void count(String cache, String result) {
        meters.counter("rag.cache.requests", "cache", cache, "result", result).increment();
    }

    void failure(String cache, DataAccessException e) {
        count(cache, "error");
        log.warn("Redis unavailable for cache '{}', failing open: {}", cache, e.toString());
    }
}
```

### 5.4 Query-embedding cache

First the port. **Query** embedding and **chunk** embedding are different jobs: only queries get cached, so give queries their own interface (the ingestion `Embedder` from Ch 17 stays untouched).

```java
package dev.hashar.rag.embedding;

public interface QueryEmbedder {
    float[] embedQuery(String text);
}
```

The plain implementation over Spring AI (`EmbeddingModel.embed(String)` returns `float[]`; verify against your pinned 2.0.x):

```java
package dev.hashar.rag.embedding;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.stereotype.Component;

@Component("springAiQueryEmbedder")
class SpringAiQueryEmbedder implements QueryEmbedder {
    private final EmbeddingModel model;
    SpringAiQueryEmbedder(EmbeddingModel model) { this.model = model; }
    @Override public float[] embedQuery(String text) { return model.embed(text); }
}
```

Now the caching decorator. Make it `@Primary` so the retriever (which injects `QueryEmbedder`) gets the cached one without code changes.

```java
package dev.hashar.rag.embedding;

import dev.hashar.rag.cache.SafeRedis;
import dev.hashar.rag.ingest.PipelineProps;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Component;

import java.nio.ByteBuffer;
import java.time.Duration;
import java.util.Base64;
import java.util.Optional;

@Primary
@Component
class CachedQueryEmbedder implements QueryEmbedder {

    private final QueryEmbedder delegate;
    private final SafeRedis redis;
    private final PipelineProps props;
    private final Duration ttl;

    CachedQueryEmbedder(@Qualifier("springAiQueryEmbedder") QueryEmbedder delegate, SafeRedis redis,
                        PipelineProps props, @Value("${rag.cache.embedding-ttl:7d}") Duration ttl) {
        this.delegate = delegate; this.redis = redis; this.props = props; this.ttl = ttl;
    }

    @Override
    public float[] embedQuery(String text) {
        String normalized = Keys.normalize(text);
        // model + dims in the key: switching models can never serve a vector of the wrong shape
        String key = "rag:emb:%s:%d:%s".formatted(props.embeddingModel(), props.embeddingDims(), Keys.sha256(normalized));

        Optional<String> hit = redis.get(key, "embedding");
        if (hit.isPresent()) return decode(hit.get());

        float[] vector = delegate.embedQuery(normalized);
        redis.set(key, encode(vector), ttl, "embedding");
        return vector;
    }

    static String encode(float[] v) {
        ByteBuffer b = ByteBuffer.allocate(v.length * Float.BYTES);
        b.asFloatBuffer().put(v);
        return Base64.getEncoder().encodeToString(b.array());
    }

    static float[] decode(String s) {
        byte[] raw = Base64.getDecoder().decode(s);
        float[] v = new float[raw.length / Float.BYTES];
        ByteBuffer.wrap(raw).asFloatBuffer().get(v);
        return v;
    }
}
```

and the shared key helpers:

```java
package dev.hashar.rag.embedding;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;

public final class Keys {
    private Keys() {}

    /** Trim and collapse whitespace. Deliberately NOT lowercased. */
    public static String normalize(String s) {
        return s == null ? "" : s.strip().replaceAll("\\s+", " ");
    }

    public static String sha256(String s) {
        try {
            byte[] d = MessageDigest.getInstance("SHA-256").digest(s.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(d);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

(1536 floats = 6 KB raw, 8 KB base64. Ten thousand distinct queries is about 80 MB; with a 256 MB Redis and a 7-day TTL you are fine for this project.)

### 5.5 Corpus version

```java
package dev.hashar.rag.cache;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.dao.DataAccessException;
import org.springframework.stereotype.Component;

@Component
public class CorpusVersion {

    static final String KEY = "rag:corpus:version";
    private static final Logger log = LoggerFactory.getLogger(CorpusVersion.class);
    private final SafeRedis redis;

    public CorpusVersion(SafeRedis redis) { this.redis = redis; }

    /** Cache namespace. If Redis is down this returns "0", and the answer cache is down too, so it is harmless. */
    public String current() {
        return redis.get(KEY, "corpus-version").orElse("0");
    }

    public void bump() {
        try {
            Long v = redis.raw().opsForValue().increment(KEY);   // no TTL on purpose: it is a counter
            log.info("Corpus version bumped to {}", v);
        } catch (DataAccessException e) {
            // Redis is down: the answer cache is unreachable as well. When it returns, entries may be stale.
            // Mitigation: answer TTL is short. For strictness, also flush the cache on Redis recovery.
            log.error("Could not bump corpus version, cached answers may be stale until TTL: {}", e.toString());
        }
    }
}
```

> **The one counter without a TTL.** `volatile-lru` never evicts it. If Redis is wiped (restart without persistence), the counter resets to 0 **and so does the whole cache**, so old keys are gone too. If you enable persistence and *restore an old snapshot*, you could revive stale entries under a reused version number; that is a reason to keep answer TTLs short.

**Bump it at every point where the *searchable content* changes.** Three one-line additions:

1. End of `IncrementalIngestor.run(...)` (Ch 17) when `created + modified + pipelineChanged + deleted > 0`: `corpusVersion.bump();`
2. In Kafka mode (Ch 18): `IndexWorker` after `registry.activate(...)`, and `ChunkWorker` after a delete.
3. `SwapAliasTasklet` (Ch 19) right after `admin.swapAlias(...)` (the reindex JVM also needs the Redis settings; it inherits them from the shared `application.yml`).

If you forget one of these, **stale answers survive an index change**. This is the checkpoint exercise's favorite bug.

### 5.6 Answer cache with versioned keys and single-flight

```java
package dev.hashar.rag.cache;

import dev.hashar.rag.api.AskRequest;
import dev.hashar.rag.api.AskResponse;
import dev.hashar.rag.api.AskService;
import dev.hashar.rag.embedding.Keys;
import dev.hashar.rag.ingest.PipelineProps;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Service;
import tools.jackson.databind.json.JsonMapper;

import java.time.Duration;
import java.util.*;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CompletionException;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.Collectors;

@Primary
@Service
class CachingAskService implements AskService {

    private final AskService delegate;
    private final SafeRedis redis;
    private final CorpusVersion corpusVersion;
    private final JsonMapper json;
    private final String pipelineHash;
    private final Duration answerTtl;
    private final Duration refusalTtl;
    private final ConcurrentHashMap<String, CompletableFuture<AskResponse>> inflight = new ConcurrentHashMap<>();

    CachingAskService(@Qualifier("pipelineAskService") AskService delegate, SafeRedis redis, CorpusVersion corpusVersion,
                      JsonMapper json, PipelineProps props,
                      @Value("${rag.ask.prompt-version}") String promptVersion,
                      @Value("${rag.cache.answer-ttl:1h}") Duration answerTtl,
                      @Value("${rag.cache.refusal-ttl:10m}") Duration refusalTtl) {
        this.delegate = delegate; this.redis = redis; this.corpusVersion = corpusVersion; this.json = json;
        this.answerTtl = answerTtl; this.refusalTtl = refusalTtl;
        // Everything global that changes answers. Add your Ch 11-15 flags here (hybrid, rerank, rewrite, thresholds).
        this.pipelineHash = Keys.sha256(props.fingerprint() + "|prompt=" + promptVersion).substring(0, 16);
    }

    @Override
    public AskResponse ask(AskRequest req) {
        String key = key(req, "public");               // Ch 22: replace "public" with the caller's permission-scope hash

        Optional<String> hit = redis.get(key, "answer");
        if (hit.isPresent()) {
            return json.readValue(hit.get(), AskResponse.class);
        }

        // Single-flight: the first caller computes, concurrent callers for the same key wait for it.
        CompletableFuture<AskResponse> mine = new CompletableFuture<>();
        CompletableFuture<AskResponse> leader = inflight.putIfAbsent(key, mine);
        if (leader != null) {
            try {
                return leader.join();
            } catch (CompletionException e) {
                if (e.getCause() instanceof RuntimeException re) throw re;
                throw e;
            }
        }
        try {
            AskResponse resp = delegate.ask(req);
            redis.set(key, json.writeValueAsString(resp), resp.refused() ? refusalTtl : answerTtl, "answer");
            mine.complete(resp);
            return resp;
        } catch (RuntimeException e) {
            mine.completeExceptionally(e);        // errors are never cached
            throw e;
        } finally {
            inflight.remove(key);
        }
    }

    String key(AskRequest req, String scope) {
        return "rag:ans:%s:%s:%s:%s:%s".formatted(
            corpusVersion.current(), pipelineHash, filtersHash(req.filters()),
            Keys.sha256(scope).substring(0, 12), Keys.sha256(Keys.normalize(req.question())));
    }

    static String filtersHash(Map<String, List<String>> filters) {
        if (filters == null || filters.isEmpty()) return "nofilter";
        String canonical = new TreeMap<>(filters).entrySet().stream()
            .map(e -> e.getKey() + "=" + e.getValue().stream().sorted().collect(Collectors.joining(",")))
            .collect(Collectors.joining(";"));
        return Keys.sha256(canonical).substring(0, 12);
    }
}
```

Mark your real implementation from Ch 9–15 as `@Service("pipelineAskService")` (and *not* `@Primary`) so the decorator wraps it. Controllers inject `AskService` and get the cached one.

What is deliberately **not** cached:

- **Exceptions.** A transient failure must not become a cached answer.
- **Raw follow-up questions** ("and in Spring Boot?"). Their meaning depends on conversation history, which is not in this key. In Ch 21 only the *condensed standalone question* reaches this cache, so the key never sees a context-dependent sentence.
- **Anything user-specific** until the scope slot is wired in Ch 22.

> **Semantic caching** (matching *similar* questions by vector similarity) is tempting and risky: "How do I enable Kafka SSL?" and "How do I disable Kafka SSL?" are nearly identical vectors with opposite answers. Exact-match caching is the safe default. Mention semantic caching in interviews as a known trade-off, not as something you built.

### 5.7 The rate limiter

`src/main/resources/redis/token_bucket.lua`:

```lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refill tokens per second, ARGV[3] = tokens requested
local key        = KEYS[1]
local capacity   = tonumber(ARGV[1])
local refill     = tonumber(ARGV[2])
local requested  = tonumber(ARGV[3])

local t      = redis.call('TIME')
local now_ms = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)

local data   = redis.call('HMGET', key, 'tokens', 'ts')
local tokens = tonumber(data[1])
local ts     = tonumber(data[2])
if tokens == nil then
  tokens = capacity
  ts = now_ms
end

local elapsed = math.max(0, now_ms - ts)
tokens = math.min(capacity, tokens + elapsed * refill / 1000)

local allowed  = 0
local retry_ms = 0
if tokens >= requested then
  tokens = tokens - requested
  allowed = 1
else
  retry_ms = math.ceil((requested - tokens) * 1000 / refill)
end

redis.call('HSET', key, 'tokens', tostring(tokens), 'ts', now_ms)
-- idle buckets vanish: twice the time needed to refill fully
redis.call('PEXPIRE', key, math.ceil(capacity / refill * 1000) * 2)

return { allowed, retry_ms }
```

Read it slowly once. The three lines to understand: refill is computed *lazily* from elapsed time (no background timer needed), tokens are capped at `capacity`, and the key always gets a TTL.

```java
package dev.hashar.rag.ratelimit;

import dev.hashar.rag.cache.SafeRedis;
import io.micrometer.core.instrument.MeterRegistry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.core.io.ClassPathResource;
import org.springframework.dao.DataAccessException;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class RateLimiter {

    public record Decision(boolean allowed, long retryAfterMs) {}

    private static final Logger log = LoggerFactory.getLogger(RateLimiter.class);

    private final SafeRedis redis;
    private final MeterRegistry meters;
    private final DefaultRedisScript<List> script;
    private final int capacity;
    private final double refillPerSecond;

    public RateLimiter(SafeRedis redis, MeterRegistry meters,
                       @Value("${rag.ratelimit.capacity:10}") int capacity,
                       @Value("${rag.ratelimit.refill-per-second:0.1667}") double refillPerSecond) {
        this.redis = redis; this.meters = meters; this.capacity = capacity; this.refillPerSecond = refillPerSecond;
        this.script = new DefaultRedisScript<>();
        this.script.setLocation(new ClassPathResource("redis/token_bucket.lua"));
        this.script.setResultType(List.class);
    }

    public Decision tryAcquire(String subject) {
        String key = "rag:rl:" + subject;
        try {
            @SuppressWarnings("unchecked")
            List<Long> r = (List<Long>) redis.raw().execute(script, List.of(key),
                String.valueOf(capacity), String.valueOf(refillPerSecond), "1");
            boolean allowed = r.get(0) == 1L;
            meters.counter("rag.ratelimit.requests", "outcome", allowed ? "allowed" : "rejected").increment();
            return new Decision(allowed, r.get(1));
        } catch (DataAccessException e) {
            meters.counter("rag.ratelimit.requests", "outcome", "error_fail_open").increment();
            log.error("Rate limiter unavailable, FAILING OPEN: {}", e.toString());
            return new Decision(true, 0);
        }
    }
}
```

And the HTTP side, an interceptor on `/ask`:

```java
package dev.hashar.rag.ratelimit;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.MediaType;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
class RateLimitConfig implements WebMvcConfigurer {

    private final RateLimiter limiter;
    RateLimitConfig(RateLimiter limiter) { this.limiter = limiter; }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new HandlerInterceptor() {
            @Override
            public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) throws Exception {
                // DEMO IDENTITY. The header is spoofable; real authentication arrives in Ch 22.
                String header = req.getHeader("X-User-Id");
                String subject = (header != null && header.length() <= 64 && header.matches("[A-Za-z0-9_.@-]+"))
                    ? "user:" + header : "ip:" + req.getRemoteAddr();

                RateLimiter.Decision d = limiter.tryAcquire(subject);
                if (d.allowed()) return true;

                long seconds = Math.max(1, (d.retryAfterMs() + 999) / 1000);
                res.setStatus(429);
                res.setHeader("Retry-After", String.valueOf(seconds));
                res.setContentType(MediaType.APPLICATION_JSON_VALUE);
                res.getWriter().write("{\"error\":\"rate_limited\",\"retryAfterSeconds\":" + seconds + "}");
                return false;
            }
        }).addPathPatterns("/ask");
    }
}
```

> Remember that a **cache hit still costs a rate-limit token** here, because the limiter runs before the cache. That is intentional for fairness and abuse control. If you want cache hits to be free, move the limiter inside the cache-miss path (then it protects only the expensive work). Pick one on purpose.

### 5.8 Run it and watch it

```bash
docker compose up -d redis
./mvnw spring-boot:run
```

Ask the same question twice:

```bash
time curl -s -H 'Content-Type: application/json' -H 'X-User-Id: hashar' \
  -d '{"question":"How do I configure an Elasticsearch connection in Spring Boot?"}' localhost:8080/ask > /dev/null
time curl -s ...same... > /dev/null
```

Expected: the second call is dramatically faster (milliseconds vs seconds).

Check the counters:

```bash
curl -s 'localhost:8080/actuator/metrics/rag.cache.requests?tag=cache:answer&tag=result:hit'
curl -s 'localhost:8080/actuator/metrics/rag.cache.requests?tag=cache:answer&tag=result:miss'
```

(Expose the `metrics` endpoint: `management.endpoints.web.exposure.include: health,metrics`.)

Now drain the bucket:

```bash
for i in $(seq 1 14); do
  curl -s -o /dev/null -w "%{http_code} " -H 'Content-Type: application/json' -H 'X-User-Id: tester' \
    -d '{"question":"What is a Kafka topic?"}' localhost:8080/ask
done; echo
```

Expected: ten `200` then `429`s. `curl -i` on a 429 shows `Retry-After: 6` (or so).

Look inside Redis:

```bash
docker compose exec redis redis-cli --scan --pattern 'rag:*' | head
docker compose exec redis redis-cli HGETALL rag:rl:user:tester
docker compose exec redis redis-cli TTL 'rag:corpus:version'     # -1: no TTL, by design
```

**Prove invalidation:** run an ingestion that changes a document (Ch 17), then ask again. The log shows `Corpus version bumped to N` and the question is a **miss** again.

**Prove fail-open:** `docker compose stop redis`, call `/ask`. It must still answer (slower by about the 200 ms timeout plus the real pipeline), the log shows `FAILING OPEN`, and `rag.ratelimit.requests{outcome=error_fail_open}` increments. Start Redis again and caching resumes with no restart.

### 5.9 Tests

Plain Testcontainers, no Spring context, so they run in seconds.

```java
package dev.hashar.rag.cache;

import dev.hashar.rag.ratelimit.RateLimiter;
import io.micrometer.core.instrument.simple.SimpleMeterRegistry;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.testcontainers.containers.GenericContainer;
import org.testcontainers.utility.DockerImageName;

import static org.junit.jupiter.api.Assertions.*;

class RedisFeaturesIT {

    static GenericContainer<?> redis;
    static LettuceConnectionFactory cf;
    static SafeRedis safe;

    @BeforeAll
    static void start() {
        redis = new GenericContainer<>(DockerImageName.parse("redis:7")).withExposedPorts(6379);  // use your pinned tag
        redis.start();
        cf = new LettuceConnectionFactory(redis.getHost(), redis.getMappedPort(6379));
        cf.afterPropertiesSet();
        StringRedisTemplate tpl = new StringRedisTemplate(cf);
        tpl.afterPropertiesSet();
        safe = new SafeRedis(tpl, new SimpleMeterRegistry());
    }

    @AfterAll
    static void stop() { cf.destroy(); redis.stop(); }

    @Test
    void tokenBucketAllowsBurstThenRejectsThenRefills() throws Exception {
        RateLimiter limiter = new RateLimiter(safe, new SimpleMeterRegistry(), 3, 1.0); // 3 burst, 1 token/s

        assertTrue(limiter.tryAcquire("t1").allowed());
        assertTrue(limiter.tryAcquire("t1").allowed());
        assertTrue(limiter.tryAcquire("t1").allowed());

        RateLimiter.Decision denied = limiter.tryAcquire("t1");
        assertFalse(denied.allowed());
        assertTrue(denied.retryAfterMs() > 0 && denied.retryAfterMs() <= 1000);

        Thread.sleep(1100);                                  // one token refills
        assertTrue(limiter.tryAcquire("t1").allowed());

        assertTrue(limiter.tryAcquire("other-user").allowed());   // buckets are per subject
    }

    @Test
    void bumpingCorpusVersionChangesTheNamespace() {
        CorpusVersion cv = new CorpusVersion(safe);
        String before = cv.current();
        cv.bump();
        String after = cv.current();
        assertNotEquals(before, after);
    }
}
```

And a pure unit test of cache keys (no containers), using a stub delegate. Because `CachingAskService.key(...)` is package-private, place the test in the same package:

```java
package dev.hashar.rag.cache;

import dev.hashar.rag.api.AskRequest;
import org.junit.jupiter.api.Test;

import java.util.List;
import java.util.Map;

import static org.junit.jupiter.api.Assertions.*;

class CacheKeyTest {

    @Test
    void filterOrderDoesNotMatter() {
        assertEquals(
            CachingAskService.filtersHash(Map.of("product", List.of("kafka", "spring-boot"))),
            CachingAskService.filtersHash(Map.of("product", List.of("spring-boot", "kafka"))));
    }

    @Test
    void differentFiltersGiveDifferentHashes() {
        assertNotEquals(
            CachingAskService.filtersHash(Map.of("product", List.of("kafka"))),
            CachingAskService.filtersHash(Map.of("product", List.of("kubernetes"))));
    }

    @Test
    void noFilterIsStable() {
        assertEquals(CachingAskService.filtersHash(null), CachingAskService.filtersHash(Map.of()));
    }
}
```

Also add one test in the full-flow style: a `CachingAskService` with a counting stub delegate and a `SafeRedis` from the container: ask twice → delegate called **once**; `bump()` → ask again → delegate called **twice**. That single test is the proof of the invalidation design.

## 6. Production notes

- **Everything has a TTL; use `volatile-lru`.** Otherwise Redis eventually either refuses writes or evicts the wrong things.
- **Separate caches from state.** In Ch 21 conversation windows live in Redis too. They are also reconstructible from PostgreSQL, so sharing one instance is acceptable here. For anything you cannot rebuild, use a separate Redis (or none).
- **Persistence.** For a cache, turn persistence off or accept that a restart means a cold cache. Never rely on Redis durability for rate limits being exactly right across restarts.
- **Cluster note.** In Redis Cluster, a script must touch only keys in one slot. Our script touches exactly one key, so it is safe. Multi-key scripts need hash tags.
- **Hot keys and big values.** An 8 KB embedding is fine. A 2 MB cached answer is not; cap what you cache.
- **Security.** Set `requirepass` or ACLs and TLS outside dev. Do not cache anything containing secrets or personal data. In Ch 22 the permission scope **must** enter the answer key.
- **Cold-start cost.** After a corpus bump, the first request per question is a miss. That is the price of correctness.
- **Metrics to graph (Ch 24):** hit rate per cache (`hit / (hit + miss)`), `error` count (Redis health), rate-limit rejections per minute, p95 latency hit vs miss.
- **Measure before celebrating.** A cache with a 5% hit rate is cost without benefit. Real documentation questions repeat often, but check your own numbers and record them in the scoreboard.

## 7. Common mistakes

1. **Incomplete cache key.** Missing a filter, a flag or the permission scope means wrong or leaked answers that "work most of the time".
2. **Invalidating by deleting keys** (`KEYS` + `DEL`). Racy, slow, and `KEYS` blocks Redis. Use versioned keys.
3. **No TTL on a cache key.** Memory grows until eviction or failure.
4. **Read-modify-write from Java for the rate limiter.** Two instances both take the last token. Use the Lua script (or `INCR` + `EXPIRE` for a simpler fixed window).
5. **Failing closed by accident.** No timeout and an unhandled `RedisConnectionFailureException` turns a Redis hiccup into `/ask` returning 500.
6. **Caching errors or refusals forever.** Cache refusals briefly; never cache exceptions.
7. **Forgetting a `bump()` call site** (the alias swap, Kafka workers). Stale answers survive a content change.
8. **Caching conversational answers by question text alone.** "What about version 2?" means different things in different conversations (Ch 21).
9. **Using `KEYS *` in a production runbook.** Use `SCAN`.

## 8. Checkpoint

**Questions**

1. Why is the query-embedding cache safe even when you change the embedding model, and which part of the key guarantees it?
2. Explain invalidation by versioned keys. What happens to the old entries, and what is the cost?
3. Why must the token-bucket logic run inside a Lua script rather than as separate Java calls?
4. Your answer-cache key lacks the permission scope. Describe a concrete leak this would cause once Ch 22 exists.
5. Redis is unreachable. State, for each of the three features, whether it fails open or closed and what you would change for a public paid API.

**Exercise (about 45 minutes).** Add a *global* limiter on top of the per-user one: a second bucket `rag:rl:global` that caps total LLM calls to, say, 60 per minute across all users, applied **only on the cache-miss path** inside `CachingAskService` (so cache hits are free and only expensive work is capped). Return a 503 with `Retry-After` when it is empty. Then write down the cost-protection story in your README in three sentences: per-user fairness, global budget, cache hits free.

## 9. Interview and portfolio angle

**How to say it (60 seconds):** "Redis gives me two things: cost reduction and protection. Query embeddings are cached with the model and dimensions in the key, so they can't go stale across a model change. Answers are cached with a key that includes the corpus version, a hash of the pipeline configuration, the filters, and the caller's permission scope. When content changes I bump a corpus-version counter, so invalidation is one `INCR`, not a scan-and-delete. For rate limiting I used a token bucket as an atomic Lua script, so multiple app instances can't race on the last token and everyone shares Redis's clock. Redis failures fail open with short timeouts and a metric, because a cache outage shouldn't be an `/ask` outage."

**README snippet**

```markdown
### Caching and rate limiting (Redis)
- Query-embedding cache (key: model + dims + text hash) and answer cache (key: corpus version + pipeline hash + filters + scope + question hash)
- Invalidation by versioned keys: a corpus-version counter is bumped on every index change
- Per-user token-bucket rate limiting via an atomic Lua script; 429 with Retry-After
- Fail-open policy with 200 ms timeouts; hit-rate and error metrics via Micrometer
- Measured: answer-cache hit rate X%, p95 latency hit vs miss Y ms vs Z ms
```

## 10. Summary

- Redis is a fast, ephemeral store: perfect for caches and coordination, wrong as the source of truth.
- Cache keys must contain everything that can change the answer, including corpus version, config, filters and permission scope.
- Invalidate by changing the key namespace (`INCR` a version), never by hunting down keys.
- A Lua-scripted token bucket gives atomic, multi-instance-safe rate limiting with Redis's own clock.
- Decide failure behavior up front: here, fail open with short timeouts, metrics and loud logs.

**Next chapter (21):** multi-turn conversations. We store history in PostgreSQL (truth) with a Redis hot window, **condense follow-up questions** into standalone search queries, and add a `conversationId` to `/ask`, without letting retrieved context pollute memory.

## 11. Progress note (paste into `curriculum.md`, section 9)

```markdown
### Ch 20 — Redis caching and rate limiting
- Done: Redis in Compose (volatile-lru, 256mb); CachedQueryEmbedder (key: model+dims+text hash); CachingAskService with versioned keys (corpus version + pipeline hash + filters + scope slot + question hash), single-flight, refusals cached briefly; Lua token-bucket RateLimiter + /ask interceptor (429 + Retry-After); SafeRedis fail-open with 200 ms timeouts; Micrometer hit/miss/error counters; Testcontainers tests; tag ch20.
- Decided: invalidate by bumping rag:corpus:version at ingestion, Kafka index worker and alias swap; no lowercasing of questions, no semantic caching; every key has a TTL except the version counter; limiter runs before the cache (hits cost a token).
- Next / open: Ch 21 sends only the condensed standalone question to the cached pipeline (raw follow-ups never reach the cache key); Ch 22 replaces the "public" scope with a permission-scope hash and replaces the spoofable X-User-Id header; record real hit rates in the evaluation scoreboard; global LLM budget bucket is the exercise.
```
