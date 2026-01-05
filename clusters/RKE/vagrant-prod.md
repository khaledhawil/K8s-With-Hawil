# RKE Deployment with Vagrant - Production Environment

## Overview

This guide walks you through deploying a production-grade RKE (Rancher Kubernetes Engine) cluster using Vagrant. This setup implements high availability, security best practices, and production-ready configurations suitable for simulating production environments on a single workstation or lab environment.

## What You'll Build

A production-grade RKE cluster with:
- 3 control plane nodes (HA API server, scheduler, controller-manager)
- 3 etcd nodes (can be same as control plane or separate)
- 3+ worker nodes
- Load balancer for API server
- High availability for all critical components
- Production security configurations
- Resource allocations suitable for real workloads

## Architecture Overview

```
                    ┌─────────────────┐
                    │  Load Balancer  │
                    │   (HAProxy)     │
                    │  192.168.56.100 │
                    └────────┬────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
    ┌─────▼─────┐     ┌──────▼──────┐    ┌─────▼─────┐
    │ Control-1 │     │  Control-2  │    │ Control-3 │
    │   + etcd  │     │   + etcd    │    │  + etcd   │
    │   .101    │     │    .102     │    │   .103    │
    └───────────┘     └─────────────┘    └───────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
    ┌─────▼─────┐     ┌──────▼──────┐    ┌─────▼─────┐
    │  Worker-1 │     │  Worker-2   │    │  Worker-3 │
    │   .111    │     │    .112     │    │   .113    │
    └───────────┘     └─────────────┘    └───────────┘
```

**Why this architecture?**
- **Load Balancer**: Single entry point, distributes load, enables zero-downtime upgrades
- **3 Control Plane Nodes**: Tolerates 1 node failure, provides HA for API server
- **3 etcd Nodes**: Quorum-based consensus, tolerates 1 node failure
- **3+ Worker Nodes**: Distributes application workload, enables pod anti-affinity

## Prerequisites

### Host System Requirements
- Ubuntu 20.04 or 22.04 LTS (or any Linux distro supporting Vagrant)
- Minimum 16GB RAM (32GB+ recommended for comfort)
- Minimum 6 CPU cores (8+ recommended)
- 100GB+ available disk space
- Virtualization enabled in BIOS (VT-x/AMD-V)

**Why these requirements?**
- 7 VMs (1 LB + 3 control + 3 workers) with 2GB+ RAM each
- Control plane nodes are CPU-intensive
- etcd requires fast disk I/O
- Production simulations run many pods

### Required Software

```bash
# Update package list
sudo apt update

# Install VirtualBox
sudo apt install -y virtualbox virtualbox-ext-pack

# Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add HashiCorp repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Vagrant
sudo apt update
sudo apt install -y vagrant

# Install Vagrant plugins (improves performance and features)
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-hostmanager

# Verify installations
virtualbox --help
vagrant --version
vagrant plugin list
```

## Step 1: Download RKE Binary

```bash
# Create directory for production cluster
mkdir -p ~/rke-prod-cluster
cd ~/rke-prod-cluster

# Download RKE binary (latest stable production release)
RKE_VERSION="v1.5.6"
wget https://github.com/rancher/rke/releases/download/${RKE_VERSION}/rke_linux-amd64

# Rename and make executable
mv rke_linux-amd64 rke
chmod +x rke

# Verify installation
./rke --version

# Verify RKE is production-ready version (not alpha/beta)
./rke --version | grep -v -E "alpha|beta|rc"
```

## Step 2: Create Production Vagrantfile

Create a comprehensive Vagrantfile with all production nodes:

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

# Production RKE Cluster Configuration
# 1 Load Balancer + 3 Control Plane + 3 Workers

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  
  # Optimize VirtualBox performance
  config.vm.provider "virtualbox" do |vb|
    vb.linked_clone = true
    vb.customize ["modifyvm", :id, "--natdnshostresolver1", "on"]
    vb.customize ["modifyvm", :id, "--natdnsproxy1", "on"]
  end
  
  # Host manager plugin configuration (auto-updates /etc/hosts)
  if Vagrant.has_plugin?("vagrant-hostmanager")
    config.hostmanager.enabled = true
    config.hostmanager.manage_host = true
    config.hostmanager.manage_guest = true
    config.hostmanager.ignore_private_ip = false
  end
  
  # Load Balancer Node
  config.vm.define "lb" do |node|
    node.vm.hostname = "rke-lb"
    node.vm.network "private_network", ip: "192.168.56.100"
    
    node.vm.provider "virtualbox" do |vb|
      vb.name = "rke-lb"
      vb.memory = "1024"  # LB needs less resources
      vb.cpus = 1
    end
    
    node.vm.provision "shell", path: "provision-lb.sh"
  end
  
  # Control Plane Nodes (with etcd)
  (1..3).each do |i|
    config.vm.define "control-#{i}" do |node|
      node.vm.hostname = "rke-control-#{i}"
      node.vm.network "private_network", ip: "192.168.56.#{100 + i}"
      
      node.vm.provider "virtualbox" do |vb|
        vb.name = "rke-control-#{i}"
        vb.memory = "4096"  # Control plane needs more RAM
        vb.cpus = 2
      end
      
      node.vm.provision "shell", path: "provision.sh"
    end
  end
  
  # Worker Nodes
  (1..3).each do |i|
    config.vm.define "worker-#{i}" do |node|
      node.vm.hostname = "rke-worker-#{i}"
      node.vm.network "private_network", ip: "192.168.56.#{110 + i}"
      
      node.vm.provider "virtualbox" do |vb|
        vb.name = "rke-worker-#{i}"
        vb.memory = "4096"  # Workers run application pods
        vb.cpus = 2
      end
      
      node.vm.provision "shell", path: "provision.sh"
    end
  end
end
EOF
```

**Configuration explanation:**

1. **linked_clone = true**
   - VMs share base disk image
   - Faster VM creation
   - Saves disk space

2. **DNS settings**
   - Ensures proper name resolution
   - Prevents DNS timeouts

3. **hostmanager plugin**
   - Automatically manages /etc/hosts on all VMs
   - Enables hostname-based communication
   - Simplifies configuration

4. **Resource allocation:**
   - **LB**: 1GB RAM, 1 CPU (only proxies traffic)
   - **Control Plane**: 4GB RAM, 2 CPU (runs API server, scheduler, controller-manager, etcd)
   - **Workers**: 4GB RAM, 2 CPU (runs application pods)

## Step 3: Create Provisioning Scripts

### Main Provisioning Script (for Kubernetes nodes)

```bash
cat > provision.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "Starting provisioning for $(hostname)..."

# Update system
apt-get update
apt-get upgrade -y

# Install dependencies
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common \
    gnupg \
    lsb-release \
    ntp \
    net-tools \
    vim

# Configure NTP for time synchronization (critical for etcd)
systemctl enable ntp
systemctl start ntp

# Add Docker repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"

# Install Docker (specific production version)
apt-get update
apt-get install -y docker-ce=5:24.0.7-1~ubuntu.22.04~jammy docker-ce-cli=5:24.0.7-1~ubuntu.22.04~jammy containerd.io

# Hold Docker version (prevent unintended upgrades)
apt-mark hold docker-ce docker-ce-cli containerd.io

# Configure Docker daemon for production
mkdir -p /etc/docker
cat > /etc/docker/daemon.json <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "exec-opts": ["native.cgroupdriver=systemd"],
  "live-restore": true,
  "userland-proxy": false
}
EOF

# Create systemd drop-in directory
mkdir -p /etc/systemd/system/docker.service.d

# Add resource limits for Docker
cat > /etc/systemd/system/docker.service.d/limits.conf <<EOF
[Service]
LimitNOFILE=1048576
LimitNPROC=1048576
LimitCORE=infinity
EOF

# Reload systemd and restart Docker
systemctl daemon-reload
systemctl enable docker
systemctl restart docker

# Add vagrant user to docker group
usermod -aG docker vagrant

# Disable swap (Kubernetes requirement)
swapoff -a
sed -i '/swap/d' /etc/fstab

# Configure kernel parameters for Kubernetes
cat > /etc/sysctl.d/99-kubernetes.conf <<EOF
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
vm.overcommit_memory = 1
kernel.panic = 10
kernel.panic_on_oops = 1
EOF

# Load br_netfilter module
modprobe br_netfilter
echo "br_netfilter" > /etc/modules-load.d/br_netfilter.conf

# Apply sysctl settings
sysctl --system

# Configure SSH for automation
mkdir -p /home/vagrant/.ssh
chmod 700 /home/vagrant/.ssh
chown vagrant:vagrant /home/vagrant/.ssh

# Disable SSH DNS lookup (speeds up connections)
sed -i 's/#UseDNS yes/UseDNS no/' /etc/ssh/sshd_config
systemctl restart sshd

# Set up proper timezone
timedatectl set-timezone UTC

# Increase file descriptor limits
cat >> /etc/security/limits.conf <<EOF
* soft nofile 1048576
* hard nofile 1048576
* soft nproc 1048576
* hard nproc 1048576
EOF

# Configure journald (prevent log flooding)
cat > /etc/systemd/journald.conf <<EOF
[Journal]
Storage=persistent
SystemMaxUse=1G
RuntimeMaxUse=100M
EOF

systemctl restart systemd-journald

echo "Provisioning completed for $(hostname)"
SCRIPT

chmod +x provision.sh
```

**Provisioning script breakdown:**

1. **NTP Configuration**
   - Ensures all nodes have synchronized time
   - Critical for etcd (distributed consensus requires accurate time)

2. **Docker Version Pinning**
   - Uses specific Docker version (24.0.7)
   - `apt-mark hold` prevents accidental upgrades
   - Production clusters should use tested versions

3. **Docker Daemon Configuration:**
   - **log-driver**: JSON file logging with rotation
   - **storage-driver: overlay2**: Best performance on modern kernels
   - **cgroup driver: systemd**: Matches Kubernetes expectations
   - **live-restore**: Containers survive Docker daemon restarts
   - **userland-proxy: false**: Better networking performance

4. **Resource Limits**
   - Increases file descriptor limits
   - Allows many concurrent connections
   - Required for etcd and API server

5. **Kernel Parameters:**
   - **bridge-nf-call-iptables**: CNI networking requirement
   - **ip_forward**: Allows pod-to-pod routing
   - **overcommit_memory**: Allows memory overcommit
   - **panic settings**: Auto-reboot on kernel panic

6. **journald Configuration**
   - Prevents log disk exhaustion
   - Caps log size at 1GB

### Load Balancer Provisioning Script

```bash
cat > provision-lb.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "Provisioning Load Balancer..."

# Update system
apt-get update
apt-get upgrade -y

# Install HAProxy
apt-get install -y haproxy

# Backup original config
cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.orig

# Configure HAProxy for Kubernetes API server
cat > /etc/haproxy/haproxy.cfg <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user haproxy
    group haproxy
    daemon

    # Default SSL material locations
    ca-base /etc/ssl/certs
    crt-base /etc/ssl/private

    # SSL/TLS configuration
    ssl-default-bind-ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256
    ssl-default-bind-options ssl-min-ver TLSv1.2 no-tls-tickets

defaults
    log     global
    mode    tcp
    option  tcplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http

# Kubernetes API Server frontend
frontend kubernetes-api
    bind *:6443
    mode tcp
    option tcplog
    default_backend kubernetes-control-plane

# Kubernetes API Server backend
backend kubernetes-control-plane
    mode tcp
    option tcp-check
    balance roundrobin
    
    # Health check for API server
    option tcp-check
    tcp-check connect
    
    # Control plane nodes
    server control-1 192.168.56.101:6443 check fall 3 rise 2
    server control-2 192.168.56.102:6443 check fall 3 rise 2
    server control-3 192.168.56.103:6443 check fall 3 rise 2

# HAProxy statistics page
listen stats
    bind *:8404
    mode http
    stats enable
    stats uri /stats
    stats refresh 30s
    stats admin if TRUE
EOF

# Enable and start HAProxy
systemctl enable haproxy
systemctl restart haproxy

# Verify HAProxy is running
systemctl status haproxy --no-pager

echo "Load Balancer provisioning completed"
SCRIPT

chmod +x provision-lb.sh
```

**HAProxy configuration explained:**

1. **Frontend (kubernetes-api)**
   - Listens on port 6443 (Kubernetes API port)
   - Mode TCP (Layer 4 load balancing, preserves TLS)
   - Single entry point for all API requests

2. **Backend (kubernetes-control-plane)**
   - **balance roundrobin**: Distributes requests evenly
   - **option tcp-check**: Active health checking
   - **fall 3**: Mark down after 3 failed checks
   - **rise 2**: Mark up after 2 successful checks
   - Lists all control plane nodes

3. **Stats Page**
   - Accessible at http://192.168.56.100:8404/stats
   - Shows real-time backend health
   - Useful for monitoring and troubleshooting

**Why HAProxy over other load balancers?**
- Lightweight and fast
- Excellent for TCP load balancing
- Built-in health checking
- Production-proven for Kubernetes
- Easy to configure and monitor

## Step 4: Launch All VMs

Start the entire cluster:

```bash
# Launch all VMs (this will take 20-30 minutes)
vagrant up

# Monitor progress
# VMs will be created in order: lb, control-1, control-2, control-3, worker-1, worker-2, worker-3

# Verify all VMs are running
vagrant status

# Expected output:
# Current machine states:
# lb                        running (virtualbox)
# control-1                 running (virtualbox)
# control-2                 running (virtualbox)
# control-3                 running (virtualbox)
# worker-1                  running (virtualbox)
# worker-2                  running (virtualbox)
# worker-3                  running (virtualbox)
```

**If you encounter memory issues:**

```bash
# Start VMs in batches
vagrant up lb control-1
vagrant up control-2 control-3
vagrant up worker-1 worker-2 worker-3
```

## Step 5: Verify Prerequisites on All Nodes

Check that Docker and dependencies are properly installed:

```bash
# Function to check all nodes
check_node() {
  local node=$1
  echo "Checking $node..."
  vagrant ssh $node -c "docker --version && docker ps && systemctl is-active docker"
}

# Check control plane nodes
check_node control-1
check_node control-2
check_node control-3

# Check worker nodes
check_node worker-1
check_node worker-2
check_node worker-3

# Verify load balancer
vagrant ssh lb -c "systemctl status haproxy --no-pager"
```

## Step 6: Configure SSH Access for RKE

Generate SSH configuration for all nodes:

```bash
# Generate SSH config
vagrant ssh-config > ssh-config

# Test SSH to all nodes
for node in control-1 control-2 control-3 worker-1 worker-2 worker-3; do
  echo "Testing $node..."
  ssh -F ssh-config $node "hostname && docker ps"
done
```

## Step 7: Create Production RKE Configuration

Create a production-grade `cluster.yml`:

```bash
cat > cluster.yml <<'EOF'
# Production RKE Cluster Configuration

# Cluster name
cluster_name: rke-prod-cluster

# Kubernetes version (use stable production version)
kubernetes_version: "v1.28.7-rancher1-1"

# Cluster nodes
nodes:
  # Control Plane + etcd nodes
  - address: 192.168.56.101
    hostname_override: rke-control-1
    user: vagrant
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/controlplane: "true"
    
  - address: 192.168.56.102
    hostname_override: rke-control-2
    user: vagrant
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/controlplane: "true"
    
  - address: 192.168.56.103
    hostname_override: rke-control-3
    user: vagrant
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/controlplane: "true"
  
  # Worker nodes
  - address: 192.168.56.111
    hostname_override: rke-worker-1
    user: vagrant
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/worker: "true"
    
  - address: 192.168.56.112
    hostname_override: rke-worker-2
    user: vagrant
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/worker: "true"
    
  - address: 192.168.56.113
    hostname_override: rke-worker-3
    user: vagrant
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa
    labels:
      node-role.kubernetes.io/worker: "true"

# Services configuration
services:
  # etcd configuration
  etcd:
    backup_config:
      enabled: true
      interval_hours: 12
      retention: 6
      safe_timestamp: false
    creation: 12h
    retention: 72h
    snapshot: true
    
    # etcd performance tuning
    extra_args:
      heartbeat-interval: "500"
      election-timeout: "5000"
      quota-backend-bytes: "8589934592"  # 8GB
      auto-compaction-retention: "8"
  
  # kube-api configuration
  kube-api:
    service_cluster_ip_range: 10.43.0.0/16
    service_node_port_range: 30000-32767
    pod_security_policy: false
    
    # API server hardening
    extra_args:
      audit-log-path: "/var/log/kube-audit/audit.log"
      audit-log-maxage: "30"
      audit-log-maxbackup: "10"
      audit-log-maxsize: "100"
      event-ttl: "168h"
      profiling: "false"
      enable-admission-plugins: "NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,ResourceQuota,NodeRestriction,PodSecurityPolicy"
      
    # Resource limits
    extra_binds:
      - "/var/log/kube-audit:/var/log/kube-audit"
  
  # kube-controller configuration
  kube-controller:
    cluster_cidr: 10.42.0.0/16
    service_cluster_ip_range: 10.43.0.0/16
    
    extra_args:
      profiling: "false"
      terminated-pod-gc-threshold: "1000"
      node-monitor-grace-period: "40s"
      pod-eviction-timeout: "5m"
  
  # scheduler configuration
  scheduler:
    extra_args:
      profiling: "false"
  
  # kubelet configuration
  kubelet:
    cluster_domain: cluster.local
    cluster_dns_server: 10.43.0.10
    infra_container_image: ""
    
    # Kubelet hardening
    extra_args:
      protect-kernel-defaults: "true"
      make-iptables-util-chains: "true"
      event-qps: "0"
      streaming-connection-idle-timeout: "5m"
      tls-cipher-suites: "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256"
    
    # Resource management
    generate_serving_certificate: true

# Network plugin configuration
network:
  plugin: canal
  options:
    canal_iface: eth1
    canal_flannel_backend_type: vxlan
    
    # Calico configuration for network policy
    canal_autoscaler_priority_class_name: system-cluster-critical
    canal_priority_class_name: system-cluster-critical

# DNS configuration
dns:
  provider: coredns
  upstreamnameservers:
    - 8.8.8.8
    - 8.8.4.4
  node_selector:
    node-role.kubernetes.io/controlplane: "true"

# Ingress controller configuration
ingress:
  provider: nginx
  node_selector:
    node-role.kubernetes.io/worker: "true"
  extra_args:
    enable-ssl-passthrough: ""

# Monitoring
monitoring:
  provider: metrics-server
  replicas: 2
  node_selector:
    node-role.kubernetes.io/controlplane: "true"

# Authentication strategy
authentication:
  strategy: x509
  sans:
    - "192.168.56.100"  # Load balancer IP
    - "rke-lb"
    - "localhost"
    - "127.0.0.1"

# Authorization mode
authorization:
  mode: rbac

# Addon job timeout
addon_job_timeout: 45

# Bastion/Jump host configuration (not used in this setup)
# bastion_host:
#   address: x.x.x.x
#   user: ubuntu
#   ssh_key_path: ~/.ssh/id_rsa

# Cloud provider (none for bare metal/VMs)
cloud_provider:
  name: ""

# Prefix path for system images
prefix_path: ""

# Private registries (if needed)
# private_registries:
#   - url: registry.example.com
#     user: username
#     password: password

# SSH key authentication
ssh_key_path: ~/.ssh/id_rsa
ssh_cert_path: ""
ssh_agent_auth: false

# Kubernetes cluster configuration
kubernetes_cloud_provider:
  name: ""

# Upgrade strategy
upgrade_strategy:
  max_unavailable_worker: "10%"
  max_unavailable_controlplane: "1"
  drain: true
  drain_input:
    force: false
    ignore_daemonsets: true
    delete_local_data: true
    timeout: 120
    grace_period: -1

# Enable CRI dockerd (for Docker support)
enable_cri_dockerd: true
EOF
```

**Production configuration highlights:**

1. **etcd Backup**
   - Automated snapshots every 12 hours
   - Retains 6 snapshots (3 days)
   - Critical for disaster recovery

2. **API Server Configuration:**
   - **Audit logging**: Tracks all API requests
   - **Profiling disabled**: Reduces attack surface
   - **Admission plugins**: Enforce security policies
   - **Event TTL 168h**: Keeps events for 1 week

3. **High Availability:**
   - 3 control plane nodes
   - 3 etcd nodes (quorum size)
   - metrics-server has 2 replicas
   - CoreDNS runs on control plane nodes

4. **Security:**
   - **protect-kernel-defaults**: Enforces secure kernel parameters
   - **TLS cipher suites**: Only strong encryption
   - **RBAC**: Role-based access control
   - **PSP ready**: Pod Security Policy support

5. **Node Selectors:**
   - CoreDNS on control plane nodes (high priority)
   - Ingress on worker nodes (app traffic)
   - metrics-server on control plane (HA)

6. **SAN Certificates:**
   - Includes load balancer IP (192.168.56.100)
   - Allows API access through LB
   - Includes localhost for local access

7. **Upgrade Strategy:**
   - Max 10% workers unavailable during upgrades
   - Only 1 control plane node upgraded at a time
   - Gracefully drains nodes before upgrade

### Update SSH Key Paths

```bash
# Get SSH key path for control nodes
VAGRANT_KEY=$(vagrant ssh-config control-1 | grep IdentityFile | awk '{print $2}')

# Update cluster.yml with correct SSH key path
sed -i "s|~/.ssh/id_rsa|$VAGRANT_KEY|g" cluster.yml

# Verify the update
grep ssh_key_path cluster.yml | head -1
```

## Step 8: Deploy Production Cluster

Deploy the cluster using RKE:

```bash
# Validate configuration (optional but recommended)
./rke config --print > /dev/null && echo "Configuration is valid"

# Deploy cluster
./rke up

# This will take 15-20 minutes
# Process:
# 1. Pre-flight checks (SSH, Docker)
# 2. Deploy etcd cluster
# 3. Deploy control plane (API server, scheduler, controller-manager)
# 4. Deploy worker components (kubelet, kube-proxy)
# 5. Deploy network plugin (Canal)
# 6. Deploy DNS (CoreDNS)
# 7. Deploy Ingress (NGINX)
# 8. Deploy metrics-server
# 9. Run post-deploy jobs
```

**Expected output:**
```
INFO[0000] Building Kubernetes cluster
INFO[0000] [dialer] Setup tunnel for host [192.168.56.101]
INFO[0000] [dialer] Setup tunnel for host [192.168.56.102]
INFO[0000] [dialer] Setup tunnel for host [192.168.56.103]
...
INFO[0120] [etcd] Successfully started etcd plane... Checking etcd cluster health
INFO[0125] [controlplane] Successfully started Controller Manager on host [192.168.56.101]
...
INFO[1200] [addons] Setting up Metrics Server
INFO[1210] [ingress] Setting up nginx ingress controller
INFO[1220] Finished building Kubernetes cluster successfully
```

## Step 9: Configure kubectl with Load Balancer

The generated kubeconfig points directly to control plane nodes. Update it to use the load balancer:

```bash
# Backup original kubeconfig
cp kube_config_cluster.yml kube_config_cluster.yml.backup

# Update server address to use load balancer
sed -i 's|server: https://192.168.56.101:6443|server: https://192.168.56.100:6443|' kube_config_cluster.yml

# Copy to standard kubectl location
mkdir -p ~/.kube
cp kube_config_cluster.yml ~/.kube/config

# Or use KUBECONFIG environment variable
export KUBECONFIG=$(pwd)/kube_config_cluster.yml

# Verify cluster access through load balancer
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://192.168.56.100:6443
# CoreDNS is running at https://192.168.56.100:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

**Why use the load balancer?**
- Single entry point for API access
- Automatic failover if one control plane node fails
- Distributes load across all API servers
- Enables zero-downtime control plane upgrades

## Step 10: Verify Production Cluster

### Check Node Status

```bash
# View all nodes
kubectl get nodes -o wide

# Expected output:
# NAME             STATUS   ROLES                      AGE   VERSION
# rke-control-1    Ready    controlplane,etcd          5m    v1.28.7
# rke-control-2    Ready    controlplane,etcd          5m    v1.28.7
# rke-control-3    Ready    controlplane,etcd          5m    v1.28.7
# rke-worker-1     Ready    worker                     5m    v1.28.7
# rke-worker-2     Ready    worker                     5m    v1.28.7
# rke-worker-3     Ready    worker                     5m    v1.28.7

# Check node labels
kubectl get nodes --show-labels

# Describe a control plane node
kubectl describe node rke-control-1 | head -40
```

### Check System Pods

```bash
# View all system pods
kubectl get pods -n kube-system -o wide

# Expected pods:
# - canal (one per node, 6 total)
# - coredns (2 replicas on control plane nodes)
# - metrics-server (2 replicas on control plane nodes)
# - rke-*-addon-deploy-job (completed)

# Check ingress controller
kubectl get pods -n ingress-nginx

# Check all namespaces
kubectl get pods --all-namespaces
```

### Verify High Availability

Test HA by checking API server accessibility:

```bash
# Test direct access to each control plane node
for ip in 192.168.56.101 192.168.56.102 192.168.56.103; do
  echo "Testing control plane at $ip..."
  curl -k https://$ip:6443/healthz
done

# All should return: ok

# Test load balancer
echo "Testing load balancer..."
curl -k https://192.168.56.100:6443/healthz

# Check HAProxy stats
curl http://192.168.56.100:8404/stats
# Or open in browser: http://192.168.56.100:8404/stats
```

### Verify etcd Cluster

```bash
# SSH into a control plane node
vagrant ssh control-1

# Check etcd cluster health
docker exec $(docker ps | grep etcd | awk '{print $1}' | head -1) \
  etcdctl \
  --endpoints=https://192.168.56.101:2379,https://192.168.56.102:2379,https://192.168.56.103:2379 \
  --cacert=/etc/kubernetes/ssl/kube-ca.pem \
  --cert=/etc/kubernetes/ssl/kube-etcd-*.pem \
  --key=/etc/kubernetes/ssl/kube-etcd-*-key.pem \
  endpoint health

# Expected output:
# https://192.168.56.101:2379 is healthy...
# https://192.168.56.102:2379 is healthy...
# https://192.168.56.103:2379 is healthy...

# Check etcd member list
docker exec $(docker ps | grep etcd | awk '{print $1}' | head -1) \
  etcdctl member list

exit
```

### Check Cluster Component Status

```bash
# View component statuses
kubectl get componentstatuses

# Check events for any issues
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -20

# Check resource usage
kubectl top nodes
kubectl top pods -A

# Verify DNS resolution
kubectl run test-dns --image=busybox:1.36 --rm -it --restart=Never -- nslookup kubernetes.default
```

## Step 11: Deploy Production Workload

Deploy a highly available application:

```bash
# Create production namespace
kubectl create namespace production

# Deploy a multi-replica application with affinity rules
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  namespace: production
spec:
  replicas: 6  # 2 per worker node
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      # Anti-affinity: spread pods across nodes
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - web-app
              topologyKey: kubernetes.io/hostname
      
      # Only schedule on worker nodes
      nodeSelector:
        node-role.kubernetes.io/worker: "true"
      
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
          name: http
        
        # Resource limits
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        
        # Liveness probe
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        
        # Readiness probe
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: web-app-service
  namespace: production
spec:
  selector:
    app: web-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
  sessionAffinity: ClientIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-app-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: web-app.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-app-service
            port:
              number: 80
EOF

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=web-app -n production --timeout=120s

# Check pod distribution across nodes
kubectl get pods -n production -o wide

# Verify all pods are on worker nodes and spread evenly
kubectl get pods -n production -o wide | grep web-app
```

**Deployment features explained:**

1. **Pod Anti-Affinity**
   - Spreads pods across different nodes
   - Increases availability (node failure affects fewer pods)
   - `preferredDuringSchedulingIgnoredDuringExecution`: Soft rule (best effort)

2. **Node Selector**
   - Ensures pods only run on worker nodes
   - Keeps control plane nodes free for cluster operations

3. **Probes:**
   - **Liveness**: Restarts container if unhealthy
   - **Readiness**: Removes from service endpoints if not ready
   - Different thresholds for stability

4. **Session Affinity**
   - `ClientIP`: Routes same client to same pod
   - Important for stateful sessions

5. **Ingress**
   - Provides HTTP/HTTPS access from outside
   - Uses NGINX ingress controller
   - Can configure TLS, rate limiting, etc.

### Test the Application

```bash
# Get ingress address (will be worker node IPs)
kubectl get ingress -n production

# Test via service (from within cluster)
kubectl run curl-test --image=curlimages/curl:8.1.0 --rm -it --restart=Never -- \
  curl -H "Host: web-app.local" http://web-app-service.production.svc.cluster.local

# Test via ingress (from host machine)
# Add to /etc/hosts on your host:
echo "192.168.56.111 web-app.local" | sudo tee -a /etc/hosts

# Test with curl
curl http://web-app.local

# Or add multiple worker IPs for redundancy
sudo sed -i '/web-app.local/d' /etc/hosts
echo "192.168.56.111 192.168.56.112 192.168.56.113 web-app.local" | sudo tee -a /etc/hosts
```

## Step 12: Configure Production Backups

### Automated etcd Backups

RKE already configured automated etcd backups. Verify they're working:

```bash
# Check backup configuration
./rke etcd snapshot-save --name manual-snapshot

# List backups on control plane nodes
vagrant ssh control-1 -c "sudo ls -lh /opt/rke/etcd-snapshots/"

# Backups are stored at /opt/rke/etcd-snapshots/
# With names like: 2024-01-04T12:00:00Z_etcd
```

### Manual Backup Process

```bash
# Take a manual snapshot
./rke etcd snapshot-save --name production-backup-$(date +%Y%m%d-%H%M%S)

# Backup cluster state and configuration
mkdir -p ~/rke-prod-cluster/backups
cp cluster.yml ~/rke-prod-cluster/backups/cluster.yml.$(date +%Y%m%d)
cp cluster.rkestate ~/rke-prod-cluster/backups/cluster.rkestate.$(date +%Y%m%d)
cp kube_config_cluster.yml ~/rke-prod-cluster/backups/kube_config.$(date +%Y%m%d)

# Create backup script for automation
cat > backup-cluster.sh <<'SCRIPT'
#!/bin/bash
set -e

BACKUP_DIR=~/rke-prod-cluster/backups
DATE=$(date +%Y%m%d-%H%M%S)

mkdir -p $BACKUP_DIR

# etcd snapshot
./rke etcd snapshot-save --name backup-$DATE

# Configuration files
cp cluster.yml $BACKUP_DIR/cluster.yml.$DATE
cp cluster.rkestate $BACKUP_DIR/cluster.rkestate.$DATE
cp kube_config_cluster.yml $BACKUP_DIR/kube_config.$DATE

# Compress old backups
find $BACKUP_DIR -type f -name "*.$(date +%Y%m%d)*" ! -name "*.gz" -exec gzip {} \;

# Delete backups older than 30 days
find $BACKUP_DIR -type f -mtime +30 -delete

echo "Backup completed: backup-$DATE"
SCRIPT

chmod +x backup-cluster.sh

# Add to crontab for daily backups
(crontab -l 2>/dev/null; echo "0 2 * * * cd ~/rke-prod-cluster && ./backup-cluster.sh >> ~/rke-prod-cluster/backup.log 2>&1") | crontab -
```

### Test Restore Process

```bash
# List available snapshots
./rke etcd snapshot-restore --name <snapshot-name>

# Note: Full restore requires cluster recreation
# See documentation: https://rke.docs.rancher.com/etcd-snapshots/restoring-backups
```

## Step 13: Production Monitoring Setup

### Install Prometheus Stack

```bash
# Add Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create monitoring namespace
kubectl create namespace monitoring

# Install Prometheus Operator
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.retention=15d \
  --set prometheus.prometheusSpec.resources.requests.memory=2Gi \
  --set prometheus.prometheusSpec.resources.requests.cpu=1000m \
  --set grafana.adminPassword=admin123 \
  --set alertmanager.enabled=true \
  --set nodeExporter.enabled=true \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=300s

# Check all monitoring components
kubectl get pods -n monitoring
```

### Access Monitoring Dashboards

```bash
# Port forward Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80 &

# Access Grafana at http://localhost:3000
# Username: admin
# Password: admin123

# Port forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090 &

# Access Prometheus at http://localhost:9090

# Port forward Alertmanager
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-alertmanager 9093:9093 &

# Access Alertmanager at http://localhost:9093
```

### Configure Alerts

```bash
# Create custom alert rules
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: custom-alerts
  namespace: monitoring
data:
  custom-alerts.yaml: |
    groups:
    - name: production.rules
      interval: 30s
      rules:
      - alert: HighCPUUsage
        expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High CPU usage detected"
          description: "Node {{ \$labels.instance }} CPU usage is above 80%"
      
      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High memory usage detected"
          description: "Node {{ \$labels.instance }} memory usage is above 85%"
      
      - alert: PodCrashLooping
        expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Pod is crash looping"
          description: "Pod {{ \$labels.namespace }}/{{ \$labels.pod }} is restarting frequently"
EOF
```

## Step 14: Production Security Hardening

### Enable Pod Security Policies (if needed)

```bash
# Create restricted PSP
cat <<EOF | kubectl apply -f -
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
  annotations:
    seccomp.security.alpha.kubernetes.io/allowedProfileNames: 'runtime/default'
    apparmor.security.beta.kubernetes.io/allowedProfileNames: 'runtime/default'
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
    - 'downwardAPI'
    - 'persistentVolumeClaim'
  hostNetwork: false
  hostIPC: false
  hostPID: false
  runAsUser:
    rule: 'MustRunAsNonRoot'
  seLinux:
    rule: 'RunAsAny'
  fsGroup:
    rule: 'RunAsAny'
  readOnlyRootFilesystem: false
EOF
```

### Network Policies

```bash
# Create default deny-all network policy
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-app
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web-app
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 80
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to:
    - podSelector:
        matchLabels:
          app: web-app
    ports:
    - protocol: TCP
      port: 80
EOF
```

### RBAC Configuration

```bash
# Create read-only user for developers
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: developer
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-role
  namespace: production
rules:
- apiGroups: ["", "apps", "batch"]
  resources: ["pods", "deployments", "jobs", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: developer
  namespace: production
roleRef:
  kind: Role
  name: developer-role
  apiGroup: rbac.authorization.k8s.io
EOF
```

## Step 15: Testing High Availability

### Test Control Plane Failover

```bash
# Simulate control plane node failure
vagrant halt control-1

# Verify cluster still works
kubectl get nodes

# API should still be accessible through load balancer
kubectl get pods -n kube-system

# Check HAProxy stats - control-1 should be marked DOWN
curl http://192.168.56.100:8404/stats | grep control-1

# Create a test deployment to verify scheduler works
kubectl create deployment test-ha --image=nginx:1.25 --replicas=3 -n production

# Verify pods are scheduled
kubectl get pods -n production -l app=test-ha -o wide

# Bring node back up
vagrant up control-1

# Wait for node to rejoin
kubectl get nodes -w

# Clean up test
kubectl delete deployment test-ha -n production
```

### Test Worker Node Failure

```bash
# Check current pod distribution
kubectl get pods -n production -o wide

# Simulate worker node failure
vagrant halt worker-1

# Watch pods being rescheduled
kubectl get pods -n production -w

# Pods on worker-1 will eventually be rescheduled to other workers
# This takes ~5 minutes (pod-eviction-timeout)

# Verify application still accessible
curl http://web-app.local

# Bring node back
vagrant up worker-1

# Pods won't automatically move back (normal Kubernetes behavior)
```

### Test etcd Failover

```bash
# Current etcd member count
vagrant ssh control-1 -c "docker exec \$(docker ps | grep etcd | awk '{print \$1}' | head -1) etcdctl member list"

# Stop one etcd member
vagrant halt control-2

# Verify etcd still has quorum (2/3 nodes)
vagrant ssh control-1 -c "docker exec \$(docker ps | grep etcd | awk '{print \$1}' | head -1) etcdctl endpoint health"

# Cluster should still function
kubectl get nodes

# Bring back the node
vagrant up control-2
```

## Troubleshooting Production Issues

### Issue: Pods Not Scheduling on Specific Nodes

```bash
# Check node taints
kubectl describe nodes | grep -A 5 Taints

# Check node capacity
kubectl describe nodes | grep -A 10 "Allocated resources"

# Check pod events
kubectl describe pod <pod-name> -n <namespace>

# If node is cordoned
kubectl uncordon <node-name>
```

### Issue: High etcd Latency

```bash
# Check etcd metrics
vagrant ssh control-1
docker exec $(docker ps | grep etcd | awk '{print $1}' | head -1) etcdctl endpoint status --write-out=table

# Check disk I/O
iostat -x 1 5

# If slow disk, increase etcd timeout in cluster.yml:
# services:
#   etcd:
#     extra_args:
#       heartbeat-interval: "1000"
#       election-timeout: "10000"
```

### Issue: API Server Overloaded

```bash
# Check API server logs
vagrant ssh control-1
docker logs $(docker ps | grep kube-apiserver | awk '{print $1}') | tail -100

# Check request rate
kubectl top pods -n kube-system -l component=kube-apiserver

# If needed, increase API server resources in cluster.yml:
# services:
#   kube-api:
#     extra_args:
#       max-requests-inflight: "800"
#       max-mutating-requests-inflight: "400"
```

### Issue: Network Performance Problems

```bash
# Test pod-to-pod network latency
kubectl run test-network-1 --image=nicolaka/netshoot --restart=Never -- sleep 3600
kubectl run test-network-2 --image=nicolaka/netshoot --restart=Never -- sleep 3600

POD1_IP=$(kubectl get pod test-network-1 -o jsonpath='{.status.podIP}')
kubectl exec test-network-2 -- ping -c 10 $POD1_IP

# Check CNI logs
vagrant ssh worker-1
docker logs $(docker ps | grep canal | awk '{print $1}')

# Verify MTU settings
ip link show eth1

# Clean up
kubectl delete pod test-network-1 test-network-2
```

## Cluster Maintenance

### Upgrade Kubernetes Version

```bash
# Backup before upgrade
./backup-cluster.sh

# Update cluster.yml with new Kubernetes version
sed -i 's/kubernetes_version: "v1.28.7-rancher1-1"/kubernetes_version: "v1.29.0-rancher1-1"/' cluster.yml

# Perform upgrade (gracefully drains nodes)
./rke up

# Verify upgrade
kubectl get nodes
kubectl version
```

### Add Worker Node

```bash
# Edit Vagrantfile to add worker-4
# Add to cluster.yml:
cat >> cluster.yml <<'EOF'
  - address: 192.168.56.114
    hostname_override: rke-worker-4
    user: vagrant
    role: [worker]
    ssh_key_path: <vagrant-key-path>
    labels:
      node-role.kubernetes.io/worker: "true"
EOF

# Start new VM
vagrant up worker-4

# Update cluster
./rke up

# Verify new node
kubectl get nodes
```

### Remove Worker Node

```bash
# Drain node
kubectl drain rke-worker-3 --ignore-daemonsets --delete-emptydir-data

# Remove from cluster.yml
# Remove the worker-3 node section

# Update cluster
./rke up

# Delete node object
kubectl delete node rke-worker-3

# Destroy VM
vagrant destroy worker-3 -f
```

### Certificate Rotation

```bash
# RKE automatically rotates certificates before expiry
# To manually rotate:
./rke cert rotate

# Verify certificate expiry
vagrant ssh control-1
docker exec $(docker ps | grep kube-apiserver | awk '{print $1}') \
  openssl x509 -in /etc/kubernetes/ssl/kube-apiserver.pem -noout -dates
```

## Cluster Cleanup

### Complete Cluster Removal

```bash
# Remove Kubernetes cluster
./rke remove

# Destroy all VMs
vagrant destroy -f

# Clean up local files
rm -rf .vagrant
rm -f cluster.rkestate kube_config_cluster.yml

# Keep backups
ls -lh ~/rke-prod-cluster/backups/
```

### Partial Cleanup (Keep VMs)

```bash
# Remove Kubernetes only
./rke remove

# VMs remain running with Docker
# Can redeploy cluster without VM recreation:
./rke up
```

## Production Best Practices Summary

### High Availability
- Minimum 3 control plane nodes
- Minimum 3 etcd nodes (odd number for quorum)
- Load balancer for API server
- Multiple replicas for critical services
- Pod anti-affinity for application distribution

### Security
- Network policies (default deny)
- RBAC with least privilege
- Pod Security Policies (or Pod Security Standards in 1.25+)
- Regular security updates
- Audit logging enabled
- TLS everywhere

### Monitoring
- Prometheus for metrics
- Grafana for visualization
- Alertmanager for notifications
- Log aggregation (consider ELK or Loki)
- Uptime monitoring

### Backup
- Automated etcd snapshots
- Configuration version control
- Regular restore testing
- Offsite backup storage
- Documented restore procedures

### Maintenance
- Regular Kubernetes upgrades
- Node OS patching schedule
- Capacity planning
- Performance monitoring
- Disaster recovery drills

## Performance Optimization Tips

### For Host Machine

```bash
# Increase VM disk I/O performance
# Edit Vagrantfile, add to provider block:
vb.customize ["storagectl", :id, "--name", "SATA Controller", "--hostiocache", "on"]

# Use SSD for VM storage if available
# Enable VM acceleration features in BIOS
```

### For Cluster

```bash
# Tune etcd for performance (edit cluster.yml)
services:
  etcd:
    extra_args:
      quota-backend-bytes: "8589934592"
      auto-compaction-mode: "periodic"
      auto-compaction-retention: "8h"

# Reduce API server logging verbosity
services:
  kube-api:
    extra_args:
      v: "2"  # Instead of default 4

# Enable caching for better performance
services:
  kubelet:
    extra_args:
      serialize-image-pulls: "false"
      max-pods: "110"
```

## Next Steps

### Production Enhancements
1. **Persistent Storage**: Install Longhorn or other CSI driver
2. **Service Mesh**: Consider Istio or Linkerd for advanced traffic management
3. **GitOps**: Set up ArgoCD or Flux for automated deployments
4. **Secrets Management**: Integrate with HashiCorp Vault or sealed-secrets
5. **Cost Monitoring**: Install kubecost for resource usage tracking

### Documentation
- Document cluster architecture
- Create runbooks for common operations
- Maintain change log
- Document disaster recovery procedures
- Create operational dashboards

## Comparison with Other Environments

| Feature | Vagrant Production | Multipass Production | Ubuntu VMs Production |
|---------|-------------------|---------------------|----------------------|
| Setup Time | Medium (15-20 min) | Fast (10-15 min) | Slow (30+ min) |
| Resource Usage | Medium | Low | Low |
| Automation | Excellent | Good | Manual |
| Reproducibility | Excellent | Good | Fair |
| Host Integration | Good | Excellent | Variable |
| Best For | Lab environments | Mac/Windows hosts | Real bare metal |

For Multipass production setup, see [multipass-prod.md](multipass-prod.md).
For Ubuntu VM production setup, see [ubuntu-vm-prod.md](ubuntu-vm-prod.md).

## Summary

You now have a production-grade RKE cluster with:
- High availability control plane and etcd
- Load balanced API access
- Production security configurations
- Automated backups
- Monitoring stack
- Testing procedures
- Maintenance workflows

This setup simulates a real production environment and provides a solid foundation for learning production Kubernetes operations, testing deployment strategies, and practicing disaster recovery procedures.
