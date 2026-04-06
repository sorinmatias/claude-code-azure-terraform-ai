# Module 00: Foundations

**Time investment:** 2-3 hours | **Level:** Beginner

## What You'll Learn
- What Claude Code actually is (not a chatbot — a terminal-based AI agent)
- How to install and configure it
- The `.claude/` folder structure and why it matters
- What CLAUDE.md does and how to write one
- The 4 permission modes
- Essential commands: `/plan`, `/context`, `/compact`, `/clear`

## Why This Matters for Azure Platform Work

Claude Code is not a chat assistant. It is an **autonomous agent** that can:
- Read your entire Terraform codebase
- Run `terraform plan` and interpret the output
- Edit multiple files in one session
- Run `az cli` commands and interpret the results
- Review PRs, search documentation, write tests

The difference from a chatbot: it has persistent context, file access, and can execute commands.
**Your `.claude/` folder is where your leverage lives.**

---

## 1. Installation

### Prerequisites
- Node.js 18+
- An Anthropic API key (or Claude Pro/Max subscription)

```bash
# Install Claude Code CLI
npm install -g @anthropic-ai/claude-code

# Verify
claude --version

# Authenticate (first time)
claude
# Follows OAuth flow in browser
```

### IDE Integration (Optional but recommended)
- **VS Code:** Install "Claude Code" extension from marketplace
- **JetBrains (IntelliJ, Rider, etc.):** Install "Claude Code" plugin

---

## 2. The `.claude/` Folder — Your Power Centre

```
your-project/
├── CLAUDE.md              # Project-level context (auto-loaded every session)
├── .claude/
│   ├── settings.json      # Permissions, MCP servers, hooks
│   ├── agents/            # Custom subagents (.md files)
│   ├── commands/          # Slash commands (/your-command)
│   ├── rules/             # Scoped coding rules
│   └── memory/            # Persistent memory across sessions
```

### Global vs Project-Level
| Location | Scope | Use for |
|----------|-------|---------|
| `~/.claude/` | All sessions globally | Personal preferences, default tools |
| `project/.claude/` | This project only | Project conventions, team rules |
| `project/CLAUDE.md` | This project context | Architecture, commands, patterns |

---

## 3. CLAUDE.md — The Most Important File

CLAUDE.md is automatically read at the start of every session in that directory.
It tells Claude: **who you are, what the project is, and how to behave.**

### What to Put In It

```markdown
# Project Context
[What this project does, the tech stack, key architectural decisions]

# Who I Am
[Your role, expertise level, what kind of help you need]

# Coding Rules
[Language-specific conventions, naming patterns, things NOT to do]

# Key Commands
[Common commands for this project — terraform init, az login, etc.]

# Architecture
[Links to ADRs, key design decisions, module structure]
```

### What NOT to Put In It
- Generic programming advice (Claude knows this)
- Basic syntax (waste of tokens)
- Full API docs (use MCP servers instead)
- Long prose — use bullet points and tables

**Token budget:** Keep CLAUDE.md under ~4,000 tokens. Use `references/` files for detailed content and link to them.

---

## 4. Permission Modes

Claude Code has 4 modes ranging from "ask for everything" to "auto-approve everything":

| Mode | What It Does | When to Use |
|------|-------------|-------------|
| **Default** | Asks before running bash, writing files | Starting a new project, unfamiliar codebase |
| `--dangerously-skip-permissions` | Auto-approves everything | Trusted, well-understood projects |
| `settings.json` allow/deny lists | Fine-grained control | Production: allow specific tools, deny destructive ones |
| **Plan Mode** | No file edits, planning only | Complex tasks — plan first, then execute |

### Recommended for Azure Platform Work
Use `settings.json` with explicit allow/deny:
```json
{
  "permissions": {
    "allow": ["Bash(terraform:*)", "Bash(az:*)", "Read(*)", "Edit(*.tf)"],
    "deny": ["Bash(terraform destroy:*)", "Bash(az group delete:*)"]
  }
}
```

---

## 5. Essential Commands

### In-session commands
```
/plan        — Enter planning mode (no file changes, just thinking)
/context     — Show what Claude currently knows about your project
/compact     — Compress conversation history to save tokens
/clear       — Clear conversation, start fresh
/cost        — Show token usage for current session
/add-dir     — Give Claude access to another directory
/voice       — Enable voice input (hold spacebar)
```

### CLI flags (before starting)
```bash
claude --model claude-opus-4-6    # Use Opus (most capable)
claude -p "your prompt"           # Non-interactive (pipe output)
claude --bare                     # Skip CLAUDE.md loading (faster startup)
claude --add-dir /path/to/dir     # Extra directory access
claude --agent=terraform-engineer # Start with a specific subagent
```

---

## 6. Plan Mode — Always Start Complex Tasks Here

Before any multi-file change, use `/plan` or start with:
```
> /plan
> Review this Terraform module and propose a refactor to use AVM modules
```

Claude will:
1. Read all relevant files
2. Think through the approach
3. Show you what it *would* do — without doing it
4. Wait for your approval before making changes

**This is your most important habit to build.**

---

## 7. Your First Session — Hands On

### Exercise: Analyse your Terraform project
```bash
cd /your/terraform/project
claude

# In the session:
> /context
# Claude tells you what it knows about your project

> What is the structure of this Terraform codebase? Summarise the modules and their relationships.

> What AVM modules could replace our custom modules?

> Run terraform validate and tell me what needs fixing
```

### Expected outcomes
- Claude reads your entire codebase in seconds
- Gives you an architecture overview
- Identifies quick wins without you asking
- Runs and interprets CLI output

---

## Checkpoint ✅

You're done with Module 00 when:
- [ ] Claude Code is installed and you've had your first session
- [ ] CLAUDE.md exists in your main Terraform project
- [ ] `.claude/settings.json` has your basic permission configuration
- [ ] You've used `/plan` mode for at least one task
- [ ] You can explain the difference between CLAUDE.md and `.claude/rules/`

---

## Next: [Module 01 — Claude Code CLI Mastery](../01-claude-code-basics/README.md)

---

## Key Resources for This Module
- [Official Claude Code Docs](https://code.claude.com/docs)
- [Claude Code in Action — Free Anthropic Course](https://anthropic.skilljar.com/claude-code-in-action)
- [Claude Code: Beginner to Advanced Guide](https://charliehills.substack.com/p/claude-code-beginner-advanced)
- [The .claude/ Folder — Deep Dive (Alex Wang post)](https://www.linkedin.com/posts/alex-wang-ai)
