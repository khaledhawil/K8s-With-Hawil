# RKE Deployment Comparison and Optimization Guide

## Overview

This guide compares different RKE deployment methods, provides optimization strategies, and helps you choose the right approach for your needs.

## Deployment Method Comparison

### Vagrant vs Multipass vs Ubuntu VMs

| Aspect | Vagrant | Multipass | Ubuntu VMs |
|--------|---------|-----------|------------|
| **Setup Complexity** | Medium | Low | High |
| **VM Creation Time** | 5-10 min | 10-30 sec | 15-30 min |
| **Resource Overhead** | Medium | Low | Low |
| **Automation** | Excellent | Good | Manual |
| **Reproducibility** | Excellent | Good | Fair |
| **File Sharing** | Good | Excellent | Manual |
| **Snapshot Support** | Limited | Yes | Hypervisor-dependent |
| **Multi-VM Orchestration** | Excellent | Good | Manual |
| **Cross-platform** | Yes | Yes | No (Linux-specific) |
| **Learning Curve** | Moderate | Low | Low |
| **Configuration Management** | Vagrantfile | cloud-init | Manual scripts |
| **Network Configuration** | Flexible | Simple | Flexible |
| **Best For** | Lab environments, complex setups | Quick dev, testing | Production-like environments |

### Development vs Production Configurations

| Feature | Development | Production |
|---------|-------------|------------|
| **Node Count** | 1-2 nodes | 6+ nodes (3 control, 3+ workers) |
| **Resources per Node** | 2GB RAM, 1-2 CPUs | 4-8GB RAM, 2-4 CPUs |
| **High Availability** | No | Yes (3+ control plane, 3+ etcd) |
| **Load Balancer** | No | Yes (HAProxy, NGINX, cloud LB) |
| **Monitoring** | metrics-server only | Full stack (Prometheus, Grafana) |
| **Logging** | kubectl logs | Centralized (ELK, Loki) |
| **Backup Strategy** | Manual/occasional | Automated hourly/daily |
| **Security** | Basic | Hardened (PSP, NetworkPolicy, RBAC) |
| **Ingress** | Optional | Required (NGINX, Traefik) |
| **Storage** | local-path | Production CSI (Longhorn, Rook-Ceph) |
| **Update Strategy** | Immediate | Staged with rollback plan |

## Decision Tree

```
What is your primary goal?
│
├─ Learning Kubernetes?
│  └─ Use: Multipass Dev (fastest iteration)
│
├─ Development/Testing Applications?
│  ├─ Need multi-node features? → Vagrant Dev
│  └─ Single node sufficient? → Multipass Dev
│
├─ Simulating Production?
│  ├─ On workstation? → Vagrant Prod
│  └─ On servers? → Ubuntu VM Prod
│
└─ Actual Production?
   ├─ Bare metal/VMs? → Ubuntu VM Prod
   ├─ Cloud? → Consider managed Kubernetes or cloud-specific guides
   └─ Edge/IoT? → Consider k3s instead
```

## Component Deep Dive

### etcd Configuration

**Development:**
```yaml
services:
  etcd:
    snapshot: false
    creation: 6h
    retention: 24h
```

**Production:**
```yaml
services:
  etcd:
    backup_config:
      enabled: true
      interval_hours: 12
      retention: 6
      s3backupconfig:  # Optional: backup to S3
        endpoint: s3.amazonaws.com
        bucketName: my-etcd-backups
        region: us-east-1
        access_key: ""
        secret_key: ""
    creation: 12h
    retention: 72h
    snapshot: true
    extra_args:
      heartbeat-interval: "500"
      election-timeout: "5000"
      quota-backend-bytes: "8589934592"  # 8GB
      auto-compaction-retention: "8"
      max-snapshots: "5"
      max-wals: "5"
```

**Why these settings:**
- **snapshot: true**: Enables automated backups
- **interval_hours: 12**: Backup every 12 hours (adjust based on change frequency)
- **retention: 6**: Keep last 6 snapshots (3 days of hourly backups)
- **quota-backend-bytes**: Limits etcd database size (prevents disk exhaustion)
- **auto-compaction**: Removes old revisions automatically
- **max-snapshots/max-wals**: Limits disk usage

### API Server Configuration

**Development:**
```yaml
services:
  kube-api:
    service_cluster_ip_range: 10.43.0.0/16
    pod_security_policy: false
```

**Production:**
```yaml
services:
  kube-api:
    service_cluster_ip_range: 10.43.0.0/16
    service_node_port_range: 30000-32767
    pod_security_policy: true
    always_pull_images: false
    audit_log:
      enabled: true
      configuration:
        max_age: 30
        max_backup: 10
        max_size: 100
        path: /var/log/kube-audit/audit.log
        format: json
        policy:
          apiVersion: audit.k8s.io/v1
          kind: Policy
          rules:
          - level: Metadata
            resources:
            - group: ""
              resources: ["secrets", "configmaps"]
          - level: RequestResponse
            resources:
            - group: ""
              resources: ["pods"]
            verbs: ["create", "delete", "patch"]
    extra_args:
      enable-admission-plugins: "NamespaceLifecycle,LimitRanger,ServiceAccount,DefaultStorageClass,DefaultTolerationSeconds,MutatingAdmissionWebhook,ValidatingAdmissionWebhook,ResourceQuota,NodeRestriction,PodSecurityPolicy"
      profiling: "false"
      anonymous-auth: "false"
      event-ttl: "168h"
      request-timeout: "300s"
    extra_binds:
      - "/var/log/kube-audit:/var/log/kube-audit"
```

**Key production features:**
- **audit_log**: Tracks all API requests for security and compliance
- **admission-plugins**: Enforce security and resource policies
- **profiling: false**: Reduces attack surface
- **anonymous-auth: false**: Requires authentication
- **event-ttl: 168h**: Keeps events for 1 week (helps debugging)

### Network Plugin Comparison

**Canal (Default):**
```yaml
network:
  plugin: canal
  options:
    canal_flannel_backend_type: vxlan
```
- **Pros**: Good balance, includes network policy (Calico)
- **Cons**: More resource usage than basic Flannel
- **Use when**: Need network policies

**Flannel (Lightweight):**
```yaml
network:
  plugin: flannel
  options:
    flannel_backend_type: vxlan
```
- **Pros**: Lightweight, simple, fast
- **Cons**: No network policy support
- **Use when**: Development, no security requirements

**Calico (Advanced):**
```yaml
network:
  plugin: calico
  calico_cloud_provider: ""
```
- **Pros**: Advanced network policies, BGP support
- **Cons**: More complex, higher resource usage
- **Use when**: Complex networking needs, large clusters

**Weave (User-friendly):**
```yaml
network:
  plugin: weave
```
- **Pros**: Easy setup, built-in encryption
- **Cons**: Performance overhead
- **Use when**: Need encryption, ease of use priority

## Performance Optimization

### Resource Allocation Guidelines

**Small Development Cluster (1-2 nodes):**
```
Control Plane: 2GB RAM, 2 CPUs
Worker: 2GB RAM, 2 CPUs
Total: 4-6GB RAM, 4 CPUs
```

**Medium Development Cluster (3-4 nodes):**
```
Control Plane: 2GB RAM, 2 CPUs
Workers (3): 2GB RAM, 2 CPUs each
Total: 8GB RAM, 8 CPUs
```

**Small Production Cluster:**
```
Control Plane (3): 4GB RAM, 2 CPUs each
Workers (3): 4GB RAM, 2 CPUs each
Load Balancer: 1GB RAM, 1 CPU
Total: 25GB RAM, 13 CPUs
```

**Large Production Cluster:**
```
Control Plane (3): 8GB RAM, 4 CPUs each
etcd (separate, 3): 8GB RAM, 4 CPUs each
Workers (5+): 8-16GB RAM, 4-8 CPUs each
Load Balancer: 2GB RAM, 2 CPUs
Total: 80+ GB RAM, 50+ CPUs
```

### Tuning for Different Workloads

**CPU-Intensive Workloads:**
```yaml
services:
  kubelet:
    extra_args:
      cpu-manager-policy: "static"
      kube-reserved: "cpu=500m,memory=500Mi"
      system-reserved: "cpu=500m,memory=500Mi"
```

**Memory-Intensive Workloads:**
```yaml
services:
  kubelet:
    extra_args:
      eviction-hard: "memory.available<500Mi,nodefs.available<10%"
      eviction-soft: "memory.available<1Gi,nodefs.available<15%"
      eviction-soft-grace-period: "memory.available=1m30s,nodefs.available=2m"
```

**High Pod Density:**
```yaml
services:
  kubelet:
    extra_args:
      max-pods: "250"
      pods-per-core: "10"
      pod-max-pids: "4096"
```

### Network Performance Tuning

**For high throughput:**
```yaml
network:
  plugin: canal
  mtu: 9000  # Jumbo frames (if network supports)
  options:
    canal_flannel_backend_type: host-gw  # Faster than vxlan, no overlay
```

**For low latency:**
```yaml
services:
  kubelet:
    extra_args:
      network-plugin-mtu: "1450"
      serialize-image-pulls: "false"
```

## Security Hardening

### Development Security (Minimal)

```yaml
# Basic RBAC
authorization:
  mode: rbac

# Basic authentication
authentication:
  strategy: x509

# No additional hardening
```

### Production Security (Comprehensive)

```yaml
# Strong RBAC
authorization:
  mode: rbac

# Certificate-based auth with SAN
authentication:
  strategy: x509
  sans:
    - "load-balancer.example.com"
    - "10.0.0.100"

# Enable PSP
services:
  kube-api:
    pod_security_policy: true
    extra_args:
      enable-admission-plugins: "NodeRestriction,PodSecurityPolicy,ServiceAccount,NamespaceLifecycle,LimitRanger"
      profiling: "false"
      anonymous-auth: "false"
      audit-log-path: "/var/log/kube-audit/audit.log"

# Kubelet security
services:
  kubelet:
    extra_args:
      protect-kernel-defaults: "true"
      make-iptables-util-chains: "true"
      tls-cipher-suites: "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256"
      event-qps: "0"
```

**Additional production security measures:**

1. **Network Policies:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: default
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

2. **Pod Security Policies:**
```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  runAsUser:
    rule: MustRunAsNonRoot
  seLinux:
    rule: RunAsAny
  fsGroup:
    rule: RunAsAny
  volumes:
  - 'configMap'
  - 'emptyDir'
  - 'projected'
  - 'secret'
  - 'downwardAPI'
  - 'persistentVolumeClaim'
```

3. **RBAC Least Privilege:**
```bash
# Create read-only user
kubectl create serviceaccount readonly-user -n default
kubectl create clusterrolebinding readonly-user --clusterrole=view --serviceaccount=default:readonly-user

# Create namespace-admin
kubectl create rolebinding namespace-admin --clusterrole=admin --user=dev-user --namespace=development
```

## Monitoring and Observability

### Development Monitoring

**Minimal (included with RKE):**
```yaml
monitoring:
  provider: metrics-server
```

**Access:**
```bash
kubectl top nodes
kubectl top pods -A
```

### Production Monitoring

**Full Stack Setup:**

1. **Prometheus + Grafana:**
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=100Gi \
  --set alertmanager.enabled=true \
  --set grafana.adminPassword=<secure-password>
```

2. **Logging (Loki):**
```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack \
  --namespace logging \
  --create-namespace \
  --set promtail.enabled=true \
  --set grafana.enabled=true
```

3. **Distributed Tracing (Jaeger):**
```bash
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm install jaeger jaegertracing/jaeger \
  --namespace tracing \
  --create-namespace
```

### Key Metrics to Monitor

**Cluster Health:**
- Node availability and resource usage
- etcd latency and leader changes
- API server request rate and latency
- Control plane component health

**Application Health:**
- Pod restart counts
- Container CPU/memory usage
- Deployment replica availability
- Service endpoint availability

**Sample Prometheus Queries:**
```promql
# Node CPU usage
100 - (avg by (instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Pod memory usage
sum(container_memory_working_set_bytes{pod!=""}) by (pod, namespace)

# API server latency
histogram_quantile(0.99, sum(rate(apiserver_request_duration_seconds_bucket[5m])) by (le, verb))

# etcd leader changes
rate(etcd_server_leader_changes_seen_total[10m])
```

## Backup and Disaster Recovery

### Development Backup Strategy

**Minimal approach:**
```bash
# Manual etcd snapshot
./rke etcd snapshot-save --name dev-backup

# Backup cluster config
cp cluster.yml cluster.yml.backup
cp cluster.rkestate cluster.rkestate.backup
```

### Production Backup Strategy

**Comprehensive approach:**

1. **Automated etcd Backups:**
```yaml
services:
  etcd:
    backup_config:
      enabled: true
      interval_hours: 6  # Every 6 hours
      retention: 12      # Keep 12 snapshots (3 days)
      safe_timestamp: false
      timeout: 300
      s3backupconfig:
        endpoint: s3.amazonaws.com
        bucket_name: prod-k8s-backups
        region: us-east-1
        folder: etcd-snapshots
```

2. **Application Backup (Velero):**
```bash
# Install Velero
wget https://github.com/vmware-tanzu/velero/releases/download/v1.12.0/velero-v1.12.0-linux-amd64.tar.gz
tar -xvf velero-v1.12.0-linux-amd64.tar.gz
sudo mv velero-v1.12.0-linux-amd64/velero /usr/local/bin/

# Configure with S3
velero install \
  --provider aws \
  --plugins velero/velero-plugin-for-aws:v1.8.0 \
  --bucket k8s-velero-backups \
  --backup-location-config region=us-east-1 \
  --snapshot-location-config region=us-east-1 \
  --secret-file ./credentials-velero

# Schedule daily backups
velero schedule create daily-backup --schedule="0 2 * * *"
```

3. **Disaster Recovery Testing:**
```bash
# Test etcd restore
./rke etcd snapshot-restore --name snapshot-name

# Test Velero restore
velero restore create --from-backup daily-backup-20240104
```

## Cost Optimization

### Development Environment

**Minimize costs:**
1. Use single-node clusters when possible
2. Reduce resource allocations (1-2GB RAM per node)
3. Use local storage (no external storage costs)
4. Disable monitoring stack (use metrics-server only)
5. Suspend VMs when not in use

```bash
# Vagrant: Suspend to save resources
vagrant suspend

# Multipass: Stop instances
multipass stop rke-dev
```

### Production Environment

**Optimize for efficiency:**

1. **Right-size nodes:**
```bash
# Monitor actual usage
kubectl top nodes
kubectl top pods -A

# Adjust based on 70-80% utilization target
```

2. **Use pod resource limits:**
```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```

3. **Enable cluster autoscaling:**
```yaml
# For cloud providers
# Install cluster-autoscaler
helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --set autoDiscovery.clusterName=my-cluster \
  --set cloudProvider=aws
```

4. **Use Horizontal Pod Autoscaling:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

5. **Implement pod priority:**
```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
---
apiVersion: v1
kind: Pod
metadata:
  name: critical-app
spec:
  priorityClassName: high-priority
  containers:
  - name: app
    image: myapp:latest
```

## Troubleshooting Common Issues

### Issue: Slow Cluster Performance

**Diagnosis:**
```bash
# Check resource usage
kubectl top nodes
kubectl top pods -A

# Check etcd performance
multipass exec rke-control -- docker exec $(docker ps | grep etcd | awk '{print $1}' | head -1) etcdctl endpoint status --write-out=table

# Check API server latency
kubectl get --raw /metrics | grep apiserver_request_duration_seconds
```

**Solutions:**
1. Increase node resources
2. Optimize etcd (SSD storage, increase resources)
3. Reduce API server load (increase cache sizes)
4. Tune kubelet settings

### Issue: etcd Performance Degradation

**Diagnosis:**
```bash
# Check etcd size
etcdctl endpoint status --write-out=table

# Check disk I/O
iostat -x 1 5
```

**Solutions:**
```yaml
services:
  etcd:
    extra_args:
      quota-backend-bytes: "8589934592"  # Increase limit
      auto-compaction-retention: "8"      # More aggressive compaction
      snapshot-count: "5000"              # Reduce snapshot frequency
```

### Issue: Node Not Joining Cluster

**Diagnosis:**
```bash
# Check node status
kubectl get nodes

# Check kubelet logs on problem node
multipass exec rke-worker1 -- sudo journalctl -u kubelet -n 100

# Check Docker status
multipass exec rke-worker1 -- systemctl status docker
```

**Solutions:**
1. Verify SSH connectivity: `ssh ubuntu@<node-ip>`
2. Ensure Docker is running: `systemctl start docker`
3. Check firewall rules allow required ports
4. Verify cluster.yml has correct node IP
5. Remove and re-add node to cluster

## Upgrade Strategies

### Development Upgrades

**Simple upgrade:**
```bash
# Update Kubernetes version in cluster.yml
sed -i 's/v1.28.7/v1.29.0/' cluster.yml

# Upgrade cluster
./rke up
```

### Production Upgrades

**Staged upgrade with validation:**

1. **Pre-upgrade:**
```bash
# Backup everything
./rke etcd snapshot-save --name pre-upgrade-backup
cp cluster.yml cluster.yml.pre-upgrade
cp cluster.rkestate cluster.rkestate.pre-upgrade

# Test in staging environment first
```

2. **Upgrade process:**
```yaml
# Configure safe upgrade strategy
upgrade_strategy:
  max_unavailable_worker: "10%"
  max_unavailable_controlplane: "1"
  drain: true
  drain_input:
    force: false
    ignore_daemonsets: true
    delete_local_data: true
    timeout: 300
    grace_period: 30
```

```bash
# Update version
sed -i 's/kubernetes_version: "v1.28.7-rancher1-1"/kubernetes_version: "v1.29.0-rancher1-1"/' cluster.yml

# Perform upgrade
./rke up

# Monitor progress
watch kubectl get nodes
kubectl get pods -A -w
```

3. **Post-upgrade validation:**
```bash
# Verify all nodes upgraded
kubectl get nodes -o wide

# Check system pods
kubectl get pods -n kube-system

# Test workloads
kubectl get pods -A

# Verify metrics
kubectl top nodes

# Test application endpoints
curl http://your-app-endpoint
```

4. **Rollback if needed:**
```bash
# Restore from backup
./rke etcd snapshot-restore --name pre-upgrade-backup

# Or revert cluster.yml and rerun
cp cluster.yml.pre-upgrade cluster.yml
./rke up
```

## Best Practices Summary

### Development

1. **Use appropriate environment:** Multipass for speed, Vagrant for complex setups
2. **Minimize resources:** 2GB RAM, 1-2 CPUs per node
3. **Single-node clusters:** Sufficient for most development work
4. **Skip unnecessary components:** No ingress, basic monitoring
5. **Use snapshots:** Quick recovery from mistakes
6. **Version control:** Keep cluster.yml in git (not .rkestate!)

### Production

1. **High availability:** Minimum 3 control plane, 3 etcd, 3 workers
2. **Load balancer:** Always use for API server access
3. **Automated backups:** etcd snapshots every 6-12 hours
4. **Monitoring:** Full observability stack (Prometheus, Grafana, logs)
5. **Security:** Enable PSP, network policies, RBAC, audit logs
6. **Disaster recovery:** Regular testing of backup restoration
7. **Staged updates:** Test in staging, use safe upgrade strategies
8. **Documentation:** Maintain runbooks for common operations

## Choosing Between RKE and Alternatives

### RKE vs k3s

**Use RKE when:**
- Need full Kubernetes features
- Production enterprise deployments
- Rancher integration planned
- Team experienced with Docker

**Use k3s when:**
- Resource-constrained environments
- Edge/IoT deployments
- Single-binary simplicity preferred
- Fastest possible deployment

### RKE vs kubeadm

**Use RKE when:**
- Want simplified cluster management
- Need RKE's backup/restore features
- Prefer Docker-based deployment
- Want Rancher ecosystem integration

**Use kubeadm when:**
- Need maximum flexibility
- Want community standard tool
- Comfortable with manual configuration
- Need specific Kubernetes configurations

### RKE vs managed Kubernetes

**Use RKE when:**
- On-premises or bare metal
- Need full cluster control
- Cost optimization important
- Specific compliance requirements

**Use managed K8s (EKS/GKE/AKS) when:**
- In cloud already
- Want minimal ops overhead
- Need cloud provider integrations
- Team size is small

## Conclusion

RKE provides an excellent balance between ease of use and production capabilities. Choose your deployment method based on:

- **Development/Learning:** Multipass for speed, Vagrant for realism
- **Production:** Ubuntu VMs or cloud instances with HA configuration
- **Scale:** Start simple, add complexity as needed
- **Team expertise:** Match complexity to team capabilities

For detailed guides on each deployment method, see:
- [vagrant-dev.md](vagrant-dev.md) and [vagrant-prod.md](vagrant-prod.md)
- [multipass-dev.md](multipass-dev.md) and [multipass-prod.md](multipass-prod.md)
- [ubuntu-vm-dev.md](ubuntu-vm-dev.md) and [ubuntu-vm-prod.md](ubuntu-vm-prod.md)
