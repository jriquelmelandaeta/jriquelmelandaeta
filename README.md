<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/hero-light.png">
    <img alt="Joaquín Iván Riquelme Landaeta — Riland Founder Engineering Portfolio" src="assets/editorial/hero-light.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#selected-products">Selected Products</a> ·
  <a href="#native-engineering--computing-environments">Native &amp; OS Engineering</a> ·
  <a href="#portfolio--research-architecture">Portfolio &amp; R&amp;D</a> ·
  <a href="#founder-identity">Founder Identity</a> ·
  <a href="https://www.linkedin.com/in/jriqland/">LinkedIn</a>
</p>

I am **Joaquín Iván Riquelme Landaeta**, founder of **Riland**. I design and build software products, native developer tooling, and applied research systems for complex work—combining product direction, systems design, implementation contributions, AI-assisted engineering, and evidence-led validation.

---

## Selected Products

### Riland Sapiens — Governed AI Work &amp; Local-First Desktop

AI-assisted technical work breaks down when context, authority, and verification blur together. **Sapiens** is a local-first Electron desktop application built to keep multi-agent work reviewable, bounded, and accountable. I lead product direction, information architecture, acceptance criteria, and validation design.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/sapiens-showcase-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/sapiens-showcase-light.png">
    <img alt="Riland Sapiens — Agent Teams authority boundaries and read-only progress observability" src="assets/editorial/sapiens-showcase-light.png" width="100%">
  </picture>
</p>

- **Differentiation:** Explicit team membership without implicit execution authority; read-only progress observability where node counts never fabricate completion percentages.
- **Engineering &amp; Validation:** Electron + Next.js + React + Drizzle/SQLite + sandboxed execution boundaries, verified through E2E window-isolation, cgroup/worktree hygiene, and deterministic synthetic IPC fixture checks.
- **Stage:** Private product development · [Read the engineering case study](work/intelligent-work-systems.md).

<details>
<summary>Additional Sapiens capture (isolated Electron conversation workspace)</summary>

<p align="center"><img src="assets/showcase/sapiens/conversation-synthetic.png" alt="Riland Sapiens Electron conversation workspace displaying a synthetic astronomy exchange" width="100%"></p>
<p align="center"><sub>Real application interface · deterministic synthetic conversation fixture · no live model execution.</sub></p>

</details>

---

### Riland Performance System — Combat-Sport Coaching &amp; SportsTech

**RPS** translates combat-sport coaching and physical preparation into a responsive software product: athlete readiness alerts, physical assessments, longitudinal monitoring, and fight-camp planning. I define domain workflows from my background in kinesiology and combat-sport conditioning, contribute to implementation, and enforce automated QA.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/rps-showcase-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/rps-showcase-light.png">
    <img alt="Riland Performance System — Desktop coach workspace, fight-camp weight projection, and mobile view" src="assets/editorial/rps-showcase-light.png" width="100%">
  </picture>
</p>

- **Differentiation:** Domain-specific coaching workflows (pain/energy alerts, fight-week timelines, illustrative weight projections) paired with 3D anatomical/injury visualization tooling and strict non-clinical boundaries.
- **Engineering &amp; Validation:** Next.js + React + TypeScript + Supabase + Three.js (`@react-three/fiber`), validated across desktop and mobile viewports with Vitest, Playwright E2E modules, and `axe-core` accessibility audits.
- **Stage:** Versioned product development (`v0.62`) · [Read the engineering case study](work/sportstech-and-performance.md).

<details>
<summary>Additional RPS captures (assessment workflows, history, and responsive mobile views)</summary>

<p align="center"><img src="assets/showcase/rps/assessment-form-desktop.png" alt="Riland Performance System assessment form with synthetic input and calculated estimate" width="100%"></p>
<p align="center"><sub>Assessment workflow · synthetic fixture input.</sub></p>

<p align="center"><img src="assets/showcase/rps/assessment-result-desktop.png" alt="Riland Performance System assessment result and exercise history using synthetic records" width="100%"></p>
<p align="center"><img src="assets/showcase/rps/evaluations-list-desktop.png" alt="Riland Performance System desktop assessment history with synthetic records" width="100%"></p>
<p align="center"><img src="assets/showcase/rps/evaluations-list-mobile.png" alt="Responsive Riland Performance System assessment overview with synthetic records" width="340"></p>

</details>

---

## Native Engineering &amp; Computing Environments

My engineering practice extends beyond browser applications into native tooling, operating-system administration, and isolated verification environments. I select or build the computing environment that fits the problem—desktop, terminal, containerized, or headless.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/native-environments-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/native-environments-light.png">
    <img alt="Native Engineering and Computing Environments — synthetic CLI session and capability matrix" src="assets/editorial/native-environments-light.png" width="100%">
  </picture>
</p>

- **Riland SWDAI (Shell-Native Tooling):** Independent CLI and workspace environment for organizing multi-project development, lane isolation, and automated validation across PC and mobile surfaces. [Read the native tooling case study](work/native-tooling-and-engineering.md).
- **Linux &amp; OS Administration:** Reproducible system setup, GPU/desktop tuning, modular provisioning scripts, pre-change backup snapshots, and verified rollback paths.
- **Verification &amp; Isolation:** Git worktree hygiene, Docker containers, cgroup/sandbox boundaries, and sandboxed headless Chromium QA—distinguishing observed test evidence from reported progress.

---

## Portfolio &amp; Research Architecture

Riland encompasses distinct software products, native tools, and research initiatives—each maintained with explicit scope and maturity rather than conflating prototypes with production systems.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/ecosystem-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/ecosystem-light.png">
    <img alt="Riland Portfolio and Research Architecture — Intelligent Systems, Domain Products, Applied Research" src="assets/editorial/ecosystem-light.png" width="100%">
  </picture>
</p>

- **Beyond the flagship trio:** Operational SaaS exploration for AEC studios (**Riland Vitruvio**, Next.js 16 + Drizzle/SQLite + deny-default authorization prototype) and local-first workshop catalog tooling (**Crocheted by Jo**, PWA with IndexedDB/SQLite migrations and encrypted backup worker).
- **Applied Research:** **RPS Lab** (longitudinal combat-sport performance research design bounded from production data), **Riland Labs** (technical R&amp;D), and **Riland Education** (evidence-based learning exploration).
- **Core stack across projects:** TypeScript · JavaScript · Python · Node.js · React · Next.js · Electron · Shell/Bash · Linux · Docker · SQLite · PostgreSQL · Supabase · Drizzle ORM · Playwright · Vitest · GitHub Actions.

---

## Founder Identity

I approach software through a multidisciplinary lens shaped outside pure computer science:

- **Kinesiology &amp; Combat-Sport Conditioning:** University studies in kinesiology, physical preparation for combat sports, and calisthenics coaching inform how I model human-centered workflows, fatigue/load constraints, and decision-support tools.
- **International Instruction:** Professional experience in the United States as a snowsports instructor strengthened clear communication under real-world constraints, structured progression, and ownership of outcomes.
- **Systems Mindset:** Understand the human problem first, build the tool that fits the environment, validate it against evidence, and keep operational boundaries explicit.

**Collaboration:** Open to international remote roles, technical leadership, implementation contracts, and applied research partnerships in **applied AI, product engineering, native developer tooling, quality engineering, and performance technology** from Temuco, Chile. [Connect on LinkedIn](https://www.linkedin.com/in/jriqland/).

<details>
<summary>Resumen en español</summary>

Soy **Joaquín Iván Riquelme Landaeta**, fundador de **Riland**. Diseño y construyo productos de software, herramientas nativas de ingeniería y sistemas de investigación aplicada—combinando dirección de producto, diseño de sistemas, contribuciones a la implementación, desarrollo asistido por IA y validación basada en evidencia.

Mi trabajo abarca aplicaciones de escritorio (**Riland Sapiens**), herramientas nativas de línea de comandos y entornos Linux (**Riland SWDAI**, automatización reproducible y validación aislada), software especializado (**Riland Performance System**, prototipos como **Riland Vitruvio** y **Crocheted by Jo**) e investigación aplicada (**RPS Lab**). Mi formación en Kinesiología, preparación física en deportes de combate, calistenia y experiencia internacional como instructor de deportes de nieve en Estados Unidos guían un enfoque práctico y orientado a evidencia.

[Contacto profesional en LinkedIn](https://www.linkedin.com/in/jriqland/).

</details>
