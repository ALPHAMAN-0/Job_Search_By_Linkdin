# Job_Search_By_Linkdin documentation

Last reviewed: 2026-12-05. Written from the code as it was on that date.

The app lives in `resume_job_portal/`. These docs describe it.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, 12 sections, one file per section |
| [adr/](adr/README.md) | Architecture Decision Records. Each file records one decision |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, tests, status |

Other notes at the repo root (`README.md`, `ARCHITECTURE.md`, `CLAUDE.md`) predate this folder.
The three empty files under `resume_job_portal/docs/` (architecture, API contract and MVP roadmap)
are also empty. This folder does not change them.

## Docs as code

These rules apply to this repository:

1. Docs live in the repo next to the code. They are plain Markdown.
2. Diagrams are Mermaid, written in the Markdown files. They render on GitHub.
3. A change to the code that changes behaviour, structure or configuration updates the docs
   in the same pull request.
4. A new architectural decision gets a new ADR. Do not rewrite an accepted ADR. Mark it
   superseded and write a new one that replaces it.
5. Every new requirement gets a row in the requirements traceability matrix.
6. Do not write secrets, personal data or real environment variable values into docs.
   Name the variables only.
7. Mark anything inferred rather than read from the code as `(inferred)`.

## Related files

- Project overview: [README.md](../README.md)
- Older architecture notes at the repo root: [ARCHITECTURE.md](../ARCHITECTURE.md)
