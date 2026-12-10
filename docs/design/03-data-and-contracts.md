# Trade Surveillance — Data and Contracts

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [Low-Level Design](02-low-level-design.md) · Next: [Security Design](04-security-design.md)

## PostgreSQL schema

alert-case-service owns four tables in database `tradesurv`. Flyway creates them (migration `V2__alerts_and_cases.sql`), and Hibernate runs in `validate` mode so a mismatch between entity and table fails at startup. The case table is named `surveillance_case` because `case` is a reserved SQL word.

**alert**: one row per detected alert.

| Column | Type | Notes |
| --- | --- | --- |
| id | UUID | Primary key |
| alert_key | VARCHAR(64) | NOT NULL, UNIQUE: the SHA-256 fingerprint that makes duplicates impossible |
| rule | VARCHAR(32) | CANCEL_RATIO or SPOOFING |
| trader_id | VARCHAR(32) |  |
| symbol | VARCHAR(16) | Null for CANCEL_RATIO, which is per trader |
| severity | INT | 60 or 80 today |
| status | VARCHAR(16) | NEW, IN_CASE or DISMISSED; default NEW |
| window_start, window_end | TIMESTAMPTZ | The detection window |
| created_at | TIMESTAMPTZ | Default now() |

Indexes: `idx_alert_filters (status, rule, created_at DESC)` serves the alert list filters; `idx_alert_trader (trader_id)`.

**surveillance_case**: one row per case.

| Column | Type | Notes |
| --- | --- | --- |
| id | UUID | Primary key |
| title | VARCHAR(200) |  |
| status | VARCHAR(16) | OPEN, IN_REVIEW, ESCALATED or CLOSED |
| assignee | VARCHAR(64) |  |
| priority | INT | Default 3 |
| opened_by | VARCHAR(64) | Taken from the verified token, never from the request body |
| opened_at, closed_at | TIMESTAMPTZ |  |
| version | BIGINT | Optimistic-lock counter (JPA `@Version`) |

**case_alert**: link table between cases and alerts. Primary key `(case_id, alert_id)`, both columns foreign keys.

**case_event**: the audit trail. Rows are only ever inserted.

| Column | Type | Notes |
| --- | --- | --- |
| id | BIGSERIAL | Primary key |
| case_id | UUID | Foreign key to surveillance_case |
| actor | VARCHAR(64) | preferred_username from the token |
| action | VARCHAR(32) | For example CASE_OPENED, STATUS_CHANGED, COMMENT_ADDED |
| detail | TEXT | JSON text; changed from JSONB by a later migration to avoid Hibernate and Jackson 3 mapping issues |
| at | TIMESTAMPTZ | Default now() |

Index: `idx_case_event_case (case_id, at)`.

```mermaid
erDiagram
    ALERT {
        uuid id PK
        string alert_key UK
        string rule
        string trader_id
        string symbol
        int severity
        string status
        timestamptz window_start
        timestamptz window_end
        timestamptz created_at
    }
    SURVEILLANCE_CASE {
        uuid id PK
        string title
        string status
        string assignee
        int priority
        string opened_by
        timestamptz opened_at
        timestamptz closed_at
        bigint version
    }
    CASE_ALERT {
        uuid case_id PK
        uuid alert_id PK
    }
    CASE_EVENT {
        bigint id PK
        uuid case_id FK
        string actor
        string action
        text detail
        timestamptz at
    }
    SURVEILLANCE_CASE ||--o{ CASE_ALERT : links
    ALERT ||--o{ CASE_ALERT : "linked by"
    SURVEILLANCE_CASE ||--o{ CASE_EVENT : audits
```

A case links to many alerts through `case_alert`, and every change to a case adds a `case_event` row.

## MongoDB evidence and Redis keys

**MongoDB** holds the evidence behind each alert because every rule produces a different shape, and a document store takes any shape without a new table or migration per rule.

| Item | Value |
| --- | --- |
| Database / collection | `tradesurv` / `alert_evidence` |
| `_id` | The alert's UUID from PostgreSQL, stored in the standard binary UUID format |
| `rule` | CANCEL_RATIO or SPOOFING |
| `evidence` | A map whose shape depends on the rule. CANCEL_RATIO stores counts; SPOOFING stores the layer side, quantities and a list of up to 50 order events. Both carry `triggerTs`, used to measure detection latency |
| `savedAt` | Time the document was written |
| Settings | `spring.mongodb.representation.uuid: standard`, BigDecimal stored as decimal128 |

Because `_id` is the alert id, saving the same alert twice replaces one document instead of adding a second. This is what makes the evidence write safe to repeat. In mongosh, query by `_id` with a `UUID("...")` value, not a string.

MongoDB is outside the PostgreSQL transaction. If the service crashes between the two writes, Kafka redelivers the alert, the PostgreSQL row is found, and the evidence upsert runs again. A transactional outbox would close the gap fully.

**Redis** has two uses.

| Key | Written by | Value and lifetime | Purpose |
| --- | --- | --- | --- |
| `alert:dedupe:<alertKey>` | alert-case-service, after the PostgreSQL commit | `"1"`, 1-hour TTL | Fast pre-check so most duplicates never touch PostgreSQL |
| Rate-limit buckets | gateway (`RequestRateLimiter`) | Token bucket per user; key names defined by the library | Per-user request limit |

Redis is only a shortcut. If it is empty or down, the unique `alert_key` column still prevents a second row.

## Kafka topics

Topic names are constants in `trade-common` (`Topics`), so a typo cannot happen. Services create their topics from code, so a fresh Kafka always gets the right partition counts. Messages are JSON text.

| Topic | Partitions | Key | Producer | Consumer | Purpose |
| --- | --- | --- | --- | --- | --- |
| `orders.events` | 6 | `traderId` | ingestion-service | detection-service (Kafka Streams) | Valid orders |
| `orders.invalid` | 1 | `traderId` | ingestion-service | None; inspected by hand | Orders that failed validation |
| `alerts.raw` | 3 | `traderId` | detection-service | alert-case-service, group `alert-case` | Alerts raised by the rules |
| `alerts.raw.DLT` | 3 | Original key | alert-case-service error handler | None; inspected by hand | Alerts that could not be processed |

The dead-letter topic must have at least as many partitions as `alerts.raw`, because the recoverer publishes to the same partition number.

**Delivery.** Kafka delivers at least once, so duplicates are possible after a crash, a rebalance or a replay. Downstream stages absorb them (see the idempotent ingest in the Low-Level Design).

**Consumer settings.** `alert-case` uses `auto-offset-reset: earliest`, so a brand-new group starts from the oldest message.

**Internal topics.** Kafka Streams creates a repartition topic (`detection-service-spoof-by-trader-symbol-repartition`) and changelog topics for the two state stores. They are prefixed with the application id `detection-service`.

Replication factor and retention are the broker defaults in this demo; production would set both explicitly.

```mermaid
flowchart LR
    ing["ingestion-service"] -->|"valid, key traderId"| oe[["orders.events<br/>6 partitions"]]
    ing -->|"invalid"| oi[["orders.invalid<br/>1 partition"]]
    oe --> det["detection-service<br/>Kafka Streams"]
    det -->|"AlertEvent"| ar[["alerts.raw<br/>3 partitions"]]
    ar --> acs["alert-case-service<br/>group alert-case"]
    ar -.->|"3 retries, or non-retryable error"| dlt[["alerts.raw.DLT<br/>3 partitions"]]
```

## Event schemas

Both messages are Java records in `trade-common`, written as JSON by Jackson 3. Instants are ISO-8601 text such as `2026-10-27T14:03:11Z`. Money uses `BigDecimal`, never `double`.

**OrderEvent** (topic `orders.events`)

| Field | Type | Values |
| --- | --- | --- |
| orderId | string | Unique order id |
| traderId | string | Message key |
| symbol | string | For example `RY.TO` |
| side | enum | BUY, SELL |
| type | enum | LIMIT, MARKET |
| price | decimal |  |
| qty | long | Must be positive |
| action | enum | NEW, CANCEL, FILL |
| ts | instant | Event time used for windowing |

```
{"orderId":"O-1","traderId":"T-1","symbol":"RY.TO","side":"BUY","type":"LIMIT","price":142.30,"qty":100,"action":"NEW","ts":"2026-10-28T14:03:11Z"}
```

**AlertEvent** (topic `alerts.raw`)

| Field | Type | Notes |
| --- | --- | --- |
| alertKey | string | 64 hex characters: SHA-256 of rule, traderId, symbol and windowStart joined with `\|` |
| rule | string | CANCEL_RATIO or SPOOFING |
| traderId | string | Message key |
| symbol | string | Null for CANCEL_RATIO |
| severity | int | 60 or 80 |
| windowStart, windowEnd | instant | The detection window |
| evidence | map | Rule-specific; includes `triggerTs` |

The same rule, trader, symbol and window always produce the same `alertKey`. That is what lets the consumer recognise a repeat.

**AlertCreated** is an internal Spring event, not a Kafka message. It carries `alertId`, `rule`, `traderId`, `symbol`, `severity` and `createdAt`, and becomes the `alert` event on the live stream:

```
event:alert
data:{"alertId":"...","rule":"SPOOFING","traderId":"T-77","symbol":"RY.TO","severity":80,...}
```

**Compatibility.** There is no schema registry yet. Adding a field is safe only if every service is rebuilt from the same `trade-common` version; Avro with a registry is listed as future work.

## REST API reference

The browser calls everything through the gateway on port 8080. Every endpoint except documentation and health needs a valid JWT. The tables list the service's own port; through the gateway the paths are the same.

**alert-case-service (8081)**

| Method and path | Roles | What it does |
| --- | --- | --- |
| `GET /api/alerts` | ANALYST, SUPERVISOR | Page of alert summaries. Query: `rule`, `status`, `traderId`, `from`, `to`, `page`, `size` (maximum 100), `sort` such as `severity,desc` |
| `GET /api/alerts/{id}` | ANALYST, SUPERVISOR | The alert plus its evidence; 404 if unknown |
| `GET /api/stream/alerts` | ANALYST, SUPERVISOR | Server-Sent Events stream of new alerts |
| `POST /api/cases` | ANALYST, SUPERVISOR | Opens a case from a title and alert IDs; marks those alerts IN_CASE |
| `GET /api/cases`, `GET /api/cases/{id}` | ANALYST, SUPERVISOR | Case list, and one case with its alerts and events |
| `PATCH /api/cases/{id}` | ANALYST, SUPERVISOR | Changes status, assignee or priority; the body carries the version last seen. Moving to CLOSED, or assigning to someone else, needs SUPERVISOR |
| `POST /api/cases/{id}/comments` | ANALYST, SUPERVISOR | Adds a comment (text up to 2,000 characters), stored as a COMMENT_ADDED audit event |
| `GET /api/cases/{id}/events` | ANALYST, SUPERVISOR | The audit trail |
| `/swagger-ui.html`, `/v3/api-docs/**`, `/actuator/health/**` | Public | Documentation and health |

List endpoints return `PageResponse`: `content`, `page`, `size`, `totalElements`, `totalPages`.

**ingestion-service (8082)**

| Method and path | Roles | What it does |
| --- | --- | --- |
| `POST /api/orders` | ANALYST, SUPERVISOR | Accepts one `OrderEvent`. 202 with `{"status":"accepted"}`, or 422 with `{"errors":[...]}`. 400 for malformed JSON or an unknown enum value |
| `POST /api/simulate/cancel-storm?traderId=` | SUPERVISOR | Sends the cancel-storm scenario; returns `eventsSent` (82) |
| `POST /api/simulate/spoofing?traderId=` | SUPERVISOR | Schedules the spoofing scenario for the next 10-second boundary; returns `startsInMs` |
| `POST /api/simulate/rate` | SUPERVISOR | Sets background events per second, 0 to 50,000 |

**detection-service (8083)** has no business API, only actuator health and metrics. **gateway (8080)** adds none of its own; it routes `/api/alerts/**`, `/api/cases/**` and `/api/stream/**` to alert-case-service and the order and simulator paths to ingestion-service.

OpenAPI documentation is generated by springdoc 3.0.x and served at `/swagger-ui.html` on alert-case-service.

## Error response format and conventions

alert-case-service answers errors in RFC 7807 Problem Details, a standard JSON shape with `type`, `title`, `status` and `detail`. The React API helper turns these into an `ApiError` that carries the status code, so screens can react to 403 or 409.

```
{"type":"about:blank","title":"Not Found","status":404,"detail":"..."}
```

| Status | When | Source |
| --- | --- | --- |
| 400 | Validation failure or malformed JSON (for example `side` set to `HOLD`) | `ResponseEntityExceptionHandler` |
| 401 | Missing, expired or invalid token. Dev tokens last 5 minutes | Spring Security |
| 403 | Valid token without the required role | Spring Security; there is deliberately no catch-all `Exception` handler, because it would turn every 403 into a 500 |
| 404 | Unknown alert or case | `NotFoundException` |
| 409 | A case update carried a stale version | Optimistic-lock handler |
| 422 | ingestion-service rejected an order; body is `{"errors":[...]}` such as `qty must be positive` | `OrderController` |
| 429 | Rate limit reached | Gateway |
| 500 | Unexpected error; no stack trace is returned | Spring Boot default |

A move between case statuses that the workflow forbids is rejected by `InvalidTransitionException`, which has its own handler returning a Problem Detail.

**Conventions**

- Entities are never returned from controllers; every response is a DTO record, so a table change cannot silently change the API.
- Every list endpoint returns the same `PageResponse` shape.
- The user's identity always comes from the token, never from the body.
- Timestamps are ISO-8601 UTC text.
