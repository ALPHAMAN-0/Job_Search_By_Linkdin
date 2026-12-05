# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is
unknown; 2026-12-05 is the date this record was first written.

## Context
The app has several structural choices that are not explained in the code: the stack, the data
store, how the worker reuses backend code, and the matching method. The root `README.md` and
the notes at the root of the repo describe the system but do not record why choices were made.
A reader cannot tell which choices were deliberate and which were incidental.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`, one file per decision,
numbered in order, using the template in `docs/adr/template.md`.

## Alternatives Considered
### Alternative 1: Keep decisions in the README or the root notes
- **Pros**: One place. No new folder.
- **Cons**: Mixed with setup and feature text. Hard to find a single decision. Hard to supersede.
- **Why not**: The root notes are already long and do not follow a decision format (observed).

### Alternative 2: Use a wiki or an external tool
- **Pros**: Rich editing and search.
- **Cons**: Not in the repo, so it drifts from the code. Not reviewed in pull requests.
- **Why not**: The docs-as-code rule in `docs/README.md` keeps docs in the same pull request as the code (inferred).

## Consequences
### Positive
- Each decision is visible, reviewable and linked from the arc42 docs.
- Superseding is explicit, so history is kept.

### Negative
- Authors must write a file for each new decision.
- Backfilled ADRs carry unknown dates and rely on reading the code.

### Risks
- ADRs can become stale if code changes and no one writes a new ADR. The rule in `docs/README.md` is the check.
