# Infrastructure design

The product and the architecture are described in the [main design](https://github.com/personal-tutor/personal-ai-tutor-backend/blob/main/docs/superpowers/specs/2026-12-26-ai-tutor-design.md). This file holds what concerns only the infrastructure.

## Parts

- Google Cloud: a new account (free trial and free tier).
- Cloud Run: Nest.js (which also serves the SPA) and the private AI service.
- Neon: PostgreSQL with pgvector.
- IAP directly on Cloud Run: only the owner's Google account is allowed.
- Cloud Run sandboxes for exercise code that cannot run in the browser.
- Terraform.

## Rules

- Running cost (cloud + AI) is at most $5 a month.
- Strangers and bots must not be able to increase the bill.
- Everything is first set up by hand in GCP, to learn it, and then described in Terraform.

## Check before relying on it

- Cloud Run sandboxes were announced as a preview.
- IAP for a personal Gmail account needs its own OAuth client.
- Neon and Cloud Run limits may have changed.
