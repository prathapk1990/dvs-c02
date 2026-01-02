# Containers on AWS (ECS, ECR, Fargate)

**Exam Weight:** ⭐⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- ECS vs EKS
- Fargate vs EC2 launch type
- ECR for container images
- Task definitions

---

## Container Services

| Service | Description |
|---------|-------------|
| **ECS** | AWS container orchestration |
| **EKS** | Managed Kubernetes |
| **Fargate** | Serverless containers |
| **ECR** | Container image registry |

---

## ECS Launch Types

| Type | Management | Use Case |
|------|------------|----------|
| **EC2** | You manage instances | Control, cost optimization |
| **Fargate** | Serverless | Simplicity |

---

## Task Definition

Container config including:

- Image, CPU, memory
- Port mappings
- Environment variables
- IAM role

---

## ECR

- Private container registry
- Integrated with ECS/EKS
- Scan images for vulnerabilities

---

[← Back to Index](./README.md) | [Previous: Messaging](./15-messaging.md) | [Next: Elastic Beanstalk →](./17-elastic-beanstalk.md)
