# 6. Runtime view

Three scenarios cover the main flows. Each is read from the code paths named in the diagram.

## Scenario 1: resume upload and first match

Source: `resume_job_portal/backend/src/controllers/resume.controller.js`.

```mermaid
sequenceDiagram
    participant U as "Job seeker"
    participant FE as "Frontend UploadResume"
    participant API as "Backend resume routes"
    participant EX as "Extractor service"
    participant PS as "Parser service"
    participant EN as "Matching engine"
    participant DB as "MongoDB"
    U->>FE: Choose a PDF or DOCX file and click upload
    FE->>API: POST resume/upload with multipart field resume
    API->>API: Check type and 5 MB limit, save file under uploads
    API->>EX: Extract text
    EX-->>API: Plain text
    API->>PS: Build profile from text and file name
    PS-->>API: Target title, skills, experience, keywords
    API->>DB: Create Resume document
    API->>DB: Find all Job documents
    API->>EN: Score each job against the profile
    EN-->>API: Sorted matches
    API->>DB: Insert Match documents
    API->>DB: Find matches with their jobs
    API-->>FE: 201 with resume, profile and matches
    FE-->>U: Show parsed profile and ranked jobs
```

Errors: a missing file returns 400. Any other failure returns 500 with a message and the error text.
A file type or size error from multer is returned by the default error path (inferred).

## Scenario 2: background refresh by the worker

Source: `resume_job_portal/worker/src/schedulers/cron.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js`.

```mermaid
sequenceDiagram
    participant W as "Worker start"
    participant S as "Scheduler"
    participant Q as "Queue"
    participant F as "Fetch job"
    participant FS as "Fetcher service"
    participant N as "Normalizer"
    participant DB as "MongoDB"
    participant R as "Rematch job"
    W->>S: startScheduler
    S->>Q: enqueue pipeline run
    Q->>F: fetchJobsJob with JOB_SOURCE or sample
    F->>FS: Get raw jobs
    FS-->>F: Fixed sample list
    F->>N: Normalize each job
    N-->>F: Job with dedupe key
    F->>DB: Upsert each job by dedupe key
    Q->>R: rematchJobsJob
    R->>DB: Find latest resume by uploadedAt
    R->>DB: Find all jobs
    R->>R: Score jobs, delete old matches, insert new ones
    Note over S,R: Same pipeline runs again every WORKER_INTERVAL_MINUTES, default 45
```

If the resume is missing, the rematch step returns with no change.

## Scenario 3: recompute matches on request

Source: `resume_job_portal/backend/src/controllers/match.controller.js`.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant API as "Backend match routes"
    participant DB as "MongoDB"
    participant EN as "Matching engine"
    C->>API: POST matches/recompute with optional resumeId
    API->>DB: Find resume by id, or the latest by uploadedAt
    alt No resume found
        API-->>C: 404 Resume not found
    else Resume found
        API->>DB: Find all jobs
        API->>EN: Score each job
        EN-->>API: Sorted matches
        API->>DB: Delete existing matches for the resume
        API->>DB: Insert new matches
        API->>DB: Find matches with their jobs
        API-->>C: 200 with refreshed matches
    end
```

Note: the route is POST under the matches API path (`resume_job_portal/backend/src/routes/match.routes.js`).
