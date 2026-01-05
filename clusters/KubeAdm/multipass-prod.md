# KubeAdm Production Deployment with Multipass - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade Kubernetes cluster using kubeadm with Multipass for ultra-fast provisioning. kubeadm provides the official Kubernetes deployment method with full customization capabilities, making it perfect for CKA/CKS preparation and production learning environments.

## What You'll Build

A production HA Kubernetes cluster with:
- 3 control plane nodes (stacked etcd)
- 3 worker nodes
- HAProxy load balancer for API HA
- Calico CNI with Network Policies
- MetalLB for LoadBalancer services
- Metrics Server for resource monitoring
- Ingress NGINX controller
- Automated etcd backups
- Certificate management
- Full production best practices

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      Multipass Host                               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  k8s-lb (192.168.64.100)                                   │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: control-{1,2,3}:6443                          │  │
│  │  - Health checks: /healthz                                 │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  RAM: 1GB | CPU: 1                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ k8s-control-1      │  │ k8s-control-2  │  │ k8s-control-3   │ │
│  │ 192.168.64.101     │  │ 192.168.64.102 │  │ 192.168.64.103  │ │
│  │                    │  │                │  │                 │ │
│  │ Control Plane:     │  │ Control Plane  │  │ Control Plane   │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ kube-apiserver │ │  │ │ apiserver  │ │  │ │ apiserver   ││ │
│  │ │ etcd (stacked) │ │  │ │ etcd       │ │  │ │ etcd        ││ │
│  │ │ kube-scheduler │ │  │ │ scheduler  │ │  │ │ scheduler   ││ │
│  │ │ kube-ctrl-mgr  │ │  │ │ ctrl-mgr   │ │  │ │ ctrl-mgr    ││ │
│  │ │ kubelet        │ │  │ │ kubelet    │ │  │ │ kubelet     ││ │
│  │ │ containerd     │ │  │ │ containerd │ │  │ │ containerd  ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 3GB | CPU: 2  │  │ RAM: 3GB       │  │ RAM: 3GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │k8s-worker-1 │    │k8s-worker-2 │    │k8s-worker-3 │         ││
│  │ .64.111     │    │ .64.112     │    │ .64.113     │         ││
│  │             │    │             │    │             │         ││
│  │ - kubelet   │    │ - kubelet   │    │ - kubelet   │         ││
│  │ - containerd│    │ - containerd│    │ - containerd│         ││
│  │ - kube-proxy│    │ - kube-proxy│    │ - kube-proxy│         ││
│  │ - calico    │    │ - calico    │    │ - calico    │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 3GB    │    │ RAM: 3GB    │    │ RAM: 3GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 19GB RAM, 13 CPUs                                 │
│  Launch Time: ~10-12 minutes with cloud-init                     │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 20GB RAM available
- 14 CPU cores
- 100GB disk space
- Ubuntu 20.04/22.04 or macOS

**Recommended:**
- 24GB+ RAM
- 16+ CPU cores
- 150GB+ SSD storage

### Install Multipass and kubectl

```bash
# Install Multipass
# Ubuntu/Debian
sudo snap install multipass

# macOS
brew install multipass

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Install helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
multipass version
kubectl version --client
helm version
```

## Step 1: Create Project Directory

```bash
mkdir -p ~/kubeadm-multipass-prod/{cloud-init,configs,scripts,backups}
cd ~/kubeadm-multipass-prod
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
    stats realm Kubernetes\ HA\ Statistics
    stats auth admin:KubeadmProd2024
    stats admin if TRUE

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    option log-health-checks
    # Health check using /healthz endpoint
    tcp-check connect
    tcp-check send GET\ /healthz\ HTTP/1.1\r\nHost:\ kubernetes\r\n\r\n
    tcp-check expect string ok
    server k8s-control-1 192.168.64.101:6443 check inter 2000 fall 3 rise 2
    server k8s-control-2 192.168.64.102:6443 check inter 2000 fall 3 rise 2
    server k8s-control-3 192.168.64.103:6443 check inter 2000 fall 3 rise 2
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

final_message: "HAProxy load balancer ready after $UPTIME seconds"
EOF
```

## Step 4: Create Common Setup Script for Nodes

```bash
cat > configs/common-setup.sh <<'EOF'
#!/bin/bash
set -e

echo "=== Common Node Setup ==="

# Disable swap
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab

# Load kernel modules
cat <<MODULES > /etc/modules-load.d/k8s.conf
overlay
br_netfilter
MODULES

modprobe overlay
modprobe br_netfilter

# Configure sysctl
cat <<SYSCTL > /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSCTL

sysctl --system

# Install containerd
mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list
apt-get update
apt-get install -y containerd.io

# Configure containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd
systemctl enable containerd

# Install Kubernetes packages
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list
apt-get update
apt-get install -y kubelet=1.29.0-1.1 kubeadm=1.29.0-1.1 kubectl=1.29.0-1.1
apt-mark hold kubelet kubeadm kubectl

# Enable kubelet
systemctl enable kubelet

# Configure crictl
cat <<CRICTL > /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
CRICTL

echo "=== Common setup complete ==="
EOF
```

## Step 5: Create Cloud-Init for Nodes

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
  - vim
  - htop
  - net-tools

write_files:
  - path: /tmp/common-setup.sh
    owner: root:root
    permissions: '0755'
    content: |
      # Will be replaced with actual script

runcmd:
  - /tmp/common-setup.sh

final_message: "Node ready for kubeadm after $UPTIME seconds"
EOF
```

## Step 6: Create Deployment Script

```bash
cat > scripts/deploy-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== Kubeadm Production HA Deployment with Multipass ==="
echo "Creating 7 VMs (1 LB + 3 control planes + 3 workers)"
echo "Estimated time: 10-12 minutes"
echo ""

# Check Multipass
if ! command -v multipass &> /dev/null; then
  echo "Error: Multipass not installed"
  exit 1
fi

# Step 1: Launch HAProxy
echo "Step 1/7: Launching HAProxy load balancer..."
multipass launch --name k8s-lb \
  --cpus 1 --memory 1G --disk 10G \
  --cloud-init cloud-init/haproxy-init.yaml \
  22.04

# Configure HAProxy
echo "Configuring HAProxy..."
multipass transfer configs/haproxy.cfg k8s-lb:/tmp/haproxy.cfg
multipass exec k8s-lb -- sudo cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
multipass exec k8s-lb -- sudo systemctl restart haproxy

echo "✓ HAProxy ready at 192.168.64.100"
echo ""

# Step 2-4: Launch control planes
for i in 1 2 3; do
  echo "Step $((i+1))/7: Launching control plane $i..."
  multipass launch --name k8s-control-$i \
    --cpus 2 --memory 3G --disk 20G \
    --cloud-init cloud-init/node-init.yaml \
    22.04
  
  # Transfer and run common setup
  multipass transfer configs/common-setup.sh k8s-control-$i:/tmp/
  multipass exec k8s-control-$i -- sudo bash /tmp/common-setup.sh
  
  echo "Waiting for setup to complete..."
  sleep 30
  
  echo "✓ Control plane $i ready"
  echo ""
done

# Step 5-7: Launch workers
for i in 1 2 3; do
  echo "Step $((i+4))/7: Launching worker $i..."
  multipass launch --name k8s-worker-$i \
    --cpus 2 --memory 3G --disk 20G \
    --cloud-init cloud-init/node-init.yaml \
    22.04
  
  # Transfer and run common setup
  multipass transfer configs/common-setup.sh k8s-worker-$i:/tmp/
  multipass exec k8s-worker-$i -- sudo bash /tmp/common-setup.sh
  
  echo "Waiting for setup to complete..."
  sleep 30
  
  echo "✓ Worker $i ready"
  echo ""
done

echo "=== All VMs Ready ==="
multipass list
echo ""
echo "Next: Run ./scripts/init-cluster.sh to initialize Kubernetes"
SCRIPT

chmod +x scripts/deploy-cluster.sh
```

## Step 7: Create Cluster Initialization Script

```bash
cat > scripts/init-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== Initializing Kubernetes Cluster ==="

# Step 1: Initialize first control plane
echo "Step 1/4: Initializing first control plane..."

multipass exec k8s-control-1 -- bash <<'INITEOF'
cat > /tmp/kubeadm-config.yaml <<CONFIG
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "192.168.64.100:6443"
networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/12
apiServer:
  certSANs:
  - "192.168.64.100"
  - "k8s-lb"
  extraArgs:
    audit-log-path: /var/log/kubernetes/audit.log
    audit-log-maxage: "30"
    audit-log-maxbackup: "10"
    audit-log-maxsize: "100"
etcd:
  local:
    dataDir: /var/lib/etcd
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    cgroup-driver: systemd
CONFIG

# Create audit log directory
sudo mkdir -p /var/log/kubernetes

# Initialize cluster
sudo kubeadm init --config /tmp/kubeadm-config.yaml --upload-certs

# Setup kubeconfig
mkdir -p /home/ubuntu/.kube
sudo cp /etc/kubernetes/admin.conf /home/ubuntu/.kube/config
sudo chown ubuntu:ubuntu /home/ubuntu/.kube/config

# Generate join commands
sudo kubeadm token create --print-join-command > /tmp/worker-join.sh

CERT_KEY=$(sudo kubeadm init phase upload-certs --upload-certs 2>/dev/null | tail -1)
sudo kubeadm token create --print-join-command --certificate-key "$CERT_KEY" > /tmp/control-join.sh
INITEOF

echo "✓ First control plane initialized"
echo ""

# Step 2: Install CNI (Calico)
echo "Step 2/4: Installing Calico CNI..."
multipass exec k8s-control-1 -- kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml

echo "Waiting for Calico pods..."
sleep 60

echo "✓ Calico CNI installed"
echo ""

# Step 3: Join additional control planes
echo "Step 3/4: Joining additional control planes..."

# Copy join command
multipass exec k8s-control-1 -- cat /tmp/control-join.sh > /tmp/control-join.sh

for i in 2 3; do
  echo "Joining k8s-control-$i..."
  multipass transfer /tmp/control-join.sh k8s-control-$i:/tmp/
  multipass exec k8s-control-$i -- sudo bash /tmp/control-join.sh
  
  # Setup kubeconfig
  multipass exec k8s-control-$i -- bash -c "mkdir -p /home/ubuntu/.kube"
  multipass exec k8s-control-$i -- bash -c "sudo cp /etc/kubernetes/admin.conf /home/ubuntu/.kube/config"
  multipass exec k8s-control-$i -- bash -c "sudo chown ubuntu:ubuntu /home/ubuntu/.kube/config"
  
  sleep 30
done

echo "✓ All control planes joined"
echo ""

# Step 4: Join workers
echo "Step 4/4: Joining worker nodes..."

# Copy join command
multipass exec k8s-control-1 -- cat /tmp/worker-join.sh > /tmp/worker-join.sh

for i in 1 2 3; do
  echo "Joining k8s-worker-$i..."
  multipass transfer /tmp/worker-join.sh k8s-worker-$i:/tmp/
  multipass exec k8s-worker-$i -- sudo bash /tmp/worker-join.sh
  sleep 20
done

echo "✓ All workers joined"
echo ""

# Export kubeconfig
echo "Exporting kubeconfig..."
multipass exec k8s-control-1 -- cat /home/ubuntu/.kube/config > configs/kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

echo ""
echo "=== Cluster Initialization Complete! ==="
echo ""
kubectl get nodes -o wide
echo ""
echo "To use this cluster:"
echo "  export KUBECONFIG=$(pwd)/configs/kubeconfig"
echo "  kubectl get nodes"
echo ""
SCRIPT

chmod +x scripts/init-cluster.sh
```

## Step 8: Deploy the Cluster

```bash
# Step 1: Deploy VMs
./scripts/deploy-cluster.sh

# Step 2: Initialize Kubernetes
./scripts/init-cluster.sh

# Set kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

# Verify cluster (should show 6 nodes)
kubectl get nodes -o wide

# Check system pods
kubectl get pods -A
```

## Step 9: Install MetalLB

```bash
# Install MetalLB
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

# Wait for ready
kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s

# Configure IP pool
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.64.200-192.168.64.220
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: production-advertisement
  namespace: metallb-system
spec:
  ipAddressPools:
  - production-pool
EOF

echo "✓ MetalLB installed"
```

## Step 10: Install Ingress NGINX

```bash
# Install ingress-nginx
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/cloud/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Get LoadBalancer IP
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

## Step 11: Install Metrics Server

```bash
# Install metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch for insecure TLS (development only)
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'

# Wait for ready
kubectl wait --for=condition=ready pod -l k8s-app=metrics-server -n kube-system --timeout=120s

# Test
kubectl top nodes
kubectl top pods -A
```

## Step 12: Setup Automated Backups

```bash
cat > scripts/backup-cluster.sh <<'BACKUPSCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="$(pwd)/backups"
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"

echo "=== Backing up Kubernetes cluster ==="

# Backup etcd from first control plane
echo "Creating etcd snapshot..."
multipass exec k8s-control-1 -- sudo bash <<'ETCDEOF'
ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
ETCDEOF

# Copy snapshot
multipass transfer k8s-control-1:/tmp/etcd-snapshot.db "$BACKUP_DIR/etcd-$DATE.db"

# Backup certificates
multipass exec k8s-control-1 -- sudo tar -czf /tmp/k8s-certs.tar.gz -C /etc/kubernetes pki/
multipass transfer k8s-control-1:/tmp/k8s-certs.tar.gz "$BACKUP_DIR/k8s-certs-$DATE.tar.gz"

# Backup cluster resources
kubectl get all --all-namespaces -o yaml > "$BACKUP_DIR/cluster-resources-$DATE.yaml"

# Cleanup old backups (keep 14 days)
find "$BACKUP_DIR" -name "etcd-*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "k8s-certs-*.tar.gz" -mtime +14 -delete
find "$BACKUP_DIR" -name "cluster-resources-*.yaml" -mtime +14 -delete

echo ""
echo "✓ Backup complete: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
BACKUPSCRIPT

chmod +x scripts/backup-cluster.sh

# Test backup
./scripts/backup-cluster.sh
```

## Step 13: Test High Availability

```bash
# Monitor cluster
watch -n 1 kubectl get nodes

# In another terminal, stop a control plane
multipass stop k8s-control-2

# Cluster still works (2/3 etcd quorum)
kubectl get pods -A

# Check HAProxy stats
curl -u admin:KubeadmProd2024 http://192.168.64.100:8404/stats

# Restart control plane
multipass start k8s-control-2

# Wait for node to rejoin
sleep 120
kubectl get nodes
```

## Step 14: Deploy Production Application

```bash
# Create production namespace
kubectl create namespace production

# Deploy highly available application
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: production
spec:
  replicas: 6
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: webapp
              topologyKey: kubernetes.io/hostname
      containers:
      - name: webapp
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
---
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: production
spec:
  type: LoadBalancer
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 80
EOF

# Wait for deployment
kubectl wait --for=condition=available deployment/webapp -n production --timeout=120s

# Get LoadBalancer IP
kubectl get svc webapp -n production
```

## Cleanup

```bash
# Delete all VMs
multipass delete k8s-lb k8s-control-{1,2,3} k8s-worker-{1,2,3}
multipass purge

# Clean configs
rm -rf configs/kubeconfig
```

## Summary

You now have:
- ✅ Production HA Kubernetes cluster with kubeadm
- ✅ 3-node stacked etcd for resilience
- ✅ HAProxy load balancer with health checks
- ✅ Calico CNI with Network Policy support
- ✅ MetalLB for LoadBalancer services
- ✅ Ingress NGINX controller
- ✅ Metrics Server for resource monitoring
- ✅ Automated etcd backup solution
- ✅ Fast deployment (~10-12 minutes)
- ✅ Perfect for CKA/CKS preparation!

Kubeadm + Multipass = Official + Fast + Production-Ready!

## Next Steps

1. **Configure RBAC**: Fine-grained access control
2. **Setup GitOps**: Install ArgoCD or Flux
3. **Implement NetworkPolicies**: Secure pod communication
4. **Add logging stack**: Deploy EFK or Loki
5. **Practice CKA/CKS**: Use for certification prep

## Additional Resources

- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [kubeadm HA Setup](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)
- [CKA Exam Curriculum](https://github.com/cncf/curriculum)
- [Kubernetes Best Practices](https://kubernetes.io/docs/setup/best-practices/)
