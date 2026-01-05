# KubeAdm Production Deployment on Ubuntu VMs - High Availability Setup

## Overview

This guide demonstrates deploying a highly available, production-grade Kubernetes cluster using kubeadm on bare metal Ubuntu VMs or cloud instances. kubeadm is the official Kubernetes deployment tool, providing the most authentic and customizable production experience, making it perfect for enterprise deployments, CKA/CKS certification preparation, and learning official Kubernetes administration.

## What You'll Build

A production HA Kubernetes cluster with:
- 3 control plane nodes (stacked etcd topology)
- 3 worker nodes
- HAProxy load balancer for API HA
- Calico CNI with Network Policies
- Cloud provider integration (optional)
- Persistent storage solutions
- MetalLB for LoadBalancer services
- Ingress NGINX controller
- Metrics Server
- Prometheus + Grafana monitoring
- Automated etcd backups
- Certificate management
- Production security best practices

## Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│         Cloud Provider or Bare Metal Infrastructure               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │  k8s-lb (10.0.1.10)                                        │  │
│  │  HAProxy Load Balancer                                     │  │
│  │  - Frontend: 6443 (Kubernetes API)                         │  │
│  │  - Backend: control-{1,2,3}:6443                          │  │
│  │  - Health checks: /healthz                                 │  │
│  │  - Statistics: :8404/stats                                 │  │
│  │  Public IP: Elastic IP / Floating IP                       │  │
│  │  RAM: 2GB | CPU: 1 | Disk: 20GB                           │  │
│  └────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│                    ┌─────────┼─────────┐                          │
│                    │         │         │                          │
│  ┌─────────────────▼──┐  ┌──▼─────────▼──┐  ┌─────────────────┐ │
│  │ k8s-control-1      │  │ k8s-control-2  │  │ k8s-control-3   │ │
│  │ 10.0.1.11          │  │ 10.0.1.12      │  │ 10.0.1.13       │ │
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
│  │ RAM: 4GB | CPU: 2  │  │ RAM: 4GB       │  │ RAM: 4GB        │ │
│  │ Disk: 50GB         │  │ Disk: 50GB     │  │ Disk: 50GB      │ │
│  └────────────────────┘  └────────────────┘  └─────────────────┘ │
│                                                                    │
│         ┌──────────────────┬──────────────────┬──────────────────┐│
│         │                  │                  │                  ││
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐         ││
│  │k8s-worker-1 │    │k8s-worker-2 │    │k8s-worker-3 │         ││
│  │ 10.0.1.21   │    │ 10.0.1.22   │    │ 10.0.1.23   │         ││
│  │             │    │             │    │             │         ││
│  │ - kubelet   │    │ - kubelet   │    │ - kubelet   │         ││
│  │ - containerd│    │ - containerd│    │ - containerd│         ││
│  │ - kube-proxy│    │ - kube-proxy│    │ - kube-proxy│         ││
│  │ - calico    │    │ - calico    │    │ - calico    │         ││
│  │             │    │             │    │             │         ││
│  │ RAM: 4GB    │    │ RAM: 4GB    │    │ RAM: 4GB    │         ││
│  │ CPU: 2      │    │ CPU: 2      │    │ CPU: 2      │         ││
│  │ Disk: 100GB │    │ Disk: 100GB │    │ Disk: 100GB │         ││
│  └─────────────┘    └─────────────┘    └─────────────┘         ││
│                                                                    │
│  Total: 7 VMs, 26GB RAM, 13 CPUs, 450GB Disk                    │
│  Cloud Cost Estimate: ~$200-400/month (varies by provider)       │
└──────────────────────────────────────────────────────────────────┘
```

## Prerequisites

### Infrastructure Requirements

**Per Node Specifications:**
- **Load Balancer**: 1 CPU, 2GB RAM, 20GB disk
- **Control Planes**: 2 CPUs, 4GB RAM, 50GB disk
- **Workers**: 2 CPUs, 4GB RAM, 100GB disk

**Operating System:**
- Ubuntu 22.04 LTS (recommended)
- Ubuntu 20.04 LTS (supported)

**Network Requirements:**
- Private network between all nodes
- Public IP for load balancer
- Security groups/firewall rules configured
- Ports: 6443, 2379-2380, 10250-10252, 30000-32767

### Cloud Provider Examples

**AWS EC2:**
- Load Balancer: t3.small
- Control Planes: t3.medium
- Workers: t3.medium or t3.large
- EBS volumes with GP3 storage

**DigitalOcean:**
- Load Balancer: Basic Droplet ($12/mo)
- Control Planes: Basic Droplet ($24/mo)
- Workers: Basic Droplet ($24/mo or $48/mo)

**Azure:**
- Load Balancer: B2s
- Control Planes: B2ms
- Workers: B2ms or B4ms

**GCP:**
- Load Balancer: e2-small
- Control Planes: e2-medium
- Workers: e2-medium or e2-standard-2

## Step 1: Provision Cloud Infrastructure

### AWS CloudFormation Template

```yaml
# Save as k8s-infra.yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Kubernetes HA Cluster Infrastructure'

Parameters:
  KeyName:
    Type: AWS::EC2::KeyPair::KeyName
    Description: EC2 Key Pair for SSH access
  
  VpcCIDR:
    Type: String
    Default: 10.0.0.0/16
  
  SubnetCIDR:
    Type: String
    Default: 10.0.1.0/24

Resources:
  VPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: !Ref VpcCIDR
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags:
        - Key: Name
          Value: k8s-vpc

  InternetGateway:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: k8s-igw

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref VPC
      InternetGatewayId: !Ref InternetGateway

  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref VPC
      CidrBlock: !Ref SubnetCIDR
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: k8s-subnet

  RouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref VPC
      Tags:
        - Key: Name
          Value: k8s-rt

  Route:
    Type: AWS::EC2::Route
    DependsOn: AttachGateway
    Properties:
      RouteTableId: !Ref RouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref InternetGateway

  SubnetRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref PublicSubnet
      RouteTableId: !Ref RouteTable

  SecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: k8s-sg
      GroupDescription: Kubernetes cluster security group
      VpcId: !Ref VPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 6443
          ToPort: 6443
          CidrIp: 0.0.0.0/0
        - IpProtocol: -1
          SourceSecurityGroupId: !Ref SecurityGroup
      SecurityGroupEgress:
        - IpProtocol: -1
          CidrIp: 0.0.0.0/0
      Tags:
        - Key: Name
          Value: k8s-sg

  # Load Balancer
  LoadBalancer:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec  # Ubuntu 22.04 in us-east-1
      InstanceType: t3.small
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.10
      Tags:
        - Key: Name
          Value: k8s-lb

  # Control Plane Nodes
  ControlPlane1:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.11
      Tags:
        - Key: Name
          Value: k8s-control-1

  ControlPlane2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.12
      Tags:
        - Key: Name
          Value: k8s-control-2

  ControlPlane3:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.13
      Tags:
        - Key: Name
          Value: k8s-control-3

  # Worker Nodes
  Worker1:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.21
      BlockDeviceMappings:
        - DeviceName: /dev/sda1
          Ebs:
            VolumeSize: 100
            VolumeType: gp3
      Tags:
        - Key: Name
          Value: k8s-worker-1

  Worker2:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.22
      BlockDeviceMappings:
        - DeviceName: /dev/sda1
          Ebs:
            VolumeSize: 100
            VolumeType: gp3
      Tags:
        - Key: Name
          Value: k8s-worker-2

  Worker3:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: ami-0c7217cdde317cfec
      InstanceType: t3.medium
      KeyName: !Ref KeyName
      NetworkInterfaces:
        - AssociatePublicIpAddress: true
          DeviceIndex: 0
          SubnetId: !Ref PublicSubnet
          GroupSet:
            - !Ref SecurityGroup
          PrivateIpAddress: 10.0.1.23
      BlockDeviceMappings:
        - DeviceName: /dev/sda1
          Ebs:
            VolumeSize: 100
            VolumeType: gp3
      Tags:
        - Key: Name
          Value: k8s-worker-3

  # Elastic IP for Load Balancer
  LoadBalancerEIP:
    Type: AWS::EC2::EIP
    Properties:
      Domain: vpc
      InstanceId: !Ref LoadBalancer

Outputs:
  LoadBalancerPublicIP:
    Description: Public IP of Load Balancer
    Value: !Ref LoadBalancerEIP
  
  VPCID:
    Description: VPC ID
    Value: !Ref VPC
```

Deploy the stack:

```bash
# Deploy infrastructure
aws cloudformation create-stack \
  --stack-name k8s-ha-cluster \
  --template-body file://k8s-infra.yaml \
  --parameters ParameterKey=KeyName,ParameterValue=your-key-pair

# Wait for completion
aws cloudformation wait stack-create-complete --stack-name k8s-ha-cluster

# Get Load Balancer IP
aws cloudformation describe-stacks \
  --stack-name k8s-ha-cluster \
  --query 'Stacks[0].Outputs[?OutputKey==`LoadBalancerPublicIP`].OutputValue' \
  --output text
```

## Step 2: Configure HAProxy Load Balancer

```bash
# SSH to load balancer
LB_IP=$(aws cloudformation describe-stacks --stack-name k8s-ha-cluster --query 'Stacks[0].Outputs[?OutputKey==`LoadBalancerPublicIP`].OutputValue' --output text)
ssh -i ~/.ssh/your-key.pem ubuntu@$LB_IP

# Update system
sudo apt update && sudo apt upgrade -y

# Install HAProxy
sudo apt install -y haproxy

# Backup original config
sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.bak

# Configure HAProxy
sudo tee /etc/haproxy/haproxy.cfg > /dev/null <<'EOF'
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
    log global
    mode tcp
    option tcplog
    option dontlognull
    timeout connect 5000
    timeout client 50000
    timeout server 50000
    timeout tunnel 1h
    retries 3

# Statistics Dashboard
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 10s
    stats realm Kubernetes\ HA\ Production
    stats auth admin:KubeAdmProd2024!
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
    # Health check using /healthz endpoint
    tcp-check connect
    tcp-check send GET\ /healthz\ HTTP/1.1\r\nHost:\ kubernetes\r\n\r\n
    tcp-check expect string ok
    server k8s-control-1 10.0.1.11:6443 check inter 2000 fall 3 rise 2
    server k8s-control-2 10.0.1.12:6443 check inter 2000 fall 3 rise 2
    server k8s-control-3 10.0.1.13:6443 check inter 2000 fall 3 rise 2
EOF

# Enable and restart HAProxy
sudo systemctl restart haproxy
sudo systemctl enable haproxy

# Verify HAProxy is running
sudo systemctl status haproxy

# Exit
exit
```

## Step 3: Prepare All Nodes

Create a script to prepare all nodes:

```bash
# Create preparation script
cat > prepare-nodes.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== Preparing Kubernetes Node ==="

# Disable swap
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Load kernel modules
cat <<MODULES | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
MODULES

sudo modprobe overlay
sudo modprobe br_netfilter

# Configure sysctl
cat <<SYSCTL | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
SYSCTL

sudo sysctl --system

# Install required packages
sudo apt-get update
sudo apt-get install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg \
  lsb-release \
  vim \
  htop \
  net-tools

# Install containerd
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update
sudo apt-get install -y containerd.io

# Configure containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd

# Install Kubernetes packages
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet=1.29.0-1.1 kubeadm=1.29.0-1.1 kubectl=1.29.0-1.1
sudo apt-mark hold kubelet kubeadm kubectl

# Enable kubelet
sudo systemctl enable kubelet

# Configure crictl
cat <<CRICTL | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
CRICTL

echo "=== Node preparation complete ==="
SCRIPT

chmod +x prepare-nodes.sh

# Run on all nodes
# Get node IPs from AWS
CONTROL1_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-control-1" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
CONTROL2_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-control-2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
CONTROL3_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-control-3" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
WORKER1_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-worker-1" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
WORKER2_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-worker-2" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
WORKER3_IP=$(aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-worker-3" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)

# Execute on all nodes
for ip in $CONTROL1_IP $CONTROL2_IP $CONTROL3_IP $WORKER1_IP $WORKER2_IP $WORKER3_IP; do
  echo "Preparing node $ip..."
  scp -i ~/.ssh/your-key.pem prepare-nodes.sh ubuntu@$ip:/tmp/
  ssh -i ~/.ssh/your-key.pem ubuntu@$ip 'bash /tmp/prepare-nodes.sh'
  echo "✓ Node $ip ready"
done
```

## Step 4: Initialize First Control Plane

```bash
# SSH to first control plane
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP

# Create kubeadm config
cat <<EOF | sudo tee /tmp/kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "$LB_IP:6443"
networking:
  podSubnet: 192.168.0.0/16
  serviceSubnet: 10.96.0.0/12
apiServer:
  certSANs:
  - "$LB_IP"
  - "10.0.1.10"
  - "k8s-api.yourdomain.com"
  extraArgs:
    audit-log-path: /var/log/kubernetes/audit.log
    audit-log-maxage: "30"
    audit-log-maxbackup: "10"
    audit-log-maxsize: "100"
    enable-admission-plugins: NodeRestriction,PodSecurityPolicy
etcd:
  local:
    dataDir: /var/lib/etcd
    extraArgs:
      quota-backend-bytes: "8589934592"  # 8GB
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  kubeletExtraArgs:
    cgroup-driver: systemd
    cloud-provider: external
EOF

# Create audit log directory
sudo mkdir -p /var/log/kubernetes

# Initialize cluster
sudo kubeadm init --config /tmp/kubeadm-config.yaml --upload-certs

# Setup kubeconfig
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config

# Generate join commands
sudo kubeadm token create --print-join-command > /tmp/worker-join.sh

CERT_KEY=$(sudo kubeadm init phase upload-certs --upload-certs 2>/dev/null | tail -1)
sudo kubeadm token create --print-join-command --certificate-key "$CERT_KEY" > /tmp/control-join.sh

# Save join commands
cat /tmp/worker-join.sh
cat /tmp/control-join.sh

# Exit (copy join commands)
exit
```

## Step 5: Install Calico CNI

```bash
# SSH back to first control plane
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP

# Install Calico
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml

# Wait for operator
kubectl wait --for=condition=ready pod -l k8s-app=tigera-operator -n tigera-operator --timeout=300s

# Create Calico custom resources
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/custom-resources.yaml

# Wait for Calico
kubectl wait --for=condition=ready pod --all -n calico-system --timeout=300s

# Verify
kubectl get nodes
kubectl get pods -n calico-system

exit
```

## Step 6: Join Additional Control Planes

```bash
# Copy control plane join command from first control plane
# Then execute on control-2 and control-3

# Control Plane 2
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL2_IP
# Paste and run the control-join.sh command
sudo [JOIN_COMMAND_HERE]

# Setup kubeconfig
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config

exit

# Control Plane 3
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL3_IP
# Paste and run the control-join.sh command
sudo [JOIN_COMMAND_HERE]

# Setup kubeconfig
mkdir -p ~/.kube
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
sudo chown ubuntu:ubuntu ~/.kube/config

exit
```

## Step 7: Join Worker Nodes

```bash
# Execute worker join command on each worker

for ip in $WORKER1_IP $WORKER2_IP $WORKER3_IP; do
  echo "Joining worker $ip..."
  ssh -i ~/.ssh/your-key.pem ubuntu@$ip "sudo [WORKER_JOIN_COMMAND_HERE]"
  sleep 20
done
```

## Step 8: Configure kubectl Locally

```bash
# Copy kubeconfig from first control plane
scp -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP:~/.kube/config ~/.kube/k8s-prod-config

# Set kubeconfig
export KUBECONFIG=~/.kube/k8s-prod-config

# Verify cluster
kubectl get nodes -o wide

# Should show 6 nodes (3 control-plane, 3 workers)

# Check system pods
kubectl get pods -A
```

## Step 9: Install AWS Cloud Controller Manager

```bash
# Create IAM policy for nodes (attach to EC2 instance role)
cat > k8s-cloud-controller-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeRegions",
        "ec2:DescribeRouteTables",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeSubnets",
        "ec2:DescribeVolumes",
        "ec2:CreateSecurityGroup",
        "ec2:CreateTags",
        "ec2:CreateVolume",
        "ec2:ModifyInstanceAttribute",
        "ec2:ModifyVolume",
        "ec2:AttachVolume",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:CreateRoute",
        "ec2:DeleteRoute",
        "ec2:DeleteSecurityGroup",
        "ec2:DeleteVolume",
        "ec2:DetachVolume",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:DescribeVpcs",
        "elasticloadbalancing:*",
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeLoadBalancerTargetGroups"
      ],
      "Resource": "*"
    }
  ]
}
EOF

# Install AWS CCM
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/rbac.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/cloud-provider-aws/master/manifests/aws-cloud-controller-manager-daemonset.yaml

# Label nodes with topology
REGION=$(curl -s http://169.254.169.254/latest/meta-data/placement/region)
ZONE=$(curl -s http://169.254.169.254/latest/meta-data/placement/availability-zone)

kubectl label nodes --all topology.kubernetes.io/region=$REGION
kubectl label nodes --all topology.kubernetes.io/zone=$ZONE
```

## Step 10: Install AWS EBS CSI Driver

```bash
# Install EBS CSI Driver
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.26"

# Create default StorageClass
cat <<EOF | kubectl apply -f -
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
  iops: "3000"
  throughput: "125"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
EOF
```

## Step 11: Install Core Components

### MetalLB

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.12/config/manifests/metallb-native.yaml

kubectl wait --namespace metallb-system \
  --for=condition=ready pod \
  --selector=app=metallb \
  --timeout=90s

# Configure (use internal IP range)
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

### Ingress NGINX

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.5/deploy/static/provider/aws/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Get LoadBalancer DNS
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

### Metrics Server

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl wait --for=condition=ready pod -l k8s-app=metrics-server -n kube-system --timeout=120s

# Test
kubectl top nodes
```

## Step 12: Install Monitoring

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
          storageClassName: gp3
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
    storageClassName: gp3
    size: 10Gi

alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: gp3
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

# Get Grafana LoadBalancer
kubectl get svc -n monitoring prometheus-grafana
```

## Step 13: Automated Backups

```bash
# Create backup script on first control plane
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP

sudo tee /usr/local/bin/k8s-backup.sh > /dev/null <<'BACKUPSCRIPT'
#!/bin/bash
set -e

BACKUP_DIR="/var/backups/kubernetes"
S3_BUCKET="s3://your-k8s-backups"
DATE=$(date +%Y%m%d-%H%M%S)

sudo mkdir -p $BACKUP_DIR

# Backup etcd
sudo ETCDCTL_API=3 etcdctl snapshot save \
  $BACKUP_DIR/etcd-snapshot-$DATE.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Backup certificates
sudo tar -czf $BACKUP_DIR/k8s-certs-$DATE.tar.gz -C /etc/kubernetes pki/

# Upload to S3
if command -v aws &> /dev/null; then
  aws s3 sync $BACKUP_DIR $S3_BUCKET
fi

# Cleanup old backups (keep 30 days locally)
find $BACKUP_DIR -name "*.db" -mtime +30 -delete
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete

echo "Backup completed: $DATE"
BACKUPSCRIPT

sudo chmod +x /usr/local/bin/k8s-backup.sh

# Setup daily cron
echo "0 2 * * * /usr/local/bin/k8s-backup.sh" | sudo crontab -

exit
```

## Production Operations

### Rolling Upgrade

```bash
# Drain and upgrade control planes one by one
kubectl drain k8s-control-1 --ignore-daemonsets --delete-emptydir-data

ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP
sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=1.29.1-1.1
sudo apt-mark hold kubeadm
sudo kubeadm upgrade apply v1.29.1 -y
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.29.1-1.1 kubectl=1.29.1-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet
exit

kubectl uncordon k8s-control-1

# Repeat for control-2, control-3, and workers
```

### Disaster Recovery

```bash
# Stop k3s on all control planes
# Restore from backup on first control plane
ssh -i ~/.ssh/your-key.pem ubuntu@$CONTROL1_IP

SNAPSHOT_FILE="/var/backups/kubernetes/etcd-snapshot-20240104-020000.db"

# Restore etcd
sudo ETCDCTL_API=3 etcdctl snapshot restore $SNAPSHOT_FILE \
  --data-dir=/var/lib/etcd-restore \
  --name=k8s-control-1 \
  --initial-cluster=k8s-control-1=https://10.0.1.11:2380 \
  --initial-advertise-peer-urls=https://10.0.1.11:2380

# Update etcd data dir and restart
sudo systemctl stop etcd
sudo mv /var/lib/etcd /var/lib/etcd-old
sudo mv /var/lib/etcd-restore /var/lib/etcd
sudo systemctl start etcd
```

## Cleanup

```bash
# Delete CloudFormation stack
aws cloudformation delete-stack --stack-name k8s-ha-cluster

# Wait for deletion
aws cloudformation wait stack-delete-complete --stack-name k8s-ha-cluster
```

## Cost Optimization

### AWS Monthly Cost Estimate
- 1x t3.small (LB): ~$15
- 3x t3.medium (control): ~$95
- 3x t3.medium (workers): ~$95
- EBS Storage (450GB GP3): ~$50
- Data Transfer: ~$30
- **Total: ~$285/month**

### Cost Reduction Strategies
1. Use Reserved Instances (40-60% savings)
2. Use Spot Instances for non-critical workers
3. Auto-scale workers based on load
4. Use GP2 instead of GP3 for cost savings
5. Implement cluster autoscaler

## Summary

You now have:
- ✅ Production HA Kubernetes with kubeadm
- ✅ 3-node stacked etcd cluster
- ✅ HAProxy load balancing with health checks
- ✅ AWS cloud provider integration
- ✅ EBS CSI driver for persistent storage
- ✅ Calico CNI with Network Policies
- ✅ MetalLB + Ingress NGINX
- ✅ Metrics Server + Prometheus + Grafana
- ✅ Automated etcd backups to S3
- ✅ Production security hardening
- ✅ Perfect for CKA/CKS and enterprise deployments!

kubeadm on Cloud = Official + Customizable + Production-Ready!

## Next Steps

1. **Setup CI/CD**: Install ArgoCD or Jenkins
2. **Configure DNS**: Point domain to LB EIP
3. **SSL Certificates**: Install cert-manager
4. **Implement RBAC**: Fine-grained access control
5. **Add logging**: Deploy EFK or Loki
6. **Cost monitoring**: Install Kubecost
7. **Backup automation**: Schedule regular snapshots

## Additional Resources

- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [AWS Cloud Provider](https://kubernetes.io/docs/concepts/cluster-administration/cloud-providers/)
- [CKA Exam Curriculum](https://github.com/cncf/curriculum)
- [Production Best Practices](https://kubernetes.io/docs/setup/best-practices/cluster-large/)
