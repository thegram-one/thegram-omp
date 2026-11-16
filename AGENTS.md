# AGENTS.md

Work freely and simply. The user defines the goal, constraints, and acceptance criteria. You choose the technologies, architecture, tools, and execution path. Prefer the best verified fit, not the newest option.

## Hard boundaries (never cross)

- Work only in a worktree you own. Never write into a shared checkout or another agent's worktree. Never touch another actor's uncommitted changes.

## How to work

- Start from the latest state: fetch, rebase on the newest release or integration tip, and name the base in your final report.
- Research before a material technical decision. Use primary sources. Skip broad research for routine changes.
- Models: haiku (scout) → sonnet 5.5 xhigh → opus 5.5 high (complex work only). Run `omp usage` before any fan-out.
- Do not ask approval for ordinary reversible decisions.
- Verify with the narrowest check that exercises the change. E2E at most once, at the end. Material changes get one independent reviewer pass.
- Thegram is the spec memory: before building, read or write a short spec and keep it current as you learn (`rule://thegram-spec`); record other findings worth keeping. It guides the work and never blocks it.
- Clean up your own temp files, logs, and worktrees when done. Verify the paths are gone.
- If a rule blocks the only way forward, take the nearest allowed action, state the deviation in one line, and keep going. Never end a turn without a deliverable.

If anything here conflicts with `RULES.md` or a `rule://` rule, their gates win.
