<div align="center">

<img src="assets/hero.svg" alt="Fernando Silva — Java Backend Engineer in Barcelona" width="100%"/>

Backend systems where **data integrity, transactional consistency and measured performance** matter, with Python for data pipelines, automation and AI integration.

[LinkedIn](https://www.linkedin.com/in/fernando-silva-83b155a4/) · [Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/) · Barcelona, Spain

![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

| 17,219 requests · p95 1.44 ms | 4,503 → 10 SQL queries | 1,000,000 rows in 8.913 s | 5 pinned projects · CI green |
|:---:|:---:|:---:|:---:|
| Barcelona Housing load test in CI, synthetic seed | EventPilot dashboard, simulated events | qtdb local benchmark | Java depth, Python breadth |

</div>

---

## Featured work

### Barcelona Housing Intelligence Platform

<a href="https://fernandurgt.github.io/barcelona-housing-intelligence/"><img src="https://raw.githubusercontent.com/fernandurgt/barcelona-housing-intelligence/main/docs/screenshots/dashboard-hero.png" alt="Barcelona Housing Intelligence dashboard" width="100%"/></a>

**Java · Spring Boot · PostgreSQL · Python ETL · React** — Housing intelligence on official Open Data BCN notarial transactions (2024–2025, CC BY 4.0): 10 districts, 73 neighbourhoods and 16,645 known residential transactions in 2025. Analytical SQL views with Flyway, idempotent ETL with data-quality reporting and AI enrichment with a deterministic fallback, Docker Compose and GitHub Actions CI.

[Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/) · [Source code](https://github.com/fernandurgt/barcelona-housing-intelligence)

<table>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/fernandurgt/Nexo-Finanti">NexoFinanti</a>

<img src="assets/nexo-ledger.svg" alt="NexoFinanti immutable ledger architecture" width="100%"/>

**Java 21 · Spring Boot · PostgreSQL · Flyway · OIDC**

Financial core around an immutable ledger: atomic internal transfers, complete reversals as new records, idempotency and audit on money-moving writes, derived balances and runtime/migrator role separation.

Executable core on `feat/java-financial-core` with a draft PR. Not production yet: no chosen identity provider by default, no login frontend, EUR only.

</td>
<td width="50%" valign="top">

### <a href="https://github.com/fernandurgt/qtdb">qtdb</a>

<img src="https://raw.githubusercontent.com/fernandurgt/qtdb/main/docs/screenshots/executive-overview.png" alt="qtdb executive overview with simulated data" width="100%"/>

**Java 21 · Spring Boot · Python · React**

Data resilience and post-quantum readiness over simulated, labelled data: CycloneDX 1.6 CBOM validated against the schema, Mosca X+Y>Z exposure, FAIR/Monte Carlo risk, and Polars, DuckDB and Parquet with an integrity manifest.

57 Python tests and 6 Java tests, CI green.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/fernandurgt/eventpilot">EventPilot</a>

<img src="https://raw.githubusercontent.com/fernandurgt/eventpilot/main/docs/screenshots/dashboard.png" alt="EventPilot booking ledger dashboard with simulated data" width="100%"/>

**Python · FastAPI · SQLAlchemy · PostgreSQL**

Booking pipeline for musicians: inquiry, versioned proposal PDF, confirmation with deposit and payments. Idempotent writes, transactional outbox, Prometheus metrics and separate liveness/readiness.

Dashboard measured at **657 ms → 6 ms**. 26 tests, CI green including Docker. [Release v0.4.1](https://github.com/fernandurgt/eventpilot/releases/tag/v0.4.1)

</td>
<td width="50%" valign="top">

### <a href="https://github.com/fernandurgt/musicdesk">MusicDesk</a>

<img src="https://raw.githubusercontent.com/fernandurgt/musicdesk/main/docs/screenshots/dashboard.png" alt="MusicDesk studio dashboard with simulated demo data" width="100%"/>

**Python · FastAPI · SQLAlchemy · PostgreSQL**

A music teacher's desk: students, timetable, attendance, makeup credits and monthly charges. Idempotent payments, transactional outbox, Prometheus metrics and scaling documented by triggers.

Charges measured at **485.81 ms → 66.49 ms**. 24 tests, CI green including Docker. [Release v0.4.1](https://github.com/fernandurgt/musicdesk/releases/tag/v0.4.1)

</td>
</tr>
</table>

---

## How I work

**Correctness first.** Money and state changes are transactional, idempotent and auditable; retries must never duplicate an effect.

**Measure before optimising.** Benchmarks, query counts and load tests decide where the bottleneck is. Numbers here are reproducible and labelled with their conditions.

**Scale by triggers.** Observability, readiness, outbox and connection pooling now; queues, cache and Kubernetes only when a measured bottleneck justifies the cost.

**Honest limits.** Simulated data is labelled simulated. Each README states what the project does not do yet.

## Core stack

**Backend** — Java 21 · Spring Boot · REST APIs · FastAPI · SQLAlchemy
**Data** — PostgreSQL · SQL · Flyway · Python ETL · Polars · DuckDB
**Quality** — JUnit · pytest · GitHub Actions CI · Docker · Prometheus
**Security** — OIDC/JWT · Argon2id · object-level authorization · rate limiting

<div align="center">

Portuguese native · Spanish fluent · English intermediate · Catalan in progress

</div>
