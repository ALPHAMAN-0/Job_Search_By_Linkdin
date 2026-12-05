# 1. Introduction and goals

## Purpose

The portal helps a job seeker find relevant jobs from a resume. The user uploads a PDF or DOCX
file. The portal reads it and ranks jobs by fit. The root `README.md` states the purpose as:
"Resume-based job search portal built with MERN that parses PDF/DOCX resumes, matches users with
latest relevant jobs, and shows ranked results with direct apply links."

## Key features (as implemented)

- Resume upload for PDF and DOCX files up to 5 MB (`resume_job_portal/backend/src/routes/resume.routes.js`).
- Text extraction and a simple profile: target title, skills, experience lines and keywords
  (`resume_job_portal/backend/src/services/resume/parser.service.js`).
- Job ingestion through an API endpoint. The only job data today is a fixed sample set
  (`resume_job_portal/backend/src/services/job/fetcher.service.js`).
- Rule-based match scoring from 0 to 100, with matched skills, missing skills, reasons and an
  apply recommendation (`resume_job_portal/backend/src/services/matching/scoring.service.js`).
- A React page with filters (location, salary, date posted, remote, minimum score) and sorting
  (`resume_job_portal/frontend/src/pages/MatchedJobs.jsx`).
- A background worker that refreshes jobs and re-ranks the latest resume on a timer
  (`resume_job_portal/worker/src/schedulers/cron.js`).

## Top quality goals (inferred from the code)

The code does not state quality goals. These are inferred from the features and comments.

1. **Explainable matches** (inferred). Every score comes with reasons and skill lists.
2. **Freshness-aware ranking** (inferred). Newer postings score higher.
3. **Easy local run** (inferred). One compose file for the database and npm scripts for each app.
4. **Safe handling of uploaded resumes** (inferred). Currently weak. See [11](11-risks-and-technical-debt.md).

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Job seekers | Upload a resume and see ranked jobs with apply links |
| Repository maintainers | Keep the app running and extend it |
| Developers running the stack locally | Start the database, API, worker and front end |

No other stakeholders are named in the repository.

## Requirements

The full list is in [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
