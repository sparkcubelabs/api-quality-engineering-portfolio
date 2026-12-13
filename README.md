# Sparkcube Labs — AI-assisted API Quality Engineering

A personal engineering case study in **software quality, local AI integration, performance and reliability**. The project tests a local LLM HTTP API and exposes narrowly scoped engineering evidence to an AI coding assistant via a custom Model Context Protocol (MCP) server.

## Results at a glance

Recorded baseline: **13 December 2026**.

| Engineering result | Recorded evidence |
| --- | ---: |
| Distinct automated tests | 341 |
| CI-compatible inventory | 303 (88.9%) |
| Latest observed hosted workflow | Passed in 35 s (295 configured tests at that baseline) |
| Custom read-only MCP tools | 8 |
| MCP unit, security and protocol tests | 115 |
| Grafana dashboard panels / direct query checks | 28 / 28 passed |
| Postman smoke assertions | 23 passed |

The eight additional dashboard tests passed locally after the last hosted run; hosted acceptance of the expanded inventory is pending. Counts are not code coverage. Manual query checks, benchmark cases and Postman assertions are counted separately.

## Explore the project

| Document | What it demonstrates |
| --- | --- |
| [Engineering case study](CASE-STUDY.md) | Problem, solution, architecture and outcomes |
| [Architecture and decisions](ARCHITECTURE.md) | System boundaries, test isolation and design trade-offs |
| [Verification and CI](VERIFICATION.md) | Test strategy, evidence and reproducible feedback |
| [Performance engineering](PERFORMANCE.md) | HTTP latency and throughput; streaming inference and caching |
| [MCP development and security](MCP-SECURITY.md) | Tool contracts, validation, negative tests and residual risks |
| [Observability](OBSERVABILITY.md) | Persistent monitoring, dashboard screenshots and recovery evidence |

## Architecture overview

```mermaid
flowchart LR
    C[Local AI assistant] -->|STDIO| M[Read-only MCP]
    C --> O[Ollama API]
    T[Postman and Playwright] --> O
    T --> E[Local test and benchmark evidence]
    M --> E
    M --> A[Approved API metadata]
    M --> H[Loopback health endpoints]
    O --> P[Exporter and Prometheus]
    E --> P
    P --> G[Grafana]
    S[Committed source and fixtures] --> CI[Hosted offline and synthetic CI]
```

## Observability in practice

![Grafana revision 3: service availability, model inventory and resource headroom](screenshots/01-revision3-service-and-capacity.webp)

Original screenshot from the recorded local environment. See [Observability](OBSERVABILITY.md) for all six captures and their limitations.

## Technology stack

TypeScript · Node.js · Playwright · Postman · OpenAPI · JSON Schema · Ajv · Vitest · Python · MCP · Ollama · Fedora · Podman · GitHub Actions · Prometheus · Grafana

## Scope and evidence

This is a documentation-only portfolio, not a deployable copy of the private implementation. Results are dated, curated summaries of local test runs and observed CI outcomes, not fresh execution or a production SLA. The MCP interface is read-only by design but is not an OS sandbox. The project was developed with AI assistance and human review and acceptance. See the linked case studies for limitations and trade-offs.

Maintained by [Andreas Sosilo](https://github.com/andreassosilo) at [Sparkcube Labs](https://github.com/sparkcubelabs).
