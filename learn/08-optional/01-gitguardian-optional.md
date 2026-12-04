---
last_verified: 2026-12-03
tool_version: "n/a"
sources: []
---
# Secret detection with GitGuardian

This lesson adds GitGuardian (ggshield) to the secret-detection story you already have with Gitleaks and TruffleHog, and explains when it earns a place in your CI pipeline.

## What you'll learn
- Run ggshield in CI and compare it with Gitleaks and TruffleHog

## Before you start
- [Search the whole history and verify secrets with TruffleHog](../03-shift-left/04-trufflehog-history.md) — the history-scan complement you will compare against
- [GitGuardian — quick primer](../../gitguardian/notes/0000-primer-gitguardian.md) — key terms: secret, incident, ggshield, policy
- GitGuardian account and API key; confirm with `ggshield --version`
- A repository with a Git remote so ggshield can report incidents to the platform

## Walkthrough

1. Authenticate ggshield with your GitGuardian API key.
   ```bash
   ggshield auth login
   ```
   You should see: a browser prompt or token flow that stores credentials locally. After login, `ggshield --version` confirms the CLI is installed and configured.

2. Scan the current working tree for secrets.
   ```bash
   ggshield scan path .
   ```
   You should see: a list of findings or "No secrets have been found". Unlike a pure regex tool, GitGuardian correlates findings into incidents tracked in the platform, so the same leak is not reported repeatedly across runs.

3. Scan the commit range in CI to gate pull requests.
   ```bash
   ggshield scan commit-range --exit-zero
   ```
   You should see: findings printed for the commits in the range. Drop `--exit-zero` in CI so a detected secret fails the build. This mirrors the PR-time gate Gitleaks provides, but adds platform-side incident tracking and remediation workflow.

4. Compare with Gitleaks and TruffleHog.
   - Gitleaks: fast, local, regex-based PR gate; great for blocking commits before they land.
   - TruffleHog: scans full git history and verifies whether a credential is still live.
   - GitGuardian: platform-backed detection with incident lifecycle, allowlists, and policy management across many repos.
   You should see: each tool overlaps on detection but differs on workflow. Many teams run Gitleaks or TruffleHog in CI for speed and GitGuardian for cross-repo visibility and remediation.

## Exercise
Add a GitHub Actions step that runs `ggshield scan commit-range` on pull requests, and configure an allowlist for one known test fixture so it does not block CI. Confirm the job fails when a real secret is introduced and passes otherwise.

## Check your work
Run `ggshield scan path .` locally and confirm it exits 0 on a clean tree. Introduce a dummy secret in a test file, rerun, and confirm a finding is reported; remove it and confirm the tree is clean again.

## Common mistakes
- Committing the GitGuardian API key itself into the repository — store it as a CI secret, never in code.
- Treating `--exit-zero` as the default; it only prints findings and never fails the build.

## Next
[SonarQube: Code quality and security with SonarQube](02-sonarqube-optional.md)
