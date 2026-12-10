# Trade Surveillance Platform — Design Documents

*Last updated: 2026-12-09*

These documents describe how the platform is built, why it is built that way, and how it is run. They are written in Markdown with [Mermaid](https://mermaid.js.org/) diagrams, which GitHub renders directly in the browser.

| # | Document | What it answers |
| --- | --- | --- |
| 1 | [High-Level Design](design/01-high-level-design.md) | What does the system do, what are its parts, and what are the trade-offs? |
| 2 | [Low-Level Design](design/02-low-level-design.md) | How does each service work inside? |
| 3 | [Data and Contracts](design/03-data-and-contracts.md) | What are the tables, topics, events and API endpoints? |
| 4 | [Security Design](design/04-security-design.md) | Who can do what, where do secrets live, what could go wrong? |
| 5 | [Deployment and CI/CD Design](design/05-deployment-and-cicd.md) | How is it built, scanned, packaged, deployed and rolled back? |
| 6 | [Observability, Performance and Test Strategy](design/06-observability-performance-tests.md) | How do we know it is healthy, fast and correct? |
| 7 | [Architecture Decision Records](design/07-architecture-decision-records.md) | Why were the main choices made, and what do they cost? |

## Reading order

Start with the High-Level Design. Then read the Low-Level Design and Data and Contracts for the code and its contracts. The Security, Deployment and Observability documents cover how the system is protected, shipped and watched. The ADRs explain the reasoning behind the choices.

## Diagram index

| Diagram | Where |
| --- | --- |
| System context and container architecture, alert sequence | High-Level Design |
| Idempotent ingest sequence, case status states, gateway request path | Low-Level Design |
| Entity-relationship diagram, Kafka topic flow | Data and Contracts |
| Trust boundaries, PKCE login sequence, secret delivery, pipeline checks | Security Design |
| Environments, Kubernetes layout, CI and CD pipelines | Deployment and CI/CD Design |
| Observability flow, load-test flow, test layers | Observability, Performance and Test Strategy |
| Decision map | Architecture Decision Records |

## Open items recorded in these documents

- Stream-load results are not recorded yet (Observability document, section 4).
- The alert counter may be exposed as `alerts_total` or `alerts_created_total`; check `/actuator/prometheus` (Observability document, section 2).
- Several security checks are marked "To confirm" (Security document, section 7).
- The glibc upgrade step must be present in all four service Dockerfiles (Deployment document, section 2).
- Kafka retention and replication values are broker defaults and are not documented here.
