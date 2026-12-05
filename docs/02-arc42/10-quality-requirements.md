# 10. Quality requirements

The scenarios below describe what the code does now. Each one names its requirement in the [RTM](../05-rtm/README.md). The repository states no performance or availability targets, so the measures show the values the code uses, where it has any.

## Quality tree

```mermaid
flowchart LR
    Q["Quality"]
    Q --> F["Functional suitability"]
    Q --> U["Usability"]
    Q --> R["Reliability"]
    Q --> S["Security"]
    Q --> M["Maintainability"]
    F --> QS02["QS-02 freshness"]
    F --> QS06["QS-06 one match per pair"]
    U --> QS01["QS-01 explainable match"]
    R --> QS04["QS-04 duplicate jobs"]
    R --> QS05["QS-05 start-up failure"]
    S --> QS03["QS-03 upload limit"]
    M --> M1["No automated tests (R-07)"]
```

## Quality scenarios

| ID | Quality | Scenario (source, stimulus, response) | Measure | Related requirement |
|----|---------|---------------------------------------|---------|---------------------|
| QS-01 | Usability (explainability) | The job seeker opens the ranked list. Each card shows the score, the matched skills, the missing skills, the reasons and a recommendation | Target not defined | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Functional suitability (freshness) | A job posted 10 hours ago is scored. Freshness adds 20 points within 12 hours, 16 within 48, 10 within 96, 6 within 168 and 3 after that | 20 points for a job under 12 hours old (code value) | [FR-07](../05-rtm/README.md#functional-requirements) |
| QS-03 | Security (upload limit) | The job seeker uploads a 6 MB PDF. Multer rejects it before the controller runs | Limit: 5 MB (`fileSize` in code) | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-04 | Reliability (duplicate control) | The worker ingests the same job twice. The job is updated, not inserted again | One stored job per dedupe key (unique index) | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-05 | Reliability (start-up) | The backend starts while MongoDB is down. The process logs the error and exits | Exit code 1 | [NFR-05](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Functional suitability (data integrity) | A recompute runs for a resume with many jobs. The old matches are replaced | One match per resume and job pair (unique index) | [NFR-06](../05-rtm/README.md#non-functional-requirements) |

## Not specified

- Response time, throughput and availability targets: Not applicable: none are stated in the code or the README.
- Accessibility targets: Not applicable: none are stated in the code or the README.

**Evidence:** `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/backend/src/routes/resume.routes.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`, `resume_job_portal/backend/src/server.js`, `resume_job_portal/frontend/src/pages/MatchedJobs.jsx`
