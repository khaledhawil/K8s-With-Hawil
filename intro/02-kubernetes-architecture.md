# Kubernetes Architecture

## 🏗️ Overview

Kubernetes follows a **master-worker architecture** (also called control plane and data plane) where the control plane manages the cluster state and worker nodes run the actual workloads. This distributed architecture ensures high availability, scalability, and fault tolerance.

## 🎯 Cluster Architecture Diagram

```mermaid
graph TB
    subgraph "Control Plane (Master Nodes)"
        API[API Server]
        ETCD[(etcd)]
        SCHED[Scheduler]
        CM[Controller Manager]
        CCM[Cloud Controller Manager]
    end
    
    subgraph "Worker Node 1"
        KUBELET1[kubelet]
        PROXY1[kube-proxy]
        RUNTIME1[Container Runtime]
        PODS1[Pods]
    end
    
    subgraph "Worker Node 2"
        KUBELET2[kubelet]
        PROXY2[kube-proxy]
        RUNTIME2[Container Runtime]
        PODS2[Pods]
    end
    
    subgraph "Worker Node N"
        KUBELETN[kubelet]
        PROXYN[kube-proxy]
        RUNTIMEN[Container Runtime]
        PODSN[Pods]
    end
    
    API --> KUBELET1
    API --> KUBELET2
    API --> KUBELETN
    
    SCHED --> API
    CM --> API
    API --> ETCD
```

## 🎮 Control Plane Components

The control plane manages the global decisions about the cluster and detects and responds to cluster events.

### 1. **API Server (kube-apiserver)**

**Purpose**: The frontend for the Kubernetes control plane

**Key Functions**:

- Exposes the Kubernetes API
- Validates and configures data for API objects
- Serves as the primary interface for all administrative tasks
- Implements RESTful API over HTTP(S)

**Architecture Details**:

```
┌─────────────────────────────────────────┐
│              API Server                 │
├─────────────────────────────────────────┤
│  Authentication & Authorization         │
│  Admission Control                      │
│  Validation                            │
│  API Resource Management               │
│  REST API Endpoints                    │
└─────────────────────────────────────────┘
         ▲                    ▲
         │                    │
    kubectl/UI           Other Components
```

**Communication**:

- All cluster components communicate through the API server
- Only component that directly communicates with etcd
- Stateless and horizontally scalable

### 2. **etcd**

**Purpose**: Consistent and highly-available key-value store for all cluster data

**Key Functions**:

- Stores cluster state and configuration
- Provides strong consistency guarantees
- Supports watch operations for real-time updates
- Handles leader election for control plane components

**Architecture Details**:

```
┌─────────────────────────────────────────┐
│                etcd Cluster             │
├─────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  │
│  │ etcd-1  │  │ etcd-2  │  │ etcd-3  │  │
│  │(Leader) │  │(Follow) │  │(Follow) │  │
│  └─────────┘  └─────────┘  └─────────┘  │
├─────────────────────────────────────────┤
│         Raft Consensus Protocol         │
│         Distributed Key-Value Store     │
└─────────────────────────────────────────┘
```

**Data Stored**:

- Cluster configuration
- Pod specifications and status
- Secrets and ConfigMaps
- Service endpoints
- Network policies

### 3. **Scheduler (kube-scheduler)**

**Purpose**: Selects nodes for newly created Pods

**Key Functions**:

- Watches for unscheduled Pods
- Evaluates node suitability based on resource requirements
- Applies scheduling policies and constraints
- Makes Pod-to-Node binding decisions

**Scheduling Process**:

```
┌─────────────────┐
│   New Pod       │
│  (Unscheduled)  │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│   Filtering     │
│  (Predicates)   │
│                 │
│ • Resource req  │
│ • Node selector │
│ • Affinity     │
│ • Taints       │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│    Scoring      │
│  (Priorities)   │
│                 │
│ • Resource util │
│ • Spread       │
│ • Performance  │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Node Selection  │
│   & Binding     │
└─────────────────┘
```

### 4. **Controller Manager (kube-controller-manager)**

**Purpose**: Runs controller processes that regulate cluster state

**Key Controllers**:

- **Node Controller**: Monitors node health
- **Replication Controller**: Maintains desired replica count
- **Endpoints Controller**: Manages service endpoints
- **Service Account & Token Controllers**: Handle authentication

**Control Loop Pattern**:

```
┌─────────────────┐
│  Watch for      │
│  Changes        │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│  Compare        │
│  Current vs     │
│  Desired State  │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│  Take Action    │
│  to Reconcile   │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│  Update Status  │
└─────────────────┘
```

### 5. **Cloud Controller Manager (cloud-controller-manager)**

**Purpose**: Integrates with cloud provider APIs

**Key Functions**:

- Node lifecycle management
- Load balancer provisioning
- Storage volume management
- Network routing configuration

## 🔧 Worker Node Components

Worker nodes run the actual application workloads and maintain running pods.

### 1. **kubelet**

**Purpose**: The primary node agent running on each worker node

**Key Functions**:

- Registers node with API server
- Manages Pod lifecycle
- Monitors Pod and node health
- Handles volume mounting
- Executes container probes

**Architecture**:

```
┌─────────────────────────────────────────┐
│                kubelet                  │
├─────────────────────────────────────────┤
│  Pod Lifecycle Manager                  │
│  Container Runtime Interface (CRI)     │
│  Volume Manager                        │
│  Image Manager                         │
│  Status Manager                        │
│  Probe Manager                         │
└─────────────────────────────────────────┘
         ▲                    ▼
         │                    │
    API Server           Container Runtime
```

### 2. **kube-proxy**

**Purpose**: Network proxy running on each node

**Key Functions**:

- Implements Kubernetes Service abstraction
- Maintains network rules for Pod communication
- Handles load balancing for services
- Manages cluster networking

**Proxy Modes**:

```
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│   iptables      │  │     IPVS        │  │   userspace     │
│     Mode        │  │     Mode        │  │     Mode        │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ • Default       │  │ • Better perf   │  │ • Legacy        │
│ • iptables      │  │ • More features │  │ • Deprecated    │
│   rules         │  │ • Load balancing│  │ • Proxy process │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

### 3. **Container Runtime**

**Purpose**: Software responsible for running containers

**Supported Runtimes**:

- **containerd**: CNCF graduated project
- **CRI-O**: OCI-compatible runtime
- **Docker Engine**: Traditional choice (via dockershim, deprecated)

**Container Runtime Interface (CRI)**:

```
┌─────────────────┐
│     kubelet     │
└─────────┬───────┘
          │ CRI API
          ▼
┌─────────────────┐
│ Container       │
│ Runtime         │
│ (containerd,    │
│  CRI-O, etc.)   │
└─────────┬───────┘
          │ OCI
          ▼
┌─────────────────┐
│    Container    │
│   (Pod Sandbox) │
└─────────────────┘
```

## 🌐 Communication Flow

### 1. **API Server Communication**

```
┌─────────────┐    HTTPS/REST API    ┌─────────────┐
│   kubectl   │◄────────────────────►│ API Server  │
└─────────────┘                      └─────────────┘
                                              ▲
                                              │
┌─────────────┐    HTTPS/gRPC       ┌─────────┴───────┐
│   kubelet   │◄────────────────────►│   Controllers   │
└─────────────┘                      └─────────────────┘
```

### 2. **Node Registration**

```
1. kubelet starts on worker node
2. kubelet registers with API server
3. API server stores node info in etcd
4. Node appears in cluster
5. Scheduler can assign Pods to node
```

### 3. **Pod Creation Flow**

```
┌─────────────┐ 1. Create ┌─────────────┐
│   kubectl   │─────────►│ API Server  │
└─────────────┘          └─────────┬───┘
                                   │ 2. Store
                                   ▼
                         ┌─────────────┐
                         │    etcd     │
                         └─────────────┘
                                   ▲
                         3. Watch   │
┌─────────────┐                   │
│  Scheduler  │◄──────────────────┘
└─────────┬───┘
          │ 4. Bind
          ▼
┌─────────────┐ 5. Watch ┌─────────────┐
│ API Server  │─────────►│   kubelet   │
└─────────────┘          └─────────┬───┘
                                   │ 6. Create
                                   ▼
                         ┌─────────────┐
                         │ Container   │
                         │  Runtime    │
                         └─────────────┘
```

## 🔐 Security Architecture

### Authentication & Authorization Flow

```
┌─────────────┐
│   Client    │
│ (kubectl,   │
│  kubelet)   │
└─────────┬───┘
          │ 1. Request + Credentials
          ▼
┌─────────────────────────────────────────┐
│              API Server                 │
├─────────────────────────────────────────┤
│  2. Authentication                      │
│     • X.509 certificates               │
│     • Bearer tokens                    │
│     • Basic auth                       │
├─────────────────────────────────────────┤
│  3. Authorization                       │
│     • RBAC                             │
│     • ABAC                             │
│     • Webhook                          │
├─────────────────────────────────────────┤
│  4. Admission Control                   │
│     • ValidatingAdmissionWebhook       │
│     • MutatingAdmissionWebhook         │
│     • Built-in admission controllers   │
└─────────────────────────────────────────┘
          │ 5. Process Request
          ▼
┌─────────────┐
│    etcd     │
└─────────────┘
```

## 🚀 High Availability Considerations

### Control Plane HA

```
┌─────────────────────────────────────────┐
│            Load Balancer                │
└─────────────┬───────────────────────────┘
              │
    ┌─────────┼─────────┐
    │         │         │
    ▼         ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│Master 1 │ │Master 2 │ │Master 3 │
└─────────┘ └─────────┘ └─────────┘
    │         │         │
    └─────────┼─────────┘
              │
    ┌─────────┼─────────┐
    │         │         │
    ▼         ▼         ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│ etcd-1  │ │ etcd-2  │ │ etcd-3  │
│(Leader) │ │(Follow) │ │(Follow) │
└─────────┘ └─────────┘ └─────────┘
```

## 📊 Cluster Topology Options

### 1. **Single Master Cluster**

```
┌─────────────┐
│   Master    │
│    Node     │
└─────────────┘
      │
┌─────┼─────┐
│     │     │
▼     ▼     ▼
🔧   🔧   🔧
Worker Nodes
```

### 2. **Multi-Master Cluster**

```
┌───────┬───────┬───────┐
│Master │Master │Master │
│  1    │  2    │  3    │
└───────┴───────┴───────┘
         │
┌────────┼────────┐
│        │        │
▼        ▼        ▼
🔧      🔧      🔧
   Worker Nodes
```

## 📝 Next Steps

Now that you understand the Kubernetes architecture, proceed to:

- [Core Components](./03-core-components.md) - Deep dive into each component
- [Workload Resources](./04-workload-resources.md) - Learn about Pods, Deployments, etc.

---

**💡 Key Takeaway**: Kubernetes architecture is designed for scalability, reliability, and extensibility. Understanding this foundation is crucial for effective cluster management and troubleshooting.