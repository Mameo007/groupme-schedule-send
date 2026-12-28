# Project Glossary

**Project:** GroupMe Scheduled-Send Web App
**Version:** 0.3

---

## Conventions

- The term itself is the identifier. Cite a term by writing it, with the spelling used here.
- One entry per concept. Synonyms are listed under the entry, not given their own.
- Entries are alphabetical.
- Definitions describe the concept, not its implementation.
- Where GroupMe already has a word for something, this project uses GroupMe's word.

## Revision History

| Date | Version | Description | Author |
|---|---|---|---|
| 2026-09-23 | 0.1 | Initial terms from the README | Kanta Endo |
| 2026-12-24 | 0.2 | Browser-only Setup: removed Session, Session TTL and Token Wipe; added Backend, Callback Page, Setup Page and the Sending status | Kanta Endo |
| 2026-12-28 | 0.3 | Access Token, Backend: the callback request carries the token to the Backend, which ignores it | Kanta Endo |

---

## Definitions

### Access Token

The credential GroupMe issues when a User logs in through OAuth. Anyone holding it can act as that User across their whole GroupMe account. In this system it is kept only in the memory of the Setup Page in the User's browser. It passes through the Backend once, in the callback URL, and the Backend never reads, logs or stores it.

**Not to be confused with:** Bot ID, which only lets its holder post into one Group.

**Source:** GroupMe OAuth (see Implicit Grant). As far as we know it does not expire on its own; it stays valid at GroupMe until the User revokes it. Discarding it in this system does not revoke it.

### Backend

The server side of this system: a small JSON API that stores Scheduled Messages, and the Scheduler that sends them. It never uses, logs or stores an Access Token.

**Not to be confused with:** the Setup Page, which runs in the User's browser.

### Bot

A GroupMe participant that belongs to exactly one Group and posts messages under its own name, not under a User's. In this system a Bot only posts Scheduled Messages. It does not read or reply to anything in the Group.

**Not to be confused with:** a conversational chatbot. It is also not the User: members of the Group see the Bot's name on the message, not the User's name.

**Source:** GroupMe Bots API.

### Bot ID

The identifier GroupMe assigns to a Bot. Posting through the Bots API needs the Bot ID and nothing else, so no Access Token is needed when a message is sent. That also means anyone who has a Bot ID can post into its Group, so this system treats it as confidential.

### Bots API

The part of the GroupMe API used to create Bots, list them, and post messages through them. Creating and listing Bots need an Access Token, and the Setup Page does this from the browser. Posting needs only a Bot ID, and the Scheduler does this from the Backend.

**Not to be confused with:** Messages API.

### Callback Page

The URL registered with GroupMe that the browser returns to after the User approves the app, carrying the Access Token as a query parameter. In this system the Callback Page is the Setup Page itself.

### Group

A GroupMe group chat the User is a member of. A Scheduled Message is always sent to one Group, through a Bot that belongs to that Group.

**Not to be confused with:** a GroupMe direct message between two people. Bots cannot post into direct messages, so those are out of scope.

### Implicit Grant

The only OAuth flow GroupMe supports. The User approves the app on GroupMe's site, and GroupMe redirects the browser to the Callback Page with the Access Token in the URL. There is no authorization code, no token request, and no refresh token.

### Message Status

Where a Scheduled Message is in its lifecycle:

- **Pending**: stored and waiting for its Send Time.
- **Sending**: claimed by the Scheduler, which is posting it now. A message never goes back from Sending to Pending.
- **Sent**: GroupMe accepted the post.
- **Failed**: the Scheduler could not send it, or cannot tell whether the post went through. The failure reason is recorded.

A **Cancelled** status would also be needed if cancelling a Scheduled Message becomes part of the scope. That has not been decided yet.

### Messages API

The part of the GroupMe API that posts messages as the User. This system deliberately does not use it for sending, because the Access Token would then have to be kept until the Send Time.

**Not to be confused with:** Bots API.

### Scheduled Message

A piece of text that a User has asked to be posted to a Group, through a specific Bot, at a specific Send Time. It is the core record of the system, and the only thing the Backend stores.

### Scheduler

The background part of the Backend that finds Scheduled Messages whose Send Time has arrived and posts each one through its Bot. It works without any User credentials.

### Send Time

The moment a Scheduled Message should be posted. The User enters it in their own local time. The system stores it as an absolute instant (UTC), so it means the same moment no matter where the server runs.

### Setup

The sequence during which the system needs the User's Access Token: log in, choose a Group, select or create a Bot, and schedule one or more messages. Setup happens entirely on the Setup Page. It ends when the User chooses Done, closes the tab, or reloads the page.

### Setup Page

The single web page, running in the User's browser, that carries out Setup. It holds the Access Token in memory, calls GroupMe directly, and sends only Scheduled Message details to the Backend. It never reloads during Setup, so the Access Token never has to be stored.

**Not to be confused with:** the Backend.

### User

A person with a GroupMe account who uses this system to schedule a message. The User has no account in this system, and the Backend never learns who they are.
