# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## Ansible · 34 files

- **Notes** (3): [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **Docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **Scripts** (5): [last_verified: 2026-08-04 · ansible n/a](../ansible/scripts/2026-08-04-bootstrap-node.sh), [last_verified: 2026-10-27 · ansible n/a](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh), [last_verified: 2026-07-04 · ansible 2.15.x](../ansible/scripts/bootstrap-target-node.sh)  _…and 2 more under `ansible/` — browse the folder._
- **Configs** (3): [last_verified: 2026-09-15 · ansible-core 2.21.4](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml), [last_verified: 2026-09-21 · ansible-core 2.21.4](../ansible/configs/small-ansible-project.yaml), [last_verified: 2026-10-19 · ansible-core 2.21.5](../ansible/configs/terraform-nginx-integration.yaml)
- **Snippets** (1): [last_verified: 2026-08-25 · ansible](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **Templates** (21): [last_verified: 2026-10-15 · ansible 2.15+](../ansible/templates/ansible-roles-staging-production/.gitignore), [Ansible Roles Scaffold — Staging & Production Inventories](../ansible/templates/ansible-roles-staging-production/README.md), [last_verified: 2026-10-15 · ansible 2.15+](../ansible/templates/ansible-roles-staging-production/ansible.cfg)  _…and 18 more under `ansible/` — browse the folder._

## Argocd · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **Notes** (6): [Install ArgoCD on a local cluster and deploy my first app](../argocd/notes/2026-07-06-install-argocd-first-app.md), [argocd/ root folder — README Layout entry](../argocd/notes/2026-07-25-readme-layout.md), [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md)  _…and 3 more under `argocd/` — browse the folder._
- **Docs** (3): [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md)
- **Scripts** (1): [last_verified: 2026-10-27 · argocd —](../argocd/scripts/argocd-api-automation.sh)
- **Configs** (2): [last_verified: 2026-08-17 · ArgoCD 3.5.1](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml), [last_verified: 2026-09-21 · argocd v3.5.2](../argocd/configs/2026-09-20-values-dev.yaml)
- **Templates** (11): [ArgoCD App of Apps — Multi-Environment GitOps Scaffold](../argocd/templates/app-of-apps-multienv/README.md), [last_verified: 2026-10-27 · argocd n/a](../argocd/templates/app-of-apps-multienv/apps/environments/development/app.yaml), [last_verified: 2026-10-27 · argocd n/a](../argocd/templates/app-of-apps-multienv/apps/environments/production/app.yaml)  _…and 8 more under `argocd/` — browse the folder._
- **Manifests** (5): [last_verified: 2026-07-06 · ArgoCD n/a](../argocd/manifests/2026-07-06-sample-app-application.yaml), [last_verified: 2026-08-12 · ArgoCD 3.5.0](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml), [last_verified: 2026-10-28 · argocd v3.5.6](../argocd/manifests/2026-10-28-install.yaml)  _…and 2 more under `argocd/` — browse the folder._

## Checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **Notes** (4): [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md)  _…and 1 more under `checkov/` — browse the folder._
- **Docs** (6): [Checkov AI infrastructure checks reference](../checkov/docs/checkov-ai-infrastructure-checks.md), [Checkov integration patterns: Terraform plan scanning and custom policies](../checkov/docs/checkov-integration-patterns.md), [Checkov v3 migration guide: removed flags, custom-check API changes, and CI updates](../checkov/docs/checkov-v3-migration-guide.md)  _…and 3 more under `checkov/` — browse the folder._
- **Scripts** (4): [last_verified: 2026-10-07 · checkov n/a](../checkov/scripts/checkov-health-check-and-rollback.sh), [Deep Checkov Terraform plan analysis script with CI/CD gating.](../checkov/scripts/deep-terraform-plan-scan.sh), [Purpose: Export a Terraform plan to JSON and evaluate it with Checkov.](../checkov/scripts/scan-terraform-plan.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Configs** (4): [Checkov CI config — framework selection, skip-list, CI-optimized settings](../checkov/configs/checkov-ci-config.yaml), [Checkov config: skip lists and severity thresholds for targeted scanning](../checkov/configs/checkov-skip-severity-config.yaml), [last_verified: 2026-08-29 · checkov](../checkov/configs/platform-config.yaml)  _…and 1 more under `checkov/` — browse the folder._
- **Snippets** (4): [Scan A Terraform File](../checkov/snippets/scan-a-terraform-file.py), [Scan a Kubernetes manifest with Checkov and interpret findings](../checkov/snippets/scan-kubernetes.sh), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py)  _…and 1 more under `checkov/` — browse the folder._
- **Templates** (16): [Run Checkov against the configured targets](../checkov/templates/multi-iac-scan-project/Makefile), [Checkov Multi-IaC Scan Project](../checkov/templates/multi-iac-scan-project/README.md), [Checkov configuration for multi-IaC scanning](../checkov/templates/multi-iac-scan-project/checkov-config.yaml)  _…and 13 more under `checkov/` — browse the folder._
- **Manifests** (3): [last_verified: 2026-08-16 · checkov](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml)
- **Notebooks** (4): [Compare Builtin Vs Custom K8S](../checkov/notebooks/compare-builtin-vs-custom-k8s.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb)  _…and 1 more under `checkov/` — browse the folder._
- **Policies** (2): [last_verified: 2026-11-12 · checkov 3.4.4](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml), [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml)

## Codeql · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **Notes** (5): [Following the CodeQL quickstart: custom query and upload trip-ups](../codeql/notes/2026-06-05-install-codeql-first-analysis.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md)  _…and 2 more under `codeql/` — browse the folder._
- **Docs** (4): [CodeQL database migration guide](../codeql/docs/codeql-database-migration-guide.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md), [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md)  _…and 1 more under `codeql/` — browse the folder._
- **Scripts** (2): [last_verified: 2026-10-22 · codeql n/a](../codeql/scripts/codeql-security-issue-detector.py), [picked OSCommandInjection because the docs called out the path specifically](../codeql/scripts/first-codeql-analysis.sh)
- **Configs** (2): [last_verified: 2026-10-22 · codeql n/a](../codeql/configs/codeql-analysis-workflow.yaml), [My first CodeQL workflow for GitHub Actions](../codeql/configs/first-codeql-analysis.yml)
- **Snippets** (6): [last_verified: 2026-09-25 · codeql (CLI not pinned — release-neutral example)](../codeql/snippets/2026-09-24-first-codeql-query.py), [2026 10 27 Hardcoded Secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql), [Find Hardcoded Creds](../codeql/snippets/find-hardcoded-creds.ql)  _…and 3 more under `codeql/` — browse the folder._
- **Templates** (7): [CodeQL custom query pack scaffold with CI integration harness](../codeql/templates/custom-query-pack-ci-harness/README.md), [last_verified: 2026-09-18 · codeql n/a](../codeql/templates/custom-query-pack-ci-harness/fixtures/basic/known-bad.py), [last_verified: 2026-09-18 · codeql n/a](../codeql/templates/custom-query-pack-ci-harness/fixtures/basic/known-good.py)  _…and 4 more under `codeql/` — browse the folder._
- **Manifests** (3): [last_verified: 2026-10-09 · codeql n/a](../codeql/manifests/codeql-cicd-pipeline.yaml), [last_verified: 2026-09-19 · codeql n/a](../codeql/manifests/codeql-multi-language-scan.yaml), [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · CodeQL n/a](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **Notebooks** (2): [last_verified: 2026-10-11 · codeql n/a](../codeql/notebooks/codeql-query-comparison-patterns.ipynb), [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb)

## Cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **Notes** (5): [Installing Cosign and signing my first image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md)  _…and 2 more under `cosign/` — browse the folder._
- **Docs** (4): [Integrating cosign with container signing pipelines](../cosign/docs/container-signing-pipeline.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md)  _…and 1 more under `cosign/` — browse the folder._
- **Scripts** (3): [last_verified: 2026-08-21 · cosign n/a](../cosign/scripts/cosign-key-management-workflow.sh), [Minimal image signing + verification with Cosign — my first attempt](../cosign/scripts/minimal-sign-verify.sh), [Verify a signed container image with Cosign](../cosign/scripts/verify-signed-image.sh)
- **Configs** (2): [last_verified: 2026-09-24 · cosign n/a](../cosign/configs/cosign-signature-configuration.yaml), [This workflow signs a container image pushed from the same workflow run](../cosign/configs/keyless-signing-github-actions.yaml)
- **Snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **Manifests** (2): [last_verified: 2026-07-10 · cosign n/a](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml), [last_verified: 2026-08-20 · cosign n/a](../cosign/manifests/signed-container-build-oidc.yaml)
- **Dockerfiles** (2): [last_verified: 2026-08-25 · cosign n/a](../cosign/dockerfiles/custom-cosign-image.Dockerfile), [last_verified: 2026-08-25 · cosign n/a](../cosign/dockerfiles/entrypoint.sh)
- **Notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## Defectdojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **Notes** (4): [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md)  _…and 1 more under `defectdojo/` — browse the folder._
- **Docs** (2): [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md), [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md)
- **Scripts** (3): [last_verified: 2026-09-20 · defectdojo n/a](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh), [last_verified: 2026-10-20 · DefectDojo API v2](../defectdojo/scripts/product-engagement-setup.py), [last_verified: 2026-10-20 · DefectDojo API v2](../defectdojo/scripts/product-scan-import.py)
- **Configs** (2): [last_verified: 2026-09-21 · defectdojo n/a](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml), [last_verified: 2026-10-20 · defectdojo n/a](../defectdojo/configs/api-vs-ui-ingestion.yaml)
- **Snippets** (2): [last_verified: 2026-10-19 · DefectDojo API v2](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py), [Start DefectDojo locally with Docker Compose](../defectdojo/snippets/install-defectdojo-first-scan-report.sh)
- **Templates** (6): [DefectDojo Scan Ingestion Starter - Environment Configuration](../defectdojo/templates/defectdojo-scan-ingestion-starter/.env.example), [DefectDojo Scan Ingestion Starter](../defectdojo/templates/defectdojo-scan-ingestion-starter/README.md), [Scanner to DefectDojo scan_type mapping](../defectdojo/templates/defectdojo-scan-ingestion-starter/configs/scanner-configs.yaml)  _…and 3 more under `defectdojo/` — browse the folder._

## Dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **Notes** (7): [Dependabot on my first repo — getting a version-bump PR](../dependabot/notes/2026-06-15-dependabot-first-repo-bump-pr.md), [Enabling Dependabot on my first repo and triggering a version bump PR](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md), [Enabling Dependabot alerts — what tripped me up](../dependabot/notes/2026-07-10-enabling-dependabot-alerts.md)  _…and 4 more under `dependabot/` — browse the folder._
- **Docs** (4): [Dependabot security alert migration patterns](../dependabot/docs/dependabot-security-alert-migration-patterns.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md), [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md)  _…and 1 more under `dependabot/` — browse the folder._
- **Scripts** (2): [last_verified: 2026-08-04 · dependabot n/a](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py), [last_verified: 2026-08-20 · dependabot n/a](../dependabot/scripts/dependabot-alert-aggregation.py)
- **Configs** (5): [last_verified: 2026-07-10 · dependabot n/a](../dependabot/configs/2026-07-10-npm-version-strategy.yaml), [last_verified: 2026-07-18 · Dependabot n/a](../dependabot/configs/2026-07-18-python-project-version-update.yaml), [last_verified: 2026-09-26 · dependabot n/a](../dependabot/configs/dependabot-configuration-template.yaml)  _…and 2 more under `dependabot/` — browse the folder._
- **Notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## Docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **Notes** (2): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md), [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **Docs** (2): [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md), [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md)
- **Scripts** (3): [last_verified: 2026-07-18 · Docker n/a](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh), [last_verified: 2026-08-05 · docker n/a](../docker/scripts/build-multi-service-compose-app.sh), [last_verified: 2026-09-23 · docker 27.3.1](../docker/scripts/reusable-build.sh)
- **Configs** (1): [last_verified: 2026-08-05 · docker n/a](../docker/configs/docker-compose-dev-environment.yaml)
- **Templates** (7): [last_verified: 2026-09-23 · docker n/a](../docker/templates/multi-service-setup/.env.example), [Docker multi-service setup — project scaffold](../docker/templates/multi-service-setup/README.md), [last_verified: 2026-09-23 · docker n/a](../docker/templates/multi-service-setup/api/Dockerfile)  _…and 4 more under `docker/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-25 · docker n/a](../docker/manifests/docker-compose-production.yaml)
- **Dockerfiles** (3): [last_verified: 2026-07-10 · docker n/a](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile), [last_verified: 2026-07-12 · Docker n/a](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [last_verified: 2026-10-28 · docker n/a](../docker/dockerfiles/small-app.Dockerfile)

## Falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **Notes** (6): [My first Falco install and detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [Understanding Falco's rule file structure — macros, lists, and the append trick](../falco/notes/2026-06-15-falco-rules-macros-lists.md), [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md)  _…and 3 more under `falco/` — browse the folder._
- **Docs** (4): [Falco rule optimization patterns — reducing noise with priority-based filtering](../falco/docs/rule-optimization-priority-filtering.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md)  _…and 1 more under `falco/` — browse the folder._
- **Scripts** (3): [Purpose: Deploy custom Falco ruleset via Helm to Kubernetes cluster](../falco/scripts/deploy-falco-ruleset.sh), [Trying to deploy Falco on Kubernetes with alert forwarding via Falcosidekick](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Trying to deploy Falco on Kubernetes with alert forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh)
- **Configs** (4): [2026 06 10 First Custom Rule Detect Shell In Container](../falco/configs/2026-06-10-first-custom-rule-detect-shell-in-container.yaml), [last_verified: 2026-10-03 · falco 0.38.0](../falco/configs/2026-10-03-minimal-runtime-config.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **Templates** (4): [Falco custom rules library scaffold](../falco/templates/falco-custom-rules-library/README.md), [last_verified: 2026-09-19 · falco n/a](../falco/templates/falco-custom-rules-library/examples/override-example.yaml), [last_verified: 2026-09-19 · falco n/a](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-19 · falco n/a](../falco/manifests/falco-k8s-admission-control.yaml)
- **Notebooks** (2): [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb), [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb)

## Git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **Notes** (3): [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Git — quick primer](../git/notes/0000-primer-git.md)
- **Docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **Scripts** (4): [last_verified: 2026-07-10 · git n/a](../git/scripts/2026-07-10-local-ci-simulation.sh), [last_verified: 2026-07-12 · Git 2.54.0](../git/scripts/2026-07-12-bump-version.sh), [last_verified: 2026-08-24 · git n/a](../git/scripts/2026-08-24-first-repo-stage-log.sh)  _…and 1 more under `git/` — browse the folder._
- **Configs** (1): [last_verified: 2026-09-22 · Git n/a](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **Snippets** (1): [last_verified: 2026-07-04 · git n/a](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## Gitguardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **Notes** (6): [First ggshield scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [Following the ggshield quickstart](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md), [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md)  _…and 3 more under `gitguardian/` — browse the folder._
- **Docs** (4): [GitGuardian CI/CD secret scanning integration](../gitguardian/docs/cicd-secret-scanning-integration.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md), [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md)  _…and 1 more under `gitguardian/` — browse the folder._
- **Scripts** (4): [last_verified: 2026-10-20 - gitguardian n/a](../gitguardian/scripts/2026-10-20-first-ggshield-scan.sh), [gg-incident-response-pipeline.sh](../gitguardian/scripts/gg-incident-response-pipeline.sh), [last_verified: 2026-08-21 · GitGuardian n/a](../gitguardian/scripts/gitguardian-api-integration.py)  _…and 1 more under `gitguardian/` — browse the folder._
- **Configs** (3): [.Ggshield](../gitguardian/configs/.ggshield.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [last_verified: 2026-10-03 · gitguardian n/a](../gitguardian/configs/policy-configuration.yaml)
- **Snippets** (2): [Custom policy engine example with ggshield CLI](../gitguardian/snippets/custom-policy-engine-ggshield.sh), [Scan current directory for secrets](../gitguardian/snippets/my-first-ggshield-commands.sh)
- **Templates** (8): [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.ggshield/allowlist.yaml), [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.gitignore), [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/Makefile)  _…and 5 more under `gitguardian/` — browse the folder._
- **Notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## Github-Actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **Notes** (7): [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-07-14-explore-github-actions.md), [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-08-04-explore-github-actions.md), [Install GitHub CLI and run my first `gh` command — what tripped me up](../github-actions/notes/2026-08-26-install-gh-cli-first-command.md)  _…and 4 more under `github-actions/` — browse the folder._
- **Docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **Scripts** (1): [last_verified: 2026-10-21 · GitHub Actions n/a](../github-actions/scripts/triage-latest-failed-run.sh)
- **Configs** (8): [last_verified: 2026-07-14 · GitHub Actions n/a](../github-actions/configs/2026-07-14-first-github-actions-workflow.yaml), [last_verified: 2026-08-04 · GitHub Actions n/a](../github-actions/configs/2026-08-04-first-workflow.yaml), [last_verified: 2026-09-10 · GitHub Actions n/a](../github-actions/configs/2026-09-10-minimal-ci-workflow.yaml)  _…and 5 more under `github-actions/` — browse the folder._
- **Snippets** (3): [last_verified: 2026-08-26 · GitHub Actions n/a](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml), [last_verified: 2026-08-26 · GitHub Actions n/a](../github-actions/snippets/2026-08-26-first-workflow.yaml), [last_verified: 2026-10-14 · GitHub Actions n/a](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)
- **Manifests** (2): [last_verified: 2026-08-04 · GitHub Actions n/a](../github-actions/manifests/2026-08-04-pr-validation.yml), [last_verified: 2026-08-04 · github-actions n/a](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml)

## Gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **Notes** (3): [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **Docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **Scripts** (3): [last_verified: 2026-09-26 · gitleaks n/a](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh), [last_verified: 2026-10-13 · gitleaks n/a](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [last_verified: 2026-10-25 · gitleaks n/a](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh)
- **Configs** (2): [last_verified: 2026-10-07 · gitleaks n/a](../gitleaks/configs/2026-10-07-detection-rules.yaml), [last_verified: 2026-10-26 · gitleaks n/a](../gitleaks/configs/gitleaks-config.toml)

## Grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **Notes** (4): [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md)  _…and 1 more under `grafana/` — browse the folder._
- **Docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **Scripts** (1): [last_verified: 2026-10-27 · grafana n/a](../grafana/scripts/build-dashboard-provisioning.py)
- **Configs** (3): [last_verified: 2026-09-19 · grafana n/a](../grafana/configs/2026-09-19-first-datasource.yaml), [last_verified: 2026-10-14 · grafana n/a](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json)
- **Snippets** (1): [last_verified: 2026-10-14 · Grafana n/a](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **Manifests** (1): [last_verified: 2026-10-26 · grafana n/a](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **Notes** (5): [Installing Grype and running my first scan](../grype/notes/2026-05-31-install-grype.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md)  _…and 2 more under `grype/` — browse the folder._
- **Docs** (3): [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md)
- **Scripts** (9): [Purpose: CI-ready Grype scanning wrapper with configurable severity thresholds](../grype/scripts/ci-ready-grype-scan.sh), [last_verified: 2026-07-10 · grype n/a](../grype/scripts/grype-end-to-end-scan-pipeline.sh), [last_verified: 2026-07-21 · grype n/a](../grype/scripts/grype-pipeline-ci-scan.sh)  _…and 6 more under `grype/` — browse the folder._
- **Configs** (2): [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml), [last_verified: 2026-10-05 · grype](../grype/configs/grype-filtering-configuration-template.yaml)
- **Snippets** (3): [last_verified: 2026-10-27 · grype n/a](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [My first Grype commands — scanning images and filtering results](../grype/snippets/my-first-grype-commands.sh)
- **Manifests** (2): [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml), [last_verified: 2026-07-05 · grype n/a](../grype/manifests/grype-sarif-reusable-workflow.yaml)
- **Dockerfiles** (1): [syntax=docker/dockerfile:1](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **Notebooks** (2): [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb), [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb)

## Helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **Notes** (4): [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md)  _…and 1 more under `helm/` — browse the folder._
- **Docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **Scripts** (1): [last_verified: 2026-10-20 · helm n/a](../helm/scripts/build-and-deploy-chart.sh)
- **Configs** (1): [last_verified: 2026-10-23 · helm n/a](../helm/configs/values-file-vs-set-flags.yaml)
- **Manifests** (2): [last_verified: 2026-07-15 · helm n/a](../helm/manifests/2026-07-15-first-chart-values.yaml), [last_verified: 2026-09-21 · helm n/a](../helm/manifests/2026-09-21-minimal-service-chart.yaml)
- **Charts** (4): [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/Chart.yaml), [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/values-dev.yaml), [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/values-prod.yaml)  _…and 1 more under `helm/` — browse the folder._

## Kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (4): [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md)  _…and 1 more under `kubernetes/` — browse the folder._
- **Docs** (2): [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md), [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md)
- **Scripts** (2): [last_verified: 2026-10-20 · kubernetes v1.32.0](../kubernetes/scripts/2026-10-20-quickstart-repro.sh), [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh)
- **Configs** (3): [last_verified: 2026-10-14 · kubernetes n/a](../kubernetes/configs/2026-10-14-minimal-namespace.yaml), [last_verified: 2026-10-20 · kubernetes v1.32.0](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [last_verified: 2026-09-22 · kubernetes n/a](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml)
- **Templates** (5): [Cluster bootstrap: CNI, CSI, Ingress, Cert-Manager](../kubernetes/templates/cluster-bootstrap/README.md), [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml), [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml)  _…and 2 more under `kubernetes/` — browse the folder._
- **Manifests** (4): [last_verified: 2026-07-15 · kubectl n/a](../kubernetes/manifests/2026-07-15-first-pod-service.yaml), [last_verified: 2026-09-10 · kubectl n/a](../kubernetes/manifests/2026-09-10-first-pod.yaml), [last_verified: 2026-10-29 · kubernetes n/a](../kubernetes/manifests/kustomize-overlays.yaml)  _…and 1 more under `kubernetes/` — browse the folder._

## Kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **Notes** (3): [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **Docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **Scripts** (2): [last_verified: 2026-10-20 · kustomize n/a](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh), [last_verified: 2026-10-23 · kustomize n/a](../kustomize/scripts/bases-vs-remote-resources.sh)
- **Configs** (10): [last_verified: 2026-07-08 · kustomize n/a](../kustomize/configs/2026-07-08-minimal-kustomization.yaml), [last_verified: 2026-09-22 · kustomize n/a](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml), [last_verified: 2026-11-16 · kustomize n/a](../kustomize/configs/environment-overlays/base/configmap.yaml)  _…and 7 more under `kustomize/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-21 · kustomize n/a](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Linux · 7 files

- **Notes** (3): [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **Docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **Scripts** (2): [last_verified: 2026-10-31 · linux n/a](../linux/scripts/find-large-logs.sh), [last_verified: 2026-10-03 · linux n/a](../linux/scripts/health-check-and-rollback.sh)
- **Configs** (1): [last_verified: 2026-08-06 · lin n/a](../linux/configs/2026-08-06-cron-job-configuration.ini)

## Nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **Notes** (3): [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **Scripts** (1): [last_verified: 2026-10-15 · nuclei n/a](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **Configs** (1): [last_verified: 2026-10-15 · nuclei n/a](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## Opa · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **Notes** (5): [Installing OPA and exploring the REPL](../opa/notes/2026-06-06-install-opa-repl.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md), [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md)  _…and 2 more under `opa/` — browse the folder._
- **Docs** (4): [OPA Gatekeeper constraint template design patterns for pod security](../opa/docs/constraint-template-design-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md)  _…and 1 more under `opa/` — browse the folder._
- **Scripts** (2): [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/scripts/export-audit-results.sh), [testing OPA policies locally before deploying to Gatekeeper](../opa/scripts/how-i-test-policies-locally.sh)
- **Configs** (2): [last_verified: 2026-10-06 · opa n/a](../opa/configs/opa-policy-configuration-template.yaml), [trying to write a Gatekeeper ConstraintTemplate + Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml)
- **Snippets** (8): [last_verified: 2026-10-14 · opa n/a](../opa/snippets/2026-10-14-first-rego-policy.py), [last_verified: 2026-11-16 · OPA n/a](../opa/snippets/contradictory-deny.rego), [last_verified: 2026-11-16 · OPA n/a](../opa/snippets/deny-privileged-containers.rego)  _…and 5 more under `opa/` — browse the folder._
- **Templates** (8): [Gatekeeper policy library scaffold](../opa/templates/gatekeeper-policy-library-scaffold/README.md), [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8sallowedregistries.yaml), [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8ssecuritybaseline.yaml)  _…and 5 more under `opa/` — browse the folder._
- **Manifests** (5): [Gatekeeper constraint template library — Kubernetes security baseline](../opa/manifests/README.md), [last_verified: 2026-08-19 · OPA/Gatekeeper n/a](../opa/manifests/constraint-templates.yaml), [last_verified: 2026-08-19 · OPA/Gatekeeper n/a](../opa/manifests/constraints.yaml)  _…and 2 more under `opa/` — browse the folder._
- **Notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## Opentofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **Notes** (4): [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md)  _…and 1 more under `opentofu/` — browse the folder._
- **Docs** (2): [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md), [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md)
- **Scripts** (1): [last_verified: 2026-10-28 · opentofu n/a](../opentofu/scripts/module-registry-publisher.sh)
- **Configs** (3): [last_verified: 2026-07-20 · opentofu n/a](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl), [last_verified: 2026-09-10 · OpenTofu n/a](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [last_verified: 2026-09-21 · OpenTofu 1.8.0](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl)

## Prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **Notes** (5): [prometheus — checking the metrics interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md)  _…and 2 more under `prometheus/` — browse the folder._
- **Scripts** (1): [last_verified: 2026-10-25 · prometheus 2.54.0](../prometheus/scripts/2026-10-25-query-api-python.py)
- **Snippets** (1): [last_verified: 2026-10-25 · prometheus 2.54.0](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## Semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **Notes** (3): [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md), [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **Docs** (8): [Comparing Semgrep Rule-Writing Approaches](../semgrep/docs/comparing-rule-writing-approaches.md), [How I wired Semgrep into a GitHub Actions CI pipeline from scratch](../semgrep/docs/github-actions-ci-from-scratch.md), [Semgrep CI Integration](../semgrep/docs/semgrep-ci-integration.md)  _…and 5 more under `semgrep/` — browse the folder._
- **Scripts** (3): [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py), [This file has a mix of safe and unsafe assignments.](../semgrep/scripts/detect-hardcoded-secrets.py), [Scan a Python codebase with Semgrep and filter by severity](../semgrep/scripts/scan-python-codebase.sh)
- **Configs** (1): [Multi-rule Semgrep pack — combinators and test annotations](../semgrep/configs/multi-rule-pack.yaml)
- **Snippets** (2): [Trying to catch containers with privileged:true anywhere in a YAML manifest](../semgrep/snippets/catch-privileged-containers.yaml), [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml)
- **Manifests** (3): [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml), [last_verified: 2026-10-09 · semgrep n/a](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Semgrep GitLab CI — SAST scanning pipeline](../semgrep/manifests/semgrep-gitlab-ci.yaml)
- **Dockerfiles** (2): [CI entrypoint for the custom Semgrep scanning image.](../semgrep/dockerfiles/ci-entrypoint.sh), [Purpose: Custom Semgrep scanning image with pre-loaded community rules and a CI entrypoint script.](../semgrep/dockerfiles/custom-scanning-image.Dockerfile)
- **Notebooks** (3): [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb)

## Snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **Notes** (6): [Snyk quickstart walkthrough — what I actually ran](../snyk/notes/2026-06-07-snyk-quickstart-walkthrough.md), [Snyk notes — installing the CLI and running my first project test](../snyk/notes/2026-06-08-install-snyk-first-test.md), [Run my first vulnerability scan with Snyk](../snyk/notes/2026-06-14-first-vulnerability-scan.md)  _…and 3 more under `snyk/` — browse the folder._
- **Docs** (4): [Integrating Snyk with CI/CD security scanning](../snyk/docs/integrating-snyk-with-cicd-security-scanning.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md)  _…and 1 more under `snyk/` — browse the folder._
- **Scripts** (2): [last_verified: 2026-10-20 - snyk n/a](../snyk/scripts/2026-10-20-first-snyk-test.sh), [Snyk vulnerability scanning pipeline — test, monitor, fail on high CVEs](../snyk/scripts/snyk-vuln-scan-pipeline.sh)
- **Configs** (3): [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml), [Snyk (https://snyk.io) policy file, patches or ignores known vulnerabilities](../snyk/configs/snyk-dependency-patch-ignore.yaml), [last_verified: 2026-10-08 · snyk n/a](../snyk/configs/snyk-project-configuration-template.yaml)
- **Snippets** (1): [test a project and show summary](../snyk/snippets/my-first-snyk-commands.sh)
- **Templates** (10): [last_verified: 2026-09-02 · snyk (template scaffold)](../snyk/templates/snyk-multilang-scan-scaffold/.snyk), [last_verified: 2026-09-02 · snyk (template scaffold)](../snyk/templates/snyk-multilang-scan-scaffold/Makefile), [Snyk Multi-Language Project Scanning Scaffold](../snyk/templates/snyk-multilang-scan-scaffold/README.md)  _…and 7 more under `snyk/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-03 · snyk (GitHub Actions workflow)](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · Snyk n/a](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **Notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## Sonarqube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **Notes** (3): [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **Scripts** (1): [last_verified: 2026-09-21 · sonarqube n/a](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **Configs** (2): [last_verified: 2026-09-21 · sonarqube n/a](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml), [last_verified: 2026-10-23 · sonarqube n/a](../sonarqube/configs/minimal-project-quality-gate.yaml)
- **Snippets** (1): [last_verified: 2026-07-16 · sonar-scanner](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## Syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **Notes** (5): [Installing Syft and generating my first SBOM](../syft/notes/2026-05-27-install-syft-first-sbom.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md), [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md)  _…and 2 more under `syft/` — browse the folder._
- **Docs** (8): [Syft enterprise registry authentication and caching patterns](../syft/docs/enterprise-registry-auth-caching-patterns.md), [Syft enterprise registry authentication and caching patterns for high-scale CI](../syft/docs/enterprise-registry-auth-caching.md), [Syft output format selection guide](../syft/docs/output-format-selection-guide.md)  _…and 5 more under `syft/` — browse the folder._
- **Scripts** (5): [last_verified: 2026-10-27 · syft n/a](../syft/scripts/2026-10-27-scan-docker-images-aggregate-sboms.sh), [Generate SBOMs in every format Syft supports for a container image](../syft/scripts/gen-multi-format-sboms.sh), [Multi-image SBOM generation pipeline](../syft/scripts/multi-image-sbom-pipeline.sh)  _…and 2 more under `syft/` — browse the folder._
- **Configs** (1): [Syft configuration — cataloger and output preferences](../syft/configs/.syft.yaml)
- **Snippets** (3): [last_verified: 2026-10-14 · syft n/a](../syft/snippets/2026-10-14-first-sbom.sh), [last_verified: 2026-10-27 · syft n/a](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [Generate SBOMs in SPDX and CycloneDX formats from a given image](../syft/snippets/tried-sbom-formats.sh)
- **Templates** (13): [.Gitignore](../syft/templates/sbom-pipeline-scaffold/.gitignore), [Build image, generate SBOM, and run Grype vulnerability scan](../syft/templates/sbom-pipeline-scaffold/Makefile), [SBOM Pipeline Scaffold — Syft + Grype CI Integration](../syft/templates/sbom-pipeline-scaffold/README.md)  _…and 10 more under `syft/` — browse the folder._
- **Manifests** (4): [last_verified: 2026-10-10 · syft n/a](../syft/manifests/syft-cicd-pipeline.yaml), [last_verified: 2026-08-01 · syft n/a](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml), [last_verified: 2026-09-03 · syft n/a](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml)  _…and 1 more under `syft/` — browse the folder._
- **Dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **Notebooks** (4): [Output Format Comparison](../syft/notebooks/output-format-comparison.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb)  _…and 1 more under `syft/` — browse the folder._

## Terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **Notes** (3): [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md), [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **Docs** (2): [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md), [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md)
- **Scripts** (4): [last_verified: 2026-07-13 · terraform n/a](../terraform/scripts/2026-07-13-zip-build.sh), [last_verified: 2026-07-18 · Terraform n/a](../terraform/scripts/2026-07-18-cleanup.sh), [last_verified: 2026-07-18 · Terraform n/a](../terraform/scripts/2026-07-18-deploy.sh)  _…and 1 more under `terraform/` — browse the folder._
- **Configs** (12): [last_verified: 2026-07-15 · terraform n/a](../terraform/configs/2026-07-15-first-config.tf), [last_verified: 2026-08-04 · terraform n/a](../terraform/configs/2026-08-04-first-configuration.hcl), [last_verified: 2026-10-19 · terraform n/a](../terraform/configs/2026-10-19-minimal-quickstart-config.hcl)  _…and 9 more under `terraform/` — browse the folder._
- **Snippets** (1): [last_verified: 2026-07-20 · Terraform n/a](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **Templates** (5): [Terraform Module Registry — Publish and Consume Pattern](../terraform/templates/module-registry-publish-consume/README.md), [last_verified: 2026-10-29 · terraform n/a](../terraform/templates/module-registry-publish-consume/main.tf), [last_verified: 2026-10-29 · terraform n/a](../terraform/templates/module-registry-publish-consume/outputs.tf)  _…and 2 more under `terraform/` — browse the folder._
- **Manifests** (1): [Terraform Cloud workspace automation configuration](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **Eventbridge Lambda** (7): [Dev](../terraform/eventbridge-lambda/environments/dev.tfvars), [Main](../terraform/eventbridge-lambda/main.tf), [Outputs](../terraform/eventbridge-lambda/modules/eventbridge/outputs.tf)  _…and 4 more under `terraform/` — browse the folder._

## Terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **Notes** (5): [First Terrascan scan](../terrascan/notes/2026-06-13-first-scan.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md), [Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md)  _…and 2 more under `terrascan/` — browse the folder._
- **Docs** (3): [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md)
- **Scripts** (2): [last_verified: 2026-08-07 · terrascan n/a](../terrascan/scripts/policy-as-code-workflow.sh), [Minimal Terrascan CI script: scan Terraform and fail on high severity violations](../terrascan/scripts/tried-terrascan-ci-scan.sh)
- **Configs** (2): [last_verified: 2026-09-27 · terrascan n/a](../terrascan/configs/terrascan-config-template.yaml), [Trying to write a custom Terrascan rule for S3 bucket policies](../terrascan/configs/tried-custom-s3-rule.yaml)
- **Snippets** (2): [Deliberately insecure Terraform — testing Terrascan rules](../terrascan/snippets/insecure-terraform.tf), [tiny Terraform that should flag a few Terrascan rules](../terrascan/snippets/tiny-tf-with-findings.tf)
- **Templates** (6): [.Gitignore](../terrascan/templates/scanning-pipeline-scaffold/.gitignore), [Terrascan scanning pipeline scaffold — usage notes](../terrascan/templates/scanning-pipeline-scaffold/README.md), [last_verified: 2026-09-27 · terrascan n/a](../terrascan/templates/scanning-pipeline-scaffold/config.yaml)  _…and 3 more under `terrascan/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-08-07 · terrascan n/a](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **Notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## Tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **Notes** (3): [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **Docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **Scripts** (3): [last_verified: 2026-08-05 · tetragon n/a](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh), [last_verified: 2026-09-26 · tetragon n/a](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [last_verified: 2026-09-22 · tetragon 1.3.0](../tetragon/scripts/build-tetragon-policy.sh)
- **Configs** (4): [last_verified: 2026-08-05 · tetragon n/a](../tetragon/configs/2026-08-05-minimal-network-tracing-policy.yaml), [My first TracingPolicy — observes exec and file access events](../tetragon/configs/first-tracing-policy-exec-file.yaml), [last_verified: 2026-09-26 · tetragon n/a](../tetragon/configs/policy-approaches-comparison.yaml)  _…and 1 more under `tetragon/` — browse the folder._

## Tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **Notes** (3): [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **Scripts** (1): [last_verified: 2026-10-19 · tfsec n/a](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **Configs** (1): [last_verified: 2026-10-19 · tfsec n/a](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **Snippets** (1): [last_verified: 2026-10-28 · tfsec n/a](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **Notes** (8): [Installing Trivy and running my first scan](../trivy/notes/2026-05-24-install-trivy.md), [Following the Trivy quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md), [Install Trivy and scan my first container image](../trivy/notes/2026-07-27-first-container-scan.md)  _…and 5 more under `trivy/` — browse the folder._
- **Docs** (6): [Trivy CI/CD pipeline recipes](../trivy/docs/ci-cd-pipeline-recipes.md), [How I wired Trivy into a CI pipeline with SARIF output](../trivy/docs/ci-pipeline-sarif-output.md), [Trivy vulnerability scanning patterns for multi-arch container images](../trivy/docs/multi-arch-vulnerability-scanning.md)  _…and 3 more under `trivy/` — browse the folder._
- **Scripts** (6): [Scan all container images used in a Docker Compose project with Trivy](../trivy/scripts/compose-multi-scan.sh), [Minimal container image vulnerability scan with Trivy](../trivy/scripts/container-vuln-scan.sh), [Custom Trivy check with Rego policies via Conftest integration](../trivy/scripts/custom-trivy-check-conftest.sh)  _…and 3 more under `trivy/` — browse the folder._
- **Configs** (4): [Trivy monorepo configuration](../trivy/configs/.trivy.yaml), [last_verified: 2026-10-19 · trivy n/a](../trivy/configs/2026-10-19-minimal-trivy-config.yaml), [last_verified: 2026-11-04 · trivy v0.76.1](../trivy/configs/trivy-ci-gate.yml)  _…and 1 more under `trivy/` — browse the folder._
- **Snippets** (1): [Scan a Docker image with Trivy and print the vulnerability report](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): [Trivy Kubernetes Workload Scanning — pipeline scaffold](../trivy/templates/trivy-k8s-workload-scanning/README.md), [Kubernetes CronJob manifest for scheduled Trivy workload scanning](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-cronjob.yaml), [Kubernetes Job manifest for on-demand Trivy workload scanning](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-job.yaml)  _…and 7 more under `trivy/` — browse the folder._
- **Manifests** (2): [Trivy Operator — Kubernetes-native vulnerability scanning](../trivy/manifests/trivy-operator-deployment.yaml), [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml)
- **Dockerfiles** (1): [Purpose: Trivy scanning environment with custom policies.](../trivy/dockerfiles/custom-policies.Dockerfile)
- **Notebooks** (2): [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb), [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb)

## Trufflehog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (4): [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Docs** (4): [Comparing TruffleHog scan modes: git history vs filesystem vs S3 buckets](../trufflehog/docs/comparing-scan-modes-git-filesystem-s3.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md), [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Scripts** (3): [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py), [Multi-repo TruffleHog secret scanning pipeline with JSON output aggregation](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Minimal pre-commit hook: scans staged files for secrets with TruffleHog](../trufflehog/scripts/pre-commit-scan-pipeline.sh)
- **Configs** (2): [Custom TruffleHog detector rules for proprietary credential patterns](../trufflehog/configs/custom-detector-rules.yaml), [Trying out custom regex rules and entropy tuning for TruffleHog](../trufflehog/configs/trufflehog-custom-regex-config.yaml)
- **Snippets** (3): [last_verified: 2026-10-14 · trufflehog n/a](../trufflehog/snippets/2026-10-14-first-secret-scan.sh), [Create a test file with fake secrets and scan it with TruffleHog](../trufflehog/snippets/fake-secrets-test.sh), [Scan a GitHub repository for leaked secrets using TruffleHog](../trufflehog/snippets/scan-github-repo-for-secrets.sh)
- **Templates** (28): [.Gitignore](../trufflehog/templates/github-secret-scanning-integration/.gitignore), [Makefile](../trufflehog/templates/github-secret-scanning-integration/Makefile), [TruffleHog GitHub Secret Scanning Integration](../trufflehog/templates/github-secret-scanning-integration/README.md)  _…and 25 more under `trufflehog/` — browse the folder._
- **Manifests** (2): [last_verified: 2026-10-11 · trufflehog n/a](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml), [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml)
- **Dockerfiles** (2): [last_verified: 2026-10-20 · trufflehog n/a](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile), [Installs TruffleHog and wraps it for use as a pre-commit scanning container.](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile)
- **Notebooks** (3): [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb)

## Vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **Notes** (4): [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md)  _…and 1 more under `vault/` — browse the folder._
- **Docs** (3): [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md)
- **Scripts** (4): [last_verified: 2026-08-22 · HashiCorp Vault n/a](../vault/scripts/cloud-iam-dynamic-secrets.sh), [Build a Vault dynamic secrets workflow for database credentials from scratch](../vault/scripts/vault-db-dynamic-secrets.sh), [Minimal Vault KV CRUD — write, read, list, delete secrets](../vault/scripts/vault-kv-crud.sh)  _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [2026 06 26 Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl), [2026 09 04 Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Vault multi-environment access control policies](../vault/configs/multi-environment-access-control.hcl)
- **Snippets** (2): [last_verified: 2026-08-30 - Vault n/a](../vault/snippets/2026-08-30-first-vault-secret.sh), [Vault Read Write](../vault/snippets/vault-read-write.go)
- **Manifests** (2): [last_verified: 2026-09-29 · Vault n/a](../vault/manifests/vault-cluster-deployment.yaml), [last_verified: 2026-09-15 · Vault n/a](../vault/manifests/vault-sidecar-secrets-refresh.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · HashiCorp Vault n/a](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **Notebooks** (2): [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb), [last_verified: 2026-10-11 · HashiCorp Vault n/a](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb)

## Zap · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **Notes** (6): [Installing OWASP ZAP and exploring the desktop UI](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [ZAP quickstart walkthrough — UI gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md)  _…and 3 more under `zap/` — browse the folder._
- **Docs** (5): [Passive vs active scanning in ZAP — what I learned](../zap/docs/passive-vs-active-scanning-zap.md), [ZAP Automation Framework plan structure](../zap/docs/zap-automation-plan-structure.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md)  _…and 2 more under `zap/` — browse the folder._
- **Scripts** (3): [Purpose: Run a ZAP DAST workflow from spider discovery through active scanning and reporting.](../zap/scripts/dast-workflow-from-scratch.sh), [last_verified: 2026-09-26 · zap n/a](../zap/scripts/zap-baseline-scan.sh), [Purpose: Run a ZAP DAST scan, convert results to SARIF, and upload to](../zap/scripts/zap-dast-sarif-code-scanning.sh)
- **Configs** (3): [ZAP Automation Framework plan — CI-integrated DAST scanning](../zap/configs/ci-dast-automation-framework-plan.yaml), [ZAP authenticated scan context — form-based auth](../zap/configs/zap-authenticated-scan-context.yaml), [last_verified: 2026-10-19 · zap n/a](../zap/configs/zap-dast-github-actions-workflow.yaml)
- **Snippets** (4): [last_verified: 2026-07-16 · OWASP ZAP · Docker](../zap/snippets/2026-07-16-zap-docker-quickstart-json-export.sh), [Authenticated ZAP scan with a context configuration](../zap/snippets/authenticated-scan-with-context.sh), [My first ZAP CLI baseline scan](../zap/snippets/my-first-zap-baseline-scan.sh)  _…and 1 more under `zap/` — browse the folder._
- **Templates** (7): [.Gitignore](../zap/templates/zap-dast-integration-scaffold/.gitignore), [Makefile](../zap/templates/zap-dast-integration-scaffold/Makefile), [ZAP DAST Integration Scaffold](../zap/templates/zap-dast-integration-scaffold/README.md)  _…and 4 more under `zap/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-30 · zap n/a](../zap/manifests/zap-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Purpose: Custom ZAP Docker image with pre-configured Automation Framework plans](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **Notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

