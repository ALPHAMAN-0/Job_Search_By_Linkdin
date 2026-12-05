---
status: accepted
date: 2026-04-18
decision-makers: project maintainers
---

# Store data in MongoDB through Mongoose

## Context and Problem Statement

The app stores three kinds of records: resumes with a nested profile, jobs with a list of requirements and an optional salary object, and matches that link one resume to one job. The shape of a profile or a job can vary between sources. Which data store should hold them, and how should the code reach it?

## Decision Drivers

* Nested profile and salary data
* Unique keys that stop the same job from being stored twice
* A database that starts with one command in local development

## Considered Options

* MongoDB 7 through Mongoose 9
* PostgreSQL with a relational schema
* Files on disk, such as JSON

## Decision Outcome

Chosen option: "MongoDB 7 through Mongoose 9", because nested profile and salary data fit documents without join tables, and unique indexes enforce the job dedupe key and the one-match-per-job rule. The compose file starts MongoDB 7 locally.

### Consequences

* Good, because unique indexes enforce one stored job per dedupe key and one match per resume and job pair (`resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`).
* Good, because nested profile and salary data need no join tables.
* Bad, because no migration tool is in the repository, so schema changes are handled by hand.
* Bad, because each rematch deletes the old matches of a resume and inserts new ones, so match data is copied on every run.

### Confirmation

The three Mongoose schemas in `resume_job_portal/backend/src/models/` define the indexes. `resume_job_portal/docker-compose.yml` runs MongoDB 7, and `resume_job_portal/backend/src/config/db.js` reads the connection string from `MONGODB_URI`. The compose file also sets database credentials inline; see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), risk R-04.

## Pros and Cons of the Options

### PostgreSQL with a relational schema

* Good, because the schema is fixed and migrations are standard (inferred).
* Good, because joins would serve the resume-to-job matches (inferred).
* Bad, because it is more setup for a small app, and nested profile data needs extra tables or JSON columns (inferred).

### Files on disk, such as JSON

* Good, because no database has to run (inferred).
* Bad, because there are no indexes or unique keys, and concurrent writes are harder (inferred). The code relies on unique indexes for the dedupe rule.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`, `resume_job_portal/backend/src/models/Resume.js`, `resume_job_portal/docker-compose.yml`, `resume_job_portal/backend/src/config/db.js`. The earliest git evidence is the first commit that added these files, 2026-04-18. The original reasoning was not recorded; points marked (inferred) are reconstructed.
