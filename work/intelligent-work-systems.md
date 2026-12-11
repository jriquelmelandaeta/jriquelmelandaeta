# Intelligent work systems — Riland Sapiens

[← Portfolio](../README.md)

## Problem &amp; complexity

AI-assisted software engineering breaks down as projects scale across multiple tasks, tools, and agents: context drifts, team roles become ambiguous, and reported progress can diverge from verified reality. The core challenge is designing a local-first desktop environment where human oversight, authority boundaries, and provenance remain explicit without overwhelming the operator.

## Owner contribution &amp; product decisions

As founder and product owner, I define the product thesis, authority model, information hierarchy, and acceptance criteria. My work combines systems design, direct implementation contributions, coordination of AI-assisted development, and independent review of behavioral evidence.

Key product decisions reflected in the public interface:

- **Authority separation:** Team membership is modeled as an explicit read-only composition and never grants implicit execution authority.
- **Honest observability:** Roadmap node counts are surfaced as declared states rather than fabricated completion percentages.
- **Local-first framing:** Application state and workspace context are structured for deterministic inspection rather than opaque cloud-only logs.

## Engineering disciplines

- Local-first desktop product development (Electron, Next.js, React, Drizzle/SQLite).
- Information design for multi-agent coordination, provenance, and human review.
- Execution isolation and sandboxed runtime boundaries.
- Deterministic synthetic fixture design for UI and IPC boundary verification.

## Validation &amp; demonstrated outcome

Verification relies on automated regression checks, window-isolation and worktree-lease E2E tests, and deterministic renderer checks against synthetic IPC boundary fixtures. Public evidence demonstrates real Electron conversation, agent-team composition, and read-only progress interfaces without live model execution or security-control certification.

[View selected Sapiens evidence](../README.md#riland-sapiens--governed-ai-work--local-first-desktop).

## Current stage

Private product development. Proprietary workflows, internal orchestration rules, and operational data remain private under disclosure controls.
