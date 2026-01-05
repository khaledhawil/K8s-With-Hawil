# kind - Kubernetes IN Docker

## Overview

kind (Kubernetes IN Docker) is a tool for running local Kubernetes clusters using Docker containers as nodes. Originally designed for testing Kubernetes itself, kind has become one of the most popular tools for local development and CI/CD pipelines.

## What is kind?

kind is a lightweight tool that:
- Runs complete Kubernetes clusters in Docker containers
- Uses official Kubernetes binaries (not a modified distribution)
- Creates multi-node clusters in seconds
- Provides consistent environments across platforms
- Integrates perfectly with CI/CD systems
- Requires only Docker to run

**"Kubernetes made easy"** - kind gives you a real Kubernetes cluster on your laptop instantly.

## Key Characteristics

### Advantages
- **Extremely fast**: Clusters in under 60 seconds
- **Lightweight**: Minimal resource usage
- **Docker-only**: Single dependency
- **Real Kubernetes**: Uses official k8s binaries
- **Multi-node**: Create clusters with multiple nodes
- **CI/CD friendly**: Perfect for automated testing
- **Cross-platform**: Works on Linux, macOS, Windows
- **Reproducible**: Consistent clusters every time
- **No VM overhead**: Pure containers
- **Easy cleanup**: Delete cluster in seconds

### Disadvantages
- **Development only**: Not for production
- **Docker dependency**: Requires Docker
- **Limited persistence**: Not designed for long-term use
- **Network limitations**: Docker network constraints
- **No hardware access**: Can't test hardware features
- **Resource sharing**: Shares host resources
- **Single machine**: Can't span multiple machines
- **No cloud integration**: Local only

## When to Use kind

### Perfect For:
- Local development
- Testing and experimentation
- CI/CD pipelines
- Kubernetes learning
- Integration tests
- Quick prototypes
- Conference demos
- Workshop environments
- Testing Kubernetes operators
- Testing Helm charts
- Kubernetes feature testing

### Not Suitable For:
- Production workloads
- Long-running clusters
- Performance testing
- Load testing
- Hardware testing
- Multi-machine clusters
- Cloud provider features
- Persistent development (use k3s or minikube)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                         Docker Host                          │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐ │
│  │              kind Network (Docker Bridge)               │ │
│  │                                                          │ │
│  │  ┌──────────────────────────────────────────────┐      │ │
│  │  │    kind-control-plane Container              │      │ │
│  │  │  ┌─────────────────────────────────────┐    │      │ │
│  │  │  │  Full Kubernetes Control Plane:     │    │      │ │
│  │  │  │  - kube-apiserver                   │    │      │ │
│  │  │  │  - kube-controller-manager          │    │      │ │
│  │  │  │  - kube-scheduler                   │    │      │ │
│  │  │  │  - etcd                             │    │      │ │
│  │  │  │  - kubelet                          │    │      │ │
│  │  │  │  - containerd                       │    │      │ │
│  │  │  │  - CNI (kindnet)                    │    │      │ │
│  │  │  └─────────────────────────────────────┘    │      │ │
│  │  └──────────────────────────────────────────────┘      │ │
│  │                                                          │ │
│  │  ┌──────────────────┐  ┌──────────────────┐           │ │
│  │  │ kind-worker       │  │ kind-worker2      │           │ │
│  │  │ Container         │  │ Container         │           │ │
│  │  │ - kubelet         │  │ - kubelet         │           │ │
│  │  │ - containerd      │  │ - containerd      │           │ │
│  │  │ - kube-proxy      │  │ - kube-proxy      │           │ │
│  │  └──────────────────┘  └──────────────────┘           │ │
│  └──────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
          │                      │
          │  Port Mappings       │
          │  (LoadBalancer, etc) │
          ▼                      ▼
      Host Ports           Host Filesystem
```

### How kind Works

1. **Container as Nodes**: Each Kubernetes node runs in a Docker container
2. **Nested Containers**: Pods run as containers inside node containers (using containerd)
3. **Real Kubernetes**: Uses official Kubernetes binaries, not a fork
4. **systemd in containers**: Runs systemd inside containers to manage Kubernetes services
5. **Custom images**: Uses pre-built node images with Kubernetes pre-installed

## kind vs Other Local Tools

| Feature | kind | minikube | k3s | k3d | Docker Desktop |
|---------|------|----------|-----|-----|----------------|
| **Speed** | Very Fast | Slow | Fast | Very Fast | Medium |
| **Multi-node** | Yes | Yes (slow) | No (single) | Yes | No |
| **Resource Usage** | Low | Medium-High | Low | Low | Medium |
| **Dependencies** | Docker only | VM or Docker | None | Docker | Docker |
| **CI/CD** | Excellent | Poor | Good | Excellent | Good |
| **Learning Curve** | Easy | Medium | Easy | Easy | Very Easy |
| **Production-like** | Yes | Yes | Yes | Yes | No |
| **Official K8s** | Yes | Yes | No (fork) | No (fork) | Yes |
| **Cluster Creation** | < 1 min | 2-5 min | < 1 min | < 1 min | Included |
| **Best For** | Testing/CI | All purposes | Production | Testing/CI | Desktop dev |

## Installation

### Linux
```bash
# Download binary
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Or use package manager
# Arch
sudo pacman -S kind

# Homebrew (Linux)
brew install kind
```

### macOS
```bash
# Homebrew
brew install kind

# Or download binary
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-darwin-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Windows
```powershell
# Chocolatey
choco install kind

# Or download binary
curl.exe -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.20.0/kind-windows-amd64
Move-Item .\kind-windows-amd64.exe c:\some-dir-in-your-PATH\kind.exe
```

## Basic Usage

### Create Simple Cluster
```bash
# Create cluster (default name: kind)
kind create cluster

# Create with custom name
kind create cluster --name my-cluster

# Create with specific Kubernetes version
kind create cluster --name k8s-1-28 --image kindest/node:v1.28.0
```

### Interact with Cluster
```bash
# Get kubeconfig
kind get kubeconfig --name my-cluster

# kind automatically sets kubectl context
kubectl cluster-info --context kind-my-cluster

# List nodes
kubectl get nodes
```

### Delete Cluster
```bash
# Delete cluster
kind delete cluster --name my-cluster

# Delete all clusters
kind delete clusters --all
```

### List Clusters
```bash
kind get clusters
```

## Configuration File

### Single Node Cluster
```yaml
# config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
```

### Multi-Node Cluster
```yaml
# multi-node-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker
```

### HA Control Plane
```yaml
# ha-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: control-plane
- role: control-plane
- role: worker
- role: worker
```

### With Port Mappings
```yaml
# port-mapping-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 30000
    hostPort: 30000
    protocol: TCP
  - containerPort: 30001
    hostPort: 30001
    protocol: TCP
- role: worker
```

### With Extra Mounts
```yaml
# mounts-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraMounts:
  - hostPath: /path/on/host
    containerPath: /path/in/node
  - hostPath: ./app
    containerPath: /app
```

### Full Featured Configuration
```yaml
# advanced-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: dev-cluster
networking:
  apiServerAddress: "0.0.0.0"
  apiServerPort: 6443
  podSubnet: "10.244.0.0/16"
  serviceSubnet: "10.96.0.0/12"
  disableDefaultCNI: false
  kubeProxyMode: "iptables"
nodes:
- role: control-plane
  image: kindest/node:v1.28.0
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
  extraMounts:
  - hostPath: ./manifests
    containerPath: /manifests
  kubeadmConfigPatches:
  - |
    kind: ClusterConfiguration
    apiServer:
      extraArgs:
        enable-admission-plugins: NodeRestriction,PodSecurityPolicy
- role: worker
  image: kindest/node:v1.28.0
- role: worker
  image: kindest/node:v1.28.0
```

### Create from Config
```bash
kind create cluster --config=config.yaml
```

## LoadBalancer Support

kind includes MetalLB-like support for LoadBalancer services:

```bash
# Install cloud-provider-kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/cloud-provider-kind/main/releases/cloud-provider-kind.yaml
```

Or use the built-in support (kind v0.20+):
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "127.0.0.1"
```

## Ingress Controller Setup

### Install NGINX Ingress Controller
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

### kind Config for Ingress
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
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
```

## Docker Registry Integration

### Local Registry Setup
```bash
# Create registry
docker run -d --restart=always -p 5000:5000 --name kind-registry registry:2

# Connect registry to kind network
docker network connect kind kind-registry

# Create cluster with registry
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
containerdConfigPatches:
- |-
  [plugins."io.containerd.grpc.v1.cri".registry.mirrors."localhost:5000"]
    endpoint = ["http://kind-registry:5000"]
EOF
```

### Push and Pull from Registry
```bash
# Tag image
docker tag my-image:latest localhost:5000/my-image:latest

# Push to registry
docker push localhost:5000/my-image:latest

# Use in Kubernetes
kubectl create deployment test --image=localhost:5000/my-image:latest
```

## Loading Images

### Load from Docker
```bash
# Build image
docker build -t my-app:v1 .

# Load into kind
kind load docker-image my-app:v1 --name my-cluster

# Use in pod
kubectl run test --image=my-app:v1 --image-pull-policy=Never
```

### Load from Archive
```bash
# Save image
docker save my-app:v1 -o my-app.tar

# Load into kind
kind load image-archive my-app.tar --name my-cluster
```

## CI/CD Integration

### GitHub Actions
```yaml
# .github/workflows/test.yml
name: Test
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Create k8s cluster
      uses: helm/kind-action@v1.8.0
      with:
        cluster_name: test-cluster
        node_image: kindest/node:v1.28.0
        wait: 300s
    
    - name: Cluster info
      run: |
        kubectl cluster-info
        kubectl get nodes
    
    - name: Deploy application
      run: |
        kubectl apply -f k8s/
        kubectl wait --for=condition=ready pod -l app=myapp --timeout=120s
    
    - name: Run tests
      run: |
        kubectl run test --image=busybox --restart=Never -- sh -c "sleep 5"
```

### GitLab CI
```yaml
# .gitlab-ci.yml
test:
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - apk add --no-cache curl
    - curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
    - chmod +x ./kind
    - ./kind create cluster
    - curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    - chmod +x kubectl
  script:
    - ./kubectl cluster-info
    - ./kubectl apply -f k8s/
    - ./kubectl wait --for=condition=ready pod -l app=myapp --timeout=120s
```

### Jenkins Pipeline
```groovy
pipeline {
    agent any
    stages {
        stage('Create Cluster') {
            steps {
                sh 'kind create cluster --name test'
            }
        }
        stage('Deploy') {
            steps {
                sh 'kubectl apply -f k8s/'
                sh 'kubectl wait --for=condition=ready pod -l app=myapp --timeout=120s'
            }
        }
        stage('Test') {
            steps {
                sh './run-tests.sh'
            }
        }
    }
    post {
        always {
            sh 'kind delete cluster --name test'
        }
    }
}
```

## Testing Scenarios

### Testing Helm Charts
```bash
# Create cluster
kind create cluster

# Install chart
helm install myapp ./myapp-chart

# Test
helm test myapp

# Cleanup
kind delete cluster
```

### Testing Operators
```bash
# Create cluster
kind create cluster --config=operator-test-config.yaml

# Install operator
kubectl apply -f operator/

# Create CR
kubectl apply -f examples/my-resource.yaml

# Verify
kubectl get myresources

# Cleanup
kind delete cluster
```

### Testing Network Policies
```bash
# Create multi-node cluster
kind create cluster --config=multi-node.yaml

# Install Calico (for network policies)
kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

# Apply network policies
kubectl apply -f network-policies/

# Test connectivity
kubectl run test-1 --image=busybox --rm -it -- sh
```

## Development Workflow

### Quick Development Loop
```bash
# 1. Create cluster
kind create cluster --name dev

# 2. Load local image
docker build -t myapp:dev .
kind load docker-image myapp:dev --name dev

# 3. Deploy
kubectl apply -f k8s/deployment.yaml

# 4. Test
kubectl port-forward svc/myapp 8080:80

# 5. Make changes and rebuild
docker build -t myapp:dev .
kind load docker-image myapp:dev --name dev
kubectl rollout restart deployment/myapp

# 6. When done
kind delete cluster --name dev
```

### Hot Reload with Tilt
```python
# Tiltfile
k8s_yaml('k8s/deployment.yaml')

docker_build('myapp', '.')

k8s_resource('myapp', port_forwards='8080:80')
```

```bash
# Start Tilt
tilt up
```

## Common Use Cases

### 1. Local Development
```bash
# Quick cluster for testing
kind create cluster

# Deploy your app
kubectl apply -f app/

# Port forward to access
kubectl port-forward svc/myapp 8080:80
```

### 2. Testing Multiple Versions
```bash
# Create cluster with K8s 1.27
kind create cluster --name k8s-127 --image kindest/node:v1.27.0

# Test your app
kubectl apply -f app/

# Create cluster with K8s 1.28
kind create cluster --name k8s-128 --image kindest/node:v1.28.0

# Test again
kubectl apply -f app/

# Compare results
```

### 3. Workshop Environment
```bash
# Create identical clusters for students
for i in {1..20}; do
  kind create cluster --name student-$i --config workshop-config.yaml
done

# Each student gets their own cluster
kind get kubeconfig --name student-1 > student-1-kubeconfig.yaml
```

### 4. Feature Testing
```bash
# Create cluster with feature gate enabled
cat <<EOF | kind create cluster --config=-
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
featureGates:
  "EphemeralContainers": true
  "GracefulNodeShutdown": true
EOF

# Test the feature
kubectl debug ...
```

## Troubleshooting

### Check Cluster Status
```bash
# List clusters
kind get clusters

# Get cluster info
docker ps -a | grep kind

# Check node logs
docker logs kind-control-plane
```

### Common Issues

**Issue: Cluster creation fails**
```bash
# Check Docker
docker ps

# Check disk space
df -h

# Try with verbose output
kind create cluster --verbosity=5

# Common causes:
# - Docker not running
# - Insufficient disk space
# - Port conflicts
# - Old kind version
```

**Issue: Can't access services**
```bash
# Check port mappings
docker port kind-control-plane

# Use port-forward instead
kubectl port-forward svc/myapp 8080:80

# Or use NodePort with extraPortMappings in config
```

**Issue: Images not found**
```bash
# Make sure to load images
kind load docker-image myimage:tag

# Or use imagePullPolicy: Never
kubectl run test --image=myimage:tag --image-pull-policy=Never
```

### Reset Everything
```bash
# Delete all kind clusters
kind delete clusters --all

# Remove Docker networks
docker network prune

# Remove kind images
docker rmi $(docker images -q 'kindest/node')
```

## Resource Requirements

### Minimal
- **Single node**: 2GB RAM, 2 CPUs
- **Docker**: 4GB allocated to Docker

### Recommended
- **Multi-node**: 4-8GB RAM, 4 CPUs
- **Docker**: 8GB+ allocated to Docker

### CI/CD
- **GitHub Actions**: Free tier works fine
- **GitLab CI**: Docker-in-Docker enabled
- **Jenkins**: Dedicated node recommended

## Best Practices

### 1. Use Configuration Files
```bash
# Don't rely on CLI flags
kind create cluster --config=cluster-config.yaml
```

### 2. Name Your Clusters
```bash
# Avoid default name
kind create cluster --name myproject-dev
```

### 3. Version Pin Kubernetes
```yaml
nodes:
- role: control-plane
  image: kindest/node:v1.28.0  # Specific version
```

### 4. Clean Up Regularly
```bash
# Delete old clusters
kind delete cluster --name old-test

# Prune Docker
docker system prune
```

### 5. Use Local Registry for Speed
```bash
# Set up once, reuse always
# Much faster than loading images
```

### 6. Mount Local Code
```yaml
extraMounts:
- hostPath: ./src
  containerPath: /app/src
```

### 7. Resource Limits in Docker
```bash
# Don't let kind consume all resources
# Set Docker resource limits
```

## Available Kubernetes Versions

```bash
# List available versions
curl -s https://hub.docker.com/v2/repositories/kindest/node/tags/ | jq -r '.results[].name' | grep -v latest

# Common versions
kindest/node:v1.28.0
kindest/node:v1.27.3
kindest/node:v1.26.6
kindest/node:v1.25.11
```

## Files in This Directory

- [vagrant-dev.md](vagrant-dev.md) - kind in Vagrant VM (isolated development)
- [vagrant-prod.md](vagrant-prod.md) - Multiple kind clusters in Vagrant
- [multipass-dev.md](multipass-dev.md) - kind in Multipass VM
- [multipass-prod.md](multipass-prod.md) - kind cluster farm with Multipass
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) - kind on Ubuntu VM
- [ubuntu-vm-prod.md](ubuntu-vm-prod.md) - kind with CI/CD setup on Ubuntu
- [comparison.md](comparison.md) - kind vs other tools, advanced patterns

## Quick Decision Guide

```
Should I use kind?
│
├─ Need local K8s quickly? → YES
├─ CI/CD testing? → YES
├─ Testing Helm charts? → YES
├─ Testing operators? → YES
├─ Learning Kubernetes? → YES (great choice)
├─ Conference demo? → YES
├─ Production use? → NO (use real cluster)
├─ Long-term dev? → MAYBE (consider k3s/minikube)
├─ Performance testing? → NO (use real cluster)
└─ Don't have Docker? → NO (can't use kind)
```

## Why Choose kind?

Choose kind for:
- **Speed**: Fastest way to get a K8s cluster
- **Simplicity**: One dependency (Docker)
- **Real Kubernetes**: Not a fork or modified version
- **CI/CD**: Perfect for automated testing
- **Development**: Quick iteration cycles
- **Testing**: Multiple clusters, multiple versions
- **Learning**: Easy setup, focus on K8s not infrastructure
- **Cost**: Free, runs on any machine

kind is the perfect tool for local Kubernetes development and testing!
