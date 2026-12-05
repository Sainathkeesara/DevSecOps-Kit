---
last_verified: 2026-12-05
tool_version: v1.19.9
sources:
  - https://github.com/tenable/terrascan/releases/tag/v1.19.9
  - https://github.com/tenable/terrascan
---

# IaC scanning with Terrascan

In the Checkov lesson you scanned a Terraform file, caught a planted public bucket, wrote a custom policy, and fixed the resource so the gate went green. Terrascan does the same job — static analysis of Infrastructure as Code before you apply it — but it reaches the answer differently: it auto-detects the IaC type, ships its own rule library with different rule IDs, and expresses custom policies in Rego. In this lesson you run Terrascan against a misconfigured Terraform file, read its violations, and put its output next to Checkov's so you can see where the two scanners agree and where they don't.

## What you'll learn
- Scan the Terraform with Terrascan and compare with Checkov

## Before you start
- [Block the public bucket with Checkov](../04-iac/05-checkov-iac-scan.md) — you have a Terraform file with a public S3 bucket and you've seen a scanner flag it; you'll reuse that pattern and compare the two tools on the same file.
- [Terrascan — quick primer](../../terrascan/notes/0000-primer-terrascan.md) — what Terrascan is, its rule/violation vocabulary, and the `scan` command shape.
- `terrascan` installed. Confirm it with `terrascan version` — you should see `v1.19.9`. If it is missing, install the Linux binary as the primer's tiny example shows.
- `checkov` installed for the comparison step. Confirm it with `checkov --version`.
- `jq` installed. Confirm it with `jq --version` — you need it to parse Terrascan's JSON output.

## Walkthrough

Work from `learn/08-optional/`, so the relative paths below resolve correctly.

1. Create a small misconfigured Terraform file and save it as `demo.tf`:

   ```hcl
   resource "aws_s3_bucket" "public_bucket" {
     bucket = "my-public-bucket"
     acl    = "public-read"
   }
   ```

   Scan the directory with Terrascan. It auto-detects the IaC type, so you pass no framework flag:

   ```bash
   terrascan scan -d .
   ```

   You should see: a table of violations with rule IDs, severities, file paths, and line numbers. Terrascan's rule IDs come from its own library, so they will not match Checkov's `CKV_AWS_*` names — the two tools ship different rule libraries.

2. Check the exit code:

   ```bash
   echo $?
   ```

   You should see: `3` when violations were found and no scan errors occurred (`0` means clean). Terrascan also returns `4` for scan errors only and `5` for both — never assume violations map to exit `1`, which is why a naive `terrascan scan || exit 1` does not behave like most scanners.

3. Get machine-readable output and filter by severity:

   ```bash
   terrascan scan -d . -o json | jq '.results.violations[] | select(.severity=="HIGH")'
   ```

   You should see: one JSON object per HIGH violation, or nothing if there are none. The `--severity` flag filters the printed table but does not change the exit code, so parse the JSON when you need to gate on a specific severity — this is what the kit's [policy-as-code workflow script](../../terrascan/scripts/policy-as-code-workflow.sh) does.

4. Run Checkov against the same file:

   ```bash
   checkov --framework terraform -d .
   ```

   You should see: Checkov's own findings with `CKV_AWS_*` IDs. The two tools will not agree on every finding. The kit's [Terrascan vs Checkov comparison](../../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md) lays out where each adds value — Terrascan leans on Rego policy-as-code and multi-format coverage, Checkov on plan-file scanning and SARIF for the GitHub Security tab. Treat the union of both tools' findings as your baseline while you tune rules.

## Exercise

Working alone, with `demo.tf` still in place:

1. Run `terrascan scan -d .` and write down the highest-severity violation it reports and its rule ID.
2. Run `terrascan scan -d . -o json` and use `jq` to list only the `HIGH` violations.
3. Run `checkov --framework terraform -d .` on the same file and write down one finding Checkov reports that Terrascan did not, or vice versa.
4. In two or three sentences, say which tool you'd gate a PR on for this file and why, referencing the exit-code behavior you saw in step 2 of the walkthrough.

Do not paste the solution into the lesson file.

## Check your work

```bash
terrascan scan -d . -o json | jq '.results.violations | length'
```

The command prints a count greater than `0` for `demo.tf`, and `terrascan scan -d . ; echo $?` prints a non-zero exit status (`3` for violations-only). Your written comparison names at least one finding the two tools disagree on and states the exit code Terrascan returned.

## Common mistakes

- Expecting exit `1` for violations — Terrascan returns `3` for violations-only, `4` for errors-only, and `5` for both, so a gate that checks `== 1` never fires.
- Trusting `--severity high` to make the run pass — it filters the displayed table but the exit code still reflects all violations; parse the JSON to gate on one severity.
- Assuming the first scan hung — Terrascan downloads its policy set on the first `scan` with no progress output; re-run with `--log-level debug` if you want to see it working.

## Next

[Run the Terraform code with OpenTofu](06-opentofu-optional.md)
