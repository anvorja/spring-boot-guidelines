# Architecture Guidelines

> Perfil objetivo: Clean Architecture / Hexagonal con separación clara entre **dominio, aplicación e infraestructura**.
> La implementación de referencia es el **Scaffold Clean Architecture de Bancolombia** (ver `10-clean-architecture-scaffold.md`).

## 1.1 Clean / Hexagonal Architecture (Ports & Adapters)
- ✅ Apply the **Dependency Rule**: source code dependencies point only inwards (infrastructure → application → domain).
- ✅ Domain defines **ports** (interfaces / gateways); infrastructure provides **adapters** that implement them.
- ✅ Driving side (entry points: REST, Kafka consumers, SQS listeners) calls use cases; driven side (DB, HTTP clients, queues) is reached only through ports.
- ✅ Keep frameworks (Spring, JPA, AWS SDK) at the outer layer; the domain must compile without them.
- ❌ NO annotations or types from Spring Web, JPA, Jackson or AWS SDK in the domain model.
- ❌ NO dependencies from domain/use cases to infrastructure modules.

## 1.2 Layers and Responsibilities
- ✅ `domain/model`: entities, value objects, domain services and **gateway interfaces** (ports).
- ✅ `domain/usecase`: application use cases that orchestrate the model and gateways. One use case = one business intention.
- ✅ `infrastructure/entry-points`: controllers, consumers, listeners. They map request DTOs to domain objects and call use cases.
- ✅ `infrastructure/driven-adapters`: repositories, REST/SOAP clients, messaging, cache, secrets. They implement domain gateways.
- ✅ `applications/app-service`: composition root — Spring configuration, bean wiring of use cases, `main`.
- ❌ NO business rules in controllers or adapters.
- ❌ NO passing web objects (request/response, `ServerWebExchange`) or persistence entities into the domain.
- ❌ NO mixing business logic with technical details.

## 1.3 Mapping Between Layers
- ✅ Each adapter owns its own DTO/entity (`*Data`, `*Entity`, `*Request`, `*Response`) and maps to/from domain objects.
- ✅ Use explicit mappers (MapStruct or hand-written); mappers live in the adapter, never in the domain.
- ❌ NO exposing domain objects directly as public API contracts when the contract must evolve independently.

## 1.4 Package Organization
- ✅ Inside each layer, organize by business capability (`com.company.orders`, `com.company.payments`) when the module grows.
- ✅ The layer split (domain / usecase / infrastructure) takes precedence over grouping by technical role at project root.
- ✅ Use Gradle/Maven modules to **enforce** boundaries at compile time (not only by convention).
- ❌ NO direct dependencies between independent business components; communicate through ports or events.

## 1.5 Shared Utilities
- ✅ Place reusable modules in `helpers/` (or `libraries/`) with their own `build.gradle`.
- ✅ Publish as internal artifacts when reused by several services.
- ❌ NO allowing clients to access internal module functionality.

## 1.6 Environment-Aware, Secure Configuration
- ✅ Allow reading from files AND environment variables (`application.yaml` + `${ENV_VAR}`).
- ✅ Keep secrets outside committed code (AWS Secrets Manager / Azure Key Vault / Vault).
- ✅ Use typed configuration (`@ConfigurationProperties` records) with validation; required keys (secrets, URLs, topic names, group ids) have **no default** so a missing value stops the app at startup; only harmless tuning values get defaults.
- ❌ NO hardcoded configuration in code.

## 1.7 Framework Selection
- ✅ Spring Boot 4 as default: **imperative Spring MVC with virtual threads** for new services (`16-spring-mvc-virtual-threads.md`); reactive **Spring WebFlux** (`14-reactive-webflux.md`) only with a measured reason.
- ✅ Choose imperative vs reactive deliberately: reactive only if the whole call chain is non-blocking (R2DBC, WebClient, DynamoDB async client) and the gain was measured; with virtual threads, MVC matched WebFlux throughput in a measured purchase flow with simpler code.
- ✅ Quarkus for strict startup/RAM constraints; AWS SAM / Serverless for serverless workloads.
- ❌ NO choosing a framework based on partial information.

## 1.8 Java Versions
- ✅ Prefer JDK LTS: 21 or 25 (Spring Boot 4 requires 17+; 21+ for virtual threads, 24+ removes `synchronized` pinning).
- ✅ Document version and use toolchains in CI.

## 1.9 Architecture Verification
- ✅ Validate module references automatically (`./gradlew validateStructure` plus the generated `ArchitectureTest` when using the scaffold; ArchUnit otherwise).
- ✅ Run the architecture check in CI so a boundary violation breaks the build.
- ❌ NO merging code that introduces a forbidden dependency "temporarily".

## 1.10 Design Patterns
- ✅ Apply GoF patterns (Strategy, Factory, Builder, Adapter, Decorator, Observer) only when they remove real complexity.
- ✅ Prefer composition over inheritance; use inheritance/polymorphism for genuine "is-a" relations.
- ✅ Respect SOLID: small interfaces, dependency inversion through gateways.
- ❌ NO pattern for pattern's sake; NO god classes or "Manager/Helper" dumping grounds.
