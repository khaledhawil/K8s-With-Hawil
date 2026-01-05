# RKE2 Deployment with Multipass - Development Environment

## Overview

This guide demonstrates deploying an RKE2 cluster using Multipass for rapid local development. Combines RKE2's enterprise security with Multipass's incredible speed - full cluster ready in under 3 minutes!

## What You'll Build

An ultra-fast, secure RKE2 cluster with:
- 1 server node (or multi-node)
- CIS Hardening enabled
- Cloud-init automation
- Complete setup in 2-3 minutes
- Perfect for security-focused development

## Prerequisites

### Host System Requirements

**Minimum:**
- Ubuntu 20.04/22.04, macOS 10.15+, or Windows 10+
- 3GB RAM
- 2 CPU cores
- 15GB disk space
- Virtualization enabled

**Recommended:**
- 4GB+ RAM available
- 4+ CPU cores
- 20GB+ disk space

### Install Required Software

#### Ubuntu/Debian

```bash
# Install Multipass
sudo snap install multipass

# Or from package
sudo apt install multipass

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
# Install Multipass
brew install multipass

# Install kubectl
brew install kubectl

# Verify
multipass version
kubectl version --client
```

#### Windows (PowerShell as Administrator)

```powershell
# Install Multipass using installer from:
# https://multipass.run/download/windows

# Or with Chocolatey
choco install multipass

# Install kubectl
choco install kubernetes-cli

# Verify
multipass version
kubectl version --client
```

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Host Machine                           │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐ │
│  │   Multipass VM (rke2-server) - Ubuntu 22.04        │ │
│  │                                                      │ │
│  │  ┌──────────────────────────────────────────────┐  │ │
│  │  │      RKE2 Server (Systemd Service)           │  │ │
│  │  │                                              │  │ │
│  │  │  Control Plane + Worker:                     │  │ │
│  │  │  - kube-apiserver (static pod)               │  │ │
│  │  │  - kube-controller-manager                   │  │ │
│  │  │  - kube-scheduler                            │  │ │
│  │  │  - embedded etcd                             │  │ │
│  │  │  - kubelet                                   │  │ │
│  │  │  - containerd                                │  │ │
│  │  │                                              │  │ │
│  │  │  Addons (Helm-managed):                      │  │ │
│  │  │  - Canal CNI (Flannel + Calico)              │  │ │
│  │  │  - CoreDNS                                   │  │ │
│  │  │  - Nginx Ingress Controller                  │  │ │
│  │  │  - Metrics Server                            │  │ │
│  │  │                                              │  │ │
│  │  │  Security:                                   │  │ │
│  │  │  - CIS Hardening enabled                     │  │ │
│  │  │  - Pod Security Standards                    │  │ │
│  │  │  - Network Policies ready                    │  │ │
│  │  └──────────────────────────────────────────────┘  │ │
│  │                                                      │ │
│  │  IP: Dynamic (multipass list) | RAM: 3GB | CPU: 2   │ │
│  └─────────────────────────────────────────────────────┘ │
│                                                            │
│  Kubeconfig: ~/.kube/multipass-rke2-config               │
└────────────────────────────────────────────────────────────┘
```

## Step 1: Create Cloud-Init Configuration

Cloud-init automates the entire RKE2 installation!

```bash
# Create working directory
mkdir -p ~/rke2-multipass-dev
cd ~/rke2-multipass-dev

# Create cloud-init file
cat > cloud-init.yaml <<'EOF'
#cloud-config

# RKE2 Server Installation via Cloud-Init
# Installs and configures RKE2 with security hardening

package_update: true
package_upgrade: true

packages:
  - curl
  - vim
  - htop
  - jq

write_files:
  - path: /etc/rancher/rke2/config.yaml
    content: |
      write-kubeconfig-mode: "0644"
      node-name: "rke2-server"
      tls-san:
        - "rke2-server"
      # CIS Hardening
      profile: "cis-1.23"
      # Secrets encryption
      secrets-encryption: true
    owner: root:root
    permissions: '0600'

runcmd:
  # Install RKE2
  - echo "=== Installing RKE2 Server ==="
  - curl -sfL https://get.rke2.io | sh -
  
  # Enable and start RKE2
  - echo "=== Starting RKE2 Service ==="
  - systemctl enable rke2-server.service
  - systemctl start rke2-server.service
  
  # Wait for RKE2 to be ready
  - echo "=== Waiting for RKE2 to be ready ==="
  - timeout 300 bash -c 'until [ -f /etc/rancher/rke2/rke2.yaml ]; do sleep 2; done'
  
  # Setup kubectl symlink
  - ln -sf /var/lib/rancher/rke2/bin/kubectl /usr/local/bin/kubectl
  
  # Setup kubectl for ubuntu user
  - mkdir -p /home/ubuntu/.kube
  - cp /etc/rancher/rke2/rke2.yaml /home/ubuntu/.kube/config
  - chown -R ubuntu:ubuntu /home/ubuntu/.kube
  
  # Setup bash completion and alias
  - echo 'source <(kubectl completion bash)' >> /home/ubuntu/.bashrc
  - echo 'alias k=kubectl' >> /home/ubuntu/.bashrc
  - echo 'complete -F __start_kubectl k' >> /home/ubuntu/.bashrc
  
  # Display cluster info
  - echo "=== RKE2 Installation Complete ==="
  - /usr/local/bin/kubectl get nodes
  - echo "=== Waiting for system pods ==="
  - /usr/local/bin/kubectl wait --for=condition=ready --all pods -n kube-system --timeout=300s
  - /usr/local/bin/kubectl get pods -n kube-system

final_message: |
  RKE2 cluster is ready!
  Access: multipass shell rke2-server
  Kubeconfig: /etc/rancher/rke2/rke2.yaml
  Time: $UPTIME seconds
EOF
```

**Understanding the cloud-init configuration:**

1. **Package management**: Updates system and installs utilities
2. **write_files**: Creates RKE2 configuration before installation
3. **profile: "cis-1.23"**: Enables CIS Benchmark hardening
4. **secrets-encryption**: Enables etcd data encryption
5. **runcmd**: Sequential commands to install and start RKE2
6. **Automatic wait**: Cloud-init waits for RKE2 to be fully ready

## Step 2: Launch RKE2 Cluster

### Single-Node Cluster

```bash
# Launch VM with cloud-init
multipass launch 22.04 \
  --name rke2-server \
  --cpus 2 \
  --memory 3G \
  --disk 15G \
  --cloud-init cloud-init.yaml

# Takes 2-3 minutes total:
# - VM creation: ~30 seconds
# - RKE2 installation: ~90 seconds
# - System pods ready: ~60 seconds
```

**Monitor progress:**

```bash
# Follow cloud-init output
multipass exec rke2-server -- tail -f /var/log/cloud-init-output.log

# Press Ctrl+C when you see "RKE2 cluster is ready!"
```

**Expected final output:**
```
=== RKE2 Installation Complete ===
NAME          STATUS   ROLES                       AGE   VERSION
rke2-server   Ready    control-plane,etcd,master   2m    v1.28.5+rke2r1

=== Waiting for system pods ===
pod/canal-xxxxx condition met
pod/coredns-xxxxx condition met
...

NAME                                      READY   STATUS    RESTARTS   AGE
canal-xxxxx                               2/2     Running   0          2m
etcd-rke2-server                          1/1     Running   0          2m
kube-apiserver-rke2-server                1/1     Running   0          2m
...
```

## Step 3: Access the Cluster

### From Host Machine

```bash
# Get VM IP
VM_IP=$(multipass info rke2-server | grep IPv4 | awk '{print $2}')
echo "VM IP: $VM_IP"

# Copy kubeconfig to host
multipass exec rke2-server -- sudo cat /etc/rancher/rke2/rke2.yaml > ~/.kube/multipass-rke2-config

# Update server address
sed -i.bak "s/127.0.0.1/$VM_IP/g" ~/.kube/multipass-rke2-config

# Set KUBECONFIG
export KUBECONFIG=~/.kube/multipass-rke2-config

# Verify access
kubectl get nodes

# Should show:
# NAME          STATUS   ROLES                       AGE   VERSION
# rke2-server   Ready    control-plane,etcd,master   3m    v1.28.5+rke2r1

# Check all resources
kubectl get all -A
```

### From Inside VM

```bash
# Shell into VM
multipass shell rke2-server

# kubectl already configured!
kubectl get nodes
kubectl get pods -A

# Check RKE2 service
sudo systemctl status rke2-server

# Exit VM
exit
```

## Step 4: Verify Security Features

```bash
# Check CIS profile applied
multipass exec rke2-server -- sudo cat /etc/rancher/rke2/config.yaml

# Verify Pod Security Standards
kubectl get pss -A

# Check for hardened configurations
kubectl get pods -n kube-system kube-apiserver-rke2-server -o yaml | grep -A 20 "command:"

# Should see CIS-compliant flags like:
# - --profiling=false
# - --audit-log-maxage=30
# - --audit-log-maxbackup=10
# etc.

# Check Network Policies support
kubectl get pods -n kube-system -l k8s-app=canal

# Verify secrets encryption
multipass exec rke2-server -- sudo ls -la /var/lib/rancher/rke2/server/cred/
```

## Step 5: Deploy Test Application

```bash
# Create namespace
kubectl create namespace demo

# Deploy nginx with security context
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
      - name: nginx
        image: nginxinc/nginx-unprivileged:alpine
        ports:
        - containerPort: 8080
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
        volumeMounts:
        - name: cache
          mountPath: /var/cache/nginx
        - name: run
          mountPath: /var/run
      volumes:
      - name: cache
        emptyDir: {}
      - name: run
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: demo
spec:
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 8080
EOF

# Wait for deployment
kubectl wait --for=condition=available deployment/nginx -n demo --timeout=60s

# Check pods
kubectl get pods -n demo
```

## Step 6: Test Ingress Controller

RKE2 includes nginx ingress by default!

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

# Get ingress details
kubectl get ingress -n demo

# Get ingress service
kubectl get svc -n kube-system rke2-ingress-nginx-controller

# Test ingress (from inside VM or from host if accessible)
curl -H "Host: nginx.local" http://$VM_IP
```

## Step 7: Test Storage

```bash
# Create PVC using local-path provisioner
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

# Create pod with PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: storage-test
  namespace: demo
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 1000
  containers:
  - name: test
    image: busybox
    command: ["sh", "-c", "echo 'RKE2 Secure Storage' > /data/test.txt && sleep 3600"]
    volumeMounts:
    - name: data
      mountPath: /data
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop:
        - ALL
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: test-pvc
EOF

# Wait and verify
kubectl wait --for=condition=ready pod/storage-test -n demo --timeout=60s
kubectl exec storage-test -n demo -- cat /data/test.txt
```

## Step 8: Multi-Node Setup (Optional)

Create a multi-node cluster with agents:

```bash
# Get node token from server
NODE_TOKEN=$(multipass exec rke2-server -- sudo cat /var/lib/rancher/rke2/server/node-token)
SERVER_IP=$(multipass info rke2-server | grep IPv4 | awk '{print $2}')

# Create agent cloud-init
cat > cloud-init-agent.yaml <<EOF
#cloud-config

package_update: true
packages:
  - curl

write_files:
  - path: /etc/rancher/rke2/config.yaml
    content: |
      server: https://${SERVER_IP}:9345
      token: ${NODE_TOKEN}
      node-name: "rke2-agent1"
    owner: root:root
    permissions: '0600'

runcmd:
  - echo "=== Installing RKE2 Agent ==="
  - curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE="agent" sh -
  - systemctl enable rke2-agent.service
  - systemctl start rke2-agent.service
  - echo "=== RKE2 Agent Ready ==="

final_message: "RKE2 agent joined the cluster!"
EOF

# Launch agent
multipass launch 22.04 \
  --name rke2-agent1 \
  --cpus 2 \
  --memory 2G \
  --disk 10G \
  --cloud-init cloud-init-agent.yaml

# Verify
kubectl get nodes

# Should show both nodes
```

## Quick Setup Script

Create a helper script for rapid deployment:

```bash
cat > setup-rke2-multipass.sh <<'EOF'
#!/bin/bash
set -e

VM_NAME="${1:-rke2-server}"
CPUS="${2:-2}"
MEMORY="${3:-3G}"
DISK="${4:-15G}"

echo "=== Creating RKE2 Cluster ==="
echo "VM: $VM_NAME"
echo "Resources: ${CPUS} CPUs, ${MEMORY} RAM, ${DISK} disk"

# Launch VM
multipass launch 22.04 \
  --name "$VM_NAME" \
  --cpus "$CPUS" \
  --memory "$MEMORY" \
  --disk "$DISK" \
  --cloud-init cloud-init.yaml

# Wait for cloud-init to complete
echo "=== Waiting for cloud-init to complete ==="
multipass exec "$VM_NAME" -- cloud-init status --wait

# Get VM IP
VM_IP=$(multipass info "$VM_NAME" | grep IPv4 | awk '{print $2}')
echo "VM IP: $VM_IP"

# Copy kubeconfig
echo "=== Copying kubeconfig ==="
multipass exec "$VM_NAME" -- sudo cat /etc/rancher/rke2/rke2.yaml > ~/.kube/multipass-rke2-config
sed -i.bak "s/127.0.0.1/$VM_IP/g" ~/.kube/multipass-rke2-config

echo ""
echo "=== RKE2 Cluster Ready! ==="
echo ""
echo "Access cluster:"
echo "  export KUBECONFIG=~/.kube/multipass-rke2-config"
echo "  kubectl get nodes"
echo ""
echo "Shell into VM:"
echo "  multipass shell $VM_NAME"
echo ""
echo "Delete cluster:"
echo "  multipass delete $VM_NAME && multipass purge"
EOF

chmod +x setup-rke2-multipass.sh

# Use the script
./setup-rke2-multipass.sh

# Or with custom settings
./setup-rke2-multipass.sh my-rke2 4 4G 20G
```

## Common Operations

### Check Cluster Status

```bash
# From host
export KUBECONFIG=~/.kube/multipass-rke2-config
kubectl get nodes
kubectl get pods -A

# From VM
multipass shell rke2-server
kubectl get nodes
exit
```

### View RKE2 Logs

```bash
multipass exec rke2-server -- sudo journalctl -u rke2-server -n 50

# Follow logs
multipass exec rke2-server -- sudo journalctl -u rke2-server -f
```

### Restart RKE2

```bash
multipass exec rke2-server -- sudo systemctl restart rke2-server

# Wait for restart
sleep 10
kubectl get nodes
```

### Transfer Files

```bash
# Copy file to VM
multipass transfer myapp.yaml rke2-server:/home/ubuntu/

# Apply from VM
multipass exec rke2-server -- kubectl apply -f /home/ubuntu/myapp.yaml

# Copy from VM
multipass transfer rke2-server:/home/ubuntu/backup.yaml ./
```

### Backup etcd

```bash
multipass exec rke2-server -- sudo /var/lib/rancher/rke2/bin/etcdctl snapshot save /tmp/etcd-backup.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/var/lib/rancher/rke2/server/tls/etcd/server-ca.crt \
  --cert=/var/lib/rancher/rke2/server/tls/etcd/server-client.crt \
  --key=/var/lib/rancher/rke2/server/tls/etcd/server-client.key

# Copy backup to host
multipass transfer rke2-server:/tmp/etcd-backup.db ./
```

## Troubleshooting

### Issue: Cloud-Init Takes Too Long

```bash
# Check cloud-init status
multipass exec rke2-server -- cloud-init status

# View cloud-init logs
multipass exec rke2-server -- cat /var/log/cloud-init-output.log

# If stuck, check for errors
multipass exec rke2-server -- sudo journalctl -u rke2-server
```

### Issue: Cannot Access from Host

```bash
# Verify VM IP
multipass info rke2-server

# Check kubeconfig server address
grep server: ~/.kube/multipass-rke2-config

# Regenerate kubeconfig
VM_IP=$(multipass info rke2-server | grep IPv4 | awk '{print $2}')
multipass exec rke2-server -- sudo cat /etc/rancher/rke2/rke2.yaml > ~/.kube/multipass-rke2-config
sed -i "s/127.0.0.1/$VM_IP/g" ~/.kube/multipass-rke2-config

# Test
export KUBECONFIG=~/.kube/multipass-rke2-config
kubectl get nodes
```

### Issue: Pods Not Starting

```bash
# Check node status
kubectl describe node rke2-server

# Check CNI
kubectl get pods -n kube-system -l k8s-app=canal

# Check events
kubectl get events -A --sort-by='.lastTimestamp'

# Check RKE2 service
multipass exec rke2-server -- sudo systemctl status rke2-server
```

### Issue: VM Out of Resources

```bash
# Check resource usage
multipass exec rke2-server -- htop

# Stop VM and resize
multipass stop rke2-server
multipass set rke2-server --cpus 4 --memory 4G

# Restart
multipass start rke2-server

# Verify
kubectl get nodes
```

## Performance Tips

1. **Use SSD storage**: Dramatically improves etcd performance
2. **Allocate more CPU**: 4 CPUs instead of 2 for faster pod starts
3. **Enable host DNS**: Speeds up image pulls
4. **Use local registry**: For frequently used images

## Daily Workflow

### Start Your Day

```bash
# Check if VM is running
multipass list

# Start if stopped
multipass start rke2-server

# Set kubeconfig
export KUBECONFIG=~/.kube/multipass-rke2-config

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

### Development

```bash
# Deploy app
kubectl apply -f myapp.yaml

# Watch pods
kubectl get pods -n demo -w

# View logs
kubectl logs -f deployment/myapp -n demo

# Test changes quickly
kubectl rollout restart deployment/myapp -n demo
```

### End of Day

```bash
# Option 1: Keep running (minimal resource usage)

# Option 2: Stop VM
multipass stop rke2-server

# Restart next day
multipass start rke2-server
```

## Cleanup

### Remove Test Resources

```bash
kubectl delete namespace demo
```

### Delete Cluster

```bash
# Delete VM
multipass delete rke2-server

# Purge (permanently remove)
multipass purge

# Clean kubeconfig
rm ~/.kube/multipass-rke2-config
```

## Comparison: Multipass vs Vagrant

| Feature | Multipass | Vagrant |
|---------|-----------|---------|
| **Startup** | 30 seconds | 2-3 minutes |
| **RKE2 Install** | 2-3 minutes total | 3-5 minutes total |
| **Cloud-Init** | Native support | Manual script |
| **Resource Usage** | Lower overhead | Higher overhead |
| **Cross-Platform** | Excellent | Good |
| **Ease of Use** | Very simple | More complex |
| **Use Case** | Quick dev/test | Reproducible infra |

## Summary

You now have:
- ✅ Ultra-fast RKE2 cluster (2-3 minutes)
- ✅ CIS hardening enabled by default
- ✅ Secrets encryption configured
- ✅ Cloud-init automation
- ✅ Ingress and metrics included
- ✅ Perfect for rapid secure development
- ✅ Easy multi-node expansion

RKE2 + Multipass = Speed + Security!

## Next Steps

1. **Test security features**: Network Policies, Pod Security
2. **Deploy real apps**: Test with your applications
3. **Try multi-node**: Add agent nodes
4. **Explore CIS compliance**: Run compliance scans
5. **Compare with k3s**: See security vs simplicity trade-offs

## Additional Resources

- [RKE2 Documentation](https://docs.rke2.io/)
- [Multipass Documentation](https://multipass.run/docs)
- [Cloud-Init Reference](https://cloudinit.readthedocs.io/)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes)
