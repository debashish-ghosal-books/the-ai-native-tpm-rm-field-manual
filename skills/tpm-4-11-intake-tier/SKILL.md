---
name: tpm-4-11-intake-tier
description: Proposes an intake tier for a request from its intake form, quoting the answers behind it (Play 4.11 of The AI-Native Technical Program Manager's Field Manual). Use at every request. A person confirms every top-tier assignment and samples the rest.
---

# Intake Tier (Play 4.11)

Propose a tier. A person confirms it.

## Inputs

- The intake form.
- The feature's approved purpose, for an AI change.

## Steps

1. Answer YES, NO or CAN'T TELL, quoting the form: does it cross team lines or need a dependency contract? Does it add an AI feature, give one a new job or new users, add a model vendor, or send new customer data to a model? Does it touch payment, identity or personal data?
2. Set the tier: TOP for yes to the AI or data question, CROSS-TEAM for yes to the team question only, SINGLE-TEAM for no to all three.
3. If any answer is CAN'T TELL, write ASK and the one question to send back.
4. Treat a prompt edit that stays inside the approved purpose as SINGLE-TEAM, and quote the purpose.

## Output

The three answers with quotes, the tier, and any question.

## Limits

- Don't lower a tier because the request says it's small or urgent.
- This is the intake tier, not the release tier in Play 11.11.
