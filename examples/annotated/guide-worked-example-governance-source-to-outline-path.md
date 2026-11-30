# Worked Example: Governance Source-To-Outline Path

## Purpose

This example shows how a city team turns its own scattered source material into an approved governance outline. That outline is the step before any policy prose gets written.

It is a worked adaptation path, not final city policy text. The city, people, and documents in it are fictional.

## Example Scenario

City profile for this example:

- "Example City," a fictional city with about 40,000 residents
- no AI policy, but three existing documents that touch AI: an IT acceptable-use policy, a records-retention memo, and a council work-session presentation on AI
- an assistant city manager willing to sponsor the work
- an IT manager who could coordinate governance but has not been assigned
- a city attorney's office that is available but has not reviewed anything yet

## Starting Problem

The team has source material but no structure. The documents overlap, conflict in places, and leave large gaps. The team wants to know what it already has, what it is missing, and what it must decide before anyone drafts a policy.

## Step 1: Gather And Label The Sources

Collect every local document that already governs technology, data, records, procurement, or public communication. Label each one before using it.

| Source | What it covers | Status | How the team may use it |
|---|---|---|---|
| IT acceptable-use policy | Staff use of city systems and accounts | Adopted | Confirmed local fact |
| Records-retention memo | Retention for email and documents | Internal memo, not adopted | Research lead only |
| Council work-session slides on AI | Council members' questions and concerns | Presentation, no action taken | Context, not a decision |
| Vendor brochure for a permit chatbot | Product claims | Marketing material | Not a source of fact |

Labeling rule: only adopted documents count as confirmed local facts. Everything else becomes a research lead or context.

## Step 2: Run Governance Intake

Use Pack 1 in `toolkit/prompts/governance-and-policy/prompt-pack-governance-pilot.md`. In Claude Code, `/city-intake` runs the same questions.

Worked intake excerpt:

| Intake item | What the sources say | Result |
|---|---|---|
| Governance lead | Not named in any source | `[[REQUIRES_LOCAL_DECISION: appoint the AI governance lead or name an interim owner]]` |
| Executive sponsor | Assistant city manager, confirmed by email | Confirmed |
| Legal review role | City attorney's office exists, no reviewer assigned | `[[REQUIRES_LOCAL_DECISION: assign a legal reviewer for the governance package]]` |
| Records treatment of AI prompts and outputs | Retention memo covers email only | `[[REQUIRES_LOCAL_RESEARCH: whether AI prompts and outputs are public records and how long they must be kept]]` |
| Staff use of public AI tools | Acceptable-use policy says nothing about AI | `[[REQUIRES_LOCAL_DECISION: whether staff may use free public AI tools for city work]]` |
| Tier model | Not addressed | `[[REQUIRES_LOCAL_DECISION: adopt the pilot four-tier model or a modified version]]` |

Intake result: **blocked for outlining** until the city assigns a governance lead or interim owner and a legal reviewer. The prompt pack requires this stop. It is not a failure. It tells the sponsor exactly which two decisions unlock the next step.

## Step 3: Resolve The Blocking Decisions

The sponsor names the IT manager as interim governance owner for intake, routing, and register upkeep only. The interim owner may not approve resident-facing uses. The city attorney's office assigns a reviewer.

The team records the decision and its limits:

- interim governance owner: IT manager, scope limited to intake, routing, and register upkeep
- permanent decision due: `[[REQUIRES_LOCAL_DECISION: date the city replaces the interim owner with a permanent appointment]]`

## Step 4: Map Sources To Template Sections

Read `toolkit/templates/governance-and-policy/template-governance-core-policy.md` with `toolkit/templates/governance-and-policy/adapter-notes/governance-core-policy-adapter-notes.md`. For each fixed section, note which source feeds it and what is still missing.

| Template section | Source that feeds it | Gap |
|---|---|---|
| Scope | IT acceptable-use policy | Does not cover vendors or free public tools |
| Definitions | None | Full section needs drafting from the template |
| Governance Model | None | Tier model decision still open |
| Approval And Escalation | Sponsor decision in Step 3 | Approval authority for Tier 2 and above still open |
| Transparency And Public Accountability | Council slides (context only) | Register model and feedback path not decided |
| Internal Tools And Shadow AI | None | No inventory of current staff use |
| Procurement And Vendor Review | None | Procurement rules not yet researched |
| Prohibited Uses | Council slides (context only) | No decision |

## Step 5: Build The Outline

Use Pack 2 of the governance prompt pack, or `/build-module governance core policy` in Claude Code. Keep the template's section order.

Worked outline excerpt:

```text
5. Governance Model
   - Tier model: [[REQUIRES_LOCAL_DECISION: adopt the pilot four-tier model or a modified version]]
   - Tier 1 examples drawn from the template, to be confirmed by the governance owner
   - Tier 3 includes any resident-facing use, including the proposed permit chatbot
6. Approval And Escalation
   - Interim owner routes requests; may not approve resident-facing use
   - Tier 2 approver: [[REQUIRES_LOCAL_DECISION: approval authority for Tier 2 uses]]
   - Tier 3 approver: [[REQUIRES_LOCAL_DECISION: executive approval role for Tier 3 uses]]
   - Pause authority: [[REQUIRES_LOCAL_DECISION: who can pause an approved AI use]]
10. Procurement And Vendor Review
   - [[REQUIRES_LOCAL_RESEARCH: procurement thresholds and whether free or click-through tools count as procurement]]
   - [[REQUIRES_LEGAL_REVIEW: contract clauses for AI vendors, including data use and records obligations]]
```

## Step 6: Approve The Outline

The team sends the outline to the sponsor, the interim governance owner, and the legal reviewer with one question: approve or correct the structure? No prose is drafted until they answer.

The outline review checks:

- every fixed template section is present or intentionally marked as not applicable
- every unresolved item is a descriptive marker
- no statute or code is cited unless the city supplied it
- the vendor brochure has not become a source of fact

## Section Annotation Map

| Step | Template Layer | Prompt Layer | Evaluation Layer | Review Layer |
|---|---|---|---|---|
| intake | `template-governance-core-policy.md` | `prompt-pack-governance-pilot.md` Pack 1 | `guide-module-family-review-readiness.md` | `template-review-sprint-routing-register.md` |
| source mapping | `governance-core-policy-adapter-notes.md` | `prompt-pack-governance-pilot.md` Pack 2 | `template-shared-issue-log.md` | `template-contradiction-sweep-checklist.md` |
| outline approval | `template-governance-risk-tier-review-workflow.md` | `prompt-pack-governance-pilot.md` Pack 2 | `template-module-family-scorecard.md` | `template-review-sprint-brief.md` |

## Common Mistakes In This Path

- treating a draft memo or a presentation as an adopted decision
- letting vendor marketing fill a gap in the policy
- skipping the blocked intake result because the deadline is close
- writing policy prose before the outline is approved

## What This Example Proves

- a city can start from scattered documents without hiding which ones are actually adopted
- the intake stop gives the sponsor a short, specific list of decisions instead of a vague delay
- the outline can be approved before anyone spends time on prose

## What This Example Does Not Prove Yet

- the quality of the drafted policy text
- how the review workflow template is adapted in the same pass
- how a large city with many conflicting sources would reconcile them
