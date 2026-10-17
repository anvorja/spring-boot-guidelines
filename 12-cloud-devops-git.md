# Cloud, DevOps and Git Guidelines (AWS / Azure, CI/CD, IaC)

## 12.1 Git Branching Strategy
- ✅ Use one declared strategy per repo: **Trunk Based Development** (short-lived branches, small PRs, feature flags) or **GitFlow** (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`).
- ✅ Branch names: `feature/<ticket>-<slug>`, `fix/<ticket>-<slug>`, `chore/…`, `hotfix/…`.
- ✅ Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`); small, atomic commits.
- ✅ Protect `main`: PR review, passing CI, no force-push.
- ❌ NO committing secrets, build outputs or large binaries; NO long-lived feature branches in TBD.

## 12.2 CI/CD
- ✅ Pipeline stages: build → unit tests + JaCoCo → static analysis (Sonar, SpotBugs) → dependency scan → build image → image scan (Trivy) → push → deploy.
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
