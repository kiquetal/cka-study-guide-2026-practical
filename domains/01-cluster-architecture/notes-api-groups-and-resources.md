# API groups and `kubectl api-resources`: what "core" means

🎯 **Exam scope:** Cluster Architecture, "manage role based access control (RBAC)": a Role needs
the right `apiGroups`. Also useful for writing YAML (`apiVersion`) and for CRDs.

**Status:** outputs in this note are **real**, from `cp` (Kubernetes v1.37.1), 2027-01-02.

![API groups and the core group](diagrams/06-api-groups-core.png)

*Editable source: `diagrams/06-api-groups-core.drawio`.*

---

## 1. Read one line of `kubectl api-resources`

```
 NAME          SHORTNAMES   APIVERSION   NAMESPACED   KIND
 deployments   deploy       apps/v1      true         Deployment
 │             │            │   │        │            └ kind: in YAML
 │             │            │   └ version              ┐
 │             │            └ GROUP  (apps)            │ APIVERSION = group/version
 │             └ shortcut for kubectl get              ┘
 └ the PLURAL: kubectl get deployments, and Role "resources"
                                              NAMESPACED true → lives in a namespace (-n, Role)
                                              NAMESPACED false → cluster-wide (ClusterRole)
```

Real output:

```
 pods          po       v1         true    Pod              ← no slash = CORE group
 deployments   deploy   apps/v1    true    Deployment       ← group "apps"
 customresourcedefinitions  crd,crds  apiextensions.k8s.io/v1  false  CustomResourceDefinition
```

## 2. The core group has no name

Most old, basic kinds (Pod, Service, ConfigMap, Secret, Namespace, Node, PVC, ServiceAccount)
are in the **core** group. It has **no name**, so:

| Place | Core (Pod) | Named (Deployment) |
|-------|------------|--------------------|
| `kubectl api-resources` APIVERSION | `v1` (no slash) | `apps/v1` |
| YAML `apiVersion:` | `v1` | `apps/v1` |
| REST path | `/api/v1/...` | `/apis/apps/v1/...` |
| Role `apiGroups:` | `[""]` (empty string) | `["apps"]` |

`/api` (no `s`) is the core group. `/apis` is every named group. `apiGroups: ["core"]` is wrong.

## 3. Prove it: the REST path kubectl really calls

`-v=6` prints the request. These are the **real** paths from your lab:

```
 kubectl get pods -n kube-system   →  GET /api/v1/namespaces/kube-system/pods
 kubectl get deploy -n kube-system →  GET /apis/apps/v1/namespaces/kube-system/deployments
 kubectl get nodes                 →  GET /api/v1/nodes                       (cluster-wide: no namespaces/...)
 kubectl get crd                   →  GET /apis/apiextensions.k8s.io/v1/customresourcedefinitions
```

```bash
kubectl get deploy -n kube-system -v=6 2>&1 | grep GET | tail -1      # shows the path
```

## 4. Use it for RBAC

```
 Role rule for pods AND deployments needs TWO rules (two groups):
   - apiGroups: [""]       resources: ["pods"]           ← core
   - apiGroups: ["apps"]   resources: ["deployments"]    ← apps
```

```bash
kubectl api-resources | grep -E 'NAME|deployments|pods'        # find each group
kubectl create role r --verb=get,list --resource=pods,deployments.apps -n dev   # .apps picks the group for you
kubectl auth can-i list deployments.apps --as=jane -n dev       # resource.group form
```

## 5. Useful forms

```bash
kubectl api-resources                        # every kind the cluster knows (built-in and CRDs)
kubectl api-resources --api-group=apps       # one group
kubectl api-resources --namespaced=false     # cluster-wide kinds only
kubectl api-resources -o wide                # adds VERBS (get, list, create ...)
kubectl api-versions                         # group/version list
```

Your own CRDs add a **new group** (for example `example.com`) to this list. See the CRD notes
when they exist. Related: [RBAC notes](notes-cluster-architecture.md) ·
[`course-notes/notes.md`](../../course-notes/notes.md) (ch.3 group/version diagram) · [INDEX](../../INDEX.md).
