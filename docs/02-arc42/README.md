# arc42: the whole architecture

This folder describes the architecture of the Job_Search_By_Linkdin portal in the [arc42](https://arc42.org) template: one file per section. The portal is a resume-based job search app. A job seeker uploads a PDF or DOCX resume. The backend extracts the text, builds a short profile (target title, skills, keywords) and ranks the stored jobs against that profile. The ranked list shows a score, the matched and missing skills, a recommendation and a direct apply link. A React single-page app is the frontend, an Express API is the backend, and a separate Node.js worker refreshes the jobs and matches on a timer. MongoDB stores all data. The code lives under `resume_job_portal/`.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the portal does for job seekers, its quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Fixed technology choices (Express 5, React 19, MongoDB 7) and the conventions the code follows |
| 3 | [Context and scope](03-context-and-scope.md) | The job seeker, the apply links and the database; what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technology choices, each with its ADR |
| 5 | [Building block view](05-building-block-view.md) | The frontend, backend, worker and database, and the source file of each block |
| 6 | [Runtime view](06-runtime-view.md) | Three flows: resume upload, the worker's timer run, and a recompute request |
| 7 | [Deployment view](07-deployment-view.md) | Local setup with npm scripts and Docker Compose; environment variable names |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Validation, errors, logging, persistence and the lack of authentication |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The list of ADRs, with status and date |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality scenarios the code shows, with their requirement IDs |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | The main risks: no authentication, public resumes, committed secrets, no tests |
| 12 | [Glossary](12-glossary.md) | The domain terms: resume, profile, job, match, score parts |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md), [§4](04-solution-strategy.md) and [§5](05-building-block-view.md). The C4 diagrams in [../03-c4-model/](../03-c4-model/README.md) show the same parts visually. Requirements and their status are in the [RTM](../05-rtm/README.md). Decisions are in the [ADR index](../04-adr/README.md).

**Evidence:** `resume_job_portal/` (the whole app), `README.md` (the purpose statement)
