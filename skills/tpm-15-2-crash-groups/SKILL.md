---
name: tpm-15-2-crash-groups
description: Groups crash reports from a staged store rollout by cause, links new groups to likely changes, and compares the new version with the old (Play 15.2 of The AI-Native Technical Program Manager's Field Manual). Use during every staged store rollout, at each stage.
---

# Crash Groups (Play 15.2)

Say whether the new version is worse, and where. An engineer confirms a cause before the fix starts.

## Inputs

- Crash reports with symbolicated stack traces, device, system version and app version.
- Sessions per version and stage.
- The changes in the new version.
- Your thresholds for crash-free sessions, configuration-fetch fallbacks, and AI error rates.

## Steps

1. With code, compute crash-free sessions for both versions at the same stage, with counts.
2. Group crashes by cause, with devices affected, first seen, and whether the old version has the same crash.
3. For each new group, name the change most likely behind it and the frame in the trace that points there.
4. List groups limited to one device or system version.
5. Recommend CONTINUE, PAUSE or HALT by the thresholds, and say whether a server switch covers the problem (Play 15.1).

## Output

The comparison, the groups with likely changes, and the recommendation.

## Limits

- If a trace has no symbols, say so and don't guess the function. Missing symbols fail the release.
- The same crash in both versions isn't a reason to halt.
