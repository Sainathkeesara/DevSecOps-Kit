# DevSecOps-Kit
> A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, configs, and starter templates across scanning, secrets, policy, infrastructure automation, and observability.

[![Last commit](https://img.shields.io/github/last-commit/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit/commits/master) [![Top language](https://img.shields.io/github/languages/top/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Languages](https://img.shields.io/github/languages/count/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Repo size](https://img.shields.io/github/repo-size/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before the reference tables.

## Who this is for

A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, and configs for the tools on this shelf — scanning (Trivy, Grype, Syft, Snyk, ZAP, Nuclei, Semgrep, CodeQL), secrets (TruffleHog, Gitleaks, GitGuardian, Vault, Cosign), policy (OPA, Falco, Tetragon, Checkov, Terrascan, tfsec), and delivery (Docker, Kubernetes, Helm, Kustomize, Argo CD, GitHub Actions, Terraform, OpenTofu, Ansible). Use it as a shelf you grab from, not a tutorial site. It deliberately does not try to replace each tool's official docs.

## What's in here

The kit holds per-tool folders for the security and delivery tools above, plus cross-cutting folders for shared material: ordered lessons under `learn/`, concepts and how-to guides under `docs/`, shell toolkits under `scripts/`, copy-paste snippets under `snippets/`, starter templates under `templates/`, dev/staging/prod Terraform environments under `environments/`, lab mini-projects under `lab/`, and architecture diagrams under `assets/`. Everything is written to be adapted for real infrastructure work rather than read end to end.

## Quick links

- [IaC scanning with Terrascan](learn/08-optional/05-terrascan-optional.md) — Run Terrascan against a misconfigured Terraform file and compare its findings with Checkov.
- [Template-based scanning with Nuclei](learn/08-optional/04-nuclei-optional.md) — Run Nuclei YAML templates against a running app and explain each match.
- [Run the Terraform code with OpenTofu](learn/08-optional/06-opentofu-optional.md) — Apply the same Terraform config with OpenTofu and note where it diverges.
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

| Tool | Notes | Docs | Snippets | Scripts | Configs | Manifests | Notebooks | Dockerfiles | Templates | Total | Last verified |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Ansible | 3 | 1 | 1 | 5 | 3 | 0 | 0 | 0 | 21 | 34 | 2026-10-27 |
| Argo CD | 6 | 3 | 0 | 1 | 2 | 5 | 0 | 0 | 11 | 28 | 2026-10-28 |
| Assets | 5 | 1 | 0 | 2 | 2 | 0 | 0 | 0 | 0 | 14 | 2026-10-25 |
| Checkov | 4 | 6 | 4 | 4 | 4 | 3 | 4 | 0 | 16 | 47 | 2026-11-12 |
| CodeQL | 5 | 4 | 6 | 2 | 2 | 3 | 2 | 1 | 7 | 32 | 2026-10-27 |
| Cosign | 5 | 4 | 1 | 3 | 2 | 2 | 1 | 2 | 0 | 20 | 2026-10-30 |
| DefectDojo | 4 | 2 | 2 | 3 | 2 | 0 | 0 | 0 | 6 | 19 | 2026-10-23 |
| Dependabot | 7 | 4 | 0 | 2 | 5 | 0 | 1 | 0 | 0 | 19 | 2026-10-14 |
| Docker | 2 | 2 | 0 | 3 | 1 | 1 | 0 | 3 | 7 | 19 | 2026-10-28 |
| Environments | 5 | 1 | 0 | 2 | 2 | 1 | 0 | 0 | 0 | 23 | 2026-10-25 |
| Falco | 6 | 4 | 1 | 3 | 4 | 1 | 2 | 0 | 4 | 25 | 2026-10-27 |
| Git | 3 | 1 | 1 | 4 | 1 | 0 | 0 | 0 | 0 | 10 | 2026-09-22 |
| GitGuardian | 6 | 4 | 2 | 4 | 3 | 0 | 1 | 0 | 8 | 28 | 2026-10-27 |
| GitHub Actions | 7 | 1 | 3 | 1 | 8 | 2 | 0 | 0 | 0 | 22 | 2026-11-03 |
| Gitleaks | 3 | 1 | 0 | 3 | 2 | 0 | 0 | 0 | 0 | 9 | 2026-10-26 |
| Grafana | 4 | 1 | 1 | 1 | 3 | 0 | 0 | 1 | 0 | 11 | 2026-10-27 |
| Grype | 5 | 3 | 3 | 9 | 2 | 2 | 2 | 1 | 0 | 27 | 2026-10-27 |
| Helm | 4 | 1 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 13 | 2026-11-15 |
| Kubernetes | 4 | 2 | 0 | 2 | 3 | 4 | 0 | 0 | 5 | 20 | 2026-10-29 |
| Kustomize | 3 | 1 | 0 | 2 | 10 | 1 | 0 | 0 | 0 | 17 | 2026-11-16 |
| Lab | 3 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 17 | 2026-10-25 |
| Learn | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 44 | 2026-12-05 |
| Linux | 3 | 1 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 7 | 2026-10-31 |
| Nuclei | 3 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 5 | 2026-10-15 |
| OPA | 5 | 4 | 8 | 2 | 2 | 5 | 1 | 0 | 8 | 35 | 2026-11-17 |
| OpenTofu | 4 | 2 | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 10 | 2026-10-28 |
| Prometheus | 5 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 7 | 2026-10-25 |
| Scripts | 4 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 196 | 2026-10-18 |
| Semgrep | 3 | 8 | 2 | 3 | 1 | 3 | 3 | 2 | 0 | 25 | 2026-10-18 |
| Snippets | 2 | 0 | 2 | 0 | 2 | 0 | 0 | 0 | 0 | 23 | 2026-10-19 |
| Snyk | 6 | 4 | 1 | 2 | 3 | 1 | 1 | 1 | 10 | 29 | 2026-10-27 |
| SonarQube | 3 | 0 | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 7 | 2026-10-23 |
| Syft | 5 | 8 | 3 | 5 | 1 | 4 | 4 | 1 | 13 | 44 | 2026-10-27 |
| Templates | 2 | 1 | 1 | 1 | 3 | 0 | 0 | 0 | 3 | 45 | 2026-10-20 |
| Terraform | 3 | 2 | 1 | 4 | 12 | 1 | 0 | 0 | 5 | 35 | 2026-11-11 |
| Terrascan | 5 | 3 | 2 | 2 | 2 | 1 | 1 | 0 | 6 | 22 | 2026-10-10 |
| Tetragon | 3 | 1 | 0 | 3 | 4 | 0 | 0 | 0 | 0 | 11 | 2026-09-26 |
| tfsec | 3 | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 6 | 2026-10-28 |
| Trivy | 8 | 6 | 1 | 6 | 4 | 2 | 2 | 1 | 10 | 40 | 2026-11-04 |
| TruffleHog | 4 | 4 | 3 | 3 | 2 | 2 | 3 | 2 | 28 | 51 | 2026-10-20 |
| Vault | 4 | 3 | 2 | 4 | 3 | 2 | 2 | 1 | 0 | 21 | 2026-10-11 |
| ZAP | 6 | 5 | 4 | 3 | 3 | 1 | 1 | 1 | 7 | 31 | 2026-10-19 |

</details>

Counts reflect files inside each category subfolder. `Total` counts every file in the tool's folder, including subfolders outside the table columns. `Last verified` is the most recent `last_verified` marker found in that tool's docs; `-` means none found yet.

## Status

Currently working through the optional tool lessons (Terrascan, Nuclei, OpenTofu, Tetragon, Snyk) and first-contact primers across the per-tool folders.

---
_Last updated: 2026-12-18_