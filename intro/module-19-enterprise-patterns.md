# Module 19: Enterprise Patterns

> **Prerequisites**: Modules 1-18 (Fundamentals through Performance Optimization)  
> **Level**: Advanced to Expert  
> **Duration**: 4-6 hours  
> **Objective**: Master enterprise-grade Kubernetes patterns for production at scale

## Overview

Enterprise Kubernetes deployments require sophisticated patterns for multi-tenancy, governance, compliance, and architectural scalability. This module covers enterprise-grade strategies for operating Kubernetes in large organizations.

## Table of Contents

1. [Multi-Tenancy Strategies](#multi-tenancy-strategies)
2. [Governance and Policy Management](#governance-and-policy-management)
3. [Compliance and Audit](#compliance-and-audit)
4. [Enterprise Architecture Patterns](#enterprise-architecture-patterns)
5. [Platform Engineering](#platform-engineering)
6. [Service Mesh Enterprise](#service-mesh-enterprise)
7. [Enterprise Security](#enterprise-security)
8. [Troubleshooting](#troubleshooting)
9. [Hands-on Labs](#hands-on-labs)

---

## Multi-Tenancy Strategies

### Namespace-Based Multi-Tenancy

**Basic Namespace Isolation:**
```yaml
# tenant-namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: tenant-acme
  labels:
    tenant: acme
    tier: production
    cost-center: "12345"
  annotations:
    kubernetes.io/managed-by: "platform-team"
    tenant.io/owner: "acme-admin@company.com"
    tenant.io/billing-code: "ACME-PROD-001"
---
# Network Policy for Tenant Isolation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-acme-isolation
  namespace: tenant-acme
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: tenant-acme
    - namespaceSelector:
        matchLabels:
          name: shared-services
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: tenant-acme
    - namespaceSelector:
        matchLabels:
          name: shared-services
  - to: {}
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
```

**Resource Quotas and Limits:**
```yaml
# tenant-resource-quota.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-acme-quota
  namespace: tenant-acme
spec:
  hard:
    requests.cpu: "100"
    requests.memory: 200Gi
    limits.cpu: "200"
    limits.memory: 400Gi
    persistentvolumeclaims: "50"
    requests.storage: 1Ti
    pods: "100"
    services: "20"
    secrets: "50"
    configmaps: "50"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-acme-limits
  namespace: tenant-acme
spec:
  limits:
  - type: Container
    default:
      cpu: "1"
      memory: "2Gi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    min:
      cpu: "50m"
      memory: "64Mi"
    max:
      cpu: "8"
      memory: "16Gi"
  - type: Pod
    max:
      cpu: "16"
      memory: "32Gi"
  - type: PersistentVolumeClaim
    min:
      storage: "1Gi"
    max:
      storage: "100Gi"
```

### Virtual Cluster Multi-Tenancy

**vCluster Configuration:**
```yaml
# vcluster-tenant.yaml
apiVersion: helm.cattle.io/v1
kind: HelmChart
metadata:
  name: vcluster-acme
  namespace: vcluster-acme
spec:
  chart: vcluster
  repo: https://charts.loft.sh
  targetNamespace: vcluster-acme
  valuesContent: |
    vcluster:
      image: rancher/k3s:v1.28.2-k3s1
    
    syncer:
      extraArgs:
      - --out-kube-config-server=https://vcluster-acme.vcluster-acme.svc
      - --tls-san=vcluster-acme.vcluster-acme.svc
      
    storage:
      persistence: true
      size: 10Gi
      
    rbac:
      clusterRole:
        create: true
      role:
        extended: true
        
    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 2
        memory: 4Gi
        
    isolation:
      enabled: true
      networkPolicy: true
      podSecurityStandard: restricted
      
    telemetry:
      disabled: true
```

### Hierarchical Namespace Controller (HNC)

**HNC Setup:**
```yaml
# hnc-config.yaml
apiVersion: hnc.x-k8s.io/v1alpha2
kind: HNCConfiguration
metadata:
  name: config
spec:
  types:
  - apiVersion: v1
    kind: Secret
    mode: Propagate
  - apiVersion: v1
    kind: ConfigMap
    mode: Propagate
  - apiVersion: networking.k8s.io/v1
    kind: NetworkPolicy
    mode: Propagate
  - apiVersion: rbac.authorization.k8s.io/v1
    kind: Role
    mode: Propagate
  - apiVersion: rbac.authorization.k8s.io/v1
    kind: RoleBinding
    mode: Propagate
---
# Root namespace for tenant
apiVersion: v1
kind: Namespace
metadata:
  name: acme-root
  annotations:
    hnc.x-k8s.io/included-namespace: "true"
---
# Child namespaces inherit from root
apiVersion: v1
kind: Namespace
metadata:
  name: acme-dev
  annotations:
    hnc.x-k8s.io/subnamespace-of: acme-root
---
apiVersion: v1
kind: Namespace
metadata:
  name: acme-staging
  annotations:
    hnc.x-k8s.io/subnamespace-of: acme-root
---
apiVersion: v1
kind: Namespace
metadata:
  name: acme-prod
  annotations:
    hnc.x-k8s.io/subnamespace-of: acme-root
```

## Governance and Policy Management

### Open Policy Agent (OPA) Gatekeeper

**Gatekeeper Constraint Templates:**
```yaml
# required-labels-template.yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        properties:
          labels:
            type: array
            items:
              type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        
        violation[{"msg": msg}] {
          required := input.parameters.labels
          provided := input.review.object.metadata.labels
          missing := required[_]
          not provided[missing]
          msg := sprintf("Missing required label: %v", [missing])
        }
---
# Constraint instance
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: must-have-tenant-labels
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
      - apiGroups: [""]
        kinds: ["Service"]
  parameters:
    labels: ["tenant", "environment", "cost-center", "owner"]
```

**Resource Requirements Policy:**
```yaml
# resource-requirements-template.yaml
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8sresourcerequirements
spec:
  crd:
    spec:
      names:
        kind: K8sResourceRequirements
      validation:
        properties:
          exemptImages:
            type: array
            items:
              type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8sresourcerequirements
        
        violation[{"msg": msg}] {
          general_violation[{"msg": msg, "field": "containers"}]
        }
        
        violation[{"msg": msg}] {
          general_violation[{"msg": msg, "field": "initContainers"}]
        }
        
        general_violation[{"msg": msg, "field": field}] {
          container := input.review.object.spec[field][_]
          not is_exempt(container.image)
          not container.resources.requests.cpu
          msg := sprintf("Container %v is missing cpu requests", [container.name])
        }
        
        general_violation[{"msg": msg, "field": field}] {
          container := input.review.object.spec[field][_]
          not is_exempt(container.image)
          not container.resources.requests.memory
          msg := sprintf("Container %v is missing memory requests", [container.name])
        }
        
        is_exempt(image) {
          exempt_image := input.parameters.exemptImages[_]
          startswith(image, exempt_image)
        }
---
# Constraint
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sResourceRequirements
metadata:
  name: must-have-resource-requests
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
      - apiGroups: [""]
        kinds: ["Pod"]
  parameters:
    exemptImages:
      - "registry.k8s.io/"
      - "quay.io/prometheus/"
```

### Kyverno Policy Engine

**Kyverno Policies:**
```yaml
# kyverno-enterprise-policies.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: enterprise-security-standards
spec:
  validationFailureAction: enforce
  background: true
  rules:
  - name: check-pod-security-standards
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "Pod must run as non-root user"
      pattern:
        spec:
          securityContext:
            runAsNonRoot: true
          containers:
          - securityContext:
              allowPrivilegeEscalation: false
              readOnlyRootFilesystem: true
              capabilities:
                drop:
                - ALL
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: enterprise-resource-management
spec:
  validationFailureAction: enforce
  rules:
  - name: require-resource-requests
    match:
      any:
      - resources:
          kinds:
          - Deployment
          - StatefulSet
          - DaemonSet
    validate:
      message: "Resource requests are required"
      pattern:
        spec:
          template:
            spec:
              containers:
              - name: "*"
                resources:
                  requests:
                    memory: "?*"
                    cpu: "?*"
  - name: limit-resource-usage
    match:
      any:
      - resources:
          kinds:
          - Deployment
          - StatefulSet
    validate:
      message: "Resource limits cannot exceed 16 CPU and 32Gi memory"
      pattern:
        spec:
          template:
            spec:
              containers:
              - name: "*"
                resources:
                  limits:
                    memory: "<=32Gi"
                    cpu: "<=16"
---
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: generate-tenant-resources
spec:
  rules:
  - name: generate-network-policy
    match:
      any:
      - resources:
          kinds:
          - Namespace
    generate:
      kind: NetworkPolicy
      name: tenant-isolation
      namespace: "{{request.object.metadata.name}}"
      data:
        spec:
          podSelector: {}
          policyTypes:
          - Ingress
          - Egress
          ingress:
          - from:
            - namespaceSelector:
                matchLabels:
                  name: "{{request.object.metadata.name}}"
```

## Compliance and Audit

### CIS Benchmark Compliance

**Pod Security Standards:**
```yaml
# pod-security-standards.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: highly-restricted
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
---
# CIS Benchmark NetworkPolicy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: highly-restricted
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
---
# CIS Compliant Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cis-compliant-app
  namespace: highly-restricted
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cis-compliant-app
  template:
    metadata:
      labels:
        app: cis-compliant-app
    spec:
      serviceAccountName: restricted-sa
      securityContext:
        runAsNonRoot: true
        runAsUser: 65534
        fsGroup: 65534
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: app
        image: nginx:1.24-alpine
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: var-cache
          mountPath: /var/cache/nginx
        - name: var-run
          mountPath: /var/run
      volumes:
      - name: tmp
        emptyDir: {}
      - name: var-cache
        emptyDir: {}
      - name: var-run
        emptyDir: {}
```

### Compliance Scanning with Falco

**Falco Rules for Enterprise:**
```yaml
# falco-enterprise-rules.yaml
- rule: Privileged Container
  desc: Detect privileged containers
  condition: spawned_process and container and k8s_audit and ka.verb=create and ka.target.kind=pods and ka.req.pod.containers.privileged=true
  output: Privileged container created (user=%ka.user.name verb=%ka.verb pod=%ka.target.name container=%ka.req.pod.containers.name)
  priority: WARNING
  tags: [k8s, container, cis]

- rule: Container with Sensitive Mount
  desc: Detect containers with sensitive mounts
  condition: spawned_process and container and (fd.name startswith /etc/shadow or fd.name startswith /etc/passwd)
  output: Container accessing sensitive files (user=%user.name command=%proc.cmdline file=%fd.name)
  priority: HIGH
  tags: [filesystem, mitre_credential_access]

- rule: Kubernetes Client Tool Executed
  desc: Detect kubectl or similar tools
  condition: spawned_process and proc.name in (kubectl, crictl, ctr, nerdctl, runc)
  output: Kubernetes client tool executed (user=%user.name command=%proc.cmdline)
  priority: INFO
  tags: [k8s, admin_tools]

- rule: Package Management Process Launched
  desc: Detect package managers in containers
  condition: spawned_process and container and proc.name in (apt, apt-get, yum, rpm, dnf, zypper, pip, pip3, npm, yarn)
  output: Package management process launched in container (user=%user.name command=%proc.cmdline container=%container.name image=%container.image.repository)
  priority: WARNING
  tags: [package_mgmt, mitre_persistence]
```

### Audit Log Analysis

**Advanced Audit Policy:**
```yaml
# audit-policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:
# Log admin activities at RequestResponse level
- level: RequestResponse
  users: ["admin", "kubernetes-admin"]
  resources:
  - group: ""
    resources: ["*"]
  - group: "apps"
    resources: ["*"]
  - group: "extensions"
    resources: ["*"]

# Log service account token creation
- level: Request
  users: ["system:serviceaccount:kube-system:default"]
  verbs: ["create"]
  resources:
  - group: ""
    resources: ["serviceaccounts/token"]

# Log secret access
- level: Request
  resources:
  - group: ""
    resources: ["secrets"]
  verbs: ["get", "list", "watch"]

# Log RBAC changes
- level: RequestResponse
  resources:
  - group: "rbac.authorization.k8s.io"
    resources: ["*"]

# Log node status updates
- level: Request
  users: ["kubelet"]
  verbs: ["update", "patch"]
  resources:
  - group: ""
    resources: ["nodes/status"]

# Exclude low-level events
- level: None
  users: ["system:kube-proxy"]
  verbs: ["watch"]
  resources:
  - group: ""
    resources: ["endpoints", "services"]

# Exclude authenticated requests to certain non-resource endpoints
- level: None
  userGroups: ["system:authenticated"]
  nonResourceURLs:
  - "/api*" # Wildcard matching.
  - "/version"
  - "/healthz"
```

## Enterprise Architecture Patterns

### Platform as a Service (PaaS) Pattern

**Platform API Definition:**
```yaml
# platform-api-crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: applications.platform.company.com
spec:
  group: platform.company.com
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
              name:
                type: string
              runtime:
                type: string
                enum: ["java", "nodejs", "python", "go", "dotnet"]
              version:
                type: string
              replicas:
                type: integer
                minimum: 1
                maximum: 50
              resources:
                type: object
                properties:
                  cpu:
                    type: string
                  memory:
                    type: string
              environment:
                type: string
                enum: ["dev", "staging", "prod"]
              database:
                type: object
                properties:
                  type:
                    type: string
                    enum: ["postgresql", "mysql", "mongodb"]
                  version:
                    type: string
              monitoring:
                type: object
                properties:
                  enabled:
                    type: boolean
                  alerts:
                    type: boolean
          status:
            type: object
            properties:
              phase:
                type: string
                enum: ["Pending", "Ready", "Failed"]
              url:
                type: string
              databaseConnectionString:
                type: string
  scope: Namespaced
  names:
    plural: applications
    singular: application
    kind: Application
---
# Platform Application Example
apiVersion: platform.company.com/v1
kind: Application
metadata:
  name: user-service
  namespace: acme-prod
spec:
  name: user-service
  runtime: java
  version: "17"
  replicas: 3
  resources:
    cpu: "2"
    memory: "4Gi"
  environment: prod
  database:
    type: postgresql
    version: "15"
  monitoring:
    enabled: true
    alerts: true
```

**Platform Controller:**
```yaml
# platform-controller.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: platform-controller
  namespace: platform-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: platform-controller
  template:
    metadata:
      labels:
        app: platform-controller
    spec:
      serviceAccountName: platform-controller
      containers:
      - name: controller
        image: platform-controller:v1.0.0
        env:
        - name: CLUSTER_NAME
          value: "prod-cluster"
        - name: PLATFORM_DOMAIN
          value: "platform.company.com"
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: platform-controller
  namespace: platform-system
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: platform-controller
rules:
- apiGroups: ["platform.company.com"]
  resources: ["applications"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
- apiGroups: [""]
  resources: ["services", "configmaps", "secrets"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
```

### GitOps Enterprise Pattern

**Multi-Environment GitOps:**
```yaml
# argocd-app-of-apps.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: enterprise-apps
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://git.company.com/platform/applications
    targetRevision: HEAD
    path: environments
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
---
# Environment-specific application
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: user-service-prod
  namespace: argocd
spec:
  project: production
  source:
    repoURL: https://git.company.com/apps/user-service
    targetRevision: v1.2.3
    path: k8s/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: acme-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: false  # Manual approval for prod
    syncOptions:
    - CreateNamespace=true
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
---
# Production project with restrictions
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: Production applications
  sourceRepos:
  - 'https://git.company.com/apps/*'
  destinations:
  - namespace: 'acme-prod'
    server: https://kubernetes.default.svc
  - namespace: 'shared-services'
    server: https://kubernetes.default.svc
  clusterResourceWhitelist:
  - group: ''
    kind: Namespace
  namespaceResourceWhitelist:
  - group: 'apps'
    kind: Deployment
  - group: ''
    kind: Service
  - group: ''
    kind: ConfigMap
  roles:
  - name: production-admin
    description: Production admin access
    policies:
    - p, proj:production:production-admin, applications, *, production/*, allow
    groups:
    - company:platform-team
  - name: production-readonly
    description: Production read-only access
    policies:
    - p, proj:production:production-readonly, applications, get, production/*, allow
    groups:
    - company:developers
```

## Platform Engineering

### Internal Developer Platform (IDP)

**Developer Portal API:**
```yaml
# developer-portal-crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: services.backstage.io
spec:
  group: backstage.io
  versions:
  - name: v1alpha1
    served: true
    storage: true
    schema:
      openAPIV3Schema:
        type: object
        properties:
          spec:
            type: object
            properties:
              type:
                type: string
                enum: ["api", "website", "service", "library"]
              lifecycle:
                type: string
                enum: ["experimental", "production", "deprecated"]
              owner:
                type: string
              system:
                type: string
              dependsOn:
                type: array
                items:
                  type: string
              apis:
                type: array
                items:
                  type: string
  scope: Namespaced
  names:
    plural: services
    singular: service
    kind: Service
---
# Service Catalog Entry
apiVersion: backstage.io/v1alpha1
kind: Service
metadata:
  name: user-service
  namespace: platform-catalog
  annotations:
    backstage.io/source-location: url:https://git.company.com/apps/user-service
    backstage.io/techdocs-ref: dir:.
spec:
  type: service
  lifecycle: production
  owner: team-alpha
  system: user-management
  dependsOn:
    - database-postgresql
    - messaging-kafka
  apis:
    - user-api-v1
```

### Self-Service Infrastructure

**Infrastructure Templates:**
```yaml
# crossplane-composition.yaml
apiVersion: apiextensions.crossplane.io/v1
kind: Composition
metadata:
  name: enterprise-database
  labels:
    provider: aws
    service: rds
spec:
  compositeTypeRef:
    apiVersion: platform.company.com/v1alpha1
    kind: XDatabase
  resources:
  - name: rds-instance
    base:
      apiVersion: rds.aws.crossplane.io/v1alpha1
      kind: RDSInstance
      spec:
        forProvider:
          region: us-west-2
          dbInstanceClass: db.t3.medium
          engine: postgres
          engineVersion: "15.3"
          allocatedStorage: 100
          storageType: gp2
          storageEncrypted: true
          multiAZ: true
          backupRetentionPeriod: 7
          deletionProtection: true
          vpcSecurityGroupIds:
          - sg-database
        writeConnectionSecretsToRef:
          namespace: crossplane-system
    patches:
    - fromFieldPath: spec.parameters.size
      toFieldPath: spec.forProvider.dbInstanceClass
      transforms:
      - type: map
        map:
          small: db.t3.medium
          medium: db.t3.large
          large: db.t3.xlarge
    - fromFieldPath: spec.parameters.storage
      toFieldPath: spec.forProvider.allocatedStorage
    - fromFieldPath: metadata.name
      toFieldPath: spec.forProvider.dbName
---
# Database Claim
apiVersion: platform.company.com/v1alpha1
kind: XDatabase
metadata:
  name: user-service-db
  namespace: acme-prod
spec:
  parameters:
    size: medium
    storage: 200
    backup: true
  compositionRef:
    name: enterprise-database
  writeConnectionSecretsToRef:
    name: user-service-db-connection
    namespace: acme-prod
```

## Service Mesh Enterprise

### Istio Enterprise Configuration

**Multi-Cluster Service Mesh:**
```yaml
# istio-enterprise-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: istio
  namespace: istio-system
data:
  mesh: |
    defaultConfig:
      proxyStatsMatcher:
        inclusionRegexps:
        - ".*circuit_breakers.*"
        - ".*upstream_rq_retry.*"
        - ".*upstream_rq_pending.*"
        - ".*_cx_.*"
      gatewayTopology:
        numTrustedProxies: 2
      tracing:
        jaeger:
          address: jaeger-collector.istio-system:14268
        sampling: 1.0
      extensionProviders:
      - name: otel
        envoyOtelAls:
          service: opentelemetry-collector.istio-system.svc.cluster.local
          port: 4317
      - name: oauth2-proxy
        envoyExtAuthzHttp:
          service: oauth2-proxy.istio-system.svc.cluster.local
          port: 80
          pathPrefix: /oauth2
    trustDomain: company.local
    defaultProviders:
      metrics:
      - prometheus
      tracing:
      - jaeger
      accessLogging:
      - otel
---
# Enterprise Gateway
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: enterprise-gateway
  namespace: istio-system
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: enterprise-tls
    hosts:
    - "*.company.com"
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - "*.company.com"
    tls:
      httpsRedirect: true
---
# Enterprise Authorization Policy
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: enterprise-authz
  namespace: istio-system
spec:
  action: CUSTOM
  provider:
    name: oauth2-proxy
  rules:
  - from:
    - source:
        notPrincipals: ["cluster.local/ns/istio-system/sa/oauth2-proxy"]
    to:
    - operation:
        paths: ["/api/*"]
```

### Enterprise Service Mesh Policies

**mTLS and Security:**
```yaml
# enterprise-security-policies.yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: tenant-isolation
  namespace: acme-prod
spec:
  rules:
  - from:
    - source:
        namespaces: ["acme-prod", "shared-services"]
  - from:
    - source:
        principals: ["cluster.local/ns/istio-system/sa/istio-ingressgateway-service-account"]
---
# Rate limiting
apiVersion: networking.istio.io/v1alpha3
kind: EnvoyFilter
metadata:
  name: rate-limit-filter
  namespace: istio-system
spec:
  configPatches:
  - applyTo: HTTP_FILTER
    match:
      context: SIDECAR_INBOUND
      listener:
        filterChain:
          filter:
            name: "envoy.filters.network.http_connection_manager"
    patch:
      operation: INSERT_BEFORE
      value:
        name: envoy.filters.http.local_ratelimit
        typed_config:
          "@type": type.googleapis.com/udpa.type.v1.TypedStruct
          type_url: type.googleapis.com/envoy.extensions.filters.http.local_ratelimit.v3.LocalRateLimit
          value:
            stat_prefix: rate_limiter
            token_bucket:
              max_tokens: 10000
              tokens_per_fill: 1000
              fill_interval: 1s
```

## Enterprise Security

### Advanced RBAC Patterns

**Attribute-Based Access Control (ABAC):**
```yaml
# abac-webhook-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: abac-policy
  namespace: kube-system
data:
  policy.jsonl: |
    {"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "alice", "namespace": "acme-prod", "resource": "pods", "verb": "get"}}
    {"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"group": "platform-admins", "resource": "*", "verb": "*"}}
    {"apiVersion": "abac.authorization.kubernetes.io/v1beta1", "kind": "Policy", "spec": {"user": "*", "namespace": "kube-system", "resource": "*", "verb": "get", "readonly": true}}
---
# Advanced RBAC with conditions
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: tenant-admin
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "secrets"]
  verbs: ["*"]
  resourceNames: []
- apiGroups: ["apps"]
  resources: ["deployments", "replicasets"]
  verbs: ["*"]
- apiGroups: ["networking.k8s.io"]
  resources: ["networkpolicies"]
  verbs: ["get", "list", "create", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: tenant-admin-binding
  namespace: acme-prod
subjects:
- kind: User
  name: alice@company.com
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: tenant-admin
  apiGroup: rbac.authorization.k8s.io
```

### Zero Trust Security

**Pod Security Standards with OPA:**
```yaml
# zero-trust-policies.yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: zero-trust-pod-security
spec:
  validationFailureAction: enforce
  rules:
  - name: check-security-context
    match:
      any:
      - resources:
          kinds:
          - Pod
    validate:
      message: "Pod must implement zero-trust security"
      pattern:
        spec:
          securityContext:
            runAsNonRoot: true
            runAsUser: ">1000"
            fsGroup: ">1000"
            seccompProfile:
              type: RuntimeDefault
          containers:
          - securityContext:
              allowPrivilegeEscalation: false
              readOnlyRootFilesystem: true
              capabilities:
                drop:
                - ALL
                add:
                - NET_BIND_SERVICE
---
# Network segmentation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: zero-trust-segmentation
  namespace: acme-prod
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: acme-prod
    - namespaceSelector:
        matchLabels:
          name: shared-services
    - podSelector:
        matchLabels:
          security.company.com/trusted: "true"
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: acme-prod
  - to:
    - namespaceSelector:
        matchLabels:
          name: shared-services
  - to: {}
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
```

## Troubleshooting

### Common Enterprise Issues

**1. Multi-Tenancy Resource Conflicts:**
```bash
# Check resource quotas across tenants
kubectl get resourcequota --all-namespaces -o wide

# Analyze resource usage by tenant
kubectl top pods --all-namespaces --sort-by=cpu | grep acme-

# Check for quota violations
kubectl describe events --all-namespaces | grep -i quota

# Verify network policy isolation
kubectl exec -n acme-prod test-pod -- wget -qO- --timeout=5 service.other-tenant.svc.cluster.local
```

**2. Policy Violations:**
```bash
# Check Gatekeeper violations
kubectl get k8srequiredlabels.constraints.gatekeeper.sh/must-have-tenant-labels -o yaml

# View Kyverno policy reports
kubectl get cpol -o yaml | grep -A 10 violationCount

# Check admission controller logs
kubectl logs -n gatekeeper-system deployment/gatekeeper-controller-manager

# Test policy with dry-run
kubectl apply --dry-run=server -f test-deployment.yaml
```

**3. Service Mesh Issues:**
```bash
# Check Istio configuration
istioctl analyze --all-namespaces

# Verify mTLS status
istioctl authn tls-check pod-name.namespace.svc.cluster.local

# Check authorization policies
istioctl x authz check pod-name.namespace

# Debug proxy configuration
istioctl proxy-config cluster pod-name.namespace
```

### Enterprise Monitoring Queries

**Prometheus Queries for Enterprise:**
```promql
# Resource usage by tenant
sum(rate(container_cpu_usage_seconds_total[5m])) by (namespace) * 100

# Memory usage by tenant
sum(container_memory_working_set_bytes) by (namespace) / 1024/1024/1024

# Network policy violations
increase(networkpolicy_violations_total[1h])

# RBAC denials
increase(apiserver_audit_total{verb="create",objectRef_resource="pods",verb="create",code!~"2.."}[1h])

# Service mesh error rates
sum(rate(istio_requests_total{response_code!~"2.."}[5m])) by (destination_service_name, destination_service_namespace)

# Cross-tenant communication attempts
sum(rate(istio_requests_total[5m])) by (source_namespace, destination_namespace) and on() source_namespace != destination_namespace
```

## Hands-on Labs

### Lab 1: Multi-Tenant Platform Setup

**Objective**: Set up a multi-tenant platform with namespace isolation.

```bash
# Create tenant namespaces
kubectl create namespace tenant-alpha
kubectl create namespace tenant-beta

# Apply resource quotas
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-quota
  namespace: tenant-alpha
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "20"
EOF

# Set up network isolation
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-isolation
  namespace: tenant-alpha
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: tenant-alpha
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: tenant-alpha
  - to: {}
    ports:
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 443
EOF

# Test isolation
kubectl run test-pod --image=busybox --namespace=tenant-alpha -- sleep 3600
kubectl exec -n tenant-alpha test-pod -- nslookup kubernetes.default
```

### Lab 2: Enterprise Policy Enforcement

**Objective**: Implement enterprise-grade policy enforcement.

```bash
# Install Gatekeeper
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.14/deploy/gatekeeper.yaml

# Wait for deployment
kubectl wait --for=condition=Ready pods -l control-plane=controller-manager -n gatekeeper-system --timeout=300s

# Apply constraint template
kubectl apply -f - <<EOF
apiVersion: templates.gatekeeper.sh/v1beta1
kind: ConstraintTemplate
metadata:
  name: k8srequiredlabels
spec:
  crd:
    spec:
      names:
        kind: K8sRequiredLabels
      validation:
        properties:
          labels:
            type: array
            items:
              type: string
  targets:
    - target: admission.k8s.gatekeeper.sh
      rego: |
        package k8srequiredlabels
        violation[{"msg": msg}] {
          required := input.parameters.labels
          provided := input.review.object.metadata.labels
          missing := required[_]
          not provided[missing]
          msg := sprintf("Missing required label: %v", [missing])
        }
EOF

# Apply constraint
kubectl apply -f - <<EOF
apiVersion: constraints.gatekeeper.sh/v1beta1
kind: K8sRequiredLabels
metadata:
  name: must-have-tenant
spec:
  match:
    kinds:
      - apiGroups: ["apps"]
        kinds: ["Deployment"]
  parameters:
    labels: ["tenant", "environment"]
EOF

# Test policy violation
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-deployment
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: test
  template:
    metadata:
      labels:
        app: test
    spec:
      containers:
      - name: nginx
        image: nginx
EOF
```

### Lab 3: Service Mesh Security

**Objective**: Implement zero-trust networking with Istio.

```bash
# Install Istio
curl -L https://istio.io/downloadIstio | sh -
istioctl install --set values.defaultRevision=default -y

# Enable automatic sidecar injection
kubectl label namespace default istio-injection=enabled

# Apply strict mTLS
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: default
spec:
  mtls:
    mode: STRICT
EOF

# Deploy test applications
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sleep
spec:
  replicas: 1
  selector:
    matchLabels:
      app: sleep
  template:
    metadata:
      labels:
        app: sleep
    spec:
      containers:
      - name: sleep
        image: curlimages/curl
        command: ["/bin/sleep", "3650d"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpbin
spec:
  replicas: 1
  selector:
    matchLabels:
      app: httpbin
  template:
    metadata:
      labels:
        app: httpbin
    spec:
      containers:
      - name: httpbin
        image: kennethreitz/httpbin
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: httpbin
spec:
  ports:
  - port: 8000
    targetPort: 80
  selector:
    app: httpbin
EOF

# Test mTLS communication
kubectl exec "$(kubectl get pod -l app=sleep -o jsonpath={.items..metadata.name})" -c sleep -- curl -s http://httpbin:8000/ip

# Apply authorization policy
kubectl apply -f - <<EOF
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: httpbin-authz
spec:
  selector:
    matchLabels:
      app: httpbin
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/default/sa/default"]
  - to:
    - operation:
        methods: ["GET"]
EOF

# Test authorization
kubectl exec "$(kubectl get pod -l app=sleep -o jsonpath={.items..metadata.name})" -c sleep -- curl -s -o /dev/null -w "%{http_code}\n" http://httpbin:8000/get
```

## Summary

Enterprise Kubernetes patterns require sophisticated approaches to:

- **Multi-Tenancy**: Implement secure isolation between tenants
- **Governance**: Enforce policies and compliance requirements
- **Platform Engineering**: Build self-service developer experiences
- **Security**: Implement zero-trust architectures
- **Observability**: Monitor and audit enterprise workloads

Key enterprise considerations:
- Scalability across multiple teams and applications
- Compliance with regulatory requirements
- Cost optimization and resource governance
- Developer productivity and self-service capabilities
- Security and risk management

Next: [Module 20: Certification Preparation](module-20-certification-prep.md)

---

## Additional Resources

- [Kubernetes Multi-Tenancy Working Group](https://github.com/kubernetes-sigs/multi-tenancy)
- [OPA Gatekeeper Documentation](https://open-policy-agent.github.io/gatekeeper/)
- [Istio Enterprise Security Guide](https://istio.io/latest/docs/ops/best-practices/security/)
- [CNCF Platform Engineering Whitepaper](https://platformengineering.org/platform-tooling)
- [Kubernetes CIS Benchmark](https://www.cisecurity.org/benchmark/kubernetes)