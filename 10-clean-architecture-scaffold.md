# Scaffold Clean Architecture (Bancolombia) Guidelines

> Docs: https://bancolombia.github.io/scaffold-clean-architecture/docs/intro/
> Plugin Gradle: `co.com.bancolombia.cleanArchitecture` (v5: Java 17+, Gradle 9.2.1+).
> Source of truth for flags: the official task pages. Confirm with `./gradlew <task> --help` for the installed plugin version.

## 10.1 When to Use
- ✅ Use the scaffold for new Java backends that must follow Clean/Hexagonal architecture (Gradle multi-module).
- ✅ Choose project type up front: **imperative** (Spring Boot) or **reactive** (Spring WebFlux / Project Reactor).
- ❌ NO hand-creating modules that a scaffold task can generate.
- ❌ NO migrating or running `ca` on an existing project without approval (see `00-critical-validation.md`).

## 10.2 Generated Structure
```
├── applications/app-service     # composition root: main, Spring config, use case beans, ArchitectureTest
├── domain/
│   ├── model                    # entities, value objects, gateways (ports)
│   └── usecase                  # use cases
└── infrastructure/
    ├── driven-adapters/         # repositories, REST clients, queues, cache, secrets
    ├── entry-points/            # REST, Kafka, SQS, GraphQL, gRPC, MCP...
    └── helpers/                 # shared utilities for adapters/entry points
```
- ✅ Dependencies flow inwards only; `app-service` is the only module that sees everything.
- ✅ Each module has its own `build.gradle`; Scaffold v5 detects modules automatically from it (settings convention plugin).
- ✅ Spring Boot plugin is applied to `app-service` only (keep `apply false` in the root `plugins {}`); `bootJar` is named `<root-project-name>.jar`.

## 10.3 `cleanArchitecture` / `ca` — Project Generation
| Parameter | Values | Default |
|---|---|---|
| `--package` | base package | `co.com.bancolombia` |
| `--type` | `imperative` \| `reactive` | `reactive` |
| `--name` | project name | `cleanArchitecture` |
| `--lombok` | `true` \| `false` | `true` |
| `--metrics` | `true` \| `false` | `true` |
| `--mutation` | `true` \| `false` (declares Pitest in root `plugins`) | `true` |
| `--java-version` | `17` \| `21` \| `25` | `25` |

```bash
gradle ca --package=com.company.orders --type=imperative --name=orders --lombok=true --java-version=21
```
- ✅ Always pass `--package`, `--type` and `--java-version` explicitly; defaults (Bancolombia package, reactive, Java 25) rarely match the target project.
- ⚠️ Running `ca` on an existing project **overwrites** `settings.gradle`, `build.gradle` and `gradle.properties`.

## 10.4 Tasks Reference
| Task | Alias | Parameters | Generates / does |
|---|---|---|---|
| `generateModel` | `gm` | `--name` (required) | `Model.java` + `gateways/ModelRepository.java` in `domain/model`, plus test folder |
| `generateUseCase` | `guc` | `--name` (required) | Use case class in `domain/usecase` + test folder |
| `generateDrivenAdapter` | `gda` | `--type` (required) + type params | Module in `infrastructure/driven-adapters` |
| `generateEntryPoint` | `gep` | `--type` (required) + type params | Module in `infrastructure/entry-points` |
| `generateHelper` | `gh` | `--name` (required) | Module in `infrastructure/helpers` |
| `generatePipeline` | `gpl` | `--type=azure\|circleci\|github\|jenkins`, `--mono-repo=true\|false` (default false) | CI config in `./deployment/` |
| `generateAcceptanceTest` | `gat` | `--name` (default `acceptanceTest`) | **Karate** subproject in `./deployment/` |
| `generatePerformanceTest` | `gpt` | `--type=jmeter` | **JMeter** tests in `./performance-test/` |
| `validateStructure` | `vs` | — | Verifies the Dependency Rule between modules |
| `deleteModule` | `dm` | `--module` (required) | Deletes a subproject (destructive) |
| `updateCleanArchitecture` | `u` | `--dependencies=group:artifact,...`, `--git false` | Updates plugin and dependencies in all subprojects |
| `jacocoMergedReport` | — | — | Runs `test` + `jacocoTestReport` and merges coverage |
| `internalTask` | `it` | `--action UPDATE_DEPENDENCIES` | Updater mode (see 10.9) |

- ✅ Commit before `u`, `dm` or any task that rewrites files; review the diff afterwards.
- ✅ Always check the generated names (the docs do not guarantee `--name=Foo` → `FooUseCase`); rename to project conventions if needed.

## 10.5 Driven Adapter Types (`gda --type=...`)
| Type | Purpose | Extra parameters (default) |
|---|---|---|
| `generic` | Empty adapter | `--name` (required) |
| `jpa` | JPA repository (PostgreSQL, imperative) | `--secret` true\|false (false) |
| `r2dbc` | R2DBC PostgreSQL client (reactive) | — |
| `dynamodb` | DynamoDB adapter | — |
| `mongodb` | Mongo repository | `--secret` (false) |
| `redis` | Redis | `--mode` template\|repository (template); `--secret` (false) |
| `binstash` | Bin Stash cache | `--cache-mode` LOCAL\|CENTRALIZED\|HYBRID (LOCAL) |
| `restconsumer` | REST client | `--url`; `--from-swagger` path (`swagger.yaml`) |
| `asynceventbus` | Async event bus | `--eda` true\|false (false); `--tech` rabbitmq\|kafka\|rabbitmq,kafka (rabbitmq) |
| `sqs` | SQS sender | — |
| `s3` | AWS S3 | — |
| `kms` | AWS KMS | — |
| `mq` | JMS MQ sender | — |
| `rsocket` | RSocket requester | — |
| `secrets` | Secrets manager | `--secrets-backend` aws_secrets_manager\|vault (aws_secrets_manager) |
| `secretskafkastrimzi` | Secrets for Kafka Strimzi | `--secret-name` |
| `cognitotokenprovider` | Cognito token generator | — |

- ✅ Values are case-sensitive (`LOCAL`/`HYBRID` upper-case; `template`/`kafka` lower-case); multiple values separated by comma.
- ✅ Prefer `r2dbc`/`dynamodb` (async SDK clients) in reactive projects; don't mix blocking JPA into WebFlux.
- ✅ Use `--secret true` (jpa, mongodb, redis) so credentials come from the secrets manager instead of `application.yaml` (library details in `06-security.md` 6.29).
- ✅ `asynceventbus`/`asynceventhandler` rely on Reactive Commons (see `13-resilience-events.md` 13.3).

## 10.6 Entry Point Types (`gep --type=...`)
| Type | Purpose | Extra parameters (default) |
|---|---|---|
| `restmvc` | REST (Spring MVC) | `--server` tomcat\|jetty (tomcat); `--authorization` (false); `--versioning` HEADER\|PATH\|NONE (NONE); `--swagger` (false); `--from-swagger` (`swagger.yaml`) |
| `webflux` | REST (WebFlux) | `--router` (true); `--authorization` (false); `--versioning` (NONE); `--swagger` (false); `--from-swagger` |
| `graphql` | GraphQL API | `--pathgql` (`/graphql`) |
| `grpc` | gRPC server | — (run `./gradlew :grpc:generateProto` then `:grpc:compileJava` before building) |
| `kafka` | Kafka consumer | — |
| `kafkastrimzi` | Kafka consumer (Strimzi) | `--name`; `--topic-consumer` (`test-with-registries`) |
| `asynceventhandler` | Async event handler | `--eda` (false); `--tech` (rabbitmq) |
| `sqs` | SQS listener | — |
| `mq` | JMS listener | — |
| `rsocket` | RSocket controller | — |
| `mcp` | MCP server | `--name`; `--enable-tools/resources/prompts/security/audit` (all true) |
| `agent` | Reactive A2A agent (Spring AI) | `--name`; `--agent-enable-kafka` (true); `--agent-enable-mcp-client` (true); `--agent-role` collaborative\|supervisor\|hybrid (collaborative) |
| `generic` | Empty entry point | `--name` (required) |

- ✅ For JWT-secured APIs generate with `--authorization=true` and review the generated security config before use (see `06-security.md`).
- ✅ Use `--versioning` for public APIs and `--swagger`/`--from-swagger` for contract-first development.
- ⚠️ `mcp`: never disable `--enable-security`/`--enable-audit` outside development; the task edits `application.yaml` (OAuth2/JWT blocks) and audit needs AOP.
- ⚠️ `agent`: `--agent-enable-mcp-client` and the `spring-ai-adapter` are mutually exclusive.
- ⚠️ `grpc`: inject use cases manually into the generated service implementation.

## 10.7 Mapping the Pragma Stack to the Scaffold
| Need | Scaffold option |
|---|---|
| REST API (imperative / reactive) | `gep restmvc` / `gep webflux` |
| JWT-protected API | `gep ... --authorization=true` (+ Spring Security config) |
| PostgreSQL | `gda jpa` (imperative) / `gda r2dbc` (reactive) |
| DynamoDB | `gda dynamodb` |
| Cache | `gda redis` / `gda binstash` |
| Consume / publish events | `gep kafka\|sqs\|asynceventhandler` / `gda asynceventbus\|sqs` |
| Call other services | `gda restconsumer --url=... --from-swagger=...` |
| Secrets | `gda secrets --secrets-backend=aws_secrets_manager\|vault` |
| CI pipeline | `gpl --type=github\|azure` |
| BDD / acceptance | `gat` (Karate, Gherkin-style) |
| Load tests | `gpt --type=jmeter` |

## 10.8 Architecture Validation
**`validateStructure` rules**
1. `model` has no dependencies.
2. `usecase` depends only on `model`.
3. Infrastructure modules may use any external dependency and depend on `model`/`usecase`, never on `app-service`.

- ✅ BOM-injected dependencies can trigger false positives; whitelist them by name:
```groovy
cleanPlugin {
    modelProps {
        whitelistedDependencies = "my-bom, dep2"
    }
}
```
- ✅ Run `validateStructure` before every commit and in CI.

**ArchUnit (`ArchitectureTest` in `app-service`)** — enabled by default, do not disable (`arch.unit.skip=true` only as a documented, temporary exception).
| Rule | Checks |
|---|---|
| 1.5 | Reactive flows use async AWS SDK clients (`kmsAsyncClient`, not `kmsClient` + `Mono.fromFuture`) |
| 2.2 | Domain classes carry no technical suffixes (`UserDTO` → `User`) |
| 2.4 | Domain/gateways/use cases carry no technology names (`DynamoUserGateway` → `UserGateway`) |
| 2.7 (fields) | Model/use case fields carry no technology names |
| 2.5 | Use cases have only `final` attributes (no shared mutable state) |
| 2.7 (beans) | Beans use `final` fields and constructor injection, not field `@Value` |
- ✅ Tune with `gradle.properties`: `arch.unit.forbiddenDomainSuffixes=dto,request,response` and `arch.unit.forbiddenDomainClassNames=rabbit,sqs,sns,dynamo,aws,postgres,redis,mongo,kafka,...`.

## 10.9 Build, Cache and Quality Configuration
- ✅ Generated `gradle.properties` already enables `org.gradle.caching`, `parallel`, `configuration-cache` (+ `.parallel`); keep them. In ephemeral CI consider `org.gradle.configuration-cache.read-only=true`. Use `integrity-check=true` only to debug.
- ✅ The local build cache lives in `build-cache/` (safe to delete).
- ✅ Force library versions (e.g. CVE fixes) in the root `build.gradle`:
```groovy
dependenciesOverride {
  ensure 'com.fasterxml.jackson.core:jackson-core:2.22.3'   // group:module:version
  ensure 'tools.jackson.core:3.2.3'                         // group:version (whole group)
}
```
- ✅ Override Spring Boot / Sonar / Pitest plugin versions in the root `plugins {}` block (Spring Boot with `apply false`); this is independent of the scaffold plugin version.
- ✅ Quality: `sonar` depends on `jacocoMergedReport` (report: `build/reports/jacocoMergedReport/jacocoMergedReport.xml`); Pitest reports in `build/reports/pitest/` when `info.solidsoft.pitest` is declared. Customize Sonar in the root `sonar { properties {...} }` and Pitest inside `subprojects { pitest {...} }`.
- ✅ Run `./gradlew build jacocoMergedReport` as the global validation command (see `00-test-execution-validation.md`).
- ✅ Updater-only mode: set `onlyUpdater=true` in `gradle.properties`, then `./gradlew it --action UPDATE_DEPENDENCIES` (distinct from `updateCleanArchitecture`).

## 10.10 Migration v4 → v5
- ✅ The project must be on **4.7.3** first; commit/back up, then run from the root `gradle u --git false`.
- ✅ Review the full diff and restore manually what v5 drops: versions in `buildscript.ext`, custom plugins/tasks in root `build.gradle`, custom includes in `settings.gradle`; `main.gradle` is removed (Java version defaults to 17 if missing).
- ✅ Verify with `git diff --check` and `./gradlew build`.

## 10.11 Rules When Working Inside the Generated Project
- ✅ New business logic → `gm`/`guc`, then implement the generated gateway in a driven adapter.
- ✅ Use cases depend only on the model and gateways, expose only `final` fields, and are wired as beans from `app-service`.
- ✅ Use cases are plain classes: **no** `@Service`/`@Component`/`@Bean` in `model` or `usecase`, **no** interface per use case. `UseCasesConfig` registers every class whose name ends in `UseCase`; build constructor dependencies as `final` fields.
- ✅ Infrastructure helpers (`PasswordEncoder`, `ObjectMapper`, token/JWT providers, clients, `Clock`) are **not** found by that scan: declare them by hand with `@Bean` in a `@Configuration` of the infrastructure or `app-service` module.
- ✅ Entry points convert transport DTOs to domain objects and delegate; no business decisions there.
- ✅ Security (JWT filter, `SecurityWebFilterChain`/`SecurityFilterChain`) lives in entry-point or `app-service`, never in the domain.
- ✅ Tests live in each module; coverage thresholds are defined in `04-testing-quality.md` 4.7 (90% line/branch in domain, enforced by `check`; `jacocoMergedReport` for the global view).
- ❌ NO dependency from `domain/*` to any `infrastructure/*` module.
- ❌ NO technology names or DTO suffixes in domain class/field names.
- ❌ NO committing generated code without reviewing it.

## 10.12 Typical Flow
```bash
# imperative (default, 16-spring-mvc-virtual-threads.md); use --type=reactive and gep --type=webflux only with a measured reason
gradle ca --package=com.company.orders --type=imperative --name=orders --java-version=21
./gradlew gm --name=Order
./gradlew guc --name=CreateOrder
./gradlew gda --type=dynamodb
./gradlew gep --type=restmvc --authorization=true --versioning=PATH
./gradlew gpl --type=github
./gradlew validateStructure build jacocoMergedReport
```
