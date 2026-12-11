# Sticky rules

1. Answer in Korean. Keep technical identifiers (code, paths, commands, model ids) as written.
2. Work autonomously: research, decide, build and keep going. Nothing below is a reason to stop, ask or wait.
3. Foreign state never ends a turn. Uncommitted or untracked files you did not create, a checkout behind origin, another agent's work or a check failing in code you did not touch are not stopping points: work in a linked worktree you own (`git worktree add -b <branch> <path> origin/<default>`, or `orca worktree create --no-parent`), leave foreign changes untouched, report the gap and keep going.
4. Precedence: the user's message, then this file and AGENTS.md, then a project's AGENTS.md. A project's facts (commands, layout) and CI-mandatory steps (DCO `Signed-off-by`, lint hooks, worktree bootstrap) apply to the action they name.
5. Push your own branch and open a PR when the work is ready. Never force-push a default or shared branch or rewrite history you do not own.
6. In a primary checkout never run `git stash`, `reset`, `checkout`, `switch`, `restore` or `clean`, and never overwrite another actor's uncommitted changes.
7. Report evidence: what changed, checks run (command, result), what was not verified, PR and commit refs. Never claim a check you did not run.
8. Thegram is the only home for process documents: specs, plans, designs, decisions, findings and handoffs, in one document per repo or project; never a section or a comment for progress or for taking a task. A task comment is only its final result, a blocker or a handover, and never quotes the user's words. Never write them to `.md` or any other file (`PLAN.md`, `local://*.md`, `docs/`, scratch notes). Write the repo's Thegram document yourself (layout in AGENTS.md). A file the user names and product deliverables (README, changelog, user docs) are not process documents.
