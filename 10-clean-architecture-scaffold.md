# Scaffold Clean Architecture (Bancolombia) Guidelines

> Docs: https://bancolombia.github.io/scaffold-clean-architecture/docs/intro/
> Plugin Gradle: `co.com.bancolombia.cleanArchitecture` (Java 17+, Gradle 9.2.1+ para v5).

## 10.1 When to Use
- ✅ Use the scaffold for new Java backends that must follow Clean/Hexagonal architecture (Gradle multi-module).
- ✅ Choose project type up front: **imperative** (Spring Boot) or **reactive** (Spring WebFlux / Project Reactor).
- ❌ NO hand-creating module folders that the scaffold can generate.
- ❌ NO migrating an existing project to the scaffold without approval (see `00-critical-validation.md`).

## 10.2 Generated Structure
```
├── applications/app-service     # composition root: main, Spring config, use case beans
├── domain/
│   ├── model                    # entities, value objects, gateways (ports)
│   └── usecase                  # use cases
└── infrastructure/
    ├── driven-adapters/         # repositories, REST clients, queues, cache, secrets
    ├── entry-points/            # REST, Kafka, SQS, GraphQL, gRPC...
    └── helpers/                 # shared utilities for adapters/entry points
```
- ✅ Dependencies flow inwards only; `app-service` is the only module that sees everything.
- ✅ Each module has its own `build.gradle`; Scaffold v5 detects modules automatically from it.

## 10.2.1 Parameters of `cleanArchitecture` (`ca`)
| Parameter | Values | Default |
|---|---|---|
| `--package` | base package | `co.com.bancolombia` |
| `--type` | `imperative` \| `reactive` | `reactive` |
| `--name` | project name | `cleanArchitecture` |
| `--lombok` | `true` \| `false` | `true` |
| `--metrics` | `true` \| `false` | `true` |
| `--mutation` | `true` \| `false` (Pitest plugin in root `plugins`) | `true` |
| `--java-version` | `17` \| `21` \| `25` | `25` |

- ✅ Always pass `--package`, `--type` and `--java-version` explicitly; the defaults (Bancolombia package, reactive, Java 25) rarely match the target project.
- ✅ Set `--java-version` to the LTS agreed for the project (see `01-architecture.md` 1.8).
- ⚠️ Running `ca` on an existing project **overwrites** `settings.gradle`, `build.gradle` and `gradle.properties`. Ask for approval first (see `00-critical-validation.md`).

## 10.3 Gradle Tasks (use the task, not manual edits)
| Task | Alias | Purpose |
|---|---|---|
| `cleanArchitecture --name=<Name>` | `ca` | Generate base project structure |
| `generateModel --name=<Name>` | `gm` | Entity + gateway interface in `domain/model` |
| `generateUseCase --name=<Name>` | `guc` | Use case in `domain/usecase` |
| `generateDrivenAdapter --type=<type>` | `gda` | Driven adapter module |
| `generateEntryPoint --type=<type>` | `gep` | Entry point module |
| `generateHelper --name=<Name>` | `gh` | Helper module |
| `generatePipeline` | `gpl` | CI pipeline in `./deployment/` |
| `generateAcceptanceTest` | `gat` | Acceptance test subproject |
| `generatePerformanceTest` | `gpt` | Performance tests in `./performance-test/` |
| `validateStructure` | `vs` | Check no module reference violates the architecture |
| `deleteModule --module=<name>` | `dm` | Remove a subproject |
| `updateCleanArchitecture` | `u` | Update plugin and dependencies |
| `jacocoMergedReport` | — | Merge JaCoCo data of all subprojects |

- ✅ Run `./gradlew <task> --help` to confirm parameters of the installed plugin version before using them.
- ✅ Run `./gradlew validateStructure` before every commit/PR and in CI.

## 10.4 Mapping Pragma Stack to Scaffold Types
| Need | Scaffold option |
|---|---|
| REST API (imperative) | entry point `restmvc` |
| REST API (reactive) | entry point `webflux` |
| Kafka / SQS / RabbitMQ consumers | entry points `kafka`, `sqs`, `asynceventhandler` |
| PostgreSQL | driven adapter `jpa` (imperative) or `r2dbc` (reactive) |
| DynamoDB | driven adapter `dynamodb` |
| MongoDB | driven adapter `mongodb` |
| Redis cache | driven adapter `redis` |
| Events publishing | driven adapters `asynceventbus` (`--tech rabbitmq\|kafka`), `sqs` |
| Call other services | driven adapter `restconsumer` (`--url`, `--from-swagger`) |
| Secrets (AWS / Vault) | driven adapter `secrets` (`--secrets-backend aws_secrets_manager\|vault`) |
| S3 / KMS | driven adapters `s3`, `kms` |
| Token provider (Cognito) | driven adapter `cognitotokenprovider` |

- ✅ Prefer `r2dbc`/`dynamodb` async clients when the project is reactive; do not mix blocking JPA into a WebFlux app.
- ✅ Use `--secret true` options (jpa, mongodb, redis) so credentials come from Secrets Manager, not from `application.yaml`.

## 10.5 Rules When Working Inside the Generated Project
- ✅ New business logic → `generateUseCase` (+ `generateModel` for entities/gateways), then implement the gateway in a driven adapter.
- ✅ A use case depends only on domain model and gateways; it is exposed as a bean from `app-service` configuration.
- ✅ Entry points convert transport DTOs to domain objects and delegate; no business decisions there.
- ✅ Security (JWT filter, `SecurityWebFilterChain`/`SecurityFilterChain`) lives in the entry-point or `app-service` layer, never in the domain.
- ✅ Tests live next to each module; use `jacocoMergedReport` for the global 80% coverage check.
- ❌ NO adding a dependency from `domain/*` to any `infrastructure/*` module.
- ❌ NO putting `@Service`/`@Component` Spring stereotypes on use cases; instantiate them via configuration so the domain stays framework-free.
- ❌ NO committing generated code you have not reviewed.

## 10.6 Typical Flow
```bash
gradle ca --package=com.company.orders --name=orders --type=reactive --java-version=21
./gradlew gm --name=Order
./gradlew guc --name=CreateOrder
./gradlew gda --type=dynamodb
./gradlew gep --type=webflux
./gradlew validateStructure test jacocoMergedReport
```
