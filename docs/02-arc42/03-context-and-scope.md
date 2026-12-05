# 3. Context and scope

The portal sits between the job seeker, the database and the employers' apply pages. It does not apply for jobs on the user's behalf.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Job seeker | A PDF or DOCX resume, and filter and sort choices in the page | The parsed profile, and ranked jobs with score, matched and missing skills, a recommendation and an apply link |
| Employer Apply Page | Nothing. The job seeker opens it | The application is made by the job seeker on the employer's page |

The app opens the employer's apply link in a new tab (`resume_job_portal/frontend/src/pages/MatchedJobs.jsx`). It does not submit applications.

## Technical context

The C4 diagram for this section is [C4 Level 1: System context](../03-c4-model/01-system-context.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser to backend | HTTP, JSON and multipart upload | Axios calls under the base URL from `VITE_API_BASE_URL` (frontend) |
| Backend and worker to MongoDB | MongoDB wire protocol through Mongoose | Connection string from `MONGODB_URI` |
| Worker to backend code | Relative import, in the same process | Not a network call |
| Job sources | None today | The fetcher returns a fixed sample list for every source name |
| Apply links | Browser navigation | Opened by the job seeker in a new tab |

## Scope

In scope: resume upload, text extraction, profile building, job storage, matching, the matches API, the React page, and the background refresh.

Out of scope in the code today: user accounts and login, real job board integration, email, and application tracking. The README describes matching against "latest relevant jobs", but the only job data is the sample set (see [RTM FR-12](../05-rtm/README.md)).

**Evidence:** `resume_job_portal/frontend/src/pages/MatchedJobs.jsx`, `resume_job_portal/frontend/src/api/http.js`, `resume_job_portal/backend/src/services/job/fetcher.service.js`, `resume_job_portal/backend/src/config/db.js`
