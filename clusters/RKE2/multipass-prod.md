# RKE2 Production Deployment with Multipass - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade RKE2 Kubernetes cluster using Multipass with comprehensive security features including CIS hardening, secrets encryption, audit logging, and Pod Security Standards. This setup provides enterprise-level security suitable for compliance-heavy environments like government, healthcare, and finance.

## What You'll Build

A production HA RKE2 cluster with:
- 3 RKE2 server nodes (embedded etcd)
- 3 RKE2 agent nodes
- HAProxy load balancer for API HA
- Full CIS 1.23 hardening enabled
- Secrets encryption at rest
- Comprehensive audit logging
- Pod Security Standards enforced
- Cilium CNI for advanced networking
- Automated backup solution
- Monitoring with Prometheus + Grafana

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                      Multipass Host                               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  rke2-lb (192.168.64.100)                                  │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 9345 (RKE2 Supervisor)                        │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: server-{1,2,3}:9345,6443                      │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  RAM: 1GB | CPU: 1                                         │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ rke2-server-1      │  │ rke2-server-2  │  │ rke2-server-3   │ │
│  │ 192.168.64.101     │  │ 192.168.64.102 │  │ 192.168.64.103  │ │
│  │                    │  │                │  │                 │ │
│  │ Control Plane:     │  │ Control Plane  │  │ Control Plane   │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ rke2-server    │ │  │ │ rke2-server│ │  │ │ rke2-server ││ │
│  │ │ etcd (embedded)│ │  │ │ etcd       │ │  │ │ etcd        ││ │
│  │ │ CIS hardening  │ │  │ │ CIS        │ │  │ │ CIS         ││ │
│  │ │ Audit logs     │ │  │ │ Audit logs │ │  │ │ Audit logs  ││ │
│  │ │ Secrets crypto │ │  │ │ Secrets    │ │  │ │ Secrets     ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 4GB | CPU: 2  │  │ RAM: 4GB       │  │ RAM: 4GB        │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │rke2-agent-1 │    │rke2-agent-2 │    │rke2-agent-3 │         ││
│  │ .64.111     │    │ .64.112     │    │ .64.113     │         ││
│  │             │    │             │    │             │         ││
│  │ - rke2-agent│    │ - rke2-agent│    │ - rke2-agent│         ││
│  │ - containerd│    │ - containerd│    │ - containerd│         ││
│  │ - CIS       │    │ - CIS       │    │ - CIS       │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 4GB    │    │ RAM: 4GB    │    │ RAM: 4GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 25GB RAM, 13 CPUs                                 │
│  Launch Time: ~8-10 minutes with cloud-init                      │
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

# Verify installation
multipass version
multipass list
```

## Step 1: Create Project Directory

```bash
# Create project directory
mkdir -p ~/rke2-multipass-prod/{cloud-init,configs,scripts,backups}
cd ~/rke2-multipass-prod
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

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm RKE2\ HA\ Statistics
    stats auth admin:Rke2Production2024
    stats admin if TRUE

# RKE2 Supervisor API (for joining nodes)
frontend rke2-supervisor
    bind *:9345
    default_backend rke2-supervisor-backend

backend rke2-supervisor-backend
    balance roundrobin
    option tcp-check
    server rke2-server-1 192.168.64.101:9345 check inter 2000 fall 3 rise 2
    server rke2-server-2 192.168.64.102:9345 check inter 2000 fall 3 rise 2
    server rke2-server-3 192.168.64.103:9345 check inter 2000 fall 3 rise 2

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    server rke2-server-1 192.168.64.101:6443 check inter 2000 fall 3 rise 2
    server rke2-server-2 192.168.64.102:6443 check inter 2000 fall 3 rise 2
    server rke2-server-3 192.168.64.103:6443 check inter 2000 fall 3 rise 2
EOF
```

## Step 3: Create Audit Policy

```bash
cat > configs/audit-policy.yaml <<'EOF'
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - "RequestReceived"
rules:
  # Log all requests at Metadata level (who, what, when)
  - level: Metadata
    omitStages:
    - "RequestReceived"
    
  # Log pod changes at Request level
  - level: Request
    resources:
    - group: ""
      resources: ["pods"]
    verbs: ["create", "delete", "patch", "update"]
    
  # Log all secrets access at Metadata level (don't log secret content)
  - level: Metadata
    resources:
    - group: ""
      resources: ["secrets"]
    
  # Log ConfigMap and Secret operations in kube-system
  - level: RequestResponse
    namespaces: ["kube-system"]
    resources:
    - group: ""
      resources: ["configmaps", "secrets"]
    
  # Log exec/attach/portforward
  - level: Request
    resources:
    - group: ""
      resources: ["pods/exec", "pods/attach", "pods/portforward"]
    
  # Don't log authenticated requests to certain non-resource URL paths
  - level: None
    userGroups: ["system:authenticated"]
    nonResourceURLs:
    - "/api*"
    - "/version"
    - "/healthz"
    - "/livez"
    - "/readyz"
    
  # Don't log certain system-level operations
  - level: None
    users:
    - "system:apiserver"
    - "system:kube-controller-manager"
    - "system:kube-scheduler"
    - "system:serviceaccount:kube-system:endpoint-controller"
    
  # Catch-all: log everything else at Metadata level
  - level: Metadata
    omitStages:
    - "RequestReceived"
EOF
```

## Step 4: Create Secrets Encryption Config

```bash
# Generate encryption key
ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)

cat > configs/encryption-config.yaml <<EOF
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: $ENCRYPTION_KEY
      - identity: {}
EOF

echo "Encryption key generated and saved to configs/encryption-config.yaml"
echo "Keep this file secure - it's needed for disaster recovery!"
```

## Step 5: Create Cloud-Init for HAProxy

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
      # Will be replaced by actual config

runcmd:
  - systemctl restart haproxy
  - systemctl enable haproxy
  - echo "HAProxy configured and running"

final_message: "HAProxy load balancer ready after $UPTIME seconds"
EOF
```

## Step 6: Create Cloud-Init for First Server

```bash
cat > cloud-init/server-1-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/rke2/config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Server configuration
      token: ProductionSecureToken123!@#
      tls-san:
        - 192.168.64.100
        - rke2-lb
      
      # CIS Hardening
      profile: cis-1.23
      
      # Embedded etcd
      cluster-init: true
      
      # Secrets encryption
      secrets-encryption: true
      
      # Audit logging
      audit-policy-file: /etc/rancher/rke2/audit-policy.yaml
      
      # CNI
      cni: cilium
      
      # Disable default components (CIS requirement)
      disable:
        - rke2-ingress-nginx
      
      # Security settings
      kube-apiserver-arg:
        - "audit-log-path=/var/lib/rancher/rke2/server/logs/audit.log"
        - "audit-log-maxage=30"
        - "audit-log-maxbackup=10"
        - "audit-log-maxsize=100"
        - "encryption-provider-config=/etc/rancher/rke2/encryption-config.yaml"
      
      # Pod Security Standards
      kube-apiserver-arg:
        - "admission-control-config-file=/etc/rancher/rke2/pss-config.yaml"
  
  - path: /etc/rancher/rke2/audit-policy.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Will be replaced with actual audit policy
  
  - path: /etc/rancher/rke2/encryption-config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Will be replaced with actual encryption config
  
  - path: /etc/rancher/rke2/pss-config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      apiVersion: apiserver.config.k8s.io/v1
      kind: AdmissionConfiguration
      plugins:
      - name: PodSecurity
        configuration:
          apiVersion: pod-security.admission.config.k8s.io/v1
          kind: PodSecurityConfiguration
          defaults:
            enforce: "restricted"
            enforce-version: "latest"
            audit: "restricted"
            audit-version: "latest"
            warn: "restricted"
            warn-version: "latest"
          exemptions:
            usernames: []
            runtimeClasses: []
            namespaces: [kube-system, cis-operator-system, tigera-operator, calico-system]

runcmd:
  # Install RKE2 server
  - curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="server" sh -
  
  # Enable and start
  - systemctl enable rke2-server.service
  - systemctl start rke2-server.service
  
  # Wait for node-token
  - until [ -f /var/lib/rancher/rke2/server/node-token ]; do sleep 2; done
  
  # Setup kubectl
  - mkdir -p /root/.kube
  - ln -s /etc/rancher/rke2/rke2.yaml /root/.kube/config
  - echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> /root/.bashrc
  - echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> /root/.bashrc
  
  # Wait for cluster
  - sleep 60
  
  # Apply PSS labels to namespaces
  - /var/lib/rancher/rke2/bin/kubectl label namespace kube-system pod-security.kubernetes.io/enforce=privileged
  - /var/lib/rancher/rke2/bin/kubectl label namespace default pod-security.kubernetes.io/enforce=restricted

final_message: "RKE2 server 1 ready after $UPTIME seconds"
EOF
```

## Step 7: Create Cloud-Init for Additional Servers

```bash
cat > cloud-init/server-join-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/rke2/config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Join existing cluster
      server: https://192.168.64.100:9345
      token: ProductionSecureToken123!@#
      tls-san:
        - 192.168.64.100
        - rke2-lb
      
      # CIS Hardening
      profile: cis-1.23
      
      # Secrets encryption (must match first server)
      secrets-encryption: true
      
      # Audit logging
      audit-policy-file: /etc/rancher/rke2/audit-policy.yaml
      
      # CNI
      cni: cilium
      
      # Disable default components
      disable:
        - rke2-ingress-nginx
      
      # Security settings (must match first server)
      kube-apiserver-arg:
        - "audit-log-path=/var/lib/rancher/rke2/server/logs/audit.log"
        - "audit-log-maxage=30"
        - "audit-log-maxbackup=10"
        - "audit-log-maxsize=100"
        - "encryption-provider-config=/etc/rancher/rke2/encryption-config.yaml"
        - "admission-control-config-file=/etc/rancher/rke2/pss-config.yaml"
  
  - path: /etc/rancher/rke2/audit-policy.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Will be replaced
  
  - path: /etc/rancher/rke2/encryption-config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      # Will be replaced
  
  - path: /etc/rancher/rke2/pss-config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      apiVersion: apiserver.config.k8s.io/v1
      kind: AdmissionConfiguration
      plugins:
      - name: PodSecurity
        configuration:
          apiVersion: pod-security.admission.config.k8s.io/v1
          kind: PodSecurityConfiguration
          defaults:
            enforce: "restricted"
            enforce-version: "latest"
            audit: "restricted"
            audit-version: "latest"
            warn: "restricted"
            warn-version: "latest"
          exemptions:
            namespaces: [kube-system, cis-operator-system, tigera-operator, calico-system]

runcmd:
  - curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="server" sh -
  - systemctl enable rke2-server.service
  - systemctl start rke2-server.service
  
  # Setup kubectl
  - mkdir -p /root/.kube
  - ln -s /etc/rancher/rke2/rke2.yaml /root/.kube/config
  - echo 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml' >> /root/.bashrc
  - echo 'export PATH=$PATH:/var/lib/rancher/rke2/bin' >> /root/.bashrc

final_message: "RKE2 server joined after $UPTIME seconds"
EOF
```

## Step 8: Create Cloud-Init for Agents

```bash
cat > cloud-init/agent-init.yaml <<'EOF'
#cloud-config

package_update: true
package_upgrade: true

write_files:
  - path: /etc/rancher/rke2/config.yaml
    owner: root:root
    permissions: '0600'
    content: |
      server: https://192.168.64.100:9345
      token: ProductionSecureToken123!@#
      profile: cis-1.23

runcmd:
  - curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
  - systemctl enable rke2-agent.service
  - systemctl start rke2-agent.service

final_message: "RKE2 agent ready after $UPTIME seconds"
EOF
```

## Step 9: Create Deployment Script

```bash
cat > scripts/deploy-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== RKE2 Production HA Deployment ==="
echo "This will create 7 VMs (1 LB + 3 servers + 3 agents)"
echo "Estimated time: 8-10 minutes"
echo ""

# Check Multipass
if ! command -v multipass &> /dev/null; then
  echo "Error: Multipass not installed"
  exit 1
fi

# Step 1: Launch HAProxy
echo "Step 1/7: Launching HAProxy load balancer..."
multipass launch --name rke2-lb \
  --cpus 1 --memory 1G --disk 10G \
  --cloud-init cloud-init/haproxy-init.yaml \
  22.04

# Transfer HAProxy config
echo "Configuring HAProxy..."
multipass transfer configs/haproxy.cfg rke2-lb:/tmp/haproxy.cfg
multipass exec rke2-lb -- sudo cp /tmp/haproxy.cfg /etc/haproxy/haproxy.cfg
multipass exec rke2-lb -- sudo systemctl restart haproxy

echo "✓ HAProxy ready at 192.168.64.100"
echo ""

# Step 2: Launch first server
echo "Step 2/7: Launching first RKE2 server..."
multipass launch --name rke2-server-1 \
  --cpus 2 --memory 4G --disk 20G \
  --cloud-init cloud-init/server-1-init.yaml \
  22.04

# Transfer configs
echo "Transferring security configs..."
multipass transfer configs/audit-policy.yaml rke2-server-1:/tmp/
multipass transfer configs/encryption-config.yaml rke2-server-1:/tmp/
multipass exec rke2-server-1 -- sudo cp /tmp/audit-policy.yaml /etc/rancher/rke2/
multipass exec rke2-server-1 -- sudo cp /tmp/encryption-config.yaml /etc/rancher/rke2/
multipass exec rke2-server-1 -- sudo chmod 600 /etc/rancher/rke2/audit-policy.yaml
multipass exec rke2-server-1 -- sudo chmod 600 /etc/rancher/rke2/encryption-config.yaml

# Restart to apply configs
multipass exec rke2-server-1 -- sudo systemctl restart rke2-server

echo "Waiting for RKE2 server to be ready (this takes ~3 minutes)..."
sleep 180

# Verify first server
echo "Verifying cluster..."
multipass exec rke2-server-1 -- bash -c 'export KUBECONFIG=/etc/rancher/rke2/rke2.yaml; /var/lib/rancher/rke2/bin/kubectl get nodes'

echo "✓ First server ready"
echo ""

# Step 3-4: Launch additional servers
for i in 2 3; do
  echo "Step $((i+1))/7: Launching RKE2 server $i..."
  multipass launch --name rke2-server-$i \
    --cpus 2 --memory 4G --disk 20G \
    --cloud-init cloud-init/server-join-init.yaml \
    22.04
  
  # Transfer configs
  multipass transfer configs/audit-policy.yaml rke2-server-$i:/tmp/
  multipass transfer configs/encryption-config.yaml rke2-server-$i:/tmp/
  multipass exec rke2-server-$i -- sudo cp /tmp/audit-policy.yaml /etc/rancher/rke2/
  multipass exec rke2-server-$i -- sudo cp /tmp/encryption-config.yaml /etc/rancher/rke2/
  multipass exec rke2-server-$i -- sudo chmod 600 /etc/rancher/rke2/audit-policy.yaml
  multipass exec rke2-server-$i -- sudo chmod 600 /etc/rancher/rke2/encryption-config.yaml
  
  # Restart
  multipass exec rke2-server-$i -- sudo systemctl restart rke2-server
  
  echo "Waiting for server $i to join..."
  sleep 90
  
  echo "✓ Server $i ready"
  echo ""
done

# Step 5-7: Launch agents
for i in 1 2 3; do
  echo "Step $((i+4))/7: Launching RKE2 agent $i..."
  multipass launch --name rke2-agent-$i \
    --cpus 2 --memory 4G --disk 20G \
    --cloud-init cloud-init/agent-init.yaml \
    22.04
  
  echo "Waiting for agent $i to join..."
  sleep 60
  
  echo "✓ Agent $i ready"
  echo ""
done

# Export kubeconfig
echo "Exporting kubeconfig..."
multipass exec rke2-server-1 -- sudo cat /etc/rancher/rke2/rke2.yaml > configs/kubeconfig
sed -i 's/127.0.0.1/192.168.64.100/g' configs/kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

echo ""
echo "=== Deployment Complete! ==="
echo ""
echo "Cluster Status:"
kubectl get nodes -o wide
echo ""
echo "To use this cluster:"
echo "  export KUBECONFIG=$(pwd)/configs/kubeconfig"
echo "  kubectl get nodes"
echo ""
echo "HAProxy Stats: http://192.168.64.100:8404/stats (admin/Rke2Production2024)"
echo ""
echo "✓ RKE2 Production HA cluster ready!"
SCRIPT

chmod +x scripts/deploy-cluster.sh
```

## Step 10: Deploy the Cluster

```bash
# Run deployment (takes 8-10 minutes)
./scripts/deploy-cluster.sh

# Set kubeconfig
export KUBECONFIG=$(pwd)/configs/kubeconfig

# Verify cluster
kubectl get nodes -o wide

# Should see 6 nodes (3 control-plane, 3 workers)
```

## Step 11: Verify Security Features

### Check CIS Hardening

```bash
# Verify CIS profile
multipass exec rke2-server-1 -- sudo cat /etc/rancher/rke2/config.yaml | grep profile

# Check Pod Security admission
kubectl get pods -A -o json | jq '.items[].metadata.labels["pod-security.kubernetes.io/enforce"]' | sort | uniq

# Verify restricted namespaces
kubectl get ns --show-labels | grep pod-security
```

### Test Secrets Encryption

```bash
# Create a test secret
kubectl create secret generic test-secret --from-literal=password=supersecret

# Check if encrypted in etcd
multipass exec rke2-server-1 -- bash <<'EOF'
ETCDCTL_API=3 /var/lib/rancher/rke2/bin/etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key \
  get /registry/secrets/default/test-secret | hexdump -C
EOF

# Should see encrypted data (k8s:enc:aescbc:v1:key1:)
```

### Check Audit Logs

```bash
# View audit logs
multipass exec rke2-server-1 -- sudo tail -f /var/lib/rancher/rke2/server/logs/audit.log

# Create an event to audit
kubectl create deployment test --image=nginx:alpine

# Check audit log for the event
multipass exec rke2-server-1 -- sudo grep "test" /var/lib/rancher/rke2/server/logs/audit.log | jq
```

## Step 12: Setup Automated Backups

```bash
cat > scripts/backup-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="$(pwd)/backups"
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p "$BACKUP_DIR"

echo "=== Backing up RKE2 cluster ==="

# Backup etcd snapshot
echo "Creating etcd snapshot..."
multipass exec rke2-server-1 -- sudo bash <<'EOF'
ETCDCTL_API=3 /var/lib/rancher/rke2/bin/etcdctl snapshot save \
  /tmp/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key
EOF

multipass transfer rke2-server-1:/tmp/etcd-snapshot.db "$BACKUP_DIR/etcd-$DATE.db"

# Backup encryption config
echo "Backing up encryption config..."
cp configs/encryption-config.yaml "$BACKUP_DIR/encryption-config-$DATE.yaml"

# Backup cluster resources
echo "Backing up cluster resources..."
kubectl get all --all-namespaces -o yaml > "$BACKUP_DIR/cluster-resources-$DATE.yaml"

# Cleanup old backups (keep last 14 days)
find "$BACKUP_DIR" -name "etcd-*.db" -mtime +14 -delete
find "$BACKUP_DIR" -name "cluster-resources-*.yaml" -mtime +14 -delete

echo "✓ Backup complete: $BACKUP_DIR"
ls -lh "$BACKUP_DIR"
SCRIPT

chmod +x scripts/backup-cluster.sh

# Test backup
./scripts/backup-cluster.sh
```

## Step 13: Install Monitoring

```bash
# Create monitoring namespace with privileged PSS
kubectl create namespace monitoring
kubectl label namespace monitoring pod-security.kubernetes.io/enforce=privileged

# Install Prometheus stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

cat > configs/prometheus-values.yaml <<EOF
prometheus:
  prometheusSpec:
    retention: 15d
    resources:
      requests:
        cpu: 500m
        memory: 2Gi

grafana:
  adminPassword: admin123
  service:
    type: NodePort
    nodePort: 30300
  persistence:
    enabled: false

alertmanager:
  enabled: true
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f configs/prometheus-values.yaml

# Wait for pods
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Get Grafana access
echo "Grafana: http://$(multipass info rke2-agent-1 | grep IPv4 | awk '{print $2}'):30300"
echo "Username: admin, Password: admin123"
```

## Production Testing

### Test HA Failover

```bash
# Monitor nodes
watch -n 1 kubectl get nodes

# In another terminal, stop a server
multipass stop rke2-server-2

# Cluster should still work (2/3 etcd quorum)
kubectl get pods -A

# Restart server
multipass start rke2-server-2

# Wait for node to rejoin
sleep 120
kubectl get nodes
```

### Deploy Production Workload

```bash
# Create production namespace with restricted PSS
kubectl create namespace production
kubectl label namespace production pod-security.kubernetes.io/enforce=restricted

# Deploy app with security context (required for restricted PSS)
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secure-webapp
  namespace: production
spec:
  replicas: 6
  selector:
    matchLabels:
      app: secure-webapp
  template:
    metadata:
      labels:
        app: secure-webapp
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 2000
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: webapp
        image: nginxinc/nginx-unprivileged:alpine
        ports:
        - containerPort: 8080
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /var/cache/nginx
      volumes:
      - name: tmp
        emptyDir: {}
      - name: cache
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: secure-webapp
  namespace: production
spec:
  type: NodePort
  selector:
    app: secure-webapp
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
EOF

# Wait for deployment
kubectl wait --for=condition=available deployment/secure-webapp -n production --timeout=120s

# Test access
AGENT_IP=$(multipass info rke2-agent-1 | grep IPv4 | awk '{print $2}')
curl http://$AGENT_IP:30080
```

## Cleanup

```bash
# Delete all VMs
multipass delete rke2-lb rke2-server-{1,2,3} rke2-agent-{1,2,3}
multipass purge

# Clean local files
rm -rf configs/kubeconfig
```

## Summary

You now have:
- ✅ Production HA RKE2 cluster with 3 servers + 3 agents
- ✅ Full CIS 1.23 hardening enabled
- ✅ Secrets encryption at rest with AES-CBC
- ✅ Comprehensive audit logging
- ✅ Pod Security Standards enforced
- ✅ HAProxy load balancing for API HA
- ✅ 3-node embedded etcd cluster
- ✅ Automated backup solution
- ✅ Prometheus + Grafana monitoring
- ✅ Ultra-fast deployment (~8-10 min)
- ✅ Enterprise-grade security!

RKE2 + Multipass = Maximum Security with Speed!

## Next Steps

1. **Run CIS benchmark**: Use kube-bench for compliance verification
2. **Configure NetworkPolicies**: Implement pod-to-pod security
3. **Setup GitOps**: Install ArgoCD or Flux
4. **Implement RBAC**: Fine-grained access control
5. **Add logging**: Deploy Loki or EFK stack

## Additional Resources

- [RKE2 Hardening Guide](https://docs.rke2.io/security/hardening_guide)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Audit Documentation](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
