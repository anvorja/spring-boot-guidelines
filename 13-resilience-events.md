# Resilience and Event-Driven Guidelines (Spring Boot implementation)

> **The rules live in the language-agnostic guide `../microservices-resilience/`** (skill `microservices-resilience`): what must hold when a flow fails, why, and how to verify it. This file only says **how to implement them with Spring Boot 4 / Java 21+**; it never redefines them.
> Reference stack: Spring Boot 4.2 (Spring Framework 7.1), Java 21 or 25, Spring MVC with virtual threads (`16-spring-mvc-virtual-threads.md`) or WebFlux (`14-reactive-webflux.md`).

## 13.0 Start With the Promise
- ✅ Rules: `microservices-resilience/00-promise-and-failure-table.md`. Apply it before designing any flow that crosses services or calls a provider.

## 13.1 Fault Tolerance in Spring (timeouts, safe retries, circuit breaker)
> Rules (single definition of when a retry is safe, unknown outcomes, budget, full jitter, breaker counting operations): `microservices-resilience/01-calls-timeouts-retries.md`.
- ✅ **Timeouts on every client**: JDK `HttpClient` (`connectTimeout` + per-request `timeout`), `RestClient`/`WebClient` through their request factory / connector settings (connect and read timeouts); HikariCP `connectionTimeout`, and the PostgreSQL driver `connectTimeout`/`socketTimeout` (in the JDBC URL); Redis `spring.data.redis.timeout` and `connect-timeout`; Kafka `request.timeout.ms`, `delivery.timeout.ms`, `max.block.ms`. Never the library defaults (several are infinite or tens of seconds).
- ✅ **"Request never sent"** with the JDK client = `java.net.ConnectException`, `java.net.http.HttpConnectTimeoutException`; with `RestClient`, a `ResourceAccessException` whose cause is one of those. `HttpTimeoutException` (answer timeout) or a `5xx` after sending mean the other side may have acted.
- ✅ **Retries**, one of:
  - Spring Framework 7 core retry: `@Retryable` (enabled with `@EnableResilientMethods`) or `RetryTemplate`, with `includes`/`predicate` for the safe-retry rule, `maxRetries`, `delay`, `multiplier`, `maxDelay` and `timeout` as the budget. Its `jitter` adds or subtracts a bounded random amount; it is **not** full jitter — use a custom `BackOff` or Resilience4j when full jitter matters (many clients of one dependency).
  - Resilience4j 2.4 (`resilience4j-spring-boot4`, approved dependency): `Retry` with `IntervalFunction.ofExponentialRandomBackoff`, `retryOnException(predicate)`; also `CircuitBreaker`, `Bulkhead`, `TimeLimiter`, with Micrometer metrics.
  - A small, tested hand-written loop (attempts, full jitter, budget) is acceptable when the policy must be shared with another implementation (e.g. a Python twin reading the same Redis breaker keys).
- ✅ **Circuit breaker** wraps the whole retried operation (one failure per operation). **Bulkhead**: `@ConcurrencyLimit` (Spring Framework 7) or a `Semaphore` with `tryAcquire(timeout)`; with virtual threads, concurrency is no longer limited by a thread pool, so bound it explicitly per dependency.
- ✅ Order inside the adapter: circuit breaker → retry with budget → timeout per attempt → translate the final failure once into a domain exception (`DependencyUnavailableException`, 503) with the cause attached.
- ✅ One shared implementation per service (`infrastructure/helpers` or the client adapter module) with its own unit tests: a read is retried on `503`, a write on `ConnectException` and **not** on `HttpTimeoutException`, never on `4xx`, total time within the budget.

## 13.2 Outbox and Events in Spring
> Rules: `microservices-resilience/02-events-outbox-consumers.md` 2.1.
- ✅ The use case runs inside the `UnitOfWork` port (implemented with `TransactionTemplate`, or `@Transactional` on the adapter); the event gateway's adapter writes the outbox row with `JdbcClient`/`JdbcTemplate` in that same transaction. The domain never sees Kafka.
- ✅ The relay is a `@Scheduled` job or a dedicated entry point: `SELECT … FOR UPDATE SKIP LOCKED LIMIT :batch`, publish the batch with `KafkaTemplate`/`KafkaProducer` (`acks=all`, idempotent producer, timeouts), wait for the acknowledgements, then mark the rows; it stores and restores the `trace_context`.
- ✅ Reactive Commons (`org.reactivecommons`, scaffold `asynceventbus`/`asynceventhandler`): see 13.3.

## 13.3 Consumers in Spring
> Rules: `microservices-resilience/02-events-outbox-consumers.md` 2.2–2.5.
- ✅ spring-kafka `@KafkaListener` or a plain `KafkaConsumer` in an entry-point module: `enable.auto.commit=false`, acknowledgement **after** the effect is stored, explicit `auto.offset.reset`, `group.id` from configuration (different per environment).
- ✅ `DefaultErrorHandler` with a bounded `ExponentialBackOff` and a `DeadLetterPublishingRecoverer` to `<topic>.dlq`; non-retryable exceptions (schema violation, business rule) go straight to the DLQ with the failing field, never the value.
- ✅ Validate the payload against the topic schema (e.g. `com.networknt:json-schema-validator`, tolerant reader: unknown properties allowed) before mapping it to a command.
- ✅ Publish with the entity id as key (`kafkaTemplate.send(topic, orderId, payload)`).
- ✅ The service starts without the broker and starts consuming when it appears, without restarts.
- ❌ NO business logic in the listener; NO logging payloads; NO acknowledging before the transaction commits.

### Reactive Commons (`org.reactivecommons`)
> Docs: https://bancolombia.github.io/reactive-commons-java/ — async messaging on Project Reactor + Spring Boot; the scaffold `asynceventbus` adapter and `asynceventhandler` entry point use it.
- ✅ Requirements (current docs): Java 17+ (25 recommended) and Spring Boot 4.
- ✅ Dependency per broker: `org.reactivecommons:async-commons-rabbit-starter` (RabbitMQ) or `org.reactivecommons:async-kafka-starter` (Kafka). Pin versions explicitly and ask for approval (see `00-critical-validation.md`).
- ✅ `spring.application.name` is mandatory: it names RabbitMQ queues / the Kafka `group-id`; keep it stable across deployments.
- ✅ Supported interactions: domain events, commands, async queries and their handlers (Handler Registry), with optional CloudEvents payloads; propagate correlation ids in headers.
- ⚠️ Details of the handler/gateway APIs were not reviewed. Read the official child pages before generating code.

## 13.4 Long-Running Tasks and Idempotency Keys
> Rules: `microservices-resilience/04-sagas-reconcilers.md` 4.3 and `microservices-resilience/03-idempotency-concurrency.md` 3.2.
- ✅ `Idempotency-Key` header read in the controller and passed to the use case; stored with the user and the resulting resource under a unique index `(user_id, idempotency_key)` in the same transaction; a `DuplicateKeyException` on it returns the stored resource.

## 13.5 Sagas in Spring
> Rules: `microservices-resilience/04-sagas-reconcilers.md` 4.1.
- ✅ The state machine is a plain Java `enum` in `domain/model` with its allowed transitions (`canMoveTo`, `moveTo` throwing a `DomainException`); no Spring State Machine in the domain.

## 13.6 Idempotency and Concurrency in Spring
> Rules: `microservices-resilience/03-idempotency-concurrency.md`.
- ✅ Row lock + re-read: `SELECT … FOR UPDATE` through `JdbcClient` inside the unit of work, deciding with the row returned by that query (with JPA: `@Lock(PESSIMISTIC_WRITE)` or optimistic `@Version`).
- ✅ Unique index as last defense; translate `DuplicateKeyException` into a domain conflict in the adapter.
- ✅ Redis holds: `opsForValue().setIfAbsent(key, owner, ttl)`; release with a Lua `DefaultRedisScript` that deletes only if the value is the owner's.
- ✅ Contention tests against real PostgreSQL/Redis (Testcontainers with `@ServiceConnection`), firing N requests at once (`Executors.newVirtualThreadPerTaskExecutor()`).
- ⚠️ A remote call inside a locked transaction holds a pooled connection and the lock for the remote time: keep its timeout short and size the pool for it (`microservices-resilience/03` 3.3).

## 13.7 Reconcilers in Spring
> Rules: `microservices-resilience/04-sagas-reconcilers.md` 4.2.
- ✅ A `@Scheduled(fixedDelayString = "${…}")` entry point (e.g. a `scheduler` entry-point module) that calls a use case; rows taken with `FOR UPDATE SKIP LOCKED`; intervals from configuration and written in one timeline.

## 13.8 Honest Degradation, Replicas and Silent Failures in Spring
> Rules: `microservices-resilience/05-degradation-operations.md`.
- ✅ Adapters throw `DependencyUnavailableException` (503 through `ErrorCatalog`) naming the capability, never an access-denied or a generic 500.
- ✅ Optional Redis cache: catch `DataAccessException`, serve without it, try again on the next call.
- ✅ JWKS cached by `NimbusJwtDecoder`; no key yet → 503, not 401.
- ✅ `server.tomcat.keep-alive-timeout` above the load balancer's idle timeout; `server.shutdown=graceful`; pool math replicas × `maximumPoolSize` + jobs ≤ database limit; schema migrations once (Flyway's lock or a Job).
- ✅ Required properties fail at startup: `@ConfigurationProperties` records with `@Validated` and `@NotBlank`, or `${VAR}` without default; an optional feature disabled by an empty property says so in the log at startup.
- ✅ Readiness of consumers reflects assigned partitions and recent activity (custom `HealthIndicator`).
- ✅ Tracing: `spring-boot-starter-opentelemetry` (Boot 4) with Micrometer Tracing; inject/extract `traceparent` in Kafka headers; store it in the outbox row; return the trace id as `X-Request-Id`.

## 13.9 Resilience Testing in Spring
> Rules: `microservices-resilience/06-resilience-testing.md`.
- ✅ Each service: adapter integration tests with Testcontainers (PostgreSQL, Redis, Kafka) and WireMock for providers, including slow and never-answering responses; the system battery lives in the infrastructure repository.

## 13.10 Checklist
- [ ] The checklist of `microservices-resilience/instructions.md` is satisfied, implemented as described in 13.1–13.9.
