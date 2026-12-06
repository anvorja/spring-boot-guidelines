# Instructions Orchestrator — Spring Boot (Java) Best Practices

```yaml
name: "Spring Boot (Java) Best Practices"
version: "1.3"
applies_to: ["backend", "api", "microservices", "clean-architecture"]
status: "Active"
authors:
  - name: "Java Best Practices Community"
    email: "******"
tags: ["java", "spring-boot-4", "spring-mvc", "virtual-threads", "webflux", "clean-architecture", "hexagonal", "scaffold-bancolombia", "aws", "azure", "kubernetes", "docker", "jwt", "security"]
last_updated: "2026-12-06"
reference_stack: "Java 21/25, Spring Boot 4.2 (Spring Framework 7.1, Jackson 3), Bancolombia scaffold 5.x"
```

## Instructions Management
This project organizes Java best practices into specific modules that should be consulted according to the development context:

### Main Modules
- [00-test-execution-validation.md](./00-test-execution-validation.md) - **TEST EXECUTION VALIDATION - HIGHEST PRIORITY**
- [00-critical-validation.md](./00-critical-validation.md) - **CRITICAL VALIDATION RULES - HIGHEST PRIORITY**
- [01-architecture.md](./01-architecture.md) - Project architecture and structure patterns
- [02-error-handling.md](./02-error-handling.md) - Error handling strategies and patterns
- [03-code-style.md](./03-code-style.md) - Code style and patterns guidelines
- [04-testing-quality.md](./04-testing-quality.md) - Testing and quality assurance practices
- [05-production.md](./05-production.md) - Production deployment and operations
- [06-security.md](./06-security.md) - Security best practices and guidelines
- [07-performance.md](./07-performance.md) - Performance optimization guidelines
- [08-docker.md](./08-docker.md) - Docker and containerization practices
- [09-imports.md](./09-imports.md) - Module import and resolution guidelines
- [10-clean-architecture-scaffold.md](./10-clean-architecture-scaffold.md) - Bancolombia Scaffold Clean Architecture usage and task mapping
- [11-data-persistence.md](./11-data-persistence.md) - PostgreSQL, DynamoDB and NoSQL practices
- [12-cloud-devops-git.md](./12-cloud-devops-git.md) - AWS/Azure, CI/CD, IaC and Git branching
- [13-resilience-events.md](./13-resilience-events.md) - Spring implementation of the resilience rules (retry, breaker, outbox, Kafka, reconcilers); the rules themselves are in `../microservices-resilience/` (skill `microservices-resilience`)
- [14-reactive-webflux.md](./14-reactive-webflux.md) - Reactive pipelines, validation, transactions/outbox, adapters, consumers and reactive testing (WebFlux)
- [15-openapi-springdoc.md](./15-openapi-springdoc.md) - Programmatic OpenAPI documentation with SpringDoc 3.x (Boot 4) for functional endpoints
- [16-spring-mvc-virtual-threads.md](./16-spring-mvc-virtual-threads.md) - Imperative services: Spring MVC with virtual threads, controllers, outbound HTTP, JDBC, Spring Boot 4 specifics

### Non-Negotiable Rules (always, no exceptions)
Defined in `00-critical-validation.md` 0.9; they override any other rule, tool default or attribution template:
1. **Commit authorship**: commits and pushes carry only the developer's authorship. Never `Co-Authored-By`, never attribution to Claude, AI tools or third parties.
2. **No secrets or environment values hardcoded or publicly exposed**, in code, configuration, tests, CI, manifests, docs or logs.
3. **GitFlow** (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`) for new projects and repositories without a strategy; a repository that already uses another one keeps it (the developer is told, and changing it needs approval). **Conventional Commits** with clear names and content always (`12-cloud-devops-git.md` 12.1).

### Load When
Read `00-critical-validation.md` and `00-test-execution-validation.md` always; then only the rows that match the task.

| The task… | Read |
|---|---|
| creates a new service or module, or reorganizes layers | `01`, `10` (scaffold tasks), `09`; `16` (imperative, default) or `14` (reactive) |
| adds or changes an endpoint, request/response or status code | `16` 16.3 (MVC) or `14` (WebFlux), `02` (2.14 MVC / 2.13 WebFlux), `15`, `06` |
| adds a use case or domain rule | `01`, `03`, `04` (unit tests with fakes), `02` 2.2 |
| touches the database, a migration, a repository or transactions | `11`, `16` 16.5, `13` 13.6 |
| calls another service or a provider (HTTP) | `13` 13.1 + `microservices-resilience/01`, `16` 16.4, `02` 2.12 |
| publishes or consumes events (Kafka, RabbitMQ, SQS) | `13` 13.2–13.3 + `microservices-resilience/02`, `03` |
| touches payments, refunds, holds, or anything two actors can change at once | `microservices-resilience/01` 1.3, `03`, `04`; `13` 13.5–13.7 |
| deals with authentication, authorization, secrets or personal data | `06`, `00-critical` 0.9.2 |
| works on a project not on Spring Boot 4, or upgrades Spring Boot, Java, the scaffold or a dependency | `00-critical` 0.1–0.1.2, `16` 16.6, `10` 10.9–10.10 |
| changes Dockerfile, CI, deployment or runtime settings | `08`, `05`, `12` |
| investigates performance or concurrency | `07`, `16` 16.2 |
| writes or fixes tests, coverage or quality gates | `04`, `00-test` |
| commits, branches or opens a PR | `00-critical` 0.9, `12` 12.1 |

### Application Guide
0. **ALWAYS**: Respect the Non-Negotiable Rules (`00-critical-validation.md` 0.9)
1. **ALWAYS FIRST**: Apply `00-critical-validation.md` - Inspect the repository (build files, scaffold version, CI, scope of the change), verify context and get approvals
2. **ALWAYS SECOND**: Apply `00-test-execution-validation.md` - Run the baseline and execute tests for every change with the commands found in step 1
3. **For new projects or architecture**: Consult `01-architecture.md` and `10-clean-architecture-scaffold.md` (generate structure with the scaffold, do not hand-craft it)
4. **For error handling implementation**: Follow `02-error-handling.md`
5. **For code implementation**: Apply `03-code-style.md` and `09-imports.md` guidelines
6. **For testing strategy**: Refer to `04-testing-quality.md`
7. **For production deployment**: Use `05-production.md` and `08-docker.md`
8. **For security implementation**: Apply `06-security.md` throughout development
9. **For performance and concurrency**: Consult `07-performance.md`
10. **For persistence**: Apply `11-data-persistence.md`
11. **For cloud, CI/CD and Git workflow**: Apply `12-cloud-devops-git.md`
12. **For resilience and messaging**: Apply `../microservices-resilience/instructions.md` (what must hold) together with `13-resilience-events.md` (how in Spring)
13. **For imperative (Spring MVC) code — the default**: Apply `16-spring-mvc-virtual-threads.md` together with `02-error-handling.md` (2.14)
14. **For reactive (WebFlux) code**: Apply `14-reactive-webflux.md` together with `02-error-handling.md` (2.13)
15. **For documenting an API**: Apply `15-openapi-springdoc.md`

### Priority Implementation Order
0. **NON-NEGOTIABLE RULES**: authorship, secrets, GitFlow by default + commit convention (00-critical 0.9) - always, no override
1. **CRITICAL VALIDATION**: Always apply (00-critical) first - Context verification and approvals
2. **TEST EXECUTION VALIDATION**: Always apply (00-test) second - Execute and validate tests
3. **Critical**: Architecture (01, 10), Error Handling (02), Security (06)
4. **High**: Code Style (03), Imports (09), Testing (04), Production (05), Data (11), Resilience (13), Spring MVC (16), Reactive WebFlux (14)
5. **Medium**: Docker (08), Performance (07), Cloud/DevOps/Git (12), OpenAPI documentation (15)