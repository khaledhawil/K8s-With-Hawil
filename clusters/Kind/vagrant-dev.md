# kind in Vagrant VM - Development Setup

## Overview

This guide shows you how to run kind (Kubernetes IN Docker) inside a Vagrant VM. This approach provides:
- **Isolation**: Complete isolation from your host machine
- **Consistency**: Same environment across team members
- **Clean slate**: Easy to destroy and recreate
- **Safety**: Test destructive operations without risk
- **Portability**: Share VM configurations with team

While kind is typically run directly on the host, using Vagrant provides an extra layer of isolation and is useful for testing different host environments or ensuring team consistency.

## Why kind in Vagrant?

### Use Cases:
- **Team consistency**: Everyone has identical environments
- **Host protection**: Don't want Docker on your main OS
- **Testing**: Test different Linux distributions
- **Workshops**: Distribute VM images to students
- **CI/CD simulation**: Test CI/CD locally
- **Experimentation**: Safe environment for experimentation

### When Not to Use:
- **Simple local dev**: kind on host is faster
- **Limited resources**: Adds VM overhead
- **Mac with Docker Desktop**: Already has VM
- **Quick testing**: Direct kind is simpler

## Prerequisites

### Required Software

1. **Vagrant** (2.2.0+)
```bash
# Ubuntu/Debian
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant

# macOS
brew install vagrant

# Windows
choco install vagrant
```

2. **VirtualBox** (6.1+)
```bash
# Ubuntu/Debian
sudo apt install virtualbox

# macOS
brew install --cask virtualbox

# Windows
choco install virtualbox
```

3. **kubectl** (on host, for convenience)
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
- Virtualization enabled in BIOS

**Recommended:**
- 8GB+ RAM on host
- 40GB+ free disk space
- 4+ CPU cores
- SSD storage

## Architecture

```
┌───────────────────────────────────────────────────────────┐
│                      Host Machine                          │
│                                                             │
│  ┌───────────────────────────────────────────────────┐    │
│  │         VirtualBox VM (kind-dev)                  │    │
│  │                                                     │    │
│  │  ┌──────────────────────────────────────────┐     │    │
│  │  │          Docker Engine                   │     │    │
│  │  │                                          │     │    │
│  │  │  ┌───────────────────────────────┐      │     │    │
│  │  │  │  kind-control-plane Container │      │     │    │
│  │  │  │  - K8s Control Plane          │      │     │    │
│  │  │  │  - Worker (single node)       │      │     │    │
│  │  │  └───────────────────────────────┘      │     │    │
│  │  │                                          │     │    │
│  │  └──────────────────────────────────────────┘     │    │
│  │                                                     │    │
│  │  - Ubuntu 22.04                                    │    │
│  │  - Docker installed                                │    │
│  │  - kind installed                                  │    │
│  │  - kubectl installed                               │    │
│  │                                                     │    │
│  └───────────────────────────────────────────────────┘    │
│         │                                                   │
│         │ Port Forwards: 6443, 80, 443, 8080              │
│         │ Shared Folder: ./shared -> /vagrant              │
│         │                                                   │
└─────────┴───────────────────────────────────────────────────┘
          │
     Access via kubectl
```

## Step 1: Create Project Directory

Create a directory for your kind-vagrant project:

```bash
# Create project directory
mkdir -p ~/kind-vagrant-dev
cd ~/kind-vagrant-dev

# Create shared folder for exchanging files
mkdir -p shared
```

**Why this step?**
- Organizes all Vagrant and kind configuration in one place
- `shared` folder syncs between host and VM
- Easy to version control the entire setup

## Step 2: Create Vagrantfile

Create the Vagrantfile that defines your VM:

```ruby
# Vagrantfile
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Use Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"
  
  # VM name in VirtualBox
  config.vm.provider "virtualbox" do |vb|
    vb.name = "kind-dev"
    vb.memory = "4096"  # 4GB RAM (minimum)
    vb.cpus = 2         # 2 CPU cores
    
    # Enable nested virtualization (if available)
    vb.customize ["modifyvm", :id, "--nested-hw-virt", "on"]
  end
  
  # Set hostname
  config.vm.hostname = "kind-dev"
  
  # Port forwards for accessing services
  # Kubernetes API
  config.vm.network "forwarded_port", guest: 6443, host: 6443, host_ip: "127.0.0.1"
  # HTTP
  config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"
  # HTTPS
  config.vm.network "forwarded_port", guest: 443, host: 8443, host_ip: "127.0.0.1"
  # Application port
  config.vm.network "forwarded_port", guest: 30000, host: 30000, host_ip: "127.0.0.1"
  
  # Shared folder
  config.vm.synced_folder "./shared", "/vagrant/shared"
  
  # Provision Docker, kind, and kubectl
  config.vm.provision "shell", inline: <<-SHELL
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
      software-properties-common
    
    echo "=== Installing Docker ==="
    # Add Docker's official GPG key
    install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    chmod a+r /etc/apt/keyrings/docker.gpg
    
    # Add Docker repository
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
    
    # Install Docker
    apt-get update
    apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    
    # Add vagrant user to docker group
    usermod -aG docker vagrant
    
    # Start and enable Docker
    systemctl enable docker
    systemctl start docker
    
    echo "=== Installing kubectl ==="
    curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
    install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    rm kubectl
    
    echo "=== Installing kind ==="
    curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
    install -o root -g root -m 0755 kind /usr/local/bin/kind
    rm kind
    
    echo "=== Installing bash completion ==="
    apt-get install -y bash-completion
    
    # kubectl completion
    kubectl completion bash > /etc/bash_completion.d/kubectl
    
    # kind completion
    kind completion bash > /etc/bash_completion.d/kind
    
    echo "=== Installing helpful tools ==="
    apt-get install -y \
      vim \
      git \
      jq \
      tree \
      htop
    
    echo "=== Setup complete ==="
    echo ""
    echo "Docker version: $(docker --version)"
    echo "kubectl version: $(kubectl version --client --short 2>/dev/null || kubectl version --client)"
    echo "kind version: $(kind version)"
    echo ""
    echo "To create a kind cluster, run:"
    echo "  vagrant ssh"
    echo "  kind create cluster"
  SHELL
end
```

**Understanding the Vagrantfile:**

- **`config.vm.box = "ubuntu/jammy64"`**: Uses Ubuntu 22.04 LTS base image
- **`vb.memory = "4096"`**: Allocates 4GB RAM to VM (adjust based on your host)
- **`vb.cpus = 2`**: Allocates 2 CPU cores
- **Port forwards**: Map VM ports to host ports for accessing services
- **Synced folder**: Share files between host and VM via `./shared`
- **Provisioning script**: Installs Docker, kubectl, and kind automatically

## Step 3: Start the VM

Launch the Vagrant VM:

```bash
# Start VM (first run downloads box and provisions)
vagrant up
```

**What happens during `vagrant up`:**
1. Downloads Ubuntu 22.04 box (~700MB, first time only)
2. Creates VM with specified resources
3. Configures networking and port forwards
4. Runs provisioning script:
   - Updates system packages
   - Installs Docker
   - Installs kubectl
   - Installs kind
   - Sets up bash completion

**This takes 5-10 minutes on first run** (faster on subsequent runs).

Monitor the output - you should see Docker, kubectl, and kind versions at the end.

## Step 4: Access the VM

SSH into the VM:

```bash
# SSH into VM
vagrant ssh
```

You're now inside the VM. Your prompt should show `vagrant@kind-dev`.

**Verify installations:**
```bash
# Check Docker
docker --version
docker ps  # Should show no errors

# Check kubectl
kubectl version --client

# Check kind
kind version

# Check you're in docker group
groups | grep docker
```

**Why we installed these in the VM:**
- **Docker**: Required by kind to run container nodes
- **kubectl**: To interact with the cluster
- **kind**: To create and manage clusters

## Step 5: Create kind Configuration

Inside the VM, create a kind configuration file:

```bash
# Create config directory
mkdir -p ~/kind-configs
cd ~/kind-configs

# Create single-node config
cat > single-node.yaml <<'EOF'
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
EOF
```

**Understanding the configuration:**
- **`name: dev`**: Cluster name (creates context `kind-dev`)
- **`control-plane`**: Single node acting as both control plane and worker
- **`node-labels`**: Label for ingress controller targeting
- **`extraPortMappings`**: Map container ports to VM ports
  - Port 80/443: For ingress controller (HTTP/HTTPS)
  - Port 30000: Example NodePort service

**Why port mappings?**
- kind nodes run in Docker containers
- Without port mappings, services aren't accessible outside the container
- These map through: Container → VM → Host

## Step 6: Create kind Cluster

Create the cluster using the configuration:

```bash
# Create cluster
kind create cluster --config=single-node.yaml
```

**What happens:**
1. Pulls kindest/node image (~300MB, first time only)
2. Creates control-plane container
3. Initializes Kubernetes cluster
4. Installs CNI (kindnet)
5. Installs CoreDNS
6. Installs kube-proxy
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
```

**This takes about 1-2 minutes.**

## Step 7: Verify Cluster

Verify the cluster is running:

```bash
# Check cluster info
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
dev-control-plane   Ready    control-plane   1m    v1.28.0

$ kubectl get pods -n kube-system
NAME                                        READY   STATUS    RESTARTS   AGE
coredns-5d78c9869d-abcd1                   1/1     Running   0          1m
coredns-5d78c9869d-abcd2                   1/1     Running   0          1m
etcd-dev-control-plane                     1/1     Running   0          1m
kindnet-xyz123                             1/1     Running   0          1m
kube-apiserver-dev-control-plane           1/1     Running   0          1m
kube-controller-manager-dev-control-plane  1/1     Running   0          1m
kube-proxy-abc456                          1/1     Running   0          1m
kube-scheduler-dev-control-plane           1/1     Running   0          1m
```

**Understanding the components:**
- **coredns**: Cluster DNS
- **etcd**: Key-value store
- **kube-apiserver**: API server
- **kube-controller-manager**: Controller manager
- **kube-scheduler**: Pod scheduler
- **kindnet**: CNI plugin
- **kube-proxy**: Network proxy

## Step 8: Deploy Test Application

Deploy a simple nginx application to test:

```bash
# Create deployment
kubectl create deployment nginx --image=nginx:alpine

# Expose as NodePort service
kubectl expose deployment nginx --port=80 --type=NodePort --name=nginx-service

# Get the NodePort
kubectl get svc nginx-service
```

**Check the assigned port:**
```bash
$ kubectl get svc nginx-service
NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
nginx-service   NodePort   10.96.100.200   <none>        80:31234/TCP   10s
```

Note the port after `80:` (e.g., 31234).

**Access from inside VM:**
```bash
# Using NodePort
curl http://localhost:31234

# Or using port-forward
kubectl port-forward --address 0.0.0.0 svc/nginx-service 8081:80 &
curl http://localhost:8081
```

## Step 9: Access from Host

To access services from your host machine, you need to port-forward through the VM.

### Option 1: Port Forward Through Vagrant

Exit the VM and add port forwarding to Vagrantfile:

```bash
# Exit VM
exit

# Edit Vagrantfile
# Add this line after other port forwards:
# config.vm.network "forwarded_port", guest: 31234, host: 31234, host_ip: "127.0.0.1"

# Reload VM
vagrant reload
```

Then access from host:
```bash
curl http://localhost:31234
```

### Option 2: Use kubectl Port Forward

Stay in VM and use port forward to 0.0.0.0:

```bash
# In VM
kubectl port-forward --address 0.0.0.0 svc/nginx-service 8080:80

# From host
curl http://localhost:8080
```

### Option 3: Access kubeconfig from Host

Copy kubeconfig to host to use kubectl from host:

```bash
# In VM
cat ~/.kube/config

# On host (in another terminal)
mkdir -p ~/.kube/kind-dev
vagrant ssh -c "cat ~/.kube/config" > ~/.kube/kind-dev/config

# Update server address in config
sed -i 's/server: https:\/\/127.0.0.1:6443/server: https:\/\/localhost:6443/' ~/.kube/kind-dev/config

# Use it
export KUBECONFIG=~/.kube/kind-dev/config
kubectl get nodes
```

## Step 10: Install Ingress Controller

Install NGINX Ingress Controller for better service access:

```bash
# In VM
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait for ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

**Why Ingress?**
- Better than NodePort for HTTP/HTTPS services
- Single entry point for multiple services
- SSL/TLS termination
- Host-based routing

**Test Ingress:**

```bash
# Create a test deployment
kubectl create deployment web --image=nginx:alpine

# Expose it
kubectl expose deployment web --port=80 --target-port=80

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

# Test from VM
curl http://localhost

# Test from host (port 8080 mapped to VM's 80)
# On host terminal:
curl http://localhost:8080
```

## Step 11: Load Local Images

To use locally built images in kind:

```bash
# On host, build an image
docker build -t myapp:v1 .

# Save to tar
docker save myapp:v1 -o shared/myapp-v1.tar

# In VM
vagrant ssh

# Load into kind
kind load image-archive /vagrant/shared/myapp-v1.tar --name dev

# Or if Docker is on VM
docker load -i /vagrant/shared/myapp-v1.tar
kind load docker-image myapp:v1 --name dev

# Use in deployment
kubectl run myapp --image=myapp:v1 --image-pull-policy=Never
```

**Why this works:**
- `shared` folder is synced between host and VM
- Image tar files transfer between host and VM
- kind loads images into its nodes

## Multi-Node Cluster Configuration

For testing multi-node scenarios, create a multi-node config:

```bash
# In VM
cat > ~/kind-configs/multi-node.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: dev-multi
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
  - containerPort: 443
    hostPort: 443
- role: worker
- role: worker
EOF

# Create multi-node cluster
kind create cluster --config=~/kind-configs/multi-node.yaml
```

**When to use multi-node:**
- Testing pod scheduling
- Testing node affinity/anti-affinity
- Testing DaemonSets
- Testing node draining
- Simulating node failures

## Daily Workflow

### Start Your Day

```bash
# On host
cd ~/kind-vagrant-dev

# Start VM (if not running)
vagrant up

# SSH into VM
vagrant ssh

# Check cluster
kubectl get nodes
```

### Development Loop

```bash
# 1. Make code changes on host
# 2. Build image on host
docker build -t myapp:dev .

# 3. Save to shared folder
docker save myapp:dev -o shared/myapp-dev.tar

# 4. In VM, load into kind
kind load image-archive /vagrant/shared/myapp-dev.tar

# 5. Deploy/update
kubectl apply -f k8s/deployment.yaml

# 6. Test
kubectl port-forward --address 0.0.0.0 svc/myapp 8080:80
```

### End of Day

```bash
# Exit VM
exit

# Suspend VM (saves state, fast resume)
vagrant suspend

# Or halt VM (full shutdown)
vagrant halt

# Or destroy VM (delete everything)
vagrant destroy -f
```

## Useful Commands

### Vagrant Commands

```bash
# Start VM
vagrant up

# SSH into VM
vagrant ssh

# Check VM status
vagrant status

# Suspend VM (save RAM to disk)
vagrant suspend

# Resume suspended VM
vagrant resume

# Halt VM (graceful shutdown)
vagrant halt

# Restart VM
vagrant reload

# Reprovision (re-run shell script)
vagrant reload --provision

# Destroy VM
vagrant destroy -f

# SSH config (for custom SSH)
vagrant ssh-config
```

### kind Commands (in VM)

```bash
# Create cluster
kind create cluster --name dev

# Create from config
kind create cluster --config=config.yaml

# List clusters
kind get clusters

# Get kubeconfig
kind get kubeconfig --name dev

# Delete cluster
kind delete cluster --name dev

# Load docker image
kind load docker-image myapp:v1 --name dev

# Load image archive
kind load image-archive myapp.tar --name dev
```

### kubectl Commands

```bash
# Get cluster info
kubectl cluster-info

# Get all resources
kubectl get all -A

# Get nodes
kubectl get nodes -o wide

# Get pods with details
kubectl get pods -o wide -A

# Describe resource
kubectl describe pod <pod-name>

# Logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow

# Port forward
kubectl port-forward svc/myapp 8080:80

# Apply manifests
kubectl apply -f app.yaml

# Delete resources
kubectl delete -f app.yaml
```

## Troubleshooting

### VM Won't Start

```bash
# Check VirtualBox
VBoxManage list vms
VBoxManage list runningvms

# Check Vagrant status
vagrant status

# Try forcing halt
vagrant halt -f

# Destroy and recreate
vagrant destroy -f
vagrant up
```

### Can't SSH Into VM

```bash
# Check SSH config
vagrant ssh-config

# Try manual SSH
vagrant ssh-config > ssh-config
ssh -F ssh-config default

# Check if VM is running
vagrant status
```

### Docker Not Working in VM

```bash
# In VM
sudo systemctl status docker

# Restart Docker
sudo systemctl restart docker

# Check permissions
groups | grep docker

# If not in group, log out and back in
exit
vagrant ssh
```

### kind Cluster Won't Create

```bash
# Check Docker
docker ps

# Check Docker space
docker system df

# Clean up
docker system prune -a -f

# Try verbose
kind create cluster --verbosity=5

# Check logs
docker logs kind-control-plane
```

### Can't Access Services from Host

```bash
# Check port forwards in Vagrantfile
vagrant reload

# Check service in VM
# In VM:
curl http://localhost:80

# Use kubectl port-forward
kubectl port-forward --address 0.0.0.0 svc/myapp 8080:80

# Check from host
curl http://localhost:8080
```

### Shared Folder Issues

```bash
# Check if mounted in VM
vagrant ssh
ls /vagrant/shared

# Reload VM
vagrant reload

# Check VirtualBox Guest Additions
vagrant plugin install vagrant-vbguest
vagrant reload
```

### Out of Disk Space

```bash
# In VM
df -h

# Clean Docker
docker system prune -a -f

# Clean kind images
docker rmi $(docker images -q 'kindest/node')

# On host, increase VM disk (requires recreation)
# Edit Vagrantfile, add:
# vb.customize ['modifymedium', 'disk', '--resize', 40960]  # 40GB
vagrant reload
```

## Performance Optimization

### Increase VM Resources

Edit Vagrantfile:

```ruby
vb.memory = "8192"  # 8GB RAM
vb.cpus = 4         # 4 CPUs
```

Then reload:
```bash
vagrant reload
```

### Use NFS for Shared Folders (Linux/Mac)

Better performance than VirtualBox shared folders:

```ruby
# In Vagrantfile
config.vm.synced_folder "./shared", "/vagrant/shared", type: "nfs"
```

### Adjust Docker Storage Driver

In VM:

```bash
sudo vim /etc/docker/daemon.json
```

Add:
```json
{
  "storage-driver": "overlay2"
}
```

```bash
sudo systemctl restart docker
```

## Security Considerations

### Isolate Development

- VM isolates Docker and kind from host
- Can test potentially unsafe images safely
- Easy to destroy and recreate

### Resource Limits

Set resource limits in Vagrantfile to prevent VM from consuming all host resources.

### Network Isolation

- Port forwards only expose specific ports
- VM network is isolated from host network
- Can add private network for multi-VM setups

## Advanced Configurations

### Multiple VMs

Create multiple VMs for different purposes:

```ruby
# Vagrantfile
Vagrant.configure("2") do |config|
  # Dev VM
  config.vm.define "dev" do |dev|
    dev.vm.box = "ubuntu/jammy64"
    dev.vm.provider "virtualbox" do |vb|
      vb.memory = "4096"
      vb.cpus = 2
    end
    # ... rest of config
  end
  
  # Test VM
  config.vm.define "test" do |test|
    test.vm.box = "ubuntu/jammy64"
    test.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 1
    end
    # ... rest of config
  end
end
```

### Automated kind Cluster Creation

Add to provisioning script in Vagrantfile:

```ruby
config.vm.provision "shell", privileged: false, inline: <<-SHELL
  # Create kind cluster automatically
  kind create cluster --config=/vagrant/kind-config.yaml
SHELL
```

### Custom Provisioning

Use Ansible instead of shell script:

```ruby
config.vm.provision "ansible" do |ansible|
  ansible.playbook = "playbook.yml"
end
```

## Cleanup

### Temporary Cleanup

```bash
# Delete cluster but keep VM
vagrant ssh
kind delete cluster --name dev
exit

# Suspend VM
vagrant suspend
```

### Full Cleanup

```bash
# Destroy VM completely
vagrant destroy -f

# Remove box (optional)
vagrant box remove ubuntu/jammy64
```

## Summary

You now have:
- ✅ Vagrant VM running Ubuntu 22.04
- ✅ Docker installed in VM
- ✅ kind installed in VM  
- ✅ kubectl configured
- ✅ Single-node kind cluster running
- ✅ Test application deployed
- ✅ Ingress controller installed
- ✅ Shared folder for file exchange
- ✅ Port forwards for service access

This setup provides a consistent, isolated development environment perfect for team collaboration and experimentation!

## Next Steps

1. **Explore multi-node**: Create multi-node cluster
2. **Test applications**: Deploy your applications
3. **CI/CD integration**: Simulate CI/CD pipelines
4. **Networking**: Test different CNI plugins
5. **Storage**: Test persistent volumes
6. **Monitoring**: Install Prometheus/Grafana

## Additional Resources

- [kind Documentation](https://kind.sigs.k8s.io/)
- [Vagrant Documentation](https://www.vagrantup.com/docs)
- [VirtualBox Manual](https://www.virtualbox.org/manual/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
