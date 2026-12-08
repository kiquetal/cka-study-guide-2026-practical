# 2027 Study Plan — order of work to the CKA exam

🎯 Target: exam in the **first months of 2027**. Work follows exam weight. Status as
of **2026-12-06**.

> Troubleshooting gets the most time: it's 30% of the score and every other domain
> shows up in it. The full problem list is
> [`domains/05-troubleshooting/tasks/BACKLOG.md`](../domains/05-troubleshooting/tasks/BACKLOG.md).

---

## Phase 0 — Lab environment ✅ (mostly done)

- [x] kubeadm VMs up (cp + worker1 + worker2, v1.37.1).
- [x] Swap fix persisted in `common.sh` (tab-separated `fstab`).
- [ ] Make the DNS fix permanent in `common.sh`: `rm -f /etc/resolv.conf` (break the
      systemd-resolved symlink) **before** writing the static file.
- [ ] Check `cat /etc/resolv.conf` on `cp` and `worker1`; fix any `127.0.0.53` stub.

## Phase 1 — Troubleshooting (30%) ⏳ main focus, longest phase

Work through [`BACKLOG.md`](../domains/05-troubleshooting/tasks/BACKLOG.md). One task per
session, 7-minute budget, cause unknown in advance. Write each up as a task file.

- [x] N3 kubelet wrong API port → [`tasks/01`](../domains/05-troubleshooting/tasks/01-kubelet-wrong-api-port.md)
- [x] C1 API server bad flag → [`tasks/02`](../domains/05-troubleshooting/tasks/02-apiserver-bad-flag.md)
- [x] S1 Service selector mismatch → [`tasks/03`](../domains/05-troubleshooting/tasks/03-service-selector-mismatch.md)
- [x] P3 CrashLoopBackOff, missing env → [`tasks/04`](../domains/05-troubleshooting/tasks/04-crashloop-missing-env.md)
- [ ] S3 CoreDNS
- [ ] the rest of the backlog
- [ ] Write up P1 (ErrImagePull from node DNS, seen live 2026-12-06)

Done when: you can solve any backlog item in under 7 minutes without hints.

## Phase 2 — Cluster Architecture (25%)

- [x] CSR user + kubeconfig + RBAC lab (run it on `cp`, add real output)
- [ ] **etcd snapshot save and restore** (lab; high exam frequency)
- [ ] **`kubeadm upgrade` one minor version** — control plane first, then drain/upgrade
      a worker. v1.38 is due 2026-12-16, so v1.37 → v1.38 is real practice.
- [ ] ServiceAccount + Role/RoleBinding task
- [ ] Notes + lab: **Helm and Kustomize** (no notes yet)
- [ ] Notes + lab: **CRDs and operators** (no notes yet)
- [ ] Notes: **HA control plane** (no notes yet; concepts, stacked vs external etcd)
- [ ] Extend notes: extension interfaces (CNI, CSI, CRI)

## Phase 3 — Services & Networking (20%)

- [ ] **Gateway API**: `GatewayClass → Gateway → HTTPRoute` to a Service (explicit objective)
- [ ] **NetworkPolicy**: default-deny, then allow one app (Calico enforces it)
- [ ] Ingress controller + Ingress resource
- [ ] Service types: ClusterIP, NodePort; read endpoints
- [ ] CoreDNS: resolve `<svc>.<ns>.svc.cluster.local`

## Phase 4 — Workloads & Scheduling (15%)

- [x] Scheduling notes: taints, nodeSelector, node affinity, inter-pod affinity (seen live)
- [ ] Rollout / rollback (`set image`, `rollout undo`)
- [ ] HPA (needs metrics-server), incl. scale-to-zero awareness
- [ ] ConfigMaps and Secrets via env and volume
- [ ] Probes; requests/limits and `OOMKilled`
- [ ] Fix `notes-workloads.md` §7: pod-level resources are **Beta** since v1.34, not GA;
      verify the other v1.37 items against the official release notes

## Phase 5 — Storage (10%) — use kind

- [ ] Static `hostPath` PV + PVC + Pod
- [ ] StorageClass + dynamic provisioning
- [ ] Reclaim policies (`Retain` vs `Delete`), access modes

## Phase 6 — Mock exams (last 2–4 weeks)

- [ ] Re-check the exam version (LF CKA page, CNCF curriculum repo). If it moved past
      v1.37, bump `K8S_MINOR` and the kind image, rebuild.
- [ ] Simulator attempt 1 (included with the exam purchase) → list weak spots
- [ ] Fix weak spots, re-run the matching backlog tasks
- [ ] Simulator attempt 2
- [ ] Book the exam

## Beyond exam 🚀 (only after passing, or when ahead of plan)

- Istio Ambient on kind ([`beyond-exam/istio-ambient/`](../beyond-exam/istio-ambient/)).

---

See also: [root study map](../README.md#study-map-domain--objective--file-) ·
[`PLAN.md`](../PLAN.md) · [`INDEX.md`](../INDEX.md).
