# Security Guidelines

## 6.1 Static Code Analysis for Security
- ✅ Use tools like SpotBugs (with FindSecBugs plugin), PMD, SonarQube security rules.
- ✅ Run FindSecBugs and OWASP Dependency-Check in CI
- ✅ Detect insecure patterns automatically
- ❌ NO ignore security warnings

## 6.2 Rate Limiting
- ✅ Implement rate limiting
- ✅ Configure appropriate limits per IP/user
- ❌ NO allow unlimited requests

## 6.3 Secret Management
> Non-negotiable: `00-critical-validation.md` 0.9.2 — never hardcoded or exposed secrets or environment values.
- ✅ Use environment variables for secrets
- ✅ Never commit credentials
- ✅ Use tools like Vault for secret management
- ❌ NO hardcode passwords or API keys

## 6.4 Query Injection Prevention
- ✅ Use JPA/Hibernate or prepared statements (JdbcTemplate, PreparedStatement).
- ✅ Validate and sanitize user input
- ✅ Use prepared statements
- ❌ NO build queries with string concatenation

## 6.5 Generic Security Practices
- ✅ Implement robust authentication and authorization
- ✅ Use HTTPS for all communications
- ✅ Validate all user input
- ✅ Implement security logging
- ❌ NO trust client input

## 6.6 Secure HTTP Headers and CORS
- ✅ Use Spring Security to configure CSP, HSTS, X-Frame-Options.
- ✅ CORS with an explicit allow-list of origins per environment (from configuration); `allowedOriginPatterns("*")` only for public, credential-less endpoints, never combined with `allowCredentials(true)`.
- ✅ Remove headers revealing server information
- ❌ NO use insecure default headers

## 6.7 Dependency Vulnerability Scanning
- ✅ Automate scans with OWASP Dependency-Check, Snyk, Sonatype OSS Index.
- ✅ Fix vulnerabilities quickly.
- ❌ NO ignore vulnerability alerts

## 6.8 Password Protection
- ✅ Use bcrypt, scrypt, or argon2 for hashing
- ✅ Never store passwords in plain text
- ✅ Use appropriate salt and cost factor
- ❌ NO use MD5, SHA1, or weak algorithms

## 6.9 Output Escaping
- ✅ Sanitize all output going to browser
- ✅ Use libraries like OWASP Java Encoder.
- ✅ Implement CSP to prevent XSS
- ❌ NO trust user input without sanitization

## 6.10 JSON Schema Validation
- ✅ Use JSON Schema for validation
- ✅ Validate structure, types, and ranges
- ✅ Reject invalid payloads immediately
- ❌ NO process JSON without validation

## 6.11 JWT Security
- ✅ Use Spring Security OAuth2 Resource Server (`spring-boot-starter-oauth2-resource-server`) to validate JWTs; avoid hand-rolled parsing.
- ✅ Validate signature (prefer asymmetric RS256/ES256 with JWKS), `iss`, `aud`, `exp`, `nbf`.
- ✅ Short-lived access tokens + refresh token rotation; keep signing keys in a secret manager/KMS.
- ✅ Authorize with roles/scopes (`@PreAuthorize`, `hasAuthority`) at entry points; stateless sessions (`STATELESS`).
- ✅ Implement blocklist for revoked tokens (by `jti`) in Redis/similar when immediate revocation is required.
- ❌ NO `alg: none` or HS256 with weak/shared secrets; NO sensitive data in the payload; NO tokens in URLs or logs.

## 6.12 Brute Force Prevention
- ✅ Implement rate limiting on login
- ✅ Use CAPTCHA after failed attempts
- ✅ Implement temporary account lockout
- ❌ NO allow unlimited login attempts

## 6.13 Non-root User
- ✅ Create dedicated user for application
- ✅ Use USER in Dockerfile
- ✅ Configure minimal necessary permissions
- ❌ NO run as root in production

## 6.14 Payload Size Limits
- ✅ Configure request size limits
- ✅ Configure spring.servlet.multipart.max-request-size and server.tomcat.max-swallow-size.
- ✅ Implement in reverse proxy too
- ❌ NO allow unlimited payloads

## 6.15 Avoid eval Statements
- ✅ Never use reflection with untrusted input.
- ✅ Use safe parsers (Jackson, Gson) instead of eval.
- ❌ NO execute untrusted dynamic code

## 6.16 Prevent Evil RegEx
- ✅ Validate complex regular expressions
- ✅ Use timeouts for regex execution
- ✅ Avoid patterns susceptible to ReDoS
- ❌ NO use unvalidated regex from user input

## 6.17 Safe Class Loading
- ✅ Use explicit classpaths and classloaders.
- ✅ Validate dynamic paths against whitelist
- ✅ Avoid `Class.forName`/reflection with user input
- ❌ NO allow arbitrary module loading

## 6.18 Sandbox Unsafe Code
- ✅ Use JVM SecurityManager alternatives or container sandboxing (Docker/K8s).
- ✅ Isolate untrusted code execution
- ✅ Limit available resources in sandbox
- ❌ NO execute untrusted code directly

## 6.19 External Process Safety
- ✅ Validate arguments passed to external processes
- ✅ Avoid shell injection
- ✅ Prefer ProcessBuilder over Runtime.exec.
- ❌ NO pass user input directly to shell

## 6.20 Hide Error Details
- ✅ Return generic messages to client
- ✅ Log complete details internally
- ✅ Don't reveal stack traces in production
- ❌ NO expose sensitive information in errors

## 6.21 Configure 2FA
- ✅ Enable two-factor authentication(Spring Security + TOTP/OTP).
- ✅ Use limited access tokens
- ❌ NO use only password for critical accounts

## 6.22 Cookie and Session Settings
- ✅ Configure `Secure`, `HttpOnly` and `SameSite` on cookies (`server.servlet.session.cookie.*`)
- ❌ NO use insecure default settings

## 6.23 Avoid DOS Attacks
- ✅ Configure memory and CPU limits
- ✅ Implement circuit breakers
- ✅ Monitor resources and fail gracefully
- ❌ NO allow unlimited resource consumption

## 6.24 Prevent Unsafe Redirects
- ✅ Validate redirect URLs against whitelist
- ✅ Use relative URLs when possible
- ✅ Avoid redirects based on user input
- ❌ NO allow arbitrary redirects

## 6.25 Avoid Publishing Secrets
- ✅ Exclude sensitive files via .dockerignore, .gitignore, or build config.
- ✅ Review content before publishing
- ✅ Verify packaged JARs/WARs before publishing.
- ❌ NO include .env, keys, or credentials

## 6.26 Inspect Outdated Packages
- ✅ Use mvn versions:display-dependency-updates or gradle dependencyUpdates.
- ✅ Keep dependencies updated
- ✅ Evaluate security risks in old versions
- ❌ NO use very outdated dependencies

## 6.27 Explicit Java Module Usage
- ✅ Use JPMS (module-info.java) to declare dependencies.
- ✅ Make explicit what modules are part of JDK vs external libs.
- ✅ Prevent shadowing of native modules
- ❌ NO use ambiguous imports for native modules

## 6.28 OWASP Top 10 Checklist
- ✅ Broken access control: deny by default; verify ownership of every resource (prevent IDOR).
- ✅ Cryptographic failures: TLS everywhere, encrypt sensitive data at rest (KMS), no custom crypto.
- ✅ Injection: parameterized queries/DynamoDB expression attribute values; validate input.
- ✅ Insecure design / misconfiguration: hardened defaults, Actuator endpoints restricted, no default credentials.
- ✅ Vulnerable components: automated scanning (see 6.7) and Trivy for images.
- ✅ Logging & monitoring failures: audit authentication events; never log tokens, passwords or PII.
- ✅ SSRF: validate/allow-list outbound URLs used by `restconsumer` adapters.
- ✅ Least-privilege IAM roles for AWS/Azure workloads; no long-lived access keys in code.

## 6.29 Secrets Manager Library (Bancolombia)
> Repo: https://github.com/bancolombia/secrets-manager — used by the scaffold `gda --type=secrets`.
- ✅ Depend on the common `GenericManager` interface; choose the backend by artifact: `aws-secrets-manager-sync|async`, `aws-parameter-store-manager-sync|async`, `vault-sync|async`, `file-secrets-manager` (mounted K8s/Docker secrets), `env-secrets-manager`. Use `*-async` (returns `Mono`) in reactive projects.
- ✅ Group `com.github.bancolombia`; check the compatibility table (e.g. 4.5.0 ↔ Spring Boot 4 / Java 17+) before choosing a version.
- ✅ Enable in-memory caching (`cacheSeconds`, `cacheSize`; both default to 0 = off) for AWS backends to cut latency and cost.
- ✅ Vault auth: AppRole (`roleId`/`secretId`) or Kubernetes auth (`vaultRoleForK8sAuth`) instead of static tokens.
- ✅ Point `endpoint` to LocalStack in local/integration tests.
- ⚠️ Secrets JSON is mapped with **Gson**, not Jackson: add Gson explicitly and use `@SerializedName`; `@JsonProperty` is ignored.
- ❌ NO secrets in `application.yaml`, images or logs; NO catching `SecretException` just to continue with defaults.
