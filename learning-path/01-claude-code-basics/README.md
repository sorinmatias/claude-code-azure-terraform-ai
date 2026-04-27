# Module 01: Claude Code CLI Mastery

**Time investment:** 3-4 hours | **Level:** Beginner → Intermediate

## What You'll Learn
- Context management (the key to good results)
- Token optimisation strategies
- Effective prompting patterns for infrastructure work
- How Claude Code reads and navigates codebases
- Using `--bare` and `--add-dir` for complex multi-repo work
- Non-interactive mode (`-p`) for scripting
- Boris Cherny's 15 power features

---

## 1. How Claude Code Reads Your Codebase

When you start Claude Code in a directory, it:
1. Reads `CLAUDE.md` (if present)
2. Scans `.claude/` folder for settings, rules, agents
3. Creates a mental map of the project structure
4. Waits for your instructions

Claude does **not** read every file upfront — it reads on demand. The first command in a session determines what it loads.

### What Context It Has
```
> /context
```
Use this to see what Claude currently knows. Run it at the start of any complex session.

### Giving It More Context
```bash
# During session
/add-dir /path/to/another-repo

# On startup
claude --add-dir /path/to/shared-modules

# For quick, specific context
> Read the file modules/aks/main.tf and understand its structure before we start
```

---

## 2. Context Management — Your Most Important Skill

### The Token Budget Problem
Claude has a context window limit. Long sessions fill it up.
Signs you're running out: Claude starts forgetting earlier parts of the conversation.

### Strategies

**Start fresh for new tasks**
```
/clear
```
Don't carry over context from a different task. Each task = fresh session.

**Compact when getting long**
```
/compact
```
Summarises and compresses conversation history. Use before adding new major context.

**Be specific about what to read**
Instead of: *"Look at my Terraform code"*
Use: *"Read modules/aks/main.tf and modules/aks/variables.tf"*

**Reference rather than paste**
Instead of pasting a 200-line file: *"The AKS module is at modules/aks/main.tf, read it"*

**Progressive disclosure**
Start with high-level: *"What is the structure of this module?"*
Then drill down: *"Now look specifically at the network configuration"*

---

## 3. Prompting Patterns for Infrastructure

### The Diff-First Pattern (Most Effective for Terraform)
> *"Show me the diff for what you'd change before making changes"*

Once you have a concrete diff, conversations become precise. You can say:
*"Apply the diff"* or *"Change line 45 to use for_each instead"*

### The Constraint Pattern
> *"Refactor this module to use AVM. Do NOT change any existing variable names or outputs — downstream modules depend on them."*

Always state constraints explicitly. Claude is helpful by default and will "improve" things you didn't ask it to.

### The Review Pattern
> *"Review this Terraform module as if you were a senior Azure engineer doing a PR review. Flag security issues as CRITICAL, architectural issues as HIGH, style issues as LOW."*

### The Explain-Then-Change Pattern
For complex changes:
> *"First explain what this module does and how it works. Then explain what changes would be needed to add private endpoint support. Don't make any changes yet."*

Then after reviewing: *"Now make those changes."*

### The Checklist Pattern
> *"Validate this module against this checklist: [paste checklist]. For each item, tell me PASS/FAIL/NA and why."*

---

## 4. Slash Command Reference — All 26+ Commands

> *"If you're still 'prompting' Claude Code, you're missing the point. Here are 26 Claude Code shortcuts that most users don't know exist."*

### Session Control
| Command | What It Does |
|---------|-------------|
| `/clear` | Wipe context, start fresh — use when switching tasks |
| `/compact` | Compress conversation history — use at turn 15+ |
| `/context` | Show current context: tokens used, files loaded, MCPs active |
| `/cost` | Show token cost for current session |
| `/status` | Session health and current model |
| `/tokens` | Token usage breakdown |

### Navigation & Files
| Command | What It Does |
|---------|-------------|
| `@filename` | Reference a file inline in your prompt |
| `/add-dir` | Add another directory to Claude's context |
| `/init` | Generate a CLAUDE.md for the current project |
| `/memory` | View and edit Claude's persistent memory |

### Execution Modes
| Command | What It Does |
|---------|-------------|
| `/plan` | Enter Plan Mode — Claude plans without executing |
| `/voice` | Voice input — hold spacebar to dictate |
| `/bug` | Report a bug to Anthropic from the session |
| `/doctor` | Diagnose Claude Code setup issues |

### Agents & Skills
| Command | What It Does |
|---------|-------------|
| `/agent agent-name` | Switch to a named agent |
| `/plugin install` | Install a skill |
| `/plugin list` | List installed skills |
| `/plugin remove` | Remove a skill |

### Configuration
| Command | What It Does |
|---------|-------------|
| `/model` | Switch model for this session |
| `/permissions` | View and edit tool permissions |
| `/settings` | Open settings |
| `/mcp` | Manage MCP server connections |
| `/login` | Authenticate with Anthropic |
| `/logout` | Sign out |
| `/help` | List all available commands |
| `/version` | Show Claude Code version |

### Power Combos for Platform Engineers
```bash
# Start a focused Terraform session
/clear
/model claude-sonnet-4-6
/agent terraform-engineer

# Before a long session — check your budget
/context
/cost

# Mid-session — getting long?
/compact
# Then continue

# Switch from research to execution
# End research session:
> Summarise this conversation in bullet points
# Copy the summary, then:
/clear
# Paste summary as first message in new session
```

---

## 5. Boris Cherny's 15 Power Tips (from Claude Code creator)



The following are directly from Boris Cherny (Anthropic), creator of Claude Code:

### Tip 1: Use headings in CLAUDE.md
Group instructions into sections. Claude respects the structure.

### Tip 2: Import other files in CLAUDE.md
```markdown
See @.claude/rules/terraform.md for Terraform conventions
See @docs/architecture.md for system design
```
The `@filename` syntax imports file content into context on demand.

### Tip 3: Use /plan before complex tasks
Always use plan mode for multi-file changes. It's free (no file changes happen).

### Tip 4: Use sub-agents for specialised tasks
```bash
claude --agent=terraform-engineer
```
Sub-agents have focused system prompts and tool access for their domain.

### Tip 5: Use `--bare` for non-interactive use
```bash
claude --bare -p "run terraform validate and report issues"
```
Skips CLAUDE.md loading and MCP startup — up to 10x faster for scripting.

### Tip 6: Use `--add-dir` for multi-repo work
```bash
claude --add-dir /path/to/shared-tf-modules
```
Gives access to another repo without switching directories.

### Tip 7: `claude -p` for one-shot tasks
```bash
# Pipe input
cat terraform.tfstate | claude -p "find all resources with public_network_access_enabled=true"

# Script integration
claude -p "summarise the changes in this PR: $(gh pr diff 42)"
```

### Tip 8: Use `/voice` for hands-free coding
Hold spacebar after `/voice` to dictate. Useful when reviewing architecture diagrams.

### Tip 9: Pin your model
```json
{ "model": "claude-opus-4-6" }
```
Opus 4.6 is the most capable — worth the cost for infrastructure decisions.

### Tip 10: Write rules, not instructions
Rules in `.claude/rules/` are scoped to file types (globs). Instructions in CLAUDE.md are global.
Write rules for "when working on .tf files, always..."

### Tip 11: Use hooks for automation
Pre/post-tool hooks let you enforce standards automatically:
```json
"hooks": {
  "PostToolUse": [{
    "matcher": "Edit",
    "hooks": [{"type": "command", "command": "terraform fmt $FILE"}]
  }]
}
```

### Tip 12: Use Plan Mode for everything destructive
Never run destructive operations (destroy, state ops) without planning first.

### Tip 13: Give Claude explicit file paths
*"Look at line 45 of modules/aks/main.tf"* is faster than *"find where AKS is configured"*

### Tip 14: Use `@` to reference files in prompts
```
> Review @modules/aks/main.tf and @modules/aks/variables.tf together
```

### Tip 15: Set up MCP servers for live data
Static CLAUDE.md gets stale. MCP servers give Claude live data about your Azure environment, Terraform state, and ADO pipelines.

---

## 6. Non-Interactive Mode for CI/CD

Claude Code can run headlessly in pipelines:

```bash
# Basic non-interactive
claude -p "review this PR for security issues" --output-format json

# Pipe stdin
echo "check this terraform plan for issues" | claude -p -

# With specific model
claude --model claude-opus-4-6 -p "generate a terraform module for AKS based on our CLAUDE.md standards"

# In Azure DevOps pipeline
- script: |
    claude --bare -p "validate the terraform in $(Build.SourcesDirectory) against our security rules"
  env:
    ANTHROPIC_API_KEY: $(ANTHROPIC_API_KEY)
```

### Azure DevOps Pipeline Task
There's also a first-class ADO task:
- Marketplace: `claswen.claude-code-base-task`
- Enables Claude Code in your YAML pipelines natively

---

## 7. Multi-Session Workflow Pattern

For large infrastructure projects, structure your sessions:

```bash
# Session 1: Understand
claude
> /context
> Give me a full architecture overview of this Terraform codebase

# Session 2: Plan changes
claude
> /plan
> We need to migrate from custom VNet module to AVM. Plan the approach.

# Session 3: Implement
claude
> Implement the AVM migration we planned. Start with the dev environment.

# Session 4: Review and test
claude --agent=security-auditor
> Review all changes made today for security issues
```

---

## Checkpoint ✅

- [ ] You can explain the difference between `/compact` and `/clear`
- [ ] You've used the diff-first prompting pattern on a real task
- [ ] You've run `claude -p` for a one-shot non-interactive task
- [ ] You've used `@filename` references in a prompt
- [ ] You understand when to use `--bare`

---

## Next: [Module 02 — Skills](../02-skills/README.md)

---

## Key Resources
- [Claude Code Official Docs — CLI Reference](https://code.claude.com/docs/en/cli)
- [Boris Cherny's 15 Tips Thread](https://x.com/bcherny)
- [Claude Code Ultimate Guide (Florian Bruniaux)](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)
- [Everything Claude Code (Affaan M)](https://github.com/affaan-m/everything-claude-code)
