---
description: Run a full Terraform plan workflow — validate, format check, plan, and summarise findings
argument-hint: "[environment] [var-file-path]"
---

Run a complete Terraform plan workflow for this directory.

Steps:
1. Run `terraform validate` and fix any errors
2. Run `terraform fmt -check -recursive` and report any formatting issues
3. Run `terraform plan -out=tfplan` with the var file if provided: `$ARGUMENTS`
4. Analyse the plan output and summarise:
   - Resources to be **created** (count)
   - Resources to be **modified** (count, list the changes)
   - Resources to be **destroyed** (count, flag these prominently)
   - Any potential issues or unexpected changes
5. Flag any:
   - Destructive changes (destroy/recreate) with [WARNING]
   - Security-relevant changes (RBAC, network rules, public access) with [SECURITY]
   - Cost-impacting changes (new expensive SKUs, increased capacity) with [COST]

Environment/var-file argument: `$ARGUMENTS`

If no argument provided, use `environments/dev.tfvars` if it exists, otherwise plan without var file.
