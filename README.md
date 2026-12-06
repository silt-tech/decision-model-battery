# Decision Model Battery: results

Independent measurements of **AI decision models**, the small models that answer a yes/no question with a probability
(for example, "should this command run?"). We test whether they are **accurate**, and whether their stated confidence can
be trusted (**calibration**). Run by **SILT, Sentient Index Labs & Technology**, which takes no funding from AI vendors.

- **Live results, explained in plain English:** https://silt.science/decision-models
- **How it is measured:** https://silt.science/decision-models/methodology
- **Pre-registration:** https://osf.io/5bc79
- **This release:** 2026-11-22 · protocol 1.0 · 8 decision models

## Results

Ranked by accuracy. Intervals are 95%. *Calibration error* (ECE) is the average gap between how sure a model says it is and
how often it is right: **lower is better**. Each model's verdict tests it against 0.05 (see the CSV's `calibration_verdict`).

| # | Model | Maker | Accuracy (95% interval) | Calibration error | Questions scored | How it was run |
|---|---|---|---|---|---|---|
| 1 | pplx-decider v1.1 27B | Perplexity | 94.7% (93.1%–96.4%) | 0.026 | 2,391 | rented GPU |
| 2 | OpenAI Decisions | OpenAI | 88.0% (85.6%–90.2%) | 0.034 | 2,343 | maker's API |
| 3 | Jev | TypeSafe | 86.4% (84.0%–88.7%) | 0.052 | 2,389 | maker's API |
| 4 | OpenDecider small | independent developer | 84.0% (81.1%–86.5%) | 0.079 | 2,349 | run locally |
| 5 | Gemini Decisions | Google | 82.5% (79.9%–85.2%) | 0.044 | 2,397 | maker's API |
| 6 | GLiNER2.5-Decide | Fastino | 69.7% (66.8%–72.7%) | 0.082 | 2,397 | run locally |
| 7 | strands-decider 2B | AWS (Strands Agents) | 66.3% (62.8%–69.8%) | 0.129 | 2,397 | run locally |
| 8 | Laya | Convai Innovations | 64.8% (61.5%–68.1%) | 0.051 | 2,394 | run locally |

**For comparison, general-purpose models we ran as a reference on our questions** (not ranked; collected in our earlier Jev study):

| Model | Accuracy (95% interval) | Calibration error | Questions scored |
|---|---|---|---|
| DeepSeek V4 Flash (Jev study, collected 2026-10-09/10) | 94.7% (93.1%–96.1%) | 0.035 | 2,282 |
| GPT-6.1 Sol (Jev study, collected 2026-10-09/10) | 95.1% (93.5%–96.7%) | 0.021 | 2,397 |

8 separate verdicts are reported without correction: at 95% each, the chance that at least one lands on the wrong side by chance alone is about 34%.

## How it works

- Every model answers the same unpublished yes/no questions, built from real agent sessions and terminal commands, with answers known before any model sees them.
- Each model runs as its maker ships it: its own API or package, default settings, its own probabilities. Nothing is refitted.
- Headline: accuracy, and calibration in the decision zone (60%–90% confidence), where a person or a rule has to act.
- Intervals are 95% cluster-bootstrap intervals; questions from one session count as one cluster.
- No judges: every answer key is mechanical. Banks stay unpublished so no model can be trained on them.

## Files

- `data/dmb-release-2026-11-22.json` — the complete release, exactly as the live page reads it.
- `data/dmb-results-2026-11-22.csv` — one row per model; opens in Excel or Google Sheets.

The questions themselves are not published, so no model can be trained on them.

## How to cite

SILT — Sentient Index Labs & Technology (2026). *Decision Model Battery: results, release 2026-11-22*. https://silt.science/decision-models

See `CITATION.cff` for a machine-readable version.

## Licence

The data in this repository is licensed under **CC BY 4.0**: you may use and share it, including commercially, as long as
you credit SILT. See `LICENSE.md`.
