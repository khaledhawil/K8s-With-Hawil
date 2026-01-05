# Workload Resources

## 🎯 Overview

Workload resources are the fundamental building blocks for running applications in Kubernetes. They define how your applications are deployed, scaled, and managed. This document covers the essential workload resources and their use cases.

## 📦 Pods

### What is a Pod?

A **Pod** is the smallest and simplest unit in the Kubernetes object model. It represents a single instance of a running process in your cluster.

#### Key Characteristics

- Contains one or more containers (usually just one)
- Containers in a Pod share storage and network
- Pods are ephemeral and replaceable
- Each Pod gets a unique IP address

#### Pod Lifecycle

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Pending   │───▶│   Running   │───▶│  Succeeded  │
└─────────────┘    └─────────┬───┘    └─────────────┘
                             │
                             ▼
                   ┌─────────────┐
                   │   Failed    │
                   └─────────────┘
```

#### Basic Pod Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.21
    ports:
    - containerPort: 80
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

#### Multi-Container Pod Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-pod
spec:
  containers:
  - name: web-server
    image: nginx:1.21
    ports:
    - containerPort: 80
    volumeMounts:
    - name: shared-storage
      mountPath: /var/www/html
  - name: log-processor
    image: busybox
    command: ['sh', '-c', 'tail -f /var/log/access.log']
    volumeMounts:
    - name: shared-storage
      mountPath: /var/log
  volumes:
  - name: shared-storage
    emptyDir: {}
```

## 🚀 Deployments

### What is a Deployment?

A **Deployment** provides declarative updates for Pods and ReplicaSets. It's the recommended way to deploy stateless applications.

#### Key Features

- **Rolling Updates**: Zero-downtime deployments
- **Rollback**: Easy rollback to previous versions
- **Scaling**: Easy horizontal scaling
- **Self-healing**: Automatic Pod replacement

#### Deployment Architecture

```
┌─────────────────────────────────────┐
│           Deployment                │
├─────────────────────────────────────┤
│  Desired State: 3 replicas          │
│  Strategy: RollingUpdate            │
│  Image: nginx:1.21                  │
└─────────────┬───────────────────────┘
              │ manages
              ▼
┌─────────────────────────────────────┐
│           ReplicaSet                │
├─────────────────────────────────────┤
│  Current Replicas: 3                │
│  Ready Replicas: 3                  │
└─────────────┬───────────────────────┘
              │ creates & manages
              ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│    Pod 1    │ │    Pod 2    │ │    Pod 3    │
│ nginx:1.21  │ │ nginx:1.21  │ │ nginx:1.21  │
└─────────────┘ └─────────────┘ └─────────────┘
```

#### Basic Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

#### Advanced Deployment with Rolling Update Strategy

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: advanced-nginx-deployment
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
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

## 🔄 ReplicaSets

### What is a ReplicaSet?

A **ReplicaSet** ensures that a specified number of Pod replicas are running at any given time. While you can use ReplicaSets directly, Deployments are the recommended approach.

#### ReplicaSet Example

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

## 👹 DaemonSets

### What is a DaemonSet?

A **DaemonSet** ensures that all (or some) nodes run a copy of a Pod. This is useful for running cluster-wide services.

#### Common Use Cases

- Log collection daemons (fluentd, logstash)
- Node monitoring daemons (node-exporter)
- Cluster storage daemons (glusterd, ceph)
- Network plugins (calico, flannel)

#### DaemonSet Example

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd-elasticsearch
  namespace: kube-system
  labels:
    k8s-app: fluentd-logging
spec:
  selector:
    matchLabels:
      name: fluentd-elasticsearch
  template:
    metadata:
      labels:
        name: fluentd-elasticsearch
    spec:
      tolerations:
      - key: node-role.kubernetes.io/master
        effect: NoSchedule
      containers:
      - name: fluentd-elasticsearch
        image: quay.io/fluentd_elasticsearch/fluentd:v2.5.2
        resources:
          limits:
            memory: 200Mi
          requests:
            cpu: 100m
            memory: 200Mi
        volumeMounts:
        - name: varlog
          mountPath: /var/log
        - name: varlibdockercontainers
          mountPath: /var/lib/docker/containers
          readOnly: true
      terminationGracePeriodSeconds: 30
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

## 🏛️ StatefulSets

### What is a StatefulSet?

A **StatefulSet** manages stateful applications. Unlike Deployments, StatefulSets provide guarantees about ordering and uniqueness of Pods.

#### Key Features

- **Stable Network Identity**: Each Pod gets a stable hostname
- **Stable Storage**: Persistent volumes are retained across rescheduling
- **Ordered Deployment**: Pods are created in order (0, 1, 2...)
- **Ordered Termination**: Pods are deleted in reverse order

#### StatefulSet Example

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-statefulset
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
      resources:
        requests:
          storage: 10Gi
```

#### Pod Naming in StatefulSets

```
mysql-statefulset-0  (Created first)
mysql-statefulset-1  (Created after 0 is ready)
mysql-statefulset-2  (Created after 1 is ready)
```

## 🔧 Jobs

### What is a Job?

A **Job** creates one or more Pods and ensures that a specified number of them successfully terminate.

#### Job Types

- **Single Job**: Run once and complete
- **Parallel Jobs**: Run multiple Pods in parallel
- **Work Queue Jobs**: Process items from a queue

#### Simple Job Example

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calculation
spec:
  template:
    spec:
      containers:
      - name: pi
        image: perl
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never
  backoffLimit: 4
```

#### Parallel Job Example

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: parallel-job
spec:
  parallelism: 3
  completions: 6
  template:
    spec:
      containers:
      - name: worker
        image: busybox
        command: ["sh", "-c", "echo Processing item $HOSTNAME && sleep 30"]
      restartPolicy: Never
```

## ⏰ CronJobs

### What is a CronJob?

A **CronJob** creates Jobs on a repeating schedule, similar to the Unix cron utility.

#### CronJob Example

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: database-backup
spec:
  schedule: "0 2 * * *"  # Every day at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: mysql:8.0
            command:
            - /bin/sh
            - -c
            - mysqldump -h mysql-service -u root -p$MYSQL_ROOT_PASSWORD myapp > /backup/backup-$(date +%Y%m%d%H%M%S).sql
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
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
```

#### Cron Schedule Format

```
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of the month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12)
# │ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday)
# │ │ │ │ │
# │ │ │ │ │
# * * * * *

# Examples:
# "0 0 * * *"     # Daily at midnight
# "0 2 * * 1"     # Weekly on Monday at 2 AM
# "*/15 * * * *"  # Every 15 minutes
# "0 9-17 * * 1-5" # Every hour from 9-5, Monday to Friday
```

## 🔍 Services

### What is a Service?

A **Service** is an abstraction that defines a logical set of Pods and a policy to access them. Services enable loose coupling between dependent Pods.

#### Service Types

```
┌─────────────────────────────────────────────────────────┐
│                  Service Types                          │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │  ClusterIP  │  │  NodePort   │  │LoadBalancer │     │
│  │             │  │             │  │             │     │
│  │• Internal   │  │• External   │  │• Cloud LB   │     │
│  │• Default    │  │• Node ports │  │• External   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐                                       │
│  │ ExternalName│                                       │
│  │             │                                       │
│  │• DNS alias  │                                       │
│  │• External   │                                       │
│  └─────────────┘                                       │
└─────────────────────────────────────────────────────────┘
```

#### ClusterIP Service Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
```

#### NodePort Service Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080
```

#### LoadBalancer Service Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - port: 80
    targetPort: 80
```

## 🗺️ ConfigMaps

### What is a ConfigMap?

A **ConfigMap** stores configuration data in key-value pairs. It allows you to decouple configuration from application code.

#### ConfigMap Examples

```yaml
# Literal values
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgresql://localhost:5432/myapp"
  debug_mode: "true"
  max_connections: "100"

---
# File content
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  nginx.conf: |
    server {
        listen 80;
        server_name localhost;
        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
    }
```

#### Using ConfigMap in Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-pod
spec:
  containers:
  - name: app
    image: myapp:latest
    env:
    - name: DATABASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: database_url
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
```

## 🔐 Secrets

### What is a Secret?

A **Secret** stores sensitive information such as passwords, OAuth tokens, and SSH keys. Unlike ConfigMaps, Secrets are base64 encoded and stored more securely.

#### Secret Types

- **Opaque**: Arbitrary user data (default)
- **kubernetes.io/service-account-token**: Service account token
- **kubernetes.io/dockercfg**: Docker registry credentials
- **kubernetes.io/tls**: TLS certificates

#### Secret Examples

```yaml
# Opaque Secret
apiVersion: v1
kind: Secret
metadata:
  name: mysql-secret
type: Opaque
data:
  username: cm9vdA==  # base64 encoded "root"
  password: cGFzc3dvcmQ=  # base64 encoded "password"

---
# TLS Secret
apiVersion: v1
kind: Secret
metadata:
  name: tls-secret
type: kubernetes.io/tls
data:
  tls.crt: LS0tLS1CRUdJTi... # base64 encoded certificate
  tls.key: LS0tLS1CRUdJTi... # base64 encoded private key
```

#### Using Secrets in Pod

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
      valueFrom:
        secretKeyRef:
          name: mysql-secret
          key: password
    volumeMounts:
    - name: tls-certs
      mountPath: /etc/tls
      readOnly: true
  volumes:
  - name: tls-certs
    secret:
      secretName: tls-secret
```

## 📊 Common Patterns and Best Practices

### Deployment Strategies

#### Rolling Update (Default)

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
```

#### Blue-Green Deployment

```yaml
# Blue deployment (current)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue

---
# Green deployment (new)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-green
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
```

### Resource Management

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

### Health Checks

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: app
    image: myapp:latest
    livenessProbe:
      httpGet:
        path: /health
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
    startupProbe:
      httpGet:
        path: /startup
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 10
      failureThreshold: 30
```

## 📝 Next Steps

Now that you understand workload resources, proceed to:

- [Networking](./05-networking.md) - Learn about Kubernetes networking concepts
- [Session Outline](./session-outline.md) - Use the structured session guide

---

**💡 Key Takeaway**: Choose the right workload resource for your use case. Deployments for stateless apps, StatefulSets for stateful apps, Jobs for batch processing, and DaemonSets for node-level services.