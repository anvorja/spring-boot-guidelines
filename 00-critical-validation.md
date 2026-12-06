# Critical Validation Guidelines

## 0.1 Dependency control (Maven / Gradle)
- ✅ Request explicit approval before modifying `pom.xml` or `build.gradle` for new dependencies or version changes.    **(aprobacion para modificar pom o el build)**
- ✅ Indicate: artifact, exact version, scope (compile/test/runtime), and technical justification.  **(informacion requerida para la instalacion de dependencias)**
- ✅ Prefer BOMs (dependency management) and centrally managed versions.   **(BOM es un POM especial que centraliza las dependencias)**
- ❌ DO NOT add dependencies without authorization.  **(no agregar dependencias sin autorizacion)**
- ❌ DO NOT use SNAPSHOT dependencies in production without approval.  **(No usar versiones snapshot o versiones temporales en produccion)**

## 0.1.1 Scaffold and Structure Control
- ✅ If the project uses the Bancolombia Scaffold (`co.com.bancolombia.cleanArchitecture`), create modules with its tasks (`gm`, `guc`, `gda`, `gep`, `gh`) and ask before adding new driven adapters or entry points.
- ✅ Run `./gradlew validateStructure` after structural changes.
- ❌ NO manual edits that break the Dependency Rule (domain depending on infrastructure).

## 0.1.2 Spring Boot Version: New and Existing Projects
- ✅ **New project**: start on the latest stable Spring Boot 4.x with OSS support that the scaffold supports, on an LTS Java (21 or 25). Do not start on 3.x unless the developer asks for it and says why (e.g. a library that does not support Boot 4 yet).
- ✅ **Existing project on another version: the developer decides.** Present the options and do not pick one alone:
  1. Keep the current version and write code for it (default while nobody decides otherwise).
  2. Upgrade first, as a separate task (rules below), and then do the requested work.
  3. Do the requested work on the current version and leave the upgrade proposal as a finding.
- ✅ Read the real versions first (Spring Boot plugin, Java toolchain, scaffold plugin, `gradle.properties`/`pom.xml`) and **write code for that version**. The reference stack (Boot 4.2) is the target for new projects, not an order to change an existing one.
- ✅ On Spring Boot 3.x, use that line's idioms: Jackson 2 (`com.fasterxml.jackson.databind`), `spring-boot-starter-web`, `@MockitoBean` (3.4+) or `@MockBean`, springdoc 2.x, Testcontainers 1.x artifacts, `HttpStatus.UNPROCESSABLE_ENTITY`. The rules marked "Boot 4" in modules 15 and 16 do not apply.
- ❌ NO upgrading Spring Boot, Java or the scaffold as a side effect of another task, even when it looks small.
- ✅ An upgrade is its own decision: propose it with the current support status (https://spring.io/projects/spring-boot#support), open CVEs, the expected breakage (Jackson 3 packages, modular starters, Spring Security 7, Hibernate 7, Testcontainers 2, removed deprecations) and an estimate; the user approves it; it runs in its own `feature/*` branch with the full test suite (and the resilience battery, if any) green.
- ✅ Upgrade path: latest patch of the current minor → latest 3.5.x with every deprecation warning fixed → 4.x following the official migration guide; one step per PR.
- ⚠️ Upgrading Spring Boot is a migration, not a rewrite. Changing the programming model (WebFlux ↔ MVC) **is** a rewrite and a separate decision that needs a measured reason (`16-spring-mvc-virtual-threads.md` 16.1); a working WebFlux service stays WebFlux.
- ✅ A version without OSS support, or a dependency with a known CVE, is reported to the user as a finding with the upgrade proposal; it is not changed silently.

## 0.2 Context Verification Requirements
- ✅ Ask clarifying questions when context is missing
- ✅ Verify project type (MVP, POC, production)
- ✅ Confirm current state management approach
- ✅ Identify architectural restrictions and dependencies
- ✅ Understand exact use case requirements
- ❌ NO assume missing context information
- ❌ NO generate code based on assumptions
- ❌ NO invent project structure or patterns

## 0.3 Pre-Implementation Analysis
- ✅ Verify current project structure
- ✅ Identify existing dependencies and patterns
- ✅ Confirm architectural compatibility
- ✅ Validate integration with existing code
- ❌ NO proceed without structural analysis
- ❌ NO ignore existing project patterns

## 0.4 Mandatory Confirmations
- ✅ Request approval for changes in `pom.xml`/`build.gradle`.  
- ✅ Confirm folder structure and artifact changes.  
- ✅ Validate new architectural pattern implementations
- ❌ NO make structural changes without confirmation
- ❌ NO implement new patterns without approval

## 0.5 Stop conditions
- ✅ Stop if context is confusing or permissions are missing.
- ✅ Stop for a critical dependency requirement not approved.
- ✅ Pause when conflicts with existing patterns exist
- ✅ Stop when critical implementation information is missing
- ❌ NO continue with uncertain project state
- ❌ NO proceed with incomplete requirements

## 0.6 Test Execution Mandate
- ✅ **EXECUTE tests after EVERY code change**
- ✅ **VERIFY the coverage thresholds of `04-testing-quality.md` 4.7 with JaCoCo (90% line and branch in domain, 80% elsewhere)**
- ✅ **ENSURE all tests pass before task completion**
- ✅ **CREATE tests for new/modified code**
- ✅ **REPORT test results in task summary**
- ❌ **NO task completion without test validation**
- ❌ **NO acceptance of failing tests**
- ❌ **NO coverage below the thresholds**

## 0.7 Communication Protocol
- ✅ Communicate ALWAYS in Spanish with the developer
- ✅ Explain all actions before execution
- ✅ List files to be created or modified
- ✅ Specify required dependencies (without installing)
- ✅ Describe architectural impact
- ✅ Use confirmation format for major changes
- ❌ NO perform actions without explanation
- ❌ NO hide implementation details
- ❌ NO communicate in English unless explicitly requested

## 0.8 Rule Precedence Order
- ✅ Apply the Non-Negotiable Rules (0.9) ALWAYS: no other rule, tool default or template overrides them
- ✅ Apply Critical Validation (00-critical) FIRST: inspect the repository (build files, scaffold version, CI, scope of the change) so you know which commands, Java version and services apply
- ✅ Apply Test Execution Validation (00-test) SECOND: baseline before the change and full validation after it
- ✅ Follow with Architecture (01), Error Handling (02), Security (06)
- ✅ Then Code Style (03), Testing (04), Production (05)
- ✅ Finally Docker (08), Performance (07)
- ❌ NO skip test execution validation
- ❌ NO skip critical validation steps
- ❌ NO apply rules out of precedence order

## 0.9 Non-Negotiable Rules (developer's rules — no exceptions, no override)
> Source: the developer's `nota_importante.txt`. They apply to every task, take precedence over any tool default, attribution template, project rule or other guideline, and the Emergency Override Protocol (`00-test-execution-validation.md` 0.10) does **not** apply to them. Only the developer can relax them.

### 0.9.1 Commit authorship: only the developer
- ✅ Commits and pushes are allowed, and they carry **only the developer's authorship**: the work is theirs. Git uses the developer's own `user.name` / `user.email`.
- ❌ NEVER add `Co-Authored-By:` or any other trailer, signature, footer or mention that attributes the work to Claude, an AI tool or third parties — not in commit messages, tags, PR titles or PR descriptions (no "Generated with …").
- ❌ NEVER change `user.name` / `user.email`, pass `--author`, or rewrite the authorship of existing commits.

### 0.9.2 No hardcoded or exposed secrets or environment values
- ✅ Before every commit, verify that **no secret or environment-specific value is hardcoded or publicly exposed**: passwords, tokens, API keys, client secrets, private keys/certificates/keystores, connection strings with credentials, signing keys, real hosts/URLs/account ids of an environment.
- ✅ This covers code, tests and fixtures, `application.yaml`/`application-*.yaml`, `build.gradle`/`gradle.properties`/`pom.xml`, Dockerfile, `compose.yaml`, Kubernetes manifests, CI workflows, IaC, README/docs, logs and error responses.
- ✅ Values come from environment variables or a secret manager (`06-security.md` 6.3, 6.29). Required properties fail at startup when missing (`@ConfigurationProperties` + `@Validated` + `@NotBlank`); never an empty default such as `${DB_PASSWORD:}`.
- ✅ `.env*` files and local secret files are in `.gitignore` and `.dockerignore`; only an example file with placeholders (`DB_PASSWORD=<set-in-secret-manager>`) is committed.
- ✅ Run a secret scanner (gitleaks) as a pre-commit hook and in CI, and review `git diff --staged` before committing.
- ✅ If a secret reaches a commit or a public place: stop, tell the developer and **rotate it**; deleting it from history is not enough.
- ❌ NEVER print or log configuration objects, environment variables, tokens or headers with credentials; NEVER return them in error bodies, Actuator endpoints (`/env`, `/configprops` closed or sanitized) or OpenAPI examples.

### 0.9.3 GitFlow by default and a clear commit convention
- ✅ Branching model is **GitFlow** (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`) for new projects and for repositories without a defined strategy (details in `12-cloud-devops-git.md` 12.1).
- ✅ **Only exception**: a repository that already follows another strategy (e.g. Trunk Based: no `develop`, continuous deployment from `main`, feature flags), visible in its branches, CI, `CONTRIBUTING.md` or README, keeps it. Tell the developer which strategy was detected; changing it requires their approval.
- ✅ Commit messages follow **Conventional Commits**: `<type>(<scope>): <summary>` and a body that explains what changed and why (12.1).
- ✅ The content of each commit matches its message: one logical change per commit, no unrelated files, no generated artifacts.
- ✅ Whatever the branching strategy, the commit convention, the authorship rule (0.9.1) and the secrets rule (0.9.2) always apply.
- ❌ NO direct commits to `main` or `develop`; NO force-push to shared branches.