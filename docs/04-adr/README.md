# Architecture Decision Records

This folder records the significant technical decisions of the Job_Search_By_Linkdin portal in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-javascript-express-react-stack.md) | Use JavaScript with Express 5, React 19 and Vite 7 | accepted | 2026-04-18 |
| [0003](0003-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | 2026-04-18 |
| [0004](0004-worker-reuses-backend-code.md) | The worker reuses backend code by relative import | accepted | 2026-04-18 |
| [0005](0005-rule-based-matching.md) | Score matches with fixed, explainable rules | accepted | 2026-04-18 |
| [0006](0006-timer-driven-worker-without-broker.md) | Refresh jobs on an in-process timer in a separate worker | accepted | 2026-04-18 |

ADRs 0002 to 0006 were backfilled from the code. Their dates are the earliest git evidence for the decision; the original decision dates are not known.

Rules: never rewrite an accepted ADR. To change a decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Use [template.md](template.md) for new records.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed` and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change is merged, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
