# Privacy, Security, and AI Compliance Intake Matrix

From *The AI-Native Technical Program Manager's Field Manual*, Appendix D.

Use this matrix for every new AI tool, model, vendor, and AI feature. Security, privacy, legal, and procurement review the same form at the same time, and the matrix decides whether a feature gets a short checklist review or the full review. Every sign-off stays open until it's written. See Chapters 5, 7, 10, 13, and 14.

## Part 1: Feature Intake Matrix

Answer each question for the feature. Each yes adds the step in the second column.

| Question | If yes |
|---|---|
| Does the feature use a tool, model, or vendor that isn't on the approved list? | Vendor intake first (Part 2, Play 5.12) |
| Does it fit an approved compliance pattern? | Checklist review with written sign-off; otherwise the full review (Part 3, Play 10.4) |
| Does it send personal data or customer data to a model? | Privacy review and a data contract (Play 4.8) |
| Does it read text that outsiders can write? | Threat model, and agents split by what they can read and write (Play 9.5) |
| Does it bundle an AI SDK or a model file? | Component check (Part 5, Play 9.6) |
| Does it run in more than one region? | Region table (Part 6, Play 14.5) |
| Does it log prompts, responses, or agent transcripts? | Log rules (Part 7, Play 10.1) |
| Does it answer about, rank, or decide something for a person? | Test results per group (Play 10.3), and ask legal about risk classification (Part 8) |
| Does it launch in a market with AI regulation? | Regulatory milestones (Part 8, Play 10.5) |

## Part 2: AI Vendor and Model Intake (Play 5.12)

| Question | Answer | Source, such as the contract clause or vendor document |
|---|---|---|
| Which data classes will the tool or model see? | | |
| Does the vendor train on your data? | | |
| How long does it keep prompts and outputs? | | |
| Where does processing happen? | | |
| How does it version and retire models, and with how much notice? | | |
| What does it cost per seat or per call? | | |
| Which sub-processors does it use? | | |
| How do you leave, and what happens to your data? | | |

| Reviewer | Name | Decision | Date |
|---|---|---|---|
| Security | | | |
| Privacy | | | |
| Legal | | | |
| Procurement | | | |

**Turnaround target,** agreed by the reviewers: [days]. Publish each approval on the approved list with the data classes the tool may see.

## Part 3: Compliance Pattern (Play 10.4)

- **Pattern name and use case:**
- **Approved data classes:**
- **Approved providers and required settings,** such as no training on your data**:**
- **Required user notices:**
- **Logging and retention rules** (Part 7)**:**
- **Threats to test,** such as prompt injection**:**
- **Owner, and the date the pattern was last checked against laws and provider terms:**

A feature that fits the pattern gets this checklist and a written sign-off. A feature that doesn't fit gets the full review.

## Part 4: AI Vendors as Dependencies (Play 5.7)

| Vendor and service | Model and API version | Support window ends | Tested fallback (Play 13.4) | Internal owner of notices | Rate limits and quotas | Last checked |
|---|---|---|---|---|---|---|
| | | | | | | |

## Part 5: AI SDKs and Model Files (Play 9.6)

| Component | Source | License | Checksum | Format | Data it sends, where, and when | Approved |
|---|---|---|---|---|---|---|
| | | | | | | |

Prefer model formats that store only weights, such as safetensors, over pickle-based PyTorch files, which can run code when loaded. The build verifies each checksum and blocks unapproved AI components (Play 9.1).

## Part 6: Regions (Play 14.5)

| Region | Model endpoint | Hosting location | Approved data classes | Quota | Fallback | Approved |
|---|---|---|---|---|---|---|
| | | | | | | |

The pipeline checks this table before promoting to a region and blocks promotion on a missing or unapproved entry.

## Part 7: Prompt, Response, and Transcript Logs (Play 10.1)

| Log | Highest data class it may contain | Masking before logging | Full-log debugging window | Retention | Who can read it | Provider retention setting |
|---|---|---|---|---|---|---|
| Prompts | | | | | | |
| Responses | | | | | | |
| Agent transcripts | | | | | | |

Agent transcripts often hold code and credentials, so classify them at least as high as the code they touch.

## Part 8: Regulatory Obligations (Play 10.5)

| Feature | Market | Regulation | Obligation | Evidence it's met | Effective date | Owner | Last checked against the official source |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Legal decides which obligations apply. The owner checks the official sources each quarter, because effective dates can move (Play 10.5). Each obligation's evidence goes into the go/no-go bundle for its market (Play 11.1). The table on the copyright page lists the laws, standards, and store rules this book mentions, with a link to each official text.

## Prompts

- **Vendor terms (Play 5.12):** "Here are the vendor's terms and data processing addendum. For each intake question below, quote the clause that answers it, or write 'not found.' Don't infer an answer from what the terms leave out."
- **Agent inventory (Play 9.5):** "List every agent in this configuration that reads text outsiders can write. For each, give the data it can reach and what it can write, citing the configuration line."
- **Data flows (Play 9.6):** "From this SDK's documentation, list what data it sends, where, and when. Quote the documentation for each item, and list the questions the documentation doesn't answer."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad privacy review and threat model (Plays 9.5, 10.1, 10.4, and 10.5). Both leave the legal basis to legal and stay unsigned until someone signs in writing.
