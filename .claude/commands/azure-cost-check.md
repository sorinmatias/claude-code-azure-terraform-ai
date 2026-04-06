---
description: Estimate cost impact of Terraform changes using Infracost and Azure pricing knowledge
argument-hint: "[var-file]"
---

Perform a cost analysis of the Terraform configuration in the current directory.

Steps:
1. If infracost is available: `infracost breakdown --path . $ARGUMENTS --format table`
2. If infracost is not available, analyse the Terraform code manually:
   - Identify all billable resources (VMs, AKS, databases, storage, networking)
   - For each resource, identify the SKU/tier/size
   - Flag any notably expensive configurations:
     * VMs larger than Standard_D4s_v5
     * AKS system pools with more than 3 nodes
     * Premium storage without clear justification
     * Zone-redundant configs (3x cost) in dev/test environments
     * Global/premium CDN without clear justification
     * ExpressRoute circuits
     * Azure Firewall (premium tier)

3. Provide:
   - Estimated monthly cost range (if determinable)
   - Top 3 cost drivers
   - Cost optimisation opportunities:
     * Right-sizing suggestions
     * Reserved Instance candidates (resources running 24/7)
     * Dev/test environment optimisations (auto-shutdown, smaller SKUs)
     * Azure Hybrid Benefit opportunities

4. Flag resources missing cost centre tags

Var file argument: `$ARGUMENTS`
