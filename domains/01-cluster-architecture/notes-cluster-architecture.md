# Cluster Architecture — study notes (first principles)

🎯 **Exam scope:** Cluster Architecture, Installation & Configuration — **25%**.
Covers how the cluster is wired, RBAC, etcd backup/restore, kubeadm upgrades,
and kubeconfig/context management.

> Hands-on belongs on the kubeadm VM cluster
> ([`../../environment/vagrant-kubeadm/`](../../environment/vagrant-kubeadm/)).
> See [Lab 00 — first cluster bring-up](labs/00-first-cluster-bringup.md).

---

## 0. The pieces (first principles)

```
   CONTROL PLANE (node: cp)                     WORKER NODES
   ┌────────────────────────────┐              ┌───────────────────┐
   │  kube-apiserver  ← the only │◀──────────── │  kubelet          │
   │     thing that writes etcd  │              │  kube-proxy       │
   │  etcd  (key-value store =   │              │  container runtime│
   │     the cluster's truth)    │              │  (containerd)     │
   │  kube-scheduler (picks node)│              │  your Pods        │
   │  kube-controller-manager    │              └───────────────────┘
   │     (reconciles desired/real)│
   └────────────────────────────┘

   Everything talks THROUGH the apiserver. etcd is the source of truth.
   Control-plane components run as STATIC PODS (/etc/kubernetes/manifests/).
```

- **apiserver** — front door; validates + persists everything to etcd.
- **etcd** — the database. Back this up and you can restore the whole cluster.
- **scheduler** — assigns Pending pods to nodes (FILTER/SCORE/BIND).
- **controller-manager** — loops reconciling desired state → actual state.
- **kubelet** — on every node; runs containers, reports status.
- **kube-proxy** — programs iptables/ipvs for Service networking.

---

## 1. kubeadm lifecycle

```bash
kubeadm init --pod-network-cidr=10.244.0.0/16   # bootstrap control plane
# → writes certs, static-pod manifests, admin.conf, prints a join command
kubeadm token create --print-join-command        # regenerate join (tokens last 24h)
kubeadm join <cp-ip>:6443 --token ... --discovery-token-ca-cert-hash sha256:...
kubeadm reset -f                                  # tear a node back down
```

After init, set up kubeconfig for your user:
```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
Then install a CNI (the node stays `NotReady` until you do).

---

## 2. RBAC — who can do what

![RBAC](diagrams/02-rbac.png)

```
   SUBJECT (user / group / serviceaccount)
        │  bound by
        ▼
   RoleBinding ─────▶ Role          (namespaced permissions)
   ClusterRoleBinding ▶ ClusterRole (cluster-wide permissions)

   Role/ClusterRole = a set of allowed verbs on resources (what)
   *Binding         = attaches that set to a subject (who)
```

```bash
# a Role: allow get/list/watch pods in namespace dev
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
# bind it to user "jane"
kubectl create rolebinding jane-pods --role=pod-reader --user=jane -n dev

# cluster-wide equivalents
kubectl create clusterrole node-reader --verb=get,list --resource=nodes
kubectl create clusterrolebinding jane-nodes --clusterrole=node-reader --user=jane

# test effective permissions
kubectl auth can-i list pods -n dev --as=jane
```

- **Role + RoleBinding** = permissions in ONE namespace.
- **ClusterRole + ClusterRoleBinding** = cluster-wide (or non-namespaced resources
  like nodes, PVs).
- A **ClusterRole** can also be referenced by a **RoleBinding** to grant its verbs
  in just one namespace.

---

## 3. etcd backup & restore 🎯 (high-value exam task)

etcd holds the entire cluster state. Snapshot it, and you can restore.

![etcd backup and restore](diagrams/01-etcd-backup-restore.png)

Done live in [Lab 02](labs/02-etcd-backup-restore.md). Since etcd 3.5, `snapshot status`
and `snapshot restore` belong to **`etcdutl`** (file only, no certs). In etcd 3.7 they
are gone from `etcdctl`, which keeps `snapshot save`. `ETCDCTL_API=3` is the default
since 3.4, and 3.7 warns that the variable is unrecognized.

```bash
# SAVE a snapshot (run on the control-plane; certs live in /etc/kubernetes/pki/etcd)
etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# verify (etcdutl reads the file; no endpoint, no certs)
etcdutl snapshot status /tmp/etcd-backup.db --write-out=table

# RESTORE to a new data dir (always give --data-dir, else it writes to the current folder)
etcdutl snapshot restore /tmp/etcd-backup.db --data-dir=/var/lib/etcd-restore
```
To use the restored data: edit `/etc/kubernetes/manifests/etcd.yaml` so the `etcd-data`
`hostPath` points at `/var/lib/etcd-restore`. Leave `--data-dir` and `mountPath` at
`/var/lib/etcd` (paths inside the container). The kubelet restarts etcd on the restored
data. Then **restart the API server** (move its manifest out and back), otherwise its
cache can still list objects that the restore removed.

> Know where the certs are (`/etc/kubernetes/pki/etcd/`) and the endpoint
> (`https://127.0.0.1:2379`) cold — the exam gives you a broken cluster and a
> snapshot file.

---

## 4. kubeadm upgrade workflow

Upgrade order: **control plane first, then workers**, one minor version at a time.

```bash
# on control plane:
apt-mark unhold kubeadm && apt-get update && apt-get install -y kubeadm=1.37.4-*   # bump kubeadm first
kubeadm upgrade plan                                      # see what's available
kubeadm upgrade apply v1.37.4                             # upgrade control plane
# then kubelet+kubectl on the node:
apt-mark unhold kubelet kubectl && apt-get install -y kubelet=1.37.4-* kubectl=1.37.4-*
apt-mark hold kubeadm kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet

# on each worker (drain first from control plane):
kubectl drain <worker> --ignore-daemonsets
# on the worker: bump kubeadm, `kubeadm upgrade node`, bump kubelet, restart
kubectl uncordon <worker>
```

> **Why `apt-mark`?** kubeadm installs hold the kube packages (`apt-mark showhold`) so a
> plain `apt-get upgrade` can't move them out of order. A held package refuses a new
> version: `E: Held packages were changed and -y was used without
> --allow-change-held-packages`. So: `unhold` → install the exact version → `hold`
> again, one package at a time, as on the kubernetes.io upgrade page.

---

## 5. kubeconfig & contexts

```
   kubeconfig = clusters + users + contexts
   context = (cluster + user + namespace) triple you're "pointed at"
```
```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <name>            # switch cluster/user
kubectl config set-context --current --namespace=dev   # change default ns
```
`KUBECONFIG` env var can point at (or merge) multiple config files.

---

## 6. Exam-speed checklist

```
 add a node              → kubeadm token create --print-join-command → kubeadm join
 back up cluster         → etcdctl snapshot save (API=3, etcd certs, :2379)
 restore cluster         → etcdutl snapshot restore → etcd.yaml hostPath → restart apiserver
 grant permissions       → Role/ClusterRole + *Binding ; test with auth can-i
 upgrade                 → kubeadm first, control plane before workers, drain workers
 switch cluster/ns       → kubectl config use-context / set-context --current -n
```

---

## 7. What's new in v1.37 ("Garhwal") — cluster-admin impact

Mostly matters for **upgrades** (this domain) and troubleshooting after one.

- **SELinux mount is GA / default on (action required)** — on SELinux-enabled
  clusters this changes volume labeling and can **break existing workloads**. Read
  the k8s SELinux-volume-labeling blog before upgrading; clusters without SELinux
  are unaffected.
- **kube-proxy IPVS mode deprecated** — `kubeadm` now warns when IPVS is used.
  Recommended mode on newer kernels is **nftables** (GA since v1.33); iptables still
  default/supported on older kernels.
- **`scheduling.k8s.io/v1alpha2` removed** — delete any `v1alpha2` workload-scheduling
  objects from the API server **before** upgrading, or the upgrade trips on them.
- **Legacy cAdvisor flags/metrics removed** — the kubelet **fails to start** if an
  old cAdvisor flag is set (only `--housekeeping-interval` kept). Some metric series
  (`container_tasks_state`, `container_cpu_load_average_10s`) are gone — check
  dashboards. (Cross-ref: Troubleshooting "node NotReady / kubelet won't start".)
- **Metrics API (`metrics.k8s.io`)** — underpins `kubectl top` / metrics-server. The metrics-server
  chart 3.14.0 (app 0.9.0) still registers the APIService **`v1beta1.metrics.k8s.io`**, so the version
  you see in a cluster is `v1beta1`. An earlier version of this note said "reached v1"; that is not
  supported by the metrics-server chart or README. Check yours: `kubectl get apiservice v1beta1.metrics.k8s.io`.
- **Node declared features (GA)** — during a mixed-version upgrade, the scheduler
  only places feature-using Pods on nodes that advertise support (fewer
  "scheduled but failing" surprises).

Back to [domain index](README.md) · [repo index](../../README.md).
