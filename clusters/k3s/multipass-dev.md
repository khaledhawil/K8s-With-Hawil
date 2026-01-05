# k3s in Multipass VM - Development Setup

## Overview

This guide shows you how to deploy k3s in a Multipass VM. Multipass provides ultra-fast Ubuntu VMs with cloud-init support, making it perfect for quick k3s cluster creation. You'll have a fully functional Kubernetes cluster in under 2 minutes!

## Why k3s in Multipass?

### Perfect Combination:
- **k3s**: Lightweight Kubernetes (~500MB RAM)
- **Multipass**: Fast Ubuntu VMs (30-second launch)
- **Result**: Kubernetes in under 2 minutes total

### Use Cases:
- Rapid prototyping
- Quick testing
- Disposable dev environments
- Learning Kubernetes
- CI/CD experiments
- Team development consistency

### Advantages:
- **Blazing fast**: Full cluster in ~2 minutes
- **Lightweight**: Both k3s and Multipass are minimal
- **Simple**: Clean, easy commands
- **Cloud-init**: Automated provisioning
- **Cross-platform**: Linux, macOS, Windows

## Prerequisites

### Required Software

**Install Multipass:**
```bash
# Ubuntu/Linux
sudo snap install multipass

# macOS
brew install multipass

# Windows
choco install multipass
# Or download from: https://multipass.run/download/windows
```

**Install kubectl on host:**
```bash
# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# macOS
brew install kubectl

# Windows
choco install kubernetes-cli
```

### System Requirements

**Minimum:**
- 4GB RAM on host
- 10GB free disk space
- 2 CPU cores

**Recommended:**
- 8GB+ RAM on host
- 20GB+ free disk space
- 4+ CPU cores

## Architecture

```
┌───────────────────────────────────────────────────────┐
│                  Host Machine                          │
│                                                         │
│  ┌──────────────────────────────────────────────────┐ │
│  │      Multipass VM (k3s-dev)                      │ │
│  │                                                   │ │
│  │  ┌───────────────────────────────────────────┐  │ │
│  │  │         k3s Server Process                │  │ │
│  │  │  Single Binary, Single Systemd Service    │  │ │
│  │  │                                           │  │ │
│  │  │  Contains:                                │  │ │
│  │  │  - API Server                             │  │ │
│  │  │  - Controller Manager                     │  │ │
│  │  │  - Scheduler                              │  │ │
│  │  │  - Embedded etcd                          │  │ │
│  │  │  - Kubelet                                │  │ │
│  │  │  - Flannel CNI                            │  │ │
│  │  │  - CoreDNS                                │  │ │
│  │  │  - Local Path Provisioner                 │  │ │
│  │  └───────────────────────────────────────────┘  │ │
│  │                                                   │ │
│  │  Ubuntu 22.04 (cloud-init provisioned)           │ │
│  │  Automatically configured and ready!              │ │
│  └──────────────────────────────────────────────────┘ │
│            │                                           │
│            │ Direct IP access, file mounts             │
└────────────┴───────────────────────────────────────────┘
```

## Step 1: Create cloud-init Configuration

Create a cloud-init file that will automatically install and configure k3s:

```bash
# Create project directory
mkdir -p ~/k3s-multipass-dev
cd ~/k3s-multipass-dev

# Create cloud-init configuration
cat > cloud-init.yaml <<'EOF'
#cloud-config

# Update and upgrade packages
package_update: true
package_upgrade: true

# Install basic tools
packages:
  - curl
  - vim
  - git
  - htop
  - jq

# Install k3s automatically
runcmd:
  - echo "=== Installing k3s ==="
  - curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644 --disable traefik
  
  # Wait for k3s to be ready
  - |
    until systemctl is-active --quiet k3s; do
      echo "Waiting for k3s service..."
      sleep 2
    done
  
  # Wait for node to be ready
  - |
    until kubectl get nodes 2>/dev/null | grep -q Ready; do
      echo "Waiting for node to be ready..."
      sleep 2
    done
  
  # Create directory for kubeconfig export
  - mkdir -p /home/ubuntu/k3s-config
  - cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/k3s-config/kubeconfig
  - chown -R ubuntu:ubuntu /home/ubuntu/k3s-config
  
  # Create helper script
  - |
    cat > /home/ubuntu/get-kubeconfig.sh <<'SCRIPT'
    #!/bin/bash
    INSTANCE_IP=$(ip -4 addr show dev enp0s2 | grep -oP '(?<=inet\s)\d+(\.\d+){3}')
    sed "s/127.0.0.1/$INSTANCE_IP/" /etc/rancher/k3s/k3s.yaml
    SCRIPT
  
  - chmod +x /home/ubuntu/get-kubeconfig.sh
  - chown ubuntu:ubuntu /home/ubuntu/get-kubeconfig.sh

# Final message
final_message: |
  ====================================
  k3s Installation Complete!
  ====================================
  
  k3s version: $(k3s --version | head -1)
  
  Cluster Status:
  $(kubectl get nodes)
  
  System Pods:
  $(kubectl get pods -n kube-system)
  
  To get kubeconfig for host access:
    multipass exec k3s-dev -- ./get-kubeconfig.sh > kubeconfig
  
  Or access directly:
    multipass shell k3s-dev
  
  ====================================
EOF
```

**Understanding cloud-init:**
- **package_update/upgrade**: Updates system packages
- **packages**: Installs helpful tools
- **runcmd**: Runs commands to install k3s
- **--write-kubeconfig-mode 644**: Makes kubeconfig readable
- **--disable traefik**: Disables default ingress (can enable if needed)
- **Helper script**: Generates kubeconfig with correct IP

## Step 2: Launch Multipass Instance

Create the Multipass instance with k3s pre-installed:

```bash
# Launch instance with cloud-init
multipass launch --name k3s-dev \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init.yaml \
  22.04

# This takes 1-2 minutes
```

**What happens:**
1. Downloads Ubuntu 22.04 image (first time only, ~500MB)
2. Creates VM with 2 CPUs, 2GB RAM, 10GB disk
3. Applies cloud-init configuration
4. Installs k3s automatically
5. Configures k3s with proper permissions
6. Creates helper scripts

**Parameters explained:**
- `--name k3s-dev`: Instance name
- `--cpus 2`: Number of CPU cores
- `--memory 2G`: RAM allocation (2GB is plenty for k3s)
- `--disk 10G`: Disk size
- `--cloud-init`: Path to cloud-init file
- `22.04`: Ubuntu version

**Expected output:**
```
Launched: k3s-dev
```

## Step 3: Verify Installation

Check the instance and k3s status:

```bash
# List instances
multipass list

# Should show:
# Name      State    IPv4           Image
# k3s-dev   Running  10.x.x.x       Ubuntu 22.04 LTS

# Get instance info
multipass info k3s-dev

# Shell into instance
multipass shell k3s-dev
```

**Inside the instance:**
```bash
# Check k3s service
sudo systemctl status k3s

# Check k3s version
k3s --version

# Check cluster
kubectl get nodes

# Expected output:
# NAME      STATUS   ROLES                  AGE   VERSION
# k3s-dev   Ready    control-plane,master   2m    v1.28.5+k3s1

# Check system pods
kubectl get pods -n kube-system

# Exit back to host
exit
```

Perfect! k3s is running.

## Step 4: Access Cluster from Host

Get the kubeconfig and use kubectl from your host machine:

```bash
# Get kubeconfig with correct IP address
multipass exec k3s-dev -- ./get-kubeconfig.sh > kubeconfig

# Set KUBECONFIG environment variable
export KUBECONFIG=$(pwd)/kubeconfig

# Or copy to standard location
mkdir -p ~/.kube
cp kubeconfig ~/.kube/k3s-dev-config
export KUBECONFIG=~/.kube/k3s-dev-config

# Verify access from host
kubectl get nodes

# Expected output:
# NAME      STATUS   ROLES                  AGE   VERSION
# k3s-dev   Ready    control-plane,master   3m    v1.28.5+k3s1

# Check cluster info
kubectl cluster-info

# Check all resources
kubectl get all -A
```

Excellent! You can now manage the cluster from your host machine.

## Step 5: Deploy Test Application

Deploy nginx to verify everything works:

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine -n demo --replicas=2

# Expose as service
kubectl expose deployment nginx --port=80 --type=ClusterIP -n demo

# Check deployment
kubectl get all -n demo

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=nginx -n demo --timeout=60s

# Expected output:
# NAME                         READY   STATUS    RESTARTS   AGE
# pod/nginx-7c5ddbdf54-xxxxx   1/1     Running   0          30s
# pod/nginx-7c5ddbdf54-yyyyy   1/1     Running   0          30s
```

## Step 6: Test the Application

Test the deployed nginx:

```bash
# Test from within cluster
kubectl run curl-test --image=curlimages/curl:8.1.0 --rm -it --restart=Never -n demo -- \
  curl http://nginx.demo.svc.cluster.local

# Should see nginx welcome page HTML

# Or port-forward to host
kubectl port-forward -n demo svc/nginx 8080:80 &

# Test from host
curl http://localhost:8080

# Stop port-forward
kill %1
```

## Step 7: Test Persistent Storage

k3s includes local-path-provisioner by default:

```bash
# Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data-pvc
  namespace: demo
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
EOF

# Check PVC - should be Bound
kubectl get pvc -n demo

# Create pod using PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: data-pod
  namespace: demo
spec:
  containers:
  - name: app
    image: busybox
    command: ["sh", "-c", "echo 'Hello from k3s' > /data/message.txt && sleep 3600"]
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: data-pvc
EOF

# Wait for pod
kubectl wait --for=condition=ready pod/data-pod -n demo --timeout=60s

# Verify data persistence
kubectl exec data-pod -n demo -- cat /data/message.txt
```

Storage works perfectly!

## Step 8: Install NGINX Ingress (Optional)

Install NGINX Ingress Controller for HTTP routing:

```bash
# Install ingress-nginx
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.1/deploy/static/provider/baremetal/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Check ingress pods
kubectl get pods -n ingress-nginx
```

**Create test ingress:**
```bash
# Create web deployment and service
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
  - host: web.k3s.local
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

# Get instance IP
INSTANCE_IP=$(multipass info k3s-dev | grep IPv4 | awk '{print $2}')

# Get ingress NodePort
INGRESS_PORT=$(kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.spec.ports[0].nodePort}')

# Test ingress
curl -H "Host: web.k3s.local" http://${INSTANCE_IP}:${INGRESS_PORT}
```

## Step 9: Working with Files

Transfer files between host and instance:

```bash
# Transfer file to instance
echo "apiVersion: v1" > test-config.yaml
multipass transfer test-config.yaml k3s-dev:

# Transfer file from instance
multipass transfer k3s-dev:/etc/rancher/k3s/k3s.yaml ./k3s-original.yaml

# Mount directory (persistent mount)
mkdir -p ~/k3s-shared
multipass mount ~/k3s-shared k3s-dev:/home/ubuntu/shared

# Now files in ~/k3s-shared are accessible in VM at /home/ubuntu/shared

# Unmount when done
multipass umount k3s-dev
```

**Use mounted directory for development:**
```bash
# Create deployment on host
cat > ~/k3s-shared/deployment.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: myapp
        image: nginx:alpine
        ports:
        - containerPort: 80
EOF

# Apply from instance
multipass exec k3s-dev -- kubectl apply -f /home/ubuntu/shared/deployment.yaml
```

## Step 10: Multiple Instances

Create multiple k3s clusters for different projects:

```bash
# Create another cluster
multipass launch --name k3s-test \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init.yaml \
  22.04

# Get its kubeconfig
multipass exec k3s-test -- ./get-kubeconfig.sh > kubeconfig-test

# Switch between clusters
export KUBECONFIG=$(pwd)/kubeconfig        # k3s-dev
export KUBECONFIG=$(pwd)/kubeconfig-test   # k3s-test

# Or use kubectl contexts
kubectl config use-context default  # from kubeconfig
```

## Daily Development Workflow

### Starting Your Day

```bash
cd ~/k3s-multipass-dev

# Check instance status
multipass list

# Start if stopped
multipass start k3s-dev

# Set kubeconfig
export KUBECONFIG=$(pwd)/kubeconfig

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

### Development Loop

```bash
# 1. Edit code on host

# 2. Build container image (if using Docker)
docker build -t myapp:dev .

# 3. Save and transfer image
docker save myapp:dev | gzip > myapp.tar.gz
multipass transfer myapp.tar.gz k3s-dev:

# 4. Import image in k3s
multipass exec k3s-dev -- sudo k3s ctr images import myapp.tar.gz

# 5. Deploy application
kubectl apply -f deployment.yaml

# 6. Check status
kubectl get pods -n demo
kubectl logs -f deployment/myapp -n demo

# 7. Test
kubectl port-forward svc/myapp -n demo 8080:80
curl http://localhost:8080
```

### Ending Work

```bash
# Option 1: Keep running (k3s uses minimal resources)

# Option 2: Stop instance
multipass stop k3s-dev

# Option 3: Delete instance
multipass delete k3s-dev
multipass purge
```

## Useful Multipass Commands

```bash
# List instances
multipass list

# Get instance details
multipass info k3s-dev

# Start instance
multipass start k3s-dev

# Stop instance
multipass stop k3s-dev

# Restart instance
multipass restart k3s-dev

# Shell access
multipass shell k3s-dev

# Execute command
multipass exec k3s-dev -- kubectl get nodes

# Transfer files
multipass transfer local-file k3s-dev:remote-file
multipass transfer k3s-dev:remote-file local-file

# Mount directory
multipass mount local-dir k3s-dev:remote-dir

# Unmount
multipass umount k3s-dev:remote-dir

# Delete and purge
multipass delete k3s-dev
multipass purge
```

## Resource Management

### Check Resource Usage

```bash
# Instance resource usage
multipass info k3s-dev

# Inside instance
multipass exec k3s-dev -- htop

# k3s service status
multipass exec k3s-dev -- sudo systemctl status k3s

# k3s logs
multipass exec k3s-dev -- sudo journalctl -u k3s -n 50
```

### Adjust Resources

```bash
# Stop instance first
multipass stop k3s-dev

# Set new resources (Multipass 1.10+)
multipass set local.k3s-dev.cpus=4
multipass set local.k3s-dev.memory=4G
multipass set local.k3s-dev.disk=20G

# Start instance
multipass start k3s-dev
```

## Troubleshooting

### Issue: Instance Won't Start

```bash
# Check status
multipass list

# Check logs
multipass exec k3s-dev -- journalctl -xe

# Restart instance
multipass restart k3s-dev

# If still failing, recreate
multipass delete k3s-dev
multipass purge
multipass launch --name k3s-dev --cloud-init cloud-init.yaml 22.04
```

### Issue: k3s Service Not Running

```bash
# Check k3s status
multipass exec k3s-dev -- sudo systemctl status k3s

# View k3s logs
multipass exec k3s-dev -- sudo journalctl -u k3s -n 100

# Restart k3s
multipass exec k3s-dev -- sudo systemctl restart k3s

# Verify
multipass exec k3s-dev -- kubectl get nodes
```

### Issue: Cannot Access from Host

```bash
# Regenerate kubeconfig with correct IP
multipass exec k3s-dev -- ./get-kubeconfig.sh > kubeconfig

# Verify server address
cat kubeconfig | grep server:

# Should show instance IP, not 127.0.0.1

# Test connection
export KUBECONFIG=$(pwd)/kubeconfig
kubectl get nodes
```

### Issue: Out of Disk Space

```bash
# Check disk usage
multipass exec k3s-dev -- df -h

# Clean up images and containers
multipass exec k3s-dev -- sudo k3s crictl rmi --prune

# If critical, increase disk size (requires recreation)
multipass delete k3s-dev
multipass purge
multipass launch --name k3s-dev --disk 20G --cloud-init cloud-init.yaml 22.04
```

### Issue: Network Connectivity Problems

```bash
# Check instance IP
multipass info k3s-dev | grep IPv4

# Ping test
ping <instance-ip>

# Check from instance
multipass shell k3s-dev
ping google.com
exit

# Restart Multipass daemon (last resort)
sudo snap restart multipass
```

## Performance Tips

### Optimize cloud-init

**Faster provisioning:**
```yaml
# In cloud-init.yaml, add:
apt:
  sources:
    k3s:
      source: "deb [arch=amd64] https://k3s.io/k3s-deb stable main"
      
# Pre-cache Docker images
runcmd:
  - k3s crictl pull nginx:alpine
  - k3s crictl pull busybox:latest
```

### Resource Allocation

**Adjust based on workload:**
```bash
# Light workload
--cpus 1 --memory 1G

# Development
--cpus 2 --memory 2G

# Heavy workload
--cpus 4 --memory 4G
```

## Backup and Snapshots

### Backup Cluster Data

```bash
# Backup etcd snapshot
multipass exec k3s-dev -- sudo k3s etcd-snapshot save --name backup-$(date +%Y%m%d)

# List snapshots
multipass exec k3s-dev -- sudo k3s etcd-snapshot ls

# Transfer snapshot to host
multipass exec k3s-dev -- sudo cp /var/lib/rancher/k3s/server/db/snapshots/backup-*.db /home/ubuntu/
multipass transfer k3s-dev:backup-*.db ./
```

### Multipass Instance Backup

```bash
# Multipass doesn't have built-in snapshots
# But you can backup the instance directory (advanced)

# Or use cloud-init to recreate identical instances
# Keep your cloud-init.yaml and application manifests in git
```

## Integration with CI/CD

**Example GitHub Actions:**
```yaml
name: Test on k3s
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Multipass
        run: |
          sudo snap install multipass
          
      - name: Create k3s cluster
        run: |
          multipass launch --name test-k3s --cloud-init cloud-init.yaml 22.04
          multipass exec test-k3s -- ./get-kubeconfig.sh > kubeconfig
          
      - name: Deploy and test
        env:
          KUBECONFIG: ./kubeconfig
        run: |
          kubectl apply -f manifests/
          kubectl wait --for=condition=ready pod -l app=myapp --timeout=2m
          
      - name: Cleanup
        if: always()
        run: multipass delete test-k3s && multipass purge
```

## Cleanup

### Remove Test Resources

```bash
# Delete namespace
kubectl delete namespace demo
```

### Delete Instance

```bash
# Delete instance
multipass delete k3s-dev

# Purge deleted instances
multipass purge

# Remove kubeconfig
rm kubeconfig

# Remove project directory (optional)
cd ..
rm -rf k3s-multipass-dev
```

## Comparison: Multipass vs Vagrant vs Direct

| Feature | Multipass | Vagrant | Direct VM |
|---------|-----------|---------|-----------|
| **Speed** | Very Fast | Slower | Medium |
| **Launch Time** | 30-60s | 2-5min | Varies |
| **Ease of Use** | Very Easy | Medium | Hard |
| **Overhead** | Minimal | Medium | Low |
| **Best For** | Quick dev | Full env | Production-like |

## Summary

You now have:
- ✅ k3s cluster in Multipass VM
- ✅ Ultra-fast deployment (~2 minutes)
- ✅ Minimal resources (~500MB RAM)
- ✅ kubectl access from host
- ✅ Full Kubernetes functionality
- ✅ Built-in storage provisioner
- ✅ File transfer capabilities
- ✅ Ready for rapid development!

This setup combines the best of both worlds: k3s's lightweight nature with Multipass's speed and simplicity!

## Next Steps

1. **Deploy your applications**: Test real workloads
2. **Try multiple instances**: Separate dev/test environments
3. **Integrate with CI/CD**: Automate testing
4. **Learn Kubernetes**: Perfect learning environment
5. **Experiment freely**: Easy to destroy and recreate

## Additional Resources

- [Multipass Documentation](https://multipass.run/docs)
- [k3s Documentation](https://docs.k3s.io/)
- [cloud-init Documentation](https://cloudinit.readthedocs.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
