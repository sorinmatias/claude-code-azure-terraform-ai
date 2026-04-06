---
description: Run a comprehensive security scan on Terraform code — Checkov, tfsec, secret detection, and manual review
---

Run a comprehensive security scan on all Terraform code in the current directory.

## Step 1: Automated Scanning
```bash
# Checkov (most comprehensive)
checkov -d . --framework terraform --output cli

# tfsec (fast, Terraform-focused)  
tfsec . --minimum-severity MEDIUM

# Look for secrets
grep -r "password\s*=\s*\"" . --include="*.tf" | grep -v "sensitive"
grep -r "secret\s*=\s*\"" . --include="*.tf" | grep -v "sensitive"
grep -r "key\s*=\s*\"[A-Za-z0-9+/]{20,}" . --include="*.tf"
```

## Step 2: Manual Review
Check for:

**Critical (block deployment)**
- Hardcoded secrets, tokens, connection strings
- Storage accounts with `public_network_access_enabled = true`
- Key Vaults without `purge_protection_enabled = true`
- NSG rules with `*` as source for inbound
- SQL/databases without firewall restrictions

**High (fix before production)**
- Missing diagnostic settings on any resource
- Resources without private endpoints in networking context
- RBAC assignments to `Owner` or `Contributor` at subscription scope
- Missing `soft_delete_enabled = true` on Key Vaults and Storage

**Medium (fix soon)**
- Missing `tags` on any resource
- TLS version < 1.2 on any resource
- Missing backup/retention policies
- Auto-scaling not configured on scalable resources

## Step 3: Compliance Check
Verify against CIS Azure Benchmark critical controls.

## Output Format
Provide:
1. Executive summary (one paragraph)
2. Critical findings table (must fix before any deployment)
3. High findings table (fix before production)
4. Medium findings (fix in next sprint)
5. All-clear items (what's already compliant)
