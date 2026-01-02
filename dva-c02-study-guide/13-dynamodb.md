# Amazon DynamoDB - NoSQL Database

**Exam Weight:** ⭐⭐⭐⭐⭐ Highest | **Domain:** Development with AWS Services (32%)

---

## Key Concepts

- Partition Key and Sort Key
- Capacity modes (Provisioned vs On-Demand)
- RCU/WCU calculations
- GSI vs LSI
- DynamoDB Streams
- Query vs Scan

---

## DynamoDB Basics

- **NoSQL** key-value and document database
- **Millisecond latency** at any scale
- **Fully managed**, serverless
- **Auto-scales** with on-demand mode

---

## Primary Key Design

### Partition Key Only

```text
Table: Users
┌─────────────┬─────────┬───────────┐
│ UserId (PK) │ Name    │ Email     │
├─────────────┼─────────┼───────────┤
│ user-001    │ Alice   │ alice@... │
│ user-002    │ Bob     │ bob@...   │
└─────────────┴─────────┴───────────┘
```

### Partition Key + Sort Key

```text
Table: Orders
┌──────────────┬─────────────────┬────────┐
│ CustomerId   │ OrderDate (SK)  │ Amount │
├──────────────┼─────────────────┼────────┤
│ cust-001     │ 2024-01-15      │ $100   │
│ cust-001     │ 2024-01-20      │ $200   │
│ cust-002     │ 2024-01-18      │ $150   │
└──────────────┴─────────────────┴────────┘
```

> **Exam Tip:** Always include Partition Key in queries. Sort Key enables range queries.

---

## Capacity Modes

### Provisioned vs On-Demand

| Feature | Provisioned | On-Demand |
|---------|-------------|-----------|
| **Planning** | Specify RCU/WCU | Automatic |
| **Scaling** | Auto-scale option | Instant |
| **Cost** | Lower at scale | Per request |
| **Use Case** | Predictable traffic | Spiky/unpredictable |

### RCU/WCU Calculations (KNOW THIS!)

**Read Capacity Unit (RCU):**

- 1 RCU = 1 strongly consistent read/sec for 4 KB
- 1 RCU = 2 eventually consistent reads/sec for 4 KB

**Write Capacity Unit (WCU):**

- 1 WCU = 1 write/sec for 1 KB

**Example Calculation:**

```text
10 items/sec × 6 KB each, strongly consistent

Reads: 6 KB ÷ 4 KB = 2 RCUs per item (round up)
Total: 10 × 2 = 20 RCUs needed
```

---

## Consistency Models

| Type | Latency | Accuracy | Cost |
|------|---------|----------|------|
| **Eventually Consistent** | Fast | May be stale | 1 RCU |
| **Strongly Consistent** | Slower | Always current | 2 RCU |

---

## Indexes

### GSI vs LSI

| Feature | GSI | LSI |
|---------|-----|-----|
| **Partition Key** | Different | Same |
| **Creation** | Anytime | At table creation |
| **Consistency** | Eventually only | Strong available |
| **Throughput** | Separate RCU/WCU | Shares with table |

### When to Use

```text
Need to query by different attribute?
├── Yes ──► GSI (Global Secondary Index)
└── No
    │
    Need different sort order?
    ├── Yes ──► LSI (Local Secondary Index)
    └── No ──► Primary key is sufficient
```

---

## DynamoDB Streams

Capture changes to items:

```text
Table Change ──► Stream ──► Lambda ──► Process
                  │
                  └── 24-hour retention
```

**Event Types:**

- INSERT, UPDATE, REMOVE

**Use Cases:**

- Trigger Lambda on changes
- Cross-region replication
- Real-time analytics

---

## Query vs Scan

| Operation | Efficiency | Use Case |
|-----------|------------|----------|
| **Query** | Fast (uses index) | Specific partition key |
| **Scan** | Slow (full table) | **Avoid!** |

```python
# Query (efficient)
response = table.query(
    KeyConditionExpression=Key('UserId').eq('user-001')
)

# Scan (inefficient - avoid!)
response = table.scan()
```

---

## DynamoDB Accelerator (DAX)

In-memory cache for DynamoDB:

```text
App ──► DAX Cluster ──► DynamoDB
        (microseconds)  (milliseconds)
```

- Microsecond latency
- No code changes (same API)
- Use for: read-heavy workloads

---

## Transactions

- **ACID transactions** across items
- Up to **25 items** per transaction
- 2x WCU/RCU cost

```python
# Transactional write
client.transact_write_items(
    TransactItems=[
        {'Put': {'TableName': 'Orders', 'Item': {...}}},
        {'Update': {'TableName': 'Inventory', 'Key': {...}}}
    ]
)
```

---

## CLI Examples

```bash
# Create table
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions \
    AttributeName=UserId,AttributeType=S \
  --key-schema \
    AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Put item
aws dynamodb put-item \
  --table-name Users \
  --item '{"UserId": {"S": "user-001"}, "Name": {"S": "Alice"}}'

# Query
aws dynamodb query \
  --table-name Users \
  --key-condition-expression "UserId = :id" \
  --expression-attribute-values '{":id": {"S": "user-001"}}'
```

---

## Exam Tips

> **Question:** "Application needs sub-millisecond reads"
> **Answer:** Use DynamoDB with DAX caching.

> **Question:** "How to query by a non-key attribute?"
> **Answer:** Create a Global Secondary Index (GSI).

> **Question:** "Writes are being throttled"
> **Answer:** Increase WCU or switch to On-Demand mode.

---

[← Back to Index](./README.md) | [Previous: Lambda](./12-lambda.md) | [Next: API Gateway →](./14-api-gateway.md)
