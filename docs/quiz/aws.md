# AWS Quiz

## Identity and Security

### 1. How does IAM policy evaluation work?

A request is allowed only when applicable policies permit it and no explicit deny overrides that permission. The result can depend on identity and resource policies, permission boundaries, session policies, and organization controls.

### 2. What is the principle of least privilege?

Grant only the actions and resources a workload or person needs, for only as long as needed. Prefer roles and short-lived credentials, scope resource and condition constraints, and review access.

### 3. How should an application on AWS obtain credentials?

Use an IAM role for its compute environment, such as an instance profile, ECS task role, or EKS workload identity. Avoid long-lived access keys in source code, images, or environment configuration.

### 4. What is the difference between security groups and network ACLs?

Security groups are stateful controls attached to network interfaces or resources. Network ACLs are stateless subnet-level controls.

## Networking and Compute

### 5. What makes a subnet public or private?

A public subnet generally has a route to an Internet Gateway and resources with suitable public addressing. A private subnet has no direct Internet Gateway route and may use NAT or VPC endpoints for egress.

### 6. When would you use a NAT Gateway?

Use it for managed outbound IPv4 connectivity from private subnets. Consider cost, availability-zone placement, routing, and egress filtering.

### 7. Compare an Application Load Balancer and a Network Load Balancer.

An ALB operates at HTTP/HTTPS layer 7 and supports host/path routing. An NLB operates at TCP/UDP/TLS layer 4 and focuses on low-latency, high-performance transport.

### 8. How do you choose an EC2 instance type?

Start with CPU, memory, storage, network, accelerator, and architecture requirements, then benchmark representative load. Consider burst behavior, scaling, availability, licensing, and total cost.

### 9. How do Auto Scaling Groups maintain capacity?

They launch or terminate instances to meet desired capacity and scaling policies across selected subnets and Availability Zones. Use load-balancer health checks and capacity-aware deployment practices.

## Storage, Reliability, and Operations

### 10. When would you use S3, EBS, or EFS?

S3 is object storage accessed through APIs; EBS is block storage attached to EC2 workloads; EFS provides shared NFS file storage. Choose based on access semantics, sharing, latency, and cost.

### 11. How do you secure an S3 bucket?

Block public access, use least-privilege identity and bucket policies, enable encryption, and consider versioning, access logging, and lifecycle rules.

### 12. How would you design for Availability Zone failure?

Run capacity across multiple AZs, distribute load, and ensure dependencies and data services meet recovery objectives. Test failover and account for reduced capacity during an outage.

### 13. What is the shared responsibility model?

AWS secures the underlying cloud infrastructure; customers remain responsible for identity, data, configuration, and workload controls. The exact split varies by service.

### 14. How do you approach AWS cost optimization?

Measure costs by workload, remove waste, right-size from utilization, choose suitable purchasing options, and optimize data transfer and storage lifecycle.

### 15. What is the difference between CloudWatch metrics, logs, and alarms?

Metrics are time-series measurements; logs are event records; alarms evaluate metric thresholds or expressions and can trigger actions.

### 16. How do you investigate an IAM AccessDenied error?

Identify the principal, action, resource, and request context. Check identity and resource policies, permission boundaries, session policies, organization controls, trust assumptions, conditions, and explicit denies.
