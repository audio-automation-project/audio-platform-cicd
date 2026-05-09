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
- Reusable validation workflows are intended to be called by product repos (for example `audio-library-automation-bot` invokes `validate-backend.yml` with the default `working-directory` `.`, i.e. the backend repo root where `pom.xml` lives).
- `validate-backend` accepts an optional `working-directory` input when the checkout root is not the Maven module (umbrella or monorepo layouts); pass the path to the directory that contains the **reactor** or module `pom.xml`.
- If `working-directory` contains `audio-library-shared/pom.xml`, the workflow treats the tree as a **monorepo**: it runs a **matrix** of `mvn -B -pl <module> -am test` for shared, acquisition, production, distribution, and automation-bot. Otherwise it runs a single `mvn -B test` at that directory (legacy single-module checkout).
- Deploy workflow is manual and gated by environment protections.
