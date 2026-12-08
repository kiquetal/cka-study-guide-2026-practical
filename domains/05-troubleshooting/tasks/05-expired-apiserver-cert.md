# Task 05 — `kubectl` fails: the API server's serving certificate has expired

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot cluster components**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp) · Solved in ~4 min.

> Solved live on 2026-12-08. Backlog item N8.

---

## Setup — break it  _(run on: cp)_

Replaces `apiserver.crt` with a copy signed by the same CA that expired 35 days ago
(same key, subject and SANs). The original is saved first.

```bash
sudo mkdir -p /root/.lab-backup
sudo cp -a /etc/kubernetes/pki/apiserver.crt /etc/kubernetes/pki/apiserver.key /root/.lab-backup/
sudo python3 - <<'EOF'
import datetime
from cryptography import x509
from cryptography.hazmat.primitives import serialization
d = "/etc/kubernetes/pki/"
old = x509.load_pem_x509_certificate(open(d+"apiserver.crt","rb").read())
ca  = x509.load_pem_x509_certificate(open(d+"ca.crt","rb").read())
cak = serialization.load_pem_private_key(open(d+"ca.key","rb").read(), None)
key = serialization.load_pem_private_key(open(d+"apiserver.key","rb").read(), None)
now = datetime.datetime.utcnow()
b = (x509.CertificateBuilder().subject_name(old.subject).issuer_name(ca.subject)
     .public_key(key.public_key()).serial_number(x509.random_serial_number())
     .not_valid_before(now - datetime.timedelta(days=400))
     .not_valid_after(now - datetime.timedelta(days=35)))
for e in old.extensions:
    b = b.add_extension(e.value, e.critical)
c = b.sign(cak, old.signature_hash_algorithm)
open(d+"apiserver.crt","wb").write(c.public_bytes(serialization.Encoding.PEM))
EOF
# restart the apiserver static pod so it loads the expired cert:
sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/ && sleep 5 \
  && sudo mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/
```

Best done by someone else, so you don't know the cause.

## Task

> `kubectl get nodes` on cp fails with a TLS error. Make it work again, all 3 nodes `Ready`.

## Check

```bash
kubectl get nodes
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -dates
```

---

<details><summary><b>Path I actually took</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl get nodes` | `tls: failed to verify certificate` | the **client** (kubectl) rejected the cert the server presented. |
| 2 | read `/etc/kubernetes/manifests/kube-apiserver.yaml` | `--tls-cert-file` points to `/etc/kubernetes/pki/apiserver.crt` | the manifest names the serving cert file. |
| 3 | `sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -subject -issuer -dates` | `notAfter=Nov 3 2026`, today is Dec 8 2026 | expired about 5 weeks ago. |
| 4 | `sudo kubeadm certs renew apiserver` | — | renews only that cert. |
| 5 | `kubectl get nodes` | all `Ready` | fixed, **without restarting the apiserver**. |

⚠️ **Wrong assumption (mine, not yours):** I said the apiserver needs a restart to
serve a renewed cert. It didn't. The cluster recovered without one, so the
apiserver picked up the new file on its own (observed, not looked up). Don't count
on this for other certs. Component client certs (scheduler, controller-manager) and
etcd certs may still need a static pod restart. Verify on each.

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
sudo kubeadm certs check-expiration          # which certs are expired
sudo kubeadm certs renew apiserver           # or: renew all
kubectl get nodes
```

</details>

## Reset  _(run on: cp, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/apiserver.crt /root/.lab-backup/apiserver.key /etc/kubernetes/pki/
```

---

## Muscle memory — type these without looking

```bash
# 1. find the cert file the apiserver uses
sudo grep tls-cert-file /etc/kubernetes/manifests/kube-apiserver.yaml
# 2. read its dates, subject, issuer
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -subject -issuer -dates
# 3. compare with today
date
# 4. check every cert at once (works with the apiserver down)
sudo kubeadm certs check-expiration
# 5. renew one cert, or all
sudo kubeadm certs renew apiserver
sudo kubeadm certs renew all
# 6. verify
kubectl get nodes
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -enddate
```

## Lessons

- **Read the error side:** `x509: certificate has expired` printed by kubectl means
  kubectl rejected a cert **the server presented**. A rejected client cert shows up
  as `Unauthorized` or `tls: bad certificate` instead.
- **Manifest → file → dates:** `--tls-cert-file` in the static pod manifest, then
  `openssl x509 -noout -dates`.
- `kubeadm certs check-expiration` reads files on disk, so it works while the
  apiserver is down. It does not show which file the running apiserver uses.
- `kubeadm certs renew <name>` renews one cert; `renew all` renews every one.
- After a renewal, check whether the component picked it up. Don't assume either way.

See also: [`../../01-cluster-architecture/notes-kubeadm-certificates.md`](../../01-cluster-architecture/notes-kubeadm-certificates.md).

Back to [domain index](../README.md).
