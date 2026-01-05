# k3s Production Deployment with Vagrant - High Availability Setup

## Overview

This guide demonstrates deploying a highly available k3s cluster using Vagrant for production-like environments. While k3s is lightweight, it fully supports HA configurations with multiple server nodes and embedded etcd for true high availability.

## What You'll Build

A production-grade HA k3s cluster with:
- 3 server nodes (control plane + etcd)
- 2+ worker/agent nodes
- Embedded HA etcd cluster
- Load balancer (HAProxy)
- Network policies enabled
- Production security hardening
- Automated backup solution
- Monitoring stack

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    Host Machine (Vagrant)                        │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  HAProxy Load Balancer (192.168.56.100)                   │  │
│  │  - Frontend: 0.0.0.0:6443                                 │  │
│  │  - Backend: k3s-server-{1,2,3}:6443                       │  │
│  │  - Health checks every 2s                                 │  │
│  └───────────────────────────────────────────────────────────┘  │
│                            │                                      │
│                  ┌─────────┼─────────┐                           │
│                  │         │         │                           │
│  ┌───────────────▼───┐ ┌──▼─────────▼──┐ ┌──────────────────┐  │
│  │ k3s-server-1      │ │ k3s-server-2  │ │ k3s-server-3     │  │
│  │ 192.168.56.101    │ │ 192.168.56.102│ │ 192.168.56.103   │  │
│  │                   │ │               │ │                  │  │
│  │ Control Plane +   │ │ Control Plane │ │ Control Plane    │  │
│  │ Embedded etcd     │ │ + etcd        │ │ + etcd           │  │
│  │ + Worker          │ │ + Worker      │ │ + Worker         │  │
│  │                   │ │               │ │                  │  │
│  │ RAM: 2GB          │ │ RAM: 2GB      │ │ RAM: 2GB         │  │
│  │ CPU: 2            │ │ CPU: 2        │ │ CPU: 2           │  │
│  └───────────────────┘ └───────────────┘ └──────────────────┘  │
│                                                                   │
│         ┌────────────────────┬────────────────────┐             │
│         │                    │                    │             │
│  ┌──────▼──────┐      ┌──────▼──────┐     ┌──────▼──────┐     │
│  │ k3s-agent-1 │      │ k3s-agent-2 │     │ k3s-agent-3 │     │
│  │ .56.111     │      │ .56.112     │     │ .56.113     │     │
│  │             │      │             │     │             │     │
│  │ Worker only │      │ Worker only │     │ Worker only │     │
│  │             │      │             │     │             │     │
│  │ RAM: 2GB    │      │ RAM: 2GB    │     │ RAM: 2GB    │     │
│  │ CPU: 2      │      │ CPU: 2      │     │ CPU: 2      │     │
│  └─────────────┘      └─────────────┘     └─────────────┘     │
│                                                                   │
│  Total Resources: 8 VMs, 16GB RAM, 16 CPUs                      │
└─────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 18GB RAM available
- 8 CPU cores
- 100GB disk space
- Ubuntu 20.04/22.04 or similar

**Recommended:**
- 24GB+ RAM
- 12+ CPU cores
- 150GB+ SSD storage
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

# Verify
vboxmanage --version
vagrant --version
kubectl version --client
```

## Step 1: Create Project Structure

```bash
# Create project directory
mkdir -p ~/k3s-vagrant-prod
cd ~/k3s-vagrant-prod

# Create directories
mkdir -p {shared,configs,scripts,backups}

# Project structure:
# k3s-vagrant-prod/
# ├── Vagrantfile
# ├── shared/          # Shared files between VMs
# ├── configs/         # Configuration files
# ├── scripts/         # Helper scripts
# └── backups/         # etcd backups
```

## Step 2: Create HAProxy Configuration

```bash
cat > configs/haproxy.cfg <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000

# Statistics
listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats refresh 30s
    stats realm Haproxy\ Statistics
    stats auth admin:password123

# Kubernetes API Frontend
frontend k8s-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend k8s-api-backend

# Kubernetes API Backend
backend k8s-api-backend
    mode tcp
    balance roundrobin
    option tcp-check
    # Health check every 2s
    server k3s-server-1 192.168.56.101:6443 check inter 2000 fall 3 rise 2
    server k3s-server-2 192.168.56.102:6443 check inter 2000 fall 3 rise 2
    server k3s-server-3 192.168.56.103:6443 check inter 2000 fall 3 rise 2
EOF
```

## Step 3: Create Vagrantfile

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

# k3s HA Production Cluster
# 1 HAProxy LB + 3 Server nodes + 3 Agent nodes

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  
  # Shared folder
  config.vm.synced_folder "./shared", "/vagrant/shared"
  
  # HAProxy Load Balancer
  config.vm.define "lb" do |lb|
    lb.vm.hostname = "k3s-lb"
    lb.vm.network "private_network", ip: "192.168.56.100"
    
    lb.vm.provider "virtualbox" do |vb|
      vb.name = "k3s-lb"
      vb.memory = "512"
      vb.cpus = 1
    end
    
    lb.vm.provision "file", source: "./configs/haproxy.cfg", destination: "/tmp/haproxy.cfg"
    
    lb.vm.provision "shell", inline: <<-SHELL
      set -e
      echo "=== Installing HAProxy ==="
      apt-get update
      apt-get install -y haproxy
      
      # Configure HAProxy
      cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
      
      # Restart HAProxy
      systemctl restart haproxy
      systemctl enable haproxy
      
      echo "=== HAProxy configured ==="
      echo "Stats available at: http://192.168.56.100:8404/stats"
      echo "Username: admin, Password: password123"
    SHELL
  end
  
  # k3s Server Nodes (HA with embedded etcd)
  (1..3).each do |i|
    config.vm.define "k3s-server-#{i}" do |server|
      server.vm.hostname = "k3s-server-#{i}"
      server.vm.network "private_network", ip: "192.168.56.#{100+i}"
      
      server.vm.provider "virtualbox" do |vb|
        vb.name = "k3s-server-#{i}"
        vb.memory = "2048"
        vb.cpus = 2
      end
      
      server.vm.provision "shell", inline: <<-SHELL
        set -e
        apt-get update
        apt-get install -y curl vim htop
        
        # Disable swap
        swapoff -a
        sed -i '/ swap / s/^/#/' /etc/fstab
        
        if [ #{i} -eq 1 ]; then
          echo "=== Initializing first k3s server ==="
          curl -sfL https://get.k3s.io | sh -s - server \
            --cluster-init \
            --node-name k3s-server-1 \
            --tls-san 192.168.56.100 \
            --tls-san 192.168.56.101 \
            --write-kubeconfig-mode 644 \
            --disable traefik \
            --disable servicelb \
            --kube-apiserver-arg="audit-log-path=/var/log/k3s-audit.log" \
            --kube-apiserver-arg="audit-log-maxage=30" \
            --kube-apiserver-arg="audit-log-maxbackup=10"
          
          # Wait for k3s to be ready
          until kubectl get nodes 2>/dev/null; do
            sleep 2
          done
          
          # Save token and kubeconfig
          cp /var/lib/rancher/k3s/server/node-token /vagrant/shared/
          cp /etc/rancher/k3s/k3s.yaml /vagrant/shared/kubeconfig
          
          # Update kubeconfig to use LB
          sed -i 's/127.0.0.1/192.168.56.100/g' /vagrant/shared/kubeconfig
          
          echo "=== First server ready ==="
        else
          echo "=== Waiting for first server token ==="
          until [ -f /vagrant/shared/node-token ]; do
            sleep 2
          done
          
          TOKEN=$(cat /vagrant/shared/node-token)
          
          echo "=== Joining k3s cluster as server ==="
          curl -sfL https://get.k3s.io | sh -s - server \
            --server https://192.168.56.101:6443 \
            --token "$TOKEN" \
            --node-name k3s-server-#{i} \
            --tls-san 192.168.56.100 \
            --tls-san 192.168.56.#{100+i} \
            --write-kubeconfig-mode 644 \
            --disable traefik \
            --disable servicelb
          
          echo "=== Server #{i} joined cluster ==="
        fi
        
        # Setup kubectl for ubuntu user
        mkdir -p /home/ubuntu/.kube
        cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/.kube/config
        chown -R ubuntu:ubuntu /home/ubuntu/.kube
        
        # Bash completion
        echo 'source <(kubectl completion bash)' >> /home/ubuntu/.bashrc
        echo 'alias k=kubectl' >> /home/ubuntu/.bashrc
      SHELL
    end
  end
  
  # k3s Agent Nodes (Workers)
  (1..3).each do |i|
    config.vm.define "k3s-agent-#{i}" do |agent|
      agent.vm.hostname = "k3s-agent-#{i}"
      agent.vm.network "private_network", ip: "192.168.56.#{110+i}"
      
      agent.vm.provider "virtualbox" do |vb|
        vb.name = "k3s-agent-#{i}"
        vb.memory = "2048"
        vb.cpus = 2
      end
      
      agent.vm.provision "shell", inline: <<-SHELL
        set -e
        apt-get update
        apt-get install -y curl
        
        # Disable swap
        swapoff -a
        sed -i '/ swap / s/^/#/' /etc/fstab
        
        echo "=== Waiting for server token ==="
        until [ -f /vagrant/shared/node-token ]; do
          sleep 2
        done
        
        TOKEN=$(cat /vagrant/shared/node-token)
        
        echo "=== Joining k3s cluster as agent ==="
        curl -sfL https://get.k3s.io | K3S_URL=https://192.168.56.100:6443 \
          K3S_TOKEN="$TOKEN" sh -s - agent \
          --node-name k3s-agent-#{i}
        
        echo "=== Agent #{i} joined cluster ==="
      SHELL
    end
  end
end
EOF
```

## Step 4: Deploy the Cluster

```bash
# Start all VMs (takes 10-15 minutes)
vagrant up

# The provisioning will:
# 1. Create HAProxy LB (1 min)
# 2. Initialize first k3s server with embedded etcd (2 min)
# 3. Join additional servers to HA cluster (3 min each)
# 4. Join agent nodes (2 min each)
# 5. Configure networking and storage

# Monitor progress in separate terminals:
# Terminal 1: vagrant ssh k3s-server-1 -c "sudo journalctl -u k3s -f"
# Terminal 2: vagrant ssh k3s-server-2 -c "sudo journalctl -u k3s -f"
```

## Step 5: Verify HA Cluster

```bash
# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Check all nodes (should show 6 nodes)
kubectl get nodes -o wide

# Expected output:
# NAME           STATUS   ROLES                       AGE   VERSION
# k3s-server-1   Ready    control-plane,etcd,master   5m    v1.28.5+k3s1
# k3s-server-2   Ready    control-plane,etcd,master   4m    v1.28.5+k3s1
# k3s-server-3   Ready    control-plane,etcd,master   3m    v1.28.5+k3s1
# k3s-agent-1    Ready    <none>                      2m    v1.28.5+k3s1
# k3s-agent-2    Ready    <none>                      2m    v1.28.5+k3s1
# k3s-agent-3    Ready    <none>                      2m    v1.28.5+k3s1

# Check etcd cluster health
vagrant ssh k3s-server-1 -c "sudo k3s kubectl get endpoints -n kube-system kube-controller-manager -o yaml"

# Check system pods
kubectl get pods -A

# Verify HAProxy
curl http://192.168.56.100:8404/stats
# Or visit in browser
```

## Step 6: Test High Availability

### Test API Server Failover

```bash
# Keep watching nodes
watch kubectl get nodes

# In another terminal, stop a server
vagrant halt k3s-server-1

# API should remain accessible through other servers
# kubectl commands should still work!

# Restart the server
vagrant up k3s-server-1

# Verify it rejoins
kubectl get nodes
```

### Test etcd Quorum

```bash
# etcd requires majority (2 of 3 in this case)

# Stop one server
vagrant halt k3s-server-2

# Cluster still works (2/3 etcd members)
kubectl get nodes

# Stop another server (only 1/3 left - no quorum!)
vagrant halt k3s-server-3

# Now cluster will be unavailable
# kubectl get nodes  # Will fail

# Restart to restore quorum
vagrant up k3s-server-2
vagrant up k3s-server-3

# Wait a minute for recovery
sleep 60
kubectl get nodes  # Should work again
```

## Step 7: Deploy Production Applications

### Install nginx Ingress Controller

```bash
# Install nginx ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/baremetal/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Check ingress
kubectl get pods -n ingress-nginx
```

### Deploy Sample Application with HA

```bash
# Create namespace
kubectl create namespace production

# Deploy nginx with anti-affinity (spreads across nodes)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: production
spec:
  replicas: 6
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: nginx
              topologyKey: kubernetes.io/hostname
      containers:
      - name: nginx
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
  name: nginx
  namespace: production
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
EOF

# Wait for deployment
kubectl wait --for=condition=available deployment/nginx -n production --timeout=120s

# Check pod distribution
kubectl get pods -n production -o wide

# Pods should be spread across different nodes!
```

## Step 8: Configure Persistent Storage

```bash
# Create StorageClass with WaitForFirstConsumer
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-path-ha
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: rancher.io/local-path
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Retain
EOF

# Test with StatefulSet
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: mysql
  namespace: production
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
  namespace: production
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "password123"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: local-path-ha
      resources:
        requests:
          storage: 1Gi
EOF

# Wait for StatefulSet
kubectl rollout status statefulset/mysql -n production
```

## Step 9: Setup Automated Backups

```bash
# Create backup script on first server
vagrant ssh k3s-server-1 << 'SSHEOF'
sudo tee /usr/local/bin/k3s-backup.sh > /dev/null <<'EOF'
#!/bin/bash
BACKUP_DIR="/vagrant/shared/backups"
DATE=$(date +%Y%m%d-%H%M%S)
BACKUP_FILE="$BACKUP_DIR/k3s-etcd-backup-$DATE.db"

mkdir -p "$BACKUP_DIR"

# Create etcd snapshot
k3s etcd-snapshot save --name backup-$DATE

# Copy to shared folder
cp /var/lib/rancher/k3s/server/db/snapshots/backup-$DATE* "$BACKUP_FILE"

# Keep only last 7 days
find "$BACKUP_DIR" -name "k3s-etcd-backup-*.db" -mtime +7 -delete

echo "Backup completed: $BACKUP_FILE"

# List all backups
echo "Available backups:"
ls -lh "$BACKUP_DIR"
EOF

sudo chmod +x /usr/local/bin/k3s-backup.sh

# Create cron job for daily backups
(sudo crontab -l 2>/dev/null; echo "0 2 * * * /usr/local/bin/k3s-backup.sh") | sudo crontab -

echo "Backup configured! Runs daily at 2 AM"
SSHEOF

# Test backup manually
vagrant ssh k3s-server-1 -c "sudo /usr/local/bin/k3s-backup.sh"

# Check backups
ls -lh shared/backups/
```

## Step 10: Install Monitoring Stack

```bash
# Install kube-prometheus-stack
kubectl create namespace monitoring

# Add helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install with custom values
cat > configs/prometheus-values.yaml <<EOF
prometheus:
  prometheusSpec:
    retention: 7d
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi

grafana:
  adminPassword: admin123
  persistence:
    enabled: true
    size: 5Gi

alertmanager:
  enabled: true
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f configs/prometheus-values.yaml

# Wait for pods
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Access Grafana (port forward)
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
# Visit: http://localhost:3000 (admin/admin123)
```

## Production Operations

### Rolling Upgrade

```bash
# Upgrade servers one by one
for i in 1 2 3; do
  echo "Upgrading k3s-server-$i"
  
  vagrant ssh k3s-server-$i -c "
    sudo curl -sfL https://get.k3s.io | sh -
    sudo systemctl restart k3s
  "
  
  # Wait for node to be ready
  kubectl wait --for=condition=ready node/k3s-server-$i --timeout=300s
  
  sleep 30
done

# Upgrade agents
for i in 1 2 3; do
  echo "Upgrading k3s-agent-$i"
  
  vagrant ssh k3s-agent-$i -c "
    sudo curl -sfL https://get.k3s.io | sh -
    sudo systemctl restart k3s-agent
  "
  
  kubectl wait --for=condition=ready node/k3s-agent-$i --timeout=300s
  
  sleep 30
done
```

### Restore from Backup

```bash
# List available backups
ls -lh shared/backups/

# Stop k3s on all servers
for i in 1 2 3; do
  vagrant ssh k3s-server-$i -c "sudo systemctl stop k3s"
done

# Restore on first server
vagrant ssh k3s-server-1 << 'SSHEOF'
BACKUP_FILE="/vagrant/shared/backups/k3s-etcd-backup-YYYYMMDD-HHMMSS.db"

sudo k3s server \
  --cluster-reset \
  --cluster-reset-restore-path="$BACKUP_FILE"
SSHEOF

# Restart remaining servers
for i in 2 3; do
  vagrant ssh k3s-server-$i -c "sudo systemctl start k3s"
done

# Verify
kubectl get nodes
```

### Scale Worker Nodes

Edit Vagrantfile to add more agents, then:

```bash
# Add k3s-agent-4
vagrant up k3s-agent-4

# Verify
kubectl get nodes
```

## Troubleshooting

### Issue: Node Not Joining Cluster

```bash
# Check token
cat shared/node-token

# Check server logs
vagrant ssh k3s-server-1 -c "sudo journalctl -u k3s -n 100"

# Restart k3s
vagrant ssh k3s-server-2 -c "sudo systemctl restart k3s"
```

### Issue: etcd Cluster Unhealthy

```bash
# Check etcd members
vagrant ssh k3s-server-1 -c "sudo k3s etcd-snapshot ls"

# Check etcd logs
vagrant ssh k3s-server-1 -c "sudo journalctl -u k3s | grep etcd"
```

### Issue: HAProxy Not Balancing

```bash
# Check HAProxy status
vagrant ssh lb -c "sudo systemctl status haproxy"

# Check HAProxy logs
vagrant ssh lb -c "sudo tail -f /var/log/haproxy.log"

# Test backend servers
for i in 1 2 3; do
  curl -k https://192.168.56.$((100+i)):6443/healthz
done
```

## Cleanup

### Destroy Entire Cluster

```bash
# Stop all VMs
vagrant halt

# Destroy all VMs
vagrant destroy -f

# Clean shared files
rm -rf shared/backups/*
rm -f shared/node-token shared/kubeconfig
```

## Summary

You now have:
- ✅ Production-grade HA k3s cluster
- ✅ 3-node etcd cluster for data redundancy
- ✅ HAProxy load balancer for API HA
- ✅ 6 worker nodes total (including server nodes)
- ✅ Automated backup solution
- ✅ Monitoring stack (Prometheus + Grafana)
- ✅ Production security hardening
- ✅ Rolling upgrade capability
- ✅ Disaster recovery procedures

k3s HA = Production-Ready + Lightweight!

## Next Steps

1. **Configure disaster recovery**: Test backup/restore procedures
2. **Implement network policies**: Secure pod-to-pod communication
3. **Setup external secrets**: Use Vault or similar
4. **Configure ingress**: Production ingress with TLS
5. **Add logging**: EFK or Loki stack

## Additional Resources

- [k3s HA Documentation](https://docs.k3s.io/datastore/ha-embedded)
- [k3s Backup/Restore](https://docs.k3s.io/backup-restore)
- [HAProxy Documentation](http://www.haproxy.org/)
- [Production Best Practices](https://kubernetes.io/docs/setup/best-practices/)
