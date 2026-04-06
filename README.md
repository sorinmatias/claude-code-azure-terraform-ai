# Claude Code for Azure Platform Engineers — Master Learning Path

> **10X your daily infrastructure work** with Claude Code, AI agents, MCP servers, and skills.
> Built for Azure/Terraform/Platform engineers who want to move from user to expert.

---

## What This Repo Is

A structured, opinionated, hands-on learning path that takes you from "I've heard of Claude Code" to running a production-grade AI-assisted platform engineering workflow — all from your terminal.

This is not a list of links. Every module has:
- **Why it matters** for your daily Azure/Terraform work
- **What to actually do** — commands, configs, examples
- **Checkpoints** — how you know you've learned it

---

## The Three Levels

| Level | Who | Focus |
|-------|-----|-------|
| **Foundations** | New to Claude Code | Setup, CLAUDE.md, basic prompting, essential commands |
| **Power User** | Comfortable with Claude Code | Skills, MCP servers, custom agents, hooks, Azure integration |
| **Expert** | Ready to 10X | Multi-agent orchestration, CI/CD automation, full Azure DevOps pipeline, advanced Terraform workflows |

---

## Learning Path Structure

```
.
├── CLAUDE.md                          # Azure platform engineer context (load every session)
├── .claude/
│   ├── settings.json                  # Permissions, hooks, MCP config
│   ├── agents/                        # Custom subagents
│   │   ├── terraform-engineer.md
│   │   ├── azure-reviewer.md
│   │   ├── security-auditor.md
│   │   └── avm-validator.md
│   ├── commands/                      # Slash commands
│   │   ├── tf-plan.md
│   │   ├── tf-validate.md
│   │   ├── azure-cost-check.md
│   │   ├── pr-review.md
│   │   └── security-scan.md
│   └── rules/
│       ├── 00-universal.md
│       ├── 01-terraform.md
│       ├── 02-azure.md
│       └── 03-security.md
│
├── learning-path/
│   ├── 00-foundations/                # Start here
│   ├── 01-claude-code-basics/         # Core CLI mastery
│   ├── 02-skills/                     # Skills deep dive
│   ├── 03-mcp-servers/                # MCP for Azure + Terraform
│   ├── 04-agents/                     # Custom agents
│   ├── 05-azure-platform/             # Azure-specific workflows
│   ├── 06-terraform-iac/              # IaC mastery
│   ├── 07-azure-devops/               # CI/CD integration
│   └── 08-advanced-patterns/          # Expert techniques
│
└── resources/
    ├── curated-links.md               # All external resources
    ├── mcp-configs/                   # Ready-to-use MCP configs
    ├── claude-md-templates/           # CLAUDE.md templates
    └── skill-templates/               # Skill templates for Azure/Terraform
```

---

## Quick Start (15 minutes)

### 1. Install Claude Code
```bash
npm install -g @anthropic-ai/claude-code
claude
```

### 2. Clone this repo into your Azure/Terraform project
```bash
cp CLAUDE.md /path/to/your/terraform/project/
cp -r .claude/ /path/to/your/terraform/project/
```

### 3. Install essential Azure + Terraform MCP servers
```bash
# Azure Skills Plugin (19+ skills, 200+ Azure tools)
# Inside Claude Code:
/plugin marketplace add azure@azure-skills

# Terraform MCP (HashiCorp official)
# Add to .claude/settings.json — see learning-path/03-mcp-servers/
```

### 4. Install key skills
```bash
/plugin marketplace add antonbabenko/terraform-skill
/plugin marketplace add azure@azure-skills
```

### 5. Start your first session
```bash
cd /your/terraform/project
claude
> Analyze this Terraform module and suggest improvements based on Azure Verified Module standards
```

---

## Start Learning

→ **[Module 00: Foundations](learning-path/00-foundations/README.md)** — Start here if you're new
→ **[Module 03: MCP Servers](learning-path/03-mcp-servers/README.md)** — Jump here if you want Azure/Terraform MCP now
→ **[Module 06: Terraform IaC](learning-path/06-terraform-iac/README.md)** — Jump here for Terraform-specific workflows
→ **[Resources: All Links](resources/curated-links.md)** — The complete curated resource list

---

## Key Resources (External)

| Resource | Why It Matters |
|----------|----------------|
| [Claude Code Official Docs](https://code.claude.com/docs) | The authoritative reference |
| [Terraform MCP Server (HashiCorp)](https://github.com/hashicorp/terraform-mcp-server) | Official Terraform MCP |
| [Azure Skills Plugin (Microsoft)](https://devblogs.microsoft.com/all-things-azure/announcing-the-azure-skills-plugin/) | 19+ Azure skills, 200+ tools |
| [Azure DevOps MCP (Microsoft)](https://github.com/microsoft/azure-devops-mcp) | Azure DevOps integration |
| [Anton Babenko Terraform Skill](https://github.com/antonbabenko/terraform-skill) | Best-in-class Terraform skill |
| [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) | Curated catalog of everything |
| [Awesome Subagents (VoltAgent)](https://github.com/VoltAgent/awesome-claude-code-subagents) | Infrastructure agent definitions |
| [Claude Code in Action (Free Course)](https://anthropic.skilljar.com/claude-code-in-action) | Anthropic's free official course |
| [Azure Agentic InfraOps](https://github.com/jonathan-vella/azure-agentic-infraops) | Real Azure agentic platform demo |

---

## Progress Tracker

- [ ] Module 00: Foundations complete
- [ ] Module 01: Claude Code Basics complete
- [ ] Module 02: Skills installed and working
- [ ] Module 03: MCP servers configured (Terraform + Azure)
- [ ] Module 04: First custom agent created
- [ ] Module 05: Azure platform workflows active
- [ ] Module 06: Terraform IaC workflow running
- [ ] Module 07: Azure DevOps pipeline integrated
- [ ] Module 08: Multi-agent orchestration running
- [ ] Module 09: Token audit run, model right-sizing applied, habits in place

---

*Built April 2026 — updated continuously as Claude Code evolves*
