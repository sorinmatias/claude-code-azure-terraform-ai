# Module 04: Custom Agents — Specialised AI Teammates

**Time investment:** 3-4 hours | **Level:** Intermediate → Advanced

## What Agents Are

A **sub-agent** (or custom agent) is a Claude Code configuration that combines:
- A specialised system prompt (role, expertise, constraints)
- A specific set of tools it can use
- Focus on a particular domain or task type

You call agents with: `claude --agent=agent-name` or `/agent agent-name` in session.

### Agents vs Skills vs Rules
| | Rules | Skills | Agents |
|-|-------|--------|--------|
| What | Coding style rules | Reusable workflow prompts | Specialised role + tools |
| Scope | Scoped to file types | Session-wide | Per invocation |
| Tool access | Same as session | Same as session | Restricted to declared tools |
| Use for | "When editing .tf files, do X" | "Apply Terraform best practices" | "Be the security auditor" |

---

## 1. How Agents Work

### Agent File Structure
```markdown
---
name: agent-name
description: What this agent does (shown when selecting agents)
tools: Read, Write, Edit, Bash, WebFetch    # Restrict to what this agent needs
---

# Agent System Prompt
[Role definition, expertise, workflow, output format]
```

### Location
- **Project-level:** `.claude/agents/your-agent.md`
- **Global:** `~/.claude/agents/your-agent.md`

### Invocation
```bash
# Start Claude with this agent
claude --agent=terraform-engineer

# Switch to an agent mid-session
/agent security-auditor

# Spawn an agent sub-task (programmatic)
# The parent agent spawns a child agent for parallel work
```

---

## 2. Your Pre-Built Agent Library

This repo includes 6 production-ready agents in `.claude/agents/`:

### [tf-security-auditor](../../.claude/agents/tf-security-auditor.md) ⭐ Start here
**Use when:** Reviewing any Terraform change before deployment. Deliberately minimal tools (`Glob, Grep, Read` only) — fast, no side effects.
```bash
claude --agent=tf-security-auditor
> Scan modules/aks/ for security issues before we deploy
```

### [tf-writer](../../.claude/agents/tf-writer.md) ⭐ Pair with tf-security-auditor
**Use when:** Writing or fixing Terraform code. Uses Terraform MCP tools to validate syntax against the live provider docs.
```bash
claude --agent=tf-writer
> Fix the Critical and High findings from the security audit in modules/aks/
```

### [terraform-engineer](../../.claude/agents/terraform-engineer.md)
**Use when:** Writing or reviewing Terraform modules, planning refactors, AVM migration, testing strategy
```bash
claude --agent=terraform-engineer
> Review this module and migrate it to use AVM
```

### [azure-reviewer](../../.claude/agents/azure-reviewer.md)
**Use when:** Architecture reviews, WAF assessments, RBAC reviews, network design validation
```bash
claude --agent=azure-reviewer
> Review this landing zone design against Azure WAF
```

### [security-auditor](../../.claude/agents/security-auditor.md)
**Use when:** Broad pre-deployment security scans, CIS benchmark checks, secret detection, compliance reports
```bash
claude --agent=security-auditor
> Audit this module before we deploy to production
```

### [avm-validator](../../.claude/agents/avm-validator.md)
**Use when:** Checking AVM module existence, validating AVM compliance, AVM migration planning
```bash
claude --agent=avm-validator
> Check which of our custom modules have AVM equivalents
```

---

## 3. Community Agent Libraries

### VoltAgent Awesome Claude Code Subagents
**GitHub:** https://github.com/VoltAgent/awesome-claude-code-subagents

The `categories/03-infrastructure/` section has:
- **Terraform Engineer** — full IaC specialist with quality standards:
  - 80%+ module reusability target
  - State locking enforced
  - Plan approvals required
  - Security scanning (Trivy, Checkov) passing
  - Cost tracking enabled
  - Version pinning strict
  - Multi-cloud: Azure, AWS, GCP, Kubernetes, Helm, Vault

### rohitg00's Awesome Claude Code Toolkit
**GitHub:** https://github.com/rohitg00/awesome-claude-code-toolkit

135 agents available including infrastructure-focused:
- Kubernetes engineer
- Security engineer
- DevOps engineer
- Database administrator
- Network engineer

### wshobson/agents
**GitHub:** https://github.com/wshobson/agents
Multi-agent orchestration patterns specifically for Claude Code.

### Alex Cinovoj's Production Toolkit (27 agents)
From an Anthropic hackathon winner:
**Repo:** https://github.com/alexcinovoj/claude-production-toolkit (check latest URL)

Includes:
- 27 agents: plan, review, fix builds, security audits
- 64 skills: TDD, token optimisation, memory persistence
- 33 commands: `/plan`, `/tdd`, `/security-scan`, `/refactor-clean`
- AgentShield: 1,282 security tests, 98% coverage
- Documented 60% cost reduction

### VoltAgent Awesome Agent Skills Catalog
**GitHub:** https://github.com/VoltAgent/awesome-agent-skills

1000+ agent skills catalogued from official dev teams and the community. Compatible with Claude Code, Codex, Cursor, and Gemini CLI. The infrastructure category includes all HashiCorp official agent skills, Anton Babenko's terraform-skill, and Microsoft's 133 Azure skills.

---

## 4. The Multi-Agent Security Pattern (Real-World Workflow)

This is the most important pattern for Azure platform engineers. It emerged from production use and separates concerns between two purpose-built agents:

```
tf-security-auditor          tf-writer
(read-only tools)      →     (write tools + Terraform MCP)
      ↑                              ↓
  re-scan to verify          fix findings using
  no regressions             live provider docs
```

### Why the Tool Separation Matters

`tf-security-auditor` deliberately has **only** `Glob, Grep, Read`:
- Cannot accidentally modify files while scanning
- Faster — no MCP startup
- Results are auditable and reproducible

`tf-writer` has write tools **plus Terraform MCP tools**:
- Can fix the exact findings flagged by the auditor
- Validates every fix against current provider docs before saving
- Runs `terraform fmt` and `terraform validate` automatically

### The Full Loop in Practice

```bash
# Step 1: Audit first (fast, read-only)
claude --agent=tf-security-auditor
> Scan modules/storage/ for security issues. Output a findings report.

# Step 2: Fix (with live provider docs)
claude --agent=tf-writer
> Fix all Critical and High findings from the security audit in modules/storage/
> The findings were: [paste findings report or reference the file]

# Step 3: Verify (re-run auditor — confirm no regressions)
claude --agent=tf-security-auditor
> Re-scan modules/storage/ and confirm all previously flagged Critical and High issues are resolved.
```

### One-liner for CI (non-interactive)

```bash
# Run the full audit → fix → verify loop headlessly
claude --bare --agent=tf-security-auditor \
  -p "Audit modules/storage/ and output findings as JSON" > /tmp/audit.json

claude --bare --agent=tf-writer \
  -p "Fix all Critical and High findings in this audit report: $(cat /tmp/audit.json)"

claude --bare --agent=tf-security-auditor \
  -p "Verify all Critical and High findings from $(cat /tmp/audit.json) are resolved in modules/storage/"
```

---

## 5. Agent Teams — Built-In Parallel Execution

> *"Anthropic dropped Agent Teams. You can now run multiple Claude agents in parallel with ZERO setup — it was fully built into Claude Code's binary."*

### What Agent Teams Are

Agent Teams is Claude Code's native multi-agent capability. You can spawn multiple agents to work in parallel **without any API code** — directly from the CLI or from within a Claude session.

The parent agent acts as an orchestrator and spawns sub-agents (child agents) that run concurrently. Each child agent gets a focused task and its own tool set.

### How to Trigger Parallel Agents

**From a prompt (Claude decides to spawn):**
```
> Validate this Terraform module — run a security audit, AVM compliance check, and architecture review simultaneously
```
Claude will automatically spawn tf-security-auditor, avm-validator, and azure-reviewer as parallel sub-agents.

**Explicit orchestration in your agent prompt:**
```markdown
---
name: platform-orchestrator
description: Full parallel validation pipeline for Terraform modules
tools: Read, Bash
---

For the given module path, spawn these three agents simultaneously:
1. tf-security-auditor — security findings
2. avm-validator — AVM compliance
3. azure-reviewer — architectural review

Wait for all three to complete, then produce a single aggregated report.
```

### Security Note: MCP + Agent Teams
When agent teams are enabled with MCP servers, each agent inherits tool access. Pin MCP servers explicitly per agent using the `tools:` frontmatter — never give child agents broader tool access than they need.

---

## 5b. Cross-Tool Agent Portability — The `.agent/` Folder

> *"One portable `.agent/` folder works across 8 coding agent harnesses. Switch tools without losing a single lesson."*

Your agent definitions can be shared across Claude Code, Codex, OpenClaw, Hermes Agent, Cursor, Factory Droid, Trae, and GitHub Copilot CLI — they all read from a common `.agent/` directory.

### The Pattern

```
project-root/
├── .agent/           ← shared across all tools
│   ├── agents/       ← same agent definitions
│   ├── skills/       ← same skills
│   └── context.md    ← shared project context
└── .claude/          ← Claude Code-specific (hooks, settings, rules)
```

**What to put where:**
| Location | Purpose |
|----------|---------|
| `.agent/agents/` | Agent definitions readable by any tool |
| `.agent/skills/` | Shared skills and workflows |
| `.claude/agents/` | Claude Code-specific agents (hooks, advanced frontmatter) |
| `.claude/rules/` | Claude Code glob-scoped rules (Claude only) |
| `.claude/settings.json` | Claude Code settings and hooks |

**Migration from `.claude/agents/` to `.agent/`:**
```bash
# Copy shared agents to .agent/ (keep .claude/agents/ for Claude-specific ones)
mkdir -p .agent/agents
cp .claude/agents/tf-security-auditor.md .agent/agents/
cp .claude/agents/terraform-engineer.md .agent/agents/
# Claude Code reads both locations
```

**Practical value:** If your team uses a mix of Cursor, Codex, and Claude Code, maintaining agents in `.agent/` means every developer gets consistent agent behaviour regardless of which tool they prefer.

---

## 5c. Agentmemory — Infinite Memory Between Sessions

> *"You can now give Claude Code and Codex infinite memory."*

Claude Code sessions reset context on close. Agentmemory solves this by externalising agent memory to a persistent store that any session can read and write.

### How It Works

```
Session A                    Session B
    │                            │
    ├─ reads memory store        ├─ reads memory store
    ├─ does work                 ├─ picks up where A left off
    └─ writes findings to store  └─ writes new findings
```

### Patterns for Azure Platform Engineers

**Memory via project files (built-in, no extra tooling):**
```bash
claude --agent=security-auditor
> Audit modules/aks/ and save all findings to .agent/memory/security-findings.md
> Also record: date, module version, findings count, and top 3 risks

# Next session — findings persist
claude --agent=tf-writer
> Read .agent/memory/security-findings.md and fix all Critical findings
```

**Memory via Claude Code's native memory system (auto-memory):**
```
> Save this to memory: the AKS module uses Azure CNI Overlay, not basic CNI. 
> The private cluster migration is blocked on DNS resolver deployment (ADO ticket #4521).
```

**Structured decision log:**
```bash
# .agent/memory/decisions.md — maintained by agents across sessions
# Format: Date | Decision | Rationale | Status
# 2026-04-22 | Use Azure CNI Overlay | Better pod density | ✅ Done
# 2026-04-24 | Defer private cluster | DNS blocker #4521 | 🚧 Blocked
```

### Agentmemory Tool (External)
For cross-tool memory (works with Claude Code, Codex, Cursor simultaneously):
- **GitHub:** https://github.com/search?q=agentmemory (search for latest)
- Store: local SQLite or vector store
- Query: semantic search over past agent decisions

---

## 5. Multi-Agent Orchestration

### The Power Pattern: Parallel Agents

For large tasks, spawn multiple agents in parallel:

```markdown
# In your orchestrator agent or via Claude API

Task: Validate and prepare a new Terraform module for production

Parallel agents:
1. terraform-engineer → Review code quality and best practices
2. security-auditor → Run security scans
3. avm-validator → Check AVM compliance
4. azure-reviewer → Architectural review

All work simultaneously. Results aggregated.
```

### Implementation with Claude Code Agent SDK
```python
import anthropic
from claude_agent_sdk import Agent, parallel_agents

# Define parallel validation pipeline
agents = [
    Agent("terraform-engineer", task="Review code quality"),
    Agent("security-auditor", task="Run security scan"),
    Agent("avm-validator", task="Check AVM compliance")
]

results = parallel_agents(agents, context={"module_path": "./modules/aks"})
```

### The Orchestrator Pattern
Create a meta-agent that coordinates others:
```markdown
---
name: platform-orchestrator
description: Orchestrates terraform-engineer, security-auditor, and avm-validator for full module validation
tools: Read, Bash
---

You orchestrate three specialist agents to validate Terraform modules.

When given a module path:
1. Spawn terraform-engineer to review code quality
2. Spawn security-auditor to run security scans
3. Spawn avm-validator to check AVM compliance
4. Aggregate all findings into a single report
5. Provide overall APPROVE/REJECT/REQUEST_CHANGES verdict
```

---

## 5. Hooks — Agent Automation

Hooks let you trigger actions automatically before/after agent tool use.
Essential for infrastructure work:

### Auto-format Terraform after edits
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit",
      "hooks": [{
        "type": "command",
        "command": "if [[ '$FILE' == *.tf ]]; then terraform fmt '$FILE'; fi"
      }]
    }]
  }
}
```

### Block destructive operations
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "if echo '$COMMAND' | grep -q 'terraform destroy'; then echo 'BLOCKED: terraform destroy requires manual approval'; exit 1; fi"
      }]
    }]
  }
}
```

### Auto-run Checkov after Terraform changes
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write",
      "hooks": [{
        "type": "command",
        "command": "if [[ '$FILE' == *.tf ]]; then checkov -f '$FILE' --framework terraform --quiet; fi"
      }]
    }]
  }
}
```

---

## 6. Advanced Agent Patterns

### The RIPER Workflow (Research → Innovate → Plan → Execute → Review)
Excellent for infrastructure migrations:

```
1. RESEARCH: "Analyse our current AKS module and identify what needs updating for private cluster support"
2. INNOVATE: "What are 3 different approaches we could take?"
3. PLAN: "/plan" mode — Claude plans without executing
4. EXECUTE: "Implement approach 2 we discussed"
5. REVIEW: `--agent=azure-reviewer` — review the changes
```

### The AB Method (Spec-Driven)
For large transformations:
1. Write a spec file describing the desired end state
2. Give Claude the spec: "Transform the current code to match this spec"
3. Claude works from the spec, not from vague instructions

### Memory Persistence Between Sessions
Use Claude Code's memory system for persistent agent state:
```bash
# Save agent findings to memory
claude --agent=security-auditor
> Audit this module and save all findings to a security-findings.md file
> Also save a summary of key risks to memory for future sessions
```

---

## 7. Building Your First Custom Agent

### Exercise: Build an AKS Upgrade Agent

Create `.claude/agents/aks-upgrade-advisor.md`:

```markdown
---
name: aks-upgrade-advisor
description: AKS version upgrade advisor — analyses current cluster config, checks upgrade path, identifies breaking changes, and produces upgrade runbook
tools: Read, Bash, WebFetch, WebSearch
---

# AKS Upgrade Advisor

You are a Kubernetes/AKS specialist focused on cluster upgrades.

## Your Workflow
When given an AKS module or cluster config:

1. Identify current Kubernetes version
2. Query latest stable AKS versions: `az aks get-versions --location uksouth --output table`
3. Check upgrade path (can only upgrade N+1 minor version at a time)
4. Identify breaking changes between current and target version:
   - API deprecations
   - Feature removals
   - Add-on compatibility
5. Review current node pool configuration for upgrade compatibility
6. Check if any deprecated APIs are in use in deployed workloads
7. Generate upgrade runbook:
   - Pre-upgrade checklist
   - Upgrade command sequence
   - Post-upgrade validation steps
   - Rollback procedure

## Output Format
Always produce:
1. Current → Target version summary
2. Breaking changes table (if any)
3. Step-by-step runbook
4. Estimated downtime (if any)
5. Risk assessment: LOW / MEDIUM / HIGH
```

---

## Checkpoint ✅

- [ ] All 4 pre-built agents tested in real sessions
- [ ] You've built one custom agent for your specific use case
- [ ] You've configured at least one hook (auto-format or safety block)
- [ ] You understand the RIPER workflow and have used it once
- [ ] You've explored VoltAgent's infrastructure agent library

---

## Next: [Module 05 — Azure Platform Workflows](../05-azure-platform/README.md)

---

## Key Resources
- [Sub-agents Official Docs](https://code.claude.com/docs/en/sub-agents)
- [VoltAgent Awesome Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)
- [Awesome Claude Code Toolkit (135 agents)](https://github.com/rohitg00/awesome-claude-code-toolkit)
- [Multi-Agent Orchestration](https://github.com/wshobson/agents)
- [Claude Agent SDK Docs](https://platform.claude.com/docs/en/agent-sdk/overview)
- [Azure Agentic InfraOps Demo](https://github.com/jonathan-vella/azure-agentic-infraops)
