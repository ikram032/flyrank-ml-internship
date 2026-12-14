# Can Two Signals Prioritize Content for Human Review?
## A client-grouped evaluation of staleness and estimated search demand

- **Author:** Md. Ikram Hossain
- **Affiliation:** CSE, Presidency University
- **Lane:** Lane 2 — Content Refresh / Review Priority Scoring
- **Date:** 14 December 2026
- **Repository:** https://github.com/ikram032/flyrank-ml-internship

## 0. Abstract

In the FlyRank internship's content-refresh problem, editorial teams need a defensible way to decide which aging content items deserve a human review first when review capacity is limited. This study asks whether content staleness and estimated search demand can help rank eligible items whose observed snapshot trend-direction proxy is declining. It analyzes a 30,000-row anonymized starter snapshot, restricting the review cohort to items at least 90 days since update with positive estimated search volume. A transparent Week-4 rule score is compared with a standardized Logistic Regression using a reproducible client-grouped 80/20 holdout and two log-transformed features. The model matches the rule baseline at Precision@20 (0.60), edges it at Precision@50 (0.80 vs 0.78), but has slightly lower Average Precision (0.7546 vs 0.7553), so it does not demonstrate a consistent ranking improvement. The resulting score and action queue are therefore presented as a human-review aid, not as a forecast of future decline or evidence that refreshing content causes recovery.

## 1. Introduction / Problem statement

The practical FlyRank content-refresh challenge behind this lane is a prioritization problem: editorial teams may have more aging pages than they can inspect in one planning cycle, so they need a transparent way to narrow the review queue without handing editorial judgment to a model. This project studies whether two observable signals—days since last update and estimated search demand—can help editors choose which content items to inspect first.

**Research question:** Among content items at least 90 days since their last update and with positive estimated search volume, can two signals rank items whose snapshot trend label is “down”?

The unit of analysis is one pseudonymized content item. The intended output is a ranked review shortlist with reason codes, not an automatic editing decision.

## 2. Data

- **Release:** repository-bundled anonymized starter snapshot; this project did not use the separate gated warehouse release.
- **Source file:** `data/raw/content_refresh_anonymized.csv`.
- **Shape:** 30,000 rows × 44 columns; 30,000 unique content items across 32 pseudonymized client groups.
- **Window:** aggregated trailing 90-day metrics. The starter file does not provide a verified row-level calendar start/end date, so exact dates are not inferred.
- **Eligible cohort:** 4,893 rows across 18 client groups, selected by `days_since_last_update >= 90`, positive `search_volume`, and a present trend label.
- **Excluded:** items updated less than 90 days ago, zero or missing search-volume items, missing target labels. The cutoff is a project policy, not a universal SEO threshold.
- **Public safety:** no client names, domains, URLs, titles, raw queries, or row-level exports appear in this paper. Pseudonymous IDs are used only for grouping and internal checks, never as model features.

The assignment brief mentions a 79-million-row production release. This analysis used the 30,000-row starter snapshot and makes no claim to have processed 79 million rows.

## 3. Methodology

### Target and features

The target is 1 when `trend_direction == "down"` and 0 otherwise. This is a retrospective snapshot proxy, not a future outcome. The two features are `log1p(days_since_last_update)` and `log1p(search_volume)`.

### Baseline

The Week-4 transparent score is:

`log1p(days_since_last_update) × log1p(search_volume)`

### Model

Standardized Logistic Regression with `max_iter=2000`, `class_weight="balanced"`, and random seed 42. Predicted probability is used as a ranking score.

### Validation and leakage

A single `GroupShuffleSplit` uses a 20% test fraction, `client_id` grouping, and seed 42. Training: 3,341 rows / 14 clients. Test: 1,552 rows / 4 unseen clients. Baseline and model use exactly the same held-out rows.

Leakage checks exclude `trend_direction` and `trend_pct` (target-derived), IDs, labels, and precomputed priority/action scores from model features. Assertions verify disjoint client groups and content IDs and exact target derivation. This is grouped validation, not time-forward validation. Week 4 did not save a holdout; the paper uses a new shared evaluation split.

## 4. Results

Held-out test base rate: **0.7616** (1,182 of 1,552 items).

| Method | Precision@20 | Precision@50 | Average Precision |
|---|---:|---:|---:|
| Week-4 rule baseline | 0.600 | 0.780 | 0.7553 |
| Logistic Regression | 0.600 | 0.800 | 0.7546 |

Charts:
- [Metric comparison](outputs/capstone_metric_comparison.png)
- [Permutation importance](outputs/capstone_permutation_importance.png)
- [Staleness-band proxy rate](outputs/capstone_staleness_proxy_rate.png)

The model ties at Precision@20, is 0.02 higher at Precision@50, and has AP 0.00065 lower than the baseline. Precision@20 is below the 0.762 test base rate. The model does not consistently outperform the transparent rule. Held-out permutation importance is near zero or negative for both features, suggesting little incremental ranking signal in this test sample.

## 5. Limitations & honest framing

- The label is a retrospective trend proxy, not future decline.
- No randomized refresh experiment or credible untreated counterfactual exists; causal refresh impact cannot be estimated.
- Only four client groups are held out.
- The snapshot has no verified row-level calendar dates and no time-forward evaluation.
- Two features omit intent, page quality, competition, seasonality, technical issues, cannibalization, conversion value, and business priorities.
- The test base rate is high (76.16%); precision must be interpreted against prevalence.
- The model does not consistently beat the baseline.
- This is not a production system and must not edit, publish, delete, redirect, or canonicalize content automatically.

Claims are framed as observed, measured, associated, and decision-support. No causal or search-engine-algorithm prediction claims are made.

## 6. Ranked recommendations

The ML-10 playbook uses the transparent rule score to produce a human-review queue with reason codes. Its metrics show a 57.3% decline-proxy rate in the eligible queue, but only 45.0% in the top 20 by rule score versus 54.2% overall. This queue therefore does not show positive predictive lift. Treat the following as a review workflow, not as a predictive ranking claim.

1. **Deep freshness audit — 180+ days stale with positive demand:** check facts, intent, examples, dated claims, and internal links. Codes: `STALE_180D_PLUS`, `SEARCH_DEMAND_PRESENT`.
2. **Standard review — 90–179 days stale with positive demand:** desk-check page relevance and actual impressions/clicks. Codes: `STALE_90D_PLUS`, `SEARCH_DEMAND_PRESENT`.
3. **Validate high-demand candidates:** search volume ≥1,000 is an estimate; confirm page/query fit. Code: `HIGH_DEMAND_1000_PLUS`.
4. **Investigate low-exposure items:** fewer than 100 impressions in 90 days requires measurement and relevance checks before editorial work. Code: `LOW_OBSERVED_EXPOSURE`.

Archetype-specific route:
- Keyword articles: verify intent, facts, examples, headings, and internal links.
- Comparison articles: verify products, criteria, prices, and dated claims.
- Curated/Feedly articles: verify source freshness, attribution, and unique value.

Every candidate requires human review. Never auto-publish, rewrite, delete, redirect, canonicalize, merge, or make compliance decisions from the score. If evidence is missing or conflicting, stop and escalate.

Monitoring triggers: refresh snapshots older than 30 days; stop on schema failures or >10 percentage-point shifts in search-volume missingness; investigate queue-size changes >25%; audit if top-50 overlap drops below 70%; repeat grouped validation when the client mix or definitions change.

## 7. Reproducibility

- Repository: https://github.com/ikram032/flyrank-ml-internship
- Capstone: [work/notebooks/capstone.ipynb](notebooks/capstone.ipynb)
- Baseline: [work/notebooks/w04_baseline_score.ipynb](notebooks/w04_baseline_score.ipynb)
- Model: [work/notebooks/w05_model.ipynb](notebooks/w05_model.ipynb)
- Validation: [work/notebooks/w06_validation_audit.ipynb](notebooks/w06_validation_audit.ipynb)
- Playbook: [work/notebooks/w07_action_playbook.ipynb](notebooks/w07_action_playbook.ipynb)
- Metrics: [capstone_metrics.json](outputs/capstone_metrics.json), [w07_action_playbook_metrics.json](metrics/w07_action_playbook_metrics.json)

Clone the repository, install `requirements.txt`, open the capstone notebook in Jupyter or Colab, and run all cells. Seed = 42; test fraction = 0.20; group key = `client_id`.

## 8. Design references

The deployed page uses a journal-style reading column, section navigation, short paragraphs, responsive tables, and figure captions that state each chart's takeaway. The presentation choices are informed by research on website readability/navigation and scientific figure communication:

- Garett et al., [A Literature Review: Website Design and User Engagement](https://pmc.ncbi.nlm.nih.gov/articles/PMC4974011/).
- Midway, [Principles of Effective Data Visualization](https://pmc.ncbi.nlm.nih.gov/articles/PMC7733875/).
- [Ten simple rules for typographically appealing scientific texts](https://pmc.ncbi.nlm.nih.gov/articles/PMC7774853/).
- Cuddihy & Spyridakis, [The effect of visual design and placement of intra-article navigation schemes](https://www.sciencedirect.com/science/article/pii/S0747563212000684).

## 9. Acknowledgments & data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).

The author thanks the FlyRank internship program for providing the anonymized starter data and project framework. All interpretations, model choices, and limitations stated here are the author's responsibility.
