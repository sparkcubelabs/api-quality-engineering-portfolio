# MCP engineering and security case study

Sparkcube Labs | verified baseline: 14 December 2026

[Project case study](CASE-STUDY.md) · [Architecture](ARCHITECTURE.md) · [Verification evidence](VERIFICATION.md)

## Problem and design

A local AI coding assistant needs structured access to API definitions, past test outcomes and current monitoring health. Giving it arbitrary file access or execution tools through an MCP server increases the scope of unintended operations. The implemented alternative is a narrow STDIO interface using TypeScript, the official MCP SDK and strict Zod schemas. It needs no Postman Cloud credential. Cline uses the locally compiled entry point; no on-demand package launcher is necessary.

```mermaid
flowchart TD
  Client[Cline tool request] --> Schema[Strict input schema]
  Schema -->|Rejected| Error[Bounded error response]
  Schema -->|Approved tool| Handler[Fixed tool handler]
  Handler --> Files[Approved file paths and size checks]
  Handler --> Health[Fixed loopback GETs and single-flight gate]
  Files --> Projection[Selected metadata and evidence]
  Health --> Projection
  Projection --> Output[Strict output schema]
  Output --> Client
```

## Tool contract inventory

| Tool | Accepted input | Evidence class |
| --- | --- | --- |
| `get_project_status` | Empty object | Static contract metadata |
| `list_api_collections` | Empty object | Approved collection inventory |
| `inspect_api_collection` | Approved collection ID only | Request metadata and lexical assertion counts |
| `inspect_openapi_contract` | Empty object | Operations and response schema mappings |
| `list_api_tests` | Empty object | Approved test-file inventory, not case discovery |
| `get_test_results` | Empty object | Historical aggregate JSON report |
| `get_benchmark_results` | HTTP or inference mode only | Historical numeric benchmark projection |
| `get_monitoring_health` | Empty object | Point-in-time health and separate historical flags |

The existing tool interface provides no shell execution, mutation, arbitrary URL fetching, secret retrieval or test/inference triggering. It is not a restriction on Cline's other capabilities.

## Threat and control matrix

| Risk | Implemented control | Residual risk |
| --- | --- | --- |
| Path traversal and link escapes | Exact approved paths, canonical directory checks, regular-file/inode checks, no-follow open and hard-link rejection | Not race-proof against hostile concurrent filesystem changes; no OS sandbox |
| Oversized or malformed inputs | Strict schemas, file sizes of 64 KiB or 4 MiB for the captured test report, bounded benchmark directory scan, strict UTF-8 and YAML checks | Resource exhaustion is not exhaustively assessed |
| Accidental credential disclosure | Projection excludes raw scripts, environment values, raw report errors, model identity/digest and prompt/output content | Approved metadata is still untrusted and may contain sensitive text; review before sharing |
| Misleading historical reports | Explicit missing/invalid states, newest report selection by mtime, no fallback to older success, numeric validation | Reports are not signed or independently authenticated |
| Network abuse | Four fixed loopback GET endpoints, two-second deadline and 1 MiB per response, no redirects or caller headers | Local endpoints can be spoofed by other processes; plain loopback HTTP is not peer authentication |
| Overlapping monitoring calls | Single in-flight snapshot per server instance | Not a machine-wide rate limiter; sequential calls remain possible |
| Stale scrape data | Strict timestamp validation, expected jobs and URLs, successful scrape within 90 seconds | Point-in-time result; no full alert or systemd inspection |
| Unapproved AI execution | Manual client approval configured, read-only tool surface, explicit invocation guidance | Client settings are not server authorization; per-invocation approval not independently verified |
| Dependency compromise | Pinned direct versions, lockfile, disabled npm lifecycle scripts for MCP installation, dependency audits | Audits only cover known reported vulnerabilities; dependencies execute with process privileges |

## Verification

The 115 MCP tests include 95 unit/transport/security cases and 20 STDIO integration cases. The final host run took 5.36 seconds and passed; hosted workflow #9 also passed all 115 tests in 8.70 seconds (Vitest duration). Synthetic fixtures cover rejected arguments, unknown tools, unsafe links, malformed reports, redaction, redirects, disconnects, timeouts, oversized responses, stale scrape timestamps and overlapping monitoring calls. Both legacy and modern STDIO negotiation passed in the protocol suite. Five operator-reported Cline scenarios returned expected results across all eight tools.

The production and full npm audits reported zero vulnerabilities at the recorded baseline. This is targeted regression coverage, not penetration testing or an exhaustive security proof. The MCP process runs under the user's account; additional isolation is a possible future improvement, not a current guarantee.

## Demonstration approach

Use a normal project-status call, then inspect a collection and contract, read historical test and benchmark summaries, and finally request one live health snapshot. Explicitly label the three evidence classes. Demonstrate rejection of an unexpected tool argument with synthetic data rather than trying to access real credentials. No additional inference benchmark or service restart is needed to show the MCP interface.
