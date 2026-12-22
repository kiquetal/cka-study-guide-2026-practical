# Users and certificates — Kubernetes has no user registry

🎯 **Domain 01 — Cluster Architecture (25%), "Manage RBAC".** A human user is not an
object in the cluster. It is a name inside a client certificate that the cluster CA
signed. This note explains what that means and how to see what was issued.

---

## The idea (theory)

Authentication and authorization are separate steps:

```
  request + client cert
        │
        ▼
  AUTHENTICATION  ── cert signed by the cluster CA, not expired?
        │             yes → identity = CN (user), O (group)
        ▼
  AUTHORIZATION   ── does any RoleBinding allow this user/group to do this?
        │             no  → 403 Forbidden
        ▼
     allowed
```

- `Unauthorized` (401) = authentication failed (bad or unknown certificate).
- `Forbidden` (403) = authentication worked, RBAC denies the action.
- `kubectl get users` does not exist. Nothing is "registered".

## Why is this relevant?

- 🎯 **For the exam:** "create a user with a CSR, give them a Role, verify" is a
  standard RBAC task. Knowing which step produces what avoids guessing.
- 🌍 **Real-world / edge cases:**
  - You cannot list or delete a user. To remove access, delete the RoleBinding.
  - An issued certificate stays valid until it expires. Kubernetes has no
    certificate revocation, so keep lifetimes short (`expirationSeconds`).
  - A RoleBinding can name a user (`--user=jane`) before any certificate for
    that user exists. It matches nobody until someone presents `CN=jane`.
  - ServiceAccounts are different: they are real namespaced objects.

![Create a user](diagrams/03-user-csr.png)

*Commands numbered 1–7 like the boxes: [course notes, ch.3](../../course-notes/notes.md#creating-a-user-the-7-steps-crowell-fig-312-with-the-commands).*

## How it works / flow — what `kubectl certificate approve` does

1. `approve` sets the CSR condition to `Approved`.
2. The CSR signing controller in `kube-controller-manager` sees it and signs the
   request with the cluster CA key (`/etc/kubernetes/pki/ca.key`).
3. The signed certificate is written to the CSR's `status.certificate`
   (base64). `kubectl get csr` then shows `Approved,Issued`.

Approve does **not** create: a user, the `.crt` file, a kubeconfig, or any
permissions. You extract the cert, build the kubeconfig, and bind a Role yourself
(see [`labs/01-user-csr-and-kubeconfig.md`](labs/01-user-csr-and-kubeconfig.md)).

If the controller-manager is down, the CSR stays `Approved` but never `Issued`.

## Which `signerName`?

The `signerName` in the CSR says what kind of certificate you want. Each signer has its
own rules for what it accepts and who approves it.

| `signerName` | Used for | Approved how |
|---|---|---|
| `kubernetes.io/kube-apiserver-client` | **people and tools logging in to the API** (a user like jane) | you approve it by hand |
| `kubernetes.io/kube-apiserver-client-kubelet` | a kubelet's client cert, when a node joins | approved automatically for node bootstrap |
| `kubernetes.io/kubelet-serving` | the kubelet's own HTTPS server cert (`kubectl logs`/`exec` connect to it) | not approved automatically by default |
| your own name, e.g. `example.com/my-signer` | custom certificates | your own signer controller; otherwise stuck at `Approved`, never `Issued` |

- 🎯 For the exam, a new user is always `kubernetes.io/kube-apiserver-client` with
  `usages: ["client auth"]`.
- `signerName` is required in `certificates.k8s.io/v1`. A signer that doesn't fit the
  request (e.g. `kubelet-serving` for a user) gets the CSR rejected or a cert that
  can't log in.
- Full list: kubernetes.io → "Certificates and Certificate Signing Requests".

## Key parts — where you can see issued certificates

| Where | What it shows | Limit |
|-------|---------------|-------|
| `kubectl get csr` / `-o yaml` | requestor, signer, condition | CSRs are garbage-collected (docs: roughly 1h after approved/denied, 24h if pending; check the CSR docs for current values) |
| `kubeadm certs check-expiration` | kubeadm's control-plane certs and expiry | does not include user certs |
| `openssl x509 -in jane.crt -noout -subject -issuer -dates` | one certificate you hold | only the file you have |
| API server audit logs | the username on every request | not enabled by default with kubeadm |

The cluster keeps no permanent list of issued user certificates. A certificate
signed by hand with the CA key (not through the CSR API) leaves no trace. Issue
user certs through the CSR API so at least a short-lived record exists.

## Commands to remember

```bash
kubectl get csr
kubectl get csr <name> -o yaml                       # spec.username = requestor
kubectl certificate approve <name>
kubectl get csr <name> -o jsonpath='{.status.certificate}' | base64 -d > user.crt
openssl x509 -in user.crt -noout -subject -issuer -dates
kubectl auth can-i list pods -n <ns> --as=<user>
```

## Gotchas / failure modes

- `jsonpath` prints nothing → CSR not approved, or controller-manager not signing.
- `x509: certificate signed by unknown authority` → wrong CA in the user kubeconfig.
- `Forbidden` right after creating the user → expected until a RoleBinding exists.
- Certificate stops working → it expired. Issue a new CSR.

## 30-second self-test

1. Where is user `jane` stored? → **Nowhere.** The identity is `CN=jane` in a signed cert.
2. `Unauthorized` vs `Forbidden`? → 401 authentication failed; 403 RBAC denies.
3. Which component signs an approved CSR? → the CSR signing controller in `kube-controller-manager`, using the cluster CA.
4. How do you revoke jane's access? → Delete her RoleBinding. The cert remains valid until expiry.
5. Can you list every cert ever issued? → No. Only current CSR objects, or audit logs if enabled.

---

> Not yet verified on the lab: run
> [`labs/01-user-csr-and-kubeconfig.md`](labs/01-user-csr-and-kubeconfig.md) and add
> real output here.

See also: [`notes-kubeadm-certificates.md`](notes-kubeadm-certificates.md),
[`notes-rbac-auth-can-i.md`](notes-rbac-auth-can-i.md).
