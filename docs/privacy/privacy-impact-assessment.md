# Privacy Impact Assessment (PIA): Clinical Supply Lakehouse

- **Status:** Draft. Updated as each phase adds data or features.
- **Owner:** Data engineering
- **Last reviewed:** 2026-12-26

> This project uses **synthetic data only**. The PIA is written as if the data were real, to show how a regulated platform would be assessed. It is a portfolio exercise, not legal advice.

## 1. What the system does

The lakehouse collects clinical-trial supply data (sites, drug-kit shipments, adverse-event reports and enrolled patients), cleans it, and publishes Gold tables for supply-risk reporting and safety monitoring.

## 2. Personal data inventory

| Dataset | Personal data | Sensitivity | Why it is needed |
| --- | --- | --- | --- |
| `patients` | Full name, email, date of birth, sex, site, trial | **High** (PII + health context) | Link adverse events to a trial participant |
| `adverse_events` | Patient ID, severity, seriousness, report date | **High** (health information) | Safety monitoring |
| `shipments` | None (site-level only) | Low | Supply planning |
| `sites` | None (organisation-level only) | Low | Supply planning |

## 3. Applicable privacy laws (if the data were real)

| Law | Applies when | What it means here |
| --- | --- | --- |
| PIPEDA (Canada) | Personal data handled in commercial activity | Consent, limited collection, safeguards, access rights |
| PHIPA (Ontario) | Personal health information at Ontario sites | Strict rules on use and disclosure of health data |
| HIPAA (US) | US sites or US covered entities | Minimum necessary use, de-identification standards |
| GDPR (EU) | EU sites or EU participants | Lawful basis, data minimisation, right to erasure, DPIA for health data |

## 4. Privacy principles and how the platform meets them

| Principle | Control in this project | Phase |
| --- | --- | --- |
| **Data minimisation** | Gold tables never contain names, emails or dates of birth | 4 |
| **Purpose limitation** | Each Gold table has a contract that states its consumers | 1, 4 |
| **Pseudonymisation** | Patient IDs are replaced with HMAC tokens (`src/clinical_supply/pii.py`); the salt lives in a secret store | 1, 3 |
| **Access control** | PII lives only in `silver_restricted`; group-based grants; ABAC column masks for analysts | 3, 5 |
| **Classification** | PII/PHI columns tagged in Unity Catalog before they reach Silver | 5 |
| **Retention** | Raw patient data kept for a defined period, then deleted with Delta deletion vectors + `VACUUM` | 5 |
| **Right to erasure** | A tested delete procedure that removes a patient from every layer | 5 |
| **Accountability** | Audit queries on system tables show who accessed patient data | 5 |

## 5. Risks and mitigations

| # | Risk | Likelihood | Impact | Mitigation | Residual |
| --- | --- | --- | --- | --- | --- |
| P1 | Analysts see patient names or emails | Medium | High | Column masks + restricted schema | Low |
| P2 | Re-identification from date of birth + site + sex | Medium | High | Gold uses age bands, not dates of birth | Low |
| P3 | Pseudonymisation salt leaks | Low | High | Salt in Key Vault / UC secret; never in code; secret scanning in CI | Low |
| P4 | Deleted patient data survives in old Delta versions | Medium | Medium | `VACUUM` after deletes; retention window documented | Low |
| P5 | AI assistant exposes PII in answers | Medium | High | Assistant reads metadata only, through granted permissions (see `docs/ai/`) | Low |

## 6. Open questions

- What retention period would the sponsor require for raw patient records?
- Should age bands be 5 or 10 years wide in Gold?
