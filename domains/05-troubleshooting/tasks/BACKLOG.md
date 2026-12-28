# Troubleshooting backlog — problems to practice (Domain 05, 30%)

🎯 The list of break/fix problems still to practice. When one is solved, write it up
as `NN-<short-name>.md` in this folder (same shape as
[`01-kubelet-wrong-api-port.md`](01-kubelet-wrong-api-port.md)), then tick it here
and link the file.

Sources for this list (2026-12-06): the
[sailor.sh CKA troubleshooting guide](https://sailor.sh/blog/cka-troubleshooting-guide/),
the [theplatformlab broken-cluster exercise](https://github.com/theplatformlab/CKA-Certified-Kubernetes-Administrator/tree/main/exercises/11-troubleshoot-cluster),
and [cka-pass-lab](https://github.com/MOHAMMED-MOSTAFA-ELSAEED/cka-pass-lab).

> **How to run one:** someone (Kiro) breaks it without telling you the cause, after
> backing up the file under `/root/.lab-backup/` on the node. You get 7 minutes.
> Save your real path, wrong turns included.
>
> **Reset after a drill:** restore the `clean-v1.37.1` snapshot (about 1 minute,
> see [`vagrant-kubeadm/README.md`](../../../environment/vagrant-kubeadm/README.md#snapshots--reset-the-whole-lab-in-about-a-minute)).
> Check `kubectl get pods -n kube-system` before every drill.

---

## Node layer — a node is `NotReady`

| # | Problem | Symptom | Objective | Status |
|---|---------|---------|-----------|--------|
| N1 | kubelet stopped | `Kubelet stopped posting node status`; `systemctl status` → `inactive (dead)` | Troubleshoot clusters and nodes | ✅ done live (no file; too easy) |
| N2 | swap on after reboot | `running with swap on is not supported` | Troubleshoot clusters and nodes | ✅ real incident: [`TROUBLESHOOTING-SETUP.md`](../../../environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md) §9 |
| N3 | kubelet has wrong API address | `dial tcp 192.168.56.10:6444: connection refused` | Troubleshoot clusters and nodes | ✅ [`01-kubelet-wrong-api-port.md`](01-kubelet-wrong-api-port.md) |
| N4 | containerd stopped | node condition `runtime is down` | Troubleshoot clusters and nodes | ☐ |
| N5 | wrong runtime socket | kubelet can't reach containerd; check `--container-runtime-endpoint` in `/var/lib/kubelet/kubeadm-flags.env` | Troubleshoot clusters and nodes | ☐ |
| N6 | bad `/var/lib/kubelet/config.yaml` | kubelet crash-loops; error in `journalctl -u kubelet` | Troubleshoot clusters and nodes | ☐ |
| N7 | CNI broken on a node | `network plugin is not ready` | Troubleshoot clusters and nodes | ☐ |
| N8 | expired certificates | `x509: certificate has expired` | Troubleshoot cluster components | ✅ [`05-expired-apiserver-cert.md`](05-expired-apiserver-cert.md) |

## Control plane — `kubectl` itself fails

| # | Problem | Symptom | Objective | Status |
|---|---------|---------|-----------|--------|
| C1 | bad flag in `kube-apiserver.yaml` | `connection refused` on 6443 cluster-wide | Troubleshoot cluster components | ✅ [`02-apiserver-bad-flag.md`](02-apiserver-bad-flag.md) |
| C2 | apiserver points at wrong etcd port/cert | apiserver container crash-loops | Troubleshoot cluster components | ✅ port case: [`08-apiserver-wrong-etcd-port.md`](08-apiserver-wrong-etcd-port.md) (cert case still open) |
| C3 | kube-scheduler down | new pods stay `Pending`, no scheduling events | Troubleshoot cluster components | ✅ [`06-scheduler-bad-kubeconfig.md`](06-scheduler-bad-kubeconfig.md) |
| C4 | kube-controller-manager down | deleted pods of a Deployment aren't recreated | Troubleshoot cluster components | ✅ [`07-controller-manager-down.md`](07-controller-manager-down.md) |

## Pods

| # | Problem | Symptom | Objective | Status |
|---|---------|---------|-----------|--------|
| P1 | node can't resolve the registry | `ErrImagePull`; node `/etc/resolv.conf` = `127.0.0.53` | Troubleshoot clusters and nodes | ✅ real incident on worker2 (2026-12-06), not written up yet |
| P2 | wrong image tag | `ImagePullBackOff`, `manifest unknown` | Manage and evaluate container output streams | ☐ |
| P3 | container crashes | `CrashLoopBackOff`; `Last State` = `Error` / `OOMKilled` / `Completed` | Manage and evaluate container output streams |✅ [`04-crashloop-missing-env.md`](04-crashloop-missing-env.md) (Error case) |
| P4 | readiness probe on wrong port/path | `Running 0/1` | Manage and evaluate container output streams | ☐ |
| P5 | can't schedule | `Pending`: insufficient cpu, taint, affinity, missing PVC | Troubleshoot clusters and nodes | ◐ anti-affinity seen live |

## Services and DNS

| # | Problem | Symptom | Objective | Status |
|---|---------|---------|-----------|--------|
| S1 | Service selector doesn't match pods | `kubectl get endpoints` → `<none>` | Troubleshoot services and networking |✅ [`03-service-selector-mismatch.md`](03-service-selector-mismatch.md) |
| S2 | `targetPort` ≠ container port | endpoints exist, traffic fails | Troubleshoot services and networking | ☐ |
| S3 | CoreDNS down or Corefile broken | `nslookup` fails inside pods | Troubleshoot services and networking | ✅ Corefile case: [`09-coredns-wrong-cluster-domain.md`](09-coredns-wrong-cluster-domain.md) (CoreDNS-down case still open) |
| S4 | NetworkPolicy blocks DNS (53 to kube-system) | DNS fails in one namespace only | Troubleshoot services and networking | ☐ |
| S5 | kube-proxy broken | Service ClusterIPs don't route | Troubleshoot services and networking | ☐ |

## Resource usage

| # | Problem | Symptom | Objective | Status |
|---|---------|---------|-----------|--------|
| R1 | find the top CPU/memory pod | needs metrics-server; `kubectl top pods -A --sort-by=cpu` | Monitor cluster and application resource usage | ☐ |

---

## Tips from the sources

- The exam grades the **final state**. Deleting and recreating something the grader
  checks can lose the points. Make the smallest fix that works.
- Restart a static pod by moving its manifest out of `/etc/kubernetes/manifests/` and
  back. `kubectl delete` doesn't remove a static pod.
- sailor.sh recommends `busybox:1.28` for DNS tests (newer tags' `nslookup` misbehaves
  against cluster DNS). Not yet tested on this lab.

Back to [domain index](../README.md).
