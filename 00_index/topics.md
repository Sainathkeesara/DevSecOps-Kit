# Topics

> A map of what is here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## TruffleHog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (3): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md)
- **docs** (4): [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md), [Comparing TruffleHog scan modes: git history vs filesystem vs S3 buckets](../trufflehog/docs/comparing-scan-modes-git-filesystem-s3.md) — _…and 1 more under `trufflehog/`_
- **scripts** (3): [multi repo scan pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [analyze trufflehog results](../trufflehog/scripts/analyze-trufflehog-results.py), [pre commit scan pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh)
- **configs** (2): [custom detector rules](../trufflehog/configs/custom-detector-rules.yaml), [trufflehog custom regex config](../trufflehog/configs/trufflehog-custom-regex-config.yaml)
- **snippets** (3): [scan github repo for secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [fake secrets test](../trufflehog/snippets/fake-secrets-test.sh), [2026 10 14 first secret scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **templates** (28): [.gitignore](../trufflehog/templates/github-secret-scanning-integration/.gitignore), [Makefile](../trufflehog/templates/github-secret-scanning-integration/Makefile), [TruffleHog GitHub Secret Scanning Integration](../trufflehog/templates/github-secret-scanning-integration/README.md) — _…and 25 more under `trufflehog/`_
- **manifests** (2): [trufflehog pr secret scan reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [trufflehog cicd pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [pre commit scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [pipeline scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [analyzing trufflehog false positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb), [detector comparison patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [trufflehog scan modes comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb)

## Checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **notes** (3): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md)
- **docs** (6): [Checkov v3 migration guide: removed flags, custom-check API changes, and CI updates](../checkov/docs/checkov-v3-migration-guide.md), [Checkov AI infrastructure checks reference](../checkov/docs/checkov-ai-infrastructure-checks.md), [Checkov integration patterns: Terraform plan scanning and custom policies](../checkov/docs/checkov-integration-patterns.md) — _…and 3 more under `checkov/`_
- **scripts** (4): [deep terraform plan scan](../checkov/scripts/deep-terraform-plan-scan.sh), [validate policies](../checkov/scripts/validate-policies.sh), [checkov health check and rollback](../checkov/scripts/checkov-health-check-and-rollback.sh) — _…and 1 more under `checkov/`_
- **configs** (4): [checkov ci config](../checkov/configs/checkov-ci-config.yaml), [platform config](../checkov/configs/platform-config.yaml), [checkov skip severity config](../checkov/configs/checkov-skip-severity-config.yaml) — _…and 1 more under `checkov/`_
- **snippets** (4): [scan kubernetes](../checkov/snippets/scan-kubernetes.sh), [scan a terraform file](../checkov/snippets/scan-a-terraform-file.py), [scan terraform dir](../checkov/snippets/scan-terraform-dir.py) — _…and 1 more under `checkov/`_
- **templates** (16): [example caller workflow](../checkov/templates/multi-repo-drift-auto-pr-remediation/example-caller-workflow.yml), [Checkov Multi-Repository Drift Detection and Auto-PR Remediation Scaffold](../checkov/templates/multi-repo-drift-auto-pr-remediation/README.md), [repositories](../checkov/templates/multi-repo-drift-auto-pr-remediation/repositories.yaml) — _…and 13 more under `checkov/`_
- **manifests** (3): [checkov sarif pr blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [checkov gitlab ci multi cloud drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml), [layered checkov ci pr gate deep scan merge block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml)
- **notebooks** (4): [compare static vs plan scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [compare cross module scanning limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb), [compare custom policy expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb) — _…and 1 more under `checkov/`_
- **policies** (2): [no public s3 buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [no public bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## Syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **notes** (4): [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Installing Syft and generating my first SBOM](../syft/notes/2026-05-27-install-syft-first-sbom.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 1 more under `syft/`_
- **docs** (8): [Syft output format selection guide](../syft/docs/output-format-selection-guide.md), [Syft enterprise registry authentication and caching patterns for high-scale CI](../syft/docs/enterprise-registry-auth-caching.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md) — _…and 5 more under `syft/`_
- **scripts** (5): [gen multi format sboms](../syft/scripts/gen-multi-format-sboms.sh), [2026 10 27 scan docker images aggregate sboms](../syft/scripts/2026-10-27-scan-docker-images-aggregate-sboms.sh), [multi image sbom pipeline](../syft/scripts/multi-image-sbom-pipeline.sh) — _…and 2 more under `syft/`_
- **configs** (1): [.syft](../syft/configs/.syft.yaml)
- **snippets** (3): [2026 10 14 first sbom](../syft/snippets/2026-10-14-first-sbom.sh), [tried sbom formats](../syft/snippets/tried-sbom-formats.sh), [2026 10 27 syft cli output formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh)
- **templates** (13): [.gitignore](../syft/templates/syft-trivy-k8s-scan-scaffold/.gitignore), [syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml) — _…and 10 more under `syft/`_
- **manifests** (4): [syft remote state backend deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [syft gha multi arch sbom registry auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml), [syft cicd pipeline](../syft/manifests/syft-cicd-pipeline.yaml) — _…and 1 more under `syft/`_
- **dockerfiles** (1): [multi stage sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [source vs library multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [syft format comparison patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [sbom layer package analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 1 more under `syft/`_

## Trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **notes** (7): [Following the Trivy quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md), [Install Trivy and scan my first container image](../trivy/notes/2026-09-05-install-trivy-first-container-scan.md) — _…and 4 more under `trivy/`_
- **docs** (6): [Trivy vulnerability scanning patterns for multi-arch container images](../trivy/docs/multi-arch-vulnerability-scanning.md), [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy CI/CD pipeline recipes](../trivy/docs/ci-cd-pipeline-recipes.md) — _…and 3 more under `trivy/`_
- **scripts** (6): [compose multi scan](../trivy/scripts/compose-multi-scan.sh), [multi target scanner](../trivy/scripts/multi-target-scanner.sh), [container vuln scan](../trivy/scripts/container-vuln-scan.sh) — _…and 3 more under `trivy/`_
- **configs** (4): [2026 10 19 minimal trivy config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml), [trivy scan config](../trivy/configs/trivy-scan-config.yaml), [trivy ci gate](../trivy/configs/trivy-ci-gate.yml) — _…and 1 more under `trivy/`_
- **snippets** (1): [scan docker image](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [k8s scan job](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-job.yaml), [k8s scan cronjob](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-cronjob.yaml), [Trivy Kubernetes Workload Scanning — pipeline scaffold](../trivy/templates/trivy-k8s-workload-scanning/README.md) — _…and 7 more under `trivy/`_
- **manifests** (2): [trivy operator deployment](../trivy/manifests/trivy-operator-deployment.yaml), [trivy sarif code scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml)
- **dockerfiles** (1): [custom policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [trivy sarif output processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb), [trivy scan mode comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb)

## OPA · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **notes** (4): [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 1 more under `opa/`_
- **docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA Gatekeeper constraint template design patterns for pod security](../opa/docs/constraint-template-design-patterns.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md) — _…and 1 more under `opa/`_
- **scripts** (2): [how i test policies locally](../opa/scripts/how-i-test-policies-locally.sh), [export audit results](../opa/scripts/export-audit-results.sh)
- **configs** (2): [tried a gatekeeper constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [opa policy configuration template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [2026 10 14 first rego policy](../opa/snippets/2026-10-14-first-rego-policy.py), [pod input](../opa/snippets/pod-input.json), [contradictory deny](../opa/snippets/contradictory-deny.rego) — _…and 5 more under `opa/`_
- **templates** (8): [Gatekeeper policy library scaffold](../opa/templates/gatekeeper-policy-library-scaffold/README.md), [k8sallowedregistries](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8sallowedregistries.yaml), [k8ssecuritybaseline](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8ssecuritybaseline.yaml) — _…and 5 more under `opa/`_
- **manifests** (5): [constraint templates](../opa/manifests/constraint-templates.yaml), [gatekeeper production deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [gatekeeper pod security](../opa/manifests/gatekeeper-pod-security.yaml) — _…and 2 more under `opa/`_
- **notebooks** (1): [rego vs builtin policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## Terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **notes** (2): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md)
- **docs** (2): [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md), [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md)
- **scripts** (4): [2026 07 18 deploy](../terraform/scripts/2026-07-18-deploy.sh), [2026 07 13 zip build](../terraform/scripts/2026-07-13-zip-build.sh), [state management workflow](../terraform/scripts/state-management-workflow.sh) — _…and 1 more under `terraform/`_
- **configs** (12): [small module from scratch](../terraform/configs/small-module-from-scratch.hcl), [2026 10 19 minimal quickstart config](../terraform/configs/2026-10-19-minimal-quickstart-config.hcl), [2026 08 04 first configuration](../terraform/configs/2026-08-04-first-configuration.hcl) — _…and 9 more under `terraform/`_
- **snippets** (1): [2026 07 20 practice terraform variables outputs datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [main](../terraform/templates/module-registry-publish-consume/main.tf), [versions](../terraform/templates/module-registry-publish-consume/versions.tf), [variables](../terraform/templates/module-registry-publish-consume/variables.tf) — _…and 2 more under `terraform/`_
- **manifests** (1): [terraform cloud workspace automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## Ansible · 34 files

- **notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [2026 10 27 first ad hoc command](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh), [bootstrap target node](../ansible/scripts/bootstrap-target-node.sh), [bootstrap](../ansible/scripts/bootstrap.sh) — _…and 2 more under `ansible/`_
- **configs** (3): [small ansible project](../ansible/configs/small-ansible-project.yaml), [2026 09 15 inventory groups host vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml), [terraform nginx integration](../ansible/configs/terraform-nginx-integration.yaml)
- **snippets** (1): [2026 08 25 minimal ansible playbook package service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [requirements](../ansible/templates/ansible-roles-staging-production/requirements.yml), [.gitignore](../ansible/templates/ansible-roles-staging-production/.gitignore), [ansible](../ansible/templates/ansible-roles-staging-production/ansible.cfg) — _…and 18 more under `ansible/`_

## CodeQL · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **notes** (4): [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [Following the CodeQL quickstart: custom query and upload trip-ups](../codeql/notes/2026-06-05-install-codeql-first-analysis.md) — _…and 1 more under `codeql/`_
- **docs** (4): [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md), [CodeQL database migration guide](../codeql/docs/codeql-database-migration-guide.md) — _…and 1 more under `codeql/`_
- **scripts** (2): [first codeql analysis](../codeql/scripts/first-codeql-analysis.sh), [codeql security issue detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [first codeql analysis](../codeql/configs/first-codeql-analysis.yml), [codeql analysis workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [2026 10 27 hardcoded secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql), [2026 09 24 first codeql query](../codeql/snippets/2026-09-24-first-codeql-query.py), [find hardcoded creds](../codeql/snippets/find-hardcoded-creds.ql) — _…and 3 more under `codeql/`_
- **templates** (7): [qlpack](../codeql/templates/custom-query-pack-ci-harness/qlpack.yml), [CodeQL custom query pack scaffold with CI integration harness](../codeql/templates/custom-query-pack-ci-harness/README.md), [hardcoded credential check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql) — _…and 4 more under `codeql/`_
- **manifests** (3): [multi language codeql analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [codeql multi language scan](../codeql/manifests/codeql-multi-language-scan.yaml), [codeql cicd pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [custom codeql analysis image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [codeql query comparison patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb), [compare cli vs actions scan modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb)

## ZAP · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **notes** (5): [Installing OWASP ZAP and exploring the desktop UI](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md), [ZAP quickstart walkthrough — UI gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md) — _…and 2 more under `zap/`_
- **docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md), [ZAP Automation Framework plan structure](../zap/docs/zap-automation-plan-structure.md) — _…and 2 more under `zap/`_
- **scripts** (3): [dast workflow from scratch](../zap/scripts/dast-workflow-from-scratch.sh), [zap baseline scan](../zap/scripts/zap-baseline-scan.sh), [zap dast sarif code scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh)
- **configs** (3): [ci dast automation framework plan](../zap/configs/ci-dast-automation-framework-plan.yaml), [zap authenticated scan context](../zap/configs/zap-authenticated-scan-context.yaml), [zap dast github actions workflow](../zap/configs/zap-dast-github-actions-workflow.yaml)
- **snippets** (4): [my first zap baseline scan](../zap/snippets/my-first-zap-baseline-scan.sh), [2026 07 16 zap docker quickstart json export](../zap/snippets/2026-07-16-zap-docker-quickstart-json-export.sh), [my first zap spider scan](../zap/snippets/my-first-zap-spider-scan.sh) — _…and 1 more under `zap/`_
- **templates** (7): [zap automation plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [.gitignore](../zap/templates/zap-dast-integration-scaffold/.gitignore), [Makefile](../zap/templates/zap-dast-integration-scaffold/Makefile) — _…and 4 more under `zap/`_
- **manifests** (1): [zap cicd pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [custom zap automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [scan strategy comparison patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

## Snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **notes** (5): [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Snyk notes — installing the CLI and running my first project test](../snyk/notes/2026-06-08-install-snyk-first-test.md) — _…and 2 more under `snyk/`_
- **docs** (4): [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Integrating Snyk with CI/CD security scanning](../snyk/docs/integrating-snyk-with-cicd-security-scanning.md) — _…and 1 more under `snyk/`_
- **scripts** (2): [snyk vuln scan pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [2026 10 20 first snyk test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [snyk dependency patch ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [snyk project configuration template](../snyk/configs/snyk-project-configuration-template.yaml), [snyk ci github actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [my first snyk commands](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [.snyk](../snyk/templates/snyk-multilang-scan-scaffold/.snyk), [Makefile](../snyk/templates/snyk-multilang-scan-scaffold/Makefile), [Snyk Multi-Language Project Scanning Scaffold](../snyk/templates/snyk-multilang-scan-scaffold/README.md) — _…and 7 more under `snyk/`_
- **manifests** (1): [snyk github actions cicd workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [custom snyk cli air gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [cli vs api modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## Argo CD · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **notes** (5): [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md), [Install ArgoCD on a local cluster and deploy my first app](../argocd/notes/2026-07-06-install-argocd-first-app.md), [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md) — _…and 2 more under `argocd/`_
- **docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [argocd api automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [2026 08 17 private repo credentials rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml), [2026 09 20 values dev](../argocd/configs/2026-09-20-values-dev.yaml)
- **templates** (11): [ArgoCD App of Apps — Multi-Environment GitOps Scaffold](../argocd/templates/app-of-apps-multienv/README.md), [Chart](../argocd/templates/app-of-apps-multienv/services/frontend/Chart.yaml), [values](../argocd/templates/app-of-apps-multienv/services/frontend/values.yaml) — _…and 8 more under `argocd/`_
- **manifests** (5): [2026 07 06 sample app application](../argocd/manifests/2026-07-06-sample-app-application.yaml), [application set with matrix generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026 08 12 gitops sync sample web app](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml) — _…and 2 more under `argocd/`_

## GitGuardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (5): [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md), [First ggshield scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [Following the ggshield quickstart](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md) — _…and 2 more under `gitguardian/`_
- **docs** (4): [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 1 more under `gitguardian/`_
- **scripts** (4): [2026 10 20 first ggshield scan](../gitguardian/scripts/2026-10-20-first-ggshield-scan.sh), [gitguardian api integration](../gitguardian/scripts/gitguardian-api-integration.py), [pre commit hook ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh) — _…and 1 more under `gitguardian/`_
- **configs** (3): [monorepo allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [policy configuration](../gitguardian/configs/policy-configuration.yaml), [.ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [custom policy engine ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh), [my first ggshield commands](../gitguardian/snippets/my-first-ggshield-commands.sh)
- **templates** (8): [.gitignore](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.gitignore), [ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/ggshield.yaml), [Makefile](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/Makefile) — _…and 5 more under `gitguardian/`_
- **notebooks** (1): [choosing between on premise and cloud modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## Grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **notes** (4): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [Installing Grype and running my first scan](../grype/notes/2026-05-31-install-grype.md) — _…and 1 more under `grype/`_
- **docs** (3): [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md)
- **scripts** (9): [grype scan pipeline end to end](../grype/scripts/grype-scan-pipeline-end-to-end.sh), [grype scan from scratch](../grype/scripts/grype-scan-from-scratch.sh), [grype pipeline ci scan](../grype/scripts/grype-pipeline-ci-scan.sh) — _…and 6 more under `grype/`_
- **configs** (2): [grype filtering configuration template](../grype/configs/grype-filtering-configuration-template.yaml), [grype ci github actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [minimal grype scan](../grype/snippets/minimal-grype-scan.go), [my first grype commands](../grype/snippets/my-first-grype-commands.sh), [2026 10 27 grype filter severity formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [grype sarif reusable workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [grype reusable sarif workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [multi stage grype scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [grype db vs registry sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb), [grype sbom output explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb)

## Falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **notes** (5): [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md), [My first Falco install and detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md) — _…and 2 more under `falco/`_
- **docs** (4): [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md), [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco rule optimization patterns — reducing noise with priority-based filtering](../falco/docs/rule-optimization-priority-filtering.md) — _…and 1 more under `falco/`_
- **scripts** (3): [deploy falco ruleset](../falco/scripts/deploy-falco-ruleset.sh), [tried falco k8s deploy alert forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [tried falco k8s alert forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh)
- **configs** (4): [first custom rule detect shell in container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [container drift detection](../falco/configs/container-drift-detection.yaml), [2026 06 10 first custom rule detect shell in container](../falco/configs/2026-06-10-first-custom-rule-detect-shell-in-container.yaml) — _…and 1 more under `falco/`_
- **snippets** (1): [tried file access detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [Falco custom rules library scaffold](../falco/templates/falco-custom-rules-library/README.md), [custom rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [override example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml) — _…and 1 more under `falco/`_
- **manifests** (1): [falco k8s admission control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [rule engine vs ebpf probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [falco event output formats](../falco/notebooks/falco-event-output-formats.ipynb)

## Semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (2): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md)
- **docs** (8): [How I wired Semgrep into a GitHub Actions CI pipeline from scratch](../semgrep/docs/github-actions-ci-from-scratch.md), [Semgrep Integration Reference for Code Scanning](../semgrep/docs/semgrep-code-scanning-integration-reference.md), [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md) — _…and 5 more under `semgrep/`_
- **scripts** (3): [bulk scan helper](../semgrep/scripts/bulk-scan-helper.py), [detect hardcoded secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [scan python codebase](../semgrep/scripts/scan-python-codebase.sh)
- **configs** (1): [multi rule pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [first custom rule](../semgrep/snippets/first-custom-rule.yaml), [catch privileged containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [diff aware semgrep ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml), [semgrep ci cd pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [semgrep gitlab ci](../semgrep/manifests/semgrep-gitlab-ci.yaml)
- **dockerfiles** (2): [custom scanning image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [ci entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [rule matching mode comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [semgrep scan vs ci comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [comparing community vs custom rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## GitHub Actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (6): [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [Exploring GitHub Actions — workflows, runners, events, marketplace](../github-actions/notes/2026-07-14-explore-github-actions.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — _…and 3 more under `github-actions/`_
- **docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [triage latest failed run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [2026 07 14 first github actions workflow](../github-actions/configs/2026-07-14-first-github-actions-workflow.yaml), [2026 10 14 first scheduled workflow](../github-actions/configs/2026-10-14-first-scheduled-workflow.yaml), [sample app ci](../github-actions/configs/sample-app-ci.yml) — _…and 5 more under `github-actions/`_
- **snippets** (3): [2026 08 26 first workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026 08 26 composite action input reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml), [2026 10 14 trigger first workflow gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)
- **manifests** (2): [2026 08 04 what is github actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026 08 04 pr validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## Terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (4): [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md), [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [First Terrascan scan](../terrascan/notes/2026-06-13-first-scan.md) — _…and 1 more under `terrascan/`_
- **docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md)
- **scripts** (2): [tried terrascan ci scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [policy as code workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [terrascan config template](../terrascan/configs/terrascan-config-template.yaml), [tried custom s3 rule](../terrascan/configs/tried-custom-s3-rule.yaml)
- **snippets** (2): [insecure terraform](../terrascan/snippets/insecure-terraform.tf), [tiny tf with findings](../terrascan/snippets/tiny-tf-with-findings.tf)
- **templates** (6): [.gitignore](../terrascan/templates/scanning-pipeline-scaffold/.gitignore), [config](../terrascan/templates/scanning-pipeline-scaffold/config.yaml), [Terrascan scanning pipeline scaffold — usage notes](../terrascan/templates/scanning-pipeline-scaffold/README.md) — _…and 3 more under `terrascan/`_
- **manifests** (1): [terrascan gha ci multi iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [rego vs yaml rule authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## Vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **notes** (3): [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md)
- **docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [vault kv crud](../vault/scripts/vault-kv-crud.sh), [vault pki workflow](../vault/scripts/vault-pki-workflow.sh), [vault db dynamic secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 1 more under `vault/`_
- **configs** (3): [2026 06 26 dev test policies](../vault/configs/2026-06-26-dev-test-policies.hcl), [2026 09 04 aws secrets engine policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [multi environment access control](../vault/configs/multi-environment-access-control.hcl)
- **snippets** (2): [2026 08 30 first vault secret](../vault/snippets/2026-08-30-first-vault-secret.sh), [vault read write](../vault/snippets/vault-read-write.go)
- **manifests** (2): [vault cluster deployment](../vault/manifests/vault-cluster-deployment.yaml), [vault sidecar secrets refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml)
- **dockerfiles** (1): [custom vault image with plugins tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [static vs dynamic secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb), [vault secrets backend comparison patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb)

## Cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **notes** (4): [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Installing Cosign and signing my first image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md) — _…and 1 more under `cosign/`_
- **docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Integrating cosign with container signing pipelines](../cosign/docs/container-signing-pipeline.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md) — _…and 1 more under `cosign/`_
- **scripts** (3): [verify signed image](../cosign/scripts/verify-signed-image.sh), [minimal sign verify](../cosign/scripts/minimal-sign-verify.sh), [cosign key management workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [keyless signing github actions](../cosign/configs/keyless-signing-github-actions.yaml), [cosign signature configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [first cosign sign verify image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [2026 07 10 keyless oidc ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml), [signed container build oidc](../cosign/manifests/signed-container-build-oidc.yaml)
- **dockerfiles** (2): [entrypoint](../cosign/dockerfiles/entrypoint.sh), [custom cosign image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [key based vs keyless signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## Kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (3): [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md)
- **docs** (2): [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md), [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md)
- **scripts** (2): [2026 10 20 quickstart repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh), [cluster health check and conformance validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh)
- **configs** (3): [2026 10 14 minimal namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml), [namespace strategy environment vs team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [2026 10 20 minimal deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml)
- **templates** (5): [Cluster bootstrap: CNI, CSI, Ingress, Cert-Manager](../kubernetes/templates/cluster-bootstrap/README.md), [cert manager bootstrap](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml), [storage class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml) — _…and 2 more under `kubernetes/`_
- **manifests** (4): [2026 07 15 first pod service](../kubernetes/manifests/2026-07-15-first-pod-service.yaml), [kustomize overlays](../kubernetes/manifests/kustomize-overlays.yaml), [2026 09 10 first pod](../kubernetes/manifests/2026-09-10-first-pod.yaml) — _…and 1 more under `kubernetes/`_

## DefectDojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (3): [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md)
- **docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [product scan import](../defectdojo/scripts/product-scan-import.py), [product engagement setup](../defectdojo/scripts/product-engagement-setup.py), [2026 09 20 defectdojo tutorial check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [2026 09 21 vulnerability scanner setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml), [api vs ui ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml)
- **snippets** (2): [2026 10 19 minimal product setup api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py), [install defectdojo first scan report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh)
- **templates** (6): [docker compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml), [.env](../defectdojo/templates/defectdojo-scan-ingestion-starter/.env.example), [DefectDojo Scan Ingestion Starter](../defectdojo/templates/defectdojo-scan-ingestion-starter/README.md) — _…and 3 more under `defectdojo/`_

## Dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (6): [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md), [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Enabling Dependabot on my first repo and triggering a version bump PR](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md) — _…and 3 more under `dependabot/`_
- **docs** (4): [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot security alert migration patterns](../dependabot/docs/dependabot-security-alert-migration-patterns.md) — _…and 1 more under `dependabot/`_
- **scripts** (2): [2026 08 04 dependabot alert triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py), [dependabot alert aggregation](../dependabot/scripts/dependabot-alert-aggregation.py)
- **configs** (5): [2026 07 18 python project version update](../dependabot/configs/2026-07-18-python-project-version-update.yaml), [2026 07 10 npm version strategy](../dependabot/configs/2026-07-10-npm-version-strategy.yaml), [dependabot configuration template](../dependabot/configs/dependabot-configuration-template.yaml) — _…and 2 more under `dependabot/`_
- **notebooks** (1): [auto merge vs manual review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## Docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **notes** (1): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md)
- **docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [reusable build](../docker/scripts/reusable-build.sh), [build multi service compose app](../docker/scripts/build-multi-service-compose-app.sh), [2026 07 18 custom network volume mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [docker compose dev environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [.env](../docker/templates/multi-service-setup/.env.example), [Docker multi-service setup — project scaffold](../docker/templates/multi-service-setup/README.md), [compose](../docker/templates/multi-service-setup/compose.yaml) — _…and 4 more under `docker/`_
- **manifests** (1): [docker compose production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [2026 07 12 first custom docker image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [small app](../docker/dockerfiles/small-app.Dockerfile), [2026 07 10 first custom image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## Kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (2): [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md)
- **docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [2026 10 20 kustomize tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh), [bases vs remote resources](../kustomize/scripts/bases-vs-remote-resources.sh)
- **configs** (10): [2026 09 22 minimal kustomization with overlay](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml), [2026 07 08 minimal kustomization](../kustomize/configs/2026-07-08-minimal-kustomization.yaml), [small overlay](../kustomize/configs/small-overlay.yaml) — _…and 7 more under `kustomize/`_
- **manifests** (1): [2026 09 21 kustomize tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **notes** (3): [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)
- **docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [build and deploy chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [values file vs set flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [2026 07 15 first chart values](../helm/manifests/2026-07-15-first-chart-values.yaml), [2026 09 21 minimal service chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml)
- **charts** (4): [values prod](../helm/charts/sample-app/values-prod.yaml), [values dev](../helm/charts/sample-app/values-dev.yaml), [Chart](../helm/charts/sample-app/Chart.yaml) — _…and 1 more under `helm/`_

## Grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **notes** (3): [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md), [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md)
- **docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [build dashboard provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [2026 10 14 dashboard provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [security slo dashboard](../grafana/configs/security-slo-dashboard.json), [2026 09 19 first datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [2026 10 14 first grafana datasource query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [grafana datasource dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (2): [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md)
- **docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [2026 08 05 tetragon event collection pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh), [build tetragon file access tracing policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [build tetragon policy](../tetragon/scripts/build-tetragon-policy.sh)
- **configs** (4): [first tracing policy exec file](../tetragon/configs/first-tracing-policy-exec-file.yaml), [tetragon policy config for k8s runtime monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [2026 08 05 minimal network tracing policy](../tetragon/configs/2026-08-05-minimal-network-tracing-policy.yaml) — _…and 1 more under `tetragon/`_

## Git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **notes** (2): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md)
- **docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [2026 07 12 bump version](../git/scripts/2026-07-12-bump-version.sh), [2026 08 24 first repo stage log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [2026 07 10 local ci simulation](../git/scripts/2026-07-10-local-ci-simulation.sh) — _…and 1 more under `git/`_
- **configs** (1): [config strategy layered vs conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [2026 07 04 git rebase vs merge conflict patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## OpenTofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (3): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md)
- **docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [module registry publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [2026 09 21 minimal opentofu config with vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [2026 07 20 first open tofu config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl), [2026 09 10 minimal opentofu config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl)

## Gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (2): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md)
- **docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [2026 10 13 auditing git secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [build custom gitleaks ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [2026 09 26 run first gitleaks scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [gitleaks config](../gitleaks/configs/gitleaks-config.toml), [2026 10 07 detection rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## Linux · 7 files

- **notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md)
- **docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [health check and rollback](../linux/scripts/health-check-and-rollback.sh), [find large logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [2026 08 06 cron job configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## Prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **notes** (4): [prometheus — checking the metrics interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md) — _…and 1 more under `prometheus/`_
- **scripts** (1): [2026 10 25 query api python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [2026 10 25 minimal scrape config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## SonarQube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (2): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md)
- **scripts** (1): [2026 09 21 sonarqube scan setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [minimal project quality gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026 09 21 minimal quality gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [2026 07 16 first sonarscanner run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (2): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md)
- **scripts** (1): [2026 10 19 ran my first tfsec scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [2026 10 19 minimal tfsec scan config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [enforce s3 bucket encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (2): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md)
- **scripts** (1): [2026 10 15 first nuclei scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [2026 10 15 minimal scan template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

