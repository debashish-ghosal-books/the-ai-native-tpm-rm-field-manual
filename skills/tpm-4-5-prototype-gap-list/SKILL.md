---
name: tpm-4-5-prototype-gap-list
description: Compares an agent-built prototype with the production checklist and lists the readiness gaps, with file paths (Play 4.5 of The AI-Native Technical Program Manager's Field Manual). Use the day a prototype or demo arrives at intake.
---

# Prototype Gap List (Play 4.5)

Read the prototype's code and say what it would take to make it real. Don't change the code.

## Inputs

- The production checklist.
- The prototype repository, with secrets and personal data removed.
- The demo script or recording, if there is one.

## Steps

1. For each checklist item, mark MET, PARTLY or MISSING, with the file path and line that shows it, or where you looked.
2. Say what would break first for a real customer if each gap stayed.
3. Write the one question the prototype answers, and three it doesn't that a viewer might think it does.
4. List data in the demo that isn't like production.

## Output

The gap table, then the questions and the data list. Each gap gets a blank column for launch-required or deferrable, which a person fills in.

## Limits

- No effort estimates. Engineering sizes the work.
- Write NOT CHECKED for anything you couldn't check.
