# Configuration Reference

All configuration is done via Helm values. Below is a complete reference of available options.

## Image Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `image.backend.repository` | Backend image repository | `infrajump/ingress_manager` |
| `image.backend.tag` | Backend image tag | `latest` |
| `image.backend.pullPolicy` | Backend image pull policy | `Always` |
| `image.frontend.repository` | Frontend image repository | `infrajump/ingress_manager` |
| `image.frontend.tag` | Frontend image tag | `frontend-latest` |
| `image.frontend.pullPolicy` | Frontend image pull policy | `Always` |

## Authentication

| Parameter | Description | Default |
|-----------|-------------|---------|
| `auth.enabled` | Enable authentication | `true` |
| `auth.adminUsername` | Admin username | `admin` |
| `auth.adminPassword` | Admin password (auto-generated if empty) | `""` |
| `auth.sessionTimeout` | Session timeout in seconds | `86400` |

## Backend Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `backend.replicaCount` | Number of backend replicas | `1` |
| `backend.service.type` | Backend service type | `ClusterIP` |
| `backend.service.port` | Backend service port | `8080` |
| `backend.resources` | Backend resource limits/requests | `{}` |

## Frontend Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `frontend.replicaCount` | Number of frontend replicas | `1` |
| `frontend.service.type` | Frontend service type | `ClusterIP` |
| `frontend.service.port` | Frontend service port | `80` |
| `frontend.resources.limits.cpu` | Frontend CPU limit | `100m` |
| `frontend.resources.limits.memory` | Frontend memory limit | `128Mi` |
| `frontend.resources.requests.cpu` | Frontend CPU request | `25m` |
| `frontend.resources.requests.memory` | Frontend memory request | `32Mi` |

## Frontend Ingress

| Parameter | Description | Default |
|-----------|-------------|---------|
| `frontend.ingress.enabled` | Enable Ingress | `false` |
| `frontend.ingress.className` | Ingress class name | `""` |
| `frontend.ingress.annotations` | Ingress annotations | `{}` |
| `frontend.ingress.hosts` | Ingress hosts configuration | `[]` |
| `frontend.ingress.tls` | Ingress TLS configuration | `[]` |

### Ingress Example

```yaml
frontend:
  ingress:
    enabled: true
    className: nginx
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt-prod
    hosts:
      - host: ingress-manager.example.com
        paths:
          - path: /
            pathType: Prefix
    tls:
      - secretName: ingress-manager-tls
        hosts:
          - ingress-manager.example.com
```

## PostgreSQL Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `postgres.deploy.enabled` | Deploy PostgreSQL | `true` |
| `postgres.image.repository` | PostgreSQL image | `postgres` |
| `postgres.image.tag` | PostgreSQL version | `16-alpine` |
| `postgres.user` | Database user | `postgres` |
| `postgres.password` | Database password (auto-generated if empty) | `""` |
| `postgres.database` | Database name | `ingress_manager` |
| `postgres.persistence.enabled` | Enable persistence | `true` |
| `postgres.persistence.size` | Storage size | `5Gi` |
| `postgres.persistence.storageClass` | Storage class | `""` |
| `postgres.resources.limits.cpu` | CPU limit | `500m` |
| `postgres.resources.limits.memory` | Memory limit | `512Mi` |
| `postgres.resources.requests.cpu` | CPU request | `100m` |
| `postgres.resources.requests.memory` | Memory request | `128Mi` |

### External PostgreSQL

To use an external PostgreSQL database:

```yaml
postgres:
  deploy:
    enabled: false

backend:
  env:
    - name: POSTGRES_HOST
      value: "your-postgres-host"
    - name: POSTGRES_PORT
      value: "5432"
    - name: POSTGRES_USER
      value: "your-user"
    - name: POSTGRES_PASSWORD
      valueFrom:
        secretKeyRef:
          name: your-secret
          key: password
    - name: POSTGRES_DB
      value: "your-database"
```

## Redis Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `redis.deploy.enabled` | Deploy Redis | `true` |
| `redis.image.repository` | Redis image | `redis` |
| `redis.image.tag` | Redis version | `7-alpine` |
| `redis.password` | Redis password | `""` |
| `redis.persistence.enabled` | Enable persistence | `true` |
| `redis.persistence.size` | Storage size | `1Gi` |
| `redis.persistence.storageClass` | Storage class | `""` |
| `redis.resources.limits.cpu` | CPU limit | `200m` |
| `redis.resources.limits.memory` | Memory limit | `256Mi` |
| `redis.resources.requests.cpu` | CPU request | `50m` |
| `redis.resources.requests.memory` | Memory request | `64Mi` |

### External Redis

To use an external Redis:

```yaml
redis:
  deploy:
    enabled: false

backend:
  redis:
    addr: "your-redis-host:6379"
    password: "your-password"
    db: 0
```

## DNS Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `dns.cloudflare.enabled` | Enable Cloudflare integration | `false` |
| `dns.cloudflare.zone` | Cloudflare zone | `""` |
| `dns.cloudflare.apiTokenSecret.create` | Create API token secret | `false` |
| `dns.cloudflare.apiTokenSecret.value` | Cloudflare API token | `""` |

### Cloudflare Example

```yaml
dns:
  cloudflare:
    enabled: true
    zone: "example.com"
    apiTokenSecret:
      create: true
      value: "your-cloudflare-api-token"
```

## RBAC Configuration

| Parameter | Description | Default |
|-----------|-------------|---------|
| `rbac.create` | Create RBAC resources | `true` |
| `rbac.createClusterAdmin` | Create cluster-admin binding | `true` |
| `serviceAccount.create` | Create service account | `true` |
| `serviceAccount.name` | Service account name | `""` |

## Resource Scheduling

| Parameter | Description | Default |
|-----------|-------------|---------|
| `nodeSelector` | Node selector for all pods | `{}` |
| `tolerations` | Tolerations for all pods | `[]` |
| `affinity` | Affinity rules for all pods | `{}` |

## Example: Production Configuration

```yaml
auth:
  adminPassword: "secure-password-here"

frontend:
  service:
    type: LoadBalancer
  resources:
    limits:
      cpu: 200m
      memory: 256Mi
    requests:
      cpu: 100m
      memory: 128Mi

backend:
  resources:
    limits:
      cpu: 1000m
      memory: 1Gi
    requests:
      cpu: 250m
      memory: 256Mi

postgres:
  password: "secure-db-password"
  persistence:
    size: 20Gi
    storageClass: "gp3"
  resources:
    limits:
      cpu: 2000m
      memory: 2Gi

redis:
  persistence:
    size: 5Gi
    storageClass: "gp3"
```

## Example: Minimal Configuration

```yaml
frontend:
  service:
    type: LoadBalancer
```

All other values will use defaults with auto-generated passwords.
