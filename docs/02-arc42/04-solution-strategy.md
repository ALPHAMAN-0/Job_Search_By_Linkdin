# 4. Solution strategy

The strategy is a small MERN-style monorepo: one language, a REST-style API, a document database, a rule-based matcher and a timer-driven worker. Each main choice links to its decision record.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One language and a common stack | JavaScript with Express 5, React 19 and Vite 7 | [ADR-0002](../04-adr/0002-javascript-express-react-stack.md) |
| Store nested profiles and jobs, and prevent duplicate jobs | MongoDB 7 through Mongoose 9, with unique indexes on the job dedupe key and on the resume and job pair of each match | [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md) |
| No duplicate copy of the database and matching code in the worker | The worker imports backend models, services and DB config by relative path | [ADR-0004](../04-adr/0004-worker-reuses-backend-code.md) |
| Ranking that can be explained, with no outside AI service | Fixed weights for skills, title, requirements and freshness, capped at 100 | [ADR-0005](../04-adr/0005-rule-based-matching.md) |
| Periodic refresh without a message broker | An in-process timer in a separate worker process | [ADR-0006](../04-adr/0006-timer-driven-worker-without-broker.md) |
| Single-screen front end | One top-level `App` component holds all state (observed in `resume_job_portal/frontend/src/App.jsx`) | Not recorded as an ADR |
| Simple API layout | JSON over REST-style routes, with one prefix per resource under `/api` (observed in `resume_job_portal/backend/src/app.js`) | Not recorded as an ADR |
| Layered back end | Routes, controllers, services and models in layers (observed) | See [§5](05-building-block-view.md) |

## Approach to quality

- Explainability is built into every score: reasons, matched skills and missing skills are returned with each match (see [§10](10-quality-requirements.md), QS-01).
- Freshness is a separate weight, so newer postings rank higher (QS-02).
- Duplicate jobs are merged by a SHA-1 dedupe key, so each ingest updates rather than adds rows (QS-04).
- Not addressed yet: authentication, tests, and a real job source. These are in [§11](11-risks-and-technical-debt.md).

**Evidence:** `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/backend/src/services/job/normalizer.service.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/frontend/src/App.jsx`, `resume_job_portal/backend/src/app.js`
