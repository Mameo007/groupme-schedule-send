# AGENTS.md

This web app schedules GroupMe messages to be posted later through a Bot. Setup runs entirely in the User's browser, which is the only place the Access Token is kept. The Backend sees it once, in the callback URL, and must ignore it. The Backend stores Bot IDs and messages, and sends them at their Send Time.

## Documents

| Read | When |
|---|---|
| [README](README.md) | You need the overall design or the tech stack |
| [Use cases](docs/use-cases.md) | Changing behavior |
| [Software requirements specification](docs/software-requirements-specification.md) | Looking up a requirement ID |
| [Project glossary](docs/project-glossary.md) | Naming anything in code or on screen |
| [Open issues](docs/OPEN-ISSUES.md) | Something is undecided, or you see `_[N]_` |
| [Implementation status](docs/implementation-status.md) | Checking or updating progress |
| `docs/design/architecture.md` | Before writing any code. Created with the first design |
| `docs/design/<use-case-id>.md` | Working on a use case that has a design |

## Rules

- Never send the Access Token to the Backend, store it anywhere, or log it. The one unavoidable exception is GroupMe's callback request to `/setup`, whose query string the Backend never reads or logs (`SEC-token-browser-only`, `SEC-callback-not-logged`).
- Never log a Bot ID or return one from the API (`SEC-bot-id-confidential`).
- Never post a Scheduled Message more than once (`ROB-at-most-once`).
- Keep the frontend to static HTML, CSS and plain JavaScript, with no build step and no third-party scripts (`CO-frontend-static`).
- Never fill in an undecided value yourself. Ask, then record the answer in the open issues and wherever it applies.
- Ask before adding a dependency.
- If a document looks wrong or contradicts the code, say so. Don't silently work around it.

## Workflow

1. `/design-use-case <UC-ID>` writes the design on `design/<use-case-id>`, then pushes it and opens a pull request.
2. The user merges the design, and `/clear` starts a fresh session.
3. `/implement-use-case <UC-ID>` builds it on `implement/<use-case-id>`, and stops for review after the critical code. When everything is done, it pushes and opens a pull request.

Update the affected documents in the same pull request as the code.

## Code structure

- Organize by feature, not by technical layer. A feature's endpoint, validation and model live together.
- Logging in and Group and Bot setup (`AUTH`, `BOT`) are browser-only. Their only Backend code serves the pages and redirects `/login` to GroupMe; it never handles the Access Token. The Backend features are scheduling (`MSG`) and sending (`SND`).
- Sending may depend on scheduling, never the other way around.
- Shared code holds only what several features use.
- Tests mirror the structure of the code they test.

## Git

- **Branches:** `<type>/<short-description>` in lowercase with hyphens, for example `implement/uc-auth-log-in`. Pick the type by the main purpose of the change:
    - `design`: the design of a use case, with the document updates it needs.
    - `implement`: the implementation of a designed use case. Includes its tests and document updates.
    - `feat`: any other change that adds to or changes what the app does. Includes its tests and document updates.
    - `fix`: corrects code that doesn't do what the use cases or requirements say.
    - `refactor`: restructures code without changing what the app does.
    - `docs`: changes only documents, such as requirements or `AGENTS.md`, outside a use case design.
    - `chore`: everything else that doesn't change what the app does, such as dependencies, Docker, CI, agent skills, or adding missing tests.
- **Commits:** one imperative sentence, for example "Add the login page". Keep each commit to one change.
- **Pull requests:** `main` changes only through a pull request. Use [the template](.github/PULL_REQUEST_TEMPLATE.md), and merge with a merge commit, never a squash or rebase, so that the critical code stays in its own commit.

## Versions

Versions follow [Semantic Versioning](https://semver.org), as annotated tags on `main`, for example `v0.1.0`. For this app that means:

- **Minor:** a use case is finished, or, after launch, a new feature is added.
- **Patch:** only fixes.
- **`v1.0.0`:** the public launch, when every use case and all of section 3 in the implementation status document are done.
- **Major, after launch:** a change that breaks existing data or the API.

Create or push a tag only when the user asks.
