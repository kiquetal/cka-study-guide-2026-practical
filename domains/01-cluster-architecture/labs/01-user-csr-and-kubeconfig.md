# Lab 01 — Create a user with a CSR, build a kubeconfig, and connect as that user

🎯 **Exam scope:** Cluster Architecture, Installation & Configuration (25%) →
**Manage role based access control (RBAC)**. Also touches kubeconfig/contexts and
cluster PKI (see [`../notes-kubeadm-certificates.md`](../notes-kubeadm-certificates.md)).

Kubernetes has no "user" object. A user is whatever name is inside a client
certificate signed by the cluster CA (`CN` = username, `O` = group). This lab
creates that certificate through the Kubernetes CSR API, then proves authentication
and authorization separately.

> **Where do I run things?** Everything runs on **`cp`** (`vagrant@cp:~$`), which has
> `openssl`, the admin kubeconfig, and a route to the API at `192.168.56.10:6443`.
> Workers have no admin kubeconfig, so don't use them.
> ```bash
> # run on: host
> cd environment/vagrant-kubeadm
> sg libvirt -c "vagrant ssh cp"
> ```

![Create a user: key, CSR, approve, cert, kubeconfig](../diagrams/03-user-csr.png)

*Commands numbered 1–7 like the boxes: [course notes, ch.3](../../../course-notes/notes.md#creating-a-user-the-7-steps-crowell-fig-312-with-the-commands). This lab groups them into fewer steps.*

---

## Step 1 — Create the user's key and CSR  _(run on: cp)_

```bash
openssl genrsa -out jane.key 2048
openssl req -new -key jane.key -subj "/CN=jane/O=dev" -out jane.csr
```

`CN=jane` becomes the username. `O=dev` becomes the group `dev`.

## Step 2 — Submit a CertificateSigningRequest object  _(run on: cp)_

```bash
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: jane
spec:
  request: $(base64 -w0 < jane.csr)
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF
kubectl get csr          # CONDITION = Pending
```

`signerName: kubernetes.io/kube-apiserver-client` is required for client certs, and
`usages` must be `client auth`.

## Step 3 — Approve it and extract the signed certificate  _(run on: cp)_

```bash
kubectl certificate approve jane
kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt
```

`kubectl get csr` now shows `Approved,Issued`.

## Step 4 — Build a separate kubeconfig for jane  _(run on: cp)_

Use `--kubeconfig` so the admin file at `~/.kube/config` is never modified.

```bash
sudo cat /etc/kubernetes/pki/ca.crt > ca.crt      # ca.crt is root-readable only
kubectl config set-cluster kubernetes --server=https://192.168.56.10:6443 \
  --certificate-authority=ca.crt --embed-certs=true --kubeconfig=jane.kubeconfig
kubectl config set-credentials jane --client-certificate=jane.crt \
  --client-key=jane.key --embed-certs=true --kubeconfig=jane.kubeconfig
kubectl config set-context jane@kubernetes --cluster=kubernetes --user=jane \
  --kubeconfig=jane.kubeconfig
kubectl config use-context jane@kubernetes --kubeconfig=jane.kubeconfig
```

## Step 5 — Connect as jane, before RBAC  _(run on: cp)_

```bash
kubectl --kubeconfig=jane.kubeconfig get pods
# Error from server (Forbidden): pods is forbidden: User "jane" cannot list ...
```

`Forbidden` means **authentication worked** (the API server accepted the cert and
knows she is `jane`). **Authorization** is missing, because no Role is bound yet.

## Step 6 — Grant access, then verify  _(run on: cp, as admin)_

```bash
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n default
kubectl create rolebinding jane-read --role=pod-reader --user=jane -n default

kubectl --kubeconfig=jane.kubeconfig get pods                 # works
kubectl --kubeconfig=jane.kubeconfig delete pod x             # Forbidden (verb not granted)
kubectl --kubeconfig=jane.kubeconfig get nodes                # Forbidden (resource not granted)
kubectl auth can-i list pods -n default --as=jane             # yes
kubectl auth can-i list pods -n kube-system --as=jane         # no (Role is namespaced)
```

## Step 7 — Clean up  _(run on: cp)_

```bash
kubectl delete rolebinding jane-read; kubectl delete role pod-reader
kubectl delete csr jane
rm -f jane.* ca.crt
```

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Unauthorized` / `x509: certificate signed by unknown authority` | wrong or missing CA in the kubeconfig | redo Step 4 with `/etc/kubernetes/pki/ca.crt` |
| `kubectl get csr jane -o jsonpath=...` prints nothing | CSR not approved yet | `kubectl certificate approve jane` |
| `Forbidden` after binding a role | binding in the wrong namespace, or `--user` name differs from `CN` | `kubectl auth can-i ... --as=jane -n <ns>`; compare with the cert `CN` |
| CSR rejected on apply | missing `signerName` or `usages` | use the manifest in Step 2 verbatim |
| certificate stops working after 24h | `expirationSeconds: 86400` | issue a new CSR |

## Exam-speed notes

- The exam usually gives you the CSR manifest shape or lets you use the docs
  (search "Certificate Signing Requests"). Know the three required fields:
  `request`, `signerName`, `usages`.
- Quick check of who a cert is: `openssl x509 -in jane.crt -noout -subject -dates`.
- Verification reflex: `kubectl auth can-i ... --as=jane` (see
  [`../notes-rbac-auth-can-i.md`](../notes-rbac-auth-can-i.md)).

## 30-second self-test

1. Where does Kubernetes store the user `jane`? → **Nowhere.** The identity is the
   `CN` in a certificate signed by the cluster CA.
2. What does `Forbidden` (vs `Unauthorized`) tell you? → Authentication succeeded;
   RBAC denies the action.
3. Which field of the cert is the group? → `O` (Organization).
4. Which `signerName` do you use for a user client cert? →
   `kubernetes.io/kube-apiserver-client`.

Back to [domain index](../README.md) · [repo index](../../../README.md).
