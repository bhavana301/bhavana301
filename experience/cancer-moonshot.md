# Cancer Moonshot — Healthcare Data Platform

**Software Engineering Project · New York · January–April 2026**

Backend development · Database performance · Clinical analytics infrastructure · CI/CD

## Engineering problem

Manual CSV-based access creates friction when analysts need to retrieve and explore large clinical datasets. The project addressed data access, query performance and reliable software releases.

## Contributions

- Led backend development of containerized Java and Spring Boot services, exposing REST APIs for direct access to millions of clinical records.
- Analyzed SQL execution plans, introduced composite indexes and restructured queries to improve data retrieval for healthcare analytics and Looker dashboards.
- Built Jenkins and GitHub Actions pipelines incorporating automated testing and blue-green deployments.

## System overview

```mermaid
flowchart LR
    A[Healthcare analysts] --> B[REST APIs]
    B --> C[Spring Boot services]
    C --> D[Clinical database]
    D --> E[Analytics and dashboards]
    F[CI/CD] --> G[Blue-green deployment]
    G --> C
```

## Engineering outcomes

| Metric | Result |
| --- | ---: |
| Clinical data access | Millions of records |
| Database query latency | 85% reduction |
| Deployment time | 70% reduction |
| Release strategy | Zero-downtime blue-green deployments |

## Technical focus

Java · Spring Boot · REST APIs · SQL · Composite indexes · Execution-plan analysis · Docker · Jenkins · GitHub Actions

[Back to portfolio](../README.md)
