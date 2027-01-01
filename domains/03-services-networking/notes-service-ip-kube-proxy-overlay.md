# Service IPs, kube-proxy and overlays: how a packet really gets to a pod

🎯 **Exam scope:** Services & Networking (20%): "use ClusterIP, NodePort, LoadBalancer
services and endpoints" and "understand connectivity between Pods". The iptables chain
details and overlay internals are 🚀 beyond the exam, but they make the exam tasks (and
every "Service does not work" problem) easy to reason about.

**Status:** from the Kubernetes docs and known behavior. **Not run on the lab** (VMs off).
Sample outputs marked *illustrative* are not from your cluster. Run the checks in §6 and
paste the real output.

Pairs with [`notes-cni-and-pod-networking.md`](notes-cni-and-pod-networking.md): that note is
how pod-to-pod packets cross nodes. This note is what turns a **Service** address into a pod
address first.

---

## 1. Four addresses, four owners

![Service to pod through kube-proxy](diagrams/02-service-to-pod-kube-proxy.png)

*Boxes 1-6 follow one request to Service `web`. Editable source:
`diagrams/02-service-to-pod-kube-proxy.drawio`.*

| Address | Example | Owned by | Real interface? | Made to work by |
|---------|---------|----------|-----------------|-----------------|
| Node IP | `192.168.56.11` | the node | yes | the VM network (Vagrant/libvirt) |
| Pod IP | `10.244.2.7` | the pod | yes (`eth0` inside the pod) | the **CNI plugin** |
| Service IP (ClusterIP) | `10.96.0.50` | nobody | **no** | **kube-proxy** rules |
| DNS name | `web.default.svc.cluster.local` | the Service | no | **CoreDNS** |

The Service IP is a virtual address. No pod, node or network card answers to it. It exists
only as a match in the node's packet-filter rules. That is why:

- `ping <ClusterIP>` normally does **not** work: the rules match the Service's TCP/UDP port,
  not ICMP. Test with `curl` or `wget`, not ping.
- the ClusterIP cannot be reached from outside the cluster: outside machines have no
  rules that rewrite it.

### Where the ranges are set

Each address family comes from a range someone configured:

| Range | Default (kubeadm) | Set where |
|-------|-------------------|-----------|
| Service / ClusterIP range | `10.96.0.0/12` | `kube-apiserver --service-cluster-ip-range=...` (static pod manifest). At `kubeadm init`: `--service-cidr` or `networking.serviceSubnet` |
| Pod range | none, you choose | `kubeadm init --pod-network-cidr=...` (becomes the controller-manager's `--cluster-cidr`), and the CNI's own pool must match |

```bash
# the Service range as an API object (Kubernetes 1.33+): NAME kubernetes, CIDRS 10.96.0.0/12
kubectl get servicecidr
kubectl get ipaddresses                               # one object per ClusterIP in use

# on cp: what the API server hands ClusterIPs from
sudo grep -E 'service-cluster-ip-range' /etc/kubernetes/manifests/kube-apiserver.yaml
sudo grep -E 'cluster-cidr|service-cluster-ip-range' /etc/kubernetes/manifests/kube-controller-manager.yaml
kubectl cluster-info dump | grep -m2 -E 'cluster-cidr|service-cluster-ip-range'
```

*(not run on your lab)*

- `ServiceCIDR` and the `kubernetes` Service are two different objects with the same name: the
  first is the range, the second is the API server's Service (ClusterIP `10.96.0.1`). Details in
  [`notes-ip-ranges-explained.md`](notes-ip-ranges-explained.md) §4.
- The API server picks each new Service's ClusterIP from `--service-cluster-ip-range`. You can
  ask for a fixed one with `spec.clusterIP`, but it must be inside the range, or the create
  fails with an error saying the IP is not in the valid range.
- kubeadm gives CoreDNS the 10th address of the range (`10.96.0.10` for the default). Pods find
  it in `/etc/resolv.conf` as their `nameserver`.
- The service range and the pod range must not overlap each other or the node network. Bad
  overlap shows up as odd routing failures (see `environment/notes-libvirt-nat-and-node-ips.md`).
- Changing the range on a running cluster is a hard, disruptive operation. Treat it as
  fixed once the cluster exists. On the exam, a task is more likely to ask you to *find* it
  than change it.

## 2. The pieces and who does what

```
 you create a Service "web" (selector app=web, port 80)
        │
        ▼
 API server ──▶ EndpointSlice controller: finds pods matching the selector
                 and writes EndpointSlice "web-xxxxx" = the READY pod IPs
        │
        ├──▶ CoreDNS (watches Services): answers web.default.svc.cluster.local → 10.96.0.50
        │
        └──▶ kube-proxy on EVERY node (watches Services + EndpointSlices):
                 writes rules: "anything to 10.96.0.50:80 → rewrite to one of the pod IPs"
```

- **Ready only.** A pod that fails its readiness probe is removed from the EndpointSlice, so
  it stops receiving traffic. This is how a Service "self-heals".
- **No selector match = no endpoints = nothing to rewrite to.** Connections hang or are
  refused. First check for any Service problem: `kubectl get endpoints <svc>`.
- The rules exist on **every** node, so a pod can reach a Service from wherever it runs.

## 3. What the rules look like (iptables mode)

One request to `10.96.0.50:80`, step by step (matches boxes 2-5 of the diagram):

```
 packet: dst 10.96.0.50:80
   │
   ▼  chain KUBE-SERVICES       "dst is the web Service?"   yes → jump KUBE-SVC-WEB
   ▼  chain KUBE-SVC-WEB        choose ONE endpoint at random
        ├─ 1/3 → KUBE-SEP-AAA     (pod 10.244.1.9)
        ├─ 1/3 → KUBE-SEP-BBB     (pod 10.244.2.7)   ← chosen in this example
        └─ 1/3 → KUBE-SEP-CCC     (pod 10.244.2.8)
   ▼  chain KUBE-SEP-BBB        DNAT: dst becomes 10.244.2.7:80
   ▼  normal routing             CNI takes over (overlay or route)
 reply: the kernel's connection tracking (conntrack) remembers the rewrite and un-does it,
        so the client sees the answer coming from 10.96.0.50.
```

Illustrative (`sudo iptables-save -t nat | grep web` on a node):

```
-A KUBE-SERVICES -d 10.96.0.50/32 -p tcp -m tcp --dport 80 -j KUBE-SVC-XXXXXXXX
-A KUBE-SVC-XXXXXXXX -m statistic --mode random --probability 0.33333 -j KUBE-SEP-AAA
-A KUBE-SVC-XXXXXXXX -m statistic --mode random --probability 0.50000 -j KUBE-SEP-BBB
-A KUBE-SVC-XXXXXXXX -j KUBE-SEP-CCC
-A KUBE-SEP-BBB -p tcp -m tcp -j DNAT --to-destination 10.244.2.7:80
```

(The odd probabilities 1/3, then 1/2, then the rest give each endpoint an equal 1/3.)

**Load balancing is per connection**, not per request. A client that keeps one connection
open (HTTP keep-alive) keeps hitting the same pod.

### kube-proxy modes

| Mode | How | Note |
|------|-----|------|
| `iptables` | the chains above | long-time default |
| `ipvs` | kernel load balancer | scales to many Services |
| `nftables` | same idea with nftables | newer; check your version's default |

Check what your cluster runs: `kubectl -n kube-system get cm kube-proxy -o yaml | grep -E 'mode:'`
(empty `mode` means the default). Not checked on your lab.

## 4. Service types: same mechanism, more entrances

```
 ClusterIP    10.96.0.50:80                 inside the cluster only
 NodePort     <any node IP>:30080           kube-proxy also matches this port on EVERY node
              └─▶ rewrites to a pod, which may be on ANOTHER node
 LoadBalancer cloud LB ─▶ NodePort ─▶ pod   needs a cloud (or MetalLB); on your libvirt lab it stays <pending>
```

- NodePort range is `30000-32767` by default.
- `externalTrafficPolicy: Local` keeps the client source IP and only sends to pods on the
  node that was hit. With the default (`Cluster`) the packet may hop to another node and the
  source is rewritten.
- A **headless** Service (`clusterIP: None`) has no virtual IP and no rules. DNS returns the
  pod IPs directly. Used with StatefulSets.

## 5. Overlay vs routed, in more depth

The node network only knows node IPs. Pod IPs must get across it one of two ways:

```
 OVERLAY (Flannel VXLAN, Calico VXLAN / IP-in-IP)        ROUTED (Calico BGP)
 pod packet is WRAPPED in a node-to-node packet          nodes teach each other the pod ranges
 ┌ outer: nodeA → nodeB ──────────────┐                  ┌ nodeA: 10.244.2.0/24 via nodeB ┐
 │ ┌ inner: 10.244.1.5 → 10.244.2.7 ┐ │                  │ packet sent as is              │
 │ └────────────────────────────────┘ │                  └────────────────────────────────┘
 └────────────────────────────────────┘
 + works over any network                                 + no wrapper, faster
 - extra header, lower MTU                                - nodes must be able to route pod ranges
```

- **MTU:** the wrapper costs bytes (about 50 for VXLAN). Pod MTU is therefore smaller than the
  node's (for example 1450 vs 1500). A mismatch shows up as "small requests work, large ones
  hang". A known source of odd network bugs.
- **On your lab** the CNI is Calico. Its default mode was not checked, so see the read-only
  commands in §6 to find out whether it wraps packets or routes them.

## 5b. Which IP do I see, and where?

The same request shows a Service IP at one point and a pod IP at another. The rewrite (box 5 in
the diagram) sits between them.

```
   client pod                 node A                          network / node B           server pod
 ┌────────────┐      ┌─────────────────────┐             ┌──────────────────────┐     ┌────────────┐
 │ curl web   │ ───▶ │ kube-proxy rules    │ ──────────▶ │ CNI delivers         │ ──▶ │ nginx      │
 │ dst =      │      │ DNAT:               │             │ dst = 10.244.2.7     │     │ dst = its  │
 │ 10.96.0.50 │      │ 10.96.0.50 → 10.244.2.7           │                      │     │ own pod IP │
 └────────────┘      └─────────────────────┘             └──────────────────────┘     └────────────┘
   sees SERVICE IP      ▲ rewrite happens here               sees POD IP                  sees POD IP
   (tcpdump in the      (conntrack remembers it,             (tcpdump on the node          (tcpdump in the
    client pod,          so the reply is turned back)         after the rewrite)            server pod)
    dig, the app)
```

| Where you look | What you see |
|----------------|--------------|
| inside the client pod: `curl`, `dig`, the app, `tcpdump` | the **Service IP** (the client never sees the pod IP) |
| `dig web.default.svc.cluster.local` answer | the **Service IP** (a headless Service returns pod IPs instead) |
| `dig` line `SERVER: 10.96.0.10#53` | the Service IP of CoreDNS (`kube-dns`) |
| `tcpdump` on the node after the rewrite | the **pod IP** as destination |
| `tcpdump` inside the server pod | its own pod IP as destination, normally the client pod IP as source |
| `kubectl get pods -o wide` | pod IPs |
| `kubectl get svc` | Service IPs |
| `kubectl get endpoints <svc>` | the **pod IPs behind the Service**: where the two sides meet |

Rules of thumb:

1. You asked for a **name or Service** → the client's view is the Service IP.
2. You look at a **pod**, or at traffic **after** the node rewrote it → the pod IP.
3. To test the pod and skip the Service, call the **pod IP** yourself (test B in
   [`notes-dns-bottleneck-real-world.md`](notes-dns-bottleneck-real-world.md)).

Normally the server sees the client **pod** IP as source. With NodePort and the default
`externalTrafficPolicy: Cluster`, the source may be rewritten to a node IP.

## 6. Prove each hop on the lab (read-only, *not run*)

```bash
# the Service, its virtual IP and its real backends
kubectl get svc web -o wide
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl get pods -l app=web -o wide                    # pod IPs must match the endpoints

# DNS gives the Service IP
kubectl run t --image=busybox:1.36 --restart=Never -it --rm -- nslookup web

# on a node: the rules kube-proxy wrote (needs root)
sudo iptables-save -t nat | grep -E 'KUBE-SVC|KUBE-SEP' | grep <pod-ip>

# on a node: how pod ranges are reached (overlay device or routes)
ip route | grep 10.244
ip -brief link | grep -E 'tunl|vxlan|flannel|cali'

# watch the rewrite (if conntrack is installed)
sudo conntrack -L 2>/dev/null | grep 10.96.0.50
```

## 7. Troubleshooting a Service

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| `endpoints` empty | selector does not match pod labels | `k get ep web` ; `k get pods --show-labels` |
| name resolves, connection refused | `targetPort` wrong, or app not listening | `k describe svc web` ; `k logs` |
| works by pod IP, fails by Service IP | kube-proxy rules missing on that node | `k -n kube-system get pods -l k8s-app=kube-proxy` |
| works from one node's pods, not another's | CNI cross-node path broken | pod-to-pod test, CNI pod per node |
| name does not resolve | CoreDNS down or wrong search domain | `k -n kube-system get pods -l k8s-app=kube-dns` |
| NodePort unreachable from outside | firewall, or wrong node IP | `k get nodes -o wide` (which IP?) |
| `ping` of the ClusterIP fails | expected: rules match TCP/UDP only | use `wget`/`curl` |
| large responses hang, small ones work | MTU mismatch in an overlay | compare pod and node MTU |

## 8. Self-test

1. Which component makes `10.96.0.50` reachable, and what does it write on every node?
2. A pod fails its readiness probe. What happens to the Service's EndpointSlice?
3. Why does `ping` to a ClusterIP fail while `wget` works?
4. Where in the diagram does the CNI start working, and what did the packet look like just
   before?
5. What is the difference in the outer packet between an overlay and a routed CNI?

Back to [services & networking notes](notes-services-networking.md) · [INDEX](../../INDEX.md).
