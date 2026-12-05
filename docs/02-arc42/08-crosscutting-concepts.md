# 8. Crosscutting concepts

These concepts apply across the backend, the worker and the frontend. Each one says what the code does and where.

## Authentication and authorisation

Not implemented. No route checks who is calling. The `User` model file is empty (`resume_job_portal/backend/src/models/User.js`). Anyone who can reach the API can upload a resume, ingest jobs and recompute matches. This is risk R-01 in [§11](11-risks-and-technical-debt.md).

## Input validation

- Upload: multer checks the MIME type that the client sent against PDF, DOCX and `application/msword`. It also caps the file at 5 MB. The check uses the client's MIME type, not the file content (observed in `resume_job_portal/backend/src/routes/resume.routes.js`).
- Job ingest: `normalizeJob` trims strings and applies defaults. It does not reject bad input (`resume_job_portal/backend/src/services/job/normalizer.service.js`).
- Match recompute: an unknown `resumeId` returns 404. A malformed id is not checked (observed in `resume_job_portal/backend/src/controllers/match.controller.js`).
- Frontend: the file picker accepts `.pdf`, `.doc` and `.docx`, and the page says the limit is 5 MB (`resume_job_portal/frontend/src/pages/UploadResume.jsx`). The server enforces the limit.

## Error handling

- Controllers catch errors and return JSON with a `message` and the `error` text, with status 500 (for example `resume_job_portal/backend/src/controllers/resume.controller.js`). This exposes internal error text to callers (risk R-11).
- Errors from multer, such as a wrong type or a file over the limit, go to Express's default error handler (inferred from the middleware order).
- Startup: a failed database connection logs the message and exits with code 1 (`resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/index.js`).
- Worker runs: a failed run is logged, and the next timer run still starts (`resume_job_portal/worker/src/schedulers/cron.js`).

## Logging

`console.log` and `console.error` only. No logging library is used (observed). The logs show start-up messages and errors. There are no request logs.

## Persistence

- Mongoose models define the schemas in `resume_job_portal/backend/src/models/`.
- `Job` has a unique index on `dedupeKey`, so the same job is stored once.
- `Match` has a unique index on the pair of resume and job, so one resume has at most one match per job.
- Each rematch deletes the old matches for a resume and inserts new ones. There are no transactions around this step (observed).
- Uploaded files stay on disk in `resume_job_portal/backend/uploads/`. The folder is served at the URL path `/uploads` (`resume_job_portal/backend/src/app.js`).
- The resume response includes the stored file path and the full extracted text (observed in the Resume schema and the upload controller). This is risk R-02.

## Configuration

Settings come from environment variables only. See the table in [§7](07-deployment-view.md).

## Matching rules

The scoring rules are fixed in code. The weights are in [ADR-0005](../04-adr/0005-rule-based-matching.md), and the terms are in the [glossary](12-glossary.md).

## Internationalisation

Not applicable: the interface strings are in English only, and no translation files exist.

## Security notes

- CORS origin comes from `CORS_ORIGIN`. When it is unset, the cors package allows any origin (inferred).
- No rate limiting, no HTTPS handling and no security headers are set in the code (observed).
- The compose file sets database credentials inline (risk R-04).

**Evidence:** `resume_job_portal/backend/src/app.js`, `resume_job_portal/backend/src/routes/resume.routes.js`, `resume_job_portal/backend/src/controllers/resume.controller.js`, `resume_job_portal/backend/src/controllers/match.controller.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`, `resume_job_portal/backend/src/models/Resume.js`
