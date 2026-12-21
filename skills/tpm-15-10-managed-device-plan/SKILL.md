---
name: tpm-15-10-managed-device-plan
description: Works out when each release really reaches devices that IT teams, stores or platform owners control, and what to ask each group (Play 15.10 of The AI-Native Technical Program Manager's Field Manual). Use at program start for each device group, then at every build, and when a platform owner publishes new requirements.
---

# Managed Device Plan (Play 15.10)

Plan from the date each group installs, not your release date.

## Inputs

- Device groups: number, who manages them, versions installed, update windows, testing period, blocked addresses and freeze dates.
- The next three releases with dates.
- The AI features in them and the addresses each calls.
- For TVs and consoles, the platform owner's current and previous requirements, if your agreement allows sharing them with your AI provider.

## Steps

1. With code, compute for each group the date each release arrives: the next update window after its testing period, skipping freezes.
2. List versions you have to keep supporting because of that.
3. Draft the requests each group needs, such as opening an address or approving an AI feature, with the last date to send them.
4. List releases that miss a window, the next one, and what to switch off for a group until its IT team agrees.
5. When requirements change, list what changed since the last version, for an engineer to turn into checks.

## Output

Per group: arrival dates, versions to support, requests with dates, and what to switch off. Then any requirement changes.

## Limits

- Unknown facts go in a list of questions per group.
- If the agreement doesn't allow sharing the platform documents, don't read them here. Use an approved internal model or compare by hand.
