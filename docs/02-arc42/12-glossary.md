# 12. Glossary

Terms as they are used in this repository, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short file that records one decision. See [ADR index](../04-adr/README.md) |
| arc42 | The architecture documentation template used for [§1](01-introduction-and-goals.md) to [§12](12-glossary.md) |
| C4 model | The diagram set at four zoom levels, from system context to code. See [C4 model](../03-c4-model/README.md) |
| Dedupe key | A SHA-1 hash of the source, title, company, location and apply link, in lower case. Used to upsert jobs, so the same job is stored once |
| Freshness score | Up to 20 points, by job age: 20 within 12 hours, 16 within 48 hours, 10 within 96 hours, 6 within 7 days, and 3 after that |
| Ingest | Save a list of jobs through the API or the worker. Existing jobs with the same dedupe key are updated |
| Job | A stored job posting: title, company, location, salary, apply link, requirements and keywords |
| Keyword | A word from the resume text or the target title, up to 20 per profile. Words of 2 characters or fewer and common words are left out |
| MERN | MongoDB, Express, React, Node.js. The stack name used in the root README |
| Match | The stored score of one resume against one job. It holds the score parts, the skills and the reasons |
| Match score | The sum of the skill, title, requirement and freshness scores, capped at 100 |
| Mongoose | The MongoDB object modelling library used by the backend and the worker |
| Multer | Express middleware that receives the uploaded file and applies the type and size checks |
| Pipeline | One worker run: fetch the jobs, then rematch the latest resume |
| Profile | The short summary built from a resume: target title, skills, experience lines and keywords |
| Recommendation | A label with a message and a suggested time. Labels: "Apply now" (up to 12 hours old), "Apply today at best time" (up to 72 hours), "Apply soon" (older). The suggested time is now plus two hours |
| Rematch | Re-score the latest resume against all jobs and replace its matches |
| Requirement score | Up to 20 points, 5 per job requirement that overlaps the resume |
| Resume | An uploaded PDF or DOCX file, with its extracted text and its profile. Stored as a Resume document |
| RTM | Requirements traceability matrix. It links each requirement to its design, code and tests. See [RTM](../05-rtm/README.md) |
| Skill | A term from a fixed list of 28 names (for example React, SQL, Docker) that appears in the resume text |
| Skill score | Up to 45 points, 9 per matched skill |
| Source | A label for where a job came from. Only the value `sample` is used today |
| Target title | The job title that the profile aims at. Taken from a fixed list of title phrases in the text, or from the file name |
| Title score | 25 points when a job-title word appears in the target title text, 18 when a word matches exactly, and 6 otherwise |
| Upload folder | The folder `resume_job_portal/backend/uploads/` where uploaded resume files are kept |
| Worker | The Node.js process that runs the pipeline on a timer. See [§5](05-building-block-view.md) |
