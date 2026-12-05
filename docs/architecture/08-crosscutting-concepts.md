# 8. Crosscutting concepts

## Authentication and authorisation

Not implemented. No route checks who is calling. The `User` model file is empty
(`resume_job_portal/backend/src/models/User.js`). Anyone who can reach the API can upload a
resume, ingest jobs, and recompute matches.

## Input validation

- Upload: multer checks the client-sent MIME type against PDF, DOCX and `application/msword`,
  and caps the file at 5 MB (`resume_job_portal/backend/src/routes/resume.routes.js`).
  The check uses the client's MIME type, not the file content (observed).
- Job ingest: `normalizeJob` trims strings and applies defaults. It does not reject bad input
  (`resume_job_portal/backend/src/services/job/normalizer.service.js`).
- Match recompute: an unknown `resumeId` returns 404. A malformed id is not checked (observed).

## Error handling

- Controllers catch errors and return JSON with a `message` and the `error` text, with status 500
  (for example `resume_job_portal/backend/src/controllers/resume.controller.js`).
  This exposes internal error text to callers.
- Startup: a failed database connection logs the message and exits with code 1
  (`resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/index.js`).
- Worker runs: a failed run is logged and the next timer run still starts
  (`resume_job_portal/worker/src/schedulers/cron.js`).

## Logging

`console.log` and `console.error` only. No logging library is used (observed). Logs show start-up
messages and errors. There are no request logs.

## Persistence

- Mongoose models define the schema. Models are in `resume_job_portal/backend/src/models/`.
- `Job` has a unique index on `dedupeKey`, so the same job is stored once.
- `Match` has a unique index on the pair of resume and job, so one resume has at most one match per job.
- Uploaded files are kept on disk in the backend uploads folder (`resume_job_portal/backend/uploads/`) and served at the URL path /uploads
  (`resume_job_portal/backend/src/app.js`).
- The resume response includes the stored file path and the full extracted text (observed in the
  Resume schema and in the upload controller). This is a privacy concern; see [§11](11-risks-and-technical-debt.md).

## Configuration

Settings come from environment variables only. See the table in [§7](07-deployment-view.md).

## Internationalisation

Not applicable: the interface strings are in English only, and no translation files exist.

## Matching rules

The scoring rules are fixed in code. Details are in [ADR-0005](../adr/0005-rule-based-matching.md)
and in the glossary [§12](12-glossary.md).

## Security notes

- CORS origin comes from `CORS_ORIGIN`. Behaviour when unset is inferred (see [§7](07-deployment-view.md)).
- No rate limiting, no HTTPS handling and no security headers are set in the code (observed).
