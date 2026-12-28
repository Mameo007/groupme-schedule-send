---
name: design-use-case
description: Design how to implement one use case and write the design to docs/design/, without writing any code. Use when the user wants to design or plan a use case (UC-*), or a requirement from section 3 of the implementation status document.
argument-hint: <UC-ID or requirement ID>, for example UC-AUTH-log-in
---

# Design a use case

Turn the target in `$ARGUMENTS` into a design document that a fresh session can build from without seeing this conversation. **Write no application code.** `/implement-use-case` does that later.

If no target is given, read `docs/implementation-status.md` and suggest the next use case that is Not started, preferring one that others depend on.

## 1. Read

- The target in `docs/use-cases.md`: every step, every extension, and its open issues.
- Each requirement it lists, in `docs/software-requirements-specification.md`.
- `docs/implementation-status.md`: what is built already, and any section 3 work that belongs with this target (for example, `UI-landing` with logging in). Suggest including it; the user decides.
- `docs/OPEN-ISSUES.md` for the issues that touch the target.
- `docs/project-glossary.md`. Use its terms in the design and in code names.
- `docs/design/architecture.md` if it exists, designs of related use cases, and the existing code.

The specification can be wrong. If something is ambiguous, contradictory, or a poor idea, say so and propose the edit. Don't silently work around it.

## 2. Settle the open questions

Ask the user about anything that would change the design, with a recommendation for each. For an open issue that has a **Proposed** answer, start from that answer. Never fill in an `_[N]_` placeholder without the user's decision.

If an issue needs research against the real GroupMe API, say what test would answer it. Don't guess the result.

## 3. Propose the design

Show the user a short version in the conversation: the approach, the main decisions with the alternative each one rejects, the files, and the review triage. **Then stop and wait for them to agree.** Write no files before that.

Design only what the use case and its requirements ask for. If something extra seems necessary, propose it as a new requirement.

## 4. Write the design

Work on the branch `design/<use-case-id>`, created from an up-to-date `main`, for example `design/uc-auth-log-in`. Write `docs/design/<use-case-id>.md` with the identifier in lowercase, for example `docs/design/uc-auth-log-in.md`. Cite requirements by identifier; don't copy their text.

```markdown
# Design: <UC-ID>

**Status:** Approved <date>
**Covers:** <use case and any section 3 requirements>
**Depends on:** <other designs or use cases, or none>

## Approach
A few sentences: how it works and why this way.

## Flow
A Mermaid sequence diagram. Label interactions with the use case step they implement.

## Files
| File | New or changed | Purpose | Requirements |

## Interfaces and data
Endpoints, function signatures other files rely on, tables, and error responses. Leave out what does not apply.

## Decisions
Each decision, the alternative it rejects, and why.

## Review triage
| File | Level | Why | What to check |

## Tests
One row for the main success scenario and one for every extension, plus one for each requirement those don't cover. Mark the checks that must be done by hand.

## Build order
Critical files first, then the rest.

## Changes made during implementation
None yet.
```

**Review triage** decides what the user reads during implementation. Give every file one level:

- **Foundation**: other files depend on it, so a mistake spreads. For example, a database model, shared module, or API contract.
- **Security**: it handles the Access Token, Bot IDs, untrusted input, response headers, logging, or rate limits. If a file is both, use Security and say what depends on it.
- **Skim**: nothing depends on it, and a mistake is easy to see and fix. For example, styling or static text.

Foundation and Security files are the critical ones. Keep that set small: if nearly everything is critical, split the files so the critical logic sits in fewer of them.

Decisions that apply to more than one use case (folder layout, configuration, error format, test tools) go in `docs/design/architecture.md`. Create it with the first design, and have later designs link to it.

## 5. Update the other documents

- `docs/implementation-status.md`: set the use case to **Designed** in the summary and link the design from its section. Requirement rows stay Not started.
- For each question the user answered: move it to Resolved in `docs/OPEN-ISSUES.md`, and put the answer in the SRS, use case, or glossary.
- When you change the SRS or the use cases, add a row to its revision history and raise its version.

## 6. Check and hand off

Reread the design as someone who has not seen this conversation. Anything they would have to guess, and could get wrong, belongs in the document.

Commit, push the branch, and open a pull request without asking again. Write its description from `.github/PULL_REQUEST_TEMPLATE.md`, with the use case under "Traces to" and the decisions most likely to be wrong under "Reviewer focus". Never merge it yourself.

Show the user what changed and link the pull request. Then tell them to merge it, run `/clear`, and run `/implement-use-case <UC-ID>`.
