# KubeAdm Production Deployment with Vagrant - High Availability Setup

## Overview

This guide demonstrates deploying a highly available Kubernetes cluster using kubeadm with Vagrant. This setup follows official Kubernetes HA architecture with stacked control plane nodes and provides the most authentic production-like environment for learning and CKA/CKS certification preparation.

## What You'll Build

A production-grade HA Kubernetes cluster with:
- 3 control plane nodes (stacked etcd topology)
- 3 worker nodes
- HAProxy load balancer for API HA
- Calico CNI with Network Policies
- MetalLB for LoadBalancer services
- Persistent storage with NFS
- Monitoring with Prometheus
- Full RBAC configuration
- Certificate management

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    Host Machine (Vagrant)                         │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  HAProxy Load Balancer (192.168.56.100)                    │  │
│  │  - Frontend: 0.0.0.0:6443 (Kubernetes API)                 │  │
│  │  - Backend: control-{1,2,3}:6443                           │  │
│  │  - Health checks: /healthz endpoint                        │  │
│  │  - Statistics dashboard: :8404                             │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ k8s-control-1      │  │ k8s-control-2  │  │ k8s-control-3   │ │
│  │ 192.168.56.101     │  │ 192.168.56.102 │  │ 192.168.56.103  │ │
│  │                    │  │                │  │                 │ │
│  │ Control Plane:     │  │ Control Plane  │  │ Control Plane   │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ kube-apiserver │ │  │ │ apiserver  │ │  │ │ apiserver   ││ │
│  │ │ etcd (stacked) │ │  │ │ etcd       │ │  │ │ etcd        ││ │
│  │ │ kube-scheduler │ │  │ │ scheduler  │ │  │ │ scheduler   ││ │
│  │ │ kube-ctrl-mgr  │ │  │ │ ctrl-mgr   │ │  │ │ ctrl-mgr    ││ │
│  │ │ kubelet        │ │  │ │ kubelet    │ │  │ │ kubelet     ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 4GB | CPU: 2  │  │ RAM: 4GB       │  │ RAM: 4GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │ k8s-worker-1│    │ k8s-worker-2│    │ k8s-worker-3│         ││
│  │ .56.111     │    │ .56.112     │    │ .56.113     │         ││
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
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  NFS Server (192.168.56.120) - Optional                    │  │
│  │  - Shared storage for PersistentVolumes                    │  │
│  │  - Export: /srv/nfs/k8s                                    │  │
│  │  RAM: 2GB | CPU: 1                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                    │
│  Total: 8 VMs, 27GB RAM, 15 CPUs                                 │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 28GB RAM available
- 16 CPU cores
- 150GB disk space
- Ubuntu 20.04/22.04

**Recommended:**
- 32GB+ RAM
- 20+ CPU cores
- 200GB+ SSD storage
- Ubuntu 22.04 LTS

### Required Software

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install VirtualBox
sudo apt install -y virtualbox virtualbox-ext-pack

# Install Vagrant
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install -y vagrant

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Install helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
vboxmanage --version
vagrant --version
kubectl version --client
helm version
```

## Step 1: Create Project Structure

```bash
# Create project directory
mkdir -p ~/kubeadm-vagrant-prod
cd ~/kubeadm-vagrant-prod

# Create directories
mkdir -p {shared,configs,scripts,backups,certs}
```

## Step 2: Create HAProxy Configuration

```bash
cat > configs/haproxy.cfg <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    maxconn 4096

defaults
    log     global
    mode    tcp
    option  tcplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000
    timeout tunnel  1h
    retries 3

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm Kubernetes\ HA\ Statistics
    stats auth admin:ProductionPass123
    stats admin if TRUE

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend k8s-api-backend

backend k8s-api-backend
    mode tcp
    balance roundrobin
    option tcp-check
    option log-health-checks
    # Health check: GET /healthz
    tcp-check connect
    tcp-check send GET\ /healthz\ HTTP/1.1\r\nHost:\ kubernetes\r\n\r\n
    tcp-check expect string ok
    server k8s-control-1 192.168.56.101:6443 check inter 2000 fall 3 rise 2
    server k8s-control-2 192.168.56.102:6443 check inter 2000 fall 3 rise 2
    server k8s-control-3 192.168.56.103:6443 check inter 2000 fall 3 rise 2
EOF
```

## Step 3: Create Common Provisioning Script

```bash
cat > scripts/common-setup.sh <<'EOF'
#!/bin/bash
set -e

echo "=== System Setup ==="
apt-get update
apt-get upgrade -y

# Install required packages
apt-get install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg \
  lsb-release \
  vim \
  htop \
  net-tools \
  socat \
  ebtables \
  ethtool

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

chmod +x scripts/common-setup.sh
```

## Step 4: Create Vagrantfile

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

# Kubernetes HA Production Cluster with kubeadm
# 1 HAProxy + 3 Control Planes + 3 Workers + 1 NFS (optional)

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.synced_folder "./shared", "/vagrant/shared"
  
  # HAProxy Load Balancer
  config.vm.define "lb" do |lb|
    lb.vm.hostname = "k8s-lb"
    lb.vm.network "private_network", ip: "192.168.56.100"
    
    lb.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-lb"
      vb.memory = "1024"
      vb.cpus = 1
    end
    
    lb.vm.provision "file", source: "./configs/haproxy.cfg", destination: "/tmp/haproxy.cfg"
    
    lb.vm.provision "shell", inline: <<-SHELL
      set -e
      apt-get update
      apt-get install -y haproxy
      
      cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
      systemctl restart haproxy
      systemctl enable haproxy
      
      echo "=== HAProxy Ready ==="
      echo "Stats: http://192.168.56.100:8404/stats"
      echo "User: admin, Pass: ProductionPass123"
    SHELL
  end
  
  # Control Plane Nodes
  (1..3).each do |i|
    config.vm.define "k8s-control-#{i}" do |control|
      control.vm.hostname = "k8s-control-#{i}"
      control.vm.network "private_network", ip: "192.168.56.#{100+i}"
      
      control.vm.provider "virtualbox" do |vb|
        vb.name = "k8s-control-#{i}"
        vb.memory = "4096"
        vb.cpus = 2
      end
      
      control.vm.provision "shell", path: "scripts/common-setup.sh"
      
      control.vm.provision "shell", inline: <<-SHELL
        set -e
        
        if [ #{i} -eq 1 ]; then
          echo "=== Initializing first control plane ==="
          
          # Create kubeadm config
          cat > /tmp/kubeadm-config.yaml <<CONFIG
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "192.168.56.100:6443"
networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/12
apiServer:
  certSANs:
  - "192.168.56.100"
  - "192.168.56.101"
  - "k8s-lb"
  - "k8s-control-1"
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
  name: k8s-control-1
  kubeletExtraArgs:
    cgroup-driver: systemd
CONFIG
          
          # Create audit log directory
          mkdir -p /var/log/kubernetes
          
          # Initialize cluster
          kubeadm init --config /tmp/kubeadm-config.yaml --upload-certs
          
          # Setup kubeconfig for root
          mkdir -p /root/.kube
          cp /etc/kubernetes/admin.conf /root/.kube/config
          
          # Setup kubeconfig for vagrant user
          mkdir -p /home/vagrant/.kube
          cp /etc/kubernetes/admin.conf /home/vagrant/.kube/config
          chown -R vagrant:vagrant /home/vagrant/.kube
          
          # Save kubeconfig for host
          cp /etc/kubernetes/admin.conf /vagrant/shared/kubeconfig
          sed -i 's/192.168.56.101/192.168.56.100/g' /vagrant/shared/kubeconfig
          
          # Generate join commands
          kubeadm token create --print-join-command > /vagrant/shared/worker-join.sh
          
          # Generate control plane join command
          CERT_KEY=$(kubeadm init phase upload-certs --upload-certs 2>/dev/null | tail -1)
          kubeadm token create --print-join-command --certificate-key "$CERT_KEY" > /vagrant/shared/control-join.sh
          
          # Install Calico CNI
          kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/calico.yaml
          
          # Wait for Calico
          kubectl wait --for=condition=ready --all pods -n kube-system --timeout=300s
          
          # Setup bash completion
          echo 'source <(kubectl completion bash)' >> /home/vagrant/.bashrc
          echo 'alias k=kubectl' >> /home/vagrant/.bashrc
          
          echo "=== First control plane ready ==="
          kubectl get nodes
          
        else
          echo "=== Waiting for first control plane ==="
          until [ -f /vagrant/shared/control-join.sh ]; do
            sleep 2
          done
          
          echo "=== Joining as control plane ==="
          bash /vagrant/shared/control-join.sh
          
          # Setup kubeconfig
          mkdir -p /home/vagrant/.kube
          cp /etc/kubernetes/admin.conf /home/vagrant/.kube/config
          chown -R vagrant:vagrant /home/vagrant/.kube
          
          echo "=== Control plane #{i} joined ==="
        fi
      SHELL
    end
  end
  
  # Worker Nodes
  (1..3).each do |i|
    config.vm.define "k8s-worker-#{i}" do |worker|
      worker.vm.hostname = "k8s-worker-#{i}"
      worker.vm.network "private_network", ip: "192.168.56.#{110+i}"
      
      worker.vm.provider "virtualbox" do |vb|
        vb.name = "k8s-worker-#{i}"
        vb.memory = "3072"
        vb.cpus = 2
      end
      
      worker.vm.provision "shell", path: "scripts/common-setup.sh"
      
      worker.vm.provision "shell", inline: <<-SHELL
        set -e
        
        echo "=== Waiting for join command ==="
        until [ -f /vagrant/shared/worker-join.sh ]; do
          sleep 2
        done
        
        echo "=== Joining cluster as worker ==="
        bash /vagrant/shared/worker-join.sh
        
        echo "=== Worker #{i} joined cluster ==="
      SHELL
    end
  end
  
  # NFS Server (Optional - for shared storage)
  config.vm.define "nfs", autostart: false do |nfs|
    nfs.vm.hostname = "k8s-nfs"
    nfs.vm.network "private_network", ip: "192.168.56.120"
    
    nfs.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-nfs"
      vb.memory = "2048"
      vb.cpus = 1
    end
    
    nfs.vm.provision "shell", inline: <<-SHELL
      set -e
      apt-get update
      apt-get install -y nfs-kernel-server
      
      # Create NFS export directory
      mkdir -p /srv/nfs/k8s
      chown nobody:nogroup /srv/nfs/k8s
      chmod 777 /srv/nfs/k8s
      
      # Configure NFS export
      echo "/srv/nfs/k8s 192.168.56.0/24(rw,sync,no_subtree_check,no_root_squash)" >> /etc/exports
      
      # Export and start NFS
      exportfs -a
      systemctl restart nfs-kernel-server
      systemctl enable nfs-kernel-server
      
      echo "=== NFS Server ready ==="
      showmount -e localhost
    SHELL
  end
end
EOF
```

## Step 5: Deploy the Cluster

```bash
# Start all VMs (takes 15-20 minutes)
vagrant up

# This will:
# 1. Create HAProxy (2 min)
# 2. Setup k8s-control-1 and initialize cluster (5 min)
# 3. Join k8s-control-2 and k8s-control-3 (3 min each)
# 4. Join workers (2 min each)

# Optional: Start NFS server
# vagrant up nfs

# Monitor progress
watch -n 1 'vagrant status'
```

## Step 6: Verify HA Cluster

```bash
# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Check all nodes (should show 6 nodes)
kubectl get nodes -o wide

# Expected output:
# NAME            STATUS   ROLES           AGE   VERSION
# k8s-control-1   Ready    control-plane   8m    v1.29.0
# k8s-control-2   Ready    control-plane   6m    v1.29.0
# k8s-control-3   Ready    control-plane   4m    v1.29.0
# k8s-worker-1    Ready    <none>          3m    v1.29.0
# k8s-worker-2    Ready    <none>          3m    v1.29.0
# k8s-worker-3    Ready    <none>          3m    v1.29.0

# Check system pods
kubectl get pods -A

# Verify etcd cluster
vagrant ssh k8s-control-1 -c "sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list -w table"

# Check HAProxy stats
curl -u admin:ProductionPass123 http://192.168.56.100:8404/stats
# Or visit in browser
```

## Step 7: Install Additional Components

### Install MetalLB for LoadBalancer Services

```bash
# Install MetalLB
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

# Wait for ready
kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s

# Configure IP address pool
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production-pool
  namespace: metallb-system
spec:
  addresses:
  - 192.168.56.200-192.168.56.220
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

# Test with LoadBalancer service
kubectl create deployment nginx --image=nginx:alpine
kubectl expose deployment nginx --port=80 --type=LoadBalancer

# Wait and get LoadBalancer IP
kubectl get svc nginx -w
```

### Install Ingress Controller

```bash
# Install nginx ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/baremetal/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Patch to use LoadBalancer (MetalLB will assign IP)
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{"spec": {"type": "LoadBalancer"}}'

# Get ingress IP
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

### Install NFS Provisioner (if NFS server running)

```bash
# Install NFS CSI driver
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update

helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs \
  --namespace kube-system \
  --set kubeletDir=/var/lib/kubelet

# Create StorageClass
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nfs-csi
provisioner: nfs.csi.k8s.io
parameters:
  server: 192.168.56.120
  share: /srv/nfs/k8s
reclaimPolicy: Delete
volumeBindingMode: Immediate
mountOptions:
  - nfsvers=4.1
EOF

# Test NFS storage
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-nfs-pvc
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: nfs-csi
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: test-nfs-pod
spec:
  containers:
  - name: test
    image: busybox
    command: ["sh", "-c", "echo 'NFS Storage Works!' > /data/test.txt && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: test-nfs-pvc
EOF

# Verify
kubectl wait --for=condition=ready pod/test-nfs-pod --timeout=60s
kubectl exec test-nfs-pod -- cat /data/test.txt
```

## Step 8: Test High Availability

### Test API Server Failover

```bash
# Keep watching cluster
watch -n 1 kubectl get nodes

# In another terminal, stop first control plane
vagrant halt k8s-control-1

# kubectl should still work through HAProxy!
kubectl get nodes
kubectl get pods -A

# Check which backend is responding
vagrant ssh lb -c "echo 'show stat' | sudo socat stdio /run/haproxy/admin.sock | grep k8s-api-backend"

# Restart control plane
vagrant up k8s-control-1

# Verify it rejoins
kubectl get nodes
```

### Test etcd Quorum

```bash
# Stop one control plane (etcd still has quorum: 2/3)
vagrant halt k8s-control-2

# Cluster still works
kubectl get nodes
kubectl create deployment test --image=nginx:alpine

# Stop another (no quorum: 1/3)
vagrant halt k8s-control-3

# Now cluster is unavailable
# kubectl get nodes  # Will hang

# Restore quorum
vagrant up k8s-control-2
vagrant up k8s-control-3

# Wait for recovery
sleep 120
kubectl get nodes
```

## Step 9: Deploy Production Application

```bash
# Create production namespace
kubectl create namespace production

# Deploy application with anti-affinity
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
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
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
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: production
spec:
  ingressClassName: nginx
  rules:
  - host: webapp.production.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp
            port:
              number: 80
EOF

# Wait for deployment
kubectl wait --for=condition=available deployment/webapp -n production --timeout=120s

# Check pod distribution (should be spread across workers)
kubectl get pods -n production -o wide

# Get LoadBalancer IP
kubectl get svc webapp -n production

# Test access
WEBAPP_IP=$(kubectl get svc webapp -n production -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl http://$WEBAPP_IP
```

## Step 10: Setup Automated Backups

```bash
# Create backup script
cat > scripts/backup-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="/vagrant/shared/backups"
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"

# Backup etcd from first control plane
vagrant ssh k8s-control-1 <<'EOF'
BACKUP_FILE="/tmp/etcd-backup-$(date +%Y%m%d-%H%M%S).db"

sudo ETCDCTL_API=3 etcdctl snapshot save "$BACKUP_FILE" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

sudo cp "$BACKUP_FILE" /vagrant/shared/backups/
sudo rm "$BACKUP_FILE"
EOF

# Backup certificates
vagrant ssh k8s-control-1 <<EOF
sudo tar -czf /vagrant/shared/backups/k8s-certs-$DATE.tar.gz \
  -C /etc/kubernetes pki/
EOF

# Backup cluster resources
kubectl get all --all-namespaces -o yaml > "$BACKUP_DIR/cluster-resources-$DATE.yaml"

# Keep only last 14 days
find "$BACKUP_DIR" -name "etcd-backup-*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "k8s-certs-*.tar.gz" -mtime +14 -delete
find "$BACKUP_DIR" -name "cluster-resources-*.yaml" -mtime +14 -delete

echo "Backup completed: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
SCRIPT

chmod +x scripts/backup-cluster.sh

# Test backup
./scripts/backup-cluster.sh

# Check backups
ls -lh shared/backups/
```

## Step 11: Install Monitoring

```bash
# Install kube-prometheus-stack
kubectl create namespace monitoring

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

cat > configs/prometheus-values.yaml <<EOF
prometheus:
  prometheusSpec:
    retention: 15d
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 20Gi

grafana:
  adminPassword: admin123
  service:
    type: LoadBalancer
  persistence:
    enabled: true
    size: 10Gi

alertmanager:
  enabled: true
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f configs/prometheus-values.yaml

# Wait for pods
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Get Grafana IP
kubectl get svc -n monitoring prometheus-grafana
# Access with admin/admin123
```

## Production Operations

### Rolling Upgrade

```bash
# Upgrade control planes
for i in 1 2 3; do
  echo "Upgrading k8s-control-$i"
  
  # Drain node (except first, which hosts system pods)
  if [ $i -ne 1 ]; then
    kubectl drain k8s-control-$i --ignore-daemonsets --delete-emptydir-data
  fi
  
  vagrant ssh k8s-control-$i <<'SSHEOF'
    # Upgrade kubeadm
    sudo apt-mark unhold kubeadm
    sudo apt-get update && sudo apt-get install -y kubeadm=1.29.1-1.1
    sudo apt-mark hold kubeadm
    
    # Upgrade control plane
    if [ $(hostname) == "k8s-control-1" ]; then
      sudo kubeadm upgrade apply v1.29.1 -y
    else
      sudo kubeadm upgrade node
    fi
    
    # Upgrade kubelet and kubectl
    sudo apt-mark unhold kubelet kubectl
    sudo apt-get install -y kubelet=1.29.1-1.1 kubectl=1.29.1-1.1
    sudo apt-mark hold kubelet kubectl
    
    sudo systemctl daemon-reload
    sudo systemctl restart kubelet
SSHEOF
  
  if [ $i -ne 1 ]; then
    kubectl uncordon k8s-control-$i
  fi
  
  kubectl wait --for=condition=ready node/k8s-control-$i --timeout=300s
  sleep 30
done

# Upgrade workers
for i in 1 2 3; do
  echo "Upgrading k8s-worker-$i"
  
  kubectl drain k8s-worker-$i --ignore-daemonsets --delete-emptydir-data
  
  vagrant ssh k8s-worker-$i <<'SSHEOF'
    sudo apt-mark unhold kubeadm kubelet kubectl
    sudo apt-get update && sudo apt-get install -y kubeadm=1.29.1-1.1 kubelet=1.29.1-1.1 kubectl=1.29.1-1.1
    sudo apt-mark hold kubeadm kubelet kubectl
    
    sudo kubeadm upgrade node
    sudo systemctl daemon-reload
    sudo systemctl restart kubelet
SSHEOF
  
  kubectl uncordon k8s-worker-$i
  kubectl wait --for=condition=ready node/k8s-worker-$i --timeout=300s
  sleep 30
done

# Verify upgrade
kubectl get nodes -o wide
```

### Certificate Renewal

```bash
# Check certificate expiration
vagrant ssh k8s-control-1 -c "sudo kubeadm certs check-expiration"

# Renew certificates on all control planes
for i in 1 2 3; do
  vagrant ssh k8s-control-$i -c "sudo kubeadm certs renew all"
done

# Restart control plane components
for i in 1 2 3; do
  vagrant ssh k8s-control-$i -c "sudo systemctl restart kubelet"
done

# Update kubeconfig
vagrant ssh k8s-control-1 -c "sudo cat /etc/kubernetes/admin.conf" > shared/kubeconfig
sed -i 's/192.168.56.101/192.168.56.100/g' shared/kubeconfig
```

## Cleanup

```bash
# Destroy entire cluster
vagrant destroy -f

# Clean backups
rm -rf shared/backups/* shared/kubeconfig shared/*-join.sh
```

## Summary

You now have:
- ✅ Production HA Kubernetes cluster
- ✅ 3-node stacked etcd for resilience
- ✅ HAProxy load balancer with health checks
- ✅ Calico CNI with Network Policies
- ✅ MetalLB for LoadBalancer services
- ✅ Nginx Ingress Controller
- ✅ Optional NFS shared storage
- ✅ Prometheus + Grafana monitoring
- ✅ Automated backup solution
- ✅ Rolling upgrade procedures
- ✅ Certificate management
- ✅ Perfect for CKA/CKS prep!

kubeadm HA = Production-Ready + Full Control!

## Next Steps

1. **Configure RBAC**: Fine-grained access control
2. **Setup GitOps**: Install ArgoCD or Flux
3. **Implement NetworkPolicies**: Secure pod communication
4. **Add logging stack**: EFK or Loki
5. **Practice disaster recovery**: Test backup/restore

## Additional Resources

- [kubeadm HA Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)
- [etcd Best Practices](https://etcd.io/docs/latest/op-guide/)
- [CKA Exam Curriculum](https://github.com/cncf/curriculum)
- [Production Best Practices](https://kubernetes.io/docs/setup/best-practices/)
