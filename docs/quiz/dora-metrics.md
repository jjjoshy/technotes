# DORA Metrics Quiz

## Four Key Metrics

### 1. What are the four DORA metrics?

Deployment frequency measures how often an organization successfully releases to production. Lead time for changes measures the time from change commit or acceptance to production. Change failure rate measures the percentage of deployments that cause degraded service or require remediation. Time to restore service measures how quickly a system recovers from an incident.

### 2. How does deployment frequency differ from release frequency?

Deployment frequency counts deployments that reach the target environment, including a deployment that changes only configuration or increments a canary. Release frequency counts releases that expose a change to users. They can differ when using feature flags or staged deployments.

### 3. How should lead time for changes be measured?

Define a clear start and end event, usually from a change entering the delivery system or being committed to when it is running safely in production. Record timestamped pipeline, review, approval, build, and deployment data consistently. Exclude waiting that is not part of the intended process only if the team has a clear rationale.

### 4. What is change failure rate?

It is the proportion of deployments that cause a production incident or require rollback, emergency fix, hotfix, or other remediation. Require a consistent definition, because counting every reverted pull request or monitoring alert can produce misleading results.

### 5. What counts as time to restore service?

Measure elapsed time from confirmed user impact or incident start to restoration of an agreed service level. Define how to handle partial recovery, repeated incidents, and incidents with no service-window overlap so that trends remain comparable.

## Measurement and Improvement

### 6. What is the difference between throughput and stability metrics?

Deployment frequency and lead time emphasize delivery throughput and flow. Change failure rate and time to restore service emphasize stability and recovery. Balance both groups instead of optimizing one at the expense of the other.

### 7. What is a good use of DORA metrics?

Use them to understand system-level trends, identify delivery constraints, and evaluate whether process or platform changes improve outcomes. Segment carefully by relevant system or team boundaries and compare over consistent periods.

### 8. How should DORA metrics not be used?

Do not rank or blame individuals, reward raw numbers, or set incentives that encourage smaller deployments or delayed incident reporting. Metrics do not explain why a result changed and should not replace code review, incident analysis, or engineering judgment.

### 9. How do you improve deployment frequency safely?

Reduce batch size, automate builds and tests, use trunk-based or well-managed branching, shorten approval delays, make rollback inexpensive, and deploy behind feature flags where appropriate. Preserve validation and observability rather than removing safeguards.

### 10. How do you reduce lead time for changes?

Map the change workflow and identify queueing, review, test, environment, approval, and merge delays. Improve the slowest constraint, automate repeatable work, and avoid sacrificing review quality or traceability.

### 11. How do you reduce change failure rate?

Improve test coverage for realistic failures, use progressive delivery, validate service health, automate policy checks, and perform rehearsals for risky migrations. Pay attention to whether failures are prevented or merely detected later.

### 12. How do you improve time to restore service?

Invest in actionable alerts, dashboards, runbooks, tracing, ownership, rollback, automation, and incident practice. Restoration is faster when responders can understand impact and safely execute a known mitigation.

### 13. What data sources can support DORA measurement?

Common sources include version-control commits or pull requests, CI/CD deployment records, issue trackers, incident systems, feature-flag records, and service telemetry. Connect them with stable identifiers and document joins and assumptions.

### 14. How do you handle deployment frequency with pull-based GitOps?

Deployment frequency is still the number of reconciliation or environment application events that reach the target. Distinguish reconciliation without change from an actual desired-state update, and record artifact identity and environment for traceability.

### 15. Which metric is most useful after a failed production release?

Time to restore service and change failure rate describe different aspects of the event. Review restoration speed, incident scope, and whether the deployment contributed to failure; also improve lead time and deployment frequency only if they were genuine constraints.

### 16. How should outliers and seasonal effects be interpreted?

Use medians, distributions, and appropriate time windows in addition to averages. Account for major releases, holidays, outages, data migrations, and missing telemetry, and annotate operational changes that explain shifts.

## Scenario Questions

### 17. A team ships many small changes but customer incidents remain frequent. What should you examine?

Check the change failure rate and time to restore service. Deployment frequency may be high but insufficient if tests, rollout controls, observability, or rollback are weak. Sample failed changes to find recurring design or platform problems.

### 18. Lead time dropped, but the change failure rate increased. What happened?

The team may be skipping validation or compressing review and testing. Investigate where time was removed, compare failure categories, and add fast safety checks or progressive rollout rather than restoring a long queue simply to lower lead time.

### 19. Deployment frequency is low because production releases require a scheduled approval window. What can help?

Separate routine, low-risk approvals from exceptional risk reviews. Automate policy checks, increase deployment confidence, use staged or canary environments, and move approval to the point of change or an accountable pre-authorization model.

### 20. What evidence is needed before improving one DORA metric with a process target?

Establish a reliable baseline, define exact events and exclusions, confirm the target is influenceable, and analyze trade-offs with the other metrics. Evaluate outcomes after an agreed period rather than assuming a local target improves system performance.
