---
description: Select verification scope and self-review for implementation changes.
agents: [main]
---

# Implementation and verification

Work from current evidence and acceptance criteria. Implement the smallest coherent change, run relevant checks, and repair failures caused by that change. Ordinary recoverable failures are not handoff points. Do not alter unrelated failures or weaken valid tests to obtain green output.

Start with affected tests/build targets. Expand to shared-contract or project-wide checks when cross-cutting behavior, release readiness, regression evidence or an explicit CI requirement makes that coverage necessary. Neither a full suite for every edit nor a blanket full-suite ban is appropriate. Use existing selectors; do not redesign a test harness solely to satisfy a scope ritual.

For material security/trust, persistence/data-integrity, concurrency, public-contract or cross-component changes, re-read the full diff once against the acceptance criteria before the PR is opened and fix what it shows. Trivial corrections and mechanical changes do not need one. This is self-review: never present it as independent.

Repeat passing checks only after a relevant change, failure or new finding. Describe the coverage actually run and any blockers.
