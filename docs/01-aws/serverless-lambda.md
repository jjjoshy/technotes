# AWS Lambda and Serverless

AWS Lambda runs application code without managing EC2 servers. You pay for requests and compute time within the configured limits.

## Learning goals

- Explain event-driven execution
- Create a basic Lambda function
- Use a least-privilege execution role
- Inspect logs in CloudWatch
- Define appropriate serverless use cases

## Lambda concepts

- **Runtime**: language and execution environment
- **Handler**: entry point for a function
- **Execution role**: permissions granted to function code
- **Event**: input that triggers the function
- **Layer**: reusable package dependency
- **Cold start**: startup cost for an idle or scaled environment

## Hands-on: Create a Python function

1. Open **Lambda**.
2. Choose **Create function**.
3. Select **Author from scratch**.
4. Enter `aws-learning-hello`.
5. Select Python 3.x.
6. Create or select an execution role with minimal permissions.
7. Paste:

```python
import json


def lambda_handler(event, context):
    name = event.get("name", "world")
    return {
        "statusCode": 200,
        "body": json.dumps({"message": f"Hello, {name}!"})
    }
```

8. Deploy the function.
9. Add a test event:

```json
{
  "name": "AWS learner"
}
```

10. Run the test.
11. Open **Monitor** → **View CloudWatch logs**.

## Execution role example

At minimum, Lambda needs permission to write execution logs. AWS supplies a basic logging role when the console creates one.

Only add actions such as `dynamodb:*` or `s3:*` if the function must use those services. Scope resources to one table or bucket.

## API Gateway exercise

Expose the function as an HTTP API:

```text
Client -> API Gateway -> Lambda -> optional DynamoDB/S3
```

Steps:

1. Create an HTTP API in API Gateway.
2. Create a route such as `GET /hello`.
3. Attach the Lambda integration.
4. Test the API URL.
5. Add authorization before public use.

## CLI invoke example

```bash
aws lambda invoke \
  --function-name aws-learning-hello \
  --payload '{"name":"AWS learner"}' \
  response.json

cat response.json
```

## Common use cases

- Lightweight API backends
- Event processing
- Scheduled automation
- File processing after S3 uploads
- Stream processing
- Operational remediation

## Limitations

Consider Lambda carefully for:

- Long-running jobs
- Stateful applications
- Predictable high-throughput workloads
- Large package sizes
- Strict startup latency

## Security checklist

- Least-privilege execution role
- Input and output validation
- Secrets in Secrets Manager or Parameter Store
- VPC configuration only when private resources require it
- Timeout and concurrency limits
- CloudWatch alarms

## Cleanup

1. Delete API Gateway routes or APIs.
2. Delete Lambda function layers if created.
3. Delete the Lambda function.
4. Remove the unused execution role only after checking its attachment.
5. Review CloudWatch log groups and retention settings.
