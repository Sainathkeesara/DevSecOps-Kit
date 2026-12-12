# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## TruffleHog · 51 files
- **primer:** [0000 Primer Trufflehog](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (4): [Explore Cli](../trufflehog/notes/2026-07-27-explore-cli.md), [Following Trufflehog Quickstart](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [Install Trufflehog](../trufflehog/notes/2026-05-27-install-trufflehog.md) — and 1 more under `trufflehog/notes/`
- **docs** (4): [Trufflehog Output Formats Json Sarif Csv](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [Trufflehog Integration Reference Secret Detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md), [Trufflehog Secrets Database Migration Guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md) — and 1 more under `trufflehog/docs/`
- **scripts** (3): [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## Checkov · 47 files
- **primer:** [0000 Primer Checkov](../checkov/notes/0000-primer-checkov.md)
- **notes** (4): [Checkov Quickstart Trip Ups](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [Cli Vs Sdk Comparison](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scan Terraform Plan](../checkov/notes/2026-05-25-scan-terraform-plan.md) — and 1 more under `checkov/notes/`
- **docs** (6): [Checkov V3 Migration Guide](../checkov/docs/checkov-v3-migration-guide.md), [Checkov Integration Patterns](../checkov/docs/checkov-integration-patterns.md), [Multi Cloud Policy Management](../checkov/docs/multi-cloud-policy-management.md) — and 3 more under `checkov/docs/`
- **scripts** (4): [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh), [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh) — and 1 more under `checkov/scripts/`
- **configs** (3): [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml), [Checkov Ci Config](../checkov/configs/checkov-ci-config.yaml)
- **snippets** (4): [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py) — and 1 more under `checkov/snippets/`
- **manifests** (3): [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb) — and 1 more under `checkov/notebooks/`

## Syft · 44 files
- **primer:** [0000 Primer Syft](../syft/notes/0000-primer-syft.md)
- **notes** (5): [Sbom Format Comparison](../syft/notes/2026-05-30-sbom-format-comparison.md), [Install Syft First Sbom](../syft/notes/2026-05-27-install-syft-first-sbom.md), [Syft Quickstart Trip Ups](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — and 2 more under `syft/notes/`
- **docs** (8): [Output Format Selection Guide](../syft/docs/output-format-selection-guide.md), [Enterprise Registry Auth Caching](../syft/docs/enterprise-registry-auth-caching.md), [Sbom Output Formats Reference](../syft/docs/sbom-output-formats-reference.md) — and 5 more under `syft/docs/`
- **scripts** (5): [Gen Multi Format Sboms](../syft/scripts/gen-multi-format-sboms.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh), [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py) — and 2 more under `syft/scripts/`
- **configs** (1): [.syft](../syft/configs/.syft.yaml)
- **snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml) — and 1 more under `syft/manifests/`
- **dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — and 1 more under `syft/notebooks/`

## Trivy · 40 files
- **primer:** [0000 Primer Trivy](../trivy/notes/0000-primer-trivy.md)
- **notes** (8): [Trivy Quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md), [Quickstart Trip Ups](../trivy/notes/2026-10-14-quickstart-trip-ups.md), [Install Trivy First Container Scan](../trivy/notes/2026-09-05-install-trivy-first-container-scan.md) — and 5 more under `trivy/notes/`
- **docs** (6): [Multi Arch Vulnerability Scanning](../trivy/docs/multi-arch-vulnerability-scanning.md), [Trivy Integration Reference Container Scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy Database Migration Guide](../trivy/docs/trivy-database-migration-guide.md) — and 3 more under `trivy/docs/`
- **scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Container Vuln Scan](../trivy/scripts/container-vuln-scan.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh) — and 3 more under `trivy/scripts/`
- **configs** (4): [Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml), [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml) — and 1 more under `trivy/configs/`
- **snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## Terraform · 35 files
- **primer:** [0000 Primer Terraform](../terraform/notes/0000-primer-terraform.md)
- **notes** (3): [Install Terraform First Vm](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [Explore Terraform](../terraform/notes/2026-07-15-explore-terraform.md), [0000 Primer Terraform](../terraform/notes/0000-primer-terraform.md)
- **docs** (2): [Terraform Testing Patterns](../terraform/docs/terraform-testing-patterns.md), [Terraform Module Composition](../terraform/docs/terraform-module-composition.md)
- **scripts** (4): [Deploy](../terraform/scripts/2026-07-18-deploy.sh), [State Management Workflow](../terraform/scripts/state-management-workflow.sh), [Cleanup](../terraform/scripts/2026-07-18-cleanup.sh) — and 1 more under `terraform/scripts/`
- **configs** (6): [Small Module From Scratch](../terraform/configs/small-module-from-scratch.hcl), [Workspace Variable Precedence](../terraform/configs/workspace-variable-precedence.hcl), [Multi Environment Workspaces Variables](../terraform/configs/multi-environment-workspaces-variables.hcl) — and 3 more under `terraform/configs/`
- **snippets** (1): [Practice Terraform Variables Outputs Datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **manifests** (1): [Terraform Cloud Workspace Automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **eventbridge-lambda** (2): [Variables](../terraform/eventbridge-lambda/variables.tf), [Main](../terraform/eventbridge-lambda/main.tf)

## OPA / Gatekeeper · 35 files
- **primer:** [0000 Primer Opa](../opa/notes/0000-primer-opa.md)
- **notes** (5): [Install Opa First Policy Eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [Opa Install First Policy](../opa/notes/2026-10-27-opa-install-first-policy.md), [Opa Getting Started Trip Ups](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — and 2 more under `opa/notes/`
- **docs** (4): [Wired Opa Admission Control](../opa/docs/wired-opa-admission-control.md), [Opa Policy Version Migration Patterns](../opa/docs/opa-policy-version-migration-patterns.md), [Integrating Opa With Policy As Code Governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) — and 1 more under `opa/docs/`
- **scripts** (2): [How I Test Policies Locally](../opa/scripts/how-i-test-policies-locally.sh), [Export Audit Results](../opa/scripts/export-audit-results.sh)
- **configs** (2): [Tried A Gatekeeper Constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [Opa Policy Configuration Template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [Pod Input](../opa/snippets/pod-input.json), [Contradictory Deny](../opa/snippets/contradictory-deny.rego), [My First Opa Policy Eval](../opa/snippets/my-first-opa-policy-eval.sh) — and 5 more under `opa/snippets/`
- **manifests** (5): [Constraint Templates](../opa/manifests/constraint-templates.yaml), [Gatekeeper Production Deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [Gatekeeper Pod Security](../opa/manifests/gatekeeper-pod-security.yaml) — and 2 more under `opa/manifests/`
- **notebooks** (1): [Rego Vs Builtin Policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## Ansible · 34 files
- **notes** (3): [Roles Vs Tasks](../ansible/notes/roles-vs-tasks.md), [Followed Ansible Quickstart What Tripped Me Up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [Verify Ansible Cve 2026 33228 Paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [Wired Ansible Infrastructure Workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [First Ad Hoc Command](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh), [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh), [Bootstrap](../ansible/scripts/bootstrap.sh) — and 2 more under `ansible/scripts/`
- **configs** (3): [Small Ansible Project](../ansible/configs/small-ansible-project.yaml), [Terraform Nginx Integration](../ansible/configs/terraform-nginx-integration.yaml), [Inventory Groups Host Vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **snippets** (1): [Minimal Ansible Playbook Package Service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)

## CodeQL · 32 files
- **primer:** [0000 Primer Codeql](../codeql/notes/0000-primer-codeql.md)
- **notes** (5): [Codeql Datalog Gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md), [Install Codeql First Query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [Install Codeql First Analysis](../codeql/notes/2026-06-05-install-codeql-first-analysis.md) — and 2 more under `codeql/notes/`
- **docs** (4): [Query Writing Patterns Dataflow Javascript Typescript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [Codeql Integration Reference](../codeql/docs/codeql-integration-reference.md), [Wired Custom Queries Into Ci](../codeql/docs/wired-custom-queries-into-ci.md) — and 1 more under `codeql/docs/`
- **scripts** (2): [First Codeql Analysis](../codeql/scripts/first-codeql-analysis.sh), [Codeql Security Issue Detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [First Codeql Analysis](../codeql/configs/first-codeql-analysis.yml), [Codeql Analysis Workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [Hardcoded Secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql), [Find Hardcoded Creds](../codeql/snippets/find-hardcoded-creds.ql), [My First Codeql Commands](../codeql/snippets/my-first-codeql-commands.sh) — and 3 more under `codeql/snippets/`
- **manifests** (3): [Multi Language Codeql Analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [Codeql Multi Language Scan](../codeql/manifests/codeql-multi-language-scan.yaml), [Codeql Cicd Pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Codeql Analysis Image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [Compare Cli Vs Actions Scan Modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [Codeql Query Comparison Patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)

## OWASP ZAP · 31 files
- **primer:** [0000 Primer Zap](../zap/notes/0000-primer-zap.md)
- **notes** (6): [Install Zap Desktop Ui](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [Spider Scan Test App](../zap/notes/2026-06-13-spider-scan-test-app.md), [Zap Quickstart Ui Gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md) — and 3 more under `zap/notes/`
- **docs** (5): [Zap Scan Configuration Migration Guide](../zap/docs/zap-scan-configuration-migration-guide.md), [Zap Integration Patterns](../zap/docs/zap-integration-patterns.md), [Zap Automation Plan Structure](../zap/docs/zap-automation-plan-structure.md) — and 2 more under `zap/docs/`
- **scripts** (3): [Zap Baseline Scan](../zap/scripts/zap-baseline-scan.sh), [Zap Dast Sarif Code Scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh), [Dast Workflow From Scratch](../zap/scripts/dast-workflow-from-scratch.sh)
- **configs** (3): [Zap Authenticated Scan Context](../zap/configs/zap-authenticated-scan-context.yaml), [Zap Dast Github Actions Workflow](../zap/configs/zap-dast-github-actions-workflow.yaml), [Ci Dast Automation Framework Plan](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **snippets** (4): [My First Zap Baseline Scan](../zap/snippets/my-first-zap-baseline-scan.sh), [My First Zap Spider Scan](../zap/snippets/my-first-zap-spider-scan.sh), [Authenticated Scan With Context](../zap/snippets/authenticated-scan-with-context.sh) — and 1 more under `zap/snippets/`
- **manifests** (1): [Zap Cicd Pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [Custom Zap Automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [Scan Strategy Comparison Patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)

## Snyk · 29 files
- **primer:** [0000 Primer Snyk](../snyk/notes/0000-primer-snyk.md)
- **notes** (6): [Explore Snyk Cli Commands](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [Snyk Quickstart Tripped](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [Install Snyk First Test](../snyk/notes/2026-06-08-install-snyk-first-test.md) — and 3 more under `snyk/notes/`
- **docs** (4): [Multi Project Ci Pipeline](../snyk/docs/multi-project-ci-pipeline.md), [Snyk Security Policy Migration Patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [Vulnerability Prioritization Reachability Fix Prs License Compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md) — and 1 more under `snyk/docs/`
- **scripts** (2): [Snyk Vuln Scan Pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [First Snyk Test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [Snyk Dependency Patch Ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [Snyk Project Configuration Template](../snyk/configs/snyk-project-configuration-template.yaml), [Snyk Ci Github Actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [My First Snyk Commands](../snyk/snippets/my-first-snyk-commands.sh)
- **manifests** (1): [Snyk Github Actions Cicd Workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [Custom Snyk Cli Air Gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [Cli Vs Api Modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## GitGuardian · 28 files
- **primer:** [0000 Primer Gitguardian](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (6): [First Secrets Scan Repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md), [First Ggshield Scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [Ggshield Quickstart Trip Ups](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md) — and 3 more under `gitguardian/notes/`
- **docs** (4): [Gitguardian Secret Scanning Migration Patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [Monorepo Ci Per Team Exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [Gitguardian Incident Response Workflow](../gitguardian/docs/gitguardian-incident-response-workflow.md) — and 1 more under `gitguardian/docs/`
- **scripts** (4): [Gitguardian Api Integration](../gitguardian/scripts/gitguardian-api-integration.py), [Pre Commit Hook Ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [Gg Incident Response Pipeline](../gitguardian/scripts/gg-incident-response-pipeline.sh) — and 1 more under `gitguardian/scripts/`
- **configs** (3): [Monorepo Allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [Policy Configuration](../gitguardian/configs/policy-configuration.yaml), [.ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [My First Ggshield Commands](../gitguardian/snippets/my-first-ggshield-commands.sh), [Custom Policy Engine Ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **notebooks** (1): [Choosing Between On Premise And Cloud Modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## Argo CD · 28 files
- **primer:** [0000 Primer Argocd](../argocd/notes/0000-primer-argocd.md)
- **notes** (6): [Verify Readme Layout](../argocd/notes/2026-07-31-verify-readme-layout.md), [Install Argocd First App](../argocd/notes/2026-07-06-install-argocd-first-app.md), [Quickstart Tripups](../argocd/notes/2026-08-12-quickstart-tripups.md) — and 3 more under `argocd/notes/`
- **docs** (3): [Multi Environment Gitops Delivery](../argocd/docs/multi-environment-gitops-delivery.md), [Helm Kustomize Composition](../argocd/docs/helm-kustomize-composition.md), [Gitops Workflow Wiring](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [Argocd Api Automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [Values Dev](../argocd/configs/2026-09-20-values-dev.yaml), [Private Repo Credentials Rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **manifests** (5): [Application Set With Matrix Generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [Gitops Sync Sample Web App](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml), [Helm Guestbook Application](../argocd/manifests/helm-guestbook-application.yaml) — and 2 more under `argocd/manifests/`

## Grype · 27 files
- **primer:** [0000 Primer Grype](../grype/notes/0000-primer-grype.md)
- **notes** (5): [Explore Vulnerability Database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [First Grype Scan](../grype/notes/2026-06-08-first-grype-scan.md), [Install Grype](../grype/notes/2026-05-31-install-grype.md) — and 2 more under `grype/notes/`
- **docs** (3): [Vulnerability Management Pipeline Integration](../grype/docs/vulnerability-management-pipeline-integration.md), [Grype Vulnerability Reporting Migration Patterns](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [Grype Syft Integration Guide](../grype/docs/grype-syft-integration-guide.md)
- **scripts** (9): [Grype Scan Pipeline End To End](../grype/scripts/grype-scan-pipeline-end-to-end.sh), [Grype Scan From Scratch](../grype/scripts/grype-scan-from-scratch.sh), [Grype Pipeline Ci Scan](../grype/scripts/grype-pipeline-ci-scan.sh) — and 6 more under `grype/scripts/`
- **configs** (2): [Grype Filtering Configuration Template](../grype/configs/grype-filtering-configuration-template.yaml), [Grype Ci Github Actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [Minimal Grype Scan](../grype/snippets/minimal-grype-scan.go), [My First Grype Commands](../grype/snippets/my-first-grype-commands.sh), [Grype Filter Severity Formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [Grype Sarif Reusable Workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [Grype Reusable Sarif Workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [Multi Stage Grype Scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [Grype Sbom Output Explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb), [Grype Db Vs Registry Sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb)

## Semgrep · 25 files
- **primer:** [0000 Primer Semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (3): [Install Semgrep Pitfalls](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [Install Semgrep](../semgrep/notes/2026-05-25-install-semgrep.md), [0000 Primer Semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **docs** (8): [Github Actions Ci From Scratch](../semgrep/docs/github-actions-ci-from-scratch.md), [Semgrep Code Scanning Integration Reference](../semgrep/docs/semgrep-code-scanning-integration-reference.md), [Semgrep Rules Migration Guide](../semgrep/docs/semgrep-rules-migration-guide.md) — and 5 more under `semgrep/docs/`
- **scripts** (3): [Detect Hardcoded Secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [Scan Python Codebase](../semgrep/scripts/scan-python-codebase.sh), [Bulk Scan Helper](../semgrep/scripts/bulk-scan-helper.py)
- **configs** (1): [Multi Rule Pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [First Custom Rule](../semgrep/snippets/first-custom-rule.yaml), [Catch Privileged Containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [Semgrep Ci Cd Pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [Semgrep Gitlab Ci](../semgrep/manifests/semgrep-gitlab-ci.yaml), [Diff Aware Semgrep Ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **dockerfiles** (2): [Custom Scanning Image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [Ci Entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [Rule Matching Mode Comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [Semgrep Scan Vs Ci Comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [Comparing Community Vs Custom Rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## Falco · 25 files
- **primer:** [0000 Primer Falco](../falco/notes/0000-primer-falco.md)
- **notes** (6): [Explore Falco Cli Rules Events Output](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md), [Install Falco First Detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [Follow Official Falco Quickstart](../falco/notes/2026-10-27-follow-official-falco-quickstart.md) — and 3 more under `falco/notes/`
- **docs** (4): [Runtime Security Monitoring Integration](../falco/docs/runtime-security-monitoring-integration.md), [Tuned Falco Rules Noise Reduction](../falco/docs/tuned-falco-rules-noise-reduction.md), [Syscall Vs Tracepoint Rules](../falco/docs/syscall-vs-tracepoint-rules.md) — and 1 more under `falco/docs/`
- **scripts** (3): [Tried Falco K8s Deploy Alert Forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [Tried Falco K8s Alert Forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [Deploy Falco Ruleset](../falco/scripts/deploy-falco-ruleset.sh)
- **configs** (4): [First Custom Rule Detect Shell In Container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [Container Drift Detection](../falco/configs/container-drift-detection.yaml), [Minimal Runtime Config](../falco/configs/2026-10-03-minimal-runtime-config.yaml) — and 1 more under `falco/configs/`
- **snippets** (1): [Tried File Access Detector](../falco/snippets/tried-file-access-detector.go)
- **manifests** (1): [Falco K8s Admission Control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [Rule Engine Vs Ebpf Probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [Falco Event Output Formats](../falco/notebooks/falco-event-output-formats.ipynb)

## GitHub Actions · 22 files
- **primer:** [0000 Primer Github Actions](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (7): [Run First Workflow](../github-actions/notes/2026-10-14-run-first-workflow.md), [Explore Github Actions](../github-actions/notes/2026-07-14-explore-github-actions.md), [Quickstart Tripped Me Up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — and 4 more under `github-actions/notes/`
- **docs** (1): [How I Wired Github Actions Into My Ci Workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [Triage Latest Failed Run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [First Scheduled Workflow](../github-actions/configs/2026-10-14-first-scheduled-workflow.yaml), [Sample App Ci](../github-actions/configs/sample-app-ci.yml), [Minimal Starter Workflow](../github-actions/configs/2026-09-21-minimal-starter-workflow.yaml) — and 5 more under `github-actions/configs/`
- **snippets** (3): [First Workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [Trigger First Workflow Gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [Composite Action Input Reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **manifests** (2): [What Is Github Actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [Pr Validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## Terrascan · 22 files
- **primer:** [0000 Primer Terrascan](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (5): [Install Terrascan Tiny Tf](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md), [Terrascan Getting Started Trip Ups](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [First Scan](../terrascan/notes/2026-06-13-first-scan.md) — and 2 more under `terrascan/notes/`
- **docs** (3): [Terrascan Vs Checkov Terraform Iac Scanning](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [Terrascan Scan Configuration Migration Patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [Iac Pipeline Integration](../terrascan/docs/iac-pipeline-integration.md)
- **scripts** (2): [Tried Terrascan Ci Scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [Policy As Code Workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [Tried Custom S3 Rule](../terrascan/configs/tried-custom-s3-rule.yaml), [Terrascan Config Template](../terrascan/configs/terrascan-config-template.yaml)
- **snippets** (2): [Tiny Tf With Findings](../terrascan/snippets/tiny-tf-with-findings.tf), [Insecure Terraform](../terrascan/snippets/insecure-terraform.tf)
- **manifests** (1): [Terrascan Gha Ci Multi Iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [Rego Vs Yaml Rule Authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## HashiCorp Vault · 21 files
- **primer:** [0000 Primer Vault](../vault/notes/0000-primer-vault.md)
- **notes** (4): [Install Vault And Explore Cli](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [Install Vault First Command](../vault/notes/2026-08-26-install-vault-first-command.md), [Vault Getting Started Trip Ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md) — and 1 more under `vault/notes/`
- **docs** (3): [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md), [Vault Agent Auto Auth Kubernetes](../vault/docs/vault-agent-auto-auth-kubernetes.md), [Configuring Vault Dev Server](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [Vault Kv Crud](../vault/scripts/vault-kv-crud.sh), [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh), [Vault Db Dynamic Secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — and 1 more under `vault/scripts/`
- **configs** (3): [Aws Secrets Engine Policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [Multi Environment Access Control](../vault/configs/multi-environment-access-control.hcl), [Dev Test Policies](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **snippets** (2): [Vault Read Write](../vault/snippets/vault-read-write.go), [First Vault Secret](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **manifests** (2): [Vault Sidecar Secrets Refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [Vault Cluster Deployment](../vault/manifests/vault-cluster-deployment.yaml)
- **dockerfiles** (1): [Custom Vault Image With Plugins Tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [Vault Secrets Backend Comparison Patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [Static Vs Dynamic Secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb)

## Cosign · 20 files
- **primer:** [0000 Primer Cosign](../cosign/notes/0000-primer-cosign.md)
- **notes** (5): [Install Cosign Generate First Keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md), [Cosign Getting Started Trip Ups](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [Install Cosign Sign First Image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md) — and 2 more under `cosign/notes/`
- **docs** (4): [Keyless Signing Patterns](../cosign/docs/keyless-signing-patterns.md), [Cosign Verification Patterns](../cosign/docs/cosign-verification-patterns.md), [Key Rotation And Migration Patterns](../cosign/docs/key-rotation-and-migration-patterns.md) — and 1 more under `cosign/docs/`
- **scripts** (3): [Verify Signed Image](../cosign/scripts/verify-signed-image.sh), [Minimal Sign Verify](../cosign/scripts/minimal-sign-verify.sh), [Cosign Key Management Workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [Keyless Signing Github Actions](../cosign/configs/keyless-signing-github-actions.yaml), [Cosign Signature Configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [Signed Container Build Oidc](../cosign/manifests/signed-container-build-oidc.yaml), [Keyless Oidc Ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **dockerfiles** (2): [Entrypoint](../cosign/dockerfiles/entrypoint.sh), [Custom Cosign Image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [Key Based Vs Keyless Signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## Kubernetes · 20 files
- **primer:** [0000 Primer Kubernetes](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (4): [Explore Kubernetes](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [Quickstart Followup](../kubernetes/notes/2026-10-20-quickstart-followup.md), [Cluster Resources](../kubernetes/notes/2026-10-14-cluster-resources.md) — and 1 more under `kubernetes/notes/`
- **docs** (2): [Rbac Design Patterns For Multi Tenant Clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [Cluster Workflow Wiring](../kubernetes/docs/cluster-workflow-wiring.md)
- **scripts** (2): [Cluster Health Check And Conformance Validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [Quickstart Repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **configs** (3): [Namespace Strategy Environment Vs Team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [Minimal Deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [Minimal Namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **manifests** (4): [Kustomize Overlays](../kubernetes/manifests/kustomize-overlays.yaml), [First Pod](../kubernetes/manifests/2026-09-10-first-pod.yaml), [Small Deployment From Scratch](../kubernetes/manifests/small-deployment-from-scratch.yaml) — and 1 more under `kubernetes/manifests/`

## Docker · 19 files
- **primer:** [0000 Primer Docker](../docker/notes/0000-primer-docker.md)
- **notes** (2): [Explore Docker Cli](../docker/notes/2026-07-12-explore-docker-cli.md), [0000 Primer Docker](../docker/notes/0000-primer-docker.md)
- **docs** (2): [Dockerfile Optimization Patterns](../docker/docs/dockerfile-optimization-patterns.md), [Cicd End To End](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [Reusable Build](../docker/scripts/reusable-build.sh), [Build Multi Service Compose App](../docker/scripts/build-multi-service-compose-app.sh), [Custom Network Volume Mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [Docker Compose Dev Environment](../docker/configs/docker-compose-dev-environment.yaml)
- **manifests** (1): [Docker Compose Production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [First Custom Docker Image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [Small App](../docker/dockerfiles/small-app.Dockerfile), [First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## Dependabot · 19 files
- **primer:** [0000 Primer Dependabot](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (7): [Enabling Dependabot Alerts Security Updates](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md), [Dependabot Alerts Security Updates](../dependabot/notes/dependabot-alerts-security-updates.md), [First Time Dependabot Setup](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md) — and 4 more under `dependabot/notes/`
- **docs** (4): [Dependabot Version Control Workflow Integration](../dependabot/docs/dependabot-version-control-workflow-integration.md), [Wired Dependabot Version Control Workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [Dependabot Security Update Auto Merge](../dependabot/docs/dependabot-security-update-auto-merge.md) — and 1 more under `dependabot/docs/`
- **scripts** (2): [Dependabot Alert Aggregation](../dependabot/scripts/dependabot-alert-aggregation.py), [Dependabot Alert Triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **configs** (5): [Python Project Version Update](../dependabot/configs/2026-07-18-python-project-version-update.yaml), [Dependabot Configuration Template](../dependabot/configs/dependabot-configuration-template.yaml), [Tried Npm Dependabot](../dependabot/configs/tried-npm-dependabot.yaml) — and 2 more under `dependabot/configs/`
- **notebooks** (1): [Auto Merge Vs Manual Review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## DefectDojo · 19 files
- **primer:** [0000 Primer Defectdojo](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (4): [Explore Defectdojo Ui](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [Followed Defectdojo Quickstart What Tripped Me Up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [Quickstart Tripups](../defectdojo/notes/2026-09-21-quickstart-tripups.md) — and 1 more under `defectdojo/notes/`
- **docs** (2): [How I Wired Defectdojo Into My Triage Workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [Defectdojo Scan Tool Ingestion End To End](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [Product Scan Import](../defectdojo/scripts/product-scan-import.py), [Product Engagement Setup](../defectdojo/scripts/product-engagement-setup.py), [Defectdojo Tutorial Check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [Api Vs Ui Ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml), [Vulnerability Scanner Setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **snippets** (2): [Install Defectdojo First Scan Report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [Minimal Product Setup Api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)

## Kustomize · 17 files
- **primer:** [0000 Primer Kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (3): [Install Kustomize First Overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [Kustomize Quickstart Tripped Me Up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [0000 Primer Kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **docs** (1): [How I Wired Kustomize Into My Manifest Workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [Bases Vs Remote Resources](../kustomize/scripts/bases-vs-remote-resources.sh), [Kustomize Tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **configs** (3): [Small Overlay](../kustomize/configs/small-overlay.yaml), [Minimal Kustomization With Overlay](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml), [Minimal Kustomization](../kustomize/configs/2026-07-08-minimal-kustomization.yaml)
- **manifests** (1): [Kustomize Tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## Helm · 13 files
- **primer:** [0000 Primer Helm](../helm/notes/0000-primer-helm.md)
- **notes** (4): [Quickstart Tripped Me Up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [Followed Quickstart](../helm/notes/2026-10-20-followed-quickstart.md), [Explore Helm Charts Releases Values Repos](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md) — and 1 more under `helm/notes/`
- **docs** (1): [How I Wired Helm Into My Release Workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [Build And Deploy Chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [Values File Vs Set Flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [Minimal Service Chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [First Chart Values](../helm/manifests/2026-07-15-first-chart-values.yaml)

## Tetragon · 11 files
- **primer:** [0000 Primer Tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (3): [Install Tetragon Docker First Events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [Tetragon Observability Tutorial](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [0000 Primer Tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **docs** (1): [Runtime Security Workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [Build Tetragon File Access Tracing Policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [Build Tetragon Policy](../tetragon/scripts/build-tetragon-policy.sh), [Tetragon Event Collection Pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **configs** (4): [First Tracing Policy Exec File](../tetragon/configs/first-tracing-policy-exec-file.yaml), [Tetragon Policy Config For K8s Runtime Monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [Policy Approaches Comparison](../tetragon/configs/policy-approaches-comparison.yaml) — and 1 more under `tetragon/configs/`

## Grafana · 11 files
- **primer:** [0000 Primer Grafana](../grafana/notes/0000-primer-grafana.md)
- **notes** (4): [Explore Grafana Dashboard Ui](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [First Dashboard Browser](../grafana/notes/2026-09-19-first-dashboard-browser.md), [Grafana Quickstart Trip Ups](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md) — and 1 more under `grafana/notes/`
- **docs** (1): [Grafana Alerting Routing Templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [Build Dashboard Provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [Security Slo Dashboard](../grafana/configs/security-slo-dashboard.json), [First Datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [First Grafana Datasource Query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [Grafana Datasource Dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## Git · 10 files
- **primer:** [0000 Primer Git](../git/notes/0000-primer-git.md)
- **notes** (3): [Install Git Identity First Commit](../git/notes/2026-07-12-install-git-identity-first-commit.md), [Git Branching Merge Confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [0000 Primer Git](../git/notes/0000-primer-git.md)
- **docs** (1): [How I Wired Git Into My Version Control Workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [Bump Version](../git/scripts/2026-07-12-bump-version.sh), [First Repo Stage Log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [Git Automation](../git/scripts/git-automation.sh) — and 1 more under `git/scripts/`
- **configs** (1): [Config Strategy Layered Vs Conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [Git Rebase Vs Merge Conflict Patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## OpenTofu · 10 files
- **primer:** [0000 Primer Opentofu](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (4): [Follow Opentofu Test Quickstart](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [Follow Open Tofu Quickstart](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [Explore Open Tofu](../opentofu/notes/2026-07-20-explore-open-tofu.md) — and 1 more under `opentofu/notes/`
- **docs** (2): [Open Tofu Vs Terraform Migration Decision Matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [How I Wired Opentofu Into My Iac Workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [Module Registry Publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [Minimal Opentofu Config With Vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [Minimal Opentofu Config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [First Open Tofu Config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)

## Gitleaks · 9 files
- **primer:** [0000 Primer Gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (3): [Quickstart Trip Ups](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [First Secret Scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [0000 Primer Gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **docs** (1): [Integrating Gitleaks Pre Commit Ci](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [Auditing Git Secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [Build Custom Gitleaks Ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [Run First Gitleaks Scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [Gitleaks Config](../gitleaks/configs/gitleaks-config.toml), [Detection Rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## Linux · 7 files
- **notes** (3): [Explore Linux Environment](../linux/notes/2026-10-02-explore-linux-environment.md), [Linux Shell Scripting Tutorial Confusions](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [Install Linux Vm Terminal First Commands](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **docs** (1): [System Administration Runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [Health Check And Rollback](../linux/scripts/health-check-and-rollback.sh), [Find Large Logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [Cron Job Configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## SonarQube · 7 files
- **primer:** [0000 Primer Sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (3): [Follow Sonarqube Quickstart](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [Explore Sonarqube Quality Gates Profiles](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [0000 Primer Sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **scripts** (1): [Sonarqube Scan Setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [Minimal Project Quality Gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [Minimal Quality Gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [First Sonarscanner Run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## Prometheus · 7 files
- **primer:** [0000 Primer Prometheus](../prometheus/notes/0000-primer-prometheus.md)
- **notes** (5): [Checking The Metrics Interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [First Query Log](../prometheus/notes/2026-10-14-first-query-log.md), [Observability Primer Dedup](../prometheus/notes/2026-10-14-observability-primer-dedup.md) — and 2 more under `prometheus/notes/`
- **scripts** (1): [Query Api Python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [Minimal Scrape Config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## tfsec · 6 files
- **primer:** [0000 Primer Tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (3): [Followed Tfsec Quickstart What Tripped Me Up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [First Tfsec Scan](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [0000 Primer Tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **scripts** (1): [Ran My First Tfsec Scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [Minimal Tfsec Scan Config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [Enforce S3 Bucket Encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## Nuclei · 5 files
- **primer:** [0000 Primer Nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (3): [Nuclei Quickstart Trip Ups](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [First Template Scan Attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [0000 Primer Nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **scripts** (1): [First Nuclei Scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [Minimal Scan Template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## Cross-cutting folders

- `../docs/`, `../scripts/`, `../snippets/`, `../templates/`, `../environments/`, `../lab/`, `../assets/`, `../learn/`: browse on disk; per-tool folders above are the primary map.
