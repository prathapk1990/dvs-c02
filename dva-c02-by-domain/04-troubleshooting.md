# Domain 4: Troubleshooting & Optimization (18%)

**Exam Weight:** ⭐⭐⭐ Medium (18%)

This domain covers monitoring, logging, tracing, and optimizing application performance. The key services are CloudWatch and X-Ray.

---

## 1. Amazon CloudWatch

### Metrics

- **Standard:** Sent every 5 minutes (default for EC2).
- **Detailed:** Sent every 1 minute (extra cost).
- **Retention:** 15 months (but data points aggregated over time).
- **Custom Metrics:** Standard res is 1 min; High res is **1 second** (`StorageResolution: 1`).

### Logs

- **Log Groups:** Container for logs (e.g., `/aws/lambda/my-func`).
- **Log Streams:** Instances within a group.
- **CloudWatch Logs Agent:** required on EC2 to send OS logs (Disk usage, Memory usage) to CloudWatch. Default metrics (CPU, Network) are hypervisor only.
- **Metric Filters:** Scan logs for patterns (e.g., "ERROR") -> Increment Metric (Count). Alarm can trigger on this metric.

### Alarms

- **States:** OK, ALARM, INSUFFICIENT_DATA.
- **Actions:**
  - **EC2:** Stop, Terminate, Reboot, Recover.
  - **Auto Scaling:** Trigger Scale Out/In.
  - **SNS:** Send notification.

### EventBridge (formerly CW Events)

- **Rules:** Match events (e.g., EC2 state change) or Schedule (Cron).
- **Targets:** Lambda, SQS, SNS, Kinesis, etc.
- **Schema Registry:** Discover event schemas.

---

## 2. AWS X-Ray

**Distributed Tracing** for microservices.

### Key Concepts

- **Trace:** End-to-end path of a request.
- **Segment:** Data from a single service (e.g., DynamoDB call).
- **Sub-segment:** Granular details inside a service.
- **Service Map:** Visual graph of connections and latencies.
- **Annotations:** Indexed key-values (Can search/filter by these: `user_id=123`).
- **Metadata:** Not indexed (Extra debug info).

### Enabling X-Ray

- **Lambda:** Check "Enable Active Tracing".
- **EC2/On-Prem:** Run the **X-Ray Daemon**.
- **SDK:** Application must use X-Ray SDK to capture calls.

> **Scenario:** "Users complain API is slow. Architecture uses API GW, Lambda, DynamoDB."
> **Solution:** Enable X-Ray. Look at the **Service Map** or **Trace timeline** to identify the bottleneck component.

---

## 3. AWS CloudTrail

**Auditing & Governance.** records "Who did what, where, and when?"

- **Management Events:** Control plane operations (e.g., `CreateBucket`, `RunInstances`). **Enabled by default.**
- **Data Events:** Data plane operations (e.g., S3 `GetObject`, Lambda `Invoke`, DynamoDB `PutItem`). **Disabled by default** (High volume/cost).
- **Insights:** Detects unusual API volume.

> **Exam Tip:**
>
> - Performance/Errors issues? -> **CloudWatch**.
> - Tracing/Latency issues? -> **X-Ray**.
> - "Who deleted my resource?" -> **CloudTrail**.

---

## 4. Common Troubleshooting Scenarios

### EC2 / SSH Issues

- **Connection Timeout:** Security Group issue (Check Inbound Rules).
- **Connection Refused:** Application not running/listening, or firewall on OS.
- **Permission Denied (publickey):** Wrong SSH key pair.

### Lambda Issues

- **Throttling (429):**
  - **ConcurrentExecutionsLimitExceeded:** Account limit or Reserved Concurrency limit reached.
  - **Strategy:** Exponential backoff in client/source. Request quota increase.
- **Permissions:**
  - "Access Denied" usually means Execution Role is missing policy (e.g., `dynamodb:PutItem`).

### API Gateway Issues

- **504 Gateway Timeout:** Integration (Lambda/HTTP) took longer than **29 seconds** (Hard limit).
- **502 Bad Gateway:** Backend returned invalid response (e.g., malformed JSON).
- **429 Too Many Requests:** Usage Plan quota exceeded or throttling limits hit.

### DynamoDB Issues

- **ProvisionedThroughputExceededException:**
  - Request rate > Read/Write Capacity Units.
  - **Hot Partition:** Accessing one Partition Key too frequently.
  - **Solution:** Exponential backoff, increase capacity, improve schema (sharding).

---

## 5. Optimization & Caching

### Caching Strategies (Memorize)

- **CloudFront:** Cache static assets at edge (global).
- **API Gateway Cache:** Cache API responses (regional).
- **ElastiCache (Redis/Memcached):** Cache DB queries, Sessions (sub-millisecond).
- **DAX:** Write-through cache for DynamoDB (microseconds).

### S3 Performance

- **Prefix Naming:** (Old rule) Randomize prefixes for high TPS. (Current) S3 scales automatically (3,500 PUT/5,500 GET per prefix).
- **Multipart Upload:** Parallelize uploads for speed.
- **Byte-Range Fetch:** Parallelize downloads (Get specific byte ranges).
