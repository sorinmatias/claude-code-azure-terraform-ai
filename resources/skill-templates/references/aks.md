# AKS Platform Patterns

## AVM Module (use this first)
```hcl
module "aks" {
  source  = "Azure/avm-res-containerservice-managedcluster/azurerm"
  version = "~> 0.3"

  name                = "aks-${var.workload}-${var.environment}-${local.location_short}-001"
  resource_group_name = azurerm_resource_group.this.name
  location            = azurerm_resource_group.this.location

  kubernetes_version  = var.kubernetes_version
  private_cluster_enabled = true

  default_node_pool = {
    name       = "system"
    vm_size    = "Standard_D4s_v5"
    node_count = 3
    zones      = ["1", "2", "3"]
  }

  network_profile = {
    network_plugin      = "azure"
    network_plugin_mode = "overlay"
    dns_service_ip      = "172.16.0.10"
    service_cidr        = "172.16.0.0/16"
  }

  identity = {
    type = "UserAssigned"
    user_assigned_identities = {
      (azurerm_user_assigned_identity.aks.id) = {}
    }
  }

  oidc_issuer_enabled       = true
  workload_identity_enabled = true

  tags = var.tags
}
```

## Mandatory Configuration

### Private Cluster
```hcl
private_cluster_enabled             = true
private_cluster_public_fqdn_enabled = false
```

### OIDC + Workload Identity (not pod identity — deprecated)
```hcl
oidc_issuer_enabled       = true
workload_identity_enabled = true
```

### CNI Overlay (preferred over basic Azure CNI)
```hcl
network_profile {
  network_plugin      = "azure"
  network_plugin_mode = "overlay"
  pod_cidr            = "10.244.0.0/16"  # doesn't overlap with VNet
  service_cidr        = "172.16.0.0/16"
  dns_service_ip      = "172.16.0.10"
}
```

### Auto-upgrade (patch channel recommended)
```hcl
automatic_upgrade_channel    = "patch"
node_os_upgrade_channel      = "NodeImage"
```

### Monitoring (Azure Monitor managed)
```hcl
monitor_metrics {
  annotations_allowed = null
  labels_allowed      = null
}
# Plus: enable oms_agent for log analytics
oms_agent {
  log_analytics_workspace_id      = var.log_analytics_workspace_id
  msi_auth_for_monitoring_enabled = true
}
```

## Node Pool Strategy

### System Node Pool
```hcl
default_node_pool {
  name                 = "system"
  vm_size              = "Standard_D4s_v5"
  min_count            = 3
  max_count            = 5
  enable_auto_scaling  = true
  availability_zones   = ["1", "2", "3"]
  os_disk_type         = "Ephemeral"   # Better performance, lower cost
  node_labels = {
    "kubernetes.azure.com/mode" = "system"
  }
  node_taints = ["CriticalAddonsOnly=true:NoSchedule"]
}
```

### User Node Pools
```hcl
resource "azurerm_kubernetes_cluster_node_pool" "workloads" {
  name                  = "user001"
  kubernetes_cluster_id = azurerm_kubernetes_cluster.this.id
  vm_size               = "Standard_D8s_v5"
  min_count             = 2
  max_count             = 20
  enable_auto_scaling   = true
  availability_zones    = ["1", "2", "3"]
  os_disk_type          = "Ephemeral"
  mode                  = "User"
}
```

## Security Configuration

### Defender for Containers
```hcl
microsoft_defender {
  log_analytics_workspace_id = var.log_analytics_workspace_id
}
```

### API Server Access (private cluster with authorised ranges for ops)
```hcl
api_server_access_profile {
  authorized_ip_ranges = var.api_server_authorized_ip_ranges
  subnet_id            = var.api_server_subnet_id  # private cluster only
}
```

## Common Pitfalls
1. `count` in node pools → use `for_each` to avoid accidental deletion on reorder
2. Don't use `kubernetes_version` in node pools unless you need to pin separately
3. `os_disk_type = "Ephemeral"` fails if VM SKU doesn't support it — check cache disk size
4. CNI Overlay pod CIDR must not overlap with VNet address space
5. Private DNS zone must be in same subscription or linked appropriately
