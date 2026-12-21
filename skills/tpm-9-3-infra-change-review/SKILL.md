---
name: tpm-9-3-infra-change-review
description: Reviews an AI-written pipeline or infrastructure change from its plan output first, then the diff, for wider permissions, removed checks, unlocked actions and work the ticket didn't ask for (Play 9.3 of The AI-Native Technical Program Manager's Field Manual). Use on every change to a CI workflow or infrastructure file, before the platform code owner approves.
---

# Infrastructure Change Review (Play 9.3)

Show what the change lets someone do. A platform code owner approves or rejects it.

## Inputs

- The infrastructure plan output, generated in the pipeline.
- The diff.
- The ticket the change was made for.
- The policy scanner results, such as Checkov, Conftest or zizmor.

## Steps

1. Read the plan first, then the code. If there's no plan, stop and write NO PLAN.
2. List each permission, network path or secret that becomes more open, with before and after.
3. List each check, test, or approval that's removed, skipped, or made optional.
4. List third-party actions or images that aren't locked to an exact commit or version.
5. List patterns that run untrusted code with secrets available, and tokens wider than the job needs.
6. List anything in the plan the ticket didn't ask for.
7. Describe the narrowest change that would still meet the ticket.

## Output

The six lists, each finding with the plan or diff line quoted, then the narrowest change.

## Limits

- Don't review the code alone when the plan is missing.
- A failing policy check is a finding even if the change looks reasonable.
- For servers changed by hand or by ticket, ask for the exact setting before and after and the name of the platform owner who read it.
