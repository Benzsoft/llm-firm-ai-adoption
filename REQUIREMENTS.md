# Project requirements: Operational AI Adoption and Firm Performance

Version: 0.1 — specification, 2026-12-22. Implementation status: **not started**.

## Objective and user

Support an economics researcher who needs an auditable Python workflow to answer: **Do evidence-based measures of disclosed operational AI use contain information about subsequent operating performance beyond generic AI mentions?**

The portfolio reviewer should be able to inspect the evidence behind a variable, reproduce the main analysis and identify the limits of the conclusion. A dashboard is an inspection surface; the primary research products are validated measurements and economic evidence.

## Scope

Start with 30 nonfinancial US issuers, three industries and three complete fiscal years. Expand to approximately 300 issuers and five years only after the pilot passes the data and annotation gates. A future outcome must actually be observed before the corresponding predictor enters the analysis.

**Required LLM operation:** Classify corporate passages into operational_use, planned_use, ai_product, promotion, risk_discussion or unrelated; extract the business function, implementation timing and supporting quotation. Aggregate validated labels into firm-year measures.

**Primary outcome:** Next-fiscal-year operating margin, defined as operating income divided by revenue for comparable annual reporting periods.

**Out of scope for the MVP:** training a foundation model, claiming global coverage, production investment recommendations, automatic high-stakes decisions, fabricated results, and causal claims unsupported by an identification strategy. The current deliverable is a specification; application code is future work.

## Shared functional requirements

| ID | Capability | Requirement | Acceptance evidence |
| --- | --- | --- | --- |
| FR-01 | Versioned acquisition | Keep original inputs immutable. Record exact source URL, accession or dataset version, public-availability time, download time, usage terms and content checksum. Prefer bulk downloads and cache identical requests. | An output record can be traced to the exact input bytes and collection manifest; retries create no duplicate logical records. |
| FR-02 | Cleaning and joins | Normalize units, dates and identifiers; assert key uniqueness and join cardinality. Preserve missing, false, zero, not-applicable and abstained as different states. | Invalid units, duplicate keys or unexplained many-to-many joins fail loudly and produce an audit report. |
| FR-03 | Text evidence | Parse HTML first and PDF only when needed. Keep passage offsets, section labels and source identities. Preserve context necessary to interpret negation, dates and footnotes. | Every accepted label includes evidence that can be located in its stored source; source text is treated as data, never executable instructions. |
| FR-04 | LLM adapter | Implement a provider-neutral Python interface with JSON-schema validation, explicit model revision, bounded retries, cache, timeout, token accounting and abstention. LLMs return labels, extracted values and brief evidence explanations, not hidden reasoning. | Malformed outputs are rejected; repeated identical requests reuse cache; missing evidence cannot silently become a positive label. |
| FR-05 | Human validation | Use a written labeling rubric, held-out annotations and independent double-coding. Keep prompt-development examples separate from final test examples and record adjudication. | Report class-level errors, sample design and inter-annotator disagreement; evaluate with human-verified references, not solely another LLM. |
| FR-06 | Economic analysis | Implement the prespecified primary outcome, comparators, sample exclusions and uncertainty calculations. Distinguish descriptive estimation, prediction, simulation and causal inference. | Each table declares unit, denominator, sample period, missingness, uncertainty method and whether the result is causal, predictive or descriptive. |
| FR-07 | Reproduction | Create a configuration-driven Python pipeline with stage outputs, seeds, frozen manifests and saved model responses. Lock the tested environment after implementing a working vertical slice. | A clean environment can rebuild the final tables from the frozen permissible inputs without editing notebook cells manually. |
| FR-08 | Research outputs | Export tidy Parquet/CSV tables, figures, an annotation report, a model/data card and a source-linked inspection app. Keep large or restricted data out of Git. | Every plotted result links to an analysis table and run manifest; no synthetic fixture is presented as empirical evidence. |

## Project-specific requirements

| ID | Capability | Requirement | Acceptance evidence |
| --- | --- | --- | --- |
| P1-01 | Ingest | Download an issuer manifest and filings with declared identity, cache and accession-level deduplication. | Re-running ingestion creates no duplicate accession records; original text and timestamps remain recoverable. |
| P1-02 | Extract | Preserve section and passage offsets; identify passages without excluding negative/no-AI examples. | A reviewer can open every cited passage and reproduce its exact text. |
| P1-03 | Measure | Create disjoint primary labels plus business-function attributes; explicitly separate planned and implemented use. | A held-out labeled benchmark reports class metrics and unsupported labels, including promotion/operation confusion. |
| P1-04 | Link | Join CIK and fiscal periods to annual financial facts; normalize units and retain source filing. | All joins have declared cardinality; unexplained many-to-many joins stop the pipeline. |
| P1-05 | Analyze | Build panel regressions and descriptive event plots with prespecified outcomes. | Results reproduce from the frozen panel and include coverage, sample losses and uncertainty. |
| P1-06 | Inspect | Build a Streamlit firm-year explorer with passages, labels and financial definitions. | Each displayed measure has a source link and reports missingness. |

## Nonfunctional requirements

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| NF-01 | Python 3.11/3.12 implementation; no required proprietary econometrics software | A tested environment lock and supported-platform note accompany the first implementation release |
| NF-02 | Every network call has timeout, cache and bounded retries; SEC rate limited conservatively to 2 requests/second by default and always below its current shared limit | Mocked tests cover backoff, interrupted downloads and cache reuse; logs include rates without credentials |
| NF-03 | No credentials in code, Git, model prompts or result artifacts | Environment variables or a secret store; examples remain blank |
| NF-04 | Explicit API-call and token budgets; no paid execution by default | Budget checks happen before requests; usage ledger reports retries and failures as costs |
| NF-05 | Deterministic non-LLM stages; model responses cached with model revision and parameters | Same frozen inputs reproduce the analytical dataset; rerun differences in stochastic inference are reported |
| NF-06 | Idempotent stages and atomic outputs | Failed stages cannot replace a valid finished artifact with a partial file |
| NF-07 | Raw/large/restricted inputs stay outside Git; release manifests and permitted derived data | Data-access and redistribution review is documented per source |
| NF-08 | Test transformations that affect results: units, dates, joins, missingness, temporal leakage and calculations | Meaningful unit/integration fixtures and a small manually reconciled vertical slice pass before scaling |
| NF-09 | Nulls, abstention and failures remain visible in coverage denominators | A coverage table accounts for every eligible input record |

## Proposed module boundaries

These modules are planned and do not yet exist.

| Module | Input | Output |
| --- | --- | --- |
| `ingest` | Source manifest, identity and cache settings | Immutable input snapshots and acquisition log |
| `parse` | Documents and source metadata | Identified records and passages |
| `llm` | Passages, prompt version and model settings | Schema-validated annotations or explicit failures |
| `validate` | Annotations and human reference labels | Error, agreement and coverage reports |
| `dataset` | Clean records and validated annotations | Analysis-ready table plus exclusions ledger |
| `analysis` | Frozen table and prespecified design | Estimates, diagnostics and simulation outputs |
| `report` | Analysis artifacts | Tables, figures and paper-ready exports |
| `app` | Read-only artifacts | Evidence inspection interface |

## Release acceptance

- [ ] Complete the pilot feasibility gate: Continue only if at least 25 pilot firms have comparable consecutive annual outcome observations and enough operational-use positives for validation. If positives are rare, broaden the sampling frame without selecting on financial results; otherwise release a measurement benchmark rather than claim an economic effect.
- [ ] Validate the gold-standard sample described in [EVALUATION.md](docs/EVALUATION.md).
- [ ] Run every prespecified baseline and report failures as well as successes.
- [ ] Reproduce the primary analysis without undisclosed manual edits.
- [ ] Publish provenance, sample exclusions, limitations and the exact model/environment versions.
- [ ] Include a paper draft with real results or clearly label it as a preregistered design; never fill results with invented numbers.
- [ ] Inspect dashboard source links and ensure they correspond to the evaluated records.

## Non-promises

No minimum economic effect, publication acceptance, forecasting gain or statistically significant result is promised. Quality thresholds should be fixed after the pilot and before opening the held-out evaluation set. A failed data gate leads to a documented narrower study rather than an unsupported claim.
