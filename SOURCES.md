# Sources & References

All GitHub repositories and external resources that underpin this learning path.
Deduplicated and organised by category. Last verified: April 2026.

---

## GitHub Repositories

### Claude Code — Official

| Repo | Description |
|------|-------------|
| [anthropics/skills](https://github.com/anthropics/skills) | Official Anthropic public skills library |
| [anthropics/claude-squad](https://github.com/anthropics/claude-squad) | Terminal app for managing multiple parallel Claude Code agents |

### Claude Code — Curated Awesome Lists

| Repo | Stars | Description |
|------|-------|-------------|
| [hesreallyhim/awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | ⭐ Top | Skills, hooks, slash-commands, CLAUDE.md files, agent orchestrators, alternative clients |
| [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) | ⭐ High | 135 agents, 64 skills, 42 commands, 176+ plugins, 20 hooks, 13 MCP configs |
| [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code) | — | Comprehensive Claude Code resource collection |
| [FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide) | — | Beginner to power user guide with production templates |
| [ykdojo/claude-code-tips](https://github.com/ykdojo/claude-code-tips) | — | Practical tips collection |
| [jqueryscript/awesome-claude-code](https://github.com/jqueryscript/awesome-claude-code) | — | Tools, IDE integrations, frameworks |

### Claude Code — Skills

| Repo | Stars | Description |
|------|-------|-------------|
| [travisvn/awesome-claude-skills](https://github.com/travisvn/awesome-claude-skills) | 22k+ installs | Community skills: DevOps, security, design, testing |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | — | Practical skills for Claude.ai, Claude Code, Claude API |
| [obra/superpowers](https://github.com/obra/superpowers) | ⭐ 40.9k | Full SDLC through composable skills — brainstorming, planning, TDD, review |

### Claude Code — Agents & Orchestration

| Repo | Description |
|------|-------------|
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | Categorised subagent definitions including `03-infrastructure/` (Terraform, Kubernetes) |
| [wshobson/agents](https://github.com/wshobson/agents) | Multi-agent orchestration patterns for Claude Code |
| [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) | 135 production-ready agents (also in awesome lists above) |
| [alexcinovoj/claude-production-toolkit](https://github.com/alexcinovoj/claude-production-toolkit) | Anthropic hackathon winner — 27 agents, AgentShield (1,282 security tests) |
| [safishamsi/graphify](https://github.com/safishamsi/graphify) | AI coding assistant skill — turns code, docs, videos, images into a queryable knowledge graph. 71.5x token efficiency, 25 language support, works with Claude Code/Codex/Cursor/Gemini CLI |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 1000+ agent skills from official dev teams and community — Claude Code, Codex, Cursor, Gemini CLI compatible |

### Terraform — MCP Servers

| Repo | Provider | Description |
|------|----------|-------------|
| [hashicorp/terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server) | HashiCorp (Official) | Provider docs, module registry, Sentinel policies, HCP workspace mgmt |
| [severity1/terraform-cloud-mcp](https://github.com/severity1/terraform-cloud-mcp) | Community | Community MCP targeting Terraform Cloud API — manage workspaces, trigger runs, inspect state via natural language |

### Terraform — Official HashiCorp Agent Skills (announced February 2026)

| Repo | Description |
|------|-------------|
| [hashicorp/agent-skills](https://github.com/hashicorp/agent-skills) | Official HashiCorp collection of Agent Skills and Claude Code plugins for Terraform and Packer |

**Individual skills from `hashicorp/agent-skills`:**

| Skill | Install | What It Does |
|-------|---------|-------------|
| `azure-verified-modules` | `npx skills add hashicorp/agent-skills/terraform/code-generation/skills/azure-verified-modules` | AVM certification standards — teaches Claude the AVM standard when writing Terraform for Azure |
| `terraform-style-guide` | `npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-style-guide` | Official HashiCorp style conventions — file org, naming, variable validation, no hardcoded credentials |
| `terraform-test` | `npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-test` | Writing `.tftest.hcl` files — plan vs apply mode, mock providers, conditional testing, variable validation |
| `terraform-search-import` | `npx skills add hashicorp/agent-skills/terraform/code-generation/skills/terraform-search-import` | Discover and bulk import existing cloud resources into Terraform state — essential for brownfield Azure |
| `refactor-module` | `npx skills add hashicorp/agent-skills/terraform/module-generation/skills/refactor-module` | Transform monolithic Terraform configs into reusable modules |
| `terraform-stacks` | `npx skills add hashicorp/agent-skills/terraform/module-generation/skills/terraform-stacks` | Terraform Stacks — manage multi-environment, multi-region infra as a single cohesive unit |
| Packer skills | `claude plugin install terraform-module-generation@hashicorp` | Build golden images across Azure, AWS, Windows with HCP Packer integration |

**Install all HashiCorp skills at once:**
```bash
claude plugin marketplace add hashicorp/agent-skills
claude plugin install terraform-code-generation@hashicorp
claude plugin install terraform-module-generation@hashicorp
claude plugin install terraform-provider-development@hashicorp
```

### Terraform — Community Skills

| Repo | Author | Description |
|------|--------|-------------|
| [antonbabenko/terraform-skill](https://github.com/antonbabenko/terraform-skill) | Anton Babenko | Best-in-class community Terraform skill — 100+ enterprise patterns, AVM, CI/CD, testing with decision frameworks |
| [LukasNiessen/terrashark](https://github.com/LukasNiessen/terrashark) | Lukas Niessen | Anti-hallucination Terraform skill — grounds IaC in official HashiCorp best practices |

### Agents — Broader Ecosystem

| Repo | Description |
|------|-------------|
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 1000+ agent skills from official dev teams and community — compatible with Claude Code, Codex, Cursor, Gemini CLI. Includes all HashiCorp skills, Anton Babenko's terraform-skill, and Microsoft's 133 Azure skills across 6 languages |

### Azure — Official Microsoft

| Repo | Description |
|------|-------------|
| [microsoft/azure-skills](https://github.com/microsoft/azure-skills) | Official Azure Skills Plugin — **20 skills**, 200+ tools across 40+ Azure services, Foundry MCP. npm: `@azure/mcp@latest` |
| [microsoft/azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp) | Official Azure DevOps MCP — boards, pipelines, repos, PRs, wiki |
| [Azure/Azure-Verified-Modules](https://github.com/Azure/Azure-Verified-Modules) | AVM — official library of standardised Terraform + Bicep modules |
| [Azure/Enterprise-Scale](https://github.com/Azure/Enterprise-Scale) | Azure CAF Enterprise-Scale landing zone reference implementation |
| [Azure/terraform-azurerm-*](https://github.com/Azure/terraform-azurerm-) | AVM Terraform module namespace on GitHub |

### Azure — Community and Demo

| Repo | Author | Description |
|------|--------|-------------|
| [jonathan-vella/azure-agentic-infraops](https://github.com/jonathan-vella/azure-agentic-infraops) | Jonathan Vella | Real Azure agentic platform engineering demo architecture |
| [ricmmartins/sslz](https://github.com/ricmmartins/sslz) | Ricardo Martins | Azure Simplified Subscription Landing Zone architecture |
| [kalivaraprasad-gonapa/azure-mcp](https://github.com/kalivaraprasad-gonapa/azure-mcp) | Community | Claude Desktop + Azure natural language interaction |

### How-To and CI/CD

| Repo | Description |
|------|-------------|
| [luongnv89/claude-howto](https://github.com/luongnv89/claude-howto) | Claude Code how-to guides including CI/CD pipeline setup with slash commands |

---

## Official Documentation

### Claude Code

| Resource | URL |
|----------|-----|
| Claude Code Home | https://code.claude.com |
| Full Documentation | https://code.claude.com/docs |
| CLI Reference | https://code.claude.com/docs/en/cli |
| Skills | https://code.claude.com/docs/en/skills |
| MCP Servers | https://code.claude.com/docs/en/mcp |
| Sub-agents | https://code.claude.com/docs/en/sub-agents |
| Hooks | https://code.claude.com/docs/en/hooks |

### Anthropic Platform

| Resource | URL |
|----------|-----|
| API Reference | https://platform.claude.com/docs/en/api |
| Agent SDK | https://platform.claude.com/docs/en/agent-sdk/overview |
| Agent Skills API | https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview |
| MCP Documentation | https://platform.claude.com/docs/en/mcp |

### HashiCorp Terraform

| Resource | URL |
|----------|-----|
| Terraform MCP Server Docs | https://developer.hashicorp.com/terraform/mcp-server |
| MCP Server Deploy Guide | https://developer.hashicorp.com/terraform/mcp-server/deploy |
| Terraform Registry | https://registry.terraform.io |

### Microsoft Azure

| Resource | URL |
|----------|-----|
| Azure Verified Modules Portal | https://aka.ms/AVM |
| AVM Specifications | https://azure.github.io/Azure-Verified-Modules/specs/ |
| AVM Terraform Registry | https://registry.terraform.io/namespaces/Azure |
| Claude Code on Microsoft Foundry | https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code |
| Azure Architecture Centre | https://learn.microsoft.com/en-us/azure/architecture/ |
| Azure DevOps MCP Getting Started | https://github.com/microsoft/azure-devops-mcp/blob/main/docs/GETTINGSTARTED.md |

---

## Blog Posts and Articles

### Azure + Claude Code

| Article | Author | URL |
|---------|--------|-----|
| Announcing the Azure Skills Plugin | Microsoft | https://devblogs.microsoft.com/all-things-azure/announcing-the-azure-skills-plugin/ |
| Claude Code + Microsoft Foundry Enterprise Setup | Microsoft | https://devblogs.microsoft.com/all-things-azure/claude-code-microsoft-foundry-enterprise-ai-coding-agent-setup/ |
| Building Entra ID-Protected MCP Servers via APIM | Microsoft | https://developer.microsoft.com/blog/claude-ready-secure-mcp-apim |
| Claude Opus 4.6 on Azure Foundry | Microsoft | https://azure.microsoft.com/en-us/blog/claude-opus-4-6-anthropics-powerful-model-for-coding-agents-and-enterprise-workflows-is-now-available-in-microsoft-foundry-on-azure/ |
| How I Use Claude Code with Azure DevOps | Dariusz Parys | https://medium.com/medialesson/how-i-use-claude-code-with-azure-devops-ec2901a2d546 |
| Azure DevOps CLI Skill | FastMCP | https://fastmcp.me/skills/details/922/azure-devops-cli |
| Azure Skills Plugin for AI Coding Agents | DevOps.com | https://devops.com/microsoft-azure-skills-plugin-gives-ai-coding-agents-a-playbook-for-cloud-deployment/ |
| Azure MCP Server Setup 2026 | MCP Stack | https://mcp.harishgarg.com/use/azure/mcp-server/with/claude-code |

### HashiCorp Official

| Article | Author | URL |
|---------|--------|-----|
| HashiCorp Agent Skills Announcement (Feb 2026) | HashiCorp | https://www.hashicorp.com/blog/hashicorp-agent-skills |
| Terraform MCP Server Documentation | HashiCorp Developer | https://developer.hashicorp.com/terraform/mcp-server |
| Terraform MCP Server Deploy Guide | HashiCorp Developer | https://developer.hashicorp.com/terraform/mcp-server/deploy |
| How to Deploy Terraform MCP Binary | HashiCorp Support | https://support.hashicorp.com/hc/en-us/articles/49481837052947 |

### Terraform + Claude Code

| Article | Author | URL |
|---------|--------|-----|
| Claude Code for IaC: Six Months In | Martin Konicek | https://www.martinkonicek.eu/posts/claude-code-iac/ |
| Harnessing Claude Code and Terraform MCP Servers | Pablo Jusue | https://medium.com/@pablojusue/harnessing-claude-code-and-terraform-mcp-servers-for-smarter-infrastructure-as-code-6e67f91884f1 |
| Automating Terraform Security with MCP and Claude Code | prodSens.live | https://prodsens.live/2026/03/27/getting-started-with-model-context-protocol-mcp-automating-terraform-security-with-claude-code/ |
| Generate Terraform Code with GitHub MCP and Claude | Jannidar | https://www.jannidar.com/blog/mcp-github-claude-tf |
| Building the Ultimate Terraform Skill | Laxima.tech | https://laxima.tech/blog/building-the-ultimate-terraform-skill-for-claude-code-a-devops-guide |
| The Only Claude Skill Every DevOps Engineer Needs | AWS Fundamentals | https://awsfundamentals.com/blog/terraform-claude-skill-guide |
| How Claude Code Supercharged My Terraform Workflow | Balwant Singh | https://medium.com/@balwant.matharu/how-claude-code-supercharged-my-terraform-workflow-0e0a53349251 |
| How to Deploy Terraform MCP Binary | HashiCorp Support | https://support.hashicorp.com/hc/en-us/articles/49481837052947 |

### Claude Code — General Best Practices

| Article | Author | URL |
|---------|--------|-----|
| Using Claude and LLMs as DevOps/Platform Engineering Assistant | Cloud Native Deep Dive | https://www.cloudnativedeepdive.com/using-claude-and-llms-as-your-devops-platform-engineering-assistant/ |
| Claude Code Beginner to Advanced | Charlie Hills / Walid Boulanouar | https://charliehills.substack.com/p/claude-code-beginner-advanced |
| Claude Skills Are Awesome | Simon Willison | https://simonwillison.net/2025/Oct/16/claude-skills/ |
| Best Claude Code Skills to Try in 2026 | Firecrawl | https://www.firecrawl.dev/blog/best-claude-code-skills |
| 10 Must-Have Skills for Claude in 2026 | Medium | https://medium.com/@unicodeveloper/10-must-have-skills-for-claude-and-any-coding-agent-in-2026-b5451b013051 |
| Top 8 Claude Skills for DevOps (Pulumi) | Pulumi | https://www.pulumi.com/blog/top-8-claude-skills-devops-2026/ |
| 10 GitHub Repos That Turn Claude Into a Productivity Machine | Virtual Uncle | https://virtualuncle.com/github-repos-claude-code-productivity-2026/ |
| Claude Code Tutorial for Beginners 2026 | Dev.to / Ayyaz Zafar | https://dev.to/ayyazzafar/claude-code-tutorial-for-beginners-2026-from-installation-to-building-your-first-project-1lma |
| How to Learn Claude in 2026 | Blockchain Council | https://www.blockchain-council.org/claude-ai/how-to-learn-claude-in-2026/ |

---

## Free Courses

| Course | Provider | Level | URL |
|--------|----------|-------|-----|
| Claude Code in Action | Anthropic (FREE) | Beginner | https://anthropic.skilljar.com/claude-code-in-action |
| Claude Code: SE with Generative AI Agents | Coursera | Beginner–Int | https://www.coursera.org/learn/claude-code |
| Claude Code in Action | Coursera | Intermediate | https://www.coursera.org/learn/claude-code-in-action |
| Claude Code Tutorial (no coding required) | ccforeveryone.com | Beginner | https://ccforeveryone.com |
| Claude Code for Product Managers | ccforpms.com | Beginner | https://ccforpms.com |
| Complete Guide to Building Skills (PDF) | Anthropic | Intermediate | https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf |

---

## Skills Marketplaces and Discovery

| Site | URL |
|------|-----|
| Skills.sh | https://skills.sh |
| SkillsMP | https://skillsmp.com |
| Smithery | https://smithery.ai/skills |
| SkillHub | https://skillhub.club |
| FastMCP | https://fastmcp.me |
| MCPMarket | https://mcpmarket.com |

---

## CI/CD Tools

| Tool | URL |
|------|-----|
| Claude Code Base Task (Azure DevOps Marketplace) | https://marketplace.visualstudio.com/items?itemName=claswen.claude-code-base-task |

---

## People to Follow

| Person | Platform | Why |
|--------|----------|-----|
| Boris Cherny | X: @bcherny | Creator of Claude Code — insider tips and new features |
| Anton Babenko | GitHub / LinkedIn | Creator of terraform-best-practices.com, best Terraform skill |
| Walid Boulanouar | LinkedIn / Threads | Advanced 30-day Claude Code practitioner series |
| Dariusz Parys (Medialesson) | Medium / LinkedIn | Real Azure + Claude Code production architecture |
| Jonathan Vella | GitHub / LinkedIn | Azure agentic infraops architecture |
| Charlie Hills | Substack | Claude Code newsletter — beginner to advanced |
| Simon Willison | simonwillison.net | Independent AI tools analysis |

---

## Source Files in This Repo

The following files in this repo are the primary research distillations:

| File | What it contains |
|------|-----------------|
| [CLAUDE.md](CLAUDE.md) | Azure platform engineer context — conventions, rules, patterns |
| [learning-path/00-foundations/README.md](learning-path/00-foundations/README.md) | Install, CLAUDE.md, permission modes |
| [learning-path/01-claude-code-basics/README.md](learning-path/01-claude-code-basics/README.md) | CLI mastery, Boris Cherny's 15 tips |
| [learning-path/02-skills/README.md](learning-path/02-skills/README.md) | Skills ecosystem, install commands |
| [learning-path/03-mcp-servers/README.md](learning-path/03-mcp-servers/README.md) | Terraform MCP + Azure DevOps MCP full configs |
| [learning-path/04-agents/README.md](learning-path/04-agents/README.md) | Custom agents, orchestration, hooks |
| [learning-path/05-azure-platform/README.md](learning-path/05-azure-platform/README.md) | Azure daily workflows |
| [learning-path/06-terraform-iac/README.md](learning-path/06-terraform-iac/README.md) | Terraform IaC patterns with real benchmarks |
| [learning-path/07-azure-devops/README.md](learning-path/07-azure-devops/README.md) | ADO CI/CD pipeline integration |
| [learning-path/08-advanced-patterns/README.md](learning-path/08-advanced-patterns/README.md) | Multi-agent, PARA second brain, expert patterns |
| [learning-path/09-token-optimization/README.md](learning-path/09-token-optimization/README.md) | Token efficiency — model right-sizing, document formats, caching, cost math |
| [resources/curated-links.md](resources/curated-links.md) | Extended resource list with descriptions |
| [resources/mcp-configs/terraform-mcp.json](resources/mcp-configs/terraform-mcp.json) | Ready-to-use Terraform MCP config |
| [resources/mcp-configs/azure-devops-mcp.json](resources/mcp-configs/azure-devops-mcp.json) | Ready-to-use Azure DevOps MCP config |
| [resources/skill-templates/azure-platform-skill.md](resources/skill-templates/azure-platform-skill.md) | Starter skill template for your team |
| [resources/skill-templates/references/naming.md](resources/skill-templates/references/naming.md) | Azure CAF naming conventions reference |
| [resources/skill-templates/references/aks.md](resources/skill-templates/references/aks.md) | AKS platform patterns reference |
| [.claude/agents/tf-security-auditor.md](.claude/agents/tf-security-auditor.md) | Read-only security auditor — part of audit→fix→verify loop |
| [.claude/agents/tf-writer.md](.claude/agents/tf-writer.md) | Terraform writer with MCP tools — pairs with tf-security-auditor |
| [.claude/agents/terraform-engineer.md](.claude/agents/terraform-engineer.md) | Terraform specialist agent — full read/write/bash access |
| [.claude/agents/azure-reviewer.md](.claude/agents/azure-reviewer.md) | Azure architecture reviewer agent |
| [.claude/agents/security-auditor.md](.claude/agents/security-auditor.md) | Broad infrastructure security auditor (CIS benchmarks, compliance) |
| [.claude/agents/avm-validator.md](.claude/agents/avm-validator.md) | AVM compliance validator agent |
| [.claude/commands/tf-plan.md](.claude/commands/tf-plan.md) | `/tf-plan` slash command |
| [.claude/commands/tf-validate.md](.claude/commands/tf-validate.md) | `/tf-validate` slash command |
| [.claude/commands/security-scan.md](.claude/commands/security-scan.md) | `/security-scan` slash command |
| [.claude/commands/pr-review.md](.claude/commands/pr-review.md) | `/pr-review` slash command |
| [.claude/commands/azure-cost-check.md](.claude/commands/azure-cost-check.md) | `/azure-cost-check` slash command |
| [.claude/rules/00-universal.md](.claude/rules/00-universal.md) | Universal coding rules |
| [.claude/rules/01-terraform.md](.claude/rules/01-terraform.md) | Terraform-specific rules |
| [.claude/rules/02-azure.md](.claude/rules/02-azure.md) | Azure-specific rules |
| [.claude/rules/03-security.md](.claude/rules/03-security.md) | Security rules |
| [.claude/settings.json](.claude/settings.json) | MCP server configs, permissions, hooks |

---

*This file is the single source of truth for all external references in this learning path.*
