# AWS & DevOps Engineering Portfolio

## Project Overview

A six-stage, end-to-end DevOps engineering project demonstrating cloud infrastructure automation, configuration management, CI/CD, containerization, Kubernetes orchestration, monitoring and centralized logging on AWS.

Developed as part of my hands-on AWS & DevOps Engineering training at TechPro Education.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Cloud Computing | AWS, EC2, ECR, EKS, IAM, VPC, ALB |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| CI/CD | Jenkins |
| Containerization | Docker, Docker Compose |
| Container Orchestration | Kubernetes, K3s, RKE2 |
| Cluster Management | Rancher, Lens |
| Deployment Management | Helm, Kustomize |
| Ingress | AWS ALB, Traefik |
| Monitoring | Prometheus, Grafana, Alertmanager |
| Centralized Logging | Grafana Loki, Grafana Alloy |
| Version Control | Git, GitHub |
| Operating System | Linux |
| Database | PostgreSQL |

## Project Tasks

| Task | Implementation | Status |
|---|---|---|
| [Task 1](./Task-1-Solution/) | AWS Infrastructure Provisioning with Terraform | Completed |
| [Task 2](./Task-2-Solution/README.md) | Configuration Management with Ansible and Jenkins | Completed |
| [Task 3](./Task-3-Solution/README.md) | CI/CD with Jenkins, Docker and Amazon ECR | Completed |
| [Task 4](./Task-4-Solution/README.md) | Kubernetes Deployment with K3s and Kustomize | Completed |
| [Task 5](./Task-5-Solution/README.md) | Amazon EKS, Helm, ALB and Monitoring | Completed |
| [Task 6](./Task-6-Solution/README.md) | Rancher RKE2, Automated CD and Centralized Logging | Completed |

## Project Architecture

```mermaid
flowchart TD
    A[GitHub] --> B[Jenkins CI/CD]
    B --> C[Terraform]
    C --> D[AWS Infrastructure]
    B --> E[Ansible]
    E --> F[EC2 Configuration]
    B --> G[Docker Build]
    G --> H[Amazon ECR]
    H --> I[K3s]
    H --> J[Amazon EKS]
    H --> K[RKE2]
    B --> L[Helm]
    L --> J
    L --> K
    B --> M[Kustomize]
    M --> I
    J --> N[AWS ALB]
    J --> O[Prometheus]
    O --> P[Grafana]
    O --> Q[Alertmanager]
    R[Rancher] --> K
    S[Lens] --> K
    K --> T[Traefik]
    K --> U[Grafana Alloy]
    U --> V[Loki]
    V --> P
```

## Key Achievements

- Automated AWS infrastructure provisioning using Terraform.
- Implemented Ansible configuration management with EC2 dynamic inventory.
- Built and published Docker images to Amazon ECR using Jenkins.
- Deployed Kubernetes workloads with K3s and Kustomize.
- Provisioned Amazon EKS with two managed EC2 worker nodes.
- Implemented Helm-based continuous deployment.
- Configured public application access through AWS ALB.
- Implemented monitoring with Prometheus, Grafana and Alertmanager.
- Provisioned a self-managed RKE2 Kubernetes cluster on AWS EC2 using Rancher.
- Configured Traefik Ingress for application access.
- Implemented centralized Kubernetes logging with Alloy, Loki and Grafana.
- Managed and inspected Kubernetes workloads through Lens.
- Automated ECR credential refresh within the Jenkins deployment pipeline.
- Successfully validated Jenkins PROD-CD and ALL-CD pipelines.

## Security Practices

- IAM role-based AWS authentication.
- Namespace-scoped Kubernetes RBAC.
- Service Account-based deployment authentication.
- Jenkins-managed Kubernetes credentials.
- Kubernetes Secrets for sensitive configuration.
- Restricted security group access.
- Sanitized configuration files for public sharing.

## Repository Structure

```text
DevOps_Portfolio/
├── Task-1-Solution/
├── Task-2-Solution/
├── Task-3-Solution/
├── Task-4-Solution/
├── Task-5-Solution/
├── Task-6-Solution/
├── .gitignore
└── README.md
```

## Project Status

All six core implementation stages have been completed.

The project demonstrates application deployment across three Kubernetes environments: K3s, Amazon EKS and Rancher-managed RKE2.

Deployment pipelines, frontend accessibility, selected backend API endpoints, infrastructure monitoring and centralized logging were validated.

## Limitations and Future Improvements

This repository represents an educational engineering project rather than a live production service.

- Multi-node RKE2 high availability
- Persistent database and logging storage
- Trusted TLS certificates
- Automated credential rotation
- Dynamic container image version management
- Automated application and logging smoke tests
- Full end-to-end application testing
- Resource optimization

Deployment pipelines are manually triggered and use predefined image tags.

Configuration placeholders must be replaced before redeployment.

## Author

**Berrak Ermertcan**

Aspiring Cloud & DevOps Engineer

AWS | Terraform | Ansible | Jenkins | Docker | Kubernetes | Helm | Rancher
