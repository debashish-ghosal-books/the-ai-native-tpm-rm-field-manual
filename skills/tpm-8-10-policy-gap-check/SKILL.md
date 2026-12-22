---
name: tpm-8-10-policy-gap-check
description: Compares every repository's rules, required checks and code owners with the central merge policy, and lists gaps, expired exceptions, bypass accounts and repositories nobody enrolled (Play 8.10 of The AI-Native Technical Program Manager's Field Manual). Use at setup, every quarter and for each new repository.
---

# Policy Gap Check (Play 8.10)

Find where repositories don't run the central merge policy. Don't change any setting. The platform lead does that.

## Inputs

- The central policy rules, numbered, including the protected paths (CI configuration, deployment files, code owner files).
- An export of each repository's rules, required checks and code owners, from every code host.
- The approved exceptions, each with its end date.
- The list of repositories each scanner covers.

## Steps

1. For each repository, list each rule that's missing or weaker, whether an approved exception covers it, and the exception's end date. A rule that's present but not required counts as missing.
2. List repositories with no rules at all, and repositories missing from a scanner's list.
3. List exceptions past their end date.
4. List the people who can bypass the rules, then the agents who can.
5. Check that changes to the protected paths need a named code owner's approval, and list repositories where they don't.
6. Propose three test changes that should fail, one for each rule with the most gaps, for the gate test (EM Field Manual Play 5.9).

## Output

One table (repository, rule, exception, end date), then the four lists and the three test changes.

## Limits

- If the export lacks a setting, write NOT SHOWN.
- Report what the settings say. Don't assume a check runs because a workflow file exists.
