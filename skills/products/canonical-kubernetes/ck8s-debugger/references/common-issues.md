# Common Issues

Known failure patterns in Canonical Kubernetes clusters, how to identify them
from inspection reports, and how to fix them.

---

## 1. `/run/containerd` Path Conflict

**Symptoms in report:**
- Node is `is-not-bootstrapped-node`
- k8sd journal: `pre-init checks failed for node: The path '/run/containerd' required for the containerd socket already exists`

**Root cause:** Another container runtime (Docker, external containerd) is
running on the host, occupying the containerd socket path.

**Fix:**
1. Stop and disable the conflicting runtime:
   ```
   sudo systemctl stop docker containerd
   sudo systemctl disable docker containerd
   ```
2. Remove the stale socket: `sudo rm -rf /run/containerd`
3. Retry bootstrap: `sudo k8s bootstrap`

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/troubleshooting/

---

## 2. Cilium CNI CrashLoopBackOff

**Symptoms in report:**
- `cluster-info/kube-system/` shows cilium pods in CrashLoopBackOff
- kubelet journal: `plugin type="cilium-cni" failed (add)` or
  `unable to connect to Cilium daemon`
- Pods stuck in ContainerCreating

**Root cause:** Cilium agent cannot start due to kernel incompatibility
(common in LXD), resource constraints, or race condition during node join.

**Fix:**
1. Check if running in LXD (not fully supported — see issue 10).
2. Verify kernel version supports BPF (`uname.log` — needs 4.19+, ideally 5.4+).
3. Check cilium pod logs in `cluster-info/kube-system/` for specific errors.
4. If resource-constrained, increase node memory/CPU.
5. On fresh join, cilium may take 1-2 minutes — check if issue self-resolves.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/networking/default-cni/

---

## 3. Node Join Failures

**Symptoms in report:**
- Node is `is-not-bootstrapped-node`
- k8sd journal: `failed to join k8sd cluster`, TLS handshake timeout,
  `context deadline exceeded`, or token-related errors

**Root cause:** Network connectivity issues between nodes, expired/invalid
token, proxy misconfiguration, or firewall blocking required ports.

**Fix:**
1. Verify network connectivity: nodes must reach each other on ports 6400
   (k8sd), 6443 (API server), 2380 (etcd), 10250 (kubelet).
2. Check `proxy_in_etc_environment` — ensure node IPs are in NO_PROXY.
3. Generate a fresh token if the old one expired.
4. Check `ss-plnt.log` on the control-plane node — port 6400 must be listening.
5. If the node was previously part of a cluster, fully purge first (see issue 4).

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/reference/ports-and-services/
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/networking/proxy/

---

## 4. Stale State After Node Removal

**Symptoms in report:**
- k8sd journal: `Database is not ready yet`, `microcluster database is uninitialized`
- Node joined without error but does not appear in `kubectl get nodes`
- `k8sd-cluster.yaml` shows inconsistent membership

**Root cause:** Previous node state was not fully cleaned before re-joining.
The microcluster DB retains stale identity.

**Fix:**
1. On the control-plane, remove the node:
   ```
   sudo k8s remove-node <node-name>
   ```
2. On the affected node, fully purge:
   ```
   sudo snap remove k8s --purge
   sudo snap install k8s --channel=<channel>
   ```
3. Re-join with a fresh token.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/tutorial/add-remove-nodes/

---

## 5. Kubelet Failures

**Symptoms in report:**
- `nrestarts.log` shows k8s.kubelet with high restart count
- kubelet journal: OOM errors, `/dev/kmsg: no such file or directory` (LXD),
  or wrong `--cluster-dns`
- `sys/memory_usage` shows <500MB available

**Root cause:** Resource exhaustion (needs minimum 4GB RAM, 16GB disk),
running in unsupported LXD container, or DNS misconfiguration.

**Fix:**
1. Check `sys/memory_usage` and `sys/disk_usage` — ensure adequate resources.
2. If `/dev/kmsg` error: running in LXD is not fully supported.
3. If DNS issue: restart kubelet after CoreDNS is running:
   ```
   sudo systemctl restart snap.k8s.kubelet
   ```

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/troubleshooting/

---

## 6. k8sd / Microcluster Database Issues

**Symptoms in report:**
- k8sd journal: `Database is not ready yet: Database is not yet initialized`
- `k8sd-cluster.yaml` shows fewer members than expected
- Other nodes unable to reach port 6400

**Root cause:** Quorum loss (majority of control-plane nodes unreachable),
network partition, or timing issue during cluster formation.

**Fix:**
1. Verify all control-plane nodes can reach each other on port 6400.
2. Check `k8sd-cluster.yaml` across all nodes — membership must be consistent.
3. If quorum is lost (majority of CP nodes down), follow recovery procedure.
4. For single-node clusters, restart k8sd: `sudo systemctl restart snap.k8s.k8sd`

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/recover-quorum/
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/reference/dqlite-database/

---

## 7. DNS Resolution Failures

**Symptoms in report:**
- CoreDNS pods in Pending or CrashLoopBackOff (in `cluster-info/kube-system/`)
- kubelet args show wrong `--cluster-dns` value
- Pods failing with DNS resolution errors in their logs

**Root cause:** Ubuntu's systemd-resolved uses `127.0.0.53` in
`/etc/resolv.conf` which is not reachable from pods. CoreDNS not yet
running when kubelet started. Misconfigured cluster-dns argument.

**Fix:**
1. Verify CoreDNS pods are running: check `cluster-info/kube-system/`.
2. Check `args/kubelet` for `--cluster-dns` — should match `k8s-status.log`
   DNS IP (typically `10.152.183.x`).
3. Restart kubelet to pick up correct DNS:
   ```
   sudo systemctl restart snap.k8s.kubelet
   ```

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/networking/default-dns/

---

## 8. IP Address Changed After Reboot

**Symptoms in report:**
- k8sd journal: connection refused or timeout to old IP addresses
- `k8sd-cluster.yaml` shows an IP that doesn't match `ip-a.log`
- API server certificate SANs don't include current IP

**Root cause:** Node IP changed (DHCP lease renewal, cloud instance restart)
but cluster state still references the old IP.

**Fix:**
1. Use static IP addresses for cluster nodes.
2. For development environments, follow the dev-env guide which uses
   Multipass/LXD with stable IPs.
3. If already in this state, may need to refresh certificates and update
   cluster configuration.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/install/dev-env/
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/refresh-certs/

---

## 9. Resource Exhaustion

**Symptoms in report:**
- `sys/disk_usage` shows partitions >90% full
- `sys/memory_usage` shows <500MB available memory
- `sys/dmesg` contains OOM killer messages
- Services restarting frequently (`nrestarts.log`)
- kubelet journal: eviction threshold exceeded

**Root cause:** Insufficient resources. Canonical Kubernetes requires minimum
4GB RAM and 16GB disk per node. Production clusters need significantly more.

**Fix:**
1. Add disk space or memory to the node.
2. Clean up unused images: `sudo k8s kubectl get pods -A` to identify unused
   workloads.
3. Check for log files consuming disk (especially in `/var/snap/k8s/`).
4. Minimum recommended: 4GB RAM, 16GB disk, 2 CPU cores.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/tutorial/getting-started/

---

## 10. LXD Container Incompatibilities

**Symptoms in report:**
- kubelet journal: `/dev/kmsg: no such file or directory`
- Various kernel feature unavailability errors
- `sys/etc-os-release` confirms Ubuntu but `sys/dmesg` is empty or restricted

**Root cause:** Running k8s-snap inside an LXD container. LXD containers do
not expose all kernel interfaces required by Kubernetes components. This is
not a fully supported configuration.

**Fix:**
1. Use a virtual machine instead of a container (LXD VM or Multipass).
2. If LXD container is required for testing only, some workarounds exist but
   are not officially supported.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/install/lxd/

---

## 11. Certificate Expiry or SAN Mismatch

**Symptoms in report:**
- kube-apiserver journal: `tls: certificate has expired` or
  `x509: certificate is valid for X, not Y`
- k8sd journal: TLS handshake failures between nodes
- `k8sd-info.yaml` shows certificate details

**Root cause:** Certificates expired (auto-renewal may have failed) or
Subject Alternative Names don't include the current node IP/hostname.

**Fix:**
1. Refresh certificates:
   ```
   sudo k8s refresh-certs
   ```
2. If IP changed, may need to regenerate with correct SANs.
3. Check certificate expiry in kube-apiserver logs for exact dates.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/howto/refresh-certs/

---

## 12. Etcd Issues

**Symptoms in report:**
- k8s.etcd service not running or high restart count
- etcd journal: `raft: leader changed`, `database space exceeded`,
  `took too long` warnings
- kube-apiserver journal: etcd connection errors

**Root cause:** Etcd disk performance issues (needs fast storage), database
size exceeded quota, or leader election instability from network latency.

**Fix:**
1. Check disk latency — etcd needs <10ms write latency (SSD recommended).
2. If space exceeded: compact and defragment etcd.
3. If leader instability: check network latency between control-plane nodes.
4. Check `sys/disk_usage` for the partition hosting `/var/snap/k8s/`.

**Documentation:**
- https://documentation.ubuntu.com/canonical-kubernetes/latest/snap/reference/etcd-database/
