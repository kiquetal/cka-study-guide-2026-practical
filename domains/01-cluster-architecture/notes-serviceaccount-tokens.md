# ServiceAccount tokens — no Secret anymore, the token is requested

🎯 **Domain 01 — Cluster Architecture (25%), "Manage RBAC".** Every namespace gets a
`default` ServiceAccount. Since v1.24 it has **no token Secret**. A token is requested
from the API server (TokenRequest API), either by the kubelet for a pod or by you.

![ServiceAccount tokens: old vs new](diagrams/04-serviceaccount-tokens.png)

*Commands numbered 1–5 like the boxes: [just below](#sa-token-commands). Verified on the v1.37 lab, 2026-12-28.*

---

## The idea (theory)

| | Before v1.24 | Now (v1.24+) |
|---|---|---|
| Where the token lives | a Secret `type: kubernetes.io/service-account-token`, auto-created | nowhere stored; signed on request |
| Lifetime | never expires | expires; the kubelet refreshes the pod's copy |
| Bound to | nothing (just the SA) | the pod and node (pod token), or what you choose |
| Pod mount path | `/var/run/secrets/kubernetes.io/serviceaccount/token` | **same path**, from a projected volume |

Apps inside pods notice nothing. What changed is who asks, how long it lives and what it
is tied to.

## Why is this relevant?

- 🎯 **For the exam:** "give this ServiceAccount access, then prove it works" and
  "get a token for SA X" are standard. The answer is `kubectl create token`.
- 🌍 **Real-world:** a leaked old token worked forever. A leaked pod token dies with
  the pod. Disable the mount for pods that never call the API:
  `automountServiceAccountToken: false`.

<a id="sa-token-commands"></a>
## Commands (numbered like the boxes)  _(run on: cp or host)_

```bash
# 1. a new SA has no Secret
kubectl create ns sa-lab && kubectl -n sa-lab create sa build
kubectl -n sa-lab get secrets                      # No resources found
# 2+3. a pod using the SA gets a projected token (kubelet requested it)
kubectl -n sa-lab run t --image=curlimages/curl \
  --overrides='{"spec":{"serviceAccountName":"build"}}' -- sleep 3600
kubectl -n sa-lab get pod t -o jsonpath='{.spec.volumes[0].projected.sources}'
kubectl -n sa-lab exec t -- ls /var/run/secrets/kubernetes.io/serviceaccount/   # ca.crt namespace token
# 4. the token is bound to the pod: delete the pod, the token gets 401
# 5. by hand (this is the exam answer)
kubectl -n sa-lab create token build                      # default lifetime
kubectl -n sa-lab create token build --duration=10m       # 10m is the minimum
kubectl -n sa-lab create token build --bound-object-kind=Pod --bound-object-name=t
```

## How to see a token: old way vs new way

Nothing is stored now, so there is no Secret to read. You request a token, or read the
copy mounted in a running pod.

```bash
# OLD (before v1.24): read the stored Secret
kubectl -n dev get secret build-token-xxxxx -o jsonpath='{.data.token}' | base64 -d

# NEW, option 1: request one (the exam answer). Each call makes a new token; nothing is saved.
TOKEN=$(kubectl -n dev create token build --duration=10m)

# NEW, option 2: read the token the kubelet mounted into a running pod
kubectl -n dev exec <pod> -- cat /var/run/secrets/kubernetes.io/serviceaccount/token

# read what is inside (JWT payload: sub, exp, aud, bound pod and node)
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool
```

Only if a task asks for a stored, never-expiring token (the old behavior), create the
Secret yourself. Then the old `get secret ... | base64 -d` works again:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: build-token
  annotations:
    kubernetes.io/service-account.name: build
type: kubernetes.io/service-account-token
```

## How the token gets into the pod (the mount)

The kubelet adds a projected volume `kube-api-access-xxxxx` to every pod. You do not
write it. It has three sources, all mounted at `/var/run/secrets/kubernetes.io/serviceaccount/`:

| File | Source |
|---|---|
| `token` | `serviceAccountToken` (requested by the kubelet, `expirationSeconds: 3607`, refreshed) |
| `ca.crt` | ConfigMap `kube-root-ca.crt` |
| `namespace` | downward API (`metadata.namespace`) |

Turn it off for a pod that never calls the API (SA-level setting works too):
```yaml
spec:
  automountServiceAccountToken: false
```

## What can this ServiceAccount or user do?  _(muscle memory)_

```bash
# who does the API think I am? (v1.28+)
kubectl auth whoami
kubectl auth whoami --as=system:serviceaccount:sa-lab:build
# everything the identity may do in a namespace
kubectl auth can-i --list --as=system:serviceaccount:sa-lab:build -n sa-lab
kubectl auth can-i --list --as=jane -n dev
# one action
kubectl auth can-i list pods --as=system:serviceaccount:sa-lab:build -n sa-lab
# which bindings name it? (-o wide adds USERS / GROUPS / SERVICEACCOUNTS columns)
kubectl get rolebindings,clusterrolebindings -A -o wide | grep -E 'NAME|sa-lab/build'
# what does the bound role allow?
kubectl -n sa-lab describe role pod-reader
```

Verified: `can-i --list` for `build` showed only `pods [get list]` (plus the baseline
discovery rows); the `-o wide` grep showed `rolebinding/build-read → Role/pod-reader,
SERVICEACCOUNTS sa-lab/build`.

## Test a token for real (not through the admin kubeconfig)

```bash
TOKEN=$(kubectl -n sa-lab create token build --duration=10m)
curl -s --cacert ca.crt -H "Authorization: Bearer $TOKEN" \
  https://192.168.56.10:6443/api/v1/namespaces/sa-lab/pods        # 200
curl -s ... /api/v1/namespaces/kube-system/pods                    # 403 (Role is namespaced)
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool   # sub, exp, aud
```

## Gotchas

- **`kubectl --token=$T ...` still uses the kubeconfig's client cert**, so you stay
  admin and the test proves nothing. Use `curl`, or
  `kubectl --kubeconfig=/dev/null --server=... --certificate-authority=... --token=...`.
- **`--bound-object-name` must be a pod that runs as the same SA.** Otherwise:
  `cannot bind token for serviceaccount "build" to pod running with different serviceaccount name`.
- **The mounted token's `exp` was ~365 days**, not the 3607 s the volume requests
  (seen live: `exp - iat = 31536000`). The API server extends it by default for old
  clients, and the kubelet still rotates the file. The real limit is the pod binding.
- **A long-lived token is still possible:** a Secret with `type: kubernetes.io/service-account-token`
  and annotation `kubernetes.io/service-account.name: <sa>`. Only when a task asks for it.

## 30-second self-test

1. A new namespace has a `default` SA. Is there a token Secret? → **No.**
2. Command to get a token for SA `build` in `dev`? → `kubectl -n dev create token build`.
3. Pod is deleted. Does its mounted token still work? → **No (401).** It is bound to the pod.
4. What can SA `build` do in `dev`? → `kubectl auth can-i --list --as=system:serviceaccount:dev:build -n dev`.
5. Which bindings mention it? → `kubectl get rolebindings,clusterrolebindings -A -o wide | grep build`.

See also: [`notes-rbac-auth-can-i.md`](notes-rbac-auth-can-i.md),
[`notes-users-and-certificates.md`](notes-users-and-certificates.md) (users, not SAs).

Back to [domain index](README.md).
