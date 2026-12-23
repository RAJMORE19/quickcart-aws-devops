# QuickKart – Cloud-Native Quick Commerce Platform

*A production-style AWS DevOps platform featuring:*
- **End-to-End DevSecOps & CI/CD** pipelines
- **Modular Infrastructure as Code** with Terraform
- **Complete Monitoring & Observability**
- **Multi-Region High Availability & Disaster Recovery** architecture
- **Practical Cloud Cost Optimization**
---

## Table of Contents

- [Application Capabilities](#application-capabilities)
- [Technology Stack](#technology-stack)
- [AWS Services Coverage](#aws-services-coverage)
- [High-Level Architecture & Flow](#high-level-architecture--flow)
- [DevSecOps & CI/CD Pipeline](#devsecops--cicd-pipeline)
- [Linux Hands-On Coverage](#linux-hands-on-coverage)
- [Terraform Infrastructure Requirements](#terraform-infrastructure-requirements)
- [Monitoring & Observability](#monitoring--observability)
- [High Availability & Disaster Recovery](#high-availability--disaster-recovery)
- [Cost Optimization](#cost-optimization)
- [GitHub Repository Structure](#github-repository-structure)

---

## Application Capabilities

The QuickKart application supports:

- Customer registration and login
- Product catalogue and product categories
- Inventory management
- Shopping cart
- Order placement and order tracking
- Admin dashboard and basic order management

---

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React.js |
| **Backend** | Python + FastAPI |
| **Database** | PostgreSQL |
| **Cache** | Redis |
| **Operating System** | Ubuntu Linux |
| **Web Server** | Nginx |
| **Application Server** | Uvicorn / Gunicorn |
| **Containerization** | Docker |
| **CI/CD** | Jenkins |
| **IaC** | Terraform |
| **Source Control** | Git + GitHub |

<details>
<summary><strong>Why this stack?</strong></summary>

- Python connects naturally with application support and automation workflows.
- React is a practical and widely used option for the frontend.
- PostgreSQL is suitable for transactional order management.
- Linux + Nginx + Docker + Jenkins + Terraform cover core hands-on infrastructure objectives.

</details>

---

## AWS Services Coverage

<div align="center">
  <img width="1668" height="943" alt="AWS services – primary project focus" src="https://github.com/user-attachments/assets/5d1ee606-6657-4e68-854c-c520ffbf51a2" />
  <br />
  <em>AWS services – primary project focus</em>
</div>

<br />

AWS is the primary cloud provider. Services are included with meaningful use cases rather than adding services without reason.

| Category | AWS Services |
| :--- | :--- |
| **Networking** | VPC, Subnets (Public & Private), Route Tables, Internet Gateway (IGW), NAT Gateway |
| **Security** | IAM, Security Groups, Network ACL (NACL), KMS, Secrets Manager |
| **Compute** | EC2, Auto Scaling Group, Launch Template |
| **Load Balancing** | Application Load Balancer (ALB) |
| **DNS** | Route 53 |
| **SSL / TLS** | AWS Certificate Manager (ACM) |
| **Storage** | S3, EBS, EFS |
| **Database** | RDS PostgreSQL, Read Replica |
| **Cache** | ElastiCache Redis |
| **Container** | ECR, ECS |
| **Serverless** | Lambda |
| **Messaging** | SQS, SNS, EventBridge |
| **Monitoring** | CloudWatch, CloudTrail |
| **Security Monitoring** | GuardDuty, AWS Config, Security Hub |
| **Backup** | AWS Backup, RDS Snapshots |
| **CDN** | CloudFront |
| **Disaster Recovery** | Cross-region S3 replication, RDS backup/restore strategy |

> [!NOTE]
> **EC2 + ALB + Auto Scaling + RDS** form the primary implementation. ECS, Lambda, and advanced services are integrated for meaningful use cases.

---

## High-Level Architecture & Flow

<div align="center">
  <img width="5545" height="3205" alt="High-level architecture" src="https://github.com/user-attachments/assets/c1a13177-345c-4fb3-a761-5fe0ff15b99e" />
  <br />
  <em>High-level architecture</em>
</div>

<br />

### Application Traffic & Infrastructure Flow

1. User opens the website.
2. **Route 53** resolves the DNS request.
3. **CloudFront** delivers frontend content.
4. **Application Load Balancer (ALB)** distributes incoming traffic.
5. Dockerized backend runs on **EC2** instances.
6. Backend communicates with **RDS PostgreSQL**.
7. **Redis** caches frequently accessed data.
8. **S3** stores product images and static assets.
9. **CloudWatch** monitors application and infrastructure metrics/logs.
10. **Jenkins** executes the complete CI/CD pipeline.
11. **Terraform** provisions the AWS infrastructure.

---

## DevSecOps & CI/CD Pipeline

<div align="center">
  <img width="1015" height="571" alt="DevSecOps + CI-CD pipeline" src="https://github.com/user-attachments/assets/6708b935-baa7-435f-8e12-e6105f1a4ed8" />
  <br />
  <em>DevSecOps + CI-CD pipeline</em>
</div>

<br />

### End-to-End Pipeline Flow

```text
GitHub → Jenkins → Code Checkout → Build → Test → Code Quality → Security Scanning → Docker Build → Image Scanning → ECR → Terraform Validation/Plan → Infrastructure Deployment → Application Deployment → Smoke Testing → Monitoring
```

### Pipeline Stages

| Stage | Tool |
| :--- | :--- |
| **Code Checkout** | GitHub |
| **Build** | Jenkins |
| **Code Quality** | SonarQube |
| **Dependency Scanning** | OWASP Dependency-Check |
| **Container Scanning** | Trivy |
| **Infrastructure Scanning** | Checkov |
| **Infrastructure Provisioning** | Terraform |
| **Docker Build** | Docker |
| **Image Registry** | Amazon ECR |
| **Deployment** | AWS |
| **Smoke Testing** | Python / curl |
| **Monitoring** | CloudWatch |

Pipeline design includes Jenkins installation and configuration, Jenkins agents, credentials management, webhooks, declarative `Jenkinsfile`, failure handling, rollback strategy, and deployment verification.

---

## Linux Hands-On Coverage

<details>
<summary><strong>Linux administration and troubleshooting topics covered in this project</strong></summary>

- User and group management
- File permissions and ownership
- SSH and key-based authentication
- `systemd` services
- Process management
- CPU, RAM, and disk monitoring
- Disk partitioning and mounting
- LVM fundamentals
- Nginx configuration
- Linux firewall
- Log management and log rotation
- Cron jobs
- Bash scripting
- Network troubleshooting
- DNS troubleshooting
- Package management
- Server hardening

</details>

---

## Terraform Infrastructure Requirements

Reusable Terraform modules are designed for:

- Networking (VPC)
- IAM
- EC2
- ALB
- Auto Scaling
- RDS
- S3
- Security Groups
- Monitoring

### Key Terraform Practices Covered

- Terraform lifecycle, providers, resources, variables, outputs, locals, and data sources
- Remote state and state locking
- Environment separation (`dev` / `prod`)
- Import, plan, apply, destroy, and drift detection
- Secure state management with no hardcoded credentials

---

## Monitoring & Observability

Observability and troubleshooting setup covers:

- CloudWatch metrics, logs, dashboards, and alarms
- SNS notifications
- CloudTrail
- EC2, ALB, RDS, and application log monitoring
- CPU, memory, disk, and network monitoring
- Troubleshooting scenarios

---

## High Availability & Disaster Recovery

Architecture design includes:

- Multi-AZ architecture with Application Load Balancer and Auto Scaling
- RDS Multi-AZ and database backups
- Cross-region backup strategy
- S3 cross-region replication
- Failover concepts, RTO, and RPO

> [!IMPORTANT]
> Fully implemented features are clearly differentiated from documented or simulated Disaster Recovery capabilities.

---

## Cost Optimization

Cloud cost governance considerations:

- AWS Free Tier eligibility and cost estimates in INR
- Costly resource warnings (such as NAT Gateway cost implications)
- EC2, RDS, and EBS sizing optimization
- S3 lifecycle policies and CloudWatch log retention
- Budget alerts and safe resource cleanup procedures

---

## GitHub Repository Structure

```text
quickkart-devops/
│
├── application/
│   ├── frontend/
│   └── backend/
│
├── infrastructure/
│   └── terraform/
│       ├── modules/
│       │   ├── vpc/
│       │   ├── iam/
│       │   ├── ec2/
│       │   ├── alb/
│       │   ├── rds/
│       │   └── s3/
│       │
│       ├── environments/
│       │   ├── dev/
│       │   └── prod/
│       │
│       └── backend.tf
│
├── docker/
├── jenkins/
│   └── Jenkinsfile
│
├── monitoring/
├── security/
├── scripts/
│
├── docs/
│   ├── architecture/
│   ├── screenshots/
│   ├── deployment/
│   └── disaster-recovery/
│
└── README.md
```
