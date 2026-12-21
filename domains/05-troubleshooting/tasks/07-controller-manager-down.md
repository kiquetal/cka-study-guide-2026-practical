# Task 07 — Deleted pods are not recreated: kube-controller-manager can't start

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot cluster components**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp + worker1)

> Solved live on 2026-12-20. Backlog item C4. "Path I actually took" records the
> real sequence, including the dead end with `--previous`.

---

## Setup — break it  _(run on: cp)_

```bash
sudo mkdir -p /root/.lab-backup
sudo cp -a /etc/kubernetes/manifests/kube-controller-manager.yaml /root/.lab-backup/
kubectl create deploy c4test --image=nginx --replicas=2
kubectl rollout status deploy/c4test
sudo sed -i 's#--root-ca-file=/etc/kubernetes/pki/ca.crt#--root-ca-file=/etc/kubernetes/pki/ca-root.crt#' \
  /etc/kubernetes/manifests/kube-controller-manager.yaml
sleep 40
kubectl delete pod -l app=c4test
```

Before breaking, check that `kubectl get pods -n kube-system` is all `Running`, so the
backup is a good copy. Best done by someone else, so you don't know the cause.

## Task

> Deployment `c4test` (default namespace) should have 2 pods. Its pods were deleted and
> none came back. Make it `2/2 Running` again. Don't delete and recreate the Deployment.

## Check

```bash
kubectl get pods -n kube-system | grep controller-manager   # 1/1 Running
kubectl get deploy c4test                                    # 2/2
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl get pods -l app=c4test` | one pod `Terminating`, nothing new | pods deleted, no replacements. A ReplicaSet would normally create them. |
| 2 | `kubectl logs <pod> --previous` on the `Terminating` pod | nothing useful | ⚠️ **Dead end:** that pod never crashed. `--previous` is for a container that restarted. |
| 3 | `kubectl get pods -n kube-system` | `kube-controller-manager-cp` `CrashLoopBackOff` | the component that creates replacement pods is the broken one. |
| 4 | `kubectl logs -n kube-system kube-controller-manager-cp` | `error parsing root-ca-file at /etc/kubernetes/pki/ca-root.crt: ... no such file or directory` | **the cause.** |
| 5 | `ls /etc/kubernetes/pki/` | real file is `ca.crt` | fix the path. |
| 6 | `sudo vim /etc/kubernetes/manifests/kube-controller-manager.yaml` (`--root-ca-file=`) | — | the kubelet recreates the static pod on save. |
| 7 | `kubectl get pods -n kube-system` and `kubectl get deploy c4test` | controller-manager `1/1`, new pods created | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
sudo sed -i 's#ca-root.crt#ca.crt#' /etc/kubernetes/manifests/kube-controller-manager.yaml
kubectl get deploy c4test      # wait 30–60s
```

</details>

## Reset  _(run on: cp, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/kube-controller-manager.yaml /etc/kubernetes/manifests/
kubectl delete deploy c4test
```

---

## Muscle memory — type these without looking

```bash
kubectl get pods -n kube-system                           # which component is unhealthy?
kubectl logs -n kube-system kube-controller-manager-cp    # why? (add --previous if it shows Running again)
ls /etc/kubernetes/pki/                                   # does the file in the error exist?
sudo grep -n -E 'file|kubeconfig' /etc/kubernetes/manifests/kube-controller-manager.yaml
sudo vim /etc/kubernetes/manifests/kube-controller-manager.yaml
kubectl get pods -n kube-system | grep controller-manager
```

## Lessons

- **Scheduler down vs controller-manager down:**
  ```
  scheduler down          → Pod exists, Pending, Node: <none>, no events
  controller-manager down → the Pod is never created (no ReplicaSet, or no replacement)
  ```
  A Deployment stuck below its replica count with the API server healthy points at the
  controller-manager.
- **`logs --previous` needs a container that restarted.** A `Terminating` or `Pending`
  pod has no previous run. Read the logs of the pod that is actually crashing.
- **The error names the file.** `open <path>: no such file or directory` → `ls` the
  folder, find the real name, fix the manifest. Same pattern as
  [`02-apiserver-bad-flag.md`](02-apiserver-bad-flag.md) and
  [`06-scheduler-bad-kubeconfig.md`](06-scheduler-bad-kubeconfig.md).
- **`kubectl get pods -o wide` shows the NODE.** A pod stuck `Terminating` was on
  `worker2`, which was off: its kubelet can't confirm the deletion. A side effect, not
  the cause. `--force --grace-period=0` clears it.
- **Check `kube-system` before a drill.** On 2026-12-20 the controller-manager had been
  in `CrashLoopBackOff` for 12 days (`--service-account-private-key-file=.../sa-x.key`
  left over from an earlier break). The `/root/.lab-backup` copy was the broken file
  too. A backup is only useful if taken from a healthy state.
- **`Endpoints` is deprecated since v1.33** (use `EndpointSlice`), but
  `kubectl get endpoints` still works. See
  [`03-service-selector-mismatch.md`](03-service-selector-mismatch.md).

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §2 ·
[`../../01-cluster-architecture/notes-cluster-architecture-diagram.md`](../../01-cluster-architecture/notes-cluster-architecture-diagram.md)
(request flow).

Back to [domain index](../README.md).
