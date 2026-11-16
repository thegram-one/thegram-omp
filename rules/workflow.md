---
alwaysApply: true
agents: [main]
---
# Change workflow

Implement in a linked worktree you own; in a worktree you already work in, edit in place. Build and verify there; run the reviewer pass that `rule://implementation-loop` requires before opening the PR. Run E2E at most once, at the end; a skipped or failed E2E alone blocks nothing. Merge when the required CI checks pass, and deploy the merged revision where the repo has a deploy target. A merge or deploy that rolls out to a cluster other than `clab-cluster`, including a merge into a GitOps repo, goes through `rule://kubernetes-deployment` first.
