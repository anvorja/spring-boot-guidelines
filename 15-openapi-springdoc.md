# OpenAPI Documentation with SpringDoc (WebFlux functional endpoints)

> Reference stack: `springdoc-openapi-starter-webflux-ui` **3.2.1**, Spring Boot 4.2, Java 21/25. For Spring MVC use `springdoc-openapi-starter-webmvc-ui` 3.x (15.9).
> The API contract is documented **in code, programmatically, outside the business logic**; no OpenAPI annotations on handlers, DTO-less controllers or use cases.
> Complements `02-error-handling.md` (2.5 Document API errors, 2.13 error contract) and `14-reactive-webflux.md` (14.6 router/handler).

## 15.1 Dependency (needs approval, see `00-critical-validation.md` 0.1)
- ✅ Artifact: `org.springdoc:springdoc-openapi-starter-webflux-ui`, exact version managed in the root build (`ext { openApiVersion = '3.2.1' }`), scope `implementation` of the entry-point module only.
- ✅ Lines: **3.x for Spring Boot 4**, 2.x for Spring Boot 3, 1.x for Spring Boot 2. The functional builders (`org.springdoc.core.fn.builders.*`, `SpringdocRouteBuilder`) are the same in 3.x.
- ❌ NO 2.x on Boot 4 and NO `org.springdoc:springdoc-openapi-webflux-ui` (1.x, `javax`).
- ❌ NO springdoc in `domain/*` or `app-service`; it belongs to `infrastructure/entry-points/reactive-web`.

## 15.2 Where Things Live
```
infrastructure/entry-points/reactive-web/src/main/java/<base>/api/
├── RouterRest.java                  # path + method + handler + documentation (one line per endpoint)
├── constants/ApiRoutes.java         # route and query-parameter names as constants
├── documentation/OrderOpenApi.java  # one final class per API: static methods that fill an operation Builder
├── config/OpenApiConfig.java        # OpenAPI bean: Info + security scheme
├── dto/request|response/*           # records; ErrorResponse is the error schema
├── exception/ErrorCatalog.java      # domain code -> HTTP status (what the docs must reflect)
└── <resource>/OrderHandler.java     # no documentation annotations
```
- ✅ One `<Resource>OpenApi` class per API; `final`, private constructor, only `static` methods named after the operation (`createOrder`, `updateOrderStatus`, `listOrders`).
- ✅ The OpenAPI class is passed to the router as a method reference; the handler never imports springdoc.
- ❌ NO `@Operation`, `@ApiResponse`, `@Tag`, `@Parameter` on handlers, controllers or DTOs (the router and the documentation class are the single source).

## 15.3 Router Integration
```java
import static org.springdoc.webflux.core.fn.SpringdocRouteBuilder.route;
import static org.springframework.web.reactive.function.server.RequestPredicates.accept;

@Configuration
public class RouterRest {

    @Bean
    public RouterFunction<ServerResponse> routerFunction(OrderHandler handler) {
        return route()
                .POST(ApiRoutes.ORDER, accept(MediaType.APPLICATION_JSON), handler::createOrder, OrderOpenApi::createOrder)
                .PUT(ApiRoutes.ORDER,  accept(MediaType.APPLICATION_JSON), handler::updateOrderStatus, OrderOpenApi::updateOrderStatus)
                .GET(ApiRoutes.ORDER,  accept(MediaType.APPLICATION_JSON), handler::listOrders, OrderOpenApi::listOrders)
                .build();
    }
}
```
- ✅ Use `SpringdocRouteBuilder.route()` (not `RouterFunctions.route()`) for every documented endpoint; the last argument is the `Consumer<Builder>` with the documentation.
- ✅ Route paths and query-parameter names come from `ApiRoutes` constants, shared by the router, the handler and the documentation.
- ✅ Internal or utility endpoints (health, internal callbacks) can use a second plain `RouterFunction` and stay undocumented on purpose.

## 15.4 Documentation Class (reference implementation)
```java
import static org.springdoc.core.fn.builders.apiresponse.Builder.responseBuilder;
import static org.springdoc.core.fn.builders.content.Builder.contentBuilder;
import static org.springdoc.core.fn.builders.parameter.Builder.parameterBuilder;
import static org.springdoc.core.fn.builders.requestbody.Builder.requestBodyBuilder;
import static org.springdoc.core.fn.builders.schema.Builder.schemaBuilder;
import static org.springdoc.core.fn.builders.securityrequirement.Builder.securityRequirementBuilder;

public final class OrderOpenApi {

    private static final String TAG = "Orders";
    private static final String JSON = MediaType.APPLICATION_JSON_VALUE;
    private static final String CREATED = String.valueOf(HttpStatus.CREATED.value());
    private static final String OK = String.valueOf(HttpStatus.OK.value());
    private static final String BAD_REQUEST = String.valueOf(HttpStatus.BAD_REQUEST.value());
    private static final String UNAUTHORIZED = String.valueOf(HttpStatus.UNAUTHORIZED.value());
    private static final String FORBIDDEN = String.valueOf(HttpStatus.FORBIDDEN.value());
    private static final String NOT_FOUND = String.valueOf(HttpStatus.NOT_FOUND.value());
    private static final String CONFLICT = String.valueOf(HttpStatus.CONFLICT.value());
    private static final String SERVER_ERROR = String.valueOf(HttpStatus.INTERNAL_SERVER_ERROR.value());

    private OrderOpenApi() { }

    public static Builder createOrder(Builder builder) {
        return secured(builder, "Only a CUSTOMER can create an order, and only for themselves")
                .operationId("createOrder")
                .summary("Register an order")
                .description("Creates the order in status PENDING after checking the customer and the product type.")
                .tag(TAG)
                .requestBody(requestBodyBuilder().required(true)
                        .content(contentBuilder().mediaType(JSON).schema(schemaBuilder().implementation(CreateOrderRequest.class))))
                .response(responseBuilder().responseCode(CREATED).description("Order registered")
                        .content(contentBuilder().mediaType(JSON).schema(schemaBuilder().implementation(OrderResponse.class))))
                .response(error(BAD_REQUEST, "Invalid data, unknown product type or amount out of range"))
                .response(error(NOT_FOUND, "The customer is not registered"))
                .response(error(SERVER_ERROR, "Internal error"));
    }

    public static Builder listOrders(Builder builder) {
        return secured(builder, "Only an ADVISOR can list orders")
                .operationId("listOrders")
                .summary("List orders waiting for review")
                .description("Paginated, oldest first.")
                .tag(TAG)
                .parameter(parameterBuilder().name(ApiRoutes.PARAM_PAGE).in(ParameterIn.QUERY)
                        .description("Page, starts at 0").example("0").schema(schemaBuilder().implementation(Integer.class)))
                .parameter(parameterBuilder().name(ApiRoutes.PARAM_SIZE).in(ParameterIn.QUERY)
                        .description("Items per page, 1 to 50 (10 by default)").example("10").schema(schemaBuilder().implementation(Integer.class)))
                .response(responseBuilder().responseCode(OK).description("A page of orders")
                        .content(contentBuilder().mediaType(JSON).schema(schemaBuilder().implementation(PageResponse.class))))
                .response(error(BAD_REQUEST, "Invalid filter, page or size"));
    }

    /** Bearer requirement plus the 401 and 403 every protected endpoint can return. */
    private static Builder secured(Builder builder, String forbiddenDescription) {
        return builder
                .security(securityRequirementBuilder().name(OpenApiConfig.BEARER_SCHEME))
                .response(error(UNAUTHORIZED, "Missing or invalid token"))
                .response(error(FORBIDDEN, forbiddenDescription));
    }

    /** One place builds every error response, always with the real error body schema. */
    private static org.springdoc.core.fn.builders.apiresponse.Builder error(String code, String description) {
        return responseBuilder().responseCode(code).description(description)
                .content(contentBuilder().mediaType(JSON).schema(schemaBuilder().implementation(ErrorResponse.class)));
    }
}
```
- ✅ Always set `operationId` (unique, equals the method name), `summary`, `description`, `tag`, the request body, **every** response the endpoint can produce, and the security requirement when it is protected.
- ✅ Document each status the `ErrorCatalog` can map for that endpoint (400, 401, 403, 404, 409, 503...) plus `500`; a status the code can return but the docs omit is a documentation bug.
- ✅ `error(...)` and `secured(...)` helpers remove the repeated blocks (DRY); constants hold status codes (`String.valueOf(HttpStatus.X.value())`).
- ✅ Every query/path parameter has `name` (from `ApiRoutes`), `in`, `description`, `example` and an explicit schema.
- ✅ Request and response schemas are the real DTO records via `schemaBuilder().implementation(Dto.class)`; JSON names come from the DTO's naming strategy, so docs and wire format cannot drift.
- ❌ NO `org.springframework.web.ErrorResponse` (Spring's interface) as the error schema: use the project's own `ErrorResponse` record, the one the global handler really returns.
- ❌ NO status/description strings copied by hand into each method; NO documentation of endpoints that do not exist or of error bodies the API never sends.

## 15.5 OpenAPI Bean and Security Scheme
```java
@Configuration
public class OpenApiConfig {

    public static final String BEARER_SCHEME = "bearerAuth";

    @Bean
    public OpenAPI ordersOpenApi() {
        return new OpenAPI()
                .info(new Info().title("Orders service").description("Order management").version("v1"))
                .components(new Components().addSecuritySchemes(BEARER_SCHEME, new SecurityScheme()
                        .type(SecurityScheme.Type.HTTP).scheme("bearer").bearerFormat("JWT")));
    }
}
```
- ✅ Declare the bearer scheme once; protected operations reference it through `.security(securityRequirementBuilder().name(BEARER_SCHEME))`.
- ✅ Version the API (`/api/v1/...`) and reflect the version in `Info.version`.

## 15.6 Properties and Exposure
```yaml
springdoc:
  swagger-ui:
    path: "/swagger-ui.html"
  api-docs:
    path: "/v3/api-docs"
```
- ✅ Allow `/v3/api-docs/**`, `/swagger-ui.html`, `/swagger-ui/**` and `/webjars/**` in the security chain only where the docs are meant to be public (local, test).
- ✅ For an internet-facing API in production decide explicitly: disable them in the production profile (`springdoc.api-docs.enabled=false`, `springdoc.swagger-ui.enabled=false`) or put them behind authentication; the contract is also published as an artifact of the build when consumers need it.

## 15.7 Verification
- ✅ A contract test in `app-service` fetches `/v3/api-docs` and asserts, for each operation, the `operationId`, the declared status codes and the security scheme:
```java
client.get().uri("/v3/api-docs").exchange()
        .expectStatus().isOk()
        .expectBody()
        .jsonPath("$.paths['/api/v1/orders'].post.operationId").isEqualTo("createOrder")
        .jsonPath("$.paths['/api/v1/orders'].post.responses['403']").exists()
        .jsonPath("$.components.securitySchemes.bearerAuth.scheme").isEqualTo("bearer");
```
- ✅ When BlockHound runs in integration tests, springdoc scans the classpath the first time `/v3/api-docs` is requested; allow exactly that call in a test-only `BlockHoundIntegration` (`allowBlockingCallsInside("org.springdoc.api.AbstractOpenApiResource", "getOpenApi")`) and register it in `META-INF/services/reactor.blockhound.integration.BlockHoundIntegration`.
- ✅ Review the Swagger UI after adding an endpoint (`/swagger-ui.html`) and execute at least the happy path and one error from it.

## 15.8 Checklist
- [ ] `springdoc-openapi-starter-webflux-ui` (or `-webmvc-ui`) in the line that matches Spring Boot (3.x for Boot 4), approved and pinned.
- [ ] One `final` `<Resource>OpenApi` class per API, referenced from `RouterRest` with `SpringdocRouteBuilder`.
- [ ] No OpenAPI annotations on handlers or DTOs.
- [ ] Every endpoint: `operationId`, `summary`, `description`, `tag`, request body, all responses, security requirement.
- [ ] Error responses use the project's `ErrorResponse` and cover every status the `ErrorCatalog` can return for that endpoint.
- [ ] Contract test over `/v3/api-docs` passes; docs exposure decided for production.

## 15.9 Spring MVC Controllers
- ✅ Artifact `org.springdoc:springdoc-openapi-starter-webmvc-ui` 3.x (Boot 4), in the `api-rest` entry-point module only, approved and pinned like 15.1.
- ✅ Keep the documentation out of the controller: declare the OpenAPI annotations (`@Tag`, `@Operation`, `@ApiResponse` with the `ErrorResponse` schema, `@SecurityRequirement`) on a separate `*Api` interface in `api/documentation/`, and let the `@RestController` implement it; the controller body stays mapping + use case call.
- ✅ Error responses documented with the real `ErrorResponse` and the codes of `ErrorCatalog` (2.14); the same contract test of 15.7 applies.
- ✅ Properties and exposure in production as in 15.6.
