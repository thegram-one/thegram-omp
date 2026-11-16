---
alwaysApply: true
agents: [main]
---

Kubernetes and GitOps read-only inspection is allowed. Approval is scoped by target: `clab-cluster` is not approval-gated, and every other target — including the `~/4pillars` clusters `ovh-cluster`, `aks-cluster`, and the `*-operator-roy` contexts — requires explicit user approval at the point of action for any action that deploys, mutates cluster state, restarts or rolls back workloads, changes release state, or triggers a production rollout.

`kubectl config current-context` on this machine is `ovh-cluster`, an approval-gated target, so a command without an explicit `--context` is gated. Pass `--context clab-cluster` when clab is the intended target: `extensions/kubernetes-approval.ts` treats a mutation as ungated only when that flag is present, and blocks every cluster mutation when there is no UI.

One approval per task. The first cluster mutation of a task asks; every later Kubernetes change in that same task proceeds without asking, and the memory is cleared when the next task begins, so an approval never outlives the instruction it was given for. Present the whole plan — targets, contexts, namespaces, expected effect, rollback — before that single dialog, because it is the only one the operator will see for the task.

Only shell-capable tools are inspected — `bash`, `eval`, `hub`, `computer`, and an `xd://` device whose name is a cluster CLI. Writing a runbook, an alert rule or a document that quotes `kubectl delete` is text, not a mutation, and must not raise a prompt; if it ever does, that is an extension bug, not something to work around by rewording the file.

Prepare manifests, diffs, commands, and rollback steps first. Present the exact target, context, namespace, release/application, expected effect, and rollback path before approval. In headless or subagent execution, fail closed. Never bypass the approval extension through eval, encoded shell, wrapper scripts, alternate CLIs, or remote automation.
