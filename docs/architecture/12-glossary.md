# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Resume | An uploaded PDF or DOCX file, with its extracted text and profile. Stored as a Resume document |
| Profile | The short summary built from a resume: target title, skills, experience lines and keywords |
| Target title | The job title the profile is aimed at. Taken from a fixed list of title hints in the text, or from the file name |
| Skill | A term from a fixed list of 28 names (for example React, SQL, Docker) found in the text |
| Keyword | A longer list of words from the resume text, up to 20 per profile |
| Job | A stored job posting: title, company, location, salary, apply link, requirements |
| Source | A label for where a job came from. Only the value sample is used today |
| Dedupe key | A SHA-1 hash of source, title, company, location and apply link. Used to upsert jobs |
| Ingest | Save a list of jobs through the API or the worker. Existing jobs with the same dedupe key are updated |
| Match | The stored score of one resume against one job. Holds the score parts, skills and reasons |
| Match score | Sum of skill, title, requirement and freshness scores, capped at 100 |
| Skill score | Up to 45 points, 9 per matched skill |
| Title score | 25 points for a full title match, 18 for a shared word, 6 otherwise |
| Requirement score | Up to 20 points, 5 per job requirement that overlaps the resume |
| Freshness score | 20 points within 12 hours, down to 3 points after 7 days |
| Recommendation | A label (Apply now, Apply today at best time, Apply soon) with a message and a suggested time |
| Rematch | Re-score the latest resume against all jobs and replace its matches |
| Pipeline | The worker run: fetch jobs, then rematch the latest resume |
| arc42 | The architecture documentation template used in [§1](01-introduction-and-goals.md) to [§12](12-glossary.md) |
| ADR | Architecture Decision Record. A short file that records one decision |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests |
| MERN | MongoDB, Express, React, Node.js. The stack name used in the root README |
| Mongoose | The MongoDB object modelling library used by the backend and worker |
| Vite | The build tool and dev server for the frontend |
| Nodemon | A tool that restarts the backend when files change, used in the dev script |
| Multer | Express middleware that receives the uploaded file |
