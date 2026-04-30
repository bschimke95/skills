# Canonical Kubernetes Architecture Reference

This document provides the architectural context needed to interpret inspection
reports from Canonical Kubernetes (k8s-snap) clusters.

---

## Overview

Canonical Kubernetes is distributed as a snap package (`k8s`) that bundles all
Kubernetes components plus a management daemon (k8sd) that handles cluster
lifecycle operations. It supports two deployment models:

- **Snap-based** — direct installation via `snap install k8s`
- **Charm-based** — deployed via Juju using the k8s-operator charm

Both use the same underlying snap; the charm wraps it with Juju lifecycle
management.

---

## Node Roles

### Control-Plane Node

Runs the full Kubernetes control plane plus workloads (unless tainted):

| Service | Purpose |
|---------|---------|
| `k8s.kube-apiserver` | Kubernetes API server |
| `k8s.kube-controller-manager` | Controllers (replication, endpoints, etc.) |
| `k8s.kube-scheduler` | Pod scheduling |
| `k8s.etcd` | Distributed key-value store for cluster state |
| `k8s.kubelet` | Node agent, manages pods |
| `k8s.kube-proxy` | Network proxy / service routing |
| `k8s.containerd` | Container runtime |
| `k8s.k8sd` | Cluster management daemon (microcluster) |

### Worker Node

Runs workloads only, proxies API requests to control-plane:

| Service | Purpose |
|---------|---------|
| `k8s.kubelet` | Node agent, manages pods |
| `k8s.kube-proxy` | Network proxy / service routing |
| `k8s.containerd` | Container runtime |
| `k8s.k8sd` | Cluster management daemon |
| `k8s.k8s-apiserver-proxy` | Local proxy to remote API server |

---

## k8sd and Microcluster

k8sd is the management daemon that handles:
- Cluster bootstrap and node join/remove
- Feature management (DNS, ingress, load-balancer, storage, gateway)
- Certificate management
- Upgrade orchestration

It uses **microcluster** (built on dqlite) for distributed consensus among
control-plane nodes. Key details:

- **Port 6400** — microcluster communication between nodes
- **Database:** dqlite (distributed SQLite with Raft consensus)
- **Quorum:** majority of control-plane nodes must be reachable
- **State directory:** `/var/snap/k8s/common/var/lib/k8sd/state/`

---

## Network Ports

| Port | Protocol | Component | Purpose |
|------|----------|-----------|---------|
| 6443 | TCP | kube-apiserver | Kubernetes API |
| 6400 | TCP | k8sd (microcluster) | Cluster management consensus |
| 2380 | TCP | etcd | Peer communication |
| 10250 | TCP | kubelet | kubelet API |
| 10256 | TCP | kube-proxy | Health check |
| 10257 | TCP | kube-controller-manager | Health/metrics |
| 10259 | TCP | kube-scheduler | Health/metrics |
| 19001 | TCP | k8s-dqlite | Dqlite (if used instead of etcd) |

All nodes in the cluster must be able to reach each other on these ports.

---

## File System Layout

All state lives under the snap's common directory:

```
/var/snap/k8s/common/
├── args/                          # Service argument files
│   ├── containerd
│   ├── etcd
│   ├── kube-apiserver
│   ├── kube-controller-manager
│   ├── kube-proxy
│   ├── kube-scheduler
│   └── kubelet
├── var/
│   └── lib/
│       ├── k8sd/state/           # k8sd/microcluster state
│       │   └── database/
│       │       ├── cluster.yaml  # Cluster membership
│       │       └── info.yaml     # Local node info
│       ├── kubelet/              # Kubelet state (pods, plugins)
│       └── etcd/                 # Etcd data directory
└── rawfile-storage/              # Default local-storage path
```

The snap itself is at `/snap/k8s/current/` and contains binaries and the SBOM.

---

## Bootstrap and Join Flow

### Bootstrap (first control-plane node)

1. User runs `sudo k8s bootstrap [--file config.yaml]`
2. k8sd initializes microcluster database (single-node)
3. Generates cluster CA and certificates
4. Starts etcd (single-node)
5. Starts kube-apiserver, controller-manager, scheduler
6. Starts kubelet and kube-proxy
7. Deploys default features (CNI, DNS, etc.)

### Join (additional nodes)

1. On existing CP: `sudo k8s get-join-token --worker` (or without --worker for CP)
2. On new node: `sudo k8s join-cluster <token>`
3. k8sd contacts the existing cluster on port 6400
4. Token is validated, node identity is established
5. For CP: joins microcluster + etcd, starts all CP services
6. For worker: joins microcluster, starts kubelet + kube-proxy + apiserver-proxy

---

## Default Features

Canonical Kubernetes deploys these by default (configurable):

| Feature | Component | Default state |
|---------|-----------|---------------|
| CNI | Cilium | Enabled |
| DNS | CoreDNS | Enabled |
| Local storage | rawfile-localpv | Enabled |
| Ingress | — | Disabled |
| Load balancer | — | Disabled |
| Gateway API | — | Disabled |

Feature state is visible in `k8s-status.log` from the inspection report.

---

## Common Diagnostic Commands

These commands produce the data found in inspection reports:

| Report file | Source command |
|-------------|---------------|
| `k8s-status.log` | `k8s status` |
| `k8s-get.log` | `k8s get` |
| `k8s-version.log` | `k8s kubectl version` |
| `cluster-info/` | `k8s kubectl cluster-info dump` |
| `<service>/journal.log` | `journalctl -u snap.<service>` |
| `args/` | Files from `/var/snap/k8s/common/args/` |
