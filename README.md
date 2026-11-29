# Enterprise DevSecOps CI/CD Platform

<div align="center">

[![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D33833?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![AWS EKS](https://img.shields.io/badge/AWS-EKS-FF9900?style=for-the-badge&logo=amazon-eks&logoColor=white)](https://aws.amazon.com/eks/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?style=for-the-badge&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)

[![SonarQube](https://img.shields.io/badge/SonarQube-Code_Quality-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)](https://www.sonarsource.com/products/sonarqube/)
[![Trivy](https://img.shields.io/badge/Trivy-Security-1904DA?style=for-the-badge)](https://trivy.dev/)
[![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white)](https://grafana.com/)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

**A production-inspired DevSecOps reference for building, scanning, deploying, and monitoring applications on AWS EKS.**

</div>

---

## 📌 Project Overview

This project documents an end-to-end DevSecOps delivery platform for a Netflix-style application. It demonstrates how code moves securely from source control to containers and AWS Kubernetes infrastructure, with continuous quality and vulnerability checks.

The implementation combines:

- Jenkins CI/CD automation
- SonarQube code analysis and quality gates
- Trivy filesystem and container image scanning
- Docker image build and registry delivery
- AWS EC2, EKS, ELB, and S3 infrastructure
- Terraform infrastructure provisioning
- Kubernetes workload deployment
- Prometheus and Grafana monitoring
- Email build notifications

> This repository currently provides the architecture, detailed setup/runbook, and implementation screenshots. Application source code and infrastructure-as-code files must be added or supplied in your own Jenkins pipeline workspace before deployment.

---

## 🏗️ Architecture

<div align="center">

![DevSecOps Architecture](./Architecture-latest.png)

</div>

<details>
<summary><strong>View architecture animation</strong></summary>

![Architecture Workflow](./architecture.gif)

</details>

### Delivery Workflow

```text
Developer
    |
    | Commit / Pull Request
    v
GitHub
    |
    | Jenkins webhook
    v
Jenkins CI/CD
    |
    +-- SonarQube analysis
    +-- Quality gate
    +-- Dependency installation
    +-- Trivy filesystem scan
    +-- Docker build and push
    +-- Trivy image scan
    +-- Docker deployment
    +-- Kubernetes / AWS EKS deployment
    |
    +-- Prometheus metrics
    +-- Grafana dashboards
    +-- Email notifications
```

---

## 🧰 Technology Stack

| Domain | Technology |
|---|---|
| Source control | GitHub |
| CI/CD orchestration | Jenkins Declarative Pipeline |
| Code quality | SonarQube |
| Security scanning | Trivy |
| Runtime | Docker, Docker Compose |
| Container orchestration | Kubernetes, AWS EKS |
| Infrastructure as code | Terraform |
| Cloud platform | AWS EC2, EKS, ELB, S3, IAM |
| Application runtime | Node.js and Nginx |
| Monitoring | Prometheus, Node Exporter |
| Visualization | Grafana |
| Notifications | Jenkins Email Extension |

---

## 🚀 Jenkins Pipeline

The complete pipeline flow is:

1. Clean the Jenkins workspace
2. Check out the application source
3. Run SonarQube static analysis
4. Wait for the SonarQube quality gate
5. Install application dependencies
6. Scan the project filesystem with Trivy
7. Build and push the Docker image
8. Scan the published container image with Trivy
9. Deploy the application to Docker
10. Deploy Kubernetes deployment and service manifests to EKS
11. Archive scan reports and send build notifications

A Terraform pipeline can separately initialize, validate, plan, apply, or destroy the AWS EKS infrastructure.

---

## 📋 Prerequisites

### Infrastructure

- Ubuntu 24.04 LTS Jenkins host — recommended `t3.large`, 50 GB storage
- Ubuntu 24.04 LTS monitoring host — recommended `t3.medium`
- AWS account with permission to create EC2, EKS, IAM, VPC, ELB, and S3 resources
- Private, encrypted, versioned S3 bucket for Terraform state

### Tools

- Java 21
- Jenkins
- Docker Engine and Compose
- Terraform
- AWS CLI v2
- kubectl
- Git
- Trivy
- SonarQube
- Prometheus
- Grafana

### Jenkins Plugins

- Eclipse Temurin Installer
- SonarQube Scanner
- NodeJS
- Docker Pipeline
- Docker Commons
- Kubernetes and Kubernetes CLI
- Terraform
- Email Extension
- OWASP Dependency-Check
- Prometheus Metrics

---

## ⚙️ Setup

The full command-by-command setup is available in the project runbook:

**[📖 Netflix-new-working with EKS.txt](./Netflix-new-working%20with%20EKS.txt)**

### High-Level Configuration

1. Provision and prepare the Jenkins EC2 instance.
2. Install Java 21, Jenkins, Docker, Terraform, AWS CLI, kubectl, and Trivy.
3. Start SonarQube and create a Jenkins service token.
4. Store Docker, AWS, Kubernetes, SonarQube, SMTP, and TMDB credentials in Jenkins Credentials.
5. Provision the EKS cluster and supporting infrastructure with Terraform.
6. Configure the Jenkins pipeline tools and credentials.
7. Add the application source, Dockerfile, and Kubernetes manifests to the pipeline workspace.
8. Run the CI/CD pipeline and verify the deployed endpoint.
9. Add Prometheus targets and import Grafana dashboards.

### Verify AWS and Kubernetes

```bash
aws eks update-kubeconfig --region <REGION> --name <CLUSTER-NAME>
kubectl get nodes
kubectl get pods -A
kubectl get svc -A
```

Use placeholders only for demonstration. Replace them with environment-specific values and never commit real credentials.

---

## 🔐 Credentials and Security

Store sensitive values in Jenkins Credentials or your cloud secret manager:

- Docker registry credentials
- SonarQube token
- TMDB API key
- SMTP username and app password
- AWS credentials or an instance IAM role
- EKS kubeconfig

### Security Checklist

- Never commit API keys, passwords, AWS credentials, or kubeconfig files
- Use least-privilege IAM policies
- Keep Jenkins, SonarQube, Grafana, and Prometheus behind private network controls
- Enable encryption and versioning for Terraform state
- Block public access to the Terraform state bucket
- Use Kubernetes RBAC and network policies
- Enforce container and pod security policies
- Review Trivy findings before production deployment
- Pin and sign container images for production

> **Important:** The repository previously contained environment-specific Kubernetes configuration. That file must not contain live cluster details or credentials. Generate a fresh kubeconfig and store it only in Jenkins Credentials or a secure secret manager.

---

## 📊 Monitoring

Prometheus collects host and Jenkins metrics. Grafana uses Prometheus as a data source to visualize system health.

| Service | Default URL |
|---|---|
| Jenkins | `http://<JENKINS-HOST>:8080` |
| SonarQube | `http://<JENKINS-HOST>:9000` |
| Docker application | `http://<JENKINS-HOST>:8081` |
| Prometheus | `http://<MONITORING-HOST>:9090` |
| Prometheus targets | `http://<MONITORING-HOST>:9090/targets` |
| Grafana | `http://<MONITORING-HOST>:3000` |

Change all default passwords before exposing monitoring services.

---

## 🖼️ Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Jenkins CI/CD Pipeline</strong><br><br>
      <img src="./Sereenshoots/ci-cd-pipeline.png" alt="Jenkins CI/CD pipeline">
    </td>
    <td width="50%" align="center">
      <strong>SonarQube Configuration</strong><br><br>
      <img src="./Sereenshoots/sonarqube.png" alt="SonarQube configuration">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Prometheus Targets</strong><br><br>
      <img src="./Sereenshoots/prometheus-targets.png" alt="Prometheus targets">
    </td>
    <td width="50%" align="center">
      <strong>Grafana Dashboard</strong><br><br>
      <img src="./Sereenshoots/grafana-dashboard.png" alt="Grafana dashboard">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Deployed Application</strong><br><br>
      <img src="./Sereenshoots/website.png" alt="Deployed application">
    </td>
    <td width="50%" align="center">
      <strong>EKS Load Balancer</strong><br><br>
      <img src="./Sereenshoots/cluster-loadbalancer.png" alt="EKS load balancer">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>EC2 Infrastructure</strong><br><br>
      <img src="./Sereenshoots/ec2-instances.png" alt="EC2 infrastructure">
    </td>
    <td width="50%" align="center">
      <strong>Terraform State Storage</strong><br><br>
      <img src="./Sereenshoots/s3-bucket.png" alt="S3 Terraform state bucket">
    </td>
  </tr>
</table>

### TMDB API Setup

<div align="center">

![TMDB API Setup](./Sereenshoots/TMDK-API.png)

</div>

---

## 🧹 Cleanup

Before removing infrastructure:

1. Export Jenkins logs, SonarQube results, and Trivy reports
2. Back up Terraform state and deployment configuration
3. Confirm that no environment or team depends on the cluster
4. Delete Kubernetes application resources
5. Run the Terraform destroy pipeline or destroy command
6. Remove public DNS records, security rules, load balancers, and monitoring servers
7. Rotate credentials that were used in the environment

```bash
terraform destroy -auto-approve
```

Do not run `destroy` against a shared or production environment without explicit approval and a backup plan.

---

## 📂 Repository Contents

```text
.
├── Architecture-latest.png
├── architecture.gif
├── LICENSE
├── README.md
├── Netflix-new-working with EKS.txt
├── secret.txt
└── Sereenshoots/
    ├── ci-cd-pipeline.png
    ├── cluster-loadbalancer.png
    ├── ec2-instances.png
    ├── grafana-dashboard.png
    ├── prometheus-targets.png
    ├── s3-bucket.png
    ├── sonarqube.png
    ├── TMDK-API.png
    └── website.png
```

---

## 👨‍💻 Author

**Kunal Jadhav**

- 🌐 [Portfolio](https://kunalcloud.shop/)
- 🐙 [GitHub](https://github.com/devkunaljadhav)
- 💼 [LinkedIn](https://www.linkedin.com/in/devkunaljadhav)
- 📧 [Email](mailto:kunaljadhav1625@gmail.com)

---

## 📜 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for the full text.
