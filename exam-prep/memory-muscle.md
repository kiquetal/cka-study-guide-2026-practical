# memory-muscle.md — compact one-liners to drill into reflex (exam d-day)

🎯 Cross-domain speed reference. One line per command: **what it does → the command**.
Goal: zero thinking on exam day. Drill until your fingers type these without you.

> How to use: cover the right column, read the left, type it from memory. Repeat
> daily. The exam is 2h/~17 tasks — seconds saved here add up to a passed task.

---

## Setup first (do this at the START of the exam, once)

| Goal | Line |
|------|------|
| Alias + enable completion (saves thousands of keystrokes) | `alias k=kubectl; source <(kubectl completion bash); complete -o default -F __start_kubectl k` |
| Fast dry-run → yaml var | `export do="--dry-run=client -o yaml"` |
| Verify hand-written YAML with the real API server (nothing saved) | `k apply --dry-run=server -f x.yaml` (client mode passes bad values, missing namespaces, typo fields) |
| Fast force-delete var | `export now="--force --grace-period=0"` |
| Set namespace for the task (stop typing -n) | `k config set-context --current --namespace=<ns>` |

## Context / kubeconfig (know where you are)

| Goal | Line |
|------|------|
| Which cluster am I on? | `k config current-context` |
| List all contexts | `k config get-contexts` |
| Switch cluster | `k config use-context <ctx>` |
| See active cluster+user+ns only | `k config view --minify` |
| Use a specific kubeconfig for one cmd | `k --kubeconfig <file> get nodes` |
| Rename a context | `k config rename-context <old> <new>` |

> **Context model (memorize):** a *context* = *cluster + user + namespace*.
> Name convention `<user>@<cluster>`. `kubeadm init` makes
> `kubernetes-admin@kubernetes` by default.

## Generate YAML fast (never hand-write boilerplate)

| Goal | Line |
|------|------|
| Pod manifest | `k run nginx --image=nginx $do > pod.yaml` |
| Deployment manifest | `k create deploy web --image=nginx --replicas=3 $do > deploy.yaml` |
| Service (ClusterIP) for a deploy | `k expose deploy web --port=80 $do > svc.yaml` |
| Job / CronJob | `k create job j --image=busybox $do -- sleep 5` / `k create cronjob c --image=busybox --schedule="*/1 * * * *" $do -- date` |
| ConfigMap / Secret | `k create cm cfg --from-literal=k=v $do` / `k create secret generic s --from-literal=p=x $do` |
| Role / RoleBinding | `k create role r --verb=get,list --resource=pods $do` / `k create rolebinding rb --role=r --user=jane $do` |
| ServiceAccount | `k create sa build $do` |

## Inspect / debug (the -o wide + describe reflex)

| Goal | Line |
|------|------|
| Where did it land / what IP | `k get pods -o wide` |
| Everything in a ns | `k get all -n <ns>` |
| Why is it broken (events at bottom) | `k describe pod <p>` |
| Logs (prev crash) | `k logs <p> --previous` |
| Shell into a pod | `k exec -it <p> -- sh` |
| Sort pods by restarts | `k get pods -A --sort-by=.status.containerRestarts` |
| One field via jsonpath | `k get po <p> -o jsonpath='{.status.podIP}'` |
| Watch until Ready | `k get pods -w` |

## Troubleshooting (30% — highest weight, drill hardest)

| Goal | Line |
|------|------|
| Node not Ready — kubelet logs | `journalctl -u kubelet -f` |
| Node not Ready — kubelet status | `systemctl status kubelet` |
| Control-plane static pods (on cp) | `ls /etc/kubernetes/manifests/` |
| Is the API server up (crictl) | `sudo crictl ps | grep apiserver` |
| No `crictl` on the node? (lab `cp` has none): running / all containers | `sudo ctr -n k8s.io tasks ls` / `sudo ctr -n k8s.io containers ls` (needs `-n k8s.io`) |
| Container logs without `crictl` or the API | `sudo cat /var/log/containers/<pod>_<ns>_<container>-<id>.log` |
| API server up without any runtime tool | `ps aux \| grep kube-apiserver` / `sudo ss -tlnp \| grep 6443` |
| Service has no endpoints? (selector bug) | `k get endpoints <svc>` |
| Can this SA/user do X? | `k auth can-i <verb> <resource> --as=<user>` |
| Resource usage | `k top nodes` / `k top pods` |

### systemd: kubelet and containerd (on the node)

| Goal | Line |
|------|------|
| Edited a **unit file or drop-in** (`10-kubeadm.conf`) | `sudo systemctl daemon-reload && sudo systemctl restart kubelet` |
| Edited kubelet `config.yaml` or `kubeadm-flags.env` | `sudo systemctl restart kubelet` (no daemon-reload, those are not unit files) |
| Status says "unit file changed on disk" | you forgot `daemon-reload` |
| See the unit plus all drop-ins and their paths | `systemctl cat kubelet` |
| Start now and on every boot | `sudo systemctl enable --now kubelet` |
| Running? Starts at boot? | `systemctl is-active kubelet` / `systemctl is-enabled kubelet` |
| Last 50 log lines / follow / recent only | `journalctl -u kubelet --no-pager -n 50` / `-f` / `--since "10 min ago"` |
| Restart the runtime | `sudo systemctl restart containerd` (config: `/etc/containerd/config.toml`) |
| Edited a static pod manifest | no systemctl: the kubelet notices. To force it, move the file out and back |
| Failed unit, list what is broken | `systemctl --failed` |

> Rule: **unit file changed, `daemon-reload` first**. Only settings the unit reads (config file,
> env file) need just a `restart`.

### netshoot / network test pod

Detail: [`notes-netshoot.md`](../domains/03-services-networking/notes-netshoot.md). Not yet run on the lab.

| Goal | Line |
|------|------|
| Throwaway toolbox pod | `k run tmp --rm -it --image=nicolaka/netshoot --restart=Never -- bash` |
| Fallback if the image cannot be pulled | `k run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh` |
| Debug inside a broken pod | `k debug -it <pod> --image=nicolaka/netshoot --target=<container>` |
| Look at a node's network | `k debug node/worker1 -it --image=nicolaka/netshoot` |
| Test ladder: DNS, Service, pod IP | `nslookup web` → `wget -qO- -T2 http://web` → `wget -qO- -T2 http://<pod-ip>` |

## RBAC — create, then prove with `auth can-i`

| Goal | Line |
|------|------|
| Role (apps + core in one go) | `k create role rs-and-pods --verb=get,list,watch --resource=replicasets.apps,pods -n dev` |
| Bind it to a user | `k create rolebinding jane-rs --role=rs-and-pods --user=jane -n dev` |
| Bind it to a ServiceAccount | `k create rolebinding build-rs --role=rs-and-pods --serviceaccount=dev:build -n dev` |
| Cluster-wide | `k create clusterrole node-reader --verb=get,list --resource=nodes` / `k create clusterrolebinding jane-nodes --clusterrole=node-reader --user=jane` |
| Which API group is a resource in? | `k api-resources \| grep -E 'NAME\|replicasets\|pods'` (`apps/v1` vs `v1` = core `""`) |
| See the REST path kubectl calls (core `/api/v1`, named `/apis/<group>/<ver>`) | `k get deploy -n kube-system -v=6 2>&1 \| grep GET \| tail -1` |
| List kinds in one group / cluster-wide kinds | `k api-resources --api-group=apps` / `k api-resources --namespaced=false` |
| List subresources (`pods/log`, `pods/exec`, `deployments/scale`) | `k get --raw /api/v1 \| grep -o '"name":"[a-z/]*"'` (`/apis/apps/v1` for the apps group) |
| Role for logs / exec (not covered by `pods`) | `resources: ["pods/log"]` verb `get` ; `resources: ["pods/exec"]` verb `create` |
| Can I? | `k auth can-i create pods` |
| Am I cluster-admin? | `k auth can-i '*' '*'` |
| Can jane? (allowed → yes) | `k auth can-i list replicasets.apps --as=jane -n dev` |
| Can jane? (not granted → no) | `k auth can-i delete pods --as=jane -n dev` |
| Can a ServiceAccount? | `k auth can-i list pods --as=system:serviceaccount:dev:build -n dev` |
| Can jane read logs? (a subresource) | `k auth can-i get pods --subresource=log --as=jane -n dev` |
| Can jane exec? | `k auth can-i create pods --subresource=exec --as=jane -n dev` |
| Everything jane can do (subresources are separate rows) | `k auth can-i --list --as=jane -n dev` |
| Can a group? | `k auth can-i list pods --as=jane --as-group=devs -n dev` |
| Everything jane can do | `k auth can-i --list --as=jane -n dev` |
| Script check (exit 0 = yes) | `k auth can-i get pods --as=jane -n dev --quiet; echo $?` |
| Token for a ServiceAccount (no Secret since v1.24) | `k -n dev create token build --duration=10m` |
| Who am I / who is this identity? | `k auth whoami` / `k auth whoami --as=jane` |
| Which bindings name an SA? | `k get rolebindings,clusterrolebindings -A -o wide \| grep -E 'NAME\|dev/build'` |
| Everything an SA can do | `k auth can-i --list --as=system:serviceaccount:dev:build -n dev` |

> Always pass `-n` for namespaced checks. `apiGroups: ["core"]` is wrong; core is `""`.

### Role fast: dry-run, edit, apply (when one `create role` line is not enough)

`k create role` splits the rules by API group for you (core `""` and `apps` become two
rules). Generate the file, change what the task needs, apply, then prove it.

```bash
# 1. generate (nothing is created; -n is saved in the file)
k create role dev-role --verb=get,list --resource=pods,deployments.apps -n dev $do > role.yaml
# 2. edit: change verbs, add a rule, add resourceNames
vim role.yaml
# 3. apply
k apply -f role.yaml
# 4. bind (same trick for the binding) and prove it
k create rolebinding dev-rb --role=dev-role --user=jane --serviceaccount=dev:build -n dev
k auth can-i list deployments.apps --as=jane -n dev       # yes
k auth can-i delete pods --as=jane -n dev                 # no
```

What `$do` printed on the lab (v1.37), the part you edit:

```yaml
rules:
- apiGroups: [""]          # core group: pods
  resources: [pods]
  verbs: [get, list]
- apiGroups: [apps]        # apps group: deployments
  resources: [deployments]
  verbs: [get, list]
```

| Change the task wants | Do this |
|---|---|
| different verbs per resource | edit the `verbs:` of that rule, or run `create role` twice with different verbs and merge |
| only one named object | add `--resource-name=web` (writes `resourceNames: [web]`), or add it by hand |
| a subresource (`pods/log`) | `--resource=pods/log` |
| all verbs / all resources | `--verb='*' --resource='*'` |
| cluster-wide instead of namespaced | `create clusterrole` + `create clusterrolebinding`, no `-n` |
| role exists, add one more rule | `k edit role dev-role -n dev` and append a rule |

- `--resource=<name>.<group>` (`deployments.apps`) picks the right `apiGroups` for you.
  Not sure of the group? `k api-resources | grep -E 'NAME|deployments'`.
- `--dry-run=client` also prints `namespace: dev` for a namespace that does not exist. It
  is only checked on apply.
- A `RoleBinding` can take `--user`, `--group` and `--serviceaccount=<ns>:<name>` in one
  command (repeat the flag for several subjects).
- Faster than editing a file when it is one tiny change:
  `k create role r --verb=get --resource=pods -n dev` then `k edit role r -n dev`.

## Nodes / scheduling

| Goal | Line |
|------|------|
| Cordon (no new pods, running pods stay) | `k cordon <node>` |
| Drain for maintenance (cordon + evict) | `k drain <node> --ignore-daemonsets --delete-emptydir-data` |
| Uncordon (allow new pods; nothing moves back) | `k uncordon <node>` |
| Drain hangs on a PDB / see what it would do | `k drain <node> --ignore-daemonsets --timeout=30s` / `--dry-run=client` |
| Is a node cordoned? | `k get nodes` (`SchedulingDisabled`) / `k describe node <n> \| grep -E 'Taints\|Unschedulable'` |
| Drain error: `DaemonSet-managed Pods` | add `--ignore-daemonsets` |
| Drain error: `local storage` | add `--delete-emptydir-data` |
| Drain error: `declare no controller` | add `--force` (those pods are lost for good) |
| Drain error: `violate the pod's disruption budget` | scale up, relax the PDB, or last resort `--disable-eviction` |
| Taint NoSchedule vs NoExecute | `NoSchedule` = block new pods; `NoExecute` = block new + evict running ones without a toleration |
| Taint / untaint | `k taint nodes <n> key=val:NoSchedule` / `...:NoSchedule-` |
| Label a node | `k label node <n> disk=ssd` |

## kubeadm cluster lifecycle (25%)

| Goal | Line |
|------|------|
| Fresh worker join command (on cp) | `kubeadm token create --print-join-command` |
| Join a worker (on worker) | `sudo kubeadm join <API>:6443 --token ... --discovery-token-ca-cert-hash sha256:...` |
| Reset a node to redo a join | `sudo kubeadm reset -f` |
| Token expired / list tokens | `kubeadm token list` / `kubeadm token create --print-join-command` |
| Recompute the CA hash | `openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt \| openssl rsa -pubin -outform der 2>/dev/null \| openssl dgst -sha256 -hex \| sed 's/^.* //'` |
| Join another control-plane node | `kubeadm init phase upload-certs --upload-certs`, then join with `--control-plane --certificate-key <key>` |
| Remove a worker (order matters) | `k drain <n> --ignore-daemonsets --delete-emptydir-data` → `k delete node <n>` → on the node `sudo kubeadm reset -f` |
| Upgrade plan | `sudo kubeadm upgrade plan` |
| Which kube packages are frozen? | `apt-mark showhold` |
| Upgrade a held package | `apt-mark unhold kubeadm && apt-get update && apt-get install -y kubeadm='1.37.4-*' && apt-mark hold kubeadm` |
| Error "Held packages were changed" | you forgot `apt-mark unhold` |
| etcd: which version to match | `grep image: /etc/kubernetes/manifests/etcd.yaml` |
| etcd: test the connection first | `etcdctl --endpoints=https://127.0.0.1:2379 --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key member list` |
| etcd snapshot save (server, needs certs) | `etcdctl <same flags> snapshot save /opt/backup/etcd-snap.db` |
| etcd snapshot verify (file, no certs) | `etcdutl snapshot status /opt/backup/etcd-snap.db -w table` |
| etcd snapshot restore (file, no certs) | `etcdutl snapshot restore /opt/backup/etcd-snap.db --data-dir /var/lib/etcd-restore` |
| use the restored data | `vim /etc/kubernetes/manifests/etcd.yaml` → `etcd-data` hostPath only |
| restart the apiserver after a restore | `mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 15 && mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/` |
| etcdctl hangs with no error | add `--dial-timeout=5s` (missing/wrong TLS flags) |

## Helm and Kustomize

Detail: [`notes-helm-kustomize.md`](../domains/01-cluster-architecture/notes-helm-kustomize.md). Install, upgrade, rollback run on the lab 2027-01-02; `apply -k` not yet.

| Goal | Line |
|------|------|
| Kustomize: print the result, change nothing | `k kustomize <dir>` |
| Kustomize: build and apply / delete | `k apply -k <dir>` / `k delete -k <dir>` |
| Helm: add repo, refresh, find a chart | `helm repo add <n> <url>` / `helm repo update` / `helm search repo <kw>` |
| Helm: which settings can I change? | `helm show values <repo/chart>` |
| Helm: preview without installing | `helm template <rel> <chart> --set k=v` / `helm install ... --dry-run` |
| Helm: install into a new namespace | `helm install <rel> <repo/chart> -n <ns> --create-namespace --set k=v` (or `-f values.yaml`) |
| Helm: what is installed (all namespaces) | `helm list -A` |
| Helm: change ONE setting, keep the rest | `helm upgrade <rel> <repo/chart> -n <ns> --reuse-values --set k=v` (without it, unset values reset to the chart defaults) |
| Helm: see what is currently set | `helm get values <rel> -n <ns>` |
| Helm: history, undo | `helm history <rel> -n <ns>` / `helm rollback <rel> <rev> -n <ns>` |
| Helm: remove | `helm uninstall <rel> -n <ns>` |
| Helm: what did I override? | `helm get values <rel> -n <ns>` |

### Helm name decoder (drill: cover the right column)

```
 helm upgrade  hw   examples/hello-world   -n hw   --reuse-values --set k=v
               rel  repo / chart           ns
```

| Word in the command | Means | Find it with |
|---------------------|-------|--------------|
| `<rel>` (`hw`) | the release you installed | `helm list -A` (1st column) |
| `<repo>` (`examples`) | the repo nickname | `helm repo list` |
| `<chart>` (`hello-world`) | the package in that repo | `helm search repo <repo>` |
| `<repo/chart>` | used by `install` and `upgrade` | `helm search repo <keyword>` |
| `-n <ns>` | the release's namespace | `helm list -A` (2nd column) |

> `install` and `upgrade` need `rel` + `repo/chart`. Everything else (`status`, `history`,
> `get values`, `rollback`, `uninstall`) needs only `rel` + `-n`.

## Metrics (`kubectl top`, HPA)

Detail: [`notes-troubleshooting.md` §6b](../domains/05-troubleshooting/notes-troubleshooting.md). Not yet run on the lab.

| Goal | Line |
|------|------|
| Install metrics-server | `k apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml` |
| Allow the kubelet self-signed cert (lab) | `k -n kube-system patch deploy metrics-server --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'` |
| Wait for it | `k -n kube-system rollout status deploy/metrics-server` |
| Is the Metrics API up? | `k get apiservice v1beta1.metrics.k8s.io` (AVAILABLE = True) |
| Why is it not Ready? | `k -n kube-system logs deploy/metrics-server \| tail` (`x509` = needs the flag) |
| Use it | `k top nodes` / `k top pods -A --sort-by=cpu` / `k top pod <p> --containers` |

## Storage (10%)

Detail: [`notes-storage-static-dynamic-modes.md`](../domains/04-storage/notes-storage-static-dynamic-modes.md). Commands below not yet run on the lab.


| Goal | Line |
|------|------|
| PVCs and their PVs/status | `k get pvc,pv` |
| Why PVC Pending (events) | `k describe pvc <name>` |
| StorageClasses | `k get sc` |
| Default class? (`(default)` next to the name) | `k get sc` |
| Make a class the default | `k patch sc <name> -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'` |
| Keep the data when the PVC goes | `k patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'` |
| Which PV does a PVC use? | `k get pvc <c> -o jsonpath='{.spec.volumeName}'` |
| PV says `Released`: why no rebind | Retain keeps the old `claimRef`; clear it or make a new PV |
| Fields of a PV/PVC | `k explain pv.spec` / `k explain pvc.spec` |

## Imperative time-savers

| Goal | Line |
|------|------|
| Scale | `k scale deploy web --replicas=5` |
| Set image (rollout) | `k set image deploy/web web=nginx:1.27` |
| Add / list / remove env var | `k set env deploy/web KEY=val` / `k set env deploy/web --list` / `k set env deploy/web KEY-` |
| Env from ConfigMap / Secret | `k set env deploy/web --from=configmap/cfg` / `--from=secret/s` |
| Rollout status / undo | `k rollout status deploy/web` / `k rollout undo deploy/web` |
| Edit live | `k edit deploy web` |
| Delete fast | `k delete pod <p> $now` |
| Apply from stdin | `k apply -f -` (then paste/heredoc) |

---

## Deployments: create, strategy, rollout, change-cause

Detail and ASCII: [`strategies/`](../domains/02-workloads-scheduling/strategies/README.md).
"Docs-verified, not yet run on the v1.37 lab."

| Goal | Line |
|------|------|
| Create a Deployment | `k create deploy web --image=nginx:1.26 --replicas=4` |
| Generate the YAML, edit, apply | `k create deploy web --image=nginx:1.26 --replicas=4 $do > web.yaml` |
| See the current strategy | `k describe deploy web \| grep -E 'StrategyType\|RollingUpdateStrategy'` |
| Tune the rollout (safe: no capacity loss) | `k patch deploy web -p '{"spec":{"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":1,"maxUnavailable":0}}}}'` |
| Switch to Recreate (must null the block) | `k patch deploy web -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'` |
| Record WHY before the rollout | `k annotate deploy/web kubernetes.io/change-cause="bump nginx to 1.27"` |
| Roll out the change | `k set image deploy/web nginx=nginx:1.27` |
| Watch it (exit 1 = deadline exceeded) | `k rollout status deploy/web` |
| History with the change-cause column | `k rollout history deploy/web` |
| Look at one revision | `k rollout history deploy/web --revision=2` |
| Undo / undo to a revision | `k rollout undo deploy/web` / `k rollout undo deploy/web --to-revision=1` |
| Pause, batch edits, resume | `k rollout pause deploy/web` / `k rollout resume deploy/web` |
| Restart all pods, same image | `k rollout restart deploy/web` |

- **change-cause** is the annotation `kubernetes.io/change-cause`. It fills the
  `CHANGE-CAUSE` column of `rollout history`. Without it the column shows `<none>`.
- Annotate **before** `set image`. The Deployment's annotation is copied onto the
  revision the change creates, so the new revision carries the new text. Annotating
  after the change: not verified, so don't rely on it.
- `--record` (the old way) is deprecated. Use the annotation.
- A change to `.spec.template` makes a new revision. `scale` and `annotate` on the
  Deployment itself do not.
- `maxSurge` rounds **up**, `maxUnavailable` rounds **down**, both cannot be `0`,
  defaults `25%` / `25%`.

---

## The 5 reflexes that save the most time

1. **`alias k=kubectl` + completion** — do it first, every exam.
2. **`$do` dry-run → edit → apply** — never hand-write YAML from scratch.
3. **`k config current-context` before any destructive command** — wrong cluster = lost task.
4. **`-o wide` then `describe`** — your universal "what's wrong" probe.
5. **Set the namespace once** (`set-context --namespace`) — stop typing `-n` all task.

> Allowed in the exam: **kubernetes.io docs**. Bookmark "kubeadm", "kubectl
> Cheat Sheet", and the jsonpath reference. Knowing *where* beats memorizing *all*.
