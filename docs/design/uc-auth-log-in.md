# Design: UC-AUTH-log-in

**Status:** Approved 2026-12-28
**Covers:** `UC-AUTH-log-in`, and from section 3 of the implementation status: `UI-landing`, `UI-not-endorsed`, `UI-groupme-tos-consent`
**Depends on:** [architecture.md](architecture.md). No other use case.

Not included: `UI-powered-by-groupme` (OI-24), `UI-privacy-policy` (OI-8), and the app's name (OI-23).

## Approach

The Backend serves two static pages: the landing page at `/` and the Setup Page at `/setup`, which is the registered callback URL. `/login` redirects to GroupMe with the client ID from the configuration. On the Setup Page, `login.js` takes the Access Token from the URL, cleans the URL, and hands the token to `groupme.js`. That module keeps the token private: other code can ask it to call GroupMe but cannot read the token.

GroupMe returns the token in the query string, so the browser's request for `/setup` carries it to the Backend. This can't be avoided with GroupMe's flow. The Backend therefore never reads, logs or stores that query string.

## Flow

```mermaid
sequenceDiagram
  actor U as User
  participant L as Landing page
  participant B as Backend
  participant O as GroupMe OAuth
  participant S as Setup Page
  participant A as GroupMe API
  U->>L: Step 1: choose "Log in with GroupMe"
  L->>B: Step 2: GET /login
  B-->>O: Step 2: 302 to the authorization page
  U->>O: Step 3: sign in and authorize
  O->>B: Step 4: redirect to GET /setup?access_token=...
  Note over B: Ignores the query string and logs only the path
  B-->>S: setup.html
  S->>S: Step 5: read the token, clean the URL
  alt No token (4a)
    S-->>U: Login step, with a link to the landing page
  else Token
    S->>A: Step 6: GET /v3/users/me with X-Access-Token
    alt 200
      A-->>S: Profile
      S-->>U: Step 7: name and Done
      S->>S: Step 8: onLoggedIn(user)
    else 401 (6a)
      S->>S: Discard the token
      S-->>U: Login failed, with a link to the landing page
    else Any other failure or timeout (6b)
      S-->>U: GroupMe is unavailable, with Retry
    end
  end
  U->>S: Done (7a)
  S->>S: Discard the token
  S->>L: Show the landing page
```

## Files

All are new.

| File | Purpose | Requirements |
|---|---|---|
| `frontend/js/groupme.js` | Holds the Access Token and calls GroupMe | `SEC-token-browser-only`, `FR-AUTH-revoked-token`, `SI-groupme-users`, `SI-groupme-unavailable` |
| `frontend/js/login.js` | The login step: URL, verification, retry, Done | `FR-AUTH-read-token`, `FR-AUTH-verify-token`, `FR-AUTH-done`, `UI-logged-in-as`, `SEC-escape-groupme-data`, `SI-groupme-oauth` |
| `app/security.py` | Response headers and safe request logging | `SEC-callback-not-logged`, `SEC-referrer-policy`, `SEC-content-security-policy`, `SEC-https-only` |
| `app/pages.py` | `/`, `/setup`, `/login`, `/css`, `/js` | `FR-AUTH-oauth-redirect`, `SI-groupme-oauth`, `SEC-callback-not-logged` |
| `app/config.py` | `Settings` | `FR-AUTH-oauth-redirect` |
| `app/main.py` | `create_app` | none |
| `app/__init__.py` | Makes `app` a package. Empty. | none |
| `frontend/js/setup.js` | Starts the login step; placeholder for step 8 | none |
| `frontend/index.html` | Landing page | `UI-landing`, `UI-not-endorsed`, `UI-groupme-tos-consent` |
| `frontend/setup.html` | Setup Page | `UI-logged-in-as`, `UI-not-endorsed` |
| `frontend/css/site.css` | Styling for both pages, usable on a phone | none |
| `pyproject.toml`, `uv.lock` | Dependencies and `pytest` configuration | none |
| `Dockerfile`, `compose.yaml`, `env.example` | Running the app | `MNT-compose-up` (in part) |
| `compose.https.yaml` | Local HTTPS, only for testing the real GroupMe login | `CO-groupme-registration` (in part) |
| `.gitignore`, `.dockerignore` | Ignore `.env`, `certs/`, `.DS_Store`, `.venv`, caches and test output. Also stop tracking the committed `.DS_Store`. | none |
| `tests/conftest.py`, `tests/app/test_config.py`, `tests/app/test_pages.py`, `tests/app/test_security.py`, `tests/browser/test_login.py` | See Tests | none |

## Interfaces and data

### Backend

`create_app(settings: Settings | None = None)` returns the ASGI application. Without an argument it reads the settings from the environment. It creates the FastAPI app, adds the pages, and wraps the result in the middleware from `security.py`. Create FastAPI with `docs_url=None`, `redoc_url=None` and `redirect_slashes=False`.

| Route | Response |
|---|---|
| `GET /` | `index.html` |
| `GET /setup` and `GET /setup/` | `setup.html` with `Cache-Control: no-store`. The handler takes no parameters. |
| `GET /login` | `302` to `https://oauth.groupme.com/oauth/authorize?client_id=<GROUPME_CLIENT_ID, URL-encoded>`, with `Cache-Control: no-store` |
| `GET /css/*`, `GET /js/*` | Static files with `Cache-Control: no-cache` |

There are no JSON endpoints and no database.

`security.py`:

- `SecurityMiddleware(app, https_only: bool)`: a plain ASGI middleware that adds the headers listed in the architecture document and writes the log line. It must not use `scope["query_string"]`. It writes the path with `repr()`, because a decoded path can contain line breaks. If the application raises before responding, it logs status 500 and re-raises.
- `configure_logging()`: disables the `uvicorn.access` logger and sends the `app` logger to standard error at level INFO. `create_app` calls it. This works however Uvicorn is started, because Uvicorn sets up its own logging before it loads the application.

### `groupme.js`

The token is a module-level variable that is not exported.

| Export | Behavior |
|---|---|
| `setAccessToken(token)` | Keeps the token. |
| `clearAccessToken()` | Discards the token and aborts requests in progress. Safe to call more than once. |
| `hasAccessToken()` | Returns a boolean. |
| `getCurrentUser()` | Calls `GET https://api.groupme.com/v3/users/me` and resolves to `{ name }`. Drops the rest of the profile, which includes an email address and phone number. |
| `UnauthorizedError` | GroupMe rejected the token. It has already been discarded. |
| `UnavailableError` | Any other failure. The token is kept. |
| `TokenDiscardedError` | The token was discarded before the call finished, or there was none. Callers do nothing. |

One private `request(path)` function makes every call, and later use cases extend it:

- It sends the token only in the `X-Access-Token` header, with `credentials: "omit"`, `cache: "no-store"`, `referrerPolicy: "no-referrer"` and `redirect: "error"`.
- It gives up after 10 seconds, including the time to read the body. Use `setTimeout` with an `AbortController`, so that Playwright's fake clock can test it.
- `401` discards the token and throws `UnauthorizedError`. Network errors, timeouts, every other status that is not 2xx, and a body that isn't the expected JSON throw `UnavailableError`.
- If the token has been discarded by the time the response arrives, it throws `TokenDiscardedError`, whatever the response was.
- A token with characters outside visible ASCII can't be sent in a header. It is treated as rejected (`UnauthorizedError`), because otherwise it would look like an outage that no retry can fix.

GroupMe wraps results as `{"response": {...}, "meta": {...}}`. A profile whose `response.name` is not a non-blank string is an `UnavailableError`. GroupMe answers a bad token with `401` and `{"meta":{"code":401,"errors":["unauthorized"]}}`, readable across origins (tested 2026-12-28).

### `login.js`

`startLogin({ onLoggedIn })` runs the login step. It calls `onLoggedIn({ name })` once, after the name is on the page (step 8).

1. Read `access_token` from the query string. If the URL has a query string or a fragment, replace it with `/setup` using `history.replaceState`. Only then call `setAccessToken`. A missing or empty value is 4a.
2. Verify the token and show one of these states:

| State | Shown | Text |
|---|---|---|
| `login` (4a) | Message, link to `/` | "Log in with GroupMe to schedule a message." Link: "Go to login" |
| `login` after a rejection (6a) | Message, link to `/` | "Login failed. GroupMe did not accept your login." Link: "Go to login" |
| `checking` | Message, Done | "Checking your GroupMe login…" |
| `unavailable` (6b) | Message, Retry, Done | "GroupMe is unavailable right now. You are still logged in, so you can try again." |
| `logged-in` | Name, Done, next step | "Logged in as <name>" |

3. **Done:** call `clearAccessToken()`, remove the name from the page, then `location.replace("/")`.
4. **`pagehide`:** call `clearAccessToken()`, remove the name, and go to the `login` state.

`login.js` exports `showLoginFailed()`, which later steps call when they catch `UnauthorizedError`. Messages appear in an `aria-live="polite"` element. Retry is disabled while a check is running.

`setup.js` calls `startLogin` and, in `onLoggedIn`, shows the placeholder "Choosing a Group is not available yet." `UC-BOT-choose-group` replaces it.

### Page content

- **Landing page:** the heading "Schedule a message for later"; what the app does; that messages appear in the Group under a Bot's name, not the User's; "By logging in, you agree to GroupMe's Terms of Service", linked to `https://groupme.com/terms`; and next to it the link "Log in with GroupMe" to `/login`.
- **Both pages:** the footer "This app is not built or endorsed by GroupMe." No app name and no GroupMe logo.
- **Setup Page:** a `<noscript>` message that Setup needs JavaScript.

## Decisions

| Decision | Rejected alternative | Why |
|---|---|---|
| `GET /login` redirects with a client ID from the environment | Commit the client ID in a JavaScript file | Development and production differ only in configuration, and the ID stays out of the repository. Visitors still see it in GroupMe's URL, so it is not a secret. |
| Only the landing page links to `/login`; the Setup Page links to `/` | A login link on the Setup Page | The Terms of Service notice always comes before logging in. |
| The token is private to `groupme.js` | Pass the token to each step | One file to review for `SEC-token-browser-only`, and no other code can leak it. |
| Turn off Uvicorn's access log in code | The `--no-access-log` flag | A deployment can forget a flag, and one forgotten flag logs every User's token. |
| Security headers on every response, outside FastAPI | Only on `/setup` | Covers error pages, and new routes can't miss them. |
| Serve `/setup` and `/setup/`, with slash redirects off | FastAPI's automatic redirect | The redirect would copy the token into another URL, and behind a proxy that URL could be plain HTTP. |
| `no-store` on `/setup` | Default caching | The browser cache would keep the URL with the token as its key. |
| Clear the token on `pagehide` | Rely on the page being destroyed | The browser can keep a page in memory and restore it, token included, with the Back button. |
| Only `401` discards the token | Discard on any error | An outage should not force the User to log in again (6b). |
| A self-signed certificate for local HTTPS | mkcert | No tool to install and no new certificate authority for the computer to trust. The browser warning is acceptable because only the test of the real login needs HTTPS. |
| Playwright with a fake GroupMe | Test JavaScript functions alone | Tests every extension in a real browser with the real CSP. |

`FR-AUTH-read-token` says the URL is cleaned "before making any request". The browser has to load the stylesheet and scripts first, so this means before any request made by the Setup Page's code. `Referrer-Policy: no-referrer` keeps the token out of those first requests.

The app can't redirect HTTP to HTTPS reliably without knowing the proxy in front of it, so the host does that. `SEC-https-only` stays In progress until `OE-hosting-platform` is settled.

## Review triage

| File | Level | Why | What to check |
|---|---|---|---|
| `frontend/js/groupme.js` | Security | Holds the token. Every later Setup step depends on it. | The token is never exported, logged or put in a URL. Only `401` discards it. A late response after Done is ignored. |
| `frontend/js/login.js` | Security | Handles the callback URL and data from GroupMe | The URL is cleaned before the token is used. The name is set with `textContent`. Done and `pagehide` discard the token. |
| `app/security.py` | Security | Headers and logging for the whole Backend | The query string is never used. Uvicorn's access log is off. The CSP matches the architecture document. |
| `app/pages.py` | Security | Receives the request that contains the token | `/setup` ignores the query string and sends `no-store`. |
| `app/config.py` | Foundation | Every feature reads its settings here | Missing values stop startup. `HTTPS_ONLY` defaults to true. |
| `app/main.py` | Foundation | Every feature is added here | The middleware wraps everything. Slash redirects and documentation pages are off. |
| `frontend/setup.html`, `frontend/index.html`, `frontend/css/site.css`, `frontend/js/setup.js` | Skim | Static text, styling and wiring | The Terms of Service notice is next to the login link. |
| `pyproject.toml`, `uv.lock`, `Dockerfile`, `compose.yaml`, `compose.https.yaml`, `env.example`, ignore files | Skim | Setup, easy to see when wrong | No secrets are committed, including the key in `certs/`. |

## Tests

Browser tests start the real app on a free local port and intercept `https://api.groupme.com/**` with Playwright's `page.route`. Fake responses need `Access-Control-Allow-Origin: *`. Playwright can't intercept the target of a server redirect, so browser tests open `/setup?access_token=...` directly, and the redirect itself is tested in `test_pages.py`.

| Covers | Test | Where |
|---|---|---|
| Main scenario, steps 1–2 | The landing page's login link goes to `/login`; `/login` returns `302` to GroupMe's authorization page with the URL-encoded client ID | `test_login.py`, `test_pages.py` |
| Main scenario, steps 4–8 | With a valid token, the page shows the name, Done and the next step, and the request carried the token in `X-Access-Token` | `test_login.py` |
| 3a, 4a | `/setup` with no token, or an empty one, shows the login step with a link to `/`, and calls GroupMe zero times | `test_login.py` |
| 6a, `FR-AUTH-revoked-token` | `401` shows the login-failed message, and no more calls are made. The same for a token with characters that can't be sent. | `test_login.py` |
| 6b, `SI-groupme-unavailable` | A network error, a `500`, a malformed body, and 10 seconds without a response (fake clock) each show the unavailable message; Retry then succeeds with the same token | `test_login.py` |
| 7a, `FR-AUTH-done` | Done shows the landing page; Back shows the login step. Done during a check ignores the late response. | `test_login.py` |
| `FR-AUTH-read-token` | When GroupMe is called, the page URL is already `/setup`; Back never returns to a URL with the token | `test_login.py` |
| `SEC-token-browser-only` | After login, cookies, `localStorage`, `sessionStorage` and IndexedDB are empty, and no request to the Backend except the callback contains the token in its URL, headers or body | `test_login.py` |
| `pagehide` | After a `pagehide` event, the name is gone and the login step is shown | `test_login.py` |
| `SEC-escape-groupme-data` | A name containing `<img src=x onerror=...>` appears as text and creates no element | `test_login.py` |
| `SEC-callback-not-logged` | Start Uvicorn as a separate process with `--access-log`, request `/setup?access_token=<marker>`, and check that the output has the path but not the marker | `test_security.py` |
| `SEC-content-security-policy`, `SEC-referrer-policy` | Exact headers on `/`, `/setup`, `/js/login.js`, a 404 and a 500 | `test_security.py` |
| The CSP in use | The browser reports no CSP violations during login, and an injected inline script does not run | `test_login.py` |
| `SEC-https-only` (in part) | HSTS is sent when `HTTPS_ONLY` is true and not when it is false | `test_security.py` |
| Caching and slashes | `/setup` and `/setup/` both return `200` with `no-store`, and neither redirects | `test_pages.py` |
| Settings | A missing or blank `GROUPME_CLIENT_ID` stops startup; `HTTPS_ONLY` defaults to true | `test_config.py` |
| `UI-landing`, `UI-groupme-tos-consent`, `UI-not-endorsed` | The texts and links are on the pages that need them | `test_login.py` |

**By hand:**

- With `docker compose up`, open `http://localhost:8000/setup?access_token=<your own token from dev.groupme.com>`. Check that your GroupMe name appears and the address bar shows only `/setup`. This puts the token in your browser history, so delete that entry afterwards.
- Before deleting it, search the browser's history list for `access_token`, and record the result in OI-26.
- After logging in, choose Done and press Back: the login step appears, not your name.
- Both pages are readable on a phone-sized screen.
- With local HTTPS (see Build order) and the development app's client ID in `.env`: the full login through GroupMe, starting at `https://localhost:8000/`, including declining. Record in OI-25 whether the redirect works, and record what GroupMe does when the User declines.

## Build order

1. `pyproject.toml`, `uv.lock`, `.gitignore`, `app/__init__.py`: the minimum needed to run tests
2. `app/config.py`, `app/security.py`, `app/pages.py`, `app/main.py`, with their tests
3. `frontend/js/groupme.js` and `frontend/js/login.js`, with their browser tests. They need a minimal `setup.html`, `index.html` and `setup.js` as stubs.
4. **Stop for review.**
5. The final `index.html`, `setup.html`, `site.css` and `setup.js`, with the page content tests
6. `Dockerfile`, `compose.yaml`, `compose.https.yaml`, `env.example`, `.dockerignore`

Compose sets `HTTPS_ONLY=false` and `GROUPME_CLIENT_ID=${GROUPME_CLIENT_ID:-not-registered}`, so the app starts before it is registered. Only the redirect to GroupMe then fails.

`compose.https.yaml` mounts `certs/` read-only and adds `--ssl-certfile` and `--ssl-keyfile` to the Uvicorn command. It changes nothing else, so `docker compose up` alone still uses plain HTTP. Create the certificate once:

```sh
mkdir -p certs
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost" \
  -keyout certs/localhost-key.pem -out certs/localhost.pem
```

## Changes made during implementation

None yet.
