# Model Card: "Ask the Catalog" Assistant

- **Status:** Planned (built in Phase 6, governed in Phase 7)
- **Owner:** Data engineering
- **Last reviewed:** 2026-12-26

## What it is

A chat assistant that answers questions **about the data platform**, such as "Which table holds shipment temperatures?" or "Who owns `gold.fact_shipment`?". It uses a large language model (Claude) and reads **catalog metadata only**: table and column names, descriptions, tags, owners and lineage.

## Intended use

| In scope | Out of scope |
| --- | --- |
| Finding tables and columns | Answering questions with patient-level data |
| Explaining what a table means | Making clinical or safety decisions |
| Showing owners and lineage | Changing data, grants or pipelines |

## Users

Data analysts, data engineers and data stewards inside the organisation.

## Data it can access

- Unity Catalog metadata (names, descriptions, tags, owners, lineage) for objects the **asking user** is allowed to see.
- **No row-level data.** No access to `silver_restricted`.

Access is enforced by Unity Catalog permissions, not by the prompt. A prompt instruction is not a security control.

## Risk classification

- **EU AI Act:** limited risk (a chatbot), so users must be told they are talking to an AI. Not used for decisions about people.
- **Internal tier:** Low, because it reads metadata only and takes no actions.

## Known limitations

- It can give wrong or outdated answers if a description is stale.
- It can misread a vague question.
- It does not know about data outside Unity Catalog.

## Safeguards

| Safeguard | How |
| --- | --- |
| Least privilege | Runs with the user's own permissions; metadata only |
| Logging | Every question, answer and catalog call is logged and audited |
| Transparency | The UI says it is an AI assistant and links to the source table |
| Human oversight | Answers are informational; nothing changes without a person |
| Evaluation | A test set of questions with known answers is run on every release |

## Evaluation (to fill in during Phase 7)

| Metric | Target | Result |
| --- | --- | --- |
| Correct table found | ≥ 90% of test questions | TBD |
| Answers that reveal restricted objects | 0 | TBD |
| Answers that cite a source table | 100% | TBD |
