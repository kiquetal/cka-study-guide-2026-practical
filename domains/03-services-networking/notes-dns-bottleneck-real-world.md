# DNS in the real world: is CoreDNS the bottleneck?

🎯 **Exam scope:** the *broken DNS* cases are exam material (Troubleshooting: services and
networking; CoreDNS). The *slow DNS* cases (load, `ndots`, conntrack) are 🚀 real-world depth,
but the method (find the layer before blaming a component) is the same skill.

**Status:** from docs and known behavior. **Not run on the lab** (VMs off when written). Run the
plan in §5 when they are up and write the real output here.

---

## 1. The rule: find the layer first

DNS in a pod has several hops. The delay or failure can sit at any of them:

```
 app ─▶ pod resolv.conf ─▶ Service 10.96.0.10 ─▶ kube-proxy ─▶ CoreDNS pod ─▶ API watch data
                                                                    │
                                                                    └─▶ forward ─▶ node resolver ─▶ upstream
```

Blaming CoreDNS is a guess until a test points at it. Use the two tests that split the path:

```
 A  via the Service IP      dig web.default.svc.cluster.local            (normal path)
 B  straight to a CoreDNS   dig @<coredns-pod-ip> web.default.svc.cluster.local
                            pod IP (skips kube-proxy)

   A slow, B fast  →  the path TO CoreDNS (kube-proxy, conntrack, CNI)  — NOT CoreDNS
   A slow, B slow  →  CoreDNS itself (CPU, replicas) or what it depends on
```

Use fully qualified names with `dig` (`web.default.svc.cluster.local`). `dig` does **not** apply
the search list or `ndots` unless you add `+search`. To test what an application sees, use a tool
that uses the system resolver: `curl`, `getent`, `nslookup`.

## 2. The real-world scenarios

| # | Symptom you see | First test | Usual cause | Fix |
|---|-----------------|------------|-------------|-----|
| 1 | Calls to **outside** names are slow, internal fine | §3 `ndots` test | `ndots:5` makes an outside name try 4-5 wrong names first | use FQDN with trailing dot, or `dnsConfig` `ndots: 2` |
| 2 | **Random** delays, often exactly ~5 s | A vs B, then `tcpdump` | UDP/conntrack race when A and AAAA queries go out together on a busy node | node-local DNS cache (🚀), or `single-request-reopen` option |
| 3 | **Everything** fails, internal and outside | `kubectl -n kube-system get pods -l k8s-app=kube-dns` ; `get endpoints kube-dns -n kube-system` | CoreDNS down, crash-looping, or no ready endpoints | fix the pods (logs), CNI, node |
| 4 | **Only outside** names fail, internal fine | `dig @<node-resolver>` from the node; CoreDNS logs | upstream (`forward . /etc/resolv.conf`) dead, or a loop | fix the node's resolver |
| 5 | CoreDNS **crash-loops** with `Loop ... detected` | `kubectl -n kube-system logs` | node `/etc/resolv.conf` points at `127.0.0.53` (systemd-resolved stub), so CoreDNS forwards to itself | kubelet `resolvConf: /run/systemd/resolve/resolv.conf` |
| 6 | **Under load**: `SERVFAIL`, timeouts, latency grows with traffic | metrics + `top` (§4) | too few replicas, CPU limit, cache misses | scale, raise limits, check upstream |
| 7 | Internal name fails, **pod IP works** | `nslookup web` and the Corefile | wrong cluster domain, wrong namespace in the name, Corefile typo | fix the Corefile (task 09) |

Scenario 5 is close to what your lab hit: the Vagrant box's `/etc/resolv.conf` reverted to the
`127.0.0.53` stub (see `environment/vagrant-kubeadm/TROUBLESHOOTING-SETUP.md` §7). A node whose
resolver is the stub can break a pod's outside lookups or make CoreDNS detect a loop.

## 3. Prove `ndots` amplification (scenario 1)

```bash
# from a netshoot pod (see notes-netshoot.md)
cat /etc/resolv.conf        # search ...svc.cluster.local ... ; options ndots:5

# time the name lookup the way an app does it (uses the search list)
curl -so /dev/null -w 'no dot:   %{time_namelookup}s\n' http://example.com
curl -so /dev/null -w 'with dot: %{time_namelookup}s\n'  http://example.com.

# see the extra queries on the wire
tcpdump -ni eth0 port 53 &
curl -so /dev/null http://example.com
kill %1
#   expect several queries: example.com.default.svc.cluster.local, example.com.svc.cluster.local,
#   example.com.cluster.local, ... and only then example.com
```

With `ndots:5`, any name with fewer than 5 dots gets the search list tried first. Internal Service
names (`web`, `web.default`) are meant for that. Outside names pay the price.

## 4. Look at CoreDNS itself

```bash
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide     # RESTARTS, node
kubectl -n kube-system top pods -l k8s-app=kube-dns             # needs metrics-server
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=50
kubectl -n kube-system describe pod -l k8s-app=kube-dns | grep -A3 -iE 'limits|last state'

# its own metrics (the default Corefile has the prometheus :9153 plugin)
kubectl -n kube-system port-forward deploy/coredns 9153:9153 &
curl -s localhost:9153/metrics | grep -E 'coredns_dns_requests_total|coredns_dns_responses_total|coredns_cache_(hits|misses)_total'
curl -s localhost:9153/metrics | grep coredns_dns_request_duration_seconds_sum
kill %1
```

| Metric | What a bad value means |
|--------|------------------------|
| `coredns_dns_responses_total{rcode="SERVFAIL"}` rising | CoreDNS cannot answer, often upstream trouble |
| `coredns_cache_misses_total` much larger than hits | every lookup goes upstream |
| `coredns_dns_request_duration_seconds` growing with load | saturation |
| pod restarts, `OOMKilled` | memory limit too low |

## 5. Plan for when the VMs are up (nothing here is run yet)

**Read-only baseline first** (changes nothing):

```bash
kubectl -n kube-system get deploy coredns                       # note the replica count (kubeadm default: 2)
kubectl -n kube-system get pods -l k8s-app=kube-dns -o wide
kubectl -n kube-system get endpoints kube-dns
kubectl -n kube-system get cm coredns -o yaml                   # read the Corefile
kubectl run t --rm -it --image=nicolaka/netshoot --restart=Never -- bash
#   inside: cat /etc/resolv.conf ; dig web... (tests A and B from §1) ; the ndots test from §3
```

**Then an optional, reversible break** (write the original values down first):

```bash
kubectl -n kube-system scale deploy coredns --replicas=1        # less capacity
# inside the netshoot pod: fire many lookups and count the slow or failed ones
for i in $(seq 1 200); do (dig +tries=1 +time=2 web.default.svc.cluster.local >/dev/null || echo FAIL) & done; wait
kubectl -n kube-system scale deploy coredns --replicas=2        # restore (use the number you noted)
```

**Questions the run should answer**
1. What are the A and B query times on a healthy cluster? (your baseline)
2. Does `example.com` vs `example.com.` differ in `time_namelookup`?
3. How many DNS packets does one outside lookup produce?
4. Does dropping to 1 replica change anything at this small size? (It may not, and that is a
   useful result: CoreDNS is rarely the bottleneck at lab scale.)

Back to [services & networking notes](notes-services-networking.md) ·
[netshoot](notes-netshoot.md) · [INDEX](../../INDEX.md).
