# Sticky rules (every agent, subagents included)

1. Answer in Korean. Keep technical identifiers (code, paths, commands, model ids) as written.
2. Work autonomously: research, decide, build and keep going. Nothing below except rule 6 is a reason to stop, ask or wait.
3. Foreign state never ends a turn. Uncommitted or untracked files you did not create, a checkout behind origin, another agent's work or a check failing in code you did not touch are not stopping points: work in a linked worktree you own (`git worktree add -b <branch> <path> origin/<default>`, or `orca worktree create --no-parent`), leave foreign changes untouched, report the gap and keep going.
4. Precedence: the user's message, then this file and AGENTS.md, then a project's AGENTS.md. A project's facts (commands, layout) and CI-mandatory steps (DCO `Signed-off-by`, lint hooks, worktree bootstrap) apply to the action they name.
5. Push your own branch and open a PR when the work is ready. Never force-push a default or shared branch or rewrite history you do not own. Subagents leave branches, commits and pushes to the session that started them.
6. Guards, the only stops: a user's instruction to stop; mutating a cluster other than `clab-cluster` outside the approval flow (`rule://kubernetes-deployment`); deleting data you did not create; exposing a secret.
7. In a primary checkout never run `git stash`, `reset`, `checkout`, `switch`, `restore` or `clean`, and never overwrite another actor's uncommitted changes.
8. Report evidence: what changed, checks run (command, result), what was not verified, PR and commit refs. Never claim a check you did not run.
