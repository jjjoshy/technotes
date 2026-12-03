# Terraform Quiz

## State and Core Workflow

### 1. What is Terraform state for?

State maps configuration resources to real objects and stores metadata needed to plan and manage changes. Protect it as sensitive operational data, use a remote backend with access control and encryption, and enable locking.

### 2. Why use remote state and locking?

Remote state gives a team a consistent location and locking prevents concurrent writers from corrupting state. Configure access control, encryption, versioning or recovery, and a process for backend outages.

### 3. What do `plan` and `apply` do?

`plan` compares configuration, state, and provider data to propose actions. `apply` executes a reviewed plan and updates infrastructure and state.

### 4. What does `terraform init` do?

It initializes the working directory, installs providers and modules, and configures the backend. Re-run it after backend, provider, or module configuration changes.

### 5. What is the purpose of the dependency lock file?

`.terraform.lock.hcl` records selected provider versions and checksums for reproducibility. Commit it for root modules and constrain remote module sources separately.

## Design and Collaboration

### 6. How should you structure Terraform modules?

Create reusable modules around stable infrastructure boundaries with clear inputs, outputs, and documented assumptions. Avoid excessive abstraction and hidden provider configuration.

### 7. How do you manage environments?

Common approaches use separate root configurations and state per environment, or carefully designed workspaces for similar deployments. Choose isolation, access controls, and blast-radius requirements first.

### 8. What is `for_each` versus `count`?

Both create multiple instances. `for_each` gives instances stable keys tied to map/set members; `count` addresses instances by numeric index and can shift addresses when ordering changes.

### 9. How do you handle secrets in Terraform?

Avoid hardcoding secrets. Marking a value sensitive only redacts display—it does not necessarily remove it from state or plans. Use a secret manager and restrict state and plan access.

### 10. What is drift, and how do you manage it?

Drift is a difference between configured or recorded infrastructure and real infrastructure. Detect it with plans and monitoring, determine intent, and then update configuration or reconcile the resource.

## Change Safety and Troubleshooting

### 11. What does `create_before_destroy` do?

It creates a replacement before destroying the old resource if a replacement is required. It can reduce downtime but may require temporary duplicate capacity or unique names.

### 12. How do you import an existing resource?

Define matching resource configuration, import the real object into the appropriate state address, and plan until configuration and state are reconciled. Import alone may not generate complete desired configuration.

### 13. What are lifecycle preconditions and postconditions useful for?

They assert assumptions before or after operations and make invalid conditions fail with clear messages. Use them for meaningful invariants, not as a substitute for monitoring or provider validation.

### 14. A plan wants to replace a critical resource unexpectedly. What do you do?

Inspect the replacement reason, configuration, provider behavior, and state. Confirm whether an immutable field changed or drift occurred; test a safe migration or lifecycle approach before apply.

### 15. How do you test Terraform changes?

Use formatting and validation, static policy checks, module tests, and plans against representative environments. Integration-test risky changes in non-production and verify post-apply behavior.

### 16. How should provider versions be managed?

Declare compatible version constraints, commit the lock file, and upgrade deliberately with review and tests. Avoid unbounded production versions and coordinate provider upgrades carefully.
