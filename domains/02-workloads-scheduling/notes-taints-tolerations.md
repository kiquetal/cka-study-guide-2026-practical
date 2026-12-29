# Scheduling Constraints — Taints, Tolerations, Affinity (first principles)

🎯 **Exam scope:** Workloads & Scheduling (15%), and a very common clue in
Troubleshooting (30%) when a pod is stuck `Pending`.

> **Seen live:** during [Lab 00 — first cluster bring-up](../01-cluster-architecture/labs/00-first-cluster-bringup.md),
> CoreDNS stayed `Pending` right after installing the CNI. The event said:
> `FailedScheduling ... 1 node(s) had untolerated taint {node.kubernetes.io/not-ready}`.
> Once Calico made the node `Ready`, the taint was removed and CoreDNS scheduled
> instantly. This whole document is that one observation, generalized.

---

## 0. First principles: what is "scheduling"?

A Pod is just a request: *"run these containers somewhere."* It has no node until
the **scheduler** (`kube-scheduler`) picks one. The scheduler runs a loop:

```
   ┌─────────────────────────────────────────────────────────────┐
   │  for each Pending pod:                                        │
   │                                                               │
   │   1. FILTER   ── which nodes are even allowed?  (hard rules)  │
   │                  drop nodes that fail: resources, taints,     │
   │                  nodeSelector, required affinity, ...         │
   │                                                               │
   │   2. SCORE    ── of the survivors, which is best? (soft rules)│
   │                  rank by: preferred affinity, spread, ...     │
   │                                                               │
   │   3. BIND     ── assign the pod to the winning node           │
   └─────────────────────────────────────────────────────────────┘

   No node survives FILTER  →  pod stays Pending  →  FailedScheduling event
```

Every mechanism below is just a way of influencing **FILTER** (hard / yes-no) or
**SCORE** (soft / preference). Keep that split in your head — it's the whole topic.

| Mechanism | Lives on | Direction | Filter or Score |
|-----------|----------|-----------|-----------------|
| Taint / Toleration | node / pod | **repel** (opt-out) | Filter (NoSchedule) or evict (NoExecute) |
| nodeSelector | pod | **attract** (opt-in) | Filter (hard) |
| Node affinity `required` | pod | attract | Filter (hard) |
| Node affinity `preferred` | pod | attract | Score (soft) |
| Pod (anti)affinity | pod | attract/repel vs *other pods* | Filter or Score |

---

## 1. Taints & tolerations — the "keep out" sign

**Mental model:**

```
        NODE                                   POD
   ┌───────────────┐                     ┌───────────────┐
   │  TAINT         │   "keep out"        │  TOLERATION    │  "I have a pass"
   │  gpu=true      │ ◀───── repels ───── │  tolerates     │
   │  :NoSchedule   │                     │  gpu=true      │
   └───────────────┘                     └───────────────┘

   No matching toleration → node is filtered out → pod can't land here.
   Matching toleration    → the taint is ignored → pod MAY land here.
```

> ⚠️ A toleration only *permits* — it does **not** *attract*. "I'm allowed in"
> is not "please put me here." Attraction is affinity's job (section 3).

**Anatomy of a taint:** `key=value:effect`

| Effect | Meaning |
|--------|---------|
| `NoSchedule` | Don't schedule new pods here (existing pods stay). |
| `PreferNoSchedule` | Soft — try to avoid, but allowed if nowhere else fits. |
| `NoExecute` | Don't schedule here **and evict** running pods that don't tolerate it. |

**`NoExecute` eviction timeline:**

```
   node gets taint :NoExecute
        │
        ├─ pod with NO toleration        → evicted immediately
        ├─ pod tolerates, no tolerationSeconds → stays forever
        └─ pod tolerates, tolerationSeconds: 300 → evicted after 300s
```

**Auto-taints Kubernetes adds** (this is why troubleshooting cares):

```
   node NotReady  ─────────▶  node.kubernetes.io/not-ready:NoSchedule
   node unreachable ───────▶  node.kubernetes.io/unreachable:NoExecute
   disk/mem/pid pressure ──▶  node.kubernetes.io/<x>-pressure:NoSchedule
   kubeadm control-plane ──▶  node-role.kubernetes.io/control-plane:NoSchedule
```

The CoreDNS-Pending you saw was the first line: NotReady node → auto not-ready
taint → scheduler filtered the only node → Pending. CNI → Ready → taint gone →
scheduled.

**Commands:**
```bash
# see a node's taints
kubectl describe node cp | grep -A3 Taints
kubectl get node cp -o jsonpath='{.spec.taints}'; echo

# add / remove a taint (trailing '-' removes)
kubectl taint nodes cp gpu=true:NoSchedule
kubectl taint nodes cp gpu=true:NoSchedule-

# single-node lab: let normal pods run on the control plane
kubectl taint nodes cp node-role.kubernetes.io/control-plane:NoSchedule-
```

**Toleration in a pod spec:**
```yaml
spec:
  tolerations:
  - key: "gpu"
    operator: "Equal"      # Equal = key+value must match; Exists = key only
    value: "true"
    effect: "NoSchedule"
```
Tolerate *any* taint with a key (operator `Exists`, no value):
```yaml
  tolerations:
  - key: "node.kubernetes.io/not-ready"
    operator: "Exists"
    effect: "NoSchedule"
```

---

## 2. nodeSelector — the simplest "put me here"

The opt-in opposite of a taint. The pod names labels the node **must** have.
Pure FILTER, hard, no soft option.

```
   POD wants:  disktype=ssd
                     │  matches labels?
      ┌──────────────┼───────────────────────────┐
      ▼              ▼                            ▼
  ┌────────┐    ┌────────┐                  ┌────────┐
  │ node A │    │ node B │                  │ node C │
  │ ssd ✔  │    │ hdd ✘  │                  │ ssd ✔  │
  └────────┘    └────────┘                  └────────┘
   eligible      filtered out                eligible
```

```bash
kubectl label nodes cp disktype=ssd      # label the node
```
```yaml
spec:
  nodeSelector:
    disktype: ssd
```

---

## 3. Node affinity — nodeSelector with grammar (hard AND soft)

Same idea as nodeSelector (attract a pod to nodes by label) but expressive:
operators (`In`, `NotIn`, `Exists`, `Gt`, `Lt`) and two strengths.

```
   requiredDuringScheduling...     → HARD  (FILTER)  = must match or Pending
   preferredDuringScheduling...    → SOFT  (SCORE)   = ranked higher, not required
```

```yaml
spec:
  affinity:
    nodeAffinity:
      # HARD rule: only nodes in these zones are eligible
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/zone
            operator: In
            values: ["us-east-1a", "us-east-1b"]
      # SOFT rule: among those, prefer ssd (weight biases the SCORE step)
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 50
        preference:
          matchExpressions:
          - key: disktype
            operator: In
            values: ["ssd"]
```

> `IgnoredDuringExecution` = the rule is checked **only at scheduling time**. If
> the node's labels change later, a running pod is **not** evicted. (Contrast with
> a `NoExecute` taint, which *does* evict.)

### 3a. YAML map — what nests under what

```
spec
├─ nodeSelector:                      ← flat map, AND only (key: value)
│     disk: ssd
│
└─ affinity
   └─ nodeAffinity
      │
      ├─ requiredDuringSchedulingIgnoredDuringExecution        HARD (FILTER)
      │    └─ nodeSelectorTerms:                  ← LIST   items are OR'd
      │         └─ - matchExpressions:            ← LIST   items are AND'd
      │               - key: disk
      │                 operator: In              (In NotIn Exists DoesNotExist Gt Lt)
      │                 values: ["ssd"]           ← always a LIST of strings
      │
      └─ preferredDuringSchedulingIgnoredDuringExecution       SOFT (SCORE)
           └─ - weight: 50                        ← LIST item, weight 1-100
                preference:                       ← NODE affinity nests under "preference"
                  matchExpressions:
                  - key: disk
                    operator: In
                    values: ["ssd"]

   shape differences to memorize
   ─────────────────────────────────────────────────────────────────────────
   required  : no weight, starts at nodeSelectorTerms
   preferred : a list of {weight, preference}; "preference" has the same
               matchExpressions as a term
   pod (anti)affinity preferred uses  podAffinityTerm  instead of  preference
   (section 4b), and its required form is a list of terms directly.
```

### 3b. Mix `required` + `preferred` — "prefer X, but run elsewhere if no match"

Use both in one pod. `required` is the wall (FILTER). `preferred` only ranks the nodes
that passed the wall (SCORE). If no node matches the preference, the pod still schedules
on one of the allowed nodes.

```
   nodes:  A (zone a, disk=ssd)   B (zone a, disk=hdd)   C (zone c, disk=ssd)

   required  : zone In [a]          → FILTER   : C is dropped (wrong zone)
   preferred : disk In [ssd] (50)   → SCORE    : A gets +50, B gets +0

   ┌──────── FILTER (required) ────────┐   ┌────── SCORE (preferred) ──────┐
   │ A ✔   B ✔   C ✘ (zone c)          │ → │ A ★ +50   B +0                │ → pod on A
   └───────────────────────────────────┘   └───────────────────────────────┘

   A is full or has no ssd label?   B is still allowed → pod goes to B (not Pending).
   Zone a has no nodes at all?      required fails      → pod Pending.
```

- The preference is a **bias**, not a promise. `weight` (1–100) adds to the node's score
  next to other scoring rules, so a heavily loaded ssd node can still lose.
- Several `preferred` terms add up: a node matching both `weight: 80` and `weight: 20`
  gets 100.
- Only `required` can leave a pod `Pending`. `preferred` never does.

Verified on the lab (only `worker1` schedulable: `cp` tainted, `worker2` halted),
2026-12-28. Two pods, same label `disk=ssd`, no node carries it:

```text
NAME  READY  STATUS   NODE
pref  1/1    Running  worker1     ← preferred: no match, still scheduled
req   0/1    Pending  <none>      ← required: FailedScheduling
  0/3 nodes are available: 1 node(s) didn't match Pod's node affinity/selector,
  2 node(s) had untolerated taint(s).
```
After `kubectl label node worker1 disk=ssd` and recreating both pods, both landed on
`worker1`. (Placement can't be changed on a running pod, so delete and recreate.)

---

## 4. Pod affinity / anti-affinity — place relative to OTHER pods

Not about node labels — about *which pods are already on a node*. Uses a
`topologyKey` (a node label like hostname or zone) to define "together."
Both come in **required** (hard → FILTER) and **preferred** (soft → SCORE)
strengths, exactly like node affinity.

### 4a. Pod affinity — "sit WITH pods like X"

Pull this pod onto a node (or zone) that already runs a matching pod. Classic
use: co-locate a `web` pod with the `cache` it talks to, to cut latency.

```
   POD AFFINITY: "put me WITH pods matching app=cache"
   ┌──────── node1 ────────┐   ┌──── node2 ────┐
   │  [cache]  ◀── [web]   │   │   [cache?] no │   web is drawn to wherever
   │           attracted   │   │               │   a cache pod already runs
   └───────────────────────┘   └───────────────┘

   required (HARD → FILTER)   : NO node has a cache pod → web stays ❌ Pending
   preferred (SOFT → SCORE)   : no cache anywhere → web schedules anyway ✅
```

```yaml
spec:
  affinity:
    podAffinity:                         # note: podAffinity (attract)
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app: cache }    # the OTHER pods I want to be near
        topologyKey: kubernetes.io/hostname
```

### 4b. Pod anti-affinity — "keep AWAY from pods like me"

Repel this pod from nodes that already run a matching pod. Classic use: spread
replicas one-per-node so losing a node only kills one.

```
   POD ANTI-AFFINITY: "keep me AWAY from pods matching app=web" (spread)
   ┌──── node1 ────┐   ┌──── node2 ────┐   ┌──── node3 ────┐
   │   [web-1]     │   │   [web-2]     │   │   [web-3]     │
   └───────────────┘   └───────────────┘   └───────────────┘
      one replica per node = resilient to a node dying
```

```yaml
spec:
  affinity:
    podAntiAffinity:                     # note: podAntiAffinity (repel)
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels: { app: web }
        topologyKey: kubernetes.io/hostname   # "same node" = same hostname
```

**`required` (hard) vs `preferred` (soft) — what happens when you run out of nodes?**

```
   2 nodes, 3 replicas, topologyKey: kubernetes.io/hostname

   requiredDuringScheduling...  (HARD → FILTER)
   ┌──── node1 ────┐   ┌──── node2 ────┐
   │   [web-1]     │   │   [web-2]     │     web-3 → no 3rd node to spread to
   └───────────────┘   └───────────────┘       → web-3 stays  ❌ Pending
       "must not share a node — rather not run than double up"

   preferredDuringScheduling... (SOFT → SCORE)
   ┌──── node1 ────┐   ┌──── node2 ────┐
   │ [web-1]       │   │ [web-2]       │     web-3 → doubles up on a node
   │ [web-3]  ◀────┼───┼───────────────┤       → web-3 Running  ✅ (spread not perfect)
   └───────────────┘   └───────────────┘
       "try to keep apart, but run anyway if you must"
```

- **required** = guaranteed (anti-affinity: spread / affinity: co-locate), but
  risks `Pending` if no node satisfies it.
- **preferred** = best-effort, never blocks scheduling.
- Same mechanism; the strength (`required`/`preferred`) is a *choice*, not built in.
- The *same required/preferred behavior applies to `podAffinity` too* — e.g.
  required affinity ⇒ Pending if there's no matching pod to sit next to.

The **`preferred`** form is written differently (true for both affinity and
anti-affinity) — it nests the selector under `podAffinityTerm` and adds a
`weight` (1–100). Easy to get wrong on the exam:

```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100                      # how strongly to prefer (SCORE bias)
        podAffinityTerm:                 # the selector is nested here (unlike required)
          labelSelector:
            matchLabels: { app: web }
          topologyKey: kubernetes.io/hostname
```

> Shape difference to memorize (same for podAffinity + podAntiAffinity):
> - `required` → a list of **terms directly** (`labelSelector` + `topologyKey`).
> - `preferred` → a list of **{weight, podAffinityTerm}**, with the term nested.

### 4c. `topologyKey` — what "together" means

Inter-pod affinity never compares pods directly. It compares the **value of a node
label** (the `topologyKey`) between the node that runs the matching pod and the
candidate node. Same value = same "domain".

```
   nodes and their labels:
   ┌──── worker1 ────┐  ┌──── worker2 ────┐  ┌──── worker3 ────┐
   │ hostname=worker1│  │ hostname=worker2│  │ hostname=worker3│
   │ zone=a          │  │ zone=a          │  │ zone=b          │
   │   [cache]       │  │                 │  │                 │
   └─────────────────┘  └─────────────────┘  └─────────────────┘

   web has podAffinity to app=cache. Where may web go?

   topologyKey: kubernetes.io/hostname     → domain = one node
       worker1 ✔   worker2 ✘   worker3 ✘     (only the node WITH cache)

   topologyKey: topology.kubernetes.io/zone → domain = all nodes in zone a
       worker1 ✔   worker2 ✔   worker3 ✘     (same zone as cache is enough)
```

- `hostname` = "same node". `zone` = "same zone, any node in it".
- `topologyKey` is mandatory and can't be empty.
- Every node needs that label. A node missing the `topologyKey` label never
  satisfies the term. The kubelet sets `kubernetes.io/hostname` on every node; zone
  labels come from the cloud provider, so on the kubeadm lab you add them yourself
  (`kubectl label node worker1 topology.kubernetes.io/zone=a`).

### 4d. Which pods count — namespaces

The `labelSelector` only looks at pods in the **same namespace** as the pod being
scheduled, unless you widen it:

```yaml
      - labelSelector:
          matchLabels: { app: cache }
        namespaces: ["backend"]          # explicit list of namespaces
        # or: namespaceSelector: {}      # {} = all namespaces
        topologyKey: kubernetes.io/hostname
```

Classic exam trap: the `cache` pod lives in another namespace, so `web` with
required affinity stays `Pending` even though a cache pod is running.

### 4e. Rules worth knowing

- **Required anti-affinity works in both directions.** The scheduler won't place a
  new pod next to an existing pod whose own required anti-affinity forbids it.
- **The first pod of a self-affinity group still schedules.** If a pod has required
  affinity to its own label (e.g. `app=web` → `app=web`) and none exist yet, the
  scheduler allows it, otherwise the first replica could never start.
- **`IgnoredDuringExecution` applies here too.** If the matching pod moves or dies
  later, already-running pods stay where they are.
- **Cost.** The Kubernetes docs warn that inter-pod affinity takes a lot of
  scheduler work and don't recommend it in clusters larger than several hundred
  nodes. For simple even spreading, `topologySpreadConstraints` is the lighter tool.

### 4f. Hands-on — see required anti-affinity leave a pod Pending  _(run on: cp)_

On this lab, `cp` keeps its control-plane taint, so only `worker1` and `worker2`
take pods. Three replicas with required "one per node" anti-affinity → one pod
can't fit.

```bash
kubectl create deploy web --image=nginx --replicas=3 --dry-run=client -o yaml > web.yaml
```

Add under `spec.template.spec`:

```yaml
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels: { app: web }       # kubectl create deploy sets app=web
            topologyKey: kubernetes.io/hostname
```

```bash
kubectl apply -f web.yaml
kubectl get pods -l app=web -o wide       # 2 Running (one per worker), 1 Pending
kubectl describe pod <pending-pod> | grep -A5 Events
#   FailedScheduling ... didn't match pod anti-affinity rules ...
```

Now change `required...` to the `preferred...` shape (section 4b) and re-apply:
the third pod schedules onto a worker that already has one.

Then co-location with **podAffinity**:

```bash
kubectl run cache --image=redis --labels=app=cache
kubectl run client --image=nginx --dry-run=client -o yaml > client.yaml
# add spec.affinity.podAffinity.required... matching app=cache, topologyKey hostname
kubectl apply -f client.yaml
kubectl get pods cache client -o wide     # same NODE column
```

Cleanup: `kubectl delete deploy web; kubectl delete pod cache client`.

---

## 5. Putting it together — the classic GPU example

Taints and affinity solve **opposite directions** and are often used **together**:

```
   Goal: GPU jobs run ONLY on GPU nodes, and nothing else lands there.

   ① TAINT the GPU node        → repels everything by default (keep others off)
        kubectl taint nodes gpu-1 gpu=true:NoSchedule

   ② GPU pod TOLERATES it      → allowed in (removes the "keep out")
        tolerations: [{key: gpu, operator: Exists, effect: NoSchedule}]

   ③ GPU pod has node AFFINITY → actively pulled onto gpu-labelled nodes
        nodeAffinity required: hardware In [gpu]

   Toleration alone = "may enter."  Affinity = "must go here."  Need both.
```

```
            repel (taint)                 attract (affinity / nodeSelector)
   node ───────────────────▶ pod        pod ───────────────────▶ node
   "stay off unless you                 "I want to be on nodes
    hold a pass"                          matching these labels"
```

---

## 5b. Dedicated node: taint + nodeSelector, and the newer way (node affinity)

Goal: `db` pods run **only** on `worker2`, and nothing else runs there.

**Quick overview — the three pieces:**
```
   TAINT          lives on the NODE   → pushes pods away
   TOLERATION     lives on the POD    → lets the pod ignore that taint
   NODESELECTOR   lives on the POD    → pod only accepts nodes with this label
```

A toleration lets a pod in but doesn't send it there. A nodeSelector sends the pod
to a labelled node but can't get it past a taint. You need both to make a pod land
only on that node.

Two pieces are always needed, one per direction:

```
   STEP 1 (node side)                       STEP 2 (node side)
   kubectl taint nodes worker2 \            kubectl label nodes worker2 disktype=ssd
     dedicated=db:NoSchedule                (a label for the pod to target)
     (keep everyone else OFF)

                       ┌──────────────── worker2 ───────────────┐
                       │  taint : dedicated=db:NoSchedule        │
                       │  label : disktype=ssd                   │
                       └─────────────────────────────────────────┘
                          ▲                         ▲
          REPEL check     │                         │   ATTRACT check
   (does pod tolerate?)   │                         │   (does pod want this label?)
                          │                         │
   ┌──────────────────────┴─────────────────────────┴───────────────────┐
   │ db pod                                                              │
   │   tolerations: dedicated=db:NoSchedule   ← "I may enter"            │
   │   nodeSelector: disktype=ssd   (OLD)     ← "I must go to ssd nodes" │
   │      or                                                             │
   │   nodeAffinity required ... In [ssd] (NEW)                          │
   └─────────────────────────────────────────────────────────────────────┘

   Result per pod and node:
   ┌──────────────────────┬─────────────────────┬──────────────────────────┐
   │ pod                  │ worker2 (taint+ssd) │ worker1 (no taint, hdd)  │
   ├──────────────────────┼─────────────────────┼──────────────────────────┤
   │ plain nginx          │ ✘ untolerated taint │ ✔ lands here             │
   │ toleration only      │ ✔ allowed           │ ✔ allowed (may land here!)│
   │ nodeSelector only    │ ✘ untolerated taint │ ✘ label mismatch → Pending│
   │ toleration + selector│ ✔ ONLY option       │ ✘ label mismatch          │
   └──────────────────────┴─────────────────────┴──────────────────────────┘
   Only the last row gives "only db, only on worker2".
```

**Old way — `nodeSelector` (exact label match, AND only):**
```yaml
spec:
  tolerations:
  - { key: dedicated, operator: Equal, value: db, effect: NoSchedule }
  nodeSelector:
    disktype: ssd
```

**Newer way — node affinity (same result, richer grammar):**
```yaml
spec:
  tolerations:
  - { key: dedicated, operator: Equal, value: db, effect: NoSchedule }
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - { key: disktype, operator: In, values: [ssd, nvme] }
```

```
   What node affinity adds over nodeSelector:
   nodeSelector              nodeAffinity
   ─────────────────────     ──────────────────────────────────────────────
   key = value only     →    In, NotIn, Exists, DoesNotExist, Gt, Lt
   AND of labels only   →    several nodeSelectorTerms = OR
   hard only            →    required (hard) + preferred (soft, weighted)
```

- nodeSelector is **not deprecated**. It still works and is the fastest to type on
  the exam. Use affinity when the task needs OR, NotIn, or "prefer".
- If a pod sets both, the node must satisfy **both**.
- The toleration is still required in both versions. Affinity does not bypass a taint.

Exam speed: generate the pod, then add the fields.
```bash
kubectl taint nodes worker2 dedicated=db:NoSchedule
kubectl label nodes worker2 disktype=ssd
kubectl run db --image=nginx --dry-run=client -o yaml > db.yaml   # add tolerations + selector/affinity
kubectl apply -f db.yaml && kubectl get pod db -o wide            # NODE = worker2
# cleanup
kubectl delete pod db; kubectl taint nodes worker2 dedicated=db:NoSchedule-; kubectl label nodes worker2 disktype-
```

> 🚀 Beyond exam: Kubernetes v1.35 added **numeric toleration operators** (`Gt`/`Lt`
> on tolerations) as **Alpha**. Not exam material.

---

## 5c. Pick a node: by label or by name? (and which tool when)

`nodeSelector` and node affinity match **labels**, never names. The two ways to target
a node by name are the built-in label `kubernetes.io/hostname` and the field `nodeName`.

```
   POD wants "node worker1"
        │
        ├── nodeName: worker1                        ── bypasses the scheduler ──────────┐
        │                                                                                 ▼
        │                                              no FILTER, no SCORE, no taint check for
        │                                              NoSchedule; full node → kubelet rejects it
        │
        └── nodeSelector / affinity (LABEL match) ── goes through the scheduler ─────────┐
              │                                                                            ▼
              ├─ own label     disk=ssd                  FILTER (labels, taints, resources)
              └─ built-in      kubernetes.io/hostname      → SCORE → BIND → kubelet runs it
                  (value = node name on this lab)

   Same target, different path:
     safe   nodeSelector: {kubernetes.io/hostname: worker1}   taints + resources still checked
     blunt  nodeName: worker1                                  only when the task says so
```

```bash
kubectl get nodes -L kubernetes.io/hostname      # read the hostname label first
kubectl get nodes --show-labels
kubectl get nodes -l disk=ssd                    # which nodes match a selector
kubectl label node worker1 disk=ssd              # add
kubectl label node worker1 disk-                 # remove (trailing '-')
```

> On cloud clusters the node name can differ from the `kubernetes.io/hostname` value.
> Read the label with `-L` before you put it in a manifest.

**Which tool when**

```
 the task says...                                       use
 ───────────────────────────────────────────────────────────────────────────────
 "on nodes labeled k=v"                                 nodeSelector
 "in one of several values / NOT a value / label exists" nodeAffinity required
                                                        (In, NotIn, Exists, Gt, Lt)
 "prefer, but still run if none match"                  nodeAffinity preferred (weight)
 "keep other pods off this node"                        taint on the node
 "only these pods, only on this node"                   taint + toleration + selector/affinity
 "near / away from other pods"                          podAffinity / podAntiAffinity + topologyKey
 "on node X" (name given)                               nodeSelector on kubernetes.io/hostname
                                                        (nodeName only if told to skip the scheduler)
```

**Exam tricks**

- No imperative command writes affinity. Generate the pod (`k run x --image=nginx $do > p.yaml`),
  then paste the block from kubernetes.io → "Assigning Pods to Nodes".
- Forgot the shape: `kubectl explain pod.spec.affinity.nodeAffinity --recursive | less`.
- AND vs OR: several `matchExpressions` in one term = **AND**; several `nodeSelectorTerms` =
  **OR**; `nodeSelector` = AND. A pod with both `nodeSelector` and affinity must satisfy both.
- `values` is always a list. For `Gt`/`Lt` it is one number as a string (`["3"]`).
- `preferred` nests under `preference` and has a `weight`. It never leaves a pod `Pending`.
- Placement fields can't be edited on a running pod. Recreate it (a Deployment does this
  itself when you edit the template).
- `nodeName` ignores `NoSchedule` taints, but a `NoExecute` taint still evicts the pod.

---

## 6. Troubleshooting flow (exam-speed)

Pod stuck `Pending`? Always start with the events:
```bash
kubectl describe pod <pod> -n <ns> | grep -A15 Events
```

Decode the message:

```
 "had untolerated taint {X}"        → node repels it. Tolerate it, or untaint node.
                                       If taint is node.kubernetes.io/not-ready →
                                       fix the NODE (CNI/kubelet); taint auto-clears.
 "didn't match Pod's node affinity  → no node has the required labels. Fix labels
  /selector"                           or relax the affinity/nodeSelector.
 "didn't match pod affinity rules"  → no node in the topologyKey domain runs a
                                       matching pod. Check labels, NAMESPACE, topologyKey.
 "didn't match pod anti-affinity    → every eligible domain already has a matching
  rules"                               pod. Add nodes or switch to preferred.
 "Insufficient cpu/memory"          → not a constraint bug; no node has room.
 "node(s) had volume node affinity  → PV is pinned to a zone the pod can't reach.
  conflict"
```

Then inspect the node side:
```bash
kubectl describe node <node> | grep -A3 Taints
kubectl get node <node> --show-labels
```

---

## 7. One-screen summary

```
 TAINT/TOLERATION   node repels; pod needs a pass.      effect: NoSchedule|PreferNoSchedule|NoExecute
 nodeSelector       pod → node by label. hard only.
 nodeAffinity       pod → node by label. required(hard)+preferred(soft). rich operators.
 podAffinity        pod → node that has (or lacks) certain OTHER pods, via topologyKey.
 ──────────────────────────────────────────────────────────────────────────────────────
 repel  = taints (opt-out)          |   attract = selector / affinity (opt-in)
 hard   = FILTER → Pending if unmet  |   soft    = SCORE  → just a preference
```

---

## 8. Self-test (Q&A)

Cover the answers and quiz yourself. These are exam-style.

**Q1. Pod is `Pending`; event says `untolerated taint {dedicated=db:NoSchedule}`.
Give two ways to get it scheduled.**
- A) Add a **toleration** to the pod matching `dedicated=db:NoSchedule`
  (change the pod — keeps the node reserved).
- B) Remove the taint from the node: `kubectl taint nodes <node> dedicated=db:NoSchedule-`
  (change the node — the trailing `-` removes).
- ⚠️ Vocabulary: taints go on **nodes**, tolerations on **pods**. You never
  "taint a pod."

**Q2. Does adding a toleration guarantee the pod lands on that tainted node?**
- **No.** A toleration is *permission* ("may enter"), not *attraction*. The
  scheduler may still pick any other eligible node. To force placement you also
  need `nodeSelector` or node affinity. (A toleration is NOT a "preference" —
  that word belongs to `preferred...` affinity.)

**Q3. `NoExecute` vs `NoSchedule` for pods ALREADY running on the node?**
- `NoSchedule` → blocks only **new** pods; running pods stay.
- `NoExecute` → also **evicts** running pods that don't tolerate it.
  Timing via `tolerationSeconds`: none → immediate; `300` → after 300s;
  tolerated with no seconds → stays forever.

**Q4. `requiredDuringScheduling...` vs `preferredDuringScheduling...` in node affinity?**
- `required` = HARD → part of **FILTER** → no match ⇒ pod stays `Pending`.
- `preferred` = SOFT → part of **SCORE** → biases ranking by `weight`, but the
  pod still schedules if nothing matches.
- Shared `IgnoredDuringExecution` = checked only at schedule time; later label
  changes don't evict a running pod (unlike a `NoExecute` taint).
- Hook: **required = Pending if unmet; preferred = just a tiebreaker.**

**Q5. Spread 3 `web` replicas one-per-node across 3 nodes — mechanism + key field?**
- `podAntiAffinity` → `requiredDuringSchedulingIgnoredDuringExecution` →
  `labelSelector` matching `app: web` → `topologyKey: kubernetes.io/hostname`
  (hostname = "same node").

**Q5b. `web` has required podAffinity to `app=cache`. A cache pod is Running, yet
`web` is Pending. Two likely causes?**
- The cache pod is in a **different namespace** (the selector only sees the pod's own
  namespace unless you set `namespaces` / `namespaceSelector`).
- The `topologyKey` label is **missing** from the nodes, or the key is wrong
  (e.g. `zone` instead of `topology.kubernetes.io/zone`).

**Q5c. Same rule, `topologyKey: kubernetes.io/hostname` vs
`topology.kubernetes.io/zone` — difference?**
- hostname → must be on the **same node** as a cache pod.
- zone → any node in the **same zone** as a cache pod.

### Hands-on (run on the live `cp` cluster)

**Q6. Single-node cluster won't run app pods (control-plane taint). Remove it + verify.**
```bash
kubectl taint nodes cp node-role.kubernetes.io/control-plane:NoSchedule-
kubectl describe node cp | grep -A3 Taints      # expect: Taints: <none>
```

**Q7. Taint `cp` with `env=prod:NoSchedule`, prove a plain nginx pod stays Pending.**
```bash
kubectl taint nodes cp env=prod:NoSchedule
kubectl run nginx --image=nginx
kubectl describe pod nginx | grep -A5 Events     # untolerated taint {env=prod}
kubectl delete pod nginx
kubectl taint nodes cp env=prod:NoSchedule-      # cleanup
```

**Q8. Label `cp` `disktype=ssd` and require it via nodeSelector.**
```bash
kubectl label nodes cp disktype=ssd
```
```yaml
spec:
  nodeSelector:
    disktype: ssd
  containers:
  - name: web
    image: nginx
```
Exam speed: `kubectl run web --image=nginx --dry-run=client -o yaml > web.yaml`,
then add the `nodeSelector`.

Back to [domain index](README.md) · [repo index](../../README.md).
