---
description: Audit this session and workspace for token waste — the "stupid button" for Azure platform engineers
---

Run a token efficiency audit. Answer each question honestly and produce a prioritised fix list.

## Question 1: Document Formats
Scan the current directory for files that are being fed as raw binary/structured formats when markdown would suffice:
```bash
find . -name "*.pdf" -o -name "*.docx" -o -name "*.xlsx" -o -name "*.pptx" | grep -v ".git" | head -20
find . -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" | grep -v ".git" | grep -v "diagram" | head -10
```
Flag any PDF, Office doc, or image used as context input that contains text. These should be converted to markdown first.

**Cost impact:** A 1,500-word PDF → ~100K tokens raw vs ~4K tokens as markdown. 25x waste.

## Question 2: Conversation Sprawl Check
Report the current session turn count: how many exchanges are in this conversation?
- Under 10 turns: green
- 10–20 turns: yellow — consider `/compact` soon
- Over 20 turns: red — start a fresh session after this task

**Rule:** Every turn re-sends the entire conversation. 30-turn conversations are the single biggest source of context window waste.

## Question 3: Model Misuse Check
List the models assigned to each agent in `.claude/agents/`:
```bash
grep -h "^model:" .claude/agents/*.md 2>/dev/null || echo "No model declarations found"
```
Flag any agent doing pattern-matching or structured lookup that is assigned Opus or Sonnet.

**Model decision framework:**
| Task type | Right model | Wrong model |
|-----------|-------------|-------------|
| Grep/scan .tf files for patterns | Haiku | Sonnet/Opus |
| Write/fix Terraform code | Sonnet | Opus |
| WAF assessments, architectural decisions | Opus | Haiku/Sonnet |
| Registry lookups, AVM checklist | Haiku | Sonnet/Opus |
| Format checking, lint output | Haiku | Anything more |

## Question 4: Context Pre-Load Audit
Check what is loading before you type:
```bash
# Count rules files and estimate their token load
wc -l .claude/rules/*.md 2>/dev/null
wc -l CLAUDE.md 2>/dev/null
# Count active MCP servers
grep -c '"command"' .claude/settings.json 2>/dev/null
```
Flag if:
- CLAUDE.md exceeds 300 lines (~4K tokens) — it should be under that
- More than 4 MCP servers configured (each adds startup overhead)
- Rules files total more than 500 lines across all files

## Question 5: Prompt Caching Check (API/pipeline use only)
If using Claude via API or in CI pipelines:
- Is `cache_control: {"type": "ephemeral"}` set on system prompt blocks?
- Are tool definitions cached?
- Are reference documents cached?

Cache hits cost 50 cents/million vs $5/million on Opus — **90% discount on repeated stable content.**
Skipping caching on a 1,000-agent-call/day pipeline wastes ~$4,500/month at Opus pricing.

## Question 6: Web Search Method
Is web search being done via native Claude (expensive) or a dedicated MCP like Perplexity?
```bash
grep -i "perplexity\|brave\|tavily" .claude/settings.json 2>/dev/null || echo "No search MCP configured"
```
Native Claude web search: ~50K–100K tokens per research session.
Perplexity/Tavily MCP: ~5K–10K tokens for same results, 5x faster, with citations.

---

## Output Format

```markdown
## Token Audit Results

### 🔴 Critical Waste (fix immediately)
- [Issue]: [Estimated tokens wasted per session]
- Fix: [Specific action]

### 🟡 Moderate Waste (fix this week)
- [Issue]: [Impact]
- Fix: [Specific action]

### 🟢 Already Optimised
- [What's already efficient]

### Estimated Savings
Before: ~[X]K tokens per typical session
After fixes: ~[Y]K tokens per typical session
Reduction: [Z]%

### Priority Fix List
1. [Highest impact first]
2. ...
```
