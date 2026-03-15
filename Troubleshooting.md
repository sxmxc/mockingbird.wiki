# Troubleshooting

This page collects the most common local setup and runtime issues.

## Ports `8000` or `3000` Are Already In Use

Another local checkout or service is probably already bound to the API or admin port.

What to do:

- stop the other stack, or
- change your local port mapping before starting this checkout

If `make up` fails partway through and you want a clean restart:

```sh
make down
make up
```

## The Admin UI Loads but Looks Stale

If Docker is still serving an older frontend bundle after a UI change:

```sh
docker compose up -d --build admin-web
```

Then refresh the browser.

## The Frontend Is Not Reachable Through a Remote Hostname

Add the hostname to `FRONTEND_ALLOWED_HOSTS` in `.env`.

Example:

```sh
FRONTEND_ALLOWED_HOSTS=localhost,127.0.0.1,docker01.example.internal
```

When the frontend runs in Docker, keep:

```sh
FRONTEND_DEV_PROXY_TARGET=http://api:8000
```

## You Need a Completely Fresh Local Reset

`make down` removes the named Docker volumes used by the project.

```sh
make down
make up
make seed
```

Use this if you want to rebuild the database and frontend dependency state from scratch.

## The Catalog Is Empty

The stack may be healthy, but the sample catalog has not been loaded yet.

Run:

```sh
make seed
```

## The Admin Login Does Not Work

Check your local `.env` values:

- `ADMIN_USERNAME`
- `ADMIN_PASSWORD`

The defaults from `.env.example` are:

- `admin`
- `admin123`

## OpenAPI Looks Out of Date

The OpenAPI document is generated from the active endpoint catalog in the database.

If the spec looks stale:

- confirm the endpoint is enabled
- save the latest changes in the admin UI
- reload `http://localhost:8000/openapi.json`

## Frontend or Compose State Feels Drifted

The project is designed to be Docker-first. If host-side installs or old container state are causing confusion, return to the default path:

```sh
make down
cp .env.example .env
make up
make seed
```
