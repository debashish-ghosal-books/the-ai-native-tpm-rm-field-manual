---
name: tpm-11-2-cost-per-request-check
description: Runs the live version and the candidate of an AI feature on the same fixed requests and compares cost per request against the limit (Play 11.2 of The AI-Native Technical Program Manager's Field Manual). Use at every release that touches a prompt, a model or retrieval.
---

# Cost per Request Check (Play 11.2)

Say whether the candidate fits its cost limit, and what drove any rise.

## Inputs

- The fixed set of representative requests.
- Access to run the live version and the candidate, or their measured tokens sent, tokens returned, calls per request and cost.
- The limit per request, the allowed rise over the live version, and requests per month.

## Steps

1. Run both versions on every request in the set, and record tokens sent, tokens returned, calls and cost per request.
2. With code, compute cost per request for each version, the rise in percent, and the slowest and dearest 5% as well as the average.
3. Mark each version inside or outside the limit and the allowed rise.
4. Split any rise into more tokens sent, more returned, more calls or a dearer model, with the share of each.
5. Compute the monthly cost of each, and name the two cheapest ways to bring the candidate down, with what each could do to quality.

## Output

The comparison table, the verdict against each limit, the causes of any rise and the two options.

## Limits

- Use measured numbers only. If you can't run code, give the formulas and leave the results blank.
- A candidate outside the limit doesn't move toward release. A person decides any exception.
