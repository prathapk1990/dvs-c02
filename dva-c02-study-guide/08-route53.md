# Route 53 - DNS & Domain Management

**Exam Weight:** ⭐ Low | **Domain:** Development with AWS Services

---

## Key Concepts

- DNS record types (A, CNAME, Alias)
- Routing policies
- Health checks

---

## DNS Record Types

| Type | Use Case |
|------|----------|
| **A** | IPv4 address |
| **AAAA** | IPv6 address |
| **CNAME** | Alias to another domain (can't be apex) |
| **Alias** | AWS resource (can be apex domain) |

> **Exam Tip:** Use Alias records for AWS resources (free, faster).

---

## Routing Policies

| Policy | Use Case |
|--------|----------|
| **Simple** | Single resource |
| **Weighted** | A/B testing, gradual migration |
| **Latency** | Route to closest region |
| **Failover** | Active-passive DR |
| **Geolocation** | Route by user location |

---

[← Back to Index](./README.md) | [Previous: Databases](./07-databases.md) | [Next: VPC →](./09-vpc.md)
