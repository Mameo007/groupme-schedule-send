# Architecture

**Project:** Tickpost

---

Decisions that apply to more than one use case. The overall design is in the [README](../../README.md), and the requirements are in the [SRS](../software-requirements-specification.md). A use case design links here and does not repeat this document. When a design changes something here, it updates this document in the same pull request.

## Folder layout

Entries marked *(later)* are created by the use case that first needs them.

```text
app/                    Backend (Python package)
  main.py               create_app(): puts the application together
  config.py             Settings, read from environment variables
  security.py           Response headers and request logging, for every response
  pages.py              Serves the pages and assets, and redirects /login
  scheduling/           (later) MSG: endpoint, validation and model
  sending/              (later) SND: the Scheduler
frontend/
  index.html            Landing page
  setup.html            Setup Page
  css/site.css
  js/setup.js           Setup Page entry point: connects the steps
  js/groupme.js         Holds the Access Token and makes every GroupMe call
  js/login.js           AUTH step
migrations/             (later) Alembic
tests/
  app/                  Backend tests, one file per module in app/
  browser/              Playwright tests of the real pages
```

`sending` may import from `scheduling`, never the other way around. Each Setup step gets its own JavaScript module, and `setup.js` connects them.

## Tools

- Python 3.12, managed with `uv` (`pyproject.toml` and `uv.lock`).
- Runtime dependencies: `fastapi`, `uvicorn`, `pydantic-settings`. PostgreSQL access and `httpx` as a runtime dependency arrive with the use cases that need them.
- Test dependencies: `pytest`, `httpx` (used by FastAPI's test client), `pytest-playwright`.
- Playwright tests run in Chromium until OI-12 decides the supported browsers.
- The app always starts through the factory: `uvicorn --factory app.main:create_app`.
- `docker compose up` starts everything. It contains only the app until `UC-MSG-schedule-message` adds PostgreSQL.
- Local development uses plain HTTP, except to test the real GroupMe login. GroupMe accepts only HTTPS callback URLs, so that test uses `docker compose -f compose.yaml -f compose.https.yaml up`, which serves `https://localhost:8000` with a self-signed certificate from `certs/`. The certificate and key are never committed or copied into the image. `HTTPS_ONLY` stays `false`, because an HSTS header would make the browser force HTTPS on every localhost port.

## Configuration

`app/config.py` has one `Settings` class (`pydantic-settings`) that reads environment variables. A missing or invalid value without a default stops the app at startup.

| Variable | Default | Meaning |
|---|---|---|
| `GROUPME_CLIENT_ID` | none, required, not blank | The client ID of the app registered at dev.groupme.com. Differs between development and production. |
| `HTTPS_ONLY` | `true` | Sends the HSTS header. Set to `false` only for local development. |

`env.example` lists every variable. It isn't called `.env.example` because the agent settings deny reading files that match `.env.*`.

## Security on every response

`app/security.py` wraps the whole application, outside FastAPI, so that it also covers error responses and static files. New routes need no extra work.

| Header | Value |
|---|---|
| `Content-Security-Policy` | `default-src 'none'; script-src 'self'; style-src 'self'; img-src 'self'; connect-src 'self' https://api.groupme.com; base-uri 'none'; form-action 'none'; frame-ancestors 'none'` |
| `Referrer-Policy` | `no-referrer` |
| `X-Content-Type-Options` | `nosniff` |
| `Strict-Transport-Security` | `max-age=31536000`, only when `HTTPS_ONLY` is true |

The CSP means no inline scripts, no inline styles and no `style` attributes. Forms are submitted by JavaScript with `fetch`.

FastAPI's interactive documentation pages (`/docs`, `/redoc`) are turned off because they load third-party scripts. `/openapi.json` stays available as the API reference.

The Backend never sends CORS headers (`SEC-api-same-origin`).

## Logging

- Uvicorn's access log is turned off in code, because it includes query strings. `app/security.py` writes one line for each request to the `app.requests` logger instead: method, path without the query string, and status.
- Never log a query string, a request body, a request header, an Access Token or a Bot ID.
- The hosting platform and any proxy must meet the same rule (`SEC-callback-not-logged`). Check this before choosing a host (`OE-hosting-platform`).

## API errors

JSON endpoints return errors in one format:

```json
{"error": {"code": "send_time_in_past", "message": "The Send Time must be in the future."}}
```

`code` is stable and used by the frontend. `message` is a sentence that can be shown to the User. FastAPI's default validation error repeats the submitted input, which could contain a Bot ID, so the first use case with an endpoint (`UC-MSG-schedule-message`) must replace that handler. The pages in `app/pages.py` have no JSON errors.

## Frontend rules

- Plain ES modules loaded with `<script type="module">`. No build step and no third-party scripts.
- Only `groupme.js` holds the Access Token. It exports functions that call GroupMe, and never the token.
- Put text on the page with `textContent`, never `innerHTML` (`SEC-escape-groupme-data`).
- Links on the Setup Page that lead away from Setup open in a new tab with `rel="noopener noreferrer"`, because leaving the page discards the Access Token.
