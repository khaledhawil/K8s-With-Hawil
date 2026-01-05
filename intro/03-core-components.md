# Core Kubernetes Components

## 🎯 Overview

This document provides an in-depth look at each core Kubernetes component, their responsibilities, configuration options, and how they interact with each other. Understanding these components is essential for effective cluster management and troubleshooting.

## 🎮 Control Plane Components

### 1. API Server (kube-apiserver)

#### **Core Responsibilities**

- **Frontend for Kubernetes Control Plane**: All operations go through the API server
- **RESTful API**: Exposes Kubernetes API over HTTP(S)
- **Authentication & Authorization**: Validates user identity and permissions
- **Admission Control**: Validates and potentially modifies requests
- **etcd Interface**: Only component that directly communicates with etcd

#### **Architecture Deep Dive**

```
┌─────────────────────────────────────────────────────────┐
│                    API Server                           │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │Authentication│  │Authorization│  │ Admission   │     │
│  │   Layer     │  │   Layer     │  │ Controllers │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Mutating  │  │ Validating  │  │   Object    │     │
│  │  Admission  │  │ Admission   │  │  Validation │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Storage   │  │   Registry  │  │    Watch    │     │
│  │   Layer     │  │    Layer    │  │   Support   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

#### **Configuration Options**

```yaml
# API Server Configuration Example
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
spec:
  containers:
  - name: kube-apiserver
    image: k8s.gcr.io/kube-apiserver:v1.28.0
    command:
    - kube-apiserver
    - --advertise-address=10.0.0.1
    - --etcd-servers=https://10.0.0.1:2379
    - --service-cluster-ip-range=10.96.0.0/12
    - --secure-port=6443
    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
    - --admission-control=NamespaceLifecycle,ServiceAccount
```

#### **Key Features**

- **High Availability**: Can run multiple instances behind a load balancer
- **Horizontal Scaling**: Stateless design enables scaling
- **Security**: Built-in TLS, authentication, and authorization
- **Extensibility**: Supports custom resources and admission webhooks

### 2. etcd

#### **Core Responsibilities**

- **Cluster State Storage**: Stores all cluster data and configuration
- **Consistency**: Provides strong consistency using Raft consensus
- **Watch API**: Notifies components of state changes
- **Leader Election**: Manages leadership for control plane components

#### **Architecture Deep Dive**

```
┌─────────────────────────────────────────────────────────┐
│                  etcd Cluster                           │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   etcd-1    │  │   etcd-2    │  │   etcd-3    │     │
│  │  (Leader)   │  │ (Follower)  │  │ (Follower)  │     │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘     │
│         │                │                │             │
│         └────────────────┼────────────────┘             │
│                          │                              │
│     ┌────────────────────┼────────────────────┐         │
│     │          Raft Consensus Protocol       │         │
│     │     • Leader Election                  │         │
│     │     • Log Replication                 │         │
│     │     • Consistency Guarantees          │         │
│     └────────────────────────────────────────┘         │
└─────────────────────────────────────────────────────────┘
```

#### **Data Organization**

```
etcd Key Structure:
/registry/
├── pods/
│   ├── default/
│   │   ├── nginx-deployment-abc123
│   │   └── redis-pod-def456
│   └── kube-system/
├── services/
│   ├── default/
│   │   └── kubernetes
│   └── kube-system/
├── configmaps/
├── secrets/
└── nodes/
    ├── worker-1
    ├── worker-2
    └── worker-3
```

#### **Performance Characteristics**

- **Read Performance**: Extremely fast for small datasets
- **Write Performance**: Limited by Raft consensus overhead
- **Scalability**: Recommended maximum 1000 nodes per cluster
- **Storage**: Typically requires 2-8GB for production clusters

### 3. Scheduler (kube-scheduler)

#### **Core Responsibilities**

- **Pod Placement**: Determines which node should run each Pod
- **Resource Optimization**: Balances resource utilization across nodes
- **Constraint Satisfaction**: Honors scheduling constraints and preferences
- **Performance**: Optimizes for cluster efficiency and application performance

#### **Scheduling Process**

```
┌─────────────────────────────────────────────────────────┐
│                Scheduling Pipeline                      │
├─────────────────────────────────────────────────────────┤
│  1. Queue Sort                                         │
│     • Priority-based ordering                          │
│     • Pod creation timestamp                           │
├─────────────────────────────────────────────────────────┤
│  2. Pre-filter                                         │
│     • Node resource check                              │
│     • Volume availability                              │
├─────────────────────────────────────────────────────────┤
│  3. Filter (Predicates)                               │
│     • Resource requirements                            │
│     • Node selectors                                   │
│     • Affinity/Anti-affinity                          │
│     • Taints and tolerations                          │
├─────────────────────────────────────────────────────────┤
│  4. Post-filter                                        │
│     • Preemption logic                                 │
├─────────────────────────────────────────────────────────┤
│  5. Score (Priorities)                                │
│     • Resource utilization                            │
│     • Pod spreading                                    │
│     • Image locality                                   │
├─────────────────────────────────────────────────────────┤
│  6. Reserve                                            │
│     • Resource reservation                             │
├─────────────────────────────────────────────────────────┤
│  7. Bind                                               │
│     • Pod-to-Node assignment                          │
└─────────────────────────────────────────────────────────┘
```

#### **Scheduling Policies**

```yaml
# Custom Scheduler Configuration
apiVersion: kubescheduler.config.k8s.io/v1beta3
kind: KubeSchedulerConfiguration
profiles:
- schedulerName: my-scheduler
  plugins:
    filter:
      enabled:
      - name: NodeResourcesFit
      - name: NodeAffinity
    score:
      enabled:
      - name: NodeResourcesFit
      - name: PodTopologySpread
  pluginConfig:
  - name: NodeResourcesFit
    args:
      scoringStrategy:
        type: LeastAllocated
```

### 4. Controller Manager (kube-controller-manager)

#### **Core Responsibilities**

- **State Reconciliation**: Ensures actual state matches desired state
- **Resource Management**: Manages various Kubernetes resources
- **Event Handling**: Responds to cluster state changes
- **Automation**: Implements cluster automation logic

#### **Key Controllers**

```
┌─────────────────────────────────────────────────────────┐
│              Controller Manager                         │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Node Controller │  │Replication Ctrl │              │
│  │ • Node status   │  │ • Replica count │              │
│  │ • Node eviction │  │ • Pod creation  │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │Deployment Ctrl  │  │Service Ctrl     │              │
│  │ • Rolling update│  │ • Endpoint mgmt │              │
│  │ • Rollback      │  │ • Load balancer │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │ Job Controller  │  │ PV Controller   │              │
│  │ • Job execution │  │ • Volume binding│              │
│  │ • Cleanup       │  │ • Provisioning  │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

#### **Control Loop Pattern**

```go
// Simplified Controller Loop
for {
    // 1. Watch for changes
    event := watchAPI()
    
    // 2. Get current state
    currentState := getCurrentState(event.Object)
    
    // 3. Get desired state
    desiredState := getDesiredState(event.Object)
    
    // 4. Compare states
    if currentState != desiredState {
        // 5. Take action to reconcile
        reconcile(currentState, desiredState)
    }
    
    // 6. Update status
    updateStatus(event.Object)
}
```

## 🔧 Worker Node Components

### 1. kubelet

#### **Core Responsibilities**

- **Node Agent**: Primary node agent running on each worker node
- **Pod Lifecycle**: Manages Pod creation, monitoring, and deletion
- **Container Management**: Interfaces with container runtime
- **Resource Monitoring**: Reports node and Pod metrics
- **Volume Management**: Handles volume mounting and unmounting

#### **Architecture**

```
┌─────────────────────────────────────────────────────────┐
│                    kubelet                              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │Pod Lifecycle    │  │Volume Manager   │              │
│  │Manager          │  │                 │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │Container Runtime│  │Image Manager    │              │
│  │Interface (CRI)  │  │                 │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │Status Manager   │  │Probe Manager    │              │
│  │                 │  │ • Liveness      │              │
│  │                 │  │ • Readiness     │              │
│  │                 │  │ • Startup       │              │
│  └─────────────────┘  └─────────────────┘              │
└─────────────────────────────────────────────────────────┘
```

#### **Configuration Options**

```yaml
# kubelet Configuration
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
address: 0.0.0.0
port: 10250
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
authorization:
  mode: Webhook
clusterDomain: cluster.local
clusterDNS:
- 10.96.0.10
runtimeRequestTimeout: 2m
nodeStatusUpdateFrequency: 10s
imageMinimumGCAge: 2m
maxPods: 110
```

### 2. kube-proxy

#### **Core Responsibilities**

- **Service Abstraction**: Implements Kubernetes Service concept
- **Load Balancing**: Distributes traffic across Pod replicas
- **Network Rules**: Maintains iptables/IPVS rules
- **Service Discovery**: Enables Pod-to-Service communication

#### **Proxy Modes**

```
┌─────────────────────────────────────────────────────────┐
│                  Proxy Modes                           │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │  iptables Mode  │  │   IPVS Mode     │              │
│  │                 │  │                 │              │
│  │ • Default mode  │  │ • Better perf   │              │
│  │ • iptables rules│  │ • More LB algos │              │
│  │ • Simple setup  │  │ • Better scaling│              │
│  │ • Round-robin   │  │ • RR, LC, SH    │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐                                   │
│  │ userspace Mode  │  (Deprecated)                     │
│  │                 │                                   │
│  │ • Legacy mode   │                                   │
│  │ • Poor perf     │                                   │
│  │ • Not recommended                                   │
│  └─────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

#### **Service Types Handling**

```yaml
# ClusterIP Service
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080

---
# NodePort Service
apiVersion: v1
kind: Service
metadata:
  name: my-nodeport-service
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080

---
# LoadBalancer Service
apiVersion: v1
kind: Service
metadata:
  name: my-lb-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

### 3. Container Runtime

#### **Supported Runtimes**

```
┌─────────────────────────────────────────────────────────┐
│              Container Runtimes                         │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌─────────────────┐              │
│  │   containerd    │  │     CRI-O       │              │
│  │                 │  │                 │              │
│  │ • CNCF project  │  │ • OCI compatible│              │
│  │ • High perf     │  │ • Security focus│              │
│  │ • Industry std  │  │ • Minimal       │              │
│  └─────────────────┘  └─────────────────┘              │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────────┐                                   │
│  │  Docker Engine  │  (Via dockershim - Deprecated)    │
│  │                 │                                   │
│  │ • Legacy choice │                                   │
│  │ • Being removed │                                   │
│  └─────────────────┘                                   │
└─────────────────────────────────────────────────────────┘
```

#### **Container Runtime Interface (CRI)**

```
┌─────────────────┐
│     kubelet     │
└─────────┬───────┘
          │ CRI API Calls
          │ • RunPodSandbox
          │ • StopPodSandbox
          │ • CreateContainer
          │ • StartContainer
          │ • StopContainer
          ▼
┌─────────────────┐
│ Container       │
│ Runtime         │
│ (containerd,    │
│  CRI-O)         │
└─────────┬───────┘
          │ OCI Runtime Spec
          ▼
┌─────────────────┐
│   Low-level     │
│   Runtime       │
│   (runc, kata)  │
└─────────────────┘
```

## 🔄 Component Interactions

### Pod Creation Flow

```
1. kubectl create pod
2. API Server validates and stores in etcd
3. Scheduler watches and assigns node
4. kubelet on assigned node watches API Server
5. kubelet calls Container Runtime (CRI)
6. Container Runtime creates containers
7. kubelet reports status back to API Server
8. kube-proxy updates network rules
```

### Service Discovery Flow

```
1. Service created via API Server
2. Endpoints controller creates Endpoint objects
3. kube-proxy watches for Service/Endpoint changes
4. kube-proxy updates iptables/IPVS rules
5. DNS records created (CoreDNS)
6. Pods can now access Service by name
```

## 🔍 Monitoring and Debugging

### Component Health Checks

```bash
# Check component status
kubectl get componentstatuses

# Check node status
kubectl get nodes

# Check system pods
kubectl get pods -n kube-system

# View component logs
kubectl logs -n kube-system kube-apiserver-master
kubectl logs -n kube-system kube-scheduler-master
kubectl logs -n kube-system kube-controller-manager-master
```

### Common Issues and Troubleshooting

```bash
# API Server issues
# Check if API Server is responding
kubectl cluster-info

# etcd issues
# Check etcd health
kubectl get events --sort-by=.metadata.creationTimestamp

# Scheduler issues
# Check for pending pods
kubectl get pods --field-selector=status.phase=Pending

# kubelet issues
# Check node conditions
kubectl describe node <node-name>

# kube-proxy issues
# Check service endpoints
kubectl get endpoints
```

## 📝 Next Steps

Now that you understand the core components, proceed to:

- [Workload Resources](./04-workload-resources.md) - Learn about Pods, Deployments, Services
- [Networking](./05-networking.md) - Understand Kubernetes networking concepts

---

**💡 Key Takeaway**: Each Kubernetes component has a specific role in the cluster's operation. Understanding these roles and their interactions is crucial for effective cluster management, troubleshooting, and optimization.