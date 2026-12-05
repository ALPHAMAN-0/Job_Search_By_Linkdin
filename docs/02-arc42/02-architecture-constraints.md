# 2. Architecture constraints

The constraints below are fixed by the package manifests, the compose file and the code. Versions come from the manifests.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| JavaScript for every app in the repository. No TypeScript files or configuration | `resume_job_portal/backend/package.json`, `resume_job_portal/worker/package.json`, `resume_job_portal/frontend/package.json` |
| Node.js backend with Express 5, cors, dotenv, multer 2, Mongoose 9 | `resume_job_portal/backend/package.json` |
| PDF and DOCX text extraction with `pdf-parse` and `mammoth` | `resume_job_portal/backend/package.json`, `resume_job_portal/backend/src/services/resume/extractor.service.js` |
| React 19 front end built with Vite 7, Axios for HTTP | `resume_job_portal/frontend/package.json` |
| MongoDB 7 as the only database, through Mongoose 9 | `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/src/config/db.js` |
| Upload limit of 5 MB and the PDF and DOCX MIME types only | `resume_job_portal/backend/src/routes/resume.routes.js` |
| No Node.js version is pinned: no `engines` field in any manifest | `resume_job_portal/package.json` and the three app manifests (observed) |
| Local development only: no Dockerfile, no CI workflow, no hosting configuration | Repository file list (observed) |

## Organisational constraints

- One repository with one app folder, `resume_job_portal/` (observed).
- The worker has no database configuration of its own. It reuses the backend's configuration and reads the backend's environment file (`resume_job_portal/worker/src/index.js`).
- Licence, deadlines and team structure are not stated in the repository. Not applicable: none stated in the repo.

## Conventions

- Backend route files are named after the resource with a `.routes.js` suffix. Controllers use `.controller.js`. Services use `.service.js` (observed in `resume_job_portal/backend/src/routes/`, `resume_job_portal/backend/src/controllers/` and `resume_job_portal/backend/src/services/`).
- Worker job files use `.job.js` (observed in `resume_job_portal/worker/src/jobs/`).
- The frontend keeps all state in the `App` component. No state library is used (observed in `resume_job_portal/frontend/src/App.jsx`). This is not recorded as an ADR; see [§4](04-solution-strategy.md).
- No lint or formatter configuration is in the repository, and no commit convention is written down (observed). Not applicable: no lint or formatter configured.

## Conventions that are not yet followed

Some files are empty placeholders, and the repository has no tests:

- `resume_job_portal/backend/src/config/env.js`, `resume_job_portal/backend/src/models/User.js`, `resume_job_portal/shared/constants/index.js`, `resume_job_portal/shared/utils/helpers.js` and `resume_job_portal/.env.example` are empty (0 bytes).
- The `shared/` folder was meant for code that both the backend and the worker use, but it holds no code. The worker imports from the backend instead ([ADR-0004](../04-adr/0004-worker-reuses-backend-code.md)).

**Evidence:** `resume_job_portal/backend/package.json`, `resume_job_portal/worker/package.json`, `resume_job_portal/frontend/package.json`, `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/src/routes/resume.routes.js`, `resume_job_portal/backend/src/config/db.js`
