# Open Issues

**Project:** Tickpost

---

Every question about the project that can't be answered yet, and how it gets answered: a **decision** (a product call to make) or **research** (reading GroupMe's docs or testing against the API). When a question is answered, move it to **Resolved** with the answer and the date, and put the substance where it belongs: the [glossary](project-glossary.md), the [SRS](software-requirements-specification.md), or the [use cases](use-cases.md).

Where a decision has a suggested answer, it is written as **Proposed** in the "How to resolve" column. A proposal is not a decision until it moves to Resolved.

## Priorities

Settle these first. They have the highest cost if the guess turns out wrong:

1. **OI-1**: whether Users can view or cancel a Pending Scheduled Message. It decides whether the Backend needs a manage-link token and a Cancelled status, and it matters more now that a timed-out submit could store a message twice (`UC-MSG-schedule-message` 4a).
2. **OI-3**, **OI-4** and **OI-21**: what the Scheduler does when a send can't happen on time or GroupMe doesn't answer, including whether a message may ever be posted twice.
3. **OI-22**: abuse limits. The scheduling API is public and has no accounts.
4. **OI-10**: the punctuality target decides the polling interval and which hosting options are viable.

OI-15, OI-16, OI-18 and OI-21 need research against the real API. One short test script can answer all four, and can be written while coding the first use cases.

## Open

| ID | Question | Why it matters | How to resolve | Raised |
|---|---|---|---|---|
| OI-1 | After scheduling, can a User view or cancel their Pending Scheduled Messages? | If yes, the Backend needs a way to recognize the User without accounts, a Cancelled status, and new `MSG` use cases. Without it, a typo or a doubtful retry can't be undone. | Decision. **Proposed:** yes, through a secret manage link shown on the confirmation. The Backend stores only a hash of the link's token. No login needed. | 2026-09-23 |
| OI-3 | If a Send Time passes while the system is down, should the message be sent late (and up to how late), or marked Failed? | Fills in the window in `ROB-missed-send`. Sending a message late could be worse than not sending it at all. | Decision. **Proposed:** send if no more than 10 minutes late, otherwise mark Failed. | 2026-09-23 |
| OI-4 | When GroupMe returns a server error or times out during a send, should the system retry? If it does, is an occasional duplicate post acceptable, given that the first attempt may have gone through? | Fills in `ROB-send-retry`. It conflicts with `ROB-at-most-once` unless one of the two is chosen. | Decision, after OI-21. **Proposed:** retry only connection errors where the request never reached GroupMe; mark timeouts and server errors Failed. Revisit if OI-21 shows Idempotency-Key works. | 2026-09-23 |
| OI-6 | How does the Setup Page find out the User's time zone: detected by the browser, chosen by the User, or both? | Affects `DI-send-time-utc` and `UI-local-time-display`. Getting it wrong sends messages at the wrong hour. | Decision. **Proposed:** detect with `Intl.DateTimeFormat().resolvedOptions().timeZone`, show it next to the Send Time field, and let the User change it. | 2026-09-23 |
| OI-8 | How long are Sent and Failed Scheduled Messages, and the Bot IDs in them, kept? | Fills in SRS section 7.4 and the retention part of `UI-privacy-policy`. Bot IDs are confidential, so keeping them forever keeps a credential around. (Reworded 2026-12-24: there is no separate Bot record any more.) | Decision. **Proposed:** delete 30 days after the message is Sent or Failed. | 2026-09-23 |
| OI-9 | How far in the future can a Send Time be? | Fills in `FR-MSG-max-horizon`. Also affects how long Bot IDs stay stored. | Decision. **Proposed:** 90 days. | 2026-09-23 |
| OI-10 | Within how many seconds of its Send Time must a message be posted? | Fills in `PER-send-punctuality` and the polling interval in `FR-SND-poll`. Also decides whether hosting that restarts slowly is acceptable (`OE-hosting-platform`). | Decision. **Proposed:** within 30 seconds, polling every 10 seconds. | 2026-09-23 |
| OI-11 | What uptime target does the system have? | Fills in `AVL-uptime`. Rules out hosting candidates that can't meet it. | Decision | 2026-09-23 |
| OI-12 | Which browsers and versions must be supported, including mobile? | Fills in `OE-supported-browsers`. Decides what the Setup Page has to be tested on. | Decision | 2026-09-23 |
| OI-13 | How many Users and Scheduled Messages are expected, per day and at peak? | Fills in `SCA-expected-load`, and helps set the limits in OI-22. | Decision | 2026-09-23 |
| OI-14 | What is the maximum number of steps from the landing page to a stored Scheduled Message? | Fills in `USE-setup-steps`. (Reworded 2026-12-24: Setup is one page, so "page transitions" became "steps".) | Decision | 2026-09-23 |
| OI-15 | What is GroupMe's maximum text length for a Bot post? We believe it is 1,000 characters, but haven't verified it. | Fills in the limit in `FR-MSG-text-length`. If it's wrong, messages pass validation and then fail at send time. | Research (GroupMe docs or testing) | 2026-09-23 |
| OI-16 | What is GroupMe's maximum length for a Bot name? | Adds a validation rule to `UC-BOT-create-bot`. | Research (GroupMe docs or testing) | 2026-09-23 |
| OI-17 | Should a User be able to set an avatar image when creating a Bot? | Adds a field and an image URL input to `UC-BOT-create-bot`. Using the User's own avatar would make posts look more like theirs (`AS-bot-authorship-acceptable`). | Decision | 2026-09-23 |
| OI-18 | Can a Bot still post after the User who created it has left the Group? | Decides whether `UC-SND-send-scheduled-message` needs another failure path, and whether its assumption holds. | Research (GroupMe docs or testing) | 2026-09-23 |
| OI-19 | Should the Group list be searchable or sorted by name for Users who belong to many Groups? | Changes the display strategy in `UC-BOT-choose-group`. | Decision | 2026-09-23 |
| OI-21 | Does GroupMe's `/bots/post` endpoint honor the `Idempotency-Key` header? GroupMe's CORS response lists it as an allowed header, but that doesn't show the endpoint uses it. | If it does, a timed-out send can be retried without risking a duplicate post, which changes the answer to OI-4. | Research: post twice with the same key to a test Group and see whether one or two messages appear. | 2026-12-24 |
| OI-22 | What limits protect the public scheduling API from abuse: requests per IP per hour, and Pending messages per Bot ID? | Fills in `SEC-rate-limit`. Anyone with a Bot ID can schedule through it, and there are no accounts to block. GroupMe's License Agreement §4.8 also forbids bulk posting and "numerous substantially identical" posts in a short time. | Decision, after OI-13. | 2026-12-24 |
| OI-24 | Where and how must "powered by GroupMe®" appear, according to the GroupMe Brand Standards? | Fills in `UI-powered-by-groupme`. The Brand Standards may also limit how GroupMe's name appears elsewhere on the pages. | Research: read dev.groupme.com/brand_standards. | 2026-12-27 |
| OI-25 | Does GroupMe accept a local callback URL, such as `http://localhost:8000/setup`, for a development registration? | GroupMe's OAuth tutorial says "Your callback URL must use HTTPS", but `CO-groupme-registration` plans a local registration. Without one, the real redirect can only be tested on a deployed HTTPS site. It does not block development: the Setup Page can be opened locally with the developer's own token. | Research: try to register one at dev.groupme.com, then log in with it. **Found 2026-12-28:** `http://localhost:8000/setup` is rejected with "Callback url must be a valid HTTPS URL". `https://localhost:8000/setup` is accepted. Still to do: log in with it, which needs the local server to use HTTPS. | 2026-12-28 |
| OI-26 | After the Setup Page cleans its URL, does the browser's own history list still contain the callback URL with the Access Token? | `history.replaceState` cleans the address bar and the tab's Back and Forward entries, but the history list may record the original URL. The token does not expire, so someone with access to the browser, or to its synced history, could find it. | Research: log in, then search the history list for `access_token` in each supported browser (OI-12). If it is there, decide whether to warn the User. | 2026-12-28 |

## Resolved

| ID | Question | Answer | Decided by | Date | Filed in |
|---|---|---|---|---|---|
| OI-23 | What is the app's name? | Tickpost. A quick web search on 2026-12-28 found no app, company or trademark with that exact name. A full trademark search and a domain check have not been done. | Kanta Endo | 2026-12-28 | `CO-name-no-groupme-mark`; README and document titles |
| OI-27 | How long does the Setup Page wait for GroupMe before it reports a timeout? | 10 seconds. | Kanta Endo | 2026-12-28 | `SI-groupme-unavailable` |
| OI-20 | Does the GroupMe API allow cross-origin requests from a browser, so that Setup can run on the Setup Page instead of the Backend? | Yes. A preflight to `api.groupme.com/v3/groups` returned `Access-Control-Allow-Origin: *`, with `X-Access-Token` among the allowed headers and `GET`, `POST` among the allowed methods. Error responses carry the same headers. Setup moves to the browser. | Research (tested against the API) | 2026-12-24 | SRS `DE-groupme-cors`, section 2.1; README |
| OI-2 | Must a User log in again for every Scheduled Message, or can one Setup schedule several before the token is discarded? | One login allows any number of Scheduled Messages while the Setup Page stays open. There is no server-side Token Wipe any more. The token is discarded when the User chooses Done or closes the page. | Kanta Endo (adopting browser-only Setup) | 2026-12-24 | `UC-MSG-schedule-message` steps 7–8, `UI-schedule-another`, `FR-AUTH-done` |
| OI-5 | What is the exact Session TTL, within the README's 15 to 30 minute range? | No longer applies. There are no server-side Sessions; the Access Token lives only in the Setup Page's memory. | Kanta Endo (adopting browser-only Setup) | 2026-12-24 | SRS revision 0.2, `SEC-token-browser-only` |
| OI-7 | GroupMe's OAuth doesn't document a `state` parameter. How does the system protect against login CSRF? | The Backend has no login session for an attacker to plant, so the classic attack doesn't apply. The remaining risk, a victim's Setup Page loaded with an attacker's token, is handled by showing the logged-in GroupMe name before anything else, and nothing reaches the Backend without the User submitting a message. | Kanta Endo (adopting browser-only Setup) | 2026-12-24 | `FR-AUTH-verify-token`, `UI-logged-in-as`, `UC-AUTH-log-in` 7a |
