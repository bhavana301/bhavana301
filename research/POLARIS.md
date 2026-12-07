# POLARIS — Exact Hyperspectral Image Search

NYU Center for Urban Science and Progress (CUSP) · Urban Observatory · September–November 2026

## Research problem

Hyperspectral imagery captures hundreds of spectral bands per spatial observation. Searching across these observations requires balancing retrieval latency, spectral fidelity and correctness. POLARIS addresses this through a polar-fingerprint index designed to prune candidates while preserving exact nearest-neighbor results, alongside a sensor-aware preprocessing pipeline.

## My contributions

- Developed a polar-fingerprint index for hyperspectral nearest-neighbor search.
- Engineered a Python processing pipeline incorporating sensor calibration, dark-current correction and scan-line alignment.
- Investigated motion-induced image degradation using sensor telemetry and developed selective blur correction, validated on real-world sensor captures.

## Reported research outcomes

| Metric | Historical result |
| --- | ---: |
| Search candidates pruned | 92.3% |
| Query latency | 10.5 ms |
| Retrieval correctness | Exact nearest-neighbor results preserved |
| Spectral bands retained | 419 of 512 |
| Stripe energy reduction | 83% |

The results are reported from the original research. This case study is not a new benchmark. The underlying captures, code, index configuration, hardware details, query workload and measurement logs are not included in this public portfolio.

## System overview

```mermaid
flowchart TD
    A[Hyperspectral sensor captures] --> B[Calibration and dark-current correction]
    B --> C[Scan-line alignment and band selection]
    C --> D[Quality assessment and selective blur correction]
    D --> E[Polar-fingerprint index]
    Q[Query] --> F[Candidate pruning]
    E --> F
    F --> G[Exact nearest-neighbor evaluation]
    G --> H[Retrieval result]
    T[Sensor telemetry] --> D
```

Conceptual view of the contributions described in the research summary, not an exact specification of internal data flow or implementation.

## Engineering considerations

### Exactness under pruning

Candidate reduction is only useful for exact retrieval if discarded candidates cannot improve the current nearest-neighbor result. A reproducible evaluation should compare indexed retrieval against exhaustive search under the same distance function, preprocessing, query inputs and deterministic tie policy. Report candidate counts alongside agreement, not just latency.

A possible public reference design would use an admissible lower bound on candidate distance and eliminate candidates only when their lower bound is strictly greater than the incumbent exact distance. This is an illustrative verification approach, not a disclosure of the original polar-fingerprint algorithm.

### Sensor quality and spectral fidelity

Calibration, dark-current correction and scan-line alignment address different sources of image degradation. Band selection must be evaluated against the downstream retrieval objective: retaining more bands is not necessarily beneficial when bands contain unreliable measurements. Selective blur correction should be evaluated separately on degraded and high-quality captures to detect unintended damage to otherwise valid observations.

## Reproduction plan

The following is a proposed public evaluation protocol using synthetic or appropriately licensed data, rather than results already obtained.

| Experiment | Acceptance criteria / reporting |
| --- | --- |
| Indexed versus exhaustive search | Identical nearest-neighbor IDs and distances under an explicit tie policy and numerical tolerance |
| Candidate pruning | Report per-query evaluated candidates, total candidates, and pruning-rate distribution |
| Latency | Report query count, index size, dimensionality, hardware, warm-up, p50/p95 and preprocessing/index construction separately |
| Band selection | Measure retained bands and impact on retrieval agreement, with the spectral metric and selection criteria documented |
| Stripe correction | Define stripe-energy measurement and compare before/after values on controlled inputs |
| Selective blur correction | Evaluate degraded and clean inputs independently; include no-op cases and quantify distortion |

## Availability

This is a resume-aligned technical case study. Original NYU research code and data are not distributed here. A clean public reference implementation and its independent benchmark results would be separate artifacts and must not be presented as the original research system.

[Back to profile](../README.md)
