---
description: Full Terraform validation — syntax, format, security scan, and AVM compliance check
---

Run a comprehensive validation of all Terraform code in the current directory.

Steps:
1. `terraform init -backend=false` (skip backend for validation)
2. `terraform validate` — report all errors
3. `terraform fmt -check -recursive` — list files needing formatting
4. If checkov is available: `checkov -d . --framework terraform --quiet` — list failed checks
5. If tfsec is available: `tfsec . --minimum-severity HIGH` — list security issues
6. Check for common issues:
   - Variables missing `type` declarations
   - Resources missing required tags (`environment`, `owner`, `cost_center`, `managed_by`)
   - Hardcoded values that should be variables (regions, subscription IDs, etc.)
   - Provider versions not pinned
   - Missing `outputs.tf` or `variables.tf` in modules

Present a concise summary with counts: ✅ Passed / ❌ Failed / ⚠️ Warnings
List each issue with file path and line number where possible.
