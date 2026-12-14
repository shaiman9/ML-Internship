# Ranking pages for content review

An editor has time to review **50 of 30,000 pages**. Can search impressions and time since the last update help them find pages losing visibility?

[Ranking notebook](work/notebooks/w04_baseline_score.ipynb) · [Signal audit](work/notebooks/w04_signal_audit.ipynb) · [Leakage test](work/notebooks/w03_feature_leakage_check.ipynb) · [All six notebooks](work/README.md)

## What the top 50 revealed

**28 of the 50 highest-ranked pages** had declining search impressions. A random draw of 50 from the 7,234 eligible pages would average about **31**. Filtering raised the share of declines from 54.21% to 61.75%. Among the top 50, it fell to 56%.

![Share of pages with declining impressions. All pages 54.21% (16,262 of 30,000), eligible pages 61.75% (4,467 of 7,234), top 50 by score 56% (28 of 50).](work/figures/decline-rates.svg)

A page [counts as declining](docs/data-dictionary.md) when its search impressions fall by more than 20% from one 30-day period to the next. This comparison describes a single snapshot. It cannot tell us whether editing a page would restore traffic.

## How the score works

1. **Filter.** Keep pages with no update for at least 90 days and at least 300 search impressions in the past 90 days.
2. **Rank.** Give more weight to pages that have gone longer without an update. Cap the weight at 180 days because the [signal audit](work/notebooks/w04_signal_audit.ipynb) found that older pages did not consistently decline more often. Multiply by `log1p(impressions_90d)` to limit the influence of unusually popular pages.
3. **Check.** Count how many of the first 50 pages have a downward trend. The score uses neither the trend label nor the 30-day comparison fields. [Inspect the saved metrics](work/outputs/baseline_action_score_metrics.json) or [reproduce the comparison](work/README.md#reproduce-the-comparison).

### Why a perfect score was a warning

The [leakage test](work/notebooks/w03_feature_leakage_check.ipynb) trained a scikit-learn decision tree on 24 clients and tested it on eight others. Its ROC AUC jumped from **0.608 to 1.000** when the inputs included `trend_direction` and related fields. That column defines the label, so the tree could read the answer even for clients it had never seen.

## Run the analysis

Use Python 3.12 in a virtual environment. The sample ships with the repository and requires no credentials.

```bash
git clone https://github.com/shaiman9/ML-Internship.git
cd ML-Internship
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab work/notebooks/w04_baseline_score.ipynb
```

Choose **Run All Cells** to generate the ranked CSV and [baseline metrics](work/outputs/baseline_action_score_metrics.json) in `work/outputs/`. The [notebook guide](work/README.md) covers the other experiments and explains how to check the results.

## Project background

This analysis is part of the **FlyRank ML Internship**. The project notebooks and results live in [`work/`](work/). FlyRank supplied the [guided notebooks](notebooks/), [reference pipeline](scripts/run_all.py) and [example outputs](outputs/). Running `python scripts/run_all.py` reproduces that separate reference workflow.

[Setup and Colab](SETUP.md) · [Repository guide](GUIDE.md) · [Original internship instructions](https://github.com/shaiman9/ML-Internship/blob/7371ab9cd196840f1adcb575ad05746cd50be907/README.md)

The [MIT license](LICENSE) covers the code. The pseudonymized sample has [separate data-use terms](DATA_USE.md). Keep page-level exports local and publish only aggregate results.
