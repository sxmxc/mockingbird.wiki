# Development Setup

This page covers the local developer workflow beyond the quickstart path.

## Supported Local Runtimes

- Docker-first workflow: recommended for most contributors
- Node.js `24+` for local frontend-only work
- Python `3.12+` for local backend-only work

The repo also includes `.node-version` and `.python-version` files for runtime managers such as `nvm`, `mise`, or `asdf`.

## Docker-First Workflow

Mockingbird is designed to run cleanly through Docker Compose.

```sh
cp .env.example .env
make up
```

Helpful notes:

- Local Compose builds the Dockerfiles' `dev` targets, not the production `runtime` targets.
- API startup runs `alembic upgrade head` automatically.
- The frontend keeps `node_modules` in a Docker volume so bind mounts do not hide installed dependencies.
- Frontend startup refreshes that dependency volume when `package-lock.json` changes.

## Common Commands

```sh
make up
make down
make seed
make test
make lint
```

What they do:

- `make up`: starts the full stack with Docker Compose
- `make down`: stops services and removes named volumes
- `make seed`: runs migrations and loads the sample catalog
- `make test`: runs backend tests in Docker
- `make lint`: runs backend formatting checks and frontend linting in Docker

## Frontend Checks

If you want to run the frontend checks directly:

```sh
docker compose run --rm admin-web npm run lint
docker compose run --rm admin-web npm run test
docker compose run --rm admin-web npm run build
```

## Backend-Only Local Development

```sh
cd apps/api
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Use this when you only need backend iteration outside the containerized workflow.

## Frontend-Only Local Development

```sh
cd apps/admin-web
npm install
npm run dev
```

If you access the frontend through a hostname other than `localhost`, set `FRONTEND_ALLOWED_HOSTS` in `.env`.

## Runtime Images

Mockingbird also has production-style Docker targets:

- API runtime image: starts with `sh ./start.prod.sh`
- Admin runtime image: serves the built SPA with Nginx and proxies `/api` to `API_UPSTREAM`

Local Compose uses the `dev` targets for hot reload. CI and release workflows validate and publish the `runtime` targets.

## Vuetify MCP

The repo root includes a `.mcp.json` config for the hosted Vuetify MCP server, and the frontend package exposes:

```sh
cd apps/admin-web
npm run mcp:vuetify
npm run mcp:vuetify:http
```
