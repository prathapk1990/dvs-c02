# Exam Tips & Strategies

**Final Review Before the Exam**

---

## Exam Overview

| Detail | Value |
|--------|-------|
| **Questions** | 65 |
| **Time** | 130 minutes (~2 min/question) |
| **Passing** | ~70% (46/65) |
| **Format** | Multiple choice, multiple response |

---

## Domain Weights

| Domain | Weight | Focus Areas |
|--------|--------|-------------|
| **Development** | 32% | Lambda, DynamoDB, API Gateway, S3 |
| **Security** | 26% | IAM, Cognito, Encryption |
| **Deployment** | 24% | CI/CD, Elastic Beanstalk, SAM |
| **Troubleshooting** | 18% | CloudWatch, X-Ray |

---

## Key Services to Master

### Highest Priority (know deeply)

- **Lambda**: Limits, invocation types, RDS Proxy
- **DynamoDB**: Keys, RCU/WCU, GSI/LSI
- **API Gateway**: Limits, authorizers, CORS
- **S3**: Storage classes, encryption, pre-signed URLs
- **IAM**: Policies, roles, least privilege

### High Priority

- SQS/SNS, CloudFormation/SAM, CodeDeploy/CodePipeline

---

## Common Question Patterns

### Pattern 1: "Most Secure"

→ Use IAM roles, encryption, least privilege

### Pattern 2: "Most Cost-Effective"

→ Serverless, spot instances, S3 lifecycle

### Pattern 3: "Highest Performance"

→ DAX, ElastiCache, CloudFront, provisioned IOPS

### Pattern 4: "Least Operational Overhead"

→ Managed services, serverless, Fargate

---

## Critical Numbers

| Service | Limit |
|---------|-------|
| Lambda timeout | **15 minutes** |
| API Gateway timeout | **30 seconds** |
| Lambda memory | **128 MB - 10 GB** |
| DynamoDB item size | **400 KB** |
| S3 object size | **5 TB** |
| SQS message size | **256 KB** |
| SQS retention | **14 days max** |

---

## Test-Taking Tips

1. **Read carefully**: Look for keywords like "most", "least", "secure"
2. **Eliminate wrong answers**: Usually 2 are clearly wrong
3. **Flag and return**: Don't spend too long on hard questions
4. **Trust your prep**: First instinct is often correct

---

## Last-Minute Checklist

- [ ] Lambda limits (15 min, 10 GB, 1000 concurrent)
- [ ] DynamoDB capacity (RCU/WCU calculations)
- [ ] S3 encryption types (SSE-S3, SSE-KMS, SSE-C)
- [ ] API Gateway timeout (30 seconds)
- [ ] IAM roles for EC2/Lambda (no embedded keys!)
- [ ] SQS vs SNS (queue vs pub-sub)
- [ ] CodeDeploy deployment strategies

---

**Good Luck! You've prepared well. 🎯**

---

[← Back to Index](./README.md) | [Previous: Other Serverless](./23-other-serverless.md)
