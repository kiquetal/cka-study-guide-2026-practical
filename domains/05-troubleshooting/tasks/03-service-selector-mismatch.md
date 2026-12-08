# Task 03 — Service doesn't reach its pods: selector doesn't match

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot services and networking**.
Also Domain 03 → "Use ClusterIP, NodePort, LoadBalancer service types and endpoints".
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp, `kubectl` only)

> Solved live on 2026-12-08. "Path I actually took" records the real sequence,
> including the side questions.

---

## Setup — break it  _(run on: cp)_

```bash
kubectl create ns shop
kubectl -n shop create deploy web --image=nginx --replicas=2     # pods get app=web
kubectl -n shop apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata: { name: web }
spec:
  selector: { app: frontend }        # wrong on purpose
  ports: [{ port: 80, targetPort: 80 }]
EOF
```

## Task

> In namespace `shop`, Deployment `web` (nginx, 2 replicas) is running, and so is a
> Service `web` on port 80. Requests to the Service don't reach nginx. Make it work,
> and don't delete and recreate anything.

## Check

```bash
kubectl -n shop run t --image=busybox --rm -it --restart=Never -- wget -qO- --timeout=5 http://web
# → nginx welcome page
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl -n shop get endpoints web` | `<none>`, plus `Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice` | the Service has **no backends**. The warning is harmless (see Lessons). |
| 2 | `kubectl -n shop get endpoints -l app=web` | `No resources found` | ⚠️ **Side question:** `-l` filters on labels of the object being listed. `app=web` is a **pod** label; Endpoints/EndpointSlices carry `kubernetes.io/service-name=web` instead. `--show-labels` shows what's there. |
| 3 | `kubectl -n shop get svc web -o jsonpath='{.spec.selector}'` and `kubectl -n shop get pods --show-labels` | selector `app=frontend`, pods `app=web` | **the cause:** the selector matches no pod. |
| 4 | `kubectl -n shop edit svc web` (or `patch`), selector → `app: web` | — | smallest fix: change the Service, leave the Deployment alone. |
| 5 | `kubectl -n shop get endpoints web` | two pod IPs `:80` | backends found. |
| 6 | the `wget` check | `Welcome to nginx!` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
kubectl -n shop patch svc web -p '{"spec":{"selector":{"app":"web"}}}'
kubectl -n shop get endpoints web      # two IPs
```

</details>

## Reset / cleanup  _(run on: cp)_

```bash
kubectl delete ns shop
```

---

## Lessons

- ⭐ **A Service finds pods only through its `selector`.** No match → no endpoints →
  traffic goes nowhere. First command for any "Service doesn't work":
  ```
  kubectl get endpoints <svc>              → <none>?
  kubectl get svc <svc> -o jsonpath='{.spec.selector}'
  kubectl get pods --show-labels           → compare the two
  ```
- **Fix the Service, not the pods.** Relabeling means editing the Deployment template,
  which replaces the pods. The exam grades the final state; smallest change wins.
- **Endpoints exist but traffic still fails?** Then it's not the selector: compare the
  Service `targetPort` with the container's port (backlog S2).
- **`-l` matches labels on the objects you list**, not what they select. Use
  `--show-labels` to see an object's labels before filtering.
- **The deprecation warning:** v1 `Endpoints` is deprecated since v1.33 in favour of
  `EndpointSlice` (`discovery.k8s.io/v1`). `kubectl get endpoints` still works and is
  fine on the exam. The new form:
  ```bash
  kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>
  ```

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §4 ·
[`../../03-services-networking/notes-services-networking.md`](../../03-services-networking/notes-services-networking.md) §0 ·
[`BACKLOG.md`](BACKLOG.md).

Back to [domain index](../README.md).
