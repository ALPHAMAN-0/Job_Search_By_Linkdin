# ADR-0005: Score matches with fixed, explainable rules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app must rank jobs for a resume. The ranking must show why a job scored as it did. The
profile comes from plain text extraction. The code has no machine learning model and no call to
an outside AI service. The weights and the skill list are written in the code
(`resume_job_portal/backend/src/services/matching/scoring.service.js`,
`resume_job_portal/backend/src/services/resume/parser.service.js`).

## Decision
We score each job with four fixed parts: skills (up to 45), title (25, 18 or 6), requirements
(up to 20) and freshness (20 down to 3). The total is capped at 100. Each score comes with its
matched skills, missing skills and reasons.

## Alternatives Considered
### Alternative 1: Embeddings or a language model
- **Pros**: Handles synonyms and wording differences.
- **Cons**: Needs a model or an outside service. Less clear why a score is what it is.
- **Why not**: Not stated in the repo (inferred). No such code exists.

### Alternative 2: Keyword overlap only, with no weights
- **Pros**: Simplest.
- **Cons**: No freshness signal. No title signal.
- **Why not**: Not stated in the repo (inferred).

## Consequences
### Positive
- Each score can be traced to rules. The UI shows the reasons.
- No outside service or key is needed.
- Weights are easy to change in one file.

### Negative
- Matching is by substring. Short skill names match inside other words: "java" in "javascript", "git" in "digital", "api" in "capital". (observed)
- The skill list has 28 entries. Skills outside the list are ignored.
- The raw parts sum to 110, so the cap at 100 can hide differences at the top.

### Risks
- Users may read the score as accurate. No tests check the scores (see [§11](../architecture/11-risks-and-technical-debt.md) R-07 and R-08).
