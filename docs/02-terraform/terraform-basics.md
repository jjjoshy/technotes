# Terraform: From First Configuration to Production Practice

Terraform is an Infrastructure as Code (IaC) tool. You describe the desired infrastructure in configuration files; Terraform compares that description with its state and the real provider APIs, then proposes changes. This guide starts with the basics and builds toward the design and operational trade-offs expected of a senior platform engineer.

## Learning goals

- Explain the Terraform workflow and its relationship to providers and state
- Read and write variables, resources, outputs, data sources, and modules
- Operate state safely in a team
- Review plans, detect drift, and manage changes
- Apply security, testing, and reusable-platform practices

## The Terraform model

Terraform configuration describes **desired state**. A provider translates Terraform resources into API calls for a platform such as AWS, Azure, Kubernetes, or GitHub. Terraform state records the mapping between configuration addresses and real objects, plus attributes needed to plan future changes.

```text
Configuration + inputs + provider APIs + state
                    │
                    ▼
             terraform plan
                    │ reviewed proposal
                    ▼
             terraform apply
                    │
                    ▼
           provider API changes
```

Terraform is declarative, not a shell script. You describe what should exist; Terraform works out a dependency graph and an order. It is not a continuous controller: after applying, it does not constantly reconcile the infrastructure. Run plans regularly to discover drift.

## Install and initialize

Install Terraform from HashiCorp's official distribution for your operating system, then verify it:

```bash
terraform version
```

A small configuration might be organized like this:

```text
example/
├── versions.tf
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars.example
```

Declare compatible Terraform and provider versions. Commit `.terraform.lock.hcl` so a team uses consistent provider selections; do not commit the `.terraform/` working directory.

```hcl
# versions.tf
terraform {
  required_version = ">= 1.6.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}
```

Version constraints are examples, not a recommendation to stay on an old provider. Select currently supported versions and update them deliberately after reviewing release notes and plans.

## Core language building blocks

### Variables

Input variables make configuration reusable. Give them descriptions, types, and sensible validation. Avoid putting secrets in plain-text `.tfvars` files.

```hcl
variable "environment" {
  description = "Deployment environment name"
  type        = string

  validation {
    condition     = contains(["dev", "stage", "prod"], var.environment)
    error_message = "environment must be dev, stage, or prod."
  }
}
```

Supply values through approved mechanisms such as environment-specific variable files or CI inputs. Remember that marking a value `sensitive = true` hides it in some CLI output; it does **not** encrypt it in state.

### Resources and data sources

A **resource** manages an object. A **data source** reads an object managed elsewhere. References create dependencies automatically.

```hcl
resource "aws_s3_bucket" "logs" {
  bucket = "example-company-app-logs"

  tags = {
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

output "logs_bucket_name" {
  description = "Name of the application logs bucket"
  value       = aws_s3_bucket.logs.bucket
}
```

Use globally unique names where required and add appropriate encryption, access controls, retention, and lifecycle policies for real workloads. A concise example is not a complete production security policy.

### Expressions, locals, and loops

Use `locals` for derived values, `for_each` for stable named collections, and `count` for simple optional repetition. Prefer `for_each` when objects have meaningful keys: removing an item is less likely to shift the identity of other instances than with numeric indexes.

```hcl
variable "service_tags" {
  type    = map(string)
  default = {}
}

locals {
  common_tags = merge(var.service_tags, {
    ManagedBy = "terraform"
  })
}
```

### Dependencies

Terraform infers dependencies from references. Use `depends_on` only when there is a real dependency Terraform cannot infer (for example, an ordering requirement involving behavior rather than a referenced value). Excessive explicit dependencies hide the actual graph and can reduce parallelism.

## The safe day-to-day workflow

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

1. Format and validate the change.
2. Initialize providers and modules; review lock-file changes.
3. Create and inspect a plan in the target environment.
4. Review replacements, deletions, permissions, networking, and cost impact.
5. Apply the exact reviewed saved plan when using an approval workflow.
6. Record outputs or operational follow-up without exposing secrets.

`terraform plan` is not a guarantee that apply will succeed: remote infrastructure may change between plan and apply, permissions may differ, or provider APIs may fail. A saved plan can contain sensitive values; protect it like state and delete it when no longer needed.

Avoid routine use of `-target`, `-replace`, or `-refresh=false`. They are specialized recovery or troubleshooting options, not substitutes for understanding the graph and plan.

## State: the most important team concern

State is Terraform's record of managed objects and may contain passwords, tokens, private keys, or other sensitive values. Treat it as secret data even when configuration marks attributes sensitive.

For team use, configure a remote backend that supports access control, encryption, versioning, and locking (where supported). Use separate state boundaries for independently operated environments or components. Restrict state access to the smallest practical group and ensure backups and recovery are tested.

```text
Developer / CI ──authenticated access──> Remote state
                                      ├── encryption and access policy
                                      ├── version history / recovery
                                      └── locking against concurrent runs
```

Do not edit state by hand or delete it to “fix” a problem. First inspect the configuration, plan, and state. Commands such as `terraform state mv`, `terraform state rm`, and `terraform import` change Terraform's management relationship and require a reviewed migration plan and backup.

### State separation and workspaces

A state file is a boundary of ownership and coordination. Separate production from non-production and split components when they need independent permissions, change cadence, or blast-radius control. CLI workspaces can represent multiple instances of one configuration, but they are not by themselves a strong security boundary: they share configuration and often credentials. Do not rely on workspaces alone to isolate production access.

### Import and drift

Import brings an existing object under Terraform management; it does not automatically write a complete desired configuration for every resource. Add matching configuration, import using the supported workflow, then plan and verify the result before normal changes.

Drift is a difference between the real object and the last recorded state/configuration. It can result from manual changes, autoscaling, platform behavior, or out-of-band automation. Identify the owner of the change, decide whether to adopt or revert it, and make the source of truth explicit. Do not reflexively apply a plan that destroys an unexpected object.

## Modules and platform design

A module is a reusable collection of resources with inputs and outputs. The root module is the directory where Terraform runs; child modules are called from it. Good modules expose a small, stable interface and sensible secure defaults, document trade-offs, and avoid hiding important behavior.

```hcl
module "network" {
  source      = "./modules/network"
  environment = var.environment
  cidr_block  = var.vpc_cidr
}
```

For shared modules:

- Version published modules and review upgrades like application dependencies.
- Keep provider configuration and credentials at the root rather than embedding them in reusable modules.
- Expose only decisions consumers genuinely need to make.
- Avoid enormous “do everything” modules and layers of wrappers that obscure the plan.
- Make breaking interface changes explicit; test representative consumer configurations.

For a platform team, provide paved-road modules and examples, but retain an escape hatch for legitimate needs. Define ownership, support expectations, upgrade policy, tagging, cost controls, and security guardrails. A module is an API: changes affect its consumers.

## Lifecycle and replacement risks

Terraform may update an object in place or destroy and recreate it. Carefully review any `-/+` replacement or deletion. Resource arguments such as `create_before_destroy`, `prevent_destroy`, and `ignore_changes` can help with specific lifecycle requirements but are not general safety switches.

- `create_before_destroy` may be impossible when names must be unique or quotas are tight.
- `prevent_destroy` can block intentional teardown, but does not protect against every form of loss or out-of-band action.
- `ignore_changes` should document the external owner of those attributes; otherwise it can conceal drift.

Plan destructive changes with migration, backup, rollback, and service-continuity considerations.

## Security and credentials

- Prefer short-lived identity federation (for example, CI OIDC into a cloud role) over long-lived access keys.
- Apply least privilege to both plan and apply identities; protect production apply with approval and environment controls.
- Keep credentials out of source, command-line arguments, logs, artifacts, and ordinary variable files.
- Restrict and audit access to state and plan files.
- Pin and review providers and modules; use trusted sources and automated vulnerability/policy checks.
- Separate the identity that can plan from the identity that can change sensitive production resources when appropriate.

## Testing and quality gates

A practical quality pipeline can run `terraform fmt -check`, `terraform init -backend=false` where suitable for validation jobs, `terraform validate`, static analysis, and tests. Add plan review and policy checks before apply. Tests should verify module contracts and meaningful outcomes, not merely that Terraform parses.

Use disposable accounts or isolated test environments for integration tests that create cloud resources. Put budgets, quotas, cleanup, and ownership around those tests. A successful `validate` proves syntax and internal consistency, not that the infrastructure is secure, affordable, or deployable.

## Troubleshooting checklist

1. Confirm the directory, workspace, backend, account, and region are the intended ones.
2. Run `terraform version`, inspect the lock file, and initialize deliberately.
3. Read the first meaningful error and verify provider credentials and permissions.
4. Inspect the plan and dependency graph; check for unexpected replacements.
5. Check backend connectivity and locking before assuming state is corrupt.
6. Reconcile manual changes and state carefully; preserve a backup before state operations.
7. Use debug logs only when needed and treat them as potentially sensitive.

Useful commands:

```bash
terraform version
terraform providers
terraform validate
terraform plan
terraform state list
terraform output
```

Do not paste state, full debug logs, or sensitive plan output into public issues or chat.

## Senior-level interview questions

**Why does Terraform need state?** It maps configuration addresses to real provider objects and retains information needed to calculate changes. It also supports dependency handling and efficient refresh. Because it can contain secrets, secure and back it up.

**How do you prevent two engineers from applying at once?** Use a remote backend with locking where supported, a single controlled apply path, and clear ownership. Locking reduces concurrent state writes; it does not replace code review or environment authorization.

**What is the difference between a provider and a module?** A provider implements communication with an API and resource/data-source types. A module composes resources into a reusable configuration interface.

**How would you structure multiple environments?** Choose state and repository boundaries based on ownership, permissions, blast radius, and change cadence. Keep environment differences explicit, minimize duplication through reviewed modules, and do not treat workspace names as security isolation.

**How would you handle an out-of-band production change?** Establish what changed and why, assess impact, then either update configuration to adopt it or plan a controlled revert. Review the resulting plan and coordinate with service owners; never blindly apply or discard state.

**What makes a Terraform plan unsafe?** Unexpected deletes or replacements, broad IAM/network changes, unclear state/backend context, secret exposure, unreviewed provider/module upgrades, and a plan that is stale or generated for a different identity/environment.

## Practice exercise

Build a small module that creates a tagged resource in a disposable account. Add typed inputs, validation, outputs, formatting and validation checks, then run a plan. Next, ask: how would state be secured for a team, how would a production deployment be approved, and how could a breaking module change be rolled out safely? Clean up the lab resources when finished.
