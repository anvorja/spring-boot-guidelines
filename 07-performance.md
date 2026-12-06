# Performance and Concurrency Guidelines

## 7.1 Don't Block Threads You Must Not Block
- ✅ In WebFlux/Reactor never block the event-loop (netty) threads: no `block()`, `Thread.sleep`, blocking JDBC or blocking file I/O.
- ✅ If blocking is unavoidable, isolate it with `Schedulers.boundedElastic()` (`subscribeOn`/`publishOn`).
- ✅ Use `BlockHound` in tests to detect blocking calls in reactive code; allow only known one-off startup calls through a test-only integration (see `14-reactive-webflux.md` 14.11).
- ✅ For imperative I/O-bound code prefer virtual threads (`spring.threads.virtual.enabled=true`, see `16-spring-mvc-virtual-threads.md` 16.2) over hand-made pools; `CompletableFuture` or Reactor only where they fit the stack.
- ❌ NO CPU-intensive work on request/event-loop threads; offload to a dedicated bounded executor.
- ❌ NO complex regex executed synchronously on user input.

## 7.2 Concurrency and Parallelism
- ✅ Prefer `java.util.concurrent` (`ExecutorService`, `CompletableFuture`, `ConcurrentHashMap`, `Atomic*`, `Semaphore`) over raw `Thread`.
- ✅ Size thread pools explicitly and name their threads; never use unbounded pools.
- ✅ Prefer immutable objects and confinement over shared mutable state; if shared, document the synchronization strategy.
- ✅ Use `parallelStream()` only for CPU-bound, side-effect-free work on large data; never for I/O.
- ✅ Handle backpressure in reactive pipelines (`limitRate`, `onBackpressureBuffer` with bounds, `flatMap` concurrency argument).
- ❌ NO `synchronized` around I/O; NO shared mutable state in singleton beans (Spring beans are singletons by default).
- ❌ NO ignoring `InterruptedException` or swallowing task failures.

## 7.3 Prefer Native Java APIs
- ✅ Use Java Streams API (map, filter, reduce, collect) for collections.
- ✅ Prefer built-in concurrency utilities (Executors, CompletableFuture, java.util.concurrent).
- ✅ Reduce external dependencies.
- ❌ NO using libraries when natives are sufficient.

## 7.4 Data Access Performance
- ✅ Avoid N+1 queries (fetch joins, `@EntityGraph`, batch fetching); verify with query logs in tests.
- ✅ Paginate every collection endpoint; never return unbounded lists.
- ✅ Create indexes from real query patterns; check plans with `EXPLAIN ANALYZE`.
- ✅ Configure connection pools (HikariCP / R2DBC pool) explicitly and align with DB limits.
- ✅ Cache read-mostly data (Caffeine local, Redis distributed) with explicit TTL and invalidation.

## 7.5 Measure Before Optimizing
- ✅ Profile (JFR, async-profiler) and load-test (JMeter via scaffold `generatePerformanceTest --type=jmeter`, Gatling or k6) before tuning.
- ✅ Track latency percentiles (p95/p99), throughput and error rate, not averages.
- ❌ NO premature optimization without a measured bottleneck.
