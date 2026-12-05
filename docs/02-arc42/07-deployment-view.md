# 7. Deployment view

The repository defines only a local setup. The C4 view is [C4 deployment: local development](../03-c4-model/05-deployment.md). Production hosting is not defined: there is no Dockerfile, no CI workflow and no hosting configuration in the repository.

## Infrastructure

Only MongoDB runs in Docker. The compose file defines one service, `mongodb`, from the `mongo:7` image, with port 27017 published and a named volume for the data (`resume_job_portal/docker-compose.yml`). The compose file sets the root user, root password and initial database name inline. Their values are not copied here. Treat them as development values that must not be reused in production (risk R-04 in [§11](11-risks-and-technical-debt.md)).

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local development | The three apps run with npm scripts on the developer machine. MongoDB runs in Docker Compose |
| Preview and production | Not defined in the repository |

## Build and run

Run these from `resume_job_portal/` (`resume_job_portal/package.json`):

| Command | What it runs | Port |
|---------|--------------|------|
| `npm run backend` | nodemon on `src/server.js` in the backend app (development). The `start` script runs `node src/server.js` | `PORT`, default 5000 |
| `npm run frontend` | The Vite dev server in the frontend app. The `build` and `preview` scripts are also defined | Vite default |
| `npm run worker` | `node src/index.js` in the worker app | No port |

Start MongoDB first with `docker compose up` in `resume_job_portal/`, then set the variables listed below. The worker reads its environment from the backend's environment file, which is not in the repository. The [deployment diagram](../03-c4-model/05-deployment.md) shows how the parts connect.

## Configuration

Names only. Values are never written in the docs.

| Environment variable | Read by | Purpose | Required |
|----------------------|---------|---------|----------|
| `MONGODB_URI` | `resume_job_portal/backend/src/config/db.js` | MongoDB connection string | Yes. Startup fails without it |
| `PORT` | `resume_job_portal/backend/src/server.js` | HTTP port | No. Default 5000 |
| `CORS_ORIGIN` | `resume_job_portal/backend/src/app.js` | Allowed browser origin | No. Unset allows any origin (inferred from the cors package default) |
| `VITE_API_BASE_URL` | `resume_job_portal/frontend/src/api/http.js` | Base URL of the API | Yes, for the frontend to reach the API |
| `WORKER_INTERVAL_MINUTES` | `resume_job_portal/worker/src/schedulers/cron.js` | Minutes between pipeline runs | No. Default 45 |
| `JOB_SOURCE` | `resume_job_portal/worker/src/schedulers/cron.js` | Job source name for the fetch step | No. Default `sample` |

`resume_job_portal/.env.example` exists but is empty, so this table is the only list of variable names. Neither `.gitignore` file excludes dot-env files (risk R-05).

## Hosting

Not applicable: no hosting target is defined in the repository.

**Evidence:** `resume_job_portal/package.json`, `resume_job_portal/backend/package.json`, `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/backend/src/config/db.js`, `resume_job_portal/backend/src/app.js`, `resume_job_portal/frontend/src/api/http.js`, `resume_job_portal/worker/src/schedulers/cron.js`
