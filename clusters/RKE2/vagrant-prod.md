# RKE2 Production Deployment with Vagrant - High Availability Setup

## Overview

This guide demonstrates deploying a highly available RKE2 cluster using Vagrant for production-like environments. RKE2 provides enterprise-grade security with CIS hardening, FIPS 140-2 compliance readiness, and full HA support with embedded etcd.

## What You'll Build

A production-grade secure HA RKE2 cluster with:
- 3 server nodes (control plane + embedded etcd)
- 3+ agent nodes (dedicated workers)
- HAProxy load balancer for API HA
- CIS hardening profile enabled
- Secrets encryption at rest
- Network policies enforced
- Automated backups
- Pod Security Standards
- Audit logging

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    Host Machine (Vagrant)                         │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  HAProxy Load Balancer (192.168.56.100)                    │  │
│  │  - Frontend: 0.0.0.0:6443 (Kubernetes API)                 │  │
│  │  - Frontend: 0.0.0.0:9345 (RKE2 Supervisor)                │  │
│  │  - Backend: rke2-server-{1,2,3}:6443                       │  │
│  │  - Backend: rke2-server-{1,2,3}:9345                       │  │
│  │  - Health checks + statistics dashboard                    │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ rke2-server-1      │  │ rke2-server-2  │  │ rke2-server-3   │ │
│  │ 192.168.56.101     │  │ 192.168.56.102 │  │ 192.168.56.103  │ │
│  │                    │  │                │  │                 │ │
│  │ Control Plane:     │  │ Control Plane  │  │ Control Plane   │ │
│  │ - kube-apiserver   │  │ - kube-apiserver│ │ - kube-apiserver│ │
│  │ - kube-scheduler   │  │ - kube-scheduler│ │ - kube-scheduler│ │
│  │ - kube-controller  │  │ - kube-controller│ │ - kube-controller│ │
│  │ - embedded etcd    │  │ - embedded etcd │ │ - embedded etcd │ │
│  │                    │  │                │  │                 │ │
│  │ CIS Profile: 1.23  │  │ CIS Profile    │  │ CIS Profile     │ │
│  │ Secrets Encrypted  │  │ Secrets Enc.   │  │ Secrets Enc.    │ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 3GB | CPU: 2  │  │ RAM: 3GB       │  │ RAM: 3GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │rke2-agent-1 │    │rke2-agent-2 │    │rke2-agent-3 │         ││
│  │ .56.111     │    │ .56.112     │    │ .56.113     │         ││
│  │             │    │             │    │             │         ││
│  │ Workers only│    │ Workers only│    │ Workers only│         ││
│  │ + kubelet   │    │ + kubelet   │    │ + kubelet   │         ││
│  │ + containerd│    │ + containerd│    │ + containerd│         ││
│  │ + Canal CNI │    │ + Canal CNI │    │ + Canal CNI │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 3GB    │    │ RAM: 3GB    │    │ RAM: 3GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 21GB RAM, 14 CPUs                                 │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 24GB RAM available
- 8 CPU cores
- 120GB disk space
- Ubuntu 20.04/22.04

**Recommended:**
- 32GB+ RAM
- 16+ CPU cores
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

# Verify
vboxmanage --version
vagrant --version
kubectl version --client
```

## Step 1: Create Project Structure

```bash
# Create project directory
mkdir -p ~/rke2-vagrant-prod
cd ~/rke2-vagrant-prod

# Create directories
mkdir -p {shared,configs,scripts,backups,audit-logs}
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
    retries 3

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm RKE2\ HA\ Statistics
    stats auth admin:SecurePass123

# Kubernetes API Server (port 6443)
frontend k8s-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend k8s-api-backend

backend k8s-api-backend
    mode tcp
    balance roundrobin
    option tcp-check
    server rke2-server-1 192.168.56.101:6443 check inter 2000 fall 3 rise 2
    server rke2-server-2 192.168.56.102:6443 check inter 2000 fall 3 rise 2
    server rke2-server-3 192.168.56.103:6443 check inter 2000 fall 3 rise 2

# RKE2 Supervisor (port 9345) for agent registration
frontend rke2-supervisor
    bind *:9345
    mode tcp
    option tcplog
    default_backend rke2-supervisor-backend

backend rke2-supervisor-backend
    mode tcp
    balance roundrobin
    option tcp-check
    server rke2-server-1 192.168.56.101:9345 check inter 2000 fall 3 rise 2
    server rke2-server-2 192.168.56.102:9345 check inter 2000 fall 3 rise 2
    server rke2-server-3 192.168.56.103:9345 check inter 2000 fall 3 rise 2
EOF
```

## Step 3: Create Audit Policy

```bash
cat > configs/audit-policy.yaml <<'EOF'
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
  # Log all requests at Metadata level
  - level: Metadata
    omitStages:
      - RequestReceived
  # Log pod changes at Request level
  - level: Request
    resources:
    - group: ""
      resources: ["pods", "pods/log", "pods/status"]
  # Log Secret and ConfigMap at Metadata level
  - level: Metadata
    resources:
    - group: ""
      resources: ["secrets", "configmaps"]
  # Don't log these read-only URLs
  - level: None
    nonResourceURLs:
    - /healthz*
    - /version
    - /swagger*
EOF
```

## Step 4: Create Vagrantfile

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

# RKE2 HA Production Cluster
# 1 HAProxy + 3 Servers + 3 Agents

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.synced_folder "./shared", "/vagrant/shared"
  
  # HAProxy Load Balancer
  config.vm.define "lb" do |lb|
    lb.vm.hostname = "rke2-lb"
    lb.vm.network "private_network", ip: "192.168.56.100"
    
    lb.vm.provider "virtualbox" do |vb|
      vb.name = "rke2-lb"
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
      
      echo "=== HAProxy Load Balancer Ready ==="
      echo "Stats: http://192.168.56.100:8404/stats (admin/SecurePass123)"
    SHELL
  end
  
  # RKE2 Server Nodes (HA with embedded etcd)
  (1..3).each do |i|
    config.vm.define "rke2-server-#{i}" do |server|
      server.vm.hostname = "rke2-server-#{i}"
      server.vm.network "private_network", ip: "192.168.56.#{100+i}"
      
      server.vm.provider "virtualbox" do |vb|
        vb.name = "rke2-server-#{i}"
        vb.memory = "3072"
        vb.cpus = 2
      end
      
      if i == 1
        server.vm.provision "file", source: "./configs/audit-policy.yaml", 
                           destination: "/tmp/audit-policy.yaml"
      end
      
      server.vm.provision "shell", inline: <<-SHELL
        set -e
        apt-get update
        apt-get install -y curl vim htop
        
        # Disable swap
        swapoff -a
        sed -i '/ swap / s/^/#/' /etc/fstab
        
        mkdir -p /etc/rancher/rke2
        mkdir -p /var/log/rke2
        
        if [ #{i} -eq 1 ]; then
          echo "=== Initializing first RKE2 server ==="
          
          # Copy audit policy
          mkdir -p /etc/rancher/rke2/audit
          cp /tmp/audit-policy.yaml /etc/rancher/rke2/audit/
          
          # Create config for first server
          cat > /etc/rancher/rke2/config.yaml <<CONFIG
# Server 1 - Cluster init
write-kubeconfig-mode: "0644"
node-name: "rke2-server-1"
cluster-init: true

# TLS SANs for API access
tls-san:
  - "192.168.56.100"
  - "192.168.56.101"
  - "rke2-lb"
  - "rke2-server-1"

# CIS Hardening Profile
profile: "cis-1.23"

# Secrets encryption at rest
secrets-encryption: true

# Audit logging
kube-apiserver-arg:
  - "audit-log-path=/var/log/rke2/audit.log"
  - "audit-policy-file=/etc/rancher/rke2/audit/audit-policy.yaml"
  - "audit-log-maxage=30"
  - "audit-log-maxbackup=10"
  - "audit-log-maxsize=100"

# Pod Security
kube-apiserver-arg:
  - "admission-control-config-file=/etc/rancher/rke2/pss.yaml"
CONFIG
          
          # Install RKE2
          curl -sfL https://get.rke2.io | sh -
          systemctl enable rke2-server.service
          systemctl start rke2-server.service
          
          # Wait for RKE2
          until [ -f /etc/rancher/rke2/rke2.yaml ]; do
            sleep 2
          done
          
          # Save token and kubeconfig
          cp /var/lib/rancher/rke2/server/node-token /vagrant/shared/
          cp /etc/rancher/rke2/rke2.yaml /vagrant/shared/kubeconfig
          sed -i 's/127.0.0.1/192.168.56.100/g' /vagrant/shared/kubeconfig
          
          # Setup kubectl
          ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
          
          echo "=== First server ready ==="
          kubectl get nodes
          
        else
          echo "=== Waiting for first server ==="
          until [ -f /vagrant/shared/node-token ]; do
            sleep 2
          done
          
          TOKEN=$(cat /vagrant/shared/node-token)
          
          # Create config for additional servers
          cat > /etc/rancher/rke2/config.yaml <<CONFIG
write-kubeconfig-mode: "0644"
node-name: "rke2-server-#{i}"
server: https://192.168.56.101:9345
token: $TOKEN

tls-san:
  - "192.168.56.100"
  - "192.168.56.#{100+i}"
  - "rke2-server-#{i}"

# CIS Hardening Profile
profile: "cis-1.23"

# Secrets encryption
secrets-encryption: true
CONFIG
          
          echo "=== Joining cluster as server ==="
          curl -sfL https://get.rke2.io | sh -
          systemctl enable rke2-server.service
          systemctl start rke2-server.service
          
          ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
          
          echo "=== Server #{i} joined cluster ==="
        fi
        
        # Setup bash
        echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> /home/vagrant/.bashrc
        echo 'alias k=kubectl' >> /home/vagrant/.bashrc
      SHELL
    end
  end
  
  # RKE2 Agent Nodes (Dedicated Workers)
  (1..3).each do |i|
    config.vm.define "rke2-agent-#{i}" do |agent|
      agent.vm.hostname = "rke2-agent-#{i}"
      agent.vm.network "private_network", ip: "192.168.56.#{110+i}"
      
      agent.vm.provider "virtualbox" do |vb|
        vb.name = "rke2-agent-#{i}"
        vb.memory = "3072"
        vb.cpus = 2
      end
      
      agent.vm.provision "shell", inline: <<-SHELL
        set -e
        apt-get update
        apt-get install -y curl
        
        swapoff -a
        sed -i '/ swap / s/^/#/' /etc/fstab
        
        echo "=== Waiting for server token ==="
        until [ -f /vagrant/shared/node-token ]; do
          sleep 2
        done
        
        TOKEN=$(cat /vagrant/shared/node-token)
        
        mkdir -p /etc/rancher/rke2
        cat > /etc/rancher/rke2/config.yaml <<CONFIG
server: https://192.168.56.100:9345
token: $TOKEN
node-name: "rke2-agent-#{i}"
CONFIG
        
        echo "=== Installing RKE2 agent ==="
        curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
        systemctl enable rke2-agent.service
        systemctl start rke2-agent.service
        
        echo "=== Agent #{i} joined cluster ==="
      SHELL
    end
  end
end
EOF
```

## Step 5: Deploy the Cluster

```bash
# Start all VMs (takes 12-18 minutes)
vagrant up

# Order of deployment:
# 1. HAProxy (2 min)
# 2. rke2-server-1 - initializes cluster (4 min)
# 3. rke2-server-2 & 3 - join as servers (3 min each)
# 4. rke2-agent-1,2,3 - join as agents (2 min each)

# Monitor in separate terminals:
# Terminal 1: watch vagrant status
# Terminal 2: tail -f shared/kubeconfig (wait for creation)
```

## Step 6: Verify HA Cluster

```bash
# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Check all nodes (should show 6 nodes)
kubectl get nodes -o wide

# Expected output:
# NAME            STATUS   ROLES                       AGE   VERSION
# rke2-server-1   Ready    control-plane,etcd,master   8m    v1.28.5+rke2r1
# rke2-server-2   Ready    control-plane,etcd,master   6m    v1.28.5+rke2r1
# rke2-server-3   Ready    control-plane,etcd,master   4m    v1.28.5+rke2r1
# rke2-agent-1    Ready    <none>                      2m    v1.28.5+rke2r1
# rke2-agent-2    Ready    <none>                      2m    v1.28.5+rke2r1
# rke2-agent-3    Ready    <none>                      2m    v1.28.5+rke2r1

# Check system pods
kubectl get pods -A

# Verify etcd cluster
vagrant ssh rke2-server-1 -c "sudo /var/lib/rancher/rke2/bin/etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
  member list"

# Check HAProxy stats
curl http://192.168.56.100:8404/stats
# Or visit in browser with admin/SecurePass123
```

## Step 7: Verify Security Features

```bash
# Check CIS profile applied
vagrant ssh rke2-server-1 -c "sudo cat /etc/rancher/rke2/config.yaml | grep profile"

# Check secrets encryption
vagrant ssh rke2-server-1 -c "sudo ls -la /var/lib/rancher/rke2/server/cred/"

# Check audit logs
vagrant ssh rke2-server-1 -c "sudo tail -20 /var/log/rke2/audit.log"

# Verify Pod Security Standards
kubectl get pss -A

# Check Network Policies support
kubectl get pods -n kube-system -l k8s-app=canal
```

## Step 8: Test High Availability

### Test API Server Failover

```bash
# Keep watching nodes
watch -n 1 kubectl get nodes

# In another terminal, stop server-1
vagrant halt rke2-server-1

# API should remain accessible through HAProxy
# kubectl commands continue working!

# Check which server is responding
kubectl get nodes -v=6 | grep "GET https://"

# Restart server-1
vagrant up rke2-server-1

# Verify it rejoins
kubectl get nodes
```

### Test etcd Quorum

```bash
# Stop one server (etcd still has quorum: 2/3)
vagrant halt rke2-server-2

# Cluster still operational
kubectl get nodes
kubectl get pods -A

# Stop another server (quorum lost: 1/3)
vagrant halt rke2-server-3

# Now cluster is unavailable
# kubectl get nodes  # Will timeout

# Restore quorum
vagrant up rke2-server-2
vagrant up rke2-server-3

# Wait for recovery (2-3 minutes)
sleep 180
kubectl get nodes  # Should work again
```

## Step 9: Deploy Production Workloads

### Install nginx Ingress Controller

```bash
# RKE2 includes nginx ingress by default, but let's verify
kubectl get pods -n kube-system -l app.kubernetes.io/name=rke2-ingress-nginx

# Create test ingress
kubectl create namespace production

kubectl create deployment nginx --image=nginx:alpine --replicas=6 -n production
kubectl expose deployment nginx --port=80 -n production

cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: production
spec:
  ingressClassName: nginx
  rules:
  - host: app.production.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx
            port:
              number: 80
EOF

# Get ingress details
kubectl get ingress -n production
```

### Deploy StatefulSet with HA

```bash
# Deploy MySQL StatefulSet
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
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: mysql
            topologyKey: kubernetes.io/hostname
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "SecurePassword123"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: data
          mountPath: /var/lib/mysql
        resources:
          requests:
            cpu: 500m
            memory: 512Mi
          limits:
            cpu: 1000m
            memory: 1Gi
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: local-path
      resources:
        requests:
          storage: 5Gi
EOF

# Wait for StatefulSet
kubectl rollout status statefulset/mysql -n production

# Verify pods on different nodes
kubectl get pods -n production -l app=mysql -o wide
```

## Step 10: Configure Automated Backups

```bash
# Create backup script
vagrant ssh rke2-server-1 <<'SSHEOF'
sudo tee /usr/local/bin/rke2-backup.sh > /dev/null <<'EOF'
#!/bin/bash
set -e

BACKUP_DIR="/vagrant/shared/backups"
DATE=$(date +%Y%m%d-%H%M%S)
SNAPSHOT_NAME="rke2-etcd-backup-$DATE"

mkdir -p "$BACKUP_DIR"

# Create etcd snapshot
/var/lib/rancher/rke2/bin/etcdctl snapshot save \
  "/tmp/$SNAPSHOT_NAME.db" \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key

# Verify snapshot
/var/lib/rancher/rke2/bin/etcdctl snapshot status \
  "/tmp/$SNAPSHOT_NAME.db" \
  --write-out=table

# Move to backup directory
mv "/tmp/$SNAPSHOT_NAME.db" "$BACKUP_DIR/"

# Backup certificates and config
tar -czf "$BACKUP_DIR/rke2-certs-$DATE.tar.gz" \
  -C /var/lib/rancher/rke2/server tls/

# Keep only last 14 days
find "$BACKUP_DIR" -name "rke2-etcd-backup-*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "rke2-certs-*.tar.gz" -mtime +14 -delete

echo "Backup completed: $BACKUP_DIR/$SNAPSHOT_NAME.db"
ls -lh "$BACKUP_DIR"
EOF

sudo chmod +x /usr/local/bin/rke2-backup.sh

# Schedule daily backups at 3 AM
(sudo crontab -l 2>/dev/null; echo "0 3 * * * /usr/local/bin/rke2-backup.sh >> /var/log/rke2-backup.log 2>&1") | sudo crontab -

echo "Backup configured!"
SSHEOF

# Test backup
vagrant ssh rke2-server-1 -c "sudo /usr/local/bin/rke2-backup.sh"

# Check backups
ls -lh shared/backups/
```

## Step 11: Install Monitoring Stack

```bash
# Install Prometheus Operator
kubectl create namespace monitoring

# Add helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
cat > configs/monitoring-values.yaml <<EOF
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
  persistence:
    enabled: true
    size: 10Gi
  ingress:
    enabled: true
    ingressClassName: nginx
    hosts:
      - grafana.production.local

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 5Gi
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f configs/monitoring-values.yaml

# Wait for ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Access Grafana (port forward)
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80 &
# Visit: http://localhost:3000 (admin/admin123)
```

## Production Operations

### Rolling Upgrade

```bash
# Upgrade servers one by one
for i in 1 2 3; do
  echo "Upgrading rke2-server-$i"
  
  vagrant ssh rke2-server-$i <<'SSHEOF'
    sudo curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.28.6+rke2r1 sh -
    sudo systemctl restart rke2-server
SSHEOF
  
  # Wait for node ready
  kubectl wait --for=condition=ready node/rke2-server-$i --timeout=300s
  
  echo "Server $i upgraded, waiting 60s..."
  sleep 60
done

# Upgrade agents
for i in 1 2 3; do
  echo "Upgrading rke2-agent-$i"
  
  # Drain node
  kubectl drain rke2-agent-$i --ignore-daemonsets --delete-emptydir-data
  
  vagrant ssh rke2-agent-$i <<'SSHEOF'
    sudo curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" INSTALL_RKE2_VERSION=v1.28.6+rke2r1 sh -
    sudo systemctl restart rke2-agent
SSHEOF
  
  # Uncordon node
  kubectl uncordon rke2-agent-$i
  kubectl wait --for=condition=ready node/rke2-agent-$i --timeout=300s
  
  sleep 30
done

# Verify versions
kubectl get nodes -o wide
```

### Restore from Backup

```bash
# List backups
ls -lh shared/backups/

# Stop RKE2 on all servers
for i in 1 2 3; do
  vagrant ssh rke2-server-$i -c "sudo systemctl stop rke2-server"
done

# Restore on server-1
vagrant ssh rke2-server-1 <<'SSHEOF'
BACKUP_FILE="/vagrant/shared/backups/rke2-etcd-backup-YYYYMMDD-HHMMSS.db"

sudo /var/lib/rancher/rke2/bin/etcdctl snapshot restore "$BACKUP_FILE" \
  --data-dir=/var/lib/rancher/rke2/server/db/etcd
SSHEOF

# Restart all servers
for i in 1 2 3; do
  vagrant ssh rke2-server-$i -c "sudo systemctl start rke2-server"
done

# Wait and verify
sleep 120
kubectl get nodes
```

## Troubleshooting

### Issue: Node Not Joining

```bash
# Check token
cat shared/node-token

# Check server logs
vagrant ssh rke2-server-2 -c "sudo journalctl -u rke2-server -n 100"

# Check agent logs
vagrant ssh rke2-agent-1 -c "sudo journalctl -u rke2-agent -n 100"

# Verify connectivity
vagrant ssh rke2-agent-1 -c "curl -k https://192.168.56.100:6443"
```

### Issue: etcd Unhealthy

```bash
# Check etcd cluster status
vagrant ssh rke2-server-1 -c "sudo /var/lib/rancher/rke2/bin/etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
  endpoint health"

# Check etcd members
vagrant ssh rke2-server-1 -c "sudo /var/lib/rancher/rke2/bin/etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
  member list -w table"
```

### Issue: CIS Compliance Check

```bash
# Run CIS benchmark scan
vagrant ssh rke2-server-1 <<'SSHEOF'
curl -L https://github.com/aquasecurity/kube-bench/releases/download/v0.7.1/kube-bench_0.7.1_linux_amd64.tar.gz -o kube-bench.tar.gz
tar -xvf kube-bench.tar.gz
sudo ./kube-bench run --config-dir `pwd`/cfg --config `pwd`/cfg/config.yaml
SSHEOF
```

## Cleanup

```bash
# Destroy all VMs
vagrant destroy -f

# Clean up backups
rm -rf shared/backups/*
rm -f shared/node-token shared/kubeconfig
```

## Summary

You now have:
- ✅ Production-grade HA RKE2 cluster
- ✅ 3-node embedded etcd for data resilience
- ✅ HAProxy load balancer for API HA
- ✅ CIS hardening profile enabled
- ✅ Secrets encryption at rest
- ✅ Comprehensive audit logging
- ✅ Automated backup solution
- ✅ Monitoring stack (Prometheus + Grafana)
- ✅ Pod Security Standards enforced
- ✅ Network policies ready
- ✅ Rolling upgrade capability

RKE2 HA = Maximum Security + Enterprise-Grade!

## Next Steps

1. **Configure external secrets**: Integrate Vault
2. **Setup GitOps**: Install ArgoCD or Flux
3. **Implement network policies**: Segment workloads
4. **Configure RBAC**: Fine-grained access control
5. **Enable FIPS mode**: For compliance requirements

## Additional Resources

- [RKE2 HA Documentation](https://docs.rke2.io/install/ha/)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [etcd Operations](https://etcd.io/docs/latest/op-guide/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
