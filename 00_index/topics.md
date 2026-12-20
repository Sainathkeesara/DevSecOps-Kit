# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## trufflehog · 51 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (4): [Explore the TruffleHog CLI — what's there](../trufflehog/notes/2026-07-27-explore-cli.md), [Installing TruffleHog and scanning a local repo](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following the TruffleHog quickstart — what tripped me up](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md) — _…and 1 more under `trufflehog/`_
- **docs** (4): [Trufflehog secrets database migration guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [TruffleHog output format reference — JSON, SARIF, and CSV for CI ingestion](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [TruffleHog integration reference for secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md) — _…and 1 more under `trufflehog/`_
- **scripts** (3): [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [2026 10 14 First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **templates** (28): [Trufflehog Config](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [Scan](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [Scan Ci](../trufflehog/templates/trufflehog-ci-integration/scripts/scan-ci.sh) — _…and 25 more under `trufflehog/`_
- **manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **notes** (4): [2026-05-27: Following the official Checkov quickstart — what tripped me up](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26: CLI vs SDK scanning with Checkov](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scanning a Terraform plan with Checkov](../checkov/notes/2026-05-25-scan-terraform-plan.md) — _…and 1 more under `checkov/`_
- **docs** (6): [Checkov pre-commit hook with version pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Checkov multi-cloud IaC policy management: AWS, Azure, and GCP drift detection patterns](../checkov/docs/multi-cloud-policy-management.md), [Checkov major-version upgrade checklist](../checkov/docs/checkov-v3-upgrade-checklist.md) — _…and 3 more under `checkov/`_
- **scripts** (4): [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh), [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh) — _…and 1 more under `checkov/`_
- **configs** (4): [Main](../checkov/configs/public-bucket/main.tf), [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml) — _…and 1 more under `checkov/`_
- **snippets** (4): [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh) — _…and 1 more under `checkov/`_
- **templates** (16): [Example Caller Workflow](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [Restrict Ec2 Public Ip](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [No Public S3 Buckets](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml) — _…and 13 more under `checkov/`_
- **manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb) — _…and 1 more under `checkov/`_
- **policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **notes** (5): [Syft: install and generate my first SBOM from a container image](../syft/notes/2026-10-27-first-image-sbom.md), [Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats](../syft/notes/2026-05-30-sbom-format-comparison.md), [Following the official Syft quickstart — what tripped me up](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 2 more under `syft/`_
- **docs** (8): [Syft integration reference for SBOM generation](../syft/docs/syft-integration-reference.md), [Syft format migration guide](../syft/docs/syft-format-migration-guide.md), [Syft SBOM output formats reference](../syft/docs/sbom-output-formats-reference.md) — _…and 5 more under `syft/`_
- **scripts** (5): [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh) — _…and 2 more under `syft/`_
- **configs** (1): [.Syft](../syft/configs/.syft.yaml)
- **snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [2026 10 27 Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [2026 10 14 First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **templates** (13): [Trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [Syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [Scan Workload Images](../syft/templates/syft-trivy-k8s-scan-scaffold/scripts/scan-workload-images.sh) — _…and 10 more under `syft/`_
- **manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml) — _…and 1 more under `syft/`_
- **dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 1 more under `syft/`_

## trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **notes** (8): [Trivy scanning performance optimization — cache strategies and parallel execution](../trivy/notes/scanning-performance-optimization.md), [Trivy first image scan — what tripped me up](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Following the trivy quickstart — what tripped me up](../trivy/notes/2026-10-14-quickstart-trip-ups.md) — _…and 5 more under `trivy/`_
- **docs** (6): [Trivy integration reference for container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy database migration guide](../trivy/docs/trivy-database-migration-guide.md), [Trivy SBOM Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md) — _…and 3 more under `trivy/`_
- **scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh), [Ignore Rules Pipeline](../trivy/scripts/ignore-rules-pipeline.sh) — _…and 3 more under `trivy/`_
- **configs** (4): [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml), [2026 10 19 Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml) — _…and 1 more under `trivy/`_
- **snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [Trivy](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [Scan All](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh), [Trivy Monorepo Scanner](../trivy/templates/trivy-monorepo-scanner/README.md) — _…and 7 more under `trivy/`_
- **manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## terraform · 35 files

- **primer:** [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **notes** (3): [Terraform — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Exploring Terraform — state, providers, variables, and modules](../terraform/notes/2026-07-15-explore-terraform.md), [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
- **docs** (2): [Terraform testing: unit, contract, and integration patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform module composition patterns](../terraform/docs/terraform-module-composition.md)
- **scripts** (4): [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [2026 07 18 Deploy](../terraform/scripts/2026-07-18-deploy.sh), [2026 07 18 Cleanup](../terraform/scripts/2026-07-18-cleanup.sh) — _…and 1 more under `terraform/`_
- **configs** (12): [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Small Module From Scratch](../terraform/configs/small-module-from-scratch.hcl), [Multi Environment Workspaces Variables](../terraform/configs/multi-environment-workspaces-variables.hcl) — _…and 9 more under `terraform/`_
- **snippets** (1): [2026 07 20 Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [Versions](../terraform/templates/module-registry-publish-consume/versions.tf), [Variables](../terraform/templates/module-registry-publish-consume/variables.tf), [Outputs](../terraform/templates/module-registry-publish-consume/outputs.tf) — _…and 2 more under `terraform/`_
- **manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## opa · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **notes** (5): [OPA — quick primer (my first hands-on steps)](../opa/notes/2026-10-27-opa-install-first-policy.md), [OPA — install and first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Following the OPA getting-started tutorial — what tripped me up](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 2 more under `opa/`_
- **docs** (4): [How I wired OPA into admission control](../opa/docs/wired-opa-admission-control.md), [OPA policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating OPA with policy-as-code governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) — _…and 1 more under `opa/`_
- **scripts** (2): [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh), [Export Audit Results](../opa/scripts/export-audit-results.sh)
- **configs** (2): [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [My First Opa Policy Eval](../opa/snippets/my-first-opa-policy-eval.sh), [Enforce Image Registry Constraints](../opa/snippets/enforce-image-registry-constraints.rego) — _…and 5 more under `opa/`_
- **templates** (8): [Test Policies](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [Require Read Only Root Filesystem](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [Enforce Image Registry](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego) — _…and 5 more under `opa/`_
- **manifests** (5): [Gatekeeper Production Deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper Pod Security](../opa/manifests/gatekeeper-pod-security.yaml), [Constraints](../opa/manifests/constraints.yaml) — _…and 2 more under `opa/`_
- **notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## ansible · 34 files

- **notes** (3): [Roles vs tasks in Ansible — comparing two structural approaches](../ansible/notes/roles-vs-tasks.md), [Followed the official Ansible quickstart — what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify ansible-002: CVE runbook script paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [Reusable Inventory Generator From Terraform Outputs For Ansible](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [Bootstrap](../ansible/scripts/bootstrap.sh), [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh) — _…and 2 more under `ansible/`_
- **configs** (3): [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml), [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [2026 09 15 Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **snippets** (1): [2026 08 25 Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [Main](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf), [Kustomization](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml) — _…and 18 more under `ansible/`_

## codeql · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **notes** (5): [CodeQL CLI: install and first query on a sample repo](../codeql/notes/2026-10-27-install-codeql-first-query.md), [Install CodeQL CLI and run my first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [CodeQL QL language tutorial: Datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md) — _…and 2 more under `codeql/`_
- **docs** (4): [How I wired CodeQL custom queries into a GitHub Actions CI pipeline](../codeql/docs/wired-custom-queries-into-ci.md), [CodeQL query writing patterns — data flow analysis for JavaScript/TypeScript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [CodeQL integration reference for security analysis](../codeql/docs/codeql-integration-reference.md) — _…and 1 more under `codeql/`_
- **scripts** (2): [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [My First Codeql Commands](../codeql/snippets/my-first-codeql-commands.sh), [Hardcoded Secret From Scratch](../codeql/snippets/hardcoded-secret-from-scratch.ql), [Hardcoded Creds Local Flow](../codeql/snippets/hardcoded-creds-local-flow.ql) — _…and 3 more under `codeql/`_
- **templates** (7): [Custom Suite](../codeql/templates/custom-query-pack-ci-harness/suites/custom-suite.qls), [Test Pack](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [Hardcoded Credential Check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql) — _…and 4 more under `codeql/`_
- **manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## zap · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **notes** (6): [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [Install OWASP ZAP and launch my first baseline scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [Spider scanning with ZAP against a test app](../zap/notes/2026-06-13-spider-scan-test-app.md) — _…and 3 more under `zap/`_
- **docs** (5): [ZAP scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [ZAP integration reference for application security testing](../zap/docs/zap-integration-reference.md), [ZAP integration patterns for web app security testing](../zap/docs/zap-integration-patterns.md) — _…and 2 more under `zap/`_
- **scripts** (3): [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh)
- **configs** (3): [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml), [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **snippets** (4): [My First Zap Spider Scan](../zap/snippets/my-first-zap-spider-scan.sh), [My First Zap Baseline Scan](../zap/snippets/my-first-zap-baseline-scan.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh) — _…and 1 more under `zap/`_
- **templates** (7): [Zap Automation Plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [Run Zap Dast](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [Quick Scan](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml) — _…and 4 more under `zap/`_
- **manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

## snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **notes** (6): [Snyk — quickstart and what tripped me up](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Exploring the Snyk CLI — what commands are there](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Run my first vulnerability scan with Snyk](../snyk/notes/2026-06-14-first-vulnerability-scan.md) — _…and 3 more under `snyk/`_
- **docs** (4): [Snyk vulnerability prioritization — reachability, Fix PRs, and license compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [Snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Multi-project Snyk CI pipeline with per-service monitoring](../snyk/docs/multi-project-ci-pipeline.md) — _…and 1 more under `snyk/`_
- **scripts** (2): [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [2026 10 20 First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [Scan Ruby](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [Scan Python](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [Scan Node](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-node.sh) — _…and 7 more under `snyk/`_
- **manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## gitguardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (6): [GitGuardian quickstart — what tripped me up](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [Poking around the gitguardian interface](../gitguardian/notes/2026-10-14-explore-interface.md), [Run my first secrets scan on a repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md) — _…and 3 more under `gitguardian/`_
- **docs** (4): [How I wired GitGuardian into a monorepo CI and configured per-team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [GitGuardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [GitGuardian incident response workflow — alert triage to remediation](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 1 more under `gitguardian/`_
- **scripts** (4): [Pre Commit Hook Ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [Gitguardian Api Integration](../gitguardian/scripts/gitguardian-api-integration.py), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh) — _…and 1 more under `gitguardian/`_
- **configs** (3): [Policy Configuration](../gitguardian/configs/policy-configuration.yaml), [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [.Ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **templates** (8): [Scan Multi Repo](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [Aggregate Report](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/aggregate-report.sh), [Repos](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt) — _…and 5 more under `gitguardian/`_
- **notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## argocd · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **notes** (6): [Following the official ArgoCD quickstart — what tripped me up](../argocd/notes/2026-08-12-quickstart-tripups.md), [argocd/ root folder — README Layout recheck](../argocd/notes/2026-08-01-verify-readme-layout.md), [argocd/ README Layout — verification check](../argocd/notes/2026-07-31-verify-readme-layout.md) — _…and 3 more under `argocd/`_
- **docs** (3): [How I wired ArgoCD into a multi-environment GitOps delivery workflow](../argocd/docs/multi-environment-gitops-delivery.md), [Helm + Kustomize composition in ArgoCD](../argocd/docs/helm-kustomize-composition.md), [How I wired ArgoCD into my GitOps workflow](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [2026 09 20 Values Dev](../argocd/configs/2026-09-20-values-dev.yaml), [2026 08 17 Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **templates** (11): [Staging](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [Production](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [Development](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml) — _…and 8 more under `argocd/`_
- **manifests** (5): [Helm Guestbook Application](../argocd/manifests/helm-guestbook-application.yaml), [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026 10 28 Install](../argocd/manifests/2026-10-28-install.yaml) — _…and 2 more under `argocd/`_

## grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **notes** (5): [Poking at the grype vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [Installed Grype and ran my first vulnerability scan](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04 — Following the Grype quickstart (what broke and what worked)](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md) — _…and 2 more under `grype/`_
- **docs** (3): [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/vulnerability-management-pipeline-integration.md), [Release-neutral by design: this page makes no version-, schema-, or](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype + Syft integration guide for container image SBOM workflows](../grype/docs/grype-syft-integration-guide.md)
- **scripts** (9): [Vuln Diff Two Images](../grype/scripts/vuln-diff-two-images.sh), [Minimal Grype Scan](../grype/scripts/minimal-grype-scan.sh), [Grype Vuln Pipeline](../grype/scripts/grype-vuln-pipeline.sh) — _…and 6 more under `grype/`_
- **configs** (2): [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh), [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [2026 10 27 Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **notes** (6): [Falco quickstart — what tripped me up](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [Installing Falco and waiting for my first event](../falco/notes/2026-10-15-install-falco-first-event.md), [Exploring the Falco CLI — list rules, capture events, and inspect output formats](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md) — _…and 3 more under `falco/`_
- **docs** (4): [How I tuned Falco rules to reduce noisy alerts](../falco/docs/tuned-falco-rules-noise-reduction.md), [Falco Syscall vs Tracepoint Rules — Understanding the Differences for Container Behavior Monitoring](../falco/docs/syscall-vs-tracepoint-rules.md), [Falco runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md) — _…and 1 more under `falco/`_
- **scripts** (3): [Tried Falco K8S Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Tried Falco K8S Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh)
- **configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [2026 10 03 Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml) — _…and 1 more under `falco/`_
- **snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [Test Rules](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [Custom Rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [Override Example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml) — _…and 1 more under `falco/`_
- **manifests** (1): [Falco K8S Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (3): [2026-05-26: Installing Semgrep — what tripped me up](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25: Installing Semgrep and running my first SAST scan](../semgrep/notes/2026-05-25-install-semgrep.md), [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **docs** (8): [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md), [Semgrep Rule Writing Reference: From Pattern to Metavariable](../semgrep/docs/semgrep-rule-writing-reference.md), [Semgrep Rule Performance Optimization — Combining Patterns for Efficient Scanning](../semgrep/docs/semgrep-rule-performance-optimization.md) — _…and 5 more under `semgrep/`_
- **scripts** (3): [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh), [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml), [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **dockerfiles** (2): [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (5): [Following the Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [Terrascan getting-started tutorial — what tripped me up](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [Tried installing Terrascan and scanning a tiny Terraform file today](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md) — _…and 2 more under `terrascan/`_
- **docs** (3): [Terrascan vs Checkov: comparing IaC scanning for Terraform](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Integrating Terrascan with infrastructure as code pipelines](../terrascan/docs/iac-pipeline-integration.md)
- **scripts** (2): [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml)
- **snippets** (2): [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf), [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf)
- **templates** (6): [Run Scan](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [Require Encryption](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [Block Public S3 Buckets](../terrascan/templates/scanning-pipeline-scaffold/policies/block-public-s3-buckets.rego) — _…and 3 more under `terrascan/`_
- **manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## github-actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (7): [GitHub Actions — followed the quickstart, what tripped me up](../github-actions/notes/2026-10-20-followed-quickstart.md), [GitHub Actions — run my first workflow and record what happened](../github-actions/notes/2026-10-14-run-first-workflow.md), [GitHub Actions quickstart — what tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — _…and 4 more under `github-actions/`_
- **docs** (1): [How I wired GitHub Actions into my CI workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [Sample App Ci](../github-actions/configs/sample-app-ci.yml), [Reusable Deployment Workflow](../github-actions/configs/reusable-deployment-workflow.yaml), [2026 10 20 Minimal Ci](../github-actions/configs/2026-10-20-minimal-ci.yaml) — _…and 5 more under `github-actions/`_
- **snippets** (3): [2026 10 14 Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [2026 08 26 First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026 08 26 Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **manifests** (2): [2026 08 04 What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026 08 04 Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **notes** (4): [Install HashiCorp Vault and run my first command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault getting-started tutorial — my trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [Installing Vault and poking around the CLI](../vault/notes/2026-06-05-install-vault-and-explore-cli.md) — _…and 1 more under `vault/`_
- **docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent auto-auth with Kubernetes service accounts](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault's dev server — what I learned](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh), [Vault Kv Crud](../vault/scripts/vault-kv-crud.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 1 more under `vault/`_
- **configs** (3): [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl), [2026 09 04 Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [2026 06 26 Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [2026 08 30 First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **manifests** (2): [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml)
- **dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **notes** (5): [Cosign — install and my first signing command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [Following the Cosign getting-started tutorial — what tripped me up](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign and generate my first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md) — _…and 2 more under `cosign/`_
- **docs** (4): [Integrating Fulcio and Rekor for keyless signing in production](../cosign/docs/keyless-signing-patterns.md), [Cosign key rotation and migration patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [Cosign verification patterns — policy-based verification with custom OCI rules](../cosign/docs/cosign-verification-patterns.md) — _…and 1 more under `cosign/`_
- **scripts** (3): [Verify Signed Image](../cosign/scripts/verify-signed-image.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml), [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml), [2026 07 10 Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (4): [Following the Kubernetes quickstart — what tripped me up](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Poking at the cluster — what resources are even here](../kubernetes/notes/2026-10-14-cluster-resources.md), [Exploring Kubernetes — pods, deployments, services, namespaces](../kubernetes/notes/2026-07-15-explore-kubernetes.md) — _…and 1 more under `kubernetes/`_
- **docs** (2): [RBAC design patterns for multi-tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [How I wired Kubernetes into my cluster workflow](../kubernetes/docs/cluster-workflow-wiring.md)
- **scripts** (2): [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [2026 10 20 Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **configs** (3): [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [2026 10 20 Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [2026 10 14 Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **templates** (5): [Ingress Class](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [Storage Class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [Calico Installation](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml) — _…and 2 more under `kubernetes/`_
- **manifests** (4): [Small Deployment From Scratch](../kubernetes/manifests/small-deployment-from-scratch.yaml), [Kustomize Overlays](../kubernetes/manifests/kustomize-overlays.yaml), [2026 09 10 First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml) — _…and 1 more under `kubernetes/`_

## docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **notes** (2): [Explore the Docker CLI](../docker/notes/2026-07-12-explore-docker-cli.md), [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **docs** (2): [Dockerfile optimization patterns for CI](../docker/docs/dockerfile-optimization-patterns.md), [Docker integration: CI/CD end-to-end](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [Reusable Build](../docker/scripts/reusable-build.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [2026 07 18 Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [Index](../docker/templates/multi-service-setup/web/index.html), [Dockerfile](../docker/templates/multi-service-setup/web/Dockerfile), [Compose](../docker/templates/multi-service-setup/compose.yaml) — _…and 4 more under `docker/`_
- **manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [Small App](../docker/dockerfiles/small-app.Dockerfile), [2026 07 12 First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [2026 07 10 First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## defectdojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (4): [DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Following the DefectDojo quickstart — what tripped me up](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [Exploring the DefectDojo UI](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md) — _…and 1 more under `defectdojo/`_
- **docs** (2): [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [DefectDojo scan-tool ingestion: end-to-end integration](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [Product Scan Import](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [2026 09 20 Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml), [2026 09 21 Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **snippets** (2): [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [2026 10 19 Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **templates** (6): [Setup Product Engagement](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [Import Scan](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py), [Docker Compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml) — _…and 3 more under `defectdojo/`_

## dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (7): [Enabling Dependabot alerts and security updates — what tripped me up](../dependabot/notes/dependabot-alerts-security-updates.md), [Setting up Dependabot with a private package registry — what tripped me up](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [Enabling Dependabot alerts and security updates — what I learned](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md) — _…and 4 more under `dependabot/`_
- **docs** (4): [How I wired Dependabot into my version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot integration with version control workflows](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Dependabot security update workflow — auto-merge strategy for patch versions](../dependabot/docs/dependabot-security-update-auto-merge.md) — _…and 1 more under `dependabot/`_
- **scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [2026 08 04 Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **configs** (5): [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml), [Monorepo Ecosystem Schedules Reviewers](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [Dependabot Configuration Template](../dependabot/configs/dependabot-configuration-template.yaml) — _…and 2 more under `dependabot/`_
- **notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (3): [Followed the official Kustomize quickstart — what tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [Install Kustomize and create my first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **docs** (1): [How I wired Kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh), [2026 10 20 Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **configs** (10): [Small Overlay](../kustomize/configs/small-overlay.yaml), [Patch Deployment](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [Kustomization](../kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml) — _…and 7 more under `kustomize/`_
- **manifests** (1): [2026 09 21 Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **notes** (4): [Helm — followed the quickstart, what tripped me up](../helm/notes/2026-10-20-followed-quickstart.md), [Helm quickstart — what tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Exploring Helm — charts, releases, values, and repositories](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md) — _…and 1 more under `helm/`_
- **docs** (1): [How I wired Helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [2026 09 21 Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [2026 07 15 First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **charts** (4): [Values](../helm/charts/sample-app/values.yaml), [Values Prod](../helm/charts/sample-app/values-prod.yaml), [Values Dev](../helm/charts/sample-app/values-dev.yaml) — _…and 1 more under `helm/`_

## grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **notes** (4): [Grafana quickstart — what tripped me up](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [Explore the Grafana dashboard UI — what panels and queries are there](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [My first Grafana dashboard check](../grafana/notes/2026-09-19-first-dashboard-browser.md) — _…and 1 more under `grafana/`_
- **docs** (1): [Grafana alerting: routing and templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [2026 10 14 Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [2026 09 19 First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [2026 10 14 First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (3): [Following the Tetragon observability tutorial — what tripped me up](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [Install Tetragon via Docker and observe my first system events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **docs** (1): [How I wired Tetragon into my runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh), [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [2026 08 05 Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **configs** (4): [Tetragon Policy Config For K8S Runtime Monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Policy Approaches Comparison](../tetragon/configs/policy-approaches-comparison.yaml), [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml) — _…and 1 more under `tetragon/`_

## opentofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (4): [Follow the official OpenTofu test quickstart — what tripped me up](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow the official OpenTofu quickstart — what tripped me up](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore OpenTofu — state, providers, modules, and CLI](../opentofu/notes/2026-07-20-explore-open-tofu.md) — _…and 1 more under `opentofu/`_
- **docs** (2): [OpenTofu vs Terraform: migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I wired OpenTofu into my IaC workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [2026 09 21 Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [2026 09 10 Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026 07 20 First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **notes** (3): [Installing Git and making my first commit — what tripped me up](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Following a Git branching and merging tutorial — my confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [Git — quick primer](../git/notes/0000-primer-git.md)
- **docs** (1): [How I wired Git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [Git Automation](../git/scripts/git-automation.sh), [2026 08 24 First Repo Stage Log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [2026 07 12 Bump Version](../git/scripts/2026-07-12-bump-version.sh) — _…and 1 more under `git/`_
- **configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [2026 07 04 Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (3): [Following the gitleaks quickstart — what tripped me up](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [My first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **docs** (1): [Integrating gitleaks into pre-commit and CI](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [2026 10 13 Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [2026 09 26 Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml), [2026 10 07 Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## prometheus · 7 files

- **primer:** [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md)
- **notes** (5): [Prometheus quickstart — what tripped me up](../prometheus/notes/2026-10-25-followed-quickstart.md), [Deduping the observability primer](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [Logging my first Prometheus query](../prometheus/notes/2026-10-14-first-query-log.md) — _…and 2 more under `prometheus/`_
- **scripts** (1): [2026 10 25 Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [2026 10 25 Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## sonarqube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (3): [Follow the SonarQube quickstart — what tripped me up](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Exploring SonarQube — Quality Gates, profiles, and issues](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **scripts** (1): [2026 09 21 Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026 09 21 Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [2026 07 16 First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## linux · 7 files

- **notes** (3): [Poking around my Linux box for the first time](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux shell scripting tutorial — what tripped me up](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux in a VM and run my first commands — what tripped me up](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **docs** (1): [Linux production system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [2026 08 06 Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (3): [Followed the tfsec quickstart — what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First tfsec security check](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **scripts** (1): [2026 10 19 Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [2026 10 19 Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (3): [Following the nuclei quickstart — what tripped me up](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [nuclei — first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **scripts** (1): [2026 10 15 First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [2026 10 15 Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## docs · 221 files

- **notes** (4): [Training doc script-reference cleanup — 2026-08-23](../docs/notes/2026-08-23-spurious-script-reference-cleanup.md), [.github/workflows stubs review — 2026-08-19](../docs/notes/2026-08-19-workflow-stubs-review.md), [Spurious placeholder file reference cleanup — 2026-08-17](../docs/notes/2026-08-17-spurious-placeholder-cleanup.md) — _…and 1 more under `docs/`_
- **root files** (217): [Troubleshooting Vault Seal/Unseal Issues](../docs/troubleshooting/vault-seal-unseal.md), [mcp-server-kubernetes CVE-2026-39884 Hardening Guide](../docs/troubleshooting/kubernetes-mcp-server-cve-2026-39884.md), [Troubleshooting Kafka Consumer Lag and Rebalancing](../docs/troubleshooting/kafka-consumer-lag.md) — _…and 214 more under `docs/`_

## scripts · 196 files

- **notes** (4): [Shell scripting quickstart trip-ups](../scripts/notes/2026-10-15-shell-quickstart-trip-ups.md), [Fixing the scripts/lib claim](../scripts/notes/2026-10-14-lib-claim-fix.md), [Exploring the scripts directory — what helpers exist](../scripts/notes/2026-09-20-explore-scripts-directory.md) — _…and 1 more under `scripts/`_
- **configs** (1): [2026 10 18 Shared Script Config](../scripts/configs/2026-10-18-shared-script-config.yaml)
- **snippets** (2): [2026 10 15 Kit Helper Logging Retry](../scripts/snippets/2026-10-15-kit-helper-logging-retry.sh), [2026 09 20 First Utility Script](../scripts/snippets/2026-09-20-first-utility-script.sh)
- **root files** (189): [Triage Vulnerabilities](../scripts/triage-vulnerabilities.sh), [Rollback](../scripts/pipeline/rollback.sh), [Deploy](../scripts/pipeline/deploy.sh) — _…and 186 more under `scripts/`_

## templates · 45 files

- **primer:** [templates — quick primer](../templates/notes/0000-primer-templates.md)
- **notes** (2): [templates quickstart — what tripped me up](../templates/notes/2026-10-19-templates-quickstart.md), [templates — quick primer](../templates/notes/0000-primer-templates.md)
- **docs** (1): [Reconciling the linux-automation README's deploy.sh path](../templates/docs/2026-10-19-linux-automation-deploy-path.md)
- **scripts** (1): [Template Catalog Validator](../templates/scripts/template-catalog-validator.py)
- **configs** (3): [Flat Vs Cookiecutter Variable Profiles](../templates/configs/flat-vs-cookiecutter-variable-profiles.yaml), [2026 10 19 Template Index Config](../templates/configs/2026-10-19-template-index-config.yaml), [2026 09 20 First Template Variables](../templates/configs/2026-09-20-first-template-variables.yaml)
- **snippets** (1): [2026 10 19 Minimal Template Snippet](../templates/snippets/2026-10-19-minimal-template-snippet.py)
- **templates** (3): [App](../templates/templates/2026-09-20-first-project-template/{{cookiecutter.project_slug}}/app.py), [Cookiecutter](../templates/templates/2026-09-20-first-project-template/cookiecutter.json), [My first project template](../templates/templates/2026-09-20-first-project-template/README.md)
- **root files** (34): [Variables](../templates/terraform/rds-with-replicas/variables.tf), [Terraform.Tfvars](../templates/terraform/rds-with-replicas/terraform.tfvars.example), [Provider](../templates/terraform/rds-with-replicas/provider.tf) — _…and 31 more under `templates/`_

## learn · 44 files

- **root files** (44): [Runtime enforcement with Tetragon](../learn/08-optional/07-tetragon-optional.md), [Run the Terraform code with OpenTofu](../learn/08-optional/06-opentofu-optional.md), [IaC scanning with Terrascan](../learn/08-optional/05-terrascan-optional.md) — _…and 41 more under `learn/`_

## environments · 23 files

- **primer:** [Environments — quick primer](../environments/notes/0000-primer-environments.md)
- **notes** (5): [Correcting the assets claim in my environments note](../environments/notes/2026-10-14-architecture-overview-claim-fix.md), [Environments quickstart — what tripped me up](../environments/notes/2026-09-30-environments-quickstart-trip-ups.md), [Explore the environments directory — what's there](../environments/notes/2026-09-29-explore-environments-directory.md) — _…and 2 more under `environments/`_
- **docs** (1): [Managing dev/staging/prod with the environments tool](../environments/docs/managing-environments.md)
- **scripts** (2): [Promote Environment](../environments/scripts/promote-environment.sh), [2026 10 01 Validate Deploy Config](../environments/scripts/2026-10-01-validate-deploy-config.sh)
- **configs** (2): [2026 09 30 Minimal Environments Config](../environments/configs/2026-09-30-minimal-environments-config.yaml), [2026 09 19 First Variable Set](../environments/configs/2026-09-19-first-variable-set.yaml)
- **manifests** (1): [Kubernetes Namespaces](../environments/manifests/kubernetes-namespaces.yaml)
- **root files** (12): [Variables](../environments/staging/variables.tf), [Terraform](../environments/staging/terraform.tfvars), [Outputs](../environments/staging/outputs.tf) — _…and 9 more under `environments/`_

## snippets · 23 files

- **primer:** [Snippets — quick primer](../snippets/notes/0000-primer-snippets.md)
- **notes** (2): [Snippets quickstart — what tripped me up](../snippets/notes/2026-10-19-snippets-quickstart-trip-ups.md), [Snippets — quick primer](../snippets/notes/0000-primer-snippets.md)
- **configs** (2): [2026 10 19 Shared Index Config](../snippets/configs/2026-10-19-shared-index-config.yaml), [2026 09 20 First Category](../snippets/configs/2026-09-20-first-category.yaml)
- **snippets** (2): [2026 10 19 Minimal Python Snippet](../snippets/snippets/2026-10-19-minimal-python-snippet.py), [2026 09 20 First Snippet](../snippets/snippets/2026-09-20-first-snippet.sh)
- **root files** (17): [Vault CLI Commands Reference](../snippets/vault-commands.md), [Terraform CLI One-Liners](../snippets/terraform-commands.md), [OCI Registry Cheatsheet](../snippets/oci-registry-cheatsheet.md) — _…and 14 more under `snippets/`_

## lab · 17 files

- **primer:** [lab — quick primer](../lab/notes/0000-primer-lab.md)
- **notes** (3): [lab — following the quickstart and what tripped me up](../lab/notes/2026-10-25-lab-quickstart-trips.md), [lab — setting up the directory](../lab/notes/2026-09-20-setting-up-the-lab-directory.md), [lab — quick primer](../lab/notes/0000-primer-lab.md)
- **configs** (2): [2026 10 25 Multi Node Demo](../lab/configs/2026-10-25-multi-node-demo.yaml), [2026 09 19 First Lab Env](../lab/configs/2026-09-19-first-lab-env.yaml)
- **snippets** (2): [2026 10 25 Minimal Lab Env](../lab/snippets/2026-10-25-minimal-lab-env.py), [2026 10 14 First Lab Command](../lab/snippets/2026-10-14-first-lab-command.sh)
- **root files** (10): [Workspace](../lab/mini-projects/terraform-project/workspace.tf), [Variables](../lab/mini-projects/terraform-project/variables.tf), [Outputs](../lab/mini-projects/terraform-project/outputs.tf) — _…and 7 more under `lab/`_

## assets · 14 files

- **notes** (5): [Embedding the three architecture diagrams](../assets/notes/2026-10-11-embedding-architecture-diagrams.md), [Checking where the diagrams are actually used](../assets/notes/2026-10-10-checking-where-the-diagrams-are-used.md), [Assets — Exploring the assets directory (2026-09-30)](../assets/notes/2026-09-30-explore-assets-directory.md) — _…and 2 more under `assets/`_
- **docs** (1): [How I wired assets into CI/CD pipeline](../assets/docs/how-i-wired-assets-into-ci-cd-pipeline.md)
- **scripts** (2): [Asset Inventory Collector](../assets/scripts/asset-inventory-collector.py), [2026 10 01 Audit Asset References](../assets/scripts/2026-10-01-audit-asset-references.sh)
- **configs** (2): [Asset Tracking Config](../assets/configs/asset-tracking-config.yaml), [2026 09 29 Asset Index](../assets/configs/2026-09-29-asset-index.yaml)
- **root files** (4): [Devsecops Pipeline](../assets/devsecops-pipeline.png), [Cicd Workflow](../assets/cicd-workflow.png), [Architecture Overview](../assets/architecture-overview.png) — _…and 1 more under `assets/`_

