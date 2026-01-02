# AWS CI/CD Pipeline

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Deployment (24%)

---

## Key Concepts

- CodeCommit, CodeBuild, CodeDeploy, CodePipeline
- CodeDeploy deployment strategies
- buildspec.yml and appspec.yml
- Pipeline stages

---

## CI/CD Overview

```text
CodeCommit ──► CodeBuild ──► CodeDeploy ──► EC2/Lambda/ECS
(source)       (build)       (deploy)
              ▲
              └── CodePipeline (orchestrates)
```

---

## CodeCommit

- Git-based source control
- Private repositories
- IAM authentication

---

## CodeBuild

- Managed build service
- Compiles, tests, produces artifacts
- Uses **buildspec.yml**

```yaml
# buildspec.yml
version: 0.2
phases:
  install:
    commands:
      - npm install
  build:
    commands:
      - npm run build
artifacts:
  files:
    - '**/*'
```

---

## CodeDeploy

### Deployment Strategies

| Strategy | Description |
|----------|-------------|
| **In-Place** | Update existing instances |
| **Blue/Green** | Deploy to new instances, switch |
| **Canary** | Small % first, then rest |
| **Linear** | Gradual rollout |

### appspec.yml

```yaml
# appspec.yml (EC2)
version: 0.0
hooks:
  BeforeInstall:
    - location: scripts/install.sh
  AfterInstall:
    - location: scripts/start.sh
```

---

## CodePipeline

Orchestrates the full pipeline:

```text
Source ──► Build ──► Test ──► Deploy ──► Approval ──► Prod
```

---

## Exam Tips

> **Question:** "Gradually deploy with ability to rollback"
> **Answer:** Use CodeDeploy with Blue/Green deployment.

> **Question:** "Need manual approval before production"
> **Answer:** Add approval action in CodePipeline.

---

[← Back to Index](./README.md) | [Previous: IaC](./18-infrastructure-as-code.md) | [Next: Monitoring →](./20-monitoring.md)
