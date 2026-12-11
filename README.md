<div align="center">

# Fernando Silva

### Java Backend Engineer · Spring Boot · Python · SQL · PostgreSQL

Building backend systems where **data integrity, transactional consistency and predictable performance** matter — with **Python data pipelines and AI integration** where they add measurable value.

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

📍 Barcelona, Spain · Open to Junior Java Backend opportunities in Barcelona and the metropolitan area

[LinkedIn](https://www.linkedin.com/in/fernando-silva-83b155a4/) · [GitHub](https://github.com/fernandurgt) · [Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/)

</div>

---

## Featured projects

### Nexo Finance Platform — *in design and early development*

A shared financial-planning platform designed as a backend engineering project. The v0.1 baseline establishes product requirements, domain model, architecture decisions, implementation plan and risk register.

| Engineering focus | Approach |
|---|---|
| Architecture | Modular monolith — Java 21, Spring Boot, PostgreSQL (proposed stack) |
| Financial integrity | Immutable ledger entries with compensating entries, never destructive updates |
| Consistency | Transactional guarantees and idempotent operations |
| Concurrency | Correctness under concurrent shared-account access |
| Security | Object-level authorization for shared financial data |

> Status: design baseline complete, implementation in progress. This describes the architecture being built — not a production system.

### [Barcelona Housing Intelligence Platform](https://github.com/fernandurgt/barcelona-housing-intelligence) — *implemented, live demo*

Backend and data platform on official Open Data BCN notarial transactions (2024–2025, CC BY 4.0): 10 districts, 73 neighbourhoods, 16,645 known residential transactions in 2025.

<div align="center">

[![Barcelona Housing Intelligence dashboard](https://raw.githubusercontent.com/fernandurgt/barcelona-housing-intelligence/main/docs/screenshots/dashboard-hero.png)](https://fernandurgt.github.io/barcelona-housing-intelligence/)

**[▶ Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/)** · **[Source code](https://github.com/fernandurgt/barcelona-housing-intelligence)**

</div>

Implemented and verifiable in the repository:

- **Spring Boot REST API** — validation, global error handling, Actuator health checks
- **PostgreSQL + Flyway** — analytical SQL views with window functions, suppression-aware data model
- **Idempotent Python ETL & AI integration** — data-quality reporting, ingestion provenance and AI enrichment with a deterministic local fallback
- **Performance & reliability** — response caching, per-IP rate limiting, configurable connection pooling
- **k6 load tests in CI** — 25 virtual users, 17,219 requests, p95 1.44 ms, 0% errors; the first run found and fixed a real query bug
- **Delivery** — Docker Compose, GitHub Actions CI, secret scanning

---

## Professional focus

| Area | Focus |
|---|---|
| **Backend architecture** | Java 21, Spring Boot, modular design, REST APIs |
| **Data** | PostgreSQL, relational modeling, SQL, transaction management |
| **Correctness** | Idempotency, concurrency, data integrity, domain modeling |
| **Security** | API security, object-level authorization, validation |
| **Quality** | Automated testing, CI, documented engineering decisions |
| **Performance** | Caching, load testing, profiling, observability |
| **Python & AI integration** | ETL pipelines, data enrichment, LLM API integration with deterministic fallbacks |

## Core technologies

**Backend Engineering** — Java · Spring Boot · REST APIs
**Databases** — PostgreSQL · SQL · Relational Data Modeling
**Software Engineering** — Domain Modeling · Modular Architecture · Transaction Management · Automated Testing · API Security
**Performance and Reliability** — Caching · Rate Limiting · Load Testing · Idempotency · Concurrency
**Python & AI Integration** — ETL Pipelines · Data Quality · AI Enrichment · LLM APIs

*Currently learning / planned:* deeper observability (metrics and tracing), performance profiling under sustained load, transactional outbox patterns.

---

## Current direction

Building **Nexo Finance** as the next step: a transactional backend where correctness under concurrency, ledger integrity and authorization are the core engineering problems — applying the testing, CI and performance practices already demonstrated in the housing platform.

<div align="center">

**Engineering maturity is measured by decisions you can defend.**

[LinkedIn](https://www.linkedin.com/in/fernando-silva-83b155a4/) · [GitHub](https://github.com/fernandurgt) · [Live demo](https://fernandurgt.github.io/barcelona-housing-intelligence/)

</div>
