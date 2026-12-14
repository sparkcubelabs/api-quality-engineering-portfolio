# Verification evidence and CI

Sparkcube Labs | AI-assisted API Quality Engineering · recorded baseline: 14 December 2026

[Project case study](CASE-STUDY.md) · [Architecture](ARCHITECTURE.md)

## Evidence ledger

This page is a manually curated, sanitized transcription of recorded terminal results and workflow summaries and the final hosted job logs. It is not a raw CI artifact, a fresh execution, or cryptographically signed evidence.

| Final host gate | Recorded result | Duration |
| --- | --- | ---: |
| MCP production and complete dependency audits | 0 vulnerabilities reported at audit time | — |
| MCP compilation and Vitest | 115/115 passed | 5.36 s (Vitest) |
| Python monitoring and lifecycle | 44/44 passed | 527 ms |
| Offline Playwright | 109/109 passed | 699 ms |
| Synthetic HTTP integration | 35/35 passed | 1.3 s |
| Default Playwright | 143/143 passed | 974 ms |
| Postman local smoke | 23/23 assertions passed | 221 ms |
| Postman strict lint | 0 errors, 0 warnings | — |
| TypeScript, shell syntax, schema checksum, Git diff validation | Passed | — |
| Persistent monitoring verification | Passed | — |

The final Phase 14K host gate reached its success marker on 14 December 2026. It freshly executed 337 distinct non-inference tests (446 executions including the repeated offline suite), plus 23 Postman assertions. All 184 expected source-file checksums and 26 changed paths matched before and after the regression. The four opt-in inference cases passed in an earlier local run and were not repeated during final regression. The two benchmark cases passed earlier; historical data are in [Performance](PERFORMANCE.md).

## Counting without duplication

| Test category | Distinct cases | Hosted CI configured |
| --- | ---: | ---: |
| Offline Playwright | 109 | 109 |
| Live non-inference Playwright | 34 | 0 |
| Opt-in inference | 4 | 0 |
| Synthetic HTTP integration | 35 | 35 |
| Python monitoring, lifecycle and dashboard configuration | 44 | 44 |
| MCP Vitest (95 unit/transport/security + 20 STDIO) | 115 | 115 |
| **Total** | **341** | **303** |

The 143 default Playwright cases equal 109 offline plus 34 live cases. Repeating the offline suite does not add 109 distinct tests. CI-compatible share: 303 / 341 = 88.9% (rounded). At the preceding Phase 13 commit the inventory was 333/295; workflow #8 was observed at that baseline. The eight dashboard tests were picked up by existing CI discovery; workflow #9 confirmed the full 303-test hosted inventory. The 23 Postman assertions, two benchmark cases and five reported client acceptance scenarios are separate measures, not additional automated tests in the total. These counts describe the verified baseline, not a code coverage percentage.

## Hosted workflow configuration

![Four independent GitHub Actions jobs: 153 offline and Python tests, 35 synthetic HTTP tests, 115 MCP tests and strict Postman lint](diagrams/ci-quality-gates.svg)

*All 303 configured CI tests passed in hosted workflow #9 on 14 December 2026 (39 s total).*

| Job | Configured automated cases | Other checks / outputs |
| --- | ---: | --- |
| TypeScript and offline contracts | 153 | Typecheck, shell syntax, pinned schema checksum; offline HTML report |
| Strict Postman v3 lint | — | Collection and environment validation |
| Synthetic HTTP integration | 35 | Isolated HTTP fixtures; mock HTML report |
| Local MCP unit and STDIO protocol | 115 | Locked installation, typecheck, build, synthetic fixtures |

All four jobs use Ubuntu 24.04 with a 10-minute job timeout, pinned Node/npm and action revisions, read-only repository permissions and checkout credential persistence disabled. MCP dependency installation disables lifecycle scripts. HTML artifact retention is configured for seven days for the offline and mock jobs. Personal local reports are not uploaded by these jobs.

## Recorded workflow history

| Observed run | Scope of increment | Overall status | Displayed duration |
| --- | --- | --- | ---: |
| 1 | CI foundation | Passed | 40 s |
| 2 | Negative and regression coverage | Passed | 34 s |
| 3 | Inference contracts | Passed | 32 s |
| 4 | HTTP simulator | Passed | 33 s |
| 5 | Benchmarks | Passed | 34 s |
| 6 | Observability | Passed | 30 s |
| 7 | Persistent monitoring | Passed | 31 s |
| 8 | MCP server | Passed | 35 s |
| 9 | Dashboard revision 3 and final acceptance | Passed | 39 s |

Nine observed successful workflow summaries, mean displayed duration 34.22 s (range 30–40 s). These are selected development milestones; they do not establish an ongoing reliability rate or a controlled CI speed comparison. The final workflow summary and all four downloaded job logs were reviewed; all jobs checked out the same accepted source revision.

## Hosted acceptance — workflow #9

14 December 2026. The four job logs explicitly confirmed the following results. Suite execution durations are distinct from the total 39-second workflow duration.

| Hosted check | Result | Suite duration |
| --- | ---: | ---: |
| Offline Playwright | 109/109 | 2.5 s |
| Python monitoring and dashboard | 44/44 | 551 ms |
| Synthetic HTTP | 35/35 | 1.9 s |
| MCP Vitest | 115/115 | 8.70 s |
| **Total automated tests** | **303/303** | — |
| Postman collection and environment lint | 0 errors, 0 warnings | — |

The schema checksum passed. The mock and offline HTML report uploads were confirmed (209,277 and 214,263 bytes respectively); report contents were not inspected. No raw job logs, private links or artifact identifiers are included in this public portfolio.

## Live client evidence

Five operator-reported acceptance scenarios returned expected outputs across all eight MCP tools. The captured default JSON report had 143 expected outcomes, zero unexpected, flaky or skipped outcomes and zero global errors (882 ms, captured earlier than the final host gate). The live monitoring call reported six healthy components. Both benchmark reports were available and marked passed. Manual approval on every individual invocation remains unconfirmed.

## Visual monitoring evidence

Six selected original screenshots captured 13 December 2026 document the 28 revision 3 panel titles across overlapping views, the corrected HTTP error gauges, and earlier captures of both scrape targets UP and six inactive alert rules. See [Observability evidence](OBSERVABILITY.md) for provenance and visual limitations. A subsequent read-only host diagnostic passed all 28 panel expressions: 16 single-series, 3 two-series and 9 five-series responses (67 series total), all with finite values and expected cardinality. These manual checks and screenshots are not additional automated tests.

## Publication rules

Share this aggregate ledger, not private Actions URLs, raw logs, unreviewed HTML or JSON reports, local filesystem paths, identifiers, model digests or secret-bearing configuration. Any future screenshot must be inspected separately and labelled with its capture date and provenance. This baseline does not attest that subsequent runs will pass.
