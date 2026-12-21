---
name: tpm-9-2-license-match-triage
description: Sorts snippet-scanner matches in AI-written code against the company's license rules, worst first, so a person can decide on each one (Play 9.2 of The AI-Native Technical Program Manager's Field Manual). Use at each release candidate.
---

# License Match Triage (Play 9.2)

Sort the matches, so a person can decide. This isn't legal advice, and nothing here clears a match.

## Inputs

- Scanner output, such as SCANOSS: file, lines, match percent, matched project, license.
- The company's license rules, which sort each license into allowed, needs review, or not allowed.
- Decisions already recorded on earlier matches.

## Steps

1. Put each match in one group:
   - ROUTE TO LEGAL: license not allowed or unknown.
   - ADD NOTICE: allowed with attribution.
   - LIKELY COMMON CODE: short or standard code many projects share, with the reason.
2. Order the table worst first: file and lines, size of the match, license, the company rule, the group.
3. Show both licenses when the scanner gives two.
4. Mark matches that already have a recorded decision, with a link to it.

## Output

One table, worst first, then a count per group and the matches that go to legal or the open source office.

## Limits

- Never mark a match as fine because it's small. Say why it's common, or route it.
- The decision on each match is recorded with the change by a person.
