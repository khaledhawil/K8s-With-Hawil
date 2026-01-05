# Troubleshooting and Debugging

## 🎯 Learning Objectives

By the end of this module, you will:

- Master systematic troubleshooting methodologies for Kubernetes
- Diagnose and resolve common pod, networking, and storage issues
- Use advanced debugging tools and techniques effectively
- Implement comprehensive monitoring and alerting strategies
- Perform root cause analysis for complex system failures
- Optimize cluster performance and resource utilization
- Handle incident response and disaster recovery scenarios
- Build resilient applications with proper error handling
- Understand cluster upgrade and maintenance procedures
- Create effective documentation and runbooks for operations

## 🔍 Troubleshooting Methodology

### The DORA Approach

**D**efine → **O**bserve → **R**eflect → **A**ct

```mermaid
graph LR
    A[Define Problem] --> B[Observe Symptoms]
    B --> C[Reflect on Data]
    C --> D[Act on Solution]
    D --> E[Verify Fix]
    E --> F[Document Solution]
    F --> A
    
    style A fill:#ff9999
    style B fill:#99ccff
    style C fill:#99ff99
    style D fill:#ffcc99
    style E fill:#ff99ff
    style F fill:#cccccc
```

### Systematic Investigation Process

1. **Identify Scope**: Is it application, cluster, or infrastructure?
2. **Check Recent Changes**: What changed recently?
3. **Gather Evidence**: Logs, metrics, events, and traces
4. **Form Hypothesis**: What might be causing the issue?
5. **Test Theory**: Validate or invalidate assumptions
6. **Implement Fix**: Apply solution carefully
7. **Verify Resolution**: Confirm the problem is solved
8. **Document**: Record findings and solutions

## 🚨 Common Issues and Solutions

### Pod Issues

#### Issue 1: Pods Stuck in Pending State

**Symptoms**:
- Pods remain in `Pending` status
- No containers are created

**Investigation Commands**:

```bash
# Check pod status and events
kubectl get pods -o wide
kubectl describe pod <pod-name>

# Check node resources
kubectl top nodes
kubectl describe nodes

# Check resource quotas and limits
kubectl get resourcequota
kubectl get limitrange
```

**Common Causes and Solutions**:

```yaml
# 1. Insufficient Resources
# Solution: Add more nodes or optimize resource requests

# Check cluster capacity
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.capacity.cpu,MEMORY:.status.capacity.memory

# Scale cluster or optimize requests
apiVersion: apps/v1
kind: Deployment
metadata:
  name: optimized-app
spec:
  template:
    spec:
      containers:
      - name: app
        resources:
          requests:
            cpu: "100m"      # Reduced from 500m
            memory: "128Mi"  # Reduced from 512Mi
          limits:
            cpu: "200m"
            memory: "256Mi"

---
# 2. Node Selector Issues
# Problem: No nodes match the selector
apiVersion: v1
kind: Pod
metadata:
  name: problematic-pod
spec:
  nodeSelector:
    disk-type: ssd  # No nodes have this label
  containers:
  - name: app
    image: nginx

# Solution: Fix node selector or add labels to nodes
kubectl label nodes worker-1 disk-type=ssd

---
# 3. Taints and Tolerations
# Problem: Pod can't be scheduled on tainted nodes
apiVersion: v1
kind: Pod
metadata:
  name: fixed-pod
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu"
    effect: "NoSchedule"
  containers:
  - name: app
    image: nginx
```

#### Issue 2: Pods in CrashLoopBackOff

**Investigation Script**:

```bash
#!/bin/bash
# troubleshoot-crashloop.sh

POD_NAME=$1
NAMESPACE=${2:-default}

echo "🔍 Investigating CrashLoopBackOff for pod: $POD_NAME"

# Get pod details
echo "📊 Pod Status:"
kubectl get pod $POD_NAME -n $NAMESPACE -o wide

# Check events
echo -e "\n📅 Recent Events:"
kubectl get events --field-selector involvedObject.name=$POD_NAME -n $NAMESPACE --sort-by='.lastTimestamp'

# Get logs from current container
echo -e "\n📜 Current Container Logs:"
kubectl logs $POD_NAME -n $NAMESPACE --tail=50

# Get logs from previous container
echo -e "\n📜 Previous Container Logs:"
kubectl logs $POD_NAME -n $NAMESPACE --previous --tail=50

# Check resource usage
echo -e "\n💾 Resource Usage:"
kubectl top pod $POD_NAME -n $NAMESPACE --containers

# Check container details
echo -e "\n🔧 Container Details:"
kubectl describe pod $POD_NAME -n $NAMESPACE | grep -A 20 "Containers:"

# Check liveness/readiness probes
echo -e "\n🏥 Health Checks:"
kubectl describe pod $POD_NAME -n $NAMESPACE | grep -A 5 "Liveness\|Readiness"
```

**Common Fixes**:

```yaml
# Fix 1: Incorrect health check configuration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  template:
    spec:
      containers:
      - name: web
        image: nginx
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /health        # Ensure this endpoint exists
            port: 80
          initialDelaySeconds: 30  # Allow app to start
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3

---
# Fix 2: Resource limits too low
apiVersion: apps/v1
kind: Deployment
metadata:
  name: resource-fixed-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: my-app
        resources:
          requests:
            cpu: "100m"
            memory: "256Mi"
          limits:
            cpu: "500m"        # Increased from 200m
            memory: "512Mi"    # Increased from 256Mi

---
# Fix 3: Configuration issues
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgresql://user:pass@db:5432/mydb"
  log_level: "info"
  max_connections: "100"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: config-fixed-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: my-app
        envFrom:
        - configMapRef:
            name: app-config
        env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

#### Issue 3: ImagePullBackOff

**Diagnosis and Solutions**:

```bash
# Check image pull status
kubectl describe pod <pod-name>

# Common issues and fixes:

# 1. Invalid image name/tag
kubectl set image deployment/my-app container=correct-image:v1.2.3

# 2. Missing image pull secrets
kubectl create secret docker-registry my-registry-secret \
  --docker-server=my-registry.com \
  --docker-username=myuser \
  --docker-password=mypassword \
  --docker-email=myemail@example.com

# Add to deployment
kubectl patch deployment my-app -p '{"spec":{"template":{"spec":{"imagePullSecrets":[{"name":"my-registry-secret"}]}}}}'

# 3. Check if image exists
docker pull my-registry.com/my-app:v1.2.3
```

### Networking Issues

#### DNS Resolution Problems

**Investigation Commands**:

```bash
# Test DNS resolution inside cluster
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default

# Check CoreDNS status
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS configuration
kubectl get configmap coredns -n kube-system -o yaml

# Test service discovery
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup my-service.my-namespace.svc.cluster.local
```

**DNS Troubleshooting Pod**:

```yaml
# dns-debug-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: dns-debug
  namespace: default
spec:
  containers:
  - name: debug
    image: busybox:1.28
    command:
    - sleep
    - "3600"
    dnsPolicy: Default
  restartPolicy: Always
```

**DNS Test Script**:

```bash
#!/bin/bash
# dns-test.sh

echo "🔍 DNS Troubleshooting"

# Deploy debug pod
kubectl apply -f dns-debug-pod.yaml
kubectl wait --for=condition=ready pod/dns-debug --timeout=60s

# Test various DNS queries
echo "📡 Testing DNS resolution:"

echo "1. Kubernetes API server:"
kubectl exec dns-debug -- nslookup kubernetes.default.svc.cluster.local

echo "2. External DNS:"
kubectl exec dns-debug -- nslookup google.com

echo "3. Service in same namespace:"
kubectl exec dns-debug -- nslookup my-service

echo "4. Service in different namespace:"
kubectl exec dns-debug -- nslookup my-service.other-namespace.svc.cluster.local

echo "5. Pod DNS:"
kubectl exec dns-debug -- cat /etc/resolv.conf

# Cleanup
kubectl delete pod dns-debug
```

#### Service Connectivity Issues

**Service Debug Checklist**:

```bash
#!/bin/bash
# service-debug.sh

SERVICE_NAME=$1
NAMESPACE=${2:-default}

echo "🔍 Debugging service: $SERVICE_NAME in namespace: $NAMESPACE"

# Check service exists
echo "1. Service Details:"
kubectl get svc $SERVICE_NAME -n $NAMESPACE -o wide

# Check endpoints
echo -e "\n2. Service Endpoints:"
kubectl get endpoints $SERVICE_NAME -n $NAMESPACE

# Check target pods
echo -e "\n3. Target Pods:"
SELECTOR=$(kubectl get svc $SERVICE_NAME -n $NAMESPACE -o jsonpath='{.spec.selector}' | jq -r 'to_entries|map("\(.key)=\(.value)")|join(",")')
kubectl get pods -l "$SELECTOR" -n $NAMESPACE -o wide

# Check pod labels match service selector
echo -e "\n4. Label Matching:"
echo "Service Selector: $SELECTOR"
kubectl get pods -l "$SELECTOR" -n $NAMESPACE --show-labels

# Test connectivity
echo -e "\n5. Connectivity Test:"
kubectl run -it --rm debug --image=busybox --restart=Never -- nc -zv $SERVICE_NAME.$NAMESPACE.svc.cluster.local 80
```

**NetworkPolicy Debugging**:

```yaml
# network-debug.yaml
apiVersion: v1
kind: Pod
metadata:
  name: network-debug-client
  labels:
    app: debug-client
spec:
  containers:
  - name: debug
    image: nicolaka/netshoot
    command:
    - sleep
    - "3600"

---
apiVersion: v1
kind: Pod
metadata:
  name: network-debug-server
  labels:
    app: debug-server
spec:
  containers:
  - name: server
    image: nginx
    ports:
    - containerPort: 80

---
# Test NetworkPolicy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: test-netpol
spec:
  podSelector:
    matchLabels:
      app: debug-server
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: debug-client
    ports:
    - protocol: TCP
      port: 80
```

### Storage Issues

#### PersistentVolume Problems

**Storage Debug Script**:

```bash
#!/bin/bash
# storage-debug.sh

PVC_NAME=$1
NAMESPACE=${2:-default}

echo "🔍 Debugging PVC: $PVC_NAME in namespace: $NAMESPACE"

# Check PVC status
echo "1. PVC Details:"
kubectl get pvc $PVC_NAME -n $NAMESPACE -o wide

# Check PV details
PV_NAME=$(kubectl get pvc $PVC_NAME -n $NAMESPACE -o jsonpath='{.spec.volumeName}')
if [ -n "$PV_NAME" ]; then
    echo -e "\n2. PV Details:"
    kubectl get pv $PV_NAME -o wide
    kubectl describe pv $PV_NAME
fi

# Check storage class
SC_NAME=$(kubectl get pvc $PVC_NAME -n $NAMESPACE -o jsonpath='{.spec.storageClassName}')
if [ -n "$SC_NAME" ]; then
    echo -e "\n3. StorageClass Details:"
    kubectl get storageclass $SC_NAME -o wide
    kubectl describe storageclass $SC_NAME
fi

# Check events
echo -e "\n4. Related Events:"
kubectl get events --field-selector involvedObject.name=$PVC_NAME -n $NAMESPACE

# Check pods using this PVC
echo -e "\n5. Pods using this PVC:"
kubectl get pods -n $NAMESPACE -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.volumes[*].persistentVolumeClaim.claimName}{"\n"}{end}' | grep $PVC_NAME
```

**Common Storage Issues**:

```yaml
# Issue 1: PVC stuck in Pending
# Check available storage classes
# kubectl get storageclass

# Create proper PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: fixed-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp2  # Use existing storage class
  resources:
    requests:
      storage: 10Gi

---
# Issue 2: Mount failures
# Check node capabilities and CSI driver
apiVersion: v1
kind: Pod
metadata:
  name: storage-test-pod
spec:
  containers:
  - name: test
    image: busybox
    command:
    - sleep
    - "3600"
    volumeMounts:
    - name: test-volume
      mountPath: /data
  volumes:
  - name: test-volume
    persistentVolumeClaim:
      claimName: fixed-pvc

# Verify mount inside pod
# kubectl exec storage-test-pod -- df -h /data
# kubectl exec storage-test-pod -- touch /data/test-file
```

### Node Issues

#### Node Not Ready

**Node Debug Script**:

```bash
#!/bin/bash
# node-debug.sh

NODE_NAME=$1

echo "🔍 Debugging node: $NODE_NAME"

# Check node status
echo "1. Node Status:"
kubectl get node $NODE_NAME -o wide

# Check node conditions
echo -e "\n2. Node Conditions:"
kubectl describe node $NODE_NAME | grep -A 10 "Conditions:"

# Check node resources
echo -e "\n3. Node Resources:"
kubectl top node $NODE_NAME

# Check node events
echo -e "\n4. Node Events:"
kubectl get events --field-selector involvedObject.name=$NODE_NAME

# Check system pods on node
echo -e "\n5. System Pods:"
kubectl get pods --all-namespaces --field-selector spec.nodeName=$NODE_NAME

# Check kubelet logs (if accessible)
echo -e "\n6. Kubelet Status:"
# ssh to node and check: journalctl -u kubelet --no-pager -l
```

**Node Recovery Procedures**:

```bash
#!/bin/bash
# node-recovery.sh

NODE_NAME=$1

echo "🚑 Node Recovery Procedures for: $NODE_NAME"

# 1. Cordon node to prevent new pods
echo "1. Cordoning node..."
kubectl cordon $NODE_NAME

# 2. Drain node safely
echo "2. Draining node..."
kubectl drain $NODE_NAME --ignore-daemonsets --delete-emptydir-data --force --grace-period=30

# 3. Check if node is empty
echo "3. Checking remaining pods..."
kubectl get pods --all-namespaces --field-selector spec.nodeName=$NODE_NAME

# 4. Manual intervention point
echo "4. Manual intervention required:"
echo "   - SSH to node: ssh $NODE_NAME"
echo "   - Restart kubelet: sudo systemctl restart kubelet"
echo "   - Check disk space: df -h"
echo "   - Check memory: free -h"
echo "   - Check docker/containerd: systemctl status containerd"

# 5. Uncordon when ready
read -p "Press enter when node is fixed to uncordon..."
kubectl uncordon $NODE_NAME

echo "✅ Node recovery procedure complete"
```

## 🛠️ Advanced Debugging Tools

### Kubectl Debug Commands

```bash
# Modern debugging with kubectl debug (K8s 1.23+)
kubectl debug <pod-name> -it --image=busybox --target=<container-name>

# Debug running pod by copying it
kubectl debug mypod -it --copy-to=debug-pod --container=mycontainer -- sh

# Debug node by creating privileged pod
kubectl debug node/mynode -it --image=busybox
```

### Custom Debug Container

```yaml
# debug-toolkit.yaml
apiVersion: v1
kind: Pod
metadata:
  name: debug-toolkit
spec:
  containers:
  - name: debug
    image: nicolaka/netshoot
    command:
    - sleep
    - "3600"
    securityContext:
      capabilities:
        add:
        - NET_ADMIN
        - SYS_PTRACE
    volumeMounts:
    - name: host-proc
      mountPath: /host/proc
      readOnly: true
    - name: host-sys
      mountPath: /host/sys
      readOnly: true
  volumes:
  - name: host-proc
    hostPath:
      path: /proc
  - name: host-sys
    hostPath:
      path: /sys
  hostNetwork: true
  hostPID: true
```

### Performance Analysis

```bash
#!/bin/bash
# performance-analysis.sh

echo "📊 Kubernetes Performance Analysis"

# Cluster resource utilization
echo "1. Cluster Resource Usage:"
kubectl top nodes
kubectl top pods --all-namespaces --sort-by=cpu
kubectl top pods --all-namespaces --sort-by=memory

# Check resource requests vs usage
echo -e "\n2. Resource Efficiency:"
kubectl get pods --all-namespaces -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu,MEM_REQ:.spec.containers[*].resources.requests.memory

# Find pods without resource limits
echo -e "\n3. Pods without limits:"
kubectl get pods --all-namespaces -o json | jq -r '.items[] | select(.spec.containers[].resources.limits == null) | "\(.metadata.namespace)/\(.metadata.name)"'

# Check for OOMKilled pods
echo -e "\n4. OOMKilled pods:"
kubectl get pods --all-namespaces -o json | jq -r '.items[] | select(.status.containerStatuses[]?.lastState.terminated.reason == "OOMKilled") | "\(.metadata.namespace)/\(.metadata.name)"'

# Network performance test
echo -e "\n5. Network Performance Test:"
kubectl run iperf-server --image=networkstatic/iperf3 --port=5201 -- iperf3 -s
kubectl run iperf-client --rm -it --image=networkstatic/iperf3 -- iperf3 -c iperf-server -t 30

# Cleanup
kubectl delete pod iperf-server
```

### Log Analysis

```bash
#!/bin/bash
# log-analysis.sh

NAMESPACE=${1:-default}
APP_LABEL=${2:-app}
APP_VALUE=${3:-myapp}

echo "📜 Log Analysis for $APP_VALUE in $NAMESPACE"

# Get all pods for the application
PODS=$(kubectl get pods -n $NAMESPACE -l $APP_LABEL=$APP_VALUE -o jsonpath='{.items[*].metadata.name}')

for POD in $PODS; do
    echo "=== Logs for $POD ==="
    
    # Get recent logs
    kubectl logs $POD -n $NAMESPACE --tail=100
    
    # Check for errors
    echo "Error summary:"
    kubectl logs $POD -n $NAMESPACE --tail=1000 | grep -i error | sort | uniq -c | sort -nr | head -10
    
    # Check for warnings
    echo "Warning summary:"
    kubectl logs $POD -n $NAMESPACE --tail=1000 | grep -i warn | sort | uniq -c | sort -nr | head -10
    
    echo "========================="
done

# Aggregate error analysis
echo -e "\n🔍 Aggregate Error Analysis:"
kubectl logs -l $APP_LABEL=$APP_VALUE -n $NAMESPACE --tail=5000 | grep -i error | awk '{print $NF}' | sort | uniq -c | sort -nr | head -20
```

## 🚨 Incident Response

### Incident Response Playbook

```yaml
# incident-response.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: incident-playbook
  namespace: ops
data:
  severity-1.md: |
    # Severity 1 Incident Response
    
    ## Immediate Actions (0-15 minutes)
    1. **Acknowledge** the incident in monitoring system
    2. **Assess impact** - how many users affected?
    3. **Start war room** - gather key personnel
    4. **Initial triage** - is this a known issue?
    
    ## Investigation (15-60 minutes)
    1. Check recent deployments
    2. Review monitoring dashboards
    3. Check error logs and traces
    4. Identify root cause
    
    ## Resolution (60+ minutes)
    1. Implement fix or rollback
    2. Verify service restoration
    3. Monitor for stability
    4. Communicate resolution
    
    ## Post-Incident
    1. Write post-mortem
    2. Identify improvements
    3. Update runbooks
    4. Schedule review meeting
  
  troubleshooting-commands.md: |
    # Emergency Troubleshooting Commands
    
    ## Quick Health Check
    ```bash
    kubectl get nodes
    kubectl get pods --all-namespaces | grep -v Running
    kubectl top nodes
    kubectl get events --sort-by='.lastTimestamp' | tail -20
    ```
    
    ## Application Issues
    ```bash
    kubectl get pods -l app=myapp -o wide
    kubectl logs -l app=myapp --tail=100
    kubectl describe pod <failing-pod>
    ```
    
    ## Network Issues
    ```bash
    kubectl get svc
    kubectl get endpoints
    kubectl get networkpolicy
    ```
    
    ## Storage Issues
    ```bash
    kubectl get pv,pvc
    kubectl get storageclass
    ```
```

### Automated Incident Detection

```yaml
# incident-detection.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: incident-detection
  namespace: monitoring
spec:
  groups:
  - name: critical-alerts
    rules:
    - alert: ServiceDown
      expr: up{job="kubernetes-pods"} == 0
      for: 1m
      labels:
        severity: critical
        team: platform
      annotations:
        summary: "Service {{ $labels.instance }} is down"
        description: "Service has been down for more than 1 minute"
        runbook_url: "https://runbooks.company.com/service-down"
    
    - alert: HighErrorRate
      expr: rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m]) > 0.1
      for: 2m
      labels:
        severity: critical
        team: application
      annotations:
        summary: "High error rate detected"
        description: "Error rate is {{ $value }}% for {{ $labels.service }}"
    
    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 0m
      labels:
        severity: warning
        team: platform
      annotations:
        summary: "Pod {{ $labels.pod }} is crash looping"
        description: "Pod has restarted {{ $value }} times in the last 15 minutes"
    
    - alert: NodeNotReady
      expr: kube_node_status_condition{condition="Ready",status="true"} == 0
      for: 2m
      labels:
        severity: critical
        team: infrastructure
      annotations:
        summary: "Node {{ $labels.node }} is not ready"
        description: "Node has been not ready for more than 2 minutes"
    
    - alert: PVCPending
      expr: kube_persistentvolumeclaim_status_phase{phase="Pending"} == 1
      for: 5m
      labels:
        severity: warning
        team: platform
      annotations:
        summary: "PVC {{ $labels.persistentvolumeclaim }} is pending"
        description: "PVC has been pending for more than 5 minutes"

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: alertmanager-config
  namespace: monitoring
data:
  config.yml: |
    global:
      slack_api_url: 'https://hooks.slack.com/services/YOUR/SLACK/WEBHOOK'
    
    route:
      group_by: ['alertname', 'cluster']
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 24h
      receiver: 'default'
      routes:
      - match:
          severity: critical
        receiver: 'critical-alerts'
        continue: true
      - match:
          team: platform
        receiver: 'platform-team'
      - match:
          team: application
        receiver: 'app-team'
    
    receivers:
    - name: 'default'
      slack_configs:
      - channel: '#alerts'
        title: 'Kubernetes Alert'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
    
    - name: 'critical-alerts'
      slack_configs:
      - channel: '#critical-alerts'
        title: 'CRITICAL: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
        send_resolved: true
      pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
        description: 'Critical Kubernetes Alert'
    
    - name: 'platform-team'
      slack_configs:
      - channel: '#platform-team'
        title: 'Platform Alert: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
    
    - name: 'app-team'
      slack_configs:
      - channel: '#app-team'
        title: 'Application Alert: {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
```

## 🔧 Performance Optimization

### Cluster Optimization

```bash
#!/bin/bash
# cluster-optimization.sh

echo "⚡ Kubernetes Cluster Optimization Analysis"

# 1. Resource utilization analysis
echo "1. 📊 Resource Utilization:"
kubectl top nodes
echo ""
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU-REQ:.status.allocatable.cpu,MEM-REQ:.status.allocatable.memory

# 2. Find over-provisioned pods
echo -e "\n2. 🔍 Over-provisioned Pods:"
kubectl get pods --all-namespaces -o json | jq -r '
  .items[] | 
  select(.spec.containers[].resources.requests != null) |
  {
    namespace: .metadata.namespace,
    name: .metadata.name,
    cpu_request: .spec.containers[].resources.requests.cpu,
    memory_request: .spec.containers[].resources.requests.memory
  } | 
  select(.cpu_request and (.cpu_request | tonumber) > 1) |
  "\(.namespace)/\(.name): CPU=\(.cpu_request) MEM=\(.memory_request)"
'

# 3. Find pods without resource limits
echo -e "\n3. ⚠️  Pods without Resource Limits:"
kubectl get pods --all-namespaces -o json | jq -r '
  .items[] | 
  select(.spec.containers[].resources.limits == null) |
  "\(.metadata.namespace)/\(.metadata.name)"
' | head -10

# 4. Check HPA status
echo -e "\n4. 📈 HPA Status:"
kubectl get hpa --all-namespaces

# 5. Identify largest resource consumers
echo -e "\n5. 🏆 Top Resource Consumers:"
echo "Top CPU consumers:"
kubectl top pods --all-namespaces --sort-by=cpu | head -10
echo -e "\nTop Memory consumers:"
kubectl top pods --all-namespaces --sort-by=memory | head -10

# 6. Check for unused resources
echo -e "\n6. 🗑️  Unused Resources:"
echo "ConfigMaps not used by any pod:"
for cm in $(kubectl get configmap --all-namespaces -o json | jq -r '.items[] | "\(.metadata.namespace)/\(.metadata.name)"'); do
  namespace=$(echo $cm | cut -d'/' -f1)
  name=$(echo $cm | cut -d'/' -f2)
  if ! kubectl get pods --all-namespaces -o json | jq -e ".items[] | select(.spec.volumes[]?.configMap.name == \"$name\")" > /dev/null 2>&1; then
    echo "$cm"
  fi
done | head -5

echo -e "\nSecrets not used by any pod:"
for secret in $(kubectl get secret --all-namespaces -o json | jq -r '.items[] | select(.type != "kubernetes.io/service-account-token") | "\(.metadata.namespace)/\(.metadata.name)"'); do
  namespace=$(echo $secret | cut -d'/' -f1)
  name=$(echo $secret | cut -d'/' -f2)
  if ! kubectl get pods --all-namespaces -o json | jq -e ".items[] | select(.spec.volumes[]?.secret.secretName == \"$name\" or .spec.containers[].envFrom[]?.secretRef.name == \"$name\")" > /dev/null 2>&1; then
    echo "$secret"
  fi
done | head -5
```

### Application Performance Tuning

```yaml
# performance-optimized-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: optimized-web-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: optimized-web-app
  template:
    metadata:
      labels:
        app: optimized-web-app
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      # Performance optimizations
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - optimized-web-app
              topologyKey: kubernetes.io/hostname
      
      # Resource optimization
      containers:
      - name: web-app
        image: myapp:v1.2.3
        ports:
        - containerPort: 8080
        
        # Optimized resource allocation
        resources:
          requests:
            cpu: "100m"        # Start small
            memory: "128Mi"
          limits:
            cpu: "500m"        # Allow bursting
            memory: "512Mi"
        
        # JVM optimization for Java apps
        env:
        - name: JAVA_OPTS
          value: "-Xms128m -Xmx384m -XX:+UseG1GC -XX:+UseStringDeduplication"
        - name: GOMAXPROCS
          valueFrom:
            resourceFieldRef:
              resource: limits.cpu
        
        # Optimized health checks
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 60
          periodSeconds: 30
          timeoutSeconds: 10
          failureThreshold: 3
        
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 5
          failureThreshold: 3
        
        # Graceful shutdown
        lifecycle:
          preStop:
            exec:
              command:
              - /bin/sh
              - -c
              - sleep 15 && kill -TERM 1
      
      # Fast startup
      terminationGracePeriodSeconds: 30
      
      # DNS optimization
      dnsPolicy: ClusterFirst
      dnsConfig:
        options:
        - name: ndots
          value: "2"
        - name: edns0

---
# HPA with multiple metrics
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: optimized-web-app-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: optimized-web-app
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "100"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
```

## 🧪 Chaos Engineering for Resilience

### Chaos Testing Framework

```yaml
# chaos-testing.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: Schedule
metadata:
  name: chaos-schedule
  namespace: chaos-testing
spec:
  schedule: '0 */6 * * *'  # Every 6 hours
  historyLimit: 5
  concurrencyPolicy: Allow
  type: PodChaos
  podChaos:
    selector:
      namespaces:
      - production
      labelSelectors:
        environment: production
        chaos: enabled
    mode: one
    action: pod-kill
    duration: '30s'

---
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay
  namespace: chaos-testing
spec:
  selector:
    namespaces:
    - production
    labelSelectors:
      app: web-app
  mode: one
  action: delay
  duration: '60s'
  delay:
    latency: '100ms'
    correlation: '100'
    jitter: '10ms'
  scheduler:
    cron: '0 10 * * *'

---
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: memory-stress
  namespace: chaos-testing
spec:
  selector:
    namespaces:
    - production
    labelSelectors:
      tier: backend
  mode: one
  duration: '120s'
  stressors:
    memory:
      workers: 1
      size: '256MB'
  scheduler:
    cron: '0 14 * * *'
```

### Resilience Testing Script

```bash
#!/bin/bash
# resilience-test.sh

APP_NAME=${1:-web-app}
NAMESPACE=${2:-production}

echo "🧪 Resilience Testing for $APP_NAME in $NAMESPACE"

# Pre-test health check
echo "1. 🏥 Pre-test Health Check:"
kubectl get pods -l app=$APP_NAME -n $NAMESPACE
kubectl get svc -l app=$APP_NAME -n $NAMESPACE

# Test 1: Pod failure simulation
echo -e "\n2. 🔥 Simulating Pod Failure:"
POD_TO_KILL=$(kubectl get pods -l app=$APP_NAME -n $NAMESPACE -o jsonpath='{.items[0].metadata.name}')
echo "Killing pod: $POD_TO_KILL"
kubectl delete pod $POD_TO_KILL -n $NAMESPACE

# Wait for replacement
echo "Waiting for pod replacement..."
kubectl wait --for=condition=ready pod -l app=$APP_NAME -n $NAMESPACE --timeout=120s

# Test 2: Network partition simulation
echo -e "\n3. 🌐 Network Partition Test:"
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: chaos-isolation
  namespace: $NAMESPACE
spec:
  podSelector:
    matchLabels:
      app: $APP_NAME
  policyTypes:
  - Ingress
  - Egress
  egress: []
  ingress: []
EOF

sleep 30

# Remove network policy
kubectl delete networkpolicy chaos-isolation -n $NAMESPACE

# Test 3: Resource exhaustion
echo -e "\n4. 💾 Resource Exhaustion Test:"
kubectl run stress-test --image=busybox -n $NAMESPACE --rm -it --restart=Never -- sh -c "
  for i in {1..100}; do
    dd if=/dev/zero of=/tmp/file\$i bs=1M count=10 2>/dev/null &
  done
  wait
"

# Final health check
echo -e "\n5. 🏥 Post-test Health Check:"
kubectl get pods -l app=$APP_NAME -n $NAMESPACE
echo "Application endpoints:"
kubectl get endpoints -l app=$APP_NAME -n $NAMESPACE

echo "✅ Resilience testing complete!"
```

## 📚 Runbooks and Documentation

### Automated Runbook Generation

```yaml
# runbook-generator.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: runbook-generator
  namespace: ops
data:
  generate-runbooks.sh: |
    #!/bin/bash
    # Generate operational runbooks from cluster state
    
    NAMESPACE=${1:-default}
    OUTPUT_DIR=${2:-/tmp/runbooks}
    
    mkdir -p $OUTPUT_DIR
    
    echo "📚 Generating runbooks for namespace: $NAMESPACE"
    
    # Generate deployment runbooks
    for deployment in $(kubectl get deployments -n $NAMESPACE -o jsonpath='{.items[*].metadata.name}'); do
      cat > $OUTPUT_DIR/$deployment-runbook.md <<EOF
    # $deployment Runbook
    
    ## Quick Status Check
    \`\`\`bash
    kubectl get deployment $deployment -n $NAMESPACE
    kubectl get pods -l app=$deployment -n $NAMESPACE
    kubectl describe deployment $deployment -n $NAMESPACE
    \`\`\`
    
    ## Scaling
    \`\`\`bash
    # Scale up
    kubectl scale deployment $deployment --replicas=5 -n $NAMESPACE
    
    # Scale down
    kubectl scale deployment $deployment --replicas=1 -n $NAMESPACE
    \`\`\`
    
    ## Troubleshooting
    \`\`\`bash
    # Check logs
    kubectl logs -l app=$deployment -n $NAMESPACE --tail=100
    
    # Get events
    kubectl get events --field-selector involvedObject.name=$deployment -n $NAMESPACE
    
    # Restart deployment
    kubectl rollout restart deployment/$deployment -n $NAMESPACE
    \`\`\`
    
    ## Emergency Procedures
    \`\`\`bash
    # Emergency stop
    kubectl scale deployment $deployment --replicas=0 -n $NAMESPACE
    
    # Rollback
    kubectl rollout undo deployment/$deployment -n $NAMESPACE
    \`\`\`
    EOF
    
      echo "Generated runbook for $deployment"
    done
    
    # Generate service runbooks
    for service in $(kubectl get services -n $NAMESPACE -o jsonpath='{.items[*].metadata.name}'); do
      cat > $OUTPUT_DIR/$service-service-runbook.md <<EOF
    # $service Service Runbook
    
    ## Service Status
    \`\`\`bash
    kubectl get service $service -n $NAMESPACE -o wide
    kubectl get endpoints $service -n $NAMESPACE
    kubectl describe service $service -n $NAMESPACE
    \`\`\`
    
    ## Connectivity Testing
    \`\`\`bash
    # Test from inside cluster
    kubectl run test-pod --image=busybox --rm -it --restart=Never -- nc -zv $service.$NAMESPACE.svc.cluster.local 80
    
    # Test DNS resolution
    kubectl run test-pod --image=busybox --rm -it --restart=Never -- nslookup $service.$NAMESPACE.svc.cluster.local
    \`\`\`
    EOF
    
      echo "Generated service runbook for $service"
    done
    
    echo "✅ Runbooks generated in $OUTPUT_DIR"

---
apiVersion: batch/v1
kind: Job
metadata:
  name: runbook-generator
  namespace: ops
spec:
  template:
    spec:
      containers:
      - name: generator
        image: bitnami/kubectl
        command:
        - /bin/bash
        - /scripts/generate-runbooks.sh
        - production
        - /output
        volumeMounts:
        - name: scripts
          mountPath: /scripts
        - name: output
          mountPath: /output
      volumes:
      - name: scripts
        configMap:
          name: runbook-generator
          defaultMode: 0755
      - name: output
        emptyDir: {}
      restartPolicy: Never
```

## 📝 Next Steps

Continue your Kubernetes expertise with:

- [Cloud Integration](./15-cloud-integration.md) - Learn cloud-specific patterns and services
- [Cost Optimization](./16-cost-optimization.md) - Optimize resource usage and costs

---

**💡 Key Takeaway**: Effective troubleshooting combines systematic methodology, comprehensive tooling, proactive monitoring, and well-documented procedures. Master these skills to maintain reliable, performant Kubernetes environments and respond effectively to incidents.