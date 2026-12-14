# Sparkcube Labs | AI-assisted API Quality Engineering

**Personal engineering project · Senior QA Automation / SDET portfolio**

Verified engineering baseline: 14 December 2026

## Executive summary

A local-first test and reliability platform for an LLM HTTP API. The project combines API automation, consumer contract validation, controlled failure simulation, bounded inference testing, performance measurement, persistent observability and a custom Model Context Protocol (MCP) server. It is designed to provide reproducible feedback without exposing personal infrastructure to hosted CI or granting an AI assistant arbitrary execution capabilities through the MCP interface.

| Outcome | Recorded baseline |
| --- | ---: |
| Distinct automated tests after dashboard follow-up | **341** |
| Hosted CI-compatible inventory | **303 (88.9%)** |
| Latest observed hosted workflow (#9) | **303/303 passed in 39 s** |
| Read-only MCP tools | **8** |
| MCP automated tests | **115** |
| Postman smoke assertions | **23** |

These are dated project results. The final local regression passed 337 distinct non-inference tests and 23 Postman assertions; four opt-in inference cases retain earlier acceptance evidence. Hosted workflow #9 passed all four jobs and all 303 configured tests, confirmed by its job logs and summary. The two report uploads were confirmed; their contents were not independently inspected. This is a personal lab, not a claim about a commercial production system.

## Supporting technical material

[Architecture and decisions](ARCHITECTURE.md) · [Verification evidence and CI](VERIFICATION.md) · [Performance engineering](PERFORMANCE.md) · [MCP engineering and security](MCP-SECURITY.md) · [Observability screenshots](OBSERVABILITY.md)

## Problem and design goals

A locally hosted inference API has different quality risks from a typical deterministic REST service: streamed records, partial responses, model residency, unpredictable loading time and expensive generation. A coding assistant also needs reliable evidence without silently executing tests, changing services or confusing historical results with live health.

The design separates deterministic validation from real inference, keeps the repository as the source of truth for API definitions, and exposes only bounded metadata to the AI assistant.

## Architecture

![Sparkcube Labs capability map: AI engineering, MCP, security, quality engineering, observability, CI and infrastructure](diagrams/engineering-capabilities.svg)

*Capability map rather than a runtime call graph. All 303 configured CI tests passed in hosted workflow #9 on 14 December 2026 (39 s total).*

```mermaid
flowchart TD
  subgraph Local[Local workstation]
    Agent[VS Code + Cline] -->|local inference| Ollama[Ollama API]
    Agent -->|STDIO tool calls| MCP[Read-only MCP server]
    MCP -->|approved metadata| Git[Git-native API definitions and contracts]
    MCP -->|aggregate historical evidence| Reports[Local test and benchmark reports]
    MCP -->|fixed loopback GETs| Monitoring[Exporter / Prometheus / Grafana]
    Tests[Postman CLI / Playwright] -->|approved local tests| Ollama
    Tests -->|stored results| Reports
    Monitoring -->|metadata only| Ollama
    Reports -->|numeric benchmark snapshots| Monitoring
  end
  subgraph Hosted[Hosted CI]
    CI[GitHub Actions] --> Contract[Offline contracts + Python tests]
    CI --> Mock[Synthetic HTTP integration]
    CI --> Lint[Postman lint]
    CI --> Protocol[MCP unit and STDIO tests]
  end
  Git -->|committed source and fixtures| CI
```

Hosted CI uses repository source and synthetic fixtures, not the live workstation, private reports or local inference service. Package retrieval and CI logs still involve external infrastructure; this is not an air-gapped system.

## Test strategy

| Layer | Tooling | Distinct cases | Hosted CI |
| --- | --- | ---: | --- |
| Offline contracts and utility tests | Playwright, OpenAPI 3.1, JSON Schema, Ajv | 109 | Yes |
| Synthetic HTTP integration | Node HTTP simulator, Playwright | 35 | Yes |
| Live non-inference API | Playwright request API | 34 | No |
| Opt-in live inference | Playwright, JSON and NDJSON validation | 4 | No |
| Monitoring, lifecycle and dashboard configuration | Python unittest | 44 | Yes |
| MCP unit/security/protocol | Vitest, official MCP SDK, Zod | 115 | Yes |
| **Total** | | **341** | **303** |

The 143 default Playwright cases already include the 109 offline cases. The separate 23 Postman assertions, two performance benchmark cases and five reported manual MCP scenarios are excluded from the automated-test total. The four live inference tests were verified earlier and were not rerun in the final documentation/CI increment.

Representative failure coverage includes malformed JSON, unexpected media types, schema violations, missing or additional terminal NDJSON records, transport disconnects, timeouts, unsafe file paths, malformed evidence and stale monitoring targets.

## Engineering decisions

| Decision | Rationale and trade-off |
| --- | --- |
| Git-native API collections | Versioned YAML and local CLI validation; cloud resource discovery is deliberately not required. |
| Consumer OpenAPI contract | Explicit response expectations and regression fixtures; this is not a claim of exhaustive upstream API compatibility. |
| Synthetic HTTP simulator | Exercise error and streaming paths deterministically in CI; synthetic results cannot establish real-model behavior. |
| Separate inference and benchmark profiles | Explicit local opt-in, model preflight, CPU-only policy and token/context bounds; protects the normal feedback cycle. |
| Custom STDIO MCP server | Eight narrowly scoped read-only tools for local metadata, evidence and health; no arbitrary commands, file writes or cloud API credentials. |
| Persistent monitoring | Rootless Podman, systemd user services and provisioned metrics/alerts; readiness is checked separately from service activation. |
| Isolated restore rehearsal | Verify archive checksums, restored file content/metadata and SQLite integrity without overwriting production volumes. |

## Performance engineering case study

The HTTP baseline used five groups of 20 measured loopback GET requests, with a warmup per group. All 100 measured requests succeeded. Each measured request used its own connection; the workload is intentionally small and bounded.

| Endpoint | Concurrency | p50 (ms) | p95 (ms) | p99 (ms) | Successful req/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| Version | 1 | 0.276 | 0.528 | 0.566 | 2,824.7 |
| Model inventory | 1 | 5.401 | 7.191 | 8.100 | 197.5 |
| Running models | 1 | 0.472 | 0.966 | 0.986 | 1,550.9 |
| Version | 2 | 0.611 | 0.871 | 0.952 | 2,504.7 |
| Version | 4 | 1.201 | 3.002 | 3.382 | 1,790.3 |

The streaming benchmark used five sequential CPU-only samples, a 2,048-token context and 32 generated tokens per sample.

| Inference measurement | Recorded baseline |
| --- | ---: |
| Aggregate generation rate | 8.13 tokens/s (160 tokens / 19.674514 s) |
| Initial non-resident model load | 17.887 s |
| Initial first visible content | 24.077 s |
| Initial client duration | 27.962 s |
| Resident first visible content | 240.5–291.1 ms |
| Resident client duration | 4.033–4.395 s |
| Resident reported prompt cache | 529 / 533 tokens (99.25%) |

First visible content is the first decoded NDJSON record containing nonblank output, not the first response byte or exact token-level TTFT. The initial delay includes both model loading and prompt evaluation; do not add loading time again. Repeated prompts benefit from caching. These results describe one recorded local baseline, not a saturation test, hardware comparison or service-level guarantee.

## MCP development and security case study

Eight tools expose project status, collection discovery, collection inspection, OpenAPI metadata, test-file inventory, historical test outcomes, benchmark summaries and live monitoring health. The server uses strict TypeScript and Zod with the official SDK over STDIO. The tool interface distinguishes three evidence classes:

| Evidence class | Interpretation |
| --- | --- |
| Static discovery | What approved API definitions and test files contain; no execution claim. |
| Historical results | What stored reports recorded; not proof of current health. |
| Live monitoring | A bounded point-in-time observation from approved local endpoints. |

Controls include fixed filesystem and loopback endpoint allowlists, file/link checks, response size limits, deadlines, redacted output, strict arguments and a per-instance single-flight monitoring gate. Twenty STDIO protocol integration cases and 95 unit/transport/security cases passed, including modern and legacy negotiation. Five Cline acceptance scenarios returned expected results across all eight tools, according to operator-provided summaries.

The server is not an operating-system sandbox, and MCP annotations do not confer authorization. Manual client approval is configured but per-invocation behavior has not been independently established. The security checks are targeted regressions, not a penetration-test or exhaustive fuzzing claim.

## Reliability engineering case study

The Python exporter exposes read-only service metadata and numeric benchmark summaries. Prometheus scrapes at 30-second intervals; Grafana uses a provisioned 28-panel dashboard; Prometheus evaluates six alert rules. Monitoring services run with rootless containers, persistent named volumes and a graphical-login systemd lifecycle.

A live restart exposed two distinct readiness races: a Grafana connection reset and a not-yet-ready Prometheus scrape target. A shared, bounded 90-second verification budget addressed both; the final restart recovered and passed after approximately 30 seconds. Tests also cover persistent unhealthy conditions so that transient tolerance does not turn failures into success.

Automatic startup was observed after reboot and graphical login. A cold backup was imported into fresh isolated volumes, re-exported and compared by file content, UID/GID and mode. SQLite integrity checking succeeded. Full application startup on restored volumes, firing-state alert acceptance, logout/pre-login behavior and independent off-disk backup remain unverified. Subsequent operator-supplied screenshots document all 28 revision 3 panel titles, a corrected HTTP error visualization and the selected 15-minute range. Earlier Prometheus captures show both targets UP and six rules inactive. See [Observability evidence](OBSERVABILITY.md). The separate dashboard follow-up passed all 44 Python tests and monitoring verification; a subsequent direct Prometheus diagnostic passed all 28 panel expressions (67 returned series in total, with expected cardinality and finite values). The expanded 44-case Python suite also passed hosted CI. Exhaustive failure-state rendering remains unverified.

## Final evidence and reproducibility

| Final host gate | Recorded result |
| --- | --- |
| MCP Vitest | 115 passed in 5.36 s |
| Python monitoring and dashboard configuration | 44 passed in 527 ms |
| Offline Playwright | 109 passed in 699 ms |
| Synthetic HTTP integration | 35 passed in 1.3 s |
| Default Playwright | 143 passed in 974 ms |
| Postman smoke | 23 assertions passed in 221 ms |
| TypeScript, shell syntax, schema checksum, Postman lint | Passed; zero lint errors/warnings |
| MCP production and full npm audits | Zero reported vulnerabilities at time of audit |
| Monitoring readiness | Passed |
| Hosted workflow | 303/303 passed; four successful jobs in 39 s |

The recorded engineering baseline used Fedora, Node.js, TypeScript, Playwright, Postman, Ajv, Vitest, Python, the MCP SDK, rootless Podman, systemd, Prometheus, Grafana and GitHub Actions. Locked dependencies and pinned CI action revisions support repeatability. The project has a separate development container for API tests; the host MCP project is not part of that container's verification gate.

## Interview discussion

- Explain how the consumer contract and synthetic HTTP server reduce dependence on a running LLM service.
- Demonstrate a negative NDJSON case, then contrast it with an explicitly approved live inference run.
- Explain why the default suite and offline suite overlap, and how the distinct test inventory is counted.
- Demonstrate how the MCP assistant reads existing evidence without running a workload.
- Explain how the startup race was reproduced, fixed and verified, and why volume-level restoration is not full disaster recovery.

## Publication boundary

This case study is a shareable record derived from the private project. It contains selected aggregate engineering evidence only. Raw reports, private repository links, workspace identifiers, hostnames, user paths, model aliases/digests, credentials and backup contents are deliberately omitted. The implementation repository is kept private. The selected original screenshots are included here for publication review. The screenshots have received a limited visual review, with remaining publication considerations described in [Observability evidence](OBSERVABILITY.md).
