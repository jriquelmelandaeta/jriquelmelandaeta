# Intelligent work systems — Riland Sapiens

[← Portfolio](../README.md)

## Problem &amp; complexity

AI-assisted software engineering breaks down as projects scale across multiple tasks, tools, and agents: context drifts, team roles become ambiguous, and reported progress can diverge from verified reality. Designing a local-first desktop environment requires keeping human oversight, authority boundaries, and provenance explicit without overwhelming the operator.

## Owner contribution &amp; product decisions

As founder and product owner, I define the product thesis, authority model, information hierarchy, and acceptance criteria. Delivery combines systems design, direct implementation contributions, AI-assisted engineering, agent coordination, and independent technical review of behavioral evidence.

Key product design objectives reflected in the public interface:

- **Authority separation:** Team membership is modeled as an explicit read-only composition rather than granting implicit execution authority.
- **Honest observability:** Roadmap node counts are surfaced as declared states rather than fabricated completion percentages.
- **Local-first framing:** Application state and workspace context are structured for inspectable local workflows rather than opaque cloud-only logs.

## Engineering disciplines

- Local-first desktop product development (Electron, Next.js, React, Drizzle/SQLite).
- Information design for multi-agent coordination, provenance, and human review.
- Execution isolation and sandboxed runtime boundaries.
- Deterministic synthetic fixture design for UI and IPC boundary verification.

## Validation &amp; demonstrated outcome

The repository includes automated regression suites, window-isolation and worktree-lease E2E tests, and renderer checks against synthetic IPC boundary fixtures. Publicly demonstrated behavior in this portfolio covers real Electron conversation, agent-team composition, and read-only progress interfaces rendered under synthetic fixtures without live model execution or external certification claims.

[View selected Sapiens evidence](../README.md#riland-sapiens--governed-ai-work--local-first-desktop).

## Current stage

Private product development. Proprietary workflows, internal orchestration rules, and operational data remain private.
