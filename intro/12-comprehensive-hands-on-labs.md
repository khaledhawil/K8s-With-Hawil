# Comprehensive Hands-on Labs

## 🎯 Learning Objectives

By the end of this module, you will:

- Apply knowledge from all previous modules in integrated scenarios
- Build complete end-to-end applications on Kubernetes
- Implement production-ready microservices architectures
- Troubleshoot complex multi-component issues
- Design and deploy scalable, secure, and observable applications
- Practice real-world operational scenarios
- Validate skills through comprehensive exercises
- Prepare for certification exams with practical scenarios

## 🏗️ Lab Architecture Overview

All labs in this module build upon a realistic e-commerce platform called **"CloudMart"** - a microservices-based application that demonstrates real-world Kubernetes usage patterns.

```
┌─────────────────────────────────────────────────────────┐
│                   CloudMart Platform                    │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Frontend  │  │   API       │  │   Admin     │     │
│  │   (React)   │  │   Gateway   │  │   Portal    │     │
│  │             │  │   (Kong)    │  │   (Vue.js)  │     │
│  └─────────┬───┘  └─────────┬───┘  └─────────┬───┘     │
├────────────┼──────────────────┼──────────────────┼─────┤
│  ┌─────────▼───┐  ┌───────────▼──┐  ┌───────────▼──┐  │
│  │   User      │  │   Product    │  │   Order     │  │
│  │   Service   │  │   Service    │  │   Service   │  │
│  │             │  │              │  │             │  │
│  └─────────┬───┘  └───────────┬──┘  └───────────┬──┘  │
├────────────┼──────────────────┼──────────────────┼─────┤
│  ┌─────────▼───┐  ┌───────────▼──┐  ┌───────────▼──┐  │
│  │  PostgreSQL │  │    Redis     │  │   RabbitMQ  │  │
│  │  (Users)    │  │   (Cache)    │  │ (Messages)  │  │
│  │             │  │              │  │             │  │
│  └─────────────┘  └──────────────┘  └─────────────┘  │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ Monitoring  │  │   Logging   │  │    GitOps   │     │
│  │(Prometheus/ │  │ (ELK Stack) │  │  (ArgoCD)   │     │
│  │  Grafana)   │  │             │  │             │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Lab 1: Complete Application Deployment

### Objective
Deploy the complete CloudMart application using everything learned from Modules 1-11.

### Prerequisites
- Kubernetes cluster (3 nodes minimum)
- kubectl configured
- Helm installed
- Storage class available

### Step 1: Namespace and RBAC Setup

```yaml
# 01-namespace-rbac.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cloudmart
  labels:
    name: cloudmart
    environment: production

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cloudmart-sa
  namespace: cloudmart

---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: cloudmart
  name: cloudmart-role
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cloudmart-rolebinding
  namespace: cloudmart
subjects:
- kind: ServiceAccount
  name: cloudmart-sa
  namespace: cloudmart
roleRef:
  kind: Role
  name: cloudmart-role
  apiGroup: rbac.authorization.k8s.io
```

### Step 2: Storage and Configuration

```yaml
# 02-storage-config.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-pvc
  namespace: cloudmart
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: fast-ssd

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: cloudmart
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: fast-ssd

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: cloudmart-config
  namespace: cloudmart
data:
  DATABASE_HOST: "postgres-service"
  DATABASE_PORT: "5432"
  DATABASE_NAME: "cloudmart"
  REDIS_HOST: "redis-service"
  REDIS_PORT: "6379"
  RABBITMQ_HOST: "rabbitmq-service"
  RABBITMQ_PORT: "5672"
  API_GATEWAY_URL: "http://api-gateway-service"
  LOG_LEVEL: "info"
  CACHE_TTL: "3600"

---
apiVersion: v1
kind: Secret
metadata:
  name: cloudmart-secrets
  namespace: cloudmart
type: Opaque
data:
  DATABASE_PASSWORD: cGFzc3dvcmQxMjM=  # password123
  REDIS_PASSWORD: cmVkaXNwYXNz        # redispass
  RABBITMQ_PASSWORD: cmFiYml0cGFzcw==  # rabbitpass
  JWT_SECRET: bXlzZWNyZXRqd3R0b2tlbg==  # mysecretjwttoken
```

### Step 3: Database Deployment

```yaml
# 03-postgres.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: cloudmart
  labels:
    app: postgres
    tier: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
        tier: database
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: postgres
        image: postgres:13
        env:
        - name: POSTGRES_DB
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: DATABASE_NAME
        - name: POSTGRES_USER
          value: "cloudmart"
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: DATABASE_PASSWORD
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - cloudmart
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - pg_isready
            - -U
            - cloudmart
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: postgres-storage
        persistentVolumeClaim:
          claimName: postgres-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: postgres-service
  namespace: cloudmart
  labels:
    app: postgres
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
  type: ClusterIP
```

### Step 4: Cache and Message Queue

```yaml
# 04-redis-rabbitmq.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: cloudmart
  labels:
    app: redis
    tier: cache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
        tier: cache
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: redis
        image: redis:6-alpine
        command:
        - redis-server
        - --requirepass
        - $(REDIS_PASSWORD)
        env:
        - name: REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: REDIS_PASSWORD
        ports:
        - containerPort: 6379
        volumeMounts:
        - name: redis-storage
          mountPath: /data
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        livenessProbe:
          exec:
            command:
            - redis-cli
            - ping
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          exec:
            command:
            - redis-cli
            - ping
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: redis-storage
        persistentVolumeClaim:
          claimName: redis-pvc

---
apiVersion: v1
kind: Service
metadata:
  name: redis-service
  namespace: cloudmart
  labels:
    app: redis
spec:
  selector:
    app: redis
  ports:
  - port: 6379
    targetPort: 6379

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: cloudmart
  labels:
    app: rabbitmq
    tier: messaging
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rabbitmq
  template:
    metadata:
      labels:
        app: rabbitmq
        tier: messaging
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: rabbitmq
        image: rabbitmq:3-management
        env:
        - name: RABBITMQ_DEFAULT_USER
          value: "cloudmart"
        - name: RABBITMQ_DEFAULT_PASS
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: RABBITMQ_PASSWORD
        ports:
        - containerPort: 5672
        - containerPort: 15672
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          exec:
            command:
            - rabbitmq-diagnostics
            - ping
          initialDelaySeconds: 60
          periodSeconds: 30
        readinessProbe:
          exec:
            command:
            - rabbitmq-diagnostics
            - check_port_connectivity
          initialDelaySeconds: 20
          periodSeconds: 10

---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq-service
  namespace: cloudmart
  labels:
    app: rabbitmq
spec:
  selector:
    app: rabbitmq
  ports:
  - name: amqp
    port: 5672
    targetPort: 5672
  - name: management
    port: 15672
    targetPort: 15672
```

### Step 5: Microservices Applications

```yaml
# 05-user-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: cloudmart
  labels:
    app: user-service
    tier: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        tier: backend
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: user-service
        image: cloudmart/user-service:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_HOST
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: DATABASE_HOST
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: DATABASE_PASSWORD
        - name: REDIS_HOST
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: REDIS_HOST
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: JWT_SECRET
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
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

---
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: cloudmart
  labels:
    app: user-service
spec:
  selector:
    app: user-service
  ports:
  - port: 80
    targetPort: 8080

---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: user-service-hpa
  namespace: cloudmart
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: user-service
  minReplicas: 3
  maxReplicas: 10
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
```

```yaml
# 06-product-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
  namespace: cloudmart
  labels:
    app: product-service
    tier: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
        tier: backend
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      serviceAccountName: cloudmart-sa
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
                  - product-service
              topologyKey: kubernetes.io/hostname
      containers:
      - name: product-service
        image: cloudmart/product-service:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_HOST
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: DATABASE_HOST
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: DATABASE_PASSWORD
        - name: REDIS_HOST
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: REDIS_HOST
        - name: REDIS_PASSWORD
          valueFrom:
            secretKeyRef:
              name: cloudmart-secrets
              key: REDIS_PASSWORD
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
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

---
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: cloudmart
  labels:
    app: product-service
spec:
  selector:
    app: product-service
  ports:
  - port: 80
    targetPort: 8080
```

### Step 6: API Gateway and Frontend

```yaml
# 07-api-gateway.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: cloudmart
  labels:
    app: api-gateway
    tier: gateway
spec:
  replicas: 2
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
        tier: gateway
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: api-gateway
        image: kong:3.4
        env:
        - name: KONG_DATABASE
          value: "off"
        - name: KONG_DECLARATIVE_CONFIG
          value: "/kong/declarative/kong.yml"
        - name: KONG_PROXY_ACCESS_LOG
          value: "/dev/stdout"
        - name: KONG_ADMIN_ACCESS_LOG
          value: "/dev/stdout"
        - name: KONG_PROXY_ERROR_LOG
          value: "/dev/stderr"
        - name: KONG_ADMIN_ERROR_LOG
          value: "/dev/stderr"
        - name: KONG_ADMIN_LISTEN
          value: "0.0.0.0:8001"
        - name: KONG_ADMIN_GUI_URL
          value: "http://localhost:8002"
        ports:
        - containerPort: 8000
        - containerPort: 8001
        - containerPort: 8002
        volumeMounts:
        - name: kong-config
          mountPath: /kong/declarative/
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /status
            port: 8001
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /status
            port: 8001
          initialDelaySeconds: 5
          periodSeconds: 5
      volumes:
      - name: kong-config
        configMap:
          name: kong-config

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: kong-config
  namespace: cloudmart
data:
  kong.yml: |
    _format_version: "3.0"
    _transform: true

    services:
    - name: user-service
      url: http://user-service.cloudmart.svc.cluster.local
      routes:
      - name: user-route
        paths:
        - /api/users

    - name: product-service
      url: http://product-service.cloudmart.svc.cluster.local
      routes:
      - name: product-route
        paths:
        - /api/products

    plugins:
    - name: cors
      config:
        origins:
        - "*"
        methods:
        - GET
        - POST
        - PUT
        - DELETE
        headers:
        - Accept
        - Authorization
        - Content-Type
        - X-Requested-With

---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway-service
  namespace: cloudmart
  labels:
    app: api-gateway
spec:
  selector:
    app: api-gateway
  ports:
  - name: proxy
    port: 80
    targetPort: 8000
  - name: admin
    port: 8001
    targetPort: 8001
  type: LoadBalancer
```

### Step 7: Frontend Application

```yaml
# 08-frontend.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: cloudmart
  labels:
    app: frontend
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: frontend
    spec:
      serviceAccountName: cloudmart-sa
      containers:
      - name: frontend
        image: cloudmart/frontend:v1.2.3
        ports:
        - containerPort: 80
        env:
        - name: API_BASE_URL
          valueFrom:
            configMapKeyRef:
              name: cloudmart-config
              key: API_GATEWAY_URL
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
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

---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: cloudmart
  labels:
    app: frontend
spec:
  selector:
    app: frontend
  ports:
  - port: 80
    targetPort: 80

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cloudmart-ingress
  namespace: cloudmart
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - cloudmart.example.com
    secretName: cloudmart-tls
  rules:
  - host: cloudmart.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-gateway-service
            port:
              number: 80
```

### Step 8: Deploy Everything

```bash
#!/bin/bash
# deploy-cloudmart.sh

set -e

echo "🚀 Deploying CloudMart Application..."

# Apply manifests in order
kubectl apply -f 01-namespace-rbac.yaml
echo "✅ Namespace and RBAC created"

kubectl apply -f 02-storage-config.yaml
echo "✅ Storage and configuration applied"

kubectl apply -f 03-postgres.yaml
echo "✅ PostgreSQL deployed"

# Wait for database to be ready
kubectl wait --for=condition=ready pod -l app=postgres -n cloudmart --timeout=300s

kubectl apply -f 04-redis-rabbitmq.yaml
echo "✅ Redis and RabbitMQ deployed"

# Wait for services to be ready
kubectl wait --for=condition=ready pod -l app=redis -n cloudmart --timeout=300s
kubectl wait --for=condition=ready pod -l app=rabbitmq -n cloudmart --timeout=300s

kubectl apply -f 05-user-service.yaml
kubectl apply -f 06-product-service.yaml
echo "✅ Microservices deployed"

# Wait for services to be ready
kubectl wait --for=condition=ready pod -l app=user-service -n cloudmart --timeout=300s
kubectl wait --for=condition=ready pod -l app=product-service -n cloudmart --timeout=300s

kubectl apply -f 07-api-gateway.yaml
kubectl apply -f 08-frontend.yaml
echo "✅ API Gateway and Frontend deployed"

# Wait for all deployments
kubectl wait --for=condition=available deployment --all -n cloudmart --timeout=300s

echo "🎉 CloudMart application deployed successfully!"
echo ""
echo "📊 Application Status:"
kubectl get all -n cloudmart

echo ""
echo "🌐 Access the application:"
echo "Frontend: http://$(kubectl get svc frontend-service -n cloudmart -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
echo "API Gateway: http://$(kubectl get svc api-gateway-service -n cloudmart -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
```

### Lab 1 Validation

```bash
# Validation script
#!/bin/bash
# validate-lab1.sh

echo "🔍 Validating Lab 1 - Complete Application Deployment"

# Check namespace
if kubectl get namespace cloudmart &>/dev/null; then
    echo "✅ Namespace created"
else
    echo "❌ Namespace not found"
    exit 1
fi

# Check all deployments are ready
DEPLOYMENTS=(postgres redis rabbitmq user-service product-service api-gateway frontend)
for deployment in "${DEPLOYMENTS[@]}"; do
    if kubectl get deployment $deployment -n cloudmart &>/dev/null; then
        READY=$(kubectl get deployment $deployment -n cloudmart -o jsonpath='{.status.readyReplicas}')
        DESIRED=$(kubectl get deployment $deployment -n cloudmart -o jsonpath='{.spec.replicas}')
        if [ "$READY" = "$DESIRED" ]; then
            echo "✅ $deployment: $READY/$DESIRED ready"
        else
            echo "❌ $deployment: $READY/$DESIRED ready"
        fi
    else
        echo "❌ $deployment not found"
    fi
done

# Check services
echo ""
echo "📡 Services:"
kubectl get svc -n cloudmart

# Check ingress
echo ""
echo "🌐 Ingress:"
kubectl get ingress -n cloudmart

# Test API endpoints
echo ""
echo "🧪 Testing API endpoints..."
API_URL=$(kubectl get svc api-gateway-service -n cloudmart -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
if [ -n "$API_URL" ]; then
    curl -s http://$API_URL/api/users/health && echo "✅ User service API accessible" || echo "❌ User service API not accessible"
    curl -s http://$API_URL/api/products/health && echo "✅ Product service API accessible" || echo "❌ Product service API not accessible"
else
    echo "⚠️  LoadBalancer IP not yet assigned"
fi

echo ""
echo "🎯 Lab 1 validation complete!"
```

## 🔧 Lab 2: Monitoring and Observability Integration

### Objective
Add comprehensive monitoring, logging, and tracing to the CloudMart application.

### Step 1: Deploy Monitoring Stack

```bash
# Install monitoring namespace and Prometheus stack
kubectl create namespace monitoring

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123 \
  --set prometheus.prometheusSpec.retention=30d \
  --set prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage=50Gi
```

### Step 2: Application Metrics Configuration

```yaml
# 09-monitoring-config.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: cloudmart-services
  namespace: monitoring
  labels:
    release: prometheus
spec:
  namespaceSelector:
    matchNames:
    - cloudmart
  selector:
    matchLabels:
      tier: backend
  endpoints:
  - port: http
    path: /metrics
    interval: 30s

---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: cloudmart-alerts
  namespace: monitoring
  labels:
    release: prometheus
spec:
  groups:
  - name: cloudmart.rules
    rules:
    - alert: CloudMartServiceDown
      expr: up{namespace="cloudmart"} == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "CloudMart service is down"
        description: "Service {{ $labels.instance }} has been down for more than 1 minute"
    
    - alert: CloudMartHighErrorRate
      expr: rate(http_requests_total{namespace="cloudmart",status=~"5.."}[5m]) > 0.1
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High error rate in CloudMart"
        description: "Error rate is {{ $value }} for service {{ $labels.service }}"
    
    - alert: CloudMartHighResponseTime
      expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{namespace="cloudmart"}[5m])) > 1
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High response time in CloudMart"
        description: "95th percentile response time is {{ $value }}s for {{ $labels.service }}"
```

### Step 3: Centralized Logging

```yaml
# 10-logging-stack.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:8.10.0
        env:
        - name: discovery.type
          value: single-node
        - name: ES_JAVA_OPTS
          value: "-Xms1g -Xmx1g"
        - name: xpack.security.enabled
          value: "false"
        ports:
        - containerPort: 9200
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
          limits:
            memory: "4Gi"
            cpu: "2000m"

---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch
  namespace: monitoring
spec:
  selector:
    app: elasticsearch
  ports:
  - port: 9200
    targetPort: 9200

---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluentd
  namespace: monitoring
spec:
  selector:
    matchLabels:
      name: fluentd
  template:
    metadata:
      labels:
        name: fluentd
    spec:
      serviceAccountName: fluentd
      tolerations:
      - operator: Exists
      containers:
      - name: fluentd
        image: fluent/fluentd-kubernetes-daemonset:v1-debian-elasticsearch
        env:
        - name: FLUENT_ELASTICSEARCH_HOST
          value: "elasticsearch"
        - name: FLUENT_ELASTICSEARCH_PORT
          value: "9200"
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
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
      - name: varlibdockercontainers
        hostPath:
          path: /var/lib/docker/containers
```

### Step 4: Distributed Tracing

```yaml
# 11-jaeger.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jaeger
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jaeger
  template:
    metadata:
      labels:
        app: jaeger
    spec:
      containers:
      - name: jaeger
        image: jaegertracing/all-in-one:1.49
        env:
        - name: COLLECTOR_OTLP_ENABLED
          value: "true"
        ports:
        - containerPort: 16686  # UI
        - containerPort: 14268  # Collector
        - containerPort: 6831   # Agent
        - containerPort: 4317   # OTLP gRPC
        - containerPort: 4318   # OTLP HTTP
        resources:
          requests:
            memory: "500Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"

---
apiVersion: v1
kind: Service
metadata:
  name: jaeger
  namespace: monitoring
spec:
  selector:
    app: jaeger
  ports:
  - name: ui
    port: 16686
    targetPort: 16686
  - name: collector
    port: 14268
    targetPort: 14268
  - name: agent
    port: 6831
    targetPort: 6831
    protocol: UDP
  - name: otlp-grpc
    port: 4317
    targetPort: 4317
  - name: otlp-http
    port: 4318
    targetPort: 4318
  type: LoadBalancer
```

### Lab 2 Validation

```bash
# validate-lab2.sh
echo "🔍 Validating Lab 2 - Monitoring and Observability"

# Check monitoring namespace
kubectl get pods -n monitoring

# Check Prometheus targets
echo "📊 Checking Prometheus targets..."
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090 &
PF_PID=$!
sleep 5
curl -s http://localhost:9090/api/v1/targets | jq '.data.activeTargets[] | select(.labels.namespace=="cloudmart") | {job: .labels.job, health: .health}'
kill $PF_PID

# Check Grafana dashboards
echo "📈 Grafana available at:"
kubectl get svc -n monitoring prometheus-grafana -o jsonpath='{.status.loadBalancer.ingress[0].ip}':3000

# Check Jaeger
echo "🔍 Jaeger available at:"
kubectl get svc -n monitoring jaeger -o jsonpath='{.status.loadBalancer.ingress[0].ip}':16686

echo "✅ Lab 2 validation complete!"
```

## 🚀 Lab 3: CI/CD Pipeline Integration

### Objective
Implement a complete GitOps CI/CD pipeline for CloudMart using ArgoCD.

### Step 1: Install ArgoCD

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to be ready
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### Step 2: ArgoCD Application Configuration

```yaml
# 12-argocd-apps.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloudmart-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/cloudmart-manifests
    targetRevision: HEAD
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: cloudmart
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m

---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloudmart-monitoring
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/cloudmart-manifests
    targetRevision: HEAD
    path: monitoring
  destination:
    server: https://kubernetes.default.svc
    namespace: monitoring
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Step 3: GitHub Actions CI Pipeline

```yaml
# .github/workflows/cloudmart-ci.yaml
name: CloudMart CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_PREFIX: ghcr.io/${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [user-service, product-service, frontend]
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: services/${{ matrix.service }}/package-lock.json

      - name: Install dependencies
        run: |
          cd services/${{ matrix.service }}
          npm ci

      - name: Run tests
        run: |
          cd services/${{ matrix.service }}
          npm test

      - name: Run integration tests
        run: |
          cd services/${{ matrix.service }}
          npm run test:integration

  security:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          scan-ref: '.'
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  build:
    needs: [test, security]
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [user-service, product-service, frontend]
    outputs:
      image-tag: ${{ steps.meta.outputs.tags }}
      image-digest: ${{ steps.build.outputs.digest }}
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.IMAGE_PREFIX }}/${{ matrix.service }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push image
        id: build
        uses: docker/build-push-action@v5
        with:
          context: services/${{ matrix.service }}
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Checkout manifests repository
        uses: actions/checkout@v4
        with:
          repository: your-org/cloudmart-manifests
          token: ${{ secrets.MANIFEST_UPDATE_TOKEN }}
          path: manifests

      - name: Update image tags
        run: |
          cd manifests/k8s/overlays/production
          
          # Update user-service image
          sed -i "s|image: .*user-service.*|image: ${{ env.IMAGE_PREFIX }}/user-service:main-${{ github.sha }}|g" kustomization.yaml
          
          # Update product-service image
          sed -i "s|image: .*product-service.*|image: ${{ env.IMAGE_PREFIX }}/product-service:main-${{ github.sha }}|g" kustomization.yaml
          
          # Update frontend image
          sed -i "s|image: .*frontend.*|image: ${{ env.IMAGE_PREFIX }}/frontend:main-${{ github.sha }}|g" kustomization.yaml

      - name: Commit and push changes
        run: |
          cd manifests
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "Update CloudMart images to ${{ github.sha }}"
          git push
```

### Lab 3 Validation

```bash
# validate-lab3.sh
echo "🔍 Validating Lab 3 - CI/CD Pipeline Integration"

# Check ArgoCD installation
kubectl get pods -n argocd

# Check ArgoCD applications
kubectl get applications -n argocd

# Get ArgoCD admin password
echo "🔑 ArgoCD admin password:"
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo ""

# Check ArgoCD UI access
echo "🌐 ArgoCD UI available at:"
kubectl get svc -n argocd argocd-server -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

# Check sync status
echo "🔄 Application sync status:"
kubectl get applications -n argocd -o custom-columns=NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status

echo "✅ Lab 3 validation complete!"
```

## 🔒 Lab 4: Security and Compliance

### Objective
Implement comprehensive security measures for the CloudMart application.

### Step 1: Pod Security Standards

```yaml
# 13-pod-security.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cloudmart-secure
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudmart-network-policy
  namespace: cloudmart-secure
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: cloudmart-secure
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: cloudmart-secure
  - to: []
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 80

---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cloudmart-secure-sa
  namespace: cloudmart-secure
automountServiceAccountToken: false
```

### Step 2: OPA Gatekeeper Policies

```yaml
# 14-gatekeeper-policies.yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredsecuritycontext
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredSecurityContext
      validation:
        openAPIV3Schema:
          type: object
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredsecuritycontext

        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not container.securityContext.runAsNonRoot
          msg := "Container must run as non-root user"
        }

        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          not container.securityContext.readOnlyRootFilesystem
          msg := "Container must have read-only root filesystem"
        }

        violation[{"msg": msg}] {
          container := input.review.object.spec.containers[_]
          container.securityContext.allowPrivilegeEscalation
          msg := "Container must not allow privilege escalation"
        }

---
apiVersion: config.gatekeeper.sh/v1alpha1
kind: K8sRequiredSecurityContext
metadata:
  name: must-have-security-context
spec:
  match:
    - apiGroups: ["apps"]
      kinds: ["Deployment"]
      namespaces: ["cloudmart-secure"]
```

### Step 3: Falco Runtime Security

```yaml
# 15-falco.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: falco
  namespace: falco-system
spec:
  selector:
    matchLabels:
      app: falco
  template:
    metadata:
      labels:
        app: falco
    spec:
      serviceAccountName: falco
      hostNetwork: true
      hostPID: true
      containers:
      - name: falco
        image: falcosecurity/falco:0.35.1
        args:
        - /usr/bin/falco
        - --cri
        - /host/run/containerd/containerd.sock
        - -K
        - /var/run/secrets/kubernetes.io/serviceaccount/token
        - -k
        - https://$(KUBERNETES_SERVICE_HOST)
        - --k8s-node=$(FALCO_K8S_NODE_NAME)
        - -pk
        env:
        - name: FALCO_K8S_NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        securityContext:
          privileged: true
        volumeMounts:
        - mountPath: /host/var/run/docker.sock
          name: docker-socket
        - mountPath: /host/run/containerd/containerd.sock
          name: containerd-socket
        - mountPath: /host/dev
          name: dev-fs
        - mountPath: /host/proc
          name: proc-fs
          readOnly: true
        - mountPath: /host/boot
          name: boot-fs
          readOnly: true
        - mountPath: /host/lib/modules
          name: lib-modules
          readOnly: true
        - mountPath: /host/usr
          name: usr-fs
          readOnly: true
        - mountPath: /host/etc
          name: etc-fs
          readOnly: true
      volumes:
      - name: docker-socket
        hostPath:
          path: /var/run/docker.sock
      - name: containerd-socket
        hostPath:
          path: /run/containerd/containerd.sock
      - name: dev-fs
        hostPath:
          path: /dev
      - name: proc-fs
        hostPath:
          path: /proc
      - name: boot-fs
        hostPath:
          path: /boot
      - name: lib-modules
        hostPath:
          path: /lib/modules
      - name: usr-fs
        hostPath:
          path: /usr
      - name: etc-fs
        hostPath:
          path: /etc
      tolerations:
      - operator: Exists
```

## 🧪 Lab 5: Chaos Engineering and Resilience Testing

### Objective
Test the resilience of CloudMart using chaos engineering principles.

### Step 1: Install Chaos Mesh

```bash
# Install Chaos Mesh
curl -sSL https://mirrors.chaos-mesh.org/v2.5.1/install.sh | bash -s -- --local kind
```

### Step 2: Chaos Experiments

```yaml
# 16-chaos-experiments.yaml
apiVersion: chaos-mesh.org/v1alpha1
kind: PodChaos
metadata:
  name: pod-failure-test
  namespace: cloudmart
spec:
  action: pod-failure
  mode: one
  selector:
    namespaces:
    - cloudmart
    labelSelectors:
      app: user-service
  duration: "30s"
  scheduler:
    cron: "*/5 * * * *"

---
apiVersion: chaos-mesh.org/v1alpha1
kind: NetworkChaos
metadata:
  name: network-delay-test
  namespace: cloudmart
spec:
  action: delay
  mode: all
  selector:
    namespaces:
    - cloudmart
    labelSelectors:
      app: product-service
  delay:
    latency: "100ms"
    correlation: "100"
    jitter: "0ms"
  duration: "60s"

---
apiVersion: chaos-mesh.org/v1alpha1
kind: StressChaos
metadata:
  name: stress-test
  namespace: cloudmart
spec:
  mode: one
  selector:
    namespaces:
    - cloudmart
    labelSelectors:
      app: api-gateway
  duration: "120s"
  stressors:
    cpu:
      workers: 1
      load: 50
    memory:
      workers: 1
      size: "256MB"
```

## 📊 Final Integration Lab

### Objective
Demonstrate complete mastery by performing complex operational scenarios.

### Scenario 1: Rolling Update with Monitoring

```bash
#!/bin/bash
# rolling-update-scenario.sh

echo "🔄 Performing rolling update scenario..."

# Update user service to new version
kubectl set image deployment/user-service user-service=cloudmart/user-service:v1.2.4 -n cloudmart

# Monitor rollout progress
kubectl rollout status deployment/user-service -n cloudmart --timeout=300s

# Check application health
kubectl get pods -n cloudmart -l app=user-service

# Verify metrics
echo "📊 Checking application metrics..."
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090 &
PF_PID=$!
sleep 5

# Query error rate
curl -s 'http://localhost:9090/api/v1/query?query=rate(http_requests_total{namespace="cloudmart",status=~"5.."}[5m])' | jq .

# Query response time
curl -s 'http://localhost:9090/api/v1/query?query=histogram_quantile(0.95,rate(http_request_duration_seconds_bucket{namespace="cloudmart"}[5m]))' | jq .

kill $PF_PID

echo "✅ Rolling update scenario complete!"
```

### Scenario 2: Disaster Recovery

```bash
#!/bin/bash
# disaster-recovery-scenario.sh

echo "🚨 Simulating disaster recovery scenario..."

# Simulate node failure
kubectl cordon worker-node-1
kubectl drain worker-node-1 --ignore-daemonsets --delete-emptydir-data --force

# Monitor pod redistribution
kubectl get pods -n cloudmart -o wide

# Test application availability
API_URL=$(kubectl get svc api-gateway-service -n cloudmart -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
for i in {1..10}; do
    STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://$API_URL/api/users/health)
    echo "API Health Check $i: $STATUS"
    sleep 2
done

# Restore node
kubectl uncordon worker-node-1

echo "✅ Disaster recovery scenario complete!"
```

### Scenario 3: Scale Test

```bash
#!/bin/bash
# scale-test-scenario.sh

echo "📈 Performing scale test scenario..."

# Generate load
kubectl run load-generator --image=busybox --rm -it --restart=Never -- /bin/sh -c "
  API_URL=http://api-gateway-service.cloudmart.svc.cluster.local
  for i in \$(seq 1 1000); do
    wget -qO- \$API_URL/api/products &
    if [ \$((i % 100)) -eq 0 ]; then
      echo \"Sent \$i requests\"
      sleep 1
    fi
  done
  wait
"

# Monitor HPA scaling
kubectl get hpa -n cloudmart -w &
HPA_PID=$!

# Wait for scaling
sleep 300

# Check final state
kubectl get pods -n cloudmart
kubectl top pods -n cloudmart

kill $HPA_PID

echo "✅ Scale test scenario complete!"
```

## 🎯 Lab Completion Assessment

### Comprehensive Validation Script

```bash
#!/bin/bash
# comprehensive-validation.sh

echo "🎯 Comprehensive Lab Assessment"
echo "==============================="

SCORE=0
MAX_SCORE=0

check_component() {
    local component=$1
    local namespace=${2:-cloudmart}
    local check_command=$3
    
    echo -n "Checking $component... "
    MAX_SCORE=$((MAX_SCORE + 1))
    
    if eval "$check_command" &>/dev/null; then
        echo "✅ PASS"
        SCORE=$((SCORE + 1))
    else
        echo "❌ FAIL"
    fi
}

# Application Components
echo "📱 Application Components:"
check_component "PostgreSQL" "cloudmart" "kubectl get deployment postgres -n cloudmart"
check_component "Redis" "cloudmart" "kubectl get deployment redis -n cloudmart"
check_component "RabbitMQ" "cloudmart" "kubectl get deployment rabbitmq -n cloudmart"
check_component "User Service" "cloudmart" "kubectl get deployment user-service -n cloudmart"
check_component "Product Service" "cloudmart" "kubectl get deployment product-service -n cloudmart"
check_component "API Gateway" "cloudmart" "kubectl get deployment api-gateway -n cloudmart"
check_component "Frontend" "cloudmart" "kubectl get deployment frontend -n cloudmart"

# Monitoring Stack
echo -e "\n📊 Monitoring Stack:"
check_component "Prometheus" "monitoring" "kubectl get deployment prometheus-kube-prometheus-prometheus -n monitoring"
check_component "Grafana" "monitoring" "kubectl get deployment prometheus-grafana -n monitoring"
check_component "AlertManager" "monitoring" "kubectl get deployment prometheus-kube-prometheus-alertmanager -n monitoring"

# GitOps
echo -e "\n🔄 GitOps:"
check_component "ArgoCD Server" "argocd" "kubectl get deployment argocd-server -n argocd"
check_component "ArgoCD Applications" "argocd" "kubectl get applications -n argocd"

# Security
echo -e "\n🔒 Security:"
check_component "Network Policies" "cloudmart" "kubectl get networkpolicy -n cloudmart"
check_component "Pod Security" "cloudmart" "kubectl get pods -n cloudmart --field-selector=status.phase=Running"

# Storage
echo -e "\n💾 Storage:"
check_component "PostgreSQL PVC" "cloudmart" "kubectl get pvc postgres-pvc -n cloudmart"
check_component "Redis PVC" "cloudmart" "kubectl get pvc redis-pvc -n cloudmart"

# Networking
echo -e "\n🌐 Networking:"
check_component "Ingress" "cloudmart" "kubectl get ingress -n cloudmart"
check_component "Services" "cloudmart" "kubectl get svc -n cloudmart"

# Autoscaling
echo -e "\n⚖️ Autoscaling:"
check_component "HPA" "cloudmart" "kubectl get hpa -n cloudmart"

# Calculate final score
PERCENTAGE=$((SCORE * 100 / MAX_SCORE))

echo -e "\n🎯 Final Assessment:"
echo "=============================="
echo "Score: $SCORE/$MAX_SCORE ($PERCENTAGE%)"

if [ $PERCENTAGE -ge 90 ]; then
    echo "🏆 EXCELLENT! You've mastered Kubernetes!"
elif [ $PERCENTAGE -ge 80 ]; then
    echo "🥈 GREAT! You have strong Kubernetes skills!"
elif [ $PERCENTAGE -ge 70 ]; then
    echo "🥉 GOOD! You understand most Kubernetes concepts!"
else
    echo "📚 KEEP LEARNING! Review the failed components and try again!"
fi

echo -e "\n📈 Recommended Next Steps:"
if [ $PERCENTAGE -lt 100 ]; then
    echo "- Review and fix any failed components"
    echo "- Practice the scenarios that didn't pass"
fi
echo "- Explore advanced topics like service mesh"
echo "- Practice certification exam scenarios"
echo "- Build your own projects using these patterns"

echo -e "\n🎉 Congratulations on completing the comprehensive Kubernetes labs!"
```

## 📚 Additional Practice Scenarios

### Scenario Bank

1. **Multi-cluster Deployment**: Deploy CloudMart across multiple clusters
2. **Blue-Green Deployment**: Implement blue-green deployment strategy
3. **Canary Releases**: Set up canary deployments with ArgoCD Rollouts
4. **Cost Optimization**: Implement resource optimization strategies
5. **Compliance Audit**: Run security and compliance scans
6. **Performance Tuning**: Optimize application performance
7. **Multi-tenancy**: Set up isolated environments for different teams
8. **Edge Deployment**: Deploy services to edge locations
9. **Hybrid Cloud**: Deploy across on-premises and cloud infrastructure
10. **Migration Scenario**: Migrate from legacy infrastructure to Kubernetes

### Troubleshooting Challenges

1. **Pod Crash Loop**: Debug and fix crashing pods
2. **Network Connectivity**: Resolve service discovery issues
3. **Resource Constraints**: Handle resource exhaustion
4. **Storage Issues**: Fix persistent volume problems
5. **Performance Bottlenecks**: Identify and resolve performance issues
6. **Security Incidents**: Respond to security alerts
7. **Capacity Planning**: Right-size cluster resources
8. **Upgrade Issues**: Handle failed cluster upgrades
9. **Certificate Expiry**: Manage certificate rotation
10. **Data Recovery**: Restore from backups

## 🎓 Certification Preparation

### CKA (Certified Kubernetes Administrator) Practice

- Cluster installation and configuration
- Node management and troubleshooting
- Networking configuration
- Storage management
- Security implementation
- Backup and restore procedures

### CKAD (Certified Kubernetes Application Developer) Practice

- Application deployment and management
- Configuration and secrets management
- Multi-container pods
- Pod design patterns
- Services and networking
- Persistent volumes

### CKS (Certified Kubernetes Security Specialist) Practice

- Cluster hardening
- System hardening
- Minimize microservice vulnerabilities
- Supply chain security
- Monitoring and runtime security

## 📝 Next Steps

Continue your Kubernetes journey with:

- [Advanced Topics](./13-advanced-topics.md) - Explore service mesh and operators
- [Troubleshooting and Debugging](./14-troubleshooting-debugging.md) - Master debugging techniques

---

**💡 Key Takeaway**: These comprehensive hands-on labs integrate all Kubernetes concepts into real-world scenarios. Master these labs to gain practical experience with production Kubernetes environments and prepare for advanced topics and certifications.