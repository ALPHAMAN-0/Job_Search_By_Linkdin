# ADR-0003: Store data in MongoDB through Mongoose

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app stores three kinds of records: resumes with a nested profile, jobs with a list of
requirements and an optional salary object, and matches that link one resume to one job. The
shape of a profile and a job can vary. The compose file provides a MongoDB 7 container
(`resume_job_portal/docker-compose.yml`). The models use Mongoose schemas with indexes.

## Decision
We store all data in MongoDB. The backend and the worker reach it through Mongoose models in
`resume_job_portal/backend/src/models/`. The connection string comes from the `MONGODB_URI` variable.

## Alternatives Considered
### Alternative 1: PostgreSQL with a relational schema
- **Pros**: Fixed schema, migrations, joins for matches.
- **Cons**: More setup for a small app. Nested profile data needs extra tables or JSON columns.
- **Why not**: Not stated in the repo (inferred).

### Alternative 2: Files on disk, such as JSON
- **Pros**: No database to run.
- **Cons**: No indexes or unique keys. Concurrent writes are harder.
- **Why not**: Not stated in the repo (inferred). The code relies on unique indexes for dedupe.

## Consequences
### Positive
- Unique indexes enforce the job dedupe key and the one-match-per-job rule (`resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`).
- Nested profile and salary data need no join tables.

### Negative
- No migration tool is in the repo. Schema changes need manual handling.
- Match data is copied on each rematch. Old matches are deleted and new ones inserted.

### Risks
- The compose file sets database credentials inline. See [11](../architecture/11-risks-and-technical-debt.md) R-04.
