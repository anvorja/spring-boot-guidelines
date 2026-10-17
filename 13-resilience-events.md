# Resilience and Event-Driven Guidelines

## 13.1 Fault Tolerance (Resilience4j)
- ✅ Wrap every outbound call (REST, DB, queue) with **timeouts**; never use infinite defaults.
- ✅ **Retry** with exponential backoff + jitter, only for idempotent, transient failures.
- ✅ **Circuit Breaker** to stop hammering a failing dependency; define fallback behavior.
- ✅ **Bulkhead** / rate limiter to isolate resources per dependency.
- ✅ Expose resilience metrics (Micrometer) and alert on open circuits.
- ✅ Apply in the driven adapter (e.g. `restconsumer`), not in the domain.
- ❌ NO retrying non-idempotent operations without an idempotency key; NO nested retries multiplying load.

## 13.2 Event-Driven Architecture
- ✅ Use Kafka, RabbitMQ, SQS/SNS or EventBridge through driven adapters (`asynceventbus`, `sqs`) and entry points (`kafka`, `sqs`, `asynceventhandler`).
- ✅ Distinguish **commands**, **events** and **queries**; events are named in the past tense (`OrderCreated`) and immutable.
- ✅ Version event schemas (JSON Schema / Avro) with backward compatibility.
- ✅ Consumers must be **idempotent** and handle duplicates and out-of-order delivery.
- ✅ Configure DLQ/DLT, retry policy and alerting on poison messages.
- ✅ Use Outbox pattern to publish atomically with DB changes; sagas for distributed workflows.
- ❌ NO sharing domain classes between services via events; publish dedicated event DTOs.
- ❌ NO blocking calls inside reactive consumers.

## 13.3 Reactive Commons (`org.reactivecommons`)
> Docs: https://bancolombia.github.io/reactive-commons-java/ — async messaging on Project Reactor + Spring Boot; the scaffold `asynceventbus` adapter and `asynceventhandler` entry point use it.
- ✅ Requirements (current docs): Java 17+ (25 recommended) and Spring Boot 4.
- ✅ Dependency per broker: `org.reactivecommons:async-commons-rabbit-starter` (RabbitMQ) or `org.reactivecommons:async-kafka-starter` (Kafka); the old `-eda` variant is merged into the rabbit starter since 5.x. Pin versions explicitly and ask for approval (see `00-critical-validation.md`).
- ✅ `spring.application.name` is mandatory: it names RabbitMQ queues / the Kafka `group-id`; keep it stable across deployments.
- ✅ Configure `spring.rabbitmq.*` or `spring.kafka.bootstrap-servers` from environment variables; to load credentials from a secret, define a `@Primary` `RabbitProperties`/`KafkaProperties` bean.
- ✅ Supported interactions: send **domain events**, send **commands**, make **async queries**, and register handlers for each (Handler Registry), with optional CloudEvents payloads.
- ✅ Propagate correlation IDs through message headers for tracing.
- ⚠️ Details of the handler/gateway APIs were not reviewed (child pages: Sending a Domain Event/Command, Async Query, Handler Registry, Wildcards, CloudEvent). Read them before generating code.
