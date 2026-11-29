# Monitoring and Observability

AWS observability starts with metrics, logs, traces, and alarms. Good operational data helps teams detect failures and understand service behavior.

## Learning goals

- Define metrics, logs, and traces
- Use CloudWatch
- Create a basic alarm
- Understand structured logs
- Add operational dashboards

## Three pillars

### Metrics

Numerical measurements sampled over time, such as CPU utilization or request latency.

### Logs

Event text for diagnosing application and infrastructure behavior.

### Traces

Records that follow a request across distributed services.

## Amazon CloudWatch

CloudWatch provides metrics, log groups, dashboards, alarms, and event-driven automation.

## Hands-on: View EC2 metrics

1. Open **EC2**.
2. Select an instance.
3. Open **Monitoring**.
4. Review CPUUtilization, status checks, network, and disk metrics.

Metrics are not the same as application health. Combine infrastructure and application signals.

## Hands-on: Create a CPU alarm

1. Open **CloudWatch**.
2. Choose **All alarms** → **Create alarm**.
3. Choose EC2 → **Per-Instance Metrics**.
4. Select `CPUUtilization` for one instance.
5. Set a threshold such as greater than 70% for 5 minutes.
6. Add an SNS email subscription.
7. Confirm the subscription from email.

For a lab, disable an alarm or terminate the source instance promptly after testing.

## CloudWatch Logs

Useful log sources include:

- Lambda functions
- Application event streams
- EC2 agents
- ECS containers
- API Gateway
- AWS service logs

Set log retention to control storage cost:

```text
AWS/Lambda log groups -> 14 days for a learning environment
```

## Structured logging

Prefer JSON logs:

```json
{
  "level": "info",
  "service": "orders",
  "request_id": "req-123",
  "operation": "createOrder",
  "duration_ms": 42
}
```

This format makes logs easier to search and analyze.

## AWS X-Ray

X-Ray helps trace requests through supported applications and AWS services.

Typical architecture:

```text
API Gateway -> Lambda -> DynamoDB
                     -> external HTTP dependency
```

Use trace IDs in application logs so metrics, logs, and traces can be correlated.

## Hands-on: CloudWatch CLI query

List log groups:

```bash
aws logs describe-log-groups \
  --query 'logGroups[].{Name:logGroupName,Retention:retentionInDays}' \
  --output table
```

## Dashboard example

Create a dashboard with:

- EC2 CPU and status checks
- Lambda invocations and errors
- API Gateway 4xx and 5xx responses
- RDS connections and storage
- AWS account billing metric where available

## Alarm quality

Avoid noisy thresholds by considering:

- The normal baseline
- Peak traffic patterns
- Multiple consecutive periods
- A meaningful symptom
- A runbook or owner

## Cleanup

- Delete test alarms
- Remove unused SNS topics and subscriptions
- Delete test dashboards
- Set short log retention
- Delete empty or temporary log groups
