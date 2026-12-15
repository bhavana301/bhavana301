# Semiconductor Reliability — Automated Wafer Qualification

**Reliability and Data Analyst Intern · Coherent · May–August 2026 · Returning Spring 2027**

Company code and data are proprietary and not published. This page describes the work and its reported outcomes.

Production automation · Computer vision · Deterministic decision systems · Multimodal AI

## Engineering problem

Wafer qualification combines structured reliability measurements with microscopic inspection evidence. The engineering challenge is to automate qualification decisions while preserving traceability, consistency and recognition accuracy across wafer formats.

## Contributions

- Independently developed and shipped the wafer-qualification platform using Python, SQL, MES integration and GDS-based wafer mapping for 3- and 6-inch wafers.
- Built a qualification engine combining deterministic decision rules, computer vision, ML defect detection and confidence-based die-ID verification.
- Developed a LangGraph-based agentic investigation system using multimodal RAG to connect historical reliability data with microscopic inspection evidence.
- Led laser failure investigations and communicated defect patterns and failure mechanisms to senior engineering leadership.

## System overview

```mermaid
flowchart TD
    A[Reliability test data] --> C[Qualification engine]
    B[Microscope images] --> D[OCR and defect detection]
    D --> C
    E[GDS wafer mapping] --> C
    C --> F[Qualification decisions]
    A --> G[Multimodal investigation]
    B --> G
    G --> H[Root-cause insights]
```

## Engineering outcomes

| Metric | Result |
| --- | ---: |
| Qualification processing time | 92% reduction |
| Die IDs evaluated | 133K+ |
| Die-ID recognition accuracy | 100% |
| Autonomous acceptance | 88.9% to 99.3% |
| False accepts | Under 0.3% |
| Decision reproducibility validation | 40K test cases |
| Root-cause investigation time | 70% reduction |

The platform received CRB/ECO approval and was deployed into production.

## Technical focus

Python · SQL · MES · GDS · OpenCV · OCR · LangGraph · Multimodal RAG

[Back to portfolio](../README.md)
