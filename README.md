# 🚀 Automated Microservices Deployment on AWS EKS with Jenkins CI/CD and Automated Rollback

## 📌 Project Overview

This project demonstrates a complete DevOps CI/CD pipeline for deploying microservices on AWS using Jenkins, Docker, Amazon ECR, Amazon EKS, Kubernetes, and NGINX Ingress.

The pipeline automatically:

- Builds Docker images
- Pushes images to Amazon ECR
- Deploys applications to Amazon EKS
- Performs health checks after deployment
- Automatically rolls back if deployment fails

---

## 📹 Demo Video

Watch the project in action:
[View Demo Video](https://www.dropbox.com/scl/fi/bnmv99o0sh7zdh5mupvkp/Screen-Recording-2026-05-28-160703.mp4?rlkey=4ij2jd4fb2e799liuwvn6e9l0&st=deslg4cl&dl=0)

---

# 🏗️ Architecture

```text
                GitHub
                   │
                   ▼
            Jenkins Server
              (AWS EC2)
                   │
                   ▼
            Docker Build
                   │
                   ▼
               Amazon ECR
                   │
                   ▼
               Amazon EKS
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
   Frontend Pods        Backend Pods
        │                     │
        └──────────┬──────────┘
                   ▼
            NGINX Ingress
                   │
                   ▼
                 Users
```

---

# 🎯 Features

✅ Automated CI/CD Pipeline

✅ Dockerized Frontend & Backend

✅ Amazon ECR Integration

✅ Amazon EKS Deployment

✅ Kubernetes Rolling Updates

✅ NGINX Ingress Routing

✅ Health Check Validation

✅ Automated Rollback

✅ GitHub Integration

---

# 🛠️ Tech Stack

## Cloud Services

- AWS EC2
- Amazon ECR
- Amazon EKS

## DevOps Tools

- Jenkins
- Docker
- Kubernetes
- NGINX Ingress Controller

## Development

- Node.js
- Express.js
- GitHub

---

# 📂 Project Structure

```text
.
├── frontend-app
│   ├── Dockerfile
│   ├── index.html
│   └── Jenkinsfile
│
├── backend-app
│   ├── Dockerfile
│   ├── server.js
│   ├── package.json
│   └── Jenkinsfile
│
└── k8s
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── backend-deployment.yaml
    ├── backend-service.yaml
    └── ingress.yaml
```

---

# 🔄 CI/CD Workflow

```text
Developer Pushes Code
           │
           ▼
       GitHub
           │
           ▼
       Jenkins
           │
           ▼
    Build Docker Image
           │
           ▼
       Push to ECR
           │
           ▼
       Deploy to EKS
           │
           ▼
      Health Check
           │
    ┌──────┴──────┐
    ▼             ▼
  Success      Failure
    │             │
    ▼             ▼
  Live      Rollback
Deployment
```

---

# 🐳 Docker Workflow

The application is containerized using Docker.

Frontend:
- NGINX Container

Backend:
- Node.js + Express Container

Docker images are built automatically by Jenkins and stored in Amazon ECR.

---

# ☸️ Kubernetes Deployment

Applications are deployed to Amazon EKS using:

- Deployments
- Services
- Ingress

Deployment Strategy:

```text
Rolling Update
```

Benefits:

- Zero downtime deployment
- High availability
- Automatic pod replacement

---

# 🌐 Ingress Routing

NGINX Ingress Controller routes traffic:

```text
/       → Frontend Service
/api    → Backend Service
```

Users access a single endpoint while Kubernetes routes traffic internally.

---

# ❤️ Health Check

Backend exposes:

```http
GET /api/health
```

Response:

```json
{
  "status": "UP"
}
```

Jenkins verifies the endpoint after deployment.

---

# 🔁 Automated Rollback

If health check fails:

```text
Health Check Failed
         │
         ▼
kubectl rollout undo
         │
         ▼
Previous Stable Version Restored
```

Rollback Command:

```bash
kubectl rollout undo deployment/backend -n portfolio
```

---

# 📋 Jenkins Pipeline Stages

```text
Build Docker Image
         ↓
Tag Docker Image
         ↓
Login To ECR
         ↓
Push To ECR
         ↓
Deploy To EKS
         ↓
Health Check
         ↓
Success / Rollback
```

---

# 🚀 Deployment Commands

## Build Docker Image

```bash
docker build -t backend-app .
```

## Push to ECR

```bash
docker push <ecr-repository-uri>
```

## Deploy to EKS

```bash
kubectl rollout restart deployment/backend -n portfolio
```

---

# 📈 Benefits

- Faster deployments
- Reduced manual effort
- Improved reliability
- Automated recovery
- Scalable infrastructure
- Production-style CI/CD workflow

---

# 🎓 Learning Outcomes

Through this project I learned:

- Docker Containerization
- Jenkins Pipeline Automation
- Amazon ECR
- Amazon EKS
- Kubernetes Deployments
- Ingress Configuration
- Health Monitoring
- Automated Rollbacks
- CI/CD Best Practices

---

# 👨💻 Author

**Justus Faby Jeyakumar**

DevOps | Cloud | Full Stack Developer

GitHub: https://github.com/JustusFaby 
