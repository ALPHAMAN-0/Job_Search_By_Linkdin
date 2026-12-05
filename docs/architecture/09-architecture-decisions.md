# 9. Architecture decisions

Each decision has its own file in [../adr/](../adr/README.md). The ADRs marked "Backfilled" were
reconstructed from the code on 2026-12-05. Their original decision dates are not known.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](../adr/0002-javascript-express-react-stack.md) | Use JavaScript with Express, React and Vite | accepted | unknown |
| [0003](../adr/0003-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | unknown |
| [0004](../adr/0004-worker-reuses-backend-code.md) | The worker reuses backend code by relative import | accepted | unknown |
| [0005](../adr/0005-rule-based-matching.md) | Score matches with fixed, explainable rules | accepted | unknown |

Decisions noted in [§4](04-solution-strategy.md) that have no ADR yet: the single top-level state
component on the front end, and the REST-style route layout with one api prefix per resource.
