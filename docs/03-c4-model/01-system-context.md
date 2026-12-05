# C4 Level 1: System context, Resume Job Portal

This diagram shows the portal as one box, the job seeker who uses it, and the employer's apply page that the portal links to. It is for everyone who reads these docs.

```mermaid
flowchart TB
    seeker(["<b>Job seeker</b><br/>[Person]<br/>Uploads a resume and reads ranked job matches"])
    portal["<b>Resume Job Portal</b><br/>[Software System]<br/>Parses resumes and ranks stored jobs by fit"]
    employer["<b>Employer Apply Page</b><br/>[External System]<br/>Receives the application for one job"]

    seeker -->|"Uploads resumes and views matches using<br/>[HTTP, JSON and multipart upload]"| portal
    seeker -->|"Opens the apply link in a new tab using<br/>[browser link]"| employer

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class seeker c4person
    class portal c4system
    class employer c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Job seeker | Person | Web browser | Uploads a resume, filters and sorts the ranked jobs, and opens apply links |
| Resume Job Portal | Software system | Node.js, React, MongoDB | Parses resumes, stores jobs, and ranks jobs against each resume |
| Employer Apply Page | External system | Employer website | Receives the application. The portal does not apply for the job seeker |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Job seeker | Resume Job Portal | Uploads a PDF or DOCX resume and reads the ranked matches | HTTP, JSON and multipart upload |
| Job seeker | Employer Apply Page | Opens the employer's apply link in a new tab | Browser link |

Job sources are not drawn. The README describes real job boards as the goal, but the code connects to none: the fetcher returns a fixed sample list (see [arc42 section 3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `resume_job_portal/frontend/src/pages/MatchedJobs.jsx` (apply link opens in a new tab), `resume_job_portal/frontend/src/pages/UploadResume.jsx`, `resume_job_portal/backend/src/services/job/fetcher.service.js`
