# AI Risk Register

- **Owner:** Data engineering
- **Last reviewed:** 2026-12-26
- **Frameworks:** NIST AI RMF (Govern, Map, Measure, Manage), EU AI Act risk tiers, ISO/IEC 42001

## AI use inventory

| ID | AI system | Purpose | EU AI Act tier | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| AI-1 | "Ask the Catalog" assistant ([model card](model-card-catalog-assistant.md)) | Help users find and understand tables | Limited | Data engineering | Planned |
| AI-2 | Claude as a coding assistant | Speed up writing code, tests and docs | Minimal (internal tool) | Repo owner | In use |

## Risks

Score = likelihood × impact, each from 1 (low) to 3 (high).

| # | System | Risk | NIST AI RMF | L | I | Score | Control | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | AI-1 | Reveals names of restricted tables or PII | Manage | 2 | 3 | 6 | Runs with the user's own UC permissions; metadata only; red-team test set | Data eng |
| R2 | AI-1 | Wrong answer leads to the wrong table being used | Measure | 2 | 2 | 4 | Always cites the source table; evaluation set on each release | Data eng |
| R3 | AI-1 | Prompt injection through a table description | Manage | 2 | 2 | 4 | Descriptions treated as data; assistant takes no actions | Data eng |
| R4 | AI-1 | No record of what was asked or answered | Govern | 1 | 2 | 2 | Every call logged; reviewed in audit queries | Data eng |
| R5 | AI-2 | AI-written code adds a bug or a security hole | Manage | 2 | 2 | 4 | All changes go through pull requests, tests, linting and secret scanning | Repo owner |
| R6 | AI-2 | Secrets or real data pasted into the AI tool | Govern | 1 | 3 | 3 | Synthetic data only; secrets never in the repo | Repo owner |

## Review cadence

- Review this register at the end of every phase.
- Add a new row before any new AI feature is built.
