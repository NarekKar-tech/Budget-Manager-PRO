# Budget Manager Pro

### Full-Stack Personal Finance Application | DevOps & Cloud Infrastructure Project

Budget Manager Pro is a full-stack personal finance management application designed to track income, expenses, budgets, and financial analytics.

Beyond application development, this project demonstrates practical DevOps engineering skills, including **Docker containerization, AWS cloud infrastructure, Infrastructure as Code with Terraform, Ansible automation, Kubernetes orchestration, Helm deployments, CI/CD pipelines, and GitOps with Argo CD.**

The project has evolved from a locally running application into a containerized, cloud-deployed, and Kubernetes-managed system.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js 15, TypeScript, Tailwind CSS |
| Backend | Python, FastAPI, SQLAlchemy |
| Database | PostgreSQL |
| Authentication | JWT |
| Data Visualization | Recharts |
| Containerization | Docker, Docker Compose |
| Cloud Provider | AWS |
| AWS Services | EC2, VPC, Subnets, Security Groups, RDS, S3, ALB, Auto Scaling |
| Infrastructure as Code | Terraform |
| Configuration Management | Ansible |
| Container Orchestration | Kubernetes, Minikube |
| Kubernetes Package Manager | Helm |
| CI/CD | GitHub Actions, Self-Hosted Runner |
| GitOps | Argo CD |
| Networking | Ingress NGINX, ClusterIP, NodePort, DNS |
| Operating System | Linux (Ubuntu) |
| Version Control | Git, GitHub |

## Application Features

- User registration and login
- JWT-based authentication
- Financial dashboard
- Income and expense management (CRUD)
- Transaction categories
- Monthly budget management
- Budget progress tracking
- Financial analytics and charts
- Responsive dark fintech interface
- PostgreSQL data persistence
- REST API with Swagger documentation

---

# DevOps Architecture

## 1. Docker Containerization

The application was containerized using Docker.

Each application component runs in its own container:

- **Frontend:** Next.js application, port 3000
- **Backend:** FastAPI application, port 8000
- **Database:** PostgreSQL, port 5432

Docker Compose was used to manage the application containers during local development and deployment.

### Implementation

- Created Dockerfiles for frontend and backend
- Built optimized Docker images
- Configured Docker Compose services
- Configured environment variables
- Implemented container-to-container communication
- Configured application networking
- Troubleshot API connectivity and CORS issues
- Optimized Docker image sizes

### Local Container Deployment

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs -f
```

---

# 2. AWS Cloud Infrastructure

Deployed the application on Amazon Web Services and implemented cloud networking, compute, database, and scalability components.

### AWS Services Used

**Amazon EC2**
- Hosted Dockerized application components
- Configured Linux instances
- Installed Docker and Docker Compose
- Configured application environment variables
- Troubleshot application connectivity

**Amazon VPC**
- Created custom Virtual Private Clouds
- Configured public and private subnets
- Configured route tables and internet connectivity
- Implemented network isolation

**Security Groups**
- Configured inbound and outbound traffic rules
- Restricted database access to application instances
- Controlled access between load balancers and application servers

**Amazon RDS**
- Provisioned PostgreSQL database infrastructure
- Configured database access from application servers
- Migrated PostgreSQL data using `pg_dump` and `pg_restore`
- Created database backups and snapshots

**Amazon S3**
- Created S3 buckets for infrastructure-related storage
- Enabled bucket versioning
- Configured server-side encryption
- Blocked public access

**Application Load Balancer**
- Configured application traffic distribution
- Created target groups
- Configured health checks
- Integrated load balancing with EC2 instances

**Auto Scaling Group**
- Configured EC2 Auto Scaling infrastructure
- Designed a multi-instance application architecture
- Integrated Auto Scaling with Application Load Balancer target groups

### AWS Architecture

```text
                 Internet
                    |
                    v
          Application Load Balancer
                    |
          +---------+---------+
          |                   |
          v                   v
      EC2 Instance 1      EC2 Instance 2
      Next.js             Next.js
      FastAPI             FastAPI
          |                   |
          +---------+---------+
                    |
                    v
              Amazon RDS
              PostgreSQL
              Private Subnets
```

---

# 3. Terraform — Infrastructure as Code

Used Terraform to provision and manage AWS infrastructure through declarative configuration.

### Implemented Resources

- AWS VPC
- Public and private subnets
- Internet Gateway
- Route tables
- Security Groups
- EC2 instances
- Amazon RDS PostgreSQL
- Application Load Balancer
- Target Groups
- Auto Scaling Group
- S3 resources

### Terraform Modules

Organized infrastructure using reusable modules, including:

- Networking module
- Compute module

### Terraform Workflow

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Destroy infrastructure when no longer required:

```bash
terraform destroy
```

### Key Concepts Practiced

- Infrastructure as Code
- Terraform state management
- Resource dependencies
- Input variables and outputs
- Reusable modules
- Infrastructure lifecycle management
- AWS networking automation

---

# 4. Ansible — Configuration Management

Used Ansible to automate application server configuration and deployment on AWS EC2.

### Automated Tasks

- Installing Docker
- Installing Docker Compose
- Preparing the application environment
- Cloning the GitHub repository
- Configuring deployment settings
- Starting application containers

### Deployment Workflow

```text
Ansible Control Machine
          |
          | SSH
          v
       AWS EC2
          |
          v
   Install Docker
          |
          v
   Clone Repository
          |
          v
   Configure Application
          |
          v
   Docker Compose Up
```

This reduced repetitive manual server configuration.

---

# 5. Kubernetes — Container Orchestration

Deployed Budget Manager Pro to a local Kubernetes cluster using Minikube.

### Kubernetes Components

- Pods
- Deployments
- Services
- Configurable replicas
- PersistentVolumeClaims
- ResourceQuota
- Ingress
- Secrets
- Kubernetes DNS

### Application Workloads

**Frontend Deployment**
- Next.js application
- Multiple replicas
- Rolling updates
- Internal Kubernetes Service

**Backend Deployment**
- FastAPI application
- Multiple replicas
- Rolling updates
- Internal service discovery

**PostgreSQL Deployment**
- PostgreSQL database
- PersistentVolumeClaim
- Persistent database storage
- Internal ClusterIP Service

### Kubernetes Architecture

```text
                    User
                     |
                     v
                NGINX Ingress
                     |
          +----------+----------+
          |                     |
          v                     v
    Frontend Service       Backend Service
       ClusterIP              ClusterIP
          |                     |
          v                     v
    Frontend Pods          Backend Pods
      Next.js                FastAPI
                                |
                                v
                        PostgreSQL Service
                                |
                                v
                         PostgreSQL Pod
                                |
                                v
                         Persistent Volume
```

### Kubernetes Features Implemented

**Deployments and Scaling**

Scaled application replicas and observed Kubernetes reconciliation.

```bash
kubectl scale deployment backend \
  --replicas=3 \
  -n budget-manager
```

**Rolling Updates**

Configured deployment strategies to update application versions with controlled Pod replacement.

**Service Discovery**

Used internal Kubernetes DNS names for communication between services.

**Persistent Storage**

Created PostgreSQL PersistentVolumeClaim to retain database data across Pod recreation.

**ResourceQuota**

Configured namespace resource limits for CPU, memory, and Pod usage.

**Ingress NGINX**

Configured hostname-based application routing:

```text
app.budget.local  -> Frontend
api.budget.local  -> Backend
```

### Kubernetes Commands

```bash
kubectl get pods -n budget-manager
kubectl get deployments -n budget-manager
kubectl get services -n budget-manager
kubectl get ingress -n budget-manager
kubectl get pvc -n budget-manager
```

---

# 6. Helm — Kubernetes Package Management

Created a custom Helm chart to manage Kubernetes application deployments.

Helm templates provide reusable Kubernetes manifests with configurable values.

### Helm Chart Structure

```text
chart/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
├── values-local.yaml
├── values-prod.yaml
└── templates/
    ├── backend.yaml
    ├── frontend.yaml
    ├── postgres.yaml
    ├── ingress.yaml
    └── secret.yaml
```

### Helm Features

- Parameterized Kubernetes deployments
- Configurable image tags
- Configurable replica counts
- Environment-specific values
- Kubernetes Secret templates
- PostgreSQL persistent storage
- Ingress configuration
- Release history and rollback

### Helm Validation

```bash
helm lint ./chart
```

Render Kubernetes manifests:

```bash
helm template budget ./chart \
  -f chart/values-dev.yaml
```

### Helm Deployment

```bash
helm upgrade --install budget ./chart \
  -n hw32 \
  -f chart/values-dev.yaml
```

Deployment requires the appropriate Secret configuration.

### Helm Rollback

```bash
helm history budget -n hw32
helm rollback budget <REVISION> -n hw32
```

---

# 7. CI/CD — GitHub Actions

Implemented a GitHub Actions CI pipeline using a self-hosted Linux runner.

The pipeline automates validation, testing, Docker image building, and image delivery to Minikube.

### CI Pipeline

```text
       Git Push
           |
           v
      GitHub Actions
           |
           v
     Self-Hosted Runner
           |
           v
      Checkout Code
           |
           v
    Install Dependencies
           |
           v
     Frontend Linting
           |
           v
       Backend Tests
           |
           v
       Helm Lint
           |
           v
    Build Docker Images
           |
           v
   Load Images to Minikube
           |
           v
    Update Helm Image Tags
```

### Pipeline Implementation

- Configured GitHub Actions workflow
- Registered a self-hosted Ubuntu runner
- Automated frontend dependency installation
- Added frontend ESLint checks
- Added backend health endpoint tests using pytest
- Added Helm chart validation
- Automated Docker image builds
- Tagged images using Git commit SHA
- Loaded images into Minikube
- Updated development Helm image tags

### Docker Image Versioning

Application images use the first seven characters of the Git commit SHA.

Example:

```text
budget-backend:9a198ab
budget-frontend:9a198ab
```

This makes application builds traceable to source code commits.

---

# 8. GitOps — Argo CD

Implemented a GitOps deployment workflow using Argo CD.

Argo CD monitors the desired Kubernetes configuration stored in Git and compares it with the actual state of the cluster.

### Argo CD Configuration

| Parameter | Value |
|---|---|
| Application | budget-manager-pro |
| Git Repository | NarekKar-tech/Budget-Manager-PRO |
| Git Branch | hw36 |
| Chart Path | chart |
| Helm Release | budget |
| Kubernetes Namespace | hw32 |
| GitOps Tool | Argo CD |

### GitOps Workflow

```text
             Developer
                 |
                 v
             Git Push
                 |
                 v
           GitHub Actions
                 |
                 v
        Test and Build Images
                 |
                 v
         Update Image Tags
                 |
                 v
          Git Repository
                 |
                 v
              Argo CD
                 |
                 v
       Compare Desired State
       with Cluster State
                 |
                 v
          Manual GitOps Sync
                 |
                 v
          Kubernetes Cluster
                 |
                 v
       Updated Application Pods
```

### GitOps Features Implemented

- Installed Argo CD in Minikube
- Created an Argo CD Application
- Connected Argo CD to the GitHub repository
- Configured Helm chart as the application source
- Configured development values
- Monitored application health and synchronization
- Investigated `OutOfSync` resources
- Synchronized desired and actual cluster state
- Verified `Synced` and `Healthy` application status

### GitOps Principles

**Git as the Source of Truth**

Kubernetes application configuration is maintained in the Git repository.

**Declarative Deployment**

Helm charts define the desired application state.

**State Reconciliation**

Argo CD compares Git configuration with Kubernetes resources.

**Separation of CI and CD**

GitHub Actions builds and validates application images.

Argo CD manages synchronization of Kubernetes application resources.

---

# 9. Troubleshooting Experience

Practical troubleshooting performed throughout the project included:

- Docker container connectivity problems
- FastAPI and Next.js API communication
- CORS configuration errors
- AWS EC2 Security Group connectivity
- Load balancer and backend health checks
- PostgreSQL database connectivity
- Kubernetes Pod configuration errors
- Kubernetes DNS and Service communication
- Helm upgrade failures
- Missing Kubernetes Secrets
- Deployment rollout failures
- Argo CD `OutOfSync` state
- Docker image tag mismatches between Git and Kubernetes

### Troubleshooting Tools

```bash
docker ps
docker logs <container>
kubectl get pods -A
kubectl describe pod <pod>
kubectl logs <pod>
kubectl get events -n hw32
helm history budget -n hw32
```

---

# 10. Local Development

## Requirements

- Python 3.11+
- Node.js and npm
- PostgreSQL
- Git

## PostgreSQL Setup

```sql
CREATE DATABASE budget_manager_pro;
```

## Backend Setup

```bash
cd backend

python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt

cp .env.example .env

alembic upgrade head

python -m app.seed

uvicorn main:app --reload
```

Backend:

http://localhost:8000

Swagger API Documentation:

http://localhost:8000/docs

## Frontend Setup

```bash
cd frontend

cp .env.local.example .env.local

npm install

npm run dev
```

Frontend:

http://localhost:3000

---

# 11. Repository Structure

The project includes the following main components:

```text
Budget-Manager-PRO/
├── backend/
│   ├── app/
│   ├── main.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── app/
│   ├── package.json
│   └── Dockerfile
│
├── chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-dev.yaml
│   ├── values-local.yaml
│   ├── values-prod.yaml
│   └── templates/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
└── README.md
```

Additional Terraform, Ansible, and Kubernetes configurations were developed during the infrastructure and deployment exercises. Their exact repository locations may vary by branch.

---

# 12. DevOps Skills Demonstrated

This project provides hands-on experience in:

- Linux administration
- Git and GitHub workflows
- Docker containerization
- Docker Compose
- AWS cloud infrastructure
- VPC networking and security
- EC2 and RDS deployments
- Application Load Balancing
- Auto Scaling architecture
- Terraform Infrastructure as Code
- Ansible configuration management
- Kubernetes orchestration
- Kubernetes networking and storage
- Helm chart development
- GitHub Actions CI pipelines
- Self-hosted CI runners
- Docker image versioning
- Argo CD GitOps deployment
- Application troubleshooting
- Infrastructure debugging

## Project Evolution

```text
Full-Stack Application
          |
          v
   Docker Containers
          |
          v
   AWS EC2 Deployment
          |
          v
   Ansible Automation
          |
          v
 Terraform Infrastructure
          |
          v
 AWS ALB + Auto Scaling
          |
          v
 Kubernetes + Minikube
          |
          v
      Helm Charts
          |
          v
 GitHub Actions CI
          |
          v
    Argo CD GitOps
```

## Project Status

**Completed practical milestones:**

- Full-stack application development
- Docker containerization
- AWS infrastructure deployment exercises
- Terraform infrastructure provisioning
- Ansible server automation
- Kubernetes application deployment
- Helm chart creation
- GitHub Actions CI workflow
- Self-hosted runner setup
- Argo CD GitOps integration
- Successful Argo CD synchronization and healthy application status

**Current GitOps environment:** Local Minikube cluster using Helm and Argo CD.

## Author

**Narek Karapetyan**

Junior DevOps Engineer | Cloud & Infrastructure Enthusiast

GitHub: https://github.com/NarekKar-tech

Project Repository: https://github.com/NarekKar-tech/Budget-Manager-PRO

---

*Budget Manager Pro is a personal hands-on DevOps learning project focused on building, deploying, automating, and operating a real full-stack application using modern cloud and DevOps technologies.*
