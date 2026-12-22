# Trade Surveillance Platform

A real-time market-abuse detection system. A stream of order events flows through Kafka; Kafka Streams rules flag **spoofing** and **excessive cancel-to-fill ratios** per trader within seconds; analysts see each alert appear live, inspect its evidence, and work it through a case workflow with a full audit trail.

Built with Java 21, Spring Boot 4, Kafka Streams, PostgreSQL, MongoDB, Redis, Keycloak and React, and deployed with Helm to Kubernetes (kind locally, GKE in the cloud) through a keyless CI/CD pipeline.

![Alerts](docs/images/img_1.png)

## Architecture

```mermaid
flowchart LR
    UI[trade-ui<br/>React] -->|HTTPS + JWT| GW[gateway :8080]
    GW --> ING[ingestion-service :8082]
    GW --> AC[alert-case-service :8081]
    ING -->|orders.events<br/>key = traderId, 6 partitions| KF[(Kafka)]
    KF --> DET[detection-service :8083<br/>Kafka Streams]
    DET -->|alerts.raw| KF
    KF --> AC
    AC --> PG[(PostgreSQL<br/>alerts, cases, audit)]
    AC --> MG[(MongoDB<br/>evidence)]
    AC --> RD[(Redis<br/>de-duplication)]
    GW --> RD
    AC -. "live alerts (SSE)" .-> UI
    KC[Keycloak] -. "login, roles" .-> UI
```

From an order to a live alert:

```mermaid
sequenceDiagram
    participant S as Simulator / order API
    participant K as Kafka
    participant D as detection-service
    participant A as alert-case-service
    participant U as Analyst UI
    S->>K: orders.events (key = traderId)
    K->>D: stream of orders
    D->>K: alerts.raw (SPOOFING or CANCEL_RATIO)
    K->>A: alert (at-least-once)
    A->>A: de-duplicate (Redis), save (PostgreSQL), evidence (MongoDB)
    A-->>U: live alert over SSE, sent after the commit
```

## Services

| Service | Port | Responsibility |
| --- | --- | --- |
| gateway | 8080 | the only public entry point: routing, CORS, JWT validation, per-user rate limiting (Redis token bucket) |
| ingestion-service | 8082 | order API with validation, and a simulator that can replay normal flow, a spoofing pattern or a cancel storm |
| detection-service | 8083 | Kafka Streams topology running the detection rules, with state stores backed up to changelog topics |
| alert-case-service | 8081 | consumes alerts, stores them, serves alerts and cases, streams new alerts to the UI |
| trade-ui | 5173 | React app for analysts and supervisors |

Shared libraries: `trade-common` (event classes, JSON serdes) and `trade-security` (JWT validation and role mapping used by every service).

## Detection rules

| Rule | Grouped by | Window | Fires when | Severity |
| --- | --- | --- | --- | --- |
| **SPOOFING** | trader and symbol | 10 s | large orders (1,000+ shares) are placed on one side, 90 % or more of that quantity is cancelled, and a trade fills on the opposite side | High (80) |
| **CANCEL_RATIO** | trader | 1 min | at least 20 cancels, and cancels outnumber fills 10 to 1 or more | Medium (60) |

Every order is keyed by `traderId`, so one trader's events stay in one partition and per-trader windows are correct without coordination between instances. Spoofing regroups by trader and symbol, which costs one repartition topic ([ADR 0002](docs/adr/0002-kafka-streams-and-partitioning.md)).

![Evidence for a spoofing alert](docs/images/img_2.png)

## Case workflow

Analysts open a case from an alert and move it from **Open** to **In review** to **Escalated**; only a supervisor can close it or assign it to someone else. Every change writes an insert-only audit row in the same transaction, and stale updates are rejected with `409` through optimistic locking.

![Case board](docs/images/img_4.png)

![Case detail with the audit trail](docs/images/img_6.png)

## Engineering decisions

| Concern | Decision | Why |
| --- | --- | --- |
| Duplicates from at-least-once delivery | unique `alert_key` in PostgreSQL; evidence upserted by alert id in MongoDB; Redis "seen" key only as a shortcut, written after commit | replaying the whole topic is safe; proven by resetting the consumer group ([ADR 0003](docs/adr/0003-postgres-mongo-redis.md)) |
| Poison messages | retries, then `alerts.raw.DLT` | one bad message never blocks the partition (`DeadLetterIT`) |
| Security | gateway validates the JWT, and every service validates it again and enforces roles itself | a gateway misconfiguration cannot open the services ([ADR 0004](docs/adr/0004-gateway-and-jwt.md)) |
| Login | Keycloak, authorization code with PKCE, 5-minute tokens | the UI never sees a password |
| Errors | RFC 7807 problem details, no stack traces | consistent, safe error bodies |
| Live updates | Server-Sent Events sent only after the database commit | the UI never shows an alert that was rolled back |
| Abuse | per-user token bucket (20 requests/s, burst 40), page size capped at 100 | an analyst cannot overload the system by accident |

Security controls, the endpoint access matrix and known limits are documented in [SECURITY.md](docs/SECURITY.md).

![Role-based access](docs/images/img_7.png)

## Deployment and CI/CD

- **One Helm chart** deploys every application to kind locally and to GKE; only the image registry and tag change ([ADR 0006](docs/adr/0006-deployment.md)).
- **No long-lived credentials anywhere.** Secrets live in GCP Secret Manager and reach pods through the External Secrets Operator with Workload Identity. GitHub Actions authenticates to GCP with Workload Identity Federation, restricted to this repository.
- **CI** on every push: Maven build with unit and Testcontainers integration tests; UI lint, tests and build; `helm lint` and validation of the rendered manifests against Kubernetes schemas; gitleaks on the full history; a Trivy image scan; `npm audit`.
- **CD**: builds and pushes the images, then deploys with `helm --atomic` after a manual approval, so a failed rollout reverts itself. `scripts/smoke.sh` waits for every rollout and checks each service's readiness endpoint.
- **Observability**: Prometheus and a Grafana dashboard (`infra/grafana`); the runbook is in [docs/ops/RUNBOOK.md](docs/ops/RUNBOOK.md).

## Performance

Measured on an Intel i3-8100 laptop, with Docker limited to 2 CPUs and 8 GB, everything running locally ([PERFORMANCE.md](docs/PERFORMANCE.md)).

| Test | Result |
| --- | --- |
| API, k6 with 50 virtual users | about 90 requests/s; p50 35 ms, p95 293 ms, p99 875 ms; 0 % errors |
| Stream, 500 events/s for 3 minutes | consumer lag stayed under 400 events; detection p95 about 1.5 s |
| Stream, 2,000 events/s and above | consumer lag grows steadily: the limit of a single detection instance on this machine |

Next steps to scale the stream: more detection instances (up to the 6 partitions), batched producer sends, and tuning `commit.interval.ms`.

## Running it locally

Prerequisites: Docker (on Windows, Docker Desktop with WSL 2), plus Java 21, Maven and Node.js if you want to run pieces outside Docker.

```bash
# Infrastructure and all services
docker compose --profile full up --build -d

# Optional: Prometheus (:9090) and Grafana (:3000)
docker compose --profile observability up -d
```

Open http://localhost:5173 and sign in as one of the demo users from the local Keycloak realm (`infra/keycloak/realm-export.json`): an analyst in one window and a supervisor in a private window. Then:

1. As the supervisor, trigger a spoofing pattern from the Simulator page.
2. Watch the alert arrive live in the analyst's window, and open its evidence chart.
3. Create a case, move it to In review and Escalated, then close it as the supervisor.
4. Read the audit trail on the case.

## Tests

```bash
mvn verify                                   # unit tests, then integration tests with Testcontainers
cd ui/trade-ui && npm ci && npm test -- --run
```

Highlights: rule tests for spoofing and cancel ratio, `AlertPipelineIT` (order to stored alert end to end), `DeadLetterIT`, `CaseApiIT` (roles, workflow, optimistic locking), `GatewayIT` (routing, JWT, rate limits).

## Documentation

- [Architecture](docs/ARCHITECTURE.md) and the [design documents](docs/design)
- [Architecture decision records](docs/adr)
- [Security](docs/SECURITY.md), [Performance](docs/PERFORMANCE.md), [Runbook](docs/ops/RUNBOOK.md)

## Repository layout

```
pom.xml                  parent POM (Maven modules below)
docker-compose.yml       local infrastructure and services
libs/trade-common        shared events and serdes
libs/trade-security      shared JWT and role handling
services/                gateway, ingestion, detection, alert-case
ui/trade-ui              React app
deploy/helm              Helm chart for kind and GKE
deploy/secrets           External Secrets configuration
infra/                   Keycloak realm, Prometheus, Grafana
load/                    k6 scripts
docs/                    architecture, ADRs, security, performance, runbook
```
