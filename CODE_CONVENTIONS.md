# Infrastructure code conventions

Read the [general conventions](https://github.com/personal-tutor/personal-ai-tutor-backend/blob/main/docs/general-conventions.md) first.

## Terraform

- Run `terraform fmt` and `terraform validate` before a commit.
- Pin Terraform and provider versions; commit `.terraform.lock.hcl`.
- Files: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`.
- Names in `snake_case`. Every variable and output has a description and a type.
- State is remote and never committed. Mark secret values as `sensitive`.
- Read the plan before apply. The user runs apply.

## Google Cloud

- Least privilege: a separate service account for each service, no owner or editor roles.
- No service account key files. Use workload identity for CI.
- Secrets live in Secret Manager.
- Cloud Run: set max instances, use zero min instances.
- Set a budget alert. Check the price before adding a resource.

## Docker

- Multi-stage builds, small pinned base images, non-root user, `.dockerignore`.
