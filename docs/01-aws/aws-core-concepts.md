# AWS Core Concepts

AWS provides building blocks for computing, storage, networking, databases, security, and automation. This guide explains the concepts needed before deploying the first workload.

## Learning goals

- Understand regions and Availability Zones
- Compare AWS resource models
- Use the AWS shared responsibility model
- Choose high-level service categories
- Estimate the cost of an experiment

## Regions and Availability Zones

A **Region** is a geographic area containing multiple AWS data centers.

An **Availability Zone (AZ)** is an isolated location within a Region. A production architecture should use at least two AZs.

```text
Region: us-east-1
├── us-east-1a
├── us-east-1b
└── us-east-1c
```

Choose a Region by considering:

- Latency for users
- Service availability
- Data residency requirements
- Compliance needs
- Cost

!!! warning
    Resources are often region-specific. Always verify that CLI commands and console selections use the intended Region.

```bash
aws configure get region
aws configure set region us-east-1
```

## Shared responsibility model

AWS is responsible for **security of the cloud**. Customers are responsible for **security in the cloud**.

| AWS responsibility | Customer responsibility |
|---|---|
| Physical data centers | IAM users and roles |
| Host infrastructure | Operating system patches |
| Managed service infrastructure | Application configuration |
| Hardware and network | Encryption choices |
| Regional infrastructure | Customer data |

With EC2, you patch the operating system. With RDS, AWS manages more of the database infrastructure. With Lambda, AWS manages the runtime environment while you secure code, permissions, and data.

## Common service categories

| Need | Beginner AWS services |
|---|---|
| Virtual server | EC2 |
| Object storage | S3 |
| Private network | VPC |
| Managed SQL database | RDS |
| Managed NoSQL database | DynamoDB |
| Container orchestration | ECS or EKS |
| Serverless functions | Lambda |
| DNS | Route 53 |
| Monitoring | CloudWatch |
| Content delivery | CloudFront |

## AWS management tools

### AWS Management Console

A browser interface for learning, diagnostics, and manual administration.

### AWS CLI

A command-line interface for repeatable operations and automation.

```bash
aws sts get-caller-identity
aws ec2 describe-regions --query 'Regions[].RegionName' --output table
```

### AWS SDK

Libraries used by applications to call AWS APIs from languages such as Python, JavaScript, Go, or Java.

### Infrastructure as Code

Tools such as CloudFormation or Terraform describe infrastructure in version-controlled files.

## Hands-on: Explore a Region safely

These read-only commands do not create resources:

```bash
aws sts get-caller-identity
aws ec2 describe-regions --query 'Regions[].RegionName' --output table
aws ec2 describe-availability-zones --query 'AvailabilityZones[].ZoneName' --output table
aws s3 ls
```

## Hands-on: Set up cost awareness

1. Open **Billing and Cost Management**.
2. Create a zero-cost or low-cost budget for learning.
3. Add an email notification.
4. Turn on monthly cost anomaly detection where available.
5. Review the AWS Free Tier dashboard regularly.

!!! tip "Free Tier does not mean free"
    Free Tier limits are usage- and Region-dependent. Delete test resources and review usage periodically.

## Resource names and tags

Use tags to identify ownership and purpose:

```text
Project = aws-learning
Environment = lab
Owner = <your-name>
ManagedBy = manual
```

A consistent naming convention makes cleanup and cost analysis easier.

## Architecture exercise

Draw a simple architecture with:

- One user
- Route 53 DNS
- CloudFront or an application load balancer
- EC2 or containers
- An RDS database
- S3 object storage
- CloudWatch monitoring
- IAM roles

After each section, you can map it to the services in this handbook.
