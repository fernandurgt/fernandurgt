<div align="center">

# Fernando Silva

### Java Backend Engineer · Spring Boot · Python · SQL · PostgreSQL

Backend systems where **data integrity, transactional consistency and measured performance** matter, with Python for data pipelines, automation and AI integration.

Barcelona, Spain · Open to Junior Java Backend opportunities in Barcelona and the metropolitan area

[LinkedIn](https://www.linkedin.com/in/fernando-silva-83b155a4/) · [Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/)

![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## Featured work

### [Barcelona Housing Intelligence Platform](https://github.com/fernandurgt/barcelona-housing-intelligence) — Java, Spring Boot, PostgreSQL, Python, React

Housing intelligence on official Open Data BCN notarial transactions (2024–2025, CC BY 4.0): 10 districts, 73 neighbourhoods and 16,645 known residential transactions in 2025. Spring Boot REST API, PostgreSQL analytical views with Flyway, idempotent Python ETL with data-quality reporting and AI enrichment with a deterministic fallback, React dashboard, Docker Compose and GitHub Actions CI.

Measured in CI with synthetic seed data: 17,219 requests, p95 1.44 ms, 0% errors at 25 virtual users. **[Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/)**

### [NexoFinanti](https://github.com/fernandurgt/Nexo-Finanti) — Java 21, Spring Boot, PostgreSQL, Flyway, OIDC

Financial core built around an immutable ledger: accounts, categories, income and expense transactions, atomic internal transfers and complete reversals as immutable records. Idempotency and audit on money-moving writes, derived balances, runtime/migrator role separation and an OIDC/JWT resource server with a client allowlist.

The executable core lives on `feat/java-financial-core` with a draft pull request against the documentation baseline. It is not a production product yet: no chosen identity provider in the default configuration, no login frontend, EUR only.

### [qtdb](https://github.com/fernandurgt/qtdb) — Java 21, Spring Boot, Python, React

Data resilience and post-quantum readiness over simulated, clearly labelled data. A read-only Java API serves a Python risk engine: cryptographic inventory with a CycloneDX 1.6 CBOM validated against the schema, Mosca X+Y>Z exposure, FAIR/Monte Carlo risk, and a Polars, PyArrow, DuckDB and Parquet layer with schema validation and an integrity manifest.

Measured locally: 1,000,000 rows processed in 8.913 seconds. 57 Python tests and 6 Java tests, CI green.

### [EventPilot](https://github.com/fernandurgt/eventpilot) — Python, FastAPI, SQLAlchemy, PostgreSQL

Booking pipeline for musicians: inquiry, versioned proposal PDF, confirmation with deposit, and payments, with one confirmed event per date enforced by the database. Idempotent confirmation and payments, transactional outbox with worker and dead-letter, Prometheus metrics, JSON logs and separate liveness/readiness endpoints.

Measured with 1,000 simulated events: dashboard from 4,503 SQL queries and 657 ms to 10 queries and 6 ms. 26 tests, CI green including Docker, [release v0.4.1](https://github.com/fernandurgt/eventpilot/releases/tag/v0.4.1).

### [MusicDesk](https://github.com/fernandurgt/musicdesk) — Python, FastAPI, SQLAlchemy, PostgreSQL

A music teacher's desk: students, timetable, attendance, makeup credits and monthly charges. Idempotent charge creation and payments, transactional outbox, Prometheus metrics, JSON logs and a documented scaling path by triggers rather than premature infrastructure.

Measured locally: charges endpoint from 485.81 ms to 66.49 ms, finance summary from 64.27 ms to 4.26 ms. 24 tests, CI green including Docker, [release v0.4.1](https://github.com/fernandurgt/musicdesk/releases/tag/v0.4.1).

---

## How I work

- **Correctness first.** Money and state changes are transactional, idempotent and auditable; retries must never duplicate an effect.
- **Measure before optimising.** Benchmarks, query counts and load tests decide where the bottleneck is; numbers in these repositories are reproducible and labelled with their conditions.
- **Scale by triggers.** Observability, readiness, outbox and connection pooling now; queues, cache and Kubernetes only when a measured bottleneck justifies the cost.
- **Honest limits.** Simulated data is labelled simulated. Each README states what the project does not do yet.

## Core stack

**Backend** — Java 21 · Spring Boot · REST APIs · FastAPI · SQLAlchemy
**Data** — PostgreSQL · SQL · Flyway · Python ETL · Polars · DuckDB
**Quality** — JUnit · pytest · GitHub Actions CI · Docker · Prometheus
**Security** — OIDC/JWT · Argon2id · object-level authorization · rate limiting

---

<div align="center">

Portuguese native · Spanish fluent · English intermediate · Catalan in progress

</div>
