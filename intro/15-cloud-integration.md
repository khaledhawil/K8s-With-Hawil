# Cloud Integration

## 🎯 Learning Objectives

By the end of this module, you will:

- Master cloud-native Kubernetes services across AWS, Azure, and Google Cloud
- Implement multi-cloud and hybrid cloud strategies
- Leverage cloud-specific features for storage, networking, and compute
- Integrate with cloud identity and access management systems
- Implement cloud-native CI/CD pipelines and GitOps workflows
- Design disaster recovery and business continuity across cloud providers
- Optimize costs using cloud-specific features and pricing models
- Build portable applications that work across different cloud environments
- Implement cloud security best practices and compliance frameworks
- Create infrastructure as code for multi-cloud deployments

## 🌐 Cloud Kubernetes Landscape

### Major Cloud Providers Comparison

| Feature | AWS EKS | Azure AKS | Google GKE | 
|---------|---------|-----------|------------|
| **Managed Control Plane** | ✅ Free | ✅ Free | ✅ $0.10/hr |
| **Node Management** | EC2 Auto Scaling | Virtual Machine Scale Sets | Node Pools |
| **Networking** | VPC, ALB, NLB | Virtual Networks, Load Balancer | VPC, Cloud Load Balancing |
| **Storage** | EBS, EFS, FSx | Azure Disk, Azure Files | Persistent Disk, Filestore |
| **Identity** | IAM Roles for Service Accounts | Azure AD Workload Identity | Workload Identity |
| **Monitoring** | CloudWatch, X-Ray | Azure Monitor, Application Insights | Cloud Monitoring, Cloud Trace |
| **Registry** | ECR | ACR | GCR, Artifact Registry |
| **Serverless** | Fargate | Container Instances | Autopilot |

## ☁️ Amazon Web Services (AWS) EKS

### EKS Cluster Creation and Configuration

#### Infrastructure as Code with Terraform

```hcl
# eks-cluster.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

# VPC Configuration
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "${var.cluster_name}-vpc"
  cidr = "10.0.0.0/16"

  azs             = data.aws_availability_zones.available.names
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24", "10.0.3.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24", "10.0.103.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = true
  enable_dns_hostnames = true
  enable_dns_support = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = "1"
  }

  tags = {
    "kubernetes.io/cluster/${var.cluster_name}" = "shared"
  }
}

# EKS Cluster
resource "aws_eks_cluster" "main" {
  name     = var.cluster_name
  role_arn = aws_iam_role.cluster.arn
  version  = var.kubernetes_version

  vpc_config {
    subnet_ids              = module.vpc.private_subnets
    endpoint_private_access = true
    endpoint_public_access  = true
    public_access_cidrs     = var.cluster_endpoint_public_access_cidrs
  }

  encryption_config {
    provider {
      key_arn = aws_kms_key.eks.arn
    }
    resources = ["secrets"]
  }

  enabled_cluster_log_types = ["api", "audit", "authenticator", "controllerManager", "scheduler"]

  depends_on = [
    aws_iam_role_policy_attachment.cluster_AmazonEKSClusterPolicy,
    aws_cloudwatch_log_group.cluster,
  ]

  tags = var.tags
}

# EKS Node Groups
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-workers"
  node_role_arn   = aws_iam_role.node_group.arn
  subnet_ids      = module.vpc.private_subnets

  scaling_config {
    desired_size = var.node_group_desired_size
    max_size     = var.node_group_max_size
    min_size     = var.node_group_min_size
  }

  update_config {
    max_unavailable = 1
  }

  instance_types = var.node_instance_types
  capacity_type  = var.node_capacity_type

  launch_template {
    name    = aws_launch_template.node_group.name
    version = aws_launch_template.node_group.latest_version
  }

  depends_on = [
    aws_iam_role_policy_attachment.node_group_AmazonEKSWorkerNodePolicy,
    aws_iam_role_policy_attachment.node_group_AmazonEKS_CNI_Policy,
    aws_iam_role_policy_attachment.node_group_AmazonEC2ContainerRegistryReadOnly,
  ]

  tags = var.tags
}

# Spot Instance Node Group
resource "aws_eks_node_group" "spot" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.cluster_name}-spot-workers"
  node_role_arn   = aws_iam_role.node_group.arn
  subnet_ids      = module.vpc.private_subnets

  scaling_config {
    desired_size = var.spot_node_group_desired_size
    max_size     = var.spot_node_group_max_size
    min_size     = var.spot_node_group_min_size
  }

  instance_types = var.spot_instance_types
  capacity_type  = "SPOT"

  taint {
    key    = "spot"
    value  = "true"
    effect = "NO_SCHEDULE"
  }

  depends_on = [
    aws_iam_role_policy_attachment.node_group_AmazonEKSWorkerNodePolicy,
    aws_iam_role_policy_attachment.node_group_AmazonEKS_CNI_Policy,
    aws_iam_role_policy_attachment.node_group_AmazonEC2ContainerRegistryReadOnly,
  ]

  tags = merge(var.tags, {
    "k8s.io/cluster-autoscaler/node-template/taint/spot" = "true:NoSchedule"
  })
}

# Fargate Profile
resource "aws_eks_fargate_profile" "main" {
  cluster_name           = aws_eks_cluster.main.name
  fargate_profile_name   = "${var.cluster_name}-fargate"
  pod_execution_role_arn = aws_iam_role.fargate_pod.arn
  subnet_ids             = module.vpc.private_subnets

  selector {
    namespace = "fargate"
  }

  selector {
    namespace = "kube-system"
    labels = {
      "k8s-app" = "kube-dns"
    }
  }

  depends_on = [
    aws_iam_role_policy_attachment.fargate_pod_AmazonEKSFargatePodExecutionRolePolicy,
  ]

  tags = var.tags
}
```

#### EKS Add-ons Configuration

```yaml
# eks-addons.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: aws-auth
  namespace: kube-system
data:
  mapRoles: |
    - rolearn: arn:aws:iam::ACCOUNT-ID:role/NodeInstanceRole
      username: system:node:{{EC2PrivateDNSName}}
      groups:
        - system:bootstrappers
        - system:nodes
    - rolearn: arn:aws:iam::ACCOUNT-ID:role/EKSFargateRole
      username: system:node:{{SessionName}}
      groups:
        - system:bootstrappers
        - system:nodes
        - system:node-proxier
  mapUsers: |
    - userarn: arn:aws:iam::ACCOUNT-ID:user/admin
      username: admin
      groups:
        - system:masters

---
# AWS Load Balancer Controller
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: aws-load-balancer-controller
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://aws.github.io/eks-charts
    chart: aws-load-balancer-controller
    targetRevision: 1.6.2
    helm:
      parameters:
      - name: clusterName
        value: cloudmart-prod
      - name: serviceAccount.create
        value: "false"
      - name: serviceAccount.name
        value: aws-load-balancer-controller
      - name: region
        value: us-west-2
      - name: vpcId
        value: vpc-0123456789abcdef0
  destination:
    server: https://kubernetes.default.svc
    namespace: kube-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true

---
# EBS CSI Driver
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: aws-ebs-csi-driver
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://kubernetes-sigs.github.io/aws-ebs-csi-driver
    chart: aws-ebs-csi-driver
    targetRevision: 2.24.0
    helm:
      parameters:
      - name: controller.serviceAccount.create
        value: "false"
      - name: controller.serviceAccount.name
        value: ebs-csi-controller-sa
  destination:
    server: https://kubernetes.default.svc
    namespace: kube-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

#### AWS-Specific Workload Examples

```yaml
# aws-workloads.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudmart-web
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cloudmart-web
  template:
    metadata:
      labels:
        app: cloudmart-web
      annotations:
        # AWS X-Ray tracing
        sidecar.jaegertracing.io/inject: "true"
    spec:
      serviceAccountName: cloudmart-web-sa
      nodeSelector:
        kubernetes.io/arch: amd64
        karpenter.sh/capacity-type: on-demand
      tolerations:
      - key: spot
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: web
        image: 123456789012.dkr.ecr.us-west-2.amazonaws.com/cloudmart/web:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: AWS_REGION
          value: us-west-2
        - name: RDS_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: rds-credentials
              key: endpoint
        - name: S3_BUCKET
          value: cloudmart-prod-assets
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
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
  name: cloudmart-web-service
  namespace: production
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
    service.beta.kubernetes.io/aws-load-balancer-cross-zone-load-balancing-enabled: "true"
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: "http"
    service.beta.kubernetes.io/aws-load-balancer-healthcheck-path: "/health"
    service.beta.kubernetes.io/aws-load-balancer-ssl-cert: "arn:aws:acm:us-west-2:123456789012:certificate/abcd1234-5678-90ab-cdef-1234567890ab"
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "https"
spec:
  selector:
    app: cloudmart-web
  ports:
  - name: http
    port: 80
    targetPort: 8080
  - name: https
    port: 443
    targetPort: 8080
  type: LoadBalancer

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cloudmart-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-west-2:123456789012:certificate/abcd1234-5678-90ab-cdef-1234567890ab
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    alb.ingress.kubernetes.io/healthcheck-path: /health
    alb.ingress.kubernetes.io/load-balancer-attributes: idle_timeout.timeout_seconds=60
spec:
  rules:
  - host: cloudmart.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: cloudmart-web-service
            port:
              number: 80
```

### AWS Storage Integration

```yaml
# aws-storage.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: gp3-encrypted
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  iops: "3000"
  throughput: "125"
  encrypted: "true"
  kmsKeyId: arn:aws:kms:us-west-2:123456789012:key/abcd1234-5678-90ab-cdef-1234567890ab
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-sc
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0
  directoryPerms: "700"
  gidRangeStart: "1000"
  gidRangeEnd: "2000"
  basePath: "/dynamic_provisioning"

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-storage
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: efs-sc
  resources:
    requests:
      storage: 100Gi

---
# Database with EBS volumes
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: production
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        env:
        - name: POSTGRES_DB
          value: cloudmart
        - name: POSTGRES_USER
          value: cloudmart
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-credentials
              key: password
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-storage
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            cpu: 500m
            memory: 1Gi
          limits:
            cpu: 1000m
            memory: 2Gi
  volumeClaimTemplates:
  - metadata:
      name: postgres-storage
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: gp3-encrypted
      resources:
        requests:
          storage: 50Gi
```

## 🔷 Microsoft Azure (AKS)

### AKS Cluster with Azure Resource Manager

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "clusterName": {
      "type": "string",
      "defaultValue": "cloudmart-aks",
      "metadata": {
        "description": "The name of the Managed Cluster resource."
      }
    },
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]",
      "metadata": {
        "description": "The location of the Managed Cluster resource."
      }
    },
    "dnsPrefix": {
      "type": "string",
      "metadata": {
        "description": "Optional DNS prefix to use with hosted Kubernetes API server FQDN."
      }
    },
    "nodeCount": {
      "type": "int",
      "defaultValue": 3,
      "minValue": 1,
      "maxValue": 50,
      "metadata": {
        "description": "The number of nodes for the cluster."
      }
    },
    "nodeVMSize": {
      "type": "string",
      "defaultValue": "Standard_D4s_v3",
      "metadata": {
        "description": "The size of the Virtual Machine."
      }
    },
    "kubernetesVersion": {
      "type": "string",
      "defaultValue": "1.28.3",
      "metadata": {
        "description": "The version of Kubernetes."
      }
    }
  },
  "variables": {
    "identityName": "[concat(parameters('clusterName'), '-identity')]"
  },
  "resources": [
    {
      "type": "Microsoft.ManagedIdentity/userAssignedIdentities",
      "apiVersion": "2023-01-31",
      "name": "[variables('identityName')]",
      "location": "[parameters('location')]"
    },
    {
      "type": "Microsoft.ContainerService/managedClusters",
      "apiVersion": "2023-09-02-preview",
      "name": "[parameters('clusterName')]",
      "location": "[parameters('location')]",
      "dependsOn": [
        "[resourceId('Microsoft.ManagedIdentity/userAssignedIdentities', variables('identityName'))]"
      ],
      "identity": {
        "type": "UserAssigned",
        "userAssignedIdentities": {
          "[resourceId('Microsoft.ManagedIdentity/userAssignedIdentities', variables('identityName'))]": {}
        }
      },
      "properties": {
        "dnsPrefix": "[parameters('dnsPrefix')]",
        "kubernetesVersion": "[parameters('kubernetesVersion')]",
        "enableRBAC": true,
        "fqdnSubdomain": null,
        "agentPoolProfiles": [
          {
            "name": "system",
            "count": "[parameters('nodeCount')]",
            "vmSize": "[parameters('nodeVMSize')]",
            "osType": "Linux",
            "osDiskSizeGB": 128,
            "osDiskType": "Managed",
            "kubeletDiskType": "OS",
            "mode": "System",
            "type": "VirtualMachineScaleSets",
            "availabilityZones": [
              "1",
              "2",
              "3"
            ],
            "enableAutoScaling": true,
            "minCount": 1,
            "maxCount": 10,
            "upgradeSettings": {
              "maxSurge": "33%"
            }
          },
          {
            "name": "user",
            "count": 3,
            "vmSize": "Standard_D4s_v3",
            "osType": "Linux",
            "osDiskSizeGB": 128,
            "mode": "User",
            "type": "VirtualMachineScaleSets",
            "availabilityZones": [
              "1",
              "2",
              "3"
            ],
            "enableAutoScaling": true,
            "minCount": 0,
            "maxCount": 20,
            "scaleSetPriority": "Regular",
            "nodeLabels": {
              "workload": "application"
            }
          },
          {
            "name": "spot",
            "count": 2,
            "vmSize": "Standard_D4s_v3",
            "osType": "Linux",
            "osDiskSizeGB": 128,
            "mode": "User",
            "type": "VirtualMachineScaleSets",
            "availabilityZones": [
              "1",
              "2",
              "3"
            ],
            "enableAutoScaling": true,
            "minCount": 0,
            "maxCount": 50,
            "scaleSetPriority": "Spot",
            "scaleSetEvictionPolicy": "Delete",
            "spotMaxPrice": -1,
            "nodeLabels": {
              "workload": "batch"
            },
            "nodeTaints": [
              "spot=true:NoSchedule"
            ]
          }
        ],
        "networkProfile": {
          "networkPlugin": "azure",
          "serviceCidr": "10.0.0.0/16",
          "dnsServiceIP": "10.0.0.10",
          "dockerBridgeCidr": "172.17.0.1/16",
          "loadBalancerSku": "Standard",
          "outboundType": "loadBalancer"
        },
        "addonProfiles": {
          "httpApplicationRouting": {
            "enabled": false
          },
          "azureKeyvaultSecretsProvider": {
            "enabled": true,
            "config": {
              "enableSecretRotation": "true",
              "rotationPollInterval": "2m"
            }
          },
          "azurepolicy": {
            "enabled": true
          },
          "omsAgent": {
            "enabled": true,
            "config": {
              "logAnalyticsWorkspaceResourceID": "[resourceId('Microsoft.OperationalInsights/workspaces', 'cloudmart-logs')]"
            }
          }
        },
        "autoUpgradeProfile": {
          "upgradeChannel": "stable"
        },
        "disableLocalAccounts": true,
        "aadProfile": {
          "managed": true,
          "enableAzureRBAC": true
        }
      }
    }
  ]
}
```

### Azure-Specific Workloads

```yaml
# azure-workloads.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudmart-azure
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cloudmart-azure
  template:
    metadata:
      labels:
        app: cloudmart-azure
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: cloudmart-workload-identity
      nodeSelector:
        kubernetes.io/os: linux
        agentpool: user
      tolerations:
      - key: spot
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: app
        image: cloudmartacr.azurecr.io/cloudmart/app:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: AZURE_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: azure-identity
              key: client-id
        - name: AZURE_COSMOS_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: cosmos-credentials
              key: endpoint
        - name: AZURE_STORAGE_ACCOUNT
          value: cloudmartstorage
        - name: AZURE_SERVICE_BUS_NAMESPACE
          value: cloudmart-servicebus
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: azure-keyvault
          mountPath: /mnt/secrets
          readOnly: true
      volumes:
      - name: azure-keyvault
        csi:
          driver: secrets-store.csi.k8s.io
          readOnly: true
          volumeAttributes:
            secretProviderClass: cloudmart-secrets

---
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: cloudmart-secrets
  namespace: production
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    useVMManagedIdentity: "false"
    userAssignedIdentityID: "12345678-1234-1234-1234-123456789012"
    keyvaultName: "cloudmart-keyvault"
    cloudName: ""
    objects: |
      array:
        - |
          objectName: database-password
          objectType: secret
          objectVersion: ""
        - |
          objectName: api-key
          objectType: secret
          objectVersion: ""
        - |
          objectName: ssl-cert
          objectType: cert
          objectVersion: ""
  secretObjects:
  - secretName: database-credentials
    type: Opaque
    data:
    - objectName: database-password
      key: password

---
apiVersion: v1
kind: Service
metadata:
  name: cloudmart-azure-service
  namespace: production
  annotations:
    service.beta.kubernetes.io/azure-load-balancer-internal: "false"
    service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path: /health
spec:
  selector:
    app: cloudmart-azure
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cloudmart-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: azure/application-gateway
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
    appgw.ingress.kubernetes.io/connection-draining: "true"
    appgw.ingress.kubernetes.io/connection-draining-timeout: "30"
    appgw.ingress.kubernetes.io/health-probe-path: /health
spec:
  tls:
  - hosts:
    - cloudmart.azure.com
    secretName: cloudmart-tls
  rules:
  - host: cloudmart.azure.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: cloudmart-azure-service
            port:
              number: 80
```

### Azure Storage Integration

```yaml
# azure-storage.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-disk-premium-ssd-v2
provisioner: disk.csi.azure.com
parameters:
  skuName: PremiumV2_LRS
  cachingmode: ReadOnly
  diskIOPSReadWrite: "3000"
  diskMBpsReadWrite: "125"
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: azure-file-premium
provisioner: file.csi.azure.com
parameters:
  skuName: Premium_LRS
  protocol: SMB
mountOptions:
  - dir_mode=0777
  - file_mode=0777
  - uid=0
  - gid=0
  - mfsymlinks
  - cache=strict
  - actimeo=30
volumeBindingMode: Immediate
allowVolumeExpansion: true

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-files
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: azure-file-premium
  resources:
    requests:
      storage: 100Gi

---
# CosmosDB Integration
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cosmosdb-app
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cosmosdb-app
  template:
    metadata:
      labels:
        app: cosmosdb-app
        azure.workload.identity/use: "true"
    spec:
      serviceAccountName: cosmosdb-workload-identity
      containers:
      - name: app
        image: cloudmartacr.azurecr.io/cosmosdb-app:v1.0.0
        env:
        - name: COSMOS_ENDPOINT
          valueFrom:
            secretKeyRef:
              name: cosmos-connection
              key: endpoint
        - name: COSMOS_KEY
          valueFrom:
            secretKeyRef:
              name: cosmos-connection
              key: primary-key
        - name: COSMOS_DATABASE
          value: cloudmart
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

## 🟦 Google Cloud Platform (GKE)

### GKE Cluster Configuration

```yaml
# gke-cluster.yaml
apiVersion: container.v1
kind: Cluster
metadata:
  name: cloudmart-gke
  zone: us-central1-a
spec:
  description: "CloudMart production GKE cluster"
  initialNodeCount: 3
  
  # Cluster configuration
  network: projects/PROJECT_ID/global/networks/default
  subnetwork: projects/PROJECT_ID/regions/us-central1/subnetworks/default
  
  # IP allocation policy
  ipAllocationPolicy:
    useIpAliases: true
    clusterSecondaryRangeName: gke-pods
    servicesSecondaryRangeName: gke-services
  
  # Node configuration
  nodeConfig:
    machineType: e2-standard-4
    diskSizeGb: 100
    diskType: pd-ssd
    imageType: COS_CONTAINERD
    
    # Security
    serviceAccount: cloudmart-gke-sa@PROJECT_ID.iam.gserviceaccount.com
    oauthScopes:
    - https://www.googleapis.com/auth/cloud-platform
    
    # Workload Identity
    workloadMetadataConfig:
      mode: GKE_METADATA
    
    # Shielded nodes
    shieldedInstanceConfig:
      enableSecureBoot: true
      enableIntegrityMonitoring: true
    
    # Preemptible nodes
    preemptible: false
    
    # Labels
    labels:
      environment: production
      team: platform
    
    # Taints
    taints:
    - key: "dedicated"
      value: "production"
      effect: "NO_SCHEDULE"
  
  # Add-ons
  addonsConfig:
    httpLoadBalancing:
      disabled: false
    horizontalPodAutoscaling:
      disabled: false
    networkPolicyConfig:
      disabled: false
    istioConfig:
      disabled: false
      auth: AUTH_MUTUAL_TLS
    dnsCacheConfig:
      enabled: true
    gcePersistentDiskCsiDriverConfig:
      enabled: true
    gkeBackupAgentConfig:
      enabled: true
  
  # Network policy
  networkPolicy:
    enabled: true
    provider: CALICO
  
  # Workload Identity
  workloadIdentityConfig:
    workloadPool: PROJECT_ID.svc.id.goog
  
  # Binary authorization
  binaryAuthorization:
    enabled: true
  
  # Database encryption
  databaseEncryption:
    state: ENCRYPTED
    keyName: projects/PROJECT_ID/locations/us-central1/keyRings/gke-ring/cryptoKeys/gke-key
  
  # Maintenance policy
  maintenancePolicy:
    window:
      dailyMaintenanceWindow:
        startTime: "02:00"
  
  # Monitoring and logging
  monitoringService: monitoring.googleapis.com/kubernetes
  loggingService: logging.googleapis.com/kubernetes
  
  # Cluster autoscaling
  clusterAutoscaling:
    enabled: true
    resourceLimits:
    - resourceType: cpu
      minimum: 1
      maximum: 100
    - resourceType: memory
      minimum: 1
      maximum: 400
    autoscalingProfile: OPTIMIZE_UTILIZATION

---
# Additional node pools
apiVersion: container.v1
kind: NodePool
metadata:
  name: spot-pool
  cluster: cloudmart-gke
  zone: us-central1-a
spec:
  initialNodeCount: 0
  
  autoscaling:
    enabled: true
    minNodeCount: 0
    maxNodeCount: 50
  
  nodeConfig:
    machineType: e2-standard-4
    diskSizeGb: 100
    diskType: pd-standard
    preemptible: true
    
    labels:
      pool-type: spot
      workload: batch
    
    taints:
    - key: "spot"
      value: "true"
      effect: "NO_SCHEDULE"
    
    serviceAccount: cloudmart-spot-sa@PROJECT_ID.iam.gserviceaccount.com
    oauthScopes:
    - https://www.googleapis.com/auth/cloud-platform
```

### GKE Workload Examples

```yaml
# gke-workloads.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudmart-gke
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cloudmart-gke
  template:
    metadata:
      labels:
        app: cloudmart-gke
    spec:
      serviceAccountName: cloudmart-ksa
      nodeSelector:
        cloud.google.com/gke-nodepool: default-pool
      tolerations:
      - key: spot
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: app
        image: gcr.io/PROJECT_ID/cloudmart/app:v1.2.3
        ports:
        - containerPort: 8080
        env:
        - name: GOOGLE_CLOUD_PROJECT
          value: PROJECT_ID
        - name: CLOUD_SQL_CONNECTION_NAME
          value: PROJECT_ID:us-central1:cloudmart-db
        - name: CLOUD_STORAGE_BUCKET
          value: cloudmart-prod-bucket
        - name: PUBSUB_TOPIC
          value: cloudmart-events
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        volumeMounts:
        - name: cloud-sql-proxy
          mountPath: /cloudsql
          readOnly: true
      volumes:
      - name: cloud-sql-proxy
        emptyDir: {}
      # Cloud SQL Proxy sidecar
      - name: cloud-sql-proxy
        image: gcr.io/cloudsql-docker/gce-proxy:latest
        command:
        - /cloud_sql_proxy
        - -instances=PROJECT_ID:us-central1:cloudmart-db=tcp:5432
        - -credential_file=/secrets/cloudsql/credentials.json
        volumeMounts:
        - name: cloudsql-instance-credentials
          mountPath: /secrets/cloudsql
          readOnly: true
        securityContext:
          runAsNonRoot: true

---
apiVersion: v1
kind: Service
metadata:
  name: cloudmart-gke-service
  namespace: production
  annotations:
    cloud.google.com/neg: '{"ingress": true}'
    cloud.google.com/backend-config: '{"default": "cloudmart-backend-config"}'
spec:
  selector:
    app: cloudmart-gke
  ports:
  - port: 80
    targetPort: 8080
  type: ClusterIP

---
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: cloudmart-backend-config
  namespace: production
spec:
  healthCheck:
    checkIntervalSec: 10
    timeoutSec: 5
    healthyThreshold: 1
    unhealthyThreshold: 3
    type: HTTP
    requestPath: /health
    port: 8080
  sessionAffinity:
    affinityType: "CLIENT_IP"
  timeoutSec: 30
  connectionDraining:
    drainingTimeoutSec: 60

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: cloudmart-ingress
  namespace: production
  annotations:
    kubernetes.io/ingress.class: "gce"
    kubernetes.io/ingress.global-static-ip-name: "cloudmart-ip"
    ingress.gcp.kubernetes.io/managed-certificates: "cloudmart-ssl-cert"
    kubernetes.io/ingress.allow-http: "false"
spec:
  rules:
  - host: cloudmart.gcp.com
    http:
      paths:
      - path: /*
        pathType: ImplementationSpecific
        backend:
          service:
            name: cloudmart-gke-service
            port:
              number: 80

---
apiVersion: networking.gke.io/v1
kind: ManagedCertificate
metadata:
  name: cloudmart-ssl-cert
  namespace: production
spec:
  domains:
  - cloudmart.gcp.com
  - www.cloudmart.gcp.com
```

### GKE Storage and Data Services

```yaml
# gke-storage.yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: pd.csi.storage.gke.io
parameters:
  type: pd-ssd
  replication-type: regional-pd
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true

---
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: filestore-csi
provisioner: filestore.csi.storage.gke.io
parameters:
  tier: standard
  network: default
volumeBindingMode: Immediate
allowVolumeExpansion: true

---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: shared-filestore
  namespace: production
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: filestore-csi
  resources:
    requests:
      storage: 1Ti

---
# Cloud SQL Proxy deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloud-sql-proxy
  namespace: production
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cloud-sql-proxy
  template:
    metadata:
      labels:
        app: cloud-sql-proxy
    spec:
      serviceAccountName: cloud-sql-proxy
      containers:
      - name: cloud-sql-proxy
        image: gcr.io/cloudsql-docker/gce-proxy:latest
        command:
        - /cloud_sql_proxy
        - -instances=PROJECT_ID:us-central1:cloudmart-db=tcp:0.0.0.0:5432
        - -credential_file=/secrets/cloudsql/credentials.json
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: cloudsql-instance-credentials
          mountPath: /secrets/cloudsql
          readOnly: true
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
      volumes:
      - name: cloudsql-instance-credentials
        secret:
          secretName: cloudsql-instance-credentials

---
apiVersion: v1
kind: Service
metadata:
  name: cloud-sql-proxy
  namespace: production
spec:
  selector:
    app: cloud-sql-proxy
  ports:
  - port: 5432
    targetPort: 5432
```

## 🌐 Multi-Cloud Strategy

### Multi-Cloud Application Deployment

```yaml
# multi-cloud-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cloudmart-multicloud
  namespace: argocd
spec:
  generators:
  - clusters:
      selector:
        matchLabels:
          environment: production
  - list:
    - cluster: aws-us-west-2
      cloud: aws
      region: us-west-2
      storage_class: gp3-encrypted
      ingress_class: alb
    - cluster: azure-east-us
      cloud: azure
      region: eastus
      storage_class: azure-disk-premium-ssd-v2
      ingress_class: azure/application-gateway
    - cluster: gcp-us-central1
      cloud: gcp
      region: us-central1
      storage_class: fast-ssd
      ingress_class: gce
  template:
    metadata:
      name: '{{cluster}}-cloudmart'
    spec:
      project: default
      source:
        repoURL: https://github.com/cloudmart/k8s-manifests
        targetRevision: HEAD
        path: overlays/{{cloud}}
        helm:
          parameters:
          - name: global.cloud
            value: '{{cloud}}'
          - name: global.region
            value: '{{region}}'
          - name: storage.className
            value: '{{storage_class}}'
          - name: ingress.className
            value: '{{ingress_class}}'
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
# Cloud-agnostic base application
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- ../../base

patchesStrategicMerge:
- cloud-specific-patches.yaml

configMapGenerator:
- name: cloud-config
  literals:
  - CLOUD_PROVIDER=${CLOUD_PROVIDER}
  - REGION=${REGION}
  - CLUSTER_NAME=${CLUSTER_NAME}

images:
- name: cloudmart/app
  newTag: v1.2.3
```

### Cross-Cloud Service Discovery

```yaml
# cross-cloud-discovery.yaml
apiVersion: networking.istio.io/v1beta1
kind: Gateway
metadata:
  name: cross-cloud-gateway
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
      credentialName: cross-cloud-tls
    hosts:
    - "*.cloudmart.global"

---
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: cross-cloud-routing
  namespace: cloudmart
spec:
  hosts:
  - "api.cloudmart.global"
  gateways:
  - istio-system/cross-cloud-gateway
  http:
  - match:
    - headers:
        x-user-region:
          exact: us-west
    route:
    - destination:
        host: cloudmart-service.cloudmart.svc.cluster.local
      weight: 100
  - match:
    - headers:
        x-user-region:
          exact: europe
    route:
    - destination:
        host: cloudmart-eu.external
      weight: 100
  - route:
    - destination:
        host: cloudmart-service.cloudmart.svc.cluster.local
      weight: 70
    - destination:
        host: cloudmart-backup.external
      weight: 30

---
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: cloudmart-aws
  namespace: cloudmart
spec:
  hosts:
  - cloudmart-aws.external
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
  endpoints:
  - address: aws-alb-1234567890.us-west-2.elb.amazonaws.com
    ports:
      https: 443

---
apiVersion: networking.istio.io/v1beta1
kind: ServiceEntry
metadata:
  name: cloudmart-azure
  namespace: cloudmart
spec:
  hosts:
  - cloudmart-azure.external
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  location: MESH_EXTERNAL
  resolution: DNS
  endpoints:
  - address: cloudmart-appgw.eastus.cloudapp.azure.com
    ports:
      https: 443
```

## 🔧 Cloud-Native CI/CD Pipelines

### Multi-Cloud CI/CD with GitHub Actions

```yaml
# .github/workflows/multi-cloud-deploy.yaml
name: Multi-Cloud Deployment

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  IMAGE_NAME: cloudmart/app

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Run security scan
      uses: securecodewarrior/github-action-add-sarif@v1
      with:
        sarif-file: 'security-scan-results.sarif'

  build:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
      image-tag: ${{ steps.meta.outputs.tags }}
    steps:
    - uses: actions/checkout@v4
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v3
    
    - name: Extract metadata
      id: meta
      uses: docker/metadata-action@v5
      with:
        images: |
          ghcr.io/${{ github.repository }}/${{ env.IMAGE_NAME }}
          ${{ secrets.AWS_ECR_REGISTRY }}/${{ env.IMAGE_NAME }}
          ${{ secrets.AZURE_ACR_REGISTRY }}/${{ env.IMAGE_NAME }}
          gcr.io/${{ secrets.GCP_PROJECT }}/${{ env.IMAGE_NAME }}
        tags: |
          type=ref,event=branch
          type=ref,event=pr
          type=sha,prefix={{branch}}-
    
    # Build for GitHub Container Registry
    - name: Login to GHCR
      uses: docker/login-action@v3
      with:
        registry: ghcr.io
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    
    # Build for AWS ECR
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-west-2
    
    - name: Login to Amazon ECR
      uses: aws-actions/amazon-ecr-login@v2
    
    # Build for Azure ACR
    - name: Azure Login
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}
    
    - name: Login to Azure Container Registry
      uses: azure/docker-login@v1
      with:
        login-server: ${{ secrets.AZURE_ACR_REGISTRY }}
        username: ${{ secrets.AZURE_ACR_USERNAME }}
        password: ${{ secrets.AZURE_ACR_PASSWORD }}
    
    # Build for Google Container Registry
    - name: Setup GCP
      uses: google-github-actions/setup-gcloud@v1
      with:
        service_account_key: ${{ secrets.GCP_SA_KEY }}
        project_id: ${{ secrets.GCP_PROJECT }}
    
    - name: Configure Docker for GCR
      run: gcloud auth configure-docker
    
    - name: Build and push to all registries
      id: build
      uses: docker/build-push-action@v5
      with:
        context: .
        platforms: linux/amd64,linux/arm64
        push: true
        tags: ${{ steps.meta.outputs.tags }}
        labels: ${{ steps.meta.outputs.labels }}
        cache-from: type=gha
        cache-to: type=gha,mode=max

  deploy-aws:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: aws-production
    steps:
    - uses: actions/checkout@v4
    
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v4
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-west-2
    
    - name: Update kubeconfig
      run: aws eks update-kubeconfig --region us-west-2 --name cloudmart-eks
    
    - name: Deploy to EKS
      run: |
        kubectl set image deployment/cloudmart-app app=${{ secrets.AWS_ECR_REGISTRY }}/${{ env.IMAGE_NAME }}:main-${{ github.sha }} -n production
        kubectl rollout status deployment/cloudmart-app -n production

  deploy-azure:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: azure-production
    steps:
    - uses: actions/checkout@v4
    
    - name: Azure Login
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}
    
    - name: Set AKS context
      uses: azure/aks-set-context@v3
      with:
        resource-group: cloudmart-rg
        cluster-name: cloudmart-aks
    
    - name: Deploy to AKS
      run: |
        kubectl set image deployment/cloudmart-app app=${{ secrets.AZURE_ACR_REGISTRY }}/${{ env.IMAGE_NAME }}:main-${{ github.sha }} -n production
        kubectl rollout status deployment/cloudmart-app -n production

  deploy-gcp:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: gcp-production
    steps:
    - uses: actions/checkout@v4
    
    - name: Setup GCP
      uses: google-github-actions/setup-gcloud@v1
      with:
        service_account_key: ${{ secrets.GCP_SA_KEY }}
        project_id: ${{ secrets.GCP_PROJECT }}
    
    - name: Get GKE credentials
      run: gcloud container clusters get-credentials cloudmart-gke --zone us-central1-a --project ${{ secrets.GCP_PROJECT }}
    
    - name: Deploy to GKE
      run: |
        kubectl set image deployment/cloudmart-app app=gcr.io/${{ secrets.GCP_PROJECT }}/${{ env.IMAGE_NAME }}:main-${{ github.sha }} -n production
        kubectl rollout status deployment/cloudmart-app -n production

  health-check:
    needs: [deploy-aws, deploy-azure, deploy-gcp]
    runs-on: ubuntu-latest
    steps:
    - name: Health check AWS
      run: curl -f https://aws.cloudmart.com/health
    
    - name: Health check Azure
      run: curl -f https://azure.cloudmart.com/health
    
    - name: Health check GCP
      run: curl -f https://gcp.cloudmart.com/health
```

## 📊 Cloud Cost Management

### Cost Optimization Strategies

```yaml
# cost-optimization.yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: cost-control
  namespace: production
spec:
  hard:
    requests.cpu: "50"
    requests.memory: "100Gi"
    limits.cpu: "100"
    limits.memory: "200Gi"
    persistentvolumeclaims: "20"
    requests.storage: "1Ti"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: spot-priority
value: 100
globalDefault: false
description: "Priority class for spot instances"

---
# Workload optimized for spot instances
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-processor
  namespace: production
spec:
  replicas: 5
  selector:
    matchLabels:
      app: batch-processor
  template:
    metadata:
      labels:
        app: batch-processor
    spec:
      priorityClassName: spot-priority
      nodeSelector:
        node.kubernetes.io/instance-type: spot
      tolerations:
      - key: spot
        operator: Equal
        value: "true"
        effect: NoSchedule
      containers:
      - name: processor
        image: cloudmart/batch-processor:v1.0.0
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        env:
        - name: SPOT_INSTANCE
          value: "true"
        - name: GRACEFUL_SHUTDOWN_TIMEOUT
          value: "30s"

---
# FinOps monitoring
apiVersion: v1
kind: ConfigMap
metadata:
  name: cost-monitoring
  namespace: monitoring
data:
  cost-alerts.yaml: |
    groups:
    - name: cost-management
      rules:
      - alert: HighCPUCost
        expr: sum(rate(container_cpu_usage_seconds_total[5m])) * 0.0464 * 24 * 30 > 1000
        for: 5m
        annotations:
          summary: "Monthly CPU cost exceeds $1000"
          description: "Projected monthly CPU cost: ${{ $value }}"
      
      - alert: UnusedPVCs
        expr: kube_persistentvolumeclaim_status_phase{phase="Bound"} unless on(persistentvolumeclaim) kube_pod_spec_volumes_persistentvolumeclaim_readonly
        for: 24h
        annotations:
          summary: "PVC {{ $labels.persistentvolumeclaim }} unused for 24h"
          description: "PVC in namespace {{ $labels.namespace }} has been unused"
```

## 📝 Next Steps

Continue your cloud-native Kubernetes journey with:

- [Cost Optimization](./16-cost-optimization.md) - Advanced FinOps practices and resource optimization
- [Disaster Recovery](./17-disaster-recovery.md) - Enterprise-grade backup and recovery strategies

---

**💡 Key Takeaway**: Cloud integration enables leveraging managed services, improved scalability, and reduced operational overhead. Master cloud-specific patterns while maintaining portability across providers for maximum flexibility and resilience.