# RKE (Rancher Kubernetes Engine)

## Overview

RKE (Rancher Kubernetes Engine) is a CNCF-certified Kubernetes distribution that runs entirely within Docker containers. It simplifies Kubernetes cluster installation and management by abstracting away the complexity of installing and configuring individual Kubernetes components.

## What is RKE?

RKE is a command-line tool that builds Kubernetes clusters by deploying Kubernetes components as Docker containers on target nodes. It was developed by Rancher Labs and is particularly well-suited for production deployments.

## Key Characteristics

### Advantages
- **Container-based**: All Kubernetes components run in Docker containers, making upgrades and rollbacks easier
- **Simple deployment**: Single binary (`rke`) handles all cluster operations
- **Production-ready**: Designed for enterprise use with HA support
- **Flexible**: Works on any Linux system with Docker installed
- **Rancher integration**: Seamlessly integrates with Rancher management platform
- **Cluster state management**: Uses `cluster.yml` for declarative configuration
- **Backup/Restore**: Built-in etcd snapshot and restore capabilities

### Disadvantages
- **Docker dependency**: Requires Docker (not containerd or other runtimes)
- **Less lightweight**: Heavier than k3s or kind
- **Learning curve**: Requires understanding of cluster.yml configuration
- **Limited local dev**: Better suited for multi-node clusters than single-machine development

## When to Use RKE

### Best For:
- Production Kubernetes clusters on bare metal or VMs
- Organizations using or planning to use Rancher
- Teams comfortable with Docker
- Multi-node clusters with HA requirements
- Environments requiring easy cluster lifecycle management

### Not Ideal For:
- Single-node local development (use kind or k3s instead)
- Resource-constrained environments (use k3s)
- Environments where Docker is not permitted

## Architecture

RKE deploys the following components as Docker containers:

### Control Plane Components
- **kube-apiserver**: REST API for cluster management
- **kube-controller-manager**: Runs controller processes
- **kube-scheduler**: Assigns pods to nodes
- **etcd**: Distributed key-value store for cluster state

### Node Components
- **kubelet**: Node agent (runs as Docker container, not native)
- **kube-proxy**: Network proxy on each node
- **nginx-proxy**: Load balancer for API server access from worker nodes

### Networking
- **CNI Plugin**: Default is Canal (Flannel + Calico), but supports others
- **CoreDNS**: Cluster DNS service

### Add-ons
- **metrics-server**: Resource metrics collection (optional)
- **Ingress Controller**: NGINX ingress (optional)

## Prerequisites

### Host System Requirements
- Ubuntu 20.04 LTS or 22.04 LTS
- Minimum 2 CPU cores (4+ recommended for production)
- Minimum 2GB RAM (4GB+ recommended for production)
- 20GB+ available disk space
- Internet connectivity for downloading images

### Software Requirements
- Docker CE 20.10+ or 23.0+
- SSH access to all cluster nodes
- User with sudo privileges or root access

## Component Relationships

Understanding how RKE components interact:

1. **RKE CLI** → Connects to nodes via SSH → Launches Docker containers
2. **etcd containers** ↔ Store cluster state
3. **kube-apiserver** ↔ Reads/writes to etcd
4. **kube-scheduler** → Watches apiserver → Assigns pods to nodes
5. **kube-controller-manager** → Watches apiserver → Maintains desired state
6. **kubelet** → Watches apiserver → Manages pods on node
7. **kube-proxy** → Manages network rules for service traffic
8. **CNI plugin** → Provides pod networking

## Files in This Directory

- [vagrant-dev.md](vagrant-dev.md) - RKE deployment using Vagrant for development/testing
- [vagrant-prod.md](vagrant-prod.md) - RKE deployment using Vagrant for production-like setup
- [multipass-dev.md](multipass-dev.md) - RKE deployment using Multipass for development/testing
- [multipass-prod.md](multipass-prod.md) - RKE deployment using Multipass for production-like setup
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) - RKE deployment on standard Ubuntu VMs (development)
- [ubuntu-vm-prod.md](ubuntu-vm-prod.md) - RKE deployment on standard Ubuntu VMs (production)
- [comparison.md](comparison.md) - Detailed comparison and optimization tips

## Quick Start Decision Tree

```
Are you testing locally?
├─ Yes → Use vagrant-dev.md or multipass-dev.md
└─ No
   └─ Do you have existing VMs?
      ├─ Yes → Use ubuntu-vm-dev.md or ubuntu-vm-prod.md
      └─ No → Use vagrant-prod.md or multipass-prod.md based on preference
```

## Version Information

This guide covers:
- RKE v1.4.x and v1.5.x
- Kubernetes 1.27, 1.28, 1.29
- Ubuntu 20.04 LTS and 22.04 LTS
- Docker CE 20.10+ and 23.0+

## Next Steps

1. Choose your environment (Vagrant, Multipass, or Ubuntu VMs)
2. Decide between development or production setup
3. Follow the corresponding guide
4. Review [comparison.md](comparison.md) for optimization tips

## Additional Resources

- Official RKE Documentation: https://rke.docs.rancher.com/
- RKE GitHub Repository: https://github.com/rancher/rke
- Rancher Documentation: https://rancher.com/docs/
