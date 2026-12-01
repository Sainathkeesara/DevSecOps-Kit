---
last_verified: 2026-12-01
tool_version: "3.5.300"
sources:
  - https://github.com/urllib3/urllib3/security/advisories/GHSA-g4mx-q9vg-27p4
  - https://github.com/DefectDojo/django-DefectDojo/releases
  - /work/DevSecOps-Kit/defectdojo/scripts/product-scan-import.py
---

# Respond to a vulnerable-dependency incident

You traced the CVE into DefectDojo in the previous lesson and saw its findings sitting under your `sample-app` product. This lesson walks through what happens next: taking a real advisory (urllib3 CVE-2023-45803), confirming which of your dependencies are affected, patching them, re-running your scans, and closing the finding in DefectDojo so the incident record matches reality.

## What you'll learn

- Work through a CVE case study from advisory to patched deployment
- Write the timeline and the follow-up actions

## Before you start

- [A security and SLO dashboard in Grafana](04-grafana-security-dashboard.md) — Grafana dashboard `security-slo` provisioned from Git, querying Prometheus at `http://localhost:9090`; the Grafana datasource `my-first-prometheus` already exists.
- [Bring all findings together in DefectDojo](../03-shift-left/14-defectdojo-findings.md) — your `sample-app` product and `ci-scan` engagement exist, you have a `DEFECTDOJO_TOKEN`, and `product-scan-import.py` imports scanner reports.
- DefectDojo reachable at `http://localhost:8080`. Confirm with `curl -s -o /dev/null -w "%{http_code}" http://localhost:8080/api/v2/doc/` returning a 2xx/4xx (reachable) rather than a connection error.
- Python 3.8+ with `requests` installed (`pip install requests`).
- Kit scripts available: `defectdojo/scripts/product-engagement-setup.py` and `defectdojo/scripts/product-scan-import.py`.

## Walkthrough

### 1. Read the advisory and record the facts

Start from the published advisory instead of memory. urllib3's advisory for CVE-2023-45803 describes a bug where urllib3 did not strip the HTTP request body on a 303 "See Other" redirect after a method change (POST→GET), CWE-200, published Oct 17, 2023:

- CVSS v3.1 base score 4.2 (Moderate), vector `CVSS:3.1/AV:A/AC:H/PR:H/UI:N/S:U/C:H/I:N/A:N`
- Affected versions: urllib3 `>=2.0.0` and `<=2.0.6`, and `<=1.26.17` — a plain `urllib3>=2.0.0` pin does NOT fix it
- Fixed versions: `1.26.18` and `2.0.7`, or disable redirects (`redirects=False`)

Write these down as the incident's opening facts — the advisory, not a guess, is your source of truth.

### 2. Confirm which of your services use urllib3

Check your sample app's dependency files. If you pinned urllib3 with `>=2.0.0` you are still inside the affected range (`>=2.0.0,<=2.0.6`), so the fix matters even though it looks like an upgrade:

```bash
grep -R "urllib3" requirements*.txt setup.py pyproject.toml 2>/dev/null || true
```

You should see: a urllib3 pin like `urllib3>=2.0.0` or `urllib3==2.0.6` in at least one file — that's the vulnerable line you'll change.

### 3. Patch the dependency

Bump urllib3 to a fixed release. For a `2.x` line use `>=2.0.7`; for a `1.x` line use `>=1.26.18`:

```bash
# requirements.txt (2.x line)
sed -i 's/urllib3>=2.0.0/urllib3>=2.0.7/' requirements.txt
```

Then reinstall and confirm the resolved version is out of the affected range:

```bash
pip install -r requirements.txt
python3 -c "import urllib3; print(urllib3.__version__)"
```

You should see: a version `>=2.0.7` (or `>=1.26.18` on the 1.x line) — neither is in the affected range.

### 4. Re-run your scanner and re-import into DefectDojo

Run Trivy (or whichever scanner surfaced the original finding) against your rebuilt sample app and import the fresh report with `reimport-scan`, which updates the existing Test and closes findings absent from the new report instead of piling up duplicate Tests:

```bash
trivy fs --format json --output trivy-report.json /path/to/sample-app

export DEFECTDOJO_URL="http://localhost:8080"
export DEFECTDOJO_TOKEN="your-api-token"
export PRODUCT_NAME="sample-app"
export ENGAGEMENT_NAME="ci-scan"

python3 ../../defectdojo/scripts/product-scan-import.py trivy-report.json "Trivy Scan"
```

You should see: the script reports `using product 'sample-app' (id …)` and `using engagement 'ci-scan' (id …)`, then DefectDojo answers with HTTP 201 on `/api/v2/reimport-scan/`.

> The `PRODUCT_NAME` and `ENGAGEMENT_NAME` env vars matter here: without them the script falls back to `demo-app` / `scheduled-scan`, which would land the finding under a different product than the one you triaged in the previous lesson.

### 5. Close the finding in DefectDojo

Open the DefectDojo UI, go to **Products → sample-app → Engagements → ci-scan → Findings**, and locate the CVE-2023-45803 finding. With deduplication enabled on the engagement (set in the previous lesson), the reimported report marks the old finding as fixed.

For the finding:
1. Confirm it is no longer present in the latest scan.
2. Click **Verify** to record that you confirmed the remediation.
3. The finding transitions to **Verified → Closed** as the engagement's `close_old_findings` setting takes effect on the next reimport.

### 6. Write the timeline and the follow-up actions

Record the incident while it's fresh. A minimal timeline:

| When | What |
|------|------|
| Oct 17, 2023 | CVE-2023-45803 published (urllib3 body-not-stripped on 303 redirect) |
| Detection | Trivy scan flags the vulnerable urllib3 in `sample-app`; finding lands in DefectDojo under `sample-app` / `ci-scan` |
| Triage | Confirmed affected via dependency files; severity Moderate (CVSS 4.2) |
| Remediation | Pinned urllib3 to `>=2.0.7`, rebuilt, re-scanned, re-imported |
| Closure | Finding marked Verified → Closed in DefectDojo |

And the follow-up actions — what you'll do differently next time:

- Pin transitive dependencies, not just direct ones, so an affected urllib3 pulled in by another package doesn't sit unnoticed.
- Run the scanner on every push (the `ci-scan` engagement exists for exactly this) so a newly published CVE is found before it reaches production.
- Keep `deduplication_on_engagement` and `close_old_findings` enabled so reimports close fixed findings instead of duplicating them.
- File the advisory link (GHSA-g4mx-q9vg-27p4) on the finding so the next responder starts from the same source you did.

## Exercise

Working alone, against your running DefectDojo and sample app:

1. Confirm your sample app depends on an affected urllib3 (`>=2.0.0,<=2.0.6` or `<=1.26.17`).
2. Patch it to a fixed version (`>=2.0.7` or `>=1.26.18`) and rebuild.
3. Re-run your scanner, generate a fresh report, and import it with `product-scan-import.py` using `PRODUCT_NAME="sample-app"` and `ENGAGEMENT_NAME="ci-scan"`.
4. In the DefectDojo UI, confirm the old finding transitions to Verified → Closed and no duplicate Test is created.
5. Write a short timeline (detection → triage → remediation → closure) and one follow-up action in a file you keep next to your repo — do not paste it into this lesson.

Do not paste the solution into the lesson file.

## Check your work

```bash
# 1. The dependency is no longer in the affected range
python3 -c "import urllib3; v=urllib3.__version__; print(v)"; \
python3 - <<'EOF'
import urllib3, packaging.version
v = packaging.version.parse(urllib3.__version__)
print("2.x fixed:", v >= packaging.version.parse("2.0.7") and v.major == 2)
print("1.x fixed:", v >= packaging.version.parse("1.26.18") and v.major == 1)
EOF

# 2. The report imports into the right product/engagement (dry-run the env)
echo "PRODUCT_NAME=${PRODUCT_NAME:-demo-app}  ENGAGEMENT_NAME=${ENGAGEMENT_NAME:-scheduled-scan}"
```

Expected results:
- The version print shows `2.0.7` or later (2.x line) or `1.26.18` or later (1.x line), and both fixed checks print `True` for the matching major line.
- `PRODUCT_NAME=sample-app` and `ENGAGEMENT_NAME=ci-scan` — not the `demo-app` / `scheduled-scan` defaults.

In the DefectDojo UI, confirm the CVE-2023-45803 finding under `sample-app` / `ci-scan` is **Verified → Closed** and only one Test exists for this import.

## Common mistakes

- **Pinning `urllib3>=2.0.0`.** That still lands in the affected range (`>=2.0.0,<=2.0.6`). Use `>=2.0.7` (2.x) or `>=1.26.18` (1.x).
- **Importing under the wrong product.** Omitting `PRODUCT_NAME`/`ENGAGEMENT_NAME` sends the finding to `demo-app` / `scheduled-scan` instead of `sample-app` / `ci-scan`, so the closure never touches the finding you triaged.
- **Using `import-scan` instead of `reimport-scan`.** `import-scan` creates a new Test on every run and never closes old findings — exactly the duplicate pile-up this incident is trying to avoid.
- **Closing the finding before re-scanning.** Verify → Close only makes sense after the fresh report shows the dependency is fixed; otherwise you're closing a finding the scanner still sees.

## Next

[Capstone: a secure delivery pipeline](../../00_index/learning-path.md)