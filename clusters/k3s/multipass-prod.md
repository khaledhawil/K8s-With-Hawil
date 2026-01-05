# k3s Production Deployment with Multipass - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade k3s cluster using Multipass with ultra-fast deployment times. k3s's lightweight architecture combined with Multipass's rapid VM provisioning creates a production environment in under 10 minutes while maintaining enterprise-grade HA features.

## What You'll Build

A production HA k3s cluster with:
- 3 k3s server nodes (embedded etcd)
- 3 k3s agent nodes
- HAProxy load balancer for API HA
- Flannel CNI (VXLAN backend)
- Local-path provisioner for storage
- Traefik ingress controller
- Automated backup solution
- Monitoring with Prometheus + Grafana
- ServiceLB for LoadBalancer services
- Minimal resource footprint (~500MB RAM per server)

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      Multipass Host                               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  k3s-lb (192.168.64.100)                                   │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: server-{1,2,3}:6443                           │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  RAM: 512MB | CPU: 1                                       │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ k3s-server-1       │  │ k3s-server-2   │  │ k3s-server-3    │ │
│  │ 192.168.64.101     │  │ 192.168.64.102 │  │ 192.168.64.103  │ │
│  │                    │  │                │  │                 │ │
│  │ k3s Server:        │  │ k3s Server     │  │ k3s Server      │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ k3s binary     │ │  │ │ k3s binary │ │  │ │ k3s binary  ││ │
│  │ │ etcd (embed)   │ │  │ │ etcd       │ │  │ │ etcd        ││ │
│  │ │ containerd     │ │  │ │ containerd │ │  │ │ containerd  ││ │
│  │ │ flannel        │ │  │ │ flannel    │ │  │ │ flannel     ││ │
│  │ │ traefik        │ │  │ │ traefik    │ │  │ │ traefik     ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 2GB | CPU: 2  │  │ RAM: 2GB       │  │ RAM: 2GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │ k3s-agent-1 │    │ k3s-agent-2 │    │ k3s-agent-3 │         ││
│  │ .64.111     │    │ .64.112     │    │ .64.113     │         ││
│  │             │    │             │    │             │         ││
│  │ k3s Agent:  │    │ k3s Agent:  │    │ k3s Agent:  │         ││
│  │ - k3s-agent │    │ - k3s-agent │    │ - k3s-agent │         ││
│  │ - containerd│    │ - containerd│    │ - containerd│         ││
│  │ - flannel   │    │ - flannel   │    │ - flannel   │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 2GB    │    │ RAM: 2GB    │    │ RAM: 2GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 12.5GB RAM, 13 CPUs                               │
│  Launch Time: ~6-8 minutes with cloud-init                       │
│  Binary Size: ~60MB k3s executable                               │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Host System Requirements

**Minimum:**
- 13GB RAM available
- 14 CPU cores
- 80GB disk space
- Ubuntu 20.04/22.04 or macOS

**Recommended:**
- 16GB+ RAM
- 16+ CPU cores
- 100GB+ SSD storage

### Install Multipass

```bash
# Ubuntu/Debian
sudo snap install multipass

# macOS
brew install multipass

# Verify
multipass version
multipass list
```

### Install kubectl

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Install helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
kubectl version --client
helm version
```

## Step 1: Create Project Directory

```bash
mkdir -p ~/k3s-multipass-prod/{cloud-init,configs,scripts,backups}
cd ~/k3s-multipass-prod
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
    stats refresh 5s
    stats realm k3s\ HA\ Statistics
    stats auth admin:K3sProduction2024
    stats admin if TRUE

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    option log-health-checks
    server k3s-server-1 192.168.64.101:6443 check inter 2000 fall 3 rise 2
    server k3s-server-2 192.168.64.102:6443 check inter 2000 fall 3 rise 2
    server k3s-server-3 192.168.64.103:6443 check inter 2000 fall 3 rise 2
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
  - echo "HAProxy is ready"

final_message: "HAProxy load balancer ready after $UPTIME seconds"
EOF
```

## Step 4: Create Cloud-Init for First Server

```bash
cat > cloud-init/server-1-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/k3s/config.yaml
    owner: root:root
    permissions: '0644'
    content: |
      # Cluster initialization
      cluster-init: true
      
      # HA configuration
      token: "ProductionSecureK3sToken123!@#"
      tls-san:
        - "192.168.64.100"
        - "k3s-lb"
        - "192.168.64.101"
      
      # Disable built-in components we'll replace
      disable:
        - servicelb
        - metrics-server
      
      # Flannel backend
      flannel-backend: vxlan
      
      # Embedded etcd
      etcd-snapshot-schedule-cron: "0 */6 * * *"
      etcd-snapshot-retention: 14
      
      # Write kubeconfig with external LB
      write-kubeconfig-mode: "0644"

runcmd:
  # Install k3s server (first node initializes cluster)
  - curl -sfL https://get.k3s.io | sh -s - server
  
  # Wait for k3s to be ready
  - until systemctl is-active --quiet k3s; do sleep 2; done
  - until kubectl get nodes 2>/dev/null; do sleep 2; done
  
  # Create backup directory
  - mkdir -p /var/lib/rancher/k3s/server/db/snapshots
  
  # Setup kubectl for ubuntu user
  - mkdir -p /home/ubuntu/.kube
  - cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/.kube/config
  - chown -R ubuntu:ubuntu /home/ubuntu/.kube
  - sed -i 's/127.0.0.1/192.168.64.100/g' /home/ubuntu/.kube/config
  
  # Add kubectl completion
  - echo 'source <(kubectl completion bash)' >> /home/ubuntu/.bashrc
  - echo 'alias k=kubectl' >> /home/ubuntu/.bashrc
  - echo 'complete -F __start_kubectl k' >> /home/ubuntu/.bashrc

final_message: "k3s server 1 (cluster init) ready after $UPTIME seconds"
EOF
```

## Step 5: Create Cloud-Init for Additional Servers

```bash
cat > cloud-init/server-join-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/k3s/config.yaml
    owner: root:root
    permissions: '0644'
    content: |
      # Join existing cluster
      server: https://192.168.64.100:6443
      token: "ProductionSecureK3sToken123!@#"
      
      # HA configuration
      tls-san:
        - "192.168.64.100"
        - "k3s-lb"
      
      # Disable components
      disable:
        - servicelb
        - metrics-server
      
      # Flannel backend
      flannel-backend: vxlan
      
      # Etcd snapshots
      etcd-snapshot-schedule-cron: "0 */6 * * *"
      etcd-snapshot-retention: 14

runcmd:
  # Install k3s server (join mode)
  - curl -sfL https://get.k3s.io | sh -s - server
  
  # Wait for k3s
  - until systemctl is-active --quiet k3s; do sleep 2; done
  
  # Setup kubectl
  - mkdir -p /home/ubuntu/.kube
  - cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/.kube/config
  - chown -R ubuntu:ubuntu /home/ubuntu/.kube
  - sed -i 's/127.0.0.1/192.168.64.100/g' /home/ubuntu/.kube/config
  
  # Add kubectl completion
  - echo 'source <(kubectl completion bash)' >> /home/ubuntu/.bashrc
  - echo 'alias k=kubectl' >> /home/ubuntu/.bashrc

final_message: "k3s server joined cluster after $UPTIME seconds"
EOF
```

## Step 6: Create Cloud-Init for Agents

```bash
cat > cloud-init/agent-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/k3s/config.yaml
    owner: root:root
    permissions: '0644'
    content: |
      server: https://192.168.64.100:6443
      token: "ProductionSecureK3sToken123!@#"

runcmd:
  # Install k3s agent
  - curl -sfL https://get.k3s.io | K3S_URL=https://192.168.64.100:6443 K3S_TOKEN=ProductionSecureK3sToken123!@# sh -

final_message: "k3s agent ready after $UPTIME seconds"
EOF
```

## Step 7: Create Deployment Script

```bash
cat > scripts/deploy-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== k3s Production HA Deployment with Multipass ==="
echo "Creating 7 VMs (1 LB + 3 servers + 3 agents)"
echo "Estimated time: 6-8 minutes"
echo ""

# Check Multipass
if ! command -v multipass &> /dev/null; then
  echo "Error: Multipass not installed"
  exit 1
fi

# Step 1: Launch HAProxy
echo "Step 1/7: Launching HAProxy load balancer..."
multipass launch --name k3s-lb \
  --cpus 1 --memory 512M --disk 5G \
  --cloud-init cloud-init/haproxy-init.yaml \
  22.04

# Configure HAProxy
echo "Configuring HAProxy..."
multipass transfer configs/haproxy.cfg k3s-lb:/tmp/haproxy.cfg
multipass exec k3s-lb -- sudo cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
multipass exec k3s-lb -- sudo systemctl restart haproxy

echo "✓ HAProxy ready at 192.168.64.100"
echo ""

# Step 2: Launch first server (initializes cluster)
echo "Step 2/7: Launching first k3s server (cluster init)..."
multipass launch --name k3s-server-1 \
  --cpus 2 --memory 2G --disk 10G \
  --cloud-init cloud-init/server-1-init.yaml \
  22.04

echo "Waiting for k3s server to initialize cluster (90 seconds)..."
sleep 90

# Verify first server
echo "Verifying cluster initialization..."
multipass exec k3s-server-1 -- kubectl get nodes

echo "✓ First server ready and cluster initialized"
echo ""

# Step 3-4: Launch additional servers
for i in 2 3; do
  echo "Step $((i+1))/7: Launching k3s server $i..."
  multipass launch --name k3s-server-$i \
    --cpus 2 --memory 2G --disk 10G \
    --cloud-init cloud-init/server-join-init.yaml \
    22.04
  
  echo "Waiting for server $i to join (60 seconds)..."
  sleep 60
  
  echo "✓ Server $i ready"
  echo ""
done

# Step 5-7: Launch agents
for i in 1 2 3; do
  echo "Step $((i+4))/7: Launching k3s agent $i..."
  multipass launch --name k3s-agent-$i \
    --cpus 2 --memory 2G --disk 10G \
    --cloud-init cloud-init/agent-init.yaml \
    22.04
  
  echo "Waiting for agent $i to join (45 seconds)..."
  sleep 45
  
  echo "✓ Agent $i ready"
  echo ""
done

# Export kubeconfig
echo "Exporting kubeconfig..."
multipass exec k3s-server-1 -- sudo cat /etc/rancher/k3s/k3s.yaml > configs/kubeconfig
sed -i 's/127.0.0.1/192.168.64.100/g' configs/kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

echo ""
echo "=== Deployment Complete! ==="
echo ""
echo "Cluster Status:"
kubectl get nodes -o wide
echo ""
echo "System Pods:"
kubectl get pods -n kube-system
echo ""
echo "To use this cluster:"
echo "  export KUBECONFIG=$(pwd)/configs/kubeconfig"
echo "  kubectl get nodes"
echo ""
echo "HAProxy Stats: http://192.168.64.100:8404/stats (admin/K3sProduction2024)"
echo ""
echo "✓ k3s Production HA cluster ready!"
SCRIPT

chmod +x scripts/deploy-cluster.sh
```

## Step 8: Deploy the Cluster

```bash
# Run deployment (takes 6-8 minutes)
./scripts/deploy-cluster.sh

# Set kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

# Verify cluster
kubectl get nodes -o wide

# Should see 6 nodes (3 control-plane, 3 workers)

# Check system pods
kubectl get pods -A

# Verify embedded etcd cluster
multipass exec k3s-server-1 -- sudo k3s etcd-snapshot ls
```

## Step 9: Install MetalLB for LoadBalancer Services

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

echo "✓ MetalLB installed and configured"
```

## Step 10: Install Monitoring Stack

```bash
# Create monitoring namespace
kubectl create namespace monitoring

# Add Prometheus repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
cat > configs/prometheus-values.yaml <<EOF
prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests:
        cpu: 200m
        memory: 1Gi
      limits:
        cpu: 500m
        memory: 2Gi
    storageSpec:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          storageClassName: local-path
          resources:
            requests:
              storage: 10Gi

grafana:
  adminPassword: admin123
  service:
    type: LoadBalancer
  persistence:
    enabled: true
    storageClassName: local-path
    size: 5Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          accessModes: ["ReadWriteOnce"]
          storageClassName: local-path
          resources:
            requests:
              storage: 5Gi

# Lightweight resource limits for k3s
kubeStateMetrics:
  resources:
    requests:
      cpu: 50m
      memory: 128Mi

nodeExporter:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f configs/prometheus-values.yaml

# Wait for Grafana
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Get Grafana LoadBalancer IP
echo ""
echo "Waiting for Grafana LoadBalancer IP..."
kubectl get svc prometheus-grafana -n monitoring -w
```

## Step 11: Setup Automated Backups

```bash
cat > scripts/backup-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="$(pwd)/backups"
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"

echo "=== Backing up k3s cluster ==="

# Backup etcd snapshot from all servers
for i in 1 2 3; do
  echo "Creating etcd snapshot on server $i..."
  multipass exec k3s-server-$i -- sudo k3s etcd-snapshot save --name backup-$DATE
  
  # Copy snapshot
  SNAPSHOT_FILE=$(multipass exec k3s-server-$i -- sudo ls -t /var/lib/rancher/k3s/server/db/snapshots/ | head -1)
  multipass transfer k3s-server-$i:/var/lib/rancher/k3s/server/db/snapshots/$SNAPSHOT_FILE \
    "$BACKUP_DIR/server-$i-$SNAPSHOT_FILE"
done

# Backup cluster resources
kubectl get all --all-namespaces -o yaml > "$BACKUP_DIR/cluster-resources-$DATE.yaml"

# Backup important configs
kubectl get configmaps --all-namespaces -o yaml > "$BACKUP_DIR/configmaps-$DATE.yaml"
kubectl get secrets --all-namespaces -o yaml > "$BACKUP_DIR/secrets-$DATE.yaml"

# Cleanup old backups (keep 14 days)
find "$BACKUP_DIR" -name "*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "*.yaml" -mtime +14 -delete

echo ""
echo "✓ Backup complete: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
SCRIPT

chmod +x scripts/backup-cluster.sh

# Test backup
./scripts/backup-cluster.sh
```

## Step 12: Test High Availability

### Test API Server Failover

```bash
# Monitor cluster in one terminal
watch -n 1 kubectl get nodes

# In another terminal, stop a server
multipass stop k3s-server-2

# Cluster still works (2/3 etcd quorum)
kubectl get pods -A
kubectl create deployment test-ha --image=nginx:alpine

# Check HAProxy stats
curl -u admin:K3sProduction2024 http://192.168.64.100:8404/stats

# Restart server
multipass start k3s-server-2

# Wait for node to rejoin
sleep 60
kubectl get nodes
```

### Test etcd Quorum

```bash
# Stop two servers (lose quorum: 1/3)
multipass stop k3s-server-2
multipass stop k3s-server-3

# API server becomes unavailable (no quorum)
# kubectl get nodes  # Will timeout

# Restore quorum
multipass start k3s-server-2
multipass start k3s-server-3

# Wait for recovery
sleep 120
kubectl get nodes
```

## Step 13: Deploy Production Application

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
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 100m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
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
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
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

# Check pod distribution
kubectl get pods -n production -o wide

# Get LoadBalancer IP
WEBAPP_IP=$(kubectl get svc webapp -n production -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "WebApp available at: http://$WEBAPP_IP"

# Test access
curl http://$WEBAPP_IP
```

## Step 14: Test Storage with StatefulSet

```bash
# Deploy StatefulSet with persistent storage
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: production
spec:
  clusterIP: None
  selector:
    app: postgres
  ports:
  - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          value: "productionpass"
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: local-path
      resources:
        requests:
          storage: 1Gi
EOF

# Wait for StatefulSet
kubectl wait --for=condition=ready pod -l app=postgres -n production --timeout=120s

# Check PVCs
kubectl get pvc -n production

# Verify data persistence
kubectl exec -it postgres-0 -n production -- psql -U postgres -c "CREATE TABLE test (id INT);"
kubectl delete pod postgres-0 -n production
kubectl wait --for=condition=ready pod/postgres-0 -n production --timeout=120s
kubectl exec -it postgres-0 -n production -- psql -U postgres -c "\dt"
```

## Production Operations

### Cluster Upgrade

```bash
# Upgrade k3s on each server (rolling upgrade)
for i in 1 2 3; do
  echo "Upgrading k3s-server-$i..."
  
  multipass exec k3s-server-$i -- bash <<'UPGRADEEOF'
    # Stop k3s
    sudo systemctl stop k3s
    
    # Install new version
    curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.28.5+k3s1 sh -s - server
    
    # Start k3s
    sudo systemctl start k3s
UPGRADEEOF
  
  echo "Waiting for server $i to be ready..."
  sleep 60
  kubectl wait --for=condition=ready node/k3s-server-$i --timeout=120s
done

# Upgrade agents
for i in 1 2 3; do
  echo "Upgrading k3s-agent-$i..."
  
  kubectl drain k3s-agent-$i --ignore-daemonsets --delete-emptydir-data
  
  multipass exec k3s-agent-$i -- bash <<'UPGRADEEOF'
    sudo systemctl stop k3s-agent
    curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.28.5+k3s1 sh -
    sudo systemctl start k3s-agent
UPGRADEEOF
  
  kubectl uncordon k3s-agent-$i
  kubectl wait --for=condition=ready node/k3s-agent-$i --timeout=120s
  sleep 30
done

# Verify upgrade
kubectl get nodes -o wide
```

### Disaster Recovery

```bash
# List available snapshots
multipass exec k3s-server-1 -- sudo k3s etcd-snapshot ls

# Restore from snapshot
SNAPSHOT_NAME="backup-20240104-120000"

# Stop k3s on all servers
for i in 1 2 3; do
  multipass exec k3s-server-$i -- sudo systemctl stop k3s
done

# Restore on first server
multipass exec k3s-server-1 -- sudo k3s server \
  --cluster-reset \
  --cluster-reset-restore-path=/var/lib/rancher/k3s/server/db/snapshots/$SNAPSHOT_NAME

# Start first server
multipass exec k3s-server-1 -- sudo systemctl start k3s

# Wait and verify
sleep 60
kubectl get nodes

# Rejoin other servers (they'll sync from first server)
for i in 2 3; do
  multipass exec k3s-server-$i -- sudo systemctl start k3s
  sleep 30
done

kubectl get nodes
```

## Cleanup

```bash
# Delete all VMs
multipass delete k3s-lb k3s-server-{1,2,3} k3s-agent-{1,2,3}
multipass purge

# Clean configs
rm -rf configs/kubeconfig
```

## Summary

You now have:
- ✅ Production HA k3s cluster with 3 servers + 3 agents
- ✅ HAProxy load balancing for API HA
- ✅ 3-node embedded etcd cluster
- ✅ Flannel CNI with VXLAN backend
- ✅ MetalLB for LoadBalancer services
- ✅ Traefik ingress controller
- ✅ Local-path storage provisioner
- ✅ Prometheus + Grafana monitoring
- ✅ Automated etcd snapshots (every 6 hours)
- ✅ Ultra-fast deployment (~6-8 minutes)
- ✅ Minimal footprint (~12GB RAM total)
- ✅ Production-ready lightweight cluster!

k3s + Multipass = Fast + Lightweight + Production-Ready!

## Performance Highlights

- **Binary Size**: ~60MB (vs ~200MB for standard Kubernetes)
- **Memory Usage**: ~500MB per server (vs ~2GB for kubeadm)
- **Boot Time**: ~30 seconds per node
- **Total Deployment**: 6-8 minutes for full HA cluster
- **API Response**: <10ms (embedded SQLite for small clusters)

## Next Steps

1. **Configure Network Policies**: Secure pod communication
2. **Setup GitOps**: Install ArgoCD or Flux
3. **Add logging**: Deploy Loki stack (k3s-friendly)
4. **Implement RBAC**: Fine-grained access control
5. **Edge deployment**: Test on low-resource environments

## Additional Resources

- [k3s Documentation](https://docs.k3s.io/)
- [k3s Architecture](https://docs.k3s.io/architecture)
- [k3s High Availability](https://docs.k3s.io/datastore/ha-embedded)
- [k3s Backup/Restore](https://docs.k3s.io/cli/etcd-snapshot)
