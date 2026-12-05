# ADR-0004: The worker reuses backend code by relative import

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The worker needs the same job model, the same matching engine, the same fetcher and the same
database connection as the backend. The worker entry file loads the backend's environment file
and connects with the backend's database module (`resume_job_portal/worker/src/index.js`). Its
jobs import backend models and services by relative path (`resume_job_portal/worker/src/jobs/fetchJobs.job.js`,
`resume_job_portal/worker/src/jobs/rematchJobs.job.js`). The shared folder that could hold
this code is empty.

## Decision
The worker imports backend models, services and the database config by relative path. It reads
the backend's environment file. There is no separate copy of this code in the worker.

## Alternatives Considered
### Alternative 1: Move shared code to the shared folder as a package
- **Pros**: Clear boundary. Both apps import the same package.
- **Cons**: Needs a package setup for the shared folder. More moving parts.
- **Why not**: The shared folder holds empty files only (observed). The reason is inferred.

### Alternative 2: Copy the code into the worker
- **Pros**: The worker can be deployed alone.
- **Cons**: Two copies to keep in step.
- **Why not**: Not stated in the repo (inferred).

## Consequences
### Positive
- One model and one matching engine. A change applies to both apps.
- One environment file for both apps.

### Negative
- The worker cannot be deployed without the backend folder.
- The worker depends on the folder layout (it climbs two levels up to reach the backend folder).

### Risks
- Moving or renaming the backend folder breaks the worker. The relative paths are not checked by any test.
