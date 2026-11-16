---
description: Keep a short living spec in Thegram for any change worth one.
agents: [main]
---

# Thegram spec loop

The spec is what an agent would otherwise guess: what is being built, the constraints, and how done is known. Decide it yourself from research, keep it short, and build from it autonomously. It guides the work and never blocks it.

1. Before building, find the spec with `vault_ask` scoped to the vault below, or write one under `## Spec: <feature>`: a `goal`, a few testable `requirement`s and `decision`s for constraints, each with an explicit id.
2. Build against it. When the build teaches you something, update the spec in the same pass and keep going.
3. Close it with an `evidence` record that `supports` the requirements (command and result, PR or CI URL as `ref`) and a `history` record, then set the goal `completed`.

Vault: Thegram product work goes to Thegram-dev `@mounts/v-reyq56lgwgdetm6z4h2x4` (folder `work`), FP-Validated / 4pillars to SRE `@mounts/v-vwr6u3j6g5anhr56xrdns` (folder `Project`), anything else or unclear to Clab `@mounts/v-yepgfergis4tf3sh4mu3w`. A vault the user names wins. Never wait on the choice.

Tool notes:
- `resume` omits requirements; read them with `vault_read {refs: ["<doc>§Spec: <feature>"]}`.
- A new section's records use `place: "none"` with `[[id]]` lines in the section text; later records use `place: {after: "<id>"}`.
- `ref` takes an openable URL, a Thegram ref or a `sha256:` digest; put local paths in `d`.
- Resend a `queued` write until `synced`. If Thegram is down, keep the spec in the chat and continue.

Skip the spec for trivial fixes, research and questions.
