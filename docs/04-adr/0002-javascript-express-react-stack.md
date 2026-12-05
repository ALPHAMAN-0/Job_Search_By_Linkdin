---
status: accepted
date: 2026-04-18
decision-makers: project maintainers
---

# Use JavaScript with Express 5, React 19 and Vite 7

## Context and Problem Statement

The portal has three parts: an API, a background worker and a single-page front end. Each part has its own `package.json` under `resume_job_portal/`. The backend and the worker share model and service code (see [ADR-0004](0004-worker-reuses-backend-code.md)), so one language across all parts keeps that shared code simple. The root README names the stack as MERN. Which language and frameworks should the parts use?

## Decision Drivers

* One language across the API, the worker and the front end
* Node.js libraries for PDF and DOCX text extraction (`pdf-parse`, `mammoth`)

## Considered Options

* JavaScript with Express 5, React 19 and Vite 7
* TypeScript for all parts
* A full-stack framework such as Next.js
* A Python backend

## Decision Outcome

Chosen option: "JavaScript with Express 5, React 19 and Vite 7", because one language covers all parts and the Node.js ecosystem has libraries for PDF and DOCX parsing. The repository does not record the reasons for rejecting the other options; the reasons below are reconstructed (inferred).

### Consequences

* Good, because the worker reuses backend code directly (see [ADR-0004](0004-worker-reuses-backend-code.md)).
* Good, because `pdf-parse` and `mammoth` extract text from PDF and DOCX files (`resume_job_portal/backend/src/services/resume/extractor.service.js`).
* Bad, because there are no type checks, so shape errors show up at run time.
* Bad, because no Node.js version is pinned; no package manifest has an `engines` field.
* Bad, because major versions (Express 5, Mongoose 9, React 19) may need changes that no automated test covers.

### Confirmation

`resume_job_portal/backend/package.json`, `resume_job_portal/worker/package.json` and `resume_job_portal/frontend/package.json` list the frameworks named here. The repository has no TypeScript files and no TypeScript configuration.

## Pros and Cons of the Options

### TypeScript for all parts

* Good, because types would check the API and the front end (inferred).
* Bad, because the backend and the worker would need a build step (inferred).

### A full-stack framework such as Next.js

* Good, because pages and API routes would live in one project (inferred).
* Bad, because the worker would fit a different model, and the framework is larger (inferred).

### A Python backend

* Good, because Python has strong resume parsing and data libraries (inferred).
* Bad, because it adds a second language for the team and the front end (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `resume_job_portal/backend/package.json`, `resume_job_portal/worker/package.json`, `resume_job_portal/frontend/package.json`, `resume_job_portal/backend/src/services/resume/extractor.service.js`. The earliest git evidence is the first commit that added these manifests, 2026-04-18. The original reasoning was not recorded; points marked (inferred) are reconstructed.
