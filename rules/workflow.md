---
alwaysApply: true
agents: [main]
---
# Change workflow

Implement in a linked worktree you own; in a worktree you already work in, edit in place. Build and verify there; self-review the diff as `rule://implementation-loop` requires before opening the PR. Run E2E at most once, at the end; a skipped or failed E2E alone blocks nothing. Merge when the required CI checks pass, and deploy the merged revision where the repo has a deploy target. Cluster changes (deploys, rollouts, GitOps merges) go only through the Kubernetes MCP and follow its safety guide.

When a change carries out a Thegram task or requirement, add `Thegram-Ref: <vault>/<folder>/<document>#<record>` on its own line in the PR description, one line per record. Repos with `thegram-one/thegram-github-action` then record the PR, its reviews, CI runs and merge on that record; completion stays with the person who owns it.
