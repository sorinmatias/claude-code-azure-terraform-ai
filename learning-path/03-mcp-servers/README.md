# Module 03: MCP Servers — Live Data for Claude Code

**Time investment:** 4-5 hours | **Level:** Intermediate

## What MCP Is

**Model Context Protocol (MCP)** is an open standard that lets Claude Code connect to external tools and services with structured, real-time data access.

Without MCP: Claude uses its training knowledge, which may be stale.
With MCP: Claude queries live data — your Azure subscriptions, Terraform Registry, ADO boards, GitHub repos.

### MCP vs Skills
| | Skills | MCP Servers |
|-|--------|------------|
| What | Packaged AI workflows/prompts | Live data sources + tools |
| Data | Static (in the skill file) | Live (queried at runtime) |
| Examples | Terraform best practices | "What resources are in my subscription?" |
| Install | `/plugin install` | `settings.json` → mcpServers |

---

## 1. The Azure Platform Engineer MCP Stack

### Recommended MCP Stack (install all of these)

| MCP Server | Provider | What It Gives You |
|-----------|---------|------------------|
| `terraform` | HashiCorp (Official) | Provider docs, module registry, HCP workspace mgmt |
| `terraform-cloud-mcp` | Community | Terraform Cloud / TFE workspace management, run triggers, state inspection |
| `azure-devops` | Microsoft (Official) | Boards, pipelines, repos, PRs, wiki |
| `azure` (`@azure/mcp`) | Microsoft (Official) | 200+ tools across 40+ Azure services — live subscription data |
| `github` | Anthropic/GitHub | Repos, PRs, issues, code search |
| `filesystem` | Anthropic | Local file access (beyond project dir) |

---

## 2. Terraform MCP Server (HashiCorp Official)

**GitHub:** https://github.com/hashicorp/terraform-mcp-server
**Docs:** https://developer.hashicorp.com/terraform/mcp-server

### What It Does
Gives Claude real-time access to:
- **Provider documentation** — current AzureRM provider resources, attributes, and examples
- **Module registry** — search and retrieve Terraform Registry modules
- **Sentinel policies** — governance and compliance policies
- **HCP Terraform workspaces** — list, create, update, manage workspaces and variables

### Why This Matters
Without it: Claude guesses at AzureRM provider syntax from training data (stale!).
With it: Claude queries the actual current provider documentation.

### Installation — `claude mcp add` (Recommended)

Claude Code has a first-class `claude mcp add` command that registers MCP servers directly without editing `settings.json`:

```bash
# Option A: stdio transport (simplest)
claude mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server:0.5.0

# Option B: StreamableHTTP transport (better for persistent use)
docker run -p 8080:8080 --rm -e TRANSPORT_MODE=streamable-http hashicorp/terraform-mcp-server
claude mcp add --transport http terraform http://localhost:8080/mcp

# Verify it registered
claude mcp list
```

### Configuration (manual settings.json alternative)

**Option 1: Docker (recommended)**
Add to `.claude/settings.json`:
```json
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "hashicorp/terraform-mcp-server"
      ]
    }
  }
}
```

**Option 2: With HCP Terraform/Enterprise (for workspace management)**
```json
{
  "mcpServers": {
    "terraform": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "TFE_ADDRESS=https://app.terraform.io",
        "-e", "TFE_TOKEN=your-token-here",
        "hashicorp/terraform-mcp-server"
      ]
    }
  }
}
```

**Option 3: Binary (no Docker)**
Download from: https://github.com/hashicorp/terraform-mcp-server/releases
```json
{
  "mcpServers": {
    "terraform": {
      "command": "/path/to/terraform-mcp-server",
      "args": ["stdio"]
    }
  }
}
```

### Available Tools (via MCP)
Once connected, Claude can call:
- `list_providers` — search Terraform Registry providers
- `get_provider_docs` — get current documentation for a resource
- `list_modules` — search module registry
- `get_module_details` — get module inputs, outputs, examples
- `list_workspaces` — HCP TF/TFE workspaces (needs token)
- `manage_workspace` — create/update workspaces

### Example Session with Terraform MCP
```
> What are all the available arguments for azurerm_kubernetes_cluster in the latest provider version?
[Claude queries Terraform MCP → returns current provider docs]

> Find me AVM-compatible AKS modules in the Terraform Registry
[Claude searches Registry via MCP]

> List all workspaces in my HCP Terraform organisation
[Claude queries HCP TF via MCP]
```

### Terraform Cloud MCP (separate server — for HCP/TFE workspace management)

**GitHub:** https://github.com/severity1/terraform-cloud-mcp

This is a **distinct server** from the HashiCorp provider-docs MCP above. It targets the Terraform Cloud API directly — managing workspaces, triggering runs, retrieving plan output, applying approved changes, and orchestrating multi-workspace operations via natural conversation.

```bash
# Install and register in one command
claude mcp add \
  -e TFC_TOKEN=YOUR_TF_TOKEN \
  -e ENABLE_DELETE_TOOLS=false \
  -s user \
  terraform-cloud-mcp -- "terraform-cloud-mcp"

# For Terraform Enterprise (self-hosted)
claude mcp add \
  -e TFC_TOKEN=YOUR_TF_TOKEN \
  -e TFC_ADDRESS=https://terraform.yourorg.com \
  -e ENABLE_DELETE_TOOLS=false \
  -s user \
  terraform-cloud-mcp -- "terraform-cloud-mcp"
```

> Note: `ENABLE_DELETE_TOOLS=false` is recommended — prevents accidental workspace deletion from the terminal.

**When to use which Terraform MCP:**
| Need | Use |
|------|-----|
| Current provider docs, module registry | `hashicorp/terraform-mcp-server` |
| Manage HCP TF / TFE workspaces, trigger runs | `terraform-cloud-mcp` |
| Both | Install both — they don't conflict |

---

## 3. Azure DevOps MCP Server (Microsoft Official)

**GitHub:** https://github.com/microsoft/azure-devops-mcp

### What It Does
Gives Claude live access to your Azure DevOps organisation:
- **Boards** — work items, sprints, backlogs, WIQL queries
- **Git** — repos, PRs, branches, commits, diffs
- **Pipelines** — pipeline definitions, runs, approvals
- **Wiki** — documentation pages
- **Search** — cross-organisation search
- **Test Plans** — test suites and results
- **Advanced Security** — security scanning results

### Configuration
```json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": [
        "-y",
        "@microsoft/azure-devops-mcp",
        "--org", "YOUR_ADO_ORG_NAME",
        "-d", "work",
        "-d", "git",
        "-d", "pipelines",
        "-d", "core"
      ]
    }
  }
}
```

Replace `YOUR_ADO_ORG_NAME` with your ADO org (e.g., `mycompany` from `dev.azure.com/mycompany`).

### Authentication
```bash
# First time: interactive browser auth (caches credentials)
npx @microsoft/azure-devops-mcp --org YOUR_ORG

# For CI/automation: token-based
export ADO_MCP_AUTH_TOKEN=your-pat-token
npx @microsoft/azure-devops-mcp --org YOUR_ORG --authentication envvar
```

### Domain Flags (-d)
Only enable what you need to minimise token usage:
| Flag | Includes |
|------|---------|
| `core` | Projects, teams |
| `work` | Work items, boards, sprints, WIQL |
| `git` | Repos, PRs, branches |
| `pipelines` | Pipeline runs and definitions |
| `wiki` | Wiki pages |
| `search` | Cross-org search |
| `testplan` | Test suites |
| `advancedsecurity` | Security scan results |

### Power Workflows with Azure DevOps MCP

**Sprint management from terminal:**
```
> Show me all work items in the current sprint that are not yet started
> Create a work item for "Upgrade AKS to 1.31" in the Platform team backlog
> What's the status of pipeline "terraform-apply-prod"?
> Show me all open PRs for the infra-modules repo
```

**Dariusz Parys's real commands:**
```
/project:rsu prepare-pbi      — validate and transform PBIs for LLM processing
/project:rsu pbi-tasks        — break PBIs into implementation steps
/project:rsu sprint-summary   — sprint visibility from terminal
```

---

## 4. GitHub MCP Server

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

Set `GITHUB_TOKEN` as an environment variable before starting Claude Code.

### Use Cases
```
> What open issues in the azure-avm-modules repo mention AKS?
> Create a PR for the AVM migration work we just completed
> Show me the last 10 commits to the terraform-modules repo
```

---

## 5. Azure MCP Server (`@azure/mcp`)

**GitHub:** https://github.com/microsoft/azure-skills
**npm package:** `@azure/mcp`

The Azure MCP Server is bundled inside the Azure Skills Plugin but can also be installed standalone. It provides **200+ structured tools across 40+ Azure services**, giving Claude live access to your actual subscriptions.

### Installation Options

**Option A: Via Azure Skills Plugin (recommended — includes skills layer too)**
```bash
/plugin install azure@azure-skills
```

**Option B: Standalone MCP server only (without skills)**
```bash
# settings.json
{
  "mcpServers": {
    "azure": {
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start"]
    }
  }
}

# Or register via CLI
claude mcp add azure -- npx -y @azure/mcp@latest server start
```

**Option C: Sovereign cloud (China / US Government)**
```json
{
  "mcpServers": {
    "azure": {
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start", "--cloud", "AzureChinaCloud"]
    }
  }
}
```
Supported values: `AzureChinaCloud`, `AzureUSGovernment`

### Authentication
```bash
# Interactive (recommended for development)
az login
azd auth login

# Service Principal (for CI/unattended)
export AZURE_TENANT_ID="your-tenant-id"
export AZURE_CLIENT_ID="your-client-id"
export AZURE_CLIENT_SECRET="your-client-secret"
```

### What It Gives Claude
- **Resource inventory** — list and query any resource type across subscriptions
- **Cost analysis** — breakdown by resource group, tag, service type
- **Performance monitoring** — metrics and diagnostics across services
- **Storage operations** — blobs, containers, access tiers, lifecycle policies
- **Database management** — SQL, Cosmos DB, PostgreSQL Flexible Server
- **Messaging** — Service Bus namespaces, Event Hub, queues

### Foundry MCP (for AI workloads)
Bundled with the Azure Skills Plugin. Gives Claude tools for:
- Model catalog access and comparison (Claude, GPT-4o, Phi-3, etc.)
- Model deployments on Azure AI Foundry
- Agent orchestration and evaluation pipelines

### Disable Telemetry
```bash
export AZURE_MCP_COLLECT_TELEMETRY=false
```

### Verification Test
```
> List my resource groups
```
Should return real resource groups from your authenticated Azure account. If it returns nothing or errors, re-run `az login`.

---

## 6. Running Claude Code on Azure (Microsoft Foundry)

For enterprise scenarios where you need to keep AI processing within your Azure boundary:

**Documentation:** https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code

Benefits:
- Private networking — traffic stays in your Azure subscription
- RBAC control over who uses Claude Code
- Cost management through Azure billing
- Compliance (data residency, audit logs)

**Configuration:**
```bash
export ANTHROPIC_BASE_URL=https://your-foundry-endpoint.azure.com
export ANTHROPIC_API_KEY=your-azure-api-key
claude
```

---

## 7. Securing MCP Servers (Enterprise)

### Entra ID-Protected MCP via Azure API Management
For production enterprise deployments, wrap MCP servers behind Azure API Management with Entra ID auth:
- Blog: https://developer.microsoft.com/blog/claude-ready-secure-mcp-apim
- Benefits: Entra ID authN, rate limiting, logging, RBAC

### Environment Variables for Secrets
Never put tokens in `settings.json` directly:
```json
{
  "mcpServers": {
    "terraform": {
      "env": {
        "TFE_TOKEN": "${TFE_TOKEN}"
      }
    }
  }
}
```
Set actual values as environment variables.

---

## 8. Complete settings.json with Full MCP Stack

See the ready-to-use config in [../../.claude/settings.json](../../.claude/settings.json).

Update these values:
- `YOUR_ADO_ORG` → your Azure DevOps organisation name
- `TFE_ADDRESS` → your HCP Terraform / TFE address (optional)
- `TFE_TOKEN` → set as environment variable (not inline)
- `GITHUB_TOKEN` → set as environment variable

---

## 9. Hands-On: Your First MCP Session

### Exercise 1: Terraform MCP
```bash
# Start Docker (needed for Terraform MCP)
docker pull hashicorp/terraform-mcp-server

# Start Claude with Terraform MCP
claude

# Test it
> What are the required and optional arguments for azurerm_linux_virtual_machine_scale_set?
> Find me Terraform modules for AKS in the registry that support AVM patterns
```

### Exercise 2: Azure DevOps MCP
```bash
claude

> Show me work items assigned to me in the current sprint
> What pipelines failed in the last 24 hours?
> List all repos in my project
```

### Exercise 3: Combined MCP power
```bash
claude

> Look at the work item "Migrate AKS to private cluster" in ADO, then read our AKS module at modules/aks/main.tf, then create an implementation plan
```

---

## Checkpoint ✅

- [ ] Terraform MCP server configured and working
- [ ] Azure DevOps MCP configured with your org
- [ ] You can query live ADO work items from Claude Code
- [ ] You can get live Terraform provider docs via MCP
- [ ] `settings.json` uses environment variables for all secrets

---

## Next: [Module 04 — Custom Agents](../04-agents/README.md)

---

## Key Resources
- [HashiCorp Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server)
- [Terraform MCP Docs](https://developer.hashicorp.com/terraform/mcp-server)
- [Azure DevOps MCP (Microsoft)](https://github.com/microsoft/azure-devops-mcp)
- [Azure Skills Plugin Blog Post](https://devblogs.microsoft.com/all-things-azure/announcing-the-azure-skills-plugin/)
- [MCP Security with APIM](https://developer.microsoft.com/blog/claude-ready-secure-mcp-apim)
- [Claude Code on Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code)
- [Terraform Security with MCP](https://prodsens.live/2026/03/27/getting-started-with-model-context-protocol-mcp-automating-terraform-security-with-claude-code/)
- [MCP Official Docs](https://code.claude.com/docs/en/mcp)
