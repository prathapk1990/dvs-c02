# AWS Security & Encryption

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Security (26%)

---

## Key Concepts

- KMS for key management
- Secrets Manager vs Parameter Store
- Encryption at rest vs in transit

---

## AWS KMS (Key Management Service)

- Managed encryption keys
- Integrated with S3, EBS, RDS, etc.
- CMKs: Customer Master Keys

### Key Types

| Type | Management | Rotation |
|------|------------|----------|
| **AWS Managed** | AWS | Annual (auto) |
| **Customer Managed** | You | Optional |

---

## Secrets Manager

- Store secrets (passwords, API keys)
- **Automatic rotation** for RDS/Redshift
- Cost: $0.40/secret/month

---

## Parameter Store

- Store config values
- Free tier available
- Standard (free) vs Advanced (paid)
- No automatic rotation (use Lambda)

### Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| Rotation | Automatic | Manual/Lambda |
| Cost | $0.40/secret | Free tier |
| Use Case | DB passwords | Config values |

---

## Encryption

### At Rest

- S3: SSE-S3, SSE-KMS, SSE-C
- EBS: KMS encryption
- RDS: KMS encryption

### In Transit

- TLS/SSL everywhere
- API Gateway, ALB terminate SSL

---

## Exam Tips

> **Question:** "Automatically rotate database password"
> **Answer:** Use Secrets Manager with rotation enabled.

> **Question:** "Store config values cheaply"
> **Answer:** Use Parameter Store (free tier).

---

[← Back to Index](./README.md) | [Previous: Monitoring](./20-monitoring.md) | [Next: Advanced Identity →](./22-advanced-identity.md)
