# 6. Runtime view

Three scenarios cover the main flows. Each one names the code it is read from. The participant names are the same as in the [C4 Level 3](../03-c4-model/03-component.md) diagrams.

## Scenario 1: resume upload and first match

The job seeker uploads a resume. The backend stores it, builds the profile, ranks all stored jobs and returns the matches in the same response.

Source: `resume_job_portal/backend/src/controllers/resume.controller.js`, `resume_job_portal/backend/src/routes/resume.routes.js`.

```mermaid
sequenceDiagram
    participant U as "Job seeker"
    participant FE as "Frontend"
    participant RR as "Resume Routes"
    participant EX as "Extractor Service"
    participant PS as "Parser Service"
    participant EN as "Matching Engine"
    participant DB as "MongoDB"
    U->>FE: Choose a PDF or DOCX file and click upload
    FE->>RR: POST /api/resume/upload with multipart field resume
    RR->>RR: Check the MIME type and the 5 MB limit, save the file to the upload folder
    RR->>EX: Extract text
    EX-->>RR: Plain text
    RR->>PS: Build the profile from the text and the file name
    PS-->>RR: Target title, skills, experience, keywords
    RR->>DB: Create the Resume document
    RR->>DB: Find all Job documents
    RR->>EN: Score each job against the profile
    EN-->>RR: Sorted matches
    RR->>DB: Insert the Match documents
    RR->>DB: Find the matches with their jobs
    RR-->>FE: 201 with the resume, profile and matches
    FE-->>U: Show the parsed profile and the ranked jobs
```

Points to note:

- A missing file returns 400 with `Resume file is required`. Any other controller failure returns 500 with `Upload failed` and the error text.
- A file type or size error is raised by multer before the controller runs. It is not returned as the controller's JSON message (inferred from the middleware order).
- The response includes the stored file path and the full extracted text (see [§8](08-crosscutting-concepts.md)).

## Scenario 2: background refresh by the worker

The worker runs the pipeline once when it starts, and then again every `WORKER_INTERVAL_MINUTES` (default 45). Each run fetches the jobs and re-ranks the latest resume.

Source: `resume_job_portal/worker/src/schedulers/cron.js`, `resume_job_portal/worker/src/queue.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js`.

```mermaid
sequenceDiagram
    participant W as "Worker Entry"
    participant S as "Scheduler"
    participant Q as "Queue"
    participant F as "Fetch Job"
    participant FS as "Fetcher Service"
    participant N as "Normalizer Service"
    participant DB as "MongoDB"
    participant R as "Rematch Job"
    W->>S: Start the scheduler
    S->>Q: Enqueue one pipeline run
    Q->>F: Run with JOB_SOURCE, default sample
    F->>FS: Get the raw jobs
    FS-->>F: Fixed sample list
    F->>N: Normalize each job
    N-->>F: Job with dedupe key
    F->>DB: Upsert each job by dedupe key
    Q->>R: Run the rematch
    R->>DB: Find the latest resume by uploadedAt
    R->>DB: Find all jobs
    R->>R: Score the jobs, delete the old matches, insert the new ones
    Note over S,R: The same pipeline runs again every WORKER_INTERVAL_MINUTES
```

Points to note:

- If there is no resume, the rematch step returns without changes.
- The queue has no concurrency limit. A tick can start a new run while the previous one is still running (risk R-09 in [§11](11-risks-and-technical-debt.md)).
- A failed run is logged, and the next timer tick starts a new run. There is no retry (see [ADR-0006](../04-adr/0006-timer-driven-worker-without-broker.md)).

## Scenario 3: recompute matches on request

A client asks the API to recompute the matches for one resume, or for the latest resume when no `resumeId` is given.

Source: `resume_job_portal/backend/src/controllers/match.controller.js`, `resume_job_portal/backend/src/routes/match.routes.js`.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant MR as "Match Routes"
    participant MC as "Match Controller"
    participant DB as "MongoDB"
    participant EN as "Matching Engine"
    C->>MR: POST /api/matches/recompute with an optional resumeId
    MR->>MC: Recompute the matches
    MC->>DB: Find the resume by id, or the latest by uploadedAt
    alt No resume found
        MC-->>C: 404 Resume not found
    else Resume found
        MC->>DB: Find all jobs
        MC->>EN: Score each job
        EN-->>MC: Sorted matches
        MC->>DB: Delete the existing matches for the resume
        MC->>DB: Insert the new matches
        MC->>DB: Find the matches with their jobs
        MC-->>C: 200 with the refreshed matches
    end
```

Points to note: the `resumeId` is passed in the body or the query string. A malformed id is not checked before the database lookup (observed).

**Evidence:** the source files named under each scenario.
