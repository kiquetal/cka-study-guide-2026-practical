# `--dry-run=client` vs `--dry-run=server`

🎯 **Exam scope:** cross-domain speed skill. `--dry-run=client -o yaml` (your `$do`) is how you
generate YAML. `--dry-run=server` is how you **check** YAML before applying. Knowing which one
catches which mistake saves a failed `apply` on a task.

**Status:** every output below is **real**, from your kubeadm lab (Kubernetes v1.37.1), run on
2027-01-02 with the host's kubectl v1.30 against the lab API server. All were dry-runs, so nothing
was created. Checked afterwards: the test pods do not exist.

---

## 1. The difference in one picture

```
 kubectl apply --dry-run=client -f x.yaml          kubectl apply --dry-run=server -f x.yaml
 ────────────────────────────────────────          ────────────────────────────────────────
   your machine                                      your machine            API server
 ┌──────────────┐                                  ┌──────────────┐      ┌──────────────────────┐
 │ kubectl      │                                  │ kubectl      │ ───▶ │ runs the WHOLE path: │
 │ reads YAML,  │   nothing is sent to be          │ sends the    │      │  validation          │
 │ does its own │   validated or stored            │ object       │      │  admission control   │
 │ basic checks │                                  └──────────────┘ ◀─── │  defaults filled in  │
 └──────────────┘                                        ▲               │  (NOT saved to etcd) │
   prints "created (dry run)"                            │               └──────────────────────┘
                                                   prints "created (server dry run)"
                                                   or the real error the server would give
```

| | `--dry-run=client` | `--dry-run=server` |
|---|--------------------|--------------------|
| Who checks | kubectl, locally | the **API server** (same code as a real create) |
| Sent to the server | no (but kubectl may still ask it for the API schema, see §4) | yes, as a request that is **not persisted** |
| Output wording | `created (dry run)` | `created (server dry run)` |
| Catches | YAML that cannot be parsed, wrong structure | everything the server rejects: bad values, unknown fields, missing namespace, immutable fields, admission rules |
| `-o yaml` returns | only what you wrote | the object **with server defaults filled in** |
| Use for | generating YAML fast (`$do`) | verifying YAML before a real `apply` |

## 2. Real output: the same file, both modes

| File | `--dry-run=client` | `--dry-run=server` |
|------|--------------------|--------------------|
| A valid Pod | `pod/dr-ok created (dry run)` | `pod/dr-ok created (server dry run)` |
| Pod in namespace `does-not-exist` | `created (dry run)` ✔ **passes** | `namespaces "does-not-exist" not found` ✘ |
| PVC with `accessModes: ["ReadWriteBanana"]` | `created (dry run)` ✔ **passes** | `Unsupported value: "ReadWriteBanana": supported values: "ReadOnlyMany", "ReadWriteMany", "ReadWriteOnce", "ReadWriteOncePod"` ✘ |
| Pod named `Bad_Name` | `created (dry run)` ✔ **passes** | `metadata.name: Invalid value: "Bad_Name": a lowercase RFC 1123 subdomain must consist of lower case alphanumeric characters...` ✘ |
| Pod with a typo field `imagePullPolcy` | `created (dry run)` ✔ **passes** | `strict decoding error: unknown field "spec.containers[0].imagePullPolcy"` ✘ |

Client mode said "fine" for four broken files. **A client dry-run passing does not mean the
server will accept it.**

### An existing object: an immutable field

Changing the selector of the existing Deployment `web` (`app: web` → `app: other`):

```
 client:  deployment.apps/web configured (dry run)                                 ← looks fine
 server:  The Deployment "web" is invalid: spec.selector: Invalid value:
          {"matchLabels":{"app":"other"}}: field is immutable                      ← the real answer
```

After both, the Deployment still had `{"app":"web"}`. Nothing changed.

### What the server fills in (`-o yaml` on the valid Pod)

```
 client:  12 lines    (what you wrote, plus the empty metadata/status kubectl adds)
 server:  64 lines    (adds creationTimestamp, uid, dnsPolicy: ClusterFirst,
                       restartPolicy: Always, schedulerName: default-scheduler,
                       serviceAccountName: default, terminationGracePeriodSeconds: 30, ...)
```

Server dry-run shows you the object **as it would be stored**, with defaults and admission changes.

## 3. When to use which

```
 Need YAML to edit?                      → client   k create deploy web --image=nginx $do > web.yaml
 About to apply something I edited?      → server   k apply --dry-run=server -f web.yaml
 "Will this PV / PVC / CRD be accepted?" → server
 Want to see the final stored form?      → server -o yaml
 No cluster at hand (writing notes)?     → client, only for `create ...` forms (see §4)
```

Exam habit: generate with client, edit, then **one server dry-run** on anything you hand-wrote
(RBAC, PV, NetworkPolicy). A typo there costs minutes if you find it after the real `apply`.

## 4. Client mode is not always offline

With the cluster address pointed at nothing (`--server=https://127.0.0.1:9`), real results:

| Command | Result |
|---------|--------|
| `kubectl create deploy web --image=nginx --dry-run=client -o yaml` | **works**, prints the Deployment |
| `kubectl run x --image=nginx --dry-run=client -o yaml` | **fails**: `couldn't get current server API group list ... connection refused` |
| `kubectl apply --dry-run=client -f ok.yaml` | **fails**: `failed to download openapi` |
| `kubectl apply --dry-run=client --validate=false -f ok.yaml` | **fails**: `unable to recognize "ok.yaml"`: kubectl needs the API to map the `kind` |
| `kubectl apply --dry-run=server -f ok.yaml` | **fails, as it must**: the server mode has to ask the API server. Real error: `failed to download openapi: Get "https://127.0.0.1:9/openapi/v2...": connect: connection refused` |

So "client" means *the object is not sent for validation or storage*, **not** "no network needed".
Only some generators (`create deploy`) work fully offline. `kubectl run` and `apply` still talk to
the API for discovery or the schema. If a dry-run fails with `connection refused` or `failed to download openapi`, you are on the wrong
context, the kubeconfig is wrong, or the API server is down: run `kubectl config current-context` first.

## 4b. Does a dry-run need RBAC permission?

Tested with user `jane`, who has no Roles (`kubectl auth can-i create pods --as=jane` → `no`):

| Command as jane | Result |
|-----------------|--------|
| `kubectl create deploy web --image=nginx --dry-run=client -o yaml --as=jane` | **works**: no API call, so no RBAC |
| `kubectl apply --dry-run=client -f ok.yaml --as=jane` | **Forbidden**: `User "jane" cannot get resource "pods" in API group "" in the namespace "default"` |
| `kubectl apply --dry-run=server -f ok.yaml --as=jane` | **Forbidden**: same error |
| `kubectl apply --dry-run=server -f ok.yaml` (admin) | `pod/dr-ok created (server dry run)` |

- A **server** dry-run is treated like the real request: RBAC and admission both apply.
- `create ... --dry-run=client -o yaml` makes **no** API call, so RBAC does not apply.
- **`apply --dry-run=client` is not free:** `apply` first does a `get` on the object, so it needs
  that permission even in client mode.
- Use `kubectl auth can-i <verb> <resource> --as=<user> -n <ns>` for the clean permission check.

## 5. Related flags

```bash
kubectl apply --dry-run=server -f x.yaml          # validate with the real server
kubectl apply --dry-run=server -f x.yaml -o yaml  # ... and see the stored form
kubectl diff -f x.yaml                            # what would change on an existing object (uses a server dry-run)
kubectl apply -f x.yaml --validate=false          # skip schema validation (rarely wise)
kubectl create ... --dry-run=client -o yaml       # the generator habit ($do)
```

`--dry-run` alone (no value) is old syntax. Write `--dry-run=client` or `--dry-run=server`.

## 6. Self-test

1. A manifest has `accessModes: ["ReadWriteBanana"]`. Which dry-run mode tells you it is wrong?
2. You want the YAML for a Deployment with no effort. Which mode and which command?
3. Why can a client dry-run pass on a Pod whose namespace does not exist?
4. You changed a Deployment's `selector` and the client dry-run says "configured". Should you trust it?
5. Where do you see the defaults the API server adds to your object?

Back to [exam prep](README.md) · [memory-muscle](memory-muscle.md) · [INDEX](../INDEX.md).
