# Module 08: Advanced Patterns — Expert Level

**Time investment:** 6-8 hours | **Level:** Expert

## What This Module Covers

The techniques that separate power users from experts:
- Multi-agent orchestration at scale
- The full "second brain" PARA framework
- Building shareable skill ecosystems
- Advanced hooks and automation
- Cost optimisation for Claude Code in teams
- The expert workflows from Walid Boulanouar's 30-day series

---

## 1. The Expert's Mental Model

### Stop Treating Claude Code as a Chat Tool

From the Charlie Hills guide (Level 3 — Walid Boulanouar):

> *"The winners in 2026 are not writing better prompts. They are building better systems."*

The shift:
- **Beginner:** "I ask Claude, Claude answers, I copy paste"
- **Intermediate:** "I have CLAUDE.md and some commands that save me time"
- **Expert:** "Claude Code is woven into every part of my workflow — I have a system"

The expert system includes:
- Persistent memory across sessions (second brain)
- Parallel agents handling different aspects simultaneously
- Skills that encode institutional knowledge
- Hooks that enforce standards automatically
- MCP servers giving live context from all tools

---

## 2. The PARA Framework as Second Brain

PARA = Projects, Areas, Resources, Archive

Apply it to your Claude Code knowledge management:

```
~/.claude/
├── projects/                    # Active infrastructure projects
│   ├── aks-upgrade-2026/
│   │   ├── CLAUDE.md           # Project-specific context
│   │   ├── plan.md             # Implementation plan
│   │   └── decisions.md        # ADRs and decisions made
│   └── landing-zone-v2/
├── areas/                       # Ongoing responsibilities
│   ├── platform-team/
│   │   ├── CLAUDE.md           # Team context
│   │   └── runbooks/
│   ├── azure-governance/
│   └── cost-management/
├── resources/                   # Reference material
│   ├── azure-patterns/
│   ├── terraform-recipes/
│   └── adr-templates/
└── archive/                     # Completed projects
```

### How to Use PARA with Claude Code

**Starting a project:**
```bash
mkdir -p ~/.claude/projects/aks-upgrade-2026
cat > ~/.claude/projects/aks-upgrade-2026/CLAUDE.md << 'EOF'
# AKS Upgrade 2026 Project

## Goal
Upgrade all AKS clusters from 1.29 to 1.31 by Q2 2026.

## Current State
- 3 clusters: dev (1.29.3), staging (1.29.5), prod (1.29.5)
- All using Azure CNI (not Overlay)

## Decisions Made
- Upgrade dev first, then staging, then prod
- Will NOT migrate CNI during this upgrade (separate project)
- Node surge: 33% (1 extra node per upgrade)

## Key Files
- modules/aks/main.tf — AKS Terraform module
- environments/*/aks.tfvars — per-environment configs
EOF

claude --add-dir ~/.claude/projects/aks-upgrade-2026
> Continue the AKS upgrade project. Where did we leave off?
```

---

## 3. Graphify — Turn Your Codebase Into a Knowledge Graph

> *"71.5x token efficiency vs reading raw files."*

**GitHub:** https://github.com/safishamsi/graphify

Graphify is an AI coding assistant skill that transforms a folder of mixed-media content (code, docs, PDFs, videos, images) into a queryable knowledge graph. Works as a skill for Claude Code, Codex, Cursor, and Gemini CLI.

### How It Works

Three-pass processing:
1. **Code extraction** — tree-sitter AST parser extracts classes, functions, imports, call graphs (25 language support, fully local)
2. **Media transcription** — faster-whisper transcribes audio/video locally with domain-aware prompts
3. **Semantic analysis** — Claude sub-agents run parallel jobs, merge into a NetworkX graph with Leiden clustering

### Why This Matters for Azure Platform Engineers

| Problem | Graphify Solution |
|---------|-----------------|
| Large Terraform monorepo — hard to navigate | Build a knowledge graph of all modules, dependencies, call chains |
| Onboarding new team members | Instant semantic map: "what calls this module?", "where is auth handled?" |
| PR review — impact analysis | Graph-based cross-file relationships show what a change affects |
| Legacy brownfield codebase | Surface hidden dependencies before refactoring |
| Token budget — reading too many files | 71.5x token reduction vs raw file reads |

### Using Graphify as a Claude Code Skill

```bash
# Install as a skill (check GitHub for current install method)
npx skills add safishamsi/graphify

# Then in session
> Build a knowledge graph of modules/aks/ and answer: what resources does this module create?
> What functions call the private_endpoint submodule?
> Show me all dependencies for the storage module
```

### Integrate With Your Workflow

```bash
# Before a major refactor — understand blast radius
claude
> Use graphify to map all callers of modules/network/main.tf
> Which modules would be affected if I change the vnet output names?

# During brownfield import
claude --agent=terraform-engineer
> Build a knowledge graph of the existing infra and identify what's not in Terraform state
```

---

## 3b. Structured Markdown Memory — Stop Grepping Your Own Decisions

> *"Stop grepping your own project's markdown files to find 'what did we decide?'. The OFFICIAL tags stop meaning anything within weeks."*

The insight: ad-hoc markdown note-taking creates an unqueryable mess. Claude Code can maintain **structured decision logs** that stay useful months later.

### The Pattern: Agent-Maintained Decision Records

Instead of: `decisions.md` with freeform notes → Claude can never find the answer

Use: **structured ADR (Architecture Decision Record) format** maintained by agents:

```markdown
<!-- .agent/memory/decisions.md — agent-maintained, never freeform -->

## ADR-001: AKS CNI Selection
**Date:** 2026-04-22 | **Status:** ✅ Accepted | **Decider:** Platform Team
**Decision:** Azure CNI Overlay (not basic kubenet)
**Rationale:** Better pod density, supports Windows node pools, no IP exhaustion
**Consequences:** Requires pod CIDR planning, incompatible with legacy NSG rules
**Related:** ADR-003, ticket #4521

## ADR-002: Private Cluster Timeline
**Date:** 2026-04-24 | **Status:** 🚧 Deferred | **Blocker:** DNS resolver #4521
**Decision:** Defer private cluster migration to Q3 2026
**Rationale:** DNS Private Resolver not deployed — would break cluster API access
```

**Set up the pattern once:**
```bash
# In your CLAUDE.md:
# When making or recording architecture decisions, append to .agent/memory/decisions.md 
# using the ADR format. Never use freeform text in that file.

claude
> Record this decision: we chose Azure CNI Overlay for AKS. Reason: pod density and 
> Windows node pool support. Append it to .agent/memory/decisions.md as an ADR.
```

**Query it later:**
```
> What did we decide about AKS CNI selection and why?
> What decisions are currently blocked, and what are the blockers?
> Show me all ADRs related to networking
```

Claude can now search and reason over your decision history — no more grepping.

---

## 3. Multi-Agent Orchestration at Scale

### The Parallel Validation Pipeline

For large module changes, run all validators simultaneously:

```bash
# Start multiple Claude Code sessions in parallel (terminal tabs)

# Tab 1: Terraform review
claude --agent=terraform-engineer
> Review the aks module changes in the current branch

# Tab 2: Security audit
claude --agent=security-auditor  
> Security scan the aks module changes in the current branch

# Tab 3: AVM validation
claude --agent=avm-validator
> Check AVM compliance for the aks module changes

# Tab 4: Cost analysis
claude
> Estimate cost impact of the aks module changes
```

Or use Claude Squad for terminal-based multi-agent management.

### Claude Squad
**GitHub:** https://github.com/anthropics/claude-squad (check latest)
Terminal app for managing multiple parallel Claude Code agents.

### Auto-Claude Pattern
For fully automated SDLC:
```
Auto-Claude flow:
1. Create feature spec → 
2. Spawn research agent → 
3. Spawn planning agent → 
4. Spawn implementation agent → 
5. Spawn test agent → 
6. Spawn review agent → 
7. Human review final output
```

### The Orchestrator Agent Pattern

```markdown
---
name: platform-orchestrator
description: Orchestrates full validation pipeline for infrastructure changes
tools: Bash, Read
---

You coordinate a full validation pipeline.

When given a module path or branch name:

1. Start terraform-engineer review: "claude --agent=terraform-engineer -p 'review $MODULE'"
2. Start security-auditor: "claude --agent=security-auditor -p 'audit $MODULE'"
3. Wait for both to complete
4. Aggregate findings
5. Make final APPROVE/REJECT recommendation with reasoning

Output format:
## Pipeline Summary
- Terraform Review: PASS/FAIL (N issues)
- Security Audit: PASS/FAIL (N issues)
- Overall: APPROVE/REQUEST_CHANGES

## Combined Findings (by severity)
[Deduplicated, sorted by severity]
```

---

## 4. Advanced Hooks Patterns

### Auto-Format on Save
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit",
      "hooks": [{
        "type": "command",
        "command": "FILE='$FILE'; if [[ $FILE == *.tf ]]; then terraform fmt $FILE; fi"
      }]
    }]
  }
}
```

### Auto-Validate After Terraform Changes
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{
        "type": "command",
        "command": "if [[ '$FILE' == *.tf ]]; then cd $(dirname '$FILE') && terraform validate 2>&1 | head -20; fi"
      }]
    }]
  }
}
```

### Mandatory Security Check Before Apply
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash(terraform apply:*)",
      "hooks": [{
        "type": "command",
        "command": "checkov -d . --framework terraform --quiet --check CRITICAL && echo 'Security check passed' || (echo 'BLOCKED: Fix critical security issues first' && exit 1)"
      }]
    }]
  }
}
```

### Automatic ADO Work Item Update
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Bash(git commit:*)",
      "hooks": [{
        "type": "command",
        "command": "COMMIT_MSG=$(git log -1 --pretty=%B); WORK_ITEM=$(echo $COMMIT_MSG | grep -oP '#\\K[0-9]+' | head -1); if [ ! -z $WORK_ITEM ]; then az boards work-item update --id $WORK_ITEM --state 'In Progress' 2>/dev/null; fi"
      }]
    }]
  }
}
```

---

## 5. Token Optimisation at Scale

For team environments where token costs matter:

### Progressive Disclosure Architecture (from antonbabenko's skill)

Keep your main skill/CLAUDE.md lean:
```
SKILL.md = ~500 lines = ~4,400 tokens (always loaded)
references/ = ~26,000 tokens (loaded on demand)

Savings: 56-70% per typical query
```

### Measure Your Token Usage
```bash
# During session
/cost

# Track over time
claude -p "..." 2>&1 | grep "tokens"
```

### `--bare` for Scripts
```bash
# Eliminates CLAUDE.md loading, MCP startup
# 10x faster for non-interactive use
claude --bare -p "validate this terraform: $(cat main.tf)"
```

### Model Selection Strategy
```json
{
  "model": "claude-haiku-4-5"
}
```
Use Haiku for:
- Simple validation tasks
- Format checks
- Quick summaries

Use Opus for:
- Architecture decisions
- Complex security reviews
- Multi-file refactors
- PR reviews

### Context Sizing Tips
- Keep CLAUDE.md under 4,000 tokens
- Use `@references/file.md` syntax to load heavy content on demand
- `/compact` before switching topics in a long session
- Use agents (which have focused context) vs general sessions

---

## 6. Walid Boulanouar's System: 48 Skills Replacing $600-1000/mo SaaS

The advanced practitioner pattern:

### Replace SaaS Tools with Skills
| SaaS Tool | Monthly Cost | Claude Skill Equivalent |
|-----------|-------------|------------------------|
| Grammarly | $30/mo | Writing refinement skill |
| Notion AI | $20/mo | Knowledge management commands |
| Linear AI | $20/mo | ADO integration skill |
| Postman AI | $40/mo | API testing skill |
| Datadog AI insights | $100/mo | Monitoring analysis commands |
| **Total saved** | **$600-1000/mo** | Single Claude Max subscription |

### 7 MCP Servers Wired Together
From the advanced practitioner:
1. GitHub MCP — code and PR management
2. Azure DevOps MCP — work items and pipelines
3. Terraform MCP — live provider docs
4. Azure MCP — live cloud resources
5. Filesystem MCP — document management
6. Slack/Teams MCP — communications
7. Calendar MCP — scheduling

**Result:** Full platform engineering workflow from the terminal. No browser required for 90% of daily work.

---

## 7. Building and Distributing Team Skills

### Creating a Team Skill Repository

```bash
# Create team skill repo
mkdir azure-platform-skills
cd azure-platform-skills

# Core skill
cat > SKILL.md << 'EOF'
---
name: azure-platform-engineer
description: [Your Company] Azure Platform Engineering standards and workflows
version: 1.0.0
tools: Read, Write, Edit, Bash, WebFetch
---

# [Company] Azure Platform Engineering Skill

[Your company's standards, conventions, approved patterns]
EOF

# Reference files
mkdir references
cat > references/naming.md << 'EOF'
# [Company] Azure Naming Conventions
[Your naming standards]
EOF

# Examples
mkdir examples
# Add Terraform examples following your standards

# Publish to GitHub
git init
git add .
git commit -m "Initial skill release"
gh repo create your-org/azure-platform-skill --public
git push
```

### Team Installation
```bash
# Any team member installs:
/plugin marketplace add your-org/azure-platform-skill
```

### Versioning and Updates
```bash
# Tag a new version
git tag v1.1.0
git push --tags

# Users update:
/plugin update azure-platform-skill
```

---

## 8. The Expert Daily Workflow

### Terminal-First Platform Engineering (no browser needed)

```bash
#!/bin/bash
# morning-standup.sh

echo "=== Platform Engineering Morning Brief ==="

# 1. Get sprint status
claude --bare -p "Using ADO MCP: show my sprint items status summary" | head -30

# 2. Check pipeline health
claude --bare -p "Using ADO MCP: any pipeline failures in last 8 hours? List with failure reason" | head -20

# 3. Security alerts
az security alert list --subscription $SUBSCRIPTION_ID --output json | \
  claude --bare -p "Summarise active security alerts by severity. Flag anything critical."

# 4. Cost anomalies
az consumption usage list --top 10 | \
  claude --bare -p "Flag any cost anomalies vs last week"

echo "=== End of Brief ==="
```

### AI-Assisted PR Workflow

```bash
# Create branch
git checkout -b feat/aks-private-cluster

# Work with Claude Code
claude --agent=terraform-engineer
> Implement private cluster support for our AKS module

# Run all validation
/security-scan
/tf-validate
/tf-plan

# Create PR with AI-generated description
git add .
git commit -m "feat: add private cluster support to AKS module"
gh pr create --title "feat: AKS private cluster support" \
  --body "$(claude --bare -p 'Write a detailed PR description for these changes: $(git diff main...HEAD)')"
```

---

## 9. Advanced CLAUDE.md Techniques

### Import Chain Pattern
```markdown
# CLAUDE.md
See @.claude/rules/terraform.md for Terraform conventions
See @.claude/rules/azure.md for Azure standards
See @docs/architecture/adr-001.md for network topology decisions
See @docs/architecture/adr-015.md for AKS platform decisions
```

Claude loads these files on demand, not upfront — saving tokens.

### Environment-Aware CLAUDE.md
```markdown
# CLAUDE.md

## Environments
- **dev**: `subscriptions/dev-sub` — auto-approve, loose rules
- **staging**: `subscriptions/staging-sub` — requires plan review
- **prod**: `subscriptions/prod-sub` — REQUIRES human approval, never auto-apply

When working on prod: always confirm before making any changes.
```

### Dynamic Context via Shell
```markdown
# CLAUDE.md (advanced)
Run `az account show` to get current subscription context before any Azure work.
Run `terraform workspace show` to understand current environment.
```

---

## 10. Resources That Will Keep You on the Cutting Edge

### Follow These People
- **Boris Cherny** (@bcherny) — Anthropic, Claude Code creator
- **Anton Babenko** — Terraform + Claude expert
- **Walid Boulanouar** — Advanced Claude Code practitioner
- **Dariusz Parys** — Azure + Claude Code real-world
- **Jonathan Vella** — Azure agentic infraops

### Communities
- Claude Code Discord (via code.claude.com)
- Terraform community Slack
- GitHub discussions on hesreallyhim/awesome-claude-code

### Newsletters
- Charlie Hills' newsletter — "30 Days of Claude Code"
- Anthropic engineering blog

---

## Checkpoint ✅

- [ ] You have a PARA-structured knowledge system in `~/.claude/`
- [ ] You've run parallel validation agents on a real module change
- [ ] You've implemented at least 3 automation hooks
- [ ] You've built and published a team skill
- [ ] You've measured and optimised your token usage
- [ ] You're regularly running 90%+ of your daily platform work from the terminal

---

## You Are Now an Expert

If you've completed all 8 modules, you have:
- Full Claude Code CLI mastery
- Azure + Terraform skills and MCP servers configured
- Custom agents for your domain
- CI/CD pipeline integration
- Multi-agent workflows for complex tasks
- A second-brain knowledge management system
- Team-distributable skills

**The next frontier:** Build things others haven't built yet. The platform engineering community is still early. Your institutional knowledge encoded in skills and agents is a competitive advantage.

---

## Key Resources
- [Awesome Claude Code (hesreallyhim)](https://github.com/hesreallyhim/awesome-claude-code)
- [Awesome Claude Code Toolkit (rohitg00)](https://github.com/rohitg00/awesome-claude-code-toolkit)
- [30 Days of Claude Code](https://charliehills.substack.com/p/claude-code-beginner-advanced)
- [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview)
- [obra/superpowers (40k stars)](https://github.com/obra/superpowers)
- [VoltAgent Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
