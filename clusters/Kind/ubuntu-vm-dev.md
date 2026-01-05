# kind on Ubuntu VM - Development Setup

## Overview

This guide demonstrates setting up kind (Kubernetes IN Docker) directly on an Ubuntu VM or bare metal system. This approach provides:
- **Direct installation**: No nested virtualization
- **Better performance**: Native execution
- **Simple setup**: Straightforward installation
- **Production-like**: Similar to production environments
- **Easy cleanup**: Simple uninstall process

This is ideal for dedicated development machines, cloud instances, or physical servers.

## Why kind on Ubuntu VM?

### Use Cases:
- Cloud development instances (EC2, GCE, Azure VM)
- Dedicated development servers
- Physical development machines
- CI/CD build agents
- Team shared development environments
- Long-term development clusters

### Advantages:
- No nested virtualization overhead
- Better performance than VM-in-VM
- Simpler architecture
- Direct Docker access
- Easier troubleshooting
- More realistic environment

## Prerequisites

### System Requirements

**Minimum:**
- Ubuntu 20.04 or 22.04 LTS
- 2 CPU cores
- 4GB RAM
- 20GB disk space
- Internet connectivity

**Recommended:**
- Ubuntu 22.04 LTS
- 4+ CPU cores
- 8GB+ RAM
- 40GB+ disk space
- SSD storage

### Assumptions

This guide assumes you have:
- Fresh Ubuntu installation or VM
- Root or sudo access
- Basic Linux command line knowledge
- SSH access (if remote)

## Architecture

```
┌─────────────────────────────────────────────────────┐
│          Ubuntu System (VM or Bare Metal)           │
│                                                       │
│  ┌───────────────────────────────────────────────┐ │
│  │           Docker Engine                       │ │
│  │                                               │ │
│  │  ┌────────────────────────────────────────┐  │ │
│  │  │    kind-control-plane Container        │  │ │
│  │  │    - K8s Control Plane                 │  │ │
│  │  │    - Worker (single node)              │  │ │
│  │  │    - Pods running as nested containers │  │ │
│  │  └────────────────────────────────────────┘  │ │
│  │                                               │ │
│  └───────────────────────────────────────────────┘ │
│                                                       │
│  Installed:                                          │
│  - Docker CE                                         │
│  - kind                                              │
│  - kubectl                                           │
│  - Helpful tools                                     │
│                                                       │
└───────────────────────────────────────────────────────┘
```

## Step 1: Update System

Start with a fresh system update:

```bash
# Update package list
sudo apt update

# Upgrade installed packages
sudo apt upgrade -y

# Install common dependencies
sudo apt install -y \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg \
  lsb-release \
  software-properties-common \
  bash-completion \
  vim \
  git \
  wget \
  jq \
  htop
```

**Why these packages?**
- **apt-transport-https**: Allows apt to retrieve packages via HTTPS
- **ca-certificates**: Common CA certificates for SSL/TLS
- **curl/wget**: Download tools
- **gnupg/lsb-release**: GPG keys and release info
- **bash-completion**: Tab completion for commands
- **vim/git**: Text editor and version control
- **jq**: JSON processor for parsing kubectl output
- **htop**: Resource monitoring

## Step 2: Install Docker

Install Docker CE (Community Edition):

```bash
# Remove old versions if any
sudo apt remove docker docker-engine docker.io containerd runc

# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add Docker repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Update package list
sudo apt update

# Install Docker CE
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify installation
docker --version
```

**Expected output:**
```
Docker version 24.0.7, build afdd53b
```

## Step 3: Configure Docker

Set up Docker for non-root usage and optimize settings:

```bash
# Add your user to docker group
sudo usermod -aG docker $USER

# Configure Docker daemon
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json > /dev/null <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "default-ulimits": {
    "nofile": {
      "Hard": 64000,
      "Name": "nofile",
      "Soft": 64000
    }
  }
}
EOF

# Enable and start Docker
sudo systemctl enable docker
sudo systemctl restart docker

# Log out and back in for group changes to take effect
# Or use: newgrp docker

# Verify Docker works without sudo
docker ps
```

**Docker configuration explained:**
- **log-driver/log-opts**: Limits log file size to prevent disk fill
- **storage-driver: overlay2**: Efficient storage driver
- **nofile ulimit**: Increases file descriptor limit for containers

**Important:** Log out and back in (or run `newgrp docker`) for group membership to take effect.

## Step 4: Install kubectl

Install kubectl for cluster management:

```bash
# Download the latest stable version
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Validate the binary (optional but recommended)
curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check

# Install kubectl
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Remove downloaded files
rm kubectl kubectl.sha256

# Verify installation
kubectl version --client

# Enable bash completion
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc

# Apply changes
source ~/.bashrc
```

**kubectl setup benefits:**
- Global installation accessible from anywhere
- Bash completion for easier command typing
- Alias `k` for quick access

## Step 5: Install kind

Install kind CLI:

```bash
# Download kind binary
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64

# Make it executable
chmod +x ./kind

# Move to system path
sudo mv ./kind /usr/local/bin/kind

# Verify installation
kind version

# Enable bash completion for kind
kind completion bash | sudo tee /etc/bash_completion.d/kind > /dev/null

# Apply changes
source ~/.bashrc
```

**Expected output:**
```
kind v0.20.0 go1.20.4 linux/amd64
```

## Step 6: Create kind Configuration

Create a directory for kind configurations:

```bash
# Create configs directory
mkdir -p ~/kind-configs
cd ~/kind-configs

# Create single-node development cluster config
cat > dev-single.yaml <<'EOF'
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
  - containerPort: 30001
    hostPort: 30001
    protocol: TCP
EOF

# Create multi-node development cluster config
cat > dev-multi.yaml <<'EOF'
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
- role: worker
EOF

# Create minimal config for quick testing
cat > minimal.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: test
nodes:
- role: control-plane
EOF
```

**Configuration files explained:**

1. **dev-single.yaml**: Single-node cluster with port mappings for ingress
2. **dev-multi.yaml**: Multi-node cluster for testing scheduling and scaling
3. **minimal.yaml**: Fastest cluster for quick tests

## Step 7: Create Your First Cluster

Create a development cluster:

```bash
# Create single-node cluster
kind create cluster --config=dev-single.yaml

# This takes 1-2 minutes
```

**What happens during creation:**
1. Pulls kindest/node image (~300MB, first time only)
2. Creates Docker container as Kubernetes node
3. Initializes Kubernetes control plane
4. Installs CNI (kindnet)
5. Installs CoreDNS
6. Installs local storage class
7. Configures kubectl context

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
You can now use your cluster with:

kubectl cluster-info --context kind-dev

Have a question, bug, or feature request? Let us know! https://kind.sigs.k8s.io/#community 🙂
```

## Step 8: Verify Cluster

Check cluster status:

```bash
# View cluster info
kubectl cluster-info

# Check nodes
kubectl get nodes

# Check system pods
kubectl get pods -n kube-system

# Get all resources across all namespaces
kubectl get all -A

# Check Docker containers
docker ps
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

$ docker ps
CONTAINER ID   IMAGE                  COMMAND                  CREATED        STATUS       PORTS                                                NAMES
abc123def456   kindest/node:v1.28.0   "/usr/local/bin/entr…"   2 minutes ago  Up 2 minutes 0.0.0.0:80->80/tcp, 0.0.0.0:443->443/tcp...   dev-control-plane
```

Perfect! All components are running.

## Step 9: Deploy Test Application

Deploy nginx to test the cluster:

```bash
# Create test namespace
kubectl create namespace test

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine -n test

# Expose as service
kubectl expose deployment nginx --port=80 --target-port=80 --type=NodePort -n test

# Check deployment
kubectl get all -n test

# Get the NodePort
kubectl get svc nginx -n test
```

**Test the application:**
```bash
# Get the assigned NodePort
NODE_PORT=$(kubectl get svc nginx -n test -o jsonpath='{.spec.ports[0].nodePort}')

# Access nginx (works because of port mappings)
curl http://localhost:$NODE_PORT

# Should see nginx welcome page HTML
```

## Step 10: Install Ingress Controller

Install NGINX Ingress for HTTP routing:

```bash
# Install ingress-nginx
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait for ingress controller to be ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s

# Verify installation
kubectl get pods -n ingress-nginx
```

**Create test ingress:**
```bash
# Create a simple web service
kubectl create deployment web --image=nginx:alpine -n test
kubectl expose deployment web --port=80 -n test

# Create ingress resource
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  namespace: test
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

# Test ingress (works because port 80 is mapped)
curl http://localhost
```

## Step 11: Set Up Local Registry (Optional)

Create a local Docker registry for faster image loading:

```bash
# Create registry container
docker run -d --restart=always -p 5000:5000 --name kind-registry registry:2

# Connect registry to kind network
docker network connect kind kind-registry

# Configure kind to use the registry
# Note: This should be done before cluster creation for best results
# For existing cluster, you can still use it with full path

# Test registry
docker tag nginx:alpine localhost:5000/nginx:alpine
docker push localhost:5000/nginx:alpine

# Use in Kubernetes
kubectl run nginx-local --image=localhost:5000/nginx:alpine -n test
```

**Benefits of local registry:**
- Faster image pulls
- No rate limiting
- Works offline
- Ideal for development

## Step 12: Working with Multiple Clusters

kind makes it easy to run multiple clusters:

```bash
# Create minimal test cluster
kind create cluster --name test --config=minimal.yaml

# List all clusters
kind get clusters

# Get kubeconfig for specific cluster
kind get kubeconfig --name test

# Switch between clusters
kubectl config use-context kind-dev
kubectl config use-context kind-test

# View current context
kubectl config current-context

# Delete a cluster
kind delete cluster --name test
```

**Use cases for multiple clusters:**
- Testing different Kubernetes versions
- Isolating different projects
- Testing upgrades
- Experimenting without affecting main cluster

## Step 13: Loading Local Images

Load locally built images into kind:

```bash
# Build an image
docker build -t myapp:v1 .

# Load into kind cluster
kind load docker-image myapp:v1 --name dev

# Verify image is in cluster
docker exec -it dev-control-plane crictl images | grep myapp

# Deploy the image
kubectl run myapp --image=myapp:v1 --image-pull-policy=Never -n test

# Check pod
kubectl get pod myapp -n test
```

**Why load images?**
- Faster than pushing to registry
- Works offline
- Perfect for development iterations
- No registry setup needed

## Step 14: Persistent Storage

Test persistent volumes:

```bash
# Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: test
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: standard
EOF

# Check PVC
kubectl get pvc -n test

# Create pod using PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: test
spec:
  containers:
  - name: test
    image: nginx:alpine
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: test-pvc
EOF

# Write data to volume
kubectl exec -it test-pod -n test -- sh -c "echo 'Hello kind' > /data/test.txt"

# Verify data
kubectl exec -it test-pod -n test -- cat /data/test.txt
```

kind includes a default StorageClass that works out of the box!

## Step 15: Useful Helper Scripts

Create helper scripts for common tasks:

```bash
# Create scripts directory
mkdir -p ~/kind-scripts

# Quick cluster creation script
cat > ~/kind-scripts/kind-create.sh <<'EOF'
#!/bin/bash
CLUSTER_NAME="${1:-dev}"
CONFIG="${2:-$HOME/kind-configs/dev-single.yaml}"

echo "Creating kind cluster: $CLUSTER_NAME"
kind create cluster --name "$CLUSTER_NAME" --config "$CONFIG"
echo "Cluster created successfully!"
kubectl cluster-info
EOF

# Cluster deletion script
cat > ~/kind-scripts/kind-delete.sh <<'EOF'
#!/bin/bash
CLUSTER_NAME="${1:-dev}"

echo "Deleting kind cluster: $CLUSTER_NAME"
kind delete cluster --name "$CLUSTER_NAME"
echo "Cluster deleted successfully!"
EOF

# Status check script
cat > ~/kind-scripts/kind-status.sh <<'EOF'
#!/bin/bash
echo "=== kind Clusters ==="
kind get clusters
echo ""
echo "=== Docker Containers ==="
docker ps --filter "label=io.x-k8s.kind.cluster"
echo ""
echo "=== kubectl Context ==="
kubectl config current-context
echo ""
echo "=== Nodes ==="
kubectl get nodes
echo ""
echo "=== System Pods ==="
kubectl get pods -n kube-system
EOF

# Make scripts executable
chmod +x ~/kind-scripts/*.sh

# Add to PATH (optional)
echo 'export PATH="$HOME/kind-scripts:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Use the scripts:**
```bash
# Create cluster
kind-create.sh myproject

# Check status
kind-status.sh

# Delete cluster
kind-delete.sh myproject
```

## Daily Development Workflow

### Starting Your Day

```bash
# Check if cluster exists
kind get clusters

# If not, create it
kind create cluster --config=~/kind-configs/dev-single.yaml

# Verify it's working
kubectl get nodes
```

### Development Loop

```bash
# 1. Make code changes
# 2. Build Docker image
docker build -t myapp:dev .

# 3. Load into kind
kind load docker-image myapp:dev

# 4. Deploy/update application
kubectl apply -f k8s/deployment.yaml

# 5. Check logs
kubectl logs -f deployment/myapp

# 6. Test
kubectl port-forward svc/myapp 8080:80
curl http://localhost:8080

# 7. Iterate - go back to step 1
```

### End of Day

```bash
# Option 1: Keep cluster running
# (kind clusters are lightweight)

# Option 2: Delete cluster
kind delete cluster --name dev

# Docker cleanup (if needed)
docker system prune -f
```

## Resource Management

### Monitor Resources

```bash
# Check Docker stats
docker stats

# Check system resources
htop

# Check disk usage
df -h
docker system df

# Check kind cluster resource usage
kubectl top nodes
kubectl top pods -A
```

### Clean Up Resources

```bash
# Remove unused images
docker image prune -a -f

# Remove stopped containers
docker container prune -f

# Remove unused volumes
docker volume prune -f

# Full cleanup
docker system prune -a -f --volumes

# Remove all kind clusters
kind delete clusters --all
```

## Troubleshooting

### Issue: Docker Permission Denied

**Symptom:**
```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solution:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, or:
newgrp docker

# Verify
docker ps
```

### Issue: Port Already in Use

**Symptom:**
```
ERROR: failed to create cluster: failed to bind port 80
```

**Solution:**
```bash
# Check what's using the port
sudo lsof -i :80
sudo netstat -tlnp | grep :80

# Stop the service or change kind port mapping
# Edit config to use different host port:
# hostPort: 8080  # instead of 80
```

### Issue: Cluster Creation Fails

**Symptom:**
```
ERROR: failed to create cluster: ...
```

**Solutions:**
```bash
# Check Docker is running
sudo systemctl status docker

# Check Docker logs
journalctl -u docker -n 50

# Restart Docker
sudo systemctl restart docker

# Try again with verbose output
kind create cluster --verbosity=5

# Check disk space
df -h

# Clean up if needed
docker system prune -a -f
```

### Issue: Cannot Pull Images

**Symptom:**
```
Failed to pull image: ... connection timeout
```

**Solutions:**
```bash
# Check internet connectivity
ping -c 3 google.com

# Check DNS resolution
nslookup docker.io

# Configure Docker proxy (if behind proxy)
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf <<EOF
[Service]
Environment="HTTP_PROXY=http://proxy:port"
Environment="HTTPS_PROXY=http://proxy:port"
Environment="NO_PROXY=localhost,127.0.0.1"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

### Issue: Pods Stuck in Pending

**Symptom:**
```bash
$ kubectl get pods
NAME    READY   STATUS    RESTARTS   AGE
mypod   0/1     Pending   0          5m
```

**Solutions:**
```bash
# Check pod events
kubectl describe pod mypod

# Common causes:
# 1. Insufficient resources
kubectl top nodes

# 2. Image pull issues
kubectl get events --sort-by='.lastTimestamp'

# 3. Node issues
kubectl get nodes
kubectl describe node dev-control-plane
```

### Issue: kind Cluster Doesn't Start After Reboot

**Symptom:**
Cluster missing after system reboot

**Solution:**
```bash
# kind containers don't auto-restart
# Check if container exists but stopped
docker ps -a | grep kind

# If exists, start it
docker start dev-control-plane

# Verify cluster
kubectl get nodes

# If doesn't exist, recreate cluster
kind create cluster --config=~/kind-configs/dev-single.yaml
```

## Performance Optimization

### Docker Configuration

```bash
# Optimize Docker daemon settings
sudo tee /etc/docker/daemon.json > /dev/null <<EOF
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "storage-driver": "overlay2",
  "max-concurrent-downloads": 10,
  "max-concurrent-uploads": 10,
  "default-ulimits": {
    "nofile": {
      "Hard": 64000,
      "Name": "nofile",
      "Soft": 64000
    }
  }
}
EOF

sudo systemctl restart docker
```

### System Optimization

```bash
# Increase file descriptor limits
sudo tee -a /etc/sysctl.conf > /dev/null <<EOF
fs.inotify.max_user_watches=524288
fs.inotify.max_user_instances=512
EOF

sudo sysctl -p

# Increase process limits
sudo tee -a /etc/security/limits.conf > /dev/null <<EOF
* soft nofile 65536
* hard nofile 65536
* soft nproc 32768
* hard nproc 32768
EOF
```

## Advanced Configurations

### Custom Kubernetes Version

```bash
# Use specific Kubernetes version
cat > custom-version.yaml <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: k8s-127
nodes:
- role: control-plane
  image: kindest/node:v1.27.0
EOF

kind create cluster --config=custom-version.yaml
```

### Multi-Node with Extra Configuration

```bash
cat > advanced.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: advanced
networking:
  apiServerAddress: "0.0.0.0"
  apiServerPort: 6443
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
nodes:
- role: control-plane
  image: kindest/node:v1.28.0
  extraMounts:
  - hostPath: ./data
    containerPath: /data
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
  - containerPort: 443
    hostPort: 443
- role: worker
  image: kindest/node:v1.28.0
- role: worker
  image: kindest/node:v1.28.0
EOF

kind create cluster --config=advanced.yaml
```

## Backup and Migration

### Export Cluster Configuration

```bash
# Export all resources
kubectl get all -A -o yaml > cluster-backup.yaml

# Export specific resources
kubectl get deploy,svc,ing -A -o yaml > app-backup.yaml

# Export ConfigMaps and Secrets
kubectl get cm,secret -A -o yaml > config-backup.yaml
```

### Restore to New Cluster

```bash
# Create new cluster
kind create cluster --name new-cluster

# Apply backed up resources
kubectl apply -f cluster-backup.yaml
kubectl apply -f app-backup.yaml
kubectl apply -f config-backup.yaml
```

## Integration with CI/CD

kind is perfect for CI/CD pipelines:

```bash
# Example CI script
#!/bin/bash
set -e

# Create cluster
kind create cluster --wait 5m

# Install dependencies
kubectl apply -f manifests/

# Wait for ready
kubectl wait --for=condition=ready pod -l app=myapp --timeout=2m

# Run tests
./run-tests.sh

# Cleanup
kind delete cluster
```

## Cleanup and Uninstall

### Remove Clusters

```bash
# Delete all clusters
kind delete clusters --all

# Verify
kind get clusters
docker ps
```

### Uninstall kind

```bash
# Remove binary
sudo rm /usr/local/bin/kind

# Remove completion
sudo rm /etc/bash_completion.d/kind
```

### Uninstall Docker (Optional)

```bash
# Stop Docker
sudo systemctl stop docker

# Remove Docker packages
sudo apt remove -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Remove data
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

# Remove repository
sudo rm /etc/apt/sources.list.d/docker.list
sudo rm /etc/apt/keyrings/docker.gpg
```

## Summary

You now have:
- ✅ Ubuntu system with Docker installed
- ✅ kind CLI tool installed
- ✅ kubectl configured
- ✅ Development cluster running
- ✅ Test application deployed
- ✅ Ingress controller installed
- ✅ Local registry (optional)
- ✅ Helper scripts for common tasks
- ✅ Complete development environment!

This setup provides a robust, performant kind environment perfect for serious Kubernetes development!

## Next Steps

1. **Deploy applications**: Test your real applications
2. **Try multi-node**: Test scheduling and scaling
3. **Integrate with CI/CD**: Automate testing
4. **Learn Kubernetes**: Perfect environment for learning
5. **Explore features**: Try different Kubernetes features

## Additional Resources

- [kind Documentation](https://kind.sigs.k8s.io/)
- [Docker Documentation](https://docs.docker.com/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
