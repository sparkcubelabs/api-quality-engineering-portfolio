# Performance engineering case study

Sparkcube Labs | recorded local baseline: 13 December 2026

[Project case study](CASE-STUDY.md) · [Verification evidence](VERIFICATION.md)

## Objective and experimental design

Measure a small, reproducible baseline for a local inference API without turning normal CI into a resource-intensive workload. The benchmark profile requires explicit local approval, rejects hosted CI and uses fixed loopback routes. The inference workload additionally verifies the installed local model, completion capability and compatible residency/context/CPU policy before issuing generation requests.

The recorded environment was an Intel Core Ultra 9 285H workstation with 96 GB DDR5 RAM running Fedora, Node.js 26.15.0 and Ollama 0.40.21. Inference was CPU-only with a 2,048-token context and a 32-token output budget; temperature was zero. This is a hardware-specific historical observation, not a comparative hardware study.

## HTTP workload

Five groups of 20 measured GET requests plus one warmup per group and an initial version probe. Each request uses a new TCP connection, no redirects or retries, and a five-second deadline. Maximum tested concurrency is four. Latency uses successful samples only; batch throughput uses wall-clock elapsed time including validation overhead. Percentiles use nearest rank; p99 at n=20 is the maximum observed successful latency.

| Route | Concurrency | Successful / attempted | p50 (ms) | p95 (ms) | p99 (ms) | Successful req/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `/api/version` | 1 | 20/20 | 0.276 | 0.528 | 0.566 | 2824.7 |
| `/api/tags` | 1 | 20/20 | 5.401 | 7.191 | 8.100 | 197.5 |
| `/api/ps` | 1 | 20/20 | 0.472 | 0.966 | 0.986 | 1550.9 |
| `/api/version` | 2 | 20/20 | 0.611 | 0.871 | 0.952 | 2504.7 |
| `/api/version` | 4 | 20/20 | 1.201 | 3.002 | 3.382 | 1790.3 |

All 100 measured requests succeeded. Inventory reads were slower than version reads in this run. Version throughput declined by approximately 36.6% from concurrency one to four. These are observations, not proof of a bottleneck or saturation mechanism. The groups are too short for stable tail estimates or capacity planning.

## Streaming inference workload

Five sequential generation requests with an identical fixed prompt, no automatic model unload, and a 180-second request deadline. All samples produced 32 output tokens. Residency was observed before each request; the initial non-resident sample is not proof of a cold operating-system page cache.

| Sample | Residency | Generation (tok/s) | First visible content (ms) | Client duration (ms) | Load (ms) | Prompt evaluation (ms) | Cached / reported prompt tokens |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | Non-resident | 8.251 | 24077.372 | 27962.423 | 17886.732 | 6183.918 | 0/533 |
| 2 | Resident | 8.036 | 291.054 | 4276.007 | 0.917 | 279.583 | 529/533 |
| 3 | Resident | 8.177 | 274.486 | 4189.467 | 0.512 | 267.105 | 529/533 |
| 4 | Resident | 8.443 | 240.546 | 4033.472 | 0.593 | 233.957 | 529/533 |
| 5 | Resident | 7.785 | 280.745 | 4395.484 | 0.735 | 270.488 | 529/533 |

The token-weighted aggregate rate was 160 / 19.674514 = **8.13 tokens/s**; the four resident samples yielded 128 / 15.796310 = **8.10 tokens/s**. Mean resident first visible content was 271.7 ms; mean resident client duration was 4223.6 ms. Resident prompt caching was 99.25% (529/533). The initial delay includes both loading and prompt evaluation, not loading alone.

### Metric semantics

| Metric | Definition |
| --- | --- |
| Generation rate | Output token count divided by server-reported evaluation duration in seconds |
| First visible content | Client elapsed time until the first decoded NDJSON record with nonblank visible output; not first byte or exact token-level TTFT |
| Client duration | End-to-end measured HTTP request time |
| Load duration | Server-reported loading duration; already included in the observed elapsed timeline |
| Prompt cache ratio | Reported cached prompt tokens divided by reported prompt token count, only where supported |

Do not sum first visible content, load duration and prompt evaluation as independent elapsed intervals. The resident samples benefited from repeated prompts and strong cache reuse. Reported prompt throughput that includes cached tokens is not directly comparable with uncached prompt evaluation throughput.

## Quality gates and limits

The workload validates HTTP responses, schemas, stream framing, terminal record and token budget; it stops on failure. Optional latency and generation thresholds exist, but were unset for the recorded baseline. Passing therefore does not establish an SLA or performance acceptance target. No real inference was rerun for the final MCP or portfolio changes.

For a future capacity study, predefine target hardware and model, separate residency/cache conditions, vary prompt and output lengths, repeat enough independent groups, control competing workloads and report errors as well as successful latency. These are proposed extensions, not implemented measurements.
