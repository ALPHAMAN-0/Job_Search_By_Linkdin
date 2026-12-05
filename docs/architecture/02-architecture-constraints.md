# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| JavaScript for every app in the repo | The package manifests under `resume_job_portal/` |
| Node.js backend with Express 5 | `resume_job_portal/backend/package.json` |
| React 19 front end built with Vite 7 | `resume_job_portal/frontend/package.json` |
| MongoDB 7 as the database, through Mongoose 9 | `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/package.json` |
| PDF and DOCX parsing libraries | `pdf-parse` and `mammoth` in `resume_job_portal/backend/package.json` |
| Upload limit of 5 MB, PDF and DOCX types only | `resume_job_portal/backend/src/routes/resume.routes.js` |
| No Node version is pinned | No engines field in any package manifest (inferred: no pin exists) |

## Organisational constraints

- One repository, one app folder (`resume_job_portal/`) (observed).
- The worker has no database config of its own. It reuses the backend's config and reads
  the backend's environment file (`resume_job_portal/worker/src/index.js`).
- No CI workflow, Dockerfile or hosting config is present (observed).

## Conventions

- Backend route files are named after the resource with a routes suffix. Controllers use a controller suffix
  (observed in `resume_job_portal/backend/src/routes/` and `resume_job_portal/backend/src/controllers/`).
- Backend service files are named after the topic with a service suffix (observed).
- Worker job files are named after the job with a job suffix (observed in `resume_job_portal/worker/src/jobs/`).
- Front-end state lives in the App component. No state library is used (observed in `resume_job_portal/frontend/src/App.jsx`).

## Conventions that are not yet followed

- Some files are empty placeholders: `resume_job_portal/backend/src/config/env.js`,
  `resume_job_portal/backend/src/models/User.js`, `resume_job_portal/shared/constants/index.js`,
  `resume_job_portal/shared/utils/helpers.js` and `resume_job_portal/.env.example`.
