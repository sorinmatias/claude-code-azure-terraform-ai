# CLAUDE.md Template: Terraform Module

Copy this to any Terraform module directory and customise.

---

# Module: [Module Name]

## Purpose
[What this module creates and why. One paragraph.]

## Tech Stack
- Terraform >= 1.6
- AzureRM Provider ~> 4.0
- [Other providers if any]

## Key Resources Created
- [Resource 1]: [what it does]
- [Resource 2]: [what it does]

## Architecture Notes
[Any non-obvious design decisions. Reference ADRs if applicable.]

## Coding Rules for This Module

### Required Variable Conventions
- All variables must have `type` and `description`
- Use `validation` blocks for: location values, SKU names, environment names
- Sensitive variables marked with `sensitive = true`

### Resource Naming
```hcl
# Pattern: {prefix}-{workload}-{environment}-{location_short}-{instance}
name = "${var.prefix}-${var.workload_name}-${var.environment}-${local.location_short}"
```

### Required Tags
```hcl
tags = merge(var.tags, {
  module      = "module-name"
  module_ver  = "1.0.0"
})
```

### Key Variables
| Variable | Type | Description |
|----------|------|-------------|
| `workload_name` | string | Workload identifier |
| `environment` | string | dev/staging/prod |
| `location` | string | Azure region |
| `tags` | map(string) | Resource tags |

## Common Operations

```bash
# Init
terraform init

# Plan against dev
terraform plan -var-file=../../environments/dev.tfvars -out=tfplan

# Apply
terraform apply tfplan

# Format
terraform fmt -recursive

# Validate
terraform validate

# Security scan
checkov -d . --framework terraform

# Generate docs
terraform-docs markdown table . > README.md
```

## Testing

```bash
# Run native Terraform tests
terraform test

# Run Terratest (requires Go)
cd tests/ && go test -v -timeout 30m
```

## DO NOT
- Hardcode subscription IDs, tenant IDs, or resource IDs
- Use `count` for resources where `for_each` makes more sense
- Add abstractions not requested
- Modify variable names without checking consumers

## Related Modules
- [Link to dependent modules]

## AVM Status
- [ ] AVM equivalent exists: [link]
- [ ] This IS an AVM-compliant module
- [ ] Custom module (no AVM equivalent available)
