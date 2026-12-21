---
name: tpm-8-2-merge-readiness-check
description: Compares an agent's pull request with the team's merge checklist before review (Play 8.2 of The AI-Native Technical Program Manager's Field Manual). Use when a change written by a coding agent is ready for its human reviewer.
---

# Merge Readiness Check (Play 8.2)

Report gaps between a pull request and the merge checklist. Don't review code style.

## Inputs

- The team's merge checklist.
- The pull request description, the diff and the list of files changed.
- The CI results, with the commit each run used.
- The ticket the change is for.

## Steps

1. For each checklist item, mark PRESENT or MISSING and quote the line or file that shows it.
2. Flag each claim in the description that the diff or the CI results don't support. Watch for "no data change" next to a new migration file, and "tests pass" with no run on the latest commit.
3. List behavior changes in the diff that have no flag.
4. List files changed that the ticket didn't mention.
5. Suggest which command the reviewer should rerun: the one closest to the change's risk, such as the contract check for an interface change or the migration test for a schema change.

## Output

The checklist table, then the unsupported claims, uncovered behavior changes and unexpected files, then the command to rerun and why.

## Limits

- Your findings are questions for the author. The second person still approves.
- If you can't tell whether a change alters behavior, list it as a question.
