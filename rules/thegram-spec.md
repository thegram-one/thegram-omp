---
description: Keep a short living spec in Thegram for any change worth one.
agents: [main]
---

# Thegram spec loop

The spec is what an agent would otherwise guess: what is being built, the constraints, and how done is known. Decide it yourself from research, keep it short, and build from it autonomously. It guides the work and never blocks it.

1. Before building, find the spec: browse the vault folder below (`vault_ask {op: "browse", path: "<mount>/<folder>"}`, the vault root for Clab), then read the matching document with `vault_ask {op: "browse", path: "<doc>", resume: true}` plus `vault_read {refs: ["<doc>§Spec: <feature>"]}` for its requirements. A whole-vault `vault_ask` question can time out.
2. If there is none, write one at `<mount>/<folder>/spec-<repo>-<feature>.gram` (`<mount>/spec-<repo>-<feature>.gram` in Clab) under `## Spec: <feature>`: a `goal`, a few testable `requirement`s and `decision`s for constraints (x `proposed`; `accepted` only for what the user decided), each with an explicit id.
3. Build against it. When the build teaches you something, update the spec in the same pass and keep going.
4. Close it with an `evidence` record that `supports` the requirements (command and result, PR or CI URL as `ref`) and a `history` record, then set the goal `completed`.

Vault: Thegram product work goes to Thegram-dev `@mounts/v-reyq56lgwgdetm6z4h2x4` (folder `work`), FP-Validated / 4pillars to SRE `@mounts/v-vwr6u3j6g5anhr56xrdns` (folder `Project`), anything else or unclear to Clab `@mounts/v-yepgfergis4tf3sh4mu3w` (vault root). A vault the user names wins. Never wait on the choice.

Tool notes:
- A new section's records use `place: "none"` with `[[id]]` lines in the section text; later records use `place: {after: "<id>"}`.
- `ref` takes an openable URL, a Thegram ref or a `sha256:` digest; local paths and unpushed commits go in `d`.
- Resend a `queued` write identically (same `request_id`) up to 3 times; if it is still not synced, note it as unsaved in the chat and continue. If Thegram is down, keep the spec in the chat and continue.

Skip the spec for trivial fixes, research and questions.
