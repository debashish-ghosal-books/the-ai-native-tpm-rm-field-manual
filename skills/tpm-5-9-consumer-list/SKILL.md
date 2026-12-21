---
name: tpm-5-9-consumer-list
description: Builds the first consumer list for an interface from code search and traffic, for the contract registry (Play 5.9 of The AI-Native Technical Program Manager's Field Manual). Use when an interface enters the registry, and at the quarterly review.
---

# Consumer List (Play 5.9)

Find who calls this interface, with how sure you are, so each owner can confirm their row.

## Inputs

- The interface file.
- Access to search the code across repositories, or the search results.
- Traffic by caller for the last 30 days, if you have it.
- Known owners of the calling services.

## Steps

1. Search every repository for the interface's endpoints, messages and generated client names.
2. Match callers in the traffic to repositories.
3. Label each consumer CONFIRMED (code and traffic), CODE ONLY or TRAFFIC ONLY.
4. Put callers seen in traffic with no match in the code at the top, since someone uses the interface without the team knowing.
5. Draft a two-line message to each owner asking them to confirm or correct their row.

## Output

A table (consumer, repository, file and line, calls in 30 days, owner, label), then the messages.

## Limits

- Leave the owner blank where you weren't given one.
- The list enters the registry only after the owners confirm it.
