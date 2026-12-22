# Quick Links

## I need to...

### Scan infrastructure as code
- [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md) — Checkov IaC scanner primer — first scan and custom policies.
- [Deep Checkov Terraform plan analysis with CI/CD gating](../checkov/scripts/deep-terraform-plan-scan.sh) — Deep Terraform plan scan with CI/CD gating.
- [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md) — Terrascan IaC scanner primer — Rego-based static analysis.
- [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md) — tfsec Terraform security scanner primer — HCL misconfiguration checks.
- [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md) — OPA policy engine primer — Rego policies and Gatekeeper admission control.

### Detect secrets in code and git history
- [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md) — TruffleHog secret scanner primer — regex and entropy detection.
- [First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh) — First TruffleHog secret scan on a local repo.
- [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md) — Gitleaks secret scanner primer — TOML rules and pre-commit modes.
- [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md) — GitGuardian secrets platform primer — ggshield CLI and policies.
- [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md) — Vault secrets management primer — KV, dynamic secrets, and sealing.
- [Minimal Vault KV CRUD — write, read, list, delete secrets](../vault/scripts/vault-kv-crud.sh) — Vault KV CRUD operations — read, write, delete secrets.

### Generate SBOMs and scan for vulnerabilities
- [Syft — quick primer](../syft/notes/0000-primer-syft.md) — Syft SBOM generation primer — CycloneDX, SPDX, and Syft JSON output.
- [Grype — quick primer](../grype/notes/0000-primer-grype.md) — Grype vulnerability scanner primer — CVE matching for images and filesystems.
- [Grype + Syft integration guide](../grype/docs/grype-syft-integration-guide.md) — Grype + Syft integration guide for container SBOM workflows.
- [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md) — Trivy scanner primer — containers, configs, and filesystems.
- [Scan a Docker image with Trivy and print the vulnerability report](../trivy/snippets/scan-docker-image.sh) — Scan a Docker image with Trivy.

### Scan applications (SAST/DAST)
- [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md) — Semgrep SAST primer — pattern-based code scanning.
- [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md) — CodeQL semantic analysis primer — treat code as data with QL queries.
- [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md) — OWASP ZAP DAST primer — baseline and active scanning.
- [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md) — SonarQube quality and security primer — Quality Gates and issues.

### Build and sign container images
- [Docker — quick primer](../docker/notes/0000-primer-docker.md) — Docker quick primer — images, containers, and Compose.
- [First Custom Image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile) — First custom Docker image — a first look at a Dockerfile.
- [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md) — Cosign container signing primer — keyless signing and verification.
- [First Cosign Sign Verify Image](../cosign/snippets/first-cosign-sign-verify-image.sh) — Sign and verify a container image (snippet).

### Set up CI/CD and GitOps
- [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md) — GitHub Actions quick primer — workflows, runners, events.
- [Argo CD — quick primer](../argocd/notes/0000-primer-argocd.md) — Argo CD GitOps primer — install and deploy your first app.
- [ArgoCD App of Apps — Multi-Environment GitOps Scaffold](../argocd/templates/app-of-apps-multienv/README.md) — Argo CD app-of-apps multi-env scaffold.
- [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md) — Dependabot automated updates primer — version bumps and security alerts.

### Manage Kubernetes clusters
- [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md) — Kubernetes primer — pods, deployments, services, namespaces.
- [Helm — quick primer](../helm/notes/0000-primer-helm.md) — Helm package manager primer — charts, releases, values.
- [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md) — Kustomize YAML customization primer — bases and overlays.
- [Falco — quick primer](../falco/notes/0000-primer-falco.md) — Falco runtime security primer — anomaly detection in containers.

### Write and test infrastructure code
- [Terraform — quick primer](../terraform/notes/0000-primer-terraform.md) — Terraform quick primer — state, providers, variables, modules.
- [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md) — OpenTofu primer — the open-source Terraform fork.
- [How I wired Ansible into my infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md) — Ansible infrastructure workflow — wired into a real provisioning flow.
- [Bootstrap Target Node](../ansible/scripts/bootstrap-target-node.sh) — Ansible bootstrap target node — prepare a host for management.

### Manage secrets and access
- [Vault Pki Workflow](../vault/scripts/vault-pki-workflow.sh) — Vault PKI workflow — issue and revoke TLS certificates.
- [Vault Secrets Engine Selection Guide](../vault/docs/vault-secrets-engine-selection-guide.md) — Vault secrets engine selection guide — KV, database, cloud, PKI.

### Monitor and observe systems
- [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md) — Prometheus metrics primer — scrape, PromQL, alerts.
- [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md) — Grafana dashboard primer — panels, data sources, variables.
- [Dashboard Provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml) — Grafana dashboard provisioning config.

### Triage findings and respond
- [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md) — DefectDojo vulnerability management primer — products, engagements, findings.
- [How I wired DefectDojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md) — Wired DefectDojo into a triage workflow — scanner ingestion.
- [Product Scan Import](../defectdojo/scripts/product-scan-import.py) — Product and scan import script — upload scan results to DefectDojo.

### Manage environments and assets
- [Managing environments](../environments/docs/managing-environments.md) — Managing environments guide — dev/staging/prod promotion.
- [Promote Environment](../environments/scripts/promote-environment.sh) — Environment promotion script — move changes between tiers.
- [Asset Tracking Config](../assets/configs/asset-tracking-config.yaml) — Asset tracking config — canonical index of infrastructure assets.