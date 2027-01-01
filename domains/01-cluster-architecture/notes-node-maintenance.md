# Node maintenance: cordon, drain, uncordon, and how taints fit in

🎯 **Exam scope:** Cluster Architecture (25%) "manage the lifecycle of clusters" (you drain a
node before `kubeadm upgrade` or a reboot) and Workloads & Scheduling (taints).

**Status:** docs-verified, **not run on the v1.37 lab** (VMs were off when written). Run
the lab at the bottom and replace this line with the real output.

---

## 1. The three commands in one picture

![cordon, drain, uncordon](diagrams/05-node-maintenance.png)

*Steps numbered 1-3 like the boxes: [lab commands](#6-lab-run-it-then-paste-the-real-output-above). Editable source: `diagrams/05-node-maintenance.drawio`.*

```
                 node worker1, running web-1 web-2 (Deployment) + calico-node (DaemonSet)

 normal          [web-1][web-2][calico-node]         new pods CAN land here

 kubectl cordon worker1
                 [web-1][web-2][calico-node]         new pods can NOT land here
                  ▲ stay running                      (node shows SchedulingDisabled)

 kubectl drain worker1 --ignore-daemonsets
                 [calico-node]                        web-1, web-2 evicted, recreated
                  └ DaemonSet pod stays               on ANOTHER node by the ReplicaSet
                    (drain also cordons first)

 kubectl uncordon worker1
                 [calico-node]                        new pods CAN land here again
                  ▲ web pods do NOT move back         (nothing moves pods back on its own)
```

| Command | What it does | Running pods | New pods |
|---------|--------------|--------------|----------|
| `cordon <n>` | marks the node unschedulable | stay | blocked |
| `drain <n>` | cordon, then evict the pods | evicted (gracefully) | blocked |
| `uncordon <n>` | marks the node schedulable again | untouched | allowed |

**Cordon vs uncordon:** cordon says "no NEW pods here". Uncordon undoes exactly that and
nothing else. It does not bring evicted pods back. The scheduler only places pods that are
new or pending, so the node refills over time as pods are created.

## 2. Where the taint comes in

Cordon is a flag plus a built-in taint:

```
 kubectl cordon worker1
   ├─ node.spec.unschedulable: true            (the flag, shows as SchedulingDisabled)
   └─ taint node.kubernetes.io/unschedulable:NoSchedule   (added by the node controller)
```

```bash
kubectl cordon worker1
kubectl get nodes                                   # worker1  Ready,SchedulingDisabled
kubectl describe node worker1 | grep -E 'Taints|Unschedulable'
#   Taints:             node.kubernetes.io/unschedulable:NoSchedule
#   Unschedulable:      true
kubectl uncordon worker1                            # flag and taint removed
```

DaemonSet pods tolerate this taint, which is why they keep running and why `drain`
needs `--ignore-daemonsets`.

**Why DaemonSets are the exception:** a DaemonSet pod is a per-node agent (`calico-node`,
`kube-proxy`, log collectors). Another node already has its own copy, and if drain deleted
it the DaemonSet controller would recreate it on the same node at once. The controller adds
tolerations to its pods automatically: `node.kubernetes.io/unschedulable:NoSchedule`
(cordon), `not-ready` and `unreachable` (`NoExecute`), and the pressure taints. Check on
the lab: `k -n kube-system get pod -l k8s-app=calico-node -o jsonpath='{.items[0].spec.tolerations}'`
(not run yet).

### Your own taint vs cordon vs drain

| | Stops new pods | Removes running pods | Who is affected |
|---|---|---|---|
| `cordon` | yes | no | everything new, except pods that tolerate the unschedulable taint (DaemonSets) |
| `drain` | yes | yes, through the **Eviction API** (waits for graceful shutdown, obeys PodDisruptionBudgets) | pods managed by a controller |
| `taint ...:NoSchedule` | yes | no | pods without a matching toleration |
| `taint ...:NoExecute` | yes | **yes**, pods without a toleration are evicted by the taint controller | pods without a matching toleration |

```bash
# A custom NoExecute taint behaves like a forced mini-drain, but only for pods that do not tolerate it
kubectl taint nodes worker1 maintenance=true:NoExecute
kubectl taint nodes worker1 maintenance=true:NoExecute-      # remove (trailing dash)
```

Use `drain` for planned maintenance (it is the polite, PDB-aware way). Use taints to
reserve a node for certain workloads. Details in
[`notes-taints-tolerations.md`](../02-workloads-scheduling/notes-taints-tolerations.md).

## 2b. When to use which

```
 Why are you touching the node?
   │
   ├─ "Stop new pods, but leave what runs"  (investigate, node looks sick, pause placement)
   │        └──▶ cordon ─── done? ──▶ uncordon
   │
   ├─ "Reboot / upgrade / replace the node" (planned downtime)
   │        └──▶ drain  (it cordons for you) ─▶ do the work ─▶ uncordon
   │
   ├─ "Reserve the node for certain pods"   (GPU, dedicated team)
   │        └──▶ taint + toleration (NoSchedule), not cordon
   │
   └─ "Push off pods that do not tolerate X right now"
            └──▶ taint NoExecute (no PDB-aware eviction), drain is the polite way
```

| Situation | Command | Remember |
|-----------|---------|----------|
| Before `kubeadm upgrade node` or a reboot | `drain`, later `uncordon` | drain already cordons, no need to run both |
| Node misbehaving, want to look first | `cordon` only | pods keep running, so no disruption |
| After maintenance | `uncordon` | forgetting it leaves the node `SchedulingDisabled` |
| The node is the only place pods can run | do not drain | pods go `Pending` |

**The node argument** is the node **name** from `kubectl get nodes`, not an IP.

**Who sets the name?** The kubelet registers the node with the machine's hostname. On this
kubeadm lab the `Vagrantfile` sets it (`vm.hostname`), so the nodes are `cp`, `worker1` and
`worker2`. Always copy the name from `kubectl get nodes`.

> Book examples often use kind, where nodes are named `<cluster>-worker` (`kind-worker` is
> the default cluster `kind` plus the role `worker`). Same command, different name. Our
> lab does not use kind for this.

## 3. Drain flags you will need

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data
```

| Flag | Why | Error without it |
|------|-----|------------------|
| `--ignore-daemonsets` | DaemonSet pods cannot be moved, so skip them | `cannot delete DaemonSet-managed Pods (use --ignore-daemonsets ...)` |
| `--delete-emptydir-data` | pods with an `emptyDir` lose that data on eviction | `cannot delete Pods with local storage (use --delete-emptydir-data ...)` |
| `--force` | also delete pods with **no controller** (a bare `kubectl run` pod). It is gone for good | `cannot delete Pods declare no controller (use --force ...)` |
| `--timeout=60s` | give up instead of waiting forever | drain blocks on a PDB |
| `--dry-run=client` | see what it would do first | |

Bare pods are not recreated anywhere. Only pods owned by a ReplicaSet, StatefulSet, Job and
so on come back on another node.

## 4. Things that go wrong

**Pods go Pending after the drain.** Nowhere else to run. On this lab the control plane
carries the `control-plane:NoSchedule` taint, so with `cp` + `worker1` only, draining
`worker1` leaves every Deployment pod `Pending` (events: `untolerated taint`). Start
`worker2` first, or accept it for the demo.

**Drain hangs on a PodDisruptionBudget.** A PDB says how many pods must stay up. If evicting
would break it, drain retries forever:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 3          # 3 of 4 must stay; drains evict one at a time
  selector:
    matchLabels:
      app: web
```

```
error when evicting pods/"web-xxxx": Cannot evict pod as it would violate the pod's disruption budget.
```

Fix it by scaling up, relaxing the PDB, or (last resort, exam only) `--disable-eviction`,
which deletes the pods and ignores the PDB.

**Forgot to uncordon.** The node stays `SchedulingDisabled` and new pods go elsewhere.
`kubectl get nodes` is the first check after any maintenance.

## 5. The upgrade / reboot recipe

```bash
kubectl drain worker1 --ignore-daemonsets --delete-emptydir-data   # from cp
# ... on worker1: apt upgrade kubeadm/kubelet, kubeadm upgrade node, restart kubelet, or reboot ...
kubectl uncordon worker1                                            # from cp
kubectl get nodes                                                   # Ready, no SchedulingDisabled
```

## 6. Lab (run it, then paste the real output above)

Best with `cp` + `worker1` + `worker2`. Do not start the VMs without deciding to.

```bash
alias k=kubectl
k create deploy web --image=nginx --replicas=4
k get pods -o wide                                   # pods spread over worker1 and worker2

# 1. cordon: nothing moves, new pods avoid worker1
k cordon worker1
k get nodes                                          # SchedulingDisabled
k scale deploy web --replicas=6
k get pods -o wide                                   # the 2 new pods are NOT on worker1

# 2. drain: pods leave
k drain worker1 --ignore-daemonsets --delete-emptydir-data
k get pods -o wide                                   # all web pods on worker2, calico-node still on worker1

# 3. uncordon: nothing comes back by itself
k uncordon worker1
k get pods -o wide                                   # still all on worker2
k scale deploy web --replicas=10
k get pods -o wide                                   # new pods now also land on worker1

# 4. break it on purpose: PDB blocks the drain
k apply -f - <<'EOF'
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: web-pdb}
spec:
  minAvailable: 10
  selector: {matchLabels: {app: web}}
EOF
k drain worker2 --ignore-daemonsets --timeout=30s    # refuses / times out
k delete pdb web-pdb ; k uncordon worker2
```

**Check yourself:** after step 3, why are the pods still on worker2? Which pods did drain
not touch, and why?

Back to [cluster architecture notes](notes-cluster-architecture.md) · [INDEX](../../INDEX.md).

---

## 7. Adding and removing nodes

🎯 Exam scope: "create and manage clusters using kubeadm". Docs-verified, not re-run here.
The hands-on version of the worker join is
[`labs/configuring-worker2.md`](labs/configuring-worker2.md).

```
 cp (already a cluster)                          new node (bare VM)
 ──────────────────────                          ──────────────────
 kubeadm token create --print-join-command ──▶   prepare: swap off, containerd, kubeadm+kubelet,
   prints: kubeadm join 192.168.56.10:6443          same minor version as the cluster
           --token T --discovery-token-ca-cert-hash sha256:H
                                                 sudo kubeadm join <that line>
 kubectl get nodes -w  ◀── node appears NotReady ──┘
                           Ready once calico-node (a DaemonSet) starts on it
```

### Add a worker

```bash
# on cp: a join command with a fresh token (tokens last 24h)
kubeadm token create --print-join-command
kubeadm token list                                   # see existing tokens and expiry

# on the new node (as root / sudo)
sudo kubeadm join 192.168.56.10:6443 --token <T> --discovery-token-ca-cert-hash sha256:<H>

# back on cp
kubectl get nodes -w                                  # NotReady, then Ready
kubectl label node worker2 node-role.kubernetes.io/worker=   # optional: fill the ROLES column
```

- The join address is the **API server endpoint** (`192.168.56.10:6443`), not the node
  InternalIP. See
  [`notes-libvirt-nat-and-node-ips.md`](../../environment/notes-libvirt-nat-and-node-ips.md).
- The new node needs the prerequisites first: swap off, containerd running, `kubeadm` and
  `kubelet` at the cluster's minor version, and `conntrack` installed. A missing one fails at
  the preflight step.
- `NotReady` right after the join is normal. The CNI pod (`calico-node`) is a DaemonSet, so
  the controller places it on the new node by itself, and the node turns `Ready`.

**Lost the CA hash?** Recompute it on cp:

```bash
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt \
  | openssl rsa -pubin -outform der 2>/dev/null \
  | openssl dgst -sha256 -hex | sed 's/^.* //'
```

### Add another control-plane node (HA)

A control-plane join also needs the cluster certificates. Upload them, then join with two
extra flags:

```bash
# on an existing control-plane node
sudo kubeadm init phase upload-certs --upload-certs     # prints a certificate key (valid 2h)
kubeadm token create --print-join-command               # the usual join line

# on the new control-plane node
sudo kubeadm join <API-endpoint>:6443 --token <T> --discovery-token-ca-cert-hash sha256:<H> \
  --control-plane --certificate-key <KEY>
```

This needs a stable API endpoint shared by all control-plane nodes (a load balancer address
passed as `--control-plane-endpoint` at `kubeadm init`). Our single-`cp` lab was not built
that way, so treat this as concept only. Gap in the repo: HA notes do not exist yet.

### Remove a node (the mirror image)

```bash
kubectl drain worker2 --ignore-daemonsets --delete-emptydir-data   # 1. move the pods off
kubectl delete node worker2                                        # 2. remove it from the API
sudo kubeadm reset -f                                              # 3. on worker2: wipe kubeadm state
```

Drain first, so the pods leave cleanly. `kubectl delete node` only removes the API object. It
does not touch the machine, which is what `kubeadm reset` cleans. To re-add the same node,
run `kubeadm reset` then a fresh `kubeadm join`.

| Symptom when joining | Usual cause |
|----------------------|-------------|
| `token ... not found` / `unauthorized` | token expired (24h), mint a new one |
| hangs at TLS bootstrap / timeout | wrong API address or port 6443 not reachable |
| preflight error | swap on, runtime down, `conntrack` missing, ports in use |
| joined but stays `NotReady` | CNI pod not running on it yet, or kubelet down (`journalctl -u kubelet`) |
