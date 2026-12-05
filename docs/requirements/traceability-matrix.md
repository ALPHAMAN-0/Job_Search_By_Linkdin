# Requirements traceability matrix

Last reviewed: 2026-12-05.

## Sources

- `README.md` (repo root): the purpose statement. It names resume parsing, matching to relevant
  jobs, ranked results and direct apply links.
- Inferred from code: all other rows. The repo has no requirements document, no issue export,
  and no files under `resume_job_portal/docs/` (those three files are empty).

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the row says |
| Partial | Some of the row is in the code |
| Not implemented | Described in a source, but missing in the code |
| Unverified | Cannot be told from reading the code |

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Accept a PDF or DOCX resume upload through the API | README.md | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `resume_job_portal/backend/src/routes/resume.routes.js`, `resume_job_portal/backend/src/controllers/resume.controller.js` | None (no automated test) | Implemented |
| FR-02 | Extract the text of an uploaded resume | README.md | [§5](../architecture/05-building-block-view.md) | `resume_job_portal/backend/src/services/resume/extractor.service.js` | None (no automated test) | Implemented |
| FR-03 | Build a profile from the resume: target title, skills, experience, keywords | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/resume/parser.service.js` | None (no automated test) | Implemented |
| FR-04 | Store each resume and its parsed profile | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-mongodb-with-mongoose.md) | `resume_job_portal/backend/src/models/Resume.js` | None (no automated test) | Implemented |
| FR-05 | Ingest a list of jobs through the API, with duplicates merged | Inferred from code | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `resume_job_portal/backend/src/controllers/job.controller.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js` | None (no automated test) | Partial |
| FR-06 | List stored jobs through the API | Inferred from code | [§5](../architecture/05-building-block-view.md) | `resume_job_portal/backend/src/controllers/job.controller.js`, `resume_job_portal/backend/src/routes/job.routes.js` | None (no automated test) | Implemented |
| FR-07 | Score each job against a resume from 0 to 100 | Inferred from code | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/backend/src/services/matching/engine.service.js` | None (no automated test) | Implemented |
| FR-08 | Show matched skills, missing skills and reasons for each match | README.md | [§10](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| FR-09 | Give each match an apply recommendation and a suggested time | Inferred from code | [§10](../architecture/10-quality-requirements.md), [§11](../architecture/11-risks-and-technical-debt.md) R-10 | `resume_job_portal/backend/src/services/matching/scoring.service.js` | None (no automated test) | Implemented |
| FR-10 | Show ranked matches with a direct apply link | README.md | [§5](../architecture/05-building-block-view.md), [§3](../architecture/03-context-and-scope.md) | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx`, `resume_job_portal/frontend/src/App.jsx` | None (no automated test) | Implemented |
| FR-11 | Filter and sort matches on the results page | Inferred from code | [§5](../architecture/05-building-block-view.md) | `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| FR-12 | Fetch jobs from real job sources | README.md | [§3](../architecture/03-context-and-scope.md), [§11](../architecture/11-risks-and-technical-debt.md) R-06 | `resume_job_portal/backend/src/services/job/fetcher.service.js` (returns sample data only) | None (no automated test) | Not implemented |
| FR-13 | Refresh jobs and re-rank the latest resume on a timer | Inferred from code | [§6](../architecture/06-runtime-view.md), [§5](../architecture/05-building-block-view.md) | `resume_job_portal/worker/src/schedulers/cron.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js` | None (no automated test) | Implemented |
| FR-14 | Recompute matches for one resume on request | Inferred from code | [§6](../architecture/06-runtime-view.md) | `resume_job_portal/backend/src/controllers/match.controller.js`, `resume_job_portal/backend/src/routes/match.routes.js` | None (no automated test) | Implemented |
| FR-15 | Show the parsed profile after an upload | Inferred from code | [§5](../architecture/05-building-block-view.md) | `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/frontend/src/pages/UploadResume.jsx` | None (no automated test) | Implemented |
| FR-16 | Report that the API is running | Inferred from code | [§5](../architecture/05-building-block-view.md) | `resume_job_portal/backend/src/app.js` | None (no automated test) | Implemented |
| NFR-01 | Limit uploads to 5 MB and to PDF or DOCX types | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) QS-03 | `resume_job_portal/backend/src/routes/resume.routes.js` | None (no automated test) | Implemented |
| NFR-02 | Explain every match score with reasons | Inferred from code | [§10](../architecture/10-quality-requirements.md) QS-01, [ADR-0005](../adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| NFR-03 | Store each job once, even if it is ingested again | Inferred from code | [§10](../architecture/10-quality-requirements.md) QS-04 | `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js` | None (no automated test) | Implemented |
| NFR-04 | Read configuration from environment variables | Inferred from code | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `resume_job_portal/backend/src/config/db.js`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/schedulers/cron.js` | None (no automated test) | Implemented |
| NFR-05 | Stop at start-up when the database cannot be reached | Inferred from code | [§10](../architecture/10-quality-requirements.md) QS-05 | `resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/index.js` | None (no automated test) | Implemented |

## Coverage summary

- Functional requirements: 16 (FR-01 to FR-16).
- Non-functional requirements: 5 (NFR-01 to NFR-05).
- Total: 21.
- With automated tests: 0 of 21. The repo has no test files.
- Implemented: 19. Partial: 1 (FR-05). Not implemented: 1 (FR-12).

## Gaps

### Requirements without automated tests

All 21 rows. No test files, test script or test framework exist in the repo.

### Documented features missing from the code

- FR-12: real job sources. The README says the app matches users with "latest relevant jobs".
  The fetcher returns a fixed sample list for every source name.

### Partly implemented

- FR-05: the ingest endpoint works, but only with sample data from the fetcher.

### Not in any source, but missing in the code

- User accounts and access control. The `User` model file is empty, and no route checks identity.
  No requirement row exists because no source describes it. Add one when the scope is decided.
