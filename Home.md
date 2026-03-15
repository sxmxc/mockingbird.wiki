# Mockingbird Wiki

Mockingbird is a Docker-first platform for defining, serving, and documenting configurable mock APIs. This wiki is the practical handbook for users and developers who want to run the stack, use the admin studio, understand the mock API surface, and deploy the system.

The canonical documentation still lives in the main repository:

- [README](https://github.com/sxmxc/mockingbird/blob/main/README.md)
- [docs/ directory](https://github.com/sxmxc/mockingbird/tree/main/docs)

Use this wiki as the guided front door, not as a separate competing source of truth.

## Start Here

- New to the project: [Getting Started](Getting-Started)
- Running or contributing locally: [Development Setup](Development-Setup)
- Using the admin studio: [Admin UI](Admin-UI)
- Understanding the live API and spec: [Mock API and OpenAPI](Mock-API-and-OpenAPI)
- Deploying or checking release automation: [Deployment and CI/CD](Deployment-and-CI-CD)
- Need help fast: [Troubleshooting](Troubleshooting)

## Main Surfaces

After a local startup, these are the main places to visit:

- Public API landing page: `http://localhost:8000`
- Alternate public landing route: `http://localhost:8000/api`
- OpenAPI JSON: `http://localhost:8000/openapi.json`
- FastAPI docs: `http://localhost:8000/docs`
- Admin dashboard: `http://localhost:3000`

## What Mockingbird Gives You

- Database-driven mock endpoints backed by Postgres
- A private admin dashboard for endpoint settings and schema editing
- Live OpenAPI generation from the active endpoint catalog
- A public landing page and reference feed that stay aligned with the live catalog
- Schema-driven response generation with fixed, random, and mocking-style output modes
- Docker-first local development and GHCR-ready runtime images
