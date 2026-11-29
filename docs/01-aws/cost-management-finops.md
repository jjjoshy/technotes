# AWS Cost Management and FinOps Basics

Cost management is part of every AWS architecture decision. A practical learning habit is to set budgets, tag resources, review usage, and clean up promptly.

## Learning goals

- Understand the AWS Free Tier
- Estimate costs before deployment
- Use budgets and cost reports
- Identify common accidental charges
- Build a cleanup checklist

## AWS Pricing Calculator

Use the AWS Pricing Calculator to estimate architecture costs before deployment:

https://calculator.aws/

Example dimensions:

- Instance hours
- Storage GB-month
- Network transfer GB
- Database capacity
- Serverless request count
- Logging volume

## AWS Budgets

Create:

- A monthly cost budget
- A usage budget for selected services
- Forecast alerts
- Anomaly detection alerts

A personal learning account might start with a low-cost notification, while production requires alerts connected to ownership and incident response.

## Cost Explorer

Cost Explorer answers questions such as:

- Which service is spending the most?
- Which Region has the highest cost?
- Which account or tag owns the resource?
- Which cost trend changed unexpectedly?

## Tagging strategy

```text
Project=aws-learning
Environment=lab
Owner=<your-name>
CostCenter=learning
ManagedBy=console
```

Do not assume all AWS resources support the same tags or that tags are activated for cost allocation automatically.

## Common accidental charges

- NAT gateways left running
- Public Elastic IP addresses left unattached
- RDS instances not deleted
- EBS volumes retained after EC2 termination
- Snapshots retained indefinitely
- Load balancers with no traffic
- Logs never configured with retention
- Cross-region data transfer
- Versioned S3 objects accumulating storage
- An expensive support plan selected by mistake

## Hands-on: Billing safety setup

1. Enable MFA for billing access.
2. Create a monthly budget.
3. Configure two or three alert thresholds.
4. Activate anomaly detection.
5. Review cost allocation tags.
6. Check the Free Tier dashboard weekly.

## Cost estimation exercise

Estimate a weekend lab:

| Resource | Estimate |
|---|---:|
| EC2 8 hours | 8 × hourly price |
| 20 GB gp3 storage | 20 GB-month prorated |
| Public internet transfer | review usage |
| CloudWatch logs | log ingestion and storage |
| NAT gateway | hourly charge plus data processing |

Actual prices vary by Region and account terms. Use the calculator or AWS Cost Explorer rather than relying on this table.

## Daily lab checklist

- Stop or terminate test servers
- Delete test load balancers
- Remove NAT gateways
- Release Elastic IP addresses
- Delete temporary databases
- Remove unused snapshots and volumes
- Delete test files and incomplete multipart uploads
- Review active S3 storage
- Review CloudWatch log retention

## Cleanup script

Before running any cleanup script, filter by tags and use dry-run options where available:

```bash
aws ec2 describe-instances \
  --filters 'Name=tag:Project,Values=aws-learning' \
  --query 'Reservations[].Instances[].{ID:InstanceId,State:State.Name,Name:Tags[?Key==`Name`].Value|[0]}' \
  --output table
```

## Stop and delete principle

Provision only what you can explain, and remove it when the experiment ends.
