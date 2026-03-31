# Audio Platform CI/CD Control

Central repository for CI/CD standards, reusable workflow templates, and deployment orchestration for active platform repositories.

## Managed Repositories

- `audio-library-automation-bot`
- `audio-silence-service`
- `audio-frontend`

## Workflow Set

- `validate-backend.yml`
- `validate-silence-service.yml`
- `validate-frontend.yml`
- `deploy.yml`

## Security Baseline

- Least-privilege `permissions` in workflows
- Protected environments for deploy jobs
- Manual approval gates for higher environments
- Pin third-party actions by full commit SHA before production rollout

## Current State

- Workflow actions are pinned to full commit SHAs.
- Reusable validation workflows are intended to be called by product repos.
- Deploy workflow is manual and gated by environment protections.
