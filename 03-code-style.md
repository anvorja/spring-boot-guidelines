# Code Style Guidelines

## 3.1 Java Code Analysis Extensions
- ✅ Install and configure **Checkstyle** (enforce code formatting and conventions).  
- ✅ Add **SpotBugs** (static analysis for common bugs).  
- ✅ Use **PMD** (detect unused code, complexity, and bad practices).  
- ✅ Integrate **SonarQube/SonarCloud** for quality gates (coverage, security, smells).  
- ✅ Add **JUnit/Testcontainers rules** in CI pipelines for testing quality.  
- ❌ DO NOT rely only on manual code reviews — enforce automated rules.  

## 3.2 Formatting and conventions
- ✅ Use conventions: `UpperCamelCase` for classes, `camelCase` for methods/variables, `CONSTANTS_UPPER_SNAKE`.  
- ✅ Keep lines ≤ 140 characters.  

## 3.3 Method Naming
- ✅ Use verbs that express intent (`createOrder`, `findByCustomerId`); booleans as `isX`/`hasX`.
- ✅ Keep methods short, single-purpose, ≤ 20 lines when possible (Clean Code).
- ✅ Extract complex lambdas into named methods to ease debugging and profiling.
- ❌ NO boolean flag parameters; NO more than 3 parameters (use a value object).

## 3.4 Naming Conventions
- ✅ lowerCamelCase for variables and methods
- ✅ UpperCamelCase for classes, interfaces and records
- ✅ UPPER_SNAKE_CASE for `static final` constants
- ✅ Packages all lowercase, no underscores
- ✅ Descriptive but concise names
- ❌ NO mix naming conventions

## 3.5 Variable Declaration
- ✅ Use `final` for constants and variables that should not change (immutability).  
- ✅ Use explicit types (`int`, `String`, `List<User>`) for clarity in public APIs.  
- ✅ Use `var` for local variables when type inference improves readability (Java 10+).  
- ❌ DO NOT overuse `var` when it reduces code clarity.  
- ❌ DO NOT mutate variables unnecessarily; prefer immutability where possible.  

## 3.6 Null safety
- ✅ Use `Optional<T>` for return values that may be empty.  
- ✅ Validate nulls at boundaries (controllers/adapters).  

## 3.7 Lombok (if used)
- ✅ Use with moderation; prefer `record` for immutable data (Java 16+) and explicit constructors in critical entities.
- ❌ NO `@Data` on domain entities; prefer `@Getter` + `@Builder` (`toBuilder`) as the scaffold does.  
- ✅ Document usage and justify by performance/productivity.  

## 3.8 Imports
- ✅ Place all imports at file beginning; no wildcard imports
- ✅ Order imports by: Java, javax, org, com (configurable in IDE).  
- ❌ NO unused imports

## 3.9 Module Entry Points
- ✅ Use a `Main` class with a clear `public static void main(String[] args)` as the entry point.  
- ✅ In Spring Boot, use `@SpringBootApplication` as the single entry point.  
- ✅ Define clear public interface
- ✅ Encapsulate internal functionality
- ❌ NO allow direct access to internal files
- ❌ NO expose internal module structure

## 3.10 Equality
- ✅ Use `.equals()` / `Objects.equals()` for objects and strings; `==` only for primitives and enums.
- ✅ Implement `equals`/`hashCode` together (or use `record`).
- ❌ NO comparing strings or boxed types with `==`

## 3.11 Asynchronous Programming
- ✅ Prefer `CompletableFuture` or reactive types (`Mono`, `Flux`) over manual threads.  
- ✅ Use `onErrorResume` for error handling.  
- ✅ Maintain readable and maintainable code
- ❌ DO NOT use nested callbacks (callback hell).  
- ❌ NO create callback hell

## 3.12 Lambdas and Method References
- ✅ Use lambda expressions for short, inline logic.  
- ✅ Use method references (`Class::method`) when concise.  
- ✅ Maintain `this` context explicitly when needed in inner classes. 
- ❌ DO NOT overuse lambdas for complex logic (prefer named methods).
- ❌ DO NOT misuse lambdas where clarity is reduced. 

## 3.13 Avoid Side Effects in Static Initializers
- ✅ Keep side effects inside methods; inject dependencies via constructor.
- ✅ Make code more testable and predictable
- ✅ Use factory patterns when necessary
- ❌ NO complex logic in `static {}` blocks or field initializers
- ❌ NO network/DB calls at class-loading time

## 3.14 Clean Code Principles
- ✅ Intention-revealing names; comments explain *why*, not *what*.
- ✅ Single Responsibility per class/method; DRY, KISS, YAGNI.
- ✅ Prefer constructor injection; classes are `final` and fields `private final` unless there is a reason.
- ✅ Prefer `Optional`, `record`, `sealed` types and streams for expressive, immutable code.
- ✅ Replace magic numbers/strings with constants or enums.
- ❌ NO deep nesting (> 3 levels); use guard clauses and early returns.
- ❌ NO commented-out code or TODOs without a ticket.

## 3.15 Functional and Aspect-Oriented Style
- ✅ Use functional constructs (`Function`, `Predicate`, `Stream`, `Optional`) for pure transformations.
- ✅ Use AOP (`@Aspect`) only for cross-cutting concerns (logging, metrics, auditing); keep aspects small and tested.
- ❌ NO business logic inside aspects; NO side effects inside `map`/`filter`.
