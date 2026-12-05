---
last_verified: 2026-12-05
tool_version: v1.19.9
sources:
  - https://github.com/tenable/terrascan/releases/tag/v1.19.9
---
# IaC scanning with Terrascan

In the Checkov lesson you scanned a Terraform file, caught a planted public bucket, wrote a custom policy, and fixed the resource so the gate went green. Terrascan does the same job — static analysis of Infrastructure as Code before you apply it — but it reaches the answer differently: it auto-detects the IaC type, ships its own rule library with different rule IDs, and expresses custom policies in Rego. In this lesson you run Terrascan against the same kind of misconfigured Terraform, read its findings, and put its output next to Checkov's so you can see where the two scanners agree and where they don't.

## What you'll learn
- Scan the Terraform with Terrascan and read its violations
- Compare Terrascan's findings with Checkov's on the same file

## Before you start
- [Block the public bucket with Checkov](../04-iac/05-checkov-iac-scan.md) — you have a Terraform file with a public S3 bucket and you've seen a scanner flag it; you'll reuse that file and compare the two tools.
- [Terrascan — quick primer](../../terrascan/notes/0000-primer-terrascan.md) — what Terrascan is, its rule/violation vocabulary, and the `scan` command shape.
- `terrascan` must be installed. Confirm it with `terrascan version` — you should see `v1.19.9`. If it is missing, install the Linux binary as the primer's tiny example shows.
- `checkov` must be installed for the comparison step. Confirm it with `checkov --version`.

## Walkthrough

Work from a directory that holds a misconfigured Terraform file. If you still have `bucket.tf` from the Checkov lesson, use it; otherwise copy the kit's deliberately insecure template, [insecure-terraform.tf](../../terrascan/snippets/insecure-terraform.tf), into your working directory.

1. Scan the directory with Terrascan. It auto-detects the IaC type, so you don't pass a framework flag:

   ```bash
   terrascan scan -d .
   ```

   You should see: a table of violations with rule IDs and severities — for the kit template, findings such as `AWS.SecurityGroup.OpenAll` at `HIGH` and an S3 public-read rule at `MEDIUM`, each with the file and line. The exact rule IDs come from Terrascan's own library, so they will not match Checkov's `CKV_AWS_*` names.

2. Check the exit code. Terrascan does not use the usual `0`/`1` split:

   ```bash
   echo $?
   ```

   You should see: `3` when violations were found with no scan errors (`0` means clean). This is why a naive `terrascan scan || exit 1` behaves differently from what you might expect — the non-zero status is what a CI gate keys on, and the kit's [policy-as-code workflow script](../../terrascan/scripts/policy-as-code-workflow.sh) parses the JSON and counts findings explicitly rather than trusting the raw exit code.

3. Get machine-readable output so you can filter by severity:

   ```bash
   terrascan scan -d . -o json | jq '.results.violations[] | {rule: .rule_name, severity: .severity, file: .file}'
   ```

   You should see: one JSON object per violation with `rule`, `severity`, and `file` fields. The `--severity` flag filters the printed table but does not change the exit code, so parse the JSON when you need to gate on a specific severity.

4. Put Terrascan next to Checkov on the same file. Run Checkov against it:

   ```bash
   checkov --framework terraform -d .
   ```

   You should see: Checkov's own findings with `CKV_AWS_*` IDs. The two tools use different rule libraries, so they will not agree on every finding — the kit's comparison doc, [Terrascan vs Checkov](../../terrascan/docs/terrascan-vs-checkov-terraform-iac-scanning.md), lays out where each adds value: Terrascan leans on Rego policy-as-code and multi-format coverage, Checkov on plan-file scanning and SARIF for the GitHub Security tab. Treat the union of both tools' findings as your baseline while you tune rules.

## Exercise
Working alone, in a directory with a misconfigured Terraform file:

1. Run `terrascan scan -d .` and write down the highest-severity violation it reports and its rule ID.
2. Run `terrascan scan -d . -o json` and use `jq` to list only the `HIGH` violations.
3. Run `checkov --framework terraform -d .` on the same file and write down one finding Checkov reports that Terrascan did not, or vice versa.
4. In two or three sentences, say which tool you'd gate a PR on for this file and why, referencing the exit-code behavior you saw in step 2 of the walkthrough.

Do not paste the solution into the lesson file.

## Check your work
```bash
terrascan scan -d . -o json | jq '.results.violations | length'
```
The command prints a count greater than `0` for a misconfigured file, and `terrascan scan -d . ; echo $?` prints a non-zero exit status (`3` for violations-only). Your written comparison names at least one finding the two tools disagree on and states the exit code Terrascan returned.

## Common mistakes
- Expecting exit `1` for violations — Terrascan returns `3` for violations-only, `4` for errors-only, and `5` for both, so a gate that checks `== 1` never fires.
- Trusting `--severity high` to make the run pass — it filters the displayed table but the exit code still reflects all violations; parse the JSON to gate on one severity.
- Assuming the first scan hung — Terrascan downloads its policy set on the first `scan` with no progress output; re-run with `--log-level debug` if you want to see it working.

## Next
[Run the Terraform code with OpenTofu](06-opentofu-optional.md)