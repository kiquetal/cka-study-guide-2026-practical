# Domain 03 — Services & Networking (20%)

🎯 Source: [CNCF CKA Curriculum](https://github.com/cncf/curriculum). Objectives verified verbatim against the official **CKA Curriculum v1.37** (2026-10-27).

## Exam objectives (official competencies)

- [ ] Understand connectivity between Pods
- [ ] Define and enforce Network Policies
- [ ] Use ClusterIP, NodePort, LoadBalancer service types and endpoints
- [ ] Use the Gateway API to manage Ingress traffic
- [ ] Know how to use Ingress controllers and Ingress resources
- [ ] Understand and use CoreDNS

> **Note (2025 overhaul):** the **Gateway API** is now an explicit competency
> alongside Ingress. Know the `GatewayClass → Gateway → HTTPRoute` split.

## Objective → docs

Where each official objective is covered. § = section number inside the note.

| Objective | Covered in |
|-----------|------------|
| Understand connectivity between Pods | [`notes-services-networking.md`](notes-services-networking.md) §0 · [`../../environment/notes-libvirt-nat-and-node-ips.md`](../../environment/notes-libvirt-nat-and-node-ips.md) (pod/service CIDRs) |
| Define and enforce Network Policies | [`notes-services-networking.md`](notes-services-networking.md) §3 |
| Use ClusterIP, NodePort, LoadBalancer service types and endpoints | [`notes-services-networking.md`](notes-services-networking.md) §0, §1 |
| Use the Gateway API to manage Ingress traffic | [`notes-services-networking.md`](notes-services-networking.md) §2 |
| Know how to use Ingress controllers and Ingress resources | [`notes-services-networking.md`](notes-services-networking.md) §2 |
| Understand and use CoreDNS | [`notes-services-networking.md`](notes-services-networking.md) §4 ([diagram](diagrams/01-dns-search-coredns.png)) · 🧪 [`../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md`](../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md) |

## When to read what (networking)

Read in this order the first time: **1 → 2 → 3 → 4**. After that, jump by the situation.

| Situation or question | Read | Kind | Exam? |
|-----------------------|------|------|-------|
| 1. "What are the node, pod and Service ranges? What is the ServiceCIDR?" | [`notes-ip-ranges-explained.md`](notes-ip-ranges-explained.md) (start here) | concept + lookup card | 🎯 |
| 2. "How does a Service IP reach a pod? Which IP do I see where?" | [`notes-service-ip-kube-proxy-overlay.md`](notes-service-ip-kube-proxy-overlay.md) | concept + troubleshooting table | 🎯 (the rest 🚀) |
| 3. "How do pods on different nodes talk? Flannel vs Calico? Node NotReady, no CNI?" | [`notes-cni-and-pod-networking.md`](notes-cni-and-pod-networking.md) | concept + kind lab | 🎯 NetworkPolicy/CNI choice, 🚀 the rest |
| 4. "Service types, Ingress, Gateway API, NetworkPolicy, CoreDNS basics" | [`notes-services-networking.md`](notes-services-networking.md) | the main exam note | 🎯 |
| Service has **no endpoints** / selector mismatch | `notes-services-networking.md` §0 · [`../05-troubleshooting/tasks/03-service-selector-mismatch.md`](../05-troubleshooting/tasks/03-service-selector-mismatch.md) | drill | 🎯 |
| A name **does not resolve** (CoreDNS broken or misconfigured) | `notes-services-networking.md` §4 · [`../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md`](../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md) | drill | 🎯 |
| Pod names resolve oddly: `10-244-2-7.ns.pod.cluster.local`, **`pods insecure`/`verified`/`disabled`** | [`notes-coredns-pod-records.md`](notes-coredns-pod-records.md) | concept + lab plan | 🎯 the Corefile, 🚀 the detail |
| DNS is **slow or intermittent**: is CoreDNS the bottleneck? | [`notes-dns-bottleneck-real-world.md`](notes-dns-bottleneck-real-world.md) | real-world scenarios + lab plan | 🚀 |
| I need to **test the network from inside the cluster** | [`notes-netshoot.md`](notes-netshoot.md) | tool tutorial (busybox fallback) | 🎯 the ladder, 🚀 netshoot |
| Why the lab has **two IPs per node**, which one to join with | [`../../environment/notes-libvirt-nat-and-node-ips.md`](../../environment/notes-libvirt-nat-and-node-ips.md) | lab-specific | 🎯 join IP |

Diagrams: [`diagrams/`](diagrams/) (`01` DNS search list, `01` CNI pod-to-pod, `02` Service to
pod, `03` the three ranges, `04` CoreDNS and the API server).

## Study material here

- 📖 [`notes-services-networking.md`](notes-services-networking.md) — why Services
  exist, Service types, Ingress vs Gateway API, NetworkPolicy, CoreDNS.
- 🧪 Planned labs (on [`../../environment/kind/`](../../environment/kind/) or the
  kubeadm cluster): Service types, endpoints debugging, Ingress vs Gateway API,
  NetworkPolicy allow/deny, CoreDNS resolution.

## Recommended labs

Mostly fast on **kind**; CoreDNS/CNI realism on the kubeadm cluster.

| # | Lab | Objective practiced | Environment |
|---|-----|---------------------|-------------|
| 1 | Expose a Deployment as ClusterIP, then NodePort; curl it; inspect `endpoints` | Service types and endpoints | kind |
| 2 | Break a Service by mislabeling its selector; find the empty `endpoints` and fix | Connectivity between Pods | kind |
| 3 | Install an Ingress controller; route `/app` to a Service via an Ingress resource | Ingress controllers/resources | kind |
| 4 | Install Gateway API CRDs; create `GatewayClass → Gateway → HTTPRoute` to a Service | Use the Gateway API | kind |
| 5 | Default-deny ingress in a namespace, then allow only `app=api → app=web` | Define/enforce Network Policies | kind (Calico) |
| 6 | From a throwaway pod, resolve `<svc>.<ns>.svc.cluster.local`; break/restore CoreDNS | Understand and use CoreDNS | kind or kubeadm |

> NetworkPolicy labs need an **enforcing CNI** (Calico). kind's default CNI does
> not enforce policies — use the kubeadm cluster or a Calico-enabled kind config.

Back to [repo index](../../README.md).
