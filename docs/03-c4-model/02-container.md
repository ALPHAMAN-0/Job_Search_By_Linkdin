# C4 Level 2: Container, Resume Job Portal

This diagram zooms into the portal. It shows the five runnable parts and how they talk. It is for technical readers who run or change the code.

```mermaid
flowchart TB
    seeker(["<b>Job seeker</b><br/>[Person]<br/>Uploads a resume and reads matches"])
    employer["<b>Employer Apply Page</b><br/>[External System]<br/>Receives the application"]
    subgraph portal ["Resume Job Portal [Software System]"]
        fe["<b>Frontend</b><br/>[Container: React 19, Vite 7]<br/>Upload form, filters, sort and ranked job cards"]
        be["<b>Backend API</b><br/>[Container: Express 5, Node.js]<br/>Parses resumes, stores jobs, scores matches"]
        wk["<b>Worker</b><br/>[Container: Node.js timer process]<br/>Refreshes jobs and re-ranks the latest resume"]
        up[("<b>Upload Folder</b><br/>[Container: local disk folder]<br/>Stores uploaded resume files")]
        db[("<b>MongoDB</b><br/>[Container: MongoDB 7]<br/>Resumes, jobs and matches")]
    end

    seeker -->|"Uses in the browser<br/>[HTTP]"| fe
    fe -->|"Calls the API under VITE_API_BASE_URL<br/>[HTTP, JSON]"| be
    be -->|"Saves uploads and serves them at /uploads<br/>[file system]"| up
    be -->|"Reads and writes documents through Mongoose<br/>[MongoDB wire protocol]"| db
    wk -->|"Reads and writes documents through Mongoose<br/>[MongoDB wire protocol]"| db
    wk -->|"Reuses models and services by relative import<br/>[Node.js require]"| be
    seeker -->|"Opens the apply link in a new tab<br/>[browser link]"| employer

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class seeker c4person
    class fe,be,wk,up,db c4container
    class employer c4external
    style portal fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Job seeker | Person | Web browser | Uses the portal |
| Frontend | Container (single-page app) | React 19, Vite 7, Axios | Shows the upload form, the parsed profile, filters, sort and the ranked job cards |
| Backend API | Container (web API) | Express 5, Node.js, Mongoose 9, multer, pdf-parse, mammoth | Accepts uploads, extracts and parses resume text, stores jobs, scores matches, and answers API calls |
| Worker | Container (background process) | Node.js, Mongoose 9 | Runs the fetch and rematch pipeline at start and then on a timer |
| Upload Folder | Container (file store) | Local disk, `resume_job_portal/backend/uploads/` | Keeps each uploaded resume file under a generated name |
| MongoDB | Container (database) | MongoDB 7 (Docker image `mongo:7`) | Stores resumes, jobs and matches |
| Employer Apply Page | External system | Employer website | Receives the application |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Job seeker | Frontend | Uses the portal | HTTP |
| Frontend | Backend API | Uploads resumes to `/api/resume/upload` and lists jobs from `/api/jobs` | HTTP, JSON, multipart |
| Backend API | Upload Folder | Saves each uploaded file, then serves the folder at `/uploads` | File system |
| Backend API | MongoDB | Reads and writes resumes, jobs and matches | MongoDB wire protocol via Mongoose |
| Worker | MongoDB | Upserts jobs and replaces matches for the latest resume | MongoDB wire protocol via Mongoose |
| Worker | Backend API | Reuses the backend's models, services and database config. This is a code dependency, not a network call | Relative import |
| Job seeker | Employer Apply Page | Opens the apply link in a new tab | Browser link |

The worker and the backend API both read `MONGODB_URI`. The worker reads it from the backend's environment file (see [deployment](05-deployment.md)).

**Evidence:** `resume_job_portal/backend/src/app.js`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/backend/src/config/db.js`, `resume_job_portal/worker/src/index.js`, `resume_job_portal/frontend/src/api/http.js`, `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/docker-compose.yml`
