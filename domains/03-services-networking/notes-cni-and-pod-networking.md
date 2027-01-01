# CNI and pod networking: bridge, Flannel, Calico, Cilium

🎯 **Exam scope:** Services & Networking (20%) "understand connectivity between Pods", and
Cluster Architecture "understand extension interfaces (CNI, CSI, CRI)". Internals of BGP and
eBPF are 🚀 beyond the exam.

**Status:** from the docs. **Not run on the lab** (VMs were off; the installed `kind` is
v0.22.0, too old for the repo's v1.37 node image). Commands marked *(not run)*.

---

## 1. What a CNI plugin does

![pod to pod across nodes](diagrams/01-cni-pod-networking.png)

*Boxes numbered 1-7 follow one packet. Editable source: `diagrams/01-cni-pod-networking.drawio`.*

```
 kubelet ──CRI──▶ containerd ──runs──▶ CNI plugin (binary in /opt/cni/bin, config in /etc/cni/net.d)
                                           │
                                           ├─ creates a veth pair: pod eth0 ↔ vethXXXX on the node
                                           ├─ gives the pod an IP from this node's pod range
                                           └─ sets up routes so other pods can reach that IP
```

Kubernetes defines the **rules** (every pod gets its own IP; every pod can reach every other
pod without NAT). The CNI plugin is the part that makes that true. That is why:

- a node is `NotReady` and CoreDNS stays `Pending` until a CNI is installed (`kubeadm` does not
  pick one for you);
- **Service** traffic is a different layer: kube-proxy (iptables/nftables rules) turns a
  ClusterIP into a pod IP. CNI moves packets between pods, kube-proxy chooses the pod.

```
 pod ──▶ Service ClusterIP 10.96.x.x ──(kube-proxy rules on the node)──▶ pod IP 10.244.x.x ──(CNI)──▶ that pod
```

## 2. How packets cross nodes: overlay vs routed

```
 OVERLAY (Flannel VXLAN, Calico VXLAN / IP-in-IP)        ROUTED (Calico BGP)
 ┌──────────────────────────────────────────┐            ┌──────────────────────────────────┐
 │ outer: nodeA-IP → nodeB-IP               │            │ nodeA learns: 10.244.2.0/24      │
 │  ┌────────────────────────────────────┐  │            │   via nodeB-IP                   │
 │  │ inner: 10.244.1.5 → 10.244.2.7     │  │            │ packet: 10.244.1.5 → 10.244.2.7  │
 │  └────────────────────────────────────┘  │            │ sent as is, no wrapper           │
 └──────────────────────────────────────────┘            └──────────────────────────────────┘
 works on any node network, costs a header               needs nodes that can route pod CIDRs
```

Same node: the packet goes from one pod's veth to the other pod's veth through the node
(bridge or routes). No node network involved.

## 3. The plugins compared

| Plugin | Cross-node method | NetworkPolicy | Good for |
|--------|-------------------|---------------|----------|
| **bridge** (reference plugin) | none: a local Linux bridge on one node | no | one node, tests, a building block for other plugins |
| **Flannel** | overlay (VXLAN default) | **no by default** (see below) | small, simple clusters, learning, edge |
| **Calico** | BGP routes, or IP-in-IP / VXLAN | **yes** | general purpose, policy, exam clusters |
| **Cilium** | eBPF in the kernel | **yes** (and more) | large or advanced clusters, observability |

Flannel and NetworkPolicy: the stock manifest does **not** enforce policies. The Flannel docs
say that since v0.25.5 you can deploy it with the
`kube-network-policies` controller (Helm value `netpol.enabled=true`). The older answer is
"use Calico on top of Flannel (Canal) or switch to Calico/Cilium."

### Why would anyone use Flannel?

- It is small and easy: one DaemonSet, one config, almost nothing to tune.
- It needs little from the nodes (works over any L3 network).
- It is the default in lightweight distributions such as k3s.
- Fewer moving parts means fewer things to break when you do not need policy.

Pick it when you want pod networking with least effort and do not need NetworkPolicy. Pick
Calico or Cilium when you do, or when you need more than an overlay. The exam point: **if a
task needs NetworkPolicy to work, check the CNI first.** A policy on a non-enforcing CNI is
accepted by the API and silently does nothing.

### Pod CIDR must match

```
kubeadm init --pod-network-cidr=10.244.0.0/16      # flannel's default pool
```
The CNI's pool must be inside that range. Your lab passes `--pod-network-cidr` from the
`Vagrantfile` (`10.244.0.0/16`) and installs Calico `v3.28.0` (see
`environment/vagrant-kubeadm/provision/control-plane.sh`). `10.244.0.0/16` is Flannel's
default and not Calico's, so Calico's pool must have been set to match. Not checked; see the
lab below.

## 4. Disposable cluster with kind: compare CNIs *(not run)*

`kind` is fine for this: it ships its own simple CNI (kindnet). To try another CNI you turn
that off and install yours. The config is
[`environment/kind/kind-flannel.yaml`](../../environment/kind/kind-flannel.yaml).

```bash
sudo modprobe br_netfilter          # flannel wants it on the HOST (kind nodes share the host kernel)
kind create cluster --name cni-lab --config environment/kind/kind-flannel.yaml
kubectl get nodes                   # NotReady: no CNI yet (expected)
kubectl get pods -A                 # coredns Pending, for the same reason

kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl -n kube-flannel get pods -o wide    # one pod per node (a DaemonSet)
kubectl get nodes -w                        # Ready

kind delete cluster --name cni-lab          # when done
```

Key settings in that file: `networking.disableDefaultCNI: true` and
`networking.podSubnet: 10.244.0.0/16` (must match Flannel).

**Version gotcha:** the repo's node image needs `kind >= v0.33.0`. The host has v0.22.0.
Upgrade kind (command in `kind-cluster.yaml`), or drop the `image:` lines to use whatever
Kubernetes version your kind defaults to. I have not changed the installed kind.

For Calico on kind: same file, `podSubnet: "192.168.0.0/16"` (Calico's default pool), then
apply the Calico manifest.

### The NetworkPolicy experiment (prove the table above)

```bash
kubectl create deploy web --image=nginx
kubectl expose deploy web --port=80
kubectl run client --image=busybox:1.36 --restart=Never -it --rm -- wget -qO- -T2 web   # works

kubectl apply -f - <<'EOF'
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: deny-all-ingress}
spec:
  podSelector: {}
  policyTypes: [Ingress]
EOF
kubectl run client --image=busybox:1.36 --restart=Never -it --rm -- wget -qO- -T2 web
```

| CNI | Second `wget` |
|-----|---------------|
| Flannel (stock) | still works: the policy exists but nothing enforces it |
| Calico / Cilium | times out: the policy is enforced |

Run it on Flannel, then on Calico (your kubeadm lab), and write the real output here.

## 5. Read-only checks on the kubeadm lab *(not run)*

```bash
kubectl get pods -n kube-system -o wide | grep -E 'calico|kube-proxy'   # CNI pods per node (DaemonSet)
ls /etc/cni/net.d/ ; ls /opt/cni/bin/                                   # on a node: config + plugin binaries
ip route                                                                # on a node: routes to other nodes' pod ranges
ip -brief link | grep -E 'cali|tunl|vxlan|flannel'                      # veths and tunnel interfaces
kubectl get ippools.crd.projectcalico.org -o yaml | grep -E 'cidr|ipipMode|vxlanMode'   # Calico pool and mode
```

## 6. "Pod cannot reach pod" decision tree

```
 pod A cannot reach pod B (by IP)
   │
   ├─ node NotReady / coredns Pending?     → no CNI or CNI pod down   → kubectl -n kube-system get pods
   ├─ pods on different nodes only fail?   → cross-node path           → CNI pod on each node, routes, firewall between nodes
   ├─ works before a NetworkPolicy, fails  → policy                    → kubectl get netpol -A ; is the CNI enforcing?
   │   after?
   └─ IP works, name fails?                → DNS, not the CNI          → CoreDNS (notes-services-networking.md §4)
 pod reaches the IP but not the Service?   → kube-proxy / endpoints    → kubectl get endpoints <svc>
```

Next: [Service IPs, kube-proxy and overlays](notes-service-ip-kube-proxy-overlay.md) (how a Service address becomes a pod address before the CNI takes over).

Back to [services & networking notes](notes-services-networking.md) · [INDEX](../../INDEX.md).
