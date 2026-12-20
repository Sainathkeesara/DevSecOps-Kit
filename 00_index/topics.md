# Topics

> A map of what’s here. For a beginner-to-advanced reading order, see [learning-path.md](learning-path.md).

## ansible · 34 files

- **notes** (3): [roles vs tasks](../ansible/notes/roles-vs-tasks.md), [followed ansible quickstart what tripped me up](../ansible/notes/2026-08-25-followed-ansible-quickstart-what-tripped-me-up.md), [verify ansible cve 2026 33228 paths](../ansible/notes/2026-08-17-verify-ansible-cve-2026-33228-paths.md)
- **docs** (1): [wired ansible infrastructure workflow](../ansible/docs/wired-ansible-infrastructure-workflow.md)
- **scripts** (5): [first ad hoc command](../ansible/scripts/2026-10-27-first-ad-hoc-command.sh), [bootstrap target node](../ansible/scripts/bootstrap-target-node.sh), [bootstrap](../ansible/scripts/bootstrap.sh) — _…and 2 more under `ansible/`_
- **configs** (3): [small ansible project](../ansible/configs/small-ansible-project.yaml), [inventory groups host vars](../ansible/configs/2026-09-15-inventory-groups-host-vars.yaml), [terraform nginx integration](../ansible/configs/terraform-nginx-integration.yaml)
- **snippets** (1): [minimal ansible playbook package service](../ansible/snippets/2026-08-25-minimal-ansible-playbook-package-service.yaml)
- **templates** (21): [requirements](../ansible/templates/ansible-roles-staging-production/requirements.yml), [](../ansible/templates/ansible-roles-staging-production/.gitignore), [ansible](../ansible/templates/ansible-roles-staging-production/ansible.cfg) — _…and 18 more under `ansible/`_

## argocd · 28 files

- **primer:** [0000 primer argocd](../argocd/notes/0000-primer-argocd.md)
- **notes** (5): [verify readme layout](../argocd/notes/2026-07-31-verify-readme-layout.md), [install argocd first app](../argocd/notes/2026-07-06-install-argocd-first-app.md), [quickstart tripups](../argocd/notes/2026-08-12-quickstart-tripups.md) — _…and 2 more under `argocd/`_
- **docs** (3): [multi environment gitops delivery](../argocd/docs/multi-environment-gitops-delivery.md), [helm kustomize composition](../argocd/docs/helm-kustomize-composition.md), [gitops workflow wiring](../argocd/docs/gitops-workflow-wiring.md)
- **scripts** (1): [argocd api automation](../argocd/scripts/argocd-api-automation.sh)
- **configs** (2): [private repo credentials rbac](../argocd/configs/2026-08-17-private-repo-credentials-rbac.yaml), [values dev](../argocd/configs/2026-09-20-values-dev.yaml)
- **templates** (11): [README](../argocd/templates/app-of-apps-multienv/README.md), [Chart](../argocd/templates/app-of-apps-multienv/services/frontend/Chart.yaml), [values](../argocd/templates/app-of-apps-multienv/services/frontend/values.yaml) — _…and 8 more under `argocd/`_
- **manifests** (5): [sample app application](../argocd/manifests/2026-07-06-sample-app-application.yaml), [application set with matrix generator](../argocd/manifests/application-set-with-matrix-generator.yaml), [gitops sync sample web app](../argocd/manifests/2026-08-12-gitops-sync-sample-web-app.yaml) — _…and 2 more under `argocd/`_

## checkov · 47 files

- **primer:** [0000 primer checkov](../checkov/notes/0000-primer-checkov.md)
- **notes** (3): [checkov quickstart trip ups](../checkov/notes/2026-05-27-checkov-quickstart-trip-ups.md), [cli vs sdk comparison](../checkov/notes/2026-05-26-cli-vs-sdk-comparison.md), [scan terraform plan](../checkov/notes/2026-05-25-scan-terraform-plan.md)
- **docs** (6): [checkov v3 migration guide](../checkov/docs/checkov-v3-migration-guide.md), [checkov ai infrastructure checks](../checkov/docs/checkov-ai-infrastructure-checks.md), [checkov integration patterns](../checkov/docs/checkov-integration-patterns.md) — _…and 3 more under `checkov/`_
- **scripts** (4): [deep terraform plan scan](../checkov/scripts/deep-terraform-plan-scan.sh), [validate policies](../checkov/scripts/validate-policies.sh), [checkov health check and rollback](../checkov/scripts/checkov-health-check-and-rollback.sh) — _…and 1 more under `checkov/`_
- **configs** (4): [checkov ci config](../checkov/configs/checkov-ci-config.yaml), [platform config](../checkov/configs/platform-config.yaml), [checkov skip severity config](../checkov/configs/checkov-skip-severity-config.yaml) — _…and 1 more under `checkov/`_
- **snippets** (4): [scan kubernetes](../checkov/snippets/scan-kubernetes.sh), [scan a terraform file](../checkov/snippets/scan-a-terraform-file.py), [scan terraform dir](../checkov/snippets/scan-terraform-dir.py) — _…and 1 more under `checkov/`_
- **templates** (16): [example caller workflow](../checkov/templates/multi-repo-drift-auto-pr-remediation/example-caller-workflow.yml), [README](../checkov/templates/multi-repo-drift-auto-pr-remediation/README.md), [repositories](../checkov/templates/multi-repo-drift-auto-pr-remediation/repositories.yaml) — _…and 13 more under `checkov/`_
- **manifests** (3): [checkov sarif pr blocking](../checkov/manifests/checkov-sarif-pr-blocking.yaml), [checkov gitlab ci multi cloud drift](../checkov/manifests/checkov-gitlab-ci-multi-cloud-drift.yaml), [layered checkov ci pr gate deep scan merge block](../checkov/manifests/layered-checkov-ci-pr-gate-deep-scan-merge-block.yaml)
- **notebooks** (4): [compare static vs plan scanning](../checkov/notebooks/compare-static-vs-plan-scanning.ipynb), [compare cross module scanning limitations](../checkov/notebooks/compare-cross-module-scanning-limitations.ipynb), [compare custom policy expressiveness](../checkov/notebooks/compare-custom-policy-expressiveness.ipynb) — _…and 1 more under `checkov/`_
- **policies** (2): [no public s3 buckets](../checkov/policies/no-public-s3-buckets/no_public_s3_buckets.yaml), [no public bucket](../checkov/policies/ckv2-no-public-bucket/no_public_bucket.yaml)

## codeql · 32 files

- **primer:** [0000 primer codeql](../codeql/notes/0000-primer-codeql.md)
- **notes** (4): [codeql datalog gotchas](../codeql/notes/2026-06-14-codeql-datalog-gotchas.md), [install codeql first query](../codeql/notes/2026-08-26-install-codeql-first-query.md), [install codeql first analysis](../codeql/notes/2026-06-05-install-codeql-first-analysis.md) — _…and 1 more under `codeql/`_
- **docs** (4): [query writing patterns dataflow javascript typescript](../codeql/docs/query-writing-patterns-dataflow-javascript-typescript.md), [codeql integration reference](../codeql/docs/codeql-integration-reference.md), [codeql database migration guide](../codeql/docs/codeql-database-migration-guide.md) — _…and 1 more under `codeql/`_
- **scripts** (2): [first codeql analysis](../codeql/scripts/first-codeql-analysis.sh), [codeql security issue detector](../codeql/scripts/codeql-security-issue-detector.py)
- **configs** (2): [first codeql analysis](../codeql/configs/first-codeql-analysis.yml), [codeql analysis workflow](../codeql/configs/codeql-analysis-workflow.yaml)
- **snippets** (6): [hardcoded secrets](../codeql/snippets/2026-10-27-hardcoded-secrets.ql), [first codeql query](../codeql/snippets/2026-09-24-first-codeql-query.py), [find hardcoded creds](../codeql/snippets/find-hardcoded-creds.ql) — _…and 3 more under `codeql/`_
- **templates** (7): [qlpack](../codeql/templates/custom-query-pack-ci-harness/qlpack.yml), [README](../codeql/templates/custom-query-pack-ci-harness/README.md), [hardcoded credential check](../codeql/templates/custom-query-pack-ci-harness/queries/hardcoded-credential-check.ql) — _…and 4 more under `codeql/`_
- **manifests** (3): [multi language codeql analysis](../codeql/manifests/multi-language-codeql-analysis.yaml), [codeql multi language scan](../codeql/manifests/codeql-multi-language-scan.yaml), [codeql cicd pipeline](../codeql/manifests/codeql-cicd-pipeline.yaml)
- **dockerfiles** (1): [custom codeql analysis image](../codeql/dockerfiles/custom-codeql-analysis-image.Dockerfile)
- **notebooks** (2): [codeql query comparison patterns](../codeql/notebooks/codeql-query-comparison-patterns.ipynb), [compare cli vs actions scan modes](../codeql/notebooks/compare-cli-vs-actions-scan-modes.ipynb)

## cosign · 20 files

- **primer:** [0000 primer cosign](../cosign/notes/0000-primer-cosign.md)
- **notes** (4): [install cosign generate first keypair](../cosign/notes/2026-06-14-install-cosign-generate-first-keypair.md), [cosign getting started trip ups](../cosign/notes/2026-06-22-cosign-getting-started-trip-ups.md), [install cosign sign first image](../cosign/notes/2026-06-13-install-cosign-sign-first-image.md) — _…and 1 more under `cosign/`_
- **docs** (4): [keyless signing patterns](../cosign/docs/keyless-signing-patterns.md), [container signing pipeline](../cosign/docs/container-signing-pipeline.md), [cosign verification patterns](../cosign/docs/cosign-verification-patterns.md) — _…and 1 more under `cosign/`_
- **scripts** (3): [verify signed image](../cosign/scripts/verify-signed-image.sh), [minimal sign verify](../cosign/scripts/minimal-sign-verify.sh), [cosign key management workflow](../cosign/scripts/cosign-key-management-workflow.sh)
- **configs** (2): [keyless signing github actions](../cosign/configs/keyless-signing-github-actions.yaml), [cosign signature configuration](../cosign/configs/cosign-signature-configuration.yaml)
- **snippets** (1): [first cosign sign verify image](../cosign/snippets/first-cosign-sign-verify-image.sh)
- **manifests** (2): [keyless oidc ci](../cosign/manifests/2026-07-10-keyless-oidc-ci.yaml), [signed container build oidc](../cosign/manifests/signed-container-build-oidc.yaml)
- **dockerfiles** (2): [entrypoint](../cosign/dockerfiles/entrypoint.sh), [custom cosign image](../cosign/dockerfiles/custom-cosign-image.Dockerfile)
- **notebooks** (1): [key based vs keyless signing](../cosign/notebooks/key-based-vs-keyless-signing.ipynb)

## defectdojo · 19 files

- **primer:** [0000 primer defectdojo](../defectdojo/notes/0000-primer-defectdojo.md)
- **notes** (3): [explore defectdojo ui](../defectdojo/notes/2026-08-04-explore-defectdojo-ui.md), [followed defectdojo quickstart what tripped me up](../defectdojo/notes/2026-10-19-followed-defectdojo-quickstart-what-tripped-me-up.md), [quickstart tripups](../defectdojo/notes/2026-09-21-quickstart-tripups.md)
- **docs** (2): [how i wired defectdojo into my triage workflow](../defectdojo/docs/how-i-wired-defectdojo-into-my-triage-workflow.md), [defectdojo scan tool ingestion end to end](../defectdojo/docs/defectdojo-scan-tool-ingestion-end-to-end.md)
- **scripts** (3): [product scan import](../defectdojo/scripts/product-scan-import.py), [product engagement setup](../defectdojo/scripts/product-engagement-setup.py), [defectdojo tutorial check](../defectdojo/scripts/2026-09-20-defectdojo-tutorial-check.sh)
- **configs** (2): [vulnerability scanner setup](../defectdojo/configs/2026-09-21-vulnerability-scanner-setup.yaml), [api vs ui ingestion](../defectdojo/configs/api-vs-ui-ingestion.yaml)
- **snippets** (2): [minimal product setup api](../defectdojo/snippets/2026-10-19-minimal-product-setup-api.py), [install defectdojo first scan report](../defectdojo/snippets/install-defectdojo-first-scan-report.sh)
- **templates** (6): [docker compose](../defectdojo/templates/defectdojo-scan-ingestion-starter/docker-compose.yaml), [.env](../defectdojo/templates/defectdojo-scan-ingestion-starter/.env.example), [README](../defectdojo/templates/defectdojo-scan-ingestion-starter/README.md) — _…and 3 more under `defectdojo/`_

## dependabot · 19 files

- **primer:** [0000 primer dependabot](../dependabot/notes/0000-primer-dependabot.md)
- **notes** (6): [enabling dependabot alerts security updates](../dependabot/notes/2026-07-21-enabling-dependabot-alerts-security-updates.md), [dependabot alerts security updates](../dependabot/notes/dependabot-alerts-security-updates.md), [first time dependabot setup](../dependabot/notes/2026-06-22-first-time-dependabot-setup.md) — _…and 3 more under `dependabot/`_
- **docs** (4): [dependabot version control workflow integration](../dependabot/docs/dependabot-version-control-workflow-integration.md), [wired dependabot version control workflow](../dependabot/docs/wired-dependabot-version-control-workflow.md), [dependabot security alert migration patterns](../dependabot/docs/dependabot-security-alert-migration-patterns.md) — _…and 1 more under `dependabot/`_
- **scripts** (2): [dependabot alert triage](../dependabot/scripts/2026-08-04-dependabot-alert-triage.py), [dependabot alert aggregation](../dependabot/scripts/dependabot-alert-aggregation.py)
- **configs** (5): [python project version update](../dependabot/configs/2026-07-18-python-project-version-update.yaml), [npm version strategy](../dependabot/configs/2026-07-10-npm-version-strategy.yaml), [dependabot configuration template](../dependabot/configs/dependabot-configuration-template.yaml) — _…and 2 more under `dependabot/`_
- **notebooks** (1): [auto merge vs manual review](../dependabot/notebooks/auto-merge-vs-manual-review.ipynb)

## docker · 19 files

- **primer:** [0000 primer docker](../docker/notes/0000-primer-docker.md)
- **notes** (1): [explore docker cli](../docker/notes/2026-07-12-explore-docker-cli.md)
- **docs** (2): [dockerfile optimization patterns](../docker/docs/dockerfile-optimization-patterns.md), [cicd end to end](../docker/docs/cicd-end-to-end.md)
- **scripts** (3): [reusable build](../docker/scripts/reusable-build.sh), [build multi service compose app](../docker/scripts/build-multi-service-compose-app.sh), [custom network volume mounts](../docker/scripts/2026-07-18-custom-network-volume-mounts.sh)
- **configs** (1): [docker compose dev environment](../docker/configs/docker-compose-dev-environment.yaml)
- **templates** (7): [.env](../docker/templates/multi-service-setup/.env.example), [README](../docker/templates/multi-service-setup/README.md), [compose](../docker/templates/multi-service-setup/compose.yaml) — _…and 4 more under `docker/`_
- **manifests** (1): [docker compose production](../docker/manifests/docker-compose-production.yaml)
- **dockerfiles** (3): [first custom docker image](../docker/dockerfiles/2026-07-12-first-custom-docker-image.Dockerfile), [small app](../docker/dockerfiles/small-app.Dockerfile), [first custom image](../docker/dockerfiles/2026-07-10-first-custom-image.Dockerfile)

## falco · 25 files

- **primer:** [0000 primer falco](../falco/notes/0000-primer-falco.md)
- **notes** (5): [explore falco cli rules events output](../falco/notes/2026-07-19-explore-falco-cli-rules-events-output.md), [install falco first detection](../falco/notes/2026-06-10-install-falco-first-detection.md), [follow official falco quickstart](../falco/notes/2026-10-27-follow-official-falco-quickstart.md) — _…and 2 more under `falco/`_
- **docs** (4): [runtime security monitoring integration](../falco/docs/runtime-security-monitoring-integration.md), [tuned falco rules noise reduction](../falco/docs/tuned-falco-rules-noise-reduction.md), [rule optimization priority filtering](../falco/docs/rule-optimization-priority-filtering.md) — _…and 1 more under `falco/`_
- **scripts** (3): [deploy falco ruleset](../falco/scripts/deploy-falco-ruleset.sh), [tried falco k8s deploy alert forwarding](../falco/scripts/tried-falco-k8s-deploy-alert-forwarding.sh), [tried falco k8s alert forwarding](../falco/scripts/tried-falco-k8s-alert-forwarding.sh)
- **configs** (4): [first custom rule detect shell in container](../falco/configs/first-custom-rule-detect-shell-in-container.yaml), [container drift detection](../falco/configs/container-drift-detection.yaml), [first custom rule detect shell in container](../falco/configs/2026-06-10-first-custom-rule-detect-shell-in-container.yaml) — _…and 1 more under `falco/`_
- **snippets** (1): [tried file access detector](../falco/snippets/tried-file-access-detector.go)
- **templates** (4): [README](../falco/templates/falco-custom-rules-library/README.md), [custom rules](../falco/templates/falco-custom-rules-library/rules/custom-rules.yaml), [override example](../falco/templates/falco-custom-rules-library/examples/override-example.yaml) — _…and 1 more under `falco/`_
- **manifests** (1): [falco k8s admission control](../falco/manifests/falco-k8s-admission-control.yaml)
- **notebooks** (2): [rule engine vs ebpf probes](../falco/notebooks/rule-engine-vs-ebpf-probes.ipynb), [falco event output formats](../falco/notebooks/falco-event-output-formats.ipynb)

## git · 10 files

- **primer:** [0000 primer git](../git/notes/0000-primer-git.md)
- **notes** (2): [install git identity first commit](../git/notes/2026-07-12-install-git-identity-first-commit.md), [git branching merge confusions](../git/notes/2026-07-04-git-branching-merge-confusions.md)
- **docs** (1): [how i wired git into my version control workflow](../git/docs/how-i-wired-git-into-my-version-control-workflow.md)
- **scripts** (4): [bump version](../git/scripts/2026-07-12-bump-version.sh), [first repo stage log](../git/scripts/2026-08-24-first-repo-stage-log.sh), [local ci simulation](../git/scripts/2026-07-10-local-ci-simulation.sh) — _…and 1 more under `git/`_
- **configs** (1): [config strategy layered vs conditional](../git/configs/config-strategy-layered-vs-conditional.yaml)
- **snippets** (1): [git rebase vs merge conflict patterns](../git/snippets/2026-07-04-git-rebase-vs-merge-conflict-patterns.sh)

## gitguardian · 28 files

- **primer:** [0000 primer gitguardian](../gitguardian/notes/0000-primer-gitguardian.md)
- **notes** (5): [first secrets scan repo](../gitguardian/notes/2026-06-14-first-secrets-scan-repo.md), [first ggshield scan](../gitguardian/notes/2026-06-07-first-ggshield-scan.md), [ggshield quickstart trip ups](../gitguardian/notes/2026-06-13-ggshield-quickstart-trip-ups.md) — _…and 2 more under `gitguardian/`_
- **docs** (4): [gitguardian secret scanning migration patterns](../gitguardian/docs/gitguardian-secret-scanning-migration-patterns.md), [monorepo ci per team exclusions](../gitguardian/docs/monorepo-ci-per-team-exclusions.md), [gitguardian incident response workflow](../gitguardian/docs/gitguardian-incident-response-workflow.md) — _…and 1 more under `gitguardian/`_
- **scripts** (4): [first ggshield scan](../gitguardian/scripts/2026-10-20-first-ggshield-scan.sh), [gitguardian api integration](../gitguardian/scripts/gitguardian-api-integration.py), [pre commit hook ggshield](../gitguardian/scripts/pre-commit-hook-ggshield.sh) — _…and 1 more under `gitguardian/`_
- **configs** (3): [monorepo allowlists](../gitguardian/configs/monorepo-allowlists.yaml), [policy configuration](../gitguardian/configs/policy-configuration.yaml), [.ggshield](../gitguardian/configs/.ggshield.yaml)
- **snippets** (2): [custom policy engine ggshield](../gitguardian/snippets/custom-policy-engine-ggshield.sh), [my first ggshield commands](../gitguardian/snippets/my-first-ggshield-commands.sh)
- **templates** (8): [](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/.gitignore), [ggshield](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/ggshield.yaml), [Makefile](../gitguardian/templates/gitguardian-multi-repo-scanning-scaffold/Makefile) — _…and 5 more under `gitguardian/`_
- **notebooks** (1): [choosing between on premise and cloud modes](../gitguardian/notebooks/choosing-between-on-premise-and-cloud-modes.ipynb)

## github-actions · 22 files

- **primer:** [0000 primer github actions](../github-actions/notes/0000-primer-github-actions.md)
- **notes** (6): [run first workflow](../github-actions/notes/2026-10-14-run-first-workflow.md), [explore github actions](../github-actions/notes/2026-07-14-explore-github-actions.md), [quickstart tripped me up](../github-actions/notes/2026-09-21-quickstart-tripped-me-up.md) — _…and 3 more under `github-actions/`_
- **docs** (1): [how i wired github actions into my ci workflow](../github-actions/docs/how-i-wired-github-actions-into-my-ci-workflow.md)
- **scripts** (1): [triage latest failed run](../github-actions/scripts/triage-latest-failed-run.sh)
- **configs** (8): [first github actions workflow](../github-actions/configs/2026-07-14-first-github-actions-workflow.yaml), [first scheduled workflow](../github-actions/configs/2026-10-14-first-scheduled-workflow.yaml), [sample app ci](../github-actions/configs/sample-app-ci.yml) — _…and 5 more under `github-actions/`_
- **snippets** (3): [first workflow](../github-actions/snippets/2026-08-26-first-workflow.yaml), [composite action input reuse](../github-actions/snippets/2026-08-26-composite-action-input-reuse.yaml), [trigger first workflow gh](../github-actions/snippets/2026-10-14-trigger-first-workflow-gh.sh)
- **manifests** (2): [what is github actions](../github-actions/manifests/2026-08-04-what-is-github-actions.yaml), [pr validation](../github-actions/manifests/2026-08-04-pr-validation.yml)

## gitleaks · 9 files

- **primer:** [0000 primer gitleaks](../gitleaks/notes/0000-primer-gitleaks.md)
- **notes** (2): [quickstart trip ups](../gitleaks/notes/2026-10-07-quickstart-trip-ups.md), [first secret scan](../gitleaks/notes/2026-09-19-first-secret-scan.md)
- **docs** (1): [integrating gitleaks pre commit ci](../gitleaks/docs/integrating-gitleaks-pre-commit-ci.md)
- **scripts** (3): [auditing git secrets](../gitleaks/scripts/2026-10-13-auditing-git-secrets.sh), [build custom gitleaks ruleset](../gitleaks/scripts/build-custom-gitleaks-ruleset.sh), [run first gitleaks scan](../gitleaks/scripts/2026-09-26-run-first-gitleaks-scan.sh)
- **configs** (2): [gitleaks config](../gitleaks/configs/gitleaks-config.toml), [detection rules](../gitleaks/configs/2026-10-07-detection-rules.yaml)

## grafana · 11 files

- **primer:** [0000 primer grafana](../grafana/notes/0000-primer-grafana.md)
- **notes** (3): [explore grafana dashboard ui](../grafana/notes/2026-09-26-explore-grafana-dashboard-ui.md), [first dashboard browser](../grafana/notes/2026-09-19-first-dashboard-browser.md), [grafana quickstart trip ups](../grafana/notes/2026-10-14-grafana-quickstart-trip-ups.md)
- **docs** (1): [grafana alerting routing templates](../grafana/docs/grafana-alerting-routing-templates.md)
- **scripts** (1): [build dashboard provisioning](../grafana/scripts/build-dashboard-provisioning.py)
- **configs** (3): [dashboard provisioning](../grafana/configs/2026-10-14-dashboard-provisioning.yaml), [security slo dashboard](../grafana/configs/security-slo-dashboard.json), [first datasource](../grafana/configs/2026-09-19-first-datasource.yaml)
- **snippets** (1): [first grafana datasource query](../grafana/snippets/2026-10-14-first-grafana-datasource-query.py)
- **manifests** (1): [grafana datasource dashboard](../grafana/manifests/grafana-datasource-dashboard.yaml)

## grype · 27 files

- **primer:** [0000 primer grype](../grype/notes/0000-primer-grype.md)
- **notes** (4): [explore vulnerability database](../grype/notes/2026-10-14-explore-vulnerability-database.md), [first grype scan](../grype/notes/2026-06-08-first-grype-scan.md), [install grype](../grype/notes/2026-05-31-install-grype.md) — _…and 1 more under `grype/`_
- **docs** (3): [vulnerability management pipeline integration](../grype/docs/vulnerability-management-pipeline-integration.md), [grype syft integration guide](../grype/docs/grype-syft-integration-guide.md), [grype vulnerability reporting migration patterns](../grype/docs/grype-vulnerability-reporting-migration-patterns.md)
- **scripts** (9): [grype scan pipeline end to end](../grype/scripts/grype-scan-pipeline-end-to-end.sh), [grype scan from scratch](../grype/scripts/grype-scan-from-scratch.sh), [grype pipeline ci scan](../grype/scripts/grype-pipeline-ci-scan.sh) — _…and 6 more under `grype/`_
- **configs** (2): [grype filtering configuration template](../grype/configs/grype-filtering-configuration-template.yaml), [grype ci github actions](../grype/configs/grype-ci-github-actions.yaml)
- **snippets** (3): [minimal grype scan](../grype/snippets/minimal-grype-scan.go), [my first grype commands](../grype/snippets/my-first-grype-commands.sh), [grype filter severity formats](../grype/snippets/2026-10-27-grype-filter-severity-formats.sh)
- **manifests** (2): [grype sarif reusable workflow](../grype/manifests/grype-sarif-reusable-workflow.yaml), [grype reusable sarif workflow](../grype/manifests/grype-reusable-sarif-workflow.yaml)
- **dockerfiles** (1): [multi stage grype scan](../grype/dockerfiles/multi-stage-grype-scan.Dockerfile)
- **notebooks** (2): [grype db vs registry sources](../grype/notebooks/grype-db-vs-registry-sources.ipynb), [grype sbom output explorer](../grype/notebooks/grype-sbom-output-explorer.ipynb)

## helm · 13 files

- **primer:** [0000 primer helm](../helm/notes/0000-primer-helm.md)
- **notes** (3): [quickstart tripped me up](../helm/notes/2026-09-21-quickstart-tripped-me-up.md), [followed quickstart](../helm/notes/2026-10-20-followed-quickstart.md), [explore helm charts releases values repos](../helm/notes/2026-07-19-explore-helm-charts-releases-values-repos.md)
- **docs** (1): [how i wired helm into my release workflow](../helm/docs/how-i-wired-helm-into-my-release-workflow.md)
- **scripts** (1): [build and deploy chart](../helm/scripts/build-and-deploy-chart.sh)
- **configs** (1): [values file vs set flags](../helm/configs/values-file-vs-set-flags.yaml)
- **manifests** (2): [first chart values](../helm/manifests/2026-07-15-first-chart-values.yaml), [minimal service chart](../helm/manifests/2026-09-21-minimal-service-chart.yaml)
- **charts** (4): [values prod](../helm/charts/sample-app/values-prod.yaml), [values dev](../helm/charts/sample-app/values-dev.yaml), [Chart](../helm/charts/sample-app/Chart.yaml) — _…and 1 more under `helm/`_

## kubernetes · 20 files

- **primer:** [0000 primer kubernetes](../kubernetes/notes/0000-primer-kubernetes.md)
- **notes** (3): [explore kubernetes](../kubernetes/notes/2026-07-15-explore-kubernetes.md), [quickstart followup](../kubernetes/notes/2026-10-20-quickstart-followup.md), [cluster resources](../kubernetes/notes/2026-10-14-cluster-resources.md)
- **docs** (2): [cluster workflow wiring](../kubernetes/docs/cluster-workflow-wiring.md), [rbac design patterns for multi tenant clusters](../kubernetes/docs/rbac-design-patterns-for-multi-tenant-clusters.md)
- **scripts** (2): [quickstart repro](../kubernetes/scripts/2026-10-20-quickstart-repro.sh), [cluster health check and conformance validation](../kubernetes/scripts/cluster-health-check-and-conformance-validation.sh)
- **configs** (3): [minimal namespace](../kubernetes/configs/2026-10-14-minimal-namespace.yaml), [namespace strategy environment vs team](../kubernetes/configs/namespace-strategy-environment-vs-team.yaml), [minimal deployment](../kubernetes/configs/2026-10-20-minimal-deployment.yaml)
- **templates** (5): [README](../kubernetes/templates/cluster-bootstrap/README.md), [cert manager bootstrap](../kubernetes/templates/cluster-bootstrap/cert-manager/cert-manager-bootstrap.yaml), [storage class](../kubernetes/templates/cluster-bootstrap/csi/storage-class.yaml) — _…and 2 more under `kubernetes/`_
- **manifests** (4): [first pod service](../kubernetes/manifests/2026-07-15-first-pod-service.yaml), [kustomize overlays](../kubernetes/manifests/kustomize-overlays.yaml), [first pod](../kubernetes/manifests/2026-09-10-first-pod.yaml) — _…and 1 more under `kubernetes/`_

## kustomize · 17 files

- **primer:** [0000 primer kustomize](../kustomize/notes/0000-primer-kustomize.md)
- **notes** (2): [install kustomize first overlay](../kustomize/notes/2026-07-08-install-kustomize-first-overlay.md), [kustomize quickstart tripped me up](../kustomize/notes/2026-09-21-kustomize-quickstart-tripped-me-up.md)
- **docs** (1): [how i wired kustomize into my manifest workflow](../kustomize/docs/how-i-wired-kustomize-into-my-manifest-workflow.md)
- **scripts** (2): [kustomize tutorial](../kustomize/scripts/2026-10-20-kustomize-tutorial.sh), [bases vs remote resources](../kustomize/scripts/bases-vs-remote-resources.sh)
- **configs** (10): [minimal kustomization with overlay](../kustomize/configs/2026-09-22-minimal-kustomization-with-overlay.yaml), [minimal kustomization](../kustomize/configs/2026-07-08-minimal-kustomization.yaml), [small overlay](../kustomize/configs/small-overlay.yaml) — _…and 7 more under `kustomize/`_
- **manifests** (1): [kustomize tutorial](../kustomize/manifests/2026-09-21-kustomize-tutorial.yaml)

## linux · 7 files

- **notes** (3): [explore linux environment](../linux/notes/2026-10-02-explore-linux-environment.md), [install linux vm terminal first commands](../linux/notes/2026-07-21-install-linux-vm-terminal-first-commands.md), [linux shell scripting tutorial confusions](../linux/notes/2026-08-06-linux-shell-scripting-tutorial-confusions.md)
- **docs** (1): [system administration runbook](../linux/docs/system-administration-runbook.md)
- **scripts** (2): [health check and rollback](../linux/scripts/health-check-and-rollback.sh), [find large logs](../linux/scripts/find-large-logs.sh)
- **configs** (1): [cron job configuration](../linux/configs/2026-08-06-cron-job-configuration.ini)

## nuclei · 5 files

- **primer:** [0000 primer nuclei](../nuclei/notes/0000-primer-nuclei.md)
- **notes** (2): [nuclei quickstart trip ups](../nuclei/notes/2026-10-15-nuclei-quickstart-trip-ups.md), [first template scan attempt](../nuclei/notes/2026-09-20-first-template-scan-attempt.md)
- **scripts** (1): [first nuclei scan](../nuclei/scripts/2026-10-15-first-nuclei-scan.sh)
- **configs** (1): [minimal scan template](../nuclei/configs/2026-10-15-minimal-scan-template.yaml)

## opa · 35 files

- **primer:** [0000 primer opa](../opa/notes/0000-primer-opa.md)
- **notes** (4): [install opa first policy eval](../opa/notes/2026-10-24-install-opa-first-policy-eval.md), [opa install first policy](../opa/notes/2026-10-27-opa-install-first-policy.md), [opa getting started trip ups](../opa/notes/2026-06-15-opa-getting-started-trip-ups.md) — _…and 1 more under `opa/`_
- **docs** (4): [wired opa admission control](../opa/docs/wired-opa-admission-control.md), [constraint template design patterns](../opa/docs/constraint-template-design-patterns.md), [opa policy version migration patterns](../opa/docs/opa-policy-version-migration-patterns.md) — _…and 1 more under `opa/`_
- **scripts** (2): [how i test policies locally](../opa/scripts/how-i-test-policies-locally.sh), [export audit results](../opa/scripts/export-audit-results.sh)
- **configs** (2): [tried a gatekeeper constraint](../opa/configs/tried-a-gatekeeper-constraint.yaml), [opa policy configuration template](../opa/configs/opa-policy-configuration-template.yaml)
- **snippets** (8): [first rego policy](../opa/snippets/2026-10-14-first-rego-policy.py), [pod input](../opa/snippets/pod-input.json), [contradictory deny](../opa/snippets/contradictory-deny.rego) — _…and 5 more under `opa/`_
- **templates** (8): [README](../opa/templates/gatekeeper-policy-library-scaffold/README.md), [k8sallowedregistries](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8sallowedregistries.yaml), [k8ssecuritybaseline](../opa/templates/gatekeeper-policy-library-scaffold/constraint-templates/k8ssecuritybaseline.yaml) — _…and 5 more under `opa/`_
- **manifests** (5): [constraint templates](../opa/manifests/constraint-templates.yaml), [gatekeeper production deployment](../opa/manifests/gatekeeper-production-deployment.yaml), [gatekeeper pod security](../opa/manifests/gatekeeper-pod-security.yaml) — _…and 2 more under `opa/`_
- **notebooks** (1): [rego vs builtin policies](../opa/notebooks/rego-vs-builtin-policies.ipynb)

## opentofu · 10 files

- **primer:** [0000 primer opentofu](../opentofu/notes/0000-primer-opentofu.md)
- **notes** (3): [follow opentofu test quickstart](../opentofu/notes/2026-10-20-follow-opentofu-test-quickstart.md), [follow open tofu quickstart](../opentofu/notes/2026-09-21-follow-open-tofu-quickstart.md), [explore open tofu](../opentofu/notes/2026-07-20-explore-open-tofu.md)
- **docs** (2): [open tofu vs terraform migration decision matrix](../opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md), [how i wired opentofu into my iac workflow](../opentofu/docs/how-i-wired-opentofu-into-my-iac-workflow.md)
- **scripts** (1): [module registry publisher](../opentofu/scripts/module-registry-publisher.sh)
- **configs** (3): [minimal opentofu config with vars](../opentofu/configs/2026-09-21-minimal-opentofu-config-with-vars.hcl), [first open tofu config](../opentofu/configs/2026-07-20-first-open-tofu-config.hcl), [minimal opentofu config](../opentofu/configs/2026-09-10-minimal-opentofu-config.hcl)

## prometheus · 7 files

- **primer:** [observability primer dedup](../prometheus/notes/2026-10-14-observability-primer-dedup.md)
- **notes** (3): [checking the metrics interface](../prometheus/notes/2026-09-20-checking-the-metrics-interface.md), [first query log](../prometheus/notes/2026-10-14-first-query-log.md), [followed quickstart](../prometheus/notes/2026-10-25-followed-quickstart.md)
- **scripts** (1): [query api python](../prometheus/scripts/2026-10-25-query-api-python.py)
- **snippets** (1): [minimal scrape config](../prometheus/snippets/2026-10-25-minimal-scrape-config.yaml)

## semgrep · 25 files

- **primer:** [0000 primer semgrep](../semgrep/notes/0000-primer-semgrep.md)
- **notes** (2): [install semgrep pitfalls](../semgrep/notes/2026-05-26-install-semgrep-pitfalls.md), [install semgrep](../semgrep/notes/2026-05-25-install-semgrep.md)
- **docs** (8): [github actions ci from scratch](../semgrep/docs/github-actions-ci-from-scratch.md), [semgrep code scanning integration reference](../semgrep/docs/semgrep-code-scanning-integration-reference.md), [semgrep rules migration guide](../semgrep/docs/semgrep-rules-migration-guide.md) — _…and 5 more under `semgrep/`_
- **scripts** (3): [bulk scan helper](../semgrep/scripts/bulk-scan-helper.py), [detect hardcoded secrets](../semgrep/scripts/detect-hardcoded-secrets.py), [scan python codebase](../semgrep/scripts/scan-python-codebase.sh)
- **configs** (1): [multi rule pack](../semgrep/configs/multi-rule-pack.yaml)
- **snippets** (2): [first custom rule](../semgrep/snippets/first-custom-rule.yaml), [catch privileged containers](../semgrep/snippets/catch-privileged-containers.yaml)
- **manifests** (3): [diff aware semgrep ci](../semgrep/manifests/diff-aware-semgrep-ci.yaml), [semgrep ci cd pipeline](../semgrep/manifests/semgrep-ci-cd-pipeline.yaml), [semgrep gitlab ci](../semgrep/manifests/semgrep-gitlab-ci.yaml)
- **dockerfiles** (2): [custom scanning image](../semgrep/dockerfiles/custom-scanning-image.Dockerfile), [ci entrypoint](../semgrep/dockerfiles/ci-entrypoint.sh)
- **notebooks** (3): [rule matching mode comparison](../semgrep/notebooks/rule-matching-mode-comparison.ipynb), [semgrep scan vs ci comparison](../semgrep/notebooks/semgrep-scan-vs-ci-comparison.ipynb), [comparing community vs custom rules](../semgrep/notebooks/comparing-community-vs-custom-rules.ipynb)

## snyk · 29 files

- **primer:** [0000 primer snyk](../snyk/notes/0000-primer-snyk.md)
- **notes** (5): [explore snyk cli commands](../snyk/notes/2026-10-07-explore-snyk-cli-commands.md), [snyk quickstart tripped](../snyk/notes/2026-10-27-snyk-quickstart-tripped.md), [install snyk first test](../snyk/notes/2026-06-08-install-snyk-first-test.md) — _…and 2 more under `snyk/`_
- **docs** (4): [multi project ci pipeline](../snyk/docs/multi-project-ci-pipeline.md), [snyk security policy migration patterns](../snyk/docs/snyk-security-policy-migration-patterns.md), [integrating snyk with cicd security scanning](../snyk/docs/integrating-snyk-with-cicd-security-scanning.md) — _…and 1 more under `snyk/`_
- **scripts** (2): [snyk vuln scan pipeline](../snyk/scripts/snyk-vuln-scan-pipeline.sh), [first snyk test](../snyk/scripts/2026-10-20-first-snyk-test.sh)
- **configs** (3): [snyk dependency patch ignore](../snyk/configs/snyk-dependency-patch-ignore.yaml), [snyk project configuration template](../snyk/configs/snyk-project-configuration-template.yaml), [snyk ci github actions](../snyk/configs/snyk-ci-github-actions.yaml)
- **snippets** (1): [my first snyk commands](../snyk/snippets/my-first-snyk-commands.sh)
- **templates** (10): [](../snyk/templates/snyk-multilang-scan-scaffold/.snyk), [Makefile](../snyk/templates/snyk-multilang-scan-scaffold/Makefile), [README](../snyk/templates/snyk-multilang-scan-scaffold/README.md) — _…and 7 more under `snyk/`_
- **manifests** (1): [snyk github actions cicd workflow](../snyk/manifests/snyk-github-actions-cicd-workflow.yaml)
- **dockerfiles** (1): [custom snyk cli air gapped](../snyk/dockerfiles/custom-snyk-cli-air-gapped.Dockerfile)
- **notebooks** (1): [cli vs api modes](../snyk/notebooks/cli-vs-api-modes.ipynb)

## sonarqube · 7 files

- **primer:** [0000 primer sonarqube](../sonarqube/notes/0000-primer-sonarqube.md)
- **notes** (2): [follow sonarqube quickstart](../sonarqube/notes/2026-09-21-follow-sonarqube-quickstart.md), [explore sonarqube quality gates profiles](../sonarqube/notes/2026-07-19-explore-sonarqube-quality-gates-profiles.md)
- **scripts** (1): [sonarqube scan setup](../sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh)
- **configs** (2): [minimal project quality gate](../sonarqube/configs/minimal-project-quality-gate.yaml), [minimal quality gate](../sonarqube/configs/2026-09-21-minimal-quality-gate.yaml)
- **snippets** (1): [first sonarscanner run](../sonarqube/snippets/2026-07-16-first-sonarscanner-run.sh)

## syft · 44 files

- **primer:** [0000 primer syft](../syft/notes/0000-primer-syft.md)
- **notes** (4): [sbom format comparison](../syft/notes/2026-05-30-sbom-format-comparison.md), [install syft first sbom](../syft/notes/2026-05-27-install-syft-first-sbom.md), [syft quickstart trip ups](../syft/notes/2026-05-29-syft-quickstart-trip-ups.md) — _…and 1 more under `syft/`_
- **docs** (8): [output format selection guide](../syft/docs/output-format-selection-guide.md), [enterprise registry auth caching](../syft/docs/enterprise-registry-auth-caching.md), [sbom output formats reference](../syft/docs/sbom-output-formats-reference.md) — _…and 5 more under `syft/`_
- **scripts** (5): [gen multi format sboms](../syft/scripts/gen-multi-format-sboms.sh), [scan docker images aggregate sboms](../syft/scripts/2026-10-27-scan-docker-images-aggregate-sboms.sh), [multi image sbom pipeline](../syft/scripts/multi-image-sbom-pipeline.sh) — _…and 2 more under `syft/`_
- **configs** (1): [.syft](../syft/configs/.syft.yaml)
- **snippets** (3): [first sbom](../syft/snippets/2026-10-14-first-sbom.sh), [tried sbom formats](../syft/snippets/tried-sbom-formats.sh), [syft cli output formats](../syft/snippets/2026-10-27-syft-cli-output-formats.sh)
- **templates** (13): [](../syft/templates/syft-trivy-k8s-scan-scaffold/.gitignore), [syft](../syft/templates/syft-trivy-k8s-scan-scaffold/syft.yaml), [trivy](../syft/templates/syft-trivy-k8s-scan-scaffold/trivy.yaml) — _…and 10 more under `syft/`_
- **manifests** (4): [syft remote state backend deployment](../syft/manifests/syft-remote-state-backend-deployment.yaml), [syft gha multi arch sbom registry auth](../syft/manifests/syft-gha-multi-arch-sbom-registry-auth.yaml), [syft cicd pipeline](../syft/manifests/syft-cicd-pipeline.yaml) — _…and 1 more under `syft/`_
- **dockerfiles** (1): [multi stage sbom](../syft/dockerfiles/multi-stage-sbom.Dockerfile)
- **notebooks** (4): [source vs library multiarch](../syft/notebooks/source-vs-library-multiarch.ipynb), [syft format comparison patterns](../syft/notebooks/syft-format-comparison-patterns.ipynb), [sbom layer package analysis](../syft/notebooks/sbom-layer-package-analysis.ipynb) — _…and 1 more under `syft/`_

## terraform · 35 files

- **primer:** [0000 primer terraform](../terraform/notes/0000-primer-terraform.md)
- **notes** (2): [install terraform first vm](../terraform/notes/2026-08-04-install-terraform-first-vm.md), [explore terraform](../terraform/notes/2026-07-15-explore-terraform.md)
- **docs** (2): [terraform module composition](../terraform/docs/terraform-module-composition.md), [terraform testing patterns](../terraform/docs/terraform-testing-patterns.md)
- **scripts** (4): [deploy](../terraform/scripts/2026-07-18-deploy.sh), [zip build](../terraform/scripts/2026-07-13-zip-build.sh), [state management workflow](../terraform/scripts/state-management-workflow.sh) — _…and 1 more under `terraform/`_
- **configs** (12): [small module from scratch](../terraform/configs/small-module-from-scratch.hcl), [minimal quickstart config](../terraform/configs/2026-10-19-minimal-quickstart-config.hcl), [first configuration](../terraform/configs/2026-08-04-first-configuration.hcl) — _…and 9 more under `terraform/`_
- **snippets** (1): [practice terraform variables outputs datasources](../terraform/snippets/2026-07-20-practice-terraform-variables-outputs-datasources.hcl)
- **templates** (5): [main](../terraform/templates/module-registry-publish-consume/main.tf), [versions](../terraform/templates/module-registry-publish-consume/versions.tf), [variables](../terraform/templates/module-registry-publish-consume/variables.tf) — _…and 2 more under `terraform/`_
- **manifests** (1): [terraform cloud workspace automation](../terraform/manifests/terraform-cloud-workspace-automation.hcl)

## terrascan · 22 files

- **primer:** [0000 primer terrascan](../terrascan/notes/0000-primer-terrascan.md)
- **notes** (4): [install terrascan tiny tf](../terrascan/notes/2026-06-19-install-terrascan-tiny-tf.md), [terrascan getting started trip ups](../terrascan/notes/2026-07-10-terrascan-getting-started-trip-ups.md), [first scan](../terrascan/notes/2026-06-13-first-scan.md) — _…and 1 more under `terrascan/`_
- **docs** (3): [terrascan vs checkov terraform iac scanning](../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), [iac pipeline integration](../terrascan/docs/iac-pipeline-integration.md), [terrascan scan configuration migration patterns](../terrascan/docs/terrascan-scan-configuration-migration-patterns.md)
- **scripts** (2): [tried terrascan ci scan](../terrascan/scripts/tried-terrascan-ci-scan.sh), [policy as code workflow](../terrascan/scripts/policy-as-code-workflow.sh)
- **configs** (2): [terrascan config template](../terrascan/configs/terrascan-config-template.yaml), [tried custom s3 rule](../terrascan/configs/tried-custom-s3-rule.yaml)
- **snippets** (2): [insecure terraform](../terrascan/snippets/insecure-terraform.tf), [tiny tf with findings](../terrascan/snippets/tiny-tf-with-findings.tf)
- **templates** (6): [](../terrascan/templates/scanning-pipeline-scaffold/.gitignore), [config](../terrascan/templates/scanning-pipeline-scaffold/config.yaml), [README](../terrascan/templates/scanning-pipeline-scaffold/README.md) — _…and 3 more under `terrascan/`_
- **manifests** (1): [terrascan gha ci multi iac](../terrascan/manifests/terrascan-gha-ci-multi-iac.yaml)
- **notebooks** (1): [rego vs yaml rule authoring](../terrascan/notebooks/rego-vs-yaml-rule-authoring.ipynb)

## tetragon · 11 files

- **primer:** [0000 primer tetragon](../tetragon/notes/0000-primer-tetragon.md)
- **notes** (2): [install tetragon docker first events](../tetragon/notes/2026-06-23-install-tetragon-docker-first-events.md), [tetragon observability tutorial](../tetragon/notes/2026-08-06-tetragon-observability-tutorial.md)
- **docs** (1): [runtime security workflow](../tetragon/docs/runtime-security-workflow.md)
- **scripts** (3): [tetragon event collection pipeline](../tetragon/scripts/2026-08-05-tetragon-event-collection-pipeline.sh), [build tetragon file access tracing policy](../tetragon/scripts/build-tetragon-file-access-tracing-policy.sh), [build tetragon policy](../tetragon/scripts/build-tetragon-policy.sh)
- **configs** (4): [first tracing policy exec file](../tetragon/configs/first-tracing-policy-exec-file.yaml), [tetragon policy config for k8s runtime monitoring](../tetragon/configs/tetragon-policy-config-for-k8s-runtime-monitoring.yaml), [minimal network tracing policy](../tetragon/configs/2026-08-05-minimal-network-tracing-policy.yaml) — _…and 1 more under `tetragon/`_

## tfsec · 6 files

- **primer:** [0000 primer tfsec](../tfsec/notes/0000-primer-tfsec.md)
- **notes** (2): [followed tfsec quickstart what tripped me up](../tfsec/notes/2026-10-19-followed-tfsec-quickstart-what-tripped-me-up.md), [first tfsec scan](../tfsec/notes/2026-09-20-first-tfsec-scan.md)
- **scripts** (1): [ran my first tfsec scan](../tfsec/scripts/2026-10-19-ran-my-first-tfsec-scan.sh)
- **configs** (1): [minimal tfsec scan config](../tfsec/configs/2026-10-19-minimal-tfsec-scan-config.yaml)
- **snippets** (1): [enforce s3 bucket encryption](../tfsec/snippets/enforce-s3-bucket-encryption.rego)

## trivy · 40 files

- **primer:** [0000 primer trivy](../trivy/notes/0000-primer-trivy.md)
- **notes** (7): [trivy quickstart](../trivy/notes/2026-05-26-trivy-quickstart.md), [quickstart trip ups](../trivy/notes/2026-10-14-quickstart-trip-ups.md), [install trivy first container scan](../trivy/notes/2026-09-05-install-trivy-first-container-scan.md) — _…and 4 more under `trivy/`_
- **docs** (6): [multi arch vulnerability scanning](../trivy/docs/multi-arch-vulnerability-scanning.md), [trivy integration reference container scanning](../trivy/docs/trivy-integration-reference-container-scanning.md), [ci cd pipeline recipes](../trivy/docs/ci-cd-pipeline-recipes.md) — _…and 3 more under `trivy/`_
- **scripts** (6): [compose multi scan](../trivy/scripts/compose-multi-scan.sh), [multi target scanner](../trivy/scripts/multi-target-scanner.sh), [container vuln scan](../trivy/scripts/container-vuln-scan.sh) — _…and 3 more under `trivy/`_
- **configs** (4): [minimal trivy config](../trivy/configs/2026-10-19-minimal-trivy-config.yaml), [trivy scan config](../trivy/configs/trivy-scan-config.yaml), [trivy ci gate](../trivy/configs/trivy-ci-gate.yml) — _…and 1 more under `trivy/`_
- **snippets** (1): [scan docker image](../trivy/snippets/scan-docker-image.sh)
- **templates** (10): [k8s scan job](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-job.yaml), [k8s scan cronjob](../trivy/templates/trivy-k8s-workload-scanning/k8s-scan-cronjob.yaml), [README](../trivy/templates/trivy-k8s-workload-scanning/README.md) — _…and 7 more under `trivy/`_
- **manifests** (2): [trivy operator deployment](../trivy/manifests/trivy-operator-deployment.yaml), [trivy sarif code scanning](../trivy/manifests/trivy-sarif-code-scanning.yaml)
- **dockerfiles** (1): [custom policies](../trivy/dockerfiles/custom-policies.Dockerfile)
- **notebooks** (2): [trivy sarif output processing](../trivy/notebooks/trivy-sarif-output-processing.ipynb), [trivy scan mode comparison](../trivy/notebooks/trivy-scan-mode-comparison.ipynb)

## trufflehog · 51 files

- **primer:** [0000 primer trufflehog](../trufflehog/notes/0000-primer-trufflehog.md)
- **notes** (3): [explore cli](../trufflehog/notes/2026-07-27-explore-cli.md), [following trufflehog quickstart](../trufflehog/notes/2026-05-27-following-trufflehog-quickstart.md), [install trufflehog](../trufflehog/notes/2026-05-27-install-trufflehog.md)
- **docs** (4): [trufflehog output formats json sarif csv](../trufflehog/docs/trufflehog-output-formats-json-sarif-csv.md), [trufflehog integration reference secret detection](../trufflehog/docs/trufflehog-integration-reference-secret-detection.md), [comparing scan modes git filesystem s3](../trufflehog/docs/comparing-scan-modes-git-filesystem-s3.md) — _…and 1 more under `trufflehog/`_
- **scripts** (3): [multi repo scan pipeline](../trufflehog/scripts/multi-repo-scan-pipeline.sh), [analyze trufflehog results](../trufflehog/scripts/analyze-trufflehog-results.py), [pre commit scan pipeline](../trufflehog/scripts/pre-commit-scan-pipeline.sh)
- **configs** (2): [custom detector rules](../trufflehog/configs/custom-detector-rules.yaml), [trufflehog custom regex config](../trufflehog/configs/trufflehog-custom-regex-config.yaml)
- **snippets** (3): [scan github repo for secrets](../trufflehog/snippets/scan-github-repo-for-secrets.sh), [fake secrets test](../trufflehog/snippets/fake-secrets-test.sh), [first secret scan](../trufflehog/snippets/2026-10-14-first-secret-scan.sh)
- **templates** (28): [](../trufflehog/templates/github-secret-scanning-integration/.gitignore), [Makefile](../trufflehog/templates/github-secret-scanning-integration/Makefile), [README](../trufflehog/templates/github-secret-scanning-integration/README.md) — _…and 25 more under `trufflehog/`_
- **manifests** (2): [trufflehog pr secret scan reusable](../trufflehog/manifests/trufflehog-pr-secret-scan-reusable.yaml), [trufflehog cicd pipeline](../trufflehog/manifests/trufflehog-cicd-pipeline.yaml)
- **dockerfiles** (2): [pre commit scanner](../trufflehog/dockerfiles/pre-commit-scanner.Dockerfile), [pipeline scanner](../trufflehog/dockerfiles/pipeline-scanner.Dockerfile)
- **notebooks** (3): [analyzing trufflehog false positives](../trufflehog/notebooks/analyzing-trufflehog-false-positives.ipynb), [detector comparison patterns](../trufflehog/notebooks/detector-comparison-patterns.ipynb), [trufflehog scan modes comparison](../trufflehog/notebooks/trufflehog-scan-modes-comparison.ipynb)

## vault · 21 files

- **primer:** [0000 primer vault](../vault/notes/0000-primer-vault.md)
- **notes** (3): [install vault and explore cli](../vault/notes/2026-06-05-install-vault-and-explore-cli.md), [install vault first command](../vault/notes/2026-08-26-install-vault-first-command.md), [vault getting started trip ups](../vault/notes/2026-06-15-vault-getting-started-trip-ups.md)
- **docs** (3): [vault secrets engine selection guide](../vault/docs/vault-secrets-engine-selection-guide.md), [vault agent auto auth kubernetes](../vault/docs/vault-agent-auto-auth-kubernetes.md), [configuring vault dev server](../vault/docs/configuring-vault-dev-server.md)
- **scripts** (4): [vault kv crud](../vault/scripts/vault-kv-crud.sh), [vault pki workflow](../vault/scripts/vault-pki-workflow.sh), [vault db dynamic secrets](../vault/scripts/vault-db-dynamic-secrets.sh) — _…and 1 more under `vault/`_
- **configs** (3): [dev test policies](../vault/configs/2026-06-26-dev-test-policies.hcl), [aws secrets engine policy](../vault/configs/2026-09-04-aws-secrets-engine-policy.hcl), [multi environment access control](../vault/configs/multi-environment-access-control.hcl)
- **snippets** (2): [first vault secret](../vault/snippets/2026-08-30-first-vault-secret.sh), [vault read write](../vault/snippets/vault-read-write.go)
- **manifests** (2): [vault cluster deployment](../vault/manifests/vault-cluster-deployment.yaml), [vault sidecar secrets refresh](../vault/manifests/vault-sidecar-secrets-refresh.yaml)
- **dockerfiles** (1): [custom vault image with plugins tls](../vault/dockerfiles/custom-vault-image-with-plugins-tls.Dockerfile)
- **notebooks** (2): [static vs dynamic secrets](../vault/notebooks/static-vs-dynamic-secrets.ipynb), [vault secrets backend comparison patterns](../vault/notebooks/vault-secrets-backend-comparison-patterns.ipynb)

## zap · 31 files

- **primer:** [0000 primer zap](../zap/notes/0000-primer-zap.md)
- **notes** (5): [install zap desktop ui](../zap/notes/2026-06-06-install-zap-desktop-ui.md), [spider scan test app](../zap/notes/2026-06-13-spider-scan-test-app.md), [zap quickstart ui gotchas](../zap/notes/2026-06-06-zap-quickstart-ui-gotchas.md) — _…and 2 more under `zap/`_
- **docs** (5): [zap scan configuration migration guide](../zap/docs/zap-scan-configuration-migration-guide.md), [zap integration patterns](../zap/docs/zap-integration-patterns.md), [zap automation plan structure](../zap/docs/zap-automation-plan-structure.md) — _…and 2 more under `zap/`_
- **scripts** (3): [dast workflow from scratch](../zap/scripts/dast-workflow-from-scratch.sh), [zap baseline scan](../zap/scripts/zap-baseline-scan.sh), [zap dast sarif code scanning](../zap/scripts/zap-dast-sarif-code-scanning.sh)
- **configs** (3): [ci dast automation framework plan](../zap/configs/ci-dast-automation-framework-plan.yaml), [zap authenticated scan context](../zap/configs/zap-authenticated-scan-context.yaml), [zap dast github actions workflow](../zap/configs/zap-dast-github-actions-workflow.yaml)
- **snippets** (4): [my first zap baseline scan](../zap/snippets/my-first-zap-baseline-scan.sh), [zap docker quickstart json export](../zap/snippets/2026-07-16-zap-docker-quickstart-json-export.sh), [my first zap spider scan](../zap/snippets/my-first-zap-spider-scan.sh) — _…and 1 more under `zap/`_
- **templates** (7): [zap automation plan](../zap/templates/zap-dast-integration-scaffold/zap-automation-plan.yaml), [](../zap/templates/zap-dast-integration-scaffold/.gitignore), [Makefile](../zap/templates/zap-dast-integration-scaffold/Makefile) — _…and 4 more under `zap/`_
- **manifests** (1): [zap cicd pipeline](../zap/manifests/zap-cicd-pipeline.yaml)
- **dockerfiles** (1): [custom zap automation](../zap/dockerfiles/custom-zap-automation.Dockerfile)
- **notebooks** (1): [scan strategy comparison patterns](../zap/notebooks/scan-strategy-comparison-patterns.ipynb)
