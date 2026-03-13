# Agent-Native Repository Spec

This repository hosts an opinionated specification for designing codebases that stay smooth under AI-assisted development as they grow.

The core thesis is simple: large codebases do not fail agents only because of size. They fail because relevant context is ambiguous, ownership is unclear, and routine changes require wide reasoning. The spec in this repo is designed to counter that by making repository structure, boundaries, contracts, and verification explicit.

## What Is Included

- `agent-native-repo-spec.md`
  - A detailed repository constitution for agent-first engineering.
  - Defines capsules as the primary unit of ownership, reasoning, and verification.
  - Covers repository topology, manifest schema, dependency rules, contracts, testing, context compilation, enforcement, and adoption strategy.

## Intended Use

Use this spec as a starting point if you want to build or refactor a codebase so that:

- most changes stay inside one bounded capability
- AI agents can orient quickly without reading the whole repo
- cross-boundary edits flow through explicit contracts
- local tests and metadata make changes easier to verify
- architecture rules are enforced mechanically instead of living only in prompts

## Recommended Next Steps

The spec is meant to be paired with implementation artifacts such as:

- a root `AGENTS.md`
- per-capsule `manifest.yaml` files
- dependency boundary linting
- generated repo maps and context packs
- CI rules that validate architecture freshness

## File

- `agent-native-repo-spec.md`

## Status

Draft, but detailed enough to use as a working standard and adapt into a real repository policy.
