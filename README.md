# CKA 2027 Study Guide & Practical Lab

My personal, hands-on journey to the **Certified Kubernetes Administrator (CKA)** exam,
target **2027**. Organized by the official exam domains, backed by isolated lab
environments that mirror the real exam, plus a "beyond exam" track for real-world
engineering depth.

> **Legend:** 🎯 = exam scope &nbsp;|&nbsp; 🚀 = beyond exam / real-world

> 🔎 **Studying an exam objective?** Use the [study map](#study-map-domain--objective--file-) below. **Looking for a specific doc?** See [`INDEX.md`](INDEX.md) — a flat, fast-lookup
> list of everything in the repo, plus a "topic → doc" map.

---

## Exam overview

| Attribute | Detail |
|-----------|--------|
| Format | Performance-based, hands-on in a live terminal (no multiple choice) |
| Duration | 2 hours |
| Passing score | 66% |
| Validity | 2 years |
| Delivery | Remote, proctored (PSI) |
| Curriculum | CNCF 2025 overhaul (adds Gateway API, CRDs/Operators emphasis) |
| Kubernetes version | **v1.37** — current curriculum is `CKA_Curriculum_v1.37.pdf` ([CNCF repo](https://github.com/cncf/curriculum)). Tracks ~latest stable; **re-verify before booking** (new minor ~every 4 months). |
| Verified 2027-01-01 | LF CKA page: exam based on **v1.37**; includes **2 exam simulator attempts**, 2 exam attempts, 12 months to schedule; $445 exam only. The LF page says the exam moves to the newest minor within ~4-8 weeks of its release, so **re-check the version right before booking**. |

> ✅ **Lab matches exam version:** both lab environments are pinned to **v1.37**
> (`environment/vagrant-kubeadm/provision/common.sh` → `K8S_MINOR`, and
> `environment/kind/kind-cluster.yaml` → `kindest/node:v1.37.0`). This matches the
> current CKA curriculum. Re-verify and bump again before booking in 2027.
> **Note:** the v1.37 kind image needs **kind ≥ v0.33.0** (older kind can't run it).

> 🎯 **Exam target: first months of 2027 — top priority.** Study order follows exam
> weight (Troubleshooting 30% first). Known recent change to study: **HPA
> scale-to-zero** (Beta, on by default in v1.37) — see
> [`domains/02-workloads-scheduling/notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md).

## Version awareness (modern k8s) 🆕

The exam tracks a recent Kubernetes release, so newer features **are** fair game.
Running tracker of recent-version changes worth studying:

| Feature | Version / status | Why it matters | Notes |
|---------|------------------|----------------|-------|
| HPA **scale-to-zero** | gate on-by-default v1.36 (Apr 2026); **Beta + default v1.37** (Sep 2026) | Workloads & Scheduling: "configure workload autoscaling". Native scale to `minReplicas: 0` with an object/external metric | [notes-workloads.md](domains/02-workloads-scheduling/notes-workloads.md) |
| **Gateway API** | GA / curriculum emphasis (2025 overhaul) | Services & Networking: explicit competency alongside Ingress | [notes-services-networking.md](domains/03-services-networking/notes-services-networking.md) |
| **CRDs / Operators**, Helm, Kustomize | 2025 overhaul additions | Cluster Architecture: new competencies | [notes-cluster-architecture.md](domains/01-cluster-architecture/notes-cluster-architecture.md) |

> Add a row here whenever a recent release adds something exam-relevant.

### When to use a more modern k8s version in the lab

The lab now pins **v1.37** — the same version as the current exam. Guidance:

- **Fundamentals (90% of study):** v1.37 matches the exam, so you're set. The core
  commands/behavior (Pods, Deployments, Services, RBAC, etcd, scheduling, storage)
  are stable across recent versions anyway.
- **Version-specific features** (e.g. HPA scale-to-zero, Beta in v1.37): now
  available in the lab since you're on v1.37 — practice them directly.
- **~4–6 weeks before booking (early 2027):** re-check the
  [CNCF repo](https://github.com/cncf/curriculum) — if the curriculum has moved past
  v1.37, bump both environments again and do final mock runs on that version.
  **then-current curriculum version** (re-check the [CNCF repo](https://github.com/cncf/curriculum))
  and do your final mock runs there, so flags/output/deprecations match the real exam.

How to bump (documented in each env's README):
- kubeadm VMs → `K8S_MINOR` in `environment/vagrant-kubeadm/provision/common.sh`, then `vagrant destroy -f && vagrant up`.
- kind → `image: kindest/node:vX.Y.Z` in `environment/kind/kind-cluster.yaml`.

## Domains & weightings 🎯

Study order below follows **exam weight** (heaviest first), which is also the order
these sections get built out.

| # | Domain | Weight | Folder |
|---|--------|:------:|--------|
| 05 | Troubleshooting | **30%** | [`domains/05-troubleshooting/`](domains/05-troubleshooting/) |
| 01 | Cluster Architecture, Installation & Configuration | **25%** | [`domains/01-cluster-architecture/`](domains/01-cluster-architecture/) |
| 03 | Services & Networking (incl. Gateway API) | **20%** | [`domains/03-services-networking/`](domains/03-services-networking/) |
| 02 | Workloads & Scheduling | **15%** | [`domains/02-workloads-scheduling/`](domains/02-workloads-scheduling/) |
| 04 | Storage | **10%** | [`domains/04-storage/`](domains/04-storage/) |

## Study map: domain → objective → file 🎯

Find the exam objective, click the file. Ordered by exam weight. Each domain's README has the same table.

> Legend: 📖 note · 🧪 lab · § = section inside the note · _no notes yet_ = gap to fill.

### Domain 05 — Troubleshooting (30%) · [folder](domains/05-troubleshooting/)

| Objective | Go to |
|-----------|-------|
| Troubleshoot clusters and nodes | [`notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) §1 · [`01-cluster-architecture/notes-kubelet-systemd-journald.md`](domains/01-cluster-architecture/notes-kubelet-systemd-journald.md) · real case: [`environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md`](environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md) §9 (swap) · 🧪 [`tasks/01-kubelet-wrong-api-port.md`](domains/05-troubleshooting/tasks/01-kubelet-wrong-api-port.md) |
| Troubleshoot cluster components | [`notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) §2, §5 · [`01-cluster-architecture/notes-interacting-with-control-plane.md`](domains/01-cluster-architecture/notes-interacting-with-control-plane.md) · [`01-cluster-architecture/notes-kubeadm-certificates.md`](domains/01-cluster-architecture/notes-kubeadm-certificates.md) · 🧪 [`tasks/02-apiserver-bad-flag.md`](domains/05-troubleshooting/tasks/02-apiserver-bad-flag.md) |
| Monitor cluster and application resource usage | [`notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) §6, §6b (metrics-server, not run yet) |
| Manage and evaluate container output streams | [`notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) §3, §5 · 🧪 [`tasks/04-crashloop-missing-env.md`](domains/05-troubleshooting/tasks/04-crashloop-missing-env.md) |
| Troubleshoot services and networking | [`notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) §4 · [`03-services-networking/notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) · [`02-workloads-scheduling/notes-taints-tolerations.md`](domains/02-workloads-scheduling/notes-taints-tolerations.md) §6 (Pending pods) · 🧪 [`tasks/03-service-selector-mismatch.md`](domains/05-troubleshooting/tasks/03-service-selector-mismatch.md) |

### Domain 01 — Cluster Architecture, Installation & Configuration (25%) · [folder](domains/01-cluster-architecture/)

| Objective | Go to |
|-----------|-------|
| Manage role based access control (RBAC) | [`notes-cluster-architecture.md`](domains/01-cluster-architecture/notes-cluster-architecture.md) §2 · [`notes-rbac-auth-can-i.md`](domains/01-cluster-architecture/notes-rbac-auth-can-i.md) · [`notes-users-and-certificates.md`](domains/01-cluster-architecture/notes-users-and-certificates.md) · [`notes-serviceaccount-tokens.md`](domains/01-cluster-architecture/notes-serviceaccount-tokens.md) · [`notes-api-groups-and-resources.md`](domains/01-cluster-architecture/notes-api-groups-and-resources.md) · 🧪 [`labs/01-user-csr-and-kubeconfig.md`](domains/01-cluster-architecture/labs/01-user-csr-and-kubeconfig.md) |
| Prepare underlying infrastructure for installing a Kubernetes cluster | 🧪 [`labs/configuring-worker2.md`](domains/01-cluster-architecture/labs/configuring-worker2.md) · [`notes-kubelet-systemd-journald.md`](domains/01-cluster-architecture/notes-kubelet-systemd-journald.md) · [`environment/notes-libvirt-nat-and-node-ips.md`](environment/notes-libvirt-nat-and-node-ips.md) |
| Create and manage Kubernetes clusters using kubeadm | [`notes-cluster-architecture.md`](domains/01-cluster-architecture/notes-cluster-architecture.md) §1, §5 · [`notes-cluster-architecture-diagram.md`](domains/01-cluster-architecture/notes-cluster-architecture-diagram.md) · [`notes-interacting-with-control-plane.md`](domains/01-cluster-architecture/notes-interacting-with-control-plane.md) · [`notes-kubeadm-certificates.md`](domains/01-cluster-architecture/notes-kubeadm-certificates.md) · 🧪 [`labs/00-first-cluster-bringup.md`](domains/01-cluster-architecture/labs/00-first-cluster-bringup.md) · 🧪 [`labs/configuring-worker2.md`](domains/01-cluster-architecture/labs/configuring-worker2.md) |
| Manage the lifecycle of Kubernetes clusters (upgrades, etc.) | 🧪 [`labs/02-etcd-backup-restore.md`](domains/01-cluster-architecture/labs/02-etcd-backup-restore.md) · [`notes-cluster-architecture.md`](domains/01-cluster-architecture/notes-cluster-architecture.md) §3 (etcd backup/restore), §4 (upgrade), §7 (v1.37) · [`notes-kubeadm-certificates.md`](domains/01-cluster-architecture/notes-kubeadm-certificates.md) (cert renewal) · [`notes-interacting-with-control-plane.md`](domains/01-cluster-architecture/notes-interacting-with-control-plane.md) (etcdctl) · [`notes-node-maintenance.md`](domains/01-cluster-architecture/notes-node-maintenance.md) (drain, cordon, add/remove nodes; lab not run yet) |
| Implement and configure a highly-available control plane | _no notes yet_ |
| Use Helm and Kustomize to install cluster components | [`notes-helm-kustomize.md`](domains/01-cluster-architecture/notes-helm-kustomize.md) · 🧪 [`labs/kustomize/`](domains/01-cluster-architecture/labs/kustomize/) (Kustomize built offline; Helm install not run yet) |
| Understand extension interfaces (CNI, CSI, CRI, etc.) | partial: [`notes-cluster-architecture-diagram.md`](domains/01-cluster-architecture/notes-cluster-architecture-diagram.md) (CNI, runtime) · 🧪 [`labs/configuring-worker2.md`](domains/01-cluster-architecture/labs/configuring-worker2.md) (CNI via DaemonSet, containerd/CRI) |
| Understand CRDs, install and configure operators | _no notes yet_ |

### Domain 03 — Services & Networking (20%) · [folder](domains/03-services-networking/)

| Objective | Go to |
|-----------|-------|
| Understand connectivity between Pods | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §0 · [`notes-ip-ranges-explained.md`](domains/03-services-networking/notes-ip-ranges-explained.md) · [`notes-service-ip-kube-proxy-overlay.md`](domains/03-services-networking/notes-service-ip-kube-proxy-overlay.md) · [`notes-cni-and-pod-networking.md`](domains/03-services-networking/notes-cni-and-pod-networking.md) · [`environment/notes-libvirt-nat-and-node-ips.md`](environment/notes-libvirt-nat-and-node-ips.md) (pod/service CIDRs) |
| Define and enforce Network Policies | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §3 |
| Use ClusterIP, NodePort, LoadBalancer service types and endpoints | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §0, §1 |
| Use the Gateway API to manage Ingress traffic | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §2 |
| Know how to use Ingress controllers and Ingress resources | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §2 |
| Understand and use CoreDNS | [`notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) §4 · [`notes-coredns-pod-records.md`](domains/03-services-networking/notes-coredns-pod-records.md) · [`notes-dns-bottleneck-real-world.md`](domains/03-services-networking/notes-dns-bottleneck-real-world.md) · [`notes-netshoot.md`](domains/03-services-networking/notes-netshoot.md) |

### Domain 02 — Workloads & Scheduling (15%) · [folder](domains/02-workloads-scheduling/)

| Objective | Go to |
|-----------|-------|
| Understand application deployments and how to perform rolling updates and rollbacks | [`notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) §0, §1, §2 · [`strategies/`](domains/02-workloads-scheduling/strategies/README.md) (maxSurge, blue/green, canary; not run yet) |
| Use ConfigMaps and Secrets to configure applications | [`notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) §3 |
| Configure workload autoscaling | [`notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) §1 (HPA, scale-to-zero), §7 |
| Understand the primitives used to create robust, self-healing application deployments | [`notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) §0 (controllers), §5 (probes) |
| Configure Pod admission and scheduling (limits, node affinity, etc.) | [`notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) §4 (requests/limits) · [`notes-taints-tolerations.md`](domains/02-workloads-scheduling/notes-taints-tolerations.md) (taints, nodeSelector, node affinity; §4 inter-pod affinity; §5b dedicated node) |

### Domain 04 — Storage (10%) · [folder](domains/04-storage/)

| Objective | Go to |
|-----------|-------|
| Implement storage classes and dynamic volume provisioning | [`notes-storage.md`](domains/04-storage/notes-storage.md) §1, §5 · [`notes-storage-static-dynamic-modes.md`](domains/04-storage/notes-storage-static-dynamic-modes.md) §1, §2 |
| Configure volume types, access modes, and reclaim policies | [`notes-storage.md`](domains/04-storage/notes-storage.md) §2, §3 · [`notes-storage-static-dynamic-modes.md`](domains/04-storage/notes-storage-static-dynamic-modes.md) §4, §5, §6 |
| Manage persistent volumes and persistent volume claims | [`notes-storage.md`](domains/04-storage/notes-storage.md) §0, §1, §4, §6 |

## Primary learning resources (O'Reilly)

- **PRIMARY — _CKA Study Guide, 2nd Edition_ (Benjamin Muschko)** — rebuilt for the
  2025 curriculum overhaul (CRDs/Operators, Gateway API). Main reference for this repo.
- **PRIMARY — _Acing the Certified Kubernetes Administrator Exam, 2nd Edition_
  (Chad Crowell, Manning, Oct 2025)** — revised for the post-2025 CKA; strong
  second author's framing on the same curriculum. Pairs well with Muschko.
- **SECONDARY — _Certified Kubernetes Administrator (CKA), 4th Edition_ [Video]** —
  newest video edition; watch for hands-on demonstrations.

Take notes freely in [`course-notes/`](course-notes/) as you watch/read.

---

## Repository map

| Section | What's there | Status |
|---------|--------------|--------|
| [`course-notes/`](course-notes/) | Free-form notes + a questions queue for Kiro | ✅ Ready |
| [`environment/`](environment/) | Isolated lab setup: kubeadm VMs + kind | ✅ Ready |
| [`roadmap/`](roadmap/2027-study-plan.md) | Phased timeline to the 2027 exam, with status | ✅ Ready |
| [`domains/`](domains/README.md) | 🎯 Per-domain notes + hands-on labs (status per domain in its README) | ✅ Ready |
| [`exam-prep/`](exam-prep/) | 🎯 Cheatsheet (`memory-muscle.md`) and dry-run note are ready; logistics and mock-exam tracker planned | 🟡 Partial |
| [`beyond-exam/istio-ambient/`](beyond-exam/istio-ambient/) | 🚀 Istio Ambient mesh (real-world) | 🕓 Later |
| [`PLAN.md`](PLAN.md) | Full multi-increment plan | ✅ Ready |

---

## How to use this repo

1. **Set up the lab first.** Start with the environment preflight:
   [`environment/preflight-check.md`](environment/preflight-check.md) to confirm your
   Pop!_OS machine can run VMs, then stand up a cluster.
   - Exam-realistic multi-node cluster (systemd kubelet, real kubeadm):
     [`environment/vagrant-kubeadm/`](environment/vagrant-kubeadm/)
   - Fast, disposable cluster for quick experiments:
     [`environment/kind/`](environment/kind/)
2. **Watch/read + take notes.** Drop running notes in
   [`course-notes/notes.md`](course-notes/notes.md). Anything you want me (Kiro) to
   research later goes in
   [`course-notes/questions-for-kiro.md`](course-notes/questions-for-kiro.md).
3. **Practice by domain**, heaviest weight first (Troubleshooting → ... → Storage).
4. **Go beyond the exam** once comfortable, with
   [`beyond-exam/istio-ambient/`](beyond-exam/istio-ambient/).

See [`PLAN.md`](PLAN.md) for the complete plan and what each future increment adds.
