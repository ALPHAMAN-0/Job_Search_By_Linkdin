# C4 Level 3: Component, inside the containers

This level zooms into the three containers that have internal structure: the Backend API, the Worker and the Frontend. The MongoDB and the upload folder have no component diagram of their own. MongoDB holds data only, and the upload folder is plain files.

## Backend API

This diagram shows the Express API. The routes call controllers, the controllers call services and models, and the services do the parsing and scoring.

```mermaid
flowchart TB
    fe["<b>Frontend</b><br/>[Container: React SPA]"]
    up[("<b>Upload Folder</b><br/>[Container: local disk]")]
    db[("<b>MongoDB</b><br/>[Container: MongoDB 7]")]
    subgraph api ["Backend API [Container: Express 5]"]
        rr["<b>Resume Routes</b><br/>[Component: Express router]<br/>POST /api/resume/upload"]
        rc["<b>Resume Controller</b><br/>[Component: Express handler]<br/>Stores the resume, ranks jobs, builds the response"]
        jr["<b>Job Routes</b><br/>[Component: Express router]<br/>GET and POST under /api/jobs"]
        jc["<b>Job Controller</b><br/>[Component: Express handler]<br/>Lists jobs and upserts ingested jobs"]
        mr["<b>Match Routes</b><br/>[Component: Express router]<br/>GET and POST under /api/matches"]
        mc["<b>Match Controller</b><br/>[Component: Express handler]<br/>Lists matches and recomputes them"]
        ex["<b>Extractor Service</b><br/>[Component: pdf-parse, mammoth]<br/>Reads text from PDF and DOCX files"]
        ps["<b>Parser Service</b><br/>[Component: JavaScript]<br/>Builds target title, skills, experience and keywords"]
        fs["<b>Fetcher Service</b><br/>[Component: JavaScript]<br/>Returns the fixed sample job list"]
        ns["<b>Normalizer Service</b><br/>[Component: JavaScript]<br/>Cleans job fields and sets the dedupe key"]
        en["<b>Matching Engine</b><br/>[Component: JavaScript]<br/>Scores every job for one resume and sorts the result"]
        sc["<b>Scoring Service</b><br/>[Component: JavaScript]<br/>Score, skills, reasons and recommendation for one job"]
        md["<b>Data Models</b><br/>[Component: Mongoose]<br/>Resume, Job and Match schemas"]
        cf["<b>DB Config</b><br/>[Component: Mongoose]<br/>Connects to the database named in MONGODB_URI"]
    end

    fe -->|"Uploads a resume<br/>[multipart/form-data]"| rr
    fe -->|"Lists jobs<br/>[HTTP, JSON]"| jr
    rr -->|"Hands the request to"| rc
    rr -->|"Saves the uploaded file to"| up
    jr -->|"Hands the request to"| jc
    mr -->|"Hands the request to"| mc
    rc -->|"Extracts text using"| ex
    rc -->|"Builds the profile using"| ps
    rc -->|"Ranks jobs using"| en
    rc -->|"Saves resumes and matches through"| md
    jc -->|"Fetches sample jobs from"| fs
    jc -->|"Cleans each job with"| ns
    jc -->|"Upserts jobs through"| md
    mc -->|"Ranks jobs using"| en
    mc -->|"Reads and replaces matches through"| md
    en -->|"Scores each job with"| sc
    md -->|"Reads and writes<br/>[MongoDB wire protocol]"| db
    cf -->|"Connects with MONGODB_URI<br/>[MongoDB wire protocol]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class fe,up,db c4container
    class rr,rc,jr,jc,mr,mc,ex,ps,fs,ns,en,sc,md,cf c4component
    style api fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Resume Routes | Component | Express router | `resume_job_portal/backend/src/routes/resume.routes.js` | Checks file type and the 5 MB limit, then calls the upload handler |
| Resume Controller | Component | Express handler | `resume_job_portal/backend/src/controllers/resume.controller.js` | Stores the resume, ranks jobs, and builds the response |
| Job Routes | Component | Express router | `resume_job_portal/backend/src/routes/job.routes.js` | Lists jobs and ingests jobs |
| Job Controller | Component | Express handler | `resume_job_portal/backend/src/controllers/job.controller.js` | Lists stored jobs and upserts ingested jobs by dedupe key |
| Match Routes | Component | Express router | `resume_job_portal/backend/src/routes/match.routes.js` | Lists matches and recomputes them |
| Match Controller | Component | Express handler | `resume_job_portal/backend/src/controllers/match.controller.js` | Lists matches, and recomputes them for one resume |
| Extractor Service | Component | pdf-parse, mammoth | `resume_job_portal/backend/src/services/resume/extractor.service.js` | Reads text from PDF and DOCX files |
| Parser Service | Component | JavaScript | `resume_job_portal/backend/src/services/resume/parser.service.js` | Builds the target title, skills, experience and keywords |
| Fetcher Service | Component | JavaScript | `resume_job_portal/backend/src/services/job/fetcher.service.js` | Returns the fixed sample job list for any source name |
| Normalizer Service | Component | JavaScript | `resume_job_portal/backend/src/services/job/normalizer.service.js` | Trims fields, applies defaults and sets the SHA-1 dedupe key |
| Matching Engine | Component | JavaScript | `resume_job_portal/backend/src/services/matching/engine.service.js` | Scores every job for one resume and sorts the result |
| Scoring Service | Component | JavaScript | `resume_job_portal/backend/src/services/matching/scoring.service.js` | Computes the score, matched and missing skills, reasons and recommendation for one job |
| Data Models | Component | Mongoose | `resume_job_portal/backend/src/models/Resume.js`, `Job.js`, `Match.js` | Defines the Resume, Job and Match schemas and their unique indexes |
| DB Config | Component | Mongoose | `resume_job_portal/backend/src/config/db.js` | Connects to the database named in `MONGODB_URI` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Frontend | Resume Routes | Uploads a resume | HTTP, multipart |
| Frontend | Job Routes | Lists jobs | HTTP, JSON |
| Resume Controller | Extractor Service | Extracts text | Function call |
| Resume Controller | Parser Service | Builds the profile | Function call |
| Resume Controller | Matching Engine | Ranks all jobs for the new resume | Function call |
| Matching Engine | Scoring Service | Scores each job | Function call |
| Data Models | MongoDB | Reads and writes documents | MongoDB wire protocol |

## Worker

This diagram shows the worker. It reuses the backend's models, services and database config by relative import, so it does not call the backend over the network.

```mermaid
flowchart TB
    db[("<b>MongoDB</b><br/>[Container: MongoDB 7]")]
    subgraph wk ["Worker [Container: Node.js process]"]
        we["<b>Worker Entry</b><br/>[Component: Node.js]<br/>Loads the backend env file, connects, starts the scheduler"]
        sch["<b>Scheduler</b><br/>[Component: setInterval]<br/>Runs the pipeline at start and every WORKER_INTERVAL_MINUTES"]
        qu["<b>Queue</b><br/>[Component: in-memory list]<br/>Runs queued tasks; no concurrency limit"]
        fj["<b>Fetch Job</b><br/>[Component: Node.js]<br/>Fetches sample jobs and upserts them"]
        rj["<b>Rematch Job</b><br/>[Component: Node.js]<br/>Re-ranks the most recently uploaded resume"]
    end
    rb["<b>Reused Backend Code</b><br/>[Component: relative import]<br/>Job, Resume and Match models; fetcher, normalizer and matching engine; DB config"]

    we -->|"Starts the scheduler"| sch
    sch -->|"Queues one pipeline run"| qu
    qu -->|"Runs first"| fj
    qu -->|"Runs second"| rj
    fj -->|"Upserts jobs through"| rb
    rj -->|"Scores jobs and replaces matches through"| rb
    rb -->|"Reads and writes<br/>[MongoDB wire protocol]"| db
    we -->|"Connects through the reused DB config"| rb

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class db c4container
    class we,sch,qu,fj,rj,rb c4component
    style wk fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Worker Entry | Component | Node.js | `resume_job_portal/worker/src/index.js` | Loads the backend environment file, connects to MongoDB, starts the scheduler |
| Scheduler | Component | `setInterval` | `resume_job_portal/worker/src/schedulers/cron.js` | Runs the pipeline once at start, then every `WORKER_INTERVAL_MINUTES` (default 45) |
| Queue | Component | In-memory list | `resume_job_portal/worker/src/queue.js` | Runs each task as it is enqueued, with no concurrency limit |
| Fetch Job | Component | Node.js | `resume_job_portal/worker/src/jobs/fetchJobs.job.js` | Fetches jobs for `JOB_SOURCE` (default `sample`) and upserts them |
| Rematch Job | Component | Node.js | `resume_job_portal/worker/src/jobs/rematchJobs.job.js` | Re-ranks the most recently uploaded resume and replaces its matches |
| Reused Backend Code | Component | Relative import | `resume_job_portal/backend/src/` | Models, services and DB config that the worker imports |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Worker Entry | Scheduler | Starts the timer | Function call |
| Scheduler | Queue | Queues one pipeline run per tick | Function call |
| Fetch Job | Reused Backend Code | Fetches and upserts jobs | Relative import |
| Rematch Job | Reused Backend Code | Scores the latest resume and replaces its matches | Relative import |
| Reused Backend Code | MongoDB | Reads and writes documents | MongoDB wire protocol via Mongoose |

## Frontend

This diagram shows the React app. All state lives in one top-level component, and the page components receive it as props.

```mermaid
flowchart TB
    be["<b>Backend API</b><br/>[Container: Express 5]"]
    employer["<b>Employer Apply Page</b><br/>[External System]"]
    subgraph fe ["Frontend [Container: React 19 SPA]"]
        app["<b>App State</b><br/>[Component: React]<br/>Holds matches, jobs, filters and sort; applies them"]
        up["<b>Upload Page</b><br/>[Component: React]<br/>File picker and upload button"]
        mp["<b>Matches Page</b><br/>[Component: React]<br/>Filter controls, sort control and job cards"]
        hc["<b>HTTP Client</b><br/>[Component: Axios]<br/>Base URL from VITE_API_BASE_URL"]
    end

    app -->|"Shows the upload page"| up
    app -->|"Shows the matches page"| mp
    up -->|"Sends the resume through"| hc
    app -->|"Lists jobs through"| hc
    hc -->|"Calls the API<br/>[HTTP, JSON]"| be
    mp -->|"Opens apply links<br/>[browser link]"| employer

    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class employer c4external
    class be c4container
    class app,up,mp,hc c4component
    style fe fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| App State | Component | React | `resume_job_portal/frontend/src/App.jsx` | Holds matches, jobs, the parsed resume, filters and sort; loads jobs on start |
| Upload Page | Component | React | `resume_job_portal/frontend/src/pages/UploadResume.jsx` | File picker, upload button and upload status |
| Matches Page | Component | React | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` | Filters, sort control, and job cards with score, skills, reasons and apply link |
| HTTP Client | Component | Axios | `resume_job_portal/frontend/src/api/http.js` | Axios instance with the base URL from `VITE_API_BASE_URL` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Upload Page | HTTP Client | Sends the selected PDF or DOCX file | Axios, multipart |
| App State | HTTP Client | Loads the job list on start | Axios, JSON |
| HTTP Client | Backend API | Calls `/jobs` and `/resume/upload` under the base URL | HTTP, JSON |
| Matches Page | Employer Apply Page | Opens each apply link in a new tab | Browser link |

**Evidence:** the source paths listed in each table.
