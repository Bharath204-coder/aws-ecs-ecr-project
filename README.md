# AWS ECS Fargate Deployment Using ECR (Step-by-Step)

This project demonstrates a complete containerized application deployment using Amazon Elastic Container Registry (ECR) and Amazon Elastic Container Service (ECS) with the Fargate launch type.

---

## 📌 Project Objective

- Create a private Amazon ECR repository
- Build and push a Docker image to ECR
- Create an ECS cluster using Fargate
- Create an ECS task definition using the ECR image
- Deploy the application using an ECS service
- Verify the running container

---

## 🛠️ Tech Stack

- Python (Flask)
- Docker
- Amazon ECR
- Amazon ECS (Fargate)
- AWS CLI

---


---

## 1️⃣ Create a Private Amazon ECR Repository

- Open AWS Console → Elastic Container Registry (ECR)
- Click **Create repository**
- Repository name: `datacenter-ecr`
- Visibility: **Private**
- Repository created successfully
- 📸 Image:
  <img width="1879" height="793" alt="repo" src="https://github.com/user-attachments/assets/13531d3a-fbd8-4d6f-930e-b817e02da37c" />


---

---


## 2️⃣ Build Docker Image from Application

Navigate to the project directory:

```bash
cd datacenter-ecs-ecr-project
```
Build the Docker image using the Dockerfile:
```bash
docker build -t datacenter-ecr:latest .
```

---

---
## 3️⃣ Authenticate Docker with Amazon ECR

Login to ECR using AWS CLI:
```bash
aws ecr get-login-password --region us-east-1 \
| docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com
```

---

---
## 4️⃣ Tag and Push Docker Image to ECR

Tag the image:
```bash
docker tag datacenter-ecr:latest \
<aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/datacenter-ecr:latest
```
- Push the image:
```bash
docker push <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/datacenter-ecr:latest
```

---

---
## 5️⃣ Create ECS Cluster (Fargate)

- Open AWS Console → Elastic Container Service (ECS)
- Click Create Cluster
- Template: Networking only (Fargate)
- Cluster name: datacenter-cluster

---

---
## 6️⃣ Create ECS Task Definition

- Go to ECS → Task Definitions → Create
- Launch type: Fargate
- Task definition name: datacenter-taskdefinition
- CPU: 0.25 vCPU
- Memory: 512 MiB
  - ## Container Configuration
  - Container name: datacenter-container
  - Image:
  ```bash
  <aws-account-id>.dkr.ecr.us-east-1.amazonaws.com/datacenter-ecr:latest
  ```
  - Port mapping: 80
  - 📸 Image:
    <img width="1851" height="760" alt="TaskDefinition" src="https://github.com/user-attachments/assets/9f088964-d8b4-49d0-b48b-2dd9cfdc910a" />

  ---

  ---

## 7️⃣ Deploy Application Using ECS Service

- Open ECS → Clusters → datacenter-cluster
- Click Create Service
- Launch type: Fargate
- Task definition: datacenter-taskdefinition
- Service name: datacenter-service
- Desired tasks: 1
- Auto-assign public IP: Enabled

---

---
## 8️⃣ Verify Running Task

- Navigate to ECS → Tasks
- Task status: RUNNING
- Container started successfully
- 📸 Image:
  <img width="1866" height="812" alt="cluster1" src="https://github.com/user-attachments/assets/574a154a-4c2c-46d5-8f35-0189d3bf0925" />

---
---
