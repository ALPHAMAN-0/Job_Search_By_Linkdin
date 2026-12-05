# 7. Deployment view

## What is containerised

Only MongoDB runs in Docker. The compose file defines one service, `mongodb`, using the `mongo:7` image
with port 27017 published and a named volume for data (`resume_job_portal/docker-compose.yml`).
The compose file sets the root user, root password and initial database name inline.
Their values are not copied here. Treat them as development values that must not be reused in production.

There is no Dockerfile, no CI workflow and no hosting configuration in the repository (observed).

## How the apps run

Run these from `resume_job_portal/` (`resume_job_portal/package.json`):

| Command | What it runs | Port |
|---------|--------------|------|
| `npm run backend` | Runs nodemon on server.js in the backend app (dev). The backend start script runs node on server.js | `PORT`, default 5000 |
| `npm run frontend` | Runs the Vite dev server in the frontend app. `build` and `preview` scripts are also defined | Vite default |
| `npm run worker` | Runs node on index.js in the worker app | No port |

```mermaid
flowchart LR
    DC["Docker compose: MongoDB 7 on port 27017"]
    BE["Backend: npm run backend on PORT"]
    WK["Worker: npm run worker"]
    FE["Frontend: npm run frontend"]
    DC -->|"MONGODB_URI"| BE
    DC -->|"same database via backend env file"| WK
    FE -->|"VITE_API_BASE_URL"| BE
```

## Environment variables (names only)

| Variable | Read by | Purpose | Default in code |
|----------|---------|---------|-----------------|
| `MONGODB_URI` | `resume_job_portal/backend/src/config/db.js` | MongoDB connection string | None. Startup fails without it |
| `PORT` | `resume_job_portal/backend/src/server.js` | HTTP port | 5000 |
| `CORS_ORIGIN` | `resume_job_portal/backend/src/app.js` | Allowed browser origin | Not set in code (inferred: any origin when unset) |
| `VITE_API_BASE_URL` | `resume_job_portal/frontend/src/api/http.js` | Base URL of the API for the front end | None |
| `WORKER_INTERVAL_MINUTES` | `resume_job_portal/worker/src/schedulers/cron.js` | Minutes between pipeline runs | 45 |
| `JOB_SOURCE` | `resume_job_portal/worker/src/schedulers/cron.js` | Job source name for the fetch step | `sample` |

The worker loads its environment from the backend's environment file
(`resume_job_portal/worker/src/index.js`). That file is not in the repository. Its name is a
dot-env file inside the backend app folder (observed in the code, file absent).

`resume_job_portal/.env.example` exists but is empty, so the list above is the only source of
variable names. The `.gitignore` files do not exclude dot-env files (see
[§11](11-risks-and-technical-debt.md)).

## Hosting

Not applicable: no hosting target is defined in the repository.
