# Chapter 4: Project skeleton, Docker Compose and Elasticsearch

| | |
|---|---|
| **Chapter** | 4 of 29 (Phase 1: Naive RAG end to end) |
| **Estimated time** | About 3 hours, split across two sessions |
| **Prerequisites** | Chapters 1 and 2 done. Docker Desktop (or Docker Engine plus the Compose plugin) installed. Java 21 and Maven 3.9+ installed. About 4 GB of free RAM for Docker. |
| **Versions assumed** | Java 21, Spring Boot 4.1.0 (same as Chapter 1), Elasticsearch 9.x (see the version note in section 3.5). Spring AI arrives in Chapter 8. |

> **Before you start:** your progress table lists Chapter 3 as not started. Chapter 3 is where we chose Elasticsearch in an ADR (architecture decision record). This chapter relies on that choice, so skim Chapter 3 first if you can. Nothing in this chapter depends on Chapter 3's diagrams or code, so you are not blocked.

---

## 1. Goal

After this chapter you can:

1. Start a local Elasticsearch server with one command (`docker compose up`).
2. Explain what a container, an image and a volume are, in plain words.
3. Create a Spring Boot project with the right dependencies and a clear folder layout.
4. Connect the app to Elasticsearch through configuration, not hard-coded values.
5. Prove the connection works with a health check, a startup log line and a smoke-test script.

You will not build search yet. That starts in Chapter 5 (index mapping) and Chapter 8 (indexing).

---

## 2. The simple idea

Think of building a restaurant kitchen. Before you cook, you set up the kitchen: the stove, the fridge, the pantry, and the rules for where things go. This chapter is that setup step. The **project skeleton** is the empty kitchen layout (folders and build file). **Docker Compose** is a single recipe card that says "install the oven and the fridge, in these sizes, with these plugs." **Elasticsearch** is the pantry where we will store the food (document chunks) so we can find any ingredient fast. Once the kitchen runs, we check that every appliance is switched on before we start cooking.

---

## 3. Concepts, step by step

### 3.1 Containers, images, Docker Compose and volumes

**Why:** Elasticsearch is a large Java server with many settings. Installing it by hand on your laptop gives different results on every machine, and that is painful when you come back to the project in six months.

**What:**

- A **container** is a running program packaged with everything it needs (its files, libraries and settings), isolated from the rest of your computer. Think of a shipping container: the same box works on a truck, a ship or a train.
- An **image** is the packaged, read-only template you start a container from. Think of the image as a recipe and the container as the dish you cooked from it.
- **Docker Compose** is a tool that starts several containers together from one file, `docker-compose.yml` (the modern Compose file is also called `compose.yaml`, and both names work). It also wires them to a shared network and to storage.
- A **volume** is storage that lives outside the container. A container is disposable: when you remove it, its files go with it. A volume keeps your Elasticsearch data safe across restarts.

**Analogy for volumes:** the container is a rented food truck. The volume is your fridge at home. You can swap trucks, but the food you keep in the fridge stays.

### 3.2 What Elasticsearch is

**Why:** RAG needs a place to store chunks of text and find the right ones fast. A normal database is good at exact matches (`WHERE status = 'ACTIVE'`) but poor at "find text about rolling restarts."

**What:** Elasticsearch is a search server. You send it JSON documents, it builds an index (a lookup structure, like the index at the back of a textbook), and you ask it questions over HTTP. It is built on Apache Lucene, a search library.

Key words you will see in this course:

- **Document:** one JSON object stored in Elasticsearch. In our project, one document = one chunk of text plus metadata (`product`, `source_url`, and so on).
- **Index:** a named collection of documents, like a table in a database. Our index will be called `chunks`.
- **Field:** one key in the JSON, like `product` or `text`.
- **Mapping:** the schema for an index. It says whether a field is text (analysed for keyword search), a keyword (exact match), a number, or a vector. Chapter 5 designs this.
- **Shard:** a slice of an index. Elasticsearch splits big indexes into shards so it can spread them over machines. Our single-node dev cluster has one shard per index by default, which is enough for now.
- **Node and cluster:** a node is one running Elasticsearch process. A cluster is one or more nodes that work together. We run one node.
- **Alias:** a name that points to an index. Chapter 5 uses an alias (`chunks`) pointing to a versioned index (`chunks_v1`), so we can rebuild the index later without changing app code.

**Analogy:** an Elasticsearch index is like a library catalogue. Every book (document) has cards for its title, author and subject (fields). The catalogue is organised so you can look up a word or topic and find matching books in milliseconds.

### 3.3 Why Elasticsearch for RAG (a preview)

RAG (retrieval-augmented generation) needs two kinds of search:

1. **Keyword search (BM25):** finds chunks containing the exact words you typed, like `"rolling restart"`. Good for product names, error codes and function names.
2. **Vector search (kNN):** finds chunks whose meaning is close to your question, even when the words differ. You store each chunk's **embedding** (a list of numbers that represents its meaning, explained in Chapter 2) in a `dense_vector` field.

Elasticsearch can do both in one place. That is why we chose it in Chapter 3. Chapter 11 combines them with hybrid search. For now, you just need to know the server is ready and reachable.

### 3.4 Spring Boot in five minutes

**Why:** Spring Boot removes most of the setup work for Java web apps. You add a dependency, and Boot configures the rest.

**What you need to know for this chapter:**

- **Starter dependencies:** a `spring-boot-starter-*` artifact brings in a group of libraries that work together. For example, `spring-boot-starter-actuator` adds health and metrics endpoints.
- **Auto-configuration:** when a library is on the classpath, Boot creates the beans (objects managed by Spring) it usually needs. If the Elasticsearch starter is present and `spring.elasticsearch.uris` is set, Boot creates an `ElasticsearchClient` bean for you. You inject it wherever you need it.
- **Externalised configuration:** settings live in `application.yml`, environment variables or command-line arguments. The code reads them through names like `spring.elasticsearch.uris`. The same jar runs on your laptop, in Docker and in Kubernetes with different settings. This is how we keep secrets and URLs out of the code.
- **Actuator:** a module that exposes operational endpoints such as `/actuator/health`. Kubernetes will use these endpoints for probes in Chapter 25.

### 3.5 Pinning versions and the Boot 3.5 vs 4.x decision

**Why:** The most common cause of "it worked yesterday" is a version change you did not notice. Spring AI, Spring Boot and Elasticsearch all release often. If you do not pin versions, your build can change under you.

**Decision (record this in `docs/versions.md`):**

| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Spring Boot 3.5 | More tutorials and answers online; very stable | Older; Spring AI 2.x targets the newer Boot line, so we would be swimming against the current | Not chosen |
| **Spring Boot 4.1.0** | Matches Chapter 1 and Chapter 2 notes; newer Spring AI works with it | Fewer blog posts; some starter names changed (for example `spring-boot-starter-web` became `spring-boot-starter-webmvc`) | **Chosen** |

Because Chapter 1 and Chapter 2 already used Spring Boot 4.1.0, we keep it. Chapter 4 is the place to pin it, so later chapters inherit it.

**Version note for Elasticsearch:** this chapter assumes the 9.x line. Before you write the number into `.env`, open the Elastic release page or Docker Hub and pick the **latest 9.x patch release**. This is a deliberate step, not a formality: the chapter did not verify the exact patch number at writing time, and you should record the number you actually use in `docs/versions.md`.

Also check the **licence** of Elasticsearch itself. Elastic publishes it under several licence options (including AGPL-3.0 and the Elastic License) and some features need a paid subscription tier. Chapter 11 explains which features matter for us, including the RRF (reciprocal rank fusion) hybrid features.

### 3.6 Security in development vs production

Elasticsearch 8 and later turn security on by default: HTTPS, a password for the `elastic` user, and certificates. That is good for production and painful for a first local run.

In this chapter we **turn security off for local development only**, so you can talk to `http://localhost:9200` with no certificates. This is a conscious trade-off. Chapter 22 (permissions) and Chapter 25 (Kubernetes) bring security back, and you will then configure users, passwords and TLS. Do not copy the security-off setting into anything that is reachable from the internet.

---

## 4. Diagrams

### 4.1 Local development architecture (end of this chapter)

```mermaid
flowchart LR
  subgraph Laptop["Your laptop"]
    IDE["Maven: mvn spring-boot:run"]
    APP["rag-assistant<br/>Spring Boot app<br/>:8080"]
  end

  subgraph Compose["Docker Compose project"]
    ES[("Elasticsearch 9.x<br/>container :9200")]
    VOL[("Volume<br/>es-data")]
  end

  IDE --> APP
  APP -- "HTTP JSON<br/>spring.elasticsearch.uris" --> ES
  ES --- VOL
```

### 4.2 What happens at startup

```mermaid
sequenceDiagram
  participant You
  participant Compose as Docker Compose
  participant ES as Elasticsearch
  participant App as Spring Boot app

  You->>Compose: docker compose up -d --wait
  Compose->>ES: start container
  loop until healthy
    Compose->>ES: GET _cluster/health
    ES-->>Compose: yellow or green
  end
  Compose-->>You: elasticsearch is healthy
  You->>App: mvn spring-boot:run
  App->>ES: cluster health (ApplicationRunner)
  ES-->>App: status=yellow, nodes=1
  App-->>You: log line and /actuator/health UP
```

---

## 5. Hands-on

You will build the skeleton step by step. Work in a new folder, separate from your Chapter 1 and Chapter 2 code, so you can compare later.

### Step 1: Create the folder layout

```bash
mkdir -p rag-assistant && cd rag-assistant
mkdir -p src/main/java/dev/hashar/ragassistant \
         src/main/resources \
         src/test/java/dev/hashar/ragassistant \
         data/raw data/starter eval docs scripts
git init
```

Expected: the folders exist and `git init` prints `Initialized empty Git repository`.

We use **one Maven module** for now. Multi-module projects (for example, separate ingestion and API modules) make sense later, after the design is stable. Splitting too early costs time and buys nothing for a single developer.

### Step 2: Write the Maven build file

Create `pom.xml` in the project root:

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
  <artifactId>rag-assistant</artifactId>
  <version>0.1.0-SNAPSHOT</version>
  <name>rag-assistant</name>
  <description>Developer-docs RAG assistant built on Spring Boot and Elasticsearch</description>

  <properties>
    <java.version>21</java.version>
  </properties>

  <dependencies>
    <!-- Web endpoints (/ask arrives in Chapter 9) -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>

    <!-- /actuator/health and other operational endpoints -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Elasticsearch client, auto-configured by Spring Boot -->
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-data-elasticsearch</artifactId>
    </dependency>

    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-test</artifactId>
      <scope>test</scope>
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

Then generate the Maven wrapper so everyone uses the same Maven version:

```bash
mvn wrapper:wrapper
```

Expected: `mvnw`, `mvnw.cmd` and `.mvn/` appear in the project root.

> **Why no Spring AI yet?** Spring AI brings its own BOM (bill of materials, a list of compatible versions) and starters. Adding it now would add risk before we need it. Chapter 8 adds it.

### Step 3: Create the application class

`src/main/java/dev/hashar/ragassistant/RagAssistantApplication.java`:

```java
package dev.hashar.ragassistant;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication
@ConfigurationPropertiesScan
public class RagAssistantApplication {

    public static void main(String[] args) {
        SpringApplication.run(RagAssistantApplication.class, args);
    }
}
```

`@ConfigurationPropertiesScan` tells Boot to look for typed configuration classes such as the one in the next step.

### Step 4: Add typed configuration for the RAG settings

Reading settings through `@Value("${...}")` scattered across the code is hard to maintain. A typed class keeps them in one place and fails at startup if a value is malformed.

`src/main/java/dev/hashar/ragassistant/config/RagProperties.java`:

```java
package dev.hashar.ragassistant.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

/**
 * All project-specific settings live under the "rag" prefix in application.yml.
 */
@ConfigurationProperties(prefix = "rag")
public record RagProperties(Elasticsearch elasticsearch) {

    public record Elasticsearch(String indexAlias) {
    }
}
```

### Step 5: Add the configuration file

`src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: rag-assistant
  elasticsearch:
    # Overridable with the ES_URIS environment variable, for example in Kubernetes later
    uris: ${ES_URIS:http://localhost:9200}

rag:
  elasticsearch:
    index-alias: chunks   # Chapter 5 creates the index behind this alias

management:
  endpoints:
    web:
      exposure:
        include: health,info
  endpoint:
    health:
      show-components: always   # dev only: show each component's status in the JSON
```

The `${ES_URIS:http://localhost:9200}` syntax means "use the environment variable `ES_URIS` if it exists, otherwise use the default after the colon." This pattern lets you change the server address without touching code.

### Step 6: Add a startup check

This class asks Elasticsearch for its cluster health when the app starts. If the server is unreachable, the app fails immediately with a clear error, instead of failing later on the first user request.

`src/main/java/dev/hashar/ragassistant/search/ElasticsearchStartupCheck.java`:

```java
package dev.hashar.ragassistant.search;

import co.elastic.clients.elasticsearch.ElasticsearchClient;
import co.elastic.clients.elasticsearch.cluster.HealthResponse;
import java.io.IOException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
class ElasticsearchStartupCheck implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(ElasticsearchStartupCheck.class);

    private final ElasticsearchClient client;

    ElasticsearchStartupCheck(ElasticsearchClient client) {
        this.client = client;
    }

    @Override
    public void run(ApplicationArguments args) throws IOException {
        HealthResponse health = client.cluster().health();
        log.info("Elasticsearch cluster='{}' status={} nodes={}",
                health.clusterName(), health.status(), health.numberOfNodes());
    }
}
```

`ElasticsearchClient` is the official Java client for Elasticsearch. Spring Boot creates it for you from `spring.elasticsearch.uris`. If your IDE cannot find the class, check that the `spring-boot-starter-data-elasticsearch` dependency is in `pom.xml` and reload the Maven project.

### Step 7: Write the Docker Compose file

Create `docker-compose.yml` in the project root:

```yaml
name: rag-assistant

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:${ES_VERSION:?set ES_VERSION in .env}
    container_name: rag-es
    environment:
      - discovery.type=single-node          # one node, no cluster discovery
      - xpack.security.enabled=false        # DEV ONLY, see section 3.6
      - ES_JAVA_OPTS=-Xms1g -Xmx1g          # JVM heap: keep it at about half the container memory
    ports:
      - "9200:9200"
    volumes:
      - es-data:/usr/share/elasticsearch/data
    mem_limit: 2g                           # leave room for the JVM and Lucene outside the heap
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS 'http://localhost:9200/_cluster/health?wait_for_status=yellow&timeout=5s' > /dev/null"]
      interval: 10s
      timeout: 10s
      retries: 12
      start_period: 30s
    restart: unless-stopped

  kibana:                                   # optional web UI, started only with the "tools" profile
    image: docker.elastic.co/kibana/kibana:${ES_VERSION:?set ES_VERSION in .env}
    container_name: rag-kibana
    profiles: ["tools"]
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      elasticsearch:
        condition: service_healthy

volumes:
  es-data:
```

Things to notice:

- `${ES_VERSION:?...}` reads the version from the `.env` file and refuses to start if it is missing. This prevents accidentally running `latest`.
- `ports: "9200:9200"` publishes the container port on your laptop. Inside the Compose network, Kibana reaches Elasticsearch at `elasticsearch:9200` (the service name), not `localhost`.
- The health check is what makes `docker compose up --wait` meaningful.

### Step 8: Pin the version and ignore local secrets

Create `.env.example` (committed, as a template):

```bash
# Copy to .env and fill in. .env is never committed.
# Pick the latest 9.x patch from the Elastic release page and record it in docs/versions.md
ES_VERSION=9.0.0
```

Then copy it and replace the value with the patch release you verified:

```bash
cp .env.example .env
```

Create `.gitignore`:

```gitignore
# Build output
target/
.mvn/wrapper/maven-wrapper.jar

# Local secrets and environment
.env

# Docs content is never committed (see section 3.2 of curriculum.md)
data/raw/
data/starter/

# IDE and OS noise
.idea/
*.iml
.vscode/
.DS_Store
```

> **Warning about `ES_VERSION=9.0.0` in the example:** this placeholder shows the format only. Replace it with the latest 9.x patch you verify. Do not leave it as a guess.

### Step 9: Start Elasticsearch

On Linux only, Elasticsearch needs a kernel setting higher than the default. Run this once per machine (it resets after a reboot unless you make it permanent):

```bash
sudo sysctl -w vm.max_map_count=262144
```

Then start the service and wait until it reports healthy:

```bash
docker compose up -d --wait elasticsearch
```

Expected output (abbreviated):

```text
[+] Running 2/2
 ✔ Network rag-assistant_default   Created
 ✔ Container rag-es                Healthy
```

Check it by hand:

```bash
curl -s 'http://localhost:9200/_cluster/health?pretty'
```

Expected output (abbreviated):

```json
{
  "cluster_name" : "docker-cluster",
  "status" : "yellow",
  "number_of_nodes" : 1,
  ...
}
```

`yellow` is normal on a single node. It means every primary shard is assigned, but replica shards (backup copies) have nowhere to go, because there is only one node. You will see `yellow` throughout this course. In production you run at least three nodes to reach `green`.

Optional: start Kibana as well, to browse indexes in a web UI:

```bash
docker compose --profile tools up -d kibana
```

Then open `http://localhost:5601`.

### Step 10: Run the app and check it

Run the app in one terminal:

```bash
./mvnw spring-boot:run
```

Expected log lines near the end (timestamps and thread names removed for clarity):

```text
Tomcat started on port 8080
Started RagAssistantApplication in 3.2 seconds
Elasticsearch cluster='docker-cluster' status=yellow nodes=1
```

In a second terminal, check the health endpoint:

```bash
curl -s http://localhost:8080/actuator/health | python3 -m json.tool
```

Expected output (abbreviated):

```json
{
    "status": "UP",
    "components": {
        "elasticsearch": {
            "status": "UP",
            "details": { ... }
        },
        ...
    }
}
```

Look for the `elasticsearch` component. If it says `DOWN`, read section 7.

### Step 11: Write the smoke test script

A smoke test is a quick script that checks the whole path works from a clean start. Create `scripts/smoke-test.sh`:

```bash
#!/usr/bin/env bash
# Starts Elasticsearch, starts the app, and checks both health endpoints.
set -euo pipefail

echo "1/3 Starting Elasticsearch (waits for healthy)..."
docker compose up -d --wait elasticsearch

echo "2/3 Checking Elasticsearch directly..."
curl -fsS 'http://localhost:9200/_cluster/health' > /dev/null
echo "    OK"

echo "3/3 Starting the app and waiting for /actuator/health..."
./mvnw -q spring-boot:run > app.log 2>&1 &
APP_PID=$!
trap 'kill "$APP_PID" 2>/dev/null || true' EXIT

for _ in $(seq 1 60); do
  if curl -fsS http://localhost:8080/actuator/health 2>/dev/null | grep -q '"status":"UP"'; then
    echo "    OK: app is UP. Log is in app.log"
    exit 0
  fi
  sleep 2
done

echo "    FAILED: app did not become healthy in 2 minutes. See app.log"
exit 1
```

Make it executable and run it:

```bash
chmod +x scripts/smoke-test.sh
./scripts/smoke-test.sh
```

Expected output:

```text
1/3 Starting Elasticsearch (waits for healthy)...
2/3 Checking Elasticsearch directly...
    OK
3/3 Starting the app and waiting for /actuator/health...
    OK: app is UP. Log is in app.log
```

Stop everything when you are done:

```bash
docker compose down        # stops containers, keeps the es-data volume
```

Use `docker compose down -v` only when you want to delete the data volume too.

### Step 12: Commit

```bash
git add -A
git status          # confirm .env, data/raw and target/ are NOT listed
git commit -m "ch04: project skeleton, docker compose, elasticsearch connectivity"
git tag ch04
```

Then create `docs/versions.md`, commit it, and tag it with the same chapter tag:

```markdown
# Versions

| Component | Version | Decided in | Notes |
|---|---|---|---|
| Java | 21 | Ch 4 | Boot 4.1 supports 17+; 21 is LTS |
| Spring Boot | 4.1.0 | Ch 1 (confirmed Ch 4) | Chosen over 3.5, see Ch 4 section 3.5 |
| Spring AI | 2.0.0 | Ch 1 (added in Ch 8) | BOM added in Ch 8 |
| Elasticsearch | 9.x (record exact patch) | Ch 4 | Dev security disabled |
| Maven | 3.9+ (wrapper) | Ch 4 | Wrapper pinned in repo |
```

---

## 6. Production notes

**Pin image tags, never `latest`.** `latest` changes without warning. A tag like `9.0.0` (or the exact patch you verified) means the image you tested is the image you deploy. Our `${ES_VERSION:?...}` syntax makes this the default.

**Heap size is a real knob.** Elasticsearch runs on the JVM. The heap (`-Xmx`) holds data structures; Lucene uses the rest of the memory through the operating system's file cache. Common guidance: heap about half of the container's memory, never above about 31 GB (above that the JVM loses compressed pointers). Our 1 GB heap in a 2 GB container follows this rule.

**Volumes are your data.** Anything that matters must live in a named volume or a managed disk. In Kubernetes (Chapter 25) this becomes a PersistentVolumeClaim. Losing `es-data` means re-ingesting everything, which Chapter 8 makes cheap but not free.

**Single node is for development only.** A single node has no replicas, so one disk failure loses data. Production clusters use at least three nodes, replicas and snapshots to object storage. Chapter 25 documents the trade-offs for our local Kubernetes setup.

**Secrets never go in `application.yml`.** Passwords and API keys come from environment variables or a secret store. Chapter 22 and Chapter 25 handle this properly. For now, `.env` is ignored by Git and the file names the variables clearly.

**Health checks protect the system.** Two layers: Compose waits for Elasticsearch to be healthy before the app starts (in production, a Kubernetes readiness probe does this), and the app's health endpoint tells load balancers whether to send traffic. Both rely on the same idea: "do not claim to be ready until you can really serve requests."

**Fail fast at startup, but do it carefully.** Our startup check throws if Elasticsearch is down, which is what we want while learning. In production you may prefer to start and report `DOWN` on health, so one dependency outage does not stop every deployment. Choose deliberately.

**Mind the host's memory.** On Docker Desktop, the VM has its own memory limit (Settings > Resources). If Elasticsearch is killed with exit code `137`, the container was out of memory.

---

## 7. Common mistakes

| Symptom | Likely cause | Fix |
|---|---|---|
| Elasticsearch container exits right away, log says `max virtual memory areas vm.max_map_count [65530] is too low` | Linux kernel setting | `sudo sysctl -w vm.max_map_count=262144` |
| Container shows `Exited (137)` | Out of memory (heap plus overhead above `mem_limit`) | Raise Docker memory or lower heap, keep heap at about half the limit |
| `ERROR: ... ES_VERSION` when running Compose | `.env` missing or variable not set | `cp .env.example .env` and set the version |
| App log: `Connection refused` to `localhost:9200` | Elasticsearch not started, or `docker compose up` ran in another folder | `docker compose ps`, then `docker compose up -d --wait elasticsearch` |
| App log: `SSL` or `certificate` error | Security is on (default in 8+) but the URI is `http://`, or the reverse | In dev, keep `xpack.security.enabled=false` and use `http://`. Chapter 22 covers secure setup. |
| Health shows `elasticsearch` as `DOWN` but curl works | App started before Elasticsearch was ready | Restart the app after the Compose health check passes |
| Kibana says it cannot reach Elasticsearch | Used `localhost:9200` inside the Kibana config | Use the service name: `http://elasticsearch:9200` |
| `git status` lists `.env` or `data/raw/` | Forgot `.gitignore` or ran `git add` before creating it | Add the ignore rules, then `git rm --cached` the file |
| Dependency for `ElasticsearchClient` not found in IDE | Maven project not reloaded | Reload the Maven project; confirm the starter is in `pom.xml` |
| Mixed Boot versions after copying code from Chapter 1 | Two `spring-boot-starter-parent` versions | Use one parent version (4.1.0) across chapters |
| `latest` tag in Compose | Quick copy-paste from a tutorial | Pin the version in `.env` |

---

## 8. Checkpoint

### Questions

1. What is the difference between an **image** and a **container**? Give one analogy of your own.
2. Why does Elasticsearch report `yellow` on a single node, and why is that acceptable for development but not for production?
3. Why does the app read `spring.elasticsearch.uris` from configuration instead of hard-coding `http://localhost:9200`? Name two environments where the value differs.
4. What does `docker compose up --wait` do that plain `docker compose up -d` does not?
5. Why did we turn off Elasticsearch security in this chapter, and which later chapters bring it back?

### Exercise

Change the app's Elasticsearch address without editing any Java or YAML file.

1. Stop the app.
2. Set the environment variable `ES_URIS` to a wrong port, for example `http://localhost:9201`, and run the app. Predict what the startup log will show before you run it.
3. Fix it by setting `ES_URIS` to the right address. Confirm `/actuator/health` returns `UP`.
4. Write down in one sentence why this is better than editing `application.yml` each time.

Then add one more thing: change the Compose file to publish Elasticsearch on port `9250` instead of `9200`. Update `ES_URIS` to match, and run `./scripts/smoke-test.sh` to confirm the whole path still works. Revert the change afterwards, because the rest of the course assumes `9200`.

### Answer key (try first)

1. An image is the packaged template (recipe); a container is a running instance (dish). Analogy: an image is a class, a container is an object created from it.
2. `yellow` means primaries are assigned but replicas are not, because there is only one node to hold copies. Production needs `green`, so replicas exist and survive a node loss.
3. Dev, CI and Kubernetes each point to different Elasticsearch addresses. Configuration lets one artifact run in all three.
4. `--wait` blocks until each service's health check passes, so the command returns only when Elasticsearch can serve requests.
5. Security adds certificates and passwords that make a first run harder. We are learning the data model first. Chapters 22 and 25 restore security with users and TLS.

---

## 9. Interview and portfolio angle

**How to explain this chapter in an interview (about 60 seconds):**

> "I set up the project so that every dependency is pinned and reproducible. The search engine runs in Docker Compose with a health check, so the application only starts when Elasticsearch is ready. Connection details come from configuration, which means the same build runs locally, in CI and in Kubernetes. I also added a startup check that fails fast with a clear error, and a smoke-test script that proves the whole path works from a clean machine."

**Good follow-up points to mention:**

- Why you pinned Spring Boot 4.1.0 and wrote the decision down, with the option you rejected.
- Why you turned security off locally and when you planned to turn it back on.
- Why one Maven module was enough for now.

**What to put in the GitHub README (draft for this chapter):**

```markdown
## Running locally

Prerequisites: Docker, Java 21.

    cp .env.example .env          # set ES_VERSION to the pinned Elasticsearch 9.x patch
    docker compose up -d --wait elasticsearch
    ./mvnw spring-boot:run

Check health: http://localhost:8080/actuator/health

Versions and decisions are in docs/versions.md.
Local Elasticsearch runs with security disabled. This is for development only.
```

---

## 10. Summary and next chapter

- You now have a Spring Boot 4.1.0 project with a single Maven module, typed configuration and actuator health endpoints.
- Elasticsearch runs in Docker Compose, pinned through `.env`, with a health check and a persistent volume.
- The app connects through `spring.elasticsearch.uris` and logs the cluster status at startup.
- `docs/versions.md` and `scripts/smoke-test.sh` make the setup repeatable and recorded.
- Security is off for development on purpose; it returns in Chapters 22 and 25.

**Next chapter (Chapter 5, Index mapping design):** we design the `chunks` index. You will decide which fields are text, keyword, number and `dense_vector`, why `product` must be a `keyword` field, how an alias lets us rebuild the index later without downtime, and how the app creates the index on startup and tests it.

---

## 11. Progress note (paste under Chapter 4 in curriculum.md)

```markdown
### Ch 4 — Project skeleton, Docker Compose and Elasticsearch
- Done: rag-assistant single-module project on Spring Boot 4.1.0 (Java 21); docker-compose with ES 9.x pinned via .env, health check and es-data volume; ElasticsearchStartupCheck logs cluster status; scripts/smoke-test.sh and docs/versions.md; tag ch04.
- Decided: single Maven module for v0.1; ES security off in dev only (returns Ch 22/25); Boot 4.1 over 3.5 (recorded in versions.md). Exact ES patch number to be recorded in versions.md.
- Next / open: Ch 5 index mapping (chunks_v1 + alias); verify exact ES 9.x patch and Spring Boot starter names against current docs before Ch 8; check ES licence tier for RRF before Ch 11.
```
