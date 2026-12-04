---
last_verified: 2026-12-03
tool_version: n/a
---
# Code quality and security with SonarQube

SonarQube adds a quality gate to your pipeline that stops code with new bugs, vulnerabilities, or dropping coverage from merging. In the shift-left lessons you ran Semgrep for patterns and CodeQL for dataflow — SonarQube complements them by tracking project-wide trends (duplication, complexity, coverage) and enforcing a baseline on every PR.

## What you'll learn
- Run a SonarQube analysis and use its quality gate in CI

## Before you start
- [Follow tainted data with CodeQL](../03-shift-left/06-codeql-dataflow.md) — the dataflow analysis SonarQube complements
- SonarQube server running (local or cloud) — confirm with `curl http://localhost:9000/api/system/status`
- `sonar-scanner` CLI installed — confirm with `sonar-scanner --version`
- A project token from SonarQube (User → My Account → Security → Generate Token)

## Walkthrough

1. Create a minimal project and quality gate in SonarQube.
   You can do this via the UI (Administration → Projects → Create project → Create manually) or apply the reference configuration:
   ```bash
   # The reference file documents the structure; import via API or UI
   cat sonarqube/configs/minimal-project-quality-gate.yaml
   ```
   You should see: a project with key `my-project` and a quality gate named "Minimal Quality Gate" with conditions for new bugs, vulnerabilities, hotspots, coverage ≥ 80%, duplication ≤ 3%, and maintainability/reliability/security ratings.

2. Run a local scan against the sample app.
   ```bash
   export SONAR_HOST="http://localhost:9000"
   export SONAR_TOKEN="sqp_your_token_here"
   ./sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh my-project "My Project" .
   ```
   You should see: `SonarQube is ready.` followed by the scanner output ending with `Scan complete. Check the dashboard for results.`

3. Read the Quality Gate status from the dashboard or API.
   ```bash
   curl -s -u "$SONAR_TOKEN:" "${SONAR_HOST}/api/qualitygates/project_status?projectKey=my-project" | jq .
   ```
   You should see: JSON with `projectStatus.status` = `OK` (pass) or `ERROR` (fail) and the list of conditions with their actual values.

4. Add SonarQube to your GitHub Actions CI workflow.
   ```yaml
   # .github/workflows/sonarqube.yml
   name: SonarQube
   on:
     pull_request:
       types: [opened, synchronize, reopened]
     push:
       branches: [main]
   jobs:
     sonarqube:
       name: SonarQube Scan
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v4
           with:
             fetch-depth: 0  # required for PR analysis
         - name: Set up SonarQube
           uses: sonarsource/sonarqube-scan-action@v5
           env:
             SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
             SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
           with:
             args: >
               -Dsonar.projectKey=my-project
               -Dsonar.sources=.
               -Dsonar.qualitygate.wait=true
   ```
   You should see: the workflow run, wait for the quality gate (`sonar.qualitygate.wait=true` blocks until pass/fail), and post the status to the PR checks.

5. Trigger a PR and verify the gate blocks on new issues.
   Introduce a bug (e.g., an unused variable) in a new file, push a PR, and watch the SonarQube check fail with "Quality Gate failed" and the specific condition (e.g., `new_bugs > 0`). Fix the issue, push again, and the gate passes.

## Exercise

Take the sample app from the shift-left track. Add the SonarQube workflow above to its repository. Run a scan locally, then open a PR that introduces a deliberate code smell (e.g., a function with cognitive complexity > 15 or a block of duplicated code). Confirm the Quality Gate fails on `new_code_smells` or `new_maintainability_rating`. Fix it and verify the gate passes on the next push.

## Check your work

```bash
# Local scan and gate check
./sonarqube/scripts/2026-09-21-sonarqube-scan-setup.sh my-project "My Project" . 2>&1 | tail -3
# Expected: "Scan complete. Check the dashboard for results."

# CI gate status (after PR push)
curl -s -u "$SONAR_TOKEN:" "${SONAR_HOST}/api/qualitygates/project_status?projectKey=my-project" | jq '.projectStatus.status'
# Expected: "OK" after fix, "ERROR" before fix
```

## Common mistakes
- Forgetting `fetch-depth: 0` in checkout — PR analysis needs full history to compute "new code".
- Using a project token with insufficient permissions — needs "Administer" on the project for gate config.
- Quality gate not associated with the project — create the gate, then Administration → Projects → select project → Quality Gate → Set as default.
- Scanner can't reach the server — `SONAR_HOST_URL` must be accessible from the runner (use a public URL or tunnel for local SonarQube).

## Next
[Dependency and container scanning with Snyk](03-snyk-optional.md)