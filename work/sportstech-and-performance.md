# Engineering for human performance — Riland Performance System

[← Portfolio](../README.md)

## Problem &amp; complexity

Combat-sport coaching combines athlete readiness monitoring, pain and energy tracking, physical assessments, strength programming, and fight-camp weight management. Generic fitness trackers fail because they lack combat-sport context (fight-week timelines, category targets, asymmetric load/injury signals) and blur coaching support with clinical claims.

## Owner contribution &amp; product decisions

Drawing on university studies in kinesiology, combat-sport physical preparation, and calisthenics coaching, I lead product direction, define domain models and calculations, contribute to implementation, and enforce browser and accessibility QA.

Key product decisions:

- **Coach-led decision support:** Surfacing active athlete alerts (pain/energy thresholds) and upcoming fight-camp timelines in one operational summary.
- **Explicit safety boundaries:** Framing weight-projection metrics as illustrative planning tools rather than clinical clearance or medical advice.
- **Responsive field usability:** Designing both desktop planning views and mobile check-in/alert views for gym and ringside contexts.

## Engineering disciplines

- Domain modeling of sports-science workflows into Next.js, React, TypeScript, and Supabase.
- Responsive UI engineering across desktop and mobile viewports.
- 3D anatomical/injury visualization tooling (`three`, `@react-three/fiber`) and asset optimization.
- Automated Vitest regression suites, Playwright module QA, and `axe-core` accessibility audits.

## Validation &amp; demonstrated outcome

Validated across desktop and mobile viewports using synthetic athlete fixtures, Playwright E2E checks, typechecking, security checks, and accessibility contrast audits. Public evidence demonstrates the coach dashboard, fight-camp weight projection, assessment workflows, and mobile responsiveness.

[View selected RPS evidence](../README.md#riland-performance-system--combat-sport-coaching--sportstech).

## Current stage

Versioned product development (`v0.62`). The associated **RPS Lab** research initiative remains separate in research design and synthetic-data experimentation; no published human-study results are claimed.
