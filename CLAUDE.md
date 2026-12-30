# personal-ai-tutor: infrastructure

## Project

A personal AI tutor for one user: learn topics, practise them and repeat them so they are not forgotten. It is also a portfolio project. Main design: `claude-kit/docs/product/ai-tutor-design.md`.

## This repo

- Google Cloud: Cloud Run, IAP, Terraform. Database: Neon.
- Set up by hand in GCP first, to learn it, then describe it in Terraform.
- Strangers and bots must not be able to raise the bill.
- This repo's own design is in `docs/design.md`.
- No code yet. When it appears, add the plan and check commands to this file.
- Git hooks: run `lefthook install` once per clone. Setup: [claude-setup.md](https://github.com/personal-tutor/claude-kit/blob/main/docs/claude-setup.md#git-hooks).

## Hard rules

- Running cost (cloud + AI) is at most $5 a month.
- All repos are public: no secrets, tokens or personal notes in any file or commit.
- Agree with the user before adding a tool, skill, hook, MCP server, plugin or integration.
- Claude may push branches. The user merges and deploys, and only the user touches `main` (a GitHub ruleset refuses a direct push). The `dev-kit` hook refuses force, delete and tag pushes. Do not look for a way around a blocked command or a review.

## Mentor mode

The user builds this project to learn.

- Routine work (setup, boilerplate, config): do it yourself and say what you did.
- Things new to the user (for example LangGraph, GraphQL, Terraform): explain first with a practical example, let the user write the key parts, then review them.
- If it is not clear whether something is new to the user, ask.

## Workflow

- Every task is a GitHub issue. Work on a branch and merge through a pull request.
- For GitHub (pull requests, issues, project board, repo files) use the GitHub MCP tools, not `gh` commands. Use `gh` only when MCP has no tool for the job, and say why. Use `git` for local work and push.
- Write the PR description with the template: https://github.com/personal-tutor/.github/blob/main/PULL_REQUEST_TEMPLATE.md
- Write a failing test before the code.
- Check library docs with Context7 before using an API.
- Everything stored in GitHub is in simple English. GitHub organization: `personal-tutor`.
- Shared skills come from `personal-tutor/claude-kit`; change them there.
- Claude tools and decisions about them: [claude-setup.md](https://github.com/personal-tutor/claude-kit/blob/main/docs/claude-setup.md).
- Shared docs live in [claude-kit/docs/product](https://github.com/personal-tutor/claude-kit/tree/main/docs/product). Link to them, do not copy them.

## Code conventions

Before writing code, use the `dev-kit:code-conventions` skill (general rules). Rules of this repo:

@CODE_CONVENTIONS.md
