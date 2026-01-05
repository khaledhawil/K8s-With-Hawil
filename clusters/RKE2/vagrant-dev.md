# RKE2 Deployment with Vagrant - Development Environment

## Overview

This guide demonstrates deploying an RKE2 cluster using Vagrant for local development. RKE2 (also known as RKE Government) is Rancher's next-generation Kubernetes distribution with a strong focus on security, compliance, and simplicity.

## What You'll Build

A security-focused RKE2 cluster with:
- 1 server node (control plane + worker)
- Or 1 server + 1-2 agent nodes (optional)
- CIS Hardening by default
- FIPS 140-2 compliance ready
- Embedded etcd
- Containerd runtime
- Perfect for secure development

## Prerequisites

### Host System Requirements

**Minimum:**
- Ubuntu 20.04/22.04 (or any OS with Vagrant)
- 3GB RAM
- 2 CPU cores
- 20GB disk space
- Virtualization enabled

**Recommended:**
- 4GB+ RAM
- 4+ CPU cores
- 30GB+ disk space

### Required Software

```bash
# Update system
sudo apt update

# Install VirtualBox
sudo apt install -y virtualbox virtualbox-ext-pack

# Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install Vagrant
sudo apt update
sudo apt install -y vagrant

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# Verify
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
│  │      VirtualBox VM (rke2-server)                    │ │
│  │                                                      │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │         RKE2 Server Process                  │  │ │
│  │  │  (Systemd Service: rke2-server)              │  │ │
│  │  │                                              │  │ │
│  │  │  Control Plane:                              │  │ │
│  │  │  - kube-apiserver                            │  │ │
│  │  │  - kube-controller-manager                   │  │ │
│  │  │  - kube-scheduler                            │  │ │
│  │  │  - embedded etcd                             │  │ │
│  │  │  - cloud-controller-manager                  │  │ │
│  │  │                                              │  │ │
│  │  │  Node Components:                            │  │ │
│  │  │  - kubelet                                   │  │ │
│  │  │  - containerd (CRI)                          │  │ │
│  │  │  - Canal CNI (Flannel + Calico)              │  │ │
│  │  │                                              │  │ │
│  │  │  Security Features:                          │  │ │
│  │  │  - Pod Security Standards                    │  │ │
│  │  │  - Network Policies                          │  │ │
│  │  │  - SELinux/AppArmor ready                    │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │                                                      │ │
│  │  IP: 192.168.56.10 | RAM: 2GB | CPU: 2              │ │
│  └─────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

## Step 1: Create Project Directory

```bash
# Create project directory
mkdir -p ~/rke2-vagrant-dev
cd ~/rke2-vagrant-dev

# Create shared folder
mkdir -p shared
```

## Step 2: Create Vagrantfile

### Option A: Single Server Node

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"
  
  # RKE2 server node
  config.vm.define "rke2-server" do |server|
    server.vm.hostname = "rke2-server"
    
    # Private network
    server.vm.network "private_network", ip: "192.168.56.10"
    
    # Port forwarding
    server.vm.network "forwarded_port", guest: 6443, host: 6443  # Kubernetes API
    server.vm.network "forwarded_port", guest: 9345, host: 9345  # RKE2 supervisor
    
    # Resource allocation
    server.vm.provider "virtualbox" do |vb|
      vb.name = "rke2-server"
      vb.memory = "3072"  # 3GB RAM
      vb.cpus = 2
    end
    
    # Shared folder
    server.vm.synced_folder "./shared", "/vagrant/shared"
    
    # Provisioning script
    server.vm.provision "shell", inline: <<-SHELL
      set -e
      
      echo "=== System Setup ==="
      apt-get update
      apt-get install -y curl vim git htop
      
      echo "=== Installing RKE2 Server ==="
      curl -sfL https://get.rke2.io | sh -
      
      echo "=== Configuring RKE2 ==="
      mkdir -p /etc/rancher/rke2
      
      cat > /etc/rancher/rke2/config.yaml <<'RKECONFIG'
# RKE2 Server Configuration
write-kubeconfig-mode: "0644"
tls-san:
  - "192.168.56.10"
  - "rke2-server"
node-name: "rke2-server"
RKECONFIG
      
      echo "=== Starting RKE2 Server ==="
      systemctl enable rke2-server.service
      systemctl start rke2-server.service
      
      echo "=== Waiting for RKE2 to be ready ==="
      until systemctl is-active --quiet rke2-server; do
        sleep 2
      done
      
      # Wait for kubeconfig
      until [ -f /etc/rancher/rke2/rke2.yaml ]; do
        sleep 2
      done
      
      echo "=== Setting up kubectl ==="
      # Symlink kubectl
      ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
      
      # Setup kubectl for vagrant user
      mkdir -p /home/vagrant/.kube
      cp /etc/rancher/rke2/rke2.yaml /home/vagrant/.kube/config
      chown -R vagrant:vagrant /home/vagrant/.kube
      
      # Copy to shared folder
      cp /etc/rancher/rke2/rke2.yaml /vagrant/shared/kubeconfig
      sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
      
      # Setup bash completion
      echo 'source <(kubectl completion bash)' >> /home/vagrant/.bashrc
      echo 'alias k=kubectl' >> /home/vagrant/.bashrc
      
      echo "=== RKE2 Server Installation Complete ==="
      echo ""
      echo "Cluster Info:"
      /usr/local/bin/kubectl get nodes
      echo ""
      echo "System Pods:"
      /usr/local/bin/kubectl get pods -n kube-system
      echo ""
      echo "Kubeconfig saved to ./shared/kubeconfig"
    SHELL
  end
end
EOF
```

**Understanding the Vagrantfile:**

1. **RKE2 installation**: Single curl command installs everything
2. **config.yaml**: RKE2 uses YAML config (simpler than CLI flags)
3. **write-kubeconfig-mode: "0644"**: Makes kubeconfig readable
4. **tls-san**: Adds SANs to API server certificate for external access
5. **Systemd service**: RKE2 runs as native systemd service (not Docker containers)

### Option B: Multi-Node Cluster (1 Server + 1 Agent)

```bash
cat > Vagrantfile <<'EOF'
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  
  # RKE2 server node
  config.vm.define "rke2-server" do |server|
    server.vm.hostname = "rke2-server"
    server.vm.network "private_network", ip: "192.168.56.10"
    server.vm.network "forwarded_port", guest: 6443, host: 6443
    
    server.vm.provider "virtualbox" do |vb|
      vb.name = "rke2-server"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    server.vm.synced_folder "./shared", "/vagrant/shared"
    
    server.vm.provision "shell", inline: <<-SHELL
      set -e
      
      apt-get update
      apt-get install -y curl
      
      echo "=== Installing RKE2 Server ==="
      curl -sfL https://get.rke2.io | sh -
      
      mkdir -p /etc/rancher/rke2
      cat > /etc/rancher/rke2/config.yaml <<'RKECONFIG'
write-kubeconfig-mode: "0644"
tls-san:
  - "192.168.56.10"
node-name: "rke2-server"
RKECONFIG
      
      systemctl enable rke2-server.service
      systemctl start rke2-server.service
      
      until [ -f /etc/rancher/rke2/rke2.yaml ]; do
        sleep 2
      done
      
      # Get node token for agents
      until [ -f /var/lib/rancher/rke2/server/node-token ]; do
        sleep 2
      done
      
      # Save token and kubeconfig
      cp /var/lib/rancher/rke2/server/node-token /vagrant/shared/node-token
      cp /etc/rancher/rke2/rke2.yaml /vagrant/shared/kubeconfig
      sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
      
      # Symlink kubectl
      ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
      
      echo "=== RKE2 Server Ready ==="
      kubectl get nodes
    SHELL
  end
  
  # RKE2 agent node
  config.vm.define "rke2-agent1" do |agent|
    agent.vm.hostname = "rke2-agent1"
    agent.vm.network "private_network", ip: "192.168.56.11"
    
    agent.vm.provider "virtualbox" do |vb|
      vb.name = "rke2-agent1"
      vb.memory = "2048"
      vb.cpus = 2
    end
    
    agent.vm.provision "shell", inline: <<-SHELL
      set -e
      
      apt-get update
      apt-get install -y curl
      
      echo "=== Waiting for server node-token ==="
      until [ -f /vagrant/shared/node-token ]; do
        sleep 2
      done
      
      TOKEN=$(cat /vagrant/shared/node-token)
      
      echo "=== Installing RKE2 Agent ==="
      curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
      
      mkdir -p /etc/rancher/rke2
      cat > /etc/rancher/rke2/config.yaml <<RKECONFIG
server: https://192.168.56.10:9345
token: $TOKEN
node-name: "rke2-agent1"
RKECONFIG
      
      systemctl enable rke2-agent.service
      systemctl start rke2-agent.service
      
      echo "=== RKE2 Agent Ready ==="
    SHELL
  end
end
EOF
```

## Step 3: Start the Cluster

```bash
# Start the server node
vagrant up rke2-server

# Takes 3-5 minutes:
# - Downloads Ubuntu box
# - Installs RKE2
# - Starts RKE2 server
# - Generates node token
# - Configures networking
```

**Expected output (end):**
```
=== RKE2 Server Installation Complete ===

Cluster Info:
NAME          STATUS   ROLES                       AGE   VERSION
rke2-server   Ready    control-plane,etcd,master   1m    v1.28.5+rke2r1

System Pods:
NAME                                      READY   STATUS    RESTARTS   AGE
canal-xxxxx                               2/2     Running   0          1m
cloud-controller-manager-rke2-server      1/1     Running   0          1m
etcd-rke2-server                          1/1     Running   0          1m
...

Kubeconfig saved to ./shared/kubeconfig
```

**For multi-node setup:**
```bash
# Start agent node
vagrant up rke2-agent1

# Verify
export KUBECONFIG=$(pwd)/shared/kubeconfig
kubectl get nodes
```

## Step 4: Access Cluster from Host

```bash
# Set KUBECONFIG
export KUBECONFIG=$(pwd)/shared/kubeconfig

# Or copy to standard location
mkdir -p ~/.kube
cp shared/kubeconfig ~/.kube/config

# Verify access
kubectl get nodes

# Expected output:
# NAME          STATUS   ROLES                       AGE   VERSION
# rke2-server   Ready    control-plane,etcd,master   3m    v1.28.5+rke2r1

# Check system pods
kubectl get pods -n kube-system

# Check RKE2-specific resources
kubectl get pods -n kube-system -l app.kubernetes.io/name=rke2
```

**Understanding RKE2 components:**
```bash
$ kubectl get pods -n kube-system
NAME                                      READY   STATUS    RESTARTS   AGE
canal-xxxxx                               2/2     Running   0          3m
cloud-controller-manager-rke2-server      1/1     Running   0          3m
etcd-rke2-server                          1/1     Running   0          3m
helm-install-rke2-canal-xxxxx             0/1     Completed 0          3m
helm-install-rke2-coredns-xxxxx           0/1     Completed 0          3m
helm-install-rke2-ingress-nginx-xxxxx     0/1     Completed 0          3m
helm-install-rke2-metrics-server-xxxxx    0/1     Completed 0          3m
kube-apiserver-rke2-server                1/1     Running   0          3m
kube-controller-manager-rke2-server       1/1     Running   0          3m
kube-proxy-rke2-server                    1/1     Running   0          3m
kube-scheduler-rke2-server                1/1     Running   0          3m
rke2-coredns-rke2-coredns-xxxxx           1/1     Running   0          3m
rke2-coredns-rke2-coredns-autoscaler-xxx  1/1     Running   0          3m
rke2-ingress-nginx-controller-xxxxx       1/1     Running   0          3m
rke2-metrics-server-xxxxx                 1/1     Running   0          3m
```

**Key differences from standard Kubernetes:**
- RKE2 uses Helm to install system components
- Ingress controller (nginx) included by default
- Metrics server included by default
- All managed through systemd, not Docker

## Step 5: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx
kubectl create deployment nginx --image=nginx:alpine -n demo --replicas=2

# Expose as service
kubectl expose deployment nginx --port=80 --type=ClusterIP -n demo

# Check deployment
kubectl get all -n demo

# Wait for ready
kubectl wait --for=condition=ready pod -l app=nginx -n demo --timeout=60s
```

## Step 6: Test with Ingress

RKE2 includes nginx ingress controller by default!

```bash
# Create ingress
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-ingress
  namespace: demo
spec:
  ingressClassName: nginx
  rules:
  - host: nginx.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx
            port:
              number: 80
EOF

# Check ingress
kubectl get ingress -n demo

# Get ingress NodePort
INGRESS_PORT=$(kubectl get svc -n kube-system rke2-ingress-nginx-controller -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}')

# Test ingress
curl -H "Host: nginx.local" http://192.168.56.10:$INGRESS_PORT
```

Works perfectly! RKE2 includes production-ready ingress out of the box.

## Step 7: Test Persistent Storage

RKE2 includes local-path-provisioner:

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

# Check PVC
kubectl get pvc -n demo

# Should be Bound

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
    command: ["sh", "-c", "echo 'RKE2 Storage' > /data/test.txt && sleep 3600"]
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

## Step 8: Explore RKE2 Features

### Check RKE2 Service

```bash
# SSH into server
vagrant ssh rke2-server

# Check RKE2 service
sudo systemctl status rke2-server

# View RKE2 logs
sudo journalctl -u rke2-server -n 50

# RKE2 binaries location
ls -la /var/lib/rancher/rke2/bin/

# RKE2 configuration
cat /etc/rancher/rke2/config.yaml

exit
```

### View Security Features

```bash
# Check Pod Security Standards
kubectl get pss -A

# Check Network Policies
kubectl get networkpolicies -A

# Check for security-enhanced workloads
kubectl get pods -n kube-system -o yaml | grep -i securityContext

# View RKE2's CIS profile
vagrant ssh rke2-server
ls -la /var/lib/rancher/rke2/server/cis/
exit
```

### Check Resource Usage

```bash
vagrant ssh rke2-server

# Check system resources
htop

# RKE2 typically uses:
# - ~700MB RAM (vs ~500MB for k3s, ~1.5GB for kubeadm)
# - Single systemd service (vs multiple for kubeadm)
# - All components as static pods

exit
```

## Step 9: Advanced Configuration

### Enable Secrets Encryption

Edit the server's config before first start:

```yaml
# /etc/rancher/rke2/config.yaml
write-kubeconfig-mode: "0644"
secrets-encryption: true
```

### Custom CNI

```yaml
# /etc/rancher/rke2/config.yaml
cni:
  - calico  # Instead of default canal
```

### Disable Components

```yaml
# /etc/rancher/rke2/config.yaml
disable:
  - rke2-ingress-nginx  # Disable default ingress
  - rke2-metrics-server # Disable metrics server
```

## Common Operations

### Access Node Shell

```bash
# SSH into server
vagrant ssh rke2-server

# Check running services
sudo systemctl list-units | grep rke2

# View containerd containers
sudo /var/lib/rancher/rke2/bin/crictl ps

# View images
sudo /var/lib/rancher/rke2/bin/crictl images

exit
```

### Restart RKE2

```bash
vagrant ssh rke2-server

# Restart RKE2 server
sudo systemctl restart rke2-server

# Check status
sudo systemctl status rke2-server

# Verify cluster
kubectl get nodes

exit
```

### Upgrade RKE2

```bash
vagrant ssh rke2-server

# Download new version
curl -sfL https://get.rke2.io | INSTALL_RKE2_VERSION=v1.29.0+rke2r1 sh -

# Restart service
sudo systemctl restart rke2-server

# Verify upgrade
sudo /var/lib/rancher/rke2/bin/kubectl version

exit
```

### Backup/Restore etcd

```bash
vagrant ssh rke2-server

# Backup etcd
sudo /var/lib/rancher/rke2/bin/etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key

# Copy to shared folder
sudo cp /tmp/etcd-backup.db /vagrant/shared/

exit
```

## Troubleshooting

### Issue: RKE2 Service Won't Start

```bash
vagrant ssh rke2-server

# Check logs
sudo journalctl -u rke2-server -xe

# Common issues:
# 1. Port 6443 already in use
# 2. Insufficient memory
# 3. Configuration error

# Restart service
sudo systemctl restart rke2-server

exit
```

### Issue: Cannot Access from Host

```bash
# Verify kubeconfig
cat shared/kubeconfig | grep server:

# Should be: https://192.168.56.10:6443
# NOT: https://127.0.0.1:6443

# Regenerate if needed
vagrant ssh rke2-server
sudo cp /etc/rancher/rke2/rke2.yaml /vagrant/shared/kubeconfig
sudo sed -i 's/127.0.0.1/192.168.56.10/g' /vagrant/shared/kubeconfig
exit

# Test
export KUBECONFIG=$(pwd)/shared/kubeconfig
kubectl get nodes
```

### Issue: Pods Stuck in Pending

```bash
# Check node status
kubectl describe node rke2-server

# Check events
kubectl get events -n demo --sort-by='.lastTimestamp'

# Check CNI
kubectl get pods -n kube-system -l k8s-app=canal

# Common causes:
# - CNI not ready
# - Resource constraints
# - Taints on node (check with kubectl describe node)
```

### Issue: Agent Can't Join

```bash
vagrant ssh rke2-agent1

# Check agent logs
sudo journalctl -u rke2-agent -n 100

# Verify token
cat /etc/rancher/rke2/config.yaml

# Verify server connectivity
curl -k https://192.168.56.10:9345

# Restart agent
sudo systemctl restart rke2-agent

exit
```

## Daily Workflow

### Start Your Day

```bash
cd ~/rke2-vagrant-dev

# Start VMs
vagrant up

# Set kubeconfig
export KUBECONFIG=$(pwd)/shared/kubeconfig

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

# Test ingress
curl -H "Host: myapp.local" http://192.168.56.10:$INGRESS_PORT
```

### End of Day

```bash
# Option 1: Keep running (uses ~700MB RAM)

# Option 2: Suspend
vagrant suspend

# Option 3: Halt
vagrant halt

# Option 4: Destroy
vagrant destroy -f
```

## Performance Comparison

| Feature | RKE2 | k3s | kubeadm |
|---------|------|-----|---------|
| **RAM Usage** | ~700MB | ~500MB | ~1.5GB |
| **Install Time** | 2-3min | 1-2min | 5-10min |
| **Startup Time** | ~20s | ~10s | ~60s |
| **Components** | Systemd | Binary | Many pods |
| **Security** | CIS Hardened | Standard | Standard |
| **FIPS Ready** | Yes | No | No |
| **Production** | Yes | Yes | Yes |

## Security Features

### Built-in Hardening

RKE2 includes:
- CIS Benchmark compliance by default
- Pod Security Standards enforcement
- Network Policies support (Calico)
- Secrets encryption option
- FIPS 140-2 compliance ready
- SELinux/AppArmor support

### Verify Security

```bash
# Check Pod Security
kubectl get psp

# Check Network Policies
kubectl get networkpolicies -A

# Check audit logging
vagrant ssh rke2-server
sudo ls -la /var/lib/rancher/rke2/server/logs/
exit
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
- ✅ RKE2 cluster with security focus
- ✅ CIS hardening by default
- ✅ Ingress controller included
- ✅ Metrics server included
- ✅ Storage provisioner included
- ✅ FIPS 140-2 compliance ready
- ✅ Perfect for secure development
- ✅ Minimal resource usage

RKE2 provides enterprise-grade security with k3s-like simplicity!

## Next Steps

1. **Explore security**: Test Pod Security Standards
2. **Try Network Policies**: Implement network segmentation
3. **Test compliance**: Verify CIS benchmark compliance
4. **Deploy secure apps**: Practice secure configurations
5. **Learn RKE2**: Perfect for production preparation

## Additional Resources

- [RKE2 Documentation](https://docs.rke2.io/)
- [RKE2 GitHub](https://github.com/rancher/rke2)
- [CIS Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
- [FIPS Compliance](https://docs.rke2.io/security/fips_support/)
