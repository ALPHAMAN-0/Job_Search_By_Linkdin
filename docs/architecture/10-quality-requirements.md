# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Q["Quality"]
    Q --> F["Functional suitability"]
    Q --> U["Usability"]
    Q --> R["Reliability"]
    Q --> S["Security"]
    Q --> M["Maintainability"]
    F --> F1["Matches are scored and ordered"]
    F --> F2["Duplicate jobs are not stored twice"]
    U --> U1["Each match explains its score"]
    U --> U2["Filters and sort on the results page"]
    R --> R1["Worker retries on the next timer tick"]
    R --> R2["Startup stops when the database is unreachable"]
    S --> S1["Upload type and size are limited"]
    M --> M1["Layers for routes, controllers and services"]
    M --> M2["No automated tests exist"]
```

## Quality scenarios

Measured performance and availability targets do not exist in the repository. The scenarios
below describe what the code does now. Each one is traceable to the matrix in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).

| ID | Area | Scenario | Current behaviour | Evidence |
|----|------|----------|-------------------|----------|
| QS-01 | Explainability | A user opens a match | The card shows the score, matched skills, missing skills, reasons and a recommendation | `resume_job_portal/frontend/src/pages/MatchedJobs.jsx`, `resume_job_portal/backend/src/services/matching/scoring.service.js` |
| QS-02 | Freshness | A job is 10 hours old | Freshness adds 20 points to the match score. Older jobs add fewer points, down to 3 after 7 days. The total is capped at 100 | `resume_job_portal/backend/src/services/matching/scoring.service.js` |
| QS-03 | Upload safety | A user uploads a 6 MB PDF | The request is rejected by multer before parsing. The error is not turned into the controller's JSON message (inferred) | `resume_job_portal/backend/src/routes/resume.routes.js` |
| QS-04 | Duplicate control | The worker runs the same job twice | The job is updated, not inserted again, because of the dedupe key | `resume_job_portal/backend/src/services/job/normalizer.service.js`, `resume_job_portal/backend/src/models/Job.js` |
| QS-05 | Start-up failure | MongoDB is down when the backend starts | The process logs the error and exits with code 1 | `resume_job_portal/backend/src/server.js` |

## Not specified

- Response time, throughput and availability targets: Not applicable: none are stated in the code or the README.
- Accessibility targets: Not applicable: none are stated.
