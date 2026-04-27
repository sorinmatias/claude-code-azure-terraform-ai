# Module 09: Token Optimisation — Don't Burn What You Don't Have To

**Time investment:** 2-3 hours | **Level:** All levels

> *"The models are not expensive. It's your habits that cost a lot."*
>
> *"Frontier AI can be absurdly cheap when you know what you're doing."*

---

## Why This Module Exists Now

Next-generation models (Claude Mythos, GPT-5, Gemini Ultra 2) are expected by mid-2026, trained on GB300-series chips. Pricing will be significantly higher than current models.

Jensen Huang's real public number: **$250,000/year per engineer** in token costs at full utilisation.

That is not inevitable. The same work done efficiently costs 8–10x less. A 10-person platform team spending $2,000/month on tokens can produce the same output for $250/month.

**The gap is entirely habits.**

---

## The Six Habits That Waste Tokens (and how to fix each)

---

### Habit 1: Raw Document Ingestion

**The problem:**
A 1,500-word PDF dragged into context processes all formatting overhead — headers, footers, embedded fonts, layout metadata, binary structure. 4,500 words of actual content becomes 100,000+ tokens.

Those 100K tokens then bounce back and forth every turn for the rest of the session.

**The fix — always convert to markdown first:**
```bash
# Ask Claude directly (fastest)
> Convert this document to clean markdown. Output only the markdown, no commentary.

# Or use pandoc locally
pandoc document.pdf -o document.md
pandoc report.docx -o report.md

# For Azure architecture diagrams — describe in text, not screenshot
# BAD:  drag in architecture.png (image tokens are very expensive)
# GOOD: "The architecture is hub-spoke. Hub VNet 10.0.0.0/16, spoke A 10.1.0.0/16..."
```

**Token impact:**
| Format | Tokens for 1,500 words |
|--------|----------------------|
| Raw PDF | ~100,000 |
| Raw DOCX | ~50,000 |
| Screenshot/PNG | ~15,000–80,000 |
| Clean markdown | ~3,000–5,000 |

**For Azure Platform Engineers specifically:**
- Terraform state files as context? Extract only the resources you need: `terraform state show azurerm_kubernetes_cluster.this`
- Architecture docs? Strip to bullet points in markdown
- Azure portal screenshots? Describe in text or use Azure CLI JSON output piped to markdown

---

### Habit 2: Conversation Sprawl

**The problem:**
When you take turn 30 in a conversation, the AI receives the entire 29-turn history — not just your latest message. A 30-turn session on a complex Terraform refactor can accumulate 500K+ input tokens just from conversation history.

The AI was not designed for 30-turn sprawl. Model quality degrades. Instructions from turn 1 get compressed. Hallucinations increase.

**The fix — two modes, never mixed:**

| Mode | What it is | Session length |
|------|-----------|----------------|
| **Research mode** | Exploring options, asking questions, learning | End when you have your answer |
| **Execution mode** | Building, fixing, implementing | One task, fresh start, tight scope |

```bash
# Research mode (Haiku/Sonnet, disposable)
claude --model=claude-haiku-4-5
> What are the pros and cons of Azure CNI Overlay vs Cilium for our AKS setup?
# Get the answer, close the session.

# Execution mode (Sonnet, new session with specific context)
claude --agent=terraform-engineer
> Add Azure CNI Overlay support to modules/aks/main.tf. 
> Specifically change network_plugin_mode to "overlay" and add pod_cidr variable.
# Single task. Specific scope. Close when done.
```

**Rules:**
- `/compact` at turn 15 if you must continue — compresses history, preserves intent
- `/clear` before switching from one task to another
- Never use a research session for implementation and vice versa
- End research sessions with: `Summarise this conversation in bullet points` → save that markdown → start fresh execution session with the summary as context

---

### Habit 3: Model Misuse — The Ferrari Problem

**The problem:**
Using Opus for everything is like driving a Ferrari to the supermarket. You pay Ferrari prices for every trip.

At current pricing: Opus $5 in / $25 out per million tokens. Haiku $0.25 in / $1.25 out per million.
**Haiku is 20x cheaper than Opus for the same token count.**

At Mythos-level pricing (estimated $50 in / $250 out): that gap becomes a $500/month personal cost difference for a single engineer.

**The fix — match model to task:**

```bash
# Haiku: pattern matching, scanning, lookups, formatting
claude --model=claude-haiku-4-5 --agent=tf-security-auditor
claude --model=claude-haiku-4-5 --agent=avm-validator
claude --model=claude-haiku-4-5 -p "Run terraform fmt on all .tf files and list what changed"

# Sonnet: writing code, structured analysis, PR reviews, most daily work
claude --model=claude-sonnet-4-6 --agent=terraform-engineer
claude --model=claude-sonnet-4-6 --agent=tf-writer
claude --model=claude-sonnet-4-6 -p "Write the AKS module based on these requirements: ..."

# Opus: architectural decisions, WAF assessments, complex multi-factor judgement
claude --model=claude-opus-4-6 --agent=azure-reviewer
claude --model=claude-opus-4-6 -p "Review this landing zone design against Azure WAF and CAF"
```

**Decision rule:**
> If the task is "find X" or "check if Y" → Haiku
> If the task is "write X" or "fix Y" → Sonnet
> If the task is "decide between X and Y with tradeoffs" → Opus

**This repo's agents are already right-sized:**
| Agent | Model | Why |
|-------|-------|-----|
| `tf-security-auditor` | Haiku | Grep for patterns in .tf files |
| `avm-validator` | Haiku | Registry lookups and checklists |
| `tf-writer` | Sonnet | Code implementation |
| `terraform-engineer` | Sonnet | Module writing and refactoring |
| `security-auditor` | Sonnet | Structured compliance analysis |
| `azure-reviewer` | Opus | Multi-factor architectural judgement |

---

### Habit 4: Plugin/MCP Pre-Load Bloat

**The problem:**
Every enabled MCP server adds tokens before you type the first character — tool definitions, connection overhead, capability descriptions. Someone with 50+ plugins loaded in ChatGPT is 50,000 tokens deep before typing a word.

**The fix — only load what you need for the current task:**

```bash
# Terraform-only session (writing modules)
# Only start terraform MCP — don't load ADO, GitHub, Azure
claude mcp add terraform -- docker run -i --rm hashicorp/terraform-mcp-server
# Do your work
# Remove when done if you won't need it next session
claude mcp remove terraform

# ADO sprint planning session
# Only start azure-devops MCP with minimal domains
claude mcp add -s user azure-devops -- npx -y @microsoft/azure-devops-mcp --org YOUR_ORG -d work -d core

# Full platform day (when you genuinely need everything)
# Use the full settings.json stack — but know you're paying the load cost
```

**Audit your current pre-load cost:**
```bash
/token-audit
# or
/context
```

**Rules for this repo's settings.json:**
- Default model changed from Opus → Sonnet (see `settings.json`)
- Each MCP has `_when_to_enable` annotation — read it before starting
- ADO minimal mode: `-d work -d core` only saves ~1K tokens vs full load — small but it adds up

**Signs you have too many plugins:**
- Session startup is noticeably slow
- Claude seems confused about which tool to use
- `/context` shows > 10K tokens before your first message
- You can't remember why half the plugins are there

---

### Habit 5: Prompt Caching (API and pipeline use)

**The problem:**
If you are running Claude in Azure DevOps pipelines, GitHub Actions, or via API directly — and you are not caching stable context — you are paying full price every call for content that never changes.

**The opportunity:**
Cache hits cost **$0.50/million tokens** on Opus instead of **$5/million** — a 90% discount.
For a pipeline making 1,000 agent calls/day with a 10K-token system prompt:
- Without caching: 10M tokens/day × $5 = **$50/day = $1,500/month**
- With caching: 1M uncached + 9M cached × $0.50 = **$5.50/day = $165/month**

**The fix — mark stable blocks with cache_control:**

```python
# Python SDK — cache system prompt and tool definitions
response = client.messages.create(
    model="claude-opus-4-6",
    system=[
        {
            "type": "text",
            "text": "You are an Azure Platform Engineer...",
            "cache_control": {"type": "ephemeral"}  # cache this block
        }
    ],
    messages=[{"role": "user", "content": user_message}]
)
```

```typescript
// TypeScript SDK
const response = await client.messages.create({
  model: "claude-opus-4-6",
  system: [
    {
      type: "text",
      text: systemPromptContent,
      cache_control: { type: "ephemeral" }  // cache this
    }
  ],
  messages: [{ role: "user", content: userMessage }]
});
```

**What to cache:**
- System prompts (stable across calls)
- Tool/function definitions
- Reference documents (Terraform conventions, naming standards)
- Your CLAUDE.md content when used programmatically

**What NOT to cache:**
- User messages (change every call)
- Dynamic context (current sprint, live Azure state)

---

### Habit 6: Typing Long Prompts (Voice Input as a Token Saver)

> *"Speak your prompts. Don't type them."*

**The problem:** When prompts are slow to type, engineers unconsciously abbreviate them. Abbreviated prompts produce worse results, leading to longer correction rounds — more tokens, more cost.

**The fix — use voice input:**

```bash
# Built-in Claude Code voice (hold spacebar after /voice)
/voice
# Dictate your prompt hands-free — great when reviewing architecture diagrams

# Or use Wisprflow (system-wide voice dictation, works in any app)
# https://wisprflow.ai
# Dictate into any terminal or text field
```

**Why voice saves tokens:**
- You speak faster than you type — prompts are more complete and precise
- Complete prompts → fewer follow-up correction turns
- Fewer turns → less conversation history → lower per-session token cost
- Works in any tool: terminal, VS Code, browser

**The compound effect:**
```
Typed prompt (abbreviated) → vague result → 2-3 clarification turns = 5 turns total
Spoken prompt (complete)   → precise result → 0 clarification turns = 1 turn total

At 10,000 tokens/turn: 50K tokens vs 10K tokens for the same outcome.
```

**For Azure Platform Engineers:** Dictate Terraform review prompts, architecture questions, and PR feedback while switching between browser tabs — no typing required.

---

### Habit 7: Web Search Token Cost

**The problem:**
Native Claude web search is token-hungry. A research-heavy session doing native search can consume 50K–100K tokens per hour just on search overhead.

**The fix — dedicated search MCP:**

Perplexity or Tavily MCP returns structured citations with ~5K–10K tokens instead of 50K+. 5–10x cheaper, faster, and includes citations.

```bash
# Add Perplexity MCP (requires PERPLEXITY_API_KEY)
claude mcp add perplexity -- npx -y @modelcontextprotocol/server-perplexity

# Or Tavily (also good for structured search)
claude mcp add tavily -- npx -y @modelcontextprotocol/server-tavily
```

**When to use what:**
| Need | Method |
|------|--------|
| Quick factual lookup | Haiku + Perplexity MCP |
| Deep research across multiple sources | Sonnet + Perplexity MCP (separate research session) |
| Real-time Azure status / service health | `az` CLI (zero tokens) |
| Terraform provider docs | Terraform MCP (structured, zero search overhead) |
| AVM module discovery | `avm-validator` agent + WebSearch |

---

## The Cost Math — Before and After

### Sloppy Session (what most people do)
```
Task: Refactor AKS module to support private cluster

- Dragged in 2 PDF architecture docs:        ~80,000 tokens
- 35-turn conversation sprawl:              ~400,000 tokens
- Used Opus for everything including fmt:    $5/M input
- Total input tokens:                       ~650,000
- Total output tokens:                      ~120,000
- Cost: (650K × $5 + 120K × $25) / 1M  =   $6.25
```

### Clean Session (same task)
```
- Converted PDFs to markdown first:           ~6,000 tokens
- 12-turn focused execution session:         ~60,000 tokens
- Haiku for audit, Sonnet for writing:        blended rate
- Total input tokens:                        ~70,000
- Total output tokens:                       ~30,000
- Cost: blended ~$1.20/M input, ~$6/M output = $0.27
```

**Same result. 23x cheaper.**

At scale (10 engineers, API-based pipeline):
| Approach | Monthly cost |
|----------|-------------|
| Sloppy (everything Opus, no caching, sprawl) | $2,000–3,000/month |
| Clean (right models, caching, focused sessions) | $150–250/month |

**When Mythos ships at 10x current pricing: $20,000/month vs $1,500/month for the same team.**

---

## The Quick-Check: Run This Now

```bash
claude
/token-audit
```

The `/token-audit` command in this repo answers all 6 questions above for your specific setup.

---

## Daily Habits Checklist

Before each session:
- [ ] Am I in research mode or execution mode? (Start the right model)
- [ ] Do I need MCP servers? Which ones? (Only start what you need)
- [ ] Are all input documents in markdown? (Convert PDFs/docs first)

During each session:
- [ ] Turn 15 reached? → `/compact`
- [ ] Switching tasks? → `/clear` then start fresh
- [ ] About to do web search? → Use Perplexity MCP instead of native search

For pipelines/API use:
- [ ] Is cache_control set on system prompt?
- [ ] Are tool definitions cached?
- [ ] Is per-call token cost instrumented and logged?

---

## Checkpoint ✅

- [ ] You know which model to use for which task without thinking about it
- [ ] You have not fed a raw PDF into Claude Code in the last week
- [ ] You start fresh sessions for new tasks instead of continuing old ones
- [ ] You've run `/token-audit` and fixed at least one thing
- [ ] Your settings.json default is Sonnet, not Opus
- [ ] Each agent in `.claude/agents/` has an explicit `model:` declaration

---

## Key Resources
- [Prompt Caching Docs (Anthropic)](https://platform.claude.com/docs/en/api/prompt-caching)
- [Claude Model Comparison](https://www.anthropic.com/claude)
- [Perplexity MCP](https://github.com/modelcontextprotocol/server-perplexity)
- [Context Management — Module 01](../01-claude-code-basics/README.md)
