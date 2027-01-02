# Troubleshooting — study notes (first principles)

🎯 **Exam scope:** Troubleshooting — **30%**, the single biggest domain. Most
tasks are "something is broken, make it work." Speed comes from a fixed triage
order, not from memorizing fixes.

> Run the hands-on break/fix exercises on the kubeadm VM cluster
> ([`../../environment/vagrant-kubeadm/`](../../environment/vagrant-kubeadm/)) —
> only real systemd nodes let you practice `journalctl -u kubelet` and static-pod
> recovery.

---

## 0. The universal triage order

```
   ┌──────────────────────────────────────────────────────────────┐
   │  1. WHAT layer?   cluster / node / control-plane / workload    │
   │  2. GET state     kubectl get <thing> -o wide                  │
   │  3. DESCRIBE      kubectl describe <thing>  → read EVENTS       │
   │  4. LOGS          kubectl logs  /  journalctl -u kubelet        │
   │  5. RUNTIME       crictl ps / crictl logs   (node-level)        │
   └──────────────────────────────────────────────────────────────┘

   Events first. 80% of exam problems announce themselves in
   `kubectl describe ... | grep -A15 Events`.
```

---

## 1. Node NotReady

```
   kubectl get nodes          → one node NotReady

   Causes, in order of likelihood:
     kubelet down/misconfigured   → systemctl status kubelet ; journalctl -u kubelet
     CNI not installed/healthy    → kubectl get pods -n kube-system (calico/flannel)
     container runtime down       → systemctl status containerd
     disk/memory pressure         → kubectl describe node <n> | grep -A10 Conditions
```

Commands (run **on the node**, systemd realism):
```bash
systemctl status kubelet          # is it running?
sudo journalctl -u kubelet -n 50 --no-pager   # why did it fail?
systemctl status containerd
sudo systemctl restart kubelet    # after fixing config
```

Common kubelet failure causes on the exam:
- bad `--config` / `/var/lib/kubelet/config.yaml` edit
- swap turned back on (kubelet refuses to start) → `swapoff -a`
- wrong cgroup driver vs containerd → both must be `systemd`
- certificate expired → `kubeadm certs check-expiration`

---

## 2. Control-plane down (static pods)

The control plane runs as **static pods** from `/etc/kubernetes/manifests/`. If
`kubectl` itself fails with `connection refused`, the API server is down.

```
   /etc/kubernetes/manifests/
     etcd.yaml
     kube-apiserver.yaml            ← break this = whole API down
     kube-controller-manager.yaml
     kube-scheduler.yaml

   kubelet watches this dir. Edit a manifest → kubelet restarts that pod.
   There is NO kubectl to fix these; edit the YAML on disk directly.
```

Triage when `kubectl` won't connect:
```bash
sudo crictl ps                     # are apiserver/etcd containers running?
sudo crictl logs <container-id>    # why did a control-plane container crash?
sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml   # look for the bad edit
sudo journalctl -u kubelet -n 50   # kubelet logs why it can't start the static pod
```
Classic breaks: wrong `--etcd-servers`, bad flag/typo in the apiserver manifest,
wrong image tag, wrong `hostPath`. Fix the YAML → kubelet recreates the pod.

---

## 3. Pod not running — decode the STATUS

```
   kubectl get pod → STATUS tells you where to look:

   Pending            → not scheduled. describe → Events:
                          "untolerated taint" | "didn't match node affinity"
                          | "Insufficient cpu/memory"
   ContainerCreating  → stuck pulling image / mounting volume / CNI
   ImagePullBackOff   → bad image name/tag or registry auth
   CrashLoopBackOff   → container starts then dies → kubectl logs (and --previous)
   Error / Completed  → check logs; maybe the command exited
   Running 0/1        → started but failing readiness probe
```

Commands:
```bash
kubectl describe pod <p> | grep -A15 Events
kubectl logs <p>                 # current container
kubectl logs <p> --previous      # the crashed instance (CrashLoopBackOff)
kubectl logs <p> -c <container>  # multi-container pod
```

---

## 4. Service / networking not reachable

```
   Pod works but Service doesn't?  Check the chain:

   Service ──selector──▶ Pods ──▶ Endpoints
      │                              │
      └── no Endpoints? → selector doesn't match pod labels (most common)
```
```bash
kubectl get svc <s>
kubectl get endpoints <s>        # EMPTY = selector/label mismatch
kubectl get pods --show-labels   # do labels match the svc selector?
kubectl describe svc <s>
# DNS test from inside a pod:
kubectl run t --image=busybox --rm -it --restart=Never -- nslookup <svc>.<ns>
```
CoreDNS down → every in-cluster name fails: `kubectl get pods -n kube-system -l k8s-app=kube-dns`.

---

## 5. crictl — the node-level runtime tool

When the API is down or a pod never reaches the API, inspect the runtime directly
(on the node). `crictl` talks to containerd like a low-level `kubectl`.

```bash
sudo crictl ps                 # running containers
sudo crictl ps -a              # include exited (find the crasher)
sudo crictl logs <container>   # container logs without the API server
sudo crictl images            # is the image even pulled?
sudo crictl pods               # pod sandboxes
```

> ⚠️ **Lab finding (2027-01-02): `crictl` is NOT installed on your kubeadm `cp`** (no binary, no
> `cri-tools` package). The commands above fail with `crictl: command not found`. containerd's own
> CLI **`ctr`** is there. Real outputs from the lab:
>
> | crictl | `ctr` on this node (containers live in the `k8s.io` namespace) |
> |--------|-----------------------------------------------------------------|
> | `crictl ps` | `sudo ctr -n k8s.io tasks ls` (PID + STATUS) |
> | `crictl ps -a` | `sudo ctr -n k8s.io containers ls` (30 on `cp`; the image column holds the name) |
> | `crictl ps \| grep apiserver` | `sudo ctr -n k8s.io containers ls \| grep kube-apiserver` |
> | `crictl images` | `sudo ctr -n k8s.io images ls` |
> | `crictl inspect <id>` | `sudo ctr -n k8s.io containers info <id>` |
> | `crictl logs <id>` | no `ctr logs`: read `/var/log/containers/<pod>_<ns>_<container>-<id>.log` with `sudo` |
> | `crictl pods` | no equivalent (sandboxes appear as `pause` containers) |
>
> No runtime tool at all: `ps aux | grep kube-apiserver`, `sudo ss -tlnp | grep 6443`,
> `sudo journalctl -u kubelet`, `ls /etc/kubernetes/manifests/`. The containerd socket is
> `/run/containerd/containerd.sock` (for a `crictl` config: `runtime-endpoint: unix:///run/containerd/containerd.sock`).
> Whether the exam nodes have `crictl` is **not verified**: practise both.


---

## 6. Resource exhaustion

```bash
kubectl top nodes              # needs metrics-server
kubectl top pods -A
kubectl describe node <n> | grep -A10 "Allocated resources"
# on the node:
free -h ; df -h ; top
```
`Insufficient cpu/memory` in Pending events = no node has room, not a config bug.
`disk-pressure` / `memory-pressure` node taints come from here.

### 6b. metrics-server: install, and the `--kubelet-insecure-tls` patch

🎯 Exam scope (Monitor cluster and application resource usage; HPA needs it too).
Source: Crowell ch.5. "Docs-verified, **not run on the v1.37 lab**" (VMs were off).

`kubectl top` and the HPA read CPU/memory from the Metrics API. Nothing serves it until
you install metrics-server.

```
 kubectl top ─▶ API server ─▶ aggregation layer ─▶ metrics-server pod (kube-system)
                APIService v1beta1.metrics.k8s.io        │  scrapes every ~15s
                                                         ▼
                                       every kubelet  https://<node-ip>:10250/metrics/resource
```

```bash
# 1. install (official manifest)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. on a kubeadm lab it stays 0/1 Ready: check why
kubectl -n kube-system get deploy metrics-server
kubectl -n kube-system logs deploy/metrics-server | tail
#   x509: cannot validate certificate for 192.168.121.x because it doesn't contain any IP SANs

# 3. patch: append the flag to the container args
kubectl -n kube-system patch deploy metrics-server --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
#    or by hand: kubectl -n kube-system edit deploy metrics-server  → add under args:

# 4. wait, then verify (allow 30-60s for the first scrape)
kubectl -n kube-system rollout status deploy/metrics-server
kubectl get apiservice v1beta1.metrics.k8s.io       # AVAILABLE must be True
kubectl top nodes ; kubectl top pods -A --sort-by=cpu
```

Why it fails: metrics-server connects to each kubelet on port 10250 and verifies its
serving certificate. On a kubeadm cluster the kubelet's serving cert is self-signed
(not signed by the cluster CA, no IP SAN), so verification fails. `--kubelet-insecure-tls`
tells metrics-server to skip that check.

| Symptom | Cause |
|---------|-------|
| `error: Metrics API not available` | metrics-server not installed, or APIService not `Available` |
| metrics-server `0/1` Ready, `x509` in logs | kubelet cert not verifiable → the flag above |
| `kubectl top` works for nodes after ~1 min, `<unknown>` before | first scrape not done yet, wait |
| logs show `connection refused` / timeout to `:10250` | node IP or firewall (see the two-IP note in `environment/notes-libvirt-nat-and-node-ips.md`) |

- The flag is fine for a lab and exam. **Not for production**: it accepts any cert, so a
  man-in-the-middle on the node network is not detected.
- Proper fix (🚀 real-world): set `serverTLSBootstrap: true` in the kubelet config, then
  approve the `kubernetes.io/kubelet-serving` CSRs (`kubectl certificate approve <csr>`).
  See the `signerName` table in `course-notes/notes.md` (ch.3).
- Metrics Server is for autoscaling and `kubectl top` only. Use Prometheus for monitoring.
- Version note: the metrics-server README lists release 0.9.x for Kubernetes 1.34+ and the
  API as `metrics.k8s.io/v1beta1`. Check `kubectl get apiservice | grep metrics` on the lab.

---

## 7. Exam-speed checklist

```
 kubectl won't connect        → API server static pod (crictl ps, manifest, kubelet logs)
 node NotReady                → kubelet / CNI / containerd (journalctl -u kubelet)
 pod Pending                  → describe → Events (taint / affinity / resources)
 CrashLoopBackOff             → kubectl logs --previous
 ImagePullBackOff             → image name/tag/registry auth
 Service has no endpoints     → selector vs pod labels
 DNS fails                    → CoreDNS pods in kube-system
```

---

## 8. What's new in v1.37 ("Garhwal") — troubleshooting impact

New failure modes to recognize after a v1.37 upgrade:

- **kubelet won't start after upgrade → legacy cAdvisor flag.** v1.37 removed old
  cAdvisor flags; the kubelet **fails to start** if one is still set (only
  `--housekeeping-interval` survives). Check `journalctl -u kubelet` for an
  unknown-flag error, then fix the kubelet config/flags.
- **Dashboards/alerts suddenly empty.** Some cAdvisor metric series are gone
  (`container_tasks_state`, `container_cpu_load_average_10s`). Not a cluster fault —
  the metrics were removed.
- **SELinux-enabled node: workloads fail to mount volumes after upgrade.** SELinux
  mount labeling is GA/default in v1.37 and can break existing volume mounts. Symptom:
  pods stuck `ContainerCreating` with permission/relabel errors on SELinux hosts.
- **Memory QoS (Beta) changes OOM behavior.** With `memoryThrottlingFactor` set, the
  kernel throttles (via cgroup v2 `memory.high`) *before* the hard limit, so a
  container may slow down rather than OOMKill outright. Know this when diagnosing
  "pod is slow but not restarting."
- **`kubectl top` still needs metrics-server installed.** The Metrics API it uses is served as
  `v1beta1.metrics.k8s.io` by metrics-server 0.9.0 (chart 3.14.0). See §6b for the install and the
  `--kubelet-insecure-tls` fix.

## 9. Diagrams — who does what in the control plane

Editable sources are the `.drawio` files next to the PNGs in [`diagrams/`](diagrams/).

**Control plane map.** What runs where on the v1.37 kubeadm lab, and who talks to whom.
Everything goes through the API server. The scheduler picks the node, the
controller-manager creates the pods (Deployment → ReplicaSet → Pods), the kubelet starts
them. kubelet, containerd, kube-proxy and calico-node run on every node, cp included.
Only cp has the four static pod manifests.

![Control plane map](diagrams/01-control-plane-map.png)

**What happens on `kubectl scale`.** Shows where each drill stops: controller-manager
down (C4) means no new Pod objects; scheduler down (C3) means Pods stay `Pending`
with no events.

![Scale flow](diagrams/02-scale-flow.png)

**Scheduler: filter, score, bind.** Hard rules (resources, nodeSelector, required
affinity, taints) remove nodes. Soft rules (preferred affinity, spread) rank the rest.

![Scheduling filter and score](diagrams/03-scheduling-filter-score.png)

**Static pods.** The kubelet runs the four control plane pods from
`/etc/kubernetes/manifests/`. A flag that points to a missing file crashes the pod.

![Static pods](diagrams/04-static-pods.png)

**Static pods: how they run, and where to look when one breaks.** Left: a normal pod
goes through the API, controller-manager and scheduler. A static pod goes straight from
the file to the kubelet, which publishes a read-only mirror pod. Right: the debugging
path from drills C1–C4. If `kubectl` works, read `kubectl logs`. If not, use
`/var/log/pods/` as root. Then match the error to what you check.

![Static pod debugging](diagrams/05-static-pods-debug.png)

**API server down: what to check.** Step 1 reads the `kubectl` error. `localhost:8080`
means no kubeconfig (often root), `x509` means a bad cert, and `connection refused` on
6443 means the API server is down. Step 2 checks on `cp` that the kubelet runs and the
container exists. Step 3 reads the API server's own log and matches the error to tasks
02, 05 and 08.

![API server down](diagrams/06-apiserver-down.png)

Back to [domain index](README.md) · [repo index](../../README.md).
