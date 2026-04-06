# Claude Code Context — Azure Platform Engineer

This file is automatically loaded by Claude Code at every session start.
It tells Claude who you are, how you work, and what rules apply.

---

## Who I Am

I am an Azure Platform Engineer / Infrastructure Engineer working primarily with:
- **Terraform** (Azure provider, AzureRM, AzureAD, AzAPI)
- **Azure** (AKS, App Service, Azure DevOps, Azure Monitor, RBAC, Networking, Storage)
- **Azure Verified Modules (AVM)** — Bicep and Terraform variants
- **Azure DevOps** — Pipelines, Boards, Repos, Artifacts
- **GitHub Actions** — for open-source/cross-cloud workflows
- **Kubernetes** — AKS, Helm, Flux (GitOps)
- **Policy as Code** — Azure Policy, OPA/Gatekeeper, Checkov, tfsec

My daily work involves: designing landing zones, building reusable Terraform modules, enforcing governance, managing platform team backlogs, reviewing infrastructure PRs, and enabling app teams.

---

## Project Context

This repo is my personal learning path and toolkit for mastering Claude Code as an Azure Platform Engineer.

Key directories:
- `.claude/agents/` — specialized subagents for infrastructure tasks
- `.claude/commands/` — slash commands for common workflows
- `.claude/rules/` — scoped coding rules
- `learning-path/` — structured learning modules
- `resources/` — curated external resources and templates

---

## Behavior Rules (Always Apply)

### General
- Be concise and direct — I am not a beginner, skip basic explanations
- Prefer showing diffs and code over explaining in prose
- When suggesting Terraform, always use the latest stable AzureRM provider patterns
- When unsure about Azure service behavior, say so — do not guess on security-critical decisions
- Use UK English spellings (I use British English)

### Terraform
- Always use **explicit variable types** — never `any`
- Prefer `for_each` over `count` for logically different resources
- Use `locals` to DRY up repeated expressions
- All modules must have: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`
- Pin all provider and module versions explicitly
- Remote state required for all non-sandbox environments (Azure Storage Account backend)
- Use `moved` blocks rather than `terraform state mv` commands
- No hardcoded resource IDs, subscription IDs, or tenant IDs — always use data sources or variables
- Prefer `azurerm_` resources over `azapi_` unless AzAPI is required for new/preview features
- Do **NOT** refactor surrounding code — only change what was explicitly requested
- Do **NOT** add abstractions unless asked

### Azure
- Always consider Azure Policy compliance implications when creating resources
- Use Managed Identities over Service Principals wherever possible
- Apply resource tags: `environment`, `owner`, `cost_center`, `managed_by = "terraform"`
- Use Azure Private Endpoints for PaaS services in production
- Check AVM (Azure Verified Modules) before writing a new module from scratch

### Security
- Never output secrets, connection strings, or SAS tokens in plain text
- Use Azure Key Vault references or environment variables for secrets
- Always enable diagnostic settings and Log Analytics workspace integration
- Apply least-privilege RBAC: prefer built-in roles, use custom roles only when necessary

### Code Style
- Prefer named objects over positional lists in Terraform
- Sort resource arguments alphabetically within blocks (except `resource_group_name` and `location` first)
- Add `lifecycle { prevent_destroy = true }` to stateful resources in production modules

---

## Common Commands I Use

```bash
# Terraform
terraform init -upgrade
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform fmt -recursive
terraform docs

# Azure CLI
az login --tenant $TENANT_ID
az account set --subscription $SUBSCRIPTION_ID
az group list --output table

# Azure DevOps
az devops configure --defaults organization=https://dev.azure.com/MY_ORG project=MY_PROJECT
az boards work-item list --query-id MY_QUERY_ID

# Checkov / Security
checkov -d . --framework terraform
tfsec .
```

---

## MCP Servers Active

See `.claude/settings.json` for full MCP configuration.

Active servers:
- `terraform` — HashiCorp official Terraform MCP (provider docs, module registry, workspace mgmt)
- `azure-devops` — Microsoft Azure DevOps MCP (boards, pipelines, repos, PRs)
- `github` — GitHub MCP (repos, PRs, issues)
- `filesystem` — local file access with explicit paths

---

## What NOT to Do

- Do not suggest `terraform destroy` without explicit confirmation
- Do not modify `.tfstate` files directly
- Do not add `--no-verify` to git commands
- Do not generate SAS tokens or storage account keys in code
- Do not suggest disabling Azure Policy assignments or Defender plans
- Do not create public-facing resources without explicit security acknowledgement

---

## Preferred Patterns

### Terraform Module Structure
```
modules/
  azure-aks/
    main.tf
    variables.tf
    outputs.tf
    versions.tf
    README.md
    examples/
      basic/
        main.tf
    tests/
      basic_test.go
```

### Azure Landing Zone Pattern
- Management Groups → Subscriptions → Resource Groups
- Policy at Management Group level
- Networking hub-spoke with Azure Firewall or NVA
- Log Analytics workspace per environment
- Key Vault per workload team

### Testing Hierarchy
1. `terraform validate` — syntax
2. `terraform plan` — drift and correctness
3. Checkov/tfsec — security policy
4. Terratest or native Terraform tests — integration
5. Cost estimation via Infracost

---

## Token Efficiency Rules

These rules apply to every session. Do not break them.

### Model Selection
Use the minimum capable model for each task — not the maximum:
| Task | Use |
|------|-----|
| Grep/scan for patterns, checklist validation, registry lookups | `claude-haiku-4-5` |
| Writing Terraform, fixing code, structured analysis, PR reviews | `claude-sonnet-4-6` |
| Architectural decisions, WAF assessments, multi-factor judgement | `claude-opus-4-6` |

Default session model in `settings.json` is Opus. Override per-agent and per-task.

### Fresh Conversations
- Start a new session for each distinct task — do not carry context across unrelated work
- Use `/compact` when a session exceeds 15 turns
- Use `/clear` when switching from research mode to execution mode

### Document Formats
- **Never** ingest raw PDFs, Word docs, Excel files, or screenshots as context
- Always convert to markdown first: ask Claude `Convert this to clean markdown` or paste text directly
- A 1,500-word PDF costs ~100K tokens raw vs ~4K as markdown

### Context Pre-Load Discipline
- Keep this file (CLAUDE.md) under 300 lines — heavy reference content lives in `.claude/rules/`
- Rules files are only loaded when their glob pattern matches — keep them scoped
- Only start MCP servers you actually need for the current task (see settings.json)
- Run `/token-audit` if session feels slow or expensive

### Two Modes — Never Mix
| Mode | What it is | When to end it |
|------|-----------|----------------|
| **Research** | Gathering info, exploring options, asking questions | When you have your answer → close session |
| **Execution** | Building, fixing, implementing | Keep context tight, scope to the task only |

Research with Haiku/Sonnet. Execute with Sonnet. Decide with Opus.

### Progressive Disclosure for Reference Content
- CLAUDE.md loads every session — keep it lean
- Heavy content (naming conventions, AKS patterns, governance rules) lives in `.claude/rules/`
- Reference it with `@.claude/rules/01-terraform.md` only when needed
- Agent skill files follow the same pattern: `SKILL.md` lean, `references/` on demand

---

*Keep this file updated as your project evolves. It is your primary context file.*
