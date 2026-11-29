# AWS Account Setup and IAM

Learn the foundations of AWS identity and account security. Start with IAM best practices before creating workloads.

## Learning goals

By the end of this guide, you can:

- Secure a new AWS account
- Enable MFA
- Create IAM groups and users
- Use IAM roles for workloads
- Apply the principle of least privilege

## Important security rules

!!! warning "Protect the root account"
    Do not use the AWS account root user for everyday work. Secure it with MFA and store its credentials safely.

- Keep the root email and password private.
- Enable MFA for the root account and every IAM user.
- Do not create access keys for the root user.
- Give users permissions through IAM groups.
- Prefer roles for applications, EC2 instances, Lambda functions, and CI/CD systems.
- Never commit AWS access keys to Git.

## AWS Organizations and billing

For personal learning, a single account is enough. In production, AWS Organizations can isolate workloads between accounts.

Useful account strategy:

```text
Organization
├── Management account
├── Security account
├── Development account
└── Production account
```

Enable an AWS account alias to create a friendly sign-in URL:

```text
https://your-account-name.signin.aws.amazon.com/console
```

## Hands-on: Create an IAM administrator

1. Sign in to the AWS Console with the root account.
2. Open **IAM**.
3. Open **Users** and choose **Create user**.
4. Enter a username such as `cloud-learner`.
5. Choose **Next**.
6. Choose **Add user to group**.
7. Create a group such as `Administrators`.
8. Attach the AWS managed policy `AdministratorAccess`.
9. Complete creation.
10. Sign in with the new IAM user and enable MFA.

!!! tip "Learning versus production"
    `AdministratorAccess` is useful for an isolated learning account, but a production account should use narrower permissions.

## Hands-on: Enable MFA

1. Sign in with the IAM user.
2. Open the account menu.
3. Choose **Security credentials**.
4. Under **MFA**, choose **Assign MFA device**.
5. Follow the virtual MFA authenticator setup.

## IAM concepts

### Principal

A principal is an identity that makes a request: an IAM user, role, or AWS service.

### Policy

A policy is a JSON document that allows or denies actions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::example-learning-bucket/*"
    }
  ]
}
```

### Identity-based policy

Attached to a user, group, or role. For example: "Allow this group to manage EC2 instances."

### Resource-based policy

Attached to a resource. For example: "Allow this S3 bucket to receive objects from this account."

### Role

An IAM role provides temporary credentials. A role does not normally have a password or access keys.

## Hands-on: Create a read-only lab role

This example creates a role for an AWS service and demonstrates the least-privilege pattern.

1. Open **IAM** → **Roles**.
2. Choose **Create role**.
3. Select the trusted AWS service that will use the role.
4. Attach `AmazonS3ReadOnlyAccess` only if the service really needs S3 reads.
5. Name the role `aws-learning-readonly`.
6. Review and create it.

## CLI verification

Install and configure the AWS CLI, then verify the active identity:

```bash
aws sts get-caller-identity
aws iam list-users
```

The first command should show an account ID, IAM ARN, and user or role ARN.

## Next steps

- Review CloudTrail for account activity.
- Create an AWS budget and billing alarm.
- Practice replacing broad policies with specific resources and actions.
- Do not leave any access key on a local machine or in source control.
