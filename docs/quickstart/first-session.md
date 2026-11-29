# Your First Session With Claude Code Or A Similar Agent

## Purpose

This is the shortest safe path for a city team using an AI agent with this toolkit for the first time. It takes about one working session.

## Before You Start

- Download or clone this repository.
- Install Claude Code, or open the repository in another agent such as Codex.
- Have one person on the call who can answer basic questions about your city's AI activity. Missing answers are fine.

## The Four Steps

### 1. Open The Repository In Your Agent

In a terminal, from the repository folder:

```bash
claude --model claude-sonnet-5-5 --effort medium
```

Claude Code reads `CLAUDE.md` automatically, and that file loads `AGENTS.md`. That file holds the operating rules: ask before drafting, never invent local facts, and keep unresolved decisions visible.

For other agents, start with: "Read AGENTS.md and follow it."

### 2. Run Intake

In Claude Code, type `/city-intake`. In other agents, ask: "Run the intake questions from AGENTS.md."

Answer what you can. The agent turns every gap into a visible marker such as `[[REQUIRES_LOCAL_DECISION: governance lead]]`.

### 3. Choose Your First Module Family

The agent recommends a starting module. Use this quick guide to check it:

| Your biggest problem right now | Start with |
|---|---|
| Nobody owns AI direction, or there are too many ideas and no priorities | Strategic Leadership |
| Departments use AI with no approval rules | Governance And Policy |
| Staff are adopting tools without training or manager guidance | Workforce And Learning |
| Pilots exist but launch, support, and pause decisions are unclear | Operations And Service Delivery |
| Residents will see or be affected by AI | Community Trust |

If you are unsure, most cities start with Governance And Policy.

### 4. Build An Outline, Not A Policy

In Claude Code, type `/build-module governance` (or your chosen module). The agent produces an outline and stops for your approval. Only then does it draft.

End your first session with an approved outline and a list of open decisions. Do not aim for a finished policy in session one.

## After The First Session

- Assign an owner to each open decision.
- Draft from the approved outline in session two.
- Run `/readiness-check` before anything goes to leadership. See `what-ready-for-review-means.md`.
- See `claude-model-guide.md` for when to switch to a stronger or cheaper model.
