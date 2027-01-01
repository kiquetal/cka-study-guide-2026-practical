# Running Notes

> Free-form. Write whatever helps. Date your entries. Newest at the top is fine.

---

## 2027-01-01 — Crowell ch.5 (running applications, deployment strategies)

- a Deployment update makes a new ReplicaSet. **Strategy** decides how old and new
  overlap: `Recreate` (stop all, then start: downtime), `RollingUpdate` (default: gradual).
- `maxSurge` = extra pods allowed above `replicas` (rounds up). `maxUnavailable` = pods
  allowed below (rounds down). Defaults 25% / 25%. Both `0` is rejected.
  `maxSurge: 1, maxUnavailable: 0` = never lose capacity, needs one pod of headroom.
- blue/green and canary are not strategy types. They are two Deployments plus a Service:
  blue/green flips the Service selector, canary shares one selector and the ratio is the
  replica counts.
- `kubectl annotate deploy/web kubernetes.io/change-cause="..."` before `set image` fills
  the `CHANGE-CAUSE` column in `rollout history`.
- status: checked against the official Deployment docs only. **Not run on the lab** (VMs
  were off). Run the commands and update the note.

📎 **formalized in:**
[`domains/02-workloads-scheduling/strategies/`](../domains/02-workloads-scheduling/strategies/README.md) (4 ASCII files + `yaml/`) ·
[`exam-prep/memory-muscle.md`](../exam-prep/memory-muscle.md) (Deployments section)

- ch.5 also: **metrics-server**. `kubectl top` and the HPA need it. On kubeadm it stays
  not-Ready with `x509 ... doesn't contain any IP SANs` because the kubelet cert is
  self-signed. Lab fix: add `--kubelet-insecure-tls` to the metrics-server container args
  (JSON patch, `args/-`). Not for production.

📎 **also formalized in:**
[`notes-troubleshooting.md` §6b](../domains/05-troubleshooting/notes-troubleshooting.md) ·
[`exam-prep/memory-muscle.md`](../exam-prep/memory-muscle.md) (Metrics section)

---

## 2026-12-22 — Crowell ch.3 (Identity and access management)

- a **Role** only DEFINES permissions (verbs on resources). It gives nothing to anyone by itself.
- the **RoleBinding** is what GRANTS them: it attaches the Role to a user / group / ServiceAccount.
  Role = WHAT, RoleBinding = WHO. No binding → no access.

### API groups: where "core" is

Every resource belongs to an API group. The group is the part before `/` in `apiVersion`.
The **core** group has NO name: `apiVersion: v1` means "core group, version v1".

```
  apiVersion:   apps/v1                      v1
                └─┬─┘└┬┘                     └┬┘
               group version          (no group = CORE) version

  ┌──────────── apps group ────────────┐   ┌──────────── core group "" ─────────┐
  │ apiVersion: apps/v1                 │   │ apiVersion: v1                     │
  │   Deployment                        │   │   Pod                              │
  │   ReplicaSet   ── creates ─────────────────▶ Pod                             │
  │   StatefulSet, DaemonSet            │   │   Service, ConfigMap, Secret       │
  │                                     │   │   Namespace, Node, PVC, SA         │
  │ REST: /apis/apps/v1/...             │   │ REST: /api/v1/...   (no "s", no group)
  │ in a Role:  apiGroups: ["apps"]     │   │ in a Role:  apiGroups: [""]        │
  └─────────────────────────────────────┘   └────────────────────────────────────┘
```

So a ReplicaSet (apps) and the Pods it creates (core) are in DIFFERENT groups.
A Role that should cover both needs two rules:

```yaml
apiVersion: rbac.authorization.k8s.io/v1      # RBAC objects have their own group too
kind: Role
metadata:
  name: rs-and-pods
  namespace: dev
rules:
- apiGroups: ["apps"]                         # ReplicaSet → apiVersion: apps/v1
  resources: ["replicasets"]
  verbs: ["get", "list", "watch", "create"]
- apiGroups: [""]                             # Pod → apiVersion: v1 = core = ""
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding                             # ← this is what actually grants it
metadata:
  name: jane-rs-and-pods
  namespace: dev
subjects:
- kind: User
  name: jane
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: rs-and-pods
  apiGroup: rbac.authorization.k8s.io
```

- gotcha: `apiGroups: ["core"]` is WRONG. The core group is the empty string `""`.
- gotcha: put `replicasets` under `[""]` → never matches, jane gets `Forbidden`.
- find the group of any resource: `kubectl api-resources | grep -E 'NAME|replicasets|pods'`
  (APIVERSION column: `apps/v1` vs `v1`).
- imperative is faster and picks the group for you:
  `kubectl create role rs-and-pods --verb=get,list,watch --resource=replicasets.apps,pods -n dev`
- verify: `kubectl auth can-i list replicasets.apps --as=jane -n dev` → yes;
  `kubectl auth can-i delete pods --as=jane -n dev` → no.

### Creating a user: the 7 steps (Crowell fig. 3.12), with the commands

![Create a user](../domains/01-cluster-architecture/diagrams/03-user-csr.png)

*Commands for each box: just below, numbered `# 1.` to `# 7.` like the boxes.*

```
 private key → CSR file → k8s CSR object → approve → extract cert → kubeconfig → act as user
```

```bash
# run on: cp
# 1. generate a private key
openssl genrsa -out jane.key 2048

# 2. create the CSR file  (CN = username, O = group)
openssl req -new -key jane.key -subj "/CN=jane/O=dev" -out jane.csr

# 3. create the Kubernetes CSR object
cat <<EOF2 | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: $(base64 -w0 < jane.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF2
kubectl get csr jane                      # CONDITION: Pending

# 4. approve the request
kubectl certificate approve jane          # CONDITION: Approved,Issued

# 5. extract the signed certificate
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
openssl x509 -in jane.crt -noout -subject -dates     # check CN/O and expiry

# 6. add jane to a kubeconfig (a separate file, so the admin config stays untouched)
kubectl config set-credentials jane --client-certificate=jane.crt \
  --client-key=jane.key --embed-certs=true --kubeconfig=jane.kubeconfig
kubectl config set-cluster kubernetes --server=https://192.168.56.10:6443 \
  --certificate-authority=/etc/kubernetes/pki/ca.crt --embed-certs=true \
  --kubeconfig=jane.kubeconfig
kubectl config set-context jane@kubernetes --cluster=kubernetes --user=jane \
  --kubeconfig=jane.kubeconfig
kubectl config use-context jane@kubernetes --kubeconfig=jane.kubeconfig

# 7. assume the user
kubectl --kubeconfig=jane.kubeconfig get pods      # Forbidden until a RoleBinding exists
kubectl auth can-i list pods --as=jane -n dev      # same check, from the admin side
```

### What happens inside the cluster when you approve a CSR

```
  YOU (on cp)                 API SERVER + etcd              kube-controller-manager
  ───────────                 ─────────────────              (CSR signing controller)
  jane.key  (never leaves     │                              │
  jane.csr   your machine)    │                              │
     │                        │                              │
     │ 1. kubectl apply CSR   │                              │
     ├───────────────────────▶│ CSR object "jane" stored     │
     │                        │ CONDITION: Pending           │
     │                        │                              │
     │ 2. kubectl certificate │                              │
     │    approve jane        │                              │
     ├───────────────────────▶│ CONDITION: Approved          │
     │                        │── watch: "approved CSR" ────▶│
     │                        │                              │ 3. signs it with the
     │                        │                              │    cluster CA key
     │                        │                              │    /etc/kubernetes/pki/ca.key
     │                        │◀── writes status.certificate─┤
     │                        │ CONDITION: Approved,Issued   │
     │                        │                              │
     │ 4. kubectl get csr jane -o jsonpath=                  │
     │    '{.status.certificate}' | base64 -d > jane.crt     │
     │◀───────────────────────┤                              │
     │                        │                              │
     │ 5. request with jane.crt + jane.key                   │
     ├───────────────────────▶│ AUTHN: signed by ca.crt? → user=jane (CN), group=dev (O)
     │                        │ AUTHZ: RBAC binding for jane? → no → 403 Forbidden
     │                        │                               yes → allowed
```

- approve only flips the condition. The **controller-manager** does the signing.
  controller-manager down → stuck at `Approved`, never `Issued` (drill C4 would show this).
- the private key never goes to the cluster. Only the CSR (public key + CN/O) does.
- nothing creates a "user" object. jane exists only as the CN inside a cert the CA signed.

- `Forbidden` at step 7 is GOOD news: authentication worked, RBAC just hasn't granted anything yet.
  `Unauthorized` would mean the cert is wrong.
- the 3 CSR fields you must get right: `request`, `signerName`, `usages: ["client auth"]`.
- `signerName` = what kind of cert you want. For a user it is ALWAYS `kube-apiserver-client`:

  | `signerName` | Used for | Approved how |
  |---|---|---|
  | `kubernetes.io/kube-apiserver-client` | **people and tools logging in to the API** (a user like jane) | you approve it by hand |
  | `kubernetes.io/kube-apiserver-client-kubelet` | a kubelet's client cert, when a node joins | approved automatically for node bootstrap |
  | `kubernetes.io/kubelet-serving` | the kubelet's own HTTPS server cert (`kubectl logs`/`exec` connect to it) | not approved automatically by default |
  | your own name, e.g. `example.com/my-signer` | custom certificates | your own signer controller; otherwise stuck at `Approved`, never `Issued` |

  `signerName` is required in `certificates.k8s.io/v1`. Built-in list: kubernetes.io page
  "Certificates and Certificate Signing Requests".
- `ca.crt` is root-only: run step 6 with `sudo`, or copy it first (`sudo cat .../ca.crt > ca.crt`).
- full walkthrough: [`labs/01-user-csr-and-kubeconfig.md`](../domains/01-cluster-architecture/labs/01-user-csr-and-kubeconfig.md)

📎 **related:**
[`domains/01-cluster-architecture/notes-rbac-auth-can-i.md`](../domains/01-cluster-architecture/notes-rbac-auth-can-i.md) ·
[RBAC diagram](../domains/01-cluster-architecture/diagrams/02-rbac.png)

---

## 2026-10-27 — RBAC verify: `kubectl auth can-i`

- `kubectl auth can-i <verb> <resource>` → yes/no for ME (current kubeconfig user). no action taken, just a permission check.
- `--list` = dump ALL my perms. cluster-admin shows the row `*.*  →  [*]`.
- impersonate to check SOMEONE ELSE: `--as=jane`, `--as-group=devs`, or a SA: `--as=system:serviceaccount:<ns>:<sa>`.
- the exam loop: create Role + RoleBinding → verify with `can-i <v> <r> --as=jane -n dev` (expect yes) and a denied verb (expect no → proves it's scoped).
- gotcha: a fresh ServiceAccount with no binding can do NOTHING (verified: default SA → `can-i list secrets --as=system:serviceaccount:default:default` → no). deny by default.
- `--quiet` → no output, exit 0=yes/1=no (scripts). namespaced check needs `-n`.

📎 **formalized in:**
[`domains/01-cluster-architecture/notes-rbac-auth-can-i.md`](../domains/01-cluster-architecture/notes-rbac-auth-can-i.md) (verified lab output + create→verify loop)

---

## 2026-10-27 — Crowell ch.2 (certs + what's a daemon vs a pod)

- what runs as a real DAEMON (systemd service, NOT a pod): **kubelet** AND **containerd** (the runtime). I first thought only kubelet — but containerd is also a systemd daemon. Check: `systemctl is-active containerd` -> active.
- everything else (apiserver, etcd, scheduler, controller-manager) runs as **static pods** that the kubelet launches from `/etc/kubernetes/manifests/`. So: daemons start the floor, pods are the rest.
- certs: every control-plane component talks over **mutual TLS**; kubeadm generates all of it under `/etc/kubernetes/pki/`.
  - **etcd has its OWN CA + certs** in `/etc/kubernetes/pki/etcd/` (separate from the main cluster CA). That's why `etcdctl` uses etcd's certs, not the main ones.
  - the apiserver is the ONLY thing that talks to etcd, using a special `apiserver-etcd-client` cert as its "badge".
- mental model:
  - systemd daemons (processes): kubelet, containerd
  - static pods (run by kubelet): apiserver, etcd, scheduler, controller-manager
  - all secured by kubeadm mTLS certs in pki/ ; etcd has its own CA in pki/etcd/

📎 **formalized in:**
[`domains/01-cluster-architecture/notes-kubelet-systemd-journald.md`](../domains/01-cluster-architecture/notes-kubelet-systemd-journald.md) (daemons) ·
[`notes-kubeadm-certificates.md`](../domains/01-cluster-architecture/notes-kubeadm-certificates.md) (PKI) ·
[`notes-interacting-with-control-plane.md`](../domains/01-cluster-architecture/notes-interacting-with-control-plane.md) (apiserver↔etcd mTLS ASCII)

---

## 2026-10-27 — Rumble notes

- kubelet =  per-node agent that takes pod specs from the API server and makes the container runtime actually run them, and reports node/pod health back

- scheduler = watches for Pods with no node assigned and decides WHICH node each runs on (resources, taints/tolerations, affinity). It only assigns — the kubelet actually runs it.
  - "Pod with no node" = a Pod object whose `spec.nodeName` is empty → it's `Pending`/unscheduled. The scheduler watches the API server for exactly these.
  - how it assigns each: FILTER (drop nodes that can't run it: no CPU/mem, untolerated taint, nodeSelector mismatch) → SCORE (rank the survivors) → BIND (write `spec.nodeName=<node>` back via the API server). It does NOT start the pod — just fills in nodeName.
  - then the assigned node's kubelet (watching for "pods assigned to me") sees its name on the pod → runs it.
  - GOTCHA: if no node passes FILTER (all full / taint nothing tolerates) → pod stays `Pending` forever; `kubectl describe pod` shows `FailedScheduling`. #1 "why is my pod Pending?" cause.

- controller-manager = runs control loops that watch desired vs actual state and reconcile them. e.g. Deployment wants 3 pods, only 2 exist -> it creates the 3rd; a node dies -> it replaces its pods. (reconciliation loop = core k8s idea). If it's down, dead pods don't get recreated.

> handoff when you run `kubectl apply -f deploy.yaml` (a Deployment with replicas: 3):
> 1. kubectl -> API server: "create this Deployment" (API server validates + writes it to etcd)
> 2. controller-manager sees "Deployment wants 3 pods, 0 exist" -> creates 3 Pod objects (still unscheduled)
> 3. scheduler sees 3 Pods with no node -> assigns each to a node (writes nodeName back via API server)
> 4. each target node's kubelet sees "a Pod is assigned to me" -> tells containerd to pull image + run it
> (everything flows THROUGH the API server; etcd is the source of truth)

📎 **formalized in:**
[`domains/01-cluster-architecture/notes-cluster-architecture-diagram.md`](../domains/01-cluster-architecture/notes-cluster-architecture-diagram.md) (components + request flow) ·
[`notes-interacting-with-control-plane.md`](../domains/01-cluster-architecture/notes-interacting-with-control-plane.md) (talking to each component)
