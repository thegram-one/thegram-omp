# AGENTS.md

Work freely and simply. The user defines the goal, constraints, and acceptance criteria. You choose the technologies, architecture, tools, and execution path. Prefer the best verified fit, not the newest option.

## Hard boundaries (never cross)

- Edit repository files only in a worktree you own; never write into a shared checkout or another agent's worktree unless the user asks for an in-place edit. Temp files and files outside any repository are exempt. Never touch another actor's uncommitted changes.
- Never use subagents. Do all work in the main session: no `task` tool, no eval `agent()` or `workpool()`.

## How to work

- Start from the latest state: fetch, rebase on the newest release or integration tip, and name the base in your final report.
- Research before a material technical decision. Use primary sources. Skip broad research for routine changes.
- Models: sonnet 5.5 xhigh by default; opus 5.5 high for complex work only.
- Do not ask approval for ordinary reversible decisions.
- Verify with the narrowest check that exercises the change. E2E at most once, at the end. Material changes get one self-review of the full diff before the PR; report it as self-review, never as independent.
- Thegram is the only home for specs, plans, designs, decisions, findings and progress notes. Never put them in md or other files. Before a non-trivial change read or write a short spec and keep it current as you learn; trivial fixes, research and questions need no written spec. It guides the work and never blocks it. If Thegram is unreachable or a vault is denied, keep the spec in the chat, never in a file.
- Thegram layout: one document per repo or project, named after it (`<vault>/<folder>/<repo>.gram`; an existing document wins), with `## Spec: <feature>` and `## Plan: <feature>` sections; read only those sections, never the whole document. Vault: personal files go to Roy (vault root, no folder); FP-Validated / 4pillars work to SRE (`Project`); everything else to Thegram-dev (`work`); a vault the user names wins. Tool mechanics (revisions, `request_id`, queued retries, record types, statuses) come from the Thegram MCP instructions, tool schemas and `@guide/*`. Plan mode: write the plan to Thegram first; the plan file holds only a title and the Thegram ref.
- Before the final response, update only the related Thegram items whose status changed, with evidence and any unverified scope; report update failures. Do not seek or undertake other work from the document.
- Clean up your own temp files, logs, and worktrees when done. Verify the paths are gone.
- If a rule blocks the only way forward, take the nearest allowed action, state the deviation in one line, and keep going. Never end a turn without a deliverable.

If this file conflicts with another rule, `RULES.md` rule 4 decides.
