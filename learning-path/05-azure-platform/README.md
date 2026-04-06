# Module 05: Azure Platform Engineering Workflows

**Time investment:** 4-6 hours | **Level:** Intermediate → Advanced

## What This Module Covers

Practical, daily Azure platform engineering workflows supercharged by Claude Code.
Not theory — real commands you'll use every day.

---

## 1. The Azure Platform Engineer Daily Toolkit

### Starting Every Day
```bash
# Open your infra workspace
cd /your/terraform/projects
claude --agent=terraform-engineer

# Get oriented
> /context
> What changed in our infrastructure repos in the last 24 hours? (use GitHub MCP)
> Are there any open PRs waiting for my review?
> What's the status of the current sprint? (use Azure DevOps MCP)
```

### Azure CLI + Claude Integration
```bash
# Let Claude interpret complex Azure CLI output
az advisor recommendation list --output json | claude -p "summarise these advisor recommendations by category and priority"

az policy state list --subscription $SUBSCRIPTION_ID | claude -p "which resources are non-compliant and why?"

az monitor activity-log list --start-time 2026-04-01 | claude -p "identify any suspicious or unusual activities"

az cost management query ... | claude -p "analyse costs by resource group and flag anything anomalous"
```

---

## 2. Landing Zone Work

### Analysing an Existing Landing Zone
```bash
claude

> Read the entire landing zone Terraform in the lz/ directory. Then:
> 1. Map out the management group hierarchy
> 2. List all Azure Policies applied and their scope
> 3. Identify gaps vs Azure CAF enterprise-scale reference
> 4. Prioritise the top 3 improvements
```

### Creating a New Landing Zone Module
```bash
claude --agent=avm-validator

> I need to create a new application landing zone for Team X. Requirements:
> - Subscription-level setup
> - Hub-spoke networking connected to our hub vnet
> - Key Vault for secrets
> - Log Analytics workspace
> - Required Azure Policies
> 
> First check AVM for relevant modules, then plan the implementation.
```

### Landing Zone Governance Review
```bash
claude --agent=azure-reviewer

> Review our landing zone configuration against the Azure Security Benchmark.
> Focus on: RBAC, Policy coverage, Network controls, Logging completeness.
> Use the azure-reviewer checklist format.
```

---

## 3. AKS Platform Work

### AKS Module Review
```bash
claude --agent=avm-validator

> Check if there's an AVM module for AKS that covers our requirements:
> - Private cluster
> - OIDC + Workload Identity
> - Azure CNI Overlay
> - Managed node pools with auto-scaling
> - Azure Monitor integration
> Then compare our custom module to the AVM equivalent.
```

### AKS Upgrade Planning
```bash
claude --agent=aks-upgrade-advisor

> Our AKS cluster runs Kubernetes 1.29. 
> The cluster config is at modules/aks/main.tf.
> Create a complete upgrade runbook to 1.31.
```

### Helm Chart Infrastructure Review
```bash
claude

> Review the Helm values in k8s/helm/platform-apps/ and identify:
> 1. Missing resource limits/requests
> 2. Missing pod disruption budgets
> 3. Missing horizontal pod autoscalers
> 4. Security context gaps (non-root, read-only filesystem, etc.)
> 5. Missing network policies
```

---

## 4. Azure Policy Work

### Writing Azure Policies
```bash
claude

> Write an Azure Policy that:
> - Denies creation of storage accounts with public network access enabled
> - Applies at the management group level
> - Has an exclusion for specific test subscriptions
> - Includes a remediation task for existing non-compliant resources
> Follow the Azure Policy definition structure exactly.
```

### Policy Compliance Analysis
```bash
az policy state summarize --subscription $SUBSCRIPTION_ID --output json | \
  claude -p "Analyse policy compliance. Group non-compliance by policy initiative. Identify the top 5 most impactful policies to fix first. Format as a prioritised action plan."
```

### Policy-as-Code with OPA
```bash
claude

> Write OPA Rego policies that enforce:
> 1. All Terraform resources must have required tags
> 2. AKS clusters must use private networking
> 3. Storage accounts cannot have public access
> 
> Also write the Conftest test cases for each policy.
```

---

## 5. Azure DevOps Integration

### Sprint Management from Terminal
```bash
claude
# Requires Azure DevOps MCP configured (see Module 03)

> Show me all work items in the current sprint for the Platform team
> Which items are blocked?
> Create a work item: "Update AKS module to support private cluster" 
> with the following details: [your description]
> Assign it to the current sprint and set priority to 2
```

### Pipeline Troubleshooting
```bash
claude

> The terraform-apply pipeline failed on the last run.
> Fetch the pipeline logs and tell me:
> 1. What failed and why
> 2. What the fix should be
> 3. Whether this is a Terraform issue or pipeline configuration issue
```

### PR Review Automation
```bash
# Review a PR before approving
/pr-review 142

# Or more targeted:
claude --agent=security-auditor
> Review PR #142. Focus only on security implications of the changes.
```

---

## 6. Azure Cost Management

### Cost Analysis Workflow
```bash
# Run monthly cost report
az consumption usage list --billing-period-name $(date +%Y%m) --output json | \
  claude -p "Analyse Azure spend this month. Top 10 resources by cost. Any anomalies vs last month. Recommendations for optimization."

# Terraform cost estimation before deployment
/azure-cost-check environments/prod.tfvars
```

### FinOps Automation
```bash
claude

> Analyse our Terraform code and identify all resources where:
> 1. We could use Reserved Instances (stable, predictable usage)
> 2. We could use Spot/Low-priority instances (batch, non-critical)
> 3. Dev/test resources that should auto-shutdown outside business hours
> 4. Opportunities for Azure Hybrid Benefit
> 
> Output a prioritised savings opportunity table with estimated monthly savings.
```

---

## 7. Platform Engineering Documentation

### Auto-Generate Module Documentation
```bash
claude

> Generate complete documentation for the modules/aks directory:
> 1. README.md with: purpose, architecture diagram (text), usage example, inputs table, outputs table
> 2. Use terraform-docs format for inputs/outputs
> 3. Include a "Getting Started" section
> 4. Add troubleshooting section based on common issues in the code
```

### Architecture Decision Records (ADRs)
```bash
claude

> We've decided to use Azure CNI Overlay instead of basic Azure CNI for AKS.
> Write an Architecture Decision Record (ADR) documenting:
> - Context: what problem we were solving
> - Decision: what we chose
> - Rationale: why (performance, scaling, IP exhaustion)
> - Consequences: positive and negative
> 
> Use the MADR format (Markdown Any Decision Records).
```

### Runbook Generation
```bash
claude

> Create an operational runbook for: "AKS Node Pool Scale Out Emergency Procedure"
> Include:
> - When to use this runbook
> - Prerequisites
> - Step-by-step commands with expected output
> - Validation steps
> - Rollback procedure
> - Escalation path
```

---

## 8. Azure Monitoring and Alerting

### Alert Rule Review
```bash
claude --agent=azure-reviewer

> Review our Azure Monitor alert rules in monitoring/alerts.tf.
> Identify:
> 1. Critical gaps — what should we alert on but don't
> 2. Alert fatigue risks — rules likely to generate too many false positives
> 3. Missing action groups or runbook links
> 4. Severity miscategorisation
```

### KQL Query Generation
```bash
claude

> Write KQL queries for Log Analytics to detect:
> 1. Unusual sign-in patterns for service principals
> 2. Resources created without required tags
> 3. Firewall rule changes in the last 24 hours
> 4. Failed role assignment attempts
> 5. Storage account public access attempts
```

---

## 9. The Azure Platform Engineer Claude Code Workflow (Full Day)

### Morning Standup Prep (5 minutes)
```bash
claude -p "Using ADO MCP, summarise: 1) my in-progress items, 2) any pipeline failures overnight, 3) PRs waiting on me"
```

### Infrastructure Review (30 minutes)
```bash
claude --agent=azure-reviewer
> Review the infra changes merged this week. Are we drifting from our standards?
```

### New Feature Work (TDD approach)
```bash
claude --agent=terraform-engineer
# Step 1: Plan
/plan
> I need to add private endpoint support to our storage module. Plan the approach.

# Step 2: Tests first
> Write the Terraform test cases first, then implement

# Step 3: Implement
> Implement the changes we planned

# Step 4: Validate
/security-scan
/tf-validate
```

### PR Review (10 minutes each)
```bash
/pr-review [PR_NUMBER]
```

### End of Day
```bash
claude -p "Check ADO boards: update any work items I completed today, create tomorrow's task list"
```

---

## Checkpoint ✅

- [ ] You've used Claude Code for at least one real Azure CLI analysis task
- [ ] You've generated Terraform code for an Azure resource using MCP for live provider docs
- [ ] You've used Claude Code to draft at least one ADR or runbook
- [ ] You've created at least one KQL query via Claude Code
- [ ] You're using ADO MCP for sprint management

---

## Next: [Module 06 — Terraform IaC Mastery](../06-terraform-iac/README.md)

---

## Key Resources
- [Azure Agentic InfraOps (Jonathan Vella)](https://github.com/jonathan-vella/azure-agentic-infraops)
- [Claude Code with Azure DevOps (Dariusz Parys)](https://medium.com/medialesson/how-i-use-claude-code-with-azure-devops-ec2901a2d546)
- [Using Claude as DevOps/Platform Engineering Assistant](https://www.cloudnativedeepdive.com/using-claude-and-llms-as-your-devops-platform-engineering-assistant/)
- [Azure Verified Modules](https://github.com/Azure/Azure-Verified-Modules)
- [Microsoft Foundry Enterprise Setup](https://devblogs.microsoft.com/all-things-azure/claude-code-microsoft-foundry-enterprise-ai-coding-agent-setup/)
- [Top 8 Claude Skills for DevOps (Pulumi)](https://www.pulumi.com/blog/top-8-claude-skills-devops-2026/)
