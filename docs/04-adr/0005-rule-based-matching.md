---
status: accepted
date: 2026-04-18
decision-makers: project maintainers
---

# Score matches with fixed, explainable rules

## Context and Problem Statement

The app must rank jobs for a resume, and the ranking must show why a job scored as it did. The resume profile comes from plain text extraction. The code has no machine learning model and no call to an outside AI service. The weights and the skill list are written in the code. How should a job be scored against a resume?

## Decision Drivers

* Every score can be explained to the job seeker
* No paid or outside service, and no API key, is needed
* Weights are easy to change in one place

## Considered Options

* Fixed, explainable rules with weights
* Embeddings or a language model
* Keyword overlap only, with no weights

## Decision Outcome

Chosen option: "Fixed, explainable rules with weights", because each score can be traced to a rule and no outside service or key is needed. Each job is scored in four parts:

* Skills: up to 45 points, 9 per matched skill.
* Title: 25, 18 or 6 points, depending on how the job title and the target title overlap.
* Requirements: up to 20 points, 5 per job requirement that overlaps the resume.
* Freshness: 20 points within 12 hours, down to 3 points after 7 days.

The four parts add up to at most 100 (the cap). Each score comes with its matched skills, missing skills and reasons.

### Consequences

* Good, because each score can be traced to the rules that produced it, and the UI shows the reasons.
* Good, because no outside service or key is needed.
* Good, because the weights sit in one file (`resume_job_portal/backend/src/services/matching/scoring.service.js`).
* Bad, because matching uses substrings, so short names match inside other words: "java" in "javascript", "git" in "digital", "api" in "capital" (observed).
* Bad, because the skill list has 28 entries, and skills outside the list are ignored.
* Bad, because the four parts can sum to 110 before the cap, so the cap can hide differences between the top matches.
* Bad, because the numbers are not checked by any test, and users may read a score as more accurate than it is.

### Confirmation

Read `resume_job_portal/backend/src/services/matching/scoring.service.js` for the weights and `resume_job_portal/backend/src/services/resume/parser.service.js` for the skill list. No automated test checks the scores (see the [RTM](../05-rtm/README.md)).

## Pros and Cons of the Options

### Embeddings or a language model

* Good, because synonyms and different wording would match (inferred).
* Bad, because it needs a model or an outside service, and it is less clear why a score is what it is (inferred). No such code exists in the repository.

### Keyword overlap only, with no weights

* Good, because it is the simplest option (inferred).
* Bad, because it has no freshness signal and no title signal (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `resume_job_portal/backend/src/services/matching/scoring.service.js`, `resume_job_portal/backend/src/services/matching/engine.service.js`, `resume_job_portal/backend/src/services/resume/parser.service.js`. The earliest git evidence is the first commit that added the scoring service, 2026-04-18. The original reasoning was not recorded; points marked (inferred) are reconstructed. Related risks: [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-07 and R-08.
