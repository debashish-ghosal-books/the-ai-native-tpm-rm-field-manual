# Privacy, Security, and AI Compliance Intake Matrix

From *The AI-Native Technical Program Manager's Field Manual*, Appendix D.

Use this matrix for every new AI tool, model, vendor, and AI feature. Security, privacy, legal, and procurement review the same form at the same time, and the matrix decides whether a feature gets a short checklist review or the full review. Every sign-off stays open until it's written. See Chapters 4, 9, 10, and 12.

## Part 1: Feature Intake Matrix

Answer each question for the feature. Each yes adds the step in the second column.

| Question | If yes |
|---|---|
| Does the feature use a tool, model, or vendor that isn't on the approved list? | Vendor intake first (Part 2, Play 4.6) |
| Does it fit an approved compliance pattern? | Checklist review with written sign-off; otherwise the full review (Part 3, Play 9.16) |
| Does it send personal data or customer data to a model? | Privacy review and a data contract (Play 2.8) |
| Does it read text that outsiders can write? | Threat model, and agents split by what they can read and write (Play 12.5) |
| Does it bundle an AI SDK or a model file? | Component check (Part 5, Play 9.10) |
| Does it run in more than one region? | Region table (Part 6, Play 10.5) |
| Does it log prompts, responses, or agent transcripts? | Log rules (Part 7, Play 12.6) |
| Does it launch in a market with AI regulation? | Regulatory milestones (Part 8, Play 9.17) |

## Part 2: AI Vendor and Model Intake (Play 4.6)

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

## Part 3: Compliance Pattern (Play 9.16)

- **Pattern name and use case:**
- **Approved data classes:**
- **Approved providers and required settings,** such as no training on your data**:**
- **Required user notices:**
- **Logging and retention rules** (Part 7)**:**
- **Threats to test,** such as prompt injection**:**
- **Owner, and the date the pattern was last checked against laws and provider terms:**

A feature that fits the pattern gets this checklist and a written sign-off. A feature that doesn't fit gets the full review.

## Part 4: AI Vendors as Dependencies (Play 9.1)

| Vendor and service | Model and API version | Support window ends | Tested fallback (Play 9.7) | Internal owner of notices | Rate limits and quotas | Last checked |
|---|---|---|---|---|---|---|
| | | | | | | |

## Part 5: AI SDKs and Model Files (Play 9.10)

| Component | Source | License | Checksum | Format | Data it sends, where, and when | Approved |
|---|---|---|---|---|---|---|
| | | | | | | |

Prefer model formats that store only weights, since some older formats can run code when loaded. The build verifies each checksum and blocks unapproved AI components (Play 12.1).

## Part 6: Regions (Play 10.5)

| Region | Model endpoint | Hosting location | Approved data classes | Quota | Fallback | Approved |
|---|---|---|---|---|---|---|
| | | | | | | |

The pipeline checks this table before promoting to a region and blocks promotion on a missing or unapproved entry.

## Part 7: Prompt, Response, and Transcript Logs (Play 12.6)

| Log | Highest data class it may contain | Masking before logging | Full-log debugging window | Retention | Who can read it | Provider retention setting |
|---|---|---|---|---|---|---|
| Prompts | | | | | | |
| Responses | | | | | | |
| Agent transcripts | | | | | | |

Agent transcripts often hold code and credentials, so classify them at least as high as the code they touch.

## Part 8: Regulatory Obligations (Play 9.17)

| Feature | Market | Regulation | Obligation | Evidence it's met | Effective date | Owner | Last checked against the official source |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Legal decides which obligations apply. The owner checks the official sources each quarter, because effective dates can move (Play 9.17). Each obligation's evidence goes into the go/no-go bundle for its market (Play 7.1).

## Prompts

- **Vendor terms (Play 4.6):** "Here are the vendor's terms and data processing addendum. For each intake question below, quote the clause that answers it, or write 'not found.' Don't infer an answer from what the terms leave out."
- **Agent inventory (Play 12.5):** "List every agent in this configuration that reads text outsiders can write. For each, give the data it can reach and what it can write, citing the configuration line."
- **Data flows (Play 9.10):** "From this SDK's documentation, list what data it sends, where, and when. Quote the documentation for each item, and list the questions the documentation doesn't answer."

Appendix N gives the sdlc-squad privacy review and threat model (Plays 9.16, 9.17, 12.5, and 12.6). Both leave the legal basis to legal and stay unsigned until someone signs in writing.
