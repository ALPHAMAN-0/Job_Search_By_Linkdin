# Job_Search_By_Linkdin: documentation

A resume-based job search portal. A job seeker uploads a PDF or DOCX resume, and the app ranks stored jobs by fit, with explainable scores and apply links. It is built with React, Express 5, MongoDB 7 and a Node.js worker. The code is in `resume_job_portal/`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code, test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are | Read |
|---------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files were not written by this documentation and are left as they are.

- [ARCHITECTURE.md](../ARCHITECTURE.md): an older architecture note at the repository root. It predates this folder.
- [README.md](../README.md): the project overview at the repository root.
- Short component notes at the repository root: [Backend.md](../Backend.md), [Frontend.md](../Frontend.md), [Worker.md](../Worker.md), [Database.md](../Database.md) and [Shared.md](../Shared.md).
- [resume_job_portal/docs/](../resume_job_portal/docs/): the app's own `docs` folder, with three files that are empty: `architecture.md`, `api-contract.md` and `mvp-roadmap.md`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `5a07fac` | Whole repository. Migrated from the 2026-12-05 layout: arc42 moved to `02-arc42/`, ADRs to `04-adr/` (converted to MADR, plus ADR-0006), RTM to `05-rtm/`, and the C4 model and Docs as Code pillars added |
