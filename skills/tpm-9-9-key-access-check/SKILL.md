---
name: tpm-9-9-key-access-check
description: Compares who can use signing keys and store accounts with the staff list and last quarter's uses (Play 9.9 of The AI-Native Technical Program Manager's Field Manual). Use every quarter, and when someone with access leaves.
---

# Key Access Check (Play 9.9)

Find access one person or any agent could misuse. Don't change any access.

## Inputs

- The access list for each key and store account: people, service accounts and agents.
- The current staff list with roles.
- Last quarter's uses, with who requested and who approved each one.

## Steps

1. List people with access who aren't on the staff list or have changed role.
2. List keys or accounts that one person or one machine can use alone.
3. List uses where the requester and the approver were the same person.
4. List any agent identity or shared account with access, and any alerts from agents trying to use them.
5. List accounts with fewer than two administrators.

## Output

Five lists, with exact names from the sources.

## Limits

- Where a name might match but you can't be sure, write CHECK.
- Never suggest removing the last administrator.
