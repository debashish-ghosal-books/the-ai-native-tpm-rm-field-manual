---
name: tpm-9-1-new-package-check
description: Vets a new package a person or an agent wants to add, from live registry data, including names AI tools invent (Play 9.1 of The AI-Native Technical Program Manager's Field Manual). Use each time a change adds a dependency, before a person approves it.
---

# New Package Check (Play 9.1)

Decide whether the package is real, current and allowed. Use only what the registry shows today.

## Inputs

- The package name, version, and why it's needed.
- Registry access, or the registry data: first published, versions, maintainers, downloads, repository link and license.
- Your approved packages, blocked licenses, and limits for age, maintainers and downloads.

## Steps

1. Look the exact name up in the registry you expect, and quote what it returns. If it doesn't exist, stop: the name may be invented.
2. Check whether the name is one or two characters from a well-known approved package.
3. Compare age, maintainers and downloads with your limits, and note the ones below them. A package published in the last seven days, or your own setting, is blocked.
4. Check the license against the allowed list, and whether an approved package already does the job.
5. Check that the change adds a lockfile entry for the package.

## Output

APPROVE, REFUSE or ASK SECURITY, with the deciding fact, then the answers behind it.

## Limits

- Don't rely on what you remember about a package. Write NOT SHOWN for any fact the registry didn't give, and don't approve.
- A person approves every new dependency.
