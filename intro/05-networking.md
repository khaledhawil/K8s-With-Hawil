# Kubernetes Networking

## 🌐 Overview

Kubernetes networking enables communication between different components of your applications. Understanding the networking model is crucial for building scalable and secure applications. This document covers the fundamental networking concepts in Kubernetes.

## 🏗️ Kubernetes Networking Model

### Core Principles

Kubernetes follows these networking principles:

1. **Every Pod gets its own IP address**
2. **Containers within a Pod share the same network namespace**
3. **Pods can communicate with each other without NAT**
4. **Nodes can communicate with Pods without NAT**

### Network Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   Cluster Network                       │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Node 1    │  │   Node 2    │  │   Node 3    │     │
│  │             │  │             │  │             │     │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │     │
│  │ │Pod A    │ │  │ │Pod C    │ │  │ │Pod E    │ │     │
│  │ │10.1.1.1 │◄┼──┼►│10.1.2.1 │◄┼──┼►│10.1.3.1 │ │     │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │     │
│  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │     │
│  │ │Pod B    │ │  │ │Pod D    │ │  │ │Pod F    │ │     │
│  │ │10.1.1.2 │ │  │ │10.1.2.2 │ │  │ │10.1.3.2 │ │     │
│  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Container Network Interface (CNI)

CNI is the standard for configuring network interfaces in Linux containers.

#### Popular CNI Plugins

```
┌─────────────────────────────────────────────────────────┐
│                   CNI Plugins                           │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Flannel   │  │   Calico    │  │    Weave    │     │
│  │             │  │             │  │             │     │
│  │• Simple     │  │• Advanced   │  │• Easy setup │     │
│  │• Overlay    │  │• Network    │  │• Encryption │     │
│  │• VXLAN      │  │  policies   │  │• Auto-disc  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Cilium    │  │   Antrea    │  │   Kube-OVN  │     │
│  │             │  │             │  │             │     │
│  │• eBPF based │  │• VMware     │  │• OVS based  │     │
│  │• Security   │  │• Security   │  │• Advanced   │     │
│  │• Observ.    │  │• Windows    │  │• Features   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

## 🔗 Services

### Service Abstraction

Services provide a stable endpoint for accessing a group of Pods, even as individual Pods are created and destroyed.

### Service Discovery Flow

```
┌─────────────┐    1. DNS Query    ┌─────────────┐
│ Client Pod  │───────────────────▶│   CoreDNS   │
│             │                    │             │
└─────────────┘                    └─────────┬───┘
       ▲                                     │
       │ 5. Response                         │ 2. Service IP
       │                                     ▼
       │                           ┌─────────────┐
       │                           │   Service   │
       │                           │ (ClusterIP) │
       │                           └─────────┬───┘
       │                                     │ 3. Load Balance
       │                                     ▼
       │                           ┌─────────────┐
       │ 4. Pod Response           │   Pod IPs   │
       └───────────────────────────│ (Endpoints) │
                                   └─────────────┘
```

### Service Types Deep Dive

#### ClusterIP Service

**Purpose**: Internal cluster communication only

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
```

**Network Flow**:

```
Pod A (10.1.1.1) ──┐
                   │
Pod B (10.1.1.2) ──┼──▶ Service (10.96.1.100:80) ──┐
                   │                                │
Pod C (10.1.1.3) ──┘                                │
                                                    ▼
                                         Backend Pods
                                      ┌─────────────────┐
                                      │Pod 1 (10.1.2.1)│
                                      │Pod 2 (10.1.2.2)│
                                      │Pod 3 (10.1.2.3)│
                                      └─────────────────┘
```

#### NodePort Service

**Purpose**: External access via node ports

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

**Network Flow**:

```
External Client
       │
       ▼
┌─────────────┐ :30080    ┌─────────────┐
│   Node 1    │◄─────────▶│ NodePort    │
│192.168.1.10 │           │ Service     │
└─────────────┘           └─────────┬───┘
                                    │
┌─────────────┐ :30080              │
│   Node 2    │◄────────────────────┤
│192.168.1.11 │                     │
└─────────────┘                     ▼
                              Web Pods (8080)
```

#### LoadBalancer Service

**Purpose**: Cloud provider load balancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

**Network Flow**:

```
Internet
    │
    ▼
┌─────────────────┐
│ Cloud Provider  │
│ Load Balancer   │
│ (AWS ALB/NLB,   │
│  GCP GLB, etc.) │
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Kubernetes      │
│ LoadBalancer    │
│ Service         │
└─────────┬───────┘
          │
          ▼
    Backend Pods
```

#### ExternalName Service

**Purpose**: DNS alias for external services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: database.example.com
```

### Endpoints and EndpointSlices

#### Endpoints

```yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: backend-service
subsets:
- addresses:
  - ip: 10.1.2.1
  - ip: 10.1.2.2
  - ip: 10.1.2.3
  ports:
  - port: 8080
    protocol: TCP
```

#### EndpointSlices (Newer, more scalable)

```yaml
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: backend-service-abc123
  labels:
    kubernetes.io/service-name: backend-service
addressType: IPv4
endpoints:
- addresses:
  - "10.1.2.1"
  conditions:
    ready: true
- addresses:
  - "10.1.2.2"
  conditions:
    ready: true
ports:
- name: http
  protocol: TCP
  port: 8080
```

## 🚪 Ingress

### What is Ingress?

Ingress exposes HTTP and HTTPS routes from outside the cluster to services within the cluster. It provides load balancing, SSL termination, and name-based virtual hosting.

### Ingress Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Internet                             │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│                Load Balancer                            │
└─────────────────────┬───────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────┐
│              Ingress Controller                         │
│         (nginx, traefik, ambassador)                    │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│  Service 1  │ │  Service 2  │ │  Service 3  │
│    (web)    │ │    (api)    │ │   (admin)   │
└─────────────┘ └─────────────┘ └─────────────┘
```

### Basic Ingress Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: www.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 8080
```

### TLS/SSL Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: tls-ingress
spec:
  tls:
  - hosts:
    - secure.example.com
    secretName: tls-secret
  rules:
  - host: secure.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: secure-service
            port:
              number: 443
```

### Path-based Routing

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-based-ingress
spec:
  rules:
  - host: api.example.com
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1-service
            port:
              number: 80
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: api-v2-service
            port:
              number: 80
```

### Popular Ingress Controllers

```
┌─────────────────────────────────────────────────────────┐
│                Ingress Controllers                      │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │    NGINX    │  │   Traefik   │  │  Ambassador │     │
│  │             │  │             │  │             │     │
│  │• Most used  │  │• Auto disc  │  │• API Gateway│     │
│  │• Feature    │  │• Dashboard  │  │• Advanced   │     │
│  │  rich       │  │• Simple     │  │• Enterprise │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │    Istio    │  │   Contour   │  │    HAProxy  │     │
│  │   Gateway   │  │             │  │   Ingress   │     │
│  │• Service    │  │• Envoy      │  │             │     │
│  │  mesh       │  │• VMware     │  │• Enterprise │     │
│  │• Advanced   │  │• Simple     │  │• High perf  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

## 🛡️ Network Policies

### What are Network Policies?

Network Policies are specifications of how groups of Pods are allowed to communicate with each other and other network endpoints.

### Default Behavior

By default, Pods accept traffic from any source. Network Policies provide a way to implement network segmentation.

### Network Policy Example

#### Deny All Ingress Traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

#### Allow Specific Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

#### Allow from Specific Namespace

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-monitoring
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 5432
```

#### Egress Network Policy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-egress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: web
  policyTypes:
  - Egress
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: database
    ports:
    - protocol: TCP
      port: 5432
  - to: []
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
```

### Network Policy Visualization

```
┌─────────────────────────────────────────────────────────┐
│                    Namespace: prod                      │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐   Network    ┌─────────────┐          │
│  │ Frontend    │   Policy     │  Backend    │          │
│  │   Pods      │─────────────▶│    Pods     │          │
│  │             │   (Allow)    │             │          │
│  └─────────────┘              └─────────────┘          │
│         │                             │                │
│         │ Network Policy              │ Network Policy │
│         │ (Deny)                      │ (Allow)        │
│         ▼                             ▼                │
│  ┌─────────────┐              ┌─────────────┐          │
│  │ External    │              │ Database    │          │
│  │ Services    │              │   Pods      │          │
│  │     ❌      │              │             │          │
│  └─────────────┘              └─────────────┘          │
└─────────────────────────────────────────────────────────┘
```

## 🔍 DNS in Kubernetes

### CoreDNS

CoreDNS is the default DNS server for Kubernetes clusters.

#### DNS Resolution Flow

```
Pod ──┐
      │ 1. DNS Query (backend-service.production.svc.cluster.local)
      ▼
┌─────────────┐
│   CoreDNS   │
│    Pod      │
└─────────┬───┘
          │ 2. Lookup in etcd
          ▼
┌─────────────┐
│    etcd     │
│ (Services)  │
└─────────┬───┘
          │ 3. Return Service IP
          ▼
┌─────────────┐
│   CoreDNS   │
│ Returns IP  │
└─────────┬───┘
          │ 4. DNS Response
          ▼
Pod ──────┘
```

### DNS Records

#### Service DNS Names

```
<service-name>.<namespace>.svc.cluster.local

Examples:
- backend-service.production.svc.cluster.local
- database.default.svc.cluster.local
- web-service.frontend.svc.cluster.local
```

#### Pod DNS Names

```
<pod-ip-with-dashes>.<namespace>.pod.cluster.local

Examples:
- 10-1-2-3.production.pod.cluster.local
- 192-168-1-100.default.pod.cluster.local
```

### Custom DNS Configuration

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: coredns-custom
  namespace: kube-system
data:
  example.server: |
    example.com:53 {
        forward . 8.8.8.8
        log
    }
```

## 🔒 Service Mesh

### What is a Service Mesh?

A service mesh is a dedicated infrastructure layer for handling service-to-service communication, providing features like traffic management, security, and observability.

### Popular Service Mesh Solutions

```
┌─────────────────────────────────────────────────────────┐
│                 Service Mesh                            │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │    Istio    │  │   Linkerd   │  │   Consul    │     │
│  │             │  │             │  │   Connect   │     │
│  │• Feature    │  │• Lightweight│  │             │     │
│  │  rich       │  │• Simple     │  │• HashiCorp  │     │
│  │• Complex    │  │• Fast       │  │• Multi-DC   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Istio Architecture

```
┌─────────────────────────────────────────────────────────┐
│                Control Plane (istiod)                  │
├─────────────────────────────────────────────────────────┤
│  Pilot (Traffic Mgmt) │ Citadel (Security) │ Galley    │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│   Pod 1     │ │   Pod 2     │ │   Pod 3     │
│ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │
│ │   App   │ │ │ │   App   │ │ │ │   App   │ │
│ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │
│ ┌─────────┐ │ │ ┌─────────┐ │ │ ┌─────────┐ │
│ │ Envoy   │ │ │ │ Envoy   │ │ │ │ Envoy   │ │
│ │ Proxy   │ │ │ │ Proxy   │ │ │ │ Proxy   │ │
│ └─────────┘ │ │ └─────────┘ │ │ └─────────┘ │
└─────────────┘ └─────────────┘ └─────────────┘
```

## 🛠️ Network Troubleshooting

### Common Network Issues

#### Pod-to-Pod Communication

```bash
# Test basic connectivity
kubectl exec -it pod-a -- ping pod-b-ip

# Test service connectivity
kubectl exec -it pod-a -- curl service-name:port

# Check DNS resolution
kubectl exec -it pod-a -- nslookup service-name
```

#### Service Discovery Issues

```bash
# Check service endpoints
kubectl get endpoints service-name

# Check service configuration
kubectl describe service service-name

# Check DNS
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default
```

#### Network Policy Debugging

```bash
# Check if CNI supports Network Policies
kubectl get nodes -o yaml | grep -i network

# Test connectivity with network policies
kubectl exec -it source-pod -- curl target-service:port

# Check network policy logs (if supported by CNI)
kubectl logs -n kube-system -l app=calico-node
```

### Network Debugging Tools

```yaml
# Debug Pod
apiVersion: v1
kind: Pod
metadata:
  name: netshoot
spec:
  containers:
  - name: netshoot
    image: nicolaka/netshoot
    command: ["/bin/bash"]
    args: ["-c", "while true; do ping localhost; sleep 60;done"]
```

## 📝 Best Practices

### Service Design

1. **Use meaningful service names**
2. **Implement health checks**
3. **Use appropriate service types**
4. **Consider service mesh for complex scenarios**

### Network Security

1. **Implement Network Policies**
2. **Use TLS for service communication**
3. **Segment namespaces appropriately**
4. **Monitor network traffic**

### Performance

1. **Use ClusterIP for internal communication**
2. **Optimize DNS queries**
3. **Consider service topology**
4. **Monitor network latency**

## 📝 Next Steps

Now that you understand Kubernetes networking, proceed to:

- [Session Outline](./session-outline.md) - Use the structured session guide for teaching or learning

---

**💡 Key Takeaway**: Kubernetes networking is built on simple principles but offers powerful abstractions. Understanding Services, Ingress, and Network Policies is essential for building secure and scalable applications.