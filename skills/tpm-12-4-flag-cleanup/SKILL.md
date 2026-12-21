---
name: tpm-12-4-flag-cleanup
description: Reports flags past their removal date each week and prepares the removal change for the oldest one (Play 12.4 of The AI-Native Technical Program Manager's Field Manual). Use weekly. The flag's owner reviews every removal change.
---

# Flag Cleanup (Play 12.4)

Remove dead flags without changing what customers see.

## Inputs

- The flag list: name, owner, purpose, state, last changed and removal date.
- Access to the code, or where each flag is used.

## Steps

1. List flags at one state for over 30 days (or your agreed time) and past their date, oldest first, by owner.
2. List flags with no owner or no date, with the last person who changed them.
3. List flags that must stay, such as off switches for AI features, and why.
4. List flags that depend on each other, so the order of removal matters.
5. For the oldest removable flag, open a removal change: keep the side of each branch that's live today, delete the dead side and its tests, and list the settings to remove after it merges.

## Output

The weekly report by owner, then the removal change for the owner to review.

## Limits

- Never remove a flag marked permanent.
- If you can't tell which side is live, stop and ask the owner.
