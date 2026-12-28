# Implementation Status

**Project:** GroupMe Scheduled-Send Web App

---

Which use cases and requirements are built, in which files, and which pull request last changed them. What each one means is defined in the [use cases](use-cases.md) and the [SRS](software-requirements-specification.md); this document only uses their identifiers. Questions that block work (`OI-n`) are in [open issues](OPEN-ISSUES.md).

## How to update this document

Update it in the same pull request as the code.

- **Status** is one of:
    - **Not started**: no code yet.
    - **Designed**: the design in `docs/design/` is approved, but there is no code yet. Used for use cases, not for single requirements.
    - **In progress**: some of the code is merged.
    - **Implemented**: all of the code is merged.
    - **Verified**: implemented and tested. For a use case, that covers the main success scenario and every extension.
- **Reqs done** counts the use case's requirements that are Implemented or Verified, including shared ones.
- **Files** are paths from the repository root.
- **Changed in** and **Last changed** are the number of the latest pull request that changed the code, such as `#4`. A commit hash is not used because a commit can't contain its own hash.
- **Shared requirements** are tracked once, under the first use case that lists them. The other use cases link there.
- When a use case, or a requirement it lists, is added or removed in the other documents, add or remove it here. Add any other requirement to section 3 only if it is work that can be finished.

---

## 1. Summary

The overall progress of each use case, and what is blocking it.

| Use case | Feature | Status | Reqs done | Blocked by | Last changed |
|---|---|---|---|---|---|
| [`UC-AUTH-log-in`](#uc-auth-log-in) | AUTH | Designed | 0/15 | none | none |
| [`UC-BOT-choose-group`](#uc-bot-choose-group) | BOT | Not started | 0/5 | none | none |
| [`UC-BOT-select-existing-bot`](#uc-bot-select-existing-bot) | BOT | Not started | 0/5 | none | none |
| [`UC-BOT-create-bot`](#uc-bot-create-bot) | BOT | Not started | 0/5 | OI-16 | none |
| [`UC-MSG-schedule-message`](#uc-msg-schedule-message) | MSG | Not started | 0/14 | OI-6, OI-9, OI-15, OI-22 | none |
| [`UC-SND-send-scheduled-message`](#uc-snd-send-scheduled-message) | SND | Not started | 0/14 | OI-3, OI-4, OI-10 | none |
| [Other work needed for launch](#3-other-work-needed-for-launch) | none | Not started | 0/9 | See section 3 | none |

---

## 2. Use cases

The requirements each use case lists, with the files that implement them.

### UC-AUTH-log-in

The User logs in with GroupMe. See [use-cases.md](use-cases.md) and the [design](design/uc-auth-log-in.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-AUTH-oauth-redirect` | Not started | none | none |
| `FR-AUTH-read-token` | Not started | none | none |
| `FR-AUTH-verify-token` | Not started | none | none |
| `FR-AUTH-revoked-token` | Not started | none | none |
| `FR-AUTH-done` | Not started | none | none |
| `UI-logged-in-as` | Not started | none | none |
| `SEC-token-browser-only` | Not started | none | none |
| `SEC-callback-not-logged` | Not started | none | none |
| `SEC-referrer-policy` | Not started | none | none |
| `SEC-content-security-policy` | Not started | none | none |
| `SEC-escape-groupme-data` | Not started | none | none |
| `SEC-https-only` | Not started | none | none |
| `SI-groupme-oauth` | Not started | none | none |
| `SI-groupme-users` | Not started | none | none |
| `SI-groupme-unavailable` | Not started | none | none |

### UC-BOT-choose-group

The User chooses a Group. See [use-cases.md](use-cases.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-GRP-all-groups` | Not started | none | none |
| `SI-groupme-groups` | Not started | none | none |

**Shared, tracked elsewhere:**

- `FR-AUTH-revoked-token`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SEC-escape-groupme-data`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SI-groupme-unavailable`: [`UC-AUTH-log-in`](#uc-auth-log-in)

### UC-BOT-select-existing-bot

The User selects an existing Bot. See [use-cases.md](use-cases.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-BOT-filter-by-group` | Not started | none | none |
| `SI-groupme-bots` | Not started | none | none |

**Shared, tracked elsewhere:**

- `FR-AUTH-revoked-token`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SEC-escape-groupme-data`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SI-groupme-unavailable`: [`UC-AUTH-log-in`](#uc-auth-log-in)

### UC-BOT-create-bot

The User creates a Bot. See [use-cases.md](use-cases.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-BOT-no-callback` | Not started | none | none |
| `FR-BOT-default-name` | Not started | none | none |

**Shared, tracked elsewhere:**

- `FR-AUTH-revoked-token`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SI-groupme-bots`: [`UC-BOT-select-existing-bot`](#uc-bot-select-existing-bot)
- `SI-groupme-unavailable`: [`UC-AUTH-log-in`](#uc-auth-log-in)

### UC-MSG-schedule-message

The User schedules a message. See [use-cases.md](use-cases.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-MSG-api-fields` | Not started | none | none |
| `FR-MSG-bot-id-format` | Not started | none | none |
| `FR-MSG-future-send-time` | Not started | none | none |
| `FR-MSG-max-horizon` | Not started | none | none |
| `FR-MSG-text-length` | Not started | none | none |
| `FR-MSG-client-validation` | Not started | none | none |
| `DI-send-time-utc` | Not started | none | none |
| `UI-local-time-display` | Not started | none | none |
| `UI-schedule-another` | Not started | none | none |
| `SEC-bot-id-confidential` | Not started | none | none |
| `SEC-rate-limit` | Not started | none | none |
| `SI-backend-api` | Not started | none | none |

**Shared, tracked elsewhere:**

- `FR-AUTH-done`: [`UC-AUTH-log-in`](#uc-auth-log-in)
- `SEC-token-browser-only`: [`UC-AUTH-log-in`](#uc-auth-log-in)

### UC-SND-send-scheduled-message

The Scheduler sends a Scheduled Message. See [use-cases.md](use-cases.md).

| Requirement | Status | Files | Changed in |
|---|---|---|---|
| `FR-SND-poll` | Not started | none | none |
| `FR-SND-claim` | Not started | none | none |
| `FR-SND-record-outcome` | Not started | none | none |
| `FR-SND-stuck-sending` | Not started | none | none |
| `SEC-send-without-token` | Not started | none | none |
| `ROB-restart-survival` | Not started | none | none |
| `ROB-at-most-once` | Not started | none | none |
| `ROB-missed-send` | Not started | none | none |
| `ROB-send-retry` | Not started | none | none |
| `PER-send-punctuality` | Not started | none | none |
| `AVL-scheduler-always-on` | Not started | none | none |
| `CO-scheduler-in-process` | Not started | none | none |
| `CO-bots-api-only` | Not started | none | none |

**Shared, tracked elsewhere:**

- `SEC-bot-id-confidential`: [`UC-MSG-schedule-message`](#uc-msg-schedule-message)

---

## 3. Other work needed for launch

Requirements that no use case lists but that still have to be built or done before launch.

The SRS requirements that appear nowhere in this document are left out on purpose: they are standing rules, technology choices, or targets with no point at which they are done. Check them in review and before release.

| Requirement | Status | Files | Blocked by | Changed in |
|---|---|---|---|---|
| `UI-landing` | Not started | none | none | none |
| `UI-powered-by-groupme` | Not started | none | OI-24 | none |
| `UI-not-endorsed` | Not started | none | none | none |
| `UI-groupme-tos-consent` | Not started | none | none | none |
| `UI-privacy-policy` | Not started | none | OI-8 | none |
| `CO-groupme-registration` | Not started | none | OI-23 | none |
| `CO-name-no-groupme-mark` | Not started | none | OI-23 | none |
| `OE-hosting-platform` | Not started | none | OI-10 | none |
| `DI-due-index` | Not started | none | none | none |
