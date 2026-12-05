# ADR-0002: Use JavaScript with Express, React and Vite

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app has three parts: an API, a background worker and a single-page front end. Each has its
own `package.json` under `resume_job_portal/`. The backend uses Express 5 and Mongoose 9. The
front end uses React 19 with Vite 7 and Axios. The worker shares the backend's model code. One
language across all parts keeps the shared code simple. The root `README.md` names the stack as MERN.

## Decision
We use JavaScript for the backend, the worker and the front end. The backend is Express 5. The
front end is React 19, built with Vite 7.

## Alternatives Considered
### Alternative 1: TypeScript for all parts
- **Pros**: Type checks across the API and the front end.
- **Cons**: Build step for the worker and backend. More setup.
- **Why not**: The repo has no TypeScript files or config (observed). Reason is inferred.

### Alternative 2: Full-stack framework such as Next.js
- **Pros**: One project for pages and API routes.
- **Cons**: Different model for the worker. Larger framework.
- **Why not**: Not stated in the repo (inferred).

### Alternative 3: Python backend
- **Pros**: Strong resume parsing and data libraries.
- **Cons**: Second language for the team and the front end.
- **Why not**: Not stated in the repo (inferred).

## Consequences
### Positive
- One language for all parts. The worker reuses backend code directly (see ADR-0004).
- Common libraries for PDF and DOCX parsing exist in the Node ecosystem (`pdf-parse`, `mammoth`).

### Negative
- No type checks. Shape errors show up at run time.
- No Node version is pinned.

### Risks
- Major version jumps (Express 5, Mongoose 9, React 19) may need adjustments in the code that is not yet tested.
