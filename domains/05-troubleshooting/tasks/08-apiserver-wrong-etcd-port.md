# Task 08 — `kubectl` refused: the API server dials etcd on the wrong port

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot cluster components**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp)

> Solved live on 2026-12-20 in about 9 minutes. Backlog item C2. Most of the time went
> on finding the right log.

---

## Setup — break it  _(run on: cp)_

```bash
kubectl get pods -n kube-system        # all Running first, so the backup is a good copy
sudo mkdir -p /root/.lab-backup
sudo cp -a /etc/kubernetes/manifests/kube-apiserver.yaml /root/.lab-backup/
sudo sed -i 's#--etcd-servers=https://127.0.0.1:2379#--etcd-servers=https://127.0.0.1:2378#' \
  /etc/kubernetes/manifests/kube-apiserver.yaml
```

Wait ~60s. Best done by someone else, so you don't know the cause.

## Task

> On `cp`, `kubectl get nodes` returns `connection refused` on `192.168.56.10:6443`.
> Find the cause and make `kubectl` work again.

## Check

```bash
kubectl get nodes          # on cp → cp and worker1 Ready
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Where | Command | What I saw | What it told me |
|---|-------|---------|-----------|-----------------|
| 1 | cp | `kubectl get nodes` | `connection refused` on 6443 | nothing listens on 6443: the API server is down. |
| 2 | cp | `journalctl -u kubelet` | `dial tcp 192.168.56.10:6443: connect: connection refused ... pod="kube-system/kube-apiserver-cp"` | ⚠️ **Symptom, not cause:** the kubelet can't reach the API server either. It doesn't say why the API server is down. |
| 3 | cp (root) | `tail /var/log/pods/kube-system_kube-apiserver-cp_*/kube-apiserver/*.log` | `grpc: addrConn.createTransport failed to connect to {Addr: "127.0.0.1:2378"} ... connection refused` | **the cause:** the apiserver dials etcd on port 2378. |
| 4 | cp | `sudo grep listen-client-urls /etc/kubernetes/manifests/etcd.yaml` and `sudo ss -ltnp \| grep etcd` | `127.0.0.1:2379` and `192.168.56.10:2379` | the real etcd client port is 2379. Proof from the target, not from memory. |
| 5 | cp | `sudo sed -i 's#127.0.0.1:2378#127.0.0.1:2379#' /etc/kubernetes/manifests/kube-apiserver.yaml` | — | the kubelet recreates the static pod on save. |
| 6 | cp | `kubectl get nodes` (after ~60s) | `cp` and `worker1` `Ready` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
sudo sed -i 's#127.0.0.1:2378#127.0.0.1:2379#' /etc/kubernetes/manifests/kube-apiserver.yaml
kubectl get nodes      # wait 30–60s
```

</details>

## Reset  _(run on: cp, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

---

## Muscle memory — type these without looking

```bash
sudo -i                                                              # /var/log/pods is root-only
tail -n 20 /var/log/pods/kube-system_kube-apiserver-cp_*/kube-apiserver/*.log
grep listen-client-urls /etc/kubernetes/manifests/etcd.yaml          # where etcd really listens
ss -ltnp | grep etcd
grep etcd-servers /etc/kubernetes/manifests/kube-apiserver.yaml      # where the apiserver dials
exit                                                                 # back to vagrant, kubectl works again
```

## Lessons

- **The kubelet exists on `cp` too.** `journalctl -u kubelet` works there. The
  apiserver is a static pod, not a systemd unit, so `journalctl -u kube-apiserver`
  finds nothing.
- **A `connection refused` in the kubelet journal is a symptom.** The cause is in the
  component's own log: `/var/log/pods/<ns>_<pod>_<uid>/<container>/N.log`.
- **Compare against the target.** The log gives the wrong value, the service being
  dialed gives the right one:
  ```
  connection error  → compare with the service dialed (etcd.yaml, ss -ltnp)
  file / flag error → compare with the filesystem or the docs
  ```
- **etcd ports:** `2379` = client (what the apiserver uses), `2380` = peer traffic
  between etcd members.
- **`kubectl` as root fails.** The kubeconfig is in `/home/vagrant/.kube/config`, root
  has none, so `kubectl` falls back to `localhost:8080`. Use `exit` back to `vagrant`,
  or `export KUBECONFIG=/etc/kubernetes/admin.conf`.
- **`sudo` + `*` on a root-only folder fails.** Your shell expands the glob. Use
  `sudo -i` first (see [`02-apiserver-bad-flag.md`](02-apiserver-bad-flag.md)).
- **`journalctl --since "10 min ago"`** limits the output to recent lines.

See also: [`02-apiserver-bad-flag.md`](02-apiserver-bad-flag.md) ·
[`01-kubelet-wrong-api-port.md`](01-kubelet-wrong-api-port.md) ·
[`../notes-troubleshooting.md`](../notes-troubleshooting.md) §2 ·
diagram [`../diagrams/06-apiserver-down.png`](../diagrams/06-apiserver-down.png) ·
[`../../01-cluster-architecture/notes-interacting-with-control-plane.md`](../../01-cluster-architecture/notes-interacting-with-control-plane.md).

Back to [domain index](../README.md).
