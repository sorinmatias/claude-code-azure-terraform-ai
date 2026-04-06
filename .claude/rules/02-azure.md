---
description: Azure-specific rules and best practices
globs: ["**/*.tf", "**/*.bicep", "**/*.json", "**/*.yaml", "**/*.yml"]
---

# Azure Rules

## Identity & Access
- Use **Managed Identities** over Service Principals wherever possible
- System-assigned MI for single-resource use; User-assigned MI for shared identity
- Apply least-privilege RBAC — check if a built-in role fits before creating custom
- Use Azure AD groups for role assignments — never assign roles to individual users in Terraform
- Prefer `azurerm_role_assignment` with `principal_id` from MI/group, not hardcoded object IDs

## Networking
- All production PaaS services use **Private Endpoints** — no public access
- NSG rules: deny all inbound by default, allow only what is explicitly needed
- Use Azure Private DNS Zones with private endpoints
- Hub-spoke topology: all traffic through Azure Firewall or NVA
- UDRs for forced tunneling in spoke VNets

## Tagging Strategy (mandatory)
```hcl
tags = {
  environment  = var.environment           # dev, staging, prod
  workload     = var.workload_name
  owner        = var.owner_email
  cost_center  = var.cost_center
  managed_by   = "terraform"
  repo         = "github.com/org/repo"
}
```

## Security Defaults
- Enable **Defender for Cloud** for all subscriptions (at minimum Free tier)
- Enable **diagnostic settings** → Log Analytics workspace for all resources
- Enable **soft delete** and **purge protection** on Key Vaults
- Enable **versioning** and **soft delete** on Storage Accounts
- Use `https_only = true` and `min_tls_version = "TLS1_2"` on web/storage

## Azure Policy
- Apply policies at Management Group level for organization-wide governance
- Use **deny** effects for critical controls (e.g., no public IPs, encryption required)
- Use **audit** effects for monitoring before enforcing
- Document policy exemptions with business justification

## Resource Naming (Azure CAF)
Follow Azure Cloud Adoption Framework naming: `{resource-type}-{workload}-{env}-{region}-{instance}`

| Resource | Pattern | Example |
|----------|---------|---------|
| Resource Group | `rg-` | `rg-platform-prod-uks-001` |
| AKS Cluster | `aks-` | `aks-platform-prod-uks-001` |
| Key Vault | `kv-` | `kv-platform-prod-uks-001` |
| Storage Account | `st` | `stplatformprod001` |
| Virtual Network | `vnet-` | `vnet-hub-prod-uks-001` |
| Log Analytics | `log-` | `log-platform-prod-uks-001` |

## Regions (short codes for naming)
- `uksouth` → `uks`
- `ukwest` → `ukw`
- `westeurope` → `weu`
- `northeurope` → `neu`
- `eastus` → `eus`
- `westus2` → `wus2`

## AKS Specific
- Enable OIDC issuer and Workload Identity (not pod identity)
- Use Azure CNI Overlay or Cilium — not basic kubenet
- Enable cluster auto-upgrader with `patch` channel for node pools
- Use dedicated system node pool + separate user node pools
- Enable Azure Monitor managed Prometheus + Grafana
