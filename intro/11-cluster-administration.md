# Cluster Administration

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand production cluster architecture and planning
- Manage cluster lifecycle including installation, upgrades, and maintenance
- Implement backup and disaster recovery strategies
- Configure cluster autoscaling and resource management
- Manage multi-node clusters and node lifecycle
- Implement high availability for control plane components
- Monitor cluster health and performance metrics
- Handle cluster networking and DNS configuration
- Manage certificates and cluster security
- Implement cluster policies and governance
- Troubleshoot common cluster-level issues
- Plan for capacity and cost optimization

## 🏗️ Production Cluster Architecture

### Cluster Components Overview

```
┌─────────────────────────────────────────────────────────┐
│                Production Cluster                       │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐ │
│  │                Control Plane                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │ │
│  │  │   Master    │  │   Master    │  │   Master    │ │ │
│  │  │    Node     │  │    Node     │  │    Node     │ │ │
│  │  │             │  │             │  │             │ │ │
│  │  │ • API       │  │ • API       │  │ • API       │ │ │
│  │  │ • etcd      │  │ • etcd      │  │ • etcd      │ │ │
│  │  │ • Scheduler │  │ • Scheduler │  │ • Scheduler │ │ │
│  │  │ • Controller│  │ • Controller│  │ • Controller│ │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘ │ │
│  └─────────────────────────────────────────────────────┘ │
│                              │                           │
│  ┌───────────────────────────┼───────────────────────────┐ │
│  │                    Load Balancer                     │ │
│  └───────────────────────────┼───────────────────────────┘ │
│                              │                           │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                 Worker Nodes                        │ │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │ │
│  │  │   Worker    │  │   Worker    │  │   Worker    │ │ │
│  │  │    Node     │  │    Node     │  │    Node     │ │ │
│  │  │             │  │             │  │             │ │ │
│  │  │ • kubelet   │  │ • kubelet   │  │ • kubelet   │ │ │
│  │  │ • kube-proxy│  │ • kube-proxy│  │ • kube-proxy│ │ │
│  │  │ • Container │  │ • Container │  │ • Container │ │ │
│  │  │   Runtime   │  │   Runtime   │  │   Runtime   │ │ │
│  │  │ • CNI       │  │ • CNI       │  │ • CNI       │ │ │
│  │  └─────────────┘  └─────────────┘  └─────────────┘ │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### High Availability Design Principles

| Component | HA Strategy | Minimum Instances | Considerations |
|-----------|-------------|-------------------|----------------|
| API Server | Active-Active | 3 | Load balanced, shared etcd |
| etcd | Cluster | 3, 5, 7 (odd) | Raft consensus, network latency |
| Scheduler | Active-Passive | 3 | Leader election |
| Controller Manager | Active-Passive | 3 | Leader election |
| Worker Nodes | Distributed | 3+ | Spread across zones |

### Cluster Sizing Guidelines

```yaml
# Cluster sizing considerations
small_cluster:
  nodes: 3-10
  workloads: "Development, testing"
  control_plane: 1 master
  worker_nodes: "2-4 cores, 8-16GB RAM"
  
medium_cluster:
  nodes: 10-100
  workloads: "Staging, small production"
  control_plane: 3 masters
  worker_nodes: "4-8 cores, 16-32GB RAM"
  
large_cluster:
  nodes: 100-1000
  workloads: "Large production"
  control_plane: 3-5 masters
  worker_nodes: "8-16 cores, 32-64GB RAM"
  
enterprise_cluster:
  nodes: 1000+
  workloads: "Enterprise production"
  control_plane: 5+ masters
  worker_nodes: "16+ cores, 64+ GB RAM"
```

## 🚀 Cluster Installation and Bootstrap

### kubeadm Cluster Setup

```bash
# Prerequisites on all nodes
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# Install containerd
sudo apt-get update
sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd

# Install kubeadm, kubelet, kubectl
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Initialize Control Plane

```bash
# Create kubeadm config
cat <<EOF > kubeadm-config.yaml
apiVersion: kubeadm.k8s.io/v1beta3
kind: InitConfiguration
localAPIEndpoint:
  advertiseAddress: 10.0.0.10
  bindPort: 6443
nodeRegistration:
  criSocket: unix:///var/run/containerd/containerd.sock
---
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.28.0
controlPlaneEndpoint: lb.example.com:6443
networking:
  serviceSubnet: 10.96.0.0/12
  podSubnet: 10.244.0.0/16
  dnsDomain: cluster.local
etcd:
  local:
    dataDir: /var/lib/etcd
apiServer:
  certSANs:
  - "lb.example.com"
  - "10.0.0.10"
  - "10.0.0.11"
  - "10.0.0.12"
  extraArgs:
    audit-log-maxage: "30"
    audit-log-maxbackup: "3"
    audit-log-maxsize: "100"
    audit-log-path: /var/log/audit.log
controllerManager:
  extraArgs:
    bind-address: 0.0.0.0
scheduler:
  extraArgs:
    bind-address: 0.0.0.0
---
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
cgroupDriver: systemd
EOF

# Initialize the cluster
sudo kubeadm init --config kubeadm-config.yaml

# Set up kubectl for root user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Install CNI (Calico example)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/tigera-operator.yaml
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/custom-resources.yaml
```

### Add Additional Control Plane Nodes

```bash
# On first master, get join command for control plane
sudo kubeadm token create --print-join-command
sudo kubeadm init phase upload-certs --upload-certs

# On additional master nodes
sudo kubeadm join lb.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <cert-key>
```

### Add Worker Nodes

```bash
# On worker nodes
sudo kubeadm join lb.example.com:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>

# Verify cluster
kubectl get nodes -o wide
kubectl get pods -A
```

## 🔄 Cluster Upgrades and Maintenance

### Upgrade Strategy

```
┌─────────────────────────────────────────────────────────┐
│                Cluster Upgrade Process                   │
├─────────────────────────────────────────────────────────┤
│  1. Plan and Prepare                                    │
│     • Check compatibility matrix                        │
│     • Backup etcd and important data                    │
│     • Test in staging environment                       │
│                                                         │
│  2. Upgrade Control Plane                               │
│     • Upgrade first master node                         │
│     • Upgrade additional master nodes                   │
│     • Verify control plane health                       │
│                                                         │
│  3. Upgrade Worker Nodes                                │
│     • Drain node (cordon + evict pods)                 │
│     • Upgrade kubelet and kubectl                       │
│     • Restart kubelet service                           │
│     • Uncordon node                                     │
│                                                         │
│  4. Verify and Validate                                 │
│     • Check all nodes ready                             │
│     • Verify workload functionality                     │
│     • Run cluster validation tests                      │
└─────────────────────────────────────────────────────────┘
```

### Control Plane Upgrade

```bash
# Check current version
kubectl version --short

# Check upgrade plan
sudo kubeadm upgrade plan

# Upgrade kubeadm on first master
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm=1.28.1-00
sudo apt-mark hold kubeadm

# Verify version
kubeadm version

# Apply upgrade
sudo kubeadm upgrade apply v1.28.1

# Drain the master node
kubectl drain master-1 --ignore-daemonsets --delete-emptydir-data

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt-get update
sudo apt-get install -y kubelet=1.28.1-00 kubectl=1.28.1-00
sudo apt-mark hold kubelet kubectl

# Restart kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# Uncordon the node
kubectl uncordon master-1
```

### Worker Node Upgrade

```bash
# On worker node, upgrade kubeadm
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm=1.28.1-00
sudo apt-mark hold kubeadm

# From master node, drain worker
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# On worker node, upgrade node config
sudo kubeadm upgrade node

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt-get update
sudo apt-get install -y kubelet=1.28.1-00 kubectl=1.28.1-00
sudo apt-mark hold kubelet kubectl

# Restart kubelet
sudo systemctl daemon-reload
sudo systemctl restart kubelet

# From master, uncordon worker
kubectl uncordon worker-1
```

### Automated Upgrade Script

```bash
#!/bin/bash
# upgrade-cluster.sh

set -e

KUBE_VERSION="1.28.1"
UPGRADE_TIMEOUT="10m"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

verify_prerequisites() {
    log "Verifying prerequisites..."
    
    # Check cluster health
    kubectl get nodes
    kubectl get pods -A | grep -v Running | grep -v Completed | grep -v Succeeded || true
    
    # Backup etcd
    log "Creating etcd backup..."
    ETCDCTL_API=3 etcdctl snapshot save backup-$(date +%Y%m%d-%H%M%S).db \
        --endpoints=https://127.0.0.1:2379 \
        --cacert=/etc/kubernetes/pki/etcd/ca.crt \
        --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
        --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
}

upgrade_control_plane() {
    log "Upgrading control plane..."
    
    # Get master nodes
    MASTERS=$(kubectl get nodes -l node-role.kubernetes.io/control-plane= -o name | sed 's/node\///')
    
    for master in $MASTERS; do
        log "Upgrading master: $master"
        
        # Drain node
        kubectl drain $master --ignore-daemonsets --delete-emptydir-data --timeout=$UPGRADE_TIMEOUT
        
        # SSH to node and upgrade (requires passwordless SSH)
        ssh $master "
            sudo apt-mark unhold kubeadm kubelet kubectl
            sudo apt-get update
            sudo apt-get install -y kubeadm=${KUBE_VERSION}-00 kubelet=${KUBE_VERSION}-00 kubectl=${KUBE_VERSION}-00
            sudo apt-mark hold kubeadm kubelet kubectl
            
            if [ '$master' == '$(echo $MASTERS | cut -d' ' -f1)' ]; then
                sudo kubeadm upgrade apply v${KUBE_VERSION} -y
            else
                sudo kubeadm upgrade node
            fi
            
            sudo systemctl daemon-reload
            sudo systemctl restart kubelet
        "
        
        # Uncordon node
        kubectl uncordon $master
        
        # Wait for node to be ready
        kubectl wait --for=condition=Ready node/$master --timeout=$UPGRADE_TIMEOUT
    done
}

upgrade_workers() {
    log "Upgrading worker nodes..."
    
    # Get worker nodes
    WORKERS=$(kubectl get nodes -l '!node-role.kubernetes.io/control-plane' -o name | sed 's/node\///')
    
    for worker in $WORKERS; do
        log "Upgrading worker: $worker"
        
        # Drain node
        kubectl drain $worker --ignore-daemonsets --delete-emptydir-data --timeout=$UPGRADE_TIMEOUT
        
        # SSH to node and upgrade
        ssh $worker "
            sudo apt-mark unhold kubeadm kubelet kubectl
            sudo apt-get update
            sudo apt-get install -y kubeadm=${KUBE_VERSION}-00 kubelet=${KUBE_VERSION}-00 kubectl=${KUBE_VERSION}-00
            sudo apt-mark hold kubeadm kubelet kubectl
            
            sudo kubeadm upgrade node
            sudo systemctl daemon-reload
            sudo systemctl restart kubelet
        "
        
        # Uncordon node
        kubectl uncordon $worker
        
        # Wait for node to be ready
        kubectl wait --for=condition=Ready node/$worker --timeout=$UPGRADE_TIMEOUT
    done
}

verify_upgrade() {
    log "Verifying upgrade..."
    
    # Check all nodes are ready and running correct version
    kubectl get nodes
    kubectl version --short
    
    # Check system pods
    kubectl get pods -n kube-system
    
    # Run cluster validation
    kubeadm config migrate --old-config kubeadm-config.yaml --new-config kubeadm-config-new.yaml || true
}

main() {
    log "Starting cluster upgrade to Kubernetes v${KUBE_VERSION}"
    
    verify_prerequisites
    upgrade_control_plane
    upgrade_workers
    verify_upgrade
    
    log "Cluster upgrade completed successfully!"
}

main "$@"
```

## 💾 Backup and Disaster Recovery

### etcd Backup Strategy

```bash
#!/bin/bash
# etcd-backup.sh

BACKUP_DIR="/var/backups/etcd"
RETENTION_DAYS=30
ETCD_ENDPOINTS="https://127.0.0.1:2379"
ETCD_CACERT="/etc/kubernetes/pki/etcd/ca.crt"
ETCD_CERT="/etc/kubernetes/pki/etcd/healthcheck-client.crt"
ETCD_KEY="/etc/kubernetes/pki/etcd/healthcheck-client.key"

mkdir -p $BACKUP_DIR

# Create backup
BACKUP_FILE="$BACKUP_DIR/etcd-backup-$(date +%Y%m%d-%H%M%S).db"

ETCDCTL_API=3 etcdctl snapshot save $BACKUP_FILE \
    --endpoints=$ETCD_ENDPOINTS \
    --cacert=$ETCD_CACERT \
    --cert=$ETCD_CERT \
    --key=$ETCD_KEY

# Verify backup
ETCDCTL_API=3 etcdctl snapshot status $BACKUP_FILE -w table

# Compress backup
gzip $BACKUP_FILE

# Upload to remote storage (example with AWS S3)
aws s3 cp ${BACKUP_FILE}.gz s3://k8s-backups/etcd/

# Cleanup old backups
find $BACKUP_DIR -name "*.gz" -mtime +$RETENTION_DAYS -delete

echo "Backup completed: ${BACKUP_FILE}.gz"
```

### Automated Backup with CronJob

```yaml
# etcd-backup-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: etcd-backup
  namespace: kube-system
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          hostNetwork: true
          nodeSelector:
            node-role.kubernetes.io/control-plane: ""
          tolerations:
          - operator: Exists
          containers:
          - name: etcd-backup
            image: k8s.gcr.io/etcd:3.5.9-0
            command:
            - /bin/sh
            - -c
            - |
              BACKUP_FILE="/backup/etcd-backup-$(date +%Y%m%d-%H%M%S).db"
              
              ETCDCTL_API=3 etcdctl snapshot save $BACKUP_FILE \
                --endpoints=https://127.0.0.1:2379 \
                --cacert=/etc/kubernetes/pki/etcd/ca.crt \
                --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
                --key=/etc/kubernetes/pki/etcd/healthcheck-client.key
              
              # Verify backup
              ETCDCTL_API=3 etcdctl snapshot status $BACKUP_FILE -w table
              
              # Compress and upload
              gzip $BACKUP_FILE
              aws s3 cp ${BACKUP_FILE}.gz s3://k8s-backups/etcd/
              
              echo "Backup completed successfully"
            env:
            - name: AWS_ACCESS_KEY_ID
              valueFrom:
                secretKeyRef:
                  name: aws-credentials
                  key: access-key-id
            - name: AWS_SECRET_ACCESS_KEY
              valueFrom:
                secretKeyRef:
                  name: aws-credentials
                  key: secret-access-key
            volumeMounts:
            - mountPath: /etc/kubernetes/pki/etcd
              name: etcd-certs
              readOnly: true
            - mountPath: /backup
              name: backup-volume
          volumes:
          - name: etcd-certs
            hostPath:
              path: /etc/kubernetes/pki/etcd
              type: DirectoryOrCreate
          - name: backup-volume
            persistentVolumeClaim:
              claimName: etcd-backup-pvc
          restartPolicy: OnFailure
```

### Disaster Recovery Procedure

```bash
#!/bin/bash
# disaster-recovery.sh

BACKUP_FILE="/path/to/etcd-backup.db"
ETCD_DATA_DIR="/var/lib/etcd"

# Stop etcd and API server
sudo systemctl stop kubelet
sudo systemctl stop etcd

# Backup current data directory
sudo mv $ETCD_DATA_DIR ${ETCD_DATA_DIR}.backup-$(date +%Y%m%d-%H%M%S)

# Restore from backup
sudo ETCDCTL_API=3 etcdctl snapshot restore $BACKUP_FILE \
    --data-dir=$ETCD_DATA_DIR \
    --name=master-1 \
    --initial-cluster=master-1=https://10.0.0.10:2380,master-2=https://10.0.0.11:2380,master-3=https://10.0.0.12:2380 \
    --initial-cluster-token=etcd-cluster-1 \
    --initial-advertise-peer-urls=https://10.0.0.10:2380

# Fix ownership
sudo chown -R etcd:etcd $ETCD_DATA_DIR

# Start services
sudo systemctl start etcd
sudo systemctl start kubelet

# Verify cluster
kubectl get nodes
kubectl get pods -A
```

### Application Backup with Velero

```bash
# Install Velero
wget https://github.com/vmware-tanzu/velero/releases/download/v1.11.1/velero-v1.11.1-linux-amd64.tar.gz
tar -xvf velero-v1.11.1-linux-amd64.tar.gz
sudo mv velero-v1.11.1-linux-amd64/velero /usr/local/bin/

# Configure AWS S3 backend
cat <<EOF > credentials-velero
[default]
aws_access_key_id = <ACCESS_KEY_ID>
aws_secret_access_key = <SECRET_ACCESS_KEY>
EOF

# Install Velero in cluster
velero install \
    --provider aws \
    --plugins velero/velero-plugin-for-aws:v1.7.1 \
    --bucket k8s-velero-backups \
    --backup-location-config region=us-west-2 \
    --snapshot-location-config region=us-west-2 \
    --secret-file ./credentials-velero

# Create backup schedule
velero schedule create daily-backup --schedule "0 2 * * *" --ttl 720h

# Manual backup
velero backup create webapp-backup --include-namespaces webapp-prod

# Restore from backup
velero restore create --from-backup webapp-backup
```

## ⚖️ Cluster Autoscaling

### Cluster Autoscaler Configuration

```yaml
# cluster-autoscaler.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cluster-autoscaler
  namespace: kube-system
  labels:
    app: cluster-autoscaler
spec:
  selector:
    matchLabels:
      app: cluster-autoscaler
  template:
    metadata:
      labels:
        app: cluster-autoscaler
    spec:
      priorityClassName: system-cluster-critical
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        fsGroup: 65534
      serviceAccountName: cluster-autoscaler
      containers:
      - name: cluster-autoscaler
        image: k8s.gcr.io/autoscaling/cluster-autoscaler:v1.27.0
        command:
        - ./cluster-autoscaler
        - --v=4
        - --stderrthreshold=info
        - --cloud-provider=aws
        - --skip-nodes-with-local-storage=false
        - --expander=least-waste
        - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/production-cluster
        - --balance-similar-node-groups
        - --skip-nodes-with-system-pods=false
        - --scale-down-enabled=true
        - --scale-down-delay-after-add=10m
        - --scale-down-unneeded-time=10m
        - --scale-down-utilization-threshold=0.5
        - --max-node-provision-time=15m
        resources:
          limits:
            cpu: 100m
            memory: 600Mi
          requests:
            cpu: 100m
            memory: 600Mi
        env:
        - name: AWS_REGION
          value: us-west-2
        - name: AWS_ROLE_ARN
          value: arn:aws:iam::123456789012:role/cluster-autoscaler-role

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cluster-autoscaler
  namespace: kube-system
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/cluster-autoscaler-role

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-autoscaler
rules:
- apiGroups: [""]
  resources: ["events", "endpoints"]
  verbs: ["create", "patch"]
- apiGroups: [""]
  resources: ["pods/eviction"]
  verbs: ["create"]
- apiGroups: [""]
  resources: ["pods/status"]
  verbs: ["update"]
- apiGroups: [""]
  resources: ["endpoints"]
  resourceNames: ["cluster-autoscaler"]
  verbs: ["get", "update"]
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["watch", "list", "get", "update"]
- apiGroups: [""]
  resources: ["pods", "services", "replicationcontrollers", "persistentvolumeclaims", "persistentvolumes"]
  verbs: ["watch", "list", "get"]
- apiGroups: ["extensions"]
  resources: ["replicasets", "daemonsets"]
  verbs: ["watch", "list", "get"]
- apiGroups: ["policy"]
  resources: ["poddisruptionbudgets"]
  verbs: ["watch", "list"]
- apiGroups: ["apps"]
  resources: ["statefulsets", "replicasets", "daemonsets"]
  verbs: ["watch", "list", "get"]
- apiGroups: ["storage.k8s.io"]
  resources: ["storageclasses", "csinodes", "csidrivers", "csistoragecapacities"]
  verbs: ["watch", "list", "get"]
- apiGroups: ["batch", "extensions"]
  resources: ["jobs"]
  verbs: ["get", "list", "watch", "patch"]
- apiGroups: ["coordination.k8s.io"]
  resources: ["leases"]
  verbs: ["create"]
- apiGroups: ["coordination.k8s.io"]
  resourceNames: ["cluster-autoscaler"]
  resources: ["leases"]
  verbs: ["get", "update"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-autoscaler
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-autoscaler
subjects:
- kind: ServiceAccount
  name: cluster-autoscaler
  namespace: kube-system
```

### Vertical Pod Autoscaler

```yaml
# vpa-recommender.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: webapp-vpa
  namespace: webapp-prod
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  updatePolicy:
    updateMode: "Auto"  # Auto, Initial, or Off
  resourcePolicy:
    containerPolicies:
    - containerName: webapp
      controlledResources: ["cpu", "memory"]
      maxAllowed:
        cpu: 2
        memory: 4Gi
      minAllowed:
        cpu: 100m
        memory: 128Mi

---
# Install VPA (requires metrics-server)
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler/
./hack/vpa-up.sh
```

### Node Lifecycle Management

```yaml
# node-problem-detector.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-problem-detector
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-problem-detector
  template:
    metadata:
      labels:
        app: node-problem-detector
    spec:
      hostNetwork: true
      hostPID: true
      serviceAccountName: node-problem-detector
      containers:
      - name: node-problem-detector
        image: k8s.gcr.io/node-problem-detector/node-problem-detector:v0.8.13
        command:
        - /node-problem-detector
        - --logtostderr
        - --config.system-log-monitor=/config/kernel-monitor.json,/config/docker-monitor.json
        - --config.system-stats-monitor=/config/system-stats-monitor.json
        - --config.custom-plugin-monitor=/config/custom-plugin-monitor.json
        resources:
          limits:
            cpu: 10m
            memory: 80Mi
          requests:
            cpu: 10m
            memory: 80Mi
        volumeMounts:
        - name: log
          mountPath: /var/log
          readOnly: true
        - name: kmsg
          mountPath: /dev/kmsg
          readOnly: true
        - name: localtime
          mountPath: /etc/localtime
          readOnly: true
        - name: config
          mountPath: /config
          readOnly: true
      volumes:
      - name: log
        hostPath:
          path: /var/log/
      - name: kmsg
        hostPath:
          path: /dev/kmsg
      - name: localtime
        hostPath:
          path: /etc/localtime
      - name: config
        configMap:
          name: node-problem-detector-config
      tolerations:
      - operator: Exists
```

## 🔧 Node Management

### Node Cordoning and Draining

```bash
# Cordon node (prevent new pods)
kubectl cordon worker-1

# Drain node (evict all pods)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data --force

# Uncordon node (allow scheduling)
kubectl uncordon worker-1

# Remove node from cluster
kubectl delete node worker-1
```

### Node Taints and Tolerations

```bash
# Add taint to node
kubectl taint nodes worker-1 dedicated=database:NoSchedule

# Remove taint
kubectl taint nodes worker-1 dedicated=database:NoSchedule-

# Add multiple taints
kubectl taint nodes worker-1 environment=production:NoSchedule
kubectl taint nodes worker-1 tier=database:NoExecute
```

```yaml
# Pod with tolerations
apiVersion: v1
kind: Pod
metadata:
  name: database-pod
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "database"
    effect: "NoSchedule"
  - key: "environment"
    operator: "Equal"
    value: "production"
    effect: "NoSchedule"
  containers:
  - name: database
    image: postgres:13
```

### Node Affinity and Anti-Affinity

```yaml
# deployment-with-affinity.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-with-affinity
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values:
                - amd64
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            preference:
              matchExpressions:
              - key: instance-type
                operator: In
                values:
                - m5.large
                - m5.xlarge
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - webapp
            topologyKey: kubernetes.io/hostname
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - webapp
              topologyKey: failure-domain.beta.kubernetes.io/zone
      containers:
      - name: webapp
        image: nginx:alpine
```

## 📊 Cluster Monitoring and Health

### Cluster Health Checks

```bash
#!/bin/bash
# cluster-health-check.sh

echo "=== Cluster Health Check ==="

# Check node status
echo "Node Status:"
kubectl get nodes -o wide

# Check system pods
echo -e "\nSystem Pods:"
kubectl get pods -n kube-system --field-selector=status.phase!=Running,status.phase!=Succeeded

# Check cluster info
echo -e "\nCluster Info:"
kubectl cluster-info

# Check component status
echo -e "\nComponent Status:"
kubectl get componentstatus

# Check API server health
echo -e "\nAPI Server Health:"
kubectl get --raw='/readyz?verbose'

# Check etcd health
echo -e "\nETCD Health:"
kubectl get pods -n kube-system -l component=etcd

# Check resource usage
echo -e "\nResource Usage:"
kubectl top nodes
kubectl top pods -A --sort-by=cpu | head -10

# Check events
echo -e "\nRecent Events:"
kubectl get events --sort-by=.metadata.creationTimestamp -A | tail -20

# Check storage
echo -e "\nStorage Status:"
kubectl get pv
kubectl get pvc -A

# Check ingress
echo -e "\nIngress Status:"
kubectl get ingress -A
```

### Cluster Metrics Collection

```yaml
# metrics-server.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: metrics-server
  namespace: kube-system
spec:
  selector:
    matchLabels:
      k8s-app: metrics-server
  template:
    metadata:
      labels:
        k8s-app: metrics-server
    spec:
      serviceAccountName: metrics-server
      containers:
      - name: metrics-server
        image: k8s.gcr.io/metrics-server/metrics-server:v0.6.4
        args:
        - --cert-dir=/tmp
        - --secure-port=4443
        - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
        - --kubelet-use-node-status-port
        - --metric-resolution=15s
        - --kubelet-insecure-tls  # Remove in production
        resources:
          requests:
            cpu: 100m
            memory: 200Mi
          limits:
            cpu: 100m
            memory: 200Mi
        ports:
        - name: https
          containerPort: 4443
          protocol: TCP
        readinessProbe:
          httpGet:
            path: /readyz
            port: https
            scheme: HTTPS
          periodSeconds: 10
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /livez
            port: https
            scheme: HTTPS
          periodSeconds: 10
          failureThreshold: 3
        securityContext:
          allowPrivilegeEscalation: false
          runAsNonRoot: true
          runAsUser: 1000
          capabilities:
            drop:
            - ALL
        volumeMounts:
        - name: tmp-dir
          mountPath: /tmp
      volumes:
      - name: tmp-dir
        emptyDir: {}
      nodeSelector:
        kubernetes.io/os: linux
      priorityClassName: system-cluster-critical
```

## 🔐 Certificate Management

### Certificate Rotation

```bash
# Check certificate expiration
kubeadm certs check-expiration

# Renew all certificates
sudo kubeadm certs renew all

# Renew specific certificate
sudo kubeadm certs renew apiserver

# Update kubeconfig after renewal
sudo cp /etc/kubernetes/admin.conf ~/.kube/config
```

### Automated Certificate Renewal

```yaml
# cert-renewal-cronjob.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: kubeadm-cert-renewal
  namespace: kube-system
spec:
  schedule: "0 1 1 */3 *"  # Quarterly
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          hostNetwork: true
          nodeSelector:
            node-role.kubernetes.io/control-plane: ""
          tolerations:
          - operator: Exists
          containers:
          - name: cert-renewal
            image: k8s.gcr.io/kubeadm/kubeadm:v1.28.0
            command:
            - /bin/sh
            - -c
            - |
              # Check if renewal is needed (within 30 days)
              if kubeadm certs check-expiration | grep -E '(EXPIRED|[0-9]+d)' | grep -E '([0-2][0-9]d|EXPIRED)'; then
                echo "Certificates need renewal"
                kubeadm certs renew all
                
                # Restart control plane components
                crictl ps | grep kube-apiserver | cut -d' ' -f1 | xargs crictl stop
                crictl ps | grep kube-controller-manager | cut -d' ' -f1 | xargs crictl stop
                crictl ps | grep kube-scheduler | cut -d' ' -f1 | xargs crictl stop
                
                echo "Certificates renewed successfully"
              else
                echo "Certificates are still valid"
              fi
            volumeMounts:
            - mountPath: /etc/kubernetes
              name: k8s-certs
            - mountPath: /var/run/crictl.sock
              name: crictl-sock
          volumes:
          - name: k8s-certs
            hostPath:
              path: /etc/kubernetes
          - name: crictl-sock
            hostPath:
              path: /var/run/crictl.sock
          restartPolicy: OnFailure
```

## 🔧 Hands-on Lab: Production Cluster Setup

### Lab Objective
Set up a production-ready Kubernetes cluster with high availability, monitoring, autoscaling, and backup strategies.

### Step 1: Infrastructure Preparation

```bash
# Prepare 3 master nodes and 3 worker nodes
# Configure load balancer for API server
# Set up shared storage for etcd backup

# Example with cloud provider (AWS)
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --count 3 \
  --instance-type m5.large \
  --key-name my-key \
  --security-group-ids sg-12345678 \
  --subnet-id subnet-12345678 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-master}]'
```

### Step 2: Bootstrap Cluster

```bash
# Initialize first master
sudo kubeadm init --config kubeadm-config.yaml

# Install CNI
kubectl apply -f calico-config.yaml

# Join additional masters
sudo kubeadm join <LOAD_BALANCER>:6443 --token <TOKEN> --discovery-token-ca-cert-hash <HASH> --control-plane --certificate-key <CERT_KEY>

# Join workers
sudo kubeadm join <LOAD_BALANCER>:6443 --token <TOKEN> --discovery-token-ca-cert-hash <HASH>
```

### Step 3: Install Essential Components

```bash
# Install metrics server
kubectl apply -f metrics-server.yaml

# Install cluster autoscaler
kubectl apply -f cluster-autoscaler.yaml

# Install node problem detector
kubectl apply -f node-problem-detector.yaml

# Setup monitoring
helm install prometheus prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
```

### Step 4: Configure Backup

```bash
# Setup etcd backup
kubectl apply -f etcd-backup-cronjob.yaml

# Install Velero for application backup
velero install --provider aws --bucket k8s-backups --backup-location-config region=us-west-2 --snapshot-location-config region=us-west-2 --secret-file credentials-velero

# Create backup schedule
velero schedule create daily-backup --schedule "0 2 * * *" --ttl 720h
```

### Step 5: Test and Validate

```bash
# Run cluster health check
./cluster-health-check.sh

# Test autoscaling
kubectl apply -f test-deployment.yaml
kubectl scale deployment test-deployment --replicas=50

# Test backup and restore
velero backup create test-backup
velero restore create test-restore --from-backup test-backup

# Test node failure
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
```

### Validation Checklist

- [ ] All master nodes are running and healthy
- [ ] All worker nodes are joined and ready
- [ ] Load balancer distributing API requests
- [ ] CNI networking functional across nodes
- [ ] DNS resolution working
- [ ] Metrics server collecting data
- [ ] Cluster autoscaler responding to load
- [ ] Backup system creating regular snapshots
- [ ] Monitoring dashboards showing cluster metrics
- [ ] Certificate renewal configured
- [ ] Node problem detection active

## 📋 Cluster Administration Best Practices

### Security Best Practices

1. **Regular Updates**: Keep Kubernetes and node OS updated
2. **RBAC**: Implement principle of least privilege
3. **Network Policies**: Restrict pod-to-pod communication
4. **Pod Security**: Use Pod Security Standards
5. **Secrets Management**: Use external secret management
6. **Image Security**: Scan container images regularly
7. **Audit Logging**: Enable comprehensive audit logs

### Operational Best Practices

1. **Monitoring**: Implement comprehensive monitoring
2. **Alerting**: Set up meaningful alerts
3. **Documentation**: Maintain runbooks and procedures
4. **Automation**: Automate routine tasks
5. **Testing**: Regular disaster recovery testing
6. **Capacity Planning**: Monitor and plan resource needs
7. **Change Management**: Use GitOps for changes

### Cost Optimization

1. **Resource Requests**: Set appropriate resource requests/limits
2. **Autoscaling**: Use HPA and VPA appropriately
3. **Node Optimization**: Right-size node instances
4. **Spot Instances**: Use spot instances for non-critical workloads
5. **Storage Optimization**: Choose appropriate storage classes
6. **Monitoring**: Track resource usage and costs

## 🔍 Troubleshooting Cluster Issues

### Common Issues and Solutions

```bash
# Node NotReady
kubectl describe node <node-name>
journalctl -u kubelet -f

# Pod Scheduling Issues
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp

# Network Issues
kubectl exec -it <pod-name> -- nslookup kubernetes.default
kubectl logs -n kube-system -l k8s-app=calico-node

# Storage Issues
kubectl describe pv
kubectl describe pvc
kubectl get events -n <namespace>

# Certificate Issues
kubeadm certs check-expiration
openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout

# etcd Issues
kubectl logs -n kube-system etcd-<master-node>
ETCDCTL_API=3 etcdctl endpoint health
```

## 📝 Next Steps

Continue your Kubernetes journey with:

- [Advanced Topics](./13-advanced-topics.md) - Explore service mesh and operators
- [Troubleshooting and Debugging](./14-troubleshooting-debugging.md) - Learn advanced debugging techniques

---

**💡 Key Takeaway**: Production cluster administration requires comprehensive planning, automation, and monitoring. Focus on high availability, security, and operational excellence to ensure reliable Kubernetes operations.