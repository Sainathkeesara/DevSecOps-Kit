# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## Ansible · 34 files

- **Notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **Docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **Scripts** (5): [Reusable Inventory Generator From Terraform Outputs For Ansible](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [Bootstrap](../ansible/scripts/bootstrap.sh), [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh)  _…and 2 more under `ansible/` — browse the folder._
- **Configs** (3): [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml), [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [2026 09 15 Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **Snippets** (1): [2026 08 25 Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **Templates** (21): [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf), [Kustomization](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml)  _…and 18 more under `ansible/` — browse the folder._

## Argo CD · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **Notes** (5): [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md), [argocd/ root folder — README Layout recheck](../argocd/notes/2026-08-01-verify-readme-layout.md), [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md)  _…and 2 more under `argocd/` — browse the folder._
- **Docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **Scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **Configs** (2): [2026 09 20 Values Dev](../argocd/configs/2026-09-20-values-dev.yaml), [2026 08 17 Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **Templates** (11): [Staging](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [Production](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [Development](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml)  _…and 8 more under `argocd/` — browse the folder._
- **Manifests** (5): [Helm Guestbook Application](../argocd/manifests/helm-guestbook-application.yaml), [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026 10 28 Install](../argocd/manifests/2026-10-28-install.yaml)  _…and 2 more under `argocd/` — browse the folder._

## Checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **Notes** (3): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md)
- **Docs** (6): [Checkov pre-commit hook with version pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Checkov multi-cloud IaC policy management: AWS, Azure, and GCP drift detection patterns](../checkov/docs/multi-cloud-policy-management.md), [Checkov major-version upgrade checklist](../checkov/docs/checkov-v3-upgrade-checklist.md)  _…and 3 more under `checkov/` — browse the folder._
- **Scripts** (4): [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh), [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Configs** (4): [Main](../checkov/configs/public-bucket/main.tf), [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml)  _…and 1 more under `checkov/` — browse the folder._
- **Snippets** (4): [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Templates** (16): [Example Caller Workflow](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [Restrict Ec2 Public Ip](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [No Public S3 Buckets](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml)  _…and 13 more under `checkov/` — browse the folder._
- **Manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **Notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb)  _…and 1 more under `checkov/` — browse the folder._
- **Policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## CodeQL · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **Notes** (4): [CodeQL CLI: install and first query on a sample repo](../codeql/notes/2026-10-27-install-codeql-first-query.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md)  _…and 1 more under `codeql/` — browse the folder._
- **Docs** (4): [How I wired CodeQL custom queries into a GitHub Actions CI pipeline](../codeql/docs/wired-custom-queries-into-ci.md), [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md)  _…and 1 more under `codeql/` — browse the folder._
- **Scripts** (2): [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **Configs** (2): [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **Snippets** (6): [My First Codeql Commands](../codeql/snippets/my-first-codeql-commands.sh), [Hardcoded Secret From Scratch](../codeql/snippets/hardcoded-secret-from-scratch.ql), [Hardcoded Creds Local Flow](../codeql/snippets/hardcoded-creds-local-flow.ql)  _…and 3 more under `codeql/` — browse the folder._
- **Templates** (7): [Custom Suite](../codeql/templates/custom-query-pack-ci-harness/suites/custom-suite.qls), [Test Pack](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [Hardcoded Credential Check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql)  _…and 4 more under `codeql/` — browse the folder._
- **Manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **Notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## Cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **Notes** (4): [Cosign — install and my first signing command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md)  _…and 1 more under `cosign/` — browse the folder._
- **Docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md)  _…and 1 more under `cosign/` — browse the folder._
- **Scripts** (3): [Verify Signed Image](../cosign/scripts/verify-signed-image.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **Configs** (2): [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml), [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **Snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **Manifests** (2): [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml), [2026 07 10 Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **Dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **Notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## DefectDojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **Notes** (3): [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md)
- **Docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **Scripts** (3): [Product Scan Import](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [2026 09 20 Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **Configs** (2): [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml), [2026 09 21 Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **Snippets** (2): [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [2026 10 19 Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **Templates** (6): [Setup Product Engagement](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [Import Scan](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py), [Docker Compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml)  _…and 3 more under `defectdojo/` — browse the folder._

## Dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **Notes** (6): [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Setting up Dependabot with a private package registry — what tripped me up](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md)  _…and 3 more under `dependabot/` — browse the folder._
- **Docs** (4): [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md)  _…and 1 more under `dependabot/` — browse the folder._
- **Scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [2026 08 04 Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **Configs** (5): [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml), [Monorepo Ecosystem Schedules Reviewers](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [Dependabot Configuration Template](../dependabot/configs/dependabot-configuration-template.yaml)  _…and 2 more under `dependabot/` — browse the folder._
- **Notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## Docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **Notes** (1): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md)
- **Docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **Scripts** (3): [Reusable Build](../docker/scripts/reusable-build.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [2026 07 18 Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **Configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **Templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [Dockerfile](../docker/templates/multi-service-setup/web/Dockerfile), [Compose](../docker/templates/multi-service-setup/compose.yaml)  _…and 4 more under `docker/` — browse the folder._
- **Manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **Dockerfiles** (3): [Small App](../docker/dockerfiles/small-app.Dockerfile), [2026 07 12 First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [2026 07 10 First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## Falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **Notes** (5): [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [Installing Falco and waiting for my first event](../falco/notes/2026-10-15-install-falco-first-event.md), [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md)  _…and 2 more under `falco/` — browse the folder._
- **Docs** (4): [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md)  _…and 1 more under `falco/` — browse the folder._
- **Scripts** (3): [Tried Falco K8S Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Tried Falco K8S Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh)
- **Configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [2026 10 03 Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **Templates** (4): [Test Rules](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [Custom Rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [Override Example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Manifests** (1): [Falco K8S Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **Notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## Git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **Notes** (2): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md)
- **Docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **Scripts** (4): [Git Automation](../git/scripts/git-automation.sh), [2026 08 24 First Repo Stage Log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [2026 07 12 Bump Version](../git/scripts/2026-07-12-bump-version.sh)  _…and 1 more under `git/` — browse the folder._
- **Configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **Snippets** (1): [2026 07 04 Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## GitGuardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **Notes** (5): [GitGuardian quickstart — what tripped me up](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [Poking around the gitguardian interface](../gitguardian/notes/2026-10-14-explore-interface.md), [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md)  _…and 2 more under `gitguardian/` — browse the folder._
- **Docs** (4): [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md)  _…and 1 more under `gitguardian/` — browse the folder._
- **Scripts** (4): [Pre Commit Hook Ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [Gitguardian Api Integration](../gitguardian/scripts/gitguardian-api-integration.py), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh)  _…and 1 more under `gitguardian/` — browse the folder._
- **Configs** (3): [Policy Configuration](../gitguardian/configs/policy-configuration.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [.Ggshield](../gitguardian/configs/.ggshield.yaml)
- **Snippets** (2): [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **Templates** (8): [Scan Multi Repo](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [Aggregate Report](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/aggregate-report.sh), [Repos](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt)  _…and 5 more under `gitguardian/` — browse the folder._
- **Notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## GitHub Actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **Notes** (6): [GitHub Actions — followed the quickstart, what tripped me up](../github-actions/notes/2026-10-20-followed-quickstart.md), [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md)  _…and 3 more under `github-actions/` — browse the folder._
- **Docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **Scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **Configs** (8): [Sample App Ci](../github-actions/configs/sample-app-ci.yml), [Reusable Deployment Workflow](../github-actions/configs/reusable-deployment-workflow.yaml), [2026 10 20 Minimal Ci](../github-actions/configs/2026-10-20-minimal-ci.yaml)  _…and 5 more under `github-actions/` — browse the folder._
- **Snippets** (3): [2026 10 14 Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [2026 08 26 First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026 08 26 Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **Manifests** (2): [2026 08 04 What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026 08 04 Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## Gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **Notes** (2): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md)
- **Docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **Scripts** (3): [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [2026 10 13 Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [2026 09 26 Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **Configs** (2): [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml), [2026 10 07 Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## Grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **Notes** (3): [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md)
- **Docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **Scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **Configs** (3): [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [2026 10 14 Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [2026 09 19 First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **Snippets** (1): [2026 10 14 First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **Manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **Notes** (4): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md)  _…and 1 more under `grype/` — browse the folder._
- **Docs** (3): [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md)
- **Scripts** (9): [Vuln Diff Two Images](../grype/scripts/vuln-diff-two-images.sh), [Minimal Grype Scan](../grype/scripts/minimal-grype-scan.sh), [Grype Vuln Pipeline](../grype/scripts/grype-vuln-pipeline.sh)  _…and 6 more under `grype/` — browse the folder._
- **Configs** (2): [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **Snippets** (3): [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [2026 10 27 Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **Manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **Dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **Notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## Helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **Notes** (3): [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)
- **Docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **Scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **Configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **Manifests** (2): [2026 09 21 Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [2026 07 15 First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **Charts** (4): [Values](../helm/charts/sample-app/values.yaml), [Values Prod](../helm/charts/sample-app/values-prod.yaml), [Values Dev](../helm/charts/sample-app/values-dev.yaml)  _…and 1 more under `helm/` — browse the folder._

## Kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (3): [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md)
- **Docs** (2): [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md)
- **Scripts** (2): [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [2026 10 20 Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **Configs** (3): [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [2026 10 20 Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [2026 10 14 Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **Templates** (5): [Ingress Class](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [Storage Class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [Calico Installation](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml)  _…and 2 more under `kubernetes/` — browse the folder._
- **Manifests** (4): [Small Deployment From Scratch](../kubernetes/manifests/small-deployment-from-scratch.yaml), [Kustomize Overlays](../kubernetes/manifests/kustomize-overlays.yaml), [2026 09 10 First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml)  _…and 1 more under `kubernetes/` — browse the folder._

## Kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **Notes** (2): [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md)
- **Docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **Scripts** (2): [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh), [2026 10 20 Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **Configs** (10): [Small Overlay](../kustomize/configs/small-overlay.yaml), [Patch Deployment](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [Kustomization](../kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml)  _…and 7 more under `kustomize/` — browse the folder._
- **Manifests** (1): [2026 09 21 Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Linux · 7 files

- **Notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **Docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **Scripts** (2): [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **Configs** (1): [2026 08 06 Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## Nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **Notes** (2): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md)
- **Scripts** (1): [2026 10 15 First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **Configs** (1): [2026 10 15 Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## OPA / Gatekeeper · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **Notes** (4): [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md)  _…and 1 more under `opa/` — browse the folder._
- **Docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md)  _…and 1 more under `opa/` — browse the folder._
- **Scripts** (2): [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh), [Export Audit Results](../opa/scripts/export-audit-results.sh)
- **Configs** (2): [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml)
- **Snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [My First Opa Policy Eval](../opa/snippets/my-first-opa-policy-eval.sh), [Enforce Image Registry Constraints](../opa/snippets/enforce-image-registry-constraints.rego)  _…and 5 more under `opa/` — browse the folder._
- **Templates** (8): [Test Policies](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [Require Read Only Root Filesystem](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [Enforce Image Registry](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego)  _…and 5 more under `opa/` — browse the folder._
- **Manifests** (5): [Gatekeeper Production Deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper Pod Security](../opa/manifests/gatekeeper-pod-security.yaml), [Constraints](../opa/manifests/constraints.yaml)  _…and 2 more under `opa/` — browse the folder._
- **Notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## OpenTofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **Notes** (3): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md)
- **Docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **Scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **Configs** (3): [2026 09 21 Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [2026 09 10 Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026 07 20 First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## Prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **Notes** (4): [Prometheus quickstart — what tripped me up](../prometheus/notes/2026-10-25-followed-quickstart.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md)  _…and 1 more under `prometheus/` — browse the folder._
- **Scripts** (1): [2026 10 25 Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **Snippets** (1): [2026 10 25 Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## Semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **Notes** (2): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md)
- **Docs** (8): [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md), [Semgrep Rule Writing Reference: From Pattern to Metavariable](../semgrep/docs/semgrep-rule-writing-reference.md), [Semgrep Rule Performance Optimization — Combining Patterns for Efficient Scanning](../semgrep/docs/semgrep-rule-performance-optimization.md)  _…and 5 more under `semgrep/` — browse the folder._
- **Scripts** (3): [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh), [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **Configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **Snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **Manifests** (3): [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml), [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **Dockerfiles** (2): [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **Notebooks** (3): [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## Snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **Notes** (5): [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Run my first vulnerability scan with Snyk](../snyk/notes/2026-06-14-first-vulnerability-scan.md)  _…and 2 more under `snyk/` — browse the folder._
- **Docs** (4): [Snyk vulnerability prioritization — reachability, Fix PRs, and license compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md)  _…and 1 more under `snyk/` — browse the folder._
- **Scripts** (2): [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [2026 10 20 First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **Configs** (3): [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **Snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **Templates** (10): [Scan Ruby](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [Scan Python](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [Scan Node](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-node.sh)  _…and 7 more under `snyk/` — browse the folder._
- **Manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **Dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **Notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## SonarQube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **Notes** (2): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md)
- **Scripts** (1): [2026 09 21 Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **Configs** (2): [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026 09 21 Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **Snippets** (1): [2026 07 16 First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## Syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **Notes** (4): [Syft: install and generate my first SBOM from a container image](../syft/notes/2026-10-27-first-image-sbom.md), [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md)  _…and 1 more under `syft/` — browse the folder._
- **Docs** (8): [Syft integration reference for SBOM generation](../syft/docs/syft-integration-reference.md), [Syft format migration guide](../syft/docs/syft-format-migration-guide.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md)  _…and 5 more under `syft/` — browse the folder._
- **Scripts** (5): [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh)  _…and 2 more under `syft/` — browse the folder._
- **Configs** (1): [.Syft](../syft/configs/.syft.yaml)
- **Snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [2026 10 27 Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [2026 10 14 First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **Templates** (13): [Trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [Syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [Scan Workload Images](../syft/templates/syft-trivy-k8s-scan-scaffold/scripts/scan-workload-images.sh)  _…and 10 more under `syft/` — browse the folder._
- **Manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml)  _…and 1 more under `syft/` — browse the folder._
- **Dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **Notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb)  _…and 1 more under `syft/` — browse the folder._

## Terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **Notes** (2): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md)
- **Docs** (2): [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md)
- **Scripts** (4): [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [2026 07 18 Deploy](../terraform/scripts/2026-07-18-deploy.sh), [2026 07 18 Cleanup](../terraform/scripts/2026-07-18-cleanup.sh)  _…and 1 more under `terraform/` — browse the folder._
- **Configs** (12): [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Small Module From Scratch](../terraform/configs/small-module-from-scratch.hcl), [Multi Environment Workspaces Variables](../terraform/configs/multi-environment-workspaces-variables.hcl)  _…and 9 more under `terraform/` — browse the folder._
- **Snippets** (1): [2026 07 20 Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **Templates** (5): [Versions](../terraform/templates/module-registry-publish-consume/versions.tf), [Variables](../terraform/templates/module-registry-publish-consume/variables.tf), [Outputs](../terraform/templates/module-registry-publish-consume/outputs.tf)  _…and 2 more under `terraform/` — browse the folder._
- **Manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **eventbridge-lambda** (7): [EventBridge + Lambda main](../terraform/eventbridge-lambda/main.tf), [Variables](../terraform/eventbridge-lambda/variables.tf), [Dev tfvars](../terraform/eventbridge-lambda/environments/dev.tfvars)  _…and 4 more under `terraform/eventbridge-lambda/` — browse the folder._

## Terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **Notes** (4): [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md)  _…and 1 more under `terrascan/` — browse the folder._
- **Docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md)
- **Scripts** (2): [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **Configs** (2): [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml)
- **Snippets** (2): [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf), [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf)
- **Templates** (6): [Run Scan](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [Require Encryption](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [Block Public S3 Buckets](../terrascan/templates/scanning-pipeline-scaffold/policies/block-public-s3-buckets.rego)  _…and 3 more under `terrascan/` — browse the folder._
- **Manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **Notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## Tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **Notes** (2): [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md)
- **Docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **Scripts** (3): [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh), [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [2026 08 05 Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **Configs** (4): [Tetragon Policy Config For K8S Runtime Monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Policy Approaches Comparison](../tetragon/configs/policy-approaches-comparison.yaml), [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml)  _…and 1 more under `tetragon/` — browse the folder._

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **Notes** (2): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md)
- **Scripts** (1): [2026 10 19 Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **Configs** (1): [2026 10 19 Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **Snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **Notes** (7): [Trivy scanning performance optimization — cache strategies and parallel execution](../trivy/notes/scanning-performance-optimization.md), [Trivy first image scan — what tripped me up](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md)  _…and 4 more under `trivy/` — browse the folder._
- **Docs** (6): [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy database migration guide](../trivy/docs/trivy-database-migration-guide.md), [Trivy SBOM Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md)  _…and 3 more under `trivy/` — browse the folder._
- **Scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh), [Ignore Rules Pipeline](../trivy/scripts/ignore-rules-pipeline.sh)  _…and 3 more under `trivy/` — browse the folder._
- **Configs** (4): [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml), [2026 10 19 Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml)  _…and 1 more under `trivy/` — browse the folder._
- **Snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): [Trivy](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Scan All](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh), [Trivy Monorepo Scanner](../trivy/templates/trivy-monorepo-scanner/README.md)  _…and 7 more under `trivy/` — browse the folder._
- **Manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **Dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **Notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## TruffleHog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (3): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md)
- **Docs** (4): [Trufflehog secrets database migration guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Scripts** (3): [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **Configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **Snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [2026 10 14 First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **Templates** (28): [Trufflehog Config](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [Scan](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [Scan Ci](../trufflehog/templates/trufflehog-ci-integration/scripts/scan-ci.sh)  _…and 25 more under `trufflehog/` — browse the folder._
- **Manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **Dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **Notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## HashiCorp Vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **Notes** (3): [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md)
- **Docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **Scripts** (4): [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh), [Vault Kv Crud](../vault/scripts/vault-kv-crud.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh)  _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl), [2026 09 04 Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [2026 06 26 Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **Snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [2026 08 30 First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **Manifests** (2): [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml)
- **Dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **Notebooks** (2): [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## OWASP ZAP · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **Notes** (5): [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md)  _…and 2 more under `zap/` — browse the folder._
- **Docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration reference for application security testing](../zap/docs/zap-integration-reference.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md)  _…and 2 more under `zap/` — browse the folder._
- **Scripts** (3): [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh)
- **Configs** (3): [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml), [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **Snippets** (4): [My First Zap Spider Scan](../zap/snippets/my-first-zap-spider-scan.sh), [My First Zap Baseline Scan](../zap/snippets/my-first-zap-baseline-scan.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh)  _…and 1 more under `zap/` — browse the folder._
- **Templates** (7): [Zap Automation Plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Run Zap Dast](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [Quick Scan](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml)  _…and 4 more under `zap/` — browse the folder._
- **Manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **Notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
