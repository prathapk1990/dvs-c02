# AWS Lambda - Serverless Computing

**Exam Weight:** ⭐⭐⭐⭐⭐ Highest | **Domain:** Development with AWS Services (32%)

---

## Key Concepts

- Lambda limits (timeout, memory, concurrency)
- Invocation models (sync, async, event source mapping)
- Cold starts and Provisioned Concurrency
- Lambda Layers
- Lambda with databases (RDS Proxy)

---

## Lambda Basics

- **Serverless** compute - no servers to manage
- **Pay only** for execution time (billed per ms)
- **Auto-scales** from 0 to 1000s concurrent
- **Max timeout**: 15 minutes

---

## Lambda Limits (KNOW THESE!)

| Limit | Value |
|-------|-------|
| **Max Timeout** | **15 minutes** (900 seconds) |
| **Max Memory** | 10 GB |
| **Min Memory** | 128 MB |
| **Ephemeral Storage** | 10 GB (`/tmp`) |
| **Concurrent Executions** | 1,000 (default) |
| **Deployment Package** | 50 MB (zipped), 250 MB (unzipped) |

> **Memory = CPU**: 1769 MB = 1 full vCPU

---

## Invocation Models

### Synchronous

```text
API Gateway ───► Lambda ───► Response
                (waits)
```

- Caller waits for response
- Timeout: 15 min max
- Use: REST APIs, real-time

### Asynchronous

```text
S3 Event ───► Lambda Queue ───► Lambda
                              (retries: 0-2)
                                  │
                                  ▼ (failed)
                              Dead Letter Queue
```

- Fire and forget
- Built-in retries (0-2)
- DLQ for failures
- Use: Background jobs

### Event Source Mapping

```text
SQS/Kinesis ◄───poll───► Lambda
              (batches)
```

- Lambda polls source
- Processes in batches
- Use: Queue/stream processing

---

## Cold Starts

### What Is It?

First invocation slower (1-2s) - container initialization.

### Solutions

| Solution | Use Case |
|----------|----------|
| **Provisioned Concurrency** | Eliminate cold starts |
| **Keep code small** | Faster download |
| **Minimize init code** | Faster bootstrap |

---

## Lambda Layers

Share code across functions:

```text
Lambda Function
├── Your code
├── Layer 1 (AWS SDK)
└── Layer 2 (Custom libs)
    └── Located at /opt/
```

**Use Cases:**

- Shared libraries
- Custom runtimes
- Monitoring extensions

---

## Lambda with Databases

### Problem

Each invocation = new DB connection → pool exhausted

### Solution: RDS Proxy

```text
Lambda ──► RDS Proxy ──► Database
(1000s)    (pooling)     (100 connections)
```

---

## Lambda Concurrency

| Type | Description |
|------|-------------|
| **Reserved** | Set limit per function |
| **Provisioned** | Pre-warm instances (no cold start) |
| **Unreserved** | Shared pool (1000 default) |

---

## Lambda Environment Variables

```python
import os

# Read environment variable
db_host = os.environ['DB_HOST']
api_key = os.environ['API_KEY']
```

- Pass config without code changes
- Can encrypt with KMS

---

## CLI Examples

```bash
# Create Lambda function
aws lambda create-function \
  --function-name my-function \
  --runtime python3.9 \
  --role arn:aws:iam::123456789:role/lambda-role \
  --handler lambda_function.handler \
  --zip-file fileb://function.zip

# Invoke synchronously
aws lambda invoke \
  --function-name my-function \
  --payload '{"key": "value"}' \
  response.json

# Invoke asynchronously
aws lambda invoke \
  --function-name my-function \
  --invocation-type Event \
  --payload '{"key": "value"}' \
  response.json

# Update function code
aws lambda update-function-code \
  --function-name my-function \
  --zip-file fileb://new-code.zip
```

---

## Exam Tips

> **Question:** "Lambda function timeout after 20 minutes"
> **Answer:** Not possible - max is 15 minutes. Use Step Functions or ECS for longer.

> **Question:** "Lambda exhausts database connections"
> **Answer:** Use RDS Proxy for connection pooling.

> **Question:** "Eliminate Lambda cold starts for APIs"
> **Answer:** Use Provisioned Concurrency.

---

[← Back to Index](./README.md) | [Previous: CloudFront](./11-cloudfront.md) | [Next: DynamoDB →](./13-dynamodb.md)
