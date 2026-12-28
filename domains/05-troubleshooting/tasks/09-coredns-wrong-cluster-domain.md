# Task 09 — Pods can't resolve Service names: wrong domain in the Corefile

🎯 **Domain 05 — Troubleshooting (30%)** → **Troubleshoot services and networking**.
Also Domain 03 → "Understand and use CoreDNS".
⏱️ Budget: **7 min** · 🖥️ Environment: **vagrant-kubeadm** (cp + worker1) · Solved in ~15 min with hints.

> Solved live on 2026-12-28. Backlog item S3.

![DNS search list and CoreDNS](../../03-services-networking/diagrams/01-dns-search-coredns.png)

*Commands numbered 1–6 like the boxes: [notes-services-networking.md §4](../../03-services-networking/notes-services-networking.md#dns-lookup-commands).*

---

## Setup — break it  _(run on: cp)_

```bash
kubectl get pods -n kube-system                     # all Running first
sudo mkdir -p /root/.lab-backup
kubectl -n kube-system get cm coredns -o yaml | sudo tee /root/.lab-backup/coredns-cm.yaml >/dev/null
kubectl -n kube-system get cm coredns -o yaml \
  | sed 's/kubernetes cluster.local in-addr.arpa/kubernetes cluster.lokal in-addr.arpa/' \
  | kubectl apply -f -
kubectl -n kube-system rollout restart deploy coredns
kubectl create ns dns-lab
kubectl -n dns-lab create deploy web --image=nginx
kubectl -n dns-lab expose deploy web --port=80
```

Best done by someone else, so you don't know the cause.

## Task

> In namespace `dns-lab`, Service `web` (nginx) is running. Pods can't resolve the
> Service name: `nslookup web` fails, although the Service and its pod are up. Fix it
> without deleting and recreating anything.

## Check

```bash
kubectl -n dns-lab run t --image=busybox:1.28 --rm -it --restart=Never -- nslookup web
# Name: web   Address 1: 10.104.66.235 web.dns-lab.svc.cluster.local
```

---

<details><summary><b>Path I actually took (open after trying)</b></summary>

| # | Command | What I saw | What it told me |
|---|---------|-----------|-----------------|
| 1 | `nslookup web` from a busybox pod | `Server: 10.96.0.10` ... `can't resolve 'web'` | DNS answers, but not with the Service. |
| 2 | `kubectl -n kube-system describe pod` (coredns) | `Readiness probe failed: ... :8181/ready: context deadline exceeded` | ⚠️ **Red herring:** an old event from startup. |
| 3 | "should I look at the static pod YAML?" | — | ⚠️ **Wrong place:** CoreDNS is a Deployment, not a static pod. Only apiserver, etcd, scheduler and controller-manager live in `/etc/kubernetes/manifests/`. |
| 4 | `kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide` | both `1/1 Running`, 0 restarts | the server is healthy, so its **config** is the suspect. |
| 5 | `kubectl -n kube-system describe deploy coredns` → Volumes | `config-volume: ConfigMap coredns` → `/etc/coredns` | the Corefile comes from a ConfigMap. |
| 6 | `kubectl -n kube-system get cm coredns -o yaml` | `kubernetes cluster.lokal in-addr.arpa ip6.arpa` | **the cause.** |
| 7 | `cat /etc/resolv.conf` in a pod | `search dns-lab.svc.cluster.local svc.cluster.local cluster.local` | pods ask for `cluster.local`, CoreDNS only owns `cluster.lokal`. |
| 8 | `kubectl -n kube-system edit cm coredns` (`lokal` → `local`) | — | the `reload` plugin picks it up after the ConfigMap volume syncs. |
| 9 | the check | `web.dns-lab.svc.cluster.local → 10.104.66.235` | fixed. |

</details>

<details><summary><b>Solution (short)</b></summary>

```bash
kubectl -n kube-system edit cm coredns        # kubernetes cluster.lokal → cluster.local
kubectl -n kube-system rollout restart deploy coredns   # optional: don't wait for reload
```

</details>

## Reset / cleanup  _(run on: cp)_

```bash
kubectl apply -f /root/.lab-backup/coredns-cm.yaml     # only if you didn't fix it
kubectl delete ns dns-lab
```

---

## Lessons

- **CoreDNS is a Deployment configured by a ConfigMap** (`kube-system/coredns`). It is
  not a static pod, so `/etc/kubernetes/manifests/` is the wrong place.
- **Pods `1/1 Running` but wrong answers → check the config**, not the pods.
- **The Corefile `kubernetes <zone>` must match the kubelet's `clusterDomain`**
  (`/var/lib/kubelet/config.yaml`, which the kubelet writes into every pod's
  `search` line).
- **The clue was in the first output:** `Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.lokal`.
  That reverse lookup is answered from the same `kubernetes` line.
- **busybox hides the search expansion.** On failure it prints only the name you
  typed. Ask for the FQDN with a trailing dot to test one exact name.
- **Check that an event is current** (age, `READY`, restarts) before chasing it.
- `busybox:1.28` worked fine for `nslookup` on this lab.

See also: [`../notes-troubleshooting.md`](../notes-troubleshooting.md) §4 ·
[`../../03-services-networking/notes-services-networking.md`](../../03-services-networking/notes-services-networking.md) §4 ·
[`BACKLOG.md`](BACKLOG.md).

Back to [domain index](../README.md).
