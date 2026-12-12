<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/hero-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/hero-light.png">
    <img alt="Joaquín Iván Riquelme Landaeta — Founder · Technology Development · Applied Research" src="assets/editorial/hero-light.png" width="100%">
  </picture>
</p>

# Joaquín Iván Riquelme Landaeta

**Founder · Technology Development · Applied Research**

<p>
  <a href="#selected-products">Selected Products</a> ·
  <a href="#native-engineering--computing-environments">Native &amp; OS Engineering</a> ·
  <a href="#technology--research-architecture">Architecture &amp; R&amp;D</a> ·
  <a href="https://www.linkedin.com/in/jriqland/">LinkedIn</a>
</p>

I build software products, native developer tooling, and applied research systems—combining **applied AI**, **local-first desktop and CLI software**, **Linux and multi-OS environments**, and **human performance science**.

My engineering approach is shaped by a multidisciplinary background: **university studies in Kinesiology** (in progress), **combat-sport physical preparation and calisthenics coaching**, and **international professional experience as a snowsports instructor in the United States**. Across projects, I lead product direction, systems design, and acceptance criteria while combining direct implementation, AI-assisted development, agent coordination, and evidence-led validation.

---

## Selected Products

### Riland Sapiens — Governed AI Work &amp; Local-First Desktop

- **Problem:** AI-assisted engineering breaks down when context drifts, agent roles blur, and reported progress diverges from verified state.
- **Design Objective:** A local-first Electron desktop environment designed to keep agent authority boundaries, read-only progress observability, and workspace isolation explicit.
- **Demonstrated in Public Evidence:** Interface demonstrations rendered with deterministic synthetic fixtures showing read-only agent team composition, declared roadmap node counts, and an isolated conversation workspace (historically reported Electron provenance for the conversation capture) without live model calls.
- **Owner Contribution:** Product thesis, authority model, information architecture, acceptance criteria, direct implementation contributions, and review of behavioral evidence.
- **Competencies:** Electron · Next.js · React · TypeScript · Drizzle/SQLite · multi-agent governance · sandboxed execution boundaries.
- **Stage:** Private product development · [Read the engineering case study](work/intelligent-work-systems.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/sapiens-showcase-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/sapiens-showcase-light.png">
    <img alt="Riland Sapiens — Team authority boundaries and read-only progress observability" src="assets/editorial/sapiens-showcase-light.png" width="100%">
  </picture>
</p>

<details>
<summary>Additional Sapiens capture (isolated conversation workspace)</summary>

<p align="center"><img src="assets/showcase/sapiens/conversation-synthetic.png" alt="Riland Sapiens conversation workspace displaying a synthetic astronomy exchange" width="100%"></p>
<p align="center"><sub>Conversation workspace interface demonstration (historically reported Electron provenance) rendered with deterministic synthetic fixtures and no live model calls.</sub></p>

</details>

---

### Riland Performance System — Combat-Sport Coaching &amp; SportsTech

- **Problem:** Combat-sport coaching workflows require fight-week timelines, readiness alerts, and asymmetric load/injury tracking that general consumer fitness software does not model as a unified coaching decision-support system.
- **Technological Value:** Responsive coaching workspace uniting athlete readiness alerts, physical assessments, longitudinal tracking, and 3D anatomical/injury visualization tooling within non-clinical decision-support boundaries.
- **Owner Contribution:** Domain workflow modeling (from kinesiology and combat-sport conditioning), product direction, implementation contributions, and automated browser/accessibility QA.
- **Competencies:** Next.js · React · TypeScript · Supabase · Three.js (`@react-three/fiber`) · Vitest · Playwright · `axe-core`.
- **Stage:** Versioned product development (`v0.62`) · [Read the engineering case study](work/sportstech-and-performance.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/rps-showcase-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/rps-showcase-light.png">
    <img alt="Riland Performance System — Coach readiness dashboard, physical assessment output, and mobile view" src="assets/editorial/rps-showcase-light.png" width="100%">
  </picture>
</p>

<details>
<summary>Additional RPS captures (assessment workflows, history, and responsive mobile view)</summary>

<p align="center"><img src="assets/showcase/rps/assessment-form-desktop.png" alt="Riland Performance System assessment form with synthetic input" width="100%"></p>
<p align="center"><sub>Assessment workflow rendered with synthetic athlete fixtures.</sub></p>

<p align="center"><img src="assets/showcase/rps/evaluations-list-desktop.png" alt="Riland Performance System desktop assessment history with synthetic records" width="100%"></p>
<p align="center"><img src="assets/showcase/rps/evaluations-list-mobile.png" alt="Responsive Riland Performance System assessment overview with synthetic records" width="340"></p>

</details>

---

## Native Engineering &amp; Computing Environments

Beyond conventional web applications, my work centers on **native tooling, shell automation, operating-system administration, and isolated verification environments**:

- **Riland SWDAI (Shell-Native Tooling):** Custom CLI and workspace runtime for organizing concurrent development sessions, PTY/lane isolation, and relocatable source execution across desktop and remote surfaces. [Read the native tooling case study](work/native-tooling-and-engineering.md).
- **Linux &amp; Multi-OS Practice:** Modular provisioning scripts, desktop/GPU tuning, pre-change backup snapshots, and explicit rollback paths across specialized computing environments.
- **Containers, Isolation &amp; Quality Engineering:** Dockerized workflows, Git worktree hygiene, cgroup/sandbox boundaries, and headless Chromium visual QA—kept local-first and reversible.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/native-environments-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/native-environments-light.png">
    <img alt="Native Engineering and Computing Environments — Verified isolated SWDAI test suite execution and OS capabilities" src="assets/editorial/native-environments-light.png" width="100%">
  </picture>
</p>

<p align="center"><sub>Left: editorial extracts recomposed from isolated temporary-sandbox SWDAI test runs (internal script names, mission IDs, and host paths omitted).</sub></p>

---

## Technology &amp; Research Architecture

Each product, prototype, and research track under **Riland** is maintained with explicit maturity boundaries rather than presenting early concepts as finished systems:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/ecosystem-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/ecosystem-light.png">
    <img alt="Riland Technology and Research Architecture — Intelligent Systems, Domain Software, Applied R&D" src="assets/editorial/ecosystem-light.png" width="100%">
  </picture>
</p>

- **Domain Prototypes:** Synthetic SaaS exploration for architecture, engineering, and construction (AEC) studio operations (Next.js + Drizzle/SQLite + deny-default authorization prototype).
- **Applied R&amp;D (Conceptual / Synthetic):** **RPS Lab** (longitudinal combat-sport performance research design separated from production athlete data), **Riland Labs** (applied AI R&amp;D), and **Riland Education** (evidence-based learning exploration).
- **Core Stack:** TypeScript · JavaScript · Python · Node.js · React · Next.js · Electron · Shell/Bash · Linux · Docker · SQLite · PostgreSQL · Supabase · Drizzle ORM · Playwright · Vitest · GitHub Actions.

---

## Collaboration

Open to international remote roles, technical leadership, implementation contracts, and applied research partnerships in **applied AI, product engineering, native developer tooling, quality engineering, and performance technology** from Temuco, Chile. [Connect on LinkedIn](https://www.linkedin.com/in/jriqland/).

<details>
<summary>Resumen en español</summary>

Soy **Joaquín Iván Riquelme Landaeta**, fundador de **Riland**. Diseño y construyo productos de software, herramientas nativas de ingeniería y sistemas de investigación aplicada—combinando **IA aplicada**, **software local-first de escritorio y CLI**, **administración de entornos Linux** y **ciencias del rendimiento humano**.

Mi enfoque integra estudios universitarios de **Kinesiología** (en curso), preparación física en deportes de combate y calistenia, y experiencia internacional como instructor de deportes de nieve en Estados Unidos. Lidero dirección de producto, diseño de sistemas y criterios de validación, combinando implementación directa, desarrollo asistido por IA, coordinación de agentes y verificación basada en evidencia.

- **Riland Sapiens:** Aplicación de escritorio Electron local-first para trabajo multi-agente gobernado y trazable ([caso de estudio](work/intelligent-work-systems.md)).
- **Riland Performance System:** Software de entrenamiento y preparación física para deportes de combate (`v0.62`, [caso de estudio](work/sportstech-and-performance.md)).
- **Riland SWDAI y práctica OS:** Herramientas CLI nativas, aislamiento de sesiones PTY/lanes, automatización Linux reversible y QA aislado ([caso de estudio](work/native-tooling-and-engineering.md)).

[Contacto profesional en LinkedIn](https://www.linkedin.com/in/jriqland/).

</details>
