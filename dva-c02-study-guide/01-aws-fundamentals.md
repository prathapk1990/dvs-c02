# AWS Fundamentals & Infrastructure

**Exam Weight:** ⭐ Low | **Domain:** General Knowledge

---

## Key Concepts

- AWS Global Infrastructure (Regions, AZs, Edge Locations)
- Global vs Regional services
- Region selection criteria

---

## AWS Global Infrastructure Overview

### Regions

AWS has **30+ geographic regions** worldwide, each consisting of multiple data centers.

| Region Code | Location | Common Use |
|-------------|----------|------------|
| `us-east-1` | N. Virginia | Default region, most services first available here |
| `us-west-2` | Oregon | Popular for west coast US |
| `eu-west-1` | Ireland | Popular for European customers |
| `ap-southeast-1` | Singapore | Popular for Asia-Pacific |

**Key Points:**

- A region is a **cluster of data centers**
- Most AWS services are **region-scoped** (data stays in region)
- Choose region based on: compliance, proximity, available services, pricing

### Availability Zones (AZs)

Each region has **3-6 Availability Zones** (minimum 3 required for region designation).

```text
Region: us-east-1
├── us-east-1a (AZ 1) ─┐
├── us-east-1b (AZ 2) ─┼── High-bandwidth, low-latency links
├── us-east-1c (AZ 3) ─┤
├── us-east-1d (AZ 4) ─┤
├── us-east-1e (AZ 5) ─┤
└── us-east-1f (AZ 6) ─┘
```

**Key Points:**

- Each AZ is **one or more discrete data centers**
- AZs are **physically isolated** (separate power, networking, connectivity)
- Connected via **ultra-low-latency networking** (< 2ms between AZs)
- Design for **high availability** by deploying across multiple AZs

### Edge Locations

- **400+ Edge Locations** & 10+ Regional Edge Caches
- Located in **90+ cities** across **40+ countries**
- Used by **CloudFront** (CDN) and **Route 53** (DNS)
- Bring content closer to end users for lower latency

---

## Global vs Regional Services

### Global Services (No region selection needed)

| Service | Purpose | Notes |
|---------|---------|-------|
| **IAM** | Identity & Access | Users, roles, policies are global |
| **Route 53** | DNS | Global DNS service |
| **CloudFront** | CDN | Edge locations worldwide |
| **WAF** | Web Application Firewall | Can be global or regional |
| **AWS Organizations** | Multi-account management | Global |

### Regional Services (Must select a region)

| Service | Scope |
|---------|-------|
| EC2, Lambda | Instances/functions run in specific region |
| RDS, DynamoDB | Database in specific region |
| S3 | Buckets are regional (unique global names) |
| VPC | Virtual network in specific region |

> **Exam Tip:** S3 bucket names are **globally unique**, but data is stored in a **specific region**.

---

## Choosing an AWS Region

### Decision Criteria

| Factor | Consideration | Example |
|--------|---------------|---------|
| **Compliance** | Data residency laws | GDPR requires EU data in EU region |
| **Latency** | Proximity to users | Use `ap-southeast-1` for Singapore users |
| **Service Availability** | Not all services in all regions | Check regional service availability |
| **Pricing** | Varies by region | `us-east-1` often cheapest |

### Region Selection Flowchart

```text
Start
  │
  ├─ Data compliance requirements? ──Yes──► Use compliant region
  │                                         (e.g., GDPR → eu-central-1)
  No
  │
  ├─ Where are your users? ──► Choose closest region for latency
  │
  ├─ Need specific service? ──► Check if available in region
  │
  └─ Default: us-east-1 (most services, often lowest cost)
```

---

## CLI Examples

### List Available Regions

```bash
# List all available regions
aws ec2 describe-regions --output table

# List regions with specific service (e.g., Lambda)
aws lambda list-functions --region us-east-1
```

### Check Current Region Configuration

```bash
# View current AWS CLI region
aws configure get region

# Set default region
aws configure set region us-west-2

# Override region for single command
aws s3 ls --region eu-west-1
```

---

## Exam Tips

> **Common Question Pattern:** "A company needs to ensure data never leaves a specific country. Which AWS feature helps with this?"
> **Answer:** Deploy resources in a region within that country. AWS regions are isolated, and data doesn't leave the region without explicit action.

> **Common Question Pattern:** "How can an application achieve high availability?"
> **Answer:** Deploy across multiple Availability Zones within a region.

---

## Best Practices

1. **Multi-AZ Deployment:** Always deploy production workloads across at least 2 AZs
2. **Region Selection:** Start with `us-east-1` unless compliance/latency requirements dictate otherwise
3. **Edge Locations:** Use CloudFront for static content to leverage edge locations
4. **Cost Awareness:** Check pricing by region - can vary by 10-20%

---

[← Back to Index](./README.md) | [Next: IAM →](./02-iam.md)
