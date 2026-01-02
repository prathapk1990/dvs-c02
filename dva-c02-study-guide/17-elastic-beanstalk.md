# AWS Elastic Beanstalk

**Exam Weight:** ⭐⭐⭐ Medium | **Domain:** Deployment (24%)

---

## Key Concepts

- Platform as a Service (PaaS)
- Deployment policies
- Environment types
- .ebextensions configuration

---

## Elastic Beanstalk Basics

- Deploy applications without managing infrastructure
- Supports: Node.js, Python, Java, .NET, Docker
- Manages: EC2, ALB, Auto Scaling, RDS

---

## Deployment Policies

| Policy | Downtime | Speed | Rollback |
|--------|----------|-------|----------|
| **All at once** | Yes | Fast | Redeploy |
| **Rolling** | Minimal | Medium | Manual |
| **Rolling with batch** | No | Slow | Manual |
| **Immutable** | No | Slowest | Terminate new |
| **Blue/Green** | No | Fast | Swap URLs |

---

## Configuration

**`.ebextensions/`** folder for customization:

- Install packages
- Configure files
- Run commands

```yaml
# .ebextensions/01_packages.config
packages:
  yum:
    git: []
```

---

[← Back to Index](./README.md) | [Previous: Containers](./16-containers.md) | [Next: IaC →](./18-infrastructure-as-code.md)
