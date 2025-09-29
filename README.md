# AWS Infrastructure as Code (IaC) with CloudFormation

This repository contains **CloudFormation templates** to deploy a reference architecture on AWS, following best practices for modular Infrastructure as Code (IaC).

## 📂 Structure

- `networking.yaml`: Defines the **VPC**, public subnets, Internet Gateway, NAT Gateway, and VPN Gateway.
- `compute.yaml`: Defines **EC2 instances**, Security Groups, and IAM roles.
- `storage-db.yaml`: Defines **Amazon S3 bucket**, **DynamoDB table**, and **VPC Endpoints** for private access.

---

## 🚀 Deployment Steps

Make sure you have:
- An AWS account
- AWS CLI configured with credentials (`aws configure`)
- A valid EC2 Key Pair in the selected region

### 1. Deploy the Networking stack
```bash
aws cloudformation deploy \
  --template-file networking.yaml \
  --stack-name networking-stack \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides EnvironmentName=dev


Outputs & Cross-Stack References


Each stack exports values (e.g., VPC ID, Subnet IDs, Route Table ID) that are imported by other stacks using Fn::ImportValue.
This ensures modularity and reusability.

Examples:

networking.yaml exports VPCId, PublicSubnetAId, PublicSubnetBId, PublicRouteTableId

compute.yaml imports VPCId, PublicSubnetAId, PublicSubnetBId

storage-db.yaml imports VPCId and PublicRouteTableId


🔒 Security Notes

Security Group allows SSH (22) and HTTP (80) from 0.0.0.0/0.
For production, restrict port 22 to your own IP address.

S3 bucket blocks all public access and has versioning enabled.

DynamoDB uses PAY_PER_REQUEST billing to minimize costs.

📝 Best Practices Applied

Modular stacks (networking, compute, storage-db) for better maintainability.

Parameters (EnvironmentName, InstanceType, KeyPairName) for reusability.

Tags to identify resources by environment.

Outputs/Exports to share values across stacks.

Private access to S3 and DynamoDB via VPC Endpoints.


🧹 Cleanup

To delete all resources, remove the stacks in reverse order:


aws cloudformation delete-stack --stack-name storage-stack
aws cloudformation delete-stack --stack-name compute-stack
aws cloudformation delete-stack --stack-name networking-stack
