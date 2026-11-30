# Worked Example: Governance Internal Tools And Shadow AI Path

## Purpose

This example shows how a city brings internally built AI tools and unapproved staff AI use into governance without punishing staff who acted in good faith. It covers the Internal Tools And Shadow AI section of the governance family.

"Shadow AI" means AI tools that staff use for city work without the city knowing or approving them.

It is a worked adaptation path, not final city policy text. The city, people, and tools in it are fictional.

## Example Scenario

City profile for this example:

- "Example City," a fictional city with about 25,000 residents
- a governance core policy outline approved, with an interim governance owner in place
- a planner built a spreadsheet macro that sends permit notes to a public AI tool for summaries
- several staff use free public chatbots to draft letters, some including resident names and addresses
- a parks coordinator built an automation that drafts program descriptions with an AI service on a personal account

## Starting Problem

The city does not know how much AI is in use, and staff are worried that admitting use will get them in trouble. If the city treats disclosure as a confession, staff will keep their tools hidden and the city will stay blind to the real risks.

## Step 1: Set The Good-Faith Rule First

Before asking anyone to disclose, the sponsor states the rule in writing. The template asks the city to define how it handles good-faith builders.

Worked statement, adapted for this fictional city:

```text
Staff who disclose AI tools or AI use during the disclosure window will not face
discipline for having used them. The goal is to find and fix risks, not to assign blame.
Disclosure does not approve a tool. Some tools may need to change or stop.
```

Decisions this statement depends on:

- `[[REQUIRES_LOCAL_DECISION: length of the disclosure window]]`
- `[[REQUIRES_LOCAL_DECISION: whether the good-faith rule applies after the window closes]]`
- `[[REQUIRES_LEGAL_REVIEW: whether the good-faith rule conflicts with existing discipline or labor agreements]]`

## Step 2: Make Disclosure Short

A long form discourages honest answers. The team uses five questions:

1. What does the tool or AI use do?
2. Which AI service or product does it use?
3. What information goes into it? Does that include resident names, addresses, case details, or other non-public information?
4. Who uses the output, and does anyone outside city staff see it?
5. Are you using a city account or a personal account?

## Step 3: Sort What Comes In

The interim governance owner sorts each disclosure into one of three groups.

| Group | Test | Action |
|---|---|---|
| Stop now | Non-public or resident data going to an unapproved service | Owner stops that data flow at once; governance owner logs an issue |
| Review | City data, internal outputs, or a city-facing result | Route to the review workflow and assign a provisional tier |
| Log and continue | Public information only, human reviews every output | Record in the register as Tier 1 and continue |

Worked sorting for this scenario:

| Disclosure | Group | Why |
|---|---|---|
| Planner's permit-notes macro | Stop now | Permit notes may contain non-public applicant details |
| Letter drafting with resident names | Stop now | Resident personal information sent to a free public tool |
| Parks program description automation | Review | Public-facing text, but built on a personal account |

"Stop now" pauses the data flow, not the person. The planner can keep summarizing notes by hand while the city decides whether an approved tool can do the same job.

## Step 4: Review Internally Built Tools Like Any Other Tool

The template is clear: internal tools are covered even when they were built in-house. The parks automation goes through the same review path as a purchased tool, using `toolkit/templates/governance-and-policy/template-governance-risk-tier-review-workflow.md`.

Questions for this review:

- can the tool move to a city account, and who owns that account?
- is the AI service one the city has approved or could approve?
- who reviews each output before it is published?
- `[[REQUIRES_LOCAL_RESEARCH: whether content created through a personal account must be preserved as a city record]]`

## Step 5: Give Staff An Approved Path

Shadow AI usually exists because staff have a real need and no approved option. Stopping a tool without offering another path will lead to more hidden use.

The team records the needs the disclosures exposed:

- staff need help drafting routine letters
- planners need help summarizing long notes
- program staff need help writing public descriptions

Next decision: `[[REQUIRES_LOCAL_DECISION: whether the city provides an approved AI drafting tool, and for which staff]]`
Related decision from the template: `[[REQUIRES_LOCAL_DECISION: preferred vendor policy]]`

Staff guidance and training belong in the workforce family. Hand these needs to `toolkit/templates/workforce-and-learning/template-workforce-enablement-and-learning-plan.md`.

## Step 6: Record And Close

- every disclosed tool goes on the working list, whatever group it is in
- approved tools move into the register with a named owner
- every "stop now" item becomes an entry in `toolkit/evaluations/template-shared-issue-log.md`, with an owner and a closing date
- the governance owner reports totals to the sponsor: how many disclosures, how many stopped, how many approved

## Section Annotation Map

| Step | Template Layer | Prompt Layer | Evaluation Layer | Review Layer |
|---|---|---|---|---|
| good-faith rule | `template-governance-core-policy.md` | `prompt-pack-governance-pilot.md` Pack 3 | `guide-module-family-review-readiness.md` | `template-review-sprint-brief.md` |
| disclosure sorting | `template-governance-risk-tier-review-workflow.md` | `prompt-pack-governance-pilot.md` Pack 3 | `template-shared-issue-log.md` | `template-review-sprint-routing-register.md` |
| approved path | `template-workforce-enablement-and-learning-plan.md` | `prompt-pack-workforce-learning.md` | `template-module-family-scorecard.md` | `guide-issue-aging-and-escalation.md` |

## Common Mistakes In This Path

- asking for disclosure before promising good-faith treatment
- treating disclosure as approval
- banning tools without giving staff an approved way to do the same work
- exempting internally built tools because no vendor is involved
- leaving personal-account tools in place without asking whether their outputs are city records

## What This Example Proves

- a city can find hidden AI use without turning disclosure into discipline
- the riskiest data flows can be stopped quickly while the rest goes through normal review
- shadow AI reveals staff needs that the workforce family can address

## What This Example Does Not Prove Yet

- how a city monitors for new shadow AI after the disclosure window closes
- how labor agreements affect the good-faith rule in a specific city
- technical controls such as blocking unapproved AI services on the city network
