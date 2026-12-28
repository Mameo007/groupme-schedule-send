---
name: implement-use-case
description: Implement one use case from its approved design in docs/design/, stopping after the critical code so the user can review and understand it.
argument-hint: <UC-ID or requirement ID>, for example UC-AUTH-log-in
disable-model-invocation: true
---

# Implement a use case

Build the target in `$ARGUMENTS` from `docs/design/<use-case-id>.md`. The user wants to understand the critical code, not just receive it, so **you stop once it is written and continue only when they say so.**

## 1. Check that you can start

- **The design exists and says Approved.** If not, stop and tell the user to run `/design-use-case` first. Don't design it here.
- **The session is fresh.** If this conversation contains the design discussion or unrelated work, ask the user to run `/clear` and start again. The design document has to be enough on its own.
- **The work has not already begun.** Check the branch, the uncommitted changes, and the status document. If it has, work out which step it reached and continue from there. If you can't tell whether the user has reviewed the critical code, treat it as not reviewed.

If no target is given, list the use cases marked Designed in `docs/implementation-status.md`.

## 2. Read

Read the design, `docs/design/architecture.md`, the use case, the requirements it lists, the glossary, and the code the design touches.

`/design-use-case` creates `architecture.md` with the first design. If it is missing, stop and tell the user, because the folder layout, configuration, error format, and test tools have not been decided. Don't choose them here.

If the documents contradict each other or leave a decision open, ask before you build on it.

Tell the user in a few lines what you will build and which files are critical, then go on.

## 3. Build the critical code

Work on the branch `implement/<use-case-id>`, created from an up-to-date `main`, for example `implement/uc-auth-log-in`. If the design's pull request is not merged yet, stop and ask the user to merge it first. Build only the files marked **Foundation** or **Security** in the design's review triage, with their tests. Run those tests. If a critical file can't run without a small part of another file, use the smallest stub that works and say so.

Ask before adding a dependency that the design does not name.

## 4. Stop for review

Leave this code uncommitted so the user can read it as a diff. Give them a review guide:

1. **The big picture** in two or three sentences: what these files do together.
2. **The files in reading order**, each with:
    - its level (Foundation or Security) and a `path:line` link to where to start
    - what it does, and which files depend on it or will depend on it
    - what goes wrong if it is incorrect
    - one to three specific things to check
3. **Anything that differs from the design**, and why.
4. **Test results**, including failures.

Then ask whether they have questions or want changes, and **end your turn. Write nothing else until the user tells you to continue.** A question from them is not permission to continue: answer it, then wait. If they ask for a change, make it, rerun the tests, and show what changed.

When they approve, commit the critical code and go on.

## 5. Build the rest

Build the remaining files and tests in the design's order, in commits that are easy to read.

Stop again, with the same kind of guide, if:

- a file marked Skim turns out to be Foundation or Security
- you have to change critical code the user already reviewed
- the design turns out to be wrong in a way that changes behavior, an interface, or the data

Decide smaller details yourself and note them for step 7.

## 6. Verify

- Every row in the design's test list has a passing test or is listed as a hand check. Tests assert what the use case requires, not what the code happens to do. Never loosen a test to make it pass.
- Run the full test suite.
- Give the user the hand checks: how to start the app, then one line for each thing to look at. Record only the checks they confirm.

## 7. Update the documents

- **`docs/implementation-status.md`**: update the status, files, and counts by the rules at the top of that document. Update shared requirements where they are tracked, and the count of every use case that lists them. Use Verified only if the main success scenario and every extension were tested.
- **The design document**: make it describe what was built, and list each difference and its reason under "Changes made during implementation".
- **The SRS, use cases, glossary, open issues, and README**: fix whatever the work showed to be wrong or out of date. Ask the user before changing what a requirement or use case means, and add a row to the revision history. New unanswered questions go in the open issues.

## 8. Finish

Commit, then give the user a final triage of every changed file:

- **Reviewed**: critical files they have already read
- **Read now**: critical files that are new or changed since their review
- **Skim**: everything else, one line each

Also list what is untested, and every document you changed. Then push the branch and open a pull request without asking again. Never merge it yourself. Write its description from `.github/PULL_REQUEST_TEMPLATE.md`, with the design document under "Traces to" and the critical files under "Reviewer focus". Once the pull request has a number, fill in "Changed in" and "Last changed" in the status document and push that to the same pull request.
