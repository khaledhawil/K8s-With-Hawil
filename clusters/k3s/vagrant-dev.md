# k3s Deployment with Vagrant - Development Environment

## Overview

This guide walks you through deploying a k3s cluster using Vagrant for local development. k3s is a lightweight, certified Kubernetes distribution perfect for development, edge computing, and resource-constrained environments.

## What You'll Build

A lightweight k3s cluster with:
- 1 server node (control plane + worker)
- Or 1 server + 1-2 agent nodes (optional)
- Minimal resource footprint
- Fast setup (<5 minutes)
- Perfect for testing and development

## Prerequisites

### Host System Requirements

**Minimum:**
- Ubuntu 20.04/22.04 (or any OS supporting Vagrant)
- 2GB RAM (4GB recommended)
- 2 CPU cores
- 10GB available disk space
- Virtualization enabled in BIOS

**Recommended:**
- 4GB+ RAM
- 4+ CPU cores
- 20GB+ disk space
- SSD storage

### Required Software

```bash
# Update system
sudo apt update

# Install VirtualBox
sudo apt install -y virtualbox virtualbox-ext-pack

# Add HashiCorp GPG key and repository
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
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
│  │        VirtualBox VM (k3s-server)                   │ │
│  │                                                      │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │            k3s Server Process                │  │ │
│  │  │  - API Server                                │  │ │
│  │  │  - Controller Manager                        │  │ │
│  │  │  - Scheduler                                 │  │ │
│  │  │  - Embedded etcd (default)                   │  │ │
│  │  │  - Kubelet                                   │  │ │
│  │  │  - Flannel CNI                               │  │ │
│  │  │  - CoreDNS                                   │  │ │
│  │  │  - Traefik Ingress (optional)                │  │ │
│  │  │  - Local Path Provisioner                    │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │                                                      │ │
│  │  Single binary, single systemd service              │ │
│  │  Resources: 1GB RAM, 1 CPU                          │ │
│  └─────────────────────────────────────────────────────┘ │
│         │                                                 │
│         │ Port 6443 (API), Port 80/443 (Ingress)        │
│         │ Shared folder: ./shared                        │
└─────────┴─────────────────────────────────────────────────┘
```

## Step 1: Create Project Directory

```bash
# Create project directory
mkdir -p ~/k3s-vagrant-dev
cd ~/k3s-vagrant-dev

# Create shared folder
mkdir -p shared
```

## Step 2: Create Vagrantfile

### Option A: Single Server Node (Simplest)

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"
  
  # k3s server node
  config.vm.define "k3s-server" do |server|
    server.vm.hostname = "k3s-server"
    
    # Private network
    server.vm.network "private_network", ip: "192.168.56.10"
    
    # Port forwarding for services
    server.vm.network "forwarded_port", guest: 6443, host: 6443  # Kubernetes API
    server.vm.network "forwarded_port", guest: 80, host: 8080    # HTTP
    server.vm.network "forwarded_port", guest: 443, host: 8443   # HTTPS
    
    # Resource allocation
    server.vm.provider "virtualbox" do |vb|
      vb.name = "k3s-server"
      vb.memory = "2048"  # 2GB RAM
      vb.cpus = 2
    end
    
    # Shared folder
    server.vm.synced_folder "./shared", "/vagrant/shared"
    
    # Provisioning script
    server.vm.provision "shell", inline: <<-SHELL
      set -e
      
      echo "=== Installing k3s server ==="
      
      # Install k3s server
      curl -sfL https://get.k3s.io | sh -s - \
        --write-kubeconfig-mode 644 \
        --disable traefik \
        --node-name k3s-server
      
      # Wait for k3s to be ready
      echo "Waiting for k3s to be ready..."
      until kubectl get nodes 2>/dev/null; do
        sleep 2
      done
      
      # Copy kubeconfig to shared folder
      cp /etc/rancher/k3s/k3s.yaml /vagrant/shared/kubeconfig
      sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
      
      echo "=== k3s server installation complete ==="
      echo ""
      echo "Cluster Info:"
      kubectl get nodes
      echo ""
      echo "System Pods:"
      kubectl get pods -n kube-system
      echo ""
      echo "Kubeconfig saved to ./shared/kubeconfig"
    SHELL
  end
end
EOF
```

**Understanding the Vagrantfile:**

1. **Memory: "2048"**: 2GB RAM is sufficient for k3s (vs 4GB+ for standard Kubernetes)
2. **`--write-kubeconfig-mode 644`**: Makes kubeconfig readable without sudo
3. **`--disable traefik`**: Disables default Traefik ingress (can enable if needed)
4. **`--node-name k3s-server`**: Sets predictable node name
5. **Port forwards**: API (6443), HTTP (8080), HTTPS (8443)
6. **Kubeconfig copy**: Automatically copies to shared folder for host access

### Option B: Multi-Node Cluster (1 Server + 2 Agents)

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  
  # k3s server node
  config.vm.define "k3s-server" do |server|
    server.vm.hostname = "k3s-server"
    server.vm.network "private_network", ip: "192.168.56.10"
    server.vm.network "forwarded_port", guest: 6443, host: 6443
    server.vm.network "forwarded_port", guest: 80, host: 8080
    server.vm.network "forwarded_port", guest: 443, host: 8443
    
    server.vm.provider "virtualbox" do |vb|
      vb.name = "k3s-server"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    server.vm.synced_folder "./shared", "/vagrant/shared"
    
    server.vm.provision "shell", inline: <<-SHELL
      set -e
      
      echo "=== Installing k3s server ==="
      curl -sfL https://get.k3s.io | sh -s - server \
        --write-kubeconfig-mode 644 \
        --disable traefik \
        --node-name k3s-server \
        --bind-address 192.168.56.10 \
        --advertise-address 192.168.56.10 \
        --tls-san 192.168.56.10
      
      # Get node token for agents
      until [ -f /var/lib/rancher/k3s/server/node-token ]; do
        sleep 2
      done
      
      cp /var/lib/rancher/k3s/server/node-token /vagrant/shared/node-token
      cp /etc/rancher/k3s/k3s.yaml /vagrant/shared/kubeconfig
      sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
      
      echo "=== k3s server ready ==="
      kubectl get nodes
    SHELL
  end
  
  # k3s agent nodes
  (1..2).each do |i|
    config.vm.define "k3s-agent#{i}" do |agent|
      agent.vm.hostname = "k3s-agent#{i}"
      agent.vm.network "private_network", ip: "192.168.56.#{10+i}"
      
      agent.vm.provider "virtualbox" do |vb|
        vb.name = "k3s-agent#{i}"
        vb.memory = "1024"
        vb.cpus = 1
      end
      
      agent.vm.provision "shell", inline: <<-SHELL
        set -e
        
        echo "=== Waiting for server node-token ==="
        until [ -f /vagrant/shared/node-token ]; do
          sleep 2
        done
        
        TOKEN=$(cat /vagrant/shared/node-token)
        
        echo "=== Installing k3s agent ==="
        curl -sfL https://get.k3s.io | K3S_URL=https://192.168.56.10:6443 K3S_TOKEN=$TOKEN sh -s - agent \
          --node-name k3s-agent#{i}
        
        echo "=== k3s agent#{i} ready ==="
      SHELL
    end
  end
end
EOF
```

**Multi-node benefits:**
- Test pod scheduling across nodes
- More realistic cluster topology
- Still lightweight (3GB total RAM)

## Step 3: Start the Cluster

```bash
# Start the VM(s)
vagrant up

# First run takes 3-5 minutes
# - Downloads Ubuntu box (~700MB, first time)
# - Creates VM(s)
# - Installs k3s (very fast - single binary!)
# - Configures networking
```

**Expected output:**
```
Bringing machine 'k3s-server' up with 'virtualbox' provider...
==> k3s-server: Importing base box 'ubuntu/jammy64'...
==> k3s-server: Forwarding ports...
    k3s-server: 6443 (guest) => 6443 (host)
    k3s-server: 80 (guest) => 8080 (host)
    k3s-server: 443 (guest) => 8443 (host)
==> k3s-server: Running provisioner: shell...
    k3s-server: === Installing k3s server ===
    k3s-server: [INFO] Finding release for channel stable
    k3s-server: [INFO] Using v1.28.5+k3s1
    ...
    k3s-server: === k3s server installation complete ===
```

Verify:
```bash
vagrant status

# Should show:
# k3s-server                running (virtualbox)
```

## Step 4: Access Cluster from Host

The kubeconfig was automatically copied to the shared folder:

```bash
# Set KUBECONFIG environment variable
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Or copy to standard location
mkdir -p ~/.kube
cp shared/kubeconfig ~/.kube/config

# Verify access
kubectl get nodes

# Expected output:
# NAME         STATUS   ROLES                  AGE   VERSION
# k3s-server   Ready    control-plane,master   2m    v1.28.5+k3s1

# Check system pods
kubectl get pods -n kube-system
```

**Understanding k3s components:**
```bash
$ kubectl get pods -n kube-system
NAME                                      READY   STATUS    RESTARTS   AGE
coredns-6799fbcd5-xxxxx                  1/1     Running   0          2m
local-path-provisioner-84db5d44d9-xxxxx  1/1     Running   0          2m
metrics-server-67c658944b-xxxxx          1/1     Running   0          2m
```

**Notably absent** (because they're embedded in k3s binary):
- No separate kube-apiserver pod
- No separate kube-scheduler pod
- No separate kube-controller-manager pod
- No separate etcd pod (uses embedded etcd or SQLite)

This is why k3s is so lightweight!

## Step 5: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine -n demo --replicas=2

# Expose as NodePort
kubectl expose deployment nginx --port=80 --type=NodePort -n demo

# Check deployment
kubectl get all -n demo

# Get NodePort
kubectl get svc nginx -n demo
```

**Access the application:**
```bash
# Get the NodePort
NODE_PORT=$(kubectl get svc nginx -n demo -o jsonpath='{.spec.ports[0].nodePort}')

# Access from host
curl http://192.168.56.10:$NODE_PORT

# Or from vagrant ssh
vagrant ssh k3s-server
curl http://localhost:$NODE_PORT
```

## Step 6: Install NGINX Ingress (Optional)

k3s comes with Traefik by default, but we disabled it. Install NGINX Ingress:

```bash
# Install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/baremetal/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Check ingress controller
kubectl get pods -n ingress-nginx
```

**Create test ingress:**
```bash
# Create deployment and service
kubectl create deployment web --image=nginx:alpine -n demo
kubectl expose deployment web --port=80 -n demo

# Create ingress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: demo
spec:
  ingressClassName: nginx
  rules:
  - host: web.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
EOF

# Get ingress NodePort
INGRESS_PORT=$(kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.spec.ports[0].nodePort}')

# Test (add host header)
curl -H "Host: web.local" http://192.168.56.10:$INGRESS_PORT
```

## Step 7: Test Persistent Storage

k3s includes local-path-provisioner by default:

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
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
EOF

# Check PVC
kubectl get pvc -n demo

# STATUS should be "Bound"

# Create pod using PVC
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
    command: ["sh", "-c", "echo 'Hello k3s' > /data/test.txt && sleep 3600"]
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

# Verify data
kubectl exec -it storage-test -n demo -- cat /data/test.txt
```

Perfect! k3s storage works out of the box.

## Step 8: Explore k3s Features

### Check k3s Service

```bash
# SSH into server
vagrant ssh k3s-server

# Check k3s service status
sudo systemctl status k3s

# View k3s logs
sudo journalctl -u k3s -n 50

# k3s is just a single binary!
which k3s

# See all k3s commands
k3s --help
```

### View k3s Configuration

```bash
# Still in vagrant SSH
cat /etc/systemd/system/k3s.service

# Check k3s installation script
cat /usr/local/bin/k3s-uninstall.sh
```

### Resource Usage

```bash
# Check resource usage
htop

# k3s typically uses:
# - ~500MB RAM (vs 1.5GB+ for standard Kubernetes)
# - Minimal CPU when idle
# - Single process for all control plane components

exit  # Exit vagrant SSH
```

## Common Development Tasks

### Access VM

```bash
# SSH into server
vagrant ssh k3s-server

# Check k3s status
sudo systemctl status k3s
kubectl get nodes

# Exit
exit
```

### Stop/Start Cluster

```bash
# Stop VMs (saves state)
vagrant halt

# Start VMs
vagrant up

# Or suspend (faster resume)
vagrant suspend
vagrant resume
```

### Update k3s Version

```bash
vagrant ssh k3s-server

# Check current version
k3s --version

# Update k3s
curl -sfL https://get.k3s.io | sh -s - server --write-kubeconfig-mode 644

# Verify
k3s --version
kubectl get nodes

exit
```

### Add Another Agent Node

Edit Vagrantfile to add `k3s-agent3`, then:

```bash
vagrant up k3s-agent3

# Verify
kubectl get nodes
```

### Scale Deployments

```bash
# Scale up
kubectl scale deployment nginx -n demo --replicas=5

# Watch pods
kubectl get pods -n demo -w

# Scale down
kubectl scale deployment nginx -n demo --replicas=1
```

## Troubleshooting

### Issue: k3s Service Not Running

```bash
vagrant ssh k3s-server

# Check status
sudo systemctl status k3s

# Check logs
sudo journalctl -u k3s -n 100

# Restart k3s
sudo systemctl restart k3s

# Common causes:
# - Network configuration issues
# - Port conflicts
# - Insufficient resources
```

### Issue: Cannot Access from Host

```bash
# Verify kubeconfig server address
cat shared/kubeconfig | grep server:

# Should be: https://192.168.56.10:6443
# NOT: https://127.0.0.1:6443

# If wrong, regenerate:
vagrant ssh k3s-server
sudo cp /etc/rancher/k3s/k3s.yaml /vagrant/shared/kubeconfig
sudo sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
exit

# Test again
export KUBECONFIG=$(pwd)/shared/kubeconfig
kubectl get nodes
```

### Issue: Pods Stuck in Pending

```bash
# Check pod events
kubectl describe pod <pod-name> -n demo

# Check node resources
kubectl top nodes

# Check for taints
kubectl describe node k3s-server | grep Taints

# k3s server nodes accept workloads by default
# (unlike standard Kubernetes control plane nodes)
```

### Issue: VM Won't Start

```bash
# Check VirtualBox
VBoxManage list vms
VBoxManage list runningvms

# Destroy and recreate
vagrant destroy -f
vagrant up
```

## Performance Comparison

**k3s vs Standard Kubernetes on same hardware:**

| Metric | k3s | Standard K8s |
|--------|-----|--------------|
| **Installation Time** | 1-2 min | 5-10 min |
| **Base RAM Usage** | ~500MB | ~1.5GB |
| **Control Plane Pods** | 3 | 8+ |
| **Binary Size** | ~60MB | Multiple GB |
| **Startup Time** | ~10 sec | ~60 sec |
| **Components** | Single binary | Multiple processes |

**Why k3s is faster:**
- All control plane components in single binary
- Embedded etcd (or SQLite option)
- Optimized for edge/IoT
- Removed unnecessary features

## Daily Workflow

### Morning Start

```bash
cd ~/k3s-vagrant-dev

# Start cluster (if stopped)
vagrant up

# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Verify
kubectl get nodes
kubectl get pods -A
```

### Development Loop

```bash
# 1. Edit your code on host

# 2. Build and test locally

# 3. Deploy to k3s
kubectl apply -f k8s/

# 4. Check status
kubectl get pods -n demo

# 5. View logs
kubectl logs -f deployment/myapp -n demo

# 6. Test
kubectl port-forward svc/myapp -n demo 8080:80
curl http://localhost:8080

# 7. Iterate
```

### Evening Cleanup

```bash
# Option 1: Keep running (uses ~500MB RAM)
# k3s is lightweight enough to leave running

# Option 2: Suspend
vagrant suspend

# Option 3: Stop
vagrant halt

# Option 4: Destroy
vagrant destroy -f
```

## Backup and Restore

### Backup Cluster

```bash
vagrant ssh k3s-server

# Backup etcd
sudo k3s etcd-snapshot save --name backup-$(date +%Y%m%d)

# List backups
sudo k3s etcd-snapshot ls

# Copy backup to shared folder
sudo cp /var/lib/rancher/k3s/server/db/snapshots/* /vagrant/shared/

exit
```

### Restore from Backup

```bash
vagrant ssh k3s-server

# Copy backup from shared folder (if needed)
sudo cp /vagrant/shared/backup-20240104 /var/lib/rancher/k3s/server/db/snapshots/

# Stop k3s
sudo systemctl stop k3s

# Restore from snapshot
sudo k3s server \
  --cluster-reset \
  --cluster-reset-restore-path=/var/lib/rancher/k3s/server/db/snapshots/backup-20240104

# Start k3s
sudo systemctl start k3s

exit
```

## Cleanup

### Temporary Cleanup

```bash
# Delete test resources
kubectl delete namespace demo

# Keep cluster running
```

### Full Cleanup

```bash
# Destroy VMs
vagrant destroy -f

# Remove project directory (optional)
cd ..
rm -rf k3s-vagrant-dev
```

## Summary

You now have:
- ✅ Lightweight k3s cluster in Vagrant
- ✅ Fast deployment (<5 minutes)
- ✅ Minimal resource usage (~500MB RAM)
- ✅ Full Kubernetes functionality
- ✅ Built-in storage provisioner
- ✅ Ready for development and testing!

k3s provides a complete Kubernetes experience with a fraction of the resource requirements!

## Next Steps

1. **Deploy applications**: Test your apps in k3s
2. **Try HA**: Create multi-server setup
3. **Explore Helm**: Install Helm charts
4. **Monitor**: Install Prometheus/Grafana
5. **Learn**: Perfect for Kubernetes learning

## Additional Resources

- [k3s Documentation](https://docs.k3s.io/)
- [k3s GitHub](https://github.com/k3s-io/k3s)
- [Rancher Documentation](https://rancher.com/docs/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
