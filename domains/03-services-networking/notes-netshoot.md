# netshoot: a toolbox pod for debugging networking

🎯 **Exam scope:** Troubleshooting "services and networking" (30% domain) and Services &
Networking. netshoot itself is a real-world tool, 🚀 not required. The exam skill is the
**ladder of tests** in §4, which you can also run with `busybox`.

**Status:** from the tool's documented usage. **Not run on the lab** (VMs off). Whether the
exam cluster can pull `nicolaka/netshoot` is **not verified**. Assume it may not, and keep the
busybox fallback in §5.

---

## 1. What it is

`nicolaka/netshoot` is a container image packed with network tools: `curl`, `dig`, `nslookup`,
`ip`, `ss`, `tcpdump`, `traceroute`, `mtr`, `nmap`, `nc` and more. Application images
(nginx, distroless) have none of these, so you run netshoot next to the problem.

```
   broken app pod                       netshoot pod
   (no curl, no dig)                    (every tool)
   10.244.2.7 ◀───── you test from here ──── 10.244.1.20
```

## 2. Three ways to use it

```bash
# A. Throwaway pod: test the network from inside the cluster (most common)
kubectl run tmp --rm -it --image=nicolaka/netshoot --restart=Never -- bash
#    --rm deletes it when you exit. You get a shell with all the tools.

# B. Attach to a broken pod (ephemeral debug container)
kubectl debug -it <pod> --image=nicolaka/netshoot --target=<container-name>
#    Same network namespace as that pod, so you see exactly what the pod sees.
#    The container cannot be removed later; it goes away when the pod is deleted.

# C. Look at a NODE's network
kubectl debug node/worker1 -it --image=nicolaka/netshoot
#    Runs on that node with the host network. The node's own filesystem is under /host.
```

- For `tcpdump` or changing routes you may need extra permission. Check
  `kubectl debug --help` for `--profile=netadmin` (available in newer kubectl; not verified on
  your kubectl version).
- Put it in a namespace on purpose: `-n <ns>` so names like `web` resolve the way that app sees them.

## 3. Commands you will actually use (run inside netshoot)

| Question | Command |
|----------|---------|
| What DNS server do I use? | `cat /etc/resolv.conf` |
| Does the name resolve? | `dig +short web.default.svc.cluster.local` / `nslookup web` |
| Does the Service answer? | `curl -sv --max-time 3 http://web:80` |
| Does the pod IP answer (skip the Service)? | `curl -sv --max-time 3 http://10.244.2.7:80` |
| Is the port open? | `nc -zv web 80` |
| What am I listening on / connected to? | `ss -tulpn` / `ss -tn` |
| Where does the packet go? | `ip route` / `traceroute 10.244.2.7` |
| Watch the packets | `tcpdump -ni eth0 port 80` |
| Is the path MTU too small? | `ping -M do -s 1472 <ip>` (lower `-s` until it works) |
| Latency and loss along the path | `mtr -rw <ip>` |
| Reach the API server | `curl -k https://kubernetes.default.svc` |

## 4. The test ladder (works with netshoot or busybox)

Test from the outside in. The first step that fails tells you the layer:

```
 1. DNS        nslookup web                        fails → CoreDNS / resolv.conf
      ▼
 2. Service IP wget -qO- -T2 http://web            fails → endpoints empty, kube-proxy, targetPort
      ▼
 3. Pod IP     wget -qO- -T2 http://10.244.2.7     fails → app not listening, or a NetworkPolicy
      ▼
 4. Other node curl a pod IP on ANOTHER node       fails → CNI cross-node path (see the CNI note)
```

- Step 2 fails but step 3 works: the Service layer (`kubectl get endpoints web`).
- Step 3 works from one node's pods and not another's: the CNI path between those nodes.
- Works until a NetworkPolicy is applied: run the same ladder again after it.

## 5. Fallback when you cannot pull netshoot (exam-safe)

```bash
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh
#   nslookup web ; wget -qO- -T2 http://web ; wget -qO- -T2 http://<pod-ip>
```

busybox has `nslookup`, `wget`, `nc`, `ping`, `ip`, but no `dig`, `curl` or `tcpdump`. It is
enough for the first three rungs of the ladder.

## 6. Clean up

```bash
kubectl delete pod tmp                      # if you did not use --rm
# ephemeral containers (kubectl debug ...) are removed only by deleting the pod
```

DNS slow or failing? See [DNS in the real world](notes-dns-bottleneck-real-world.md) for the tests that tell
CoreDNS apart from kube-proxy and the upstream resolver.

Related: [CNI and pod networking](notes-cni-and-pod-networking.md) ·
[Service IPs and kube-proxy](notes-service-ip-kube-proxy-overlay.md) ·
[IP ranges](notes-ip-ranges-explained.md) · [INDEX](../../INDEX.md).
