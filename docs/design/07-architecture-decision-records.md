# Trade Surveillance — Architecture Decision Records

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [Observability, Performance and Tests](06-observability-performance-tests.md)

## 1. Decision index

Each record states the context, the decision, and what it costs. All twelve are accepted. The numbers ADR-01 to ADR-12 belong to this document; the repository's own `docs/adr/` files use their own numbering.

| ID | Decision | Main trade-off accepted |
| --- | --- | --- |
| ADR-01 | One monorepo with a Maven parent | Every change builds together; one repository to clone and tag |
| ADR-02 | Kafka Streams for detection | Rules run inside normal Spring apps, but need partition-aware design |
| ADR-03 | Key every order by traderId | One trader's events stay ordered; a very busy trader makes a hot partition |
| ADR-04 | Java 21 and Spring Boot 4.1 | Newest stack and Jackson 3; fewer tutorials and some renamed packages |
| ADR-05 | Idempotent alert ingest | Duplicates are tolerated and absorbed, not prevented |
| ADR-06 | Unique database key plus Redis shortcut | Redis can be stale or empty; the database always decides |
| ADR-07 | MongoDB for alert evidence | A second store with no shared transaction with PostgreSQL |
| ADR-08 | Explicit JwtDecoder in every service | Same checks repeated, so a service is safe even if reached directly |
| ADR-09 | Per-user rate limit in the gateway, kept in Redis | A Redis outage affects limiting |
| ADR-10 | Dead-letter topic for poison messages | Bad alerts need a person to inspect them |
| ADR-11 | Manual CD with Workload Identity Federation | Deploys are deliberate, not automatic; no stored cloud keys |
| ADR-12 | Dependency overrides for known CVEs | The build pins versions that Spring Boot would not choose |

```mermaid
flowchart LR
    subgraph found["Foundations"]
        a1["ADR-01 monorepo"]
        a4["ADR-04 Java 21, Boot 4.1"]
    end
    subgraph stream["Streaming"]
        a2["ADR-02 Kafka Streams"]
        a3["ADR-03 key by traderId"]
        a10["ADR-10 dead-letter topic"]
    end
    subgraph data["Data and identity"]
        a5["ADR-05 idempotent ingest"]
        a6["ADR-06 unique key + Redis"]
        a7["ADR-07 MongoDB evidence"]
        a8["ADR-08 JwtDecoder per service"]
    end
    subgraph edge["Edge and delivery"]
        a9["ADR-09 gateway rate limit"]
        a11["ADR-11 manual CD, WIF"]
        a12["ADR-12 CVE overrides"]
    end
    a2 --> a3
    a2 --> a5
    a5 --> a6
    a5 --> a7
    a5 --> a10
    a4 --> a12
    a1 --> a11
    a8 --> a9
```

## 2. ADR-01 to ADR-04: foundations

### ADR-01: One monorepo with a Maven parent

*Status: accepted*

- **Context:** Four services, a UI and two shared libraries change together, and one person builds and deploys them.
- **Decision:** One Git repository, one parent POM listing every module, one CI workflow.
- **Consequences:** A single `mvn -B verify` builds and tests everything and a shared-library change is tested against all users at once. The cost is that every pull request builds the lot, and services cannot be versioned independently.

### ADR-02: Kafka Streams for detection

*Status: accepted*

- **Context:** Rules need memory across many events, such as cancels per trader per minute, and must survive restarts.
- **Decision:** Run the rules as a Kafka Streams topology inside a normal Spring Boot app. State lives in local RocksDB stores backed up to hidden changelog topics.
- **Consequences:** No separate cluster such as Flink or Spark to run, and a restarted instance rebuilds its state from the changelog. The cost is that rules must be designed around partitions, windows and repartitioning, and the `application-id` can never change once data exists.

### ADR-03: Key every order by traderId

*Status: accepted*

- **Context:** Per-trader windows need all of one trader's events in order.
- **Decision:** `ingestion-service` keys every message by `traderId`, so a trader's events always land on one partition. Spoofing re-keys by `traderId|symbol` inside the topology because it must be judged per trader and symbol.
- **Consequences:** Ordering and per-trader state are correct. A very busy trader would make a hot partition, and the re-key adds an internal repartition topic.

### ADR-04: Java 21 and Spring Boot 4.1

*Status: accepted*

- **Context:** The project should showcase the current platform, not a version already in decline.
- **Decision:** Java 21, Spring Boot 4.1.x (Framework 7, Hibernate 7) and Jackson 3.
- **Consequences:** Modern language features such as records and switch expressions, and a stack that stays supported. Some packages were renamed (for example Jackson now lives under `tools.jackson`), and many tutorials still show older versions.

## 3. ADR-05 to ADR-08: data and identity

### ADR-05: Idempotent alert ingest

*Status: accepted*

- **Context:** Kafka delivers at least once, so the same alert can arrive twice after a crash, a rebalance or a replay. Streaming topologies can also emit the same window result more than once.
- **Decision:** Accept duplicates and make the consumer idempotent. Each alert has a deterministic `alertKey` (SHA-256 of rule, trader, symbol and window start), and `AlertIngestService.handle` is safe to repeat.
- **Consequences:** No exactly-once machinery is needed, and every crash point ends with the alert stored once. The cost is that every consumer of alerts must follow the same rule, and a duplicate counter (`alerts_duplicates_total`) must be watched.

### ADR-06: Unique database key plus a Redis shortcut

*Status: accepted*

- **Context:** Checking PostgreSQL for every duplicate is wasteful, but a cache alone can be wrong.
- **Decision:** The unique `alert_key` column is the truth. Redis holds `alert:dedupe:<alertKey>` for one hour as a fast pre-check, written only after the transaction commits.
- **Consequences:** If the transaction fails, no marker exists, so the retry is not skipped. If Redis is empty or down, correctness is unaffected; only speed is. If two copies race, the second insert fails the constraint and the retry takes the existing-row path.

### ADR-07: MongoDB for alert evidence

*Status: accepted*

- **Context:** Each rule produces evidence of a different shape: two counts for cancel ratio, a list of order events for spoofing.
- **Decision:** Store evidence as a document in MongoDB with `_id` equal to the alert id, so a repeated save replaces the document.
- **Consequences:** A new rule needs no table or migration. The write is outside the PostgreSQL transaction, so a crash between the two is repaired by redelivery. A transactional outbox would close the gap fully and is listed as future work.

### ADR-08: Explicit JwtDecoder in every service

*Status: accepted*

- **Context:** The gateway checks the token, but services can also be reached inside the network.
- **Decision:** Every service validates the JWT itself with an explicit decoder, using one shared configuration in `libs/trade-security`. The issuer and key URL are settings.
- **Consequences:** Defense in depth: a service stays safe if the gateway is bypassed or misconfigured. The cost is repeated validation work and the need to keep the issuer identical everywhere, since a mismatch makes every call return 401.

## 4. ADR-09 to ADR-12: edge, failure and delivery

### ADR-09: Per-user rate limit in the gateway, kept in Redis

*Status: accepted*

- **Context:** One misbehaving user or script should not exhaust the services.
- **Decision:** Spring Cloud Gateway's `RequestRateLimiter` keeps a token bucket per user in Redis, keyed by a `userKeyResolver` bean. Defaults are 20 requests per second with a burst of 40, set through environment variables.
- **Consequences:** One place enforces fairness, and a load test can raise the limit without a code change. A Redis outage affects limiting, and a live stream counts as one request, not one per event.

### ADR-10: Dead-letter topic for poison messages

*Status: accepted*

- **Context:** One message that always fails would be retried forever and block every message behind it in that partition.
- **Decision:** A `DefaultErrorHandler` retries three times, one second apart, then a `DeadLetterPublishingRecoverer` moves the message to `alerts.raw.DLT`. Garbage JSON (`JacksonException`) is classified non-retryable and goes straight there. The DLT has the same 3 partitions as `alerts.raw`.
- **Consequences:** The pipeline keeps moving and the bad message is kept for a person to inspect. Nothing reprocesses the DLT automatically, so someone must look at it.

### ADR-11: Manual CD with Workload Identity Federation

*Status: accepted*

- **Context:** A running GKE cluster costs money, and long-lived cloud keys in GitHub are a leak risk.
- **Decision:** `cd.yml` runs only on manual `workflow_dispatch`. It authenticates with Workload Identity Federation, pushes images to Artifact Registry and deploys with Helm.
- **Consequences:** Deploys are deliberate and no cloud key is stored. After teardown, the workflow fails until the registry and cluster are recreated, which is expected.

### ADR-12: Dependency overrides for known vulnerabilities

*Status: accepted*

- **Context:** Trivy reported HIGH vulnerabilities in transitive dependencies `lz4-java` and `snappy-java` that Spring Boot's own version management had not yet updated.
- **Decision:** Pin `at.yawk.lz4:lz4-java` 1.11.4 and `org.xerial.snappy:snappy-java` 1.1.10.9 in the root `dependencyManagement` block, and confirm with `mvn dependency:tree`.
- **Consequences:** The scan passes with `ignore-unfixed` still on. The pins must be reviewed when Spring Boot is upgraded, or they may hold back a newer managed version.

## 5. Related operational note

The same pattern appears at the operating-system layer. The service images use a pinned `eclipse-temurin:21-jre` base, and a fixable glibc finding (reported as `CVE-2026-136270` by Trivy, affecting `libc6`, `libc-bin`, `libc-gconv-modules-extra` and `locales`) failed the scan. The fix is not a new ADR; it is the same rule as ADR-12 applied to the base image: upgrade the affected packages in the runner stage of each Dockerfile, keep `ignore-unfixed` on, and review the step when the base image is refreshed.
