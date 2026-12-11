# Fernando Silva

**Java Backend Engineer | Backend Systems | Performance | Scalability | Reliability**

Backend engineer focused on Java and Spring Boot, building systems where data integrity, transactional consistency and predictable performance matter. Based in Spain, open to opportunities in Barcelona.

## Professional focus

- Backend application architecture with Java 21 and Spring Boot
- PostgreSQL, relational data modeling and SQL
- Transactional consistency and financial data integrity
- Concurrency correctness and idempotent operations
- API security, including object-level authorization
- Automated testing, CI and documented engineering decisions
- Performance engineering, reliability and observability

## Featured projects

### Nexo Finance Platform — in design and early development

A shared financial-planning platform designed as a backend engineering project. The current v0.1 baseline establishes the product requirements, domain model, architecture decisions, implementation plan and risk register.

Engineering focus:

- Modular monolith architecture (Java 21, Spring Boot, PostgreSQL — proposed stack)
- Immutable ledger entries with compensating entries instead of destructive updates
- Transactional consistency and financial data integrity
- Idempotent operations and concurrency correctness
- Object-level authorization for shared financial data

Status: design baseline complete; implementation in progress. Capabilities above describe the architecture being built, not a production system.

### [Barcelona Housing Intelligence Platform](https://github.com/fernandurgt/barcelona-housing-intelligence)

A backend and data platform built on official Open Data BCN notarial transaction data (2024–2025, CC BY 4.0), covering 10 districts and 73 neighbourhoods.

Implemented and verifiable in the repository:

- Spring Boot REST API with validation, global error handling and Actuator health checks
- PostgreSQL schema managed with Flyway, analytical SQL views with window functions
- Idempotent Python ETL with data-quality reporting and ingestion provenance
- Response caching, per-IP rate limiting and configurable connection pooling
- k6 load tests in CI — the first run found and led to fixing a real query bug
- Docker Compose, GitHub Actions CI and secret scanning
- [Live dashboard](https://fernandurgt.github.io/barcelona-housing-intelligence/) with documented data caveats

## Core technologies

**Backend Engineering** — Java · Spring Boot · REST APIs
**Databases** — PostgreSQL · SQL · Relational Data Modeling
**Software Engineering** — Domain Modeling · Modular Architecture · Transaction Management · Automated Testing · API Security
**Performance and Reliability** — Caching · Rate Limiting · Load Testing · Idempotency · Concurrency

Currently learning and planned: deeper observability (metrics and tracing), performance profiling under sustained load, and transactional outbox patterns for reliable event publication.

## Current direction

Building Nexo Finance as the next step: a transactional backend where correctness under concurrency, ledger integrity and authorization are the core engineering problems — applying the testing, CI and performance practices already demonstrated in the housing platform.

## Links

- GitHub: [github.com/fernandurgt](https://github.com/fernandurgt)
- Live demo: [Barcelona Housing Intelligence](https://fernandurgt.github.io/barcelona-housing-intelligence/)
