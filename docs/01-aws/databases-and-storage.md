# AWS Databases and Storage Options

AWS offers managed database services and storage products for different workload patterns. This guide provides a beginner decision map.

## Learning goals

- Compare block, file, and object storage
- Understand managed relational databases
- Identify common NoSQL use cases
- Explain RDS availability options

## Storage types

| Type | AWS examples | Common use |
|---|---|---|
| Block | EBS | EC2 operating systems and application disks |
| File | EFS, FSx | Shared POSIX or Windows file systems |
| Object | S3 | Files, backups, logs, media |

## Amazon RDS

Amazon Relational Database Service (RDS) manages database provisioning, backups, patches, and monitoring for engines such as:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- SQL Server
- Amazon Aurora

RDS does not eliminate the need to design schemas, indexes, permissions, and application queries.

## Hands-on: Create an RDS lab database

1. Open **RDS**.
2. Choose **Create database**.
3. Select **Standard create**.
4. Choose PostgreSQL or MySQL.
5. Select the **Free tier** template only if the offer applies to the selected account and Region.
6. Set a unique DB identifier.
7. Choose a small instance class.
8. Keep the database private and in a custom VPC.
9. Enable storage autoscaling with a low maximum.
10. Disable public accessibility.
11. Add a security group that allows database traffic only from approved application resources.

!!! danger "Cost warning"
    RDS instances, storage, backups, and Multi-AZ deployments can incur charges. Delete the database and snapshots after the exercise.

## RDS concepts

### Multi-AZ

A standby copy in another AZ provides high availability for the primary database.

### Read replica

A read-only copy can improve read scaling or support reporting workloads.

### Automated backup

RDS can create point-in-time recovery backups according to retention settings.

## Amazon DynamoDB

DynamoDB is a managed NoSQL database that uses tables, partitions, items, and primary keys.

Example user table:

| Partition key | Sort key | Attribute |
|---|---|---|
| USER#1001 | PROFILE | name=Alex |
| USER#1001 | ORDER#9001 | total=42 |

Hands-on CLI example:

```bash
aws dynamodb list-tables
```

## Elastic Block Store

Amazon EBS provides persistent block storage for EC2.

Key choices include:

- gp3 general-purpose SSD
- io2 provisioned-IOPS SSD
- st1 throughput-optimized HDD

Delete unused volumes and snapshots during cleanup.

## Amazon EFS

Amazon EFS provides a managed elastic file system that Linux EC2 instances can mount concurrently.

Common use cases include shared application data, containers, and home directories.

## Decision exercise

Choose a service:

1. A static image repository: **S3**
2. An EC2 operating system disk: **EBS**
3. A shared Linux directory: **EFS**
4. A transactional ecommerce database: **RDS or Aurora**
5. A serverless key-value API store: **DynamoDB**

## Cleanup

- Delete RDS instances
- Remove final snapshots unless recovery is required
- Delete unused EBS volumes and snapshots
- Delete EFS file systems after unmounting resources
- Remove DynamoDB lab tables
