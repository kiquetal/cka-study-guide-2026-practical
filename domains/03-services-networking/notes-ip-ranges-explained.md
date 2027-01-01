# IP ranges made simple: node, pod, Service, and why you need them

🎯 **Exam scope:** Services & Networking (20%) and Troubleshooting (30%). Status: from the docs,
**not run on the lab** (VMs off). Output samples marked *illustrative* are not from your cluster.

---

## 1. Why you need this (three real reasons)

1. **Exam tasks ask for it.** Typical wording: "find the Service CIDR / Pod CIDR of the
   cluster and write it to a file." You must know *which* file or command shows each one.
2. **Reading output.** `kubectl get pods -o wide` shows pod IPs. `kubectl get svc` shows Service IPs.
   `kubectl get nodes -o wide` shows node IPs. Mixing them up leads to wrong fixes.
3. **Troubleshooting.** Overlapping ranges, a CNI pool that does not match the pod range, or a
   Service that cannot get an IP are all "which range is this?" problems.

If you remember one sentence: **a pod IP is a real address, a Service IP is a promise, a node IP
is a machine.**

## 2. Three ranges, three jobs

![node, pod and Service ranges](diagrams/03-ip-ranges.png)

*Editable source: `diagrams/03-ip-ranges.drawio`. Addresses are examples from the lab's ranges, not read from your cluster.*

```
  NODE range    192.168.56.0/24     "where the machines live"
  ──────────    cp .10  worker1 .11  worker2 .12
                real network cards. The only range the physical/virtual network understands.

  POD range     10.244.0.0/16       "one real address per pod"
  ─────────     handed out by the CNI plugin (Calico)
                cut into slices, one slice per node (see §3)

  SERVICE range 10.96.0.0/12        "one stable, VIRTUAL address per Service"
  ────────────  handed out by the API server
                nobody owns these addresses. kube-proxy rewrites them to a pod address
```

| | Node IP | Pod IP | Service IP |
|---|---------|--------|------------|
| Example | `192.168.56.11` | `10.244.2.7` | `10.96.0.50` |
| Real interface? | yes | yes (inside the pod) | **no** |
| Changes when... | rarely | the pod is replaced | never (for the life of the Service) |
| Shown by | `get nodes -o wide` | `get pods -o wide` | `get svc` |
| Made to work by | the VM network | CNI plugin | kube-proxy |
| Set by | Vagrantfile | `kubeadm init --pod-network-cidr` | `--service-cidr` / `--service-cluster-ip-range` |

## 3. The "portion": how the pod range is sliced

The pod range is one big pool. Each node is given its own **slice** of it so two nodes never
hand out the same address:

```
  POD range 10.244.0.0/16   (65,536 addresses)
  ┌──────────────────────────────────────────────────────────────┐
  │ 10.244.0.0/24 │ 10.244.1.0/24 │ 10.244.2.0/24 │ 10.244.3.0/24 │ ...
  │   cp           │   worker1      │   worker2      │   (spare)     │
  └──────────────────────────────────────────────────────────────┘
        each /24 = 256 addresses for that node's pods

  pod on worker2 gets   10.244.2.7     ← "2" tells you which node's slice it came from
```

- That is why the diagram can say "`10.244.2.0/24` is on another node": the **route** to that
  slice points at node B. It is how node A knows where to send a packet (see
  [`notes-cni-and-pod-networking.md`](notes-cni-and-pod-networking.md)).
- A `/24` slice is plenty: a node runs at most 110 pods by default.
- CNI plugins differ in the slice size. Some use node `podCIDR` values (often `/24`); Calico
  uses its own smaller blocks. Look at yours:

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR   # not run
kubectl get pods -A -o wide                                                     # see the IPs
```

The Service range is **not** sliced per node. It is one pool shared by the whole cluster, and
every node has the same rules.

### Quick CIDR arithmetic

| Mask | Addresses | Used for |
|------|-----------|----------|
| `/12` | 1,048,576 | the default Service range `10.96.0.0/12` |
| `/16` | 65,536 | the pod range `10.244.0.0/16` |
| `/24` | 256 | one node's slice of pods |

Smaller number after the slash = bigger block.

## 4. The Service range is also an API object (since v1.33)

```
  OLD (before 1.33)                       NEW (1.33+)
  range = a flag on the API server        range = a flag AND an object you can read
  --service-cluster-ip-range=10.96.0.0/12  kubectl get servicecidr
  change it = edit file + restart          add another range = create an object, no restart
```

```bash
kubectl get servicecidr            # NAME kubernetes   CIDRS 10.96.0.0/12     (illustrative)
kubectl get ipaddresses            # one IPAddress object per ClusterIP in use  (illustrative)
```

Two objects, easy to mix up:

```
  ServiceCIDR  "kubernetes"   = the RANGE      10.96.0.0/12          (kubectl get servicecidr)
  Service      "kubernetes"   = the Service    ClusterIP 10.96.0.1   (kubectl get svc kubernetes)
                                  └ the first IP of the range, points at the API server
  IPAddress    "10.96.0.1"    = a record saying this IP is taken      (kubectl get ipaddresses)
```

The name `kubernetes` is only the default. The API server creates the default ServiceCIDR from its
`--service-cluster-ip-range` flag when it first starts.

Add a second range while the cluster runs (shape from the API docs, not run):

```yaml
apiVersion: networking.k8s.io/v1
kind: ServiceCIDR
metadata:
  name: extra-range
spec:
  cidrs:
  - 10.100.0.0/24          # must not overlap the existing range, the pod range, or the nodes
```

Use it when the cluster runs out of Service IPs. Unlikely on the exam. Know it exists.

## 5. Where to find each one (the exam lookup card)

```
  Service CIDR   kubectl get servicecidr
                 sudo grep service-cluster-ip-range /etc/kubernetes/manifests/kube-apiserver.yaml
  Pod CIDR       sudo grep cluster-cidr /etc/kubernetes/manifests/kube-controller-manager.yaml
                 kubectl get nodes -o custom-columns=NAME:.metadata.name,POD-CIDR:.spec.podCIDR
                 kubectl cluster-info dump | grep -m1 -E 'cluster-cidr'
  Node IPs       kubectl get nodes -o wide            (INTERNAL-IP column)
  CNI pool       the CNI's own object, e.g. Calico IPPool
  One Service    kubectl get svc <name>                (CLUSTER-IP column)
  One pod        kubectl get pod <name> -o wide        (IP column)
```

## 6. Self-test

1. Which of the three ranges has addresses that no network card owns?
2. A pod has IP `10.244.2.7`. Roughly which node is it on, and why?
3. Which command shows the Service range as an API object?
4. `kubectl get svc kubernetes` shows `10.96.0.1`. What is that, and what is behind it?
5. Can the Service range and the pod range be the same block? Why not?

Back to [services & networking notes](notes-services-networking.md) ·
[Service IP deep dive](notes-service-ip-kube-proxy-overlay.md) · [INDEX](../../INDEX.md).
