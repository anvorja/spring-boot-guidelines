# Cloud, DevOps and Git Guidelines (AWS / Azure, CI/CD, IaC)

## 12.1 Git Branching Strategy
> Non-negotiable: `00-critical-validation.md` 0.9 — GitFlow by default, commit convention, commits only with the developer's authorship (no `Co-Authored-By`), no secrets.
- ✅ **Before branching, detect the repository's strategy** (existing branches, CI triggers, `CONTRIBUTING.md`, README):
  - New project or no defined strategy → **GitFlow** (below), mandatory.
  - Repository that already uses another strategy (e.g. Trunk Based: short-lived branches from `main`, feature flags, continuous deployment) → follow it, tell the developer which one was detected, and do not change it without approval.
  - The commit convention below, the authorship rule and the secrets rule apply in every case.
- ✅ **GitFlow** model:
  - `main`: production code only; every merge is tagged with its version (`v1.4.0`).
  - `develop`: integration branch; base of new work.
  - `feature/<ticket>-<slug>`: from `develop`, back to `develop` through a PR.
  - `release/<x.y.z>`: from `develop` to stabilize (version bump, fixes only), merged into `main` (tagged) **and** back into `develop`.
  - `hotfix/<x.y.z>`: from `main` for urgent production fixes, merged into `main` (tagged) **and** `develop`.
  - `bugfix/<ticket>-<slug>` (optional): from `develop` for non-urgent fixes.
- ✅ Branch names: lowercase, kebab-case slug, ticket id when one exists (`feature/ord-123-create-order`).
- ✅ **Conventional Commits**: `<type>(<scope>): <summary>`
  - `type`: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `build`, `ci`, `chore`, `revert`.
  - `scope`: the affected module or layer (`orders`, `api`, `persistence`).
  - `summary`: imperative mood, lowercase start, no final period, ≤ 72 characters.
  - Body (when the change is not obvious): what changed and **why**, wrapped at 72 characters.
  - Footer: `Refs: <ticket>`, `BREAKING CHANGE: <description>`. Never `Co-Authored-By` or AI/third-party attribution.
- ✅ Small, atomic commits: one logical change each, and the content matches the message.
- ✅ Protect `main` and `develop` (or `main` in Trunk Based): PR review, passing CI, no direct commits, no force-push.
- ❌ NO committing secrets, `.env` files, build outputs or large binaries; NO long-lived feature branches (integrate the base branch often).

## 12.2 CI/CD
- ✅ Pipeline stages: build → unit tests + JaCoCo (`./gradlew build validateStructure jacocoMergedReport` with the scaffold) → static analysis (Sonar, SpotBugs) → dependency scan → build image → image scan (Trivy) → push → deploy.
- ✅ GitHub Actions or Azure DevOps (scaffold `generatePipeline --type=github|azure|circleci|jenkins [--mono-repo]` creates a base in `./deployment/`).
- ✅ Cache Gradle/Maven dependencies; pin action/image versions; use OIDC federation to AWS/Azure instead of stored keys.
- ✅ Deploy with rolling/blue-green/canary and automatic rollback.
- ❌ NO manual production deploys; NO skipping failed quality gates.

## 12.3 AWS (or Azure equivalent)
- ✅ Compute: EKS/ECS Fargate/Lambda (Azure: AKS/Container Apps/Functions). Data: RDS PostgreSQL, DynamoDB (Azure: Azure Database for PostgreSQL, Cosmos DB). Messaging: SQS/SNS/EventBridge/MSK (Azure: Service Bus/Event Grid/Event Hubs). Secrets: Secrets Manager, KMS (Azure: Key Vault).
- ✅ Least-privilege IAM roles bound to workloads (IRSA / Pod Identity; Azure Managed Identity / Workload Identity).
- ✅ Private networking (VPC, private subnets, security groups), TLS everywhere, encryption at rest.
- ✅ Tag resources, enable CloudWatch/X-Ray (Azure Monitor/App Insights) and budgets/alerts.
- ❌ NO long-lived access keys in code or env; NO public databases; NO wildcard (`*`) IAM policies.

## 12.4 Infrastructure as Code
- ✅ Define infrastructure with Terraform, CloudFormation or CDK (Azure: Bicep/Terraform), versioned in Git and reviewed via PR.
- ✅ Separate environments (dev/stage/prod) with parameterized modules and remote, locked state.
- ✅ Run `terraform plan` / change-set review in CI before apply; scan IaC (tfsec, Checkov).
- ❌ NO manual console changes (drift) in shared environments.

## 12.5 Environments and Config
- ✅ Same artifact across environments; behavior changes only through configuration (profiles, env vars, ConfigMaps, secrets).
- ✅ Health endpoints and graceful shutdown required for every deployable (see `05-production.md`, `08-docker.md`).
