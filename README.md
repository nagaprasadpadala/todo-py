# Todo Application - AWS DevOps CI/CD Pipeline with Jenkins, Docker & Amazon EKS

## Project Overview

This project demonstrates a complete end-to-end CI/CD pipeline for deploying a Python Flask Todo application on Amazon EKS using Jenkins and Docker.

The objective of this project is to showcase modern DevOps practices including containerization, continuous integration, continuous deployment, Kubernetes orchestration, and AWS cloud deployment.

---

# Architecture

```
                Developer
                    │
                    ▼
              GitHub Repository
                    │
                    ▼
             Jenkins Pipeline
        ┌──────────────────────┐
        │ Git Pull             │
        │ Build Docker Image   │
        │ Push to Docker Hub   │
        │ Deploy to Amazon EKS │
        └──────────────────────┘
                    │
                    ▼
               Docker Hub
                    │
                    ▼
             Amazon EKS Cluster
                    │
                    ▼
             Kubernetes Deployment
                    │
                    ▼
                   Pods
                    │
                    ▼
         Kubernetes Service (LoadBalancer)
                    │
                    ▼
          AWS Classic Load Balancer
                    │
                    ▼
                Web Browser
```

---

# Technologies Used

- Python 3.12
- Flask
- HTML
- CSS
- Docker
- Docker Hub
- Jenkins
- Kubernetes
- Amazon EKS
- kubectl
- eksctl
- AWS EC2
- AWS VPC
- AWS Elastic Load Balancer
- Git
- GitHub

---

# Project Structure

```
todo-py/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
│
├── templates/
│     └── index.html
│
├── static/
│     └── style.css
│
└── k8s/
      ├── deployment.yml
      └── service.yml
```

---

# CI/CD Pipeline

## Stage 1 – Pull Source Code

Jenkins pulls the latest source code from GitHub.

```groovy
git branch: 'master',
url: 'https://github.com/username/todo-py.git'
```

---

## Stage 2 – Build Docker Image

```
docker build -t todo-py:${BUILD_NUMBER} .
```

---

## Stage 3 – Push Image to Docker Hub

```
docker tag todo-py:${BUILD_NUMBER} username/todo-py:${BUILD_NUMBER}

docker push username/todo-py:${BUILD_NUMBER}
```

---

## Stage 4 – Deploy to Amazon EKS

```
kubectl apply -f k8s/deployment.yml

kubectl apply -f k8s/service.yml
```

---

## Stage 5 – Rolling Update

```
kubectl set image deployment/todo-app \
todo-app=username/todo-py:${BUILD_NUMBER}

kubectl rollout status deployment/todo-app
```

---

# Docker

Build Image

```
docker build -t todo-py .
```

Run Container

```
docker run -p 5000:5000 todo-py
```

---

# Kubernetes Deployment

Create Namespace

```
kubectl create namespace webapps
```

Deploy Application

```
kubectl apply -f deployment.yml
```

Deploy Service

```
kubectl apply -f service.yml
```

Verify

```
kubectl get pods -n webapps

kubectl get svc -n webapps
```

---

# Jenkins Pipeline

The Jenkins pipeline performs:

- Pull code from GitHub
- Build Docker image
- Push image to Docker Hub
- Deploy Kubernetes manifests
- Update Deployment image
- Wait for successful rollout

---

# AWS Resources Used

- Amazon EC2
- Amazon EKS
- VPC
- Internet Gateway
- NAT Gateway
- Public Subnets
- Private Subnets
- Elastic Load Balancer
- Security Groups
- IAM Roles

---

# Deployment Verification

Verify Pods

```
kubectl get pods -n webapps
```

Verify Deployment

```
kubectl get deployment -n webapps
```

Verify Service

```
kubectl get svc -n webapps
```

Verify Endpoints

```
kubectl get endpoints -n webapps
```

---

# Troubleshooting Checklist

## Jenkins

✔ Build Successful

```
Finished: SUCCESS
```

---

## Pods

```
kubectl get pods
```

Expected

```
Running
```

---

## Deployment

```
kubectl describe deployment
```

---

## Service

```
kubectl describe svc
```

Verify

- LoadBalancer
- Endpoints
- NodePort

---

## Endpoints

```
kubectl get endpoints
```

Should not be

```
<none>
```

---

## Application Logs

```
kubectl logs <pod>
```

Expected

```
Running on 0.0.0.0:5000
```

---

## Internal Service Test

```
kubectl run curl-test \
--image=curlimages/curl \
--rm -it \
--restart=Never -- \
curl http://todo-service
```

Expected

```
HTTP/1.1 200 OK
```

---

## Load Balancer

Verify

- Internet Facing
- Listener
- Health Check
- Target Instances

---

## Security Groups

Verify

- HTTP 80
- NodePort
- All Traffic (for testing)

---

## Network ACL

Allow

- Inbound
- Outbound

---

## VPC

Verify

- DNS Resolution
- DNS Hostnames
- Public Subnets
- Internet Gateway

---

## Final Root Cause

While testing the application, the ELB URL was opened using

```
https://
```

The Classic Load Balancer was configured only for

```
HTTP (Port 80)
```

There was no HTTPS listener (443).

Using

```
http://<ELB-DNS>
```

resolved the issue successfully.

---

# Future Improvements

- AWS Load Balancer Controller
- Application Load Balancer (ALB)
- Network Load Balancer (NLB)
- Ingress Controller
- Helm Charts
- Prometheus Monitoring
- Grafana Dashboard
- Horizontal Pod Autoscaler
- Liveness Probe
- Readiness Probe
- SonarQube Integration
- Trivy Image Scanning
- ArgoCD GitOps Deployment

---

# Learning Outcomes

Through this project I learned:

- Jenkins Pipeline
- Docker Image Creation
- Docker Hub Integration
- Kubernetes Deployment
- Amazon EKS
- Kubernetes Services
- LoadBalancer Services
- Rolling Updates
- Kubernetes Troubleshooting
- AWS Networking
- Security Groups
- VPC Architecture
- End-to-End CI/CD Implementation

---

# Author

**Naga Prasad**

GitHub: https://github.com/nagaprasadpadala
