# 🚀 Deploy Flask REST API on AWS ECS Fargate using Docker, ECR & Application Load Balancer

## 📌 Project Overview

This project demonstrates the deployment of a containerized Flask REST API on **Amazon ECS Fargate** using Docker and AWS cloud services.

The application is packaged into a Docker image, stored in Amazon Elastic Container Registry (ECR), and deployed using ECS Fargate with two running tasks. An Application Load Balancer (ALB) distributes incoming HTTP traffic between the containers, while Amazon CloudWatch is used for centralized application logging.

## 🏗️ Architecture

**Application Flow:**

User → Application Load Balancer → Target Group → ECS Fargate Tasks → Flask API

Docker Image → Amazon ECR → ECS Fargate

ECS Containers → Amazon CloudWatch Logs

## 🛠️ Technologies & AWS Services Used

- **Python & Flask** – REST API development
- **Docker** – Containerization
- **Multi-stage Dockerfile** – Optimized container image
- **Amazon ECR** – Docker image storage
- **Amazon ECS** – Container orchestration
- **AWS Fargate** – Serverless container deployment
- **Application Load Balancer** – Traffic distribution
- **Amazon CloudWatch** – Application logging
- **AWS IAM** – Task execution permissions
- **Ubuntu WSL & VS Code** – Development environment

## ⚙️ Project Implementation

### 1. Flask Application
- Developed a Flask REST API.
- Created `/` endpoint for the welcome message.
- Created `/health` endpoint for application health checks.

### 2. Docker Containerization
- Created a multi-stage Dockerfile.
- Built the Docker image locally.
- Tested the container locally.

### 3. Amazon ECR
- Created a private ECR repository.
- Authenticated Docker with AWS ECR.
- Tagged and pushed the Docker image to ECR.

### 4. ECS Fargate Deployment
- Created an ECS cluster.
- Created an ECS task definition.
- Configured the ECS Task Execution IAM Role.
- Deployed the Flask application using two Fargate tasks.

### 5. Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured an IP-based Target Group.
- Configured HTTP listener on port 80.
- Connected the ALB with the ECS service.
- Verified both ECS targets as Healthy.

### 6. CloudWatch Logging
- Configured an ECS CloudWatch Log Group.
- Checked container log streams.
- Verified application logs.

## 🔌 API Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns application welcome message |
| `/health` | Returns application health status |

Example health response:

```json
{
  "status": "healthy",
  "hostname": "container-hostname"
}
```

## 🔐 Security Configuration

- Used IAM Task Execution Role for ECS.
- Used a private Amazon ECR repository.
- Configured security groups for ALB and ECS task communication.
- Allowed application traffic through the ALB on HTTP port 80.
- Restricted ECS container port 5000 access to the ALB security group.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Docker image creation and management.
- Deploying containerized applications on AWS.
- Working with ECS Fargate.
- Managing private container images using ECR.
- Configuring Application Load Balancers and Target Groups.
- Understanding security group communication.
- Monitoring container logs using CloudWatch.
- Troubleshooting AWS deployment and networking issues.

## 🧹 Cost Management

AWS resources such as Fargate tasks and Application Load Balancers can incur charges. Resources were stopped or scheduled for cleanup after testing to avoid unnecessary costs.

## 👩‍💻 Author

**Neha Nair**

Aspiring DevOps Engineer

Skills: Linux | AWS | Docker | Kubernetes | Terraform | Ansible | Git & GitHub

---

## 📸 Project Screenshots

### Amazon ECR – Container Repository
![ECR Repository](ecr.png)

### ECS Fargate – Running Tasks
![Running Tasks](task.png)

### Target Group – Healthy Targets
![Healthy Targets](health.png)

### CloudWatch – Application Logs
![CloudWatch Logs](logs.png)

