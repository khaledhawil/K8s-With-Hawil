# Disaster Recovery

## 🎯 Learning Objectives

By the end of this module, you will:

- Design and implement comprehensive backup and recovery strategies
- Master cross-region and multi-cloud disaster recovery architectures
- Configure automated backup scheduling and retention policies
- Implement point-in-time recovery and rollback mechanisms
- Build resilient data replication and synchronization systems
- Create business continuity plans with defined RTO and RPO targets
- Establish disaster recovery testing and validation procedures
- Design chaos engineering practices for disaster preparedness
- Implement automated failover and failback mechanisms
- Master enterprise-grade compliance and audit requirements for DR

## 🛡️ Disaster Recovery Fundamentals

### Recovery Time and Point Objectives

```yaml
# dr-objectives.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: dr-objectives
  namespace: disaster-recovery
data:
  objectives.yaml: |
    # Recovery Time Objective (RTO) and Recovery Point Objective (RPO) definitions
    service_tiers:
      tier_1_critical:
        description: "Mission-critical services"
        rto: "15m"      # 15 minutes maximum downtime
        rpo: "5m"       # 5 minutes maximum data loss
        backup_frequency: "continuous"
        replication: "synchronous"
        priority: 1
        services:
        - payment-processing
        - user-authentication
        - core-database
        
      tier_2_important:
        description: "Important business services"
        rto: "1h"       # 1 hour maximum downtime
        rpo: "15m"      # 15 minutes maximum data loss
        backup_frequency: "5m"
        replication: "asynchronous"
        priority: 2
        services:
        - order-management
        - inventory-system
        - notification-service
        
      tier_3_standard:
        description: "Standard business services"
        rto: "4h"       # 4 hours maximum downtime
        rpo: "1h"       # 1 hour maximum data loss
        backup_frequency: "hourly"
        replication: "asynchronous"
        priority: 3
        services:
        - reporting-system
        - analytics-platform
        - internal-tools
        
      tier_4_development:
        description: "Development and testing"
        rto: "24h"      # 24 hours maximum downtime
        rpo: "24h"      # 24 hours maximum data loss
        backup_frequency: "daily"
        replication: "none"
        priority: 4
        services:
        - dev-environments
        - staging-systems
        - test-data

---
# DR service classification
apiVersion: v1
kind: ConfigMap
metadata:
  name: service-classification
  namespace: disaster-recovery
data:
  classification.yaml: |
    namespaces:
      production:
        tier: "tier_1_critical"
        backup_schedule: "*/5 * * * *"
        replication_targets: ["us-west-2", "eu-west-1"]
        monitoring_interval: "30s"
        
      payment-system:
        tier: "tier_1_critical"
        backup_schedule: "*/1 * * * *"
        replication_targets: ["us-west-2", "eu-west-1", "ap-southeast-1"]
        monitoring_interval: "10s"
        
      analytics:
        tier: "tier_3_standard"
        backup_schedule: "0 */1 * * *"
        replication_targets: ["us-west-2"]
        monitoring_interval: "5m"
```

## 🔄 Comprehensive Backup Strategy

### Velero-Based Backup System

```yaml
# velero-backup-system.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: velero-system
  labels:
    pod-security.kubernetes.io/enforce: privileged

---
# Velero installation with Helm
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: velero
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://vmware-tanzu.github.io/helm-charts
    chart: velero
    targetRevision: 5.1.4
    helm:
      parameters:
      - name: configuration.backupStorageLocation[0].name
        value: default
      - name: configuration.backupStorageLocation[0].provider
        value: aws
      - name: configuration.backupStorageLocation[0].bucket
        value: company-velero-backups
      - name: configuration.backupStorageLocation[0].config.region
        value: us-west-2
      - name: configuration.backupStorageLocation[0].config.s3ForcePathStyle
        value: "false"
      
      - name: configuration.volumeSnapshotLocation[0].name
        value: default
      - name: configuration.volumeSnapshotLocation[0].provider
        value: aws
      - name: configuration.volumeSnapshotLocation[0].config.region
        value: us-west-2
      
      # Multi-cloud backup locations
      - name: configuration.backupStorageLocation[1].name
        value: azure-backup
      - name: configuration.backupStorageLocation[1].provider
        value: azure
      - name: configuration.backupStorageLocation[1].bucket
        value: company-velero-backups-azure
      - name: configuration.backupStorageLocation[1].config.resourceGroup
        value: backup-resources
      - name: configuration.backupStorageLocation[1].config.storageAccount
        value: companyvelerostg
      
      - name: configuration.backupStorageLocation[2].name
        value: gcp-backup
      - name: configuration.backupStorageLocation[2].provider
        value: gcp
      - name: configuration.backupStorageLocation[2].bucket
        value: company-velero-backups-gcp
      - name: configuration.backupStorageLocation[2].config.project
        value: company-backup-project
      
      # Service account configuration
      - name: serviceAccount.server.create
        value: "false"
      - name: serviceAccount.server.name
        value: velero-server
      
      # Resource limits
      - name: resources.requests.cpu
        value: 500m
      - name: resources.requests.memory
        value: 128Mi
      - name: resources.limits.cpu
        value: 1000m
      - name: resources.limits.memory
        value: 512Mi
      
      # Plugin configuration
      - name: initContainers[0].name
        value: velero-plugin-for-aws
      - name: initContainers[0].image
        value: velero/velero-plugin-for-aws:v1.8.0
      - name: initContainers[0].volumeMounts[0].mountPath
        value: /target
      - name: initContainers[0].volumeMounts[0].name
        value: plugins
      
  destination:
    server: https://kubernetes.default.svc
    namespace: velero-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true

---
# Backup schedules for different tiers
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: critical-services-backup
  namespace: velero-system
spec:
  schedule: "*/5 * * * *"  # Every 5 minutes
  template:
    includedNamespaces:
    - production
    - payment-system
    - user-management
    excludedResources:
    - events
    - events.events.k8s.io
    snapshotVolumes: true
    ttl: 168h  # 7 days retention
    storageLocation: default
    volumeSnapshotLocations:
    - default
    hooks:
      resources:
      - name: database-backup-hook
        includedNamespaces:
        - production
        labelSelector:
          matchLabels:
            app: postgres
        pre:
        - exec:
            container: postgres
            command:
            - /bin/bash
            - -c
            - "pg_dump -U $POSTGRES_USER $POSTGRES_DB > /tmp/backup.sql"
            onError: Fail
        post:
        - exec:
            container: postgres
            command:
            - /bin/bash
            - -c
            - "rm -f /tmp/backup.sql"

---
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: standard-services-backup
  namespace: velero-system
spec:
  schedule: "0 */1 * * *"  # Every hour
  template:
    includedNamespaces:
    - analytics
    - reporting
    - internal-tools
    excludedResources:
    - events
    - events.events.k8s.io
    - pods
    snapshotVolumes: true
    ttl: 720h  # 30 days retention
    storageLocation: default

---
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: full-cluster-backup
  namespace: velero-system
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  template:
    includeClusterResources: true
    excludedResources:
    - events
    - events.events.k8s.io
    snapshotVolumes: true
    ttl: 2160h  # 90 days retention
    storageLocation: default
    
---
# Cross-region backup replication
apiVersion: velero.io/v1
kind: Schedule
metadata:
  name: cross-region-backup
  namespace: velero-system
spec:
  schedule: "0 */6 * * *"  # Every 6 hours
  template:
    includedNamespaces:
    - production
    - payment-system
    snapshotVolumes: true
    ttl: 2160h  # 90 days retention
    storageLocation: azure-backup  # Replicate to different cloud
    hooks:
      resources:
      - name: pre-backup-notification
        includedNamespaces:
        - production
        pre:
        - exec:
            container: monitoring-agent
            command:
            - /bin/sh
            - -c
            - 'curl -X POST "$SLACK_WEBHOOK" -d "{\"text\":\"Cross-region backup starting for production\"}"'
```

### Advanced Backup Validation

```yaml
# backup-validation.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup-validation
  namespace: velero-system
spec:
  schedule: "0 4 * * *"  # Daily at 4 AM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: backup-validator
          containers:
          - name: validator
            image: custom/backup-validator:v1.0.0
            command:
            - /bin/bash
            - -c
            - |
              #!/bin/bash
              set -e
              
              echo "Starting backup validation..."
              
              # Get latest backups
              LATEST_CRITICAL=$(velero backup get --selector="tier=critical" -o json | jq -r '.items[0].metadata.name')
              LATEST_STANDARD=$(velero backup get --selector="tier=standard" -o json | jq -r '.items[0].metadata.name')
              
              # Validate backup completeness
              validate_backup() {
                local backup_name=$1
                local expected_namespaces=$2
                
                echo "Validating backup: $backup_name"
                
                # Check backup status
                STATUS=$(velero backup describe $backup_name --details | grep "Phase:" | awk '{print $2}')
                if [ "$STATUS" != "Completed" ]; then
                  echo "ERROR: Backup $backup_name failed with status: $STATUS"
                  return 1
                fi
                
                # Check namespace coverage
                for ns in $expected_namespaces; do
                  if ! velero backup describe $backup_name --details | grep -q "Namespace: $ns"; then
                    echo "ERROR: Namespace $ns missing from backup $backup_name"
                    return 1
                  fi
                done
                
                # Test restore capability (dry run)
                velero restore create test-restore-$backup_name \
                  --from-backup $backup_name \
                  --namespace-mappings production:test-restore-prod \
                  --dry-run=client
                
                echo "Backup $backup_name validation passed"
                return 0
              }
              
              # Validate critical backups
              validate_backup "$LATEST_CRITICAL" "production payment-system"
              
              # Validate standard backups
              validate_backup "$LATEST_STANDARD" "analytics reporting"
              
              # Test cross-region backup accessibility
              echo "Testing cross-region backup access..."
              aws s3 ls s3://company-velero-backups-replica/ --region eu-west-1
              
              # Send validation report
              curl -X POST "$SLACK_WEBHOOK" \
                -H 'Content-type: application/json' \
                -d "{\"text\":\"✅ Backup validation completed successfully at $(date)\"}"
              
              echo "Backup validation completed successfully"
            env:
            - name: SLACK_WEBHOOK
              valueFrom:
                secretKeyRef:
                  name: notification-secrets
                  key: slack-webhook
            - name: AWS_ACCESS_KEY_ID
              valueFrom:
                secretKeyRef:
                  name: velero-credentials
                  key: access-key-id
            - name: AWS_SECRET_ACCESS_KEY
              valueFrom:
                secretKeyRef:
                  name: velero-credentials
                  key: secret-access-key
            resources:
              requests:
                cpu: 200m
                memory: 256Mi
              limits:
                cpu: 500m
                memory: 512Mi
          restartPolicy: OnFailure

---
# Backup monitoring and alerting
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: backup-monitoring
  namespace: velero-system
spec:
  groups:
  - name: backup-alerts
    rules:
    - alert: BackupFailed
      expr: increase(velero_backup_failure_total[1h]) > 0
      for: 5m
      labels:
        severity: critical
        component: backup
      annotations:
        summary: "Velero backup has failed"
        description: "Backup {{ $labels.schedule }} has failed. Check backup logs immediately."
        runbook_url: "https://runbooks.company.com/backup-failure"
    
    - alert: BackupMissing
      expr: time() - velero_backup_last_successful_timestamp > 7200  # 2 hours
      for: 15m
      labels:
        severity: warning
        component: backup
      annotations:
        summary: "No recent successful backup"
        description: "No successful backup in the last 2 hours for schedule {{ $labels.schedule }}"
    
    - alert: BackupStorageFull
      expr: velero_backup_storage_usage_percent > 85
      for: 10m
      labels:
        severity: warning
        component: backup
      annotations:
        summary: "Backup storage nearly full"
        description: "Backup storage is {{ $value }}% full. Consider increasing retention or storage capacity."
    
    - alert: RestoreTimeHigh
      expr: velero_restore_duration_seconds > 3600  # 1 hour
      for: 5m
      labels:
        severity: warning
        component: backup
      annotations:
        summary: "Backup restore taking too long"
        description: "Restore {{ $labels.restore }} has been running for {{ $value }} seconds"
```

## 🌐 Multi-Region and Cross-Cloud DR

### Cross-Region Database Replication

```yaml
# cross-region-replication.yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-primary
  namespace: production
spec:
  instances: 3
  
  # Primary cluster in us-west-2
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/region
            operator: In
            values: ["us-west-2"]
  
  postgresql:
    parameters:
      # Replication configuration
      wal_level: logical
      max_replication_slots: "10"
      max_wal_senders: "10"
      archive_mode: "on"
      archive_command: "aws s3 cp %p s3://company-postgres-wal/primary/%f"
      
      # Performance tuning for replication
      synchronous_commit: "remote_apply"
      synchronous_standby_names: "replica1,replica2"
      
  # Backup configuration
  backup:
    retentionPolicy: "30d"
    barmanObjectStore:
      destinationPath: "s3://company-postgres-backups/primary"
      s3Credentials:
        accessKeyId:
          name: postgres-backup-credentials
          key: ACCESS_KEY_ID
        secretAccessKey:
          name: postgres-backup-credentials
          key: SECRET_ACCESS_KEY
      wal:
        retention: "7d"
        maxParallel: 2
      data:
        jobs: 2
  
  # Monitoring
  monitoring:
    enabled: true
    enablePodMonitor: true

---
# Cross-region replica cluster
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-replica
  namespace: production-dr
spec:
  instances: 2
  
  # Replica cluster in eu-west-1
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: topology.kubernetes.io/region
            operator: In
            values: ["eu-west-1"]
  
  # Bootstrap from primary cluster
  bootstrap:
    recovery:
      source: postgres-primary
      database: app
      owner: app
      secret:
        name: postgres-app-credentials
  
  # External cluster configuration
  externalClusters:
  - name: postgres-primary
    connectionParameters:
      host: postgres-primary-rw.production.svc.cluster.local
      user: postgres
      dbname: postgres
      sslmode: require
    password:
      name: postgres-credentials
      key: password
    
  postgresql:
    parameters:
      # Read-only replica configuration
      hot_standby: "on"
      max_standby_streaming_delay: "30s"
      max_standby_archive_delay: "60s"

---
# Application with cross-region awareness
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-with-dr
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: app-with-dr
  template:
    metadata:
      labels:
        app: app-with-dr
    spec:
      containers:
      - name: app
        image: company/app:v1.0.0
        env:
        - name: DATABASE_PRIMARY_URL
          valueFrom:
            secretKeyRef:
              name: postgres-primary-connection
              key: uri
        - name: DATABASE_REPLICA_URL
          valueFrom:
            secretKeyRef:
              name: postgres-replica-connection
              key: uri
        - name: DR_MODE
          value: "active-passive"
        - name: HEALTH_CHECK_INTERVAL
          value: "30s"
        - name: FAILOVER_THRESHOLD
          value: "3"  # Failover after 3 failed health checks
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi

---
# Cross-region service mesh configuration
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: postgres-primary-dr
  namespace: production
spec:
  host: postgres-primary-rw.production.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 50
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 2
    outlierDetection:
      consecutiveErrors: 3
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
    # Circuit breaker for DR scenarios
    circuitBreaker:
      simpleCb:
        maxConnections: 100
        http1MaxPendingRequests: 50
        http1MaxRequests: 200
        maxRetries: 3

---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: database-failover
  namespace: production
spec:
  hosts:
  - postgres-service
  http:
  - match:
    - headers:
        x-database-mode:
          exact: "read-only"
    route:
    - destination:
        host: postgres-replica-ro.production-dr.svc.cluster.local
      weight: 100
  - route:
    - destination:
        host: postgres-primary-rw.production.svc.cluster.local
      weight: 100
    fault:
      abort:
        percentage:
          value: 0.1  # 0.1% fault injection for testing
        httpStatus: 503
    timeout: 5s
    retries:
      attempts: 3
      perTryTimeout: 2s
```

## 🔄 Automated Failover and Recovery

### Kubernetes-Native Failover Controller

```yaml
# failover-controller.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: dr-failover-controller
  namespace: disaster-recovery
spec:
  replicas: 1
  selector:
    matchLabels:
      app: dr-failover-controller
  template:
    metadata:
      labels:
        app: dr-failover-controller
    spec:
      serviceAccountName: dr-failover-controller
      containers:
      - name: controller
        image: custom/dr-failover-controller:v1.0.0
        env:
        - name: PRIMARY_REGION
          value: "us-west-2"
        - name: DR_REGION
          value: "eu-west-1"
        - name: HEALTH_CHECK_INTERVAL
          value: "30s"
        - name: FAILOVER_THRESHOLD
          value: "3"
        - name: AUTO_FAILBACK_ENABLED
          value: "false"  # Manual failback for safety
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        ports:
        - containerPort: 8080
        - containerPort: 9090  # Metrics
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: failover-config
          mountPath: /etc/failover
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
      - name: failover-config
        configMap:
          name: failover-configuration

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: failover-configuration
  namespace: disaster-recovery
data:
  failover-config.yaml: |
    failover:
      services:
        critical:
          - name: "payment-service"
            namespace: "production"
            health_endpoint: "http://payment-service.production.svc.cluster.local/health"
            failover_target: "payment-service.production-dr.svc.cluster.local"
            rto: "15m"
            rpo: "5m"
            
          - name: "user-auth-service"
            namespace: "production"
            health_endpoint: "http://auth-service.production.svc.cluster.local/health"
            failover_target: "auth-service.production-dr.svc.cluster.local"
            rto: "10m"
            rpo: "2m"
            
        standard:
          - name: "order-service"
            namespace: "production"
            health_endpoint: "http://order-service.production.svc.cluster.local/health"
            failover_target: "order-service.production-dr.svc.cluster.local"
            rto: "1h"
            rpo: "15m"
      
      procedures:
        pre_failover:
          - action: "notify_teams"
            webhook: "$SLACK_WEBHOOK"
            message: "Initiating failover for {service}"
          - action: "create_backup"
            target: "current_state"
          - action: "verify_dr_readiness"
            timeout: "2m"
            
        post_failover:
          - action: "update_dns"
            provider: "route53"
            ttl: 60
          - action: "verify_service_health"
            timeout: "5m"
            retries: 3
          - action: "notify_completion"
            webhook: "$SLACK_WEBHOOK"
            message: "Failover completed for {service}"

---
# Custom Resource Definition for Failover Plans
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: failoverplans.dr.company.com
spec:
  group: dr.company.com
  versions:
  - name: v1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              serviceName:
                type: string
              namespace:
                type: string
              primaryEndpoint:
                type: string
              drEndpoint:
                type: string
              healthCheck:
                type: object
                properties:
                  path:
                    type: string
                  interval:
                    type: string
                  timeout:
                    type: string
                  failureThreshold:
                    type: integer
              rto:
                type: string
              rpo:
                type: string
              autoFailover:
                type: boolean
                default: false
              autoFailback:
                type: boolean
                default: false
          status:
            type: object
            properties:
              currentState:
                type: string
                enum: ["active", "failed-over", "failing-back", "unknown"]
              lastHealthCheck:
                type: string
              lastFailover:
                type: string
              lastFailback:
                type: string
  scope: Namespaced
  names:
    plural: failoverplans
    singular: failoverplan
    kind: FailoverPlan

---
# Example Failover Plan
apiVersion: dr.company.com/v1
kind: FailoverPlan
metadata:
  name: payment-service-failover
  namespace: production
spec:
  serviceName: payment-service
  namespace: production
  primaryEndpoint: "http://payment-service.production.svc.cluster.local"
  drEndpoint: "http://payment-service.production-dr.svc.cluster.local"
  healthCheck:
    path: "/health"
    interval: "30s"
    timeout: "5s"
    failureThreshold: 3
  rto: "15m"
  rpo: "5m"
  autoFailover: true
  autoFailback: false  # Manual failback for critical services
```

### Advanced Recovery Automation

```yaml
# recovery-automation.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: disaster-recovery-test
  namespace: disaster-recovery
spec:
  template:
    spec:
      serviceAccountName: dr-test-runner
      containers:
      - name: dr-test
        image: custom/dr-test-runner:v1.0.0
        command:
        - /bin/bash
        - -c
        - |
          #!/bin/bash
          set -e
          
          echo "Starting Disaster Recovery Test"
          
          # Test 1: Backup Integrity
          echo "Testing backup integrity..."
          velero backup create dr-test-backup --include-namespaces=production --wait
          
          # Test 2: Cross-region data replication
          echo "Testing cross-region replication..."
          kubectl exec -n production postgres-primary-1 -- psql -U postgres -c "CREATE TABLE dr_test_$(date +%s) (id SERIAL, data TEXT);"
          sleep 30  # Wait for replication
          kubectl exec -n production-dr postgres-replica-1 -- psql -U postgres -c "\dt" | grep dr_test
          
          # Test 3: Service failover simulation
          echo "Testing service failover..."
          kubectl patch deployment payment-service -n production -p '{"spec":{"replicas":0}}'
          
          # Wait for failover controller to detect failure
          sleep 60
          
          # Verify DR service is active
          curl -f http://payment-service.production-dr.svc.cluster.local/health
          
          # Test 4: Data consistency check
          echo "Testing data consistency..."
          python3 /scripts/data_consistency_check.py
          
          # Test 5: RTO/RPO validation
          echo "Validating RTO/RPO objectives..."
          python3 /scripts/rto_rpo_validation.py
          
          # Restore original state
          echo "Restoring original state..."
          kubectl patch deployment payment-service -n production -p '{"spec":{"replicas":3}}'
          
          echo "DR Test completed successfully"
        env:
        - name: PROMETHEUS_URL
          value: "http://prometheus.monitoring.svc.cluster.local:9090"
        - name: SLACK_WEBHOOK
          valueFrom:
            secretKeyRef:
              name: notification-secrets
              key: slack-webhook
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: test-scripts
          mountPath: /scripts
      volumes:
      - name: test-scripts
        configMap:
          name: dr-test-scripts
          defaultMode: 0755
      restartPolicy: Never

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: dr-test-scripts
  namespace: disaster-recovery
data:
  data_consistency_check.py: |
    #!/usr/bin/env python3
    import psycopg2
    import sys
    import time
    from datetime import datetime
    
    def check_data_consistency():
        # Connect to primary and replica databases
        primary_conn = psycopg2.connect(
            host="postgres-primary-rw.production.svc.cluster.local",
            database="app",
            user="app",
            password=os.getenv("DB_PASSWORD")
        )
        
        replica_conn = psycopg2.connect(
            host="postgres-replica-ro.production-dr.svc.cluster.local",
            database="app",
            user="app",
            password=os.getenv("DB_PASSWORD")
        )
        
        primary_cursor = primary_conn.cursor()
        replica_cursor = replica_conn.cursor()
        
        # Test data consistency
        test_queries = [
            "SELECT COUNT(*) FROM users",
            "SELECT COUNT(*) FROM orders",
            "SELECT MAX(created_at) FROM payments"
        ]
        
        for query in test_queries:
            primary_cursor.execute(query)
            primary_result = primary_cursor.fetchone()[0]
            
            replica_cursor.execute(query)
            replica_result = replica_cursor.fetchone()[0]
            
            if primary_result != replica_result:
                print(f"INCONSISTENCY DETECTED: Query '{query}' - Primary: {primary_result}, Replica: {replica_result}")
                return False
            else:
                print(f"CONSISTENT: Query '{query}' - Count: {primary_result}")
        
        return True
    
    if __name__ == "__main__":
        if check_data_consistency():
            print("Data consistency check PASSED")
            sys.exit(0)
        else:
            print("Data consistency check FAILED")
            sys.exit(1)

  rto_rpo_validation.py: |
    #!/usr/bin/env python3
    import requests
    import json
    import time
    from datetime import datetime, timedelta
    
    def validate_rto_rpo():
        prometheus_url = "http://prometheus.monitoring.svc.cluster.local:9090"
        
        # Query for recent outages
        query = 'increase(up{job="payment-service"}[1h])'
        response = requests.get(f"{prometheus_url}/api/v1/query", params={'query': query})
        data = response.json()
        
        # Calculate actual RTO
        outage_duration = calculate_outage_duration(data)
        
        # Validate against target RTO (15 minutes for critical services)
        target_rto_seconds = 15 * 60
        
        if outage_duration > target_rto_seconds:
            print(f"RTO VIOLATION: Actual outage duration {outage_duration}s exceeds target {target_rto_seconds}s")
            return False
        
        # Query for data loss indicators
        data_loss_query = 'increase(postgresql_replication_lag_seconds[1h])'
        response = requests.get(f"{prometheus_url}/api/v1/query", params={'query': data_loss_query})
        replication_data = response.json()
        
        # Calculate potential data loss (RPO)
        max_replication_lag = calculate_max_replication_lag(replication_data)
        target_rpo_seconds = 5 * 60  # 5 minutes for critical services
        
        if max_replication_lag > target_rpo_seconds:
            print(f"RPO VIOLATION: Max replication lag {max_replication_lag}s exceeds target {target_rpo_seconds}s")
            return False
        
        print(f"RTO/RPO Validation PASSED - RTO: {outage_duration}s, RPO: {max_replication_lag}s")
        return True
    
    def calculate_outage_duration(data):
        # Implementation for calculating outage duration
        return 0  # Simplified
    
    def calculate_max_replication_lag(data):
        # Implementation for calculating max replication lag
        return 0  # Simplified
    
    if __name__ == "__main__":
        if validate_rto_rpo():
            sys.exit(0)
        else:
            sys.exit(1)

---
# Scheduled DR testing
apiVersion: batch/v1
kind: CronJob
metadata:
  name: monthly-dr-test
  namespace: disaster-recovery
spec:
  schedule: "0 2 1 * *"  # First day of each month at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: dr-test-runner
          containers:
          - name: dr-test
            image: custom/dr-test-runner:v1.0.0
            command:
            - /bin/bash
            - -c
            - |
              echo "Starting monthly DR test"
              
              # Test backup restoration
              /scripts/test_backup_restoration.sh
              
              # Test failover procedures
              /scripts/test_failover_procedures.sh
              
              # Test network connectivity between regions
              /scripts/test_cross_region_connectivity.sh
              
              # Generate DR readiness report
              /scripts/generate_dr_report.sh
              
              echo "Monthly DR test completed"
            env:
            - name: TEST_MODE
              value: "non-destructive"
            - name: NOTIFICATION_CHANNELS
              value: "slack,email"
            resources:
              requests:
                cpu: 300m
                memory: 512Mi
              limits:
                cpu: 600m
                memory: 1Gi
          restartPolicy: OnFailure
```

## 🏗️ Infrastructure as Code for DR

### Terraform-Based DR Infrastructure

```hcl
# dr-infrastructure.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

# Multi-region provider configuration
provider "aws" {
  alias  = "primary"
  region = var.primary_region
}

provider "aws" {
  alias  = "dr"
  region = var.dr_region
}

# Primary region infrastructure
module "primary_cluster" {
  source = "./modules/eks-cluster"
  
  providers = {
    aws = aws.primary
  }
  
  cluster_name     = "${var.cluster_name}-primary"
  region           = var.primary_region
  availability_zones = data.aws_availability_zones.primary.names
  
  # Production-grade configuration
  node_groups = {
    critical = {
      instance_types = ["m5.2xlarge"]
      capacity_type  = "ON_DEMAND"
      min_size      = 3
      max_size      = 20
      desired_size  = 6
      
      labels = {
        tier = "critical"
        dr_role = "primary"
      }
      
      taints = {
        critical = {
          key    = "critical"
          value  = "true"
          effect = "NO_SCHEDULE"
        }
      }
    }
    
    standard = {
      instance_types = ["m5.large", "m5.xlarge"]
      capacity_type  = "SPOT"
      min_size      = 2
      max_size      = 10
      desired_size  = 4
      
      labels = {
        tier = "standard"
        dr_role = "primary"
      }
    }
  }
  
  # Backup and DR configuration
  backup_enabled = true
  backup_schedule = "*/30 * * * *"  # Every 30 minutes
  cross_region_backup = true
  backup_retention_days = 30
  
  tags = {
    Environment = "production"
    DR_Role     = "primary"
    RTO         = "15m"
    RPO         = "5m"
  }
}

# DR region infrastructure
module "dr_cluster" {
  source = "./modules/eks-cluster"
  
  providers = {
    aws = aws.dr
  }
  
  cluster_name     = "${var.cluster_name}-dr"
  region           = var.dr_region
  availability_zones = data.aws_availability_zones.dr.names
  
  # Reduced capacity for cost optimization
  node_groups = {
    critical = {
      instance_types = ["m5.large"]
      capacity_type  = "ON_DEMAND"
      min_size      = 1
      max_size      = 10
      desired_size  = 2
      
      labels = {
        tier = "critical"
        dr_role = "secondary"
      }
    }
    
    burst = {
      instance_types = ["m5.large", "m5.xlarge", "c5.large"]
      capacity_type  = "SPOT"
      min_size      = 0
      max_size      = 50
      desired_size  = 0
      
      labels = {
        tier = "burst"
        dr_role = "secondary"
      }
      
      # Auto-scaling for disaster scenarios
      cluster_autoscaler_enabled = true
    }
  }
  
  # DR-specific configuration
  warm_standby = true
  auto_scaling_enabled = true
  
  tags = {
    Environment = "production-dr"
    DR_Role     = "secondary"
    Purpose     = "disaster-recovery"
  }
}

# Cross-region database replication
resource "aws_rds_cluster" "primary" {
  provider = aws.primary
  
  cluster_identifier     = "${var.cluster_name}-primary-db"
  engine                = "aurora-postgresql"
  engine_version        = "13.7"
  database_name         = var.database_name
  master_username       = var.database_username
  master_password       = var.database_password
  
  # Multi-AZ for high availability
  availability_zones = data.aws_availability_zones.primary.names
  
  # Backup configuration
  backup_retention_period = 35
  preferred_backup_window = "03:00-04:00"
  copy_tags_to_snapshot  = true
  
  # Encryption
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds_primary.arn
  
  # Global cluster for cross-region replication
  global_cluster_identifier = aws_rds_global_cluster.main.id
  
  # Performance monitoring
  enabled_cloudwatch_logs_exports = ["postgresql"]
  monitoring_interval            = 60
  monitoring_role_arn           = aws_iam_role.rds_monitoring.arn
  
  tags = {
    Name        = "${var.cluster_name}-primary-database"
    Environment = "production"
    DR_Role     = "primary"
  }
}

resource "aws_rds_cluster" "dr" {
  provider = aws.dr
  
  cluster_identifier     = "${var.cluster_name}-dr-db"
  engine                = "aurora-postgresql"
  engine_version        = "13.7"
  
  # Global cluster member
  global_cluster_identifier = aws_rds_global_cluster.main.id
  
  # Read replica configuration
  replication_source_identifier = aws_rds_cluster.primary.cluster_identifier
  
  # Encryption
  storage_encrypted = true
  kms_key_id       = aws_kms_key.rds_dr.arn
  
  tags = {
    Name        = "${var.cluster_name}-dr-database"
    Environment = "production-dr"
    DR_Role     = "secondary"
  }
}

# Global database cluster for cross-region replication
resource "aws_rds_global_cluster" "main" {
  global_cluster_identifier = "${var.cluster_name}-global"
  engine                   = "aurora-postgresql"
  engine_version          = "13.7"
  storage_encrypted       = true
}

# Cross-region VPC peering for private connectivity
resource "aws_vpc_peering_connection" "primary_to_dr" {
  provider = aws.primary
  
  vpc_id        = module.primary_cluster.vpc_id
  peer_vpc_id   = module.dr_cluster.vpc_id
  peer_region   = var.dr_region
  auto_accept   = false
  
  tags = {
    Name = "primary-to-dr-peering"
    Side = "requester"
  }
}

resource "aws_vpc_peering_connection_accepter" "dr_accept" {
  provider = aws.dr
  
  vpc_peering_connection_id = aws_vpc_peering_connection.primary_to_dr.id
  auto_accept               = true
  
  tags = {
    Name = "primary-to-dr-peering"
    Side = "accepter"
  }
}

# Route tables for cross-region connectivity
resource "aws_route" "primary_to_dr" {
  provider = aws.primary
  
  count                     = length(module.primary_cluster.private_route_table_ids)
  route_table_id            = module.primary_cluster.private_route_table_ids[count.index]
  destination_cidr_block    = module.dr_cluster.vpc_cidr
  vpc_peering_connection_id = aws_vpc_peering_connection.primary_to_dr.id
}

resource "aws_route" "dr_to_primary" {
  provider = aws.dr
  
  count                     = length(module.dr_cluster.private_route_table_ids)
  route_table_id            = module.dr_cluster.private_route_table_ids[count.index]
  destination_cidr_block    = module.primary_cluster.vpc_cidr
  vpc_peering_connection_id = aws_vpc_peering_connection.primary_to_dr.id
}

# DNS failover with Route 53
resource "aws_route53_health_check" "primary" {
  fqdn                            = module.primary_cluster.cluster_endpoint
  port                           = 443
  type                           = "HTTPS"
  resource_path                  = "/health"
  failure_threshold              = "3"
  request_interval               = "30"
  cloudwatch_logs_region         = var.primary_region
  cloudwatch_alarm_region        = var.primary_region
  insufficient_data_health_status = "Failure"
  
  tags = {
    Name = "primary-cluster-health"
  }
}

resource "aws_route53_record" "primary" {
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "api.${var.domain_name}"
  type    = "A"
  
  failover_routing_policy {
    type = "PRIMARY"
  }
  
  set_identifier  = "primary"
  health_check_id = aws_route53_health_check.primary.id
  ttl            = 60
  
  records = [module.primary_cluster.cluster_endpoint_ip]
}

resource "aws_route53_record" "dr" {
  zone_id = data.aws_route53_zone.main.zone_id
  name    = "api.${var.domain_name}"
  type    = "A"
  
  failover_routing_policy {
    type = "SECONDARY"
  }
  
  set_identifier = "dr"
  ttl           = 60
  
  records = [module.dr_cluster.cluster_endpoint_ip]
}
```

## 📊 Business Continuity Planning

### Comprehensive BC/DR Documentation

```yaml
# business-continuity-plan.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: business-continuity-plan
  namespace: disaster-recovery
data:
  bc-plan.yaml: |
    business_continuity_plan:
      version: "2.1"
      last_updated: "2025-09-18"
      next_review: "2025-12-18"
      
      # Executive Summary
      executive_summary:
        purpose: "Ensure business operations continuity during disasters"
        scope: "All critical business systems and processes"
        rto_target: "15 minutes for Tier 1 services"
        rpo_target: "5 minutes for critical data"
        
      # Risk Assessment
      risk_assessment:
        - risk: "Regional AWS outage"
          probability: "Low"
          impact: "High"
          mitigation: "Multi-region deployment with automated failover"
          
        - risk: "Database corruption"
          probability: "Medium"
          impact: "High"
          mitigation: "Point-in-time recovery with 5-minute RPO"
          
        - risk: "Ransomware attack"
          probability: "Medium"
          impact: "Critical"
          mitigation: "Immutable backups and air-gapped copies"
          
        - risk: "Key personnel unavailability"
          probability: "Medium"
          impact: "Medium"
          mitigation: "Cross-trained teams and documented procedures"
      
      # Service Tiers and Priorities
      service_tiers:
        tier_1_critical:
          services:
            - name: "Payment Processing"
              rto: "15m"
              rpo: "5m"
              business_impact: "Revenue loss, customer trust"
              dependencies: ["Database", "Auth Service", "Payment Gateway"]
              
            - name: "User Authentication"
              rto: "10m"
              rpo: "2m"
              business_impact: "Complete service unavailability"
              dependencies: ["Database", "Identity Provider"]
              
        tier_2_important:
          services:
            - name: "Order Management"
              rto: "1h"
              rpo: "15m"
              business_impact: "Order processing delays"
              dependencies: ["Database", "Inventory Service"]
              
            - name: "Customer Support Portal"
              rto: "2h"
              rpo: "30m"
              business_impact: "Support ticket delays"
              dependencies: ["Database", "Notification Service"]
      
      # Recovery Procedures
      recovery_procedures:
        automated_failover:
          trigger_conditions:
            - "Health check failures > 3 consecutive"
            - "Response time > 10 seconds for 2 minutes"
            - "Error rate > 5% for 5 minutes"
          
          steps:
            1: "DR controller detects failure"
            2: "Automated backup verification"
            3: "DNS failover to DR region"
            4: "Database promotion to primary"
            5: "Application scaling in DR region"
            6: "Health verification"
            7: "Stakeholder notification"
          
        manual_failover:
          authorization_required: true
          authorized_personnel:
            - "Platform Team Lead"
            - "CTO"
            - "Operations Manager"
          
          steps:
            1: "Assess situation and confirm need"
            2: "Notify stakeholders of planned failover"
            3: "Execute pre-failover checklist"
            4: "Initiate failover procedure"
            5: "Monitor and validate recovery"
            6: "Update status page and communications"
            7: "Document lessons learned"
      
      # Communication Plan
      communication_plan:
        stakeholder_groups:
          executive:
            contacts: ["cto@company.com", "ceo@company.com"]
            notification_methods: ["phone", "email", "slack"]
            message_template: "executive_disaster_notification"
            
          technical:
            contacts: ["platform-team@company.com", "sre-team@company.com"]
            notification_methods: ["slack", "pagerduty", "email"]
            message_template: "technical_incident_notification"
            
          business:
            contacts: ["operations@company.com", "customer-success@company.com"]
            notification_methods: ["slack", "email"]
            message_template: "business_impact_notification"
            
          customers:
            channels: ["status_page", "twitter", "email_blast"]
            message_template: "customer_service_notification"
        
        escalation_matrix:
          level_1: "Platform Engineer (Response: 5 minutes)"
          level_2: "Platform Team Lead (Response: 15 minutes)"
          level_3: "Engineering Manager (Response: 30 minutes)"
          level_4: "CTO (Response: 1 hour)"
      
      # Testing and Validation
      testing_schedule:
        backup_validation:
          frequency: "Daily"
          automated: true
          success_criteria: "All backups complete and restorable"
          
        failover_testing:
          frequency: "Monthly"
          automated: false
          success_criteria: "RTO/RPO objectives met"
          
        full_dr_drill:
          frequency: "Quarterly"
          automated: false
          success_criteria: "Complete system recovery within RTO"
          
        business_continuity_exercise:
          frequency: "Annually"
          automated: false
          success_criteria: "All teams execute procedures successfully"
      
      # Compliance and Audit
      compliance_requirements:
        - standard: "SOC 2"
          requirements: ["Backup retention", "Access controls", "Change management"]
          
        - standard: "PCI DSS"
          requirements: ["Data encryption", "Access logging", "Secure transmission"]
          
        - standard: "GDPR"
          requirements: ["Data portability", "Right to erasure", "Breach notification"]
      
      # Recovery Resources
      emergency_contacts:
        aws_support: "+1-206-266-4064"
        azure_support: "+1-800-642-7676"
        gcp_support: "+1-877-354-4316"
        dns_provider: "cloudflare-support@cloudflare.com"
        
      documentation_links:
        runbooks: "https://runbooks.company.com/disaster-recovery"
        procedures: "https://wiki.company.com/dr-procedures"
        infrastructure: "https://github.com/company/infrastructure"
        
      # Key Performance Indicators
      kpis:
        availability:
          target: "99.95%"
          measurement: "Uptime monitoring"
          
        recovery_time:
          target: "< 15 minutes for Tier 1"
          measurement: "Failover duration"
          
        data_loss:
          target: "< 5 minutes for critical data"
          measurement: "Replication lag monitoring"
          
        backup_success_rate:
          target: "100%"
          measurement: "Backup validation results"

---
# DR runbook automation
apiVersion: v1
kind: ConfigMap
metadata:
  name: dr-runbooks
  namespace: disaster-recovery
data:
  database-failover.md: |
    # Database Failover Runbook
    
    ## Prerequisites
    - [ ] Verify secondary database is in sync
    - [ ] Confirm backup retention is within RPO
    - [ ] Ensure DR region resources are healthy
    
    ## Automated Steps
    1. **Health Check Failure Detection**
       ```bash
       kubectl get failoverplan payment-service-failover -o yaml
       ```
    
    2. **Automatic Failover Trigger**
       ```bash
       kubectl patch failoverplan payment-service-failover -p '{"spec":{"autoFailover":true}}'
       ```
    
    3. **Monitor Failover Progress**
       ```bash
       kubectl logs -f deployment/dr-failover-controller -n disaster-recovery
       ```
    
    ## Manual Steps (if automation fails)
    1. **Promote DR Database**
       ```bash
       aws rds promote-read-replica --db-instance-identifier company-dr-db
       ```
    
    2. **Update DNS Records**
       ```bash
       aws route53 change-resource-record-sets --hosted-zone-id Z123456789 --change-batch file://dns-failover.json
       ```
    
    3. **Scale DR Applications**
       ```bash
       kubectl scale deployment payment-service --replicas=5 -n production-dr
       ```
    
    ## Validation Checklist
    - [ ] Database is accepting writes
    - [ ] Applications are healthy
    - [ ] Monitoring is active
    - [ ] Customer traffic is flowing
    
    ## Rollback Procedure
    Only perform if DR region is experiencing issues:
    
    1. **Scale down DR region**
    2. **Restore primary region**
    3. **Failback DNS**
    4. **Verify data consistency**

  network-isolation.md: |
    # Network Isolation Incident Runbook
    
    ## Immediate Response (0-5 minutes)
    1. **Assess Impact**
       - Check monitoring dashboards
       - Verify cross-region connectivity
       - Identify affected services
    
    2. **Enable DR Region**
       ```bash
       kubectl apply -f /manifests/dr-region-activation.yaml
       ```
    
    3. **Route Traffic to DR**
       ```bash
       /scripts/emergency-dns-failover.sh
       ```
    
    ## Investigation (5-30 minutes)
    1. **Network Diagnostics**
       ```bash
       kubectl exec -n kube-system deployment/network-monitor -- /scripts/network-check.sh
       ```
    
    2. **Review Network Policies**
       ```bash
       kubectl get networkpolicies --all-namespaces
       ```
    
    3. **Check VPC Peering Status**
       ```bash
       aws ec2 describe-vpc-peering-connections
       ```
    
    ## Recovery Actions
    - Document root cause
    - Update network policies if needed
    - Plan controlled failback
    - Review and improve monitoring
```

## 📝 Next Steps

Continue your Kubernetes mastery with:

- [Performance Optimization](./18-performance-optimization.md) - Advanced performance tuning and optimization techniques
- [Enterprise Patterns](./19-enterprise-patterns.md) - Multi-tenancy, governance, and enterprise architecture

---

**💡 Key Takeaway**: Disaster recovery is not just about backups—it's about comprehensive business continuity planning with automated systems, validated procedures, and regular testing to ensure your organization can survive and recover from any disaster scenario.