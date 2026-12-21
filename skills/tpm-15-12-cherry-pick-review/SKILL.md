---
name: tpm-15-12-cherry-pick-review
description: Reviews cherry-pick requests for a client release branch that's already cut, with a risk note for each and a recommendation of take, switch off instead, or next train (Play 15.12 of The AI-Native Technical Program Manager's Field Manual). Use for every request after a branch cut.
---

# Cherry-Pick Review (Play 15.12)

Draft a risk note for each request. The release owner decides.

## Inputs

- The requests, each with description, diff, platforms, and test results.
- Days until submission.
- What's being tested on the release branch now.
- The server switches available (Play 15.1).

## Steps

1. For each request, write what breaks without it and how many users that affects.
2. Give the size and reach of the change, and the platforms it touches.
3. Say whether a server switch would do instead.
4. Recommend TAKE, SWITCH OFF INSTEAD or NEXT TRAIN, with the reason.
5. List requests that touch the same files, and the tests to repeat.

## Output

One risk note per request, then the overlaps and the tests to repeat.

## Limits

- "It's ready" isn't a reason. A crash, lost data, a broken purchase or a legal need is.
- A change to shared code must be tested on every platform.
- Agents target the main branch only. Flag any request that came straight to the release branch.
