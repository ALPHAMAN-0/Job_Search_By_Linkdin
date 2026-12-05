# 9. Architecture decisions

Each decision has its own file in [../04-adr/](../04-adr/README.md), in the MADR format. ADR-0001 records the decision to use this format. ADRs 0002 to 0006 were backfilled from the code on 2026-12-05 and converted on 2026-12-06. Their dates are the earliest git evidence for each decision, and the original decision dates are not known.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-javascript-express-react-stack.md) | Use JavaScript with Express 5, React 19 and Vite 7 | accepted | 2026-04-18 |
| [0003](../04-adr/0003-mongodb-with-mongoose.md) | Store data in MongoDB through Mongoose | accepted | 2026-04-18 |
| [0004](../04-adr/0004-worker-reuses-backend-code.md) | The worker reuses backend code by relative import | accepted | 2026-04-18 |
| [0005](../04-adr/0005-rule-based-matching.md) | Score matches with fixed, explainable rules | accepted | 2026-04-18 |
| [0006](../04-adr/0006-timer-driven-worker-without-broker.md) | Refresh jobs on an in-process timer in a separate worker | accepted | 2026-04-18 |

Decisions noted in [§4](04-solution-strategy.md) that have no ADR: the single top-level state component on the front end, and the REST-style route layout with one prefix per resource. They are small and follow from the code layout, so they are not recorded as ADRs.
