# k3s Deployment on Ubuntu VM - Development Environment

## Overview

This guide demonstrates deploying k3s directly on Ubuntu VMs, cloud instances, or bare metal servers. No nested virtualization required - perfect for cloud providers (AWS EC2, Azure, GCP), physical servers, or when you want maximum performance.

## What You'll Build

A lightweight k3s cluster with:
- Direct installation on Ubuntu 20.04/22.04
- Single binary, ~70MB download
- ~500MB RAM minimum usage
- 1 server + optional agents
- Perfect for cloud VMs and edge devices
- Production-ready but ultra-lightweight

## Prerequisites

### Hardware Requirements

**Minimum (Single Server):**
- 1 CPU core
- 512MB RAM
- 5GB disk space
- Ubuntu 20.04/22.04 LTS

**Recommended:**
- 2+ CPU cores
- 2GB+ RAM
- 15GB+ disk space
- Ubuntu 22.04 LTS

**Multi-Node:**
- Server: 2 CPU, 2GB RAM, 15GB disk
- Agents: 2 CPU, 1GB RAM, 10GB disk each

### Network Requirements

- Port 6443: Kubernetes API (incoming)
- Port 10250: Kubelet metrics (internal)
- Port 8472: Flannel VXLAN (if using multi-node)
- Port 51820: Flannel WireGuard (if using multi-node with WireGuard)
- Port 51821: Flannel WireGuard IPv6 (if using IPv6)

### Supported Platforms

- AWS EC2 instances
- Azure VMs
- Google Cloud Compute Engine
- DigitalOcean Droplets
- Physical servers
- Any Ubuntu 20.04/22.04 machine

## Architecture

```
┌────────────────────────────────────────────────────────┐
│           Ubuntu VM / Cloud Instance / Server          │
│                                                         │
│  ┌──────────────────────────────────────────────────┐ │
│  │         k3s Server Process                       │ │
│  │         (Single Binary: /usr/local/bin/k3s)      │ │
│  │                                                   │ │
│  │  Embedded Components:                            │ │
│  │  ┌────────────────────────────────────────────┐  │ │
│  │  │  Control Plane:                            │  │ │
│  │  │  - kube-apiserver                          │  │ │
│  │  │  - kube-controller-manager                 │  │ │
│  │  │  - kube-scheduler                          │  │ │
│  │  │  - embedded etcd (SQLite by default)       │  │ │
│  │  │  - cloud-controller-manager                │  │ │
│  │  └────────────────────────────────────────────┘  │ │
│  │                                                   │ │
│  │  ┌────────────────────────────────────────────┐  │ │
│  │  │  Node Components:                          │  │ │
│  │  │  - kubelet                                 │  │ │
│  │  │  - containerd (embedded)                   │  │ │
│  │  │  - Flannel CNI                             │  │ │
│  │  └────────────────────────────────────────────┘  │ │
│  │                                                   │ │
│  │  ┌────────────────────────────────────────────┐  │ │
│  │  │  Built-in Addons:                          │  │ │
│  │  │  - CoreDNS                                 │  │ │
│  │  │  - Traefik Ingress (optional)              │  │ │
│  │  │  - ServiceLB (MetalLB replacement)         │  │ │
│  │  │  - Local-path-provisioner                  │  │ │
│  │  │  - Network Policy Controller               │  │ │
│  │  └────────────────────────────────────────────┘  │ │
│  │                                                   │ │
│  │  Systemd Service: k3s.service                    │ │
│  └──────────────────────────────────────────────────┘ │
│                                                         │
│  OS: Ubuntu 20.04/22.04 LTS                            │
│  Public IP: X.X.X.X | Private IP: Y.Y.Y.Y             │
└────────────────────────────────────────────────────────┘
```

## Step 1: Prepare Ubuntu System

### Update System

```bash
# Update packages
sudo apt update
sudo apt upgrade -y

# Install helpful utilities
sudo apt install -y curl wget vim htop net-tools

# Verify kernel version (3.10+ required)
uname -r

# Check available resources
free -h
df -h
```

### Configure Firewall (if enabled)

```bash
# Check if UFW is active
sudo ufw status

# If active, allow k3s ports
sudo ufw allow 6443/tcp comment 'Kubernetes API'
sudo ufw allow 10250/tcp comment 'Kubelet metrics'

# For multi-node (Flannel VXLAN)
sudo ufw allow 8472/udp comment 'Flannel VXLAN'

# Reload firewall
sudo ufw reload
```

### Disable Swap (Recommended)

```bash
# Check if swap is enabled
sudo swapon --show

# Disable swap temporarily
sudo swapoff -a

# Disable swap permanently
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Verify
free -h
```

## Step 2: Install k3s Server

### Quick Installation (Default Options)

```bash
# Install k3s server with defaults
curl -sfL https://get.k3s.io | sh -

# Takes 1-2 minutes:
# - Downloads k3s binary (~70MB)
# - Installs systemd service
# - Starts k3s server
# - Generates kubeconfig

# Check installation status
sudo systemctl status k3s

# Verify node is ready
sudo k3s kubectl get nodes

# Expected output:
# NAME        STATUS   ROLES                  AGE   VERSION
# hostname    Ready    control-plane,master   1m    v1.28.5+k3s1
```

**What just happened:**
1. Downloaded k3s binary to `/usr/local/bin/k3s`
2. Created systemd service `/etc/systemd/system/k3s.service`
3. Started k3s server process
4. Generated kubeconfig at `/etc/rancher/k3s/k3s.yaml`
5. Created kubectl symlink at `/usr/local/bin/kubectl`

### Custom Installation (Production-Ready)

```bash
# Install with custom options
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
  --write-kubeconfig-mode 644 \
  --disable traefik \
  --node-name k3s-server-1 \
  --cluster-cidr 10.42.0.0/16 \
  --service-cidr 10.43.0.0/16 \
  --cluster-dns 10.43.0.10 \
  --tls-san $(hostname -I | awk '{print $1}')" sh -
```

**Installation options explained:**
- `--write-kubeconfig-mode 644`: Makes kubeconfig readable by non-root
- `--disable traefik`: Disable Traefik ingress (install custom later)
- `--node-name`: Custom node name
- `--cluster-cidr`: Pod network CIDR
- `--service-cidr`: Service network CIDR
- `--tls-san`: Add IP to API server certificate

### Verify Installation

```bash
# Check k3s service
sudo systemctl status k3s

# View k3s version
k3s --version

# Check node
sudo k3s kubectl get nodes

# Check system pods
sudo k3s kubectl get pods -A

# View k3s process
ps aux | grep k3s

# Check resource usage (should be ~500MB RAM)
sudo systemctl status k3s | grep Memory
```

## Step 3: Configure kubectl Access

### Option A: Use k3s kubectl

```bash
# k3s includes kubectl
sudo k3s kubectl get nodes
sudo k3s kubectl get pods -A

# Create alias for convenience
echo "alias kubectl='sudo k3s kubectl'" >> ~/.bashrc
source ~/.bashrc

# Now use kubectl directly
kubectl get nodes
```

### Option B: Install Standard kubectl

```bash
# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Copy kubeconfig for current user
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config

# Test
kubectl get nodes

# Setup bash completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

### Option C: Remote Access from Another Machine

```bash
# On k3s server, get kubeconfig
sudo cat /etc/rancher/k3s/k3s.yaml

# Copy to remote machine
# Replace 127.0.0.1 with server's IP address
scp user@k3s-server:/etc/rancher/k3s/k3s.yaml ~/.kube/k3s-config

# Edit server address
sed -i 's/127.0.0.1/YOUR_SERVER_IP/g' ~/.kube/k3s-config

# Use it
export KUBECONFIG=~/.kube/k3s-config
kubectl get nodes
```

## Step 4: Verify Cluster Components

```bash
# Check all system components
kubectl get pods -n kube-system

# Expected pods:
# - coredns-*: DNS server
# - local-path-provisioner-*: Storage provisioner
# - metrics-server-*: Resource metrics
# - traefik-* (if not disabled): Ingress controller

# Check nodes
kubectl get nodes -o wide

# Check cluster info
kubectl cluster-info

# Check component health
kubectl get componentstatuses

# View k3s configuration
sudo cat /etc/systemd/system/k3s.service.env

# Check logs
sudo journalctl -u k3s -n 50
```

## Step 5: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine --replicas=2 -n demo

# Expose service
kubectl expose deployment nginx --port=80 --type=ClusterIP -n demo

# Wait for pods
kubectl wait --for=condition=ready pod -l app=nginx -n demo --timeout=60s

# Check deployment
kubectl get all -n demo

# Test service (from within server)
kubectl run curl-test --image=curlimages/curl -i --rm --restart=Never -- \
  curl -s nginx.demo.svc.cluster.local

# Should see nginx welcome page HTML
```

## Step 6: Test Storage (Local-Path Provisioner)

k3s includes local-path-provisioner by default!

```bash
# Check storage class
kubectl get storageclass

# Should show:
# NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
# local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer

# Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: demo
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
EOF

# Create pod with PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
  namespace: demo
spec:
  containers:
  - name: test
    image: busybox
    command: ["sh", "-c", "echo 'k3s storage works!' > /data/test.txt && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: test-pvc
EOF

# Wait for pod
kubectl wait --for=condition=ready pod/storage-test -n demo --timeout=60s

# Verify storage
kubectl exec storage-test -n demo -- cat /data/test.txt

# Check where data is stored on host
sudo ls -la /var/lib/rancher/k3s/storage/

# PVC is bound and data persists!
kubectl get pvc -n demo
```

## Step 7: Configure Ingress (Optional)

### Option A: Use Built-in Traefik

If you didn't disable Traefik during installation:

```bash
# Check Traefik
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# Create ingress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: demo
spec:
  rules:
  - host: nginx.local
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

# Test ingress
curl -H "Host: nginx.local" http://localhost
```

### Option B: Install Nginx Ingress

If you disabled Traefik:

```bash
# Install nginx ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/cloud/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Create ingress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: demo
spec:
  ingressClassName: nginx
  rules:
  - host: nginx.local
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

# Test
curl -H "Host: nginx.local" http://localhost
```

## Step 8: Add Agent Nodes (Multi-Node Setup)

### Get Server Token

On the k3s server:

```bash
# Get node token
sudo cat /var/lib/rancher/k3s/server/node-token

# Save this token, you'll need it for agents
# Example: K10abc123def456...
```

### Install k3s Agent

On each agent/worker node:

```bash
# Set variables
K3S_TOKEN="YOUR_TOKEN_FROM_SERVER"
K3S_URL="https://SERVER_IP:6443"

# Install agent
curl -sfL https://get.k3s.io | K3S_URL="$K3S_URL" K3S_TOKEN="$K3S_TOKEN" sh -

# Check status
sudo systemctl status k3s-agent

# The agent will automatically join the cluster
```

### Verify Multi-Node Cluster

On the server:

```bash
# Check nodes
kubectl get nodes

# Should show server + agents:
# NAME          STATUS   ROLES                  AGE   VERSION
# k3s-server-1  Ready    control-plane,master   10m   v1.28.5+k3s1
# k3s-agent-1   Ready    <none>                 2m    v1.28.5+k3s1

# Check node details
kubectl get nodes -o wide

# Test pod scheduling on agents
kubectl create deployment test --image=nginx:alpine --replicas=3 -n demo
kubectl get pods -n demo -o wide

# Pods should be distributed across nodes
```

## Step 9: Install Monitoring (Optional)

### Install Metrics Server (if not present)

```bash
# Check if metrics server exists
kubectl get deployment metrics-server -n kube-system

# If not present, k3s includes it by default
# Wait for it to be ready
kubectl wait --for=condition=available deployment/metrics-server -n kube-system --timeout=60s

# Test metrics
kubectl top nodes
kubectl top pods -A
```

### Install Simple Prometheus Stack

```bash
# Add Prometheus helm repo (install helm first if needed)
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install kube-prometheus-stack (lightweight version)
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false

# Check installation
kubectl get pods -n monitoring

# Access Grafana (default password: prom-operator)
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
# Access at http://localhost:3000
```

## Common Operations

### Restart k3s Service

```bash
# Restart k3s
sudo systemctl restart k3s

# Check status
sudo systemctl status k3s

# Verify cluster
kubectl get nodes
```

### View k3s Logs

```bash
# Recent logs
sudo journalctl -u k3s -n 100

# Follow logs
sudo journalctl -u k3s -f

# Logs since boot
sudo journalctl -u k3s -b
```

### Upgrade k3s

```bash
# Check current version
k3s --version

# Install specific version
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=v1.28.6+k3s1 sh -

# Or upgrade to latest
curl -sfL https://get.k3s.io | sh -

# Verify upgrade
k3s --version
kubectl get nodes

# For agents, run the same command on each agent node
```

### Backup k3s

```bash
# Backup script
sudo cat > /usr/local/bin/k3s-backup.sh <<'EOF'
#!/bin/bash
BACKUP_DIR="/backup/k3s-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

# Backup k3s data
cp -r /var/lib/rancher/k3s "$BACKUP_DIR/"

# Backup configuration
cp /etc/rancher/k3s/k3s.yaml "$BACKUP_DIR/"

# Backup etcd snapshot
k3s etcd-snapshot save --name backup-$(date +%Y%m%d-%H%M%S)

echo "Backup completed: $BACKUP_DIR"
EOF

sudo chmod +x /usr/local/bin/k3s-backup.sh

# Run backup
sudo /usr/local/bin/k3s-backup.sh
```

### Restore k3s

```bash
# List snapshots
sudo k3s etcd-snapshot list

# Restore from snapshot
sudo k3s server \
  --cluster-reset \
  --cluster-reset-restore-path=/var/lib/rancher/k3s/server/db/snapshots/backup-YYYYMMDD-HHMMSS
```

## Cloud-Specific Configurations

### AWS EC2

```bash
# Install k3s with AWS cloud provider
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
  --kubelet-arg cloud-provider=external" sh -

# Install AWS cloud controller manager
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/aws-cloud-controller-manager-daemonset.yaml
```

### Azure VM

```bash
# Install k3s
curl -sfL https://get.k3s.io | sh -

# No special configuration needed
# Azure CNI can be added separately if needed
```

### GCP Compute Engine

```bash
# Install k3s
curl -sfL https://get.k3s.io | sh -

# For GCP features, install cloud controller
# (optional, most features work out of the box)
```

### DigitalOcean Droplet

```bash
# Install k3s
curl -sfL https://get.k3s.io | sh -

# Install DigitalOcean CCM (for LoadBalancer support)
kubectl apply -f https://raw.githubusercontent.com/digitalocean/digitalocean-cloud-controller-manager/master/releases/v0.1.43.yml
```

## Troubleshooting

### Issue: k3s Service Won't Start

```bash
# Check service status
sudo systemctl status k3s

# View detailed logs
sudo journalctl -u k3s -xe

# Check for port conflicts
sudo netstat -tulpn | grep -E '6443|10250'

# Check k3s binary
which k3s
k3s --version

# Try manual start for debugging
sudo k3s server --log /tmp/k3s.log
```

### Issue: Pods Stuck in Pending

```bash
# Describe pod
kubectl describe pod POD_NAME -n NAMESPACE

# Check node status
kubectl describe node

# Check events
kubectl get events -A --sort-by='.lastTimestamp'

# Common causes:
# 1. Insufficient resources
# 2. CNI not ready
# 3. Node not ready
```

### Issue: Cannot Connect to API Server

```bash
# Check API server is running
sudo systemctl status k3s

# Check port
sudo netstat -tulpn | grep 6443

# Check firewall
sudo ufw status

# Verify certificate
openssl s_client -connect localhost:6443 -showcerts

# Check kubeconfig
cat ~/.kube/config | grep server:
```

### Issue: High Memory Usage

```bash
# Check k3s memory usage
ps aux | grep k3s
sudo systemctl status k3s | grep Memory

# If too high, consider:
# 1. Disable unused components
# 2. Limit pod resources
# 3. Add more RAM

# Restart k3s
sudo systemctl restart k3s
```

### Issue: Storage Issues

```bash
# Check local-path-provisioner
kubectl get pods -n kube-system -l app=local-path-provisioner

# Check storage location
sudo ls -la /var/lib/rancher/k3s/storage/

# Check disk space
df -h /var/lib/rancher/k3s/

# View provisioner logs
kubectl logs -n kube-system -l app=local-path-provisioner
```

## Performance Optimization

### Reduce Resource Usage

```bash
# Uninstall k3s
/usr/local/bin/k3s-uninstall.sh

# Reinstall with minimal components
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
  --disable traefik \
  --disable servicelb \
  --disable metrics-server" sh -

# Now ~300MB RAM instead of ~500MB
```

### Optimize for Production

```bash
# Uninstall existing
/usr/local/bin/k3s-uninstall.sh

# Install with production settings
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
  --write-kubeconfig-mode 644 \
  --disable traefik \
  --node-name $(hostname) \
  --kube-apiserver-arg audit-log-path=/var/log/k3s-audit.log \
  --kube-apiserver-arg audit-log-maxage=30 \
  --kube-apiserver-arg audit-log-maxbackup=10 \
  --kube-apiserver-arg audit-log-maxsize=100 \
  --secrets-encryption" sh -
```

## Security Hardening

### Basic Security

```bash
# Install with security options
curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server \
  --write-kubeconfig-mode 600 \
  --secrets-encryption \
  --protect-kernel-defaults \
  --kube-apiserver-arg anonymous-auth=false" sh -

# Restrict kubeconfig access
sudo chmod 600 /etc/rancher/k3s/k3s.yaml

# Enable firewall
sudo ufw enable
sudo ufw allow 6443/tcp
sudo ufw allow from 10.42.0.0/16  # Pod network
```

### Network Policies

```bash
# k3s supports network policies via CNI
# Create default deny policy
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: demo
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
EOF

# Allow specific traffic as needed
```

## Daily Workflow

### Development Routine

```bash
# Check cluster status
kubectl get nodes
kubectl get pods -A

# Deploy application
kubectl apply -f app.yaml

# Watch deployment
kubectl get pods -w

# View logs
kubectl logs -f deployment/myapp

# Test service
kubectl port-forward svc/myapp 8080:80

# Make changes and redeploy
kubectl rollout restart deployment/myapp
```

### Maintenance Tasks

```bash
# Weekly: Check updates
k3s --version
curl -s https://update.k3s.io/v1-release/channels/stable | grep data

# Monthly: Backup
sudo /usr/local/bin/k3s-backup.sh

# Quarterly: Review resources
kubectl top nodes
kubectl top pods -A
```

## Cleanup

### Remove Test Resources

```bash
kubectl delete namespace demo
```

### Uninstall k3s Server

```bash
# Stop k3s
sudo systemctl stop k3s

# Uninstall (removes everything)
/usr/local/bin/k3s-uninstall.sh

# Verify removal
which k3s  # Should return nothing
sudo systemctl status k3s  # Should fail
```

### Uninstall k3s Agent

```bash
# On agent nodes
/usr/local/bin/k3s-agent-uninstall.sh
```

## Comparison: k3s vs Others on Ubuntu

| Feature | k3s | RKE2 | kubeadm |
|---------|-----|------|---------|
| **Install Time** | 1-2 min | 3-5 min | 5-10 min |
| **RAM Usage** | ~500MB | ~700MB | ~1.5GB |
| **Binary Size** | ~70MB | ~100MB | Multiple |
| **Components** | Single binary | Single binary | Many packages |
| **Security** | Standard | CIS hardened | Standard |
| **Production** | Yes | Yes | Yes |
| **Edge/IoT** | Perfect | Good | Not ideal |

## Summary

You now have:
- ✅ k3s running directly on Ubuntu
- ✅ Lightweight ~500MB RAM usage
- ✅ Single binary installation
- ✅ Built-in storage provisioner
- ✅ Optional ingress controller
- ✅ Perfect for cloud VMs and edge
- ✅ Multi-node capable
- ✅ Production-ready

k3s on Ubuntu = Maximum simplicity + Minimum resources!

## Next Steps

1. **Deploy real applications**: Test your workloads
2. **Try multi-node**: Add agent nodes
3. **Configure monitoring**: Install Prometheus/Grafana
4. **Setup backups**: Automate etcd snapshots
5. **Harden security**: Implement network policies
6. **Explore cloud integration**: Cloud controller managers

## Additional Resources

- [k3s Documentation](https://docs.k3s.io/)
- [k3s GitHub](https://github.com/k3s-io/k3s)
- [Rancher Documentation](https://rancher.com/docs/)
- [Cloud Provider Integrations](https://kubernetes.io/docs/concepts/cluster-administration/cloud-providers/)
