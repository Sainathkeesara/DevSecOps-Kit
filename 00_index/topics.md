# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## ansible · 34 files

- **notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [Reusable Inventory Generator From Terraform Outputs For Ansible](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [bootstrap.sh — install Python on a target node so Ansible can run](../ansible/scripts/bootstrap.sh), [Bootstrap script for target node preparation](../ansible/scripts/bootstrap-target-node.sh) — _…and 2 more under `ansible/`_
- **configs** (3): [Terraform-provisioned host inventory + Nginx role wiring](../ansible/configs/terraform-nginx-integration.yaml), [Small Ansible playbook project: inventory, site playbook, and one role scaffold.](../ansible/configs/small-ansible-project.yaml), [My first YAML inventory. I kept mixing up INI and YAML syntax from the](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **snippets** (1): [Minimal playbook: install a package and start a service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [Main entry point playbook — applies roles to host groups defined in inventory](../ansible/templates/ansible-roles-staging-production/site.yml), [Site](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/ansible/site.yml), [Ansible Galaxy role and collection dependencies](../ansible/templates/ansible-roles-staging-production/requirements.yml) — _…and 18 more under `ansible/`_

## argocd · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **notes** (5): [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md), [argocd/ root folder — README Layout recheck](../argocd/notes/2026-08-01-verify-readme-layout.md), [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md) — _…and 2 more under `argocd/`_
- **docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [ArgoCD API automation: sync, wait, verify from CI](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [source: https://github.com/argoproj/argo-cd/releases/tag/v3.5.2](../argocd/configs/2026-09-20-values-dev.yaml), [Config for pulling from a private Git repo: repository credentials as a](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **templates** (11): [Values](../argocd/templates/app-of-apps-multienv/services/frontend/values.yaml), [Staging](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [Root Application](../argocd/templates/app-of-apps-multienv/apps/root-application.yaml) — _…and 8 more under `argocd/`_
- **manifests** (5): [example guestbook app — one step up the plain-YAML -> Helm -> Kustomize](../argocd/manifests/helm-guestbook-application.yaml), [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [Install Argo CD on a cluster (namespace argocd). Source: Argo CD declarative setup docs.](../argocd/manifests/2026-10-28-install.yaml) — _…and 2 more under `argocd/`_

## assets · 14 files

- **notes** (5): [Embedding the three architecture diagrams](../assets/notes/2026-10-11-embedding-architecture-diagrams.md), [Checking where the diagrams are actually used](../assets/notes/2026-10-10-checking-where-the-diagrams-are-used.md), [Assets — Exploring the assets directory (2026-09-30)](../assets/notes/2026-09-30-explore-assets-directory.md) — _…and 2 more under `assets/`_
- **docs** (1): [How I wired assets into CI/CD pipeline](../assets/docs/how-i-wired-assets-into-ci-cd-pipeline.md)
- **scripts** (2): [Asset inventory collector — walks a directory and records size, type, and mtime.](../assets/scripts/asset-inventory-collector.py), [What I learned auditing asset references across the docs](../assets/scripts/2026-10-01-audit-asset-references.sh)
- **configs** (2): [Asset tracking config: YAML vs JSON comparison notes live here in YAML form.](../assets/configs/asset-tracking-config.yaml), [Minimal index of the kit diagrams in assets/.](../assets/configs/2026-09-29-asset-index.yaml)
- **root** (4): [Devsecops Pipeline](../assets/devsecops-pipeline.png), [Cicd Workflow](../assets/cicd-workflow.png), [Architecture Overview](../assets/architecture-overview.png) — _…and 1 more under `assets/`_

## checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **notes** (3): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md)
- **docs** (6): [Checkov pre-commit hook with version pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Checkov multi-cloud IaC policy management: AWS, Azure, and GCP drift detection patterns](../checkov/docs/multi-cloud-policy-management.md), [Checkov major-version upgrade checklist](../checkov/docs/checkov-v3-upgrade-checklist.md) — _…and 3 more under `checkov/`_
- **scripts** (4): [Use: ./validate-policies.sh [--root <path>] [policy-dir...]](../checkov/scripts/validate-policies.sh), [Use: ./scan-terraform-plan.sh [plan output file] [checkov args...]](../checkov/scripts/scan-terraform-plan.sh), [Deep Checkov Terraform plan analysis script with CI/CD gating.](../checkov/scripts/deep-terraform-plan-scan.sh) — _…and 1 more under `checkov/`_
- **configs** (4): [Checkov platform-level configuration](../checkov/configs/platform-config.yaml), [Main](../checkov/configs/public-bucket/main.tf), [Checkov config: skip lists and severity thresholds for targeted scanning](../checkov/configs/checkov-skip-severity-config.yaml) — _…and 1 more under `checkov/`_
- **snippets** (4): [Minimal Terraform with two common misconfigurations](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan a Kubernetes manifest with Checkov and interpret findings](../checkov/snippets/scan-kubernetes.sh) — _…and 1 more under `checkov/`_
- **templates** (16): [Drift policy: Detect missing required tags on cloud resources](../checkov/templates/multi-repo-drift-auto-pr-remediation/drift-policies/tag_drift.yaml), [Drift policy: Detect security group rule changes from baseline](../checkov/templates/multi-repo-drift-auto-pr-remediation/drift-policies/sg_rule_drift.yaml), [scan.sh — Run Checkov against multiple IaC directories](../checkov/templates/multi-iac-scan-project/scan.sh) — _…and 13 more under `checkov/`_
- **manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Checkov GitLab CI template — multi-cloud IaC scanning with policy drift detection](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb) — _…and 1 more under `checkov/`_
- **policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## codeql · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **notes** (4): [CodeQL CLI: install and first query on a sample repo](../codeql/notes/2026-10-27-install-codeql-first-query.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md) — _…and 1 more under `codeql/`_
- **docs** (4): [How I wired CodeQL custom queries into a GitHub Actions CI pipeline](../codeql/docs/wired-custom-queries-into-ci.md), [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md) — _…and 1 more under `codeql/`_
- **scripts** (2): [picked OSCommandInjection because the docs called out the path specifically](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [My first CodeQL workflow for GitHub Actions](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [My first CodeQL commands: creating a database, running a query, and viewing results](../codeql/snippets/my-first-codeql-commands.sh), [Hardcoded Secret From Scratch](../codeql/snippets/hardcoded-secret-from-scratch.ql), [Hardcoded Creds Local Flow](../codeql/snippets/hardcoded-creds-local-flow.ql) — _…and 3 more under `codeql/`_
- **templates** (7): [Build a database for the sample source and run the pack suite against it.](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [Qlpack](../codeql/templates/custom-query-pack-ci-harness/qlpack.yml), [Known-good fixture: no hardcoded secrets](../codeql/templates/custom-query-pack-ci-harness/fixtures/basic/known-good.py) — _…and 4 more under `codeql/`_
- **manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [When to use: repos with two or more supported languages where one status check should cover all of them.](../codeql/manifests/codeql-multi-language-scan.yaml), [a fast interpreted-language scan blocks pull requests, a full](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Comparing CodeQL query comparison patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **notes** (4): [Cosign — install and my first signing command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md) — _…and 1 more under `cosign/`_
- **docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md) — _…and 1 more under `cosign/`_
- **scripts** (3): [Verify a signed container image with Cosign](../cosign/scripts/verify-signed-image.sh), [Minimal image signing + verification with Cosign — my first attempt](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [This workflow signs a container image pushed from the same workflow run](../cosign/configs/keyless-signing-github-actions.yaml), [This workflow configures Cosign to sign container images](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [Cosign signed container build workflow with OIDC](../cosign/manifests/signed-container-build-oidc.yaml), [Trying Cosign keyless signing with GitHub OIDC in CI](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## defectdojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (3): [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md)
- **docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [A small DefectDojo product scan import, written from scratch:](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [Check DefectDojo readiness after the Docker Compose quickstart.](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [DefectDojo: API vs UI ingestion for scans - comparison of approaches](../defectdojo/configs/api-vs-ui-ingestion.yaml), [Minimal DefectDojo vulnerability scanner integration config.](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **snippets** (2): [Start DefectDojo locally with Docker Compose](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [2026 10 19 Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **templates** (6): [Setup Product Engagement](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [Scanner to DefectDojo scan_type mapping](../defectdojo/templates/defectdojo-scan-ingestion-starter/configs/scanner-configs.yaml), [Supported DefectDojo scan_type strings (case-sensitive).](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py) — _…and 3 more under `defectdojo/`_

## dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (6): [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Setting up Dependabot with a private package registry — what tripped me up](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md) — _…and 3 more under `dependabot/`_
- **docs** (4): [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md) — _…and 1 more under `dependabot/`_
- **scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [GitHub API endpoint for Dependabot alerts](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **configs** (5): [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml), [This config shows one dependabot.yml for a monorepo that hosts more than](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [Dependabot configuration template](../dependabot/configs/dependabot-configuration-template.yaml) — _…and 2 more under `dependabot/`_
- **notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **notes** (1): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md)
- **docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [Supports single and multi-stage builds, build arguments, cache-from,](../docker/scripts/reusable-build.sh), [with a web service and a Redis cache, then build and start it.](../docker/scripts/build-multi-service-compose-app.sh), [Create a custom bridge network so containers can talk by name](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [Multi-service Compose setup: static web front end + Python API + Postgres.](../docker/templates/multi-service-setup/compose.yaml), [App](../docker/templates/multi-service-setup/api/app.py) — _…and 4 more under `docker/`_
- **manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [Build a small app image with Docker from scratch](../docker/dockerfiles/small-app.Dockerfile), [2026 07 12 First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [My first Docker image — tiny alpine with a custom message](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## docs · 221 files

- **notes** (4): [Training doc script-reference cleanup — 2026-08-23](../docs/notes/2026-08-23-spurious-script-reference-cleanup.md), [.github/workflows stubs review — 2026-08-19](../docs/notes/2026-08-19-workflow-stubs-review.md), [Spurious placeholder file reference cleanup — 2026-08-17](../docs/notes/2026-08-17-spurious-placeholder-cleanup.md) — _…and 1 more under `docs/`_

## environments · 23 files

- **primer:** [Environments — quick primer](../environments/notes/0000-primer-environments.md)
- **notes** (4): [Correcting the assets claim in my environments note](../environments/notes/2026-10-14-architecture-overview-claim-fix.md), [Environments quickstart — what tripped me up](../environments/notes/2026-09-30-environments-quickstart-trip-ups.md), [Explore the environments directory — what's there](../environments/notes/2026-09-29-explore-environments-directory.md) — _…and 1 more under `environments/`_
- **docs** (1): [Managing dev/staging/prod with the environments tool](../environments/docs/managing-environments.md)
- **scripts** (2): [Environment promotion workflow: dev -> staging -> prod](../environments/scripts/promote-environment.sh), [Validate and deploy environments configuration](../environments/scripts/2026-10-01-validate-deploy-config.sh)
- **configs** (2): [Minimal per-tier settings for environments/ — only the values that actually](../environments/configs/2026-09-30-minimal-environments-config.yaml), [2026 09 19 First Variable Set](../environments/configs/2026-09-19-first-variable-set.yaml)
- **manifests** (1): [so each environment gets isolated resource quotas, network policies, and RBAC.](../environments/manifests/kubernetes-namespaces.yaml)

## falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **notes** (5): [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [Installing Falco and waiting for my first event](../falco/notes/2026-10-15-install-falco-first-event.md), [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md) — _…and 2 more under `falco/`_
- **docs** (4): [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md) — _…and 1 more under `falco/`_
- **scripts** (3): [Trying to deploy Falco on Kubernetes with alert forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Trying to deploy Falco on Kubernetes with alert forwarding via Falcosidekick](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Usage: ./deploy-falco-ruleset.sh <namespace> [rules-file-path]](../falco/scripts/deploy-falco-ruleset.sh)
- **configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [Minimal Falco runtime security configuration.](../falco/configs/2026-10-03-minimal-runtime-config.yaml) — _…and 1 more under `falco/`_
- **snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [Test harness for the custom rules library. Fails the run when a rule file](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [Override pattern: copy this file, rename it for the environment, and load](../falco/templates/falco-custom-rules-library/examples/override-example.yaml), [Team-owned Falco detection library. Loaded AFTER the default ruleset so](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml) — _…and 1 more under `falco/`_
- **manifests** (1): [catching runtime-risk violations (privileged containers, host namespace](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **notes** (2): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md)
- **docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [A small Git automation script that wraps common workflow steps.](../git/scripts/git-automation.sh), [Create a fresh repo, stage a file, and run git log — my first Git workflow.](../git/scripts/2026-08-24-first-repo-stage-log.sh), [Increments the last git tag version — run `./bump-version.sh patch` to bump](../git/scripts/2026-07-12-bump-version.sh) — _…and 1 more under `git/`_
- **configs** (1): [git-config-strategies.yaml](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [Compare merge and rebase when both branches change the same file.](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitguardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (5): [GitGuardian quickstart — what tripped me up](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [Poking around the gitguardian interface](../gitguardian/notes/2026-10-14-explore-interface.md), [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md) — _…and 2 more under `gitguardian/`_
- **docs** (4): [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 1 more under `gitguardian/`_
- **scripts** (4): [Minimal GitGuardian pre-commit hook integration](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [---------------------------------------------------------------------------](../gitguardian/scripts/gitguardian-api-integration.py), [gg-incident-response-pipeline.sh](../gitguardian/scripts/gg-incident-response-pipeline.sh) — _…and 1 more under `gitguardian/`_
- **configs** (3): [records which detectors are enforced, which paths are ignored (and why), who](../gitguardian/configs/policy-configuration.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [.Ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [Scan current directory for secrets](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom policy engine example with ggshield CLI](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **templates** (8): [Clone each repository listed in repos.txt, run ggshield against the](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [Repos](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt), [Ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/ggshield.yaml) — _…and 5 more under `gitguardian/`_
- **notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## github-actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (6): [GitHub Actions — followed the quickstart, what tripped me up](../github-actions/notes/2026-10-20-followed-quickstart.md), [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — _…and 3 more under `github-actions/`_
- **docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [Triage the most recent failed GitHub Actions run and save the evidence.](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [CI for the sample app: builds and tests on every pull request,](../github-actions/configs/sample-app-ci.yml), [A reusable deployment workflow with environment protection and OIDC trust.](../github-actions/configs/reusable-deployment-workflow.yaml), [2026 10 20 Minimal Ci](../github-actions/configs/2026-10-20-minimal-ci.yaml) — _…and 5 more under `github-actions/`_
- **snippets** (3): [Trigger my first workflow with the GitHub CLI — I pointed gh at the](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [2026 08 26 First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [Composite action that wraps a greeting command and accepts a name input.](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **manifests** (2): [2026 08 04 What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026 08 04 Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (2): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md)
- **docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [Build a custom gitleaks ruleset for internal secret patterns.](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [What I learned auditing git secrets with gitleaks.](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [My first gitleaks scan. Points gitleaks at a sample repo and writes the](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [Gitleaks scan configuration written as .gitleaks.toml, with each block](../gitleaks/configs/gitleaks-config.toml), [Gitleaks detection rules for the kit — my second pass at the scanner.](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **notes** (3): [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md)
- **docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [Minimal dashboard provisioning — this is the half that tells Grafana "go look](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [My first Grafana data source — I just wanted one Prometheus backend wired up](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [My first Grafana data-source query through the HTTP API.](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [Grafana on Kubernetes: datasource and dashboard manifests.](../grafana/manifests/grafana-datasource-dashboard.yaml)

## grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **notes** (4): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md) — _…and 1 more under `grype/`_
- **docs** (3): [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md)
- **scripts** (9): [Usage: ./vuln-diff-two-images.sh <image:v1> <image:v2> [--outdir <path>]](../grype/scripts/vuln-diff-two-images.sh), [Minimal Grype scan: vulnerability analysis of a local container image](../grype/scripts/minimal-grype-scan.sh), [Grype vulnerability scanning pipeline with SARIF output](../grype/scripts/grype-vuln-pipeline.sh) — _…and 6 more under `grype/`_
- **configs** (2): [Grype filtering configuration template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [My first Grype commands — scanning images and filtering results](../grype/snippets/my-first-grype-commands.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [Grype vulnerability scan: filter by severity and output formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [syntax=docker/dockerfile:1](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **notes** (3): [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)
- **docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [Build a Helm chart from scratch and deploy it to a Kubernetes cluster.](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [helm-011 — Values-file vs set-flags for Helm releases](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [Minimal Helm chart resources for a single service — Deployment, Service,](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [Values overlay for my first chart install:](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **charts** (4): [Default values for the sample app chart. Environments override these in](../helm/charts/sample-app/values.yaml), [Production environment overrides.](../helm/charts/sample-app/values-prod.yaml), [Dev environment overrides.](../helm/charts/sample-app/values-dev.yaml) — _…and 1 more under `helm/`_

## kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (3): [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md)
- **docs** (2): [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md)
- **scripts** (2): [Cluster health check and conformance validation script](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [What I learned doing the kubernetes tutorial — a script that reproduces](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **configs** (3): [namespace-strategy-environment-vs-team.yaml](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [Minimal Deployment + Service — the smallest thing that shows replicas,](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [My first namespace — just a labelled scratch space to try things in.](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **templates** (5): [Cluster bootstrap — CSI storage.](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [Cluster bootstrap — Ingress.](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [Cluster bootstrap — Cert-Manager.](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml) — _…and 2 more under `kubernetes/`_
- **manifests** (4): [Pod chain working, fronted by a ClusterIP Service. This is one way to](../kubernetes/manifests/small-deployment-from-scratch.yaml), [Kustomize overlays for multi-environment deployments:](../kubernetes/manifests/kustomize-overlays.yaml), [My very first workload on a cluster: one nginx pod.](../kubernetes/manifests/2026-09-10-first-pod.yaml) — _…and 1 more under `kubernetes/`_

## kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (2): [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md)
- **docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [Bases vs remote resources for Kustomize builds — comparing two approaches.](../kustomize/scripts/bases-vs-remote-resources.sh), [What I learned doing the kustomize tutorial, written as one re-runnable script.](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **configs** (10): [kustomize-009 — Build a small Kustomize overlay from scratch](../kustomize/configs/small-overlay.yaml), [Service](../kustomize/configs/environment-overlays/base/service.yaml), [Strategic merge patch applied to the Deployment in the base.](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml) — _…and 7 more under `kustomize/`_
- **manifests** (1): [What I learned doing the Kustomize tutorial: a resource set with](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## lab · 17 files

- **primer:** [lab — quick primer](../lab/notes/0000-primer-lab.md)
- **notes** (2): [lab — following the quickstart and what tripped me up](../lab/notes/2026-10-25-lab-quickstart-trips.md), [lab — setting up the directory](../lab/notes/2026-09-20-setting-up-the-lab-directory.md)
- **configs** (2): [Lab configuration for multi-node demo — three practice boxes that talk to each other.](../lab/configs/2026-10-25-multi-node-demo.yaml), [My first lab environment — just one practice box so I have somewhere](../lab/configs/2026-09-19-first-lab-env.yaml)
- **snippets** (2): [Minimal lab environment setup with Python — spins up a throwaway practice box](../lab/snippets/2026-10-25-minimal-lab-env.py), [My first lab command — list the mini-projects I've built and save what I see.](../lab/snippets/2026-10-14-first-lab-command.sh)

## learn · 44 files


## linux · 7 files

- **notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [that follows a bad change. Subcommands: check, snapshot, rollback.](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [Linux cron job configuration for automated system maintenance tasks](../linux/configs/2026-08-06-cron-job-configuration.ini)

## nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (2): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md)
- **scripts** (1): [What I learned running my first nuclei scan (nuclei-008).](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [My first nuclei template — written while following the quickstart, not run yet.](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## opa · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **notes** (4): [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 1 more under `opa/`_
- **docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) — _…and 1 more under `opa/`_
- **scripts** (2): [testing OPA policies locally before deploying to Gatekeeper](../opa/scripts/how-i-test-policies-locally.sh), [Export Gatekeeper audit results to JSON and print a compliance summary.](../opa/scripts/export-audit-results.sh)
- **configs** (2): [trying to write a Gatekeeper ConstraintTemplate + Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [OPA (Gatekeeper) policy configuration template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [My first OPA policy evaluation with sample data](../opa/snippets/my-first-opa-policy-eval.sh), [Enforce Image Registry Constraints](../opa/snippets/enforce-image-registry-constraints.rego) — _…and 5 more under `opa/`_
- **templates** (8): [Also evaluate each policy against a sample violating input if no test file exists](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [Require Read Only Root Filesystem](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [K8Ssecuritybaseline](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8ssecuritybaseline.yaml) — _…and 5 more under `opa/`_
- **manifests** (5): [OPA Gatekeeper admission controller — production deployment overlay](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper ConstraintTemplate + Constraint that rejects privileged](../opa/manifests/gatekeeper-pod-security.yaml), [Constraint instances that instantiate the templates in](../opa/manifests/constraints.yaml) — _…and 2 more under `opa/`_
- **notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## opentofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (3): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md)
- **docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [Publish a local OpenTofu module to a module registry.](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [Minimal OpenTofu configuration with variables, outputs, and a null provider resource.](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [Minimal OpenTofu configuration: a compute instance with variables and outputs.](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026 07 20 First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **notes** (4): [Prometheus quickstart — what tripped me up](../prometheus/notes/2026-10-25-followed-quickstart.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md) — _…and 1 more under `prometheus/`_
- **scripts** (1): [2026 10 25 Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [2026 10 25 Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## scripts · 196 files

- **notes** (4): [Shell scripting quickstart trip-ups](../scripts/notes/2026-10-15-shell-quickstart-trip-ups.md), [Fixing the scripts/lib claim](../scripts/notes/2026-10-14-lib-claim-fix.md), [Exploring the scripts directory — what helpers exist](../scripts/notes/2026-09-20-explore-scripts-directory.md) — _…and 1 more under `scripts/`_
- **configs** (1): [Minimal shared script configuration for the kit.](../scripts/configs/2026-10-18-shared-script-config.yaml)
- **snippets** (2): [Minimal kit helper script with logging and retry (scripts-007).](../scripts/snippets/2026-10-15-kit-helper-logging-retry.sh), [My first utility script for the kit: prints a formatted header and lists](../scripts/snippets/2026-09-20-first-utility-script.sh)
- **root** (4): [triage-vulnerabilities.sh — progressive Trivy vulnerability triage](../scripts/triage-vulnerabilities.sh), [Patch management report generator](../scripts/patch-report.sh), [bump-version.sh — bump the current git tag by one patch version](../scripts/bump-version.sh) — _…and 1 more under `scripts/`_

## semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (2): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md)
- **docs** (8): [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md), [Semgrep Rule Writing Reference: From Pattern to Metavariable](../semgrep/docs/semgrep-rule-writing-reference.md), [Semgrep Rule Performance Optimization — Combining Patterns for Efficient Scanning](../semgrep/docs/semgrep-rule-performance-optimization.md) — _…and 5 more under `semgrep/`_
- **scripts** (3): [Scan a Python codebase with Semgrep and filter by severity](../semgrep/scripts/scan-python-codebase.sh), [This file has a mix of safe and unsafe assignments.](../semgrep/scripts/detect-hardcoded-secrets.py), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **configs** (1): [Multi-rule Semgrep pack — combinators and test annotations](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Trying to catch containers with privileged:true anywhere in a YAML manifest](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [Semgrep GitLab CI — SAST scanning pipeline](../semgrep/manifests/semgrep-gitlab-ci.yaml), [upload to GitHub Code Scanning, weekly scheduled deep scans, and configurable](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **dockerfiles** (2): [Designed for use in GitHub Actions, Jenkins, or any CI runner that pulls a Docker image.](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [CI entrypoint for the custom Semgrep scanning image.](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## snippets · 23 files

- **primer:** [Snippets — quick primer](../snippets/notes/0000-primer-snippets.md)
- **notes** (1): [Snippets quickstart — what tripped me up](../snippets/notes/2026-10-19-snippets-quickstart-trip-ups.md)
- **configs** (2): [Minimal shared snippet index configuration for the kit.](../snippets/configs/2026-10-19-shared-index-config.yaml), [My first snippet category configuration](../snippets/configs/2026-09-20-first-category.yaml)
- **snippets** (2): [Minimal reusable Python snippet for the kit: a tiny helper to load a YAML config file](../snippets/snippets/2026-10-19-minimal-python-snippet.py), [My first snippet: a simple log function with timestamp](../snippets/snippets/2026-09-20-first-snippet.sh)
- **root** (17): [Vault CLI Commands Reference](../snippets/vault-commands.md), [Terraform CLI One-Liners](../snippets/terraform-commands.md), [OCI Registry Cheatsheet](../snippets/oci-registry-cheatsheet.md) — _…and 14 more under `snippets/`_

## snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **notes** (5): [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Run my first vulnerability scan with Snyk](../snyk/notes/2026-06-14-first-vulnerability-scan.md) — _…and 2 more under `snyk/`_
- **docs** (4): [Snyk vulnerability prioritization — reachability, Fix PRs, and license compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md) — _…and 1 more under `snyk/`_
- **scripts** (2): [Snyk vulnerability scanning pipeline — test, monitor, fail on high CVEs](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [My first snyk test - install, auth, test, capture report](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [Snyk project configuration template.](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk (https://snyk.io) policy file, patches or ignores known vulnerabilities](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [test a project and show summary](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [Severity Policy](../snyk/templates/snyk-multilang-scan-scaffold/policies/severity-policy.json), [scan-ruby.sh — Snyk scan for Ruby (Bundler) projects under the repo root.](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [scan-python.sh — Snyk scan for Python projects under the repo root.](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh) — _…and 7 more under `snyk/`_
- **manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [The Snyk binary is pre-bundled at build time so runtime requires](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## sonarqube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (2): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md)
- **scripts** (1): [Set up and run a SonarQube scan against a project directory.](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [Minimal SonarQube project and quality-gate configuration.](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026 09 21 Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [2026 07 16 First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **notes** (4): [Syft: install and generate my first SBOM from a container image](../syft/notes/2026-10-27-first-image-sbom.md), [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 1 more under `syft/`_
- **docs** (8): [Syft integration reference for SBOM generation](../syft/docs/syft-integration-reference.md), [Syft format migration guide](../syft/docs/syft-format-migration-guide.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md) — _…and 5 more under `syft/`_
- **scripts** (5): [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi-image SBOM generation pipeline](../syft/scripts/multi-image-sbom-pipeline.sh) — _…and 2 more under `syft/`_
- **configs** (1): [Syft configuration — cataloger and output preferences](../syft/configs/.syft.yaml)
- **snippets** (3): [Generate SBOMs in SPDX and CycloneDX formats from a given image](../syft/snippets/tried-sbom-formats.sh), [My first try at getting Syft to emit SBOMs in the three formats I keep seeing.](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [My first SBOM with syft — scan a local dir, print a table.](../syft/snippets/2026-10-14-first-sbom.sh)
- **templates** (13): [Trivy configuration — severity gate for workload image scanning.](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [Syft configuration — control which package managers are cataloered.](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [Syft configuration — SBOM pipeline scaffold](../syft/templates/sbom-pipeline-scaffold/syft.yaml) — _…and 10 more under `syft/`_
- **manifests** (4): [pipeline — a scan job resolves the artifact reference from a](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft SBOM generation with OCI registry push and attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml) — _…and 1 more under `syft/`_
- **dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 1 more under `syft/`_

## templates · 45 files

- **primer:** [templates — quick primer](../templates/notes/0000-primer-templates.md)
- **notes** (1): [templates quickstart — what tripped me up](../templates/notes/2026-10-19-templates-quickstart.md)
- **docs** (1): [Reconciling the linux-automation README's deploy.sh path](../templates/docs/2026-10-19-linux-automation-deploy-path.md)
- **scripts** (1): [Template catalog validator for the kit's own template index.](../templates/scripts/template-catalog-validator.py)
- **configs** (3): [Flat variables file vs cookiecutter.json: two ways to parameterize the same](../templates/configs/flat-vs-cookiecutter-variable-profiles.yaml), [Minimal shared template index configuration for the kit](../templates/configs/2026-10-19-template-index-config.yaml), [My first template variable set — plain defaults I reuse when rendering a starter project.](../templates/configs/2026-09-20-first-template-variables.yaml)
- **snippets** (1): [2026 10 19 Minimal Template Snippet](../templates/snippets/2026-10-19-minimal-template-snippet.py)
- **templates** (3): [Cookiecutter](../templates/templates/2026-09-20-first-project-template/cookiecutter.json), [TODO: flesh this out once I render the template for real](../templates/templates/2026-09-20-first-project-template/{{cookiecutter.project_slug}}/app.py), [My first project template](../templates/templates/2026-09-20-first-project-template/README.md)

## terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **notes** (2): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md)
- **docs** (2): [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md)
- **scripts** (4): [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [2026 07 18 Deploy](../terraform/scripts/2026-07-18-deploy.sh), [2026 07 18 Cleanup](../terraform/scripts/2026-07-18-cleanup.sh) — _…and 1 more under `terraform/`_
- **configs** (12): [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Small reusable module: environment-aware naming + tagging.](../terraform/configs/small-module-from-scratch.hcl), [Promotes the sample-app module from dev to prod through CI.](../terraform/configs/environments-promotion/promote-ci.yml) — _…and 9 more under `terraform/`_
- **snippets** (1): [2026 07 20 Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [Versions](../terraform/templates/module-registry-publish-consume/versions.tf), [Variables](../terraform/templates/module-registry-publish-consume/variables.tf), [Outputs](../terraform/templates/module-registry-publish-consume/outputs.tf) — _…and 2 more under `terraform/`_
- **manifests** (1): [Terraform Cloud workspace automation configuration](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (4): [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md) — _…and 1 more under `terrascan/`_
- **docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md)
- **scripts** (2): [Minimal Terrascan CI script: scan Terraform and fail on high severity violations](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Terrascan policy-as-code workflow: scan IaC with custom Rego policies and gate](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [Trying to write a custom Terrascan rule for S3 bucket policies](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan configuration template.](../terrascan/configs/terrascan-config-template.yaml)
- **snippets** (2): [tiny Terraform that should flag a few Terrascan rules](../terrascan/snippets/tiny-tf-with-findings.tf), [Deliberately insecure Terraform — testing Terrascan rules](../terrascan/snippets/insecure-terraform.tf)
- **templates** (6): [Terrascan scanning pipeline scaffold runner.](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [Custom Terrascan policy: require encryption on S3 buckets.](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [Terrascan scan configuration scaffold.](../terrascan/templates/scanning-pipeline-scaffold/config.yaml) — _…and 3 more under `terrascan/`_
- **manifests** (1): [Terrascan GitHub Actions CI workflow for multi-IaC scanning.](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (2): [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md)
- **docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [This is one way to do it; the docs also suggest using `tetragon generate` for](../tetragon/scripts/build-tetragon-policy.sh), [Build a Tetragon file-access tracing policy from a small argument list.](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [I wanted a simple pipeline that collects Tetragon events,](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **configs** (4): [Tetragon runtime-monitoring policy for Kubernetes.](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Tetragon policy approaches — comparing two configurations.](../tetragon/configs/policy-approaches-comparison.yaml), [My first TracingPolicy — observes exec and file access events](../tetragon/configs/first-tracing-policy-exec-file.yaml) — _…and 1 more under `tetragon/`_

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (2): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md)
- **scripts** (1): [What I learned running my first tfsec scan.](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [Minimal tfsec scan config — what I started with.](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **notes** (7): [Trivy scanning performance optimization — cache strategies and parallel execution](../trivy/notes/scanning-performance-optimization.md), [Trivy first image scan — what tripped me up](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md) — _…and 4 more under `trivy/`_
- **docs** (6): [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy database migration guide](../trivy/docs/trivy-database-migration-guide.md), [Trivy SBOM Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md) — _…and 3 more under `trivy/`_
- **scripts** (6): [Multi-target Trivy scanner: images, filesystems, and Git repos](../trivy/scripts/multi-target-scanner.sh), [Automated image vulnerability scanning pipeline with Trivy](../trivy/scripts/image-vuln-pipeline.sh), [Ignore Rules Pipeline](../trivy/scripts/ignore-rules-pipeline.sh) — _…and 3 more under `trivy/`_
- **configs** (4): [Trivy configuration for targeted scanning](../trivy/configs/trivy-scan-config.yaml), [Trivy config used by the CI image-scan gate lesson (learn/03-shift-left/09-trivy-ci-gate.md).](../trivy/configs/trivy-ci-gate.yml), [Minimal starter Trivy scan config for the kit (L2 learner config).](../trivy/configs/2026-10-19-minimal-trivy-config.yaml) — _…and 1 more under `trivy/`_
- **snippets** (1): [Scan a Docker image with Trivy and print the vulnerability report](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [Trivy monorepo scanner configuration](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Trivy configuration for Kubernetes workload scanning](../trivy/templates/trivy-k8s-workload-scanning/trivy-config.yaml), [Multi-target Trivy scanner for monorepos.](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh) — _…and 7 more under `trivy/`_
- **manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator — Kubernetes-native vulnerability scanning](../trivy/manifests/trivy-operator-deployment.yaml)
- **dockerfiles** (1): [When to use: For scanning container images, filesystems, etc., with custom Rego policies.](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## trufflehog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (3): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md)
- **docs** (4): [Trufflehog secrets database migration guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md) — _…and 1 more under `trufflehog/`_
- **scripts** (3): [Minimal pre-commit hook: scans staged files for secrets with TruffleHog](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi-repo TruffleHog secret scanning pipeline with JSON output aggregation](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **configs** (2): [Trying out custom regex rules and entropy tuning for TruffleHog](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom TruffleHog detector rules for proprietary credential patterns](../trufflehog/configs/custom-detector-rules.yaml)
- **snippets** (3): [Scan a GitHub repository for leaked secrets using TruffleHog](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Create a test file with fake secrets and scan it with TruffleHog](../trufflehog/snippets/fake-secrets-test.sh), [My first trufflehog scan — checking my local checkout for leaked secrets.](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **templates** (28): [TruffleHog Secret Scan — GitLab CI](../trufflehog/templates/trufflehog-ci-integration/.gitlab/ci/trufflehog-scan.yml), [TruffleHog Secret Scan — GitHub Actions](../trufflehog/templates/trufflehog-ci-integration/.github/workflows/trufflehog-scan.yml), [TruffleHog Shared Scan Configuration](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml) — _…and 25 more under `trufflehog/`_
- **manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [inside a CI/CD pipeline — a scan job runs TruffleHog over](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [Installs TruffleHog and wraps it for use as a pre-commit scanning container.](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [TruffleHog pipeline scanner container.](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **notes** (3): [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md)
- **docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [Vault PKI secrets engine workflow — certificate issuance, renewal, and revocation.](../vault/scripts/vault-pki-workflow.sh), [Minimal Vault KV CRUD — write, read, list, delete secrets](../vault/scripts/vault-kv-crud.sh), [Build a Vault dynamic secrets workflow for database credentials from scratch](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 1 more under `vault/`_
- **configs** (3): [Vault multi-environment access control policies](../vault/configs/multi-environment-access-control.hcl), [2026 09 04 Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [2026 06 26 Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [First Vault secret: write and read back using the CLI](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **manifests** (2): [Vault Agent sidecar injection for secret refresh without pod restarts.](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault deployment manifest for cluster environments.](../vault/manifests/vault-cluster-deployment.yaml)
- **dockerfiles** (1): [Plugins are bundled into the image so a single container can start](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [Comparing Vault secrets backend patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## zap · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **notes** (5): [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md) — _…and 2 more under `zap/`_
- **docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration reference for application security testing](../zap/docs/zap-integration-reference.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md) — _…and 2 more under `zap/`_
- **scripts** (3): [GitHub Code Scanning. Designed for CI pipeline use.](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Usage: ./zap-baseline-scan.sh <target_url>](../zap/scripts/zap-baseline-scan.sh), [Usage: ./dast-workflow-from-scratch.sh <target_url> [api_key]](../zap/scripts/dast-workflow-from-scratch.sh)
- **configs** (3): [ZAP DAST workflow aligned with the repository's own workflow standards.](../zap/configs/zap-dast-github-actions-workflow.yaml), [ZAP authenticated scan context — form-based auth](../zap/configs/zap-authenticated-scan-context.yaml), [ZAP Automation Framework plan — CI-integrated DAST scanning](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **snippets** (4): [My first ZAP spider scan via API](../zap/snippets/my-first-zap-spider-scan.sh), [My first ZAP CLI baseline scan](../zap/snippets/my-first-zap-baseline-scan.sh), [Authenticated ZAP scan with a context configuration](../zap/snippets/authenticated-scan-with-context.sh) — _…and 1 more under `zap/`_
- **templates** (7): [Run: zap.sh -cmd -autorun zap-automation-plan.yaml -job TARGET_URL "<url>" -job REPORT_DIR "<dir>"](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Usage:   ./run-zap-dast.sh <target_url> [output_dir] [plan_file]](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [Quick scan: spider + passive scan only](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml) — _…and 4 more under `zap/`_
- **manifests** (1): [scan on every pull request and a full Automation Framework scan on](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [for CI-driven DAST scanning. Plans are embedded so no external context](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
