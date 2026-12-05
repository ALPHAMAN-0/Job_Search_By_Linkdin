# C4 deployment view: local development

The repository defines only a local setup. There is no Dockerfile, no CI workflow and no hosting configuration, so production hosting is unknown. This diagram shows how the parts run on a developer machine with the npm scripts from the root of `resume_job_portal/`, and how MongoDB runs in Docker Compose.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: local, npm scripts]"]
        feI["<b>Frontend</b><br/>[Container: Vite dev server]<br/>npm run frontend"]
        beI["<b>Backend API</b><br/>[Container: Express, nodemon]<br/>npm run backend, on PORT"]
        wkI["<b>Worker</b><br/>[Container: Node.js process]<br/>npm run worker"]
    end
    subgraph dock ["Docker Compose [Deployment node: mongo:7 container]"]
        dbI[("<b>MongoDB</b><br/>[Container: MongoDB 7]<br/>Port 27017, named volume")]
    end

    feI -->|"Calls the API under VITE_API_BASE_URL<br/>[HTTP]"| beI
    beI -->|"Connects with MONGODB_URI<br/>[MongoDB wire protocol]"| dbI
    wkI -->|"Connects with MONGODB_URI from the backend env file<br/>[MongoDB wire protocol]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class feI,beI,wkI,dbI c4container
    style dev fill:none,stroke:#444444
    style dock fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | Node.js, npm | Runs the three apps with the root npm scripts |
| Docker Compose | Deployment node | Docker, `mongo:7` image | Runs MongoDB with port 27017 published and a named data volume |
| Frontend | Container | Vite dev server | Serves the React app. `build` and `preview` scripts also exist |
| Backend API | Container | Express 5, nodemon in development | Serves the API on `PORT` (default 5000) |
| Worker | Container | Node.js | Runs the pipeline on a timer, with no port |
| MongoDB | Container | MongoDB 7 | Stores all data |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Frontend | Backend API | Calls the API under the base URL in `VITE_API_BASE_URL` | HTTP |
| Backend API | MongoDB | Connects with `MONGODB_URI` | MongoDB wire protocol |
| Worker | MongoDB | Connects with `MONGODB_URI`, read from the backend's environment file | MongoDB wire protocol |

## Environment variables (names only)

Values are never written in these docs. Set them in the environment or in the backend's local environment file, which is not in the repository.

| Variable | Used by | Purpose | Required |
|----------|---------|---------|----------|
| `MONGODB_URI` | Backend API, Worker | MongoDB connection string | Yes. Startup fails without it |
| `PORT` | Backend API | HTTP port | No. Default 5000 |
| `CORS_ORIGIN` | Backend API | Allowed browser origin | No. Unset means any origin (inferred from the `cors` package default) |
| `VITE_API_BASE_URL` | Frontend | Base URL of the API | Yes for the frontend to work |
| `WORKER_INTERVAL_MINUTES` | Worker | Minutes between pipeline runs | No. Default 45 |
| `JOB_SOURCE` | Worker | Job source name for the fetch step | No. Default `sample` |

Build and run commands, from `resume_job_portal/`:

- `npm run backend`: starts the API with nodemon in development. `npm start` in `backend/` runs `node src/server.js`.
- `npm run frontend`: starts the Vite dev server.
- `npm run worker`: starts the worker with `node src/index.js`.

**Evidence:** `resume_job_portal/package.json`, `resume_job_portal/backend/package.json`, `resume_job_portal/worker/package.json`, `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/worker/src/index.js`, `resume_job_portal/worker/src/schedulers/cron.js`
