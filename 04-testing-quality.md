# Testing and Quality Guidelines

## 4.0 API Component Testing
- ✅ Implement component/integration tests
- ✅ Test APIs from consumer perspective
- ✅ Cover main business flows
- ✅ Use `@SpringBootTest` + `WebTestClient`/`MockMvc`/REST Assured
- ❌ NO depend only on unit tests
- ❌ NO test only internal implementation

## 4.1 Testing Frameworks
- ✅ Use JUnit 5 for unit and integration tests.  
- ✅ Use Mockito for mocks/stubs; in Spring tests use `@MockitoBean`/`@MockitoSpyBean` (`@MockBean` no longer exists in Spring Boot 4).  
- ✅ Use Testcontainers 2 for external dependencies (PostgreSQL, Kafka, RabbitMQ, Redis; artifacts `org.testcontainers:testcontainers-<module>`) wired with `@ServiceConnection`, and LocalStack for AWS (DynamoDB, SQS, S3).
- ✅ Use `StepVerifier` (reactor-test) for `Mono`/`Flux`.
- ✅ Use AssertJ for fluent assertions.
- ✅ Domain/use case tests are pure unit tests with mocked gateways — no Spring context.  

## 4.2 Test Name Structure
- ✅ Method names format: `when[Condition]_should[ExpectedBehavior]`.
- ✅ Or use `@DisplayName("When [scenario], should [expected behavior]")`. 
- ✅ Include: condition, action, expected result
- ✅ Make names descriptive and specific
- ✅ Facilitate test purpose understanding
- ❌ NO use generic or ambiguous names
- ❌ NO omit test context

## 4.3 AAA Pattern
- ✅ Arrange: setup data and mocks
- ✅ Act: execute function under test (1 line)
- ✅ Assert: verify expected result (1 line)
- ✅ Visually separate the 3 sections
- ❌ NO mix phases
- ❌ NO make multiple actions or assertions

## 4.4 Java Version Consistency
- ✅ Define JDK version explicitly in `pom.xml` or `build.gradle`. 
- ✅ Use same version in development, testing, production
- ✅ Document required version in README
- ✅ Use toolchains in Maven/Gradle for reproducible builds.  
- ❌ NO allow inconsistent versions between environments
- ❌ NO ignore version differences

## 4.5 Avoid Global Test Fixtures
- ✅ Create specific data for each test
- ✅ Clean data after each test
- ✅ Use factories or builders for test data
- ✅ Keep tests independent
- ❌ NO share data between tests
- ❌ NO depend on test execution order
- ❌ NO `@Disabled` tests without a ticket

## 4.6 Tag Tests
- ✅ Use `@Tag("unit")`, `@Tag("integration")`, `@Tag("e2e")`.  
- ✅ Allow selective test execution
- ✅ Categorize by speed and type
- ✅ Facilitate CI/CD with different testing levels
- ❌ NO execute all tests always
- ❌ NO mix test types without categorization

## 4.7 Test Coverage
- ✅ **Single definition of the thresholds** (other files refer here): **90% line and 90% branch coverage in `domain/model` and `domain/usecase`**, 80% minimum on the rest of the code **measured separately** (a highly covered domain must not hide an adapter below 80%), with JaCoCo; enforce the rest with a JaCoCo rule on the infrastructure modules or the Sonar quality gate on new code.
- ✅ Enforce the domain threshold in the build, not by convention: `jacocoTestCoverageVerification` with `LINE` and `BRANCH` `COVEREDRATIO` minimum `0.90` on the domain modules, bound to `check`.
- ✅ Use realistic thresholds from the start; raise them, never lower them to make a build pass.
- ✅ Aim for 100% on business rules and error paths; cover both branches of every `if`/`switch` and every error code.
- ✅ Mutation testing (Pitest) is optional and runs only the unit tests (exclude `*Integration*`); document every exclusion.
- ❌ NO use coverage as only quality metric
- ❌ NO ignore quality for coverage

## 4.8 Production-like E2E Environment
- ✅ Use Docker for environment consistency
- ✅ Include all external dependencies
- ✅ Simulate production conditions
- ✅ Use docker-compose for orchestration
- ❌ NO test only in development environment
- ❌ NO ignore infrastructure differences

## 4.9 Static Analysis Refactoring
- ✅ Use SonarQube, SpotBugs, PMD for code quality.  
- ✅ Monitor cyclomatic complexity
- ✅ Identify code smells automatically
- ✅ Integrate in CI/CD pipeline
- ❌ NO ignore technical debt
- ❌ NO postpone refactoring indefinitely

## 4.10 Mock External HTTP Services
- ✅ Use WireMock or OkHttp MockWebServer.  
- ✅ Simulate different response scenarios
- ✅ Test external service error handling
- ✅ Include timeouts and delays in mocks
- ❌ NO depend on real services in tests
- ❌ NO test only happy paths

## 4.11 Test Middlewares in Isolation
- ✅ Test Spring `Filters`, `Interceptors`, and `Aspects` independently. 
- ✅ Mock `HttpServletRequest`/`HttpServletResponse`.  
- ✅ Verify specific middleware behavior
- ❌ NO test middlewares only in full context
- ❌ NO ignore edge cases in middlewares

## 4.12 Port Configuration
- ✅ Fixed port in production for configuration
- ✅ Random port in tests to avoid conflicts
- ✅ Use `server.port=0` / `RANDOM_PORT` for automatic assignment in tests
- ✅ Allow parallel test execution
- ❌ NO hardcode ports in tests
- ❌ NO create port conflicts

## 4.13 Test Directory Structure
- ✅ Follow `src/test/java` mirroring `src/main/java`.  
- ✅ Separate packages for `unit`, `integration`, `e2e`, `performance`.  
- ✅ Keep test files organized by business domain
- ❌ NO mix different test types in same directory
- ❌ NO place tests randomly without structure

## 4.14 Test Five Possible Outcomes
- ✅ Test: response, state change, external API call, queue message, observability
- ✅ Cover all code paths
- ✅ Include edge cases and errors
- ✅ Verify side effects
- ❌ NO test only happy path
- ❌ NO ignore indirect outcomes

## 4.15 Testing in Clean Architecture
- ✅ Test pyramid: many domain/use case unit tests, fewer adapter integration tests (Testcontainers), few end-to-end.
- ✅ Each driven adapter has an integration test against the real technology (PostgreSQL, DynamoDB Local/LocalStack).
- ✅ Each entry point has a slice test (`@WebMvcTest` with `MockMvcTester`, or `@WebFluxTest`) verifying status codes, validation and error mapping; in Boot 4 the slices live in per-technology test modules (e.g. `spring-boot-webmvc-test`).
- ✅ Architecture tests (`ArchitectureTest` in `app-service`, ArchUnit rules, and `validateStructure`) guard layer boundaries.
- ✅ Use `jacocoMergedReport` when using the scaffold to review coverage across modules; the 90% domain rule is enforced by `check` (4.7).
- ✅ Reactive code: see `14-reactive-webflux.md` 14.11 (`StepVerifier`, virtual time, BlockHound, `@MockitoBean`).

## 4.16 BDD
- ✅ Use Cucumber (`.feature` files in Gherkin) for acceptance scenarios of key business flows; the scaffold's `generateAcceptanceTest` generates a **Karate** subproject (Gherkin-style BDD) in `./deployment/`.
- ✅ Scenarios describe behavior in business language: Given / When / Then.
- ❌ NO UI-detail or implementation-detail steps in scenarios.

## 4.17 Contract and Security Tests
- ✅ Verify authentication/authorization (401/403) with Spring Security Test (`@WithMockUser`, JWT mocks).
- ✅ Use contract tests (Spring Cloud Contract / Pact) when services consume each other.
