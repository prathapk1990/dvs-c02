# Amazon VPC - Networking

**Exam Weight:** ⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- VPC, Subnets, Route Tables
- Internet Gateway vs NAT Gateway
- Security Groups vs NACLs
- VPC Endpoints

---

## VPC Basics

- Virtual Private Cloud (isolated network)
- Spans AZs within a region
- CIDR block defines IP range

---

## Subnets

| Type | Internet Access | Use Case |
|------|-----------------|----------|
| **Public** | Yes (via IGW) | Web servers, ALB |
| **Private** | No (outbound via NAT) | Databases, backend |

---

## Gateways

| Gateway | Purpose |
|---------|---------|
| **Internet Gateway** | Public internet access |
| **NAT Gateway** | Outbound-only for private subnets |

---

## Security

| Feature | Level | Stateful |
|---------|-------|----------|
| **Security Groups** | Instance | Yes |
| **NACLs** | Subnet | No |

---

## VPC Endpoints

Access AWS services without internet:

- **Gateway**: S3, DynamoDB (free)
- **Interface**: All other services (cost)

---

[← Back to Index](./README.md) | [Previous: Route 53](./08-route53.md) | [Next: S3 →](./10-s3.md)
