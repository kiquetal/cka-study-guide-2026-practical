# Lab 02 — etcd snapshot save and restore

🎯 **Domain 01 — Cluster Architecture (25%)** → **Manage the lifecycle of Kubernetes
clusters**. ⏱️ Budget: **20 min** · 🖥️ Environment: **vagrant-kubeadm** (cp)

> ✅ Solved live on 2026-12-21 (about 35 min including setup; the 20 min budget ran
> over). The path below is the real one, wrong turns included.

---

## Task

> On `cp`, create a Deployment `before-backup`. Save an etcd snapshot to
> `/opt/backup/etcd-snap.db` and verify it. Then create a Deployment `after-backup`.
> Restore the snapshot to `/var/lib/etcd-restore` and make the cluster use it.
> Afterwards, `before-backup` must exist and `after-backup` must not.

![etcd backup and restore](../diagrams/01-etcd-backup-restore.png)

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

## Path I actually took — verify, restore, switch  _(run on: cp)_

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `kubectl create deploy before-backup --image=nginx`, then `snapshot save` again to the same path | new file at 01:07 | the snapshot now contains the marker. Any image works; the Deployment only proves which data the cluster runs on. |
| 2 | `etcdctl snapshot --help` | only `save` | in etcd 3.7, `status` and `restore` are gone from `etcdctl`. |
| 3 | `sudo etcdutl snapshot --write-out=table status /opt/backup/etcd-snap.db` | revision 918796, 570 keys, 4.1 MB, 3.7.0 | verified. No endpoint or certs: `etcdutl` only reads the file. |
| 4 | `kubectl create deploy after-backup --image=nginx` | — | this one is NOT in the snapshot. |
| 5 | `sudo etcdutl --data-dir /var/lib/etcd-restored snapshot restore /opt/backup/etcd-snap.db` | restore ran | ⚠️ **Typo:** `etcd-restored` instead of `etcd-restore`. The grader checks the exact path. Ran it again with the right name (restore refuses an existing folder). |
| 6 | edit `/etc/kubernetes/manifests/etcd.yaml`: the `etcd-data` volume `hostPath.path` → `/var/lib/etcd-restore` | — | only the node-side path changes. Inside the container it is still `/var/lib/etcd`, so `--data-dir` and `mountPath` stay. |
| 7 | wait ~1 min, `kubectl get deploy before-backup after-backup` | `before-backup 1/1`, `after-backup NotFound` | the cluster runs on the restored data. Done. |

```
hostPath  /var/lib/etcd-restore   (folder on the node)  ← the only change
   │ mounted into the container at
mountPath /var/lib/etcd           (inside the container)
   │ etcd reads
--data-dir=/var/lib/etcd
```
Changing all three consistently also works. Changing only `--data-dir` breaks it: the
container looks for a path that isn't mounted.

## Solution (short)  _(run on: cp, as root)_

```bash
kubectl create deploy before-backup --image=nginx
etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /opt/backup/etcd-snap.db
etcdutl snapshot status /opt/backup/etcd-snap.db -w table
kubectl create deploy after-backup --image=nginx
etcdutl snapshot restore /opt/backup/etcd-snap.db --data-dir /var/lib/etcd-restore
vim /etc/kubernetes/manifests/etcd.yaml      # etcd-data hostPath.path: /var/lib/etcd-restore
# wait ~1 min, then restart the apiserver so its cache matches etcd
mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 15 \
  && mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
kubectl get deploy before-backup after-backup
```

## After the restore — three surprises  _(run on: cp)_

| What I saw | Why |
|---|---|
| `etcd-cp` missing from `kubectl get pods` for a moment | the restored data held the **old mirror pod**. The kubelet deleted it (`Deleted mirror pod as it didn't match the static Pod`) and created a new one. The etcd container kept running. |
| `kubectl logs etcd-cp` → `container "etcd" ... is not available` | the new mirror pod's status didn't list the container yet. The log file was fine, in a **new folder** (the pod UID changed): `/var/log/pods/kube-system_etcd-cp_<new-uid>/etcd/0.log`. |
| `kubectl get deploy after-backup` → `NotFound`, but `kubectl get deploy` **lists it** | the API server's **watch cache** still held the pre-restore state. A GET by name reads etcd; a LIST is served from the cache. The kubernetes.io page says to restart the API server after a restore for this reason. |

Restart the API server after a restore (move its manifest out of the folder and back):
```bash
mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/ && sleep 15 \
  && mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
```

## Reset  _(run on: cp, as root)_

```bash
cp /root/.lab-backup/manifests-2026-12-21/etcd.yaml /etc/kubernetes/manifests/etcd.yaml
sleep 60                                    # etcd back on /var/lib/etcd
# restart the API server (see above) so its cache matches etcd again
kubectl delete deploy before-backup after-backup
rm -rf /var/lib/etcd-restore /var/lib/etcd-restored
```

---

## Lessons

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
- **Snapshot order matters.** Create what must survive *before* `snapshot save`.
- **Without `--data-dir`, restore writes into the current folder.** Always give it, and
  check with `ls <dir>` (expect `member`).
- **Change the `hostPath`, not just `--data-dir`.** The flag is a path inside the
  container; the volume decides which node folder that is.
- **`kubectl` is down ~1 min after the manifest edit.** Wait; don't edit again.
- **Restart the API server after a restore.** Its watch cache can keep showing objects
  that are no longer in etcd (LIST shows them, GET says `NotFound`).
- **`apply request took too long`** in the etcd log = slow disk. Harmless on the lab;
  on a real cluster it points at the disk under etcd.

See also: [`../notes-cluster-architecture.md`](../notes-cluster-architecture.md) §3 ·
[`../notes-interacting-with-control-plane.md`](../notes-interacting-with-control-plane.md).

Back to [domain index](../README.md).
