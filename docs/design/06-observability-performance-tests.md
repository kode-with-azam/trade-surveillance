# Trade Surveillance — Observability, Performance and Test Strategy

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [Deployment and CI/CD](05-deployment-and-cicd.md) · Next: [Architecture Decision Records](07-architecture-decision-records.md)

## 1. Observability design

The system answers three questions from one screen: is it healthy, is it keeping up, and is it doing its job. Machine metrics answer the first two; business metrics answer the third.

| Signal | Mechanism | Detail |
| --- | --- | --- |
| Metrics | Micrometer with the Prometheus registry on every Spring service | Prometheus scrapes `/actuator/prometheus` every 5 seconds |
| Business metrics | Four custom metrics (see the metric catalogue) | Alerts created by rule, duplicates skipped, orders rejected, detection latency |
| Dashboards | Grafana provisioned from files | `infra/grafana/dashboards/trade.json` loads on every fresh start, so no clicking is needed |
| Logs | Spring Boot structured logging in ECS JSON format, one object per line | Ready for tools such as Cloud Logging, Loki or Elasticsearch |
| Correlation | `X-Correlation-Id` header created by the gateway, reused if the caller sends one, written into every log line through the MDC | Search one ID to follow a request across services |
| Health | Liveness and readiness probe groups under `/actuator/health` | Used by Kubernetes probes |

```mermaid
flowchart LR
    subgraph apps["Spring services (gateway, ingestion, detection, alert-case)"]
        m["Micrometer<br/>/actuator/prometheus"]
        l["ECS JSON logs<br/>with correlation ID"]
        h["/actuator/health<br/>liveness, readiness"]
    end
    m -->|"scrape every 5 s"| prom["Prometheus :9090"]
    prom --> graf["Grafana :3000<br/>Trade Surveillance dashboard"]
    l --> logs["stdout, then Cloud Logging,<br/>Loki or Elasticsearch"]
    h --> k8s["Kubernetes probes"]
```

Prometheus and Grafana run in Docker Compose under the `observability` profile and are not deployed to Kubernetes.

**Known limitation:** the gateway's `/actuator/prometheus` is public so Prometheus can scrape it. In production the actuator would sit on a separate, unpublished management port. Distributed tracing is not implemented.

## 2. Metric catalogue

Micrometer turns dots into underscores and adds `_total` to counters and `_seconds` to timers. Every metric carries an `application` tag naming its service.

| Micrometer name | Exposed as | Type | Meaning | Service |
| --- | --- | --- | --- | --- |
| `alerts.created` (tag `rule`) | `alerts_total` in this stack; the build guide writes `alerts_created_total` | Counter | New alerts stored, by rule | alert-case-service |
| `alerts.duplicates` | `alerts_duplicates_total` | Counter | Duplicate alerts absorbed by Redis or the unique key | alert-case-service |
| `orders.rejected` | `orders_rejected_total` | Counter | Orders that failed validation | ingestion-service |
| `alert.detection.latency` | `alert_detection_latency_seconds` | Timer with histogram | Time from the triggering order event to the stored alert | alert-case-service |
| `http.server.requests` | `http_server_requests_seconds` | Timer with histogram | Request rate and latency | All Spring services |
| Kafka consumer lag | `kafka_consumer_fetch_manager_records_lag_max` | Gauge | Is processing keeping up | Consumers |
| JVM memory | `jvm_memory_used_bytes` | Gauge | Heap health | All Spring services |

Check the exact counter name with `curl -s localhost:8081/actuator/prometheus | grep alerts` before writing a dashboard query. The Prometheus client library drops a `_created` part from counter names, so the name may differ from the guide.

**Dashboard panels** (`Trade Surveillance`, seven panels)

| Panel | Query idea |
| --- | --- |
| Request rate | `sum by (application) (rate(http_server_requests_seconds_count[1m]))` |
| Latency p95 | `histogram_quantile(0.95, sum by (le, application) (rate(http_server_requests_seconds_bucket[1m])))` |
| Alerts per minute | `sum by (rule) (increase(<alerts counter>[1m]))` |
| Duplicates and rejects | `sum(increase(alerts_duplicates_total[5m]))` and `sum(increase(orders_rejected_total[5m]))` |
| Detection latency p95 | `histogram_quantile(0.95, sum by (le) (rate(alert_detection_latency_seconds_bucket[5m])))` |
| Consumer lag | `max by (application) (kafka_consumer_fetch_manager_records_lag_max)` |
| JVM heap | `sum by (application) (jvm_memory_used_bytes{area="heap"})` |

## 3. Performance targets and load tests

Two load tests answer two different questions. The stream test asks how fast the pipeline can go before lag builds; the API test asks how the read path behaves under concurrent users.

| Test | Tool | Load shape | Pass criteria |
| --- | --- | --- | --- |
| Stream load | `scripts/stream-load.sh`, driving the simulator rate endpoint | Event rates 500, 2,000, 5,000 and 10,000 per second, with a spoofing scenario at each rate | Consumer lag stays near zero; detection latency p95 recorded |
| API load | k6, `load/api-load.js` | 30 seconds ramping to 20 virtual users, 1 minute to 50, 30 seconds down to 0 | `http_req_failed` rate below 1%; `http_req_duration` p(95) below 300 ms |

```mermaid
flowchart LR
    k6["k6<br/>20 to 50 virtual users"] -->|"GET /api/alerts?size=20"| gw["gateway :8080<br/>rate limit raised for the run"]
    gw --> acs["alert-case-service"]
    acs --> pg[("PostgreSQL")]
    sl["stream-load.sh"] -->|"POST /api/simulate/rate"| ing["ingestion-service"]
    ing --> kafka[["Kafka"]]
    kafka --> det["detection-service"]
    prom["Prometheus"] -.->|"lag, consumed rate, latency p95"| sl
```

The API test logs in once in `setup()` with the Keycloak password grant (the password comes from the `PASS` environment variable), then repeats `GET localhost:8080/api/alerts?size=20` through the gateway. The gateway's per-user rate limit would otherwise return 429s, so the limit is raised through `RATE_LIMIT_PER_SECOND` and `RATE_LIMIT_BURST` for the run.

The stream script reads three measures from Prometheus at each rate: consumer lag, consumed rate and detection-latency p95, then prints a Markdown table row for `docs/PERFORMANCE.md`.

`scripts/api-load.sh` wraps the k6 run, exports a summary to `load/summary.json` and prints the table row. That summary file contains a login token, so it is gitignored and must never be committed.

## 4. Measured results

The API load test passed every threshold: 95% of requests finished in 75 ms against a limit of 300 ms, with no failed requests.

| Measure | Result | Threshold |
| --- | --- | --- |
| Throughput | about 109 requests per second | n/a |
| Latency p50 | 26 ms | n/a |
| Latency p90 | 62.7 ms | n/a |
| Latency p95 | 75 ms | below 300 ms |
| Failed requests | 0% | below 1% |

Load shape: ramp to 20 virtual users, then 50, then down, hitting `GET /api/alerts?size=20` through the gateway.

**Stream load results are not recorded in this document yet.** Run `scripts/stream-load.sh` with the observability profile up and paste the table it prints into `docs/PERFORMANCE.md`; the rows to capture are events per second, consumer lag, consumed rate and detection latency p95 at 500, 2,000, 5,000 and 10,000 events per second. The Docker machine for these runs has 4 CPUs and 8 GB, so the numbers describe a laptop, not production.

| Events per second | Consumer lag | Consumed rate | Detection latency p95 |
| --- | --- | --- | --- |
| 500 | not recorded | not recorded | not recorded |
| 2,000 | not recorded | not recorded | not recorded |
| 5,000 | not recorded | not recorded | not recorded |
| 10,000 | not recorded | not recorded | not recorded |

**How to record.** `scripts/api-load.sh` runs k6 with `--summary-trend-stats="avg,med,p(90),p(95),p(99),max"` and prints a Markdown row. Record the machine, the date and the gateway rate-limit settings next to each result.

## 5. Test strategy

Tests are written in the same step as the code, and each layer tests the thing it is cheapest to test. Business rules are plain Java so they run in milliseconds; only the edges need real infrastructure.

| Layer | Tools | Examples |
| --- | --- | --- |
| Pure unit | JUnit 5, AssertJ | `OtrStateTest` (3), `SpoofStateTest` (4), `CaseStatusTest` (16 status pairs), `OrderValidatorTest`, `KeycloakRolesTest`, `JsonTest` |
| Mockito unit | Mockito, `SimpleMeterRegistry` | `AlertIngestServiceTest` (three paths: Redis hit, new alert, existing alert), `OrderPublisherTest`, `OrderControllerTest`, `SimulatorTest` |
| Topology | Kafka Streams `TopologyTestDriver` | `CancelRatioRuleTest` (2), `SpoofingRuleTest` (2) with hand-made timestamps inside one window |
| Repository slice | `@DataJpaTest`, `@DataMongoTest`, Testcontainers PostgreSQL and MongoDB | `AlertRepositoryTest` (2, including the unique-key violation), `AlertEvidenceRepositoryTest` (2, including the upsert), `AlertSpecsTest` (6 filters) |
| Web slice and security | MockMvc | `AlertControllerTest` (4), `SimulatorControllerTest` (analyst gets 403) |
| Integration (`*IT`, run by Failsafe) | Testcontainers Kafka, PostgreSQL, MongoDB, Redis; one shared `TestcontainersConfig` | `AlertPipelineIT` (same alert twice gives one row), `DeadLetterIT` (garbage reaches the DLT, a valid alert after it is stored), `CaseApiIT` (4: audit trail, role rules, exactly one 409 on concurrent updates), `OrderPublisherIntegrationTest` |
| UI | Vitest, lint, TypeScript build | Run in the CI `ui` job |
| Load | k6 and the stream script | See performance targets |

```mermaid
flowchart TB
    L["Load: k6, stream script"]
    I["Integration *IT: Testcontainers Kafka, PostgreSQL, MongoDB, Redis"]
    S["Slices: DataJpaTest, DataMongoTest, MockMvc, TopologyTestDriver"]
    U["Unit: JUnit 5, AssertJ, Mockito (fastest, most numerous)"]
    L --> I --> S --> U
```

**Conventions**

- Slow integration tests end in `IT`; Surefire runs `*Test`, Failsafe runs `*IT`.
- A Kafka container can need a longer start on a busy laptop, so `OrderPublisherIntegrationTest` uses `apache/kafka:4.0.0` with a 5-minute startup timeout. Stop the observability stack and local cluster before `mvn verify` on an 8 GB Docker machine.

## 6. Coverage and quality gates

The JaCoCo gate requires 70% line coverage in each module, and `mvn -B verify` fails if a module falls below it. The gate caught ingestion-service at 43% (47 of 108 counted lines); the missed lines were mostly in `Simulator`. Four unit-test classes closed the gap without Kafka: `OrderValidatorTest`, `OrderControllerTest`, `SimulatorControllerUnitTest` and `SimulatorTest`.

| Gate | Where | Fails the build when |
| --- | --- | --- |
| Compile and tests | CI `build` | Any unit or integration test fails |
| Coverage | CI `build`, JaCoCo | A module is under 70% line coverage |
| Lint and types | CI `ui` | ESLint or the TypeScript build reports an error |
| UI tests | CI `ui` | A Vitest test fails |
| Kubernetes YAML | CI `helm` | `helm lint` or kubeconform strict validation fails |
| Secrets | CI `scan`, gitleaks | A new secret appears in any commit |
| Image vulnerabilities | CI `scan`, Trivy | A fixable HIGH or CRITICAL finding exists |
| Dependencies | CI `scan`, npm audit | A high or critical advisory in production dependencies |

Tests that live in the wrong package can hide package-private methods: `Simulator.tick()` and `shutdown()` are package-private, so `SimulatorTest` must sit in the same package, `com.webworks.ingestion_service.simulator`.

## 7. Known gaps and next improvements

| Gap | Why it matters | Next step |
| --- | --- | --- |
| Stream-load numbers not recorded | The headline throughput claim has no number behind it | Run `scripts/stream-load.sh` and fill `docs/PERFORMANCE.md` |
| Counter name may differ from the guide | A dashboard panel on the wrong name shows no data | Check `/actuator/prometheus` and align the Alerts per minute query |
| Observability stack only in Compose | Kubernetes pods are not scraped | Add Prometheus and Grafana to the cluster, or use a managed service |
| No distributed tracing | A slow request cannot be followed across services beyond the correlation ID | Add OpenTelemetry tracing |
| Gateway actuator is public | Metrics are readable without a token | Separate management port that is not published |
| Live alert fan-out in memory | Two alert-case-service instances each reach only their own browsers | Fan out through a Kafka topic |
| Integration tests are heavy | Testcontainers can time out on a busy 8 GB Docker machine | Longer startup timeouts (done for Kafka), and stop unrelated containers before `mvn verify` |
| Load test numbers come from a laptop | Not representative of a cloud deployment | Repeat on GKE and record the machine type |
