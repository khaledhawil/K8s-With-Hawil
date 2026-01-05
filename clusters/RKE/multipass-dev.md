# RKE Deployment with Multipass - Development Environment

## Overview

This guide demonstrates deploying a development RKE cluster using Multipass, Canonical's lightweight VM manager. Multipass provides faster VM creation and better host integration compared to Vagrant, making it ideal for quick development iterations.

## What You'll Build

A lightweight RKE cluster with:
- 1 all-in-one node (control plane + etcd + worker)
- Or 1 control plane + 1 worker node
- Fast VM creation and management
- Native cloud-init integration
- Excellent for rapid development and testing

## What is Multipass?

Multipass is a lightweight VM manager that:
- Uses native hypervisors (KVM on Linux, Hyper-V on Windows, HyperKit on macOS)
- Creates Ubuntu VMs in seconds
- Integrates seamlessly with host filesystem
- Uses cloud-init for configuration
- Requires minimal resources

**Advantages over Vagrant:**
- Faster VM creation (10-30 seconds vs 5-10 minutes)
- Lower memory overhead
- Better file sharing performance
- Simpler CLI interface
- Native Ubuntu images

## Prerequisites

### Host System Requirements
- Ubuntu 20.04 or 22.04 LTS
- Minimum 4GB RAM (8GB recommended)
- Minimum 2 CPU cores
- 20GB available disk space
- KVM support (usually enabled by default on Linux)

### Install Multipass

```bash
# Install Multipass using snap
sudo snap install multipass

# Verify installation
multipass version

# Check available Ubuntu images
multipass find

# Test Multipass
multipass launch --name test-vm
multipass list
multipass delete test-vm
multipass purge
```

**Why Multipass?**
- Official Canonical tool for Ubuntu VMs
- Optimized for development workflows
- Minimal configuration required
- Fast and lightweight
- Cloud-init support out of the box

## Step 1: Download RKE Binary

```bash
# Create project directory
mkdir -p ~/rke-multipass-dev
cd ~/rke-multipass-dev

# Download RKE
RKE_VERSION="v1.5.6"
wget https://github.com/rancher/rke/releases/download/${RKE_VERSION}/rke_linux-amd64
mv rke_linux-amd64 rke
chmod +x rke

# Verify
./rke --version
```

## Step 2: Create cloud-init Configuration

Cloud-init automates VM setup. Create a configuration file:

### Option A: Single-Node Cluster

```bash
cat > cloud-init-rke.yaml <<'EOF'
#cloud-config

# Update and upgrade packages
package_update: true
package_upgrade: true

# Install required packages
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - software-properties-common
  - docker.io

# Run commands to configure system
runcmd:
  # Configure Docker
  - systemctl enable docker
  - systemctl start docker
  - usermod -aG docker ubuntu
  
  # Disable swap
  - swapoff -a
  - sed -i '/swap/d' /etc/fstab
  
  # Load kernel modules
  - modprobe br_netfilter
  - echo "br_netfilter" > /etc/modules-load.d/br_netfilter.conf
  
  # Set sysctl parameters
  - sysctl -w net.bridge.bridge-nf-call-iptables=1
  - sysctl -w net.ipv4.ip_forward=1
  - echo "net.bridge.bridge-nf-call-iptables=1" >> /etc/sysctl.conf
  - echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
  
  # Configure Docker daemon
  - |
    cat > /etc/docker/daemon.json <<DOCKEREOF
    {
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "10m",
        "max-file": "3"
      }
    }
    DOCKEREOF
  - systemctl restart docker

# Set hostname
hostname: rke-dev

# Set timezone
timezone: UTC

# Final message
final_message: "RKE node is ready after $UPTIME seconds"
EOF
```

**Cloud-init explained:**
- **package_update/upgrade**: Ensures system is up-to-date
- **packages**: Installs Docker and dependencies
- **runcmd**: Executes setup commands in order
- **hostname**: Sets predictable hostname
- **final_message**: Indicates when initialization is complete

## Step 3: Launch VM

Create the VM with cloud-init configuration:

```bash
# Launch single-node VM
multipass launch 22.04 \
  --name rke-dev \
  --cpus 2 \
  --memory 3G \
  --disk 20G \
  --cloud-init cloud-init-rke.yaml

# Wait for cloud-init to complete (1-2 minutes)
multipass exec rke-dev -- cloud-init status --wait

# Verify Docker is running
multipass exec rke-dev -- docker --version
multipass exec rke-dev -- systemctl is-active docker
```

**Launch parameters:**
- **22.04**: Ubuntu 22.04 LTS image
- **--cpus 2**: Allocate 2 CPU cores
- **--memory 3G**: Allocate 3GB RAM
- **--disk 20G**: Allocate 20GB disk
- **--cloud-init**: Apply configuration during boot

### Option B: Multi-Node Cluster

For a multi-node setup, create multiple VMs:

```bash
# Launch control plane node
multipass launch 22.04 \
  --name rke-control \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-rke.yaml

# Launch worker node
multipass launch 22.04 \
  --name rke-worker1 \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-rke.yaml

# Wait for both nodes to be ready
multipass exec rke-control -- cloud-init status --wait
multipass exec rke-worker1 -- cloud-init status --wait

# List all VMs
multipass list
```

## Step 4: Configure SSH Access

Set up passwordless SSH access for RKE:

```bash
# Generate SSH key if you don't have one
if [ ! -f ~/.ssh/id_rsa ]; then
  ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa -N ""
fi

# Copy SSH key to VM(s)
multipass exec rke-dev -- bash -c "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
cat ~/.ssh/id_rsa.pub | multipass exec rke-dev -- bash -c "cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

# For multi-node, repeat for each node
# multipass exec rke-control -- bash -c "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
# cat ~/.ssh/id_rsa.pub | multipass exec rke-control -- bash -c "cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
# multipass exec rke-worker1 -- bash -c "mkdir -p ~/.ssh && chmod 700 ~/.ssh"
# cat ~/.ssh/id_rsa.pub | multipass exec rke-worker1 -- bash -c "cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

# Get VM IP address
VM_IP=$(multipass info rke-dev --format json | jq -r '.info["rke-dev"].ipv4[0]')
echo "VM IP: $VM_IP"

# Test SSH access
ssh -o StrictHostKeyChecking=no ubuntu@$VM_IP "hostname && docker --version"
```

**Why SSH setup matters:**
- RKE requires passwordless SSH to all nodes
- Multipass VMs use 'ubuntu' user by default
- SSH keys provide secure, automated access

## Step 5: Create RKE Cluster Configuration

Create cluster.yml with VM IP addresses:

### Single-Node Configuration

```bash
# Get VM IP
VM_IP=$(multipass info rke-dev --format json | jq -r '.info["rke-dev"].ipv4[0]')

# Create cluster configuration
cat > cluster.yml <<EOF
# Development RKE Cluster Configuration

kubernetes_version: "v1.28.7-rancher1-1"

nodes:
  - address: ${VM_IP}
    hostname_override: rke-dev
    user: ubuntu
    role: [controlplane, etcd, worker]
    ssh_key_path: ~/.ssh/id_rsa

network:
  plugin: canal
  options:
    canal_flannel_backend_type: vxlan

dns:
  provider: coredns

ingress:
  provider: none

monitoring:
  provider: metrics-server

authentication:
  strategy: x509

cluster_name: rke-multipass-dev
EOF

echo "Cluster configuration created with VM IP: $VM_IP"
```

**Why use IP instead of hostname?**
- Multipass VMs get dynamic IPs from libvirt network
- IPs are stable for the VM's lifetime
- Simpler than configuring DNS

### Multi-Node Configuration

```bash
# Get IPs for all nodes
CONTROL_IP=$(multipass info rke-control --format json | jq -r '.info["rke-control"].ipv4[0]')
WORKER1_IP=$(multipass info rke-worker1 --format json | jq -r '.info["rke-worker1"].ipv4[0]')

# Create cluster configuration
cat > cluster.yml <<EOF
kubernetes_version: "v1.28.7-rancher1-1"

nodes:
  - address: ${CONTROL_IP}
    hostname_override: rke-control
    user: ubuntu
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
    
  - address: ${WORKER1_IP}
    hostname_override: rke-worker1
    user: ubuntu
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa

network:
  plugin: canal
  options:
    canal_flannel_backend_type: vxlan

dns:
  provider: coredns

ingress:
  provider: none

monitoring:
  provider: metrics-server

authentication:
  strategy: x509

cluster_name: rke-multipass-dev
EOF

echo "Multi-node cluster configuration created"
echo "Control plane: $CONTROL_IP"
echo "Worker 1: $WORKER1_IP"
```

## Step 6: Deploy RKE Cluster

Deploy Kubernetes using RKE:

```bash
# Deploy cluster
./rke up

# Expected time: 5-10 minutes
# RKE will:
# 1. Connect to nodes via SSH
# 2. Verify Docker is running
# 3. Deploy etcd cluster
# 4. Deploy control plane components
# 5. Deploy worker components
# 6. Install network plugin
# 7. Install DNS and monitoring
```

**Expected output:**
```
INFO[0000] Building Kubernetes cluster
INFO[0000] [dialer] Setup tunnel for host [10.x.x.x]
INFO[0001] [network] Deploying port listener containers
INFO[0002] [network] Port listener containers deployed successfully
...
INFO[0300] Finished building Kubernetes cluster successfully
```

## Step 7: Configure kubectl

Set up kubectl to access your cluster:

```bash
# Copy kubeconfig
mkdir -p ~/.kube
cp kube_config_cluster.yml ~/.kube/config

# Or use environment variable
export KUBECONFIG=$(pwd)/kube_config_cluster.yml

# Verify cluster access
kubectl cluster-info
kubectl get nodes

# Expected output:
# NAME       STATUS   ROLES                      AGE   VERSION
# rke-dev    Ready    controlplane,etcd,worker   2m    v1.28.7
```

## Step 8: Verify Cluster

Check all components are healthy:

```bash
# Check nodes
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# All pods should be Running or Completed
# Expected pods:
# - canal-xxxxx (2/2 Running)
# - coredns-xxxxx (1/1 Running, 2 replicas)
# - coredns-autoscaler-xxxxx (1/1 Running)
# - metrics-server-xxxxx (1/1 Running)

# Check resource usage
kubectl top nodes
kubectl top pods -A
```

## Step 9: Deploy Test Application

Test cluster functionality:

```bash
# Create test namespace
kubectl create namespace test-app

# Deploy NGINX
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-test
  namespace: test-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  namespace: test-app
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
  type: ClusterIP
EOF

# Wait for pods
kubectl wait --for=condition=ready pod -l app=nginx -n test-app --timeout=60s

# Check deployment
kubectl get all -n test-app

# Test service
kubectl run curl-test --image=curlimages/curl:8.1.0 --rm -it --restart=Never -- \
  curl http://nginx-service.test-app.svc.cluster.local
```

## Step 10: Access Application

Access your application using port-forwarding or NodePort:

### Port Forward

```bash
# Forward to local port
kubectl port-forward -n test-app svc/nginx-service 8080:80 &

# Test
curl http://localhost:8080

# Stop port forward
pkill -f "port-forward"
```

### NodePort

```bash
# Change service type
kubectl patch svc nginx-service -n test-app -p '{"spec":{"type":"NodePort"}}'

# Get NodePort
NODE_PORT=$(kubectl get svc nginx-service -n test-app -o jsonpath='{.spec.ports[0].nodePort}')

# Get VM IP
VM_IP=$(multipass info rke-dev --format json | jq -r '.info["rke-dev"].ipv4[0]')

# Test from host
curl http://${VM_IP}:${NODE_PORT}
```

## Multipass-Specific Features

### File Sharing

Multipass provides easy file sharing between host and VM:

```bash
# Mount host directory in VM
multipass mount ~/my-projects rke-dev:/home/ubuntu/projects

# Verify mount
multipass exec rke-dev -- ls -la /home/ubuntu/projects

# Unmount when done
multipass unmount rke-dev:/home/ubuntu/projects
```

**Use cases:**
- Share code directories for development
- Copy configuration files
- Access logs from host

### Shell Access

Quick shell access to VMs:

```bash
# Open interactive shell
multipass shell rke-dev

# Run commands directly
multipass exec rke-dev -- kubectl get nodes

# View Docker containers
multipass exec rke-dev -- sudo docker ps
```

### VM Management

Manage VM lifecycle easily:

```bash
# Stop VM (preserves state)
multipass stop rke-dev

# Start VM
multipass start rke-dev

# Restart VM
multipass restart rke-dev

# Get VM info
multipass info rke-dev

# Get VM IP quickly
multipass list | grep rke-dev
```

## Development Workflow

### Quick Cluster Reset

```bash
# Remove Kubernetes (keep VM)
./rke remove

# Redeploy cluster
./rke up

# This is faster than recreating VMs
```

### Adding Worker Node

```bash
# Launch new worker
multipass launch 22.04 \
  --name rke-worker2 \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-rke.yaml

# Wait for ready
multipass exec rke-worker2 -- cloud-init status --wait

# Copy SSH key
cat ~/.ssh/id_rsa.pub | multipass exec rke-worker2 -- bash -c "cat >> ~/.ssh/authorized_keys"

# Get IP
WORKER2_IP=$(multipass info rke-worker2 --format json | jq -r '.info["rke-worker2"].ipv4[0]')

# Add to cluster.yml
cat >> cluster.yml <<EOF
  - address: ${WORKER2_IP}
    hostname_override: rke-worker2
    user: ubuntu
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa
EOF

# Update cluster
./rke up

# Verify
kubectl get nodes
```

### Snapshots (Instance Backup)

```bash
# Take snapshot before changes
multipass stop rke-dev
multipass snapshot rke-dev --name working-state

# Make changes, test...

# If something breaks, restore
multipass restore rke-dev.working-state

# List snapshots
multipass list --snapshots

# Delete snapshot
multipass delete rke-dev.working-state
```

## Troubleshooting

### Issue: Cannot Connect to VM via SSH

```bash
# Check VM is running
multipass list

# Check VM IP
multipass info rke-dev

# Test SSH manually
VM_IP=$(multipass info rke-dev --format json | jq -r '.info["rke-dev"].ipv4[0]')
ssh -v ubuntu@$VM_IP

# If connection refused, check SSH service in VM
multipass shell rke-dev
sudo systemctl status ssh
exit
```

### Issue: Cloud-init Failed

```bash
# Check cloud-init status
multipass exec rke-dev -- cloud-init status

# View cloud-init logs
multipass exec rke-dev -- cat /var/log/cloud-init.log

# View cloud-init output
multipass exec rke-dev -- cat /var/log/cloud-init-output.log

# If failed, recreate VM
multipass delete rke-dev
multipass purge
multipass launch 22.04 --name rke-dev --cloud-init cloud-init-rke.yaml
```

### Issue: Docker Not Running

```bash
# Check Docker status
multipass exec rke-dev -- sudo systemctl status docker

# Start Docker
multipass exec rke-dev -- sudo systemctl start docker

# Enable Docker on boot
multipass exec rke-dev -- sudo systemctl enable docker

# Check Docker logs
multipass exec rke-dev -- sudo journalctl -u docker -n 50
```

### Issue: Out of Disk Space

```bash
# Check disk usage
multipass exec rke-dev -- df -h

# Clean Docker images
multipass exec rke-dev -- sudo docker system prune -a -f

# If still full, need to recreate VM with more disk
multipass stop rke-dev
multipass delete rke-dev
multipass launch 22.04 --name rke-dev --disk 30G --cloud-init cloud-init-rke.yaml
```

### Issue: Network Connectivity Problems

```bash
# Check VM can reach internet
multipass exec rke-dev -- ping -c 3 8.8.8.8

# Check DNS resolution
multipass exec rke-dev -- nslookup kubernetes.io

# Check bridge network
ip addr show mpqemubr0

# Restart multipass daemon if needed
sudo snap restart multipass.multipassd
```

## Performance Optimization

### Faster VM Creation

```bash
# Pre-pull Ubuntu image
multipass launch 22.04 --name temp
multipass delete temp
multipass purge

# Now launches will be instant
```

### Resource Tuning

```bash
# For resource-constrained hosts, reduce allocations
multipass launch 22.04 \
  --name rke-dev \
  --cpus 1 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-rke.yaml

# Adjust cluster.yml to reduce replicas
# services:
#   coredns:
#     replicas: 1
```

### Faster Docker Pulls

```bash
# Configure Docker registry mirror (in cloud-init)
# Add to runcmd section:
  - |
    cat > /etc/docker/daemon.json <<DOCKEREOF
    {
      "registry-mirrors": ["https://mirror.gcr.io"],
      "log-driver": "json-file",
      "log-opts": {
        "max-size": "10m",
        "max-file": "3"
      }
    }
    DOCKEREOF
  - systemctl restart docker
```

## Cleanup

### Remove Cluster (Keep VMs)

```bash
# Remove Kubernetes
./rke remove

# VMs remain for quick redeployment
./rke up
```

### Full Cleanup

```bash
# Stop VMs
multipass stop rke-dev
# For multi-node:
# multipass stop rke-control rke-worker1

# Delete VMs
multipass delete rke-dev
# multipass delete rke-control rke-worker1

# Purge deleted instances
multipass purge

# Verify cleanup
multipass list

# Clean up local files
rm -f cluster.rkestate kube_config_cluster.yml
```

## Multipass vs Vagrant Comparison

| Feature | Multipass | Vagrant |
|---------|-----------|---------|
| VM Creation Time | 10-30 seconds | 5-10 minutes |
| Resource Overhead | Low | Medium |
| File Sharing | Native, fast | VirtualBox shared folders (slower) |
| Configuration | cloud-init | Vagrantfile + shell scripts |
| Snapshot Support | Yes | Limited |
| Cross-platform | Yes | Yes |
| Learning Curve | Simple | Moderate |
| Best For | Quick dev iterations | Complex multi-VM setups |

## When to Use Multipass

**Best for:**
- Rapid development iterations
- Testing different configurations quickly
- Resource-constrained hosts
- Linux and macOS development
- Quick cluster spin-up/tear-down

**Not ideal for:**
- Complex networking requirements
- Multiple coordinated VMs (Vagrant better)
- Need for VirtualBox-specific features
- Windows development (limited support)

## Next Steps

### Add Ingress Controller

```bash
# Update cluster.yml
sed -i 's/provider: none/provider: nginx/' cluster.yml

# Update cluster
./rke up

# Verify ingress
kubectl get pods -n ingress-nginx
```

### Install Storage Provisioner

```bash
# Install local-path-provisioner
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.24/deploy/local-path-storage.yaml

# Set as default
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Test
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
EOF

kubectl get pvc
```

### Install Monitoring

```bash
# Install metrics-server (already included)
kubectl top nodes

# For Prometheus (optional):
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --create-namespace \
  --namespace monitoring \
  --set prometheus.prometheusSpec.resources.requests.memory=512Mi
```

## Summary

You now have a fully functional RKE development cluster using Multipass!

**Key advantages:**
- Fast VM creation and management
- Low resource overhead
- Easy file sharing
- Snapshot support
- Simple CLI interface

**What you learned:**
- How to use Multipass for VM management
- How to use cloud-init for automated configuration
- How to deploy RKE on Multipass VMs
- How to leverage Multipass features for development
- How to troubleshoot common issues

**For production setup**, see [multipass-prod.md](multipass-prod.md), which covers:
- Multi-node HA cluster
- Production configurations
- Load balancing
- Security hardening

Continue exploring with [comparison.md](comparison.md) to understand trade-offs between different deployment methods.
