# Task 04 — `CrashLoopBackOff`: the app needs an env variable that isn't set

🎯 **Domain 05 — Troubleshooting (30%)** → **Manage and evaluate container output streams**.
Also Domain 02 → "Use ConfigMaps and Secrets to configure applications" (env config).
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp, `kubectl` only)

> Solved live on 2026-12-08. "Path I actually took" records the real sequence,
> including the wrong flag and the `--previous` surprise.

---

## Setup — break it  _(run on: cp)_

```bash
kubectl create ns billing
kubectl -n billing apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata: { name: api }
spec:
  replicas: 1
  selector: { matchLabels: { app: api } }
  template:
    metadata: { labels: { app: api } }
    spec:
      containers:
      - name: api
        image: busybox:1.36
        command: ["sh", "-c", "echo 'api starting'; if [ -z \"$DB_HOST\" ]; then echo 'FATAL: env DB_HOST is not set' >&2; exit 1; fi; echo \"connected to $DB_HOST\"; sleep 3600"]
EOF
```

## Task

> In namespace `billing`, Deployment `api` keeps restarting and never stays up. Find
> out why and make it run steadily. Change the Deployment; don't delete and recreate it.

## Check

```bash
kubectl -n billing get pods          # 1/1 Running, RESTARTS stays 0
kubectl -n billing logs deploy/api   # connected to db
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl -n billing describe pod -l app=api` → Events | `Started (x4 over 100s)`, `Back-off restarting failed container` | the image runs, but every run fails; the kubelet waits longer each time. Events don't say **why**. |
| 2 | `kubectl describe pod -n billing -l app=api --previous` | `unknown flag: --previous` | ⚠️ **Wrong flag:** `--previous` belongs to `kubectl logs`. `describe` shows Kubernetes' view (events, `Last State`), never the app's output. |
| 3 | `kubectl -n billing logs -l app=api --previous` | `unable to retrieve container logs for containerd://...` | ⚠️ **Surprise:** the pod was in `Error` waiting out the back-off, so the crashed run was the *current* container. `--previous` asked for the one before, already cleaned up. |
| 4 | `kubectl -n billing logs -l app=api` | `api starting` / `FATAL: env DB_HOST is not set` | **the cause:** the app needs env `DB_HOST`. |
| 5 | `kubectl -n billing set env deploy/api DB_HOST=db` | — | changes the pod template → the Deployment rolls out a new pod with the variable. |
| 6 | `kubectl -n billing get pods -w` and `logs deploy/api` | `1/1 Running`, `0` restarts, `connected to db` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
kubectl -n billing set env deploy/api DB_HOST=db
```

</details>

## Reset / cleanup  _(run on: cp)_

```bash
kubectl delete ns billing
```

---

## Lessons

- ⭐ **The crash reason is in the app's own output, so read the logs.** Events only say
  "it keeps failing". Try both, because which one holds the crash depends on timing:
  ```
  kubectl logs <pod>              → current container (if it just crashed and is waiting, this is it)
  kubectl logs <pod> --previous   → the run before (use when the pod shows Running again)
  ```
- **`describe` vs `logs`:** `describe` = Kubernetes' view (events, `Last State: Reason`,
  `Exit Code`). `logs` = what the app printed. Only `logs` has `--previous`.
- **`Last State` decodes the crash type:** `Error` + exit code ≠ 0 → app error (read the
  logs); `OOMKilled` → memory limit; `Completed` → the command finished (missing
  long-running process).
- **`-l app=api` works with `logs` and `describe`** because the pods carry that label.
- **Fix the Deployment, not the pod.** A pod edit is lost when the Deployment replaces
  it. `set env` changes the template and rolls out a new pod.

## Reference — set environment variables on a workload

```bash
# add / change a variable (rolls out new pods)
kubectl set env deploy/api DB_HOST=db
kubectl set env deploy/api DB_HOST=db DB_PORT=5432      # several at once

# list the current variables
kubectl set env deploy/api --list

# remove a variable (trailing '-')
kubectl set env deploy/api DB_HOST-

# take all keys from a ConfigMap or Secret
kubectl set env deploy/api --from=configmap/app-config
kubectl set env deploy/api --from=secret/db-cred

# check what the template has now
kubectl get deploy api -o jsonpath='{.spec.template.spec.containers[0].env}'; echo
```

The YAML it writes (same as editing by hand with `kubectl edit deploy api`):

```yaml
    spec:
      containers:
      - name: api
        env:
        - name: DB_HOST
          value: db
```

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §3 ·
[`../../02-workloads-scheduling/notes-workloads.md`](../../02-workloads-scheduling/notes-workloads.md) §3 ·
[`BACKLOG.md`](BACKLOG.md).

Back to [domain index](../README.md).
