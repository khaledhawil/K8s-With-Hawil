# RKE Deployment with Vagrant - Development Environment

## Overview

This guide walks you through deploying a development RKE (Rancher Kubernetes Engine) cluster using Vagrant. This setup is optimized for learning, testing, and development purposes on a single workstation.

## What You'll Build

A lightweight RKE cluster with:
- 1 control plane + worker node (all-in-one)
- Or 1 control plane + 1 worker node (optional)
- Minimal resource allocation
- Quick setup and teardown
- Suitable for testing applications and learning Kubernetes

## Prerequisites

### Host System Requirements
- Ubuntu 20.04 or 22.04 LTS (or any Linux distro supporting Vagrant)
- Minimum 4GB RAM (8GB recommended)
- Minimum 2 CPU cores
- 20GB available disk space
- Virtualization enabled in BIOS (VT-x for Intel, AMD-V for AMD)

### Required Software

Install VirtualBox and Vagrant on your host:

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

# Verify installations
virtualbox --help
vagrant --version
```

**Why these tools?**
- **VirtualBox**: Free, open-source hypervisor that creates and manages VMs
- **Vagrant**: Automates VM creation, configuration, and provisioning using simple configuration files
- Together they provide reproducible, version-controlled infrastructure

## Step 1: Download RKE Binary

Download the RKE CLI tool on your host machine:

```bash
# Create directory for RKE
mkdir -p ~/rke-cluster
cd ~/rke-cluster

# Download RKE binary (check for latest version at https://github.com/rancher/rke/releases)
RKE_VERSION="v1.5.6"
wget https://github.com/rancher/rke/releases/download/${RKE_VERSION}/rke_linux-amd64

# Rename and make executable
mv rke_linux-amd64 rke
chmod +x rke

# Verify installation
./rke --version
```

**Why download RKE on the host?**
- RKE is a CLI tool that orchestrates cluster deployment from outside the cluster
- It connects to VMs via SSH and deploys Kubernetes components
- Running it from the host gives you better control and easier access to cluster configuration files

## Step 2: Create Vagrant Configuration

Create a `Vagrantfile` for your development cluster:

### Option A: Single-Node Cluster (Simplest)

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 22.04 LTS base box
  config.vm.box = "ubuntu/jammy64"
  
  # Configure the single node
  config.vm.define "rke-dev" do |node|
    node.vm.hostname = "rke-dev"
    
    # Private network for cluster communication
    node.vm.network "private_network", ip: "192.168.56.10"
    
    # Resource allocation (development-friendly)
    node.vm.provider "virtualbox" do |vb|
      vb.name = "rke-dev"
      vb.memory = "3072"  # 3GB RAM
      vb.cpus = 2
    end
    
    # Provisioning script
    node.vm.provision "shell", inline: <<-SHELL
      # Update system
      apt-get update
      
      # Install Docker
      apt-get install -y apt-transport-https ca-certificates curl software-properties-common
      curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
      add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
      apt-get update
      apt-get install -y docker-ce docker-ce-cli containerd.io
      
      # Add vagrant user to docker group
      usermod -aG docker vagrant
      
      # Enable and start Docker
      systemctl enable docker
      systemctl start docker
      
      # Disable swap (required for Kubernetes)
      swapoff -a
      sed -i '/swap/d' /etc/fstab
      
      # Set up SSH key authentication for vagrant user
      mkdir -p /home/vagrant/.ssh
      chmod 700 /home/vagrant/.ssh
      chown vagrant:vagrant /home/vagrant/.ssh
    SHELL
  end
end
EOF
```

**Understanding the Vagrantfile:**

1. **`config.vm.box = "ubuntu/jammy64"`**
   - Uses Ubuntu 22.04 LTS as the base operating system
   - Vagrant downloads this "box" (VM template) automatically

2. **`node.vm.network "private_network", ip: "192.168.56.10"`**
   - Creates a private network between host and VM
   - Static IP makes SSH access predictable
   - This IP will be used in RKE's cluster configuration

3. **`vb.memory = "3072"` and `vb.cpus = 2`**
   - Allocates 3GB RAM and 2 CPUs to the VM
   - Sufficient for development workloads
   - Can be adjusted based on your host's resources

4. **Provisioning script does:**
   - Installs Docker (required by RKE)
   - Adds vagrant user to docker group (allows non-root Docker usage)
   - Disables swap (Kubernetes requirement)
   - Sets up SSH directory for key-based authentication

### Option B: Multi-Node Cluster (1 Control Plane + 1 Worker)

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  
  # Control plane node
  config.vm.define "rke-control" do |node|
    node.vm.hostname = "rke-control"
    node.vm.network "private_network", ip: "192.168.56.10"
    
    node.vm.provider "virtualbox" do |vb|
      vb.name = "rke-control"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    node.vm.provision "shell", path: "provision.sh"
  end
  
  # Worker node
  config.vm.define "rke-worker1" do |node|
    node.vm.hostname = "rke-worker1"
    node.vm.network "private_network", ip: "192.168.56.11"
    
    node.vm.provider "virtualbox" do |vb|
      vb.name = "rke-worker1"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    node.vm.provision "shell", path: "provision.sh"
  end
end
EOF

# Create the shared provisioning script
cat > provision.sh <<'SCRIPT'
#!/bin/bash
set -e

# Update system
apt-get update

# Install Docker
apt-get install -y apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
apt-get update
apt-get install -y docker-ce docker-ce-cli containerd.io

# Configure Docker daemon
cat > /etc/docker/daemon.json <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

# Add vagrant user to docker group
usermod -aG docker vagrant

# Enable and start Docker
systemctl enable docker
systemctl restart docker

# Disable swap
swapoff -a
sed -i '/swap/d' /etc/fstab

# Set up SSH
mkdir -p /home/vagrant/.ssh
chmod 700 /home/vagrant/.ssh
chown vagrant:vagrant /home/vagrant/.ssh

# Ensure proper permissions
chmod 600 /home/vagrant/.ssh/authorized_keys || true
SCRIPT

chmod +x provision.sh
```

**Multi-node benefits:**
- More realistic cluster topology
- Tests pod scheduling across nodes
- Better understanding of node communication
- Still lightweight enough for development

## Step 3: Launch VMs

Start your Vagrant environment:

```bash
# Start all VMs
vagrant up

# This will:
# 1. Download Ubuntu 22.04 box (first time only, ~700MB)
# 2. Create VM(s) with specified resources
# 3. Configure network interfaces
# 4. Run provisioning scripts (install Docker, etc.)
# 5. Take approximately 5-10 minutes on first run
```

**Expected output:**
```
Bringing machine 'rke-dev' up with 'virtualbox' provider...
==> rke-dev: Importing base box 'ubuntu/jammy64'...
==> rke-dev: Matching MAC address for NAT networking...
==> rke-dev: Setting the name of the VM: rke-dev
...
==> rke-dev: Running provisioner: shell...
```

Verify VMs are running:

```bash
# Check VM status
vagrant status

# Should show:
# rke-dev                   running (virtualbox)
```

## Step 4: Set Up SSH Access

RKE needs passwordless SSH access to cluster nodes:

```bash
# Get Vagrant's SSH key path
vagrant ssh-config

# You'll see output like:
# Host rke-dev
#   HostName 127.0.0.1
#   User vagrant
#   Port 2222
#   IdentityFile /home/user/rke-cluster/.vagrant/machines/rke-dev/virtualbox/private_key
```

For easier access, create an SSH config file:

```bash
# Generate SSH config
vagrant ssh-config > ssh-config

# Test SSH access (should connect without password)
ssh -F ssh-config rke-dev "docker --version"
```

**Why SSH configuration matters:**
- RKE uses SSH to connect to nodes and execute commands
- Passwordless authentication is required for automation
- Vagrant automatically generates SSH keys for each VM

## Step 5: Create RKE Cluster Configuration

Create a minimal `cluster.yml` for development:

### For Single-Node Cluster:

```bash
cat > cluster.yml <<'EOF'
# Kubernetes version to install
kubernetes_version: "v1.28.7-rancher1-1"

# Cluster nodes
nodes:
  - address: 192.168.56.10
    user: vagrant
    role: [controlplane, etcd, worker]
    ssh_key_path: ~/.ssh/id_rsa
    port: 22

# Network plugin configuration
network:
  plugin: canal
  options:
    canal_iface: eth1
    flannel_backend_type: vxlan

# DNS provider
dns:
  provider: coredns

# Ingress controller
ingress:
  provider: none

# Enable metrics server for kubectl top
monitoring:
  provider: metrics-server

# Authentication
authentication:
  strategy: x509

# System images (uses default Rancher images)
system_images:
  kubernetes: rancher/hyperkube:v1.28.7-rancher1

# Cluster name
cluster_name: rke-dev-cluster
EOF
```

**Configuration breakdown:**

1. **`kubernetes_version`**
   - Specifies which Kubernetes version to install
   - RKE bundles Kubernetes with Rancher-specific patches
   - Check available versions: https://github.com/rancher/rke/releases

2. **`nodes` section:**
   - **`address`**: IP address of the node (from Vagrantfile)
   - **`user`**: SSH user (vagrant is default)
   - **`role`**: Node roles
     - `controlplane`: Runs API server, scheduler, controller-manager
     - `etcd`: Runs etcd database
     - `worker`: Runs application pods
   - Single-node clusters have all roles on one node

3. **`network.plugin: canal`**
   - Canal = Flannel (networking) + Calico (network policy)
   - Provides pod-to-pod communication across nodes
   - `canal_iface: eth1` tells it to use the private network interface

4. **`dns.provider: coredns`**
   - CoreDNS provides cluster-internal DNS resolution
   - Allows pods to reach services by name (e.g., `my-service.default.svc.cluster.local`)

5. **`ingress.provider: none`**
   - Skips ingress controller installation (can add later)
   - Reduces resource usage for development

6. **`monitoring.provider: metrics-server`**
   - Enables `kubectl top nodes` and `kubectl top pods`
   - Collects CPU and memory metrics

### Update SSH Key Path

Replace `~/.ssh/id_rsa` with your actual Vagrant SSH key:

```bash
# Find the SSH key path from vagrant ssh-config
VAGRANT_KEY=$(vagrant ssh-config | grep IdentityFile | awk '{print $2}')

# Update cluster.yml
sed -i "s|~/.ssh/id_rsa|$VAGRANT_KEY|g" cluster.yml
```

### For Multi-Node Cluster:

```bash
cat > cluster.yml <<'EOF'
kubernetes_version: "v1.28.7-rancher1-1"

nodes:
  - address: 192.168.56.10
    user: vagrant
    role: [controlplane, etcd]
    ssh_key_path: ~/.ssh/id_rsa
    hostname_override: rke-control
    
  - address: 192.168.56.11
    user: vagrant
    role: [worker]
    ssh_key_path: ~/.ssh/id_rsa
    hostname_override: rke-worker1

network:
  plugin: canal
  options:
    canal_iface: eth1
    flannel_backend_type: vxlan

dns:
  provider: coredns

ingress:
  provider: none

monitoring:
  provider: metrics-server

authentication:
  strategy: x509

cluster_name: rke-dev-cluster
EOF

# Update SSH key path for all nodes
VAGRANT_KEY=$(vagrant ssh-config rke-control | grep IdentityFile | awk '{print $2}')
sed -i "s|~/.ssh/id_rsa|$VAGRANT_KEY|g" cluster.yml
```

**Multi-node configuration notes:**
- Control plane and etcd run on separate node
- Worker node only runs application workloads
- More realistic for testing scheduling and node affinity

## Step 6: Deploy the Cluster

Run RKE to deploy Kubernetes:

```bash
# Deploy the cluster
./rke up

# This process will:
# 1. Validate SSH connectivity to all nodes
# 2. Pull required Docker images on each node
# 3. Start etcd containers
# 4. Start control plane containers (API server, scheduler, controller-manager)
# 5. Start worker components (kubelet, kube-proxy)
# 6. Deploy network plugin (Canal)
# 7. Deploy CoreDNS
# 8. Deploy metrics-server
# 9. Generate kubeconfig file
# 
# Expected time: 5-10 minutes
```

**What happens during deployment:**

1. **SSH Pre-checks**: RKE connects to each node and validates Docker is running
2. **Certificate Generation**: Creates TLS certificates for secure communication
3. **etcd Deployment**: Starts etcd as Docker containers
4. **Control Plane**: Deploys kube-apiserver, kube-scheduler, kube-controller-manager
5. **Worker Components**: Deploys kubelet and kube-proxy on worker nodes
6. **Networking**: Deploys Canal CNI plugin for pod networking
7. **DNS**: Deploys CoreDNS for service discovery
8. **Add-ons**: Deploys metrics-server and any other enabled add-ons

**Expected output:**
```
INFO[0000] Building Kubernetes cluster
INFO[0000] [dialer] Setup tunnel for host [192.168.56.10]
INFO[0001] [network] Deploying port listener containers
INFO[0002] [network] Pulling image [rancher/rke-tools:v0.1.96] on host [192.168.56.10]
...
INFO[0180] [addons] Setting up Metrics Server
INFO[0185] [addons] Saving ConfigMap for addon rke-metrics-addon to Kubernetes
INFO[0186] [ingress] ingress controller is disabled, skipping ingress controller
INFO[0186] Finished building Kubernetes cluster successfully
```

## Step 7: Configure kubectl

RKE generates a `kube_config_cluster.yml` file for cluster access:

```bash
# Copy kubeconfig to standard location
mkdir -p ~/.kube
cp kube_config_cluster.yml ~/.kube/config

# Or use it directly with KUBECONFIG environment variable
export KUBECONFIG=$(pwd)/kube_config_cluster.yml

# Verify cluster access
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://192.168.56.10:6443
# CoreDNS is running at https://192.168.56.10:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

**Understanding kubeconfig:**
- Contains cluster connection details (API server address, port)
- Contains authentication certificates
- Allows kubectl to authenticate and communicate with the cluster
- Can manage multiple clusters with contexts

## Step 8: Verify Cluster Status

Check that all components are healthy:

```bash
# View all nodes
kubectl get nodes

# Expected output:
# NAME         STATUS   ROLES                      AGE   VERSION
# rke-dev      Ready    controlplane,etcd,worker   5m    v1.28.7

# Check system pods
kubectl get pods -n kube-system

# Expected output (all pods should be Running):
# NAME                                       READY   STATUS    RESTARTS   AGE
# canal-xxxxx                                2/2     Running   0          4m
# coredns-xxxxxxxxxx-xxxxx                   1/1     Running   0          4m
# coredns-xxxxxxxxxx-xxxxx                   1/1     Running   0          4m
# coredns-autoscaler-xxxxxxxxxx-xxxxx        1/1     Running   0          4m
# metrics-server-xxxxxxxxxx-xxxxx            1/1     Running   0          4m
# rke-coredns-addon-deploy-job-xxxxx         0/1     Completed 0          4m
# rke-metrics-addon-deploy-job-xxxxx         0/1     Completed 0          4m

# Check cluster component health
kubectl get componentstatuses

# View cluster events
kubectl get events --all-namespaces --sort-by='.lastTimestamp'
```

**Understanding the pods:**

1. **canal-xxxxx**: 
   - Two containers: flannel (networking) and calico (network policy)
   - Runs on every node (DaemonSet)
   - Provides pod networking and security

2. **coredns-xxxxx**: 
   - Two replicas for high availability
   - Provides DNS resolution within cluster
   - Allows services to be reached by name

3. **coredns-autoscaler**: 
   - Automatically scales CoreDNS based on cluster size
   - Ensures adequate DNS capacity

4. **metrics-server**: 
   - Collects resource metrics from nodes and pods
   - Required for `kubectl top` and Horizontal Pod Autoscaler

5. **Job pods (Completed)**: 
   - One-time setup jobs that deployed add-ons
   - Safe to delete once completed

## Step 9: Test with Sample Workload

Deploy a test application to verify cluster functionality:

```bash
# Create a test namespace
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
        image: nginx:1.25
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
  - protocol: TCP
    port: 80
    targetPort: 80
  type: ClusterIP
EOF

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=nginx -n test-app --timeout=60s

# Check deployment
kubectl get all -n test-app

# Expected output:
# NAME                              READY   STATUS    RESTARTS   AGE
# pod/nginx-test-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
# pod/nginx-test-xxxxxxxxxx-xxxxx   1/1     Running   0          30s
#
# NAME                    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
# service/nginx-service   ClusterIP   10.43.xxx.xxx   <none>        80/TCP    30s
#
# NAME                         READY   UP-TO-DATE   AVAILABLE   AGE
# deployment.apps/nginx-test   2/2     2            2           30s
```

**Understanding the workload:**

1. **Deployment**: 
   - Manages ReplicaSet and Pods
   - Ensures 2 replicas are always running
   - Enables rolling updates and rollbacks

2. **Resource requests/limits**: 
   - **Requests**: Minimum resources guaranteed
   - **Limits**: Maximum resources allowed
   - Helps scheduler place pods appropriately

3. **Service**: 
   - Provides stable endpoint for pods
   - Load balances traffic across pod replicas
   - ClusterIP type makes it accessible only within cluster

Test the service:

```bash
# Get service details
kubectl get svc -n test-app

# Test from within the cluster
kubectl run curl-test --image=curlimages/curl:8.1.0 --rm -it --restart=Never -- curl http://nginx-service.test-app.svc.cluster.local

# Expected output:
# <!DOCTYPE html>
# <html>
# <head>
# <title>Welcome to nginx!</title>
# ...

# Check resource usage
kubectl top nodes
kubectl top pods -n test-app

# View pod logs
kubectl logs -n test-app -l app=nginx --tail=20

# Describe a pod to see events and configuration
kubectl describe pod -n test-app -l app=nginx | head -50
```

## Step 10: Access Application from Host

Since the service is ClusterIP, access it via port-forwarding or NodePort:

### Option A: Port Forward (Recommended for Dev)

```bash
# Forward local port 8080 to service port 80
kubectl port-forward -n test-app service/nginx-service 8080:80

# In another terminal or browser:
curl http://localhost:8080
# Or open http://localhost:8080 in your browser
```

**Why port-forward?**
- Quick and simple for development
- No network configuration needed
- Secure (goes through kubectl/API server)

### Option B: Change Service to NodePort

```bash
# Update service to NodePort
kubectl patch svc nginx-service -n test-app -p '{"spec":{"type":"NodePort"}}'

# Get the NodePort
NODE_PORT=$(kubectl get svc nginx-service -n test-app -o jsonpath='{.spec.ports[0].nodePort}')

# Access from host (replace with your node IP)
curl http://192.168.56.10:$NODE_PORT
```

**NodePort explanation:**
- Opens a port (30000-32767) on every node
- Forwards traffic to service
- Allows external access without ingress controller

## Step 11: Understanding RKE State Files

After deployment, RKE creates several files:

```bash
ls -la

# You'll see:
# cluster.yml          - Your cluster configuration
# cluster.rkestate     - Cluster state and certificates
# kube_config_cluster.yml - kubectl configuration
```

**File purposes:**

1. **cluster.yml**: 
   - Declarative cluster configuration
   - Edit this to make cluster changes
   - Version control this file

2. **cluster.rkestate**: 
   - Binary file containing cluster state
   - Contains certificates and keys
   - **CRITICAL**: Back this up! Required for cluster management
   - **NEVER commit to git** - contains sensitive data

3. **kube_config_cluster.yml**: 
   - kubectl configuration file
   - Contains cluster admin credentials
   - **NEVER commit to git** - contains admin certificates

**Backup important files:**

```bash
# Create backup directory
mkdir -p ~/rke-backups

# Backup configuration and state
cp cluster.yml ~/rke-backups/cluster.yml.$(date +%Y%m%d)
cp cluster.rkestate ~/rke-backups/cluster.rkestate.$(date +%Y%m%d)
cp kube_config_cluster.yml ~/rke-backups/kube_config.$(date +%Y%m%d)
```

## Step 12: Common Development Tasks

### View All Docker Containers on a Node

```bash
vagrant ssh rke-dev
docker ps

# You'll see containers for:
# - kube-apiserver
# - kube-controller-manager
# - kube-scheduler
# - etcd
# - kubelet
# - kube-proxy
# - canal (flannel + calico)
# - nginx-proxy
```

### View Container Logs

```bash
# Still SSH'd into the node
docker logs <container-id>

# For example, view API server logs:
docker logs $(docker ps | grep kube-apiserver | awk '{print $1}')
```

### Add Another Worker Node

Edit your Vagrantfile to add another worker, then:

```bash
# Start new VM
vagrant up rke-worker2

# Edit cluster.yml to add new node
cat >> cluster.yml <<'EOF'
  - address: 192.168.56.12
    user: vagrant
    role: [worker]
    ssh_key_path: <path-to-vagrant-key>
    hostname_override: rke-worker2
EOF

# Update cluster
./rke up

# Verify new node
kubectl get nodes
```

### Scale Deployments

```bash
# Scale nginx deployment
kubectl scale deployment nginx-test -n test-app --replicas=4

# Watch pods being created
kubectl get pods -n test-app -w

# Scale down
kubectl scale deployment nginx-test -n test-app --replicas=1
```

## Troubleshooting

### Issue: RKE Cannot Connect via SSH

**Symptom:**
```
FATA[0000] Failed to set up SSH tunneling for host [192.168.56.10]: Can't retrieve Docker Info
```

**Solution:**
```bash
# Verify VM is running
vagrant status

# Test SSH manually
vagrant ssh rke-dev

# If SSH works, check Docker
docker ps

# If Docker is not running
sudo systemctl start docker
sudo systemctl enable docker

# Exit and retry RKE
exit
./rke up
```

### Issue: Pods Stuck in Pending State

**Symptom:**
```bash
kubectl get pods -n test-app
# NAME                          READY   STATUS    RESTARTS   AGE
# nginx-test-xxxxxxxxxx-xxxxx   0/1     Pending   0          5m
```

**Solution:**
```bash
# Check pod events
kubectl describe pod <pod-name> -n test-app

# Common causes:
# 1. Insufficient resources
kubectl top nodes
# If node is full, reduce resource requests or add nodes

# 2. No nodes with matching labels
kubectl get nodes --show-labels
# Ensure pods don't have nodeSelector that no nodes match

# 3. Taints preventing scheduling
kubectl describe nodes | grep Taints
# Remove taints if needed:
kubectl taint nodes rke-dev node-role.kubernetes.io/master:NoSchedule-
```

### Issue: Cannot Pull Images

**Symptom:**
```bash
kubectl get pods -n test-app
# NAME                          READY   STATUS         RESTARTS   AGE
# nginx-test-xxxxxxxxxx-xxxxx   0/1     ImagePullBackOff   0       2m
```

**Solution:**
```bash
# Check pod events
kubectl describe pod <pod-name> -n test-app

# If rate limited by Docker Hub
# Solution 1: Wait (rate limit resets)
# Solution 2: Use Docker Hub authentication

# Create docker registry secret
kubectl create secret docker-registry dockerhub-secret \
  --docker-server=docker.io \
  --docker-username=<your-username> \
  --docker-password=<your-password> \
  --docker-email=<your-email> \
  -n test-app

# Update deployment to use secret
kubectl patch serviceaccount default -n test-app -p '{"imagePullSecrets":[{"name":"dockerhub-secret"}]}'

# Delete and recreate pods
kubectl delete pods -n test-app -l app=nginx
```

### Issue: Cluster Components Not Starting

**Symptom:**
```bash
kubectl get pods -n kube-system
# Many pods in CrashLoopBackOff or Error state
```

**Solution:**
```bash
# SSH into node
vagrant ssh rke-dev

# Check Docker logs for failing components
docker ps -a | grep -E "kube-apiserver|etcd|scheduler"
docker logs <container-id>

# Common issues:
# 1. Insufficient memory - increase VM RAM
# 2. Port conflicts - ensure no other services using 6443, 2379, 2380
# 3. Certificate issues - remove cluster and redeploy

# To completely reset:
exit
./rke remove
vagrant destroy -f
vagrant up
./rke up
```

### Issue: Networking Problems Between Pods

**Symptom:**
Pods cannot reach each other or services

**Solution:**
```bash
# Check CNI plugin status
kubectl get pods -n kube-system -l k8s-app=canal

# If canal pods are not running
kubectl describe pods -n kube-system -l k8s-app=canal

# Verify network configuration in cluster.yml
cat cluster.yml | grep -A 5 "network:"

# Ensure canal_iface matches your Vagrant private network interface
vagrant ssh rke-dev
ip addr show
# Look for interface with 192.168.56.x IP (probably eth1)

# If wrong interface, update cluster.yml and rerun
exit
nano cluster.yml  # Change canal_iface
./rke up
```

## Cluster Cleanup

### Suspend Cluster (Preserve State)

```bash
# Suspend VMs to resume later
vagrant suspend

# Resume later
vagrant resume

# Verify cluster is back
kubectl get nodes
```

### Completely Destroy Cluster

```bash
# Remove Kubernetes components
./rke remove

# Destroy VMs
vagrant destroy -f

# Clean up local files (optional)
rm -f cluster.rkestate kube_config_cluster.yml

# To rebuild from scratch:
vagrant up
./rke up
```

**When to suspend vs destroy:**
- **Suspend**: Working on something, will continue later (saves disk space)
- **Destroy**: Done testing, want to free all resources, or cluster is broken

## Next Steps

### Add Ingress Controller

```bash
# Update cluster.yml
sed -i 's/provider: none/provider: nginx/' cluster.yml

# Update cluster
./rke up

# Verify ingress controller
kubectl get pods -n ingress-nginx
```

### Add Persistent Storage

For development, use local path provisioner:

```bash
# Install local-path-provisioner
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.24/deploy/local-path-storage.yaml

# Set as default storage class
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Test with a PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: test-app
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
EOF

# Verify PVC is bound
kubectl get pvc -n test-app
```

### Install Helm

```bash
# Install Helm on host
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version

# Add popular chart repositories
helm repo add stable https://charts.helm.sh/stable
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Example: Install PostgreSQL
helm install my-postgres bitnami/postgresql -n test-app

# List releases
helm list -n test-app
```

### Monitoring with Prometheus

```bash
# Add prometheus-community repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create monitoring namespace
kubectl create namespace monitoring

# Install kube-prometheus-stack
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.resources.requests.memory=512Mi \
  --set grafana.adminPassword=admin

# Wait for pods
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=grafana -n monitoring --timeout=180s

# Access Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Open http://localhost:3000 (admin/admin)
```

## Performance Tips for Development

### Reduce Resource Usage

If your host machine is resource-constrained:

```bash
# Edit cluster.yml to reduce replicas
cat >> cluster.yml <<'EOF'
services:
  coredns:
    replicas: 1
EOF

# Update cluster
./rke up

# Disable metrics-server if not needed
kubectl delete deployment metrics-server -n kube-system
```

### Speed Up VM Creation

```bash
# Pre-download the Vagrant box
vagrant box add ubuntu/jammy64

# Use linked clones (faster VM creation)
# Add to Vagrantfile:
node.vm.provider "virtualbox" do |vb|
  vb.linked_clone = true
end
```

### Snapshot for Quick Recovery

```bash
# After successful cluster creation, take a snapshot
vagrant snapshot save ready-cluster

# Later, if cluster breaks, restore snapshot
vagrant snapshot restore ready-cluster

# List snapshots
vagrant snapshot list
```

## Summary

You now have a fully functional RKE development cluster! 

**What you've learned:**
1. How to use Vagrant to automate VM creation
2. How RKE deploys Kubernetes as Docker containers
3. How to configure and deploy an RKE cluster
4. How to verify cluster health and components
5. How to deploy and test applications
6. How to troubleshoot common issues
7. How to manage and clean up the cluster

**Key files to remember:**
- `Vagrantfile`: VM configuration
- `cluster.yml`: RKE cluster configuration (version controlled)
- `cluster.rkestate`: Cluster state (backup, never commit)
- `kube_config_cluster.yml`: kubectl access (never commit)

**For production deployment**, see [vagrant-prod.md](vagrant-prod.md), which covers:
- High-availability control plane (3+ nodes)
- Separate etcd cluster
- Production-grade networking
- Backup strategies
- Security hardening
- Load balancing

Continue exploring with [comparison.md](comparison.md) to understand when to use RKE vs other distributions.
