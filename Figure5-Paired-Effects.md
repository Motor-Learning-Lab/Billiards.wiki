| Field | Value |
|---|---|
| **Kind** | concept |
| **Status** | draft |
| **Branch** | codex/modularize-research-workflows |

# Figure 5: paired MAE changes and bootstrap intervals
## Implementation and analysis unit
Draft account of plots/supplementary/paired_effects.py and shared statistics.py, orchestrated by batch.py. Source selection follows common/publication_data.py. Four endpoints are Both strength/angle, Strength strength and Angle angle.

For each participant, calculate baseline/test observed MAE, then Δ_i=post_i−pre_i. Average participant differences with equal weights. Each stage needs at least one valid observation; missing pairs remain unavailable, not zero. More trials do not give a participant more group weight.

## Bootstrap
BCa nonparametric bootstrap resamples participant differences, default9999 draws and seed20261108. Since the input already contains paired changes, scipy.bootstrap(paired=False) does not break pre/post pairing.

For n<3, estimate and interval are NaN with method=insufficient_n. Constant samples produce a zero-width constant_sample interval. Nonfinite BCa endpoints fall back to the2.5/97.5 percentiles of that bootstrap distribution with method=percentile_fallback. Reports must retain these distinctions.

## Graphic and interpretation
2×2 panels,12×8 inches. Small open points are individual changes; jitter uses seed42 and changes position only. Diamonds are mean changes, lines95% intervals, and zero is no change. Same-unit rows share limits. Colors follow the three groups. Negative means smaller MAE.

These are exploratory pointwise intervals without Tukey or familywise adjustment. A within-group interval does not establish a between-group difference; use Figure7's direct contrasts.

## Outputs and validation
Run python plot_supplementary_analyses.py --root D:\experiment --resamples 9999 --seed 20261108. Outputs include figure5_paired_effects.png/pdf/_caption.txt, participant_paired_metrics.csv, paired_effect_statistics.csv, run_manifest.json, source_hashes.json and README_RESULTS.md. Output inside participant folders is rejected.

Tests and independent verification under tests/ check pairing, formulas, counts, method labels and protected hashes. Recorded capped scores remain capped; the estimate is an observed-score change, not a latent censoring-adjusted benefit.


## Current organization and verification (2026-11-14)

Source data: `data/participants/<ID>/processed_csv`; authoritative training: `data/participants/<ID>/outlier_results/labeled_csv`; configuration: `data/group_assignments.json`. Existing outputs are preserved under `results/`. New verification outputs are under `results/refactor_validation/`. Shared strict loader: `common/publication_data.py`.

59 regression tests pass. Actual publication/supplementary/baseline batches ran for all 30 participants, and the participant app ran for 01. Independent supplementary checks covered 240 stage summaries and 120 paired endpoints; all 211 read-input hashes unchanged. Original 2,523 CSVs and 210 video records remain intact. This is implementation evidence, not researcher scientific acceptance or confirmed understanding.

Historical publication outputs have 62 input-hash mismatches against current data; they are retained as historical artifacts. Pre-refactor and refactored loaders are exactly equal on current inputs. Never use old output dates as evidence of current-data validity. See `docs/maintenance/refactor_validation.json`.

## Pinned source and callable interface

This draft explains [PR #6](https://github.com/ayyyeeeee/Billiards/pull/6), code commit `952ad2831097863cb83951b5bfcb8cf5fdc04d0e`; it is not merged-main documentation.

### plots/supplementary/statistics.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py)

- [`paired_metrics(stages)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L12)
- [`bootstrap_mean(values, rng, resamples=9999, other=None)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L43)
- [`summarize(paired, seed=20261108, resamples=9999)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/statistics.py#L72)
### plots/supplementary/paired_effects.py

[Exact source](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/paired_effects.py)

- [`draw_estimation(paired, table, out)`](https://github.com/ayyyeeeee/Billiards/blob/952ad2831097863cb83951b5bfcb8cf5fdc04d0e/plots/supplementary/paired_effects.py#L13)
