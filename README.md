# DevSecOps-Kit
> A working DevOps and DevSecOps engineer's reference for scanning, secrets, SBOMs, supply-chain security, policy, infrastructure automation, and observability.

[![Last commit](https://img.shields.io/github/last-commit/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit/commits/master) [![Repo size](https://img.shields.io/github/repo-size/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Top language](https://img.shields.io/github/languages/top/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit) [![Languages](https://img.shields.io/github/languages/count/Sainathkeesara/DevSecOps-Kit)](https://github.com/Sainathkeesara/DevSecOps-Kit)

> **New here? Start at [the learning path](00_index/learning-path.md).** It walks you from first-contact to confident in a sensible order — read that before this table.

## Who this is for
A working DevOps and DevSecOps engineer's quick-reference: first-contact notes, runnable snippets, configs, and starter templates for the tools you reach for every day. Use it as a shelf you grab from, not a tutorial site. It deliberately does not try to replace each tool's official docs.

## What's in here
Scope runs from Linux and Git fundamentals up through infrastructure as code and Kubernetes delivery, then into the security tooling that rides on top of it — scanning (Trivy, Syft, Grype, Semgrep, CodeQL, Snyk, ZAP, Nuclei), secrets (TruffleHog, Gitleaks, GitGuardian, Vault, Cosign), policy (OPA, Falco, Tetragon, Checkov, Terrascan, tfsec), and delivery (Docker, Kubernetes, Helm, Kustomize, Argo CD, GitHub Actions, Terraform, OpenTofu, Ansible). Cross-cutting folders hold concept primers, cheatsheets, runbooks, starter templates, environment promotion configs, and a lab sandbox. Every entry is written to be adapted for real infrastructure work rather than read end to end.

## Quick links
- [IaC scanning with Terrascan](learn/08-optional/05-terrascan-optional.md) — IaC scanning with Terrascan — optional lesson covering install, config, and first scan.
- [Template-based scanning with Nuclei](learn/08-optional/04-nuclei-optional.md) — Template-based scanning with Nuclei — optional lesson on YAML templates and CI integration.
- [Run the Terraform code with OpenTofu](learn/08-optional/06-opentofu-optional.md) — Run Terraform code with OpenTofu — optional lesson on the Terraform-compatible IaC tool.
- [Runtime enforcement with Tetragon](learn/08-optional/07-tetragon-optional.md) — Runtime enforcement with Tetragon — optional lesson on eBPF-based runtime security.
- [Dependency and container scanning with Snyk](learn/08-optional/03-snyk-optional.md) — Dependency and container scanning with Snyk — optional lesson on SCA and container security.

## Layout
- **`00_index/`** — Navigation: topic map, quick links, glossary, learning path
- **`learn/`** — Ordered lessons that follow the learning path (stage-by-stage, hands-on)
- **`docs/`** — Concepts, how-to guides, reference, runbooks, troubleshooting, setup notes
- **`scripts/`** — Shell toolkits, pipeline helpers, and reusable utilities
- **`snippets/`** — Copy-paste cheatsheets and one-liners
- **`templates/`** — Starter configs for Kubernetes, Terraform, and platform tooling
- **`environments/`** — Terraform environment configs (dev / staging / prod) and promotion workflow
- **`lab/`** — Mini-projects and learning sandboxes
- **`assets/`** — Architecture diagrams and workflow illustrations
- **`.github/`** — Repo settings: CODEOWNERS, Dependabot config, pull-request template
- **`<tool>/`** — Per-tool folders (notes, docs, scripts, configs, snippets, templates, manifests, dockerfiles, notebooks)

## Coverage
<details><summary>Coverage table</summary>

| Tool | notes | docs | scripts | configs | snippets | templates | manifests | dockerfiles | notebooks | policies | charts | eventbridge-lambda | Total | Last verified |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| trufflehog | 4 | 4 | 3 | 2 | 3 | 28 | 2 | 2 | 3 |  |  |  | 51 | 2026-10-13 |
| checkov | 4 | 6 | 4 | 4 | 4 | 16 | 3 |  | 4 | 2 |  |  | 47 | 2026-09-17 |
| syft | 5 | 8 | 5 | 1 | 3 | 13 | 4 | 1 | 4 |  |  |  | 44 | 2026-10-27 |
| trivy | 8 | 6 | 6 | 4 | 1 | 10 | 2 | 1 | 2 |  |  |  | 40 | 2026-10-19 |
| opa | 5 | 4 | 2 | 2 | 8 | 8 | 5 |  | 1 |  |  |  | 35 | 2026-10-27 |
| terraform | 3 | 2 | 4 | 12 | 1 | 5 | 1 |  |  |  |  | 7 | 35 | 2026-10-30 |
| ansible | 3 | 1 | 5 | 3 | 1 | 21 |  |  |  |  |  |  | 34 | 2026-10-27 |
| codeql | 5 | 4 | 2 | 2 | 6 | 7 | 3 | 1 | 2 |  |  |  | 32 | 2026-10-27 |
| zap | 6 | 5 | 3 | 3 | 4 | 7 | 1 | 1 | 1 |  |  |  | 31 | 2026-10-14 |
| snyk | 6 | 4 | 2 | 3 | 1 | 10 | 1 | 1 | 1 |  |  |  | 29 | 2026-10-27 |
| argocd | 6 | 3 | 1 | 2 |  | 11 | 5 |  |  |  |  |  | 28 | 2026-10-27 |
| gitguardian | 6 | 4 | 4 | 3 | 2 | 8 |  |  | 1 |  |  |  | 28 | 2026-10-27 |
| grype | 5 | 3 | 9 | 2 | 3 |  | 2 | 1 | 2 |  |  |  | 27 | 2026-10-14 |
| falco | 6 | 4 | 3 | 4 | 1 | 4 | 1 |  | 2 |  |  |  | 25 | 2026-10-27 |
| semgrep | 3 | 8 | 3 | 1 | 2 |  | 3 | 2 | 3 |  |  |  | 25 | 2026-10-18 |
| github-actions | 7 | 1 | 1 | 8 | 3 |  | 2 |  |  |  |  |  | 22 | 2026-10-20 |
| terrascan | 5 | 3 | 2 | 2 | 2 | 6 | 1 |  | 1 |  |  |  | 22 | 2026-10-10 |
| vault | 4 | 3 | 4 | 3 | 2 |  | 2 | 1 | 2 |  |  |  | 21 | 2026-08-30 |
| cosign | 5 | 4 | 3 | 2 | 1 |  | 2 | 2 | 1 |  |  |  | 20 | 2026-10-30 |
| kubernetes | 4 | 2 | 2 | 3 |  | 5 | 4 |  |  |  |  |  | 20 | 2026-10-29 |
| defectdojo | 4 | 2 | 3 | 2 | 2 | 6 |  |  |  |  |  |  | 19 | 2026-10-23 |
| dependabot | 7 | 4 | 2 | 5 |  |  |  |  | 1 |  |  |  | 19 | 2026-10-14 |
| docker | 2 | 2 | 3 | 1 |  | 7 | 1 | 3 |  |  |  |  | 19 | 2026-09-23 |
| kustomize | 3 | 1 | 2 | 10 |  |  | 1 |  |  |  |  |  | 17 | 2026-10-24 |
| helm | 4 | 1 | 1 | 1 |  |  | 2 |  |  |  | 4 |  | 13 | 2026-10-20 |
| grafana | 4 | 1 | 1 | 3 | 1 |  | 1 |  |  |  |  |  | 11 | 2026-10-26 |
| tetragon | 3 | 1 | 3 | 4 |  |  |  |  |  |  |  |  | 11 | 2026-09-26 |
| git | 3 | 1 | 4 | 1 | 1 |  |  |  |  |  |  |  | 10 | 2026-09-22 |
| opentofu | 4 | 2 | 1 | 3 |  |  |  |  |  |  |  |  | 10 | 2026-10-28 |
| gitleaks | 3 | 1 | 3 | 2 |  |  |  |  |  |  |  |  | 9 | 2026-10-25 |
| linux | 3 | 1 | 2 | 1 |  |  |  |  |  |  |  |  | 7 | 2026-10-02 |
| prometheus | 5 |  | 1 |  | 1 |  |  |  |  |  |  |  | 7 | 2026-10-25 |
| sonarqube | 3 |  | 1 | 2 | 1 |  |  |  |  |  |  |  | 7 | 2026-09-21 |
| tfsec | 3 |  | 1 | 1 | 1 |  |  |  |  |  |  |  | 6 | 2026-10-19 |
| nuclei | 3 |  | 1 | 1 |  |  |  |  |  |  |  |  | 5 | 2026-10-15 |

Counts reflect files inside each category subfolder. `Last verified` is the most recent `last_verified` marker found in that tool's docs' front-matter.
</details>

## Status
Currently filling out the optional tool lessons (Terrascan, Nuclei, OpenTofu, Tetragon, Snyk) and first-contact primers across the per-tool folders.

---
_Last updated: 2026-12-06_
