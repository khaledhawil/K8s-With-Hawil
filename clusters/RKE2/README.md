# RKE2 - Next Generation Rancher Kubernetes Engine

## Overview

RKE2 (also known as RKE Government) is Rancher's next-generation Kubernetes distribution that combines the best of RKE1 with security-focused design and compliance-first architecture. It is purpose-built for security and compliance within the U.S. Federal Government sector but is suitable for any organization requiring hardened Kubernetes.

## What is RKE2?

RKE2 is a fully conformant Kubernetes distribution that focuses on security and compliance:
- FIPS 140-2 compliant (when using appropriate builds)
- CIS Kubernetes Benchmark compliant by default
- Runs as a native Linux service (systemd)
- Uses containerd as the default container runtime
- Combines RKE1's ease of use with K3s's operational model
- No Docker dependency

**"RKE Government" or "RKE2"** - Originally designed to meet U.S. government security requirements, it provides the most secure, compliant Kubernetes distribution from Rancher.

## Key Characteristics

### Advantages
- **Security-focused**: Built with security as the primary concern
- **CIS compliant**: Passes CIS Kubernetes Benchmark by default
- **FIPS 140-2**: Available with FIPS-compliant builds
- **SELinux support**: Full SELinux policy support
- **Systemd native**: Runs as proper system services
- **No Docker**: Uses containerd (more secure, less attack surface)
- **Production-ready**: Fully conformant CNCF-certified Kubernetes
- **Easy to operate**: Similar simplicity to k3s
- **Government-ready**: Meets strict compliance requirements
- **Rancher integration**: Seamless integration with Rancher management
- **Embedded etcd**: Simplified HA deployment

### Disadvantages
- **Larger footprint**: Bigger than k3s (more features, security components)
- **More complex**: More complex than k3s, simpler than kubeadm
- **Resource requirements**: Higher than k3s due to additional security features
- **Newer**: Less community content than RKE1/k3s
- **Limited customization**: Less flexible than kubeadm

## When to Use RKE2

### Best For:
- Government and defense sector deployments
- Organizations requiring FIPS 140-2 compliance
- Highly regulated industries (finance, healthcare)
- Security-focused organizations
- Environments requiring CIS Benchmark compliance
- Air-gapped secure environments
- Production workloads requiring maximum security
- Replacing RKE1 with enhanced security

### Not Ideal For:
- Development environments (k3s is lighter)
- Resource-constrained edge devices (use k3s)
- Maximum customization needs (use kubeadm)
- Docker-dependent workloads
- Environments without security compliance requirements

## Architecture

RKE2 follows a server-agent architecture similar to k3s:

```
┌────────────────────────────────────────┐
│        RKE2 Server Node (HA)           │
│  ┌─────────────────────────────────┐  │
│  │  rke2-server service includes:  │  │
│  │  - kube-apiserver               │  │
│  │  - kube-scheduler               │  │
│  │  - kube-controller-manager      │  │
│  │  - etcd (embedded)              │  │
│  │  - kubelet                      │  │
│  │  - containerd                   │  │
│  └─────────────────────────────────┘  │
│  ┌─────────────────────────────────┐  │
│  │  Default components:            │  │
│  │  - Canal/Calico/Cilium (CNI)   │  │
│  │  - CoreDNS                      │  │
│  │  - Ingress NGINX                │  │
│  │  - Metrics Server               │  │
│  └─────────────────────────────────┘  │
└────────────────────────────────────────┘
              │
              │ Secure tunnel
              │
┌─────────────▼──────────────┐
│   RKE2 Agent Nodes         │
│  ┌─────────────────────┐  │
│  │  rke2-agent service │  │
│  │  - kubelet          │  │
│  │  - kube-proxy       │  │
│  │  - containerd       │  │
│  └─────────────────────┘  │
└────────────────────────────┘
```

### Key Components

1. **rke2-server**
   - Runs control plane components
   - Manages cluster state via embedded etcd
   - Can also run workloads (server + agent role)
   - Runs as systemd service

2. **rke2-agent**
   - Worker node process
   - Runs kubelet and container runtime
   - Connects to server via secure tunnel
   - Runs as systemd service

3. **Security Components**
   - **Pod Security Standards**: Enforced by default
   - **Network Policies**: Required CNI support
   - **SELinux policies**: Full support
   - **Seccomp profiles**: Default restrictive profiles
   - **CIS hardening**: Applied automatically

4. **Default Add-ons**
   - **CNI**: Canal (Flannel + Calico) by default, supports Calico, Cilium
   - **Ingress**: NGINX ingress controller
   - **CoreDNS**: Cluster DNS
   - **Metrics Server**: Resource metrics collection

## RKE2 vs Other Distributions

| Feature | RKE2 | RKE1 | k3s | kubeadm |
|---------|------|------|-----|---------|
| **Security Focus** | Highest | Medium | Medium | Depends |
| **CIS Compliant** | Yes (default) | No | No | Manual |
| **FIPS 140-2** | Yes | No | No | Possible |
| **Installation** | Simple | Medium | Simplest | Complex |
| **Container Runtime** | containerd | Docker | containerd | Any |
| **Binary Size** | ~200MB | CLI tool | <100MB | Multiple bins |
| **Memory (min)** | 2GB | 2GB | 512MB | 2GB |
| **SELinux Support** | Full | Limited | Limited | Manual |
| **Government Use** | Designed for | Possible | Possible | Possible |
| **Systemd Integration** | Native | No | Native | Yes |
| **Best For** | Secure prod | Rancher users | Edge/Dev | Customization |

## What's Different from RKE1

### Improvements
- **No Docker dependency**: Uses containerd exclusively
- **Better security**: CIS compliant by default
- **Systemd native**: Proper service management
- **FIPS support**: Available FIPS builds
- **SELinux**: Full policy support
- **Simpler operation**: k3s-like simplicity
- **Better HA**: Embedded etcd HA

### Breaking Changes from RKE1
- No Docker support
- Different CLI (no `rke` binary, uses `rke2`)
- Different configuration format
- No cluster.yml (uses config.yaml)
- Different backup mechanism
- Service-based instead of container-based

## Installation Methods

### Quick Install
```bash
curl -sfL https://get.rke2.io | sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service
```

### Air-Gapped Install
```bash
# For secure environments without internet
# Download tarball and install script
```

### Custom Install
```bash
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.28.7+rke2r1 sh -
```

## Configuration

RKE2 uses a config file at `/etc/rancher/rke2/config.yaml`:

```yaml
# Server configuration
write-kubeconfig-mode: "0644"
tls-san:
  - "my-kubernetes.example.com"
  - "192.168.1.100"
cni:
  - calico
disable:
  - rke2-ingress-nginx
cluster-cidr: "10.42.0.0/16"
service-cidr: "10.43.0.0/16"
```

## Security Features

### CIS Hardening (Default)

RKE2 applies CIS Kubernetes Benchmark hardening:
- Pod Security Standards enforced
- RBAC enabled with least privilege
- Audit logging enabled
- Anonymous authentication disabled
- Kubelet protection enabled
- API server hardening applied

### FIPS 140-2 Compliance

When using FIPS builds:
- FIPS-validated cryptographic modules
- Compliant TLS cipher suites
- Federal-grade security

### Network Policies

Default CNI supports network policies:
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

### SELinux Integration

Full SELinux policy support:
- Container isolation
- Process restrictions
- File system protections

## High Availability

RKE2 supports HA with embedded etcd:

### 3-Server HA Cluster
```bash
# Server 1
curl -sfL https://get.rke2.io | sh -
systemctl enable rke2-server.service
systemctl start rke2-server.service

# Get token
cat /var/lib/rancher/rke2/server/node-token

# Server 2 & 3
curl -sfL https://get.rke2.io | sh -
cat > /etc/rancher/rke2/config.yaml <<EOF
server: https://server1:9345
token: <token-from-server1>
EOF
systemctl enable rke2-server.service
systemctl start rke2-server.service
```

## Default Ports

| Port | Protocol | Purpose | Required For |
|------|----------|---------|--------------|
| 9345 | TCP | RKE2 supervisor API | Server nodes |
| 6443 | TCP | Kubernetes API | All nodes |
| 10250 | TCP | Kubelet metrics | Server nodes |
| 2379 | TCP | etcd client | Server nodes |
| 2380 | TCP | etcd peer | Server nodes |
| 8472 | UDP | Flannel VXLAN | All nodes |
| 4240 | TCP | Cilium health | If using Cilium |
| 179 | TCP | BGP (Calico) | If using Calico |

## Resource Requirements

### Minimum Requirements
- **CPU**: 2 cores
- **RAM**: 2GB (4GB recommended)
- **Disk**: 20GB

### Recommended for Production
- **Server nodes**: 4 CPUs, 8GB RAM, 50GB disk
- **Agent nodes**: 2 CPUs, 4GB RAM, 30GB disk

### HA Production
- **3 Server nodes**: 4 CPUs, 8GB RAM each
- **3+ Agent nodes**: Based on workload

## Backup and Restore

### Automated Snapshots

RKE2 automatically creates etcd snapshots:
```bash
# Default location
ls -la /var/lib/rancher/rke2/server/db/snapshots/

# Manual snapshot
rke2 etcd-snapshot save --name manual-backup
```

### Restore from Snapshot
```bash
# Stop RKE2
systemctl stop rke2-server

# Restore
rke2 server \
  --cluster-reset \
  --cluster-reset-restore-path=/var/lib/rancher/rke2/server/db/snapshots/<snapshot>

# Start RKE2
systemctl start rke2-server
```

## Upgrade Path

### Manual Upgrade
```bash
# Server nodes (one at a time)
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.29.0+rke2r1 sh -
systemctl restart rke2-server

# Agent nodes
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.29.0+rke2r1 INSTALL_RKE2_TYPE=agent sh -
systemctl restart rke2-agent
```

### Automated Upgrade
```bash
# Using system-upgrade-controller
kubectl apply -f https://github.com/rancher/system-upgrade-controller/releases/latest/download/system-upgrade-controller.yaml
```

## Compliance and Certifications

### CIS Kubernetes Benchmark
- Automated compliance
- Score 100% on applicable tests
- Regular updates with new benchmarks

### FIPS 140-2
- Level 1 compliance available
- FIPS-validated cryptographic modules
- Government-approved builds

### STIG Compliance
- Security Technical Implementation Guide
- DoD requirements
- Regular STIG releases

## Monitoring and Logging

### Built-in Metrics
```bash
# Metrics server included by default
kubectl top nodes
kubectl top pods -A
```

### Security Auditing
```bash
# Audit logs enabled by default
/var/lib/rancher/rke2/server/logs/audit.log
```

### Integration Options
- Prometheus + Grafana
- Elastic Stack (ELK)
- Rancher Monitoring
- Commercial security tools

## Migration from RKE1

### Key Differences
1. **No Docker**: Migrate to containerd
2. **Different config**: Convert cluster.yml to config.yaml
3. **Service-based**: Use systemd instead of containers
4. **Different CLI**: Use `rke2` commands

### Migration Steps
1. Back up RKE1 cluster
2. Deploy RKE2 cluster
3. Migrate workloads
4. Update CI/CD pipelines
5. Decommission RKE1

## Files in This Directory

- [vagrant-dev.md](vagrant-dev.md) - RKE2 deployment using Vagrant for development
- [vagrant-prod.md](vagrant-prod.md) - RKE2 HA deployment using Vagrant
- [multipass-dev.md](multipass-dev.md) - RKE2 deployment using Multipass for development
- [multipass-prod.md](multipass-prod.md) - RKE2 HA deployment using Multipass
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) - RKE2 deployment on Ubuntu VMs (development)
- [ubuntu-vm-prod.md](ubuntu-vm-prod.md) - RKE2 HA deployment on Ubuntu VMs (production)
- [comparison.md](comparison.md) - Detailed comparison, optimization, and best practices

## Quick Start Decision Tree

```
What's your requirement?
│
├─ FIPS 140-2 compliance required?
│  └─ Use: RKE2 (only option with FIPS support)
│
├─ CIS Benchmark compliance required?
│  └─ Use: RKE2 (compliant by default)
│
├─ Government/DoD deployment?
│  └─ Use: RKE2 (designed for this)
│
├─ Maximum security required?
│  └─ Use: RKE2 (security-first design)
│
├─ Migrating from RKE1?
│  └─ Use: RKE2 (natural upgrade path)
│
└─ General production use?
   ├─ Security is top priority → RKE2
   ├─ Simplicity is top priority → k3s
   ├─ Customization is top priority → kubeadm
   └─ Rancher ecosystem → RKE2 or RKE1
```

## Common Use Cases

### 1. Government and Defense
- Federal agencies
- Defense contractors
- Intelligence services
- Classified workloads

### 2. Regulated Industries
- Financial services
- Healthcare (HIPAA)
- Payment processing (PCI-DSS)
- Critical infrastructure

### 3. Enterprise Security
- Security-conscious organizations
- Compliance-driven deployments
- Zero-trust architectures
- Hardened production clusters

### 4. RKE1 Replacement
- Organizations upgrading from RKE1
- Enhanced security requirements
- Improved operational simplicity
- Better HA capabilities

## Troubleshooting

### Check Service Status
```bash
# Server
systemctl status rke2-server

# Agent
systemctl status rke2-agent

# View logs
journalctl -u rke2-server -f
```

### Common Issues

**Issue: Service won't start**
```bash
# Check logs
journalctl -u rke2-server -n 100

# Check configuration
cat /etc/rancher/rke2/config.yaml

# Verify permissions
ls -la /var/lib/rancher/rke2/
```

**Issue: Agents can't join**
```bash
# Verify token
cat /var/lib/rancher/rke2/server/node-token

# Check connectivity
curl -k https://<server-ip>:9345/ping

# Check firewall
sudo firewall-cmd --list-all
```

## Best Practices

### Security
1. Enable FIPS mode for government use
2. Apply all security benchmarks
3. Regular security audits
4. Enable Pod Security Standards
5. Use network policies
6. Rotate certificates regularly

### Operations
1. Use systemd for service management
2. Monitor cluster health
3. Regular backups (automated snapshots)
4. Test disaster recovery procedures
5. Keep up with security updates
6. Document security compliance

### Production
1. Deploy in HA mode (3+ servers)
2. Separate server and agent nodes
3. Use external load balancer
4. Implement proper RBAC
5. Enable audit logging
6. Regular compliance validation

## Version Information

RKE2 versions align with Kubernetes:

| RKE2 Version | Kubernetes | Release Date | Support |
|--------------|------------|--------------|---------|
| v1.29.x+rke2r1 | 1.29.x | Jan 2024 | Current |
| v1.28.x+rke2r1 | 1.28.x | Aug 2023 | Supported |
| v1.27.x+rke2r1 | 1.27.x | Apr 2023 | Supported |

## Additional Resources

- Official Documentation: https://docs.rke2.io/
- GitHub Repository: https://github.com/rancher/rke2
- CIS Benchmark: https://www.cisecurity.org/benchmark/kubernetes
- FIPS Documentation: https://docs.rke2.io/security/fips_support
- Security Hardening: https://docs.rke2.io/security/hardening_guide
- Rancher RKE2: https://rancher.com/products/rke

## Why Choose RKE2?

Choose RKE2 if you need:
- **Maximum security**: CIS compliant by default
- **FIPS compliance**: Government-grade cryptography
- **Regulatory compliance**: Meet strict security requirements
- **Production-ready security**: Security-first Kubernetes
- **Simple secure operations**: Easy to deploy, hard to compromise
- **Government approval**: Meets federal requirements
- **Future-proof**: Rancher's next-generation platform

RKE2 proves that security doesn't have to be complicated. It provides enterprise-grade security with operational simplicity!
