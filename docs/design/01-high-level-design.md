# Trade Surveillance — High-Level Design

*Last updated: 2026-12-09*

[Index](../README.md) · Next: [Low-Level Design](02-low-level-design.md)

## 1. Purpose, scope and goals

The platform reads every order event, flags two kinds of market abuse within seconds, and gives compliance analysts a web app to review alerts and close the resulting cases. It is a portfolio project built to production standards: tested, secured, observable and deployable to Kubernetes.

**Goals**

- Detect CANCEL_RATIO and SPOOFING patterns on a live order stream, using per-trader, time-windowed state.
- Store every alert exactly once, even though Kafka delivers at least once.
- Let analysts and supervisors work cases under role rules, with a full audit trail.
- Push new alerts to open browsers as they are stored.
- Run the same way on a laptop (Docker Compose), a local cluster (kind) and GKE.

**Non-goals**

- No real exchange feed: a built-in simulator produces all order traffic.
- No high availability for data stores: the in-cluster infrastructure is demo grade, one replica each on temporary disk.
- No schema registry or transactional outbox yet; both are listed as future work.

**The two detection rules**

| Rule | What the trader does | How it is detected | Severity |
| --- | --- | --- | --- |
| CANCEL_RATIO | Places and cancels many orders but rarely trades | In each 1-minute window per trader: at least 20 cancels and cancels ÷ fills ≥ 10 | 60 |
| SPOOFING | Places large orders on one side, fills a small order on the other side, then cancels the large orders | In each 10-second window per trader and symbol: a large-order side, a fill on the opposite side, then at least 90% of the large quantity cancelled | 80 |

## 2. System context

Two kinds of people use the platform and three outside systems support it. Everything else in this document sits inside the platform boundary.

| Actor or system | Role | Interaction |
| --- | --- | --- |
| Analyst | Reviews alerts, opens and works cases | Browser app; every request goes through the gateway |
| Supervisor | Everything an analyst does, plus closing cases, assigning cases and running simulator scenarios | Same app, with extra screens |
| Order source | Produces order events (new, cancel, fill) | The simulator inside ingestion-service stands in for upstream trading systems; real orders can be posted to `POST /api/orders` |
| Keycloak | Identity provider: login, roles, signed tokens | OAuth 2.0 and OpenID Connect, realm `trade` |
| GCP | Hosting (GKE Autopilot), Secret Manager, Artifact Registry | Cloud demo only |
| GitHub | Source, CI with GitHub Actions, Dependabot | Builds and scans on every push and pull request; deploys on manual request |

```mermaid
flowchart LR
    analyst["Analyst"]
    supervisor["Supervisor"]
    source["Order source / simulator"]
    subgraph platform["Trade Surveillance Platform"]
        core["UI, gateway and services"]
    end
    kc["Keycloak"]
    gcp["GCP: GKE, Secret Manager, Artifact Registry"]
    gh["GitHub: source, CI, Dependabot"]

    analyst -->|"reviews alerts, works cases"| core
    supervisor -->|"closes and assigns cases, runs scenarios"| core
    source -->|"order events"| core
    core -->|"login and JWT validation"| kc
    gh -->|"build, scan, manual deploy"| gcp
    gcp -->|"hosts"| core
```

## 3. Container architecture

Five applications, one message broker, three data stores and an identity provider make up the system. The browser talks only to the gateway and to Keycloak; orders flow through Kafka to detection, and alerts flow back through Kafka to storage.

| Component | Job | Main technology |
| --- | --- | --- |
| trade-ui | Analyst web app: live alerts, evidence chart, case board, simulator page | React, TypeScript, Bootstrap, TanStack Query |
| gateway | Single entry point: JWT check, CORS, per-user rate limit, correlation ID | Spring Cloud Gateway (reactive), Redis |
| ingestion-service | Validates orders, publishes them to Kafka, runs the simulator | Spring Boot, Spring for Apache Kafka |
| detection-service | Runs the detection rules over the order stream | Kafka Streams |
| alert-case-service | Stores alerts and cases, serves the API, streams live alerts | Spring Boot, JPA, PostgreSQL, MongoDB, Redis |
| Kafka | Four topics: `orders.events`, `orders.invalid`, `alerts.raw`, `alerts.raw.DLT` | Apache Kafka |
| PostgreSQL | Alerts, cases and the audit trail | PostgreSQL with Flyway migrations |
| MongoDB | Evidence document per alert | MongoDB |
| Redis | Duplicate pre-check and rate-limit buckets | Redis |
| Keycloak | Users, roles ANALYST and SUPERVISOR, signed tokens | Keycloak 26 |

```mermaid
flowchart TB
    browser["trade-ui<br/>React app :5173"]
    kc["Keycloak<br/>login, roles, JWT"]
    gw["gateway :8080<br/>JWT, CORS, rate limit"]
    ing["ingestion-service :8082<br/>validate, publish, simulator"]
    det["detection-service :8083<br/>Kafka Streams rules"]
    acs["alert-case-service :8081<br/>alerts, cases, SSE"]

    subgraph kafka["Kafka"]
        oe[["orders.events"]]
        oi[["orders.invalid"]]
        ar[["alerts.raw"]]
        dlt[["alerts.raw.DLT"]]
    end

    pg[("PostgreSQL<br/>alerts, cases, audit")]
    mongo[("MongoDB<br/>evidence")]
    redis[("Redis<br/>dedupe, rate limit")]

    browser -->|"login"| kc
    browser -->|"HTTPS + JWT"| gw
    gw -->|"/api/simulate, /api/orders"| ing
    gw -->|"/api/alerts, /api/cases, /api/stream"| acs
    gw --- redis
    ing --> oe
    ing --> oi
    oe --> det
    det --> ar
    ar --> acs
    ar -.->|"after 3 failed retries"| dlt
    acs --> pg
    acs --> mongo
    acs --> redis
    acs -.->|"live alerts over SSE"| browser
```

The browser calls the gateway with a JWT. Orders enter through ingestion-service, cross `orders.events` to detection-service, and come back on `alerts.raw` to alert-case-service, which stores them in PostgreSQL, MongoDB and Redis and pushes live alerts to the browser.

## 4. Key flows

### 4.1 One alert's journey

1. The simulator in ingestion-service creates order events, or someone posts one to `POST /api/orders`.
2. ingestion-service validates each order. Valid orders go to `orders.events`, invalid ones to `orders.invalid`. Every message is keyed by `traderId`, so one trader's events stay in order.
3. detection-service reads `orders.events`, keeps running counts per trader in time windows, and writes an `AlertEvent` to `alerts.raw` when a rule fires.
4. alert-case-service reads `alerts.raw` and checks it has not seen the alert before (Redis first, then the unique database key). It stores the alert in PostgreSQL and its evidence in MongoDB.
5. After the database commit, it pushes the alert to every open browser over Server-Sent Events.
6. An analyst opens the alert, reads the evidence chart and opens a case. A supervisor closes it. Every change is written to the audit trail.

```mermaid
sequenceDiagram
    autonumber
    participant Sim as Simulator / client
    participant Ing as ingestion-service
    participant K as Kafka
    participant Det as detection-service
    participant Acs as alert-case-service
    participant DB as PostgreSQL, MongoDB, Redis
    participant UI as Browser

    Sim->>Ing: order event
    Ing->>Ing: validate
    Ing->>K: orders.events (key = traderId)
    K->>Det: consume
    Det->>Det: windowed count per trader
    Det->>K: alerts.raw (AlertEvent)
    K->>Acs: consume
    Acs->>DB: dedupe check, insert alert, upsert evidence
    Acs-->>UI: SSE "alert" event after commit
    UI->>Acs: open alert, read evidence, open case
```

### 4.2 Case handling

A case moves OPEN, IN_REVIEW, then ESCALATED or CLOSED; ESCALATED moves only to CLOSED, and CLOSED is final.

- Opening a case takes a title and a list of alert IDs and marks those alerts IN_CASE.
- Every update carries the version the user last saw. A stale version returns 409 so nobody silently overwrites another analyst's work.
- Closing a case, or assigning it to someone other than yourself, needs the SUPERVISOR role.
- Each change writes one audit row in the same transaction as the change.

### 4.3 Live updates

The browser opens one long-lived Server-Sent Events request to `/api/stream/alerts`. The server sends a `:keep-alive` comment every 15 seconds and an `alert` event after each new alert commits. The list of connected clients lives in one JVM, so two instances of alert-case-service would each reach only their own browsers; the scaling fix is listed under risks.

## 5. Technology choices

Each technology earns its place by solving one specific problem in this design.

| Choice | Reason | What would be lost without it |
| --- | --- | --- |
| Kafka | Ordered, replayable, durable stream that many readers can consume | Detection would poll a database, and replays after a bug fix would be impossible |
| Kafka Streams | Windows and per-trader state with automatic backup, as a library inside a normal Spring app | A separate cluster (Flink or Spark) to install and run |
| PostgreSQL | Alerts and cases need transactions, unique keys and joins | Duplicate alerts and lost updates |
| MongoDB | Each rule's evidence has a different shape | A new table or JSON column every time a rule changes |
| Redis | Very fast "have I seen this?" checks and rate-limit counters | Every duplicate check would hit PostgreSQL |
| Keycloak | Standard OAuth 2.0 and OpenID Connect login and roles | Home-made password handling, which is a security risk |
| Spring Cloud Gateway | One public address and one place for CORS and rate limits | Every service would need its own CORS and limits |
| React, TypeScript, Bootstrap | Typed UI, fast development, familiar components | Slower UI work and weaker contracts with the API |
| Docker, Kubernetes, Helm | The same deployment locally (kind) and in the cloud | Hand-written scripts per environment |
| GitHub Actions | Build, test and scan on every push, with keyless deploys to GCP | Manual checks and stored cloud credentials |
| JUnit, Mockito, Testcontainers | Real databases and brokers in tests | Tests that pass against fakes and fail in production |

## 6. Non-functional requirements

Each quality below has one concrete mechanism and one place to check it.

| Quality | Requirement | How it is met | Evidence |
| --- | --- | --- | --- |
| Correctness | Every alert stored once despite at-least-once delivery | Deterministic `alertKey`, unique database column, Redis shortcut, upsert of evidence | `AlertIngestServiceTest`, `AlertPipelineIT`, `alerts_duplicates_total` |
| Resilience | A poison message must not block the pipeline | Three retries, then `alerts.raw.DLT`; garbage JSON skips retries | `DeadLetterIT` |
| Concurrency | Two analysts cannot silently overwrite each other | Optimistic locking with a version column; stale update returns 409 | `CaseApiIT` |
| Security | No anonymous access; roles enforced on the server | JWT at gateway and every service; `@PreAuthorize`; rate limit | Gateway and controller tests |
| Performance | API p95 below 300 ms, under 1% failures | Paged queries, an index on the filter columns, DTO records | k6: p95 75 ms, p50 26 ms, about 109 requests per second, 0% failures |
| Latency | Alert visible within seconds of the trigger | `commit.interval.ms: 1000` in Kafka Streams, push over SSE | Metric `alert_detection_latency_seconds` |
| Scalability | More load by adding partitions and instances | Orders keyed by trader; 6 partitions; detection instances share them | Stream load test |
| Observability | One screen shows health, lag and business output | Prometheus, Grafana dashboard, ECS JSON logs with correlation ID | `trade.json` dashboard |
| Maintainability | Changes are safe to make | Tests with every change, 70% coverage gate, shared libraries | CI `build` job |
| Portability | The same artefacts run everywhere | Docker images and one Helm chart for kind and GKE | CD workflow, Compose profile |

## 7. Trade-offs, risks and future work

The design favours correctness and clarity over scale. The known gaps are listed so nobody mistakes the demo for production.

| Area | Trade-off or risk | Future work |
| --- | --- | --- |
| Live alerts | The list of connected clients lives in one JVM, so with two alert-case-service instances a browser misses alerts stored by the other instance | Each instance consumes a Kafka topic of created alerts and pushes to its own clients |
| Two stores | The MongoDB write is outside the PostgreSQL transaction; a crash between them is repaired by redelivery but is not atomic | Transactional outbox |
| Message contract | JSON without a schema registry; a field change needs every service rebuilt together | Avro with a schema registry |
| Hot partition | A very busy trader sits on one partition | More partitions, or sub-keying where rules allow |
| Data stores | One replica each on temporary disk in the cluster | Managed Kafka, PostgreSQL, MongoDB and Redis |
| Transport security | No HTTPS ingress or TLS between components in the demo | Ingress with certificates, TLS to the data stores |
| Observability | Metrics and logs only; the gateway's actuator is public | Distributed tracing, a separate management port |
| Availability | One zone, one replica of most things | Multiple zones and replicas, pod disruption budgets |
| Rules | Two rules with fixed thresholds in code | Configurable thresholds and more rules (for example layering, wash trading) |
| Cost | A GKE cluster bills while it runs | Torn down after each demo |

**Scaling plan.** To handle ten times the load, add partitions to `orders.events`, run more detection-service instances (they share partitions and rebuild state from changelogs), move to managed data stores, and replace the in-memory live-alert fan-out with a Kafka topic.
