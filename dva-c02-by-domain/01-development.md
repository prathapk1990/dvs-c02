# Domain 1: Development with AWS Services (32%)

**Exam Weight:** ⭐⭐⭐⭐⭐ Highest (32%)

This domain covers the core "building blocks" of applications on AWS. You must be deeply familiar with serverless architectures, database interactions, and application integration.

---

## 1. Serverless Compute: AWS Lambda

### Key Concepts

- **Execution Model:** Event-driven, transient, stateless.
- **Pricing:** Pay per request + duration (GB-seconds).
- **Limits (Crucial for Exam):**
  - **Memory:** 128 MB to 10 GB (CPU scales with memory).
  - **Timeout:** Max 15 minutes (900 seconds).
  - **Deployment Pkg:** 50 MB (zipped), 250 MB (unzipped).
  - **Concurrency:** 1,000 default soft limit per region.

### Essential Features

- **Layers:** Share code/libraries across functions (keep deployment package small).
- **Versions & Aliases:**
  - **Version:** Immutable snapshot of code (`$LATEST` is mutable).
  - **Alias:** Pointer to a version (e.g., `Prod` -> `v1`, `Dev` -> `$LATEST`). **Use aliases for Blue/Green deployment.**
- **Lambda SnapStart:** Java-only optimization to reduce cold starts (caches init phase).
- **RDS Proxy:** **ALWAYS** use for Lambda + RDS to prevent connection exhaustion.

### Lambda Invocation Modes

1. **Synchronous:** Client waits (API Gateway, ALB). Errors returned to client.
2. **Asynchronous:** Fire & forget (S3, SNS, EventBridge). **Built-in retries (2)**. **Dead Letter Queue (DLQ)** support.
3. **Event Source Mapping:** Polls stream/queue (SQS, Kinesis, DynamoDB Streams). Process in batches.

### Exam Scenarios
>
> **Q:** How to perform Canary deployment in Lambda?
> **A:** Use **Aliases** with traffic shifting (e.g., 90% to v1, 10% to v2).

> **Q:** Lambda accessing resources in VPC?
> **A:** Needs **ENI** (Elastic Network Interface). Increases cold start (unless using recent improvements). Cannot access internet unless VPC has NAT Gateway.

---

## 2. Serverless APIs: API Gateway

### Key Concepts

- **REST APIs vs HTTP APIs:** HTTP APIs are cheaper/faster but feature-limited (no caching, WAF). REST APIs have full features.
- **Endpoint Types:**
  - **Edge-Optimized:** Default, uses CloudFront (global clients).
  - **Regional:** Clients in same region (lower latency for local).
  - **Private:** VPC access only (via Interface Endpoint).

### Critical Features

- **Stages:** Deployments (Dev, Prod).
- **Stage Variables:** Dynamic config (e.g., select Lambda alias: `myFunction:${stageVariables.lambdaAlias}`).
- **Caching:** Cache GET requests for performance (TTL 0-3600s). **Invalidate** via header `Cache-Control: max-age=0`.
- **Throttling:** 10,000 RPS limit. Returns `429 Too Many Requests`.
- **Integration Types:**
  - **Lambda Proxy:** Passes full request to Lambda (flexible).
  - **Lambda Non-Proxy:** API Gateway transforms request (VTL) before sending to Lambda.

### Exam Scenarios
>
> **Q:** Legacy SOAP service needs REST interface?
> **A:** Use API Gateway as a proxy with request/response mapping templates.

> **Q:** Prevent API abuse?
> **A:** Use **Usage Plans** and **API Keys** for throttling and quotas.

---

## 3. NoSQL Database: Amazon DynamoDB

### Key Concepts

- **Performance:** Single-digit millisecond latency.
- **Mode:** Provisioned (predictable) vs On-Demand (unpredictable/spiky).
- **Primary Key:**
  - **Partition Key (PK):** Hashing (must be unique).
  - **Composite Key (PK + Sort Key):** PK for grouping, SK for ordering.

### Indexes (High Exam Probability)

| Feature | Local Secondary Index (LSI) | Global Secondary Index (GSI) |
|---------|-----------------------------|------------------------------|
| **Key** | Same PK, different SK | Different PK, different SK |
| **Created** | At table creation ONLY | Anytime |
| **Scope** | Partition specific | Entire table |
| **Consistency** | Strong or Eventual | **Eventual ONLY** |

### Advanced Features

- **DAX (Accelerator):** In-memory cache for **microseconds** latency. No code changes needed.
- **TTL (Time To Live):** Auto-delete items (e.g., session data) at specific timestamp (free).
- **Streams:** Ordered flow of changes (INSERT, MODIFY, DELETE). Triggers Lambda.
- **Optimistic Locking:** Use version number to prevent overwrites (`ConditionalWrites`).

### Calculation to Know

- **RCU:** 1 RCU = 1 strongly consistent read (4KB) or 2 eventual reads.
- **WCU:** 1 WCU = 1 write (1KB).
- *Example:* Read 10 items/sec (3 KB each), Strong consistency.
  - 3KB rounds to 4KB -> 1 RCU/item.
  - 10 items * 1 RCU = **10 RCUs**.

---

## 4. Object Storage: Amazon S3

### Key Concepts

- **Consistency:** Strong consistency for all GETs and PUTs (new object or overwrite).
- **Storage Classes:** Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Glacier (Instant, Flexible, Deep Archive).
- **Encryption:**
  - **SSE-S3:** AWS managed keys (convenient).
  - **SSE-KMS:** KMS keys (audit trail, rotation).
  - **SSE-C:** Client managed keys.

### Development Features

- **Presigned URLs:** Temp access to private objects (upload/download). **User security credentials** generate the URL.
- **Multipart Upload:** Required for files > 5 GB, recommended for > 100 MB.
- **CORS:** Must configure if web app (JS) accesses S3 bucket from different domain.
- **Event Notifications:** Trigger Lambda/SQS/SNS on object upload.

---

## 5. Application Integration (Messaging)

### SQS (Simple Queue Service)

- **Standard:** Unlimited throughput, at-least-once delivery (duplicates possible), best-effort ordering.
- **FIFO:** Exactly-once delivery, strict ordering. Suffix `.fifo`. Throughput limit (300/s without batching).
- **Visibility Timeout:** "Hides" message during processing. If app crashes, message reappears after timeout.
- **Long Polling:** Wait (up to 20s) for message. Saves money/CPU.

### SNS (Simple Notification Service)

- **Pub/Sub:** One message -> Multiple subscribers (Fan-out).
- **Subscribers:** Lambda, SQS, HTTP/S, Email, SMS.
- **Ordering:** Not guaranteed (Standard).

### Kinesis Data Streams

- **Real-time streaming:** Order guaranteed per **Shard**.
- **Retention:** 24h default (up to 365 days).
- **Consumer:** Custom app (KCL) or Lambda.
- **Use Case:** Clickstreams, IoT, logs.

### Step Functions

- **Orchestration:** Coordinate Lambda/services visually.
- **State Machine:** JSON-based (ASL).
- **Types:** Standard (long-running) vs Express (high volume, short < 5 min).

---

## 6. Development on Compute (EC2 & Containers)

### EC2 Development

- **User Data:** Bootstrap script (runs once as root).
- **Instance Roles:** **NEVER** store AWS keys (`UserAccessKey`, `SecretKey`) in code. Attach IAM Role to EC2.
- **MetaData:** `http://169.254.169.254/latest/meta-data/` to get instance IP, ID, or IAM credentials.

### Containers (ECS & ECR)

- **ECR:** Docker registry. Login via `aws ecr get-login-password`.
- **Task Definition:** Blueprint (Docker image, CPU, Memory, Env vars).
- **Fargate:** Serverless containers (no EC2 management).
- **Task Role:** IAM role for the *app* inside container (access S3, DynamoDB).
- **Execution Role:** IAM role for *ECS agent* (pull image from ECR, logs to CloudWatch).

---

## 7. Networking & Content Delivery

### CloudFront (CDN)

- **Origins:** S3, ALB, EC2, customized HTTP.
- **Cache Behavior:** Path-based routing (`/images/*` -> S3, `/api/*` -> ALB).
- **Security:**
  - **OAI/OAC (Origin Access Control):** Restrict S3 bucket to CloudFront only.
  - **Signed URLs:** Access control for individual files (paid content).
  - **Signed Cookies:** Access control for multiple files (streaming).

### Elastic Load Balancing (ALB)

- **Layer 7:** Path-based, Host-based routing.
- **Sticky Sessions:** Bind user to instance (cookie-based).
- **X-Forwarded-For:** Get client's real IP address.

---

## 8. CLI Essentials for Development

**DynamoDB**

```bash
# Query (Efficient)
aws dynamodb query --table-name Users --key-condition-expression "UserId = :u" ...

# Scan (Inefficient - Avoid in Prod)
aws dynamodb scan --table-name Users ...
```

**Lambda**

```bash
# Invoke
aws lambda invoke --function-name MyFunc out.json

# Update Code
aws lambda update-function-code --function-name MyFunc --zip-file fileb://code.zip
```

**S3**

```bash
# Presign URL (1 hour)
aws s3 presign s3://mybucket/file.txt --expires-in 3600
```
