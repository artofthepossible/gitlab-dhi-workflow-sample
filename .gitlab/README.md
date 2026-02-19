# GitLab CI/CD Pipelines

This directory contains GitLab CI/CD pipeline configurations converted from
[artofthepossible/foundry-of-trust](https://github.com/artofthepossible/foundry-of-trust)
GitHub Actions workflows.

## Pipelines

| File | Source workflow | Trigger |
|---|---|---|
| `/.gitlab-ci.yml` | `build-scout-hub.yaml` | Push to `main`, tag push, MR |
| `.gitlab/pipelines/dhi-digestabot.yml` | `dhi-digestabot.yaml` | Weekly schedule / manual |
| `.gitlab/pipelines/ai-code-review.yml` | `cagent-analysis.yaml` | New MR |

## Setup

### 1. CI/CD Variables

Configure these in **Settings → CI/CD → Variables**:

| Variable | Description |
|---|---|
| `ORGANIZATION` | Docker Hub org namespace (e.g. `demonstrationorg`) |
| `IMAGE_NAME_VAR` | Docker image name (e.g. `foundry-of-trust`) |
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_HUB_TOKEN` | Docker Hub access token (read/write) |
| `DOCKER_HUB_USERNAME` | Docker Hub username (used by digestabot) |
| `GITLAB_TOKEN` | GitLab PAT with `api` + `write_repository` scopes (replaces `KUFULI_TOKEN`) |
| `ANTHROPIC_API_KEY` | Anthropic API key for AI code-review jobs |

### 2. Scheduled Pipeline (digestabot)

In **Settings → CI/CD → Schedules**, create:

- **Description:** DHI Base Image Digest Update
- **Interval:** `0 0 * * 0` (Sundays at midnight UTC)
- **Target branch:** `main`

### 3. Runner tags

Jobs use the `docker` tag. Ensure your runners are tagged accordingly, or remove the `tags:` block to use any available runner.

## GitHub Actions → GitLab CI mapping

| GitHub Actions | GitLab CI/CD |
|---|---|
| `secrets.*` | CI/CD Variables |
| `KUFULI_TOKEN` | `GITLAB_TOKEN` |
| `cache-from/to: type=gha` | `type=registry` cache |
| `github/codeql-action/upload-sarif` | `artifacts.reports.container_scanning` |
| `on: schedule: cron:` | Scheduled Pipeline |
| `on: workflow_dispatch` | Run pipeline (web trigger) |
| `step-security/harden-runner` | N/A (not needed on GitLab runners) |
| `pull_request` | `merge_request_event` |
| `push.branches: [main]` | `$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH` |
