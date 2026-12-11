# Engineering for human performance — Riland Performance System

[← Portfolio](../README.md)

## Problem &amp; complexity

Combat-sport coaching combines athlete readiness monitoring, pain and energy tracking, physical assessments, strength programming, and fight-camp planning. Generic fitness trackers lack combat-sport context (fight-week timelines, category targets, asymmetric load/injury signals) and often blur coaching support with clinical claims.

## Owner contribution &amp; product decisions

Drawing on university studies in kinesiology (in progress), combat-sport physical preparation, and calisthenics coaching, I lead product direction, define domain models and calculations, contribute directly to implementation alongside AI-assisted workflows, and enforce browser and accessibility QA.

Key product decisions:

- **Coach-led decision support:** Surfacing active athlete alerts (pain/energy thresholds) and upcoming fight-camp timelines in one operational summary.
- **Non-clinical boundaries:** Framing coaching metrics and planning views strictly as decision-support tools rather than clinical clearance or medical advice.
- **Responsive field usability:** Designing both desktop planning views and mobile check-in/alert views for gym and ringside contexts.

## Engineering disciplines

- Domain modeling of sports-science workflows into Next.js, React, TypeScript, and Supabase.
- Responsive UI engineering across desktop and mobile viewports.
- 3D anatomical/injury visualization tooling (`three`, `@react-three/fiber`) and asset optimization.
- Automated Vitest regression suites, Playwright module QA, and `axe-core` accessibility audits.

## Validation &amp; demonstrated outcome

The project maintains Vitest unit/regression suites, Playwright E2E checks, typechecking, and `axe-core` accessibility audits. Publicly demonstrated interfaces in this portfolio show the coach readiness dashboard, computed physical assessment output, assessment history, and responsive mobile views rendered with synthetic athlete fixtures.

[View selected RPS evidence](../README.md#riland-performance-system--combat-sport-coaching--sportstech).

## Current stage

Versioned product development (`v0.62`). The associated **RPS Lab** research initiative remains separate in conceptual research design and synthetic-data experimentation; no published human-study results are claimed.
