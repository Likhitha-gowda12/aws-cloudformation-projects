# Project 1: Highly Available Node.js App (AWS CloudFormation)

Provisions a **100% CloudFormation-managed**, Multi-AZ, highly available deployment of [`johnpapa/node-hello`](https://github.com/johnpapa/node-hello).

## Architecture
- **VPC (`10.0.0.0/16`)**: 2 Availability Zones, 2 public subnets (`10.0.1.0/24`, `10.0.2.0/24`), 2 private subnets (`10.0.11.0/24`, `10.0.12.0/24`), Internet Gateway, and 2 NAT Gateways (one per AZ).
- **Application Load Balancer (ALB)**: Internet-facing across both public subnets, HTTP listener on port `80`, target group health checks on `/:3000`.
- **EC2 Launch Template**: Amazon Linux 2023 (via SSM parameter), IMDSv2 required, SSM Session Manager IAM role (no SSH port `22` exposed), `UserData` installs Node.js + clones `johnpapa/node-hello` as a managed `systemd` service.
- **Auto Scaling Group (ASG)**: Runs across both private subnets (`Min=2`, `Desired=2`, `Max=4`), `ELB` health checks, and CPU target tracking scaling policy (`60%`).

## Deploy
```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name ha-nodejs-stack \
  --capabilities CAPABILITY_NAMED_IAM
```

## Verify
```bash
aws cloudformation describe-stacks \
  --stack-name ha-nodejs-stack \
  --query "Stacks[0].Outputs[?OutputKey=='ApplicationUrl'].OutputValue" \
  --output text
```

## Clean Up
```bash
aws cloudformation delete-stack --stack-name ha-nodejs-stack
```
