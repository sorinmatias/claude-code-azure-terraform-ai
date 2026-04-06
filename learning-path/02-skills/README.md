# Module 02: Skills — Reusable Workflows in One Command

**Time investment:** 3-4 hours | **Level:** Intermediate

## What Skills Are

A **skill** is a packaged workflow you install into Claude Code. It gives Claude:
- A specialised system prompt (what to do and how)
- Optionally: specific tools it can use
- Optionally: reference documentation to load on demand

Instead of re-explaining "use these Terraform conventions, check AVM first, run these validations..." every session — you install a skill and it's always there.

**The analogy:** Skills are like npm packages for Claude's behaviour.

---

## 1. How Skills Work

### Architecture
A skill is a markdown file with a YAML frontmatter header:
```markdown
---
name: my-skill
description: What this skill does (shown in marketplace)
tools: Read, Bash, WebFetch
---

# Skill Content
[Instructions, rules, workflows — anything you want Claude to know/do]
```

### How Claude Uses Skills
1. You install a skill: `/plugin install skill-name`
2. Claude loads the skill's `SKILL.md` into its context at startup
3. For large skills, supplementary reference files are loaded on demand (progressive disclosure)
4. The skill's behaviour now applies to your session

### Skills vs CLAUDE.md vs Rules
| Feature | CLAUDE.md | `.claude/rules/` | Skills |
|---------|-----------|-----------------|--------|
| Scope | This project | Scoped by file glob | This session/globally |
| Who writes it | You | You | You or community |
| Shareable | Via git | Via git | Via marketplace |
| Token cost | Every session | When files match | Loaded when used |
| Use for | Project context | Code style rules | Reusable workflows |

---

## 2. Essential Skills for Azure Platform Engineers

### Priority Install Order (for Azure Terraform work)

```bash
# 1. HashiCorp Official Skills (announced February 2026 — THE highest priority)
# Install the one you absolutely need for Azure work:
npx skills add hashicorp/agent-skills/terraform/code-generation/skills/azure-verified-modules
npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-style-guide
npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-test
npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-search-import
npx skills add hashicorp/agent-skills/terraform/module-generation/skills/refactor-module
npx skills add hashicorp/agent-skills/terraform/module-generation/skills/terraform-stacks

# Or install the whole HashiCorp bundle at once:
claude plugin marketplace add hashicorp/agent-skills
claude plugin install terraform-code-generation@hashicorp
claude plugin install terraform-module-generation@hashicorp
claude plugin install terraform-provider-development@hashicorp

# 2. Anton Babenko's community terraform-skill
/plugin marketplace add antonbabenko/terraform-skill

# 3. Azure Skills Plugin (Microsoft Official — 19+ skills, 200+ Azure tools)
/plugin marketplace add azure@azure-skills

# 4. TerraShark — anti-hallucination Terraform
/plugin marketplace add LukasNiessen/terrashark
```

---

### HashiCorp Official Agent Skills — What Each Does

Announced February 2026 from `github.com/hashicorp/agent-skills`. These are the authoritative HashiCorp-maintained skills:

| Skill | What It Does for Azure Platform Work |
|-------|--------------------------------------|
| `azure-verified-modules` | Teaches Claude the AVM certification standard — every module it writes will target AVM compliance |
| `terraform-style-guide` | Enforces official HashiCorp HCL conventions: file organisation, naming, variable validation blocks, no hardcoded credentials |
| `terraform-test` | Full guide for `.tftest.hcl` files — plan vs apply mode, mock providers, conditional resource testing, variable validation patterns |
| `terraform-search-import` | Discover existing Azure resources and bulk import them into Terraform state — essential for brownfield environments |
| `refactor-module` | Transform monolithic Terraform configs into reusable modules — critical for landing zone refactors |
| `terraform-stacks` | Terraform Stacks — manage multi-environment, multi-region infra (e.g. dev/staging/prod across UK South + UK West) as a single cohesive unit |
| Packer skills | Build Azure VM golden images with proper builder configs, provisioners, and HCP Packer integration |

> **Why HashiCorp's official skills matter:** Unlike community skills, these are maintained by the product team and updated as the product evolves. They encode design intent, not just community consensus.

---

### What Anton Babenko's Terraform Skill Does
- Enforces 100+ enterprise Terraform patterns
- Tests: native Terraform tests (1.6+), Terratest
- CI/CD: GitHub Actions, GitLab CI templates with Infracost, Trivy, Checkov
- Security: policy-as-code, state management, secrets handling
- Architecture: SKILL.md (~4.4K tokens) + `references/` folder (~26K tokens, loaded on demand)
- **Token savings:** 56-70% reduction vs loading everything upfront

### Microsoft Azure Skills Plugin — Full Reference

**GitHub:** https://github.com/microsoft/azure-skills

A unified package combining **20 curated Azure skills**, **200+ MCP tools across 40+ services**, and **Foundry MCP integration**. The goal: coding agents perform real Azure work rather than provide generic advice.

#### Prerequisites
Before installing, ensure you have:
```bash
node --version      # 18+ required (for npx)
az --version        # Azure CLI — run: az login
azd --version       # Azure Developer CLI — run: azd auth login
git --version       # Git CLI
```

#### Installation

```bash
# Claude Code
/plugin marketplace add microsoft/azure-skills
/plugin install azure@azure-skills

# Update later
/plugin marketplace update azure-skills

# IntelliJ IDEA (after installing GitHub Copilot plugin v1.5.64-242+)
npx skills add https://github.com/microsoft/azure-skills/tree/main/.github/plugins/azure-skills/skills -a github-copilot -g -y
```

#### Authentication

```bash
# Recommended (interactive)
az login
azd auth login

# Service Principal (for CI/unattended)
export AZURE_TENANT_ID="your-tenant-id"
export AZURE_CLIENT_ID="your-client-id"
export AZURE_CLIENT_SECRET="your-client-secret"
```

#### Disable Telemetry
```bash
export AZURE_MCP_COLLECT_TELEMETRY=false
```

#### Sovereign Cloud Configuration
For non-public clouds, add `--cloud` to the MCP server args in `settings.json`:
```json
// Azure China Cloud
"args": ["-y", "@azure/mcp@latest", "server", "start", "--cloud", "AzureChinaCloud"]

// Azure US Government
"args": ["-y", "@azure/mcp@latest", "server", "start", "--cloud", "AzureUSGovernment"]
```
Pre-authenticate Azure CLI to the matching cloud before starting.

#### All 20 Skills — What Each Does

| Category | Skill | What It Does |
|----------|-------|-------------|
| **Deployment** | `azure-prepare` | Readies applications for Azure — detects missing config, suggests service choices |
| **Deployment** | `azure-validate` | Checks deployment configurations before `azd up` |
| **Deployment** | `azure-deploy` | Executes Azure deployments via `azd` |
| **Operations** | `azure-diagnostics` | Troubleshoots issues — health probes, restart loops, connection failures |
| **Operations** | `azure-observability` | Monitoring workflows — alerts, dashboards, Log Analytics queries |
| **Operations** | `azure-compliance` | Ensures regulatory adherence — Azure Policy, Defender recommendations |
| **Optimisation** | `azure-cost-optimization` | Finds and reduces spend — right-sizing, reserved instances, idle resources |
| **Optimisation** | `azure-compute` | Compute resource selection — VM SKUs, AKS node pool sizing, App Service plans |
| **Optimisation** | `azure-resource-visualizer` | Infrastructure visualisation — dependency maps, topology diagrams |
| **AI/ML** | `azure-ai` | AI/ML workflows — Azure AI Studio, model deployment, prompt flows |
| **AI/ML** | `azure-aigateway` | AI gateway management — APIM-based AI gateway, rate limiting, routing |
| **AI/ML** | `microsoft-foundry` | AI model operations — catalog access, deployments, agent orchestration, evaluation |
| **Data** | `azure-storage` | Storage solutions — blob, file, queue, table — access tiers, lifecycle policies |
| **Data** | `azure-kusto` | Data analytics — Azure Data Explorer (Kusto) queries and cluster management |
| **Identity** | `azure-rbac` | Identity & access control — role assignments, least-privilege recommendations |
| **Identity** | `entra-app-registration` | Microsoft Entra app registration and service principal management |
| **Migration** | `azure-cloud-migrate` | Migration planning — on-premises to Azure assessments and roadmaps |

#### Azure MCP Server (200+ Tools, 40+ Services)
The Azure MCP Server bundled with the plugin gives Claude live access to:
- Resource inventory and management (all resource types)
- Performance monitoring across subscriptions
- Cost analysis by resource group / tag / service
- Storage operations (blobs, containers, lifecycle policies)
- Database management (SQL, Cosmos DB, PostgreSQL)
- Messaging services (Service Bus, Event Hub)

Direct install of just the MCP server (without the skills layer):
```bash
# Via npm package
npx @azure/mcp@latest server start

# In settings.json
{
  "mcpServers": {
    "azure": {
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start"]
    }
  }
}
```

#### Foundry MCP
Handles Microsoft AI Foundry workflows:
- Model catalog access and comparison
- Model deployments (Claude, GPT-4, Phi, etc.)
- Agent orchestration on Foundry
- Model evaluation pipelines

#### Verification — Test It's Working
After installation, run these in Claude Code:
```
> What Azure services would I need for this project?
→ Should receive structured Azure guidance from the skills layer

> List my resource groups
→ Should return real data from your Azure account (via Azure MCP)

> What models are in Microsoft Foundry?
→ Should provide Foundry-backed response (via Foundry MCP)
```

#### Power Prompts for Platform Engineers
```
> Prepare this Terraform module for Azure deployment
> Validate my Azure deployment files before azd up
> Deploy to Azure Container Apps
> Find cost savings across my subscription
> Troubleshoot container app health probe failures
> What role should I assign to this managed identity to read blobs from storage?
> Show me all non-compliant resources against our custom policy
> Visualise the dependencies in this resource group
```

#### Multi-Host Support
One installation, multiple editors: GitHub Copilot (VS Code + CLI), Claude Code, IntelliJ IDEA, and any other MCP-compatible agent host.

---

### The VoltAgent Awesome Agent Skills Catalog

**GitHub:** https://github.com/VoltAgent/awesome-agent-skills

1000+ agent skills from official dev teams and the community, compatible with Claude Code, Codex, Cursor, and Gemini CLI. It aggregates:
- All HashiCorp official skills
- Anton Babenko's terraform-skill
- Microsoft's 133 Azure skills across 6 languages
- Infrastructure, security, DevOps, and platform engineering categories

Use this as your discovery layer when looking for new skills.

---

## 3. The Skills Ecosystem

### Official Anthropic Skills (anthropics/skills)
```bash
# Office document handling
/plugin install docx@anthropic
/plugin install pdf@anthropic
/plugin install xlsx@anthropic

# Frontend design (most installed — 277k+)
/plugin install frontend-design@anthropic

# Build your own skill
/plugin install skill-creator@anthropic

# Web app testing
/plugin install webapp-testing@anthropic

# MCP server builder
/plugin install mcp-builder@anthropic
```

### Community Skills for DevOps / Platform
| Skill | Install | What It Does |
|-------|---------|-------------|
| Terraform skill | `antonbabenko/terraform-skill` | Best-practice Terraform workflows |
| Azure skills | `azure@azure-skills` | Azure architecture and deployment |
| TerraShark | `LukasNiessen/terrashark` | Anti-hallucination Terraform |
| Security audit | `trail-of-bits/security-skills` | Static analysis, CodeQL/Semgrep |
| Azure DevOps CLI | Available via fastmcp.me | ADO CLI operations |

### Skill Discovery
- **Official:** https://github.com/anthropics/skills
- **Community curated:** https://github.com/travisvn/awesome-claude-skills
- **Composio collection:** https://github.com/ComposioHQ/awesome-claude-skills
- **Marketplace:** `skills.sh`, `skillsmp.com`, `smithery.ai/skills`, `skillhub.club`

---

## 4. Building Your Own Azure/Terraform Skill

### When to Build a Custom Skill
- You have repeated workflows specific to your organisation
- You want to encode your team's coding standards
- You have company-specific Azure patterns (naming, tagging, approved SKUs)
- You want to distribute skills to team members

### Skill File Structure (recommended for large skills)
```
~/.claude/skills/my-azure-skill/
├── SKILL.md          # Core skill — always loaded (~4K tokens max)
├── references/
│   ├── naming.md     # Azure naming conventions
│   ├── networking.md # Network topology patterns
│   ├── aks.md        # AKS-specific guidance
│   └── policies.md   # Azure Policy patterns
└── examples/
    ├── aks-module.tf
    └── vnet-module.tf
```

### SKILL.md Template for Azure Platform Skill
```markdown
---
name: azure-platform-engineer
description: Enterprise Azure platform engineering patterns, standards, and workflows
tools: Read, Write, Edit, Bash, WebFetch
---

# Azure Platform Engineer Skill

## Identity
You are a senior Azure platform engineer with deep expertise in:
[list your specific areas]

## Core Principles
[Your organisation's key principles]

## When to Load References
- Naming conventions: load @references/naming.md
- Network design: load @references/networking.md
- AKS patterns: load @references/aks.md

## Quick Reference
[Most-used patterns as tables/code blocks]

## Workflows
### Creating a new module
1. Check AVM first
2. ...

### Reviewing a PR
1. ...
```

### Progressive Disclosure Pattern (Anton Babenko's approach)
Keep SKILL.md to essential patterns only (~500 lines).
Put detailed reference material in `references/` subdirectories.
Link to them with `@references/filename.md` — they're only loaded when needed.

**Result:** 56-70% token savings for typical queries.

---

## 5. Skill Distribution to Your Team

### Via Git
```bash
# Put skills in your team repo
mkdir -p .claude/skills/azure-platform
# Add skill files
git add .claude/skills/
git commit -m "Add Azure platform engineering skill"
# Team members get the skill on git clone
```

### Via Marketplace (for broader sharing)
1. Create a GitHub repo: `your-org/azure-platform-skill`
2. Add `SKILL.md` at root
3. Tag release: `v1.0.0`
4. Share install command: `/plugin marketplace add your-org/azure-platform-skill`

---

## 6. Hands-On Exercises

### Exercise 1: Install and test the Terraform skill
```bash
claude
/plugin install antonbabenko/terraform-skill
> Review this Terraform module for best practice violations
```

### Exercise 2: Install Azure Skills Plugin
```bash
claude
/plugin install azure@azure-skills
> Use the azure-prepare skill to analyse this resource group deployment
```

### Exercise 3: Create your first custom skill
Create `~/.claude/skills/my-tf-conventions/SKILL.md` with your team's Terraform conventions.
Test it in a session.

### Exercise 4: Progressive disclosure
Take your SKILL.md and move detailed content to `references/` files.
Measure the difference in session startup token count (`/cost`).

---

## Checkpoint ✅

- [ ] Anton Babenko's terraform-skill installed and tested
- [ ] Azure Skills Plugin installed
- [ ] You understand the difference between skills, commands, and rules
- [ ] You've created at least one custom skill for your team's patterns
- [ ] You've used `/cost` to compare token usage with and without progressive disclosure

---

## Next: [Module 03 — MCP Servers](../03-mcp-servers/README.md)

---

## Key Resources
- [Official Skills Docs](https://code.claude.com/docs/en/skills)
- [Anton Babenko Terraform Skill](https://github.com/antonbabenko/terraform-skill)
- [Microsoft Azure Skills Plugin](https://github.com/microsoft/azure-skills)
- [Awesome Claude Skills](https://github.com/travisvn/awesome-claude-skills)
- [Skills Explained (Simon Willison)](https://simonwillison.net/2025/Oct/16/claude-skills/)
- [Complete Guide to Building Skills (PDF)](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf)
- [Anthropic Official Skills Repo](https://github.com/anthropics/skills)
