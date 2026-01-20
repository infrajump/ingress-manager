# Installation Guide

## Prerequisites

- Kubernetes cluster (1.23+)
- Helm 3.8+
- kubectl configured with cluster access
- Storage class for persistent volumes

## Installation Methods

### Method 1: OCI Registry (Recommended)

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace
```

### Method 2: With Custom Values

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace \
  -f values.yaml
```

### Method 3: With Inline Parameters

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace \
  --set frontend.service.type=LoadBalancer \
  --set auth.adminPassword=your-secure-password
```

## Access Options

### Option 1: Port Forward (Development)

```bash
kubectl port-forward svc/ingress-manager-frontend 8080:80 -n ingress-manager
```

Access at http://localhost:8080

### Option 2: LoadBalancer

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace \
  --set frontend.service.type=LoadBalancer
```

Get external IP:

```bash
kubectl get svc ingress-manager-frontend -n ingress-manager
```

### Option 3: Ingress

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace \
  --set frontend.ingress.enabled=true \
  --set frontend.ingress.className=nginx \
  --set frontend.ingress.hosts[0].host=ingress-manager.example.com \
  --set frontend.ingress.hosts[0].paths[0].path=/ \
  --set frontend.ingress.hosts[0].paths[0].pathType=Prefix
```

## Post-Installation

### Get Admin Credentials

Username: `admin`

Password:
```bash
kubectl get secret ingress-manager-auth -n ingress-manager \
  -o jsonpath="{.data.admin-password}" | base64 -d && echo
```

### Get Database Password

```bash
kubectl get secret ingress-manager-postgres -n ingress-manager \
  -o jsonpath="{.data.postgres-password}" | base64 -d && echo
```

### Verify Installation

```bash
kubectl get pods -n ingress-manager
```

All pods should be in `Running` state:

```
NAME                                        READY   STATUS    RESTARTS   AGE
ingress-manager-backend-xxx                 1/1     Running   0          1m
ingress-manager-frontend-xxx                1/1     Running   0          1m
ingress-manager-postgres-0                  1/1     Running   0          1m
ingress-manager-redis-xxx                   1/1     Running   0          1m
```

## Upgrade

```bash
helm upgrade ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager
```

## Uninstall

```bash
helm uninstall ingress-manager -n ingress-manager
kubectl delete namespace ingress-manager
```

Note: This will delete all data. To preserve data, backup the PostgreSQL database before uninstalling.

## Troubleshooting

### Pods not starting

Check pod logs:
```bash
kubectl logs -l app.kubernetes.io/name=ingress-manager -n ingress-manager
```

### Database connection issues

Verify PostgreSQL is running:
```bash
kubectl get pods -l app.kubernetes.io/component=postgres -n ingress-manager
```

### Redis connection issues

Verify Redis is running:
```bash
kubectl get pods -l app.kubernetes.io/component=redis -n ingress-manager
```
