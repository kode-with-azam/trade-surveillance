# Trade Surveillance — Security Design

*Last updated: 2026-12-09*

[Index](../README.md) · Previous: [Data and Contracts](03-data-and-contracts.md) · Next: [Deployment and CI/CD](05-deployment-and-cicd.md)

## 1. Security goals and trust boundaries

No request reaches business logic without a verified identity, no secret lives in the repository or an image, and every change to a case is attributable. Each boundary below has its own control, so one failure does not open everything.

| Boundary | Control |
| --- | --- |
| Browser to Keycloak | Authorization code flow with PKCE; the app never handles a password |
| Browser to gateway | JWT validated at the gateway, CORS limited to the UI origin, per-user rate limit |
| Gateway to services | The Authorization header is forwarded unchanged and each service validates the JWT again (defense in depth) |
| Service to data stores | Credentials supplied as environment variables from a Kubernetes Secret |
| Cluster to GCP | Workload Identity; no key files |
| CI/CD to GCP | Workload Identity Federation; no stored cloud keys |
| Source repository | Secret scanning, dependency and image scanning, branch rules |

```mermaid
flowchart LR
    user["Analyst or supervisor"]
    kc["Keycloak<br/>login page, signs JWTs"]
    gw["gateway<br/>JWT, CORS, rate limit"]
    svc["Services<br/>validate JWT again,<br/>role checks"]
    data[("PostgreSQL, MongoDB, Redis, Kafka")]
    k8s["Kubernetes Secret"]
    gcp["GCP Secret Manager"]
    gha["GitHub Actions"]

    user -->|"1. PKCE login"| kc
    user -->|"2. request + JWT"| gw
    gw -->|"3. same Authorization header"| svc
    svc -->|"4. env var credentials"| data
    k8s -.->|"secretKeyRef"| svc
    gcp -.->|"External Secrets + Workload Identity"| k8s
    gha -.->|"Workload Identity Federation, no stored key"| gcp
```

**Roles**

| Role | May do |
| --- | --- |
| ANALYST | Submit orders, read alerts, open and update cases, comment |
| SUPERVISOR | Everything an analyst can, plus close cases, assign cases to others, and run simulator scenarios |

## 2. Authentication and authorization

Keycloak 26 issues signed JWTs; every Spring service verifies them itself. Passwords are only ever typed into Keycloak's own login page.

| Element | Design |
| --- | --- |
| Realm | `trade`, imported from `infra/keycloak/realm-export.json` at first start |
| Browser client | `trade-ui`, public client using the authorization code flow with PKCE. The app creates a random verifier and sends only its hash to Keycloak |
| Roles | ANALYST and SUPERVISOR, mapped to Spring authorities `ROLE_ANALYST` and `ROLE_SUPERVISOR` by `KeycloakRoles` |
| Demo users | `analyst1` and `supervisor1`, for local use only; their passwords are demo values |
| Token lifetime | 5 minutes in the dev realm; the UI refreshes every 20 seconds when the token expires within 30 |
| Validation | Each service has an explicit `JwtDecoder` bean configured by `trade.security.issuer` and a key URL, supplied as settings so containers can fetch keys from `keycloak:8080` |
| Session | Stateless: Spring never creates an HTTP session, every request carries its token |
| Enforcement | `@PreAuthorize` on controllers and rules in `CaseService`; the UI hides screens, but the server enforces |
| Identity | The user name comes from the verified token (`preferred_username`), never from a request body |

`TradeSecurityConfig` also allows the ASYNC and ERROR dispatcher types, so a Server-Sent Events response can finish without being re-checked.

**Why validate twice.** The gateway rejects bad tokens before they cost a service anything. Each service validates again, so a service stays safe if it is reached directly or the gateway is misconfigured.

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (trade-ui)
    participant K as Keycloak (realm trade)
    participant G as gateway
    participant S as Service

    B->>B: create code verifier, hash it
    B->>K: authorize request with code challenge
    K->>B: login page, user types password into Keycloak only
    K->>B: authorization code
    B->>K: exchange code + verifier
    K->>B: access token (JWT, 5 minutes)
    B->>G: API call with Authorization: Bearer JWT
    G->>G: verify signature and issuer
    G->>S: forward, header unchanged
    S->>S: verify again, check role (PreAuthorize)
    S->>B: response
```

## 3. Gateway protections

The gateway is the one public address, so cross-cutting rules live there once instead of in every service.

| Protection | Design |
| --- | --- |
| JWT check | `GatewaySecurityConfig` validates the token against `trade.security.issuer` before any request is routed. Public paths are `/actuator/health/**` and `/actuator/prometheus` only |
| CORS | Allowed origin set by `trade.cors.allowed-origins`, exactly `http://localhost:5173` in development. `127.0.0.1` is a different origin and is refused |
| Rate limit | `RequestRateLimiter` token bucket in Redis, one bucket per user: `${RATE_LIMIT_PER_SECOND:20}` tokens per second, burst `${RATE_LIMIT_BURST:40}`. An empty bucket returns 429. The key resolver `userKeyResolver` picks the user from the token |
| Correlation ID | `CorrelationIdFilter` reuses an incoming `X-Correlation-Id` or creates one, passes it to the service and returns it to the caller |
| Header forwarding | The `Authorization` header goes to the services unchanged |
| Request size | Page size is capped at 100 (`spring.data.web.pageable.max-page-size`), and the simulator rate is limited to 0 to 50,000 events per second |

**Verified behaviours.** No token returns 401; a valid token returns 200 with the alert list; a preflight from the UI origin returns the matching `Access-Control-Allow-Origin`; a burst of calls returns several 429s.

The rate limit is configured through environment variables, so a load test can raise it without editing YAML.

**Known limitation.** The gateway's Prometheus endpoint is public so Prometheus can scrape it. In production the actuator would sit on a separate, unpublished management port.

## 4. Secrets management

Secrets live in a secret manager and reach the application at runtime. They are never stored in git or baked into an image. A `.env` file is a local convenience only.

| Environment | Where the secret lives | How it reaches the app |
| --- | --- | --- |
| Laptop | Demo values in Compose and `application.yaml` defaults; a gitignored `.env` for anything personal | Environment variables or Spring placeholders |
| kind | Kubernetes Secret `trade-secrets` (`postgres-password`, `keycloak-admin-password`), created by `kubectl create secret` | `secretKeyRef` into the pod |
| GKE | GCP Secret Manager secret `trade-postgres-password` | External Secrets Operator, authenticated with Workload Identity, copies it into a Kubernetes Secret, which a pod reads as `SPRING_DATASOURCE_PASSWORD` |

```mermaid
flowchart LR
    sm["GCP Secret Manager<br/>trade-postgres-password"]
    eso["External Secrets Operator"]
    ks["Kubernetes Secret"]
    env["Pod env var<br/>SPRING_DATASOURCE_PASSWORD"]
    spring["Spring datasource"]
    sm --> eso --> ks --> env --> spring
    wi["Workload Identity<br/>no key file anywhere"] -.-> eso
```

**Rotation.** Add a new secret version, let External Secrets refresh (hourly is typical), restart the pods, then destroy the old version. Destroyed versions cost nothing.

**Cost.** At the time of writing, Secret Manager charges about $0.06 per active version per month after 6 free versions, and $0.03 per 10,000 access operations after 10,000 free. One secret read hourly stays inside the free tier. Check the [Secret Manager pricing page](https://cloud.google.com/secret-manager/pricing) before relying on the figures.

**Rules**

- The Keycloak realm file holds demo users only. Real credentials never go in it.
- Any file that can contain a token, such as the k6 summary export, is gitignored.
- A password that has appeared in git history is treated as burned: rotate it everywhere it was used, then add a scanner rule so it cannot return. History is not rewritten.

## 5. Supply chain and pipeline security

Every push and pull request runs four independent checks, and no stored cloud key exists to steal.

| Control | What it does | Settings that matter |
| --- | --- | --- |
| gitleaks | Scans every commit for secrets | Runs with full history (`fetch-depth: 0`), so old commits are scanned too. `.gitleaksignore` lists known false positives, each with a comment |
| Trivy | Scans a built service image for known vulnerabilities | Severity CRITICAL and HIGH, `ignore-unfixed: true`, `exit-code: 1` so findings fail the build. The action is pinned by commit SHA (v0.36.0), because tags were republished after a supply-chain incident |
| npm audit | Checks UI dependencies | `--omit=dev --audit-level=high` |
| Dependabot | Weekly update PRs for Maven, npm, Docker and GitHub Actions | Minor and patch updates are grouped, at most 3 open PRs per ecosystem, node major bumps ignored |
| Workflow permissions | The automatic token can only read the repository | `permissions: contents: read` |
| Branch ruleset | Protects `main` on a public repository | Require a pull request and passing CI, block force-push and deletion |
| Workload Identity Federation | CD authenticates to GCP with a short-lived token | No JSON key stored in GitHub |
| Base image patching | The runner stage upgrades the glibc packages flagged by Trivy before the app is copied in | `apt-get install --only-upgrade libc6 libc-bin libc-gconv-modules-extra locales` in each service Dockerfile |

**Findings handled so far**

- Two expired 5-minute development JWTs were found in committed files (`LEARNING.md` and a k6 summary export). They are not passwords. The files were removed from tracking, `load/summary.json` is gitignored, and both findings are listed in `.gitleaksignore`.
- Trivy reported HIGH vulnerabilities in `lz4-java` and `snappy-java`; both are pinned to fixed versions (ADR-12).
- An old demo database password was found in git history. It is treated as burned and rotated wherever it was used.
- Trivy reported 4 HIGH findings in the Ubuntu base layer of the service image (one glibc CVE in `libc6`, `libc-bin`, `libc-gconv-modules-extra` and `locales`). The base image is pinned and does not pick up patches on its own, so each service Dockerfile now upgrades those packages in the runner stage.

```mermaid
flowchart LR
    push["push or pull request"] --> gl["gitleaks<br/>full history"]
    push --> tv["Trivy<br/>service image, HIGH and CRITICAL"]
    push --> na["npm audit<br/>high and above"]
    push --> bd["build<br/>tests + 70% coverage"]
    gl --> gate{"all green?"}
    tv --> gate
    na --> gate
    bd --> gate
    gate -->|"yes"| merge["merge allowed"]
    gate -->|"no"| fix["fix, then re-run"]
    dep["Dependabot<br/>weekly PRs"] --> push
```

## 6. Threat model

The table lists what could go wrong, what stops it, and what is still open.

| Threat | Mitigation | Residual risk |
| --- | --- | --- |
| Anonymous caller reaches an API | JWT required on every route at the gateway and again in each service | None known for API routes; actuator health and Prometheus are public by design |
| Analyst performs a supervisor action (close a case, run the simulator) | Server-side role checks in `CaseService` and `@PreAuthorize` | UI hiding screens is only cosmetic, so the server is the control |
| Forged or tampered token | Signature verified against Keycloak's key set; issuer must match | A wrong issuer setting makes every call return 401, which fails safe |
| Stolen token | Short 5-minute lifetime, refreshed by the UI | Anyone holding a live token can act for up to 5 minutes |
| Client flood or abuse | Per-user token bucket in the gateway, page size capped at 100 | A Redis outage weakens limiting |
| Duplicate or replayed alert | Deterministic key and unique constraint | None for correctness; metric shows volume |
| Lost update on a case | Optimistic locking returns 409 | Conflicting user must reload |
| Tampering with audit history | `case_event` rows are only ever inserted, in the same transaction as the change | A database administrator could still edit rows; no external log shipping yet |
| Secret committed to git | gitleaks over full history in CI; secrets in Secret Manager | A secret already in history stays there until rotated |
| Vulnerable dependency or image | Trivy and npm audit fail the build; Dependabot proposes updates | A new advisory can appear between scans |
| Compromised CI action | Actions pinned by SHA where it matters; `contents: read` token | Other actions still use version tags |
| Stolen cloud credentials | Workload Identity and Workload Identity Federation: no key files | Misconfigured bindings could over-grant access |
| Unencrypted traffic | Not addressed in the local demo | Production needs HTTPS ingress and TLS to the data stores |
| Live alerts leak to the wrong user | The stream endpoint needs ANALYST or SUPERVISOR | All connected users see all alerts; there is no per-desk filtering |

## 7. Security checklist and lessons learned

The design controls are in place; five items need a person to confirm they were applied in the repository and the cloud account.

| Control | Status |
| --- | --- |
| JWT validated at gateway and in every service | In place |
| Role checks on the server | In place |
| Optimistic locking and audit trail | In place |
| gitleaks, Trivy, npm audit in CI | In place |
| Vulnerable `lz4-java` and `snappy-java` pinned | In place |
| Trivy action pinned by SHA | In place |
| Dependabot configured | In place |
| glibc upgrade in the runner stage of the `alert-case-service` Dockerfile | In place |
| Same glibc upgrade in the `gateway`, `ingestion-service` and `detection-service` Dockerfiles | To confirm |
| `.gitleaksignore` entries, `load/summary.json` gitignored, token removed from `LEARNING.md` | To confirm |
| Branch ruleset on `main` (pull request and passing CI required, no force-push) | To confirm |
| Old demo database password rotated, and its GCP secret version destroyed if it was stored there | To confirm |
| Old password checked for reuse elsewhere | To confirm |

**Lessons learned**

- Scanners find what humans forget: a development token pasted into a notes file and another inside a test-tool export were both caught by gitleaks. Export files from load tools can contain credentials, so gitignore them.
- A password removed from the latest commit is still in git history. Rotate it, and do not rewrite a public history for a demo credential.
- Action tags can be republished after an incident. Pin security-sensitive actions by commit SHA.
- A strict gate is only useful if the build can recover quickly: a failing `main` also fails every Dependabot PR, so fix `main` first.
- A pinned base image stops moving. New OS-level CVEs then fail the scan until the Dockerfile upgrades the affected packages or the pin is refreshed.
- Secrets belong in a secret manager at runtime; a `.env` file is for local use and must be in `.gitignore`.
