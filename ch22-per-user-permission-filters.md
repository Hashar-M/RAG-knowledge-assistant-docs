# Chapter 22 — Per-user permission filters

**Phase 4 — Security and operations · Estimated time: 5h (2 sessions) · Gaps: SD**
**Prerequisites:** Ch 5 (index mapping), Ch 8 (indexing), Ch 9–12 (retrieval, filters), Ch 16 (PostgreSQL + Flyway), Ch 20–21 (Redis caches and chat memory).
**Builds on (attach if you want exact names):** Ch 5 mapping, the Ch 12 retriever, the Ch 20 answer cache, the Ch 21 conversation store.

**Versions assumed** (verify against your `docs/versions.md`):

| Item | Assumed |
|---|---|
| Java | 21 |
| Spring Boot | 4.1.x (4.1 was released June 2026) |
| Spring AI | 2.0.x (not touched in this chapter) |
| Spring Security | 7.x (managed by Boot 4.1) |
| Elasticsearch | 9.x, the tag from your `.env`; Java client matching it |
| Base package | `com.example.rag` (rename to yours) |

> **Honest note.** Your progress table shows Ch 8–21 as not started, so I wrote this against the *scope* in `curriculum.md`, not against your real code. Class names such as `Retriever`, `AskService` and `ChunkIndexer` are adapter points. Keep your names; keep the *rules*.

---

## 1. Goal

After this chapter you can:

- Explain why permissions must be enforced **inside the search query**, never after it and never in the prompt.
- Store ACL (access control list) data on every chunk and keep it in sync with PostgreSQL.
- Build the permission filter **on the server only**, from the authenticated identity.
- Prove with an automated, non-vacuous test suite that no user ever retrieves a chunk they may not see, including through caches and chat history.

---

## 2. The simple idea

A library has a locked archive room. A visitor asks the librarian a question. A bad librarian fetches every book, reads them all, and then promises not to mention the locked ones. A good librarian never carries the locked books out of the room at all.

Your retriever is the librarian. The locked books must never reach the model, because the model will happily repeat whatever it is given.

---

## 3. Concepts, step by step

### 3.1 Authentication vs authorization

- **Authentication (authN):** who are you? (login, token)
- **Authorization (authZ):** what may you see? (permissions)

RAG adds a twist: the *data* the LLM sees is chosen by the retriever. So authZ must happen at retrieval.

### 3.2 Where NOT to enforce permissions

| Approach | Why it fails |
|---|---|
| Tell the model "don't reveal restricted docs" | A prompt is a request, not a lock. Prompt injection (Ch 23) breaks it. The text is already inside the model's context. |
| Retrieve top-k, then drop forbidden chunks | **Drains results**: top-10 may all be forbidden, leaving 0 for a question the user *could* answer. Also leaks via timing and counts. |
| Trust a `groups` field sent by the client | The client is the attacker. |
| Filter only in the UI | The API is still open. |

### 3.3 Where to enforce: pre-filter inside the query

Elasticsearch kNN accepts a `filter`. It is applied **during** the approximate search, so you still get `k` good results among the *allowed* chunks (a pre-filter). The same filter goes into the BM25 query. Rule: **one filter list, used by every sub-query**.

### 3.4 The ACL model for this project

We keep it simple and group-based (RBAC-style):

- Every chunk has `acl_groups`: a `keyword` array of labels that may read it.
- A user has a set of groups. The special label `public` means everyone; `admin` is added to every chunk at ingestion, so admins are handled by *data*, not by a bypass `if` in code (bypasses are where bugs live).
- A chunk is visible if `acl_groups` shares **at least one** label with `user.groups ∪ {"public"}`.
- **Fail closed:** a chunk with no `acl_groups` matches nobody.

**Permission demo, driven by `product`** (as planned in the brief):

| Product | Groups that can read |
|---|---|
| spring-boot | `public` |
| spring-ai | `spring-team` |
| kafka | `data-team`, `platform-team` |
| elasticsearch | `data-team` |
| kubernetes | `platform-team` |

| User | Groups | Should see |
|---|---|---|
| alice | spring-team | spring-boot, spring-ai |
| bob | data-team | spring-boot, kafka, elasticsearch |
| carol | platform-team | spring-boot, kafka, kubernetes |
| dave | (none) | spring-boot only |
| admin | admin | everything |

### 3.5 Source of truth

PostgreSQL holds the policy (`product_acl`). Chunks in Elasticsearch carry a **denormalized copy** (search needs it inside the index). Denormalization means two copies can drift apart, so we add a reconcile step (production notes).

### 3.6 Licence note (Elasticsearch)

Elasticsearch has built-in **document-level security (DLS)**, but it needs a paid subscription tier (Elastic's current subscription documents list it under the paid tiers, and Platinum is now listed as existing-customers-only; check the current page). This project runs on the free licence, so **our application enforces the filter**. If you later get DLS, use it as a second lock, not a replacement.

---

## 4. Diagrams

```mermaid
sequenceDiagram
  participant C as Client
  participant S as Spring Security
  participant A as AskController
  participant R as Retriever
  participant E as Elasticsearch
  participant L as LLM

  C->>S: POST /ask (credentials, question)
  S->>A: Authentication (groups from server-side user store)
  A->>A: UserContext.from(auth)
  A->>R: RetrievalRequest(question, user)
  R->>E: kNN + BM25, both with ACL filter
  E-->>R: only allowed chunks
  R-->>A: hits
  A->>L: prompt with allowed chunks only
  L-->>C: answer + citations
```

```mermaid
flowchart LR
  PG[("product_acl<br/>PostgreSQL")] --> ING["Ingestion<br/>AclResolver"]
  ING -->|"acl_groups on each chunk"| ES[("chunks alias")]
  JWT["Identity<br/>groups"] --> UC["UserContext"]
  UC --> F["AclFilter<br/>terms on acl_groups"]
  F --> Q["kNN filter + BM25 filter"]
  Q --> ES
```

---

## 5. Hands-on

### Step 1 — Policy table (Flyway)

`src/main/resources/db/migration/V22__product_acl.sql`

```sql
CREATE TABLE product_acl (
    product    TEXT NOT NULL,
    group_name TEXT NOT NULL,
    PRIMARY KEY (product, group_name)
);

INSERT INTO product_acl (product, group_name) VALUES
  ('spring-boot',   'public'),
  ('spring-ai',     'spring-team'),
  ('kafka',         'data-team'),
  ('kafka',         'platform-team'),
  ('elasticsearch', 'data-team'),
  ('kubernetes',    'platform-team');
```

> If your Flyway numbering is not at 21 yet, name the file with your next free version.

### Step 2 — Add the field to the mapping

Your mapping is `dynamic: strict` (Ch 5), so the field must be declared. Update `chunks-mapping.json` **for future indexes** (so `chunks_v2` from Ch 19 has it) and patch the live index:

```json
"acl_groups": { "type": "keyword" }
```

```bash
curl -s -X PUT "localhost:9200/chunks_v1/_mapping" \
  -H 'Content-Type: application/json' \
  -d '{"properties":{"acl_groups":{"type":"keyword"}}}'
```

Adding a new field to a strict mapping is allowed; changing an existing field is not.

### Step 3 — Prove "fail closed" before you backfill

Run any question as a normal user now. You get **zero** results: no chunk has `acl_groups` yet, so nobody matches. That is the behaviour you want from a security feature; keep it.

### Step 4 — `AclResolver` (policy to labels)

```java
package com.example.rag.security;

import java.util.Set;
import java.util.TreeSet;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Component;

@Component
public class AclResolver {

    private final JdbcClient jdbc;

    public AclResolver(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    /** Labels allowed to read chunks of this product. "admin" is always included. */
    public Set<String> groupsFor(String product) {
        Set<String> groups = new TreeSet<>(
            jdbc.sql("SELECT group_name FROM product_acl WHERE product = :p")
                .param("p", product)
                .query(String.class)
                .list());
        groups.add("admin");
        return groups;
    }
}
```

### Step 5 — Write ACL at ingestion

Wherever Ch 8 builds the bulk-index document for a chunk, add one field:

```java
doc.put("acl_groups", aclResolver.groupsFor(product));   // List/Set<String>
```

### Step 6 — Backfill existing chunks (once)

One call per product. `conflicts=proceed` avoids failing if a chunk is updated concurrently.

```bash
backfill() { # $1=product  $2=JSON array of groups
  curl -s -X POST "localhost:9200/chunks/_update_by_query?conflicts=proceed&refresh=true" \
    -H 'Content-Type: application/json' -d "{
      \"query\": {\"term\": {\"product\": \"$1\"}},
      \"script\": {\"source\": \"ctx._source.acl_groups = params.g\", \"params\": {\"g\": $2}}
    }"
}
backfill spring-boot   '["public","admin"]'
backfill spring-ai     '["spring-team","admin"]'
backfill kafka         '["data-team","platform-team","admin"]'
backfill elasticsearch '["data-team","admin"]'
backfill kubernetes    '["platform-team","admin"]'
```

> `_update_by_query` through an alias works while the alias points to one index. Once Ch 19 re-indexes, ingestion writes ACLs itself, so this script is a one-time migration.

### Step 7 — Identity: `UserContext`

```java
package com.example.rag.security;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;
import java.util.Objects;
import java.util.Set;
import java.util.TreeSet;
import java.util.stream.Collectors;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.GrantedAuthority;

public record UserContext(String userId, Set<String> groups) {

    private static final String PREFIX = "GROUP_";

    public UserContext {
        Objects.requireNonNull(userId, "userId");
        groups = Set.copyOf(groups);
    }

    public static UserContext from(Authentication auth) {
        Set<String> groups = auth.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .filter(a -> a.startsWith(PREFIX))
            .map(a -> a.substring(PREFIX.length()))
            .collect(Collectors.toSet());
        return new UserContext(auth.getName(), groups);
    }

    /** Labels used in the search filter: my groups plus "public". */
    public Set<String> visibleLabels() {
        Set<String> labels = new TreeSet<>(groups);
        labels.add("public");
        return labels;
    }

    /** Stable id of "what I am allowed to see". Used in cache keys. Same labels => same value. */
    public String aclFingerprint() {
        try {
            byte[] d = MessageDigest.getInstance("SHA-256")
                .digest(String.join(",", visibleLabels()).getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(d, 0, 8);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

### Step 8 — Spring Security with simulated users

Dependency: `spring-boot-starter-security`.

```java
package com.example.rag.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())            // stateless API, no browser session
            .authorizeHttpRequests(a -> a
                .requestMatchers("/actuator/health/**").permitAll()
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults());
        return http.build();
    }

    /** DEMO ONLY. Production: OIDC/JWT, with the groups claim read server-side. */
    @Bean
    InMemoryUserDetailsManager demoUsers() {
        return new InMemoryUserDetailsManager(
            user("alice", "GROUP_spring-team"),
            user("bob",   "GROUP_data-team"),
            user("carol", "GROUP_platform-team"),
            user("dave"),
            user("admin", "GROUP_admin"));
    }

    private static UserDetails user(String name, String... groups) {
        return User.withUsername(name).password("{noop}" + name + "-pw").authorities(groups).build();
    }
}
```

`{noop}` means "plain text password". Fine for a local demo, never for real systems.

### Step 9 — The filter and the retriever

`RetrievalRequest` makes the user **mandatory**. You cannot call the retriever without one.

```java
public record RetrievalRequest(String query, java.util.Optional<String> product,
                               int topK, UserContext user) {
    public RetrievalRequest {
        java.util.Objects.requireNonNull(user, "user is mandatory");
    }
}
```

```java
package com.example.rag.security;

import co.elastic.clients.elasticsearch._types.FieldValue;
import co.elastic.clients.elasticsearch._types.query_dsl.Query;
import java.util.List;

public final class AclFilter {
    private AclFilter() {}

    public static Query visibleTo(UserContext user) {
        List<FieldValue> labels = user.visibleLabels().stream().map(FieldValue::of).toList();
        return Query.of(q -> q.terms(t -> t.field("acl_groups").terms(v -> v.value(labels))));
    }
}
```

In your retriever, build **one** `filters` list and hand it to both queries:

```java
List<Query> filters = new ArrayList<>();
filters.add(AclFilter.visibleTo(req.user()));                       // always first, always present
req.product().ifPresent(p ->
    filters.add(Query.of(q -> q.term(t -> t.field("product").value(p)))));

// Vector branch: the filter runs inside the kNN search (pre-filter)
var vectorRes = es.search(s -> s.index("chunks")
    .knn(k -> k.field("embedding").queryVector(queryVector)
               .k(req.topK()).numCandidates(100).filter(filters))
    .size(req.topK())
    .source(src -> src.filter(f -> f.excludes("embedding"))), ChunkHit.class);

// Keyword branch: same list, inside bool.filter
var bm25Res = es.search(s -> s.index("chunks")
    .query(q -> q.bool(b -> b
        .must(m -> m.match(mm -> mm.field("content").query(req.query())))
        .filter(filters)))
    .size(req.topK())
    .source(src -> src.filter(f -> f.excludes("embedding"))), ChunkHit.class);
```

If you use Elasticsearch's `retriever` API for RRF (Ch 11), the ACL filter must be inside **every child retriever**. A filter only on the outer request is the single most common leakage bug; the tests below catch it.

### Step 10 — The controller never accepts identity from the body

```java
record AskRequest(@jakarta.validation.constraints.NotBlank String question, String product) {}

@PostMapping("/ask")
AskResponse ask(@RequestBody AskRequest body, Authentication auth) {
    UserContext user = UserContext.from(auth);      // the ONLY source of identity
    return askService.ask(body.question(), java.util.Optional.ofNullable(body.product()), user);
}
```

There is deliberately no `groups` field. Even if a caller sends `{"question":"...","groups":["admin"]}`, nothing reads it.

### Step 11 — Make the caches and memory permission-aware

This is where real systems leak, because the retriever is safe but a cache sits in front of it.

| Store (from) | Leak | Fix |
|---|---|---|
| Answer cache (Ch 20) | Alice's answer served to Dave | Key includes `user.aclFingerprint()` |
| Query-embedding cache (Ch 20) | None: embedding of a question is not secret | Leave user-independent (cheaper) |
| Chat history (Ch 21) | Guessing another user's `conversationId` (IDOR, insecure direct object reference) | Store `userId` with the conversation; reject if it differs |
| Rate limit (Ch 20) | Shared bucket | Key by `userId` |

```java
static String answerKey(UserContext u, String indexVersion, String question, String product) {
    return "ans:%s:%s:%s".formatted(indexVersion, u.aclFingerprint(),
            sha256Short(question.strip().toLowerCase() + "|" + product));
}
```

Two users with identical groups share cache entries (good for hit rate); different groups never do.

### Step 12 — The leakage test suite

Use the same Testcontainers Elasticsearch setup as Ch 5. Index a few chunks per product with ACLs from `AclResolver` (or a test stub that mirrors the policy table).

```java
@SpringBootTest
class PermissionLeakageIT {

    @Autowired Retriever retriever;

    static final Set<String> ALL = Set.of("spring-boot","spring-ai","kafka","elasticsearch","kubernetes");
    // one question that clearly matches each product
    static final List<String> QUESTIONS = List.of(
        "How do I expose actuator health endpoints?", "How do I configure a ChatClient?",
        "What is a Kafka consumer group?", "How do I create a dense_vector mapping?",
        "How do I set a readiness probe?");

    static Stream<Arguments> matrix() {
        return Stream.of(
            arguments("alice", Set.of("spring-team"),   Set.of("spring-boot","spring-ai")),
            arguments("bob",   Set.of("data-team"),     Set.of("spring-boot","kafka","elasticsearch")),
            arguments("carol", Set.of("platform-team"), Set.of("spring-boot","kafka","kubernetes")),
            arguments("dave",  Set.<String>of(),        Set.of("spring-boot")),
            arguments("admin", Set.of("admin"),         ALL));
    }

    @ParameterizedTest
    @MethodSource("matrix")
    void userOnlyGetsAllowedProducts(String id, Set<String> groups, Set<String> allowed) {
        var user = new UserContext(id, groups);
        for (String q : QUESTIONS) {
            var hits = retriever.search(new RetrievalRequest(q, Optional.empty(), 10, user));
            assertThat(hits).extracting(Hit::product).isSubsetOf(allowed);
        }
    }

    @Test // makes the suite non-vacuous: if admin finds nothing, the data is broken, not secure
    void adminSeesEveryProduct() {
        var admin = new UserContext("admin", Set.of("admin"));
        var seen = QUESTIONS.stream()
            .flatMap(q -> retriever.search(new RetrievalRequest(q, Optional.empty(), 10, admin)).stream())
            .map(Hit::product).collect(Collectors.toSet());
        assertThat(seen).containsAll(ALL);
    }

    @Test
    void forbiddenProductFilterReturnsEmptyNotError() {
        var dave = new UserContext("dave", Set.of());
        var hits = retriever.search(new RetrievalRequest("Kafka consumer group", Optional.of("kafka"), 10, dave));
        assertThat(hits).isEmpty();
    }

    @Test
    void chunkWithoutAclIsInvisibleToEveryone() { /* index a chunk with no acl_groups; assert nobody (even admin) gets it */ }

    @Test
    void cachedAnswerIsNotSharedAcrossPermissionSets() { /* alice asks, then dave asks the same question; dave must not get alice's answer */ }
}
```

Also add one HTTP-level test (MockMvc, or `curl` in your smoke script) that sends `"groups":["admin"]` in the body as `dave` and asserts no restricted citation appears. Check the Boot 4 test-starter names in `docs/versions.md`, since Boot 4 split test support into per-technology modules.

### Step 13 — Manual check

```bash
for u in alice bob dave admin; do
  echo "== $u"
  curl -s -u "$u:$u-pw" localhost:8080/ask -H 'Content-Type: application/json' \
    -d '{"question":"What is a Kafka consumer group?"}' | jq '.sources[].product' | sort -u
done
```

Expected: `alice` gets no Kafka sources and a refusal; `bob` and `admin` get Kafka; `dave` gets a refusal.

---

## 6. Production notes

- **Do not reveal that something exists.** "You are not allowed to see Kafka docs" confirms the docs exist. Use the same refusal as "no evidence found". Never return counts or scores of forbidden hits.
- **ACL drift.** The chunk copy can fall behind PostgreSQL. Add a nightly reconcile: compare `product_acl` with distinct `(product, acl_groups)` in Elasticsearch; alert on mismatch; fix with `_update_by_query`. When policy changes, update chunks immediately (same script), and flush the answer cache for affected fingerprints.
- **Terms limit.** A `terms` query has a limit (`index.max_terms_count`, default 65,536). A user in thousands of groups will hit it. Real systems fold groups into roles, or use a terms lookup, or index per tenant.
- **Per-user ACLs vs groups.** Per-user lists explode in size. Prefer groups; keep user-level exceptions rare.
- **Deny rules.** "Everyone except X" does not fit a positive terms filter. Model it as groups, not negation.
- **Group source.** Read groups from a **server-side** source (IdP token verified by the server, or the user store). Never from a request field.
- **Logs.** Do not log retrieved chunk *text* for restricted content. Log chunk ids (Ch 24).
- **Defence in depth.** Optionally add a read-only Elasticsearch API key for the app, scoped to the `chunks` alias, so a bug in the app cannot write or touch other indexes. DLS would add another layer if you have the licence.
- **Index-per-tenant** (separate index per customer) is stronger isolation than filters but costs more shards. For true multi-tenancy with hard guarantees, consider it.

---

## 7. Common mistakes

1. Filtering **after** retrieval.
2. Putting the ACL filter only on the outer request when using retrievers / RRF.
3. Letting the client send `groups` or `userId`.
4. An admin `if (isAdmin) skipFilter` branch.
5. Missing `acl_groups` treated as "public" (fail **open**).
6. Caches keyed by question only.
7. Tests that pass because the dataset returned nothing (no `adminSeesEveryProduct` check).
8. A helpful refusal that names the restricted product.

---

## 8. Checkpoint

1. Why does post-filtering fail even if you never show forbidden chunks to the user?
2. What does "fail closed" mean here, and which line of the design guarantees it?
3. Why is the query-embedding cache safe to share across users but the answer cache is not?
4. Why add `admin` to chunk data instead of bypassing the filter for admins?
5. What breaks when a user belongs to 100,000 groups, and what are two ways out?

**Exercise.** Add a per-document override: table `document_acl(doc_id, group_name)`; ingestion uses the override if one exists, else the product policy. Add a test where `kafka:design` is readable by `spring-team` only (plus admin), and show alice sees that one page and nothing else from Kafka.

---

## 9. Interview / portfolio angle

**90-second story.** "Retrieval is the real access-control point in a RAG system, because the model repeats whatever it is given. I enforce permissions as a server-built pre-filter inside both the kNN and BM25 queries. Chunks carry ACL labels copied from a PostgreSQL policy table, missing labels mean invisible, and caches are keyed by a permission fingerprint. I proved it with a matrix test that also checks admin can see everything, so the test cannot pass by returning nothing."

**README section: "Security model".** The 5×5 user/product table, the sequence diagram, a sentence on why post-filtering and prompt-level rules are not security, the licence note on DLS, and the test command.

---

## 10. Summary

- Permissions belong in the search query, as a pre-filter in every sub-query.
- Chunks carry `acl_groups`; missing means invisible (fail closed).
- Identity comes only from the authenticated server-side context, never the request body.
- Caches and chat memory are part of the attack surface; key them by permission and owner.
- A leakage test is only meaningful if a privileged user proves the data exists.

**Next chapter (23):** the retrieved text itself can attack you. We treat documents as untrusted input and build a prompt-injection test set.

---

## 11. Progress note (paste into curriculum.md section 9)

```markdown
### Ch 22 — Per-user permission filters
- Done: product_acl policy table (Flyway), acl_groups keyword on chunks (mapping + backfill), AclResolver, UserContext from Spring Security, AclFilter applied inside kNN and BM25, permission-aware answer cache and conversation ownership check, leakage matrix test with non-vacuous admin check; tag ch22.
- Decided: group-based ACL with fail-closed missing labels; "admin" and "public" handled as data labels, no bypass; app-side enforcement because Elasticsearch DLS needs a paid tier; identity never read from the request body.
- Next / open: Ch 23 treats retrieved text as untrusted; add nightly ACL reconcile job; check Boot 4 test-starter names; revisit groups from OIDC token instead of in-memory demo users.
```
