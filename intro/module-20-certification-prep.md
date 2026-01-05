# Module 20: Certification Preparation

> **Prerequisites**: Modules 1-19 (Complete Kubernetes Journey)  
> **Level**: Intermediate to Expert  
> **Duration**: 6-8 hours  
> **Objective**: Prepare for CKA, CKAD, and CKS certifications with practice exams and study strategies

## Overview

This final module provides comprehensive preparation for Kubernetes certifications including Certified Kubernetes Administrator (CKA), Certified Kubernetes Application Developer (CKAD), and Certified Kubernetes Security Specialist (CKS). The module includes practice scenarios, exam strategies, and hands-on labs that mirror the certification environments.

## Table of Contents

1. [Certification Overview](#certification-overview)
2. [CKA Preparation](#cka-preparation)
3. [CKAD Preparation](#ckad-preparation)
4. [CKS Preparation](#cks-preparation)
5. [Exam Environment Setup](#exam-environment-setup)
6. [Practice Scenarios](#practice-scenarios)
7. [Study Strategies](#study-strategies)
8. [Mock Exams](#mock-exams)
9. [Final Review](#final-review)

---

## Certification Overview

### Certification Comparison

| Aspect | CKA | CKAD | CKS |
|--------|-----|------|-----|
| **Focus** | Cluster Administration | Application Development | Security |
| **Duration** | 2 hours | 2 hours | 2 hours |
| **Questions** | 15-20 | 15-20 | 15-20 |
| **Passing Score** | 66% | 66% | 67% |
| **Validity** | 3 years | 3 years | 2 years |
| **Prerequisites** | None | None | Valid CKA or CKAD |

### Exam Environment

- **Remote proctored exam** via PSI Services
- **Command line only** - no GUI tools
- **Single terminal** with kubectl, vim, nano
- **Kubernetes documentation** access allowed
- **Multiple clusters** (usually 6-8)
- **Ubuntu 18.04/20.04** environment

---

## CKA Preparation

### CKA Exam Domains

1. **Cluster Architecture, Installation & Configuration** (25%)
2. **Workloads & Scheduling** (15%)
3. **Services & Networking** (20%)
4. **Storage** (10%)
5. **Troubleshooting** (30%)

### CKA Practice Scenarios

**Scenario 1: Cluster Management**

```bash
# Context switching (Critical skill!)
kubectl config get-contexts
kubectl config use-context cluster1

# Node management
kubectl get nodes
kubectl describe node worker1
kubectl cordon worker1
kubectl drain worker1 --ignore-daemonsets --force
kubectl uncordon worker1

# Cluster component troubleshooting
sudo systemctl status kubelet
sudo systemctl restart kubelet
sudo journalctl -u kubelet -f

# etcd backup and restore
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir /var/lib/etcd-backup
```

**Scenario 2: Workload Management**

```yaml
# Multi-container pod with init container
apiVersion: v1
kind: Pod
metadata:
  name: multi-container-pod
spec:
  initContainers:
  - name: init-container
    image: busybox:1.35
    command: ['sh', '-c', 'echo "Initialization complete" > /shared/init.log']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  containers:
  - name: web-server
    image: nginx:1.24
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-data
      mountPath: /usr/share/nginx/html
  - name: log-processor
    image: busybox:1.35
    command: ['sh', '-c', 'while true; do echo "Processing logs..." >> /shared/app.log; sleep 60; done']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  volumes:
  - name: shared-data
    emptyDir: {}
```

**Scenario 3: Network Troubleshooting**

```bash
# Service and endpoint debugging
kubectl get svc
kubectl get endpoints
kubectl describe svc my-service

# DNS troubleshooting
kubectl run test-pod --image=busybox:1.35 --rm -it -- nslookup kubernetes.default
kubectl run test-pod --image=busybox:1.35 --rm -it -- nslookup my-service.default.svc.cluster.local

# Network policy testing
kubectl exec test-pod -- wget -qO- --timeout=5 target-service
```

**Scenario 4: Storage Configuration**

```yaml
# StorageClass and PVC
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-storage
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 10Gi
```

### CKA Quick Commands

```bash
# Essential alias and exports
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period 0"

# Quick resource creation
k run nginx --image=nginx
k create deploy webapp --image=nginx --replicas=3
k expose deploy webapp --port=80 --type=ClusterIP
k scale deploy webapp --replicas=5

# YAML generation shortcuts
k run nginx --image=nginx $do > pod.yaml
k create deploy webapp --image=nginx $do > deployment.yaml
k create svc clusterip webapp --tcp=80:80 $do > service.yaml

# Quick edits
k edit deploy webapp
k patch deploy webapp -p '{"spec":{"replicas":5}}'

# Resource inspection
k get all -A
k describe node worker1
k logs deploy/webapp --all-containers=true -f
```

## CKAD Preparation

### CKAD Exam Domains

1. **Application Design and Build** (20%)
2. **Application Deployment** (20%)
3. **Application Observability and Maintenance** (15%)
4. **Application Environment, Configuration and Security** (25%)
5. **Services and Networking** (20%)

### CKAD Practice Scenarios

**Scenario 1: Multi-Container Applications**

```yaml
# Sidecar pattern
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp-with-sidecar
spec:
  replicas: 2
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginx:1.24
        ports:
        - containerPort: 80
        volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
      - name: log-shipper
        image: fluent/fluent-bit:2.1
        volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
        - name: fluent-config
          mountPath: /fluent-bit/etc
      volumes:
      - name: logs
        emptyDir: {}
      - name: fluent-config
        configMap:
          name: fluent-config
```

**Scenario 2: Configuration Management**

```yaml
# ConfigMap and Secret usage
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db.example.com:5432/myapp"
  log_level: "info"
  app.properties: |
    server.port=8080
    server.host=0.0.0.0
    database.pool.size=10
---
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  database_password: cGFzc3dvcmQxMjM=  # password123
  api_key: YWJjZGVmZ2hpams=  # abcdefghijk
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: configured-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: configured-app
  template:
    metadata:
      labels:
        app: configured-app
    spec:
      containers:
      - name: app
        image: nginx:1.24
        env:
        - name: DATABASE_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: database_url
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database_password
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: log_level
        envFrom:
        - configMapRef:
            name: app-config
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
          secretName: app-secrets
```

**Scenario 3: Probes and Health Checks**

```yaml
# Comprehensive health checking
apiVersion: apps/v1
kind: Deployment
metadata:
  name: health-checked-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: health-app
  template:
    metadata:
      labels:
        app: health-app
    spec:
      containers:
      - name: app
        image: nginx:1.24
        ports:
        - containerPort: 80
        startupProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 10
        livenessProbe:
          httpGet:
            path: /health
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

**Scenario 4: Jobs and CronJobs**

```yaml
# Batch processing with Jobs
apiVersion: batch/v1
kind: Job
metadata:
  name: data-processor
spec:
  completions: 5
  parallelism: 2
  backoffLimit: 3
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: processor
        image: busybox:1.35
        command: ['sh', '-c', 'echo "Processing data batch..." && sleep 30 && echo "Done"']
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
---
# Scheduled data cleanup
apiVersion: batch/v1
kind: CronJob
metadata:
  name: data-cleanup
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: cleanup
            image: busybox:1.35
            command: ['sh', '-c', 'echo "Cleaning up old data..." && find /data -mtime +7 -delete']
            volumeMounts:
            - name: data
              mountPath: /data
          volumes:
          - name: data
            emptyDir: {}
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

### CKAD Quick Patterns

```bash
# Pod with resource limits
k run limited-pod --image=nginx --limits="cpu=200m,memory=256Mi" --requests="cpu=100m,memory=128Mi"

# Deployment with environment variables
k create deploy env-app --image=nginx
k set env deploy/env-app DATABASE_URL=postgres://db:5432/app

# Service exposure patterns
k expose deploy webapp --port=80 --target-port=8080 --type=ClusterIP
k expose pod nginx --port=80 --type=NodePort

# Job creation
k create job data-job --image=busybox -- sh -c 'echo "Processing..." && sleep 30'

# ConfigMap creation
k create configmap app-config --from-literal=key1=value1 --from-literal=key2=value2
k create configmap file-config --from-file=config.properties
```

## CKS Preparation

### CKS Exam Domains

1. **Cluster Setup** (10%)
2. **Cluster Hardening** (15%)
3. **System Hardening** (15%)
4. **Minimize Microservice Vulnerabilities** (20%)
5. **Supply Chain Security** (20%)
6. **Monitoring, Logging and Runtime Security** (20%)

### CKS Practice Scenarios

**Scenario 1: Pod Security Standards**

```yaml
# Enforcing Pod Security Standards
apiVersion: v1
kind: Namespace
metadata:
  name: secure-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
---
# Compliant secure pod
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
  namespace: secure-namespace
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    runAsGroup: 65534
    fsGroup: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: secure-container
    image: nginx:1.24-alpine
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL
        add:
        - NET_BIND_SERVICE
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
    volumeMounts:
    - name: tmp
      mountPath: /tmp
    - name: var-cache
      mountPath: /var/cache/nginx
    - name: var-run
      mountPath: /var/run
  volumes:
  - name: tmp
    emptyDir: {}
  - name: var-cache
    emptyDir: {}
  - name: var-run
    emptyDir: {}
```

**Scenario 2: Network Policies**

```yaml
# Comprehensive network security
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: secure-app-policy
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: secure-app
      tier: backend
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: production
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 9090
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: production
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to: {}
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to: {}
    ports:
    - protocol: TCP
      port: 443
```

**Scenario 3: RBAC Security**

```yaml
# Least privilege RBAC
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-service-account
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: app-role
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get"]
  resourceNames: ["app-config"]
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get"]
  resourceNames: ["app-secrets"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-rolebinding
  namespace: production
subjects:
- kind: ServiceAccount
  name: app-service-account
  namespace: production
roleRef:
  kind: Role
  name: app-role
  apiGroup: rbac.authorization.k8s.io
```

**Scenario 4: Runtime Security with Falco**

```yaml
# Falco security monitoring
apiVersion: v1
kind: ConfigMap
metadata:
  name: falco-rules
  namespace: falco-system
data:
  custom_rules.yaml: |
    - rule: Detect Shell in Container
      desc: Detect shell spawned in container
      condition: >
        spawned_process and container and
        proc.name in (bash, sh, zsh, csh, ksh, fish)
      output: >
        Shell spawned in container (user=%user.name user_loginuid=%user.loginuid
        command=%proc.cmdline pid=%proc.pid container_id=%container.id
        container_name=%container.name image=%container.image.repository:%container.image.tag)
      priority: WARNING
      tags: [shell, mitre_execution]

    - rule: Detect Cryptocurrency Mining
      desc: Detect cryptocurrency mining activities
      condition: >
        spawned_process and
        (proc.name in (xmrig, xmr-stak, cpuminer, minerd, stratum) or
         proc.cmdline contains "stratum+tcp" or
         proc.cmdline contains "xmr" or
         proc.cmdline contains "cryptonight")
      output: >
        Cryptocurrency mining detected (user=%user.name command=%proc.cmdline
        container=%container.name image=%container.image.repository)
      priority: CRITICAL
      tags: [cryptocurrency, mitre_impact]

    - rule: Sensitive File Access
      desc: Detect access to sensitive files
      condition: >
        open_read and
        (fd.name startswith /etc/passwd or
         fd.name startswith /etc/shadow or
         fd.name startswith /etc/sudoers or
         fd.name startswith /root/.ssh)
      output: >
        Sensitive file accessed (user=%user.name command=%proc.cmdline
        file=%fd.name container=%container.name)
      priority: HIGH
      tags: [filesystem, mitre_credential_access]
```

### CKS Security Commands

```bash
# Pod security scanning
kubectl auth can-i create pods --as=system:serviceaccount:default:default
kubectl auth can-i get secrets --as=system:serviceaccount:kube-system:default

# Network policy testing
kubectl run test-pod --image=busybox:1.35 --rm -it -- sh
# Inside pod: wget -qO- --timeout=5 target-service

# Security context validation
kubectl get pods -o jsonpath='{.items[*].spec.securityContext}'
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].securityContext}'

# Secret and ConfigMap security
kubectl get secrets --all-namespaces
kubectl get configmaps --all-namespaces
kubectl describe secret mysecret

# Runtime security monitoring
kubectl logs -n falco-system daemonset/falco -f
kubectl top pods --all-namespaces --sort-by=cpu
```

## Exam Environment Setup

### Local Practice Environment

```bash
# Set up practice clusters with kubeadm
# Cluster 1 - Control plane + 2 workers
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=192.168.1.10

# Join worker nodes
sudo kubeadm join 192.168.1.10:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>

# Install CNI
kubectl apply -f https://raw.githubusercontent.com/flannel-io/flannel/master/Documentation/kube-flannel.yml

# Set up multiple contexts
kubectl config set-cluster cluster1 --server=https://192.168.1.10:6443
kubectl config set-cluster cluster2 --server=https://192.168.1.20:6443
kubectl config set-context cluster1 --cluster=cluster1 --user=kubernetes-admin
kubectl config set-context cluster2 --cluster=cluster2 --user=kubernetes-admin
```

### Essential Tools and Aliases

```bash
# .bashrc additions for exam
alias k=kubectl
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgd='kubectl get deploy'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kdes='kubectl describe'
alias klog='kubectl logs'
alias kexec='kubectl exec -it'

export do="--dry-run=client -o yaml"
export now="--force --grace-period 0"

# Vim configuration
echo "set number" >> ~/.vimrc
echo "set tabstop=2" >> ~/.vimrc
echo "set shiftwidth=2" >> ~/.vimrc
echo "set expandtab" >> ~/.vimrc

# JSON/YAML tools
sudo apt-get install jq -y
pip3 install yq
```

## Practice Scenarios

### Time-Pressured Scenarios

**5-Minute Challenges:**

```bash
# Challenge 1: Create and expose a deployment
k create deploy webapp --image=nginx:1.24 --replicas=3
k expose deploy webapp --port=80 --type=ClusterIP
k scale deploy webapp --replicas=5

# Challenge 2: Create a pod with specific requirements
k run debug-pod --image=busybox:1.35 --restart=Never -- sleep 3600
k exec debug-pod -- nslookup kubernetes.default

# Challenge 3: Fix a broken deployment
k get deploy broken-app -o yaml > /tmp/broken-app.yaml
# Edit and fix issues
k replace -f /tmp/broken-app.yaml

# Challenge 4: Create a persistent volume
cat <<EOF | k apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-volume
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/pv-volume
EOF
```

**10-Minute Challenges:**

```bash
# Challenge 1: Multi-container pod with shared volume
cat <<EOF | k apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume-pod
spec:
  containers:
  - name: writer
    image: busybox:1.35
    command: ['sh', '-c', 'while true; do echo "Hello from writer" >> /shared/message.txt; sleep 5; done']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  - name: reader
    image: busybox:1.35
    command: ['sh', '-c', 'while true; do cat /shared/message.txt; sleep 10; done']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  volumes:
  - name: shared-data
    emptyDir: {}
EOF

# Challenge 2: Troubleshoot network connectivity
k run test-pod --image=busybox:1.35 --rm -it -- sh
# Test DNS, service connectivity, external access

# Challenge 3: RBAC setup
k create serviceaccount limited-user
k create role pod-reader --verb=get,list,watch --resource=pods
k create rolebinding pod-reader-binding --role=pod-reader --serviceaccount=default:limited-user
```

## Study Strategies

### Week-by-Week Study Plan

**Week 1-2: Foundation (CKA Focus)**
- Complete Modules 1-6 (Fundamentals through Security)
- Practice basic kubectl commands daily
- Set up local cluster environment
- Focus on cluster architecture and components

**Week 3-4: Workloads and Networking (CKAD Focus)**
- Complete Modules 7-11 (Configuration through GitOps)
- Practice application deployment patterns
- Master configuration management
- Focus on troubleshooting application issues

**Week 5-6: Advanced Topics and Security (CKS Focus)**
- Complete Modules 12-19 (Administration through Enterprise)
- Practice security scenarios
- Master network policies and RBAC
- Focus on cluster hardening

**Week 7-8: Intensive Practice**
- Complete practice exams daily
- Time-pressured scenario practice
- Weak area reinforcement
- Mock exam environment practice

### Daily Practice Routine

```bash
# 30-minute daily practice session
# 1. Context switching practice (5 minutes)
kubectl config get-contexts
kubectl config use-context cluster1
kubectl config use-context cluster2

# 2. Quick deployment practice (10 minutes)
k create deploy nginx --image=nginx:1.24 --replicas=3
k expose deploy nginx --port=80
k scale deploy nginx --replicas=5
k set image deploy/nginx nginx=nginx:1.25
k rollout status deploy/nginx
k rollout undo deploy/nginx

# 3. Troubleshooting practice (10 minutes)
k get events --sort-by='.lastTimestamp'
k describe pod failing-pod
k logs failing-pod --previous

# 4. YAML generation practice (5 minutes)
k run test-pod --image=busybox:1.35 $do > pod.yaml
k create deploy test-deploy --image=nginx $do > deploy.yaml
k create svc clusterip test-svc --tcp=80:80 $do > svc.yaml
```

## Mock Exams

### CKA Mock Exam

**Question 1 (5 points):** Create a new namespace called `production` and deploy a pod named `web-server` with the nginx:1.24 image. The pod should have resource requests of 100m CPU and 128Mi memory.

```bash
# Solution
kubectl create namespace production
kubectl run web-server --image=nginx:1.24 --namespace=production \
  --requests="cpu=100m,memory=128Mi"
```

**Question 2 (10 points):** Create a deployment called `backend` in the `production` namespace with 3 replicas using the nginx:1.24 image. Expose this deployment with a ClusterIP service on port 80.

```bash
# Solution
kubectl create deployment backend --image=nginx:1.24 --replicas=3 --namespace=production
kubectl expose deployment backend --port=80 --namespace=production
```

**Question 3 (15 points):** Create a PersistentVolume named `pv-log` with 1Gi capacity, ReadWriteOnce access mode, and hostPath `/opt/volume/nginx`. Then create a PersistentVolumeClaim that uses this PV.

```yaml
# Solution
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-log
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /opt/volume/nginx
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-log
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### CKAD Mock Exam

**Question 1 (8 points):** Create a multi-container pod with two containers: one nginx:1.24 container and one busybox:1.35 container that runs `sleep 3600`. Both containers should share an emptyDir volume mounted at `/shared`.

```yaml
# Solution
apiVersion: v1
kind: Pod
metadata:
  name: multi-container
spec:
  containers:
  - name: nginx
    image: nginx:1.24
    volumeMounts:
    - name: shared-vol
      mountPath: /shared
  - name: busybox
    image: busybox:1.35
    command: ['sleep', '3600']
    volumeMounts:
    - name: shared-vol
      mountPath: /shared
  volumes:
  - name: shared-vol
    emptyDir: {}
```

**Question 2 (12 points):** Create a deployment with the following requirements:
- Name: `web-app`
- Image: `nginx:1.24`
- Replicas: `3`
- CPU requests: `100m`
- Memory requests: `128Mi`
- CPU limits: `500m`
- Memory limits: `512Mi`
- Liveness probe: HTTP GET on path `/` port `80`
- Readiness probe: HTTP GET on path `/` port `80`

```yaml
# Solution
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
      - name: nginx
        image: nginx:1.24
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

### CKS Mock Exam

**Question 1 (10 points):** Create a pod security policy that denies privileged containers and requires containers to run as non-root users.

```yaml
# Solution (Using Pod Security Standards)
apiVersion: v1
kind: Namespace
metadata:
  name: secure-ns
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

**Question 2 (15 points):** Create a NetworkPolicy that allows ingress traffic to pods with label `app=database` only from pods with label `app=backend` on port 5432.

```yaml
# Solution
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-access
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
    ports:
    - protocol: TCP
      port: 5432
```

## Final Review

### Pre-Exam Checklist

**Technical Preparation:**
- [ ] Can switch between contexts quickly
- [ ] Comfortable with vim/nano for YAML editing
- [ ] Know kubectl commands without documentation
- [ ] Can troubleshoot common issues quickly
- [ ] Understand time management for exam

**Environment Setup:**
- [ ] Tested remote proctoring setup
- [ ] Clean, quiet exam environment
- [ ] Reliable internet connection
- [ ] Valid ID ready
- [ ] Understand exam interface

**Knowledge Areas:**
- [ ] **CKA**: Cluster management, networking, storage, troubleshooting
- [ ] **CKAD**: Application lifecycle, configuration, observability
- [ ] **CKS**: Security policies, hardening, monitoring

### Last-Minute Tips

**During the Exam:**
1. **Read questions carefully** - understand requirements completely
2. **Manage time** - don't spend too long on any single question
3. **Use kubectl shortcuts** - alias and abbreviations save time
4. **Verify solutions** - test pods, services, and connections
5. **Skip and return** - tackle easier questions first

**Common Pitfalls:**
- Forgetting to switch contexts
- Not verifying pod status after creation
- Missing resource requirements or labels
- Incorrect YAML indentation
- Not reading the namespace requirement

**Time Management:**
- 2 hours = 120 minutes for ~17 questions
- Aim for 5-7 minutes per question
- Leave 15 minutes for review
- Mark difficult questions for later

### Certification Maintenance

**Continuing Education:**
- Join Kubernetes community slack
- Follow Kubernetes releases and changes
- Practice with new features regularly
- Contribute to open source projects
- Attend KubeCon and local meetups

**Recertification:**
- CKA/CKAD: Valid for 3 years
- CKS: Valid for 2 years
- Must retake exam before expiration
- Consider advanced certifications (CKS after CKA/CKAD)

## Summary

This comprehensive certification preparation module provides:

- **Complete exam coverage** for CKA, CKAD, and CKS
- **Hands-on practice scenarios** mirroring real exam questions
- **Time management strategies** and study plans
- **Mock exams** with solutions and explanations
- **Environment setup** guidance for exam success

**Key Success Factors:**
1. **Consistent practice** with timed scenarios
2. **Hands-on experience** with real clusters
3. **Command memorization** for speed
4. **Troubleshooting skills** for complex scenarios
5. **Time management** during the exam

**Remember:** The certifications validate practical skills. Focus on understanding concepts deeply rather than memorizing answers. Practice regularly, stay current with Kubernetes developments, and approach the exam with confidence in your hands-on experience.

Congratulations on completing the comprehensive Kubernetes learning journey! Whether you're pursuing certifications or applying these skills in production, you now have the knowledge and practical experience to succeed with Kubernetes at any scale.

---

## Additional Resources

### Official Documentation
- [CKA Exam Curriculum](https://github.com/cncf/curriculum)
- [CKAD Exam Curriculum](https://github.com/cncf/curriculum)
- [CKS Exam Curriculum](https://github.com/cncf/curriculum)

### Practice Platforms
- [Killer Shell](https://killer.sh/) - Official practice exams
- [KodeKloud](https://kodekloud.com/) - Interactive scenarios
- [Linux Academy](https://linuxacademy.com/) - Hands-on labs

### Community Resources
- [Kubernetes Slack](https://kubernetes.slack.com/)
- [r/kubernetes](https://reddit.com/r/kubernetes)
- [Stack Overflow Kubernetes](https://stackoverflow.com/questions/tagged/kubernetes)
- [CNCF Landscape](https://landscape.cncf.io/)

### Books and Guides
- "Kubernetes in Action" by Marko Lukša
- "Kubernetes Up & Running" by Kelsey Hightower
- "Programming Kubernetes" by Michael Hausenblas
- "Kubernetes Security" by Liz Rice