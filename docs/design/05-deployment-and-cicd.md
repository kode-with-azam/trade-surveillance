# Trade Surveillance — Deployment and CI/CD Design

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [Security Design](04-security-design.md) · Next: [Observability, Performance and Tests](06-observability-performance-tests.md)

## 1. Environments

The same images and the same Helm chart run in three places; only the infrastructure around them changes.

| Environment | How it runs | Used for |
| --- | --- | --- |
| Laptop | Infrastructure in Docker Compose; services started with `mvn spring-boot:run`; UI with `npm run dev` | Day-to-day development |
| Compose full profile | Every application in a container, started with one `docker compose` command | Demo of the whole system |
| kind | A one-node Kubernetes cluster in Docker, namespace `trade`, deployed with Helm | Practising Kubernetes for free |
| GKE Autopilot | Project `trade-surv-20722`, region `northamerica-northeast2`, images in Artifact Registry | Cloud demo; torn down after use to avoid cost |

**Address map**

The rule behind the table: `localhost` means the machine the program runs on. A program on the laptop reaches published ports at `localhost`; a program inside a container uses the other container's name.

| Component | Laptop port | Compose name | Kubernetes name |
| --- | --- | --- | --- |
| gateway | 8080 | gateway:8080 | gateway:8080 |
| alert-case-service | 8081 | alert-case-service:8081 | alert-case-service:8081 |
| ingestion-service | 8082 | ingestion-service:8082 | ingestion-service:8082 |
| detection-service | 8083 | detection-service:8083 | detection-service:8083 |
| trade-ui | 5173 | trade-ui:8080 | trade-ui:8080 |
| Keycloak | 8180 | keycloak:8080 | keycloak:8080 |
| PostgreSQL | 5432 | postgres:5432 | postgres:5432 |
| MongoDB | 27017 | mongo:27017 | mongo:27017 |
| Redis | 6379 | redis:6379 | redis:6379 |
| Kafka | 9092 | kafka:19092 | kafka:9092 |
| Prometheus / Grafana | 9090 / 3000 | prometheus:9090 / grafana:3000 | not deployed |

```mermaid
flowchart TB
    subgraph dev["Laptop (development)"]
        d1["Compose: Kafka, PostgreSQL, MongoDB,<br/>Redis, Keycloak, Prometheus, Grafana"]
        d2["mvn spring-boot:run x4<br/>npm run dev"]
        d2 --> d1
    end
    subgraph demo["Compose full profile"]
        c1["All five applications<br/>as containers + infrastructure"]
    end
    subgraph kind["kind cluster, namespace trade"]
        k1["Helm chart: 5 applications"]
        k2["deploy/infra: 5 infrastructure pods"]
        k1 --> k2
    end
    subgraph gke["GKE Autopilot, torn down after use"]
        g1["Same Helm chart<br/>images from Artifact Registry"]
        g2["External Secrets<br/>from Secret Manager"]
        g1 --> g2
    end
    img["Same container images"] --> demo
    img --> kind
    img --> gke
```

## 2. Container images

Each Java service and the UI has its own Dockerfile and is built from the repository root, for example `docker build -f services/alert-case-service/Dockerfile -t trade/alert-case-service:dev .`. Building from the root lets the Dockerfile copy the shared libraries and the root POM.

| Property | Design | Reason |
| --- | --- | --- |
| Build | Multi-stage: build stage compiles, runner stage holds only the jar | Smaller image, no build tools at runtime |
| User | `USER 10001`, a numeric non-root user | Kubernetes `runAsNonRoot` cannot verify a named user |
| Memory | `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` | Heap is sized from the container limit, leaving room for non-heap memory |
| Start | `ENTRYPOINT ["java", "-jar", "app.jar"]` | One process, signals reach the JVM |
| Shutdown | `server.shutdown: graceful`, 20-second phase timeout | In-flight requests finish during rolling updates |
| Health | Liveness and readiness probe groups enabled | Kubernetes can tell "alive" from "ready for traffic" |
| Tag | `dev` locally; the CD workflow sets the registry path and tag for GKE | A `latest` tag would make Kubernetes try to pull local images |
| OS patches | The runner stage upgrades `libc6`, `libc-bin`, `libc-gconv-modules-extra` and `locales` | The base image is pinned, so a fixable glibc CVE would otherwise fail the Trivy scan |

The reference Dockerfile (`services/alert-case-service/Dockerfile`):

```dockerfile
# ---------- Stage 1: build ----------
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /build
COPY . .
RUN mvn -B -q -pl services/alert-case-service -am -DskipTests package

# ---------- Stage 2: run ----------
FROM eclipse-temurin:21-jre AS runner
WORKDIR /app
RUN groupadd -g 10001 appgroup && useradd -u 10001 -g appgroup -s /bin/false appuser
RUN apt-get update \
 && apt-get install -y --no-install-recommends --only-upgrade libc6 libc-bin libc-gconv-modules-extra locales \
 && rm -rf /var/lib/apt/lists/*
COPY --from=builder --chown=appuser:appgroup /build/services/alert-case-service/target/*.jar app.jar
USER 10001
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

The `apt-get` step runs as root, before `USER 10001`, and sits above the jar copy so Docker caches it and only the jar layer rebuilds on code changes. The CI scan job builds one service image and runs Trivy on it for CRITICAL and HIGH vulnerabilities that have a fix. The same upgrade line belongs in every service Dockerfile.

## 3. Kubernetes and Helm design

Everything lives in the namespace `trade`. One Helm chart deploys all applications, and plain manifests deploy the infrastructure.

| Part | Design |
| --- | --- |
| Chart | `deploy/helm/trade-platform`, chart version 0.1.0, app version 1.0.0 |
| Template | One `templates/apps.yaml` that loops over `services` in `values.yaml` and produces a Deployment and a Service for each of the five applications (gateway, alert-case-service, ingestion-service, detection-service, trade-ui) |
| Values | `image.registry` and `image.tag`, plus a list of services with port, replicas and environment variables, using Kubernetes service names |
| Resources | Memory request equals memory limit, so the scheduler reserves what the pod may use and the JVM's 75% rule sizes the heap from that limit |
| Probes | Liveness, readiness and startup probes against the actuator health groups |
| Secrets | `SPRING_DATASOURCE_PASSWORD` comes from a Secret through `secretKeyRef`, never from values |
| Infrastructure | `deploy/infra/` holds PostgreSQL, MongoDB, Redis, Kafka and Keycloak manifests: one replica each, data on `emptyDir` (lost when the pod restarts), which is acceptable for a demo |
| Keycloak realm | Mounted from the ConfigMap `keycloak-realm`, created from `realm-export.json` |
| Kafka | `enableServiceLinks: false` so Kubernetes does not inject variables such as `KAFKA_PORT` that Kafka misreads; it advertises its in-cluster name `kafka:9092` |

**Deploy command** (installs the first time and upgrades every time after):

```bash
helm upgrade --install trade deploy/helm/trade-platform -n trade
```

A full install runs ten pods, five of infrastructure and five of applications. Port forwards expose the UI (5173), gateway (8080) and Keycloak (8180) on the same ports as Compose, so browser addresses and the token issuer stay identical.

```mermaid
flowchart LR
    subgraph ns["namespace trade"]
        direction LR
        ui["trade-ui"] --> gw["gateway"]
        gw --> acs["alert-case-service"]
        gw --> ing["ingestion-service"]
        det["detection-service"]
        subgraph infra["deploy/infra (1 replica, emptyDir)"]
            kafka["kafka"]
            pg["postgres"]
            mongo["mongo"]
            redis["redis"]
            kc["keycloak"]
        end
        ing --> kafka
        kafka --> det
        det --> kafka
        kafka --> acs
        acs --> pg
        acs --> mongo
        acs --> redis
        gw --> redis
    end
    helm["Helm chart<br/>5 Deployments + 5 Services"] -.-> ns
```

**CI checks.** The `helm` job runs `helm lint` and validates the rendered manifests and `deploy/infra/` against Kubernetes schemas with kubeconform in strict mode.

## 4. GCP infrastructure

The cloud demo runs in one GCP project and is torn down after each use, because a running GKE cluster is the only meaningful cost.

| Resource | Design |
| --- | --- |
| Project and region | `trade-surv-20722`, `northamerica-northeast2` |
| Cluster | GKE Autopilot, so Google manages the nodes |
| Image registry | Artifact Registry Docker repository `trade` |
| Secrets | Secret Manager secret `trade-postgres-password` |
| Secret delivery | External Secrets Operator in the cluster, using Workload Identity to read Secret Manager |
| CI/CD identity | Workload Identity Federation: GitHub Actions proves who it is with a short-lived token and impersonates a Google service account. No JSON key is stored in GitHub |
| Budget | A billing budget alert set at account creation |

**Current state.** The cluster and the Artifact Registry repository are deleted: `gcloud container clusters list` and the artifact listing both return nothing. The CD workflow therefore fails at the image push with `Repository "trade" not found`. That is expected until the registry and cluster are created again.

**Recreate order:** enable the APIs, create the Artifact Registry repository, create the Autopilot cluster, install External Secrets, create the secret and bindings, then run the CD workflow by hand.

## 5. CI pipeline design

The workflow in `.github/workflows/ci.yml` runs four parallel jobs on every push to `main` and every pull request, including Dependabot's. Any failing job makes the run red.

| Setting | Value |
| --- | --- |
| Triggers | `push` to `main`, and `pull_request` |
| Concurrency | Group `ci-${{ github.ref }}` with `cancel-in-progress: true`, so a newer push cancels the older run |
| Permissions | `contents: read` |

| Job | Steps | What it proves |
| --- | --- | --- |
| build | Checkout, Temurin JDK 21 with Maven cache, `mvn -B verify` | Everything compiles; unit and Testcontainers integration tests pass; the JaCoCo 70% line-coverage gate holds |
| ui | Node 22 with npm cache keyed on `package-lock.json`, `npm ci`, `npm run lint`, `npm test -- --run`, `npm run build` | The UI is typed, linted, tested and builds from exact locked versions |
| helm | `helm lint`, then kubeconform in strict mode on the rendered chart and on `deploy/infra/` | The Kubernetes YAML is valid against the schemas |
| scan | gitleaks on full history, a service image build, Trivy, `npm audit` | No leaked secrets, no fixable HIGH or CRITICAL image vulnerabilities, no high npm advisories |

**Rules of the pipeline**

- Gates are strict by design: a coverage drop or a scanner finding fails the run instead of warning.
- Dependabot PRs fail if `main` is already red, because they run the same checks; fix `main` first, then rebase them.
- Planned improvements: pin the kubeconform version instead of `latest`, and set `timeout-minutes` on each job so a hung Testcontainers run cannot consume an hour.

## 6. CD pipeline design

Deployment is deliberate. `cd.yml` runs only when someone starts it by hand (`workflow_dispatch`), because a running GKE cluster costs money and a push to `main` should not create one.

| Stage | What happens |
| --- | --- |
| Authenticate | GitHub Actions requests an OIDC token and Workload Identity Federation exchanges it for short-lived Google credentials by impersonating a service account. No JSON key is stored |
| Build and push | Each service image is built from the repository root and pushed to Artifact Registry in `northamerica-northeast2` |
| Connect | Credentials for the GKE cluster are fetched |
| Deploy | `helm upgrade --install trade deploy/helm/trade-platform` with the registry path and image tag set from the workflow |
| Roll out | Kubernetes replaces pods one by one; readiness probes decide when a new pod receives traffic, and graceful shutdown lets in-flight requests finish |

**Expected failure after teardown.** With the registry and cluster deleted, the run stops at the image push with `Repository "trade" not found`. Nothing needs fixing; recreate the registry and cluster first.

**Cost control**

- Create the cluster, run the demo, practise a rollout and rollback, then delete the cluster and registry.
- Keep a billing budget alert on the project.
- Secret Manager usage at this size stays inside the free tier.

```mermaid
flowchart LR
    subgraph ci["CI: every push to main and every pull request (4 parallel jobs)"]
        direction TB
        b["build<br/>mvn verify, tests, 70% coverage"]
        u["ui<br/>lint, test, build"]
        h["helm<br/>lint, kubeconform"]
        s["scan<br/>gitleaks, Trivy, npm audit"]
    end
    ci -->|"all green"| merge["merge"]
    subgraph cd["CD: manual workflow_dispatch"]
        direction TB
        a1["1. authenticate<br/>Workload Identity Federation"]
        a2["2. build and push<br/>Artifact Registry"]
        a3["3. connect<br/>GKE credentials"]
        a4["4. deploy<br/>helm upgrade --install"]
        a1 --> a2 --> a3 --> a4
    end
    merge -.->|"someone starts it"| cd
```

A green CI run gates the merge. Deployment is a separate, manual workflow that authenticates without keys, pushes images and rolls out the Helm chart.

## 7. Release and rollback

A release is a Git tag plus a GitHub release; a rollback is a return to the previous Helm revision.

**Release**

1. Delete dead code and commented-out blocks, check README links, and make sure CI is green on `main`.
2. Tag and push: `git tag v1.0.0` then `git push --tags`.
3. Publish the release with the GitHub CLI: `gh release create v1.0.0 --title "Trade Surveillance Platform 1.0" --notes "<summary and demo video link>"`.
4. To deploy, start the CD workflow by hand with the new image tag.

**Rolling update.** Kubernetes replaces pods one at a time. A new pod receives traffic only after its readiness probe passes, and an old pod finishes in-flight requests during its 20-second graceful shutdown.

**Rollback**

| Situation | Command (standard Helm and kubectl) |
| --- | --- |
| See the revisions | `helm history trade -n trade` |
| Go back one revision | `helm rollback trade <revision> -n trade` |
| One Deployment only | `kubectl rollout undo deploy/<name> -n trade` |
| Watch it finish | `kubectl rollout status deploy/<name> -n trade` |

**Data and schema.** Flyway migrations are never edited after they run; a fix is a new migration (for example `V3`). Because the cluster's infrastructure uses temporary disk, a rollback does not restore data, and the demo does not rely on it.
