# Topics

> A map of what is here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## ansible · 34 files

- **notes** (3): [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md)
- **docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [Bootstrap Node](../ansible/scripts/2026-08-04-bootstrap-node.sh), [First Ad Hoc Command](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh) — _…and 3 more under `ansible/`_
- **configs** (3): [Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml), [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml)
- **snippets** (1): [Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [Gitignore](../ansible/templates/ansible-roles-staging-production/.gitignore), [Ansible Roles Scaffold — Staging & Production Inventories](../ansible/templates/ansible-roles-staging-production/README.md) — _…and 19 more under `ansible/`_

## argocd · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **notes** (6): [Install ArgoCD on a local cluster and deploy my first app](../argocd/notes/2026-07-06-install-argocd-first-app.md), [argocd/ root folder — README Layout entry](../argocd/notes/2026-07-25-readme-layout.md) — _…and 3 more under `argocd/`_
- **docs** (3): [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md)
- **scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml), [Values Dev](../argocd/configs/2026-09-20-values-dev.yaml)
- **templates** (11): [ArgoCD App of Apps — Multi-Environment GitOps Scaffold](../argocd/templates/app-of-apps-multienv/README.md), [App](../argocd/templates/app-of-apps-multienv/apps/environments/development/app.yaml) — _…and 9 more under `argocd/`_
- **manifests** (5): [Sample App Application](../argocd/manifests/2026-07-06-sample-app-application.yaml), [Gitops Sync Sample Web App](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml) — _…and 3 more under `argocd/`_

## assets · 14 files

- **notes** (5): [Assets — Exploring the assets directory](../assets/notes/2026-09-19-explore-assets-directory.md), [Image optimization quickstart — what tripped me up](../assets/notes/2026-09-29-image-optimization-tripped-me-up.md) — _…and 3 more under `assets/`_
- **docs** (1): [How I wired assets into CI/CD pipeline](../assets/docs/how-i-wired-assets-into-ci-cd-pipeline.md)
- **scripts** (2): [Audit Asset References](../assets/scripts/2026-10-01-audit-asset-references.sh), [Asset Inventory Collector](../assets/scripts/asset-inventory-collector.py)
- **configs** (2): [Asset Index](../assets/configs/2026-09-29-asset-index.yaml), [Asset Tracking Config](../assets/configs/asset-tracking-config.yaml)

## checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **notes** (4): [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md)
- **docs** (6): [Checkov AI infrastructure checks reference](../checkov/docs/checkov-ai-infrastructure-checks.md), [Checkov integration patterns: Terraform plan scanning and custom policies](../checkov/docs/checkov-integration-patterns.md) — _…and 4 more under `checkov/`_
- **scripts** (4): [Checkov Health Check And Rollback](../checkov/scripts/checkov-health-check-and-rollback.sh), [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh) — _…and 2 more under `checkov/`_
- **configs** (4): [Checkov Ci Config](../checkov/configs/checkov-ci-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml) — _…and 2 more under `checkov/`_
- **snippets** (4): [Scan A Terraform File](../checkov/snippets/scan-a-terraform-file.py), [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh) — _…and 2 more under `checkov/`_
- **templates** (16): [Makefile](../checkov/templates/multi-iac-scan-project/Makefile), [Checkov Multi-IaC Scan Project](../checkov/templates/multi-iac-scan-project/README.md) — _…and 14 more under `checkov/`_
- **manifests** (3): [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml)
- **notebooks** (4): [Compare Builtin Vs Custom K8S](../checkov/notebooks/compare-builtin-vs-custom-k8s.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb) — _…and 2 more under `checkov/`_
- **policies** (2): [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml), [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml)

## codeql · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **notes** (5): [Following the CodeQL quickstart: custom query and upload trip-ups](../codeql/notes/2026-06-05-install-codeql-first-analysis.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md) — _…and 2 more under `codeql/`_
- **docs** (4): [CodeQL database migration guide](../codeql/docs/codeql-database-migration-guide.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md) — _…and 2 more under `codeql/`_
- **scripts** (2): [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py), [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh)
- **configs** (2): [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml), [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml)
- **snippets** (6): [First Codeql Query](../codeql/snippets/2026-09-24-first-codeql-query.py), [Hardcoded Secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql) — _…and 4 more under `codeql/`_
- **templates** (7): [CodeQL custom query pack scaffold with CI integration harness](../codeql/templates/custom-query-pack-ci-harness/README.md), [Known Bad](../codeql/templates/custom-query-pack-ci-harness/fixtures/basic/known-bad.py) — _…and 5 more under `codeql/`_
- **manifests** (3): [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml)
- **dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb), [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb)

## cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **notes** (5): [Installing Cosign and signing my first image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md) — _…and 2 more under `cosign/`_
- **docs** (4): [Integrating cosign with container signing pipelines](../cosign/docs/container-signing-pipeline.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md) — _…and 2 more under `cosign/`_
- **scripts** (3): [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Verify Signed Image](../cosign/scripts/verify-signed-image.sh)
- **configs** (2): [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml), [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml)
- **snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml), [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml)
- **dockerfiles** (2): [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile), [Entrypoint](../cosign/dockerfiles/entrypoint.sh)
- **notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## defectdojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (4): [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md)
- **docs** (2): [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md), [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md)
- **scripts** (3): [Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [Product Scan Import](../defectdojo/scripts/product-scan-import.py)
- **configs** (2): [Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml), [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml)
- **snippets** (2): [Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py), [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh)
- **templates** (6): [Env](../defectdojo/templates/defectdojo-scan-ingestion-starter/.env.example), [DefectDojo Scan Ingestion Starter](../defectdojo/templates/defectdojo-scan-ingestion-starter/README.md) — _…and 4 more under `defectdojo/`_

## dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (7): [Dependabot on my first repo — getting a version-bump PR](../dependabot/notes/2026-06-15-dependabot-first-repo-bump-pr.md), [Enabling Dependabot on my first repo and triggering a version bump PR](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md) — _…and 4 more under `dependabot/`_
- **docs** (4): [Dependabot security alert migration patterns](../dependabot/docs/dependabot-security-alert-migration-patterns.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md) — _…and 2 more under `dependabot/`_
- **scripts** (2): [Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py), [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py)
- **configs** (5): [Npm Version Strategy](../dependabot/configs/2026-07-10-npm-version-strategy.yaml), [Python Project Version Update](../dependabot/configs/2026-07-18-python-project-version-update.yaml) — _…and 3 more under `dependabot/`_
- **notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **notes** (2): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md)
- **docs** (2): [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md), [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md)
- **scripts** (3): [Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [Reusable Build](../docker/scripts/reusable-build.sh)
- **configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [Env](../docker/templates/multi-service-setup/.env.example), [Docker multi-service setup — project scaffold](../docker/templates/multi-service-setup/README.md) — _…and 5 more under `docker/`_
- **manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile), [First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [Small App](../docker/dockerfiles/small-app.Dockerfile)

## environments · 23 files

- **primer:** [Environments — quick primer](../environments/notes/0000-primer-environments.md)
- **notes** (5): [My first environment comparison](../environments/notes/2026-09-19-first-environment-comparison.md), [Explore the environments directory — what's there](../environments/notes/2026-09-29-explore-environments-directory.md) — _…and 2 more under `environments/`_
- **docs** (1): [Managing dev/staging/prod with the environments tool](../environments/docs/managing-environments.md)
- **scripts** (2): [Validate Deploy Config](../environments/scripts/2026-10-01-validate-deploy-config.sh), [Promote Environment](../environments/scripts/promote-environment.sh)
- **configs** (2): [First Variable Set](../environments/configs/2026-09-19-first-variable-set.yaml), [Minimal Environments Config](../environments/configs/2026-09-30-minimal-environments-config.yaml)
- **manifests** (1): [Kubernetes Namespaces](../environments/manifests/kubernetes-namespaces.yaml)

## falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **notes** (6): [My first Falco install and detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [Understanding Falco's rule file structure — macros, lists, and the append trick](../falco/notes/2026-06-15-falco-rules-macros-lists.md) — _…and 3 more under `falco/`_
- **docs** (4): [Falco rule optimization patterns — reducing noise with priority-based filtering](../falco/docs/rule-optimization-priority-filtering.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md) — _…and 2 more under `falco/`_
- **scripts** (3): [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh), [Tried Falco K8S Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Tried Falco K8S Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh)
- **configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/2026-06-10-first-custom-rule-detect-shell-in-container.yaml), [Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml) — _…and 2 more under `falco/`_
- **snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [Falco custom rules library scaffold](../falco/templates/falco-custom-rules-library/README.md), [Override Example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml) — _…and 2 more under `falco/`_
- **manifests** (1): [Falco K8S Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb), [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb)

## git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **notes** (3): [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md)
- **docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [Local Ci Simulation](../git/scripts/2026-07-10-local-ci-simulation.sh), [Bump Version](../git/scripts/2026-07-12-bump-version.sh) — _…and 2 more under `git/`_
- **configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitguardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (6): [First ggshield scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [Following the ggshield quickstart](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md) — _…and 3 more under `gitguardian/`_
- **docs** (4): [GitGuardian CI/CD secret scanning integration](../gitguardian/docs/cicd-secret-scanning-integration.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 2 more under `gitguardian/`_
- **scripts** (4): [First Ggshield Scan](../gitguardian/scripts/2026-10-20-first-ggshield-scan.sh), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh) — _…and 2 more under `gitguardian/`_
- **configs** (3): [Ggshield](../gitguardian/configs/.ggshield.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [Policy Configuration](../gitguardian/configs/policy-configuration.yaml)
- **snippets** (2): [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh), [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh)
- **templates** (8): [Allowlist](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.ggshield/allowlist.yaml), [Gitignore](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.gitignore) — _…and 6 more under `gitguardian/`_
- **notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## github-actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (7): [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-07-14-explore-github-actions.md), [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-08-04-explore-github-actions.md) — _…and 4 more under `github-actions/`_
- **docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [First Github Actions Workflow](../github-actions/configs/2026-07-14-first-github-actions-workflow.yaml), [First Workflow](../github-actions/configs/2026-08-04-first-workflow.yaml) — _…and 6 more under `github-actions/`_
- **snippets** (3): [Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml), [First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)
- **manifests** (2): [Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml), [What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml)

## gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (3): [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md)
- **docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh), [Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh)
- **configs** (2): [Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml), [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml)

## grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **notes** (4): [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md)
- **docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml), [Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json)
- **snippets** (1): [First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **notes** (5): [Installing Grype and running my first scan](../grype/notes/2026-05-31-install-grype.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md) — _…and 2 more under `grype/`_
- **docs** (3): [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md)
- **scripts** (9): [Ci Ready Grype Scan](../grype/scripts/ci-ready-grype-scan.sh), [Grype End To End Scan Pipeline](../grype/scripts/grype-end-to-end-scan-pipeline.sh) — _…and 7 more under `grype/`_
- **configs** (2): [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml), [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml)
- **snippets** (3): [Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh)
- **manifests** (2): [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml), [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml)
- **dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb), [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb)

## helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **notes** (4): [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md)
- **docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml), [Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml)
- **charts** (4): [Chart](../helm/charts/sample-app/Chart.yaml), [Values Dev](../helm/charts/sample-app/values-dev.yaml) — _…and 2 more under `helm/`_

## kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (4): [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md)
- **docs** (2): [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md), [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md)
- **scripts** (2): [Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh), [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh)
- **configs** (3): [Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml), [Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml)
- **templates** (5): [Cluster bootstrap: CNI, CSI, Ingress, Cert-Manager](../kubernetes/templates/cluster-bootstrap/README.md), [Cert Manager Bootstrap](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml) — _…and 3 more under `kubernetes/`_
- **manifests** (4): [First Pod Service](../kubernetes/manifests/2026-07-15-first-pod-service.yaml), [First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml) — _…and 2 more under `kubernetes/`_

## kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (3): [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md)
- **docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh), [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh)
- **configs** (10): [Minimal Kustomization](../kustomize/configs/2026-07-08-minimal-kustomization.yaml), [Minimal Kustomization With Overlay](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml) — _…and 8 more under `kustomize/`_
- **manifests** (1): [Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## lab · 17 files

- **primer:** [lab — quick primer](../lab/notes/0000-primer-lab.md)
- **notes** (3): [lab — setting up the directory](../lab/notes/2026-09-20-setting-up-the-lab-directory.md), [lab — following the quickstart and what tripped me up](../lab/notes/2026-10-25-lab-quickstart-trips.md)
- **configs** (2): [First Lab Env](../lab/configs/2026-09-19-first-lab-env.yaml), [Multi Node Demo](../lab/configs/2026-10-25-multi-node-demo.yaml)
- **snippets** (2): [First Lab Command](../lab/snippets/2026-10-14-first-lab-command.sh), [Minimal Lab Env](../lab/snippets/2026-10-25-minimal-lab-env.py)

## learn · 44 files


## linux · 7 files

- **notes** (3): [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md)
- **docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [Find Large Logs](../linux/scripts/find-large-logs.sh), [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh)
- **configs** (1): [Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (3): [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md)
- **scripts** (1): [First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## opa · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **notes** (5): [Installing OPA and exploring the REPL](../opa/notes/2026-06-06-install-opa-repl.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 2 more under `opa/`_
- **docs** (4): [OPA Gatekeeper constraint template design patterns for pod security](../opa/docs/constraint-template-design-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) — _…and 2 more under `opa/`_
- **scripts** (2): [Export Audit Results](../opa/scripts/export-audit-results.sh), [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh)
- **configs** (2): [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml), [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml)
- **snippets** (8): [First Rego Policy](../opa/snippets/2026-10-14-first-rego-policy.py), [Contradictory Deny](../opa/snippets/contradictory-deny.rego) — _…and 6 more under `opa/`_
- **templates** (8): [Gatekeeper policy library scaffold](../opa/templates/gatekeeper-policy-library-scaffold/README.md), [K8Sallowedregistries](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8sallowedregistries.yaml) — _…and 6 more under `opa/`_
- **manifests** (5): [Gatekeeper constraint template library — Kubernetes security baseline](../opa/manifests/README.md), [Constraint Templates](../opa/manifests/constraint-templates.yaml) — _…and 3 more under `opa/`_
- **notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## opentofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (4): [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md)
- **docs** (2): [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md), [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md)
- **scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl), [Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl)

## prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **notes** (5): [prometheus — checking the metrics interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md) — _…and 2 more under `prometheus/`_
- **scripts** (1): [Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## scripts · 196 files

- **notes** (4): [Reorganize scripts — what I found](../scripts/notes/2026-08-24-reorganize-scripts.md), [Exploring the scripts directory — what helpers exist](../scripts/notes/2026-09-20-explore-scripts-directory.md) — _…and 2 more under `scripts/`_
- **configs** (1): [Shared Script Config](../scripts/configs/2026-10-18-shared-script-config.yaml)
- **snippets** (2): [First Utility Script](../scripts/snippets/2026-09-20-first-utility-script.sh), [Kit Helper Logging Retry](../scripts/snippets/2026-10-15-kit-helper-logging-retry.sh)

## semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (3): [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md), [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md)
- **docs** (8): [Comparing Semgrep Rule-Writing Approaches](../semgrep/docs/comparing-rule-writing-approaches.md), [How I wired Semgrep into a GitHub Actions CI pipeline from scratch](../semgrep/docs/github-actions-ci-from-scratch.md) — _…and 6 more under `semgrep/`_
- **scripts** (3): [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py), [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh)
- **configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml), [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml)
- **manifests** (3): [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml), [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml)
- **dockerfiles** (2): [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh), [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile)
- **notebooks** (3): [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb)

## snippets · 23 files

- **primer:** [Snippets — quick primer](../snippets/notes/0000-primer-snippets.md)
- **notes** (2): [Snippets quickstart — what tripped me up](../snippets/notes/2026-10-19-snippets-quickstart-trip-ups.md)
- **configs** (2): [First Category](../snippets/configs/2026-09-20-first-category.yaml), [Shared Index Config](../snippets/configs/2026-10-19-shared-index-config.yaml)
- **snippets** (2): [First Snippet](../snippets/snippets/2026-09-20-first-snippet.sh), [Minimal Python Snippet](../snippets/snippets/2026-10-19-minimal-python-snippet.py)

## snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **notes** (6): [Snyk quickstart walkthrough — what I actually ran](../snyk/notes/2026-06-07-snyk-quickstart-walkthrough.md), [Snyk notes — installing the CLI and running my first project test](../snyk/notes/2026-06-08-install-snyk-first-test.md) — _…and 3 more under `snyk/`_
- **docs** (4): [Integrating Snyk with CI/CD security scanning](../snyk/docs/integrating-snyk-with-cicd-security-scanning.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md) — _…and 2 more under `snyk/`_
- **scripts** (2): [First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh), [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh)
- **configs** (3): [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml), [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml)
- **snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [Snyk](../snyk/templates/snyk-multilang-scan-scaffold/.snyk), [Makefile](../snyk/templates/snyk-multilang-scan-scaffold/Makefile) — _…and 8 more under `snyk/`_
- **manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## sonarqube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (3): [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md)
- **scripts** (1): [Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml), [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml)
- **snippets** (1): [First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **notes** (5): [Installing Syft and generating my first SBOM](../syft/notes/2026-05-27-install-syft-first-sbom.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 2 more under `syft/`_
- **docs** (8): [Syft enterprise registry authentication and caching patterns](../syft/docs/enterprise-registry-auth-caching-patterns.md), [Syft enterprise registry authentication and caching patterns for high-scale CI](../syft/docs/enterprise-registry-auth-caching.md) — _…and 6 more under `syft/`_
- **scripts** (5): [Scan Docker Images Aggregate Sboms](../syft/scripts/2026-10-27-scan-docker-images-aggregate-sboms.sh), [Gen Multi Format Sboms](../syft/scripts/gen-multi-format-sboms.sh) — _…and 3 more under `syft/`_
- **configs** (1): [Syft](../syft/configs/.syft.yaml)
- **snippets** (3): [First Sbom](../syft/snippets/2026-10-14-first-sbom.sh), [Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh)
- **templates** (13): [Gitignore](../syft/templates/sbom-pipeline-scaffold/.gitignore), [Makefile](../syft/templates/sbom-pipeline-scaffold/Makefile) — _…and 11 more under `syft/`_
- **manifests** (4): [Syft Cicd Pipeline](../syft/manifests/syft-cicd-pipeline.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml) — _…and 2 more under `syft/`_
- **dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [Output Format Comparison](../syft/notebooks/output-format-comparison.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 2 more under `syft/`_

## templates · 45 files

- **primer:** [templates — quick primer](../templates/notes/0000-primer-templates.md)
- **notes** (2): [templates quickstart — what tripped me up](../templates/notes/2026-10-19-templates-quickstart.md)
- **docs** (1): [Reconciling the linux-automation README's deploy.sh path](../templates/docs/2026-10-19-linux-automation-deploy-path.md)
- **scripts** (1): [Template Catalog Validator](../templates/scripts/template-catalog-validator.py)
- **configs** (3): [First Template Variables](../templates/configs/2026-09-20-first-template-variables.yaml), [Template Index Config](../templates/configs/2026-10-19-template-index-config.yaml), [Flat Vs Cookiecutter Variable Profiles](../templates/configs/flat-vs-cookiecutter-variable-profiles.yaml)
- **snippets** (1): [Minimal Template Snippet](../templates/snippets/2026-10-19-minimal-template-snippet.py)
- **templates** (3): [My first project template](../templates/templates/2026-09-20-first-project-template/README.md), [Cookiecutter](../templates/templates/2026-09-20-first-project-template/cookiecutter.json), [App](../templates/templates/2026-09-20-first-project-template/{{cookiecutter.project_slug}}/app.py)

## terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **notes** (3): [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md), [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md)
- **docs** (2): [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md), [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md)
- **scripts** (4): [Zip Build](../terraform/scripts/2026-07-13-zip-build.sh), [Cleanup](../terraform/scripts/2026-07-18-cleanup.sh) — _…and 2 more under `terraform/`_
- **configs** (12): [First Config](../terraform/configs/2026-07-15-first-config.tf), [First Configuration](../terraform/configs/2026-08-04-first-configuration.hcl) — _…and 10 more under `terraform/`_
- **snippets** (1): [Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [Terraform Module Registry — Publish and Consume Pattern](../terraform/templates/module-registry-publish-consume/README.md), [Main](../terraform/templates/module-registry-publish-consume/main.tf) — _…and 3 more under `terraform/`_
- **manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (5): [First Terrascan scan](../terrascan/notes/2026-06-13-first-scan.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md) — _…and 2 more under `terrascan/`_
- **docs** (3): [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md)
- **scripts** (2): [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh), [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh)
- **configs** (2): [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml), [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml)
- **snippets** (2): [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf), [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf)
- **templates** (6): [Gitignore](../terrascan/templates/scanning-pipeline-scaffold/.gitignore), [Terrascan scanning pipeline scaffold — usage notes](../terrascan/templates/scanning-pipeline-scaffold/README.md) — _…and 4 more under `terrascan/`_
- **manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (3): [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md)
- **docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh), [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh)
- **configs** (4): [Minimal Network Tracing Policy](../tetragon/configs/2026-08-05-minimal-network-tracing-policy.yaml), [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml) — _…and 2 more under `tetragon/`_

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (3): [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md)
- **scripts** (1): [Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **notes** (8): [Installing Trivy and running my first scan](../trivy/notes/2026-05-24-install-trivy.md), [Following the Trivy quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md) — _…and 5 more under `trivy/`_
- **docs** (6): [Trivy CI/CD pipeline recipes](../trivy/docs/ci-cd-pipeline-recipes.md), [How I wired Trivy into a CI pipeline with SARIF output](../trivy/docs/ci-pipeline-sarif-output.md) — _…and 4 more under `trivy/`_
- **scripts** (6): [Compose Multi Scan](../trivy/scripts/compose-multi-scan.sh), [Container Vuln Scan](../trivy/scripts/container-vuln-scan.sh) — _…and 4 more under `trivy/`_
- **configs** (4): [Trivy](../trivy/configs/.trivy.yaml), [Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml) — _…and 2 more under `trivy/`_
- **snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [Trivy Kubernetes Workload Scanning — pipeline scaffold](../trivy/templates/trivy-k8s-workload-scanning/README.md), [K8S Scan Cronjob](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-cronjob.yaml) — _…and 8 more under `trivy/`_
- **manifests** (2): [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml), [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml)
- **dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb), [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb)

## trufflehog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (4): [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md)
- **docs** (4): [Comparing TruffleHog scan modes: git history vs filesystem vs S3 buckets](../trufflehog/docs/comparing-scan-modes-git-filesystem-s3.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md) — _…and 2 more under `trufflehog/`_
- **scripts** (3): [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py), [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh)
- **configs** (2): [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml), [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml)
- **snippets** (3): [First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh)
- **templates** (28): [Gitignore](../trufflehog/templates/github-secret-scanning-integration/.gitignore), [Makefile](../trufflehog/templates/github-secret-scanning-integration/Makefile) — _…and 26 more under `trufflehog/`_
- **manifests** (2): [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml), [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml)
- **dockerfiles** (2): [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile), [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile)
- **notebooks** (3): [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb)

## vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **notes** (4): [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md)
- **docs** (3): [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md)
- **scripts** (4): [Cloud Iam Dynamic Secrets](../vault/scripts/cloud-iam-dynamic-secrets.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 2 more under `vault/`_
- **configs** (3): [Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl), [Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl)
- **snippets** (2): [First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh), [Vault Read Write](../vault/snippets/vault-read-write.go)
- **manifests** (2): [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml), [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml)
- **dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb), [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb)

## zap · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **notes** (6): [Installing OWASP ZAP and exploring the desktop UI](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [ZAP quickstart walkthrough — UI gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md) — _…and 3 more under `zap/`_
- **docs** (5): [Passive vs active scanning in ZAP — what I learned](../zap/docs/passive-vs-active-scanning-zap.md), [ZAP Automation Framework plan structure](../zap/docs/zap-automation-plan-structure.md) — _…and 3 more under `zap/`_
- **scripts** (3): [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh), [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh)
- **configs** (3): [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml), [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml)
- **snippets** (4): [Zap Docker Quickstart Json Export](../zap/snippets/2026-07-16-zap-docker-quickstart-json-export.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh) — _…and 2 more under `zap/`_
- **templates** (7): [Gitignore](../zap/templates/zap-dast-integration-scaffold/.gitignore), [Makefile](../zap/templates/zap-dast-integration-scaffold/Makefile) — _…and 5 more under `zap/`_
- **manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
