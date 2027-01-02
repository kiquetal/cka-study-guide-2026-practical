# Domain 02 — Workloads & Scheduling (15%)

🎯 Source: [CNCF CKA Curriculum](https://github.com/cncf/curriculum). Objectives verified verbatim against the official **CKA Curriculum v1.37** (2026-10-27).

## Exam objectives (official competencies)

- [ ] Understand application deployments and how to perform rolling updates and rollbacks
- [ ] Use ConfigMaps and Secrets to configure applications
- [ ] Configure workload autoscaling
- [ ] Understand the primitives used to create robust, self-healing application deployments
- [ ] Configure Pod admission and scheduling (limits, node affinity, etc.)

## Objective → docs

Where each official objective is covered. § = section number inside the note.

| Objective | Covered in |
|-----------|------------|
| Understand application deployments and how to perform rolling updates and rollbacks | [`notes-workloads.md`](notes-workloads.md) §0, §1, §2 · [`strategies/`](strategies/README.md) (Recreate, RollingUpdate/maxSurge, blue/green, canary, `change-cause`; YAML in `strategies/yaml/`; not run on the lab yet) |
| Use ConfigMaps and Secrets to configure applications | [`notes-workloads.md`](notes-workloads.md) §3 |
| Configure workload autoscaling | [`notes-workloads.md`](notes-workloads.md) §1 (HPA, scale-to-zero), §7 |
| Understand the primitives used to create robust, self-healing application deployments | [`notes-workloads.md`](notes-workloads.md) §0 (controllers), §5 (probes), §5b (sidecar containers vs init containers, [diagram](diagrams/01-sidecar-vs-init.png); verified on v1.37) |
| Configure Pod admission and scheduling (limits, node affinity, etc.) | [`notes-workloads.md`](notes-workloads.md) §4 (requests/limits) · [`notes-taints-tolerations.md`](notes-taints-tolerations.md) (taints, nodeSelector, node affinity; §4 inter-pod affinity; §5b dedicated node) |

## Study material here

- 📖 [`notes-workloads.md`](notes-workloads.md) — controller hierarchy
  (Deployment→ReplicaSet→Pod), rolling updates/rollback, ConfigMaps & Secrets,
  resource requests/limits, probes, HPA autoscaling.
- 📖 [`notes-taints-tolerations.md`](notes-taints-tolerations.md) — the scheduling
  half, from first principles: the scheduler FILTER/SCORE/BIND loop, taints &
  tolerations, nodeSelector, node affinity, pod (anti)affinity, with ASCII
  diagrams and a self-test.
- 🧪 Planned labs (fast iteration on [`../../environment/kind/`](../../environment/kind/)):
  Deployment create/scale/rollout/rollback, ConfigMap/Secret consumption,
  taints/tolerations + affinity placement, resource limits & OOMKill.

## Recommended labs

Fast on **kind**; scheduling/taint labs also work on the kubeadm `cp` node.

| # | Lab | Objective practiced | Environment |
|---|-----|---------------------|-------------|
| 1 | Create a Deployment, scale it, `set image`, watch `rollout status`, then `rollout undo` | Deployments, rolling updates/rollbacks | kind |
| 2 | Create a ConfigMap + Secret; consume via env vars and a mounted volume | ConfigMaps and Secrets | kind |
| 3 | `kubectl autoscale` a Deployment (HPA) + load it to trigger scaling (needs metrics-server) | Workload autoscaling | kind |
| 4 | Add liveness/readiness probes; make readiness fail and watch the pod leave Service endpoints | Self-healing primitives | kind |
| 5 | Set requests/limits; exceed memory to trigger `OOMKilled`; read it in `describe` | Pod admission (limits) | kind |
| 6 | Taint `cp`, show nginx stays Pending, add a toleration; then nodeSelector/affinity placement | Pod scheduling (taints, affinity) | kubeadm |

> Lab 6 maps directly to the self-test in
> [`notes-taints-tolerations.md`](notes-taints-tolerations.md) (Q6–Q8).

Back to [repo index](../../README.md).
