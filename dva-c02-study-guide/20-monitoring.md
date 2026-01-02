# Monitoring, Logging & Auditing

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Troubleshooting & Optimization (18%)

---

## Key Concepts

- CloudWatch Metrics, Logs, Alarms
- X-Ray for distributed tracing
- CloudTrail for API auditing

---

## CloudWatch

### Metrics

- Numeric data (CPU, memory, requests)
- 15-month retention
- Custom metrics via PutMetricData

### Logs

- Collect from Lambda, EC2, containers
- Log groups → Log streams
- Insights for queries

### Alarms

- Monitor metrics, trigger actions
- States: OK, ALARM, INSUFFICIENT_DATA
- Actions: SNS, Auto Scaling, Lambda

---

## X-Ray

Distributed tracing:

```text
API Gateway ──► Lambda ──► DynamoDB
    │              │           │
    └──────── X-Ray Trace ─────┘
```

- Service map visualization
- Latency analysis
- Error identification

---

## CloudTrail

- Logs all API calls
- Who did what, when
- 90-day history (longer with S3)

---

## Exam Tips

> **Question:** "Identify slow service in microservices"
> **Answer:** Use X-Ray for distributed tracing.

> **Question:** "Who deleted the S3 bucket?"
> **Answer:** Check CloudTrail logs.

---

[← Back to Index](./README.md) | [Previous: CI/CD](./19-cicd.md) | [Next: Security →](./21-security.md)
