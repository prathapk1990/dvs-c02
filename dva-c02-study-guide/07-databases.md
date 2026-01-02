# Databases - RDS, Aurora, ElastiCache

**Exam Weight:** ⭐⭐⭐ High | **Domain:** Development with AWS Services

---

## Key Concepts

- RDS vs Aurora comparison
- Read Replicas vs Multi-AZ
- RDS Proxy for Lambda
- ElastiCache (Redis vs Memcached)
- Caching patterns

---

## RDS (Relational Database Service)

### What is RDS?

AWS-managed SQL databases:

- **MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, IBM DB2**
- AWS handles: backups, patching, failover, monitoring
- You handle: schema, queries, optimization

### RDS vs Self-Managed

| Aspect | RDS | EC2 |
|--------|-----|-----|
| Patching | Automatic | Your job |
| Backups | Automatic | Your job |
| High Availability | Built-in Multi-AZ | You design |
| SSH Access | **No** | Yes |

---

## Read Replicas vs Multi-AZ

### Quick Comparison

| Feature | Read Replicas | Multi-AZ |
|---------|---------------|----------|
| **Purpose** | Scale reads | Disaster recovery |
| **Replication** | Async (eventual) | Sync (consistent) |
| **Count** | Up to 15 | 1 standby |
| **Use for reads** | Yes | No (idle) |
| **Auto-failover** | No (manual promote) | Yes (<1 min) |
| **Cross-region** | Yes | No |

### Read Replicas

```text
           ┌─────────────────┐
Writes ───►│  Primary DB     │
           └────────┬────────┘
                    │ Async replication
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
┌─────────┐   ┌─────────┐   ┌─────────┐
│Replica 1│   │Replica 2│   │Replica 3│
└─────────┘   └─────────┘   └─────────┘
     ▲              ▲              ▲
     └──────────────┴──────────────┘
              Read traffic
```

**Use Cases:**

- Analytics/reporting queries
- Regional read distribution
- Disaster recovery (promote to standalone)

### Multi-AZ

```text
           ┌─────────────────┐
Writes ───►│  Primary (AZ-a) │
           └────────┬────────┘
                    │ Sync replication
                    ▼
           ┌─────────────────┐
           │ Standby (AZ-b)  │ ◄── Idle (failover only)
           └─────────────────┘
```

**Zero Downtime Upgrade:**

1. Failover to standby
2. Upgrade primary
3. Failover back
4. Upgrade standby

---

## RDS Proxy

### Problem

Lambda creates new DB connection per invocation → **connection pool exhausted**

### Solution

```text
Lambda ──► RDS Proxy ──► Database
(many)     (pooling)     (few connections)
```

**Benefits:**

- Reduced failover time (66% faster)
- Connection pooling
- Serverless, auto-scaling
- VPC only (private)

> **Exam Tip:** Use RDS Proxy when Lambda connects to RDS/Aurora.

---

## Aurora

### What is Aurora?

- AWS proprietary (MySQL/PostgreSQL compatible)
- **5x faster** than MySQL, **3x faster** than PostgreSQL
- Auto-scaling storage (10 GB → 256 TB)

### Aurora High Availability

```text
        ┌──────────────────────────────────────┐
        │           AURORA CLUSTER             │
        │                                      │
        │   AZ-a      AZ-b      AZ-c          │
        │   ┌──┐      ┌──┐      ┌──┐          │
        │   │D1│      │D2│      │D3│  Data    │
        │   │D4│      │D5│      │D6│  Copies  │
        │   └──┘      └──┘      └──┘          │
        └──────────────────────────────────────┘
```

- **6 copies** across 3 AZs
- 4/6 needed for writes, 3/6 for reads
- Auto-failover in **<30 seconds**
- Self-healing storage

### Aurora Serverless

- No capacity planning
- Auto-scales on demand
- Pay per second
- Great for: unpredictable workloads, dev/test

### RDS vs Aurora

| Feature | RDS | Aurora |
|---------|-----|--------|
| Performance | Standard | 5x faster |
| Storage | Fixed | Auto-scaling |
| Failover | ~30 sec | <30 sec |
| Serverless | No | Yes |
| Cost | Lower | +20% |

---

## ElastiCache

### Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Rich (lists, sets, sorted sets) | Simple key-value |
| Persistence | Yes | No |
| Replication | Multi-AZ | No |
| Pub/Sub | Yes | No |
| Use case | Sessions, leaderboards | Pure caching |

### Caching Patterns

**Lazy Loading (Cache-Aside):**

```text
1. Check cache
2. Miss → Query DB → Store in cache
3. Return data
```

✅ Only caches what's accessed
❌ Cache miss penalty (3 round trips)

**Write-Through:**

```text
1. Write to DB
2. Write to cache
3. Return
```

✅ Data never stale
❌ Write penalty (2 writes)

### TTL Strategy

| Data Type | TTL | Example |
|-----------|-----|---------|
| Volatile | 60 seconds | User preferences |
| Semi-stable | 1 hour | User profile |
| Static | 24 hours | Product catalog |

---

## CLI Examples

```bash
# Create RDS instance
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --master-username admin \
  --master-user-password MyPass123 \
  --allocated-storage 20

# Create read replica
aws rds create-db-instance-read-replica \
  --db-instance-identifier mydb-replica \
  --source-db-instance-identifier mydb

# Create ElastiCache Redis cluster
aws elasticache create-cache-cluster \
  --cache-cluster-id my-redis \
  --engine redis \
  --cache-node-type cache.t3.micro \
  --num-cache-nodes 1
```

---

## Exam Tips

> **Question Pattern:** "Lambda functions exhaust database connections."
> **Answer:** Use RDS Proxy for connection pooling.

> **Question Pattern:** "Need to scale read traffic for reporting."
> **Answer:** Create Read Replicas.

> **Question Pattern:** "Need automatic failover for database."
> **Answer:** Enable Multi-AZ deployment.

---

[← Back to Index](./README.md) | [Previous: Auto Scaling](./06-auto-scaling.md) | [Next: Route 53 →](./08-route53.md)
