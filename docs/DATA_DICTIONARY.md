# Data dictionary and provenance

This is a planned schema; field names may be refined after the pilot. Record all changes in a versioned migration note.

## Analysis unit

Firm-fiscal-year; passages nested within filing and issuer.

## Project fields

| Field | Type | Definition / constraint |
| --- | --- | --- |
| cik | string | Stable issuer identifier; preserve leading zeros |
| fiscal_year | integer | Issuer fiscal year, not filing calendar year |
| accession | string | Unique source filing identifier |
| accepted_at | UTC datetime | Public availability cutoff |
| passage_id | string | Accession plus deterministic section/chunk identity |
| label | enum | One of the six classification labels or abstain |
| operational_share | nullable float | Share under a declared passage denominator; not actual adoption intensity |
| revenue | nullable decimal | Annual revenue in reported currency, normalized scale |
| operating_income | nullable decimal | Comparable annual operating-income fact |
| outcome_available_at | nullable UTC datetime | Publication time of the future outcome |

## Common source/annotation fields

| Field | Type | Meaning |
| --- | --- | --- |
| source_id | string | Stable source record identity, independent of local path |
| source_url | URI | Exact public source or authorized data endpoint |
| available_at | UTC datetime or explicit unknown | When the information became publicly available; not download time |
| downloaded_at | UTC datetime | Acquisition timestamp |
| source_version | string | Filing accession, database release or archive version |
| content_checksum | string | Integrity identifier for the stored snapshot |
| passage_id | string | Source and deterministic passage locator |
| start_offset / end_offset | integer | Offsets into the preserved source representation |
| label | enum | Task label or explicit abstention |
| evidence | list | Source ID, passage ID and exact supporting quotation |
| attributes | object | Project-specific extracted terms defined above; version and validate before production |
| model_id / model_revision | string | Actual model and immutable revision when available |
| prompt_version | string | Versioned prompt identifier |
| run_id | string | Execution configuration and manifest identifier |
| review_status | enum | unreviewed / accepted / corrected / rejected |

## Storage conventions

- Raw snapshots: local `data/raw/`, immutable and excluded from Git.
- Intermediate tables: local `data/interim/`, typed Parquet with schema version.
- Analysis tables: local `data/processed/`, frozen manifest and explicit primary key.
- Model-response cache: local `data/cache/`, configuration/model-version aware, excluded from Git.
- Outputs: local `outputs/`, reproducible tables, figures and run manifests; publish only reviewed artifacts.
- Human reference labels: separate development/test splits with an adjudication ledger; publish only when source terms permit.

## Join and missingness rules

Identifiers are strings, with no silent removal of leading zeros. Specify whether each join is one-to-one, one-to-many or many-to-one and report unmatched rows. Null means unknown/missing; false and zero are observed values. Absence of a disclosure is not automatically absence of the economic condition. Keep `abstain`, `not_applicable`, `parse_failure` and `source_unavailable` distinguishable in quality reports.

Dates use ISO 8601 and explicit time zones. Store original and normalized monetary/rate units together. Preserve original publication versions; a later amendment cannot retroactively supply a historical predictor. Never merge current labels into historical outcomes without a defensible availability date.

## Data sources

| Source | Access / limitations |
| --- | --- |
| [SEC EDGAR annual reports](https://www.sec.gov/search-filings) | Public filings; collect accession, CIK, acceptance timestamp, fiscal period and original text. Employee counts require filing extraction and may be unavailable. |
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) | Public numeric statements. Reconcile US-GAAP tags, units, fiscal periods and amendments; do not duplicate annual facts repeated in later filings. |

Public availability does not automatically grant unrestricted redistribution. Publish download manifests, allowed small examples and derived measurements as permitted by each source. Use synthetic fixtures only for functional tests and mark them explicitly as synthetic.
