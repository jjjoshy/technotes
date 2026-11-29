# Amazon S3: Object Storage

Amazon Simple Storage Service (S3) stores objects in buckets. An object can be almost any file, including text, images, backups, logs, or website assets.

## Learning goals

- Understand buckets and objects
- Upload and download files
- Configure public access safely
- Enable versioning and encryption
- Apply lifecycle rules

## S3 concepts

- **Bucket**: a namespace that contains objects
- **Object**: file content plus metadata
- **Key**: the object's full name inside a bucket
- **Region**: where the bucket data is stored
- **Prefix**: text before an object name, similar to a folder path

Bucket names must be globally unique.

```text
s3://company-name-aws-learning-project/
```

## Hands-on: Create a private bucket

1. Open **S3**.
2. Choose **Create bucket**.
3. Enter a unique name.
4. Keep **Block all public access** enabled.
5. Enable bucket versioning.
6. Use default encryption.
7. Add tags such as `Project=aws-learning`.
8. Create the bucket.

## Hands-on: CLI upload

```bash
mkdir -p aws-learning
printf 'hello from AWS S3\n' > aws-learning/hello.txt

aws s3 mb s3://your-unique-bucket-name
aws s3 cp aws-learning/hello.txt s3://your-unique-bucket-name/hello.txt
aws s3 ls s3://your-unique-bucket-name/
aws s3 cp s3://your-unique-bucket-name/hello.txt downloaded.txt
```

Replace `your-unique-bucket-name` with a globally unique name.

## Durability and availability

S3 is designed for high durability. It provides features for availability, lifecycle management, replication, and recovery, but data protection still requires correct configuration.

## Security

Keep these controls enabled:

- Block Public Access
- Bucket encryption
- Bucket policy restrictions
- Versioning
- Access logging or CloudTrail data events
- MFA Delete for sensitive workflows

Example read-only bucket policy should include a specific principal or role, not `*`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/aws-learning-reader"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-unique-bucket-name/*"
    }
  ]
}
```

Replace both account values and the bucket name before use.

## Versioning exercise

Upload the same key multiple times:

```bash
printf 'version one\n' > hello.txt
aws s3 cp hello.txt s3://your-unique-bucket-name/hello.txt

printf 'version two\n' > hello.txt
aws s3 cp hello.txt s3://your-unique-bucket-name/hello.txt

aws s3api list-object-versions \
  --bucket your-unique-bucket-name
```

Versioning protects against accidental overwrite and delete operations.

## Lifecycle and cost

A lifecycle rule can transition older objects to lower-cost storage classes or expire temporary objects.

Example design:

- Delete temporary files after 30 days
- Transition archived documents after 90 days
- Expire incomplete multipart uploads after 7 days

## Static website hosting exercise

For a public static site, use CloudFront instead of making an S3 bucket public.

Typical pattern:

```text
Browser -> CloudFront -> private S3 bucket
                         ^
                         Origin Access Control
```

## Cleanup

S3 buckets must be empty before deletion:

```bash
aws s3 rm s3://your-unique-bucket-name --recursive
aws s3 rb s3://your-unique-bucket-name
```

For a versioned bucket, first delete versions and delete markers:

```bash
aws s3api list-object-versions --bucket your-unique-bucket-name
```

Review the output before deleting resources.
