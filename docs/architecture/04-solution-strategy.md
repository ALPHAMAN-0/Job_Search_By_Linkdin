# 4. Solution strategy

| Area | Choice | Why (inferred unless noted) | ADR |
|------|--------|-----------------------------|-----|
| Language and frameworks | JavaScript with Express 5, React 19 and Vite 7 | One language across all apps. Common MERN stack | [ADR-0002](../adr/0002-javascript-express-react-stack.md) |
| Data store | MongoDB 7 through Mongoose 9 | Flexible documents for parsed profiles and job records. Compose file provides it | [ADR-0003](../adr/0003-mongodb-with-mongoose.md) |
| Code sharing between backend and worker | The worker imports backend models, services and config by relative path | Avoids a second copy of the database code. Matches a single-repo layout | [ADR-0004](../adr/0004-worker-reuses-backend-code.md) |
| Matching method | Rule-based scoring with fixed weights and a fixed skill list | Explainable results and no paid API. No ML model in the code | [ADR-0005](../adr/0005-rule-based-matching.md) |
| Background work | A timer inside a separate Node process (`setInterval`) | Simple, no message broker in the repo | See [§6](06-runtime-view.md) and [§11](11-risks-and-technical-debt.md) |
| State on the front end | A single top-level component holds all state | Small app with one main screen (observed in `resume_job_portal/frontend/src/App.jsx`) | Not recorded as an ADR |
| API style | JSON over REST-style routes under the api prefix, one prefix per resource | Observed in `resume_job_portal/backend/src/app.js` | Not recorded as an ADR |
| Decomposition | Routes, controllers, services and models in layers | Common Express layout (observed) | See [§5](05-building-block-view.md) |

## Approach to quality

- Explainability is built into every score through reasons, matched skills and missing skills.
- Freshness is a separate weight, so new postings rank higher.
- Duplicate jobs are merged by a hash key, so each re-run updates rather than adds rows.
