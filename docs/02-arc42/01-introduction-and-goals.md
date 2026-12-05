# 1. Introduction and goals

The portal helps a job seeker find relevant jobs from a resume. The job seeker uploads a PDF or DOCX file, the portal reads it and ranks the stored jobs by fit. The root `README.md` states the purpose as "Resume-based job search portal built with MERN that parses PDF/DOCX resumes, matches users with latest relevant jobs, and shows ranked results with direct apply links."

## Requirements overview

The key features that the code implements today:

- Resume upload for PDF and DOCX files up to 5 MB ([FR-01](../05-rtm/README.md), [NFR-01](../05-rtm/README.md)).
- Text extraction and a simple profile: target title, skills, experience lines and keywords ([FR-02](../05-rtm/README.md), [FR-03](../05-rtm/README.md)).
- Rule-based match scores from 0 to 100, with matched skills, missing skills, reasons and an apply recommendation ([FR-07](../05-rtm/README.md), [FR-08](../05-rtm/README.md), [FR-09](../05-rtm/README.md)).
- A React page with filters (location, salary, date posted, remote, minimum score) and sorting ([FR-11](../05-rtm/README.md)).
- Job ingestion through an API endpoint. Today the only job data is a fixed sample set ([FR-05](../05-rtm/README.md)).
- A background worker that refreshes jobs and re-ranks the latest resume on a timer ([FR-13](../05-rtm/README.md)).

The full list, with status and tests, is in the [requirements traceability matrix](../05-rtm/README.md).

## Quality goals

The code does not state quality goals. The goals below are inferred from the features, the README and the code.

| Priority | Quality goal | Motivation |
|----------|--------------|------------|
| 1 | Usability: explainable matches | Every score comes with matched skills, missing skills and reasons (inferred). NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Security: safe handling of uploaded resumes | Uploads are limited by type and size (NFR-01). The rest is weak today: no authentication, and resumes are public (inferred). See [§11](11-risks-and-technical-debt.md) |
| 3 | Functional suitability: freshness-aware ranking | Newer postings score higher (FR-07). Freshness is a separate weight (inferred) |
| 4 | Maintainability: easy local run | One compose file for the database, and npm scripts for each app (NFR-04, inferred) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Job seeker | Uploads a resume and sees ranked jobs with apply links |
| Maintainer | Keeps the app running and extends it |
| Developer running the stack locally | Starts the database, API, worker and frontend |

No other stakeholders are named in the repository.

**Evidence:** `README.md`, `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/worker/src/schedulers/cron.js`
