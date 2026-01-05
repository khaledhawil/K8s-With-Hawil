# Storage and Persistence

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand the difference between ephemeral and persistent storage
- Master Persistent Volumes (PV) and Persistent Volume Claims (PVC)
- Configure Storage Classes for dynamic provisioning
- Implement various volume types and use cases
- Handle stateful applications with proper storage patterns

## 📊 Storage Fundamentals

### Why Persistent Storage?

Containers and Pods are ephemeral by design - when they restart, all data is lost. For stateful applications like databases, file systems, and data processing pipelines, we need persistent storage that survives Pod restarts and rescheduling.

### Storage in Kubernetes Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Storage Layer                        │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │    Pod      │  │    Pod      │  │    Pod      │     │
│  │             │  │             │  │             │     │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │     │
│  │ │ Volume  │ │  │ │ Volume  │ │  │ │ Volume  │ │     │
│  │ │ Mount   │ │  │ │ Mount   │ │  │ │ Mount   │ │     │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│         │                 │                 │          │
│         └─────────────────┼─────────────────┘          │
│                           │                            │
│  ┌─────────────────────────┼─────────────────────────┐  │
│  │           Persistent Volume Subsystem             │  │
│  │                         │                         │  │
│  │  ┌─────────────┐  ┌─────┴────┐  ┌─────────────┐   │  │
│  │  │     PVC     │  │    PV    │  │ Storage     │   │  │
│  │  │  (Claim)    │  │ (Volume) │  │ Class       │   │  │
│  │  └─────────────┘  └──────────┘  └─────────────┘   │  │
│  └─────────────────────────────────────────────────────┘  │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐  │
│  │              Physical Storage                       │  │
│  │                                                     │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │  │
│  │  │   NFS    │ │   AWS    │ │  Azure   │ │ Local  │ │  │
│  │  │          │ │   EBS    │ │   Disk   │ │ Disk   │ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └────────┘ │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

## 📁 Volume Types

### Ephemeral Volumes

#### emptyDir
Temporary storage that shares Pod lifecycle:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: cache-volume
      mountPath: /tmp/cache
  - name: sidecar
    image: busybox
    command: ['sh', '-c', 'while true; do date >> /tmp/cache/timestamp; sleep 5; done']
    volumeMounts:
    - name: cache-volume
      mountPath: /tmp/cache
  volumes:
  - name: cache-volume
    emptyDir: {}
```

#### hostPath
Mount directory from the host node:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hostpath-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: host-volume
      mountPath: /host-data
  volumes:
  - name: host-volume
    hostPath:
      path: /var/log
      type: Directory
```

⚠️ **Warning**: hostPath volumes are not portable and should be avoided in production.

### ConfigMap and Secret Volumes

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: config-volume
      mountPath: /etc/config
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: app-config
  - name: secret-volume
    secret:
      secretName: app-secret
```

## 💾 Persistent Volumes (PV)

### What is a Persistent Volume?

A Persistent Volume (PV) is a piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using Storage Classes.

### PV Lifecycle

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Provisioned │───▶│  Available  │───▶│   Bound     │
└─────────────┘    └─────────────┘    └─────────┬───┘
                                                │
┌─────────────┐    ┌─────────────┐              │
│  Released   │◄───│   Failed    │◄─────────────┘
└─────────────┘    └─────────────┘
```

### Creating a Persistent Volume

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 10Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs
  nfs:
    server: nfs-server.example.com
    path: /exports/data
```

### Access Modes

```
┌─────────────────────────────────────────────────────────┐
│                   Access Modes                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │ ReadWriteOnce   │  │ ReadOnlyMany    │              │
│  │     (RWO)       │  │     (ROX)       │              │
│  │                 │  │                 │              │
│  │ • Single node   │  │ • Multiple nodes│              │
│  │ • Read/Write    │  │ • Read only     │              │
│  │ • Most common   │  │ • Shared data   │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐                                   │
│  │ ReadWriteMany   │                                   │
│  │     (RWX)       │                                   │
│  │                 │                                   │
│  │ • Multiple nodes│                                   │
│  │ • Read/Write    │                                   │
│  │ • Shared storage│                                   │
│  └─────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

### Reclaim Policies

```yaml
# Retain - Manual reclamation
persistentVolumeReclaimPolicy: Retain

# Delete - Automatic deletion
persistentVolumeReclaimPolicy: Delete

# Recycle - Basic scrub (deprecated)
persistentVolumeReclaimPolicy: Recycle
```

## 📋 Persistent Volume Claims (PVC)

### What is a PVC?

A Persistent Volume Claim (PVC) is a request for storage by a user. It specifies size, access modes, and storage class requirements.

### PVC Example

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
  storageClassName: fast-ssd
```

### Using PVC in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mysql-pod
spec:
  containers:
  - name: mysql
    image: mysql:8.0
    env:
    - name: MYSQL_ROOT_PASSWORD
      value: "secret"
    volumeMounts:
    - name: mysql-storage
      mountPath: /var/lib/mysql
  volumes:
  - name: mysql-storage
    persistentVolumeClaim:
      claimName: mysql-pvc
```

### PVC in Deployments

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-storage
        persistentVolumeClaim:
          claimName: mysql-pvc
```

## ⚙️ Storage Classes

### What are Storage Classes?

Storage Classes provide a way to describe the "classes" of storage available. They enable dynamic provisioning of Persistent Volumes.

### Storage Class Example

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
allowVolumeExpansion: true
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

### Common Provisioners

```yaml
# AWS EBS
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  fsType: ext4

# Google Cloud Persistent Disk
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-ssd
  replication-type: regional-pd

# Azure Disk
provisioner: kubernetes.io/azure-disk
parameters:
  storageaccounttype: Premium_LRS
  kind: Managed

# NFS Subdir External Provisioner
provisioner: cluster.local/nfs-subdir-external-provisioner
parameters:
  archiveOnDelete: "false"

# Local Storage
provisioner: kubernetes.io/no-provisioner
volumeBindingMode: WaitForFirstConsumer
```

### Volume Binding Modes

```yaml
# Immediate - Bind PV as soon as PVC is created
volumeBindingMode: Immediate

# WaitForFirstConsumer - Wait until Pod using PVC is scheduled
volumeBindingMode: WaitForFirstConsumer
```

## 🏛️ StatefulSets with Storage

### StatefulSet Storage Template

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-cluster
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: "rootpassword"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: mysql-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 20Gi
```

### StatefulSet Storage Characteristics

```
mysql-cluster-0 ──┐
                  │ ┌─────────────────┐
mysql-cluster-1 ──┼─│ Storage Class   │
                  │ │ (fast-ssd)      │
mysql-cluster-2 ──┘ └─────────────────┘
                           │
                           ▼
                  ┌─────────────────┐
                  │ PVC Templates   │
                  │ • mysql-storage │
                  └─────────────────┘
                           │
                           ▼
            ┌──────────────────────────────┐
            │    Individual PVCs           │
            │                              │
            │ mysql-storage-mysql-cluster-0│
            │ mysql-storage-mysql-cluster-1│
            │ mysql-storage-mysql-cluster-2│
            └──────────────────────────────┘
```

## 🔧 Volume Expansion

### Enabling Volume Expansion

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: expandable-storage
provisioner: kubernetes.io/aws-ebs
allowVolumeExpansion: true
parameters:
  type: gp3
```

### Expanding a PVC

```yaml
# Original PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi  # Original size
  storageClassName: expandable-storage

---
# Expanded PVC (edit the existing PVC)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 50Gi  # New larger size
  storageClassName: expandable-storage
```

### Volume Expansion Process

```bash
# 1. Edit the PVC to request more storage
kubectl patch pvc mysql-pvc -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'

# 2. Check expansion status
kubectl describe pvc mysql-pvc

# 3. For file system expansion, restart the Pod
kubectl rollout restart deployment mysql

# 4. Verify new size
kubectl exec mysql-pod -- df -h /var/lib/mysql
```

## 💡 Storage Patterns and Best Practices

### Database Storage Pattern

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        - name: MYSQL_DATABASE
          value: "appdb"
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
        - name: mysql-config
          mountPath: /etc/mysql/conf.d
        livenessProbe:
          exec:
            command:
            - mysqladmin
            - ping
            - -h
            - localhost
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - mysql
            - -h
            - localhost
            - -e
            - "SELECT 1"
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: mysql-config
        configMap:
          name: mysql-config
  volumeClaimTemplates:
  - metadata:
      name: mysql-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: fast-ssd
      resources:
        requests:
          storage: 20Gi
```

### Shared File Storage Pattern

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-storage
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 100Gi
  storageClassName: nfs

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web
        image: nginx
        volumeMounts:
        - name: shared-files
          mountPath: /usr/share/nginx/html
      volumes:
      - name: shared-files
        persistentVolumeClaim:
          claimName: shared-storage
```

### Backup and Restore Pattern

```yaml
# Backup Job
apiVersion: batch/v1
kind: CronJob
metadata:
  name: mysql-backup
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: mysql:8.0
            command:
            - /bin/bash
            - -c
            - |
              mysqldump -h mysql -u root -p$MYSQL_ROOT_PASSWORD \
                --all-databases --single-transaction \
                > /backup/backup-$(date +%Y%m%d%H%M%S).sql
            env:
            - name: MYSQL_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: mysql-secret
                  key: password
            volumeMounts:
            - name: backup-storage
              mountPath: /backup
          volumes:
          - name: backup-storage
            persistentVolumeClaim:
              claimName: backup-pvc
          restartPolicy: OnFailure
```

### Temporary Processing Pattern

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processing
spec:
  template:
    spec:
      containers:
      - name: processor
        image: data-processor:latest
        volumeMounts:
        - name: input-data
          mountPath: /input
          readOnly: true
        - name: output-data
          mountPath: /output
        - name: temp-space
          mountPath: /tmp/processing
      volumes:
      - name: input-data
        persistentVolumeClaim:
          claimName: input-pvc
      - name: output-data
        persistentVolumeClaim:
          claimName: output-pvc
      - name: temp-space
        emptyDir:
          sizeLimit: 10Gi
      restartPolicy: Never
```

## 🔍 Monitoring and Troubleshooting

### Common Storage Commands

```bash
# List PVs
kubectl get pv

# List PVCs
kubectl get pvc

# List Storage Classes
kubectl get storageclass

# Describe PV for details
kubectl describe pv pv-name

# Describe PVC for binding status
kubectl describe pvc pvc-name

# Check Pod volume mounts
kubectl describe pod pod-name

# View storage class details
kubectl describe storageclass fast-ssd
```

### Storage Troubleshooting

#### PVC Stuck in Pending

```bash
# Check PVC status
kubectl describe pvc stuck-pvc

# Common causes:
# 1. No matching PV available
# 2. Storage class doesn't exist
# 3. Insufficient resources
# 4. Node selector constraints

# Check available PVs
kubectl get pv

# Check storage class
kubectl get storageclass
```

#### Pod Stuck in ContainerCreating

```bash
# Check Pod events
kubectl describe pod stuck-pod

# Check volume mount issues
kubectl get events --field-selector involvedObject.name=stuck-pod

# Common causes:
# 1. PVC not bound
# 2. Volume mount path conflicts
# 3. Permission issues
# 4. Storage backend unavailable
```

#### Volume Mount Permissions

```yaml
# Fix permission issues with init container
apiVersion: v1
kind: Pod
metadata:
  name: permission-fix-pod
spec:
  initContainers:
  - name: volume-permission-fix
    image: busybox
    command: ['sh', '-c', 'chown -R 999:999 /var/lib/mysql']
    volumeMounts:
    - name: mysql-storage
      mountPath: /var/lib/mysql
  containers:
  - name: mysql
    image: mysql:8.0
    securityContext:
      runAsUser: 999
      runAsGroup: 999
    volumeMounts:
    - name: mysql-storage
      mountPath: /var/lib/mysql
  volumes:
  - name: mysql-storage
    persistentVolumeClaim:
      claimName: mysql-pvc
```

### Performance Monitoring

```bash
# Check disk usage in Pod
kubectl exec mysql-pod -- df -h

# Monitor disk I/O
kubectl top pods

# Check volume performance
kubectl exec mysql-pod -- iostat -x 1

# Monitor storage metrics (if metrics-server is installed)
kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods | jq '.items[] | select(.metadata.name=="mysql-pod") | .containers[].usage'
```

## 🔧 Hands-on Lab: Complete Storage Setup

### Lab Objective
Deploy a WordPress application with persistent MySQL database and shared file storage.

### Step 1: Create Storage Classes

```yaml
# storage-classes.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: mysql-storage
provisioner: kubernetes.io/aws-ebs  # Change based on your environment
parameters:
  type: gp3
  iops: "3000"
allowVolumeExpansion: true
reclaimPolicy: Delete

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: shared-storage
provisioner: cluster.local/nfs-subdir-external-provisioner
parameters:
  archiveOnDelete: "false"
reclaimPolicy: Delete
```

### Step 2: Deploy MySQL with Persistent Storage

```yaml
# mysql-secret.yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  password: cm9vdHBhc3N3b3Jk  # base64 encoded "rootpassword"

---
# mysql.yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  clusterIP: None
  selector:
    app: mysql
  ports:
  - port: 3306

---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
        env:
        - name: MYSQL_ROOT_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mysql-secret
              key: password
        - name: MYSQL_DATABASE
          value: wordpress
        - name: MYSQL_USER
          value: wpuser
        - name: MYSQL_PASSWORD
          value: wppass
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-storage
          mountPath: /var/lib/mysql
  volumeClaimTemplates:
  - metadata:
      name: mysql-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: mysql-storage
      resources:
        requests:
          storage: 20Gi
```

### Step 3: Deploy WordPress with Shared Storage

```yaml
# wordpress.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: wordpress-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
  storageClassName: shared-storage

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: wordpress
spec:
  replicas: 2
  selector:
    matchLabels:
      app: wordpress
  template:
    metadata:
      labels:
        app: wordpress
    spec:
      containers:
      - name: wordpress
        image: wordpress:latest
        env:
        - name: WORDPRESS_DB_HOST
          value: mysql:3306
        - name: WORDPRESS_DB_NAME
          value: wordpress
        - name: WORDPRESS_DB_USER
          value: wpuser
        - name: WORDPRESS_DB_PASSWORD
          value: wppass
        ports:
        - containerPort: 80
        volumeMounts:
        - name: wordpress-storage
          mountPath: /var/www/html
      volumes:
      - name: wordpress-storage
        persistentVolumeClaim:
          claimName: wordpress-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: wordpress
spec:
  type: LoadBalancer
  selector:
    app: wordpress
  ports:
  - port: 80
    targetPort: 80
```

### Step 4: Deploy and Verify

```bash
# Apply configurations
kubectl apply -f storage-classes.yaml
kubectl apply -f mysql-secret.yaml
kubectl apply -f mysql.yaml
kubectl apply -f wordpress.yaml

# Verify storage
kubectl get pv,pvc
kubectl get storageclass

# Verify applications
kubectl get pods
kubectl get services

# Test WordPress
kubectl port-forward service/wordpress 8080:80
# Open http://localhost:8080
```

### Step 5: Test Storage Persistence

```bash
# Scale down WordPress
kubectl scale deployment wordpress --replicas=0

# Scale back up
kubectl scale deployment wordpress --replicas=2

# Verify data persistence (WordPress should retain configuration)

# Test MySQL data persistence
kubectl delete pod mysql-0
kubectl get pods -w  # Watch MySQL restart

# Verify database data is intact
kubectl exec mysql-0 -- mysql -u wpuser -pwppass -e "SHOW DATABASES;"
```

### Validation Checklist

- [ ] MySQL StatefulSet running with persistent storage
- [ ] WordPress Deployment running with shared storage
- [ ] Data persists across Pod restarts
- [ ] Storage can be expanded (test with PVC patch)
- [ ] Monitoring shows proper disk usage

## 📝 Best Practices Summary

### Storage Selection

1. **Use appropriate access modes**:
   - RWO for databases and single-instance apps
   - RWX for shared file systems
   - ROX for shared read-only data

2. **Choose correct storage classes**:
   - SSD for databases and high-performance apps
   - Standard for general purpose
   - Network storage for shared access

3. **Plan for backup and disaster recovery**:
   - Regular backup jobs
   - Cross-region replication
   - Point-in-time recovery

### Performance Optimization

1. **Use local storage when possible** for best performance
2. **Implement resource limits** to prevent storage exhaustion
3. **Monitor storage metrics** and set up alerts
4. **Use appropriate file systems** (ext4, xfs) for workload

### Security Considerations

1. **Encrypt data at rest** and in transit
2. **Use appropriate RBAC** for storage resources
3. **Implement Pod Security Policies** for volume restrictions
4. **Regular security scanning** of storage infrastructure

## 📝 Next Steps

Now that you understand storage and persistence, proceed to:

- [Security and RBAC](./07-security-rbac.md) - Implement production-grade security
- [Monitoring and Observability](./08-monitoring-observability.md) - Monitor your persistent workloads

---

**💡 Key Takeaway**: Proper storage planning is crucial for stateful applications. Choose the right storage class, implement proper backup strategies, and monitor storage performance to ensure reliable, persistent applications in Kubernetes.