# 4. Canary

🎯 Exam scope (pattern; no built-in strategy type). Send a small share of traffic to the
new version first.

```
   clients ──▶ Service "web"   selector: app=web      (NO version label)
                    │
        ┌───────────┴─────────────────────────────────┐
        ▼ kube-proxy spreads over ALL matching pods    ▼
   Deployment web-stable (v1)  replicas: 9      Deployment web-canary (v2)  replicas: 1
   labels: app=web, track=stable                labels: app=web, track=canary
   [v1][v1][v1][v1][v1][v1][v1][v1][v1]         [v2]
   ≈ 90% of requests                            ≈ 10% of requests
```

The ratio is the pod count: 9 stable + 1 canary ≈ 10%. It is approximate. Connections are
spread by pod, not by an exact percentage.

```bash
# Service selects only on the shared label app=web (write it in YAML; see 03 for the shape)
kubectl scale deploy web-canary --replicas=1       # ~10%
kubectl scale deploy web-canary --replicas=3       # ~25% if stable stays 9

# promote: roll the stable Deployment to the new image, then drop the canary
kubectl set image deploy/web-stable nginx=nginx:1.27
kubectl rollout status deploy/web-stable
kubectl delete deploy web-canary

# abort instead: just delete the canary
kubectl delete deploy web-canary
```

Both Deployments need `app: web` in their **pod template** labels and their own unique
label (`track`) in their own `selector.matchLabels`, so the two ReplicaSets do not adopt
each other's pods.

- Limit: no percentage control below one pod and no header routing. For exact weights
  (`90/10`) use Gateway API `HTTPRoute` `backendRefs` with `weight`
  ([`03-services-networking`](../../03-services-networking/notes-services-networking.md) §2).
- 🚀 Beyond exam: Argo Rollouts / Flagger automate canary analysis and rollback.

Back to [strategies](README.md).
