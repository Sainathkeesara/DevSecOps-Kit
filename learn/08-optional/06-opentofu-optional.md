---
last_verified: 2026-12-04
tool_version: n/a
sources: []
---

# Run the Terraform code with OpenTofu

You just ran the full init → plan → apply → destroy loop with Terraform in the previous lesson. OpenTofu is an open-source fork of Terraform, so the same HCL configuration runs under `tofu` with almost no changes — `tofu init`, `tofu plan`, `tofu apply`, and `tofu destroy` mirror the Terraform commands one-for-one. This lesson runs that same loop with OpenTofu and notes where the two tools differ.

## What you'll learn

- Apply the same configuration with OpenTofu and note the differences

## Before you start

- [Plan, apply and destroy with remote state](../04-iac/03-terraform-plan-apply-destroy.md) — the init/plan/apply/destroy loop, idempotence, remote state, and locking you'll repeat here with OpenTofu instead of Terraform
- OpenTofu installed. Confirm it with `tofu --version`.

## Walkthrough

1. Create a working directory and a small infrastructure config. Save it as `main.tf`:

   ```hcl
   resource "null_resource" "sample_app" {
     provisioner "local_exec" {
       command = "echo 'sample-app-configured' > app-config.txt"
     }
   }
   ```

   `null_resource` is built in, so this runs without downloading any provider — exactly like the Terraform version of this exercise.

2. Initialize the working directory. OpenTofu reads the config and sets up local state storage:

   ```bash
   tofu init
   ```

   You should see a success message reporting that initialization completed (OpenTofu prints the same "successfully initialized" style message Terraform does, with the tool name swapped).

3. Preview what OpenTofu will create:

   ```bash
   tofu plan
   ```

   You should see a plan that will add one resource (`null_resource.sample_app`).

4. Apply the configuration:

   ```bash
   tofu apply -auto-approve
   ```

   You should see `null_resource.sample_app: Creating...`, then `Creation complete`, then `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.`

   Confirm `app-config.txt` now exists and contains `sample-app-configured`.

5. Run `tofu plan` again. Because the infrastructure already matches the configuration, OpenTofu reports nothing to change:

   ```bash
   tofu plan
   ```

   You should see: `No changes. Your infrastructure matches the configuration.`

   That's idempotence — applying the same config twice doesn't create duplicate resources.

6. Destroy everything cleanly:

   ```bash
   tofu destroy -auto-approve
   ```

   You should see `null_resource.sample_app: Destroying...`, then `Destruction complete`, then `Destroy complete! Resources: 1 destroyed.`

   Confirm `app-config.txt` is gone and `tofu plan` now shows one resource to add again.

## How OpenTofu differs from Terraform

| | Terraform (previous lesson) | OpenTofu (this lesson) |
|---|---|---|
| Command prefix | `terraform init`, `terraform plan`, … | `tofu init`, `tofu plan`, … |
| State file | `terraform.tfstate` | `terraform.tfstate` (same file name) |
| Licensing | HashiCorp, BSL from 1.5+ | MPL 2.0, Linux Foundation |
| Configuration language | HCL | HCL — drop-in compatible |

The config you just ran is identical to the Terraform one — same `null_resource`, same `local_exec`, same `tofu plan`/`tofu apply` flow. OpenTofu keeps state locking and remote backends the same way Terraform does (S3 + DynamoDB, or any compatible backend), so the `backend.hcl` step from the previous lesson transfers unchanged: swap `terraform init -backend-config=backend.hcl` for `tofu init -backend-config=backend.hcl`.

## Exercise

Working alone, in a fresh directory:

1. Write a `main.tf` that creates two `null_resource` resources, each using `local_exec` to write a different file.
2. Run `tofu init`, `tofu plan`, and `tofu apply -auto-approve`.
3. Run `tofu plan` again and confirm it reports no changes.
4. Run `tofu destroy -auto-approve` and confirm both files are removed.

Do not paste the solution into the lesson file.

## Check your work

```bash
tofu init
tofu plan
tofu apply -auto-approve
tofu plan
tofu destroy -auto-approve
```

`tofu init` initializes; `tofu plan` before apply shows resources to add; `tofu apply -auto-approve` creates them; the second `tofu plan` reports `No changes.`; `tofu destroy -auto-approve` removes everything and reports `Destroy complete!`.

## Common mistakes

- Running `terraform plan` instead of `tofu plan` — OpenTofu's CLI is `tofu`, not `terraform`. The commands are the same, only the tool name changes.
- Forgetting `tofu init` before `tofu plan` — plan fails until the backend and providers are initialized.
- Editing `terraform.tfstate` by hand — state is OpenTofu's private record; change infrastructure through config and apply, never by editing state directly.

## Next

[Runtime enforcement with Tetragon](07-tetragon-optional.md)