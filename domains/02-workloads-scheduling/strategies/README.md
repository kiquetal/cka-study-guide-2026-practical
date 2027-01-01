# Deployment strategies — ASCII maps

🎯 **Exam scope:** Workloads & Scheduling (15%): "understand application deployments and
how to perform rolling updates and rollbacks". `Recreate` and `RollingUpdate` are built
in. Blue/green and canary are patterns you build from Deployments and Services (no
`strategy.type` for them).

Source: Crowell, _Acing the CKA_ ch.5 (running applications). Captured from the user's
summary of the chapter; the ASCII and commands here are our own.

| # | File | Mechanism | Downtime | Extra pods during rollout |
|---|------|-----------|----------|---------------------------|
| 1 | [`01-recreate.md`](01-recreate.md) | `strategy.type: Recreate` | yes | none |
| 2 | [`02-rolling-update-maxsurge.md`](02-rolling-update-maxsurge.md) | `strategy.type: RollingUpdate` + `maxSurge` / `maxUnavailable` | no (if tuned) | up to `maxSurge` |
| 3 | [`03-blue-green.md`](03-blue-green.md) | two Deployments, switch the Service selector | no | a full second copy |
| 4 | [`04-canary.md`](04-canary.md) | two Deployments behind one Service, ratio = replica counts | no | a few |

Apply-ready manifests for all four (with the `change-cause` annotation): [`yaml/`](yaml/).

## Pick one (decision table)

| Situation | Use |
|-----------|-----|
| Two versions must never run together (DB schema, single-writer) | `Recreate` |
| Normal stateless app, default | `RollingUpdate` |
| Need an instant, whole-version switch and instant rollback | blue/green |
| Want real traffic on the new version before committing | canary |

## Validation status (2027-01-01)

- Checked against the Kubernetes docs page
  [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
  (current docs, which already mention v1.38 alpha features): defaults `25%` / `25%`,
  `maxUnavailable` rounds down, both cannot be `0`, `Recreate` waits for old pods to be
  removed.
- **Not run on the lab.** The VMs were shut off when this was written. Treat the
  commands as "docs-verified"; run them on the v1.37 lab and update this line.
- Behavior of these fields is unchanged across recent minors. The version-specific
  change in the docs is the `.status.terminatingReplicas` field (gate
  `DeploymentReplicaSetTerminatingReplicas`), see `02-...` §"Terminating pods".

Back to [workloads notes](../notes-workloads.md) §2 · [INDEX](../../../INDEX.md).
