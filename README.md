# GroupMe Scheduled-Send Web App

## The Problem

GroupMe's API has no native way to schedule a message to send later — no `scheduled_at` field, no delayed-send endpoint. If you want a message to go out at a future time, you have to build that entirely yourself: store the message and send time somewhere, then fire it later.

## The Core Design Decision

GroupMe gives you two ways to send a message programmatically:

1. **Messages API** — impersonate the actual user
2. **Bots API** — post as a bot

Impersonating the user means storing their OAuth access token until the scheduled send fires. That token is a key to the user's whole GroupMe account, and as far as we know it does not expire on its own. Keeping it around is a real liability.

The Bots API sidesteps this: once a bot exists for a group, sending through it only requires the bot's ID — no user token needed at send-time. The user's token is only needed during setup, to list their groups and to pick or create a bot.

The cost of this choice: the message appears in the group under the bot's name, not the user's. The app softens this by suggesting the user's own name as the bot's name.

A Bot ID is itself a credential: anyone who has it can post into that group. So the app does hold some standing access, but it is far narrower than an account token: one bot, one group, post only.

## Where the Token Lives: Only in the User's Browser

GroupMe's API allows cross-origin requests from browsers (`Access-Control-Allow-Origin: *`, verified 2026-12-24). So setup runs entirely in the user's browser:

1. The user clicks "Log in with GroupMe" and approves the app on GroupMe's site.
2. GroupMe redirects the browser back to the app's setup page with the access token in the URL.
3. The setup page's JavaScript reads the token into memory and removes it from the address bar.
4. The page calls GroupMe directly to show the user's groups, list their bots in the chosen group, or create a new bot.
5. The user writes a message and picks a send time. The page sends **only** the bot ID, the text and the send time to the app's backend.
6. When the user closes the tab or clicks "Done", the token is gone. It was never written to storage, and the page never sent it to the backend.
7. A background scheduler in the backend posts each message through its bot when it is due — no user credentials involved.

The backend does see the token once: GroupMe puts it in the callback URL, so it is part of the browser's request for the setup page. The backend never reads, logs or stores it there, and the hosting platform must not log it either. So there is no session store, no token TTL and no "wipe the token" step to get right. The user can schedule as many messages as they like while the page is open.

## Sending Reliably

The `scheduled_messages` table in PostgreSQL is the queue. A loop inside the backend process checks it every few seconds, claims due messages by setting them to `sending` with `SELECT … FOR UPDATE SKIP LOCKED`, posts them, and records the outcome. Claiming before posting means a message is posted at most once, even across crashes or several running instances. Messages survive restarts because they are just rows.

## Tech Stack

**Backend**
- Python 3.12
- FastAPI (small JSON API, also serves the static frontend)
- Uvicorn

**Database**
- PostgreSQL (scheduled messages; also acts as the send queue)
- SQLAlchemy (async, via `asyncpg`)
- Alembic (migrations)

**Scheduling**
- An asyncio background task in the backend process that polls PostgreSQL (no separate scheduler library or job store)

**External API Integration**
- `httpx` (async HTTP client, for posting through bots)
- GroupMe OAuth (implicit grant), Users, Groups and Bots APIs — called from the browser during setup
- GroupMe Bots API (`/bots/post`) — called from the backend at send time

**Frontend**
- Static HTML, CSS and plain JavaScript, no build step
- Setup is a single page, so the token never has to survive a page load

**Containerization**
- Docker + Docker Compose (app + PostgreSQL)

**Hosting/Deployment**
- Still under evaluation — candidates include Railway, Fly.io, Oracle Cloud Free Tier, and a low-cost VPS (Hetzner/DigitalOcean). The host must keep the process running; tiers that sleep when idle cannot send on time.

## Documentation

- [Software requirements specification](docs/software-requirements-specification.md)
- [Use cases](docs/use-cases.md)
- [Project glossary](docs/project-glossary.md)
- [Open issues](docs/OPEN-ISSUES.md)
- [Implementation status](docs/implementation-status.md)

## In Short

A small app that plugs a real gap in GroupMe's API, built around one central constraint: do the job with the least possible standing access to the user's account. The user's token is kept only in their browser; the server holds only bot IDs.
