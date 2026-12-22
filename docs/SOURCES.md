# Sources and reading list

Prepared 2026-12-22. These are primary-source entry points, not an exhaustive literature review. Verify current terms, schema versions and model documentation at implementation time. Public pages were identified during design; no complete corpus has been downloaded or validated here.

## Data and scope

| Source | Access / limitations |
| --- | --- |
| [SEC EDGAR annual reports](https://www.sec.gov/search-filings) | Public filings; collect accession, CIK, acceptance timestamp, fiscal period and original text. Employee counts require filing extraction and may be unavailable. |
| [SEC Financial Statement Data Sets](https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets) | Public numeric statements. Reconcile US-GAAP tags, units, fiscal periods and amendments; do not duplicate annual facts repeated in later filings. |

## Related research to review before claiming novelty

| Work | How to use it |
| --- | --- |
| [Large Language Models: An Applied Econometric Framework](https://www.nber.org/papers/w33344) | Measurement error and training leakage are design issues; verify the latest accessible version before implementation. |
| [Natural Language Processing and Innovation Research](https://www.nber.org/papers/w33821) | Map the proposed adoption taxonomy against existing text-based innovation measures. |

## Python and acquisition documentation

- [SEC automated access and fair-use guidance](https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data)
- [Python documentation](https://docs.python.org/3/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [DuckDB Python client](https://duckdb.org/docs/stable/clients/python/overview)
- [statsmodels](https://www.statsmodels.org/stable/index.html)
- [scikit-learn model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [Sentence Transformers](https://sbert.net/)
- [Streamlit documentation](https://docs.streamlit.io/)

The SEC access page currently states a maximum of 10 requests/second and requires a declared User-Agent. This design uses a conservative default of 2 requests/second across a shared collector, caching, retries and bulk downloads. Recheck the rule before running; do not work around access denials.

The dependency list is an initial Python environment proposal. Resolve and test compatible versions for the selected platform, then commit a reproducible lockfile with the first implementation release. Do not cite the dependency proposal as evidence that a full installation or application test has already passed.
