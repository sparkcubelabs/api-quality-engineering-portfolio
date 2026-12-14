# Sparkcube Labs - AI-assisted API Quality Engineering

A personal engineering case study in **software quality, local AI integration, performance and reliability**. The project tests a local LLM HTTP API and exposes narrowly scoped engineering evidence to an AI coding assistant via a custom Model Context Protocol (MCP) server.

## Results at a glance

Recorded acceptance baseline: **14 December 2026**.

| Engineering result | Recorded evidence |
| --- | ---: |
| Distinct automated tests | 341 |
| CI-compatible inventory | 303 (88.9%) |
| Latest observed hosted workflow | 303/303 tests passed in 39 s (workflow #9) |
| Custom read-only MCP tools | 8 |
| MCP unit, security and protocol tests | 115 |
| Grafana dashboard panels / direct query checks | 28 / 28 passed |
| Postman smoke assertions | 23 passed |

The final local regression passed 337 distinct non-inference tests and 23 Postman assertions. Four opt-in inference tests and two benchmark cases retain earlier acceptance evidence. The expanded hosted inventory passed all four CI jobs; individual test counts were checked against the workflow logs. Counts are not code coverage. Manual query checks, benchmark cases and Postman assertions are counted separately.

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

![Local-first API quality engineering: Cline, Ollama, read-only MCP, API testing, observability and isolated hosted CI](diagrams/system-overview.svg)

*All 303 configured CI tests passed in hosted workflow #9 on 14 December 2026 (39 s total).*

See [architecture and decisions](ARCHITECTURE.md) for the detailed Mermaid call graph and test lifecycle.

## Observability in practice

![Grafana revision 3: service availability, model inventory and resource headroom](screenshots/01-revision3-service-and-capacity.webp)

Original screenshot from the recorded local environment. See [Observability](OBSERVABILITY.md) for all six captures and their limitations.

## Technology stack

TypeScript · Node.js · Playwright · Postman · OpenAPI · JSON Schema · Ajv · Vitest · Python · MCP · Ollama · Fedora · Podman · GitHub Actions · Prometheus · Grafana

## Scope and evidence

This is a documentation-only portfolio, not a deployable copy of the private implementation. Results are dated, curated summaries of local test runs and observed CI outcomes, not fresh execution or a production SLA. The MCP interface is read-only by design but is not an OS sandbox. The project was developed with AI assistance and human review and acceptance. See the linked case studies for limitations and trade-offs.

Maintained by [Andreas Sosilo](https://github.com/andreassosilo) at [Sparkcube Labs](https://github.com/sparkcubelabs).
