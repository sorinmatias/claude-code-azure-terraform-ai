---
description: Terraform coding rules and best practices
globs: ["**/*.tf", "**/*.tfvars", "**/*.tftest.hcl"]
---

# Terraform Rules

## Code Structure
- Module layout: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`
- Use `locals.tf` for complex expressions — keep `main.tf` readable
- Use `data.tf` for data sources — separate from resource definitions
- Keep files under 150 lines — split by resource type if larger

## Variables
- Always declare explicit types — `string`, `number`, `bool`, `list(string)`, `map(string)`, `object({...})`
- Never use `type = any`
- Add `description` to every variable
- Use `validation` blocks for values with constraints (e.g., allowed SKUs, regions)
- Sensitive variables: mark with `sensitive = true`

## Resources
- Prefer `for_each = { for item in var.items : item.name => item }` over `count`
- Use `moved` blocks when renaming/moving resources — never direct state manipulation
- Add `lifecycle { prevent_destroy = true }` to production stateful resources
- Sort arguments alphabetically (exception: `resource_group_name` and `location` first)
- Use `depends_on` sparingly — prefer implicit dependencies via references

## Naming Conventions
```hcl
# Resource naming pattern: {prefix}-{workload}-{environment}-{region}-{instance}
resource "azurerm_resource_group" "this" {
  name     = "rg-${var.workload}-${var.environment}-${var.location_short}"
  location = var.location
}
```

## State Management
- Remote state: Azure Storage Account backend (never local state in production)
- State locking: enabled via lease mechanism
- Use `terraform_remote_state` data source sparingly — prefer outputs via variable passing

## Provider Pinning
```hcl
terraform {
  required_version = ">= 1.6.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}
```

## AVM (Azure Verified Modules) First
- Before writing a new module, check: https://aka.ms/AVM
- If an AVM module exists, use it — don't reinvent
- When extending AVM modules, use composition (not modification)

## Testing
1. `terraform validate` — always, before any commit
2. `terraform fmt -check` — enforce in CI
3. `checkov -d . --framework terraform` — security baseline
4. Native Terraform tests (`*.tftest.hcl`) for unit testing
5. Terratest for integration tests requiring real Azure resources

## What NOT to Do
- No `terraform destroy` without explicit human approval
- No inline `provisioner` blocks — use cloud-init or Azure extensions instead
- No `null_resource` unless absolutely no alternative exists
- No hardcoded subscription IDs, tenant IDs, or resource IDs
