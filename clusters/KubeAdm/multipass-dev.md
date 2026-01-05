# KubeAdm Deployment with Multipass - Development Environment

## Overview

This guide demonstrates deploying a Kubernetes cluster using kubeadm with Multipass. This combines the official Kubernetes deployment tool with Multipass's speed and cloud-init automation for a rapid yet educational setup.

## What You'll Build

A standard Kubernetes cluster with:
- 1 control plane node
- 1-2 worker nodes (optional)
- Complete control over components
- Cloud-init automation
- Perfect for CKA/CKS certification prep
- Ready in 3-5 minutes

## Prerequisites

### Host System Requirements

**Minimum:**
- Ubuntu 20.04/22.04, macOS, or Windows
- 4GB RAM
- 2 CPU cores
- 20GB disk space

**Recommended:**
- 6GB+ RAM
- 4+ CPU cores
- 30GB+ disk space

### Install Required Software

#### Ubuntu/Debian

```bash
# Install Multipass
sudo snap install multipass

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Verify
multipass version
kubectl version --client
```

#### macOS

```bash
brew install multipass kubectl
multipass version
kubectl version --client
```

#### Windows (PowerShell)

```powershell
# Install via: https://multipass.run/download/windows
# Or: choco install multipass kubernetes-cli
multipass version
kubectl version --client
```

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       Host Machine                            │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │     Multipass VM (k8s-control)                         │  │
│  │                                                         │  │
│  │  Control Plane Components:                             │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │  kube-apiserver (static pod)                    │   │  │
│  │  │  - REST API server                              │   │  │
│  │  │  - Authentication/Authorization                 │   │  │
│  │  │  - Port: 6443                                   │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │  etcd (static pod)                              │   │  │
│  │  │  - Key-value store for cluster state           │   │  │
│  │  │  - Persistent data                              │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │  kube-controller-manager (static pod)           │   │  │
│  │  │  - Node controller                              │   │  │
│  │  │  - Replication controller                       │   │  │
│  │  │  - Endpoints controller                         │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │  ┌─────────────────────────────────────────────────┐   │  │
│  │  │  kube-scheduler (static pod)                    │   │  │
│  │  │  - Pod scheduling decisions                     │   │  │
│  │  │  - Resource allocation                          │   │  │
│  │  └─────────────────────────────────────────────────┘   │  │
│  │                                                         │  │
│  │  Node Components:                                      │  │
│  │  - kubelet (systemd service)                           │  │
│  │  - containerd (CRI)                                    │  │
│  │  - Calico CNI                                          │  │
│  │                                                         │  │
│  │  IP: Dynamic | RAM: 2GB | CPU: 2                       │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │     Multipass VM (k8s-worker1) - Optional              │  │
│  │                                                         │  │
│  │  Node Components:                                      │  │
│  │  - kubelet (systemd service)                           │  │
│  │  - containerd (CRI)                                    │  │
│  │  - kube-proxy (DaemonSet pod)                          │  │
│  │  - Calico CNI                                          │  │
│  │                                                         │  │
│  │  IP: Dynamic | RAM: 2GB | CPU: 2                       │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

## Step 1: Create Cloud-Init for Control Plane

```bash
# Create working directory
mkdir -p ~/kubeadm-multipass-dev
cd ~/kubeadm-multipass-dev

# Create control plane cloud-init
cat > cloud-init-control.yaml <<'EOF'
#cloud-config

# Kubernetes Control Plane with kubeadm
# This sets up a complete control plane automatically

hostname: k8s-control

package_update: true
package_upgrade: true

packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
  - vim
  - htop

write_files:
  - path: /etc/modules-load.d/k8s.conf
    content: |
      overlay
      br_netfilter

  - path: /etc/sysctl.d/k8s.conf
    content: |
      net.bridge.bridge-nf-call-iptables  = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward                 = 1

  - path: /etc/crictl.yaml
    content: |
      runtime-endpoint: unix:///run/containerd/containerd.sock
      image-endpoint: unix:///run/containerd/containerd.sock
      timeout: 10

  - path: /tmp/kubeadm-config.yaml
    content: |
      apiVersion: kubeadm.k8s.io/v1beta3
      kind: ClusterConfiguration
      kubernetesVersion: stable
      networking:
        podSubnet: 192.168.0.0/16
      ---
      apiVersion: kubeadm.k8s.io/v1beta3
      kind: InitConfiguration
      nodeRegistration:
        criSocket: unix:///run/containerd/containerd.sock

runcmd:
  # Load kernel modules
  - modprobe overlay
  - modprobe br_netfilter
  - sysctl --system

  # Install containerd
  - echo "=== Installing containerd ==="
  - mkdir -p /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  - echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list
  - apt-get update
  - apt-get install -y containerd.io
  
  # Configure containerd for Kubernetes
  - mkdir -p /etc/containerd
  - containerd config default | tee /etc/containerd/config.toml
  - sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
  - systemctl restart containerd
  - systemctl enable containerd

  # Install Kubernetes packages
  - echo "=== Installing Kubernetes packages ==="
  - curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | tee /etc/apt/sources.list.d/kubernetes.list
  - apt-get update
  - apt-get install -y kubelet kubeadm kubectl
  - apt-mark hold kubelet kubeadm kubectl

  # Initialize cluster
  - echo "=== Initializing Kubernetes cluster ==="
  - kubeadm init --config /tmp/kubeadm-config.yaml --upload-certs

  # Setup kubeconfig for ubuntu user
  - mkdir -p /home/ubuntu/.kube
  - cp /etc/kubernetes/admin.conf /home/ubuntu/.kube/config
  - chown -R ubuntu:ubuntu /home/ubuntu/.kube

  # Install Calico CNI
  - echo "=== Installing Calico CNI ==="
  - sudo -u ubuntu kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml

  # Setup bash completion
  - echo 'source <(kubectl completion bash)' >> /home/ubuntu/.bashrc
  - echo 'alias k=kubectl' >> /home/ubuntu/.bashrc
  - echo 'complete -F __start_kubectl k' >> /home/ubuntu/.bashrc

  # Generate join command
  - kubeadm token create --print-join-command > /home/ubuntu/join-command.sh
  - chmod +x /home/ubuntu/join-command.sh

  # Wait for node to be ready
  - echo "=== Waiting for node to be ready ==="
  - sudo -u ubuntu kubectl wait --for=condition=ready node/k8s-control --timeout=300s

  # Display cluster info
  - echo "=== Cluster ready ==="
  - sudo -u ubuntu kubectl get nodes
  - sudo -u ubuntu kubectl get pods -A

final_message: |
  Kubernetes control plane is ready!
  Join command: /home/ubuntu/join-command.sh
  Access: multipass shell k8s-control
  Time: $UPTIME seconds
EOF
```

**Understanding the cloud-init script:**

1. **Kernel modules**: overlay and br_netfilter for container networking
2. **Sysctl settings**: Enable IP forwarding and bridge netfilter
3. **Containerd setup**: Install and configure with systemd cgroup driver
4. **kubeadm config**: Specifies pod network CIDR (192.168.0.0/16 for Calico)
5. **kubeadm init**: Initializes control plane with all components
6. **Calico**: Popular CNI for network policies and routing
7. **Join command**: Generated automatically for worker nodes

## Step 2: Launch Control Plane

```bash
# Launch control plane VM
multipass launch 22.04 \
  --name k8s-control \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-control.yaml

# Takes 3-5 minutes:
# - VM creation: ~30s
# - Package installation: ~60s
# - Containerd setup: ~30s
# - kubeadm init: ~90s
# - Calico deployment: ~60s
```

**Monitor progress:**

```bash
# Follow cloud-init logs
multipass exec k8s-control -- tail -f /var/log/cloud-init-output.log

# Watch for "Cluster ready" message
```

**Expected final output:**
```
=== Cluster ready ===
NAME          STATUS   ROLES           AGE   VERSION
k8s-control   Ready    control-plane   2m    v1.29.0

NAMESPACE     NAME                                  READY   STATUS    RESTARTS   AGE
kube-system   calico-kube-controllers-xxxxx         1/1     Running   0          2m
kube-system   calico-node-xxxxx                     1/1     Running   0          2m
kube-system   coredns-xxxxx                         1/1     Running   0          2m
kube-system   coredns-xxxxx                         1/1     Running   0          2m
kube-system   etcd-k8s-control                      1/1     Running   0          2m
kube-system   kube-apiserver-k8s-control            1/1     Running   0          2m
kube-system   kube-controller-manager-k8s-control   1/1     Running   0          2m
kube-system   kube-proxy-xxxxx                      1/1     Running   0          2m
kube-system   kube-scheduler-k8s-control            1/1     Running   0          2m
```

## Step 3: Access Cluster from Host

```bash
# Get control plane IP
CONTROL_IP=$(multipass info k8s-control | grep IPv4 | awk '{print $2}')
echo "Control Plane IP: $CONTROL_IP"

# Copy kubeconfig
multipass exec k8s-control -- sudo cat /etc/kubernetes/admin.conf > ~/.kube/multipass-k8s-config

# Update server address
sed -i.bak "s/https:\/\/.*:6443/https:\/\/$CONTROL_IP:6443/" ~/.kube/multipass-k8s-config

# Set KUBECONFIG
export KUBECONFIG=~/.kube/multipass-k8s-config

# Verify access
kubectl get nodes

# Should show:
# NAME          STATUS   ROLES           AGE   VERSION
# k8s-control   Ready    control-plane   4m    v1.29.0

# Check all pods
kubectl get pods -A
```

## Step 4: Add Worker Node (Optional)

### Create Worker Cloud-Init

First, get the join command:

```bash
# Get join command from control plane
JOIN_CMD=$(multipass exec k8s-control -- cat /home/ubuntu/join-command.sh)
echo "Join command:"
echo "$JOIN_CMD"

# Should look like:
# kubeadm join 10.x.x.x:6443 --token xxxxx --discovery-token-ca-cert-hash sha256:xxxxx
```

Create worker cloud-init:

```bash
cat > cloud-init-worker.yaml <<EOF
#cloud-config

hostname: k8s-worker1

package_update: true

packages:
  - apt-transport-https
  - ca-certificates
  - curl

write_files:
  - path: /etc/modules-load.d/k8s.conf
    content: |
      overlay
      br_netfilter

  - path: /etc/sysctl.d/k8s.conf
    content: |
      net.bridge.bridge-nf-call-iptables  = 1
      net.bridge.bridge-nf-call-ip6tables = 1
      net.ipv4.ip_forward                 = 1

  - path: /etc/crictl.yaml
    content: |
      runtime-endpoint: unix:///run/containerd/containerd.sock
      image-endpoint: unix:///run/containerd/containerd.sock

runcmd:
  # Load kernel modules
  - modprobe overlay
  - modprobe br_netfilter
  - sysctl --system

  # Install containerd
  - echo "=== Installing containerd ==="
  - mkdir -p /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  - echo "deb [arch=\$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \$(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list
  - apt-get update
  - apt-get install -y containerd.io
  
  # Configure containerd
  - mkdir -p /etc/containerd
  - containerd config default | tee /etc/containerd/config.toml
  - sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
  - systemctl restart containerd
  - systemctl enable containerd

  # Install Kubernetes packages
  - echo "=== Installing Kubernetes packages ==="
  - curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | tee /etc/apt/sources.list.d/kubernetes.list
  - apt-get update
  - apt-get install -y kubelet kubeadm kubectl
  - apt-mark hold kubelet kubeadm kubectl

  # Join cluster
  - echo "=== Joining cluster ==="
  - ${JOIN_CMD}
  - echo "=== Worker joined cluster ==="

final_message: "Worker node joined the cluster!"
EOF
```

### Launch Worker

```bash
# Launch worker VM
multipass launch 22.04 \
  --name k8s-worker1 \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-worker.yaml

# Takes 2-3 minutes

# Verify from host
export KUBECONFIG=~/.kube/multipass-k8s-config
kubectl get nodes

# Should show both nodes:
# NAME          STATUS   ROLES           AGE   VERSION
# k8s-control   Ready    control-plane   8m    v1.29.0
# k8s-worker1   Ready    <none>          2m    v1.29.0
```

## Step 5: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine --replicas=3 -n demo

# Expose service
kubectl expose deployment nginx --port=80 --type=NodePort -n demo

# Wait for ready
kubectl wait --for=condition=available deployment/nginx -n demo --timeout=60s

# Check deployment
kubectl get all -n demo

# Get NodePort
NODE_PORT=$(kubectl get svc nginx -n demo -o jsonpath='{.spec.ports[0].nodePort}')
echo "NodePort: $NODE_PORT"

# Test service
curl http://$CONTROL_IP:$NODE_PORT
```

## Step 6: Test Persistent Storage

Deploy local-path-provisioner (Rancher's simple storage solution):

```bash
# Install local-path provisioner
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.26/deploy/local-path-storage.yaml

# Wait for provisioner
kubectl wait --for=condition=ready pod -l app=local-path-provisioner -n local-path-storage --timeout=60s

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

# Check PVC (should be Bound)
kubectl get pvc -n demo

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
```

## Step 7: Install Metrics Server

```bash
# Install metrics server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Patch for Multipass (disable TLS verification for testing)
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[
  {
    "op": "add",
    "path": "/spec/template/spec/containers/0/args/-",
    "value": "--kubelet-insecure-tls"
  }
]'

# Wait for metrics server
kubectl wait --for=condition=available deployment/metrics-server -n kube-system --timeout=60s

# Test metrics
sleep 30
kubectl top nodes
kubectl top pods -A
```

## Quick Setup Script

Create an automated setup script:

```bash
cat > setup-kubeadm-multipass.sh <<'EOF'
#!/bin/bash
set -e

CONTROL_NAME="${1:-k8s-control}"
WORKER_COUNT="${2:-0}"

echo "=== Creating Kubernetes Cluster with kubeadm ==="
echo "Control Plane: $CONTROL_NAME"
echo "Workers: $WORKER_COUNT"

# Launch control plane
echo "=== Launching control plane ==="
multipass launch 22.04 \
  --name "$CONTROL_NAME" \
  --cpus 2 \
  --memory 2G \
  --disk 15G \
  --cloud-init cloud-init-control.yaml

# Wait for cloud-init
echo "=== Waiting for control plane to be ready ==="
multipass exec "$CONTROL_NAME" -- cloud-init status --wait

# Get control plane IP
CONTROL_IP=$(multipass info "$CONTROL_NAME" | grep IPv4 | awk '{print $2}')
echo "Control Plane IP: $CONTROL_IP"

# Copy kubeconfig
echo "=== Copying kubeconfig ==="
multipass exec "$CONTROL_NAME" -- sudo cat /etc/kubernetes/admin.conf > ~/.kube/multipass-k8s-config
sed -i.bak "s/https:\/\/.*:6443/https:\/\/$CONTROL_IP:6443/" ~/.kube/multipass-k8s-config

# Launch workers if requested
if [ "$WORKER_COUNT" -gt 0 ]; then
  JOIN_CMD=$(multipass exec "$CONTROL_NAME" -- cat /home/ubuntu/join-command.sh)
  
  for i in $(seq 1 "$WORKER_COUNT"); do
    WORKER_NAME="k8s-worker$i"
    echo "=== Launching worker: $WORKER_NAME ==="
    
    # Create worker cloud-init
    cat > "cloud-init-worker$i.yaml" <<WORKER_EOF
#cloud-config
hostname: $WORKER_NAME
package_update: true
packages: [apt-transport-https, ca-certificates, curl]
write_files:
  - path: /etc/modules-load.d/k8s.conf
    content: |
      overlay
      br_netfilter
  - path: /etc/sysctl.d/k8s.conf
    content: |
      net.bridge.bridge-nf-call-iptables=1
      net.bridge.bridge-nf-call-ip6tables=1
      net.ipv4.ip_forward=1
  - path: /etc/crictl.yaml
    content: |
      runtime-endpoint: unix:///run/containerd/containerd.sock
runcmd:
  - modprobe overlay && modprobe br_netfilter && sysctl --system
  - mkdir -p /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  - echo "deb [arch=\$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \$(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list
  - apt-get update && apt-get install -y containerd.io
  - mkdir -p /etc/containerd && containerd config default > /etc/containerd/config.toml
  - sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
  - systemctl restart containerd && systemctl enable containerd
  - curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  - echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" > /etc/apt/sources.list.d/kubernetes.list
  - apt-get update && apt-get install -y kubelet kubeadm kubectl
  - apt-mark hold kubelet kubeadm kubectl
  - ${JOIN_CMD}
WORKER_EOF
    
    multipass launch 22.04 \
      --name "$WORKER_NAME" \
      --cpus 2 \
      --memory 2G \
      --disk 15G \
      --cloud-init "cloud-init-worker$i.yaml"
  done
fi

echo ""
echo "=== Cluster Ready! ==="
echo ""
echo "Access cluster:"
echo "  export KUBECONFIG=~/.kube/multipass-k8s-config"
echo "  kubectl get nodes"
echo ""
echo "Shell into control plane:"
echo "  multipass shell $CONTROL_NAME"
echo ""
echo "Delete cluster:"
echo "  multipass delete $CONTROL_NAME && multipass purge"
EOF

chmod +x setup-kubeadm-multipass.sh

# Use the script
./setup-kubeadm-multipass.sh

# Or with workers
./setup-kubeadm-multipass.sh k8s-control 2
```

## Common Operations

### Check Cluster Components

```bash
# From host
export KUBECONFIG=~/.kube/multipass-k8s-config
kubectl get pods -n kube-system

# From control plane VM
multipass shell k8s-control
kubectl get componentstatuses  # Deprecated but still useful
kubectl get pods -n kube-system
exit
```

### View kubeadm Configuration

```bash
multipass exec k8s-control -- sudo kubectl get cm kubeadm-config -n kube-system -o yaml
```

### Check Certificates

```bash
multipass exec k8s-control -- sudo kubeadm certs check-expiration
```

### Upgrade Cluster

```bash
# SSH into control plane
multipass shell k8s-control

# Check upgrade plan
sudo kubeadm upgrade plan

# Upgrade to specific version
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm=1.29.1-00
sudo apt-mark hold kubeadm

# Apply upgrade
sudo kubeadm upgrade apply v1.29.1

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet=1.29.1-00 kubectl=1.29.1-00
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload
sudo systemctl restart kubelet

exit
```

### Backup etcd

```bash
multipass exec k8s-control -- sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /tmp/etcd-backup.db

# Copy to host
multipass transfer k8s-control:/tmp/etcd-backup.db ./
```

## Troubleshooting

### Issue: Cloud-Init Fails

```bash
# Check cloud-init status
multipass exec k8s-control -- cloud-init status

# View logs
multipass exec k8s-control -- cat /var/log/cloud-init-output.log

# Check kubeadm logs
multipass exec k8s-control -- sudo journalctl -u kubelet -n 100
```

### Issue: Node NotReady

```bash
# Describe node
kubectl describe node k8s-control

# Check kubelet
multipass exec k8s-control -- sudo systemctl status kubelet
multipass exec k8s-control -- sudo journalctl -u kubelet -n 50

# Check CNI
kubectl get pods -n kube-system -l k8s-app=calico-node
```

### Issue: Cannot Access from Host

```bash
# Verify control plane IP
multipass info k8s-control

# Regenerate kubeconfig
CONTROL_IP=$(multipass info k8s-control | grep IPv4 | awk '{print $2}')
multipass exec k8s-control -- sudo cat /etc/kubernetes/admin.conf > ~/.kube/multipass-k8s-config
sed -i "s/https:\/\/.*:6443/https:\/\/$CONTROL_IP:6443/" ~/.kube/multipass-k8s-config

# Test
export KUBECONFIG=~/.kube/multipass-k8s-config
kubectl get nodes
```

### Issue: Worker Won't Join

```bash
# Regenerate join command
multipass exec k8s-control -- sudo kubeadm token create --print-join-command

# On worker, check kubelet
multipass shell k8s-worker1
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 50
exit
```

## Daily Workflow

### Start Development

```bash
# Check VMs
multipass list

# Start if stopped
multipass start k8s-control

# Set kubeconfig
export KUBECONFIG=~/.kube/multipass-k8s-config

# Verify
kubectl get nodes
kubectl get pods -A
```

### Development Work

```bash
# Deploy application
kubectl apply -f app.yaml

# Watch status
kubectl get pods -n demo -w

# View logs
kubectl logs -f deployment/myapp -n demo

# Port forward for testing
kubectl port-forward svc/myapp 8080:80 -n demo
```

### End of Day

```bash
# Option 1: Leave running

# Option 2: Stop VMs
multipass stop k8s-control k8s-worker1

# Restart next day
multipass start k8s-control k8s-worker1
```

## Cleanup

### Delete Test Resources

```bash
kubectl delete namespace demo
```

### Delete Cluster

```bash
# Delete all VMs
multipass delete k8s-control k8s-worker1
multipass purge

# Clean kubeconfig
rm ~/.kube/multipass-k8s-config
```

## Summary

You now have:
- ✅ Full Kubernetes cluster with kubeadm
- ✅ Complete control over components
- ✅ Cloud-init automation
- ✅ Perfect for learning Kubernetes internals
- ✅ Ideal for CKA/CKS certification prep
- ✅ Multi-node capable
- ✅ Production-like setup

kubeadm + Multipass = Official Kubernetes + Speed!

## Next Steps

1. **Learn kubeadm commands**: Practice cluster management
2. **Explore components**: Understand each piece
3. **Try upgrades**: Practice cluster upgrades
4. **Test HA setup**: Multi-control-plane cluster
5. **Prepare for CKA/CKS**: Best tool for certification

## Additional Resources

- [kubeadm Documentation](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [Multipass Documentation](https://multipass.run/docs)
- [CKA Certification](https://www.cncf.io/certification/cka/)
- [CKS Certification](https://www.cncf.io/certification/cks/)
- [Calico Documentation](https://docs.tigera.io/calico/latest/about/)
