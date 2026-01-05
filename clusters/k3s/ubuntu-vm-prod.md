# k3s Production Deployment on Ubuntu VMs - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade k3s cluster on bare metal Ubuntu VMs or cloud instances (AWS, Azure, GCP, DigitalOcean). k3s's lightweight architecture makes it perfect for edge computing, IoT deployments, and cost-effective cloud infrastructure with minimal resource overhead.

## What You'll Build

A production HA k3s cluster with:
- 3 k3s server nodes (embedded etcd)
- 3 k3s agent nodes
- HAProxy load balancer for API HA
- Cloud provider integration (optional)
- Automated etcd snapshots
- Monitoring with Prometheus + Grafana
- Certificate management
- Production security hardening
- Disaster recovery procedures

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│              Cloud Provider or Bare Metal Infrastructure          │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  k3s-lb (10.0.1.10)                                        │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: server-{1,2,3}:6443                           │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  Public IP: Elastic IP / Floating IP                       │  │
│  │  RAM: 1GB | CPU: 1 | Disk: 20GB                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ k3s-server-1       │  │ k3s-server-2   │  │ k3s-server-3    │ │
│  │ 10.0.1.11          │  │ 10.0.1.12      │  │ 10.0.1.13       │ │
│  │                    │  │                │  │                 │ │
│  │ k3s Server:        │  │ k3s Server     │  │ k3s Server      │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ k3s binary     │ │  │ │ k3s binary │ │  │ │ k3s binary  ││ │
│  │ │ etcd (embed)   │ │  │ │ etcd       │ │  │ │ etcd        ││ │
│  │ │ containerd     │ │  │ │ containerd │ │  │ │ containerd  ││ │
│  │ │ flannel        │ │  │ │ flannel    │ │  │ │ flannel     ││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 2GB | CPU: 2  │  │ RAM: 2GB       │  │ RAM: 2GB        │ │
│  │ Disk: 50GB         │  │ Disk: 50GB     │  │ Disk: 50GB      │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │ k3s-agent-1 │    │ k3s-agent-2 │    │ k3s-agent-3 │         ││
│  │ 10.0.1.21   │    │ 10.0.1.22   │    │ 10.0.1.23   │         ││
│  │             │    │             │    │             │         ││
│  │ k3s Agent:  │    │ k3s Agent:  │    │ k3s Agent:  │         ││
│  │ - Workloads │    │ - Workloads │    │ - Workloads │         ││
│  │ - containerd│    │ - containerd│    │ - containerd│         ││
│  │ - flannel   │    │ - flannel   │    │ - flannel   │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 4GB    │    │ RAM: 4GB    │    │ RAM: 4GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  │ Disk: 100GB │    │ Disk: 100GB │    │ Disk: 100GB │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 19GB RAM, 13 CPUs, 400GB Disk                    │
│  Cloud Cost Estimate: ~$150-300/month (varies by provider)       │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Infrastructure Requirements

**Per Node Specifications:**
- **Load Balancer**: 1 CPU, 1GB RAM, 20GB disk
- **Server Nodes**: 2 CPUs, 2GB RAM, 50GB disk (minimum)
- **Agent Nodes**: 2 CPUs, 4GB RAM, 100GB disk (recommended)

**Operating System:**
- Ubuntu 22.04 LTS (recommended)
- Ubuntu 20.04 LTS (supported)

**Network Requirements:**
- Private network between all nodes
- Public IP for load balancer (for external access)
- Ports: 6443 (API), 8472 (Flannel VXLAN), 10250 (Kubelet)

### Cloud Provider Examples

**AWS EC2:**
- Load Balancer: t3.micro
- Servers: t3.small or t3a.small
- Agents: t3.medium or t3a.medium
- Elastic IP for LB
- Security Groups configured

**DigitalOcean:**
- Load Balancer: Basic Droplet ($6/mo)
- Servers: Basic Droplet ($12/mo)
- Agents: Basic Droplet ($18/mo)
- Floating IP for LB
- Cloud Firewall configured

**Azure:**
- Load Balancer: B1s
- Servers: B2s
- Agents: B2ms
- Public IP for LB
- Network Security Group

**Google Cloud:**
- Load Balancer: e2-micro
- Servers: e2-small
- Agents: e2-medium
- Static IP for LB
- Firewall rules configured

## Step 1: Provision Ubuntu VMs

### Option A: AWS EC2

```bash
# Configure AWS CLI
aws configure

# Create security group
aws ec2 create-security-group \
  --group-name k3s-prod-sg \
  --description "k3s Production Cluster"

SG_ID=$(aws ec2 describe-security-groups --group-names k3s-prod-sg --query 'SecurityGroups[0].GroupId' --output text)

# Allow SSH
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp --port 22 --cidr 0.0.0.0/0

# Allow k3s API (6443)
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol tcp --port 6443 --cidr 0.0.0.0/0

# Allow internal traffic
aws ec2 authorize-security-group-ingress \
  --group-id $SG_ID \
  --protocol all --source-group $SG_ID

# Launch instances
# Load Balancer
aws ec2 run-instances \
  --image-id ami-0c7217cdde317cfec \
  --instance-type t3.micro \
  --key-name your-key-pair \
  --security-group-ids $SG_ID \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k3s-lb}]'

# Servers (repeat 3 times)
for i in 1 2 3; do
  aws ec2 run-instances \
    --image-id ami-0c7217cdde317cfec \
    --instance-type t3.small \
    --key-name your-key-pair \
    --security-group-ids $SG_ID \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=k3s-server-$i}]"
done

# Agents (repeat 3 times)
for i in 1 2 3; do
  aws ec2 run-instances \
    --image-id ami-0c7217cdde317cfec \
    --instance-type t3.medium \
    --key-name your-key-pair \
    --security-group-ids $SG_ID \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=k3s-agent-$i}]"
done

# Allocate Elastic IP for LB
aws ec2 allocate-address --domain vpc
# Associate with LB instance
```

### Option B: DigitalOcean

```bash
# Install doctl
snap install doctl
doctl auth init

# Create SSH key
doctl compute ssh-key import k3s-prod --public-key-file ~/.ssh/id_rsa.pub

# Get SSH key ID
KEY_ID=$(doctl compute ssh-key list --format ID --no-header)

# Create droplets
# Load Balancer
doctl compute droplet create k3s-lb \
  --region nyc3 \
  --size s-1vcpu-1gb \
  --image ubuntu-22-04-x64 \
  --ssh-keys $KEY_ID

# Servers
for i in 1 2 3; do
  doctl compute droplet create k3s-server-$i \
    --region nyc3 \
    --size s-2vcpu-2gb \
    --image ubuntu-22-04-x64 \
    --ssh-keys $KEY_ID
done

# Agents
for i in 1 2 3; do
  doctl compute droplet create k3s-agent-$i \
    --region nyc3 \
    --size s-2vcpu-4gb \
    --image ubuntu-22-04-x64 \
    --ssh-keys $KEY_ID
done

# Create floating IP
doctl compute floating-ip create --region nyc3
# Assign to k3s-lb

# Setup firewall
doctl compute firewall create \
  --name k3s-prod-fw \
  --inbound-rules "protocol:tcp,ports:22,sources:0.0.0.0/0 protocol:tcp,ports:6443,sources:0.0.0.0/0" \
  --outbound-rules "protocol:tcp,ports:all,destinations:0.0.0.0/0 protocol:udp,ports:all,destinations:0.0.0.0/0"
```

### Option C: Bare Metal / Manual Setup

Provision 7 Ubuntu 22.04 VMs with the specifications above and configure networking.

## Step 2: Initial Server Configuration

Create an inventory file with your server IPs:

```bash
mkdir -p ~/k3s-ubuntu-prod
cd ~/k3s-ubuntu-prod

cat > inventory.txt <<EOF
# Load Balancer
k3s-lb ansible_host=<LB_PUBLIC_IP> private_ip=10.0.1.10

# Servers
k3s-server-1 ansible_host=<SERVER1_IP> private_ip=10.0.1.11
k3s-server-2 ansible_host=<SERVER2_IP> private_ip=10.0.1.12
k3s-server-3 ansible_host=<SERVER3_IP> private_ip=10.0.1.13

# Agents
k3s-agent-1 ansible_host=<AGENT1_IP> private_ip=10.0.1.21
k3s-agent-2 ansible_host=<AGENT2_IP> private_ip=10.0.1.22
k3s-agent-3 ansible_host=<AGENT3_IP> private_ip=10.0.1.23
EOF

# Update with actual IPs
```

## Step 3: Configure HAProxy Load Balancer

```bash
# SSH to load balancer
ssh ubuntu@<LB_IP>

# Update system
sudo apt update && sudo apt upgrade -y

# Install HAProxy
sudo apt install -y haproxy

# Configure HAProxy
sudo tee /etc/haproxy/haproxy.cfg > /dev/null <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin
    stats timeout 30s
    user haproxy
    group haproxy
    daemon
    maxconn 4096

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
    stats realm k3s\ Production\ HA
    stats auth admin:ProductionK3s2024!
    stats admin if TRUE

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    option log-health-checks
    server k3s-server-1 10.0.1.11:6443 check inter 2000 fall 3 rise 2
    server k3s-server-2 10.0.1.12:6443 check inter 2000 fall 3 rise 2
    server k3s-server-3 10.0.1.13:6443 check inter 2000 fall 3 rise 2
EOF

# Restart HAProxy
sudo systemctl restart haproxy
sudo systemctl enable haproxy

# Verify
sudo systemctl status haproxy

# Exit
exit
```

## Step 4: Install k3s on First Server

```bash
# SSH to first server
ssh ubuntu@<SERVER1_IP>

# Create k3s config directory
sudo mkdir -p /etc/rancher/k3s

# Create configuration file
sudo tee /etc/rancher/k3s/config.yaml > /dev/null <<EOF
# Cluster initialization
cluster-init: true

# Security token (change this!)
token: "ProductionSecureK3sToken123!@#"

# TLS SANs (add your LB public IP/domain)
tls-san:
  - "10.0.1.10"
  - "<LB_PUBLIC_IP>"
  - "k3s.yourdomain.com"

# Disable components
disable:
  - servicelb
  - traefik

# Flannel backend
flannel-backend: vxlan

# Embedded etcd snapshots
etcd-snapshot-schedule-cron: "0 */6 * * *"
etcd-snapshot-retention: 14
etcd-snapshot-dir: /var/lib/rancher/k3s/server/db/snapshots

# Node configuration
node-name: k3s-server-1
node-ip: 10.0.1.11

# Write kubeconfig
write-kubeconfig-mode: "0644"
EOF

# Install k3s server
curl -sfL https://get.k3s.io | sh -s - server

# Wait for k3s to be ready
sudo systemctl status k3s

# Verify node
sudo kubectl get nodes

# Copy kubeconfig for ubuntu user
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config

# Update server address to LB
sed -i 's/127.0.0.1/<LB_PUBLIC_IP>/' ~/.kube/config

# Test
kubectl get nodes

# Exit
exit
```

## Step 5: Join Additional Servers

```bash
# For server 2 and 3, create config and join

# Server 2
ssh ubuntu@<SERVER2_IP>

sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml > /dev/null <<EOF
# Join existing cluster
server: https://10.0.1.10:6443
token: "ProductionSecureK3sToken123!@#"

# TLS SANs
tls-san:
  - "10.0.1.10"
  - "<LB_PUBLIC_IP>"

# Disable components
disable:
  - servicelb
  - traefik

# Flannel backend
flannel-backend: vxlan

# Etcd snapshots
etcd-snapshot-schedule-cron: "0 */6 * * *"
etcd-snapshot-retention: 14

# Node configuration
node-name: k3s-server-2
node-ip: 10.0.1.12
EOF

# Install and join
curl -sfL https://get.k3s.io | sh -s - server

# Wait and verify
sleep 60
sudo kubectl get nodes

exit

# Repeat for server 3 (update IPs accordingly)
ssh ubuntu@<SERVER3_IP>
# ... similar config with node-name: k3s-server-3, node-ip: 10.0.1.13
```

## Step 6: Join Agent Nodes

```bash
# For each agent node

# Agent 1
ssh ubuntu@<AGENT1_IP>

sudo mkdir -p /etc/rancher/k3s
sudo tee /etc/rancher/k3s/config.yaml > /dev/null <<EOF
server: https://10.0.1.10:6443
token: "ProductionSecureK3sToken123!@#"
node-name: k3s-agent-1
node-ip: 10.0.1.21
EOF

# Install k3s agent
curl -sfL https://get.k3s.io | K3S_URL=https://10.0.1.10:6443 \
  K3S_TOKEN=ProductionSecureK3sToken123!@# \
  sh -

exit

# Repeat for agents 2 and 3
```

## Step 7: Verify Cluster

```bash
# Copy kubeconfig from first server
scp ubuntu@<SERVER1_IP>:~/.kube/config ~/.kube/k3s-prod-config

# Set kubeconfig
export KUBECONFIG=~/.kube/k3s-prod-config

# Verify all nodes
kubectl get nodes -o wide

# Expected: 6 nodes (3 control-plane, 3 workers)

# Check system pods
kubectl get pods -A

# Verify etcd cluster
ssh ubuntu@<SERVER1_IP> 'sudo k3s etcd-snapshot ls'
```

## Step 8: Install Cloud Controller Manager (Optional)

### AWS Cloud Controller Manager

```bash
# Create AWS IAM role with required permissions
# Attach to EC2 instances

# Install AWS CCM
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/aws-cloud-controller-manager-daemonset.yaml

# Label nodes with region/zone
kubectl label nodes --all topology.kubernetes.io/region=us-east-1
kubectl label nodes --all topology.kubernetes.io/zone=us-east-1a
```

### DigitalOcean Cloud Controller Manager

```bash
# Create DigitalOcean API token secret
kubectl create secret generic digitalocean \
  --from-literal=access-token=<YOUR_DO_TOKEN> \
  -n kube-system

# Install DO CCM
kubectl apply -f https://raw.githubusercontent.com/digitalocean/digitalocean-cloud-controller-manager/master/releases/v0.1.43.yml
```

## Step 9: Install Storage Solution

### Option A: Longhorn (Recommended for Production)

```bash
# Install Longhorn
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/v1.5.3/deploy/longhorn.yaml

# Wait for Longhorn
kubectl wait --for=condition=ready pod -l app=longhorn-manager -n longhorn-system --timeout=300s

# Set as default StorageClass
kubectl patch storageclass longhorn -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Access Longhorn UI
kubectl port-forward -n longhorn-system svc/longhorn-frontend 8080:80
# Visit http://localhost:8080
```

### Option B: Use Cloud Provider Storage

```bash
# AWS EBS CSI Driver
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.26"

# DigitalOcean Block Storage
kubectl apply -f https://raw.githubusercontent.com/digitalocean/csi-digitalocean/master/deploy/kubernetes/releases/csi-digitalocean-v4.6.1.yaml
```

## Step 10: Install MetalLB

```bash
# Install MetalLB
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

# Wait for ready
kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s

# Configure IP pool (use your private IP range)
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.1.100-10.0.1.120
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
```

## Step 11: Install Ingress Controller

```bash
# Install Nginx Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/cloud/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Get LoadBalancer IP
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

## Step 12: Install Monitoring Stack

```bash
# Create monitoring namespace
kubectl create namespace monitoring

# Add Prometheus repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack
cat > prometheus-values.yaml <<EOF
prometheus:
  prometheusSpec:
    retention: 30d
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: longhorn
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 50Gi

grafana:
  adminPassword: admin123
  service:
    type: LoadBalancer
  persistence:
    enabled: true
    storageClassName: longhorn
    size: 10Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: longhorn
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 10Gi
EOF

helm install prometheus prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f prometheus-values.yaml

# Wait for Grafana
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Get Grafana IP
kubectl get svc -n monitoring prometheus-grafana
```

## Step 13: Setup Automated Backups

```bash
# Create backup script on first server
ssh ubuntu@<SERVER1_IP>

sudo tee /usr/local/bin/k3s-backup.sh > /dev/null <<'BACKUPSCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="/var/lib/rancher/k3s/server/db/snapshots"
S3_BUCKET="s3://your-backup-bucket/k3s-backups"
DATE=$(date +%Y%m%d-%H%M%S)

# Create etcd snapshot (k3s does this automatically via config)
# But we can trigger manually
k3s etcd-snapshot save --name manual-backup-$DATE

# Optional: Upload to S3
if command -v aws &> /dev/null; then
  aws s3 sync $BACKUP_DIR $S3_BUCKET --exclude "*" --include "*.db"
fi

# Cleanup old local snapshots (keep 30 days)
find $BACKUP_DIR -name "*.db" -mtime +30 -delete

echo "Backup completed: $(ls -lh $BACKUP_DIR | tail -5)"
BACKUPSCRIPT

sudo chmod +x /usr/local/bin/k3s-backup.sh

# Setup daily cron
echo "0 2 * * * /usr/local/bin/k3s-backup.sh" | sudo crontab -

exit
```

## Step 14: Security Hardening

```bash
# Enable firewall on all nodes
for host in <SERVER1_IP> <SERVER2_IP> <SERVER3_IP> <AGENT1_IP> <AGENT2_IP> <AGENT3_IP>; do
  ssh ubuntu@$host <<'FIREWALL'
    sudo ufw default deny incoming
    sudo ufw default allow outgoing
    sudo ufw allow 22/tcp
    sudo ufw allow 6443/tcp
    sudo ufw allow 8472/udp
    sudo ufw allow 10250/tcp
    sudo ufw allow from 10.0.1.0/24
    sudo ufw --force enable
FIREWALL
done

# Setup fail2ban on LB
ssh ubuntu@<LB_IP>
sudo apt install -y fail2ban
sudo systemctl enable fail2ban
```

## Step 15: Test High Availability

```bash
# Monitor cluster
watch -n 1 kubectl get nodes

# Stop first server
ssh ubuntu@<SERVER1_IP> 'sudo systemctl stop k3s'

# Cluster still works (2/3 etcd quorum)
kubectl get pods -A

# Restart
ssh ubuntu@<SERVER1_IP> 'sudo systemctl start k3s'

# Wait for node
sleep 60
kubectl get nodes
```

## Step 16: Deploy Production Application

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
        volumeMounts:
        - name: data
          mountPath: /usr/share/nginx/html
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: webapp-pvc
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: webapp-pvc
  namespace: production
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: longhorn
  resources:
    requests:
      storage: 1Gi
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
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - webapp.yourdomain.com
    secretName: webapp-tls
  rules:
  - host: webapp.yourdomain.com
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

# Check pods across nodes
kubectl get pods -n production -o wide
```

## Disaster Recovery

### Restore from Snapshot

```bash
# List snapshots
ssh ubuntu@<SERVER1_IP> 'sudo k3s etcd-snapshot ls'

# Stop k3s on all servers
for ip in <SERVER1_IP> <SERVER2_IP> <SERVER3_IP>; do
  ssh ubuntu@$ip 'sudo systemctl stop k3s'
done

# Restore on first server
ssh ubuntu@<SERVER1_IP>
SNAPSHOT="etcd-snapshot-k3s-server-1-1704398400"
sudo k3s server --cluster-reset --cluster-reset-restore-path=/var/lib/rancher/k3s/server/db/snapshots/$SNAPSHOT
sudo systemctl start k3s
exit

# Wait and verify
sleep 60
kubectl get nodes

# Restart other servers (they'll sync)
for ip in <SERVER2_IP> <SERVER3_IP>; do
  ssh ubuntu@$ip 'sudo systemctl start k3s'
done
```

## Cleanup

```bash
# Uninstall k3s on all nodes
for ip in <ALL_NODE_IPS>; do
  ssh ubuntu@$ip '/usr/local/bin/k3s-uninstall.sh || /usr/local/bin/k3s-agent-uninstall.sh'
done

# Delete cloud resources
# AWS: Terminate EC2 instances, delete security groups
# DigitalOcean: Destroy droplets
```

## Cost Optimization

### AWS Monthly Estimate
- 1x t3.micro (LB): ~$7.50
- 3x t3.small (servers): ~$45
- 3x t3.medium (agents): ~$90
- EBS Storage (400GB): ~$40
- Data Transfer: ~$20
- **Total: ~$200/month**

### DigitalOcean Monthly Estimate
- 1x Basic ($6): $6
- 3x Basic ($12): $36
- 3x Basic ($18): $54
- Block Storage (400GB): $40
- **Total: ~$136/month**

### Cost Reduction Tips
1. Use reserved instances (AWS) or annual billing
2. Auto-scale agents based on workload
3. Use spot instances for non-critical agents
4. Implement cluster autoscaler
5. Right-size nodes based on actual usage

## Summary

You now have:
- ✅ Production HA k3s cluster on Ubuntu VMs
- ✅ 3-node embedded etcd for resilience
- ✅ HAProxy load balancing
- ✅ Cloud provider integration
- ✅ Persistent storage (Longhorn)
- ✅ MetalLB for LoadBalancer services
- ✅ Nginx Ingress Controller
- ✅ Prometheus + Grafana monitoring
- ✅ Automated etcd snapshots
- ✅ Security hardening
- ✅ Disaster recovery procedures
- ✅ Production-ready for cloud or bare metal!

k3s on Ubuntu = Lightweight + Cloud-Ready + Production-Grade!

## Next Steps

1. **Setup CI/CD**: Install ArgoCD or Flux
2. **Configure DNS**: Point domain to LB public IP
3. **SSL Certificates**: Install cert-manager with Let's Encrypt
4. **Implement RBAC**: Fine-grained access control
5. **Add logging**: Deploy Loki or EFK stack
6. **Setup alerting**: Configure Alertmanager rules
7. **Cost monitoring**: Install Kubecost or OpenCost

## Additional Resources

- [k3s Documentation](https://docs.k3s.io/)
- [k3s High Availability](https://docs.k3s.io/datastore/ha-embedded)
- [Longhorn Documentation](https://longhorn.io/docs/)
- [Cloud Provider Guides](https://kubernetes.io/docs/concepts/cluster-administration/cloud-providers/)
