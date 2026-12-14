# Architecture and engineering decisions

Sparkcube Labs | AI-assisted API Quality Engineering · baseline: 14 December 2026

[Project case study](CASE-STUDY.md) · [Verification evidence](VERIFICATION.md) · [Performance](PERFORMANCE.md) · [MCP security](MCP-SECURITY.md)

## System context

![Detailed local engineering components and the four hosted CI job groups](diagrams/engineering-architecture.svg)

*All 303 configured CI tests passed in hosted workflow #9 on 14 December 2026 (39 s total). The detailed call graph below defines the individual interfaces.*

```mermaid
flowchart LR
  Human[Engineer] --> Client[VS Code + Cline]
  subgraph Local[Local workstation]
    Client -->|Inference| LLM[Ollama]
    Client -->|STDIO| MCP[Read-only MCP]
    MCP -->|Static metadata| Definitions[Git-native YAML and OpenAPI]
    MCP -->|Historical summaries| Evidence[Local reports]
    MCP -->|Fixed loopback GETs| Exporter[Python exporter]
    MCP -->|Health and targets| Prom[Prometheus]
    MCP -->|Database health| Grafana[Grafana]
    Tests[Postman CLI and Playwright] -->|Approved live requests| LLM
    Tests -->|Reports| Evidence
    Exporter -->|Metadata GETs| LLM
    Exporter -->|Numeric snapshots| Evidence
    Prom -->|Scrape| Exporter
    Grafana -->|Queries| Prom
  end
  subgraph Hosted[Hosted CI]
    CI[GitHub Actions] --> Offline[Offline contracts and Python tests]
    CI --> Mock[Synthetic HTTP tests]
    CI --> MCPTests[MCP unit and protocol tests]
    CI --> Lint[Postman lint]
  end
  Definitions -->|Committed source and fixtures| CI
```

Arrows indicate logical calls or data flows, not a network deployment diagram. The hosted runner uses a checkout of source and fixtures. It does not access the local reports or workstation services. Package installation and hosted Git/CI remain external trust boundaries.

## Test execution and evidence lifecycle

```mermaid
flowchart TD
  Change[Reviewed source change] --> CI[Hosted quality gates]
  CI --> Offline[109 offline contracts + 44 Python tests]
  CI --> Mock[35 synthetic HTTP tests]
  CI --> MCP[115 MCP tests]
  CI --> Lint[Strict Postman lint]
  Change --> Local[Local default Playwright suite]
  Local --> JSON[Optional captured JSON report]
  Approval[Explicit local opt-in] --> Inference[4 inference cases or 2 benchmark cases]
  Inference --> Bench[Numeric benchmark reports]
  JSON --> Reader[MCP evidence projection]
  Bench --> Reader
  Bench --> Exporter[Metrics exporter]
  Exporter --> Prom[Prometheus]
  Prom --> Grafana[Grafana dashboard]
```

The local default suite includes the 109 offline cases and 34 live API cases. Inference and performance are separate opt-in profiles, not additional steps that run automatically after every change. The MCP server reads stored evidence; it does not run the test suites.

## Decision records (retrospective)

| Decision | Alternative considered | Benefit | Cost / remaining risk |
| --- | --- | --- | --- |
| Versioned local Postman resources | Cloud-first collection management | Git review and local reproducibility | Cloud sharing and discovery intentionally limited |
| Consumer contract with Ajv | Assertions only | Explicit schema expectations and negative fixtures | Contract maintenance; not exhaustive upstream conformance |
| Native HTTP simulator | Live Ollama for every CI test | Deterministic errors and stream fixtures | Synthetic behavior is not real inference quality |
| Bounded opt-in inference and performance | Always-on inference in CI | Predictable feedback and resource usage | Hardware-dependent tests require local execution |
| Separate MCP npm project | Add dependencies to Playwright | Isolation of test tooling and dependency locks | Additional package maintenance |
| Read-only custom STDIO interface | Broad cloud MCP integration | Approved local evidence without Postman API keys | Narrow scope, user-account process privileges |
| Rootless persistent monitoring | Manual terminal processes | Login lifecycle, retained metrics and controlled readiness | No claim of pre-login or logout availability |
| Isolated cold-restore rehearsal | Direct restore into live volumes | Verifies content and database integrity without overwriting live data | Application-level restore still unverified |

These are retrospective summaries of the implemented choices, not a claim that every alternative was experimentally benchmarked.

## Boundaries

- The AI assistant is not an authorization system; MCP annotations are descriptive. See [MCP security](MCP-SECURITY.md).
- A historical report is a dated observation, not current repository health or authenticated provenance.
- The default test suite is non-inference; metadata checks do not prove text generation quality.
- Local loopback binding and rootless containers reduce exposure but do not constitute a complete sandbox.
- The monitoring lifecycle follows graphical login; backup verification does not establish a disaster recovery RTO/RPO.
