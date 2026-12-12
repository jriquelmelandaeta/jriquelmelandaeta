# Intelligent Work Systems — Riland Sapiens

[← Portfolio](../README.md)

## Problem

AI-assisted software engineering degrades as work scales across concurrent tasks, tools, and agents: context drifts across sessions, team roles blur into implicit execution rights, and reported progress diverges from verified repository state.

## Engineering Challenge

Designing a local-first desktop environment for multi-agent engineering requires keeping human oversight, authority boundaries, and state provenance explicit at the UI and IPC layers without hiding failures behind optimistic percentages or opaque cloud logs.

## Design Decision

- **Read-only team composition:** Model agent teams as explicit, inspectable rosters (`read-only`) rather than granting implicit dispatch or execution authority through group membership.
- **Declared-state observability:** Surface roadmap node counts by declared state (`COMPLETE`, `ACTIVE`, `VALIDATING`, `PLANNED`) instead of synthesizing completion percentages.
- **Local-first persistence and isolation:** Structure application state, conversation exports, and workspace context around local Drizzle/SQLite persistence and isolated worktree leases.
- **Deterministic boundary verification:** Verify UI and IPC behavior using synthetic fixtures with zero live model calls.

## Contribution

As founder and product owner, I defined the product thesis, authority model, information architecture, invariants, and acceptance criteria. Delivery combined systems design, direct implementation contributions, AI-assisted engineering coordination, and technical review of behavioral evidence.

## Demonstrated Outcome

- **Implemented architecture:** Electron, Next.js, React, TypeScript, and Drizzle/SQLite desktop application with local conversation workspace, agent-team roster, and progress observability views.
- **Automated verification:** The repository maintains automated regression suites, window-isolation and worktree-lease E2E tests, and renderer checks against synthetic IPC boundary fixtures.
- **Publicly demonstrated interfaces:** Portfolio visuals show the agent-team composition view, read-only progress observability view, and isolated conversation workspace rendered under deterministic synthetic fixtures without live model execution. The conversation capture has historically reported Electron provenance; the team and progress captures are presented as synthetic-fixture interface demonstrations without claiming individual capture runtime provenance.

[View Sapiens in the portfolio](../README.md#intelligent-systems--riland-sapiens)

## Current Stage

Private product development. Proprietary orchestration workflows, internal rules, and operational data remain excluded from public disclosure.
