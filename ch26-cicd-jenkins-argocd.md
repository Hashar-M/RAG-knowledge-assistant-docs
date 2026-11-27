# Chapter 26 — CI/CD with Jenkins and Argo CD

**Phase 4 — Security and operations · Estimated time: 5h (2 sessions) · Gaps: SD**
**Prerequisites:** Ch 5 (Testcontainers Elasticsearch tests), Ch 10 (golden set + eval runner), Ch 23 (attack lab), Ch 24 (latency/cost table), Ch 25 (`k8s/overlays/kind`, kind cluster).
**Builds on:** the Ch 10 evaluation runner, the Ch 25 overlay and kind cluster.
**After this chapter: tag `v0.4`.**

**Versions assumed**

| Item | Assumed |
|---|---|
| Java / Spring Boot | 21 / 4.1.x |
| Jenkins | latest LTS on JDK 21 (`jenkins/jenkins:lts-jdk21`; pin the exact tag you verify) |
| Jenkins plugins | Pipeline, Git, GitHub Branch Source (multibranch), Credentials Binding, JUnit, Timestamper, **SCM Skip** |
| Argo CD | 3.5.x line (a third-party post reported v3.5.5 as latest on 2026-10-12; confirm on the Argo CD releases page and pin that tag) |
| Registry | GitHub Container Registry (`ghcr.io`) |
| Cluster | the kind cluster from Ch 25 |

> The quality gate needs adapters to your own code: `IngestionService`, `EvalRunner`, `EvalResult`, `RagOptions`. Keep your names; keep the design.

---

## 1. Goal

After this chapter you can:

- Run a Jenkins pipeline that builds, unit-tests, integration-tests (Testcontainers), runs a **golden-set quality gate**, builds an image and pushes it.
- Deploy through **GitOps**: Jenkins changes a Git file, Argo CD notices and syncs the cluster. Jenkins never holds cluster credentials.
- Demonstrate the headline feature: a change that **hurts retrieval quality fails the build** and never reaches the cluster.

---

## 2. The simple idea

A factory line. CI (Jenkins) is the inspection line: every part is built, tested and measured. A part that fails measurement is thrown away before it reaches the shelf.

CD with GitOps is a shelf manager who only reads **the written order book** (Git). When the book changes, the manager rearranges the shelf to match. Nobody walks into the shop and moves things by hand.

---

## 3. Concepts, step by step

### 3.1 CI, CD and GitOps

- **CI (continuous integration):** on every change, build and test automatically.
- **CD (continuous delivery/deployment):** deliver the tested artifact to an environment automatically.
- **GitOps:** Git is the source of truth for what runs. An agent **inside** the cluster (Argo CD) pulls from Git and reconciles. Compared with "Jenkins runs `kubectl apply`" (push), pull has two big wins: the CI server needs no cluster credentials, and drift (someone editing the cluster by hand) is detected and healed.

### 3.2 Why a *quality* gate for RAG

Normal tests say "the code works". In RAG, code can work perfectly while quality collapses: someone changes the chunk size, a mapping, or a prompt, every unit test stays green, and hit-rate falls from 0.81 to 0.60. The gate compares hit-rate@5 and MRR on a small fixed golden set against a committed **baseline** and fails on regression.

### 3.3 Design decisions (and the reasons)

| Decision | Reason |
|---|---|
| **Gate measures retrieval only** (hit-rate@5, MRR); no chat LLM call | Cheap, fast, nearly deterministic. Needs only embeddings. |
| **Generation and injection evals run nightly**, not per PR | They call a chat model: slower, costlier, non-deterministic (Ch 23 attack lab) |
| **CI corpus excludes Elasticsearch docs** | `CC BY-NC-ND` content stays local-only (`curriculum.md` section 3.2). CI uses Spring Boot, Spring AI, Kafka, Kubernetes. The gate has a known blind spot for Elasticsearch questions; say so in the README. |
| **Docs fetched at CI time from pinned SHAs**, not stored in Git or in the image | Matches Ch 6 manifest; keeps content out of artifacts |
| **Baseline in Git, changed only by PR** | A lower baseline needs a reviewer's eyes and a written reason; no silent erosion |
| **Tolerance** (for example 0.02) | ANN search and model updates add small noise; too tight means flaky builds |
| **Immutable image tag = git SHA** | You can always map a running pod to the exact commit |
| **GitOps manifest lives in the same repo** (`k8s/overlays/kind`) | Simplest for a solo portfolio. Trade-off: a bot commit triggers CI again (we use SCM Skip). Cleaner at scale: a separate config repo. |

### 3.4 Pipeline shape

PR builds: build, unit tests, integration tests, quality gate. Main builds: the same, plus image build and push, plus the manifest bump that Argo CD deploys.

---

## 4. Diagrams

```mermaid
flowchart LR
  DEV["git push / PR"] --> J["Jenkins multibranch"]
  subgraph CI["Jenkins pipeline"]
    B["Build + unit tests"] --> IT["Integration tests<br/>Testcontainers"]
    IT --> QG{"Quality gate<br/>hit-rate@5, MRR<br/>vs baseline"}
    QG -- pass --> IMG["Build image<br/>tag = git SHA"]
    QG -- regression --> FAIL["Build fails<br/>nothing deployed"]
    IMG --> PUSH["Push to ghcr.io"]
    PUSH --> BUMP["Commit new image tag<br/>to k8s/overlays/kind"]
  end
  J --> CI
  BUMP --> GIT[("Git main")]
  GIT -- "Argo CD pulls" --> ARGO["Argo CD<br/>in cluster"]
  ARGO -- "sync, self-heal" --> K8S["kind cluster<br/>namespace rag"]
```

```mermaid
sequenceDiagram
  participant D as Developer
  participant J as Jenkins
  participant R as ghcr.io
  participant G as Git (main)
  participant A as Argo CD
  participant K as Cluster
  D->>G: merge PR
  G->>J: build main
  J->>J: tests + quality gate
  J->>R: push image :sha
  J->>G: commit newTag=sha [skip ci]
  A->>G: poll / webhook
  A->>K: apply overlay, rolling update
  A-->>D: Synced + Healthy
```

---

## 5. Hands-on

### Session A — Jenkins, tests and the quality gate

#### Step 1 — Jenkins with Docker access (lab setup)

Testcontainers and buildpack image builds need a Docker daemon. For the lab, run Jenkins in a container that talks to the host's Docker.

`ci/jenkins/Dockerfile`

```dockerfile
FROM jenkins/jenkins:lts-jdk21
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends docker.io git \
 && rm -rf /var/lib/apt/lists/*
```

```bash
docker build -t jenkins-rag ci/jenkins
docker run -d --name jenkins --user root \
  -p 8081:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  --add-host=host.docker.internal:host-gateway \
  -e TESTCONTAINERS_HOST_OVERRIDE=host.docker.internal \
  jenkins-rag
docker logs jenkins 2>&1 | grep -A2 "initialAdminPassword"   # first-run password
```

Open `http://localhost:8081`, install the suggested plugins plus **SCM Skip** and **GitHub Branch Source**.

> **Security warning.** Mounting `docker.sock` and running as root gives Jenkins root-equivalent control of your machine. Acceptable for a local lab, never for a shared server. Production uses dedicated, ephemeral build agents.

`TESTCONTAINERS_HOST_OVERRIDE` fixes the classic problem where Testcontainers, running inside the Jenkins container, cannot reach the ports of containers it started on the host.

Add credentials (Manage Jenkins, Credentials): `ghcr-creds` (username and a GitHub token with `write:packages`), `github-pat` (token that can push to your repo), `llm-api-key` (secret text).

#### Step 2 — Separate the gate from ordinary integration tests

`pom.xml`: failsafe excludes the gate by default; a profile runs only the gate.

```xml
<build>
  <plugins>
    <plugin>
      <artifactId>maven-failsafe-plugin</artifactId>
      <configuration>
        <excludedGroups>quality-gate</excludedGroups>
      </configuration>
    </plugin>
  </plugins>
</build>

<profiles>
  <profile>
    <id>quality-gate</id>
    <build>
      <plugins>
        <plugin>
          <artifactId>maven-surefire-plugin</artifactId>
          <configuration><skipTests>true</skipTests></configuration>
        </plugin>
        <plugin>
          <artifactId>maven-failsafe-plugin</artifactId>
          <configuration>
            <groups>quality-gate</groups>
            <excludedGroups combine.self="override"></excludedGroups>
          </configuration>
        </plugin>
      </plugins>
    </build>
  </profile>
</profiles>
```

(Spring Boot's parent already wires the failsafe `integration-test` and `verify` goals. If your build differs, keep the principle: a tag plus a profile.)

#### Step 3 — CI corpus and golden subset

```
data/ci-files.txt          # ~25 paths: spring-boot, spring-ai, kafka, kubernetes ONLY (no elasticsearch)
eval/golden-ci.yaml        # 25-30 questions whose expected docs are inside ci-files.txt
eval/baseline.properties   # the numbers to defend
```

`eval/baseline.properties`

```properties
# Changing this file lowers the bar. Do it only in a PR that explains why.
hitRateAt5=0.00
mrr=0.00
tolerance=0.02
```

Fill in the real numbers by running the gate once on your current code and copying its output. Do not invent them.

#### Step 4 — The quality gate test

Copy the Testcontainers Elasticsearch container block from your Ch 5 tests. The rest:

```java
@Tag("quality-gate")
@SpringBootTest
class RetrievalQualityGateIT {

    // + the same @Container / @ServiceConnection Elasticsearch block as your Ch 5 tests

    @Autowired IngestionService ingestion;   // Ch 8 (adapter: ingest the files listed in a text file)
    @Autowired EvalRunner eval;              // Ch 10 (adapter: returns hit-rate@k and MRR)

    @Test
    void retrievalQualityDoesNotRegress() throws Exception {
        ingestion.ingestFiles(Path.of("data/ci-files.txt"));

        EvalResult now = eval.run(Path.of("eval/golden-ci.yaml"), RagOptions.production());

        Properties base = new Properties();
        try (var in = Files.newInputStream(Path.of("eval/baseline.properties"))) { base.load(in); }
        double baseHit = Double.parseDouble(base.getProperty("hitRateAt5"));
        double baseMrr = Double.parseDouble(base.getProperty("mrr"));
        double tol     = Double.parseDouble(base.getProperty("tolerance"));

        Files.createDirectories(Path.of("target/eval"));
        Files.writeString(Path.of("target/eval/report.md"), """
            | Metric | Baseline | Now |
            |---|---|---|
            | hit-rate@5 | %.3f | %.3f |
            | MRR | %.3f | %.3f |
            """.formatted(baseHit, now.hitRateAt(5), baseMrr, now.mrr()));

        assertThat(now.hitRateAt(5)).as("hit-rate@5 regressed").isGreaterThanOrEqualTo(baseHit - tol);
        assertThat(now.mrr()).as("MRR regressed").isGreaterThanOrEqualTo(baseMrr - tol);
    }
}
```

Run it locally first:

```bash
SPRING_AI_OPENAI_API_KEY=... ./mvnw -B -ntp verify -Pquality-gate
cat target/eval/report.md
```

Cost per run is the embedding cost of the CI corpus (a few dozen files) plus the golden questions. Estimate it with the Ch 8 and Ch 24 tooling and write it in the README.

**Improvement to keep CI cheap:** cache embeddings keyed by chunk text hash (Ch 8's deterministic chunk ids make this natural), so an unchanged corpus makes zero embedding calls for chunks, like your Ch 17 test.

#### Step 5 — Jenkinsfile

```groovy
pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 45, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    IMAGE = 'ghcr.io/<your-github-user>/rag-assistant'
  }

  stages {
    stage('Skip bot commits') {
      steps { scmSkip(deleteBuild: true, skipPattern: '.*\\[skip ci\\].*') }
    }

    stage('Prepare') {
      steps {
        script { env.SHORT_SHA = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim() }
      }
    }

    stage('Build, unit and integration tests') {
      steps { sh './mvnw -B -ntp clean verify' }
      post {
        always {
          junit allowEmptyResults: true,
                testResults: 'target/surefire-reports/*.xml,target/failsafe-reports/*.xml'
        }
      }
    }

    stage('Fetch CI docs') {
      when { anyOf { changeRequest(); branch 'main' } }
      steps { sh './scripts/fetch-docs.sh --list data/ci-files.txt' }   // adapt flags to your Ch 6 script
    }

    stage('Retrieval quality gate') {
      when { anyOf { changeRequest(); branch 'main' } }
      steps {
        withCredentials([string(credentialsId: 'llm-api-key', variable: 'LLM_KEY')]) {
          sh 'SPRING_AI_OPENAI_API_KEY="$LLM_KEY" ./mvnw -B -ntp verify -Pquality-gate'
        }
      }
      post { always { archiveArtifacts artifacts: 'target/eval/report.md', allowEmptyArchive: true } }
    }

    stage('Build image') {
      when { branch 'main' }
      steps {
        sh "./mvnw -B -ntp spring-boot:build-image -DskipTests -Dspring-boot.build-image.imageName=${IMAGE}:${SHORT_SHA}"
      }
    }

    stage('Push image') {
      when { branch 'main' }
      steps {
        withCredentials([usernamePassword(credentialsId: 'ghcr-creds', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
          sh 'echo "$GH_TOKEN" | docker login ghcr.io -u "$GH_USER" --password-stdin'
          sh "docker push ${IMAGE}:${SHORT_SHA}"
        }
      }
    }

    stage('Bump GitOps manifest') {
      when { branch 'main' }
      steps {
        withCredentials([gitUsernamePassword(credentialsId: 'github-pat')]) {
          sh '''
            set -e
            ./scripts/bump-image.sh "$IMAGE" "$SHORT_SHA"
            git config user.email "ci@example.invalid"
            git config user.name  "jenkins-ci"
            git add k8s/overlays/kind/kustomization.yaml
            git commit -m "ci: deploy $SHORT_SHA [skip ci]"
            git push origin HEAD:main
          '''
        }
      }
    }
  }

  post {
    failure { echo 'Build failed. If the quality gate failed, read target/eval/report.md.' }
  }
}
```

Notes: secrets use single-quoted `sh` so Groovy never interpolates them into logs; `${IMAGE}` and `${SHORT_SHA}` are not secret, so double quotes are fine. In a multibranch job, `when { branch 'main' }` and `changeRequest()` select behaviour per branch or PR. Optional saving: add `changeset "src/main/**"` style conditions so docs-only PRs skip the gate.

`scripts/bump-image.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
IMAGE="$1"; TAG="$2"
F="k8s/overlays/kind/kustomization.yaml"
sed -i -E "s|^([[:space:]]*newName:).*|\1 ${IMAGE}|; s|^([[:space:]]*newTag:).*|\1 ${TAG}|" "$F"
grep -nE "newName|newTag" "$F"
```

Create a **Multibranch Pipeline** job in Jenkins pointing at your repo (GitHub Branch Source). For the lab, use periodic scan (every few minutes) because GitHub webhooks need a public URL. Production uses webhooks.

Make the GHCR package **public** (your repo is public after v0.1) so the kind cluster can pull it without an image-pull secret. Confirm again that the image contains no `data/` content and no secrets.

### Session B — Argo CD and the end-to-end demo

#### Step 6 — Install Argo CD (pinned)

```bash
ARGO_VERSION=v3.5.5      # confirm the latest 3.5.x on the Argo CD releases page
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/${ARGO_VERSION}/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n argocd port-forward svc/argocd-server 8443:443
```

Open `https://localhost:8443` (self-signed certificate), log in as `admin`. `--server-side` is needed because some Argo CD CRDs are too large for client-side apply. Pinning a version instead of the moving `stable` tag makes your setup reproducible.

#### Step 7 — The Application

`argocd/application.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: rag-assistant
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<your-github-user>/rag-assistant.git
    targetRevision: main
    path: k8s/overlays/kind
  destination:
    server: https://kubernetes.default.svc
    namespace: rag
  syncPolicy:
    automated:
      prune: true        # delete resources removed from Git
      selfHeal: true     # revert manual changes in the cluster
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -f argocd/application.yaml
kubectl -n argocd get application rag-assistant
```

Create `rag-secrets` first (`scripts/k8s-secrets.sh` from Ch 25). Secrets are deliberately **not** in Git, so Argo CD doesn't manage them. Until they exist, the pods show `CreateContainerConfigError`; that is the expected, visible failure.

#### Step 8 — The end-to-end demo (this is your portfolio video)

**Run 1: a good change reaches the cluster.**

1. Make a small harmless change on a branch, open a PR. Jenkins runs build, tests, quality gate; all green.
2. Merge. Jenkins builds `ghcr.io/<you>/rag-assistant:<sha>`, pushes it, commits the new `newTag` with `[skip ci]`.
3. Argo CD shows `OutOfSync`, then `Synced` and `Healthy`.
4. Verify the running pod matches the commit:

```bash
kubectl -n rag get deploy rag-api -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
git rev-parse --short=7 origin/main~1     # the code commit, one before the bot commit
```

**Run 2: a quality regression is stopped.**

1. On a branch, break retrieval on purpose, for example set `maxTokens` in the chunker to something tiny (or remove the heading breadcrumb from embedded text).
2. Open a PR. Unit tests may still pass. The **quality gate fails**, with `target/eval/report.md` showing hit-rate@5 below baseline minus tolerance.
3. Nothing is built, pushed or deployed. Screenshot the red stage and the report: this is your best interview artifact.

**Run 3: rollback.** The GitOps way is `git revert` of the bump commit (or of the bad change); Argo CD then syncs the old image. Note that `argocd app rollback` does not work while auto-sync is enabled; it requires disabling auto-sync first. Prefer revert.

**Run 4: drift.** `kubectl -n rag scale deploy/rag-api --replicas=3`. Within moments `selfHeal` returns it to the Git value. Show this in the demo.

#### Step 9 — Nightly job (Ch 23 and Ch 24 integration)

Add a second Jenkins job (cron `H 2 * * *`) running the attack lab and the latency/cost table:

```bash
./mvnw -B -ntp verify -Dgroups=attack-lab    # adapt to your tag/profile
```

Archive `target/attack-report.md` and `docs/latency-cost.md`. Alert on a rise in attack success rate or p95 latency, using the previous night's report as the reference. Because these call a chat model and are non-deterministic, they inform you rather than block PRs.

---

## 6. Production notes

- **Flaky gates destroy trust.** If the gate fails randomly people stop believing it. Keep the golden subset small and stable, use a tolerance, pin the embedding model, and investigate any flake instead of re-running.
- **Gate blind spots.** The CI corpus excludes Elasticsearch docs and uses only retrieval metrics. It will not catch a bad prompt, a refusal-threshold change, or an injection hole. That is what the nightly job is for.
- **Updating the baseline is a decision.** When quality legitimately changes (new embedding model), update `baseline.properties` in the same PR, explain it, and record the old and new numbers in the README scoreboard.
- **Supply chain.** Add dependency scanning (OWASP Dependency-Check) and image scanning (Trivy or Grype) as a stage; sign images (cosign) later. Pin plugin and base image versions.
- **Secrets.** Jenkins credentials store, never in the Jenkinsfile; masked in logs; scoped tokens (a GHCR token that can only write packages). For cluster secrets use Sealed Secrets or External Secrets Operator so they can live in Git encrypted.
- **Agents.** The docker-socket Jenkins is a lab shortcut. Production uses ephemeral agents (Kubernetes pods) with no standing privileges.
- **Webhooks vs polling.** Polling wastes builds and adds latency; use webhooks behind a proper endpoint.
- **Bot-commit loops.** `[skip ci]` plus SCM Skip prevents the manifest bump from rebuilding forever. Separate config repos remove the problem entirely and give cleaner audit trails.
- **Environments.** One overlay is enough for a portfolio. Real setups add `staging` and `prod` overlays with promotion by PR; Argo CD ApplicationSets can generate them.
- **Progressive delivery.** Argo Rollouts (canary, blue/green with analysis) is the next step if you ever need automated rollback on metrics.
- **Argo CD hygiene.** Keep Argo CD upgraded (a quarterly release cycle), restrict who can sync, and avoid exposing its UI publicly.

---

## 7. Common mistakes

1. Gate that calls the chat LLM on every PR (slow, costly, flaky).
2. Putting Elasticsearch docs into CI artifacts or the image (licence).
3. Tag `latest` or a moving tag, so the cluster can't tell what is running.
4. Jenkins running `kubectl apply` with cluster-admin credentials (push CD), instead of GitOps.
5. No `[skip ci]` guard, so the bot commit triggers an endless loop.
6. Lowering the baseline silently to make a red build green.
7. Echoing secrets in `sh` with Groovy interpolation (double-quoted strings).
8. Declaring `selfHeal` and then debugging by `kubectl edit` and wondering why it reverts.

---

## 8. Checkpoint

1. Why is GitOps "pull" safer than Jenkins pushing to the cluster?
2. Why does the quality gate measure retrieval only, and where do generation and injection checks run?
3. What does the tolerance protect against, and what does too large a tolerance cost you?
4. Why tag images with the git SHA, and how do you prove a running pod matches a commit?
5. What happens to a manual `kubectl scale` when `selfHeal: true`, and why does `argocd app rollback` not fit with auto-sync?

**Exercise.** Add a stage that fails the build if the image has `HIGH` or `CRITICAL` vulnerabilities (Trivy or Grype), run it, and document one finding and your decision (fix, upgrade, or accepted risk with a reason).

---

## 9. Interview / portfolio angle

**90-second story.** "Every PR builds, runs unit and Testcontainers integration tests, and then a quality gate that re-indexes a small CI corpus and compares hit-rate@5 and MRR to a committed baseline. If retrieval gets worse the build fails and nothing ships. On main, Jenkins builds an image tagged with the git SHA, pushes it, and commits the new tag to the Kustomize overlay. Argo CD pulls from Git and reconciles the cluster, with self-heal to catch drift, so Jenkins never has cluster credentials. Generation and prompt-injection evals run nightly because they're costly and non-deterministic."

**README section: "Delivery pipeline".** The pipeline diagram, a screenshot of a failed quality gate with its report, the Argo CD synced screenshot, the baseline-update rule, and the known gate blind spots.

**Tag `v0.4`:** "Permission-aware, injection-tested, observable, deployed with CI/CD and an evaluation quality gate."

---

## 10. Summary

- Jenkins builds, tests, gates on retrieval quality, builds an image tagged with the git SHA, and pushes it.
- The gate compares hit-rate@5 and MRR with a baseline stored in Git, with a tolerance.
- Argo CD pulls the desired state from Git and syncs with prune and self-heal; Jenkins never touches the cluster.
- Expensive or non-deterministic evaluations (generation, injection, latency/cost) run nightly.
- Licence rules shape the pipeline: Elasticsearch docs stay out of CI artifacts and images.

**Next chapter (27):** Phase 5 starts. We expose the assistant as an MCP server with `search_docs` and `ask_docs` tools, carrying the permission context you built in Ch 22.

---

## 11. Progress note (paste into curriculum.md section 9)

```markdown
### Ch 26 — CI/CD with Jenkins and Argo CD
- Done: Jenkins multibranch pipeline (build, unit + Testcontainers integration tests, retrieval quality gate vs eval/baseline.properties, buildpack image tagged by git SHA, push to ghcr.io, bot commit bumping the Kustomize tag with [skip ci]); Argo CD pinned and syncing k8s/overlays/kind with prune and self-heal; demo of a green deploy, a red gate, a git-revert rollback and drift healing; tag ch26 and v0.4.
- Decided: gate measures retrieval only (hit-rate@5, MRR, tolerance 0.02) on a CI corpus without Elasticsearch docs; generation, attack-lab and latency/cost run nightly; baseline changes only by PR; GitOps manifest in the same repo for now.
- Next / open: Ch 27 MCP server with permission context; consider a separate config repo and Sealed Secrets; add image and dependency scanning; replace polling with webhooks; confirm the Argo CD patch version on the releases page.
```
