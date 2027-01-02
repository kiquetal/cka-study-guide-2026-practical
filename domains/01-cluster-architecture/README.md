# Domain 01 — Cluster Architecture, Installation & Configuration (25%)

🎯 Source: [CNCF CKA Curriculum](https://github.com/cncf/curriculum). Objectives verified verbatim against the official **CKA Curriculum v1.37** (2026-10-27).

## Exam objectives (official competencies)

- [ ] Manage role based access control (RBAC)
- [ ] Prepare underlying infrastructure for installing a Kubernetes cluster
- [ ] Create and manage Kubernetes clusters using kubeadm
- [ ] Manage the lifecycle of Kubernetes clusters (upgrades, etc.)
- [ ] Implement and configure a highly-available control plane
- [ ] Use Helm and Kustomize to install cluster components
- [ ] Understand extension interfaces (CNI, CSI, CRI, etc.)
- [ ] Understand CRDs, install and configure operators

> **Note (2025 overhaul):** Helm/Kustomize, extension interfaces, and
> CRDs/Operators were added/emphasized in the 2025 curriculum. etcd
> backup/restore remains a high-value exam task under cluster lifecycle.

## Objective → docs

Where each official objective is covered. § = section number inside the note.

| Objective | Covered in |
|-----------|------------|
| Manage role based access control (RBAC) | [`notes-cluster-architecture.md`](notes-cluster-architecture.md) §2 · [`notes-rbac-auth-can-i.md`](notes-rbac-auth-can-i.md) · [`notes-users-and-certificates.md`](notes-users-and-certificates.md) · [`notes-serviceaccount-tokens.md`](notes-serviceaccount-tokens.md) · [`notes-api-groups-and-resources.md`](notes-api-groups-and-resources.md) (core group, `apiGroups`, REST paths) · 🧪 [`labs/01-user-csr-and-kubeconfig.md`](labs/01-user-csr-and-kubeconfig.md) |
| Prepare underlying infrastructure for installing a Kubernetes cluster | 🧪 [`labs/configuring-worker2.md`](labs/configuring-worker2.md) · [`notes-kubelet-systemd-journald.md`](notes-kubelet-systemd-journald.md) · [`../../environment/notes-libvirt-nat-and-node-ips.md`](../../environment/notes-libvirt-nat-and-node-ips.md) |
| Create and manage Kubernetes clusters using kubeadm | [`notes-cluster-architecture.md`](notes-cluster-architecture.md) §1, §5 · [`notes-cluster-architecture-diagram.md`](notes-cluster-architecture-diagram.md) · [`notes-interacting-with-control-plane.md`](notes-interacting-with-control-plane.md) · [`notes-kubeadm-certificates.md`](notes-kubeadm-certificates.md) · 🧪 [`labs/00-first-cluster-bringup.md`](labs/00-first-cluster-bringup.md) · 🧪 [`labs/configuring-worker2.md`](labs/configuring-worker2.md) |
| Manage the lifecycle of Kubernetes clusters (upgrades, etc.) | 🧪 [`labs/02-etcd-backup-restore.md`](labs/02-etcd-backup-restore.md) · [`notes-cluster-architecture.md`](notes-cluster-architecture.md) §3 (etcd backup/restore), §4 (upgrade), §7 (v1.37) · [`notes-kubeadm-certificates.md`](notes-kubeadm-certificates.md) (cert renewal) · [`notes-interacting-with-control-plane.md`](notes-interacting-with-control-plane.md) (etcdctl) · [`notes-node-maintenance.md`](notes-node-maintenance.md) (cordon, drain, uncordon, add or remove a node; lab not run yet) |
| Implement and configure a highly-available control plane | _no notes yet_ |
| Use Helm and Kustomize to install cluster components | [`notes-helm-kustomize.md`](notes-helm-kustomize.md) · 🧪 [`labs/03-helm-kustomize-practice.md`](labs/03-helm-kustomize-practice.md) · [`labs/kustomize/`](labs/kustomize/) (Helm install/upgrade/rollback run on the lab; `apply -k` not yet) |
| Understand extension interfaces (CNI, CSI, CRI, etc.) | partial: [`notes-cluster-architecture-diagram.md`](notes-cluster-architecture-diagram.md) (CNI, runtime) · 🧪 [`labs/configuring-worker2.md`](labs/configuring-worker2.md) (CNI via DaemonSet, containerd/CRI) |
| Understand CRDs, install and configure operators | _no notes yet_ |

## Study material here

- 📖 [`notes-cluster-architecture.md`](notes-cluster-architecture.md) — control-plane
  components, kubeadm lifecycle, RBAC, etcd backup/restore, upgrade workflow,
  kubeconfig/contexts.
- 📖 [`notes-cluster-architecture-diagram.md`](notes-cluster-architecture-diagram.md) —
  annotated cluster architecture **diagram** (control plane vs workers, request
  flow), mapped to the lab's cp/worker1/worker2.
- 📖 [`notes-interacting-with-control-plane.md`](notes-interacting-with-control-plane.md) —
  **real use case:** how to interact with each component (etcd via `etcdctl`,
  API-server health, scheduler/CM logs) with verified lab output.
- 📖 [`notes-kubelet-systemd-journald.md`](notes-kubelet-systemd-journald.md) — the
  **Linux layer:** kubelet/containerd as systemd services, `journalctl` for insight,
  the kubeadm drop-in; how to debug a `NotReady` node when `kubectl` cannot help.
- 📖 [`notes-kubeadm-certificates.md`](notes-kubeadm-certificates.md) — **kubeadm
  PKI:** the certs/CAs kubeadm generates under `/etc/kubernetes/pki/`, the
  ~1y-leaf vs ~10y-CA expiry trap, `certs check-expiration` / `certs renew`.
- 📖 [`notes-rbac-auth-can-i.md`](notes-rbac-auth-can-i.md) — **verify RBAC** with
  `kubectl auth can-i` / `--list` / `--as` impersonation (lab-verified).
- 📖 [`notes-users-and-certificates.md`](notes-users-and-certificates.md) — why Kubernetes has
  no user registry, what `certificate approve` does, how to see issued certs.
- 📖 [`notes-serviceaccount-tokens.md`](notes-serviceaccount-tokens.md) — SA tokens since
  v1.24 (no Secret, TokenRequest), `create token`, and how to list what an SA/user can do.
- 🧪 [`labs/00-first-cluster-bringup.md`](labs/00-first-cluster-bringup.md) — stand up
  the control plane by hand (kubeadm init → kubeconfig → CNI → Ready).
- 🧪 [`labs/configuring-worker2.md`](labs/configuring-worker2.md) — configure a bare
  Ubuntu worker node by hand (swap, kernel modules, sysctls, containerd, kube
  packages) and join it with `kubeadm join`. The exam/real-world node-prep skill.
- 🧪 [`labs/01-user-csr-and-kubeconfig.md`](labs/01-user-csr-and-kubeconfig.md) — create a
  user via the CSR API, build a kubeconfig for them, connect, then grant RBAC and verify.
- 🧪 [`labs/02-etcd-backup-restore.md`](labs/02-etcd-backup-restore.md) — etcd snapshot
  save, verify and restore, with the real path and the
  [diagram](diagrams/01-etcd-backup-restore.png).
- 🧪 Planned labs: RBAC, `kubeadm upgrade`, Helm/Kustomize,
  a CRD + operator install.

## Recommended labs

Run on the **kubeadm VM cluster** (real control plane, certs, static pods).

| # | Lab | Objective practiced | Environment |
|---|-----|---------------------|-------------|
| 1 | Bring up the control plane by hand (`kubeadm init` → kubeconfig → CNI → Ready) | Create clusters using kubeadm | kubeadm |
| 2 | Join `worker1` with `kubeadm join`; regenerate a token when it expires | Create/manage clusters | kubeadm |
| 3 | ✅ [`labs/02-etcd-backup-restore.md`](labs/02-etcd-backup-restore.md): `etcdctl snapshot save`, `etcdutl snapshot restore` to a new data dir, repoint `etcd.yaml` | Manage cluster lifecycle | kubeadm |
| 4 | Create a `Role`/`RoleBinding` for a user in one namespace; verify with `kubectl auth can-i --as=` | Manage RBAC | kind or kubeadm |
| 5 | `kubeadm upgrade` one minor version: control plane first, then drain/upgrade a worker | Manage cluster lifecycle (upgrades) | kubeadm |
| 6 | Install a component with Helm and render/patch with Kustomize | Use Helm and Kustomize | kind |
| 7 | Define a CRD + install a simple operator; create a custom resource | Understand CRDs / operators | kind |

Back to [repo index](../../README.md).
