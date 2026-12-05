# arc42 architecture documentation

This folder holds the architecture of the Job_Search_By_Linkdin portal, following the
[arc42](https://arc42.org) template. Each of the 12 sections is one file.

The portal is a resume-based job search app. A user uploads a PDF or DOCX resume. The backend
extracts the text, builds a short profile (target title, skills, keywords), and ranks the stored
jobs against that profile. The ranked list shows a score, matched and missing skills, a
recommendation and a direct apply link. A React single-page app is the front end. An Express API
is the back end. A separate Node worker refreshes job matches on a timer. MongoDB stores all data.
The code lives under `resume_job_portal/`.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records live in [../adr/README.md](../adr/README.md). Requirements live in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
