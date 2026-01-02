# AWS Identity & Access Management (IAM)

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Security (26%)

---

## Key Concepts

- Users, Groups, Roles - the IAM trinity
- Policies (JSON structure, evaluation logic)
- Roles for AWS services (EC2, Lambda)
- MFA and access keys
- Least privilege principle

---

## IAM Fundamentals

### What is IAM?

- AWS's **centralized authentication and authorization** service
- **Global service** - works across all regions
- Foundation of AWS security
- **Everything in AWS requires permissions**

### Root Account vs IAM Users

| Account Type | Description | Best Practice |
|--------------|-------------|---------------|
| **Root Account** | Created with AWS account, has FULL access | Never use for daily work, enable MFA |
| **IAM Users** | Created by admins, explicit permissions only | Use for all regular work |

> **Exam Tip:** If a question mentions "root account", the answer usually involves limiting its use or enabling MFA.

---

## The IAM Trinity: Users, Groups, Roles

### Users

- Represent **people or applications**
- Can have permissions directly or through groups
- Have **passwords** for console access
- Have **access keys** for CLI/SDK access

### Groups

- **Logical containers for users only** (no nested groups!)
- Simplifies permission management
- Assign permissions once → all members inherit
- Examples: `Developers`, `Operations`, `Admins`

```text
Group: Developers
├── User: alice
├── User: bob
└── User: charlie
    └── All inherit S3ReadOnly, LambdaFullAccess policies
```

### Roles

- **NOT for people** - for AWS services and cross-account access
- EC2, Lambda, ECS tasks use roles
- Can be **assumed temporarily** by users, applications, or services
- Provides **temporary credentials** (auto-rotated by AWS)

> **Exam Tip:** When an EC2 instance needs to access S3 or DynamoDB, use an **IAM Role**, never embed access keys!

---

## IAM Policies - Deep Dive

### Policy Structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowS3ReadWrite",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "IpAddress": {
          "aws:SourceIp": "10.0.0.0/8"
        }
      }
    }
  ]
}
```

### Policy Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Version** | Always `"2012-10-17"` | Required |
| **Sid** | Statement ID (optional) | `"AllowS3Read"` |
| **Effect** | `"Allow"` or `"Deny"` | Required |
| **Action** | What actions are covered | `"s3:GetObject"`, `"s3:*"` |
| **Resource** | Which resources (ARN) | `"arn:aws:s3:::bucket/*"` |
| **Condition** | When policy applies | IP range, time, MFA present |

### Policy Evaluation Logic

```text
1. Default: DENY (implicit)
2. Evaluate all applicable policies
3. If ANY explicit DENY exists → DENY
4. If explicit ALLOW exists (and no DENY) → ALLOW
5. Otherwise → DENY (implicit)

Rule: Explicit DENY always wins!
```

### Common Policy Patterns

**Allow specific S3 bucket access:**

```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::my-app-bucket/*"
}
```

**Allow Lambda to write to CloudWatch Logs:**

```json
{
  "Effect": "Allow",
  "Action": [
    "logs:CreateLogGroup",
    "logs:CreateLogStream",
    "logs:PutLogEvents"
  ],
  "Resource": "arn:aws:logs:*:*:*"
}
```

**Deny access except from specific IP:**

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "NotIpAddress": {
      "aws:SourceIp": "203.0.113.0/24"
    }
  }
}
```

---

## Inline vs Managed Policies

| Aspect | Inline Policies | Managed Policies |
|--------|----------------|------------------|
| **Scope** | One-to-one (embedded in user/role) | Reusable across many |
| **Lifecycle** | Deleted with user/role | Standalone, persists |
| **Versioning** | No | Yes, can rollback |
| **Best Practice** | Use sparingly | **Preferred approach** |

### Types of Managed Policies

1. **AWS Managed**: Pre-built by AWS (e.g., `AmazonS3ReadOnlyAccess`)
2. **Customer Managed**: Created by you, reusable in your account

---

## Multi-Factor Authentication (MFA)

### Why MFA?

- Password (something you know) + Device (something you have)
- Account protected even if password compromised

### MFA Device Options

| Type | Examples | Cost |
|------|----------|------|
| **Virtual MFA** | Google Authenticator, Authy | Free |
| **U2F Security Key** | YubiKey | ~$50 |
| **Hardware Key Fob** | Gemalto, SurePassID | ~$30 |

> **Exam Tip:** MFA should be enabled on **Root account** and all **privileged users**.

---

## Access Keys for Programmatic Access

### What Are Access Keys?

- Used for **CLI, SDK, and API** access (not console)
- Pair: **Access Key ID** (visible) + **Secret Access Key** (shown once)

### Security Best Practices

1. **Never commit to Git** - use `.gitignore`, environment variables
2. **Rotate regularly** - every 90 days recommended
3. **Use roles instead** on EC2/Lambda
4. **Delete unused keys** - check with Credentials Report

---

## IAM Roles for AWS Services

### How Roles Work

```text
1. Create IAM Role with permission policy
2. Attach role to AWS service (EC2, Lambda, etc.)
3. Service automatically gets temporary credentials
4. Credentials auto-rotate (no management needed)
```

### Trust Policy Example (for EC2)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### Common Service Roles

| Service | Role Purpose | Example Permissions |
|---------|--------------|---------------------|
| EC2 | Access S3, DynamoDB | `AmazonS3ReadOnlyAccess` |
| Lambda | Write logs, access other services | `AWSLambdaBasicExecutionRole` |
| ECS Task | Access secrets, S3 | Custom policy |

---

## IAM Security Tools

### IAM Credentials Report

- **Account-level** audit of all users
- Shows: creation date, password age, MFA status, access key age
- Download as CSV
- Run **quarterly** for security audits

### IAM Access Advisor

- **User-level** view
- Shows services user has permissions for and when **last accessed**
- Identify and **remove unused permissions**
- Helps implement **least privilege**

---

## CLI Examples

### User and Group Management

```bash
# Create user
aws iam create-user --user-name developer1

# Create group
aws iam create-group --group-name Developers

# Add user to group
aws iam add-user-to-group --user-name developer1 --group-name Developers

# Attach managed policy to group
aws iam attach-group-policy \
  --group-name Developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

### Role Management

```bash
# Create role (requires trust policy file)
aws iam create-role \
  --role-name MyLambdaRole \
  --assume-role-policy-document file://trust-policy.json

# Attach policy to role
aws iam attach-role-policy \
  --role-name MyLambdaRole \
  --policy-arn arn:aws:iam::aws:policy/AWSLambdaBasicExecutionRole
```

### Security Checks

```bash
# Generate credentials report
aws iam generate-credential-report

# Get credentials report
aws iam get-credential-report --output text --query Content | base64 -d

# List access keys for user
aws iam list-access-keys --user-name developer1
```

---

## Exam Tips

> **Question Pattern:** "Lambda function needs to read from DynamoDB. How to configure?"
> **Answer:** Create IAM role with DynamoDB read permissions, attach to Lambda function.

> **Question Pattern:** "How to audit unused permissions?"
> **Answer:** Use IAM Access Advisor to see last accessed times.

> **Question Pattern:** "Developer accidentally committed access keys to GitHub. What to do?"
> **Answer:** Immediately deactivate/delete the keys, create new ones, check CloudTrail for unauthorized access.

---

## Best Practices Summary

1. **Never use root account** for daily work
2. **Enable MFA** on root and all privileged users
3. **Use groups** to manage permissions
4. **Apply least privilege** - start restrictive, expand as needed
5. **Use roles** for AWS services (never embed credentials)
6. **Rotate access keys** every 90 days
7. **Audit regularly** with Credentials Report and Access Advisor

---

[← Back to Index](./README.md) | [Previous: AWS Fundamentals](./01-aws-fundamentals.md) | [Next: EC2 →](./03-ec2.md)
