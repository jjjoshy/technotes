# CI/CD: Building a Safe Delivery System

Continuous Integration and Continuous Delivery/Deployment (CI/CD) automate the path from a code change to a tested, releasable artifact and, when authorized, a production change. CI/CD is more than a YAML file: it combines source control, testing, security, artifact management, deployment, observability, and human decisions.

## Learning goals

- Distinguish continuous integration, delivery, and deployment
- Design a pipeline from commit to production
- Build once and promote immutable artifacts
- Secure runners, credentials, dependencies, and deployment approvals
- Choose rollout and rollback strategies
- Diagnose failed pipelines and improve delivery outcomes

## The delivery lifecycle

```text
Change → Review → Build → Test → Scan → Package → Publish
                                               │
                       Promote the same artifact across environments
                                               │
                 Deploy → Verify health/SLOs → Continue or roll back
```

- **Continuous Integration (CI):** frequently integrate changes and run automated checks, producing fast feedback.
- **Continuous Delivery:** keep software in a deployable state; production release may require an explicit approval.
- **Continuous Deployment:** automatically release every qualifying change to production.

A team can practice CI without automatically deploying to production. Continuous deployment is a business and risk decision, not a maturity badge.

## Pipeline building blocks

A useful pipeline has small, observable stages with clear inputs and outputs:

1. **Trigger:** pull request, push, tag, schedule, or approved manual action.
2. **Checkout and setup:** use a trusted revision and pinned toolchain.
3. **Fast feedback:** formatting, lint, unit tests, type/static checks.
4. **Build:** create a deployable artifact such as a container image or package.
5. **Quality and security:** dependency, secret, static, container, and policy checks appropriate to risk.
6. **Integration tests:** test interactions in an isolated environment.
7. **Publish:** upload an immutable, versioned artifact to a controlled registry.
8. **Deploy:** promote the same artifact with environment-specific configuration.
9. **Verify:** health checks, smoke tests, error rate, latency, and service-level indicators.
10. **Recover:** halt, roll back, or forward-fix using a documented decision process.

Optimize for fast, reliable feedback. Run inexpensive tests early; reserve slower integration or end-to-end checks for the appropriate stage. Parallelize independent work without hiding failures or overloading shared test environments.

## A simple GitHub Actions example

This workflow illustrates a basic pull-request check. Replace the runtime and commands with the project's tested versions. Third-party actions should be reviewed and pinned to a verified full commit SHA in production workflows.

```yaml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out source
        uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run tests
        run: python -m pytest
```

This is a teaching example, not a production-ready universal workflow. Pin actions to immutable revisions, use dependency caching carefully, constrain permissions, and make dependency installation reproducible (for example, with lock files and integrity checks).

## Build once, promote the same artifact

Build a versioned artifact once, identify it with an immutable digest or checksum, and promote that exact artifact through test, staging, and production. Do not rebuild separately for each environment: different builds can create “works in staging” failures and weaken traceability.

Separate **artifact** from **configuration**. Environment-specific endpoints and feature settings should be supplied through controlled configuration, while secrets come from an appropriate secret manager or protected environment. Record source revision, build inputs, tests, and artifact identity so a deployment can be traced to its origin.

For container delivery, tag images for readability but deploy by immutable digest when practical. Sign or attest artifacts where the organization's supply-chain controls require it, and verify provenance at deployment boundaries.

## CI/CD security and permissions

Pipelines execute code and can often access valuable credentials. Treat them as production systems:

- Give each job only the permissions it needs; default to read-only.
- Do not expose deployment secrets to untrusted pull-request code, especially from forks.
- Prefer short-lived federated credentials (such as OIDC) over long-lived cloud access keys.
- Restrict production credentials to protected branches/environments and approved workflows.
- Pin external actions and reusable workflows to reviewed immutable references; review updates.
- Protect runner hosts, isolate untrusted jobs, and avoid persistent workspaces that leak data.
- Masking helps prevent accidental log display but does not make it safe to print or pass secrets through arbitrary code.
- Scan dependencies and artifacts, manage SBOM/provenance where needed, and define an exception process.

A compromised dependency, action, runner, or pull-request workflow can become a path to production. Threat-model the entire chain, not only the final deploy step.

## IaC pipelines

Infrastructure pipelines should use format, validation, static/policy checks, and a plan generated for the correct environment. Review the plan before applying, protect the plan artifact, and ensure the apply uses a valid reviewed plan and appropriately authorized identity. Use remote state locking where supported and prevent concurrent changes to the same state.

A plan may contain sensitive values. Do not publish it to an untrusted pull-request context or make it broadly downloadable. Do not let a plan generated with untrusted code gain production credentials. Apply should be a distinct, controlled action with auditable identity and approval where warranted.

## Deployment strategies

| Strategy | How it works | Main trade-off |
|---|---|---|
| Rolling | Gradually replace instances/Pods | Simple, but old and new versions coexist temporarily |
| Blue-green | Run old and new environments, then shift traffic | Fast switchback, but needs extra capacity and compatible data |
| Canary | Send a small share of traffic to the new version, then increase | Limits exposure; requires reliable metrics and traffic control |
| Feature flags | Deploy code while controlling feature exposure | Separates deploy from release; requires flag ownership and cleanup |

Select based on service architecture, state/data compatibility, traffic control, observability, cost, and recovery needs. A “rollback” is not always safe after an irreversible schema migration or external side effect. Design migrations to support compatible old and new versions where possible.

## Tests, quality gates, and flaky checks

Use a test pyramid suited to the system: many focused unit tests, meaningful integration tests, and a smaller number of end-to-end tests for critical user journeys. Tests should be deterministic and isolate state. A flaky test reduces trust and slows delivery; track its rate, assign ownership, quarantine only with an expiry and mitigation, and fix its root cause.

A security or quality gate should have clear severity, owner, exception process, and service-level expectation. Avoid both extremes: blocking every change on noisy low-risk findings, or making checks advisory forever. Measure escaped defects and delivery outcomes to adjust gates.

## Reliability and observability of the pipeline

Monitor pipeline success rate, duration, queue time, deployment frequency, change failure rate, and recovery time. These measures help locate friction; they are not targets to optimize in isolation. A fast pipeline that ships unsafe changes is not successful.

Make each step emit useful, non-sensitive logs and a clear failure reason. Preserve test reports and artifact metadata for the appropriate retention period. Alert on broken release paths that impact teams, but avoid noisy alerts for expected pull-request failures.

## Troubleshooting failed delivery

1. Find the first failing step and distinguish code failure from infrastructure/runner failure.
2. Compare the revision, tool versions, dependency lock, environment, and cached inputs with a passing run.
3. Inspect the exact command and exit status; reproduce locally or in a safe isolated runner when possible.
4. Check permissions, network access, quotas, registry availability, and expired credentials without printing secrets.
5. Determine whether a retry is safe. Retries can conceal flaky behavior or duplicate a non-idempotent deployment.
6. If release impact is ongoing, stop promotion, assess user impact, and follow the rollback/incident plan.
7. Record the cause and improve detection or resilience so the same failure is less likely to recur.

Common causes include dependency drift, unpinned tools, flaky tests, insufficient runner resources, missing permissions, registry outages, and differences between build and deployment environments.

## Senior-level interview questions

**What is the difference between delivery and deployment?** Delivery keeps every change in a releasable state, often with a manual production decision. Deployment automatically releases qualifying changes to production.

**Why build once and promote?** It ensures environments run the same tested artifact, improves traceability, and reduces build-time differences. Configuration and secrets remain environment-specific.

**How do you secure CI for pull requests from forks?** Treat the code as untrusted. Do not provide secrets or write-capable tokens; use minimal permissions and isolated runners; separate privileged release workflows from untrusted validation; review action and dependency supply-chain risks.

**How would you deploy with no downtime?** First define availability and compatibility requirements. Use gradual rollout with readiness and capacity, keep versions compatible during overlap, handle database changes safely, monitor service indicators, and have a tested abort/rollback or forward-fix path. “No downtime” depends on the application and its dependencies.

**When should a pipeline retry?** Retry transient, understood, idempotent operations with bounded attempts and backoff. Do not blindly retry tests or deployments that might duplicate side effects; surface persistent failures.

**Which DORA metrics do you use?** Deployment frequency, lead time for changes, change failure rate, and time to restore service. Interpret them together and by service/team context; do not use them as simplistic individual performance measures.

**How do you balance speed and safety?** Fast local feedback, automated tests and policy, small changes, staged rollout, and production health verification reduce both delay and risk. Tune gates from evidence, with explicit risk ownership and exceptions.

## Practice exercise

Create a pull-request workflow that runs formatting and tests, then build a container image on a trusted branch. Publish it to a test registry using short-lived credentials, record its digest, and deploy that same digest to a disposable environment. Add a health check and a manual promotion boundary. Inspect what a forked pull request can access, then tighten permissions and verify no secret is exposed. Clean up lab resources when finished.
