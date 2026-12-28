# Use Cases

**Project:** GroupMe Scheduled-Send Web App
**Version:** 0.3

---

## Identifiers

Use cases are identified as `UC-<AREA>-<slug>`. The area codes are listed in section 3. An identifier is never renumbered, renamed, or pointed at a different use case. Inside a use case, `PRE-n`, `POST-n`, and step numbers are local to that use case.

## Revision History

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-09-23 | 0.1 | Initial use cases based on the end-to-end flow in the README | Kanta Endo |
| 2026-12-24 | 0.2 | Browser-only Setup: AUTH and BOT steps run on the Setup Page, the Backend only stores and sends Scheduled Messages. Removed Session steps and Bot records. Added the Sending status to `UC-SND-send-scheduled-message`. | Kanta Endo |
| 2026-12-28 | 0.3 | `UC-AUTH-log-in`: corrected what the Backend sees of the Access Token, what a User who declines sees (3a), and added two requirements. Same token correction in `UC-MSG-schedule-message` POST-2. | Kanta Endo |

---

## 1. Introduction

### 1.1 Purpose

This document describes what a User can accomplish with the GroupMe Scheduled-Send Web App, and what the Scheduler does on its own. It is detailed enough for a developer to know what to build and for a tester to know what to check. Terms with capitals are defined in the [project glossary](project-glossary.md). Requirement identifiers point to the [SRS](software-requirements-specification.md).

In the scenarios, **the Setup Page** means the JavaScript running in the User's browser, and **the Backend** means the server. Steps always say which one acts, because only the Setup Page ever uses the Access Token.

### 1.2 Scope

This document covers the areas `AUTH`, `BOT`, `MSG`, and `SND`, which together are the full Setup-and-send flow described in the README. It does not yet specify viewing or cancelling Pending Scheduled Messages, because whether that is in scope is not decided (OI-1).

---

## 2. Use Case Template

Every use case below has these fields, in this order:

- **UC ID and Name**: the identifier, then a name that starts with a verb.
- **Created By** and **Date Created**
- **Primary Actor** and **Secondary Actors**
- **Trigger**: the event that starts the use case.
- **Description**: why the use case exists and what it achieves.
- **Preconditions** (`PRE-n`): must be true before the use case starts, and each must be something the system can check.
- **Postconditions** (`POST-n`): the state of the system when the use case succeeds.
- **Main Success Scenario**: numbered steps, alternating between actor and system, in the present tense.
- **Extensions**: alternative flows and exceptions, numbered from the step they branch off (`3a`, `3a1`).
- **Priority**: High, Medium, or Low.
- **Frequency of Use**
- **Requirements**: SRS identifiers only, never their text.
- **Associated Information**: data fields, validation, and what happens on a system failure.
- **Related Use Cases**
- **Assumptions**
- **Open Issues**

---

## 3. Use Case List

| Area code | Feature area | Use cases |
|---|---|---|
| AUTH | Logging in | `UC-AUTH-log-in` |
| BOT | Group and Bot setup | `UC-BOT-choose-group`, `UC-BOT-select-existing-bot`, `UC-BOT-create-bot` |
| MSG | Scheduled Messages | `UC-MSG-schedule-message` |
| SND | Sending | `UC-SND-send-scheduled-message` |

Possible use cases whose scope is not decided yet, so they are not specified: viewing a Pending Scheduled Message and cancelling it (these would be in `MSG`, see OI-1).

### What "the Access Token is lost" means

Several extensions below say the Access Token is lost. That happens whenever the Setup Page is reloaded, closed, or navigated away from, because the token lives only in the page's memory (`SEC-token-browser-only`). The User then logs in again with `UC-AUTH-log-in`. If they are still signed in to GroupMe, that takes one click.

---

## 4. Use Cases

## AUTH: Logging in

### UC-AUTH-log-in: The User logs in with GroupMe

**UC ID and Name:** `UC-AUTH-log-in`: Log in with GroupMe
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** User
**Secondary Actors:** GroupMe (OAuth, Users API)
**Trigger:** The User chooses "Log in with GroupMe" on the landing page.
**Description:** The User gives the Setup Page temporary access to their GroupMe account so that Setup can happen. The Access Token is kept only in the Setup Page's memory. The Backend sees it once, in the callback request of step 4, and ignores it.

**Preconditions:**

- PRE-1. The browser has JavaScript enabled (`AS-javascript-enabled`).

**Postconditions:**

- POST-1. The Setup Page holds the User's verified Access Token in memory.
- POST-2. The browser's address bar and the tab's Back and Forward entries no longer contain the Access Token. (The browser's own history list may still have it, see OI-26.)
- POST-3. The system has not stored or logged the Access Token anywhere, and the Setup Page has not sent it to the Backend.

**Main Success Scenario:**

1. The User chooses "Log in with GroupMe".
2. The landing page sends the browser to GroupMe's authorization page.
3. The User signs in to GroupMe, if they are not signed in already, and authorizes the app.
4. GroupMe sends the browser to the Setup Page with an Access Token in the URL.
5. The Setup Page reads the Access Token into memory and removes it from the URL.
6. The Setup Page checks the Access Token by fetching the User's profile from GroupMe.
7. The Setup Page shows the User's GroupMe name and a Done control.
8. The Setup Page starts `UC-BOT-choose-group`.

**Extensions:**

- **3a. The User declines authorization or leaves GroupMe's page:**
    - 3a1. No token is issued. If the User goes back, the landing page is shown. If GroupMe sends the browser to the Setup Page without a token, continue with 4a.
- **4a. The Setup Page is loaded without an Access Token in the URL:**
    - 4a1. The Setup Page shows the login step and offers to go back to step 1.
- **6a. GroupMe rejects the Access Token:**
    - 6a1. The Setup Page discards the token, shows a login-failed message, and offers to go back to step 1.
- **6b. GroupMe cannot be reached or times out:**
    - 6b1. The Setup Page keeps the token in memory, tells the User that GroupMe is unavailable, and offers to retry step 6.
- **7a. The name shown is not the User's own GroupMe account (for example, someone tricked the browser into loading the Setup Page with their token):**
    - 7a1. The User chooses Done. The Setup Page discards the token and shows the landing page. It has sent nothing to the Backend.

**Priority:** High
**Frequency of Use:** Once per visit. One login allows any number of Scheduled Messages until the Access Token is lost.
**Requirements:** `FR-AUTH-oauth-redirect`, `FR-AUTH-read-token`, `FR-AUTH-verify-token`, `FR-AUTH-revoked-token`, `FR-AUTH-done`, `UI-logged-in-as`, `SEC-token-browser-only`, `SEC-callback-not-logged`, `SEC-referrer-policy`, `SEC-content-security-policy`, `SEC-escape-groupme-data`, `SEC-https-only`, `SI-groupme-oauth`, `SI-groupme-users`, `SI-groupme-unavailable`

**Associated Information:**

| Property name | Data type | Validation rule | Security or access concerns | Glossary reference |
|---|---|---|---|---|
| access token | string | Required. Checked with GroupMe in step 6. | Kept only in Setup Page memory. Never stored or logged. The Backend ignores it in the callback request. | Access Token |

On any failure, the Backend has stored nothing.

**Related Use Cases:** `UC-BOT-choose-group`: Choose a Group.
**Assumptions:** `AS-user-has-groupme-account`. GroupMe sends the Access Token to the callback URL as a query parameter.
**Open Issues:**

- Does GroupMe accept a local callback URL for development (OI-25)?
- Does the browser's history list keep the callback URL with the Access Token (OI-26)?

---

## BOT: Group and Bot setup

### UC-BOT-choose-group: The User chooses a Group

**UC ID and Name:** `UC-BOT-choose-group`: Choose a Group
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** User
**Secondary Actors:** GroupMe (Groups API)
**Trigger:** `UC-AUTH-log-in` finishes, or the User chooses a different Group during Setup.
**Description:** The User picks the Group the Scheduled Message will go to.

**Preconditions:**

- PRE-1. The Setup Page holds an Access Token.

**Postconditions:**

- POST-1. The Setup Page remembers the chosen Group's ID and name in memory.

**Main Success Scenario:**

1. The Setup Page gets from GroupMe every Group the User belongs to, using the Access Token.
2. The Setup Page shows the Groups by name.
3. The User selects a Group.
4. The Setup Page remembers the chosen Group.
5. The Setup Page shows the Bot choice: select an existing Bot (`UC-BOT-select-existing-bot`) or create a new one (`UC-BOT-create-bot`).

**Extensions:**

- **1a. The User belongs to no Groups:**
    - 1a1. The Setup Page says there are no Groups to schedule to. The use case ends.
- **1b. GroupMe rejects the Access Token (it was revoked):**
    - 1b1. The Setup Page discards the token and starts `UC-AUTH-log-in`.
- **1c. GroupMe cannot be reached or times out:**
    - 1c1. The Setup Page tells the User that GroupMe is unavailable and offers to retry step 1.
- **\*a. The Access Token is lost (page reloaded or closed):**
    - \*a1. The User starts again with `UC-AUTH-log-in`.

**Priority:** High
**Frequency of Use:** Once per Group the User schedules to.
**Requirements:** `FR-AUTH-revoked-token`, `FR-GRP-all-groups`, `SEC-escape-groupme-data`, `SI-groupme-groups`, `SI-groupme-unavailable`

**Associated Information:**

Display strategy: Group name. Sort order: as GroupMe returns them.

| Property name | Data type | Validation rule | Security or access concerns | Glossary reference |
|---|---|---|---|---|
| group ID | string | Required. One of the Groups returned in step 1. | Only the User's own Groups | Group |

Nothing is stored, so there is nothing to roll back on failure.

**Related Use Cases:** `UC-AUTH-log-in`, `UC-BOT-select-existing-bot`, `UC-BOT-create-bot`.
**Assumptions:** none
**Open Issues:** Should Groups be searchable or sorted by name for Users who belong to many Groups (OI-19)?

### UC-BOT-select-existing-bot: The User selects an existing Bot

**UC ID and Name:** `UC-BOT-select-existing-bot`: Select an existing Bot
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** User
**Secondary Actors:** GroupMe (Bots API)
**Trigger:** The User chooses to use an existing Bot after choosing a Group.
**Description:** The User reuses a Bot they already own in the chosen Group, so the Group doesn't end up with a new Bot for every message.

**Preconditions:**

- PRE-1. The Setup Page holds an Access Token.
- PRE-2. The Setup Page has a chosen Group.

**Postconditions:**

- POST-1. The Setup Page remembers the selected Bot's ID and name in memory.

**Main Success Scenario:**

1. The Setup Page gets from GroupMe the Bots the User owns, using the Access Token.
2. The Setup Page shows only the Bots that belong to the chosen Group, by name.
3. The User selects a Bot.
4. The Setup Page remembers the selected Bot.
5. The Setup Page starts `UC-MSG-schedule-message`.

**Extensions:**

- **1a. GroupMe rejects the Access Token:** as `UC-BOT-choose-group` 1b.
- **1b. GroupMe cannot be reached or times out:**
    - 1b1. The Setup Page tells the User that GroupMe is unavailable and offers to retry step 1.
- **2a. The User owns no Bots in the chosen Group:**
    - 2a1. The Setup Page says so and offers `UC-BOT-create-bot`.
- **3a. The User decides to create a new Bot instead:**
    - 3a1. The Setup Page starts `UC-BOT-create-bot`.
- **\*a. The Access Token is lost:** as `UC-BOT-choose-group` \*a.

**Priority:** High
**Frequency of Use:** Once per Group, when the User already has a Bot there.
**Requirements:** `FR-AUTH-revoked-token`, `FR-BOT-filter-by-group`, `SEC-escape-groupme-data`, `SI-groupme-bots`, `SI-groupme-unavailable`

**Associated Information:**

Display strategy: Bot name. Sort order: Bot name, ascending.

| Property name | Data type | Validation rule | Security or access concerns | Glossary reference |
|---|---|---|---|---|
| bot | reference | Required. One of the Bots shown in step 2. | The Bot ID is confidential. The page does not display it. | Bot, Bot ID |

Nothing is stored, so there is nothing to roll back on failure.

**Related Use Cases:** `UC-BOT-choose-group`, `UC-BOT-create-bot`, `UC-MSG-schedule-message`.
**Assumptions:** GroupMe lists only Bots the User created, so Bots other Group members created are not offered.
**Open Issues:** none

### UC-BOT-create-bot: The User creates a Bot

**UC ID and Name:** `UC-BOT-create-bot`: Create a Bot
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** User
**Secondary Actors:** GroupMe (Bots API)
**Trigger:** The User chooses to create a new Bot after choosing a Group.
**Description:** The User creates a Bot in the chosen Group that will post their Scheduled Messages.

**Preconditions:**

- PRE-1. The Setup Page holds an Access Token.
- PRE-2. The Setup Page has a chosen Group.

**Postconditions:**

- POST-1. A new Bot exists in the chosen Group on GroupMe.
- POST-2. The Setup Page remembers the new Bot as selected.

**Main Success Scenario:**

1. The Setup Page asks for a Bot name, suggesting the User's GroupMe name.
2. The User accepts or changes the name and confirms.
3. The Setup Page validates the name.
4. The Setup Page creates the Bot in the chosen Group through GroupMe, using the Access Token and no callback URL.
5. The Setup Page remembers the new Bot as selected.
6. The Setup Page starts `UC-MSG-schedule-message`.

**Extensions:**

- **2a. The User cancels:**
    - 2a1. The Setup Page goes back to the Bot choice in `UC-BOT-choose-group` step 5.
- **3a. The name is empty or not valid:**
    - 3a1. The Setup Page shows what is wrong and goes back to step 1, keeping what the User typed.
- **4a. GroupMe rejects the request:**
    - 4a1. The Setup Page shows GroupMe's reason when there is one, and goes back to step 1.
- **4b. GroupMe rejects the Access Token:** as `UC-BOT-choose-group` 1b.
- **4c. GroupMe times out:**
    - 4c1. The Bot may or may not have been created. The Setup Page tells the User this and offers `UC-BOT-select-existing-bot` so they can check before trying again.
- **\*a. The Access Token is lost:** as `UC-BOT-choose-group` \*a.

**Priority:** High
**Frequency of Use:** At most once per Group per User, if Users reuse Bots.
**Requirements:** `FR-AUTH-revoked-token`, `FR-BOT-no-callback`, `FR-BOT-default-name`, `SI-groupme-bots`, `SI-groupme-unavailable`

**Associated Information:**

| Property name | Data type | Validation rule | Security or access concerns | Glossary reference |
|---|---|---|---|---|
| bot name | string | Required, not blank. Maximum length is GroupMe's limit (OI-16). | Visible to every member of the Group | Bot |

The only possible partial result is a Bot on GroupMe that the Setup Page did not learn about (4c). `UC-BOT-select-existing-bot` lists it. The system never deletes a Bot on GroupMe.

**Related Use Cases:** `UC-BOT-choose-group`, `UC-BOT-select-existing-bot`, `UC-MSG-schedule-message`.
**Assumptions:** Any member of a Group can add a Bot to it.
**Open Issues:**

- Should the User be able to set an avatar image for the Bot (OI-17)?
- What is GroupMe's maximum length for a Bot name (OI-16)?

---

## MSG: Scheduled Messages

### UC-MSG-schedule-message: The User schedules a message

**UC ID and Name:** `UC-MSG-schedule-message`: Schedule a message
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** User
**Secondary Actors:** Backend
**Trigger:** A Bot has been selected or created during Setup.
**Description:** The User writes a message and chooses a future Send Time. The Setup Page sends the Bot ID, text and Send Time to the Backend, which stores it as a Scheduled Message. The Access Token is not sent.

**Preconditions:**

- PRE-1. The Setup Page has a selected Bot.

**Postconditions:**

- POST-1. A Scheduled Message with status Pending exists in the Backend for the selected Bot ID.
- POST-2. The Setup Page has not sent the Access Token to the Backend.

**Main Success Scenario:**

1. The Setup Page shows a message composer with the chosen Group's name, the Bot's name, a text field, and a Send Time field labeled with the User's time zone.
2. The User enters the text and the Send Time and submits.
3. The Setup Page validates the text and the Send Time.
4. The Setup Page converts the Send Time to UTC and sends the Bot ID, text, Send Time and time zone name to the Backend.
5. The Backend validates the request and stores the Scheduled Message with status Pending.
6. The Setup Page shows a confirmation with the Group, the Bot, the text, and the Send Time in the User's time zone.
7. The Setup Page offers to schedule another message (back to step 1 with the same Bot, or `UC-BOT-choose-group` for another Group) or Done.
8. The User chooses Done. The Setup Page discards the Access Token and shows the landing page.

**Extensions:**

- **2a. The User leaves without submitting:**
    - 2a1. Nothing is stored. The Access Token is lost with the page.
- **3a. The text is empty, only whitespace, or too long:**
    - 3a1. The Setup Page shows what is wrong and goes back to step 1, keeping what the User entered.
- **3b. The Send Time is missing, not valid, not in the future, or too far in the future:**
    - 3b1. The Setup Page shows what is wrong and goes back to step 1, keeping what the User entered.
- **4a. The Backend cannot be reached or times out:**
    - 4a1. The Setup Page tells the User the message may not have been scheduled and offers to retry. (A retry could store it twice. See OI-1: without a way to view Pending messages, the User can't check.)
- **5a. The Backend rejects the request as not valid:**
    - 5a1. The Setup Page shows the Backend's reason and goes back to step 1, keeping what the User entered.
- **5b. The Backend rejects the request because a rate limit was reached:**
    - 5b1. The Setup Page tells the User to try again later.
- **5c. The database is unavailable:**
    - 5c1. The Backend stores nothing and returns an error. The Setup Page tells the User to try again and goes back to step 1 with what they entered.
- **8a. The User closes the tab instead of choosing Done:**
    - 8a1. The Access Token is lost with the page, which has the same effect.

**Priority:** High
**Frequency of Use:** Once per Scheduled Message. This is the goal of the whole Setup flow.
**Requirements:** `FR-AUTH-done`, `FR-MSG-api-fields`, `FR-MSG-bot-id-format`, `FR-MSG-future-send-time`, `FR-MSG-max-horizon`, `FR-MSG-text-length`, `FR-MSG-client-validation`, `DI-send-time-utc`, `UI-local-time-display`, `UI-schedule-another`, `SEC-token-browser-only`, `SEC-bot-id-confidential`, `SEC-rate-limit`, `SI-backend-api`

**Associated Information:**

| Property name | Data type | Validation rule | Security or access concerns | Glossary reference |
|---|---|---|---|---|
| bot ID | string | Required. `FR-MSG-bot-id-format`. | Confidential. Sent to the Backend over HTTPS, never logged. | Bot ID |
| text | string | Required. At least 1 character after trimming, and no longer than GroupMe's maximum for Bot posts (`FR-MSG-text-length`). | Posted publicly into the Group | Scheduled Message |
| send time | UTC instant, entered as a date and time in the User's time zone | Required. In the future, and no more than _[N]_ days ahead. | none | Send Time |
| time zone | IANA name | Required. | none | Send Time |

Step 5 either stores the Scheduled Message or stores nothing.

**Related Use Cases:** `UC-BOT-select-existing-bot`, `UC-BOT-create-bot`, `UC-SND-send-scheduled-message`.
**Assumptions:** `AS-single-locale`.
**Open Issues:**

- How far in the future may a Send Time be (OI-9)?
- How does the Setup Page find out the User's time zone (OI-6)?
- Should the confirmation show a manage link for viewing or cancelling the message (OI-1)?

---

## SND: Sending

### UC-SND-send-scheduled-message: The Scheduler sends a Scheduled Message

**UC ID and Name:** `UC-SND-send-scheduled-message`: Send a Scheduled Message
**Created By:** Kanta Endo
**Date Created:** 2026-09-23
**Primary Actor:** Scheduler
**Secondary Actors:** GroupMe (Bots API)
**Trigger:** The Scheduler's periodic check finds a Pending Scheduled Message whose Send Time has passed.
**Description:** The Scheduler posts the message to its Group through its Bot, with no User credentials involved, and records what happened.

**Preconditions:**

- PRE-1. The Scheduled Message exists and has status Pending.
- PRE-2. Its Send Time has passed.

**Postconditions:**

- POST-1. The message has been posted to the Group once, under the Bot's name.
- POST-2. The Scheduled Message has status Sent and a sent-at time.

**Main Success Scenario:**

1. The Scheduler finds the due Scheduled Message.
2. The Scheduler claims it: it sets the status to Sending and records the claim time, and commits.
3. The Scheduler posts the text to GroupMe through the Bots API, using only the Bot ID.
4. GroupMe accepts the post.
5. The Scheduler sets the status to Sent and records when it was sent.

**Extensions:**

- **1a. The Send Time passed more than the allowed window ago (for example, the Backend was down):**
    - 1a1. The Scheduler sets the status to Failed with the reason "missed send window" and does not post it (`ROB-missed-send`).
- **2a. Another Scheduler instance has already claimed the message:**
    - 2a1. The row is locked or no longer Pending, so this Scheduler skips it. The use case ends for this instance.
- **3a. The Backend stops between step 2 and step 5 (crash, restart, deploy):**
    - 3a1. When the Scheduler starts again, it sets the message to Failed with the reason "outcome unknown" and does not post it again (`FR-SND-stuck-sending`).
- **4a. GroupMe says the Bot does not exist (it was deleted on GroupMe):**
    - 4a1. The Scheduler sets the status to Failed with the reason "bot no longer exists". No retry.
- **4b. GroupMe returns another client error:**
    - 4b1. The Scheduler sets the status to Failed with GroupMe's reason. No retry.
- **4c. GroupMe returns a server error, cannot be reached, or times out:**
    - 4c1. The Scheduler follows `ROB-send-retry`. If it gives up, it sets the status to Failed with the reason.

**Priority:** High
**Frequency of Use:** Once per Scheduled Message.
**Requirements:** `FR-SND-poll`, `FR-SND-claim`, `FR-SND-record-outcome`, `FR-SND-stuck-sending`, `SEC-send-without-token`, `SEC-bot-id-confidential`, `ROB-restart-survival`, `ROB-at-most-once`, `ROB-missed-send`, `ROB-send-retry`, `PER-send-punctuality`, `AVL-scheduler-always-on`, `CO-scheduler-in-process`, `CO-bots-api-only`

**Associated Information:**

The User is not told about the outcome in this release (`CI-no-user-notifications`). The only record is the Message Status.

Logs of send attempts identify the Scheduled Message by its ID, never by its Bot ID.

**Related Use Cases:** `UC-MSG-schedule-message`.
**Assumptions:** The Bot is still in its Group at the Send Time, and GroupMe does not stop it posting because the User who created it has since left the Group (OI-18).
**Open Issues:**

- How long after its Send Time may a message still be sent (OI-3)?
- What is the retry policy, and does GroupMe's `Idempotency-Key` make retries safe (OI-4, OI-21)?
- What happens when the User who created the Bot has left the Group (OI-18)?
