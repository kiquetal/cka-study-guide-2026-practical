# INDEX — fast lookup of everything in this repo

One flat list of every doc, grouped by purpose, with its path. For quick
navigation and fast inference. Legend: 🎯 exam scope · 🧪 hands-on lab ·
📖 notes · 🔧 lab-ops · 🚀 beyond-exam.

> Keep this file updated when adding a doc: one row, right group.

---

## Start here

| Doc | Path |
|-----|------|
| Repo overview, exam info, how-to-use | [`README.md`](README.md) |
| Full multi-increment plan | [`PLAN.md`](PLAN.md) |
| 2027 study timeline | [`roadmap/2027-study-plan.md`](roadmap/2027-study-plan.md) |
| **Notes workflow** (capture → formalize) | [`course-notes/README.md`](course-notes/README.md) |
| **★ Notes process spec** (rules + ASCII + theory→real) | [`NOTES-WORKFLOW.md`](NOTES-WORKFLOW.md) |
| **Domains overview** (map, status per domain, reading order) | [`domains/README.md`](domains/README.md) |
| Note template (consistent shape) | [`domains/NOTE-TEMPLATE.md`](domains/NOTE-TEMPLATE.md) |

## Lab environment (set up & operate the cluster)

| | Doc | Path |
|---|-----|------|
| 🔧 | Preflight: VT-x/KVM, install libvirt+vagrant | [`environment/preflight-check.md`](environment/preflight-check.md) |
| 🔧 | Environments overview (kubeadm vs kind) | [`environment/README.md`](environment/README.md) |
| 🔧 | **Use `kubectl` safely** (don't clobber real EKS config) | [`environment/using-the-cluster-with-kubectl.md`](environment/using-the-cluster-with-kubectl.md) |
| 🔧 | **libvirt NAT + node-IP nuance** (API IP vs InternalIP vs CIDRs) | [`environment/notes-libvirt-nat-and-node-ips.md`](environment/notes-libvirt-nat-and-node-ips.md) |
| 🔧 | kubeadm VM cluster (3-node, exam-realistic) | [`environment/vagrant-kubeadm/README.md`](environment/vagrant-kubeadm/README.md) |
| 🔧 | kubeadm setup troubleshooting | [`environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md`](environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md) |
| 🔧 | kind fast disposable cluster | [`environment/kind/README.md`](environment/kind/README.md) |

## Domain 05 — Troubleshooting (30%) 🎯

| | Doc | Path |
|---|-----|------|
| | Domain overview + objectives | [`domains/05-troubleshooting/README.md`](domains/05-troubleshooting/README.md) |
| 📖 | Notes | [`domains/05-troubleshooting/notes-troubleshooting.md`](domains/05-troubleshooting/notes-troubleshooting.md) |

## Domain 01 — Cluster Architecture (25%) 🎯

| | Doc | Path |
|---|-----|------|
| | Domain overview + objectives | [`domains/01-cluster-architecture/README.md`](domains/01-cluster-architecture/README.md) |
| 📖 | Notes (components, kubeadm, RBAC, etcd, upgrades) | [`domains/01-cluster-architecture/notes-cluster-architecture.md`](domains/01-cluster-architecture/notes-cluster-architecture.md) |
| 📖 | Architecture **diagram** + annotations | [`domains/01-cluster-architecture/notes-cluster-architecture-diagram.md`](domains/01-cluster-architecture/notes-cluster-architecture-diagram.md) |
| 📖 | Interacting with components (etcd/apiserver/sched/CM) | [`domains/01-cluster-architecture/notes-interacting-with-control-plane.md`](domains/01-cluster-architecture/notes-interacting-with-control-plane.md) |
| 🧪 | Lab: first cluster bring-up by hand | [`domains/01-cluster-architecture/labs/00-first-cluster-bringup.md`](domains/01-cluster-architecture/labs/00-first-cluster-bringup.md) |
| 🧪 | Lab: configure a bare worker node + join | [`domains/01-cluster-architecture/labs/configuring-worker2.md`](domains/01-cluster-architecture/labs/configuring-worker2.md) |
| 🧪 | Lab: user via CSR + kubeconfig + RBAC | [`domains/01-cluster-architecture/labs/01-user-csr-and-kubeconfig.md`](domains/01-cluster-architecture/labs/01-user-csr-and-kubeconfig.md) |
| 🧪 | Lab: Helm + Kustomize practice steps, timed drills (offline parts verified) | [`domains/01-cluster-architecture/labs/03-helm-kustomize-practice.md`](domains/01-cluster-architecture/labs/03-helm-kustomize-practice.md) |
| 🧪 | Lab: etcd snapshot save + restore (+ diagram) | [`domains/01-cluster-architecture/labs/02-etcd-backup-restore.md`](domains/01-cluster-architecture/labs/02-etcd-backup-restore.md) |
| 📖 | API groups and `kubectl api-resources`: core group, apiVersion vs REST path vs Role apiGroups (real output) | [`domains/01-cluster-architecture/notes-api-groups-and-resources.md`](domains/01-cluster-architecture/notes-api-groups-and-resources.md) |
| 📖 | Helm and Kustomize: charts, releases, values vs base, overlays, patches, exam card | [`domains/01-cluster-architecture/notes-helm-kustomize.md`](domains/01-cluster-architecture/notes-helm-kustomize.md) |
| 📖 | Node maintenance: cordon vs drain vs uncordon vs taints, PDB (lab not run yet) | [`domains/01-cluster-architecture/notes-node-maintenance.md`](domains/01-cluster-architecture/notes-node-maintenance.md) |

## Domain 03 — Services & Networking (20%) 🎯

| | Doc | Path |
|---|-----|------|
| | Domain overview + objectives | [`domains/03-services-networking/README.md`](domains/03-services-networking/README.md) |
| 📖 | Notes (Service types, Ingress/Gateway API, NetPol, CoreDNS) | [`domains/03-services-networking/notes-services-networking.md`](domains/03-services-networking/notes-services-networking.md) |
| 📖 | CNI and pod networking: bridge vs Flannel vs Calico, overlay vs routed, kind comparison (not run yet) | [`domains/03-services-networking/notes-cni-and-pod-networking.md`](domains/03-services-networking/notes-cni-and-pod-networking.md) |
| 📖 | netshoot: toolbox pod for network debugging, three ways to use it, the DNS-to-pod test ladder (not run yet) | [`domains/03-services-networking/notes-netshoot.md`](domains/03-services-networking/notes-netshoot.md) |
| 📖 | CoreDNS pod records: `pods disabled` / `insecure` / `verified`, dashed pod names, when to use each (not run yet) | [`domains/03-services-networking/notes-coredns-pod-records.md`](domains/03-services-networking/notes-coredns-pod-records.md) |
| 📖 | DNS in the real world: is CoreDNS the bottleneck? 7 scenarios, A-vs-B test, ndots, metrics (not run yet) | [`domains/03-services-networking/notes-dns-bottleneck-real-world.md`](domains/03-services-networking/notes-dns-bottleneck-real-world.md) |
| 📖 | IP ranges made simple: node vs pod vs Service range, per-node slices, ServiceCIDR object, lookup card | [`domains/03-services-networking/notes-ip-ranges-explained.md`](domains/03-services-networking/notes-ip-ranges-explained.md) |
| 📖 | Service IP vs pod IP, kube-proxy rules, NodePort, overlay MTU, Service troubleshooting (not run yet) | [`domains/03-services-networking/notes-service-ip-kube-proxy-overlay.md`](domains/03-services-networking/notes-service-ip-kube-proxy-overlay.md) |

## Domain 02 — Workloads & Scheduling (15%) 🎯

| | Doc | Path |
|---|-----|------|
| | Domain overview + objectives | [`domains/02-workloads-scheduling/README.md`](domains/02-workloads-scheduling/README.md) |
| 📖 | Notes (workloads, autoscaling incl. HPA scale-to-zero) | [`domains/02-workloads-scheduling/notes-workloads.md`](domains/02-workloads-scheduling/notes-workloads.md) |
| 📖 | Notes: taints & tolerations | [`domains/02-workloads-scheduling/notes-taints-tolerations.md`](domains/02-workloads-scheduling/notes-taints-tolerations.md) |
| 📖 | Deployment strategies: Recreate, RollingUpdate/maxSurge, blue/green, canary (ASCII) | [`domains/02-workloads-scheduling/strategies/README.md`](domains/02-workloads-scheduling/strategies/README.md) |

## Domain 04 — Storage (10%) 🎯

| | Doc | Path |
|---|-----|------|
| | Domain overview + objectives | [`domains/04-storage/README.md`](domains/04-storage/README.md) |
| 📖 | Notes | [`domains/04-storage/notes-storage.md`](domains/04-storage/notes-storage.md) |
| 📖 | Static vs dynamic provisioning, StorageClass, access modes (when to use which), emptyDir vs hostPath vs PVC, Filesystem vs Block (YAML validated, not run) | [`domains/04-storage/notes-storage-static-dynamic-modes.md`](domains/04-storage/notes-storage-static-dynamic-modes.md) |

## Exam prep (cross-domain)

| | Doc | Path |
|---|-----|------|
| | Exam prep overview (logistics, cheatsheet, mocks) | [`exam-prep/README.md`](exam-prep/README.md) |
| 🧠 | **Muscle-memory cheatsheet** (compact one-liners for d-day) | [`exam-prep/memory-muscle.md`](exam-prep/memory-muscle.md) |
| 🧠 | `--dry-run=client` vs `--dry-run=server`, real output, when to use which | [`exam-prep/notes-dry-run-client-vs-server.md`](exam-prep/notes-dry-run-client-vs-server.md) |

## Course notes & queue

| | Doc | Path |
|---|-----|------|
| 📖 | Free-form notes | [`course-notes/notes.md`](course-notes/notes.md) |
| 📝 | Questions queue for Kiro | [`course-notes/questions-for-kiro.md`](course-notes/questions-for-kiro.md) |

## Beyond exam 🚀

| | Doc | Path |
|---|-----|------|
| 🚀 | Istio Ambient mesh (real-world) | [`beyond-exam/istio-ambient/README.md`](beyond-exam/istio-ambient/README.md) |

---

## Quick topic → doc map (fast inference)

| If you need… | Go to |
|--------------|-------|
| talk to the cluster / kubeconfig / `kcka` | `environment/using-the-cluster-with-kubectl.md` |
| why two IPs? join IP vs node IP / NAT / CIDRs | `environment/notes-libvirt-nat-and-node-ips.md` |
| add/prep a worker node (swap, containerd, join) | `domains/01-cluster-architecture/labs/configuring-worker2.md` |
| bring up the control plane by hand | `domains/01-cluster-architecture/labs/00-first-cluster-bringup.md` |
| etcd backup/restore (hands-on) | `domains/01-cluster-architecture/labs/02-etcd-backup-restore.md` |
| etcd backup/restore, RBAC, upgrades | `domains/01-cluster-architecture/notes-cluster-architecture.md` |
| cert expired / kubeadm PKI / renew certs | `domains/01-cluster-architecture/notes-kubeadm-certificates.md` |
| check if a user/SA can do X (RBAC) | `domains/01-cluster-architecture/notes-rbac-auth-can-i.md` |
| get a ServiceAccount token / what changed since v1.24 | `domains/01-cluster-architecture/notes-serviceaccount-tokens.md` |
| what troubleshooting problems are left to practice | `domains/05-troubleshooting/tasks/BACKLOG.md` |
| node NotReady, kubelet running but can't reach API | `domains/05-troubleshooting/tasks/01-kubelet-wrong-api-port.md` |
| kubectl refused, API server static pod crash-loops | `domains/05-troubleshooting/tasks/02-apiserver-bad-flag.md` |
| Service has no endpoints / doesn't reach pods | `domains/05-troubleshooting/tasks/03-service-selector-mismatch.md` |
| pod CrashLoopBackOff / set an env var | `domains/05-troubleshooting/tasks/04-crashloop-missing-env.md` |
| place pods with/away from other pods (inter-pod affinity, topologyKey) | `domains/02-workloads-scheduling/notes-taints-tolerations.md` §4 |
| why users have no object / which certs were issued | `domains/01-cluster-architecture/notes-users-and-certificates.md` |
| create a user certificate / CSR and connect as them | `domains/01-cluster-architecture/labs/01-user-csr-and-kubeconfig.md` |
| talk to etcd / component health / logs | `domains/01-cluster-architecture/notes-interacting-with-control-plane.md` |
| Services, Ingress, Gateway API, NetworkPolicy, CoreDNS | `domains/03-services-networking/notes-services-networking.md` |
| scheduling, taints/tolerations, HPA | `domains/02-workloads-scheduling/` |
| sidecar containers, init containers, `restartPolicy: Always` in initContainers | `domains/02-workloads-scheduling/notes-workloads.md` §5b |
| PV/PVC/StorageClass | `domains/04-storage/notes-storage.md` |
| kubelet systemd / journalctl / node NotReady | `domains/01-cluster-architecture/notes-kubelet-systemd-journald.md` |
| broke the cluster, debugging | `domains/05-troubleshooting/notes-troubleshooting.md` |
| set up / choose a lab environment | `environment/README.md` |
| what node / pod / Service ranges mean, ServiceCIDR | `domains/03-services-networking/notes-ip-ranges-explained.md` |
| how a Service IP reaches a pod (kube-proxy), which IP I see where | `domains/03-services-networking/notes-service-ip-kube-proxy-overlay.md` |
| pods across nodes, Flannel vs Calico, node NotReady with no CNI | `domains/03-services-networking/notes-cni-and-pod-networking.md` |
| DNS slow or intermittent, is CoreDNS the bottleneck | `domains/03-services-networking/notes-dns-bottleneck-real-world.md` |
| test the network from inside the cluster (netshoot, busybox) | `domains/03-services-networking/notes-netshoot.md` |
| which networking note do I read now | `domains/03-services-networking/README.md` ("When to read what") |
| drain, cordon, uncordon, add or remove a node | `domains/01-cluster-architecture/notes-node-maintenance.md` |
| rolling update, maxSurge, Recreate, blue/green, canary | `domains/02-workloads-scheduling/strategies/README.md` |
| `kubectl top` fails, metrics-server x509 error | `domains/05-troubleshooting/notes-troubleshooting.md` §6b |
| install software with Helm, customize YAML with Kustomize | `domains/01-cluster-architecture/notes-helm-kustomize.md` |
| what apiVersion, apiGroups and the core group mean; which REST path a kubectl call uses | `domains/01-cluster-architecture/notes-api-groups-and-resources.md` |
| who creates the PV, static vs dynamic, RWO vs RWX, emptyDir vs hostPath, StorageClass default | `domains/04-storage/notes-storage-static-dynamic-modes.md` |
| fast kubectl one-liners for exam day | `exam-prep/memory-muscle.md` |
