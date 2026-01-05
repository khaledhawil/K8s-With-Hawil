# CI/CD and GitOps

## 🎯 Learning Objectives

By the end of this module, you will:

- Understand GitOps principles and methodology
- Deploy and configure ArgoCD for continuous deployment
- Implement Flux for GitOps workflows
- Design CI/CD pipelines for Kubernetes applications
- Implement progressive delivery strategies (blue-green, canary, rolling)
- Manage multi-environment deployments with GitOps
- Implement automated testing and security scanning
- Handle secrets and configuration management in CI/CD
- Monitor and troubleshoot deployment pipelines
- Apply GitOps best practices for production environments

## 🔄 GitOps Fundamentals

### What is GitOps?

GitOps is a operational framework that takes DevOps best practices used for application development such as version control, collaboration, compliance, and CI/CD, and applies them to infrastructure automation.

```
┌─────────────────────────────────────────────────────────┐
│                    GitOps Principles                    │
├─────────────────────────────────────────────────────────┤
│  1. Declarative Configuration                           │
│     • Infrastructure and apps defined declaratively     │
│     • Git as single source of truth                    │
│                                                         │
│  2. Version Controlled                                  │
│     • All changes tracked in Git                       │
│     • Audit trail and rollback capabilities            │
│                                                         │
│  3. Automatically Applied                               │
│     • Agents monitor Git and apply changes             │
│     • No manual kubectl commands                       │
│                                                         │
│  4. Continuously Monitored                              │
│     • Drift detection and reconciliation               │
│     • Alert on configuration drift                     │
└─────────────────────────────────────────────────────────┘
```

### GitOps Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  GitOps Architecture                    │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Source    │    │   Config    │    │  Container  │ │
│  │     Git     │    │     Git     │    │  Registry   │ │
│  │             │    │             │    │             │ │
│  └─────────┬───┘    └─────────┬───┘    └─────────┬───┘ │
│            │                  │                  │     │
│            ▼                  ▼                  ▼     │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                  CI Pipeline                        │ │
│  │  • Build • Test • Scan • Package • Push            │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                 │
│                        ▼                                 │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              GitOps Agent                           │ │
│  │              (ArgoCD/Flux)                          │ │
│  │  • Pull • Compare • Sync • Monitor                 │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                 │
│                        ▼                                 │
│  ┌─────────────────────────────────────────────────────┐ │
│  │            Kubernetes Cluster                       │ │
│  │     • Deployments • Services • ConfigMaps          │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Traditional CI/CD vs GitOps

| Aspect | Traditional CI/CD | GitOps |
|--------|------------------|--------|
| Deployment Method | Push (CI pushes to cluster) | Pull (Agent pulls from Git) |
| Secrets Management | CI system holds secrets | Cluster holds secrets |
| Drift Detection | Manual verification | Automatic reconciliation |
| Rollback | Manual process | Git revert |
| Audit Trail | CI logs | Git history |
| Multi-cluster | Complex setup | Git branch per cluster |

## 🚀 ArgoCD - Declarative GitOps for Kubernetes

### ArgoCD Architecture

```
┌─────────────────────────────────────────────────────────┐
│                   ArgoCD Architecture                    │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐                    ┌─────────────┐     │
│  │     Git     │◄───────────────────│   ArgoCD    │     │
│  │ Repository  │                    │   Server    │     │
│  │             │                    │             │     │
│  └─────────────┘                    └─────────┬───┘     │
│                                               │         │
│  ┌─────────────┐    ┌─────────────┐          │         │
│  │  ArgoCD     │    │   ArgoCD    │          │         │
│  │    UI       │◄───┤    API      │◄─────────┘         │
│  │             │    │             │                    │
│  └─────────────┘    └─────────────┘                    │
│                                                         │
│  ┌─────────────┐                    ┌─────────────┐     │
│  │ Application │                    │ Kubernetes  │     │
│  │ Controller  │────────────────────│   Cluster   │     │
│  │             │                    │             │     │
│  └─────────────┘                    └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

### Installing ArgoCD

```bash
# Create ArgoCD namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to be ready
kubectl wait --for=condition=available --timeout=300s deployment/argocd-server -n argocd

# Get initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Access ArgoCD UI (port-forward for local access)
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Or expose via LoadBalancer/Ingress
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
```

### ArgoCD Configuration

```yaml
# argocd-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  # Git repositories
  repositories: |
    - url: https://github.com/myorg/k8s-manifests
      type: git
    - url: https://github.com/myorg/helm-charts
      type: helm
  
  # OIDC configuration
  oidc.config: |
    name: SSO
    issuer: https://auth.company.com
    clientId: argocd
    clientSecret: $oidc.clientSecret
    requestedScopes: ["openid", "profile", "email", "groups"]
    requestedIDTokenClaims: {"groups": {"essential": true}}
  
  # URL configuration
  url: https://argocd.company.com
  
  # Application configuration
  application.instanceLabelKey: argocd.argoproj.io/instance
  
  # Resource customizations
  resource.customizations: |
    certmanager.k8s.io/Certificate:
      health.lua: |
        hs = {}
        if obj.status ~= nil then
          if obj.status.conditions ~= nil then
            for i, condition in ipairs(obj.status.conditions) do
              if condition.type == "Ready" and condition.status == "False" then
                hs.status = "Degraded"
                hs.message = condition.message
                return hs
              end
              if condition.type == "Ready" and condition.status == "True" then
                hs.status = "Healthy"
                hs.message = condition.message
                return hs
              end
            end
          end
        end
        hs.status = "Progressing"
        hs.message = "Waiting for certificate"
        return hs
```

### ArgoCD RBAC Configuration

```yaml
# argocd-rbac-config.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: role:readonly
  policy.csv: |
    # Admin role
    p, role:admin, applications, *, */*, allow
    p, role:admin, clusters, *, *, allow
    p, role:admin, repositories, *, *, allow
    
    # Developer role
    p, role:developer, applications, get, */*, allow
    p, role:developer, applications, sync, */*, allow
    p, role:developer, applications, create, */*, allow
    p, role:developer, applications, update, */*, allow
    p, role:developer, applications, delete, */dev-*, allow
    
    # Readonly role
    p, role:readonly, applications, get, */*, allow
    p, role:readonly, clusters, get, *, allow
    p, role:readonly, repositories, get, *, allow
    
    # Group mappings
    g, company:devops, role:admin
    g, company:developers, role:developer
    g, company:viewers, role:readonly
  
  scopes: '[groups]'
```

### Creating ArgoCD Applications

```yaml
# argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-production
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: HEAD
    path: apps/webapp/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-prod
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
  revisionHistoryLimit: 10
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

### Multi-Environment with ArgoCD

```yaml
# app-of-apps.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-environments
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/argocd-apps
    targetRevision: HEAD
    path: environments
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true

---
# environments/development.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-development
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: develop
    path: apps/webapp/overlays/development
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true

---
# environments/staging.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: staging
    path: apps/webapp/overlays/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-staging
  syncPolicy:
    automated:
      prune: false
      selfHeal: true

---
# environments/production.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/k8s-manifests
    targetRevision: main
    path: apps/webapp/overlays/production
  destination:
    server: https://kubernetes.default.svc
    namespace: webapp-prod
  syncPolicy:
    automated:
      prune: false
      selfHeal: false
```

### ArgoCD Projects for Multi-tenancy

```yaml
# argocd-project.yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: webapp-project
  namespace: argocd
spec:
  description: WebApp project for development team
  
  # Git repositories allowed
  sourceRepos:
    - 'https://github.com/myorg/k8s-manifests'
    - 'https://github.com/myorg/helm-charts'
  
  # Destination clusters and namespaces
  destinations:
    - namespace: 'webapp-*'
      server: https://kubernetes.default.svc
    - namespace: kube-system
      server: https://kubernetes.default.svc
      name: in-cluster
  
  # Allowed cluster resources
  clusterResourceWhitelist:
    - group: ''
      kind: Namespace
    - group: rbac.authorization.k8s.io
      kind: ClusterRole
    - group: rbac.authorization.k8s.io
      kind: ClusterRoleBinding
  
  # Denied cluster resources
  clusterResourceBlacklist:
    - group: ''
      kind: Node
  
  # Allowed namespace resources
  namespaceResourceWhitelist:
    - group: ''
      kind: ConfigMap
    - group: ''
      kind: Secret
    - group: ''
      kind: Service
    - group: apps
      kind: Deployment
    - group: apps
      kind: StatefulSet
    - group: networking.k8s.io
      kind: Ingress
  
  # RBAC roles
  roles:
    - name: webapp-admin
      description: Admin access to webapp applications
      policies:
        - p, proj:webapp-project:webapp-admin, applications, *, webapp-project/*, allow
      groups:
        - company:webapp-team
    
    - name: webapp-developer
      description: Developer access to webapp applications
      policies:
        - p, proj:webapp-project:webapp-developer, applications, sync, webapp-project/*, allow
        - p, proj:webapp-project:webapp-developer, applications, get, webapp-project/*, allow
      groups:
        - company:developers
  
  # Sync windows
  syncWindows:
    - kind: allow
      schedule: '0 9-17 * * MON-FRI'
      duration: 8h
      timeZone: America/New_York
      applications:
        - webapp-development
    - kind: deny
      schedule: '0 0-6 * * *'
      duration: 6h
      timeZone: America/New_York
      applications:
        - webapp-production
```

## 🌊 Flux - GitOps Toolkit for Kubernetes

### Flux Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Flux Architecture                    │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │   Source    │    │   Kustomize │    │    Helm     │ │
│  │ Controller  │    │ Controller  │    │ Controller  │ │
│  │             │    │             │    │             │ │
│  └─────────┬───┘    └─────────┬───┘    └─────────┬───┘ │
│            │                  │                  │     │
│            ▼                  ▼                  ▼     │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Notification Controller                │ │
│  └─────────────────────────────────────────────────────┘ │
│                              │                           │
│                              ▼                           │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                Git Repository                       │ │
│  │           (Source of Truth)                         │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### Installing Flux

```bash
# Install Flux CLI
curl -s https://fluxcd.io/install.sh | sudo bash

# Check prerequisites
flux check --pre

# Bootstrap Flux (creates Git repository structure)
export GITHUB_TOKEN=<your-github-token>
flux bootstrap github \
  --owner=myorg \
  --repository=fleet-infra \
  --branch=main \
  --path=./clusters/production \
  --personal

# Or bootstrap to existing repository
flux bootstrap git \
  --url=ssh://git@github.com/myorg/fleet-infra \
  --branch=main \
  --path=clusters/production
```

### Flux Git Repository Structure

```
fleet-infra/
├── clusters/
│   ├── production/
│   │   ├── flux-system/
│   │   │   ├── gotk-components.yaml
│   │   │   ├── gotk-sync.yaml
│   │   │   └── kustomization.yaml
│   │   ├── infrastructure/
│   │   │   ├── sources/
│   │   │   ├── monitoring/
│   │   │   └── ingress/
│   │   └── apps/
│   │       ├── webapp/
│   │       └── api/
│   ├── staging/
│   └── development/
├── infrastructure/
│   ├── sources/
│   │   ├── bitnami.yaml
│   │   └── jetstack.yaml
│   ├── monitoring/
│   │   ├── namespace.yaml
│   │   ├── prometheus.yaml
│   │   └── grafana.yaml
│   └── ingress/
│       ├── namespace.yaml
│       └── nginx.yaml
└── apps/
    ├── webapp/
    │   ├── namespace.yaml
    │   ├── source.yaml
    │   ├── kustomization.yaml
    │   └── release.yaml
    └── api/
        ├── namespace.yaml
        ├── source.yaml
        └── kustomization.yaml
```

### Flux Source Configuration

```yaml
# infrastructure/sources/webapp-source.yaml
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: GitRepository
metadata:
  name: webapp-source
  namespace: flux-system
spec:
  interval: 1m
  ref:
    branch: main
  url: https://github.com/myorg/webapp-manifests
  secretRef:
    name: webapp-git-auth
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: HelmRepository
metadata:
  name: bitnami
  namespace: flux-system
spec:
  interval: 10m
  url: https://charts.bitnami.com/bitnami
---
apiVersion: source.toolkit.fluxcd.io/v1beta2
kind: OCIRepository
metadata:
  name: webapp-oci
  namespace: flux-system
spec:
  interval: 5m
  url: oci://registry.company.com/helm-charts
  ref:
    tag: 1.0.0
```

### Flux Kustomization

```yaml
# apps/webapp/kustomization.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1beta2
kind: Kustomization
metadata:
  name: webapp
  namespace: flux-system
spec:
  interval: 5m
  path: "./apps/webapp/overlays/production"
  prune: true
  sourceRef:
    kind: GitRepository
    name: webapp-source
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: webapp
      namespace: webapp-prod
  depends:
    - name: infrastructure
  postBuild:
    substitute:
      CLUSTER_NAME: "production"
      ENVIRONMENT: "prod"
  patches:
    - patch: |
        - op: replace
          path: /spec/replicas
          value: 5
      target:
        kind: Deployment
        name: webapp
```

### Flux Helm Releases

```yaml
# apps/webapp/helm-release.yaml
apiVersion: helm.toolkit.fluxcd.io/v2beta1
kind: HelmRelease
metadata:
  name: webapp
  namespace: webapp-prod
spec:
  interval: 5m
  chart:
    spec:
      chart: webapp
      version: '>=1.0.0 <2.0.0'
      sourceRef:
        kind: HelmRepository
        name: company-charts
        namespace: flux-system
      interval: 1m
  values:
    replicaCount: 3
    image:
      repository: myregistry/webapp
      tag: v1.2.3
    service:
      type: ClusterIP
      port: 80
    ingress:
      enabled: true
      hosts:
        - host: webapp.company.com
          paths:
            - path: /
              pathType: Prefix
  upgrade:
    remediation:
      retries: 3
  rollback:
    cleanupOnFail: true
  test:
    enable: true
    timeout: 30s
  depends:
    - name: nginx-ingress
      namespace: ingress-nginx
```

### Flux Multi-tenancy

```yaml
# tenants/team-a/namespace.yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    toolkit.fluxcd.io/tenant: team-a

---
# tenants/team-a/rbac.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: team-a
  namespace: team-a

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: team-a
  namespace: team-a
subjects:
  - kind: ServiceAccount
    name: team-a
    namespace: team-a
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io

---
# tenants/team-a/kustomization.yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1beta2
kind: Kustomization
metadata:
  name: team-a-apps
  namespace: flux-system
spec:
  interval: 5m
  path: "./tenants/team-a/apps"
  prune: true
  serviceAccountName: team-a
  sourceRef:
    kind: GitRepository
    name: fleet-infra
  targetNamespace: team-a
```

## 🔄 CI/CD Pipeline Design

### Complete CI/CD Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  CI/CD Pipeline                         │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐                                        │
│  │   Source    │                                        │
│  │    Code     │                                        │
│  │             │                                        │
│  └─────────┬───┘                                        │
│            │                                            │
│  ┌─────────▼───┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Build     │  │    Test     │  │   Security  │     │
│  │   Stage     │  │   Stage     │  │    Scan     │     │
│  │             │  │             │  │             │     │
│  └─────────┬───┘  └─────────┬───┘  └─────────┬───┘     │
│            │                │                │         │
│            ▼                ▼                ▼         │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Package & Push                         │ │
│  │          (Container Registry)                       │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                 │
│                        ▼                                 │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Update Manifests                       │ │
│  │               (Config Git)                          │ │
│  └─────────────────────┬───────────────────────────────┘ │
│                        │                                 │
│                        ▼                                 │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              GitOps Deployment                      │ │
│  │            (ArgoCD/Flux Sync)                       │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### GitHub Actions CI Pipeline

```yaml
# .github/workflows/ci.yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run unit tests
        run: npm test

      - name: Run integration tests
        run: npm run test:integration

      - name: Generate test coverage
        run: npm run coverage

      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v3

  lint:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: Run Prettier
        run: npm run format:check

  security:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run npm audit
        run: npm audit --audit-level high

      - name: Run Snyk security scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

      - name: Run SAST with CodeQL
        uses: github/codeql-action/init@v2
        with:
          languages: javascript

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v2

  build:
    needs: [test, lint, security]
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
      image-tag: ${{ steps.meta.outputs.tags }}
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
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=sha,prefix={{branch}}-
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push image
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

      - name: Sign container image
        uses: sigstore/cosign-installer@v3
      
      - name: Sign the published Docker image
        run: |
          cosign sign --yes ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}@${{ steps.build.outputs.digest }}

  update-manifests:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Checkout manifests repository
        uses: actions/checkout@v4
        with:
          repository: myorg/k8s-manifests
          token: ${{ secrets.MANIFEST_UPDATE_TOKEN }}
          path: manifests

      - name: Update image tag
        run: |
          cd manifests
          NEW_TAG=$(echo "${{ needs.build.outputs.image-tag }}" | grep "main-" | head -1)
          sed -i "s|image: .*|image: ${NEW_TAG}|g" apps/webapp/base/deployment.yaml
          
      - name: Commit and push changes
        run: |
          cd manifests
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add .
          git commit -m "Update webapp image to ${{ needs.build.outputs.image-tag }}"
          git push
```

### GitLab CI Pipeline

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - security
  - deploy-dev
  - deploy-staging
  - deploy-prod

variables:
  DOCKER_DRIVER: overlay2
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  KUBECONFIG: /tmp/kubeconfig

# Test stage
test:unit:
  stage: test
  image: node:18-alpine
  script:
    - npm ci
    - npm test
  coverage: '/Coverage: \d+\.\d+/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

test:integration:
  stage: test
  image: node:18-alpine
  services:
    - postgres:13
  variables:
    POSTGRES_DB: testdb
    POSTGRES_USER: testuser
    POSTGRES_PASSWORD: testpass
  script:
    - npm ci
    - npm run test:integration

# Security scanning
security:sast:
  stage: security
  image: securecodewarrior/docker-sast:latest
  script:
    - sast-scan
  artifacts:
    reports:
      sast: sast-report.json

security:dependency:
  stage: security
  image: node:18-alpine
  script:
    - npm audit --audit-level high
    - npm install -g snyk
    - snyk test --severity-threshold=high

security:container:
  stage: security
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity HIGH,CRITICAL $IMAGE_TAG

# Build stage
build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
  only:
    - main
    - develop

# Deployment stages
.deploy_template: &deploy_template
  image: bitnami/kubectl:latest
  before_script:
    - echo $KUBECONFIG_CONTENT | base64 -d > $KUBECONFIG
    - kubectl config use-context $KUBE_CONTEXT
  script:
    - |
      cat <<EOF | kubectl apply -f -
      apiVersion: argoproj.io/v1alpha1
      kind: Application
      metadata:
        name: webapp-$ENVIRONMENT
        namespace: argocd
      spec:
        project: default
        source:
          repoURL: $CI_PROJECT_URL
          targetRevision: $CI_COMMIT_SHA
          path: k8s/overlays/$ENVIRONMENT
        destination:
          server: https://kubernetes.default.svc
          namespace: webapp-$ENVIRONMENT
        syncPolicy:
          automated:
            prune: true
            selfHeal: true
      EOF

deploy:development:
  <<: *deploy_template
  stage: deploy-dev
  environment:
    name: development
    url: https://webapp-dev.company.com
  variables:
    ENVIRONMENT: development
    KUBE_CONTEXT: dev-cluster
  only:
    - develop

deploy:staging:
  <<: *deploy_template
  stage: deploy-staging
  environment:
    name: staging
    url: https://webapp-staging.company.com
  variables:
    ENVIRONMENT: staging
    KUBE_CONTEXT: staging-cluster
  when: manual
  only:
    - main

deploy:production:
  <<: *deploy_template
  stage: deploy-prod
  environment:
    name: production
    url: https://webapp.company.com
  variables:
    ENVIRONMENT: production
    KUBE_CONTEXT: prod-cluster
  when: manual
  only:
    - main
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/'
```

## 🚀 Progressive Delivery Strategies

### Blue-Green Deployment

```yaml
# blue-green-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: webapp-rollout
  namespace: webapp-prod
spec:
  replicas: 5
  strategy:
    blueGreen:
      activeService: webapp-active
      previewService: webapp-preview
      autoPromotionEnabled: false
      scaleDownDelaySeconds: 30
      prePromotionAnalysis:
        templates:
        - templateName: success-rate
        args:
        - name: service-name
          value: webapp-preview
      postPromotionAnalysis:
        templates:
        - templateName: success-rate
        args:
        - name: service-name
          value: webapp-active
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
        image: myregistry/webapp:v1.2.3
        ports:
        - containerPort: 8080
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"

---
apiVersion: v1
kind: Service
metadata:
  name: webapp-active
  namespace: webapp-prod
spec:
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 8080

---
apiVersion: v1
kind: Service
metadata:
  name: webapp-preview
  namespace: webapp-prod
spec:
  selector:
    app: webapp
  ports:
  - port: 80
    targetPort: 8080

---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: webapp-ingress
  namespace: webapp-prod
spec:
  rules:
  - host: webapp.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: webapp-active
            port:
              number: 80
```

### Canary Deployment

```yaml
# canary-deployment.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: webapp-canary
  namespace: webapp-prod
spec:
  replicas: 10
  strategy:
    canary:
      steps:
      - setWeight: 10
      - pause: {}
      - setWeight: 20
      - pause: {duration: 10s}
      - setWeight: 50
      - pause: {duration: 30s}
      - setWeight: 80
      - pause: {duration: 60s}
      canaryService: webapp-canary
      stableService: webapp-stable
      trafficRouting:
        nginx:
          stableIngress: webapp-stable-ingress
          additionalIngressAnnotations:
            canary-by-header: X-Canary
            canary-by-header-value: "true"
      analysis:
        templates:
        - templateName: success-rate
        - templateName: latency
        startingStep: 2
        args:
        - name: service-name
          value: webapp-canary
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
        image: myregistry/webapp:v1.2.4
        ports:
        - containerPort: 8080

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
  namespace: webapp-prod
spec:
  args:
  - name: service-name
  metrics:
  - name: success-rate
    interval: 30s
    count: 5
    successCondition: result[0] >= 0.95
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          sum(rate(
            http_requests_total{service="{{args.service-name}}",status!~"5.."}[5m]
          )) /
          sum(rate(
            http_requests_total{service="{{args.service-name}}"}[5m]
          ))

---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: latency
  namespace: webapp-prod
spec:
  args:
  - name: service-name
  metrics:
  - name: latency
    interval: 30s
    count: 5
    successCondition: result[0] <= 0.5
    failureLimit: 3
    provider:
      prometheus:
        address: http://prometheus.monitoring.svc:9090
        query: |
          histogram_quantile(0.95,
            sum(rate(
              http_request_duration_seconds_bucket{service="{{args.service-name}}"}[5m]
            )) by (le)
          )
```

### Feature Flags with Rollouts

```yaml
# feature-flag-rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: webapp-feature-flag
  namespace: webapp-prod
spec:
  replicas: 5
  strategy:
    canary:
      canaryService: webapp-canary
      stableService: webapp-stable
      trafficRouting:
        managedRoutes:
        - name: feature-route
        smi:
          rootService: webapp-root
          trafficSplitName: webapp-traffic-split
      steps:
      - experiment:
          duration: 10m
          templates:
          - name: feature-experiment
            specRef: canary
            weight: 10
            selector:
              matchLabels:
                feature: new-ui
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
        image: myregistry/webapp:v1.2.5
        env:
        - name: FEATURE_NEW_UI
          value: "true"
        ports:
        - containerPort: 8080
```

## 🔐 Secrets Management in CI/CD

### External Secrets Operator

```yaml
# external-secrets-config.yaml
apiVersion: external-secrets.io/v1beta1
kind: SecretStore
metadata:
  name: vault-backend
  namespace: webapp-prod
spec:
  provider:
    vault:
      server: "https://vault.company.com"
      path: "secret"
      version: "v2"
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "webapp-role"

---
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: webapp-secrets
  namespace: webapp-prod
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault-backend
    kind: SecretStore
  target:
    name: webapp-secret
    creationPolicy: Owner
  data:
  - secretKey: database-password
    remoteRef:
      key: webapp/database
      property: password
  - secretKey: api-key
    remoteRef:
      key: webapp/api
      property: key
```

### Sealed Secrets

```yaml
# sealed-secret.yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: webapp-sealed-secret
  namespace: webapp-prod
spec:
  encryptedData:
    database-password: AgBy3i4OJWSPNN4wV4mGng...
    api-key: AgBjB8KlLKhQm8f1MZ7QN...
  template:
    metadata:
      name: webapp-secret
      namespace: webapp-prod
    type: Opaque
```

```bash
# Create sealed secret
echo -n mypassword | kubectl create secret generic webapp-secret \
  --dry-run=client --from-file=password=/dev/stdin -o yaml | \
  kubeseal -o yaml > webapp-sealed-secret.yaml
```

## 📊 CI/CD Monitoring and Observability

### ArgoCD Metrics Dashboard

```yaml
# argocd-monitoring.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-metrics
  namespace: argocd
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-server-metrics
  endpoints:
  - port: metrics

---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-application-controller
  namespace: argocd
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-application-controller
  endpoints:
  - port: metrics
```

### Flux Monitoring

```yaml
# flux-monitoring.yaml
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: flux-system
  namespace: flux-system
spec:
  namespaceSelector:
    matchNames:
    - flux-system
  selector:
    matchExpressions:
    - key: app
      operator: In
      values:
      - helm-controller
      - source-controller
      - kustomize-controller
      - notification-controller
  podMetricsEndpoints:
  - port: http-prom
```

### Deployment Notifications

```yaml
# flux-notification.yaml
apiVersion: notification.toolkit.fluxcd.io/v1beta1
kind: Provider
metadata:
  name: slack
  namespace: flux-system
spec:
  type: slack
  channel: "#deployments"
  secretRef:
    name: slack-webhook

---
apiVersion: notification.toolkit.fluxcd.io/v1beta1
kind: Alert
metadata:
  name: webapp-deployment
  namespace: flux-system
spec:
  providerRef:
    name: slack
  eventSeverity: info
  eventSources:
  - kind: Kustomization
    name: webapp
  - kind: HelmRelease
    name: webapp
  summary: "Webapp deployment status"
```

## 🔧 Hands-on Lab: Complete GitOps Pipeline

### Lab Objective
Set up a complete CI/CD pipeline with GitOps using ArgoCD, including multi-environment deployments, progressive delivery, and monitoring.

### Step 1: Prepare Git Repositories

```bash
# Create application repository
mkdir webapp-app && cd webapp-app
git init
# Add application code, Dockerfile, tests

# Create manifests repository
mkdir webapp-manifests && cd webapp-manifests
git init
# Add Kubernetes manifests with Kustomize overlays

# Create ArgoCD apps repository
mkdir argocd-apps && cd argocd-apps
git init
# Add ArgoCD Application definitions
```

### Step 2: Set Up ArgoCD

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Login via CLI
argocd login localhost:8080
```

### Step 3: Create Application Structure

```yaml
# app-of-apps.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp-environments
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/argocd-apps
    targetRevision: HEAD
    path: environments
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Step 4: Deploy Applications

```bash
# Deploy app-of-apps
kubectl apply -f app-of-apps.yaml

# Verify applications
argocd app list
argocd app get webapp-development
argocd app get webapp-production

# Sync applications
argocd app sync webapp-development
argocd app sync webapp-production
```

### Step 5: Set Up CI Pipeline

```yaml
# .github/workflows/ci.yaml
# (Use the complete GitHub Actions pipeline from above)
```

### Step 6: Test the Pipeline

```bash
# Make a code change
echo "console.log('New feature');" >> src/app.js
git add .
git commit -m "Add new feature"
git push origin main

# Watch CI pipeline
# Monitor ArgoCD for automatic deployment
argocd app get webapp-development
kubectl get pods -n webapp-dev
```

### Step 7: Implement Progressive Delivery

```bash
# Install Argo Rollouts
kubectl create namespace argo-rollouts
kubectl apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml

# Deploy canary rollout
kubectl apply -f canary-deployment.yaml

# Test canary deployment
kubectl argo rollouts promote webapp-canary -n webapp-prod
```

### Validation Checklist

- [ ] ArgoCD successfully installed and accessible
- [ ] Applications automatically sync from Git
- [ ] CI pipeline builds and pushes images
- [ ] Manifest updates trigger deployments
- [ ] Multi-environment deployments work
- [ ] Progressive delivery strategies function
- [ ] Monitoring and notifications configured
- [ ] Rollback procedures tested

## 📋 GitOps Best Practices

### Repository Structure

1. **Separation of Concerns**: Keep app code and manifests in separate repos
2. **Environment Branches**: Use branches or directories for environments
3. **Atomic Commits**: Make small, focused commits
4. **Pull Requests**: Use PRs for all changes
5. **Signed Commits**: Sign commits for security

### Security

1. **Least Privilege**: Limit GitOps agent permissions
2. **Secrets Management**: Use external secret management
3. **Image Scanning**: Scan container images for vulnerabilities
4. **Admission Controllers**: Implement policy enforcement
5. **Network Policies**: Restrict network access

### Monitoring

1. **Deployment Metrics**: Monitor deployment success rates
2. **Drift Detection**: Alert on configuration drift
3. **Application Health**: Monitor application health
4. **Resource Usage**: Track resource consumption
5. **Audit Logs**: Maintain audit trails

### Troubleshooting

1. **Observability**: Implement comprehensive logging
2. **Health Checks**: Use meaningful health checks
3. **Rollback Plans**: Have clear rollback procedures
4. **Incident Response**: Define incident response processes
5. **Documentation**: Maintain runbooks

## 🔍 Troubleshooting CI/CD and GitOps

### Common ArgoCD Issues

```bash
# Check ArgoCD components
kubectl get pods -n argocd

# Check application status
argocd app get webapp-prod

# View application logs
kubectl logs -n argocd deployment/argocd-application-controller

# Refresh application
argocd app refresh webapp-prod

# Hard refresh (ignore cache)
argocd app refresh webapp-prod --hard
```

### Common Flux Issues

```bash
# Check Flux components
flux get all

# Check source repositories
flux get sources git

# Check kustomizations
flux get kustomizations

# Force reconciliation
flux reconcile source git webapp-source
flux reconcile kustomization webapp

# Check logs
kubectl logs -n flux-system deployment/source-controller
```

### Debugging Deployments

```bash
# Check rollout status
kubectl argo rollouts get rollout webapp-rollout

# View rollout history
kubectl argo rollouts history webapp-rollout

# Check analysis results
kubectl get analysisrun -n webapp-prod

# Abort rollout
kubectl argo rollouts abort webapp-rollout

# Promote rollout
kubectl argo rollouts promote webapp-rollout
```

## 📝 Next Steps

Continue your Kubernetes journey with:

- [Cluster Administration](./11-cluster-administration.md) - Learn production cluster management
- [Advanced Topics](./13-advanced-topics.md) - Explore service mesh and operators

---

**💡 Key Takeaway**: GitOps provides a declarative approach to continuous deployment, enabling reliable, auditable, and automated delivery pipelines. Combine with progressive delivery strategies for safe production deployments.