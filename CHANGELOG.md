# Changelog

This changelog records notable public toolkit changes.

It starts with structure, not release history, because this package is still in a pre-public packaging stage.

## [1.1.1] - 2026-11-29

### Added

- three governance worked examples: source-to-outline, ownership and register, internal tools and shadow AI
- "Start Here By Role" table in `examples/example-entry-index.md` for city managers, technology leads, legal and records staff, and project leads

### Changed

- README rebuilt around practical outcomes, with a "What This Repo Is And Is Not" section
- examples index now links to the governance examples it previously only named

## [1.1.0] - 2026-11-29

### Added

- `CLAUDE.md`, which loads `AGENTS.md` automatically in Claude Code
- Claude Code slash commands: `/city-intake`, `/build-module`, `/readiness-check`
- `docs/quickstart/first-session.md`, a four-step first session for Claude Code or a similar agent
- `docs/quickstart/claude-model-guide.md`, model and effort guidance for Opus 5.5, Sonnet 5.5, and Haiku 5.5
- `docs/quickstart/what-ready-for-review-means.md`, a plain-language explainer for city leaders
- Marker Rules and a skip-steps protocol in `AGENTS.md`
- validator check that blocks bare `[[REQUIRES_...]]` markers in public docs

### Changed

- README points Claude Code users to the first session, model guide, and readiness explainer

### Notes

- tested in Claude Code against a fictional mock city with Opus 5.5 (high), Sonnet 5.5 (medium), and Haiku 5.5 (high)
- the previous release is preserved as tag `v1.0.0-legacy` and branch `legacy-v1`

## [Unreleased]

### Added

- public repository root documentation
- clear boundary language between reusable toolkit surface and workspace-only internals
- contribution guidance that preserves module boundaries and placeholder discipline
- a code of conduct with public and sensitive reporting guidance

### Changed

- none

### Removed

- none

### Notes

- this changelog is intentionally minimal until the public repo has real release entries
- release versions should be added only after release criteria are met
- internal build artifacts should not be recorded here unless they become public-facing changes

## Release Guidance

When the public repo is ready for versioned releases, use entries that explain:

- what became publicly available
- which toolkit modules changed
- whether examples, templates, prompts, or evaluation materials were updated
- what assumptions or limitations still apply

Keep release notes concise and traceable.
