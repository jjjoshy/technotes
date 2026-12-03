# CI/CD and GitOps Quiz

## Pipeline Design

### 1. What makes a CI/CD pipeline reliable?

A reliable pipeline is repeatable, observable, fast enough for feedback, and explicit about dependencies and promotion. It produces traceable artifacts, protects credentials, and supports safe deployment and rollback.

### 2. Why build an artifact once and promote it?

Building once ensures the exact tested artifact is promoted through environments. Tag or identify it immutably and deploy by digest or another immutable identifier rather than rebuilding.

### 3. How should CI credentials be handled?

Prefer short-lived, narrowly scoped identity federation over static secrets. Restrict permissions by repository, workflow, environment, and event; never expose privileged secrets to untrusted pull-request code.

### 4. How do you secure the software supply chain?

Pin dependencies and actions where practical, scan dependencies and artifacts, build in controlled environments, generate provenance and SBOMs, and verify artifacts at deployment.

### 5. What is the difference between continuous delivery and continuous deployment?

Continuous delivery keeps changes releasable and may require approval or a release decision. Continuous deployment automatically releases qualifying changes to production.

## Deployment Strategies and GitOps

### 6. Compare rolling, blue/green, and canary deployments.

Rolling gradually replaces instances; blue/green runs two environments and shifts traffic; canary exposes a small portion of traffic before broader rollout. Choose based on capacity, state compatibility, traffic control, and rollback needs.

### 7. How do you roll back a database schema change safely?

Prefer backward-compatible expand-and-contract migrations. Add compatible schema, deploy code supporting both forms, migrate data, then remove obsolete schema after verification.

### 8. What is GitOps?

GitOps uses version-controlled desired state and automated reconciliation to apply changes. It improves auditability and drift correction but requires protected repositories, secret management, and scoped reconciliation permissions.

### 9. How do you avoid a GitOps feedback loop?

Separate desired configuration from generated runtime state and exclude controller-owned fields where appropriate. Review diffs and field ownership, and avoid committing secrets or transient status.

### 10. How do you handle a failed production deployment?

Reduce impact through rollback, traffic shifting, or feature disablement. Inspect deployment events and telemetry, preserve logs and artifact identity, then verify recovery before further changes.

### 11. What should a deployment health check validate?

It should confirm the service can perform essential functions and required dependencies are usable. Distinguish process liveness from readiness to receive traffic and tune thresholds from observed startup behavior.

### 12. How do you reduce flaky tests?

Capture failure context, identify shared-state and timing assumptions, make tests deterministic, isolate dependencies, and track flaky tests with ownership and expiry.

### 13. How should deployment approvals be designed?

Use approvals for meaningful risk boundaries, such as production or sensitive operations. Keep clear ownership and audit trails, and automate low-risk checks.

### 14. What metrics indicate delivery performance?

Track deployment frequency, lead time for changes, change failure rate, and time to restore service. Use these measures to improve systems, not to rank individuals.
