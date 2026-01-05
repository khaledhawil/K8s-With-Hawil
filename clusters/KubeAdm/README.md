# kubeadm - Official Kubernetes Cluster Creation Tool

## Overview

kubeadm is the official tool from the Kubernetes project for bootstrapping production-ready Kubernetes clusters. It performs the actions necessary to get a minimum viable cluster up and running, following best practices and providing a standardized way to create clusters.

## What is kubeadm?

kubeadm is the canonical cluster lifecycle management tool that:
- Bootstraps Kubernetes clusters following best practices
- Provides the building blocks for creating production clusters
- Implements the official Kubernetes cluster API
- Supports customization and extensibility
- Focuses on cluster bootstrapping, not provisioning infrastructure
- Used as the foundation for many Kubernetes installers

**"The official way"** - kubeadm is the standard recommended by the Kubernetes project for creating clusters.

## Key Characteristics

### Advantages
- **Official tool**: Maintained by Kubernetes project
- **Best practices**: Implements Kubernetes best practices by default
- **Maximum flexibility**: Highly customizable
- **Production-ready**: Designed for production use
- **Well-documented**: Extensive official documentation
- **Cloud-agnostic**: Works on any infrastructure
- **Community standard**: Wide adoption and support
- **Upgradeable**: Built-in upgrade mechanism
- **Extensible**: Plugin architecture for customization

### Disadvantages
- **Manual infrastructure**: Requires pre-provisioned machines
- **More complex**: More steps than automated tools
- **No built-in HA**: Requires manual HA setup
- **No built-in CNI**: Must choose and install CNI plugin
- **Learning curve**: Requires understanding of Kubernetes components
- **More maintenance**: More operational overhead

## When to Use kubeadm

### Best For:
- Learning Kubernetes internals
- Understanding cluster components
- Maximum control and customization
- Building custom distributions
- On-premises production clusters
- Bare-metal deployments
- Custom security requirements
- Research and development
- Kubernetes certification preparation (CKA, CKAD, CKS)

### Not Ideal For:
- Quick prototyping (use k3s or kind)
- Managed clusters (use cloud providers)
- Minimal operational overhead (use RKE2 or k3s)
- Development laptops (use kind or k3s)
- Edge/IoT devices (use k3s)

## Architecture

kubeadm creates standard Kubernetes clusters:

```
┌──────────────────────────────────────────┐
│         Control Plane Node               │
│  ┌───────────────────────────────────┐  │
│  │  Static Pods (kubelet managed):   │  │
│  │  - kube-apiserver                 │  │
│  │  - kube-controller-manager        │  │
│  │  - kube-scheduler                 │  │
│  │  - etcd                           │  │
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  System Components:               │  │
│  │  - kubelet (systemd service)      │  │
│  │  - container runtime              │  │
│  │  - kube-proxy (DaemonSet)         │  │
│  └───────────────────────────────────┘  │
└──────────────────────────────────────────┘
              │
              │ kubeadm join
              │
┌─────────────▼────────────────┐
│      Worker Nodes            │
│  ┌───────────────────────┐  │
│  │  - kubelet (service)  │  │
│  │  - container runtime  │  │
│  │  - kube-proxy         │  │
│  └───────────────────────┘  │
└──────────────────────────────┘

Additional Components (user-installed):
- CNI plugin (Calico, Flannel, Weave, etc.)
- DNS (CoreDNS - installed by kubeadm)
- Ingress controller (optional)
- Storage provisioner (optional)
```

### Key Components

1. **Control Plane Components** (Static Pods)
   - **kube-apiserver**: REST API for cluster management
   - **kube-controller-manager**: Runs controller processes
   - **kube-scheduler**: Assigns pods to nodes
   - **etcd**: Distributed key-value store

2. **Node Components**
   - **kubelet**: Node agent (systemd service)
   - **kube-proxy**: Network proxy (DaemonSet)
   - **Container runtime**: containerd, CRI-O, Docker (via cri-dockerd)

3. **Add-ons** (Optional/User-installed)
   - **CNI plugin**: Pod networking (must install)
   - **CoreDNS**: Cluster DNS (kubeadm installs)
   - **kube-proxy**: Service networking (kubeadm installs)
   - **Ingress**: HTTP(S) routing (user installs)
   - **Storage**: Persistent volumes (user installs)

## kubeadm vs Other Distributions

| Feature | kubeadm | k3s | RKE | RKE2 | kind |
|---------|---------|-----|-----|------|------|
| **Official Tool** | Yes | No | No | No | Yes (dev) |
| **Complexity** | High | Low | Medium | Medium | Low |
| **Customization** | Maximum | Limited | Medium | Medium | Limited |
| **Installation** | Manual steps | One command | CLI tool | Simple | One command |
| **HA Setup** | Manual | Automatic | Automatic | Automatic | No |
| **CNI Choice** | Any | Flannel | Canal | Canal/Calico/Cilium | kindnet |
| **Container Runtime** | Any CRI | containerd | Docker | containerd | containerd |
| **Production Use** | Yes | Yes | Yes | Yes | No (dev only) |
| **Best For** | Customization | Edge/Simple | Rancher users | Security | Local dev |
| **Learning Value** | Highest | Medium | Low | Medium | Medium |

## Installation Process

### Prerequisites

Every node needs:
```bash
# Container runtime (containerd)
# kubelet
# kubeadm
# kubectl
```

### Basic Cluster Creation

```bash
# On control plane node
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

# Set up kubectl
mkdir -p $HOME/.kube
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config

# Install CNI (e.g., Calico)
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# On worker nodes
sudo kubeadm join <control-plane-ip>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

## Configuration Options

### Init Configuration File

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
bootstrapTokens:
- groups:
  - system:bootstrappers:kubeadm:default-node-token
  token: abcdef.0123456789abcdef
  ttl: 24h0m0s
  usages:
  - signing
  - authentication
localAPIEndpoint:
  advertiseAddress: 192.168.1.10
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
  imagePullPolicy: IfNotPresent
  name: control-plane-1
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.28.0
controlPlaneEndpoint: "192.168.1.100:6443"
networking:
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
apiServer:
  extraArgs:
    authorization-mode: "Node,RBAC"
  certSANs:
  - "kubernetes.example.com"
  - "192.168.1.100"
etcd:
  local:
    dataDir: /var/lib/etcd
```

### Join Configuration

```yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: JoinConfiguration
discovery:
  bootstrapToken:
    apiServerEndpoint: 192.168.1.100:6443
    token: abcdef.0123456789abcdef
    caCertHashes:
    - sha256:1234567890abcdef...
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
  name: worker-1
```

## High Availability

### Stacked etcd HA

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Control Plane  │  │  Control Plane  │  │  Control Plane  │
│      + etcd     │  │      + etcd     │  │      + etcd     │
│      Node 1     │  │      Node 2     │  │      Node 3     │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                    ┌─────────▼────────┐
                    │   Load Balancer  │
                    │   (HAProxy/etc)  │
                    └──────────────────┘
```

### External etcd HA

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  Control Plane  │  │  Control Plane  │  │  Control Plane  │
│      Node 1     │  │      Node 2     │  │      Node 3     │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                    ┌─────────▼────────┐
                    │   Load Balancer  │
                    └──────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
┌────────▼────────┐  ┌────────▼────────┐  ┌────────▼────────┐
│   etcd Node 1   │  │   etcd Node 2   │  │   etcd Node 3   │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

## CNI Plugin Options

kubeadm doesn't install CNI - you must choose:

### Calico (Most Popular)
```bash
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml
```
- Network policies
- BGP routing
- VXLAN mode
- Most features

### Flannel (Simple)
```bash
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
```
- Simple overlay network
- VXLAN backend
- Easy to use
- No network policies

### Cilium (Advanced)
```bash
helm install cilium cilium/cilium --namespace kube-system
```
- eBPF-based
- Network policies
- Load balancing
- Service mesh features

### Weave Net
```bash
kubectl apply -f https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')
```
- Easy setup
- Network policies
- Encrypted networking

## Container Runtime Options

### containerd (Recommended)
```bash
sudo apt install containerd
sudo systemctl enable --now containerd
```
- Native Kubernetes support
- Lightweight
- No Docker overhead

### CRI-O
```bash
sudo apt install cri-o cri-o-runc
sudo systemctl enable --now crio
```
- Kubernetes-native
- OCI compliant
- Lightweight

### Docker (via cri-dockerd)
```bash
# Install Docker
sudo apt install docker.io
# Install cri-dockerd adapter
```
- Legacy compatibility
- More overhead
- Being phased out

## Upgrade Process

### Control Plane Upgrade
```bash
# Upgrade kubeadm
sudo apt-mark unhold kubeadm
sudo apt update && sudo apt install -y kubeadm=1.29.0-00
sudo apt-mark hold kubeadm

# Plan upgrade
sudo kubeadm upgrade plan

# Apply upgrade
sudo kubeadm upgrade apply v1.29.0

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt update && sudo apt install -y kubelet=1.29.0-00 kubectl=1.29.0-00
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

### Worker Node Upgrade
```bash
# Drain node
kubectl drain worker-1 --ignore-daemonsets

# On worker node
sudo apt-mark unhold kubeadm kubelet kubectl
sudo apt update && sudo apt install -y kubeadm=1.29.0-00 kubelet=1.29.0-00 kubectl=1.29.0-00
sudo apt-mark hold kubeadm kubelet kubectl
sudo kubeadm upgrade node
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# Uncordon node
kubectl uncordon worker-1
```

## Default Ports

| Port | Protocol | Purpose | Component |
|------|----------|---------|-----------|
| 6443 | TCP | Kubernetes API server | Control plane |
| 2379-2380 | TCP | etcd client/peer | Control plane |
| 10250 | TCP | Kubelet API | All nodes |
| 10259 | TCP | kube-scheduler | Control plane |
| 10257 | TCP | kube-controller-manager | Control plane |
| 30000-32767 | TCP | NodePort Services | All nodes |

## Resource Requirements

### Minimum (Development)
- **Control plane**: 2 CPUs, 2GB RAM
- **Worker**: 1 CPU, 2GB RAM

### Recommended (Production)
- **Control plane**: 4 CPUs, 8GB RAM, 50GB disk
- **Worker**: 2+ CPUs, 4+GB RAM, 30+GB disk

### HA Production
- **3 control planes**: 4 CPUs, 8GB RAM each
- **3+ workers**: Based on workload
- **Load balancer**: 1 CPU, 1GB RAM

## Backup and Restore

### Backup etcd
```bash
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
```

### Restore etcd
```bash
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-restore
```

## Certification Preparation

kubeadm is heavily featured in Kubernetes certifications:

### CKA (Certified Kubernetes Administrator)
- Cluster installation using kubeadm
- Cluster upgrades
- etcd backup and restore
- Troubleshooting clusters

### CKAD (Certified Kubernetes Application Developer)
- Basic cluster understanding
- kubectl usage
- Application deployment

### CKS (Certified Kubernetes Security Specialist)
- Cluster hardening
- Security configuration
- TLS certificates
- Network policies

## Files in This Directory

- [vagrant-dev.md](vagrant-dev.md) - kubeadm cluster using Vagrant (development)
- [vagrant-prod.md](vagrant-prod.md) - kubeadm HA cluster using Vagrant
- [multipass-dev.md](multipass-dev.md) - kubeadm cluster using Multipass (development)
- [multipass-prod.md](multipass-prod.md) - kubeadm HA cluster using Multipass
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) - kubeadm on Ubuntu VMs (development)
- [ubuntu-vm-prod.md](ubuntu-vm-prod.md) - kubeadm HA on Ubuntu VMs (production)
- [comparison.md](comparison.md) - Detailed comparison and best practices

## Quick Start Decision Tree

```
Why use kubeadm?
│
├─ Learning Kubernetes deeply?
│  └─ Use: kubeadm (best learning tool)
│
├─ Preparing for CKA/CKS certification?
│  └─ Use: kubeadm (exam requirement)
│
├─ Need maximum customization?
│  └─ Use: kubeadm (most flexible)
│
├─ Building custom distribution?
│  └─ Use: kubeadm (foundation for many tools)
│
├─ On-premises production?
│  ├─ Security priority → Consider RKE2
│  ├─ Simplicity priority → Consider k3s
│  └─ Customization priority → Use kubeadm
│
└─ Just want Kubernetes quickly?
   └─ Use: k3s or managed Kubernetes
```

## Common Use Cases

### 1. Learning and Education
- Understanding Kubernetes components
- Certification preparation
- Teaching and training
- Research and development

### 2. On-Premises Production
- Bare-metal clusters
- Data center deployments
- Private cloud infrastructure
- Custom security requirements

### 3. Custom Distributions
- Building Kubernetes distributions
- Specialized configurations
- Vertical integrations
- Platform engineering

### 4. Compliance and Security
- Custom security policies
- Specific compliance requirements
- Airgapped environments
- Government/defense (with hardening)

## Best Practices

### Security
- Enable RBAC (default)
- Use Pod Security Standards
- Regular security updates
- Certificate rotation
- Network policies
- Audit logging

### Operations
- Automate infrastructure provisioning
- Use configuration management (Ansible, etc.)
- Regular backups
- Monitoring and alerting
- Documentation
- Runbooks for common tasks

### Production
- HA control plane (3+ nodes)
- External etcd (optional)
- Load balancer for API server
- Regular upgrades
- Disaster recovery plan
- Capacity planning

## Troubleshooting

### Check Component Status
```bash
# kubelet status
sudo systemctl status kubelet

# kubelet logs
sudo journalctl -u kubelet -f

# Component logs
kubectl logs -n kube-system <pod-name>

# Component health
kubectl get componentstatuses
```

### Common Issues

**Issue: kubelet won't start**
```bash
# Check logs
sudo journalctl -u kubelet -n 100

# Common causes:
# - Swap enabled (disable with: swapoff -a)
# - Container runtime not running
# - Port conflicts
```

**Issue: Nodes in NotReady state**
```bash
# Check CNI
kubectl get pods -n kube-system | grep cni

# Check kubelet
kubectl describe node <node-name>

# Common causes:
# - CNI not installed
# - Network plugin issues
# - Resource constraints
```

## Advanced Topics

### Custom Certificates
```bash
kubeadm init --config=config.yaml \
  --certificate-key=<custom-key>
```

### External etcd
```yaml
etcd:
  external:
    endpoints:
    - https://etcd1:2379
    - https://etcd2:2379
    - https://etcd3:2379
    caFile: /etc/kubernetes/pki/etcd/ca.crt
    certFile: /etc/kubernetes/pki/apiserver-etcd-client.crt
    keyFile: /etc/kubernetes/pki/apiserver-etcd-client.key
```

### Feature Gates
```yaml
apiServer:
  extraArgs:
    feature-gates: "EphemeralContainers=true,GracefulNodeShutdown=true"
```

## Additional Resources

- Official Documentation: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/
- GitHub Repository: https://github.com/kubernetes/kubeadm
- Kubernetes The Hard Way: https://github.com/kelseyhightower/kubernetes-the-hard-way
- CKA Certification: https://www.cncf.io/certification/cka/
- Best Practices: https://kubernetes.io/docs/setup/best-practices/

## Why Choose kubeadm?

Choose kubeadm if you need:
- **Maximum control**: Full customization of every component
- **Deep learning**: Understanding Kubernetes internals
- **Certification**: CKA/CKS exam preparation
- **Custom requirements**: Specific configurations not available in other tools
- **Official tool**: Using the Kubernetes project's standard
- **Foundation**: Building your own distribution or platform
- **Flexibility**: Ability to change any aspect of the cluster

kubeadm provides the canonical way to build Kubernetes clusters with complete understanding and control!
