# Topics

> A map of what’s here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## ansible · 34 files

- **notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [2026 10 27 First Ad Hoc Command](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh), [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh), [Bootstrap](../ansible/scripts/bootstrap.sh) — _…and 2 more under `ansible/`_
- **configs** (3): [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml), [2026 09 15 Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **snippets** (1): [2026 08 25 Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [Kustomization](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml), [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf) — _…and 18 more under `ansible/`_

## argocd · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **notes** (6): [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md), [Install ArgoCD on a local cluster and deploy my first app](../argocd/notes/2026-07-06-install-argocd-first-app.md), [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md) — _…and 3 more under `argocd/`_
- **docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [2026 09 20 Values Dev](../argocd/configs/2026-09-20-values-dev.yaml), [2026 08 17 Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **templates** (11): [Production](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [Staging](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [Development](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml) — _…and 8 more under `argocd/`_
- **manifests** (5): [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026 08 12 Gitops Sync Sample Web App](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml), [Helm Guestbook Application](../argocd/manifests/helm-guestbook-application.yaml) — _…and 2 more under `argocd/`_

## checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **notes** (4): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md) — _…and 1 more under `checkov/`_
- **docs** (6): [Checkov v3 migration guide: removed flags, custom-check API changes, and CI updates](../checkov/docs/checkov-v3-migration-guide.md), [Checkov integration patterns: Terraform plan scanning and custom policies](../checkov/docs/checkov-integration-patterns.md), [Checkov multi-cloud IaC policy management: AWS, Azure, and GCP drift detection patterns](../checkov/docs/multi-cloud-policy-management.md) — _…and 3 more under `checkov/`_
- **scripts** (4): [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh), [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh) — _…and 1 more under `checkov/`_
- **configs** (4): [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml), [Main](../checkov/configs/public-bucket/main.tf) — _…and 1 more under `checkov/`_
- **snippets** (4): [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py) — _…and 1 more under `checkov/`_
- **templates** (16): [Example Caller Workflow](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [Restrict Ec2 Public Ip](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [No Public S3 Buckets](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml) — _…and 13 more under `checkov/`_
- **manifests** (3): [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb) — _…and 1 more under `checkov/`_
- **policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## codeql · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **notes** (5): [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [Following the CodeQL quickstart: custom query and upload trip-ups](../codeql/notes/2026-06-05-install-codeql-first-analysis.md) — _…and 2 more under `codeql/`_
- **docs** (4): [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md), [How I wired CodeQL custom queries into a GitHub Actions CI pipeline](../codeql/docs/wired-custom-queries-into-ci.md) — _…and 1 more under `codeql/`_
- **scripts** (2): [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [2026 10 27 Hardcoded Secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql), [Find Hardcoded Creds](../codeql/snippets/find-hardcoded-creds.ql), [My First Codeql Commands](../codeql/snippets/my-first-codeql-commands.sh) — _…and 3 more under `codeql/`_
- **templates** (7): [Qlpack](../codeql/templates/custom-query-pack-ci-harness/qlpack.yml), [Hardcoded Credential Check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql), [Known Good](../codeql/templates/custom-query-pack-ci-harness/fixtures/basic/known-good.py) — _…and 4 more under `codeql/`_
- **manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **notes** (5): [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Installing Cosign and signing my first image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md) — _…and 2 more under `cosign/`_
- **docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md) — _…and 1 more under `cosign/`_
- **scripts** (3): [Verify Signed Image](../cosign/scripts/verify-signed-image.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml), [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml), [2026 07 10 Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## defectdojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (4): [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md) — _…and 1 more under `defectdojo/`_
- **docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [Product Scan Import](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [2026 09 20 Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml), [2026 09 21 Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **snippets** (2): [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [2026 10 19 Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **templates** (6): [Setup Product Engagement](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [Docker Compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml), [DefectDojo Scan Ingestion Starter](../defectdojo/templates/defectdojo-scan-ingestion-starter/README.md) — _…and 3 more under `defectdojo/`_

## dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (7): [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md), [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Enabling Dependabot on my first repo and triggering a version bump PR](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md) — _…and 4 more under `dependabot/`_
- **docs** (4): [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md) — _…and 1 more under `dependabot/`_
- **scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [2026 08 04 Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **configs** (5): [2026 07 18 Python Project Version Update](../dependabot/configs/2026-07-18-python-project-version-update.yaml), [Dependabot Configuration Template](../dependabot/configs/dependabot-configuration-template.yaml), [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml) — _…and 2 more under `dependabot/`_
- **notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **notes** (2): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md), [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [Reusable Build](../docker/scripts/reusable-build.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [2026 07 18 Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [Compose](../docker/templates/multi-service-setup/compose.yaml), [Dockerfile](../docker/templates/multi-service-setup/web/Dockerfile) — _…and 4 more under `docker/`_
- **manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [2026 07 12 First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [Small App](../docker/dockerfiles/small-app.Dockerfile), [2026 07 10 First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **notes** (6): [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md), [My first Falco install and detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md) — _…and 3 more under `falco/`_
- **docs** (4): [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md), [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md) — _…and 1 more under `falco/`_
- **scripts** (3): [Tried Falco K8s Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Tried Falco K8s Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh)
- **configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [2026 10 03 Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml) — _…and 1 more under `falco/`_
- **snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [Custom Rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [Override Example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml), [Test Rules](../falco/templates/falco-custom-rules-library/tests/test-rules.sh) — _…and 1 more under `falco/`_
- **manifests** (1): [Falco K8s Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **notes** (3): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [Git — quick primer](../git/notes/0000-primer-git.md)
- **docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [2026 07 12 Bump Version](../git/scripts/2026-07-12-bump-version.sh), [2026 08 24 First Repo Stage Log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [Git Automation](../git/scripts/git-automation.sh) — _…and 1 more under `git/`_
- **configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [2026 07 04 Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitguardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (6): [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md), [First ggshield scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [Following the ggshield quickstart](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md) — _…and 3 more under `gitguardian/`_
- **docs** (4): [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 1 more under `gitguardian/`_
- **scripts** (4): [Gitguardian Api Integration](../gitguardian/scripts/gitguardian-api-integration.py), [Pre Commit Hook Ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh) — _…and 1 more under `gitguardian/`_
- **configs** (3): [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [Policy Configuration](../gitguardian/configs/policy-configuration.yaml), [.ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **templates** (8): [Scan Multi Repo](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.gitignore), [Ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/ggshield.yaml) — _…and 5 more under `gitguardian/`_
- **notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## github-actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (7): [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-07-14-explore-github-actions.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — _…and 4 more under `github-actions/`_
- **docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [2026 10 14 First Scheduled Workflow](../github-actions/configs/2026-10-14-first-scheduled-workflow.yaml), [Sample App Ci](../github-actions/configs/sample-app-ci.yml), [2026 09 21 Minimal Starter Workflow](../github-actions/configs/2026-09-21-minimal-starter-workflow.yaml) — _…and 5 more under `github-actions/`_
- **snippets** (3): [2026 08 26 First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026 10 14 Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [2026 08 26 Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **manifests** (2): [2026 08 04 What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026 08 04 Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (3): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [2026 10 13 Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [2026 09 26 Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml), [2026 10 07 Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **notes** (4): [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md), [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md) — _…and 1 more under `grafana/`_
- **docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [2026 10 14 Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [2026 09 19 First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [2026 10 14 First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **notes** (5): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [Installing Grype and running my first scan](../grype/notes/2026-05-31-install-grype.md) — _…and 2 more under `grype/`_
- **docs** (3): [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md)
- **scripts** (9): [Grype Scan Pipeline End To End](../grype/scripts/grype-scan-pipeline-end-to-end.sh), [Grype Scan From Scratch](../grype/scripts/grype-scan-from-scratch.sh), [Grype Pipeline Ci Scan](../grype/scripts/grype-pipeline-ci-scan.sh) — _…and 6 more under `grype/`_
- **configs** (2): [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh), [2026 10 27 Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **notes** (4): [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md) — _…and 1 more under `helm/`_
- **docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [2026 09 21 Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [2026 07 15 First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **charts** (4): [Values Prod](../helm/charts/sample-app/values-prod.yaml), [Values Dev](../helm/charts/sample-app/values-dev.yaml), [Values](../helm/charts/sample-app/values.yaml) — _…and 1 more under `helm/`_

## kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (4): [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md) — _…and 1 more under `kubernetes/`_
- **docs** (2): [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md)
- **scripts** (2): [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [2026 10 20 Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **configs** (3): [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [2026 10 20 Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [2026 10 14 Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **templates** (5): [Cert Manager Bootstrap](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml), [Storage Class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [Calico Installation](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml) — _…and 2 more under `kubernetes/`_
- **manifests** (4): [Kustomize Overlays](../kubernetes/manifests/kustomize-overlays.yaml), [2026 09 10 First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml), [Small Deployment From Scratch](../kubernetes/manifests/small-deployment-from-scratch.yaml) — _…and 1 more under `kubernetes/`_

## kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (3): [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh), [2026 10 20 Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **configs** (10): [Small Overlay](../kustomize/configs/small-overlay.yaml), [Patch Deployment](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [Kustomization](../kustomize/configs/environment-overlays/overlays/dev/kustomization.yaml) — _…and 7 more under `kustomize/`_
- **manifests** (1): [2026 09 21 Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## linux · 7 files

- **notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [2026 08 06 Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (3): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **scripts** (1): [2026 10 15 First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [2026 10 15 Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## opa · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **notes** (5): [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 2 more under `opa/`_
- **docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) — _…and 1 more under `opa/`_
- **scripts** (2): [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh), [Export Audit Results](../opa/scripts/export-audit-results.sh)
- **configs** (2): [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [Contradictory Deny](../opa/snippets/contradictory-deny.rego), [My First Opa Policy Eval](../opa/snippets/my-first-opa-policy-eval.sh) — _…and 5 more under `opa/`_
- **templates** (8): [Enforce Image Registry](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego), [Require Read Only Root Filesystem](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [Deny Privileged Containers](../opa/templates/gatekeeper-policy-library-scaffold/policies/deny-privileged-containers.rego) — _…and 5 more under `opa/`_
- **manifests** (5): [Constraint Templates](../opa/manifests/constraint-templates.yaml), [Gatekeeper Production Deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper Pod Security](../opa/manifests/gatekeeper-pod-security.yaml) — _…and 2 more under `opa/`_
- **notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## opentofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (4): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md) — _…and 1 more under `opentofu/`_
- **docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [2026 09 21 Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [2026 09 10 Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026 07 20 First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **notes** (5): [prometheus — checking the metrics interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md) — _…and 2 more under `prometheus/`_
- **scripts** (1): [2026 10 25 Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [2026 10 25 Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (3): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md), [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **docs** (8): [How I wired Semgrep into a GitHub Actions CI pipeline from scratch](../semgrep/docs/github-actions-ci-from-scratch.md), [Semgrep Integration Reference for Code Scanning](../semgrep/docs/semgrep-code-scanning-integration-reference.md), [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md) — _…and 5 more under `semgrep/`_
- **scripts** (3): [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **dockerfiles** (2): [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **notes** (6): [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Snyk notes — installing the CLI and running my first project test](../snyk/notes/2026-06-08-install-snyk-first-test.md) — _…and 3 more under `snyk/`_
- **docs** (4): [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Snyk vulnerability prioritization — reachability, Fix PRs, and license compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md) — _…and 1 more under `snyk/`_
- **scripts** (2): [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [2026 10 20 First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [Scan Java](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-java.sh), [Scan Python](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [Scan Go](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-go.sh) — _…and 7 more under `snyk/`_
- **manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## sonarqube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (3): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **scripts** (1): [2026 09 21 Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026 09 21 Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [2026 07 16 First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **notes** (5): [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Installing Syft and generating my first SBOM](../syft/notes/2026-05-27-install-syft-first-sbom.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 2 more under `syft/`_
- **docs** (8): [Syft output format selection guide](../syft/docs/output-format-selection-guide.md), [Syft enterprise registry authentication and caching patterns for high-scale CI](../syft/docs/enterprise-registry-auth-caching.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md) — _…and 5 more under `syft/`_
- **scripts** (5): [Gen Multi Format Sboms](../syft/scripts/gen-multi-format-sboms.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh), [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py) — _…and 2 more under `syft/`_
- **configs** (1): [.syft](../syft/configs/.syft.yaml)
- **snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [2026 10 27 Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [2026 10 14 First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **templates** (13): [Syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [Trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [Images](../syft/templates/syft-trivy-k8s-scan-scaffold/images.txt) — _…and 10 more under `syft/`_
- **manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml) — _…and 1 more under `syft/`_
- **dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 1 more under `syft/`_

## terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **notes** (3): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md), [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **docs** (2): [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md)
- **scripts** (4): [2026 07 18 Deploy](../terraform/scripts/2026-07-18-deploy.sh), [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [2026 07 18 Cleanup](../terraform/scripts/2026-07-18-cleanup.sh) — _…and 1 more under `terraform/`_
- **configs** (12): [Small Module From Scratch](../terraform/configs/small-module-from-scratch.hcl), [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Multi Environment Workspaces Variables](../terraform/configs/multi-environment-workspaces-variables.hcl) — _…and 9 more under `terraform/`_
- **snippets** (1): [2026 07 20 Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [Main](../terraform/templates/module-registry-publish-consume/main.tf), [Versions](../terraform/templates/module-registry-publish-consume/versions.tf), [Variables](../terraform/templates/module-registry-publish-consume/variables.tf) — _…and 2 more under `terraform/`_
- **manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (5): [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md), [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [First Terrascan scan](../terrascan/notes/2026-06-13-first-scan.md) — _…and 2 more under `terrascan/`_
- **docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md)
- **scripts** (2): [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml)
- **snippets** (2): [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf), [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf)
- **templates** (6): [Require Encryption](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [Run Scan](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [Config](../terrascan/templates/scanning-pipeline-scaffold/config.yaml) — _…and 3 more under `terrascan/`_
- **manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (3): [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh), [2026 08 05 Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **configs** (4): [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml), [Tetragon Policy Config For K8s Runtime Monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Policy Approaches Comparison](../tetragon/configs/policy-approaches-comparison.yaml) — _…and 1 more under `tetragon/`_

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (3): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **scripts** (1): [2026 10 19 Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [2026 10 19 Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **notes** (8): [Following the Trivy quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md), [Install Trivy and scan my first container image](../trivy/notes/2026-09-05-install-trivy-first-container-scan.md) — _…and 5 more under `trivy/`_
- **docs** (6): [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy database migration guide](../trivy/docs/trivy-database-migration-guide.md), [Trivy SBOM Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md) — _…and 3 more under `trivy/`_
- **scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Container Vuln Scan](../trivy/scripts/container-vuln-scan.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh) — _…and 3 more under `trivy/`_
- **configs** (4): [2026 10 19 Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml), [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml) — _…and 1 more under `trivy/`_
- **snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [Trivy](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Makefile](../trivy/templates/trivy-monorepo-scanner/Makefile), [Trivy Monorepo Scanner](../trivy/templates/trivy-monorepo-scanner/README.md) — _…and 7 more under `trivy/`_
- **manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## trufflehog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (4): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md) — _…and 1 more under `trufflehog/`_
- **docs** (4): [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md), [Trufflehog secrets database migration guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md) — _…and 1 more under `trufflehog/`_
- **scripts** (3): [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [2026 10 14 First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **templates** (28): [Trufflehog Config](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [Scan](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [Makefile](../trufflehog/templates/trufflehog-ci-integration/Makefile) — _…and 25 more under `trufflehog/`_
- **manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **notes** (4): [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md) — _…and 1 more under `vault/`_
- **docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [Vault Kv Crud](../vault/scripts/vault-kv-crud.sh), [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 1 more under `vault/`_
- **configs** (3): [2026 09 04 Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl), [2026 06 26 Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [2026 08 30 First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **manifests** (2): [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml)
- **dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## zap · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **notes** (6): [Installing OWASP ZAP and exploring the desktop UI](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md), [ZAP quickstart walkthrough — UI gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md) — _…and 3 more under `zap/`_
- **docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md), [ZAP Automation Framework plan structure](../zap/docs/zap-automation-plan-structure.md) — _…and 2 more under `zap/`_
- **scripts** (3): [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh)
- **configs** (3): [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml), [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **snippets** (4): [My First Zap Baseline Scan](../zap/snippets/my-first-zap-baseline-scan.sh), [My First Zap Spider Scan](../zap/snippets/my-first-zap-spider-scan.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh) — _…and 1 more under `zap/`_
- **templates** (7): [Zap Automation Plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Quick Scan](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml), [Run Zap Dast](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh) — _…and 4 more under `zap/`_
- **manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

