# Module 06: Terraform IaC Mastery with Claude Code

**Time investment:** 5-6 hours | **Level:** Intermediate → Advanced

## Real Results You Can Expect

From Martin Konicek's 6-month honest retrospective (Azure + Terraform):

| Task | Speedup |
|------|---------|
| Writing new resource blocks | 4-5x faster |
| Extracting modules from existing code | 3-4x faster |
| Writing Pytest/Terratest fixtures | 4x faster |
| Understanding unfamiliar Terraform code | 3x faster |
| Architectural decisions | 1.1x (minimal — human judgement still needed) |

**Key insight:** *"Claude Code amplifies execution. It does not replace judgement."*

---

## 1. The Core Workflow: Diff-First

The most powerful workflow for Terraform:

**Step 1:** Ask for the plan/diff
```
> What changes would you make to add private endpoint support to this storage module? Show me the diff without making any changes.
```

**Step 2:** Review and refine the diff
```
> Change line 45 to use azurerm_private_dns_zone_virtual_network_link instead. Show updated diff.
```

**Step 3:** Apply
```
> Apply those changes.
```

Why: Once you have a concrete diff, conversations become precise. You're editing a known change, not chasing a vague conversation.

---

## 2. Module Development Workflow

### Creating a New Module from Scratch (AVM-First)

```bash
claude --agent=avm-validator

# Step 1: Check AVM
> I need a module for Azure Container Registry. Check AVM first.
[Agent finds: Azure/avm-res-containerregistry-registry/azurerm]

# Step 2: Use AVM
> Show me how to use the AVM module for ACR with:
> - Premium SKU
> - Private endpoint
> - Geo-replication to ukwest
> - Admin account disabled
> - Customer managed key

# Step 3: If no AVM module, build from scratch with AVM standards
> Build a Terraform module for [resource] following AVM specifications.
> Include: main.tf, variables.tf, outputs.tf, versions.tf, README.md, examples/basic/
```

### Module Refactoring Pattern
```bash
claude --agent=terraform-engineer

> Read modules/legacy-aks/ (our old custom AKS module).
> Compare it to the AVM module Azure/avm-res-containerservice-managedcluster/azurerm.
> Create a migration plan that:
> 1. Lists all inputs our module has vs AVM equivalents
> 2. Lists inputs with no AVM equivalent (we need to extend)
> 3. Lists outputs mapping
> 4. Proposes a wrapper module approach to avoid breaking consumers
> 5. Estimates migration effort

# After reviewing the plan:
> Implement the wrapper module approach. 
> Do NOT change the input/output interface — downstream modules depend on it.
```

---

## 3. State Management with Claude Code

### Understanding Existing State
```bash
terraform state list | claude -p "categorise these resources by type and environment. Flag any that look like they might be orphaned."

terraform show -json | claude -p "show me all resources with public_network_access_enabled or public_ip_address set"
```

### Planning State Operations
```bash
claude

> I need to refactor our Terraform to move resources from the root module into a modules/ structure.
> Current state has: [paste terraform state list output]
> Planned new structure: [describe]
>
> Generate the `moved` blocks needed in Terraform 1.6+ syntax.
> Do NOT generate terraform state mv commands — we want moved blocks in code.
```

### Import Existing Resources
```bash
claude --agent=terraform-engineer

> I need to import an existing Azure Key Vault into Terraform.
> Resource ID: /subscriptions/xxx/resourceGroups/rg-platform/providers/Microsoft.KeyVault/vaults/kv-platform-prod
>
> 1. Write the import block (Terraform 1.5+)
> 2. Generate the resource configuration that matches the existing resource
> 3. Create a plan to validate the import won't cause drift
```

---

## 4. Testing Terraform with Claude Code

### Native Terraform Tests (1.6+)

```bash
claude --agent=terraform-engineer

> Write Terraform test cases for our AKS module (modules/aks/).
> Tests should cover:
> 1. Valid input combinations succeed
> 2. Invalid SKU rejected by validation
> 3. Private cluster flag correctly configures network profile
> 4. Required outputs are all present
> Use native Terraform test syntax (.tftest.hcl).
```

**Example output Claude would generate:**
```hcl
# modules/aks/tests/aks_basic_test.tftest.hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

variables {
  name                = "aks-test-001"
  resource_group_name = "rg-test"
  location            = "uksouth"
  kubernetes_version  = "1.31"
  node_count          = 1
  vm_size             = "Standard_D2s_v5"
}

run "basic_aks_creation" {
  command = plan

  assert {
    condition     = azurerm_kubernetes_cluster.this.name == "aks-test-001"
    error_message = "AKS cluster name mismatch"
  }

  assert {
    condition     = azurerm_kubernetes_cluster.this.private_cluster_enabled == true
    error_message = "AKS must be private cluster"
  }
}
```

### Terratest (Go-based integration tests)
```bash
claude --agent=terraform-engineer

> Write Terratest tests for our AKS module.
> Tests should:
> 1. Deploy a minimal AKS cluster to Azure (dev subscription)
> 2. Verify it's reachable via private endpoint
> 3. Verify OIDC issuer URL is set
> 4. Destroy after test
> Use Terratest conventions and our AZURE_SUBSCRIPTION_ID env var.
```

---

## 5. CI/CD Pipeline for Terraform

### GitHub Actions Terraform Pipeline

```bash
claude

> Create a GitHub Actions workflow for our Terraform modules that:
> 1. On PR: terraform validate, fmt check, Checkov scan, tfsec scan, Infracost comment
> 2. On merge to main: terraform plan for dev, await approval, terraform apply dev
> 3. On tag: terraform plan for prod, await approval, terraform apply prod
> 4. Use OIDC auth to Azure (no client secrets)
> 5. Store state in Azure Storage Account
> 6. Comment plan output on PR
```

### Azure DevOps Pipeline
```bash
claude

> Create an Azure DevOps YAML pipeline for Terraform that:
> 1. Uses workload identity federation (no service principal secrets)
> 2. Runs validate, fmt, Checkov on all PRs
> 3. Posts plan output as PR comment
> 4. Requires approval gate before apply
> 5. Supports multiple environments via pipeline variables
> 6. Uses Azure Storage Account for remote state with SAS token-free auth (managed identity)
```

---

## 6. Terraform Anti-Patterns to Avoid (Claude as Reviewer)

### Common Issues Claude Catches

```bash
claude --agent=terraform-engineer

> Review this Terraform code for anti-patterns. Specifically check for:
> 1. count vs for_each misuse
> 2. Hardcoded values that should be variables
> 3. Missing depends_on that could cause ordering issues
> 4. Resource naming that will conflict across environments
> 5. Local state (should be remote)
> 6. Provider version ranges too loose (~> should be specific)
> 7. Data sources that could cause circular dependencies
> 8. Outputs exposing sensitive values without sensitive = true
```

### The "Over-Helpful" Problem

Real insight from practitioners: Claude adds abstractions you didn't ask for.

**Prevention:**
```
> Refactor the storage module to add private endpoint support.
> CONSTRAINTS: Do NOT change variable names. Do NOT add new optional variables. 
> Do NOT refactor surrounding code. Only add what's needed for private endpoints.
```

Always state constraints explicitly at the start of complex changes.

---

## 7. Real-World Terraform + MCP Workflow

### Security Audit with Terraform MCP

```bash
# With Terraform MCP configured:
claude

> Using the Terraform MCP, get the current documentation for azurerm_storage_account.
> Then review our storage module (modules/storage/) and identify:
> 1. Arguments we're using that are deprecated
> 2. New security arguments available that we're not using
> 3. Our configuration vs current best practices
```

### Module Discovery with Registry MCP

```bash
claude

> Search the Terraform Registry for modules that handle:
> - Azure Private DNS zones
> - Azure DNS resolver (inbound + outbound endpoints)
>
> Compare the options and recommend the best one for our hub-spoke architecture.
> Check if any are AVM-certified.
```

---

## 8. Documentation and Compliance

### Generate terraform-docs
```bash
# If terraform-docs is installed:
terraform-docs markdown table . > README.md

# Or let Claude do it:
claude
> Generate terraform-docs formatted input/output tables for the modules/aks/ directory.
> Include: variable name, type, description, default, required flag.
> Output as GitHub Flavoured Markdown table.
```

### Compliance Mapping
```bash
claude --agent=security-auditor

> Map our Terraform configurations to:
> - CIS Azure Benchmark v2.0 controls
> - Azure Security Benchmark v3
>
> For each control: COMPLIANT / NON-COMPLIANT / NOT_APPLICABLE
> Focus on: IAM, Storage, Networking, Key Vault, AKS
```

---

## 9. Handling Large Codebases

### When Context Gets Too Large
For repositories with 50+ Terraform modules:

**Strategy 1: Be specific**
```
> Only look at modules/networking/ for this task
> Do NOT read other directories unless I ask
```

**Strategy 2: Use agents for isolation**
```bash
# Each agent session has clean context
claude --agent=terraform-engineer
> Review ONLY modules/aks/main.tf
```

**Strategy 3: Summarise first**
```
> Give me a one-line description of what each module in modules/ does.
> Do not read every file — just scan the directory structure and README files.
```

**Real practitioner tip (Martin Konicek):**
> "For large repos with nested modules, paste the relevant code explicitly rather than asking Claude to find it. Variable tracking across deeply nested modules sometimes falters."

---

## Checkpoint ✅

- [ ] You've used the diff-first pattern on a real Terraform change
- [ ] You've written at least one `.tftest.hcl` test with Claude's help
- [ ] You've used Terraform MCP for live provider documentation
- [ ] You've created an AVM-compliant module (or wrapper)
- [ ] You've set up the CI/CD pipeline with validation gates

---

## Next: [Module 07 — Azure DevOps Integration](../07-azure-devops/README.md)

---

## Key Resources
- [Claude Code for IaC: Six Months In (Martin Konicek)](https://www.martinkonicek.eu/posts/claude-code-iac/)
- [Anton Babenko Terraform Skill](https://github.com/antonbabenko/terraform-skill)
- [Terraform MCP Server (HashiCorp)](https://github.com/hashicorp/terraform-mcp-server)
- [TerraShark Anti-Hallucination Skill](https://github.com/LukasNiessen/terrashark)
- [Azure Verified Modules](https://github.com/Azure/Azure-Verified-Modules)
- [Claude Code + Terraform MCP (Pablo Jusue)](https://medium.com/@pablojusue/harnessing-claude-code-and-terraform-mcp-servers-for-smarter-infrastructure-as-code-6e67f91884f1)
- [Terraform Security with MCP](https://prodsys.live/2026/03/27/getting-started-with-model-context-protocol-mcp-automating-terraform-security-with-claude-code/)
- [CI/CD for Terraform (luongnv89)](https://github.com/luongnv89/claude-howto/blob/main/01-slash-commands/setup-ci-cd.md)
