# Storage: static vs dynamic, StorageClass, access modes, volume types

🎯 **Exam scope:** Storage (10%): "implement storage classes and dynamic volume provisioning",
"configure volume types, access modes and reclaim policies", "manage PVs and PVCs".
Basics are in [`notes-storage.md`](notes-storage.md). This note answers the questions that note
leaves open: **who creates what, when to use each access mode, emptyDir vs hostPath vs PVC.**

**Status:** from the Kubernetes docs. The YAML in §8 was validated with
`kubectl apply --dry-run=server` against your lab's API server (v1.37.1): accepted, nothing created.
**Nothing was run for real** (no pod started). Marked *(not run)*.

> ⚠️ **Lab finding (2027-01-02):** the kubeadm lab has **no StorageClass and no provisioner**
> (`kubectl get sc` → "No resources found"). A PVC that relies on a default class or dynamic
> provisioning will stay `Pending` here. Static PVs work. See §7.

---

## 1. The claim-vs-create question: who makes what

![Storage: static vs dynamic, access modes, volume types](diagrams/01-static-dynamic-modes.png)

*Editable source: `diagrams/01-static-dynamic-modes.drawio`. Details for each box are in the sections below.*

You always **claim**. Whether you also **create a PV** depends on static or dynamic.

```
 STATIC provisioning ─ the admin (you, in a task) makes BOTH halves

   you:  create PV  ─────────────┐
                                 ├── the control plane BINDS them (matching rules §3)
   you:  create PVC ─────────────┘
                                 ▼
                       Pod  →  volumes: persistentVolumeClaim: claimName: pvc


 DYNAMIC provisioning ─ you make ONLY the claim; the class makes the PV

   admin (once):  StorageClass  "fast"  (provisioner: ...)
   you:           create PVC  storageClassName: fast
                       │
                       ▼   the provisioner sees the PVC
                  creates a PV automatically  ──▶ binds it to the PVC
                       ▼
                  Pod  →  claimName: pvc
```

| | Static | Dynamic |
|---|--------|---------|
| You create a PV? | **yes** | **no**, the provisioner does |
| You create a PVC? | yes | yes |
| Needs a StorageClass? | a class *name* to match (can be made up, e.g. `manual`), no provisioner | a real class with a **provisioner** |
| Who decides the disk? | you (hostPath, NFS, a cloud disk ID) | the provisioner (it creates the disk) |
| Typical place | exam tasks, labs, hand-made NFS | real clusters, cloud, kind |

**How to read an exam task**

```
 "Create a PV named X of 1Gi on hostPath /mnt/..., then a PVC that binds to it"   → STATIC: PV + PVC
 "Create a PVC using StorageClass fast and mount it in a pod"                     → DYNAMIC: PVC only, do NOT create a PV
 "Make the data survive when the PVC is deleted"                                  → reclaimPolicy: Retain
 PVC stays Pending                                                                → kubectl describe pvc (Events)
```

## 2. StorageClass: the recipe for dynamic provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"   # optional: makes it the default
provisioner: rancher.io/local-path        # WHO creates the volume (cloud: ebs.csi.aws.com ...)
reclaimPolicy: Delete                     # what happens to the PV when the PVC is deleted
volumeBindingMode: WaitForFirstConsumer   # when to bind (see below)
allowVolumeExpansion: true                # lets you grow a PVC later
parameters: {}                            # provisioner-specific settings (disk type, IOPS ...)
```

| Field | Meaning |
|-------|---------|
| `provisioner` | the driver that creates volumes. Without a working one, dynamic PVCs stay `Pending` |
| `reclaimPolicy` | `Delete` (default for dynamic) removes the disk with the PVC. `Retain` keeps it |
| `volumeBindingMode` | `Immediate`: bind as soon as the PVC exists. `WaitForFirstConsumer`: wait until a pod uses it, so the disk lands where the pod is scheduled |
| `allowVolumeExpansion` | edit the PVC's `requests.storage` upward to grow it |

**The `storageClassName` trap on the PVC side**

```
 storageClassName: fast     → use class "fast"
 (field omitted)            → use the DEFAULT class (if one exists; otherwise Pending)
 storageClassName: ""       → NO class at all: static binding only, no provisioner
```

`""` and *omitted* behave differently. Use `""` when you want to bind only to a hand-made PV
that has no class.

```bash
kubectl get sc                       # the default class shows "(default)" next to its name
kubectl get sc fast -o yaml          # provisioner, reclaimPolicy, bindingMode
```

## 3. How a PVC finds a PV (binding rules, static case)

```
 PVC asks for:                           PV must have:
   storageClassName: manual       ◀──▶     storageClassName: manual          (must be equal)
   accessModes: [ReadWriteOnce]   ◀──▶     accessModes includes RWO          (PV offers it)
   requests.storage: 500Mi        ◀──▶     capacity.storage >= 500Mi         (PV big enough)
   (optional) volumeName / selector        name / labels match
```

- Binding is **1 to 1**: one PV binds to one PVC. A 1Gi PV bound by a 500Mi PVC wastes the rest.
- No match → the PVC stays `Pending` with no error message beyond the Events.
- A PV is `Available` → `Bound` → `Released` (claim deleted) → possibly `Failed`.
  With `Retain`, a `Released` PV **will not bind again** until you clear its `claimRef`.

## 4. Access modes: when to use which

```
 RWO   ReadWriteOnce      one NODE can mount it read-write     (pods on that node share it)
 RWOP  ReadWriteOncePod   one POD  can mount it read-write     (strictest)
 ROX   ReadOnlyMany       many nodes, read-only
 RWX   ReadWriteMany      many nodes, read-write
```

| Mode | Use it when | Typical backend | Example |
|------|-------------|-----------------|---------|
| **RWO** | one instance owns the data. **The common default** | block disks (EBS, local disk), hostPath | a single database, an app's own state |
| **RWOP** | you must guarantee only one pod ever writes | CSI drivers that support it | a strict single-writer job |
| **ROX** | many readers of the same data | NFS, image or config data sets | a shared read-only content folder |
| **RWX** | many pods write or share files at once | NFS, CephFS, EFS, Azure Files | shared uploads, a CMS, a build cache |

**Traps**
- The mode describes what the **volume backend** supports. A block disk cannot do RWX. Asking for
  it gives `Pending`, not an error you can fix in YAML.
- **RWO is per node, not per pod.** Two pods on the same node can both mount an RWO volume. On
  different nodes, the second stays `ContainerCreating` (a *Multi-Attach* style error).
- A Deployment with `replicas: 3` sharing **one RWO PVC** works only while all pods land on one
  node. For one volume per replica, use a **StatefulSet with `volumeClaimTemplates`**.
- The PVC's mode must be **offered** by the PV (subset), not equal to all of its modes.

## 5. Volume types: emptyDir vs hostPath vs PVC

```
 emptyDir        created empty when the POD starts, deleted when the POD is removed
 hostPath        a directory on the NODE, survives the pod, but tied to that node
 PVC (PV)        real storage object, survives pod AND node loss (depends on the backend)
```

| | emptyDir | hostPath | PVC → PV |
|---|----------|----------|----------|
| Survives a **container restart** | yes | yes | yes |
| Survives the **pod being deleted** | **no** | yes (data stays on that node) | yes |
| Survives the **node dying** | no | no | depends on backend (network disk: yes) |
| Shared between containers in a pod | **yes**, the main use | yes | yes |
| Follows the pod to another node | n/a | **no**, new node = new directory | yes, if the backend is network storage |
| Use for | scratch space, cache, a sidecar handing files to the main container | reading node files (`/var/log`, a socket), single-node labs | databases, anything that must persist |
| Risk | memory-backed ones count against the memory limit | gives access to the node's filesystem (security) | none special |

```yaml
# emptyDir, shared by two containers (validated, not run)
volumes:
- name: shared
  emptyDir: {}             # or: emptyDir: {medium: Memory, sizeLimit: 64Mi}  → tmpfs in RAM
```

`emptyDir` with `medium: Memory` is a RAM disk (`tmpfs`): fast, gone on restart, and its bytes
count against the container's memory.

Also seen: `configMap`, `secret`, `projected`, `downwardAPI` (read-only config as files), and
**generic ephemeral volumes** (a PVC that lives and dies with the pod).

## 6. Filesystem vs Block (`volumeMode`)

```
 volumeMode: Filesystem   (DEFAULT)   the volume is formatted (ext4, xfs) and mounted as a DIRECTORY
 volumeMode: Block                    the volume is a RAW device, no filesystem
```

```yaml
# Filesystem (normal): mounted as a directory
volumeMounts: [{name: data, mountPath: /data}]

# Block: the container gets a device file, and you use volumeDevices, not volumeMounts
volumeDevices: [{name: raw, devicePath: /dev/xvda}]
```

- `volumeMode: Block` on the PVC needs a PV that also offers Block. The two must agree.
- Raw block is for software that manages the disk itself (some databases). **Almost every exam
  task is Filesystem**, and that is what you get when you write nothing.
- `fsType` (ext4, xfs) lives on the PV's volume source (for example in a CSI or cloud disk
  definition). It only matters for `Filesystem` mode.

## 7. What works on your lab

```bash
kubectl get sc              # → No resources found           (verified 2027-01-02)
kubectl get pv,pvc -A       # → No resources found
```

| You want | Works on the kubeadm lab? |
|----------|---------------------------|
| Static PV (hostPath) + PVC + pod | **Yes**, needs nothing else |
| PVC with an explicit class but **no provisioner** | `Pending` forever |
| PVC that relies on a default class | `Pending` (there is no default) |
| Dynamic provisioning | only after you install a provisioner (for example Rancher's
`local-path-provisioner`: follow the project's README for the manifest and version, I did not
verify the current URL) |
| kind | has `local-path` built in, so dynamic works there (the repo's kind notes say so; not re-checked) |

## 8. Lab: static PV, PVC, pod (validated, not run)

Use hostPath on a worker, so the pod must land where the directory is. For a single-node proof,
either let it schedule (it will pick `worker1`, the only worker running) or pin it.

```yaml
# pv.yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-demo
spec:
  capacity:
    storage: 1Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual               # a label to match, no provisioner needed
  hostPath:
    path: /mnt/pv-demo
    type: DirectoryOrCreate
---
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-demo
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: manual               # must equal the PV's
  resources:
    requests:
      storage: 500Mi
---
# pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pv-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sh","-c","echo hello > /data/hello.txt; sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: pvc-demo
```

Run it, in order, and answer the questions:

```bash
kubectl apply -f pv.yaml
kubectl get pv                                  # STATUS Available
kubectl apply -f pvc.yaml
kubectl get pv,pvc                              # both Bound, and PV CLAIM = default/pvc-demo
kubectl apply -f pod.yaml
kubectl exec pv-demo -- cat /data/hello.txt     # hello
kubectl get pod pv-demo -o wide                 # which node? the file is in /mnt/pv-demo on THAT node

# Delete the pod, then the PVC: where does the data go?
kubectl delete pod pv-demo
kubectl delete pvc pvc-demo
kubectl get pv                                  # STATUS Released (reclaimPolicy: Retain)
# try a new PVC: it does NOT bind to a Released PV. Clean up:
kubectl delete pv pv-demo
```

**Self-test**
1. You only wrote a PVC with a StorageClass that has a working provisioner. Did you need to create a PV?
2. What is the difference between `storageClassName: ""` and leaving the field out?
3. Three pods on three nodes all write to one shared directory. Which access mode, and which backend?
4. Which volume type loses its data when the pod is deleted but not when a container restarts?
5. After deleting the PVC with `Retain`, the PV shows `Released`. Why won't a new PVC bind to it?

Back to [storage notes](notes-storage.md) · [INDEX](../../INDEX.md).
