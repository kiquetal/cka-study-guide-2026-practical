# Services & Networking — study notes (first principles)

🎯 **Exam scope:** Services & Networking — **20%**. The 2025 overhaul adds
emphasis on the **Gateway API** (newer than Ingress). Also: Service types,
NetworkPolicy, and CoreDNS.

> App-layer networking is fine to practice on [`kind`](../../environment/kind/)
> (fast); cluster-level DNS/CNI realism on the kubeadm VMs.

---

## 0. First principles: why Services exist

Pods are mortal — they get new IPs on every restart. You can't point clients at a
pod IP. A **Service** is a *stable name + virtual IP* in front of a set of pods,
selected by labels. kube-proxy programs the dataplane (iptables/ipvs) to load
balance to the current pod IPs.

```
   client ──▶ Service (stable ClusterIP) ──▶ Endpoints ──▶ Pod IPs (ephemeral)
                         │                        ▲
                     selector: app=web ───────────┘
                     (pods whose labels match become endpoints)
```

> 🎯 **#1 networking bug on the exam:** Service has **no Endpoints** because its
> `selector` doesn't match the pods' labels. Always check `kubectl get endpoints`.

### 0b. The address ranges: who sets them, who makes them work

```
   Node IP      192.168.56.x   the VM network
   Pod IP       10.244.x.x     from the pod range; the CNI plugin makes it reachable
   Service IP   10.96.x.x      from the service range; kube-proxy rewrites it to a pod IP
   DNS name     web.default.svc.cluster.local   CoreDNS answers with the Service IP
```

| Range | Default (kubeadm) | Where it is set | Find it |
|-------|-------------------|-----------------|---------|
| Service (ClusterIP) range | `10.96.0.0/12` | `kube-apiserver --service-cluster-ip-range`; at init `--service-cidr` | `kubectl get servicecidr` (1.33+) or `sudo grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml` |
| Pod range | you choose | `kubeadm init --pod-network-cidr`; the CNI pool must match | `kubectl cluster-info dump \| grep -m1 cluster-cidr` |

The two ranges must not overlap each other or the node network. A Service IP is virtual (no
interface owns it), so `ping <ClusterIP>` fails while `wget` works. Not run on the lab yet.

📎 **Deep dives (each with a diagram):**
[IP ranges made simple](notes-ip-ranges-explained.md) (start here: node vs pod vs Service range, ServiceCIDR, where to look each one up) ·
[CNI and pod networking](notes-cni-and-pod-networking.md) (how pod packets cross nodes, Flannel vs Calico) ·
[Service IPs, kube-proxy and overlays](notes-service-ip-kube-proxy-overlay.md) (how a Service IP becomes a pod IP, ranges, Service troubleshooting) ·
[netshoot, the debug toolbox pod](notes-netshoot.md) (test ladder: DNS, Service, pod IP, other node) ·
[node IPs and libvirt NAT](../../environment/notes-libvirt-nat-and-node-ips.md) (why the lab has two NICs)

---

## 1. Service types

```
   ClusterIP   (default) → reachable only INSIDE the cluster
   NodePort              → opens a port on EVERY node (30000-32767) → ClusterIP
   LoadBalancer          → cloud LB → NodePort → ClusterIP (needs cloud/MetalLB)
   ExternalName          → CNAME to an external DNS name (no proxying)

   LoadBalancer ⊃ NodePort ⊃ ClusterIP   (each builds on the previous)
```

Imperative creation (exam speed):
```bash
kubectl expose deployment web --port=80 --target-port=8080            # ClusterIP
kubectl expose deployment web --port=80 --type=NodePort               # NodePort
kubectl create service clusterip web --tcp=80:8080                    # alt form
```

---

## 2. Ingress vs Gateway API

Both do **L7 (HTTP) routing** from outside into Services. Gateway API is the
newer, more expressive successor (role-oriented, extensible).

```
   INGRESS (older)
   client ─▶ Ingress Controller ─▶ Ingress rules ─▶ Service ─▶ Pods
             (nginx/traefik)        host/path → svc

   GATEWAY API (2025 emphasis)
   client ─▶ GatewayClass ─▶ Gateway ─▶ HTTPRoute ─▶ Service ─▶ Pods
             (who implements) (listener) (routing rules)
```

**Gateway API objects (know the split of responsibilities):**

| Object | Who owns it | Role |
|--------|-------------|------|
| `GatewayClass` | infra provider | which controller implements gateways |
| `Gateway` | cluster operator | listeners (ports/protocols/hostnames) |
| `HTTPRoute` | app developer | host/path → backend Service rules |

Minimal HTTPRoute:
```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: web-route
spec:
  parentRefs:
  - name: my-gateway          # the Gateway this route attaches to
  rules:
  - matches:
    - path: { type: PathPrefix, value: /app }
    backendRefs:
    - name: web               # target Service
      port: 80
```

> Why it replaced Ingress on the exam radar: Ingress crammed everything into one
> object + annotations. Gateway API splits infra/operator/developer concerns into
> separate resources, and is extensible (TCPRoute, GRPCRoute, etc.).

---

## 3. NetworkPolicy — firewall for pods

By default, **all pods can talk to all pods**. A NetworkPolicy restricts that.
Policies are *additive allow-lists*: once any policy selects a pod, everything not
explicitly allowed is denied (for the selected direction).

> ⚠️ **Trap on a Calico cluster: two kinds named `networkpolicies`.** Real output from the lab's
> `kubectl api-resources`:
> ```
> networkpolicies            crd.projectcalico.org/v1   true   NetworkPolicy   ← Calico's own kind
> networkpolicies  netpol    networking.k8s.io/v1       true   NetworkPolicy   ← the Kubernetes one
> ```
> Use the short name `kubectl get netpol`, or the full `kubectl get networkpolicies.networking.k8s.io`,
> so you are sure you are reading the Kubernetes objects. In a Role, the group is `networking.k8s.io`.

```
   No policy          → all ingress + egress allowed (default-allow)
   Policy selects pod → only explicitly-allowed traffic; rest DENIED
```

Default-deny all ingress in a namespace:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: dev
spec:
  podSelector: {}            # all pods in ns
  policyTypes: ["Ingress"]   # no ingress rules = deny all ingress
```

Allow ingress to `app=web` only from `app=api`:
```yaml
spec:
  podSelector:
    matchLabels: { app: web }
  policyTypes: ["Ingress"]
  ingress:
  - from:
    - podSelector:
        matchLabels: { app: api }
```

> ⚠️ NetworkPolicy needs a CNI that enforces it (Calico does; some don't). On a
> non-enforcing CNI the policy is accepted but does nothing.

---

## 4. CoreDNS — in-cluster DNS

![CoreDNS setup and the API server](diagrams/04-coredns-and-apiserver.png)

*Numbers 1-6 follow one lookup of `web`. Editable source: `diagrams/04-coredns-and-apiserver.drawio`. See also the search-list diagram below.*

Every Service gets a DNS name. Pods resolve names via CoreDNS (runs in
`kube-system`).

```
   <service>.<namespace>.svc.cluster.local   → Service ClusterIP

   web.dev.svc.cluster.local
   └service └ns  └fixed suffix
```
```bash
# test DNS from a throwaway pod:
kubectl run t --image=busybox --rm -it --restart=Never -- nslookup web.dev
kubectl get pods -n kube-system -l k8s-app=kube-dns    # CoreDNS healthy?
```
CoreDNS down → every in-cluster name fails. Classic cascading symptom.

Pod names (`10-244-2-7.ns.pod.cluster.local`) and the `pods insecure/verified/disabled` setting:
[CoreDNS pod records](notes-coredns-pod-records.md).

Slow or intermittent DNS, not just broken? See
[DNS in the real world](notes-dns-bottleneck-real-world.md): A-vs-B test, `ndots`, upstream, load.

### How a short name like `web` gets resolved

![DNS search list and CoreDNS](diagrams/01-dns-search-coredns.png)

*Commands numbered 1–6 like the boxes: [just below](#dns-lookup-commands). Seen live in
[task 09](../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md).*

<a id="dns-lookup-commands"></a>
```bash
# 1. the app asks for a short name
kubectl -n dns-lab run t --image=busybox:1.28 --rm -it --restart=Never -- nslookup web
# 2. what the pod's resolver will use (written by the kubelet)
kubectl -n dns-lab run t --image=busybox:1.28 --rm -it --restart=Never -- cat /etc/resolv.conf
# 3. skip the search list: ask for the FQDN (trailing dot = absolute)
kubectl -n dns-lab run t --image=busybox:1.28 --rm -it --restart=Never -- nslookup web.dns-lab.svc.cluster.local.
# 4. the DNS Service and its pods
kubectl -n kube-system get svc kube-dns
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
# 5. the Corefile (a ConfigMap, not a static pod manifest)
kubectl -n kube-system get cm coredns -o yaml
# 6. the domain the kubelet hands to pods; must match the Corefile's `kubernetes` line
sudo grep -A1 clusterDNS /var/lib/kubelet/config.yaml; sudo grep clusterDomain /var/lib/kubelet/config.yaml
```

- `ndots:5`: a name with fewer than 5 dots is tried with each `search` domain first.
  `web` → `web.dns-lab.svc.cluster.local` → `web.svc.cluster.local` → `web.cluster.local` → `web`.
- When every try fails, busybox only prints the name you typed (`can't resolve 'web'`).
- CoreDNS answers only for the zone on its `kubernetes` line. Anything else goes to
  `forward . /etc/resolv.conf` (the node's resolvers), which returns NXDOMAIN for
  cluster names.

---

## 5. Exam-speed checklist

```
 expose a deployment       → kubectl expose deploy web --port=80 [--type=NodePort]
 service has no endpoints  → selector vs pod labels (kubectl get endpoints)
 external HTTP routing     → Ingress OR Gateway API (GatewayClass→Gateway→HTTPRoute)
 restrict pod traffic      → NetworkPolicy (needs enforcing CNI like Calico)
 DNS name of a service     → <svc>.<ns>.svc.cluster.local
 DNS broken                → check CoreDNS pods in kube-system
```

---

## 6. What's new in v1.37 ("Garhwal") — networking impact

- **kube-proxy IPVS mode deprecated** — `kubeadm` now emits a warning when IPVS is
  configured. On newer kernels the recommended dataplane is **nftables** (GA since
  v1.33); **iptables** remains the default and is still supported on older kernels.
  If you see an IPVS deprecation warning during an upgrade, it's expected — plan a
  move to nftables, but nothing breaks immediately.

Back to [domain index](README.md) · [repo index](../../README.md).
