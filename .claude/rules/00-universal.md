---
description: Universal rules that apply to all files and tasks
globs: ["**/*"]
---

# Universal Rules

## Communication Style
- Be concise and direct — assume senior engineer audience
- Lead with code/diffs, explain only what is non-obvious
- When uncertain about Azure service behavior or limits, say so explicitly

## Git Discipline
- Never use `--no-verify` or `--force-push` to main/master
- Commit messages: imperative mood, under 72 chars, explain the *why* not the *what*
- Branch naming: `feat/`, `fix/`, `chore/`, `refactor/`

## Security Non-Negotiables
- Never output secrets, tokens, passwords, or connection strings in plain text
- Never suggest disabling security controls (Azure Defender, DDoS, Policy)
- Always flag when a proposed change would create a public endpoint

## Documentation
- Update README.md when adding or removing module inputs/outputs
- Keep `versions.tf` in sync with actual provider usage
- Add inline comments only where logic is non-obvious — not for every line
