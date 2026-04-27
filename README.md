# apps

This repository contains Helm charts for the retail-store-sample-app microservices and shared platform components.

## Directory Structure

```
apps/
├── charts/
│   ├── ui/           # UI service chart
│   ├── cart/         # Cart service chart
│   ├── catalog/      # Catalog service chart
│   ├── checkout/     # Checkout service chart
│   ├── orders/       # Orders service chart
│   └── platform/     # Shared platform chart
└── README.md
```

## Charts Overview

### Service Charts (ui, cart, catalog, checkout, orders)

Each microservice has its own Helm chart with:

- **Chart.yaml**: Chart metadata
- **values.yaml**: Default values
- **values-dev.yaml**: Development environment overrides
- **values-stage.yaml**: Staging environment overrides
- **values-prod.yaml**: Production environment overrides
- **templates/**: Kubernetes manifests
  - deployment.yaml
  - service.yaml
  - ingress.yaml
  - configmap.yaml
  - hpa.yaml
  - pdb.yaml
  - serviceaccount.yaml
  - _helpers.tpl

### Platform Chart

Shared infrastructure components:
- NGINX Ingress Controller configuration
- Cert-Manager issuers
- Redis/PostgreSQL databases
- Monitoring stack (Prometheus, Grafana)
- Shared ConfigMaps and Secrets

## Features

### Per-Service Features
- **HPA**: Horizontal Pod Autoscaling based on CPU utilization
- **PDB**: Pod Disruption Budgets for high availability
- **Ingress**: Path-based routing with TLS termination
- **Resources**: Configurable requests/limits
- **Probes**: Liveness and readiness probes
- **ConfigMaps**: Environment-specific configuration

### Environment Overlays
- **dev**: Minimal resources, staging certificates, auto-scaling 1-2 replicas
- **stage**: Medium resources, production certificates, auto-scaling 2-5 replicas
- **prod**: High resources, production certificates, auto-scaling 3-10 replicas

## Installation

### Prerequisites
- Kubernetes cluster with Helm 3
- Ingress controller (NGINX)
- Cert-Manager
- Metrics Server

### Install Platform Chart

```bash
helm install platform ./charts/platform -n platform --create-namespace
```

### Install Service Charts

```bash
# Development
helm install ui ./charts/ui -f ./charts/ui/values-dev.yaml -n dev
helm install cart ./charts/cart -f ./charts/cart/values-dev.yaml -n dev
helm install catalog ./charts/catalog -f ./charts/catalog/values-dev.yaml -n dev
helm install checkout ./charts/checkout -f ./charts/checkout/values-dev.yaml -n dev
helm install orders ./charts/orders -f ./charts/orders/values-dev.yaml -n dev

# Staging
helm install ui ./charts/ui -f ./charts/ui/values-stage.yaml -n stage
# ... repeat for other services

# Production
helm install ui ./charts/ui -f ./charts/ui/values-prod.yaml -n prod
# ... repeat for other services
```

## Validation

### Helm Lint
```bash
helm lint ./charts/ui
helm lint ./charts/cart
# ... etc
```

### Template Validation
```bash
helm template ui ./charts/ui -f ./charts/ui/values-dev.yaml
```

### Schema Validation
Each chart includes `values.schema.json` for validation:
```bash
helm template ui ./charts/ui -f ./charts/ui/values-dev.yaml --validate
```

## Ingress Routing

The services are exposed via path-based routing:

- `ui.dev.corp.example.internal/` → UI service
- `ui.dev.corp.example.internal/cart` → Cart service
- `ui.dev.corp.example.internal/catalog` → Catalog service
- `ui.dev.corp.example.internal/checkout` → Checkout service
- `ui.dev.corp.example.internal/orders` → Orders service

## Monitoring

### HPA Scaling
Monitor scaling events:
```bash
kubectl get hpa -A
kubectl describe hpa ui -n dev
```

### Pod Disruption Budgets
Check PDB status:
```bash
kubectl get pdb -A
```

### Resource Usage
Monitor resource consumption:
```bash
kubectl top pods -n dev
kubectl top nodes
```

## Troubleshooting

### Service Not Accessible
1. Check ingress: `kubectl get ingress -n dev`
2. Check service: `kubectl get svc -n dev`
3. Check pods: `kubectl get pods -n dev`
4. Check logs: `kubectl logs deployment/ui -n dev`

### TLS Certificate Issues
1. Check certificate status: `kubectl get certificate -n dev`
2. Check cert-manager logs: `kubectl logs -n cert-manager deployment/cert-manager`

### HPA Not Scaling
1. Check metrics: `kubectl get --raw /apis/metrics.k8s.io/v1beta1/pods`
2. Check HPA conditions: `kubectl describe hpa ui -n dev`

## Security

- **Image Digests**: Use specific image tags, avoid `:latest`
- **Resource Limits**: Enforced to prevent resource exhaustion
- **Network Policies**: Restrict pod-to-pod communication
- **RBAC**: Service accounts with minimal permissions
- **Secrets**: Sensitive data in SealedSecrets

## CI/CD Integration

### Pre-commit Hooks
- `helm lint` on all charts
- `helm template` validation
- YAML linting
- Schema validation

### Automated Testing
- Unit tests for templates
- Integration tests with kind
- Security scanning with Trivy
