# Spring MVC With Virtual Threads (imperative services)

> Applies to services built with Spring MVC (scaffold `--type=imperative`, entry point `gep --type=restmvc`).
> Reference stack: Java 21 or 25, Spring Boot 4.2 (Spring Framework 7.1), Jackson 3. Complements `01-architecture.md`, `02-error-handling.md` (2.14), `07-performance.md`, `11-data-persistence.md` and `13-resilience-events.md`.

## 16.1 When to Choose It
- ✅ **Default for new imperative services**: Spring MVC with virtual threads (`spring.threads.virtual.enabled=true`).
- ✅ Measured on a purchase flow with a slow dependency (500 ms, 500 users): MVC with virtual threads and WebFlux gave the same throughput (≈ 410 req/s, p95 ≈ 1.5 s), MVC with platform threads half of it (the 200 Tomcat threads ran out). WebFlux used about a third less memory but forced rewriting use cases and queries and made errors harder to follow.
- ✅ Choose WebFlux (`14-reactive-webflux.md`) only with a measured reason (memory per instance, streaming, backpressure) and a fully non-blocking chain; record the decision and the measurement.
- ❌ NO mixing reactive types into an MVC service "for performance" without measurement.

## 16.2 Virtual Threads: Rules
- ✅ Never pool virtual threads; create them per task (`Executors.newVirtualThreadPerTaskExecutor()`), and let Tomcat, `@Async` and `@Scheduled` use them through `spring.threads.virtual.enabled`.
- ✅ **Bound concurrency explicitly**: threads are no longer the limit, so the database pool and downstream services become it. Use a `Semaphore` with `tryAcquire(timeout)` or `@ConcurrencyLimit` per dependency, and size HikariCP `maximumPoolSize` deliberately (replicas × pool ≤ database limit).
- ✅ On Java 21, a `synchronized` block that blocks (I/O, `wait`) pins the carrier thread: use `ReentrantLock` around blocking work. Java 24+ (JEP 491) removed that pinning; Java 25 is the next LTS.
- ✅ Avoid large per-thread caches in `ThreadLocal` (one per virtual thread); scoped values replace them where available.
- ✅ Blocking calls are fine on virtual threads (`Thread.sleep`, JDBC, JDK `HttpClient.send`); CPU-heavy work still goes to a bounded platform pool.

## 16.3 Controllers (entry point `api-rest`)
- ✅ Thin `@RestController`: request record with Bean Validation (`@Valid`), map to a domain command, call the use case, map the result to a response record. No business decisions, no `try/catch` building responses (2.14).
- ✅ Return `201 Created` with `Location` for creations; `Idempotency-Key` header passed to the use case for repeatable POSTs (`13-resilience-events.md` 13.4).
- ✅ The authenticated principal comes from `@AuthenticationPrincipal Jwt`; ownership checks (BOLA) live in the use case.
- ✅ Versioning: path (`/api/v1`) or Spring Framework 7 API versioning; one strategy per API.
- ❌ NO domain objects as request/response bodies; NO `HttpServletRequest` in use cases.

## 16.4 Outbound HTTP
- ✅ `RestClient`, HTTP interface clients (`@HttpExchange` interfaces registered with `@ImportHttpServices`) or the JDK `HttpClient`, always with connect and read timeouts, inside a driven adapter that implements a domain gateway.
- ✅ Resilience per `13-resilience-events.md` 13.1 (safe-retry rule, budget, breaker, bulkhead); the adapter translates failures to domain exceptions.
- ✅ Propagate `traceparent` (automatic with the Boot-configured `RestClient.Builder`; by hand for a raw JDK `HttpClient`).

## 16.5 Persistence
- ✅ `JdbcClient` (explicit SQL, rows mapped to domain records in the adapter) or Spring Data JPA (`11-data-persistence.md`); both behind domain gateways.
- ✅ Transactions through a `UnitOfWork` port implemented with `TransactionTemplate` in the adapter, so use cases stay free of Spring annotations.
- ✅ Schema with Flyway (versioned migrations, its own lock for several replicas). A hand-run SQL script at startup is acceptable only when the schema is shared with another implementation of the same service; then guard it with a PostgreSQL advisory lock and make every statement idempotent (`IF NOT EXISTS`).

## 16.6 Spring Boot 4 Specifics
> Only for projects already on Spring Boot 4. A project on 3.x keeps its line until an upgrade is approved (`00-critical-validation.md` 0.1.2).
- ✅ Modular starters: `spring-boot-starter-webmvc` (not `-web`), `spring-boot-starter-opentelemetry`, `spring-boot-starter-security-oauth2-resource-server`.
- ✅ Jackson 3: `tools.jackson.databind.*` (`JsonMapper`, `JsonNode`), exceptions extend `JacksonException` (unchecked); annotations stay in `com.fasterxml.jackson.annotation`. When a CVE forces a version, override both groups (`dependenciesOverride` in `10-clean-architecture-scaffold.md` 10.9).
- ✅ Tests: `@MockitoBean`/`@MockitoSpyBean` (`@MockBean` is gone), `MockMvcTester` (AssertJ) for MVC slices, Testcontainers 2 artifacts (`org.testcontainers:testcontainers-postgresql`, …) with `@ServiceConnection`.
- ✅ `HttpStatus.UNPROCESSABLE_CONTENT` replaces `UNPROCESSABLE_ENTITY`.
- ✅ Null-safety annotations: JSpecify (`org.jspecify.annotations.Nullable`).
- ✅ OpenAPI: springdoc 3.x (`springdoc-openapi-starter-webmvc-ui`) is the line for Boot 4 (`15-openapi-springdoc.md`).

## 16.7 Testing
- ✅ Use cases: plain JUnit 5 with in-memory fakes of the gateways (no Spring context).
- ✅ Controllers: `@WebMvcTest` slice with `MockMvcTester`, the security chain and the error handler; assert status, `code` and body shape for each error.
- ✅ Adapters: `@JdbcTest`/`@DataJpaTest` or plain Spring context against PostgreSQL in Testcontainers; contention tests with a virtual-thread executor.
- ✅ Outbound clients: WireMock (slow responses, connection refused, 5xx, malformed body).

## 16.8 Checklist
- [ ] `spring.threads.virtual.enabled=true`; concurrency bounded per dependency; Hikari pool sized for replicas.
- [ ] No blocking work inside `synchronized` on Java 21.
- [ ] Controllers thin, validated records, errors through 2.14.
- [ ] Outbound clients with timeouts and the 13.1 policy.
- [ ] Transactions through the `UnitOfWork` port; schema with Flyway (or the shared-schema exception documented).
- [ ] Boot 4 APIs (Jackson 3, `@MockitoBean`, Testcontainers 2, springdoc 3).
