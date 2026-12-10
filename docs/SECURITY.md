# Security

*Last updated: 2026-12-09*

This is the security pass for the Trade Surveillance Platform: the checklist from build-guide step 8.6 with a result for each item, the access rules for every endpoint, and the limits I know about. The full design is in [Security Design](design/04-security-design.md).

**How to read the Result column**

- **Verified** means I have seen the evidence named in the Evidence column.
- **To verify** means the control is designed and configured, but the check has not been run and recorded yet. The command to run is in section 2.

## 1. Checklist

| # | Item | How it is checked | Result | Evidence |
| --- | --- | --- | --- | --- |
| 1 | No passwords or tokens in Git history | The gitleaks job in CI | Verified, with two known exceptions | CI run of 2026-12-09: "No leaks detected". Two expired 5-minute dev JWTs (in `LEARNING.md` and a k6 export) are listed in `.gitleaksignore`. An old demo database password in history is treated as burned and must be rotated (see section 4) |
| 2 | Keycloak admin password is not the default anywhere deployed | GKE uses Secret Manager; `admin/admin` appears only in the local Compose file | To verify | Design: Kubernetes Secret `trade-secrets` holds `keycloak-admin-password`; GKE database password comes from Secret Manager (`trade-postgres-password`). Run check 2.1 |
| 3 | CORS lists only the UI origin | `trade.cors.allowed-origins` in the gateway | Verified | Allowed origin is exactly `http://localhost:5173`; a preflight from that origin returns the matching `Access-Control-Allow-Origin`; `127.0.0.1` is refused |
| 4 | Every endpoint has a role rule | Call each endpoint with no token, an analyst token and a supervisor token | To verify | Expected results are in section 3; unit and integration tests cover the main rules (`SimulatorControllerTest`, `CaseApiIT`, `GatewayIT`). Run check 2.2 |
| 5 | Error responses leak no stack traces | Trigger a 400 and a 404; the body is a Problem Detail only | To verify | Design: `ApiExceptionHandler` returns RFC 7807 bodies and there is no catch-all `Exception` handler. Run check 2.3 |
| 6 | Actuator is limited | Only health, info and prometheus exposed; the gateway routes only `/api/**` | To verify | Run check 2.4 |
| 7 | Known limitation: gateway Prometheus endpoint | The gateway's own `/actuator/prometheus` is reachable on port 8080 | Accepted and documented | Production would move the actuator to a separate, unpublished `management.server.port` |
| 8 | Password grant | `directAccessGrantsEnabled` exists for tests and k6 | Accepted and documented | Production would turn it off, leaving only the authorization code flow with PKCE |

## 2. How to run the checks

Run these from Git Bash with the platform up (Compose or local services). Each block says what it proves.

### 2.1 Admin passwords are not defaults (item 2)

Search the repo for the default admin password and see where it appears:

```bash
git grep -n -i "admin/admin\|KEYCLOAK_ADMIN_PASSWORD\|keycloak-admin-password" -- . ':!docs'
```

This lists every file that mentions the default or the secret name. The default should appear only in the local Compose file. On a cluster, confirm the secret exists without printing its value:

```bash
kubectl describe secret trade-secrets -n trade
```

This prints the key names stored in the secret, such as `keycloak-admin-password` and `postgres-password`, with their sizes in bytes. It never prints the values.

### 2.2 Endpoint access matrix (item 4)

First get one token for each role. `scripts/token.sh` puts a token in `$TOKEN`; use the demo passwords from your local Keycloak realm:

```bash
source scripts/token.sh analyst1 <analyst-password>;       A=$TOKEN
source scripts/token.sh supervisor1 <supervisor-password>; S=$TOKEN
```

Tokens last 5 minutes, so run the next step soon after. This function calls one endpoint three times (no token, analyst, supervisor) and prints the HTTP status code of each:

```bash
check() {
  for who in "none:" "analyst:$A" "supervisor:$S"; do
    name=${who%%:*}; tok=${who#*:}
    code=$(curl -s -o /dev/null -w '%{http_code}' -X "$1" ${tok:+-H "Authorization: Bearer $tok"} "localhost:8080$2")
    echo "$1 $2   $name -> $code"
  done
}
check GET  /api/alerts
check GET  /api/cases
check POST "/api/simulate/rate?eventsPerSecond=20"
```

The last call sets the simulator to 20 events per second, which is the normal default, so it is safe to repeat. Compare the output with the expected codes in section 3, and write the real codes into the Result column or into a short note under this heading. Do not use `cancel-storm` for this check, because it sends 82 events and creates alerts.

### 2.3 No stack traces (item 5)

```bash
curl -s -H "Authorization: Bearer $A" "localhost:8080/api/alerts/00000000-0000-0000-0000-000000000000"
curl -s -X POST -H "Authorization: Bearer $A" -H "Content-Type: application/json" -d '{"side":"HOLD"}' localhost:8080/api/orders
```

The first asks for an alert that does not exist and should return a 404 Problem Detail. The second sends a bad order and should return a 400 Problem Detail. Both bodies should contain only `type`, `title`, `status` and `detail`, and no Java class names or stack lines.

### 2.4 Actuator and routes (item 6)

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/actuator/health
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/actuator/prometheus
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/actuator/env
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/actuator/beans
```

Expect 200 for `health` and `prometheus` (public by design), and 401 or 404 for `env` and `beans`, which must not be exposed. The gateway also forwards only `/api/alerts/**`, `/api/cases/**`, `/api/stream/**`, `/api/simulate/**` and `/api/orders/**`.

## 3. Endpoint access matrix (expected results)

"Expected" is what the design says should happen; `2xx` means any success code, because the exact one is not recorded in the design.  Section 2.2 is how to confirm it.

| Endpoint | No token | ANALYST | SUPERVISOR |
| --- | --- | --- | --- |
| `GET /api/alerts`, `GET /api/alerts/{id}` | 401 | 200 | 200 |
| `GET /api/stream/alerts` | 401 | 200 (stream) | 200 (stream) |
| `POST /api/cases` | 401 | 2xx | 2xx |
| `GET /api/cases`, `GET /api/cases/{id}`, `GET /api/cases/{id}/events` | 401 | 200 | 200 |
| `PATCH /api/cases/{id}` (status, priority, assign to self) | 401 | 2xx | 2xx |
| `PATCH /api/cases/{id}` (close, or assign to someone else) | 401 | 403 | 2xx |
| `PATCH /api/cases/{id}` with a stale version | 401 | 409 | 409 |
| `POST /api/cases/{id}/comments` | 401 | 2xx | 2xx |
| `POST /api/orders` | 401 | 202, or 422 for an invalid order | 202, or 422 |
| `POST /api/simulate/cancel-storm`, `/spoofing`, `/rate` | 401 | 403 | 2xx |
| Any route above when the client is over the rate limit | 429 | 429 | 429 |
| `/actuator/health/**`, `/actuator/prometheus` (gateway) | 200 | 200 | 200 |

Rules behind the matrix:

- The gateway validates the JWT first, and every service validates it again.
- Role checks are enforced on the server with `@PreAuthorize` and in `CaseService`. The UI hides screens, but that is cosmetic.
- The acting user's name always comes from the verified token (`preferred_username`), never from a request body.

## 4. Open actions

These need a person with access to the repository and the cloud account. Tick them off here as you do them.

| Action | Why | Done |
| --- | --- | --- |
| Rotate or disable the old demo database password found in git history, and destroy its Secret Manager version if it was stored there | A password in history is public even after deletion from the latest commit | ☐ |
| Check that old password is not reused anywhere else | Reuse turns one leak into several | ☐ |
| Confirm the `main` branch ruleset: pull request and passing CI required, force-push and deletion blocked | Stops unreviewed or broken changes reaching `main` | ☐ |
| Confirm `.gitleaksignore` entries, the `load/summary.json` gitignore line and the token removed from `LEARNING.md` | Keeps the scanner clean and stops the k6 export being committed | ☐ |
| Confirm the glibc upgrade line is in all four service Dockerfiles | Clears the Trivy HIGH finding on the pinned Ubuntu base image | ☐ |
| Run checks 2.1 to 2.4 and record the real results in section 1 | Turns "To verify" into "Verified" | ☐ |

## 5. Controls in place

| Area | Control |
| --- | --- |
| Identity | Keycloak 26, authorization code flow with PKCE, 5-minute tokens refreshed by the UI |
| Transport between layers | JWT forwarded unchanged from gateway to services and validated again (defense in depth) |
| Abuse protection | Per-user token bucket in the gateway (default 20 requests per second, burst 40), page size capped at 100 |
| Concurrency and audit | Optimistic locking returns 409 on stale updates; every case change writes an insert-only `case_event` row in the same transaction |
| Secrets | Secret Manager to External Secrets to Kubernetes Secret to environment variable, using Workload Identity; no key files and no secrets in images |
| CI/CD | gitleaks on full history, Trivy image scan (action pinned by SHA), `npm audit`, Dependabot, `contents: read` workflow token, Workload Identity Federation for deploys |
| Dependencies | Vulnerable `lz4-java` and `snappy-java` pinned to fixed versions |
| Base image | The runner stage upgrades the affected glibc packages, because the base image is pinned and does not pick up OS patches on its own |

## 6. Known limitations

- The gateway's `/actuator/prometheus` is public so Prometheus can scrape it. Production would use a separate management port.
- The direct password grant is enabled in the dev realm for tests and k6.
- There is no HTTPS ingress and no TLS between components in the demo.
- All connected users see all alerts; there is no per-desk filtering.
- The audit table is insert-only by convention; a database administrator could still edit rows, and there is no external log shipping.
- Distributed tracing is not implemented.
- The data stores in the cluster run as single replicas on temporary disk.

## 7. Reporting a security problem

This is a portfolio project, not a supported product, but reports are welcome. Please do not open a public issue for a vulnerability. Use GitHub's private vulnerability reporting on this repository (Security tab, "Report a vulnerability"), which must be switched on under Settings, Code security.
