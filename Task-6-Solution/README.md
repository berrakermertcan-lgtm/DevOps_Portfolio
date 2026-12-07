# Task 6 — Rancher RKE2 Kubernetes & Automated CD

## Project Overview

Deployment of a full-stack Real Estate application on a self-managed
RKE2 Kubernetes cluster hosted on AWS EC2 and managed through Rancher.

The project integrates automated application delivery, centralized
logging, Kubernetes access management, and cluster visualization.

## Technologies

- AWS EC2 & ECR
- Rancher
- RKE2 Kubernetes
- Helm
- Jenkins
- Traefik Ingress
- Grafana Loki
- Grafana Alloy
- Grafana
- Lens
- Git & GitHub

## Architecture

```mermaid
flowchart TD
    A[GitHub] --> B[Jenkins ALL-CD Pipeline]
    B --> C[Helm Deployment]
    D[AWS ECR] --> E[RKE2 Kubernetes Cluster]
    C --> E
    F[Rancher] --> E
    G[Lens] --> E
    E --> H[Traefik Ingress]
    H --> I[Frontend]
    I --> J[Backend]
    J --> K[PostgreSQL]
    E --> L[Grafana Alloy]
    L --> M[Loki]
    M --> N[Grafana]
```

## CI/CD Pipeline

The Jenkins ALL-CD pipeline automates:

1. Source code checkout from GitHub
2. Kubernetes authentication
3. AWS ECR credential refresh
4. Helm chart validation
5. Application deployment
6. Kubernetes rollout verification

## Security

- Namespace-scoped Kubernetes RBAC
- Service Account-based authentication
- Jenkins-managed kubeconfig credentials
- IAM role-based AWS authentication
- Automated ECR authentication
- Restricted security group access
- Kubernetes Secrets for application credentials

## Centralized Logging

Grafana Alloy collects Kubernetes pod logs and forwards them
to Loki. Grafana provides centralized log exploration and
visualization.

## Deployment Results

- RKE2 cluster successfully provisioned
- Frontend, backend and PostgreSQL pods running
- Helm deployment successfully completed
- Application accessible through Traefik
- Backend API endpoints responding successfully
- Centralized application logs verified
- Jenkins ALL-CD Build #2: SUCCESS

## Screenshots

### Rancher Cluster Provisioning

![Rancher](screenshots/rancher-cluster-provisioning.png)

### Kubernetes Cluster Overview

![Lens](screenshots/lens-cluster.png)

### Application Pods

![Pods](screenshots/lens-pods.png)

### Real Estate Application

![Application](screenshots/application.png)

### Centralized Logging

![Grafana](screenshots/grafana-loki-logs.png)

### Logging Infrastructure

![Logging Pods](screenshots/lens-logging-pods.png)

### Successful Jenkins Pipeline

![Jenkins](screenshots/jenkins-all-cd-success.png)

## Limitations and Future Improvements

This implementation is a learning environment rather than
a production-ready infrastructure.

Future improvements include:

- Multi-node high-availability Kubernetes cluster
- Persistent database and logging storage
- Automated Kubernetes credential rotation
- CPU and memory resource optimization
- Trusted TLS certificates
- Automated application and logging smoke tests
- Dynamic container image version management

Full end-to-end application functionality has not been validated.
The deployment pipeline is manually triggered and uses predefined
container image tags.

## Project Status

Core infrastructure, application deployment, centralized logging,
and automated continuous delivery successfully implemented.
