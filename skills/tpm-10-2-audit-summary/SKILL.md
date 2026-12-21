---
name: tpm-10-2-audit-summary
description: Writes the audit summary for one release from its evidence bundle, with a link to the raw record behind every statement (Play 10.2 of The AI-Native Technical Program Manager's Field Manual). Use at every release that auditors may test, after the pipeline has written the bundle.
---

# Audit Summary (Play 10.2)

Map each control to its evidence. A person decides compliance.

## Inputs

- The release's evidence bundle, with a link for each record.
- The control map: each control your auditors test and the bundle fields that show it.

## Steps

1. For each control, write it in plain words, mark MET, NOT MET or NO EVIDENCE, give one sentence of fact, and link the raw record.
2. List bundle fields that are empty.
3. Check separation of duties: list changes where the author and approver may be the same person, and deploys by someone who can also edit the record.
4. List statements that rest on a summary or a dashboard instead of a raw record, and links that may expire, such as dashboards with short retention.
5. Open every link you cite and confirm it says what your sentence says.

## Output

The control table, then the four lists.

## Limits

- No statement without a link. NO EVIDENCE is a correct answer, so don't soften it.
- Never write "compliant."
