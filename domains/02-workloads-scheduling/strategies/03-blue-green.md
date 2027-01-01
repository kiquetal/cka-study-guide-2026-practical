# 3. Blue/green

🎯 Exam scope (pattern built from Deployments + Service; no built-in strategy type).
Run a full second copy, then flip the Service.

```
                      ┌───────────────────────────────┐
   clients ──▶ Service "web"                           │
               selector: app=web, version=blue  ◀── flip this one line
                      └───────┬───────────────────────┘
                              │ today
                              ▼
      ┌──── Deployment web-blue (v1) ────┐   ┌──── Deployment web-green (v2) ────┐
      │ labels: app=web, version=blue    │   │ labels: app=web, version=green    │
      │ [v1][v1][v1]   ← gets traffic    │   │ [v2][v2][v2]   ← idle, testable   │
      └──────────────────────────────────┘   └───────────────────────────────────┘

   after the flip:  selector version=green  → all traffic on v2 at once.
   rollback:        flip the selector back. Blue is still running.
```

`kubectl create deploy` only labels pods `app=<name>`, so it cannot set a `version` label.
Generate the YAML with `$do`, then edit the labels. They go on the **pod template**, or
the Service will not match. Selector and template labels must agree:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web-green}
spec:
  replicas: 3
  selector:
    matchLabels: {app: web, version: green}
  template:
    metadata:
      labels: {app: web, version: green}      # <- the Service selects on THESE
    spec:
      containers:
      - {name: nginx, image: nginx:1.27}
---
apiVersion: v1
kind: Service
metadata: {name: web}
spec:
  selector: {app: web, version: blue}         # <- the switch
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl get endpoints web                      # before: blue pod IPs
kubectl patch svc web -p '{"spec":{"selector":{"app":"web","version":"green"}}}'
kubectl get endpoints web                      # after: green pod IPs
```

- Cost: 2x the pods while both exist. Benefit: instant cutover and instant rollback.
- Troubleshooting link: Service with no endpoints means the selector and the pod
  template labels differ (see troubleshooting task 03).

Back to [strategies](README.md).
