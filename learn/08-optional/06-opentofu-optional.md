---
last_verified: 2026-12-04
tool_version: n/a
sources: []
---
# Run the Terraform code with OpenTofu

In the previous lesson you ran the full Terraform loop — init, plan, apply, a second plan that reported no changes, and a clean destroy — against a `null_resource` config and a remote-state backend. OpenTofu is a drop-in, open-source fork of Terraform: the HCL you already wrote runs unchanged, only the binary and its `tofu` command differ. In this lesson you apply that same configuration with OpenTofu and note exactly where the two tools agree and where they diverge.

## What you'll learn
- Apply the same configuration with OpenTofu and note the differences

## Before you start
- [Plan, apply and destroy with remote state](../04-iac/03-terraform-plan-apply-destroy.md) — the Terraform loop and the `null_resource` config you'll re-run here; you need the `main.tf` and the init/plan/apply/destroy flow from it.
- [OpenTofu — quick primer](../../opentofu/notes/0000-primer-opentofu.md) — what OpenTofu is and why it exists as a Terraform fork.
- `tofu` must be installed. Confirm it with `tofu version`.

## Walkthrough

1. Recreate the config from the previous lesson in a fresh directory. Save it as `main.tf`:

   ```hcl
   resource "null_resource" "sample_app" {
     provisioner "local_exec" {
       command = "echo 'sample-app-configured' > app-config.txt"
     }
   }
   ```

   This is byte-for-byte the config the previous lesson used with Terraform. `null_resource` is built into the tool, so no provider download is needed.

2. Initialize the working directory with OpenTofu:

   ```bash
   tofu init
   ```

   You should see: `OpenTofu has been successfully initialized.`

   Compare this line with Terraform's `Terraform has been successfully initialized.` — the wording tracks the binary name, and everything else about the step is the same.

3. Preview what OpenTofu will create:

   ```bash
   tofu plan
   ```

   You should see: a plan that will add one resource (`null_resource.sample_app`), in the same format Terraform produces.

4. Apply the configuration:

   ```bash
   tofu apply -auto-approve
   ```

   You should see: `null_resource.sample_app: Creating...`, then `Creation complete`, then `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.`

   Confirm `app-config.txt` now exists and contains `sample-app-configured` — the same file the Terraform run produced.

5. Run `tofu plan` again to confirm idempotence:

   ```bash
   tofu plan
   ```

   You should see: `No changes. Your infrastructure matches the configuration.`

   Applying the same config twice does not create duplicate resources, exactly as it did under Terraform.

6. Note the differences in one place. The config, the plan format, the apply output and the idempotence check are identical to Terraform — the only changes are the command name (`tofu` instead of `terraform`) and the tool's own name in the status lines. That is the point of a drop-in fork: your existing `.tf` files and state move over without rewriting. The differences you would actually hit show up at the edges — provider and backend compatibility — which the migration notes in `opentofu/docs/open-tofu-vs-terraform-migration-decision-matrix.md` cover; the core loop is unchanged.

7. Destroy everything cleanly:

   ```bash
   tofu destroy -auto-approve
   ```

   You should see: `null_resource.sample_app: Destroying...`, then `Destruction complete`, then `Destroy complete! Resources: 1 destroyed.`

   Confirm `app-config.txt` is gone and `tofu plan` shows one resource to add again.

## Exercise
Working alone, in a fresh directory:

1. Copy the two-`null_resource` config you wrote in the previous lesson's exercise (or write a new one with two `null_resource` resources, each using `local_exec` to write a different file).
2. Run `tofu init`, `tofu plan`, and `tofu apply -auto-approve`.
3. Run `tofu plan` again and confirm it reports no changes.
4. Write two or three sentences comparing the OpenTofu output to the Terraform output you saw in the previous lesson — call out what is identical and what differs.
5. Run `tofu destroy -auto-approve` and confirm both files are removed.

Do not paste the solution into the lesson file.

## Check your work
```bash
tofu init
tofu plan
tofu apply -auto-approve
tofu plan
tofu destroy -auto-approve
```
`tofu init` reports `OpenTofu has been successfully initialized.`; `tofu plan` before apply shows resources to add; `tofu apply -auto-approve` creates them; the second `tofu plan` reports `No changes.`; `tofu destroy -auto-approve` removes everything and reports `Destroy complete!`. Your written comparison names at least one identical element and the command-name difference.

## Common mistakes
- Running `terraform` out of habit — the config is compatible, but you must invoke the `tofu` binary to actually exercise OpenTofu.
- Forgetting `tofu init` before `tofu plan` — plan fails until the directory is initialized, just as it does with Terraform.
- Assuming every Terraform feature is present — provider and backend edge cases can differ; check the migration matrix before moving a complex config.

## Next
[Runtime enforcement with Tetragon](07-tetragon-optional.md)