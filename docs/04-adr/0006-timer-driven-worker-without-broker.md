---
status: accepted
date: 2026-04-18
decision-makers: project maintainers
---

# Refresh jobs on an in-process timer in a separate worker

## Context and Problem Statement

Stored jobs and matches should refresh without a user action, so new postings appear and older matches are re-ranked. The worker is a separate Node.js process. It starts a timer that runs the fetch and rematch pipeline every `WORKER_INTERVAL_MINUTES` minutes (default 45). Runs go through a small in-memory list of tasks. The repository has no message broker and no external scheduler. How should the periodic refresh be run?

## Decision Drivers

* No extra service to install or run for local development
* One command starts the worker

## Considered Options

* An in-process timer (`setInterval`) in a separate worker process
* A message broker with a job queue
* An external scheduler, such as the operating system's cron, running a script

## Decision Outcome

Chosen option: "An in-process timer in a separate worker process", because it needs no extra service and starts with one npm script (`npm run worker`). The repository does not record the reasons for rejecting the other options; the reasons below are reconstructed (inferred).

### Consequences

* Good, because the worker starts with one npm script and needs no broker.
* Bad, because the in-memory queue has no concurrency limit and does not wait for a running pass to finish, so runs can overlap (risk R-09 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because a failed run is logged and not retried; the next timer tick runs the pipeline again.
* Bad, because queued tasks exist only in memory and are lost when the process stops.
* Bad, because two worker processes would each run the timer, and nothing prevents duplicate passes.

### Confirmation

`resume_job_portal/worker/src/schedulers/cron.js` starts the timer with `setInterval`, and `resume_job_portal/worker/src/queue.js` holds the in-memory list. No automated test covers the timer. Revisit this decision if a second worker instance or a broker is added.

## Pros and Cons of the Options

### A message broker with a job queue

* Good, because failed jobs can be retried and the load can be limited (inferred).
* Bad, because one more service has to be run and configured (inferred).

### An external scheduler running a script

* Good, because the host runs the schedule, so the worker process does not need a timer (inferred).
* Bad, because the script and its schedule have to be set up and monitored separately (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `resume_job_portal/worker/src/schedulers/cron.js`, `resume_job_portal/worker/src/queue.js`, `resume_job_portal/worker/src/jobs/fetchJobs.job.js`, `resume_job_portal/worker/src/jobs/rematchJobs.job.js`. The earliest git evidence is the first commit that added these files, 2026-04-18. No earlier record covers this decision; it appears in the [solution strategy](../02-arc42/04-solution-strategy.md). Related: [ADR-0004](0004-worker-reuses-backend-code.md).
