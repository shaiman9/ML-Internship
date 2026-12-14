# Content review notebooks

[Back to the project overview](../README.md) · [Data dictionary](../docs/data-dictionary.md) · [Data-use rules](../DATA_USE.md)

Start with the [ranking notebook](notebooks/w04_baseline_score.ipynb) to see how the queue works. For the full analysis, read the six notebooks in order. Each runs independently on the bundled sample.

| Assignment | Notebook | What to look for |
| --- | --- | --- |
| ML-02 | [Research question](notebooks/w01_research_question.ipynb) | Which pages might justify an editor’s time? |
| ML-03 | [Task framing](notebooks/w02_ml_task_framing.ipynb) | Why measure precision at 50 when review capacity is limited? |
| ML-04 | [Data contract](notebooks/w03_data_contract.ipynb) | Does each row represent one page, and which time windows overlap? |
| ML-05 | [Feature leakage](notebooks/w03_feature_leakage_check.ipynb) | How can a decision tree get a perfect score on unseen clients? |
| ML-06 | [Signal audit](notebooks/w04_signal_audit.ipynb) | Do decline rates keep rising as pages go longer without an update? |
| ML-07 | [Ranking baseline](notebooks/w04_baseline_score.ipynb) | Which pages make the top 50, and when could the rule mislead an editor? |

## Reproduce the comparison

Follow the [setup instructions](../README.md#run-the-analysis) and run the ranking notebook from top to bottom. The rule uses only two columns.

```python
eligible = (df["days_since_last_update"] >= 90) & (df["impressions_90d"] >= 300)
weight = df["days_since_last_update"].clip(upper=180) / 90
score = (weight * np.log1p(df["impressions_90d"])).where(eligible, 0)
```

The notebook sorts eligible pages by descending score and breaks ties by content ID. Run this in a new cell after the notebook to compare the full sample, the eligible pool and the first 50 picks.

```python
for name, pages in [
    ("All pages", df),
    ("Eligible pages", evaluation_order),
    ("Top 50 by score", evaluation_order.head(50)),
]:
    down = pages["trend_direction"].eq("down")
    print(f"{name}  {down.sum():,} of {len(pages):,}  ({down.mean():.2%})")
```

| Group | Pages with declining impressions | Share |
| --- | ---: | ---: |
| All pages | 16,262 of 30,000 | 54.21% |
| Eligible pages | 4,467 of 7,234 | 61.75% |
| Top 50 by score | 28 of 50 | 56.00% |

The eligible pool is the comparison that isolates the ranking step. Drawing 50 pages uniformly from that pool gives an expected **50 × 4,467 / 7,234 ≈ 30.9** declines. The score favors high visibility, so a page with steady traffic can still rank highly. An editor should check the reasons for each pick before making changes.

The [baseline metrics](outputs/baseline_action_score_metrics.json) record the full-sample rate and precision at 50. The calculation above adds the eligible-pool rate. The [audit summary](outputs/signal_audit_metrics.json) records the findings for each signal.

## Internship materials

The remaining notebooks are templates for the [model](notebooks/w05_model.ipynb) (ML-08), [validation audit](notebooks/w06_validation_audit.ipynb) (ML-09), [action playbook](notebooks/w07_action_playbook.ipynb) (ML-10) and [capstone](notebooks/capstone.ipynb) (ML-11).

- Keep experiments in `work/` and leave the [reference pipeline](../scripts/) intact. Record random seeds and reproduction steps.
- Keep generated CSVs and other row-level data out of Git. Use the [data-use rules](../DATA_USE.md) when sharing results.
- For the capstone, copy the [report template](capstone_report_template.md) to `work/capstone_report.md` and put the published paper URL in [the submission file](../submission/paper_url.txt).
