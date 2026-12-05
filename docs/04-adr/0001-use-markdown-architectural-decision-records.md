---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The stack, the data store, how the worker reuses backend code and the matching method are visible in the code, but the code does not say why they were chosen. How should decisions be recorded so they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code, and has a known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR, or with a status change on an old one. The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links to them. The checklist in [Docs as Code](../01-docs-as-code/README.md) asks reviewers to check this.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: commit `5a07fac` (2026-12-05), the first commit that added the ADR files. This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`, which made the same decision in another format. Decisions made before this ADR were backfilled in the same way; see the [ADR index](README.md). MADR: https://adr.github.io/madr/
