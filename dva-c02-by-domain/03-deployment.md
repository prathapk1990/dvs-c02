# Domain 3: Deployment (24%)

**Exam Weight:** ⭐⭐⭐⭐ High (24%)

This domain focuses on "Infrastructure as Code" (CloudFormation, CDK) and CI/CD pipelines (Code* Suite). You must understand deployment strategies (Blue/Green etc.).

---

## 1. CI/CD Pipeline (Code* Suite)

### AWS CodeCommit (Source)

- Managed Git repositories. Private.
- **Auth:** HTTPS (Git credentials helper) or SSH (Keys).
- **Triggers:** SNS / Lambda on push (via CloudWatch Events/EventBridge).

### AWS CodeBuild (Build)

- Serverless build service (compiles code, runs tests, creates artifacts).
- **buildspec.yml:** Must be at root of source.
  - **phases:** `install`, `pre_build`, `build`, `post_build`.
  - **artifacts:** Files to upload to S3 for CodePipeline.
- **Environment:** Uses Docker containers (managed or custom).
- **VPC:** Can access VPC resources (RDS) if specific VPC config is provided.

### AWS CodeDeploy (Deploy)

- Automates code deployments to EC2, On-Premise, Lambda, ECS.
- **appspec.yml:** Configuration file.
  - **EC2 structure:** `files`, `hooks` (ApplicationStop, BeforeInstall, AfterInstall, ApplicationStart, ValidateService).
  - **Lambda structure:** `name`, `alias`, `currentversion`, `targetversion`.
- **Deployment Configs:**
  - `CodeDeployDefault.AllAtOnce`: Fast, downtime.
  - `CodeDeployDefault.HalfAtATime`: Balanced.
  - `CodeDeployDefault.OneAtATime`: Slow, safe.

### AWS CodePipeline (Orchestrate)

- Visual workflow: Source -> Build -> Test -> Deploy.
- **Artifacts:** Passed between stages stored in an S3 bucket (kms encrypted).
- **Manual Approval:** Pause pipeline for humam review (SNS notification).

---

## 2. Infrastructure as Code (IaC)

### CloudFormation

- **Template:** JSON or YAML.
- **Stack:** The resources created.
- **Intrinsic Functions (Must Know):**
  - `Fn::GetAtt`: Get attribute (e.g., Load Balancer DNS name, S3 Website URL).
  - `Fn::Ref`: Get ID or Name (e.g., EC2 Instance ID, VpcId).
  - `Fn::ImportValue`: Import output from another exported stack (Cross-stack reference).
  - `Fn::Sub`: String substitution.
- **Rollback:** By default, on failure, stack rolls back (deletes created resources). Disable for debugging (`--disable-rollback`).

### SAM (Serverless Application Model)

- Extension of CloudFormation specifically for Serverless (Lambda, API Gateway, DynamoDB).
- **Commands:**
  1. `sam init`: Create project.
  2. `sam build`: Install dependencies.
  3. `sam deploy --guided`: Package & Deploy (creates CloudFormation stack).
- **template.yaml:** Uses transform `AWS::Serverless-2016-10-31`.
- **Local Testing:** `sam local invoke`, `sam local start-api` (uses Docker).

### CDK (Cloud Development Kit)

- Define infrastructure using code (Python, TS, Java).
- **Constructs:** Reusable cloud components.
- **Synthesis (`cdk synth`):** Compiles code -> CloudFormation Template.
- **Deploy (`cdk deploy`):** Deploys the CFN template.

---

## 3. Deployment Strategies

### EC2 / Elastic Beanstalk Strategies

| Strategy | Downtime | Rollback | Cost | Description |
|----------|----------|----------|------|-------------|
| **All At Once** | Yes | Re-deploy | Low | Deploys to all. Fast but risky. |
| **Rolling** | No | Re-deploy | Low | Updates batch by batch. Capacity reduced during deploy. |
| **Rolling w/ Batch** | No | Re-deploy | Low-Med | Spins up *extra* batch first. Capacity maintained. |
| **Immutable** | No | Terminate | High | Spins up entirely new ASG. Safe / Fresh. |
| **Blue/Green** | No | DNS Swap | High (2x) | New environment (Green). Switch CNAME/Route53. Instant rollback. |

### Lambda Deployment Strategies

- **Canary:** Traffic shifts in two increments (e.g., 10% for 5 mins, then 100%).
- **Linear:** Traffic shifts in equal increments (e.g., 10% every minute).
- **AllAtOnce:** Instant shift.

---

## 4. Elastic Beanstalk

- **PaaS:** Upload code, AWS handles infrastructure (EC2, LB, ASG).
- **.ebextensions:** Folder for config files (`.config`) to customize env.
  - Configure `option_settings` (env vars).
  - Install OS packages, run commands.
- **Environment Types:** Web Server (handles HTTP) vs Worker (handles SQS messages).
- **Docker:** Supports single container and multi-container (ECS).

---

## 5. CLI & Deployment Scenarios

**CloudFormation**

```bash
# Validate template
aws cloudformation validate-template --template-body file://template.yaml

# Create Stack
aws cloudformation create-stack --stack-name my-stack --template-body file://template.yaml

# Package (upload local artifacts to S3) - Required for Lambda code in CFN
aws cloudformation package --template-file template.yaml --s3-bucket my-bucket --output-template-file packaged.yaml
```

> **Exam Scenario:** "Developer wants to test Lambda locally before deploying."
> **Answer:** Use **SAM CLI** (`sam local invoke`).

> **Exam Scenario:** "Update CloudFormation stack but `UPDATE_ROLLBACK_FAILED`."
> **Answer:** Fix the error manually (outside CFN) or skip unique resources, then `ContinueUpdateRollback`.
