# Personal AI Tutor: infrastructure

The cloud setup of a personal AI tutor: study a topic, practise it, and repeat it so it is not forgotten.

**Status:** design approved, no code yet. Progress is tracked in the [issues](https://github.com/personal-tutor/personal-ai-tutor-infrastructure/issues).

## Plan

- Google Cloud Run for the API and the private AI service
- Identity-Aware Proxy (IAP), so only the owner can sign in
- Neon (PostgreSQL with pgvector) for the database
- Terraform for infrastructure as code, after the first setup by hand

## Rules

- Cloud and AI cost at most $5 a month.
- Strangers and bots must not be able to raise the bill.

## Docs

- [Infrastructure design](docs/design.md)
- [Main design](https://github.com/personal-tutor/personal-ai-tutor-backend/blob/main/docs/superpowers/specs/2026-12-26-ai-tutor-design.md): product and architecture

## Repositories

| Repository | What it holds |
|---|---|
| [backend](https://github.com/personal-tutor/personal-ai-tutor-backend) | API, AI service, main design |
| [frontend](https://github.com/personal-tutor/personal-ai-tutor-frontend) | Web app |
| infrastructure (this one) | Cloud setup |
| [claude-kit](https://github.com/personal-tutor/claude-kit) | Shared Claude Code skills and settings |

## License

[Apache-2.0](LICENSE)
