# API Gateway

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Development with AWS Services (32%)

---

## Key Concepts

- HTTP API vs REST API
- Stages and stage variables
- Lambda/Cognito authorizers
- CORS configuration
- Request/response transformation
- API Gateway limits (30 sec timeout!)

---

## API Gateway Basics

- Fully managed **REST and HTTP APIs**
- **Serverless** - scales automatically
- Integrates with Lambda, EC2, DynamoDB, S3

---

## API Types

| Feature | HTTP API | REST API |
|---------|----------|----------|
| **Cost** | Cheaper | More expensive |
| **Latency** | Lower | Higher |
| **Features** | Basic | Full (caching, transforms) |
| **Use Case** | Simple APIs | Complex APIs |

---

## API Gateway Limits (KNOW THIS!)

| Limit | Value |
|-------|-------|
| **Request Timeout** | **30 seconds** |
| **Payload Size** | 10 MB |
| **Throttling** | 10,000 req/sec |
| **Burst** | 5,000 concurrent |

> **Exam Tip:** Lambda can run 15 min, but API Gateway times out at 30 seconds!

---

## Stages

Separate environments for your API:

```text
https://api.example.com/dev/users   ► dev backend
https://api.example.com/prod/users  ► prod backend
```

**Stage Variables:**

- Pass config to Lambda
- Different DB endpoints per stage

---

## Integration Types

| Type | Backend | Use Case |
|------|---------|----------|
| **Lambda** | Lambda function | Serverless |
| **HTTP** | External URL | Proxy |
| **AWS** | AWS services | Direct DynamoDB/S3 |
| **Mock** | None | Testing |

---

## Authentication

### Options

| Method | Description |
|--------|-------------|
| **Lambda Authorizer** | Custom token validation |
| **Cognito** | JWT from user pool |
| **IAM** | AWS credentials (SigV4) |
| **API Keys** | Simple usage tracking |

### Lambda Authorizer

```text
Request ──► API Gateway ──► Lambda Authorizer
                                    │
                            Valid? ─┼─► Yes ──► Backend
                                    └─► No ──► 403 Denied
```

---

## CORS

**Problem:** Browser blocks cross-origin requests

**Solution:** Enable CORS on API Gateway

```text
Headers to configure:
- Access-Control-Allow-Origin
- Access-Control-Allow-Methods
- Access-Control-Allow-Headers
```

> **Exam Tip:** If browser shows CORS error, configure it on API Gateway (not Lambda).

---

## Caching

- Cache responses at API Gateway
- Default TTL: 5 minutes (0-3600 sec)
- Reduces backend calls

---

## Request/Response Mapping

Transform requests before backend, responses before client:

```text
Client Request ──► Mapping Template ──► Backend
                   (VTL transform)

Backend Response ──► Mapping Template ──► Client
```

---

## Exam Tips

> **Question:** "API times out after 30 seconds but Lambda runs for 60 seconds"
> **Answer:** API Gateway max timeout is 30 seconds. Use async invocation or Step Functions for longer.

> **Question:** "How to implement custom token validation?"
> **Answer:** Use Lambda Authorizer.

> **Question:** "Browser shows CORS error"
> **Answer:** Enable CORS on API Gateway resources.

---

[← Back to Index](./README.md) | [Previous: DynamoDB](./13-dynamodb.md) | [Next: Messaging →](./15-messaging.md)
