# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## Ansible · 34 files

- **Notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **Docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **Scripts** (5): [last_verified: 2026-10-15 · ansible n/a](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [last_verified: 2026-07-16 · ansible](../ansible/scripts/bootstrap.sh), [last_verified: 2026-07-04 · ansible 2.15.x](../ansible/scripts/bootstrap-target-node.sh)  _…and 2 more under `ansible/` — browse the folder._
- **Configs** (3): [Dynamic inventory plugin: terraform_inv.yml (place in inventory/ or playbook dir)](../ansible/configs/terraform-nginx-integration.yaml), [last_verified: 2026-09-21 · ansible-core 2.21.4](../ansible/configs/small-ansible-project.yaml), [last_verified: 2026-09-15 · ansible-core 2.21.4](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **Snippets** (1): [last_verified: 2026-08-25 · ansible](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **Templates** (21): [last_verified: 2026-10-27 · terraform n/a](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf), [last_verified: 2026-10-27 · kubernetes n/a](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml)  _…and 18 more under `ansible/` — browse the folder._

## Argo CD · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **Notes** (5): [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md), [argocd/ root folder — README Layout recheck](../argocd/notes/2026-08-01-verify-readme-layout.md), [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md)  _…and 2 more under `argocd/` — browse the folder._
- **Docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **Scripts** (1): [last_verified: 2026-10-27 · argocd —](../argocd/scripts/argocd-api-automation.sh)
- **Configs** (2): [last_verified: 2026-09-21 · argocd v3.5.2](../argocd/configs/2026-09-20-values-dev.yaml), [last_verified: 2026-08-17 · ArgoCD 3.5.1](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **Templates** (11): [last_verified: 2026-10-27 · argocd n/a](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [last_verified: 2026-10-27 · argocd n/a](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [last_verified: 2026-10-27 · argocd n/a](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml)  _…and 8 more under `argocd/` — browse the folder._
- **Manifests** (5): [last_verified: 2026-09-22 · argocd v3.5.2](../argocd/manifests/helm-guestbook-application.yaml), [last_verified: 2026-10-28 · argocd n/a](../argocd/manifests/application-set-with-matrix-generator.yaml), [last_verified: 2026-10-28 · argocd v3.5.6](../argocd/manifests/2026-10-28-install.yaml)  _…and 2 more under `argocd/` — browse the folder._

## Checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **Notes** (3): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md)
- **Docs** (6): [Checkov pre-commit hook with version pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Checkov multi-cloud IaC policy management: AWS, Azure, and GCP drift detection patterns](../checkov/docs/multi-cloud-policy-management.md), [Checkov major-version upgrade checklist](../checkov/docs/checkov-v3-upgrade-checklist.md)  _…and 3 more under `checkov/` — browse the folder._
- **Scripts** (4): [last_verified: 2026-10-02 · checkov 3.x](../checkov/scripts/validate-policies.sh), [Purpose: Export a Terraform plan to JSON and evaluate it with Checkov.](../checkov/scripts/scan-terraform-plan.sh), [Deep Checkov Terraform plan analysis script with CI/CD gating.](../checkov/scripts/deep-terraform-plan-scan.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Configs** (4): [last_verified: 2026-11-12 · checkov 3.4.4](../checkov/configs/public-bucket/main.tf), [last_verified: 2026-08-29 · checkov](../checkov/configs/platform-config.yaml), [Checkov config: skip lists and severity thresholds for targeted scanning](../checkov/configs/checkov-skip-severity-config.yaml)  _…and 1 more under `checkov/` — browse the folder._
- **Snippets** (4): [Minimal Terraform with two common misconfigurations](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan a Kubernetes manifest with Checkov and interpret findings](../checkov/snippets/scan-kubernetes.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Templates** (16): [Example Caller Workflow](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [Restrict Ec2 Public Ip](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [No Public S3 Buckets](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml)  _…and 13 more under `checkov/` — browse the folder._
- **Manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [last_verified: 2026-08-16 · checkov](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **Notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb)  _…and 1 more under `checkov/` — browse the folder._
- **Policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [last_verified: 2026-11-12 · checkov 3.4.4](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## CodeQL · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **Notes** (4): [CodeQL CLI: install and first query on a sample repo](../codeql/notes/2026-10-27-install-codeql-first-query.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md)  _…and 1 more under `codeql/` — browse the folder._
- **Docs** (4): [How I wired CodeQL custom queries into a GitHub Actions CI pipeline](../codeql/docs/wired-custom-queries-into-ci.md), [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md)  _…and 1 more under `codeql/` — browse the folder._
- **Scripts** (2): [picked OSCommandInjection because the docs called out the path specifically](../codeql/scripts/first-codeql-analysis.sh), [last_verified: 2026-10-22 · codeql n/a](../codeql/scripts/codeql-security-issue-detector.py)
- **Configs** (2): [My first CodeQL workflow for GitHub Actions](../codeql/configs/first-codeql-analysis.yml), [last_verified: 2026-10-22 · codeql n/a](../codeql/configs/codeql-analysis-workflow.yaml)
- **Snippets** (6): [My first CodeQL commands: creating a database, running a query, and viewing results](../codeql/snippets/my-first-codeql-commands.sh), [Hardcoded Secret From Scratch](../codeql/snippets/hardcoded-secret-from-scratch.ql), [Hardcoded Creds Local Flow](../codeql/snippets/hardcoded-creds-local-flow.ql)  _…and 3 more under `codeql/` — browse the folder._
- **Templates** (7): [last_verified: 2026-09-18 · codeql n/a](../codeql/templates/custom-query-pack-ci-harness/suites/custom-suite.qls), [last_verified: 2026-09-18 · codeql n/a](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [Hardcoded Credential Check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql)  _…and 4 more under `codeql/` — browse the folder._
- **Manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [last_verified: 2026-09-19 · codeql n/a](../codeql/manifests/codeql-multi-language-scan.yaml), [last_verified: 2026-10-09 · codeql n/a](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · CodeQL n/a](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **Notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [last_verified: 2026-10-11 · codeql n/a](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## Cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **Notes** (4): [Cosign — install and my first signing command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md)  _…and 1 more under `cosign/` — browse the folder._
- **Docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md)  _…and 1 more under `cosign/` — browse the folder._
- **Scripts** (3): [Verify a signed container image with Cosign](../cosign/scripts/verify-signed-image.sh), [Minimal image signing + verification with Cosign — my first attempt](../cosign/scripts/minimal-sign-verify.sh), [last_verified: 2026-08-21 · cosign n/a](../cosign/scripts/cosign-key-management-workflow.sh)
- **Configs** (2): [This workflow signs a container image pushed from the same workflow run](../cosign/configs/keyless-signing-github-actions.yaml), [last_verified: 2026-09-24 · cosign n/a](../cosign/configs/cosign-signature-configuration.yaml)
- **Snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **Manifests** (2): [last_verified: 2026-08-20 · cosign n/a](../cosign/manifests/signed-container-build-oidc.yaml), [last_verified: 2026-07-10 · cosign n/a](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **Dockerfiles** (2): [last_verified: 2026-08-25 · cosign n/a](../cosign/dockerfiles/entrypoint.sh), [last_verified: 2026-08-25 · cosign n/a](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **Notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## DefectDojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **Notes** (3): [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md)
- **Docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **Scripts** (3): [last_verified: 2026-10-20 · DefectDojo API v2](../defectdojo/scripts/product-scan-import.py), [last_verified: 2026-10-20 · DefectDojo API v2](../defectdojo/scripts/product-engagement-setup.py), [last_verified: 2026-09-20 · defectdojo n/a](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **Configs** (2): [last_verified: 2026-10-20 · defectdojo n/a](../defectdojo/configs/api-vs-ui-ingestion.yaml), [last_verified: 2026-09-21 · defectdojo n/a](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **Snippets** (2): [Start DefectDojo locally with Docker Compose](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [last_verified: 2026-10-19 · DefectDojo API v2](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **Templates** (6): [last_verified: 2026-10-23 · DefectDojo API v2](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [last_verified: 2026-10-23 · DefectDojo API v2](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py), [DefectDojo + PostgreSQL stack for scan ingestion starter](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml)  _…and 3 more under `defectdojo/` — browse the folder._

## Dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **Notes** (6): [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Setting up Dependabot with a private package registry — what tripped me up](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md)  _…and 3 more under `dependabot/` — browse the folder._
- **Docs** (4): [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md)  _…and 1 more under `dependabot/` — browse the folder._
- **Scripts** (2): [last_verified: 2026-08-20 · dependabot n/a](../dependabot/scripts/dependabot-alert-aggregation.py), [last_verified: 2026-08-04 · dependabot n/a](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **Configs** (5): [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml), [last_verified: 2026-08-18 · Dependabot n/a](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [last_verified: 2026-09-26 · dependabot n/a](../dependabot/configs/dependabot-configuration-template.yaml)  _…and 2 more under `dependabot/` — browse the folder._
- **Notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## Docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **Notes** (1): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md)
- **Docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **Scripts** (3): [last_verified: 2026-09-23 · docker 27.3.1](../docker/scripts/reusable-build.sh), [last_verified: 2026-08-05 · docker n/a](../docker/scripts/build-multi-service-compose-app.sh), [last_verified: 2026-07-18 · Docker n/a](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **Configs** (1): [last_verified: 2026-08-05 · docker n/a](../docker/configs/docker-compose-dev-environment.yaml)
- **Templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [last_verified: 2026-09-23 · docker n/a](../docker/templates/multi-service-setup/web/Dockerfile), [last_verified: 2026-09-23 · docker n/a](../docker/templates/multi-service-setup/compose.yaml)  _…and 4 more under `docker/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-25 · docker n/a](../docker/manifests/docker-compose-production.yaml)
- **Dockerfiles** (3): [last_verified: 2026-10-28 · docker n/a](../docker/dockerfiles/small-app.Dockerfile), [last_verified: 2026-07-12 · Docker n/a](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [last_verified: 2026-07-10 · docker n/a](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## Falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **Notes** (5): [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [Installing Falco and waiting for my first event](../falco/notes/2026-10-15-install-falco-first-event.md), [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md)  _…and 2 more under `falco/` — browse the folder._
- **Docs** (4): [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md)  _…and 1 more under `falco/` — browse the folder._
- **Scripts** (3): [Trying to deploy Falco on Kubernetes with alert forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Trying to deploy Falco on Kubernetes with alert forwarding via Falcosidekick](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Purpose: Deploy custom Falco ruleset via Helm to Kubernetes cluster](../falco/scripts/deploy-falco-ruleset.sh)
- **Configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [last_verified: 2026-10-03 · falco 0.38.0](../falco/configs/2026-10-03-minimal-runtime-config.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **Templates** (4): [last_verified: 2026-09-19 · falco n/a](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [last_verified: 2026-09-19 · falco n/a](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [last_verified: 2026-09-19 · falco n/a](../falco/templates/falco-custom-rules-library/examples/override-example.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-19 · falco n/a](../falco/manifests/falco-k8s-admission-control.yaml)
- **Notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## Git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **Notes** (2): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md)
- **Docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **Scripts** (4): [last_verified: 2026-09-22 · git n/a](../git/scripts/git-automation.sh), [last_verified: 2026-08-24 · git n/a](../git/scripts/2026-08-24-first-repo-stage-log.sh), [last_verified: 2026-07-12 · Git 2.54.0](../git/scripts/2026-07-12-bump-version.sh)  _…and 1 more under `git/` — browse the folder._
- **Configs** (1): [last_verified: 2026-09-22 · Git n/a](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **Snippets** (1): [last_verified: 2026-07-04 · git n/a](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## GitGuardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **Notes** (5): [GitGuardian quickstart — what tripped me up](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [Poking around the gitguardian interface](../gitguardian/notes/2026-10-14-explore-interface.md), [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md)  _…and 2 more under `gitguardian/` — browse the folder._
- **Docs** (4): [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md)  _…and 1 more under `gitguardian/` — browse the folder._
- **Scripts** (4): [Minimal GitGuardian pre-commit hook integration](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [last_verified: 2026-08-21 · GitGuardian n/a](../gitguardian/scripts/gitguardian-api-integration.py), [gg-incident-response-pipeline.sh](../gitguardian/scripts/gg-incident-response-pipeline.sh)  _…and 1 more under `gitguardian/` — browse the folder._
- **Configs** (3): [last_verified: 2026-10-03 · gitguardian n/a](../gitguardian/configs/policy-configuration.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [.Ggshield](../gitguardian/configs/.ggshield.yaml)
- **Snippets** (2): [Scan current directory for secrets](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom policy engine example with ggshield CLI](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **Templates** (8): [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/aggregate-report.sh), [last_verified: 2026-08-19 · GitGuardian ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt)  _…and 5 more under `gitguardian/` — browse the folder._
- **Notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## GitHub Actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **Notes** (6): [GitHub Actions — followed the quickstart, what tripped me up](../github-actions/notes/2026-10-20-followed-quickstart.md), [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md)  _…and 3 more under `github-actions/` — browse the folder._
- **Docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **Scripts** (1): [last_verified: 2026-10-21 · GitHub Actions n/a](../github-actions/scripts/triage-latest-failed-run.sh)
- **Configs** (8): [last_verified: 2026-11-03 · GitHub Actions n/a](../github-actions/configs/sample-app-ci.yml), [last_verified: 2026-10-22 · github-actions n/a](../github-actions/configs/reusable-deployment-workflow.yaml), [last_verified: 2026-10-20 · github-actions n/a](../github-actions/configs/2026-10-20-minimal-ci.yaml)  _…and 5 more under `github-actions/` — browse the folder._
- **Snippets** (3): [last_verified: 2026-10-14 · GitHub Actions n/a](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [last_verified: 2026-08-26 · GitHub Actions n/a](../github-actions/snippets/2026-08-26-first-workflow.yaml), [last_verified: 2026-08-26 · GitHub Actions n/a](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **Manifests** (2): [last_verified: 2026-08-04 · github-actions n/a](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [last_verified: 2026-08-04 · GitHub Actions n/a](../github-actions/manifests/2026-08-04-pr-validation.yml)

## Gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **Notes** (2): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md)
- **Docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **Scripts** (3): [last_verified: 2026-10-25 · gitleaks n/a](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [last_verified: 2026-10-13 · gitleaks n/a](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [# last_verified: 2026-09-26 · gitleaks n/a](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **Configs** (2): [last_verified: 2026-10-26 · gitleaks n/a](../gitleaks/configs/gitleaks-config.toml), [last_verified: 2026-10-07 · gitleaks n/a](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## Grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **Notes** (3): [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md)
- **Docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **Scripts** (1): [last_verified: 2026-10-27 · grafana n/a](../grafana/scripts/build-dashboard-provisioning.py)
- **Configs** (3): [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [last_verified: 2026-10-14 · grafana n/a](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [last_verified: 2026-09-19 · grafana n/a](../grafana/configs/2026-09-19-first-datasource.yaml)
- **Snippets** (1): [last_verified: 2026-10-14 · Grafana n/a](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **Manifests** (1): [last_verified: 2026-10-26 · grafana n/a](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **Notes** (4): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md)  _…and 1 more under `grype/` — browse the folder._
- **Docs** (3): [Integrating Grype with vulnerability management pipelines](../grype/docs/vulnerability-management-pipeline-integration.md), [Grype vulnerability reporting migration patterns](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md)
- **Scripts** (9): [Purpose: Compare vulnerability sets across two container image versions using Grype](../grype/scripts/vuln-diff-two-images.sh), [Minimal Grype scan: vulnerability analysis of a local container image](../grype/scripts/minimal-grype-scan.sh), [Grype vulnerability scanning pipeline with SARIF output](../grype/scripts/grype-vuln-pipeline.sh)  _…and 6 more under `grype/` — browse the folder._
- **Configs** (2): [last_verified: 2026-10-05 · grype](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **Snippets** (3): [My first Grype commands — scanning images and filtering results](../grype/snippets/my-first-grype-commands.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [last_verified: 2026-10-27 · grype n/a](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **Manifests** (2): [last_verified: 2026-07-05 · grype n/a](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **Dockerfiles** (1): [syntax=docker/dockerfile:1](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **Notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## HashiCorp Vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **Notes** (3): [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md)
- **Docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **Scripts** (4): [last_verified: 2026-09-16 · vault n/a](../vault/scripts/vault-pki-workflow.sh), [Minimal Vault KV CRUD — write, read, list, delete secrets](../vault/scripts/vault-kv-crud.sh), [Build a Vault dynamic secrets workflow for database credentials from scratch](../vault/scripts/vault-db-dynamic-secrets.sh)  _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [Vault multi-environment access control policies](../vault/configs/multi-environment-access-control.hcl), [Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **Snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [last_verified: 2026-08-30 - Vault n/a](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **Manifests** (2): [last_verified: 2026-09-15 · Vault n/a](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [last_verified: 2026-09-29 · Vault n/a](../vault/manifests/vault-cluster-deployment.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · HashiCorp Vault n/a](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **Notebooks** (2): [last_verified: 2026-10-11 · HashiCorp Vault n/a](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## Helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **Notes** (3): [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)
- **Docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **Scripts** (1): [last_verified: 2026-10-20 · helm n/a](../helm/scripts/build-and-deploy-chart.sh)
- **Configs** (1): [last_verified: 2026-10-23 · helm n/a](../helm/configs/values-file-vs-set-flags.yaml)
- **Manifests** (2): [last_verified: 2026-09-21 · helm n/a](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [last_verified: 2026-07-15 · helm n/a](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **Charts** (4): [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/values.yaml), [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/values-prod.yaml), [last_verified: 2026-11-15 · helm n/a](../helm/charts/sample-app/values-dev.yaml)  _…and 1 more under `helm/` — browse the folder._

## Kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (3): [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md)
- **Docs** (2): [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md)
- **Scripts** (2): [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [last_verified: 2026-10-20 · kubernetes v1.32.0](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **Configs** (3): [last_verified: 2026-09-22 · kubernetes n/a](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [last_verified: 2026-10-20 · kubernetes v1.32.0](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [last_verified: 2026-10-14 · kubernetes n/a](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **Templates** (5): [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [last_verified: 2026-10-28 · kubernetes n/a](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml)  _…and 2 more under `kubernetes/` — browse the folder._
- **Manifests** (4): [last_verified: 2026-09-22 · kubernetes n/a](../kubernetes/manifests/small-deployment-from-scratch.yaml), [last_verified: 2026-10-29 · kubernetes n/a](../kubernetes/manifests/kustomize-overlays.yaml), [last_verified: 2026-09-10 · kubectl n/a](../kubernetes/manifests/2026-09-10-first-pod.yaml)  _…and 1 more under `kubernetes/` — browse the folder._

## Kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **Notes** (2): [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md)
- **Docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **Scripts** (2): [last_verified: 2026-10-23 · kustomize n/a](../kustomize/scripts/bases-vs-remote-resources.sh), [last_verified: 2026-10-20 · kustomize n/a](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **Configs** (10): [last_verified: 2026-10-23 · kustomize n/a](../kustomize/configs/small-overlay.yaml), [last_verified: 2026-11-16 · kustomize n/a](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [last_verified: 2026-11-16 · kustomize n/a](../kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml)  _…and 7 more under `kustomize/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-21 · kustomize n/a](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Linux · 7 files

- **Notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **Docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **Scripts** (2): [last_verified: 2026-10-03 · linux n/a](../linux/scripts/health-check-and-rollback.sh), [last_verified: 2026-10-31 · linux n/a](../linux/scripts/find-large-logs.sh)
- **Configs** (1): [last_verified: 2026-08-06 · lin n/a](../linux/configs/2026-08-06-cron-job-configuration.ini)

## Nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **Notes** (2): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md)
- **Scripts** (1): [last_verified: 2026-10-15 · nuclei n/a](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **Configs** (1): [last_verified: 2026-10-15 · nuclei n/a](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## OPA / Gatekeeper · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **Notes** (4): [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md)  _…and 1 more under `opa/` — browse the folder._
- **Docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md)  _…and 1 more under `opa/` — browse the folder._
- **Scripts** (2): [testing OPA policies locally before deploying to Gatekeeper](../opa/scripts/how-i-test-policies-locally.sh), [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/scripts/export-audit-results.sh)
- **Configs** (2): [trying to write a Gatekeeper ConstraintTemplate + Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [last_verified: 2026-10-06 · opa n/a](../opa/configs/opa-policy-configuration-template.yaml)
- **Snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [My first OPA policy evaluation with sample data](../opa/snippets/my-first-opa-policy-eval.sh), [Enforce Image Registry Constraints](../opa/snippets/enforce-image-registry-constraints.rego)  _…and 5 more under `opa/` — browse the folder._
- **Templates** (8): [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [last_verified: 2026-08-27 · OPA Gatekeeper](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego)  _…and 5 more under `opa/` — browse the folder._
- **Manifests** (5): [last_verified: 2026-09-02 · gatekeeper n/a](../opa/manifests/gatekeeper-production-deployment.yaml), [last_verified: 2026-11-17 · OPA/Gatekeeper n/a](../opa/manifests/gatekeeper-pod-security.yaml), [last_verified: 2026-08-19 · OPA/Gatekeeper n/a](../opa/manifests/constraints.yaml)  _…and 2 more under `opa/` — browse the folder._
- **Notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## OpenTofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **Notes** (3): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md)
- **Docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **Scripts** (1): [last_verified: 2026-10-28 · opentofu n/a](../opentofu/scripts/module-registry-publisher.sh)
- **Configs** (3): [last_verified: 2026-09-21 · OpenTofu 1.8.0](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [last_verified: 2026-09-10 · OpenTofu n/a](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [last_verified: 2026-07-20 · opentofu n/a](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## OWASP ZAP · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **Notes** (5): [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md)  _…and 2 more under `zap/` — browse the folder._
- **Docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration reference for application security testing](../zap/docs/zap-integration-reference.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md)  _…and 2 more under `zap/` — browse the folder._
- **Scripts** (3): [Purpose: Run a ZAP DAST scan, convert results to SARIF, and upload to](../zap/scripts/zap-dast-sarif-code-scanning.sh), [last_verified: 2026-09-26 · zap n/a](../zap/scripts/zap-baseline-scan.sh), [Purpose: Run a ZAP DAST workflow from spider discovery through active scanning and reporting.](../zap/scripts/dast-workflow-from-scratch.sh)
- **Configs** (3): [last_verified: 2026-10-19 · zap n/a](../zap/configs/zap-dast-github-actions-workflow.yaml), [ZAP authenticated scan context — form-based auth](../zap/configs/zap-authenticated-scan-context.yaml), [ZAP Automation Framework plan — CI-integrated DAST scanning](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **Snippets** (4): [My first ZAP spider scan via API](../zap/snippets/my-first-zap-spider-scan.sh), [My first ZAP CLI baseline scan](../zap/snippets/my-first-zap-baseline-scan.sh), [Authenticated ZAP scan with a context configuration](../zap/snippets/authenticated-scan-with-context.sh)  _…and 1 more under `zap/` — browse the folder._
- **Templates** (7): [last_verified: 2026-07-05 · zap stable](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Purpose: Run a ZAP DAST scan using the Automation Framework via Docker.](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [Quick scan: spider + passive scan only](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml)  _…and 4 more under `zap/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-30 · zap n/a](../zap/manifests/zap-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Purpose: Custom ZAP Docker image with pre-configured Automation Framework plans](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **Notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

## Prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **Notes** (4): [Prometheus quickstart — what tripped me up](../prometheus/notes/2026-10-25-followed-quickstart.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md)  _…and 1 more under `prometheus/` — browse the folder._
- **Scripts** (1): [last_verified: 2026-10-25 · prometheus 2.54.0](../prometheus/scripts/2026-10-25-query-api-python.py)
- **Snippets** (1): [last_verified: 2026-10-25 · prometheus 2.54.0](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## Semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **Notes** (2): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md)
- **Docs** (8): [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md), [Semgrep Rule Writing Reference: From Pattern to Metavariable](../semgrep/docs/semgrep-rule-writing-reference.md), [Semgrep Rule Performance Optimization — Combining Patterns for Efficient Scanning](../semgrep/docs/semgrep-rule-performance-optimization.md)  _…and 5 more under `semgrep/` — browse the folder._
- **Scripts** (3): [Scan a Python codebase with Semgrep and filter by severity](../semgrep/scripts/scan-python-codebase.sh), [This file has a mix of safe and unsafe assignments.](../semgrep/scripts/detect-hardcoded-secrets.py), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **Configs** (1): [Multi-rule Semgrep pack — combinators and test annotations](../semgrep/configs/multi-rule-pack.yaml)
- **Snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Trying to catch containers with privileged:true anywhere in a YAML manifest](../semgrep/snippets/catch-privileged-containers.yaml)
- **Manifests** (3): [Semgrep GitLab CI — SAST scanning pipeline](../semgrep/manifests/semgrep-gitlab-ci.yaml), [last_verified: 2026-10-09 · semgrep n/a](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **Dockerfiles** (2): [Purpose: Custom Semgrep scanning image with pre-loaded community rules and a CI entrypoint script.](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [CI entrypoint for the custom Semgrep scanning image.](../semgrep/dockerfiles/ci-entrypoint.sh)
- **Notebooks** (3): [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## Snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **Notes** (5): [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Run my first vulnerability scan with Snyk](../snyk/notes/2026-06-14-first-vulnerability-scan.md)  _…and 2 more under `snyk/` — browse the folder._
- **Docs** (4): [Snyk vulnerability prioritization — reachability, Fix PRs, and license compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md)  _…and 1 more under `snyk/` — browse the folder._
- **Scripts** (2): [Snyk vulnerability scanning pipeline — test, monitor, fail on high CVEs](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [last_verified: 2026-10-20 - snyk n/a](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **Configs** (3): [last_verified: 2026-10-08 · snyk n/a](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk (https://snyk.io) policy file, patches or ignores known vulnerabilities](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **Snippets** (1): [test a project and show summary](../snyk/snippets/my-first-snyk-commands.sh)
- **Templates** (10): [last_verified: 2026-09-02 · snyk (template scaffold)](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [last_verified: 2026-09-02 · snyk (template scaffold)](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [last_verified: 2026-09-02 · snyk (template scaffold)](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-node.sh)  _…and 7 more under `snyk/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-09-03 · snyk (GitHub Actions workflow)](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **Dockerfiles** (1): [last_verified: 2026-07-22 · Snyk n/a](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **Notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## SonarQube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **Notes** (2): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md)
- **Scripts** (1): [last_verified: 2026-09-21 · sonarqube n/a](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **Configs** (2): [last_verified: 2026-10-23 · sonarqube n/a](../sonarqube/configs/minimal-project-quality-gate.yaml), [last_verified: 2026-09-21 · sonarqube n/a](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **Snippets** (1): [last_verified: 2026-07-16 · sonar-scanner](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## Syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **Notes** (4): [Syft: install and generate my first SBOM from a container image](../syft/notes/2026-10-27-first-image-sbom.md), [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md)  _…and 1 more under `syft/` — browse the folder._
- **Docs** (8): [Syft integration reference for SBOM generation](../syft/docs/syft-integration-reference.md), [Syft format migration guide](../syft/docs/syft-format-migration-guide.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md)  _…and 5 more under `syft/` — browse the folder._
- **Scripts** (5): [last_verified: 2026-09-17 · syft n/a](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi-image SBOM generation pipeline](../syft/scripts/multi-image-sbom-pipeline.sh)  _…and 2 more under `syft/` — browse the folder._
- **Configs** (1): [Syft configuration — cataloger and output preferences](../syft/configs/.syft.yaml)
- **Snippets** (3): [Generate SBOMs in SPDX and CycloneDX formats from a given image](../syft/snippets/tried-sbom-formats.sh), [last_verified: 2026-10-27 · syft n/a](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [last_verified: 2026-10-14 · syft n/a](../syft/snippets/2026-10-14-first-sbom.sh)
- **Templates** (13): [last_verified: 2026-08-13 · trivy n/a](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [last_verified: 2026-08-13 · syft n/a](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [last_verified: 2026-08-13 · syft n/a · trivy n/a](../syft/templates/syft-trivy-k8s-scan-scaffold/scripts/scan-workload-images.sh)  _…and 10 more under `syft/` — browse the folder._
- **Manifests** (4): [last_verified: 2026-10-13 · syft n/a](../syft/manifests/syft-remote-state-backend-deployment.yaml), [last_verified: 2026-09-03 · syft n/a](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [last_verified: 2026-08-01 · syft n/a](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml)  _…and 1 more under `syft/` — browse the folder._
- **Dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **Notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb)  _…and 1 more under `syft/` — browse the folder._

## Terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **Notes** (2): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md)
- **Docs** (2): [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md)
- **Scripts** (4): [last_verified: 2026-08-05 · terraform n/a](../terraform/scripts/state-management-workflow.sh), [last_verified: 2026-07-18 · Terraform n/a](../terraform/scripts/2026-07-18-deploy.sh), [last_verified: 2026-07-18 · Terraform n/a](../terraform/scripts/2026-07-18-cleanup.sh)  _…and 1 more under `terraform/` — browse the folder._
- **Configs** (12): [last_verified: 2026-08-10 · terraform n/a](../terraform/configs/workspace-variable-precedence.hcl), [last_verified: 2026-09-22 · terraform n/a](../terraform/configs/small-module-from-scratch.hcl), [last_verified: 2026-08-11 · Terraform n/a](../terraform/configs/multi-environment-workspaces-variables.hcl)  _…and 9 more under `terraform/` — browse the folder._
- **Snippets** (1): [last_verified: 2026-07-20 · Terraform n/a](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **Templates** (5): [last_verified: 2026-10-29 · terraform n/a](../terraform/templates/module-registry-publish-consume/versions.tf), [last_verified: 2026-10-29 · terraform n/a](../terraform/templates/module-registry-publish-consume/variables.tf), [last_verified: 2026-10-29 · terraform n/a](../terraform/templates/module-registry-publish-consume/outputs.tf)  _…and 2 more under `terraform/` — browse the folder._
- **Manifests** (1): [Terraform Cloud workspace automation configuration](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **Eventbridge-Lambda** (7): [Variables](../terraform/eventbridge-lambda/variables.tf), [Variables](../terraform/eventbridge-lambda/modules/lambda/variables.tf), [Outputs](../terraform/eventbridge-lambda/modules/lambda/outputs.tf)  _…and 4 more under `terraform/` — browse the folder._

## Terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **Notes** (4): [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md)  _…and 1 more under `terrascan/` — browse the folder._
- **Docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md)
- **Scripts** (2): [Minimal Terrascan CI script: scan Terraform and fail on high severity violations](../terrascan/scripts/tried-terrascan-ci-scan.sh), [last_verified: 2026-08-07 · terrascan n/a](../terrascan/scripts/policy-as-code-workflow.sh)
- **Configs** (2): [Trying to write a custom Terrascan rule for S3 bucket policies](../terrascan/configs/tried-custom-s3-rule.yaml), [last_verified: 2026-09-27 · terrascan n/a](../terrascan/configs/terrascan-config-template.yaml)
- **Snippets** (2): [tiny Terraform that should flag a few Terrascan rules](../terrascan/snippets/tiny-tf-with-findings.tf), [Deliberately insecure Terraform — testing Terrascan rules](../terrascan/snippets/insecure-terraform.tf)
- **Templates** (6): [last_verified: 2026-08-09 · terrascan n/a](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [last_verified: 2026-08-09 · terrascan n/a](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [last_verified: 2026-08-09 · terrascan n/a](../terrascan/templates/scanning-pipeline-scaffold/policies/block-public-s3-buckets.rego)  _…and 3 more under `terrascan/` — browse the folder._
- **Manifests** (1): [last_verified: 2026-08-07 · terrascan n/a](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **Notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## Tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **Notes** (2): [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md)
- **Docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **Scripts** (3): [last_verified: 2026-09-22 · tetragon 1.3.0](../tetragon/scripts/build-tetragon-policy.sh), [# last_verified: 2026-09-26 · tetragon n/a](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [last_verified: 2026-08-05 · tetragon n/a](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **Configs** (4): [last_verified: 2026-09-26 · tetragon n/a](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [last_verified: 2026-09-26 · tetragon n/a](../tetragon/configs/policy-approaches-comparison.yaml), [My first TracingPolicy — observes exec and file access events](../tetragon/configs/first-tracing-policy-exec-file.yaml)  _…and 1 more under `tetragon/` — browse the folder._

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **Notes** (2): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md)
- **Scripts** (1): [last_verified: 2026-10-19 · tfsec n/a](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **Configs** (1): [last_verified: 2026-10-19 · tfsec n/a](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **Snippets** (1): [last_verified: 2026-10-28 · tfsec n/a](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **Notes** (7): [Trivy scanning performance optimization — cache strategies and parallel execution](../trivy/notes/scanning-performance-optimization.md), [Trivy first image scan — what tripped me up](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md)  _…and 4 more under `trivy/` — browse the folder._
- **Docs** (6): [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy database migration guide](../trivy/docs/trivy-database-migration-guide.md), [Trivy SBOM Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md)  _…and 3 more under `trivy/` — browse the folder._
- **Scripts** (6): [Multi-target Trivy scanner: images, filesystems, and Git repos](../trivy/scripts/multi-target-scanner.sh), [Automated image vulnerability scanning pipeline with Trivy](../trivy/scripts/image-vuln-pipeline.sh), [last_verified: 2026-08-15 · trivy](../trivy/scripts/ignore-rules-pipeline.sh)  _…and 3 more under `trivy/` — browse the folder._
- **Configs** (4): [Trivy configuration for targeted scanning](../trivy/configs/trivy-scan-config.yaml), [last_verified: 2026-11-04 · trivy v0.76.1](../trivy/configs/trivy-ci-gate.yml), [last_verified: 2026-10-19 · trivy n/a](../trivy/configs/2026-10-19-minimal-trivy-config.yaml)  _…and 1 more under `trivy/` — browse the folder._
- **Snippets** (1): [Scan a Docker image with Trivy and print the vulnerability report](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): [Trivy monorepo scanner configuration](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Multi-target Trivy scanner for monorepos.](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh), [Trivy Monorepo Scanner](../trivy/templates/trivy-monorepo-scanner/README.md)  _…and 7 more under `trivy/` — browse the folder._
- **Manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator — Kubernetes-native vulnerability scanning](../trivy/manifests/trivy-operator-deployment.yaml)
- **Dockerfiles** (1): [Purpose: Trivy scanning environment with custom policies.](../trivy/dockerfiles/custom-policies.Dockerfile)
- **Notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## TruffleHog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (3): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md)
- **Docs** (4): [Trufflehog secrets database migration guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Scripts** (3): [Minimal pre-commit hook: scans staged files for secrets with TruffleHog](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi-repo TruffleHog secret scanning pipeline with JSON output aggregation](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **Configs** (2): [Trying out custom regex rules and entropy tuning for TruffleHog](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom TruffleHog detector rules for proprietary credential patterns](../trufflehog/configs/custom-detector-rules.yaml)
- **Snippets** (3): [Scan a GitHub repository for leaked secrets using TruffleHog](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Create a test file with fake secrets and scan it with TruffleHog](../trufflehog/snippets/fake-secrets-test.sh), [last_verified: 2026-10-14 · trufflehog n/a](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **Templates** (28): [TruffleHog Shared Scan Configuration](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [scan.sh — Local TruffleHog scan entry point](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [scan-ci.sh — CI-mode TruffleHog scan with artifact generation](../trufflehog/templates/trufflehog-ci-integration/scripts/scan-ci.sh)  _…and 25 more under `trufflehog/` — browse the folder._
- **Manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [last_verified: 2026-10-11 · trufflehog n/a](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **Dockerfiles** (2): [Installs TruffleHog and wraps it for use as a pre-commit scanning container.](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [last_verified: 2026-10-20 · trufflehog n/a](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **Notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)
