# Operational AI Adoption and Firm Performance

**Python research specification | Applied microeconomics / corporate finance | Project 1 of 7**

> Status: research design and implementation requirements only. The data pipeline, LLM integrations, dashboard and empirical analyses are **not implemented yet**. No findings, performance scores, trained models or publication claims are asserted.

## Research question

Do evidence-based measures of disclosed operational AI use contain information about subsequent operating performance beyond generic AI mentions?

**Economic mechanism:** Operational AI may change production costs and organizational efficiency, while promotional discussion may reflect investor communication rather than operational change.

## Review and internship relevance

Keep and strengthen. The LLM must distinguish disclosed implementation from plans, product marketing and risk discussion. A count of AI mentions is an inadequate main measure. This is the preferred applied-microeconomics starting project.

This project is designed to demonstrate large-dataset preparation, LLM-based text measurement, Python analysis and scientific writing. The current scope is primarily US public data; it does not claim global representativeness. A cross-country extension would require comparable data and a revised design.

## What the LLM contributes

Classify corporate passages into operational_use, planned_use, ai_product, promotion, risk_discussion or unrelated; extract the business function, implementation timing and supporting quotation. Aggregate validated labels into firm-year measures.

**Candidate paper contribution:** A reproducible measurement comparison: determine whether separating implementation disclosures from publicity changes the estimated relationship between AI disclosure and firm outcomes. Novelty remains conditional on a focused literature review.

**Working paper title:** *Beyond AI Mentions: Operational Disclosures and Subsequent Firm Performance*

## Feasible starting scope

Start with 30 nonfinancial US issuers, three industries and three complete fiscal years. Expand to approximately 300 issuers and five years only after the pilot passes the data and annotation gates. A future outcome must actually be observed before the corresponding predictor enters the analysis.

- **Unit of analysis:** Firm-fiscal-year; passages nested within filing and issuer.
- **Primary outcome:** Next-fiscal-year operating margin, defined as operating income divided by revenue for comparable annual reporting periods.
- **Secondary outcomes:** Revenue growth, capital expenditure intensity and revenue per employee when employee coverage is adequate; revenue per employee is not total factor productivity.
- **Estimated effort:** 6-8 weeks for an implementation pilot at roughly 15-20 hours/week; a publishable paper requires additional validation and revision.
- **First implementation task:** Select 30 issuers using a documented industry-based rule and manually inspect five filings before designing the parser.

## Data

| Source | Access / limitations |
| --- | --- |
| [SEC EDGAR annual reports](https://www.sec.gov/search-filings) | Public filings; collect accession, CIK, acceptance timestamp, fiscal period and original text. Employee counts require filing extraction and may be unavailable. |
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) | Public numeric statements. Reconcile US-GAAP tags, units, fiscal periods and amendments; do not duplicate annual facts repeated in later filings. |

Public sources have been identified, but dataset coverage and a working end-to-end download have not yet been audited in this repository. No restricted administrative dataset or paid commercial database is assumed for the MVP. Human annotation and compute still have costs.

## Planned Python workflow

```mermaid
flowchart TD
    A["Source snapshots"] --> B["Clean and link records"]
    B --> C["LLM extraction with evidence"]
    C --> D["Human validation"]
    D --> E["Economic analysis"]
    E --> F["Tables, paper and inspection app"]
```

| Layer | Python tools | Purpose |
| --- | --- | --- |
| Acquisition and parsing | httpx, BeautifulSoup, lxml, pdfplumber | Cached source collection and document parsing |
| Data | pandas, PyArrow, DuckDB | Tables, joins, Parquet storage and local analytical queries |
| LLM integration | httpx, Pydantic; optional Transformers | Provider-neutral inference and structured outputs |
| Retrieval | scikit-learn; optional Sentence Transformers | Keyword/TF-IDF baseline and embedding comparison |
| Economics and evaluation | NumPy, SciPy, statsmodels, scikit-learn, linearmodels | Estimation, uncertainty and project-specific analysis |
| Reporting | matplotlib, Streamlit | Reproducible figures and evidence inspection |

Python 3.11 or 3.12 is the initial target. A laptop with roughly 16 GB RAM is a reasonable pilot starting point when inference is hosted and files are processed in chunks; this is a planning estimate, not a benchmark. Local large-model inference has model-specific memory/GPU requirements. No model training from scratch is required.

## Repository contents

| File | Purpose |
| --- | --- |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Functional requirements, acceptance criteria, scope and constraints |
| [docs/RESEARCH_DESIGN.md](docs/RESEARCH_DESIGN.md) | Hypotheses, estimands, methods, validity threats and paper outline |
| [docs/DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md) | Planned schemas, units, identities and provenance |
| [docs/EVALUATION.md](docs/EVALUATION.md) | Gold-standard annotation, baselines and evaluation protocol |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Milestones and go/no-go criteria |
| [docs/SOURCES.md](docs/SOURCES.md) | Data, methods literature and Python documentation |
| [prompts/extract.md](prompts/extract.md) | Draft evidence-grounded task prompt |
| [schemas/annotation.schema.json](schemas/annotation.schema.json) | Common annotation interchange schema |
| [configs/pilot.json](configs/pilot.json) | Pilot settings; configuration specification, not an executable runner |
| [requirements.txt](requirements.txt) | Proposed base Python dependencies |
| [requirements-llm.txt](requirements-llm.txt) | Optional local-model and embedding dependencies |
| [.env.example](.env.example) | Empty credential/configuration placeholders |

## Preparing a development environment

```bash
git clone https://github.com/Benzsoft/llm-firm-ai-adoption.git
cd llm-firm-ai-adoption
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

On Windows, activate with `.venv\Scripts\Activate.ps1`. Optional local models/embeddings use `python -m pip install -r requirements-llm.txt`; they can require substantial downloads. Dependencies are proposed ranges, not a tested lockfile. The commands above prepare an environment only; no application or analysis command exists yet. Implementation should begin with [the roadmap](docs/ROADMAP.md).

## Evaluation and limits

- Passage macro-F1 and class-specific precision/recall
- Evidence support precision and abstention coverage
- Agreement of firm rankings across prompts/models
- Coefficient stability and confidence intervals across measurement methods

**Feasibility gate:** Continue only if at least 25 pilot firms have comparable consecutive annual outcome observations and enough operational-use positives for validation. If positives are rare, broaden the sampling frame without selecting on financial results; otherwise release a measurement benchmark rather than claim an economic effect.

- Disclosed AI use is not verified adoption, and omitted disclosures do not establish non-adoption.
- Revenue per employee can rise through outsourcing or composition changes, not efficiency.
- Accounting tag differences, fiscal-year changes and restatements can generate artificial outcome movements.

Publication potential is conditional on a demonstrable contribution and honest evaluation. Negative/null results are valid; never tune the sample to force the proposed hypothesis. Data and source documents retain their original terms. No license grant is added in this initial specification; choose a code license before a software release.
