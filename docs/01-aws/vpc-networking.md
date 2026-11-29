# Amazon VPC: Private Networking

Amazon Virtual Private Cloud (VPC) provides an isolated virtual network for AWS resources.

## Learning goals

- Understand VPC CIDR ranges
- Create public and private subnets
- Configure route tables
- Distinguish security groups and network ACLs
- Explain NAT gateway data flow

## VPC components

```text
VPC 10.0.0.0/16
├── Public subnet 10.0.1.0/24
├── Public subnet 10.0.2.0/24
├── Private subnet 10.0.11.0/24
└── Private subnet 10.0.12.0/24
```

A subnet belongs to one AZ. It contains a subset of the VPC IP address range.

## Internet gateway

An Internet Gateway enables communication between a VPC and the public internet.

Attach it to the VPC and route `0.0.0.0/0` to it for public subnets.

## NAT gateway

A NAT gateway allows resources in private subnets to make outbound internet connections without receiving unsolicited inbound connections.

A NAT gateway has hourly and data-processing costs, so delete it after a lab.

## Route table example

Public subnet route table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

Private subnet route table:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | NAT Gateway |

## Security groups

Stateful virtual firewalls attached to ENIs or EC2 instances.

- If inbound traffic is allowed, return traffic is allowed automatically.
- Rules do not include deny statements.
- Prefer source security groups or CIDRs instead of broad internet ranges.

## Network ACLs

Stateless subnet-level firewalls.

- Both inbound and outbound traffic need explicit rules.
- The default NACL allows traffic.
- Custom NACLs require careful rule ordering.

## Hands-on: Create a basic VPC

You can use the AWS Console VPC wizard:

1. Open **VPC**.
2. Choose **Create VPC**.
3. Select **VPC and more**.
4. Enter a CIDR such as `10.0.0.0/16`.
5. Create two public and two private subnets.
6. Choose one Availability Zone strategy.
7. Decide whether to create a NAT gateway.

!!! warning "Lab costs"
    NAT gateways and Elastic IP addresses can incur charges. If private outbound connectivity is not required, avoid creating a NAT gateway in a lab.

## Hands-on: Diagnose connectivity

For a public EC2 instance:

```text
EC2 instance
  -> route table
  -> Internet Gateway
  -> security group
  -> route back
```

For a private EC2 instance:

```text
EC2 instance
  -> route table
  -> NAT Gateway
  -> Internet Gateway
```

AWS VPC Reachability Analyzer can help diagnose reachability between supported resources.

## Common beginner mistakes

- No route to the Internet Gateway
- Using a public IP in a private subnet
- An SSH security group source that is too broad
- Confusing Security Groups with Network ACLs
- Forgetting that private subnets do not become public through EC2 public IP assignments

## Cleanup

Delete VPC resources in dependency order:

1. NAT gateways
2. Elastic IP addresses
3. Load balancers and EC2 instances
4. Subnets
5. Route tables
6. Internet gateways
7. The VPC
