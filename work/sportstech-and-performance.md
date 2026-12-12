# Human Performance Technology — Riland Performance System

[← Portfolio](../README.md)

## Problem

Combat-sport coaching combines athlete readiness monitoring, pain and energy tracking, physical assessments, strength programming, and fight-camp planning. This creates a specific software design and sports-workflow problem: fight-week timelines, weight-category targets, and asymmetric load or injury signals must be surfaced as structured coaching decision support without blurring into clinical diagnosis.

## Engineering Challenge

Modeling domain-specific sports-science workflows into a responsive web application requires clear separation between coach decision-support calculations and medical clearance, reliable desktop and ringside mobile usability, and automated verification across UI, accessibility, and calculation paths.

## Design Decision

- **Operational readiness summary:** Aggregate active athlete pain/energy threshold alerts and upcoming fight-camp timelines in a unified coach workspace.
- **Strict non-clinical boundaries:** Frame computed metrics (such as Brzycki 1RM estimates and load/pain flags) strictly as coaching decision-support tools rather than clinical advice.
- **Dual-viewport workflow:** Build desktop planning and evaluation views alongside mobile check-in and assessment-history views for gym and ringside use.
- **Reproducible development environment:** Maintain a Dev Container configuration alongside automated unit, E2E, and accessibility checks.

## Contribution

Drawing on university studies in kinesiology (in progress) and practical experience in combat-sport physical preparation and calisthenics coaching, I lead product direction, model domain workflows and calculation rules, contribute directly to implementation alongside AI-assisted engineering, and enforce automated browser and accessibility QA.

## Demonstrated Outcome

- **Implemented product (`v0.62`):** Next.js, React, TypeScript, and Supabase application with coach readiness dashboard, multi-step physical assessment form, Brzycki 1RM computation, exercise history, responsive mobile views, and 3D anatomical/injury visualization tooling (`three`, `@react-three/fiber`).
- **Automated verification:** Maintains Vitest unit/regression suites, Playwright E2E checks, TypeScript typechecking, and `axe-core` accessibility audits.
- **Publicly demonstrated interfaces:** Portfolio visuals present desktop and mobile views rendered with synthetic athlete fixtures (`Valentina Soto`, `Alex Rivera`).

[View RPS in the portfolio](../README.md#human-performance-technology--riland-performance-system)

## Current Stage

Versioned product development (`v0.62`). Related longitudinal sports-science research remains separated under synthetic/conceptual design; no human-subject clinical outcomes or commercial efficacy claims are made.
