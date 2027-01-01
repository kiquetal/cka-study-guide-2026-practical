# 2. RollingUpdate: maxSurge and maxUnavailable

🎯 Exam scope. The default strategy. Two knobs set how fast it moves.

| Field | Meaning | Rounding of a `%` | Default |
|-------|---------|-------------------|---------|
| `maxSurge` | pods allowed ABOVE `replicas` during the rollout | **up** | `25%` |
| `maxUnavailable` | pods allowed BELOW `replicas` that are not ready | **down** | `25%` |

Limits during a rollout: `replicas - maxUnavailable` ≤ available pods ≤ `replicas + maxSurge`.
Both cannot be `0` (the rollout could not move). Values are a number or a percentage.

## Worked example: replicas 3, maxSurge 1, maxUnavailable 0

```
 floor/ceil:  surge = 1, unavailable = 0   →  min available 3, max total 4

 step  old RS (v1)        new RS (v2)        total  available
 ────  ─────────────────  ─────────────────  ─────  ─────────
  0    [v1][v1][v1]                             3       3
  1    [v1][v1][v1]       [v2 starting]         4       3    ← surge +1
  2    [v1][v1][v1]       [v2 READY]            4       4
  3    [v1][v1]           [v2]                  3       3    ← old -1
  4    [v1][v1]           [v2][v2 starting]     4       3
  5    [v1]               [v2][v2]              3       3
  6    [v1]               [v2][v2][v2]          4       3→4
  7                       [v2][v2][v2]          3       3    done, old RS = 0
```

The new pod must become **Ready** before an old pod is removed. That is why a
readiness probe matters: with no probe, "Ready" is just "container started".

## Default 25% / 25% at 4 replicas

surge = ceil(1.0) = 1, unavailable = floor(1.0) = 1, so the pod count stays between
3 and 5. At 3 replicas: surge = ceil(0.75) = 1, unavailable = floor(0.75) = 0.

## Tuning map

```
 maxSurge  maxUnavailable   behavior                         cost / risk
 ────────  ──────────────   ───────────────────────────────  ─────────────────────────
   1            0           safest: always full capacity      needs +1 pod of headroom
   0            1           no extra pods, one down at a time  capacity dips by 1
  25%          25%          default, balanced                 mixed versions longer
  100%          0           whole new set first, then old     2x resources (blue/green-ish)
   0            0           INVALID                           API rejects it
```

## Commands

```bash
# set it (imperative, no flag on 'create deploy')
kubectl patch deploy web -p \
 '{"spec":{"strategy":{"type":"RollingUpdate","rollingUpdate":{"maxSurge":"50%","maxUnavailable":0}}}}'

# or generate YAML and edit spec.strategy
kubectl create deploy web --image=nginx --replicas=4 $do > web.yaml

kubectl describe deploy web | grep -E 'StrategyType|RollingUpdateStrategy'
#   RollingUpdateStrategy:  25% max unavailable, 25% max surge

kubectl set image deploy/web nginx=nginx:1.27     # start the rollout
kubectl rollout status deploy/web                 # exit code 1 if progress deadline exceeded
kubectl rollout pause  deploy/web                 # batch several edits, no new rollout
kubectl rollout resume deploy/web
kubectl rollout undo   deploy/web                 # back to the previous ReplicaSet
kubectl get rs                                     # old RS kept at 0 = rollback history
```

## Other fields that change rollout behavior

| Field | Default | Effect |
|-------|---------|--------|
| `minReadySeconds` | 0 | a new pod must stay Ready this long before it counts as available. Slows the rollout on purpose |
| `progressDeadlineSeconds` | 600 | no progress for this long → `Progressing=False`, `rollout status` exits 1 |
| `revisionHistoryLimit` | 10 | old ReplicaSets kept for `rollout undo`. `0` means no rollback |

## Troubleshooting: rollout stuck

```
 new image is bad (ImagePullBackOff)   maxSurge 1, maxUnavailable 0
   old: [v1][v1][v1]   new: [v2 ✗]     → old pods keep serving, rollout waits
                                          kubectl rollout status  → "Waiting for rollout..."
                                          after 600s → "exceeded its progress deadline"
   fix: kubectl rollout undo deploy/web     (or fix the image)
```

With `maxUnavailable: 1` a bad image takes down one old pod before it stalls, so the
safe value for production is `0`.

## Terminating pods (version note)

Terminating pods are not counted as available, so the pod count can exceed
`replicas + maxSurge` until `terminationGracePeriodSeconds` expires. The API can show
them in `.status.terminatingReplicas` when the gate
`DeploymentReplicaSetTerminatingReplicas` is on (API server and controller-manager).
Gate state on v1.37: **not verified**, check with
`kubectl get --raw /metrics | grep DeploymentReplicaSetTerminatingReplicas` on the lab.

Back to [strategies](README.md).
