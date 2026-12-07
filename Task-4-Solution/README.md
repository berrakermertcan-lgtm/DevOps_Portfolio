# Task 4 – Kubernetes Deployment with K3s, Ansible and Jenkins

## Overview

This task implements an automated Continuous Deployment
workflow for a containerized Real Estate application
using Jenkins, Ansible, K3s and Kustomize on AWS EC2.

The application consists of frontend, backend and
PostgreSQL components.

## Tech Stack

- AWS EC2
- Amazon ECR
- Terraform
- Jenkins
- Ansible
- Docker
- Kubernetes (K3s)
- Kustomize

## Project Structure

```text
Task-4-Solution/
├── ansible/
├── docker/
├── jenkins/
│   └── Jenkinsfile
├── kub_manifest/
├── install-jenkins.tf
├── jenkins.sh
└── variables.tf
```

## Deployment Workflow

1. Provision AWS infrastructure using Terraform.
2. Configure the deployment environment using Ansible.
3. Install and configure K3s.
4. Retrieve container images from Amazon ECR.
5. Manage Kubernetes manifests using Kustomize.
6. Deploy frontend, backend and PostgreSQL components.
7. Verify Kubernetes workloads and application access.

## Deployment Architecture

```text
Jenkins CD Pipeline
        |
        v
     Ansible
        |
        v
     AWS EC2
        |
        v
    K3s Cluster <--- Amazon ECR
        |
        v
     Kustomize
        |
        v
 Kubernetes Workloads
  |       |       |
Frontend Backend PostgreSQL
```

## Security

- Use IAM roles for AWS authentication.
- Store sensitive configuration outside source code.
- Replace placeholder passwords before deployment.
- Configure Kubernetes Secrets for sensitive values.
- Never commit private keys or AWS credentials.

## Result

The application was successfully deployed to a K3s
cluster on AWS EC2 through an automated Jenkins
deployment workflow. Kubernetes workloads reached
Running status and frontend access was verified.
