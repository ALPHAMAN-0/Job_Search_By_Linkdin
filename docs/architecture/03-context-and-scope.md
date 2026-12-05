# 3. Context and scope

## Business context

A job seeker uploads a resume and gets a ranked list of jobs. Each job shows a score, the
skills that match and the skills that are missing. Each job also has a link to its apply page.

The app does not apply for jobs for the user. It opens the employer's apply link in a new tab
(`resume_job_portal/frontend/src/pages/MatchedJobs.jsx`).

## Technical context

```mermaid
flowchart LR
    User["Job seeker in a browser"]
    Portal["Job portal: frontend, backend and worker"]
    Mongo["MongoDB 7"]
    Employer["Employer apply page"]
    RealSource["Real job board APIs (not implemented)"]
    User -->|"uploads resume and views matches"| Portal
    Portal -->|"Mongoose connection from MONGODB_URI"| Mongo
    Portal -->|"apply link opens in a new tab"| Employer
    RealSource -.->|"planned: not connected"| Portal
```

## External interfaces

| Interface | Direction | Protocol | Notes |
|-----------|-----------|----------|-------|
| Browser to backend | In | HTTP JSON and multipart upload | Base URL comes from `VITE_API_BASE_URL` in the front end |
| Backend and worker to MongoDB | Out | MongoDB wire protocol via Mongoose | Connection string in `MONGODB_URI` |
| Job sources | In | None today | Fetcher returns a fixed sample list for every source name |
| Apply links | Out | Browser navigation | Opened by the user, not by the app |

## Scope

In scope: resume upload, parsing, profile building, job storage, matching, the matches API,
the React page and the background refresh.

Out of scope in the code today: user accounts, login, real job board integration, email, and
application tracking.
