# Domains: one folder per CKA exam domain

🎯 Everything exam-scoped lives here, one folder per official domain. Ordered by **exam weight**
(heaviest first). Source: the CNCF CKA curriculum (v1.37); weights re-checked on the Linux
Foundation CKA page on 2027-01-01.

| # | Domain | Weight | Folder | Start with |
|---|--------|:------:|--------|------------|
| 05 | Troubleshooting | **30%** | [`05-troubleshooting/`](05-troubleshooting/) | [`notes-troubleshooting.md`](05-troubleshooting/notes-troubleshooting.md), then [`tasks/`](05-troubleshooting/tasks/) |
| 01 | Cluster Architecture, Installation & Configuration | **25%** | [`01-cluster-architecture/`](01-cluster-architecture/) | [`notes-cluster-architecture.md`](01-cluster-architecture/notes-cluster-architecture.md) |
| 03 | Services & Networking | **20%** | [`03-services-networking/`](03-services-networking/) | its README table "When to read what" |
| 02 | Workloads & Scheduling | **15%** | [`02-workloads-scheduling/`](02-workloads-scheduling/) | [`notes-workloads.md`](02-workloads-scheduling/notes-workloads.md) |
| 04 | Storage | **10%** | [`04-storage/`](04-storage/) | [`notes-storage.md`](04-storage/notes-storage.md) |

Each domain folder has its own `README.md` with the objective → file map.

## Status per domain (what has been run on the lab, and what has not)

"Verified" means run on the kubeadm lab (Kubernetes v1.37.1) with real output in the note.
"Written" means checked against the docs but **not run yet**.

| Domain | Verified on the lab | Written, not run yet | No notes yet |
|--------|--------------------|----------------------|--------------|
| 05 Troubleshooting | 9 break/fix drills (`tasks/01` to `09`) | metrics-server (§6b) | the rest of [`BACKLOG.md`](05-troubleshooting/tasks/BACKLOG.md) |
| 01 Cluster Architecture | etcd backup/restore, user via CSR, ServiceAccount tokens, RBAC `can-i`, API groups and subresources, Helm install/upgrade/rollback | node maintenance (drain, cordon, add/remove nodes), Kustomize `apply -k`, `kubeadm upgrade` | HA control plane, CRDs and operators |
| 03 Services & Networking | the CoreDNS wrong-zone drill (task 09) | IP ranges, Service to pod, CNI, DNS bottleneck, pod records, netshoot | Gateway API and NetworkPolicy labs |
| 02 Workloads & Scheduling | taints, node affinity, inter-pod affinity, sidecar containers | deployment strategies (`strategies/`) | HPA, ConfigMaps/Secrets labs, probes |
| 04 Storage | manifests accepted by the real API server (server dry-run) | static/dynamic, access modes, volume types | any run: the lab has **no StorageClass** |

## How to read a domain folder

```
 domains/NN-name/
 ├ README.md               objective → file map, recommended labs
 ├ notes-*.md              the notes (concept + commands). Read these first
 ├ labs/                   step-by-step exercises, run on a cluster
 ├ tasks/  (troubleshooting) timed break/fix drills: read the task, solve it, then open the answer
 ├ strategies/ (workloads)   ASCII maps + YAML for one topic
 └ diagrams/               .drawio source + exported .png, embedded in the notes
```

Reading order for a first pass, by exam value: **05, 01, 03, 02, 04**. Inside a domain, read the
main `notes-*.md` first and the deep-dive notes when a topic needs them. The deep dives are marked
🚀 when they go beyond what the exam asks.

## Conventions

- **New notes follow** [`NOTE-TEMPLATE.md`](NOTE-TEMPLATE.md) so they all look the same.
- **Every command is labeled:** verified on the lab, or "not run yet". Do not trust an unlabeled
  command on exam day: run it first.
- **Diagrams:** edit the `.drawio` in the domain's `diagrams/` folder, export with
  `scripts/export-drawio.sh`, and embed the PNG in the note.
- **Finding a doc fast:** [`../INDEX.md`](../INDEX.md) (flat list and topic → doc map) and the
  study map in the [root README](../README.md#study-map-domain--objective--file-).

Back to [repo README](../README.md).
