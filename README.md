# platform-workflows

Central repo of **reusable GitHub Actions workflows**. Service repos do not copy these files. They call them with `uses:` and get every fix when they move to a new tag.

```yaml
jobs:
  ci:
    uses: jkayodeabusi/platform-workflows/.github/workflows/ci.yml@v1
```

## Workflows

| # | Category | File | Trigger in caller | What it does |
|---|---|---|---|---|
| 1 | CI | [`ci.yml`](.github/workflows/ci.yml) | push, pull_request | Lint, unit tests, build, upload build artifact |
| 2 | Security (4 workflows) | `security-*.yml`, see [Four security workflows and groups](#four-security-workflows-and-groups) | by workflow | Codebase, artifact, dynamic and runtime security testing |
| 3 | Observability | [`observability.yml`](.github/workflows/observability.yml) | last job, `if: always()` | Codecov coverage upload, Slack / Teams / email notification |
| 4 | Data services | [`data-services.yml`](.github/workflows/data-services.yml) | workflow_dispatch, schedule | Database migration, seeding, cleanup, ETL in a gated Environment |
| 5 | Maintenance | [`maintenance.yml`](.github/workflows/maintenance.yml) | schedule, pull_request | Stale issue/PR closing, PR labels, Dependabot auto-merge |
| 6 | Release | [`release.yml`](.github/workflows/release.yml) | push to main | Version bump, tag, changelog, GitHub release, publish to npm / PyPI / GHCR / Docker Hub |
| 7 | Infrastructure | [`terraform.yml`](.github/workflows/terraform.yml) | pull_request (plan), push to main (apply), schedule (drift) | Terraform fmt, validate, plan, apply, drift detection, with OIDC cloud login |
| 8 | Environments | [`deploy.yml`](.github/workflows/deploy.yml) | after CI, workflow_dispatch | Deploy to dev / staging / prod behind approval gates, rollback, smoke test |
| 9 | Workflow hygiene | [`workflow-lint.yml`](.github/workflows/workflow-lint.yml) | push, pull_request | actionlint on all workflows, SHA-pinning check |

[`self-check.yml`](.github/workflows/self-check.yml) runs `workflow-lint.yml` on this repo itself.

---

### 1. CI: `ci.yml`
Builds and tests every change. Three jobs: **lint** and **test** run in parallel, then **build** runs and can upload the output as an artifact for `deploy.yml`. Node or Python is chosen with `language`. Each command (`install-command`, `lint-command`, `test-command`, `build-command`) is an input, so any stack fits. It never deploys.

### 2. Security
Four workflows, each a group of related pipelines. See [Four security workflows and groups](#four-security-workflows-and-groups) below.

### 3. Observability and visibility: `observability.yml`
Runs as the last job (`if: always()`) and takes the pipeline result as `status`.
- **coverage:** downloads a coverage artifact and uploads it to Codecov (`CODECOV_TOKEN`).
- **notify:** posts to Slack (`SLACK_WEBHOOK_URL`) and Microsoft Teams (`TEAMS_WEBHOOK_URL`, a Teams Workflows webhook). Sends email through SMTP if `SMTP_*` and `email-to` are set. Each channel is skipped when its secret is missing.
- **Status badges** need no workflow. Add this to the service repo's README:
  `![pipeline](https://github.com/<owner>/<repo>/actions/workflows/pipeline.yml/badge.svg?branch=main)`
- Release notes and the changelog are handled by `release.yml`.

### 4. Data services: `data-services.yml`
Runs your own migration, seed, cleanup or ETL command (Prisma, Flyway, Alembic, dbt, a script) inside a GitHub **Environment**. `prod` can then require approval and keep its own `DATABASE_URL`. `dry-run` prints the command without running it. `concurrency` stops two jobs touching the same database at once.

### 5. Automation and maintenance: `maintenance.yml`
- **stale:** labels and closes inactive issues and PRs on schedule. Items labeled `pinned` or `security` are never closed.
- **labeler:** labels PRs by changed paths, using `.github/labeler.yml` in the caller ([example](examples/labeler.yml)).
- **dependabot-auto-merge:** turns on auto-merge for Dependabot **patch and minor** PRs only. A ruleset that requires checks still makes them wait for CI.
- **Dependabot updates** are not a workflow. They are configured with `.github/dependabot.yml` ([example](examples/dependabot.yml)).

### 6. Release and packaging: `release.yml`
Uses **release-please** with Conventional Commits (`fix:` → patch, `feat:` → minor, `feat!:` → major). On every push to main it updates a release PR that bumps the version and writes `CHANGELOG.md`. Merging that PR tags the version and creates the GitHub release. Then, only if a release was created:
- **npm:** `npm publish --provenance` (`NPM_TOKEN`).
- **pypi:** build and publish (`PYPI_API_TOKEN`). PyPI Trusted Publishing does not support reusable workflows, so this uses a token.
- **container:** Buildx image to **GHCR** and/or **Docker Hub**, tagged by version, `major.minor` and SHA, with BuildKit SBOM and max provenance. Outputs `image` and `image-digest`, which `security-artifact.yml` uses to scan, sign and verify that exact image.

Caller permissions: `contents: write`, `pull-requests: write`, `packages: write`, `id-token: write`.

### 7. Infrastructure provisioning: `terraform.yml`
- `mode: plan` (pull_request): `fmt -check`, `init`, `validate`, `plan`. The plan is written to the run's job summary.
- `mode: apply` (push to main): the same steps, then `apply` of that exact plan file, inside the chosen Environment. Add required reviewers to that Environment to make apply wait for approval.
- `mode: drift` (schedule): plan with `-detailed-exitcode`. Fails when real resources differ from code. Never applies.
- Cloud login is **OIDC only**, with no stored keys. `cloud: azure` (client/tenant/subscription IDs as secrets), `aws` (`aws-role-arn`) or `gcp` (Workload Identity provider and service account).
- Keep remote state (Azure Storage, S3, GCS) in the backend block of your Terraform code.

Caller permissions: `contents: read`, `id-token: write`.

### 8. Environment management: `deploy.yml`
Deploys one ref to one Environment and runs a smoke test against `smoke-test-url`. Chain three calls for **dev → staging → prod** ([example](examples/workflows/pipeline.yml)). Approval gates, wait timers, allowed branches and per-environment secrets/variables live in **Settings → Environments** of the service repo, so the workflow stays the same for every environment.
**Rollback:** run the same workflow with `ref` set to an older tag or SHA ([example](examples/workflows/rollback.yml)).

### 9. Workflow hygiene: `workflow-lint.yml`
Runs **actionlint** (Docker image pinned by digest) on the caller's workflows. It fails if any `uses:` is not pinned to a full 40-character commit SHA.

---

## Four security workflows and groups

The security pipelines are grouped into **four workflows by when they run**, since a workflow is called at one point in the pipeline. GitHub only loads workflows directly in `.github/workflows/` (no subfolders), so the four share the `security-` prefix.

| Group | Workflow | Runs | Caller permissions |
|---|---|---|---|
| 1. Codebase | [`security-codebase.yml`](.github/workflows/security-codebase.yml) | every push and PR, plus nightly for new CVEs | `contents: read`, `security-events: write`, `actions: read`, `pull-requests: read` |
| 2. Artifact | [`security-artifact.yml`](.github/workflows/security-artifact.yml) | after build or release, before deploy | `contents: read`, `packages: write`, `security-events: write`, `id-token: write`, `attestations: write` |
| 3. Dynamic | [`security-dynamic.yml`](.github/workflows/security-dynamic.yml) | after deploy to staging | `contents: read`, `security-events: write` |
| 4. Runtime | [`security-runtime.yml`](.github/workflows/security-runtime.yml) | schedule (nightly or weekly) | `contents: read`, `packages: read`, `security-events: write`, `id-token: write`, `actions: read` |

Each pipeline is one job, switched on with an input (a boolean, or a path or URL that is empty by default), so a repo only runs what applies to it. Findings that support SARIF go to the repo's **Security → Code scanning** tab.

### Workflow 1: Codebase (`security-codebase.yml`)

| Pipeline | Job | Default tool | Turn on with | Other tools |
|---|---|---|---|---|
| Secret detection | `secret-detection` | TruffleHog | on by default (`run-secret-detection`) | Gitleaks, GitHub secret scanning, detect-secrets |
| SAST | `sast-codeql`, `sast-semgrep` | CodeQL | `codeql-languages`, `run-semgrep` | Semgrep, SonarQube, Checkmarx, Veracode, Bandit, gosec |
| Workflow security | `workflow-security` | zizmor | `run-workflow-security` | actionlint (`workflow-lint.yml`), Legitify, OpenSSF Scorecard |
| Commit integrity | `commit-integrity` | GitHub API (verified commits) | `require-signed-commits` | gitsign, `git verify-commit`, ruleset "require signed commits" |
| SCA | `sca`, `sca-npm-audit`, `sca-snyk` | Trivy | on by default (`run-sca`), `run-npm-audit`, `SNYK_TOKEN` | Snyk, npm audit, Dependabot, OWASP Dependency-Check, Grype, OSV-Scanner |
| Dependency review | `dependency-review` | GitHub dependency-review-action | `run-dependency-review` (PRs) | Snyk PR checks, Socket |
| License compliance | `license-compliance` | Trivy license scanner | `run-license-check` | FOSSA, ScanCode, licensee |
| IaC scanning | `iac-scan` | Checkov | on by default (`run-iac-scan`, `iac-directory`) | Trivy misconfig, KICS, tfsec, Terrascan, PSRule for Azure |
| Policy as code | `policy-as-code` | Conftest (OPA) | `policy-dir`, `policy-files` | Sentinel, Kyverno CLI, Checkov custom policies |
| Kubernetes manifests | `k8s-manifests` | Kubescape | `k8s-manifests-path` | kube-score, Kubesec, Trivy misconfig, Polaris |
| Threat model check | `threat-model` | file and changed-path check | `threat-model-path`, `architecture-paths` | OWASP Threat Dragon, pytm, Microsoft Threat Modeling Tool, IriusRisk |

### Workflow 2: Artifact (`security-artifact.yml`)

| Pipeline | Job | Default tool | Turn on with | Other tools |
|---|---|---|---|---|
| Container image scan | `image-scan` | Trivy image | `image` | Grype, Docker Scout, Snyk Container, Clair |
| Dockerfile hardening | `dockerfile-hardening` | Hadolint + Dockle | `dockerfile`, `image` | Trivy misconfig, Docker Bench |
| Artifact/binary scan | `artifact-scan` | Trivy rootfs (vulnerabilities + secrets) | `artifact-name` | Grype, ClamAV, YARA |
| SBOM | `sbom` | Syft (SPDX JSON) | `image` + `image-digest` | CycloneDX, Trivy SBOM, Microsoft sbom-tool, BuildKit SBOM |
| Signing and provenance | `sign-and-attest` | cosign keyless + GitHub build attestation | `sign` | SLSA GitHub generator, Notation |
| Signature verification | `verify-signature` | cosign verify + `gh attestation verify` | `verify` | Notation verify |
| Vulnerability gate | `vulnerability-gate` | Trivy exit code on fixable `gate-severity` | `image` | Snyk policy, Dependency-Track policy, code scanning merge protection |

The release policy gate (approvals, allowed branches) is not a job. It is the GitHub Environments and rulesets used by `deploy.yml`.

### Workflow 3: Dynamic (`security-dynamic.yml`)
Runs against `target-url`. Point it only at staging or another environment you own, never at production or someone else's site.

| Pipeline | Job | Default tool | Turn on with | Other tools |
|---|---|---|---|---|
| DAST | `dast` | OWASP ZAP baseline or full | `target-url`, `dast-mode` | Burp Suite Enterprise, Nuclei, Nikto, StackHawk |
| API security testing | `api-security` | ZAP API scan | `openapi-url` | Schemathesis, RESTler, 42Crunch, Postman |
| Fuzz testing | `fuzzing` | ClusterFuzzLite | `fuzz-language` (needs `.clusterfuzzlite/`) | OSS-Fuzz, AFL++, libFuzzer, Jazzer |
| TLS / transport | `tls` | testssl.sh | on for `https://` targets (`run-tls-check`) | sslyze, Nmap ssl scripts, SSL Labs API |
| AuthN / AuthZ | `authn-authz` | anonymous-request check + your tests | `protected-paths`, `authz-test-command` | ZAP auth scripts, Burp Autorize, Playwright |
| IAST | `iast` | your integration tests with an IAST agent | `iast-command`, `IAST_AGENT_KEY` | Contrast, Seeker (Black Duck), Checkmarx IAST |
| Security regression | `security-regression` | your tests tagged as security | `regression-command` | Playwright, pytest, Gauntlt |
| AI: prompt injection / jailbreak | `ai-prompt-injection` | promptfoo redteam | `redteam-config` | garak, PyRIT, Giskard |
| AI: model file scan | `ai-model-scan` | ModelScan | `model-path` | Fickling, Protect AI Guardian |
| AI: LLM output / data-leak eval | `ai-llm-output-eval` | promptfoo eval | `llm-eval-config` | Giskard, DeepEval, Azure AI evaluations |

### Workflow 4: Runtime (`security-runtime.yml`)

| Pipeline | Job | Default tool | Turn on with | Other tools |
|---|---|---|---|---|
| Continuous rescanning | `rescan` | Trivy image (one job per image) | `images` (JSON list) | Dependency-Track, GHCR/ACR/ECR registry scanning |
| Cloud posture (CSPM) | `cspm` | Prowler | `run-cspm`, `cloud`, `cspm-compliance` | Microsoft Defender for Cloud, ScoutSuite, Steampipe, Wiz |
| Admission policy tests | `admission-policy-tests` | Kyverno CLI `test` | `kyverno-tests-dir` | OPA Gatekeeper (gator), Sigstore policy-controller |
| Runtime detection rules | `runtime-detection-rules` | Falco `--validate` | `falco-rules` | Tetragon, Tracee, Defender for Containers |
| Secret expiry | `secret-expiry` | `az keyvault` query | `key-vault-name` (`cloud: azure`) | AWS Secrets Manager rotation, Vault lease audit |
| Scheduled pentest | `pentest` | Nuclei | `pentest-target` | Metasploit, Burp Suite Pro, manual testing |
| Security chaos testing | `chaos` | Chaos Toolkit | `chaos-experiment` | Azure Chaos Studio, AWS FIS, LitmusChaos |
| Compliance reporting | `compliance-report` | OpenSSF Scorecard | `run-scorecard` | Prowler compliance, Defender regulatory compliance, Chef InSpec |
| Drift detection | in `terraform.yml` | `terraform plan -detailed-exitcode` | `mode: drift` | driftctl, Spacelift, Terraform Cloud drift detection |

Admission control and runtime detection run inside the cluster. CI can only test and validate their policies and rules before you roll them out.

### How the four workflows chain
```
push / PR ──► ci ─┬─► deploy dev ─► deploy staging ─► security-dynamic ─► deploy prod
                  │
security-codebase ┘                 release ─► security-artifact (scan, SBOM, sign, verify, gate)

schedule ──► security-codebase (rescan) + security-runtime + terraform (mode: drift)
```

---

## Example callers (copy into a service repo)

| File | Copy to |
|---|---|
| [`examples/workflows/pipeline.yml`](examples/workflows/pipeline.yml) | `.github/workflows/pipeline.yml`: CI + security-codebase + lint, deploy chain with security-dynamic on staging, notify |
| [`examples/workflows/release.yml`](examples/workflows/release.yml) | `.github/workflows/release.yml`: release + security-artifact |
| [`examples/workflows/security-nightly.yml`](examples/workflows/security-nightly.yml) | `.github/workflows/security-nightly.yml`: codebase rescan, security-runtime, drift |
| [`examples/workflows/infra.yml`](examples/workflows/infra.yml) | `.github/workflows/infra.yml` |
| [`examples/workflows/data.yml`](examples/workflows/data.yml) | `.github/workflows/data.yml` |
| [`examples/workflows/maintenance.yml`](examples/workflows/maintenance.yml) | `.github/workflows/maintenance.yml` |
| [`examples/workflows/rollback.yml`](examples/workflows/rollback.yml) | `.github/workflows/rollback.yml` |
| [`examples/dependabot.yml`](examples/dependabot.yml) | `.github/dependabot.yml` |
| [`examples/labeler.yml`](examples/labeler.yml) | `.github/labeler.yml` |

## Rules every workflow here follows
- Every action is pinned to a **full commit SHA**, with the version in a comment. `.github/dependabot.yml` opens weekly PRs to bump them.
- The default `GITHUB_TOKEN` permission is `contents: read`. Each job asks only for what it needs, and a caller must grant at least that.
- `actions/checkout` runs with `persist-credentials: false`.
- No `pull_request_target`, and no long-lived cloud keys (OIDC only).
- Secrets are passed explicitly. Callers are not told to use `secrets: inherit`.
- Deploy, apply and data jobs use `concurrency` so two runs never touch the same environment at once.

## Setup
1. **Tag a version** once the files are pushed: `git tag v1 && git push origin v1`. Move `v1` forward for non-breaking changes and cut `v2` for breaking ones. Callers that want stricter pinning can pin to the commit SHA instead.
2. **If this repo is private:** Settings → Actions → General → **Access** → "Accessible from repositories owned by the user".
3. **In each service repo:**
   - Settings → Actions → General → set Workflow permissions to **Read repository contents**.
   - Create Environments `dev`, `staging` and `prod`, and add required reviewers on `prod`.
   - Add the secrets the callers use: `SNYK_TOKEN`, `SLACK_WEBHOOK_URL`, `TEAMS_WEBHOOK_URL`, `DATABASE_URL`, `TEST_USER_TOKEN`, `AZURE_*` and so on. Each is optional unless that job is used.
   - For code scanning results (SARIF), the Security tab must be available: public repos have it free, private repos need GitHub Advanced Security / Code Security.
   - Add a ruleset on `main` that requires the pipeline checks to pass.
4. **Service-repo inputs** are not checked until a run. Lint callers locally with `actionlint` to catch typos in input names.
