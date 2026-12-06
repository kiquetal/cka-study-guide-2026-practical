# Task 01 — Node `NotReady`: kubelet points at the wrong API port

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot clusters and nodes**.
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp + worker1)

> Solved live on 2026-12-06. The "Path I actually took" section is the real
> sequence, including the wrong turn, so the reasoning can be replayed.

---

## Setup — break it  _(run on: worker1)_

```bash
sudo mkdir -p /root/.lab-backup
sudo cp -n /etc/kubernetes/kubelet.conf /root/.lab-backup/kubelet.conf
sudo sed -i 's#https://192.168.56.10:6443#https://192.168.56.10:6444#' /etc/kubernetes/kubelet.conf
sudo systemctl restart kubelet
```

Wait ~40s. Best done by someone else, so you don't know the cause.

## Task

> Node `worker1` is `NotReady`, even though its kubelet is running. Find the cause
> and make it `Ready` again.

## Check

```bash
kubectl get nodes          # on cp → worker1 Ready
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Where | Command | What I saw | What it told me |
|---|-------|---------|-----------|-----------------|
| 1 | cp | `kubectl describe node worker1` → Conditions | every condition `Unknown`, reason `Kubelet stopped posting node status` | `Unknown` ≠ `False`: the control plane hears **nothing** from the kubelet. Not a node problem it reported, a **lost contact** problem. |
| 2 | worker1 | `systemctl status kubelet` | `active (running)` | the service is up, so the kubelet runs but can't reach the API server. |
| 3 | worker1 | `sudo journalctl -u kubelet -n 30 --no-pager` | `node "worker1" not found` | ⚠️ **Wrong turn:** I read this as "the join never ran". It doesn't mean that. The node exists (step 1 showed it). The kubelet just can't fetch its Node object because it can't reach the API. A side effect, not the cause. |
| 4 | worker1 | `sudo journalctl -u kubelet -n 100 --no-pager \| grep -i -E "dial tcp\|refused\|timeout"` | `dial tcp 192.168.56.10:6444: connect: connection refused` | **the real cause:** right IP, wrong port. |
| 5 | worker1 | `ps aux \| grep [k]ubelet` | `--kubeconfig=/etc/kubernetes/kubelet.conf` | the journal doesn't say which file holds the address. The process command line does. |
| 6 | worker1 | `sudo grep server /etc/kubernetes/kubelet.conf` | `server: https://192.168.56.10:6444` | the bad value, in the file. |
| 7 | cp | `sudo grep -E 'secure-port\|advertise-address' /etc/kubernetes/manifests/kube-apiserver.yaml` and `sudo ss -ltnp \| grep kube-apiserver` | `--secure-port=6443`, listening on `*:6443` | proof of the **correct** value, from the source. worker1 itself can't tell you. |
| 8 | worker1 | `sudo sed -i 's#:6444#:6443#' /etc/kubernetes/kubelet.conf` then `sudo systemctl restart kubelet` | — | the kubelet reads `kubelet.conf` only at start, so restart is required. |
| 9 | cp | `kubectl get nodes -w` | `worker1 Ready` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
# worker1
sudo sed -i 's#:6444#:6443#' /etc/kubernetes/kubelet.conf
sudo systemctl restart kubelet
```

</details>

## Reset  _(run on: worker1, only if you didn't fix it)_

```bash
sudo cp /root/.lab-backup/kubelet.conf /etc/kubernetes/kubelet.conf
sudo systemctl restart kubelet
```

---

## Lessons

- **Logs → what's wrong. Process command line → which file. Source → correct value.**
  ```
  journal  "can't reach X:6444"           → kubelet has a wrong API address
  ps / systemctl cat kubelet              → --kubeconfig=/etc/kubernetes/kubelet.conf
  grep server kubelet.conf                → :6444
  kube-apiserver.yaml / ss -ltnp on cp    → real port 6443
  ```
- **`Unknown` vs `False` in node conditions:** `Unknown` = no heartbeat (kubelet down
  or can't reach the API). `False`/`True` = the kubelet is reporting.
- **`node "X" not found` in kubelet logs** after a node was working = can't reach the
  API, not "never joined". Check `kubectl get nodes` first: if the node is listed, it
  joined.
- **Prove the correct value** by comparing with a working source: the API server's
  manifest, `ss -ltnp`, a working kubeconfig (`kubectl config view --minify`), or a
  healthy node's `kubelet.conf`.
- `--bootstrap-kubeconfig` is only used for the first join (TLS bootstrap). After
  that the kubelet uses `--kubeconfig`.

## Reference — find the real API server address and port

```bash
# on cp: what the API server is configured with
sudo grep -E 'secure-port|advertise-address' /etc/kubernetes/manifests/kube-apiserver.yaml
#   - --advertise-address=192.168.56.10
#   - --secure-port=6443

# on cp: what is actually listening
sudo ss -ltnp | grep kube-apiserver
#   LISTEN ... *:6443 ... users:(("kube-apiserver",...))

# on cp: the address a working kubeconfig uses
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'; echo
#   https://192.168.56.10:6443

# on any node: the address this node's kubelet uses
sudo grep server /etc/kubernetes/kubelet.conf

# on a worker: test a port directly (any reply = API server is there)
curl -k https://192.168.56.10:6443/healthz
```

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §1 ·
[`../../01-cluster-architecture/notes-kubelet-systemd-journald.md`](../../01-cluster-architecture/notes-kubelet-systemd-journald.md) ·
[`../../../environment/notes-libvirt-nat-and-node-ips.md`](../../../environment/notes-libvirt-nat-and-node-ips.md).

Back to [domain index](../README.md).
