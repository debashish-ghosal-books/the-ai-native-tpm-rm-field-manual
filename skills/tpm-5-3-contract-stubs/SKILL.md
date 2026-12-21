---
name: tpm-5-3-contract-stubs
description: Generates a mock server and contract tests from a registered interface file, so a consumer team can build before the provider's code is ready, and the same tests catch drift on either side (Play 5.3 of The AI-Native Technical Program Manager's Field Manual). Use when two teams have agreed an interface and the provider's code isn't ready.
---

# Contract Stubs (Play 5.3)

Build a stub that matches the registered interface exactly, and tests that run unchanged against the stub and the real service. An engineer reviews both before the consumer team uses them.

## Inputs

- The interface file at its registered version, with the version number.
- The mock tool built for the format, such as Prism for OpenAPI.
- The dependency contract for this interface (Play 5.2), with its cutover date and owners.

## Steps

1. Generate the mock from the registered version of the file, with one normal response per endpoint and every error the file defines.
2. Add one slow response and one timeout, an empty list, a missing optional field, and the longest value each field allows.
3. Put the interface version in the mock's name and in a response header.
4. Write contract tests that run unchanged against the mock and against the real service, so drift on either side fails a test.
5. Draft two lines for the dependency contract: regenerate the mock whenever the registered version changes, and remove the stub at cutover, with an owner and a date.

## Output

The mock configuration, the contract tests, a list of questions for the provider, and the two contract lines.

## Limits

- Use only what's in the interface file. An error it doesn't define goes on the list of questions for the provider, never into the mock.
- Never generate the stub from an unregistered draft of the interface.
- The consumer's use of the stub goes behind a flag. Say so in the output.
