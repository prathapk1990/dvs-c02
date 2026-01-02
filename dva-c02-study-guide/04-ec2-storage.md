# EC2 Storage & Scaling

**Exam Weight:** ⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- EBS volume types and selection
- EBS snapshots and AMIs
- Instance Store vs EBS vs EFS
- EBS Multi-Attach

---

## EBS (Elastic Block Store)

### What is EBS?

- **Virtual disk drives** that attach to EC2 instances
- Data **persists** even after instance termination (configurable)
- **Network-based** storage (slight latency vs instance store)
- **Locked to a single AZ** (can't attach across AZs)

### EBS Characteristics

| Feature | Details |
|---------|---------|
| **Attachment** | One instance at a time (except io2 Multi-Attach) |
| **Persistence** | Data persists after instance stop/terminate |
| **Resizing** | Can resize while running (gp3) |
| **Billing** | Pay for provisioned capacity, not used |

---

## EBS Volume Types

### Quick Selection Guide

```text
Choose EBS Volume Type:
│
├─ Need boot volume? ──► SSD only (gp3, gp2, io1, io2)
│
├─ High IOPS (database)? ──► io1/io2 (up to 256K IOPS)
│
├─ General workload? ──► gp3 (best cost/performance)
│
├─ Big data/throughput? ──► st1 (500 MB/s, HDD)
│
└─ Cold archive? ──► sc1 (cheapest)
```

### Volume Type Comparison

| Type | Family | Max IOPS | Max Throughput | Use Case |
|------|--------|----------|----------------|----------|
| **gp3** | SSD | 16,000 | 1,000 MB/s | **Most workloads** |
| **gp2** | SSD | 16,000 | 250 MB/s | Legacy general purpose |
| **io1** | SSD | 64,000 | 1,000 MB/s | Production databases |
| **io2** | SSD | 256,000 | 4,000 MB/s | Mission-critical |
| **st1** | HDD | 500 | 500 MB/s | Big data, logs |
| **sc1** | HDD | 250 | 250 MB/s | Archive (cheapest) |

### GP3 vs GP2

| Feature | GP3 | GP2 |
|---------|-----|-----|
| **IOPS** | Independent (3,000 baseline) | Tied to size (3 IOPS/GiB) |
| **Throughput** | Independent (125 MB/s baseline) | Fixed |
| **Cost** | 20% cheaper | Higher |
| **Recommendation** | **Use this** | Legacy |

> **Exam Tip:** GP3 is the new default. IOPS and throughput are independently configurable.

### IO1/IO2 for Databases

- **io1**: Up to 64,000 IOPS, 50 IOPS per GiB ratio
- **io2**: Up to 256,000 IOPS, sub-millisecond latency
- **Use when**: Sustained high IOPS, production databases

> **Exam Tip:** io2 supports **Multi-Attach** (up to 16 instances in same AZ).

---

## EBS Snapshots

### What Are Snapshots?

- **Point-in-time backup** of EBS volume
- Stored in **S3** (managed by AWS)
- **Incremental**: Only changed blocks are copied
- Can copy **across AZs and regions**

### Snapshot Features

| Feature | Description | Cost |
|---------|-------------|------|
| **Archive** | Move to archive tier | 75% cheaper, 24-72hr restore |
| **Recycle Bin** | Retain deleted snapshots | 1 day to 1 year retention |
| **Fast Snapshot Restore** | No latency on first use | Extra cost |

### CLI Examples

```bash
# Create snapshot
aws ec2 create-snapshot \
  --volume-id vol-1234567890abcdef0 \
  --description "My backup"

# Copy snapshot to another region
aws ec2 copy-snapshot \
  --source-region us-east-1 \
  --source-snapshot-id snap-1234567890abcdef0 \
  --destination-region eu-west-1

# Create volume from snapshot
aws ec2 create-volume \
  --snapshot-id snap-1234567890abcdef0 \
  --availability-zone us-east-1a \
  --volume-type gp3
```

---

## EBS Multi-Attach

### What Is It?

- Attach **same EBS volume to up to 16 EC2 instances**
- Only for **io1/io2** volume types
- Instances must be in **same AZ**
- Application must handle concurrent writes

### Use Cases

- Clustered applications (Teradata)
- High-availability architectures
- Requires **cluster-aware file system**

---

## Delete on Termination

### Default Behavior

| Volume Type | On Instance Termination |
|-------------|-------------------------|
| **Root volume** | **Deleted** |
| **Additional volumes** | **Retained** |

> **Exam Tip:** To preserve root volume data, either disable "Delete on Termination" or create a snapshot before terminating.

---

## AMI (Amazon Machine Image)

### What Is an AMI?

- **Template** for EC2 instances
- Includes: OS, software, configuration
- **Region-specific** (can copy across regions)

### AMI Sources

| Source | Description |
|--------|-------------|
| **AWS-provided** | Official Amazon Linux, Ubuntu, etc. |
| **Community** | Third-party public AMIs |
| **Marketplace** | Commercial software (paid) |
| **Custom** | Created from your instances |

### Creating Custom AMI

```text
1. Launch EC2 instance
2. Configure (install software, etc.)
3. Stop instance (for data consistency)
4. Create AMI → Generates EBS snapshots
5. Launch new instances from AMI
```

```bash
# Create AMI from instance
aws ec2 create-image \
  --instance-id i-1234567890abcdef0 \
  --name "My-Custom-AMI" \
  --description "Web server with Node.js"
```

---

## Instance Store

### What Is It?

- **Physical disk** attached to EC2 host machine
- **Ultra-high performance** (faster than EBS)
- **Ephemeral**: Data lost on stop/terminate/failure

### Instance Store vs EBS

| Feature | Instance Store | EBS |
|---------|---------------|-----|
| **Performance** | Highest (local disk) | High (network) |
| **Persistence** | **Lost on stop** | Persists |
| **Backup** | Manual (your responsibility) | Snapshots |
| **Use Case** | Cache, temp files, buffers | Databases, boot volumes |

> **Exam Tip:** Instance store = highest performance but data is ephemeral. Use for caches, not persistent data.

---

## EFS (Elastic File System)

### What Is EFS?

- **Managed NFS** (Network File System)
- **Multiple instances** can mount simultaneously
- **Multi-AZ** by default (highly available)
- **Auto-scales**, pay per GB used
- **Linux only**

### EFS vs EBS

| Feature | EFS | EBS |
|---------|-----|-----|
| **Attachment** | Many instances | One instance |
| **AZ Scope** | Multi-AZ | Single AZ |
| **Scaling** | Automatic | Manual provisioning |
| **OS Support** | Linux only | All |
| **Use Case** | Shared files, CMS | Databases, boot volumes |

### EFS Performance Modes

| Mode | Use Case |
|------|----------|
| **General Purpose** | Latency-sensitive (web, CMS) |
| **Max I/O** | High throughput (big data) |

### EFS Storage Classes

| Class | Cost | Use Case |
|-------|------|----------|
| **Standard** | Highest | Frequently accessed |
| **IA (Infrequent Access)** | 47% cheaper | Occasional access |
| **Archive** | 75% cheaper | Rarely accessed |

> **Exam Tip:** Use lifecycle policies to auto-move files to IA/Archive.

---

## Storage Decision Flowchart

```text
Need shared access across instances?
├── Yes ──► EFS (Linux) or FSx (Windows)
└── No
    │
    Need highest performance?
    ├── Yes, ephemeral OK ──► Instance Store
    └── Need persistence ──► EBS
        │
        Database workload?
        ├── Yes ──► io1/io2
        └── No ──► gp3
```

---

## Exam Tips

> **Question Pattern:** "Application needs shared storage across multiple EC2 instances in different AZs."
> **Answer:** Use EFS (Elastic File System).

> **Question Pattern:** "Database needs consistent 50,000 IOPS."
> **Answer:** Use io1 or io2 (Provisioned IOPS SSD).

> **Question Pattern:** "Need lowest cost storage for archives accessed monthly."
> **Answer:** EBS sc1 (Cold HDD) or S3 Glacier for objects.

---

[← Back to Index](./README.md) | [Previous: EC2](./03-ec2.md) | [Next: Load Balancing →](./05-load-balancing.md)
