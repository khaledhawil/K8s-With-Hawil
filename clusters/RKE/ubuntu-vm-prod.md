# RKE Production Deployment on Ubuntu VMs - High Availability with Docker

## Overview

This guide demonstrates deploying a highly available, production-grade RKE (Rancher Kubernetes Engine) cluster on Ubuntu VMs using Docker. While RKE has transitioned to RKE2 as the preferred distribution, RKE remains valuable for organizations with Docker expertise, existing Docker infrastructure, and simplified Kubernetes deployments without complex CRI configurations.

## What You'll Build

A production HA RKE cluster with:
- 3 control plane + etcd nodes
- 3 worker nodes
- HAProxy load balancer for API HA
- Docker as container runtime
- Canal CNI (Flannel + Calico)
- Cloud provider integration (optional)
- Automated backup solution
- Monitoring with Prometheus + Grafana
- Simplified management via RKE CLI

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│         Cloud Provider or Bare Metal Infrastructure               │
│                   (Docker-based Environment)                       │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  rke-lb (10.0.1.10)                                        │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: controlplane-{1,2,3}:6443                     │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  Public IP: Elastic IP / Floating IP                       │  │
│  │  RAM: 2GB | CPU: 1 | Disk: 20GB                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ rke-cp-1           │  │ rke-cp-2       │  │ rke-cp-3        │ │
│  │ 10.0.1.11          │  │ 10.0.1.12      │  │ 10.0.1.13       │ │
│  │                    │  │                │  │                 │ │
│  │ Roles:             │  │ Roles:         │  │ Roles:          │ │
│  │ - controlplane     │  │ - controlplane │  │ - controlplane  │ │
│  │ - etcd             │  │ - etcd         │  │ - etcd          │ │
│  │                    │  │                │  │                 │ │
│  │ Docker:            │  │ Docker:        │  │ Docker:         │ │
│  │ ┌────────────────┐ │  │ ┌────────────┐ │  │ ┌─────────────┐│ │
│  │ │ kube-apiserver │ │  │ │kube-apiserv││ │  │ │kube-apiserv│││ │
│  │ │ kube-scheduler │ │  │ │ kube-schedu││ │  │ │kube-schedu │││ │
│  │ │ kube-ctrlmgr   │ │  │ │kube-ctrlmgr││ │  │ │kube-ctrlmgr│││ │
│  │ │ etcd           │ │  │ │ etcd       ││ │  │ │ etcd       │││ │
│  │ └────────────────┘ │  │ └────────────┘ │  │ └─────────────┘│ │
│  │                    │  │                │  │                 │ │
│  │ RAM: 4GB | CPU: 2  │  │ RAM: 4GB       │  │ RAM: 4GB        │ │
│  │ Disk: 50GB         │  │ Disk: 50GB     │  │ Disk: 50GB      │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │rke-worker-1 │    │rke-worker-2 │    │rke-worker-3 │         ││
│  │ 10.0.1.21   │    │ 10.0.1.22   │    │ 10.0.1.23   │         ││
│  │             │    │             │    │             │         ││
│  │ Role:       │    │ Role:       │    │ Role:       │         ││
│  │ - worker    │    │ - worker    │    │ - worker    │         ││
│  │             │    │             │    │             │         ││
│  │ Docker:     │    │ Docker:     │    │ Docker:     │         ││
│  │ - kubelet   │    │ - kubelet   │    │ - kubelet   │         ││
│  │ - kube-proxy│    │ - kube-proxy│    │ - kube-proxy│         ││
│  │ - pods      │    │ - pods      │    │ - pods      │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 4GB    │    │ RAM: 4GB    │    │ RAM: 4GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  │ Disk: 100GB │    │ Disk: 100GB │    │ Disk: 100GB │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 26GB RAM, 13 CPUs, 450GB Disk                    │
│  Cloud Cost: ~$200-300/month (Docker-optimized)                  │
│  Management: RKE CLI for simple declarative deploys              │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Infrastructure Requirements

**Per Node Specifications:**
- **Load Balancer**: 1 CPU, 2GB RAM, 20GB disk
- **Control Plane + etcd**: 2 CPUs, 4GB RAM, 50GB disk
- **Worker Nodes**: 2 CPUs, 4GB RAM, 100GB disk

**Operating System:**
- Ubuntu 22.04 LTS or Ubuntu 20.04 LTS
- Docker CE 20.10+ (will be installed)

**Network Requirements:**
- All nodes must be able to reach each other
- Ports: 22 (SSH), 6443 (API), 2379-2380 (etcd), 10250 (kubelet)

### Local Machine Requirements

- RKE CLI binary
- kubectl
- SSH access to all nodes
- SSH key authentication configured

## Step 1: Prepare Infrastructure

### AWS Deployment Example

```bash
# Set variables
export KEY_NAME="your-key"
export REGION="us-east-1"

# Create VPC and network
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=rke-vpc}]'

VPC_ID=$(aws ec2 describe-vpcs --filters "Name=tag:Name,Values=rke-vpc" --query 'Vpcs[0].VpcId' --output text)

# Create subnet
aws ec2 create-subnet --vpc-id $VPC_ID --cidr-block 10.0.1.0/24 \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=rke-subnet}]'

SUBNET_ID=$(aws ec2 describe-subnets --filters "Name=tag:Name,Values=rke-subnet" --query 'Subnets[0].SubnetId' --output text)

# Create Internet Gateway
aws ec2 create-internet-gateway --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=rke-igw}]'

IGW_ID=$(aws ec2 describe-internet-gateways --filters "Name=tag:Name,Values=rke-igw" --query 'InternetGateways[0].InternetGatewayId' --output text)

aws ec2 attach-internet-gateway --vpc-id $VPC_ID --internet-gateway-id $IGW_ID

# Update route table
ROUTE_TABLE_ID=$(aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" --query 'RouteTables[0].RouteTableId' --output text)

aws ec2 create-route --route-table-id $ROUTE_TABLE_ID --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW_ID

# Create Security Group
aws ec2 create-security-group \
  --group-name rke-sg \
  --description "RKE Cluster Security Group" \
  --vpc-id $VPC_ID

SG_ID=$(aws ec2 describe-security-groups --filters "Name=group-name,Values=rke-sg" --query 'SecurityGroups[0].GroupId' --output text)

# Add security group rules
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 22 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 6443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 2379-2380 --source-group $SG_ID
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol tcp --port 10250-10252 --source-group $SG_ID
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol udp --port 8472 --source-group $SG_ID
aws ec2 authorize-security-group-ingress --group-id $SG_ID --protocol all --source-group $SG_ID

# Launch Load Balancer
aws ec2 run-instances \
  --image-id ami-0c7217cdde317cfec \
  --instance-type t3.small \
  --key-name $KEY_NAME \
  --security-group-ids $SG_ID \
  --subnet-id $SUBNET_ID \
  --private-ip-address 10.0.1.10 \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=20,VolumeType=gp3}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=rke-lb}]'

# Launch Control Plane nodes
for i in 1 2 3; do
  aws ec2 run-instances \
    --image-id ami-0c7217cdde317cfec \
    --instance-type t3.medium \
    --key-name $KEY_NAME \
    --security-group-ids $SG_ID \
    --subnet-id $SUBNET_ID \
    --private-ip-address 10.0.1.1$i \
    --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=50,VolumeType=gp3}' \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=rke-cp-$i},{Key=Role,Value=controlplane-etcd}]"
done

# Launch Worker nodes
for i in 1 2 3; do
  aws ec2 run-instances \
    --image-id ami-0c7217cdde317cfec \
    --instance-type t3.medium \
    --key-name $KEY_NAME \
    --security-group-ids $SG_ID \
    --subnet-id $SUBNET_ID \
    --private-ip-address 10.0.1.2$i \
    --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=100,VolumeType=gp3}' \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=rke-worker-$i},{Key=Role,Value=worker}]"
done

# Allocate Elastic IP for Load Balancer
aws ec2 allocate-address --domain vpc --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=rke-lb-eip}]'

EIP_ID=$(aws ec2 describe-addresses --filters "Name=tag:Name,Values=rke-lb-eip" --query 'Addresses[0].AllocationId' --output text)

LB_INSTANCE_ID=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-lb" --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ec2 associate-address --allocation-id $EIP_ID --instance-id $LB_INSTANCE_ID

# Get public IP
export LB_PUBLIC_IP=$(aws ec2 describe-addresses --allocation-ids $EIP_ID --query 'Addresses[0].PublicIp' --output text)

echo "Load Balancer Public IP: $LB_PUBLIC_IP"
```

## Step 2: Configure HAProxy Load Balancer

```bash
# Wait for instance to be ready
sleep 60

# SSH to load balancer
ssh -i ~/.ssh/${KEY_NAME}.pem ubuntu@$LB_PUBLIC_IP

# Update system
sudo apt update && sudo apt upgrade -y

# Install HAProxy
sudo apt install -y haproxy

# Configure firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 6443/tcp
sudo ufw allow 8404/tcp
sudo ufw --force enable

# Backup original config
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.backup

# Create new HAProxy configuration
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
    log global
    mode tcp
    option tcplog
    option dontlognull
    timeout connect 5000
    timeout client 50000
    timeout server 50000
    retries 3

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm RKE\ Production
    stats auth admin:RkeProduction2024!

# Kubernetes API Server
frontend k8s-api
    bind *:6443
    default_backend k8s-api-backend

backend k8s-api-backend
    balance roundrobin
    option tcp-check
    server rke-cp-1 10.0.1.11:6443 check inter 2000 fall 3 rise 2
    server rke-cp-2 10.0.1.12:6443 check inter 2000 fall 3 rise 2
    server rke-cp-3 10.0.1.13:6443 check inter 2000 fall 3 rise 2
EOF

# Enable and restart HAProxy
sudo systemctl restart haproxy
sudo systemctl enable haproxy

# Verify HAProxy is running
sudo systemctl status haproxy

echo "✓ HAProxy configured successfully"
echo "Statistics available at: http://$LB_PUBLIC_IP:8404/stats"
echo "Username: admin | Password: RkeProduction2024!"

exit
```

## Step 3: Prepare All Nodes

Create a script to prepare all cluster nodes:

```bash
# Create project directory
mkdir -p ~/rke-ubuntu-prod/{configs,scripts,backups}
cd ~/rke-ubuntu-prod

# Create node preparation script
cat > scripts/prepare-node.sh <<'EOF'
#!/bin/bash
set -e

echo "==> Preparing RKE node"

# Update system
sudo apt update
sudo DEBIAN_FRONTEND=noninteractive apt upgrade -y

# Install dependencies
sudo apt install -y curl apt-transport-https ca-certificates software-properties-common

# Configure firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 6443/tcp
sudo ufw allow 2379:2380/tcp
sudo ufw allow 10250:10252/tcp
sudo ufw allow 8472/udp
sudo ufw allow from 10.0.1.0/24
sudo ufw --force enable

# Disable swap (required for Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Configure kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<MODULES | sudo tee /etc/modules-load.d/kubernetes.conf
overlay
br_netfilter
MODULES

# Configure sysctl
cat <<SYSCTL | sudo tee /etc/sysctl.d/kubernetes.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSCTL

sudo sysctl --system

# Install Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io

# Add user to docker group
sudo usermod -aG docker $USER

# Start and enable Docker
sudo systemctl start docker
sudo systemctl enable docker

# Configure Docker daemon for production
sudo mkdir -p /etc/docker
cat <<DOCKERCFG | sudo tee /etc/docker/daemon.json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true,
  "userland-proxy": false,
  "storage-driver": "overlay2"
}
DOCKERCFG

sudo systemctl restart docker

echo "✓ Node prepared successfully"
docker version
EOF

chmod +x scripts/prepare-node.sh
```

## Step 4: Run Preparation on All Nodes

```bash
# Get all node IPs
declare -a NODE_IPS=(
  $(aws ec2 describe-instances --filters "Name=tag:Role,Values=controlplane-etcd" --query 'Reservations[].Instances[].PublicIpAddress' --output text)
  $(aws ec2 describe-instances --filters "Name=tag:Role,Values=worker" --query 'Reservations[].Instances[].PublicIpAddress' --output text)
)

# Copy and execute preparation script on each node
for NODE_IP in "${NODE_IPS[@]}"; do
  echo "Preparing node: $NODE_IP"
  
  scp -i ~/.ssh/${KEY_NAME}.pem scripts/prepare-node.sh ubuntu@$NODE_IP:/tmp/
  ssh -i ~/.ssh/${KEY_NAME}.pem ubuntu@$NODE_IP 'bash /tmp/prepare-node.sh'
  
  echo "✓ Node $NODE_IP prepared"
done

echo "✓ All nodes prepared successfully"
```

## Step 5: Install RKE CLI

```bash
# Download RKE binary
RKE_VERSION="v1.5.6"
curl -LO https://github.com/rancher/rke/releases/download/${RKE_VERSION}/rke_linux-amd64

# Make executable and move to PATH
chmod +x rke_linux-amd64
sudo mv rke_linux-amd64 /usr/local/bin/rke

# Verify installation
rke --version
```

## Step 6: Create RKE Cluster Configuration

```bash
# Get private IPs for cluster config
CP1_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-1" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
CP2_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-2" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
CP3_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-3" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
W1_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-1" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
W2_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-2" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
W3_PRIVATE=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-3" --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)

# Get public IPs for SSH
CP1_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-1" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
CP2_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
CP3_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-cp-3" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
W1_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-1" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
W2_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
W3_PUBLIC=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=rke-worker-3" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

# Create RKE cluster configuration
cat > configs/cluster.yml <<EOF
# RKE Production Cluster Configuration
cluster_name: rke-ubuntu-prod

# Kubernetes version
kubernetes_version: v1.27.10-rancher1-1

# Nodes configuration
nodes:
  # Control Plane + etcd nodes
  - address: $CP1_PUBLIC
    internal_address: $CP1_PRIVATE
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem
    
  - address: $CP2_PUBLIC
    internal_address: $CP2_PRIVATE
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem
    
  - address: $CP3_PUBLIC
    internal_address: $CP3_PRIVATE
    user: ubuntu
    role:
      - controlplane
      - etcd
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem
  
  # Worker nodes
  - address: $W1_PUBLIC
    internal_address: $W1_PRIVATE
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem
    
  - address: $W2_PUBLIC
    internal_address: $W2_PRIVATE
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem
    
  - address: $W3_PUBLIC
    internal_address: $W3_PRIVATE
    user: ubuntu
    role:
      - worker
    ssh_key_path: ~/.ssh/${KEY_NAME}.pem

# Services configuration
services:
  etcd:
    backup_config:
      enabled: true
      interval_hours: 6
      retention: 7
    snapshot: true
    creation: 6h
    retention: 24h
    
  kube-api:
    service_cluster_ip_range: 10.43.0.0/16
    service_node_port_range: 30000-32767
    pod_security_policy: false
    always_pull_images: false
    extra_args:
      audit-log-path: /var/log/kube-audit/audit.log
      audit-log-maxage: "30"
      audit-log-maxbackup: "10"
      audit-log-maxsize: "100"
      enable-admission-plugins: NodeRestriction,ServiceAccount
      tls-min-version: VersionTLS12
    
  kube-controller:
    cluster_cidr: 10.42.0.0/16
    service_cluster_ip_range: 10.43.0.0/16
    
  kubelet:
    cluster_domain: cluster.local
    cluster_dns_server: 10.43.0.10
    extra_args:
      max-pods: "110"
      
  kubeproxy:
    extra_args:
      metrics-bind-address: 0.0.0.0:10249

# Network configuration
network:
  plugin: canal
  options:
    canal_iface: eth0
    canal_flannel_backend_type: vxlan

# Authentication
authentication:
  strategy: x509
  sans:
    - "$LB_PUBLIC_IP"
    - "10.0.1.10"
    - "rke-api.yourdomain.com"

# Authorization
authorization:
  mode: rbac

# Ingress
ingress:
  provider: none

# DNS
dns:
  provider: coredns

# Monitoring
monitoring:
  provider: none

# Addons
addons: |-
  ---
  apiVersion: v1
  kind: Namespace
  metadata:
    name: production

# Upgrade strategy
upgrade_strategy:
  max_unavailable_controlplane: "1"
  max_unavailable_worker: "10%"
  drain: true
  drain_input:
    delete_local_data: false
    force: false
    grace_period: -1
    ignore_daemon_sets: true
    timeout: 120

# SSH configuration
ssh_key_path: ~/.ssh/${KEY_NAME}.pem
ssh_agent_auth: false

# Bastion host (if needed)
# bastion_host:
#   address: bastion.example.com
#   user: ubuntu
#   port: 22
#   ssh_key_path: ~/.ssh/${KEY_NAME}.pem
EOF

echo "✓ RKE cluster configuration created: configs/cluster.yml"
```

## Step 7: Deploy RKE Cluster

```bash
# Deploy the cluster
cd ~/rke-ubuntu-prod
rke up --config configs/cluster.yml

# This process takes 5-8 minutes and will:
# - SSH to each node
# - Pull required Docker images
# - Deploy etcd cluster
# - Deploy control plane components
# - Deploy worker components
# - Configure networking
# - Generate kubeconfig

echo "✓ RKE cluster deployed successfully!"

# The kubeconfig is saved as kube_config_cluster.yml
export KUBECONFIG=$(pwd)/kube_config_cluster.yml

# Verify cluster
kubectl get nodes
kubectl get pods --all-namespaces
```

## Step 8: Verify Cluster

```bash
# Check all nodes are Ready
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Check etcd health
kubectl get pods -n kube-system | grep etcd

# Test DNS resolution
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default

# Check API server through load balancer
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://<LB_PUBLIC_IP>:6443
```

## Step 9: Install Additional Components

### Install MetalLB

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

# Wait for MetalLB pods
kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s

# Create IP pool (use a range from your VPC)
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: production-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.1.100-10.0.1.150
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: production-l2
  namespace: metallb-system
spec:
  ipAddressPools:
  - production-pool
EOF
```

### Install Ingress NGINX

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.4/deploy/static/provider/baremetal/deploy.yaml

# Wait for Ingress controller
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Patch to use LoadBalancer type
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{"spec":{"type":"LoadBalancer"}}'

# Get LoadBalancer IP
kubectl get svc -n ingress-nginx
```

## Step 10: Setup Monitoring

```bash
# Install Prometheus + Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi \
  --set grafana.adminPassword=RkeProduction2024!

# Expose Grafana via LoadBalancer
kubectl patch svc prometheus-grafana -n monitoring -p '{"spec":{"type":"LoadBalancer"}}'

# Get Grafana URL
kubectl get svc -n monitoring prometheus-grafana
```

## Step 11: Configure Backups

```bash
# Create backup script
cat > scripts/backup-cluster.sh <<'EOF'
#!/bin/bash
set -e

BACKUP_DIR="/home/ubuntu/rke-backups"
DATE=$(date +%Y%m%d-%H%M%S)
CLUSTER_CONFIG="$HOME/rke-ubuntu-prod/configs/cluster.yml"

mkdir -p $BACKUP_DIR

echo "==> Creating RKE backup: $DATE"

# Backup using RKE CLI
cd ~/rke-ubuntu-prod
rke etcd snapshot-save --config configs/cluster.yml --name backup-$DATE

# Copy state files
cp kube_config_cluster.yml $BACKUP_DIR/kubeconfig-$DATE.yml
cp cluster.rkestate $BACKUP_DIR/cluster-$DATE.rkestate

# Compress backup
tar -czf $BACKUP_DIR/rke-backup-$DATE.tar.gz \
  -C $HOME/.rke/certificate-backup \
  pki.bundle.tar.gz

echo "✓ Backup completed: $BACKUP_DIR/rke-backup-$DATE.tar.gz"

# Clean old backups (keep last 7 days)
find $BACKUP_DIR -name "rke-backup-*.tar.gz" -mtime +7 -delete

# Optional: Upload to S3
# aws s3 cp $BACKUP_DIR/rke-backup-$DATE.tar.gz s3://your-backup-bucket/rke/
EOF

chmod +x scripts/backup-cluster.sh

# Create cron job for daily backups
crontab -l | { cat; echo "0 2 * * * $HOME/rke-ubuntu-prod/scripts/backup-cluster.sh >> $HOME/rke-ubuntu-prod/backup.log 2>&1"; } | crontab -
```

## Step 12: Production Operations

### Upgrade Cluster

```bash
# Update Kubernetes version in cluster.yml
sed -i 's/kubernetes_version: .*/kubernetes_version: v1.28.7-rancher1-1/' configs/cluster.yml

# Run upgrade
rke up --config configs/cluster.yml

# Verify upgrade
kubectl get nodes
```

### Add New Node

```bash
# Add node entry to configs/cluster.yml in the nodes section
# Then run:
rke up --config configs/cluster.yml --update-only
```

### Remove Node

```bash
# Drain node
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Remove from cluster.yml
# Then run:
rke up --config configs/cluster.yml --update-only

# Delete node
kubectl delete node <node-name>
```

### Restore from Backup

```bash
# Stop cluster
rke remove --config configs/cluster.yml

# Restore state file
cp backups/cluster-<date>.rkestate cluster.rkestate

# Restore etcd snapshot
rke etcd snapshot-restore --config configs/cluster.yml --name backup-<date>

# Redeploy cluster
rke up --config configs/cluster.yml
```

## Cost Analysis

### AWS Monthly Costs (us-east-1)

| Component | Instance Type | Count | Unit Cost | Monthly Cost |
|-----------|--------------|-------|-----------|--------------|
| Load Balancer | t3.small | 1 | $15 | $15 |
| Control Plane | t3.medium | 3 | $30 | $90 |
| Workers | t3.medium | 3 | $30 | $90 |
| EBS Storage | gp3 | 450GB | $0.08/GB | $36 |
| Elastic IP | - | 1 | $3.65 | $4 |
| Data Transfer | - | ~100GB | $0.09/GB | $9 |

**Total: ~$244/month**

### Cost Optimization

1. **Reserved Instances**: Save 40-60% with 1-year commitment
2. **Savings Plans**: Flexible compute savings
3. **Right-sizing**: Monitor and adjust instance types
4. **Spot Instances**: Use for non-critical workers (60-90% savings)
5. **Storage**: Use S3 for backups instead of EBS snapshots

## Troubleshooting

### Cluster Deployment Fails

```bash
# Check RKE logs
rke up --config configs/cluster.yml --log-level debug

# Verify SSH connectivity
for node in $CP1_PUBLIC $CP2_PUBLIC $CP3_PUBLIC $W1_PUBLIC $W2_PUBLIC $W3_PUBLIC; do
  ssh -i ~/.ssh/${KEY_NAME}.pem ubuntu@$node echo "SSH OK: $node"
done

# Check Docker on nodes
ssh -i ~/.ssh/${KEY_NAME}.pem ubuntu@$CP1_PUBLIC 'docker ps'
```

### etcd Issues

```bash
# Check etcd health on control plane node
ssh -i ~/.ssh/${KEY_NAME}.pem ubuntu@$CP1_PUBLIC \
  'docker exec etcd etcdctl --cert=/etc/kubernetes/ssl/kube-etcd-<ip>.pem --key=/etc/kubernetes/ssl/kube-etcd-<ip>-key.pem --cacert=/etc/kubernetes/ssl/kube-ca.pem endpoint health'
```

### Network Issues

```bash
# Check Canal pods
kubectl get pods -n kube-system | grep canal

# Check pod networking
kubectl run test-pod --image=busybox --command -- sleep 3600
kubectl exec -it test-pod -- ping 10.43.0.1
```

## Cleanup

```bash
# Remove cluster
cd ~/rke-ubuntu-prod
rke remove --config configs/cluster.yml --force

# Delete AWS infrastructure
aws ec2 terminate-instances --instance-ids $(aws ec2 describe-instances --filters "Name=vpc-id,Values=$VPC_ID" --query 'Reservations[].Instances[].InstanceId' --output text)

# Wait for termination
aws ec2 wait instance-terminated --instance-ids $(aws ec2 describe-instances --filters "Name=vpc-id,Values=$VPC_ID" --query 'Reservations[].Instances[].InstanceId' --output text)

# Delete network resources
aws ec2 delete-security-group --group-id $SG_ID
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID
aws ec2 delete-subnet --subnet-id $SUBNET_ID
aws ec2 delete-vpc --vpc-id $VPC_ID
aws ec2 release-address --allocation-id $EIP_ID

echo "✓ All resources cleaned up"
```

## Summary

You now have:
- ✅ Production HA RKE cluster on cloud infrastructure
- ✅ Docker-based container runtime (simple and familiar)
- ✅ 3-node etcd cluster with automated backups
- ✅ HAProxy load balancing for API HA
- ✅ Canal CNI (Flannel + Calico)
- ✅ Declarative cluster management via RKE CLI
- ✅ MetalLB LoadBalancer services
- ✅ Ingress NGINX for external access
- ✅ Prometheus + Grafana monitoring
- ✅ Automated backup with retention
- ✅ Simple upgrade procedures
- ✅ Cost-optimized cloud deployment (~$244/month)
- ✅ Perfect for Docker-experienced teams!

RKE on Ubuntu VMs = Docker Simplicity + Kubernetes Power + Production Ready!

## Additional Resources

- [RKE Documentation](https://rke.docs.rancher.com/)
- [RKE GitHub Repository](https://github.com/rancher/rke)
- [Rancher Documentation](https://rancher.com/docs/)
- [RKE vs RKE2 Comparison](https://docs.rke2.io/introduction)
