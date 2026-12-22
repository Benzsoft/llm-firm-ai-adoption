# Research design

## Question, mechanism and unit

Do evidence-based measures of disclosed operational AI use contain information about subsequent operating performance beyond generic AI mentions?

Operational AI may change production costs and organizational efficiency, while promotional discussion may reflect investor communication rather than operational change.

Unit: **Firm-fiscal-year; passages nested within filing and issuer**.

Primary outcome: **Next-fiscal-year operating margin, defined as operating income divided by revenue for comparable annual reporting periods**.

Secondary outcomes: Revenue growth, capital expenditure intensity and revenue per employee when employee coverage is adequate; revenue per employee is not total factor productivity.

## Testable hypotheses

- Operational-use disclosure has incremental association with subsequent margins after controlling for prior performance and generic mentions.
- Associations differ across business functions and sectors; direction and significance are not assumed.

These are hypotheses, not findings. Register primary definitions and any confirmatory analysis before inspecting its final outcomes; label subsequent exploration separately.

## Estimation and design

- Estimate a descriptive firm panel: margin at t+1 as a function of operational-disclosure share at t, generic AI mention intensity, lagged outcome, log assets, leverage, firm effects and industry-by-year effects when sample size permits.
- Use firm-clustered uncertainty and sensitivity checks for the number of clusters. Bootstrap the annotation and aggregation stage as well as the outcome model.
- Plot outcomes around first operational disclosure as a descriptive event study. Adoption and disclosure timing are endogenous; fixed effects or matching alone do not identify an AI treatment effect.
- Compare human-only estimates on a probability validation subsample with LLM plug-in estimates; quantify classification-induced changes rather than treating model labels as observed truth.

## Comparison designs

- Keyword counts normalized by filing length
- TF-IDF plus logistic regression for passage labels
- Human-coded validation sample
- LLM structured labels with and without evidence retrieval

Retain simple baselines even if an LLM performs worse. Report sample alignment and computational budgets for fair comparison. Correct arithmetic in Python; do not ask an LLM to invent missing economic observations or calculate the final regression.

## Contribution and novelty audit

A reproducible measurement comparison: determine whether separating implementation disclosures from publicity changes the estimated relationship between AI disclosure and firm outcomes. Novelty remains conditional on a focused literature review.

Before implementation, review at least 10 closely related papers and record their question, data, method, identification, result and limitations in a literature matrix. The sources in [SOURCES.md](SOURCES.md) are starting points, not an exhaustive review or certification of novelty. Identify the specific difference in economic question or validated measurement, not simply the use of a newer model.

## Validity threats

- Disclosed AI use is not verified adoption, and omitted disclosures do not establish non-adoption.
- Revenue per employee can rise through outsourcing or composition changes, not efficiency.
- Accounting tag differences, fiscal-year changes and restatements can generate artificial outcome movements.

Separate model-measurement error from economic sampling uncertainty. Use a probability validation subsample or explicitly weighted validation design when estimating population error; rare-class enrichment alone is not representative. Propagate uncertainty through aggregation and analysis where practical and report human-only sensitivity results.

For historical forecasting, document the model's training cutoff and the public availability of every feature. A chronological train/test split is necessary but does not eliminate knowledge already present in model weights. A frozen-model prospective evaluation is the strongest practical fallback when training data are unknown.

## Paper outline

Working title: **Beyond AI Mentions: Operational Disclosures and Subsequent Firm Performance**

1. Introduction: economic problem, mechanism, contribution and scope.
2. Related work: closest economics and text-as-data papers, including differences from this design.
3. Data: sampling, source coverage, joins, timing, exclusions and access.
4. LLM measurement: taxonomy, prompts, model versions, human validation, cost and errors.
5. Empirical strategy: estimand, assumptions, baselines and uncertainty.
6. Results: primary outcome, comparison methods, economic magnitude and null findings when applicable.
7. Robustness: prompt/model sensitivity, missingness, alternative definitions and leakage checks.
8. Discussion: economic interpretation, limits, generalizability and next research steps.
9. Reproducibility appendix: code version, manifests, configurations, data dictionary and annotation rubric.

## Planned tables and figures

- Sample-flow and coverage table, including missing/abstained observations.
- Human-label agreement and LLM confusion/extraction-error table.
- Baseline-versus-LLM comparison with confidence intervals.
- Primary economic result and sensitivity figure.
- Cost/coverage and model/prompt robustness appendix.

No results exist yet. Choose the target journal or workshop only after evaluating the contribution; do not imply that a general software demo is already a scientific paper.
