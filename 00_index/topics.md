# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## TruffleHog · 51 files
- **primer:** [0000 Primer Trufflehog](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (4): [Explore Cli](../trufflehog/notes/2026-07-27-explore-cli.md), [Install Trufflehog](../trufflehog/notes/2026-05-27-install-trufflehog.md), [Following Trufflehog Quickstart](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md) — and 1 more under `trufflehog/notes/`.
- **Docs** (4): [Trufflehog Secrets Database Migration Guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [Trufflehog Output Formats Json Sarif Csv](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [Trufflehog Integration Reference Secret Detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md) — and 1 more under `trufflehog/docs/`.
- **Scripts** (3): [Pre Commit Scan Pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [Multi Repo Scan Pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [Analyze Trufflehog Results](../trufflehog/scripts/analyze-trufflehog-results.py)
- **Configs** (2): [Trufflehog Custom Regex Config](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [Custom Detector Rules](../trufflehog/configs/custom-detector-rules.yaml)
- **Snippets** (3): [Scan Github Repo For Secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [Fake Secrets Test](../trufflehog/snippets/fake-secrets-test.sh), [First Secret Scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **Templates** (28): browse `trufflehog/templates/` (many starter templates; see folder).
- **Manifests** (2): [Trufflehog Pr Secret Scan Reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [Trufflehog Cicd Pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **Dockerfiles** (2): [Pre Commit Scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [Pipeline Scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **Notebooks** (3): [Trufflehog Scan Modes Comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [Detector Comparison Patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [Analyzing Trufflehog False Positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)

## Checkov · 47 files
- **primer:** [0000 Primer Checkov](../checkov/notes/0000-primer-checkov.md)
- **Notes** (4): [Checkov Quickstart Trip Ups](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [Cli Vs Sdk Comparison](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [Scan Terraform Plan](../checkov/notes/2026-05-25-scan-terraform-plan.md) — and 1 more under `checkov/notes/`.
- **Docs** (6): [Pre Commit Hook With Version Pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [Multi Cloud Policy Management](../checkov/docs/multi-cloud-policy-management.md), [Checkov V3 Upgrade Checklist](../checkov/docs/checkov-v3-upgrade-checklist.md) — and 3 more under `checkov/docs/`.
- **Scripts** (4): [Validate Policies](../checkov/scripts/validate-policies.sh), [Scan Terraform Plan](../checkov/scripts/scan-terraform-plan.sh), [Deep Terraform Plan Scan](../checkov/scripts/deep-terraform-plan-scan.sh) — and 1 more under `checkov/scripts/`.
- **Configs** (4): [Platform Config](../checkov/configs/platform-config.yaml), [Checkov Skip Severity Config](../checkov/configs/checkov-skip-severity-config.yaml), [Checkov Ci Config](../checkov/configs/checkov-ci-config.yaml) — and 1 more under `checkov/configs/`.
- **Snippets** (4): [Terraform Scan Custom Policies](../checkov/snippets/terraform-scan-custom-policies.py), [Scan Terraform Dir](../checkov/snippets/scan-terraform-dir.py), [Scan Kubernetes](../checkov/snippets/scan-kubernetes.sh) — and 1 more under `checkov/snippets/`.
- **Templates** (16): browse `checkov/templates/` (reusable workflows and scaffold templates).
- **Manifests** (3): [Layered Checkov Ci Pr Gate Deep Scan Merge Block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [Checkov Sarif Pr Blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [Checkov Gitlab Ci Multi Cloud Drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **Notebooks** (4): [Compare Static Vs Plan Scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [Compare Custom Policy Expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [Compare Cross Module Scanning Limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb) — and 1 more under `checkov/notebooks/`.
- **Policies** (2): [No Public S3 Buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [No Public Bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## Syft · 44 files
- **primer:** [0000 Primer Syft](../syft/notes/0000-primer-syft.md)
- **Notes** (5): [First Image Sbom](../syft/notes/2026-10-27-first-image-sbom.md), [Sbom Format Comparison](../syft/notes/2026-05-30-sbom-format-comparison.md), [Syft Quickstart Trip Ups](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — and 2 more under `syft/notes/`.
- **Docs** (8): [Syft Integration Reference](../syft/docs/syft-integration-reference.md), [Syft Format Migration Guide](../syft/docs/syft-format-migration-guide.md), [Sbom Output Formats Reference](../syft/docs/sbom-output-formats-reference.md) — and 5 more under `syft/docs/`.
- **Scripts** (5): [Syft Sbom Generation](../syft/scripts/syft-sbom-generation.py), [Sbom Vuln Pipeline](../syft/scripts/sbom-vuln-pipeline.sh), [Multi Image Sbom Pipeline](../syft/scripts/multi-image-sbom-pipeline.sh) — and 2 more under `syft/scripts/`.
- **Configs** (1): [.Syft](../syft/configs/.syft.yaml)
- **Snippets** (3): [Tried Sbom Formats](../syft/snippets/tried-sbom-formats.sh), [Syft Cli Output Formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [First Sbom](../syft/snippets/2026-10-14-first-sbom.sh)
- **Templates** (13): browse `syft/templates/` (scaffolds and pipelines).
- **Manifests** (4): [Syft Remote State Backend Deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [Syft Gha Sbom Oci Push Attestation](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [Syft Gha Multi Arch Sbom Registry Auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml) — and 1 more under `syft/manifests/`.
- **Dockerfiles** (1): [Multi Stage Sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **Notebooks** (4): [Syft Format Comparison Patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [Source Vs Library Multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [Sbom Layer Package Analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — and 1 more under `syft/notebooks/`.

## Trivy · 40 files
- **primer:** [0000 Primer Trivy](../trivy/notes/0000-primer-trivy.md)
- **Notes** (8): [Scanning Performance Optimization](../trivy/notes/scanning-performance-optimization.md), [Trivy First Image Scan](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [Quickstart Trip Ups](../trivy/notes/2026-10-14-quickstart-trip-ups.md) — and 5 more under `trivy/notes/`.
- **Docs** (6): [Trivy Integration Reference Container Scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [Trivy Database Migration Guide](../trivy/docs/trivy-database-migration-guide.md), [Sbom Scanning Reference Guide](../trivy/docs/sbom-scanning-reference-guide.md) — and 3 more under `trivy/docs/`.
- **Scripts** (6): [Multi Target Scanner](../trivy/scripts/multi-target-scanner.sh), [Image Vuln Pipeline](../trivy/scripts/image-vuln-pipeline.sh), [Ignore Rules Pipeline](../trivy/scripts/ignore-rules-pipeline.sh) — and 3 more under `trivy/scripts/`.
- **Configs** (4): [Trivy Scan Config](../trivy/configs/trivy-scan-config.yaml), [Trivy Ci Gate](../trivy/configs/trivy-ci-gate.yml), [Minimal Trivy Config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml) — and 1 more under `trivy/configs/`.
- **Snippets** (1): [Scan Docker Image](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): browse `trivy/templates/` (monorepo scanner and related scaffolds).
- **Manifests** (2): [Trivy Sarif Code Scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml), [Trivy Operator Deployment](../trivy/manifests/trivy-operator-deployment.yaml)
- **Dockerfiles** (1): [Custom Policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **Notebooks** (2): [Trivy Scan Mode Comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [Trivy Sarif Output Processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb)

## Learn (ordered lessons)
- Start with [learning-path.md](learning-path.md). Lessons live under `../learn/` (stages 00–08).

## Cross-cutting folders
- `../docs/`, `../scripts/`, `../snippets/`, `../templates/`, `../environments/`, `../lab/`, `../assets/`: browse on disk; per-tool folders above are the primary map.
