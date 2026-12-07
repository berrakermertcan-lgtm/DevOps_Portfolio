# AWS & DevOps Engineering Portfolio

## Project Overview

An end-to-end DevOps project demonstrating cloud
infrastructure automation, configuration management,
CI/CD pipelines, containerization, Kubernetes
orchestration and infrastructure monitoring on AWS.

Developed as part of my hands-on AWS & DevOps
Engineering training at TechPro Education.

The project follows a five-stage implementation,
progressing from infrastructure provisioning to
a managed Kubernetes deployment on Amazon EKS.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Cloud Computing | AWS, EC2, ECR, EKS, IAM, VPC, ALB |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| CI/CD | Jenkins |
| Containerization | Docker, Docker Compose |
| Container Orchestration | Kubernetes, K3s |
| Deployment Management | Helm, Kustomize |
| Monitoring | Prometheus, Grafana, Alertmanager |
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

## Project Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Jenkins CI/CD]
    B --> C[Terraform Infrastructure]
    B --> D[Docker Image Build]
    D --> E[Amazon ECR]
    B --> F[Ansible Configuration]
    F --> G[AWS EC2 / K3s]
    B --> H[Helm Deployment]
    E --> G
    E --> I[Amazon EKS]
    H --> I
    I --> J[Frontend]
    I --> K[Backend]
    I --> L[PostgreSQL]
    M[Internet] --> N[AWS ALB]
    N --> J
    I --> O[Prometheus]
    O --> P[Grafana]
    O --> Q[Alertmanager]
```

## Key Achievements

- Automated AWS infrastructure provisioning
  and destruction using Terraform.
- Implemented configuration management with Ansible
  and AWS EC2 dynamic inventory.
- Built and published Docker images to Amazon ECR
  through Jenkins CI pipelines.
- Automated application deployment to AWS EC2.
- Deployed Kubernetes workloads using K3s and Kustomize.
- Provisioned an Amazon EKS cluster with two
  managed EC2 worker nodes.
- Implemented Helm-based continuous deployment.
- Configured public application access through
  AWS Application Load Balancer.
- Implemented Kubernetes monitoring using
  Prometheus and Grafana.
- Successfully executed a Jenkins PROD-CD pipeline.
- Removed temporary cloud infrastructure after
  validation to reduce AWS costs.

## Security Practices

- IAM role-based authentication.
- Namespace-scoped EKS deployment permissions.
- Kubernetes Secrets for sensitive configuration.
- Sanitized configuration files for public sharing.
- No intentional inclusion of private keys,
  access tokens or AWS credentials.

## Repository Structure

```text
DevOps_Portfolio/
├── Task-1-Solution/
├── Task-2-Solution/
├── Task-3-Solution/
├── Task-4-Solution/
├── Task-5-Solution/
├── .gitignore
└── README.md
```

## Project Status

All five implementation stages have been completed.

The final Amazon EKS deployment, public frontend
access, Grafana monitoring and Jenkins PROD-CD
pipeline were successfully validated.

This repository represents a hands-on educational
project rather than a live production service.
HTTPS, persistent database storage and full
application-level testing were not validated.

Configuration placeholders must be replaced
before redeployment.

## Author

**Berrak Ermertcan**

Aspiring Cloud & DevOps Engineer

AWS | Terraform | Jenkins | Docker | Kubernetes | Helm

