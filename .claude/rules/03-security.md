---
description: Security rules for infrastructure code
globs: ["**/*.tf", "**/*.bicep", "**/*.yaml", "**/*.yml", "**/*.json"]
---

# Security Rules

## Secrets Management
- NEVER store secrets in `.tf` files, `.tfvars`, or any file committed to git
- Use `sensitive = true` on all variables that hold secret values
- Use Azure Key Vault references in pipeline variables
- Reference secrets via: `data "azurerm_key_vault_secret" "this" {}`
- Use `AZURE_CLIENT_SECRET` as environment variable, not in code

## Encryption
- Storage: `min_tls_version = "TLS1_2"`, `https_traffic_only = true`
- At-rest encryption: use Customer Managed Keys (CMK) for sensitive data
- Key Vault: `soft_delete_retention_days = 90`, `purge_protection_enabled = true`
- Disks: `encryption_settings` enabled for sensitive workloads

## Network Security
- Default deny all inbound NSG rules
- No `*` in NSG source address prefix for production
- No `0.0.0.0/0` in route tables pointing to internet without firewall
- Storage accounts: `network_rules.default_action = "Deny"` with explicit IP/VNet allowlist

## Identity Security
- No client secrets with expiry > 1 year
- Service connections in Azure DevOps use Workload Identity Federation (not client secret)
- No Global Administrator or Owner at subscription level for automation accounts

## Checkov Baseline Controls (must pass)
```
CKV_AZURE_3   - Ensure that 'Enable auditing' is set to 'On' for SQL servers
CKV_AZURE_7   - Ensure that 'OS disk' are encrypted
CKV_AZURE_13  - Ensure App Service Authentication is set up
CKV_AZURE_35  - Ensure default action is set to Deny on Key Vault firewall
CKV_AZURE_41  - Ensure the key vault is recoverable
CKV_AZURE_50  - Ensure AKS cluster has an attached monitoring workspace
CKV_AZURE_84  - Ensure AKS cluster nodes use disk encryption
CKV_AZURE_131 - Ensure Storage Account uses private endpoint
CKV_AZURE_175 - Ensure Storage Account min TLS is 1.2
```

## Pre-commit Checks
```bash
# Run before every commit involving .tf files
terraform validate
terraform fmt -check -recursive
checkov -d . --framework terraform --quiet
tfsec . --minimum-severity MEDIUM
```

## What Triggers Immediate Escalation
- Any resource with `public_network_access_enabled = true` in production
- Any role assignment to `Owner` or `Contributor` at subscription scope
- Any storage account without private endpoint in production
- Any Key Vault without purge protection
