# RKE Production Deployment with Multipass - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade RKE (Rancher Kubernetes Engine) cluster using Multipass with Docker as the container runtime. This setup provides a fast, reproducible production environment with HA architecture, monitoring, and automated backups.

## What You'll Build

A production HA RKE cluster with:
- 3 control plane + etcd nodes
- 3 worker nodes  
- HAProxy load balancer for API HA
- Canal CNI (Flannel + Calico)
- Persistent storage options
- Prometheus + Grafana monitoring
- Automated backup solution
- Network policies for security
- Ingress controller

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      Multipass Host                               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  rke-lb (192.168.64.100)                                   │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: control-{1,2,3}:6443                          │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  RAM: 1GB | CPU: 1                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ rke-control-1      │  │ rke-control-2  │  │ rke-control-3   │ │
│  │ 192.168.64.101     │  │ 192.168.64.102 │  │ 192.168.64.103  │ │
│  │                    │  │                │  │                 │ │
│  │ Roles:             │  │ Roles:         │  │ Roles:          │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ controlplane   │ │  │ │ controlplane││ │ │controlplane ││ │
│  │ │ etcd           │ │  │ │ etcd        │ │  │ │ etcd        ││ │
│  │ │ Docker         │ │  │ │ Docker      │ │  │ │ Docker      ││ │
│  │ │ kubelet        │ │  │ │ kubelet     │ │  │ │ kubelet     ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 4GB | CPU: 2  │  │ RAM: 4GB       │  │ RAM: 4GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │rke-worker-1 │    │rke-worker-2 │    │rke-worker-3 │         ││
│  │ .64.111     │    │ .64.112     │    │ .64.113     │         ││
│  │             │    │             │    │             │         ││
│  │ Roles:      │    │ Roles:      │    │ Roles:      │         ││
│  │ - worker    │    │ - worker    │    │ - worker    │         ││
│  │ - Docker    │    │ - Docker    │    │ - Docker    │         ││
│  │ - kubelet   │    │ - kubelet   │    │ - kubelet   │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 4GB    │    │ RAM: 4GB    │    │ RAM: 4GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 25GB RAM, 13 CPUs                                 │
│  Launch Time: ~6-8 minutes with cloud-init                       │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 26GB RAM available
- 14 CPU cores
- 100GB disk space
- Ubuntu 20.04/22.04 or macOS

**Recommended:**
- 32GB+ RAM
- 16+ CPU cores
- 150GB+ SSD storage

### Install Multipass

```bash
# Ubuntu/Debian
sudo snap install multipass

# macOS
brew install multipass

# Verify
multipass version
```

### Install kubectl and RKE

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Install RKE
curl -Lo rke https://github.com/rancher/rke/releases/download/v1.5.4/rke_linux-amd64
chmod +x rke
sudo mv rke /usr/local/bin/

# Verify
kubectl version --client
rke --version
```

## Step 1: Create Project Directory

```bash
mkdir -p ~/rke-multipass-prod/{cloud-init,configs,scripts,backups}
cd ~/rke-multipass-prod
```

## Step 2: Create HAProxy Configuration

```bash
cat > configs/haproxy.cfg <<'EOF'
global
    log stdout format raw local0
    maxconn 4096
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s

defaults
    mode tcp
    log global
    option tcplog
    option dontlognull
    retries 3
    timeout connect 5000
    timeout client 50000
    timeout server 50000
    timeout tunnel 1h

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm RKE\ HA\ Statistics
    stats auth admin:RkeProduction2024
    stats admin if TRUE

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    server rke-control-1 192.168.64.101:6443 check inter 2000 fall 3 rise 2
    server rke-control-2 192.168.64.102:6443 check inter 2000 fall 3 rise 2
    server rke-control-3 192.168.64.103:6443 check inter 2000 fall 3 rise 2
EOF
```

## Step 3: Create Cloud-Init for HAProxy

```bash
cat > cloud-init/haproxy-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

packages:
  - haproxy

write_files:
  - path: /etc/haproxy/haproxy.cfg
    owner: root:root
    permissions: '0644'
    content: |
      # Will be replaced

runcmd:
  - systemctl restart haproxy
  - systemctl enable haproxy

final_message: "HAProxy ready after $UPTIME seconds"
EOF
```

## Step 4: Create Cloud-Init for Cluster Nodes

```bash
cat > cloud-init/node-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
  - openssh-server

runcmd:
  # Install Docker
  - mkdir -p /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  - echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list
  - apt-get update
  - apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  
  # Configure Docker
  - usermod -aG docker ubuntu
  
  # Start Docker
  - systemctl start docker
  - systemctl enable docker
  
  # Configure SSH for RKE
  - sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config
  - systemctl restart sshd
  
  # Disable swap
  - swapoff -a
  - sed -i '/ swap / s/^/#/' /etc/fstab
  
  # Load kernel modules
  - modprobe br_netfilter
  - modprobe overlay
  - echo 'br_netfilter' >> /etc/modules
  - echo 'overlay' >> /etc/modules
  
  # Configure sysctl
  - |
    cat <<SYSCTL >> /etc/sysctl.conf
    net.bridge.bridge-nf-call-iptables = 1
    net.bridge.bridge-nf-call-ip6tables = 1
    net.ipv4.ip_forward = 1
    SYSCTL
  - sysctl -p

final_message: "Node ready for RKE after $UPTIME seconds"
EOF
```

## Step 5: Create SSH Keys

```bash
# Generate SSH key for RKE
ssh-keygen -t rsa -b 4096 -f ~/.ssh/rke-prod -N "" -C "rke-production"

echo "SSH key created: ~/.ssh/rke-prod"
```

## Step 6: Create Deployment Script

```bash
cat > scripts/deploy-nodes.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== RKE Production HA Deployment ==="
echo "Creating 7 VMs (1 LB + 3 control planes + 3 workers)"
echo "Estimated time: 6-8 minutes"
echo ""

# Check Multipass
if ! command -v multipass &> /dev/null; then
  echo "Error: Multipass not installed"
  exit 1
fi

# Step 1: Launch HAProxy
echo "Step 1/7: Launching HAProxy load balancer..."
multipass launch --name rke-lb \
  --cpus 1 --memory 1G --disk 10G \
  --cloud-init cloud-init/haproxy-init.yaml \
  22.04

# Configure HAProxy
multipass transfer configs/haproxy.cfg rke-lb:/tmp/haproxy.cfg
multipass exec rke-lb -- sudo cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
multipass exec rke-lb -- sudo systemctl restart haproxy

echo "✓ HAProxy ready at 192.168.64.100"
echo ""

# Step 2-4: Launch control planes
for i in 1 2 3; do
  echo "Step $((i+1))/7: Launching control plane $i..."
  multipass launch --name rke-control-$i \
    --cpus 2 --memory 4G --disk 20G \
    --cloud-init cloud-init/node-init.yaml \
    22.04
  
  echo "Waiting for Docker installation..."
  sleep 60
  
  echo "✓ Control plane $i ready"
  echo ""
done

# Step 5-7: Launch workers
for i in 1 2 3; do
  echo "Step $((i+4))/7: Launching worker $i..."
  multipass launch --name rke-worker-$i \
    --cpus 2 --memory 4G --disk 20G \
    --cloud-init cloud-init/node-init.yaml \
    22.04
  
  echo "Waiting for Docker installation..."
  sleep 60
  
  echo "✓ Worker $i ready"
  echo ""
done

# Configure SSH access
echo "Configuring SSH access..."
for vm in rke-control-{1,2,3} rke-worker-{1,2,3}; do
  multipass exec $vm -- mkdir -p /home/ubuntu/.ssh
  multipass transfer ~/.ssh/rke-prod.pub $vm:/tmp/authorized_keys
  multipass exec $vm -- bash -c "cat /tmp/authorized_keys >> /home/ubuntu/.ssh/authorized_keys"
  multipass exec $vm -- chmod 600 /home/ubuntu/.ssh/authorized_keys
  multipass exec $vm -- chown ubuntu:ubuntu /home/ubuntu/.ssh/authorized_keys
done

echo ""
echo "=== All VMs Ready ==="
multipass list
echo ""
echo "Next: Run ./scripts/deploy-cluster.sh to initialize Kubernetes"
SCRIPT

chmod +x scripts/deploy-nodes.sh
```

## Step 7: Create RKE Cluster Configuration

```bash
cat > configs/cluster.yml <<'EOF'
# RKE Production HA Cluster Configuration
kubernetes_version: "v1.28.6-rancher1-1"

# Cluster nodes
nodes:
  # Control plane + etcd nodes
  - address: 192.168.64.101
    hostname_override: rke-control-1
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/rke-prod
    
  - address: 192.168.64.102
    hostname_override: rke-control-2
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/rke-prod
    
  - address: 192.168.64.103
    hostname_override: rke-control-3
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/rke-prod
  
  # Worker nodes
  - address: 192.168.64.111
    hostname_override: rke-worker-1
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/rke-prod
    
  - address: 192.168.64.112
    hostname_override: rke-worker-2
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/rke-prod
    
  - address: 192.168.64.113
    hostname_override: rke-worker-3
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/rke-prod

# Services configuration
services:
  etcd:
    backup_config:
      enabled: true
      interval_hours: 6
      retention: 14
    snapshot: true
    creation: 6h
    retention: 24h
  
  kube-api:
    service_cluster_ip_range: 10.43.0.0/16
    service_node_port_range: 30000-32767
    pod_security_policy: false
    always_pull_images: false
    secrets_encryption_config:
      enabled: false
    audit_log:
      enabled: true
      configuration:
        max_age: 30
        max_backup: 10
        max_size: 100
        path: /var/log/kube-audit/audit-log.json
        format: json
        policy:
          apiVersion: audit.k8s.io/v1
          kind: Policy
          rules:
            - level: Metadata
  
  kube-controller:
    cluster_cidr: 10.42.0.0/16
    service_cluster_ip_range: 10.43.0.0/16
  
  scheduler: {}
  
  kubelet:
    cluster_domain: cluster.local
    cluster_dns_server: 10.43.0.10
    fail_swap_on: false
    generate_serving_certificate: true
  
  kubeproxy: {}

# Network plugin
network:
  plugin: canal
  options:
    canal_iface: eth0
    canal_flannel_backend_type: vxlan

# Authentication
authentication:
  strategy: x509
  sans:
    - "192.168.64.100"
    - "rke-lb"
    - "192.168.64.101"
    - "192.168.64.102"
    - "192.168.64.103"

# System images (optional - uses defaults if not specified)
system_images:
  kubernetes: rancher/hyperkube:v1.28.6-rancher1
  etcd: rancher/mirrored-coreos-etcd:v3.5.9

# SSH configuration
ssh_key_path: ~/.ssh/rke-prod
ssh_cert_path: ""
ssh_agent_auth: false

# Security
authorization:
  mode: rbac

# Ingress
ingress:
  provider: nginx
  options:
    use-forwarded-headers: "true"

# Add-ons
addons: ""

# Upgrade strategy
upgrade_strategy:
  max_unavailable_worker: "10%"
  max_unavailable_controlplane: "1"
  drain: true
  drain_input:
    delete_local_data: false
    force: true
    ignore_daemon_sets: true
    timeout: 120

# Monitoring
monitoring:
  provider: metrics-server
  options: {}

# Restore
restore:
  restore: false

# Rotate certificates
rotate_certificates:
  ca_certificates: false
  services:
    - etcd
    - kubelet
    - kube-apiserver
    - kube-proxy
    - kube-scheduler
    - kube-controller-manager
EOF
```

## Step 8: Deploy VMs and Kubernetes Cluster

```bash
# Step 1: Deploy VMs
./scripts/deploy-nodes.sh

# Wait for all VMs to be fully ready
sleep 30

# Step 2: Initialize Kubernetes cluster with RKE
echo "Initializing Kubernetes cluster with RKE..."
cd configs
rke up --config cluster.yml

# This will:
# - SSH to each node
# - Deploy Kubernetes components in Docker containers
# - Configure etcd cluster
# - Setup Canal CNI
# - Deploy system components
# Takes ~5-8 minutes

# Step 3: Setup kubeconfig
cp kube_config_cluster.yml ~/.kube/rke-prod-config
export KUBECONFIG=~/.kube/rke-prod-config

# Verify cluster
kubectl get nodes -o wide

# Should see 6 nodes (3 control-plane,etcd + 3 workers)
```

## Step 9: Configure API Access Through HAProxy

```bash
# Update kubeconfig to use HAProxy
sed -i 's/server: https:\/\/192.168.64.101:6443/server: https:\/\/192.168.64.100:6443/' ~/.kube/rke-prod-config

# Test connection through load balancer
kubectl get nodes

# Verify all system pods
kubectl get pods --all-namespaces

# Check HAProxy stats
curl -u admin:RkeProduction2024 http://192.168.64.100:8404/stats
```

## Step 10: Deploy Monitoring

```bash
# Create monitoring namespace
kubectl create namespace monitoring

# Install Prometheus Operator
kubectl apply -f https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml

# Wait for operator
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=prometheus-operator -n default --timeout=300s

# Create Prometheus instance
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
- apiGroups: [""]
  resources:
  - nodes
  - nodes/metrics
  - services
  - endpoints
  - pods
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources:
  - configmaps
  verbs: ["get"]
- apiGroups:
  - networking.k8s.io
  resources:
  - ingresses
  verbs: ["get", "list", "watch"]
- nonResourceURLs: ["/metrics"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
- kind: ServiceAccount
  name: prometheus
  namespace: monitoring
---
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: prometheus
  namespace: monitoring
spec:
  serviceAccountName: prometheus
  replicas: 2
  retention: 15d
  resources:
    requests:
      memory: 2Gi
  serviceMonitorSelector:
    matchLabels:
      team: frontend
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: monitoring
spec:
  type: NodePort
  ports:
  - port: 9090
    targetPort: 9090
    nodePort: 30900
  selector:
    prometheus: prometheus
EOF

# Install Grafana
kubectl apply -f https://raw.githubusercontent.com/grafana/helm-charts/main/charts/grafana/values.yaml

# Get Grafana IP
WORKER_IP=$(multipass info rke-worker-1 | grep IPv4 | awk '{print $2}')
echo "Prometheus: http://$WORKER_IP:30900"
```

## Step 11: Test High Availability

```bash
# Monitor cluster
watch -n 1 kubectl get nodes

# In another terminal, stop a control plane
multipass stop rke-control-2

# Cluster still works (2/3 quorum)
kubectl get pods -A

# HAProxy routes traffic to remaining nodes
curl -u admin:RkeProduction2024 http://192.168.64.100:8404/stats

# Restart node
multipass start rke-control-2

# Wait for recovery
sleep 120
kubectl get nodes
```

## Step 12: Automated Backups

```bash
cat > scripts/backup-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="$(pwd)/backups"
DATE=$(date +%Y%m%d-%H%M%S)
mkdir -p "$BACKUP_DIR"

echo "=== Backing up RKE cluster ==="

# Backup etcd from first control plane
echo "Creating etcd snapshot..."
multipass exec rke-control-1 -- sudo docker exec etcd \
  etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/ssl/kube-ca.pem \
  --cert=/etc/kubernetes/ssl/kube-etcd-*.pem \
  --key=/etc/kubernetes/ssl/kube-etcd-*-key.pem \
  snapshot save /tmp/etcd-snapshot-$DATE.db

# Copy snapshot
multipass exec rke-control-1 -- sudo docker cp etcd:/tmp/etcd-snapshot-$DATE.db /tmp/
multipass transfer rke-control-1:/tmp/etcd-snapshot-$DATE.db "$BACKUP_DIR/"

# Backup cluster state
cp configs/cluster.yml "$BACKUP_DIR/cluster-$DATE.yml"
cp configs/kube_config_cluster.yml "$BACKUP_DIR/kubeconfig-$DATE.yml"

# Backup cluster resources
kubectl get all --all-namespaces -o yaml > "$BACKUP_DIR/cluster-resources-$DATE.yaml"

# Cleanup old backups (keep 14 days)
find "$BACKUP_DIR" -name "etcd-snapshot-*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "cluster-resources-*.yaml" -mtime +14 -delete

echo "✓ Backup complete: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
SCRIPT

chmod +x scripts/backup-cluster.sh

# Test backup
./scripts/backup-cluster.sh
```

## Production Operations

### Cluster Upgrade

```bash
# Update cluster.yml with new Kubernetes version
sed -i 's/v1.28.6-rancher1-1/v1.28.7-rancher1-1/' configs/cluster.yml

# Run upgrade
cd configs
rke up --config cluster.yml

# RKE performs rolling upgrade
# - Upgrades control planes one by one
# - Drains and upgrades workers
# - Validates health at each step

# Verify upgrade
kubectl get nodes -o wide
```

### Certificate Rotation

```bash
# Rotate certificates
cd configs
rke cert rotate --config cluster.yml

# Rotate specific service
rke cert rotate --service kubelet --config cluster.yml

# Update kubeconfig
cp kube_config_cluster.yml ~/.kube/rke-prod-config
```

### Add New Node

```bash
# Launch new worker
multipass launch --name rke-worker-4 \
  --cpus 2 --memory 4G --disk 20G \
  --cloud-init cloud-init/node-init.yaml \
  22.04

# Configure SSH
multipass exec rke-worker-4 -- mkdir -p /home/ubuntu/.ssh
multipass transfer ~/.ssh/rke-prod.pub rke-worker-4:/tmp/authorized_keys
multipass exec rke-worker-4 -- bash -c "cat /tmp/authorized_keys >> /home/ubuntu/.ssh/authorized_keys"

# Add to cluster.yml
cat >> configs/cluster.yml <<EOF
  - address: 192.168.64.114
    hostname_override: rke-worker-4
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/rke-prod
EOF

# Apply changes
cd configs
rke up --config cluster.yml

# Verify
kubectl get nodes
```

## Cleanup

```bash
# Remove cluster
cd configs
rke remove --config cluster.yml

# Delete all VMs
multipass delete rke-lb rke-control-{1,2,3} rke-worker-{1,2,3}
multipass purge

# Clean configs
rm -rf ~/.kube/rke-prod-config configs/kube_config_cluster.yml
```

## Summary

You now have:
- ✅ Production HA RKE cluster with 3+3 nodes
- ✅ HAProxy load balancing for API HA
- ✅ 3-node etcd cluster for resilience
- ✅ Canal CNI (Flannel + Calico)
- ✅ Nginx Ingress Controller
- ✅ Prometheus monitoring
- ✅ Automated etcd backups
- ✅ Rolling upgrade capabilities
- ✅ Fast deployment (~6-8 minutes)
- ✅ Production-ready Docker-based cluster!

RKE + Multipass = Simple + Reliable + Fast!

## Next Steps

1. **Configure Network Policies**: Secure pod communication with Calico
2. **Setup GitOps**: Install Rancher for cluster management
3. **Add persistent storage**: Configure NFS or cloud storage
4. **Implement RBAC**: Fine-grained access control
5. **Setup logging**: Deploy EFK or Loki stack

## Additional Resources

- [RKE Documentation](https://rke.docs.rancher.com/)
- [RKE Cluster Configuration](https://rke.docs.rancher.com/config-options)
- [RKE etcd Backup/Restore](https://rke.docs.rancher.com/etcd-snapshots)
- [Rancher Documentation](https://rancher.com/docs/)
