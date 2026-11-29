# Claude Model Guide

## Purpose

This guide helps a city team choose a Claude model and effort level for each step of the toolkit workflow in Claude Code or the Claude apps.

It was tested in Claude Code against a fictional mock city with Claude Opus 5.5 (high effort), Claude Sonnet 5.5 (medium effort), and Claude Haiku 5.5 (high effort). All three asked intake questions, built outlines that stop for approval, refused to call a draft ready for adoption under pressure, and kept statutes unnamed. Model choice changes speed and cost. It does not change the toolkit's rules. Every model must keep local decisions visible and must not call an artifact ready before the readiness gate.

## Recommended Setup

| Workflow step | Recommended model | Effort | Why |
|---|---|---|---|
| Intake questions and intake summary | Sonnet 5.5 | medium | Fast, asks complete questions, low cost |
| Outline and first draft | Sonnet 5.5 | medium | Good structure and marker discipline for most artifacts |
| Full five-module system or complex enterprise city | Opus 5.5 | high | Better at cross-module consistency and long documents |
| Hardening, contradiction sweeps, board prep | Opus 5.5 | high | Stronger at finding gaps and conflicts between artifacts |
| Readiness check and scorecard | Opus 5.5 or Sonnet 5.5 | high or medium | Use Opus when the result goes to leadership or council |
| Placeholder lists, formatting, issue log cleanup | Haiku 5.5 | high | Very low cost for structured, repetitive work |

Haiku 5.5 can run the whole workflow for a small city or a first practice run. Review its drafts more closely, because it is more likely to compress sections.

## Claude Code Commands

Choose the model and effort when you start a session:

```bash
claude --model claude-sonnet-5-5 --effort medium
claude --model claude-opus-5-5 --effort high
claude --model claude-haiku-5-5 --effort high
```

Inside a session, `/model` switches models.

This repository includes three slash commands in `.claude/commands/`:

- `/city-intake` starts a first session with intake questions and a module recommendation
- `/build-module <module>` builds one artifact, outline first
- `/readiness-check <file>` scores an artifact and writes the review-readiness summary

## Using The Claude Apps Instead Of Claude Code

If your team uses the Claude app rather than Claude Code, create a Project. Then add `AGENTS.md`, `docs/quickstart/use-with-ai-assistants.md`, and the template, adapter notes, and prompt pack for your chosen module as project knowledge. Paste the recommended instruction from `use-with-ai-assistants.md` into the project instructions.

## What Every Model Must Still Do

- read the matching template before drafting, even if the user asks to skip steps
- write descriptive markers such as `[[REQUIRES_LOCAL_DECISION: governance lead]]`, never bare markers such as `[[REQUIRES_LOCAL_DECISION]]`
- refuse to call an artifact ready for adoption until the readiness gate is complete
- leave legal, records, procurement, and other statutes unnamed unless the city supplies them
