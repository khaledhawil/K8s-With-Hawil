# k3s - Lightweight Kubernetes

## Overview

k3s is a highly available, certified Kubernetes distribution designed for production workloads in resource-constrained environments. Created by Rancher Labs (now SUSE), k3s is packaged as a single binary of less than 100MB and is perfect for edge computing, IoT, CI/CD, development, and ARM deployments.

## What is k3s?

k3s (pronounced "K3S" or "kay-three-ess") is a lightweight Kubernetes distribution that:
- Packages Kubernetes into a single <100MB binary
- Includes everything needed to run Kubernetes
- Uses containerd as the default container runtime
- Removes unnecessary features and optional components
- Optimizes for ARM architectures
- Provides the same Kubernetes API as full K8s

**"Five less than K8s"** - The name k3s implies that it's lighter than Kubernetes (K8s), with k3s being conceptually "five less" in terms of memory footprint and complexity.

## Key Characteristics

### Advantages
- **Lightweight**: Single 100MB binary with minimal dependencies
- **Fast deployment**: Cluster up in seconds instead of minutes
- **Low resource usage**: Runs on 512MB RAM (1GB recommended)
- **Simple installation**: One command to install
- **ARM support**: First-class support for ARM64 and ARMv7
- **Production-ready**: CNCF certified, used in production worldwide
- **Batteries included**: Includes Traefik ingress, ServiceLB, local storage
- **Edge-optimized**: Perfect for edge computing and IoT
- **Auto-upgrading**: Built-in upgrade mechanism
- **SQLite default**: Uses SQLite for small clusters (etcd optional)

### Disadvantages
- **Less customizable**: Fewer configuration options than kubeadm/RKE
- **Different defaults**: Uses different components (containerd vs Docker, SQLite vs etcd)
- **Alpha/Beta features**: Some removed to reduce size
- **Learning curve**: Slightly different from standard Kubernetes
- **Limited legacy support**: Doesn't support all legacy Kubernetes features

## When to Use k3s

### Best For:
- Edge computing and IoT devices
- Development environments on laptops
- CI/CD pipelines
- ARM-based systems (Raspberry Pi, etc.)
- Resource-constrained environments
- Quick Kubernetes learning
- Single-node clusters
- Embedded Kubernetes
- GitOps with Fleet

### Not Ideal For:
- Large-scale enterprise clusters (>100 nodes)
- Environments requiring specific Kubernetes configurations
- Teams needing Docker container runtime specifically
- Workloads requiring alpha/beta Kubernetes features
- Situations requiring maximum customization

## Architecture

k3s simplifies the standard Kubernetes architecture:

### Standard k3s Deployment

```
┌─────────────────────────────────────────┐
│           k3s Server Node               │
│  ┌──────────────────────────────────┐  │
│  │  k3s (single process includes):  │  │
│  │  - API Server                    │  │
│  │  - Scheduler                     │  │
│  │  - Controller Manager            │  │
│  │  - Cloud Controller Manager      │  │
│  │  - Tunnel Proxy                  │  │
│  │  - containerd (CRI)              │  │
│  │  - Flannel (CNI)                 │  │
│  │  - CoreDNS                       │  │
│  │  - Traefik (Ingress)             │  │
│  │  - ServiceLB                     │  │
│  │  - SQLite or etcd                │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
              │
              │ k3s agent connection
              │
┌─────────────▼───────────────┐
│    k3s Agent Nodes          │
│  ┌──────────────────────┐  │
│  │  k3s-agent includes: │  │
│  │  - kubelet           │  │
│  │  - kube-proxy        │  │
│  │  - containerd        │  │
│  │  - Flannel           │  │
│  └──────────────────────┘  │
└─────────────────────────────┘
```

### Key Components

1. **k3s Server (Control Plane)**
   - Runs all control plane components in a single process
   - Can also run workloads (combined server+agent)
   - Manages cluster state in SQLite (default) or etcd

2. **k3s Agent (Worker)**
   - Lightweight worker node process
   - Runs kubelet, kube-proxy, and container runtime
   - Connects to server via websocket tunnel

3. **Embedded Components:**
   - **containerd**: Default container runtime (not Docker)
   - **Flannel**: Default CNI for pod networking (VXLAN backend)
   - **CoreDNS**: Cluster DNS service
   - **Traefik**: Ingress controller (v2+)
   - **ServiceLB**: Basic load balancer for services
   - **Local Path Provisioner**: Default storage class
   - **Metrics Server**: Resource metrics (optional)

4. **Klipper**: k3s helper components
   - **klipper-lb**: ServiceLB implementation
   - **klipper-helm**: Helm controller for manifest deployments

## What's Different from Standard Kubernetes

### Removed Components
- Legacy, alpha, and non-default features
- Cloud provider interfaces (replaced with simplified version)
- Storage plugins (uses CSI drivers only)
- Default Docker support (uses containerd)

### Replaced Components
- **etcd** → SQLite (for single server), etcd (for HA)
- **Docker** → containerd
- No ingress by default → Traefik ingress
- No LB support → ServiceLB (basic)

### Added Components
- Embedded load balancer (ServiceLB)
- Embedded storage provisioner (local-path)
- Auto-deploying manifests support
- Helm chart controller

## k3s vs Other Distributions

| Feature | k3s | K8s (kubeadm) | RKE | kind | microk8s |
|---------|-----|---------------|-----|------|----------|
| **Binary Size** | <100MB | ~2GB | ~1GB | ~500MB | ~200MB |
| **Memory (min)** | 512MB | 2GB | 2GB | 2GB | 540MB |
| **Install Time** | <30s | 10-15min | 5-10min | 1-2min | 1-2min |
| **Container Runtime** | containerd | Any | Docker | containerd | containerd |
| **Default Ingress** | Traefik | None | Optional | None | None |
| **Default Storage** | local-path | None | None | None | hostpath |
| **HA Support** | Yes (etcd) | Yes | Yes | No | Yes |
| **ARM Support** | Excellent | Good | Limited | Limited | Good |
| **Production Use** | Yes | Yes | Yes | No | Yes |
| **Best For** | Edge, IoT, Dev | Production | Rancher users | Local dev | Ubuntu/Snap users |

## Installation Methods

k3s supports multiple installation approaches:

### Quick Install (Production Single-Node)
```bash
curl -sfL https://get.k3s.io | sh -
```

### Custom Install
```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.28.7+k3s1 sh -s - server --disable traefik
```

### Manual Binary
```bash
# Download and install manually
wget https://github.com/k3s-io/k3s/releases/download/v1.28.7+k3s1/k3s
chmod +x k3s
sudo mv k3s /usr/local/bin/
```

### Air-Gapped Install
```bash
# For environments without internet access
# Download images and binary, then install
```

## Deployment Scenarios

### 1. Single-Node (All-in-One)
- Server runs control plane + workloads
- Perfect for development and edge
- Uses SQLite for datastore
- Simplest configuration

### 2. Multi-Node (Server + Agents)
- 1 server node + N agent nodes
- Server handles control plane
- Agents run workloads
- Still uses SQLite

### 3. High Availability (Multiple Servers)
- 3+ server nodes with embedded etcd
- Agents connect to any server
- Production-ready
- Automatic leader election

### 4. High Availability with External Database
- 2+ servers with external MySQL/PostgreSQL
- Alternative to embedded etcd
- Useful for specific compliance requirements

## Default Port Usage

| Port | Protocol | Purpose | Required For |
|------|----------|---------|--------------|
| 6443 | TCP | Kubernetes API Server | All nodes |
| 10250 | TCP | Kubelet metrics | Server nodes |
| 2379-2380 | TCP | etcd (HA only) | Server nodes |
| 8472 | UDP | Flannel VXLAN | All nodes |
| 51820 | UDP | Flannel WireGuard (if enabled) | All nodes |

## Configuration Options

k3s uses configuration files and environment variables:

### Configuration File Locations
- Server config: `/etc/rancher/k3s/config.yaml`
- Agent config: `/etc/rancher/k3s/config.yaml`
- Environment: `/etc/systemd/system/k3s.service.env`

### Common Configuration Options

```yaml
# Server configuration
write-kubeconfig-mode: "0644"
tls-san:
  - "my-k3s.example.com"
  - "192.168.1.100"
disable:
  - traefik
  - servicelb
cluster-init: true  # Enable HA with embedded etcd
```

## Files in This Directory

- [vagrant-dev.md](vagrant-dev.md) - k3s deployment using Vagrant for development
- [vagrant-prod.md](vagrant-prod.md) - k3s HA deployment using Vagrant
- [multipass-dev.md](multipass-dev.md) - k3s deployment using Multipass for development
- [multipass-prod.md](multipass-prod.md) - k3s HA deployment using Multipass
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) - k3s deployment on Ubuntu VMs (development)
- [ubuntu-vm-prod.md](ubuntu-vm-prod.md) - k3s HA deployment on Ubuntu VMs (production)
- [comparison.md](comparison.md) - Detailed comparison, optimization, and best practices

## Quick Start Decision Tree

```
What's your use case?
│
├─ Learning Kubernetes?
│  └─ Use: Multipass dev (fastest)
│
├─ Edge/IoT deployment?
│  ├─ Single device? → Single-node install
│  └─ Multiple devices? → HA with k3s + Fleet
│
├─ Development environment?
│  ├─ Linux laptop? → Direct install or Multipass
│  ├─ Mac/Windows? → Multipass dev
│  └─ Team environment? → Vagrant dev
│
├─ Production deployment?
│  ├─ Small scale (<10 nodes)? → HA with embedded etcd
│  ├─ Medium scale (10-50 nodes)? → HA with embedded etcd
│  └─ Large scale (>50 nodes)? → Consider full K8s
│
└─ CI/CD?
   └─ Use: Single-node or Multipass
```

## Version Compatibility

k3s versions correspond to Kubernetes versions:

| k3s Version | Kubernetes Version | Release Date | Support Status |
|-------------|-------------------|--------------|----------------|
| v1.29.x+k3s1 | 1.29.x | Jan 2024 | Current |
| v1.28.x+k3s1 | 1.28.x | Aug 2023 | Supported |
| v1.27.x+k3s1 | 1.27.x | Apr 2023 | Supported |
| v1.26.x+k3s1 | 1.26.x | Dec 2022 | Maintenance |

k3s is typically released within days of upstream Kubernetes releases.

## Resource Requirements

### Minimum Requirements
- **CPU**: 1 core
- **RAM**: 512MB (1GB recommended)
- **Disk**: 2GB

### Recommended for Production
- **Server nodes**: 2 CPUs, 4GB RAM, 20GB disk
- **Agent nodes**: 2 CPUs, 2GB RAM, 10GB disk

### Large Deployments
- **Server nodes**: 4+ CPUs, 8GB+ RAM, 50GB+ disk
- **Agent nodes**: Based on workload requirements

## Upgrade Path

k3s supports automated and manual upgrades:

### Automated Upgrade (Recommended)
```bash
# Using system-upgrade-controller
kubectl apply -f https://github.com/rancher/system-upgrade-controller/releases/latest/download/system-upgrade-controller.yaml
```

### Manual Upgrade
```bash
# Server node
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.29.0+k3s1 sh -

# Agent nodes
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.29.0+k3s1 K3S_URL=https://server:6443 K3S_TOKEN=<token> sh -
```

## Common Use Cases

### 1. Edge Computing
- Retail stores running POS systems
- Manufacturing plants with IoT sensors
- Remote offices with local services
- Telco edge deployments

### 2. Development Environments
- Local Kubernetes cluster on laptop
- CI/CD testing environment
- Application development and testing
- Learning Kubernetes

### 3. IoT and ARM Devices
- Raspberry Pi clusters
- NVIDIA Jetson devices
- ARM-based servers
- Home lab projects

### 4. Embedded Systems
- Appliances running Kubernetes
- Network equipment with orchestration
- Automotive in-vehicle computing

## Security Considerations

k3s includes several security features:

- **Default secure defaults**: Least privilege by default
- **Automatic certificate rotation**: No manual certificate management
- **Network policies**: Support for Calico/Cilium
- **Pod security**: PSS/PSA support
- **Secrets encryption**: Optional encryption at rest
- **RBAC**: Enabled by default

## Monitoring and Logging

Built-in options:

### Metrics
```bash
# Enable metrics-server (installed by default in newer versions)
kubectl top nodes
kubectl top pods -A
```

### Logs
```bash
# k3s logs
sudo journalctl -u k3s -f

# Pod logs
kubectl logs <pod-name>
```

### External Monitoring
- Prometheus + Grafana (via Helm)
- Elastic Stack (ELK)
- Datadog, New Relic (agents)

## Backup and Recovery

### Backup etcd (HA clusters)
```bash
# Automatic snapshots enabled by default
# Stored in /var/lib/rancher/k3s/server/db/snapshots/

# Manual snapshot
k3s etcd-snapshot save --name manual-backup
```

### Restore from Snapshot
```bash
# Stop k3s
systemctl stop k3s

# Restore snapshot
k3s server --cluster-reset --cluster-reset-restore-path=/path/to/snapshot

# Start k3s
systemctl start k3s
```

## Next Steps

1. Choose your deployment environment (Vagrant, Multipass, or Ubuntu VMs)
2. Decide between development or production setup
3. Follow the corresponding guide
4. Review [comparison.md](comparison.md) for optimization tips

## Additional Resources

- Official Documentation: https://docs.k3s.io/
- GitHub Repository: https://github.com/k3s-io/k3s
- Community: https://slack.rancher.io/ (#k3s channel)
- Rancher Fleet (GitOps): https://fleet.rancher.io/
- k3sup (Installation Tool): https://github.com/alexellis/k3sup

## Why Choose k3s?

Choose k3s if you need:
- **Simplicity**: One command to install, minimal configuration
- **Speed**: Fastest Kubernetes deployment available
- **Resource efficiency**: Run on minimal hardware
- **Edge readiness**: Perfect for distributed deployments
- **ARM support**: First-class support for ARM devices
- **Production-ready**: Despite being lightweight, it's production-grade
- **Maintenance**: Automatic upgrades, minimal operational overhead

k3s proves that Kubernetes doesn't have to be complex or resource-hungry to be powerful and production-ready!
