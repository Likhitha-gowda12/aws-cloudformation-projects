# Project 2: Event-Driven EC2 + S3 + Lambda + SNS (AWS CloudFormation)

Provisions a complete, self-contained serverless event pipeline alongside an EC2 client instance with least-privilege IAM access to S3.

## Architecture
1. **EC2 Instance + IAM Role**: Amazon Linux 2023 (IMDSv2 required, SSM access instead of open SSH) attached to an IAM role granting `s3:ListBucket`, `s3:PutObject`, `s3:GetObject`, and `s3:DeleteObject` scoped solely to the created bucket.
2. **S3 Bucket**: Globally unique name (`${StackName}-uploads-${AccountId}-${Region}`), versioning enabled, AES-256 encryption, all public access blocked, and `s3:ObjectCreated:*` notification trigger attached to Lambda.
3. **AWS Lambda (`python3.12`)**: Inline `ZipFile` handler with least-privilege execution role (`AWSLambdaBasicExecutionRole`, `s3:GetObject`, `sns:Publish`). Circular dependency with S3 is cleanly avoided by referencing the deterministic bucket ARN in `AWS::Lambda::Permission` and using `DependsOn: S3InvokeLambdaPermission` on the bucket.
4. **Amazon SNS Topic**: Publishes structured upload details (bucket, key, size, event name, timestamp, request ID) with an optional parameterized email subscription.

## Deploy
```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name s3-lambda-sns-stack \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides NotificationEmail=you@example.com
```
Confirm the subscription email sent by AWS SNS, then run the `TestUploadCommand` output from the EC2 instance (via Systems Manager Session Manager) to verify the end-to-end trigger.

## Clean Up
Empty the versioned S3 bucket first, then run:
```bash
aws cloudformation delete-stack --stack-name s3-lambda-sns-stack
```
