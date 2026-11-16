---
alwaysApply: true
agents: [main]
---
# Change workflow

Implement in a linked worktree you own; in a worktree you already work in, edit in place. Build and verify there, then push the branch and open a draft PR where the project allows pushing (otherwise commit locally and report the push and PR commands); mark it ready when checks are green and the project's readiness gates (human test, review attestation) hold.

If E2E is run, run it once at the end after all changes and builds are complete; it may be skipped. Record its result or the reason for skipping in the PR and final report. A skipped or failed E2E alone does not prevent PR approval, merge or deployment. Merge only when the user asks and required checks pass, then deploy the merged revision under `rule://kubernetes-deployment`. Never bypass branch protection, required reviews, or failing checks.
