# DevSecOps-Kit
> A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, configs, and starter templates across scanning, secrets, SBOMs, supply-chain security, policy, infrastructure automation, and observability.

[![Last commit](https://img.shields.io/github/last-commit/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit/commits/master) [![Top language](https://img.shields.io/github/languages/top/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Languages](https://img.shields.io/github/languages/count/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Repo size](https://img.shields.io/github/repo-size/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before the reference tables.

## Who this is for

A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, and configs for the tools on this shelf — scanning (Trivy, Grype, Syft, Snyk, ZAP, Nuclei, Semgrep, CodeQL), secrets (TruffleHog, Gitleaks, GitGuardian, Vault, Cosign), policy (OPA, Falco, Tetragon, Checkov, Terrascan, tfsec), and delivery (Docker, Kubernetes, Helm, Kustomize, Argo CD, GitHub Actions, Terraform, OpenTofu, Ansible). Use it as a shelf you grab from, not a tutorial site. It deliberately does not try to replace each tool's official docs.

## What's in here

The kit holds per-tool folders for the security and delivery tools above, plus cross-cutting folders for shared material: ordered lessons under `learn/`, concepts and how-to guides under `docs/`, shell toolkits under `scripts/`, copy-paste cheatsheets under `snippets/`, starter templates under `templates/`, dev/staging/prod Terraform environments under `environments/`, lab mini-projects under `lab/`, and architecture diagrams under `assets/`. Everything is written to be adapted for real infrastructure work rather than read end to end.

## Quick links

- [Run Terraform configs with Terrascan](learn/08-optional/05-terrascan-optional.md) — Scan IaC with Terrascan and compare findings with Checkov.
- [Template-based scanning with Nuclei](learn/08-optional/04-nuclei-optional.md) — Run Nuclei YAML templates against a running app and explain each match.
- [Run the Terraform code with OpenTofu](learn/08-optional/06-opentofu-optional.md) — Apply the same Terraform config with OpenTofu and note where it diverges from Terraform.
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

| Tool | Notes | Docs | Scripts | Configs | Snippets | Templates | Manifests | Dockerfiles | Notebooks | Policies | Charts | Last verified |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| trufflehog | 4 | 4 | 3 | 2 | 3 | 28 | 2 | 2 | 3 | – | – | 2026-10-13 |
| checkov | 4 | 6 | 4 | 4 | 4 | 16 | 3 | – | 4 | 2 | – | 2026-09-17 |
| syft | 5 | 8 | 5 | 1 | 3 | 13 | 4 | 1 | 4 | – | – | 2026-10-10 |
| trivy | 8 | 6 | 6 | 4 | 1 | 10 | 2 | 1 | 2 | – | – | 2026-10-11 |
| terraform | 3 | 2 | 4 | 12 | 1 | 5 | 1 | – | – | – | – | 2026-10-30 |
| opa | 5 | 4 | 2 | 2 | 8 | 8 | 5 | – | 1 | – | – | 2026-10-06 |
| ansible | 3 | 1 | 5 | 3 | 1 | 21 | – | – | – | – | – | 2026-09-22 |
| codeql | 5 | 4 | 2 | 2 | 6 | 7 | 3 | 1 | 2 | – | – | 2026-10-08 |
| zap | 6 | 5 | 3 | 3 | 4 | 7 | 1 | 1 | 1 | – | – | 2026-10-14 |
| snyk | 6 | 4 | 2 | 3 | 1 | 10 | 1 | 1 | 1 | – | – | 2026-10-08 |
| gitguardian | 6 | 4 | 4 | 3 | 2 | 8 | – | – | 1 | – | – | 2026-10-03 |
| argocd | 6 | 3 | 1 | 2 | – | 11 | 5 | – | – | – | – | 2026-10-27 |
| grype | 5 | 3 | 9 | 2 | 3 | – | 2 | 1 | 2 | – | – | 2026-10-05 |
| falco | 6 | 4 | 3 | 4 | 1 | 4 | 1 | – | 2 | – | – | 2026-09-30 |
| semgrep | 3 | 8 | 3 | 1 | 2 | – | 3 | 2 | 3 | – | – | 2026-10-18 |
| terrascan | 5 | 3 | 2 | 2 | 2 | 6 | 1 | – | 1 | – | – | 2026-10-10 |
| github-actions | 7 | 1 | 1 | 8 | 3 | – | 2 | – | – | – | – | 2026-10-20 |
| vault | 4 | 3 | 4 | 3 | 2 | – | 2 | 1 | 2 | – | – | 2026-08-30 |
| cosign | 5 | 4 | 3 | 2 | 1 | – | 2 | 2 | 1 | – | – | 2026-10-30 |
| kubernetes | 4 | 2 | 2 | 3 | – | 5 | 4 | – | – | – | – | 2026-10-29 |
| docker | 2 | 2 | 3 | 1 | – | 7 | 1 | 3 | – | – | – | 2026-09-23 |
| defectdojo | 4 | 2 | 3 | 2 | 2 | 6 | – | – | – | – | – | 2026-10-22 |
| dependabot | 7 | 4 | 2 | 5 | – | – | – | – | 1 | – | – | 2026-10-14 |
| kustomize | 3 | 1 | 2 | 10 | – | – | 1 | – | – | – | – | 2026-10-24 |
| helm | 4 | 1 | 1 | 1 | – | – | 2 | – | – | – | 4 | – |
| grafana | 4 | 1 | 1 | 3 | 1 | – | 1 | – | – | – | – | – |
| tetragon | 3 | 1 | 3 | 4 | – | – | – | – | – | – | – | – |
| opentofu | 4 | 2 | 1 | 3 | – | – | – | – | – | – | – | 2026-10-28 |
| git | 3 | 1 | 4 | 1 | 1 | – | – | – | – | – | – | – |
| gitleaks | 3 | 1 | 3 | 2 | – | – | – | – | – | – | – | 2026-10-25 |
| prometheus | 5 | – | 1 | – | 1 | – | – | – | – | – | – | – |
| sonarqube | 3 | – | 1 | 2 | 1 | – | – | – | – | – | – | – |
| linux | 3 | 1 | 2 | 1 | – | – | – | – | – | – | – | 2026-10-02 |
| tfsec | 3 | – | 1 | 1 | 1 | – | – | – | – | – | – | – |
| nuclei | 3 | – | 1 | 1 | – | – | – | – | – | – | – | – |

</details>

Counts reflect files inside each category subfolder. `Last verified` is the most recent `last_verified` marker found in that tool's docs; `–` means none found yet.

## Status

Currently working through the optional tool lessons (Terrascan, Nuclei, OpenTofu, Tetragon, Snyk) and first-contact primers across the per-tool folders.

---
_Last updated: 2026-12-19_
