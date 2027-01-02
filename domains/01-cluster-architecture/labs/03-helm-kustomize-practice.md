# Lab 03: Helm and Kustomize practice (muscle memory)

🎯 **Exam scope:** Cluster Architecture (25%), "use Helm and Kustomize to install cluster
components". 🖥️ **Environment:** Part 1 needs no cluster. Part 2 needs the kubeadm lab
(`cp` + `worker1`). ⏱️ About 45 minutes. Theory: [`../notes-helm-kustomize.md`](../notes-helm-kustomize.md).

**Verification status (2027-01-01)**
- **Verified on the host:** every `kubectl kustomize` step, `helm create/lint/template/show values`,
  and the two chart repos below (they exist, `helm repo add` works, and the
  `--set 'args={--kubelet-insecure-tls}'` flag shows up in the rendered metrics-server container).
- **Run on the kubeadm lab (`cp`, Kubernetes v1.37.1, Helm v4.1.0, 2027-01-02):** 2.3 install, upgrade,
  rollback and the `--reuse-values` check. Results in the box under 2.3.
- **Not run yet:** `apply -k` (1.4), the metrics-server install (2.4), `helm uninstall`.
  If an output differs from what I describe, tell me and I'll fix the lab.

How to use it: **type every command yourself, do not copy-paste**. Then delete your work and
do it again faster. The point is the reflex.

---

## Step 0: safety check _(run on: host)_

Your `~/.kube/config` has real EKS contexts. Use the lab kubeconfig for this shell only.

```bash
export KUBECONFIG=~/.kube/cka-lab.config
kubectl config current-context        # must say kubernetes-admin@kubernetes, NOT an arn:aws:eks...
kubectl --request-timeout=10s get nodes    # Part 2 only. A timeout means the VMs are off.
alias k=kubectl
export do="--dry-run=client -o yaml"
```

---

# Part 1: Kustomize

## 1.1 Build a base _(no cluster)_

```bash
mkdir -p ~/kx/base ~/kx/overlays/prod && cd ~/kx
k create deploy web --image=nginx:1.26 --replicas=2 $do > base/deployment.yaml
k create service clusterip web --tcp=80:80 $do > base/service.yaml
cat > base/kustomization.yaml <<'EOF'
resources:
- deployment.yaml
- service.yaml
EOF
k kustomize base                       # prints both objects. Nothing applied.
```

**Check:** two objects out, `replicas: 2`, image `nginx:1.26`. The generated Service selector
should be `app: web`, matching the Deployment's pod labels.

## 1.2 Write the prod overlay _(no cluster)_

```bash
cat > overlays/prod/kustomization.yaml <<'EOF'
resources:
- ../../base
namespace: prod
namePrefix: prod-
replicas:
- name: web
  count: 5
images:
- name: nginx
  newTag: "1.27"
EOF
k kustomize overlays/prod
```

**Check:** names are `prod-web`, namespace `prod`, `replicas: 5`, image `nginx:1.27`. The base
files are unchanged (`cat base/deployment.yaml`).

## 1.3 Add a patch and a generated ConfigMap _(no cluster)_

```bash
cat > overlays/prod/resources-patch.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  template:
    spec:
      containers:
      - name: nginx
        resources:
          requests: {cpu: 100m, memory: 64Mi}
          limits: {memory: 128Mi}
EOF
cat >> overlays/prod/kustomization.yaml <<'EOF'
patches:
- path: resources-patch.yaml
configMapGenerator:
- name: web-config
  literals:
  - LOG_LEVEL=warn
EOF
k kustomize overlays/prod | less
```

**Check:** the Deployment has `resources:`, and there is a ConfigMap named `prod-web-config-<hash>`.
Change `LOG_LEVEL=warn` to `info` and build again. **The hash changes.** Why does that matter?

## 1.4 Apply it to the cluster _(run on: host, lab kubeconfig)_

```bash
k create ns prod                       # the overlay sets namespace prod, but does not create it
k apply -k overlays/prod
k get all,cm -n prod                   # pods Running? 5 of them
k get deploy prod-web -n prod -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'   # nginx:1.27
```

Change `count: 5` to `3`, then:

```bash
k diff -k overlays/prod                # shows what would change (exit code 1 = there is a diff)
k apply -k overlays/prod
k get pods -n prod                     # settle at 3
k delete -k overlays/prod              # removes everything the overlay created
k delete ns prod
```

**Check yourself:** Did `delete -k` remove the namespace? (It should not. Why?)

## 1.5 Repeat from memory

```bash
rm -rf ~/kx     # then redo 1.1 to 1.3 without looking. Target: under 5 minutes.
```

---

# Part 2: Helm

## 2.1 Offline warm-up _(no cluster)_

```bash
cd /tmp && helm create demo
helm lint demo                                   # "1 chart(s) linted, 0 chart(s) failed"
helm show values demo | head -20
helm template rel demo --set replicaCount=3 --set image.tag=1.27 | grep -E 'kind:|replicas:|image:'
```

**Check:** `replicas: 3` and `image: "nginx:1.27"` appear in the Deployment.

## 2.2 A repo and a chart _(needs network, no cluster)_

```bash
helm repo add examples https://helm.github.io/examples
helm repo update
helm search repo examples                        # examples/hello-world
helm show values examples/hello-world | head -15     # replicaCount, image.repository, image.tag ...
helm template hw examples/hello-world --set replicaCount=2 | grep -E 'kind:|replicas:|image:'
```

**Check:** two replicas, and the default image is `nginx:1.16.0` because `image.tag` is empty
and the chart falls back to its app version.

## 2.3 Install, inspect, upgrade, roll back _(run on: host, lab kubeconfig)_

```bash
helm install hw examples/hello-world -n hw --create-namespace --set replicaCount=2
helm list -A                                     # release hw, revision 1, in namespace hw
helm status hw -n hw
k get pods -n hw

helm upgrade hw examples/hello-world -n hw --set replicaCount=3 --set image.tag=1.27
helm history hw -n hw                            # revision 1 and 2
helm get values hw -n hw                         # only what YOU set
k get deploy -n hw -o wide                       # 3 replicas, nginx:1.27

helm rollback hw 1 -n hw
helm history hw -n hw                            # revision 3 = a copy of revision 1
k get deploy -n hw -o wide                       # back to 2 replicas, nginx:1.16.0
```

**Verified on the lab (2027-01-02, real output):**

```
 helm history hw -n hw
 REVISION  STATUS      DESCRIPTION
 1         superseded  Install complete
 2         superseded  Upgrade complete
 3         superseded  Rollback to 1          ← the rollback is a NEW revision that copies revision 1
 4         deployed    Upgrade complete       ← --set image.tag=1.27 only

 helm get values hw -n hw        →  USER-SUPPLIED VALUES:  image: {tag: "1.27"}
 kubectl get deploy -n hw -o wide →  hw-hello-world  1/1  image nginx:1.27
```

- Revision 3 is `deployed` after a rollback, and 1 and 2 become `superseded`.
- The upgrade without `--set replicaCount=...` went back to **1 replica** (the chart default).
  `helm upgrade` only keeps the values you pass in *that* command.
- To keep earlier values: `--reuse-values`, or a values file passed with `-f` every time.

**Check yourself:**
1. After the rollback, which revision number is current, and why is it not 1?
2. Run `helm upgrade hw examples/hello-world -n hw --set image.tag=1.27` (without
   `replicaCount`). How many replicas now, and why? (Hint: `--reuse-values`.)
3. Where does Helm store the release data? `k get secrets -n hw`.

```bash
helm uninstall hw -n hw
k delete ns hw
```

## 2.4 Stretch: install metrics-server with Helm (ties to chapter 5)

Only if metrics-server is **not** already installed (`k get apiservice v1beta1.metrics.k8s.io`).
It is cluster-wide, so do not install it twice.

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update
helm show values metrics-server/metrics-server | grep -n -A1 '^args'      # args: []
helm install ms metrics-server/metrics-server -n kube-system \
  --set 'args={--kubelet-insecure-tls}'
k -n kube-system rollout status deploy/metrics-server
k get apiservice v1beta1.metrics.k8s.io          # AVAILABLE True (give it ~1 minute)
k top nodes
```

The `--set 'args={...}'` line does what the JSON patch did in
[`notes-troubleshooting.md`](../../05-troubleshooting/notes-troubleshooting.md) §6b. Clean up
with `helm uninstall ms -n kube-system`.

## 2.5 Repeat from memory

Without looking: add the repo, find the chart, show its values, install into a new namespace,
upgrade one setting, list, roll back, uninstall. Target: under 5 minutes.

---

## Muscle-memory score card

| Drill | Target | Your time |
|-------|--------|-----------|
| Kustomize base + prod overlay from scratch (1.1 to 1.3) | < 5 min | |
| Preview + apply + delete an overlay | < 1 min | |
| Helm repo → install → upgrade → rollback → uninstall | < 5 min | |
| Install a chart and override one value | < 90 s | |

## Cleanup

```bash
rm -rf ~/kx /tmp/demo
helm repo remove examples metrics-server
unset KUBECONFIG                       # back to your default kubeconfig
```

Reference rows: [`memory-muscle.md`](../../../exam-prep/memory-muscle.md) ("Helm and Kustomize").
Back to [cluster architecture README](../README.md) · [INDEX](../../../INDEX.md).
