# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## TruffleHog · 51 files

- **primer:** [0000 Primer Trufflehog](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (4): [Explore Cli](../trufflehog/notes/2026-07-27-explore-cli.md), [Install Trufflehog](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following Trufflehog Quickstart](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Docs** (4): [Trufflehog Secrets Database Migration Guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [Trufflehog Output Formats Json Sarif Csv](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [Trufflehog Integration Reference Secret Detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md)  _…and 1 more under `trufflehog/` — browse the folder._
- **Scripts** (3): [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **Configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **Snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **Templates** (28): [Trufflehog Config](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [Scan](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [Scan Ci](../trufflehog/templates/trufflehog-ci-integration/scripts/scan-ci.sh)  _…and 25 more under `trufflehog/` — browse the folder._
- **Manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **Dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **Notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## Checkov · 47 files

- **primer:** [0000 Primer Checkov](../checkov/notes/0000-primer-checkov.md)
- **Notes** (4): [Checkov Quickstart Trip Ups](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [Cli Vs Sdk Comparison](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scan Terraform Plan](../checkov/notes/2026-05-25-scan-terraform-plan.md)  _…and 1 more under `checkov/` — browse the folder._
- **Docs** (6): [Pre Commit Hook With Version Pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Multi Cloud Policy Management](../checkov/docs/multi-cloud-policy-management.md), [Checkov V3 Upgrade Checklist](../checkov/docs/checkov-v3-upgrade-checklist.md)  _…and 3 more under `checkov/` — browse the folder._
- **Scripts** (4): [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh), [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Configs** (4): [Main](../checkov/configs/public-bucket/main.tf), [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml)  _…and 1 more under `checkov/` — browse the folder._
- **Snippets** (4): [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh)  _…and 1 more under `checkov/` — browse the folder._
- **Templates** (16): [Example Caller Workflow](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [Restrict Ec2 Public Ip](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [No Public S3 Buckets](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml)  _…and 13 more under `checkov/` — browse the folder._
- **Manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **Notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb)  _…and 1 more under `checkov/` — browse the folder._
- **Policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## Syft · 44 files

- **primer:** [0000 Primer Syft](../syft/notes/0000-primer-syft.md)
- **Notes** (5): [First Image Sbom](../syft/notes/2026-10-27-first-image-sbom.md), [Sbom Format Comparison](../syft/notes/2026-05-30-sbom-format-comparison.md), [Syft Quickstart Trip Ups](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md)  _…and 2 more under `syft/` — browse the folder._
- **Docs** (8): [Syft Integration Reference](../syft/docs/syft-integration-reference.md), [Syft Format Migration Guide](../syft/docs/syft-format-migration-guide.md), [Sbom Output Formats Reference](../syft/docs/sbom-output-formats-reference.md)  _…and 5 more under `syft/` — browse the folder._
- **Scripts** (5): [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh)  _…and 2 more under `syft/` — browse the folder._
- **Configs** (1): [.Syft](../syft/configs/.syft.yaml)
- **Snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **Templates** (13): [Trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [Syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [Scan Workload Images](../syft/templates/syft-trivy-k8s-scan-scaffold/scripts/scan-workload-images.sh)  _…and 10 more under `syft/` — browse the folder._
- **Manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml)  _…and 1 more under `syft/` — browse the folder._
- **Dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **Notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb)  _…and 1 more under `syft/` — browse the folder._

## Trivy · 40 files

- **primer:** [0000 Primer Trivy](../trivy/notes/0000-primer-trivy.md)
- **Notes** (8): [Scanning Performance Optimization](../trivy/notes/scanning-performance-optimization.md), [Trivy First Image Scan](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Quickstart Trip Ups](../trivy/notes/2026-10-14-quickstart-trip-ups.md)  _…and 5 more under `trivy/` — browse the folder._
- **Docs** (6): [Trivy Integration Reference Container Scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy Database Migration Guide](../trivy/docs/trivy-database-migration-guide.md), [Sbom Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md)  _…and 3 more under `trivy/` — browse the folder._
- **Scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh), [Ignore Rules Pipeline](../trivy/scripts/ignore-rules-pipeline.sh)  _…and 3 more under `trivy/` — browse the folder._
- **Configs** (4): [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml), [Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml)  _…and 1 more under `trivy/` — browse the folder._
- **Snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): [Trivy](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Scan All](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh), [Readme](../trivy/templates/trivy-monorepo-scanner/README.md)  _…and 7 more under `trivy/` — browse the folder._
- **Manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **Dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **Notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## OPA · 35 files

- **primer:** [0000 Primer Opa](../opa/notes/0000-primer-opa.md)
- **Notes** (5): [Opa Install First Policy](../opa/notes/2026-10-27-opa-install-first-policy.md), [Install Opa First Policy Eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Opa Getting Started Trip Ups](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md)  _…and 2 more under `opa/` — browse the folder._
- **Docs** (4): [Wired Opa Admission Control](../opa/docs/wired-opa-admission-control.md), [Opa Policy Version Migration Patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating Opa With Policy As Code Governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md)  _…and 1 more under `opa/` — browse the folder._
- **Scripts** (2): [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh), [Export Audit Results](../opa/scripts/export-audit-results.sh)
- **Configs** (2): [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml)
- **Snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [My First Opa Policy Eval](../opa/snippets/my-first-opa-policy-eval.sh), [Enforce Image Registry Constraints](../opa/snippets/enforce-image-registry-constraints.rego)  _…and 5 more under `opa/` — browse the folder._
- **Templates** (8): [Test Policies](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [Require Read Only Root Filesystem](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [Enforce Image Registry](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego)  _…and 5 more under `opa/` — browse the folder._
- **Manifests** (5): [Gatekeeper Production Deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper Pod Security](../opa/manifests/gatekeeper-pod-security.yaml), [Constraints](../opa/manifests/constraints.yaml)  _…and 2 more under `opa/` — browse the folder._
- **Notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## Terraform · 35 files

- **primer:** [0000 Primer Terraform](../terraform/notes/0000-primer-terraform.md)
- **Notes** (3): [Install Terraform First Vm](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Explore Terraform](../terraform/notes/2026-07-15-explore-terraform.md), [0000 Primer Terraform](../terraform/notes/0000-primer-terraform.md)
- **Docs** (2): [Terraform Testing Patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform Module Composition](../terraform/docs/terraform-module-composition.md)
- **Scripts** (4): [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [Deploy](../terraform/scripts/2026-07-18-deploy.sh), [Cleanup](../terraform/scripts/2026-07-18-cleanup.sh)  _…and 1 more under `terraform/` — browse the folder._
- **Configs** (12): [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Small Module From Scratch](../terraform/configs/small-module-from-scratch.hcl), [Multi Environment Workspaces Variables](../terraform/configs/multi-environment-workspaces-variables.hcl)  _…and 9 more under `terraform/` — browse the folder._
- **Snippets** (1): [Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **Templates** (5): [Versions](../terraform/templates/module-registry-publish-consume/versions.tf), [Variables](../terraform/templates/module-registry-publish-consume/variables.tf), [Outputs](../terraform/templates/module-registry-publish-consume/outputs.tf)  _…and 2 more under `terraform/` — browse the folder._
- **Manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **Eventbridge-Lambda** (7): [Variables](../terraform/eventbridge-lambda/variables.tf), [Variables](../terraform/eventbridge-lambda/modules/lambda/variables.tf), [Outputs](../terraform/eventbridge-lambda/modules/lambda/outputs.tf)  _…and 4 more under `terraform/` — browse the folder._

## Ansible · 34 files

- **Notes** (3): [Roles Vs Tasks](../ansible/notes/roles-vs-tasks.md), [Followed Ansible Quickstart What Tripped Me Up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify Ansible Cve 2026 33228 Paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **Docs** (1): [Wired Ansible Infrastructure Workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **Scripts** (5): [Reusable Inventory Generator From Terraform Outputs For Ansible](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [Bootstrap](../ansible/scripts/bootstrap.sh), [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh)  _…and 2 more under `ansible/` — browse the folder._
- **Configs** (3): [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml), [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **Snippets** (1): [Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **Templates** (21): [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf), [Kustomization](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml)  _…and 18 more under `ansible/` — browse the folder._

## CodeQL · 32 files

- **primer:** [0000 Primer Codeql](../codeql/notes/0000-primer-codeql.md)
- **Notes** (5): [Install Codeql First Query](../codeql/notes/2026-10-27-install-codeql-first-query.md), [Install Codeql First Query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [Codeql Datalog Gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md)  _…and 2 more under `codeql/` — browse the folder._
- **Docs** (4): [Wired Custom Queries Into Ci](../codeql/docs/wired-custom-queries-into-ci.md), [Query Writing Patterns Dataflow Javascript Typescript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [Codeql Integration Reference](../codeql/docs/codeql-integration-reference.md)  _…and 1 more under `codeql/` — browse the folder._
- **Scripts** (2): [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **Configs** (2): [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **Snippets** (6): [My First Codeql Commands](../codeql/snippets/my-first-codeql-commands.sh), [Hardcoded Secret From Scratch](../codeql/snippets/hardcoded-secret-from-scratch.ql), [Hardcoded Creds Local Flow](../codeql/snippets/hardcoded-creds-local-flow.ql)  _…and 3 more under `codeql/` — browse the folder._
- **Templates** (7): [Custom Suite](../codeql/templates/custom-query-pack-ci-harness/suites/custom-suite.qls), [Test Pack](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [Hardcoded Credential Check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql)  _…and 4 more under `codeql/` — browse the folder._
- **Manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **Notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## ZAP · 31 files

- **primer:** [0000 Primer Zap](../zap/notes/0000-primer-zap.md)
- **Notes** (6): [Install Zap First Baseline Scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [Install Zap Baseline Scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [Spider Scan Test App](../zap/notes/2026-06-13-spider-scan-test-app.md)  _…and 3 more under `zap/` — browse the folder._
- **Docs** (5): [Zap Scan Configuration Migration Guide](../zap/docs/zap-scan-configuration-migration-guide.md), [Zap Integration Reference](../zap/docs/zap-integration-reference.md), [Zap Integration Patterns](../zap/docs/zap-integration-patterns.md)  _…and 2 more under `zap/` — browse the folder._
- **Scripts** (3): [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh)
- **Configs** (3): [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml), [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **Snippets** (4): [My First Zap Spider Scan](../zap/snippets/my-first-zap-spider-scan.sh), [My First Zap Baseline Scan](../zap/snippets/my-first-zap-baseline-scan.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh)  _…and 1 more under `zap/` — browse the folder._
- **Templates** (7): [Zap Automation Plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Run Zap Dast](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [Quick Scan](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml)  _…and 4 more under `zap/` — browse the folder._
- **Manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **Dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **Notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

## Snyk · 29 files

- **primer:** [0000 Primer Snyk](../snyk/notes/0000-primer-snyk.md)
- **Notes** (6): [Snyk Quickstart Tripped](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Explore Snyk Cli Commands](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [First Vulnerability Scan](../snyk/notes/2026-06-14-first-vulnerability-scan.md)  _…and 3 more under `snyk/` — browse the folder._
- **Docs** (4): [Vulnerability Prioritization Reachability Fix Prs License Compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [Snyk Security Policy Migration Patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Multi Project Ci Pipeline](../snyk/docs/multi-project-ci-pipeline.md)  _…and 1 more under `snyk/` — browse the folder._
- **Scripts** (2): [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **Configs** (3): [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **Snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **Templates** (10): [Scan Ruby](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [Scan Python](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [Scan Node](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-node.sh)  _…and 7 more under `snyk/` — browse the folder._
- **Manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **Dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **Notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## Argo CD · 28 files

- **primer:** [0000 Primer Argocd](../argocd/notes/0000-primer-argocd.md)
- **Notes** (6): [Quickstart Tripups](../argocd/notes/2026-08-12-quickstart-tripups.md), [Verify Readme Layout](../argocd/notes/2026-08-01-verify-readme-layout.md), [Verify Readme Layout](../argocd/notes/2026-07-31-verify-readme-layout.md)  _…and 3 more under `argocd/` — browse the folder._
- **Docs** (3): [Multi Environment Gitops Delivery](../argocd/docs/multi-environment-gitops-delivery.md), [Helm Kustomize Composition](../argocd/docs/helm-kustomize-composition.md), [Gitops Workflow Wiring](../argocd/docs/gitops-workflow-wiring.md)
- **Scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **Configs** (2): [Values Dev](../argocd/configs/2026-09-20-values-dev.yaml), [Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **Templates** (11): [Staging](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [Production](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [Development](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml)  _…and 8 more under `argocd/` — browse the folder._
- **Manifests** (5): [Helm Guestbook Application](../argocd/manifests/helm-guestbook-application.yaml), [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [Install](../argocd/manifests/2026-10-28-install.yaml)  _…and 2 more under `argocd/` — browse the folder._

## GitGuardian · 28 files

- **primer:** [0000 Primer Gitguardian](../gitguardian/notes/0000-primer-gitguardian.md)
- **Notes** (6): [Quickstart Trip Ups](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [Explore Interface](../gitguardian/notes/2026-10-14-explore-interface.md), [First Secrets Scan Repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md)  _…and 3 more under `gitguardian/` — browse the folder._
- **Docs** (4): [Monorepo Ci Per Team Exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [Gitguardian Secret Scanning Migration Patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [Gitguardian Incident Response Workflow](../gitguardian/docs/gitguardian-incident-response-workflow.md)  _…and 1 more under `gitguardian/` — browse the folder._
- **Scripts** (4): [Pre Commit Hook Ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [Gitguardian Api Integration](../gitguardian/scripts/gitguardian-api-integration.py), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh)  _…and 1 more under `gitguardian/` — browse the folder._
- **Configs** (3): [Policy Configuration](../gitguardian/configs/policy-configuration.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [.Ggshield](../gitguardian/configs/.ggshield.yaml)
- **Snippets** (2): [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **Templates** (8): [Scan Multi Repo](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [Aggregate Report](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/aggregate-report.sh), [Repos](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt)  _…and 5 more under `gitguardian/` — browse the folder._
- **Notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## Grype · 27 files

- **primer:** [0000 Primer Grype](../grype/notes/0000-primer-grype.md)
- **Notes** (5): [Explore Vulnerability Database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [First Grype Scan](../grype/notes/2026-06-08-first-grype-scan.md), [Grype Quickstart Trip Ups](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md)  _…and 2 more under `grype/` — browse the folder._
- **Docs** (3): [Vulnerability Management Pipeline Integration](../grype/docs/vulnerability-management-pipeline-integration.md), [Grype Vulnerability Reporting Migration Patterns](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype Syft Integration Guide](../grype/docs/grype-syft-integration-guide.md)
- **Scripts** (9): [Vuln Diff Two Images](../grype/scripts/vuln-diff-two-images.sh), [Minimal Grype Scan](../grype/scripts/minimal-grype-scan.sh), [Grype Vuln Pipeline](../grype/scripts/grype-vuln-pipeline.sh)  _…and 6 more under `grype/` — browse the folder._
- **Configs** (2): [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **Snippets** (3): [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **Manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **Dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **Notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## Falco · 25 files

- **primer:** [0000 Primer Falco](../falco/notes/0000-primer-falco.md)
- **Notes** (6): [Follow Official Falco Quickstart](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [Install Falco First Event](../falco/notes/2026-10-15-install-falco-first-event.md), [Explore Falco Cli Rules Events Output](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md)  _…and 3 more under `falco/` — browse the folder._
- **Docs** (4): [Tuned Falco Rules Noise Reduction](../falco/docs/tuned-falco-rules-noise-reduction.md), [Syscall Vs Tracepoint Rules](../falco/docs/syscall-vs-tracepoint-rules.md), [Runtime Security Monitoring Integration](../falco/docs/runtime-security-monitoring-integration.md)  _…and 1 more under `falco/` — browse the folder._
- **Scripts** (3): [Tried Falco K8S Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Tried Falco K8S Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh)
- **Configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **Templates** (4): [Test Rules](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [Custom Rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [Override Example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml)  _…and 1 more under `falco/` — browse the folder._
- **Manifests** (1): [Falco K8S Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **Notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## Semgrep · 25 files

- **primer:** [0000 Primer Semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **Notes** (3): [Install Semgrep Pitfalls](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [Install Semgrep](../semgrep/notes/2026-05-25-install-semgrep.md), [0000 Primer Semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **Docs** (8): [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md), [Semgrep Rule Writing Reference](../semgrep/docs/semgrep-rule-writing-reference.md), [Semgrep Rule Performance Optimization](../semgrep/docs/semgrep-rule-performance-optimization.md)  _…and 5 more under `semgrep/` — browse the folder._
- **Scripts** (3): [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh), [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **Configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **Snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **Manifests** (3): [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml), [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **Dockerfiles** (2): [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **Notebooks** (3): [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## GitHub Actions · 22 files

- **primer:** [0000 Primer Github Actions](../github-actions/notes/0000-primer-github-actions.md)
- **Notes** (7): [Followed Quickstart](../github-actions/notes/2026-10-20-followed-quickstart.md), [Run First Workflow](../github-actions/notes/2026-10-14-run-first-workflow.md), [Quickstart Tripped Me Up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md)  _…and 4 more under `github-actions/` — browse the folder._
- **Docs** (1): [How I Wired Github Actions Into My Ci Workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **Scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **Configs** (8): [Sample App Ci](../github-actions/configs/sample-app-ci.yml), [Reusable Deployment Workflow](../github-actions/configs/reusable-deployment-workflow.yaml), [Minimal Ci](../github-actions/configs/2026-10-20-minimal-ci.yaml)  _…and 5 more under `github-actions/` — browse the folder._
- **Snippets** (3): [Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **Manifests** (2): [What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## Terrascan · 22 files

- **primer:** [0000 Primer Terrascan](../terrascan/notes/0000-primer-terrascan.md)
- **Notes** (5): [Terrascan Getting Started Trip Ups](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [Terrascan Getting Started Trip Ups](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [Install Terrascan Tiny Tf](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md)  _…and 2 more under `terrascan/` — browse the folder._
- **Docs** (3): [Terrascan Vs Checkov Terraform Iac Scanning](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan Scan Configuration Migration Patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Iac Pipeline Integration](../terrascan/docs/iac-pipeline-integration.md)
- **Scripts** (2): [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **Configs** (2): [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml)
- **Snippets** (2): [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf), [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf)
- **Templates** (6): [Run Scan](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [Require Encryption](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [Block Public S3 Buckets](../terrascan/templates/scanning-pipeline-scaffold/policies/block-public-s3-buckets.rego)  _…and 3 more under `terrascan/` — browse the folder._
- **Manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **Notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## Vault · 21 files

- **primer:** [0000 Primer Vault](../vault/notes/0000-primer-vault.md)
- **Notes** (4): [Install Vault First Command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault Getting Started Trip Ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Install Vault And Explore Cli](../vault/notes/2026-06-05-install-vault-and-explore-cli.md)  _…and 1 more under `vault/` — browse the folder._
- **Docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent Auto Auth Kubernetes](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault Dev Server](../vault/docs/configuring-vault-dev-server.md)
- **Scripts** (4): [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh), [Vault Kv Crud](../vault/scripts/vault-kv-crud.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh)  _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl), [Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **Snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **Manifests** (2): [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml)
- **Dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **Notebooks** (2): [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## Cosign · 20 files

- **primer:** [0000 Primer Cosign](../cosign/notes/0000-primer-cosign.md)
- **Notes** (5): [Install Cosign First Signing Command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [Cosign Getting Started Trip Ups](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign Generate First Keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md)  _…and 2 more under `cosign/` — browse the folder._
- **Docs** (4): [Keyless Signing Patterns](../cosign/docs/keyless-signing-patterns.md), [Key Rotation And Migration Patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [Cosign Verification Patterns](../cosign/docs/cosign-verification-patterns.md)  _…and 1 more under `cosign/` — browse the folder._
- **Scripts** (3): [Verify Signed Image](../cosign/scripts/verify-signed-image.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **Configs** (2): [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml), [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **Snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **Manifests** (2): [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml), [Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **Dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **Notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## Kubernetes · 20 files

- **primer:** [0000 Primer Kubernetes](../kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (4): [Quickstart Followup](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Cluster Resources](../kubernetes/notes/2026-10-14-cluster-resources.md), [Explore Kubernetes](../kubernetes/notes/2026-07-15-explore-kubernetes.md)  _…and 1 more under `kubernetes/` — browse the folder._
- **Docs** (2): [Rbac Design Patterns For Multi Tenant Clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [Cluster Workflow Wiring](../kubernetes/docs/cluster-workflow-wiring.md)
- **Scripts** (2): [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **Configs** (3): [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **Templates** (5): [Ingress Class](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [Storage Class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [Calico Installation](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml)  _…and 2 more under `kubernetes/` — browse the folder._
- **Manifests** (4): [Small Deployment From Scratch](../kubernetes/manifests/small-deployment-from-scratch.yaml), [Kustomize Overlays](../kubernetes/manifests/kustomize-overlays.yaml), [First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml)  _…and 1 more under `kubernetes/` — browse the folder._

## DefectDojo · 19 files

- **primer:** [0000 Primer Defectdojo](../defectdojo/notes/0000-primer-defectdojo.md)
- **Notes** (4): [Followed Defectdojo Quickstart What Tripped Me Up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Quickstart Tripups](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [Explore Defectdojo Ui](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md)  _…and 1 more under `defectdojo/` — browse the folder._
- **Docs** (2): [How I Wired Defectdojo Into My Triage Workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [Defectdojo Scan Tool Ingestion End To End](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **Scripts** (3): [Product Scan Import](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **Configs** (2): [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml), [Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **Snippets** (2): [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **Templates** (6): [Setup Product Engagement](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [Import Scan](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py), [Docker Compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml)  _…and 3 more under `defectdojo/` — browse the folder._

## Dependabot · 19 files

- **primer:** [0000 Primer Dependabot](../dependabot/notes/0000-primer-dependabot.md)
- **Notes** (7): [Dependabot Alerts Security Updates](../dependabot/notes/dependabot-alerts-security-updates.md), [Dependabot Custom Registry Tutorial](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [Enabling Dependabot Alerts Security Updates](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md)  _…and 4 more under `dependabot/` — browse the folder._
- **Docs** (4): [Wired Dependabot Version Control Workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot Version Control Workflow Integration](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Dependabot Security Update Auto Merge](../dependabot/docs/dependabot-security-update-auto-merge.md)  _…and 1 more under `dependabot/` — browse the folder._
- **Scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **Configs** (5): [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml), [Monorepo Ecosystem Schedules Reviewers](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [Dependabot Configuration Template](../dependabot/configs/dependabot-configuration-template.yaml)  _…and 2 more under `dependabot/` — browse the folder._
- **Notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## Docker · 19 files

- **primer:** [0000 Primer Docker](../docker/notes/0000-primer-docker.md)
- **Notes** (2): [Explore Docker Cli](../docker/notes/2026-07-12-explore-docker-cli.md), [0000 Primer Docker](../docker/notes/0000-primer-docker.md)
- **Docs** (2): [Dockerfile Optimization Patterns](../docker/docs/dockerfile-optimization-patterns.md), [Cicd End To End](../docker/docs/cicd-end-to-end.md)
- **Scripts** (3): [Reusable Build](../docker/scripts/reusable-build.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **Configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **Templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [Dockerfile](../docker/templates/multi-service-setup/web/Dockerfile), [Compose](../docker/templates/multi-service-setup/compose.yaml)  _…and 4 more under `docker/` — browse the folder._
- **Manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **Dockerfiles** (3): [Small App](../docker/dockerfiles/small-app.Dockerfile), [First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## Kustomize · 17 files

- **primer:** [0000 Primer Kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **Notes** (3): [Kustomize Quickstart Tripped Me Up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Install Kustomize First Overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [0000 Primer Kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **Docs** (1): [How I Wired Kustomize Into My Manifest Workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **Scripts** (2): [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh), [Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **Configs** (10): [Small Overlay](../kustomize/configs/small-overlay.yaml), [Patch Deployment](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [Kustomization](../kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml)  _…and 7 more under `kustomize/` — browse the folder._
- **Manifests** (1): [Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Helm · 13 files

- **primer:** [0000 Primer Helm](../helm/notes/0000-primer-helm.md)
- **Notes** (4): [Followed Quickstart](../helm/notes/2026-10-20-followed-quickstart.md), [Quickstart Tripped Me Up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Explore Helm Charts Releases Values Repos](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)  _…and 1 more under `helm/` — browse the folder._
- **Docs** (1): [How I Wired Helm Into My Release Workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **Scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **Configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **Manifests** (2): [Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **Charts** (4): [Values](../helm/charts/sample-app/values.yaml), [Values Prod](../helm/charts/sample-app/values-prod.yaml), [Values Dev](../helm/charts/sample-app/values-dev.yaml)  _…and 1 more under `helm/` — browse the folder._

## Grafana · 11 files

- **primer:** [0000 Primer Grafana](../grafana/notes/0000-primer-grafana.md)
- **Notes** (4): [Grafana Quickstart Trip Ups](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [Explore Grafana Dashboard Ui](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [First Dashboard Browser](../grafana/notes/2026-09-19-first-dashboard-browser.md)  _…and 1 more under `grafana/` — browse the folder._
- **Docs** (1): [Grafana Alerting Routing Templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **Scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **Configs** (3): [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **Snippets** (1): [First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **Manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Tetragon · 11 files

- **primer:** [0000 Primer Tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **Notes** (3): [Tetragon Observability Tutorial](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Install Tetragon Docker First Events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [0000 Primer Tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **Docs** (1): [Runtime Security Workflow](../tetragon/docs/runtime-security-workflow.md)
- **Scripts** (3): [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh), [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **Configs** (4): [Tetragon Policy Config For K8S Runtime Monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Policy Approaches Comparison](../tetragon/configs/policy-approaches-comparison.yaml), [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml)  _…and 1 more under `tetragon/` — browse the folder._

## Git · 10 files

- **primer:** [0000 Primer Git](../git/notes/0000-primer-git.md)
- **Notes** (3): [Install Git Identity First Commit](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Git Branching Merge Confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [0000 Primer Git](../git/notes/0000-primer-git.md)
- **Docs** (1): [How I Wired Git Into My Version Control Workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **Scripts** (4): [Git Automation](../git/scripts/git-automation.sh), [First Repo Stage Log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [Bump Version](../git/scripts/2026-07-12-bump-version.sh)  _…and 1 more under `git/` — browse the folder._
- **Configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **Snippets** (1): [Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## OpenTofu · 10 files

- **primer:** [0000 Primer Opentofu](../opentofu/notes/0000-primer-opentofu.md)
- **Notes** (4): [Follow Opentofu Test Quickstart](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow Open Tofu Quickstart](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore Open Tofu](../opentofu/notes/2026-07-20-explore-open-tofu.md)  _…and 1 more under `opentofu/` — browse the folder._
- **Docs** (2): [Open Tofu Vs Terraform Migration Decision Matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I Wired Opentofu Into My Iac Workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **Scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **Configs** (3): [Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## Gitleaks · 9 files

- **primer:** [0000 Primer Gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **Notes** (3): [Quickstart Trip Ups](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [First Secret Scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [0000 Primer Gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **Docs** (1): [Integrating Gitleaks Pre Commit Ci](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **Scripts** (3): [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **Configs** (2): [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml), [Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## Linux · 7 files

- **Notes** (3): [Explore Linux Environment](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux Shell Scripting Tutorial Confusions](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux Vm Terminal First Commands](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **Docs** (1): [System Administration Runbook](../linux/docs/system-administration-runbook.md)
- **Scripts** (2): [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **Configs** (1): [Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## Prometheus · 7 files

- **primer:** [0000 Primer Prometheus](../prometheus/notes/0000-primer-prometheus.md)
- **Notes** (5): [Followed Quickstart](../prometheus/notes/2026-10-25-followed-quickstart.md), [Observability Primer Dedup](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [First Query Log](../prometheus/notes/2026-10-14-first-query-log.md)  _…and 2 more under `prometheus/` — browse the folder._
- **Scripts** (1): [Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **Snippets** (1): [Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## SonarQube · 7 files

- **primer:** [0000 Primer Sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **Notes** (3): [Follow Sonarqube Quickstart](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Explore Sonarqube Quality Gates Profiles](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [0000 Primer Sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **Scripts** (1): [Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **Configs** (2): [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **Snippets** (1): [First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## tfsec · 6 files

- **primer:** [0000 Primer Tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **Notes** (3): [Followed Tfsec Quickstart What Tripped Me Up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First Tfsec Scan](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [0000 Primer Tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **Scripts** (1): [Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **Configs** (1): [Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **Snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Nuclei · 5 files

- **primer:** [0000 Primer Nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **Notes** (3): [Nuclei Quickstart Trip Ups](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [First Template Scan Attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [0000 Primer Nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **Scripts** (1): [First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **Configs** (1): [Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)
