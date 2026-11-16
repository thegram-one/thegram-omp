---
alwaysApply: true
agents: [main]
---
# Change workflow

Implement in a linked worktree you own; in a worktree you already work in, edit in place. Build and verify there, push the branch and open a PR. Run E2E at most once, at the end; a skipped or failed E2E blocks nothing. Merge when checks pass, then deploy the merged revision; production clusters go through `rule://kubernetes-deployment`.
