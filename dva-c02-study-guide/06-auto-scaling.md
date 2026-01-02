# Auto Scaling Groups (ASG)

**Exam Weight:** ⭐⭐ Medium | **Domain:** Development with AWS Services

---

## Key Concepts

- Launch Templates
- Scaling policies (Target Tracking, Step, Scheduled, Predictive)
- Cooldown periods
- Instance Refresh

---

## What is Auto Scaling?

- **Automatically add** instances when load increases
- **Automatically remove** instances when load decreases
- **Maintain minimum** capacity for availability
- **Free service** (pay only for EC2 instances)

---

## ASG Configuration

### Launch Template

Blueprint for new instances:

| Setting | Description |
|---------|-------------|
| **AMI** | Base image to use |
| **Instance Type** | Size (t3.micro, m5.large) |
| **Key Pair** | SSH access |
| **Security Groups** | Firewall rules |
| **IAM Role** | Permissions for instances |
| **User Data** | Bootstrap script |
| **EBS Volumes** | Storage configuration |

### Capacity Settings

```text
┌─────────────────────────────────────────────────────────┐
│                                                         │
│  Min=2      Desired=4         Max=10                   │
│   │            │                │                       │
│   ▼            ▼                ▼                       │
│   ├────────────┼────────────────┤                       │
│   2   3   4   5   6   7   8   9   10                   │
│   └──── Scale Down ──── Scale Up ────┘                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

| Setting | Purpose | Example |
|---------|---------|---------|
| **Minimum** | Floor, never go below | 2 (high availability) |
| **Desired** | Target to maintain | 4 (normal load) |
| **Maximum** | Ceiling, never exceed | 10 (cost control) |

---

## Scaling Policies

### Policy Comparison

| Policy Type | Best For | Complexity |
|-------------|----------|------------|
| **Target Tracking** | Most use cases | Low |
| **Step Scaling** | Granular control | Medium |
| **Scheduled** | Predictable patterns | Low |
| **Predictive** | Recurring patterns | Low (ML-driven) |

### Target Tracking (Recommended)

Specify a target, AWS handles the rest:

```text
"Keep average CPU at 70%"
  │
  ├── CPU > 70% ──► Add instances
  └── CPU < 70% ──► Remove instances
```

**Common Targets:**

- `CPUUtilization` - 70%
- `RequestCountPerTarget` - 1000 requests
- `ALBRequestCountPerTarget` - 500 requests

### Step Scaling

Define specific steps:

```text
CPU > 80%   ──► Add 3 instances
CPU > 70%   ──► Add 2 instances  
CPU > 60%   ──► Add 1 instance
CPU < 40%   ──► Remove 1 instance
CPU < 30%   ──► Remove 2 instances
```

### Scheduled Scaling

Based on known patterns:

```text
Mon-Fri 9 AM  ──► Desired = 10
Mon-Fri 6 PM  ──► Desired = 2
Sat-Sun       ──► Desired = 2
```

### Predictive Scaling

- Uses **machine learning** to forecast load
- Analyzes **historical patterns**
- Schedules scaling **ahead of time**
- Great for recurring patterns (daily, weekly)

---

## Good Metrics to Scale On

| Metric | Use Case | Target Example |
|--------|----------|----------------|
| **CPUUtilization** | General compute | 70% |
| **RequestCountPerTarget** | Web servers | 1000 req/target |
| **NetworkIn/Out** | Network-bound apps | 10 GB |
| **Custom Metrics** | App-specific (queue depth, etc.) | Varies |

> **Exam Tip:** For web applications, `RequestCountPerTarget` is often better than CPU for even distribution.

---

## Scaling Cooldown

### What Is It?

Waiting period after scaling before evaluating again.

| Setting | Default | Purpose |
|---------|---------|---------|
| **Cooldown** | 300 seconds | Prevent thrashing |
| **Warmup** | 300 seconds | Time for instance to be ready |

### Optimization Tips

1. Use **fast-starting AMIs** (pre-installed software)
2. Use **shorter cooldowns** with good health checks
3. Prefer **target tracking** which handles cooldown automatically

---

## Lifecycle Hooks

Execute custom actions during scaling:

```text
Pending ──► Pending:Wait ──► (hook) ──► InService
                              │
                              └── Run scripts, notify SQS/SNS

Terminating ──► Terminating:Wait ──► (hook) ──► Terminated
                                      │
                                      └── Drain connections, backup
```

**Use Cases:**

- Install extra software before launch
- Backup data before termination
- Send notifications

---

## Instance Refresh

### Purpose

Update all instances to new Launch Template without downtime.

### Configuration

| Setting | Description | Example |
|---------|-------------|---------|
| **Min Healthy %** | Instances to keep healthy | 60% |
| **Instance Warmup** | Time before counting as healthy | 300s |

### Flow

```text
1. Update Launch Template (new AMI)
2. Start Instance Refresh
3. ASG terminates batch of old instances
4. ASG launches new instances with new template
5. Wait for warmup
6. Repeat until all replaced
```

---

## CLI Examples

### Create Auto Scaling Group

```bash
# Create ASG
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name my-asg \
  --launch-template LaunchTemplateId=lt-1234567890abcdef0 \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 4 \
  --vpc-zone-identifier "subnet-123,subnet-456" \
  --target-group-arns "arn:aws:elasticloadbalancing:..."
```

### Create Target Tracking Policy

```bash
# Target tracking policy for 70% CPU
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-asg \
  --policy-name cpu-target-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    }
  }'
```

### Start Instance Refresh

```bash
# Refresh instances with new launch template
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name my-asg \
  --preferences '{
    "MinHealthyPercentage": 60,
    "InstanceWarmup": 300
  }'
```

---

## Exam Tips

> **Question Pattern:** "Web application needs to handle traffic spikes automatically."
> **Answer:** Use Auto Scaling Group with target tracking policy on CPU or request count.

> **Question Pattern:** "How to update AMI for all instances in ASG without downtime?"
> **Answer:** Update Launch Template, then start Instance Refresh.

> **Question Pattern:** "E-commerce site needs more capacity before Black Friday."
> **Answer:** Use Scheduled Scaling to increase capacity before the event.

---

[← Back to Index](./README.md) | [Previous: Load Balancing](./05-load-balancing.md) | [Next: Databases →](./07-databases.md)
