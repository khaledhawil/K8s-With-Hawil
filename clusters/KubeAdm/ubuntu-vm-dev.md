# KubeAdm Deployment on Ubuntu VM - Development Environment

## Overview

This guide demonstrates deploying a Kubernetes cluster using kubeadm directly on Ubuntu VMs, cloud instances, or bare metal servers. This is the official Kubernetes deployment method and provides the most authentic learning experience for CKA/CKS certification preparation.

## What You'll Build

A standard Kubernetes cluster with:
- Full control over every component
- Industry-standard architecture
- 1 control plane + optional workers
- Choice of CNI plugins
- Perfect for CKA/CKS exam prep
- Production-like setup

## Prerequisites

### Hardware Requirements

**Minimum (Single Control Plane):**
- 2 CPU cores
- 2GB RAM (4GB recommended)
- 20GB disk space
- Ubuntu 20.04/22.04 LTS

**Recommended:**
- 4+ CPU cores
- 4GB+ RAM
- 30GB+ disk space
- Ubuntu 22.04 LTS

**Multi-Node Cluster:**
- Control Plane: 2 CPU, 4GB RAM, 30GB disk
- Workers: 2 CPU, 2GB RAM, 20GB disk each

### Network Requirements

**Control Plane:**
- Port 6443: Kubernetes API server
- Port 2379-2380: etcd server client API
- Port 10250: Kubelet API
- Port 10259: kube-scheduler
- Port 10257: kube-controller-manager

**Worker Nodes:**
- Port 10250: Kubelet API
- Port 30000-32767: NodePort Services

**All Nodes:**
- Port 179: Calico BGP (if using Calico)
- Port 4789: Flannel VXLAN (if using Flannel)

### Supported Platforms

- AWS EC2 instances
- Azure VMs
- Google Cloud Compute Engine
- DigitalOcean Droplets
- Physical servers
- Any Ubuntu 20.04/22.04 VM

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│              Control Plane Node (Ubuntu VM)                   │
│                                                                │
│  Static Pods (in /etc/kubernetes/manifests/):                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  kube-apiserver                                        │  │
│  │  - REST API endpoint                                   │  │
│  │  - Authentication & Authorization                      │  │
│  │  - Port: 6443                                          │  │
│  │  - Pod: kube-apiserver-HOSTNAME                        │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  etcd                                                  │  │
│  │  - Distributed key-value store                         │  │
│  │  - Stores all cluster data                             │  │
│  │  - Port: 2379-2380                                     │  │
│  │  - Pod: etcd-HOSTNAME                                  │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  kube-controller-manager                               │  │
│  │  - Node controller, Replication controller, etc.       │  │
│  │  - Pod: kube-controller-manager-HOSTNAME               │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  kube-scheduler                                        │  │
│  │  - Schedules pods to nodes                             │  │
│  │  - Pod: kube-scheduler-HOSTNAME                        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                                │
│  Systemd Services:                                            │
│  - kubelet.service (manages static pods)                      │
│  - containerd.service (container runtime)                     │
│                                                                │
│  CNI Plugin: Calico / Flannel / Weave (your choice)          │
│  /etc/cni/net.d/ & /opt/cni/bin/                             │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│              Worker Node (Ubuntu VM) - Optional               │
│                                                                │
│  Systemd Services:                                            │
│  - kubelet.service (runs pods)                                │
│  - containerd.service (container runtime)                     │
│                                                                │
│  DaemonSet Pods:                                              │
│  - kube-proxy (network rules)                                 │
│  - calico-node (CNI)                                          │
│                                                                │
│  Application Pods (scheduled by control plane)                │
└──────────────────────────────────────────────────────────────┘
```

## Step 1: Prepare System

### Update and Install Prerequisites

```bash
# Update system
sudo apt update
sudo apt upgrade -y

# Install required packages
sudo apt install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg \
  lsb-release \
  vim \
  htop \
  net-tools

# Verify system
uname -r  # Kernel version
free -h   # Memory
df -h     # Disk space
```

### Disable Swap

Kubernetes requires swap to be disabled:

```bash
# Check current swap
sudo swapon --show
free -h

# Disable swap temporarily
sudo swapoff -a

# Disable swap permanently
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Verify
free -h
sudo swapon --show  # Should show nothing
```

### Configure Kernel Modules

```bash
# Load required kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Verify modules loaded
lsmod | grep br_netfilter
lsmod | grep overlay
```

### Configure Sysctl Parameters

```bash
# Setup required sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system

# Verify
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.ipv4.ip_forward
```

### Configure Firewall

```bash
# Check UFW status
sudo ufw status

# If active, allow required ports for control plane
sudo ufw allow 6443/tcp comment 'Kubernetes API server'
sudo ufw allow 2379:2380/tcp comment 'etcd server client API'
sudo ufw allow 10250/tcp comment 'Kubelet API'
sudo ufw allow 10259/tcp comment 'kube-scheduler'
sudo ufw allow 10257/tcp comment 'kube-controller-manager'

# For worker nodes, allow:
# sudo ufw allow 10250/tcp
# sudo ufw allow 30000:32767/tcp comment 'NodePort Services'

# Reload
sudo ufw reload

# Or disable for testing
# sudo ufw disable
```

## Step 2: Install Container Runtime (containerd)

### Add Docker Repository

```bash
# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

### Install containerd

```bash
# Update package index
sudo apt update

# Install containerd
sudo apt install -y containerd.io

# Verify installation
containerd --version
sudo systemctl status containerd
```

### Configure containerd for Kubernetes

```bash
# Generate default configuration
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml

# Enable SystemdCgroup (required for Kubernetes)
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd

# Verify
sudo systemctl status containerd
```

### Configure crictl (Optional but Recommended)

```bash
# Create crictl configuration
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
EOF

# Test crictl (after k8s installation)
# sudo crictl ps
# sudo crictl images
```

## Step 3: Install Kubernetes Packages

### Add Kubernetes Repository

```bash
# Add Kubernetes GPG key
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add Kubernetes apt repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Update package index
sudo apt update
```

### Install kubelet, kubeadm, and kubectl

```bash
# Install specific versions (recommended for production)
sudo apt install -y kubelet=1.29.0-1.1 kubeadm=1.29.0-1.1 kubectl=1.29.0-1.1

# Or install latest
# sudo apt install -y kubelet kubeadm kubectl

# Hold packages at current version (prevent accidental upgrades)
sudo apt-mark hold kubelet kubeadm kubectl

# Verify installation
kubelet --version
kubeadm version
kubectl version --client

# Enable kubelet service (it will start after kubeadm init)
sudo systemctl enable kubelet
```

## Step 4: Initialize Control Plane

### Create kubeadm Configuration File

```bash
# Get your server's IP
MY_IP=$(hostname -I | awk '{print $1}')
echo "Server IP: $MY_IP"

# Create kubeadm config
cat <<EOF | sudo tee /tmp/kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.0
controlPlaneEndpoint: "${MY_IP}:6443"
networking:
  podSubnet: 192.168.0.0/16  # Calico default, change if using different CNI
  serviceSubnet: 10.96.0.0/12
apiServer:
  certSANs:
  - "${MY_IP}"
  - "$(hostname)"
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
nodeRegistration:
  criSocket: unix:///run/containerd/containerd.sock
  name: $(hostname)
  kubeletExtraArgs:
    cgroup-driver: systemd
EOF
```

### Initialize Cluster

```bash
# Initialize control plane
sudo kubeadm init --config /tmp/kubeadm-config.yaml --upload-certs

# This takes 2-3 minutes
# Watch for success message and join command!
```

**Expected output (end):**
```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 10.x.x.x:6443 --token xxxxx \
    --discovery-token-ca-cert-hash sha256:xxxxx
```

**IMPORTANT:** Save the `kubeadm join` command! You'll need it to add worker nodes.

### Configure kubectl for Current User

```bash
# Setup kubeconfig for current user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Setup bash completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc

# Verify access
kubectl get nodes

# Should show control plane node (NotReady - CNI not installed yet)
# NAME       STATUS     ROLES           AGE   VERSION
# hostname   NotReady   control-plane   1m    v1.29.0
```

## Step 5: Install CNI Plugin

Choose one CNI plugin (Calico recommended):

### Option A: Calico (Recommended)

```bash
# Install Calico operator and CRDs
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml

# Install Calico custom resources
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/custom-resources.yaml

# Watch Calico pods come up
kubectl get pods -n calico-system -w

# Wait for all pods to be Running (takes 1-2 minutes)
```

### Option B: Flannel

```bash
# Install Flannel
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml

# Watch pods
kubectl get pods -n kube-flannel -w
```

### Option C: Weave Net

```bash
# Install Weave
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml

# Watch pods
kubectl get pods -n kube-system -l name=weave-net -w
```

### Verify CNI Installation

```bash
# Check node status (should now be Ready)
kubectl get nodes

# Expected:
# NAME       STATUS   ROLES           AGE   VERSION
# hostname   Ready    control-plane   3m    v1.29.0

# Check CNI pods
kubectl get pods -A

# Verify CNI config
ls -la /etc/cni/net.d/
```

## Step 6: Remove Control Plane Taint (Single-Node Setup)

If running single-node (control plane also runs workloads):

```bash
# Remove NoSchedule taint from control plane
kubectl taint nodes --all node-role.kubernetes.io/control-plane-

# Verify
kubectl describe node | grep Taints
# Should show: Taints: <none>

# Now pods can be scheduled on control plane
```

## Step 7: Verify Cluster

```bash
# Check nodes
kubectl get nodes -o wide

# Check all pods
kubectl get pods -A

# Expected system pods:
# - kube-system: coredns, kube-proxy
# - calico-system: calico-node, calico-kube-controllers (if using Calico)

# Check component status
kubectl get --raw='/readyz?verbose'

# Check cluster info
kubectl cluster-info

# View static pod manifests
sudo ls -la /etc/kubernetes/manifests/
```

## Step 8: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine --replicas=2 -n demo

# Expose service
kubectl expose deployment nginx --port=80 --type=NodePort -n demo

# Wait for ready
kubectl wait --for=condition=available deployment/nginx -n demo --timeout=60s

# Check deployment
kubectl get all -n demo

# Get NodePort
NODE_PORT=$(kubectl get svc nginx -n demo -o jsonpath='{.spec.ports[0].nodePort}')
MY_IP=$(hostname -I | awk '{print $1}')

echo "Access nginx at: http://${MY_IP}:${NODE_PORT}"

# Test
curl http://${MY_IP}:${NODE_PORT}
```

## Step 9: Add Worker Nodes (Optional)

### Prepare Worker Node

On the worker node, complete Steps 1-3 (system prep, containerd, k8s packages).

### Join Worker to Cluster

On the worker node:

```bash
# Use the join command from kubeadm init output
sudo kubeadm join 10.x.x.x:6443 --token xxxxx \
    --discovery-token-ca-cert-hash sha256:xxxxx

# Takes 1-2 minutes
```

**If you lost the join command:**

On control plane:

```bash
# Generate new token and print join command
kubeadm token create --print-join-command

# Use the output on worker nodes
```

### Verify Worker Joined

On control plane:

```bash
# Check nodes
kubectl get nodes

# Should show control plane + workers:
# NAME         STATUS   ROLES           AGE   VERSION
# control-1    Ready    control-plane   10m   v1.29.0
# worker-1     Ready    <none>          2m    v1.29.0

# Check pods distributed across nodes
kubectl get pods -A -o wide
```

## Step 10: Install Storage Provisioner

### Install Local Path Provisioner (Rancher)

```bash
# Install local-path-provisioner
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.26/deploy/local-path-storage.yaml

# Wait for ready
kubectl wait --for=condition=available deployment/local-path-provisioner -n local-path-storage --timeout=60s

# Check storage class
kubectl get storageclass

# Set as default
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'

# Verify
kubectl get sc
```

### Test Persistent Storage

```bash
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
    command: ["sh", "-c", "echo 'Kubernetes Storage' > /data/test.txt && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: test-pvc
EOF

# Verify
kubectl wait --for=condition=ready pod/storage-test -n demo --timeout=60s
kubectl exec storage-test -n demo -- cat /data/test.txt

# Check PVC
kubectl get pvc -n demo
```

## Step 11: Install Metrics Server

```bash
# Install metrics server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch for non-production use (allows insecure TLS)
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'

# Wait for ready
kubectl wait --for=condition=available deployment/metrics-server -n kube-system --timeout=120s

# Test (wait 30-60s for metrics collection)
sleep 30
kubectl top nodes
kubectl top pods -A
```

## Common Operations

### View Cluster Certificates

```bash
# Check certificate expiration
sudo kubeadm certs check-expiration

# Renew certificates
sudo kubeadm certs renew all

# Restart control plane after renewal
sudo systemctl restart kubelet
```

### View etcd Status

```bash
# Check etcd pod
kubectl get pods -n kube-system -l component=etcd

# Access etcd (from control plane)
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  member list

# Check etcd health
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health
```

### Backup etcd

```bash
# Create backup
sudo ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup
sudo ETCDCTL_API=3 etcdctl snapshot status /tmp/etcd-backup.db --write-out=table

# Copy to safe location
cp /tmp/etcd-backup.db ~/backups/
```

### Upgrade Cluster

```bash
# On control plane:

# Check current version
kubectl version

# Check upgrade plan
sudo kubeadm upgrade plan

# Upgrade kubeadm
sudo apt-mark unhold kubeadm
sudo apt update
sudo apt install -y kubeadm=1.29.1-1.1
sudo apt-mark hold kubeadm

# Verify
kubeadm version

# Apply upgrade
sudo kubeadm upgrade apply v1.29.1

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt install -y kubelet=1.29.1-1.1 kubectl=1.29.1-1.1
sudo apt-mark hold kubelet kubectl

# Restart kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# Verify
kubectl get nodes

# Repeat on workers (use: kubeadm upgrade node)
```

### Drain and Uncordon Nodes

```bash
# Drain node (for maintenance)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# Perform maintenance...

# Uncordon node
kubectl uncordon worker-1

# Verify
kubectl get nodes
```

## Troubleshooting

### Issue: kubeadm init Fails

```bash
# Reset kubeadm
sudo kubeadm reset

# Clean up
sudo rm -rf /etc/cni/net.d
sudo rm -rf $HOME/.kube/config

# Check prerequisites
# - Swap disabled
# - Ports available
# - Containerd running

# Try again
sudo kubeadm init --config /tmp/kubeadm-config.yaml
```

### Issue: Node NotReady

```bash
# Check node
kubectl describe node NODE_NAME

# Check kubelet
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100

# Check CNI
kubectl get pods -A | grep -E 'calico|flannel|weave'

# Restart kubelet
sudo systemctl restart kubelet
```

### Issue: Pods Stuck in Pending

```bash
# Describe pod
kubectl describe pod POD_NAME -n NAMESPACE

# Common causes:
# 1. Control plane taint (see Step 6)
# 2. Insufficient resources
# 3. CNI not ready

# Check events
kubectl get events -A --sort-by='.lastTimestamp'
```

### Issue: Cannot Access API Server

```bash
# Check API server pod
kubectl get pods -n kube-system | grep apiserver

# Check API server logs
kubectl logs -n kube-system kube-apiserver-$(hostname)

# Check certificate
sudo kubeadm certs check-expiration

# Verify kubeconfig
cat ~/.kube/config | grep server:
```

## Cleanup

### Remove Test Resources

```bash
kubectl delete namespace demo
```

### Reset Entire Cluster

```bash
# On all nodes:
sudo kubeadm reset -f

# Clean up
sudo rm -rf /etc/cni/net.d
sudo rm -rf $HOME/.kube/config
sudo iptables -F && sudo iptables -t nat -F && sudo iptables -t mangle -F && sudo iptables -X

# Uninstall packages (optional)
sudo apt-mark unhold kubelet kubeadm kubectl
sudo apt remove -y kubelet kubeadm kubectl containerd.io
sudo apt autoremove -y
```

## Summary

You now have:
- ✅ Full Kubernetes cluster with kubeadm
- ✅ Official Kubernetes architecture
- ✅ Complete control over components
- ✅ Production-like setup
- ✅ Perfect for CKA/CKS certification
- ✅ Multi-node capable
- ✅ Deep understanding of Kubernetes internals

kubeadm on Ubuntu = Official Kubernetes + Full Control!

## Next Steps

1. **Practice kubeadm commands**: Master cluster operations
2. **Explore components**: Understand each piece deeply
3. **Try HA setup**: Multi-control-plane cluster
4. **Prepare for CKA/CKS**: Best learning environment
5. **Deploy complex apps**: Test real workloads

## Additional Resources

- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [CKA Certification](https://www.cncf.io/certification/cka/)
- [CKS Certification](https://www.cncf.io/certification/cks/)
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
- [Calico Documentation](https://docs.tigera.io/calico/latest/about/)
