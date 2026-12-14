# Observability evidence

Sparkcube Labs | AI-assisted API Quality Engineering · captured 13 December 2026

[Project case study](CASE-STUDY.md) · [Architecture](ARCHITECTURE.md) · [Verification](VERIFICATION.md) · [Performance](PERFORMANCE.md)

## Evidence scope

Six original, unmodified operator-supplied screenshots document the local monitoring environment: four Grafana revision 3 screenshots and two earlier Prometheus screenshots from the same date. The new dashboard contains 28 data panels. All panel titles and displayed values/plots are represented across overlapping views, although some panel edges and HTTP concurrency labels are clipped. The selected Grafana range is Last 15 minutes, with a 30-second refresh and provisioned read-only mode.

Revision 3 preserves the original 24 panel IDs and adds four host/scrape/headroom indicators. It separates live resource trends from latest-report gauges, uses explicit percentage bounds and retains distinct validity, outcome and age indicators. The host quality gate passed all 44 Python tests (including eight new dashboard configuration checks) in 528 ms, JSON validation, monitoring API checks and Git diff validation. This is a separate follow-up to the earlier 333-test Phase 13 baseline. The subsequent host diagnostic passed all 28 Prometheus panel expressions, returning 67 series in total with the expected per-panel cardinality and finite numerical values. The new screenshots show normal rendering in the captured state, not exhaustive failure-state coverage.

## 1. Live service and resource overview

![Grafana revision 3 with four UP indicators, unloaded model, host trends and resource headroom](screenshots/01-revision3-service-and-capacity.webp)

All four availability indicators read UP: exporter, Ollama metadata, host metrics and Prometheus self-scrape. Eight models are installed but none is resident; reported model memory, VRAM and maximum context are zero. This does not imply an Ollama outage. Memory used falls from approximately 30 GiB to 8 GiB, consistent with model unload, although the chart alone does not establish process-level causality. Available memory is 92.1%, repository filesystem availability 94.8% (1.72 TiB). CPU busy uses a fixed 0–100% range. The headroom colors represent current values against the existing 10% alert thresholds, not evidence that a duration-based alert fired.

## 2. Live network trends and historical HTTP results

![Network trends, valid and passed historical reports, report age, HTTP p95 and throughput gauges](screenshots/02-revision3-http-benchmark.webp)

Both stored benchmark reports show VALID and PASSED; report ages are approximately 3.88 hours (HTTP) and 3.86 hours (inference). HTTP p95 values span 0.53–7.19 ms and successful throughput approximately 197–2,825 requests/s across five bounded route/concurrency groups. Some HTTP gauge labels are truncated; the full route/concurrency mappings are in [Performance](PERFORMANCE.md). The network charts reflect non-loopback host traffic, not proof of traffic attributable to any particular process.

## 3. Historical HTTP errors and inference latency

![Five zero-percent HTTP error gauges and generation, first visible content and total inference latency gauges](screenshots/03-revision3-inference-latency.webp)

All five historical HTTP error ratios display 0.00%; the original benchmark recorded 100/100 successful measured requests. Revision 2 showed a misleading 10,000% axis; revision 3 uses bounded 0–1 fractional gauges and the rendered values now display correctly. Detailed benchmark metrics are emitted only for valid successful reports; missing or failed evidence must not be interpreted as zero errors.

The five inference samples show 7.78–8.44 generation tokens/s. The non-resident sample has 24.08 s first visible content and 27.96 s total client duration, compared with about 241–291 ms and 4.03–4.40 s for resident samples. Grafana automatically scales duration labels between milliseconds and seconds. First visible content is the first decoded NDJSON record containing nonblank output, not first-byte latency or exact token-level TTFT.

## 4. Historical inference loading and cache behavior

![Model loading duration, prompt cache ratio and uncached prompt throughput by sample](screenshots/04-revision3-inference-cache.webp)

The initial non-resident sample required 17.89 s loading, whereas the four resident samples show sub-millisecond loading overhead and 99.25% prompt-cache ratio. Uncached prompt throughput was approximately 86.19 tokens/s for the initial sample and 14.31–17.10 tokens/s in the resident samples. Repeated prompts and the small uncached token count limit interpretation. These gauges project stored benchmark samples at the selected dashboard end time, not continuously executed inference. Live model residency is separate from historical residency recorded in each sample.

## 5. Prometheus target health (earlier capture)

![Prometheus target health with both configured targets up](screenshots/06-prometheus-targets.webp)

Both configured scrape targets are UP at the earlier capture time. The Prometheus self-scrape shows 3 ms and the local exporter scrape shows 12 ms; the displayed scrape ages are approximately 25 and 12 seconds respectively. These are individual observed scrapes, not aggregate latency statistics. Both addresses are loopback-only in the screenshot. The later revision 3 host verification also passed, independently of this image.

## 6. Prometheus alert rules (earlier capture)

![Prometheus alert list with six inactive rules](screenshots/07-prometheus-alerts.webp)

Six rules are visible and inactive: exporter unavailable, Ollama unavailable, host metrics unavailable, low memory, low disk and failed benchmark. Inactive is the observed rule state, not evidence that every alert has fired correctly. Prior controlled exporter interruption demonstrated pending-state detection and recovery; firing-state acceptance and external notification delivery are not established.

## Publication and limitations

The selected originals visibly contain project branding, local time labels, aggregate resource statistics, route names, loopback addresses/ports and a generic container alert configuration path. No account email, personal home path, workspace UUID, model alias/digest, prompt or credential is visible. This is a limited visual review of displayed content, not a forensic metadata or secret-scanning audit. Review the images before any public publication; the implementation repository remains private. The images preserve the original measurements and presentation limitations rather than retouching evidence.

The 28-query diagnostic passed in the normal state. Failure-state rendering, firing-state alert acceptance, graphical logout/pre-login behavior and post-restore application startup remain unverified. Hosted workflow #9 on 14 December 2026 passed all 44 Python tests (551 ms), including the eight dashboard configuration tests. No additional inference, service restart or benchmark was requested for this follow-up.
