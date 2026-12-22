# Lab 02 — etcd snapshot save and restore

🎯 **Domain 01 — Cluster Architecture (25%)** → **Manage the lifecycle of Kubernetes
clusters**. ⏱️ Budget: **20 min** · 🖥️ Environment: **vagrant-kubeadm** (cp)

> 🕓 **In progress** (2026-12-21). Snapshot save done. Restore not yet done. The path
> below is the real one, wrong turns included.

---

## Task

> On `cp`, create a Deployment `before-backup`. Save an etcd snapshot to
> `/opt/backup/etcd-snap.db` and verify it. Then create a Deployment `after-backup`.
> Restore the snapshot to `/var/lib/etcd-restore` and make the cluster use it.
> Afterwards, `before-backup` must exist and `after-backup` must not.

Allowed docs, as on the exam: kubernetes.io ("Operating etcd clusters for Kubernetes")
and `--help` in the terminal. **etcd.io is not allowed on the CKA** (only on the CKS;
see the [LF allowed resources page](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed)).

## Check

```bash
kubectl get deploy before-backup     # exists
kubectl get deploy after-backup      # NotFound
```

---

## Setup — get `etcdctl` on the node  _(run on: cp)_

On the exam `etcdctl` is normally installed. On this lab it wasn't: the binary only
ships inside the etcd image.

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `apt-get install etcd` | installed 3.3.25 | ⚠️ **Wrong turn:** on Ubuntu 22.04 `etcd` pulls in `etcd-client` **and** `etcd-server`. The server became `etcd.service`, enabled at boot, and tried to use `/var/lib/etcd` (the cluster's data folder). It failed (`error listing data dir`), so no damage, but it would race the static pod after a reboot. |
| 2 | `etcdctl version` | `No help topic for 'version'` | 3.3 defaults to the old v2 API. It's also far older than the cluster's etcd 3.7.0. |
| 3 | `apt-get remove etcd etcd-server etcd-client` | — | remove both. |
| 4 | `grep image: /etc/kubernetes/manifests/etcd.yaml` | `registry.k8s.io/etcd:3.7.0-0` | the version to install. |
| 5 | download `etcd-v3.7.0-linux-amd64.tar.gz` from the etcd GitHub releases, `install` `etcdctl` and `etcdutl` to `/usr/local/bin/` | `etcdctl version: 3.7.0` | client matches the server. |

## Path I actually took — snapshot save  _(run on: cp, as root)_

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `etcdctl --endpoints $ENDPOINTS snapshot save snapsshot.db` (as `vagrant`) | `could not open snapsshot.db.part: permission denied` | etcdctl writes a `.part` file first, before connecting. The user couldn't write in the current folder. The cert keys and `/opt` are root-only too, so run as root. |
| 2 | same, as root | `created temporary db file`, then hangs | ⚠️ connected to nothing: no TLS flags. etcd requires client certs, and etcdctl retries silently. `--dial-timeout=5s` makes it fail fast with an error. |
| 3 | read the kubernetes.io page | flags `--cacert`, `--cert`, `--key` | the docs give the names; `etcd.yaml` gives the paths. |
| 4 | `etcdctl --endpoints $ENDPOINTS --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key --cacert=/etc/kubernetes/pki/etcd/ca.crt member list` | `f0e4577804b51494, started, cp, ...` | test the connection with a cheap command before the real one. |
| 5 | same flags, `snapshot save /opt/backup/etcd-snap.db` | `Snapshot saved`, 4.1 MB, `etcd-version 3.7.0` | saved. |
| 6 | `kubectl get deploy before-backup` | `NotFound` | ⚠️ **Order mistake:** the marker Deployment was never created, so the snapshot doesn't contain it. Create it, then save the snapshot again. |

_Restore: to be filled in._

---

## Lessons so far

- **`apt install etcd` on Ubuntu installs a second etcd server.** Never install the
  server package on a kubeadm node. Use the release tarball matching the image tag.
- **Check `etcdctl version` first.** A v2-era client fails with confusing messages.
- **`etcdctl` vs `etcdutl`:** `etcdctl` talks to a running server (`snapshot save`,
  `member list`). Since etcd 3.5, the file-only commands (`snapshot status`,
  `snapshot restore`) are deprecated in `etcdctl` and live in `etcdutl`.
- **Hang with no error = TLS.** Add `--dial-timeout=5s`, or read etcd's own log:
  `grep -i -E 'rejected|handshake|bad certificate' /var/log/pods/kube-system_etcd-cp_*/etcd/*.log`.
  Grep the whole file; `tail -n 20` misses it because etcd logs a lot.
- **Test with `member list` before `snapshot save`.**
- **`sudo -i` drops your variables** (`$ENDPOINTS`). Set them again as root.
- **`apply request took too long`** in the etcd log = slow disk. Harmless on the lab;
  on a real cluster it points at the disk under etcd.

See also: [`../notes-cluster-architecture.md`](../notes-cluster-architecture.md) §3 ·
[`../notes-interacting-with-control-plane.md`](../notes-interacting-with-control-plane.md).

Back to [domain index](../README.md).
