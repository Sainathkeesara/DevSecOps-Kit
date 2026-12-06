# Topics

> A map of what's here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## ansible  ·  34 files
- **configs** (3): [2026-09-15-inventory-groups-host-vars.yaml](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml), [small-ansible-project.yaml](../ansible/configs/small-ansible-project.yaml), [terraform-nginx-integration.yaml](../ansible/configs/terraform-nginx-integration.yaml)
- **docs** (1): [wired-ansible-infrastructure-workflow.md](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **notes** (3): [2026-08-17-verify-ansible-cve-2026-33228-paths.md](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md), [2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [roles-vs-tasks.md](../ansible/notes/roles-vs-tasks.md)
- **scripts** (5): [reusable-inventory-generator-from-terraform-outputs-for-ansible.py](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [bootstrap.sh](../ansible/scripts/bootstrap.sh), [bootstrap-target-node.sh](../ansible/scripts/bootstrap-target-node.sh)  …and 2 more under `ansible/scripts/`
- **snippets** (1): [2026-08-25-minimal-ansible-playbook-package-service.yaml](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [main.tf](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/modules/vpc/main.tf), [main.tf](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/terraform/main.tf), [kustomization.yaml](../ansible/templates/project-scaffold-ansible-terraform-kubernetes/kubernetes/overlays/dev/kustomization.yaml)  …and 18 more under `ansible/templates/`

## argocd  ·  28 files
- **primer:** [0000-primer-argocd.md](../argocd/notes/0000-primer-argocd.md)
- **configs** (2): [2026-08-17-private-repo-credentials-rbac.yaml](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml), [2026-09-20-values-dev.yaml](../argocd/configs/2026-09-20-values-dev.yaml)
- **docs** (3): [gitops-workflow-wiring.md](../argocd/docs/gitops-workflow-wiring.md), [helm-kustomize-composition.md](../argocd/docs/helm-kustomize-composition.md), [multi-environment-gitops-delivery.md](../argocd/docs/multi-environment-gitops-delivery.md)
- **manifests** (5): [helm-guestbook-application.yaml](../argocd/manifests/helm-guestbook-application.yaml), [application-set-with-matrix-generator.yaml](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026-10-28-install.yaml](../argocd/manifests/2026-10-28-install.yaml)  …and 2 more under `argocd/manifests/`
- **notes** (6): [2026-08-12-quickstart-tripups.md](../argocd/notes/2026-08-12-quickstart-tripups.md), [2026-08-01-verify-readme-layout.md](../argocd/notes/2026-08-01-verify-readme-layout.md), [2026-07-31-verify-readme-layout.md](../argocd/notes/2026-07-31-verify-readme-layout.md)  …and 3 more under `argocd/notes/`
- **scripts** (1): [argocd-api-automation.sh](../argocd/scripts/argocd-api-automation.sh)
- **templates** (11): [staging.yaml](../argocd/templates/app-of-apps-multienv/values/environments/staging.yaml), [production.yaml](../argocd/templates/app-of-apps-multienv/values/environments/production.yaml), [development.yaml](../argocd/templates/app-of-apps-multienv/values/environments/development.yaml)  …and 8 more under `argocd/templates/`

## assets  ·  14 files
- **README.md** (1): [README.md](../assets/README.md)
- **architecture-overview.png** (1): [architecture-overview.png](../assets/architecture-overview.png)
- **cicd-workflow.png** (1): [cicd-workflow.png](../assets/cicd-workflow.png)
- **configs** (2): [2026-09-29-asset-index.yaml](../assets/configs/2026-09-29-asset-index.yaml), [asset-tracking-config.yaml](../assets/configs/asset-tracking-config.yaml)
- **devsecops-pipeline.png** (1): [devsecops-pipeline.png](../assets/devsecops-pipeline.png)
- **docs** (1): [how-i-wired-assets-into-ci-cd-pipeline.md](../assets/docs/how-i-wired-assets-into-ci-cd-pipeline.md)
- **notes** (5): [2026-10-11-embedding-architecture-diagrams.md](../assets/notes/2026-10-11-embedding-architecture-diagrams.md), [2026-10-10-checking-where-the-diagrams-are-used.md](../assets/notes/2026-10-10-checking-where-the-diagrams-are-used.md), [2026-09-30-explore-assets-directory.md](../assets/notes/2026-09-30-explore-assets-directory.md)  …and 2 more under `assets/notes/`
- **scripts** (2): [2026-10-01-audit-asset-references.sh](../assets/scripts/2026-10-01-audit-asset-references.sh), [asset-inventory-collector.py](../assets/scripts/asset-inventory-collector.py)

## checkov  ·  47 files
- **primer:** [0000-primer-checkov.md](../checkov/notes/0000-primer-checkov.md)
- **configs** (4): [main.tf](../checkov/configs/public-bucket/main.tf), [platform-config.yaml](../checkov/configs/platform-config.yaml), [checkov-skip-severity-config.yaml](../checkov/configs/checkov-skip-severity-config.yaml)  …and 1 more under `checkov/configs/`
- **docs** (6): [pre-commit-hook-with-version-pinning.md](../checkov/docs/pre-commit-hook-with-version-pinning.md), [multi-cloud-policy-management.md](../checkov/docs/multi-cloud-policy-management.md), [checkov-v3-upgrade-checklist.md](../checkov/docs/checkov-v3-upgrade-checklist.md)  …and 3 more under `checkov/docs/`
- **manifests** (3): [checkov-gitlab-ci-multi-cloud-drift.yaml](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml), [checkov-sarif-pr-blocking.yaml](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml)
- **notebooks** (4): [compare-static-vs-plan-scanning.ipynb](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [compare-custom-policy-expressiveness.ipynb](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [compare-cross-module-scanning-limitations.ipynb](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb)  …and 1 more under `checkov/notebooks/`
- **notes** (4): [2026-05-27-checkov-quickstart-trip-ups.md](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26-cli-vs-sdk-comparison.md](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [2026-05-25-scan-terraform-plan.md](../checkov/notes/2026-05-25-scan-terraform-plan.md)  …and 1 more under `checkov/notes/`
- **policies** (2): [no_public_bucket.yaml](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml), [no_public_s3_buckets.yaml](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml)
- **scripts** (4): [validate-policies.sh](../checkov/scripts/validate-policies.sh), [scan-terraform-plan.sh](../checkov/scripts/scan-terraform-plan.sh), [deep-terraform-plan-scan.sh](../checkov/scripts/deep-terraform-plan-scan.sh)  …and 1 more under `checkov/scripts/`
- **snippets** (4): [terraform-scan-custom-policies.py](../checkov/snippets/terraform-scan-custom-policies.py), [scan-terraform-dir.py](../checkov/snippets/scan-terraform-dir.py), [scan-kubernetes.sh](../checkov/snippets/scan-kubernetes.sh)  …and 1 more under `checkov/snippets/`
- **templates** (16): [example-caller-workflow.yml](../checkov/templates/reusable-workflow-custom-policies/example-caller-workflow.yml), [restrict_ec2_public_ip.yaml](../checkov/templates/reusable-workflow-custom-policies/custom-policies/restrict_ec2_public_ip.yaml), [no_public_s3_buckets.yaml](../checkov/templates/reusable-workflow-custom-policies/custom-policies/no_public_s3_buckets.yaml)  …and 13 more under `checkov/templates/`

## codeql  ·  32 files
- **primer:** [0000-primer-codeql.md](../codeql/notes/0000-primer-codeql.md)
- **configs** (2): [codeql-analysis-workflow.yaml](../codeql/configs/codeql-analysis-workflow.yaml), [first-codeql-analysis.yml](../codeql/configs/first-codeql-analysis.yml)
- **dockerfiles** (1): [custom-codeql-analysis-image.Dockerfile](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **docs** (4): [wired-custom-queries-into-ci.md](../codeql/docs/wired-custom-queries-into-ci.md), [query-writing-patterns-dataflow-javascript-typescript.md](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [codeql-integration-reference.md](../codeql/docs/codeql-integration-reference.md)  …and 1 more under `codeql/docs/`
- **manifests** (3): [codeql-cicd-pipeline.yaml](../codeql/manifests/codeql-cicd-pipeline.yaml), [codeql-multi-language-scan.yaml](../codeql/manifests/codeql-multi-language-scan.yaml), [multi-language-codeql-analysis.yaml](../codeql/manifests/multi-language-codeql-analysis.yaml)
- **notebooks** (2): [codeql-query-comparison-patterns.ipynb](../codeql/notebooks/codeql-query-comparison-patterns.ipynb), [compare-cli-vs-actions-scan-modes.ipynb](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb)
- **notes** (5): [2026-10-27-install-codeql-first-query.md](../codeql/notes/2026-10-27-install-codeql-first-query.md), [2026-08-26-install-codeql-first-query.md](../codeql/notes/2026-08-26-install-codeql-first-query.md), [2026-06-14-codeql-datalog-gotchas.md](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md)  …and 2 more under `codeql/notes/`
- **scripts** (2): [codeql-security-issue-detector.py](../codeql/scripts/codeql-security-issue-detector.py), [first-codeql-analysis.sh](../codeql/scripts/first-codeql-analysis.sh)
- **snippets** (6): [my-first-codeql-commands.sh](../codeql/snippets/my-first-codeql-commands.sh), [hardcoded-secret-from-scratch.ql](../codeql/snippets/hardcoded-secret-from-scratch.ql), [hardcoded-creds-local-flow.ql](../codeql/snippets/hardcoded-creds-local-flow.ql)  …and 3 more under `codeql/snippets/`
- **templates** (7): [custom-suite.qls](../codeql/templates/custom-query-pack-ci-harness/suites/custom-suite.qls), [test-pack.sh](../codeql/templates/custom-query-pack-ci-harness/scripts/test-pack.sh), [hardcoded-credential-check.ql](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql)  …and 4 more under `codeql/templates/`

## cosign  ·  20 files
- **primer:** [0000-primer-cosign.md](../cosign/notes/0000-primer-cosign.md)
- **configs** (2): [cosign-signature-configuration.yaml](../cosign/configs/cosign-signature-configuration.yaml), [keyless-signing-github-actions.yaml](../cosign/configs/keyless-signing-github-actions.yaml)
- **dockerfiles** (2): [custom-cosign-image.Dockerfile](../cosign/dockerfiles/custom-cosign-image.Dockerfile), [entrypoint.sh](../cosign/dockerfiles/entrypoint.sh)
- **docs** (4): [keyless-signing-patterns.md](../cosign/docs/keyless-signing-patterns.md), [key-rotation-and-migration-patterns.md](../cosign/docs/key-rotation-and-migration-patterns.md), [cosign-verification-patterns.md](../cosign/docs/cosign-verification-patterns.md)  …and 1 more under `cosign/docs/`
- **manifests** (2): [2026-07-10-keyless-oidc-ci.yaml](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml), [signed-container-build-oidc.yaml](../cosign/manifests/signed-container-build-oidc.yaml)
- **notebooks** (1): [key-based-vs-keyless-signing.ipynb](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)
- **notes** (5): [2026-10-14-install-cosign-first-signing-command.md](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [2026-06-22-cosign-getting-started-trip-ups.md](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [2026-06-14-install-cosign-generate-first-keypair.md](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md)  …and 2 more under `cosign/notes/`
- **scripts** (3): [cosign-key-management-workflow.sh](../cosign/scripts/cosign-key-management-workflow.sh), [minimal-sign-verify.sh](../cosign/scripts/minimal-sign-verify.sh), [verify-signed-image.sh](../cosign/scripts/verify-signed-image.sh)
- **snippets** (1): [first-cosign-sign-verify-image.sh](../cosign/snippets/first-cosign-sign-verify-image.sh)

## defectdojo  ·  19 files
- **primer:** [0000-primer-defectdojo.md](../defectdojo/notes/0000-primer-defectdojo.md)
- **configs** (2): [2026-09-21-vulnerability-scanner-setup.yaml](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml), [api-vs-ui-ingestion.yaml](../defectdojo/configs/api-vs-ui-ingestion.yaml)
- **docs** (2): [defectdojo-scan-tool-ingestion-end-to-end.md](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md), [how-i-wired-defectdojo-into-my-triage-workflow.md](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md)
- **notes** (4): [2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [2026-09-21-quickstart-tripups.md](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [2026-08-04-explore-defectdojo-ui.md](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md)  …and 1 more under `defectdojo/notes/`
- **scripts** (3): [2026-09-20-defectdojo-tutorial-check.sh](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh), [product-engagement-setup.py](../defectdojo/scripts/product-engagement-setup.py), [product-scan-import.py](../defectdojo/scripts/product-scan-import.py)
- **snippets** (2): [2026-10-19-minimal-product-setup-api.py](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py), [install-defectdojo-first-scan-report.sh](../defectdojo/snippets/install-defectdojo-first-scan-report.sh)
- **templates** (6): [setup-product-engagement.py](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/setup-product-engagement.py), [import-scan.py](../defectdojo/templates/defectdojo-scan-ingestion-starter/scripts/import-scan.py), [docker-compose.yaml](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml)  …and 3 more under `defectdojo/templates/`

## dependabot  ·  19 files
- **primer:** [0000-primer-dependabot.md](../dependabot/notes/0000-primer-dependabot.md)
- **configs** (5): [tried-npm-dependabot.yaml](../dependabot/configs/tried-npm-dependabot.yaml), [monorepo-ecosystem-schedules-reviewers.yaml](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [dependabot-configuration-template.yaml](../dependabot/configs/dependabot-configuration-template.yaml)  …and 2 more under `dependabot/configs/`
- **docs** (4): [wired-dependabot-version-control-workflow.md](../dependabot/docs/wired-dependabot-version-control-workflow.md), [dependabot-version-control-workflow-integration.md](../dependabot/docs/dependabot-version-control-workflow-integration.md), [dependabot-security-update-auto-merge.md](../dependabot/docs/dependabot-security-update-auto-merge.md)  …and 1 more under `dependabot/docs/`
- **notebooks** (1): [auto-merge-vs-manual-review.ipynb](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)
- **notes** (7): [dependabot-alerts-security-updates.md](../dependabot/notes/dependabot-alerts-security-updates.md), [2026-08-08-dependabot-custom-registry-tutorial.md](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [2026-07-21-enabling-dependabot-alerts-security-updates.md](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md)  …and 4 more under `dependabot/notes/`
- **scripts** (2): [2026-08-04-dependabot-alert-triage.py](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py), [dependabot-alert-aggregation.py](../dependabot/scripts/dependabot-alert-aggregation.py)

## docker  ·  19 files
- **primer:** [0000-primer-docker.md](../docker/notes/0000-primer-docker.md)
- **configs** (1): [docker-compose-dev-environment.yaml](../docker/configs/docker-compose-dev-environment.yaml)
- **dockerfiles** (3): [2026-07-10-first-custom-image.Dockerfile](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile), [2026-07-12-first-custom-docker-image.Dockerfile](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [small-app.Dockerfile](../docker/dockerfiles/small-app.Dockerfile)
- **docs** (2): [cicd-end-to-end.md](../docker/docs/cicd-end-to-end.md), [dockerfile-optimization-patterns.md](../docker/docs/dockerfile-optimization-patterns.md)
- **manifests** (1): [docker-compose-production.yaml](../docker/manifests/docker-compose-production.yaml)
- **notes** (2): [0000-primer-docker.md](../docker/notes/0000-primer-docker.md), [2026-07-12-explore-docker-cli.md](../docker/notes/2026-07-12-explore-docker-cli.md)
- **scripts** (3): [2026-07-18-custom-network-volume-mounts.sh](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh), [build-multi-service-compose-app.sh](../docker/scripts/build-multi-service-compose-app.sh), [reusable-build.sh](../docker/scripts/reusable-build.sh)
- **templates** (7): [index.html](../docker/templates/multi-service-setup/web/index.html), [Dockerfile](../docker/templates/multi-service-setup/web/Dockerfile), [compose.yaml](../docker/templates/multi-service-setup/compose.yaml)  …and 4 more under `docker/templates/`

## docs  ·  221 files
- **primer:** [0000-primer-configuration-management.md](../docs/concepts/configuration-management/0000-primer-configuration-management.md)
- **concepts** (63): [2026-08-25-applying-version-control-in-devsecops.py](../docs/concepts/version-control-with-git/snippets/2026-08-25-applying-version-control-in-devsecops.py), [git-hooks-devsecops-security-checks.sh](../docs/concepts/version-control-with-git/scripts/git-hooks-devsecops-security-checks.sh), [2026-07-24-practice-exercises.sh](../docs/concepts/version-control-with-git/scripts/2026-07-24-practice-exercises.sh)  …and 60 more under `docs/concepts/`
- **how-to** (127): [vault_toolkit.md](../docs/how-to/vault_toolkit.md), [vault-troubleshooting-seal-unseal.md](../docs/how-to/vault-troubleshooting-seal-unseal.md), [vault-secure-deployment.md](../docs/how-to/vault-secure-deployment.md)  …and 124 more under `docs/how-to/`
- **notes** (4): [2026-08-23-spurious-script-reference-cleanup.md](../docs/notes/2026-08-23-spurious-script-reference-cleanup.md), [2026-08-19-workflow-stubs-review.md](../docs/notes/2026-08-19-workflow-stubs-review.md), [2026-08-17-spurious-placeholder-cleanup.md](../docs/notes/2026-08-17-spurious-placeholder-cleanup.md)  …and 1 more under `docs/notes/`
- **reference** (9): [jenkins-secret-masking-envinject.md](../docs/reference/jenkins-secret-masking-envinject.md), [jenkins-rest-api.md](../docs/reference/jenkins-rest-api.md), [jenkins-pipeline-retry-strategy.md](../docs/reference/jenkins-pipeline-retry-strategy.md)  …and 6 more under `docs/reference/`
- **runbooks** (2): [cve-2026-33228-ansible-flatted.md](../docs/runbooks/cve-2026-33228-ansible-flatted.md), [linux-system-administration.md](../docs/runbooks/linux-system-administration.md)
- **security** (6): [CVE-2026-33634.md](../docs/security/trivy/CVE-2026-33634.md), [CVE-2026-33001.md](../docs/security/jenkins/CVE-2026-33001.md), [git-security-access-control-authentication.md](../docs/security/git-security-access-control-authentication.md)  …and 3 more under `docs/security/`
- **setup-guides** (4): [kafka-cluster-setup.md](../docs/setup-guides/kafka-cluster-setup.md), [git-github-actions-runner.md](../docs/setup-guides/git-github-actions-runner.md), [git-credential-helper-ci-cd.md](../docs/setup-guides/git-credential-helper-ci-cd.md)  …and 1 more under `docs/setup-guides/`
- **troubleshooting** (6): [vault-seal-unseal.md](../docs/troubleshooting/vault-seal-unseal.md), [kubernetes-mcp-server-cve-2026-39884.md](../docs/troubleshooting/kubernetes-mcp-server-cve-2026-39884.md), [kafka-consumer-lag.md](../docs/troubleshooting/kafka-consumer-lag.md)  …and 3 more under `docs/troubleshooting/`

## environments  ·  23 files
- **primer:** [0000-primer-environments.md](../environments/notes/0000-primer-environments.md)
- **configs** (2): [2026-09-19-first-variable-set.yaml](../environments/configs/2026-09-19-first-variable-set.yaml), [2026-09-30-minimal-environments-config.yaml](../environments/configs/2026-09-30-minimal-environments-config.yaml)
- **dev** (4): [variables.tf](../environments/dev/variables.tf), [terraform.tfvars](../environments/dev/terraform.tfvars), [outputs.tf](../environments/dev/outputs.tf)  …and 1 more under `environments/dev/`
- **docs** (1): [managing-environments.md](../environments/docs/managing-environments.md)
- **manifests** (1): [kubernetes-namespaces.yaml](../environments/manifests/kubernetes-namespaces.yaml)
- **notes** (5): [2026-10-14-architecture-overview-claim-fix.md](../environments/notes/2026-10-14-architecture-overview-claim-fix.md), [2026-09-30-environments-quickstart-trip-ups.md](../environments/notes/2026-09-30-environments-quickstart-trip-ups.md), [2026-09-29-explore-environments-directory.md](../environments/notes/2026-09-29-explore-environments-directory.md)  …and 2 more under `environments/notes/`
- **prod** (4): [variables.tf](../environments/prod/variables.tf), [terraform.tfvars](../environments/prod/terraform.tfvars), [outputs.tf](../environments/prod/outputs.tf)  …and 1 more under `environments/prod/`
- **scripts** (2): [2026-10-01-validate-deploy-config.sh](../environments/scripts/2026-10-01-validate-deploy-config.sh), [promote-environment.sh](../environments/scripts/promote-environment.sh)
- **staging** (4): [variables.tf](../environments/staging/variables.tf), [terraform.tfvars](../environments/staging/terraform.tfvars), [outputs.tf](../environments/staging/outputs.tf)  …and 1 more under `environments/staging/`

## falco  ·  25 files
- **primer:** [0000-primer-falco.md](../falco/notes/0000-primer-falco.md)
- **configs** (4): [first-custom-rule-detect-shell-in-container.yaml](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [container-drift-detection.yaml](../falco/configs/container-drift-detection.yaml), [2026-10-03-minimal-runtime-config.yaml](../falco/configs/2026-10-03-minimal-runtime-config.yaml)  …and 1 more under `falco/configs/`
- **docs** (4): [tuned-falco-rules-noise-reduction.md](../falco/docs/tuned-falco-rules-noise-reduction.md), [syscall-vs-tracepoint-rules.md](../falco/docs/syscall-vs-tracepoint-rules.md), [runtime-security-monitoring-integration.md](../falco/docs/runtime-security-monitoring-integration.md)  …and 1 more under `falco/docs/`
- **manifests** (1): [falco-k8s-admission-control.yaml](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [falco-event-output-formats.ipynb](../falco/notebooks/falco-event-output-formats.ipynb), [rule-engine-vs-ebpf-probes.ipynb](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb)
- **notes** (6): [2026-10-27-follow-official-falco-quickstart.md](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [2026-10-15-install-falco-first-event.md](../falco/notes/2026-10-15-install-falco-first-event.md), [2026-07-19-explore-falco-cli-rules-events-output.md](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md)  …and 3 more under `falco/notes/`
- **scripts** (3): [deploy-falco-ruleset.sh](../falco/scripts/deploy-falco-ruleset.sh), [tried-falco-k8s-alert-forwarding.sh](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [tried-falco-k8s-deploy-alert-forwarding.sh](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh)
- **snippets** (1): [tried-file-access-detector.go](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [test-rules.sh](../falco/templates/falco-custom-rules-library/tests/test-rules.sh), [custom-rules.yaml](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [override-example.yaml](../falco/templates/falco-custom-rules-library/examples/override-example.yaml)  …and 1 more under `falco/templates/`

## git  ·  10 files
- **primer:** [0000-primer-git.md](../git/notes/0000-primer-git.md)
- **configs** (1): [config-strategy-layered-vs-conditional.yaml](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **docs** (1): [how-i-wired-git-into-my-version-control-workflow.md](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **notes** (3): [0000-primer-git.md](../git/notes/0000-primer-git.md), [2026-07-04-git-branching-merge-confusions.md](../git/notes/2026-07-04-git-branching-merge-confusions.md), [2026-07-12-install-git-identity-first-commit.md](../git/notes/2026-07-12-install-git-identity-first-commit.md)
- **scripts** (4): [git-automation.sh](../git/scripts/git-automation.sh), [2026-08-24-first-repo-stage-log.sh](../git/scripts/2026-08-24-first-repo-stage-log.sh), [2026-07-12-bump-version.sh](../git/scripts/2026-07-12-bump-version.sh)  …and 1 more under `git/scripts/`
- **snippets** (1): [2026-07-04-git-rebase-vs-merge-conflict-patterns.sh](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitguardian  ·  28 files
- **primer:** [0000-primer-gitguardian.md](../gitguardian/notes/0000-primer-gitguardian.md)
- **configs** (3): [.ggshield.yaml](../gitguardian/configs/.ggshield.yaml), [monorepo-allowlists.yaml](../gitguardian/configs/monorepo-allowlists.yaml), [policy-configuration.yaml](../gitguardian/configs/policy-configuration.yaml)
- **docs** (4): [monorepo-ci-per-team-exclusions.md](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [gitguardian-secret-scanning-migration-patterns.md](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [gitguardian-incident-response-workflow.md](../gitguardian/docs/gitguardian-incident-response-workflow.md)  …and 1 more under `gitguardian/docs/`
- **notebooks** (1): [choosing-between-on-premise-and-cloud-modes.ipynb](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)
- **notes** (6): [2026-10-27-quickstart-trip-ups.md](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [2026-10-14-explore-interface.md](../gitguardian/notes/2026-10-14-explore-interface.md), [2026-06-14-first-secrets-scan-repo.md](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md)  …and 3 more under `gitguardian/notes/`
- **scripts** (4): [pre-commit-hook-ggshield.sh](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [gitguardian-api-integration.py](../gitguardian/scripts/gitguardian-api-integration.py), [gg-incident-response-pipeline.sh](../gitguardian/scripts/gg-incident-response-pipeline.sh)  …and 1 more under `gitguardian/scripts/`
- **snippets** (2): [custom-policy-engine-ggshield.sh](../gitguardian/snippets/custom-policy-engine-ggshield.sh), [my-first-ggshield-commands.sh](../gitguardian/snippets/my-first-ggshield-commands.sh)
- **templates** (8): [scan-multi-repo.sh](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/scan-multi-repo.sh), [aggregate-report.sh](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/scripts/aggregate-report.sh), [repos.txt](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/repos.txt)  …and 5 more under `gitguardian/templates/`

## github-actions  ·  22 files
- **primer:** [0000-primer-github-actions.md](../github-actions/notes/0000-primer-github-actions.md)
- **configs** (8): [sample-app-ci.yml](../github-actions/configs/sample-app-ci.yml), [reusable-deployment-workflow.yaml](../github-actions/configs/reusable-deployment-workflow.yaml), [2026-10-20-minimal-ci.yaml](../github-actions/configs/2026-10-20-minimal-ci.yaml)  …and 5 more under `github-actions/configs/`
- **docs** (1): [how-i-wired-github-actions-into-my-ci-workflow.md](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **manifests** (2): [2026-08-04-pr-validation.yml](../github-actions/manifests/2026-08-04-pr-validation.yml), [2026-08-04-what-is-github-actions.yaml](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml)
- **notes** (7): [2026-10-20-followed-quickstart.md](../github-actions/notes/2026-10-20-followed-quickstart.md), [2026-10-14-run-first-workflow.md](../github-actions/notes/2026-10-14-run-first-workflow.md), [2026-09-21-quickstart-tripped-me-up.md](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md)  …and 4 more under `github-actions/notes/`
- **scripts** (1): [triage-latest-failed-run.sh](../github-actions/scripts/triage-latest-failed-run.sh)
- **snippets** (3): [2026-08-26-composite-action-input-reuse.yaml](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml), [2026-08-26-first-workflow.yaml](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026-10-14-trigger-first-workflow-gh.sh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)

## gitleaks  ·  9 files
- **primer:** [0000-primer-gitleaks.md](../gitleaks/notes/0000-primer-gitleaks.md)
- **configs** (2): [2026-10-07-detection-rules.yaml](../gitleaks/configs/2026-10-07-detection-rules.yaml), [gitleaks-config.toml](../gitleaks/configs/gitleaks-config.toml)
- **docs** (1): [integrating-gitleaks-pre-commit-ci.md](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **notes** (3): [0000-primer-gitleaks.md](../gitleaks/notes/0000-primer-gitleaks.md), [2026-09-19-first-secret-scan.md](../gitleaks/notes/2026-09-19-first-secret-scan.md), [2026-10-07-quickstart-trip-ups.md](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md)
- **scripts** (3): [2026-09-26-run-first-gitleaks-scan.sh](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh), [2026-10-13-auditing-git-secrets.sh](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [build-custom-gitleaks-ruleset.sh](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh)

## grafana  ·  11 files
- **primer:** [0000-primer-grafana.md](../grafana/notes/0000-primer-grafana.md)
- **configs** (3): [2026-09-19-first-datasource.yaml](../grafana/configs/2026-09-19-first-datasource.yaml), [2026-10-14-dashboard-provisioning.yaml](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [security-slo-dashboard.json](../grafana/configs/security-slo-dashboard.json)
- **docs** (1): [grafana-alerting-routing-templates.md](../grafana/docs/grafana-alerting-routing-templates.md)
- **manifests** (1): [grafana-datasource-dashboard.yaml](../grafana/manifests/grafana-datasource-dashboard.yaml)
- **notes** (4): [2026-10-14-grafana-quickstart-trip-ups.md](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [2026-09-26-explore-grafana-dashboard-ui.md](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [2026-09-19-first-dashboard-browser.md](../grafana/notes/2026-09-19-first-dashboard-browser.md)  …and 1 more under `grafana/notes/`
- **scripts** (1): [build-dashboard-provisioning.py](../grafana/scripts/build-dashboard-provisioning.py)
- **snippets** (1): [2026-10-14-first-grafana-datasource-query.py](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)

## grype  ·  27 files
- **primer:** [0000-primer-grype.md](../grype/notes/0000-primer-grype.md)
- **configs** (2): [grype-ci-github-actions.yaml](../grype/configs/grype-ci-github-actions.yaml), [grype-filtering-configuration-template.yaml](../grype/configs/grype-filtering-configuration-template.yaml)
- **dockerfiles** (1): [multi-stage-grype-scan.Dockerfile](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **docs** (3): [grype-syft-integration-guide.md](../grype/docs/grype-syft-integration-guide.md), [grype-vulnerability-reporting-migration-patterns.md](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [vulnerability-management-pipeline-integration.md](../grype/docs/vulnerability-management-pipeline-integration.md)
- **manifests** (2): [grype-reusable-sarif-workflow.yaml](../grype/manifests/grype-reusable-sarif-workflow.yaml), [grype-sarif-reusable-workflow.yaml](../grype/manifests/grype-sarif-reusable-workflow.yaml)
- **notebooks** (2): [grype-db-vs-registry-sources.ipynb](../grype/notebooks/grype-db-vs-registry-sources.ipynb), [grype-sbom-output-explorer.ipynb](../grype/notebooks/grype-sbom-output-explorer.ipynb)
- **notes** (5): [2026-10-14-explore-vulnerability-database.md](../grype/notes/2026-10-14-explore-vulnerability-database.md), [2026-06-08-first-grype-scan.md](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04-grype-quickstart-trip-ups.md](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md)  …and 2 more under `grype/notes/`
- **scripts** (9): [vuln-diff-two-images.sh](../grype/scripts/vuln-diff-two-images.sh), [minimal-grype-scan.sh](../grype/scripts/minimal-grype-scan.sh), [grype-vuln-pipeline.sh](../grype/scripts/grype-vuln-pipeline.sh)  …and 6 more under `grype/scripts/`
- **snippets** (3): [2026-10-27-grype-filter-severity-formats.sh](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh), [minimal-grype-scan.go](../grype/snippets/minimal-grype-scan.go), [my-first-grype-commands.sh](../grype/snippets/my-first-grype-commands.sh)

## helm  ·  13 files
- **primer:** [0000-primer-helm.md](../helm/notes/0000-primer-helm.md)
- **charts** (4): [values.yaml](../helm/charts/sample-app/values.yaml), [values-prod.yaml](../helm/charts/sample-app/values-prod.yaml), [values-dev.yaml](../helm/charts/sample-app/values-dev.yaml)  …and 1 more under `helm/charts/`
- **configs** (1): [values-file-vs-set-flags.yaml](../helm/configs/values-file-vs-set-flags.yaml)
- **docs** (1): [how-i-wired-helm-into-my-release-workflow.md](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **manifests** (2): [2026-07-15-first-chart-values.yaml](../helm/manifests/2026-07-15-first-chart-values.yaml), [2026-09-21-minimal-service-chart.yaml](../helm/manifests/2026-09-21-minimal-service-chart.yaml)
- **notes** (4): [2026-10-20-followed-quickstart.md](../helm/notes/2026-10-20-followed-quickstart.md), [2026-09-21-quickstart-tripped-me-up.md](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [2026-07-19-explore-helm-charts-releases-values-repos.md](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)  …and 1 more under `helm/notes/`
- **scripts** (1): [build-and-deploy-chart.sh](../helm/scripts/build-and-deploy-chart.sh)

## kubernetes  ·  20 files
- **primer:** [0000-primer-kubernetes.md](../kubernetes/notes/0000-primer-kubernetes.md)
- **configs** (3): [2026-10-14-minimal-namespace.yaml](../kubernetes/configs/2026-10-14-minimal-namespace.yaml), [2026-10-20-minimal-deployment.yaml](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [namespace-strategy-environment-vs-team.yaml](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml)
- **docs** (2): [cluster-workflow-wiring.md](../kubernetes/docs/cluster-workflow-wiring.md), [rbac-design-patterns-for-multi-tenant-clusters.md](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md)
- **manifests** (4): [small-deployment-from-scratch.yaml](../kubernetes/manifests/small-deployment-from-scratch.yaml), [kustomize-overlays.yaml](../kubernetes/manifests/kustomize-overlays.yaml), [2026-09-10-first-pod.yaml](../kubernetes/manifests/2026-09-10-first-pod.yaml)  …and 1 more under `kubernetes/manifests/`
- **notes** (4): [2026-10-20-quickstart-followup.md](../kubernetes/notes/2026-10-20-quickstart-followup.md), [2026-10-14-cluster-resources.md](../kubernetes/notes/2026-10-14-cluster-resources.md), [2026-07-15-explore-kubernetes.md](../kubernetes/notes/2026-07-15-explore-kubernetes.md)  …and 1 more under `kubernetes/notes/`
- **scripts** (2): [2026-10-20-quickstart-repro.sh](../kubernetes/scripts/2026-10-20-quickstart-repro.sh), [cluster-health-check-and-conformance-validation.sh](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh)
- **templates** (5): [ingress-class.yaml](../kubernetes/templates/cluster-bootstrap/ingress/ingress-class.yaml), [storage-class.yaml](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml), [calico-installation.yaml](../kubernetes/templates/cluster-bootstrap/cni/calico-installation.yaml)  …and 2 more under `kubernetes/templates/`

## kustomize  ·  17 files
- **primer:** [0000-primer-kustomize.md](../kustomize/notes/0000-primer-kustomize.md)
- **configs** (10): [small-overlay.yaml](../kustomize/configs/small-overlay.yaml), [patch-deployment.yaml](../kustomize/configs/environment-overlays/overlays/prod/patch-deployment.yaml), [kustomization.yaml](../kustomize/configs/environment-overlays/overlays/prod/kustomization.yaml)  …and 7 more under `kustomize/configs/`
- **docs** (1): [how-i-wired-kustomize-into-my-manifest-workflow.md](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **manifests** (1): [2026-09-21-kustomize-tutorial.yaml](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)
- **notes** (3): [0000-primer-kustomize.md](../kustomize/notes/0000-primer-kustomize.md), [2026-07-08-install-kustomize-first-overlay.md](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [2026-09-21-kustomize-quickstart-tripped-me-up.md](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md)
- **scripts** (2): [2026-10-20-kustomize-tutorial.sh](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh), [bases-vs-remote-resources.sh](../kustomize/scripts/bases-vs-remote-resources.sh)

## lab  ·  17 files
- **primer:** [0000-primer-lab.md](../lab/notes/0000-primer-lab.md)
- **configs** (2): [2026-09-19-first-lab-env.yaml](../lab/configs/2026-09-19-first-lab-env.yaml), [2026-10-25-multi-node-demo.yaml](../lab/configs/2026-10-25-multi-node-demo.yaml)
- **mini-projects** (10): [workspace.tf](../lab/mini-projects/terraform-project/workspace.tf), [variables.tf](../lab/mini-projects/terraform-project/variables.tf), [outputs.tf](../lab/mini-projects/terraform-project/outputs.tf)  …and 7 more under `lab/mini-projects/`
- **notes** (3): [0000-primer-lab.md](../lab/notes/0000-primer-lab.md), [2026-09-20-setting-up-the-lab-directory.md](../lab/notes/2026-09-20-setting-up-the-lab-directory.md), [2026-10-25-lab-quickstart-trips.md](../lab/notes/2026-10-25-lab-quickstart-trips.md)
- **snippets** (2): [2026-10-14-first-lab-command.sh](../lab/snippets/2026-10-14-first-lab-command.sh), [2026-10-25-minimal-lab-env.py](../lab/snippets/2026-10-25-minimal-lab-env.py)

## learn  ·  44 files
- **01-foundations** (6): [08-first-scan.md](../learn/01-foundations/08-first-scan.md), [07-lab-setup.md](../learn/01-foundations/07-lab-setup.md), [06-yaml-json-jq-regex.md](../learn/01-foundations/06-yaml-json-jq-regex.md)  …and 3 more under `learn/01-foundations/`
- **02-build-and-ship** (2): [03-docker-sample-app-image.md](../learn/02-build-and-ship/03-docker-sample-app-image.md), [06-gha-sample-app-ci.md](../learn/02-build-and-ship/06-gha-sample-app-ci.md)
- **03-shift-left** (11): [14-defectdojo-findings.md](../learn/03-shift-left/14-defectdojo-findings.md), [13-zap-baseline.md](../learn/03-shift-left/13-zap-baseline.md), [12-cosign-sign.md](../learn/03-shift-left/12-cosign-sign.md)  …and 8 more under `learn/03-shift-left/`
- **04-iac** (5): [08-ansible-idempotent-playbook.md](../learn/04-iac/08-ansible-idempotent-playbook.md), [06-trivy-config-scan.md](../learn/04-iac/06-trivy-config-scan.md), [05-checkov-iac-scan.md](../learn/04-iac/05-checkov-iac-scan.md)  …and 2 more under `learn/04-iac/`
- **05-kubernetes-gitops** (4): [07-argocd-gitops.md](../learn/05-kubernetes-gitops/07-argocd-gitops.md), [05-helm-chart-sample-app.md](../learn/05-kubernetes-gitops/05-helm-chart-sample-app.md), [03-kustomize-overlays.md](../learn/05-kubernetes-gitops/03-kustomize-overlays.md)  …and 1 more under `learn/05-kubernetes-gitops/`
- **06-policy-secrets-runtime** (5): [07-falco-detect-shell.md](../learn/06-policy-secrets-runtime/07-falco-detect-shell.md), [05-signed-images-only.md](../learn/06-policy-secrets-runtime/05-signed-images-only.md), [04-vault-k8s-injection.md](../learn/06-policy-secrets-runtime/04-vault-k8s-injection.md)  …and 2 more under `learn/06-policy-secrets-runtime/`
- **07-observe-respond** (4): [06-capstone.md](../learn/07-observe-respond/06-capstone.md), [05-incident-case-study.md](../learn/07-observe-respond/05-incident-case-study.md), [04-grafana-security-dashboard.md](../learn/07-observe-respond/04-grafana-security-dashboard.md)  …and 1 more under `learn/07-observe-respond/`
- **08-optional** (7): [07-tetragon-optional.md](../learn/08-optional/07-tetragon-optional.md), [06-opentofu-optional.md](../learn/08-optional/06-opentofu-optional.md), [05-terrascan-optional.md](../learn/08-optional/05-terrascan-optional.md)  …and 4 more under `learn/08-optional/`

## linux  ·  7 files
- **configs** (1): [2026-08-06-cron-job-configuration.ini](../linux/configs/2026-08-06-cron-job-configuration.ini)
- **docs** (1): [system-administration-runbook.md](../linux/docs/system-administration-runbook.md)
- **notes** (3): [2026-07-21-install-linux-vm-terminal-first-commands.md](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md), [2026-08-06-linux-shell-scripting-tutorial-confusions.md](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [2026-10-02-explore-linux-environment.md](../linux/notes/2026-10-02-explore-linux-environment.md)
- **scripts** (2): [find-large-logs.sh](../linux/scripts/find-large-logs.sh), [health-check-and-rollback.sh](../linux/scripts/health-check-and-rollback.sh)

## nuclei  ·  5 files
- **primer:** [0000-primer-nuclei.md](../nuclei/notes/0000-primer-nuclei.md)
- **configs** (1): [2026-10-15-minimal-scan-template.yaml](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)
- **notes** (3): [0000-primer-nuclei.md](../nuclei/notes/0000-primer-nuclei.md), [2026-09-20-first-template-scan-attempt.md](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [2026-10-15-nuclei-quickstart-trip-ups.md](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md)
- **scripts** (1): [2026-10-15-first-nuclei-scan.sh](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)

## opa  ·  35 files
- **primer:** [0000-primer-opa.md](../opa/notes/0000-primer-opa.md)
- **configs** (2): [opa-policy-configuration-template.yaml](../opa/configs/opa-policy-configuration-template.yaml), [tried-a-gatekeeper-constraint.yaml](../opa/configs/tried-a-gatekeeper-constraint.yaml)
- **docs** (4): [wired-opa-admission-control.md](../opa/docs/wired-opa-admission-control.md), [opa-policy-version-migration-patterns.md](../opa/docs/opa-policy-version-migration-patterns.md), [integrating-opa-with-policy-as-code-governance.md](../opa/docs/integrating-opa-with-policy-as-code-governance.md)  …and 1 more under `opa/docs/`
- **manifests** (5): [gatekeeper-production-deployment.yaml](../opa/manifests/gatekeeper-production-deployment.yaml), [gatekeeper-pod-security.yaml](../opa/manifests/gatekeeper-pod-security.yaml), [constraints.yaml](../opa/manifests/constraints.yaml)  …and 2 more under `opa/manifests/`
- **notebooks** (1): [rego-vs-builtin-policies.ipynb](../opa/notebooks/rego-vs-builtin-policies.ipynb)
- **notes** (5): [2026-10-27-opa-install-first-policy.md](../opa/notes/2026-10-27-opa-install-first-policy.md), [2026-10-24-install-opa-first-policy-eval.md](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [2026-06-15-opa-getting-started-trip-ups.md](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md)  …and 2 more under `opa/notes/`
- **scripts** (2): [export-audit-results.sh](../opa/scripts/export-audit-results.sh), [how-i-test-policies-locally.sh](../opa/scripts/how-i-test-policies-locally.sh)
- **snippets** (8): [pod-input.json](../opa/snippets/pod-input.json), [my-first-opa-policy-eval.sh](../opa/snippets/my-first-opa-policy-eval.sh), [enforce-image-registry-constraints.rego](../opa/snippets/enforce-image-registry-constraints.rego)  …and 5 more under `opa/snippets/`
- **templates** (8): [test-policies.sh](../opa/templates/gatekeeper-policy-library-scaffold/tests/test-policies.sh), [require-read-only-root-filesystem.rego](../opa/templates/gatekeeper-policy-library-scaffold/policies/require-read-only-root-filesystem.rego), [enforce-image-registry.rego](../opa/templates/gatekeeper-policy-library-scaffold/policies/enforce-image-registry.rego)  …and 5 more under `opa/templates/`

## opentofu  ·  10 files
- **primer:** [0000-primer-opentofu.md](../opentofu/notes/0000-primer-opentofu.md)
- **configs** (3): [2026-07-20-first-open-tofu-config.hcl](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl), [2026-09-10-minimal-opentofu-config.hcl](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026-09-21-minimal-opentofu-config-with-vars.hcl](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl)
- **docs** (2): [how-i-wired-opentofu-into-my-iac-workflow.md](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md), [open-tofu-vs-terraform-migration-decision-matrix.md](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md)
- **notes** (4): [2026-10-20-follow-opentofu-test-quickstart.md](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [2026-09-21-follow-open-tofu-quickstart.md](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [2026-07-20-explore-open-tofu.md](../opentofu/notes/2026-07-20-explore-open-tofu.md)  …and 1 more under `opentofu/notes/`
- **scripts** (1): [module-registry-publisher.sh](../opentofu/scripts/module-registry-publisher.sh)

## prometheus  ·  7 files
- **primer:** [2026-10-14-observability-primer-dedup.md](../prometheus/notes/2026-10-14-observability-primer-dedup.md)
- **notes** (5): [2026-10-25-followed-quickstart.md](../prometheus/notes/2026-10-25-followed-quickstart.md), [2026-10-14-observability-primer-dedup.md](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [2026-10-14-first-query-log.md](../prometheus/notes/2026-10-14-first-query-log.md)  …and 2 more under `prometheus/notes/`
- **scripts** (1): [2026-10-25-query-api-python.py](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [2026-10-25-minimal-scrape-config.yaml](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## scripts  ·  196 files
- **README.md** (1): [README.md](../scripts/README.md)
- **bash** (183): [vault-audit-log-analysis.sh](../scripts/bash/vault_toolkit/vault-audit-log-analysis.sh), [vault-go-getter-hardening.sh](../scripts/bash/vault_toolkit/security/vault-go-getter-hardening.sh), [cve-2025-6037.sh](../scripts/bash/vault_toolkit/security/cve-2025-6037.sh)  …and 180 more under `scripts/bash/`
- **bump-version.sh** (1): [bump-version.sh](../scripts/bump-version.sh)
- **configs** (1): [2026-10-18-shared-script-config.yaml](../scripts/configs/2026-10-18-shared-script-config.yaml)
- **notes** (4): [2026-10-15-shell-quickstart-trip-ups.md](../scripts/notes/2026-10-15-shell-quickstart-trip-ups.md), [2026-10-14-lib-claim-fix.md](../scripts/notes/2026-10-14-lib-claim-fix.md), [2026-09-20-explore-scripts-directory.md](../scripts/notes/2026-09-20-explore-scripts-directory.md)  …and 1 more under `scripts/notes/`
- **patch-report.sh** (1): [patch-report.sh](../scripts/patch-report.sh)
- **pipeline** (2): [deploy.sh](../scripts/pipeline/deploy.sh), [rollback.sh](../scripts/pipeline/rollback.sh)
- **snippets** (2): [2026-09-20-first-utility-script.sh](../scripts/snippets/2026-09-20-first-utility-script.sh), [2026-10-15-kit-helper-logging-retry.sh](../scripts/snippets/2026-10-15-kit-helper-logging-retry.sh)
- **triage-vulnerabilities.sh** (1): [triage-vulnerabilities.sh](../scripts/triage-vulnerabilities.sh)

## semgrep  ·  25 files
- **primer:** [0000-primer-semgrep.md](../semgrep/notes/0000-primer-semgrep.md)
- **configs** (1): [multi-rule-pack.yaml](../semgrep/configs/multi-rule-pack.yaml)
- **dockerfiles** (2): [ci-entrypoint.sh](../semgrep/dockerfiles/ci-entrypoint.sh), [custom-scanning-image.Dockerfile](../semgrep/dockerfiles/custom-scanning-image.Dockerfile)
- **docs** (8): [semgrep-rules-migration-guide.md](../semgrep/docs/semgrep-rules-migration-guide.md), [semgrep-rule-writing-reference.md](../semgrep/docs/semgrep-rule-writing-reference.md), [semgrep-rule-performance-optimization.md](../semgrep/docs/semgrep-rule-performance-optimization.md)  …and 5 more under `semgrep/docs/`
- **manifests** (3): [diff-aware-semgrep-ci.yaml](../semgrep/manifests/diff-aware-semgrep-ci.yaml), [semgrep-ci-cd-pipeline.yaml](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [semgrep-gitlab-ci.yaml](../semgrep/manifests/semgrep-gitlab-ci.yaml)
- **notebooks** (3): [comparing-community-vs-custom-rules.ipynb](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb), [rule-matching-mode-comparison.ipynb](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [semgrep-scan-vs-ci-comparison.ipynb](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb)
- **notes** (3): [0000-primer-semgrep.md](../semgrep/notes/0000-primer-semgrep.md), [2026-05-25-install-semgrep.md](../semgrep/notes/2026-05-25-install-semgrep.md), [2026-05-26-install-semgrep-pitfalls.md](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md)
- **scripts** (3): [bulk-scan-helper.py](../semgrep/scripts/bulk-scan-helper.py), [detect-hardcoded-secrets.py](../semgrep/scripts/detect-hardcoded-secrets.py), [scan-python-codebase.sh](../semgrep/scripts/scan-python-codebase.sh)
- **snippets** (2): [catch-privileged-containers.yaml](../semgrep/snippets/catch-privileged-containers.yaml), [first-custom-rule.yaml](../semgrep/snippets/first-custom-rule.yaml)

## snippets  ·  23 files
- **primer:** [0000-primer-snippets.md](../snippets/notes/0000-primer-snippets.md)
- **ansible-commands.md** (1): [ansible-commands.md](../snippets/ansible-commands.md)
- **ci-cd-cheatsheet.md** (1): [ci-cd-cheatsheet.md](../snippets/ci-cd-cheatsheet.md)
- **configs** (2): [2026-09-20-first-category.yaml](../snippets/configs/2026-09-20-first-category.yaml), [2026-10-19-shared-index-config.yaml](../snippets/configs/2026-10-19-shared-index-config.yaml)
- **docker-commands.md** (1): [docker-commands.md](../snippets/docker-commands.md)
- **git-commands.md** (1): [git-commands.md](../snippets/git-commands.md)
- **jenkins-cheatsheet.md** (1): [jenkins-cheatsheet.md](../snippets/jenkins-cheatsheet.md)
- **jenkins-cli-commands.md** (1): [jenkins-cli-commands.md](../snippets/jenkins-cli-commands.md)
- **jenkins-commands-reference.md** (1): [jenkins-commands-reference.md](../snippets/jenkins-commands-reference.md)
- **jenkins-scripted-pipeline-groovy.md** (1): [jenkins-scripted-pipeline-groovy.md](../snippets/jenkins-scripted-pipeline-groovy.md)
- **kafka-cheatsheet.md** (1): [kafka-cheatsheet.md](../snippets/kafka-cheatsheet.md)
- **kafka-topics-commands.md** (1): [kafka-topics-commands.md](../snippets/kafka-topics-commands.md)
- **kubectl-cheatsheet.md** (1): [kubectl-cheatsheet.md](../snippets/kubectl-cheatsheet.md)
- **linux-cheatsheet.md** (1): [linux-cheatsheet.md](../snippets/linux-cheatsheet.md)
- **linux-commands.md** (1): [linux-commands.md](../snippets/linux-commands.md)
- **notes** (2): [0000-primer-snippets.md](../snippets/notes/0000-primer-snippets.md), [2026-10-19-snippets-quickstart-trip-ups.md](../snippets/notes/2026-10-19-snippets-quickstart-trip-ups.md)
- **observability-cheatsheet.md** (1): [observability-cheatsheet.md](../snippets/observability-cheatsheet.md)
- **oci-registry-cheatsheet.md** (1): [oci-registry-cheatsheet.md](../snippets/oci-registry-cheatsheet.md)
- **snippets** (2): [2026-09-20-first-snippet.sh](../snippets/snippets/2026-09-20-first-snippet.sh), [2026-10-19-minimal-python-snippet.py](../snippets/snippets/2026-10-19-minimal-python-snippet.py)
- **terraform-commands.md** (1): [terraform-commands.md](../snippets/terraform-commands.md)
- **vault-commands.md** (1): [vault-commands.md](../snippets/vault-commands.md)

## snyk  ·  29 files
- **primer:** [0000-primer-snyk.md](../snyk/notes/0000-primer-snyk.md)
- **configs** (3): [snyk-ci-github-actions.yaml](../snyk/configs/snyk-ci-github-actions.yaml), [snyk-dependency-patch-ignore.yaml](../snyk/configs/snyk-dependency-patch-ignore.yaml), [snyk-project-configuration-template.yaml](../snyk/configs/snyk-project-configuration-template.yaml)
- **dockerfiles** (1): [custom-snyk-cli-air-gapped.Dockerfile](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **docs** (4): [vulnerability-prioritization-reachability-fix-prs-license-compliance.md](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [snyk-security-policy-migration-patterns.md](../snyk/docs/snyk-security-policy-migration-patterns.md), [multi-project-ci-pipeline.md](../snyk/docs/multi-project-ci-pipeline.md)  …and 1 more under `snyk/docs/`
- **manifests** (1): [snyk-github-actions-cicd-workflow.yaml](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **notebooks** (1): [cli-vs-api-modes.ipynb](../snyk/notebooks/cli-vs-api-modes.ipynb)
- **notes** (6): [2026-10-27-snyk-quickstart-tripped.md](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [2026-10-07-explore-snyk-cli-commands.md](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [2026-06-14-first-vulnerability-scan.md](../snyk/notes/2026-06-14-first-vulnerability-scan.md)  …and 3 more under `snyk/notes/`
- **scripts** (2): [2026-10-20-first-snyk-test.sh](../snyk/scripts/2026-10-20-first-snyk-test.sh), [snyk-vuln-scan-pipeline.sh](../snyk/scripts/snyk-vuln-scan-pipeline.sh)
- **snippets** (1): [my-first-snyk-commands.sh](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [scan-ruby.sh](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-ruby.sh), [scan-python.sh](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-python.sh), [scan-node.sh](../snyk/templates/snyk-multilang-scan-scaffold/scripts/scan-node.sh)  …and 7 more under `snyk/templates/`

## sonarqube  ·  7 files
- **primer:** [0000-primer-sonarqube.md](../sonarqube/notes/0000-primer-sonarqube.md)
- **configs** (2): [2026-09-21-minimal-quality-gate.yaml](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml), [minimal-project-quality-gate.yaml](../sonarqube/configs/minimal-project-quality-gate.yaml)
- **notes** (3): [0000-primer-sonarqube.md](../sonarqube/notes/0000-primer-sonarqube.md), [2026-07-19-explore-sonarqube-quality-gates-profiles.md](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [2026-09-21-follow-sonarqube-quickstart.md](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md)
- **scripts** (1): [2026-09-21-sonarqube-scan-setup.sh](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **snippets** (1): [2026-07-16-first-sonarscanner-run.sh](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## syft  ·  44 files
- **primer:** [0000-primer-syft.md](../syft/notes/0000-primer-syft.md)
- **configs** (1): [.syft.yaml](../syft/configs/.syft.yaml)
- **dockerfiles** (1): [multi-stage-sbom.Dockerfile](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **docs** (8): [syft-integration-reference.md](../syft/docs/syft-integration-reference.md), [syft-format-migration-guide.md](../syft/docs/syft-format-migration-guide.md), [sbom-output-formats-reference.md](../syft/docs/sbom-output-formats-reference.md)  …and 5 more under `syft/docs/`
- **manifests** (4): [syft-remote-state-backend-deployment.yaml](../syft/manifests/syft-remote-state-backend-deployment.yaml), [syft-gha-sbom-oci-push-attestation.yaml](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [syft-gha-multi-arch-sbom-registry-auth.yaml](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml)  …and 1 more under `syft/manifests/`
- **notebooks** (4): [syft-format-comparison-patterns.ipynb](../syft/notebooks/syft-format-comparison-patterns.ipynb), [source-vs-library-multiarch.ipynb](../syft/notebooks/source-vs-library-multiarch.ipynb), [sbom-layer-package-analysis.ipynb](../syft/notebooks/sbom-layer-package-analysis.ipynb)  …and 1 more under `syft/notebooks/`
- **notes** (5): [2026-10-27-first-image-sbom.md](../syft/notes/2026-10-27-first-image-sbom.md), [2026-05-30-sbom-format-comparison.md](../syft/notes/2026-05-30-sbom-format-comparison.md), [2026-05-29-syft-quickstart-trip-ups.md](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md)  …and 2 more under `syft/notes/`
- **scripts** (5): [syft-sbom-generation.py](../syft/scripts/syft-sbom-generation.py), [sbom-vuln-pipeline.sh](../syft/scripts/sbom-vuln-pipeline.sh), [multi-image-sbom-pipeline.sh](../syft/scripts/multi-image-sbom-pipeline.sh)  …and 2 more under `syft/scripts/`
- **snippets** (3): [2026-10-14-first-sbom.sh](../syft/snippets/2026-10-14-first-sbom.sh), [2026-10-27-syft-cli-output-formats.sh](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [tried-sbom-formats.sh](../syft/snippets/tried-sbom-formats.sh)
- **templates** (13): [trivy.yaml](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml), [syft.yaml](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [scan-workload-images.sh](../syft/templates/syft-trivy-k8s-scan-scaffold/scripts/scan-workload-images.sh)  …and 10 more under `syft/templates/`

## templates  ·  45 files
- **primer:** [0000-primer-templates.md](../templates/notes/0000-primer-templates.md)
- **configs** (3): [2026-09-20-first-template-variables.yaml](../templates/configs/2026-09-20-first-template-variables.yaml), [2026-10-19-template-index-config.yaml](../templates/configs/2026-10-19-template-index-config.yaml), [flat-vs-cookiecutter-variable-profiles.yaml](../templates/configs/flat-vs-cookiecutter-variable-profiles.yaml)
- **docs** (1): [2026-10-19-linux-automation-deploy-path.md](../templates/docs/2026-10-19-linux-automation-deploy-path.md)
- **jenkins** (1): [Jenkinsfile-maven-gradle-template.md](../templates/jenkins/Jenkinsfile-maven-gradle-template.md)
- **k8s** (3): [deploy-prod-app.sh](../templates/k8s/deploy-prod-app.sh), [deployment-monitor.sh](../templates/k8s/deployment-monitor.sh), [production-deployment.yaml](../templates/k8s/production-deployment.yaml)
- **linux-automation** (15): [systemd-service.j2](../templates/linux-automation/systemd-service.j2), [main.yml](../templates/linux-automation/roles/security/tasks/main.yml), [myservice.j2](../templates/linux-automation/roles/orchestrator/templates/myservice.j2)  …and 12 more under `templates/linux-automation/`
- **logstash** (1): [logstash.conf](../templates/logstash/logstash.conf)
- **notes** (2): [0000-primer-templates.md](../templates/notes/0000-primer-templates.md), [2026-10-19-templates-quickstart.md](../templates/notes/2026-10-19-templates-quickstart.md)
- **scripts** (1): [template-catalog-validator.py](../templates/scripts/template-catalog-validator.py)
- **snippets** (1): [2026-10-19-minimal-template-snippet.py](../templates/snippets/2026-10-19-minimal-template-snippet.py)
- **syslog-ng** (1): [syslog-ng.conf](../templates/syslog-ng/syslog-ng.conf)
- **templates** (3): [README.md](../templates/templates/2026-09-20-first-project-template/README.md), [cookiecutter.json](../templates/templates/2026-09-20-first-project-template/cookiecutter.json), [app.py](../templates/templates/2026-09-20-first-project-template/{{cookiecutter.project_slug}}/app.py)
- **terraform** (13): [variables.tf](../templates/terraform/rds-with-replicas/variables.tf), [terraform.tfvars.example](../templates/terraform/rds-with-replicas/terraform.tfvars.example), [provider.tf](../templates/terraform/rds-with-replicas/provider.tf)  …and 10 more under `templates/terraform/`

## terraform  ·  35 files
- **primer:** [0000-primer-terraform.md](../terraform/notes/0000-primer-terraform.md)
- **configs** (12): [workspace-variable-precedence.hcl](../terraform/configs/workspace-variable-precedence.hcl), [small-module-from-scratch.hcl](../terraform/configs/small-module-from-scratch.hcl), [multi-environment-workspaces-variables.hcl](../terraform/configs/multi-environment-workspaces-variables.hcl)  …and 9 more under `terraform/configs/`
- **docs** (2): [terraform-module-composition.md](../terraform/docs/terraform-module-composition.md), [terraform-testing-patterns.md](../terraform/docs/terraform-testing-patterns.md)
- **eventbridge-lambda** (7): [variables.tf](../terraform/eventbridge-lambda/variables.tf), [variables.tf](../terraform/eventbridge-lambda/modules/lambda/variables.tf), [outputs.tf](../terraform/eventbridge-lambda/modules/lambda/outputs.tf)  …and 4 more under `terraform/eventbridge-lambda/`
- **manifests** (1): [terraform-cloud-workspace-automation.hcl](../terraform/manifests/terraform-cloud-workspace-automation.hcl)
- **notes** (3): [0000-primer-terraform.md](../terraform/notes/0000-primer-terraform.md), [2026-07-15-explore-terraform.md](../terraform/notes/2026-07-15-explore-terraform.md), [2026-08-04-install-terraform-first-vm.md](../terraform/notes/2026-08-04-install-terraform-first-vm.md)
- **scripts** (4): [state-management-workflow.sh](../terraform/scripts/state-management-workflow.sh), [2026-07-18-deploy.sh](../terraform/scripts/2026-07-18-deploy.sh), [2026-07-18-cleanup.sh](../terraform/scripts/2026-07-18-cleanup.sh)  …and 1 more under `terraform/scripts/`
- **snippets** (1): [2026-07-20-practice-terraform-variables-outputs-datasources.hcl](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [versions.tf](../terraform/templates/module-registry-publish-consume/versions.tf), [variables.tf](../terraform/templates/module-registry-publish-consume/variables.tf), [outputs.tf](../terraform/templates/module-registry-publish-consume/outputs.tf)  …and 2 more under `terraform/templates/`

## terrascan  ·  22 files
- **primer:** [0000-primer-terrascan.md](../terrascan/notes/0000-primer-terrascan.md)
- **configs** (2): [terrascan-config-template.yaml](../terrascan/configs/terrascan-config-template.yaml), [tried-custom-s3-rule.yaml](../terrascan/configs/tried-custom-s3-rule.yaml)
- **docs** (3): [iac-pipeline-integration.md](../terrascan/docs/iac-pipeline-integration.md), [terrascan-scan-configuration-migration-patterns.md](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [terrascan-vs-checkov-terraform-iac-scanning.md](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md)
- **manifests** (1): [terrascan-gha-ci-multi-iac.yaml](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [rego-vs-yaml-rule-authoring.ipynb](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)
- **notes** (5): [2026-07-10-terrascan-getting-started-trip-ups.md](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [2026-06-29-terrascan-getting-started-trip-ups.md](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [2026-06-19-install-terrascan-tiny-tf.md](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md)  …and 2 more under `terrascan/notes/`
- **scripts** (2): [policy-as-code-workflow.sh](../terrascan/scripts/policy-as-code-workflow.sh), [tried-terrascan-ci-scan.sh](../terrascan/scripts/tried-terrascan-ci-scan.sh)
- **snippets** (2): [insecure-terraform.tf](../terrascan/snippets/insecure-terraform.tf), [tiny-tf-with-findings.tf](../terrascan/snippets/tiny-tf-with-findings.tf)
- **templates** (6): [run-scan.sh](../terrascan/templates/scanning-pipeline-scaffold/scripts/run-scan.sh), [require-encryption.rego](../terrascan/templates/scanning-pipeline-scaffold/policies/require-encryption.rego), [block-public-s3-buckets.rego](../terrascan/templates/scanning-pipeline-scaffold/policies/block-public-s3-buckets.rego)  …and 3 more under `terrascan/templates/`

## tetragon  ·  11 files
- **primer:** [0000-primer-tetragon.md](../tetragon/notes/0000-primer-tetragon.md)
- **configs** (4): [tetragon-policy-config-for-k8s-runtime-monitoring.yaml](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [policy-approaches-comparison.yaml](../tetragon/configs/policy-approaches-comparison.yaml), [first-tracing-policy-exec-file.yaml](../tetragon/configs/first-tracing-policy-exec-file.yaml)  …and 1 more under `tetragon/configs/`
- **docs** (1): [runtime-security-workflow.md](../tetragon/docs/runtime-security-workflow.md)
- **notes** (3): [0000-primer-tetragon.md](../tetragon/notes/0000-primer-tetragon.md), [2026-06-23-install-tetragon-docker-first-events.md](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [2026-08-06-tetragon-observability-tutorial.md](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md)
- **scripts** (3): [2026-08-05-tetragon-event-collection-pipeline.sh](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh), [build-tetragon-file-access-tracing-policy.sh](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [build-tetragon-policy.sh](../tetragon/scripts/build-tetragon-policy.sh)

## tfsec  ·  6 files
- **primer:** [0000-primer-tfsec.md](../tfsec/notes/0000-primer-tfsec.md)
- **configs** (1): [2026-10-19-minimal-tfsec-scan-config.yaml](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **notes** (3): [0000-primer-tfsec.md](../tfsec/notes/0000-primer-tfsec.md), [2026-09-20-first-tfsec-scan.md](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md)
- **scripts** (1): [2026-10-19-ran-my-first-tfsec-scan.sh](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **snippets** (1): [enforce-s3-bucket-encryption.rego](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## trivy  ·  40 files
- **primer:** [0000-primer-trivy.md](../trivy/notes/0000-primer-trivy.md)
- **configs** (4): [trivy-scan-config.yaml](../trivy/configs/trivy-scan-config.yaml), [trivy-ci-gate.yml](../trivy/configs/trivy-ci-gate.yml), [2026-10-19-minimal-trivy-config.yaml](../trivy/configs/2026-10-19-minimal-trivy-config.yaml)  …and 1 more under `trivy/configs/`
- **dockerfiles** (1): [custom-policies.Dockerfile](../trivy/dockerfiles/custom-policies.Dockerfile)
- **docs** (6): [trivy-integration-reference-container-scanning.md](../trivy/docs/trivy-integration-reference-container-scanning.md), [trivy-database-migration-guide.md](../trivy/docs/trivy-database-migration-guide.md), [sbom-scanning-reference-guide.md](../trivy/docs/sbom-scanning-reference-guide.md)  …and 3 more under `trivy/docs/`
- **manifests** (2): [trivy-operator-deployment.yaml](../trivy/manifests/trivy-operator-deployment.yaml), [trivy-sarif-code-scanning.yaml](../trivy/manifests/trivy-sarif-code-scanning.yaml)
- **notebooks** (2): [trivy-sarif-output-processing.ipynb](../trivy/notebooks/trivy-sarif-output-processing.ipynb), [trivy-scan-mode-comparison.ipynb](../trivy/notebooks/trivy-scan-mode-comparison.ipynb)
- **notes** (8): [scanning-performance-optimization.md](../trivy/notes/scanning-performance-optimization.md), [2026-10-19-trivy-first-image-scan.md](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [2026-10-14-quickstart-trip-ups.md](../trivy/notes/2026-10-14-quickstart-trip-ups.md)  …and 5 more under `trivy/notes/`
- **scripts** (6): [multi-target-scanner.sh](../trivy/scripts/multi-target-scanner.sh), [image-vuln-pipeline.sh](../trivy/scripts/image-vuln-pipeline.sh), [ignore-rules-pipeline.sh](../trivy/scripts/ignore-rules-pipeline.sh)  …and 3 more under `trivy/scripts/`
- **snippets** (1): [scan-docker-image.sh](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [trivy.yaml](../trivy/templates/trivy-monorepo-scanner/trivy.yaml), [scan-all.sh](../trivy/templates/trivy-monorepo-scanner/scripts/scan-all.sh), [README.md](../trivy/templates/trivy-monorepo-scanner/README.md)  …and 7 more under `trivy/templates/`

## trufflehog  ·  51 files
- **primer:** [0000-primer-trufflehog.md](../trufflehog/notes/0000-primer-trufflehog.md)
- **configs** (2): [custom-detector-rules.yaml](../trufflehog/configs/custom-detector-rules.yaml), [trufflehog-custom-regex-config.yaml](../trufflehog/configs/trufflehog-custom-regex-config.yaml)
- **dockerfiles** (2): [pipeline-scanner.Dockerfile](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile), [pre-commit-scanner.Dockerfile](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile)
- **docs** (4): [trufflehog-secrets-database-migration-guide.md](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [trufflehog-output-formats-json-sarif-csv.md](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [trufflehog-integration-reference-secret-detection.md](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md)  …and 1 more under `trufflehog/docs/`
- **manifests** (2): [trufflehog-cicd-pipeline.yaml](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml), [trufflehog-pr-secret-scan-reusable.yaml](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml)
- **notebooks** (3): [analyzing-trufflehog-false-positives.ipynb](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb), [detector-comparison-patterns.ipynb](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [trufflehog-scan-modes-comparison.ipynb](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb)
- **notes** (4): [2026-07-27-explore-cli.md](../trufflehog/notes/2026-07-27-explore-cli.md), [2026-05-27-install-trufflehog.md](../trufflehog/notes/2026-05-27-install-trufflehog.md), [2026-05-27-following-trufflehog-quickstart.md](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md)  …and 1 more under `trufflehog/notes/`
- **scripts** (3): [analyze-trufflehog-results.py](../trufflehog/scripts/analyze-trufflehog-results.py), [multi-repo-scan-pipeline.sh](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [pre-commit-scan-pipeline.sh](../trufflehog/scripts/pre-commit-scan-pipeline.sh)
- **snippets** (3): [2026-10-14-first-secret-scan.sh](../trufflehog/snippets/2026-10-14-first-secret-scan.sh), [fake-secrets-test.sh](../trufflehog/snippets/fake-secrets-test.sh), [scan-github-repo-for-secrets.sh](../trufflehog/snippets/scan-github-repo-for-secrets.sh)
- **templates** (28): [trufflehog-config.yaml](../trufflehog/templates/trufflehog-ci-integration/trufflehog-config.yaml), [scan.sh](../trufflehog/templates/trufflehog-ci-integration/scripts/scan.sh), [scan-ci.sh](../trufflehog/templates/trufflehog-ci-integration/scripts/scan-ci.sh)  …and 25 more under `trufflehog/templates/`

## vault  ·  21 files
- **primer:** [0000-primer-vault.md](../vault/notes/0000-primer-vault.md)
- **configs** (3): [2026-06-26-dev-test-policies.hcl](../vault/configs/2026-06-26-dev-test-policies.hcl), [2026-09-04-aws-secrets-engine-policy.hcl](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [multi-environment-access-control.hcl](../vault/configs/multi-environment-access-control.hcl)
- **dockerfiles** (1): [custom-vault-image-with-plugins-tls.Dockerfile](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **docs** (3): [configuring-vault-dev-server.md](../vault/docs/configuring-vault-dev-server.md), [vault-agent-auto-auth-kubernetes.md](../vault/docs/vault-agent-auto-auth-kubernetes.md), [vault-secrets-engine-selection-guide.md](../vault/docs/vault-secrets-engine-selection-guide.md)
- **manifests** (2): [vault-cluster-deployment.yaml](../vault/manifests/vault-cluster-deployment.yaml), [vault-sidecar-secrets-refresh.yaml](../vault/manifests/vault-sidecar-secrets-refresh.yaml)
- **notebooks** (2): [static-vs-dynamic-secrets.ipynb](../vault/notebooks/static-vs-dynamic-secrets.ipynb), [vault-secrets-backend-comparison-patterns.ipynb](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb)
- **notes** (4): [2026-08-26-install-vault-first-command.md](../vault/notes/2026-08-26-install-vault-first-command.md), [2026-06-15-vault-getting-started-trip-ups.md](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [2026-06-05-install-vault-and-explore-cli.md](../vault/notes/2026-06-05-install-vault-and-explore-cli.md)  …and 1 more under `vault/notes/`
- **scripts** (4): [vault-pki-workflow.sh](../vault/scripts/vault-pki-workflow.sh), [vault-kv-crud.sh](../vault/scripts/vault-kv-crud.sh), [vault-db-dynamic-secrets.sh](../vault/scripts/vault-db-dynamic-secrets.sh)  …and 1 more under `vault/scripts/`
- **snippets** (2): [2026-08-30-first-vault-secret.sh](../vault/snippets/2026-08-30-first-vault-secret.sh), [vault-read-write.go](../vault/snippets/vault-read-write.go)

## zap  ·  31 files
- **primer:** [0000-primer-zap.md](../zap/notes/0000-primer-zap.md)
- **configs** (3): [ci-dast-automation-framework-plan.yaml](../zap/configs/ci-dast-automation-framework-plan.yaml), [zap-authenticated-scan-context.yaml](../zap/configs/zap-authenticated-scan-context.yaml), [zap-dast-github-actions-workflow.yaml](../zap/configs/zap-dast-github-actions-workflow.yaml)
- **dockerfiles** (1): [custom-zap-automation.Dockerfile](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **docs** (5): [zap-scan-configuration-migration-guide.md](../zap/docs/zap-scan-configuration-migration-guide.md), [zap-integration-reference.md](../zap/docs/zap-integration-reference.md), [zap-integration-patterns.md](../zap/docs/zap-integration-patterns.md)  …and 2 more under `zap/docs/`
- **manifests** (1): [zap-cicd-pipeline.yaml](../zap/manifests/zap-cicd-pipeline.yaml)
- **notebooks** (1): [scan-strategy-comparison-patterns.ipynb](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
- **notes** (6): [2026-09-05-install-zap-first-baseline-scan.md](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [2026-07-20-install-zap-baseline-scan.md](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [2026-06-13-spider-scan-test-app.md](../zap/notes/2026-06-13-spider-scan-test-app.md)  …and 3 more under `zap/notes/`
- **scripts** (3): [dast-workflow-from-scratch.sh](../zap/scripts/dast-workflow-from-scratch.sh), [zap-baseline-scan.sh](../zap/scripts/zap-baseline-scan.sh), [zap-dast-sarif-code-scanning.sh](../zap/scripts/zap-dast-sarif-code-scanning.sh)
- **snippets** (4): [my-first-zap-spider-scan.sh](../zap/snippets/my-first-zap-spider-scan.sh), [my-first-zap-baseline-scan.sh](../zap/snippets/my-first-zap-baseline-scan.sh), [authenticated-scan-with-context.sh](../zap/snippets/authenticated-scan-with-context.sh)  …and 1 more under `zap/snippets/`
- **templates** (7): [zap-automation-plan.yaml](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [run-zap-dast.sh](../zap/templates/zap-dast-integration-scaffold/scripts/run-zap-dast.sh), [quick-scan.yaml](../zap/templates/zap-dast-integration-scaffold/plans/quick-scan.yaml)  …and 4 more under `zap/templates/`
