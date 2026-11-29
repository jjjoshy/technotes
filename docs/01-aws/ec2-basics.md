# Amazon EC2: Virtual Servers

Amazon Elastic Compute Cloud (EC2) provides resizable virtual machines in the AWS cloud.

## Learning goals

- Understand EC2 instance components
- Choose an instance type
- Configure security groups
- Start a public learning instance
- Stop, terminate, and clean up correctly

## EC2 basics

An EC2 instance combines:

- An Amazon Machine Image (AMI)
- A virtual CPU and memory configuration
- A storage configuration
- A network interface
- A security group
- An IAM role

## AMI

An AMI is a template containing an operating system and optional software.

For beginners, choose a current Amazon Linux AMI or Ubuntu AMI.

## Instance type

An instance type describes CPU and memory. A small learning instance, such as `t3.micro`, is normally enough for basic practice if it is available in the selected Region.

## Security groups

A security group is a virtual firewall for EC2 instances.

Typical learning rule:

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 22 | Your public IP/32 |
| Outbound | All | All | 0.0.0.0/0 |

Never use `0.0.0.0/0` for SSH in a permanent environment.

## Hands-on: Launch an EC2 instance

In the AWS Console:

1. Open **EC2** → **Instances**.
2. Choose **Launch instances**.
3. Enter a name such as `aws-learning-host`.
4. Select Amazon Linux 2023 or Ubuntu.
5. Select a small free-tier-eligible instance type if available.
6. Create or select a key pair.
7. Allow SSH only from **My IP**.
8. Enable a 8-GB gp3 root volume or remain within your intended budget.
9. Add tags:

```text
Project=aws-learning
Environment=lab
```

10. Launch the instance.

!!! danger "Public IP and key pair"
    Do not expose SSH to the internet. Restrict inbound access to your current public IP and delete the key if it is no longer needed.

## Hands-on: Connect

Linux, macOS, or Windows Terminal:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ec2-user@PUBLIC_IP
```

For Ubuntu, the default username is usually `ubuntu` instead of `ec2-user`.

Inside the instance:

```bash
uname -a
sudo dnf update -y       # Amazon Linux
sudo apt update          # Ubuntu
```

## IAM role for EC2

Attach an IAM role instead of storing access keys on the instance.

1. Create a role with the EC2 service trust relationship.
2. Attach only required permissions.
3. Select the instance.
4. Choose **Actions** → **Security** → **Modify IAM role**.

Verify from the instance:

```bash
aws sts get-caller-identity
```

## Instance lifecycle

- **Stop**: pauses the instance and stops billing for the instance. Storage and Elastic IP charges may continue.
- **Hibernate**: saves RAM state for supported configurations.
- **Terminate**: deletes the instance. Confirm what is configured for the root volume.

## Hands-on: Cleanup

```text
1. Terminate the EC2 instance.
2. Delete unused security groups.
3. Delete the key pair if it is not in use.
4. Check Elastic IP addresses and release any unused address.
5. Delete the associated EBS volume if it was not deleted automatically.
```

## EC2 CLI example

To test an AMI lookup without creating resources:

```bash
aws ec2 describe-images \
  --owners amazon \
  --filters 'Name=name,Values=al2023-ami-2023*-x86_64' \
            'Name=state,Values=available' \
  --query 'sort_by(Images,&CreationDate)[-1].ImageId' \
  --output text
```

Always review launch configurations and cleanup before running real creation commands.
