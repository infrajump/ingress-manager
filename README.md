# Ingress Manager

A Kubernetes Ingress management UI with support for multiple ingress controllers.

## Overview

Ingress Manager provides a web-based interface for managing Kubernetes Ingress resources across multiple clusters. It supports various ingress controllers including NGINX, Traefik, HAProxy, Kong, and others.

### Key Features

- Multi-cluster management from a single interface
- Support for multiple ingress controller types
- DNS management integration (Cloudflare, AWS Route53, Azure DNS, GCP Cloud DNS)
- Certificate management with cert-manager integration
- Ingress migration between controllers
- Project-based organization

## Quick Start

```bash
helm install ingress-manager oci://registry-1.docker.io/infrajump/ingress-manager \
  -n ingress-manager --create-namespace
```

Access the application:

```bash
kubectl port-forward svc/ingress-manager-frontend 8080:80 -n ingress-manager
```

Open http://localhost:8080 in your browser.

Get admin password:

```bash
kubectl get secret ingress-manager-auth -n ingress-manager \
  -o jsonpath="{.data.admin-password}" | base64 -d && echo
```

Default username: `admin`

## Documentation

- [Installation Guide](./INSTALLATION.md)
- [Configuration Reference](./CONFIGURATION.md)

## Requirements

- Kubernetes 1.23+
- Helm 3.8+
- Persistent Volume provisioner (for data persistence)

## Architecture

The application consists of the following components:

| Component | Description |
|-----------|-------------|
| Backend | Go-based API server |
| Frontend | React-based web UI |
| PostgreSQL | Primary data storage |
| Redis | Caching layer |

## License

MIT License
