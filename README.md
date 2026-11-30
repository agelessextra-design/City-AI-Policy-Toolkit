# City AI Policy Toolkit

A reusable toolkit that helps city teams build their own AI policy and the everyday workflows that make it work. You bring the local facts and decisions. The toolkit gives you the structure, prompts, and review checks.

## What Your City Gets

| Outcome | What it is | Where to start |
|---|---|---|
| Governance core | A citywide AI policy: scope, definitions, risk tiers, accountability, prohibited uses | `toolkit/templates/governance-and-policy/template-governance-core-policy.md` |
| Review workflow | How an AI request is submitted, tiered, reviewed, approved, registered, and monitored | `toolkit/templates/governance-and-policy/template-governance-risk-tier-review-workflow.md` |
| Staff guidance | What staff and managers need to use AI safely, with training and support | `toolkit/templates/workforce-and-learning/template-workforce-enablement-and-learning-plan.md` |
| Public transparency | How residents learn what AI the city uses, and how they raise a concern | `toolkit/templates/community-trust/template-public-trust-and-engagement-framework.md` |
| Open-decision handling | Every gap stays visible as a marker, such as `[[REQUIRES_LOCAL_DECISION: governance lead]]`, until the city decides | `docs/quickstart/recover-missing-inputs.md` |

Strategy and operations templates are also included. See the five module families below.

## Quick Start

1. **Pick your first problem.** Use the table in `docs/quickstart/first-session.md` to choose a module family. Most cities start with Governance And Policy.
2. **Open the repo in an AI assistant, or work by hand.** In Claude Code, `CLAUDE.md` loads the rules in `AGENTS.md` automatically. Type `/city-intake` to begin.
3. **Build an outline before any policy text.** Draft only after the team approves the outline.
4. **Check readiness before sharing.** Run `/readiness-check`, or use the scorecard in `toolkit/evaluations/`. See `docs/quickstart/what-ready-for-review-means.md`.

## The 5 Module Families

- **Strategic Leadership:** charters, sponsorship, and investment sequencing
- **Governance And Policy:** risk tiers, approval rules, and accountability
- **Workforce And Learning:** staff readiness and manager training
- **Operations And Service Delivery:** intake, testing, launch, monitoring, and pause playbooks
- **Community Trust:** public notice, engagement, and redress

## Find Examples For Your Role

`examples/example-entry-index.md` points city managers, IT and technology leads, legal and records staff, and project leads to the worked examples that fit their job.

## Using AI Assistants

The toolkit works with Claude Code, Codex, and similar assistants.

- First session: `docs/quickstart/first-session.md`
- Choosing a Claude model: `docs/quickstart/claude-model-guide.md`
- Any assistant: `docs/quickstart/use-with-ai-assistants.md`

## What This Repo Is And Is Not

This repo **is**:

- a reusable working toolkit: templates, prompt packs, evaluation tools, review-sprint materials, and worked examples
- neutral by design, so any city can adapt it
- built so open decisions stay visible instead of being smoothed over

This repo **is not**:

- a finished AI policy for any city. Nothing here is adopted policy.
- legal advice, or a substitute for legal, records, labor, accessibility, security, or executive review
- the source code for a website
- a collection of internal planning notes. Working papers and source audits are kept out of the public bundle on purpose.

Examples use fictional cities. Treat them as illustrations, not default policy choices.

## Contributing

See `CONTRIBUTING.md`. Keep naming consistent, keep module boundaries intact, and write every marker with a description after the colon, such as `[[REQUIRES_LOCAL_DECISION: approval authority for Tier 2]]`.
