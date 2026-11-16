---
description: Run a spec-worthy change as a short spec loop with the spec kept in Thegram.
agents: [main]
---

# Thegram spec loop

A spec is the context an agent would otherwise guess: what is being built, the constraints, and how done is known. Keep it small and living in Thegram; tests in the repo are its executable part. Writing the whole spec up front and never touching it again is waterfall.

Use it for a spec-worthy change: new or changed behavior, several files or services, a new constraint. Skip it for trivial fixes (typo, a one-line fix with its test, mechanical edits) unless they change a security boundary or public contract, and for research and questions. Independent review is a separate gate defined by `rule://implementation-loop`.

Load `skill://thegram-cloud` before the first Thegram call. If Thegram is unavailable, keep the spec in the chat answer, build against it, and report the Thegram steps as not done.

## Where

| Subject | Vault | Spec document |
|---|---|---|
| FP-Validated / 4pillars (`~/4pillars*`, `ovh-cluster`, `aks-cluster`, `*-operator-roy`, fp-guard) | SRE `@mounts/v-vwr6u3j6g5anhr56xrdns` | `Project/spec-<repo>-<feature>.gram` |
| Thegram product (`~/thegram*`, `thegram-one` org repos such as `~/i7m-gitops` and `~/kube-gateway`, Thegram MCP, skill, server) | Thegram-dev `@mounts/v-reyq56lgwgdetm6z4h2x4` | `work/spec-<repo>-<feature>.gram` |
| Personal (omp config, homelab, `clab-cluster`, notes) | Clab `@mounts/v-yepgfergis4tf3sh4mu3w` | `spec-<repo>-<feature>.gram` at the vault root |

- A vault the person names overrides the table. One spec lives in one vault; never copy a record into a second vault. `hub-*` vaults are read-only.
- Subject unclear or spanning two vaults: write nothing to Thegram, keep the spec in the chat answer, finish the build, then ask once which vault. After a refusal, write nowhere else.

## Start, before code

1. Find: `vault_ask {question, scope, terms}` with the repo and feature words, `scope` being the spec document's folder (the vault itself for Clab). On `E_TIMEOUT`, browse that folder with `vault_ask {op: "browse", path}`. Extend a matching document; create the spec document above only when none exists.
2. Read: `vault_ask {op: "browse", path: "<doc>", resume: true}` gives goals, decisions, risks and checks but not requirements; read those with `vault_read {refs: ["<doc>§Spec: <feature>"]}` (heading text without `##`). A bare `vault_read {refs: ["<doc>"]}` returns only the outline, which lists the headings.
3. Write what is missing in one edit, a few lines in total, under `## Spec: <feature>`, giving every record an explicit `id`:
   - `goal` (x `active`): what is being built, one sentence.
   - `requirement`: one testable behavior each; name its test in `d`.
   - `decision`: `proposed` for an agent's choice; `accepted`, with the person's words in `d`, when they decided it in the conversation.
   - `risk` (x `open`) only for a known unknown. Out of scope goes in the section text.

A new section and its records go in one edit: the `section` text holds `[[id]]` lines and every `add` uses `place: "none"`. Later records use `place: {after: "<last spec record id>"}` so they stay in the section.

A `ref` must open: a URL on a real host (PR, CI run, file at a pushed commit), a Thegram ref, or `sha256:<digest>`. A local path or unpushed commit goes in `d`; resume reports any other ref as `invalid_reference`.

## Loop

Build against the spec. When validation or the build exposes a gap or a wrong assumption, update the spec first, then the code: add a requirement, or replace a decision. An agent's own decision may be set to `superseded` with a new one that `replaces` it; for a decision the person made, add the replacement as `proposed` with a `replaces` link, leave theirs unchanged, and tell them. Refine the spec only while that is cheaper than fixing a misunderstanding in code. One edit per iteration.

## Done

- Back each requirement with an `evidence` record that `supports` it (one record may cover several): `d` holds the command and its result; `ref` holds the PR or CI run when one exists.
- One `history` record: what changed, checks run, commit SHA and PR. Set the goal to `completed` after any required reviewer pass, once every requirement has evidence.
- A write whose receipt says `queued` is not saved: resend the identical call until `sync.state` is `synced`.

## Authority

Thegram shows an agent-set status as claimed until the person confirms it in the app inbox (판단 요청). Tasks and events are the person's (Inbox only). An agent's `accepted` or `actionable` is never approval to deploy or mutate anything.
