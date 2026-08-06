# Kubernetes Deployments with Kustomize & ArgoCD

[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kustomize.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argoproj.github.io/cd/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

A production-grade Kustomize project for deploying microservices (API, Worker, Frontend) across dev, test, and prod environments with ArgoCD GitOps integration. Designed to work with the companion [`terraform-aws-infrastructure`](https://github.com/benabdallahala4-stack/terraform-aws-infrastructure) repository for full-stack AWS infrastructure provisioning.

---

## GitOps Flow

```mermaid
flowchart LR
    Dev["Developer"] -->|git push| GH["GitHub Repository"]
    GH -->|watches| ArgoCD["ArgoCD"]

    subgraph Kustomize["Kustomize Build"]
        Base["base/"] --> DevOvl["overlays/dev"]
        Base --> TestOvl["overlays/test"]
        Base --> ProdOvl["overlays/prod"]
    end

    GH --> Kustomize

    ArgoCD -->|auto-sync| DevCluster["DEV\n(app-dev namespace)"]
    ArgoCD -->|auto-sync| TestCluster["TEST\n(app-test namespace)"]
    ArgoCD -->|manual approval| ProdCluster["PROD\n(app-prod namespace)"]

    DevCluster -->|promote| TestCluster
    TestCluster -->|promote| ProdCluster

    subgraph EKS["Amazon EKS Cluster"]
        DevCluster
        TestCluster
        ProdCluster
    end
```

---

## Application Architecture

```mermaid
flowchart TB
    Client["Client"] --> Ingress["Ingress Controller\n(NGINX)"]

    Ingress -->|"/* path"| Frontend["Frontend\n:3000"]
    Ingress -->|"/api/* path"| API["API\n:8080"]

    Frontend -->|HTTP| API

    API -->|reads/writes| RDS["RDS PostgreSQL"]
    API -->|cache| Redis["ElastiCache Redis"]
    API -->|publishes| SQS["SQS Queue"]

    SQS -->|pulls messages| Worker["Worker\n:9090 metrics"]
    Worker -->|reads/writes| RDS

    subgraph External Services
        RDS
        Redis
        SQS
    end
```

---

## Project Structure

```
kustomize-deployments/
├── base/                              # Shared base manifests
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   ├── api/
│   │   ├── kustomization.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── configmap.yaml
│   │   ├── hpa.yaml
│   │   ├── ingress.yaml
│   │   ├── pdb.yaml
│   │   └── serviceaccount.yaml
│   ├── frontend/
│   │   ├── kustomization.yaml
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── configmap.yaml
│   │   ├── hpa.yaml
│   │   ├── ingress.yaml
│   │   ├── pdb.yaml
│   │   └── serviceaccount.yaml
│   └── worker/
│       ├── kustomization.yaml
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── configmap.yaml
│       ├── hpa.yaml
│       ├── pdb.yaml
│       └── serviceaccount.yaml
├── overlays/                          # Environment-specific overrides
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   ├── namespace-patch.yaml
│   │   ├── api-patch.yaml
│   │   ├── frontend-patch.yaml
│   │   ├── worker-patch.yaml
│   │   ├── configmap-patch.yaml
│   │   └── replica-patch.yaml
│   ├── test/
│   │   ├── kustomization.yaml
│   │   ├── namespace-patch.yaml
│   │   ├── api-patch.yaml
│   │   ├── frontend-patch.yaml
│   │   ├── worker-patch.yaml
│   │   ├── configmap-patch.yaml
│   │   └── replica-patch.yaml
│   └── prod/
│       ├── kustomization.yaml
│       ├── namespace-patch.yaml
│       ├── api-patch.yaml
│       ├── frontend-patch.yaml
│       ├── worker-patch.yaml
│       ├── configmap-patch.yaml
│       └── replica-patch.yaml
├── components/                        # Reusable Kustomize components
│   ├── monitoring/
│   │   ├── kustomization.yaml
│   │   ├── service-monitor.yaml
│   │   └── prometheus-rules.yaml
│   ├── network-policies/
│   │   ├── kustomization.yaml
│   │   ├── default-deny.yaml
│   │   ├── allow-ingress.yaml
│   │   └── allow-dns.yaml
│   └── resource-quotas/
│       ├── kustomization.yaml
│       ├── resource-quota.yaml
│       └── limit-range.yaml
└── argocd/                            # ArgoCD application definitions
    ├── appproject.yaml
    ├── dev/
    │   ├── application.yaml
    │   └── applicationset.yaml
    ├── test/
    │   ├── application.yaml
    │   └── applicationset.yaml
    └── prod/
        ├── application.yaml
        └── applicationset.yaml
```

---

## Services

### Microservice Overview

| Service | Component | Container Port | Service Port | Description |
|---------|-----------|---------------|-------------|-------------|
| **API** | backend | 8080 | 80 | REST API serving `/api/*` routes, connects to PostgreSQL and Redis |
| **Frontend** | ui | 3000 | 80 | Web UI served at `/*`, communicates with the API service |
| **Worker** | background | 9090 (metrics) | 9090 (headless) | Background job processor pulling from SQS, writes to PostgreSQL |

### Replicas per Environment

| Service | Dev | Test | Prod |
|---------|-----|------|------|
| API | 1 (HPA: 1-1) | 2 (HPA: 2-4) | 3 (HPA: 3-10) |
| Frontend | 1 (HPA: 1-1) | 2 (HPA: 2-4) | 3 (HPA: 3-10) |
| Worker | 1 (HPA: 1-1) | 2 (HPA: 2-4) | 3 (HPA: 3-10) |

### Resource Limits per Environment

| Service | Dev Requests | Dev Limits | Test Requests | Test Limits | Prod Requests | Prod Limits |
|---------|-------------|-----------|--------------|------------|--------------|------------|
| API | 100m / 128Mi | 250m / 256Mi | 250m / 256Mi | 500m / 512Mi | 500m / 512Mi | 1 CPU / 1Gi |
| Frontend | 100m / 128Mi | 250m / 256Mi | 250m / 256Mi | 500m / 512Mi | 500m / 512Mi | 1 CPU / 1Gi |
| Worker | 100m / 128Mi | 250m / 256Mi | 250m / 256Mi | 500m / 512Mi | 500m / 512Mi | 1 CPU / 1Gi |

---

## Environments

| Property | Dev | Test | Prod |
|----------|-----|------|------|
| **Namespace** | `app-dev` | `app-test` | `app-prod` |
| **Name Prefix** | `dev-` | `test-` | `prod-` |
| **Replicas** | 1 | 2 | 3 |
| **HPA Range** | 1-1 (disabled) | 2-4 | 3-10 |
| **CPU Request / Limit** | 100m / 250m | 250m / 500m | 500m / 1 CPU |
| **Memory Request / Limit** | 128Mi / 256Mi | 256Mi / 512Mi | 512Mi / 1Gi |
| **Log Level** | `debug` | `info` | `warn` |
| **Image Tag** | `latest` | `rc-latest` | `stable` |
| **Worker Concurrency** | 2 | 5 | 10 |
| **ArgoCD Sync Policy** | Automated (prune + self-heal) | Automated (prune + self-heal) | Manual |
| **Monitoring** | Enabled | Enabled | Enabled |
| **Network Policies** | Enabled | Enabled | Enabled |
| **Resource Quotas** | Disabled | Enabled | Enabled |
| **Pod Anti-Affinity** | No | No | Yes |
| **Topology Spread** | No | No | Yes (zone + hostname) |

---

## Components

### Monitoring

**Path:** `components/monitoring/`

Deploys Prometheus monitoring resources for all microservices.

- **ServiceMonitor** (`service-monitor.yaml`) -- Configures Prometheus to scrape `/metrics` endpoints on both `http` and `metrics` ports at 30-second intervals with a 10-second scrape timeout.
- **PrometheusRule** (`prometheus-rules.yaml`) -- Defines four alerting rules:
  - `HighErrorRate` (critical) -- Fires when 5xx error rate exceeds 5% over 5 minutes
  - `HighLatency` (warning) -- Fires when p99 latency exceeds 1 second over 5 minutes
  - `PodCrashLooping` (critical) -- Fires when a pod restarts more than 5 times in 1 hour
  - `HighMemoryUsage` (warning) -- Fires when memory usage exceeds 90% of the limit

### Network Policies

**Path:** `components/network-policies/`

Implements a zero-trust network model for the microservices namespace.

- **Default Deny** (`default-deny.yaml`) -- Denies all ingress traffic to pods by default
- **Allow Ingress** (`allow-ingress.yaml`) -- Permits traffic from the `ingress-nginx` namespace to microservices pods on ports 8080, 3000, and 9090
- **Allow DNS** (`allow-dns.yaml`) -- Permits DNS egress (UDP/TCP port 53) to `kube-dns` in `kube-system`

### Resource Quotas

**Path:** `components/resource-quotas/`

Enforces resource governance at the namespace level (enabled in test and prod only).

- **ResourceQuota** (`resource-quota.yaml`) -- Limits namespace consumption:
  - CPU: 8 cores requests / 16 cores limits
  - Memory: 16Gi requests / 32Gi limits
  - Max pods: 50 | Services: 20 | ConfigMaps: 30 | PVCs: 10
- **LimitRange** (`limit-range.yaml`) -- Sets per-container defaults and bounds:
  - Default: 500m CPU / 512Mi memory
  - Default request: 100m CPU / 128Mi memory
  - Max per container: 2 CPU / 2Gi memory
  - Max per pod: 4 CPU / 4Gi memory

---

## Quick Start

### Prerequisites

- `kubectl` configured with cluster access
- `kustomize` v5+ (or `kubectl` v1.14+ with built-in kustomize)
- ArgoCD installed on the cluster (for GitOps deployment)

### Validate Overlays

Preview the rendered manifests for each environment without applying:

```bash
# Dev environment
kubectl kustomize overlays/dev

# Test environment
kubectl kustomize overlays/test

# Prod environment
kubectl kustomize overlays/prod
```

### Apply Directly (without ArgoCD)

```bash
# Deploy to dev
kubectl apply -k overlays/dev

# Deploy to test
kubectl apply -k overlays/test

# Deploy to prod
kubectl apply -k overlays/prod
```

### Deploy with ArgoCD

```bash
# 1. Create the AppProject (defines RBAC and allowed destinations)
kubectl apply -f argocd/appproject.yaml

# 2. Deploy the Application for the desired environment
kubectl apply -f argocd/dev/application.yaml
kubectl apply -f argocd/test/application.yaml
kubectl apply -f argocd/prod/application.yaml

# Or use ApplicationSets for per-service granularity
kubectl apply -f argocd/dev/applicationset.yaml
```

---

## ArgoCD Configuration

### AppProject

Defined in `argocd/appproject.yaml`. The `microservices` project scopes all deployments:

- **Source repos:** Only `https://github.com/benabdallahala4-stack/kustomize-deployments.git`
- **Destinations:** `app-dev`, `app-test`, and `app-prod` namespaces on the local cluster
- **Cluster resources:** Whitelists `Namespace` and `NetworkPolicy`
- **RBAC roles:**
  - `dev-deployer` -- Can sync and view applications
  - `prod-deployer` -- Can sync and view, but cannot override applications
- **Orphaned resources:** Warning enabled to detect drift

### Application (per environment)

Each environment has an `Application` manifest that deploys the full stack:

| Property | Dev | Test | Prod |
|----------|-----|------|------|
| **Kustomize Path** | `overlays/dev` | `overlays/test` | `overlays/prod` |
| **Target Revision** | `HEAD` | `HEAD` | `HEAD` |
| **Auto Sync** | Yes (prune + self-heal) | Yes (prune + self-heal) | No (manual) |
| **Retry Limit** | 5 | 5 | 3 |
| **Retry Max Duration** | 3m | 3m | 5m |
| **Slack Notifications** | `microservices-dev` | `microservices-test` | `microservices-prod` + `microservices-prod-alerts` |
| **Server-Side Apply** | Yes | Yes | Yes |

All environments ignore `/spec/replicas` differences on Deployments to avoid conflicts with HPA.

### ApplicationSet (per environment)

Each environment also includes an `ApplicationSet` that uses a list generator to create individual ArgoCD Applications per service (`api`, `worker`, `frontend`). This provides more granular visibility and control in the ArgoCD dashboard, allowing you to sync or roll back individual services independently.

---

## Customization Guide

### Add a New Microservice

1. **Create the base manifests:**

```bash
mkdir base/my-service
```

2. **Add the required YAML files** (follow the existing patterns in `base/api/`):
   - `kustomization.yaml` -- List all resources and set `commonLabels`
   - `deployment.yaml` -- Define the pod spec with security context, probes, and resource defaults
   - `service.yaml` -- ClusterIP service mapping
   - `configmap.yaml` -- Environment-specific configuration
   - `hpa.yaml` -- Autoscaling rules
   - `pdb.yaml` -- Pod disruption budget
   - `serviceaccount.yaml` -- With IRSA annotation if needed
   - `ingress.yaml` -- Only if the service needs external exposure

3. **Register in the base kustomization:**

```yaml
# base/kustomization.yaml
resources:
  - namespace.yaml
  - api
  - worker
  - frontend
  - my-service    # Add this
```

4. **Create overlay patches** for each environment (`overlays/dev/`, `overlays/test/`, `overlays/prod/`):
   - `my-service-patch.yaml` -- Resource limit overrides
   - Update `configmap-patch.yaml` -- Add environment-specific config
   - Update `replica-patch.yaml` -- Add HPA overrides
   - Update `kustomization.yaml` -- Reference the new patches and image

5. **Add to ArgoCD ApplicationSets** -- Add a new element to the list generator:

```yaml
# In each argocd/<env>/applicationset.yaml
generators:
  - list:
      elements:
        # ...existing services...
        - service: my-service
          component: your-component
          port: "YOUR_PORT"
```

### Add a New Environment

1. **Create the overlay directory:**

```bash
mkdir overlays/staging
```

2. **Create a `kustomization.yaml`** referencing `../../base` with the appropriate namespace, name prefix, image tags, and component selections.

3. **Create patch files** for deployments, configmaps, and replicas (use an existing overlay as a template).

4. **Create ArgoCD manifests:**

```bash
mkdir argocd/staging
```

5. **Add the new namespace** to the AppProject destinations in `argocd/appproject.yaml`.

### Modify Resource Limits

Edit the environment-specific deployment patch. For example, to change API limits in prod:

```yaml
# overlays/prod/api-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  template:
    spec:
      containers:
        - name: api
          resources:
            requests:
              cpu: 750m        # Updated
              memory: 768Mi    # Updated
            limits:
              cpu: "1.5"       # Updated
              memory: 1.5Gi    # Updated
```

### Add Environment Variables

**For non-sensitive values**, add them to the configmap patch:

```yaml
# overlays/dev/configmap-patch.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  MY_NEW_VAR: "my-value"    # Add this
```

**For sensitive values**, reference a Secret in the deployment:

```yaml
env:
  - name: MY_SECRET
    valueFrom:
      secretKeyRef:
        name: api-secrets
        key: my-secret-key
```

Secrets should be managed externally (e.g., AWS Secrets Manager with External Secrets Operator, or sealed-secrets).

---

## Companion Repository

This project is designed to work alongside the [**terraform-aws-infrastructure**](https://github.com/benabdallahala4-stack/terraform-aws-infrastructure) repository, which provisions the underlying AWS infrastructure:

- **Amazon EKS** cluster where these manifests are deployed
- **RDS PostgreSQL** database referenced by the API and Worker services
- **ElastiCache Redis** used by the API for caching
- **SQS Queues** consumed by the Worker service
- **VPC, subnets, and security groups** providing network isolation
- **IAM roles** referenced by ServiceAccount IRSA annotations

The Terraform repository outputs (cluster endpoint, database endpoints, queue URLs) feed into the ConfigMap values used by the Kustomize overlays.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author

**Alaeddine Ben Abdallah**

- GitHub: [@benabdallahala4-stack](https://github.com/benabdallahala4-stack)
