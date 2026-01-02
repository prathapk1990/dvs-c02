# Advanced Identity & Access

**Exam Weight:** ⭐⭐⭐ Medium | **Domain:** Security (26%)

---

## Key Concepts

- Cognito User Pools vs Identity Pools
- STS AssumeRole
- Federation

---

## Amazon Cognito

### User Pools

- User directory for sign-up/sign-in
- Returns JWT tokens
- Use for: Authentication

### Identity Pools

- Exchange tokens for AWS credentials
- Temporary access to AWS services
- Use for: Authorization to AWS

```text
User ──► Cognito User Pool ──► JWT
              │
              ▼
        Cognito Identity Pool ──► AWS Credentials
              │
              ▼
        Access S3, DynamoDB, etc.
```

---

## STS (Security Token Service)

Temporary credentials:

- **AssumeRole**: Cross-account access
- **AssumeRoleWithSAML**: Federation
- **AssumeRoleWithWebIdentity**: Social login

---

## Exam Tips

> **Question:** "Mobile app needs S3 access"
> **Answer:** Use Cognito Identity Pool for temporary AWS credentials.

---

[← Back to Index](./README.md) | [Previous: Security](./21-security.md) | [Next: Other Serverless →](./23-other-serverless.md)
