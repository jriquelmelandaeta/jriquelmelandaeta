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
  <a href="#selected-engineering-work">Selected Work</a> ·
  <a href="#intelligent-systems--riland-sapiens">Sapiens</a> ·
  <a href="#native-engineering--riland-swdai">SWDAI</a> ·
  <a href="#human-performance-technology--riland-performance-system">RPS</a> ·
  <a href="#systems-engineering--computing-environments">Systems &amp; OS</a> ·
  <a href="#technology-to-project-evidence-map">Evidence Map</a> ·
  <a href="https://www.linkedin.com/in/jriqland/">LinkedIn</a>
</p>

I design and build software products, native developer tooling, and applied domain systems—combining **applied AI**, **local-first desktop and CLI software**, **Linux and Windows computing environments**, and **human performance science**.

**Development Model:** Across these systems, I serve as founder, product owner, and systems architect—defining requirements, system invariants, authority boundaries, and acceptance criteria. Execution combines direct implementation, AI-assisted engineering, multi-agent coordination, and evidence-led verification against isolated runs and automated checks. Specific maturity boundaries and provenance limits are noted where material.

---

## Selected Engineering Work

| System | Domain | Current Stage | Verified Scope | Case Study |
| --- | --- | --- | --- | --- |
| **Riland Sapiens** | Intelligent Systems / Multi-Agent Governance | Private product development | Local-first Electron/Next.js/SQLite architecture, regression &amp; worktree-lease E2E suites, synthetic-fixture UI demos | [intelligent-work-systems.md](work/intelligent-work-systems.md) |
| **Riland SWDAI** | Native Engineering / CLI &amp; Session Runtime | Active tooling development | Relocatable shell CLI, PTY/lane isolation, zero zombie processes, runtime rollback, `3/3 PASS` sandbox runs | [native-tooling-and-engineering.md](work/native-tooling-and-engineering.md) |
| **Riland Performance System** | Human Performance Technology / SportsTech | Versioned development (`v0.62`) | Next.js/Supabase coaching workspace, Brzycki 1RM &amp; readiness alerts, Three.js, Vitest/Playwright/`axe-core`, Dev Container | [sportstech-and-performance.md](work/sportstech-and-performance.md) |

---

## Intelligent Systems — Riland Sapiens

- **Problem:** Multi-agent AI engineering breaks down when session context drifts, team membership implies unbounded execution authority, and reported progress diverges from verified repository state.
- **Engineering Challenge &amp; Design Decision:** Keep human oversight, read-only team composition, and declared roadmap node counts (`COMPLETE`, `ACTIVE`, `VALIDATING`, `PLANNED`) explicit across the UI and IPC boundaries rather than fabricating completion percentages.
- **Contribution:** Product thesis, authority model, information architecture, acceptance invariants, direct implementation contributions, and behavioral evidence review.
- **Demonstrated Outcome:** Interface demonstrations rendered with deterministic synthetic fixtures and no live model calls (historically reported Electron provenance for the conversation workspace; team and progress views presented as synthetic-fixture interface demos). Backed by repository regression, window-isolation, and worktree-lease E2E suites.
- **Stage:** Private product development · [Read case study](work/intelligent-work-systems.md).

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

## Native Engineering — Riland SWDAI

- **Problem:** Concurrent development sessions and experimental branches across shell and desktop workflows easily leak state, leave orphaned processes, or break when tools depend on a fixed working directory.
- **Engineering Challenge &amp; Design Decision:** Build a shell-native CLI and workspace runtime with relocatable source resolution, distinct PTY/lane isolation, and explicit runtime rollback mechanisms.
- **Contribution:** Operational requirements, workspace/lane isolation design, shell/CLI authoring and review, and validation against isolated sandbox runs.
- **Demonstrated Outcome:** Observed isolated temporary-sandbox runs (`3/3 PASS`, `exit 0`) verified consistent source identity across checkout, `/tmp`, and nested directories; parallel PTY sibling sessions with zero residual zombie processes; and passing core contract and proof checks.
- **Stage:** Active native tooling development · [Read case study](work/native-tooling-and-engineering.md).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/native-environments-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/native-environments-light.png">
    <img alt="Native Engineering and Computing Environments — Observed isolated SWDAI test suite execution and OS capabilities" src="assets/editorial/native-environments-light.png" width="100%">
  </picture>
</p>

<p align="center"><sub>Left: editorial summary recomposed from isolated temporary-sandbox SWDAI test outputs (internal scripts, mission IDs, and host paths omitted).</sub></p>

---

## Human Performance Technology — Riland Performance System

- **Problem:** Combat-sport coaching requires unifying fight-week timelines, weight-category targets, pain/energy alerts, and asymmetric load signals into a structured coaching decision-support workflow without blurring into clinical diagnosis.
- **Engineering Challenge &amp; Design Decision:** Model sports-science workflows with strict non-clinical boundaries, dual desktop/ringside-mobile usability, and automated calculation, UI, and accessibility verification.
- **Contribution:** Domain workflow modeling (grounded in kinesiology and combat-sport conditioning), product direction, direct implementation contributions, and Playwright/`axe-core` QA enforcement.
- **Demonstrated Outcome:** Versioned Next.js, TypeScript, and Supabase application (`v0.62`) featuring readiness alerts, multi-step physical assessments, Brzycki 1RM calculation, 3D anatomical/injury visualization (`three`, `@react-three/fiber`), Dev Container setup, and Vitest/Playwright/`axe-core` suites. Visuals below use synthetic athlete fixtures.
- **Stage:** Versioned product development (`v0.62`) · [Read case study](work/sportstech-and-performance.md).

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

## Systems Engineering &amp; Computing Environments

Computing environment work is grounded in documented operational practice rather than generic platform claims:

- **Linux &amp; Windows Operational Practice:** Documented workstation administration, hardware and GPU diagnostic logging, and environment-fit execution across Linux and Windows hosts.
- **Containerized &amp; Isolated Workflows:** Dev Container configuration for reproducible RPS development, Git worktree isolation, cgroup/sandbox boundaries, and headless Chromium visual QA.
- **Runtime Recovery &amp; Rollback:** Explicit runtime rollback mechanisms in SWDAI and pre-change backup snapshots for modular configuration scripts (bounded to documented tooling and scripts, without claiming system-wide OS rollback or macOS support).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/editorial/ecosystem-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/editorial/ecosystem-light.png">
    <img alt="Riland Technology and Research Architecture — Intelligent Systems, Domain Software, Applied R&amp;D" src="assets/editorial/ecosystem-light.png" width="100%">
  </picture>
</p>

---

## Technology-to-Project Evidence Map

| Technology / Discipline | Applied Project(s) | Verifiable Evidence / Scope |
| --- | --- | --- |
| **TypeScript · React · Next.js** | Sapiens · RPS · Domain Prototypes | Production-structured UIs, synthetic-fixture showcases, typechecked builds |
| **Electron · Drizzle ORM · SQLite** | Sapiens | Local-first desktop persistence, IPC boundary fixtures, worktree-lease E2E |
| **Supabase · PostgreSQL** | RPS | Versioned `v0.62` athlete, evaluation, and coaching data workflows |
| **Three.js (`@react-three/fiber`)** | RPS | 3D anatomical/injury visualization tooling |
| **Shell / Bash · PTY Isolation** | SWDAI · Linux Practice | Relocatable CLI execution, concurrent PTY sessions, zero zombie processes, runtime rollback |
| **Vitest · Playwright · `axe-core`** | Sapiens · RPS · SWDAI | Unit/regression suites, E2E browser/isolation checks, accessibility audits, headless Chromium QA |
| **Dev Containers · Git Worktrees** | RPS · SWDAI · Sapiens | Reproducible RPS Dev Container, isolated worktree leases, sandboxed verification |
| **Linux &amp; Windows Diagnostics** | Computing Environments | Documented OS/hardware/GPU diagnostics and modular provisioning scripts |

---

## Professional Background

- **Founder &amp; Technology Development (Riland):** Product thesis, systems architecture, invariants, and multi-agent engineering coordination across applied AI, native CLI tooling, and domain software.
- **Kinesiology (University Studies in Progress):** Domain foundation for biomechanical, load-management, and physical-assessment modeling in human performance software.
- **Combat-Sport Conditioning &amp; Calisthenics Coaching:** Applied coaching experience informing fight-week workflows, readiness alerts, and non-clinical decision-support design.
- **International Snowsports Instructor (United States):** Cross-cultural communication, instructional clarity, and high-reliability execution in outdoor operational environments.

---

## Collaboration

Open to international remote roles, technical leadership, implementation contracts, and applied research partnerships in **applied AI systems, product engineering, native developer tooling, quality engineering, and human performance technology** from Temuco, Chile. [Connect on LinkedIn](https://www.linkedin.com/in/jriqland/).

<details>
<summary>Resumen en español</summary>

Soy **Joaquín Iván Riquelme Landaeta**, fundador de **Riland**. Diseño y construyo productos de software, herramientas nativas de ingeniería y sistemas aplicados de dominio, combinando **IA aplicada**, **software local-first de escritorio y CLI**, **entornos Linux y Windows** y **ciencias del rendimiento humano**.

Como fundador y arquitecto de sistemas, defino dirección de producto, invariantes, límites de autoridad y criterios de aceptación, combinando implementación directa, ingeniería asistida por IA, coordinación multi-agente y verificación basada en evidencia.

- **Riland Sapiens:** Sistema local-first para trabajo multi-agente gobernado y trazable ([caso de estudio](work/intelligent-work-systems.md)).
- **Riland SWDAI y práctica OS:** CLI nativo, aislamiento de sesiones PTY/lanes, mecanismos de rollback de runtime y diagnóstico Linux/Windows ([caso de estudio](work/native-tooling-and-engineering.md)).
- **Riland Performance System:** Software de entrenamiento y preparación física para deportes de combate (`v0.62`, [caso de estudio](work/sportstech-and-performance.md)).

[Contacto profesional en LinkedIn](https://www.linkedin.com/in/jriqland/).

</details>
