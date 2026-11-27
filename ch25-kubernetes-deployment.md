# Chapter 25 — Kubernetes deployment

**Phase 4 — Security and operations · Estimated time: 6h (2 sessions) · Gaps: SD**
**Prerequisites:** Ch 4 (Docker Compose stack), Ch 18–19 (Kafka, Spring Batch), Ch 20 (Redis), Ch 22 (security config permits `/actuator/health/**`), Ch 24 (JSON logs, OTLP).
**Builds on:** your `docker-compose.yml` and `.env` (image tags), and the app's `application.yml`.

**Versions assumed**

| Item | Assumed |
|---|---|
| Java / Spring Boot | 21 / 4.1.x |
| Kubernetes (local) | kind, node image around v1.33 (pin a tag you verified; Argo CD's own test matrix used `kindest/node:v1.33.4`) |
| Elasticsearch | the exact tag in your `.env` (for example `9.3.x`) |
| PostgreSQL, Redis, Kafka | the same tags as your Compose file. Examples below: `postgres:17`, `redis:8`, `apache/kafka:4.0.0` |
| Packaging | Spring Boot buildpacks (`spring-boot:build-image`) |
| Config tool | Kustomize (built into `kubectl`) |

> Property names in the ConfigMap use Spring's relaxed environment-variable binding (`SPRING_ELASTICSEARCH_URIS`, ...). Match them to the property names you used in Ch 4–21. Two things are adapter assumptions: one image runs both the API and the ingestion worker via Spring profiles, and the Ch 19 re-index is started by a property you will adapt in the Job.

---

## 1. Goal

After this chapter you can:

- Build the app into a container image and run the **whole system** (app, Elasticsearch, PostgreSQL, Redis, Kafka) on a local Kubernetes cluster.
- Explain and configure **probes, resource requests/limits, ConfigMaps, Secrets and PersistentVolumes**.
- Show recovery: kill a pod, watch it come back with data intact.
- Say honestly what a single-node, laptop Kubernetes setup does **not** give you.

---

## 2. The simple idea

Docker Compose is one chef in one kitchen following a recipe card. Kubernetes is a restaurant manager: you say "I want two of these cooks, each with this much counter space, and replace anyone who faints", and the manager keeps that true all night.

You declare the **desired state**. Kubernetes keeps comparing it with reality and fixing the difference.

---

## 3. Concepts, step by step

You already run Kubernetes at work, so this is a short refresher aimed at the *RAG-specific* decisions.

| Object | Role in this project |
|---|---|
| **Namespace** `rag` | One folder for everything |
| **Deployment** | Stateless pods: `rag-api` (and optionally `rag-worker`) |
| **StatefulSet + PVC** | Stateful pods with stable names and disks: Elasticsearch, PostgreSQL, Kafka, Redis |
| **Service** | Stable DNS name inside the cluster (`elasticsearch`, `postgres`, ...) |
| **ConfigMap / Secret** | Non-secret settings / passwords and the LLM key |
| **Probes** | startup, readiness, liveness (below) |
| **Requests / limits** | Scheduler guarantee / hard ceiling |
| **Job** | Run-to-completion work: the Spring Batch re-index (Ch 19) |
| **Kustomize** | Base manifests plus per-environment overlays, no templating language |

### 3.1 The three probes, applied to a Spring app

- **Startup probe:** "has it finished booting?" Slow JVM start would otherwise get the pod killed by liveness. Gives a generous window once.
- **Readiness probe:** "should it receive traffic right now?" Failure removes the pod from the Service, but does **not** restart it.
- **Liveness probe:** "is it stuck beyond repair?" Failure **restarts** the container.

Spring Boot exposes `/actuator/health/liveness` and `/actuator/health/readiness`, enabled automatically when it detects Kubernetes.

**Rule: liveness must never depend on external systems.** If liveness checks Elasticsearch and Elasticsearch blips, Kubernetes restarts *every* app pod, turning a small outage into a big one. Readiness may include dependencies, but think twice: if every replica goes unready at once, you get a total outage instead of a partly working service. For this app, keep readiness as just Spring's `readinessState`, and let `/ask` return a clean 503 when Elasticsearch is down.

### 3.2 Requests and limits

- **Request:** what the scheduler reserves. Too low means noisy neighbours and throttling.
- **Memory limit:** exceed it and the container is **OOM-killed**. For a JVM, set `-XX:MaxRAMPercentage` (we use 70) so the heap leaves room for metaspace, threads and buffers.
- **CPU limit:** often skipped for latency-sensitive services because throttling adds latency. We set a CPU *request* and no CPU limit, and say so.

### 3.3 Graceful shutdown

During a rolling update Kubernetes sends SIGTERM while the endpoint may still be receiving traffic. Combine `server.shutdown=graceful`, a Spring shutdown timeout, a short `preStop` sleep, and `terminationGracePeriodSeconds` longer than all of them.

### 3.4 Honest trade-offs: stateful systems on Kubernetes

Running Elasticsearch, PostgreSQL and Kafka as single pods on a laptop is **fine for learning and demos** and wrong for production. Production would use managed services or operators (ECK for Elasticsearch, CloudNativePG or a managed database, Strimzi for Kafka) with replicas, backups and tested restores. We document this gap instead of hiding it.

---

## 4. Diagrams

```mermaid
flowchart TB
  subgraph kind["kind cluster (single node)"]
    subgraph ns["namespace: rag"]
      API["Deployment rag-api<br/>readiness / liveness / startup"]
      WRK["Deployment rag-worker<br/>(Kafka consumers)"]
      JOB["Job reindex<br/>(Spring Batch, on demand)"]
      ES[("StatefulSet elasticsearch<br/>PVC")]
      PG[("StatefulSet postgres<br/>PVC")]
      RD[("StatefulSet redis<br/>PVC")]
      KF[("StatefulSet kafka KRaft<br/>PVC")]
      CM["ConfigMap rag-config"]
      SEC["Secret rag-secrets"]
    end
  end
  USER["curl / browser<br/>kubectl port-forward"] --> API
  API --> ES
  API --> PG
  API --> RD
  API --> KF
  WRK --> KF
  WRK --> ES
  WRK --> PG
  JOB --> ES
  JOB --> PG
  CM -.-> API
  SEC -.-> API
```

```mermaid
sequenceDiagram
  participant K as kubelet
  participant P as Pod rag-api
  participant S as Service
  K->>P: start container
  loop startupProbe
    K->>P: GET /actuator/health/liveness
  end
  Note over K,P: startup passed, liveness and readiness begin
  K->>P: GET /actuator/health/readiness
  P-->>K: 200 UP
  K->>S: add pod to endpoints
  Note over K,P: rolling update: preStop sleep, SIGTERM, graceful drain, exit
```

---

## 5. Hands-on

### Folder layout

```
k8s/
├── kind-config.yaml
├── base/
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── configmap.yaml
│   ├── elasticsearch.yaml
│   ├── postgres.yaml
│   ├── redis.yaml
│   ├── kafka.yaml
│   └── rag-api.yaml
├── overlays/kind/kustomization.yaml
└── jobs/reindex-job.yaml            # not in the kustomization; run on demand
scripts/k8s-secrets.sh
```

### Step 0 — Capacity check

Rough memory for everything: Elasticsearch about 1.5 GB limit, Kafka 1 GB, app 1 GB, PostgreSQL 0.5 GB, Redis 0.25 GB, plus the kind node. Give Docker at least **8 GB**. On Linux, Elasticsearch needs the host setting `vm.max_map_count` of at least 262144 (`sudo sysctl -w vm.max_map_count=262144`); Docker Desktop on macOS/Windows usually has it already. With `discovery.type=single-node` the bootstrap check is skipped, but keep the setting for realistic behaviour.

### Step 1 — Prepare the app

`application-k8s.yml`:

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
management:
  endpoint:
    health:
      probes:
        enabled: true
  endpoints:
    web:
      exposure:
        include: health,info,metrics
logging:
  structured:
    format:
      console: logstash
```

Your Ch 22 security rule `requestMatchers("/actuator/health/**").permitAll()` already lets the kubelet reach the probes without credentials.

Build the image (needs Docker running; no Dockerfile required):

```bash
./mvnw -B spring-boot:build-image -DskipTests \
  -Dspring-boot.build-image.imageName=rag-assistant:dev-1
```

Create a `.dockerignore` (or confirm the buildpack ignores them) so **`data/` is never packaged**. Elasticsearch doc text must not leak into a public image (Ch licence rules from `curriculum.md` section 3.2). Fetch docs into the cluster through a Job or a mounted volume, not through the image.

### Step 2 — Create the cluster

`k8s/kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
```

```bash
kind create cluster --name rag --config k8s/kind-config.yaml
kubectl cluster-info --context kind-rag
kind load docker-image rag-assistant:dev-1 --name rag
```

Always use a **new tag** per build (`dev-1`, `dev-2`...). Re-loading the same tag does not restart pods that are already running it.

### Step 3 — Base manifests

`k8s/base/namespace.yaml`

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: rag
```

`k8s/base/configmap.yaml` (adjust property names to yours)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: rag-config
  namespace: rag
data:
  SPRING_PROFILES_ACTIVE: "k8s"
  SPRING_ELASTICSEARCH_URIS: "http://elasticsearch:9200"
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres:5432/rag"
  SPRING_DATA_REDIS_HOST: "redis"
  SPRING_KAFKA_BOOTSTRAP_SERVERS: "kafka-0.kafka:9092"
  JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70"
```

`k8s/base/elasticsearch.yaml`

```yaml
apiVersion: v1
kind: Service
metadata: { name: elasticsearch, namespace: rag }
spec:
  selector: { app: elasticsearch }
  ports: [{ name: http, port: 9200, targetPort: 9200 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: elasticsearch, namespace: rag }
spec:
  serviceName: elasticsearch
  replicas: 1
  selector: { matchLabels: { app: elasticsearch } }
  template:
    metadata: { labels: { app: elasticsearch } }
    spec:
      securityContext: { fsGroup: 1000 }
      containers:
        - name: elasticsearch
          image: docker.elastic.co/elasticsearch/elasticsearch:9.3.4   # use the tag from your .env
          ports: [{ containerPort: 9200 }]
          env:
            - { name: discovery.type, value: single-node }
            - { name: xpack.security.enabled, value: "false" }         # dev only; see production notes
            - { name: ES_JAVA_OPTS, value: "-Xms512m -Xmx512m" }
          resources:
            requests: { cpu: 500m, memory: 1Gi }
            limits: { memory: 1536Mi }
          startupProbe:
            httpGet: { path: "/_cluster/health?local=true", port: 9200 }
            periodSeconds: 5
            failureThreshold: 60
          readinessProbe:
            httpGet: { path: "/_cluster/health?local=true", port: 9200 }
            periodSeconds: 10
          volumeMounts:
            - { name: data, mountPath: /usr/share/elasticsearch/data }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 2Gi } }
```

Heap is 512 MB against a 1.5 GB limit: the Elasticsearch rule of thumb is heap at most half of the memory available, because Lucene uses the rest for the filesystem cache.

`k8s/base/postgres.yaml`

```yaml
apiVersion: v1
kind: Service
metadata: { name: postgres, namespace: rag }
spec:
  selector: { app: postgres }
  ports: [{ port: 5432 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres, namespace: rag }
spec:
  serviceName: postgres
  replicas: 1
  selector: { matchLabels: { app: postgres } }
  template:
    metadata: { labels: { app: postgres } }
    spec:
      containers:
        - name: postgres
          image: postgres:17                      # match your Compose tag
          ports: [{ containerPort: 5432 }]
          env:
            - { name: POSTGRES_DB, value: rag }
            - { name: PGDATA, value: /var/lib/postgresql/data/pgdata }
            - name: POSTGRES_USER
              valueFrom: { secretKeyRef: { name: rag-secrets, key: POSTGRES_USER } }
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: rag-secrets, key: POSTGRES_PASSWORD } }
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 512Mi }
          readinessProbe:
            exec: { command: ["sh", "-c", "pg_isready -U $POSTGRES_USER -d rag"] }
            periodSeconds: 10
          volumeMounts:
            - { name: data, mountPath: /var/lib/postgresql/data }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 1Gi } }
```

`k8s/base/redis.yaml`

```yaml
apiVersion: v1
kind: Service
metadata: { name: redis, namespace: rag }
spec:
  selector: { app: redis }
  ports: [{ port: 6379 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: redis, namespace: rag }
spec:
  serviceName: redis
  replicas: 1
  selector: { matchLabels: { app: redis } }
  template:
    metadata: { labels: { app: redis } }
    spec:
      containers:
        - name: redis
          image: redis:8                          # match your Compose tag
          args: ["--appendonly", "yes"]
          ports: [{ containerPort: 6379 }]
          resources:
            requests: { cpu: 50m, memory: 64Mi }
            limits: { memory: 256Mi }
          readinessProbe:
            exec: { command: ["redis-cli", "ping"] }
            periodSeconds: 10
          volumeMounts:
            - { name: data, mountPath: /data }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 512Mi } }
```

`k8s/base/kafka.yaml` (single-node KRaft, no ZooKeeper)

```yaml
apiVersion: v1
kind: Service
metadata: { name: kafka, namespace: rag }
spec:
  clusterIP: None                      # headless: gives kafka-0.kafka stable DNS
  selector: { app: kafka }
  ports: [{ name: broker, port: 9092 }]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: kafka, namespace: rag }
spec:
  serviceName: kafka
  replicas: 1
  selector: { matchLabels: { app: kafka } }
  template:
    metadata: { labels: { app: kafka } }
    spec:
      enableServiceLinks: false        # a Service named "kafka" would inject KAFKA_* env vars that clash
      containers:
        - name: kafka
          image: apache/kafka:4.0.0                 # match your Compose tag
          ports: [{ containerPort: 9092 }]
          env:
            - { name: KAFKA_NODE_ID, value: "1" }
            - { name: KAFKA_PROCESS_ROLES, value: "broker,controller" }
            - { name: KAFKA_LISTENERS, value: "PLAINTEXT://:9092,CONTROLLER://:9093" }
            - { name: KAFKA_ADVERTISED_LISTENERS, value: "PLAINTEXT://kafka-0.kafka:9092" }
            - { name: KAFKA_CONTROLLER_LISTENER_NAMES, value: "CONTROLLER" }
            - { name: KAFKA_LISTENER_SECURITY_PROTOCOL_MAP, value: "CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT" }
            - { name: KAFKA_CONTROLLER_QUORUM_VOTERS, value: "1@localhost:9093" }
            - { name: KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR, value: "1" }
            - { name: KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR, value: "1" }
            - { name: KAFKA_TRANSACTION_STATE_LOG_MIN_ISR, value: "1" }
            - { name: KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS, value: "0" }
            - { name: KAFKA_HEAP_OPTS, value: "-Xms512m -Xmx512m" }
          resources:
            requests: { cpu: 250m, memory: 768Mi }
            limits: { memory: 1Gi }
          readinessProbe:
            tcpSocket: { port: 9092 }
            initialDelaySeconds: 15
            periodSeconds: 10
          volumeMounts:
            - { name: data, mountPath: /var/lib/kafka/data }
  volumeClaimTemplates:
    - metadata: { name: data }
      spec:
        accessModes: ["ReadWriteOnce"]
        resources: { requests: { storage: 1Gi } }
```

Replication factor 1 is the trade-off: one broker means no fault tolerance. Production uses at least 3 brokers with replication factor 3 and `min.insync.replicas=2`.

`k8s/base/rag-api.yaml`

```yaml
apiVersion: v1
kind: Service
metadata: { name: rag-api, namespace: rag }
spec:
  selector: { app: rag-api }
  ports: [{ name: http, port: 80, targetPort: http }]
---
apiVersion: apps/v1
kind: Deployment
metadata: { name: rag-api, namespace: rag, labels: { app: rag-api } }
spec:
  replicas: 1
  strategy:
    type: RollingUpdate
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }
  selector: { matchLabels: { app: rag-api } }
  template:
    metadata: { labels: { app: rag-api } }
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: rag-assistant                       # tag set by the overlay
          imagePullPolicy: IfNotPresent
          ports: [{ name: http, containerPort: 8080 }]
          envFrom:
            - configMapRef: { name: rag-config }
            - secretRef: { name: rag-secrets }
          resources:
            requests: { cpu: 250m, memory: 768Mi }
            limits: { memory: 1Gi }                  # no CPU limit on purpose
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 5
            failureThreshold: 30                     # up to 150 s to boot
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 10
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec: { command: ["sh", "-c", "sleep 5"] }
```

For the ingestion worker, copy this Deployment as `rag-worker` with `SPRING_PROFILES_ACTIVE: "k8s,worker"` (adapt to how you split API and consumers in Ch 18) and no Service.

`k8s/base/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.yaml
  - configmap.yaml
  - elasticsearch.yaml
  - postgres.yaml
  - redis.yaml
  - kafka.yaml
  - rag-api.yaml
```

`k8s/overlays/kind/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: rag-assistant
    newName: rag-assistant
    newTag: dev-1
```

### Step 4 — Secrets (never committed)

`scripts/k8s-secrets.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${LLM_API_KEY:?set LLM_API_KEY}"
kubectl -n rag create secret generic rag-secrets \
  --from-literal=POSTGRES_USER=rag \
  --from-literal=POSTGRES_PASSWORD="${POSTGRES_PASSWORD:-change-me-locally}" \
  --from-literal=SPRING_DATASOURCE_USERNAME=rag \
  --from-literal=SPRING_DATASOURCE_PASSWORD="${POSTGRES_PASSWORD:-change-me-locally}" \
  --from-literal=SPRING_AI_OPENAI_API_KEY="$LLM_API_KEY" \
  --dry-run=client -o yaml | kubectl apply -f -
```

The last env name assumes OpenAI through Spring AI; change it to your provider's property. Add `scripts/k8s-secrets.sh` to Git, but never the secret values. A Kubernetes `Secret` is only **base64-encoded**, not encrypted; anyone who can read it in the cluster can read the value. Production: Sealed Secrets, External Secrets Operator, or a cloud secret manager (Ch 26 mentions the option).

### Step 5 — Deploy

```bash
kubectl apply -f k8s/base/namespace.yaml
LLM_API_KEY=... ./scripts/k8s-secrets.sh
kubectl apply -k k8s/overlays/kind
kubectl -n rag get pods -w
```

Expected: infrastructure pods become `1/1 Running` within a minute or two; `rag-api` stays `0/1` until it passes startup and readiness. If it crash-loops, run `kubectl -n rag logs deploy/rag-api` (JSON lines from Ch 24) and `kubectl -n rag describe pod -l app=rag-api` (events show probe failures and OOM kills).

### Step 6 — Create the topics, index and data

Flyway runs at app startup (Ch 16) and the index initializer creates `chunks_v1` (Ch 5). Then ingest the starter subset using your Ch 8 command, run as a one-off Job or from your machine through port-forwards:

```bash
kubectl -n rag port-forward svc/elasticsearch 9200:9200 &
kubectl -n rag port-forward svc/rag-api 8080:80 &
./scripts/smoke-test.sh
curl -s -u alice:alice-pw localhost:8080/ask -H 'Content-Type: application/json' \
  -d '{"question":"How do I configure a readiness probe?"}' | jq .
```

### Step 7 — The re-index Job (Ch 19 on Kubernetes)

`k8s/jobs/reindex-job.yaml` (not part of the kustomization; you start it on purpose):

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: reindex-v2
  namespace: rag
spec:
  backoffLimit: 1
  ttlSecondsAfterFinished: 86400
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: reindex
          image: rag-assistant:dev-1
          imagePullPolicy: IfNotPresent
          args: ["--spring.profiles.active=k8s,batch", "--rag.batch.job=reindex"]   # adapt to your Ch 19 trigger
          envFrom:
            - configMapRef: { name: rag-config }
            - secretRef: { name: rag-secrets }
          resources:
            requests: { cpu: 250m, memory: 768Mi }
            limits: { memory: 1Gi }
```

`kubectl apply -f k8s/jobs/reindex-job.yaml`, then `kubectl -n rag logs job/reindex-v2 -f`. Spring Batch's restartability means a failed Job can be re-run and resume from its last committed chunk.

### Step 8 — Prove recovery (do this, it is the point)

```bash
# 1. Kill the app: traffic recovers by itself
kubectl -n rag delete pod -l app=rag-api
kubectl -n rag get pods -w

# 2. Kill Elasticsearch: /ask fails cleanly, then recovers, data still there (PVC)
kubectl -n rag delete pod elasticsearch-0
curl -s -o /dev/null -w "%{http_code}\n" -u alice:alice-pw localhost:8080/ask \
  -H 'Content-Type: application/json' -d '{"question":"test"}'    # expect a 5xx, not a hang
kubectl -n rag wait --for=condition=ready pod/elasticsearch-0 --timeout=180s
curl -s localhost:9200/chunks/_count                               # same count as before

# 3. Rolling update: build dev-2, load it, change newTag, apply: zero failed requests
./mvnw -B spring-boot:build-image -DskipTests -Dspring-boot.build-image.imageName=rag-assistant:dev-2
kind load docker-image rag-assistant:dev-2 --name rag
sed -i.bak 's/newTag: dev-1/newTag: dev-2/' k8s/overlays/kind/kustomization.yaml
kubectl apply -k k8s/overlays/kind && kubectl -n rag rollout status deploy/rag-api
```

(In step 3, run a `while true; do curl ...; sleep 0.2; done` loop in another terminal and confirm no errors during the rollout.)

Write the results in `docs/kubernetes.md`: what you killed, what happened, how long recovery took.

---

## 6. Production notes

- **Not production:** single replicas, `xpack.security.enabled=false` for Elasticsearch, no TLS, plain-text Kafka, passwords in a lab Secret. Production: enable Elasticsearch security with TLS, run Elasticsearch with 3 nodes and replicas (or Elastic Cloud / ECK), managed PostgreSQL with backups, Kafka with 3 brokers (Strimzi or managed), and Redis with persistence or a managed service.
- **Backups and restore tests.** A PVC is not a backup. Elasticsearch snapshots to object storage, PostgreSQL base backups, and **a restore you have actually practised**. For this project the cheaper recovery is "re-index from the registry" (Ch 17/19), which is a real design benefit worth saying aloud.
- **NetworkPolicy.** Default-deny, then allow only app to Elasticsearch/PostgreSQL/Redis/Kafka. The objects are accepted by any cluster but only **enforced** if the network plugin supports it; kind's default may not. Test that a blocked connection really is blocked.
- **Pod security.** Run as non-root, `readOnlyRootFilesystem` where possible, drop capabilities. Buildpack images already run as a non-root user.
- **Autoscaling.** HPA needs `metrics-server` and CPU requests (we set them). The LLM call dominates latency and is I/O wait, so scale on request concurrency or queue lag rather than CPU. Kafka consumers scale on consumer lag (KEDA is the usual tool).
- **PodDisruptionBudget** once replicas > 1, so node drains don't take everything down.
- **Ingress.** We use `port-forward` for the lab. For real exposure use an Ingress or Gateway API implementation with TLS; check the current status of the controller you pick, since the Ingress controller landscape has been changing.
- **Config changes don't restart pods.** Editing a ConfigMap leaves running pods unchanged. Use a config hash annotation (Kustomize `configMapGenerator` does this) so changes roll out.
- **Resource sizing is a measurement.** Start from the Ch 24 numbers (memory, p95) and adjust; never copy requests blindly.
- **Observability.** The Ch 24 stack can run in-cluster too; point `management.*` OTLP endpoints at the collector Service via the ConfigMap.

---

## 7. Common mistakes

1. Liveness probe that checks Elasticsearch, so a database blip restarts the world.
2. No startup probe, so the slow JVM boot is killed in a loop.
3. Memory limit equal to heap size, so non-heap memory triggers OOM kills (use `MaxRAMPercentage`).
4. Reusing the same image tag with `kind load`; the pod doesn't update.
5. Mounting a PVC without `fsGroup` for Elasticsearch and getting permission errors on the data directory.
6. A Service named `kafka` injecting `KAFKA_PORT`-style env vars (fix: `enableServiceLinks: false`).
7. Committing real Secret values, or baking `data/` into the image.
8. Believing a StatefulSet with one replica is "highly available".

---

## 8. Checkpoint

1. Difference between readiness and liveness: what does Kubernetes do on each failure?
2. Why must liveness not include Elasticsearch, and what happens to readiness if you add it?
3. Why set a memory limit but no CPU limit here?
4. Why did we set `enableServiceLinks: false` on the Kafka pod?
5. After `kubectl delete pod elasticsearch-0`, why is the data still there, and what would *not* survive a deleted PVC?

**Exercise.** Scale `rag-api` to 2 replicas, add a PodDisruptionBudget (`minAvailable: 1`), and run `kubectl drain` on the node in a multi-node kind cluster (add a worker to `kind-config.yaml`). Record whether any request failed during the drain and why.

---

## 9. Interview / portfolio angle

**90-second story.** "I run the whole stack on kind: the Spring Boot app with proper startup, readiness and liveness probes, graceful shutdown and JVM-aware memory settings; Elasticsearch, PostgreSQL, Redis and a single-node KRaft Kafka as StatefulSets with PVCs; configuration through a ConfigMap and Secret; and the Ch 19 re-index as a Kubernetes Job. I tested recovery by killing pods and doing a rolling update under load. I'm explicit that this is a single-node learning setup: production would use operators or managed services with replicas and tested backups."

**README section: "Run on Kubernetes".** The `kind create`, secrets, `kubectl apply -k` commands, the architecture diagram, the recovery test results, and a short "not production, because..." list.

---

## 10. Summary

- Kustomize base plus a `kind` overlay deploys the app and all dependencies reproducibly.
- Startup, readiness and liveness probes have different jobs; liveness never checks dependencies.
- Requests, limits, JVM memory percentage and graceful shutdown prevent OOM kills and failed rollouts.
- StatefulSets with PVCs keep data across pod restarts; they are not backups or high availability.
- The re-index runs as a Job; recovery and rolling updates were tested, not assumed.

**Next chapter (26):** Jenkins builds and tests every change, a golden-set quality gate blocks regressions, and Argo CD deploys the result to this cluster from Git.

---

## 11. Progress note (paste into curriculum.md section 9)

```markdown
### Ch 25 — Kubernetes deployment
- Done: Kustomize base + kind overlay for rag-api, Elasticsearch, PostgreSQL, Redis and single-node KRaft Kafka (StatefulSets with PVCs); ConfigMap and script-created Secret; startup/readiness/liveness probes, graceful shutdown, JVM MaxRAMPercentage, requests/limits; re-index as a Kubernetes Job; recovery and rolling-update tests recorded in docs/kubernetes.md; tag ch25.
- Decided: liveness never depends on external systems and readiness is Spring readinessState only; memory limits with no CPU limit; unique image tag per build; data/ excluded from the image; single-node infra documented as learning-grade, not production.
- Next / open: Ch 26 pipeline builds and pushes the image and Argo CD syncs k8s/overlays/kind; decide Sealed Secrets vs External Secrets for later; test NetworkPolicy enforcement on kind; confirm property names in the ConfigMap match the app.
```
