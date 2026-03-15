# Deployment and CI/CD

This page covers how Mockingbird is validated in GitHub Actions and how the runtime images are published and consumed.

## Workflow Overview

Two GitHub Actions workflows matter most:

- `CI`
- `Container Images`

## CI Workflow

The `CI` workflow runs on:

- pushes to `main`
- pull requests

It currently validates:

- backend tests on Python `3.12`
- frontend `npm ci`, `npm run lint`, `npm run test`, and `npm run build` on Node `24`
- a Docker Compose smoke test

The workflows also opt into `FORCE_JAVASCRIPT_ACTIONS_TO_NODE24=true` so JavaScript-based GitHub actions are exercised on the Node 24 runtime path.

## Image Workflow

The `Container Images` workflow:

- validates runtime-image builds on pull requests
- publishes multi-arch `linux/amd64` and `linux/arm64` images on `main` and `v*` tags

Published image names:

- `ghcr.io/sxmxc/mockingbird-api`
- `ghcr.io/sxmxc/mockingbird-admin-web`

## Tag Strategy

Release tags such as `v1.2.3` publish:

- `1.2.3`
- `1.2`
- `1`
- `latest`

Default-branch builds publish:

- `main`
- `edge`
- `sha-<short-sha>`

## Runtime Images vs Local Dev Images

Local Compose uses the Dockerfiles' `dev` targets so the backend can run with reload and the frontend can use the Vite dev server.

Published images use the `runtime` targets:

- API runtime image: production startup path plus migration/bootstrap support
- Admin runtime image: built SPA served by Nginx, with `/api` proxied to `API_UPSTREAM`

## Standalone Compose Deployment

If you want to run Mockingbird from published images without a full source checkout, start from:

- `deploy/docker-compose.ghcr.yml`
- `deploy/.env.ghcr.example`

Those files are in the main repository:

- [deploy/docker-compose.ghcr.yml](https://github.com/sxmxc/mockingbird/blob/main/deploy/docker-compose.ghcr.yml)
- [deploy/.env.ghcr.example](https://github.com/sxmxc/mockingbird/blob/main/deploy/.env.ghcr.example)

The example defaults to:

```sh
IMAGE_TAG=edge
```

For real deployments, pin an explicit release tag instead.

## Build Metadata and Provenance

Published image runs also emit metadata artifacts and provenance/SBOM information so tags and digests are easier to inspect in GitHub Actions.
