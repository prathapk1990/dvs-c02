# Infrastructure as Code (CloudFormation, SAM, CDK)

**Exam Weight:** ⭐⭐⭐⭐ High | **Domain:** Deployment (24%)

---

## Key Concepts

- CloudFormation templates (YAML/JSON)
- SAM for serverless
- CDK for programming languages
- Intrinsic functions (Ref, GetAtt, etc.)

---

## CloudFormation

Infrastructure as code using templates:

```yaml
Resources:
  MyBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: my-unique-bucket
```

### Key Sections

| Section | Purpose |
|---------|---------|
| **Parameters** | Input values |
| **Resources** | AWS resources (required) |
| **Outputs** | Export values |
| **Mappings** | Static lookup tables |

---

## SAM (Serverless Application Model)

Extension of CloudFormation for serverless:

```yaml
Transform: AWS::Serverless-2016-10-31

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      Runtime: python3.9
      Events:
        Api:
          Type: Api
          Properties:
            Path: /hello
            Method: GET
```

---

## CDK (Cloud Development Kit)

Define infrastructure in code:

```python
from aws_cdk import aws_s3 as s3

bucket = s3.Bucket(self, "MyBucket",
    versioned=True
)
```

---

## Exam Tips

> **Question:** "Deploy serverless app with minimal template"
> **Answer:** Use SAM (simpler than CloudFormation).

---

[← Back to Index](./README.md) | [Previous: Elastic Beanstalk](./17-elastic-beanstalk.md) | [Next: CI/CD →](./19-cicd.md)
