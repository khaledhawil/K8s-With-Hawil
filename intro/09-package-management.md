# Package Management with Helm and Kustomize

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand Kubernetes package management concepts and challenges
- Master Helm chart creation, templating, and lifecycle management
- Use Helm repositories and chart dependencies effectively
- Implement configuration management with Kustomize
- Apply GitOps principles with declarative package management
- Manage application releases and rollbacks
- Implement multi-environment deployments
- Understand when to use Helm vs Kustomize vs plain YAML

## 📦 Package Management Fundamentals

### The Need for Package Management

```
┌─────────────────────────────────────────────────────────┐
│              Without Package Management                  │
├─────────────────────────────────────────────────────────┤
│ • Manual YAML creation for each environment             │
│ • Copy-paste configurations with minor changes          │
│ • Difficult to maintain consistency                     │
│ • No versioning or rollback capabilities               │
│ • Hard to share and reuse configurations               │
│ • Environment-specific hardcoded values                │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│               With Package Management                    │
├─────────────────────────────────────────────────────────┤
│ • Templated configurations with variables               │
│ • Version-controlled package definitions               │
│ • Easy environment-specific value overrides            │
│ • Dependency management and resolution                  │
│ • Atomic deployments and rollbacks                     │
│ • Reusable packages and community charts               │
└─────────────────────────────────────────────────────────┘
```

### Package Management Tools Comparison

| Feature | Helm | Kustomize | Plain YAML |
|---------|------|-----------|------------|
| Templating | ✅ Advanced | ✅ Overlay-based | ❌ Static |
| Versioning | ✅ Semantic | ✅ Git-based | ❌ Manual |
| Dependencies | ✅ Chart deps | ❌ Manual | ❌ Manual |
| Rollbacks | ✅ Built-in | ❌ Git revert | ❌ Manual |
| Learning Curve | 🟡 Medium | 🟢 Low | 🟢 Low |
| Community | ✅ Large | ✅ Growing | ✅ Native |

## ⚓ Helm - The Kubernetes Package Manager

### Helm Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Helm Architecture                     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐                    ┌─────────────┐     │
│  │    Helm     │────────────────────▶│ Kubernetes  │     │
│  │   Client    │                    │   Cluster   │     │
│  │             │                    │             │     │
│  └─────────┬───┘                    └─────────────┘     │
│            │                                            │
│  ┌─────────▼───┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Chart     │  │ Repository  │  │   Release   │     │
│  │ (Templates) │  │  (Storage)  │  │ (Instance)  │     │
│  │             │  │             │  │             │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Installing Helm

```bash
# Install Helm (multiple methods)

# Method 1: Script installation
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Method 2: Package manager (Ubuntu/Debian)
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm

# Method 3: Binary download
wget https://get.helm.sh/helm-v3.13.0-linux-amd64.tar.gz
tar -zxvf helm-v3.13.0-linux-amd64.tar.gz
sudo mv linux-amd64/helm /usr/local/bin/helm

# Verify installation
helm version
```

### Helm Chart Structure

```
my-app-chart/
├── Chart.yaml           # Chart metadata
├── values.yaml          # Default configuration values
├── charts/              # Chart dependencies
├── templates/           # Kubernetes templates
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── _helpers.tpl     # Template helpers
│   └── NOTES.txt        # Post-install notes
├── .helmignore          # Files to ignore
└── README.md            # Chart documentation
```

### Creating Your First Helm Chart

```bash
# Create a new chart
helm create my-webapp

# Examine the generated structure
tree my-webapp/

# Validate the chart
helm lint my-webapp/

# Test template rendering
helm template my-webapp ./my-webapp/

# Install the chart
helm install my-release ./my-webapp/

# List releases
helm list

# Get release status
helm status my-release
```

### Chart.yaml Configuration

```yaml
# Chart.yaml
apiVersion: v2
name: my-webapp
description: A production-ready web application chart
type: application
version: 1.2.3
appVersion: "2.1.0"

keywords:
  - web
  - application
  - microservice

home: https://github.com/myorg/my-webapp
sources:
  - https://github.com/myorg/my-webapp

maintainers:
  - name: DevOps Team
    email: devops@example.com
    url: https://example.com

dependencies:
  - name: postgresql
    version: 12.1.2
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
  - name: redis
    version: 17.3.14
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled

annotations:
  category: Web
  licenses: Apache-2.0
```

### Advanced Helm Templates

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-webapp.fullname" . }}
  labels:
    {{- include "my-webapp.labels" . | nindent 4 }}
  {{- with .Values.deployment.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "my-webapp.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        checksum/secret: {{ include (print $.Template.BasePath "/secret.yaml") . | sha256sum }}
        {{- with .Values.podAnnotations }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
      labels:
        {{- include "my-webapp.selectorLabels" . | nindent 8 }}
        {{- with .Values.podLabels }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "my-webapp.serviceAccountName" . }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: {{ .Chart.Name }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          {{- if .Values.healthchecks.enabled }}
          livenessProbe:
            {{- toYaml .Values.healthchecks.liveness | nindent 12 }}
          readinessProbe:
            {{- toYaml .Values.healthchecks.readiness | nindent 12 }}
          {{- end }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          env:
            - name: APP_ENV
              value: {{ .Values.environment }}
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: {{ include "my-webapp.fullname" . }}-secret
                  key: database-url
            {{- range $key, $value := .Values.env }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
          volumeMounts:
            - name: config
              mountPath: /app/config
              readOnly: true
            {{- if .Values.persistence.enabled }}
            - name: data
              mountPath: {{ .Values.persistence.mountPath }}
            {{- end }}
      volumes:
        - name: config
          configMap:
            name: {{ include "my-webapp.fullname" . }}-config
        {{- if .Values.persistence.enabled }}
        - name: data
          persistentVolumeClaim:
            claimName: {{ include "my-webapp.fullname" . }}-pvc
        {{- end }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

### Comprehensive Values.yaml

```yaml
# values.yaml
# Global configuration
global:
  imageRegistry: ""
  imagePullSecrets: []

# Application configuration
replicaCount: 3
environment: production

image:
  repository: myregistry/my-webapp
  pullPolicy: IfNotPresent
  tag: ""

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

# Service Account
serviceAccount:
  create: true
  annotations: {}
  name: ""

# Pod configuration
podAnnotations: {}
podLabels: {}
podSecurityContext:
  fsGroup: 2000
  runAsNonRoot: true
  runAsUser: 1000

securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop:
    - ALL
  readOnlyRootFilesystem: true
  runAsNonRoot: true
  runAsUser: 1000

# Service configuration
service:
  type: ClusterIP
  port: 80
  targetPort: 8080
  annotations: {}

# Ingress configuration
ingress:
  enabled: true
  className: "nginx"
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
  hosts:
    - host: my-webapp.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: my-webapp-tls
      hosts:
        - my-webapp.example.com

# Resource management
resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi

# Autoscaling
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

# Health checks
healthchecks:
  enabled: true
  liveness:
    httpGet:
      path: /health
      port: http
    initialDelaySeconds: 30
    periodSeconds: 10
    timeoutSeconds: 5
    failureThreshold: 3
  readiness:
    httpGet:
      path: /ready
      port: http
    initialDelaySeconds: 5
    periodSeconds: 5
    timeoutSeconds: 3
    failureThreshold: 3

# Persistence
persistence:
  enabled: true
  storageClassName: "fast-ssd"
  accessMode: ReadWriteOnce
  size: 10Gi
  mountPath: /app/data

# Environment variables
env:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  CACHE_TTL: "3600"

# Node selection
nodeSelector: {}
tolerations: []
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 100
      podAffinityTerm:
        labelSelector:
          matchExpressions:
          - key: app.kubernetes.io/name
            operator: In
            values:
            - my-webapp
        topologyKey: kubernetes.io/hostname

# Dependencies
postgresql:
  enabled: true
  auth:
    postgresPassword: "secure-password"
    database: "webapp_db"
  primary:
    persistence:
      enabled: true
      size: 50Gi

redis:
  enabled: true
  auth:
    enabled: true
    password: "redis-password"
  master:
    persistence:
      enabled: true
      size: 10Gi

# Monitoring
monitoring:
  enabled: true
  serviceMonitor:
    enabled: true
    interval: 30s
    path: /metrics
```

### Helper Templates (_helpers.tpl)

```yaml
# templates/_helpers.tpl
{{/*
Expand the name of the chart.
*/}}
{{- define "my-webapp.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "my-webapp.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "my-webapp.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "my-webapp.labels" -}}
helm.sh/chart: {{ include "my-webapp.chart" . }}
{{ include "my-webapp.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
app.kubernetes.io/part-of: {{ include "my-webapp.name" . }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "my-webapp.selectorLabels" -}}
app.kubernetes.io/name: {{ include "my-webapp.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Create the name of the service account to use
*/}}
{{- define "my-webapp.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "my-webapp.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}

{{/*
Database URL construction
*/}}
{{- define "my-webapp.databaseUrl" -}}
{{- if .Values.postgresql.enabled }}
{{- printf "postgresql://postgres:%s@%s-postgresql:5432/%s" .Values.postgresql.auth.postgresPassword (include "my-webapp.fullname" .) .Values.postgresql.auth.database }}
{{- else }}
{{- .Values.externalDatabase.url }}
{{- end }}
{{- end }}

{{/*
Redis URL construction
*/}}
{{- define "my-webapp.redisUrl" -}}
{{- if .Values.redis.enabled }}
{{- printf "redis://:%s@%s-redis-master:6379" .Values.redis.auth.password (include "my-webapp.fullname" .) }}
{{- else }}
{{- .Values.externalRedis.url }}
{{- end }}
{{- end }}
```

### Working with Helm Repositories

```bash
# Add popular repositories
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add nginx-stable https://helm.nginx.com/stable
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add jetstack https://charts.jetstack.io

# Update repositories
helm repo update

# Search for charts
helm search repo nginx
helm search repo postgresql --versions

# Show chart information
helm show chart bitnami/postgresql
helm show values bitnami/postgresql
helm show readme bitnami/postgresql

# Install from repository
helm install my-db bitnami/postgresql \
  --set auth.postgresPassword=secret123 \
  --set primary.persistence.size=100Gi

# Create your own repository (using GitHub Pages)
helm package my-webapp/
helm repo index . --url https://myorg.github.io/helm-charts/
```

### Chart Dependencies

```yaml
# Chart.yaml dependencies
dependencies:
  - name: postgresql
    version: "12.1.2"
    repository: "https://charts.bitnami.com/bitnami"
    condition: postgresql.enabled
    tags:
      - database
  - name: redis
    version: "17.3.14"
    repository: "https://charts.bitnami.com/bitnami"
    condition: redis.enabled
    tags:
      - cache
  - name: nginx
    version: "13.2.23"
    repository: "https://charts.bitnami.com/bitnami"
    condition: nginx.enabled
    alias: webserver
```

```bash
# Manage dependencies
helm dependency update my-webapp/
helm dependency build my-webapp/
helm dependency list my-webapp/

# Install with specific tags
helm install my-release ./my-webapp/ --set tags.database=true --set tags.cache=false
```

### Multi-Environment Management

```yaml
# values-development.yaml
replicaCount: 1
environment: development

image:
  tag: "dev-latest"

resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 100m
    memory: 128Mi

postgresql:
  primary:
    persistence:
      size: 10Gi

ingress:
  hosts:
    - host: my-webapp-dev.example.com
      paths:
        - path: /
          pathType: Prefix

autoscaling:
  enabled: false
```

```yaml
# values-staging.yaml
replicaCount: 2
environment: staging

image:
  tag: "v1.2.3-rc1"

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 250m
    memory: 256Mi

postgresql:
  primary:
    persistence:
      size: 50Gi

ingress:
  hosts:
    - host: my-webapp-staging.example.com
      paths:
        - path: /
          pathType: Prefix

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
```

```yaml
# values-production.yaml
replicaCount: 5
environment: production

image:
  tag: "v1.2.3"

resources:
  limits:
    cpu: 1000m
    memory: 1Gi
  requests:
    cpu: 500m
    memory: 512Mi

postgresql:
  primary:
    persistence:
      size: 200Gi

ingress:
  hosts:
    - host: my-webapp.example.com
      paths:
        - path: /
          pathType: Prefix

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 20

monitoring:
  enabled: true
```

```bash
# Deploy to different environments
helm install webapp-dev ./my-webapp/ -f values-development.yaml --namespace dev
helm install webapp-staging ./my-webapp/ -f values-staging.yaml --namespace staging
helm install webapp-prod ./my-webapp/ -f values-production.yaml --namespace production

# Upgrade releases
helm upgrade webapp-prod ./my-webapp/ -f values-production.yaml
helm upgrade webapp-dev ./my-webapp/ -f values-development.yaml --set image.tag=dev-abc123

# Rollback releases
helm rollback webapp-prod 1
helm history webapp-prod
```

## 🔧 Kustomize - Kubernetes Native Configuration Management

### Kustomize Architecture

```
┌─────────────────────────────────────────────────────────┐
│                 Kustomize Architecture                   │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐                                        │
│  │    Base     │                                        │
│  │ Resources   │                                        │
│  │             │                                        │
│  └─────────┬───┘                                        │
│            │                                            │
│  ┌─────────▼───┐  ┌─────────────┐  ┌─────────────┐     │
│  │    Dev      │  │   Staging   │  │ Production  │     │
│  │  Overlay    │  │   Overlay   │  │   Overlay   │     │
│  │             │  │             │  │             │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Kustomize Project Structure

```
kustomize-project/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── configmap.yaml
│   └── namespace.yaml
├── overlays/
│   ├── development/
│   │   ├── kustomization.yaml
│   │   ├── deployment-patch.yaml
│   │   └── dev-values.yaml
│   ├── staging/
│   │   ├── kustomization.yaml
│   │   ├── deployment-patch.yaml
│   │   └── staging-values.yaml
│   └── production/
│       ├── kustomization.yaml
│       ├── deployment-patch.yaml
│       ├── hpa.yaml
│       └── prod-values.yaml
└── components/
    ├── monitoring/
    │   ├── kustomization.yaml
    │   └── servicemonitor.yaml
    └── security/
        ├── kustomization.yaml
        └── networkpolicy.yaml
```

### Base Configuration

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

metadata:
  name: webapp-base

namespace: webapp

resources:
  - namespace.yaml
  - deployment.yaml
  - service.yaml
  - configmap.yaml

configMapGenerator:
  - name: webapp-config
    files:
      - app.properties
    options:
      disableNameSuffixHash: false

secretGenerator:
  - name: webapp-secret
    literals:
      - database-password=changeme
    type: Opaque

commonLabels:
  app: webapp
  version: v1.0.0

commonAnnotations:
  managed-by: kustomize
  
images:
  - name: webapp
    newName: myregistry/webapp
    newTag: v1.0.0
```

```yaml
# base/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: webapp
  labels:
    name: webapp
```

```yaml
# base/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  replicas: 3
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
        image: webapp:latest
        ports:
        - containerPort: 8080
        env:
        - name: APP_ENV
          value: "base"
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: webapp-secret
              key: database-password
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        volumeMounts:
        - name: config
          mountPath: /app/config
      volumes:
      - name: config
        configMap:
          name: webapp-config
```

```yaml
# base/service.yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
spec:
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP
```

### Development Overlay

```yaml
# overlays/development/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

metadata:
  name: webapp-dev

namespace: webapp-dev

resources:
  - ../../base

patchesStrategicMerge:
  - deployment-patch.yaml

configMapGenerator:
  - name: webapp-config
    behavior: merge
    literals:
      - LOG_LEVEL=debug
      - DEBUG_MODE=true

secretGenerator:
  - name: webapp-secret
    behavior: replace
    literals:
      - database-password=dev-password-123

namePrefix: dev-

commonLabels:
  environment: development
  tier: dev

images:
  - name: webapp
    newTag: dev-latest

replicas:
  - name: webapp
    count: 1
```

```yaml
# overlays/development/deployment-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  template:
    spec:
      containers:
      - name: webapp
        env:
        - name: APP_ENV
          value: "development"
        - name: LOG_LEVEL
          value: "debug"
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
```

### Production Overlay

```yaml
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

metadata:
  name: webapp-prod

namespace: webapp-prod

resources:
  - ../../base
  - hpa.yaml

patchesStrategicMerge:
  - deployment-patch.yaml

configMapGenerator:
  - name: webapp-config
    behavior: merge
    literals:
      - LOG_LEVEL=info
      - DEBUG_MODE=false
      - MAX_CONNECTIONS=1000

secretGenerator:
  - name: webapp-secret
    behavior: replace
    envs:
      - prod-secrets.env

namePrefix: prod-

commonLabels:
  environment: production
  tier: prod

commonAnnotations:
  monitoring.coreos.com/scrape: "true"

images:
  - name: webapp
    newTag: v1.0.0

replicas:
  - name: webapp
    count: 5
```

```yaml
# overlays/production/deployment-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
spec:
  template:
    spec:
      containers:
      - name: webapp
        env:
        - name: APP_ENV
          value: "production"
        - name: LOG_LEVEL
          value: "info"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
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
```

```yaml
# overlays/production/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: webapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: webapp
  minReplicas: 5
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
```

### Components for Reusable Features

```yaml
# components/monitoring/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Component

resources:
  - servicemonitor.yaml
```

```yaml
# components/monitoring/servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: webapp-metrics
spec:
  selector:
    matchLabels:
      app: webapp
  endpoints:
  - port: http
    interval: 30s
    path: /metrics
```

```yaml
# Using components in overlay
# overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# ... other configuration ...

components:
  - ../../components/monitoring
  - ../../components/security
```

### Advanced Kustomize Features

```yaml
# Advanced transformations
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# JSON 6902 patches
patchesJson6902:
  - target:
      version: v1
      kind: Deployment
      name: webapp
    path: json-patch.yaml

# Replacement transformations
replacements:
  - source:
      kind: ConfigMap
      name: app-config
      fieldPath: data.version
    targets:
      - select:
          kind: Deployment
          name: webapp
        fieldPaths:
          - spec.template.metadata.labels.version

# Custom generators
generators:
  - generator-config.yaml
```

### Kustomize Commands

```bash
# Build and preview
kustomize build overlays/development/
kustomize build overlays/production/

# Apply directly
kubectl apply -k overlays/development/
kubectl apply -k overlays/production/

# With kubectl built-in kustomize
kubectl apply -k https://github.com/myorg/k8s-configs/overlays/production

# Dry run
kubectl apply -k overlays/production/ --dry-run=client -o yaml

# Diff with current state
kubectl diff -k overlays/production/
```

## 🔄 Comparison: Helm vs Kustomize

### When to Use Helm

✅ **Use Helm when:**
- You need templating with complex logic and functions
- Managing application lifecycle (install, upgrade, rollback)
- Sharing packages with versioning and dependencies
- Working with third-party applications
- Need release management capabilities
- Complex conditional deployments

### When to Use Kustomize

✅ **Use Kustomize when:**
- You prefer declarative, overlay-based configuration
- Working primarily with your own applications
- Simple environment-specific customizations
- GitOps workflows with plain YAML
- Kubernetes-native approach without additional tools
- Patch-based modifications to existing resources

### Hybrid Approach

```yaml
# Use both together
# 1. Create base Helm chart
# 2. Use Kustomize for environment overlays

# kustomization.yaml using Helm output
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  # Generate from Helm chart
  - helm-output.yaml

patchesStrategicMerge:
  - environment-patches.yaml
```

```bash
# Generate YAML from Helm, then apply Kustomize
helm template my-release ./my-chart/ -f values-base.yaml > helm-output.yaml
kustomize build . | kubectl apply -f -
```

## 🚀 GitOps with Package Management

### ArgoCD with Helm

```yaml
# argocd-helm-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/helm-charts
    path: my-webapp
    targetRevision: HEAD
    helm:
      valueFiles:
        - values-production.yaml
      parameters:
        - name: image.tag
          value: v1.2.3
        - name: replicaCount
          value: "5"
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### ArgoCD with Kustomize

```yaml
# argocd-kustomize-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-kustomize
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    path: overlays/production
    targetRevision: HEAD
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## 🔧 Hands-on Lab: Multi-Environment Deployment

### Lab Objective
Create a complete package management solution using both Helm and Kustomize for a microservices application with multiple environments.

### Step 1: Create Helm Chart

```bash
# Create the chart structure
helm create webapp-chart
cd webapp-chart

# Customize Chart.yaml and values.yaml (use examples above)
# Create environment-specific values files
```

### Step 2: Deploy with Helm

```bash
# Create namespaces
kubectl create namespace webapp-dev
kubectl create namespace webapp-staging
kubectl create namespace webapp-prod

# Deploy to development
helm install webapp-dev ./webapp-chart \
  -f values-development.yaml \
  --namespace webapp-dev

# Deploy to staging
helm install webapp-staging ./webapp-chart \
  -f values-staging.yaml \
  --namespace webapp-staging

# Deploy to production
helm install webapp-prod ./webapp-chart \
  -f values-production.yaml \
  --namespace webapp-prod

# Verify deployments
helm list --all-namespaces
kubectl get all -n webapp-dev
kubectl get all -n webapp-staging
kubectl get all -n webapp-prod
```

### Step 3: Create Kustomize Structure

```bash
# Create kustomize project
mkdir kustomize-webapp
cd kustomize-webapp

# Create base and overlays (use examples above)
mkdir -p base
mkdir -p overlays/{development,staging,production}
mkdir -p components/{monitoring,security}
```

### Step 4: Deploy with Kustomize

```bash
# Deploy to different environments
kubectl apply -k overlays/development/
kubectl apply -k overlays/staging/
kubectl apply -k overlays/production/

# Verify kustomize deployments
kubectl get all -n webapp-dev
kubectl get all -n webapp-staging
kubectl get all -n webapp-prod
```

### Step 5: Test Application Updates

```bash
# Update Helm deployment
helm upgrade webapp-prod ./webapp-chart \
  -f values-production.yaml \
  --set image.tag=v1.2.4

# Update Kustomize deployment
cd overlays/production
kustomize edit set image webapp:v1.2.4
kubectl apply -k .

# Test rollback
helm rollback webapp-prod 1
```

### Validation Checklist

- [ ] Helm charts deploy successfully to all environments
- [ ] Kustomize overlays apply without errors
- [ ] Environment-specific configurations are correct
- [ ] Applications are accessible and healthy
- [ ] Updates and rollbacks work properly
- [ ] Resource limits and scaling are appropriate
- [ ] Monitoring and ingress are configured

## 📋 Package Management Best Practices

### Chart Development

1. **Versioning**: Use semantic versioning for charts and apps
2. **Documentation**: Maintain comprehensive README and NOTES.txt
3. **Testing**: Implement chart testing with helm test
4. **Security**: Scan charts for security vulnerabilities
5. **Validation**: Use helm lint and chart testing frameworks

### Values Management

1. **Defaults**: Provide sensible defaults in values.yaml
2. **Documentation**: Comment all values thoroughly
3. **Validation**: Use JSON schema for values validation
4. **Environment**: Keep environment-specific values separate
5. **Secrets**: Never store secrets in values files

### Repository Management

1. **Organization**: Structure repositories logically
2. **Access Control**: Implement proper RBAC
3. **Automation**: Use CI/CD for chart releases
4. **Backup**: Backup chart repositories
5. **Security**: Sign charts and verify signatures

### Kustomize Best Practices

1. **Base First**: Start with a solid base configuration
2. **Small Patches**: Keep patches minimal and focused
3. **Composition**: Use components for reusable features
4. **Testing**: Test overlays in isolation
5. **Documentation**: Document patch intentions

## 🔍 Troubleshooting Package Management

### Common Helm Issues

```bash
# Debug template rendering
helm template --debug webapp ./webapp-chart/

# Check release status
helm status webapp-prod
helm history webapp-prod

# Debug failed installations
helm get manifest webapp-prod
helm get values webapp-prod

# Template validation
helm lint ./webapp-chart/
```

### Common Kustomize Issues

```bash
# Validate kustomization
kustomize build overlays/production/ --validate

# Debug resource conflicts
kubectl apply -k overlays/production/ --dry-run=client -o yaml

# Check generated resources
kustomize build overlays/production/ | kubectl diff -f -
```

## 📝 Next Steps

Continue your Kubernetes journey with:

- [CI/CD and GitOps](./10-cicd-gitops.md) - Implement automated deployments
- [Cluster Administration](./11-cluster-administration.md) - Learn production cluster management

---

**💡 Key Takeaway**: Package management is essential for maintainable Kubernetes deployments. Choose Helm for complex templating and lifecycle management, Kustomize for declarative overlays, or use both together for maximum flexibility.