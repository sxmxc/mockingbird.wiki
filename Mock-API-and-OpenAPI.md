# Mock API and OpenAPI

Mockingbird stores endpoint definitions in Postgres and uses that live catalog to drive three public surfaces at once:

- the mock API routes themselves
- the branded public landing page and reference feed
- the OpenAPI document

## Source of Truth

The backend is the source of truth.

Each endpoint definition includes fields such as:

- name and slug
- HTTP method and path
- category, tags, summary, and description
- request schema
- response schema
- enabled/disabled state
- auth mode
- latency and error simulation controls
- deterministic `seed_key`

## How Public Routes Work

When a request hits the public API, the backend:

1. Matches the method and path against the active endpoint catalog
2. Applies runtime settings such as enablement, auth mode, latency, and error rate
3. Generates a response from the stored `response_schema`

## Response Generation

Responses are generated directly from `response_schema`.

Supported authoring modes include:

- `fixed`: return the configured literal value
- `generate`: return type-correct random values
- `mocking`: return type-correct values with a more playful Mockingbird tone

Response schemas can also use semantic mock types such as:

- `id`
- `email`
- `name`
- `first_name`
- `price`
- `long_text`

## OpenAPI

The public OpenAPI document lives at:

- `http://localhost:8000/openapi.json`

It is generated dynamically from the active endpoint catalog, which means the published spec stays aligned with the live routes.

High-level mapping:

- `method` and `path` become OpenAPI path operations
- `summary` and `description` become operation metadata
- `request_schema` becomes the request body for body-based routes
- `response_schema` becomes the response schema after internal builder/generator keys are stripped

Internal schema-builder keys such as `x-mock` and `x-builder` are removed before the public document is published.

## Public Reference Feed

The public reference feed lives at:

- `http://localhost:8000/api/reference.json`

It powers the public landing page reference table and exposes sanitized endpoint metadata plus generated samples.

For body routes such as `POST`, `PUT`, and `PATCH`, the feed can include:

- `sample_request`
- `sample_response`

That lets the public reference show both the body to send and the response to expect.

## Related Pages

- Want to build or edit the schemas that drive this behavior: [Admin UI](Admin-UI)
- Want to run the stack locally and inspect the live surfaces: [Getting Started](Getting-Started)
