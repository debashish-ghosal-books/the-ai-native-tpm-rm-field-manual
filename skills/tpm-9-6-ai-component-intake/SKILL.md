---
name: tpm-9-6-ai-component-intake
description: Fills in the intake record for an AI SDK or model file from its license and documentation, and lists what's missing (Play 9.6 of The AI-Native Technical Program Manager's Field Manual). Use before an AI SDK or model file enters a build, and at each new version.
---

# AI Component Intake (Play 9.6)

Find out what the component is, what it sends, and whether it can run code, from its own documents.

## Inputs

- The component name, version and what you'd use it for.
- The license text.
- The publisher's documentation on data collection, model format and updates.
- For a model file, its checksum from the publisher.
- Your license and data rules.

## Steps

1. Record the source, license terms that matter to you (quoted), and the update policy.
2. For a model file, record the format and whether it can run code when loaded. Prefer formats that store only weights, such as safetensors, over pickle-based files. Compare the checksum with the publisher's.
3. For an SDK, record what data it sends, where and when, and how to turn that off. Where the package's code is available, search it for network calls and endpoints, and compare them with the documentation.
4. List questions for the publisher and tests to run yourselves.

## Output

The intake record, then the gaps, the questions and the tests.

## Limits

- Quote the document for each answer, or write NOT STATED. "We take privacy seriously" doesn't say what data is sent.
- The component goes on the approved list only after the privacy and security reviews (Play 5.12).
