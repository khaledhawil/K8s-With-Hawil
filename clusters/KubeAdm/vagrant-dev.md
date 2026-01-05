# kubeadm Deployment with Vagrant - Development Environment

## Overview

This guide demonstrates deploying a Kubernetes cluster using kubeadm in Vagrant VMs. kubeadm is the official tool from the Kubernetes project for bootstrapping clusters, providing the most authentic Kubernetes experience and excellent preparation for CKA/CKAD/CKS certifications.

## What You'll Build

A standard Kubernetes cluster with:
- 1 control plane node
- 1-2 worker nodes
- Full Kubernetes experience
- Manual component installation (educational)
- Perfect for learning and certification prep

## Prerequisites

### Host System Requirements

**Minimum:**
- Ubuntu 20.04/22.04 (or any OS with Vagrant)
- 6GB RAM
- 4 CPU cores
- 30GB disk space
- Virtualization enabled in BIOS

**Recommended:**
- 8GB+ RAM
- 4+ CPU cores
- 50GB+ disk space

### Required Software

```bash
# Update system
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

# Install kubectl on host
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Verify installations
vboxmanage --version
vagrant --version
kubectl version --client
```

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Host Machine                           │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐ │
│  │      VirtualBox VM (control-plane)                  │ │
│  │                                                      │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │    Control Plane Components (Static Pods)    │  │ │
│  │  │    - kube-apiserver                          │  │ │
│  │  │    - kube-controller-manager                 │  │ │
│  │  │    - kube-scheduler                          │  │ │
│  │  │    - etcd                                    │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │    Node Components (Systemd Services)        │  │ │
│  │  │    - kubelet                                 │  │ │
│  │  │    - containerd                              │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │                                                      │ │
│  │  IP: 192.168.56.10 | RAM: 2GB | CPU: 2              │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐ │
│  │      VirtualBox VM (worker-1)                       │ │
│  │                                                      │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │    Node Components                           │  │ │
│  │  │    - kubelet                                 │  │ │
│  │  │    - containerd                              │  │ │
│  │  │    - kube-proxy (DaemonSet)                  │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │                                                      │ │
│  │  IP: 192.168.56.11 | RAM: 2GB | CPU: 2              │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌────────────────────────────────────────────────────── │
│  │   CNI Plugin: Calico (user-installed)                │
│  │   Container Runtime: containerd                      │
│  │   Pod Network CIDR: 192.168.0.0/16                   │
│  └──────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────┘
```

## Step 1: Create Project Directory

```bash
# Create project directory
mkdir -p ~/kubeadm-vagrant-dev
cd ~/kubeadm-vagrant-dev

# Create shared folder
mkdir -p shared
```

## Step 2: Create Provisioning Script

Create a script that will be used by all nodes:

```bash
cat > provision.sh <<'SCRIPT'
#!/bin/bash
set -e

echo "=== Updating system ==="
apt-get update
apt-get upgrade -y

echo "=== Installing dependencies ==="
apt-get install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg \
  lsb-release \
  software-properties-common \
  bash-completion \
  vim \
  git \
  htop

echo "=== Disabling swap (Kubernetes requirement) ==="
swapoff -a
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

echo "=== Loading kernel modules ==="
cat <<EOF | tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

echo "=== Setting sysctl parameters ==="
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sysctl --system

echo "=== Installing containerd ==="
# Add Docker's official GPG key
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  tee /etc/apt/sources.list.d/docker.list > /dev/null

apt-get update
apt-get install -y containerd.io

echo "=== Configuring containerd ==="
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml

# Enable SystemdCgroup
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

systemctl restart containerd
systemctl enable containerd

echo "=== Installing kubeadm, kubelet, kubectl ==="
# Add Kubernetes apt repository
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | tee /etc/apt/sources.list.d/kubernetes.list

apt-get update
apt-get install -y kubelet=1.28.5-1.1 kubeadm=1.28.5-1.1 kubectl=1.28.5-1.1

# Hold packages at current version
apt-mark hold kubelet kubeadm kubectl

echo "=== Enabling kubelet ==="
systemctl enable kubelet

echo "=== Setting up bash completion ==="
kubectl completion bash | tee /etc/bash_completion.d/kubectl > /dev/null
kubeadm completion bash | tee /etc/bash_completion.d/kubeadm > /dev/null

echo "=== Setting up crictl ==="
cat <<EOF | tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
EOF

echo "=== Provisioning complete ==="
SCRIPT

chmod +x provision.sh
```

**Understanding the provisioning script:**

1. **Swap disabled**: Kubernetes requires swap to be off
2. **Kernel modules**: overlay (container filesystem) and br_netfilter (bridge networking)
3. **Sysctl parameters**: Enable IP forwarding and bridge filtering
4. **containerd**: Container runtime (replaces Docker)
5. **SystemdCgroup**: Required for kubelet to work properly with containerd
6. **Package versions pinned**: Prevents accidental upgrades during apt update

## Step 3: Create Vagrantfile

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"
  
  # Control plane node
  config.vm.define "control-plane" do |control|
    control.vm.hostname = "control-plane"
    control.vm.network "private_network", ip: "192.168.56.10"
    
    control.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-control-plane"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    control.vm.provision "shell", path: "provision.sh"
    
    # Initialize control plane after provisioning
    control.vm.provision "shell", inline: <<-SHELL
      echo "=== Initializing Kubernetes control plane ==="
      
      # Initialize cluster
      kubeadm init \
        --apiserver-advertise-address=192.168.56.10 \
        --pod-network-cidr=192.168.0.0/16 \
        --node-name control-plane \
        --v=5
      
      # Set up kubeconfig for vagrant user
      mkdir -p /home/vagrant/.kube
      cp /etc/kubernetes/admin.conf /home/vagrant/.kube/config
      chown vagrant:vagrant /home/vagrant/.kube/config
      
      # Copy kubeconfig to shared folder for host access
      cp /etc/kubernetes/admin.conf /vagrant/shared/config
      sed -i 's/192.168.56.10:6443/192.168.56.10:6443/g' /vagrant/shared/config
      
      # Install Calico CNI
      echo "=== Installing Calico CNI ==="
      export KUBECONFIG=/etc/kubernetes/admin.conf
      kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/tigera-operator.yaml
      kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/custom-resources.yaml
      
      # Generate join command and save it
      kubeadm token create --print-join-command > /vagrant/shared/join-command.sh
      chmod +x /vagrant/shared/join-command.sh
      
      echo "=== Control plane ready ==="
      echo ""
      echo "Cluster Info:"
      kubectl get nodes
      echo ""
      echo "Join command saved to shared/join-command.sh"
    SHELL
  end
  
  # Worker node 1
  config.vm.define "worker-1" do |worker|
    worker.vm.hostname = "worker-1"
    worker.vm.network "private_network", ip: "192.168.56.11"
    
    worker.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-worker-1"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    worker.vm.provision "shell", path: "provision.sh"
    
    # Join cluster after provisioning
    worker.vm.provision "shell", inline: <<-SHELL
      echo "=== Joining Kubernetes cluster ==="
      
      # Wait for join command to be available
      until [ -f /vagrant/shared/join-command.sh ]; do
        echo "Waiting for join command from control plane..."
        sleep 5
      done
      
      # Execute join command
      bash /vagrant/shared/join-command.sh
      
      echo "=== Worker node joined cluster ==="
    SHELL
  end
end
EOF
```

**Understanding the Vagrantfile:**

1. **Control plane initialization**:
   - `--apiserver-advertise-address`: API server listens on private network IP
   - `--pod-network-cidr`: Pod network range (must match CNI plugin)
   - `--node-name`: Predictable node name

2. **Calico CNI**:
   - Uses operator-based installation
   - Supports Network Policies
   - Works with pod-network-cidr 192.168.0.0/16

3. **Join command**:
   - Generated on control plane
   - Shared via synced folder
   - Workers automatically execute it

## Step 4: Start the Cluster

```bash
# Start control plane first
vagrant up control-plane

# This takes 5-10 minutes:
# - Downloads Ubuntu box
# - Installs containerd, kubeadm, kubelet, kubectl
# - Initializes cluster with kubeadm
# - Installs Calico CNI
# - Generates join command
```

**Expected output (end):**
```
=== Control plane ready ===

Cluster Info:
NAME            STATUS   ROLES           AGE   VERSION
control-plane   Ready    control-plane   2m    v1.28.5

Join command saved to shared/join-command.sh
```

**Start worker node:**
```bash
# Start worker-1
vagrant up worker-1

# Takes 3-5 minutes:
# - Provisions node
# - Joins cluster using saved join command
```

## Step 5: Access Cluster from Host

```bash
# Copy kubeconfig
mkdir -p ~/.kube
cp shared/config ~/.kube/config

# Or use directly
export KUBECONFIG=$(pwd)/shared/config

# Verify access
kubectl get nodes

# Expected output:
# NAME            STATUS   ROLES           AGE   VERSION
# control-plane   Ready    control-plane   5m    v1.28.5
# worker-1        Ready    <none>          2m    v1.28.5

# Check system pods
kubectl get pods -n kube-system
```

**Understanding the components:**
```bash
$ kubectl get pods -n kube-system
NAME                                    READY   STATUS    RESTARTS   AGE
calico-kube-controllers-xxx             1/1     Running   0          5m
calico-node-xxx                         1/1     Running   0          5m
calico-node-yyy                         1/1     Running   0          2m
calico-typha-xxx                        1/1     Running   0          5m
coredns-xxx                             1/1     Running   0          5m
coredns-yyy                             1/1     Running   0          5m
etcd-control-plane                      1/1     Running   0          5m
kube-apiserver-control-plane            1/1     Running   0          5m
kube-controller-manager-control-plane   1/1     Running   0          5m
kube-proxy-xxx                          1/1     Running   0          5m
kube-proxy-yyy                          1/1     Running   0          2m
kube-scheduler-control-plane            1/1     Running   0          5m
tigera-operator-xxx                     1/1     Running   0          5m
```

**These are the complete Kubernetes components!**

## Step 6: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx with 2 replicas
kubectl create deployment nginx --image=nginx:1.25 -n demo --replicas=2

# Expose as service
kubectl expose deployment nginx --port=80 --type=NodePort -n demo

# Check deployment
kubectl get all -n demo

# Wait for pods
kubectl wait --for=condition=ready pod -l app=nginx -n demo --timeout=90s
```

## Step 7: Test the Application

```bash
# Get NodePort
NODE_PORT=$(kubectl get svc nginx -n demo -o jsonpath='{.spec.ports[0].nodePort}')

# Test from worker node
curl http://192.168.56.11:$NODE_PORT

# Or port-forward from host
kubectl port-forward -n demo svc/nginx 8080:80 &
curl http://localhost:8080

# Stop port-forward
kill %1
```

## Step 8: Explore kubeadm Features

### View Cluster Configuration

```bash
# SSH into control plane
vagrant ssh control-plane

# View kubeadm config
kubectl -n kube-system get configmap kubeadm-config -o yaml

# View kubelet config
kubectl -n kube-system get configmap kubelet-config -o yaml

# View static pod manifests
ls -la /etc/kubernetes/manifests/

# These YAML files define control plane pods:
cat /etc/kubernetes/manifests/kube-apiserver.yaml
cat /etc/kubernetes/manifests/kube-controller-manager.yaml
cat /etc/kubernetes/manifests/kube-scheduler.yaml
cat /etc/kubernetes/manifests/etcd.yaml

exit
```

### View Certificates

```bash
vagrant ssh control-plane

# List certificates
sudo kubeadm certs check-expiration

# View certificate details
sudo openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

exit
```

### Backup etcd

```bash
vagrant ssh control-plane

# Backup etcd
sudo ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup
sudo ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-backup.db

# Copy to shared folder
sudo cp /tmp/etcd-backup.db /vagrant/shared/

exit
```

## Step 9: Add Another Worker Node

Edit the Vagrantfile to add worker-2:

```ruby
# Add this block before the final 'end'
  config.vm.define "worker-2" do |worker|
    worker.vm.hostname = "worker-2"
    worker.vm.network "private_network", ip: "192.168.56.12"
    
    worker.vm.provider "virtualbox" do |vb|
      vb.name = "k8s-worker-2"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    worker.vm.provision "shell", path: "provision.sh"
    
    worker.vm.provision "shell", inline: <<-SHELL
      echo "=== Joining Kubernetes cluster ==="
      until [ -f /vagrant/shared/join-command.sh ]; do
        echo "Waiting for join command..."
        sleep 5
      done
      bash /vagrant/shared/join-command.sh
      echo "=== Worker node joined cluster ==="
    SHELL
  end
```

Start the new worker:
```bash
vagrant up worker-2

# Verify
kubectl get nodes
```

## Step 10: Test Pod Scheduling

```bash
# Scale nginx across nodes
kubectl scale deployment nginx -n demo --replicas=6

# Watch pod distribution
kubectl get pods -n demo -o wide

# You should see pods spread across worker-1 and worker-2

# Test node affinity
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: worker1-only
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: worker1-only
  template:
    metadata:
      labels:
        app: worker1-only
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/hostname
                operator: In
                values:
                - worker-1
      containers:
      - name: nginx
        image: nginx:alpine
EOF

# Verify pods only on worker-1
kubectl get pods -n demo -l app=worker1-only -o wide
```

## Common Operations

### Drain a Node

```bash
# Drain worker-1 for maintenance
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# Verify pods moved
kubectl get pods -n demo -o wide

# Uncordon when done
kubectl uncordon worker-1
```

### Upgrade Kubernetes Version

```bash
# SSH into control plane
vagrant ssh control-plane

# Check upgrade plan
sudo kubeadm upgrade plan

# Upgrade kubeadm first
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm=1.29.0-1.1
sudo apt-mark hold kubeadm

# Upgrade cluster
sudo kubeadm upgrade apply v1.29.0

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.29.0-1.1 kubectl=1.29.0-1.1
sudo apt-mark hold kubelet kubectl

# Restart kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet

exit

# Repeat for worker nodes...
```

## Troubleshooting

### Issue: Pods Stuck in Pending

```bash
# Check events
kubectl get events --all-namespaces --sort-by='.lastTimestamp'

# Check node conditions
kubectl describe node worker-1

# Common causes:
# 1. No CNI installed - Check: kubectl get pods -n kube-system
# 2. Resources exhausted - Check: kubectl top nodes
# 3. Taints on nodes - Check: kubectl describe node <name> | grep Taints
```

### Issue: Control Plane Pods Crashing

```bash
vagrant ssh control-plane

# Check kubelet logs
sudo journalctl -u kubelet -n 100

# Check container runtime
sudo crictl ps -a

# Check static pod logs
sudo crictl logs <container-id>

# Restart kubelet
sudo systemctl restart kubelet

exit
```

### Issue: Worker Can't Join Cluster

```bash
vagrant ssh worker-1

# Check kubelet logs
sudo journalctl -u kubelet -n 100

# Verify connectivity to API server
curl -k https://192.168.56.10:6443/version

# Check join token validity (tokens expire after 24h)
# On control plane:
vagrant ssh control-plane
kubeadm token list

# Create new token if needed
kubeadm token create --print-join-command > /vagrant/shared/join-command.sh
exit

# On worker, re-run join
vagrant ssh worker-1
sudo bash /vagrant/shared/join-command.sh
exit
```

### Issue: DNS Not Working

```bash
# Test DNS
kubectl run test-dns --image=busybox --rm -it --restart=Never -- nslookup kubernetes.default

# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns

# Restart CoreDNS
kubectl rollout restart deployment/coredns -n kube-system
```

## Daily Workflow

### Start Your Day

```bash
cd ~/kubeadm-vagrant-dev

# Start VMs
vagrant up

# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/config

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

### Development Work

```bash
# Deploy application
kubectl apply -f app.yaml

# Check status
kubectl get pods -n demo -w

# View logs
kubectl logs -f deployment/myapp -n demo

# Debug issues
kubectl describe pod <pod-name> -n demo
kubectl exec -it <pod-name> -n demo -- sh
```

### End of Day

```bash
# Option 1: Keep running

# Option 2: Suspend
vagrant suspend

# Option 3: Halt
vagrant halt

# Option 4: Destroy
vagrant destroy -f
```

## Cleanup

### Remove Test Resources

```bash
kubectl delete namespace demo
```

### Destroy Cluster

```bash
vagrant destroy -f

# Remove shared files
rm -rf shared/
```

## Summary

You now have:
- ✅ Full Kubernetes cluster with kubeadm
- ✅ Multi-node setup (1 control plane + workers)
- ✅ Calico CNI with Network Policy support
- ✅ Complete control plane components
- ✅ Perfect for learning Kubernetes internals
- ✅ Excellent CKA/CKAD/CKS exam preparation
- ✅ Maximum customization capabilities

This setup provides the most authentic Kubernetes experience!

## Next Steps

1. **Study for certifications**: Perfect CKA/CKS prep environment
2. **Explore kubeadm**: Learn cluster administration
3. **Try different CNIs**: Install Flannel, Weave, Cilium
4. **Practice troubleshooting**: Break and fix things
5. **Test upgrades**: Practice cluster upgrades

## Additional Resources

- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [CKA Certification](https://www.cncf.io/certification/cka/)
- [CKS Certification](https://www.cncf.io/certification/cks/)
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
