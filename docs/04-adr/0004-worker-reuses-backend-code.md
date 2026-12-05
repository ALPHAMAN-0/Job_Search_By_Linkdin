---
status: accepted
date: 2026-04-18
decision-makers: project maintainers
---

# The worker reuses backend code by relative import

## Context and Problem Statement

The worker needs the same job model, the same matching engine, the same fetcher and the same database connection as the backend. Its entry file loads the backend's environment file and connects with the backend's database module. Its jobs import the backend's models and services by relative path. The `shared/` folder, which could hold this code, contains only empty files. How should the worker get the code it needs?

## Decision Drivers

* One copy of the matching rules and the data model
* A simple repository layout with one environment file

## Considered Options

* The worker imports backend models, services and database config by relative path
* Move the shared code into the `shared/` folder as a package
* Copy the code into the worker

## Decision Outcome

Chosen option: "The worker imports backend models, services and database config by relative path", because it keeps one copy of the model and the matching engine, and the single-repository layout makes the relative paths simple. The repository does not record the reasons for rejecting the other options; the reasons below are reconstructed (inferred).

### Consequences

* Good, because one model and one matching engine serve both apps, so a change applies to both.
* Good, because one environment file serves both apps.
* Bad, because the worker cannot be deployed without the backend folder.
* Bad, because the worker depends on the folder layout: it climbs two levels up to reach the backend folder.

### Confirmation

`resume_job_portal/worker/src/index.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js` and `resume_job_portal/worker/src/jobs/rematchJobs.job.js` import from `../../backend/src/`. No automated test checks these paths, so moving or renaming the backend folder would break the worker without a failing test.

## Pros and Cons of the Options

### Move the shared code into the `shared/` folder as a package

* Good, because the boundary is clear and both apps import the same package (inferred).
* Bad, because the shared folder needs a package setup, which adds moving parts (inferred).

### Copy the code into the worker

* Good, because the worker could be deployed on its own (inferred).
* Bad, because two copies have to be kept in step (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `resume_job_portal/worker/src/index.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js`, `resume_job_portal/shared/`. The earliest git evidence is the first commit that added the worker, 2026-04-18. The original reasoning was not recorded; points marked (inferred) are reconstructed.
