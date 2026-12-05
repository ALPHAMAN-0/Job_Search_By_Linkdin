# Requirements traceability matrix

Traced on 2026-12-06 against the code at commit `5a07fac`; the application code is the same as at `8b37aee`. The requirements come from the root `README.md` (the purpose statement) and from behaviour that the code clearly implements ("Inferred from code"). The repository has no requirements document and no issue export, and its `resume_job_portal/docs/` files are empty.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Accept a PDF or DOCX resume upload through the API | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md), [C4 L3](../03-c4-model/03-component.md#backend-api) | `resume_job_portal/backend/src/routes/resume.routes.js`, `resume_job_portal/backend/src/controllers/resume.controller.js` | None (no automated test) | Implemented |
| FR-02 | Extract the text of an uploaded resume | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-javascript-express-react-stack.md) | `resume_job_portal/backend/src/services/resume/extractor.service.js` | None (no automated test) | Implemented |
| FR-03 | Build a profile from the resume: target title, skills, experience and keywords | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/resume/parser.service.js` | None (no automated test) | Implemented |
| FR-04 | Store each resume and its parsed profile | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md) | `resume_job_portal/backend/src/models/Resume.js`, `resume_job_portal/backend/src/controllers/resume.controller.js` | None (no automated test) | Implemented |
| FR-05 | Ingest a list of jobs through the API, with duplicates merged | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#persistence) | `resume_job_portal/backend/src/controllers/job.controller.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js` | None (no automated test) | Partial |
| FR-06 | List stored jobs through the API | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `resume_job_portal/backend/src/controllers/job.controller.js`, `resume_job_portal/backend/src/routes/job.routes.js` | None (no automated test) | Implemented |
| FR-07 | Score each job against a resume from 0 to 100 | Inferred from code | [§4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/backend/src/services/matching/engine.service.js` | None (no automated test) | Implemented |
| FR-08 | Show matched skills, missing skills and reasons for each match | `README.md` | [§10](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| FR-09 | Give each match an apply recommendation and a suggested time | Inferred from code | [§10](../02-arc42/10-quality-requirements.md), [§11](../02-arc42/11-risks-and-technical-debt.md) R-10 | `resume_job_portal/backend/src/services/matching/scoring.service.js` | None (no automated test) | Implemented |
| FR-10 | Show ranked matches with a direct apply link | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§3](../02-arc42/03-context-and-scope.md) | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx`, `resume_job_portal/frontend/src/App.jsx` | None (no automated test) | Implemented |
| FR-11 | Filter and sort matches on the results page | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| FR-12 | Fetch jobs from real job sources | `README.md` | [§3](../02-arc42/03-context-and-scope.md), [§11](../02-arc42/11-risks-and-technical-debt.md) R-06 | `resume_job_portal/backend/src/services/job/fetcher.service.js` (returns sample data only) | None (no automated test) | Not implemented |
| FR-13 | Refresh jobs and re-rank the latest resume on a timer | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-timer-driven-worker-without-broker.md) | `resume_job_portal/worker/src/schedulers/cron.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js` | None (no automated test) | Implemented |
| FR-14 | Recompute matches for one resume on request | Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `resume_job_portal/backend/src/controllers/match.controller.js`, `resume_job_portal/backend/src/routes/match.routes.js` | None (no automated test) | Implemented |
| FR-15 | Show the parsed profile after an upload | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/frontend/src/pages/UploadResume.jsx` | None (no automated test) | Implemented |
| FR-16 | Report that the API is running | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `resume_job_portal/backend/src/app.js` | None (no automated test) | Implemented |
| FR-17 | Open each apply link in a new tab, so the job seeker applies on the employer's page | Inferred from code | [§3](../02-arc42/03-context-and-scope.md), [C4 L1](../03-c4-model/01-system-context.md) | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Limit uploads to 5 MB and to PDF or DOCX types | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) QS-03 | `resume_job_portal/backend/src/routes/resume.routes.js` | None (no automated test) | Implemented |
| NFR-02 | Explain every match score with reasons | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) QS-01, [ADR-0005](../04-adr/0005-rule-based-matching.md) | `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | None (no automated test) | Implemented |
| NFR-03 | Store each job once, even if it is ingested again | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) QS-04 | `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js` | None (no automated test) | Implemented |
| NFR-04 | Read configuration from environment variables | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#configuration) | `resume_job_portal/backend/src/config/db.js`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/schedulers/cron.js` | None (no automated test) | Implemented |
| NFR-05 | Stop at start-up when the database cannot be reached | Inferred from code | [§10](../02-arc42/10-quality-requirements.md) QS-05 | `resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/index.js` | None (no automated test) | Implemented |
| NFR-06 | Keep at most one match for each resume and job pair | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md) | `resume_job_portal/backend/src/models/Match.js` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 23 (17 FR, 6 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 21 / 1 / 1 / 0 / 0 |

## Gaps

- **No automated test:** all 23 rows. The repository has no test files, no test script and no test framework.
- **Stated but not implemented:** FR-12 (the README says the app matches users with "latest relevant jobs", but the fetcher returns a fixed sample list for every source name).
- **Partial:** FR-05 (the ingest endpoint works, but only with the sample data).
- **Implemented, with a limit:** FR-09 gives a suggested time of now plus two hours, not a best time (R-10). NFR-01 checks the client's MIME type, not the file content (R-12). FR-15 shows the target title, skills and keywords; the experience lines are stored but not shown.
- **Not in any source, and missing in the code:** user accounts and access control. The `User` model file is empty and no route checks identity. No requirement row exists because no source describes it. Add one when the scope is decided.
