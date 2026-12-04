---
last_verified: 2026-12-04
tool_version: v1.1309.0
sources:
  - https://docs.snyk.io/developer-tools/snyk-cli/install-the-snyk-cli
  - https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuring-dependabot-version-updates
  - https://github.com/aquasecurity/trivy/releases
  - https://github.com/snyk/cli/releases/tag/v1.1309.0
  - https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates
---

# Dependency and container scanning with Snyk

You ran Trivy to gate the sample app image on HIGH and CRITICAL findings, and you saw Dependabot open PRs for outdated dependencies. Snyk adds a CLI-based scanner that covers both dependencies and container images in one tool, with its own vulnerability database and fix-PR automation — useful when you want a local or CI scan independent of what Dependabot and Trivy report.

## What you'll learn

- Scan dependencies and the container image with Snyk, and compare its findings with Dependabot and Trivy
- Install the Snyk CLI and authenticate before scanning
- Gate CI on the scan result so a vulnerable dependency or image blocks the merge

## Before you start

- [Keep dependencies patched with Dependabot](../03-shift-left/08-dependabot-updates.md) — Dependabot's scheduled security updates are the comparison point for Snyk's CLI scans
- [Gate the image on Trivy findings in CI](../03-shift-left/09-trivy-ci-gate.md) — you already have a CI image gate to compare against
- `snyk` installed. Confirm with `snyk --version`.

## Walkthrough

1. Install the Snyk CLI.

   ```bash
   npm install -g snyk
   snyk --version
   ```

   You should see the CLI version printed (the researched release is v1.1309.0). The CLI is also available via the `snyk/tap` Homebrew tap (`brew install snyk/tap/snyk`) or as the `snyk/snyk` Docker image.

2. Authenticate before scanning.

   Copy your Auth token from Snyk Account Settings (Enterprise users: Service Account Token), then run:

   ```bash
   snyk auth
   ```

   Paste the token when prompted. Trim any trailing space copied from the token display — a trailing space breaks auth. Alternatively set `SNYK_TOKEN` as a CI secret.

3. Scan the project dependencies.

   From inside a Node.js (or other language) project:

   ```bash
   snyk test
   ```

   You should see a list of vulnerable packages, each with severity and a fix suggestion such as `npm install <package>@<version>`, and an exit code of 0 when no findings exceed the default threshold. Gate with `--severity-threshold=high` to fail on HIGH and CRITICAL findings.

4. Scan the container image.

   ```bash
   snyk container test myapp:latest
   ```

   You should see findings from the image's OS packages and application dependencies, with index and manifest digests reported. Compare them with the Trivy findings from the previous lesson — Snyk and Trivy use different databases, so they can flag different things.

5. Gate CI on the scan.

   Add a Snyk job to your pull-request workflow:

   ```yaml
   snyk-test:
     name: Snyk dependency scan
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v4
       - name: Install Snyk CLI
         run: npm install -g snyk
       - name: Scan dependencies
         env:
           SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
         run: snyk test --all-projects --severity-threshold=high
   ```

   Only the pull-request `snyk test` job gates the merge; a `snyk monitor` job on the default branch records a dashboard snapshot without blocking on findings.

## Exercise

On your own, add a Snyk container scan job to the sample app's CI workflow that runs `snyk container test <image>` with `--severity-threshold=high` on every pull request. Push a branch whose image carries a HIGH finding and confirm the Snyk job fails while the rest of the pipeline stays green. Do not change the severity threshold inside the command line — promote it to a named env var so the gate is visible.

## Check your work

- `snyk --version` reports the installed CLI version.
- `snyk test` lists vulnerable packages with fix advice and exits non-zero when findings exceed `--severity-threshold=high`.
- `snyk container test <image>` reports image findings and digests.
- The CI workflow has a pull-request Snyk job that fails on HIGH/CRITICAL findings and a default-branch `snyk monitor` job that records without gating.

## Common mistakes

- Gating on `snyk monitor` instead of `snyk test` — monitor records snapshots; a pre-existing finding would block every merge retroactively. Only the PR `snyk test` job gates.
- Swallowing the scan exit status — an auth, network, or missing-lockfile failure must fail the job, never report a clean scan.
- Hiding the threshold in a long command line — promote `--severity-threshold` to a named job input or env var.
- Trailing space copied from the token display breaks `snyk auth` silently.

## Next

[Template-based scanning with Nuclei](../../00_index/learning-path.md)