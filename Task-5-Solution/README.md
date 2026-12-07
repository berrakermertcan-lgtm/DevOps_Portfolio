# Task 5 – Amazon EKS, Helm, CI/CD and Monitoring

## Overview

This task implements a production-style Kubernetes
deployment architecture on Amazon EKS, integrating
automated deployment, application load balancing
and infrastructure monitoring.

The Real Estate application is deployed using Helm
and managed through a Jenkins Continuous Deployment
pipeline.

## Tech Stack

- Amazon EKS
- Amazon EC2
- Amazon ECR
- AWS IAM
- AWS Application Load Balancer
- eksctl
- Kubernetes
- Helm
- Jenkins
- Prometheus
- Grafana
- Alertmanager

## Project Structure

```text
Task-5-Solution/
├── cluster.yaml
├── alb-iam-policy.json
├── jenkins/
│   └── Jenkinsfile-PROD-CD
└── realestate/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
```

## Infrastructure

- Amazon EKS managed Kubernetes control plane
- Managed node group with two EC2 worker nodes
- Amazon ECR container image registry
- AWS Load Balancer Controller
- Internet-facing Application Load Balancer
- Namespace-scoped Jenkins deployment permissions

## PROD-CD Pipeline

The Jenkins pipeline automates the following stages:

1. Configure EKS access.
2. Validate the Helm chart using Helm lint.
3. Deploy or upgrade the application using Helm.
4. Verify Kubernetes pods, services and ingress.
5. Verify Helm release status.

## Deployment Architecture

```text
GitHub
   |
   v
Jenkins PROD-CD Pipeline
   |
   v
Helm Deployment
   |
   v
Amazon EKS <--- Amazon ECR
   |
   +--- Managed Node Group (2 EC2 Workers)
   |       |
   |       +--- Frontend
   |       +--- Backend
   |       +--- PostgreSQL
   |
   +--- Monitoring
           |
           +--- Prometheus
           +--- Grafana
           +--- Alertmanager

Internet
   |
   v
Application Load Balancer
   |
   v
Kubernetes Ingress
   |
   v
Frontend Service
```

## Monitoring and Observability

The kube-prometheus-stack Helm chart provides:

- Kubernetes cluster monitoring
- CPU and memory utilization metrics
- Pod and node monitoring
- Grafana dashboards
- Alertmanager infrastructure
- Node Exporter
- Kube State Metrics

## Security

- IAM role-based AWS authentication
- Namespace-scoped EKS access policies
- Kubernetes Secrets for application credentials
- OIDC integration for the AWS Load Balancer Controller
- Grafana access through local port forwarding
- No hardcoded AWS credentials

## Deployment Configuration

Replace ACCOUNT_ID in values.yaml with your own
AWS account ID before deployment.

Create the required Kubernetes namespace and
application secrets before installing the Helm chart.

## Validation Results

- Two EKS worker nodes reached Ready status.
- Frontend, backend and PostgreSQL pods were running.
- Public frontend access through AWS ALB was verified.
- Prometheus and Grafana collected cluster metrics.
- Jenkins PROD-CD pipeline completed successfully.
- Helm release reached deployed status.

## Project Limitations

This is a production-style educational environment.
HTTPS, persistent database storage and full
application-level testing are outside the verified
deployment scope.

## Cost Management

After successful validation, the EKS cluster,
worker nodes and Application Load Balancer were
removed to avoid unnecessary AWS costs.

## Deployment Screenshots

### Successful Jenkins PROD-CD Pipeline

![Jenkins Pipeline](screenshots/jenkins-success.png)

Successful Helm-based application deployment to Amazon EKS.

### Kubernetes Monitoring with Grafana

![Grafana Dashboard](screenshots/grafana-dashboard.png)

Cluster monitoring and CPU and memory utilization metrics.

### Application Running on Amazon EKS

![EKS Application](screenshots/eks-application.png)

Frontend access through AWS Application Load Balancer.
