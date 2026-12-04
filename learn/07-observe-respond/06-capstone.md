---
last_verified: 2026-12-03
tool_version: "n/a"
sources:
  - /work/DevSecOps-Kit/defectdojo/scripts/product-scan-import.py
---

# Capstone: a secure delivery pipeline

This lesson pulls together everything in the course into one pipeline for the sample app: secrets, SAST, SCA, SBOM, signing, IaC scans, GitOps deploy behind admission policy, Vault secrets, a Falco alert on a dashboard, and a DefectDojo summary — plus a short threat model.

## What you'll learn

- Run secrets, SAST, SCA, SBOM, signing and IaC scans in one pipeline
- Deploy through GitOps behind admission policy, with secrets from Vault
- Show a Falco alert on the dashboard and a DefectDojo summary
- Write a short threat model for the app

## Before you start

- [Respond to a vulnerable-dependency incident](05-incident-case-study.md) — your `sample-app` product and `ci-scan` engagement exist in DefectDojo, `product-scan-import.py` imports scanner reports, and you can close findings.
- [Admit only signed images](../06-policy-secrets-runtime/05-signed-images-only.md) — admission policy is in place.
- [Deliver the app's secrets from Vault](../06-policy-secrets-runtime/04-vault-k8s-injection.md) — Vault injection configured.
- [Harden a host with an idempotent Ansible playbook](../04-iac/08-ansible-idempotent-playbook.md) — Ansible hardening playbook exists.
- [Follow tainted data with CodeQL](../03-shift-left/06-codeql-dataflow.md) — CodeQL dataflow queries available.
- [Scan the SBOM with Grype and compare with Trivy](../03-shift-left/11-grype-sbom-scan.md) — SBOM + Grype scan working.
- GitHub Actions runner available; confirm with `gh --version`.
- DefectDojo reachable at `http://localhost:8080`.

## Walkthrough

1. Define the pipeline stages in order: secrets scan → SAST (CodeQL) → SCA (Trivy/Grype) → SBOM generation → image signing (cosign) → IaC scan (Checkov) → build → deploy via GitOps.

```yaml
name: secure-delivery
on: [push, pull_request]
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Secret scan
        run: gitleaks detect --source . --no-git
      - name: SAST
        run: codeql analyze
      - name: SCA + SBOM
        run: trivy image --format spdx-json -o sbom.json $IMAGE
      - name: Sign image
        run: cosign sign --yes $IMAGE
      - name: IaC scan
        run: checkov -d .
  deploy:
    needs: scan
    runs-on: ubuntu-latest
    steps:
      - name: GitOps deploy
        run: argocd app sync sample-app
```

You should see: each stage green before the next runs; a failed scan blocks deploy.

2. Wire secrets from Vault into the runtime. Confirm the pod's secret is mounted from Vault, not from a Kubernetes Secret:

```bash
kubectl exec deploy/sample-app -- env | grep -i DB_PASSWORD
```

You should see: the value populated, sourced from Vault injection.

3. Trigger a policy violation. Deploy an unsigned image and confirm admission rejects it:

```bash
kubectl apply -f unsigned-deployment.yaml
```

You should see: an admission denial referencing the signature requirement.

4. Confirm Falco alerts surface. Trigger a suspicious action (e.g. shell in a container) and check the dashboard:

```bash
kubectl exec -it deploy/sample-app -- sh -c 'cat /etc/passwd'
```

You should see: a Falco alert appear on the Grafana dashboard within the scrape interval.

5. Import all scan results into DefectDojo and confirm the summary:

```bash
python3 defectdojo/scripts/product-scan-import.py --product sample-app --engagement ci-scan --report sbom.json
```

You should see: findings listed under `sample-app` with severities; re-run after fixes shows closed/ mitigated counts.

6. Write a short threat model for the app (STRIDE-style, one paragraph per category):

```markdown
# Threat model — sample-app
- Spoofing: ...
- Tampering: ...
- Repudiation: ...
- Information disclosure: ...
- Denial of service: ...
- Elevation of privilege: ...
```

## Exercise

Assemble the full pipeline end-to-end for the sample app: every scan stage runs, deploy is gated, Vault secrets are injected, admission blocks unsigned images, a Falco alert reaches the dashboard, DefectDojo shows the summary, and a threat model document exists. Verify each objective with the commands in Check your work.

## Check your work

- `gh run list --limit 5` shows the latest run with all stages green.
- `kubectl get pods -l app=sample-app` shows Ready pods running signed images.
- The Grafana dashboard shows at least one Falco alert after the trigger step.
- DefectDojo product `sample-app` shows imported findings and current status.
- `ls docs/threat-model-sample-app.md` (or your chosen path) confirms the threat model exists.

## Common mistakes

- Signing after deploy instead of before — admission will reject the image.
- Importing scans into the wrong engagement — findings won't correlate with the pipeline run.
- Treating the threat model as a one-time doc — update it when the app changes.

## Next

[Secret detection with GitGuardian](../08-optional/01-gitguardian-optional.md)