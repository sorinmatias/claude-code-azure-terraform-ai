# Azure Naming Conventions

## Format
`{resource_type}-{workload}-{environment}-{location_short}-{instance}`

## Resource Type Prefixes (Azure CAF)

| Resource | Prefix | Example |
|----------|--------|---------|
| Resource Group | `rg-` | `rg-platform-prod-uks-001` |
| Virtual Network | `vnet-` | `vnet-hub-prod-uks-001` |
| Subnet | `snet-` | `snet-aks-prod-uks-001` |
| Network Security Group | `nsg-` | `nsg-aks-prod-uks-001` |
| Route Table | `rt-` | `rt-spoke-prod-uks-001` |
| Azure Firewall | `afw-` | `afw-hub-prod-uks-001` |
| Public IP | `pip-` | `pip-afw-prod-uks-001` |
| Virtual Network Gateway | `vgw-` | `vgw-hub-prod-uks-001` |
| Load Balancer | `lbe-` (external) / `lbi-` (internal) | `lbi-aks-prod-uks-001` |
| AKS Cluster | `aks-` | `aks-platform-prod-uks-001` |
| AKS Node Pool | no prefix | `system`, `user001` |
| App Service Plan | `asp-` | `asp-api-prod-uks-001` |
| App Service / Web App | `app-` | `app-api-prod-uks-001` |
| Function App | `func-` | `func-events-prod-uks-001` |
| Container Registry | `cr` | `crplatformprod001` (no hyphens) |
| Key Vault | `kv-` | `kv-platform-prod-uks-001` |
| Storage Account | `st` | `stplatformprod001` (no hyphens, max 24 chars) |
| Log Analytics Workspace | `log-` | `log-platform-prod-uks-001` |
| Application Insights | `appi-` | `appi-api-prod-uks-001` |
| Managed Identity | `id-` | `id-aks-prod-uks-001` |
| Service Bus | `sb-` | `sb-events-prod-uks-001` |
| Event Hub Namespace | `evhns-` | `evhns-platform-prod-uks-001` |
| API Management | `apim-` | `apim-platform-prod-uks-001` |
| SQL Server | `sql-` | `sql-platform-prod-uks-001` |
| SQL Database | `sqldb-` | `sqldb-platform-prod-uks-001` |
| CosmosDB | `cosmos-` | `cosmos-platform-prod-uks-001` |
| Azure Monitor Action Group | `ag-` | `ag-critical-prod-uks-001` |
| Azure Policy Assignment | `pa-` | `pa-deny-public-storage-prod` |

## Location Short Codes
| Region | Code |
|--------|------|
| UK South | `uks` |
| UK West | `ukw` |
| West Europe | `weu` |
| North Europe | `neu` |
| East US | `eus` |
| East US 2 | `eus2` |
| West US 2 | `wus2` |
| Central US | `cus` |
| Australia East | `aue` |

## Environment Codes
| Environment | Code |
|-------------|------|
| Development | `dev` |
| Staging/UAT | `staging` |
| Production | `prod` |
| Sandbox | `sbx` |
| DR | `dr` |

## Special Cases

### Storage Account Naming
Storage accounts cannot contain hyphens and max 24 chars:
```hcl
# Use replace() to remove hyphens
name = replace("st${var.workload}${var.environment}${local.location_short}001", "-", "")
# Result: stplatformprod001uks
```

### Global Resources (no region in name)
For globally-scoped resources like Azure Front Door, Traffic Manager:
`{resource_type}-{workload}-{environment}-{instance}`

### AKS-Related Resources
AKS creates its own resource group (node resource group):
`rg-aks-nodepools-{cluster_name}` (custom naming via `node_resource_group`)
