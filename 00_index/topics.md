# Topics

> A map of what is here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## Ansible · 34 files

- **Notes** (3): [roles-vs-tasks](../ansible/notes/roles-vs-tasks.md), [2026-08-25-followed-ansible-quickstart-what-tripped-me-up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [2026-08-17-verify-ansible-cve-2026-33228-paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **Docs** (1): [wired-ansible-infrastructure-workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **Scripts** (5): [reusable-inventory-generator-from-terraform-outputs-for-ansible.py](../ansible/scripts/reusable-inventory-generator-from-terraform-outputs-for-ansible.py), [bootstrap.sh](../ansible/scripts/bootstrap.sh), [bootstrap-target-node.sh](../ansible/scripts/bootstrap-target-node.sh) _…and 2 more under `ansible/` — browse the folder._
- **Configs** (3): [terraform-nginx-integration.yaml](../ansible/configs/terraform-nginx-integration.yaml), [small-ansible-project.yaml](../ansible/configs/small-ansible-project.yaml), [2026-09-15-inventory-groups-host-vars.yaml](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml)
- **Snippets** (1): [2026-08-25-minimal-ansible-playbook-package-service.yaml](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **Templates** (21): [project-scaffold-ansible-terraform-kubernetes](../ansible/templates/project-scaffold-ansible-terraform-kubernetes), [ansible-roles-staging-production](../ansible/templates/ansible-roles-staging-production) _…and 19 more under `ansible/` — browse the folder._


## Argo CD · 28 files

- **primer:** [ArgoCD — quick primer](../argocd/notes/0000-primer-argocd.md)
- **Notes** (6): [2026-08-12-quickstart-tripups](../argocd/notes/2026-08-12-quickstart-tripups.md), [2026-08-01-verify-readme-layout](../argocd/notes/2026-08-01-verify-readme-layout.md), [2026-07-31-verify-readme-layout](../argocd/notes/2026-07-31-verify-readme-layout.md) _…and 3 more under `argocd/` — browse the folder._
- **Docs** (3): [multi-environment-gitops-delivery](../argocd/docs/multi-environment-gitops-delivery.md), [helm-kustomize-composition](../argocd/docs/helm-kustomize-composition.md), [gitops-workflow-wiring](../argocd/docs/gitops-workflow-wiring.md)
- **Scripts** (1): [argocd-api-automation.sh](../argocd/scripts/argocd-api-automation.sh)
- **Configs** (2): [2026-09-20-values-dev.yaml](../argocd/configs/2026-09-20-values-dev.yaml), [2026-08-17-private-repo-credentials-rbac.yaml](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml)
- **Templates** (11): [app-of-apps-multienv](../argocd/templates/app-of-apps-multienv) _…and 10 more under `argocd/` — browse the folder._
- **Manifests** (5): [helm-guestbook-application.yaml](../argocd/manifests/helm-guestbook-application.yaml), [application-set-with-matrix-generator.yaml](../argocd/manifests/application-set-with-matrix-generator.yaml), [2026-10-28-install.yaml](../argocd/manifests/2026-10-28-install.yaml) _…and 2 more under `argocd/` — browse the folder._


## Checkov · 47 files

- **primer:** [Checkov — quick primer](../checkov/notes/0000-primer-checkov.md)
- **Notes** (4): [2026-05-27-checkov-quickstart-trip-ups](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [2026-05-26-cli-vs-sdk-comparison](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [2026-05-25-scan-terraform-plan](../checkov/notes/2026-05-25-scan-terraform-plan.md) _…and 1 more under `checkov/` — browse the folder._
- **Docs** (6): [pre-commit-hook-with-version-pinning](../checkov/docs/pre-commit-hook-with-version-pinning.md), [multi-cloud-policy-management](../checkov/docs/multi-cloud-policy-management.md), [checkov-v3-upgrade-checklist](../checkov/docs/checkov-v3-upgrade-checklist.md) _…and 3 more under `checkov/` — browse the folder._
- **Scripts** (4): [validate-policies.sh](../checkov/scripts/validate-policies.sh), [scan-terraform-plan.sh](../checkov/scripts/scan-terraform-plan.sh), [deep-terraform-plan-scan.sh](../checkov/scripts/deep-terraform-plan-scan.sh) _…and 1 more under `checkov/` — browse the folder._
- **Configs** (4): [public-bucket](../checkov/configs/public-bucket), [platform-config.yaml](../checkov/configs/platform-config.yaml), [checkov-skip-severity-config.yaml](../checkov/configs/checkov-skip-severity-config.yaml) _…and 1 more under `checkov/` — browse the folder._
- **Snippets** (4): [terraform-scan-custom-policies.py](../checkov/snippets/terraform-scan-custom-policies.py), [scan-terraform-dir.py](../checkov/snippets/scan-terraform-dir.py), [scan-kubernetes.sh](../checkov/snippets/scan-kubernetes.sh) _…and 1 more under `checkov/` — browse the folder._
- **Templates** (16): [reusable-workflow-custom-policies](../checkov/templates/reusable-workflow-custom-policies), [multi-repo-drift-auto-pr-remediation](../checkov/templates/multi-repo-drift-auto-pr-remediation), [multi-iac-scan-project](../checkov/templates/multi-iac-scan-project) _…and 13 more under `checkov/` — browse the folder._
- **Manifests** (3): [layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml), [checkov-sarif-pr-blocking.yaml](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [checkov-gitlab-ci-multi-cloud-drift.yaml](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml)
- **Notebooks** (4): [compare-static-vs-plan-scanning.ipynb](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [compare-custom-policy-expressiveness.ipynb](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb), [compare-cross-module-scanning-limitations.ipynb](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb) _…and 1 more under `checkov/` — browse the folder._
- **Policies** (2): [no-public-s3-buckets](../checkov/policies/no-public-s3-buckets), [ckv2-no-public-bucket](../checkov/policies/ckv2-no-public-bucket)


## CodeQL · 32 files

- **primer:** [CodeQL — quick primer](../codeql/notes/0000-primer-codeql.md)
- **Notes** (5): [2026-10-27-install-codeql-first-query](../codeql/notes/2026-10-27-install-codeql-first-query.md), [2026-08-26-install-codeql-first-query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [2026-06-14-codeql-datalog-gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md) _…and 2 more under `codeql/` — browse the folder._
- **Docs** (4): [wired-custom-queries-into-ci](../codeql/docs/wired-custom-queries-into-ci.md), [query-writing-patterns-dataflow-javascript-typescript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [codeql-integration-reference](../codeql/docs/codeql-integration-reference.md) _…and 1 more under `codeql/` — browse the folder._
- **Scripts** (2): [first-codeql-analysis.sh](../codeql/scripts/first-codeql-analysis.sh), [codeql-security-issue-detector.py](../codeql/scripts/codeql-security-issue-detector.py)
- **Configs** (2): [first-codeql-analysis.yml](../codeql/configs/first-codeql-analysis.yml), [codeql-analysis-workflow.yaml](../codeql/configs/codeql-analysis-workflow.yaml)
- **Snippets** (6): [my-first-codeql-commands.sh](../codeql/snippets/my-first-codeql-commands.sh), [hardcoded-secret-from-scratch.ql](../codeql/snippets/hardcoded-secret-from-scratch.ql), [hardcoded-creds-local-flow.ql](../codeql/snippets/hardcoded-creds-local-flow.ql) _…and 3 more under `codeql/` — browse the folder._
- **Templates** (7): [custom-query-pack-ci-harness](../codeql/templates/custom-query-pack-ci-harness) _…and 6 more under `codeql/` — browse the folder._
- **Manifests** (3): [multi-language-codeql-analysis.yaml](../codeql/manifests/multi-language-codeql-analysis.yaml), [codeql-multi-language-scan.yaml](../codeql/manifests/codeql-multi-language-scan.yaml), [codeql-cicd-pipeline.yaml](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **Notebooks** (2): [compare-cli-vs-actions-scan-modes.ipynb](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb), [codeql-query-comparison-patterns.ipynb](../codeql/notebooks/codeql-query-comparison-patterns.ipynb)
- **Dockerfiles** (1): [custom-codeql-analysis-image.Dockerfile](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)


## Cosign · 20 files

- **primer:** [Cosign — quick primer](../cosign/notes/0000-primer-cosign.md)
- **Notes** (5): [2026-10-14-install-cosign-first-signing-command](../cosign/notes/2026-10-14-install-cosign-first-signing-command.md), [2026-06-22-cosign-getting-started-trip-ups](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [2026-06-14-install-cosign-generate-first-keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md) _…and 2 more under `cosign/` — browse the folder._
- **Docs** (4): [keyless-signing-patterns](../cosign/docs/keyless-signing-patterns.md), [key-rotation-and-migration-patterns](../cosign/docs/key-rotation-and-migration-patterns.md), [cosign-verification-patterns](../cosign/docs/cosign-verification-patterns.md) _…and 1 more under `cosign/` — browse the folder._
- **Scripts** (3): [verify-signed-image.sh](../cosign/scripts/verify-signed-image.sh), [minimal-sign-verify.sh](../cosign/scripts/minimal-sign-verify.sh), [cosign-key-management-workflow.sh](../cosign/scripts/cosign-key-management-workflow.sh)
- **Configs** (2): [keyless-signing-github-actions.yaml](../cosign/configs/keyless-signing-github-actions.yaml), [cosign-signature-configuration.yaml](../cosign/configs/cosign-signature-configuration.yaml)
- **Snippets** (1): [first-cosign-sign-verify-image.sh](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **Manifests** (2): [signed-container-build-oidc.yaml](../cosign/manifests/signed-container-build-oidc.yaml), [2026-07-10-keyless-oidc-ci.yaml](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml)
- **Notebooks** (1): [key-based-vs-keyless-signing.ipynb](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)
- **Dockerfiles** (2): [entrypoint.sh](../cosign/dockerfiles/entrypoint.sh), [custom-cosign-image.Dockerfile](../cosign/dockerfiles/custom-cosign-image.Dockerfile)


## DefectDojo · 19 files

- **primer:** [DefectDojo — quick primer](../defectdojo/notes/0000-primer-defectdojo.md)
- **Notes** (4): [2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [2026-09-21-quickstart-tripups](../defectdojo/notes/2026-09-21-quickstart-tripups.md), [2026-08-04-explore-defectdojo-ui](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md) _…and 1 more under `defectdojo/` — browse the folder._
- **Docs** (2): [how-i-wired-defectdojo-into-my-triage-workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [defectdojo-scan-tool-ingestion-end-to-end](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **Scripts** (3): [product-scan-import.py](../defectdojo/scripts/product-scan-import.py), [product-engagement-setup.py](../defectdojo/scripts/product-engagement-setup.py), [2026-09-20-defectdojo-tutorial-check.sh](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **Configs** (2): [api-vs-ui-ingestion.yaml](../defectdojo/configs/api-vs-ui-ingestion.yaml), [2026-09-21-vulnerability-scanner-setup.yaml](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml)
- **Snippets** (2): [install-defectdojo-first-scan-report.sh](../defectdojo/snippets/install-defectdojo-first-scan-report.sh), [2026-10-19-minimal-product-setup-api.py](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py)
- **Templates** (6): [defectdojo-scan-ingestion-starter](../defectdojo/templates/defectdojo-scan-ingestion-starter) _…and 5 more under `defectdojo/` — browse the folder._


## Dependabot · 19 files

- **primer:** [Dependabot — quick primer](../dependabot/notes/0000-primer-dependabot.md)
- **Notes** (7): [dependabot-alerts-security-updates](../dependabot/notes/dependabot-alerts-security-updates.md), [2026-08-08-dependabot-custom-registry-tutorial](../dependabot/notes/2026-08-08-dependabot-custom-registry-tutorial.md), [2026-07-21-enabling-dependabot-alerts-security-updates](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md) _…and 4 more under `dependabot/` — browse the folder._
- **Docs** (4): [wired-dependabot-version-control-workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [dependabot-version-control-workflow-integration](../dependabot/docs/dependabot-version-control-workflow-integration.md), [dependabot-security-update-auto-merge](../dependabot/docs/dependabot-security-update-auto-merge.md) _…and 1 more under `dependabot/` — browse the folder._
- **Scripts** (2): [dependabot-alert-aggregation.py](../dependabot/scripts/dependabot-alert-aggregation.py), [2026-08-04-dependabot-alert-triage.py](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py)
- **Configs** (5): [tried-npm-dependabot.yaml](../dependabot/configs/tried-npm-dependabot.yaml), [monorepo-ecosystem-schedules-reviewers.yaml](../dependabot/configs/monorepo-ecosystem-schedules-reviewers.yaml), [dependabot-configuration-template.yaml](../dependabot/configs/dependabot-configuration-template.yaml) _…and 2 more under `dependabot/` — browse the folder._
- **Notebooks** (1): [auto-merge-vs-manual-review.ipynb](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)


## Docker · 19 files

- **primer:** [Docker — quick primer](../docker/notes/0000-primer-docker.md)
- **Notes** (2): [2026-07-12-explore-docker-cli](../docker/notes/2026-07-12-explore-docker-cli.md), [0000-primer-docker](../docker/notes/0000-primer-docker.md)
- **Docs** (2): [dockerfile-optimization-patterns](../docker/docs/dockerfile-optimization-patterns.md), [cicd-end-to-end](../docker/docs/cicd-end-to-end.md)
- **Scripts** (3): [reusable-build.sh](../docker/scripts/reusable-build.sh), [build-multi-service-compose-app.sh](../docker/scripts/build-multi-service-compose-app.sh), [2026-07-18-custom-network-volume-mounts.sh](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **Configs** (1): [docker-compose-dev-environment.yaml](../docker/configs/docker-compose-dev-environment.yaml)
- **Templates** (7): [multi-service-setup](../docker/templates/multi-service-setup) _…and 6 more under `docker/` — browse the folder._
- **Manifests** (1): [docker-compose-production.yaml](../docker/manifests/docker-compose-production.yaml)
- **Dockerfiles** (3): [small-app.Dockerfile](../docker/dockerfiles/small-app.Dockerfile), [2026-07-12-first-custom-docker-image.Dockerfile](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [2026-07-10-first-custom-image.Dockerfile](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)


## Falco · 25 files

- **primer:** [Falco — quick primer](../falco/notes/0000-primer-falco.md)
- **Notes** (6): [2026-10-27-follow-official-falco-quickstart](../falco/notes/2026-10-27-follow-official-falco-quickstart.md), [2026-10-15-install-falco-first-event](../falco/notes/2026-10-15-install-falco-first-event.md), [2026-07-19-explore-falco-cli-rules-events-output](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md) _…and 3 more under `falco/` — browse the folder._
- **Docs** (4): [tuned-falco-rules-noise-reduction](../falco/docs/tuned-falco-rules-noise-reduction.md), [syscall-vs-tracepoint-rules](../falco/docs/syscall-vs-tracepoint-rules.md), [runtime-security-monitoring-integration](../falco/docs/runtime-security-monitoring-integration.md) _…and 1 more under `falco/` — browse the folder._
- **Scripts** (3): [tried-falco-k8s-deploy-alert-forwarding.sh](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [tried-falco-k8s-alert-forwarding.sh](../falco/scripts/tried-falco-k8s-alert-forwarding.sh), [deploy-falco-ruleset.sh](../falco/scripts/deploy-falco-ruleset.sh)
- **Configs** (4): [first-custom-rule-detect-shell-in-container.yaml](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [container-drift-detection.yaml](../falco/configs/container-drift-detection.yaml), [2026-10-03-minimal-runtime-config.yaml](../falco/configs/2026-10-03-minimal-runtime-config.yaml) _…and 1 more under `falco/` — browse the folder._
- **Snippets** (1): [tried-file-access-detector.go](../falco/snippets/tried-file-access-detector.go)
- **Templates** (4): [falco-custom-rules-library](../falco/templates/falco-custom-rules-library) _…and 3 more under `falco/` — browse the folder._
- **Manifests** (1): [falco-k8s-admission-control.yaml](../falco/manifests/falco-k8s-admission-control.yaml)
- **Notebooks** (2): [rule-engine-vs-ebpf-probes.ipynb](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [falco-event-output-formats.ipynb](../falco/notebooks/falco-event-output-formats.ipynb)


## Git · 10 files

- **primer:** [Git — quick primer](../git/notes/0000-primer-git.md)
- **Notes** (3): [2026-07-12-install-git-identity-first-commit](../git/notes/2026-07-12-install-git-identity-first-commit.md), [2026-07-04-git-branching-merge-confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md), [0000-primer-git](../git/notes/0000-primer-git.md)
- **Docs** (1): [how-i-wired-git-into-my-version-control-workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **Scripts** (4): [git-automation.sh](../git/scripts/git-automation.sh), [2026-08-24-first-repo-stage-log.sh](../git/scripts/2026-08-24-first-repo-stage-log.sh), [2026-07-12-bump-version.sh](../git/scripts/2026-07-12-bump-version.sh) _…and 1 more under `git/` — browse the folder._
- **Configs** (1): [config-strategy-layered-vs-conditional.yaml](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **Snippets** (1): [2026-07-04-git-rebase-vs-merge-conflict-patterns.sh](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)


## GitGuardian · 28 files

- **primer:** [GitGuardian — quick primer](../gitguardian/notes/0000-primer-gitguardian.md)
- **Notes** (6): [2026-10-27-quickstart-trip-ups](../gitguardian/notes/2026-10-27-quickstart-trip-ups.md), [2026-10-14-explore-interface](../gitguardian/notes/2026-10-14-explore-interface.md), [2026-06-14-first-secrets-scan-repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md) _…and 3 more under `gitguardian/` — browse the folder._
- **Docs** (4): [monorepo-ci-per-team-exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [gitguardian-secret-scanning-migration-patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [gitguardian-incident-response-workflow](../gitguardian/docs/gitguardian-incident-response-workflow.md) _…and 1 more under `gitguardian/` — browse the folder._
- **Scripts** (4): [pre-commit-hook-ggshield.sh](../gitguardian/scripts/pre-commit-hook-ggshield.sh), [gitguardian-api-integration.py](../gitguardian/scripts/gitguardian-api-integration.py), [gg-incident-response-pipeline.sh](../gitguardian/scripts/gg-incident-response-pipeline.sh) _…and 1 more under `gitguardian/` — browse the folder._
- **Configs** (3): [policy-configuration.yaml](../gitguardian/configs/policy-configuration.yaml), [monorepo-allowlists.yaml](../gitguardian/configs/monorepo-allowlists.yaml), [.ggshield.yaml](../gitguardian/configs/.ggshield.yaml)
- **Snippets** (2): [my-first-ggshield-commands.sh](../gitguardian/snippets/my-first-ggshield-commands.sh), [custom-policy-engine-ggshield.sh](../gitguardian/snippets/custom-policy-engine-ggshield.sh)
- **Templates** (8): [gitguardian-multi-repo-scanning-scaffold](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold) _…and 7 more under `gitguardian/` — browse the folder._
- **Notebooks** (1): [choosing-between-on-premise-and-cloud-modes.ipynb](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)


## GitHub Actions · 22 files

- **primer:** [GitHub Actions — quick primer](../github-actions/notes/0000-primer-github-actions.md)
- **Notes** (7): [2026-10-20-followed-quickstart](../github-actions/notes/2026-10-20-followed-quickstart.md), [2026-10-14-run-first-workflow](../github-actions/notes/2026-10-14-run-first-workflow.md), [2026-09-21-quickstart-tripped-me-up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) _…and 4 more under `github-actions/` — browse the folder._
- **Docs** (1): [how-i-wired-github-actions-into-my-ci-workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **Scripts** (1): [triage-latest-failed-run.sh](../github-actions/scripts/triage-latest-failed-run.sh)
- **Configs** (8): [sample-app-ci.yml](../github-actions/configs/sample-app-ci.yml), [reusable-deployment-workflow.yaml](../github-actions/configs/reusable-deployment-workflow.yaml), [2026-10-20-minimal-ci.yaml](../github-actions/configs/2026-10-20-minimal-ci.yaml) _…and 5 more under `github-actions/` — browse the folder._
- **Snippets** (3): [2026-10-14-trigger-first-workflow-gh.sh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh), [2026-08-26-first-workflow.yaml](../github-actions/snippets/2026-08-26-first-workflow.yaml), [2026-08-26-composite-action-input-reuse.yaml](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml)
- **Manifests** (2): [2026-08-04-what-is-github-actions.yaml](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [2026-08-04-pr-validation.yml](../github-actions/manifests/2026-08-04-pr-validation.yml)


## Gitleaks · 9 files

- **primer:** [Gitleaks — quick primer](../gitleaks/notes/0000-primer-gitleaks.md)
- **Notes** (3): [2026-10-07-quickstart-trip-ups](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [2026-09-19-first-secret-scan](../gitleaks/notes/2026-09-19-first-secret-scan.md), [0000-primer-gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **Docs** (1): [integrating-gitleaks-pre-commit-ci](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **Scripts** (3): [build-custom-gitleaks-ruleset.sh](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [2026-10-13-auditing-git-secrets.sh](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [2026-09-26-run-first-gitleaks-scan.sh](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **Configs** (2): [gitleaks-config.toml](../gitleaks/configs/gitleaks-config.toml), [2026-10-07-detection-rules.yaml](../gitleaks/configs/2026-10-07-detection-rules.yaml)


## Grafana · 11 files

- **primer:** [Grafana — quick primer](../grafana/notes/0000-primer-grafana.md)
- **Notes** (4): [2026-10-14-grafana-quickstart-trip-ups](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md), [2026-09-26-explore-grafana-dashboard-ui](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [2026-09-19-first-dashboard-browser](../grafana/notes/2026-09-19-first-dashboard-browser.md) _…and 1 more under `grafana/` — browse the folder._
- **Docs** (1): [grafana-alerting-routing-templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **Scripts** (1): [build-dashboard-provisioning.py](../grafana/scripts/build-dashboard-provisioning.py)
- **Configs** (3): [security-slo-dashboard.json](../grafana/configs/security-slo-dashboard.json), [2026-10-14-dashboard-provisioning.yaml](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [2026-09-19-first-datasource.yaml](../grafana/configs/2026-09-19-first-datasource.yaml)
- **Snippets** (1): [2026-10-14-first-grafana-datasource-query.py](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **Manifests** (1): [grafana-datasource-dashboard.yaml](../grafana/manifests/grafana-datasource-dashboard.yaml)


## Grype · 27 files

- **primer:** [Grype — quick primer](../grype/notes/0000-primer-grype.md)
- **Notes** (5): [2026-10-14-explore-vulnerability-database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [2026-06-08-first-grype-scan](../grype/notes/2026-06-08-first-grype-scan.md), [2026-06-04-grype-quickstart-trip-ups](../grype/notes/2026-06-04-grype-quickstart-trip-ups.md) _…and 2 more under `grype/` — browse the folder._
- **Docs** (3): [vulnerability-management-pipeline-integration](../grype/docs/vulnerability-management-pipeline-integration.md), [grype-vulnerability-reporting-migration-patterns](../grype/docs/grype-vulnerability-reporting-migration-patterns.md), [grype-syft-integration-guide](../grype/docs/grype-syft-integration-guide.md)
- **Scripts** (9): [vuln-diff-two-images.sh](../grype/scripts/vuln-diff-two-images.sh), [minimal-grype-scan.sh](../grype/scripts/minimal-grype-scan.sh), [grype-vuln-pipeline.sh](../grype/scripts/grype-vuln-pipeline.sh) _…and 6 more under `grype/` — browse the folder._
- **Configs** (2): [grype-filtering-configuration-template.yaml](../grype/configs/grype-filtering-configuration-template.yaml), [grype-ci-github-actions.yaml](../grype/configs/grype-ci-github-actions.yaml)
- **Snippets** (3): [my-first-grype-commands.sh](../grype/snippets/my-first-grype-commands.sh), [minimal-grype-scan.go](../grype/snippets/minimal-grype-scan.go), [2026-10-27-grype-filter-severity-formats.sh](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **Manifests** (2): [grype-sarif-reusable-workflow.yaml](../grype/manifests/grype-sarif-reusable-workflow.yaml), [grype-reusable-sarif-workflow.yaml](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **Notebooks** (2): [grype-sbom-output-explorer.ipynb](../grype/notebooks/grype-sbom-output-explorer.ipynb), [grype-db-vs-registry-sources.ipynb](../grype/notebooks/grype-db-vs-registry-sources.ipynb)
- **Dockerfiles** (1): [multi-stage-grype-scan.Dockerfile](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)


## Helm · 13 files

- **primer:** [Helm — quick primer](../helm/notes/0000-primer-helm.md)
- **Notes** (4): [2026-10-20-followed-quickstart](../helm/notes/2026-10-20-followed-quickstart.md), [2026-09-21-quickstart-tripped-me-up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [2026-07-19-explore-helm-charts-releases-values-repos](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md) _…and 1 more under `helm/` — browse the folder._
- **Docs** (1): [how-i-wired-helm-into-my-release-workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **Scripts** (1): [build-and-deploy-chart.sh](../helm/scripts/build-and-deploy-chart.sh)
- **Configs** (1): [values-file-vs-set-flags.yaml](../helm/configs/values-file-vs-set-flags.yaml)
- **Manifests** (2): [2026-09-21-minimal-service-chart.yaml](../helm/manifests/2026-09-21-minimal-service-chart.yaml), [2026-07-15-first-chart-values.yaml](../helm/manifests/2026-07-15-first-chart-values.yaml)
- **Charts** (4): [sample-app](../helm/charts/sample-app) _…and 3 more under `helm/` — browse the folder._


## Kubernetes · 20 files

- **primer:** [Kubernetes — quick primer](../kubernetes/notes/0000-primer-kubernetes.md)
- **Notes** (4): [2026-10-20-quickstart-followup](../kubernetes/notes/2026-10-20-quickstart-followup.md), [2026-10-14-cluster-resources](../kubernetes/notes/2026-10-14-cluster-resources.md), [2026-07-15-explore-kubernetes](../kubernetes/notes/2026-07-15-explore-kubernetes.md) _…and 1 more under `kubernetes/` — browse the folder._
- **Docs** (2): [rbac-design-patterns-for-multi-tenant-clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md), [cluster-workflow-wiring](../kubernetes/docs/cluster-workflow-wiring.md)
- **Scripts** (2): [cluster-health-check-and-conformance-validation.sh](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh), [2026-10-20-quickstart-repro.sh](../kubernetes/scripts/2026-10-20-quickstart-repro.sh)
- **Configs** (3): [namespace-strategy-environment-vs-team.yaml](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [2026-10-20-minimal-deployment.yaml](../kubernetes/configs/2026-10-20-minimal-deployment.yaml), [2026-10-14-minimal-namespace.yaml](../kubernetes/configs/2026-10-14-minimal-namespace.yaml)
- **Templates** (5): [cluster-bootstrap](../kubernetes/templates/cluster-bootstrap) _…and 4 more under `kubernetes/` — browse the folder._
- **Manifests** (4): [small-deployment-from-scratch.yaml](../kubernetes/manifests/small-deployment-from-scratch.yaml), [kustomize-overlays.yaml](../kubernetes/manifests/kustomize-overlays.yaml), [2026-09-10-first-pod.yaml](../kubernetes/manifests/2026-09-10-first-pod.yaml) _…and 1 more under `kubernetes/` — browse the folder._


## Kustomize · 17 files

- **primer:** [Kustomize — quick primer](../kustomize/notes/0000-primer-kustomize.md)
- **Notes** (3): [2026-09-21-kustomize-quickstart-tripped-me-up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md), [2026-07-08-install-kustomize-first-overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [0000-primer-kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **Docs** (1): [how-i-wired-kustomize-into-my-manifest-workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **Scripts** (2): [bases-vs-remote-resources.sh](../kustomize/scripts/bases-vs-remote-resources.sh), [2026-10-20-kustomize-tutorial.sh](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh)
- **Configs** (10): [small-overlay.yaml](../kustomize/configs/small-overlay.yaml), [environment-overlays](../kustomize/configs/environment-overlays), [2026-09-22-minimal-kustomization-with-overlay.yaml](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml) _…and 7 more under `kustomize/` — browse the folder._
- **Manifests** (1): [2026-09-21-kustomize-tutorial.yaml](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)


## Linux · 7 files

- **Notes** (3): [2026-10-02-explore-linux-environment](../linux/notes/2026-10-02-explore-linux-environment.md), [2026-08-06-linux-shell-scripting-tutorial-confusions](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md), [2026-07-21-install-linux-vm-terminal-first-commands](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md)
- **Docs** (1): [system-administration-runbook](../linux/docs/system-administration-runbook.md)
- **Scripts** (2): [health-check-and-rollback.sh](../linux/scripts/health-check-and-rollback.sh), [find-large-logs.sh](../linux/scripts/find-large-logs.sh)
- **Configs** (1): [2026-08-06-cron-job-configuration.ini](../linux/configs/2026-08-06-cron-job-configuration.ini)


## Nuclei · 5 files

- **primer:** [Nuclei — quick primer](../nuclei/notes/0000-primer-nuclei.md)
- **Notes** (3): [2026-10-15-nuclei-quickstart-trip-ups](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [2026-09-20-first-template-scan-attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md), [0000-primer-nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **Scripts** (1): [2026-10-15-first-nuclei-scan.sh](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **Configs** (1): [2026-10-15-minimal-scan-template.yaml](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)


## OPA / Gatekeeper · 35 files

- **primer:** [OPA/Gatekeeper — quick primer](../opa/notes/0000-primer-opa.md)
- **Notes** (5): [2026-10-27-opa-install-first-policy](../opa/notes/2026-10-27-opa-install-first-policy.md), [2026-10-24-install-opa-first-policy-eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [2026-06-15-opa-getting-started-trip-ups](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) _…and 2 more under `opa/` — browse the folder._
- **Docs** (4): [wired-opa-admission-control](../opa/docs/wired-opa-admission-control.md), [opa-policy-version-migration-patterns](../opa/docs/opa-policy-version-migration-patterns.md), [integrating-opa-with-policy-as-code-governance](../opa/docs/integrating-opa-with-policy-as-code-governance.md) _…and 1 more under `opa/` — browse the folder._
- **Scripts** (2): [how-i-test-policies-locally.sh](../opa/scripts/how-i-test-policies-locally.sh), [export-audit-results.sh](../opa/scripts/export-audit-results.sh)
- **Configs** (2): [tried-a-gatekeeper-constraint.yaml](../opa/configs/tried-a-gatekeeper-constraint.yaml), [opa-policy-configuration-template.yaml](../opa/configs/opa-policy-configuration-template.yaml)
- **Snippets** (8): [pod-input.json](../opa/snippets/pod-input.json), [my-first-opa-policy-eval.sh](../opa/snippets/my-first-opa-policy-eval.sh), [enforce-image-registry-constraints.rego](../opa/snippets/enforce-image-registry-constraints.rego) _…and 5 more under `opa/` — browse the folder._
- **Templates** (8): [gatekeeper-policy-library-scaffold](../opa/templates/gatekeeper-policy-library-scaffold) _…and 7 more under `opa/` — browse the folder._
- **Manifests** (5): [gatekeeper-production-deployment.yaml](../opa/manifests/gatekeeper-production-deployment.yaml), [gatekeeper-pod-security.yaml](../opa/manifests/gatekeeper-pod-security.yaml), [constraints.yaml](../opa/manifests/constraints.yaml) _…and 2 more under `opa/` — browse the folder._
- **Notebooks** (1): [rego-vs-builtin-policies.ipynb](../opa/notebooks/rego-vs-builtin-policies.ipynb)


## OpenTofu · 10 files

- **primer:** [OpenTofu — quick primer](../opentofu/notes/0000-primer-opentofu.md)
- **Notes** (4): [2026-10-20-follow-opentofu-test-quickstart](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [2026-09-21-follow-open-tofu-quickstart](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [2026-07-20-explore-open-tofu](../opentofu/notes/2026-07-20-explore-open-tofu.md) _…and 1 more under `opentofu/` — browse the folder._
- **Docs** (2): [open-tofu-vs-terraform-migration-decision-matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [how-i-wired-opentofu-into-my-iac-workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **Scripts** (1): [module-registry-publisher.sh](../opentofu/scripts/module-registry-publisher.sh)
- **Configs** (3): [2026-09-21-minimal-opentofu-config-with-vars.hcl](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [2026-09-10-minimal-opentofu-config.hcl](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl), [2026-07-20-first-open-tofu-config.hcl](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl)


## Prometheus · 7 files

- **primer:** [Prometheus — quick primer](../prometheus/notes/0000-primer-prometheus.md)
- **Notes** (5): [2026-10-25-followed-quickstart](../prometheus/notes/2026-10-25-followed-quickstart.md), [2026-10-14-observability-primer-dedup](../prometheus/notes/2026-10-14-observability-primer-dedup.md), [2026-10-14-first-query-log](../prometheus/notes/2026-10-14-first-query-log.md) _…and 2 more under `prometheus/` — browse the folder._
- **Scripts** (1): [2026-10-25-query-api-python.py](../prometheus/scripts/2026-10-25-query-api-python.py)
- **Snippets** (1): [2026-10-25-minimal-scrape-config.yaml](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)


## Semgrep · 25 files

- **primer:** [Semgrep — quick primer](../semgrep/notes/0000-primer-semgrep.md)
- **Notes** (3): [2026-05-26-install-semgrep-pitfalls](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [2026-05-25-install-semgrep](../semgrep/notes/2026-05-25-install-semgrep.md), [0000-primer-semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **Docs** (8): [semgrep-rules-migration-guide](../semgrep/docs/semgrep-rules-migration-guide.md), [semgrep-rule-writing-reference](../semgrep/docs/semgrep-rule-writing-reference.md), [semgrep-rule-performance-optimization](../semgrep/docs/semgrep-rule-performance-optimization.md) _…and 5 more under `semgrep/` — browse the folder._
- **Scripts** (3): [scan-python-codebase.sh](../semgrep/scripts/scan-python-codebase.sh), [detect-hardcoded-secrets.py](../semgrep/scripts/detect-hardcoded-secrets.py), [bulk-scan-helper.py](../semgrep/scripts/bulk-scan-helper.py)
- **Configs** (1): [multi-rule-pack.yaml](../semgrep/configs/multi-rule-pack.yaml)
- **Snippets** (2): [first-custom-rule.yaml](../semgrep/snippets/first-custom-rule.yaml), [catch-privileged-containers.yaml](../semgrep/snippets/catch-privileged-containers.yaml)
- **Manifests** (3): [semgrep-gitlab-ci.yaml](../semgrep/manifests/semgrep-gitlab-ci.yaml), [semgrep-ci-cd-pipeline.yaml](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [diff-aware-semgrep-ci.yaml](../semgrep/manifests/diff-aware-semgrep-ci.yaml)
- **Notebooks** (3): [semgrep-scan-vs-ci-comparison.ipynb](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [rule-matching-mode-comparison.ipynb](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [comparing-community-vs-custom-rules.ipynb](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)
- **Dockerfiles** (2): [custom-scanning-image.Dockerfile](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [ci-entrypoint.sh](../semgrep/dockerfiles/ci-entrypoint.sh)


## Snippets · 6 files

- **primer:** [Snippets — quick primer](../snippets/notes/0000-primer-snippets.md)
- **Notes** (2): [2026-10-19-snippets-quickstart-trip-ups](../snippets/notes/2026-10-19-snippets-quickstart-trip-ups.md), [0000-primer-snippets](../snippets/notes/0000-primer-snippets.md)
- **Configs** (2): [2026-10-19-shared-index-config.yaml](../snippets/configs/2026-10-19-shared-index-config.yaml), [2026-09-20-first-category.yaml](../snippets/configs/2026-09-20-first-category.yaml)
- **Snippets** (2): [2026-10-19-minimal-python-snippet.py](../snippets/snippets/2026-10-19-minimal-python-snippet.py), [2026-09-20-first-snippet.sh](../snippets/snippets/2026-09-20-first-snippet.sh)


## Snyk · 29 files

- **primer:** [Snyk — quick primer](../snyk/notes/0000-primer-snyk.md)
- **Notes** (6): [2026-10-27-snyk-quickstart-tripped](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [2026-10-07-explore-snyk-cli-commands](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [2026-06-14-first-vulnerability-scan](../snyk/notes/2026-06-14-first-vulnerability-scan.md) _…and 3 more under `snyk/` — browse the folder._
- **Docs** (4): [vulnerability-prioritization-reachability-fix-prs-license-compliance](../snyk/docs/vulnerability-prioritization-reachability-fix-prs-license-compliance.md), [snyk-security-policy-migration-patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [multi-project-ci-pipeline](../snyk/docs/multi-project-ci-pipeline.md) _…and 1 more under `snyk/` — browse the folder._
- **Scripts** (2): [snyk-vuln-scan-pipeline.sh](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [2026-10-20-first-snyk-test.sh](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **Configs** (3): [snyk-project-configuration-template.yaml](../snyk/configs/snyk-project-configuration-template.yaml), [snyk-dependency-patch-ignore.yaml](../snyk/configs/snyk-dependency-patch-ignore.yaml), [snyk-ci-github-actions.yaml](../snyk/configs/snyk-ci-github-actions.yaml)
- **Snippets** (1): [my-first-snyk-commands.sh](../snyk/snippets/my-first-snyk-commands.sh)
- **Templates** (10): [snyk-multilang-scan-scaffold](../snyk/templates/snyk-multilang-scan-scaffold) _…and 9 more under `snyk/` — browse the folder._
- **Manifests** (1): [snyk-github-actions-cicd-workflow.yaml](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **Notebooks** (1): [cli-vs-api-modes.ipynb](../snyk/notebooks/cli-vs-api-modes.ipynb)
- **Dockerfiles** (1): [custom-snyk-cli-air-gapped.Dockerfile](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)


## SonarQube · 7 files

- **primer:** [SonarQube — quick primer](../sonarqube/notes/0000-primer-sonarqube.md)
- **Notes** (3): [2026-09-21-follow-sonarqube-quickstart](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [2026-07-19-explore-sonarqube-quality-gates-profiles](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md), [0000-primer-sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **Scripts** (1): [2026-09-21-sonarqube-scan-setup.sh](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **Configs** (2): [minimal-project-quality-gate.yaml](../sonarqube/configs/minimal-project-quality-gate.yaml), [2026-09-21-minimal-quality-gate.yaml](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **Snippets** (1): [2026-07-16-first-sonarscanner-run.sh](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)


## Syft · 44 files

- **primer:** [Syft — quick primer](../syft/notes/0000-primer-syft.md)
- **Notes** (5): [2026-10-27-first-image-sbom](../syft/notes/2026-10-27-first-image-sbom.md), [2026-05-30-sbom-format-comparison](../syft/notes/2026-05-30-sbom-format-comparison.md), [2026-05-29-syft-quickstart-trip-ups](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) _…and 2 more under `syft/` — browse the folder._
- **Docs** (8): [syft-integration-reference](../syft/docs/syft-integration-reference.md), [syft-format-migration-guide](../syft/docs/syft-format-migration-guide.md), [sbom-output-formats-reference](../syft/docs/sbom-output-formats-reference.md) _…and 5 more under `syft/` — browse the folder._
- **Scripts** (5): [syft-sbom-generation.py](../syft/scripts/syft-sbom-generation.py), [sbom-vuln-pipeline.sh](../syft/scripts/sbom-vuln-pipeline.sh), [multi-image-sbom-pipeline.sh](../syft/scripts/multi-image-sbom-pipeline.sh) _…and 2 more under `syft/` — browse the folder._
- **Configs** (1): [.syft.yaml](../syft/configs/.syft.yaml)
- **Snippets** (3): [tried-sbom-formats.sh](../syft/snippets/tried-sbom-formats.sh), [2026-10-27-syft-cli-output-formats.sh](../syft/snippets/2026-10-27-syft-cli-output-formats.sh), [2026-10-14-first-sbom.sh](../syft/snippets/2026-10-14-first-sbom.sh)
- **Templates** (13): [syft-trivy-k8s-scan-scaffold](../syft/templates/syft-trivy-k8s-scan-scaffold), [sbom-pipeline-scaffold](../syft/templates/sbom-pipeline-scaffold) _…and 11 more under `syft/` — browse the folder._
- **Manifests** (4): [syft-remote-state-backend-deployment.yaml](../syft/manifests/syft-remote-state-backend-deployment.yaml), [syft-gha-sbom-oci-push-attestation.yaml](../syft/manifests/syft-gha-sbom-oci-push-attestation.yaml), [syft-gha-multi-arch-sbom-registry-auth.yaml](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml) _…and 1 more under `syft/` — browse the folder._
- **Notebooks** (4): [syft-format-comparison-patterns.ipynb](../syft/notebooks/syft-format-comparison-patterns.ipynb), [source-vs-library-multiarch.ipynb](../syft/notebooks/source-vs-library-multiarch.ipynb), [sbom-layer-package-analysis.ipynb](../syft/notebooks/sbom-layer-package-analysis.ipynb) _…and 1 more under `syft/` — browse the folder._
- **Dockerfiles** (1): [multi-stage-sbom.Dockerfile](../syft/dockerfiles/multi-stage-sbom.Dockerfile)


## Terrascan · 22 files

- **primer:** [Terrascan — quick primer](../terrascan/notes/0000-primer-terrascan.md)
- **Notes** (5): [2026-07-10-terrascan-getting-started-trip-ups](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [2026-06-29-terrascan-getting-started-trip-ups](../terrascan/notes/2026-06-29-terrascan-getting-started-trip-ups.md), [2026-06-19-install-terrascan-tiny-tf](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md) _…and 2 more under `terrascan/` — browse the folder._
- **Docs** (3): [terrascan-vs-checkov-terraform-iac-scanning](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [terrascan-scan-configuration-migration-patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md), [iac-pipeline-integration](../terrascan/docs/iac-pipeline-integration.md)
- **Scripts** (2): [tried-terrascan-ci-scan.sh](../terrascan/scripts/tried-terrascan-ci-scan.sh), [policy-as-code-workflow.sh](../terrascan/scripts/policy-as-code-workflow.sh)
- **Configs** (2): [tried-custom-s3-rule.yaml](../terrascan/configs/tried-custom-s3-rule.yaml), [terrascan-config-template.yaml](../terrascan/configs/terrascan-config-template.yaml)
- **Snippets** (2): [tiny-tf-with-findings.tf](../terrascan/snippets/tiny-tf-with-findings.tf), [insecure-terraform.tf](../terrascan/snippets/insecure-terraform.tf)
- **Templates** (6): [scanning-pipeline-scaffold](../terrascan/templates/scanning-pipeline-scaffold) _…and 5 more under `terrascan/` — browse the folder._
- **Manifests** (1): [terrascan-gha-ci-multi-iac.yaml](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **Notebooks** (1): [rego-vs-yaml-rule-authoring.ipynb](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)


## Tetragon · 11 files

- **primer:** [Tetragon — quick primer](../tetragon/notes/0000-primer-tetragon.md)
- **Notes** (3): [2026-08-06-tetragon-observability-tutorial](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md), [2026-06-23-install-tetragon-docker-first-events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [0000-primer-tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **Docs** (1): [runtime-security-workflow](../tetragon/docs/runtime-security-workflow.md)
- **Scripts** (3): [build-tetragon-policy.sh](../tetragon/scripts/build-tetragon-policy.sh), [build-tetragon-file-access-tracing-policy.sh](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [2026-08-05-tetragon-event-collection-pipeline.sh](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh)
- **Configs** (4): [tetragon-policy-config-for-k8s-runtime-monitoring.yaml](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [policy-approaches-comparison.yaml](../tetragon/configs/policy-approaches-comparison.yaml), [first-tracing-policy-exec-file.yaml](../tetragon/configs/first-tracing-policy-exec-file.yaml) _…and 1 more under `tetragon/` — browse the folder._


## tfsec · 6 files

- **primer:** [tfsec — quick primer](../tfsec/notes/0000-primer-tfsec.md)
- **Notes** (3): [2026-10-19-followed-tfsec-quickstart-what-tripped-me-up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [2026-09-20-first-tfsec-scan](../tfsec/notes/2026-09-20-first-tfsec-scan.md), [0000-primer-tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **Scripts** (1): [2026-10-19-ran-my-first-tfsec-scan.sh](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **Configs** (1): [2026-10-19-minimal-tfsec-scan-config.yaml](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **Snippets** (1): [enforce-s3-bucket-encryption.rego](../tfsec/snippets/enforce-s3-bucket-encryption.rego)


## Trivy · 40 files

- **primer:** [Trivy — quick primer](../trivy/notes/0000-primer-trivy.md)
- **Notes** (8): [scanning-performance-optimization](../trivy/notes/scanning-performance-optimization.md), [2026-10-19-trivy-first-image-scan](../trivy/notes/2026-10-19-trivy-first-image-scan.md), [2026-10-14-quickstart-trip-ups](../trivy/notes/2026-10-14-quickstart-trip-ups.md) _…and 5 more under `trivy/` — browse the folder._
- **Docs** (6): [trivy-integration-reference-container-scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [trivy-database-migration-guide](../trivy/docs/trivy-database-migration-guide.md), [sbom-scanning-reference-guide](../trivy/docs/sbom-scanning-reference-guide.md) _…and 3 more under `trivy/` — browse the folder._
- **Scripts** (6): [multi-target-scanner.sh](../trivy/scripts/multi-target-scanner.sh), [image-vuln-pipeline.sh](../trivy/scripts/image-vuln-pipeline.sh), [ignore-rules-pipeline.sh](../trivy/scripts/ignore-rules-pipeline.sh) _…and 3 more under `trivy/` — browse the folder._
- **Configs** (4): [trivy-scan-config.yaml](../trivy/configs/trivy-scan-config.yaml), [trivy-ci-gate.yml](../trivy/configs/trivy-ci-gate.yml), [2026-10-19-minimal-trivy-config.yaml](../trivy/configs/2026-10-19-minimal-trivy-config.yaml) _…and 1 more under `trivy/` — browse the folder._
- **Snippets** (1): [scan-docker-image.sh](../trivy/snippets/scan-docker-image.sh)
- **Templates** (10): [trivy-monorepo-scanner](../trivy/templates/trivy-monorepo-scanner), [trivy-k8s-workload-scanning](../trivy/templates/trivy-k8s-workload-scanning) _…and 8 more under `trivy/` — browse the folder._
- **Manifests** (2): [trivy-sarif-code-scanning.yaml](../trivy/manifests/trivy-sarif-code-scanning.yaml), [trivy-operator-deployment.yaml](../trivy/manifests/trivy-operator-deployment.yaml)
- **Notebooks** (2): [trivy-scan-mode-comparison.ipynb](../trivy/notebooks/trivy-scan-mode-comparison.ipynb), [trivy-sarif-output-processing.ipynb](../trivy/notebooks/trivy-sarif-output-processing.ipynb)
- **Dockerfiles** (1): [custom-policies.Dockerfile](../trivy/dockerfiles/custom-policies.Dockerfile)


## TruffleHog · 49 files

- **primer:** [TruffleHog — quick primer](../trufflehog/notes/0000-primer-trufflehog.md)
- **Notes** (4): [2026-07-27-explore-cli](../trufflehog/notes/2026-07-27-explore-cli.md), [2026-05-27-install-trufflehog](../trufflehog/notes/2026-05-27-install-trufflehog.md), [2026-05-27-following-trufflehog-quickstart](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md) _…and 1 more under `trufflehog/` — browse the folder._
- **Docs** (4): [trufflehog-secrets-database-migration-guide](../trufflehog/docs/trufflehog-secrets-database-migration-guide.md), [trufflehog-output-formats-json-sarif-csv](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [trufflehog-integration-reference-secret-detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md) _…and 1 more under `trufflehog/` — browse the folder._
- **Scripts** (3): [pre-commit-scan-pipeline.sh](../trufflehog/scripts/pre-commit-scan-pipeline.sh), [multi-repo-scan-pipeline.sh](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [analyze-trufflehog-results.py](../trufflehog/scripts/analyze-trufflehog-results.py)
- **Configs** (2): [trufflehog-custom-regex-config.yaml](../trufflehog/configs/trufflehog-custom-regex-config.yaml), [custom-detector-rules.yaml](../trufflehog/configs/custom-detector-rules.yaml)
- **Snippets** (3): [scan-github-repo-for-secrets.sh](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [fake-secrets-test.sh](../trufflehog/snippets/fake-secrets-test.sh), [2026-10-14-first-secret-scan.sh](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **Templates** (26): [trufflehog-ci-integration](../trufflehog/templates/trufflehog-ci-integration), [secret-scanning-pipeline](../trufflehog/templates/secret-scanning-pipeline), [multi-repo-secret-scan](../trufflehog/templates/multi-repo-secret-scan) _…and 23 more under `trufflehog/` — browse the folder._
- **Manifests** (2): [trufflehog-pr-secret-scan-reusable.yaml](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [trufflehog-cicd-pipeline.yaml](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **Notebooks** (3): [trufflehog-scan-modes-comparison.ipynb](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb), [detector-comparison-patterns.ipynb](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [analyzing-trufflehog-false-positives.ipynb](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb)
- **Dockerfiles** (2): [pre-commit-scanner.Dockerfile](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [pipeline-scanner.Dockerfile](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)


## HashiCorp Vault · 21 files

- **primer:** [HashiCorp Vault — quick primer](../vault/notes/0000-primer-vault.md)
- **Notes** (4): [2026-08-26-install-vault-first-command](../vault/notes/2026-08-26-install-vault-first-command.md), [2026-06-15-vault-getting-started-trip-ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md), [2026-06-05-install-vault-and-explore-cli](../vault/notes/2026-06-05-install-vault-and-explore-cli.md) _…and 1 more under `vault/` — browse the folder._
- **Docs** (3): [vault-secrets-engine-selection-guide](../vault/docs/vault-secrets-engine-selection-guide.md), [vault-agent-auto-auth-kubernetes](../vault/docs/vault-agent-auto-auth-kubernetes.md), [configuring-vault-dev-server](../vault/docs/configuring-vault-dev-server.md)
- **Scripts** (4): [vault-pki-workflow.sh](../vault/scripts/vault-pki-workflow.sh), [vault-kv-crud.sh](../vault/scripts/vault-kv-crud.sh), [vault-db-dynamic-secrets.sh](../vault/scripts/vault-db-dynamic-secrets.sh) _…and 1 more under `vault/` — browse the folder._
- **Configs** (3): [multi-environment-access-control.hcl](../vault/configs/multi-environment-access-control.hcl), [2026-09-04-aws-secrets-engine-policy.hcl](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [2026-06-26-dev-test-policies.hcl](../vault/configs/2026-06-26-dev-test-policies.hcl)
- **Snippets** (2): [vault-read-write.go](../vault/snippets/vault-read-write.go), [2026-08-30-first-vault-secret.sh](../vault/snippets/2026-08-30-first-vault-secret.sh)
- **Manifests** (2): [vault-sidecar-secrets-refresh.yaml](../vault/manifests/vault-sidecar-secrets-refresh.yaml), [vault-cluster-deployment.yaml](../vault/manifests/vault-cluster-deployment.yaml)
- **Notebooks** (2): [vault-secrets-backend-comparison-patterns.ipynb](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb), [static-vs-dynamic-secrets.ipynb](../vault/notebooks/static-vs-dynamic-secrets.ipynb)
- **Dockerfiles** (1): [custom-vault-image-with-plugins-tls.Dockerfile](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)


## OWASP ZAP · 31 files

- **primer:** [OWASP ZAP — quick primer](../zap/notes/0000-primer-zap.md)
- **Notes** (6): [2026-09-05-install-zap-first-baseline-scan](../zap/notes/2026-09-05-install-zap-first-baseline-scan.md), [2026-07-20-install-zap-baseline-scan](../zap/notes/2026-07-20-install-zap-baseline-scan.md), [2026-06-13-spider-scan-test-app](../zap/notes/2026-06-13-spider-scan-test-app.md) _…and 3 more under `zap/` — browse the folder._
- **Docs** (5): [zap-scan-configuration-migration-guide](../zap/docs/zap-scan-configuration-migration-guide.md), [zap-integration-reference](../zap/docs/zap-integration-reference.md), [zap-integration-patterns](../zap/docs/zap-integration-patterns.md) _…and 2 more under `zap/` — browse the folder._
- **Scripts** (3): [zap-dast-sarif-code-scanning.sh](../zap/scripts/zap-dast-sarif-code-scanning.sh), [zap-baseline-scan.sh](../zap/scripts/zap-baseline-scan.sh), [dast-workflow-from-scratch.sh](../zap/scripts/dast-workflow-from-scratch.sh)
- **Configs** (3): [zap-dast-github-actions-workflow.yaml](../zap/configs/zap-dast-github-actions-workflow.yaml), [zap-authenticated-scan-context.yaml](../zap/configs/zap-authenticated-scan-context.yaml), [ci-dast-automation-framework-plan.yaml](../zap/configs/ci-dast-automation-framework-plan.yaml)
- **Snippets** (4): [my-first-zap-spider-scan.sh](../zap/snippets/my-first-zap-spider-scan.sh), [my-first-zap-baseline-scan.sh](../zap/snippets/my-first-zap-baseline-scan.sh), [authenticated-scan-with-context.sh](../zap/snippets/authenticated-scan-with-context.sh) _…and 1 more under `zap/` — browse the folder._
- **Templates** (7): [zap-dast-integration-scaffold](../zap/templates/zap-dast-integration-scaffold) _…and 6 more under `zap/` — browse the folder._
- **Manifests** (1): [zap-cicd-pipeline.yaml](../zap/manifests/zap-cicd-pipeline.yaml)
- **Notebooks** (1): [scan-strategy-comparison-patterns.ipynb](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
- **Dockerfiles** (1): [custom-zap-automation.Dockerfile](../zap/dockerfiles/custom-zap-automation.Dockerfile)

