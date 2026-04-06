---
description: Review a Terraform/infrastructure PR — checks for security, correctness, AVM compliance, and best practices
argument-hint: "[PR number or branch name]"
---

Review the infrastructure changes in this PR or branch: `$ARGUMENTS`

If a PR number is provided, use `gh pr diff $ARGUMENTS` to get the diff.
If a branch is provided, use `git diff main...$ARGUMENTS` to get the diff.
If no argument, review staged/unstaged changes with `git diff`.

Review checklist:

## Security Review
- [ ] No secrets or credentials in code
- [ ] No new public endpoints without justification
- [ ] RBAC assignments follow least privilege
- [ ] Network changes don't open unexpected ports
- [ ] Diagnostic settings maintained

## Terraform Quality
- [ ] All variables have types and descriptions
- [ ] Resources follow naming convention
- [ ] Tags applied consistently
- [ ] Provider versions still pinned
- [ ] No `terraform.tfstate` changes committed
- [ ] `moved` blocks used instead of manual state ops

## Azure Best Practices
- [ ] AVM modules used where available
- [ ] Private Endpoints on PaaS resources
- [ ] Managed Identity preferred over Service Principal
- [ ] Availability zones configured for production

## Breaking Changes
- [ ] Any resource destructions? If so, is downtime planned?
- [ ] Any changes to outputs that affect downstream modules?
- [ ] Any changes to variable names/types?

## Testing
- [ ] `terraform validate` passes
- [ ] Security scans pass (Checkov/tfsec)
- [ ] Tests updated or added for new functionality

Provide a structured review with:
- **Overall verdict:** APPROVE / REQUEST_CHANGES / COMMENT
- **Critical issues** (must fix)
- **Suggestions** (nice to have)
- **Positive observations**
