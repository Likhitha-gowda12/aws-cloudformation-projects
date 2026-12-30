# AWS CloudFormation Projects

Two production-ready, least-privilege **AWS CloudFormation** Infrastructure-as-Code templates validated for clean `!Ref` and `!GetAtt` resolution.

## Projects

### 1. [Highly Available Node.js App](./01-ha-nodejs-app/)
- **Stack**: VPC (2 AZs, 2 public + 2 private subnets, IGW, 2 NAT Gateways), Application Load Balancer, Launch Template (AL2023 + IMDSv2 + SSM), and Auto Scaling Group (`Min=2`, `Desired=2`, `Max=4`, CPU target tracking at `60%`).
- **Sample App**: [`johnpapa/node-hello`](https://github.com/johnpapa/node-hello) running as a managed `systemd` service.
- **Template**: [`01-ha-nodejs-app/template.yaml`](./01-ha-nodejs-app/template.yaml)

### 2. [Event-Driven EC2 + S3 + Lambda + SNS](./02-s3-lambda-sns-ec2/)
- **Stack**: EC2 instance with scoped S3 IAM role & SSM access, versioned/encrypted S3 bucket (all public access blocked), inline Python `3.12` Lambda function triggered on `s3:ObjectCreated:*`, and SNS topic with optional email subscription.
- **Template**: [`02-s3-lambda-sns-ec2/template.yaml`](./02-s3-lambda-sns-ec2/template.yaml)

## Quick Deploy

```bash
# Project 1: HA Node.js App
aws cloudformation deploy \
  --template-file 01-ha-nodejs-app/template.yaml \
  --stack-name ha-nodejs-stack \
  --capabilities CAPABILITY_NAMED_IAM

# Project 2: S3 -> Lambda -> SNS Pipeline
aws cloudformation deploy \
  --template-file 02-s3-lambda-sns-ec2/template.yaml \
  --stack-name s3-lambda-sns-stack \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides NotificationEmail=you@example.com
```
