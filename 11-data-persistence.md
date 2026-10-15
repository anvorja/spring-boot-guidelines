# Data and Persistence Guidelines (PostgreSQL, DynamoDB, NoSQL)

## 11.1 General
- ✅ Access data only through domain **gateways** implemented by driven adapters; the domain never sees JPA/DynamoDB types.
- ✅ Choose the store by access pattern: relational (PostgreSQL) for transactional/relational data; DynamoDB for key-based, high-scale access; Redis for cache.
- ✅ Version schema changes with Flyway or Liquibase; never use `ddl-auto=update` outside local development.
- ❌ NO sharing a database between services.

## 11.2 PostgreSQL
- ✅ JPA/Hibernate for imperative apps (`jpa` adapter); R2DBC for reactive apps (`r2dbc` adapter). Don't mix blocking JPA in WebFlux.
- ✅ Declare transactions at the application/use-case boundary or adapter (`@Transactional`); keep them short, with explicit isolation and `readOnly = true` for queries.
- ✅ Lazy fetching by default; avoid N+1 (`JOIN FETCH`, `@EntityGraph`); use projections/DTOs for read models.
- ✅ Create indexes from query patterns; use optimistic locking (`@Version`) for concurrent updates.
- ✅ Tune HikariCP (`maximumPoolSize`, timeouts) and use credentials from a secret manager.
- ❌ NO `FetchType.EAGER` on collections; NO entity exposure outside the adapter; NO long transactions around remote calls.

## 11.3 DynamoDB
- ✅ Design the table from access patterns first (partition key, sort key, GSIs); single-table design when justified.
- ✅ Choose high-cardinality partition keys to avoid hot partitions.
- ✅ Use `Query` over `Scan`; use conditional writes (`ConditionExpression`) for idempotency and optimistic locking.
- ✅ Use `TransactWriteItems` for multi-item atomicity; `BatchWriteItem` with retry for unprocessed items.
- ✅ Use the AWS SDK v2 Enhanced (async for reactive) client; configure TTL, on-demand vs provisioned capacity, and PITR.
- ✅ Test with Testcontainers/LocalStack or DynamoDB Local.
- ❌ NO unbounded `Scan` in request paths; NO assuming cross-item transactions without `TransactWriteItems`.

## 11.4 Other NoSQL / Cache
- ✅ MongoDB (`mongodb` adapter) for document models; Redis (`redis` adapter) for cache with TTL and explicit invalidation.
- ✅ Cache only data that tolerates staleness; define key naming and eviction strategy.

## 11.5 Consistency Across Stores
- ✅ Use the Outbox pattern or transactional events to publish events reliably alongside DB writes.
- ✅ Make operations idempotent (idempotency keys) when retries are possible.
- ❌ NO distributed (2PC) transactions; prefer sagas with compensations.
