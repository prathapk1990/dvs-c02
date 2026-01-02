# CloudFront - Content Delivery Network

**Exam Weight:** ⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- Edge locations and distributions
- Origin types (S3, ALB, custom)
- Cache behaviors
- Signed URLs/Cookies

---

## CloudFront Basics

- CDN with 400+ edge locations
- Cache content close to users
- Reduce latency globally

---

## Origins

| Origin | Use Case |
|--------|----------|
| **S3** | Static files |
| **ALB** | Dynamic content |
| **Custom** | On-premises servers |

---

## Cache Behaviors

Control caching per path:

- `/api/*` → Forward to ALB, no cache
- `/static/*` → Cache for 1 week

---

## Signed URLs vs Cookies

| Method | Use Case |
|--------|----------|
| **Signed URL** | Individual files |
| **Signed Cookies** | Multiple files, streaming |

---

[← Back to Index](./README.md) | [Previous: S3](./10-s3.md) | [Next: Lambda →](./12-lambda.md)
