# AWS Integration & Messaging (SQS, SNS, Kinesis)

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Development with AWS Services (32%)

---

## Key Concepts

- SQS Standard vs FIFO
- Visibility timeout and long polling
- SNS pub-sub pattern
- SQS vs SNS vs Kinesis
- Fan-out architecture

---

## Amazon SQS - Message Queue

### Standard vs FIFO

| Feature | Standard | FIFO |
|---------|----------|------|
| **Ordering** | Best-effort | Guaranteed |
| **Duplicates** | Possible | Prevented |
| **Throughput** | Unlimited | 300 msg/sec |
| **Use Case** | Most apps | Order-critical |

### Key Settings

| Setting | Default | Purpose |
|---------|---------|---------|
| **Visibility Timeout** | 30 sec | Hide message while processing |
| **Long Polling** | 0 sec | Wait for messages (set 20s) |
| **Retention** | 4 days | How long messages kept (max 14) |

> **Exam Tip:** If messages reappear, increase visibility timeout.

---

## Amazon SNS - Publish/Subscribe

- One publisher → Many subscribers
- Push-based delivery
- Subscribers: Lambda, SQS, HTTP, Email, SMS

### Fan-Out Pattern

```text
          ┌──► SQS (processing)
SNS Topic ┼──► Lambda (analytics)
          └──► Email (alerts)
```

---

## SQS vs SNS vs Kinesis

| Use Case | Service |
|----------|---------|
| Async task queue | SQS |
| Broadcast to many | SNS |
| Real-time streaming | Kinesis |
| Order-critical queue | SQS FIFO |

---

## Kinesis

| Service | Purpose |
|---------|---------|
| **Data Streams** | Real-time processing |
| **Firehose** | Load to S3/Redshift |
| **Analytics** | SQL on streams |

---

## EventBridge

Serverless event bus:

- Scheduled events (cron)
- React to AWS events
- Targets: Lambda, SQS, SNS, etc.

---

## Exam Tips

> **Question:** "Ensure message processed exactly once"
> **Answer:** Use SQS FIFO queue.

> **Question:** "One event triggers multiple systems"
> **Answer:** Use SNS with multiple subscribers (fan-out).

---

[← Back to Index](./README.md) | [Previous: API Gateway](./14-api-gateway.md) | [Next: Containers →](./16-containers.md)
