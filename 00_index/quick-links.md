# Quick Links

## I need to...

### Scan infrastructure as code

- [Checkov IaC scanner primer](../checkov/notes/0000-primer-checkov.md)
- [Checkov deep Terraform plan scan](../checkov/scripts/deep-terraform-plan-scan.sh)
- [Checkov custom policy validation](../checkov/scripts/validate-policies.sh)
- [Checkov no-public-bucket policy](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)
- [Public-read S3 bucket target](../checkov/configs/public-bucket/main.tf)
- [tfsec Terraform security scanner primer](../tfsec/notes/0000-primer-tfsec.md)
- [Terrascan IaC scanner primer](../terrascan/notes/0000-primer-terrascan.md)
- [IaC scanning with Terrascan](../learn/08-optional/05-terrascan-optional.md) — Optional lesson: install Terrascan and run a first IaC scan.
- [OPA policy engine primer](../opa/notes/0000-primer-opa.md)
- [OPA Rego basics](../learn/06-policy-secrets-runtime/01-rego-basics.md)
- [Semgrep SAST primer](../semgrep/notes/0000-primer-semgrep.md)

### Detect secrets in code and git history

- [TruffleHog secret scanner primer](../trufflehog/notes/0000-primer-trufflehog.md)
- [TruffleHog first secret scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- [Gitleaks secret scanner primer](../gitleaks/notes/0000-primer-gitleaks.md)
- [Gitleaks first scan script](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- [GitGuardian secrets platform primer](../gitguardian/notes/0000-primer-gitguardian.md)
- [Secret detection with GitGuardian](../learn/08-optional/01-gitguardian-optional.md) — Detect secrets and leaks with the GitGuardian platform
- [GitGuardian pre-commit hook](../gitguardian/scripts/pre-commit-hook-ggshield.sh)
- [Vault secrets management primer](../vault/notes/0000-primer-vault.md)

### Generate SBOMs and scan for vulnerabilities

- [Syft SBOM generation primer](../syft/notes/0000-primer-syft.md)
- [Generate multi-format SBOMs](../syft/scripts/gen-multi-format-sboms.sh)
- [Grype vulnerability scanner primer](../grype/notes/0000-primer-grype.md)
- [Grype + Syft integration guide](../grype/docs/grype-syft-integration-guide.md)
- [Trivy scanner primer](../trivy/notes/0000-primer-trivy.md)
- [Trivy container vulnerability scan](../trivy/scripts/container-vuln-scan.sh)

### Scan applications (SAST/DAST)

- [CodeQL semantic analysis primer](../codeql/notes/0000-primer-codeql.md)
- [SonarQube quality and security primer](../sonarqube/notes/0000-primer-sonarqube.md)
- [OWASP ZAP DAST primer](../zap/notes/0000-primer-zap.md)
- [Code quality and security with SonarQube](../learn/08-optional/02-sonarqube-optional.md) — Track code quality and security with SonarQube
- [Nuclei template scanner primer](../nuclei/notes/0000-primer-nuclei.md)
- [Template-based scanning with Nuclei](../learn/08-optional/04-nuclei-optional.md) — Optional lesson: YAML templates, severity filtering, CI integration.
- [Snyk dependency and container security primer](../snyk/notes/0000-primer-snyk.md)
- [Dependency and container scanning with Snyk](../learn/08-optional/03-snyk-optional.md) — Scan dependencies and containers for vulnerabilities with Snyk

### Build and sign container images

- [Docker primer](../docker/notes/0000-primer-docker.md)
- [First custom Docker image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)
- [Multi-service Docker Compose app](../docker/scripts/build-multi-service-compose-app.sh)
- [Docker Compose production manifest](../docker/manifests/docker-compose-production.yaml)
- [Cosign container signing primer](../cosign/notes/0000-primer-cosign.md)
- [Install Cosign and run a first signing command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md)
- [Sign and verify an image (snippet)](../cosign/snippets/first-cosign-sign-verify-image.sh)
- [Cosign key management workflow](../cosign/scripts/cosign-key-management-workflow.sh)

### Set up CI/CD and GitOps

- [GitHub Actions primer](../github-actions/notes/0000-primer-github-actions.md)
- [Run your first workflow](../github-actions/notes/2026-10-14-run-first-workflow.md)
- [Trigger a workflow with the gh CLI](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)
- [Sample app CI workflow (shift-left)](../github-actions/configs/sample-app-ci.yml)
- [Argo CD GitOps primer](../argocd/notes/0000-primer-argocd.md)
- [Argo CD app-of-apps multi-env scaffold](../argocd/templates/app-of-apps-multienv/README.md)
- [Dependabot automated updates primer](../dependabot/notes/0000-primer-dependabot.md)

### Manage Kubernetes clusters

- [Kubernetes primer](../kubernetes/notes/0000-primer-kubernetes.md)
- [First pod and service manifest](../kubernetes/manifests/2026-07-15-first-pod-service.yaml)
- [Minimal namespace config](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- [Helm package manager primer](../helm/notes/0000-primer-helm.md)
- [Kustomize YAML customization primer](../kustomize/notes/0000-primer-kustomize.md)
- [Runtime enforcement with Tetragon](../learn/08-optional/07-tetragon-optional.md) — eBPF-based runtime security enforcement on Kubernetes

### Write and test infrastructure code

- [Terraform primer](../terraform/notes/0000-primer-terraform.md)
- [Small Terraform module from scratch](../terraform/configs/small-module-from-scratch.hcl)
- [OpenTofu primer](../opentofu/notes/0000-primer-opentofu.md)
- [Ansible infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- [Ansible bootstrap target node](../ansible/scripts/bootstrap-target-node.sh)
- [Run IaC with OpenTofu](../learn/08-optional/06-opentofu-optional.md) — Run Terraform-compatible IaC with OpenTofu instead of Terraform

### Manage secrets and access

- [Vault KV CRUD operations](../vault/scripts/vault-kv-crud.sh)
- [Vault PKI workflow](../vault/scripts/vault-pki-workflow.sh)
- [Vault secrets engine selection guide](../vault/docs/vault-secrets-engine-selection-guide.md)
- [Vault Agent auto-auth on Kubernetes](../vault/docs/vault-agent-auto-auth-kubernetes.md)

### Monitor and observe systems

- [Prometheus metrics primer](../prometheus/notes/0000-primer-prometheus.md)
- [Prometheus first query log](../prometheus/notes/2026-10-14-first-query-log.md)
- [Grafana dashboard primer](../grafana/notes/0000-primer-grafana.md)
- [Grafana dashboard provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml)
- [Grafana first datasource query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- [Grafana security dashboard lesson](../learn/07-observe-respond/04-grafana-security-dashboard.md) — Build a security and SLO dashboard in Grafana
- [Respond to a vulnerable-dependency incident](../learn/07-observe-respond/05-incident-case-study.md) — Trace a CVE into DefectDojo, patch, rescan, close the finding
- [Capstone: a secure delivery pipeline](../learn/07-observe-respond/06-capstone.md) — Pull together secrets, SAST, SCA, SBOM, signing, IaC, GitOps, Vault, Falco and DefectDojo
- [Grafana security SLO dashboard config](../grafana/configs/security-slo-dashboard.json) — Grafana security and SLO dashboard definition
- [Falco runtime security primer](../falco/notes/0000-primer-falco.md)
- [Tetragon eBPF runtime primer](../tetragon/notes/0000-primer-tetragon.md)

### Triage findings and respond

- [DefectDojo vulnerability management primer](../defectdojo/notes/0000-primer-defectdojo.md)
- [Wired DefectDojo into triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md)
- [Product and scan import script](../defectdojo/scripts/product-scan-import.py)

### Manage environments and assets

- [Managing environments guide](../environments/docs/managing-environments.md)
- [Environment promotion script](../environments/scripts/promote-environment.sh)
- [Asset tracking config](../assets/configs/asset-tracking-config.yaml)
- [Asset inventory collector](../assets/scripts/asset-inventory-collector.py)
