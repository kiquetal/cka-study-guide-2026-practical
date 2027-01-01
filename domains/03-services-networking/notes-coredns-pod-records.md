# CoreDNS pod records: `pods disabled`, `insecure`, `verified`

🎯/🚀 **Scope:** CoreDNS configuration is exam territory (Corefile zone, forward, restart). The
pod-record mode is a detail inside that line. Know what it is and where to look. The security
angle is 🚀 real-world.

**Status:** behavior taken from the CoreDNS `kubernetes` plugin docs. **Not run on the lab**
(VMs off). The lab steps in §5 are a plan.

---

## 1. What a pod record is

Besides Service names, CoreDNS can answer for a **pod IP**, using the IP with dashes:

```
 pod IP 10.244.2.7 in namespace dns-lab
   →  10-244-2-7.dns-lab.pod.cluster.local   →  A 10.244.2.7
      └ dashed IP └ namespace └ "pod" subdomain
```

Compare with a Service name, which is the normal way apps find each other:

```
 Service:  web.dns-lab.svc.cluster.local        →  Service IP   (svc)
 Pod:      10-244-2-7.dns-lab.pod.cluster.local →  that pod IP  (pod)
```

Whether CoreDNS answers pod records at all is decided by **one word** on the `kubernetes` line
of the Corefile: the **pod mode**.

```
 kubernetes cluster.local in-addr.arpa ip6.arpa {
     pods insecure          ← this word: disabled | insecure | verified
     fallthrough in-addr.arpa ip6.arpa
     ttl 30
 }
```

## 2. The three modes

| Mode | What CoreDNS does | Checks Kubernetes? | Memory |
|------|-------------------|--------------------|--------|
| `disabled` | answers `NXDOMAIN` for every pod name. **This is the plugin's default** if you omit `pods` | no | lowest |
| `insecure` | answers an A record for **any** dashed IP in the name, whether or not a pod has it | **no** | low |
| `verified` | answers only if a pod with that IP **exists in that same namespace** | **yes** (watches all pods) | highest |

The kubeadm default Corefile normally has `pods insecure` (for backward compatibility with the
old kube-dns). Check yours, do not assume.

## 3. The same three questions, three modes

Assume pod `web-b` has IP `10.244.2.7` and runs in namespace `dns-lab`.

```
 query                                              disabled     insecure          verified
 ─────────────────────────────────────────────────  ───────────  ────────────────  ─────────────
 10-244-2-7.dns-lab.pod.cluster.local   (real pod)  NXDOMAIN     A 10.244.2.7      A 10.244.2.7
 10-1-2-3.dns-lab.pod.cluster.local     (no such    NXDOMAIN     A 10.1.2.3  ←!    NXDOMAIN
                                         pod)
 10-244-2-7.other.pod.cluster.local     (right IP,  NXDOMAIN     A 10.244.2.7      NXDOMAIN
                                         wrong ns)
```

The middle row is the whole point. `insecure` does no lookup: it just turns the dashes back into
dots. Anyone can make CoreDNS vouch for any IP. `verified` only vouches for pods that really
exist in that namespace.

```
   insecure                       verified                        disabled
 ┌──────────────┐             ┌──────────────┐               ┌──────────────┐
 │ name → IP    │             │ name → IP    │               │              │
 │ (just        │             │ + is there a │               │ always       │
 │ reformat)    │             │ pod with it  │               │ NXDOMAIN     │
 └──────────────┘             │ in this ns?  │               └──────────────┘
                              └──────┬───────┘
                                     ▼ needs a watch on ALL pods (more memory)
```

## 4. Why it exists, and when it matters

- It was kept for **backward compatibility** with kube-dns and to help with **TLS**: a client
  connecting straight to a pod by a name (for example with a certificate issued for that name).
- Most applications never use it. They use **Service names**. For one specific pod, the normal
  answer is a **headless Service** or a **StatefulSet**, which give stable names:
  `<pod>.<headless-svc>.<ns>.svc.cluster.local`.
- **Security (`insecure`):** because it answers for any IP, it can be abused together with
  wildcard certificates. That is the documented reason `verified` exists.
- **Cost (`verified`):** it keeps a watch on every pod, so CoreDNS needs noticeably more memory
  in a big cluster.

**Rule of thumb:** `disabled` if nobody uses pod names, `verified` if something does,
`insecure` only if you need the old behavior.

## 5. Check and change it

```bash
# 1. what does my cluster use? (look at the line after "kubernetes")
kubectl -n kube-system get cm coredns -o jsonpath='{.data.Corefile}' | grep -A4 kubernetes

# 2. edit the mode
kubectl -n kube-system edit cm coredns            # change: pods insecure  →  pods verified
kubectl -n kube-system rollout restart deploy coredns   # sure way to re-read it (the reload plugin may also do it)
```

**Lab plan (not run):** needs a pod IP and a namespace.

```bash
kubectl create ns dns-lab && kubectl -n dns-lab create deploy web --image=nginx
kubectl -n dns-lab get pods -o wide                                   # copy the pod IP, e.g. 10.244.2.7
kubectl -n dns-lab run t --image=busybox:1.28 --rm -it --restart=Never -- \
  nslookup 10-244-2-7.dns-lab.pod.cluster.local                       # the 3 queries of §3
#   also: nslookup 10-1-2-3.dns-lab.pod.cluster.local                 # fake IP
#   short form via the search list: nslookup 10-244-2-7.dns-lab.pod
```

Run the three queries once per mode and fill the table in §3 with your real output. Restore the
original mode afterwards (note it down before editing).

## 6. Where this fits

- It sits on the **same `kubernetes` line** that task 09 broke (`cluster.lokal`). Zone wrong =
  nothing resolves. Pod mode wrong = only pod names resolve differently.
- The search list (`<ns>.svc.cluster.local svc.cluster.local cluster.local`) never includes
  `pod.cluster.local`. You type the pod name yourself, or use the short form
  `10-244-2-7.dns-lab.pod`, which works only because `cluster.local` is in the list.

Related: [CoreDNS and the API server diagram](notes-services-networking.md#4-coredns--in-cluster-dns) ·
[task 09](../05-troubleshooting/tasks/09-coredns-wrong-cluster-domain.md) ·
[DNS bottleneck](notes-dns-bottleneck-real-world.md) · [INDEX](../../INDEX.md).
