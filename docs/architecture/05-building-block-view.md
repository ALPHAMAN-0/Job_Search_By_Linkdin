# 5. Building block view

## Level 1: white box overview

```mermaid
flowchart TD
    FE["Frontend: React and Vite single-page app"]
    BE["Backend: Express API"]
    WK["Worker: Node timer process"]
    SH["Shared: placeholder files only"]
    DB["MongoDB 7"]
    FE -->|"HTTP calls under the base URL"| BE
    BE -->|"Mongoose"| DB
    WK -->|"Mongoose"| DB
    WK -->|"imports models, services and config"| BE
    SH -.->|"no imports found"| BE
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Frontend | Upload form, ranked job list, filters and sort | `resume_job_portal/frontend/` |
| Backend | REST API, resume parsing, job storage, matching | `resume_job_portal/backend/` |
| Worker | Periodic job fetch and re-ranking of the latest resume | `resume_job_portal/worker/` |
| Shared | Intended for constants and helpers. Both files are empty | `resume_job_portal/shared/` |
| MongoDB | Stores resumes, jobs and matches | `resume_job_portal/docker-compose.yml` |

## Level 2: backend

```mermaid
flowchart TD
    APP["app.js: Express app and route mounts"]
    RR["resume routes"]
    JR["job routes"]
    MR["match routes"]
    RC["resume controller"]
    JC["job controller"]
    MC["match controller"]
    EX["extractor service"]
    PS["parser service"]
    FS["fetcher service"]
    NS["normalizer service"]
    EN["matching engine service"]
    SC["scoring service"]
    MD["models: Resume, Job, Match"]
    CF["config: db"]
    APP --> RR
    APP --> JR
    APP --> MR
    RR --> RC
    JR --> JC
    MR --> MC
    RC --> EX
    RC --> PS
    RC --> EN
    JC --> FS
    JC --> NS
    MC --> EN
    EN --> SC
    RC --> MD
    JC --> MD
    MC --> MD
    CF --> MD
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App | Builds the Express app, CORS, JSON body parsing, static uploads route, health route | `resume_job_portal/backend/src/app.js` |
| Server | Loads the environment file, connects to MongoDB, starts listening on `PORT` | `resume_job_portal/backend/src/server.js` |
| Resume routes | Accept the upload (`POST /api/resume/upload`) | `resume_job_portal/backend/src/routes/resume.routes.js` |
| Resume controller | Stores the resume, runs matching, returns the result | `resume_job_portal/backend/src/controllers/resume.controller.js` |
| Job routes | List jobs and ingest jobs | `resume_job_portal/backend/src/routes/job.routes.js` |
| Job controller | Lists stored jobs, ingests and upserts jobs | `resume_job_portal/backend/src/controllers/job.controller.js` |
| Match routes | List matches and recompute matches | `resume_job_portal/backend/src/routes/match.routes.js` |
| Match controller | Lists matches, recomputes matches for one resume | `resume_job_portal/backend/src/controllers/match.controller.js` |
| Extractor service | Reads PDF with pdf-parse, DOCX with mammoth | `resume_job_portal/backend/src/services/resume/extractor.service.js` |
| Parser service | Builds target title, skills, experience and keywords | `resume_job_portal/backend/src/services/resume/parser.service.js` |
| Fetcher service | Returns the sample job list for any source name | `resume_job_portal/backend/src/services/job/fetcher.service.js` |
| Normalizer service | Cleans job fields and sets the dedupe key | `resume_job_portal/backend/src/services/job/normalizer.service.js` |
| Matching engine | Scores every job for one resume and sorts the result | `resume_job_portal/backend/src/services/matching/engine.service.js` |
| Scoring service | Computes score, skills, reasons and recommendation for one job | `resume_job_portal/backend/src/services/matching/scoring.service.js` |
| Models | Mongoose schemas for Resume, Job and Match | `resume_job_portal/backend/src/models/Resume.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js` |
| DB config | Connects Mongoose to the `MONGODB_URI` variable | `resume_job_portal/backend/src/config/db.js` |

The file `resume_job_portal/backend/src/models/User.js` and the file `resume_job_portal/backend/src/config/env.js` are empty and not used.

## Level 2: worker

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Loads the backend environment file, connects to MongoDB, starts the scheduler | `resume_job_portal/worker/src/index.js` |
| Scheduler | Runs the pipeline once at start, then every `WORKER_INTERVAL_MINUTES` | `resume_job_portal/worker/src/schedulers/cron.js` |
| Queue | Runs tasks through a small in-memory list (no real concurrency limit) | `resume_job_portal/worker/src/queue.js` |
| Fetch job | Calls the fetcher and upserts jobs by dedupe key | `resume_job_portal/worker/src/jobs/fetchJobs.job.js` |
| Rematch job | Re-ranks the most recently uploaded resume | `resume_job_portal/worker/src/jobs/rematchJobs.job.js` |

## Level 2: frontend

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Mounts the React app | `resume_job_portal/frontend/src/main.jsx` |
| App | Holds all state, loads jobs on start, applies filters and sort | `resume_job_portal/frontend/src/App.jsx` |
| Upload page | File picker and upload button | `resume_job_portal/frontend/src/pages/UploadResume.jsx` |
| Matches page | Filters, sort control and job cards | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` |
| HTTP client | Axios instance with the base URL from `VITE_API_BASE_URL` | `resume_job_portal/frontend/src/api/http.js` |
| Styles | One stylesheet | `resume_job_portal/frontend/src/styles/app.css` |
