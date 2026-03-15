# Getting Started

This page is the fastest path from a fresh clone to a usable local Mockingbird stack.

## Prerequisites

- Docker Desktop or another working Docker engine
- A local checkout of `sxmxc/mockingbird`

If you want to run parts of the stack outside Docker later, see [Development Setup](Development-Setup).

## 1. Clone the Repository

```sh
git clone git@github.com:sxmxc/mockingbird.git
cd mockingbird
```

## 2. Create Your Local Environment File

```sh
cp .env.example .env
```

The defaults are ready for local development. The admin login from `.env.example` is:

- Username: `admin`
- Password: `admin123`

## 3. Start the Stack

```sh
make up
```

This starts:

- Postgres
- The FastAPI backend
- The Vue + Vuetify admin dashboard

## 4. Open the Product Surfaces

- Public landing page: `http://localhost:8000`
- Public landing page alias: `http://localhost:8000/api`
- OpenAPI JSON: `http://localhost:8000/openapi.json`
- FastAPI docs: `http://localhost:8000/docs`
- Admin dashboard: `http://localhost:3000`

## 5. Load Sample Endpoints

If you want a ready-made catalog to explore, seed the database:

```sh
make seed
```

This loads the sample endpoint catalog used throughout the project docs and UI.

## Common First Tasks

- Want to browse and edit endpoints: go to [Admin UI](Admin-UI)
- Want to run local checks or work outside Docker: go to [Development Setup](Development-Setup)
- Want to understand how the live mock routes and OpenAPI spec are produced: go to [Mock API and OpenAPI](Mock-API-and-OpenAPI)
- Hit a local setup snag: go to [Troubleshooting](Troubleshooting)

## Remote Host Access

If you open the frontend through a remote hostname or internal DNS name, add it to `FRONTEND_ALLOWED_HOSTS` in `.env`.

When the frontend runs in Docker, keep:

```sh
FRONTEND_DEV_PROXY_TARGET=http://api:8000
```
