---
name: tpm-8-12-template-gap-check
description: Compares a service with the starter template and lists the release defaults it lacks (Play 8.12 of The AI-Native Technical Program Manager's Field Manual). Use when checking existing critical-path services against the template, or after the template changes.
---

# Template Gap Check (Play 8.12)

Compare one service with the starter template and list what's missing for a safe release. Don't generate the missing files.

## Inputs

- The template's file list and the contents of its release files.
- The service's file list and the same files.
- The service's pipeline configuration.

## Steps

1. Check each default the template sets. Usually that means the central gates in the pipeline, flags with owners and removal dates, and a rollback runbook. It also means a health dashboard, the agent instruction file with the release rules, and the schema change check.
2. Open each file you mark as present. Count it as missing when it's empty or still holds placeholder text. A file without the fields the template has counts as missing too, such as a flag with no owner or removal date.
3. For each gap, say what could happen in a release without it and roughly how big the fix is (minutes, hours or days).

## Output

A table with item, in the template, in the service, risk without it and size of fix, ordered by what would hurt most in the next release.

## Limits

- Report what the files show. Mark a default NOT CHECKED when it could be in a file you don't have, such as a shared pipeline.
- A person checks a sample of the items marked present before the list goes to the team that runs the service.
