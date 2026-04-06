# Module 07: Azure DevOps Integration

**Time investment:** 3-4 hours | **Level:** Advanced

## What This Module Covers

Full integration of Claude Code with Azure DevOps — running Claude in pipelines, managing boards from terminal, reviewing PRs with AI, and building an AI-assisted platform engineering workflow.

---

## 1. Azure DevOps MCP Deep Dive

### Setup Recap (from Module 03)
```json
// .claude/settings.json
{
  "mcpServers": {
    "azure-devops": {
      "command": "npx",
      "args": ["-y", "@microsoft/azure-devops-mcp", "--org", "YOUR_ORG", "-d", "work", "-d", "git", "-d", "pipelines"]
    }
  }
}
```

### Daily Board Management from Terminal

**Morning routine:**
```bash
claude
# Requires ADO MCP

> Show me my assigned work items in the current sprint with their status
> Which items are in "In Progress" state for more than 5 days?
> Are there any blocked items in the team backlog?
```

**Creating and updating work items:**
```bash
> Create a new work item:
> Title: "Upgrade AKS cluster to Kubernetes 1.31"
> Type: User Story
> Description: [your description]
> Area Path: Platform/Infrastructure
> Iteration: Current sprint
> Story Points: 5
> Tags: AKS, Kubernetes, Upgrade

> Update work item 1234: change status to "In Progress"
> Add comment: "Starting analysis of breaking changes between 1.29 and 1.31"
```

**Sprint reporting:**
```bash
> Using WIQL, query all work items completed in the last sprint.
> Generate a sprint summary with:
> - Total story points delivered
> - Items by type (Bug/Story/Task)
> - Any items carried over
> - Team velocity trend
```

---

## 2. Dariusz Parys's Real-World ADO Setup

This is a battle-tested configuration from production (Medialesson/Dariusz Parys):

### Directory Structure
```
.claude/
├── agents/
│   └── bicep-module-reviewer.md    # Reviews Bicep for consistency + AVM
├── commands/
│   └── project-platform/
│       ├── prepare-pbi.md          # Validates and transforms PBIs for LLM
│       ├── pbi-tasks.md            # Breaks PBIs into implementation steps
│       ├── my-sprint-work.md       # My current sprint items
│       └── sprint-summary.md       # Team sprint visibility
└── rules/
    └── 03-infra.md                 # Bicep/Terraform conventions
```

### prepare-pbi Command
```markdown
---
description: Validate and transform a PBI from ADO into LLM-friendly format
argument-hint: "[work-item-id]"
---

Fetch work item $ARGUMENTS from Azure DevOps.

Validate it has:
- Clear acceptance criteria
- Linked design document or ADR (if architectural)
- Story points estimated
- Correct area path and iteration

Transform into structured format:
1. Summary (2 sentences)
2. Technical requirements (bullet list)
3. Definition of Done (checkboxes)
4. Implementation hints (what files/modules are likely affected)
5. Open questions that need clarification before starting

If work item is missing critical information, list what's needed before work can begin.
```

### pbi-tasks Command
```markdown
---
description: Break a PBI into sequenced implementation tasks
argument-hint: "[work-item-id]"
---

Fetch work item $ARGUMENTS from Azure DevOps.
Read the codebase to understand the current state.

Create a sequenced implementation plan:
1. List all tasks in order (T1, T2, T3...)
2. For each task: estimated hours, files to change, test approach
3. Identify parallelisable tasks
4. Flag any tasks that need external input or review

Create child tasks in ADO for each item.
Set the parent PBI to "In Progress".
```

### Bicep Module Reviewer Agent
```markdown
---
name: bicep-module-reviewer
description: Reviews Bicep modules for consistency, best practices, and AVM opportunities
tools: Read, WebFetch, WebSearch
---

You review Bicep infrastructure modules.

For every review:
1. Check consistency with existing modules (naming, parameters, outputs)
2. Verify against Azure Verified Module specifications
3. Flag if an AVM Bicep module exists that could replace the custom code
4. Check for: missing descriptions, no default values where sensible, missing secure decorator on sensitive params
5. Validate deployment syntax

Output: structured review with severity-tagged findings.
Use web search to check current AVM module availability.

Key resource: https://aka.ms/AVM
```

---

## 3. Claude Code in Azure DevOps Pipelines

### Method 1: Claude Code Base Task (Marketplace)

Install the ADO task: `claswen.claude-code-base-task`

```yaml
# azure-pipelines.yml
- task: ClaudeCodeBaseTask@1
  displayName: "AI Code Review"
  inputs:
    anthropicApiKey: $(ANTHROPIC_API_KEY)
    prompt: |
      Review the Terraform changes in this PR for:
      1. Security issues
      2. Missing tags
      3. Breaking changes to module interfaces
      Output a structured review.
  env:
    ANTHROPIC_API_KEY: $(ANTHROPIC_API_KEY)
```

### Method 2: Direct CLI in Pipeline

```yaml
# azure-pipelines.yml
trigger:
  - main

pr:
  branches:
    include: ["*"]

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Validate
    jobs:
      - job: TerraformValidate
        steps:
          - checkout: self

          - script: npm install -g @anthropic-ai/claude-code
            displayName: Install Claude Code

          - script: |
              terraform init -backend=false
              terraform validate
              terraform fmt -check -recursive
            displayName: Terraform Validate + Format

          - script: checkov -d . --framework terraform --output cli --output junitxml --output-file-path ./reports/
            displayName: Checkov Security Scan

          - script: |
              # AI-powered review of changes
              git diff origin/main...HEAD -- '*.tf' | \
              claude --bare -p "Review these Terraform changes for security issues, anti-patterns, and Azure best practice violations. Format output as GitHub markdown with severity labels." \
              > $(Agent.TempDirectory)/ai-review.md
              cat $(Agent.TempDirectory)/ai-review.md
            displayName: AI Terraform Review
            env:
              ANTHROPIC_API_KEY: $(ANTHROPIC_API_KEY)

          - task: PublishTestResults@2
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: reports/*.xml
            displayName: Publish Security Scan Results
```

### Method 3: PR Comment Bot

```yaml
# Post AI review as PR comment
- script: |
    AI_REVIEW=$(git diff origin/main...HEAD -- '*.tf' | \
      claude --bare -p "Review these Terraform changes concisely. Flag CRITICAL/HIGH/MEDIUM/LOW issues.")
    
    az devops configure --defaults organization=https://dev.azure.com/$(System.TeamFoundationCollectionUri) project=$(System.TeamProject)
    
    az repos pr update \
      --id $(System.PullRequest.PullRequestId) \
      --description "$AI_REVIEW"
  displayName: Post AI Review Comment
  env:
    ANTHROPIC_API_KEY: $(ANTHROPIC_API_KEY)
    AZURE_DEVOPS_EXT_PAT: $(System.AccessToken)
```

---

## 4. Claude Code on Azure Foundry (Enterprise)

For regulated environments where data must stay in Azure:

**Documentation:** https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code

**Setup:**
```bash
# Set Azure Foundry endpoint
export ANTHROPIC_BASE_URL=https://your-ai-hub.openai.azure.com
export ANTHROPIC_API_KEY=your-azure-api-key

# Configure in pipeline
- script: claude --bare -p "review this code"
  env:
    ANTHROPIC_BASE_URL: $(AZURE_FOUNDRY_ENDPOINT)
    ANTHROPIC_API_KEY: $(AZURE_FOUNDRY_API_KEY)
```

**Benefits for enterprise:**
- Traffic never leaves your Azure tenant
- Full audit logs via Azure Monitor
- RBAC-controlled access
- Cost via Azure billing (not Anthropic direct)
- Compliance: SOC2, ISO 27001, etc.

---

## 5. GitHub Actions Alternative

```yaml
# .github/workflows/terraform-review.yml
name: Terraform AI Review

on:
  pull_request:
    paths: ['**.tf', '**.tfvars']

jobs:
  ai-review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Get PR diff
        id: diff
        run: |
          git diff origin/${{ github.base_ref }}...HEAD -- '*.tf' > /tmp/tf-diff.txt
          echo "diff_file=/tmp/tf-diff.txt" >> $GITHUB_OUTPUT

      - name: AI Security Review
        id: review
        run: |
          REVIEW=$(cat ${{ steps.diff.outputs.diff_file }} | \
            claude --bare -p "You are a Terraform security reviewer. Review these changes for: 1) Security issues 2) Missing Azure tags 3) Anti-patterns 4) Breaking changes. Format as markdown with emoji severity indicators. Be concise.")
          echo "review<<EOF" >> $GITHUB_OUTPUT
          echo "$REVIEW" >> $GITHUB_OUTPUT
          echo "EOF" >> $GITHUB_OUTPUT
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Comment PR
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          header: ai-terraform-review
          message: |
            ## AI Terraform Review
            ${{ steps.review.outputs.review }}
```

---

## 6. Workload Identity Federation (No Secrets)

Set up Azure DevOps ↔ Azure OIDC auth — no service principal client secrets:

```bash
claude

> Generate Terraform code to configure Workload Identity Federation between:
> - Azure DevOps organisation: MY_ORG
> - Azure Subscription: $SUBSCRIPTION_ID
> 
> Should:
> 1. Create a user-assigned managed identity
> 2. Configure federated identity credentials for ADO service connection
> 3. Assign Contributor role on the subscription (scoped to rg-terraform-state RG)
> 4. Create the Azure DevOps service connection YAML configuration
> 5. Create the Azure Storage Account for Terraform state with the MI access
```

---

## 7. Building the Full CI/CD Pipeline

### The Complete Terraform Pipeline Pattern

```bash
claude --agent=terraform-engineer

> Design a complete CI/CD pipeline for our Terraform monorepo.
> Requirements:
> - Multi-environment: dev, staging, prod
> - Path-based triggers (only run for modules that changed)
> - Validation: fmt, validate, checkov, tfsec, infracost
> - PR: post plan as comment, require approval
> - Apply: automated for dev, manual approval for staging/prod
> - State: Azure Storage Account with managed identity auth
> - Auth: Workload Identity Federation (no secrets)
> - Notifications: Teams/Slack on failures
> 
> Create the Azure DevOps YAML pipeline and all supporting Terraform for the pipeline infrastructure itself.
```

---

## Checkpoint ✅

- [ ] Claude Code is configured to post PR review comments in your ADO projects
- [ ] You can manage ADO work items from the Claude Code terminal
- [ ] You've set up at least one ADO pipeline step using Claude Code
- [ ] You understand the difference between Marketplace task and direct CLI approaches
- [ ] You've evaluated Microsoft Foundry for your organisation's compliance needs

---

## Next: [Module 08 — Advanced Patterns](../08-advanced-patterns/README.md)

---

## Key Resources
- [Azure DevOps MCP (Microsoft Official)](https://github.com/microsoft/azure-devops-mcp)
- [Claude Code with Azure DevOps (Dariusz Parys)](https://medium.com/medialesson/how-i-use-claude-code-with-azure-devops-ec2901a2d546)
- [Claude Code Base Task — ADO Marketplace](https://marketplace.visualstudio.com/items?itemName=claswen.claude-code-base-task)
- [Claude Code on Microsoft Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/configure-claude-code)
- [Enterprise Setup Guide](https://devblogs.microsoft.com/all-things-azure/claude-code-microsoft-foundry-enterprise-ai-coding-agent-setup/)
- [CI/CD Setup with Claude Code](https://github.com/luongnv89/claude-howto/blob/main/01-slash-commands/setup-ci-cd.md)
