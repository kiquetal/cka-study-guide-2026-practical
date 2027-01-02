# Helm and Kustomize: two ways to customize Kubernetes YAML

🎯 **Exam scope:** Cluster Architecture (25%), "use Helm and Kustomize to install cluster
components". The task is likely to hand you a chart repo or a directory and ask you to install
or change something. Speed with a handful of commands decides it.

**Verification status (2027-01-01)**
- **Kustomize:** the example in [`labs/kustomize/`](labs/kustomize/) was built on the host with
  `kubectl kustomize` (kubectl v1.30, Kustomize v5.0.4). The output below is real.
- **Helm, offline commands** (`create`, `lint`, `template`, `show values`): run on the host
  with Helm v4.1.0. Output real.
- **Run on the kubeadm lab (2027-01-02, Helm v4.1.0, Kubernetes v1.37.1):** `helm install`, `upgrade`,
  `history`, `get values`, `rollback` with the `examples/hello-world` chart. Findings are in the
  lab file. A rollback creates a new revision; an upgrade without `--reuse-values` resets unset
  values to the chart defaults (`replicaCount` fell back to 1).
- **Not run yet:** `helm uninstall`, `kubectl apply -k`. Marked *(not run)*.
- Host Helm is **v4.1.0**. I did not verify which Helm major version the exam uses. The commands
  in this note are the common ones; check `helm --help` if a flag is rejected.

---

## 1. The problem both solve

You have YAML that works, but each environment needs small differences: a namespace, an image
tag, the replica count, a resource limit. Copy-pasting YAML per environment rots.

```
                    ┌─────────────────────────────────────────────┐
  Kustomize:        │ plain YAML (base)  +  patches (overlay)     │ ──▶ final YAML
  "patch it"        └─────────────────────────────────────────────┘
                    ┌─────────────────────────────────────────────┐
  Helm:             │ templates {{ }}    +  values (yours)        │ ──▶ final YAML
  "fill it in"      └─────────────────────────────────────────────┘
```

Both end by producing ordinary Kubernetes YAML. The cluster never knows which tool made it.

## 2. Kustomize

Built into `kubectl`. No install, no templates. You keep a **base** of normal manifests and an
**overlay** says what to change.

```
 labs/kustomize/
 ├ base/                      ← normal, working YAML
 │  ├ deployment.yaml
 │  ├ service.yaml
 │  └ kustomization.yaml      ← resources: [deployment.yaml, service.yaml]
 └ overlays/
    ├ dev/kustomization.yaml  ← base + namespace dev + prefix dev-
    └ prod/
       ├ kustomization.yaml   ← base + namespace, prefix, replicas, image tag, labels, patch, generator
       └ resources-patch.yaml ← a partial Deployment merged over the base
```

### Commands

```bash
kubectl kustomize labs/kustomize/overlays/prod   # PRINT the result. Changes nothing. Look before you apply.
kubectl apply -k labs/kustomize/overlays/prod    # build and apply in one step   (not run)
kubectl delete -k labs/kustomize/overlays/prod   # remove the same objects        (not run)
```

`-k` means "this argument is a directory with a `kustomization.yaml`". It is not `-f`.

### What the prod overlay did (real output, trimmed)

Input base Deployment: `web`, `replicas: 2`, image `nginx:1.26`, namespace unset.

```
 kind: ConfigMap   name: prod-web-config-dfk4bdbtkk   namespace: prod   labels: env=prod   ← generated
 kind: Service     name: prod-web                     namespace: prod   labels: env=prod
 kind: Deployment  name: prod-web                     namespace: prod   labels: env=prod
   replicas: 5                       ← replicas: [{name: web, count: 5}]
   image: nginx:1.27                 ← images: [{name: nginx, newTag: "1.27"}]
   resources: requests cpu 100m, memory 64Mi; limits memory 128Mi   ← the patch
```

### Fields you will use

| Field | Does | Note |
|-------|------|------|
| `resources` | what to build: files, or a base directory | required |
| `namespace` | sets the namespace on every object | |
| `namePrefix` / `nameSuffix` | `web` becomes `prod-web` | Kustomize also updates references to a renamed object (for example a ConfigMap name used inside a Deployment). Label selectors are not names, so they stay as they are |
| `images` | change an image name, tag or digest by image name | no patch needed |
| `replicas` | set replica count by workload name | |
| `labels` | add labels (`includeSelectors: false` keeps selectors untouched) | `commonLabels` is the old form, prefer `labels` |
| `patches` | merge a partial YAML (or JSON patch) over an object | matched by kind + name |
| `configMapGenerator` / `secretGenerator` | make a ConfigMap or Secret from literals or files | name gets a **hash suffix** (`-dfk4bdbtkk`) |

**The hash suffix matters.** When the content changes, the name changes, so Deployments that
reference it roll out automatically. Kustomize rewrites those references for you.

### Gotchas

- `kubectl kustomize <dir>` needs a `kustomization.yaml` **in that directory**. The error
  "no kustomization file found" means wrong path.
- `resources: [../../base]` points to a **directory**, not a file.
- `patches: - path:` is a relative path from the overlay directory.
- `kubectl` has its own built-in Kustomize version, often older than the standalone tool. A newer
  field can be rejected. Check with `kubectl version --client` (it prints the Kustomize version).

## 3. Helm

Helm is a **package manager** for Kubernetes. It is the tool to install other people's software
(ingress controllers, metrics-server, Calico, cert-manager).

```
 chart    = a package: templates + default values        (a folder or a .tgz)
 values   = the settings you override                     (--set k=v  or  -f myvalues.yaml)
 release  = one installed copy of a chart in a cluster    (has a name, a namespace, a revision)
 repo     = a web server that lists charts                (helm repo add)
```

```
 chart/                      helm template / install
 ├ Chart.yaml               ┌───────────────────────────────────────────┐
 ├ values.yaml   ─────────▶ │ templates/*.yaml  +  values  ──▶ final YAML ──▶ cluster
 └ templates/               └───────────────────────────────────────────┘
      deployment.yaml  ("replicas: {{ .Values.replicaCount }}")
```

### Commands (the offline ones were run)

```bash
# --- find and inspect a chart ---
helm repo add <name> <url>                  # register a repo               (needs network)
helm repo update                            # refresh the list
helm search repo <keyword>                  # find charts
helm show values <repo/chart>               # the settings you can change    (verified with a local chart)

# --- render without a cluster (safe, verified) ---
helm create demo                            # scaffold a sample chart
helm lint demo                              # check it:  "1 chart(s) linted, 0 chart(s) failed"
helm template rel demo --set replicaCount=3 --set image.tag=1.27
#   → real output had:  kind: Deployment   replicas: 3   image: "nginx:1.27"

# --- run it in a cluster (not run) ---
helm install rel <repo/chart> -n web --create-namespace --set replicaCount=3
helm install rel <repo/chart> -f myvalues.yaml         # values from a file
helm install rel <repo/chart> --dry-run                # render + validate against the cluster, no install
helm list -A                                           # all releases, all namespaces
helm status rel -n web                                 # state of one release
helm get values rel -n web                             # the values you overrode
helm upgrade rel <repo/chart> --set replicaCount=5 -n web
helm history rel -n web                                # revisions
helm rollback rel 1 -n web                             # go back to revision 1
helm uninstall rel -n web                              # remove the release
```

- `--set a.b=c` sets a nested value (`image.tag`). For many values, use `-f values.yaml`.
- A release belongs to a **namespace**. Forgetting `-n` is the most common "I cannot find my
  release" problem: use `helm list -A`.
- Helm keeps release data as Secrets in the release's namespace (`kubectl get secret -n web`
  shows `sh.helm.release.v1...`). This is how `history` and `rollback` work. Not run.

### Decoder: what goes in `<rel>`, `<repo/chart>` and `<ns>`

```
 helm upgrade  hw   examples/hello-world   -n hw    --reuse-values --set replicaCount=3
               │    │        │              │
               │    │        │              └ NAMESPACE where the release lives
               │    │        └ CHART  = <repo>/<chart>
               │    └ REPO name (you chose it in: helm repo add examples <url>)
               └ RELEASE name (you chose it in: helm install hw ...)
```

| Placeholder | Meaning | You choose it when... | Lab value | How to find it later |
|-------------|---------|------------------------|-----------|----------------------|
| `<rel>` | release = one installed copy | `helm install <rel> ...` | `hw` | `helm list -A` (first column) |
| `<repo>` | the chart repo's nickname | `helm repo add <repo> <url>` | `examples` | `helm repo list` |
| `<chart>` | the package inside the repo | (the repo decides) | `hello-world` | `helm search repo <repo>` |
| `<repo/chart>` | both, joined by `/` | | `examples/hello-world` | `helm search repo <keyword>` (NAME column) |
| `<ns>` | namespace of the release | `-n <ns>` at install | `hw` | `helm list -A` (second column) |

- **Where each appears:** `install`, `upgrade` need `<rel>` and `<repo/chart>`. `list`, `status`,
  `history`, `get values`, `rollback`, `uninstall` need only `<rel>` (and `-n <ns>`).
- **The release name shows up in the objects it creates:** Deployment `hw-hello-world` =
  `<rel>-<chart>` (seen on the lab).
- **Same chart, many releases:** `helm install a examples/hello-world` and
  `helm install b examples/hello-world` are two independent releases.
- **"I cannot find my release":** you forgot `-n`. Run `helm list -A`.

## 4. Side by side

| | Kustomize | Helm |
|---|-----------|------|
| Works by | patching plain YAML | templates + values |
| Install needed | no (inside `kubectl`) | yes (`helm` binary) |
| Tracks what is installed | no (use Git) | yes (releases, revisions) |
| Rollback | no built-in | `helm rollback` |
| Best for | your own manifests, per-environment differences | installing third-party software |
| Can combine | `helm template ... \| kubectl apply -f -`, or run Kustomize on Helm's rendered output | |
| Preview before apply | `kubectl kustomize <dir>` | `helm template` / `--dry-run` |

**Rule of thumb:** third-party software → Helm. Your own app in several environments → Kustomize.
Many teams use both.

## 5. Exam-speed card

```
 Given a DIRECTORY with kustomization.yaml → kubectl kustomize <dir> (look), then kubectl apply -k <dir>
 Given a CHART REPO + chart name           → helm repo add ; helm repo update ; helm search repo
                                             helm show values <chart>  (find the setting)
                                             helm install <rel> <chart> -n <ns> --create-namespace --set ...
 "What is installed?"                      → helm list -A
 "Change a setting"                        → helm upgrade <rel> <chart> --set ... (or --reuse-values)
 "Undo"                                    → helm history <rel> ; helm rollback <rel> <rev>
 Something odd                             → helm template / --dry-run first, read the YAML
```

- On the exam, the docs (helm.sh and kubernetes.io) may be open. Confirm which sites are allowed
  on the current candidate handbook.
- `helm upgrade` without `--reuse-values` resets unspecified values to the chart defaults. Pass the
  values you want to keep (`-f` or `--reuse-values`). **Seen on the lab:** the upgrade with only
  `--set image.tag=1.27` took `replicaCount` from 3 back to the default 1.
- Helm v4.1.0 also has `--reset-then-reuse-values` (new chart defaults, then your last values, then
  your overrides). Check `helm upgrade --help`.

## 6. Self-test

1. What does `kubectl kustomize <dir>` do, and what does `-k` on `apply` mean?
2. Name three things an overlay can change without editing the base.
3. Why does a generated ConfigMap name end in a hash?
4. What is the difference between a chart, a release and a values file?
5. How do you see what Helm *would* install without installing it? (Two ways.)
6. A release is "missing". What is the first command you run?

Hands-on steps to type from memory: [`labs/03-helm-kustomize-practice.md`](labs/03-helm-kustomize-practice.md).

Back to [cluster architecture README](README.md) · [INDEX](../../INDEX.md).
