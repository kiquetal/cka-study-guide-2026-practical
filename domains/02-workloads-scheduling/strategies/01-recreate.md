# 1. Recreate

🎯 Exam scope. Kill every old pod, then start the new ones.

```
 replicas: 3          time ─────────────────────────────────────────────▶

 old RS (v1)   [v1][v1][v1]   [  ][  ][  ]   (scaled to 0)
                                  │
                                  ▼  waits until old pods are GONE
 new RS (v2)                                 [v2][v2][v2]
                 ────────────── ▲ ──────────────  ▲  ──────────────
                  serving v1      DOWNTIME GAP      serving v2
```

- Old ReplicaSet goes to 0 first. The new one is created only after the old pods are
  removed. Never two versions at once.
- Cost: downtime between the two phases. Benefit: no extra capacity, no version mix.
- Use when two versions cannot share a backend (schema change, exclusive lock).

```yaml
spec:
  strategy:
    type: Recreate          # no rollingUpdate block allowed here
```

```bash
# switch an existing Deployment. rollingUpdate: null is required, the API
# rejects a rollingUpdate block when type is Recreate
kubectl patch deploy web -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
kubectl set image deploy/web nginx=nginx:1.27
kubectl get pods -w          # watch: all old Terminating, then new ContainerCreating
```

- Gotcha: this guarantees order only for upgrades. A pod you delete by hand is replaced
  at once by the ReplicaSet, even while the old one is still `Terminating`. For a true
  "at most one" guarantee use a StatefulSet.

Back to [strategies](README.md).
