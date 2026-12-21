# DevSecOps-Kit
> A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, and configs for scanning, secrets, SBOMs, policy, infrastructure, and delivery tools.

[![Last commit](https://img.shields.io/github/last-commit/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit/commits/master) [![Top language](https://img.shields.io/github/languages/top/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Languages](https://img.shields.io/github/languages/count/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Repo size](https://img.shields.io/github/repo-size/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before the reference tables.

## Who this is for

A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, and configs for the tools on this shelf — scanning (Trivy, Grype, Syft, Snyk, ZAP, Nuclei, Semgrep, CodeQL), secrets (TruffleHog, Gitleaks, GitGuardian, Vault, Cosign), policy (OPA, Falco, Tetragon, Checkov, Terrascan, tfsec), and delivery (Docker, Kubernetes, Helm, Kustomize, Argo CD, GitHub Actions, Terraform, OpenTofu, Ansible). Use it as a shelf you grab from, not a tutorial site. It deliberately does not try to replace each tool's official docs.

## What's in here

The kit holds per-tool folders for the security and delivery tools above, plus cross-cutting folders for shared material: ordered lessons under `learn/`, concepts and how-to guides under `docs/`, shell toolkits under `scripts/`, copy-paste cheatsheets under `snippets/`, starter templates under `templates/`, dev/staging/prod Terraform environments under `environments/`, lab mini-projects under `lab/`, and architecture diagrams under `assets/`. Everything is written to be adapted for real infrastructure work rather than read end to end.

## Quick links

- [Terraform with Terrascan](learn/08-optional/05-terrascan-optional.md) — Scan IaC with Terrascan and compare findings with Checkov.
- [Template-based scanning with Nuclei](learn/08-optional/04-nuclei-optional.md) — Run Nuclei YAML templates against a running app and explain each match.
- [Run Terraform code with OpenTofu](learn/08-optional/06-opentofu-optional.md) — Apply the same Terraform config with OpenTofu and note where it diverges from Terraform.
- [Runtime enforcement with Tetragon](learn/08-optional/07-tetragon-optional.md) — Block a matched exec before it runs — Tetragon enforcement vs Falco detection.
- [Dependency and container scanning with Snyk](learn/08-optional/03-snyk-optional.md) — Gate dependencies and container images on severity with the Snyk CLI.

## Layout

- **`00_index/`** — Navigation: topic map, quick links, glossary, learning path
- **`learn/`** — Ordered lessons that follow the learning path (stage-by-stage, hands-on)
- **`docs/`** — Concepts, how-to guides, reference, runbooks, troubleshooting, and setup notes
- **`scripts/`** — Shell toolkits, pipeline helpers, and reusable utilities
- **`snippets/`** — Copy-paste cheatsheets and one-liners
- **`templates/`** — Starter configs for Kubernetes, Terraform, and platform tooling
- **`environments/`** — Terraform environment configs (dev / staging / prod) and promotion workflow
- **`lab/`** — Mini-projects and learning sandboxes
- **`assets/`** — Architecture diagrams and workflow illustrations
- **`<tool>/`** — Per-tool folders (notes, docs, scripts, configs, snippets, templates, manifests, dockerfiles, notebooks)

## Coverage

<details><summary>Coverage table</summary>

| Tool | Notes | Docs | Snippets | Scripts | Configs | Manifests | Notebooks | Dockerfiles | Templates | Last verified |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [syft](syft/) | 5 | 8 | 3 | 5 | 1 | 4 | 4 | 1 | – | 2026-10-10 |
| [trivy](trivy/) | 8 | 6 | 1 | 6 | 4 | 2 | 2 | 1 | – | 2026-10-11 |
| [checkov](checkov/) | 4 | 6 | 4 | 4 | 3 | 3 | 4 | – | – | 2026-09-17 |
| [grype](grype/) | 5 | 3 | 3 | 9 | 2 | 2 | 2 | 1 | – | 2026-10-05 |
| [opa](opa/) | 5 | 4 | 8 | 2 | 2 | 5 | 1 | – | – | 2026-10-06 |
| [codeql](codeql/) | 5 | 4 | 6 | 2 | 2 | 3 | 2 | 1 | – | 2026-10-08 |
| [semgrep](semgrep/) | 3 | 8 | 2 | 3 | 1 | 3 | 3 | 2 | – | 2026-10-18 |
| [zap](zap/) | 6 | 5 | 4 | 3 | 3 | 1 | 1 | 1 | – | 2026-10-14 |
| [trufflehog](trufflehog/) | 4 | 4 | 3 | 3 | 2 | 2 | 3 | 2 | – | 2026-10-13 |
| [github-actions](github-actions/) | 7 | 1 | 3 | 1 | 8 | 2 | – | – | – | 2026-10-20 |
| [falco](falco/) | 6 | 4 | 1 | 3 | 4 | 1 | 2 | – | – | 2026-09-30 |
| [vault](vault/) | 4 | 3 | 2 | 4 | 3 | 2 | 2 | 1 | – | 2026-08-30 |
| [cosign](cosign/) | 5 | 4 | 1 | 3 | 2 | 2 | 1 | 2 | – | 2026-10-30 |
| [gitguardian](gitguardian/) | 6 | 4 | 2 | 4 | 3 | – | 1 | – | – | 2026-10-03 |
| [dependabot](dependabot/) | 7 | 4 | – | 2 | 5 | – | 1 | – | – | 2026-10-14 |
| [snyk](snyk/) | 6 | 4 | 1 | 2 | 3 | 1 | 1 | 1 | – | 2026-10-08 |
| [argocd](argocd/) | 6 | 3 | – | 1 | 2 | 5 | – | – | – | 2026-10-27 |
| [terraform](terraform/) | 3 | 2 | 1 | 4 | 6 | 1 | – | – | – | 2026-10-30 |
| [terrascan](terrascan/) | 5 | 3 | 2 | 2 | 2 | 1 | 1 | – | – | 2026-10-10 |
| [kubernetes](kubernetes/) | 4 | 2 | – | 2 | 3 | 4 | – | – | – | 2026-10-29 |
| [ansible](ansible/) | 3 | 1 | 1 | 5 | 3 | – | – | – | – | 2026-09-22 |
| [defectdojo](defectdojo/) | 4 | 2 | 2 | 3 | 2 | – | – | – | – | 2026-10-22 |
| [docker](docker/) | 2 | 2 | – | 3 | 1 | 1 | – | 3 | – | 2026-09-23 |
| [grafana](grafana/) | 4 | 1 | 1 | 1 | 3 | 1 | – | – | – | 2026-10-26 |
| [tetragon](tetragon/) | 3 | 1 | – | 3 | 4 | – | – | – | – | 2026-09-26 |
| [git](git/) | 3 | 1 | 1 | 4 | 1 | – | – | – | – | 2026-09-22 |
| [kustomize](kustomize/) | 3 | 1 | – | 2 | 3 | 1 | – | – | – | 2026-10-24 |
| [opentofu](opentofu/) | 4 | 2 | – | 1 | 3 | – | – | – | – | 2026-10-28 |
| [gitleaks](gitleaks/) | 3 | 1 | – | 3 | 2 | – | – | – | – | 2026-10-25 |
| [helm](helm/) | 4 | 1 | – | 1 | 1 | 2 | – | – | – | 2026-10-20 |
| [linux](linux/) | 3 | 1 | – | 2 | 1 | – | – | – | – | 2026-10-02 |
| [prometheus](prometheus/) | 5 | – | 1 | 1 | – | – | – | – | – | - |
| [sonarqube](sonarqube/) | 3 | – | 1 | 1 | 2 | – | – | – | – | - |
| [tfsec](tfsec/) | 3 | – | 1 | 1 | 1 | – | – | – | – | - |
| [nuclei](nuclei/) | 3 | – | – | 1 | 1 | – | – | – | – | - |

</details>

Counts reflect files inside each per-tool category subfolder. `Last verified` is the most recent `last_verified` marker found in that tool's `docs/` front-matter; `-` means none found yet.

## Status

Currently working through the optional tool lessons (Terrascan, Nuclei, OpenTofu, Tetragon, Snyk) and first-contact primers across the per-tool folders.

---
_Last updated: 2026-12-21_
