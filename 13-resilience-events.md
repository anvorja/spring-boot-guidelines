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

## 13.3 Reactive Messaging (Reactive Commons)
- ✅ Reactive projects can use Reactive Commons (RabbitMQ) via the scaffold `asynceventbus` adapter.
- ✅ Propagate correlation IDs through event headers for tracing.
