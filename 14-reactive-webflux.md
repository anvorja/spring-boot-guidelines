# Reactive WebFlux Guidelines

> Applies to services built with Spring WebFlux, Project Reactor and R2DBC / async AWS SDK clients (scaffold `--type=reactive`).
> Reference stack: Java 21/25, Spring Boot 4.2 (`spring-boot-starter-webflux`, Jackson 3), Scaffold Clean Architecture. Every rule here is meant to be verifiable by tests or by the build.
> Reactive is the exception, not the default: choose it only with a measured reason (`01-architecture.md` 1.7, `16-spring-mvc-virtual-threads.md` 16.1).
> Complements `01-architecture.md`, `02-error-handling.md`, `07-performance.md`, `10-clean-architecture-scaffold.md` and `13-resilience-events.md`.

## 14.1 Reactive Types in the Domain
- ✅ `reactor-core` (`Mono`, `Flux`) is allowed in `domain/model` (gateway signatures) and `domain/usecase`: asynchrony is part of the contract of a port, like `Optional` or `List`.
- ✅ Keep the whole call chain non-blocking: entry point → use case → gateway → R2DBC / `WebClient` / async SDK client → response.
- ❌ NO `spring-boot-*`, `spring-webflux`, `r2dbc`, `slf4j-api`, Jackson or AWS SDK in `domain/*` (the domain `build.gradle` must not declare them).
- ❌ NO `block()`, `blockFirst()`, `blockLast()` or `subscribe()` in use cases, handlers or adapters (`07-performance.md` 7.1 for the rare blocking call: isolate it on `Schedulers.boundedElastic()`).
- ❌ NO interface per use case: use cases are concrete classes with `final` fields and constructor injection (see 10.11).

## 14.2 Declarative Pipelines
- ✅ Express each step with an operator: `map`, `flatMap`, `filter`, `switchIfEmpty`, `zip`, `then`/`thenReturn`, `collectList`; keep each private method to one step.
- ✅ Run independent lookups in parallel with `Mono.zip(a, b, Context::new)`; use `flatMap` only when a step needs the previous result.
- ✅ Defer anything that must happen at subscription time with `Mono.defer` / `Mono.fromCallable` / `Mono.error(Supplier)` (an exception built eagerly is created even if the branch is never subscribed).
- ❌ NO `if`/`throw` scattered inside `map` lambdas; NO side effects inside `map`/`filter` (use `doOnNext` for logging only).
- ❌ NO nested `flatMap` pyramids: extract named private methods that return `Mono<T>`.

```java
public Mono<Order> execute(CreateOrderCommand command) {
    return Mono.fromCallable(() -> requireBasicData(command))      // pure domain validation, throws a DomainException
            .flatMap(this::authorize)                              // reactive rule, Mono.error(...) when denied
            .flatMap(this::loadContext)                            // Mono.zip(customer, productType, Context::new)
            .flatMap(ctx -> orderRepository.save(Order.create(command, ctx))
                    .flatMap(saved -> requestAutomaticReview(saved, ctx)))
            .as(transactionGateway::execute);                      // one transaction for the whole pipeline
}

private Mono<Customer> findCustomer(CreateOrderCommand command) {
    return customerGateway.findByDocument(command.document().trim())
            .switchIfEmpty(Mono.error(CustomerNotFoundException::new));   // absent -> domain error, lazily built
}

private Mono<Order> authorize(...) {
    return securityContext.currentUser()
            .filter(actor -> actor.isCustomer() && actor.document().equals(command.document().trim()))
            .switchIfEmpty(Mono.error(AccessDeniedException::new))
            .thenReturn(command);
}
```

## 14.3 Validation: Two Levels, Each With One Job
- ✅ **Entry point (shape):** Bean Validation (`jakarta.validation`) on the request DTO, run reactively and reported as one error with all violations (see 14.8). Fail fast before touching the domain.
- ✅ **Domain (meaning):** invariants and business rules are pure methods in the model or use case that throw a `DomainException` with a stable code; wrap them with `Mono.fromCallable`/`Mono.defer` so the exception becomes an error signal instead of escaping the pipeline.
- ✅ Rules that need data (uniqueness, ownership, limits) are `flatMap` steps over a gateway call ending in `Mono.error(...)`.
- ✅ Money and rates are `BigDecimal` compared with `compareTo`; never `double`/`float`.
- ❌ NO duplicate rule in both layers: the DTO checks presence/format/range, the domain checks business meaning.

## 14.4 Never Return `null`
- ✅ A reactive method returns `Mono.empty()`, `Mono.just(x)` or `Flux.empty()`; absence is a signal, not `null`.
- ✅ Use `Mono.justOrEmpty(x)` when `x` may be `null`; `Mono.just(null)` throws immediately.
- ✅ Return the meaningful result of a command (the saved entity or an id), not `Mono<Void>`, unless the operation really has no result (event publication, deletion).
- ❌ NO `return null;` where a `Mono`/`Flux` is expected (it fails later, far from the cause, with a `NullPointerException`).

## 14.5 Transactions and Events
- ✅ Expose the transaction as a domain port (`TransactionGateway.execute(Mono<T>)`, implemented with `TransactionalOperator` in the adapter) and apply it with `.as(transactionGateway::execute)`.
- ✅ Write the domain event in the **same transaction** as the state change (transactional outbox) and publish it from a relay; publishing straight to the broker inside the pipeline loses events when the broker is down.
- ✅ Delivery is *at least once*: consumers are idempotent (conditional update, `attribute_not_exists`, status check) and events carry an `id_evento`.
- ✅ A relay shared by several instances claims rows with `FOR UPDATE SKIP LOCKED`.

## 14.6 Entry Points: Router and Handler
- ✅ Functional endpoints: `RouterRest` only maps path + method + handler + OpenAPI docs (see `15-openapi-springdoc.md`); `Handler` runs the pipeline; mapping is done by a MapStruct mapper.
- ✅ Handler pipeline: `bodyToMono` → `switchIfEmpty(error: body required)` → validate → map to command → use case → map to response → `ServerResponse`.
- ✅ Status codes: `201` when a resource is created, `200` with the body on update/read, `204` with no body; JSON for every business response (`MediaType.APPLICATION_JSON`).
- ✅ Every collection endpoint is paginated with explicit limits (page, size 1..N) and a documented default order; never return an unbounded `Flux` to the client.
- ✅ Request/response DTOs are immutable `record`s with an explicit naming strategy (`snake_case` for the public contract); domain objects never cross the API.
- ✅ Handlers do **not** catch exceptions (no `onErrorResume` returning `500` per handler); errors flow to the global handler (`02-error-handling.md` 2.13).
- ❌ NO `ObjectMapper.convertValue` as a mapper; NO business decisions in the handler; NO server-sent events for ordinary lists.

## 14.7 Driven Adapters
- ✅ Prefer explicit, readable queries (`DatabaseClient` / R2DBC repositories with named SQL) for anything beyond CRUD; one adapter implements one gateway.
- ✅ Outbound HTTP (`WebClient`) applies, in this order: **timeout**, **retry with exponential backoff only for transient failures** (timeouts, connection errors, 5xx), **circuit breaker**; whatever fails is translated once with `onErrorMap` to a domain error (e.g. `ServiceUnavailableException`).
- ✅ Interpret the response explicitly (`exchangeToMono`): `2xx` → body, `404` → `Mono.empty()` when absence is meaningful, other status → error; always release or consume the body.
- ✅ Adapters translate technical exceptions (SQL, SDK, HTTP) into domain or technical exceptions; never leak vendor exceptions to use cases.
- ❌ NO `onErrorResume` that swallows the error and returns a fake value.

## 14.8 Request Validation Helper (reference implementation)
```java
@Component
@RequiredArgsConstructor
public class RequestValidator {
    private final Validator validator;                      // jakarta.validation.Validator

    public <T> Mono<T> validate(T request) {
        return Mono.defer(() -> {
            Set<ConstraintViolation<T>> violations = validator.validate(request);
            if (violations.isEmpty()) {
                return Mono.just(request);
            }
            Map<String, String> details = new TreeMap<>();
            violations.forEach(v -> details.put(toSnakeCase(v.getPropertyPath().toString()), v.getMessage()));
            return Mono.error(new RequestValidationException(details));   // one error, every field
        });
    }
}
```

## 14.9 Message Consumers (SQS and similar)
- ✅ Delete/ack a message only after it was processed successfully; on failure it returns to the queue and, after the configured attempts, goes to the DLQ (`13-resilience-events.md`).
- ✅ The queue visibility timeout is longer than the worst-case processing time (and longer than the Lambda timeout when a Lambda consumes it).
- ✅ If the broker does not answer, the listener retries with growing waits instead of dying; the listener can be switched off with a property (`*_LISTENER_ENABLED`) for tests and for instances that must not consume.
- ✅ Lambdas consuming SQS return partial batch failures (`ReportBatchItemFailures`) and the event-source mapping must declare it.
- ❌ NO logging of message bodies (personal and financial data); log the message id and the error type.

## 14.10 Logging in Reactive Code
- ✅ Log in infrastructure (handlers, adapters, listeners) with SLF4J; the domain never logs (no `slf4j-api` in `domain/*`).
- ✅ Use `doOnSubscribe`/`doOnNext`/`doOnSuccess` for trace messages with safe identifiers; never log tokens, passwords or personal data.
- ❌ NO chains of `doOnError` used as error control flow; errors are logged once, at the boundary, by the global handler.

## 14.11 Testing Reactive Code
- ✅ Use cases: plain JUnit 5 + Mockito (`@Mock`, `@InjectMocks`, no Spring context) + `StepVerifier`; mock gateways return `Mono.just`, `Mono.empty()` and `Mono.error(...)`.
- ✅ Cover for every reactive method: success, empty, domain error, and technical error; assert the **error type and code**, not the message text.
- ✅ Time-based flows use `StepVerifier.withVirtualTime(...)` / `thenAwait`; never `Thread.sleep`.
- ✅ Adapters and entry points: integration tests with `WebTestClient` and Testcontainers/LocalStack against the real technology (`04-testing-quality.md` 4.15).
- ✅ Run integration tests with BlockHound; when a library blocks once at startup (e.g. springdoc scanning the classpath, SCRAM hashing in the R2DBC driver) allow only that call through a `BlockHoundIntegration` in test sources and document why.
- ✅ Replace deprecated `@MockBean` with `@MockitoBean` (Spring Boot 3.4+) when a Spring test really needs a mock bean; prefer a real adapter against a container.
- ✅ `ArchitectureTest` (ArchUnit) and `./gradlew validateStructure` run in the build.

## 14.12 Reactive Checklist
- [ ] No `block()`/`subscribe()` and no `null` returns in reactive code.
- [ ] Absence is `Mono.empty()` and is turned into a domain error with `switchIfEmpty(Mono.error(Supplier))` where the business needs it.
- [ ] Each use case is a pipeline of small named steps; independent lookups use `Mono.zip`.
- [ ] Multi-step writes run in one transaction; events go through the outbox.
- [ ] Outbound calls have timeout, selective retry and circuit breaker, and fail with a domain error.
- [ ] Handlers contain no `try/catch`/`onErrorResume`; one global handler formats errors.
- [ ] Tests assert success, empty, domain error and technical error with `StepVerifier`.
