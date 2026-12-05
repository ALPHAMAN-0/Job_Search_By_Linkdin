# C4 Level 4: Code, the stored entities

This level shows the three entities the database stores, with only the fields the Mongoose schemas define. It is for developers who change the data model. The `Resume` document also keeps the stored file path and the full extracted text, which are not personal data in the schema but are sensitive in practice (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), risk R-02).

```mermaid
classDiagram
    class Resume {
        +string originalName
        +string storedName
        +string mimeType
        +number size
        +string filePath
        +string extractedText
        +Profile profile
        +Date parsedAt
        +Date uploadedAt
    }
    class Profile {
        +string targetTitle
        +string[] skills
        +string[] experience
        +string[] keywords
    }
    class Job {
        +string dedupeKey
        +string source
        +string title
        +string company
        +string location
        +boolean remote
        +Date postedAt
        +Salary salary
        +string applyLink
        +string[] requirements
        +string[] keywords
        +Date fetchedAt
    }
    class Match {
        +number matchScore
        +string[] matchedSkills
        +string[] missingSkills
        +string[] reasons
        +number skillScore
        +number titleScore
        +number requirementScore
        +number freshnessScore
        +Recommendation recommendation
        +Date rankedAt
    }
    Resume "1" *-- "1" Profile : has
    Resume "1" --> "*" Match : scored in
    Job "1" --> "*" Match : scored in
```

## Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Resume | Entity | Mongoose schema | `resume_job_portal/backend/src/models/Resume.js` | One uploaded file with its extracted text and profile |
| Job | Entity | Mongoose schema | `resume_job_portal/backend/src/models/Job.js` | One stored job posting. Unique on `dedupeKey` |
| Match | Entity | Mongoose schema | `resume_job_portal/backend/src/models/Match.js` | The score of one resume against one job. Unique on the resume and job pair |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Resume | Match | One resume has many matches, one per stored job | `resumeId` reference |
| Job | Match | One job has many matches, one per resume | `jobId` reference |

**Evidence:** `resume_job_portal/backend/src/models/Resume.js`, `resume_job_portal/backend/src/models/Job.js`, `resume_job_portal/backend/src/models/Match.js`
