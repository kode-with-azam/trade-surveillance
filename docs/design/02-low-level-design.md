# Trade Surveillance — Low-Level Design

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [High-Level Design](01-high-level-design.md) · Next: [Data and Contracts](03-data-and-contracts.md)

## Module layout

Everything lives in one Maven multi-module repository (group `com.webworks`, Java 21, Spring Boot 4.1.x). The root POM lists the modules, manages shared dependency versions and holds the JaCoCo 70% line-coverage gate.

| Module | Type | Port | Responsibility |
| --- | --- | --- | --- |
| `libs/trade-common` | Plain Java library | n/a | Message records (`OrderEvent`, `AlertEvent`), `Topics`, `Json`, `JsonSerde`, `AlertKeys` |
| `libs/trade-security` | Plain Java library | n/a | `TradeSecurityConfig` (JWT resource server, stateless) and `KeycloakRoles` role mapping, shared by the three servlet services |
| `services/gateway` | Spring Cloud Gateway (reactive) | 8080 | Single entry point: JWT check, CORS, per-user rate limit, correlation ID |
| `services/alert-case-service` | Spring Boot (servlet) | 8081 | Alert and case storage, REST API, live alert stream (SSE) |
| `services/ingestion-service` | Spring Boot (servlet) | 8082 | Order validation, Kafka publishing, simulator |
| `services/detection-service` | Spring Boot + Kafka Streams | 8083 | Detection rules over the order stream |
| `ui/trade-ui` | React, TypeScript, Vite | 5173 | Analyst web app |
| `deploy/helm/trade-platform` | Helm chart | n/a | One template that deploys all applications |
| `deploy/infra` | Kubernetes manifests | n/a | Demo-grade PostgreSQL, MongoDB, Redis, Kafka, Keycloak |
| `infra/` | Config files | n/a | Local Grafana dashboard and provisioning, Keycloak realm export, Prometheus scrape config |
| `load/`, `scripts/` | k6 script, shell scripts | n/a | Load tests and demo helpers |

The three servlet services depend on `trade-common`; alert-case-service, ingestion-service and detection-service also depend on `trade-security`. The gateway is reactive and does not use the security library, because servlet and reactive stacks cannot share one application.

Two dependency versions are pinned in the root `dependencyManagement` block to clear known vulnerabilities reported by Trivy: `lz4-java` 1.11.4 and `snappy-java` 1.1.10.9.

## ingestion-service internals

The service is the front door for orders. It stops bad data at the edge, keeps good data in order per trader, and also hosts the simulator that generates traffic.

```
com.webworks.ingestion_service
  config/     KafkaTopicsConfig, SecurityConfig (imports the shared library)
  service/    OrderValidator, OrderPublisher
  web/        OrderController
  simulator/  Simulator, SimulatorController
```

| Class | Job |
| --- | --- |
| `OrderValidator` | Plain Java, no Spring or Kafka. Returns a list of problems for an order; an empty list means valid |
| `OrderPublisher` | Validates, then sends. Valid orders go to `orders.events`, invalid ones to `orders.invalid`. Every message is keyed by `traderId`. A Micrometer counter `orders.rejected` counts invalid orders |
| `OrderController` | `POST /api/orders`. Answers 202 Accepted with `{"status":"accepted"}`, or 422 with `{"errors":[...]}`. Roles: ANALYST, SUPERVISOR |
| `KafkaTopicsConfig` | Declares the topics so a fresh Kafka always gets the right partition counts |
| `Simulator` | Every second sends `simulator.events-per-second` random orders (default 20) for 20 traders and 10 symbols. Normal traffic cancels about 25% of orders and fills about 15%, a cancel-to-fill ratio of about 1.7, far below the rule's 10 |
| `SimulatorController` | Supervisor-only scenario triggers (below) |

**Scenarios**

| Endpoint | Behaviour |
| --- | --- |
| `POST /api/simulate/cancel-storm?traderId=` | Sends a burst of 82 events that should trigger CANCEL_RATIO |
| `POST /api/simulate/spoofing?traderId=` | Waits for the next 10-second window boundary, then sends five large BUY orders, one SELL with its FILL, and five CANCELs. Returns `startsInMs` |
| `POST /api/simulate/rate` | Changes events per second; the accepted range is 0 to 50,000 |

Windows are aligned to the clock, so a pattern that straddles a window edge would be split and missed. That is why the spoofing scenario waits for a boundary.

## detection-service internals

One Kafka Streams topology reads `orders.events` once and hands that single stream to each rule. Two parts of one application may not open the same input topic as separate sources, so `DetectionTopology` creates the stream and every rule is a small class with an `apply` method that takes the stream and returns its alert stream.

| Setting | Value |
| --- | --- |
| `spring.kafka.streams.application-id` | `detection-service`. It is the consumer group and the prefix of internal topics, so it must never change once data exists |
| `commit.interval.ms` | 1000, so results appear within about a second (the default is 30 seconds) |
| Port | 8083, used only for actuator health and metrics |

| Rule class | Window | Grouping key | State | Fires when |
| --- | --- | --- | --- | --- |
| `CancelRatioRule` | 1-minute tumbling | `traderId` | `OtrState` (cancels, fills, alerted, emit) in `otr-state-store` | cancels ≥ 20 and cancels ÷ max(fills, 1) ≥ 10 |
| `SpoofingRule` | 10-second tumbling | `traderId\|symbol`, after `selectKey` | `SpoofState` in `spoof-state-store` | Large orders on one side, a fill on the opposite side, then at least 90% of the large quantity cancelled |

**How a rule works**

- State classes (`OtrState`, `SpoofState`) are plain Java with public fields, so Jackson stores them as JSON through `JsonSerde`. They can be tested without Kafka.
- An `alerted` flag makes each rule fire at most once per window; an `emit` flag marks the exact update that fired, and the topology keeps only those updates.
- `SpoofState` records every event as evidence, up to 50.
- Spoofing must be judged per trader and symbol, so the stream is re-keyed to `traderId|symbol`. Kafka Streams writes it to an internal repartition topic named `detection-service-spoof-by-trader-symbol-repartition`. The resulting alert is re-keyed to `traderId` so every message on `alerts.raw` has the same key type.
- `AlertFactory` builds the `AlertEvent`: severity 60 for cancel ratio, 80 for spoofing, a key from `AlertKeys.of(rule, trader, symbol, windowStart)`, and evidence that includes `triggerTs` for latency measurement.

**Fault tolerance.** State stores are embedded RocksDB databases backed up to hidden changelog topics. If an instance dies mid-window, another takes its partitions and rebuilds the state.

**Tests.** `OtrStateTest` (3) and `SpoofStateTest` (4) cover the logic; `CancelRatioRuleTest` (2) and `SpoofingRuleTest` (2) run the full topology in `TopologyTestDriver` with hand-made timestamps inside one window.

## alert-case-service internals

The service is organised by feature, with controllers kept thin and all logic in services that can be tested without Kafka or HTTP.

```
com.webworks.alert_case_service
  alert/   Alert, AlertStatus, AlertRepository, AlertEvidence, AlertEvidenceRepository,
           AlertCreated, AlertIngestService, AlertListener, AlertFilter, AlertSpecs,
           AlertSummary, AlertDetail, AlertQueryService, AlertController, AlertStreamController
  cases/   CaseStatus, SurveillanceCase, CaseEvent, CaseService, CaseController,
           request and response records, InvalidTransitionException
  config/  SecurityConfig, KafkaTopicsConfig, KafkaErrorConfig
  web/     CurrentUser, PageResponse, NotFoundException, ApiExceptionHandler
```

| Class | Job |
| --- | --- |
| `AlertListener` | `@KafkaListener(topics = alerts.raw, groupId = alert-case)`. Parses the JSON and delegates, so all logic is testable without Kafka |
| `AlertIngestService` | Idempotent store of each alert (below) |
| `AlertQueryService`, `AlertController` | `GET /api/alerts` with filters (`rule`, `status`, `traderId`, `from`, `to`), paging and sorting, and `GET /api/alerts/{id}` returning the alert plus its evidence. Filters are JPA `Specification`s; responses are DTO records, never entities |
| `AlertStreamController` | Server-Sent Events. Listens for `AlertCreated` after the transaction commits and writes it to every connected client; a scheduled heartbeat sends `:keep-alive` every 15 seconds |
| `CaseService` | Opens, reads, updates and comments on cases; applies the version check, role rules and workflow; writes the audit row |
| `CaseStatus` | The workflow as one method, `canMoveTo`, tested over all 16 status pairs |
| `CurrentUser` | Reads the user name and role from the verified token |
| `ApiExceptionHandler` | Turns exceptions into RFC 7807 Problem Details |

**Idempotent ingest.** `AlertIngestService.handle` runs in one PostgreSQL transaction:

1. If `alert:dedupe:<alertKey>` exists in Redis, count a duplicate and stop.
2. Look the alert up by `alert_key`; if absent, insert it. If present, count a duplicate and reuse the row.
3. Upsert the evidence document in MongoDB, keyed by the alert id.
4. After the commit, write the Redis key with a one-hour TTL.
5. Only for a new alert, publish `AlertCreated`, increment `alerts.created` and record detection latency.

| Crash happens after | On redelivery | Result |
| --- | --- | --- |
| Parsing, before the insert | No Redis key, no row: insert | Stored once |
| The insert, before the commit | Transaction rolled back: insert | Stored once |
| The commit, before the Redis key | No Redis key, row found: reuse it and upsert evidence again | Stored once, no second live notification |
| The Redis key, before Kafka records the offset | Redis key found: skip | Stored once |

```mermaid
sequenceDiagram
    autonumber
    participant K as Kafka alerts.raw
    participant L as AlertListener
    participant S as AlertIngestService
    participant R as Redis
    participant P as PostgreSQL
    participant M as MongoDB
    participant E as SSE clients

    K->>L: AlertEvent JSON
    L->>S: handle(event)
    S->>R: exists alert:dedupe:alertKey?
    alt key found
        S-->>L: count duplicate, stop
    else not found
        S->>P: find by alert_key
        alt row absent
            S->>P: insert alert
        else row present
            S->>S: count duplicate, reuse row
        end
        S->>M: upsert evidence (id = alert id)
        P-->>S: commit
        S->>R: set key, 1 hour TTL
        opt new alert only
            S-->>E: publish AlertCreated, push over SSE
        end
    end
```

**Case update rules.** `PATCH /api/cases/{id}` carries the version the client last saw. The service checks it, checks the roles (closing or assigning to someone else needs SUPERVISOR), checks `canMoveTo`, saves, and writes a `case_event` row in the same transaction. `@Version` on the entity makes the database reject a second concurrent update: both requests read version 0, the first commits, and the second finds no row with version 0 and receives 409. `CaseApiIT` proves this with exactly one 409.

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> IN_REVIEW
    IN_REVIEW --> ESCALATED
    IN_REVIEW --> CLOSED
    ESCALATED --> CLOSED
    CLOSED --> [*]
```

OPEN moves only to IN_REVIEW; IN_REVIEW moves to ESCALATED or straight to CLOSED; ESCALATED moves only to CLOSED.

## Gateway internals

The gateway is a reactive Spring Cloud Gateway application on Netty and Project Reactor, listening on port 8080. It cannot share a classpath with `spring-boot-starter-webmvc`, which is why it does not use `libs/trade-security`.

**Routes.** A route is an id, a target URI and predicates that decide which requests it takes.

| Route | Predicate | Target (overridable by environment variable) |
| --- | --- | --- |
| alert-case | `Path=/api/alerts/**,/api/cases/**,/api/stream/**` | `${ALERT_CASE_URL:http://localhost:8081}` |
| ingestion | Path=/api/simulate/**,/api/orders/** | `${INGESTION_URL:http://localhost:8082}` |

The paths are one comma-separated predicate value; separate YAML list items would each become a separate, broken predicate. In containers the environment variables point at service names.

**Request path.**

1. `CorrelationIdFilter` reuses an incoming `X-Correlation-Id` or creates one, stores it for logging, forwards it and returns it.
2. `GatewaySecurityConfig` validates the JWT and applies CORS; only `/actuator/health/**` and `/actuator/prometheus` are public.
3. `RequestRateLimiter` takes one token from the caller's Redis bucket (20 per second, burst 40 by default). An empty bucket returns 429.
4. The request is forwarded with the `Authorization` header unchanged.

```mermaid
flowchart LR
    c["Browser request"] --> f1["CorrelationIdFilter<br/>reuse or create X-Correlation-Id"]
    f1 --> f2["GatewaySecurityConfig<br/>validate JWT, apply CORS"]
    f2 -->|"invalid or missing"| r401["401"]
    f2 --> f3["RequestRateLimiter<br/>Redis token bucket per user"]
    f3 -->|"bucket empty"| r429["429"]
    f3 --> fwd["Forward with Authorization header unchanged"]
    fwd --> a["alert-case-service :8081"]
    fwd --> b["ingestion-service :8082"]
```

**Streaming.** The live-alert stream passes through the gateway. The 15-second heartbeat from alert-case-service keeps the connection busy, so no gateway timeout closes it; a higher `httpclient.response-timeout` is the fix if one ever does.

**Tests.** `GatewayIT` (3 tests) covers a missing token (401), a valid token reaching a backend (a tiny built-in Java HTTP server stands in for the real services), and the rate limiter returning 429, using a real Redis from Testcontainers. Each test uses a different user so their buckets do not interfere.

## UI structure

`ui/trade-ui` is a Vite app in React and TypeScript with Bootstrap components. Pages stay thin; anything that talks to the server lives in `api` and `hooks`.

```
src/
  api/client.ts        the one function that calls the backend
  auth/                keycloak.ts, AuthContext.ts, AuthProvider.tsx
  components/          Layout, SeverityBadge, AlertsTable, and other reusable pieces
  hooks/useAlertStream.ts   live alerts
  pages/               AlertsPage, AlertDetailPage, CasesPage, SimulatorPage
  types/index.ts       types matching the backend JSON
```

| Concern | Design |
| --- | --- |
| Routing | `react-router-dom`; every page renders inside `Layout` (navbar and live toasts) through its `Outlet`. Alerts, alert detail, cases, and a supervisor-only simulator page |
| Login | Authorization code flow with PKCE against realm `trade`, client `trade-ui`. `keycloak.ts` initialises once, outside React, because StrictMode runs effects twice in development and a second init fails |
| Token | `AuthProvider` waits for login before rendering, then refreshes every 20 seconds when the token would expire within 30 |
| Provider order | Login first, then the data cache (TanStack Query), then the router |
| API calls | `api()` adds a fresh token and the base URL to every request and turns Problem Details errors into an `ApiError` with a `status` field |
| Roles | `useAuth()` exposes `isSupervisor`; the simulator page is shown only to supervisors. The server still enforces every rule |
| Live alerts | `useAlertStream` consumes `/api/stream/alerts` and `Layout` shows a toast per alert |
| Configuration | `VITE_KEYCLOAK_URL` and `VITE_API_URL` |
| Origin | The realm only allows `http://localhost:5173`; `127.0.0.1` is a different origin |
| Tests | Vitest in CI with `npm test -- --run`, plus lint and the TypeScript build |

`ApiError` declares `status` as a normal field because the Vite template enables `erasableSyntaxOnly`, which forbids the constructor shorthand.

## Error handling

Each failure is handled at the layer that can do something useful about it, and no failure is allowed to block the pipeline.

| Failure | Handled by | Result |
| --- | --- | --- |
| Invalid order (for example a non-positive quantity) | `OrderValidator` in ingestion-service | 422 with the list of problems; the message goes to `orders.invalid`; `orders_rejected_total` increases |
| Malformed JSON or unknown enum value on an API call | Spring's `ResponseEntityExceptionHandler` | 400 Problem Detail |
| Alert processing fails | `DefaultErrorHandler` with `FixedBackOff` of 1 second and 3 retries | After the retries, the message moves to `alerts.raw.DLT` |
| Garbage JSON on `alerts.raw` | `JacksonException` is non-retryable | Straight to `alerts.raw.DLT` with no delay |
| Same alert delivered twice | Idempotent ingest | No second row, no second live notification, `alerts_duplicates_total` increases |
| Crash in the middle of an ingest | Kafka redelivery plus idempotent ingest | Stored once (see the crash table) |
| Two analysts update one case | `@Version` plus the explicit version check | One succeeds, the other gets 409 |
| A forbidden status move | `CaseStatus.canMoveTo`, then `InvalidTransitionException` | Rejected with a Problem Detail; nothing is saved |
| Missing token or role | Spring Security | 401 or 403; no catch-all handler exists, so a 403 is never turned into a 500 |
| Detection instance dies mid-window | Kafka Streams changelog topics | Another instance takes the partitions and rebuilds the state |
| Client sends too fast | Gateway rate limiter | 429 |

**Dead-letter setup.** One `CommonErrorHandler` bean in `KafkaErrorConfig` is plugged into every `@KafkaListener` by Spring Boot. A `DeadLetterPublishingRecoverer` with an explicit resolver sends the message to the original topic name plus `.DLT`, on the same partition number, which is why the DLT has 3 partitions like `alerts.raw`. The dead-lettered record carries headers describing the failure.

**Why it matters.** Without the DLT, a message that always fails would be retried forever and block every message behind it in that partition.
