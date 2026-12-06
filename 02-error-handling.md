# Error Handling Guidelines

> Production-grade error handling for Java services (Clean Architecture, Spring Boot, WebFlux or MVC).
> Section 2.13 is the reference implementation for WebFlux and 2.14 for Spring MVC (both production); sections 2.1–2.12 are the rules behind them. 2.14 was compiled against Spring Boot 4.2 / Spring Framework 7.1 / Jackson 3.
> See `14-reactive-webflux.md` for reactive pipelines and `15-openapi-springdoc.md` for documenting the error contract.

## 2.1 Async Error Handling
- ✅ For async operations (`CompletableFuture`, Reactor), handle exceptions explicitly and propagate them as error signals.
- ✅ In Reactor use `onErrorMap` to translate technical failures at the adapter, and let domain errors flow to the global handler; use `onErrorResume` only for a real fallback.
- ❌ NO `onErrorResume` that swallows an error and returns a fake value; NO ignoring stream errors.

## 2.2 Custom Exceptions
- ✅ Domain exceptions extend one abstract `DomainException(code, message)` in `domain/model`; **one subclass per business case** (`OrderNotFoundException`, `InvalidStatusTransitionException`).
- ✅ Each subclass declares `public static final String CODE` (stable, `UPPER_SNAKE_CASE`, part of the API contract) and builds a user-safe message from its own parameters.
- ✅ Exceptions are immutable, carry the stable `code` (clients and tests rely on the code, never on the message text) and keep the cause/stack trace when wrapping.
- ✅ Do not throw generic `Exception`/`RuntimeException`; a generic exception can only reach the global handler as an unexpected `500`.
- ❌ NO catching `Exception`/`Throwable` to swallow it; NO empty catch blocks.
- ❌ NO HTTP status, framework types or user-interface wording decisions inside domain exceptions (see 2.12).

## 2.3 Expected vs Unexpected Errors
- ✅ **Expected** errors are business rule violations, invalid input, missing resources, authorization failures and downstream outages that were anticipated: they have a `DomainException` (or a validation exception), a stable code and a documented HTTP status.
- ✅ **Unexpected** errors (bugs, `NullPointerException`, driver failures nobody mapped) become a generic `500` with a fixed message; the full exception is logged with its stack trace and triggers an alert.
- ✅ Fatal JVM errors (`OutOfMemoryError`, `StackOverflowError`) are never caught; the orchestrator (health checks, ECS/Kubernetes) restarts the instance.
- ❌ NO treating all errors equally: expected ones are `warn` without stack trace, unexpected ones are `error` with it.
- ❌ NO continuing with a state that cannot be trusted; NO `System.exit` in request-handling code.

## 2.4 Centralized Error Handling
- ✅ **One** component converts exceptions into HTTP responses; handlers, use cases and adapters do not format errors.
- ✅ WebFlux functional endpoints: a `@Component @Order(-2)` class extending `AbstractErrorWebExceptionHandler` (see 2.13). Annotated controllers (MVC or WebFlux): `@RestControllerAdvice` with `@ExceptionHandler`.
- ✅ The handler logs, builds the body and decides the status in one place; the response never contains a stack trace, internal class names, SQL, host names or the message of an unexpected exception.
- ✅ Authentication/authorization failures raised by Spring Security (401/403) use the same JSON error body (see 2.13).
- ❌ NO duplicate error handling logic; NO per-handler `try/catch` or `onErrorResume` that builds its own error response.

## 2.5 Document API Errors
- ✅ Every error the API can return is documented in OpenAPI with the real `ErrorResponse` schema, code and description (`15-openapi-springdoc.md`).
- ✅ The documented status set must match the error catalog; a contract test checks it.
- ❌ NO leaving errors undocumented; NO documenting a body the API does not send.

## 2.6 Failure of the Process vs Failure of a Request
- ✅ A failing request returns an error response and the service keeps serving; a failing instance (cannot reach its database at startup, invalid mandatory configuration) fails fast at startup so the orchestrator does not route traffic to it.
- ✅ Health probes (`/actuator/health/readiness`) reflect the dependencies the service cannot work without; a readiness failure removes the instance from the load balancer.
- ❌ NO ignoring unfamiliar errors; NO hiding a broken dependency behind a healthy probe.

## 2.7 Mature Logger Usage
- ✅ Use SLF4J + Logback/Log4j2 with structured (JSON) output in production, with correlation IDs in the MDC.
- ✅ Log expected errors once at `warn` (code, status, path) and unexpected ones once at `error` with the exception, **at the global handler**.
- ✅ Never log tokens, passwords, secrets or personal/financial data (see `06-security.md`); message bodies are not logged.
- ❌ NO `System.out`/`printStackTrace` in production; NO write directly to files; NO logging and rethrowing the same exception at every layer.

## 2.8 Test Error Flows
- ✅ Test negative scenarios as much as positive ones: each `DomainException` → status and code; invalid body → `400` with field details; missing/invalid token → `401`; wrong role → `403`; unexpected exception → generic `500` without internals.
- ✅ Keep the error catalog complete: a unit test checks that every domain code (ideally every `DomainException` subclass found on the classpath) is mapped in `ErrorCatalog`, so the `422` default is never reached silently.
- ✅ Assert the **code**, never the message text.
- ❌ NO testing only success cases.

## 2.9 APM for Error Discovery
- ✅ Implement proactive monitoring (Micrometer, Prometheus, Grafana, CloudWatch, New Relic, Datadog) with alerts on `5xx` rate, circuit breakers open and DLQ depth.
- ❌ NO depending only on manual log reading.

## 2.10 Fail-Fast Validation
- ✅ **Shape** (required, format, range, length) is validated at the entry point with Bean Validation (`jakarta.validation`) on the request DTO, reporting **all** violations at once as one `400` with per-field details.
- ✅ **Meaning** (business invariants and rules) is validated in the domain, which throws a `DomainException` (see `14-reactive-webflux.md` 14.3).
- ❌ NO invalid data reaching persistence; NO duplicate rules in both layers; NO hand-written parsing/validation scattered in handlers.

## 2.11 Async and Messaging Error Handling
- ✅ Consumers (SQS/Kafka/RabbitMQ): process, then acknowledge; on failure retry with backoff and finally send to a Dead Letter Queue/Topic.
- ✅ Make consumers idempotent (conditional writes, state checks, event ids).
- ✅ Lambdas with SQS return partial batch failures; log the message id and error type, never the body.
- ❌ NO acknowledging a message before it is processed; NO ignoring stream errors.

## 2.12 Domain Errors in Clean Architecture
- ✅ Define domain/business exceptions in `domain/model` with **no HTTP concepts** (no status, no framework types).
- ✅ Map them to HTTP status/codes only in the entry point, through an `ErrorCatalog` (code → status).
- ✅ Adapters translate technical exceptions (SQL, AWS SDK, HTTP client, timeouts, open circuit breaker) into domain or technical exceptions; vendor exceptions never reach use cases.
- ❌ NO `httpStatus` field on domain exceptions.

## 2.13 Reference Implementation (WebFlux, production)
> On Spring Boot 4 the Jackson types come from Jackson 3: `tools.jackson.databind.*` (`ObjectMapper`/`JsonMapper`, `PropertyNamingStrategies`, `@JsonNaming` in `tools.jackson.databind.annotation`); `@JsonInclude` stays in `com.fasterxml.jackson.annotation`.

**Domain — base and cases**
```java
public abstract class DomainException extends RuntimeException {
    private final String code;
    protected DomainException(String code, String message) { super(message); this.code = code; }
    public String getCode() { return code; }
}

public class OrderNotFoundException extends DomainException {
    public static final String CODE = "ORDER_NOT_FOUND";
    public OrderNotFoundException() { super(CODE, "No order exists with the given identifier"); }
}
```

**Entry point — error body (public contract, `snake_case`)**
```java
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
@JsonInclude(JsonInclude.Include.NON_NULL)
public record ErrorResponse(String code, String message, int status, Instant timestamp, String path,
                            Map<String, String> details) { }
```

**Entry point — the only place that knows both worlds**
```java
public final class ErrorCatalog {
    public static final String VALIDATION_FAILED = "VALIDATION_FAILED";
    public static final String BAD_REQUEST = "INVALID_REQUEST";
    public static final String UNAUTHENTICATED = "UNAUTHENTICATED";
    public static final String INTERNAL_ERROR = "INTERNAL_ERROR";
    public static final String INTERNAL_ERROR_MESSAGE = "An internal error occurred. Please try again later.";

    private static final Map<String, HttpStatus> DOMAIN_STATUS = Map.of(
            InvalidOrderDataException.CODE, HttpStatus.BAD_REQUEST,
            OrderNotFoundException.CODE, HttpStatus.NOT_FOUND,
            InvalidStatusTransitionException.CODE, HttpStatus.CONFLICT,
            OrderModifiedException.CODE, HttpStatus.CONFLICT,
            AccessDeniedException.CODE, HttpStatus.FORBIDDEN,
            DependencyUnavailableException.CODE, HttpStatus.SERVICE_UNAVAILABLE);

    private ErrorCatalog() { }

    public static HttpStatus statusOf(String domainCode) {
        return DOMAIN_STATUS.getOrDefault(domainCode, HttpStatus.UNPROCESSABLE_ENTITY);   // unmapped code: the test in 2.8 fails first
    }
}
```

**Entry point — global handler**
```java
@Slf4j
@Component
@Order(-2)                       // before Spring Boot's default error handler
public class GlobalErrorHandler extends AbstractErrorWebExceptionHandler {

    public GlobalErrorHandler(ErrorAttributes attributes, WebProperties webProperties,
                              ApplicationContext context, ServerCodecConfigurer codecs) {
        super(attributes, webProperties.getResources(), context);
        setMessageWriters(codecs.getWriters());
        setMessageReaders(codecs.getReaders());
    }

    @Override
    protected RouterFunction<ServerResponse> getRoutingFunction(ErrorAttributes attributes) {
        return RouterFunctions.route(RequestPredicates.all(), this::render);
    }

    private Mono<ServerResponse> render(ServerRequest request) {
        Throwable error = getError(request);
        ErrorResponse body = toResponse(error, request.path());
        log(error, body);
        return ServerResponse.status(body.status()).contentType(MediaType.APPLICATION_JSON).bodyValue(body);
    }

    private ErrorResponse toResponse(Throwable error, String path) {
        if (error instanceof DomainException domain) {
            return body(ErrorCatalog.statusOf(domain.getCode()), domain.getCode(), domain.getMessage(), path, null);
        }
        if (error instanceof RequestValidationException validation) {
            return body(HttpStatus.BAD_REQUEST, ErrorCatalog.VALIDATION_FAILED, validation.getMessage(), path, validation.getDetails());
        }
        if (error instanceof ResponseStatusException http && !http.getStatusCode().is5xxServerError()) {
            return new ErrorResponse(ErrorCatalog.BAD_REQUEST, "The request is not valid or not supported",
                    http.getStatusCode().value(), Instant.now(), path, null);
        }
        // Anything else is unexpected: fixed message, nothing internal leaves the service.
        return body(HttpStatus.INTERNAL_SERVER_ERROR, ErrorCatalog.INTERNAL_ERROR, ErrorCatalog.INTERNAL_ERROR_MESSAGE, path, null);
    }

    private void log(Throwable error, ErrorResponse body) {
        if (body.status() >= 500) {
            log.error("Internal error at {}", body.path(), error);                         // stack trace, alert on this
        } else {
            log.warn("Request rejected at {}: {} ({})", body.path(), body.code(), body.status());   // no stack trace
        }
    }
    // body(...) builds new ErrorResponse(code, message, status.value(), Instant.now(), path, details)
}
```

**Entry point — 401 and 403 with the same body (Spring Security)**
```java
@Component
@RequiredArgsConstructor
public class SecurityErrorHandlers implements ServerAuthenticationEntryPoint, ServerAccessDeniedHandler {
    private final ObjectMapper objectMapper;

    @Override  // 401: the reason (missing, expired, tampered token) is never revealed
    public Mono<Void> commence(ServerWebExchange exchange, AuthenticationException ex) {
        return write(exchange, new ErrorResponse(ErrorCatalog.UNAUTHENTICATED, "Sign in with a valid token",
                401, Instant.now(), exchange.getRequest().getPath().value(), null));
    }

    @Override  // 403
    public Mono<Void> handle(ServerWebExchange exchange, org.springframework.security.access.AccessDeniedException denied) {
        var domain = new AccessDeniedException();
        return write(exchange, new ErrorResponse(domain.getCode(), domain.getMessage(), 403, Instant.now(),
                exchange.getRequest().getPath().value(), null));
    }
    // write(...) serializes the body with the ObjectMapper; if serialization fails it writes a minimal {"code": "..."} fallback
}
```
Register it in the security chain for both `exceptionHandling` and `oauth2ResourceServer` (authentication entry point and access denied handler).

**Adapter — translate technical failures once**
```java
private <T> Mono<T> withResilience(Mono<T> call) {
    return call
            .timeout(timeout)
            .retryWhen(Retry.backoff(maxRetries, backoff).filter(this::isTransient)
                    .onRetryExhaustedThrow((spec, signal) -> signal.failure()))
            .transformDeferred(CircuitBreakerOperator.of(circuitBreaker))
            .onErrorMap(error -> !(error instanceof DependencyUnavailableException),
                        error -> new DependencyUnavailableException());      // 503 through the catalog
}
```

**Rules that make it production-safe**
- ✅ Unexpected exceptions always produce the same generic message and `500`; the real cause goes to the log with the request path, never to the client.
- ✅ A domain code missing from the catalog does not crash the handler (`422` default) **and** is caught by the completeness test in 2.8.
- ✅ Validation errors expose field names and rule messages, never the rejected value when it may be sensitive.
- ✅ 4xx are logged at `warn` without stack trace; 5xx at `error` with it; each error is logged once.
- ✅ The error body is identical for domain, validation, authentication, authorization and unexpected errors, and it is what OpenAPI documents (`15-openapi-springdoc.md`).
- ❌ NO `e.getMessage()` of an unmapped exception, SQL, stack traces or class names in a response.
- ❌ NO handler-level `onErrorResume` building responses; NO `@ExceptionHandler` mixed with a functional global handler.

## 2.14 Reference Implementation (Spring MVC, production)
> Same contract as 2.13 (domain exceptions with `CODE`, `ErrorCatalog`, one `ErrorResponse` body), for `@RestController` services (`16-spring-mvc-virtual-threads.md`). Domain classes live in `domain/model`; the rest in the `api-rest` entry point.

**Entry point — catalog** (`HttpStatus.UNPROCESSABLE_CONTENT` replaces the deprecated `UNPROCESSABLE_ENTITY` in Spring Framework 7)
```java
import java.util.Map;
import org.springframework.http.HttpStatus;

public final class ErrorCatalog {
    public static final String VALIDATION_FAILED = "VALIDATION_FAILED";
    public static final String BAD_REQUEST = "INVALID_REQUEST";
    public static final String UNAUTHENTICATED = "UNAUTHENTICATED";
    public static final String ACCESS_DENIED = "ACCESS_DENIED";
    public static final String INTERNAL_ERROR = "INTERNAL_ERROR";
    public static final String INTERNAL_ERROR_MESSAGE = "An internal error occurred. Please try again later.";

    private static final Map<String, HttpStatus> DOMAIN_STATUS = Map.of(
            SeatTakenException.CODE, HttpStatus.CONFLICT);

    private ErrorCatalog() {
    }

    public static HttpStatus statusOf(String domainCode) {
        return DOMAIN_STATUS.getOrDefault(domainCode, HttpStatus.UNPROCESSABLE_CONTENT);
    }
}
```

**Entry point — error body** (Jackson 3 still uses the `com.fasterxml.jackson.annotation` annotations; naming comes from `spring.jackson.property-naming-strategy` or `@JsonNaming`)
```java
import com.fasterxml.jackson.annotation.JsonInclude;
import java.time.Instant;
import java.util.Map;

@JsonInclude(JsonInclude.Include.NON_NULL)
public record ErrorResponse(String code, String message, int status, Instant timestamp, String path,
                            Map<String, String> details) {

    static ErrorResponse of(org.springframework.http.HttpStatusCode status, String code, String message, String path,
                            Map<String, String> details) {
        return new ErrorResponse(code, message, status.value(), Instant.now(), path, details);
    }
}
```

**Entry point — global handler**
```java
import jakarta.servlet.http.HttpServletRequest;
import java.util.LinkedHashMap;
import java.util.Map;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.ErrorResponseException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.ServletRequestBindingException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.HandlerMethodValidationException;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

@RestControllerAdvice
public class GlobalErrorHandler {
    private static final Logger log = LoggerFactory.getLogger(GlobalErrorHandler.class);

    @ExceptionHandler
    ResponseEntity<ErrorResponse> onDomainError(DomainException error, HttpServletRequest request) {
        return respond(ErrorCatalog.statusOf(error.getCode()), error.getCode(), error.getMessage(), request, null);
    }

    @ExceptionHandler
    ResponseEntity<ErrorResponse> onInvalidBody(MethodArgumentNotValidException error, HttpServletRequest request) {
        final Map<String, String> details = new LinkedHashMap<>();
        error.getBindingResult().getFieldErrors()
                .forEach(field -> details.putIfAbsent(field.getField(), field.getDefaultMessage()));
        return respond(HttpStatus.BAD_REQUEST, ErrorCatalog.VALIDATION_FAILED, "The request has invalid fields", request, details);
    }

    @ExceptionHandler
    ResponseEntity<ErrorResponse> onInvalidParameters(HandlerMethodValidationException error, HttpServletRequest request) {
        final Map<String, String> details = new LinkedHashMap<>();
        error.getParameterValidationResults().forEach(result -> result.getResolvableErrors()
                .forEach(e -> details.putIfAbsent(result.getMethodParameter().getParameterName(), e.getDefaultMessage())));
        return respond(HttpStatus.BAD_REQUEST, ErrorCatalog.VALIDATION_FAILED, "The request has invalid fields", request, details);
    }

    @ExceptionHandler({HttpMessageNotReadableException.class, MethodArgumentTypeMismatchException.class,
        ServletRequestBindingException.class})
    ResponseEntity<ErrorResponse> onUnreadable(HttpServletRequest request) {
        return respond(HttpStatus.BAD_REQUEST, ErrorCatalog.BAD_REQUEST, "The request is not valid or not supported", request, null);
    }

    @ExceptionHandler
    ResponseEntity<ErrorResponse> onHttpError(ErrorResponseException error, HttpServletRequest request) {
        final HttpStatusCode status = error.getStatusCode();
        if (status.is5xxServerError()) {
            return onUnexpected(error, request);
        }
        return respond(status, ErrorCatalog.BAD_REQUEST, "The request is not valid or not supported", request, null);
    }

    @ExceptionHandler
    ResponseEntity<ErrorResponse> onUnexpected(Exception error, HttpServletRequest request) {
        log.error("Internal error at {}", request.getRequestURI(), error);
        return respond(HttpStatus.INTERNAL_SERVER_ERROR, ErrorCatalog.INTERNAL_ERROR, ErrorCatalog.INTERNAL_ERROR_MESSAGE,
                request, null);
    }

    private static ResponseEntity<ErrorResponse> respond(HttpStatusCode status, String code, String message,
                                                         HttpServletRequest request, Map<String, String> details) {
        if (!status.is5xxServerError()) {
            log.warn("Request rejected at {}: {} ({})", request.getRequestURI(), code, status.value());
        }
        return ResponseEntity.status(status).body(ErrorResponse.of(status, code, message, request.getRequestURI(), details));
    }
}
```

**Entry point — 401 and 403 with the same body (servlet Spring Security, Jackson 3 `JsonMapper`)**
```java
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import tools.jackson.databind.json.JsonMapper;

/** 401 and 403 with the same body as every other error. Register in exceptionHandling and oauth2ResourceServer. */
public class SecurityErrorHandlers implements AuthenticationEntryPoint, AccessDeniedHandler {
    private final JsonMapper json;

    public SecurityErrorHandlers(JsonMapper json) {
        this.json = json;
    }

    @Override  // 401: the reason (missing, expired, tampered token) is never revealed
    public void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException failure)
            throws IOException {
        response.setHeader("WWW-Authenticate", "Bearer");
        write(response, ErrorResponse.of(HttpStatus.UNAUTHORIZED, ErrorCatalog.UNAUTHENTICATED,
                "Sign in with a valid token", request.getRequestURI(), null));
    }

    @Override  // 403
    public void handle(HttpServletRequest request, HttpServletResponse response, AccessDeniedException denied)
            throws IOException {
        write(response, ErrorResponse.of(HttpStatus.FORBIDDEN, ErrorCatalog.ACCESS_DENIED,
                "You are not allowed to perform this operation", request.getRequestURI(), null));
    }

    private void write(HttpServletResponse response, ErrorResponse body) throws IOException {
        response.setStatus(body.status());
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        json.writeValue(response.getOutputStream(), body);
    }
}
```
Register it in the `SecurityFilterChain` for both `exceptionHandling(...)` and `oauth2ResourceServer(...)`:
```java
http.exceptionHandling(handling -> handling.authenticationEntryPoint(errors).accessDeniedHandler(errors))
    .oauth2ResourceServer(server -> server.jwt(Customizer.withDefaults())
            .authenticationEntryPoint(errors).accessDeniedHandler(errors));
```

**Rules specific to MVC**
- ✅ `@Valid` request records → `MethodArgumentNotValidException`; `@Validated` parameters (path, query) → `HandlerMethodValidationException` (Spring 6.1+): both become `400 VALIDATION_FAILED` with field details, never the rejected value.
- ✅ Spring's own `ErrorResponseException` subtypes (`NoResourceFoundException`, `HttpRequestMethodNotSupportedException`, …) keep their status with the common body.
- ✅ When the service already has a published error contract (field names such as `detail`, status codes the clients rely on), **keep it**: the rules above apply to how it is produced (one handler, stable codes, no internals), and changing the shape is a separate, approved contract change.
- ❌ NO `ProblemDetail`/`spring.mvc.problemdetails.enabled` mixed with this body: choose one contract per service.
