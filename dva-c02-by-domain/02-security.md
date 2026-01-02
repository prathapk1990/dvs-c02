# Domain 2: Security (26%)

**Exam Weight:** ⭐⭐⭐⭐ High (26%)

Security is "job zero" at AWS. For the Developer exam, focus deeply on IAM (Roles, Policies), Authentication/Authorization (Cognito), and Encryption (KMS).

---

## 1. Identity and Access Management (IAM)

### Key Components

- **Users:** Permanent credentials (password/access keys). Avoid using for applications.
- **Groups:** Collections of users.
- **Roles:** Temporary credentials. **The most important concept.** Use for:
  - EC2 Instances / Lambda Functions.
  - Cross-Account Access.
  - Web Identity Federation (Cognito/Google/Facebook).
- **Policies:** JSON documents defining permissions.

### Authorization Model

- **Explicit Deny:** Overrides EVERYTHING.
- **Explicit Allow:** Required for access.
- **Implicit Deny:** Default state (if no Allow, then Deny).

### Policy Evaluation Logic

1. Check for **Explicit Deny**. If found -> **DENY**.
2. Check for **Explicit Allow**. If found -> **ALLOW**.
3. Else -> **Implicit Deny**.

### Policy Structure (Exam Frequent)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
         "IpAddress": {"aws:SourceIp": "192.0.2.0/24"}
      }
    }
  ]
}
```

> **Exam Tip:** Look at the `Principal` field. Resource-based policies (Bucket Policy) have it; Identity-based policies (User/Role) do not.

### IAM Best Practices

1. **Least Privilege:** Grant ONLY what is needed (`s3:*` is bad).
2. **Roles for Compute:** Never hardcode keys. Assign roles to EC2, ECS Tasks, Lambda.
3. **MFA:** Enforce MFA for sensitive operations (API: `GetSessionToken`).

---

## 2. Amazon Cognito

**Authentication (Who you are) + Authorization (What you can do)** for web/mobile apps.

### User Pools (Authentication - IDP)

- **Database of Users:** Handles sign-up, sign-in, password reset.
- **Features:** MFA, Social Sign-in (Google/FB), Hosted UI.
- **Output:** JWT (JSON Web Tokens) - ID Token, Access Token, Refresh Token.
- **Use Case:** authenticate users for your app.

### Identity Pools (Authorization - Federation)

- **Grants AWS Credentials:** Exchanges a token (from User Pool or Social) for **temporary AWS credentials**.
- **Mechanism:** Assumes an IAM Role mapped to the user.
- **Output:** Temporary AWS Access Key, Secret Key, Session Token.
- **Use Case:** Allow a mobile app to write directly to DynamoDB or upload to S3.

> **Scenario:** "Website needs to allow users to sign in with Google and then upload a profile photo to S3."
> **Solution:** **Cognito User Pool** (or Google) for auth -> **Cognito Identity Pool** to exchange token for AWS credentials -> Upload to S3.

---

## 3. Key Management Service (KMS)

### Concepts

- **Regional:** Keys never leave the region.
- **CMK (Customer Master Key):**
  - **AES-256** symmetric encryption.
  - **Envelope Encryption:** KMS encrypts the *Data Key*; the Data Key encrypts the *File*.
  - **Limits:** `GenerateDataKey` and `Decrypt` share the quota (e.g., 5500/sec). Throttling can happen here.

### Key Types

1. **AWS Owned Keys:** Free, default (e.g., S3 default). No control.
2. **AWS Managed Keys:** (`aws/s3`, `aws/lambda`). Free, rotation required (every 1/3 years).
3. **Customer Managed Keys:** You create. Paid. **You control rotation** (optional, every year) and usage policies.

### Encryption Context

- Key-Value pair used as additional authenticated data (AAD).
- **Security:** If you provide context on Encrypt, you **MUST** provide exact same context on Decrypt.

---

## 4. Secrets Management

### AWS Secrets Manager

- **Purpose:** Store database credentials, API keys, OAuth tokens.
- **Key Feature:** **Automatic keys/password rotation** (using Lambda) for RDS, Redshift, DocumentDB.
- **Cost:** Paid per secret.

### AWS Systems Manager (SSM) Parameter Store

- **Purpose:** Store configuration strings, licensed codes, basic secrets.
- **Tiers:**
  - **Standard:** Free, 4 KB limit.
  - **Advanced:** Paid, 8 KB limit, policies.
- **SecureString:** Encrypted using KMS.
- **Downside:** No built-in automatic rotation (requires custom setup).

> **Exam Tip:**
>
> - Need auto-rotation? -> **Secrets Manager**.
> - Need cheap/free config storage? -> **Parameter Store**.

---

## 5. Security in Transit & At Rest

### At Rest

- **S3:** Bucket Policies, Access Points, Encryption (SSE-S3, SSE-KMS, SSE-C).
- **DynamoDB:** KMS Encryption (all tables encrypted by default).
- **EBS:** Encrypted volumes (snapshots are auto-encrypted).

### In Transit

- **TLS/SSL:** All AWS APIs use HTTPS.
- **ACM (AWS Certificate Manager):** Manage public/private SSL certs.
  - **Public Certs:** FREE. Use with **ALB, CloudFront, API Gateway**.
  - **Deploy:** CANNOT export private keys for public certs to EC2. Must install on Load Balancer.

---

## 6. CLI & SDK Security

### Default Credential Provider Chain

When code runs (e.g., Java/Python SDK), it looks for credentials in this order:

1. Environment Variables (`AWS_ACCESS_KEY_ID`).
2. Java System Properties.
3. Credential profiles file (`~/.aws/credentials`).
4. Container credentials (ECS).
5. **Instance Profile Credentials (EC2 Instance Metadata).**

### STS Commands

```bash
# Assume a Role (Cross-account access)
aws sts assume-role --role-arn arn:aws:iam::123456789:role/RoleB --role-session-name MySession

# Get caller identity (Who am I?)
aws sts get-caller-identity

# Decode authorization error message (EncodedMessage)
aws sts decode-authorization-message --encoded-message "..."
```

> **Tip:** You need `sts:DecodeAuthorizationMessage` permission to run the decode command.
