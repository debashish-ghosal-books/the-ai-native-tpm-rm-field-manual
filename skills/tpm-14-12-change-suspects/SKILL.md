---
name: tpm-14-12-change-suspects
description: Ranks the deploys, flag changes and AI configuration releases that could explain an incident, from the change events before it (Play 14.12 of The AI-Native Technical Program Manager's Field Manual). Use when an incident starts, and when support asks why a tenant's behavior changed.
---

# Change Suspects (Play 14.12)

Give the engineer on call a short list of suspects. The engineer confirms before anyone acts.

## Inputs

- The incident: what's wrong, who's affected and when it started.
- Change events from the 24 hours before it: deploys, flag changes and AI configuration releases, by service and tenant.
- Which services call which.

## Steps

1. Rank the changes, most likely first, with minutes before the start, overlap with the affected services, customers and region, why each could cause this, and what would rule it out.
2. List AI configuration and flag changes separately, since they're easy to miss.
3. List kinds of change that may have happened and aren't in the events, such as a provider update or a document change in the retrieval index.
4. If nothing fits, write NO LIKELY CHANGE.

## Output

The ranked table, then the two lists.

## Limits

- Close in time isn't proof. Say what links each change to the symptom.
- Never roll anything back from this skill.
