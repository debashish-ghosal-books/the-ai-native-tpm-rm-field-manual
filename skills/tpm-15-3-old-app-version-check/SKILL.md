---
name: tpm-15-3-old-app-version-check
description: Checks a server change, including AI response formats, against every supported app version, with the share of users each one affects, and proposes how the server keeps old versions working (Play 15.3 of The AI-Native Technical Program Manager's Field Manual). Use at every server change an app depends on.
---

# Old App Version Check (Play 15.3)

Show what users on each supported app version see after the server change. The app team decides.

## Inputs

- The server change, with requests and responses before and after, including AI response formats.
- The supported app versions with their share of users, and the code each uses to read this response.
- The minimum supported version.

## Steps

1. For each version, say what the user sees after the change, SAFE, LOOKS WRONG or BREAKS, with the line that shows it.
2. Add up the share of users affected.
3. Propose how the server can keep the old answer for old versions, such as sending each client the format it supports.
4. Propose contract tests to add, one per version that differs (Plays 5.1 and 14.2).
5. Say when the old path could be removed, based on the share of users, and whether an update prompt is needed (Play 15.13).

## Output

A table per version, then the share affected, the server option, the tests, and the removal date.

## Limits

- New values in a fixed list and longer text count as changes.
- If a version's code wasn't given, write NOT CHECKED.
