# kind in Multipass VM - Development Setup

## Overview

This guide demonstrates running kind (Kubernetes IN Docker) in a Multipass VM. Multipass provides:
- **Lightning fast**: Instances launch in seconds
- **Lightweight**: Minimal overhead
- **Cloud-init**: Automated provisioning
- **Cross-platform**: Works on Linux, macOS, Windows
- **Simple**: Clean, simple commands

Multipass is faster than Vagrant and perfect for quick, disposable development environments.

## Why kind in Multipass?

### Advantages:
- **Speed**: Much faster than Vagrant
- **Lightweight**: Less overhead than VirtualBox
- **Native**: Uses native hypervisors (KVM, HyperKit, Hyper-V)
- **Simple**: Minimal configuration
- **Cloud-init**: Powerful provisioning
- **Quick cleanup**: Delete and recreate in seconds

### Use Cases:
- Quick Kubernetes testing
- Disposable development environments
- CI/CD prototyping
- Learning Kubernetes
- Team development consistency
- Safe experimentation

## Prerequisites

### Required Software

1. **Multipass** (latest)
```bash
# Ubuntu/Linux
sudo snap install multipass

# macOS
brew install multipass

# Windows
# Download from: https://multipass.run/download/windows
# Or use Chocolatey:
choco install multipass
```

2. **kubectl** (on host)
```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# macOS
brew install kubectl

# Windows
choco install kubernetes-cli
```

### System Requirements

**Minimum:**
- 4GB RAM on host
- 20GB free disk space
- 2 CPU cores

**Recommended:**
- 8GB+ RAM on host
- 40GB+ free disk space
- 4+ CPU cores

## Architecture

```
┌────────────────────────────────────────────────────┐
│              Host Machine                           │
│                                                      │
│  ┌─────────────────────────────────────────────┐  │
│  │    Multipass VM (kind-dev)                  │  │
│  │                                             │  │
│  │  ┌──────────────────────────────────┐      │  │
│  │  │      Docker Engine               │      │  │
│  │  │                                  │      │  │
│  │  │  ┌───────────────────────────┐  │      │  │
│  │  │  │ kind-control-plane        │  │      │  │
│  │  │  │ Container                 │  │      │  │
│  │  │  │ - K8s Control Plane       │  │      │  │
│  │  │  │ - Worker (single node)    │  │      │  │
│  │  │  └───────────────────────────┘  │      │  │
│  │  └──────────────────────────────────┘      │  │
│  │                                             │  │
│  │  Ubuntu 22.04 via cloud-init               │  │
│  │  - Docker pre-installed                    │  │
│  │  - kind pre-installed                      │  │
│  │  - kubectl pre-installed                   │  │
│  │  - Cluster pre-created                     │  │
│  └─────────────────────────────────────────────┘  │
│            │                                       │
│            │ SSH, file mounts, port forwards       │
└────────────┴───────────────────────────────────────┘
```

## Step 1: Create cloud-init Configuration

Create a cloud-init file that automates the entire setup:

```bash
# Create project directory
mkdir -p ~/kind-multipass-dev
cd ~/kind-multipass-dev

# Create cloud-init configuration
cat > cloud-init.yaml <<'EOF'
#cloud-config

# Update packages on first boot
package_update: true
package_upgrade: true

# Install required packages
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release
  - docker.io
  - bash-completion
  - vim
  - git
  - jq
  - htop

# Configure Docker
runcmd:
  # Start Docker
  - systemctl enable docker
  - systemctl start docker
  
  # Add ubuntu user to docker group
  - usermod -aG docker ubuntu
  
  # Install kubectl
  - curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
  - install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
  - rm kubectl
  
  # Install kind
  - curl -Lo /tmp/kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
  - install -o root -g root -m 0755 /tmp/kind /usr/local/bin/kind
  - rm /tmp/kind
  
  # Setup bash completion
  - kubectl completion bash > /etc/bash_completion.d/kubectl
  - kind completion bash > /etc/bash_completion.d/kind
  
  # Create kind config
  - mkdir -p /home/ubuntu/kind-configs
  - |
    cat > /home/ubuntu/kind-configs/dev-cluster.yaml <<'KINDEOF'
    kind: Cluster
    apiVersion: kind.x-k8s.io/v1alpha4
    name: dev
    nodes:
    - role: control-plane
      kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
      extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
      - containerPort: 30000
        hostPort: 30000
        protocol: TCP
    KINDEOF
  
  # Fix ownership
  - chown -R ubuntu:ubuntu /home/ubuntu/kind-configs
  
  # Create startup script
  - |
    cat > /home/ubuntu/create-cluster.sh <<'SCRIPTEOF'
    #!/bin/bash
    echo "Creating kind cluster..."
    kind create cluster --config=/home/ubuntu/kind-configs/dev-cluster.yaml
    echo ""
    echo "Cluster created successfully!"
    echo ""
    echo "Checking cluster status:"
    kubectl get nodes
    echo ""
    kubectl get pods -A
    SCRIPTEOF
  
  - chmod +x /home/ubuntu/create-cluster.sh
  - chown ubuntu:ubuntu /home/ubuntu/create-cluster.sh

# Write files
write_files:
  - path: /etc/docker/daemon.json
    content: |
      {
        "log-driver": "json-file",
        "log-opts": {
          "max-size": "10m",
          "max-file": "3"
        }
      }
    permissions: '0644'

# Final message
final_message: |
  Cloud-init setup complete!
  
  Docker version: $(docker --version)
  kubectl version: $(kubectl version --client --short)
  kind version: $(kind version)
  
  To create a kind cluster, run:
    ./create-cluster.sh
  
  Or manually:
    kind create cluster --config=kind-configs/dev-cluster.yaml
EOF
```

**Understanding cloud-init:**
- **package_update/upgrade**: Updates system
- **packages**: Installs Docker and tools
- **runcmd**: Runs commands to install kubectl and kind
- **write_files**: Creates Docker configuration
- **final_message**: Shows completion message

## Step 2: Launch Multipass Instance

Create the Multipass instance with the cloud-init configuration:

```bash
# Launch instance
multipass launch --name kind-dev \
  --cpus 2 \
  --memory 4G \
  --disk 20G \
  --cloud-init cloud-init.yaml \
  22.04

# This takes 2-3 minutes
```

**What happens:**
1. Downloads Ubuntu 22.04 image (first time only)
2. Creates VM with 2 CPUs, 4GB RAM, 20GB disk
3. Applies cloud-init configuration
4. Installs Docker, kubectl, kind
5. Sets up bash completion
6. Creates kind configuration file

**Parameters explained:**
- `--name kind-dev`: Name of instance
- `--cpus 2`: Number of CPU cores
- `--memory 4G`: RAM allocation
- `--disk 20G`: Disk size
- `--cloud-init`: Path to cloud-init file
- `22.04`: Ubuntu version

## Step 3: Verify Installation

Check the instance status:

```bash
# List instances
multipass list

# Should show:
# Name       State    IPv4           Image
# kind-dev   Running  192.168.64.x   Ubuntu 22.04 LTS
```

Shell into the instance:

```bash
# Access instance
multipass shell kind-dev
```

You're now inside the VM. Verify installations:

```bash
# Check Docker
docker --version
docker ps  # Should work without sudo

# Check kubectl
kubectl version --client

# Check kind
kind version

# Check kind configs
ls -la ~/kind-configs/
cat ~/kind-configs/dev-cluster.yaml
```

## Step 4: Create kind Cluster

Create the Kubernetes cluster:

```bash
# Using the pre-created script
./create-cluster.sh

# Or manually
kind create cluster --config=kind-configs/dev-cluster.yaml
```

**What happens:**
1. Pulls kindest/node image (300MB, 1-2 minutes)
2. Creates container as Kubernetes node
3. Initializes control plane
4. Installs CNI (kindnet)
5. Installs CoreDNS
6. Sets up kubectl context

**Expected output:**
```
Creating cluster "dev" ...
 ✓ Ensuring node image (kindest/node:v1.28.0) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-dev"
```

**This takes 1-2 minutes.**

## Step 5: Verify Cluster

Check cluster status:

```bash
# Cluster info
kubectl cluster-info

# Check nodes
kubectl get nodes

# Check system pods
kubectl get pods -n kube-system

# Check all resources
kubectl get all -A
```

**Expected output:**
```bash
$ kubectl get nodes
NAME                STATUS   ROLES           AGE   VERSION
dev-control-plane   Ready    control-plane   2m    v1.28.0

$ kubectl get pods -n kube-system
NAME                                        READY   STATUS    RESTARTS   AGE
coredns-5d78c9869d-xxxxx                   1/1     Running   0          2m
coredns-5d78c9869d-yyyyy                   1/1     Running   0          2m
etcd-dev-control-plane                     1/1     Running   0          2m
kindnet-zzzzz                              1/1     Running   0          2m
kube-apiserver-dev-control-plane           1/1     Running   0          2m
kube-controller-manager-dev-control-plane  1/1     Running   0          2m
kube-proxy-aaaaa                           1/1     Running   0          2m
kube-scheduler-dev-control-plane           1/1     Running   0          2m
```

Perfect! All components are running.

## Step 6: Deploy Test Application

Deploy nginx to test the cluster:

```bash
# Create deployment
kubectl create deployment nginx --image=nginx:alpine

# Expose as service
kubectl expose deployment nginx --port=80 --type=NodePort

# Check deployment
kubectl get deployment nginx

# Check service
kubectl get svc nginx

# Get the NodePort
kubectl get svc nginx -o jsonpath='{.spec.ports[0].nodePort}'
```

**Test the application:**
```bash
# Inside the VM
NODE_PORT=$(kubectl get svc nginx -o jsonpath='{.spec.ports[0].nodePort}')
curl http://localhost:$NODE_PORT

# Should see nginx welcome page HTML
```

## Step 7: Install Ingress Controller

Install NGINX Ingress for better HTTP access:

```bash
# Install ingress controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# Check status
kubectl get pods -n ingress-nginx
```

**Create test ingress:**
```bash
# Create deployment
kubectl create deployment web --image=nginx:alpine
kubectl expose deployment web --port=80

# Create ingress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web
            port:
              number: 80
EOF

# Test ingress
curl http://localhost
```

Should see nginx welcome page!

## Step 8: Access from Host

To access services from your host machine, use Multipass's features.

### Method 1: Get Instance IP and Access Directly

```bash
# Exit VM
exit

# Get instance IP
multipass info kind-dev | grep IPv4

# Access service (replace with actual IP and port)
curl http://<INSTANCE_IP>:<NODE_PORT>
```

### Method 2: Mount and Use Host's kubectl

```bash
# On host, create mount point
mkdir -p ~/kind-dev-kube

# Mount .kube from instance
multipass mount ~/kind-dev-kube kind-dev:/home/ubuntu/.kube-host

# Copy kubeconfig from instance
multipass exec kind-dev -- bash -c "cp ~/.kube/config /home/ubuntu/.kube-host/config"

# Use it on host
export KUBECONFIG=~/kind-dev-kube/config

# May need to update server address
# Get instance IP
INSTANCE_IP=$(multipass info kind-dev | grep IPv4 | awk '{print $2}')

# Update kubeconfig
sed -i.bak "s/127.0.0.1:6443/${INSTANCE_IP}:6443/" ~/kind-dev-kube/config

# Now use kubectl from host
kubectl get nodes
```

### Method 3: SSH Port Forward

```bash
# Get instance IP
INSTANCE_IP=$(multipass info kind-dev | grep IPv4 | awk '{print $2}')

# Forward port
ssh -i /var/snap/multipass/common/data/multipassd/ssh-keys/id_rsa \
  -L 8080:localhost:80 \
  ubuntu@$INSTANCE_IP

# Access from host
curl http://localhost:8080
```

### Method 4: Use Multipass Transfer

```bash
# Transfer files between host and instance
multipass transfer kind-dev:.kube/config ./kind-dev-config

# Edit config to use instance IP
# Then use it
export KUBECONFIG=./kind-dev-config
```

## Step 9: Working with Images

### Load Local Images

```bash
# On host, build image
docker build -t myapp:v1 .

# Save to tar
docker save myapp:v1 -o myapp.tar

# Transfer to instance
multipass transfer myapp.tar kind-dev:

# In instance
multipass shell kind-dev

# Load into kind
kind load image-archive myapp.tar --name dev

# Deploy
kubectl run myapp --image=myapp:v1 --image-pull-policy=Never
```

### Use Local Registry

```bash
# In instance
multipass shell kind-dev

# Create local registry
docker run -d --restart=always -p 5000:5000 --name registry registry:2

# Connect to kind network
docker network connect kind registry

# Configure kind to use registry
# (Already configured if using provided cloud-init)

# Tag and push from host
# First get instance IP
INSTANCE_IP=$(multipass info kind-dev | grep IPv4 | awk '{print $2}')

# Tag image
docker tag myapp:v1 ${INSTANCE_IP}:5000/myapp:v1

# Push (may need registry access)
docker push ${INSTANCE_IP}:5000/myapp:v1
```

## Multi-Node Cluster

Create a multi-node cluster for testing:

```bash
# In instance
multipass shell kind-dev

# Create multi-node config
cat > ~/kind-configs/multi-node.yaml <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: dev-multi
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 8080
  - containerPort: 443
    hostPort: 8443
- role: worker
- role: worker
EOF

# Create cluster
kind create cluster --config=~/kind-configs/multi-node.yaml

# Verify
kubectl get nodes

# Should see 3 nodes
```

## Daily Workflow

### Starting Work

```bash
# Check instance status
multipass list

# Start if stopped
multipass start kind-dev

# Shell into instance
multipass shell kind-dev

# Verify cluster
kubectl get nodes
```

### Development Loop

```bash
# 1. Code on host using your favorite editor

# 2. Build image on host
docker build -t myapp:dev .

# 3. Save and transfer
docker save myapp:dev -o myapp.tar
multipass transfer myapp.tar kind-dev:

# 4. In instance, load into kind
multipass shell kind-dev
kind load image-archive myapp.tar --name dev

# 5. Deploy
kubectl apply -f deployment.yaml

# 6. Test
kubectl get pods
kubectl logs -f <pod-name>
```

### Ending Work

```bash
# Exit instance
exit

# Stop instance
multipass stop kind-dev

# Or suspend (faster resume)
multipass suspend kind-dev

# Or delete completely
multipass delete kind-dev
multipass purge
```

## Useful Multipass Commands

```bash
# List instances
multipass list

# Get info about instance
multipass info kind-dev

# Start instance
multipass start kind-dev

# Stop instance
multipass stop kind-dev

# Suspend instance (save state)
multipass suspend kind-dev

# Restart instance
multipass restart kind-dev

# Delete instance
multipass delete kind-dev
multipass purge  # Permanently remove

# Shell into instance
multipass shell kind-dev

# Execute command
multipass exec kind-dev -- kubectl get nodes

# Transfer files
multipass transfer local-file kind-dev:remote-path
multipass transfer kind-dev:remote-file local-path

# Mount directory
multipass mount local-dir kind-dev:remote-dir

# Unmount directory
multipass umount kind-dev:remote-dir

# Get IP
multipass info kind-dev | grep IPv4
```

## Advanced Configurations

### Increase Resources

```bash
# Stop instance
multipass stop kind-dev

# Set new resources
multipass set client.primary-name=kind-dev
multipass set local.kind-dev.cpus=4
multipass set local.kind-dev.memory=8G
multipass set local.kind-dev.disk=40G

# Start instance
multipass start kind-dev
```

### Multiple Instances

```bash
# Create multiple instances for different projects
multipass launch --name kind-project1 --cloud-init cloud-init.yaml 22.04
multipass launch --name kind-project2 --cloud-init cloud-init.yaml 22.04

# Work on different projects
multipass shell kind-project1
multipass shell kind-project2
```

### Custom Networking

```bash
# Create bridged network instance
multipass launch --name kind-dev \
  --network name=en0,mode=manual \
  --cloud-init cloud-init.yaml \
  22.04
```

### Automated Cluster Creation

Add to cloud-init.yaml:

```yaml
runcmd:
  # ... existing commands ...
  
  # Auto-create cluster on boot
  - su - ubuntu -c "kind create cluster --config=/home/ubuntu/kind-configs/dev-cluster.yaml"
```

## Snapshots and Backups

Multipass doesn't support snapshots directly, but you can:

```bash
# Export instance state
multipass stop kind-dev
# Copy .kube and kind-configs to host

# Backup approach: Use Docker export
multipass shell kind-dev
docker save $(docker images -q) -o /tmp/all-images.tar
exit
multipass transfer kind-dev:/tmp/all-images.tar ./backup/

# Restore: Transfer back and load
multipass transfer ./backup/all-images.tar kind-dev:/tmp/
multipass exec kind-dev -- docker load -i /tmp/all-images.tar
```

## Troubleshooting

### Instance Won't Start

```bash
# Check status
multipass list

# Check logs
multipass exec kind-dev -- journalctl -xe

# Try restart
multipass restart kind-dev

# Delete and recreate
multipass delete kind-dev
multipass purge
multipass launch --name kind-dev --cloud-init cloud-init.yaml 22.04
```

### Docker Issues

```bash
# Check Docker status
multipass exec kind-dev -- systemctl status docker

# Restart Docker
multipass exec kind-dev -- sudo systemctl restart docker

# Check logs
multipass exec kind-dev -- journalctl -u docker -n 50
```

### Can't Access Services

```bash
# Get instance IP
multipass info kind-dev

# Test from host
curl http://<INSTANCE_IP>:<PORT>

# Check port forwarding in kind config
multipass shell kind-dev
cat ~/kind-configs/dev-cluster.yaml
```

### kind Cluster Issues

```bash
# Check cluster
multipass exec kind-dev -- kind get clusters

# Check logs
multipass exec kind-dev -- docker logs kind-control-plane

# Recreate cluster
multipass exec kind-dev -- kind delete cluster --name dev
multipass exec kind-dev -- kind create cluster --config=kind-configs/dev-cluster.yaml
```

### Out of Space

```bash
# Check disk usage
multipass exec kind-dev -- df -h

# Clean Docker
multipass exec kind-dev -- docker system prune -a -f

# If still full, increase disk
multipass stop kind-dev
multipass set local.kind-dev.disk=40G
multipass start kind-dev
```

## Performance Tips

### Optimize Cloud-Init

- Pin specific package versions
- Use apt mirrors closer to you
- Pre-download large images

### Resource Allocation

- Start with 2 CPUs, 4GB RAM
- Increase if experiencing slowness
- Monitor with `htop` in instance

### Docker Optimization

Add to cloud-init write_files:

```yaml
write_files:
  - path: /etc/docker/daemon.json
    content: |
      {
        "storage-driver": "overlay2",
        "log-driver": "json-file",
        "log-opts": {
          "max-size": "10m",
          "max-file": "3"
        },
        "default-ulimits": {
          "nofile": {
            "Hard": 64000,
            "Name": "nofile",
            "Soft": 64000
          }
        }
      }
```

## Comparison: Multipass vs Vagrant

| Feature | Multipass | Vagrant |
|---------|-----------|---------|
| **Speed** | Very Fast | Slower |
| **Startup Time** | 30-60 sec | 2-5 min |
| **Resource Usage** | Lower | Higher |
| **Hypervisor** | Native | VirtualBox |
| **Provisioning** | cloud-init | Shell/Ansible |
| **Ease of Use** | Very Easy | Moderate |
| **Flexibility** | Good | Excellent |
| **Best For** | Quick dev | Full environments |

**Choose Multipass when:**
- Speed is priority
- Simple requirements
- Ubuntu-based workflows
- Quick testing

**Choose Vagrant when:**
- Complex multi-VM setups
- Need specific box versions
- Advanced networking
- Team-wide standards

## Cleanup

### Temporary Cleanup

```bash
# Stop instance (keep everything)
multipass stop kind-dev

# Delete cluster but keep instance
multipass exec kind-dev -- kind delete cluster --name dev
```

### Full Cleanup

```bash
# Delete instance
multipass delete kind-dev

# Purge deleted instances
multipass purge

# Remove cloud-init file (optional)
rm ~/kind-multipass-dev/cloud-init.yaml
```

## Summary

You now have:
- ✅ Multipass instance with Ubuntu 22.04
- ✅ Docker installed and configured
- ✅ kind installed
- ✅ kubectl configured
- ✅ kind cluster running
- ✅ Test application deployed
- ✅ Ingress controller installed
- ✅ File transfer capabilities
- ✅ Ready for development!

This setup is incredibly fast and perfect for rapid Kubernetes development and testing!

## Next Steps

1. **Deploy applications**: Test your apps
2. **Try multi-node**: Create multi-node clusters
3. **Test scenarios**: Node failures, scaling, etc.
4. **CI/CD**: Integrate with pipelines
5. **Learn K8s**: Perfect environment for learning

## Additional Resources

- [Multipass Documentation](https://multipass.run/docs)
- [cloud-init Examples](https://cloudinit.readthedocs.io/)
- [kind Documentation](https://kind.sigs.k8s.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
