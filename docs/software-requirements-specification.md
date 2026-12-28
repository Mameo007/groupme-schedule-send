# Software Requirements Specification

**Project:** Tickpost
**Version:** 0.5

---

## Identifiers

Every requirement in this document has a slug based on its name. Only the ID spaces this project needs are used.

| Space | For | Example |
|---|---|---|
| `FR-<AREA>-<slug>` | Functional requirements that are not part of any use case | `FR-AUTH-read-token` |
| `UI-<slug>` | User interface requirements | `UI-setup-single-page` |
| `SI-<slug>` | Software and system interfaces | `SI-groupme-bots` |
| `CI-<slug>` | Communications interfaces | `CI-https-outbound` |
| `DI-<slug>` | Data requirements | `DI-send-time-utc` |
| `OE-<slug>` | Operating environment | `OE-container-runtime` |
| `CO-<slug>` | Design and implementation constraints | `CO-bots-api-only` |
| `AS-<slug>` / `DE-<slug>` | Assumptions and dependencies | `AS-bot-authorship-acceptable`, `DE-groupme-cors` |

Each quality attribute has its own ID space: `USE-` usability, `PER-` performance, `SEC-` security, `SAF-` safety, `AVL-` availability, `ROB-` robustness, `SCA-` scalability, `INT-` interoperability, `MNT-` maintainability.

Use cases keep their own identifiers (`UC-*`), defined in [use-cases.md](use-cases.md).

## Revision History

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-09-23 | 0.1 | Initial draft from the README | Kanta Endo |
| 2026-12-24 | 0.2 | Browser-only Setup: the Access Token never reaches the Backend. Removed Redis, Sessions and APScheduler; the Scheduler polls PostgreSQL. Frontend is static HTML and plain JavaScript. | Kanta Endo |
| 2026-12-27 | 0.3 | Section 11 rewritten as requirements from the GroupMe API License Agreement: registration, naming, attribution, non-endorsement, TOS consent, privacy policy. | Kanta Endo |
| 2026-12-28 | 0.4 | From the design of `UC-AUTH-log-in`: the callback request carries the Access Token to the Backend, which must ignore it (sections 1.1, 2.2, 7.4, `SEC-token-browser-only`, `UI-privacy-policy`); logging in starts on the landing page (`FR-AUTH-oauth-redirect`); 10-second timeout (`SI-groupme-unavailable`); hosting must keep query strings out of logs (`OE-hosting-platform`). | Kanta Endo |
| 2026-12-28 | 0.5 | The app is named Tickpost (`CO-name-no-groupme-mark`, OI-23). A local callback URL must use HTTPS (`CO-groupme-registration`, OI-25). | Kanta Endo |

### Requirements removed in 0.2

These identifiers are retired and must not be reused: `FR-AUTH-require-session`, `FR-MSG-atomic-schedule`, `CO-session-store`, `CO-scheduler`, `CO-single-scheduler-instance`, `CO-server-rendered-ui`, `UI-server-rendered`, `UI-setup-views`, `SEC-session-ttl`, `SEC-token-wipe`, `SEC-token-not-persisted`, `SEC-token-not-logged`, `SEC-redis-no-persistence`, `SEC-session-cookie`. Their purpose is now covered by the browser-only design and by `SEC-token-browser-only`, `SEC-callback-not-logged`, `FR-SND-claim` and `CO-setup-single-page`.

---

## 1. Introduction

### 1.1 The purpose of Tickpost

GroupMe cannot schedule a message to be sent later. Its API has no delayed-send endpoint and no `scheduled_at` field. This web app fills that gap. A GroupMe User logs in, picks a Group, picks or creates a Bot in that Group, writes a message, and chooses when it should go out. When that time comes, a background Scheduler posts the message through the Bot.

The whole design is built around one constraint: do the job with as little standing access to the User's GroupMe account as possible. The User's Access Token is needed only during Setup, and Setup runs entirely in the User's browser on the Setup Page. The Backend sees the token only in the callback request that GroupMe sends the browser to, and never reads, logs or stores it. It stores only Bot IDs and message details, and sends later through the Bots API, which needs only a Bot ID.

### 1.2 The purpose of this document

This document gives the functional and nonfunctional requirements for the first release (the MVP) of Tickpost. It is the reference for the project's scope, behavior, and constraints, for anyone building or testing the system.

### 1.3 Document conventions

- Terms written with capitals (Access Token, Backend, Bot, Scheduled Message, Setup Page, …) are defined in the [project glossary](project-glossary.md).
- Requirements use the [EARS](https://alistairmavin.com/ears/) patterns and the identifier formats listed above.
- A placeholder like _[N]_ marks a number that has not been decided yet. Do not replace it with a guess. It gets filled in once the question is answered.

### 1.4 References

- [Project glossary](project-glossary.md)
- [README](../README.md)
- [Use cases](use-cases.md)
- [Open issues](OPEN-ISSUES.md)
- [The Easy Approach to Requirements Syntax (EARS)](https://alistairmavin.com/ears/)
- [GroupMe API documentation](https://dev.groupme.com/docs/v3)
- [GroupMe Bots tutorial](https://dev.groupme.com/tutorials/bots)

---

## 2. Overall Description

### 2.1 Product perspective

The system is a self-contained web application that depends on GroupMe. It has three runtime parts:

- the **Setup Page**: static HTML and JavaScript, running in the User's browser, that holds the Access Token in memory and calls GroupMe directly
- the **Backend**: a FastAPI process that serves the static files, exposes a small JSON API for scheduling messages, and runs the Scheduler as a background task
- **PostgreSQL**, which holds Scheduled Messages and also serves as the Scheduler's queue

```mermaid
flowchart LR
  U[Setup Page in the User's browser] -->|log in| O[(GroupMe OAuth)]
  O -->|redirect with Access Token in URL| U
  U -->|list Groups, list or create Bots, with the Access Token| G[(GroupMe API)]
  U -->|Bot ID, text, Send Time. No token| B[Backend API]
  B -->|Scheduled Messages| P[(PostgreSQL)]
  S[Scheduler, inside the Backend] -->|claims due messages| P
  S -->|post via Bot ID, no token| G
```

### 2.2 User classes and characteristics

| User class | Description | Privileges |
|---|---|---|
| User | A person with a GroupMe account who wants to schedule a message to a Group they belong to. Uses the app now and then, needs no technical skill, and is outside any organization. | In the browser, whatever their own Access Token allows: see their Groups, list their Bots, create Bots in their Groups. Toward the Backend, only scheduling a message through a Bot ID. |
| Scheduler (non-human) | The Backend's own background task. It is triggered by the clock. | Posts through stored Bot IDs. Never holds an Access Token. |

There is no administrator role in this release. The developer maintains the deployment, which has no in-app functions.

The Backend cannot tell a User apart from anyone else who calls its API, because it has no accounts and its API receives no token. Anyone who already has a Bot ID can schedule posts through it. That gives them nothing they could not already do by posting through the Bot directly, but it means the API must be protected against abuse (`SEC-rate-limit`).

### 2.3 Operating environment

- `OE-container-runtime`: The Backend and PostgreSQL shall run as Docker containers defined in one Docker Compose configuration.
- `OE-hosting-platform`: The Backend shall run on a hosting platform that keeps its process running continuously (see `AVL-scheduler-always-on`) and that can keep query strings out of its own logs (see `SEC-callback-not-logged`). Which platform is not decided yet. Railway, Fly.io, Oracle Cloud Free Tier, and a low-cost VPS (Hetzner/DigitalOcean) are the candidates.
- `OE-supported-browsers`: The Setup Page shall work correctly on _[browsers and versions to be decided]_. It needs `fetch`, `Intl.DateTimeFormat` and `history.replaceState`, which every current browser has.

### 2.4 Design and implementation constraints

- `CO-backend-stack`: The Backend shall be written in Python 3.12 using FastAPI, served by Uvicorn.
- `CO-database`: The system shall use PostgreSQL for persistent data, accessed through async SQLAlchemy (`asyncpg`), with schema changes managed by Alembic.
- `CO-scheduler-in-process`: The Scheduler shall run as an asyncio background task in the Backend process and shall use the Scheduled Message table as its queue. There is no separate scheduler library or job store.
- `CO-http-client`: The Backend shall call the GroupMe API with `httpx`'s async client.
- `CO-frontend-static`: The frontend shall be static HTML, CSS and plain JavaScript, with no build step and no third-party scripts, served by the Backend.
- `CO-setup-single-page`: Setup shall run on one page, from the OAuth callback to the confirmation, without a full page load, so that the Access Token never has to be stored to survive navigation.
- `CO-bots-api-only`: The system shall post messages only through the Bots API, and shall never post through the Messages API.

### 2.5 Assumptions and dependencies

- `AS-user-has-groupme-account`: Every User already has a GroupMe account and belongs to at least one Group.
- `AS-bot-authorship-acceptable`: Users accept that a Scheduled Message shows up in the Group under the Bot's name, not their own.
- `AS-single-locale`: Users read English (see section 10).
- `AS-javascript-enabled`: The User's browser runs JavaScript. Setup cannot work without it.
- `DE-groupme-oauth`: Logging in depends on GroupMe's OAuth Implicit Grant flow and on this app being registered at dev.groupme.com with the Setup Page as its callback URL (`CO-groupme-registration`).
- `DE-groupme-license`: The system depends on GroupMe continuing to license its API to this app. GroupMe may change the terms or revoke access at any time (section 11.1).
- `DE-groupme-cors`: Browser-only Setup depends on the GroupMe API allowing cross-origin requests that carry the `X-Access-Token` header. Verified on 2026-12-24 (`Access-Control-Allow-Origin: *`). If GroupMe withdraws this, Setup has to move back to the Backend.
- `DE-groupme-bots-api`: Creating and listing Bots, and sending, depend on the GroupMe Bots API being available.
- `DE-groupme-groups-api`: Choosing a Group depends on the GroupMe Groups API.
- `DE-groupme-users-api`: Checking the Access Token and showing who is logged in depend on the GroupMe Users API (`/users/me`).

---

## 3. Project Glossary

See [project-glossary.md](project-glossary.md).

## 4. Scope

The problem and the vision are in the [README](../README.md).

**In scope for the MVP:**

- Logging in with GroupMe OAuth, with the Access Token held only in the Setup Page's memory
- Choosing a Group the User belongs to
- Selecting one of the User's existing Bots in that Group, or creating a new Bot
- Scheduling text messages for a future Send Time, as many as the User wants while the Setup Page is open
- Sending each Scheduled Message at its Send Time through its Bot, and recording the result
- Scheduled Messages surviving a Backend restart

**Out of scope for the MVP:**

- Posting as the User (Messages API)
- Direct messages
- Recurring messages
- Images or other attachments
- Notifying the User when a send succeeds or fails
- User accounts in this system
- Administrator features

**Not decided yet** (so it can't be listed as in or out):

- Letting a User view or cancel a Pending Scheduled Message after scheduling it (OI-1). With no accounts and no token on the Backend, the proposed approach is a secret manage link shown on the confirmation.

---

## 5. Functional Requirements

### 5.1 Use cases

Most of the system's behavior is specified as use cases in [use-cases.md](use-cases.md).

### 5.2 Non-use-case functional requirements

#### Authentication (Setup Page)

- `FR-AUTH-oauth-redirect`: When the User chooses to log in on the landing page, the system shall send the browser to GroupMe's OAuth authorization page with the app's registered client ID.
- `FR-AUTH-read-token`: When the Setup Page loads with an Access Token in its URL, it shall read the token into memory and replace the URL with one that has no token (`history.replaceState`) before making any request.
- `FR-AUTH-verify-token`: When the Setup Page has read an Access Token, it shall check the token by fetching the User's GroupMe profile, and shall show the User's GroupMe name before showing any Groups.
- `FR-AUTH-revoked-token`: If GroupMe answers any Setup call with an unauthorized error, then the Setup Page shall discard the Access Token and show the login step.
- `FR-AUTH-done`: When the User chooses Done, the Setup Page shall discard the Access Token from memory and show the landing page.

#### Group and Bot data (Setup Page)

- `FR-GRP-all-groups`: When the Setup Page lists the User's Groups, it shall include every Group the User belongs to, fetching every page of results from GroupMe.
- `FR-BOT-filter-by-group`: When the Setup Page lists existing Bots, it shall show only Bots that belong to the Group the User chose.
- `FR-BOT-no-callback`: When the Setup Page creates a Bot, it shall not register a callback URL, because the system never reads Group messages.
- `FR-BOT-default-name`: When the Setup Page asks for a new Bot's name, it shall suggest the User's GroupMe name.

#### Scheduled Messages (Backend)

- `FR-MSG-api-fields`: The Backend's scheduling endpoint shall accept exactly these fields: Bot ID, text, Send Time (a UTC instant), and the IANA time zone name the User entered it in. It shall reject requests with other fields.
- `FR-MSG-bot-id-format`: The Backend shall accept a Bot ID only if it is non-empty, at most _[N]_ characters, and made of letters and digits only.
- `FR-MSG-future-send-time`: If the Send Time submitted for a Scheduled Message is not in the future when the Backend receives it, then the Backend shall reject it.
- `FR-MSG-max-horizon`: If the Send Time is more than _[N]_ days in the future, then the Backend shall reject it (OI-9).
- `FR-MSG-text-length`: The Backend shall accept Scheduled Message text only if it has at least 1 character after trimming whitespace and is no longer than GroupMe's maximum message length for Bot posts (OI-15).
- `FR-MSG-client-validation`: The Setup Page shall check the same rules before submitting, so that the User sees errors without a round trip. The Backend's checks remain authoritative.

#### Sending (Scheduler)

- `FR-SND-poll`: While the Backend is running, the Scheduler shall look for Pending Scheduled Messages whose Send Time has passed at least every _[N]_ seconds (see `PER-send-punctuality`).
- `FR-SND-claim`: Before posting a Scheduled Message, the Scheduler shall change its Message Status from Pending to Sending in a committed transaction that locks the row and skips rows already locked by another Scheduler (`SELECT … FOR UPDATE SKIP LOCKED`).
- `FR-SND-record-outcome`: When a send attempt finishes, the Scheduler shall set the Message Status to Sent (with the time GroupMe accepted it) or to Failed (with the failure reason).
- `FR-SND-stuck-sending`: When the Scheduler starts, it shall set every Scheduled Message left in Sending to Failed with the reason "outcome unknown", and shall not post it again.

---

## 6. System Rules

This project has no separate business-rules document. Its rules are written as requirements:

- Access Tokens: `SEC-token-browser-only`, `SEC-callback-not-logged`, `SEC-referrer-policy`, `SEC-content-security-policy`, `FR-AUTH-read-token`, `FR-AUTH-done`
- Scheduled Messages: `FR-MSG-api-fields`, `FR-MSG-future-send-time`, `FR-MSG-max-horizon`, `FR-MSG-text-length`, `SEC-rate-limit`
- Sending: `FR-SND-claim`, `FR-SND-stuck-sending`, `ROB-at-most-once`
- Bots: `CO-bots-api-only`, `SEC-bot-id-confidential`
- GroupMe's terms: `CO-groupme-terms`, `CO-name-no-groupme-mark`, `CO-genuine-posts`, `CO-no-groupme-user-data`, `UI-powered-by-groupme`, `UI-not-endorsed`, `UI-groupme-tos-consent`, `UI-privacy-policy`

---

## 7. Data Requirements

### 7.1 Business domain model

```mermaid
classDiagram
  class User {
    +GroupMe user ID
    +name
  }
  class Group {
    +GroupMe group ID
    +name
  }
  class Bot {
    +Bot ID
    +name
  }
  class ScheduledMessage {
    +Bot ID
    +text
    +Send Time
    +time zone
    +Message Status
  }
  User "*" --> "*" Group : is member of
  Group "1" --> "*" Bot : contains
  User "1" --> "*" Bot : creates
  Bot "1" --> "*" ScheduledMessage : sends
```

Users, Groups and Bots are owned by GroupMe. The Setup Page reads them from GroupMe during Setup and keeps them only in memory. The Backend stores only Scheduled Messages, each of which carries its Bot ID (see 7.2).

### 7.2 Data dictionary

**Scheduled Message** (persisted, the only persisted record)

| Field | Type | Rules |
|---|---|---|
| ID | system-generated | Unique. |
| Bot ID | string | Required. `FR-MSG-bot-id-format`. Confidential (`SEC-bot-id-confidential`). |
| Text | string | `FR-MSG-text-length`. |
| Send Time | timestamp (UTC) | Required. `FR-MSG-future-send-time`, `FR-MSG-max-horizon`, `DI-send-time-utc`. |
| Time zone | string (IANA name, e.g. `America/Chicago`) | Required. The zone the User entered the Send Time in. Used for display only. |
| Message Status | enum: Pending, Sending, Sent, Failed | Starts as Pending. See the glossary. |
| Claimed at | timestamp (UTC) | Set when the status becomes Sending. |
| Sent at | timestamp (UTC) | Set only when the status is Sent. |
| Failure reason | string | Set only when the status is Failed. |
| Created at | timestamp (UTC) | Set by the Backend. |
| Manage token hash | string | Only if OI-1 adopts the manage link. |

There are no Bot, User, Group or Session records in the Backend.

- `DI-send-time-utc`: The system shall store every Send Time as a UTC instant. The Setup Page converts the User's local date and time to UTC before submitting, and also sends the time zone name.
- `DI-due-index`: The Scheduled Message table shall have an index on (Message Status, Send Time) so that the Scheduler's query for due messages stays fast.

### 7.3 Reports

None in this release.

### 7.4 Data acquisition, integrity, retention, and disposal

- **Acquisition:** Group and Bot data come from GroupMe, read by the Setup Page and never stored. The Bot ID, text, Send Time and time zone are submitted by the Setup Page.
- **Access Tokens:** present in the callback request, but never read, logged or stored by the Backend. See `SEC-token-browser-only`.
- **Scheduled Messages:** how long Sent and Failed Scheduled Messages, and the Bot IDs in them, are kept has not been decided (OI-8).

---

## 8. External Interface Requirements

### 8.1 User interfaces

- `UI-landing`: The system shall have a static landing page that explains what the app does, that messages appear under a Bot's name, and offers "Log in with GroupMe".
- `UI-setup-single-page`: The Setup Page shall show these steps in place, on one page: login status, Group list, Bot choice (select existing or create new), message composer, and confirmation (`CO-setup-single-page`).
- `UI-logged-in-as`: While it holds an Access Token, the Setup Page shall show the User's GroupMe name and a Done control.
- `UI-schedule-another`: The confirmation shall offer to schedule another message, with the same Bot or a different Group, without logging in again.
- `UI-local-time-display`: The system shall show Send Times in the User's time zone, and shall label which time zone that is.

### 8.2 Hardware interfaces

None.

### 8.3 Software interfaces

- `SI-groupme-oauth`: The Setup Page shall get Access Tokens through GroupMe's OAuth Implicit Grant flow. GroupMe sends the token to the registered callback URL as a query parameter.
- `SI-groupme-users`: The Setup Page shall check the Access Token and get the User's name through the GroupMe Users API.
- `SI-groupme-groups`: The Setup Page shall list the User's Groups through the GroupMe Groups API.
- `SI-groupme-bots`: The Setup Page shall list and create Bots through the GroupMe Bots API, sending the Access Token in the `X-Access-Token` header. The Scheduler shall post messages through the Bots API using only the Bot ID.
- `SI-groupme-unavailable`: If a GroupMe call fails, or has not finished after 10 seconds, during Setup, then the Setup Page shall show the User an error that lets them retry.
- `SI-backend-api`: The Backend shall expose a JSON API to the Setup Page. In the MVP it has one endpoint, to create a Scheduled Message. FastAPI's generated OpenAPI documentation is its reference.

### 8.4 API document

There is no public API. FastAPI's generated OpenAPI documentation is the reference for the Backend API used by the Setup Page.

### 8.5 Communications interfaces

- `CI-https-outbound`: The system shall make all calls to GroupMe over HTTPS.
- `CI-no-user-notifications`: The system shall not send the User email or other notifications in this release.

---

## 9. Quality Attributes

### 9.1 Usability

- `USE-setup-steps`: A User who is already logged in to GroupMe shall be able to go from the landing page to a stored Scheduled Message in no more than _[N]_ steps. The value has not been decided.

### 9.2 Performance

- `PER-send-punctuality`: The system shall post each Scheduled Message within _[N]_ seconds after its Send Time, provided the Backend is running and GroupMe accepts the post. The value has not been decided.

### 9.3 Security

- `SEC-token-browser-only`: The Access Token shall be kept only in the Setup Page's JavaScript memory. The Setup Page shall never write it to `localStorage`, `sessionStorage`, IndexedDB or cookies, and shall never send it to the Backend. The Backend shall never read or store the token that GroupMe's callback puts in the query string of the request for the Setup Page.
- `SEC-callback-not-logged`: The Backend, and any proxy or platform in front of it, shall not log the query string of requests to the Setup Page, because the OAuth callback carries the Access Token there.
- `SEC-referrer-policy`: The Setup Page shall be served with `Referrer-Policy: no-referrer`, so that the callback URL is never sent to another site.
- `SEC-content-security-policy`: The Setup Page shall be served with a Content Security Policy that allows scripts only from the app's own origin and network requests only to the app's own origin and `api.groupme.com`.
- `SEC-escape-groupme-data`: The Setup Page shall insert names that come from GroupMe (Groups, Bots, the User) as text, never as HTML.
- `SEC-send-without-token`: The Scheduler shall post Scheduled Messages without any Access Token.
- `SEC-bot-id-confidential`: The Backend shall not write Bot IDs to logs and shall not return them in any API response.
- `SEC-api-same-origin`: The Backend API shall not send CORS headers, so that pages on other sites cannot call it from a browser.
- `SEC-rate-limit`: The Backend shall reject scheduling requests beyond _[N]_ per client IP address per hour, and beyond _[N]_ Pending Scheduled Messages per Bot ID (OI-22).
- `SEC-https-only`: In deployment, the system shall serve every page and API endpoint over HTTPS only.

### 9.4 Safety

`SAF-not-applicable`: The system posts text into chats. It cannot cause physical harm, so there are no safety requirements.

### 9.5 Availability

- `AVL-scheduler-always-on`: The Scheduler shall run continuously. Hosting that puts idle instances to sleep does not meet this requirement, because a sleeping Scheduler cannot send anything.
- `AVL-uptime`: _[Uptime target not decided yet.]_

### 9.6 Robustness

- `ROB-restart-survival`: When the Backend restarts, every Pending Scheduled Message shall still be sent, because the Scheduler finds due messages by querying PostgreSQL.
- `ROB-at-most-once`: The system shall post each Scheduled Message to GroupMe at most once. `FR-SND-claim` and `FR-SND-stuck-sending` ensure this, including when several Backend instances run at once.
- `ROB-missed-send`: If the Scheduler finds a Pending Scheduled Message whose Send Time passed more than _[N]_ minutes ago, then it shall set it to Failed with the reason "missed send window" instead of posting it (OI-3).
- `ROB-send-retry`: If GroupMe returns an error or times out when a message is posted, then the system shall _[retry policy not decided]_. Retrying after a timeout could conflict with `ROB-at-most-once`, because the first post may have gone through, unless GroupMe honors an `Idempotency-Key` on Bot posts (OI-4, OI-21).

### 9.7 Scalability, interoperability, maintainability

- `SCA-expected-load`: _[Expected number of Users and Scheduled Messages not known yet.]_
- `INT-groupme-v3`: The system shall work with version 3 of the GroupMe API.
- `MNT-compose-up`: A developer shall be able to start the whole system locally, including PostgreSQL, with one `docker compose up` command.
- `MNT-migrations`: Every database schema change shall be delivered as an Alembic migration.
- `MNT-no-frontend-build`: Changing the frontend shall need no build step: editing the static files and reloading is enough.

---

## 10. Internationalization and Localization

- The user interface is in English only (`AS-single-locale`).
- `DI-send-time-utc` and `UI-local-time-display` cover time zones. How the Setup Page finds out the User's time zone has not been decided (OI-6). The proposal is to detect it in the browser and let the User change it.

---

## 11. Other Requirements

### 11.1 GroupMe API License Agreement

Using the GroupMe API means accepting the GroupMe API License Agreement, published on [dev.groupme.com](https://dev.groupme.com), and the [GroupMe Brand Standards](https://dev.groupme.com/brand_standards) it refers to. GroupMe can change either one, or revoke access, at any time without notice (License Agreement §6, §16.2). The requirements below are the parts that shape this system. Section numbers point to the License Agreement as read on 2026-12-27.

- `CO-groupme-registration`: The system shall access the GroupMe API only through an application registered at dev.groupme.com, with the production Setup Page URL as its callback URL (§4.2). A separate registration with a local callback URL may be used for development. GroupMe accepts only HTTPS callback URLs, so it is `https://localhost:8000/setup` (OI-25). The app's API credentials shall be treated as confidential.
- `CO-groupme-terms`: The system shall comply with the GroupMe API License Agreement and the GroupMe Brand Standards. When either changes, the developer shall check this section against the new text.
- `CO-name-no-groupme-mark`: The app's name, domain name and logo shall not contain "GroupMe" or anything confusingly similar to GroupMe's marks (§5.2). The app's name is Tickpost.
- `UI-powered-by-groupme`: Every page of the system shall show the notice "powered by GroupMe®" in a prominent location, placed and styled as the GroupMe Brand Standards require (§5.1, OI-24).
- `UI-not-endorsed`: Every page of the system shall state that the app is not built or endorsed by GroupMe (§5.2, §5.3).
- `UI-groupme-tos-consent`: Before the browser is sent to GroupMe's authorization page (`FR-AUTH-oauth-redirect`), the landing page shall tell the User that logging in means agreeing to [GroupMe's Terms of Service](https://groupme.com/terms), with a link to them (§12(iv)).
- `UI-privacy-policy`: The system shall publish a privacy policy, linked from every page, that says what the Backend stores (Bot IDs, message text, Send Times, time zones, and client IP addresses used for `SEC-rate-limit`), how long it keeps them (OI-8), that the Access Token passes through the Backend once in the login callback without being logged or stored, and that data is shared with GroupMe to post messages. It shall be no less protective of Users than GroupMe's own privacy policy (§10.2).
- `CO-genuine-posts`: The system shall post only Scheduled Messages that a User wrote and explicitly scheduled. It shall never post anything on its own, such as a notice that a User started using the app (§4.13).
- `CO-no-groupme-user-data`: The Backend shall not store GroupMe User Information (names, user IDs, Group memberships) or Access Tokens (§4.16, §10.1). `SEC-token-browser-only` and section 7.2 already ensure this. Any change that stores such data must first be checked against §4.16, which allows at most one month.
- `CO-report-security-flaws`: If the developer finds a security flaw in GroupMe, or suspects unauthorized use of the app's API credentials, they shall report it to `ops@groupme.com` before any public disclosure (§4.7).

The spam rules in §4.8 (no bulk or unsolicited posts, no "numerous substantially identical" posts in a short time) are one of the inputs for the limits in `SEC-rate-limit` (OI-22).
