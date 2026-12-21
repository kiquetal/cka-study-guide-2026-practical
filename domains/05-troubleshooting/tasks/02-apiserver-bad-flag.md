# Task 02 — `kubectl` refused: typo in a kube-apiserver flag

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot cluster components**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp)

> Solved live on 2026-12-08. The "Path I actually took" section is the real
> sequence, including the side problem, so the reasoning can be replayed.

---

## Setup — break it  _(run on: cp)_

```bash
sudo mkdir -p /root/.lab-backup
sudo cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/.lab-backup/kube-apiserver.yaml
sudo sed -i 's#--authorization-mode=Node,RBAC#--authorization-modes=Node,RBAC#' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

Wait ~60s. Keep the backup **outside** `/etc/kubernetes/manifests/`: the kubelet runs
every manifest it finds in that folder. Best done by someone else, so you don't know
the cause.

## Task

> On `cp`, `kubectl get nodes` returns
> `The connection to the server 192.168.56.10:6443 was refused`.
> Find the cause and get `kubectl` working again.

## Check

```bash
kubectl get nodes          # on cp → all three nodes Ready
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Where | Command | What I saw | What it told me |
|---|-------|---------|-----------|-----------------|
| 1 | cp | `kubectl get nodes` | `connection to the server 192.168.56.10:6443 was refused` | right IP (proved in task 01), so nothing listens on 6443: the API server is down or keeps dying. Not a network problem. |
| 2 | cp | `systemctl status kubelet` | `active (running)` | the kubelet is up, so it *is* trying to start the API server static pod. The pod itself fails. |
| 3 | cp | `sudo ls /var/log/pods/` | `kube-system_kube-apiserver-cp_<uid>` | the kubelet saves every container's output here, readable without `kubectl` or `crictl`. |
| 4 | cp | `sudo tail /var/log/pods/kube-system_kube-apiserver-cp_*/kube-apiserver/*.log` | nothing / "No such file" | ⚠️ **Side problem:** `/var/log/pods` is root-only (`drwxr-x---`). The `*` is expanded by the `vagrant` shell **before** `sudo` runs, so it isn't replaced. Fix: `sudo -i` first, or `sudo bash -c '...'`. |
| 5 | cp (root) | `tail /var/log/pods/kube-system_kube-apiserver-cp_*/kube-apiserver/*.log` | `Error: unknown flag: --authorization-modes` | **the real cause.** File was `5.log` = 5th restart. |
| 6 | cp | `grep -n authorization /etc/kubernetes/manifests/kube-apiserver.yaml` | `17:    - --authorization-modes=Node,RBAC` | the bad line in the static-pod manifest. Correct name is singular: `--authorization-mode`. |
| 7 | cp | `sed -i 's/--authorization-modes=/--authorization-mode=/' /etc/kubernetes/manifests/kube-apiserver.yaml` | — | no restart needed: the kubelet watches the folder and recreates the pod. |
| 8 | cp | `kubectl get nodes` (after ~30–60s) | all `Ready` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
# cp, as root
sed -i 's/--authorization-modes=/--authorization-mode=/' /etc/kubernetes/manifests/kube-apiserver.yaml
# wait 30–60s
kubectl get nodes
```

</details>

## Reset  _(run on: cp, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

---

## Lessons

- ⭐ **Key lesson: the API server's settings live in one file on `cp`,
  `/etc/kubernetes/manifests/kube-apiserver.yaml`.** It's a static pod: the kubelet
  reads that YAML from disk and runs it. No API object or `kubectl edit` is involved.
  Every flag is in that file, so that's where you fix it. The same applies to the
  other control-plane components:
  ```
  /etc/kubernetes/manifests/
    kube-apiserver.yaml            ← API server flags (this task)
    etcd.yaml
    kube-controller-manager.yaml
    kube-scheduler.yaml
  ```
  Save the file and the kubelet recreates the pod by itself.
- **API server down → `kubectl` is useless. Go to the node.**
  ```
  kubectl "connection refused" on 6443   → API server not listening
  systemctl status kubelet = active      → kubelet tries; the static pod itself fails
  /var/log/pods/<ns>_<pod>_<uid>/<container>/N.log → the component's own error
  grep the flag in /etc/kubernetes/manifests/kube-apiserver.yaml → fix → wait
  ```
- **`/var/log/pods` works without `crictl`.** Folder = `<namespace>_<pod>_<uid>`, one
  subfolder per container, `N.log` = restart number N. (`crictl` isn't installed on
  this lab; `ctr` is. On the exam `crictl ps -a` + `crictl logs <id>` also work.)
- **`sudo` + `*` on a root-only folder fails silently.** Your shell expands the glob,
  not sudo. Use `sudo -i` or `sudo bash -c '...'`.
- **Static pods restart themselves** when you save the manifest. Don't `kubectl delete`
  them (and you can't here: the API is down).
- **Never keep a backup copy inside `/etc/kubernetes/manifests/`** — the kubelet would
  try to run it as a second pod.
- **Correct flag names:** the kube-apiserver reference on kubernetes.io (allowed in the
  exam) lists every flag. Unknown flag = typo or removed flag.

## Reference — read a control-plane component's log without the API

```bash
sudo -i
ls /var/log/pods/ | grep -E 'apiserver|etcd|scheduler|controller'
tail -n 20 /var/log/pods/kube-system_kube-apiserver-cp_*/kube-apiserver/*.log
# with crictl (if installed):
crictl ps -a | grep kube-apiserver
crictl logs <container-id>
# the kubelet's view of why the static pod fails:
journalctl -u kubelet -n 50 --no-pager | grep -i apiserver
```

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §2, §5 ·
diagram [`../diagrams/06-apiserver-down.png`](../diagrams/06-apiserver-down.png) ·
[`../../01-cluster-architecture/notes-interacting-with-control-plane.md`](../../01-cluster-architecture/notes-interacting-with-control-plane.md) ·
[`01-kubelet-wrong-api-port.md`](01-kubelet-wrong-api-port.md).

Back to [domain index](../README.md).
