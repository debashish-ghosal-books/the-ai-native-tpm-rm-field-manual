---
name: tpm-9-4-release-record-check
description: Checks a release's build record and commit history for who wrote, started and approved each change, including agents, and lists what an auditor's questions can't be answered from (Play 9.4 of The AI-Native Technical Program Manager's Field Manual). Use before each deployment of a release.
---

# Release Record Check (Play 9.4)

Check that the records answer who made each change, under whose instruction, and who approved it. Use only the records given.

## Inputs

- The build record, such as SLSA build provenance, and the signature verification result.
- The agent tool's authenticated task log (commit or pull request, agent identity, starter).
- The commits since the last release, with author, trailer lines and review approvals.
- For AI features, the AI configuration version and its evaluation result (Play 13.1).
- The release tag.

## Steps

1. For each commit, give: written by a person or which agent, started by (from the agent tool's log, never from a commit trailer alone), approved by (from the review approvals), and whether the approver is a different person.
2. List commits with a missing or unclear field, or where a commit trailer disagrees with the agent tool's log.
3. List commits where the starter and the approver are the same.
4. Check that the build record's source commit matches the release tag, and that the signature and provenance verified.
5. For AI features, check that the configuration version is in the record.
6. List the questions these records can't answer.

## Output

A table per commit, then the four lists, then a one-line result: records complete, or the gaps that block deployment.

## Limits

- Don't fill a gap from commit style or wording. Write MISSING.
- An artifact that fails signature or provenance verification is blocked. Say so first.
