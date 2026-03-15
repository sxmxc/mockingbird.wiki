# Admin UI

The admin UI is the private workspace for creating, editing, previewing, and organizing Mockingbird endpoints.

## Sign In

The admin surface lives at:

- `http://localhost:3000`

The backend uses Basic Auth for v1. The default local credentials from `.env.example` are:

- Username: `admin`
- Password: `admin123`

If you use the remember-me option, the UI keeps those credentials available across browser restarts. Without remember-me, the session stays scoped to the current browser session.

## Main Screens

### Login

- Dedicated sign-in flow
- Friendly onboarding copy
- Session restore handling

### Catalog and Settings

- Browse the endpoint catalog
- Search and filter by route metadata
- Create new endpoints
- Edit core endpoint settings such as method, path, summary, category, status, auth mode, latency, error rate, and seed behavior
- Duplicate an existing endpoint into a prefilled disabled copy for safe iteration

### Schema Studio

- Dedicated request and response schema builder route
- Drag schema nodes from the palette into the canvas
- Edit node details from the left-side inspector
- Use the generated preview rail to see the current response output shape
- Save the schema without crowding the main endpoint settings form

### Preview

- Preview requests hit the public mock route directly
- This keeps the preview aligned with real backend routing and response generation

## Practical Workflow

1. Sign in to the admin dashboard.
2. Open an existing endpoint or create a new one.
3. Configure endpoint metadata and runtime behavior in the settings page.
4. Open the schema studio when you need to design request or response payloads.
5. Preview and refine the result.
6. Save changes and test the public route or OpenAPI output.

## Good to Know

- The endpoint catalog is a bounded rail on desktop, so long endpoint lists do not push the editor down the page.
- The settings page and schema studio are intentionally separate to keep editing focused.
- Response nodes can be fixed, true-random, or mocking-random per field.
- Semantic mock value types such as `id`, `email`, `name`, `price`, and `long_text` help generated values stay context-aware.

## Admin API Used by the Frontend

The admin frontend talks to the backend under `/api/admin`:

- `GET /api/admin/endpoints`
- `GET /api/admin/endpoints/{id}`
- `POST /api/admin/endpoints`
- `PUT /api/admin/endpoints/{id}`
- `DELETE /api/admin/endpoints/{id}`
- `POST /api/admin/endpoints/preview-response`
