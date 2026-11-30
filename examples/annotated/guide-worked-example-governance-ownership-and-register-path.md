# Worked Example: Governance Ownership And Register Path

## Purpose

This example shows how a city assigns a named human owner to each AI use and records approved uses in an AI register. It covers the accountability and register parts of the governance family.

It is a worked adaptation path, not final city policy text. The city, people, and systems in it are fictional.

## Example Scenario

City profile for this example:

- "Example City," a fictional city with about 90,000 residents
- a governance core policy outline already approved
- five AI uses already running in departments, none with a clear owner
- a council member has asked, "Which AI tools does the city use, and who is responsible for each one?"
- no register exists, and the city has not decided whether a register would be public

## Starting Problem

The city cannot answer the council member's question. AI tools arrived through software updates, vendor contracts, and individual staff choices. When something goes wrong, nobody knows who should respond.

## Step 1: Define What "Owner" Means

Read the Accountability section of `toolkit/templates/governance-and-policy/template-governance-core-policy.md`. The template requires a named human owner for every deployed AI system.

The team adapts the definition:

- the owner is a city employee, not a vendor
- the owner is responsible for keeping the use within its approved scope, reporting material changes, and responding when the system causes a problem
- the owner title used in policy text: `[[REQUIRES_LOCAL_DECISION: local title for the named human owner, such as system owner or business owner]]`

## Step 2: Find The Current Uses

The interim governance owner asks each department head one question: "What AI features or tools does your department use for city work?" The answers go into a working list, not the register.

| Use | Department | How it arrived | Owner today |
|---|---|---|---|
| Meeting transcription in the video platform | Clerk | Software update | None |
| Résumé screening feature in the hiring system | Human Resources | Vendor contract renewal | None |
| Pothole photo classification | Public Works | Pilot grant | Project lead, informally |
| Drafting help in the office suite | All departments | License upgrade | None |
| Utility bill chatbot | Finance | Vendor contract | Customer service manager, informally |

Rule for this step: listing a use is not approving it. The working list exists to close gaps, not to bless current practice.

## Step 3: Assign Owners And Tiers

For each use, the department head names an owner and the governance owner assigns a provisional tier using the governance model.

| Use | Owner | Provisional tier | Why |
|---|---|---|---|
| Meeting transcription | Deputy clerk | Tier 2 | Creates public-meeting records |
| Résumé screening | HR operations manager | Tier 3 | Affects employment decisions |
| Pothole classification | Public Works project lead | Tier 1 | Internal triage, human reviews every result |
| Office suite drafting help | Each department head for their staff | Tier 1 | Internal drafting with human review |
| Utility bill chatbot | Customer service manager | Tier 3 | Resident-facing, answers billing questions |

The two Tier 3 uses go to the review workflow in `toolkit/templates/governance-and-policy/template-governance-risk-tier-review-workflow.md` before the city confirms they may continue. Interim decision while review is pending: `[[REQUIRES_LOCAL_DECISION: whether Tier 3 uses already running may continue during review, and under what limits]]`

## Step 4: Choose The Register Model

The template leaves the register model to the city. The team lays out the choice for the sponsor:

| Option | What it means | Trade-off |
|---|---|---|
| Internal only | Staff and council can see it; residents cannot | Simplest to start, weakest public trust |
| Public only | One public list of all uses | Strongest transparency, may expose security details |
| Hybrid | Public summary of each use, with technical and security detail kept internal | More work, balances trust and security |

Decision: `[[REQUIRES_LOCAL_DECISION: internal, public, or hybrid register]]`
Legal question: `[[REQUIRES_LEGAL_REVIEW: whether register contents are subject to public records requests regardless of the model chosen]]`

## Step 5: Write The Register Entry

Use the register fields from the Register Handoff section of the review workflow template. Worked entry for one use:

| Field | Entry |
|---|---|
| Use name | Utility bill chatbot |
| Owner | Customer service manager |
| Department | Finance |
| Purpose | Answers general questions about utility bills and payment options |
| Tier | Tier 3 (provisional, review pending) |
| Approval date | `[[REQUIRES_LOCAL_DECISION: pending Tier 3 review outcome]]` |
| Approver | `[[REQUIRES_LOCAL_DECISION: executive approval role for Tier 3 uses]]` |
| Review outcome | Pending |
| Monitoring requirement | Monthly review of a sample of conversations by the owner |
| Visibility | `[[REQUIRES_LOCAL_DECISION: public or internal visibility for this entry]]` |
| Resident concern path | `[[REQUIRES_LOCAL_DECISION: where residents report a wrong or harmful chatbot answer]]` |

## Step 6: Keep The Register Current

An entry is only useful if it stays accurate. The team adds three maintenance rules:

- the owner updates the entry within a set time after any material change: `[[REQUIRES_LOCAL_DECISION: update deadline after a material change]]`
- the governance owner checks every entry on a regular cycle: `[[REQUIRES_LOCAL_DECISION: register review cadence]]`
- when an owner leaves the city or changes roles, the department head names a replacement before the handoff

## Section Annotation Map

| Step | Template Layer | Prompt Layer | Evaluation Layer | Review Layer |
|---|---|---|---|---|
| owner definition | `template-governance-core-policy.md` | `prompt-pack-governance-pilot.md` Pack 2 | `template-module-family-scorecard.md` | `template-review-sprint-brief.md` |
| tier assignment | `template-governance-risk-tier-review-workflow.md` | `prompt-pack-governance-pilot.md` Pack 3 | `guide-module-family-review-readiness.md` | `template-review-sprint-routing-register.md` |
| register model and entry | `template-governance-risk-tier-review-workflow.md` | `prompt-pack-governance-hardening.md` | `template-shared-issue-log.md` | `template-board-review-packet.md` |

## Common Mistakes In This Path

- naming a vendor or a department as the owner instead of a person's role
- treating the working list as an approval of everything on it
- choosing a public register before legal review confirms what may be published
- letting entries go stale when owners change jobs

## What This Example Proves

- a city can answer "which AI tools do we use, and who owns each one?" with a short, repeatable process
- the register model is a visible local decision, not an assumption
- Tier 3 uses already running are routed to review instead of being silently grandfathered

## What This Example Does Not Prove Yet

- how a public register is formatted for residents
- how the register connects to procurement records
- how a large city keeps hundreds of entries current
