# terraform-aws-platform

Production-style Terraform starter for AWS infrastructure.

## Overview
This repository provisions a basic AWS platform foundation for running containerized workloads on Kubernetes. The deployment creates:

- A Virtual Private Cloud (VPC) with public and private subnets
- An Internet Gateway and NAT Gateways for outbound internet access
- An Amazon EKS cluster for container orchestration
- IAM roles for the EKS control plane and worker nodes
- Security groups for cluster and node traffic
- A CloudWatch log group for EKS control-plane logs
- An autoscaling-enabled node group for compute capacity

This gives you a solid starting point for deploying applications on AWS with Terraform.

## Features
- Modular layout
- VPC, EKS, IAM, security groups, CloudWatch, and autoscaling resources
- Remote backend template
- Environment separation
- GitHub Actions validation

## Prerequisites
Before you begin, make sure you have:
- Terraform 1.6 or newer installed
- An AWS account
- AWS CLI installed and configured, or valid AWS credentials

## Configure AWS access for a new user
If you are using access keys, export them in your shell before running Terraform:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-access-key"
export AWS_DEFAULT_REGION="eu-west-2"
```

If you are using temporary credentials, also export:

```bash
export AWS_SESSION_TOKEN="your-session-token"
```

You can also configure AWS CLI once with:

```bash
aws configure
```

## Clone and prepare the repository
```bash
git clone git@github.com:jwchathuras/terraform-aws-platform.git
cd terraform-aws-platform
cp terraform.tfvars.example terraform.tfvars
cp backend.tf.example backend.tf
```

## Initialize Terraform
```bash
terraform init
```

## Review the execution plan
```bash
terraform plan
```

## Create the infrastructure
```bash
terraform apply
```

When prompted, type `yes` to confirm.

## View outputs
```bash
terraform output
```

## Destroy the infrastructure
If you want to remove everything created by this configuration:

```bash
terraform destroy
```

## Notes
- The example configuration uses the AWS region from [terraform.tfvars.example](terraform.tfvars.example).
- The backend configuration template is in [backend.tf.example](backend.tf.example).
- For production use, replace the example backend settings with your own remote backend configuration.
