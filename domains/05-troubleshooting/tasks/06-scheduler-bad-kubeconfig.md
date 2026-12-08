# Task 06 — New pods stay `Pending`: kube-scheduler has a wrong `--kubeconfig` path

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot cluster components**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp)

> Solved live on 2026-12-08. Backlog item C3.

---

## Setup — break it  _(run on: cp)_

```bash
sudo mkdir -p /root/.lab-backup
sudo cp -a /etc/kubernetes/manifests/kube-scheduler.yaml /root/.lab-backup/
sudo sed -i 's#--kubeconfig=/etc/kubernetes/scheduler.conf#--kubeconfig=/etc/kubernetes/scheduler-x.conf#' \
  /etc/kubernetes/manifests/kube-scheduler.yaml
kubectl create deploy web --image=nginx --replicas=2
```

The kubelet restarts the static pod by itself. Best done by someone else, so you don't know the cause.

## Task

> The `web` Deployment's pods stay `Pending`. Make both `Running`.

## Check

```bash
kubectl get pods -n kube-system | grep scheduler    # 1/1 Running
kubectl get pods -l app=web                          # both Running
```

---

<details><summary><b>Path I actually took</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl logs -l app=web` | nothing | Pending pods have no container, so no logs. Dead end, not a clue. |
| 2 | `kubectl describe pod -l app=web` | `Node: <none>`, **no Events section** | nobody even tried to schedule. A scheduler that tried and failed would leave `FailedScheduling`. |
| 3 | `kubectl get pods -n kube-system` | `kube-scheduler-cp` `CrashLoopBackOff` | found the broken component. |
| 4 | `kubectl describe pod kube-scheduler-cp -n kube-system` | `BackOff`, `Started`, `Created` | restart loop only, no cause. (`DNSConfigForming` warning is unrelated noise.) |
| 5 | `kubectl logs kube-scheduler-cp -n kube-system` | `stat /etc/kubernetes/scheduler-x.conf: no such file or directory` | **the cause.** |
| 6 | `ls /etc/kubernetes/` + `sudo vim /etc/kubernetes/manifests/kube-scheduler.yaml` | real file is `scheduler.conf` | fix the `--kubeconfig=` path. |
| 7 | `kubectl get pods -n kube-system` / `-l app=web` | scheduler `Running`, web `Running` | fixed. Static pod restarted on its own. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
sudo sed -i 's#scheduler-x.conf#scheduler.conf#' /etc/kubernetes/manifests/kube-scheduler.yaml
kubectl get pods -l app=web
```

</details>

## Reset  _(run on: cp, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/kube-scheduler.yaml /etc/kubernetes/manifests/kube-scheduler.yaml
kubectl delete deploy web
```

---

## Muscle memory — type these without looking

```bash
# 1. symptom: what is Pending, and is anything scheduling it?
kubectl get pods
kubectl describe pod <pod>                       # Node: <none> + no Events = scheduler problem
# 2. check the control plane pods
kubectl get pods -n kube-system
# 3. read the broken component's log (add --previous if it restarted)
kubectl logs -n kube-system kube-scheduler-cp
# 4. find and fix the path in the static pod manifest
ls /etc/kubernetes/
sudo grep -n kubeconfig /etc/kubernetes/manifests/kube-scheduler.yaml
sudo vim /etc/kubernetes/manifests/kube-scheduler.yaml
# 5. verify
kubectl get pods -n kube-system | grep scheduler
kubectl get pods -l app=web
```

## Lessons

- **`Pending` with no events and `Node: <none>`** = the scheduler is down or broken.
  `Pending` with a `FailedScheduling` event = the scheduler works; read the reason.
- **Logs come from the pod whose process fails, not the pod that shows the symptom.**
  Symptom on `web`, failing process in `kube-scheduler`.
- **`describe` = what Kubernetes did. `logs` = what the process said before dying.**
- **Static pod config** is in `/etc/kubernetes/manifests/<component>.yaml`. The
  manifest is a plain Pod YAML. `--kubeconfig=` points to a *separate* file
  (`/etc/kubernetes/scheduler.conf`). Fix the path, not the kubeconfig.
- **When nothing reacts to a pod,** run `kubectl get pods -n kube-system` first.
- Static pods restart automatically when the manifest changes.

See also: [`02-apiserver-bad-flag.md`](02-apiserver-bad-flag.md) (same manifest-fix pattern).

Back to [domain index](../README.md).
