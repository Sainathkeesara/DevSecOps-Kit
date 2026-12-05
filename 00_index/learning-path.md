# Learning path — devsecops

Work through the stages in order. Each lesson says what it expects you to know already, ends with an exercise you can check, and links to the next lesson.

## Stage 1: Foundations

1. [Linux and shell fundamentals](../docs/concepts/linux-shell-fundamentals/0000-primer-linux-shell-fundamentals.md)
2. [Navigate and script on Linux](../learn/01-foundations/02-shell-scripting.md) · needs: Linux and shell fundamentals
3. [Version control with Git — concepts](../docs/concepts/version-control-with-git/0000-primer-version-control-with-git.md)
4. [Branch, merge and rebase safely](../learn/01-foundations/04-git-branch-merge-rebase.md) · needs: Version control with Git — concepts, Navigate and script on Linux
5. [Read an HTTP exchange and a certificate](../learn/01-foundations/05-http-and-tls.md) · needs: Navigate and script on Linux
6. [YAML, JSON, jq and regex for security tooling](../learn/01-foundations/06-yaml-json-jq-regex.md) · needs: Navigate and script on Linux
7. [Set up the lab and the sample app](../learn/01-foundations/07-lab-setup.md) · needs: Branch, merge and rebase safely
8. [First win: find a secret and a vulnerable package](../learn/01-foundations/08-first-scan.md) · needs: Set up the lab and the sample app, YAML, JSON, jq and regex for security tooling

## Stage 2: Build and ship

1. [Containers and orchestration — concepts](../docs/concepts/containers-orchestration/0000-primer-containers-orchestration.md)
2. [Docker — quick primer](../docker/notes/0000-primer-docker.md)
3. [Build the sample app image](../learn/02-build-and-ship/03-docker-sample-app-image.md) · needs: Docker — quick primer, Containers and orchestration — concepts, Set up the lab and the sample app
4. [CI/CD pipeline concepts](../docs/concepts/ci-cd-pipeline-concepts/0000-primer-ci-cd-pipeline-concepts.md)
5. [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
6. [CI for the sample app — build, test and push](../learn/02-build-and-ship/06-gha-sample-app-ci.md) · needs: GitHub Actions — quick primer, CI/CD pipeline concepts, Build the sample app image

## Stage 3: Shift-left security in the pipeline

1. [Application security testing — SAST, DAST, SCA and secrets](../docs/concepts/application-security-testing-concepts/0000-primer-application-security-testing-concepts.md)
2. [Secrets and access management — concepts](../docs/concepts/secrets-access-management/0000-primer-secrets-access-management.md)
3. [Catch secrets before they land with Gitleaks](../learn/03-shift-left/03-gitleaks-in-ci.md) · needs: Application security testing — SAST, DAST, SCA and secrets, Secrets and access management — concepts, CI for the sample app — build, test and push
4. [Search the whole history and verify secrets with TruffleHog](../learn/03-shift-left/04-trufflehog-history.md) · needs: Catch secrets before they land with Gitleaks
5. [Find the SQL injection with Semgrep](../learn/03-shift-left/05-semgrep-sast.md) · needs: Application security testing — SAST, DAST, SCA and secrets, CI for the sample app — build, test and push
6. [Follow tainted data with CodeQL](../learn/03-shift-left/06-codeql-dataflow.md) · needs: Find the SQL injection with Semgrep
7. [Software supply chain security — concepts](../docs/concepts/software-supply-chain-security/0000-primer-software-supply-chain-security.md)
8. [Keep dependencies patched with Dependabot](../learn/03-shift-left/08-dependabot-updates.md) · needs: Software supply chain security — concepts, CI for the sample app — build, test and push
9. [Gate the image on Trivy findings in CI](../learn/03-shift-left/09-trivy-ci-gate.md) · needs: First win: find a secret and a vulnerable package, CI for the sample app — build, test and push
10. [Produce and read an SBOM with Syft](../learn/03-shift-left/10-syft-sbom.md) · needs: Software supply chain security — concepts, Gate the image on Trivy findings in CI
11. [Scan the SBOM with Grype and compare with Trivy](../learn/03-shift-left/11-grype-sbom-scan.md) · needs: Produce and read an SBOM with Syft
12. [Sign the image and attach the SBOM with Cosign](../learn/03-shift-left/12-cosign-sign.md) · needs: Produce and read an SBOM with Syft
13. [Scan the running app with ZAP](../learn/03-shift-left/13-zap-baseline.md) · needs: Application security testing — SAST, DAST, SCA and secrets, Build the sample app image, Read an HTTP exchange and a certificate
14. [Bring all findings together in DefectDojo](../learn/03-shift-left/14-defectdojo-findings.md) · needs: Catch secrets before they land with Gitleaks, Find the SQL injection with Semgrep, Gate the image on Trivy findings in CI, Scan the running app with ZAP

## Stage 4: Infrastructure as code and its security

1. [Infrastructure as code — concepts](../docs/concepts/infrastructure-as-code/0000-primer-infrastructure-as-code.md)
2. [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md)
3. [Plan, apply and destroy with remote state](../learn/04-iac/03-terraform-plan-apply-destroy.md) · needs: Terraform — quick primer, Infrastructure as code — concepts, YAML, JSON, jq and regex for security tooling
4. [Promote a change from dev to prod](../learn/04-iac/04-environments-promotion.md) · needs: Plan, apply and destroy with remote state, CI for the sample app — build, test and push
5. [Block the public bucket with Checkov](../learn/04-iac/05-checkov-iac-scan.md) · needs: Plan, apply and destroy with remote state, CI for the sample app — build, test and push
6. [Scan IaC with Trivy config](../learn/04-iac/06-trivy-config-scan.md) · needs: Block the public bucket with Checkov, Gate the image on Trivy findings in CI
7. [Configuration management — concepts](../docs/concepts/configuration-management/0000-primer-configuration-management.md)
8. [Harden a host with an idempotent Ansible playbook](../learn/04-iac/08-ansible-idempotent-playbook.md) · needs: Configuration management — concepts, Navigate and script on Linux, YAML, JSON, jq and regex for security tooling

## Stage 5: Kubernetes and GitOps

1. [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
2. [Deploy and debug the sample app on kind](../learn/05-kubernetes-gitops/02-k8s-deploy-sample-app.md) · needs: Kubernetes — quick primer, Build the sample app image
3. [Environment overlays with Kustomize](../learn/05-kubernetes-gitops/03-kustomize-overlays.md) · needs: Deploy and debug the sample app on kind
4. [Helm — quick primer](../helm/notes/0000-primer-helm.md)
5. [Package the sample app as a Helm chart](../learn/05-kubernetes-gitops/05-helm-chart-sample-app.md) · needs: Helm — quick primer, Environment overlays with Kustomize
6. [Argo CD — quick primer](../argocd/notes/0000-primer-argocd.md)
7. [Deploy per environment from Git with Argo CD](../learn/05-kubernetes-gitops/07-argocd-gitops.md) · needs: Argo CD — quick primer, Package the sample app as a Helm chart, Promote a change from dev to prod

## Stage 6: Policy, secrets and runtime

1. [Rego basics and testing policies](../learn/06-policy-secrets-runtime/01-rego-basics.md) · needs: Deploy and debug the sample app on kind, YAML, JSON, jq and regex for security tooling
2. [Reject privileged and root pods with Gatekeeper](../learn/06-policy-secrets-runtime/02-gatekeeper-admission.md) · needs: Rego basics and testing policies, Deploy per environment from Git with Argo CD
3. [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
4. [Deliver the app's secrets from Vault](../learn/06-policy-secrets-runtime/04-vault-k8s-injection.md) · needs: HashiCorp Vault — quick primer, Secrets and access management — concepts, Deploy and debug the sample app on kind
5. [Admit only signed images](../learn/06-policy-secrets-runtime/05-signed-images-only.md) · needs: Sign the image and attach the SBOM with Cosign, Reject privileged and root pods with Gatekeeper
6. [Container and runtime security — concepts](../docs/concepts/container-runtime-security/0000-primer-container-runtime-security.md)
7. [Detect a shell in a container with Falco](../learn/06-policy-secrets-runtime/07-falco-detect-shell.md) · needs: Container and runtime security — concepts, Deploy and debug the sample app on kind

## Stage 7: Observe, respond and capstone

1. [Observability and monitoring — concepts](../docs/concepts/observability-monitoring/0000-primer-observability-monitoring.md)
2. [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
3. [Alert on the app and on security events](../learn/07-observe-respond/03-prometheus-security-alerts.md) · needs: Prometheus — quick primer, Observability and monitoring — concepts, Detect a shell in a container with Falco
4. [A security and SLO dashboard in Grafana](../learn/07-observe-respond/04-grafana-security-dashboard.md) · needs: Alert on the app and on security events
5. [Respond to a vulnerable-dependency incident](../learn/07-observe-respond/05-incident-case-study.md) · needs: A security and SLO dashboard in Grafana, Bring all findings together in DefectDojo
6. [Capstone: a secure delivery pipeline](../learn/07-observe-respond/06-capstone.md) · needs: Respond to a vulnerable-dependency incident, Admit only signed images, Deliver the app's secrets from Vault, Harden a host with an idempotent Ansible playbook, Follow tainted data with CodeQL, Scan the SBOM with Grype and compare with Trivy

## Stage 8: Optional tools

1. [Secret detection with GitGuardian](../learn/08-optional/01-gitguardian-optional.md) · needs: Search the whole history and verify secrets with TruffleHog
2. [Code quality and security with SonarQube](../learn/08-optional/02-sonarqube-optional.md) · needs: Follow tainted data with CodeQL
3. [Dependency and container scanning with Snyk](../learn/08-optional/03-snyk-optional.md) · needs: Keep dependencies patched with Dependabot, Gate the image on Trivy findings in CI
4. [Template-based scanning with Nuclei](../learn/08-optional/04-nuclei-optional.md) · needs: Scan the running app with ZAP
5. [IaC scanning with Terrascan](../learn/08-optional/05-terrascan-optional.md) · needs: Block the public bucket with Checkov
6. [Run the Terraform code with OpenTofu](../learn/08-optional/06-opentofu-optional.md) · needs: Plan, apply and destroy with remote state
7. [Runtime enforcement with Tetragon](../learn/08-optional/07-tetragon-optional.md) · needs: Detect a shell in a container with Falco

## Reference shelf

Background material per tool, for looking things up after the lesson.

| Tool | Folder |
|---|---|
| Linux & Shell Fundamentals | [docs/concepts/linux-shell-fundamentals/](../docs/concepts/linux-shell-fundamentals/) |
| Version Control with Git | [docs/concepts/version-control-with-git/](../docs/concepts/version-control-with-git/) |
| Containers & Orchestration | [docs/concepts/containers-orchestration/](../docs/concepts/containers-orchestration/) |
| CI/CD Pipeline Concepts | [docs/concepts/ci-cd-pipeline-concepts/](../docs/concepts/ci-cd-pipeline-concepts/) |
| Application Security Testing Concepts | [docs/concepts/application-security-testing-concepts/](../docs/concepts/application-security-testing-concepts/) |
| Software Supply Chain Security | [docs/concepts/software-supply-chain-security/](../docs/concepts/software-supply-chain-security/) |
| Infrastructure as Code | [docs/concepts/infrastructure-as-code/](../docs/concepts/infrastructure-as-code/) |
| Configuration Management | [docs/concepts/configuration-management/](../docs/concepts/configuration-management/) |
| Secrets & Access Management | [docs/concepts/secrets-access-management/](../docs/concepts/secrets-access-management/) |
| Container & Runtime Security | [docs/concepts/container-runtime-security/](../docs/concepts/container-runtime-security/) |
| Observability & Monitoring | [docs/concepts/observability-monitoring/](../docs/concepts/observability-monitoring/) |
| Linux | [linux/](../linux/) |
| Git | [git/](../git/) |
| Docker | [docker/](../docker/) |
| GitHub Actions | [github-actions/](../github-actions/) |
| Gitleaks | [gitleaks/](../gitleaks/) |
| TruffleHog | [trufflehog/](../trufflehog/) |
| GitGuardian | [gitguardian/](../gitguardian/) |
| Semgrep | [semgrep/](../semgrep/) |
| CodeQL | [codeql/](../codeql/) |
| SonarQube | [sonarqube/](../sonarqube/) |
| Dependabot | [dependabot/](../dependabot/) |
| Snyk | [snyk/](../snyk/) |
| Trivy | [trivy/](../trivy/) |
| Syft | [syft/](../syft/) |
| Grype | [grype/](../grype/) |
| Cosign | [cosign/](../cosign/) |
| OWASP ZAP | [zap/](../zap/) |
| Nuclei | [nuclei/](../nuclei/) |
| DefectDojo | [defectdojo/](../defectdojo/) |
| Terraform | [terraform/](../terraform/) |
| OpenTofu | [opentofu/](../opentofu/) |
| Checkov | [checkov/](../checkov/) |
| Terrascan | [terrascan/](../terrascan/) |
| tfsec | [tfsec/](../tfsec/) |
| Ansible | [ansible/](../ansible/) |
| Kubernetes | [kubernetes/](../kubernetes/) |
| Kustomize | [kustomize/](../kustomize/) |
| Helm | [helm/](../helm/) |
| Argo CD | [argocd/](../argocd/) |
| OPA / Gatekeeper | [opa/](../opa/) |
| HashiCorp Vault | [vault/](../vault/) |
| Falco | [falco/](../falco/) |
| Tetragon | [tetragon/](../tetragon/) |
| Prometheus | [prometheus/](../prometheus/) |
| Grafana | [grafana/](../grafana/) |
