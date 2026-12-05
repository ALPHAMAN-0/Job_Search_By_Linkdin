# 5. Building block view

## Level 1: whitebox of the whole system

The system has four building blocks: the frontend, the backend API, the worker and MongoDB. The upload folder is a plain folder on disk that the backend writes to. The `shared/` folder is a placeholder with no code.

The C4 view of this level is [C4 Level 2: Container](../03-c4-model/02-container.md).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Frontend | Upload form, parsed profile, ranked job list, filters and sort | `resume_job_portal/frontend/` |
| Backend API | REST API, resume parsing, job storage, matching | `resume_job_portal/backend/` |
| Worker | Periodic job fetch and re-ranking of the latest resume | `resume_job_portal/worker/` |
| Upload folder | Stores each uploaded resume file under a generated name | `resume_job_portal/backend/uploads/` |
| MongoDB | Stores resumes, jobs and matches | `resume_job_portal/docker-compose.yml` (the database runs in Docker) |
| Shared | Intended for constants and helpers. Both files are empty | `resume_job_portal/shared/` |

## Level 2: backend API

The C4 view is [C4 Level 3: Backend API](../03-c4-model/03-component.md#backend-api).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| App | Builds the Express app: CORS, JSON body parsing, the `/uploads` static route, the health route and the three API routers | `resume_job_portal/backend/src/app.js` |
| Server | Loads the environment file, connects to MongoDB, listens on `PORT` | `resume_job_portal/backend/src/server.js` |
| Resume routes | Accept the upload at `POST /api/resume/upload`, with the type and size checks | `resume_job_portal/backend/src/routes/resume.routes.js` |
| Resume controller | Stores the resume, runs matching and returns the result | `resume_job_portal/backend/src/controllers/resume.controller.js` |
| Job routes | List jobs and ingest jobs | `resume_job_portal/backend/src/routes/job.routes.js` |
| Job controller | Lists stored jobs, and upserts ingested jobs by dedupe key | `resume_job_portal/backend/src/controllers/job.controller.js` |
| Match routes | List matches and recompute matches | `resume_job_portal/backend/src/routes/match.routes.js` |
| Match controller | Lists matches, and recomputes matches for one resume | `resume_job_portal/backend/src/controllers/match.controller.js` |
| Extractor service | Reads PDF text with pdf-parse and DOCX text with mammoth | `resume_job_portal/backend/src/services/resume/extractor.service.js` |
| Parser service | Builds the target title, skills, experience and keywords | `resume_job_portal/backend/src/services/resume/parser.service.js` |
| Fetcher service | Returns the sample job list for any source name | `resume_job_portal/backend/src/services/job/fetcher.service.js` |
| Normalizer service | Trims fields, applies defaults and sets the dedupe key | `resume_job_portal/backend/src/services/job/normalizer.service.js` |
| Matching engine | Scores every job for one resume and sorts the result | `resume_job_portal/backend/src/services/matching/engine.service.js` |
| Scoring service | Computes score, skills, reasons and recommendation for one job | `resume_job_portal/backend/src/services/matching/scoring.service.js` |
| Models | Mongoose schemas for Resume, Job and Match | `resume_job_portal/backend/src/models/Resume.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js` |
| DB config | Connects Mongoose to the database named in `MONGODB_URI` | `resume_job_portal/backend/src/config/db.js` |

The files `resume_job_portal/backend/src/models/User.js` and `resume_job_portal/backend/src/config/env.js` are empty and not used.

### Important interfaces

| Method and path | Purpose | Source |
|-----------------|---------|--------|
| `GET /api/health` | Reports that the API is running | `app.js` |
| `POST /api/resume/upload` | Accepts a PDF or DOCX file in the `resume` field and returns the resume, profile and matches (201) | `resume.routes.js` |
| `GET /api/jobs` | Lists stored jobs, newest first | `job.routes.js` |
| `POST /api/jobs/ingest` | Ingests the fetcher's jobs and upserts them (201). Reads `source` from the body or query, default `sample` | `job.routes.js` |
| `GET /api/matches` | Lists matches, optionally filtered by `resumeId` | `match.routes.js` |
| `POST /api/matches/recompute` | Recomputes matches for the `resumeId` given, or for the latest resume (404 if none) | `match.routes.js` |
| `GET /uploads/...` | Serves the upload folder as static files | `app.js` |

## Level 2: worker

The C4 view is [C4 Level 3: Worker](../03-c4-model/03-component.md#worker).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry | Loads the backend's environment file, connects to MongoDB, starts the scheduler | `resume_job_portal/worker/src/index.js` |
| Scheduler | Runs the pipeline once at start, then every `WORKER_INTERVAL_MINUTES` | `resume_job_portal/worker/src/schedulers/cron.js` |
| Queue | Runs tasks through a small in-memory list, with no concurrency limit | `resume_job_portal/worker/src/queue.js` |
| Fetch job | Calls the fetcher and upserts jobs by dedupe key | `resume_job_portal/worker/src/jobs/fetchJobs.job.js` |
| Rematch job | Re-ranks the most recently uploaded resume | `resume_job_portal/worker/src/jobs/rematchJobs.job.js` |

## Level 2: frontend

The C4 view is [C4 Level 3: Frontend](../03-c4-model/03-component.md#frontend).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry | Mounts the React app | `resume_job_portal/frontend/src/main.jsx` |
| App | Holds all state, loads jobs on start, applies filters and sort | `resume_job_portal/frontend/src/App.jsx` |
| Upload page | File picker and upload button | `resume_job_portal/frontend/src/pages/UploadResume.jsx` |
| Matches page | Filters, sort control and job cards | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` |
| HTTP client | Axios instance with the base URL from `VITE_API_BASE_URL` | `resume_job_portal/frontend/src/api/http.js` |
| Styles | One stylesheet | `resume_job_portal/frontend/src/styles/app.css` |

**Evidence:** the source paths in each table.
