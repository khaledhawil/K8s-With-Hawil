# Cost Optimization

## 🎯 Learning Objectives

By the end of this module, you will:

- Implement comprehensive FinOps practices for Kubernetes workloads
- Master resource optimization techniques and right-sizing strategies
- Configure advanced cost monitoring and alerting systems
- Leverage spot instances and preemptible nodes effectively
- Design cost-aware scheduling and resource allocation policies
- Build automated cost governance and chargeback systems
- Optimize storage costs and data lifecycle management
- Implement green computing practices and carbon-aware scheduling
- Create cost-efficient CI/CD pipelines and development workflows
- Establish enterprise-grade cost accountability and reporting

## 💰 FinOps Framework for Kubernetes

### Cost Visibility and Accountability

```yaml
# cost-visibility.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cost-monitoring
  labels:
    cost-center: "platform-team"
    environment: "production"
    project: "finops"

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-allocation-config
  namespace: cost-monitoring
data:
  cost-model.yaml: |
    # Cost allocation model
    costModel:
      cpu:
        hourlyCost: 0.0464  # AWS m5.large
        unit: "core"
      memory:
        hourlyCost: 0.0116  # per GB
        unit: "GB"
      storage:
        gp3:
          hourlyCost: 0.00014  # per GB per hour
          iops: 0.000069      # per IOPS per hour
        efs:
          hourlyCost: 0.00417  # per GB per hour
      network:
        dataTransfer: 0.09   # per GB
        loadBalancer: 0.025  # per hour
    
    # Cost centers and chargebacks
    costCenters:
      engineering:
        namespaces: ["dev-*", "staging"]
        allocation: "actual"
      product:
        namespaces: ["prod-web", "prod-api"]
        allocation: "proportional"
      data:
        namespaces: ["analytics", "ml-*"]
        allocation: "actual"

---
# Cost tracking with resource quotas
apiVersion: v1
kind: ResourceQuota
metadata:
  name: cost-budget-dev
  namespace: development
  labels:
    cost-center: "engineering"
    budget-limit: "1000"  # Monthly budget in USD
spec:
  hard:
    requests.cpu: "20"       # ~$670/month
    requests.memory: "40Gi"  # ~$330/month
    limits.cpu: "40"
    limits.memory: "80Gi"
    persistentvolumeclaims: "10"
    requests.storage: "500Gi"

---
apiVersion: v1
kind: LimitRange
metadata:
  name: cost-controls
  namespace: development
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    max:
      cpu: "2"
      memory: "4Gi"
    min:
      cpu: "50m"
      memory: "64Mi"
    type: Container
  - max:
      storage: "50Gi"
    min:
      storage: "1Gi"
    type: PersistentVolumeClaim
```

### Advanced Cost Monitoring Stack

```yaml
# cost-monitoring-stack.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kubecost
  namespace: cost-monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kubecost
  template:
    metadata:
      labels:
        app: kubecost
    spec:
      containers:
      - name: cost-analyzer
        image: gcr.io/kubecost1/cost-analyzer:latest
        ports:
        - containerPort: 9090
        env:
        - name: PROMETHEUS_SERVER_ENDPOINT
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: CLOUD_PROVIDER_API_KEY
          valueFrom:
            secretKeyRef:
              name: cloud-credentials
              key: api-key
        - name: KUBECOST_TOKEN
          valueFrom:
            secretKeyRef:
              name: kubecost-token
              key: token
        resources:
          requests:
            cpu: 200m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi
        volumeMounts:
        - name: cost-data
          mountPath: /var/configs
      volumes:
      - name: cost-data
        persistentVolumeClaim:
          claimName: kubecost-data

---
apiVersion: v1
kind: Service
metadata:
  name: kubecost-service
  namespace: cost-monitoring
spec:
  selector:
    app: kubecost
  ports:
  - port: 9090
    targetPort: 9090

---
# OpenCost for open-source cost monitoring
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opencost
  namespace: cost-monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: opencost
  template:
    metadata:
      labels:
        app: opencost
    spec:
      containers:
      - name: opencost
        image: quay.io/kubecost1/kubecost-cost-model:latest
        ports:
        - containerPort: 9003
        env:
        - name: PROMETHEUS_SERVER_ENDPOINT
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: CLOUD_PROVIDER_API_KEY
          valueFrom:
            secretKeyRef:
              name: cloud-credentials
              key: api-key
        - name: CLUSTER_ID
          value: "production-cluster"
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 300m
            memory: 512Mi

---
# Cost metrics collection
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-prometheus-config
  namespace: cost-monitoring
data:
  cost-rules.yaml: |
    groups:
    - name: cost-metrics
      interval: 30s
      rules:
      # Node cost per hour
      - record: node_cost_per_hour
        expr: |
          (
            kube_node_labels{label_node_kubernetes_io_instance_type!=""}
            * on(node) group_left(instance_type)
            kube_node_labels{label_node_kubernetes_io_instance_type!=""}
          ) * on(instance_type) group_left(cost)
          instance_type_cost
      
      # Pod cost calculation
      - record: pod_cost_per_hour
        expr: |
          (
            container_spec_cpu_quota / container_spec_cpu_period
            * on(node) group_left(cost_per_cpu_hour)
            node_cost_per_cpu_hour
          ) + (
            container_spec_memory_limit_bytes / 1024 / 1024 / 1024
            * on(node) group_left(cost_per_memory_gb_hour)
            node_cost_per_memory_gb_hour
          )
      
      # Namespace cost aggregation
      - record: namespace_cost_per_hour
        expr: |
          sum by (namespace) (
            pod_cost_per_hour
          )
      
      # Storage cost calculation
      - record: pvc_cost_per_hour
        expr: |
          kube_persistentvolumeclaim_resource_requests_storage_bytes / 1024 / 1024 / 1024
          * on(storageclass) group_left(cost_per_gb_hour)
          storage_class_cost_per_gb_hour

---
# Cost alerting rules
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: cost-alerts
  namespace: cost-monitoring
spec:
  groups:
  - name: cost-management
    rules:
    - alert: HighNamespaceCost
      expr: namespace_cost_per_hour * 24 * 30 > 1000
      for: 1h
      labels:
        severity: warning
        cost_category: overspend
      annotations:
        summary: "High cost in namespace {{ $labels.namespace }}"
        description: "Namespace {{ $labels.namespace }} projected monthly cost: ${{ $value }}"
        runbook_url: "https://runbooks.company.com/cost-optimization"
    
    - alert: UnusedResources
      expr: |
        (
          avg_over_time(rate(container_cpu_usage_seconds_total[5m])[24h:5m])
          / on(pod, namespace) group_left()
          (kube_pod_container_resource_requests{resource="cpu"} / 1000)
        ) < 0.1
      for: 24h
      labels:
        severity: info
        cost_category: waste
      annotations:
        summary: "Low CPU utilization in {{ $labels.namespace }}/{{ $labels.pod }}"
        description: "CPU utilization below 10% for 24h: {{ $value }}%"
    
    - alert: OvercommittedNode
      expr: |
        (
          sum by (node) (kube_pod_container_resource_requests{resource="memory"})
          / sum by (node) (kube_node_status_allocatable{resource="memory"})
        ) > 0.9
      for: 15m
      labels:
        severity: warning
        cost_category: efficiency
      annotations:
        summary: "Node {{ $labels.node }} overcommitted"
        description: "Memory requests exceed 90% of allocatable: {{ $value }}%"
    
    - alert: ExpensiveStorageUnused
      expr: |
        (
          kube_persistentvolumeclaim_status_phase{phase="Bound"} == 1
          unless on(persistentvolumeclaim, namespace)
          kube_pod_spec_volumes_persistentvolumeclaim_readonly
        )
        * on(persistentvolumeclaim, namespace) group_left(storageclass)
        kube_persistentvolumeclaim_info{storageclass=~".*premium.*|.*ssd.*"}
      for: 7d
      labels:
        severity: info
        cost_category: waste
      annotations:
        summary: "Expensive PVC unused: {{ $labels.persistentvolumeclaim }}"
        description: "Premium storage in {{ $labels.namespace }} unused for 7 days"
```

## 🏷️ Resource Right-Sizing and Optimization

### Vertical Pod Autoscaler for Cost Optimization

```yaml
# vpa-cost-optimization.yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: cost-optimized-vpa
  namespace: production
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-application
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
    - containerName: app
      maxAllowed:
        cpu: "2"
        memory: "4Gi"
      minAllowed:
        cpu: "100m"
        memory: "128Mi"
      controlledResources:
      - cpu
      - memory
      # Cost-aware scaling policy
      mode: Auto

---
# Custom resource recommender
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cost-aware-recommender
  namespace: cost-monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cost-aware-recommender
  template:
    metadata:
      labels:
        app: cost-aware-recommender
    spec:
      containers:
      - name: recommender
        image: custom/cost-recommender:v1.0.0
        env:
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: COST_MODEL_CONFIG
          value: "/config/cost-model.yaml"
        - name: RECOMMENDATION_INTERVAL
          value: "1h"
        - name: UTILIZATION_TARGET
          value: "70"  # Target 70% utilization for cost efficiency
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 200m
            memory: 512Mi
        volumeMounts:
        - name: cost-config
          mountPath: /config
      volumes:
      - name: cost-config
        configMap:
          name: cost-allocation-config

---
# Automated right-sizing with custom controller
apiVersion: v1
kind: ConfigMap
metadata:
  name: rightsizing-policy
  namespace: cost-monitoring
data:
  policy.yaml: |
    rightsizing:
      enabled: true
      analysisWindow: "7d"
      minimumSamples: 100
      targetUtilization:
        cpu: 70
        memory: 80
      safetyMargin:
        cpu: 20
        memory: 10
      costThreshold: 5.0  # Minimum $5/month savings
      
      # Workload-specific policies
      workloadPolicies:
        - name: web-apps
          selector:
            labels:
              tier: frontend
          targetUtilization:
            cpu: 60
            memory: 70
        
        - name: databases
          selector:
            labels:
              component: database
          targetUtilization:
            cpu: 80
            memory: 90
          safetyMargin:
            cpu: 30
            memory: 20
```

### Smart Scheduling for Cost Efficiency

```yaml
# cost-aware-scheduling.yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: cost-optimized
value: 500
globalDefault: false
description: "Cost-optimized workloads for spot instances"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: cost-sensitive
value: 300
globalDefault: false
description: "Cost-sensitive batch workloads"

---
# Spot instance deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-processing
  namespace: production
  labels:
    cost-optimization: "spot-preferred"
spec:
  replicas: 10
  selector:
    matchLabels:
      app: batch-processing
  template:
    metadata:
      labels:
        app: batch-processing
        cost-tier: "spot"
    spec:
      priorityClassName: cost-optimized
      
      # Prefer spot instances
      nodeSelector:
        karpenter.sh/capacity-type: spot
      
      # Tolerate spot instance interruptions
      tolerations:
      - key: spot
        operator: Equal
        value: "true"
        effect: NoSchedule
      - key: karpenter.sh/capacity-type
        operator: Equal
        value: spot
        effect: NoSchedule
      
      # Graceful handling of spot interruptions
      terminationGracePeriodSeconds: 30
      
      containers:
      - name: processor
        image: company/batch-processor:v2.1.0
        env:
        - name: SPOT_INSTANCE
          value: "true"
        - name: CHECKPOINT_INTERVAL
          value: "30s"  # Frequent checkpointing for interruptions
        - name: GRACEFUL_SHUTDOWN_TIMEOUT
          value: "25s"
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 1000m
            memory: 2Gi
        # Health checks for faster recovery
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 3

---
# Karpenter NodePool for cost optimization
apiVersion: karpenter.sh/v1beta1
kind: NodePool
metadata:
  name: spot-optimized
spec:
  # Template for cost-optimized nodes
  template:
    metadata:
      labels:
        cost-tier: spot
      annotations:
        node.kubernetes.io/cost-optimization: "enabled"
    spec:
      # Spot instances only
      requirements:
      - key: karpenter.sh/capacity-type
        operator: In
        values: ["spot"]
      - key: node.kubernetes.io/instance-type
        operator: In
        values: 
        - m5.large
        - m5.xlarge
        - m5.2xlarge
        - c5.large
        - c5.xlarge
      - key: kubernetes.io/arch
        operator: In
        values: ["amd64"]
      
      # Cost optimization settings
      nodeClassRef:
        apiVersion: karpenter.k8s.aws/v1beta1
        kind: EC2NodeClass
        name: spot-optimized
      
      # Aggressive scaling for cost savings
      expireAfter: 30m
      
  # Limit to control costs
  limits:
    cpu: 1000
    memory: 1000Gi
  
  # Disruption settings for spot instances
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s
    expireAfter: 5m

---
apiVersion: karpenter.k8s.aws/v1beta1
kind: EC2NodeClass
metadata:
  name: spot-optimized
spec:
  # Optimized AMI
  amiFamily: AL2
  
  # Instance profile for spot instances
  instanceProfile: KarpenterNodeInstanceProfile-spot
  
  # Security groups
  securityGroupSelectorTerms:
  - tags:
      karpenter.sh/discovery: "spot-cluster"
  
  # Subnet selection for cost optimization
  subnetSelectorTerms:
  - tags:
      karpenter.sh/discovery: "spot-cluster"
      cost-tier: "optimized"
  
  # User data for faster boot
  userData: |
    #!/bin/bash
    /etc/eks/bootstrap.sh spot-cluster
    
    # Cost monitoring agent
    wget -O /opt/cost-agent https://releases.company.com/cost-agent
    chmod +x /opt/cost-agent
    /opt/cost-agent --cluster=spot-cluster --mode=spot &
```

## 💾 Storage Cost Optimization

### Intelligent Storage Tiering

```yaml
# storage-cost-optimization.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: cost-optimized-gp3
  annotations:
    cost.kubernetes.io/monthly-gb: "0.10"
    cost.kubernetes.io/iops-monthly: "0.05"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Delete

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: archive-storage
  annotations:
    cost.kubernetes.io/monthly-gb: "0.004"  # IA storage pricing
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-archive-system
  directoryPerms: "700"
  performanceMode: generalPurpose
  throughputMode: bursting
  # Lifecycle policy for cost optimization
  transitionToIA: "30"
  transitionToPrimaryStorageClass: "1"
mountOptions:
- tls
- iam

---
# Automated storage lifecycle management
apiVersion: batch/v1
kind: CronJob
metadata:
  name: storage-lifecycle-manager
  namespace: cost-monitoring
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: storage-manager
          containers:
          - name: lifecycle-manager
            image: custom/storage-lifecycle:v1.0.0
            command:
            - /bin/sh
            - -c
            - |
              # Analyze storage usage and costs
              python3 /scripts/analyze_storage.py
              
              # Move cold data to cheaper storage
              python3 /scripts/tier_storage.py
              
              # Clean up unused PVCs
              python3 /scripts/cleanup_storage.py
            env:
            - name: PROMETHEUS_URL
              value: "http://prometheus.monitoring.svc.cluster.local:9090"
            - name: COLD_DATA_THRESHOLD_DAYS
              value: "30"
            - name: UNUSED_PVC_THRESHOLD_DAYS
              value: "7"
            - name: DRY_RUN
              value: "false"
            resources:
              requests:
                cpu: 100m
                memory: 256Mi
              limits:
                cpu: 200m
                memory: 512Mi
            volumeMounts:
            - name: scripts
              mountPath: /scripts
          volumes:
          - name: scripts
            configMap:
              name: storage-scripts
              defaultMode: 0755
          restartPolicy: OnFailure

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: storage-scripts
  namespace: cost-monitoring
data:
  analyze_storage.py: |
    #!/usr/bin/env python3
    import requests
    import json
    from datetime import datetime, timedelta
    
    def analyze_storage_costs():
        prometheus_url = os.environ.get('PROMETHEUS_URL')
        
        # Query storage usage metrics
        queries = {
            'unused_pvcs': 'kube_persistentvolumeclaim_status_phase{phase="Bound"} unless on(persistentvolumeclaim) kube_pod_spec_volumes_persistentvolumeclaim_readonly',
            'storage_costs': 'pvc_cost_per_hour * 24 * 30',
            'access_patterns': 'rate(prometheus_tsdb_symbol_table_size_bytes[7d])'
        }
        
        results = {}
        for name, query in queries.items():
            response = requests.get(f"{prometheus_url}/api/v1/query", 
                                  params={'query': query})
            results[name] = response.json()
        
        # Generate recommendations
        recommendations = generate_recommendations(results)
        
        # Save to ConfigMap for other tools
        save_recommendations(recommendations)
    
    def generate_recommendations(metrics):
        recommendations = []
        
        # Check for unused PVCs
        for pvc in metrics['unused_pvcs']['data']['result']:
            pvc_name = pvc['metric']['persistentvolumeclaim']
            namespace = pvc['metric']['namespace']
            recommendations.append({
                'type': 'unused_storage',
                'resource': f"{namespace}/{pvc_name}",
                'action': 'consider_deletion',
                'potential_savings': 'calculate_pvc_cost(pvc_name, namespace)'
            })
        
        return recommendations
    
    if __name__ == "__main__":
        analyze_storage_costs()

  tier_storage.py: |
    #!/usr/bin/env python3
    import kubernetes
    from datetime import datetime, timedelta
    
    def tier_cold_storage():
        # Load Kubernetes config
        kubernetes.config.load_incluster_config()
        v1 = kubernetes.client.CoreV1Api()
        
        # Find cold data candidates
        cold_threshold = datetime.now() - timedelta(days=30)
        
        # Query for PVCs with low access patterns
        pvcs = v1.list_persistent_volume_claim_for_all_namespaces()
        
        for pvc in pvcs.items:
            if should_tier_to_cold_storage(pvc):
                tier_to_cold_storage(pvc)
    
    def should_tier_to_cold_storage(pvc):
        # Check access patterns, cost thresholds, etc.
        return True  # Simplified logic
    
    def tier_to_cold_storage(pvc):
        print(f"Tiering {pvc.metadata.name} to cold storage")
        # Implementation for storage tiering
    
    if __name__ == "__main__":
        tier_cold_storage()

  cleanup_storage.py: |
    #!/usr/bin/env python3
    import kubernetes
    from datetime import datetime, timedelta
    
    def cleanup_unused_storage():
        kubernetes.config.load_incluster_config()
        v1 = kubernetes.client.CoreV1Api()
        
        # Find PVCs unused for threshold period
        threshold_days = int(os.environ.get('UNUSED_PVC_THRESHOLD_DAYS', '7'))
        threshold_date = datetime.now() - timedelta(days=threshold_days)
        
        unused_pvcs = find_unused_pvcs(v1, threshold_date)
        
        for pvc in unused_pvcs:
            if not os.environ.get('DRY_RUN', 'true').lower() == 'true':
                delete_unused_pvc(v1, pvc)
            else:
                print(f"Would delete unused PVC: {pvc['namespace']}/{pvc['name']}")
    
    def find_unused_pvcs(v1, threshold_date):
        # Logic to find unused PVCs
        return []
    
    def delete_unused_pvc(v1, pvc):
        # Safe deletion with backup
        print(f"Deleting unused PVC: {pvc['namespace']}/{pvc['name']}")
    
    if __name__ == "__main__":
        cleanup_unused_storage()
```

## 🤖 Automated Cost Governance

### Policy-Driven Cost Controls

```yaml
# cost-governance.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: cost-governance
  annotations:
    policies.kyverno.io/title: Cost Governance
    policies.kyverno.io/category: Cost Management
    policies.kyverno.io/description: >-
      Enforce cost controls and governance policies
spec:
  validationFailureAction: enforce
  background: true
  rules:
  
  # Require resource requests and limits
  - name: require-resource-limits
    match:
      any:
      - resources:
          kinds:
          - Pod
        clusterRoles:
        - "cluster-admin"
    validate:
      message: "Resource requests and limits are required for cost tracking"
      pattern:
        spec:
          containers:
          - name: "*"
            resources:
              requests:
                memory: "?*"
                cpu: "?*"
              limits:
                memory: "?*"
                cpu: "?*"
  
  # Prevent expensive instance types in development
  - name: restrict-expensive-nodes-dev
    match:
      any:
      - resources:
          kinds:
          - Pod
          namespaces:
          - development
          - staging
    validate:
      message: "Expensive instance types not allowed in dev/staging"
      deny:
        conditions:
          any:
          - key: "{{ request.object.spec.nodeSelector.\"node.kubernetes.io/instance-type\" || '' }}"
            operator: AnyIn
            value: 
            - m5.4xlarge
            - m5.8xlarge
            - m5.12xlarge
            - m5.16xlarge
            - m5.24xlarge
  
  # Require cost center labels
  - name: require-cost-center-labels
    match:
      any:
      - resources:
          kinds:
          - Namespace
    validate:
      message: "Cost center labels are required for chargeback"
      pattern:
        metadata:
          labels:
            cost-center: "?*"
            budget-owner: "?*"
            environment: "?*"
  
  # Limit expensive storage classes
  - name: restrict-premium-storage
    match:
      any:
      - resources:
          kinds:
          - PersistentVolumeClaim
    validate:
      message: "Premium storage requires approval via annotation"
      anyPattern:
      - spec:
          storageClassName: "!premium-ssd"
      - metadata:
          annotations:
            cost.approval/premium-storage: "approved"
            cost.approval/approver: "?*"

---
# Admission controller for cost validation
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionWebhook
metadata:
  name: cost-validator
webhooks:
- name: cost.validator.company.com
  clientConfig:
    service:
      name: cost-validator-service
      namespace: cost-monitoring
      path: "/validate"
  rules:
  - operations: ["CREATE", "UPDATE"]
    apiGroups: [""]
    apiVersions: ["v1"]
    resources: ["pods", "persistentvolumeclaims"]
  - operations: ["CREATE", "UPDATE"]
    apiGroups: ["apps"]
    apiVersions: ["v1"]
    resources: ["deployments", "statefulsets"]
  admissionReviewVersions: ["v1", "v1beta1"]
  sideEffects: None
  failurePolicy: Fail

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cost-validator
  namespace: cost-monitoring
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cost-validator
  template:
    metadata:
      labels:
        app: cost-validator
    spec:
      containers:
      - name: validator
        image: custom/cost-validator:v1.0.0
        ports:
        - containerPort: 8443
        env:
        - name: TLS_CERT_FILE
          value: "/etc/certs/tls.crt"
        - name: TLS_PRIVATE_KEY_FILE
          value: "/etc/certs/tls.key"
        - name: COST_BUDGET_CONFIG
          value: "/config/budgets.yaml"
        - name: MAX_MONTHLY_COST_PER_POD
          value: "100"  # $100/month per pod
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 200m
            memory: 512Mi
        volumeMounts:
        - name: certs
          mountPath: /etc/certs
          readOnly: true
        - name: config
          mountPath: /config
          readOnly: true
      volumes:
      - name: certs
        secret:
          secretName: cost-validator-certs
      - name: config
        configMap:
          name: cost-budgets

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-budgets
  namespace: cost-monitoring
data:
  budgets.yaml: |
    budgets:
      development:
        monthly_limit: 5000  # $5,000/month
        alert_threshold: 80  # Alert at 80%
        enforce_limit: false
        
      staging:
        monthly_limit: 2000  # $2,000/month
        alert_threshold: 75
        enforce_limit: true
        
      production:
        monthly_limit: 50000  # $50,000/month
        alert_threshold: 85
        enforce_limit: false  # Don't block production
        
    instance_type_costs:
      m5.large: 0.096    # $/hour
      m5.xlarge: 0.192
      m5.2xlarge: 0.384
      m5.4xlarge: 0.768
      
    storage_costs:
      gp3: 0.08          # $/GB/month
      io1: 0.125
      efs: 0.30
```

## 🌱 Green Computing and Carbon-Aware Scheduling

### Carbon-Efficient Workload Scheduling

```yaml
# carbon-aware-scheduling.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: carbon-intensity-config
  namespace: kube-system
data:
  carbon-config.yaml: |
    carbonAware:
      enabled: true
      provider: "electricitymap"  # or "watttime"
      regions:
        us-west-2:
          intensity_threshold: 400  # gCO2eq/kWh
          preferred_hours: ["02:00-06:00", "14:00-18:00"]
        us-east-1:
          intensity_threshold: 500
          preferred_hours: ["01:00-05:00", "13:00-17:00"]
        eu-west-1:
          intensity_threshold: 300
          preferred_hours: ["03:00-07:00", "15:00-19:00"]
      
      scheduling:
        delay_threshold: 300  # 5 minutes max delay
        carbon_weight: 0.3    # 30% weight in scheduling decisions
        performance_weight: 0.7  # 70% weight for performance

---
# Carbon-aware scheduler configuration
apiVersion: kubescheduler.config.k8s.io/v1beta3
kind: KubeSchedulerConfiguration
metadata:
  name: carbon-aware-scheduler
profiles:
- schedulerName: carbon-aware-scheduler
  plugins:
    score:
      enabled:
      - name: CarbonAwareScheduling
      - name: NodeResourcesFit
      - name: NodeAffinity
  pluginConfig:
  - name: CarbonAwareScheduling
    args:
      carbonIntensityWeight: 30
      renewableEnergyWeight: 40
      timeOfDayWeight: 20
      urgencyWeight: 10

---
# Carbon-aware workload
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-ml-training
  namespace: ml-workloads
  annotations:
    scheduler.alpha.kubernetes.io/carbon-aware: "true"
    scheduler.alpha.kubernetes.io/carbon-intensity-threshold: "400"
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ml-training
  template:
    metadata:
      labels:
        app: ml-training
        workload-type: batch
        carbon-scheduling: preferred
    spec:
      schedulerName: carbon-aware-scheduler
      priorityClassName: carbon-optimized
      
      # Prefer regions with lower carbon intensity
      affinity:
        nodeAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 80
            preference:
              matchExpressions:
              - key: carbon.intensity/region
                operator: In
                values: ["low", "renewable"]
          - weight: 60
            preference:
              matchExpressions:
              - key: energy.source/renewable
                operator: In
                values: ["solar", "wind", "hydro"]
      
      containers:
      - name: ml-trainer
        image: company/ml-trainer:carbon-optimized
        env:
        - name: CARBON_AWARE_MODE
          value: "true"
        - name: TRAINING_BATCH_SIZE
          value: "adaptive"  # Adapt based on available green energy
        - name: CHECKPOINT_FREQUENCY
          value: "high"     # More frequent checkpoints for interruptions
        resources:
          requests:
            cpu: 4
            memory: 8Gi
            nvidia.com/gpu: 1
          limits:
            cpu: 8
            memory: 16Gi
            nvidia.com/gpu: 1

---
# Carbon intensity monitoring
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: carbon-intensity-exporter
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: carbon-intensity-exporter
  template:
    metadata:
      labels:
        app: carbon-intensity-exporter
    spec:
      hostNetwork: true
      containers:
      - name: exporter
        image: custom/carbon-intensity-exporter:v1.0.0
        ports:
        - containerPort: 9090
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: REGION
          valueFrom:
            fieldRef:
              fieldPath: metadata.labels['topology.kubernetes.io/region']
        - name: ELECTRICITYMAP_API_TOKEN
          valueFrom:
            secretKeyRef:
              name: carbon-api-credentials
              key: electricitymap-token
        - name: METRIC_INTERVAL
          value: "60s"
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 100m
            memory: 128Mi
```

## 💼 Enterprise Cost Management

### Comprehensive Chargeback System

```yaml
# enterprise-chargeback.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: chargeback-system
  labels:
    cost-center: "platform"
    purpose: "cost-management"

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chargeback-controller
  namespace: chargeback-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chargeback-controller
  template:
    metadata:
      labels:
        app: chargeback-controller
    spec:
      serviceAccountName: chargeback-controller
      containers:
      - name: controller
        image: custom/chargeback-controller:v2.0.0
        env:
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: BILLING_PERIOD
          value: "monthly"
        - name: CURRENCY
          value: "USD"
        - name: CHARGEBACK_MODEL
          value: "actual"  # or "allocated"
        - name: REPORTS_STORAGE
          value: "s3://company-chargeback-reports"
        resources:
          requests:
            cpu: 200m
            memory: 512Mi
          limits:
            cpu: 500m
            memory: 1Gi
        volumeMounts:
        - name: cost-allocation-rules
          mountPath: /etc/chargeback
      volumes:
      - name: cost-allocation-rules
        configMap:
          name: chargeback-rules

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: chargeback-rules
  namespace: chargeback-system
data:
  allocation-rules.yaml: |
    allocation:
      # Direct allocation for dedicated resources
      direct:
        rules:
        - selector:
            namespace: "prod-web"
          cost_center: "product-team"
          allocation_method: "100%"
        - selector:
            namespace: "prod-api"
          cost_center: "backend-team"
          allocation_method: "100%"
      
      # Shared resource allocation
      shared:
        rules:
        - resource_type: "control-plane"
          allocation_method: "proportional"
          basis: "cpu_requests"
        - resource_type: "monitoring"
          allocation_method: "equal"
          cost_centers: ["all"]
        - resource_type: "networking"
          allocation_method: "proportional"
          basis: "network_traffic"
      
      # Cost center mapping
      cost_centers:
        product-team:
          budget: 25000  # Monthly budget
          contact: "product@company.com"
          cost_code: "CC-PROD-001"
        backend-team:
          budget: 15000
          contact: "backend@company.com"
          cost_code: "CC-BACK-001"
        platform-team:
          budget: 10000
          contact: "platform@company.com"
          cost_code: "CC-PLAT-001"

---
# Automated billing reports
apiVersion: batch/v1
kind: CronJob
metadata:
  name: monthly-billing-report
  namespace: chargeback-system
spec:
  schedule: "0 9 1 * *"  # 9 AM on 1st of each month
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: billing-reporter
          containers:
          - name: report-generator
            image: custom/billing-reporter:v1.0.0
            command:
            - /bin/sh
            - -c
            - |
              # Generate monthly billing report
              python3 /scripts/generate_billing_report.py --month=$(date -d "last month" +%Y-%m)
              
              # Send to stakeholders
              python3 /scripts/send_billing_notifications.py
              
              # Update budget tracking
              python3 /scripts/update_budget_tracking.py
            env:
            - name: PROMETHEUS_URL
              value: "http://prometheus.monitoring.svc.cluster.local:9090"
            - name: REPORT_RECIPIENTS
              value: "finance@company.com,managers@company.com"
            - name: S3_BUCKET
              value: "company-billing-reports"
            resources:
              requests:
                cpu: 200m
                memory: 512Mi
              limits:
                cpu: 500m
                memory: 1Gi
          restartPolicy: OnFailure

---
# Real-time cost dashboard
apiVersion: v1
kind: Service
metadata:
  name: cost-dashboard
  namespace: chargeback-system
spec:
  selector:
    app: cost-dashboard
  ports:
  - port: 80
    targetPort: 3000

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cost-dashboard
  namespace: chargeback-system
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cost-dashboard
  template:
    metadata:
      labels:
        app: cost-dashboard
    spec:
      containers:
      - name: dashboard
        image: custom/cost-dashboard:v1.0.0
        ports:
        - containerPort: 3000
        env:
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: CHARGEBACK_API_URL
          value: "http://chargeback-controller:8080"
        - name: UPDATE_INTERVAL
          value: "5m"
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 300m
            memory: 512Mi
```

## 📊 Advanced Cost Analytics

### Machine Learning-Based Cost Prediction

```yaml
# cost-prediction.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cost-prediction-service
  namespace: cost-monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cost-prediction
  template:
    metadata:
      labels:
        app: cost-prediction
    spec:
      containers:
      - name: predictor
        image: custom/cost-predictor:v1.0.0
        ports:
        - containerPort: 8080
        env:
        - name: MODEL_PATH
          value: "/models/cost-prediction-model.pkl"
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: PREDICTION_HORIZON
          value: "30d"  # 30-day forecast
        - name: UPDATE_FREQUENCY
          value: "1h"
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 1
            memory: 2Gi
        volumeMounts:
        - name: models
          mountPath: /models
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
          initialDelaySeconds: 10
          periodSeconds: 5
      volumes:
      - name: models
        persistentVolumeClaim:
          claimName: ml-models-pvc

---
# Anomaly detection for cost spikes
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cost-anomaly-detector
  namespace: cost-monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cost-anomaly-detector
  template:
    metadata:
      labels:
        app: cost-anomaly-detector
    spec:
      containers:
      - name: detector
        image: custom/cost-anomaly-detector:v1.0.0
        env:
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: SENSITIVITY_THRESHOLD
          value: "2.5"  # Standard deviations
        - name: LOOKBACK_WINDOW
          value: "7d"
        - name: ALERT_WEBHOOK
          value: "http://alertmanager.monitoring.svc.cluster.local:9093/api/v1/alerts"
        resources:
          requests:
            cpu: 200m
            memory: 512Mi
          limits:
            cpu: 400m
            memory: 1Gi

---
# Cost optimization recommendations
apiVersion: batch/v1
kind: CronJob
metadata:
  name: cost-optimization-recommendations
  namespace: cost-monitoring
spec:
  schedule: "0 8 * * 1"  # Weekly on Monday at 8 AM
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: optimizer
            image: custom/cost-optimizer:v1.0.0
            command:
            - /bin/sh
            - -c
            - |
              # Analyze resource utilization
              python3 /scripts/analyze_utilization.py
              
              # Generate right-sizing recommendations
              python3 /scripts/generate_rightsizing_recommendations.py
              
              # Identify unused resources
              python3 /scripts/find_unused_resources.py
              
              # Generate report
              python3 /scripts/create_optimization_report.py
            env:
            - name: PROMETHEUS_URL
              value: "http://prometheus.monitoring.svc.cluster.local:9090"
            - name: ANALYSIS_PERIOD
              value: "7d"
            - name: MIN_SAVINGS_THRESHOLD
              value: "50"  # Minimum $50/month savings to recommend
            resources:
              requests:
                cpu: 300m
                memory: 512Mi
              limits:
                cpu: 600m
                memory: 1Gi
          restartPolicy: OnFailure
```

## 📝 Next Steps

Continue your Kubernetes mastery with:

- [Disaster Recovery](./17-disaster-recovery.md) - Enterprise backup and recovery strategies
- [Performance Optimization](./18-performance-optimization.md) - Advanced performance tuning techniques

---

**💡 Key Takeaway**: Cost optimization is an ongoing practice that requires continuous monitoring, analysis, and adjustment. Implement FinOps principles with automated governance to achieve sustainable cost efficiency while maintaining performance and reliability.