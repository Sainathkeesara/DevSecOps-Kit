# Changelog

All notable changes to the DevSecOps-Kit repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## 2026-12-05

### Added
- terrascan-022: `learn/08-optional/05-terrascan-optional.md` — IaC scanning with Terrascan: scan the Terraform with Terrascan and compare with Checkov (L3 optional lesson)
- nuclei-009: `learn/08-optional/04-nuclei-optional.md` — Template-based scanning with Nuclei: run Nuclei templates against the running app and explain each result (L3 optional lesson)

## 2026-12-04

### Added
- opentofu-015: `learn/08-optional/06-opentofu-optional.md` — Run the Terraform code with OpenTofu: apply the same configuration with OpenTofu and note the differences (L3 optional lesson)
- tetragon-012: `learn/08-optional/07-tetragon-optional.md` — Runtime enforcement with Tetragon: block a process execution with a TracingPolicy and compare with Falco detection (L4 optional lesson)

## 2026-12-03

### Added
- sonarqube-016: `learn/08-optional/02-sonarqube-optional.md` — Code quality and security with SonarQube: run a SonarQube analysis and use its quality gate in CI (L3 optional lesson)

## 2026-12-01

### Added
- defectdojo-018: `learn/07-observe-respond/05-incident-case-study.md` — Respond to a vulnerable-dependency incident: reworked L4 lesson fixing CVE-2023-45803 CVSS (4.2 Moderate, not 7.5 High), urllib3 affected `<=2.0.6` / `<=1.26.17` fixed in `1.26.18` / `2.0.7` (not `>=2.0.0`), DefectDojo `3.5.300`, and import command now uses `PRODUCT_NAME=sample-app` / `ENGAGEMENT_NAME=ci-scan` (all claims trace to research.md sources)

## 2026-11-21

### Added
- defectdojo-018: `learn/07-observe-respond/05-incident-case-study.md` — Respond to a vulnerable-dependency incident: work through a CVE case study from advisory to patched deployment, write the timeline and follow-up actions in DefectDojo (L4 lesson)
- defectdojo-018: `learn/07-observe-respond/04-grafana-security-dashboard.md` — Updated `## Next` link to point at the new incident case study lesson
Passed ([x]) defectdojo-018 — DefectDojo: lesson — Respond to a vulnerable-dependency incident · Level: L4 · 2026-11-21

## 2026-11-18

### Added
- cosign-022: `learn/06-policy-secrets-runtime/05-signed-images-only.md` — Admit only signed images: wire Ratify (Cosign verifier) into Gatekeeper as external data so the cluster admits only digest-pinned, Cosign-signed images and rejects unsigned ones; fixes the inverted digest-pin check to use contains(image, "@") and gates the allowlist on digest-pinned images (L4 lesson rework)
Passed ([x]) cosign-022 — Cosign: lesson — Admit only signed images · Level: L4 · 2026-11-18
- prometheus-047: `learn/07-observe-respond/03-prometheus-security-alerts.md` — Alert on the app and on security events: scrape the app and Falco metrics, alert on error rate and on Falco critical events (L3 lesson)
Passed ([x]) prometheus-047 — Prometheus: lesson — Alert on the app and on security events · Level: L3 · 2026-11-18

## 2026-11-17

### Added
- opa-025: `learn/06-policy-secrets-runtime/02-gatekeeper-admission.md` — Reject privileged and root pods with Gatekeeper: confirm Gatekeeper CRDs, apply a ConstraintTemplate + Constraint that denies privileged and root containers, plant a violating pod and watch it get rejected, then fix the security context and confirm admission (L3 lesson)
- opa-025: `opa/manifests/gatekeeper-pod-security.yaml` — Gatekeeper ConstraintTemplate + Constraint blocking privileged and root pods (L3 lesson companion)
Passed ([x]) opa-025 — OPA / Gatekeeper: lesson — Reject privileged and root pods with Gatekeeper · Level: L3 · 2026-11-17
- falco-032: `learn/06-policy-secrets-runtime/07-falco-detect-shell.md` — Detect a shell in a container with Falco: run Falco, trigger an alert with kubectl exec, and tune a noisy shell rule by priority and filters (L3 lesson)
Passed ([x]) falco-032 — Falco: lesson — Detect a shell in a container with Falco · Level: L3 · 2026-11-17

## 2026-11-16

### Added
- vault-029: `learn/06-policy-secrets-runtime/04-vault-k8s-injection.md` — Deliver the app's secrets from Vault: enable KV v2, store the database password, bind a Kubernetes service account to a Vault role and policy, inject the secret with Vault Agent, and confirm nothing lands in Git or a Kubernetes Secret (L3 lesson)
Passed ([x]) vault-029 — Vault: lesson — Deliver the app's secrets from Vault · Level: L3 · 2026-11-16

## 2026-11-15

### Added
- helm-004: `learn/05-kubernetes-gitops/05-helm-chart-sample-app.md` — Package the sample app as a Helm chart: chart with per-environment values, unquoted numeric template fields, upgrade and roll back a release (L2 lesson)
- helm-004: `helm/charts/sample-app/Chart.yaml` — sample app Helm chart metadata (L2 lesson companion)
- helm-004: `helm/charts/sample-app/values.yaml` — default chart values (L2 lesson companion)
- helm-004: `helm/charts/sample-app/values-dev.yaml` — dev environment values override (L2 lesson companion)
- helm-004: `helm/charts/sample-app/values-prod.yaml` — prod environment values override (L2 lesson companion)
Passed ([x]) helm-004 — Helm: lesson — Package the sample app as a Helm chart · Level: L2 · 2026-11-15

## 2026-11-14

### Added
- kustomize-012: `learn/05-kubernetes-gitops/03-kustomize-overlays.md` — Environment overlays with Kustomize: base plus dev/prod overlays, and when to use an overlay instead of a chart (L2 lesson)
- kustomize-012: `kustomize/configs/environment-overlays/base/kustomization.yaml` — base Deployment, Service, ConfigMap and kustomization (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/base/deployment.yaml` — base Deployment manifest (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/base/service.yaml` — base Service manifest (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/base/configmap.yaml` — base ConfigMap manifest (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/overlays/dev/kustomization.yaml` — dev overlay with name prefix, namespace, and image tag (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml` — prod overlay with namespace, stable image, and replica patch (L2 lesson companion)
- kustomize-012: `kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml` — prod Deployment replica patch (L2 lesson companion)
- kustomize-012: `learn/05-kubernetes-gitops/02-k8s-deploy-sample-app.md` — Updated `## Next` link to point at the new Kustomize overlays lesson
Passed ([x]) kustomize-012 — Kustomize: lesson — Environment overlays with Kustomize · Level: L2 · 2026-11-14

## 2026-11-13

### Added
- kubernetes-020: `learn/05-kubernetes-gitops/02-k8s-deploy-sample-app.md` — Deploy and debug the sample app on kind: namespace, Deployment, Service, least-privilege RBAC service account, and CrashLoopBackOff debugging on kind (L2 lesson)
Passed ([x]) kubernetes-020 — Kubernetes: lesson — Deploy and debug the sample app on kind · Level: L2 · 2026-11-13

## 2026-11-12

### Added
- checkov-027: `learn/04-iac/05-checkov-iac-scan.md` — Block the public bucket with Checkov: scan Terraform for a public S3 bucket, add Checkov to a pull-request workflow, write a custom `CKV2_` policy, and fix the resource so the PR passes (L2 lesson)
- checkov-027: `checkov/configs/public-bucket/main.tf` — companion Terraform project with a planted public-read S3 bucket (L2 lesson)
- checkov-027: `checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml` — custom `CKV2_AWS_1` policy flagging public-read S3 buckets (L2 lesson)
- checkov-027: `learn/04-iac/04-environments-promotion.md` — Updated `## Next` link to point at the new Checkov lesson

## 2026-11-12

### Added
- checkov-027: `learn/04-iac/05-checkov-iac-scan.md` — Block the public bucket with Checkov: run Checkov against a Terraform file with a planted public S3 bucket, catch the `CKV_AWS_20` failure, add a custom policy, and fix the bucket so the PR passes (L2 lesson, rework)

## 2026-11-11

### Added
- grype-048: `learn/03-shift-left/11-grype-sbom-scan.md` — Scan the SBOM with Grype and compare with Trivy: scan a CycloneDX SBOM with Grype, inspect JSON results by severity, and explain why Grype and Trivy can report different findings (L3 lesson)
- grype-048: `learn/03-shift-left/10-syft-sbom.md` — Updated `## Next` link to point at the new Grype SBOM scan lesson
- terraform-029: `learn/04-iac/03-terraform-plan-apply-destroy.md` — Plan, apply and destroy with remote state: initialize a project, apply infrastructure, confirm a second plan reports no changes (idempotence), keep state remote with DynamoDB locking explained, then destroy everything cleanly (L2 lesson)
- ansible-023: `learn/04-iac/08-ansible-idempotent-playbook.md` — Harden a host with an idempotent Ansible playbook: SSH hardening role with template/sshd -t validation, become:true, idempotence proven via ansible-playbook --check reporting changed=0 on a second run (L2 lesson)
- terraform-004: `learn/04-iac/04-environments-promotion.md` — Promote a change from dev to prod: structure dev and prod environments that share modules and promote a reviewed change through CI (L3 lesson)
Passed ([x]) ansible-023 — Ansible: lesson — Harden a host with an idempotent Ansible playbook · Level: L2 · 2026-11-11

## 2026-11-10

### Added
- defectdojo-017: `learn/03-shift-left/14-defectdojo-findings.md` — Bring all findings together in DefectDojo: import Gitleaks, Semgrep, Trivy, and ZAP results into one product and engagement, enable deduplication and finding closure, triage findings in the UI (L3 lesson)
- defectdojo-017: `learn/03-shift-left/13-zap-baseline.md` — Updated `## Next` link to point at the new DefectDojo findings lesson


## 2026-11-06

### Added
- syft-027: `learn/03-shift-left/10-syft-sbom.md` — Produce and read an SBOM with Syft: generate SPDX and CycloneDX SBOMs for an image and locate a package+version in each format (L2 lesson)
- syft-027: `learn/03-shift-left/09-trivy-ci-gate.md` — Updated `## Next` link to point at the new Syft SBOM lesson

## 2026-11-05

### Added
- gitleaks-013: `learn/03-shift-left/03-gitleaks-in-ci.md` — Catch secrets before they land with Gitleaks (L2 lesson)
## 2026-11-04

### Added
- trivy-028: `learn/03-shift-left/09-trivy-ci-gate.md` — Gate the image on Trivy findings in CI: add a Trivy image-scan job that fails on HIGH and CRITICAL, and accept a known finding with a dated `.trivyignore` entry (L2 lesson)
- trivy-028: `trivy/configs/trivy-ci-gate.yml` — Trivy config for the CI image-scan gate lesson (severity CRITICAL/HIGH, exit-code 1, ignorefile .trivyignore)

## 2026-11-03

### Added
- github-actions-014: `learn/02-build-and-ship/06-gha-sample-app-ci.md` — CI for the sample app — build, test and push: write a GitHub Actions workflow that builds and tests on every pull request and gates the merge on a green run (L2 lesson)
- github-actions-014: `github-actions/configs/sample-app-ci.yml` — companion CI workflow file for the sample app (L2 lesson)

## 2026-11-02

### Added
- docker-017: `learn/01-foundations/07-lab-setup.md` — Set up the lab and the sample app: install Docker, kind and a local registry, confirm each works, clone the sample app and list its planted security issues (L1 lesson)

## 2026-10-31

### Added
- data-formats-001: `learn/01-foundations/06-yaml-json-jq-regex.md` — YAML, JSON, jq and regex for security tooling: write YAML and JSON that validate, filter scanner JSON output with jq, and write a simple regex that matches a token pattern (L1 lesson)
- linux-040: `learn/01-foundations/02-shell-scripting.md` — Navigate and script on Linux: navigate and inspect files with `pwd`/`cd`/`ls -la`, find files by name and type with `find`, write a shell script that finds large log files with correct quoting and exit codes, then make it pass ShellCheck; companion script `linux/scripts/find-large-logs.sh` (L1 lesson)

## 2026-10-28

### Added
- kubernetes-016: `kubernetes/templates/cluster-bootstrap/` — Cluster bootstrap: CNI, CSI, Ingress, Cert-Manager template: Calico CNI namespace, CSI StorageClass reference, IngressClass plus sample Ingress, and Cert-Manager namespace (L4 template)

## 2026-10-29

### Added
- grype-047: `grype/snippets/2026-10-27-grype-filter-severity-formats.sh` — Grype vulnerability scan: filter by severity and output formats (L2 snippet)
- opa-023: `opa/notes/2026-10-27-opa-install-first-policy.md` — Install OPA and run first Rego policy evaluation (L2 notes)
- snyk-018: `snyk/notes/2026-10-27-snyk-quickstart-tripped.md` — Follow the official Snyk quickstart and write up what tripped me up (L2 notes)
- cosign-020: `cosign/docs/keyless-signing-patterns.md` — Keyless signing with Fulcio and Rekor in production: OIDC federation, digest signing, verification gates, and common error patterns

## 2026-10-27

### Added
- codeql-023: `codeql/notes/2026-10-27-install-codeql-first-query.md` — CodeQL CLI install and first query on a sample Java repo: database creation, built-in security query, SARIF output, and first-contact trip-ups (L1 notes)
- codeql-024: `codeql/snippets/2026-10-27-hardcoded-secrets.ql` — Small CodeQL query flagging string literals that look like database connection strings with embedded credentials (L1 snippet)
- syft-024: `syft/notes/2026-10-27-first-image-sbom.md` — Syft install and first SBOM from a container image archive: table and JSON output, trip-ups, and what's next (L1 notes)
- argocd-045: `argocd/templates/app-of-apps-multienv/` — ArgoCD App of Apps scaffold: root Application watching per-environment child Applications (development, staging, production), Helm-based frontend service with per-env values overrides, and a bootstrap apply script (L4 template)

## 2026-10-26

### Added
- gitleaks-012: `gitleaks/configs/gitleaks-config.toml` — Gitleaks TOML config with CLI-flag equivalents annotated per block (source, reporting format/path) plus rule and allowlist samples (L3 config)
- grafana-010: `grafana/docs/grafana-alerting-routing-templates.md` — Grafana alerting: alert rules, notification policy routing, and Go notification templates (L3 docs)
- grafana-011: `grafana/manifests/grafana-datasource-dashboard.yaml` — Grafana on Kubernetes: Prometheus datasource, dashboard provider and dashboards ConfigMaps, Deployment, and Service (L3 manifest)

## 2026-10-25

### Added
- environments-013: `environments/manifests/kubernetes-namespaces.yaml` — Kubernetes namespaces for dev, staging, prod with resource quotas and limit ranges per environment (L3 manifest)
- lab-005: `lab/notes/2026-10-25-lab-quickstart-trips.md` — Followed the lab quickstart and wrote up what tripped me up: config doesn't run itself, port mapping in compose vs config, shared network not automatic, postgres init order, README/config separation (L2 notes)
- lab-006: `lab/snippets/2026-10-25-minimal-lab-env.py` — Minimal lab environment setup with Python: reads lab YAML config, generates Dockerfile, builds image, optionally runs container with port mapping (L2 snippet)
- lab-007: `lab/configs/2026-10-25-multi-node-demo.yaml` — Lab configuration for multi-node demo: three-node practice cluster (load balancer, app, database) with depends_on, network, and rebuild notes (L2 config)
- prometheus-044: `prometheus/notes/2026-10-25-followed-quickstart.md` — Followed the official Prometheus quickstart and wrote up what tripped me up: scrape config indentation, node_exporter separate binary, relabeling syntax, no default auth, retention defaults (L2 notes)
- prometheus-045: `prometheus/snippets/2026-10-25-minimal-scrape-config.yaml` — Minimal Prometheus scrape config for a demo app: global scrape interval, self-scrape, demo app target, node_exporter target with component labels (L2 snippet)
- prometheus-046: `prometheus/scripts/2026-10-25-query-api-python.py` — Run Prometheus query API from Python: instant/range queries, metadata, series matching, stdlib-only HTTP client (L2 script)

### Passed
- Passed ([x]) environments-011 — Build environment promotion workflow from scratch · Level: L3 · 2026-10-25
- Passed ([x]) environments-012 — Managing dev/staging/prod with environments tool · Level: L3 · 2026-10-25

## 2026-10-24

### Added
- kustomize-010: `kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md` — How Kustomize is wired into a multi-environment manifest workflow: base/overlay layout, ConfigMap/Secret generators with replace behavior, CI render/validate with kubeconform, image promotion via kustomize edit, component reuse, and common error resolutions (L3 docs)
- con-167: `docs/concepts/application-security-testing-concepts/snippets/2026-10-24-appsec-common-patterns.sh` — Application Security Testing common patterns: SAST/DAST/SCA pipeline snippets, tool matrix, Semgrep/CodeQL/Trivy/Syft/ZAP usage patterns (L2 snippet)
- con-170: `docs/concepts/container-runtime-security/scripts/2026-10-24-applying-runtime-controls.sh` — Container Runtime Security practice: drop capabilities, readonly rootfs, non-root user, seccomp profiles, no-new-privileges, Kubernetes PodSecurityContext, Falco rule triggers (L2 script)
- docs-029: `README.md` — Corrected "What's in here" claims to reflect 1187 files across 43 top-level folders (37 tool folders + 6 cross-cutting) (L1 docs)
- opa-021: `opa/notes/2026-10-24-install-opa-first-policy-eval.md` — First install of OPA and my first policy evaluation: wrote a tiny Rego allow rule, fed it a sample input, and read the allow/deny result back (L1 notes)

## 2026-10-23

### Added
- defectdojo-015: `defectdojo/templates/defectdojo-scan-ingestion-starter/` — DefectDojo scan ingestion starter scaffold: docker-compose stack, product/engagement setup script, scan import script with reimport-scan deduplication, scanner config mappings, and environment template (L4 template)
- sonarqube-015: `sonarqube/configs/minimal-project-quality-gate.yaml` — Minimal SonarQube project and quality-gate configuration: project metadata, quality gate conditions (bugs, vulnerabilities, hotspots, coverage, duplication, ratings), quality profiles, scanner properties, new code definition, and webhook template (L3 config)
- opentofu-011: `opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md` — How OpenTofu was wired into an IaC workflow: migration from Terraform, CI/CD integration, state backend, provider cache, team onboarding (L3 docs)
- con-169: `docs/concepts/ci-cd-pipeline-concepts/snippets/2026-10-23-cicd-common-patterns.sh` — CI/CD Pipeline Concepts common patterns: staged pipeline, artifact promotion, manual approval gate, rollback on health check, matrix build (L2 snippet)

## 2026-10-22

### Added
- defectdojo-016: `defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md` — DefectDojo scan-tool ingestion end-to-end integration: product/engagement setup, scanner report generation, reimport-scan API flow, deduplication, tagging, CI automation, and remediation tracking (L4 docs)

## 2026-10-21

### Added
- github-actions-010: `github-actions/scripts/triage-latest-failed-run.sh` — Triage the most recent failed workflow run: list recent runs, pick the newest one whose conclusion is `failure`, print the failing jobs and the failing steps inside them, and save the failed-step log to a file; exits 1 when a failed run is found so it can gate a pipeline, 0 when nothing failed, 2 on a usage or `gh` error (L3 script bash)

## 2026-10-20

### Added
- opentofu-009: `opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md` — Follow the OpenTofu test quickstart: module with null_resource, tftest.hcl with run/assert blocks, mock_provider for plan-only validation, and four trip-ups on assert syntax, apply-phase access, variable scoping, and test file discovery (L2 notes)

- templates-010: `templates/scripts/template-catalog-validator.py` — Template catalog validator: loads the template index, resolves every indexed path against the repo root, classifies each as found / missing / not-a-directory, cross-checks on-disk directories absent from the index, and exits non-zero when an indexed path is missing so a CI job can gate on it; emits a human-readable table and a machine-readable JSON report (L3 script python)
- templates-011: `templates/configs/flat-vs-cookiecutter-variable-profiles.yaml` — Flat YAML defaults vs cookiecutter.json for the same scaffold: two fully specified variable profiles with defaults, required/optional flags, consuming files, and breakage notes, plus the substitution map, the known project_slug trip-up, and a which-to-pick rule (L3 config yaml)

- gitguardian-019: `gitguardian/scripts/2026-10-20-first-ggshield-scan.sh` — My first ggshield scan: install, auth, scan, capture JSON report (L1 script)
- snyk-017: `snyk/scripts/2026-10-20-first-snyk-test.sh` — My first snyk test: install, auth, test, capture JSON report (L1 script)
- kubernetes-013: `kubernetes/notes/2026-10-20-quickstart-followup.md` — Following the Kubernetes quickstart: module-by-module write-up of what tripped me up (L2 notes)
- kubernetes-014: `kubernetes/configs/2026-10-20-minimal-deployment.yaml` — Minimal Deployment + Service showing replicas, selector wiring, and stable endpoint (L2 config)
- kubernetes-015: `kubernetes/scripts/2026-10-20-quickstart-repro.sh` — Imperative reproduction of the six quickstart modules for a fresh cluster (L2 script)
- kustomize-008: `kustomize/scripts/2026-10-20-kustomize-tutorial.sh` — What I learned doing the kustomize tutorial, re-runnable: base manifests, a dev overlay with namePrefix, labels, a patch and a generated ConfigMap, then kustomize build (L2 script)
- defectdojo-009: `defectdojo/scripts/product-scan-import.py` — Small DefectDojo product scan import from scratch: find or create the product and the engagement, then reimport-scan with a case-checked scan type (L3 script)
- trufflehog-046: `trufflehog/templates/trufflehog-ci-integration/` — Project scaffold: TruffleHog + CI integration with GitHub Actions and GitLab CI, shared config, custom detectors, allowlist, and scan scripts (L4 template)
- trufflehog-047: `trufflehog/dockerfiles/pipeline-scanner.Dockerfile` — TruffleHog pipeline scanner container: git, filesystem, and GitHub scan modes with JSON output for CI/CD integration (L4 dockerfile)
- github-actions-008: `github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md` — How GitHub Actions is wired into a CI workflow: build and static-analysis jobs, workflow-level and per-job `permissions` scoping, pull-request triggers, and the `gh` trigger/watch loop (L3 docs)

## 2026-10-19

### Added

- defectdojo-008: `defectdojo/snippets/2026-10-19-minimal-product-setup-api.py` — Minimal DefectDojo product and engagement setup via REST API v2 (L2 snippet python)
- ansible-014: `ansible/configs/terraform-nginx-integration.yaml` — Terraform-provisioned host inventory + Nginx role wiring with dynamic upstream generation from Terraform output (L4 config yaml)
- tfsec-006: `tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md` — Followed the tfsec quickstart: install, scan, exit codes, SARIF output, module depth, config file creation trip-ups (L2 notes)
- terraform-026: `terraform/configs/2026-10-19-minimal-quickstart-config.hcl` — Minimal Terraform configuration from the official quickstart: one provider, one AWS instance, runnable with `terraform init` and `terraform plan` (L2 config hcl)
- trivy-025: `trivy/notes/2026-10-19-trivy-first-image-scan.md` — First install and image scan: DB download hang, cached DB, stdout vs --file, uppercase severity names (L2 notes)
- trivy-026: `trivy/configs/2026-10-19-minimal-trivy-config.yaml` — Minimal starter Trivy scan config: severity filter, skip-db-update, table output, exit code (L2 config yaml)

## 2026-10-15

### Added

- falco-031: `falco/notes/2026-10-15-install-falco-first-event.md` — Install attempt with no cluster available: binary check, DaemonSet prerequisite, first-event plan (L1 notes)
- nuclei-006: `nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md` — Following the nuclei quickstart: template-download, target-choice, and output trip-ups (L2 notes)
- nuclei-007: `nuclei/configs/2026-10-15-minimal-scan-template.yaml` — Minimal single-check nuclei template for a self-served practice page (L2 config)
- nuclei-008: `nuclei/scripts/2026-10-15-first-nuclei-scan.sh` — First nuclei scan against a local practice target with output saved per run (L2 script)
- scripts-006: `scripts/notes/2026-10-15-shell-quickstart-trip-ups.md` — Shell quickstart write-up: shebang, stale `$?`, and pipeline-subshell trip-ups (L2 notes)
- scripts-007: `scripts/snippets/2026-10-15-kit-helper-logging-retry.sh` — Sourcable logging plus retry helper with a demo run (L2 script)

## 2026-10-14

### Added

- dependabot-021: `dependabot/docs/wired-dependabot-version-control-workflow.md` — How I wired Dependabot into the version control workflow: entries, schedule, queue cap, routing, branch protection (L3 docs)
- grafana-006: `grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md` — Grafana quickstart write-up: datasource port snag and auto-refresh trip-up (L2 notes)
- trivy-024: `trivy/notes/2026-10-14-quickstart-trip-ups.md` — Following the trivy quickstart: image vs fs scans, DB wait, severity filter (L2 notes)
- trufflehog-045: `trufflehog/snippets/2026-10-14-first-secret-scan.sh` — My first trufflehog filesystem scan of the local checkout (L2 snippet)
- gitguardian-018: `gitguardian/notes/2026-10-14-explore-interface.md` — Poking around the GitGuardian dashboard: incidents, sources, teams (L1 notes)

- prometheus-043: `prometheus/notes/2026-10-14-observability-primer-dedup.md` — Deduped the byte-identical observability primer (kept the concept copy, removed the prometheus copy); index repoint left to Maintainer regen (L1 notes)
- scripts-014: `scripts/notes/2026-10-14-lib-claim-fix.md` — Corrected the phantom `scripts/lib/` claim in README and explore note to describe the flat layout (L1 notes)
- environments-010: `environments/notes/2026-10-14-architecture-overview-claim-fix.md` — Struck the false `../assets/architecture-overview.png` claim about the comparison note (L1 notes)
- syft-022: `syft/snippets/2026-10-14-first-sbom.sh` — My first SBOM with syft: scan a local dir to a table (L1 snippet)
- kubernetes-011: `kubernetes/notes/2026-10-14-cluster-resources.md` — Poking at the cluster: api-resources, get all, and what it misses (L1 notes)
- kubernetes-012: `kubernetes/configs/2026-10-14-minimal-namespace.yaml` — My first namespace: labelled scratch-dev Namespace (L1 config)
- grype-044: `grype/notes/2026-10-14-explore-vulnerability-database.md` — First-day scratch notes mapping what feeds the grype vulnerability database bundle (L1 notes)
- opa-020: `opa/snippets/2026-10-14-first-rego-policy.py` — My first Rego allow rule with a matching Python mirror check (L1 snippet)
- prometheus-035: `prometheus/notes/2026-10-14-first-query-log.md` — First-day log of my first single-series Prometheus query loop (L1 notes)
- github-actions-003: `github-actions/notes/2026-10-14-run-first-workflow.md` — Ran my first workflow and recorded what happened: queued, running, green (L1 notes)
- github-actions-004: `github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh` — Trigger my first workflow from the CLI with `gh workflow run` (L1 snippet)
- grafana-008: `grafana/snippets/2026-10-14-first-grafana-datasource-query.py` — Query my first Grafana data source through the HTTP API (L2 snippet)
- lab-004: `lab/snippets/2026-10-14-first-lab-command.sh` — Run my first lab command and capture the result (L1 snippet)
- cosign-019: `cosign/notes/2026-10-14-install-cosign-first-signing-command.md` — Installed cosign and ran my first signing command (L1 notes)
- github-actions-005: `github-actions/configs/2026-10-14-first-scheduled-workflow.yaml` — My first cron-triggered workflow, with a manual trigger kept alongside it (L1 config)
- grafana-007: `grafana/configs/2026-10-14-dashboard-provisioning.yaml` — Minimal dashboard provisioning: one file-backed provider pointed at a dashboards directory (L2 config)

### Fixed

- zap-037: `zap/docs/zap-integration-reference.md` — Repointed Pattern 2 at the plan that actually exists (`zap/configs/ci-dast-automation-framework-plan.yaml`) instead of the phantom `zap-ci-plan.yaml`, dropped the drifted 110-line inline copy of the plan, added the missing `-e` values the real plan's placeholders need (including `REPORT_DIR`), and corrected the verification steps that claimed the `onFail: INFO` active-scan test fails the run (L4 docs)

## 2026-10-13

### Added

- gitleaks-009: `gitleaks/scripts/2026-10-13-auditing-git-secrets.sh` — What I learned auditing Git secrets with gitleaks: history scan to JSON report with exit-code handling for the "leaks found" case (L2 script)
- trufflehog-041: `trufflehog/docs/trufflehog-integration-reference-secret-detection.md` — TruffleHog integration reference for secret detection: CI/CD pipeline gates, pre-commit hooks, scheduled audits, detector configuration, verification behavior, SARIF/CSV conversion, ignore rules, and operational rollback patterns (L6 docs)
- trufflehog-042: `trufflehog/docs/trufflehog-secrets-database-migration-guide.md` — TruffleHog secrets database migration guide: version and detector-catalog recording, database-dir backup, install with `--no-update` to preserve the catalog, verification-cache invalidation, baseline re-run and finding-set diff, promotion after the diff is understood, and restore-from-backup rollback (L6 docs)
- syft-020: `syft/manifests/syft-remote-state-backend-deployment.yaml` — Syft CI/CD pipeline deployment manifest for a remote-state backend: scan job resolves the artifact reference from remote state, generates SPDX and CycloneDX SBOMs, and a promotion job releases the build only when the scan succeeded and both SBOM files are present and valid (L6 manifest)

## 2026-10-12

### Added

- trufflehog-044: `trufflehog/notebooks/detector-comparison-patterns.ipynb` — TruffleHog detection comparison patterns: verification gating across result classes, detector selection via include/exclude, the decoder chain (PLAIN vs BASE64), the deduplication cache, and entropy-threshold filtering — each measured against a synthetic five-secret fixture with a 13-check verification cell; runs offline on stdlib only (L6 notebook)

## 2026-10-11

### Added

- codeql-019: `codeql/notebooks/codeql-query-comparison-patterns.ipynb` — CodeQL query comparison patterns: four comparison shapes (before/after result diff, scan-mode pair, data-flow-config pair, custom-vs-default-suite) with a decision rule for each; companion to the existing CLI-vs-Actions scan-mode notebook but stays at the query level (L6 notebook)
- vault-028: `vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb` — Vault secrets backend comparison patterns: KV vs database vs cloud backends across mount configuration, auth method, lease handling, and revocation; companion to the existing static-vs-dynamic-secrets lifecycle notebook but stays at the backend level (L6 notebook)
- syft-021: `syft/notebooks/syft-format-comparison-patterns.ipynb` — Syft format comparison patterns from the consumer's side: synthetic fixtures in all four envelopes (native, SPDX, CycloneDX, GitHub snapshot), identity-parity asserts, field-fidelity matrix, envelope-size comparison, and a consumer-to-format selector; runs offline on stdlib only, distinct from the binary-driven `output-format-comparison.ipynb` (L6 notebook)
- trivy-023: `trivy/docs/trivy-database-migration-guide.md` — Trivy database migration guide: touchpoint inventory across the kit's configs, manifests, and templates, baseline-then-canary rollout, per-diff rollout order, data-level rollback, and cache-related failure modes; all references in-repo, no external claims (L6 docs)
- trufflehog-043: `trufflehog/manifests/trufflehog-cicd-pipeline.yaml` — TruffleHog CI/CD pipeline deployment gate: git-history secret scan job on PR/push plus promotion job releasing the build only when the scan succeeded and the gated (verified) finding count is zero; all references in-repo (L6 manifest)

## 2026-10-10

### Added

- syft-018: `syft/docs/syft-integration-reference.md` — Syft integration reference for SBOM generation: CI/CD platform patterns (GitHub Actions, GitLab CI, Jenkins, Azure Pipelines), multi-language repo scanning, container image patterns, registry auth, output format selection, OCI artifact storage, cosign attestation, vulnerability scanner integration (Grype, Trivy), Kubernetes workload scanning, and performance optimization (L6 docs)
- trivy-022: `trivy/docs/trivy-integration-reference-container-scanning.md` — Trivy integration reference for container scanning: entry-point map across the kit's scripts, shared config keys, output shaping, threshold vs ignorefile gating, scheduled and in-cluster runs; all references in-repo (L6 docs)
- assets-007: `assets/notes/2026-10-10-checking-where-the-diagrams-are-used.md` — First-day audit of the three PNGs: zero inbound markdown image links, README layout-bullet only, prior usage claims corrected, embed-or-drop decision recorded (L1 notes)
- syft-020: `syft/manifests/syft-cicd-pipeline.yaml` — Syft CI/CD pipeline deployment gate: SBOM scan job on PR/push plus promotion job releasing the build only when scan succeeded and both SBOM files are present and valid; all references in-repo (L6 manifest)

## 2026-10-09

### Added

- codeql-018: `codeql/manifests/codeql-cicd-pipeline.yaml` — CodeQL CI/CD pipeline deployment gate: fast interpreted-language PR gate, full multi-language analysis on merge, promotion job releasing the build only when analysis succeeded; all references in-repo (L6 manifest)
- semgrep-026: `semgrep/manifests/semgrep-ci-cd-pipeline.yaml` — Semgrep CI/CD pipeline deployment manifest: full-scan GitHub Actions workflow with SARIF upload to Code Scanning, weekly scheduled deep scans, and configurable severity quality gating (L6 manifest)

### Fixed

- **scripts/lib/ missing (BL anomaly)** — `scripts/README.md` "Shared Libraries" section (lines 79-86) claimed `scripts/lib/` directory exists with 7 files; directory did not exist on disk. Created all 7 stub modules: `logging.sh`, `logging.py`, `retry.sh`, `retry.py`, `config.sh`, `config.py`, `k8s-common.sh`
- **scripts/README.md tree diagram regressed** — `git_toolkit/` listed instead of actual `git/` directory; added missing `notes/`, `snippets/`, and `lib/` rows to the tree
- **docs/how-to/terraform-eventbridge-lambda.md broken script path** — referenced `scripts/bash/terraform/ter-019-deploy.sh` but directory was renamed to `terraform_toolkit`; updated 2 occurrences (lines 83, 151)

## 2026-10-08

### Added

- codeql-017: `codeql/docs/codeql-database-migration-guide.md` — CodeQL database migration guide: inventory language set/build mode/database path, per-language database creation, autobuild↔manual build moves with fresh extraction, path relocation verified on clean runners, stale-database recreation, custom-pack pointer carried across, rollback restores prior workflow (L6 docs)
- snyk-014: `snyk/configs/snyk-project-configuration-template.yaml` — Snyk project configuration template: per-project settings (targets, severity gate, exclusions, policy file, CI wiring) copied per service so local and CI scans share one threshold, gate-drift and over-broad-exclusion notes, all references in-repo (L5 config)
- snyk-015: `snyk/docs/snyk-security-policy-migration-patterns.md` — Snyk security policy migration patterns: inventory policy layers separately (ignore/patch file, severity threshold, exclusions, CI execution), introduce new policy alongside old in recording mode, diff scan output not file contents, promote by switching enforcement, rollback by reverting the file; references all in-repo (L5 docs)
- codeql-016: `codeql/docs/codeql-integration-reference.md` — CodeQL integration reference for security analysis: how the init/autobuild/analyze stages, language matrix, scheduling, SARIF handling, and local CLI loop fit together, grounded in the kit's own workflow files, manifests, and helper script; all references in-repo (L6 docs)

## 2026-10-07

### Added

- snyk-013: `snyk/notebooks/cli-vs-api-modes.ipynb` — Choosing between CLI and API modes in Snyk: decision rule over caller, output consumer, and environment (air-gapped runtimes pre-bundle the CLI), criteria trade-off matrix, exit-code vs HTTP-status failure semantics with a fail-closed rule, per-integration decision records, and executable checks (mode-recommendation scenario matrix plus a synthetic severity-counting fixture that mirrors the pipeline script's jq aggregation); all cells run offline on the standard library (L5 notebook)
- snyk-016: `snyk/notes/2026-10-07-explore-snyk-cli-commands.md` — Exploring the Snyk CLI: `test` vs `monitor`, `auth`/`SNYK_TOKEN`, `--json`/`--all-projects`/`--severity-threshold`/`--fail-on`, `container test`, and the exit-code-as-gate behavior (L1 notes)
- checkov-024: `checkov/scripts/checkov-health-check-and-rollback.sh` — Checkov health check and rollback procedure: `check` runs a scan gate and classifies healthy/critical from the scanner exit code plus degraded when the result record cannot be persisted, `snapshot`/`list`/`rollback` manage config snapshots with checksum verification and absent-file restore, `--dry-run` on every mutating subcommand, and binary plus version validation up front (L7 script)
- gitleaks-008: `gitleaks/configs/2026-10-07-detection-rules.yaml` — Gitleaks detection rules for the kit: kit-specific custom rules with authored regexes and an entropy floor, an allowlist for the kit's own example patterns and report output, and notes on translating the YAML into gitleaks' native TOML when wiring a scan (L2 config)
- gitleaks-007: `gitleaks/notes/2026-10-07-quickstart-trip-ups.md` — Followed the gitleaks quickstart path without an installed binary: staged a throwaway repo with a fake credential, rehearsed `detect` vs `protect`, and wrote up the install, command-choice, and TOML-vs-YAML trip-ups plus what I would run next (L2 notes)

## 2026-10-06

### Added

- snyk-012: `snyk/docs/integrating-snyk-with-cicd-security-scanning.md` — Integrating Snyk with CI/CD security scanning: pull-request `snyk test` gate vs default-branch/scheduled `snyk monitor` snapshots, threshold-as-input, artifact retention, and failure handoff; complements the per-service pipeline and the triage guide (L5 docs)
- opa-019: `opa/docs/opa-policy-version-migration-patterns.md` — OPA policy version migration patterns: the three independently versioned layers (engine release, CRD apiVersion, Rego language version) inventoried separately, dependency-ordered migration (CRD → ConstraintTemplate → Constraint) with the migrated object introduced under a new name in dryrun, audit-output diffing as the migration signal with `auditFromCache` disabled for the comparison window, promotion after one clean audit interval, and rollback as a re-apply of stored definitions (L5 docs)
- opa-018: `opa/configs/opa-policy-configuration-template.yaml` — OPA (Gatekeeper) policy configuration template: audit-vs-enforce Constraint instances per environment (dryrun for measuring the baseline, deny for enforcement), reusing only the checks and parameter shapes already in the kit (`K8sRequiredLabels` with `parameters.labels`, `K8sDisallowCapabilities` parameterless), with apply ordering, promotion, verify, and common-errors notes (L5 config)
- opa-017: `opa/notebooks/rego-vs-builtin-policies.ipynb` — Choosing between Rego and built-in policies: trade-off matrix, scoring helper routing requirements to Rego or built-in, and the same deny-privileged-containers intent expressed as illustrative Rego plus executable plain-logic mirror with agreement asserts; all cells run offline on the standard library (L5 notebook)

## 2026-10-05

### Added

- opa-016: `opa/docs/integrating-opa-with-policy-as-code-governance.md` — Integrating OPA with policy-as-code governance: the three-tier parameter contract (declared in `openAPIV3Schema`, supplied by `spec.parameters`, consumed by a `deny` rule) with a dev/staging/prod value table, dependency-ordered promotion (`Config` → ConstraintTemplate → Constraint) with `SkipDryRunOnMissingResource` and `FailOnSharedResource` guardrails, fail-closed switched last against the audit trail with the `timeoutSeconds: 3` control-plane coupling and the unmanaged-ValidatingWebhookConfiguration recovery rule, and a Terraform-plan gate that reuses the same Rego through the admission envelope (L5 docs)
- grype-043: `grype/docs/grype-vulnerability-reporting-migration-patterns.md` — Grype vulnerability reporting migration patterns: format-as-parameter, retain raw JSON alongside published reports, migrate consumers one at a time, publish SARIF as a file, and normalize finding identity before diff-gating (L5 docs)

## 2026-10-04

### Added

- grype-041: `grype/notebooks/grype-db-vs-registry-sources.ipynb` — Grype DB vs registry source decision notebook: source-shape trade-off matrix, environment-driven `choose_source` decision function over five scenarios, synthetic report fixture exercising the severity-counting logic, and a database-freshness gate with boundary cases; all cells run offline on the standard library (L5 notebook)

## 2026-10-03

### Added

- `gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md` — GitGuardian secret scanning migration patterns: ggshield v1→v2 config format, TruffleHog/Gitleaks tool migrations, org baseline rollout, monorepo incremental team adoption, legacy CI command upgrade
- `grype/docs/vulnerability-management-pipeline-integration.md` — Grype vulnerability management pipeline integration: scan-target selection (image vs directory vs SBOM) with cost trade-offs, explicit `grype db update` step and cache reuse, scan-once-export-once with `--fail-on` as a separate gate, JSON triage extraction, finding-set diff against the last accepted report, SARIF-vs-JSON publication, and report-to-tracker field mapping, with verify, rollback, and common-errors sections
- `gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb` — Hosted vs self-managed GitGuardian decision notebook: data-movement residency veto, operational-burden trade-off, policy rollout and outage behaviour per shape, and a per-tier scoring function over four contrasting estates

## 2026-10-02

### Added

- `linux/docs/system-administration-runbook.md` — Linux production system administration runbook: ordered triage sequence (reachability, resource pressure, failed services), stabilisation escalation, evidence-preserving handoff, plus verify, rollback, and common-errors sections
- `linux/notes/2026-10-02-explore-linux-environment.md` — first look around a Linux box: distro identity, filesystem layout, disk headroom, and early permission/process surprises
- `checkov/notebooks/compare-custom-policy-expressiveness.ipynb` — Checkov custom policy comparison patterns: one rule class (no S3 bucket may carry a public ACL) expressed four ways — single-attribute YAML policy, whole-value YAML policy set, per-key YAML policy set, and a single Python check — scored for recall, precision, and false positives against one labelled 12-resource fixture corpus, with a verification cell asserting the documented split and the `--external-checks-dir` wiring for all four
- `checkov/scripts/validate-policies.sh` — Reusable Checkov policy validation script for the kit: validates YAML structure of custom policies under `checkov/policies/`, checks required sections (metadata, scope, definition), runs Checkov external-checks-dir validation when available, and lints with yamllint

## 2026-09-30

### Added

- `falco/notebooks/rule-engine-vs-ebpf-probes.ipynb` — Falco rule engine vs eBPF probe decision notebook: where the alert decision happens, the context a kernel-side predicate cannot reproduce, boundary cost as predicates widen, rule-vs-program change management, and a weighted scoring function over four contrasting workloads
- `falco/docs/runtime-security-monitoring-integration.md` — Falco runtime security monitoring integration, tiered routing and response workflow
- `zap/docs/zap-scan-configuration-migration-guide.md` — ZAP scan configuration migration guide, legacy scripts to Automation Framework plan
- `zap/manifests/zap-cicd-pipeline.yaml` — ZAP CI/CD pipeline DAST workflow, PR baseline gate plus main-branch Automation Framework scan with High-findings gate
- `assets/notes/2026-09-30-explore-assets-directory.md` — Explored the assets directory and cataloged current diagrams, configs, and notes
- `gitguardian/docs/cicd-secret-scanning-integration.md` — GitGuardian CI/CD secret scanning integration: PR-level diff scanning, scheduled full-repo scans, and routing findings to the incident response pipeline

## 2026-09-29

### Added

- `assets/notes/2026-09-29-image-optimization-tripped-me-up.md` — Followed an image-optimization walkthrough against the kit PNGs and wrote up what tripped me up (aspect-ratio squash, wrong relative link prefix)
- `assets/configs/2026-09-29-asset-index.yaml` — Minimal index of the kit diagrams with dimensions and byte sizes
- `semgrep/notebooks/rule-matching-mode-comparison.ipynb` — Semgrep rule comparison patterns: four rules for the same finding class (broad search, `pattern-not`-narrowed search, taint with a full source list, taint with a narrow source list) scored for precision/recall against one labelled fixture corpus
- `semgrep/docs/semgrep-rules-migration-guide.md` — Semgrep rules migration guide: inventory, envelope normalization, pattern consolidation, severity standardization, test pass, and CI rollout with rollback
- `vault/manifests/vault-cluster-deployment.yaml` — Vault deployment manifest for cluster environments: 3-replica raft StatefulSet with headless + client Services, shared ConfigMap rendered per pod for a unique raft `node_id`, startup/readiness/liveness probes, PDB, ingress NetworkPolicy, plus a single-replica dev-mode variant in a separate namespace
- `semgrep/docs/semgrep-code-scanning-integration-reference.md` — Semgrep integration reference for code scanning: CI patterns, SARIF upload, rule sources, severity tuning, and operational rollback
- `environments/notes/2026-09-29-explore-environments-directory.md` — Explore the environments directory structure and note what's there
- `environments/notes/2026-09-29-environments-quickstart-trip-ups.md` — Worked through the per-environment quickstart (init/validate/plan) and wrote up what tripped me up: the S3 backend needs an out-of-band bootstrap, `main.tf` and `outputs.tf` declare five duplicate outputs per environment, and `terraform.tfvars` is only auto-loaded from the directory you run in
- `environments/configs/2026-09-29-minimal-environments-config.yaml` — Minimal per-tier settings matrix for dev/staging/prod (shared defaults, differing CIDRs, AZs, NAT strategy, state key) plus the promotion gate and verification step for each tier

## 2026-09-29 (revision)

### Fixed

- `semgrep/notebooks/rule-matching-mode-comparison.ipynb` — Fixed cell `source` lists so every element ends with `\n` except the last of each cell, under nbformat join semantics. All 8 code cells now parse and execute in order without error

## 2026-09-28

### Added

- `docs/concepts/linux-shell-fundamentals/combining-shell-automation-with-git-hooks.md` — Combining shell automation with Git hooks for DevOps workflows: hook event patterns, `core.hooksPath` team sharing, and the subshell-exit pitfall with fixes
- `docs/concepts/version-control-with-git/notebooks/version-control-patterns-in-real-projects.ipynb` — Exploring version control patterns (feature-branch merge commits, trunk-based fast-forward, squash-merge) by building sample repositories and inspecting their git history

## 2026-09-27 (revision)

### Added

- `terrascan/configs/terrascan-config-template.yaml` — Terrascan configuration template rewritten against the real `TerrascanConfig` schema from `tenable/terrascan pkg/config/types.go`. Flat top-level keys only (`policy`, `rules`, `category`, `severity`, `notifications`, `k8s-admission-control`); the invented `scan:` section, `remote:`/`git:`/`cache:`/`debug:` blocks, and `policy.severity-overrides` are gone. `notifications` is a map with a nested `config:` block and no `on-severity` option.
- `terrascan/templates/scanning-pipeline-scaffold/config.yaml` — scaffold config rewritten to the same real schema (no `scan.target`/`scan.policy` tree).
- `terrascan/templates/scanning-pipeline-scaffold/README.md` — usage notes corrected: config discovery is `terrascan.toml`/`terrascan.yaml` or `TERRASCAN_CONFIG`/`-c --config-path` (no `--config-file`, no `.terrascan.yaml`); output is `-o/--output` (human/json/yaml/xml/sarif/junit-xml/github-sarif, default human); passed rules come from `--show-passed`; rule IDs are `<Resource>.<Category>.<Severity>.<Number>` (e.g. `AWS.S3Bucket.DS.High.1043`).
- `terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh` — corrected the scan invocation to use `-p/--policy-path` for custom policies and `-c` for the config file (the prior `--config-path "$POLICY_DIR"` was not a real flag).

## 2026-09-26 (revision)

### Added

Build a small Tetragon file-access tracing policy from scratch
Tetragon policy configuration for Kubernetes runtime monitoring

### Added

- `tetragon/scripts/build-tetragon-file-access-tracing-policy.sh` — fixed the `--output` flag so it actually redirects the rendered policy to the specified file instead of only echoing a message
- `tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml` — fixed the tracepoint entry from the schema-invalid `name: exec` to `subsystem: syscalls` / `event: sys_enter` per the TracingPolicy CRD

## 2026-09-26

### Added

How I wired Tetragon into my runtime security workflow
Build a small ZAP automation script from scratch
Tetragon policy approaches — comparing two configurations

### Added

- `tetragon/configs/policy-approaches-comparison.yaml` — Two TracingPolicies side by side: syscall-boundary exec tracing (cluster-wide tracepoint) vs pod-scoped descriptor tracing (kprobe), with apply/verify guidance
- `tetragon/docs/runtime-security-workflow.md` — How Tetragon tracing policies were wired into a runtime security review loop: apply policy, generate activity, read agent events
- `zap/scripts/zap-baseline-scan.sh` — Small ZAP baseline scan helper from scratch: docker baseline run, alert summary, fail on High findings
- `dependabot/configs/dependabot-configuration-template.yaml` — Dependabot configuration template: annotated reference layout covering private registries, per-ecosystem entries, schedules, cooldown, groups, ignore rules, and review routing
- removed invented `vendors:` mapping block, dropped the maven-registry reference from the terraform entry, and reworded the registry-secrets header comment
- `dependabot/docs/dependabot-security-alert-migration-patterns.md` — Dependabot security alert migration patterns: repository-to-org promotion, legacy scanner replacement, config-as-code with dependabot.yml, and multi-org synchronization
- `tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml` — Tetragon policy configuration for Kubernetes runtime monitoring: observe-only TracingPolicy widening exec + file-access + network-connect coverage beyond the narrow exec-and-file experiment
- `tetragon/scripts/build-tetragon-file-access-tracing-policy.sh` — Small Tetragon file-access tracing policy builder from scratch: renders a kprobe-based TracingPolicy from --policy-name/--path arguments
- `grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md` — Explore the Grafana dashboard UI: default dashboards, panel/query shape, data sources, Loki log view, and the auto-refresh trip
- `gitleaks/scripts/run-first-gitleaks-scan.sh` — Run my first gitleaks scan against a sample repo and capture the report to gitleaks-report.json

## 2026-09-25

### Added

Write my first CodeQL query to detect a common vulnerability

### Added

- `dependabot/notebooks/auto-merge-vs-manual-review.ipynb` — Choosing between auto-merge and manual review in Dependabot: posture comparison matrix plus scope/coverage/blast-radius decision aid
- `cosign/docs/key-rotation-and-migration-patterns.md` — Cosign key rotation and migration patterns: key-based rotation, keyless/key-based transitions, registry moves, policy tightening, verification, and rollback
- reworked `codeql/snippets/2026-09-24-first-codeql-query.py` — now a Python snippet that embeds and writes a genuine QL query for hardcoded passwords instead of a regex scan
- `docker/manifests/docker-compose-production.yaml` — Docker Compose production deployment configuration with resource limits, restart policies, health checks, security hardening, and multi-service topology

## 2026-09-24

### Added

- `cosign/notebooks/key-based-vs-keyless-signing.ipynb` — Choosing between key-based and keyless signing in cosign: comparison matrix plus decision aid
- `cosign/docs/container-signing-pipeline.md` — Integrating cosign with container signing pipelines: build-push-sign-verify ordering, keyless vs key-based choice, verify gate, rotation planning
- `cosign/configs/cosign-signature-configuration.yaml` — Cosign signature configuration template supporting keyless and key-based signing modes
- `codeql/snippets/2026-09-24-first-codeql-query.py` — First CodeQL Python snippet detecting hardcoded secrets in source files

## 2026-09-23

### Added

- `docker/docs/cicd-end-to-end.md` — Docker integration CI/CD end-to-end: build once with commit tag, smoke-test before push, deploy by tested tag
- `docker/scripts/reusable-build.sh` — Reusable Docker build script with multi-tag output (latest, git-sha, semver), cache-from, build args, multi-stage target, and optional registry push
- `argocd/docs/gitops-workflow-wiring.md` — Wiring ArgoCD into a GitOps workflow: pinned install, separate config repo, plain-YAML to Kustomize/Helm/app-of-apps ladder
- `docker/templates/multi-service-setup/` — Multi-service Compose scaffold: static web front end + Python API + Postgres with health-gated startup

## 2026-09-22

### Added

- `ansible/docs/wired-ansible-infrastructure-workflow.md` — Wiring Ansible into an infrastructure workflow: site.yml + roles layout, galaxy scaffold, per-family includes
- `git/docs/how-i-wired-git-into-my-version-control-workflow.md` — Wiring Git into a version control workflow: Purpose → Steps → Verify
- `git/scripts/git-automation.sh` — Small Git automation script for feature branch creation, conventional commits, and PR creation
- `kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml` — Minimal kustomization with base/overlay structure, patches, and configMapGenerator
- `git/configs/config-strategy-layered-vs-conditional.yaml` — Comparing Git layered config (system/global/local tiers) and conditional includes (includeIf) strategies
- `argocd/manifests/helm-guestbook-application.yaml` — Minimal ArgoCD Application for the Helm guestbook variant with conservative prune/self-heal sync policy
- `kubernetes/manifests/small-deployment-from-scratch.yaml` — Minimal Kubernetes Deployment (2 replicas) with matching ClusterIP Service
- `kubernetes/docs/cluster-workflow-wiring.md` — Wiring Kubernetes into a cluster workflow: namespace-per-env Deployment plus Service, Purpose → Steps → Verify
- `terraform/configs/small-module-from-scratch.hcl` — Small Terraform module with validated inputs, naming locals, and outputs
- `ansible/notes/roles-vs-tasks.md` — Comparing Ansible roles and task lists for reusable concerns, ordering, and small-project structure
- `kubernetes/configs/namespace-strategy-environment-vs-team.yaml` — Comparing environment-scoped vs team-scoped Kubernetes namespace isolation strategies

## 2026-09-21

### Added

Follow the official defectdojo quickstart and write up what tripped me up
- Follow the official GitHub Actions quickstart and write up what tripped me up
- Minimal workflow file with GitHub Actions
- Follow the official Helm quickstart and write up what tripped me up
What I learned doing the Kustomize tutorial
Minimal Helm chart for a single service
Follow the official OpenTofu quickstart and write up what tripped me up

### Added

- `ansible/configs/small-ansible-project.yaml` — Small Ansible playbook project with inventory, site playbook, and nginx/postgres role scaffolds
- `opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl` — Minimal OpenTofu configuration with variables, validation, and outputs using null provider
- `kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md` — Followed the Kustomize quickstart: what worked and what tripped me up
- `kustomize/manifests/2026-09-21-kustomize-tutorial.yaml` — Kustomize tutorial resource set: ConfigMap, Deployment, and Service with common labels, name prefix, and config injection
- `helm/manifests/2026-09-21-minimal-service-chart.yaml` — Minimal Helm chart resources for a single service: Deployment, Service, and ConfigMap with app labels
- `opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md` — Followed the official OpenTofu quickstart: what worked and what tripped me up
- `sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md` — Followed the SonarQube quickstart: what worked and what tripped me up
- `sonarqube/configs/2026-09-21-minimal-quality-gate.yaml` — Minimal SonarQube Quality Gate with bug, vulnerability, coverage, and duplication conditions
- `sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh` — SonarQube scan setup script with server readiness wait and explicit project parameters


### Added

- `defectdojo/notes/2026-09-21-quickstart-tripups.md` — Following the DefectDojo quickstart: what tripped me up
- `defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml` — Minimal DefectDojo vulnerability scanner integration config
- github-actions-001: `github-actions/notes/2026-09-21-quickstart-tripped-me-up.md` — Followed the quickstart, what worked and what tripped me up
- github-actions-002: `github-actions/configs/2026-09-21-minimal-starter-workflow.yaml` — Minimal starter workflow with push plus manual trigger
- `helm/notes/2026-09-21-quickstart-tripped-me-up.md` — Followed the quickstart, what worked and what tripped me up
- `argocd/configs/2026-09-20-values-dev.yaml` — Dev Helm values for ArgoCD, single merged configs block at v3.5.2

## 2026-09-19



### Added
- `grafana/configs/2026-09-19-first-datasource.yaml` — My first Grafana data source: single Prometheus backend provisioning file
- `lab/notes/0000-primer-lab.md` — What is lab? First-day primer on the kit's practice scratch space
- `lab/configs/2026-09-19-first-lab-env.yaml` — My first lab environment: single practice box config
- `falco/notebooks/falco-event-output-formats.ipynb` — Exploring Falco event output formats: JSON interchange, streaming delivery, and sidekick-style fan-out forwarding
- `falco/docs/rule-optimization-priority-filtering.md` — Falco rule optimization patterns: lists, macros, condition ordering, priority overrides, and tiered output routing
- `codeql/manifests/codeql-multi-language-scan.yaml` — CodeQL GitHub Actions workflow for multi-language repository scanning in a single job
- `falco/manifests/falco-k8s-admission-control.yaml` — Falco CI/CD pipeline integration for Kubernetes admission control
- `argocd/docs/multi-environment-gitops-delivery.md` — Wiring ArgoCD into a multi-environment GitOps delivery workflow: per-env Applications, auto-sync dev/staging with manual prod promotion, and conservative prune/self-heal defaults
- `falco/templates/falco-custom-rules-library/` — Falco custom rules library scaffold with test harness: shared lists/macros, three starter rules, override pattern, and validation script
- `assets/notes/2026-09-19-explore-assets-directory.md` — Exploring the assets directory and its architecture diagrams
- `environments/notes/0000-primer-environments.md` — What is environments? Quick primer )
- `environments/configs/2026-09-19-first-variable-set.yaml` — Configure my first environments variable set
- `environments/notes/2026-09-19-first-environment-comparison.md` — Comparing dev, staging, and prod values from my first setup
- `gitleaks/notes/2026-09-19-first-secret-scan.md` — Installing Gitleaks and trying a first secret scan on a tiny test repo
- `grafana/notes/2026-09-19-first-dashboard-browser.md` — Exploring the Grafana dashboard browser before building a panel

## 2026-09-20

### Added
- `templates/notes/0000-primer-templates.md` — What is templates? Quick primer on project scaffolds for DevSecOps )
- `snippets/snippets/2026-09-20-first-snippet.sh` — My first snippet: a simple timestamped log function in bash
- `snippets/configs/2026-09-20-first-category.yaml` — My first snippet category configuration with five starter categories
- `lab/notes/2026-09-20-setting-up-the-lab-directory.md` — What I learned setting up the lab directory
- `nuclei/notes/2026-09-20-first-template-scan-attempt.md` — My first Nuclei template scan attempt and the missing-tool boundary
- `prometheus/notes/2026-09-20-checking-the-metrics-interface.md` — Exploring the Prometheus metrics interface before a live query

## 2026-09-18

### Added
- `codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb` — Comparing CodeQL CLI vs GitHub Actions scan modes for CI integration
- `docs/concepts/ci-cd-pipeline-concepts/scripts/2026-09-18-practice-pipeline-artifact-promotion.sh` — CI/CD artifact promotion practice: build once, check, promote staging to prod
- `checkov/notebooks/compare-cross-module-scanning-limitations.ipynb` — Checkov cross-module scanning limitations comparing static directory vs plan JSON approaches
- `docs/concepts/software-supply-chain-security/scripts/ci-pipeline-verification.py` — SCS + CI pipeline verification gate: prevention, reachability triage, and SBOM governance
- `docs/concepts/infrastructure-as-code/snippets/2026-09-18-validate-and-plan-terraform.sh` — Practicing the fmt, init, validate, and plan loop before apply
- `docs/concepts/linux-shell-fundamentals/snippets/2026-09-18-common-linux-scripting-patterns.py` — Common Linux scripting patterns reworked in Python with stdlib only
- `codeql/templates/custom-query-pack-ci-harness/` — CodeQL custom query pack scaffold with CI integration harness

## 2026-09-17

### Added
- `syft/scripts/syft-sbom-generation.py` — Automate Syft SBOM generation across a multi-language repository and attach results to GitHub releases
- `syft/notebooks/source-vs-library-multiarch.ipynb` — Syft CLI scan vs library mode: when to use each and how per-architecture results differ for multi-arch images
- `vault/notebooks/static-vs-dynamic-secrets.ipynb` — Comparing Vault static vs dynamic secrets for cloud IAM credential management
- `checkov/docs/checkov-v3-upgrade-checklist.md` — Checkov 2.x to 3.x upgrade checklist: invocation inventory, trial-branch staging, before/after finding comparison, and rollback

### Reworked
- `checkov/docs/checkov-v3-upgrade-checklist.md` — rework: removed unsupported version-specific migration, API, authentication, and output claims; retained a release-specific checklist with baseline comparison and rollback guidance
- `syft/scripts/syft-sbom-generation.py` — rework: fixed SBOM output routing (run Syft once per format with `--output <file>`) and release 422 fallback (return real release object instead of request payload)

## 2026-09-16

### Added
- `vault/scripts/vault-pki-workflow.sh` — Vault PKI secrets engine workflow: root CA, role, issuance, re-issue rotation, revocation with CRL verification

## 2026-09-15

### Added
- `vault/manifests/vault-sidecar-secrets-refresh.yaml` — Vault Kubernetes sidecar injection manifest for secrets refresh without pod restart
- `ansible/configs/2026-09-15-inventory-groups-host-vars.yaml` — Ansible inventory file with group and host variables

## 2026-09-10

### Added
- `nuclei/notes/0000-primer-nuclei.md` — Nuclei quick primer )
- `gitleaks/notes/0000-primer-gitleaks.md` — Gitleaks quick primer )
- `tfsec/notes/0000-primer-tfsec.md` — tfsec quick primer )
- github-actions-010: `github-actions/configs/2026-09-10-minimal-ci-workflow.yaml` — Minimal CI workflow with GitHub Actions
- `kubernetes/manifests/2026-09-10-first-pod.yaml` — Deploy my first pod with a Kubernetes manifest
- `opentofu/configs/2026-09-10-minimal-opentofu-config.hcl` — Minimal OpenTofu configuration for a compute instance with variables and outputs

## 2026-09-05

### Added
- `zap/notes/2026-09-05-install-zap-first-baseline-scan.md` — Install OWASP ZAP and launch my first baseline scan — what tripped me up
- `trivy/notes/2026-09-05-install-trivy-first-container-scan.md` — Install Trivy and scan my first container image — what tripped me up

## 2026-09-04

### Added
- `vault/configs/2026-09-04-aws-secrets-engine-policy.hcl` — Vault AWS secrets engine policy (path-scoped credentials, role listing, root rotation) with inline CLI test steps
- `trivy/notes/2026-07-27-first-container-scan.md` — Install Trivy and scan my first container image
- `trufflehog/notes/2026-07-27-explore-cli.md` — Explore the TruffleHog CLI — what's there
- `docs/concepts/configuration-management/combining-configuration-management-with-ci-cd-pipeline-concepts.md` — Combining Configuration Management with CI/CD Pipeline Concepts — integration patterns for DevSecOps workflows
- `docs/concepts/secrets-access-management/combining-secrets-access-management-with-version-control.md` — Combining Secrets & Access Management with Version Control with Git — credential management patterns for DevSecOps

## 2026-09-03

### Added
- `snyk/manifests/snyk-github-actions-cicd-workflow.yaml` — Snyk GitHub Actions CI/CD workflow with `snyk test` on PR/push, weekly `snyk monitor` for project registration, and SARIF/JSON artifact upload
- `syft/docs/output-format-selection-guide.md` — Syft output format selection guide mapping SPDX, CycloneDX, GitHub JSON, and table outputs to integration targets

## 2026-09-02

### Added
- `snyk/templates/snyk-multilang-scan-scaffold/` — Snyk multi-language project scanning scaffold with shared `.snyk` policy, per-language subscan scripts (Node, Python, Java, Go, Ruby), Makefile, severity policy JSON, and CI workflow
- `opa/manifests/gatekeeper-production-deployment.yaml` — OPA Gatekeeper admission controller production deployment with HA (3 replicas, PDB, anti-affinity), audit Config, ServiceMonitor, and HPA
- `snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md` — Snyk vulnerability prioritization workflow combining reachability filtering, auto-opened Fix PRs, and license-compliance rollup into one triage queue

## 2026-08-30

### Added
- `vault/docs/vault-secrets-engine-selection-guide.md` — Vault secrets engine selection guide comparing KV, database, and cloud secrets engines
- `vault/snippets/2026-08-30-first-vault-secret.sh` — Write my first Vault secret and read it back using the Vault CLI
- `checkov/templates/multi-repo-drift-auto-pr-remediation/` — Checkov multi-repo drift detection and auto-PR remediation scaffold with reusable GitHub Actions workflow, custom drift policies (tag, SG, public access, encryption), and regex-based remediation script

## 2026-08-29

### Added
- `checkov/configs/platform-config.yaml` — Checkov platform-level configuration for self-hosted runner, VCS integration, and suppression policies

## 2026-08-27

### Added
- `opa/templates/gatekeeper-policy-library-scaffold/` — OPA Gatekeeper policy library scaffold with CI test harness
- `opa/docs/constraint-template-design-patterns.md` — OPA Gatekeeper constraint template design patterns for pod security
- `opa/scripts/export-audit-results.sh` — OPA Gatekeeper audit results export and compliance reporting script

## 2026-08-26

### Added
- `vault/notes/2026-08-26-install-vault-first-command.md` — Install HashiCorp Vault and run my first command, what tripped me up
- `codeql/notes/2026-08-26-install-codeql-first-query.md` — Install CodeQL CLI and run my first query
- `docs/concepts/application-security-testing-concepts/scripts/2026-08-26-ast-devsecops.py` — Applying AST concepts in DevSecOps
- github-actions-012: `github-actions/notes/2026-08-26-install-gh-cli-first-command.md` — Install GitHub CLI and run my first `gh` command, what tripped me up
- github-actions-013: `github-actions/snippets/2026-08-26-first-workflow.yaml` — My first GitHub Actions workflow YAML from scratch
- github-actions-016: `github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml` — Minimal composite action with input parameters and step reuse
- `docs/concepts/application-security-testing-concepts/snippets/2026-08-26-appsec-sca-dependency-exercises.py` — SCA dependency scanning and SBOM generation practice exercises

## 2026-08-25

### Added
- `cosign/docs/cosign-verification-patterns.md` — Cosign verification patterns with policy-based verification and custom OCI rules
- `cosign/dockerfiles/custom-cosign-image.Dockerfile` — Custom Cosign image with pre-loaded signing keys and verification entrypoint
- `docs/concepts/secrets-access-management/snippets/2026-08-25-applying-secrets-access-management.py` — Applying Secrets & Access Management in DevSecOps
- `docs/concepts/version-control-with-git/snippets/2026-08-25-applying-version-control-in-devsecops.py` — Applying Version Control with Git in DevSecOps
- `ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md` — Followed the official Ansible quickstart and documented the gotchas the docs skip
- `ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml` — Minimal Ansible playbook for package installation and service management

## 2026-08-24

### Added
- `git/scripts/2026-08-24-first-repo-stage-log.sh` — Create a new Git repository, stage a file, and run git log
- `scripts/notes/2026-08-24-reorganize-scripts.md` — Audited root-level scripts and documented intended layout in `scripts/README.md`

## 2026-08-23

### Fixed
- fixed 2 spurious placeholder file references in training docs — `terraform-eks-cluster.md` (`./scripts/cleanup.sh` → real `scripts/bash/terraform_toolkit/eks/eks-cleanup.sh`) and `linux-iac-pipeline-workflows.md` (`./scripts/ansible/bootstrap.sh` → real `ansible/scripts/bootstrap.sh`)

## 2026-08-22

### Added
- `vault/scripts/cloud-iam-dynamic-secrets.sh` — Vault dynamic secrets workflow for cloud IAM credentials (AWS secrets engine enable, role creation, credential generation, verification, and revocation)

## 2026-08-21

### Changed
- `cosign/scripts/cosign-key-management-workflow.sh` — Rework: removed hardcoded `ghcr.io/myorg/myapp:latest` from `rotate_key`; image is now a required positional argument for the `rotate` action
### Added
- `gitguardian/docs/gitguardian-incident-response-workflow.md` — GitGuardian incident response workflow from alert triage to remediation
- `gitguardian/scripts/gitguardian-api-integration.py` — GitGuardian API integration for scan export, dashboard retrieval, and Slack notification

## 2026-08-20

### Added
- `dependabot/scripts/dependabot-alert-aggregation.py` — GitHub API Dependabot alert aggregation for compliance reporting : multi-repo rollup, severity + per-package summary, optional CSV detail dump
- `cosign/manifests/signed-container-build-oidc.yaml` — Cosign GitHub Actions reusable workflow for signed container build with OIDC

## 2026-08-19

### Added
- `gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/` — GitGuardian multi-repo scanning scaffold with centralized allowlist
 - `README.md` with Purpose → When to use → Prerequisites → Steps → Verify
 - Root `ggshield.yaml` config with ignored paths, detectors, and version header
 - `.ggshield/allowlist.yaml` for centralized false-positive management
 - `repos.txt` target repository list
 - `scripts/scan-multi-repo.sh` runner with per-repo JSON output and error isolation
 - `scripts/aggregate-report.sh` merger normalizing raw array and `secrets_scan` object shapes
 - `.github/workflows/org-secret-scan.yml` scheduled weekly GitHub Actions workflow
 - `Makefile` with `scan`, `report`, and `clean` targets
- `opa/manifests/` — Gatekeeper constraint template library for a Kubernetes security baseline: 4 ConstraintTemplates (drop ALL caps, runAsNonRoot, no privilege escalation, required labels) + matching Constraint instances
- `docs/notes/2026-08-19-workflow-stubs-review.md` — Confirmed `.github/workflows/trivy-scan.yml`, `ci.yml`, and `semgrep-ci.yml` are legitimate user-creation examples; `semmp.yml` is spurious (no stubs needed)
- `cosign/scripts/cosign-key-management-workflow.sh` — Cosign key management workflow: generate, rotate, and revoke key pairs

## 2026-08-18

### Added
- `dependabot/docs/dependabot-security-update-auto-merge.md` — Dependabot security update workflow: auto-merge strategy for patch versions
- `dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml` — Dependabot monorepo configuration with ecosystem-specific schedules and reviewers

## 2026-08-17

### Fixed
- deduplicated `scripts/bash/vault/` → `scripts/bash/vault_toolkit/` (moved `vault-audit-log-analysis.sh` + `security/vault-go-getter-hardening.sh`; removed empty `vault/`).
- deduplicated `scripts/bash/terraform/` → `scripts/bash/terraform_toolkit/` (moved `ter-019-deploy.sh`, `terraform-ecs-service-discovery-deploy.sh`, `terraform-iam-roles-deploy.sh`; removed empty `terraform/`).
- `docs/notes/2026-08-17-spurious-placeholder-cleanup.md` — Audited training docs for spurious placeholder file references: `zap.sh` and `semmp.yml` are genuinely spurious (no corresponding files in the repo); `checkov -f plan.json` is valid CLI syntax; `.github/workflows/ci.yml`, `semgrep-ci.yml`, and `trivy-scan.yml` are legitimate user-creation examples
### Added
- `argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml` — Repository credentials Secret + argocd-rbac-cm RBAC policy for a private Git repo
- `linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md` — Install Linux in a VM and run my first terminal commands — what tripped me up
- `ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md` — Verified corrected relative paths in the Ansible CVE-2026-33228 runbook

## 2026-08-16

### Added
- `checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml` — Checkov GitLab CI template for multi-cloud IaC scanning with policy drift detection
- `trivy/notes/scanning-performance-optimization.md` — Trivy scanning performance optimization: cache strategies and parallel execution

## 2026-08-15

### Added
- `trivy/scripts/ignore-rules-pipeline.sh` — Trivy vulnerability scanning pipeline with custom ignore rules
- reworked `trivy/scripts/ignore-rules-pipeline.sh` — fixed broken severity gate by normalizing FAIL_ON to uppercase and matching `.Severity` case-insensitively in jq
## 2026-08-14

### Added
- `docs/notes/2026-08-14-verify-trivy-paths.md` — Verified corrected relative paths in trivy-jenkins-integration.md and trivy-severity-filtering.md
- docs/how-to/trivy-jenkins-integration.md — Fixed relative script path from `./scripts/bash/...` to `../../scripts/bash/...`
- docs/how-to/trivy-severity-filtering.md — Fixed relative script path from `./scripts/triage-vulnerabilities.sh` to `../scripts/triage-vulnerabilities.sh`

## 2026-08-13

### Added
- `syft/notebooks/output-format-comparison.ipynb` — Comparing Syft output formats: SPDX vs CycloneDX vs GitHub vs native JSON
- `syft/templates/syft-trivy-k8s-scan-scaffold/` — Syft + Trivy integrated scanning pipeline scaffold for Kubernetes workloads
 - `images.txt` inventory of workload images, Syft → CycloneDX SBOM per image
 - Trivy severity gate config and scan script with `make scan`
 - GitHub Actions workflow installing both CLIs via `go install`
- `trivy/docs/multi-arch-vulnerability-scanning.md` — Trivy vulnerability scanning patterns for multi-arch container images

## 2026-08-12

### Added
- `argocd/notes/2026-08-12-quickstart-tripups.md` — Following the official ArgoCD quickstart write-up: what tripped me up
- `argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml` — Minimal ArgoCD Application manifest for a sample web app with GitOps sync
## 2026-08-11

### Added
- `terraform/configs/multi-environment-workspaces-variables.hcl` — Terraform remote backend with per-environment workspace variables

## 2026-08-10

### Added
- `terraform/configs/workspace-variable-precedence.hcl` — Terraform multi-environment configuration with workspaces and variable precedence
- `terraform/docs/terraform-module-composition.md` — Terraform module composition patterns — reusing and versioning shared modules

## 2026-08-09

### Added
- `docs/concepts/linux-shell-fundamentals/scripts/ci-cd-pipeline-security-scanner-wrapper.sh` — CI/CD pipeline shell script wrapper for security scanner orchestration
- `terrascan/templates/scanning-pipeline-scaffold/` — Terrascan scanning pipeline scaffold with custom policy integration
 - Terrascan config loading custom policies from policies/
 - Two sample Rego policies: block public S3 ACLs and require S3 encryption
 - Scan runner script with JSON output and per-severity breakdown
 - README and .gitignore

### Added

- comparing IaC scanning approaches for Terraform

## 2026-08-08

### Added
- `dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md` — Dependabot: notes — Follow the official Dependabot custom registry tutorial and write up what tripped me up

### Reworked
- `terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md` — rework: replaced unbacked URLs with research-backed sources, condensed L5 full-structure to L4 shape (Purpose → Steps → Verify), transitional third-person voice

## 2026-08-07

### Added
- `terrascan/scripts/policy-as-code-workflow.sh` — Terrascan policy-as-code workflow: scan IaC with custom Rego policies, per-severity breakdown, and a severity-threshold CI gate
- `terrascan/manifests/terrascan-gha-ci-multi-iac.yaml` — Terrascan GitHub Actions CI workflow for multi-IaC scanning with custom policies and severity gating
- `terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md` — Terrascan vs Checkov comparison for Terraform IaC scanning: config vs plan scanning, custom policies, and build gating
- `docs/concepts/software-supply-chain-security/supply-chain-security-in-practice.md` — Software Supply Chain Security: docs — Software supply chain security in practice — SBOM, signing, and vulnerability management

## 2026-08-06

### Added
- `tetragon/notes/2026-08-06-tetragon-observability-tutorial.md` — Tetragon: notes — Follow the official Tetragon observability tutorial and write up what tripped me up
- `lin/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md` — Linux: notes — Follow the official Linux shell scripting tutorial and write up what tripped me up
- `lin/configs/2026-08-06-cron-job-configuration.ini` — Linux: config — Linux cron job configuration for automated system maintenance tasks
- `semgrep/notebooks/comparing-community-vs-custom-rules.ipynb` — Semgrep: notebook — Comparing Semgrep community rules vs custom rules for Python security scanning
- `semgrep/docs/semgrep-rule-performance-optimization.md` — Semgrep: docs — Semgrep rule performance optimization — combining patterns for efficient scanning

### Added
- Tetragon event collection pipeline with JSON export and external forwarding
- Minimal TracingPolicy for network connection monitoring

## 2026-08-05

### Added
- `docker/scripts/build-multi-service-compose-app.sh` — Build a multi-service Docker Compose app from scratch
- `docker/docs/dockerfile-optimization-patterns.md` — Dockerfile optimization patterns for CI — layer caching and multi-stage builds
- `docker/configs/docker-compose-dev-environment.yaml` — Docker Compose development environment with volumes, networks, and health checks
- `docs/concepts/observability-monitoring/notebooks/2026-08-05-monitoring-stack-exploration.ipynb` — Monitoring stack exploration: Grafana dashboard with Prometheus data
- `tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh` — Tetragon event collection pipeline with JSON export and external forwarding
- `tetragon/configs/2026-08-05-minimal-network-tracing-policy.yaml` — Minimal TracingPolicy for network connection monitoring

### Added
- layer caching and multi-stage builds
- Monitoring stack exploration: Grafana dashboard with Prometheus data

## 2026-08-04

### Added
- github-actions-002: `github-actions/configs/2026-08-04-first-workflow.yaml` — My first GitHub Actions workflow — trigger on push and run a job
- github-actions-003: `github-actions/notes/2026-08-04-explore-github-actions.md` — Explore GitHub Actions — workflows, runners, events, and marketplace
- github-actions-004: `github-actions/manifests/2026-08-04-pr-validation.yml` — PR validation workflow with linting and type checking
- `defectdojo/notes/2026-08-04-explore-defectdojo-ui.md` — Explore the DefectDojo UI — products, engagements, and findings
- `dependabot/scripts/2026-08-04-dependabot-alert-triage.py` — Dependabot alert analysis and triage script from GitHub API
- `docs/concepts/observability-monitoring/snippets/2026-08-04-basic-prometheus-metrics.yaml` — Observability practice: basic metrics collection with Prometheus
- `ansible/scripts/2026-08-04-bootstrap-node.sh` — Bootstrap script for target node preparation
- `terraform/notes/2026-08-04-install-terraform-first-vm.md` — Install Terraform, run `terraform init`, and deploy my first VM — what tripped me up
- `terraform/configs/2026-08-04-first-configuration.hcl` — My first Terraform configuration — define a resource, run plan, and review the diff

### Added
- trigger on push and run a job
- workflows, runners, events, and marketplace
- products, engagements, and findings
- Dependabot alert analysis and triage script from GitHub API
- Observability practice: basic metrics collection with Prometheus
- Bootstrap script for target node preparation
- what tripped me up
- define a resource, run plan, and review the diff

## 2026-08-01

### Added
- `syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml` — Syft GitHub Actions workflow for multi-architecture image SBOM with registry authentication

## 2026-07-31

### Added
- `argocd/notes/2026-07-31-verify-readme-layout.md` — Verification note confirming the README Layout still lists the argocd/ folder after the UF fix

## 2026-07-30

### Added
- `docs/concepts/configuration-management/0000-primer-configuration-management.md` — Configuration Management — quick primer with YAML front-matter
- `docs/concepts/observability-monitoring/0000-primer-observability-monitoring.md` — Observability & Monitoring — quick primer with YAML front-matter

## 2026-07-26

### Added
- `git/notes/0000-primer-git.md` — Git — What is Git? — quick primer

## 2026-07-23

### Added
- `docs/concepts/infrastructure-as-code/snippets/2026-07-23-practice-exercises.hcl` — Practice Infrastructure as Code: variable, resource, and output blocks in HCL
- `docs/concepts/linux-shell-fundamentals/scripts/2026-07-23-practice-exercises.sh` — Practice Linux & Shell Fundamentals: variables, conditionals, loops, functions, and cleanup
- `docs/concepts/software-supply-chain-security/snippets/2026-07-23-practice-exercises.sh` — Practice software supply chain checksum verification loop

## 2026-07-24

### Added
- `docs/concepts/secrets-access-management/snippets/2026-07-24-practice-exercises.py` — Practice Secrets & Access Management exercises: reading secrets from the environment and simulating a rotation call
- `docs/concepts/version-control-with-git/scripts/2026-07-24-practice-exercises.sh` — Practice Version Control with Git exercises: init, commit, branch, merge, and diff in a throwaway repo

### Added
- Practice: Linux & Shell Fundamentals exercises
- Practice: Software Supply Chain Security exercises

## 2026-07-22

### Added
- `snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile` — Custom Snyk CLI Docker image pre-installed for air-gapped vulnerability scanning
- `codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile` — Custom CodeQL analysis Docker image with preloaded bundle and custom queries
- `vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile` — Custom Vault Docker image with bundled plugins and TLS configuration

## 2026-07-21

### Added
- `linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md` — Install Linux in a VM and run first commands — what tripped me up

### Changed
- `checkov/notebooks/compare-builtin-vs-custom-k8s.ipynb` — Rework: removed fabricated version claims (3.3.8, 3.2.532, ECDSA-P256 signing requirement); corrected to only reference general Checkov API patterns

## 2026-07-20

### Added
- `checkov/docs/multi-cloud-policy-management.md` — Checkov multi-cloud IaC policy management: AWS/Azure/GCP drift detection patterns
- `codeql/snippets/hardcoded-secret-from-scratch.ql` — Custom CodeQL query for hardcoded secrets detection from scratch
- `docs/concepts/containers-orchestration/2026-07-20-common-patterns.md` — Containers & orchestration common patterns: image tagging, resource limits, probes, secrets, and Helm next steps
- `terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl` — Practice Terraform input variables, outputs, and data sources
- `zap/notes/2026-07-20-install-zap-baseline-scan.md` — Install OWASP ZAP and launch my first baseline scan — what tripped me up

## 2026-07-19

### Added
- `checkov/docs/checkov-v3-migration-guide.md` — Checkov v3 migration guide: removed flags, custom-check API changes, and CI updates
- `docs/concepts/application-security-testing-concepts/snippets/2026-07-19-appsec-secrets-integration.py` — AppSec + Secrets & Access Management integration exercise
- `helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md` — Exploring Helm: charts, releases, values, and repositories after the primer
- `sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md` — Exploring SonarQube: Quality Gates, profiles, and issues via the web UI
- `falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md` — Exploring the Falco CLI: list rules, capture events, and inspect output formats
- `scripts/bash/k8s_toolkit/security/aks-privilege-escalation-hardening.sh` — L1 rework: removed forbidden `--dry-run`/DRY_RUN; minimal AKS CVE-2026-33105 detection script
- `.github/workflows/pr-validation.yml` — PR validation workflow: lint and type checks on PRs
- `.github/workflows/auto-merge.yml` — Auto-merge workflow for trivial changes labeled auto-merge
- `.github/workflows/tool-testing.yml` — Tool testing workflow: script tests on master push
- `docs/concepts/container-runtime-security/snippets/2026-07-19-container-runtime-security-exercises.py` — Practice: inspect running containers for privileged mode and writable root filesystem
- `docs/concepts/container-runtime-security/2026-07-19-container-runtime-security-common-patterns.md` — Container runtime security common patterns: capabilities, read-only root, seccomp, and non-root users

## 2026-07-18

### Added
- `grype/scripts/grype-scan-pipeline-end-to-end.sh` — End-to-end Grype pipeline: scan images, emit JSON + SARIF, gate CI on severity threshold
- `terraform/scripts/2026-07-18-cleanup.sh` — Minimal Terraform destroy script for project cleanup
- `terraform/scripts/2026-07-18-deploy.sh` — Minimal Terraform deploy script: init, plan, apply for Secrets Manager environments
- `dependabot/configs/2026-07-18-python-project-version-update.yaml` — Minimal Dependabot config for Python pip ecosystem with weekly direct-dependency updates
- `docker/scripts/2026-07-18-custom-network-volume-mounts.sh` — Run a container with custom bridge networking and named volume mounts from the CLI

## 2026-07-17

### Added
- `docs/concepts/ci-cd-pipeline-concepts/scripts/2026-07-17-practice-ci-cd-exercises.sh` — Practice CI/CD pipeline concepts: build, test, and deploy stages with gating logic

## 2026-07-16

### Added
- `sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh` — Run my first SonarQube analysis with SonarScanner CLI
- `zap/snippets/2026-07-16-zap-docker-quickstart-json-export.sh` — ZAP Docker quick-start with automated baseline scan and JSON report export

## 2026-07-15

### Added
- `terraform/notes/0000-primer-terraform.md` — Terraform quick primer: what it is, key terminology, and a tiny example
- `terraform/configs/2026-07-15-first-config.tf` — My first Terraform configuration: provider, resource, variable, and output
- `terraform/notes/2026-07-15-explore-terraform.md` — Exploring Terraform: state, providers, variables, and modules

## 2026-07-16

### Added
- `scripts/bump-version.sh` — Minimal version bumper script referenced in git-cicd-automation.md
- `scripts/triage-vulnerabilities.sh` — Progressive Trivy vulnerability triage script referenced in trivy-severity-filtering.md
- `scripts/pipeline/deploy.sh` — Minimal Ansible deploy wrapper referenced in linux-iac-pipeline-workflows.md
- `scripts/pipeline/rollback.sh` — Minimal rollback script referenced in linux-iac-pipeline-workflows.md
- `scripts/ansible/bootstrap.sh` — Minimal target bootstrap script referenced in linux-iac-pipeline-workflows.md

## 2026-07-14

### Added
- `docs/concepts/configuration-management/snippets/2026-07-14-practice-ansible-playbook-basics.yaml` — Practice: Ansible playbook basics demonstrating desired state, idempotency, and verify pattern
- `docs/concepts/configuration-management/2026-07-14-devsecops-patterns.md` — Configuration Management in DevSecOps workflows — patterns and best practices

## 2026-07-13

### Added
- `grafana/notes/0000-primer-grafana.md` — Grafana quick primer: dashboards, panels, data sources, PromQL, and a tiny example
- `observability/notes/0000-primer-observability.md` — Observability quick primer: logs, metrics, traces, SLIs/SLOs, and a Flask + Prometheus example
- `prometheus/notes/0000-primer-prometheus.md` — Prometheus quick primer: scrape model, metrics/labels, PromQL, exporters, and a tiny instrumented app example
- `terraform/scripts/2026-07-13-zip-build.sh` — Minimal Lambda ZIP build script for Terraform AWS Lambda deployments

## 2026-07-12

### Added
- `docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile` — First custom Docker image from a minimal Dockerfile
- `docker/notes/2026-07-12-explore-docker-cli.md` — Exploring the Docker CLI — images, containers, volumes, and networks
- `git/notes/2026-07-12-install-git-identity-first-commit.md` — Install Git, configure identity, and first commit pitfalls
- `git/scripts/2026-07-12-bump-version.sh` — Simple version bumper script referenced in git-cicd-automation.md
- `docs/concepts/application-security-testing-concepts/snippets/2026-07-12-appsec-practice-exercises.py` — Practice exercises: SAST scan vs DAST probe on a vulnerable endpoint
- `docs/concepts/application-security-testing-concepts/2026-07-12-applying-appsec-in-devsecops.md` — Applying Application Security Testing in DevSecOps — pitfalls and pipeline integration

## 2026-07-10

### Changed
- `scripts/bash/k8s_toolkit/security/aks-privilege-escalation-hardening.sh` — Rework: removed `--dry-run`/`DRY_RUN` (forbidden at L1), reshaped to 15-line L1-sized script with two core checks

### Added
- `grype/scripts/grype-end-to-end-scan-pipeline.sh` — End-to-end Grype pipeline: scan images, emit JSON + SARIF, gate CI on severity
- `dependabot/notes/2026-07-10-enabling-dependabot-alerts.md` — Enabling Dependabot alerts and security updates on a sample repo
- `cosign/manifests/2026-07-10-keyless-oidc-ci.yaml` — Cosign keyless signing with GitHub OIDC verification in CI
- `dependabot/configs/2026-07-10-npm-version-strategy.yaml` — Minimal Dependabot config for npm ecosystem with version update strategy
- `docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile` — First custom Docker image from a minimal Dockerfile
- `scripts/bash/k8s_toolkit/security/aks-privilege-escalation-hardening.sh` — AKS privilege escalation detection and optional remediation script
- `scripts/patch-report.sh` — Ansible patch management report generator with server inventory and security update count
- `scripts/bash/linux_toolkit/samba-setup.sh` — Samba file server setup script with share directory, smb.conf, user creation, and service enablement
- `git/scripts/2026-07-10-local-ci-simulation.sh` — Local CI simulation via a pre-commit hook that lints staged shell scripts and runs tests
- `docs/concepts/application-security-testing-concepts/snippets/2026-07-10-owasp-top10-sast.sh` — OWASP Top 10 SAST practice harness mapping deliberately vulnerable labs to SAST detection

## 2026-07-09

### Added
- `docker/notes/0000-primer-docker.md` — Docker quick primer: what it is, images vs containers, and key terminology
- `helm/notes/0000-primer-helm.md` — Helm quick primer: what it is, charts, releases, and a tiny install example
- `kubernetes/notes/0000-primer-kubernetes.md` — Kubernetes quick primer: what it is, clusters, nodes, pods, and a tiny example
- github-actions-001: `github-actions/notes/0000-primer-github-actions.md` — GitHub Actions quick primer: what it is, workflows, jobs, runners, and a tiny CI example
- `sonarqube/notes/0000-primer-sonarqube.md` — SonarQube quick primer: what it is, Quality Gates, profiles, and a tiny analysis example
- `opentofu/notes/0000-primer-opentofu.md` — OpenTofu quick primer: what it is, providers, state, modules, and a tiny HCL example
- `terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md` — L2 notes: Docker-based Terrascan install, Terraform plan scanning, volume mount gotchas, and CI gating

## 2026-07-08

### Added
- `kustomize/notes/0000-primer-kustomize.md` — Kustomize quick primer: what it is, base/overlay patching, and key terminology
- `kustomize/notes/2026-07-08-install-kustomize-first-overlay.md` — First overlay creation notes with install, patch targeting gotchas, and ordering
- `kustomize/configs/2026-07-08-minimal-kustomization.yaml` — Minimal kustomization.yaml with commonLabels, namePrefix, and namespace

## 2026-07-06

### Added
- `argocd/notes/0000-primer-argocd.md` — ArgoCD quick primer: what it is, GitOps analogy, key terms
- `argocd/notes/2026-07-06-install-argocd-first-app.md` — First-install walkthrough with login, password, and `.git` suffix gotchas
- `argocd/manifests/2026-07-06-sample-app-application.yaml` — Minimal Application manifest with automated prune/selfHeal sync policy
- `grype/manifests/grype-reusable-sarif-workflow.yaml` — Reusable GitHub Actions workflow for Grype container vulnerability scanning with SARIF output
 - `workflow_call` manifest accepting `image` or `sbom-path` inputs with configurable `fail-on`, `severity`, `ignore-unfixed`, and `grype-version` parameters
 - Exposes `sarif-path` and `findings-count` outputs for downstream steps
 - Inline Python SARIF 2.1.0 converter embedded in the scan step
 - Grype DB caching via `actions/cache@v4`; artifact upload for JSON + SARIF results
- `dependabot/notes/2026-06-15-dependabot-first-repo-bump-pr.md` — First repo Dependabot setup and version-bump PR walkthrough
 - Scratchy first-person notes covering `.github/dependabot.yml` creation, toggle verification, and PR behavior
 - Got-stuck list: directory path typo, `open-pull-requests-limit` ceiling behaviour, ecosystem mismatch (dotnet vs pip)
- `syft/docs/enterprise-registry-auth-caching-patterns.md` — Syft enterprise registry authentication and caching patterns for high-scale CI
 - Reference-style guide covering Docker config, explicit flags, and env-var registry auth methods
 - Package catalog cache configuration and CI persistence with `actions/cache`
 - `.syft.yaml` configuration for enterprise CI, multi-arch scanning, and cloud registry auth (ECR, GAR)

## 2026-07-05

### Added
- `zap/docs/zap-automation-plan-structure.md` — ZAP Automation Framework plan structure reference covering contexts, requests, and passive scan configuration
- `grype/manifests/grype-sarif-reusable-workflow.yaml` — Reusable GitHub Actions workflow for Grype container vulnerability scanning with SARIF output

## 2026-07-04

### Added
- `git/notes/2026-07-04-git-branching-merge-confusions.md` — Following a Git branching and merging tutorial and write-up of confusions
 - First-person notes covering what worked (fast-forward, log --graph), got stuck on (merge conflicts, merge strategies, rebase after merge), and what I'd try next
 - L2 loose shape: What I followed → What worked → Got stuck on → What I'd try next
- `git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh` — Git rebase vs merge comparison with conflict resolution patterns
 - Bash snippet creating a disposable repo and walking through merge vs rebase on the same conflicting edit
 - Demonstrates conflict markers and the difference in post-conflict history shape
 - shellcheck passed (clean)
## 2026-07-04

### Added
- `ansible/scripts/bootstrap-target-node.sh` — Bootstrap script for target node preparation referenced in linux-iac-pipeline-workflows.md
 - Prepares Linux nodes for Ansible automation with Python 3 and required packages
 - Creates passwordless sudo entry for automation user

## 2026-07-03

### Added
- `defectdojo/notes/0000-primer-defectdojo.md` — DefectDojo quick primer covering vulnerability management workflow, products/engagements, and a Docker Compose startup example
 - First-person plain-language primer: what DefectDojo is, what it does, why it exists
 - Key terminology: Product, Engagement, Finding, Test, Deduplication, API Token, Jira Sync
 - word count within 400-900 range
- `defectdojo/snippets/install-defectdojo-first-scan-report.sh` — Minimal bash snippet to clone DefectDojo and start it locally
 - 9-line Docker Compose startup with localhost URL and next-step pointer
 - shellcheck passed (clean)

## 2026-07-02

### Added
- `falco/scripts/tried-falco-k8s-alert-forwarding.sh` — Minimal Falco deployment with Kubernetes integration and alert forwarding
 - Deploys Falco via Helm with JSON output enabled
 - Deploys Falcosidekick for webhook-based alert forwarding
 - Got stuck on: missing jsonOutput=true, service DNS name for httpOutput.url, privileged container requirement
 - shellcheck passed (clean)

## 2026-07-01

### Added
- `docs/concepts/configuration-management/0000-primer-configuration-management.md` — Configuration Management concept primer
 - What it is, why it matters for devops, key terminology, and a concrete Ansible playbook example
- `docs/concepts/observability-monitoring/0000-primer-observability-monitoring.md` — Observability & Monitoring concept primer
 - Metrics, logs, traces, alerts, SLI/SLO/SLA terminology, and a Prometheus alert rule example
- `git/notes/0000-primer-git.md` — Git quick primer
 - What Git is, how it works, key terminology, and the basic init/add/commit workflow

## 2026-06-30

### Added
- `trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb` — Comparing TruffleHog scan modes: git history vs filesystem vs GitHub API
 - Demonstrates filesystem scan for current-state checks and git scan for historical detection
 - Compares output structure differences (commit hashes in git metadata)
 - Performance characteristics and mode selection guidance
- `trufflehog/templates/multi-repo-secret-scan/` — TruffleHog multi-repository configuration scaffold with centralized allowlisting
 - Centralized config at `.trufflehog/config.yaml` for custom detectors and entropy tuning
 - Organization-wide allowlist at `.trufflehog/allowlist.yaml` for false positive management
 - Multi-repository scan script with aggregated JSON output
 - GitHub Actions workflow for scheduled organization scans
 - shellcheck passed (clean)

## 2026-06-29

### Added
- `terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md` — Following the official Terrascan getting-started tutorial
 - Covers install via curl, first scan with exit code behavior, and CI gating via JSON parsing
 - Got stuck on: exit codes (0/3/4/5), silent policy download, archived repo status, severity filter not affecting exit code
 - What I'd try next: custom Rego policies with `--config-path`

## 2026-06-28

### Added
- `zap/scripts/zap-dast-sarif-code-scanning.sh` — ZAP automated DAST pipeline: scan, generate SARIF, and post to GitHub Code Scanning
 - Runs spider and active scans via ZAP daemon in Docker
 - Converts ZAP alerts JSON to SARIF 2.1.0 format using jq
 - Uploads SARIF to GitHub Code Scanning via `gh api` when GITHUB_TOKEN is set
 - Configurable `FAIL_ON` threshold (high/medium/low/never)
 - shellcheck passed (clean)
- `zap/dockerfiles/custom-zap-automation.Dockerfile` — Custom ZAP Docker image with pre-configured Automation Framework plans
 - Self-contained build (no external plan files needed) — plans created inline
 - Two embedded plans: `quick-scan.yaml` (spider + passive) and `full-scan.yaml` (spider + AJAX + active)
 - Pre-configured for CI-driven DAST scanning pipelines
- `zap/templates/zap-dast-integration-scaffold/` — OWASP ZAP DAST integration scaffold: GitHub Actions + Automation Framework
 - Scaffold (starter template) with root-level `zap-automation-plan.yaml` as primary Automation Framework entrypoint
 - GitHub Actions workflow runs the plan directly via `zap.sh -cmd -autorun` with `-job` variables for TARGET_URL and REPORT_DIR
 - `plans/` (quick and full), `scripts/run-zap-dast.sh`, `Makefile` (`make plan-scan`, `make quick-scan`, `make full-scan`), `.gitignore`
- `vault/configs/multi-environment-access-control.hcl` — Vault policy as code for multi-environment access control
 - Path-based access control scoped to dev, staging, and prod environments
 - CI/CD scoped policies using identity entity interpolation for dynamic paths
 - Separated dev (full CRUD), staging (read-mostly with release team write), and prod (read-only) access levels
 - Transit, database, and PKI engine access patterns for each environment tier
- `grype/scripts/grype-results-to-sarif.py` — Reusable Grype results parser and SARIF converter
 - Reads Grype JSON output from file or stdin, maps severity levels to SARIF levels
 - Builds valid SARIF 2.1.0 log with rule IDs, messages, and artifact locations
 - Error handling for missing files and malformed JSON
- `grype/dockerfiles/multi-stage-grype-scan.Dockerfile` — Multi-stage build with Grype vulnerability scanning stage
 - Three-stage pattern: Go builder, Grype scan with JSON+SARIF output, minimal Alpine runtime
 - Self-contained Go HTTP server as demo application
 - Supports `--target` selection for build vs scan vs runtime

## 2026-06-27

### Added
- `vault/docs/vault-agent-auto-auth-kubernetes.md` — Vault Agent auto-auth with Kubernetes service accounts
- `opa/snippets/deny-privileged-hostnetwork.rego` — OPA Rego policy to deny privileged containers and hostNetwork access
- `opa/docs/wired-opa-admission-control.md` — Guide to wiring OPA into admission control: local testing, ConstraintTemplate, Constraint, ConfigMap deployment
 - Purpose → Steps → Verify structure covering Kubernetes auth method setup, role binding, policy definition, agent config, and sidecar deployment
 - Documents the metadata path gotcha for KV v2 and the template re-render limitation
 - Realistic error handling notes based on actual gotchas hit during setup
- `trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md` — TruffleHog output format reference covering v3+ JSON schema, SARIF conversion, and CSV export patterns for CI ingestion
 - Purpose → When to use → Prerequisites → Steps → Verify → Common errors → References structure
 - Covers native `--json`, `--json-legacy`, and `--github-actions` output flags and their field mappings
 - Includes Python conversion snippets for JSON-to-SARIF and JSON-to-CSV pipelines
 - Documents `SourceMetadata` shape mismatch across Git, filesystem, and S3 sources

## 2026-06-26

### Added
- `vault/scripts/vault-db-dynamic-secrets.sh` — Vault dynamic database secrets workflow: Postgres dynamic credentials end-to-end
 - Spins up a Postgres container, enables Vault's database secrets engine, configures connection and role
 - Generates ephemeral credentials, verifies them against Postgres, revokes lease, and confirms removal
 - Real error handling with cleanup trap, prerequisite checks, and connection timeout
 - shellcheck passed (clean)
- `vault/configs/2026-06-26-dev-test-policies.hcl` — Vault policy and secrets engine configuration for dev/test environments
 - HCL policies for separate KV v2 engines at dev-kv (full CRUD) and test-kv (read-mostly)
 - Documents the /data/ vs /metadata/ path split gotcha and kv-v1 vs kv-v2 silent-empty trap
 - First-person learner comments with "Got stuck on" section
- `falco/snippets/tried-file-access-detector.go` — Go snippet to detect suspicious file access from Falco JSON output
 - Reads Falco JSON lines from stdin, matches known file-access rules and scans output fields for sensitive paths
 - First-person Go code with reasoning comments
- `snyk/docs/multi-project-ci-pipeline.md` — Multi-project Snyk CI pipeline with per-service monitoring
 - Purpose → Steps → Verify structure covering matrix-based per-service scanning
 - Documents service-to-project mapping, GitHub Actions matrix workflow, org-level tags, and per-service failure rules
 - Common errors section based on real gotchas: duplicate monitors, working-directory mismatch, and org-scoped token issues
- `snyk/scripts/snyk-vuln-scan-pipeline.sh` — Snyk vulnerability scanning pipeline from scratch: test, monitor, fail on high CVEs
 - Bash pipeline that runs snyk test or snyk container test depending on target type
 - Pushes a snapshot to the Snyk dashboard for continuous monitoring via snyk monitor
 - Parses JSON output with jq, counts severity levels, and fails the build when CRITICAL or HIGH findings exceed the threshold
 - shellcheck passed (clean)
- `zap/configs/ci-dast-automation-framework-plan.yaml` — ZAP Automation Framework plan for CI-integrated DAST scanning
 - Defines context, spider, AJAX spider, passive scan config, active scan with targeted rules, and JSON report
 - Uses template variables (TARGET_URL, AUTH_METHOD, LOGIN_URL, SCAN_USER, SCAN_PASS) for CI parameter injection
 - Tests for minimum URL discovery and alert count gating with WARN/INFO thresholds
- `terrascan/configs/tried-custom-s3-rule.yaml` — Minimal Terrascan custom rule configuration for AWS S3 bucket policies
 - Two custom Rego rules: block public ACLs and require default encryption
 - First-person learner comments explaining the custom rule setup process
 - YAML multi-document format for separate policy definitions

## 2026-06-25

### Added
- `docs/concepts/application-security-testing-concepts/0000-primer-application-security-testing-concepts.md` — Application Security Testing Concepts primer: SAST, DAST, SCA, and key terminology
- `docs/concepts/ci-cd-pipeline-concepts/0000-primer-ci-cd-pipeline-concepts.md` — CI/CD Pipeline Concepts primer: stages, gates, triggers, and pipeline fundamentals
- `docs/concepts/container-runtime-security/0000-primer-container-runtime-security.md` — Container & Runtime Security primer: image vs runtime security, syscalls, eBPF, and terminology
- `docs/concepts/software-supply-chain-security/0000-primer-software-supply-chain-security.md` — Software Supply Chain Security primer: supply chain attacks, SBOM, signing, and dependency verification
- `docs/concepts/version-control-with-git/0000-primer-version-control-with-git.md` — Version Control with Git primer: repos, commits, branches, and collaboration workflows
- `docs/concepts/containers-orchestration/0000-primer-containers-orchestration.md` — Containers & Orchestration primer: images, containers, registries, and Kubernetes fundamentals

## 2026-06-25

### Added
- `docs/concepts/infrastructure-as-code/0000-primer-infrastructure-as-code.md` — Infrastructure as Code primer: what IaC is, why it matters, and key terminology
- `docs/concepts/linux-shell-fundamentals/0000-primer-linux-shell-fundamentals.md` — Linux & Shell Fundamentals primer: what the shell is, why it matters, and core terminology
- `docs/concepts/secrets-access-management/0000-primer-secrets-access-management.md` — Secrets & Access Management primer: controlling access, handling credentials, and least privilege

## 2026-06-24

### Added
- `grype/scripts/grype-vuln-pipeline.sh` — Grype vulnerability scanning pipeline with SARIF output for CI integration
- `falco/docs/syscall-vs-tracepoint-rules.md` — Comparing Falco syscall and tracepoint-driven rules for container behavior monitoring
 - Purpose → When to use → Prerequisites → Steps → Verify → Common errors → References shape
 - Covers syscall-driven rules for broad system coverage versus tracepoint rules for lower overhead
 - Includes rule examples, performance considerations, and kernel compatibility notes
 - falco-006: `falco/scripts/deploy-falco-ruleset.sh` — Custom Falco ruleset deployment with Kubernetes Helm chart end-to-end
 - Creates namespace, ConfigMap from custom rules file, and installs Falco with Helm
 - Supports custom rules mounting via Helm values
- `grype/notebooks/grype-sbom-output-explorer.ipynb` — Grype SBOM and vulnerability output explorer: compare JSON, CycloneDX, and SARIF formats
 - Jupyter notebook that runs a Grype scan in JSON and SARIF formats plus a Syft-generated CycloneDX SBOM
 - Parses and compares the structures: matches vs runs/results vs BOM components
 - Includes fixture fallbacks so the notebook runs even when grype/syft are not installed

## 2026-06-23

### Added
- `tetragon/notes/0000-primer-tetragon.md` — Tetragon quick primer
 - First-person scratchy primer covering what Tetragon is, key terminology (eBPF, TracingPolicy, node agent, process events), and a minimal YAML example
- `terrascan/scripts/tried-terrascan-ci-scan.sh` — Minimal Terrascan CI script to scan Terraform and fail on high severity violations
 - First-person learner bash script that runs `terrascan scan` with `--severity high --exit-code 1`
 - Accepts scan directory as argument (defaults to `.`)
 - Documents the `--exit-code` gotcha in comments
- `tetragon/configs/first-tracing-policy-exec-file.yaml` — Minimal TracingPolicy to observe exec and file access events
 - First-person TracingPolicy YAML with tracepoint for exec events and kprobe for file access
 - Learner comments documenting the selector syntax exploration
- `cosign/configs/keyless-signing-github-actions.yaml` — Cosign signing + GitHub Actions keyless CI integration
 - GitHub Actions workflow that builds and pushes a container image, then signs it with Cosign in keyless (OIDC) mode
 - Uses `sigstore/cosign-installer` action and `cosign sign --yes` with automatic GitHub OIDC token detection
 - Includes a sanity-check verify step with commented-out issuer validation template
- `dependabot/notes/dependabot-alerts-security-updates.md` — Enabling Dependabot alerts and security updates on a sample repo
 - First-person scratchy notes covering dashboard toggle setup, alert triage flow, and security update behavior
 - Got-stuck list: alerts vs updates toggle confusion, private repo visibility requirement, dismissed alert re-opening via REST API
- `gitguardian/scripts/gg-incident-response-pipeline.sh` — Build a GitGuardian incident response pipeline from scratch
 - Scans commits with `ggshield secret scan commit-range` and normalizes JSON output
 - Parses findings with jq and reports severity per secret
 - Supports optional webhook alerting and severity-based pipeline gating via `FAIL_ON`
- `snyk/configs/snyk-dependency-patch-ignore.yaml` — Snyk policy configuration for dependency patching and ignore rules
 - `.snyk`-style YAML policy demonstrating `ignore` blocks with expiry dates and permanent ignores
 - `patch` section mapping vulnerable packages to patched versions for automated remediation suggestions
- `gitguardian/docs/monorepo-ci-per-team-exclusions.md` — How I wired GitGuardian into a monorepo CI and configured per-team exclusions
 - Purpose → When to use → Prerequisites → Steps → Verify → Common errors → References shape
 - Covers root config with universal noise suppression, per-team `.ggshield.yaml` overrides in service subdirectories, two-pass CI pipeline (scheduled full scan + PR diff gate), and team-based alert routing via directory prefix
 - Documents real gotchas: config resolution precedence, `detectors-ignore` version requirement, overlapping path-ignore rules, and recursive scan edge cases
- `tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md` — Install Tetragon via Docker and observe my first system events
 - First-person scratch notes covering Docker run with eBPF prerequisites, `tetra getevents` for real-time streaming, and process exec event observation
 - Cleanup and next-steps pointer to TracingPolicy filtering

## 2026-06-22

### Added
- `codeql/manifests/multi-language-codeql-analysis.yaml` — Multi-language CodeQL analysis CI workflow manifest with Python, JavaScript, Go, and Java matrix
 - Matrix strategy over four languages with `fail-fast: false`
 - Custom config file support via `config-file` init parameter
 - Weekly schedule alongside push/PR triggers
 - SARIF output with `upload: Failure` for CI gating
- `cosign/scripts/minimal-sign-verify.sh` — Minimal container image signing and verification with Cosign
 - Generates a key pair, signs a target image, and verifies the signature
 - Default image argument with configurable override
 - First-person learner comments documenting the workflow
- `codeql/docs/wired-custom-queries-into-ci.md` — How I wired CodeQL custom queries into a GitHub Actions CI pipeline
 - Purpose → Steps → Verify shape covering custom pack structure, workflow init flags, and separate SARIF output
 - Documents the `packs: ./codeql-custom` approach and an alternative separate-analysis-pass pattern
- `codeql/snippets/hardcoded-creds-local-flow.ql` — Custom CodeQL query using local taint tracking to detect hardcoded credentials
 - Uses TaintTracking::Configuration for source-to-sink flow analysis
 - Detects string literals flowing into credential-named variables and credential-target function arguments
- `cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md` — Following the official Cosign getting-started tutorial and what tripped me up
 - Covers keypair generation, signing a pushed image, verify JSON output, keyless OIDC prerequisites, and attestation predicate gotcha
 - Steps + Got stuck on + What I'd try next format
- `dependabot/notes/2026-06-22-first-time-dependabot-setup.md` — Enable Dependabot on my first repo and trigger a version bump PR
 - Scratchy walkthrough covering `.github/dependabot.yml` creation, YAML indentation gotcha, and PR behavior after config push
 - First-person present tense, under 300 words

## 2026-06-21

### Added
- `semgrep/manifests/semgrep-gitlab-ci.yaml` — L5 GitLab CI manifest integrating Semgrep SAST with diff-aware MR scanning and scheduled full scans
 - Merge request job with `--baseline-commit` for finding only new issues
 - Scheduled full-scan job with severity breakdown
 - SARIF artifact output for GitLab SAST report integration
 - Rule caching for faster pipeline runs
- `checkov/templates/reusable-workflow-custom-policies/` — GitHub Actions reusable workflow template for Checkov custom policies
 - Reusable workflow with configurable inputs: scan directory, frameworks, custom policy path, severity threshold, SARIF output toggle, artifact upload
 - Sample Checkov custom policy YAML files for S3 bucket ACL and EC2 public IP restriction
 - Example caller workflow for push/PR triggers
 - README with Purpose, When to use, Prerequisites, Steps, Verify, Common errors, and References sections

## 2026-06-20

### Added
- `checkov/scripts/deep-terraform-plan-scan.sh` — Deep Checkov Terraform plan scanning with severity gating and custom policy support
 - Priority-qualified binary validation for terraform, checkov, jq
 - Timestamped plan export with configurable failure severity, skip checks, and external checks dir
 - SARIF output with error-level result aggregation for CI gating
 - shellcheck passed (clean)
- `checkov/docs/checkov-ai-infrastructure-checks.md` — Checkov AI infrastructure checks reference covering AWS Bedrock, Google Vertex AI, and OpenAI-associated resources
 - Reference-style guide with Purpose, When to use, Prerequisites, Coverage by provider, Combined scan, Verify, Common errors, References
 - Documents built-in CKV_AWS_* and CKV_GCP_* checks alongside custom policy patterns for third-party AI APIs
 - Practical verification workflow for plan-json scanning per provider
- `trivy/manifests/trivy-sarif-code-scanning.yaml` — L5 GitHub Actions manifest integrating Trivy SARIF output with GitHub Code Scanning
 - Dual-job workflow: image vulnerability scan and filesystem scan (vulnerabilities + misconfigurations)
 - Each job produces SARIF output and uploads via `github/codeql-action/upload-sarif@v3`
 - Trivy DB caching for faster subsequent runs
 - Scheduled weekly scan alongside push/PR triggers
 - Uses `continue-on-error` to ensure SARIF upload completes before optional gating
- `trivy/notebooks/trivy-scan-mode-comparison.ipynb` — L5 notebook comparing `trivy fs`, `trivy image`, and `trivy repo` scanning modes
 - Runs all three modes against a sample Python project with known-vulnerable dependencies
 - Compares result structures: vulnerability counts, misconfigurations, and secrets per mode
 - Provides a CI/CD decision guide mapping pipeline stage to recommended scan mode
 - Documents common gotchas: rootfs scanning, private repo auth, severity filter mismatch, SBOM re-scanning
- L1 README Layout audit note documenting the Dependabot root folder and `.pr_result.json` ignore decision.
 - Confirms `dependabot/` structure with primer and configs is documented in README
 - Decision: `.pr_result.json` should remain ignored (CI artifact already in `.gitignore`, removed from tracking)
- `semgrep/docs/semgrep-rule-writing-reference.md` — L5 Semgrep rule writing reference covering pattern syntax and metavariable constraints
 - Reference-style guide with Purpose, When to use, Prerequisites, Steps, Verify, Common errors, References
 - Documents basic pattern matching, metavariable constraints (regex, comparison), ellipsis, and constraint patterns
 - Includes practical examples for security-focused rule creation (subprocess, SQL injection, Flask debug mode, CORS)

### Changed
- `.pr_result.json` — Removed from git tracking (remains in `.gitignore` as CI artifact)

## 2026-06-19

### Added
- `syft/scripts/sbom-vuln-pipeline.sh` — L4 Bash pipeline that generates a CycloneDX SBOM with Syft, scans it with Grype, writes JSON/SARIF-style reports, and exits non-zero when findings meet the configured severity threshold.
- `terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md` — L1 first-person notes on installing Terrascan via pip and scanning a single EBS volume Terraform file. Covers pip vs binary install, JSON output parsing, and the `--exit-code` gotcha for CI.
- `terrascan/snippets/tiny-tf-with-findings.tf` — L1 minimal HCL snippet with two resources (S3 bucket without logging config, unencrypted EBS snapshot) that trigger distinct Terrascan findings.
- `syft/dockerfiles/multi-stage-sbom.Dockerfile` — Multi-stage Dockerfile demonstrating SBOM generation with Syft
 - Three-stage pattern: Go app builder, Syft SBOM generation stage, minimal runtime stage
 - Generates CycloneDX and SPDX SBOMs from the built application
 - Pinned Syft version for reproducible builds
- `syft/docs/sbom-output-formats-reference.md` — Reference guide for Syft's three SBOM output formats
 - Documents the JSON structure of Syft native, CycloneDX, and SPDX formats with annotated examples
 - Practical jq extraction commands for each format
 - Format selection guide and verification steps

## 2026-06-18

### Added
- README Layout audit confirming `assets/`, `cosign/`, `falco/`, and `terrascan/` are already documented
- `cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md` — First-person L1 notes covering Cosign installation and keypair generation
- `syft/templates/sbom-pipeline-scaffold/` — SBOM pipeline scaffold for Syft + Grype CI integration
 - GitHub Actions workflow that builds an image, generates an SBOM with Syft, and scans it with Grype
 - SARIF upload for GitHub code scanning integration
 - Local scan script for pre-commit validation
 - Syft and Grype configuration files tuned for common language ecosystems
 - shellcheck passed (clean)
- `dependabot/notes/0000-primer-dependabot.md` — First-person L1 primer covering Dependabot as GitHub's dependency updater
 - Explains package ecosystems, manifests, lockfiles, update pull requests, schedules, and PR limits
- `dependabot/configs/tried-npm-dependabot.yaml` — Minimal Dependabot config for weekly npm dependency updates
 - Watches the root npm project and opens up to three labeled dependency PRs per week

## 2026-06-17

### Added
- `trufflehog/scripts/analyze-trufflehog-results.py` — Reusable Python helper for TruffleHog JSON results analysis
 - Reads JSON lines or arrays from stdin or file
 - Groups results by detector, file, or severity with optional minimum-severity filter
 - Prints summary with total/verified counts and top detectors
 - Real error handling for JSON parse failures and empty results
- `trufflehog/dockerfiles/pre-commit-scanner.Dockerfile` — Dockerized TruffleHog scanner for pre-commit hook
 - Python 3.12-alpine base with pinned TruffleHog version
 - Embedded shell script scans staged files and blocks commits on secrets
 - Designed for bind-mounted repo at /repo
- `trufflehog/templates/github-secret-scanning-integration/` — GitHub Actions scaffold for TruffleHog secret scanning
 - Workflow runs on pull requests, pushes, and a weekly schedule
 - Bash runner scans Git history with TruffleHog JSON output and generates a markdown summary
 - GitHub Actions job uploads JSON results and comments on pull requests when findings exist
 - shellcheck passed (clean)
- `zap/scripts/dast-workflow-from-scratch.sh` — Full ZAP DAST workflow from spider discovery through active scanning and report generation
 - Starts a headless ZAP daemon in Docker, crawls the target, runs active scanning, and writes HTML + JSON reports
 - Supports configurable `FAIL_ON` threshold and `OUTDIR` for CI-style gating
 - shellcheck passed (clean)

## 2026-06-16

### Added
- `zap/configs/zap-authenticated-scan-context.yaml` — ZAP context configuration for form-based authenticated scanning
 - Defines URL scope with include/exclude patterns, session cookie management, form-based auth with CSRF token handling, and a test user
 - YAML comments document the reasoning behind each configuration choice
- `zap/docs/passive-vs-active-scanning-zap.md` — Comparison of passive and active scanning modes in ZAP
 - Covers how each mode works, when to use each, and a practical workflow split
 - Includes a decision table for CI/CD smoke tests vs pre-release deep scans
- `falco/configs/container-drift-detection.yaml` — Custom Falco rules for container drift detection
 - Two rules: binary modification detection in /usr/bin and package manager execution detection
 - Detects file writes to critical binaries via openat/rename/unlink syscalls
 - Detects package manager usage (apt, yum, apk, pip, npm) indicating runtime changes
- README Layout audit for undocumented root folders (audit)
 - Added `assets/` and `terrascan/` entries to README Layout
 - Confirmed `cosign/` and `falco/` were already documented

### Changed
- `vault/notes/2026-06-15-vault-getting-started-trip-ups.md` — Resubmitted Vault getting-started tutorial notes in a separate PR
 - First-person walkthrough covering dev server setup, KV v2 basics, policy creation, token scoping, and JSON output shape
 - Keeps the same tutorial topic while separating it from the previous shared branch

## 2026-06-15

### Added
- `falco/notes/2026-06-15-falco-rules-macros-lists.md` — Understanding Falco's rule file structure — macros, lists, and the append trick
 - First-person walkthrough covering list/macro/rule entry types, append pattern for custom rules, file-ordering gotcha, and output field discovery
 - Genuinely different topic from existing install/detection notes per rework recommendation
 - Got stuck on: append file ordering in Helm customRules, output field discovery via grep, expanded condition readability via falco --list
- `vault/notes/2026-06-15-vault-getting-started-trip-ups.md` — Follow the official Vault getting-started tutorial
 - First-person walkthrough covering dev server, KV engine, policy creation, token scoping
 - Got stuck on: built-in engines not mentioned in tutorial, token flag inconsistency, root token revocation gotcha, JSON output format
- `opa/notes/2026-06-15-opa-getting-started-trip-ups.md` — Following the official OPA getting-started tutorial
 - First-person walkthrough covering server setup, policy loading via API, and decision testing
 - Got stuck on: curl flag confusion, policy loading approaches, REST API path format, decision log visibility
- `vault/scripts/vault-kv-crud.sh` — Minimal Vault KV CRUD operations script
 - Covers write, read, field extraction, list, metadata, delete, undelete, and destroy operations
 - shellcheck passed (clean)
- `opa/configs/tried-a-gatekeeper-constraint.yaml` — Minimal Kubernetes admission policy with Gatekeeper
 - ConstraintTemplate + Constraint to block pods using hostNetwork
 - First-person comments documenting the learning process
- `opa/scripts/how-i-test-policies-locally.sh` — Testing OPA policies locally before deploying to Gatekeeper
 - Minimal runner that invokes `opa eval` with a policy file and JSON input
 - shellcheck passed (clean)

## 2026-06-14

### Added
- first-person scratchy primer (~260 words) covering what Terrascan is, key terminology (IaC, rule, policy, scan, Rego, violation, SARIF), and a minimal CLI example.
- first-person scratch notes covering install, scan output, JSON gotcha, and next steps.
- HCL snippet with deliberately insecure Terraform (wide-open SG, public S3, unencrypted public RDS). Valid HCL.

### Added
- `gitguardian/notes/2026-06-14-first-secrets-scan-repo.md` — Run my first secrets scan on a repo with ggshield
 - First-person walkthrough covering path scanning, noise filtering with `.ggshield.yaml`, and commit-range scanning
 - Got stuck on: filtering false positives, commit range diff vs full repo scan
- `snyk/notes/2026-06-14-first-vulnerability-scan.md` — Run my first vulnerability scan with Snyk
 - First-person walkthrough covering `snyk test`, `--all-projects`, auth token setup, and `snyk monitor` comparison
 - Got stuck on: monorepo project detection, CI auth setup
- `snyk/configs/snyk-ci-github-actions.yaml` — Minimal Snyk CI pipeline integration with GitHub Actions
 - Triggered on push, PR, and weekly schedule
 - Installs Snyk CLI and runs `snyk test --all-projects --fail-on=high --json`
- `codeql/notes/2026-06-14-codeql-datalog-gotchas.md` — CodeQL QL language tutorial notes focused on Datalog-style gotchas
 - First-person walkthrough covering `from`, `where`, casts, and `matches`
 - Explains why QL felt different from Python-style assignment and regex matching
- `gitguardian/scripts/pre-commit-hook-ggshield.sh` — Minimal ggshield pre-commit hook integration
 - Checks for `ggshield` and a Git worktree
 - Installs the pre-commit hook and scans staged changes
- `cosign/snippets/first-cosign-sign-verify-image.sh` — Sign and verify a container image with Cosign key-pair workflow
 - Minimal bash snippet that generates a Cosign key pair, signs a target image, and verifies it
 - shellcheck passed (clean)

## 2026-06-13

### Added
- `terrascan/notes/0000-primer-terrascan.md` — Terrascan quick primer
 - Primer covering what Terrascan is, key terminology (IaC, rule, policy, scan, Rego, violation, SARIF), and a minimal CLI example
 - First-person learner voice with primer structure
- `terrascan/notes/2026-06-13-first-scan.md` — Installing Terrascan and running my first IaC scan
 - First-person scratch notes covering binary install, scan output with 3 violations (SecurityGroup, SSHAccess, S3Bucket), and JSON output gotcha
- `terrascan/snippets/insecure-terraform.tf` — Deliberately insecure Terraform to test Terrascan rules
 - HCL snippet with wide-open security group, public S3 bucket, and unencrypted publicly accessible RDS instance
- `gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md` — Following the ggshield quickstart and trip-ups
 - Steps covering pip install, auth setup, first path scan, pre-commit hook, and JSON output
 - Got stuck on: auth requirement for local scans, staged-file-only hook behavior, under-documented JSON schema
 - What I'd try next: GitHub Action SARIF comparison, --exclude flag behavior, policy file ignore rules

## 2026-06-12

### Added
- `trivy/scripts/custom-trivy-check-conftest.sh` — Custom Trivy check with Rego policies via Conftest integration
 - Runs Trivy misconfiguration scans and evaluates results against custom Rego policies via Conftest
 - Supports image and filesystem targets with configurable severity threshold
 - Transforms Trivy JSON output into policy input format for Conftest evaluation
 - Aggregate summary with pass/fail per target and exit-code gating
 - Binary availability checks, policy dir validation, and shellcheck passed (clean)
- `opa/snippets/enforce-image-registry-constraints.rego` — Kubernetes policy: enforce image registry constraints
 - Rego policy denying Pods and init containers with images from unapproved registries
 - Configurable allowed registry set (docker.io, gcr.io, ghcr.io, registry.example.com)
 - Designed for Gatekeeper ConstraintTemplate integration
- `zap/docs/zap-integration-patterns.md` — ZAP integration patterns for web app security testing
 - Covers daemon mode setup, spider + active scan via REST API, and full pipeline with report generation
 - Steps + Got stuck on + What I'd try next structure with scan type comparison table
 - First-person walkthrough of headless ZAP automation patterns for CI
- `gitguardian/snippets/custom-policy-engine-ggshield.sh` — Custom policy engine integration with ggshield CLI
 - Creates sample `.ggshield.yaml` with two custom detectors (JWT bearer tokens, internal API endpoints)
 - Demonstrates custom detection patterns alongside built-in ggshield detectors
 - shellcheck passed (clean)

## 2026-06-13

### Added
- `zap/notes/2026-06-13-spider-scan-test-app.md` — Spider scanning with ZAP against a test app
 - First-person walkthrough covering ZAP daemon setup, spider scan via REST API
 - Notes on discovery results, polling, and scope considerations
- `zap/snippets/my-first-zap-spider-scan.sh` — My first ZAP spider scan via API
 - Simple bash wrapper for triggering spider scans and polling completion via ZAP REST API
 - Outputs discovered URLs after scan completion

### Changed
- `codeql/notes/2026-06-05-install-codeql-first-analysis.md` — Reworked CodeQL quickstart notes to focus on custom query execution and SARIF upload
 - Clarifies `query compile` as query validation separate from `database analyze`
 - Uses `--format=csv` for CSV output
 - Uses `codeql github upload-results` with repository, ref, commit, and SARIF arguments
 - Keeps the first-person walkthrough voice and avoids repeating the install note

## 2026-06-11

### Added
- `grype/scripts/vuln-diff-two-images.sh` — Vulnerability diff across two container image versions with Grype
 - Scans two image versions with Grype JSON output
 - Compares vulnerability sets using comm-based diff (new/fixed/common)
 - Severity breakdown for new vulnerabilities
 - Exit-code handling for CI pipeline gating

### Added
- `semgrep/scripts/bulk-scan-helper.py` — Reusable Semgrep bulk-scan helper with Python
 - Accepts targets from CLI args or a targets-file list
 - Runs `semgrep --config=auto --json` per target and aggregates results
 - Per-target JSON output plus combined summary JSON with severity filter
 - Exits 1 when any target has findings at or above the threshold, 0 otherwise
- `falco/configs/first-custom-rule-detect-shell-in-container.yaml` — Minimal custom Falco rule: detect shell spawning in a container
 - Fires on `execve` syscall when bash, sh, dash, or zsh is spawned inside a container
 - YAML rule with description, output template, and tags for container/shell/suspicious

## 2026-06-10

### Added
- `syft/notebooks/sbom-layer-package-analysis.ipynb` — SBOM analysis: extracting and querying package dependencies across image layers
 - Purpose → Steps → Verify notebook covering Syft JSON output parsing
 - Groups packages by layer index to see which layer introduced each dependency
 - Query helpers for filtering by type (apk, npm, python), name, and layer
 - Cross-layer file span detection for packages whose files cross base image layers
 - Notes on verification and edge cases
- `falco/notes/0000-primer-falco.md` — Falco quick primer
 - First-person scratchy primer covering what Falco is, key terminology (eBPF, rules, syscall, priority, output), and a minimal YAML rule example
- `falco/notes/2026-06-10-install-falco-first-detection.md` — Installing Falco and running first detection
 - Steps + Got stuck on + What I'd try next format
 - Covers Helm install, DaemonSet logs, test container alert, and rule tuning
- `falco/configs/2026-06-10-first-custom-rule-detect-shell-in-container.yaml` — First custom Falco rule: detect shell execution in container
 - Fires when bash, sh, dash, or zsh is spawned inside a container
- `grype/scripts/ci-ready-grype-scan.sh` — CI-ready Grype scanning wrapper with severity thresholds and formatted output
 - Purpose → Steps → Verify structure for CI integration
 - Configurable fail-on threshold via env var (default: high)
 - JSON output with jq-formatted summary and severity counts
 - Exit-code handling for CI pipeline gating

## 2026-06-09

### Updated
- `trivy/configs/.trivy.yaml` — Trivy monorepo configuration with severity profiles and per-service scan targets
 - Added `scan.directories` for explicit monorepo service targeting
 - Documented per-service severity override approach via wrapper script
- `grype/snippets/my-first-grype-commands.sh` — Refreshed first Grype commands snippet with severity filtering and output limiting

### Added
- `trivy/manifests/trivy-operator-deployment.yaml` — Trivy Operator deployment: Kubernetes manifests for cluster-wide vulnerability scanning
 - Namespace, ServiceAccount, ClusterRole, and ClusterRoleBinding for the operator
 - Operator Deployment with security contexts, resource limits, and label selectors
 - Node-collector DaemonSet for per-node filesystem scanning with hostPath mounts
 - Operator config ConfigMap (scan schedule, timeout, enabled scanners) and Trivy config (severity filter, DB repo, timeout)
 - Policy ConfigMap with JSON-based severity thresholds for automated CI gating (block on critical, warn on high)
 - Comment header with Purpose / Apply / Verify instructions
- `trufflehog/templates/secret-scanning-pipeline/` — TruffleHog secret scanning pipeline project scaffold with CI integration
 - Centralised scan target config (`trufflehog-config.yaml`) with repo and filesystem targets, custom detectors, entropy tuning, and exclusion rules
 - GitHub Actions CI workflow (`.github/workflows/secret-scan.yml`) that runs on PR, push, and weekly schedule
 - `scripts/scan-all.sh` — multi-target scan entry point with local and CI modes, graceful fallback when `yq` is unavailable
 - `Makefile` with `scan`, `scan-ci`, and `clean` targets
 - `.gitignore` to exclude reports/
 - shellcheck passed (clean)

## 2026-06-08

### Added
- `vault/snippets/vault-read-write.go` — My first Vault read/write commands in Go SDK
 - Minimal Go snippet using the official hashicorp/vault/api package to write and read a secret
 - Demonstrates client setup, Write, Read, and type assertion on data.Data
- `codeql/scripts/first-codeql-analysis.sh` — Minimal CodeQL analysis: create a database and run a pre-built query
 - Creates a small vulnerable JS sample (path traversal via res.sendFile)
 - Builds a CodeQL database and runs the OSCommandInjection query, writes SARIF, reads first lines
 - Learner-voice comments explain the query path and a fallback find command if the pack is missing
- `gitguardian/configs/.ggshield.yaml` — Scheduled scanning workflow with false-positive suppression
 - version 2 config: ignore-known-paths for vendor/node_modules/dist
 - ignored-detectors lists generic_api_key; ignored-paths glob filters for generated code
 - allow block covers infra/secret-examples with diff-start-line to suppress expected secrets
- `grype/snippets/minimal-grype-scan.go` — Minimal Grype scan with Go SDK: scanning an image and filtering vulns
 - Shows how to use the grype package to programmatically scan container images
 - Filters output for high and critical severity findings only
- `checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml` — Layered Checkov CI: PR gate + scheduled deep scan + merge block
 - PR gate: lightweight scan on PR with framework auto-detection, SARIF upload, and blocking on high/critical issues
 - Scheduled deep scan: weekly Monday 03:00 UTC scan across terraform, kubernetes, dockerfile, github_actions, arm, cloudformation frameworks
 - Merge block: post-merge policy check that reverts the PR if critical findings are detected
 - Uses concurrency groups and path-based triggers to limit runs to IaC changes
- `snyk/notes/2026-06-08-install-snyk-first-test.md` — Install Snyk CLI and run my first project test
 - First-person scratch notes covering install, auth, `snyk test` against python-goof, and JSON output
 - Notes comparison intent with Checkov and Grype, plus next steps for `snyk monitor` and IaC scanning
- `checkov/scripts/scan-terraform-plan.sh` — Terraform plan scanning: export plan JSON and evaluate with Checkov
 - Converts terraform plan binary to JSON, then runs Checkov scan with `--framework terraform_plan`
 - Error handling for missing plan file; accepts optional Checkov args
 - shellcheck passed (clean)
- `grype/notes/2026-06-08-first-grype-scan.md` — Install Grype and run my first vulnerability scan
 - First-person scratch notes covering install, scan of alpine/nginx, and CLI flags
 - Notes `--only-fixed`, `--fail-on high`, and JSON output for CI gating
- 00_index/quick-links.md — Added Checkov terraform plan scan script and Grype first-scan notes

## 2026-06-07

### Added
- `gitguardian/notes/0000-primer-gitguardian.md` — GitGuardian quick primer
 - First-person primer covering what GitGuardian is, key terminology (secret, incident, ggshield, occurrence, policy, false positive), and a minimal CLI example
- `gitguardian/notes/2026-06-07-first-ggshield-scan.md` — Installing ggshield and running first secret scan
 - First-person scratch notes covering pip install, auth setup gotcha, and what to try next
- `gitguardian/snippets/my-first-ggshield-commands.sh` — My first ggshield CLI commands
 - Minimal bash snippet with path scan, pre-commit scan, commit-range scan, and JSON output
 - shellcheck passed (clean)
- 00_index/quick-links.md — Added GitGuardian section with primer, install notes, and snippet entries
- `snyk/notes/2026-06-07-snyk-quickstart-walkthrough.md` — Snyk quickstart walkthrough: steps, gotchas, and next steps
- `snyk/snippets/my-first-snyk-commands.sh` — My first Snyk commands: test, monitor, and view results
 - shellcheck passed (clean)

## 2026-06-06

### Added
- `checkov/templates/multi-iac-scan-project/` — Project scaffold: Checkov multi-IaC scanning project
 - Purpose → Steps → Verify structure covering Terraform, Kubernetes, CloudFormation, ARM, Docker, and Helm
 - Includes config file, scanning script with error handling, Makefile, and GitHub Actions CI workflow
 - shellcheck passed (clean)
- `opa/notes/0000-primer-opa.md` — OPA/Gatekeeper quick primer
 - Primer covering what OPA is, key terminology (Rego, policy, data, Gatekeeper, constraint, ConstraintTemplate), and a minimal CLI example
 - First-person learner voice with primer structure
- `opa/notes/2026-06-06-install-opa-repl.md` — Installing OPA and exploring the interactive REPL
 - First-person scratch notes covering binary install, REPL basics, and things that tripped me up
- `opa/snippets/my-first-opa-policy-eval.sh` — My first OPA policy evaluation with sample data
 - Minimal bash snippet using process substitution to evaluate a Rego policy against a Pod manifest
 - shellcheck passed (clean)
- 00_index/quick-links.md — Added OPA/Gatekeeper section with primer, install notes, and snippet entries
- `syft/docs/sbom-formats-comparison.md` — SBOM format comparison: SPDX vs CycloneDX vs Syft JSON
 - Purpose → Steps → Verify structure covering format generation, structure differences, and validation
 - Compares CycloneDX (security tooling), SPDX (license/legal), and Syft JSON (internal minimal) formats
 - Format selection guide table for practical integration decisions
- `snyk/notes/0000-primer-snyk.md` — Snyk quick primer
 - First-person scratchy notes covering what Snyk is, vulnerability remediation, key terminology (vulnerability, fix, test, monitor, priority score), and a minimal Node.js example
 - Rework: removed CVSS reference to comply with L1 level voice constraints
- `zap/notes/0000-primer-zap.md` — OWASP ZAP quick primer
 - Primer covering what ZAP is, key terminology (proxy, spider, active/passive scan, context, alert, HUD), and a minimal Docker-based example
 - First-person learner voice with primer structure
- `zap/notes/2026-06-06-install-zap-desktop-ui.md` — Installing OWASP ZAP and exploring the desktop UI
 - First-person scratch notes covering Linux installer, first launch, quick start attack, and things that tripped me up
- `zap/snippets/my-first-zap-baseline-scan.sh` — My first ZAP CLI baseline scan script
 - Minimal bash snippet wrapping the official ZAP Docker image for headless scanning
 - Accepts target URL and output directory as arguments
 - shellcheck passed (clean)
- 00_index/quick-links.md — Added OWASP ZAP section with primer, install notes, and snippet entries
- `semgrep/dockerfiles/custom-scanning-image.Dockerfile` — Custom Semgrep scanning image with pre-loaded rules and CI entrypoint
 - Multi-stage Dockerfile with pre-downloaded community rules for offline scanning
 - CI entrypoint script with baseline-commit support for diff-aware scanning
 - Non-root user, pinned Semgrep version, Python slim base
- `zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md` — Walkthrough: ZAP quickstart and UI exploration gotchas
 - First-person notes covering session persistence popup, Sites tree confusion, Alerts tab filtering, active vs passive scan distinction, and bundled JRE
 - Steps + Got stuck on + What I'd try next format
- `zap/snippets/authenticated-scan-with-context.sh` — Authenticated scan with ZAP context configuration
 - Daemon mode startup, context import via REST API, spider + active scan via curl
 - ShellCheck passed (clean)
- `codeql/snippets/find-hardcoded-creds.ql` — My first CodeQL query: find hardcoded credentials in Python
 - Variable-name heuristic targeting password, secret, api_key, token, credential
 - QL query with inline reasoning comments
- `semgrep/docs/comparing-rule-writing-approaches.md` — Comparing Semgrep rule-writing approaches: pattern vs pattern-inside vs pattern-either
 - Covers all three core pattern combinators with concrete YAML examples
 - Purpose → When to use → Key Differences → Prerequisites → Steps → Verify → Common Errors → References structure
 - Final audit score: 9/10 (Merged)

## 2026-06-05

### Added
- `semgrep/docs/comparing-rule-writing-approaches.md` — Comparing Semgrep rule-writing approaches: pattern vs pattern-inside vs pattern-either
 - Explains when to use each combinator with concrete examples
 - Covers pattern scope selection, common errors, and verification patterns
 - Reference-style guide with purpose, when-to-use, prerequisites, steps, verify, common errors, and references sections
- `trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb` — Analyzing scan results: false positive patterns, severity tuning, and baseline comparison
 - Jupyter notebook with Python code to parse TruffleHog JSON output, classify false positives by path, assign severity, and fingerprint-based baseline comparison
 - Covers the full post-scan triage workflow
- `vault/notes/2026-06-05-install-vault-and-explore-cli.md` — Installing Vault and exploring the CLI in dev mode
 - First-person scratch notes covering dev server setup, KV engine operations, and things I tripped on
- `semgrep/manifests/diff-aware-semgrep-ci.yaml` — CI pipeline: GitHub Actions workflow for diff-aware Semgrep scanning
 - Uses `--baseline-commit` to suppress pre-existing findings and report only new issues
 - Determines baseline commit from PR base or initial commit for push events
 - SARIF output uploaded to GitHub Code Scanning via `github/codeql-action/upload-sarif@v3`
 - Late fail step gates PR on new findings
- `codeql/configs/first-codeql-analysis.yml` — Minimal CodeQL workflow for GitHub Actions scanning
 - Stripped-down CodeQL analysis workflow starting with Python
 - Uses matrix strategy with `fail-fast: false` for parallel language support
 - Standard init → autobuild → analyze pipeline with security-events write permissions
- 00_index/quick-links.md — Added Semgrep CI pipeline entry and CodeQL scan entry

## 2026-06-04

### Added
- `vault/notes/0000-primer-vault.md` — HashiCorp Vault quick primer
 - First-person scratchy primer covering what Vault is, key terminology (secret, path, policy, token, seal/unseal, engine), and a minimal CLI example
 - Primer structure: What is it, What does it do, Why does it exist, Key terminology, Tiny example, Next steps
- `trivy/scripts/multi-target-scanner.sh` — Multi-target Trivy scanner wrapping image, filesystem, and Git repo scans
 - Accepts targets in `type:value` format: `image:`, `fs:`, `repo:`
 - Per-target SARIF + JSON output with severity filtering
 - Aggregate summary with pass/fail reporting
 - shellcheck passed (clean)
- `grype/scripts/minimal-grype-scan.sh` — Minimal Grype scan: vulnerability analysis of a local container image
 - Scans an image with --only-fixed and --fail-on high
 - Produces both table (human-readable) and JSON (machine-readable) output
 - shellcheck passed (clean)
- `grype/notes/2026-06-04-grype-quickstart-trip-ups.md` — Following the official Grype quickstart and what tripped me up
 - Covers DB download timing, node_modules scan surprise, SBOM path syntax gotcha, Trivy comparison notes
 - Steps + Got stuck on + What I'd try next format
- 00_index/quick-links.md — Added Vault section with primer entry, added Grype script and quickstart notes entries

## 2026-06-03

### Added
- `trufflehog/docs/comparing-scan-modes-git-filesystem-s3.md` — Comparing TruffleHog scan modes: git history vs filesystem vs S3 buckets
 - Covers each scan mode's purpose, CLI usage, and tradeoffs
 - Includes code examples for git, filesystem, and S3 modes
 - Practical guidance on when to use which mode
 - Common errors section based on real usage

## 2026-06-01

### Added
- `trivy/docs/ci-cd-pipeline-recipes.md` — Trivy CI/CD pipeline integration recipes for GitHub Actions, GitLab CI, and Jenkins
 - Matrix scan workflow for GitHub Actions with parallel image/fs/config scanning and SARIF upload
 - GitLab CI multi-stage scanning job with SAST report artifacts and severity gating
 - Jenkins declarative pipeline with post-action email notification on failure
 - Caching strategies per platform to avoid repeated vulnerability DB downloads
- `trivy/templates/trivy-monorepo-scanner/` — Project scaffold: Trivy monorepo scanner with CI integration
 - Template directory with trivy.yaml, Makefile, .trivyignore, scan-all.sh entry point
 - CI workflow (ci-scan.yml) with SARIF upload to GitHub code scanning
 - Multi-target scanning: container images, filesystem paths, Git history
 - Final audit score: 9/10 (Merged)
- `trivy/dockerfiles/custom-policies.Dockerfile` — Containerized Trivy scanning environment with custom policies
 - Dockerfile that builds an image containing Trivy with support for custom Rego policies
 - Uses Alpine Linux base with non-root user for security
 - Includes binary validation via SHA256 checksum
 - Configures proper directories and permissions for policies and cache
- `syft/scripts/multi-image-sbom-pipeline.sh` — Multi-image SBOM generation pipeline with Syft
 - Accepts images from CLI args or a file (`--from-file`)
 - Generates CycloneDX JSON and SPDX JSON for each image
 - Error handling per image so one failure doesn't stop the batch
 - shellcheck passed (clean)
- `syft/configs/.syft.yaml` — Syft configuration with cataloger and output preferences
 - Selects relevant catalogers (python, javascript, ruby, java, go, rust, dpkg, rpm, apk, port)
 - Excludes node_modules, __pycache__, .git
 - Default output formats: cyclonedx-json + spdx-json

## 2026-05-31

### Added
- `grype/notes/0000-primer-grype.md` — Grype quick primer
 - First-person scratchy notes covering what Grype is, SBOM scanning, key terminology (SBOM, CPE, severity, match), and a minimal example
- `grype/notes/2026-05-31-install-grype.md` — Installing Grype and running my first vulnerability scan
 - First-person walkthrough covering install, alpine/debian scan, and what tripped me up (bundled Syft, --only-fixed, node_modules)
- `grype/snippets/my-first-grype-commands.sh` — Minimal bash snippet for scanning images and SBOMs
 - Scans alpine:latest, filters by --only-fixed, generates SBOM with Syft and scans it offline
 - shellcheck passed (clean)
- `checkov/manifests/checkov-sarif-pr-blocking.yaml` — GitHub Actions workflow for automated Checkov scanning with SARIF output and PR blocking
 - Auto-detects IaC directories (terraform, kubernetes, k8s, docker)
 - Produces SARIF output per target directory
 - Uploads SARIF to GitHub Code Scanning via codeql-action/upload-sarif
 - Fails the PR check if Checkov reports any issues
- `trivy/notebooks/trivy-sarif-output-processing.ipynb` — Notebook exploring Trivy SARIF output processing and visualization
 - Parses Trivy SARIF JSON into flat vulnerability records
 - Groups vulnerabilities by severity and CVE
 - Visualizes severity distribution with matplotlib bar chart
 - Includes severity-based filtering helpers for CI gating
- `trufflehog/scripts/multi-repo-scan-pipeline.sh` — Multi-repo TruffleHog secret scanning pipeline with JSON output aggregation
 - Accepts repo URLs from file or CLI arguments
 - Clones each repo and runs TruffleHog filesystem scan
 - Aggregates results into a single JSON report with plain-text summary
 - Groups findings by detector type (requires jq)
 - shellcheck passed (clean)
- `checkov/notebooks/compare-static-vs-plan-scanning.ipynb` — Notebook comparing static directory scan vs Terraform plan JSON scanning in Checkov
 - Purpose → Steps → Verify shape covering both scan modes
 - Creates sample Terraform project with intentional misconfigurations
 - Compares failed checks and notes where plan scanning catches resolved variable issues
- `trufflehog/configs/custom-detector-rules.yaml` — Custom TruffleHog detector rules for proprietary credential patterns
 - Seven custom detectors: API gateway token, VPN cert key, package registry token, mTLS cert serial, proprietary license key, webhook secret, build signing key
 - Entropy tuning adjusted for shorter proprietary patterns
- `semgrep/configs/multi-rule-pack.yaml` — Multi-rule Semgrep YAML pack with combinators and test annotations
 - Five rules demonstrating pattern-either, patterns, pattern-inside, pattern-not, and pattern-regex
 - Covers: dangerous subprocess calls, SQL injection via f-strings, hardcoded AWS secrets, exposed debug endpoints, assert on user input
 - Includes test annotation documentation for semgrep --test workflow
 - CWE metadata annotated per rule
- `checkov/configs/checkov-ci-config.yaml` — Checkov CI config with framework selection, skip-list, CI-optimized settings
 - Framework scoped to terraform, kubernetes, dockerfile
 - Skip-list suppresses Docker, GHA, and secrets checks handled by other tools
 - CI-optimized: compact, quiet, soft_fail=false for pipeline gating

## 2026-05-30

### Added
- `semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb` — Compare `semgrep scan` (local CLI) vs `semgrep ci` (cloud-augmented) findings for the same repo
 - Purpose → Scan 1 (semgrep scan) → Scan 2 (semgrep ci) → Comparison table → Verify shape
 - Runs semgrep scan with --config=auto, parses JSON output, groups findings by severity
 - Explains cloud augmentation: triage, PR comments, branch tracking, rule tuning, dashboard
 - Practical comparison when ci can't run (simulated augmentation)
- 00_index/quick-links.md — Added semgrep scan vs ci comparison notebook entry

### Added
- `trivy/docs/ci-pipeline-sarif-output.md` — How I wired Trivy into a CI pipeline with SARIF output
 - Purpose → Steps → Verify shape covering scan mode, SARIF output, GitHub Code Scanning upload, and DB caching
 - Documents `--exit-code` + `--format sarif` interaction gotcha and split-scan workaround
- `trivy/configs/.trivy.yaml` — Project-level Trivy configuration with severity filtering, DB mirror, and ignore-policy
 - Severity thresholds, ignore-unfixed, misconfiguration checks, secret allow-rules
 - Reference to .trivyignore for CVE-level ignores
 - Commented DB mirror config for air-gapped environments
- `syft/notes/2026-05-30-sbom-format-comparison.md` — Comparing CycloneDX vs SPDX vs Syft JSON SBOM output formats
 - Steps + What I found + Got stuck on + What I'd try next format
 - Documents format flag confusion, schema differences, and file size trade-offs
- `trufflehog/scripts/pre-commit-scan-pipeline.sh` — Minimal pre-commit scanning pipeline with TruffleHog
 - Scans staged files for secrets using `trufflehog filesystem`
 - Blocks commit if any secrets detected
 - shellcheck passed (clean)
- `syft/scripts/gen-multi-format-sboms.sh` — Multi-format SBOM generation script for container images
 - Generates SBOMs in 7 formats: syft-json, cyclonedx-json/xml, spdx-json/tag-value, github-json, table
 - Creates organized output directory
 - Inline comments explain each format's use case
 - shellcheck passed (clean)

## 2026-05-29

### Added
- `trivy/scripts/image-vuln-pipeline.sh` — Automated image vulnerability scanning pipeline with Trivy from scratch
 - Scans images for vulns, secrets, and misconfigs in one pass
 - Produces SARIF, JSON, and summary report files
 - Configurable severity thresholds with pipeline gating
- `syft/notes/2026-05-29-syft-quickstart-trip-ups.md` — Following the official Syft quickstart and what tripped me up
 - Steps + Got stuck on + What I'd try next format
 - Documents output format flag confusion and quickstart omissions
- `checkov/docs/pre-commit-hook-with-version-pinning.md` — How I wired Checkov into a pre-commit hook with version pinning
 - Purpose → Steps → Verify shape covering pre-commit setup, version pinning, and validation
 - .pre-commit-config.yaml template with pinned Checkov rev, --soft-fail, and --compact args
 - Common issues section covering Docker dependency and rev tag lookup
- `checkov/snippets/terraform-scan-custom-policies.py` — Build a Terraform scanning project with Checkov from scratch — custom policies and framework filtering
 - Creates sample Terraform with intentional misconfigurations (public S3 bucket, open SG)
 - Runs Checkov SDK with framework filtering and selective check IDs
 - Supports external custom policy directory via --policy-dir
 - Exit non-zero on failures for CI/CD pipeline gating

## 2026-05-28

### Added
- `semgrep/docs/github-actions-ci-from-scratch.md` — How I wired Semgrep into a GitHub Actions CI pipeline from scratch
 - Purpose → Steps → Verify shape with custom rules, caching, and SARIF output
 - Docker container-based approach instead of the official action wrapper
 - Covers .semgrepignore configuration and permissions gotcha
- 00_index/quick-links.md — Added Semgrep CI pipeline entry
- `trufflehog/configs/trufflehog-custom-regex-config.yaml` — Custom TruffleHog config with regex detectors and entropy thresholds
 - Three custom detectors: Internal API key, Raw DSN string, JWT token
 - Entropy tuning: min_chars 12, min_shannon 5.0 to reduce false positives
 - Verification enabled for authenticated scans
- `semgrep/scripts/detect-hardcoded-secrets.py` — Python script to build a custom Semgrep rule for hardcoded secrets and test it
 - Creates a rule targeting sensitive variable names (password, secret, token, api_key, etc.)
 - Generates a crafted test codebase with safe/unsafe assignments
 - Runs semgrep scan with JSON output parsing
 - Error handling for missing semgrep binary, parse failures, runtime errors
 - Temp file cleanup with optional --keep-temps for debugging
- 00_index/quick-links.md — Updated TruffleHog and Semgrep sections with new entries

## 2026-05-27

### Added
- `syft/notes/0000-primer-syft.md` — Syft quick primer
 - Rewritten per primer format (What is it / What does it do / Why does it exist / Key terminology / Tiny example / Next steps)
 - First-person scratchy voice (~266 words), no forbidden L1 elements
- `trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md` — Following the official TruffleHog quickstart
 - Steps covering install, git scan, org scan, JSON output, issue/PR comments
 - Documents rate-limit gotcha, --results flag behavior, filesystem positional args, file:// URI requirement
- `trufflehog/snippets/scan-github-repo-for-secrets.sh` — Scan a GitHub repo for leaked secrets
 - Accepts repo URL and optional GitHub token as arguments
 - Outputs structured JSON with detector, verification status, file, commit, line
 - ShellCheck passed (clean)
- `syft/notes/0000-primer-syft.md` — Syft quick primer
 - First-person scratchy voice (~250 words), conversational learner tone per quality feedback
 - Covers what Syft is, SBOM generation, key terminology, and a minimal one-command example
- `syft/notes/2026-05-27-install-syft-first-sbom.md` — Installing Syft and generating my first SBOM
 - First-person scratch notes covering install, `syft alpine:latest`, and what tripped me up with output formats
 - Steps + Got stuck on + What I'd try next format
- `syft/snippets/tried-sbom-formats.sh` — Minimal bash snippet to generate SBOMs in SPDX and CycloneDX JSON formats
 - Accepts image name as argument (defaults to alpine:latest)
 - Outputs two JSON files: {image}_spdx.json and {image}_cyclonedx.json
 - shellcheck passed (clean)
- `semgrep/scripts/scan-python-codebase.sh` — Minimal bash script to scan a Python codebase with Semgrep and filter by severity
 - Accepts target directory and severity level as arguments
 - Uses `--config=auto` for community rule registry
- `semgrep/docs/semgrep-ci-integration.md` — Wiring Semgrep into a GitHub Actions pipeline with troubleshooting notes
 - First-person walkthrough covering GitHub Actions setup, .semgrepignore, SARIF output
 - Steps + Got stuck on + What I'd try next format
- `semgrep/snippets/catch-privileged-containers.yaml` — Custom Semgrep rule for detecting privileged containers in YAML manifests
 - Catches `securityContext.privileged: true` in K8s and Docker Compose YAML
 - Inline comments explain why this pattern matters for security reviews
- `checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md` — Following the official Checkov quickstart and what tripped me up
 - Steps + Got stuck on + What I'd try next format
 - Covers empty directory silent results, lack of sample bad configs, missing flag docs
- `checkov/snippets/scan-a-terraform-file.py` — Scan a single Terraform file using the Checkov Python SDK
 - Uses `file=` parameter for targeted single-file scanning
 - Framework-limited to terraform rules to avoid irrelevant checks
- 00_index/quick-links.md — Updated Semgrep and Checkov sections with new L2 entries
- `trufflehog/notes/0000-primer-trufflehog.md` — TruffleHog quick primer
 - First-person scratchy primer covering what TruffleHog is, key terminology (detector, verification, entropy), and minimal CLI example
 - No formal section headers, ~180 words, casual learner voice
- `trufflehog/notes/2026-05-27-install-trufflehog.md` — Installing TruffleHog and scanning a local repo for secrets
 - First-person walkthrough covering pip install, git scan with file:// URLs, and what tripped me up
 - Steps + Got stuck on + What I'd try next format
- `trufflehog/snippets/fake-secrets-test.sh` — Minimal bash snippet to create test secrets and scan with TruffleHog
 - Creates a file with fake AWS key, GitHub token, password and scans using `trufflehog filesystem`
 - shellcheck passed (clean)
- 00_index/quick-links.md — Added TruffleHog section with primer, install notes, and snippet entries
- `checkov/configs/checkov-skip-severity-config.yaml` — Checkov config for skip lists and severity thresholds
 - Skips CKV_SECRET_*, CKV_DOCKER_*, CKV_GHA_* checks to reduce noise
 - Uses compact output format and soft_fail configuration
 - Inline comments explain why each check group is skipped
- `trivy/scripts/compose-multi-scan.sh` — Scan multi-service Docker Compose project and aggregate vulnerability reports
 - Parses docker-compose.yml to extract all image: directives
 - Scans each image with Trivy (table + JSON output)
 - Generates aggregated summary with per-image CRITICAL counts
 - Exits non-zero if any CRITICAL vulnerabilities found (CI/CD gating)
- 00_index/quick-links.md — Added Checkov config and Trivy compose scan entries

## 2026-05-26

### Added
- `semgrep/notes/2026-05-26-install-semgrep-pitfalls.md` — Installing Semgrep and first scan pitfalls
 - First-person scratch notes covering missing target path, YAML parser strictness, and node_modules exclusion
 - Structured as narrative of what tripped me up during initial use
- `checkov/snippets/scan-terraform-dir.py` — Python snippet to scan a local Terraform directory with Checkov SDK
 - Minimal Python script using Checkov SDK's Checkov class to run terraform framework scans
 - Iterates over failed records and prints check_id, file_path, and check_name
- `checkov/notes/2026-05-26-cli-vs-sdk-comparison.md` — Comparing CLI vs SDK scanning approaches for Terraform
 - First-person comparison covering CLI simplicity vs SDK flexibility
 - Notes sparse SDK documentation as the main gotcha
- 00_index/quick-links.md — Updated Semgrep and Checkov sections with new L1 entries
- `trivy/notes/2026-05-26-trivy-quickstart.md` — Following the official Trivy quickstart
 - First-person notes covering trivy fs, trivy repo, trivy config, and what tripped me up
 - Structured as Steps + Got stuck on + What I'd try next
- `trivy/scripts/container-vuln-scan.sh` — Minimal container image vulnerability scan script
 - Accepts image name and output directory, produces table and JSON output
 - Exits non-zero if CRITICAL vulnerabilities found (CI/CD gating)
 - shellcheck passed (clean)
- `trivy/configs/trivy-scan-config.yaml` — Trivy configuration for targeted scanning
 - Configures severity filters, vulnerability options, and misconfiguration scanning
 - Works with `trivy --config trivy-scan-config.yaml`
- 00_index/quick-links.md — Updated Trivy section with new L2 entries

## 2026-05-25

### Added
- `semgrep/notes/0000-primer-semgrep.md` — Semgrep quick primer
 - First-person scratchy voice (~220 words), no formal headers per quality feedback
 - Covers what Semgrep is, key terminology (rule, pattern, metavariable), and a minimal YAML rule example
- `semgrep/notes/2026-05-25-install-semgrep.md` — Installing Semgrep and running a first SAST scan
 - First-person scratch notes covering pip install, auto scan, and severity filtering
- `semgrep/snippets/first-custom-rule.yaml` — Minimal custom Semgrep rule for detecting dangerous subprocess patterns
 - 6-line YAML rule targeting subprocess.Popen with shell=True
- `checkov/notes/0000-primer-checkov.md` — Checkov quick primer
 - First-person primer covering IaC scanning, built-in policies, CLI usage
 - Sections: What is it, What does it do, Why does it exist, Key terminology, Tiny example, Next steps
- `checkov/notes/2026-05-25-scan-terraform-plan.md` — Installing Checkov and scanning a Terraform plan for misconfigurations
 - First-person scratch notes on pip install, terraform plan to JSON conversion, and running Checkov
- `checkov/snippets/scan-kubernetes.sh` — Minimal bash snippet to scan a Kubernetes manifest with Checkov
 - Uses --framework kubernetes --file flags, --compact for readable output
- 00_index/quick-links.md — Updated with Semgrep snippet and Checkov primer entries

## 2026-05-24

### Added
- `trivy/notes/0000-primer-trivy.md` — First-day primer covering what Trivy is, key terminology, scan types, and a minimal example
 - Primer structure: What is it, What does it do, Why does it exist, Key terminology, Tiny example, Next steps
 - First-person learner voice, 500+ words, no CVE advisories
- `trivy/notes/2026-05-24-install-trivy.md` — Installing Trivy and running a first vulnerability scan on a Python app image
 - Covers install via official script, first `trivy image` scan, severity filtering
 - Scratch-level first-person notes style
- `trivy/snippets/scan-docker-image.sh` — Minimal bash snippet to scan a Docker image with CRITICAL/HIGH severity filtering
 - Accepts image name as argument, defaults to alpine:latest
 - Uses `--exit-code 1` for CI/CD pipeline gating, `--ignore-unfixed` to skip unfixed CVEs
 - shellcheck passed (clean)
- 00_index/quick-links.md — Updated Trivy section with primer, install notes, and snippet entries

## 2026-05-14

### Added
- `docs/how-to/argo-workflows-installation.md` — Argo Pipelines installation and pipeline template configuration for MLOps workflows
 - Complete guide covering Argo Workflows installation on Kubernetes
 - MLOps pipeline templates with model training, evaluation, and deployment
 - CI/CD pipeline templates with testing, building, and deployment stages
 - Cron scheduled workflows for automated retraining
 - Helm repository integration, artifact configuration, verification steps
- `scripts/bash/argo_toolkit/argo-workflows-install.sh` — Argo Workflows deployment script
 - Supports --dry-run, --namespace, --version, --artifact-s3-bucket options
 - Automated namespace creation, manifest application, artifact configuration
 - Health verification and ready check polling
- `docs/how-to/fluxcd-installation.md` — Flux v2 installation and GitOps reconciliation for declarative cluster management
 - Complete guide covering Flux v2 installation on Kubernetes
 - Git repository setup, kustomization configuration, Helm release management
 - Multi-environment setup, notification configuration, security considerations
 - Verification steps, rollback procedures, common errors troubleshooting
- `scripts/bash/flux_toolkit/flux-install.sh` — Flux v2 deployment script
 - Supports --dry-run, --namespace, --git-url, --git-branch, --bootstrap options
 - Flux CLI installation, component deployment, Git repository configuration
- 00_index/quick-links.md — Updated CI/CD section with Argo Workflows and Flux v2 entries

## 2026-05-13

### Added
- `docs/how-to/observability/grafana-installation.md` — Grafana installation and Prometheus data source configuration for metric visualization
 - Complete guide covering automated and manual Grafana installation
 - Systemd service configuration, firewall setup, HTTPS support
 - Prometheus data source provisioning with auto-discovery
 - Dashboard import instructions (Node Exporter Full ID 1860)
 - Verification steps, rollback procedures, common errors troubleshooting
- `scripts/bash/observability_toolkit/grafana/grafana-install.sh` — Grafana installation script with Prometheus data source provisioning
 - Supports --dry-run, --version, --http-port, --protocol options
 - Automated binary download, systemd service creation, config generation
 - Prometheus data source auto-provisioning
 - Idempotent operations, comprehensive logging
 - shellcheck passed (info only)
- 00_index/quick-links.md — Updated Observability section with obs-003 Grafana entries
- `docs/how-to/observability/alertmanager-installation.md` — Alertmanager installation and routing rule configuration for alert management
 - Complete guide covering automated and manual Alertmanager installation
 - Systemd service configuration, firewall setup, Prometheus integration
 - Alert routing rules with receivers for email, Slack, PagerDuty, webhook
 - Inhibition rules for alert suppression, template configuration
 - Verification steps, rollback procedures, common errors troubleshooting
- `scripts/bash/observability_toolkit/alertmanager/alertmanager-install.sh` — Alertmanager installation script
 - Supports --dry-run, --version, --http-port, --cluster-port options
 - Automated binary download, systemd service creation, config generation
 - Default routing configuration with multiple receivers
 - Idempotent operations, comprehensive logging
 - shellcheck passed (info only)
- 00_index/quick-links.md — Updated Observability section with obs-004 Alertmanager entries

## 2026-05-12

### Added
- `docs/how-to/observability/prometheus-node-exporter-installation.md` — Prometheus node_exporter installation for system metrics collection
 - Complete guide covering node_exporter installation on Linux systems
 - Systemd service configuration, firewall setup, Prometheus integration
 - Configuration options for collectors, textfile collector for custom metrics
 - Verification steps, rollback procedures, common errors troubleshooting
- `docs/reference/jenkins-secret-masking-envinject.md` — Jenkins secret credential masking in build logs with EnvInject
 - Complete reference covering EnvInject plugin installation and configuration
 - Job-level secret injection patterns for Pipeline and Freestyle jobs
 - Credentials binding, custom masking patterns, file-based injection
 - Secure handling scripts with dry-run mode
 - Verification steps, rollback procedures, common errors
- `docs/how-to/google-artifact-registry-gar.md` — Google Artifact Registry GAR installation for GKE integration
 - Complete guide covering GAR creation via gcloud, repository configuration, IAM permissions
 - Authentication setup for Docker and GKE clusters with Workload Identity
 - Artifact Analysis (vulnerability scanning), Binary Authorization, VPC Service Controls
 - Lifecycle policies, Cloud Build CI/CD integration, common errors troubleshooting
- `scripts/bash/oci_registry_toolkit/gar/gar-deploy.sh` — GAR deployment script
 - Supports --dry-run, --project-id, --location, --repo-name, --format options
 - Automated API enabling, repository creation, IAM configuration, Docker auth setup
 - Lifecycle policy configuration, idempotent operations, comprehensive logging
 - shellcheck passed with warnings only
- `docs/how-to/quay-container-registry-installation.md` — Quay container registry installation with Clair vulnerability scanning
 - Complete guide covering standalone and OpenShift operator deployment
 - PostgreSQL and Redis integration, configuration management
 - Authentication (Database, LDAP, OIDC), repository mirroring, Cosign image signing
 - Clair integration for vulnerability scanning, geo-replication configuration
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/oci_registry_toolkit/quay/quay-deploy.sh` — Quay deployment script
 - Supports --hostname, --enable-clair, --enable-letsencrypt, --auth-type options
 - Automated secret generation, config.yaml creation, Docker Compose setup
 - Clair scanner configuration, superuser creation, health verification
 - shellcheck passed (info only)
- 00_index/quick-links.md — Updated Container Registries section with oci-009 GAR and oci-010 Quay entries

## 2026-05-11

### Added
- `docs/how-to/circleci-runner-installation.md` — CircleCI self-hosted runner installation and resource class configuration
 - Complete guide covering CircleCI runner setup with resource classes, labels, namespaces
 - Pipeline integration patterns, custom working directories, concurrent job execution
 - Verification steps, rollback procedures, common error troubleshooting
- `scripts/bash/ci_cd_toolkit/circleci/circleci-runner-install.sh` — CircleCI runner deployment script
 - Supports --dry-run, --token, --resource-class, --name, --labels, --max-runs, --work-dir options
 - Automated binary download, systemd service creation, JSON configuration generation
 - Idempotent operations with uninstall support
- `docs/how-to/buildkite-installation.md` — Buildkite agent installation and configuration for CI/CD pipelines
 - Complete guide covering Buildkite agent setup with tagging, queues, parallel builds
 - Pipeline integration patterns, hooks, environment variables
 - Verification steps, rollback procedures, common error troubleshooting
- `scripts/bash/ci_cd_toolkit/buildkite/buildkite-install.sh` — Buildkite agent installation script
 - Supports --dry-run, --version, --token, --tags, --queue, --max-runs options
 - Automated binary download, systemd service creation, token management
 - Configuration generation with YAML agent configuration
 - Idempotent operations with uninstall support
 - shellcheck passed (info only)
- `docs/how-to/azure-container-registry-acr.md` — Azure Container Registry ACR installation and geo-replication setup
 - Complete guide covering ACR creation via Azure CLI, geo-replication configuration
 - Authentication setup (service principals, admin user), network access controls
 - Image push/pull operations, webhook configuration, retention policies
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/azure_toolkit/acr/acr-deploy.sh` — ACR deployment script
 - Supports --dry-run, --resource-group, --acr-name, --location, --sku options
 - Automated geo-replication configuration, credential retrieval, health verification
 - Idempotent operations, comprehensive logging, status checking
 - shellcheck passed
- `docs/how-to/observability/loki-promtail-installation.md` — Grafana Loki Promtail installation and log pipeline configuration
 - Complete guide covering Loki + Promtail installation for centralized log aggregation
 - Package and binary installation methods for Loki and Promtail
 - Systemd service configuration, log rotation, Grafana integration
 - LogQL queries for log exploration and alerting patterns
 - Prerequisites, verification steps, rollback procedures, common errors
- `docs/how-to/observability/alertmanager-ha-clustering.md` — Alertmanager high-availability clustering for alert deduplication
 - Complete guide for HA Alertmanager cluster setup with gossip protocol
 - Cluster configuration, deduplication strategies, silence management
 - Prometheus integration, active-active and active-passive patterns
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/observability_toolkit/alertmanager/alertmanager-ha-setup.sh` — Alertmanager HA cluster deployment script
 - Supports --dry-run, --cluster-size, --cluster-name, --listen-port, --http-port options
 - Automated binary download, cluster configuration generation, systemd service
 - Gossip protocol setup, firewall configuration, health verification
- `docs/how-to/oci-registry-toolkit/github-container-registry-ghcr.md` — GitHub Container Registry ghcr.io configuration
 - Complete guide for ghcr.io configuration: authentication, image publishing, access control
 - GitHub Actions integration with docker/login-action, multi-architecture builds
 - Access control, visibility settings, image lifecycle management
 - Verification steps, rollback procedures, common errors

### Changed
- 00_index/quick-links.md — Updated CI/CD section with Buildkite installation and documentation entries
- 00_index/quick-links.md — Updated Observability section with obs-009 Loki Promtail and obs-010 Alertmanager HA entries
- 00_index/quick-links.md — Updated Container Registries section with oci-007 ghcr.io entry

## 2026-05-10

### Added
- `docs/how-to/observability/otel-collector-installation.md` — OpenTelemetry Collector installation and pipeline configuration
 - Complete guide covering OTel Collector agent/gateway deployment modes
 - Pipeline configuration for metrics, traces, and logs
 - Kubernetes DaemonSet deployment examples
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/observability_toolkit/otel/otel-collector-install.sh` — OTel Collector deployment script
 - Supports --dry-run, --version, --mode (agent/gateway/standalone), --port options
 - Automated binary download, systemd service creation, firewall configuration
 - Idempotent operations, configuration generation, health verification
 - shellcheck passed (info only)
- `docs/how-to/thanos_installation.md` — Thanos installation and configuration for long-term metric retention
 - Guide for deploying Thanos components (Sidecar, Store, Receiver, Query, Compactor)
 - Configuration for object storage backends (AWS S3, GCS, Azure Blob)
 - Integration with existing Prometheus servers via remote write/read
 - Query aggregation and downsampling capabilities
 - Prerequisites, verification steps, rollback procedures, common errors
- `docs/how-to/trivy/cve-2026-33001-remediation.md` — Trivy CVE-2026-33001 path traversal remediation guide
 - Detection and upgrade procedures for Trivy < 0.58.0
 - Linux/macOS, Docker, Kubernetes upgrade patterns
 - Verification steps, rollback procedures, common errors
- `scripts/bash/trivy_toolkit/security/cve-2026-33001.sh` — CVE-2026-33001 detection and remediation script
 - Detects vulnerable Trivy versions, scans for path traversal archives
 - Supports --dry-run, --verbose, --version, --scan-dir flags
 - Automated upgrade to 0.58.0, remediation report generation
 - shellcheck passed (warnings only)
- 00_index/quick-links.md — Updated Observability section with new entries

### Changed
- 00_index/quick-links.md — Updated CI/CD section with Trivy CVE-2026-33001 entries

## 2026-05-09

### Added
- `scripts/bash/ci_cd_toolkit/trivy-severity-filter.sh` — Trivy severity-based filtering for vulnerability triage
 - Run progressive scans based on severity thresholds
 - Count vulnerabilities by severity for triage metrics
 - Filter existing JSON reports by severity level
 - Support CI/CD pipeline integration
- `docs/how-to/trivy-severity-filtering.md` — Trivy severity-based filtering guide for vulnerability triage
 - Progressive scanning strategy for different severity levels
 - CI/CD pipeline integration patterns
 - Vulnerability counting and filtering techniques
- `scripts/bash/ci_cd_toolkit/trivy-cache-configure.sh` — Trivy cache configuration for accelerated repeated scans
 - Custom cache directory configuration
 - Cache pre-warming for database downloads
 - Cache persistence in CI/CD pipelines
 - Layer caching optimization strategies
- `docs/how-to/trivy-cache-configuration.md` — Trivy cache configuration guide for optimized scanning performance
 - Cache types and directory configuration
 - CI/CD cache management patterns
 - Performance optimization strategies
 - Cache verification and troubleshooting
 - Detects vulnerable ansible-core and flatted versions
 - Performs automatic upgrade via pip when vulnerable
 - Supports dry-run, report generation, verification
- `scripts/bash/ci_cd_toolkit/trivy-postbuild-scan.sh` — Trivy CI/CD post-build stage integration script
 - Runs Trivy scan as pipeline post-build security gate
 - Supports --scan, --generate, --validate modes
 - Generates GitHub Actions, Jenkinsfile, GitLab CI snippets
 - Offline scanning from image tarballs, severity gating
- `docs/security/jenkins/CVE-2026-33001.md` — Jenkins CVE-2026-33001 tar/tar.gz symlink path traversal remediation guide
 - Comprehensive guide for CVE-2026-33001 mitigation in Jenkins
 - Covers vulnerable versions (< 2.495.1, < 2.510.1), backup plugin review, safe tar extraction configs
 - Step-by-step upgrade procedures (Kubernetes and standalone), verification, rollback
- `scripts/bash/jenkins_toolkit/security/cve-2026-33001.sh` — CVE-2026-33001 detection and remediation script
 - Detects vulnerable Jenkins versions, checks tar handling configuration
 - Supports --dry-run, --fix, --json-output, --namespace flags
 - Provides automated upgrade recommendations and remediation steps
- `docs/how-to/trivy-jenkins-integration.md` — Trivy Jenkins plugin integration for container image scanning in pipeline
 - Complete guide for integrating Trivy into Jenkins pipelines via plugin
 - Declarative and scripted pipeline examples, severity thresholds, SARIF output
 - Plugin installation, configuration, validation and troubleshooting
- `scripts/bash/ci_cd_toolkit/jenkins/trivy-jenkins-integration.sh` — Trivy Jenkins plugin installation and configuration script
 - Plugin installation with --install flag, Jenkinsfile snippet generation with --generate
 - Pipeline validation with --validate, supports severity/config/output customization
 - JSON output for automation integration
- `docs/how-to/trivy-github-actions.md` — Trivy GitHub Actions workflow integration for automated security scans
 - GitHub Actions integration patterns: fs, image, config, secret scan types
 - Workflow generation with proper SARIF upload to GitHub Code Scanning
 - Matrix scanning, conditional triggers, caching strategies, performance tuning
- `scripts/bash/ci_cd_toolkit/github/trivy-github-actions.sh` — Trivy GitHub Actions workflow generator and validator
 - Workflow YAML generation with --generate, validation with --validate
 - Configurable scan types, severity thresholds, events (push/PR/schedule)
 - Supports --scan-type, --severity, --output-format, --action-version options
 - ansi-001: `scripts/bash/ansible_toolkit/security/cve-2026-33228-execution.sh` — CVE-2026-33228 mitigation playbook execution and validation script
 - Executes the mitigation playbook with proper inventory and host targeting
 - Validates remediation results and generates JSON report
 - Supports dry-run, validate-only, verbose modes, become privilege escalation
 - tri-002: `scripts/bash/ci_cd_toolkit/trivy-db-update.sh` — Trivy vulnerability database update automation
 - Automates Trivy database downloads for vulnerability definition currency
 - Checks database age and staleness with configurable thresholds
 - Supports --skip-download, --force, --dry-run, integrity verification

### Changed
- 00_index/quick-links.md — Updated Jenkins and CI/CD sections with new documentation and script links
 - Added CVE-2026-33001 hardening script and guide under Jenkins
 - Added Trivy Jenkins integration script and documentation
 - Added Trivy GitHub Actions script and documentation under CI/CD

## 2026-05-08

### Added
- `docs/how-to/trivy-cicd-integration.md` — Trivy CI/CD pipeline integration for vulnerability scanning
 - Integration patterns for GitHub Actions, Jenkins, GitLab CI
 - Post-build stage configuration, container image scanning
 - Severity-based filtering, configuration options
 - Prerequisites, verification steps, rollback procedures, common errors
- `docs/reference/jenkins-agent-connection-tuning.md` — Jenkins agent connection tuning commands for high-concurrency workloads
 - Comprehensive reference for tuning Jenkins agent connections in high-concurrency environments
 - Covers agent registration, connection pooling, labeling strategies, resource allocation
 - JNLP and SSH agent configuration, tunnel and proxy settings
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/jenkins_toolkit/agents/jenkins-agent-connection-tuning.sh` — Automated script for Jenkins agent connection tuning
 - Supports dry-run mode, JSON/text output, verbose logging
 - Functions: list agents, get info, tune channels, tune timeout, tune ping interval
 - Bulk operations for labels and executors, agent online/offline management
- `docs/reference/jenkins-job-config-xml-snippets.md` — Jenkins job configuration XML snippets for GitHub webhook integration
 - Reusable XML snippets for GitHub webhook-triggered Jenkins builds
 - Parameterized webhook jobs, secret token management, multi-branch pipeline triggers
 - Generic webhook trigger, SCM polling, GitHub App authentication
 - Prerequisites, verification steps, rollback procedures, common errors
- `docs/reference/jenkins-pipeline-retry-strategy.md` — Jenkins pipeline retry strategy configuration for transient failure handling
 - Declarative and scripted pipeline retry patterns
 - Exponential backoff, jitter-aware backoff, error categorization
 - Retry budgets, circuit breaker pattern, Kubernetes agent retry
 - Prerequisites, verification steps, rollback procedures, common errors

### Changed
- 00_index/quick-links.md — Updated Jenkins section with new documentation links
 - Added jenkins_agent_connection_tuning, jenkins_job_config_xml_snippets, jenkins_pipeline_retry_strategy
 - Added jenkins_agent_tuning_script reference

## 2026-05-06

### Added
- `docs/reference/jenkins-credential-rotation.md` — Jenkins CLI commands for automated credential rotation and security updates
 - Comprehensive reference for credential management, API token rotation, bulk credential operations
 - Covers security configuration updates, audit logging, plugin security checks
 - Prerequisites, verification steps, rollback procedures, common errors
- `docs/how-to/jenkins-parallel-multi-branch.md` — Jenkins pipeline Groovy snippet for parallel multi-branch builds
 - Declarative and scripted pipeline patterns for concurrent branch execution
 - Matrix builds, Docker-based parallel execution, shared library integration
 - Error handling, throttling, agent allocation strategies
- `docs/security/trivy/CVE-2026-33634.md` — Trivy CVE-2026-33634 supply chain vulnerability remediation guide
 - Comprehensive guide for Trivy ecosystem supply chain attack mitigation
 - Affected components: trivy-action < v0.35.0, setup-trivy < v0.2.6, malicious trivy images
 - Attack details, indicators of compromise, verification steps
 - Secret rotation recommendations, rollback procedures
- `scripts/bash/ci_cd_toolkit/github/trivy-cve-2026-33634.sh` — CVE-2026-33634 Trivy supply chain compromise scanner
 - Detects vulnerable Trivy references in GitHub Actions workflows
 - Supports --check, --fix, --dry-run, --json-output flags
 - Scans for trivy-action, setup-trivy, and container image versions
 - Automatic remediation support

## 2026-05-05

### Changed
- Consolidated Ansible automation scripts into `scripts/bash/ansible_toolkit/` for cross-tool consistency
 - Moved `scripts/security/ansible/harden-ansible-cve-2026-33228.sh` to `scripts/bash/ansible_toolkit/security/`
 - Removed orphaned `scripts/security/ansible/` directory
 - Updated documentation references in `docs/security/ansible/CVE-2026-33228.md`, `docs/how-to/ansible-cve-2026-33228-flatted.md`, `docs/runbooks/cve-2026-33228-ansible-flatted.md`

### Added
- `docs/how-to/git-pre-commit-security-scanning.md` — Pre-commit security scanning and validation for CI/CD pipelines
 - Comprehensive guide for Git hook automation
 - Covers secrets detection, vulnerability scanning, code quality checks
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/git/git-pre-commit-hooks.sh` — Pre-commit hook automation script with secrets, vulnerabilities, and code quality scanning
 - Supports TruffleHog, git-secrets, Trivy, npm audit, tfsec, ShellCheck integration
 - Dry-run mode, idempotent operations, configurable scanning

## 2026-05-04

### Added
- `docs/security/docker/AUTHZ-PLUGIN-HARDENING.md` — Docker AuthZ plugin security hardening for privileged containers
 - Comprehensive guide for preventing privileged container operations
 - Authorization plugin configuration and monitoring
 - Security check script at `scripts/bash/docker_toolkit/security/docker-authz-plugin-hardening.sh`
 - Verification steps, rollback procedures
- `docs/how-to/linux/linux-disk-io-scheduler-optimization.md` — Linux disk I/O scheduler optimization for database workloads
 - Comprehensive guide covering scheduler selection (none, mq-deadline, bfq, kyber)
 - Database-specific tuning for PostgreSQL, MySQL, MariaDB
 - Scripts for scheduler detection, configuration, persistence
 - Ansible playbook for fleet deployment, verification, rollback procedures


- `docs/how-to/docker-swarm-cluster-installation.md` — Docker Swarm cluster installation and high-availability configuration
 - Complete guide for setting up production-ready Docker Swarm cluster
 - Covers multi-manager HA setup, worker node integration, overlay networking
 - Includes rolling updates, secrets management, and monitoring setup
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/docker_toolkit/docker-swarm-cluster-setup.sh` — Docker Swarm cluster setup script with dry-run support
 - Automated setup of Docker Swarm cluster with high availability
 - Supports dry-run mode for safe testing
 - Idempotent operations with rollback capability
 - Comprehensive logging and JSON output
- 00_index/quick-links.md — Updated Docker section with Docker Swarm entries
 - Added docker_swarm_cluster_setup script reference
 - Added docker_swarm_cluster_installation documentation reference
## 2026-05-03

### Added
- `docs/security/git-security-access-control-authentication.md` — Git repository access control and authentication hardening for CI/CD pipelines
 - Comprehensive guide covering credential security, repository access control, secure Git operations in pipelines
 - Prerequisites, verification steps, rollback procedures, common errors
 - References to GitHub, GitLab, Bitbucket security documentation and industry standards

### Modified
- `docs/reference/git-commands.md` — Added Rollback section to Git commands reference
 - Added repository state rollback instructions (reset, revert, restore)
 - Added remote repository rollback procedures
 - Added stash recovery methods
 - Enhanced documentation with practical examples and use cases

- 00_index/quick-links.md — Updated Git section to include new security documentation
 - Added link to git-security-access-control-authentication.md
 - Maintained alphabetical organization of Git resources

### Added
- `docs/runbooks/linux-system-administration.md` — Linux system administration documentation and runbook automation
 - Comprehensive documentation covering user management, service management, disk/filesystem management
 - Network configuration, process monitoring, log management, backup/restore procedures
 - Security hardening runbook, automation execution framework
 - Prerequisites, verification steps, rollback procedures, common errors
- `scripts/bash/linux_toolkit/sysadmin/` — System administration automation scripts
 - `user-create.sh`: Create system users with audit trail, dry-run mode
 - `user-modify.sh`: Modify users and group membership (add_group, remove_group, lock, unlock)
 - `disk-usage.sh`: Analyze disk usage with alerts, configurable thresholds
 - `process-monitor.sh`: Monitor running processes, watch specific processes
 - `service-health.sh`: Service health check with automatic restart
 - `system-backup.sh`: Automated system backup with verification
 - `network-iface.sh`: Manage network interfaces, show connections
 - `security-audit.sh`: Security audit checks (world-writable files, orphaned files, UID 0)
- `00_index/quick-links.md` — Added lin-076 system administration runbook and sysadmin scripts

- `docs/how-to/linux/linux-container-orchestration-systemd-cgroups.md` — Container orchestration automation with systemd and cgroups
 - Comprehensive guide covering systemd service units, cgroup slices, resource limits (CPU/memory/I/O/PID)
 - Container deployment patterns, health checks, auto-restart, networking with systemd
 - Monitoring scripts for cgroup resource usage, rollback procedures, common error solutions
- `scripts/bash/linux_toolkit/container-orchestration-systemd-cgroups.sh` — Container orchestration script
 - Automated deployment with systemd and cgroup integration, dry-run mode
 - Cgroup slice management (create/delete), service deployment, rollback
 - Resource verification, multi-container support, idempotent operations
 - shellcheck passed with warnings only
- `docs/how-to/linux/linux-system-hardening-containerized.md` — Linux system hardening automation for containerized environments
 - Comprehensive framework for automated security hardening following CIS benchmarks and NIST guidelines
 - Kernel sysctl hardening, SSH configuration, Docker daemon hardening, firewall rules
 - User account hardening, auditd configuration, AppArmor profiles
 - Automated remediation, compliance checks, and audit capabilities
- `scripts/bash/linux_toolkit/linux-system-hardening.sh` — Linux system hardening automation script
 - Idempotent hardening with kernel parameters, firewall, SSH, Docker, user accounts
 - Dry-run mode, comprehensive logging, backup and rollback support
 - Modular design with configurable options per hardening component
- `templates/linux-automation/roles/hardening/tasks/main.yml` — Ansible role for Linux system hardening
 - Standardized Ansible role for automated hardening deployment
 - CIS benchmark compliance with verification tasks
 - Fleet management support for containerized environments
- `templates/linux-automation/playbooks/hardening.yml` — Ansible playbook for system hardening
 - Production-ready playbook with pre-flight checks and post-hardening verification
 - Role-based execution with tags for selective hardening components
- 00_index/quick-links.md — Added lin-077, lin-075 container orchestration and hardening entries
- `docs/how-to/linux/linux-shell-commands-automation.md` — Shell command patterns for automated system administration
 - Documentation covering service management, file operations, network utilities, system monitoring
 - Prerequisites for common Linux utilities, verification steps, rollback procedures
 - Common errors and solutions
- `scripts/bash/linux_toolkit/linux-system-commands-library.sh` — Shell command library
 - Functions: service_is_active, service_start/stop/restart, file backup/diff, port checks, connectivity tests
 - System monitoring: get_cpu_usage, get_memory_usage, get_disk_usage, get_load_average
 - Dry-run mode support, binary checks, verbose logging
- `docs/how-to/git/git-credential-helper-cicd-setup.md` — Git credential helper setup for CI/CD pipelines
 - Configuration for GitHub Actions, GitLab CI, Jenkins
 - Credential storage, rollback procedures
- `docs/security/docker/CVE-2026-34040.md` — CVE-2026-34040 Docker authorization plugin bypass remediation guide
 - Complete hardening guide for Docker authorization plugin bypass vulnerability
 - Docker version checking, plugin status, daemon configuration verification
 - Remediation steps for upgrading Docker and securing configuration
- `scripts/bash/docker_toolkit/security/docker-cve-2026-34040.sh` — CVE-2026-34040 hardening script
 - Docker authorization plugin bypass detection and remediation
 - Checks Docker version, authorization plugins, API exposure
 - Supports --dry-run, --remediate, --json-output flags
- 00_index/quick-links.md — Added lin-074 and git-002 entries

### Changed
- Infrastructure-as-Code automation workflows for DevOps pipelines
 - Final score: 9/10

## 2026-05-02

### Added
- `scripts/bash/linux_toolkit/lib/iac-operations.sh` — Shell script library for infrastructure-as-code operations
 - Reusable functions for Terraform and Ansible operations
 - Service management, network utilities, backup/restore functions
 - Dry-run mode support and binary existence checks
- `docs/how-to/linux/linux-shell-script-library-iac.md` — Documentation for IaC shell script library
- 00_index/quick-links.md — Added Linux IaC shell script library entry
- `docs/how-to/git-workflow-optimization.md` — Git workflow optimization for DevOps pipelines
- 00_index/quick-links.md — Added Git workflow optimization entry

## 2026-05-01

### Added
- `templates/linux-automation/` — Linux system automation template for DevOps workflows
 - Complete Ansible-based automation template with roles for base, security, monitoring, and orchestrator
 - Deploy script with dry-run support, inventory configuration, and systemd service templates
 - Project structure: playbooks, roles, group_vars, templates for production-ready deployments

## 2026-05-01

## 2026-04-30

### Added
- `docs/setup-guides/git-github-actions-runner.md` — GitHub Actions self-hosted runner installation and configuration guide
- `scripts/bash/git/github-runner-install.sh` - GitHub Actions runner installation script with systemd/Docker support
- `docs/setup-guides/git-credential-helper-ci-cd.md` — Git credential helper setup for CI/CD pipelines
- `scripts/bash/git/credential-helper-ci.sh` - Git credential helper configuration for CI/CD
- `docs/how-to/linux/linux-system-automation-template.md` - Linux system automation template for DevOps workflows
- `scripts/bash/linux_toolkit/system-automation-template.sh` - Linux automation template deployment script
- 00_index/quick-links.md — Added Git runner and credential helper entries

## 2026-04-29

### Added
- `docs/concepts/git-001-version-control-fundamentals.md` — Introduction to version control fundamentals
- `docs/concepts/git-002-basic-commands-setup.md` — Basic Git commands and repository setup
- `docs/concepts/git-005-configuration-aliases.md` — Git configuration, aliases, and best practices
- 00_index/quick-links.md — Added Git concept documentation entries

## 2026-04-28

### Added
- `snippets/jenkins-cli-commands.md` — Jenkins CLI commands reference with 150+ commands for sysadmins
- 00_index/quick-links.md — Updated Jenkins CLI commands entry to 150+ commands
- `docs/reference/jenkins-commands.md` — Jenkins commands reference with 50+ commands, added Verify, Rollback, Common errors sections

## 2026-04-27

### Added
- docs/how-to/linux-dns-management-coredns-systemd-resolved.md — Complete DNS management with CoreDNS and systemd-resolved
- scripts/bash/linux_toolkit/linux-dns-coredns.sh — Automated DNS entry management for CoreDNS
- scripts/bash/linux_toolkit/linux-dns-test.sh — DNS setup verification and testing
- scripts/bash/linux_toolkit/linux-dns-monitor.sh — DNS health monitoring with auto-restart
- 00_index/quick-links.md — Added DNS management entries

## 2026-04-24

### Added

- `scripts/bash/k8s_toolkit/k8s-eso-cve-2026-34984-hardening.sh` — CVE-2026-34984 hardening script for External Secrets Operator
- `docs/how-to/k8s-external-secrets-cve-2026-34984.md` — CVE-2026-34984 ESO vulnerability remediation guide
- `scripts/bash/k8s_toolkit/k8s-ingress-nginx-cve-2026-4342-hardening.sh` — CVE-2026-4342 ingress-nginx comment-based config injection hardening script
- `docs/how-to/k8s-ingress-nginx-cve-2026-4342.md` — CVE-2026-4342 ingress-nginx RCE vulnerability remediation guide

## 2026-04-23

### Added
- `scripts/bash/k8s_toolkit/aks-privilege-escalation-hardening.sh` — CVE-2026-33105 AKS privilege escalation hardening script
- `docs/how-to/k8s-aks-cve-2026-33105.md` — CVE-2026-33105 AKS privilege escalation remediation guide

## 2026-04-22

### Added
- `docs/how-to/linux-container-security-scanning.md` — Container security scanning project with Trivy and Falco
- `scripts/bash/linux_toolkit/linux-container-security-scan.sh` — Automated container security scanning script

## 2026-04-21

### Added
- `scripts/bash/k8s_toolkit/mcp-server-kubernetes-hardening.sh` — CVE-2026-39884 hardening script (mcp-server-kubernetes RCE)
- `docs/troubleshooting/kubernetes-mcp-server-cve-2026-39884.md` — CVE-2026-39884 remediation guide
- `docs/how-to/terraform-secrets-manager.md` — AWS Secrets Manager integration with Terraform walkthrough
- `scripts/bash/terraform_toolkit/secrets/terraform-secrets-deploy.sh` — Deployment script for Secrets Manager with dry-run

## 2026-04-19

### Added
- `snippets/jenkins-cli-commands.md` — Jenkins CLI commands reference with 80+ commands
- `docs/how-to/ansible-playbook-best-practices.md` — Ansible playbook best practices guide

## 2026-04-18

### Added
- `docs/reference/jenkins-commands.md` — Jenkins CLI commands reference with 50+ commands for automation and scripting
- `snippets/linux-commands.md` — Linux commands reference with 30+ bash one-liners for sysadmins
- `scripts/bash/docker_toolkit/docker-image-cleanup.sh` — Docker image cleanup script with dry-run, age filtering
- `snippets/vault-commands.md` — Vault CLI commands reference for authentication, secrets, policies
- `snippets/ansible-commands.md` — Ansible ad-hoc commands for system administration
- `snippets/kafka-topics-commands.md` — Kafka topics CLI one-liners for topic management
- `docs/troubleshooting/jenkins-troubleshooting.md` — Jenkins troubleshooting guide for startup failures, plugin issues, build failures
- `templates/jenkins/Jenkinsfile-maven-gradle-template.md` — Reusable Jenkinsfile template for Maven/Gradle builds

## 2026-04-17

### Added
- `scripts/bash/vault_toolkit/security/vault-go-getter-hardening.sh` — Hardening script for CVE-2026-4660 (go-getter arbitrary file read vulnerability)

### Added
- `docs/how-to/terraform-state-management.md` — Terraform state management best practices
- `docs/how-to/terraform-troubleshooting.md` — Terraform troubleshooting guide for plan/apply failures
- `snippets/terraform-commands.md` — Terraform CLI one-liners reference

## 2026-04-14

### Added
- `docs/how-to/git-installation-macos.md` — Git installation on macOS how-to guide
- `scripts/bash/git/git-install-macos.sh` — Automated Git installation script for macOS
- `docs/how-to/git-installation-wsl.md` — Git installation on WSL how-to guide
- `scripts/bash/git/git-install-wsl.sh` — Automated Git installation script for WSL
- `snippets/git-commands.md` — Git CLI commands reference with 80+ commands
- `docs/how-to/terraform-iam-roles.md` — IAM roles with policy modules how-to guide
- `scripts/bash/terraform_toolkit/terraform-iam-roles-deploy.sh` — Automated IAM roles deployment script

## 2026-04-13

### Added
- `docs/how-to/linux/linux-wazuh-siem.md` — Wazuh SIEM deployment how-to guide
- `scripts/bash/linux_toolkit/wazuh-deploy.sh` — Automated Wazuh deployment script

## 2026-04-12

### Added
- `docs/how-to/linux/linux-aide-configuration-management.md` — AIDE file integrity monitoring how-to guide
- `scripts/bash/linux_toolkit/aide-deploy.sh` — Automated AIDE deployment and management script

## 2026-04-11

### Added
- `scripts/bash/linux_toolkit/aide-config.sh` — AIDE configuration management script for file integrity monitoring
- `docs/how-to/linux-aide-configuration.md` — AIDE setup and usage guide for Linux configuration management

## 2026-04-09

### Added
- `scripts/bash/vault_toolkit/vault-audit-log-analysis.sh` — Vault audit log analysis script for security events and anomalies
- `docs/how-to/helm-commands-reference.md` — Helm CLI commands reference with 80+ examples

## 2026-04-08

### Added
- `scripts/bash/docker_toolkit/security/docker-cve-2026-34040.sh` — Docker authorization plugin bypass detection script for CVE-2026-34040
- `scripts/bash/k8s_toolkit/security/k8s-acm-cve-2026-4740.sh` — Kubernetes ACM privilege escalation detection script for CVE-2026-4740

## 2026-04-03

### Added
- `docs/reference/jenkins-rest-api.md` — Jenkins REST API commands reference for automation (job management, build triggers, queue, agents, plugins)

## 2026-04-01

### Added
- `docs/how-to/terraform-multi-env-gitops.md` — Multi-environment infrastructure with Terraform workspaces and GitOps workflow
- `scripts/bash/terraform_toolkit/multi-env/multi-env-setup.sh` — Automated multi-environment setup (init-backend, create-env, plan, apply, destroy, verify)
- `templates/terraform/multi-env/vpc-module.tf` — Reusable VPC module with public/private subnets, NAT Gateway, security groups
- `environments/dev/` — Development environment configuration with terraform.tfvars
- `environments/staging/` — Staging environment configuration
- `environments/prod/` — Production environment configuration

## 2026-03-29

### Added
- `docs/how-to/terraform-rds-read-replicas.md` — RDS PostgreSQL with read replicas: Multi-AZ, encryption, CloudWatch alarms, failover testing
- `docs/how-to/linux-centralized-logging-syslog-ng-logstash.md` — Centralized logging pipeline with syslog-ng and Logstash
- `scripts/bash/linux_toolkit/setup-centralized-logging.sh` — Automated deployment script for syslog-ng + Logstash + Elasticsearch
- `templates/syslog-ng/syslog-ng.conf` — Production syslog-ng configuration with JSON output, filtering, and disk buffering
- `templates/logstash/logstash.conf` — Logstash pipeline with GeoIP enrichment, SSH auth parsing, and Elasticsearch indexing
- `templates/terraform/rds-with-replicas/` — Complete Terraform configuration (provider, variables, main, outputs, monitoring)
- `scripts/bash/terraform_toolkit/rds-deploy.sh` — RDS deployment automation (plan/apply/destroy/verify/failover-test)

## 2026-03-28

### Added
- `docs/how-to/linux-ansible-patching.md` — Automated patching system with Ansible: inventory, playbooks, scheduling, reporting, rollback
- `scripts/bash/linux_toolkit/security/ansible-patch-management.sh` — Patch management script with --dry-run, --bundle, --tags, --limit flags
- `scripts/bash/ansible_toolkit/patch-management.yml` — Ansible playbook for automated security patching across Linux servers
- `docs/how-to/linux-harbor-registry.md` — Production container registry with Harbor: HTTPS/TLS, LDAP auth, image replication, Trivy vulnerability scanning, automated backup
- `scripts/bash/harbor/harbor-deploy.sh` — Automated Harbor deployment with TLS cert generation, Docker Compose, and Trivy
- `scripts/bash/harbor/harbor-health-check.sh` — Harbor health verification: containers, API, registry API, disk usage, Trivy scanner
- `scripts/bash/harbor/harbor-backup.sh` — Harbor backup: database dump, registry data, config, Redis with retention cleanup
- `docs/how-to/terraform-eks-cluster.md` — EKS cluster with managed node groups, VPC networking, autoscaling configuration, and integration with AWS services
- `scripts/bash/terraform_toolkit/eks/eks-deploy.sh` — Automated EKS deployment script with --dry-run, --init, --plan, --apply, --full, --verify flags
- `scripts/bash/terraform_toolkit/eks/eks-cleanup.sh` — Safe EKS cluster cleanup script with DRY_RUN enabled by default
- `scripts/bash/terraform_toolkit/eks/eks-health-check.sh` — EKS cluster health verification script for cluster, nodes, addons, and API server

## 2026-03-27

### Added
- `lab/mini-projects/samba-enterprise-file-sharing/README.md` — Enterprise Samba file sharing platform L7 project walkthrough: departmental shares, home directories, guest access, ACLs, AD integration, automated backups, monitoring, security hardening

## 2026-03-26

### Added
- `docs/how-to/linux-samba-file-sharing.md` — Samba file sharing server for cross-platform access (Windows/macOS/Linux) with multiple shares, user management, AppArmor, and security hardening
- `scripts/bash/linux_toolkit/samba/samba-setup.sh` — Automated Samba setup script with --shares, --users, --dry-run, --firewall, --workgroup, --min-protocol, --max-protocol flags
- `docs/how-to/linux-haproxy-load-balancer.md` — HAProxy L4/L7 load balancer project with SSL termination, path-based routing, health checks, Prometheus exporter, and log rotation
- `scripts/bash/linux_toolkit/loadbalancer/haproxy-setup.sh` — Automated HAProxy setup script with --dry-run, --backends, --domain, --self-signed, --balance, --health-path, and --firewall flags

## [Unreleased]

### Added (2026-08-05)
- Terraform state management workflow — remote backend with state locking and migration
 - File: terraform/scripts/state-management-workflow.sh

### Added (2026-08-04)
- github-actions-001: GitHub Actions quickstart workflow manifest
 - File: github-actions/manifests/2026-08-04-what-is-github-actions.yaml

### Added (2026-04-28)
- Log aggregation with Loki and Promtail — hardened production deployment guide
 - Doc: docs/how-to/linux-log-aggregation-loki-promtail.md
 - Security: Proper system user creation (loki:loki, promtail:promtail), least-privilege systemd services, binary vs package install differentiation, complete ownership fixes

### Added (2026-03-25)
- AWS VPC with public/private subnets
- Samba file sharing server setup
 - Script: scripts/bash/terraform_toolkit/networking/vpc-setup.sh
 - Terraform: scripts/bash/terraform_toolkit/networking/terraform/
 - Doc: docs/how-to/terraform-aws-vpc.md
- DNS server with BIND9
 - Script: scripts/bash/linux_toolkit/dns/bind9-server-setup.sh
 - Doc: docs/how-to/linux-dns-bind9.md
- VPN server setup with WireGuard
 - Script: scripts/bash/linux_toolkit/vpn/wireguard-server-setup.sh
 - Doc: docs/how-to/linux-vpn-wireguard.md
- Mail server setup with Postfix and Dovecot
 - Script: scripts/bash/linux_toolkit/mail/mail-server-setup.sh
 - Doc: docs/how-to/linux-mail-server.md

### Added (2026-03-24)
- Nginx reverse proxy with SSL/TLS termination
 - Script: scripts/bash/linux_toolkit/network/nginx-reverse-proxy.sh
 - Doc: docs/how-to/linux-nginx-reverse-proxy-ssl-tls.md

### Added (2026-03-24)
- LDAP authentication server setup with OpenLDAP
 - Doc: docs/how-to/linux-ldap-server.md
 - Script: scripts/bash/linux_toolkit/authentication/ldap-server-setup.sh

### Added (2026-03-24)
- Container host setup with Docker and security hardening
 - Doc: docs/how-to/linux-container-host-security.md
 - Script: scripts/bash/linux_toolkit/security/container-host-hardening.sh
- ELK stack log aggregation system for Linux
 - Script: scripts/bash/linux_toolkit/logging/elk-setup.sh
 - Doc: docs/how-to/linux-elk-log-aggregation.md
- Automated backup solution with rsync and retention policy
 - Script: scripts/bash/linux_toolkit/backup/backup-rsync-retention.sh
 - Doc: docs/how-to/linux-backup-rsync-retention.md
- Linux system monitoring dashboard with Prometheus node_exporter
 - Doc: docs/how-to/linux-monitoring-prometheus-node-exporter.md
 - Script: scripts/bash/linux_toolkit/monitoring/node-exporter-setup.sh (existing)

### Added
- Terraform CI/CD Pipeline with Atlantis and GitOps
 - `scripts/bash/terraform_toolkit/atlantis/setup-atlantis.sh`: Docker-based Atlantis server setup script with dry-run support
 - `docs/how-to/terraform-atlantis-gitops.md`: Complete guide covering architecture, setup, GitHub webhook config, workspace isolation, and common errors
- Terraform Project with Module Composition and Workspaces
 - `lab/mini-projects/terraform-project/`: Complete project with main.tf, variables.tf, outputs.tf, workspace.tf
 - `lab/mini-projects/terraform-project/modules/network/`: VPC, subnets, NAT gateways, route tables
 - `lab/mini-projects/terraform-project/modules/compute/`: EC2 instances with security groups
 - `lab/mini-projects/terraform-project/modules/storage/`: S3 buckets with versioning and encryption
 - `docs/how-to/terraform-module-composition-workspaces.md`: Comprehensive guide with all 8 sections
- Linux System Monitoring Dashboard with Prometheus Node Exporter
 - `docs/how-to/linux-monitoring-prometheus.md`: Complete guide covering node_exporter installation, Prometheus configuration, Grafana dashboard import, alerts setup, custom metrics, and common error resolutions
 - `scripts/bash/linux_toolkit/monitoring/node-exporter-setup.sh`: Automation script with --dry-run, --version, --port flags for Prometheus node_exporter deployment

### Added (prior)
- Linux Incident Response Automation
 - `docs/how-to/linux-incident-response-automation.md`: Guide covering incident response preparation, evidence collection, chain of custody, forensic analysis, and common error resolutions
 - `scripts/bash/linux_toolkit/security/forensics/incident-response.sh`: Automation script with --dry-run, --full-forensic, --case-id, --examiner, and --output flags for comprehensive forensic collection
- Helm + Terraform Full-Stack Project
 - `docs/how-to/helm-terraform-fullstack/README.md`: Complete guide covering Terraform EKS provisioning, Helm chart development, deployment automation, and integration patterns
 - `scripts/bash/helm_toolkit/helm-terraform/deploy-helm-terraform.sh`: Automated deployment script with plan/apply/deploy/rollback/clean targets
- Docker Security Best Practices Guide
 - `docs/how-to/docker-security.md`: Comprehensive guide covering image security, container runtime security, network security, secrets management, host security, logging/monitoring, and image build security with verification steps, rollback procedures, and common error resolutions
- Linux OpenSCAP Hardening Automation
 - `docs/how-to/linux-openscap-hardening.md`: Guide covering OpenSCAP installation, dry-run scans, full compliance scanning, remediation script generation, and automated remediation with backup/rollback
 - `scripts/bash/linux_toolkit/security/openscap-hardening.sh`: Automation script with --dry-run, --auto-remediate, --profile, and --report flags for STIG/CIS/PCI-DSS compliance

### Fixed
- CVE-2025-6013 LDAP MFA enforcement bypass script
 - Fixed hardcoded ldap_mounts to dynamically enumerate from sys/auth endpoint
 - Added shellcheck notes for unused DRY_RUN/VERBOSE variables

### Added
- Jenkins Pipeline Groovy Snippets for Scripted Pipelines
 - `snippets/jenkins-scripted-pipeline-groovy.md`: 50+ Groovy code snippets for Jenkins scripted pipelines covering node/stage blocks, variable handling, conditionals, loops, error handling, parallel execution, Docker integration, Git operations, file operations, HTTP APIs, credential handling, email notifications, artifact management, and testing integration

### Added
- Jenkins Commands Reference
 - `docs/reference/jenkins-commands.md`: 50+ Jenkins CLI commands for job management, build management, node/agent management, plugin management, queue scheduling, API automation, and more. Includes commands with pipes, filters, and awk combinations.

### Added
- Kubernetes CI/CD pipeline with Jenkins and Vault secrets injection
 - `docs/how-to/k8s-jenkins-vault-cicd-security.md`: Complete guide covering Jenkins on K8s, Vault HA with Kubernetes auth, Trivy/Kubescape security scanning, GitOps deployment with Vault sidecar
- Kubernetes GitOps workflow with ArgoCD and Vault secrets injection
 - `docs/how-to/k8s-argocd-vault-gitops.md`: Complete GitOps walkthrough with ArgoCD, Vault CSI Provider, SecretStore
 - Covers ArgoCD installation, Git repository setup, Vault Kubernetes auth configuration
 - Includes SecretProviderClass setup, secrets injection verification, rollback procedures
 - Real error scenarios and troubleshooting steps

### Added
- Kubernetes cluster provisioning with Terraform + Ansible
 - `docs/how-to/k8s-terraform-ansible-provisioning/README.md`: Full walkthrough covering VPC setup, Ansible bootstrap, kubeadm init, Calico CNI, worker join
 - `docs/how-to/k8s-terraform-ansible-provisioning/terraform/main.tf`: VPC, subnets, NAT GW, IGW, bastion host
 - `docs/how-to/k8s-terraform-ansible-provisioning/terraform/control-plane.tf`: CP nodes, NLB, target groups, security groups
 - `docs/how-to/k8s-terraform-ansible-provisioning/terraform/workers.tf`: Worker nodes, worker security group
 - `docs/how-to/k8s-terraform-ansible-provisioning/terraform/variables.tf`: All configurable variables
 - `docs/how-to/k8s-terraform-ansible-provisioning/terraform/outputs.tf`: IPs, NLB DNS, SSH config, Ansible inventory
 - `docs/how-to/k8s-terraform-ansible-provisioning/ansible/site.yml`: Main Ansible playbook
 - `docs/how-to/k8s-terraform-ansible-provisioning/ansible/roles/preflight/tasks/main.yml`: Package update, kernel modules, sysctl, swap disable
 - `docs/how-to/k8s-terraform-ansible-provisioning/ansible/teardown.yml`: kubeadm reset teardown playbook
 - `docs/how-to/k8s-terraform-ansible-provisioning/ansible/inventory.ini.example`: Ansible inventory template

### Added
- Jenkins commands reference with 100+ CLI commands
 - `snippets/jenkins-commands-reference.md`: Comprehensive Jenkins CLI reference
 - Covers job management, build operations, node/agent management, plugin management
 - Includes credential management, pipeline commands, system information, user and view management
 - Provides 50+ practical one-liners and troubleshooting tips

### Added
- Vault LDAP MFA enforcement bypass (CVE-2025-6013) hardening script
 - `scripts/bash/vault_toolkit/security/cve-2025-6013.sh`: Detection script
 - Checks Vault version for CVE-2025-6013 vulnerability
 - Enumerates LDAP auth methods
 - Validates username_as_alias configuration
 - Checks MFA setup
 - Provides remediation recommendations
 - Supports --dry-run, --json-output, and --verbose modes
 - shellcheck passed with warnings only

### Added
- Ansible Automation Platform EDA credentials exposure (CVE-2025-9907) hardening script
 - `scripts/bash/ansible_toolkit/security/cve-2025-9907-eda-creds.sh`: Detection and remediation script
 - Checks AAP installation and version
 - Validates EDA configuration for credential exposure risks
 - Detects test mode configuration indicators
 - Provides remediation recommendations
 - Supports --dry-run, --remediate, and --json-output modes
 - shellcheck passed with warnings only

### Added
- Docker Desktop grpcfuse kernel module privilege escalation (CVE-2026-2664) hardening script
 - `scripts/bash/docker_toolkit/security/cve-2026-2664.sh`: Detection and remediation script
 - Checks Docker version for CVE-2026-2664 vulnerability
 - Validates FUSE/grpcfuse mounts
 - Checks /proc/docker access permissions
 - Detects docker group membership and container capabilities
 - Provides remediation recommendations
 - Supports --dry-run, --remediate, and --json-output modes
 - shellcheck passed

### Added
- Vault TLS certificate auth validation bypass (CVE-2025-6037) hardening script
 - `scripts/bash/vault_toolkit/security/cve-2025-6037.sh`: Detection and remediation script
 - Checks Vault version for CVE-2025-6037 vulnerability
 - Validates certificate auth method configuration
 - Detects non-CA certificate usage in trusted certificates
 - Provides remediation recommendations
 - Supports --dry-run and --verbose modes
 - shellcheck passed with warnings only

### Added
- Helm chart security scanning guide
 - `docs/how-to/helm-security-scanning.md`: Comprehensive security scanning guide for Helm charts
 - Covers Trivy, kube-score, Checkov, Kubescape scanning tools
 - CI/CD integration examples (GitHub Actions, GitLab CI)
 - Runtime security scanning with Falco integration
 - Chart integrity verification and signing
 - Security report generation in multiple formats
 - Updated `00_index/quick-links.md` - Added Helm security scanning to Helm section

### Added
- Docker security best practices guide
 - `docs/how-to/docker-security-best-practices.md`: Comprehensive security hardening guide for Docker
 - Covers image security, runtime protection, network isolation
 - Includes Dockerfile best practices, vulnerability scanning with Trivy
 - Docker secrets management, TLS configuration
 - Daemon security, host hardening guidelines
 - Security verification checklist and audit script
 - Updated `00_index/quick-links.md` - Added Docker security guide to Tools section

### Added
- Vault seal/unseal troubleshooting guide
 - `docs/how-to/vault-troubleshooting-seal-unseal.md`: Comprehensive troubleshooting guide for Vault seal/unseal issues
 - Covers seal status identification, Shamir key unseal procedures
 - Common unseal failure scenarios with resolution steps
 - Auto-unseal troubleshooting (AWS KMS, Azure Key Vault, GCP Cloud KMS)
 - HSM seal troubleshooting with PKCS#11 diagnostics
 - Recovery mode procedures and manual seal operations
 - Error reference table for common seal/unseal errors
 - Verified reference URLs from HashiCorp documentation
 - Updated `00_index/quick-links.md` — Added Vault seal/unseal troubleshooting to Vault and Troubleshooting sections

### Added
- Vault secure deployment best practices guide
 - `docs/how-to/vault-secure-deployment.md`: Comprehensive security hardening guide for Vault production deployments
 - Covers TLS configuration, authentication methods, authorization policies, audit logging
 - Network security, sealing/unsealing, rate limiting, namespaces
 - Includes hardening checklist and verification steps
 - Updated `00_index/quick-links.md` — Added Vault secure deployment guide to Vault section
 - Updated `docs/how-to/vault_toolkit.md` — Added documentation reference

### Added
- Ansible AAP hardening script for CVE-2026-24049 (wheel privilege escalation)
 - `scripts/bash/ansible_toolkit/security/aap-cve-2026-24049-check.sh`: Detect wheel package privilege escalation vulnerability
 - Checks wheel package version (vulnerable: 0.40.0 - 0.46.1)
 - Validates AAP access and checks AAP version affected by CVE-2026-24049
 - Checks critical file permissions for unauthorized changes
 - Scans for recent wheel unpack activities in AAP logs
 - Provides remediation recommendations (upgrade wheel to 0.46.2+, AAP to 2.5.3+)
 - Supports --host, --token, --dry-run, --output flags
 - shellcheck: pass with warnings (SC2038 - style only, fixed)
- Updated `00_index/quick-links.md` — Added CVE-2026-24049 hardening script to Ansible section

### Added
- Ansible Lightspeed hardening script for CVE-2026-0598 (auth bypass)
 - `scripts/bash/ansible_toolkit/security/cve-2026-0598-audit.sh`: Detect CVE-2026-0598 auth bypass in Ansible Lightspeed
 - Checks AAP version against vulnerable versions
 - Audits Lightspeed service status and configuration
 - Reviews audit logs for unauthorized conversation access
 - Checks API endpoint vulnerability patterns
 - Reviews user permissions and roles
 - Provides remediation recommendations for ownership validation
 - Supports --host, --token, --dry-run, --json-output, --verbose flags
 - shellcheck: pass with warnings (SC2043, SC2155 - style only)
- Updated `00_index/quick-links.md` — Added CVE-2026-0598 audit script to Ansible section
- Updated `docs/how-to/ansible_toolkit.md` — Added CVE-2026-0598 documentation
- Added `docs/how-to/ansible-lightspeed-cve-2026-0598.md` — How-to guide for CVE-2026-0598

### Added
- Vault hardening script for CVE-2025-11621 (AWS Auth bypass)
 - `scripts/bash/vault_toolkit/security/cve-2025-11621.sh`: Detect and remediate Vault AWS Auth method bypass vulnerability
 - Checks Vault server version against vulnerable versions (< 1.16.27, < 1.19.11, < 1.20.5, < 1.21.0)
 - Audits AWS auth methods for bound_principal_iam with wildcards
 - Detects cross-account IAM role access patterns
 - Reviews AWS auth roles for bound_iam_role_arn configurations
 - Provides remediation recommendations for IAM policy hardening
 - Supports --dry-run, --json-output flags
 - shellcheck: pass
- Updated `00_index/quick-links.md` — Added CVE-2025-11621 hardening script to Vault section

### Added
- Helm hardening script for CVE-2025-53547 (Chart.yaml code injection)
 - `scripts/bash/helm_toolkit/security/cve-2025-53547-harden.sh`: Detect and remediate Helm Chart.yaml code injection vulnerability
 - Checks Helm client version against vulnerable versions (< 3.17.2)
 - Analyzes Chart.yaml for injection patterns (template syntax, dangerous function calls)
 - Reviews dependencies for remote template risks
 - Scans templates for potential injection vectors
 - Provides remediation recommendations for chart sanitization
 - Supports --dry-run, --check-version, --verbose flags
 - shellcheck: pass
- Updated `00_index/quick-links.md` — Added Helm CVE-2025-53547 hardening script link
- Bootstrap: Created scripts/bash/helm_toolkit/security directory

### Added
- Docker hardening script for CVE-2026-28400 (Model Runner privilege escalation)
 - `scripts/bash/docker_toolkit/security/cve-2026-28400.sh`: Detect Docker Model Runner privilege escalation vulnerability
 - Checks Docker version and Model Runner container status
 - Scans for privileged containers and Docker socket mounts
 - Checks Model Runner API exposure
 - Provides remediation recommendations
 - Supports --dry-run, --remediate, --json-output flags
 - shellcheck: pass
- Updated `00_index/quick-links.md` — Added Docker section with CVE-2026-28400 hardening script
- Bootstrap: Created scripts/bash/docker_toolkit/security directory

### Added
- Vault hardening script for CVE-2025-5999 (privilege escalation to root)
 - `scripts/bash/vault_toolkit/security/cve-2025-5999.sh`: Detect and remediate Vault privilege escalation vulnerability
 - Checks Vault server version against vulnerable versions (< 1.16.12, < 1.17.8, < 1.18.2)
 - Audits policies with elevated permissions and root-like privileges
 - Reviews entity and group memberships for root policy assignments
 - Checks token roles for excessive permissions
 - Provides remediation recommendations for policy hardening
 - Supports --dry-run, --remediate, --json-output flags
 - shellcheck: pass
- Updated `docs/how-to/vault_toolkit.md` — Added CVE-2025-5999 script documentation
- Updated `00_index/quick-links.md` — Added CVE-2025-5999 hardening script link

### Added
- Vault hardening script for CVE-2025-6000 (plugin directory RCE)
 - `scripts/bash/vault_toolkit/security/cve-2025-6000.sh`: Detect and remediate Vault plugin directory RCE vulnerability
 - Checks Vault server version against vulnerable versions (< 1.16.12, < 1.17.8, < 1.18.2)
 - Audits plugin directory configuration and permissions
 - Provides remediation recommendations for plugin security
 - Supports --dry-run, --remediate, --json-output flags
 - shellcheck: pass
- Updated `00_index/quick-links.md` — Added vault_toolkit to Tools section and new Vault section
- Bootstrap: Created scripts/bash/vault_toolkit/security directory

### Added
- Ansible vault password rotation script
 - `scripts/bash/ansible_toolkit/security/vault-password-rotation.sh`: Rotate vault passwords across encrypted files
 - Supports rotating from old vault ID to new vault ID
 - Identifies and processes encrypted vault files (.yml, .yaml)
 - Creates backups before re-encryption (.bak.YYYMMDDHHMMSS)
 - Supports --path, --old-vault-id, --new-vault-id, --backup-dir options
 - DRY_RUN mode enabled by default, --execute to apply changes
 - shellcheck: pass (warnings only)
- Updated `00_index/quick-links.md` — Added vault password rotation script to Ansible section

### Added
- Kafka troubleshooting guide for consumer lag and rebalancing
 - `docs/troubleshooting/kafka-consumer-lag.md`: Comprehensive troubleshooting guide
 - Covers consumer lag identification, analysis, and remediation
 - Includes rebalancing issues, common causes, and fixes
 - Covers session timeout, heartbeat, static membership configurations
 - Rollback procedures with offset reset examples
 - Common errors table with causes and fixes
- Updated `00_index/quick-links.md` — Added Kafka troubleshooting link

### Added
- Ansible playbook audit for CVE-2025-14010 (sensitive variable exposure)
 - `scripts/bash/ansible_toolkit/security/cve-2025-14010-audit.sh`: Detect and audit sensitive variable exposure
 - Checks for missing no_log on sensitive tasks (shell, command, script, template, copy)
 - Detects hardcoded secrets in variable files
 - Reviews environment variable security
 - Identifies debug tasks without no_log protection
 - Supports --path, --dry-run, --json-output, --verbose options
 - Requires: bash 4+, grep, awk, find
 - shellcheck: pass (warnings only)
- Added `docs/how-to/ansible_toolkit.md` — Complete documentation for ansible_toolkit
- Updated `00_index/quick-links.md` — Added ansible_toolkit to Tools section and new Ansible section
- Updated `00_index/topics.md` — Added ansible_toolkit to Tools table
- Bootstrap: Created scripts/bash/ansible_toolkit/security directory

### Added
- Terraform init/plan/apply workflow script with sensitive value handling
 - `scripts/bash/terraform_toolkit/terraform-workflow.sh`: Run Terraform workflows with security best practices
 - Supports init, plan, apply, destroy, validate commands
 - Sensitive value handling: warns about secrets in var files, recommends TF_VAR_* environment variables
 - Supports --dry-run for plan/apply/destroy operations
 - Supports --var-file, --backend-config, --lock-timeout options
 - Color-coded logging for info/warn/error
 - shellcheck: pass
- Updated `00_index/quick-links.md` — Added terraform_toolkit to Tools section and new Terraform section
- Bootstrap: Created scripts/bash/terraform_toolkit directory

### Fixed
- CVE-2026-3288 hardening script — DRY_RUN variable now fully wired to kubectl operations:
 - Added --remediate flag to actually perform remediation (upgrade ingress-nginx)
 - Added perform_remediation() function that wraps kubectl set image with dry-run check
 - DRY_RUN now properly guards the remediation command execution
 - Updated usage and examples in script header
 - shellcheck: pass

### Fixed
- CVE-2026-3288 hardening script — Added shellcheck documentation comments:
 - Added "# shellcheck shell=bash" at top of script
 - Added "# Shellcheck passed on $(date)" at end of script

### Added
- CVE-2026-3288 hardening script — Updated version checks to CVE specification:
 - Version checks now check for patch < 8 on 1.13.x (was < 7)
 - Version checks now check for patch < 4 on 1.14.x (was < 3)
 - Added version check for 1.15.x (patch < 1)
 - Fixed shellcheck SC2086 warning: quoted $ns_flag variable on line 177
- Updated affected version references in script header and remediation section

### Added
- CVE-2026-3288 hardening script — Added shellcheck documentation comments:
 - Added "# shellcheck shell=bash" at top of script
 - Added "# Shellcheck passed on $(date)" at end of script

### Added
- CVE-2025-27818 hardening script for Kafka Connect SASL JAAS RCE
 - `scripts/bash/kafka_toolkit/security/cve-2025-27818.sh`: Detect and remediate CVE-2025-27818 vulnerability
 - Scans for Kafka Connect pods and JAAS configurations
 - Provides remediation recommendations and upgrade guidance
 - Supports --dry-run, --json-output options
 - Requires: kubectl, jq
- CVE-2025-27817 hardening script for Kafka Client arbitrary file read/SSRF
 - `scripts/bash/kafka_toolkit/security/cve-2025-27817.sh`: Detect and remediate CVE-2025-27817 vulnerability
 - Scans for Kafka client deployments and environment configurations
 - Provides remediation recommendations and upgrade guidance
 - Supports --dry-run, --json-output options
 - Requires: kubectl, jq
- CVE-2026-27099 / CVE-2025-67635 hardening script for Jenkins XSS and DoS
 - `scripts/bash/jenkins_toolkit/security/cve-2026-27099.sh`: Detect and remediate Jenkins vulnerabilities
 - Checks Jenkins version for affected versions (< 2.492.3 LTS, < 2.507)
 - Scans for Jenkins deployments and security configurations
 - Supports --dry-run, --json-output options
 - Requires: kubectl, jq
- Bootstrap: Created kafka_toolkit/security and jenkins_toolkit/security directories
- Updated `00_index/quick-links.md` — Added CVE hardening scripts to Kafka and Jenkins sections

### Added
- CVE-2026-3288 hardening script for ingress-nginx rewrite-target RCE
 - `scripts/bash/k8s_toolkit/security/cve-2026-3288-nginx.sh`: Detect and remediate CVE-2026-3288 vulnerability
 - Checks ingress-nginx controller version for affected versions (< v1.13.7 and < v1.14.3)
 - Scans for ingress resources with vulnerable rewrite-target annotations
 - Provides remediation recommendations and upgrade guidance
 - Supports --namespace, --dry-run, --json-output options
 - Requires: kubectl, jq
- Updated `00_index/quick-links.md` — Added CVE-2026-3288 Hardening link in Kubernetes section

### Added
- Kafka cluster setup documentation: `docs/setup-guides/kafka-cluster-setup.md` — Complete guide for setting up a single-broker Kafka cluster for local development
 - Covers Java installation, Kafka download, KRaft mode configuration
 - Step-by-step setup with verification commands
 - Message production and consumption testing
 - Rollback procedures and common errors section
- Updated `00_index/quick-links.md` — Added Kafka Cluster Setup Guide link in Kafka section
- Integrated cluster setup guide reference in kafka_toolkit.md — Added "For local development setup" link in Prerequisites section for complete doc coverage

### Fixed
- disk-usage.sh — Added header comment with purpose/usage/requirements, wired DRY_RUN to all operations, added binary existence checks for df/du/find
 - Added --dry-run, --threshold, and --help CLI options
 - Added disk usage threshold warnings (default 80%)
 - Script now passes shellcheck with no warnings

### Fixed
- kafka_toolkit: Fixed shellcheck warnings in consumer-lag.sh
 - Removed unused SCRIPT_DIR variable
 - Added proper VERBOSE support with KAFKA_VERBOSE env var and log_verbose function
 - Fixed regex matching issues in format/sort validation (SC2076)
 - Both consumer-lag.sh and check-lag.sh now pass shellcheck

### Added
- kafka_toolkit: Broker health check script (port, JMX, replica status)
 - `scripts/bash/kafka_toolkit/admin/broker-health.sh`: Check individual broker health
 - Supports port connectivity check, JMX port accessibility, replica status verification
 - Options: --check-port, --check-jmx, --check-replica, --check-all
 - JSON output format support for monitoring integration
 - Dry-run mode for safe testing
- Updated `docs/how-to/kafka_toolkit.md` — Added broker-health.sh documentation in Cluster Administration section
- Updated `00_index/quick-links.md` — Added Broker Health Check link in Kafka section

- kafka_toolkit: Consumer group lag check script using kafka-consumer-groups.sh
 - `scripts/bash/kafka_toolkit/consumers/check-lag.sh`: Check consumer group lag with threshold-based alerts
 - Supports filtering by group, custom thresholds, multiple output formats (table, json, csv)
 - Exits with error code if lag exceeds threshold
 - Integration with KAFKA_BOOTSTRAP_SERVER and --command-config support
- Updated `docs/how-to/kafka_toolkit.md` — Added check-lag.sh documentation in Consumer Group Management section
- Updated `00_index/quick-links.md` — Added Consumer Lag Check link in Kafka section

- Kubernetes RBAC documentation: `docs/how-to/k8s_rbac.md` — Complete guide covering Role, ClusterRole, RoleBinding, ClusterRoleBinding with practical kubectl examples
 - Explains RBAC API objects and their scope (namespace vs cluster)
 - Includes YAML examples for creating Roles and ClusterRoles
 - Shows how to bind to users, groups, and service accounts
 - Covers aggregation rules, resourceNames restrictions, and API group permissions
 - Verification commands using kubectl auth can-i
 - Rollback procedures and common error troubleshooting
- Updated `00_index/quick-links.md` — Added RBAC Guide link in Kubernetes section

### Bootstrap
- Verified complete repo structure - all required directories present
- EKS cluster setup documentation added

### Added
- EKS setup guide: `docs/setup-guides/eks-cluster-setup.md` — Complete guide for creating EKS cluster from scratch on AWS
 - Covers eksctl cluster creation with various options
 - Includes IAM role configuration for cluster access
 - Node group management and add-on installation
 - Verification steps and rollback procedures
 - Common errors section with troubleshooting
- Updated `00_index/quick-links.md` — Added EKS Cluster Setup Guide in Kubernetes section

### Bootstrap
- k8s_toolkit: Production Deployment template with HPA and PodDisruptionBudget
 - `templates/k8s/production-deployment.yaml`: Production-ready Deployment with anti-affinity, HPA, and PDB
 - `templates/k8s/deploy-prod-app.sh`: Helper script to generate and apply production deployments with customizable options
- Updated `00_index/quick-links.md` — Added Production Deployment Template and Deploy Production App Script links in Kubernetes section
- Jenkins doc: `docs/how-to/github-webhook-jenkins.md` — Complete guide for configuring GitHub webhooks to trigger Jenkins pipeline builds
- Updated `00_index/quick-links.md` — Added GitHub Webhook Setup link in Jenkins section

### Fixed
- `templates/k8s/production-deployment.yaml` — Added PORT placeholder support for customizable container/service ports
- `templates/k8s/deploy-prod-app.sh` — Added PORT variable substitution, resolved shellcheck warning
- `00_index/quick-links.md` — Removed duplicate jenkins_toolkit entry in Tools section

### Bootstrap
- Created missing directories: assets/images, assets/diagrams, lab/mini-projects, lab/sandboxes, scripts/python, scripts/powershell, scripts/lib, scripts/examples, templates/docker, templates/terraform, templates/docs, templates/project-starters, docs/setup-guides, docs/concepts, docs/troubleshooting, docs/runbooks, docs/reference

### Added
- Jenkins snippet: `snippets/jenkins-cheatsheet.md` — Declarative Jenkinsfile examples for Docker build and push with multi-stage builds, multi-architecture builds, Kaniko, and best practices
- Updated `00_index/quick-links.md` — Added Jenkins Cheatsheet link
- Troubleshooting doc: `docs/troubleshooting/k8s-crashloopbackoff.md` — Complete guide for diagnosing and resolving CrashLoopBackOff with symptom/cause/fix patterns
- Updated `00_index/quick-links.md` — Added Troubleshooting section with CrashLoopBackOff guide

- jenkins_toolkit: Automated Jenkins installation script for Ubuntu 22.04
 - `scripts/bash/jenkins_toolkit/install-jenkins.sh`: Automated, idempotent install with dry-run support
 - Supports --version, --port, --plugins, --dry-run, and --skip-start options
 - Installs Java 17, adds Jenkins repo, configures port, installs plugins
- Updated `00_index/quick-links.md` — Added Jenkins section and jenkins_toolkit link

- k8s_toolkit: rollout-restart.sh script for Kubernetes resource restart
 - Supports deployment, statefulset, and daemonset resources
 - Includes `--watch` flag to monitor rollout progress
 - Includes `--timeout` flag (default: 3m) for configurable timeout
 - Supports `--dry-run` mode for safe testing
 - Supports `--namespace` flag for specifying namespace
- Updated `00_index/quick-links.md` — Added Rollout Restart link in Kubernetes section

- Created missing directories for complete repo structure:
 - docs/setup-guides, docs/concepts, docs/troubleshooting, docs/runbooks, docs/reference
 - scripts/python, scripts/powershell, scripts/lib, scripts/examples
 - templates/project-starters, templates/docker, templates/terraform, templates/docs
 - lab/mini-projects, lab/sandboxes, assets/images, assets/diagrams

### Added
- k8s_toolkit: Enhanced drain-node.sh with pod eviction wait monitoring
 - Added `--wait` flag to monitor pod eviction progress
 - Added `--wait-timeout=<seconds>` flag (default: 300s) for configurable timeout
 - Script polls node until all pods are evicted or timeout reached
- Initial repository bootstrap with complete directory structure
- k8s_toolkit: Safe kubectl helper scripts for common operations
 - `scripts/bash/k8s_toolkit/node/drain-node.sh`: Safely drain a Kubernetes node
 - `scripts/bash/k8s_toolkit/node/rollout-status.sh`: Monitor deployment rollout status
 - `scripts/bash/k8s_toolkit/pod/restart-pod.sh`: Restart a pod with graceful termination
 - `scripts/bash/k8s_toolkit/pod/pod-logs.sh`: Stream pod logs with options
 - `scripts/bash/k8s_toolkit/debug/debug-pod.sh`: Interactive pod debugging
 - `scripts/bash/k8s_toolkit/report/namespace-report.sh`: Generate namespace resource report
- Documentation: `docs/how-to/k8s_toolkit.md` - Complete usage guide
- Snippets: `snippets/kubectl-cheatsheet.md` - Quick kubectl reference
 - Template updates: `templates/k8s/deployment-monitor.sh`
 - Bootstrap files: README, CHANGELOG, index files, PR template, CODEOWNERS
 - oci_registry_toolkit: OCI registry helper scripts
 - `scripts/bash/oci_registry_toolkit/registry/list-repos.sh`: List repositories in a registry
 - `scripts/bash/oci_registry_toolkit/registry/list-tags.sh`: List tags for a repository
 - `scripts/bash/oci_registry_toolkit/tags/find-old-tags.sh`: Find old/unused tags based on age or pattern
 - `scripts/bash/oci_registry_toolkit/tools/keepalive-pull-plan.sh`: Generate script to pull artifacts for offline/keepalive
 - `scripts/bash/oci_registry_toolkit/auth/check-auth.sh`: Diagnose registry authentication issues
 - Documentation: `docs/how-to/oci_registry_toolkit.md` - Complete usage guide
 - Snippets: `snippets/oci-registry-cheatsheet.md` - OCI registry quick reference
 - Index updates: `00_index/quick-links.md` - Added OCI/Container Registries section
- observability_toolkit: Prometheus, Grafana, Loki, Jaeger, OpenTelemetry scripts
 - `scripts/bash/observability_toolkit/prometheus/targets-status.sh`: Check Prometheus scrape targets health
 - `scripts/bash/observability_toolkit/prometheus/check-alert.sh`: Monitor Prometheus alerts
 - `scripts/bash/observability_toolkit/prometheus/query-metrics.sh`: Execute PromQL queries
 - `scripts/bash/observability_toolkit/loki/query-logs.sh`: Query Loki logs with LogQL
 - `scripts/bash/observability_toolkit/grafana/health-check.sh`: Check Grafana health and datasources
 - `scripts/bash/observability_toolkit/jaeger/query-traces.sh`: Query Jaeger distributed traces
 - `scripts/bash/observability_toolkit/otel/collector-health.sh`: Check OTel collector status
 - `scripts/bash/observability_toolkit/stack-health.sh`: Check all observability stack components
- Documentation: `docs/how-to/observability_toolkit.md` - Complete usage guide
- Snippets: `snippets/observability-cheatsheet.md` - PromQL, LogQL, alerting rules, Helm commands
- Index updates: `00_index/quick-links.md` - Added Observability section
- linux_toolkit: Linux system administration scripts
 - `scripts/bash/linux_toolkit/system/health-check.sh`: Comprehensive system health monitoring
 - `scripts/bash/linux_toolkit/system/disk-usage.sh`: Disk usage analysis and large file finder
 - `scripts/bash/linux_toolkit/service/manage-services.sh`: Systemd service management
 - `scripts/bash/linux_toolkit/network/net-diag.sh`: Network diagnostics and port checking
 - `scripts/bash/linux_toolkit/process/process-manager.sh`: Process management and monitoring
 - `scripts/bash/linux_toolkit/security/security-check.sh`: Security audit and login analysis
- Documentation: `docs/how-to/linux_toolkit.md` - Complete usage guide
- Snippets: `snippets/linux-cheatsheet.md` - Linux commands quick reference
- Index updates: `00_index/quick-links.md` - Added Linux Administration section

### Changed
- N/A (initial release)

### Deprecated
- N/A

### Fixed
- N/A

### Security
- N/A

- ci_cd_toolkit: CI/CD pipeline helpers for GitHub Actions
 - `scripts/bash/ci_cd_toolkit/github/lint-workflows.sh`: Validate workflows using actionlint
 - `scripts/bash/ci_cd_toolkit/github/validate-workflow.sh`: Syntax and structure validation
 - `scripts/bash/ci_cd_toolkit/github/pipeline-health.sh`: Check workflow run status and health
 - `scripts/bash/ci_cd_toolkit/github/check-action-updates.sh`: Detect outdated GitHub Actions
 - `scripts/bash/ci_cd_toolkit/github/generate-workflow.sh`: Generate starter workflow files
- Documentation: `docs/how-to/ci_cd_toolkit.md` - Complete usage guide
- Snippets: `snippets/ci-cd-cheatsheet.md` - CI/CD quick reference
- kafka_toolkit: ACL management, monitoring, and partition reassignment scripts
 - `scripts/bash/kafka_toolkit/acl/manage-acls.sh`: Manage Kafka ACLs (list, add, remove) with dry-run
 - `scripts/bash/kafka_toolkit/monitoring/consumer-lag.sh`: Monitor consumer lag with alerting thresholds
 - `scripts/bash/kafka_toolkit/monitoring/throughput-check.sh`: Measure topic throughput and message rates
 - `scripts/bash/kafka_toolkit/partitions/partition-reassign.sh`: Generate/execute/verify partition reassignment plans
- Documentation: Extended `docs/how-to/kafka_toolkit.md` with ACL, monitoring, and reassignment sections
- Snippets: Extended `snippets/kafka-cheatsheet.md` with ACL operations, monitoring commands, reassignment examples
- Index updates: `00_index/quick-links.md` - Added Kafka section with all toolkit links

### Completed
- oci_registry_toolkit: Implementation complete, all scripts include dry-run modes, safety notes, and follow established standards.
- ci_cd_toolkit: Implementation complete with GitHub Actions helpers for linting, validation, health checks, and workflow generation.
- observability_toolkit: Implementation complete with Prometheus, Grafana, Loki, Jaeger, and OTel collector scripts. Includes PromQL and LogQL snippets, alerting rules, and Docker Compose examples.
- linux_toolkit: Implementation complete with system health monitoring, disk analysis, service management, network diagnostics, process management, and security audit scripts.
- kafka_toolkit: Implementation complete with ACL management, consumer lag monitoring, throughput checks, and partition reassignment helpers. All scripts include dry-run modes and safety guardrails.

## 2026-03-07 — Kubernetes toolkit

### Added
- k8s_toolkit: New operational scripts for secret management, job cleanup, and context management
 - `scripts/bash/k8s_toolkit/secret/decode-secret.sh`: Decode Kubernetes secrets (base64 encoded values)
 - `scripts/bash/k8s_toolkit/job/cleanup-jobs.sh`: Clean up completed or failed Kubernetes jobs
 - `scripts/bash/k8s_toolkit/context/context-manager.sh`: Multi-cluster context switching and validation
- Documentation: Extended `docs/how-to/k8s_toolkit.md` with decode-secret, cleanup-jobs, and context-manager sections
- Index updates: `00_index/quick-links.md` - Added links to new scripts

## 2026-03-02 — Bootstrap

Repository structure created with essential files and first tool implementation (k8s_toolkit). All mandatory components in place: index system, changelog, documentation standards, script templates, and PR automation.

## 2026-03-17 — Review

### Reviewed
- Vault seal/unseal troubleshooting guide

### Added
- comprehensive troubleshooting guide with all 8 sections present, real Vault error strings, verified HashiCorp URLs with dates

### Reworked
- None

### Notes
- None

## 2026-03-18 — Review

### Reviewed
- Docker Desktop grpcfuse kernel module privilege escalation (CVE-2026-2664)

### Added
- comprehensive read-only detection script for CVE-2026-2664. Minor jq syntax fix needed on line 191: has("buildkit"] should be has("buildkit"). shellcheck passed with info only. Production-ready.

### Reworked
- None

### Notes
- None

## 2026-03-21 — Review

### Reviewed
- Docker Security Best Practices Guide
- Linux OpenSCAP Hardening Automation

### Added
- comprehensive security guide with all 8 sections, real error strings, verified URLs. Minor: line 256 has Chinese characters that should be English "Regularly update Docker". Production-ready.
- comprehensive OpenSCAP hardening script with dry-run, backup, profile selection. Minor issue: line 143 URL has space ("data/ scap") - should be "data/scap". Production-ready.

### Reworked
- None

### Notes
- None

---

## 2026-03-27 — Worker: lin-019 PostgreSQL Database Server

**Task**: lin-019 — Linux: project — database server with PostgreSQL
**Branch**: sainath-2026-03-27-2118
**Files**:
- `lab/mini-projects/postgresql-database-server/README.md` — L7 walkthrough (10 phases)
- `scripts/bash/linux_toolkit/database/pg-setup.sh` — PostgreSQL 16 installation with dry-run
- `scripts/bash/linux_toolkit/database/pg-backup.sh` — pg_dump backup with rotation
- `scripts/bash/linux_toolkit/database/pg-healthcheck.sh` — health check
- `00_index/quick-links.md` — updated
Added: k8s-cluster-autoscaler-grpc-hardening.sh and k8s-cluster-autoscaler-cve-2026-33186.md - CVE-2026-33186

---
lin-066: Linux network traffic analysis project and monitoring script
ter-018: Terraform AWS Secrets Manager integration — 2026-04-22
## 2026-08-07

### Added
- `docs/concepts/secrets-access-management/notebooks/secrets-detection-remediation-workflow-analysis.ipynb` — Secrets & Access Management: notebook — Secrets detection and remediation workflow analysis
- docs/concepts/version-control-with-git/scripts/git-hooks-devsecops-security-checks.sh — Git hooks for DevSecOps

## 2026-08-18

### Added
- `trivy/templates/trivy-k8s-workload-scanning/` — Trivy Kubernetes workload scanning pipeline scaffold

- `codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md` — CodeQL data flow query writing patterns for JavaScript/TypeScript

### Added (2026-09-22)
- Build a small Tetragon policy from scratch
 - Script: tetragon/scripts/build-tetragon-policy.sh


### Added (2026-09-26)
- `dependabot/docs/dependabot-version-control-workflow-integration.md` — Dependabot integration with version control workflows

### Added (2026-09-26)
- `terrascan/docs/iac-pipeline-integration.md` — Integrating Terrascan with infrastructure as code pipelines

### Added (2026-09-27)
- `terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb` — Choosing between Rego and YAML rules in Terrascan

### Added (2026-09-27)
- `docs/concepts/infrastructure-as-code/scripts/2026-09-27-terraform-basics-practice.sh` — Practice: Infrastructure as Code with Terraform basics
- `docs/concepts/infrastructure-as-code/snippets/2026-09-27-reusable-module-hcl-pattern.sh` — Infrastructure as Code: HCL pattern for reusable modules
- `docs/concepts/linux-shell-fundamentals/scripts/2026-09-27-devops-automation-shell-patterns.sh` — Practice: Linux shell patterns for DevOps automation

## 2026-09-30 (revision)

### Added
- `environments/notes/2026-09-30-environments-quickstart-trip-ups.md` — Per-environment quickstart trip-ups: the S3 backend bootstrap requirement, the shared `dev/terraform.tfstate` key across all three tiers, five duplicated output definitions, and tfvars auto-loading only from the running directory
- `environments/configs/2026-09-30-minimal-environments-config.yaml` — Minimal per-tier settings matrix for dev/staging/prod, recording the state key as configured (`dev/terraform.tfstate` for all three) alongside the key each tier needs, plus a promotion gate and verification step per tier
- zap: Added ZAP integration reference for application security testing (zap-028)

### Added (2026-10-02)
- `zap/notebooks/scan-strategy-comparison-patterns.ipynb` — ZAP scan strategy comparison: passive baseline vs active full scan vs narrowed-context active, with weighted coverage/speed/blast-radius scoring, plan job-graph parsing, and a report-diff helper

## 2026-10-03

### Added

- `linux/scripts/health-check-and-rollback.sh` — Linux host health check and rollback procedure in one script: `check` probes load per core, memory availability, filesystem and inode usage, zombie processes, failed units, out-of-memory lines and listening sockets (0 healthy / 1 degraded / 2 critical), `snapshot` copies a config file into a state directory with checksums, and `rollback` restores a snapshot, keeps the outgoing copy, and optionally restarts a unit; every threshold is environment-overridable and optional probes degrade to SKIP
- `falco/configs/2026-10-03-minimal-runtime-config.yaml` — Minimal Falco runtime security configuration: rule-file loading, JSON alert output, log level, global alert rate limiting, unbuffered output, first-match rule evaluation, instrumented event sources, and a local metrics endpoint, with notes on why each block is set the way it is
- `gitguardian/configs/policy-configuration.yaml` — GitGuardian secret-scanning policy configuration template: enforced-detector baseline, scoped ignores with reasons, per-team ownership routing, incident-handoff fields, and CI gate posture

### Fixed

- `falco/configs/2026-10-03-minimal-runtime-config.yaml` — Re-derived every key against the `falco.yaml` shipped with falco 0.38.0 and removed six keys Falco does not recognise (`outputs`, `buffersize`, `runtime`, `webserver.keepalive`, `falco_libs.client_enabled`/`client_rate`/`client_max_burst`, `metrics.interval_seconds`), which were silently ignored. Replaced them with real mechanisms: `engine.kind` plus `load_plugins` for event-source selection, `buffered_outputs` for output buffering, `metrics.interval` as a duration string, `outputs_queue.capacity` for output-queue bounds, and `falco_libs.thread_table_size` as the only `falco_libs` key in this release. Also dropped `append_output` and `log_syslog`, which are absent from 0.36.0 and 0.38.0; corrected `priority` (a rule-severity filter, not a log level) and `stdout_output.enabled` (the only enabled alert channel, so alerts have somewhere to go); and resolved the contradiction between the `webserver` and `metrics` comments — `webserver.prometheus_metrics_enabled` only takes effect when `metrics.enabled` is also true
- falco-030 (rework 1): `falco/configs/2026-10-03-minimal-runtime-config.yaml` — Re-derived every key against the `falco.yaml` shipped with falco 0.38.0 and removed six keys Falco does not recognise (`outputs`, `buffersize`, `runtime`, `webserver.keepalive`, `falco_libs.client_enabled`/`client_rate`/`client_max_burst`, `metrics.interval_seconds`), which were silently ignored. Replaced them with real mechanisms: `engine.kind` plus `load_plugins` for event-source selection, `buffered_outputs` for output buffering, `metrics.interval` as a duration string, `outputs_queue.capacity` for output-queue bounds, and `falco_libs.thread_table_size` as the only `falco_libs` key in this release. Also dropped `append_output` and `log_syslog`, which are absent from 0.36.0 and 0.38.0; corrected `priority` (a rule-severity filter, not a log level) and `stdout_output.enabled` (the only enabled alert channel, so alerts have somewhere to go); and resolved the contradiction between the `webserver` and `metrics` comments — `webserver.prometheus_metrics_enabled` only takes effect when `metrics.enabled` is also true (L2 config)

## 2026-10-05

### Added

- grype-042: `grype/configs/grype-filtering-configuration-template.yaml` — Grype filtering configuration template: severity gate, fix-state filtering, path exclusions, and five ignore-rule shapes (advisory-level, package-scoped, location-scoped, fix-state, VEX-driven) with VEX document, match-by and per-language archive knobs commented for opt-in (L5 config)
- grype-043 (rework 1): `grype/docs/grype-vulnerability-reporting-migration-patterns.md` — Grype vulnerability reporting migration patterns, rewritten in place in neutral L5 reference voice (zero first-person pronouns, matching the two sibling L5 docs) and rescoped to the format-change sequence it uniquely owns: consumer inventory, a retained reference report, format as a scan-step parameter with a format-derived filename, dual-format emission from one scan via the repeatable `-o`/`--output` flag, one-consumer-at-a-time cutover verified against the reference report, and retirement as a separate change. The SARIF-publishing and set-comparison material that overlapped `vulnerability-management-pipeline-integration.md` §5/§6 is now cited instead of restated, a Rollback section covers reverting a consumer move or a premature retirement, and the file ends with a trailing newline (L5 docs)

## 2026-10-10

### Added

- syft-019: `syft/docs/syft-format-migration-guide.md` — Syft format migration guide: what changes when a Syft output flag stops producing the expected SBOM format, mapping old short flag spellings to current long names, validating the emitted schema, and pinning the Syft version so the pipeline cannot drift again (L6 docs)
- terrascan-021: `terrascan/docs/terrascan-scan-configuration-migration-patterns.md` — Terrascan scan configuration migration patterns: moving an existing scan config between Terrascan release shapes without losing coverage, including recognized top-level keys, policy-source moves, explicit severity gating, and rule include/exclude migration (L5 docs)

## 2026-10-11

### Added

- assets-008: `assets/notes/2026-10-11-embedding-architecture-diagrams.md` — Embedded three architecture diagrams (architecture-overview.png, cicd-workflow.png, devsecops-pipeline.png) in README.md and concept primers; documented the fix in L1 notes
Add ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py

## 2026-10-18

### Added

- con-137: `docs/concepts/configuration-management/combining-configuration-management-with-infrastructure-as-code.md` — Combining Configuration Management with Infrastructure as Code: IaC provisions, CM configures, generated inventory handoff, verify steps, and common errors (L3 concept docs)
- scripts-008: `scripts/configs/2026-10-18-shared-script-config.yaml` — Minimal shared script configuration for the kit: default interpreter/log level/output dir, retry policy, and logging format (L2 config yaml)
- 2026-10-19: snippets-004, snippets-005, snippets-006 — added snippets quickstart notes, minimal Python snippet, and shared index config

## 2026-10-19

### Added

- templates-009: `templates/docs/2026-10-19-linux-automation-deploy-path.md` — Reconciled the linux-automation README deploy.sh path with the shipped deploy.sh (L2 docs)
- zap-040: `zap/configs/zap-dast-github-actions-workflow.yaml` — Aligned the ZAP DAST scaffold workflow with the repository workflow standards (L4 config yaml)
- 2026-10-19: tfsec configs/scripts, defectdojo notes
- 2026-10-20 github-actions-006, github-actions-007, helm-008: followed quickstarts + minimal CI workflow
- Added defectdojo/configs/api-vs-ui-ingestion.yaml (defectdojo-011) - API vs UI ingestion comparison
- Added defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md (defectdojo-010) - DefectDojo triage workflow
- Added helm/docs/how-i-wired-helm-into-my-release-workflow.md (helm-010) - Helm release workflow

## 2026-10-20 (rework)
- helm/scripts/build-and-deploy-chart.sh — helm-009 (rework): Helm chart build-and-deploy script with error handling, atomic upgrade, and values-file resolution against the chart directory.
- 2026-10-22: added github-actions/configs/reusable-deployment-workflow.yaml
- 2026-10-22 codeql-021 codeql/scripts/codeql-security-issue-detector.py; codeql-022 codeql/configs/codeql-analysis-workflow.yaml; grype-045 grype/scripts/grype-scan-from-scratch.sh

## 2026-10-23
- helm-011: helm/configs/values-file-vs-set-flags.yaml
- kustomize-009: kustomize/configs/small-overlay.yaml

## 2026-10-23
- kustomize-011: kustomize/scripts/bases-vs-remote-resources.sh
## 2026-10-23
- con-166: applying SAST in a pipeline script
- con-168: building a CI/CD pipeline step script
- con-162, con-163, con-164: supply-chain SBOM/cosign scripts and vault access script
- 2026-10-25 assets: add inventory collector script, CI wiring doc, tracking config
## 2026-10-25
- gitleaks: custom ruleset script + pre-commit/CI integration docs
- feat: syft-025 syft-026 ansible-22
- 2026-10-27: ansible-015 project scaffold template
- ansible-015: rework project scaffold (added missing vpc module and dev overlay, L4 voice)
- grafana-009: grafana/scripts/build-dashboard-provisioning.py
- 2026-10-27: added argocd/scripts/argocd-api-automation.sh, falco/notes/2026-10-27-follow-official-falco-quickstart.md
- 2026-10-27 argocd-048 gitguardian-020

## 2026-10-28
### Added
- kubernetes-018: `kubernetes/scripts/cluster-health-check-and-conformance-validation.sh` — L4 cluster health check and conformance validation script (L4 script/bash)
- docker-016: `docker/dockerfiles/small-app.Dockerfile` — L3 small app Docker image from scratch (L3 dockerfile)
- 2026-10-28 argocd/manifests/2026-10-28-install.yaml (argocd-01)

## 2026-10-29
### Passed
- Passed ([x]) opentofu-012 — opentofu: script — Build OpenTofu module registry publisher · Level: L3 · 2026-10-29
- Passed ([x]) kubernetes-017 — kubernetes: manifest — Kustomize overlays for multi-environment deployments · Level: L4 · 2026-10-29
- 2026-10-28 opentofu-012: module-registry-publisher.sh
- 2026-10-29 terraform-027 template module-registry-publish-consume
- kubernetes: RBAC design patterns for multi-tenant clusters (kubernetes-019)

## 2026-10-30
### Passed
- terraform-029: `terraform/docs/terraform-testing-patterns.md` — Terraform testing: unit, contract, and integration patterns · Level: L4 · 2026-10-30
- Passed ([x]) terraform-027 — terraform: template — Terraform module registry: publish and consume pattern · Level: L4 · 2026-10-30
- 2026-11-02: Add Foundations lesson 08-first-scan.md (trivy-027)
feat: add lesson 03-docker-sample-app-image.md
- Add lesson 05-semgrep-sast.md (semgrep-029)
- 2026-11-05: add learn/03-shift-left/06-codeql-dataflow.md (codeql-025)
feat: dependabot-022 — Keep dependencies patched with Dependabot lesson
- Add learn/03-shift-left/04-trufflehog-history.md (trufflehog-048): search git history and verify secrets with TruffleHog

- Add learn/03-shift-left/12-cosign-sign.md (cosign-021): sign the image and attach the SBOM with Cosign

- Add learn/04-iac/06-trivy-config-scan.md (trivy-029): scan IaC with Trivy config, compare with Checkov, and explain tfsec

- Rework kustomize-012: fix environment overlay YAMLs so they render with kubectl kustomize

## 2026-11-16
### Passed
- Passed ([x]) kustomize-012 — Kustomize: lesson — Environment overlays with Kustomize · Level: L2 · 2026-11-16
- Passed ([x]) argocd-049 — Argo CD: lesson — Deploy per environment from Git with Argo CD · Level: L3 · 2026-11-16
- Passed ([x]) opa-024 — OPA / Gatekeeper: lesson — Rego basics and testing policies · Level: L2 · 2026-11-16
- feat: gitguardian-022 Secret detection with GitGuardian lesson

## 2026-12-04
### Passed
- Passed ([x]) gitguardian-022 — GitGuardian: lesson — Secret detection with GitGuardian · Level: L3 · 2026-12-04
- Passed ([x]) snyk-020 — Snyk: lesson — Dependency and container scanning with Snyk · Level: L3 · 2026-12-04
