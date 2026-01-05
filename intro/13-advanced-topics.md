# Advanced Topics

## 🎯 Learning Objectives

By the end of this module, you will:

- Master service mesh architecture and implementation with Istio
- Build and deploy custom Kubernetes operators
- Create and manage Custom Resource Definitions (CRDs)
- Implement multi-cluster management strategies
- Deploy applications to edge computing environments
- Understand advanced networking patterns and policies
- Implement advanced security patterns with zero-trust networking
- Master performance optimization techniques
- Build resilient distributed systems on Kubernetes
- Understand emerging Kubernetes technologies and patterns

## 🏗️ Architecture Overview

Advanced Kubernetes deployments involve multiple interconnected components working together to provide enterprise-grade capabilities.

```mermaid
graph TB
    subgraph "Multi-Cluster Management"
        MC[Multi-Cluster Controller]
        CF[Cluster Fleet]
        AC[Admiral Controller]
    end
    
    subgraph "Service Mesh Layer"
        IG[Istio Gateway]
        IC[Istio Control Plane]
        EP[Envoy Proxies]
    end
    
    subgraph "Custom Controllers"
        CO[Custom Operators]
        CRD[Custom Resources]
        CR[Custom Controllers]
    end
    
    subgraph "Edge Computing"
        EN[Edge Nodes]
        EW[Edge Workloads]
        EC[Edge Controllers]
    end
    
    subgraph "Advanced Networking"
        CNI[Advanced CNI]
        NP[Network Policies]
        SM[Security Mesh]
    end
    
    MC --> CF
    MC --> AC
    IG --> IC
    IC --> EP
    CO --> CRD
    CRD --> CR
    EN --> EW
    EW --> EC
    CNI --> NP
    NP --> SM
```

## 🕸️ Service Mesh with Istio

### Understanding Service Mesh Architecture

Service mesh provides a dedicated infrastructure layer for handling service-to-service communication, offering advanced traffic management, security, and observability features.

#### Core Components

```yaml
# istio-installation.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
metadata:
  name: control-plane
  namespace: istio-system
spec:
  components:
    pilot:
      k8s:
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
    ingressGateways:
    - name: istio-ingressgateway
      enabled: true
      k8s:
        service:
          type: LoadBalancer
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 2000m
            memory: 1024Mi
    egressGateways:
    - name: istio-egressgateway
      enabled: true
  values:
    global:
      meshID: mesh1
      multiCluster:
        clusterName: cluster1
      network: network1
    pilot:
      traceSampling: 1.0
      env:
        EXTERNAL_ISTIOD: false
```

### Installing and Configuring Istio

```bash
#!/bin/bash
# install-istio.sh

# Download and install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio
istioctl install --set values.defaultRevision=default -y

# Enable automatic sidecar injection
kubectl label namespace cloudmart istio-injection=enabled

# Verify installation
kubectl get pods -n istio-system
istioctl verify-install
```

### Advanced Traffic Management

```yaml
# traffic-management.yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: cloudmart-gateway
  namespace: cloudmart
spec:
  selector:
    istio: ingressgateway
  servers:
  - port:
      number: 80
      name: http
      protocol: HTTP
    hosts:
    - cloudmart.example.com
    tls:
      httpsRedirect: true
  - port:
      number: 443
      name: https
      protocol: HTTPS
    tls:
      mode: SIMPLE
      credentialName: cloudmart-tls
    hosts:
    - cloudmart.example.com

---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: cloudmart-vs
  namespace: cloudmart
spec:
  hosts:
  - cloudmart.example.com
  gateways:
  - cloudmart-gateway
  http:
  - match:
    - uri:
        prefix: /api/v2
    route:
    - destination:
        host: user-service
        subset: v2
      weight: 20
    - destination:
        host: user-service
        subset: v1
      weight: 80
    fault:
      delay:
        percentage:
          value: 0.1
        fixedDelay: 5s
    retries:
      attempts: 3
      perTryTimeout: 10s
  - match:
    - uri:
        prefix: /api
    route:
    - destination:
        host: api-gateway
        port:
          number: 80
    timeout: 30s
  - match:
    - uri:
        prefix: /
    route:
    - destination:
        host: frontend-service
        port:
          number: 80

---
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: user-service-dr
  namespace: cloudmart
spec:
  host: user-service
  trafficPolicy:
    loadBalancer:
      localityLbSetting:
        enabled: true
        distribute:
        - from: "region1/zone1/*"
          to:
            "region1/zone1/*": 80
            "region1/zone2/*": 20
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        http1MaxPendingRequests: 10
        maxRequestsPerConnection: 2
    circuitBreaker:
      consecutiveGatewayErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
    outlierDetection:
      consecutive5xxErrors: 5
      consecutiveGatewayErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
    trafficPolicy:
      portLevelSettings:
      - port:
          number: 8080
        connectionPool:
          tcp:
            maxConnections: 50
```

### Canary Deployments with Istio

```yaml
# canary-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: user-service-rollout
  namespace: cloudmart
spec:
  replicas: 10
  strategy:
    canary:
      canaryService: user-service-canary
      stableService: user-service-stable
      trafficRouting:
        istio:
          virtualService:
            name: user-service-vs
            routes:
            - primary
          destinationRule:
            name: user-service-dr
            canarySubsetName: canary
            stableSubsetName: stable
      steps:
      - setWeight: 10
      - pause: {duration: 2m}
      - setWeight: 20
      - pause: {duration: 2m}
      - analysis:
          templates:
          - templateName: success-rate
          args:
          - name: service-name
            value: user-service
      - setWeight: 50
      - pause: {duration: 5m}
      - setWeight: 100
      analysis:
        templates:
        - templateName: success-rate
        args:
        - name: service-name
          value: user-service
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        istio.io/rev: default
    spec:
      containers:
      - name: user-service
        image: cloudmart/user-service:v2.0.0
        ports:
        - containerPort: 8080

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: cloudmart
spec:
  args:
  - name: service-name
  metrics:
  - name: success-rate
    interval: 1m
    count: 5
    successCondition: result[0] >= 0.95
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc.cluster.local:9090
        query: |
          sum(irate(
            istio_requests_total{reporter="destination",destination_service_name="{{args.service-name}}",response_code!~"5.*"}[2m]
          )) / 
          sum(irate(
            istio_requests_total{reporter="destination",destination_service_name="{{args.service-name}}"}[2m]
          ))
```

### Istio Security Policies

```yaml
# istio-security.yaml
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: cloudmart
spec:
  mtls:
    mode: STRICT

---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: user-service-authz
  namespace: cloudmart
spec:
  selector:
    matchLabels:
      app: user-service
  rules:
  - from:
    - source:
        principals: ["cluster.local/ns/cloudmart/sa/api-gateway"]
    to:
    - operation:
        methods: ["GET", "POST"]
        paths: ["/api/users/*"]
  - from:
    - source:
        principals: ["cluster.local/ns/cloudmart/sa/admin"]
    to:
    - operation:
        methods: ["*"]

---
apiVersion: security.istio.io/v1beta1
kind: RequestAuthentication
metadata:
  name: jwt-auth
  namespace: cloudmart
spec:
  selector:
    matchLabels:
      app: api-gateway
  jwtRules:
  - issuer: "https://auth.cloudmart.com"
    jwksUri: "https://auth.cloudmart.com/.well-known/jwks.json"
    audiences:
    - "cloudmart-api"

---
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: require-jwt
  namespace: cloudmart
spec:
  selector:
    matchLabels:
      app: api-gateway
  rules:
  - from:
    - source:
        requestPrincipals: ["https://auth.cloudmart.com/*"]
    to:
    - operation:
        paths: ["/api/secure/*"]
```

## 🤖 Custom Operators and Controllers

### Understanding the Operator Pattern

Operators extend Kubernetes by automating the management of complex applications using custom controllers and Custom Resource Definitions (CRDs).

#### Creating a Database Operator

```go
// api/v1/database_types.go
package v1

import (
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// DatabaseSpec defines the desired state of Database
type DatabaseSpec struct {
    // Database engine (postgres, mysql, mongodb)
    Engine string `json:"engine"`
    
    // Version of the database engine
    Version string `json:"version"`
    
    // Storage size
    Storage string `json:"storage"`
    
    // Number of replicas
    Replicas int32 `json:"replicas,omitempty"`
    
    // Backup configuration
    Backup *BackupConfig `json:"backup,omitempty"`
    
    // Monitoring configuration
    Monitoring *MonitoringConfig `json:"monitoring,omitempty"`
}

type BackupConfig struct {
    // Backup schedule in cron format
    Schedule string `json:"schedule"`
    
    // Retention period
    Retention string `json:"retention"`
    
    // Storage location
    Storage string `json:"storage"`
}

type MonitoringConfig struct {
    // Enable monitoring
    Enabled bool `json:"enabled"`
    
    // Metrics endpoint
    MetricsPath string `json:"metricsPath,omitempty"`
}

// DatabaseStatus defines the observed state of Database
type DatabaseStatus struct {
    // Phase of the database (Pending, Running, Failed)
    Phase string `json:"phase,omitempty"`
    
    // Conditions
    Conditions []metav1.Condition `json:"conditions,omitempty"`
    
    // Connection information
    Connection *ConnectionInfo `json:"connection,omitempty"`
}

type ConnectionInfo struct {
    // Host
    Host string `json:"host"`
    
    // Port
    Port int32 `json:"port"`
    
    // Database name
    Database string `json:"database"`
    
    // Secret containing credentials
    CredentialsSecret string `json:"credentialsSecret"`
}

// +kubebuilder:object:root=true
// +kubebuilder:subresource:status
// +kubebuilder:resource:scope=Namespaced
// +kubebuilder:printcolumn:name="Engine",type="string",JSONPath=".spec.engine"
// +kubebuilder:printcolumn:name="Version",type="string",JSONPath=".spec.version"
// +kubebuilder:printcolumn:name="Phase",type="string",JSONPath=".status.phase"
// +kubebuilder:printcolumn:name="Age",type="date",JSONPath=".metadata.creationTimestamp"

// Database is the Schema for the databases API
type Database struct {
    metav1.TypeMeta   `json:",inline"`
    metav1.ObjectMeta `json:"metadata,omitempty"`

    Spec   DatabaseSpec   `json:"spec,omitempty"`
    Status DatabaseStatus `json:"status,omitempty"`
}

// +kubebuilder:object:root=true

// DatabaseList contains a list of Database
type DatabaseList struct {
    metav1.TypeMeta `json:",inline"`
    metav1.ListMeta `json:"metadata,omitempty"`
    Items           []Database `json:"items"`
}

func init() {
    SchemeBuilder.Register(&Database{}, &DatabaseList{})
}
```

```go
// controllers/database_controller.go
package controllers

import (
    "context"
    "fmt"
    "time"

    appsv1 "k8s.io/api/apps/v1"
    corev1 "k8s.io/api/core/v1"
    "k8s.io/apimachinery/pkg/api/errors"
    metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
    "k8s.io/apimachinery/pkg/runtime"
    "k8s.io/apimachinery/pkg/util/intstr"
    ctrl "sigs.k8s.io/controller-runtime"
    "sigs.k8s.io/controller-runtime/pkg/client"
    "sigs.k8s.io/controller-runtime/pkg/log"

    cloudmartv1 "github.com/cloudmart/database-operator/api/v1"
)

// DatabaseReconciler reconciles a Database object
type DatabaseReconciler struct {
    client.Client
    Scheme *runtime.Scheme
}

// +kubebuilder:rbac:groups=cloudmart.io,resources=databases,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups=cloudmart.io,resources=databases/status,verbs=get;update;patch
// +kubebuilder:rbac:groups=cloudmart.io,resources=databases/finalizers,verbs=update
// +kubebuilder:rbac:groups=apps,resources=deployments,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups="",resources=services,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups="",resources=secrets,verbs=get;list;watch;create;update;patch;delete
// +kubebuilder:rbac:groups="",resources=persistentvolumeclaims,verbs=get;list;watch;create;update;patch;delete

func (r *DatabaseReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    log := log.FromContext(ctx)

    // Fetch the Database instance
    database := &cloudmartv1.Database{}
    err := r.Get(ctx, req.NamespacedName, database)
    if err != nil {
        if errors.IsNotFound(err) {
            return ctrl.Result{}, nil
        }
        return ctrl.Result{}, err
    }

    // Handle deletion
    if database.DeletionTimestamp != nil {
        return r.handleDeletion(ctx, database)
    }

    // Ensure finalizer
    if !containsString(database.Finalizers, "database.cloudmart.io/finalizer") {
        database.Finalizers = append(database.Finalizers, "database.cloudmart.io/finalizer")
        return ctrl.Result{}, r.Update(ctx, database)
    }

    // Reconcile components
    if err := r.reconcileSecret(ctx, database); err != nil {
        return ctrl.Result{}, err
    }

    if err := r.reconcilePVC(ctx, database); err != nil {
        return ctrl.Result{}, err
    }

    if err := r.reconcileDeployment(ctx, database); err != nil {
        return ctrl.Result{}, err
    }

    if err := r.reconcileService(ctx, database); err != nil {
        return ctrl.Result{}, err
    }

    // Update status
    if err := r.updateStatus(ctx, database); err != nil {
        return ctrl.Result{}, err
    }

    return ctrl.Result{RequeueAfter: time.Minute * 5}, nil
}

func (r *DatabaseReconciler) reconcileSecret(ctx context.Context, database *cloudmartv1.Database) error {
    secret := &corev1.Secret{
        ObjectMeta: metav1.ObjectMeta{
            Name:      fmt.Sprintf("%s-credentials", database.Name),
            Namespace: database.Namespace,
        },
        StringData: map[string]string{
            "username": "cloudmart",
            "password": generatePassword(),
            "database": database.Name,
        },
    }

    if err := ctrl.SetControllerReference(database, secret, r.Scheme); err != nil {
        return err
    }

    return r.createOrUpdate(ctx, secret)
}

func (r *DatabaseReconciler) reconcileDeployment(ctx context.Context, database *cloudmartv1.Database) error {
    deployment := &appsv1.Deployment{
        ObjectMeta: metav1.ObjectMeta{
            Name:      database.Name,
            Namespace: database.Namespace,
        },
        Spec: appsv1.DeploymentSpec{
            Replicas: &database.Spec.Replicas,
            Selector: &metav1.LabelSelector{
                MatchLabels: map[string]string{
                    "app":      database.Name,
                    "managed":  "database-operator",
                },
            },
            Template: corev1.PodTemplateSpec{
                ObjectMeta: metav1.ObjectMeta{
                    Labels: map[string]string{
                        "app":     database.Name,
                        "managed": "database-operator",
                    },
                },
                Spec: corev1.PodSpec{
                    Containers: []corev1.Container{
                        {
                            Name:  database.Spec.Engine,
                            Image: fmt.Sprintf("%s:%s", database.Spec.Engine, database.Spec.Version),
                            Env: []corev1.EnvVar{
                                {
                                    Name: "POSTGRES_USER",
                                    ValueFrom: &corev1.EnvVarSource{
                                        SecretKeyRef: &corev1.SecretKeySelector{
                                            LocalObjectReference: corev1.LocalObjectReference{
                                                Name: fmt.Sprintf("%s-credentials", database.Name),
                                            },
                                            Key: "username",
                                        },
                                    },
                                },
                            },
                            Ports: []corev1.ContainerPort{
                                {
                                    ContainerPort: 5432,
                                    Protocol:      corev1.ProtocolTCP,
                                },
                            },
                            VolumeMounts: []corev1.VolumeMount{
                                {
                                    Name:      "data",
                                    MountPath: "/var/lib/postgresql/data",
                                },
                            },
                        },
                    },
                    Volumes: []corev1.Volume{
                        {
                            Name: "data",
                            VolumeSource: corev1.VolumeSource{
                                PersistentVolumeClaim: &corev1.PersistentVolumeClaimVolumeSource{
                                    ClaimName: fmt.Sprintf("%s-storage", database.Name),
                                },
                            },
                        },
                    },
                },
            },
        },
    }

    if err := ctrl.SetControllerReference(database, deployment, r.Scheme); err != nil {
        return err
    }

    return r.createOrUpdate(ctx, deployment)
}

func (r *DatabaseReconciler) SetupWithManager(mgr ctrl.Manager) error {
    return ctrl.NewControllerManagedBy(mgr).
        For(&cloudmartv1.Database{}).
        Owns(&appsv1.Deployment{}).
        Owns(&corev1.Service{}).
        Owns(&corev1.Secret{}).
        Owns(&corev1.PersistentVolumeClaim{}).
        Complete(r)
}
```

### Operator Deployment

```yaml
# database-operator.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database-operator-controller-manager
  namespace: database-operator-system
spec:
  replicas: 1
  selector:
    matchLabels:
      control-plane: controller-manager
  template:
    metadata:
      labels:
        control-plane: controller-manager
    spec:
      containers:
      - name: manager
        image: cloudmart/database-operator:v1.0.0
        command:
        - /manager
        args:
        - --leader-elect
        env:
        - name: WATCH_NAMESPACE
          value: ""
        resources:
          limits:
            cpu: 500m
            memory: 128Mi
          requests:
            cpu: 10m
            memory: 64Mi
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop:
            - ALL
          readOnlyRootFilesystem: true
          runAsNonRoot: true
      serviceAccountName: database-operator-controller-manager
      terminationGracePeriodSeconds: 10

---
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: databases.cloudmart.io
spec:
  group: cloudmart.io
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
              engine:
                type: string
                enum: ["postgres", "mysql", "mongodb"]
              version:
                type: string
              storage:
                type: string
              replicas:
                type: integer
                minimum: 1
                maximum: 5
                default: 1
              backup:
                type: object
                properties:
                  schedule:
                    type: string
                  retention:
                    type: string
                  storage:
                    type: string
              monitoring:
                type: object
                properties:
                  enabled:
                    type: boolean
                  metricsPath:
                    type: string
            required:
            - engine
            - version
            - storage
          status:
            type: object
            properties:
              phase:
                type: string
              conditions:
                type: array
                items:
                  type: object
              connection:
                type: object
                properties:
                  host:
                    type: string
                  port:
                    type: integer
                  database:
                    type: string
                  credentialsSecret:
                    type: string
    additionalPrinterColumns:
    - name: Engine
      type: string
      jsonPath: .spec.engine
    - name: Version
      type: string
      jsonPath: .spec.version
    - name: Phase
      type: string
      jsonPath: .status.phase
    - name: Age
      type: date
      jsonPath: .metadata.creationTimestamp
  scope: Namespaced
  names:
    plural: databases
    singular: database
    kind: Database
```

### Using Custom Resources

```yaml
# database-instances.yaml
apiVersion: cloudmart.io/v1
kind: Database
metadata:
  name: user-database
  namespace: cloudmart
spec:
  engine: postgres
  version: "13"
  storage: "20Gi"
  replicas: 2
  backup:
    schedule: "0 2 * * *"
    retention: "7d"
    storage: "s3://cloudmart-backups/databases"
  monitoring:
    enabled: true
    metricsPath: "/metrics"

---
apiVersion: cloudmart.io/v1
kind: Database
metadata:
  name: product-database
  namespace: cloudmart
spec:
  engine: mongodb
  version: "5.0"
  storage: "50Gi"
  replicas: 3
  backup:
    schedule: "0 3 * * *"
    retention: "30d"
    storage: "s3://cloudmart-backups/databases"
  monitoring:
    enabled: true
```

## 🌐 Multi-Cluster Management

### Cluster Fleet Management

```yaml
# admiral-install.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: admiral-system

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: admiral
  namespace: admiral-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: admiral
  template:
    metadata:
      labels:
        app: admiral
    spec:
      containers:
      - name: admiral
        image: admiralproj/admiral:v1.7.0
        env:
        - name: ADMIRAL_PARAMS
          value: |
            cluster_registries_namespace=admiral-system
            dependency_namespace_injection_enabled=true
            secret_resolver_config_path=/etc/admiral/resolver
        ports:
        - containerPort: 8080
        volumeMounts:
        - name: config
          mountPath: /etc/admiral
      volumes:
      - name: config
        configMap:
          name: admiral-config

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: admiral-config
  namespace: admiral-system
data:
  config.yaml: |
    clusters:
      - name: cluster-east
        endpoint: https://cluster-east.example.com
        region: us-east-1
      - name: cluster-west
        endpoint: https://cluster-west.example.com
        region: us-west-1
    sync_namespace: admiral-sync
    cache_refresh_duration: 5m
    cluster_registries_namespace: admiral-system
    dependency_namespace_injection_enabled: true
```

### Cross-Cluster Service Discovery

```yaml
# cross-cluster-services.yaml
apiVersion: admiral.io/v1alpha1
kind: GlobalTrafficPolicy
metadata:
  name: cloudmart-gtp
  namespace: admiral-system
spec:
  selector:
    identity: cloudmart
  policy:
  - dns_prefix: cloudmart
    match:
    - source_cluster: cluster-east
      destination_cluster: cluster-west
    - source_cluster: cluster-west
      destination_cluster: cluster-east
    traffic_policy:
      outlier_detection:
        base_ejection_time: 30s
        consecutive_gateway_errors: 5
        interval: 30s
        max_ejection_percent: 50
      load_balancer:
        simple: ROUND_ROBIN

---
apiVersion: admiral.io/v1alpha1
kind: ServiceEntry
metadata:
  name: cloudmart-se
  namespace: cloudmart
spec:
  hosts:
  - cloudmart.global
  ports:
  - number: 80
    name: http
    protocol: HTTP
  location: MESH_EXTERNAL
  resolution: DNS
  addresses:
  - 240.0.0.1
  endpoints:
  - address: user-service.cluster-east.local
    ports:
      http: 80
  - address: user-service.cluster-west.local
    ports:
      http: 80
```

### Multi-Cluster Application Deployment

```yaml
# multi-cluster-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cloudmart-multicluster
  namespace: argocd
spec:
  generators:
  - clusters:
      selector:
        matchLabels:
          environment: production
  template:
    metadata:
      name: '{{name}}-cloudmart'
    spec:
      project: default
      source:
        repoURL: https://github.com/cloudmart/k8s-manifests
        targetRevision: HEAD
        path: overlays/{{metadata.labels.region}}
      destination:
        server: '{{server}}'
        namespace: cloudmart
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
        - CreateNamespace=true

---
apiVersion: v1
kind: Secret
metadata:
  name: cluster-east-secret
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
    environment: production
    region: us-east-1
type: Opaque
stringData:
  name: cluster-east
  server: https://cluster-east.example.com
  config: |
    {
      "bearerToken": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
      "tlsClientConfig": {
        "insecure": false,
        "caData": "LS0tLS1CRUdJTi..."
      }
    }
```

## 🔄 Edge Computing with K3s

### Edge Node Setup

```yaml
# edge-node-config.yaml
apiVersion: v1
kind: Node
metadata:
  name: edge-node-retail-01
  labels:
    kubernetes.io/arch: arm64
    kubernetes.io/os: linux
    node-type: edge
    location: retail-store-01
    region: us-east-1
    zone: us-east-1a
  annotations:
    node.alpha.kubernetes.io/ttl: "0"
    node.cloudmart.io/edge-capabilities: "camera,sensors,gpu"

---
apiVersion: v1
kind: ConfigMap
metadata:
  name: edge-node-config
  namespace: kube-system
data:
  k3s-config.yaml: |
    write-kubeconfig-mode: "0644"
    tls-san:
      - "edge-node-retail-01.local"
    node-name: "edge-node-retail-01"
    node-label:
      - "node-type=edge"
      - "location=retail-store-01"
    node-taint:
      - "edge=true:NoSchedule"
    disable:
      - "traefik"
      - "servicelb"
      - "metrics-server"
    embedded-registry: true
```

### Edge Workload Deployment

```yaml
# edge-workloads.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: edge-data-collector
  namespace: edge-system
spec:
  selector:
    matchLabels:
      app: edge-data-collector
  template:
    metadata:
      labels:
        app: edge-data-collector
    spec:
      nodeSelector:
        node-type: edge
      tolerations:
      - key: edge
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: data-collector
        image: cloudmart/edge-data-collector:v1.0.0
        env:
        - name: NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: LOCATION
          valueFrom:
            fieldRef:
              fieldPath: metadata.annotations['node.cloudmart.io/location']
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: device-data
          mountPath: /dev/sensors
        - name: local-storage
          mountPath: /data
      volumes:
      - name: device-data
        hostPath:
          path: /dev/sensors
      - name: local-storage
        hostPath:
          path: /opt/edge-data

---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: edge-analytics
  namespace: edge-system
spec:
  replicas: 1
  selector:
    matchLabels:
      app: edge-analytics
  template:
    metadata:
      labels:
        app: edge-analytics
    spec:
      nodeSelector:
        node-type: edge
        node.cloudmart.io/edge-capabilities: gpu
      tolerations:
      - key: edge
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: analytics
        image: cloudmart/edge-analytics:v1.0.0
        resources:
          requests:
            nvidia.com/gpu: 1
            cpu: 1000m
            memory: 2Gi
          limits:
            nvidia.com/gpu: 1
            cpu: 2000m
            memory: 4Gi
        env:
        - name: GPU_ENABLED
          value: "true"
        - name: MODEL_PATH
          value: "/models/retail-analytics-v2.onnx"
        volumeMounts:
        - name: models
          mountPath: /models
        - name: tmp
          mountPath: /tmp
      volumes:
      - name: models
        configMap:
          name: ml-models
      - name: tmp
        emptyDir:
          sizeLimit: 1Gi
```

### Edge-to-Cloud Data Pipeline

```yaml
# edge-cloud-pipeline.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: edge-data-sync
  namespace: edge-system
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          nodeSelector:
            node-type: edge
          containers:
          - name: data-sync
            image: cloudmart/edge-sync:v1.0.0
            env:
            - name: CLOUD_ENDPOINT
              value: "https://api.cloudmart.com/edge-data"
            - name: NODE_ID
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
            - name: API_KEY
              valueFrom:
                secretKeyRef:
                  name: cloud-api-credentials
                  key: api-key
            command:
            - /bin/sh
            - -c
            - |
              # Compress and upload edge data
              cd /data
              tar -czf edge-data-$(date +%s).tar.gz *.json
              curl -X POST \
                -H "Authorization: Bearer $API_KEY" \
                -H "X-Node-ID: $NODE_ID" \
                -F "data=@edge-data-*.tar.gz" \
                $CLOUD_ENDPOINT
              rm -f edge-data-*.tar.gz *.json
            volumeMounts:
            - name: edge-data
              mountPath: /data
          volumes:
          - name: edge-data
            hostPath:
              path: /opt/edge-data
          restartPolicy: OnFailure

---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: edge-connectivity
  namespace: edge-system
spec:
  podSelector:
    matchLabels:
      tier: edge
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: monitoring
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to: []
    ports:
    - protocol: TCP
      port: 443
    - protocol: TCP
      port: 53
    - protocol: UDP
      port: 53
  - to:
    - podSelector:
        matchLabels:
          app: edge-data-collector
    ports:
    - protocol: TCP
      port: 9090
```

## 🧬 Advanced Networking Patterns

### CNI Plugin Configuration

```yaml
# advanced-cni-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cni-config
  namespace: kube-system
data:
  01-multus.conf: |
    {
      "cniVersion": "0.3.1",
      "name": "multus-cni-network",
      "type": "multus",
      "kubeconfig": "/etc/cni/net.d/multus.d/multus.kubeconfig",
      "delegates": [
        {
          "cniVersion": "0.3.1",
          "name": "default-cni-network",
          "plugins": [
            {
              "type": "flannel",
              "delegate": {
                "isDefaultGateway": true
              }
            },
            {
              "type": "portmap",
              "capabilities": {
                "portMappings": true
              }
            }
          ]
        }
      ]
    }

---
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: sriov-network
  namespace: cloudmart
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "sriov",
      "name": "sriov-network",
      "ipam": {
        "type": "host-local",
        "subnet": "10.56.217.0/24",
        "routes": [{
          "dst": "0.0.0.0/0"
        }],
        "gateway": "10.56.217.1"
      }
    }

---
apiVersion: k8s.cni.cncf.io/v1
kind: NetworkAttachmentDefinition
metadata:
  name: macvlan-network
  namespace: cloudmart
spec:
  config: |
    {
      "cniVersion": "0.3.1",
      "type": "macvlan",
      "master": "eth0",
      "mode": "bridge",
      "ipam": {
        "type": "host-local",
        "subnet": "192.168.1.0/24",
        "rangeStart": "192.168.1.200",
        "rangeEnd": "192.168.1.250",
        "gateway": "192.168.1.1"
      }
    }
```

### Advanced Network Policies

```yaml
# advanced-network-policies.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tier-based-isolation
  namespace: cloudmart
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
  ingress:
  # Frontend tier can receive traffic from ingress
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 80
    - protocol: TCP
      port: 443
    podSelector:
      matchLabels:
        tier: frontend
  
  # API tier can receive traffic from frontend
  - from:
    - podSelector:
        matchLabels:
          tier: frontend
    ports:
    - protocol: TCP
      port: 8080
    podSelector:
      matchLabels:
        tier: api
  
  # Database tier can receive traffic from API tier only
  - from:
    - podSelector:
        matchLabels:
          tier: api
    ports:
    - protocol: TCP
      port: 5432
    - protocol: TCP
      port: 6379
    - protocol: TCP
      port: 5672
    podSelector:
      matchLabels:
        tier: database
  
  egress:
  # All pods can access DNS
  - to: []
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
  
  # Frontend can access API tier
  - to:
    - podSelector:
        matchLabels:
          tier: api
    ports:
    - protocol: TCP
      port: 8080
    from:
    - podSelector:
        matchLabels:
          tier: frontend
  
  # API can access database tier
  - to:
    - podSelector:
        matchLabels:
          tier: database
    ports:
    - protocol: TCP
      port: 5432
    - protocol: TCP
      port: 6379
    - protocol: TCP
      port: 5672
    from:
    - podSelector:
        matchLabels:
          tier: api
  
  # Allow external HTTPS for API integrations
  - to: []
    ports:
    - protocol: TCP
      port: 443
    from:
    - podSelector:
        matchLabels:
          tier: api

---
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: l7-http-policy
  namespace: cloudmart
spec:
  endpointSelector:
    matchLabels:
      app: user-service
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: api-gateway
    toPorts:
    - ports:
      - port: "8080"
        protocol: TCP
      rules:
        http:
        - method: "GET"
          path: "/api/users/.*"
        - method: "POST"
          path: "/api/users"
          headers:
          - "Content-Type: application/json"
        - method: "PUT"
          path: "/api/users/[0-9]+"
        - method: "DELETE"
          path: "/api/users/[0-9]+"
          headers:
          - "Authorization: Bearer .*"

---
apiVersion: projectcalico.org/v3
kind: GlobalNetworkPolicy
metadata:
  name: deny-all-non-system-traffic
spec:
  order: 1000
  selector: projectcalico.org/namespace != "kube-system"
  types:
  - Ingress
  - Egress
  egress:
  # Allow all namespaces to communicate to DNS pods
  - action: Allow
    protocol: UDP
    destination:
      selector: k8s-app == "kube-dns"
      ports:
      - 53
```

## 🔧 Performance Optimization

### Resource Optimization

```yaml
# resource-optimization.yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: cloudmart-limits
  namespace: cloudmart
spec:
  limits:
  - type: Container
    default:
      cpu: "200m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    min:
      cpu: "50m"
      memory: "64Mi"
    max:
      cpu: "2000m"
      memory: "4Gi"
  - type: Pod
    max:
      cpu: "4000m"
      memory: "8Gi"
  - type: PersistentVolumeClaim
    min:
      storage: "1Gi"
    max:
      storage: "100Gi"

---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: cloudmart-quota
  namespace: cloudmart
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
    requests.storage: "100Gi"
    persistentvolumeclaims: "10"
    pods: "50"
    services: "20"
    secrets: "30"
    configmaps: "30"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority
value: 1000
globalDefault: false
description: "High priority class for critical applications"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
globalDefault: false
description: "Low priority class for batch jobs"
```

### Advanced Scheduling

```yaml
# advanced-scheduling.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: high-performance-app
  namespace: cloudmart
spec:
  replicas: 3
  selector:
    matchLabels:
      app: high-performance-app
  template:
    metadata:
      labels:
        app: high-performance-app
    spec:
      priorityClassName: high-priority
      schedulerName: my-scheduler
      
      # Node affinity
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
            - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values:
                - amd64
              - key: node-type
                operator: In
                values:
                - compute-optimized
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 80
            preference:
              matchExpressions:
              - key: instance-type
                operator: In
                values:
                - c5.xlarge
                - c5.2xlarge
          - weight: 50
            preference:
              matchExpressions:
              - key: zone
                operator: In
                values:
                - us-east-1a
        
        # Pod affinity
        podAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: app
                  operator: In
                  values:
                  - redis
              topologyKey: kubernetes.io/hostname
        
        # Pod anti-affinity
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - high-performance-app
            topologyKey: kubernetes.io/hostname
      
      # Tolerations
      tolerations:
      - key: dedicated
        operator: Equal
        value: compute-optimized
        effect: NoSchedule
      - key: gpu
        operator: Exists
        effect: NoSchedule
      
      # Topology spread constraints
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: zone
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: high-performance-app
      - maxSkew: 2
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: high-performance-app
      
      containers:
      - name: app
        image: cloudmart/high-performance-app:v1.0.0
        resources:
          requests:
            cpu: "1000m"
            memory: "2Gi"
            nvidia.com/gpu: 1
          limits:
            cpu: "2000m"
            memory: "4Gi"
            nvidia.com/gpu: 1
        env:
        - name: GOMAXPROCS
          valueFrom:
            resourceFieldRef:
              resource: limits.cpu
        - name: GOMEMLIMIT
          valueFrom:
            resourceFieldRef:
              resource: limits.memory
```

## 🚀 Hands-on Labs

### Lab 1: Deploy Service Mesh

**Objective**: Set up a complete service mesh for the CloudMart application.

```bash
#!/bin/bash
# lab1-service-mesh.sh

echo "🕸️ Setting up Service Mesh Lab"

# Install Istio
curl -L https://istio.io/downloadIstio | sh -
cd istio-*
export PATH=$PWD/bin:$PATH

# Install Istio with demo profile
istioctl install --set values.defaultRevision=default -y

# Enable sidecar injection
kubectl label namespace cloudmart istio-injection=enabled

# Deploy sample applications
kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml -n cloudmart
kubectl apply -f samples/bookinfo/networking/bookinfo-gateway.yaml -n cloudmart

# Verify installation
kubectl get pods -n istio-system
kubectl get gateway -n cloudmart

echo "✅ Service mesh setup complete!"
```

### Lab 2: Create Custom Operator

**Objective**: Build and deploy a custom database operator.

```bash
#!/bin/bash
# lab2-custom-operator.sh

echo "🤖 Creating Custom Operator Lab"

# Initialize operator project
operator-sdk init --domain=cloudmart.io --repo=github.com/cloudmart/database-operator

# Create API
operator-sdk create api --group=cloudmart --version=v1 --kind=Database --resource --controller

# Build and deploy
make docker-build docker-push IMG=cloudmart/database-operator:v1.0.0
make deploy IMG=cloudmart/database-operator:v1.0.0

# Test operator
kubectl apply -f config/samples/cloudmart_v1_database.yaml

# Verify
kubectl get databases
kubectl get pods -l app.kubernetes.io/created-by=database-operator

echo "✅ Custom operator lab complete!"
```

### Lab 3: Multi-Cluster Setup

**Objective**: Configure multi-cluster communication and workload distribution.

```bash
#!/bin/bash
# lab3-multi-cluster.sh

echo "🌐 Setting up Multi-Cluster Lab"

# Install Admiral
kubectl create namespace admiral-system
kubectl apply -f https://github.com/istio-ecosystem/admiral/releases/latest/download/admiral.yaml

# Register clusters
kubectl create secret generic cluster-east-secret \
  --from-literal=server=https://cluster-east.example.com \
  --from-literal=token=eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9... \
  -n admiral-system

kubectl label secret cluster-east-secret environment=production region=us-east-1

# Deploy multi-cluster application
kubectl apply -f multi-cluster-app.yaml

echo "✅ Multi-cluster setup complete!"
```

## 📊 Validation and Testing

### Comprehensive Testing Script

```bash
#!/bin/bash
# validate-advanced-topics.sh

echo "🧪 Validating Advanced Topics Implementation"

SCORE=0
MAX_SCORE=0

check_component() {
    local component=$1
    local check_command=$2
    
    echo -n "Checking $component... "
    MAX_SCORE=$((MAX_SCORE + 1))
    
    if eval "$check_command" &>/dev/null; then
        echo "✅ PASS"
        SCORE=$((SCORE + 1))
    else
        echo "❌ FAIL"
    fi
}

# Service Mesh
echo "🕸️ Service Mesh Components:"
check_component "Istio Control Plane" "kubectl get pods -n istio-system -l app=istiod --field-selector=status.phase=Running"
check_component "Istio Gateway" "kubectl get gateway -n cloudmart"
check_component "Virtual Services" "kubectl get virtualservice -n cloudmart"
check_component "Destination Rules" "kubectl get destinationrule -n cloudmart"

# Custom Resources
echo -e "\n🤖 Custom Resources:"
check_component "Database CRD" "kubectl get crd databases.cloudmart.io"
check_component "Database Instances" "kubectl get databases -n cloudmart"
check_component "Database Operator" "kubectl get deployment database-operator-controller-manager -n database-operator-system"

# Multi-Cluster
echo -e "\n🌐 Multi-Cluster:"
check_component "Admiral Controller" "kubectl get deployment admiral -n admiral-system"
check_component "Cluster Secrets" "kubectl get secrets -n admiral-system -l environment=production"

# Edge Computing
echo -e "\n🔄 Edge Computing:"
check_component "Edge Nodes" "kubectl get nodes -l node-type=edge"
check_component "Edge Workloads" "kubectl get daemonset edge-data-collector -n edge-system"

# Advanced Networking
echo -e "\n🌐 Advanced Networking:"
check_component "Network Policies" "kubectl get networkpolicy -n cloudmart"
check_component "CNI Configuration" "kubectl get configmap cni-config -n kube-system"

# Performance
echo -e "\n⚡ Performance:"
check_component "Priority Classes" "kubectl get priorityclass high-priority"
check_component "Resource Quotas" "kubectl get resourcequota -n cloudmart"
check_component "Limit Ranges" "kubectl get limitrange -n cloudmart"

# Calculate score
PERCENTAGE=$((SCORE * 100 / MAX_SCORE))

echo -e "\n🎯 Advanced Topics Assessment:"
echo "=============================="
echo "Score: $SCORE/$MAX_SCORE ($PERCENTAGE%)"

if [ $PERCENTAGE -ge 90 ]; then
    echo "🏆 EXCELLENT! You've mastered advanced Kubernetes topics!"
elif [ $PERCENTAGE -ge 80 ]; then
    echo "🥈 GREAT! Strong understanding of advanced concepts!"
elif [ $PERCENTAGE -ge 70 ]; then
    echo "🥉 GOOD! Good grasp of advanced patterns!"
else
    echo "📚 KEEP LEARNING! Review the failed components!"
fi

echo -e "\n🚀 Next Steps:"
echo "- Experiment with service mesh traffic policies"
echo "- Build more sophisticated operators"
echo "- Implement cross-cluster deployments"
echo "- Optimize application performance"
echo "- Explore emerging Kubernetes technologies"
```

## 📚 Additional Resources

### Recommended Reading

- [Istio Service Mesh Documentation](https://istio.io/docs/)
- [Operator SDK Guide](https://sdk.operatorframework.io/)
- [Kubernetes Multi-Cluster Guide](https://kubernetes.io/docs/concepts/cluster-administration/cluster-administration-overview/)
- [CNI Specification](https://github.com/containernetworking/cni)
- [Kubernetes Scheduling Framework](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)

### Community Projects

- [Istio](https://github.com/istio/istio) - Service mesh platform
- [Admiral](https://github.com/istio-ecosystem/admiral) - Multi-cluster service mesh
- [Operator Framework](https://github.com/operator-framework) - Toolkit for operators
- [Cilium](https://github.com/cilium/cilium) - eBPF-based networking
- [K3s](https://github.com/k3s-io/k3s) - Lightweight Kubernetes

## 📝 Next Steps

Continue your Kubernetes mastery with:

- [Troubleshooting and Debugging](./14-troubleshooting-debugging.md) - Advanced debugging techniques
- [Cloud Integration](./15-cloud-integration.md) - Cloud-specific patterns

---

**💡 Key Takeaway**: Advanced Kubernetes topics enable enterprise-grade deployments with sophisticated traffic management, custom automation, multi-cluster architectures, and edge computing capabilities. Master these concepts to build production-ready, scalable, and resilient distributed systems.